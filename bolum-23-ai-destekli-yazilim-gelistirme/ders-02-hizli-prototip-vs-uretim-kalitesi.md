# Bölüm 23 — Ders 2: Yapay Zeka İle Hızlı Prototipleme vs. Üretim Kalitesinde Mühendislik

Yazılım dünyasının en eski ve en acımasız yasası hâlâ geçerli: *"Geçici bir prototipten daha kalıcı hiçbir şey yoktur."*

Geçen yıl bir e-ticaret ekibi, yatırımcı sunumu için yapay zekâ destekli bir "Akıllı Ürün Özetleyici" demosu hazırladı. Bir mühendis, AI ajanıyla öğle yemeğinden önce 40 dakikada çalışan bir Spring Boot servisi ayağa kaldırdı. Sunum harika geçti. Ertesi hafta ürün müdürü o meşhur cümleyi kurdu: *"Harika çalışıyor zaten, birkaç küçük rötuşla bunu canlıya alalım!"*

Cuma günü kampanya başladı. İlk 10 dakikada dış LLM sağlayıcısı yavaşladı; timeout tanımlanmadığı için uygulama sunucusunun bağlantı havuzu tükendi. Ardından kullanıcılar sayfayı yeniledikçe aynı ürünler için binlerce kez aynı API çağrısı yapıldı. Sonuç? 45 dakika kesinti ve tek bir öğleden sonra için 4.200 dolarlık sürpriz API faturası.

2027'de yapay zekâ sayesinde sıfırdan çalışan bir prototip çıkarmak artık neredeyse bedava. Ama bu hız, tehlikeli bir yanılsama yaratıyor: **"Çalışan demo" ile "üretime hazır mühendislik" arasındaki uçurum kapanmadı; aksine daha görünmez hale geldi.**

## İki Ayrı Spor Dalı: Prototipin Hızı vs. Üretimin Dayanıklılığı

Hızlı prototipleme ile üretim mühendisliği aynı oyunun "hızlı" ve "yavaş" versiyonları değildir; tamamen farklı iki spor dalıdır. Prototiplemede amaç **en düşük maliyetle bir fikri doğrulamaktır**. Üretim mühendisliğinde ise amaç **ağ koparken, veritabanı kilitlenirken, trafik 10 katına çıkarken ve kötü niyetli istekler yağarken ayakta kalmaktır**.

| Kriter | AI ile Hızlı Prototipleme | Üretim Kalitesinde Mühendislik |
| :--- | :--- | :--- |
| **Temel Hedef** | Hipotezi test etmek, hızla öğrenmek | Süreklilik, veri bütünlüğü, SLA |
| **Hata Yönetimi** | Happy path (mutlu yol) odaklı | Timeout, Retry, Circuit Breaker, `ProblemDetail` |
| **Veri & Performans** | `findAll()`, bellek içi map'ler | Pagination, indeksli sorgular, Virtual Threads, cache |
| **Güvenlik & Uyum** | Basit token veya açık endpoint | OAuth 2.1 / Passkeys, RBAC, PII maskeleme, EU AI Act logları |
| **Gözlemlenebilirlik** | `System.out.println` veya ham log | OpenTelemetry trace, Micrometer metrikleri, alarm kuralları |
| **FinOps / Maliyet** | Önemsiz (birkaç test isteği) | Token bütçesi, rate limit, semantik önbellekleme |

> **Altın Kural:** Prototip kodu **öğrenme aracıdır, üretim varlığı değildir**. Bir prototipi canlıya almadan önce kendinize şu soruyu sorun: *"Gece saat 03.00'te bu servis yüzünden PagerDuty çaldığında, şu anki kodun sorumluluğunu almaya razı mıyım?"*

## "Çalışıyor!"dan "Üretime Hazır"a: Eksik Kalan %80

Bir AI ajanına *"Ürün yorumlarını özetleyen bir Spring Boot endpoint'i yaz"* dediğinizde, 15 saniyede aşağıdakine benzer tertemiz görünen bir kod alırsınız:

```java
// PROTOTİP KODU: Demoda alkış alır, üretimde gece uykunuzu kaçırır
@RestController
@RequestMapping("/api/reviews")
public class ReviewSummaryPrototypeController {

    private final ChatClient chatClient;
    private final ReviewRepository reviewRepository;

    public ReviewSummaryPrototypeController(ChatClient chatClient, ReviewRepository reviewRepository) {
        this.chatClient = chatClient;
        this.reviewRepository = reviewRepository;
    }

    @GetMapping("/{productId}/summary")
    public String summarize(@PathVariable Long productId) {
        var reviews = reviewRepository.findByProductId(productId); // 50.000 yorum gelirse?
        return chatClient.prompt()
                .user("Şu yorumları özetle: " + reviews)
                .call()
                .content(); // Timeout? Rate limit? Cache? Maliyet? Hata?
    }
}
```

Bakınca ne kadar masum, değil mi? 20 satır, tertemiz Java. Şimdi gelin bu kodun üretimde neden patlayacağına bakalım:

1. `findByProductId` sayfalama (pagination) yapmıyor; popüler bir üründe tüm belleği ve LLM bağlam penceresini taşırır.
2. Önbellek (cache) yok; her sayfa yenilemesinde tekrar LLM faturası ödersiniz.
3. Dayanıklılık (resilience) yok; dış API yavaşlarsa veya çökerse tüm servis domino taşı gibi devrilir.
4. Gözlemlenebilirlik ve standart hata kontratı (RFC 9457 `ProblemDetail`) yok.

Şimdi aynı özelliği **2027 üretim standartlarında** (Spring Boot 3.4+/4.0, Java 25, Spring AI, Resilience4j, Micrometer & Cache) nasıl inşa ettiğimize bakalım:

```java
package com.example.catalog.summary;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.ratelimiter.annotation.RateLimiter;
import io.micrometer.observation.annotation.Observed;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.data.domain.PageRequest;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.stream.Collectors;

@Service
public class ProductReviewSummaryService {

    private static final int MAX_REVIEWS_FOR_SUMMARY = 50;

    private final ChatClient chatClient;
    private final ReviewRepository reviewRepository;

    public ProductReviewSummaryService(ChatClient chatClient, ReviewRepository reviewRepository) {
        this.chatClient = chatClient;
        this.reviewRepository = reviewRepository;
    }

    public record SummaryView(Long productId, String summary, int analyzedCount, boolean fallback, Instant generatedAt) {}

    @Cacheable(cacheNames = "review-summaries", key = "#productId")
    @RateLimiter(name = "llmSummary")
    @CircuitBreaker(name = "llmSummary", fallbackMethod = "fallbackSummary")
    @Observed(name = "catalog.review.summary", contextualName = "generate-review-summary")
    public SummaryView summarize(Long productId) {
        var recentReviews = reviewRepository
                .findRecentApprovedByProductId(productId, PageRequest.of(0, MAX_REVIEWS_FOR_SUMMARY));

        if (recentReviews.isEmpty()) {
            return new SummaryView(productId, "Henüz yeterli müşteri yorumu bulunmuyor.", 0, false, Instant.now());
        }

        String sanitizedPayload = recentReviews.stream()
                .map(Review::sanitizedExcerpt) // PII temizlenmiş, uzunluğu sınırlandırılmış metin
                .collect(Collectors.joining("\n- ", "- ", ""));

        String summary = chatClient.prompt()
                .system("Sadece verilen yorumlara dayanarak en fazla 3 cümlelik tarafsız Türkçe özet üret.")
                .user(sanitizedPayload)
                .call()
                .content();

        return new SummaryView(productId, summary, recentReviews.size(), false, Instant.now());
    }

    @SuppressWarnings("unused")
    private SummaryView fallbackSummary(Long productId, Throwable cause) {
        return new SummaryView(
                productId,
                "Özet şu an geçici olarak kullanılamıyor; güncel yorumları aşağıda inceleyebilirsiniz.",
                0,
                true,
                Instant.now()
        );
    }
}
```

Aradaki fark "daha fazla satır yazmak" değil; **sistemin kırılma noktalarını önceden tasarlamaktır**. Spring Boot'un Virtual Threads desteği (`spring.threads.virtual.enabled=true`) ve `RestClient` üzerinde tanımlı connect/read timeout'ları ile birleştiğinde bu servis hem yüksek trafikte nefes alır hem de dış bağımlılık çöktüğünde zarifçe (graceful degradation) ayakta kalır.

> **Mühendis Notu:** 2027'de **FinOps** artık sadece altyapı ekibinin derdi değil, her backend geliştiricisinin günlük sorumluluğudur. Özellikle AI çağrısı yapan servislerde `@Cacheable` ve `@RateLimiter` eklememek, açık bir musluğun altına kredi kartınızı bırakmakla eşdeğerdir.

## Prototipi Üretime Taşıma Kararı: "Çöpe At mı, Sertleştir mi?"

Prototip başarıyla doğrulandı ve iş birimi "Hadi bunu ürüne dönüştürelim!" dedi. Peki prototip kodunu yamalayarak mı ilerlemeli, yoksa sıfırdan mı yazmalı? İşte pratik karar akışı:

```text
                [ Prototip İş Değerini Kanıtladı ]
                                |
                                v
          +-------------------------------------------+
          | Veri modeli, modül sınırları ve güvenlik  |
          | mimarisi üretim gereksinimlerine uygun mu?|
          +-------------------------------------------+
                 /                             \
            HAYIR                               EVET
             /                                   \
            v                                     v
+------------------------+           +--------------------------+
|  Prototipi ARŞİVLE!    |           |  SERTLEŞTİRME (Hardening)|
|  Öğrenilen kuralları   |           |  1. Spec + Kontratlar    |
|  Spec'e dök (Ders 1)   |           |  2. Resilience + Timeout |
|  ve temiz iskelede     |           |  3. AuthZ + PII + Audit  |
|  ajanla yeniden üret.  |           |  4. Testcontainers + OTel|
+------------------------+           +--------------------------+
```

Ders 1'de gördüğümüz Spec-Driven Development tam burada hayat kurtarır: Prototipten çıkardığınız gerçek iş kurallarını ve kullanıcı geri bildirimlerini net bir Spec'e döküp temiz bir Spring Modulith modülünde yeniden inşa etmek, çoğu zaman spagetti bir prototipi yamamaya çalışmaktan **hem daha hızlı hem de 10 kat daha güvenlidir**.

## Gerçek Hayatta Ne Zaman Patlar?

AI ile hızlı prototipleme yapan ekiplerin üretimde en sık yaşadığı dört kaza şunlardır:

1. **Gizli `findAll()` ve N+1 Bombaları:** AI ajanları prototip aşamasında en kısa çalışan kodu üretir; veritabanında 10 satır varken 2 ms süren sorgu, üretimde 500 bin satırda servisi kilitler.
2. **Güvenlik Kapılarını "Şimdilik" Açık Bırakmak:** Prototipte hızlı test edebilmek için eklenen `@CrossOrigin("*")`, devre dışı bırakılmış CSRF koruması veya eksik `@PreAuthorize` kontrolleri, canlıya çıkış telaşında neredeyse her zaman unutulur.
3. **Veri Sızıntısı ve Prompt Injection:** Kullanıcı yorumlarını veya destek taleplerini ham haliyle LLM'e yollamak hem KVKK/GDPR hem de prompt injection açısından açık davetiye demektir.
4. **Ölçülemezlik (Observability Körlüğü):** Prototip canlıya çıktığında ortalama yanıt süresini, hata oranını, fallback tetiklenme sayısını ve istek başı maliyeti (token/euro) göremiyorsanız, kör uçuş yapıyorsunuz demektir.

## Özet ve Altın Kurallar

- **Prototipin hızıyla üretim kalitesini karıştırmayın.** AI, ilk %20'yi (çalışan demoyu) dakikalar içinde üretir; gerçek mühendislik kalan %80'de (dayanıklılık, güvenlik, performans, maliyet) başlar.
- **Prototip atılmak için doğar.** Eğer mimarisi çürükse yamalamaya çalışmayın; öğrendiklerinizi Ders 1'deki gibi bir Spec'e dönüştürüp temiz bir temelde yeniden kurun.
- **Üretim kodu savunmacıdır.** Her dış çağrıda timeout, circuit breaker, rate limit, cache ve anlamlı bir fallback tasarlayın.
- **Ölçmediğiniz AI özelliğini canlıya almayın.** OpenTelemetry trace'leri ve FinOps maliyet limitleri ilk günden devrede olmalıdır.

## Pratik Görev

Daha önce AI yardımıyla hızlıca yazdığınız bir Spring Boot endpoint'ini (veya bu dersteki prototip örneğini) seçin ve ona **15 dakikalık bir "Üretim Sertleştirme Denetimi (Hardening Audit)"** uygulayın:

1. Endpoint'in dış bağımlılıklarını, veritabanı sorgularını ve güvenlik kontrollerini tek tek listeleyin.
2. Eksik olan şu 4 koruma katmanını koda ekleyin: **sayfalama (pagination)**, **Resilience4j `@CircuitBreaker` + fallback**, **Micrometer `@Observed` metriği** ve **Bean Validation / `ProblemDetail` hata yanıtı**.
3. Dış servisin 5 saniye geciktiği veya `503` döndüğü bir senaryoyu WireMock + Testcontainers ile simüle edip servisinizin çökmeden fallback döndüğünü doğrulayın.

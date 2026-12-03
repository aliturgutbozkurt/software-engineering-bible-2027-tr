# Bölüm 29 — Ders 2: Modern Teknik Mülakatlar: Sistem Tasarımı, Canlı Kodlama ve AI Destekli Değerlendirme

Bir zamanlar teknik mülakat demek, tahtanın karşısına geçip IDE olmadan ikili ağacı (binary tree) ters çevirmek ve mülakatçının "peki bunu O(1) bellek ile yapabilir misin?" sorusu karşısında soğuk terler dökmek demekti. Geçen ay bir fintech şirketinde izlediğim 2027 model kıdemli mühendis mülakatı ise bambaşka bir sahneydi: Adaya çalışan bir IDE, bir Agentic Coding eklentisi ve yapay zekâ tarafından üretilmiş 120 satırlık bir Spring Boot servisi verildi. Soru tek cümleydi: *"Bu PR'ı üretime çıkmadan önce incele, gerçek yük altında patlayacak üç noktayı bul ve 35 dakikada üretime hazır hâle getir."*

Algoritma ezberiyle gelen adaylar ilk 10 dakikada elendi; çünkü karşılarında ders kitabı sorusu değil, gerçek bir üretim kâbusu vardı. Ders 1'de konuştuğumuz **Comb-Shaped** mühendis profili, 2027'de tam olarak bu mülakat masasında test ediliyor. Şirketler artık "sentaksı ezberleyen" değil, **AI ile birlikte yüksek hızlı ama yüksek güvenli sistem üretebilen** mühendisler arıyor.

Bu derste, 2027'nin modern teknik mülakat formatlarını, sistem tasarımında fark yaratan çerçeveyi ve AI destekli canlı kodlama turlarında nasıl öne çıkacağınızı parçalara ayıracağız.

## 2027 Mülakat Formatları: Değişen Oyun Kuralları

Adayların AI araçlarına erişimi artık "kopya" değil, işin doğal parçası kabul ediliyor. Bu yüzden şirketler mülakat hunisini tamamen yeniden tasarladı:

| Mülakat Turu | Eski Usul (2015–2022) | 2027 Modern Yaklaşımı | Değerlendirilen Asıl Kas |
| :--- | :--- | :--- | :--- |
| **Canlı Kodlama** | Tahtada / çıplak editörde LeetCode Hard | Gerçek repo + Testcontainers + kontrollü AI asistan kullanımı | Problem ayrıştırma, doğrulama, edge-case avı |
| **PR Review & Debug** | Neredeyse hiç yoktu | AI'ın ürettiği kusurlu Spring Boot / SQL kodunu ayıklama | Güvenlik, eşzamanlılık, performans ve okuryazarlık |
| **Sistem Tasarımı** | "Twitter tasarla" (bol Kafka & K8s kutusu) | Gerçek kısıtlı senaryo (bütçe, SLA, EU AI Act, hibrit veri) | Ödünleşim (trade-off), sadelik, FinOps bilinci |
| **Davranışsal / Scope** | Genel "en zor hatan neydi?" sohbeti | Mimari karar savunması, çatışma yönetimi ve ürün etkisi | Sahiplik, iletişim ve organizasyonel kaldıraç |

## Sistem Tasarımı Mülakatı: Kutu Çizmek Değil, Ödünleşim Yönetmek

Sistem tasarımı turunda en büyük efsane, ekrana ne kadar çok Kafka, Redis ve mikroservis kutusu çizerseniz o kadar kıdemli görüneceğinizdir. 2027'de bunun tam tersi geçerli: 100 RPS (saniyede istek) alacak bir sistem için 12 mikroservis çizerseniz, mülakatçı zihninde hemen "over-engineering ve gereksiz bulut faturası" bayrağını kaldırır.

45 dakikalık bir sistem tasarımı mülakatını şu ritimle yönettiğinizde kontrol sizde olur:

```text
[0-5 dk]  Kapsam & Kısıtlar
          ├── Fonksiyonel gereksinimler + trafik/veri hacmi (Back-of-the-envelope)
          └── SLA, gecikme hedefi (p99), FinOps bütçesi ve uyumluluk (KVKK / EU AI Act)
              │
              ▼
[5-15 dk] Yüksek Seviye Mimari (Önce Sade Başla!)
          ├── Spring Modulith + PostgreSQL (+ gerekiyorsa pgvector)
          └── API kontratı (HTTP/3, Passkeys/OAuth 2.1, idempotency anahtarı)
              │
              ▼
[15-35 dk] Derinleşme (Deep Dive — Asıl Puan Buradan Gelir)
          ├── Darboğazlar: DB indeksleri, Virtual Threads, cache invalidation
          └── Dayanıklılık: Resilience4j (timeout, bulkhead, circuit breaker)
              │
              ▼
[35-45 dk] Gözlemlenebilirlik & Evrim
          └── OpenTelemetry izleri, alarm eşikleri ve ölçeklenince neyi ayıracağın
```

> **Altın Kural:** Sistem tasarımında tek bir "doğru cevap" yoktur; sadece **gerekçelendirilmiş ödünleşimler (trade-offs)** vardır. "Burada Redis koyuyorum" demek yerine *"Önce PostgreSQL read-replica ile başlarım; p99 gecikme 80 ms'yi aşarsa veya okuma/yazma oranı 20:1'i geçerse Redis eklerim, çünkü cache invalidation maliyetini erkenden ödemek istemiyorum"* dediğiniz an Staff seviyesinde konuşmaya başlarsınız.

## AI Destekli Canlı Kodlama ve "Hatalı PR Avı"

2027'nin en popüler mülakat turunda size bir AI ajanının yazdığı çalışan ama "sinsi" bir kod verilir — ya da kendi AI asistanınızla canlı bir özellik geliştirmeniz istenir. Mülakatçı iki şeye bakar: **AI'a nasıl yön verdiğinize** ve **AI'ın ürettiği koda ne kadar şüpheci yaklaştığınıza**.

Diyelim ki mülakatta AI'ın ürettiği bir ödeme doğrulama servisi geldi. İlk bakışta tertemiz duruyor: `RestClient` ile dış servise gidiyor, sonucu dönüyor. Ama üretimde şu üç bombayı taşır:
1. Zaman aşımı (timeout) ve devre kesici (circuit breaker) yoktur — dış servis yavaşladığında tüm sistem kilitlenir.
2. İdempotency (tekrarlanabilirlik) kontrolü yoktur — istemci retry yaptığında müşteriden iki kez ücret çekilir.
3. Hassas kart/kullanıcı verisi ham hâlde loglanmıştır.

Mülakatta bu kodu modern Java 25 ve Spring Boot 3.4+/4.0 disipliniyle aşağıdaki gibi yeniden yapılandırdığınızda, sadece "kod yazmayı" değil "üretimi korumayı" bildiğinizi kanıtlarsınız:

```java
package com.bible.interview.payment;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.timelimiter.annotation.TimeLimiter;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

import java.math.BigDecimal;
import java.util.UUID;
import java.util.concurrent.CompletableFuture;

public record ChargeCommand(UUID idempotencyKey, String accountRef, BigDecimal amount) {
    public ChargeCommand {
        if (idempotencyKey == null) throw new IllegalArgumentException("idempotencyKey zorunlu");
        if (amount == null || amount.signum() <= 0) throw new IllegalArgumentException("Tutar pozitif olmalı");
    }
}

public sealed interface ChargeResult
        permits ChargeResult.Approved, ChargeResult.AlreadyProcessed, ChargeResult.Deferred {
    record Approved(String providerTxId) implements ChargeResult {}
    record AlreadyProcessed(String existingTxId) implements ChargeResult {}
    record Deferred(String reason) implements ChargeResult {}
}

@Service
public class PaymentGatewayService {

    private static final Logger log = LoggerFactory.getLogger(PaymentGatewayService.class);

    private final RestClient paymentClient;
    private final IdempotencyStore idempotencyStore;

    public PaymentGatewayService(RestClient paymentClient, IdempotencyStore idempotencyStore) {
        this.paymentClient = paymentClient;
        this.idempotencyStore = idempotencyStore;
    }

    @CircuitBreaker(name = "paymentProvider", fallbackMethod = "fallbackCharge")
    @TimeLimiter(name = "paymentProvider")
    public CompletableFuture<ChargeResult> charge(ChargeCommand cmd) {
        // 1. Önce idempotency kontrolü — çift tahsilatı kökünden önle
        var existing = idempotencyStore.findTxId(cmd.idempotencyKey());
        if (existing.isPresent()) {
            return CompletableFuture.completedFuture(new ChargeResult.AlreadyProcessed(existing.get()));
        }

        // 2. Virtual Thread destekli non-blocking yürütme (Spring Boot 3.4+/4.0)
        return CompletableFuture.supplyAsync(() -> {
            log.info("Ödeme başlatıldı. key={}", cmd.idempotencyKey()); // PII loglanmaz!
            String txId = paymentClient.post()
                    .uri("/v1/charges")
                    .header("Idempotency-Key", cmd.idempotencyKey().toString())
                    .body(cmd)
                    .retrieve()
                    .body(String.class);

            idempotencyStore.save(cmd.idempotencyKey(), txId);
            return new ChargeResult.Approved(txId);
        });
    }

    private CompletableFuture<ChargeResult> fallbackCharge(ChargeCommand cmd, Throwable ex) {
        log.warn("Ödeme sağlayıcısı erişilemez, kuyruğa alınıyor. key={}, cause={}",
                cmd.idempotencyKey(), ex.getClass().getSimpleName());
        return CompletableFuture.completedFuture(new ChargeResult.Deferred("PROVIDER_UNAVAILABLE"));
    }
}
```

Burada mülakatçıyı etkileyen detaylar nelerdir? `record` compact constructor ile giriş doğrulaması, `sealed interface` ile tüm sonuç durumlarının açıkça modellenmesi, `Idempotency-Key` başlığıyla dağıtık tutarlılık, Resilience4j ile kontrollü düşüş (graceful degradation) ve PII (kişisel veri) sızdırmayan loglama. Üstelik bunu bir `Testcontainers` + WireMock entegrasyon testiyle 5 dakikada doğruladığınızda mülakat fiilen bitmiş demektir.

> **Mühendis Notu:** Mülakatta AI asistanı kullanmanıza izin veriliyorsa, asla "tüm soruyu kopyala-yapıştır" yapmayın. Mülakatçıya şunu sesli söyleyin: *"Veri modelini ve edge-case testlerini kendim tasarlıyorum; WireMock stub boilerplate'ini hız kazanmak için AI'a ürettirip satır satır kontrol edeceğim."* Bu yaklaşım, 2027'de en yüksek olgunluk sinyalidir.

## Sık Yapılan Hatalar ve Tuzaklar

- **AI Çıktısını Okumadan Kabul Etmek:** Mülakatçı, AI'ın yazdığı bir satıra "bu neden burada?" diye sorduğunda "asistan öyle önerdi" demek anında kırmızı karttır. Koda imzanızı attığınız an, her satırından siz sorumlusunuz.
- **Sessiz Kodlama Moduna Girmek:** 20 dakika boyunca tek kelime etmeden kod yazmak mülakatçıyı kör bırakır. Ne düşündüğünüzü, hangi alternatifi neden elediğinizi sesli paylaşın (thinking out loud).
- **CV Odaklı Tasarım (Resume-Driven Design):** Basit bir raporlama servisi sorusunda sırf bildiğinizi göstermek için Kubernetes + Kafka + Elasticsearch + GraphQL yığmak, tecrübe değil güvensizlik işaretidir.
- **Metriksiz Davranışsal Hikâyeler:** "Sistemi çok hızlandırdık" yerine *"PostgreSQL sorgu planını analiz edip kısmi indeks ekledik; p99 gecikmeyi 1.4 saniyeden 95 ms'ye düşürdük ve aylık RDS faturasından 3.200 dolar tasarruf ettik"* deyin.

## Özet ve Altın Kurallar

- 2027 mülakatları algoritma ezberini değil; **gerçekçi hata ayıklama, mimari ödünleşim ve AI destekli üretim disiplinini** ölçer.
- Sistem tasarımında her zaman **en sade çalışan mimariyle** (örneğin Spring Modulith + PostgreSQL) başlayın; karmaşıklığı ancak darboğaz ve metrik gerektirdiğinde ekleyin.
- Canlı kodlamada mutlu yol (happy path) kadar **timeout, idempotency, güvenlik ve test edilebilirlik** puan kazandırır.
- AI araçlarını mülakatta bir "cevap makinesi" gibi değil, **sizin yönettiğiniz hızlı bir yardımcı** olarak konumlandırın.

## Pratik Görev

Bu hafta sonu kendinize 45 dakikalık gerçekçi bir **2027 Mülakat Simülasyonu** yapın:

1. Kullandığınız AI aracına *"Spring Boot 3.4+ ve Java 25 ile dış bir kargo API'sinden fiyat çeken basit bir REST servisi yaz"* deyin (bilinçli olarak eksik ve sade bir prompt verin).
2. Kronometreyi 30 dakikaya kurun ve üretilen kodu sanki kritik bir üretim PR'ı gibi inceleyin: timeout, Resilience4j fallback, `record` doğrulaması, PII log temizliği ve en az 1 `Testcontainers` / WireMock testi ekleyin.
3. Kalan 15 dakikada kameranızı veya ses kaydınızı açıp bu servisin 100 kat trafik aldığında nasıl evrileceğini kendi kendinize anlatın ve kaydı dinleyin. Bir sonraki derste, mülakatlara hiç başvurmadan bile kapınızı çaldıracak açık kaynak, teknik yazarlık ve kişisel marka stratejilerini ele alacağız.

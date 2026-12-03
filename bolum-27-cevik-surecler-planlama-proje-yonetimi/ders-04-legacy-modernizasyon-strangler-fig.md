# Bölüm 27 — Ders 4: Eski (Legacy) Sistemleri Modernize Etmek: Strangler Fig Stratejisi

Bir yazılımcının kariyerinde en tehlikeli hayal şudur: *"Bu 10 yıllık eski monoliti bırakalım, 6 ayda tertemiz sıfırdan yazalım."* Kulağa harika gelir. Yeni bir Git reposu, sıfır teknik borç, tertemiz Java 25 ve Spring Boot 4.0… Ta ki 14. aya gelip şu gerçekle yüzleşene kadar: Eski sistem bu arada durmamıştır; iş birimleri hâlâ yeni vergi kuralları ve kampanyalar eklemektedir. Yeni sistem ise eski sistemin yıllar içinde biriktirdiği binlerce görünmez uç durumu (edge case) yakalamaya çalışırken nefes nefese kalmıştır. Sonuç? **Big Bang Rewrite** iptal edilir, milyonlarca dolar çöpe gider.

Martin Fowler bu felakete karşı çözümü doğadan ödünç aldı: Avustralya yağmur ormanlarındaki **boğucu incir ağacı (Strangler Fig)**. Bu ağaç, yaşlı bir ağacın dallarında filizlenir, köklerini yavaş yavaş toprağa salar ve yıllar içinde eski ağacın yerini tamamen alır — ormanın dengesi bir gün bile bozulmadan.

Ders 2'de riski erkenden küçük dilimlerle öldürmekten, Ders 3'te ise mimari kararları ADR'lerle kayıt altına almaktan söz etmiştik. Bu derste, uçağın motorlarını havada değiştirme sanatı olan **Strangler Fig Stratejisi**ni modern Java, Virtual Threads ve güvenli veri geçiş desenleriyle inceleyeceğiz.

## Big Bang Rewrite Neden Ölümcüldür? Strangler Fig'in 3 Adımı

Eski bir kod tabanına baktığınızda gördüğünüz o "çirkin" `if (country.equals("TR") && year < 2019)` blokları kötü mühendislik değil, **para kazandıran ve canlı ortamda hayatta kalmış iş bilgisidir**. Sıfırdan yazdığınızda bu kuralların yarısını unutursunuz.

Strangler Fig stratejisi ise sistemi tek seferde yıkmak yerine **üç kontrollü adımda** dönüştürür:

1. **Araya Gir (Intercept):** İstemciler ile eski sistem arasına bir yönlendirme katmanı (API Gateway, Reverse Proxy veya Spring Boot Facade) koyun. İstemciler artık arka planda kimin cevap verdiğini bilmemelidir.
2. **Bir Dilimi Modernize Et ve Gölgede Doğrula (Shadow / Dark Launch):** Tüm sistemi değil, tek bir bağımsız yeteneği (örneğin *Fatura Hesaplama* veya *Fiyatlandırma*) yeni serviste yazın. Gerçek production trafiğini arka planda yeni servise de kopyalayıp eski ve yeni yanıtları karşılaştırın.
3. **Trafiği Kaydır ve Eski Kodu Öldür (Cutover & Retire):** Farklar sıfıra indiğinde trafiği `%1 → %10 → %50 → %100` şeklinde yeni servise aktarın. Ve en kritik adım: **Eski kodu silin!**

```text
                        ┌─────────────────────────────────────────┐
                        │  API Gateway / Strangler Facade         │
[İstemci] ──(HTTP/3)──► │  (Feature Flag + Shadow Diff Engine)    │
                        └───────────┬──────────────────┬──────────┘
                                    │                  │
                     Canlı Yanıt    │                  │ Asenkron Gölge Trafik
                     (veya %90)     ▼                  ▼ (Virtual Thread, %100 Diff)
                        ┌───────────────────┐  ┌───────────────────────────┐
                        │  Legacy Monolit   │  │ Yeni Spring Boot 4 Servis │
                        │  (Yavaşça Küçülür)│  │ (Parite %100 → Trafik Al) │
                        └───────────────────┘  └───────────────────────────┘
```

> **Altın Kural:** Modernizasyon projelerinde başarı kriteri "yeni kodu canlıya almak" değil, **"eski kodu güvenli biçimde kapatıp silebilmek"**tir. Eski kodu silmezseniz, artık bakımını yaptığınız bir değil iki sisteminiz var demektir.

## Modernizasyon Desenleri: Trafik, Kod ve Veritabanı

Strangler Fig sadece HTTP yönlendirmesinden ibaret değildir. En zor savaş genellikle **kodun içinde** ve **veritabanında** verilir. Doğru katmanda doğru deseni seçmek hayat kurtarır:

| Desen | Katman | Ne Zaman Kullanılır? | Geri Alma (Rollback) |
| :--- | :--- | :--- | :--- |
| **Strangler Routing (API Gateway)** | Ağ / HTTP | Dışa açık REST/gRPC endpoint'lerini yeni servise taşırken | Çok kolay (routing kuralını geri al) |
| **Branch by Abstraction** | Kod İçi | Monolit içindeki bir modülü veya kütüphaneyi değiştirirken | Çok kolay (feature flag kapat) |
| **Shadow Traffic / Dark Launch** | Trafik & Doğrulama | Karmaşık hesaplama/iş kuralında %100 parite kanıtlamak için | Risk yok (kullanıcı eski cevabı görür) |
| **Expand-Contract + CDC (Debezium)** | Veritabanı | Eski tablodan yeni servisin kendi veritabanına geçerken | Orta (çift yazma veya CDC durdurulur) |

Veritabanı katmanında **Paylaşımlı Veritabanı (Shared Database)** tuzağına düşmeyin. Yeni servisinizin kendi veritabanı şemasına ihtiyacı varsa, **Expand-Contract** desenini kullanın: Önce yeni şemayı ekleyin (Expand), Debezium/CDC veya Outbox ile eski tablodaki değişiklikleri yeni veritabanına akıtın, okumaları yeni tarafa geçirin, en sonunda eski kolon/tabloyu kaldırın (Contract).

## Java 25 & Spring Boot ile Gölge Trafik (Shadow Traffic) Doğrulayıcısı

"Yeni yazdığımız fiyatlandırma servisi eski sistemle birebir aynı sonucu veriyor mu?" sorusuna tahminle değil, **gerçek üretim trafiğiyle** cevap verin.

Aşağıdaki Spring Boot 4.0 + Java 25 örneği, **Virtual Threads** (`Executors.newVirtualThreadPerTaskExecutor()`) kullanarak kullanıcıyı milisaniye bile bekletmeden yeni servisi gölgede çağırır, sonuçları kıyaslar ve herhangi bir uyuşmazlığı Micrometer/OpenTelemetry üzerinden anında raporlar:

```java
package dev.bible.legacy.strangler;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.util.Objects;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public record PriceRequest(String sku, String customerTier, int quantity) {}
public record PriceQuote(BigDecimal totalAmount, String currency, BigDecimal taxAmount) {}

public interface PricingEngine {
    PriceQuote calculate(PriceRequest request);
}

@Service
public class StranglerPricingFacade {

    private static final Logger log = LoggerFactory.getLogger(StranglerPricingFacade.class);

    private final PricingEngine legacyEngine;
    private final PricingEngine modernEngine;
    private final FeatureFlagClient featureFlags;
    private final ExecutorService shadowExecutor = Executors.newVirtualThreadPerTaskExecutor();
    private final Counter parityMatchCounter;
    private final Counter parityMismatchCounter;
    private final Counter shadowErrorCounter;

    public StranglerPricingFacade(
            PricingEngine legacyEngine,
            PricingEngine modernEngine,
            FeatureFlagClient featureFlags,
            MeterRegistry registry) {
        this.legacyEngine = legacyEngine;
        this.modernEngine = modernEngine;
        this.featureFlags = featureFlags;
        this.parityMatchCounter = registry.counter("strangler.pricing.parity", "result", "match");
        this.parityMismatchCounter = registry.counter("strangler.pricing.parity", "result", "mismatch");
        this.shadowErrorCounter = registry.counter("strangler.pricing.shadow_error");
    }

    public PriceQuote calculatePrice(PriceRequest request) {
        // 1. Cutover tamamlandıysa doğrudan yeni motoru kullan
        if (featureFlags.isEnabled("pricing.modern.primary", request.customerTier())) {
            return modernEngine.calculate(request);
        }

        // 2. Birincil yanıt hâlâ güvenli Legacy motordan gelir
        PriceQuote legacyQuote = legacyEngine.calculate(request);

        // 3. Shadow modu açıksa yeni motoru Virtual Thread üzerinde ateşle ve kıyasla
        if (featureFlags.isEnabled("pricing.modern.shadow", request.sku())) {
            shadowExecutor.submit(() -> verifyParity(request, legacyQuote));
        }

        return legacyQuote;
    }

    private void verifyParity(PriceRequest request, PriceQuote legacyQuote) {
        try {
            PriceQuote modernQuote = modernEngine.calculate(request);
            if (Objects.equals(legacyQuote, modernQuote)) {
                parityMatchCounter.increment();
            } else {
                parityMismatchCounter.increment();
                log.warn("Parite uyuşmazlığı! sku={} legacy={} modern={}",
                        request.sku(), legacyQuote, modernQuote);
            }
        } catch (Exception ex) {
            shadowErrorCounter.increment();
            log.error("Shadow motor çağrısı başarısız: sku={}", request.sku(), ex);
        }
    }
}
```

Bu desenin zarafeti şuradadır: Bir hafta boyunca milyonlarca gerçek istekte `strangler.pricing.parity{result="mismatch"}` sıfır gösteriyorsa, artık elinizde yöneticilere ve kendinize gösterebileceğiniz **matematiksel kanıt** vardır. Artık `pricing.modern.primary` bayrağını önce `%5`, sonra `%50`, sonra `%100` yapıp rahatça uyuyabilirsiniz.

> **Mühendis Notu:** Shadow trafiği sadece **idempotent (yan etkisiz)** okuma/hesaplama işlemlerinde doğrudan kullanın. Kredi kartı çekimi veya SMS gönderimi gibi yan etkili işlemlerde, yeni servise "dry-run" modu eklemezseniz müşteriden iki kez para çekersiniz!

## Gerçek Hayatta Ne Zaman Patlar?

Strangler Fig kâğıt üstünde kusursuzdur; ama sahada şu dört hatada tökezler:

1. **Yarım Boğulmuş İncir (Half-Strangled Monolith):** Modernizasyona büyük hevesle başlanır, kolay 2–3 uç nokta yeni servise taşınır, sonra şirket önceliği değişir ve proje yarım kalır. Ortada ne ölen bir monolit ne de tam bir yeni mimari vardır — sadece iki kat operasyon yükü!
2. **Karakterizasyon Testi Olmadan AI ile Çeviri:** 2027'de *"Agentic Coding ajanına verelim, şu 20.000 satırlık legacy modülü Spring Boot 4'e çevirsin"* cazibesi büyüktür. Ancak önce eski sistemin mevcut davranışını kilitleyen **karakterizasyon (golden master) testleri** yazmazsanız, yapay zekâ sessizce iş kurallarını bozabilir.
3. **Sadece En Kolay Parçadan Başlamak (Ama En Değerli Parçayı Ertelemek):** İlk dilim öğrenmek için küçük ve güvenli olmalıdır; ama ikinci ve üçüncü dilim mutlaka **en çok değişen veya en çok acı veren** (high-churn) alan olmalıdır. Yoksa iş birimi aylarca hiçbir fayda görmez ve bütçeyi keser.
4. **Cutover Sonrası Temizlik Yapmamak:** Trafik %100 yeni servise geçtikten sonra `StranglerPricingFacade` içindeki eski kod, feature flag ve legacy veritabanı bağlantısı 30 gün içinde silinmelidir.

## Özet ve Altın Kurallar

- **Big Bang Rewrite'tan kaçının:** Eski sistemin karmaşıklığı yılların gerçek iş bilgisidir; onu tek seferde yıkmak yerine dilim dilim değiştirin.
- **Strangler Fig üçlüsünü uygulayın:** Araya gir → Gölge trafikle (Shadow) pariteyi kanıtla → Trafiği kademeli kaydır ve eski kodu sil.
- **Veritabanını unutmayın:** Paylaşımlı veritabanı bağımlılığını Expand-Contract ve CDC/Outbox desenleriyle adım adım koparın.
- **Kanıta dayalı geçiş yapın:** Virtual Threads ile maliyetsiz gölge doğrulama çalıştırın; parite %100 olmadan tam geçiş (cutover) yapmayın.

## Pratik Görev

Çalıştığınız sistemdeki (veya hayali bir e-ticaret monolitindeki) en çok şikâyet edilen eski modülü seçin. Şu 4 maddelik **Strangler Fig Geçiş Planını** 1 sayfalık bir ADR (Ders 3'teki şablonla) olarak yazın:

1. **İlk Dikey Dilim:** Hangi tek endpoint veya iş kuralı ilk olarak dışarı alınacak ve neden?
2. **Parite Stratejisi:** Eski ve yeni çıktıyı nasıl kıyaslayacaksınız? Yan etki (ör. e-posta, ödeme) varsa nasıl izole edeceksiniz?
3. **Veri Geçişi:** Hangi tablolar okunuyor/yazılıyor? Expand-Contract adımları neler?
4. **Emeklilik Tarihi (Sunset Date):** Trafik %100 yeni servise geçtikten kaç gün sonra eski kod ve feature flag silinecek?

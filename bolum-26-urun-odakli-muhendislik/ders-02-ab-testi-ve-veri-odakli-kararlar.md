# Bölüm 26 — Ders 2: Kullanıcı Araştırması, A/B Testi ve Veri Odaklı Ürün Kararları

Toplantı odasındaki o tanıdık sahneyi gözünde canlandır: Bir saat boyunca "Ödeme sayfasındaki butonu yeşil mi yapalım, yoksa tek adımlı forma mı geçelim?" tartışması dönüyor. Herkesin çok güçlü bir fikri var, kimsenin tek satır verisi yok. Sonunda odadaki **HiPPO** (*Highest Paid Person's Opinion* — En Yüksek Maaşlı Kişinin Fikri) konuşur: *"Bence tek adımlı form daha modern, öyle yapalım."* Herkes başını sallar, iki sprint kod yazılır, canlıya alınır ve kimse gerçekten işe yarayıp yaramadığını bilmez.

Ders 1'de gerçek problemi kazmayı ve kodun içine iş telemetrisi gömmeyi gördük. Şimdi bir sonraki kritik soruya geliyoruz: **Elindeki hipotezi tahminle değil, kanıtla nasıl doğrularsın?**

## Nitel + Nicel: Kullanıcı Araştırması Olmadan A/B Testi Kör Uçuştur

Veri odaklı olmak, sadece grafiklere bakıp "A/B testi açalım" demek değildir. Mühendislerin sık düştüğü bir yanılgı, nicel veriyi (sayıları) her şey sanıp nitel araştırmayı (insanlarla konuşmayı) "tasarımcı işi" diye kenara itmektir. Oysa ikisi birbirini tamamlar:

- **Nicel veri (Analitik, A/B Testi)** sana **NE** olduğunu söyler: *"Kullanıcıların %44'ü kayıt formunun 2. adımında sayfayı kapatıyor."*
- **Nitel araştırma (Kullanıcı görüşmesi, oturum kaydı, destek biletleri)** sana **NEDEN** olduğunu söyler: *"2. adımda telefon numarası istediğimizde kullanıcılar spam SMS korkusuyla kaçıyor."*

Hangi durumda hangi aracı seçeceğini netleştirelim:

| Yöntem | Tür | Ne Zaman Kullanılır? | Güçlü Yanı | Kör Noktası |
| :--- | :--- | :--- | :--- | :--- |
| **Kullanıcı Görüşmesi (5–8 kişi)** | Nitel | Problemi ve motivasyonu anlamak için en başta | "Neden?" sorusuna derin yanıt verir | Kullanıcılar bazen *yaptıklarını* değil, *yapmak istediklerini* anlatır |
| **Oturum Kaydı & Destek Logları** | Nitel / Hibrit | Sürtünme (friction) noktalarını hızla görmek için | Gerçek kullanıcı davranışını filtresiz gösterir | İstatistiksel genelleme yapılamaz |
| **Sahte Kapı (Fake Door) Testi** | Nicel | Kodu yazmadan talebi ölçmek için | Sıfır backend maliyetiyle ilgiyi test eder | Çok sık yapılırsa kullanıcı güvenini zedeler |
| **A/B Testi (Kontrollü Deney)** | Nicel | İki somut çözüm arasında nedensellik kurmak için | Gerçek iş etkisini matematiksel güvenle ölçer | Düşük trafikli ürünlerde anlamlı sonuç üretmez |

> **Altın Kural:** Aylık 500 aktif kullanıcısı olan bir B2B üründe A/B testi yapmaya kalkma; istatistiksel anlamlılığa ulaşman 2029'u bulur. Düşük trafikte 5 gerçek müşteriyle 20 dakikalık ekran paylaşımı yapmak, her türlü A/B testinden on kat daha hızlı ve değerlidir.

## Mühendislik Gözüyle A/B Testi Mimarisi: Deterministik Bucketing

Yeterli trafiğe ulaştığında A/B testi devreye girer. Peki bir backend mühendisi olarak A/B testini nasıl doğru kurarsın? İlk kural: **Asla `ThreadLocalRandom` veya `Math.random()` kullanma!** Rastgele atama yaparsan, kullanıcı sayfayı yenilediğinde bir A varyantını bir B varyantını görür; hem deneyimin canına okursun hem de veriyi çöp edersin.

Bunun yerine **deterministik bucketing** (aynı `userId + experimentKey` ikilisi her zaman aynı dilime düşer) ve 2027'de standartlaşan **OpenFeature** benzeri vendor-agnostic bir flag soyutlaması kullanmalısın. Akış şöyle görünür:

```text
  [HTTP İsteği: userId=u_8492]
              │
              ▼
  ┌──────────────────────────────────────────┐
  │ Deterministic Bucketer / OpenFeature     │
  │ hash("checkout_v2:" + userId) % 100      │
  └───────────────────┬──────────────────────┘
            ┌─────────┴─────────┐
            ▼ (0..49)           ▼ (50..99)
     [Variant: CONTROL]   [Variant: ONE_CLICK]
            │                   │
            └─────────┬─────────┘
                      ▼
       [Exposure Event + OpenTelemetry]  <-- Sadece kullanıcı varyantı
       (experiment, variant, anonUserId)     gerçekten gördüğünde!
                      │
                      ▼
       [Dönüşüm + Guardrail Analizi]
```

Şimdi bunu modern Java (21–25) ve Spring Boot 3.4+/4.0 ile temiz, test edilebilir ve KVKK/GDPR uyumlu (PII içermeyen) bir şekilde nasıl yazdığımıza bakalım:

```java
package com.bible.experiment;

import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.stereotype.Service;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.HexFormat;

public sealed interface CheckoutVariant permits CheckoutVariant.Control, CheckoutVariant.OneClick {
    String name();

    record Control() implements CheckoutVariant {
        @Override public String name() { return "control"; }
    }

    record OneClick(boolean showTrustBadge) implements CheckoutVariant {
        @Override public String name() { return "one_click"; }
    }
}

@Service
public class ExperimentService {

    private static final String EXPERIMENT_KEY = "checkout_flow_2027_q1";
    private final MeterRegistry meterRegistry;

    public ExperimentService(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
    }

    public CheckoutVariant assignCheckoutVariant(String anonymousUserId) {
        int bucket = computeDeterministicBucket(EXPERIMENT_KEY, anonymousUserId);
        // %50 Control, %50 OneClick — aynı kullanıcı her zaman aynı varyantı görür
        return (bucket < 50)
                ? new CheckoutVariant.Control()
                : new CheckoutVariant.OneClick(true);
    }

    /**
     * Sadece kullanıcı ilgili UI/akışa gerçekten maruz kaldığında çağrılmalıdır.
     * PII (e-posta, ad-soyad, telefon) ASLA telemetri etiketlerine basılmaz.
     */
    public void recordExposure(CheckoutVariant variant) {
        meterRegistry.counter("experiment.exposure",
                "experiment", EXPERIMENT_KEY,
                "variant", variant.name()
        ).increment();
    }

    private int computeDeterministicBucket(String experimentKey, String subjectId) {
        try {
            var digest = MessageDigest.getInstance("SHA-256");
            byte[] hash = digest.digest((experimentKey + ":" + subjectId).getBytes(StandardCharsets.UTF_8));
            // İlk 4 byte'ı pozitif int'e çevirip 0..99 aralığına indirge
            int raw = ((hash[0] & 0x7F) << 24)
                    | ((hash[1] & 0xFF) << 16)
                    | ((hash[2] & 0xFF) << 8)
                    | (hash[3] & 0xFF);
            return raw % 100;
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException("SHA-256 unavailable", e);
        }
    }
}
```

Kodun içindeki `recordExposure` ayrımına dikkat et. Sayfanın en altındaki bir ödeme butonunu test ediyorsan, atamayı (`assignCheckoutVariant`) controller'da yapabilirsin ama `recordExposure` olayını ancak kullanıcı o bileşeni gerçekten gördüğünde (veya ilgili endpoint'e ulaştığında) kaydetmelisin.

> **Altın Kural:** A/B testinde "atama" (assignment) ile "maruz kalma" (exposure) aynı şey değildir. Deneye konu olan özelliği hiç görmeyen kullanıcıları analize dahil edersen, gerçek etkiyi gürültüyle sulandırır ve kazanan bir özelliği "etkisiz" sanıp çöpe atarsın.

## Guardrail Metrikleri: Dönüşümü Artırırken Ürünü Yakmamak

Tek bir metriğe (örneğin "Sepetten Ödemeye Geçiş Oranı") tapmak tehlikelidir. Diyelim ki "Tek Tıkla Abonelik" varyantı dönüşümü **%18** artırdı. Şampanyaları patlatmadan önce şu **Guardrail (Korkuluk) Metriklerine** bakmak zorundasın:

- **İş Sağlığı:** 7 gün içindeki iptal / iade (chargeback) oranı arttı mı? Müşteri destek biletleri patladı mı?
- **Sistem Sağlığı:** Yeni akış p95 yanıt süresini 120 ms'den 650 ms'ye mi çıkardı? Ödeme sağlayıcısı hata oranı yükseldi mi?
- **FinOps / Maliyet:** Dönüşüm %2 arttı ama AI öneri motoru yüzünden istek başına maliyet 5 katına mı çıktı?

Eğer tek tıkla abonelik dönüşümü %18 artırırken iade oranını %40 patlatıyorsa, aslında daha fazla satış yapmamış, sadece kullanıcıyı yanlışlıkla abone edip sinirlendirmişsindir. İyi tasarlanmış her deneyin **1 Ana Metriği (Primary Metric)** ve **2–3 Guardrail Metriği** vardır.

> **Mühendis Notu:** İstatistiksel anlamlılık (`p < 0.05`) ile **pratik anlamlılığı** asla karıştırma. 5 milyon kullanıcıda %0,09'luk bir artış istatistiksel olarak "anlamlı" çıkabilir; ama o özelliğin kod karmaşıklığı ve bakım maliyeti getirisinden büyükse, o deneyi cesurca kapatıp kodu silmelisin.

## Gerçek Hayatta Ne Zaman Patlar?

A/B testleri ve veri odaklı karar süreçleri sahada en çok şu dört tuzakta patlar:

1. **Erken Dikizleme (Peeking Problem):** Testi açtığının 2. gününde panoda "+%14 artış!" görüp heyecanla deneyi bitirmek. Hafta içi ve hafta sonu kullanıcı davranışı farklıdır; ayrıca mevcut kullanıcılar yeni bir arayüze sırf merak ettikleri için ilk gün tıklayabilir (*Novelty Effect*). Deney süresini ve örneklem büyüklüğünü test başlamadan kilitle (genellikle en az 1–2 tam hafta).
2. **SRM (Sample Ratio Mismatch):** Trafiği 50/50 böldüğünü sanıyorsun ama gelen veri 54/46! Bu durumda sakın sonuçları yorumlama; hemen dur. Ya CDN/cache katmanın A varyantını önbelleğe alıp herkese dağıttı, ya bot trafiği bir tarafa yığıldı ya da bucketing fonksiyonunda bir bug var. SRM varken çıkan sonuç geçersizdir.
3. **Veri Bahaneliliği (p-Hacking):** Ana metrikte fark çıkmayınca *"Peki sadece Salı günleri iOS 20 kullanan İzmir'deki kullanıcılara bakalım, bak orada %9 artış var!"* diye veriyi itiraf ettirene kadar işkence etmek. Yeterince alt kırılıma bakarsan şans eseri her zaman bir yerde anlamlı görünen bir sayı bulursun.
4. **Çöp Flag Mezarlığı:** Deney bittikten ve B varyantı kazandıktan sonra `if (variant instanceof OneClick)` dallarını koddan temizlememek. Altı ay sonra kod tabanın ölü deney dallarıyla dolu bir mayın tarlasına döner; deney kapanırken temizlik bileti de aynı gün açılmalıdır.

## Özet ve Altın Kurallar

- **Nitel "neden", nicel "ne" der:** Sadece grafiklere bakarak kör uçma; kullanıcı görüşmeleriyle hipotez üret, deneylerle doğrula.
- **Deterministik bucketing şarttır:** Kullanıcı deneyimi tutarlı olmalı; OpenFeature gibi standartlarla flag yönetimini iş mantığından ayır.
- **Guardrail olmadan deney açma:** Ana metriği yükseltirken iade oranını, p95 gecikmesini veya teknik borcu patlatan bir "kazanan" aslında kayıptır.
- **SRM ve erken dikizlemeye dikkat:** 50/50 beklediğin trafik kayıyorsa önce mühendisliğini kontrol et, deney süresini önceden belirle.
- **Kazananı kalıcı yap, kaybedeni sil:** Bitmiş deneylerin kodunu temizlemek, yeni deney yazmak kadar önemlidir.

## Pratik Görev

Ekibin, e-ticaret uygulamasındaki ürün detay sayfasına **"Yapay Zekâ ile Beden/Uyum Tahmini"** özelliği eklemek istiyor. Şu adımları tasarla ve kodla:

1. **Deney Tasarımı:** Bu özellik için **1 Ana Metrik** (ör. sepete ekleme veya satın alma dönüşümü) ve en az **2 Guardrail Metriği** (ör. beden kaynaklı iade oranı, p95 sayfa yüklenme süresi veya LLM API maliyeti) belirle.
2. **Spring Boot Implementasyonu:** Yukarıdaki `ExperimentService` yapısını temel alarak, kullanıcıyı `CONTROL` (%50), `AI_SIZE_HINT` (%40) ve `AI_SIZE_HINT_WITH_CONFIDENCE` (%10) varyantlarına deterministik olarak ayıran bir Java 21+ `sealed interface` ve servis sınıfı yaz.
3. **Birim Testi:** Aynı `anonymousUserId` için 1.000 çağrıda daima aynı varyantın döndüğünü ve 10.000 farklı rastgele ID üretildiğinde dağılımın beklenen 50/40/10 oranlarına ±%2 toleransla uyduğunu doğrulayan bir JUnit 5 testi ekle (SRM koruması!).

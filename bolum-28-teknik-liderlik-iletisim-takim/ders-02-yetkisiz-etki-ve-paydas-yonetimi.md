# Bölüm 28 — Ders 2: Yetkisiz Etki (Influence Without Authority) ve Paydaş Yönetimi

Ders 1'de gördüğümüz gibi, Staff ve Principal seviyeye geçtiğinde artık tek başına en hızlı kod yazan kişi olmak yetmez; etki alanın üç-beş takıma yayılır. İşte o noktada yüzüne soğuk bir gerçek çarpar: **Kimse sana doğrudan raporlamıyor.** Ne Ürün Müdürü'ne (PM) emir verebilirsin, ne başka bir takımın sprint'ine zorla iş sokabilirsin, ne de CFO'ya *"Bu çeyrek iki hafta teknik borç ödeyeceğiz, nokta"* diyebilirsin.

Yetkin yok ama sorumluluğun büyük. İlk refleks genelde şu olur: Harika bir teknik sunum hazırlar, 15 kişilik mimari toplantısında *"Arkadaşlar, PostgreSQL bağlantılarımız şişiyor ve Spring Boot 4.0 + Virtual Threads geçişi şart!"* dersin. Sonuç? PM saatine bakar, başka bir takımın Tech Lead'i savunmaya geçer ve karar "bir sonraki çeyreğe" ertelenir.

Hoş geldin: **Yetkisiz Etki (Influence Without Authority)** sanatına. Bu bir manipülasyon ya da ofis politikası oyunu değil; doğru teknik kararların, farklı önceliklere sahip insanlar arasında gerçek bir iş birliğiyle hayata geçmesini sağlama becerisidir.

## Etki Bankacılığı: Önce Güven Yatır, Sonra Çek

İnsanlar, sadece haklı olduğun için seni dinlemez; **onların dünyasını anladığına güvendikleri için** seni dinler. Bunu bir banka hesabı gibi düşün: Başka bir takımdan veya paydaştan bir şey istemeden önce, onların hesabına düzenli olarak güven yatırmalısın.

Güven üç kanaldan birikir:
1. **Teknik Güvenilirlik:** Geçmişte verdiğin sözleri tuttun mu? Önerdiğin mimariler prod'da ayakta kaldı mı?
2. **Empati ve Bağlam:** Karşındakinin KPI'ını biliyor musun? PM'in yıl sonu dönüşüm hedefi varken ona "kodumuz çok çirkinleşti" dersen farklı diller konuşursunuz.
3. **Sürprizsiz İletişim (Pre-alignment):** Büyük kararlar asla 15 kişilik toplantılarda *ilk kez* duyurulmaz.

```text
[Klasik Hata: Sürpriz Toplantı]
  RFC Yaz ──▶ 15 Kişilik Toplantıda Aç ──▶ Savunma / Egosal Direnç ──▶ Kilitlenme

[Staff Yaklaşımı: Ön Hizalama (Pre-alignment)]
  1:1 Kahve / Taslak Paylaşımı (PM, CISO, Diğer Lead'ler)
        │
        ├──▶ İtirazları erken topla, taslağı birlikte iyileştir
        ├──▶ Şüpheci paydaşı "ortak yazar" yap
        ▼
  Büyük Toplantı ──▶ Sürpriz Yok ──▶ 10 Dakikada Onay ve Aksiyon
```

> **Altın Kural:** Toplantı odasına girdiğinde en kritik paydaşların fikrini zaten bilmiyorsan, o toplantıya hazırlıksız girmişsin demektir. Büyük kararlar toplantıdan *önce* 1:1 görüşmelerde olgunlaşır, toplantıda sadece resmileşir.

## Çok Dilli Mühendis: Paydaş Çeviri Matrisi

Teknik mühendislerin en sık yaptığı hata, herkesle **derleyici diliyle** konuşmaktır. Oysa şirketteki her paydaş aynı gerçeğe farklı bir mercekten bakar. Senin işin, teknik gerçeği eğip bükmeden karşındakinin değer diline çevirmektir.

| Paydaş | Neyi Önemsiyor? | Etkisiz Mühendis Cümlesi | Etkili Çeviri (Değer Dili) |
| :--- | :--- | :--- | :--- |
| **Ürün Müdürü (PM)** | Hız, dönüşüm oranı, müşteri memnuniyeti | *"Ödeme servisinde teknik borç birikti, refactor lazım."* | *"Ödeme p99 gecikmesi 1.8 saniyeyi aştığında sepet terk oranı %6 artıyor. 1 sprintlik iyileştirmeyle aylık dönüşümü kurtarıyoruz."* |
| **CFO / FinOps** | Birim maliyet, bulut bütçesi, öngörülebilirlik | *"JVM bellek profilini ve cache katmanını yenilemeliyiz."* | *"Java 25 + Virtual Threads ve akıllı önbellekle Kubernetes pod sayısını %30 azaltıp yılda 140 bin dolar tasarruf edeceğiz."* |
| **CISO / Hukuk** | Risk, regülasyon, veri ihlali maliyeti | *"OAuth 2.1 ve Passkeys çok modern, geçelim."* | *"Passkeys'e geçerek kimlik avı kaynaklı hesap ele geçirme riskini sıfırlıyor, EU AI Act ve KVKK denetimine hazır hale geliyoruz."* |
| **Diğer Takım Lead'i** | Kendi sprint hızı, bakım yükü, on-call huzuru | *"Sizin API'niz bizim sözleşmemizi bozuyor, düzeltin."* | *"Sözleşme testini Testcontainers ile ortaklaştıralım; gece 02:00'de ikimizin de pager'ı susmuş olsun."* |

## Fikirle Değil, İş Etkisi Verisiyle Masaya Oturmak

Paydaş yönetiminde en güçlü silahın **duygusuz, net ve iş diline bağlanmış veridir**. Bir PM'i *"Bu legacy ödeme servisini acil modernize etmeliyiz"* diyerek ikna edemeyebilirsin. Ama elinde son iki haftanın prod verisi varsa ve *"Yavaş yanıtlar yüzünden bu hafta tam 184 bin TL'lik sepet risk altına girdi"* diyebiliyorsan, o iş ertesi gün yol haritasının en tepesine çıkar.

Peki bunu modern bir Spring Boot 4.0 / Java 25 uygulamasında nasıl yaparsın? Teknik metrikleri (gecikme, hata) doğrudan **iş etkisi metriklerine** çeviren küçük bir OpenTelemetry/Micrometer katmanı ekleyerek! Aşağıdaki örnek, ödeme akışındaki yavaşlık ve hataları hem teknik hem de iş paydaşlarının anlayacağı şekilde ölçer:

```java
package com.acme.checkout.telemetry;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.DistributionSummary;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.Duration;

@Component
public class BusinessImpactTelemetry {

    private static final Duration SLA_THRESHOLD = Duration.ofMillis(800);
    private final MeterRegistry registry;

    public BusinessImpactTelemetry(MeterRegistry registry) {
        this.registry = registry;
    }

    public sealed interface CheckoutOutcome permits Completed, Degraded, Failed {}
    public record Completed(BigDecimal amount, Duration latency) implements CheckoutOutcome {}
    public record Degraded(BigDecimal amount, Duration latency, String reason) implements CheckoutOutcome {}
    public record Failed(BigDecimal amount, String errorCode) implements CheckoutOutcome {}

    public void record(CheckoutOutcome outcome, String paymentProvider) {
        switch (outcome) {
            case Completed(var amount, var latency) when latency.compareTo(SLA_THRESHOLD) > 0 ->
                recordRevenueAtRisk(amount, paymentProvider, "slow_checkout_sla_breach");

            case Completed _ ->
                Counter.builder("checkout.orders.healthy")
                    .tag("provider", paymentProvider)
                    .register(registry)
                    .increment();

            case Degraded(var amount, _, var reason) ->
                recordRevenueAtRisk(amount, paymentProvider, reason);

            case Failed(var amount, var errorCode) ->
                recordRevenueAtRisk(amount, paymentProvider, "failed_" + errorCode);
        }
    }

    private void recordRevenueAtRisk(BigDecimal amount, String provider, String cause) {
        DistributionSummary.builder("checkout.revenue.at_risk")
            .baseUnit("TRY")
            .tag("provider", provider)
            .tag("cause", cause)
            .register(registry)
            .record(amount.doubleValue());
    }
}
```

Bu kodun güzelliğine bak: Kimseyle saatlerce "gecikme önemli mi, değil mi?" tartışması yapmıyorsun. Java 25'in `sealed interface` ve pattern matching gücüyle tüm sonuçları tip güvenli şekilde modelliyor, Micrometer üzerinden Grafana panosuna **"Yavaş Ödeme Kaynaklı Risk Altındaki Ciro (TRY)"** grafiğini koyuyorsun. Ertesi hafta PM o grafiği gördüğünde, refactoring talebini senden önce kendisi savunmaya başlar.

İkinci büyük teknik kozun ise **riski küçültmek**tir. Paydaşlar genelde değişimden değil, *geri dönülemez riskten* korkar. Bir öneriyi *"Tüm sistemi 3 ayda değiştirelim"* diye sunmak yerine, Spring Boot özellik bayrakları (Feature Flags) veya *shadow mode* (karanlık lansman) ile *"Önce trafiğin %5'inde yeni Spring AI + pgvector arama motorunu açalım, dönüşüm düşerse 10 saniyede kapatalım"* dediğinde, "Hayır" demek neredeyse imkânsızlaşır.

> **Mühendis Notu:** Paydaşların çoğu "hayır" dediğinde aslında fikrine değil, **belirsizliğe ve patlama yarıçapına (blast radius)** hayır diyordur. Önerini küçük, ölçülebilir ve geri alınabilir bir deneye çevirirsen, direncin %80'i kendiliğinden erir.

## Sık Yapılan Hatalar ve Tuzaklar

Yetkisiz etki kurmaya çalışırken tecrübeli mühendislerin bile sık düştüğü tuzaklar şunlardır:

- **Haklı Olmayı Etkili Olmaya Tercih Etmek:** Toplantıda bir başka takımın mimarisini herkesin önünde "çürütüp" entelektüel zafer kazanabilirsin; ama o gün bir müttefik kaybeder ve sonraki altı ay boyunca her PR'da sessiz dirençle karşılaşırsın.
- **Yöneticiye Şikâyet (Escalation) Refleksi:** Anlaşamadığın her konuda hemen VP'ye veya Engineering Manager'a koşmak, kendi etki sermayeni hızla tüketir. Escalation bir iletişim aracı değil, tüm rasyonel yollar tükendiğinde kullanılan son çaredir.
- **Kendi Çözümüne Aşık Olmak:** Paydaştan gelen geri bildirimi "beni anlamıyorlar" diye reddetmek yerine, tasarımını güçlendirecek bir kısıt (constraint) olarak gör. En güçlü itirazı yapan kişiyi RFC'nin inceleyicisi yapmak, onu sıkı bir destekçiye dönüştürür.
- **Takipsiz Bırakmak (Fire and Forget):** Harika bir karar alındıktan sonra uygulamayı sahipsiz bırakmak güven hesabını sıfırlar. Karar sonrası ilk sonuçları (örneğin FinOps tasarrufunu veya düşen p99 gecikmesini) paydaşlarla paylaşarak döngüyü kapat.

## Özet ve Altın Kurallar

- **Önce güven yatır:** Başkalarının acısını çözmeden ve bağlamını anlamadan onlardan öncelik değişikliği isteme.
- **Sürpriz yapma, ön hizalama yap:** Kritik paydaşlarla 1:1 görüşüp itirazları toplantıdan önce taslağa yedir.
- **Kendi dilinde değil, paydaşın dilinde konuş:** Teknik borcu; ciro, maliyet, risk veya teslimat hızı cinsinden ifade et.
- **Görüşle değil, ölçülebilir iş verisiyle gel:** OpenTelemetry/Micrometer metriklerini iş KPI'larına bağlamak, saatler süren tartışmaları beş dakikada bitirir.
- **Riski ufalt, geri dönüşü garanti et:** Büyük patlamalı (big-bang) projeler yerine küçük, feature-flag korumalı deneyler öner.

## Pratik Görev

Şu an takımında veya organizasyonunda **yapılması gerektiğine inandığın ama bir türlü önceliklendiremediğin** bir teknik iyileştirme seç (örneğin: Resilience4j devre kesicileri, Java 25/Spring Boot güncellemesi, veritabanı indeks temizliği veya EU AI Act/güvenlik uyumu).

1. **Paydaş Haritası Çıkar:** Bu karardan etkilenecek 3 ana paydaşı (örneğin PM, FinOps/Yönetici, komşu takım Lead'i) yaz ve her biri için *"Neyi önemsiyor?"* ile *"Bu iş yapılmazsa onlar ne kaybeder?"* sorularını ikişer cümleyle yanıtla.
2. **Veri Kancası Tasarla:** Yukarıdaki `BusinessImpactTelemetry` örneğinden ilham alarak, önerdiğin teknik iyileştirmenin iş etkisini kanıtlayacak **tek bir somut Micrometer metriği** (veya kısa bir Spring Boot ölçüm kodu) tasarla ve karar vericiyle yapacağın 15 dakikalık ön hizalama (1:1) görüşmesi için 5 maddelik gündemini hazırla.

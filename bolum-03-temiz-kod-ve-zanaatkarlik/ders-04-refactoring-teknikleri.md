# Bölüm 3 — Ders 4: Refactoring Teknikleri: Çalışan Sistemi Kırmadan İyileştirmek

Ders 1, 2 ve 3'ü okuduktan sonra içinden şu sesin yükseldiğini duyar gibiyim: *"Hepsi harika, ama benim önümde yeşil alan (greenfield) bir proje yok! 2019'dan kalma, tek bir birim testi bile olmayan, 950 satırlık `LegacyInvoiceService` var ve şirket her gün bunun üzerinden milyonlarca lira fatura kesiyor."*

Hoş geldin gerçek dünyaya. Yazılım mühendisliğinin yüzde seksenini sıfırdan kod yazmak değil, **hâlihazırda para kazandıran ama yaşlanmış sistemleri bozmadan iyileştirmek** oluşturur. Genç ve heyecanlı ekiplerin ilk tepkisi genelde *"Bunu çöpe atıp sıfırdan yazalım"* (Big Bang Rewrite) olur. Kıdemli mühendisler ise tarihten bilir: Sıfırdan yeniden yazma projelerinin çoğu ya hiç bitmez ya da eski sistemde 6 yılda öğrenilmiş gizli iş kurallarını (edge-case'leri) yeniden keşfederken şirkete aylar kaybettirir.

**Refactoring**, uçağı yere indirmeden — üstelik yolcular kahvesini dökmeden — motoru küçük, ölçülebilir ve geri alınabilir adımlarla yenileme sanatıdır.

## Güvenlik Ağı Olmadan İpe Çıkma: Characterization Tests

Refactoring'in akademik ama jilet gibi net bir tanımı vardır: **Kodun dışarıdan gözlemlenen davranışını değiştirmeden, iç yapısını iyileştirmek.** Davranışın değişmediğini göz kararıyla anlayamazsın; bunun için otomatik bir güvenlik ağına ihtiyacın var.

Peki dokunacağın eski kodun hiç testi yoksa ne yapacaksın? Michael Feathers'ın klasik tekniği **Characterization Test (Karakterizasyon Testi)** devreye girer. Bu testler kodun *teoride ne yapması gerektiğini* değil, *şu an production'da fiilen ne yaptığını* kilitler. 2027'de Spring Boot 3.4+/4.0 ve **Testcontainers** (`@ServiceConnection`) sayesinde eski bir servisi gerçek PostgreSQL'e karşı dakikalar içinde güvence altına alabilirsin:

```java
@SpringBootTest
@Testcontainers
class LegacyInvoiceCharacterizationTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17-alpine");

    @Autowired
    LegacyInvoiceService invoiceService;

    @ParameterizedTest
    @CsvSource({
        "STANDARD, 1000.00, 1200.00",
        "EXPORT,   1000.00, 1000.00",
        "VIP,      1000.00, 1080.00"
    })
    void locksCurrentBillingBehaviorBeforeRefactoring(String type, BigDecimal net, BigDecimal expectedTotal) {
        BigDecimal actual = invoiceService.calculateTotal(type, net);
        assertThat(actual).isEqualByComparingTo(expectedTotal);
    }
}
```

Artık elinde bir sigorta poliçesi var. İçerideki spagettiyi ne kadar değiştirirsen değiştir, bu testler yeşil kaldığı sürece mevcut müşterilerin faturasını bozmadığından emin olabilirsin.

> **Altın Kural (İki Şapka Kuralı):** Kent Beck'in öğrettiği gibi, çalışırken başında yalnızca **tek bir şapka** olsun. "Refactoring şapkası" takılıyken yeni iş özelliği ekleme; "Feature şapkası" takılıyken alakasız sınıfları yeniden yapılandırma. İkisini aynı Pull Request'te birleştirirsen hem review edilemez bir canavar yaratırsın hem de bir şey kırıldığında sebebini bulamazsın.

## Yüksek Getirili Refactoring Hamleleri (Java 21–25 ile)

Büyük bir sınıfı tek hamlede "mükemmel" yapmaya çalışma. Küçük, güvenli mikro adımlarla ilerle. Günlük Java/Spring geliştirmede en yüksek getiriyi sağlayan iki hamle şunlardır:

1. **Koşul Zincirini Tipli Polimorfizme Çevir (`Replace Conditional with Sealed Types`):** `if (type.equals("EXPRESS")) ... else if (type.equals("PICKUP")) ...` blokları her yeni kargo tipinde büyüyen bir tümördür.
2. **Parametre Listesini `record` İçine Al (`Introduce Parameter Object`):** Metot imzasını sadeleştirip doğrulamayı tipin içine taşı.

Önce sıkça karşılaştığımız o yorgun `if-else` bloğuna bakalım:

```java
// ❌ Önce: Magic string'ler, yeni tip eklendikçe büyüyen kırılgan dallanma
public BigDecimal calculateShipping(String shippingType, BigDecimal weightKg, boolean isRemoteArea) {
    if ("STANDARD".equals(shippingType)) {
        BigDecimal base = weightKg.multiply(new BigDecimal("12.50"));
        return isRemoteArea ? base.add(new BigDecimal("40.00")) : base;
    } else if ("EXPRESS".equals(shippingType)) {
        return weightKg.multiply(new BigDecimal("25.00")).add(new BigDecimal("60.00"));
    } else if ("STORE_PICKUP".equals(shippingType)) {
        return BigDecimal.ZERO;
    }
    throw new IllegalArgumentException("Bilinmeyen kargo tipi: " + shippingType);
}
```

Şimdi karakterizasyon testlerimiz yeşilken bunu modern Java `sealed interface` ve Pattern Matching ile güvenli, genişletilebilir bir yapıya dönüştürelim:

```java
// ✅ Sonra: Derleyici denetimli, okunabilir, yeni tip eklendiğinde hata payı sıfır
public sealed interface ShipmentOption permits
        ShipmentOption.Standard,
        ShipmentOption.Express,
        ShipmentOption.StorePickup {

    record Standard(BigDecimal weightKg, boolean remoteArea) implements ShipmentOption {}
    record Express(BigDecimal weightKg) implements ShipmentOption {}
    record StorePickup(String branchCode) implements ShipmentOption {}
}

public BigDecimal calculateShipping(ShipmentOption option) {
    return switch (option) {
        case ShipmentOption.Standard(var weight, var remote) -> {
            BigDecimal base = weight.multiply(STANDARD_RATE_PER_KG);
            yield remote ? base.add(REMOTE_AREA_SURCHARGE) : base;
        }
        case ShipmentOption.Express(var weight) ->
                weight.multiply(EXPRESS_RATE_PER_KG).add(EXPRESS_FIXED_FEE);
        case ShipmentOption.StorePickup _ -> BigDecimal.ZERO;
    };
}
```

Artık yeni bir `DroneDelivery` seçeneği eklediğinde derleyici sana bu `switch` bloğunu güncellemeyi unuttuğunu anında hatırlatır. Java 22+ ile gelen isimsiz desen (`_`) sayesinde kullanmadığımız `branchCode` alanını bile gürültüsüz geçiyoruz.

## Büyük Dönüşümler: Branch by Abstraction ve Shadow Mode

Peki değiştireceğin şey tek bir metot değil, sistemin kalbindeki koca bir fiyatlandırma veya fatura motoruysa? Uzun ömürlü bir Git branch'i açıp 3 hafta boyunca orada kod yazmak intihardır; birleştirme (merge) günü geldiğinde yüzlerce çakışmayla boğuşursun.

Bunun yerine **Branch by Abstraction** ve **Strangler Fig (Boğucu İncir)** desenlerini **Shadow Mode (Gölge Çalıştırma)** ile birleştiririz:

```text
                       ┌──────────────────────────┐
  Gelen İstek ───────► │   PricingEngine (Arayüz) │
                       └────────────┬─────────────┘
                                    │
                  ┌─────────────────┴─────────────────┐
                  ▼ (Ana Trafik)                      ▼ (Gölge / Async)
         ┌─────────────────┐                 ┌─────────────────┐
         │ LegacyPricing   │                 │ ModernPricing   │
         │ (Canlı yanıt)   │                 │ (Yeni motor)    │
         └────────┬────────┘                 └────────┬────────┘
                  │                                   │
                  └───────────► Kıyasla ◄─────────────┘
                                   │
                     Fark varsa: Micrometer metriği +
                     yapısal log (Müşteri etkilenmez!)
```

1. Önce eski sınıfın önüne temiz bir arayüz (`PricingEngine`) koyarsın.
2. Yeni motoru (`ModernPricingEngine`) aynı arayüzü uygulayacak şekilde geliştirirsin.
3. Gölge modda (Shadow Mode), canlı yanıtı hâlâ eski motor dönerken, yeni motoru arka planda (örneğin Java 21+ Virtual Threads üzerinde) aynı girdiyle çalıştırıp iki sonucu kıyaslarsın:

```java
@Service
@Primary
public class ShadowPricingEngine implements PricingEngine {

    private final LegacyPricingEngine legacyEngine;
    private final ModernPricingEngine modernEngine;
    private final MeterRegistry meterRegistry;
    private final ExecutorService virtualThreadExecutor;

    @Override
    public Money calculate(PricingContext context) {
        Money legacyResult = legacyEngine.calculate(context);

        virtualThreadExecutor.submit(() -> compareSafely(context, legacyResult));
        return legacyResult;
    }

    private void compareSafely(PricingContext context, Money legacyResult) {
        try {
            Money modernResult = modernEngine.calculate(context);
            if (!legacyResult.equals(modernResult)) {
                meterRegistry.counter("pricing.shadow.mismatch").increment();
                log.warn("Fiyat uyuşmazlığı tespit edildi [orderId={}, legacy={}, modern={}]",
                        context.orderId(), legacyResult, modernResult);
            }
        } catch (Exception ex) {
            meterRegistry.counter("pricing.shadow.error").increment();
            log.error("Yeni fiyat motoru gölge çalışmada hata aldı", ex);
        }
    }
}
```

Bir hafta boyunca milyonlarca gerçek production isteğinde `pricing.shadow.mismatch` sayacı **sıfır** kaldığında, feature flag'i çevirip trafiği kademeli olarak (%10 -> %50 -> %100) yeni motora alırsın. En kritik son adım ise zafer sarhoşluğuna kapılmadan **eski motoru ve gölge katmanını kod tabanından tamamen silmektir.**

> **Mühendis Notu:** 2027'de mekanik refactor'ları elle yapmak zaman israfıdır. Spring Boot 3'ten 4'e geçiş, JUnit yükseltmeleri, deprecated API değişimleri veya Java 25 dil özelliklerine göç gibi yapısal dönüşümlerde **OpenRewrite** tariflerini (recipes) kullan. Otomasyon mekanik işleri halletsin; sen mühendislik enerjini domain sınırlarını ve mimariyi iyileştirmeye ayır.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Test Yazmadan "Eminim Bozulmaz" Demek:** Ünlü son sözler listesinin 1 numarasıdır. En küçük refactor'dan önce bile mevcut davranışı sabitleyen bir testin olsun.
2. **Aynı PR'da Hem Refactor Hem Yeni Özellik:** 60 dosyalık PR açtığında ekip arkadaşların gerçek mantık hatasını gürültünün içinde göremez. Önce saf refactor PR'ını aç ve birleştir; ardından tertemiz zeminde küçük feature PR'ını aç.
3. **İzcilik Kuralını (Boy Scout Rule) Abartmak:** *"Kamp alanını bulduğundan daha temiz bırak"* harika bir kuraldır, ama küçük bir bug düzeltmek için girdiğin PR'da 15 alakasız sınıfı yeniden formatlamak ve taşımak risk alanını gereksiz yere büyütür.
4. **Zombi Kod ve Unutulmuş Feature Flag'ler:** Strangler Fig geçişini tamamladıktan sonra *"Ne olur ne olmaz dursun"* diyerek eski implementasyonu ve `if (useNewEngine)` dallarını silmemek. Temizlenmeyen her geçiş mekanizması, bir yıl sonra yeni bir teknik borca dönüşür.

## Özet ve Altın Kurallar

- **Sıfırdan yazma, evrimleştir:** Big Bang Rewrite yerine küçük, doğrulanabilir ve geri alınabilir adımlarla ilerle.
- **Önce davranışı kilitle:** Testi olmayan legacy koda dokunmadan önce Testcontainers veya parametreli JUnit testleriyle karakterizasyon testleri yaz.
- **İki şapkayı karıştırma:** Refactoring ve yeni özellik geliştirmeyi ayrı commit/PR'larda tut.
- **Büyük değişimlerde gölge mod kullan:** Branch by Abstraction + Shadow Mode ile yeni kodu gerçek production trafiğinde risksiz doğrula, sonra eski kodu acımadan sil.
- **Mekanik işleri araçlara bırak:** IDE refactoring kısayolları ve OpenRewrite ile insan hatasını sıfıra indir.

## Pratik Görev

Ekibinde 4 yıldır dokunulmamış, `LegacyDiscountService` adında bir sınıf var. İçeride müşteri tipine (`"RETAIL"`, `"WHOLESALE"`, `"EMPLOYEE"`) ve sepet tutarına göre indirim hesaplayan 120 satırlık iç içe `if-else` blokları bulunuyor ve hiç testi yok.

**Görevin:**
1. Mevcut sınıfın davranışını kilitlemek için JUnit 5 `@ParameterizedTest` ile en az 5 farklı senaryoyu kapsayan bir **karakterizasyon testi** yaz.
2. `LegacyDiscountService` önüne bir `DiscountCalculator` arayüzü çıkar (Branch by Abstraction).
3. İndirim kurallarını `sealed interface CustomerSegment` ve Pattern Matching `switch` ile temiz bir `ModernDiscountCalculator` sınıfında yeniden uygula.
4. İki motoru yan yana doğrulamak için `ShadowDiscountCalculator` dekoratörünü tasarla ve uyuşmazlık durumunda Micrometer sayacı artıracak şekilde kurgula.

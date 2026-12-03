# Bölüm 23 — Ders 4: AI ile Hata Ayıklama (Debugging), Refactoring ve Eski Sistem Modernizasyonu

Saat gecenin 02.15'i. Telefonunuzda PagerDuty ötüyor. Şirketin 2017'den beri dokunmaya korktuğu, dokümantasyonu olmayan, sıfır birim testli o meşhur `CommissionCalculator.java` sınıfı (evet, 1.100 satırlık tek bir dosya) kampanya gecesinde müşterilere rastgele hatalı indirim uygulamaya başlamış.

Eskiden böyle bir gecede yapılacak şey belliydi: İki kupa sert kahve, gözleri kısarak log kazmak ve 3 gün boyunca "Acaba bu `if` bloğunu 2018'de kim, neden yazdı?" diye arkeoloji yapmak. 2027'de ise yapay zekâ ajanları bu arkeolojiyi dakikalara indirebiliyor. **Ancak kritik bir şartla:** Eski bir sisteme *"Şu kodu modernleştir ve bug'ı düzelt"* diye başıboş bir ajan salarsanız, ajan 10 yıllık gizli iş kurallarını da "gereksiz karmaşıklık" sanıp çöpe atabilir.

Bu derste, AI'ı bir yıkım ekibi gibi değil, cerrahi hassasiyete sahip bir **hata ayıklama ve modernizasyon ortağı** olarak nasıl kullanacağımızı ele alacağız.

## Kanıta Dayalı AI Debugging: Semptomdan Kök Nedene

Bir AI sohbet penceresine yalnızca `NullPointerException` stack trace'i yapıştırıp *"Bunu çöz"* demek 2023 alışkanlığıydı. 2027'nin olgun mühendislik akışında hata ayıklama **kanıt tabanlıdır**. Kodlama ajanı MCP (Model Context Protocol) üzerinden şu üç sinyali birleştirir:

1. **Gözlemlenebilirlik:** OpenTelemetry trace ağacı ve yapılandırılmış hata logları.
2. **Değişiklik Geçmişi:** Son git commit'leri ve dağıtımdan önce değişen konfigürasyonlar.
3. **Veri Gerçeği:** PostgreSQL `EXPLAIN ANALYZE` çıktısı veya anonimleştirilmiş istek yükü.

Ama işin sırrı teşhisten sonra başlar: **Ajanın önerdiği düzeltmeyi asla doğrudan kabul etmeyin; önce hatayı yeniden üreten (reproducing) kırmızı bir test yazdırın.**

```text
[ Production OTel Trace / Log ]
               |
               v
    +---------------------+
    |  AI Ajanı Teşhisi   |  --> (Git blame + Kod + Şema analizi)
    +---------------------+
               |
               v
    +---------------------+
    |  Kırmızı Test Yaz   |  --> Bug'ı deterministik olarak kanıtla!
    +---------------------+
               |
               v
    +---------------------+
    | Minimal Fix + Yeşil |  --> Tüm Testcontainers + Regresyon geçmeli
    +---------------------+
```

> **Altın Kural:** Hatayı yeniden üreten başarısız bir test olmadan AI'ın ürettiği hiçbir düzeltmeyi (hotfix dahil) merge etmeyin. Kırmızıdan yeşile dönmeyen bir düzeltme, yalnızca umut temelli programlamadır.

## Güvenli Refactoring: Karakterizasyon Testleri ve Deterministik Araçlar

Eski bir Java 11 / Spring Boot 2.x servisini Java 25 ve Spring Boot 3.4+/4.0 dünyasına taşırken yapılan en büyük hata, her işi LLM'e yaptırmaya çalışmaktır. 2027'de bu işin altın formülü **iki farklı aracın iş bölümüdür**:

- **Mekanik ve deterministik dönüşümler** (`javax.*` → `jakarta.*`, Spring Boot 3/4 konfigürasyon göçü, eski JUnit 4 notasyonlarının JUnit 5'e çevrilmesi) için **OpenRewrite** kullanın. AST (Abstract Syntax Tree) tabanlıdır, %100 deterministiktir ve halüsinasyon görmez.
- **Anlamsal (semantic) refactoring** (spagetti `if-else` zincirlerini temiz alan modellerine ayırmak, `SimpleDateFormat` gibi thread-safe olmayan kalıntıları temizlemek) için **AI ajanlarını** kullanın — ama önce mevcut davranışı **Karakterizasyon Testleri (Characterization Tests)** ile mühürleyerek!

Örneğin elimizde hem thread-safe olmayan `SimpleDateFormat` kullanan hem de karmaşık string dallanmalarıyla dolu eski bir fiyatlandırma metodu olsun. İlk adımda AI ajanından **koda hiç dokunmadan** mevcut tüm giriş/çıkış kombinasyonlarını sabitleyen bir `@ParameterizedTest` yazmasını isteriz:

```java
package com.example.pricing;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import java.math.BigDecimal;
import static org.assertj.core.api.Assertions.assertThat;

class LegacyDiscountCharacterizationTest {

    private final DiscountCalculator calculator = new DiscountCalculator();

    @ParameterizedTest
    @CsvSource({
        "VIP,      1000.00, 2026-11-27, 800.00",  // Black Friday + VIP tavanı
        "STANDARD, 1000.00, 2026-11-27, 900.00",
        "EMPLOYEE,  500.00, 2026-05-10, 350.00",
        "STANDARD,  100.00, 2026-05-10, 100.00"
    })
    void preservesExistingPricingBehavior(String tier, BigDecimal amount, String date, BigDecimal expected) {
        assertThat(calculator.apply(tier, amount, date)).isEqualByComparingTo(expected);
    }
}
```

Testler yemyeşil geçip güvenlik ağımız kurulduğunda, ajan bu davranışları bozmadan kodu modern Java 25 (`record`, `sealed interface`, exhaustive `switch` ve thread-safe `LocalDate`) yapısına güvenle dönüştürebilir:

```java
package com.example.pricing;

import java.math.BigDecimal;
import java.time.LocalDate;

public sealed interface CustomerTier permits CustomerTier.Vip, CustomerTier.Employee, CustomerTier.Standard {
    record Vip(int loyaltyYears) implements CustomerTier {}
    record Employee() implements CustomerTier {}
    record Standard() implements CustomerTier {}
}

public class ModernDiscountPolicy {

    private static final BigDecimal MAX_DISCOUNT_RATE = new BigDecimal("0.30");

    public BigDecimal calculateFinalPrice(CustomerTier tier, BigDecimal amount, LocalDate orderDate) {
        BigDecimal baseRate = switch (tier) {
            case CustomerTier.Vip(var years) when years >= 3 -> new BigDecimal("0.20");
            case CustomerTier.Vip _ -> new BigDecimal("0.15");
            case CustomerTier.Employee _ -> new BigDecimal("0.30");
            case CustomerTier.Standard _ -> BigDecimal.ZERO;
        };

        BigDecimal campaignBonus = isCampaignDay(orderDate) ? new BigDecimal("0.10") : BigDecimal.ZERO;
        BigDecimal effectiveRate = baseRate.add(campaignBonus).min(MAX_DISCOUNT_RATE);
        return amount.subtract(amount.multiply(effectiveRate));
    }

    private boolean isCampaignDay(LocalDate date) {
        return date.getMonthValue() == 11 && date.getDayOfMonth() == 27;
    }
}
```

> **Mühendis Notu:** 400 dosyada `javax.persistence` → `jakarta.persistence` dönüşümü için AI ajanı çalıştırmak, çiviyi mikroskopla çakmaya benzer. Önce OpenRewrite reçetesiyle mekanik göçü bitirin, ardından AI ajanını yalnızca gerçek iş mantığını sadeleştirmek için çağırın.

## Eski Sistem Modernizasyonu: "Büyük Patlama" Değil, Strangler Fig

AI'ın hızı, ekiplere tehlikeli bir özgüven verebiliyor: *"Eski monoliti komple çöpe atalım, ajanla 2 haftada sıfırdan yazalım!"* Tarihte "Büyük Patlama (Big Bang Rewrite)" projelerinin mezarlığı bu özgüvenle doludur. Bunun yerine **Strangler Fig (Boğucu İncir)** deseniyle eski sistemi dilim dilim modernize etmek çok daha güvenlidir:

| Modernizasyon Yaklaşımı | Ne Zaman Kullanılır? | AI Ajanının Rolü | Risk Seviyesi |
| :--- | :--- | :--- | :--- |
| **OpenRewrite Göçü** | Java / Spring Boot sürüm yükseltme | Başarısız kalan kenar vakaları düzeltme | Düşük |
| **Karakterizasyon + Refactor** | Karmaşık ama çalışan iş sınıfları | Test üretimi + modern Java'ya sadeleştirme | Düşük–Orta |
| **Strangler Fig + Modulith** | Eski monolitten yeni modüle geçiş | Ders 1'deki Spec ile yeni modül + gölge (shadow) trafik karşılaştırma | Orta |
| **Big Bang Rewrite** | Neredeyse hiçbir zaman (çok küçük servisler hariç) | Genellikle gizli iş kurallarını kaybetme riski | Çok Yüksek |

Ders 3'te kurduğumuz Spring Modulith ve ArchUnit sınırları burada da kurtarıcımızdır: Yeni modernize ettiğiniz modülün eski `legacy` paketlerine geri bağımlılık oluşturmasını test seviyesinde yasaklarsınız.

## Gerçek Hayatta Ne Zaman Patlar?

1. **Chesterton'ın Çitini Yıkmak:** Eski koddaki garip bir `if` bloğunun neden orada olduğunu anlamadan AI'a sildirmek, 5 yıl önce çözülmüş bir yasal uyum veya faturalama hatasını canlıya geri getirir.
2. **Refactoring ve Yeni Özelliği Aynı PR'da Karıştırmak:** Ajan bir yandan sınıfı yeniden yapılandırıp bir yandan yeni alan eklerse, insan gözden geçirici (reviewer) neyin davranış değişikliği neyin temizlik olduğunu ayırt edemez. Her zaman ayrı commit/PR açın.
3. **Eşzamanlılık (Concurrency) Yanılgıları:** Eski bir serviste sadece `spring.threads.virtual.enabled=true` açıp işi bitmiş saymak tehlikelidir. Eski `ThreadLocal` önbellekleri veya sınırsız bağlantı havuzları yüksek paralellikte bellek ve DB bağlantı tükenmesine yol açar.
4. **Sessiz Performans Kaybı:** AI'ın "daha temiz" diye Stream zincirleriyle yeniden yazdığı bir döngü, sıcak yolda (hot path) gereksiz nesne tahsisi (allocation) veya fazladan DB sorgusu yaratabilir. Kritik yollarda JMH veya yük testiyle doğrulayın.

## Özet ve Altın Kurallar

- **Önce kırmızı test, sonra fix.** AI ile hata ayıklarken kanıtı OpenTelemetry trace'lerinden alın ve düzeltmeyi yeniden üreten bir testle mühürleyin.
- **Mekanik işi OpenRewrite'a, anlamsal işi AI'a verin.** Deterministik araçlar varken LLM'e toplu paket/API göçü yaptırmayın.
- **Karakterizasyon testleri olmadan eski koda dokunmayın.** Mevcut davranışı sabitlemeden yapılan refactoring, kör uçuştur.
- **Dilim dilim modernize edin.** Büyük patlama yeniden yazımları yerine Strangler Fig ve Spring Modulith sınırlarıyla ilerleyin.

## Pratik Görev

Kod tabanınızda herkesin dokunmaya çekindiği, en az 150 satırlık ve test kapsamı düşük tek bir Java metodunu seçin:

1. Koda tek bir karakter bile dokunmadan, AI ajanının yardımıyla metodun tüm dallarını ve sınır değerlerini (null, sıfır, negatif, tarih geçişi) kapsayan bir JUnit 5 `@ParameterizedTest` karakterizasyon testi yazın ve geçirin.
2. Ardından ajana şu kısıtla refactoring yaptırın: *"Mevcut karakterizasyon testinde tek bir satır değiştirmeden, bu metodu modern Java `record` ve `switch` pattern matching kullanarak 3 küçük, okunabilir parçaya böl."*
3. Git diff'ini inceleyin: Ajan hangi gizli kenar durumu korudu, hangisini yanlışlıkla değiştirmeye kalktı?

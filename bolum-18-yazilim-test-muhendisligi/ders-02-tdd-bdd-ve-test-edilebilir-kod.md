# Bölüm 18 — Ders 2: TDD, BDD ve JUnit 5 ile Test Edilebilir Kod Tasarlama Sanatı

Bir zamanlar TDD (Test-Driven Development) dendiğinde geliştiricilerin yarısı gözlerini devirir, diğer yarısı ise "vaktimiz yok, önce kodu yazalım, testini sonra hallederiz" derdi. Sonra o "sonra" hiç gelmezdi. Ama 2027 yılında çok komik bir şey oldu: **Agentic Coding** (otonom kod yazan AI ajanları) hayatımıza girdi ve TDD tarihin en büyük geri dönüşünü yaptı.

Neden mi? Çünkü bir AI ajanına "bana kupon sistemi yaz" dediğinde harika görünen ama üç gizli edge-case hatası barındıran 400 satır kod üretir. Ama ona önce fail eden (kırmızı) 6 tane JUnit 5 testi verip *"bu spesifikasyonu yeşile çevir"* dediğinde, ajan kendi hatasını anında yakalayıp milimetrik bir çözüm üretir. Ders 1'de saf iş mantığını altyapıdan ayırmanın testleri nasıl hızlandırdığını görmüştük. Şimdi bunun bir adım ötesine geçiyoruz: **Testi kodun ardından gelen bir angarya değil, kodun mimarisini şekillendiren bir tasarım aracı olarak kullanmak.**

---

## TDD'nin 2027'deki Rönesansı: Red-Green-Refactor

TDD bir "test tekniği" değildir; **bir yazılım tasarım disiplinidir**. Döngü çocuk oyuncağı kadar basittir ama disiplini çelik gibi irade ister:

```text
         +-----------------------------+
         |  1. RED (Kırmızı)           |
         |  Henüz var olmayan davranış |
         |  için fail eden test yaz.   |
         +--------------+--------------+
                        |
                        v
         +--------------+--------------+
         |  2. GREEN (Yeşil)           |
         |  Testi geçecek EN BASİT     |
         |  kodu yaz (güzelliği boşver)|
         +--------------+--------------+
                        |
                        v
         +--------------+--------------+
         |  3. REFACTOR (İyileştir)    |
         |  Testler yeşilken kodu      |
         |  temizle, tekrarı yok et.   |
         +--------------+--------------+
                        |
                        +-----> (Sonraki davranışa dön)
```

TDD uyguladığında fark edeceğin ilk mucize şudur: **Kötü tasarlanmış kodu test etmek zordur.** Eğer ilk testini yazarken 5 tane bağımlılık mock'lamak zorunda kalıyorsan, testin sana bağırarak şunu söylüyordur: *"Bu sınıfın sorumluluğu çok fazla, onu böl!"* Yani TDD, kodu yazmadan önce kötü mimariyi yakalayan erken uyarı radarındır.

> **Altın Kural:** TDD'de altın sınır şudur: Aynı anda hem yeni davranış ekleme hem de refactoring yapma. Önce yeşile geç (davranış garanti altında), sonra korkmadan refactor et. İki şapkayı aynı anda takarsan nerede bozulduğunu anlayamazsın.

---

## BDD ve Yaşayan Dokümantasyon: Cucumber Şart Değil

BDD (Behavior-Driven Development), TDD'nin "ne test ediyoruz?" sorusunu ürün ve iş diliyle (Ubiquitous Language) birleştiren kardeşidir. Eskiden BDD deyince herkesin aklına `.feature` dosyaları ve Cucumber gelirdi. 2027'de ise çoğu yüksek performanslı ekip, iş analistleri gerçekten `.feature` dosyası okumuyorsa Cucumber katmanının bakım yükünü taşımıyor. Bunun yerine **JUnit 5'in `@Nested`, `@DisplayName` ve `@ParameterizedTest` özellikleri + AssertJ** ile kodun kendisini okunabilir bir iş spesifikasyonuna dönüştürüyor.

Bir kupon doğrulama servisini **Given / When / Then** yapısıyla ve JUnit 5'in tüm zarafetiyle nasıl yazacağımıza bakalım:

```java
package com.bible.promo;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import java.math.BigDecimal;
import java.time.Clock;
import java.time.Instant;
import java.time.ZoneOffset;

import static org.assertj.core.api.Assertions.*;

@DisplayName("Kupon Doğrulama Politikası")
class CouponPolicyTest {

    private static final Instant NOW = Instant.parse("2027-05-10T12:00:00Z");
    private final Clock fixedClock = Clock.fixed(NOW, ZoneOffset.UTC);
    private final CouponPolicy policy = new CouponPolicy(fixedClock);

    @Nested
    @DisplayName("Süre kontrolü yapıldığında")
    class ExpirationChecks {

        @Test
        @DisplayName("son kullanma tarihi geçmiş kuponu reddeder")
        void rejectsExpiredCoupon() {
            // Given
            var expiredCoupon = new Coupon("YAZ27", new BigDecimal("20"), NOW.minusSeconds(1));

            // When
            var decision = policy.evaluate(expiredCoupon, new BigDecimal("500.00"));

            // Then
            assertThat(decision).isInstanceOf(CouponDecision.Rejected.class);
            assertThat(((CouponDecision.Rejected) decision).reason())
                .isEqualTo("COUPON_EXPIRED");
        }
    }

    @Nested
    @DisplayName("Sepet tutarı indirim hesaplamasında")
    class DiscountCalculation {

        @ParameterizedTest(name = "sepet={0} TL, indirim=%{1} -> ödenecek={2} TL")
        @CsvSource({
            "100.00, 10, 90.00",
            "250.00, 20, 200.00",
            "99.99,  0,  99.99"
        })
        void appliesPercentageDiscountCorrectly(
            BigDecimal cartTotal, BigDecimal percent, BigDecimal expected
        ) {
            // Given
            var validCoupon = new Coupon("IND", percent, NOW.plusSeconds(3600));

            // When
            var decision = policy.evaluate(validCoupon, cartTotal);

            // Then
            assertThat(decision)
                .isInstanceOfSatisfying(CouponDecision.Applied.class, applied ->
                    assertThat(applied.finalAmount()).isEqualByComparingTo(expected)
                );
        }
    }
}
```

IDE'de bu testi çalıştırdığında ağaç görünümü bir gereksinim dokümanı gibi okunur:
`Kupon Doğrulama Politikası > Süre kontrolü yapıldığında > son kullanma tarihi geçmiş kuponu reddeder`. Yeni gelen bir junior geliştirici Confluence'taki 2024'ten kalma bayat dökümanı okumak yerine bu testleri okuyarak iş kurallarını 5 dakikada öğrenir.

---

## Test Edilebilir Kod Tasarlama Sanatı: Functional Core, Imperative Shell

Peki bazı sınıflar neden 3 satırda test edilebilirken bazıları için 150 satır mock kurulumu gerekir? Sır, **deterministik olmayan her şeyi (zaman, rastgelelik, ağ, disk, veritabanı) kenarlara itmek** ve merkezde saf fonksiyonlar bırakmaktır. Buna **Functional Core, Imperative Shell** (veya Hexagonal / Ports & Adapters) yaklaşımı diyoruz.

Aşağıdaki tablo, günlük Java & Spring Boot kodunda test edilebilirliği öldüren alışkanlıkları ve 2027 çözümlerini özetler:

| Test Düşmanı (Anti-Pattern) | Neden Can Yakar? | Test Edilebilir 2027 Tasarımı |
| :--- | :--- | :--- |
| `Instant.now()` / `LocalDate.now()` | Test gece yarısı veya saat dilimi değişiminde patlar. | `java.time.Clock` bean'ini constructor'dan enjekte et (`Clock.fixed(...)` ile test et). |
| `UUID.randomUUID()` doğrudan çağrı | Beklenen ID'yi assert edemezsin. | `Supplier<UUID>` veya `IdGenerator` port arayüzü kullan. |
| `@Autowired` field injection | Spring olmadan sınıfı `new` ile oluşturamazsın. | `final` alanlarla constructor injection (tercihen Java `record` veya Lombok'suz sade constructor). |
| Statik yardımcı metotlarda I/O (`HttpUtils.post(...)`) | İzole edemezsin, gerçek ağa çıkar veya PowerMock gerekir. | İnce bir Port arayüzü (`PaymentGateway`) tanımla; Spring adaptörü dışarıda kalsın. |
| "God Service" (500 satırlık `@Service`) | Tek metodu test etmek için 9 repository mock'larsın. | İş kurallarını saf domain nesnelerine (`OrderPricingPolicy`, `CouponPolicy`) taşı. |

Spring Boot 3.4+/4.0 tarafında `Clock` ve domain politikasını uygulamaya bağlamak sadece birkaç satırdır:

```java
package com.bible.promo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import java.time.Clock;

@Configuration
class PromoConfiguration {

    @Bean
    Clock systemClock() {
        return Clock.systemUTC();
    }

    @Bean
    CouponPolicy couponPolicy(Clock clock) {
        return new CouponPolicy(clock);
    }
}
```

Artık üretim ortamında `Clock.systemUTC()` çalışır; unit testlerde ise `Clock.fixed(...)` ile zamanı dondurabilir, hatta 29 Şubat artık yılını veya yılbaşı gecesi 23:59:59'u milisaniye hassasiyetinde simüle edebilirsin.

> **Mühendis Notu:** Eğer bir sınıfı test etmek için reflection (`ReflectionTestUtils`), `Mockito.mockStatic` veya `PowerMock` kullanma ihtiyacı hissediyorsan dur ve derin bir nefes al. Sorun test aracında değil, üretim kodunun tasarımındadır. Kodu düzelt, hile yapma.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Özel (`private`) metotları test etmeye çalışmak:** Bir `private` metodu test etmek için onu `package-private` yapıp `@VisibleForTesting` yapıştırmak genelde bir tasarım kokusudur. Ya o mantık zaten `public` API üzerinden test ediliyordur ya da kendi başına bağımsız bir domain sınıfı olmayı hak ediyordur.
2. **Testler arasında paylaşılan değiştirilebilir durum (Shared Mutable State):** `@TestInstance(PER_CLASS)` ile sınıf düzeyinde bir `List` veya sayaç paylaşırsan, testler paralel koştuğunda (`junit.jupiter.execution.parallel.enabled=true`) rastgele patlamaya başlar. Her test kendi izole dünyasında doğup ölmelidir.
3. **Aşırı DRY (Don't Repeat Yourself) Testler:** Üretim kodunda DRY iyidir, ama test kodunda **DAMP (Descriptive And Meaningful Phrases)** esastır. Test kurulumunu 4 katmanlı kalıtım hiyerarşisine (`AbstractBaseOrderServiceTest`) gömersen, 6 ay sonra fail eden testi anlamak için 5 dosya açmak zorunda kalırsın. Bunun yerine küçük, okunabilir **Test Data Builder** veya fabrika metotları kullan.
4. **Sadece "Mutlu Yol"u (Happy Path) Test Etmek:** Pozitif senaryoyu test edip bırakmak, arabanın sadece gaz pedalını kontrol edip freni denememeye benzer. Sınır değerleri (0, negatif, `null`, maksimum uzunluk, son kullanma anının tam kendisi) mutlaka `@ParameterizedTest` ile tara.

---

## Özet ve Altın Kurallar

- **TDD bir tasarım pusulasıdır:** Önce testi yazmak, hem insan mühendisi hem de 2027'nin AI coding ajanlarını daha temiz, modüler ve sözleşmeye sadık kod üretmeye zorlar.
- **BDD için ağır araçlara mahkûm değilsin:** JUnit 5 `@Nested`, `@DisplayName`, `@ParameterizedTest` ve AssertJ ile kodun içinde yaşayan, her derlemede doğrulanan bir iş dokümantasyonu kur.
- **Deterministik olmayan her şeyi enjekte et:** `Clock`, ID üreticisi ve dış servis portlarını constructor'dan geçirerek iş mantığını saf (pure) ve milisaniyede test edilebilir kıl.
- **Testlerde okunabilirlik her şeyden önemlidir:** Karmaşık test kalıtım ağaçları yerine Given-When-Then düzeni ve sade veri fabrikaları kullan.

---

## Pratik Görev

Aşağıdaki "test düşmanı" sınıfı eline al ve TDD + Functional Core ilkeleriyle yeniden tasarla:

```java
@Service
public class TrialActivationService {
    @Autowired
    private UserRepository userRepository;

    public boolean activateTrial(String email) {
        if (email == null || !email.contains("@")) return false;
        var user = userRepository.findByEmail(email).orElseThrow();
        if (LocalDateTime.now().isAfter(user.getRegisteredAt().plusDays(7))) {
            return false;
        }
        user.setTrialEndsAt(LocalDateTime.now().plusDays(14));
        userRepository.save(user);
        return true;
    }
}
```

**Görevin:**
1. Zaman bağımlılığını (`Clock`) enjekte edilebilir hale getir ve deneme süresi uygunluk kuralını Spring'den tamamen bağımsız saf bir `TrialEligibilityPolicy` sınıfına ayır (sonuç olarak `boolean` yerine `sealed interface TrialDecision` döndür).
2. Bu yeni politika için JUnit 5 `@Nested` + `@ParameterizedTest` + AssertJ kullanarak kayıt tarihinden 6 gün, tam 7 gün ve 8 gün sonraki senaryoları kapsayan Given-When-Then testlerini yaz.

Bir sonraki derste (Ders 3), bu saf çekirdeğin dışındaki dünyaya çıkıyoruz: **Mockito vs. Testcontainers** çarpışması ve Spring Boot ile gerçek veritabanı/mesaj kuyruğu entegrasyon testleri!

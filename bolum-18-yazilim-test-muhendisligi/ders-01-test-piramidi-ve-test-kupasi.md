# Bölüm 18 — Ders 1: Test Piramidi ve Test Kupası: Unit, Integration ve E2E Dengesi

Cuma akşamı saat 17:42. Pull request'in onaylandı, CI boru hattı yemyeşil, kod kapsamı (code coverage) tam `%94`. Gönül rahatlığıyla deploy tuşuna basıp hafta sonuna çıkıyorsun. Gece 02:14'te telefonun PagerDuty alarmıyla titriyor: ödeme servisi her istekte `500 Internal Server Error` dönüyor.

Sabah gözlerini ovuşturarak loglara baktığında tablo acı verici derecede tanıdık: `OrderService` için yazdığın 47 unit testin tamamı veritabanını ve HTTP istemcisini mock'lamış. Kimse Jackson'ın yeni `record` alanını snake_case yerine camelCase beklediğini ya da PostgreSQL'deki `NOT NULL` kısıtının patladığını fark etmemiş. Testlerin yemyeşildi, ama gerçek dünya kıpkırmızıydı.

Yazılım mühendisliğinde test yazmak, "ne kadar çok test, o kadar iyi" oyunu değildir. Mesele **doğru katmanda, doğru miktarda ve doğru güveni veren testi** yazmaktır. İşte bu dersin konusu olan **Test Piramidi** ve modern rakibi **Test Kupası (Test Trophy)** tam olarak bu dengeyi kurma sanatıdır.

---

## Test Piramidi'nden Test Kupası'na: 2027'de Ağırlık Merkezi Nereye Kaydı?

2009'da Mike Cohn'un popülerleştirdiği klasik **Test Piramidi**, yıllarca yazılım ekiplerinin pusulası oldu: tabanda çok sayıda hızlı ve ucuz **Unit Test**, ortada daha az **Integration Test**, tepede ise bir avuç **E2E (End-to-End) Test**. O dönemin donanım ve araç kısıtlarında bu yaklaşım son derece mantıklıydı; çünkü bir veritabanını veya uygulama bağlamını ayağa kaldırmak dakikalar sürüyordu.

Ancak 2027 dünyasında iki büyük paradigma değişimi yaşandı:

1. **Derleyici ve Statik Analiz Güçlendi:** Java 21–25 LTS'in `record`, `sealed interface`, Exhaustive Pattern Matching özellikleri, NullAway / JSpecify null-güvenliği ve modern IDE/AI destekli statik analiz araçları, eskiden unit testle yakalamaya çalıştığımız tip ve null hatalarının büyük kısmını kod daha derlenmeden eliyor.
2. **Entegrasyon Testleri Ucuzladı:** Testcontainers, Spring Boot 3.4+/4.0'ın `@ServiceConnection` entegrasyonu, Container Image caching ve Spring AOT / CDS optimizasyonları sayesinde gerçek bir PostgreSQL veya Kafka ile entegrasyon testi koşmak artık saniyeler sürüyor.

Bu değişim, özellikle mikroservis ve modüler monolit mimarilerinde Kent C. Dodds'un popülerleştirdiği **Test Kupası (Test Trophy)** yaklaşımını öne çıkardı. Kupada ağırlık merkezi artık sadece izole unit testlerde değil, bileşenlerin **gerçekten birlikte çalıştığını kanıtlayan entegrasyon testlerindedir**.

```text
      KLASİK TEST PİRAMİDİ                    MODERN TEST KUPASI (2027)
      
              /\                                     /---\
             /E2E\      (En az, en yavaş)           / E2E \     (Kritik akışlar)
            /-----\                                /-------\
           /  INT  \    (Orta)                    /         \
          /---------\                            |  ENTEGRA  |  (En yüksek ROI:
         /           \                           |   SYON    |   API, DB, Mesaj)
        /    UNIT     \ (En çok, en hızlı)        \         /
       /---------------\                           \-------/
                                                    | UNIT |    (Saf iş mantığı)
                                                   /--------\
                                                  |  STATİK  |  (Tip sistemi,
                                                  |  ANALİZ  |   Linter, JSpecify)
                                                  ------------
```

Peki hangisini seçmelisin? Cevap mimarine bağlıdır:
- **Yoğun algoritmik iş mantığı** (fiyatlandırma motoru, vergi hesabı, kurallar kümesi, kripto/parser) yazıyorsan **Test Piramidi** hâlâ kraldır.
- **CRUD, API orkestrasyonu, mesaj kuyrukları ve veritabanı sorgularının** ağırlıkta olduğu tipik bir kurumsal Spring Boot servisi geliştiriyorsan **Test Kupası** sana çok daha yüksek güven/maliyet oranı (ROI) sunar.

> **Altın Kural:** Testleri metodun *nasıl* yazıldığını değil, sistemin dışarıya *ne söz verdiğini* (davranışını) doğrulamak için yaz. İçerideki bir yardımcı metodu yeniden adlandırdığında 30 testin kırılıyorsa, güven ağı değil beton pranga inşa etmişsin demektir.

---

## Dört Katmanın Anatomisi ve Doğru Denge

Bir sistemde her katmanın farklı bir "hata yakalama süper gücü" vardır. Aynı hatayı dört katmanda birden test etmek kaynak israfıdır; kritik bir riski hiçbir katmanda test etmemek ise kumardır.

| Katman | Hız | Güven Düzeyi | Kırılganlık | 2027 Java / Spring Boot Araçları | Ne Zaman Yazılır? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Statik Analiz** | Anlık (ms) | Düşük-Orta (Yapısal) | Çok Düşük | `javac` (Java 25), JSpecify, NullAway, ArchUnit, SpotBugs | Her satırda otomatik; mimari kurallar ve null güvenliği için. |
| **Unit Test** | Çok Hızlı (1–10 ms) | Orta (İzole Mantık) | Düşük | JUnit 5, AssertJ, (gerekirse minimal Mockito) | Saf iş kuralları, state machine'ler, kenar durum (edge-case) hesaplamaları. |
| **Integration / Slice Test** | Hızlı-Orta (0.5–5 sn) | Çok Yüksek | Orta | `@SpringBootTest`, `@WebMvcTest`, `MockMvcTester`, Testcontainers, Spring Modulith | HTTP serileştirme, validation, SQL/JPA sorguları, Spring Security, Kafka/Redis akışları. |
| **E2E Test** | Yavaş (10–60 sn) | En Yüksek (Uçtan Uca) | Yüksek | Playwright, REST-assured, OpenTelemetry trace doğrulaması | Sadece para kazandıran/kritik kullanıcı yolculukları (kayıt, ödeme, giriş). |

Bu tabloya bakarken şu soruyu her zaman aklında tut: *"Bu test başarısız olursa, gerçek bir kullanıcı etkilenir mi?"* Cevap "evet" ise doğru testi yazıyorsun.

---

## Modern Java 25 ve Spring Boot 4.0 ile Katmanlı Test Stratejisi

Teoriyi gerçek koda dökelim. Bir e-ticaret sipariş indirim motorumuz olduğunu düşünelim. Kötü mimaride tüm indirim hesabı, HTTP kontrolcüsü ve veritabanı erişimi tek bir `@Service` sınıfında birbirine girer; sonuç olarak basit bir yüzde hesabını test etmek için bile Spring bağlamını ayağa kaldırmak gerekir.

İyi mimaride ise **saf iş mantığını (Pure Domain Logic)** altyapıdan ayırırız. Modern Java'nın `record` ve `sealed interface` yapıları bunun için biçilmiş kaftandır:

```java
package com.bible.order.domain;

import java.math.BigDecimal;

public sealed interface CustomerTier permits Standard, Gold, Enterprise {}
public record Standard() implements CustomerTier {}
public record Gold(int loyaltyYears) implements CustomerTier {}
public record Enterprise(BigDecimal contractDiscountRate) implements CustomerTier {}

public record OrderPricingPolicy() {

    public BigDecimal calculateFinalPrice(BigDecimal subtotal, CustomerTier tier) {
        if (subtotal == null || subtotal.signum() < 0) {
            throw new IllegalArgumentException("Ara toplam negatif olamaz");
        }
        BigDecimal discountRate = switch (tier) {
            case Standard() -> BigDecimal.ZERO;
            case Gold(int years) when years >= 3 -> new BigDecimal("0.15");
            case Gold(int years) -> new BigDecimal("0.10");
            case Enterprise(BigDecimal rate) -> rate.min(new BigDecimal("0.30"));
        };
        return subtotal.subtract(subtotal.multiply(discountRate));
    }
}
```

### 1. Katman: Saf Unit Test (Milisaniye Hızında, Sıfır Spring, Sıfır Mock)

`OrderPricingPolicy` hiçbir framework'e bağımlı değil. Onu JUnit 5 ve AssertJ ile göz açıp kapayıncaya kadar test edebiliriz:

```java
package com.bible.order.domain;

import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import static org.assertj.core.api.Assertions.*;

class OrderPricingPolicyTest {

    private final OrderPricingPolicy policy = new OrderPricingPolicy();

    @Test
    void goldCustomerWithThreeOrMoreYearsGetsFifteenPercentDiscount() {
        var finalPrice = policy.calculateFinalPrice(
            new BigDecimal("1000.00"), new Gold(4)
        );
        assertThat(finalPrice).isEqualByComparingTo("850.00");
    }

    @Test
    void enterpriseDiscountIsCappedAtThirtyPercent() {
        var finalPrice = policy.calculateFinalPrice(
            new BigDecimal("1000.00"), new Enterprise(new BigDecimal("0.45"))
        );
        assertThat(finalPrice).isEqualByComparingTo("700.00");
    }
}
```

### 2. Katman: Entegrasyon / Slice Testi (`MockMvcTester` ile Gerçekçi HTTP Doğrulaması)

Peki JSON serileştirmesi, Bean Validation (`@Valid`), HTTP durum kodları ve Spring Security kuralları ne olacak? İşte burada Test Kupası'nın gövdesi devreye giriyor. Spring Framework 6.2 / Spring Boot 3.4+ ve 4.0 ile gelen modern **`MockMvcTester`**, AssertJ ile doğal bir akış sunar:

```java
package com.bible.order.web;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.assertj.MockMvcTester;

import static org.assertj.core.api.Assertions.assertThat;

@WebMvcTest(OrderController.class)
class OrderControllerSliceTest {

    @Autowired
    private MockMvcTester mvc;

    @Test
    void rejectsNegativeSubtotalWithProblemDetail() {
        var result = mvc.post().uri("/api/v1/orders/quote")
            .contentType(MediaType.APPLICATION_JSON)
            .content("""
                { "subtotal": -50.00, "tier": "GOLD" }
                """);

        assertThat(result)
            .hasStatus(HttpStatus.BAD_REQUEST)
            .bodyJson()
            .extractingPath("$.title")
            .isEqualTo("Validation Failed");
    }
}
```

Veritabanı ve mesaj kuyruğu entegrasyonu içinse (Ders 3'te derinlemesine göreceğimiz üzere) `@SpringBootTest` + Testcontainers + `@ServiceConnection` ya da modüler monolitlerde Spring Modulith'in `@ApplicationModuleTest` anotasyonu devreye girer.

> **Mühendis Notu:** Spring Boot 3.4+/4.0'daki `MockMvcTester`, eski `MockMvc`'nin okunması zor `andExpect(jsonPath(...))` zincirlerini AssertJ'nin tip güvenli dünyasına taşır. Eğer tüm projen tek bir dev `@SpringBootTest` ile açılıyorsa, önce dilim (slice) testleri (`@WebMvcTest`, `@DataJpaTest`) ve modül sınırlarıyla bağlamı hafiflet.

---

## Gerçek Hayatta Ne Zaman Patlar? (Anti-Pattern'ler ve Tuzaklar)

Test stratejisi bilinçli kurulmadığında ekipler genellikle şu üç meşhur tuzağa düşer:

1. **Dondurma Külahı (Ice-Cream Cone / Ters Piramit):** Neredeyse hiç unit veya entegrasyon testi yazılmamış, her şey tarayıcı tabanlı E2E (Playwright/Selenium) testlerine yığılmıştır. Sonuç: 45 dakika süren CI pipeline'ları, ağ gecikmesinden rastgele patlayan (flaky) testler ve sonunda `@Disabled` ile kapatılmış bir test mezarlığı.
2. **Mock Cehennemi (Kum Saati Tuzağı):** Geliştirici `OrderRepository`'yi, `PaymentClient`'ı ve `EventPublisher`'ı mock'layıp, sonra mock'ların çağrıldığını doğrular. Bu testler aslında şunu söyler: *"Kodum, az önce yazdığım kod gibi çalışıyor."* Veritabanı şeması değiştiğinde veya dış API sözleşmesi kırıldığında bu testlerin hiçbiri seni uyarmaz.
3. **%100 Code Coverage Fetişizmi:** Yönetimin koyduğu "en az %90 coverage" hedefini tutturmak için `assertNotNull(result)` yazıp geçen sahte testler üretilir. Satırlar çalışmıştır ama hiçbir iş kuralı doğrulanmamıştır. (Ders 5'te **PITest Mutasyon Testi** ile bu illüzyonu nasıl parçalayacağımızı göreceksin.)

---

## Özet ve Altın Kurallar

- **Tek bir doğru şekil yok:** Algoritma ağırlıklı modüllerde **Test Piramidi**, entegrasyon ve API ağırlıklı modern Spring Boot servislerinde **Test Kupası** en yüksek güveni verir.
- **Statik analiz ilk savunma hattıdır:** Java 25'in güçlü tip sistemi (`record`, `sealed`, pattern matching) ve ArchUnit ile önlenebilecek hatalar için runtime testi yazma.
- **Saf mantığı izole et, altyapıyı gerçekçi test et:** İş kurallarını Spring'siz saf unit testlerle milisaniyede doğrula; HTTP, SQL ve güvenlik katmanlarını slice ve Testcontainers entegrasyon testlerine emanet et.
- **E2E testleri pahalı bir sigortadır:** Sadece şirketine para kaybettirecek en kritik 5–10 kullanıcı akışını E2E ile koru; her kenar durumu tarayıcıda test etme.

---

## Pratik Görev

Bir abonelik yenileme servisi (`SubscriptionRenewalService`) geliştirdiğini düşün. Aşağıdaki 6 test senaryosunun her birini **Statik Analiz, Unit, Integration (Slice/Testcontainers) veya E2E** katmanlarından en uygun olanına yerleştir ve nedenini tek cümleyle gerekçelendir:

1. KDV + kurumsal indirim sonrası net fatura tutarının 2 ondalık basamağa yuvarlanması.
2. `com.app.billing` paketinin `com.app.notification.internal` paketine bağımlı olmaması.
3. Süresi dolmuş aboneliklerin PostgreSQL'den `FOR UPDATE SKIP LOCKED` ile çekilmesi.
4. `POST /api/v1/subscriptions` ucuna geçersiz e-posta gönderildiğinde `400 Bad Request` ve RFC 9457 `ProblemDetail` dönülmesi.
5. Kullanıcının web arayüzünden kart bilgisi girip 3D Secure simülasyonunu geçerek aboneliği aktif etmesi.
6. `PaymentStatus` sealed arayüzüne yeni bir durum (`Chargeback`) eklendiğinde tüm `switch` ifadelerinin derleme zamanında uyarı vermesi.

Ardından 1. madde için saf bir JUnit 5 unit testi ve 4. madde için `MockMvcTester` kullanan bir Spring Boot slice testi yaz. Hazırsan, Ders 2'de **TDD, BDD ve Test Edilebilir Kod Tasarlama Sanatı** ile derine inmeye geçelim!

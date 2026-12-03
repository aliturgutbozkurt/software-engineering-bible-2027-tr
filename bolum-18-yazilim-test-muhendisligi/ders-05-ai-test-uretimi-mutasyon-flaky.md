# Bölüm 18 — Ders 5: AI Destekli Test Üretimi, Mutasyon Testi (PITest) ve Flaky Testlerle Mücadele

Romalı şair Juvenalis neredeyse iki bin yıl önce sormuştu: *"Bekçileri kim bekleyecek?"* Modern yazılım mühendisliğinde bu sorunun 2027 versiyonu şudur: **Testlerimizi kim test edecek?**

Ders 1'de `%94` kod kapsamının gece 02:14'te nasıl patlayabileceğini, Ders 2'de ise Agentic Coding ajanlarının test yazma hızını 10 katına çıkardığını görmüştük. Ancak 2027'de yeni bir tehlike doğdu: Geliştirici, yazdığı sınıfı AI ajanına atıp *"buna %100 coverage veren JUnit 5 testleri yaz"* diyor. Ajan 4 saniyede 18 test üretiyor, CI yemyeşil yanıyor, herkes mutlu. Ta ki üretimde bir `<` yerine `<=` hatası müşteriye çift fatura kesene kadar! Çünkü AI, kodun *olması gereken* davranışını değil, kodun *mevcut bug'lı halini* doğrulayan testler yazmıştır.

Bu final dersinde, AI destekli test üretimini gerçekten güvenilir kılmayı, **PITest ile Mutasyon Testi** kullanarak sahte testleri açığa çıkarmayı ve ekiplerin CI'a olan inancını yok eden **Flaky (oynak) testleri** kökünden kazımayı öğreneceğiz.

---

## AI Destekli Test Üretimi: Süper Güç mü, Tautoloji Fabrikası mı?

AI ajanları test üretiminde harika bir kaldıraçtır—özellikle sınır değerleri (boundary values), null/boş koleksiyon senaryolarını, `@ParameterizedTest` tablolarını ve tekrarlayan veri fabrikalarını (Test Data Builders) üretmekte insandan çok daha sabırlıdır.

Ancak AI'ı yanlış beslersen **tautoloji testleri** (kendi kendini doğrulayan anlamsız testler) üretir. Örneğin kodunda yanlışlıkla `if (age > 18)` yazdıysan (18 yaşındakileri dışarıda bırakıyorsan), sadece koda bakan bir LLM `assertFalse(isAdult(18))` testini büyük bir özgüvenle yazar ve hatanı betona gömer!

2027'nin altın iş akışı, AI ajanına **kodu değil spesifikasyonu** (OpenAPI sözleşmesi, iş kuralı, RFC veya Ders 2'deki BDD senaryoları) verip, ürettiği testleri **Mutasyon Testi (PITest)** eleğinden geçirmektir:

```text
  [ İş Kuralı / OpenAPI / PR Diff ]
                 |
                 v
     [ AI Coding Agent (LLM) ] ---> JUnit 5 / AssertJ Testleri Üretir
                 |
                 v
     [ PITest Mutasyon Motoru ] ---> Koda yapay bug'lar (Mutant) enjekte eder
                 |
        +--------+--------+
        |                 |
   Mutant ÖLDÜ       Mutant YAŞADI! (Test bunu yakalayamadı)
   (Güçlü Test)           |
                          +---> Ajan'a geri besle: "Şu mutantı öldürecek test yaz!"
```

> **Altın Kural:** AI'ın yazdığı her test, insanın yazdığı üretim kodu kadar sıkı bir code review'dan geçmelidir. Özellikle `verify(mock).method()` ile aşırı mock'lanmış ve gerçek bir iş kuralını assert etmeyen AI testlerini tek tuşla reddet.

---

## Mutasyon Testi (PITest): Testlerinin Gerçek IQ'sunu Ölçmek

Klasik satır kapsamı (JaCoCo line coverage) sadece şu soruyu yanıtlar: *"Bu satır test koşarken çalıştı mı?"* Oysa **Mutasyon Testi** çok daha acımasız bir soru sorar: *"Bu satırdaki mantığı bozsam, testlerin bunu fark edip kırmızıya döner mi?"*

Java ekosisteminin tartışmasız lideri **PITest**, derlenmiş bytecode üzerinde küçük yapay hatalar (**mutant**) üretir:
- `>=` operatörünü `>` yapar.
- `+` yerine `-` koyar.
- `return true;` yerine `return false;` döndürür.
- Bir `void` metot çağrısını (örneğin `auditLogger.record(...)`) tamamen siler.

Sonra test paketini her mutant için koşar. Eğer en az bir testin fail ederse **Mutant Öldürüldü (Killed)** demektir—harika! Eğer tüm testlerin hâlâ yeşil geçiyorsa **Mutant Hayatta Kaldı (Survived)** demektir—yani orada kör bir noktan var!

Şu masum görünen Java 25 kuralına bakalım:

```java
public record FreeShippingPolicy() {
    public boolean isEligible(BigDecimal cartTotal) {
        return cartTotal.compareTo(new BigDecimal("500.00")) >= 0;
    }
}
```

Eğer sadece `cartTotal = 600.00` (true) ve `cartTotal = 200.00` (false) testlerini yazdıysan, **JaCoCo satır kapsamın `%100`** çıkar! Ama PITest gelip `>= 0` ifadesini `> 0` yaptığında iki testin de yemyeşil geçer. Mutant hayatta kalır! Çünkü `500.00` sınır değerini hiç test etmedin. `500.00` için bir test eklediğin an mutant ölür ve **Mutation Score `%100`** olur.

Maven'da JUnit 5 ve modern Java ile PITest kurulumu oldukça sadedir (büyük projelerde sadece PR'da değişen sınıfları taramak için git-diff veya history/incremental analizi açılır):

```xml
<plugin>
    <groupId>org.pitest</groupId>
    <artifactId>pitest-maven</artifactId>
    <version>1.18.2</version>
    <dependencies>
        <dependency>
            <groupId>org.pitest</groupId>
            <artifactId>pitest-junit5-plugin</artifactId>
            <version>1.2.2</version>
        </dependency>
    </dependencies>
    <configuration>
        <targetClasses>
            <param>com.bible.order.domain.*</param>
        </targetClasses>
        <mutationThreshold>80</mutationThreshold>
        <features>
            <feature>+auto_threads</feature>
        </features>
    </configuration>
</plugin>
```

> **Mühendis Notu:** Mutasyon testini tüm `@SpringBootTest` entegrasyon paketi üzerinde koşmaya kalkma; yoksa CI'ın kahve molasına değil yıllık izne çıkar. PITest'i özellikle **saf domain mantığı (`*.domain.*`)** ve kritik fiyatlandırma/yetkilendirme paketleri üzerinde koşmak saniyeler sürer ve en yüksek değeri üretir.

---

## Flaky Testlerle Mücadele: Ekibin Güvenini Kemiren Sessiz Zehir

Bir test kod değişmeden bazen yeşil, bazen kırmızı yanıyorsa ona **Flaky Test** denir. Flaky testler sadece zaman kaybı değildir; psikolojik bir felakettir. Bir ekipte CI haftada üç kez "yeniden çalıştır (Re-run)" tuşuyla geçiliyorsa, dördüncü kez *gerçek bir bug* yüzünden kırmızı yandığında geliştirici refleksle yine "Re-run"a basar. Test paketi güvenilirliğini kaybettiğinde ölmüştür.

İşte Spring Boot projelerinde flaky testlerin en yaygın 5 kök nedeni ve 2027 çözümleri:

| Flaky Kök Nedeni | Tipik Belirti | 2027 Mühendislik Çözümü |
| :--- | :--- | :--- |
| **`Thread.sleep(2000)` ile asenkron bekleme** | Laptopta geçer, yoğun CI runner'da 2.1 sn sürüp patlar. | **Awaitility** ile deterministik polling (`await().atMost(...)`). |
| **Sistem saatine bağımlılık (`Instant.now()`)** | Ay sonu, gece yarısı veya yaz saati değişiminde patlar. | `Clock.fixed(...)` enjeksiyonu (Ders 2). |
| **Sırasız koleksiyon / `ORDER BY`'sız SQL** | PostgreSQL satırları farklı sırada döndüğünde assert kırılır. | Sorguda `ORDER BY` kullan veya AssertJ'de `containsExactlyInAnyOrder`. |
| **Sabit port (`8080`) veya paylaşılan DB durumu** | Paralel test koşumunda port çakışması veya kirli veri. | `RANDOM_PORT`, Testcontainers ve test öncesi temiz `TRUNCATE` (Ders 3). |
| **Test sırasına bağımlılık** | Tek başına yeşil, tüm paket koşunca kırmızı. | JUnit 5 rastgele sıralama (`MethodOrderer.Random`) ile CI'da gizli bağımlılıkları avla. |

Özellikle Kafka, RabbitMQ veya Spring Modulith `@ApplicationModuleListener` gibi asenkron olayları test ederken `Thread.sleep()` kullanmak kesinlikle yasaktır. Bunun yerine **Awaitility** kullanarak olay gerçekleştiği milisaniyede testi bitir:

```java
package com.bible.order;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;

import java.time.Duration;

import static org.assertj.core.api.Assertions.assertThat;
import static org.awaitility.Awaitility.await;

class OrderEventAsyncIntegrationTest extends AbstractIntegrationTest {

    @Autowired
    private OrderEventPublisher publisher;

    @Autowired
    private InvoiceRepository invoiceRepository;

    @Test
    void generatesInvoiceAsynchronouslyAfterOrderConfirmed() {
        var orderId = publisher.publishOrderConfirmed("cust-99", 450.00);

        // KÖTÜ: Thread.sleep(3000);
        // İYİ: 50 ms aralıklarla kontrol et, hazır olunca anında geç, max 5 sn bekle
        await()
            .atMost(Duration.ofSeconds(5))
            .pollInterval(Duration.ofMillis(50))
            .untilAsserted(() ->
                assertThat(invoiceRepository.findByOrderId(orderId))
                    .isPresent()
                    .get()
                    .extracting("status")
                    .isEqualTo("ISSUED")
            );
    }
}
```

Peki üretim hattını tıkayan inatçı bir flaky testle karşılaştığında ne yapmalısın? **Karantina Stratejisi (Quarantine):** Testi sessizce `@Disabled` yapıp unutma! Onu `@Tag("quarantine")` ile etiketleyip ayrı bir gece CI işine (nightly build) taşı, otomatik bir Jira/Linear bileti aç ve 48 saat içinde kök nedenini çöz.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **%100 Mutasyon Skoru Takıntısı:** Bazı mutantlar "eşdeğer mutant"tır (örneğin bir log satırını veya performans önbelleğini silmek iş sonucunu değiştirmez). Domain çekirdeğinde `%80–90` mutasyon skoru olağanüstü bir hedeftir; `%100` uğruna log mesajlarını assert etmeye çalışma.
2. **Flaky Testleri "Retry Plugin" ile Halının Altına Süpürmek:** Maven Surefire'da `rerunFailingTestsCount=3` açmak, ateşin yükseldiğinde termometreyi buzdolabına koymaktır. Gerçek race condition'ları production'a kadar gizlersin. Retry sadece teşhis ve metrik toplama aracı olarak kullanılmalı, çözüm olarak değil.
3. **AI Ajanına Sınırsız Test Ürettirmek:** Bir PR'da 50 satır üretim kodu için AI'ın ürettiği 900 satırlık gereksiz, tekrarlı test dosyasını merge etmek uzun vadede bakım kâbusudur. Her testin benzersiz bir riski veya iş kuralını koruduğundan emin ol.

---

## Özet ve Altın Kurallar

- **AI + PITest ikilisi geleceğin standardıdır:** AI ajanından spesifikasyona dayalı testler üretmesini iste, sonra PITest ile bu testlerin gerçekten mutant öldürüp öldürmediğini doğrula.
- **Line coverage değil, Mutation Score dürüsttür:** Satır kapsamı kodun *çalıştığını*, mutasyon skoru ise testlerinin *gerçek hataları yakalayabildiğini* kanıtlar.
- **`Thread.sleep()` test kodunda kırmızı alarmdır:** Asenkron ve olay tabanlı Spring Boot akışlarını daima **Awaitility** ile deterministik olarak bekle.
- **Flaky testlere sıfır tolerans:** Yeniden çalıştırıp geçme; kök nedeni bul, gerekiyorsa `@Tag("quarantine")` ile izole edip 48 saat içinde düzelt.

---

## Pratik Görev

Bölüm 18'i tam bir kalite mühendisi gibi kapatmak için şu 3 adımlı pratiği uygula:

1. Ders 1 veya Ders 2'de yazdığın saf domain sınıfına (`OrderPricingPolicy` veya `CouponPolicy`) Maven/Gradle üzerinden **PITest** ekle ve `mvn test-compile org.pitest:pitest-maven:mutationCoverage` komutunu çalıştır.
2. Oluşan `target/pit-reports/index.html` raporunu aç. **Survived (Hayatta Kalan)** en az 2 mutantı incele ve bunları öldürecek eksik sınır-değer testlerini JUnit 5'e ekle (hatta bir AI ajanına sadece PITest raporundaki o satırı verip hedefli test önerisi iste ve sonucu incele).
3. Projendeki herhangi bir testte `Thread.sleep(...)` varsa bunu **Awaitility** ile değiştir; yoksa asenkron `@Async` veya Spring Event dinleyen küçük bir servis yazıp Awaitility ile 50 ms polling'li deterministik entegrasyon testini tamamla.

Tebrikler! Artık test piramidi ve kupasından TDD/BDD'ye, Testcontainers'tan k6 darboğaz avına, PITest'ten flaky test avcılığına kadar **2027 standartlarında eksiksiz bir Yazılım Test Mühendisliği cephaneliğine** sahipsin. Bir sonraki bölümde uygulama güvenliği ve modern savunma mimarilerinde görüşmek üzere!

# Bölüm 18 — Ders 3: Mockito vs. Testcontainers: Spring Boot ile Gerçekçi Entegrasyon Testleri

Bir geliştiricinin kariyerindeki en öğretici anlardan biri, H2 in-memory veritabanında yemyeşil geçen bir JPA sorgusunun üretimdeki PostgreSQL'de `ERROR: operator does not exist: jsonb = character varying` hatasıyla çakıldığı andır. İkincisi ise `Mockito.when(orderRepo.save(any())).thenReturn(fakeOrder)` yazarak %100 test kapsamına ulaştığını sanıp, üretimde Flyway migration'ının eksik bir `UNIQUE` constraint yüzünden patladığını gördüğü andır.

Ders 1'de Test Kupası'nın ağırlık merkezinin entegrasyon testlerine kaydığını, Ders 2'de ise saf iş mantığını dış dünyadan nasıl ayıracağımızı gördük. Şimdi sırada dış dünyanın kendisini—yani veritabanını, mesaj kuyruğunu, önbelleği ve dış HTTP servislerini—**yalan söylemeyen** testlerle doğrulamak var. Ringde iki dev karşı karşıya: **Mockito** ve **Testcontainers**. Spoiler: İkisi düşman değil, doğru yerde kullanıldığında muhteşem bir takım.

---

## H2 ve Aşırı Mock'lama Neden Yalan Söyler?

Yıllarca "veritabanı yavaş, testlerde H2 kullanalım" veya "Repository'yi Mockito ile geçelim" refleksiyle yaşadık. 2027'de bu refleks artık teknik borç fabrikasıdır. Çünkü modern bir Spring Boot uygulamasında hataların büyük kısmı basit `if/else` dallarında değil, **sınır katmanlarında** çıkar:

- PostgreSQL'e özgü özellikler (`JSONB`, `FOR UPDATE SKIP LOCKED`, `pgvector` benzerlik aramaları, kısmi indeksler) H2'de ya hiç çalışmaz ya da farklı davranır.
- Flyway veya Liquibase migration betiklerin gerçek veritabanı motoruna karşı hiç çalışmamışsa, production deploy'u Rus ruletidir.
- `@Transactional` sınırları, isolation seviyeleri ve Hibernate'in `N+1` ya da `LazyInitializationException` sürprizleri mock'lanmış bir repository'de asla ortaya çıkmaz.

> **Altın Kural:** Sahip olduğun altyapıyı (kendi PostgreSQL'in, Redis'in, Kafka'n) **asla mock'lama**; Testcontainers ile gerçeğini ayağa kaldır. Kontrol edemediğin üçüncü parti sistemleri (Stripe, banka POS'u, dış LLM API'si) ise **WireMock** veya **`@MockitoBean`** ile sınırda izole et.

---

## Ne Zaman Mockito, Ne Zaman WireMock, Ne Zaman Testcontainers?

Her araç farklı bir soruyu yanıtlar. Doğru aracı seçmek için şu karar matrisini masanın üstünde tut:

| Araç / Yaklaşım | Ne Zaman Kullanılır? | Ne Zaman Kullanılmaz? | 2027 Spring Boot Karşılığı |
| :--- | :--- | :--- | :--- |
| **Saf Mockito** | Saf unit testte küçük bir Port arayüzünü (`IdGenerator`, `FraudChecker`) simüle ederken veya hata fırlatma (exception) senaryosunu tetiklerken. | Kendi `JpaRepository`'ni, SQL sorgunu veya Spring Security filtreni test ederken. | `@ExtendWith(MockitoExtension.class)` |
| **Spring `@MockitoBean`** | Entegrasyon testinde sadece tek bir dış istemciyi (örn. `SmsClient`) veya yavaş AI çağrısını susturmak istediğinde. | Her test sınıfında farklı bean'leri mock'layarak Spring TestContext önbelleğini paramparça etmek için. | `@MockitoBean` (Spring Boot 3.4+/4.0; eski `@MockBean` yerine!) |
| **WireMock** | Dış bir REST/HTTP API'nin gerçek JSON gövdesini, HTTP 429/503 hatalarını, timeout'larını ve Resilience4j retry/circuit-breaker davranışını test ederken. | Basit bir Java metot çağrısı için (gereksiz HTTP yükü). | `wiremock-spring-boot` / `@EnableWireMock` |
| **Testcontainers** | PostgreSQL (+ `pgvector`), Kafka, Redis, RabbitMQ, Keycloak gibi gerçek altyapı bileşenleriyle uçtan uca entegrasyon doğrularken. | Saf matematiksel veya domain hesaplamaları için (gereksiz ağırlık). | `@ServiceConnection` + `@TestConfiguration` |

---

## Spring Boot 3.4+/4.0 ve Testcontainers ile Gerçekçi Entegrasyon Testi

Spring Boot'un en güzel hediyelerinden biri `@ServiceConnection` anotasyonudur. Eskiden `@DynamicPropertySource` ile `spring.datasource.url`, `username`, `password` yazıp dururduk. Artık Spring Boot container'ı tanıyor ve bağlantı ayarlarını otomatik bağlıyor.

Mimari akışa bir bakalım:

```text
  [ JUnit 5 @SpringBootTest ]
             |
             +---> MockMvcTester / RestClient ---> [ OrderController -> OrderService ]
                                                            |             |
                         (Gerçek DB - @ServiceConnection)   v             v   (İzole Dış API - @MockitoBean)
                                               [ PostgreSQL 17 Container ]  [ PaymentGateway (Mock) ]
                                               (Flyway + Gerçek SQL + JPA)
```

Önce tüm entegrasyon testlerinin paylaşacağı tek bir Testcontainers konfigürasyonu tanımlayalım. Bu konfigürasyonu `src/test/java` altında tutarız; hatta `SpringApplication.from(...).with(TestcontainersConfiguration.class)` ile lokal geliştirme ortamında bile (`bootTestRun`) kullanabiliriz!

```java
package com.bible.order;

import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.context.annotation.Bean;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.utility.DockerImageName;

@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfiguration {

    @Bean
    @ServiceConnection
    PostgreSQLContainer<?> postgresContainer() {
        return new PostgreSQLContainer<>(
            DockerImageName.parse("pgvector/pgvector:pg17")
        ).withReuse(true);
    }
}
```

Şimdi gerçek PostgreSQL + Flyway + Spring MVC + kontrollü `@MockitoBean` kombinasyonuyla taş gibi bir entegrasyon testi yazalım:

```java
package com.bible.order;

import com.bible.order.payment.PaymentGateway;
import com.bible.order.payment.PaymentReceipt;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.assertj.MockMvcTester;

import java.math.BigDecimal;
import java.util.UUID;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

@SpringBootTest
@AutoConfigureMockMvc
@Import(TestcontainersConfiguration.class)
class OrderCheckoutIntegrationTest {

    @Autowired
    private MockMvcTester mvc;

    @Autowired
    private JdbcClient jdbcClient;

    @MockitoBean
    private PaymentGateway paymentGateway;

    @BeforeEach
    void cleanDatabase() {
        jdbcClient.sql("TRUNCATE TABLE orders CASCADE").update();
    }

    @Test
    void createsOrderInPostgresWhenPaymentSucceeds() {
        // Given: Sadece dış ödeme sağlayıcısını izole ediyoruz
        when(paymentGateway.charge(any()))
            .thenReturn(new PaymentReceipt(UUID.randomUUID(), "CAPTURED"));

        // When: Gerçek HTTP isteği -> Controller -> Service -> JPA -> PostgreSQL
        var response = mvc.post().uri("/api/v1/orders")
            .contentType(MediaType.APPLICATION_JSON)
            .content("""
                { "customerId": "cust-42", "amount": 249.90 }
                """);

        // Then: Hem HTTP yanıtını hem de veritabanındaki gerçek satırı doğrula
        assertThat(response).hasStatus(HttpStatus.CREATED);

        var savedAmount = jdbcClient
            .sql("SELECT amount FROM orders WHERE customer_id = :cid")
            .param("cid", "cust-42")
            .query(BigDecimal.class)
            .single();

        assertThat(savedAmount).isEqualByComparingTo("249.90");
    }
}
```

Dikkat et: Bu tek test aynı anda JSON deserialization'ı, Bean Validation'ı, transaction commit'ini, Flyway tablo şemasını, PostgreSQL `NUMERIC` hassasiyetini ve Spring wiring'ini doğruladı. Hem de sadece birkaç saniyede!

---

## TestContext Önbelleğini Koruma: Hızlı Entegrasyon Testlerinin Sırrı

Ekiplerin Testcontainers'tan şikâyet etmesinin 1 numaralı sebebi "yavaş olması" değildir; **Spring TestContext önbelleğini yanlışlıkla kırmalarıdır**.

Spring, aynı konfigürasyona sahip test sınıfları için uygulama bağlamını (ApplicationContext) **yalnızca bir kez** başlatır ve önbelleğe alır. Ama sen bir test sınıfında `@MockitoBean PaymentGateway`, diğerinde `@MockitoBean EmailClient`, üçüncüsünde `@TestPropertySource(properties = "feature.x=true")` eklersen Spring her biri için sıfırdan yeni bir context açar. 20 test sınıfında 20 kez Spring Boot ayağa kalkar ve CI süren 12 dakikaya fırlar.

**Çözüm:** Ortak bir soyut üst sınıf (`AbstractIntegrationTest`) veya birleşik bir `@IntegrationTest` meta-anotasyonu içinde tüm entegrasyon testlerinin paylaşacağı tek bir context konfigürasyonu tanımla. Container bir kez başlar, Spring bir kez ayağa kalkar, yüzlerce entegrasyon testi saniyeler içinde akar.

> **Mühendis Notu:** Spring Boot 3.4 ile birlikte eski `@MockBean` ve `@SpyBean` anotasyonları kullanımdan kaldırıldı (deprecated) ve yerlerini Spring Framework çekirdeğindeki **`@MockitoBean`** ve **`@MockitoSpyBean`** aldı. 2027 projelerinde (Spring Boot 4.0 dahil) daima `org.springframework.test.context.bean.override.mockito.MockitoBean` paketini kullan.

---

## Gerçek Hayatta Ne Zaman Patlar?

1. **Entegrasyon testinin tepesine `@Transactional` koymak:** Birçok geliştirici veritabanını otomatik geri almak (rollback) için `@SpringBootTest` sınıfına `@Transactional` yapıştırır. Büyük tuzak! Test metodu bitince rollback yapıldığı için transaction **hiç commit edilmez**. Dolayısıyla commit anında patlayacak constraint hataları, Hibernate flush sorunları, `REQUIRES_NEW` davranışları ve asenkron/HTTP thread'lerinin (örneğin `WebTestClient` veya `TestRestTemplate` ile ayrı thread'de çalışan isteğin) veriyi görememesi gibi felaketler gizlenir. Temizliği `TRUNCATE` veya `@Sql` ile yap.
2. **`@DirtiesContext` bağımlılığı:** Bir test diğerini bozduğunda çözüm olarak `@DirtiesContext` yapıştırmak, yangın alarmı çalıyor diye alarmın pilini sökmektir. Context'i her testte öldürüp diriltmek CI faturasını katlar; bunun yerine testi kirleten paylaşılan durumu (cache, DB, Kafka topic) temizle.
3. **Container imaj etiketini `:latest` bırakmak:** `postgres:latest` yazdığında bir sabah Docker Hub'da yeni majör sürüm çıkar ve tüm şirketin CI pipeline'ı durur. Daima sabit ve üretimle eşleşen etiket kullan (`pgvector/pgvector:pg17` gibi).
4. **Dış API timeout ve hata durumlarını hiç test etmemek:** `PaymentGateway` hep başarılı dönecek sanma. WireMock ile `503 Service Unavailable` veya `fixedDelay(3000)` simüle edip Resilience4j circuit-breaker ve retry mekanizmanın gerçekten çalıştığını kanıtla.

---

## Özet ve Altın Kurallar

- **Sahip olduğun altyapıyı gerçeğiyle test et:** H2 yerine Testcontainers + `@ServiceConnection` ile üretimle birebir aynı PostgreSQL, Redis veya Kafka motorunu kullan.
- **Mockito'yu doğru sınırda tut:** Kendi veritabanını mock'lamak yerine saf unit testlerde küçük portlar için Mockito, dış üçüncü parti API'ler için `@MockitoBean` veya WireMock kullan.
- **TestContext önbelleğini kutsal say:** Ortak bir `TestcontainersConfiguration` ve tutarlı context konfigürasyonu ile Spring'in tek seferde ayağa kalkmasını sağla; `@DirtiesContext` ve test sınıfı üzerinde `@Transactional` kullanımından kaçın.
- **Gerçek commit'i doğrula:** HTTP katmanından gönderdiğin verinin veritabanına gerçekten yazıldığını `JdbcClient` veya ayrı bir sorguyla doğrula.

---

## Pratik Görev

Bir `NotificationService` düşünelim: Yeni bir sipariş oluşturulduğunda önce PostgreSQL'deki `outbox_events` tablosuna bir kayıt atıyor, ardından harici bir `EmailProvider` REST API'sine HTTP isteği gönderiyor.

**Görevin:**
1. `TestcontainersConfiguration` içinde `PostgreSQLContainer` tanımlayıp `@ServiceConnection` ile bağla.
2. `EmailProvider`'ı **`@MockitoBean`** yerine **WireMock** ile taklit eden bir `@SpringBootTest` yaz.
3. İki senaryoyu doğrula:
   - WireMock `200 OK` döndüğünde `outbox_events` tablosundaki kaydın durumunun `SENT` olarak güncellenmesi.
   - WireMock `503 Service Unavailable` döndüğünde kaydın `RETRY_PENDING` durumunda kalması ve `attempt_count` değerinin artması.

Entegrasyonlarımız artık taş gibi! Ama tek bir kullanıcının isteği çalışıyor diye 10.000 eşzamanlı kullanıcı geldiğinde sistemin ayakta kalacağının garantisi yok. Ders 4'te **k6 ile Yük, Stres ve Performans Testleri ve Darboğaz Avı**na çıkıyoruz!

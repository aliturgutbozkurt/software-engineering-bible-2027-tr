# Bölüm 6 — Ders 1: Yaratımsal Desenler: Factory, Builder ve Spring Dependency Injection

Bir cuma akşamı saat 17:45'te production'da patlayan o meşhur ödeme hatasını hatırlıyor musun? Suçlu ne veritabanıydı ne de ağ gecikmesi. Suçlu, bir geliştiricinin şu satırı yazarken iki `boolean` parametrenin yerini karıştırmasıydı:

```java
// Hangisi 3D Secure, hangisi taksit, hangisi otomatik iade? Kimse bilmiyor!
var request = new PaymentRequest("ORD-991", amount, "TRY", null, null, true, false, true, 3000);
```

Kod derlendi. Testler (mock'larla dolu oldukları için) geçti. Ve sistem, iade edilebilir olması gereken tüm işlemleri otomatik iptal etmeye başladı.

Yazılım mühendisliğinde nesne yaratmak (`new` operatörünü çağırmak) masum görünür ama aslında mimarideki en tehlikeli bağımlılık noktasıdır. `new` yazdığın her yerde somut bir sınıfa çivi çakarsın; değişime kapıyı kapatır, testi zorlaştırır ve karmaşık nesnelerin tutarsız (yarım yamalak) doğmasına zemin hazırlarsın. **Yaratımsal Desenler (Creational Patterns)**, 1994'te Gang of Four (GoF) tarafından tam da bu acıyı dindirmek için kataloglandı. Ancak yıl 2027: Java 21–25 LTS, `record`, `sealed` sınıflar ve Spring Boot 3.4+/4.0 dünyasında bu desenleri 90'ların C++ alışkanlıklarıyla yazmak, elektrikli arabaya karbüratör takmaya benzer.

Gelin, kahvemizi yudumlarken yaratımsal desenlerin 2027'de gerçek hayatta nasıl yaşadığını inceleyelim.

---

## 1. Factory Deseni: "Hangi Somut Sınıf?" Sorusunu Soyutlamak

Factory deseninin tek bir derdi vardır: **Nesneyi kullanan kod, o nesnenin hangi somut sınıftan üretildiğini bilmemelidir.**

Klasik kitaplarda `SimpleFactory`, `FactoryMethod` ve `AbstractFactory` diye üç ayrı başlık görürsün. Modern Java'da bu ihtiyacın %80'ini iki zarif mekanizma çözer: **Static Factory Method** ve **`sealed` tiplerle birleşen Pattern Matching**.

Static Factory Method (`List.of()`, `Optional.empty()`, `Instant.now()`), kurucuların (constructor) aksine **isim taşıyabilir**, her çağrıda yeni nesne yaratmak zorunda değildir ve alt tip döndürebilir. Daha da güzeli, Java 21+ ile gelen `sealed interface` ve exhaustive `switch` birleştiğinde, derleyici bizi eksik senaryolara karşı korur:

```java
public sealed interface PaymentCommand permits CardPayment, FastTransfer, WalletPayment {}

public record CardPayment(String maskedPan, BigDecimal amount, boolean threeDs) implements PaymentCommand {}
public record FastTransfer(String iban, BigDecimal amount) implements PaymentCommand {}
public record WalletPayment(String walletId, BigDecimal amount) implements PaymentCommand {}

public final class PaymentProcessorFactory {

    public static PaymentProcessor create(PaymentCommand command, PaymentProperties props) {
        return switch (command) {
            case CardPayment c when c.threeDs() -> new ThreeDsCardProcessor(props.cardTimeout());
            case CardPayment c                  -> new DirectCardProcessor(props.cardTimeout());
            case FastTransfer f                 -> new FastTransferProcessor(props.tcmbEndpoint());
            case WalletPayment w                -> new WalletProcessor(props.walletApiKey());
        };
    }
}
```

Buradaki güzelliğe dikkat et: `default` bloğu yok! Yarın `CryptoPayment` diye yeni bir tip eklersen, `switch` ifadesi **derleme zamanında (compile-time)** hata verir. Unutulan `if-else` yüzünden production'da `IllegalArgumentException` yemek tarih oldu.

> **Altın Kural:** Nesne üretim mantığın büyüyorsa ve dış bağımlılıklara (HTTP client, DB repository) ihtiyaç duyuyorsa statik factory'de ısrar etme; işi Spring IoC container'a devret.

---

## 2. Builder Deseni: Teleskopik Kuruculara ve Null Çorbasına Son

Girişteki 9 parametreli `PaymentRequest` faciasını hatırladın mı? İsteğe bağlı parametreler çoğaldıkça geliştiriciler ya 6 farklı aşırı yüklenmiş kurucu (telescoping constructors) yazar ya da parametresiz kurucu açıp 12 tane `setter` çağırır. İlk yöntem okunmazdır; ikinci yöntem ise nesneyi **değiştirilebilir (mutable)** ve yarım yamalak (inconsistent) hale getirir.

**Builder deseni**, karmaşık ve değişmez (immutable) nesneleri adım adım, okunaklı bir akışla (fluent API) inşa etmemizi sağlar. 2027'de Java `record` yapısının **compact constructor** özelliğiyle Builder'ı birleştirdiğinde hem okunaklılık hem de kurşun geçirmez doğrulama (validation) elde edersin:

```java
public record AiAgentRequest(
        String model,
        String prompt,
        double temperature,
        Duration timeout,
        boolean streaming
) {
    // Compact constructor: Builder kullanılsa da kullanılmasa da değişmez kurallar (invariants) korunur!
    public AiAgentRequest {
        if (model == null || model.isBlank()) throw new IllegalArgumentException("Model boş olamaz");
        if (prompt == null || prompt.isBlank()) throw new IllegalArgumentException("Prompt boş olamaz");
        if (temperature < 0.0 || temperature > 2.0) throw new IllegalArgumentException("Temperature 0-2 aralığında olmalı");
        timeout = (timeout == null) ? Duration.ofSeconds(15) : timeout;
    }

    public static Builder builder() {
        return new Builder();
    }

    public static final class Builder {
        private String model = "gemini-2.5-pro";
        private String prompt;
        private double temperature = 0.2;
        private Duration timeout = Duration.ofSeconds(15);
        private boolean streaming = false;

        public Builder model(String model) { this.model = model; return this; }
        public Builder prompt(String prompt) { this.prompt = prompt; return this; }
        public Builder temperature(double temperature) { this.temperature = temperature; return this; }
        public Builder timeout(Duration timeout) { this.timeout = timeout; return this; }
        public Builder streaming(boolean streaming) { this.streaming = streaming; return this; }

        public AiAgentRequest build() {
            return new AiAgentRequest(model, prompt, temperature, timeout, streaming);
        }
    }
}
```

Kullanımı şiir gibidir:

```java
var request = AiAgentRequest.builder()
        .prompt("Bu SQL sorgusundaki N+1 problemini analiz et")
        .temperature(0.1)
        .streaming(true)
        .build();
```

> **Mühendis Notu:** Lombok'un `@Builder` anotasyonunu kullanıyorsan dikkat! Lombok varsayılan olarak alanlara başlangıç değeri atamaz (`@Builder.Default` unutulursa `0` veya `null` kalır) ve compact constructor yazmazsan doğrulama yapmaz. 3-4 parametreli basit bir `record` için Builder yazma; sadece 5+ parametreli veya bolca opsiyonel/varsayılan değeri olan nesnelerde Builder'a başvur.

---

## 3. Spring Dependency Injection: Singleton ve Factory'nin Endüstriyel Hali

GoF kitabındaki **Singleton** desenini (`private static Instance` + `double-checked locking`) bugün bir kurumsal Java projesinde elle yazıyorsan, code review'da çayını dökmeden masadan kalkman zor. Çünkü klasik Singleton, gizli bir global durumdur (global state); birim testlerde (unit test) mock'lanamaz, yaşam döngüsü yönetilemez.

Spring Framework'ün **IoC (Inversion of Control) Container** yapısı, aslında endüstriyel ölçekte bir **Factory + Singleton Registry** birleşimidir. Nesneyi sen `new` ile yaratmazsın; "bana şu arayüzü (interface) sağlayan bir bileşen ver" dersin, Spring bağımlılık grafiğini çözer ve **Constructor Injection** ile teslim eder.

```text
+-------------------------------------------------------------------+
|                     Spring ApplicationContext                     |
|  1. Component Scan & @Configuration (@Bean Factory Metotları)     |
|  2. Bağımlılık Grafiği Çözümleme (DAG - Döngü Kontrolü)           |
|  3. Bean Yaşam Döngüsü (Singleton / Prototype / Request Scope)    |
+---------------------------------+---------------------------------+
                                  | Constructor Injection (final)
                                  v
+-------------------------------------------------------------------+
|  CheckoutService                                                  |
|   ├── Map<String, PaymentGateway> gateways  <-- Dinamik Factory!  |
|   └── MeterRegistry metrics                 <-- Observability     |
+-------------------------------------------------------------------+
```

Spring Boot 3.4+/4.0'da Factory deseninin en temiz ve kurumsal hali, tüm implementasyonları bir `List` veya `Map` olarak enjekte etmektir:

```java
public interface PaymentGateway {
    String providerCode();
    PaymentResult charge(BigDecimal amount);
}

@Service
public class CheckoutService {

    private final Map<String, PaymentGateway> gateways;

    // Tek constructor varsa @Autowired yazmaya gerek yok!
    public CheckoutService(List<PaymentGateway> gatewayList) {
        this.gateways = gatewayList.stream()
                .collect(Collectors.toUnmodifiableMap(
                        PaymentGateway::providerCode,
                        Function.identity()
                ));
    }

    public PaymentResult pay(String providerCode, BigDecimal amount) {
        var gateway = Optional.ofNullable(gateways.get(providerCode))
                .orElseThrow(() -> new IllegalArgumentException("Desteklenmeyen sağlayıcı: " + providerCode));
        return gateway.charge(amount);
    }
}
```

Yeni bir ödeme sağlayıcısı (`@Component public class IyzicoGateway implements PaymentGateway`) eklediğinde `CheckoutService`'e **tek satır dokunmazsın**. Open/Closed Prensibi, Spring DI ile kendiliğinden hayat bulur.

### Klasik GoF vs. 2027 Java & Spring Boot Karşılaştırması

| Klasik GoF Deseni | 2027 Modern Java & Spring Boot Karşılığı | Ne Zaman Kullanmalı? |
| :--- | :--- | :--- |
| **Singleton** | Spring `@Service` / `@Component` (varsayılan singleton scope) | Durumsuz (stateless) servisler, repository'ler, client'lar |
| **Factory Method / Abstract Factory** | `sealed` + `switch`, `@Bean` + `@ConditionalOnProperty`, `Map<K, Bean>` | Çalışma zamanında veya konfigürasyona göre strateji/sağlayıcı seçerken |
| **Builder** | Java `record` (compact constructor) + Fluent Builder / Staged Builder | 5+ parametreli, opsiyonel ve değişmez (immutable) DTO/Konfigürasyon nesneleri |
| **Prototype** | `record` kopyalama metotları (`withX()`) veya `@Scope("prototype")` | Her çağrıda taze durum (state) gerektiren hafif kopyalar |

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Field Injection (`@Autowired` alan üzerine koymak):** Test yazarken Spring Context'i ayağa kaldırmadan bağımlılık veremezsin, alanlar `final` olamaz ve sınıfın 12 bağımlılığı olduğunu (God Object kokusu!) fark etmezsin. Her zaman **Constructor Injection** kullan.
2. **Durumlu (Stateful) Singleton Bean:** Spring bean'leri varsayılan olarak singleton'dır. Bir `@Service` içine `private User currentUser;` gibi bir alan koyarsan, özellikle Java 21+ **Virtual Threads** ile saniyede binlerce eşzamanlı istek geldiğinde Ahmet'in faturası Mehmet'in ekranında görünür. Singleton bean'ler **kesinlikle stateless** olmalıdır.
3. **Gereksiz Factory Enflasyonu:** Sadece tek bir implementasyonu olan ve gelecekte değişmeyecek bir sınıf için `InvoiceCreatorFactoryProvider` yazmak mimari değil, ego tatminidir. (Ders 4'te over-engineering avına çıktığımızda bunları tek tek temizleyeceğiz.)
4. **Döngüsel Bağımlılık (Circular Dependency):** `OrderService` -> `PaymentService` -> `OrderService` döngüsü Spring Boot'ta artık varsayılan olarak uygulamayı başlatmaz. Çözüm `@Lazy` yaması atmak değil, ortak mantığı üçüncü bir servise çıkarmak veya olay (event) tabanlı iletişime geçmektir.

---

## Özet ve Altın Kurallar

- **`new` operatörü bir bağımlılık sözleşmesidir:** İş mantığı taşıyan servisleri `new` ile değil, Spring **Constructor Injection** ile al; değer nesnelerini (DTO, Record) rahatça `new` veya Builder ile üret.
- **Immutability + Validation:** Builder desenini Java `record` ve compact constructor ile birleştirerek geçersiz nesnelerin bellekte doğmasını imkânsız hale getir.
- **Statik değil, kapalı hiyerarşi:** Tür bazlı factory yazıyorsan `sealed interface` + `switch` kullanarak derleyiciyi senin yerine nöbet tuttur.
- **Spring Singleton'ı = Stateless:** Elle Singleton yazma; Spring'in singleton bean'lerini kullan ama içlerinde asla kullanıcıya/isteğe özel değişken tutma.

---

## Pratik Görev

Eski bir Spring Boot projesinde aşağıdaki gibi çirkin bir bildirim (notification) servisi devraldığını hayal et:

```java
@Service
public class LegacyNotificationService {
    @Autowired private SmtpClient smtpClient;
    @Autowired private SmsClient smsClient;

    public void send(String channel, String to, String subject, String body, boolean urgent, int retryCount, String locale) {
        if ("EMAIL".equals(channel)) {
            smtpClient.sendMail(to, subject, body, urgent, retryCount, locale);
        } else if ("SMS".equals(channel)) {
            smsClient.sendSms(to, body, retryCount);
        } else {
            throw new RuntimeException("Bilinmeyen kanal");
        }
    }
}
```

**Görevin:**
1. 7 parametreli metot imzasını, compact constructor doğrulaması içeren değişmez bir `NotificationPayload` (`record` + Builder) nesnesine dönüştür (`retryCount` varsayılan 3, `locale` varsayılan `"tr-TR"` olsun).
2. `NotificationChannel` arayüzünü tasarla (`EMAIL`, `SMS` ve yeni eklenecek `PUSH` kanalları için).
3. `LegacyNotificationService` içindeki `@Autowired` alan enjeksiyonunu ve `if-else` bloğunu tamamen kaldır; Spring Constructor Injection ile `List<NotificationChannel>` alıp `Map` tabanlı bir factory/dispatcher yapısına geçir.
4. Yeni bir `WhatsAppChannel` eklendiğinde servis sınıfında tek bir satır bile değiştirmemen gerektiğini doğrula.

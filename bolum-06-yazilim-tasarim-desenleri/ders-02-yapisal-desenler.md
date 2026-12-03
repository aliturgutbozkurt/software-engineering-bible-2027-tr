# Bölüm 6 — Ders 2: Yapısal Desenler: Adapter, Facade, Decorator ve Spring AOP Proxy

İngiltere'ye gittiğinde telefonunu şarj etmek için duvarı kırıp elektrik tesisatını değiştirmezsin; cebinden küçücük bir priz dönüştürücü çıkarırsın. İyi bir restoranda da mutfağa girip kasapla, sos şefiyle ve bulaşıkçıyla ayrı ayrı konuşmazsın; garsona siparişini verirsin, o arka plandaki tüm kaosu yönetir.

Yazılımda da sınıfları ve bileşenleri birbirine kırılgan olmayan, esnek ve okunaklı biçimde bağlamanın sanatı **Yapısal Desenler (Structural Patterns)** ile başlar. Ders 1'de nesneleri nasıl temiz yaratacağımızı ve Spring Dependency Injection ile nasıl yöneteceğimizi gördük. Şimdi o nesneleri birbirine bağlarken, dış dünyanın çirkin API'lerinden korunurken ve `@Transactional` gibi Spring sihirlerinin perde arkasını çözerken hangi yapısal desenlerin hayat kurtardığına bakalım.

---

## 1. Adapter Deseni: Dış Dünyanın Çirkinliğini Domain'den Uzak Tutmak

Gerçek hayatta hiçbir üçüncü parti API senin tertemiz domain modeline uymaz. Bir banka sana 2008'den kalma XML döner, bir kargo şirketi `status_cd: "04"` gibi şifreli alanlar yollar, bir yapay zekâ servisi bambaşka bir JSON şeması ister. Bu çirkinliği doğrudan servis katmanına sokarsan, yarın sağlayıcı değiştirdiğinde projenin yarısını yeniden yazarsın.

**Adapter**, uyumsuz bir arayüzü sisteminin beklediği temiz arayüze çeviren bir **Anti-Corruption Layer (Bozulma Önleyici Katman)** görevi görür. Ders 1'de tanımladığımız `PaymentGateway` arayüzüne eski bir banka SDK'sını Spring Boot 3.4+/4.0'ın modern `RestClient` aracıyla nasıl adapte edeceğimize bakalım:

```java
// Bizim temiz domain arayüzümüz (Port)
public interface PaymentGateway {
    String providerCode();
    PaymentResult charge(BigDecimal amount);
}

// Dış dünyanın çirkin API'sini kendi arayüzümüze çeviren Adapter
@Component
public class LegacyBankAdapter implements PaymentGateway {

    private final RestClient restClient;

    public LegacyBankAdapter(RestClient.Builder builder, @Value("${bank.url}") String baseUrl) {
        this.restClient = builder.baseUrl(baseUrl).build();
    }

    @Override
    public String providerCode() {
        return "LEGACY_BANK";
    }

    @Override
    public PaymentResult charge(BigDecimal amount) {
        // Banka kuruş cinsinden String bekliyor ve "OK_00" dönüyor
        var legacyReq = new LegacyBankXmlRequest(amount.movePointRight(2).toPlainString());
        var response = restClient.post()
                .uri("/v1/pos/debit")
                .body(legacyReq)
                .retrieve()
                .body(LegacyBankXmlResponse.class);

        boolean success = response != null && "OK_00".equals(response.resultCode());
        return new PaymentResult(success, response != null ? response.txId() : "N/A");
    }
}
```

Domain katmanımız `"OK_00"` diye bir şeyin varlığından bile habersizdir. Yarın banka API'sini değiştirirse sadece `LegacyBankAdapter` değişir.

---

## 2. Facade Deseni: Karmaşık Alt Sistemlere Tek ve Temiz Bir Kapı

Bir e-ticaret siparişini onaylamak için stok düşmen, ödemeyi çekmen, kargo etiketi oluşturman, faturayı kesmen ve OpenTelemetry metriği basman gerekiyor. Eğer `OrderController` bu 5 servisi tek tek çağırırsa, kontrolcü şişer ve aynı akışı bir Kafka consumer'dan tetiklemek istediğinde kodu kopyalamak zorunda kalırsın.

**Facade**, karmaşık bir alt sistemler topluluğunun önüne tek, sade ve amaca yönelik bir giriş kapısı koyar. 2027'de **Spring Modulith** ile modüler monolit geliştirirken Facade deseni altın değerindedir: modülün içindeki 10 tane karmaşık servisi `package-private` (gizli) tutarsın, dış dünyaya sadece tek bir `public` Facade açarsın.

```java
@Service
public class OrderCheckoutFacade {

    private final InventoryService inventory;
    private final CheckoutService checkout; // Ders 1'deki dinamik ödeme servisi
    private final InvoiceService invoices;
    private final ApplicationEventPublisher events;

    public OrderCheckoutFacade(InventoryService inventory, CheckoutService checkout,
                               InvoiceService invoices, ApplicationEventPublisher events) {
        this.inventory = inventory;
        this.checkout = checkout;
        this.invoices = invoices;
        this.events = events;
    }

    public OrderReceipt completeCheckout(CheckoutCommand cmd) {
        inventory.reserve(cmd.items());
        var payment = checkout.pay(cmd.providerCode(), cmd.totalAmount());
        if (!payment.success()) {
            inventory.release(cmd.items());
            throw new PaymentFailedException(payment.txId());
        }
        var invoiceId = invoices.issue(cmd.customerId(), payment.txId());
        events.publishEvent(new OrderCompletedEvent(cmd.orderId(), invoiceId));
        return new OrderReceipt(cmd.orderId(), invoiceId, payment.txId());
    }
}
```

> **Altın Kural:** Facade bir **orkestratördür**, iş mantığı çöplüğü değildir. Eğer Facade içinde karmaşık vergi hesapları, indirim algoritmaları veya 100 satırlık `if-else` blokları birikiyorsa, o artık Facade değil, kılık değiştirmiş bir God Object'tir.

---

## 3. Decorator Deseni: Kalıtım Bataklığına Düşmeden Yetenek Eklemek

Diyelim ki bir `ExchangeRateClient` arayüzün var. Önce ona **önbellekleme (caching)** eklemek istedin. Sonra **hız sınırlama (rate limiting)**, ardından **metrik toplama** gerekti. Kalıtım (inheritance) kullanırsan `CachedRateLimitedMeteredExchangeRateClient` gibi kâbus sınıf kombinasyonlarına saplanırsın.

**Decorator (Süsleyici)** deseni, *kalıtım yerine bileşim (composition over inheritance)* ilkesinin ders kitabı örneğidir: Aynı arayüzü implemente eden bir sınıf, içine aynı arayüzden başka bir nesne alır ve onun çağrısını sararak yeni davranış ekler. (Java'daki `new BufferedReader(new InputStreamReader(inputStream))` yapısı tam olarak budur.)

```java
public interface ExchangeRateClient {
    BigDecimal getRate(String from, String to);
}

// Asıl işi yapan bileşen
@Component("rawExchangeRateClient")
public class TcmbExchangeRateClient implements ExchangeRateClient {
    @Override
    public BigDecimal getRate(String from, String to) {
        // Gerçek HTTP çağrısı...
        return new BigDecimal("34.50");
    }
}

// Decorator: Aynı arayüzü uygular, asıl bileşeni sarar ve @Primary ile öne çıkar
@Primary
@Component
public class CachingExchangeRateDecorator implements ExchangeRateClient {

    private final ExchangeRateClient delegate;
    private final Cache<String, BigDecimal> cache;

    public CachingExchangeRateDecorator(
            @Qualifier("rawExchangeRateClient") ExchangeRateClient delegate,
            Cache<String, BigDecimal> cache) {
        this.delegate = delegate;
        this.cache = cache;
    }

    @Override
    public BigDecimal getRate(String from, String to) {
        String key = from + "_" + to;
        return cache.get(key, k -> delegate.getRate(from, to));
    }
}
```

İstemciler hâlâ sadece `ExchangeRateClient` enjekte eder; arada bir cache katmanı olduğundan haberleri bile yoktur.

---

## 4. Proxy Deseni ve Spring AOP: `@Transactional` Neden Bazen Çalışmaz?

Gelelim mülakatların ve production krizlerinin bir numaralı yıldızına: **Proxy Deseni**.

Proxy yapısal olarak Decorator'a çok benzer; o da asıl nesnenin önüne geçer ve aynı arayüzü sunar. Farkı niyetindedir: Decorator yeni işlevsellik katarken, Proxy asıl nesneye **erişimi kontrol eder** veya **kesişen ilgileri (cross-cutting concerns)** — transaction, güvenlik, cache, observability, Resilience4j retry — şeffaf biçimde uygular.

Spring Boot'ta bir metodun üzerine `@Transactional`, `@Cacheable` veya `@Observed` yazdığında, Spring o sınıfı doğrudan enjekte etmez; etrafını çalışma zamanında (runtime) **CGLIB** veya **JDK Dynamic Proxy** ile sarar:

```text
  [Caller / Controller]
            │
            │ 1. completeOrder() çağrısı
            ▼
  +-----------------------------------------------+
  |        Spring AOP Proxy (CGLIB)               |
  |  -> Transaction Başlat / Span Aç (OTel)       |
  |  -> Yetki Kontrolü (@PreAuthorize)            |
  +-----------------------+-----------------------+
                          │ 2. Asıl metoda delege et
                          ▼
  +-----------------------------------------------+
  |        OrderService (Target Bean)             |
  |  public void completeOrder() {                |
  |      this.saveAuditLog();  <-- DİKKAT!        |
  |      // Proxy'yi PAS GEÇER (Self-Invocation!) |
  |  }                                            |
  +-----------------------------------------------+
```

İşte o meşhur tuzak! Eğer `completeOrder()` içinden aynı sınıfın başka bir `@Transactional(propagation = REQUIRES_NEW)` metodunu `this.saveAuditLog()` diye çağırırsan, çağrı Proxy'den geçmez; doğrudan nesnenin kendisine gider ve yeni transaction **açılmaz**.

Kendi kesen ilgini (örneğin kritik finansal metotlarda otomatik denetim kaydı ve süre ölçümü) Spring AOP ile birkaç satırda yazabilirsin:

```java
@Aspect
@Component
public class AuditExecutionAspect {

    private static final Logger log = LoggerFactory.getLogger(AuditExecutionAspect.class);

    @Around("@annotation(audited)")
    public Object audit(ProceedingJoinPoint pjp, Audited audited) throws Throwable {
        long start = System.nanoTime();
        try {
            Object result = pjp.proceed();
            long elapsedMs = (System.nanoTime() - start) / 1_000_000;
            log.info("Audit OK | action={} method={} durationMs={}",
                    audited.action(), pjp.getSignature().toShortString(), elapsedMs);
            return result;
        } catch (Throwable ex) {
            log.warn("Audit FAIL | action={} reason={}", audited.action(), ex.getMessage());
            throw ex;
        }
    }
}
```

> **Mühendis Notu:** Spring Boot 3.4+/4.0'da GraalVM Native Image veya AOT (Ahead-of-Time) derleme hedefliyorsan, Spring AOP proxy'leri build zamanında üretilebilir. Ancak ne olursa olsun, **iş mantığını (business logic) asla AOP Aspect'lerinin içine gizleme**. AOP sadece loglama, metrik, güvenlik, cache ve transaction gibi teknik kesişen ilgiler içindir.

### Yapısal Desenler Karşılaştırma Tablosu

| Desen | Temel Amaç | Arayüz Değişir mi? | 2027 Spring Boot Karşılığı |
| :--- | :--- | :--- | :--- |
| **Adapter** | Uyumsuz dış API'yi kendi arayüzüne çevirmek | Evet (farklı arayüzü uyarlar) | `RestClient` / gRPC / MCP client sarmalayıcı `@Component`'ler |
| **Facade** | Çoklu alt sistemi tek basit giriş noktasında toplamak | Evet (sadeleştirilmiş yeni arayüz) | Modül giriş servisleri (Spring Modulith Public API) |
| **Decorator** | Nesneye dinamik olarak yeni davranış katmanları eklemek | Hayır (aynı arayüzü korur) | `@Primary` + `@Qualifier` ile sarmalanmış bean zincirleri |
| **Proxy** | Erişim kontrolü ve kesişen teknik ilgileri yönetmek | Hayır (şeffaf vekil) | Spring AOP (`@Transactional`, `@Cacheable`, `@Observed`, `@Retry`) |

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Self-Invocation (Kendini Çağırma) Körlüğü:** Aynı sınıf içinde `@Transactional` veya `@Cacheable` metodunu `this.metot()` ile çağırmak. Çözüm: İlgili metodu ayrı bir Spring bean'ine (örneğin `AuditLogService`) taşımaktır; sınıfın kendi kendini enjekte etmesi gibi hilelerden uzak dur.
2. **`private` veya `final` Metotlara Anotasyon Koymak:** CGLIB proxy alt sınıf (subclass) üreterek çalışır; `private` veya `final` metotları override edemez. `@Transactional private void save()` sessizce hiçbir şey yapmaz.
3. **Decorator Zincirinde Yanlış Sıralama:** `RetryDecorator` içine `CachingDecorator` koyarsan, hata durumunda aynı başarısız çağrıyı gereksiz yere cache katmanından geçirirsin; tam tersi `Cache -> CircuitBreaker -> Retry -> ActualClient` sırası hem ağ trafiğini hem de gecikmeyi korur.
4. **Sızdıran Adapter (Leaky Abstraction):** Adapter metodunun imzasında dış kütüphaneye ait `StripeException` veya `LegacyXmlDto` döndürüyorsan, Adapter amacına ulaşmamış demektir. Hataları da kendi domain exception'larına çevir.

---

## Özet ve Altın Kurallar

- **Dış dünyayı kapıda çevir (Adapter):** Üçüncü parti SDK ve API'lerin veri tipleri ile hataları asla domain katmanına sızmamalıdır.
- **Karmaşıklığı tek kapıda topla (Facade):** Çok servisli iş akışlarını Facade arkasında orkestre et, ama iş kurallarını ilgili domain servislerinde bırak.
- **Kalıtım yerine bileşim (Decorator):** Çapraz yetenek kombinasyonları için sınıf patlaması yaratma; aynı arayüzü saran hafif decorator'lar kullan.
- **Spring AOP bir Proxy'dir:** `@Transactional`, `@Cacheable` ve `@Observed` çağrılarının çalışması için çağrının dışarıdan, yani Proxy üzerinden gelmesi şarttır; `private` metotlarda ve self-invocation'da çalışmaz.

---

## Pratik Görev

Aşağıdaki problemli `ReportService` sınıfını incele:

```java
@Service
public class ReportService {
    private final ExternalPdfApiClient pdfApi; // 3. parti kütüphane, IOException ve RawPdfBlob döner
    private final ReportRepository repository;

    public ReportService(ExternalPdfApiClient pdfApi, ReportRepository repository) {
        this.pdfApi = pdfApi;
        this.repository = repository;
    }

    public byte[] generateAndSave(String reportId) throws IOException {
        RawPdfBlob blob = pdfApi.render(reportId, "v2_legacy");
        saveMetadata(reportId, blob.bytes().length); // BUG: Transaction çalışmıyor!
        return blob.bytes();
    }

    @Transactional
    private void saveMetadata(String reportId, int size) {
        repository.save(new ReportMetadata(reportId, size, Instant.now()));
    }
}
```

**Görevin:**
1. `PdfRenderer` adında temiz bir domain arayüzü tanımla ve `ExternalPdfApiClient`'ı saran bir **Adapter** yaz (`IOException` yerine domain'e özel `ReportGenerationException` fırlatsın).
2. `PdfRenderer` için aynı raporu 10 dakika boyunca tekrar üretmemeyi sağlayan bir **Decorator** (`CachingPdfRendererDecorator`) tasarla.
3. `saveMetadata` metodundaki hem `private` hem de **self-invocation** kaynaklı `@Transactional` hatasını temiz bir mimariyle (ilgili sorumluluğu ayrı bir bean'e ayırarak) çöz.

# Bölüm 3 — Ders 3: Hata Yönetimi Stratejileri: Exception, ProblemDetail ve Graceful Degradation

Ders 2'de fonksiyonlarımızın mutlu yolunu (happy path) guard clause'larla pürüzsüz hale getirdik. Ama dürüst olalım: Production'da mutlu yol yalnızca iyi niyetli bir temennidir. Saat 21:00, Şampiyonlar Ligi finali başlamak üzere ve yemek sipariş uygulamanın trafiği on katına çıkıyor. Tam o sırada "Sana Özel Öneriler" mikroservisi yavaşlayıp zaman aşımına düşüyor. Bir mühendisin aylar önce yazdığı `catch (Exception e) { return null; }` satırı yüzünden ana sayfa `NullPointerException` ile patlıyor, üstelik API yanıtı ham Java stack trace'ini müşterinin telefonuna kadar fırlatıyor. Sonuç? Öneri kutusu yüzünden kimse pizza sipariş edemiyor.

İyi yazılım mühendisliği, her şey yolundayken çalışan kod yazmak değildir; **ağ koptuğunda, veritabanı yavaşladığında veya kullanıcı beklenmedik bir veri gönderdiğinde sistemin nasıl davranacağını bilinçli olarak tasarlamaktır.**

## Exception mı, Sealed Result mı? Ne Zaman Hangisi?

Java dünyasında yıllarca iki uç arasında savrulduk: Her yere `throws` yazdıran checked exception çilesi ve her iş kuralını `RuntimeException` fırlatarak çözen "exception ile `if-else` yazma" alışkanlığı. 2027'de modern Java (Java 21–25 LTS) bize çok daha net ve şık bir ayrım sunuyor:

- **Beklenmeyen teknik/altyapı hataları** (veritabanı bağlantısı koptu, disk doldu, ağ zaman aşımı) için **Unchecked Exception** kullan. Bu durumlar olağan iş akışının parçası değildir; yukarı doğru fırlatılıp merkezi hata yöneticisinde yakalanmalıdır.
- **İş alanının beklenen sonuçları** (bakiye yetersiz, kupon süresi dolmuş, 3D Secure doğrulaması gerekiyor) için **`sealed interface` + `record`** tabanlı sonuç tipleri kullan.

| Hata / Durum Türü | Örnek | Önerilen Strateji | Neden? |
| :--- | :--- | :--- | :--- |
| **Beklenen İş Sonucu** | Yetersiz bakiye, süresi dolmuş kupon | `sealed interface` Result modeli | Derleyici tüm dalları (`switch`) kontrol eder; stack trace maliyeti yoktur. |
| **Domain Kuralı İhlali** | Negatif miktar, geçersiz durum geçişi | Özel Unchecked Exception (`DomainException`) | İstemci hatasıdır (4xx); merkezi katmanda `ProblemDetail`'e çevrilir. |
| **Altyapı / Dış Sistem Hatası** | DB timeout, 3. parti API 503 | Exception + Circuit Breaker / Retry | Tekrar denenebilir veya degrade edilebilir; sistemin çekirdeğini korumalıdır. |
| **Programlama Hatası (Bug)** | Null dereference, imkânsız durum | Fail-fast (`IllegalStateException` vb.) | Gizlenmemeli; hemen yakalanıp alarm üretmelidir. |

Modern Java'da bir ödeme sonucunu exception fırlatmadan nasıl tertemiz modelleyebileceğimize bakalım:

```java
public sealed interface PaymentOutcome permits
        PaymentOutcome.Authorized,
        PaymentOutcome.InsufficientFunds,
        PaymentOutcome.Requires3dsChallenge {

    record Authorized(String transactionId, Money chargedAmount) implements PaymentOutcome {}
    record InsufficientFunds(Money missingAmount) implements PaymentOutcome {}
    record Requires3dsChallenge(URI redirectUrl) implements PaymentOutcome {}
}
```

Bu modeli çağıran katmanda Pattern Matching `switch` kullandığında, yeni bir durum (örneğin `CardBlocked`) eklediğinde derleyici seni tüm çağrı noktalarında uyarır. Sessizce unutulan hata senaryosu diye bir şey kalmaz.

> **Altın Kural:** Exception'ları yalnızca gerçekten **istisnai** durumlar için fırlat. Saniyede yüzlerce kez yaşanabilen "kupon geçersiz" veya "bakiye yetersiz" gibi olağan iş senaryolarında exception fırlatmak, hem akışı gizler hem de her seferinde stack trace doldurarak gereksiz CPU maliyeti yaratır.

## RFC 9457 ve Spring Boot ProblemDetail: API Hatalarında Standart Dil

Her servisin kendi hata JSON'ını uydurduğu (`{ "err": 1 }`, `{ "errorMessage": "..." }`, `{ "ok": false }`) karanlık günler artık geride kaldı. **RFC 9457** (*Problem Details for HTTP APIs*), HTTP hataları için evrensel bir sözleşme sunar ve Spring Boot 3.4+/4.0 bunu `ProblemDetail` sınıfıyla kutudan çıktığı gibi destekler.

Üstelik OpenTelemetry / Micrometer çağında, istemciye dönen her hata yanıtına `traceId` ve `errorCode` eklemek destek süreçlerini dramatik biçimde hızlandırır. Müşteri *"Ödeme yapamadım"* dediğinde, sadece `traceId`'yi alıp tüm mikroservis izini saniyeler içinde açabilirsin.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);
    private final Tracer tracer;

    public GlobalExceptionHandler(Tracer tracer) {
        this.tracer = tracer;
    }

    @ExceptionHandler(OrderNotFoundException.class)
    public ProblemDetail handleOrderNotFound(OrderNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.NOT_FOUND,
                "İstenen sipariş bulunamadı."
        );
        problem.setType(URI.create("https://api.acme.com/errors/order-not-found"));
        problem.setTitle("Sipariş Bulunamadı");
        problem.setProperty("errorCode", "ORDER_NOT_FOUND");
        problem.setProperty("traceId", currentTraceId());
        return problem;
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleUnexpected(Exception ex) {
        String traceId = currentTraceId();
        log.error("Beklenmeyen sistem hatası [traceId={}]", traceId, ex);

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR,
                "İşleminiz şu an gerçekleştirilemiyor. Lütfen kısa süre sonra tekrar deneyin."
        );
        problem.setTitle("Sunucu Hatası");
        problem.setProperty("traceId", traceId);
        return problem;
    }

    private String currentTraceId() {
        return Optional.ofNullable(tracer.currentSpan())
                .map(span -> span.context().traceId())
                .orElse("unavailable");
    }
}
```

Bu handler, istemciye `Content-Type: application/problem+json` başlığıyla şu temiz yanıtı döner:

```json
{
  "type": "https://api.acme.com/errors/order-not-found",
  "title": "Sipariş Bulunamadı",
  "status": 404,
  "detail": "İstenen sipariş bulunamadı.",
  "errorCode": "ORDER_NOT_FOUND",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

Dikkat et: `handleUnexpected` bloğunda `ex.getMessage()` veya stack trace asla istemciye dönülmez! Gerçek hata sadece sunucu loglarına (ve OpenTelemetry span'ına) yazılır; dış dünyaya yalnızca güvenli bir mesaj ve `traceId` verilir.

## Graceful Degradation: Sistem Çökmesin, Zarifçe Yavaşlasın

Şampiyonlar Ligi akşamındaki pizza örneğine dönelim. Bir sistemin tüm bileşenleri eşit kritikliğe sahip değildir. **Ödeme** kritik çekirdektir; **kişiselleştirilmiş öneriler**, **yorum özeti** veya **puan bakiyesi** ise ikincil özelliklerdir. İkincil bir servis çöktüğünde ana akışın da onunla birlikte uçurumdan atlamasına izin vermemelisin. İşte buna **Graceful Degradation (Zarif Bozunum)** diyoruz.

```text
  İstemci İsteği (Ana Sayfa)
            │
            ▼
  [ Resilience4j Circuit Breaker ]
       │                    │
 (Kapalı / Sağlıklı)   (Açık / Timeout)
       │                    │
       ▼                    ▼
  Canlı Öneri Servisi   Fallback Stratejisi
  (Kişiselleştirilmiş)  (Redis Cache / Popüler Ürünler)
       │                    │
       └─────────┬──────────┘
                 ▼
      Kullanıcıya 200 OK + Ürünler
      (Arka planda Micrometer metriği & uyarı!)
```

Spring Boot + Resilience4j ile bunu uygulamak son derece temizdir:

```java
@Service
public class ProductRecommendationClient {

    private final RestClient restClient;
    private final PopularProductsCache fallbackCache;
    private final MeterRegistry meterRegistry;

    @CircuitBreaker(name = "recommendationService", fallbackMethod = "fallbackRecommendations")
    public List<ProductSummary> fetchPersonalized(UserId userId) {
        return restClient.get()
                .uri("/api/v1/recommendations/{userId}", userId.value())
                .retrieve()
                .body(new ParameterizedTypeReference<>() {});
    }

    @SuppressWarnings("unused")
    private List<ProductSummary> fallbackRecommendations(UserId userId, Throwable cause) {
        meterRegistry.counter("recommendations.fallback.triggered",
                "reason", cause.getClass().getSimpleName()).increment();
        return fallbackCache.getTopSellingProducts();
    }
}
```

Burada öneri servisi 500 ms içinde yanıt vermezse veya hata oranı eşiği aşarsa devre kesici (Circuit Breaker) açılır; kullanıcı kişiselleştirilmiş öneriler yerine önbellekteki popüler ürünleri görür ve siparişini sorunsuz tamamlar. Ekip ise arka planda artan `recommendations.fallback.triggered` metriği sayesinde durumu anında fark eder.

> **Mühendis Notu:** Fallback metodunun kendisi asla başka bir yavaş dış servise veya ağır bir veritabanı sorgusuna bağımlı olmamalıdır. Aksi halde ilk kriz anında fallback de çöker ve sistemde **zincirleme çöküş (cascading failure)** tetiklenir. En iyi fallback; bellek içi önbellek, statik varsayılan veri veya boş ama geçerli bir koleksiyondur.

## Gerçek Hayatta Ne Zaman Patlar?

Hata yönetiminde kağıt üzerinde masum görünüp production'da baş yakan dört klasik tuzak:

1. **Pokémon Exception Handling (`catch (Exception e) {}`):** "Hepsini yakala, hiçbir şey yapma!" Hatayı sessizce yuttuğunda sistem bozuk veriyle çalışmaya devam eder ve sorunu 3 gün sonra muhasebe ekibi fark eder.
2. **Log and Rethrow (Çifte Loglama):** Repository hatayı loglayıp fırlatıyor, Service yakalayıp tekrar loglayıp fırlatıyor, Controller bir kez daha logluyor. Sonuç: Tek bir hata için 3 devasa stack trace, gürültülü log ekranı ve şişen FinOps/loglama faturası. **Kural basittir: Bir hatayı ya ele al ya da yukarı fırlat; yalnızca ele alındığı en üst sınırda bir kez logla.**
3. **İç Sistem Detayı Sızdırmak:** `PSQLException: relation "users_v2" does not exist` mesajını API yanıtına koymak, saldırganlara veritabanı şemanı hediye etmek demektir.
4. **Hiç Test Edilmemiş Fallback:** Fallback metodunu yazıp bir kez bile tetiklememek. Kriz gecesinde devreye giren fallback `NullPointerException` fırlatırsa zarif bozunum değil, çifte felaket yaşarsın.

## Özet ve Altın Kurallar

- **İş akışını exception ile yönetme:** Beklenen iş sonuçları için Java `sealed interface` + `record` kullan; exception'ları gerçekten istisnai durumlara sakla.
- **Standart konuş:** Tüm HTTP API hatalarında Spring Boot `ProblemDetail` (RFC 9457) kullan ve her yanıta OpenTelemetry `traceId` ekle.
- **Asla iç detay sızdırma:** Stack trace ve veritabanı hataları loglara aittir, API yanıtına değil.
- **Zarifçe bozun (Graceful Degradation):** İkincil servisler çöktüğünde Circuit Breaker ve güvenli fallback stratejileriyle çekirdek iş akışını ayakta tut.
- **Tek bir yerde logla:** Katmanlar arası "log and rethrow" yapma; hatayı en üst sınırda, zengin bağlamla bir kez kaydet.

## Pratik Görev

Bir e-ticaret uygulamasında `LoyaltyPointsClient` adında ikincil bir servisin var. Sepet sayfası açıldığında kullanıcının puan bakiyesini bu servisten çekiyor. Şu anki kodda:
- Servis 503 döndüğünde tüm sepet sayfası `500 Internal Server Error` ile çöküyor.
- Kupon kodu geçersiz olduğunda `RuntimeException("Coupon invalid: " + sqlError)` fırlatılıyor ve bu mesaj doğrudan kullanıcıya gidiyor.

**Görevin:**
1. Kupon doğrulama sonucunu (`Valid`, `Expired`, `UsageLimitReached`) bir `sealed interface CouponValidationResult` ile modelle.
2. `@RestControllerAdvice` içinde `ProblemDetail` dönen, güvenli mesaj + `errorCode` + `traceId` içeren bir handler yaz.
3. `LoyaltyPointsClient` çağrısını Resilience4j `@CircuitBreaker` ile sar ve servis erişilemez olduğunda kullanıcının sepeti görebilmesi için `Optional.empty()` (veya `PointsBalance.unavailable()`) dönen, metrik artıran bir fallback metodu tasarla.

# Bölüm 10 — Ders 1: RESTful API Tasarım İlkeleri: Kaynaklar, RFC 9457 Hata Kodları, Pagination ve Idempotency

Cuma akşamı saat 17:45. Prodüksiyonda ödeme servisinizden bir alarm düşüyor: Bir müşteri 4.500 TL'lik siparişini verirken metro tünele girmiş, mobil uygulama "Bağlantı koptu, tekrar dene" demiş, müşteri butona üç kez basmış ve kartından tam 13.500 TL çekilmiş. Hemen loglara bakıyorsunuz; bir de ne göresiniz? Ödeme sağlayıcısı aslında hata dönmüş ama sizin API'niz bu hatayı `HTTP 200 OK` içinde `{"success": false, "msg": "hata oluştu"}` diye paketlemiş! Mobil istemci `200` gördüğü için işlemi başarılı sanıp UI'ı kitlemiş, arka planda retry mekanizması ise aynı isteği üç kez daha ateşlemiş.

Eğer yazılım mühendisliğinde "görünmez ama ölümcül" borçlar listesi yapılsaydı, kötü tasarlanmış REST API'ler ilk sırayı kimseye kaptırmazdı. 2027 yılında hâlâ URL'lerin içine `/getAllUsersByFilterAndSort` yazan, tüm hataları `200 OK` ile maskeleyen ya da milyonluk tablolarda `OFFSET 500000` çekip veritabanını ağlatan sistemler görüyoruz. Oysa REST, sadece "JSON dönen HTTP endpoint'i" demek değildir; HTTP protokolünün kendisine duyulan bir saygı biçimidir. Gelin, kahvenizi tazeleyin ve 2027 standartlarında, Java 25 LTS ile Spring Boot 4.0 çağında kaya gibi sağlam REST API'ler nasıl tasarlanır, dört temel sütun üzerinden masaya yatıralım.

---

## Kaynak Odaklı Tasarım: Fiilleri URL'den Kovmak

REST'in (Representational State Transfer) kalbinde tek bir felsefe yatar: **URL neyi temsil ettiğini (isim), HTTP metodu ise ona ne yapılacağını (fiil) söyler.** `POST /api/v1/createOrder` yazdığınızda, hem HTTP metoduna hem de URL'ye aynı fiili koyarak "sipariş oluşturmayı oluştur" demiş olursunuz.

İyi bir kaynak tasarımında:
- Koleksiyonlar **çoğul isimlerle** ifade edilir: `/orders`, `/orders/{orderId}/items`.
- Eylemler HTTP metotlarına bırakılır: `GET` (oku), `POST` (oluştur), `PUT` (tamamen değiştir), `PATCH` (kısmi güncelle), `DELETE` (sil).
- Gerçekten bir kaynağa sığmayan iş aksiyonları (örneğin bir siparişi iptal etmek veya iade başlatmak) için iki temiz yol vardır: Ya alt kaynak oluşturursunuz (`POST /orders/{orderId}/cancellations`) ya da durum geçişini `PATCH /orders/{orderId}` ile yönetirsiniz.

Java 21–25'in `record` yapısı, değişmez (immutable) API kontratları (DTO'lar) yazmak için biçilmiş kaftandır. Entity sınıflarınızı asla doğrudan controller'dan dışarı sızdırmayın; her zaman ince, amacına özel `record` DTO'ları kullanın:

```java
public record CreateOrderRequest(
    @NotNull UUID customerId,
    @NotEmpty List<@Valid OrderLineItem> items
) {}

public record OrderResponse(
    UUID id,
    String status,
    BigDecimal totalAmount,
    Instant createdAt
) {}

@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(@Valid @RequestBody CreateOrderRequest request) {
        OrderResponse created = orderService.create(request);
        URI location = URI.create("/api/v1/orders/" + created.id());
        return ResponseEntity.created(location).body(created);
    }
}
```

Buradaki küçük ama altın değerindeki detaya dikkat edin: `POST` ile yeni bir kaynak oluşturduğunuzda `200 OK` değil, **`201 Created`** dönün ve `Location` başlığına (header) yeni kaynağın adresini ekleyin. İstemci kütüphaneleri ve API Gateway'ler bu semantiği doğrudan anlar.

> **Altın Kural:** HTTP durum kodlarını ciddiye alın. `200 OK` içine gizlenmiş hata mesajları, izleme (observability) araçlarınızı (OpenTelemetry, Prometheus, Grafana) kör eder; sisteminiz yanarken dashboard'unuz yemyeşil görünür.

---

## RFC 9457 (Problem Details): Hataları Medenice Konuşmak

Her mikroservisin kendi kafasına göre hata JSON'ı ürettiği dönemler geride kaldı. Bir servis `{"error": "not found"}`, diğeri `{"code": 1004, "messages": ["bulunamadı"]}` döndüğünde frontend ve mobil ekiplerinin yazdığı `if-else` çorbasını hepimiz biliriz.

**RFC 9457** (eski RFC 7807'nin güncel halefi), HTTP API'leri için standart hata formatını tanımlar: `Content-Type: application/problem+json`. Spring Boot 3.4+ ve 4.0 ailesi bu standardı `ProblemDetail` sınıfıyla kutudan çıktığı gibi (first-class) destekler.

Bir hata oluştuğunda istemciye sadece "400 Bad Request" demek yetmez; hatanın makine tarafından okunabilir tipini (`type`), insan tarafından okunabilir başlığını (`title`), detayını (`detail`) ve **OpenTelemetry `traceId`** bilgisini de verirseniz, müşteri desteğine gelen ekran görüntüsünden 3 saniyede ilgili loga inebilirsiniz:

```java
@RestControllerAdvice
public class GlobalApiExceptionHandler extends ResponseEntityExceptionHandler {

    private final Tracer tracer;

    public GlobalApiExceptionHandler(Tracer tracer) {
        this.tracer = tracer;
    }

    @ExceptionHandler(InsufficientStockException.class)
    ProblemDetail handleInsufficientStock(InsufficientStockException ex, HttpServletRequest request) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.UNPROCESSABLE_ENTITY,
            ex.getMessage()
        );
        problem.setType(URI.create("https://api.example.com/errors/insufficient-stock"));
        problem.setTitle("Yetersiz Stok");
        problem.setInstance(URI.create(request.getRequestURI()));
        problem.setProperty("productId", ex.getProductId());
        problem.setProperty("availableQuantity", ex.getAvailableQuantity());
        problem.setProperty("timestamp", Instant.now());

        if (tracer.currentSpan() != null) {
            problem.setProperty("traceId", tracer.currentSpan().context().traceId());
        }
        return problem;
    }
}
```

Bu handler'ın üreteceği yanıt tam bir RFC 9457 şaheseridir:

```json
{
  "type": "https://api.example.com/errors/insufficient-stock",
  "title": "Yetersiz Stok",
  "status": 422,
  "detail": "SKU-9021 için istenen 5 adet stokta mevcut değil.",
  "instance": "/api/v1/orders",
  "productId": "SKU-9021",
  "availableQuantity": 2,
  "timestamp": "2027-03-15T14:22:10Z",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

> **Mühendis Notu:** `application.yml` içine `spring.mvc.problemdetails.enabled: true` eklemeyi unutmayın. Böylece Spring'in kendi ürettiği validasyon veya medya tipi hataları da otomatik olarak RFC 9457 formatına bürünür. Üretim ortamında stack trace veya SQL mesajlarını asla `detail` alanına sızdırmayın!

---

## Pagination: Offset Tuzağından Keyset (Cursor) Özgürlüğüne

Bir koleksiyon endpoint'i (`GET /api/v1/orders`) asla sınırsız kayıt dönmemelidir. İlk gün veritabanında 50 sipariş vardır ve her şey uçuyordur; altı ay sonra 5 milyon sipariş olduğunda tek bir istek JVM'in heap belleğini patlatıp OOM (OutOfMemoryError) ile pod'unuzu öldürür.

Peki nasıl sayfalayacağız? Geliştiricilerin refleks olarak seçtiği `OFFSET / LIMIT` (`?page=5000&size=20`), küçük ve statik listelerde iş görür ama büyük veri setlerinde iki ciddi yarası vardır:
1. **Performans Çöküşü:** PostgreSQL `OFFSET 100000 LIMIT 20` çalıştırırken önce 100.020 satırı okur, ilk 100.000'ini çöpe atar! Sayfa numarası büyüdükçe sorgu doğrusal olarak yavaşlar.
2. **Veri Kayması (Drift):** Siz 1. sayfadan 2. sayfaya geçerken araya yeni bir kayıt eklenirse, aynı kaydı iki kez görürsünüz veya bir kaydı tamamen atlarsınız.

Çözüm: **Keyset (Cursor) Pagination**. İstemciye "50. sayfayı ver" demek yerine, "en son gördüğüm kayıttan sonrakileri ver" dersiniz.

| Özellik | Offset Pagination (`page & size`) | Keyset / Cursor Pagination (`after & limit`) |
|---|---|---|
| **SQL Maliyeti** | $O(N + K)$ — Derin sayfalarda veritabanını yorar | $O(\log N + K)$ — B-Tree indeksiyle sabit hız |
| **Canlı Veride Tutarlılık** | Kayıt ekleme/silmede tekrar veya atlama olur | Yüksek tutarlılık, veri kayması yaşanmaz |
| **Rastgele Sayfaya Atlama** | Kolay ("Sayfa 17'ye git") | Desteklemez (ileri/geri akış içindir) |
| **İdeal Kullanım Alanı** | Küçük admin panelleri, rapor tabloları | Sonsuz kaydırma (feed), mobil listeler, büyük API'ler |

Spring Boot ve Java ile temiz bir cursor yanıtı tasarlamak oldukça sadedir. Cursor değerini istemciye ham SQL sütunu olarak değil, Base64 ile kodlanmış opak (opaque) bir token olarak verin ki yarın sıralama kriteriniz değiştiğinde istemciler kırılmasın:

```java
public record CursorPage<T>(
    List<T> items,
    String nextCursor,
    boolean hasNext
) {}

// PostgreSQL tarafında (created_at, id) composite B-Tree indeksi ile:
// SELECT * FROM orders
// WHERE (created_at, id) < (:cursorCreatedAt, :cursorId)
// ORDER BY created_at DESC, id DESC
// LIMIT :limitPlusOne
```

Dikkat ederseniz sorguda `LIMIT :limit + 1` istiyoruz. İstenen `limit` 20 ise veritabanından 21 satır çekeriz; 21. satır geldiyse `hasNext = true` der ve ilk 20'yi döneriz. Böylece pahalı `SELECT COUNT(*)` sorgusuna hiç gerek kalmaz!

---

## Idempotency: "İki Kere Bastım, İki Kere Çekti" Faciasını Önlemek

Girişteki o meşhur Cuma akşamı faciasına dönelim. Dağıtık sistemlerde ağlar her zaman güvenilmezdir. İstemci isteği gönderir, sunucu ödemeyi çeker, ama yanıt istemciye ulaşmadan bağlantı kopar. İstemci ne yapacağını bilemez ve isteği yeniden dener (retry).

HTTP standardına göre `GET`, `PUT` ve `DELETE` doğası gereği **idempotent** (aynı istek kaç kez gönderilirse gönderilsin sistemin son durumunun değişmemesi) olmalıdır. Ancak **`POST` idempotent değildir**. İki kez `POST /api/v1/payments` gönderirseniz, önlem almadıysanız iki kez ödeme alırsınız.

Çözüm, Stripe'ın endüstri standardı haline getirdiği ve IETF taslaklarında yerini alan **`Idempotency-Key`** başlığıdır. İstemci her yeni ödeme niyeti için bir UUID üretir ve retry yapsa bile aynı anahtarı gönderir:

```text
İstemci                        API (Spring Boot)                    DB / Redis
   |                                   |                                 |
   |-- POST /payments ---------------->|                                 |
   |   Idempotency-Key: uuid-123       |-- Key var mı? (Atomic Lock) --->|
   |                                   |<-- Hayır, IN_PROGRESS yaz ------|
   |                                   |-- Ödeme işlemini yürüt -------->|
   |   (Ağ koptu! Yanıt ulaşmadı)  X<--|   Sonucu kaydet (COMPLETED) --->|
   |                                   |                                 |
   |-- POST /payments (Retry) -------->|                                 |
   |   Idempotency-Key: uuid-123       |-- Key var mı? ----------------->|
   |                                   |<-- Evet! Kayıtlı yanıtı dön ----|
   |<-- 201 Created (Aynı Yanıt) ------|                                 |
```

Spring Boot'ta bunu veritabanı benzersiz kısıtı (`UNIQUE` constraint) veya Redis `SET NX` ile güvenli şekilde uygulayabilirsiniz. Kritik nokta şudur: Aynı `Idempotency-Key` ile **farklı bir payload** (örneğin tutarı değiştirilmiş bir istek) gelirse sessizce eski yanıtı dönmeyin; isteğin SHA-256 özetini (hash) karşılaştırıp **`422 Unprocessable Entity`** veya **`409 Conflict`** fırlatın:

```java
@Service
public class IdempotentPaymentService {

    private final IdempotencyRepository idempotencyRepo;
    private final PaymentProcessor processor;

    @Transactional
    public PaymentResponse processPayment(String idempotencyKey, PaymentRequest request) {
        String requestHash = Hashing.sha256(request);

        Optional<IdempotencyRecord> existing = idempotencyRepo.findByKey(idempotencyKey);
        if (existing.isPresent()) {
            IdempotencyRecord record = existing.get();
            if (!record.requestHash().equals(requestHash)) {
                throw new IdempotencyConflictException("Aynı anahtar farklı içerikle kullanılamaz.");
            }
            if (record.isInProgress()) {
                throw new ConcurrentRequestException("Bu işlem şu an yürütülüyor, lütfen bekleyin.");
            }
            return record.deserializeResponse(PaymentResponse.class);
        }

        // Benzersiz indeks (UNIQUE KEY) sayesinde eşzamanlı iki istekten sadece biri buraya geçer
        idempotencyRepo.insertInProgress(idempotencyKey, requestHash);

        PaymentResponse response = processor.charge(request);
        idempotencyRepo.markCompleted(idempotencyKey, response);
        return response;
    }
}
```

Idempotency kayıtlarını sonsuza kadar saklamanıza gerek yoktur; iş kuralınıza göre genellikle 24 ila 72 saatlik bir TTL (Time-To-Live) ile temizlemek hem depolama maliyetini (FinOps) hem de indeks boyutunu kontrol altında tutar.

---

## Sık Yapılan Hatalar ve Tuzaklar

- **Entity sızıntısı:** JPA `@Entity` sınıfını doğrudan controller'dan dönmek, lazy-loading `N+1` felaketlerine, sonsuz JSON döngülerine ve yanlışlıkla `passwordHash` gibi hassas alanların dışarı sızmasına yol açar.
- **Sınırsız `limit` parametresi:** İstemciye `?limit=1000000` gönderme özgürlüğü tanımak, saldırgana tek satırlık DoS (Denial of Service) aracı hediye etmektir. Sunucu tarafında her zaman katı bir üst sınır (örneğin `Math.min(limit, 100)`) uygulayın.
- **Race condition'ı unutan idempotency:** Önce `SELECT`, sonra `INSERT` yapıp veritabanında `UNIQUE` constraint koymazsanız, milisaniye farkla gelen iki paralel istek ikisi de "kayıt yok" görüp çift ödeme çeker. Kilit her zaman atomik olmalıdır.
- **Yanlış durum kodu alışkanlıkları:** Yetkisiz erişimde `401 Unauthorized` (kimsin sen?) ile `403 Forbidden` (kim olduğunu biliyorum ama buna yetkin yok!) ayrımını karıştırmak, istemci tarafında gereksiz oturum yenileme döngülerine sebep olur.

---

## Özet ve Altın Kurallar

1. **HTTP ile savaşma, onunla iş birliği yap:** Kaynakları çoğul isimlerle modelle, eylemleri HTTP metotlarına bırak ve doğru durum kodlarını (`201`, `204`, `409`, `422`) kullan.
2. **Hataları standartlaştır:** Tüm servislerinde RFC 9457 (`ProblemDetail`) formatını zorunlu kıl ve her hata yanıtına mutlaka OpenTelemetry `traceId` ekle.
3. **Büyük veride `OFFSET`'ten kaç:** Akış ve büyük listelerde `(created_at, id)` tabanlı keyset/cursor pagination ve `limit + 1` tekniğiyle veritabanını koru.
4. **Her kritik `POST` isteğini idempotent yap:** Ödeme, sipariş ve finansal mutasyonlarda `Idempotency-Key` + atomik kilit + payload hash doğrulaması olmadan prodüksiyona çıkma.

---

## Pratik Görev

Mevcut veya yeni oluşturacağınız bir Spring Boot 3.4+/4.0 projesinde, PostgreSQL (Testcontainers ile) üzerinde çalışan küçük bir **Cüzdan Transfer API'si** (`POST /api/v1/transfers` ve `GET /api/v1/transfers`) tasarlayın:
1. `POST /api/v1/transfers` endpoint'ini `Idempotency-Key` başlığıyla koruyun; aynı anahtarla paralel gelen 5 eşzamanlı isteğin (Java 25 Virtual Threads ile simüle edebilirsiniz) sadece **bir kez** bakiye düşmesini ve hepsinin aynı `201 Created` yanıtını almasını doğrulayın.
2. Yetersiz bakiye durumunda RFC 9457 uyumlu `422 Unprocessable Entity` (`application/problem+json`) yanıtı dönün ve içine `traceId` ekleyin.
3. `GET /api/v1/transfers` endpoint'ini Base64 opak cursor kullanan Keyset Pagination ile geliştirin ve `COUNT(*)` atmadan `hasNext` bilgisini hesaplayın.

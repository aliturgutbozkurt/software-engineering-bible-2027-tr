# Bölüm 10 — Ders 4: API Versiyonlama, Rate Limiting, Spring Cloud Gateway ve BFF Deseni

Harika bir REST API yazdınız, gRPC ile iç servisleri hızlandırdınız, SSE ile canlı akışlar açtınız. Her şey tıkır tıkır işliyor. Ta ki bir Salı sabahı iki felaket üst üste gelene kadar: İlk olarak, ürün ekibi `price` alanının adını `unitPrice` yapıp deploy etti ve iOS uygulamasını henüz güncellememiş 40.000 kullanıcının ödeme ekranı çöktü. İkinci olarak, bir iş ortağınızın yazdığı hatalı cron job saniyede 8.000 istek atmaya başladı ve "komşu servis" sendromuyla tüm platformu süründürdü.

İşte olgun API mühendisliği burada başlar. Bir API'yi **yazmak** kolaydır; onu yıllarca kimseyi kırmadan **yaşatmak**, kötü trafikten **korumak** ve web, mobil, yapay zekâ ajanı gibi farklı istemcilere **uyarlamak** asıl ustalıktır. Bu derste 2027'nin en güçlü dört kalkanını masaya yatırıyoruz: API Versiyonlama, Rate Limiting, Spring Cloud Gateway ve BFF (Backend for Frontend) deseni.

---

## API Versiyonlama: Eski İstemcileri Kırmadan Evrimleşmek

Altın kural basittir: **Yeni bir alan eklemek genellikle kırıcı (breaking) değildir; mevcut bir alanı silmek, adını değiştirmek veya veri tipini değiştirmek kırıcıdır.** Kırıcı olmayan değişiklikleri (Expand & Contract deseniyle) versiyon artırmadan yapabilirsiniz. Ama gerçekten kırıcı bir değişiklik kaçınılmazsa, API'nizi versiyonlamak zorundasınız.

Peki versiyonu nereye koyacağız? Dört klasik yöntem vardır:

| Strateji | Örnek | Artısı | Eksisi |
|---|---|---|---|
| **URI Path** | `/api/v1/orders` | Gözle görülür, keşfi ve cache'lemesi kolay | URL'ler değişir, saf REST teorisyenlerini kızdırır |
| **HTTP Header** | `API-Version: 2.0` | Temiz URL'ler, esnek evrim | Tarayıcıdan/curl'den test etmesi biraz daha zahmetli |
| **Query Param** | `/api/orders?version=2` | Hızlı uygulanır | Proxy/CDN önbelleklemesi ve routing kuralları karmaşıklaşır |
| **Media Type** | `Accept: application/vnd.app.v2+json` | İçerik müzakeresine (content negotiation) tam uyum | İstemci tarafında yazması ve debug etmesi zor |

2027'nin en güzel haberlerinden biri, **Spring Framework 7 / Spring Boot 4.0** ile API versiyonlamanın artık birinci sınıf (first-class) bir özellik olarak gelmesi! Eskiden farklı URL'ler veya garip özel anotasyonlar yazarken, artık doğrudan `@GetMapping` üzerinde `version` tanımlayabiliyorsunuz:

```java
@RestController
@RequestMapping("/api/orders")
public class OrderVersionedController {

    @GetMapping(path = "/{id}", version = "1.0")
    public OrderV1Response getOrderV1(@PathVariable UUID id) {
        return orderService.findV1(id);
    }

    @GetMapping(path = "/{id}", version = "2.0+")
    public OrderV2Response getOrderV2(@PathVariable UUID id) {
        return orderService.findV2(id);
    }
}
```

Bir versiyonu emekliye ayıracağınız zaman sessizce fişini çekmeyin. Yanıtlara standart **RFC 9745 (`Deprecation`)** ve **RFC 8594 (`Sunset`)** başlıklarını ekleyin (`Sunset: Sat, 31 Dec 2027 23:59:59 GMT`) ki istemciler ve izleme araçları ne zaman geçiş yapmaları gerektiğini aylar öncesinden bilsin.

> **Altın Kural:** Aynı anda ikiden fazla majör versiyonu (`v1`, `v2`, `v3`, `v4`...) yaşatmaya çalışmayın. Her fazladan versiyon, test ve güvenlik bakım maliyetinizi katlar. Net bir yaşam döngüsü (Deprecation -> Sunset -> Removal) politikası yayınlayın.

---

## Rate Limiting: Platformu Kötü Komşulardan Korumak

Kimlik doğrulaması (OAuth 2.1 / Passkeys) olan bir kullanıcı bile kasıtsız (hatalı bir `while` döngüsü) veya kasıtlı (scraping / DoS) olarak sisteminizi kilitleyebilir. **Rate Limiting**, belirli bir zaman penceresinde bir kullanıcıya, API anahtarına veya IP adresine izin verilen istek sayısını sınırlar.

İki ana algoritma öne çıkar:
- **Token Bucket (Jeton Kovası):** Kovada belirli kapasitede jeton vardır ve sabit hızda dolur. Kısa süreli ani trafik sıçramalarına (burst) izin verirken ortalama hızı kontrol altında tutar. Çoğu API için idealdir.
- **Sliding Window (Kayan Pencere):** Sabit dakikalık pencerelerin sınır anlarında yaşanan "iki katı trafik" (59. saniyede 100, 01. saniyede 100 istek) açığını kapatır.

Limit aşıldığında asla `500` veya rastgele bir `400` dönmeyin. Ders 1'de gördüğümüz **RFC 9457 (`ProblemDetail`)** formatında **`429 Too Many Requests`** dönün ve standart **`Retry-After`** (veya `RateLimit-Reset`) başlığıyla istemciye kaç saniye sonra tekrar deneyebileceğini söyleyin.

---

## Spring Cloud Gateway: Sistemin Akıllı Ön Kapısı

Her mikroservisin içine ayrı ayrı JWT doğrulama, CORS, Rate Limiting, erişim loglama ve Circuit Breaker yazmak tam bir bakım kâbusudur. **Spring Cloud Gateway** (2027'de hem reaktif WebFlux hem de Java 25 Virtual Threads destekli Server WebMVC sürümüyle) tüm bu kesişen endişeleri (cross-cutting concerns) sistemin ön kapısında, yani **Edge** katmanında toplar.

Aşağıdaki yapılandırma; OAuth 2.1 token'ını içerideki servise güvenle iletir, Redis tabanlı Token Bucket rate limiting uygular ve arka servis yavaşlarsa Resilience4j devre kesicisini (circuit breaker) devreye sokar:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: orders-route
          uri: lb://order-service
          predicates:
            - Path=/api/v1/orders/**
          filters:
            - TokenRelay=
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 20   # Saniyede 20 istek
                redis-rate-limiter.burstCapacity: 40   # Anlık en fazla 40 istek
                key-resolver: "#{@tenantKeyResolver}"
            - name: CircuitBreaker
              args:
                name: orderServiceCB
                fallbackUri: forward:/fallback/orders
```

Buradaki `tenantKeyResolver` kritik bir detaydır: Kurumsal B2B veya SaaS uygulamalarda rate limit'i sadece IP adresine göre koyarsanız, aynı ofis NAT'ının arkasındaki 500 çalışan tek bir limit yüzünden bloke olur. Bunun yerine JWT içindeki `sub` (kullanıcı ID) veya `tenant_id` değerini anahtar yapın:

```java
@Configuration
public class RateLimitConfig {

    @Bean
    KeyResolver tenantKeyResolver() {
        return exchange -> exchange.getPrincipal()
            .map(Principal::getName)
            .defaultIfEmpty(
                Objects.requireNonNull(exchange.getRequest().getRemoteAddress())
                    .getAddress().getHostAddress()
            );
    }
}
```

> **Mühendis Notu:** Rate Limiter olarak kullandığınız Redis çökerse ne olacak? **Fail-open** (trafiği geçir, servisi durdurma) mı yoksa **Fail-closed** (güvenlik kritik, trafiği kes) mi davranacağınıza önceden karar verip test edin. Çoğu e-ticaret akışında Redis kesintisinde fail-open + alarm üretmek, tüm satışları durdurmaktan iyidir.

---

## BFF (Backend for Frontend) Deseni: Her İstemciye Kendi Terzisi

API Gateway harikadır ama bir tuzağı vardır: Gateway'in içine iş mantığı ve veri birleştirme (aggregation) koymaya başlarsanız, elinizde tüm ekiplerin değiştirmekten korktuğu **devasa bir "Gateway Monoliti"** kalır.

İşte **BFF (Backend for Frontend)** deseni tam burada sahneye çıkar. Her istemci deneyiminin (Web, Mobil, Akıllı TV veya AI Ajanı) ihtiyacı farklıdır:
- **Mobil BFF:** Küçük JSON payload'ları, ekran başına tek istek, düşük bant genişliği optimizasyonu (Ders 2'deki GraphQL burada parlar).
- **Web BFF:** Zengin dashboard verileri, OAuth 2.1 `HttpOnly` cookie tabanlı güvenli oturum yönetimi (tarayıcıya ham JWT sızdırmadan!).
- **Partner API:** Dış iş ortaklarına yönelik katı versiyonlu, yüksek rate-limit kontrollü REST.

```text
  [Web SPA]            [iOS / Android]          [3. Parti Partner]
      |                       |                         |
      v                       v                         v
+-----------------------------------------------------------------+
|         Spring Cloud Gateway (TLS, Auth, Rate Limiting)         |
+-----------------------------------------------------------------+
      |                       |                         |
      v                       v                         v
  [Web BFF]              [Mobile BFF]            [Public API]
  (Cookie -> JWT)        (Az payload / GraphQL)   (Katı v1/v2)
      \                       |                       /
       +----------------------+----------------------+
                              | (gRPC / Spring HTTP Interfaces)
                              v
          [Order Service]  [User Service]  [Inventory Service]
```

Bir BFF servisinin en sevdiği iş, içerideki 3 mikroservise **paralel** gidip sonucu tek bir temiz yanıt haline getirmektir. Java 21–25'in **Virtual Threads** ve **Structured Concurrency** (ya da `CompletableFuture` + virtual thread executor) gücüyle bu orkestrasyon hem okunaklı hem de çok hızlıdır:

```java
@Service
public class MobileHomeBffService {

    private final UserClient userClient;
    private final OrderClient orderClient;
    private final NotificationClient notificationClient;

    public MobileHomeSummary loadHome(UUID userId) {
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            var userFuture = executor.submit(() -> userClient.getSummary(userId));
            var ordersFuture = executor.submit(() -> orderClient.getRecent(userId, 5));
            var unreadFuture = executor.submit(() -> notificationClient.countUnread(userId));

            return new MobileHomeSummary(
                userFuture.get(),
                ordersFuture.get(),
                unreadFuture.get()
            );
        } catch (Exception ex) {
            throw new BffAggregationException("Ana ekran verisi toplanamadı", ex);
        }
    }
}
```

Üç servisin her biri 80 ms sürüyorsa, sıralı çağrıda 240 ms beklemek yerine paralel çağrıda toplam ~85 ms'de yanıt dönersiniz!

---

## Sık Yapılan Hatalar ve Tuzaklar

- **API Gateway'i iş mantığı çöplüğüne çevirmek:** Gateway yönlendirme, kimlik doğrulama ve trafik kontrolü içindir. Veri dönüştürme, birleştirme ve ekran özelinde filtreleme BFF'in görevidir.
- **Sadece IP bazlı Rate Limiting koymak:** Mobil operatörler (CGNAT) ve kurumsal şirketler binlerce kullanıcıyı tek bir çıkış IP'sinden internete çıkarır. IP bazlı katı limit, masum müşterilerinizi bloklar.
- **BFF'lerde "kısmi hata" (partial failure) planlamamak:** Ana ekranda öneriler servisi çöktü diye tüm ana ekran `500` dönmemelidir. Kritik olmayan alt çağrılar için fallback (örneğin boş öneri listesi) dönüp **graceful degradation** uygulayın.
- **Tarayıcıda (SPA) `localStorage` içinde JWT saklamak:** XSS saldırılarına açık bu eski alışkanlık yerine, **Web BFF** desenini kullanarak token'ı sunucu tarafında tutup tarayıcıyla sadece `HttpOnly`, `Secure`, `SameSite=Lax` cookie ile konuşun.

---

## Özet ve Altın Kurallar

1. **Kırıcı değişiklikten kaçın, mecbur kalırsan temiz versiyonla:** Spring Boot 4.0'ın yerleşik API versiyonlama desteğini kullan; eski sürümleri mutlaka `Deprecation` ve `Sunset` başlıklarıyla duyurarak kapat.
2. **Her dış kapıya Rate Limiter koy:** Redis destekli Token Bucket ile `tenant_id`/`user_id` bazlı limitler uygula ve aşımlarda `429` + `Retry-After` + RFC 9457 yanıtı dön.
3. **Gateway'i ince, BFF'leri amaca özel tut:** Spring Cloud Gateway güvenlik ve trafik polisin olsun; Web ve Mobil BFF'ler ise istemciye özel terzilik yapsın.
4. **BFF'te paralel çağrı + fallback kullan:** Virtual Threads ile iç servisleri paralel çağır, kritik olmayan servis çöktüğünde kullanıcıya yine de çalışan bir ekran sun.

---

## Pratik Görev

Üç küçük Spring Boot uygulamasından oluşan mini bir edge mimarisi kurun:
1. Bir **Spring Cloud Gateway** ayağa kaldırın ve önüne Redis (Docker/Testcontainers) destekli bir `RequestRateLimiter` (saniyede 5 istek, burst 10) ekleyin. Limit aşıldığında yanıtın `429 Too Many Requests` ve RFC 9457 formatında döndüğünü doğrulayın.
2. Gateway'in arkasına bir **Mobile BFF** servisi koyun. BFF, iki sahte arka servisi (biri 150 ms, diğeri 200 ms uyuyan) Java Virtual Threads ile paralel çağırsın; toplam yanıt süresinin ~210 ms civarında kaldığını ve ikinci servis hata verdiğinde BFF'in çökmeden fallback veriyle `200 OK` döndüğünü test edin.
3. BFF endpoint'ine `v1` ve `v2` versiyonlarını tanımlayıp `v1` yanıtlarına otomatik olarak `Deprecation` ve `Sunset` başlıkları ekleyen bir interceptor yazın.

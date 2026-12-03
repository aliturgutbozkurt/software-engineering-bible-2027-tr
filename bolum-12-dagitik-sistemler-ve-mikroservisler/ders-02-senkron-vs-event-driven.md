# Bölüm 12 — Ders 2: Servisler Arası İletişim: Senkron Çağrılar vs. Event-Driven Mimari

Bir zamanlar her şeyin güllük gülistanlık olduğu bir e-ticaret şirketinde, "Puan ve Sadakat Servisi" (Loyalty Service) için masum bir veritabanı indeksi unutuldu. Yanıt süresi 20 milisaniyeden 8 saniyeye fırladı. 4 dakika sonra ne oldu dersin? Kullanıcılar **sipariş veremez** hale geldi, ödeme ekranı kilitlendi ve ana sayfa 504 Gateway Timeout kusmaya başladı. Çünkü `OrderService`, sipariş oluştururken `PaymentService`'i, o `InventoryService`'i, o da "kullanıcıya 12 puan ekleyeyim" diye **senkron HTTP** ile `LoyaltyService`'i bekliyordu.

Tebrikler: Mikroservis yazdığını sanırken, tarihin en pahalı mimari anti-deseni olan **Dağıtık Monolit (Distributed Monolith)** inşa ettin. Ders 1'de gördüğümüz fizik kurallarını hatırla: Ağda gecikme ve bölünme kaçınılmazdır. Bu derste, servislerin birbirleriyle nasıl konuşması gerektiğini — senkron çağrıların keskin netliği ile Event-Driven (Olay Güdümlü) mimarinin özgürlüğü arasındaki dengeyi — 2027'nin modern Java ve Spring Boot araçlarıyla inceleyeceğiz.

---

## 1. Senkron İletişim: Basit, Net ama Kırılgan

Senkron iletişimde bir servis (çağıran), diğer servise (çağrılan) bir istek gönderir ve yanıt gelene kadar bekler. Bir restoranda garsona sipariş verip, mutfağın kapısında yemek pişene kadar dikilmek gibidir.

2027'de senkron iletişimin iki baskın aktörü vardır:
* **REST / JSON (HTTP/2 & HTTP/3):** Dış dünyaya açık API'ler, mobil/web istemciler ve farklı ekipler arası entegrasyon için hâlâ kral. HTTP/3 (QUIC) sayesinde özellikle mobil ağlardaki paket kayıplarında head-of-line blocking sorunu tarihe karıştı.
* **gRPC (Protobuf):** Dahili servisler arası yüksek performanslı, düşük gecikmeli ve sıkı şema sözleşmeli (strict contract) çağrılar için altın standart.

Senkron iletişimin en büyük tuzağı **zamansal bağımlılıktır (temporal coupling)**: İki servisin aynı anda ayakta olması gerekir. Üstelik servisler zincirlendikçe erişilebilirlik hızla erir. Her biri %99,9 erişilebilir 5 servisi arka arkaya senkron çağırırsan, zincirin toplam erişilebilirliği $0{,}999^5 \approx \%99{,}5$'e düşer — yani yılda 43 saat kesinti!

```text
[ SENKRON ZİNCİR — Zamansal Bağımlılık ]
İstemci -> OrderService -> PaymentService -> InventoryService -> LoyaltyService (YAVAŞ!)
   ^                                                                   |
   +---------------------- Herkes birbirini bekler --------------------+

[ EVENT-DRIVEN — Zamansal Bağımsızlık ]
İstemci -> OrderService --(OrderPlacedEvent)--> [ Event Bus / Broker ]
   ^            |                                  /       |        \
   +- 202 OK ---+                                 v        v         v
                                           Inventory    Loyalty   Notification
                                          (kendi hızında) (kendi hızında) (kendi hızında)
```

> **Mühendis Notu:** Java 21–25 LTS ile hayatımıza giren **Virtual Threads** (`spring.threads.virtual.enabled=true`), senkron HTTP çağrılarında işletim sistemi thread'lerinin bloklanmasını ucuzlatarak büyük rahatlık sağladı. Ancak kendini kandırma: Virtual Threads sadece *senin* JVM'indeki bellek/thread darboğazını çözer; karşı servisin yavaşlığını, ağ bölünmesini veya zincirleme çöküşleri (cascading failure) **çözmez**.

Spring Boot 3.4+/4.0'da senkron çağrı yaparken artık eski `RestTemplate` veya gereksiz karmaşıklık yaratan reaktif `WebClient` yerine, deklaratif **`@HttpExchange`** arayüzleri ve **`RestClient`** kullanıyoruz:

```java
package com.bible.order.client;

import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.service.annotation.HttpExchange;
import org.springframework.web.service.annotation.PostExchange;

import java.math.BigDecimal;
import java.util.UUID;

@HttpExchange("/api/v1/payments")
public interface PaymentClient {

    @PostExchange("/authorize")
    PaymentAuthorization authorize(@org.springframework.web.bind.annotation.RequestBody PaymentRequest request);

    record PaymentRequest(UUID orderId, UUID customerId, BigDecimal amount) {}

    record PaymentAuthorization(UUID transactionId, String status) {}
}
```

Bu yaklaşım tertemizdir, tip güvenlidir ve OpenTelemetry / Micrometer ile otomatik olarak W3C `traceparent` başlığını karşı servise taşır. Ancak dikkat: Ödeme otorizasyonu gibi **kullanıcıya anında "evet/hayır" dönmen gereken** yerlerde senkron çağrı harikadır; e-posta göndermek veya sadakat puanı eklemek için değil!

---

## 2. Event-Driven Mimari: "Ben İşimi Yaptım, İlgilenen Alıp İşlesin"

Event-Driven (Olay Güdümlü) mimaride servisler birbirlerine emir vermez (*"Puan ekle!"*), bunun yerine sistemde gerçekleşen **gerçekleri (facts)** yayınlar (*"Sipariş #4821 oluşturuldu"*). Olayı yayınlayan servis (`OrderService`), bu olayı kimin dinlediğini bilmez ve umursamaz. Yarın pazarlama ekibi yeni bir `AnalyticsService` eklediğinde `OrderService`'te tek satır kod değişmez.

Event tasarımında iki temel stil vardır:
1. **Event Notification (İnce Olay):** Sadece `orderId` ve `timestamp` taşır. Dinleyici detay lazımsa kaynağı geri sorgular. Güvenli ve küçüktür ama ekstra geri çağrı (callback) yaratır.
2. **Event-Carried State Transfer (ECST / Zengin Olay):** Olayın içine dinleyicilerin ihtiyaç duyacağı anlık veriyi (`customerId`, `totalAmount`, `items`) koyarsın. Dinleyici başka hiçbir servise sormadan işini bitirir — maksimum otonomi, sıfır çalışma zamanı bağımlılığı!

2027'de event-driven mimariye geçmek için ilk günden devasa bir Kafka kümesi kurmak zorunda değilsin. **Spring Boot + Spring Modulith** ile önce modüler bir monolitte (veya tek bir servis içinde) sağlam olay sınırları kurup, ölçek büyüdüğünde aynı olayı tek bir anotasyonla Kafka/RabbitMQ'ya dışa aktarabilirsin:

```java
package com.bible.order;

import org.springframework.context.ApplicationEventPublisher;
import org.springframework.modulith.events.Externalized;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

// Bu olay hem dahili modüllere hem de dış broker'a (Kafka/RabbitMQ) gidebilir
@Externalized("orders.placed::#{orderId}")
public record OrderPlacedEvent(
        UUID orderId,
        UUID customerId,
        BigDecimal totalAmount,
        Instant occurredAt
) {}

@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher events;

    public OrderService(OrderRepository orderRepository, ApplicationEventPublisher events) {
        this.orderRepository = orderRepository;
        this.events = events;
    }

    @Transactional
    public UUID placeOrder(UUID customerId, BigDecimal amount) {
        var order = orderRepository.save(Order.create(customerId, amount));
        // Emir vermiyoruz, gerçekleşen olayı duyuruyoruz
        events.publishEvent(new OrderPlacedEvent(
                order.getId(), customerId, amount, Instant.now()));
        return order.getId();
    }
}
```

Diğer tarafta, `LoyaltyModule` (veya ayrı bir mikroservis) bu olayı kendi bağımsız transaction'ı içinde asenkron olarak yakalar:

```java
package com.bible.loyalty;

import com.bible.order.OrderPlacedEvent;
import org.springframework.modulith.events.ApplicationModuleListener;
import org.springframework.stereotype.Component;

@Component
public class LoyaltyEventListener {

    private final LoyaltyPointService loyaltyPointService;

    public LoyaltyEventListener(LoyaltyPointService loyaltyPointService) {
        this.loyaltyPointService = loyaltyPointService;
    }

    // Spring Modulith: Kendi yeni transaction'ında, asenkron ve kalıcı (event publication registry) çalışır!
    @ApplicationModuleListener
    public void on(OrderPlacedEvent event) {
        int points = event.totalAmount().intValue() / 10;
        loyaltyPointService.awardPoints(event.customerId(), event.orderId(), points);
    }
}
```

> **Altın Kural:** İsimlendirme her şeydir. Komutlar (Commands) emir kipindedir ve tek bir hedefi vardır (`AuthorizePayment`). Olaylar (Events) ise **geçmiş zamandadır** (`OrderPlaced`, `PaymentFailed`) ve değiştirilemez gerçeklerdir. Eğer "event" adını `SendWelcomeEmailEvent` koyduysan, aslında gizli bir senkron komut yazmışsındır!

---

## 3. Hangisini Ne Zaman Seçmeli? (Karar Matrisi)

"Her şeyi Event-Driven yapalım!" diyen bir ekip, genellikle 6 ay sonra hangi olayın hangi zinciri tetiklediğini bulamayan bir **Pinball Mimarisi** (Event Soup) içinde kaybolur. Doğru yaklaşım hibrit olmaktır:

| Kriter | Senkron (REST / HTTP/3 / gRPC) | Asenkron (Event-Driven) |
| :--- | :--- | :--- |
| **Zamansal Bağımlılık** | Yüksek (iki taraf da ayakta olmalı) | Yok (alıcı kapalıysa mesaj kuyrukta bekler) |
| **Yanıt Beklentisi** | Anlık sonuç gerekli (örn. bakiye kontrolü) | Sonradan işlenebilir (örn. fatura, e-posta, puan) |
| **Tutarlılık (Ders 1)** | Güçlü tutarlılığa (**CP**) yatkın | Nihai tutarlılık (**AP / Eventual Consistency**) |
| **Hata İzleme / Debug** | Kolay (düz stack trace / HTTP trace) | Daha zor (OpenTelemetry distributed tracing şart) |
| **Ölçeklenebilirlik** | Ani yükte (spike) aşağı akış servisleri ezilebilir | Mesaj kuyruğu tampon görevi görür (load leveling) |
| **İdeal Kullanım** | Sorgular (Read), Ödeme Onayı, Kimlik Doğrulama | Sipariş sonrası akışlar, bildirimler, veri senkronizasyonu |

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Dağıtık Monolit Kurmak:** Tüm servisler arası iletişimi senkron REST çağrılarıyla bağlayıp, üstüne bir de paylaşılan veritabanı kullanmak. Bu sana monolitin tüm darboğazlarını ve mikroservislerin tüm ağ karmaşıklığını bir arada sunar — iki dünyanın da en kötüsü!
2. **Event Soup (Olay Çorbası) Yaratmak:** İş akışının tamamını hiçbir merkezi görünürlük olmadan 12 farklı olay zincirine bölmek. Bir siparişin neden iptal olduğunu anlamak için 8 mikroservisin loglarını kazımak zorunda kalıyorsan, koreografi sınırını aşmışsın demektir (orkestrasyon ve Saga konusunu Ders 4'te detaylandıracağız).
3. **Trace Context'i Unutmak:** Senkron çağrıda hata hemen önüne düşer ama asenkron bir olay 5 saniye sonra başka bir serviste patladığında neyin tetiklediğini nasıl bileceksin? **OpenTelemetry** ile `traceId` bilgisini mutlaka mesaj başlıklarına (headers) enjekte et.
4. **Şema Evrimini (Schema Evolution) Göz Ardı Etmek:** `OrderPlacedEvent` record'undan bir alanı kafana göre silersen veya tipini değiştirirsen, o olayı dinleyen 4 farklı servis üretimde sessizce patlar. Olaylar da tıpkı public REST API'ler gibi sözleşmedir; geriye dönük uyumlu (backward compatible) olmalıdır.

---

## Özet ve Altın Kurallar

* **Senkronu sorgu ve anlık kararlar için sakla:** Kullanıcı ekranda cevabı beklemeden ilerleyemiyorsa (giriş, ödeme onayı, anlık stok kontrolü) REST/gRPC kullan.
* **Yan etkileri (side effects) olaylara devret:** Sipariş oluştuktan sonra puan vermek, fatura kesmek, bildirim atmak veya analitik güncellemek **Event-Driven** olmalıdır.
* **Virtual Threads ağ fiziğini yenemez:** Bloklanan çağrıları ucuzlatır ama karşı servis çöktüğünde seni kurtarmaz.
* **Olayları geçmiş zamanda ve sözleşme bilinciyle tasarla:** Bir kez yayınlanan olay şeması, tüketicileri kırmadan evrilmelidir.

---

## Pratik Görev

Bir **yemek sipariş uygulamasının** `OrderService` akışını yeniden tasarla. Şu an sipariş oluşturma endpoint'i sırayla şu 5 servisi **senkron REST** ile çağırıyor:
1. `PaymentService` (karttan provizyon al)
2. `RestaurantService` (restoran açık mı kontrol et ve siparişi mutfağa düşür)
3. `CourierService` (yakındaki kuryelere bildirim gönder)
4. `NotificationService` (müşteriye push/SMS at)
5. `AnalyticsService` (günlük ciro panosunu güncelle)

**Görevin:**
1. Bu 5 çağrıdan hangilerinin **senkron** kalması, hangilerinin **Event-Driven** olması gerektiğini gerekçesiyle ayır.
2. Spring Boot 3.4+ kullanarak, senkron kalacak çağrılar için `@HttpExchange` arayüzünü, asenkron olacaklar için ise Java `record` tabanlı bir `OrderConfirmedEvent` ve en az iki `@ApplicationModuleListener` (veya `@EventListener`) tüketicisini yaz.

Bir sonraki derste bu olayların taşındığı otoyollara iniyoruz: **Mesaj Kuyrukları ve Event Streaming: Apache Kafka, Spring Kafka ve RabbitMQ**.

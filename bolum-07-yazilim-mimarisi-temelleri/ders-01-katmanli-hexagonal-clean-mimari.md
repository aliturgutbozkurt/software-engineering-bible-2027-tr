# Bölüm 7 — Ders 1: Katmanlı Mimari, Hexagonal (Ports & Adapters) ve Clean Architecture

Her kıdemli mühendisin kariyerinde şöyle bir an vardır: Cuma akşamı saat 17:45'te, sadece "ödeme sağlayıcısını Stripe'tan yerel bir sanal POS'a geçireceğiz" diye açılan bir görevde, bir bakarsınız `OrderController`, JPA `OrderEntity` ve hatta fatura PDF'i üreten servis bile aynı anda kırmızıya boyanmış. Oysa iki yıl önce projeyi kurarken herkes aynı cümleyi kurmuştu: *"Zaten PostgreSQL'den başka veritabanına geçmeyeceğiz ki, ne gerek var bu kadar soyutlamaya?"*

Haklıydılar — kimse durup dururken PostgreSQL'den vazgeçmez. Ama ödeme sağlayıcısı değişir, REST yanına gRPC veya Kafka consumer eklenir, bir iş kuralını veritabanı ayağa kaldırmadan 5 milisaniyede test etmek istersiniz ve en önemlisi, 2027 dünyasında kod tabanınıza dokunan **AI kodlama ajanları (Agentic Coding)** bile sınırları belirsiz, her şeyin birbirine dolandığı bir spagetti yığınında yolunu kaybeder.

Yazılım mimarisi, süslü diyagramlar çizmek değil; **değişimin maliyetini kontrol altında tutma sanatıdır**. Bu derste, her Spring Boot geliştiricisinin ilk göz ağrısı olan Katmanlı Mimariden başlayıp, iş mantığını zırh içine alan Hexagonal Architecture'a ve onun kuramsal kuzeni Clean Architecture'a yakından bakacağız.

## Klasik Katmanlı Mimari (Layered Architecture): Hızlı Başlangıç, Sinsi Borç

Spring Boot ile yeni bir proje açtığınızda elleriniz refleks olarak üç paket oluşturur: `controller`, `service`, `repository`. İstek yukarıdan gelir, aşağı doğru akar, veritabanına çarpar ve geri döner.

Bu mimari kötü değildir; aksine basit CRUD servisleri, hızlı MVP'ler ve iş mantığının ince olduğu yönetim panelleri için hâlâ en verimli başlangıçtır. Sorun, proje büyüdükçe ortaya çıkan **bağımlılık yönünde** gizlidir:

```text
[ Controller ]  ──▶  [ Service ]  ──▶  [ Repository ]  ──▶  [ Veritabanı ]
     (Web)           (İş Mantığı)          (JPA/SQL)
```

Dikkat edin: Okların tamamı **veritabanına** doğru bakar. Bunun pratikte üç acı sonucu vardır:

1. **Veritabanı Merkezli Tasarım:** İş mantığınız, `@Entity` sınıflarınızın ve ilişkisel tabloların esiri olur. Lazy loading istisnaları (`LazyInitializationException`) veya `@Transactional` sınırları, iş kurallarınızdan daha çok konuşulmaya başlar.
2. **Lavabo Anti-Deseni (Sinkhole Anti-Pattern):** Bir noktada `Controller` sadece `Service`'i, `Service` de sadece `Repository`'yi çağırıp sonucu döndüren anlamsız bir kargo zincirine dönüşür.
3. **Zor Test Edilebilirlik:** Basit bir indirim kuralını test etmek için bile Spring context'i, JPA repository mock'ları veya yarım düzine altyapı bağımlılığı kurmak zorunda kalırsınız.

## Hexagonal Architecture (Ports & Adapters): İş Mantığını Kaleye Almak

Alistair Cockburn'ün 2005'te ortaya attığı ve 2027'de modern Java ekosisteminde altın çağını yaşayan **Hexagonal Architecture (Altıgen Mimari)**, meseleye bambaşka bir açıdan bakar: *"Yukarı" ve "aşağı" yoktur; sadece **içerisi (Domain)** ve **dışarısı (Altyapı)** vardır.*

Altıgenin her bir kenarı bir **Port** (arayüz/sözleşme), dış dünyayla konuşan her teknoloji ise bir **Adapter** (uyarlayıcı) olarak tasarlanır:

```text
  SÜRÜCÜ ADAPTER'LAR           UYGULAMA ÇEKİRDEĞİ             SÜRÜLEN ADAPTER'LAR
  (Driving / Primary)             (Pure Java)                 (Driven / Secondary)

  [ REST Controller ] ──┐                                ┌──▶ [ Spring Data JPA ]
  [ Kafka Consumer  ] ──┼──▶ (Inbound Port)              │
  [ CLI / Scheduler ] ──┘         │                      ├──▶ [ Payment RestClient ]
                                  ▼                      │
                           ┌──────────────┐              └──▶ [ Redis Cache ]
                           │ Domain Core  │──▶ (Outbound Port)
                           │  & Use Cases │
                           └──────────────┘

  ◄──── Bağımlılık yönü HER ZAMAN dışarıdan içeriye (Domain'e) doğrudur ────►
```

Buradaki sihirli hamle **Bağımlılıkların Tersine Çevrilmesi (Dependency Inversion)** ilkesidir. `OrderService`, artık `JpaOrderRepository`'yi tanımaz; kendi tanımladığı `OrderRepositoryPort` arayüzünü tanır. JPA adaptörü ise bu arayüzü uygular.

Gelin bunu Java 21–25 LTS (Records, Sealed Interfaces, Pattern Matching) ve Spring Boot 3.4+/4.0 ile tertemiz bir şekilde kodlayalım. Önce **sıfır Spring ve sıfır JPA bağımlılığı olan** çekirdeğe bakalım:

```java
// 1. Domain Model & Sonuç Tipi (Saf Java — @Entity yok, @Service yok!)
package com.bible.order.domain;

import java.math.BigDecimal;
import java.util.UUID;

public record Order(UUID id, UUID customerId, BigDecimal totalAmount, OrderStatus status) {
    public Order {
        if (totalAmount == null || totalAmount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Sipariş tutarı pozitif olmalıdır.");
        }
    }

    public Order markPaid() {
        return new Order(id, customerId, totalAmount, OrderStatus.PAID);
    }
}

public enum OrderStatus { PENDING, PAID, FAILED }

public sealed interface PlaceOrderResult {
    record Confirmed(UUID orderId) implements PlaceOrderResult {}
    record PaymentDeclined(String reason) implements PlaceOrderResult {}
}
```

Şimdi Port'ları ve iş kuralını yürüten Use Case sınıfını yazalım:

```java
// 2. Inbound & Outbound Portlar
package com.bible.order.domain.port;

public interface PlaceOrderUseCase {
    PlaceOrderResult placeOrder(UUID customerId, BigDecimal amount);
}

public interface OrderRepositoryPort {
    Order save(Order order);
}

public interface PaymentGatewayPort {
    boolean charge(UUID customerId, BigDecimal amount);
}

// 3. Domain Service (Saf Java, framework'ten habersiz)
package com.bible.order.domain.service;

public class PlaceOrderService implements PlaceOrderUseCase {
    private final OrderRepositoryPort orderRepository;
    private final PaymentGatewayPort paymentGateway;

    public PlaceOrderService(OrderRepositoryPort orderRepository, PaymentGatewayPort paymentGateway) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
    }

    @Override
    public PlaceOrderResult placeOrder(UUID customerId, BigDecimal amount) {
        var order = new Order(UUID.randomUUID(), customerId, amount, OrderStatus.PENDING);
        if (!paymentGateway.charge(customerId, amount)) {
            return new PlaceOrderResult.PaymentDeclined("Kart limiti yetersiz.");
        }
        var paidOrder = orderRepository.save(order.markPaid());
        return new PlaceOrderResult.Confirmed(paidOrder.id());
    }
}
```

Dış dünyayı içeriye bağlayan Adapter ve Spring konfigürasyonu ise tamamen altyapı paketinde yaşar:

```java
// 4. Driven Adapter (Spring Data JPA sarmalayıcısı)
package com.bible.order.adapter.out.persistence;

@Repository
public class JpaOrderAdapter implements OrderRepositoryPort {
    private final SpringDataOrderJpa jpa;

    public JpaOrderAdapter(SpringDataOrderJpa jpa) {
        this.jpa = jpa;
    }

    @Override
    public Order save(Order order) {
        var entity = new OrderEntity(order.id(), order.customerId(), order.totalAmount(), order.status().name());
        var saved = jpa.save(entity);
        return new Order(saved.getId(), saved.getCustomerId(), saved.getTotalAmount(), OrderStatus.valueOf(saved.getStatus()));
    }
}

// 5. Driving Adapter (REST Controller — Pattern Matching ile temiz dönüş)
package com.bible.order.adapter.in.web;

@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    private final PlaceOrderUseCase placeOrderUseCase;

    public OrderController(PlaceOrderUseCase placeOrderUseCase) {
        this.placeOrderUseCase = placeOrderUseCase;
    }

    @PostMapping
    public ResponseEntity<?> create(@RequestBody CreateOrderRequest req) {
        return switch (placeOrderUseCase.placeOrder(req.customerId(), req.amount())) {
            case PlaceOrderResult.Confirmed(var id) -> ResponseEntity.status(HttpStatus.CREATED).body(Map.of("orderId", id));
            case PlaceOrderResult.PaymentDeclined(var reason) -> ResponseEntity.unprocessableEntity().body(Map.of("error", reason));
        };
    }
}

// 6. Wiring (Spring Bean tanımı dışarıda yapılır)
@Configuration
public class OrderWiringConfig {
    @Bean
    PlaceOrderUseCase placeOrderUseCase(OrderRepositoryPort repo, PaymentGatewayPort payment) {
        return new PlaceOrderService(repo, payment);
    }
}
```

> **Altın Kural:** İş mantığınızın bulunduğu `domain` paketinde tek bir `org.springframework.*` veya `jakarta.persistence.*` import'u bile görmüyorsanız, Hexagonal mimariyi doğru kurmuşsunuz demektir. O paketi sadece JUnit 5 ile 2 milisaniyede test edebilirsiniz.

## Clean Architecture: Soğan Kabukları ve Karşılaştırma

Robert C. Martin'in (Uncle Bob) popülerleştirdiği **Clean Architecture**, aslında Hexagonal ve Onion (Soğan) mimarilerinin birleşimidir. İç içe geçmiş dört halkadan oluşur: **Entities** (kurumsal iş kuralları), **Use Cases** (uygulama kuralları), **Interface Adapters** (controller, presenter, gateway) ve en dışta **Frameworks & Drivers** (Spring, PostgreSQL, HTTP).

Tek bir değişmez kuralı vardır — **Bağımlılık Kuralı (The Dependency Rule):** *İç halkalar dış halkalar hakkında hiçbir şey bilmez.*

Peki projede hangisini seçmelisiniz? Aşağıdaki tablo, karar anında kahvenizin yanında duracak pusulanız olsun:

| Özellik | Katmanlı Mimari | Hexagonal (Ports & Adapters) | Clean Architecture |
| :--- | :--- | :--- | :--- |
| **Bağımlılık Yönü** | Yukarıdan aşağıya (DB'ye doğru) | Dışarıdan içeriye (Domain'e doğru) | Dış halkadan iç halkaya |
| **Boilerplate / Kod Miktarı** | Düşük | Orta | Orta – Yüksek |
| **Birim Test Hızı** | Yavaş (Context/Mock ağır) | Çok Hızlı (Saf Java) | Çok Hızlı (Saf Java) |
| **Teknoloji Değişimi** | Pahalı ve riskli | Kolay (Yeni Adapter yaz) | Kolay (Halka sınırı net) |
| **En İyi Kullanım Alanı** | Basit CRUD, MVP, prototip | Zengin iş mantığı, çoklu entegrasyon | Uzun ömürlü, kritik kurumsal çekirdekler |

> **Mühendis Notu:** Mimari kurallar sadece ekip içi sözlü anlaşma olarak kalırsa, ilk acil hotfix gecesinde delinir. **ArchUnit** (ve Ders 2'de inceleyeceğimiz **Spring Modulith**) ile bu sınırları CI pipeline'ında otomatik test olarak zorunlu kılın. Üstelik 2027'de kod tabanında çalışan AI ajanları için de ArchUnit testleri mükemmel bir güvenlik bariyeri (guardrail) görevi görür.

## Sık Yapılan Hatalar ve Tuzaklar

- **Mapping Cehennemi ve Aşırı Mühendislik:** Sadece 3 alanı veritabanına kaydeden bir "Ayarlar" mikroservisi için 4 ayrı DTO, 3 arayüz ve MapStruct konfigürasyonu yazmak mimari değil, **kendi ayağına sıkmaktır**. Karmaşıklığı sadece iş kurallarının gerçekten karmaşık olduğu yerlerde ödeyin.
- **Sızıntılı Soyutlamalar (Leaky Abstractions):** `OrderRepositoryPort` arayüzünüzde `org.springframework.data.domain.Page` veya JPA'nın `OrderEntity` sınıfını döndürüyorsanız, aslında hiçbir şeyi soyutlamamışsınızdır; sadece fazladan bir arayüz dosyanız vardır.
- **Anemik Domain Model:** Hexagonal paket yapısını kurup tüm iş kurallarını yine 800 satırlık `OrderService` içine yığmak, `Order` nesnesini ise sadece veri taşıyan cansız bir kaba dönüştürmek. Kurallar mümkün olduğunca verinin yaşadığı Domain nesnesinin içinde olmalıdır.
- **Sadece Mock'lara Güvenmek:** Domain testleriniz 3 milisaniyede yeşil yanabilir ama `JpaOrderAdapter` içindeki SQL sorgusu yanlışsa üretimde patlarsınız. Adapter katmanını mutlaka **Testcontainers** ile gerçek PostgreSQL üzerinde entegrasyon testine sokun.

## Özet ve Altın Kurallar

- **Mimari bir tercih spektrumudur:** Basit CRUD servislerinde Katmanlı Mimariyle başlamak ayıp değil, pragmatik mühendisliktir; iş mantığı büyüdüğünde Hexagonal'e geçin.
- **Bağımlılık yönünü koruyun:** İş kurallarınız veritabanına, mesaj kuyruğuna veya web framework'üne bağımlı olmamalıdır — onlar iş kurallarınıza bağımlı olmalıdır.
- **Sınırları kodla denetleyin:** Çizilen diyagramlar eskir; **ArchUnit** testleri ise mimari erozyonu ilk PR aşamasında yakalar.
- **Modern Java'yı kucaklayın:** Değişmez (`immutable`) domain modelleri için `record`, iş sonucu senaryoları için `sealed interface` ve adapter'larda `switch` pattern matching kullanarak hem okunabilirliği hem güvenliği artırın.

## Pratik Görev

Mevcut veya örnek bir Spring Boot projenizde, hem `JpaRepository` hem de dış bir HTTP API (`RestClient`) çağıran klasik bir `@Service` sınıfı seçin (örneğin bir **abonelik iptal ve iade servisi**).

1. İş kurallarını saf Java `record` ve `sealed interface` kullanarak `domain` paketine taşıyın; hiçbir Spring veya JPA anotasyonu kullanmayın.
2. Veritabanı ve ödeme sağlayıcısı için iki **Outbound Port** ve bunları uygulayan iki **Adapter** yazın.
3. Projeye `archunit-junit5` bağımlılığını ekleyip, `..domain..` paketinin `org.springframework..` ve `jakarta.persistence..` paketlerine bağımlı olmadığını doğrulayan bir ArchUnit testi yazıp çalıştırın.

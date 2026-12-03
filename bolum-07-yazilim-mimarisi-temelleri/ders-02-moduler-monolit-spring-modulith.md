# Bölüm 7 — Ders 2: Modüler Monolit ve Spring Modulith: Mikroservise Koşmadan Önceki Altın Standart

2018–2022 arasında yazılım dünyasında garip bir moda vardı: 5 kişilik bir startup, daha ilk yüz kullanıcısına ulaşmadan 12 mikroservis, 12 ayrı Git reposu, Kafka, Service Mesh ve Kubernetes kümesi kuruyordu. Sonuç? Bir kullanıcı profiline tek bir alan eklemek için 4 ayrı PR açılıyor, lokalde proje ayağa kalkmıyor, dağıtık transaction'lar gece 03:00'te patlıyor ve FinOps faturası ciroyu geçiyordu.

2027 yılında sektör artık bu ergenlik dönemini geride bıraktı. Bugün kıdemli mimarların ortak görüşü net: **"İyi sınırlar çizemediğiniz bir monoliti mikroservislere bölerseniz, elinizde sadece daha pahalı ve ağ üzerinden patlayan bir *dağıtık monolit* olur."**

İşte bu yüzden günümüzün altın standardı **Modüler Monolit (Modular Monolith)** yaklaşımıdır: Tek bir dağıtılabilir birim (tek JAR / tek konteyner), tek bir JVM, ama içeride jilet gibi keskin sınırlarla ayrılmış bağımsız iş modülleri. Java ekosisteminde bu mimariyi birinci sınıf vatandaş yapan araç ise **Spring Modulith**.

## Neden "Önce Mikroservis" Bir Tuzaktır? (Monolit ≠ Spagetti)

"Monolit" kelimesi yıllarca haksız yere "spagetti kod" ile eş anlamlı kullanıldı. Oysa monolit sadece bir **dağıtım (deployment) topolojisidir**; kodun dağınık olup olmadığını belirleyen şey modülerliktir.

Ders 1'de gördüğümüz Hexagonal sınırları tek bir modülün içini temiz tutar; Modüler Monolit ise o modüllerin birbirine nasıl dokunacağını düzenler. Gelin üç yaklaşımı gerçek dünya kriterleriyle karşılaştıralım:

| Kriter | Spagetti Monolit | Modüler Monolit (Spring Modulith) | Mikroservis Mimarisi |
| :--- | :--- | :--- | :--- |
| **Dağıtım Birimi** | Tek JAR | Tek JAR | N adet bağımsız servis |
| **Modül Sınırları** | Yok (herkes her şeyi çağırır) | Derleme & test zamanında zorunlu | Ağ (HTTP/gRPC/Kafka) sınırı |
| **Veri Tutarlılığı** | ACID Transaction | ACID + Yerel Outbox (Eventual) | Saga / Dağıtık Outbox |
| **Operasyon & FinOps Maliyeti** | Düşük | Düşük (Tek JVM + Virtual Threads) | Yüksek (Ağ, Gözlemlenebilirlik, CI/CD) |
| **İdeal Ekip Ölçeği** | 1–3 kişi (kısa ömürlü) | 3–40 kişi (çoğu ürün için ideal) | 50+ kişi, bağımsız ölçekleme gereksinimi |

> **Altın Kural:** Mikroservisler bir *kod organizasyonu* aracı değil, bir *organizasyonel ölçekleme* aracıdır. Bir modülü ayrı bir servis olarak çıkarmak için elinizde somut bir neden (farklı ölçekleme ihtiyacı, bağımsız ekip/dağıtım hızı, farklı teknoloji yığını) yoksa, Modüler Monolit'te kalın.

## Spring Modulith: Paket Yapısını Mimari Sözleşmeye Dönüştürmek

Spring Boot 3.4+/4.0 ile mükemmel uyum içinde çalışan **Spring Modulith**, geleneksel katmana göre paketlemeyi (`controller`, `service`, `repository`) çöpe atar ve **özelliğe/modüle göre paketlemeyi (Package by Feature)** benimser.

Kural son derece zariftir: Ana uygulama sınıfının (`@SpringBootApplication`) hemen altındaki her paket bir **Uygulama Modülüdür**. Modülün kök paketindeki `public` sınıflar o modülün dışa açık API'sidir; `internal` alt paketindeki her şey ise dış dünyaya kapalıdır!

```text
com.bible.shop
├── ShopApplication.java
├── order/                          ◀── Modül 1: Sipariş
│   ├── OrderApi.java               (public API)
│   ├── OrderCompletedEvent.java    (public Domain Event)
│   └── internal/
│       ├── OrderService.java       (diğer modüller erişemez!)
│       └── OrderRepository.java
├── inventory/                      ◀── Modül 2: Stok
│   └── internal/
│       └── InventoryEventListener.java  ──▶ OrderCompletedEvent dinler
└── notification/                   ◀── Modül 3: Bildirim
    └── internal/
        └── EmailNotificationListener.java
```

Aşağıdaki tek bir test metodu, Spring Modulith'in tüm modül sınırlarını, `internal` ihlallerini ve modüller arası döngüsel bağımlılıkları (cyclic dependencies) CI pipeline'ında otomatik yakalamasını sağlar:

```java
package com.bible.shop;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;
import org.springframework.modulith.docs.Documenter;

class ModularityVerificationTest {

    private final ApplicationModules modules = ApplicationModules.of(ShopApplication.class);

    @Test
    void verifyModularStructure() {
        // Herhangi bir modül başka bir modülün 'internal' paketine erişirse
        // veya A -> B -> A döngüsü oluşursa build ANINDA kırılır!
        modules.verify();
    }

    @Test
    void generateArchitectureDocs() {
        // Koddan otomatik C4 / PlantUML modül diyagramları üretir
        new Documenter(modules).writeDocumentation();
    }
}
```

## Olay Güdümlü İletişim ve Transactional Outbox Sihri

Modüler Monolit'te modüller birbirinin servislerini doğrudan çağırmak yerine, mümkün olduğunca **uygulama olayları (Application Events)** üzerinden gevşek bağlı (loosely coupled) konuşmalıdır.

"İyi ama `OrderService` siparişi veritabanına yazdıktan sonra uygulama çökerse ve `Inventory` olayı kaçırırsa ne olacak?" dediğinizi duyar gibiyim. İşte Spring Modulith'in en parlak özelliği burada devreye girer: **Event Publication Registry (Yerleşik Transactional Outbox)**.

`spring-modulith-starter-jdbc` (veya JPA) eklediğinizde, yayınlanan her olay **aynı veritabanı transaction'ı içinde** PostgreSQL'deki `event_publication` tablosuna kaydedilir. Dinleyici başarıyla tamamlanınca kayıt kapatılır; uygulama o esnada çökerse yeniden başladığında tamamlanmamış olaylar otomatik tekrar işlenir!

```java
// 1. Order modülünün dışa açık olayı (Java 21+ Record)
package com.bible.shop.order;

import java.util.UUID;

public record OrderCompletedEvent(UUID orderId, UUID productId, int quantity) {}

// 2. Order modülü içinde olayı yayınlama
package com.bible.shop.order.internal;

@Service
class OrderService {
    private final OrderRepository repository;
    private final ApplicationEventPublisher events;

    OrderService(OrderRepository repository, ApplicationEventPublisher events) {
        this.repository = repository;
        this.events = events;
    }

    @Transactional
    public UUID completeOrder(UUID productId, int quantity) {
        var order = repository.save(new OrderEntity(UUID.randomUUID(), productId, quantity));
        // Aynı DB transaction'ı içinde event_publication tablosuna yazılır
        events.publishEvent(new OrderCompletedEvent(order.getId(), productId, quantity));
        return order.getId();
    }
}

// 3. Inventory modülünde asenkron ve izole dinleyici
package com.bible.shop.inventory.internal;

@Component
class InventoryEventListener {
    private final StockRepository stockRepository;

    InventoryEventListener(StockRepository stockRepository) {
        this.stockRepository = stockRepository;
    }

    // @Async + @Transactional(REQUIRES_NEW) + @TransactionalEventListener(AFTER_COMMIT) birleşimi!
    @ApplicationModuleListener
    void on(OrderCompletedEvent event) {
        stockRepository.decrementStock(event.productId(), event.quantity());
    }
}
```

Ve en güzeli: `@ApplicationModuleTest` ile tüm uygulamayı değil, **sadece tek bir modülü** izole biçimde test edebilirsiniz:

```java
@ApplicationModuleTest
class OrderModuleIntegrationTest {

    @Test
    void publishesOrderCompletedEvent(Scenario scenario) {
        scenario.stimulate(() -> orderService.completeOrder(UUID.randomUUID(), 2))
                .andWaitForEventOfType(OrderCompletedEvent.class)
                .matching(e -> e.quantity() == 2)
                .toArrive();
    }
}
```

> **Mühendis Notu:** Spring Modulith, OpenTelemetry/Micrometer ile tam entegredir; her modül arası olay geçişini ayrı bir trace span olarak kaydeder. Ayrıca ileride `inventory` modülü gerçekten ayrı bir mikroservis olmak zorunda kalırsa, sadece `spring-modulith-events-kafka` (veya RabbitMQ) ekleyip `@Externalized("shop.orders.completed")` anotasyonunu koymanız yeterlidir — iş kodunuz neredeyse hiç değişmez!

## Sık Yapılan Hatalar ve Tuzaklar

- **Modüller Arası JPA `@ManyToOne` İlişkileri:** `OrderEntity` içinden `inventory` modülüne ait `ProductEntity`'ye doğrudan JPA ilişkisi kurarsanız, veritabanı seviyesinde gizli bir spagetti yaratırsınız. Modüller arası referansları **nesne referansı ile değil, sadece ID (`UUID productId`) ile** tutun.
- **Dev `shared` / `common` Çöplüğü:** İki modülün ortak kullandığı her şeyi `common` paketine atmak, zamanla her modülün bağımlı olduğu yeni bir "Tanrı Modülü" doğurur. `shared` modülünde sadece gerçek değer nesneleri (`Money`, `Currency`, `TenantId`) yaşamalıdır.
- **Döngüsel Bağımlılıklar:** `order` modülü `payment`'ı, `payment` da `order`'ı doğrudan çağırıyorsa modül sınırlarınız yanlıştır. İletişimi tek yönlü olaylara çevirin.
- **Erken Mikroservis Parçalaması:** Trafiği saniyede 20 istek olan bir uygulamayı "ileride büyürüz" diye 8 servise bölmek, ekibin geliştirme hızını yarıya indirir. Önce modüler monolit olarak büyüyün, dar boğazı ölçümle (metrics) görünce ilgili modülü ayırın.

## Özet ve Altın Kurallar

- **Monolit kötü değildir, spagetti kötüdür:** Modüler Monolit; tek dağıtım biriminin basitliğini, mikroservislerin mantıksal izolasyonuyla birleştirir.
- **Sınırları Spring Modulith'e korutun:** `ApplicationModules.of(...).verify()` testini CI'da zorunlu kılarak mimari erozyonu sıfırlayın.
- **Veriyi modüle özel tutun:** Modüller başka bir modülün tablolarına doğrudan SQL join veya JPA ilişkisi atmamalı; iletişim public API veya olaylar (`@ApplicationModuleListener`) üzerinden yürümelidir.
- **Geleceğe açık kapı bırakın:** Transactional Outbox ile modüller arası olayları bugün aynı JVM'de çalıştırıp, yarın ihtiyaç doğduğunda tek anotasyonla Kafka'ya taşıyabilirsiniz.

## Pratik Görev

Bir e-ticaret veya klinik randevu uygulaması için 3 modüllü (`appointment`, `billing`, `notification`) bir Spring Boot + Spring Modulith iskeleti oluşturun:

1. `appointment` modülü bir randevu onaylandığında `AppointmentConfirmedEvent` (`record`) yayınlasın.
2. `billing` ve `notification` modülleri bu olayı `@ApplicationModuleListener` ile dinlesin; `appointment.internal` paketindeki hiçbir sınıfı import etmesin.
3. Bilerek `billing` içinden `appointment.internal` paketindeki bir sınıfı çağırın ve `ApplicationModules.of(...).verify()` testinin bu ihlali nasıl yakaladığını görün; ardından ihlali temizleyip `Documenter` ile otomatik modül dokümantasyonunuzu üretin.

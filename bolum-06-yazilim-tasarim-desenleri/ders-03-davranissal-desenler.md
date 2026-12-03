# Bölüm 6 — Ders 3: Davranışsal Desenler: Strategy, Observer, Command ve State

Her kıdemli mühendisin kariyerinde mutlaka karşılaştığı o meşhur 700 satırlık `calculatePrice()` metodu vardır. İçinde 14 tane `else if`, 3 seviye iç içe `switch` ve üstünde *"Buraya dokunma, 2023 Kara Cuma'sında yazıldı, neden çalıştığını bilmiyoruz"* yazan bir yorum bulunur. Bir de iptal edilmiş bir siparişin bir şekilde "Kargoya Verildi" durumuna geçtiği, müşterinin bedava ürün aldığı o gizemli bug...

Ders 1'de nesneleri nasıl yaratacağımızı, Ders 2'de onları birbirine nasıl bağlayacağımızı gördük. Şimdi sahne **Davranışsal Desenler (Behavioral Patterns)** için açılıyor. Bu desenler, nesneler arasındaki **iletişimi, sorumluluk dağılımını ve çalışma zamanındaki (runtime) davranış değişimlerini** yönetir.

---

## 1. Strategy Deseni: Devasa `if-else` Zincirlerine Cerrahi Müdahale

**Strategy**, aynı işi farklı yollarla yapan algoritmaları birer aile halinde kapsüller ve çalışma zamanında birbirlerinin yerine geçebilmelerini sağlar.

2027'de Java'da Strategy desenini iki farklı ağırlık sınıfında uygularız:
1. **Hafif (Durumsuz) Stratejiler:** Koca koca sınıflar yazmaya gerek yok! Java'nın `@FunctionalInterface` ve Lambda ifadeleri zaten yerleşik bir Strategy desenidir.
2. **Kurumsal (Bağımlılık İçeren) Stratejiler:** Veritabanına veya dış API'ye gitmesi gereken stratejileri, Ders 1'de gördüğümüz gibi Spring bean'leri olarak tanımlayıp enjekte ederiz.

```java
// 1. Hafif Strategy: Tek satırda fonksiyonel arayüz
@FunctionalInterface
public interface DiscountStrategy {
    BigDecimal apply(BigDecimal total);

    static DiscountStrategy percentage(double rate) {
        return total -> total.multiply(BigDecimal.valueOf(1.0 - rate));
    }

    static DiscountStrategy fixedAmount(BigDecimal discount) {
        return total -> total.subtract(discount).max(BigDecimal.ZERO);
    }
}

// 2. Kullanım: Çalışma zamanında dinamik strateji seçimi
public record PricingContext(Map<String, DiscountStrategy> strategies) {

    public BigDecimal calculateFinalPrice(String promoCode, BigDecimal rawTotal) {
        return strategies
                .getOrDefault(promoCode, DiscountStrategy.fixedAmount(BigDecimal.ZERO))
                .apply(rawTotal);
    }
}
```

Yeni bir kampanya ("VIP müşteriye %25 + ücretsiz kargo") geldiğinde mevcut kodu bozmazsın; sadece haritaya yeni bir strateji kaydedersin.

---

## 2. Observer Deseni: Spring Events ile Gevşek Bağlılık

Ders 2'deki `OrderCheckoutFacade` örneğini hatırla: Sipariş tamamlandığında doğrudan `EmailService`, `LoyaltyPointsService` ve `AnalyticsService` çağırmak yerine sadece `events.publishEvent(new OrderCompletedEvent(...))` demiştik. İşte **Observer (Gözlemci)** deseninin Spring Boot 3.4+/4.0 dünyasındaki modern yüzü budur!

Yayıncı (Publisher), olayı kimin dinlediğini bilmez. Dinleyiciler (Observers) birbirinden habersizdir. Ancak burada **production'da çok can yakan** kritik bir detay vardır:

```java
public record OrderCompletedEvent(String orderId, String invoiceId, String customerEmail) {}

@Component
public class OrderNotificationListener {

    private final EmailClient emailClient;

    public OrderNotificationListener(EmailClient emailClient) {
        this.emailClient = emailClient;
    }

    // KRİTİK: Sadece DB transaction başarıyla COMMIT edildiyse ve ayrı Virtual Thread'de çalış!
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onOrderCompleted(OrderCompletedEvent event) {
        emailClient.sendReceipt(event.customerEmail(), event.invoiceId());
    }
}
```

> **Altın Kural:** Veritabanı işlemi sırasında dış dünyaya yan etki (e-posta, SMS, Kafka mesajı) göndereceksen asla düz `@EventListener` kullanma; `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` kullan. Aksi halde DB transaction'ı rollback olsa bile müşteriye *"Siparişiniz onaylandı!"* e-postası gider. 2027'de **Spring Modulith** kullanıyorsan `@ApplicationModuleListener` anotasyonu bunu otomatik olarak **Transactional Outbox** tablosuyla garanti altına alır; uygulama tam o an çökse bile olay kaybolmaz.

---

## 3. Command Deseni: İsteği Nesneye Çevir, Kuyruğa Al, Geri Al

Bir metodu doğrudan çağırdığında o eylem o an gerçekleşir ve uçar gider. Peki o eylemi **kuyruğa atmak**, **denetim (audit) kaydına yazmak**, **yeniden denemek (retry)** veya **geri almak (undo/compensate)** istersen?

**Command** deseni, bir isteği tüm parametreleriyle birlikte bağımsız bir nesneye dönüştürür. Bugün CQRS mimarilerinde, Saga telafi (compensation) adımlarında ve hatta **Spring AI / MCP (Model Context Protocol)** tabanlı yapay zekâ ajanlarının araç (tool) çağrılarında gördüğümüz yapı tam olarak Command desenidir:

```java
public interface InventoryCommand {
    void execute();
    void undo();
}

public record ReserveStockCommand(
        InventoryRepository repo,
        String sku,
        int quantity
) implements InventoryCommand {

    @Override
    public void execute() {
        repo.decrementStock(sku, quantity);
    }

    @Override
    public void undo() {
        repo.incrementStock(sku, quantity);
    }
}

// Komutları yürüten ve hata anında zinciri geri saran Invoker
@Component
public class CommandExecutor {
    public void runAllOrRollback(List<InventoryCommand> commands) {
        Deque<InventoryCommand> executed = new ArrayDeque<>();
        try {
            for (var cmd : commands) {
                cmd.execute();
                executed.push(cmd);
            }
        } catch (RuntimeException ex) {
            while (!executed.isEmpty()) {
                executed.pop().undo();
            }
            throw ex;
        }
    }
}
```

---

## 4. State Deseni: Geçersiz Durumları Derleme Zamanında İmkânsız Kılmak

Klasik projelerde sipariş durumu tek bir `enum OrderStatus` ile tutulur; `Order` sınıfının içinde ise `trackingNumber`, `cancelledAt`, `cancelReason` gibi yarısı sürekli `null` duran 10 tane alan vardır. Sonuç? İptal edilmiş siparişe kargo takip numarası atanır, kimse fark etmez.

**State** deseni, bir nesnenin davranışının iç durumuna göre değişmesini sağlar. Modern Java (21–25) ile gelen `sealed interface` + `record` + Pattern Matching birleşimi, State desenini **tip güvenli bir durum makinesine (Type-Safe State Machine)** dönüştürür:

```text
  +-----------+    pay()     +--------+    ship(trackNo)    +-----------+
  |  Pending  | -----------> |  Paid  | ------------------> |  Shipped  |
  +-----+-----+              +---+----+                     +-----------+
        |                        |
        | cancel(reason)         | cancel(reason)
        v                        v
  +-----------------------------------+
  |             Cancelled             |  (Son durum: ship() veya pay() YASAK!)
  +-----------------------------------+
```

Şu kodun temizliğine ve güvenliğine bak:

```java
public sealed interface OrderState permits Pending, Paid, Shipped, Cancelled {}

public record Pending(String orderId, BigDecimal amount) implements OrderState {}
public record Paid(String orderId, String paymentTxId) implements OrderState {}
public record Shipped(String orderId, String trackingNo, Instant shippedAt) implements OrderState {}
public record Cancelled(String orderId, String reason) implements OrderState {}

public final class OrderStateMachine {

    public static OrderState ship(OrderState current, String trackingNo) {
        return switch (current) {
            case Paid p -> new Shipped(p.orderId(), trackingNo, Instant.now());
            case Pending p -> throw new IllegalStateException("Ödenmemiş sipariş kargolanamaz: " + p.orderId());
            case Shipped s -> throw new IllegalStateException("Sipariş zaten kargoda: " + s.trackingNo());
            case Cancelled c -> throw new IllegalStateException("İptal edilmiş sipariş kargolanamaz: " + c.reason());
        };
    }
}
```

`Shipped` durumunda `trackingNo` alanının `null` olma şansı yoktur; `Pending` durumunda ise `trackingNo` alanı **var bile değildir**!

> **Mühendis Notu:** Çok dallı, kalıcı (persistent) ve günler süren iş akışların (örneğin kredi onay süreci) varsa kendi el yapımı state machine'ini büyütmek yerine Temporal, Spring Statemachine veya veritabanı destekli bir workflow motoru kullanmayı değerlendir.

### Davranışsal Desenler Hızlı Rehber

| Desen | Çözdüğü Temel Problem | 2027 Java & Spring Boot Karşılığı |
| :--- | :--- | :--- |
| **Strategy** | Çalışma zamanında algoritma/kural değiştirmek | `@FunctionalInterface` (Lambda) veya Spring `Map<Key, StrategyBean>` |
| **Observer** | Olay üretici ile dinleyicileri birbirinden ayırmak | `ApplicationEventPublisher`, `@TransactionalEventListener`, Spring Modulith Outbox |
| **Command** | Eylemleri nesneleştirip kuyruklamak, loglamak, geri almak | Immutable `record` komutları + Handler/Invoker, CQRS, MCP Tool çağrıları |
| **State** | Duruma bağlı davranış ve geçersiz geçişleri engellemek | `sealed interface` + `record` durumları + exhaustive `switch` |

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Event Spaghetti (Olay Spagettisi):** `OrderCreated` -> `StockReserved` -> `InvoiceCreated` -> `OrderUpdated` -> `OrderCreated` gibi zincirleme olaylar kontrolden çıkarsa, sistemde neyin ne zaman çalıştığını kimse takip edemez. Olay akışlarını **OpenTelemetry Distributed Tracing** ile mutlaka izle ve derinliği 2-3 adımda sınırla.
2. **Commit Öncesi Yan Etki:** `@EventListener` varsayılan olarak yayıncı ile **aynı thread ve aynı transaction** içinde senkron çalışır. Ağır bir işi veya dış API çağrısını doğrudan `@EventListener` içine koyarsan DB bağlantısını kilitleyip connection pool'u tüketirsin.
3. **İki Dallı `if` İçin Strategy Yazmak:** Sadece `if (isWeekend) ... else ...` gibi basit ve büyümeyecek bir koşul için 4 dosya ve 1 arayüz açma. Strategy, varyasyon sayısı 3'ü geçtiğinde veya sık değiştiğinde değer üretir.
4. **Durum Verisini Karıştırmak:** `State` nesnelerini değiştirilebilir (mutable) yapmak eşzamanlılık (concurrency) hatalarına davetiye çıkarır; her geçişte yeni, değişmez bir `record` döndür.

---

## Özet ve Altın Kurallar

- **Algoritma değişiyorsa Strategy:** Basit kurallar için Lambda, bağımlılık isteyen kurallar için Spring bean haritası kullan.
- **Yan etkileri ayır (Observer):** Çekirdek iş akışını e-posta, analitik ve bildirimden kopar; her zaman `AFTER_COMMIT` (veya Transactional Outbox) ile çalış.
- **Eylemi veri yap (Command):** Geri alma (undo), tekrar deneme veya denetim kaydı gereken işlemleri `record` tabanlı komutlara sar.
- **Geçersiz durumları imkânsız kıl (State):** `enum` + nullable alanlar yerine `sealed interface` ve `record` kullanarak iş kurallarını derleyiciye denetlet.

---

## Pratik Görev

Bir SaaS abonelik (Subscription) modülü tasarlıyorsun. Abonelik şu durumlardan geçebiliyor: `Trial`, `Active`, `PastDue` (ödeme gecikmiş) ve `Cancelled`.

**Görevin:**
1. `SubscriptionState` için `sealed interface` ve her duruma özgü alanları taşıyan `record` sınıflarını yaz (örneğin `Trial` sadece `endsAt` taşısın, `Active` `planCode` ve `nextBillingDate` taşısın, `Cancelled` `cancelledAt` ve `reason` taşısın).
2. `renew()`, `markPastDue()` ve `cancel()` geçişlerini yapan exhaustive `switch` tabanlı bir `SubscriptionStateMachine` oluştur (`Cancelled` durumundan `Active`'e doğrudan geçişi engelle).
3. Abonelik `PastDue` durumuna geçtiğinde `SubscriptionPastDueEvent` yayınlayan bir servis metodu ve bu olayı **sadece veritabanı commit'inden sonra asenkron** olarak dinleyip hatırlatma e-postası atan bir `@TransactionalEventListener` bileşeni yaz.

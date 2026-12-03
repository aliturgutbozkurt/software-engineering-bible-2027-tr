# Bölüm 7 — Ders 3: Domain-Driven Design (DDD): Bounded Context, Aggregate ve Ubiquitous Language

Bir toplantı odası düşünün. Satış ekibi *"Müşteri sepeti onayladığında indirim uygulanmalı"* diyor. Lojistik ekibi *"Müşterinin teslimat bölgesi değiştiyse depo yönlendirmesi güncellenmeli"* diyor. Finans ekibi ise *"Müşterinin vergi numarası ve kredi limiti kontrol edilmeli"* diyor.

Arka planda zavallı bir yazılım ekibi, bu üç ekibin de aynı kelimeden bahsettiğini sanıp tek bir `Customer` tablosu ve 85 alanlı dev bir `CustomerEntity` sınıfı yazıyor. Altı ay sonra Lojistik ekibi bir adres alanı değiştirirken Finans'ın fatura kesme akışı patlıyor. Herkes aynı kelimeyi kullanıyor ama aslında **üç farklı şeyden** bahsediyor.

Ders 2'de Spring Modulith ile teknik modül sınırlarını nasıl koruyacağımızı gördük. Peki o sınırları *tam olarak nereden* çizeceğiz? Bir sınıf hangi modüle ait, iki kavram ne zaman ayrılmalı? İşte Eric Evans'ın **Domain-Driven Design (DDD)** felsefesi tam bu sorunun cevabını verir.

## Ubiquitous Language (Ortak Dil): Çeviri Kayıplarını Sıfırlamak

Klasik projelerde iş birimi bir dil konuşur (*"Poliçe yenilendi"*, *"Randevu ertelendi"*), yazılımcı ise veritabanı dili konuşur (*"`status` kolonu `4` yapıldı"*, *"`flag_active = false`"*). Her özellik talebinde zihinsel bir tercüme yapılır ve her tercümede bilgi kaybolur.

**Ubiquitous Language (Ortak Dil)**, iş uzmanları (Domain Experts) ile mühendislerin **aynı kavramları birebir aynı isimlerle** konuşması ve bu isimlerin doğrudan sınıf, metot ve olay adlarına yansımasıdır. Kodunuzda `order.setStatus(OrderStatus.CANCELLED)` görmek yerine `order.cancel(CancellationReason.CUSTOMER_REQUEST)` görmelisiniz.

> **Mühendis Notu:** 2027'de Agentic Coding araçlarıyla çalışırken Ortak Dil'in değeri ikiye katlandı. İş kurallarını net isimlendirilmiş metotlarla (`subscription.suspendForNonPayment()`) ifade eden bir kod tabanında, hem yeni katılan bir geliştirici hem de AI kodlama ajanları niyeti anında kavrar ve yanlış yan etkiler üretmez.

## Bounded Context (Sınırlı Bağlam): Aynı Kelime, Farklı Dünya

DDD'nin en güçlü stratejik aracı **Bounded Context (Sınırlı Bağlam)** kavramıdır. Bir kelime, yalnızca belirli bir bağlamın sınırları içinde tek ve net bir anlama sahiptir.

"Ürün" veya "Müşteri" kavramını tüm şirket için tek bir devasa modelde birleştirmeye çalışmak yerine, her bağlamın kendi yalın modelini çizmesine izin veririz:

```text
┌───────────────────────────┐   ┌───────────────────────────┐   ┌───────────────────────────┐
│      SATIŞ BAĞLAMI        │   │      KARGO BAĞLAMI        │   │     MUHASEBE BAĞLAMI      │
│  (Catalog & Checkout)     │   │      (Fulfillment)        │   │        (Billing)          │
├───────────────────────────┤   ├───────────────────────────┤   ├───────────────────────────┤
│  Product:                 │   │  ParcelItem:              │   │  InvoiceLine:             │
│  - title, images, price   │   │  - weightKg, dimensions   │   │  - taxRate, ledgerCode    │
│  - campaignDiscount       │   │  - warehouseShelfCode     │   │  - netAmount, vatAmount   │
└─────────────┬─────────────┘   └─────────────┬─────────────┘   └─────────────┬─────────────┘
              │         OrderPlacedEvent      │                               │
              └──────────────────────────────▶┴──────────────────────────────▶┘
```

Ders 2'deki **Spring Modulith** yapısıyla buradaki mükemmel örtüşmeyi fark ettiniz mi? İyi tasarlanmış bir Modüler Monolit'te her **Bounded Context**, genellikle tek bir **Application Module** olarak yaşar. Dış bir eski (legacy) sistemle veya karmaşık bir üçüncü parti API ile konuşmanız gerektiğinde ise, o sistemin dağınık veri modelini kendi bağlamınıza sızdırmamak için araya bir **Anti-Corruption Layer (ACL)** — yani bir tercüman adaptör — koyarsınız.

## Taktiksel DDD: Aggregate Root, Value Object ve Invariant Koruması

Stratejik DDD (Bounded Context ve Ortak Dil) haritayı çizer; Taktiksel DDD ise o haritanın içindeki kodu nasıl zırhlandıracağınızı belirler. En kritik dört yapı taşını özetleyelim:

| Kavram | Kimliği (ID) Var mı? | Değişebilir mi? | Görevi Nedir? |
| :--- | :--- | :--- | :--- |
| **Value Object** | Hayır (değeriyle eşittir) | Hayır (Immutable) | `Money`, `Email`, `DateRange` gibi kendi doğrulamasını taşıyan kavramlar |
| **Entity** | Evet (benzersiz ID) | Evet (kontrollü) | Yaşam döngüsü boyunca takip edilen varlıklar |
| **Aggregate Root** | Evet | Evet (yalnızca kendi metotlarıyla) | İş kurallarını (**Invariants**) ve transaction sınırını koruyan kapı bekçisi |
| **Domain Event** | Olay zamanı/ID | Hayır (geçmişte oldu) | Bağlamda gerçekleşen önemli iş olayını (`OrderPaid`) duyurmak |

**Aggregate**, birlikte tutarlı kalması gereken nesnelerin oluşturduğu bir kümedir. Dış dünyadan bu kümenin içindeki alt nesnelere (örneğin `OrderLine`) doğrudan erişilmez; her işlem **Aggregate Root** (`Order`) üzerinden geçer.

Gelin modern Java 21–25 (`record`) ve Spring Data'nın `@DomainEvents` desteğiyle, iş kurallarını kendi içinde koruyan gerçek bir Aggregate Root yazalım:

```java
// 1. Value Objects — Saf Java Record ile sıfır boilerplate ve garantili geçerlilik
public record CustomerId(UUID value) {
    public CustomerId { Objects.requireNonNull(value, "CustomerId boş olamaz"); }
}

public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Tutar negatif olamaz: " + amount);
        }
    }

    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("Farklı para birimleri toplanamaz.");
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }
}

// 2. Domain Event (Geçmiş zaman kipiyle isimlendirilir!)
public record OrderCancelledEvent(UUID orderId, String reason, Instant occurredAt) {}

// 3. Aggregate Root — Invariant (değişmez kural) koruyucusu
public class Order extends AbstractAggregateRoot<Order> {

    private final UUID id;
    private final CustomerId customerId; // Başka Aggregate'e SADECE ID ile referans!
    private final List<OrderLine> lines = new ArrayList<>();
    private OrderStatus status = OrderStatus.DRAFT;

    public Order(UUID id, CustomerId customerId) {
        this.id = Objects.requireNonNull(id);
        this.customerId = Objects.requireNonNull(customerId);
    }

    public void addLine(UUID productId, int quantity, Money unitPrice) {
        if (status != OrderStatus.DRAFT) {
            throw new IllegalStateException("Onaylanmış siparişe yeni ürün eklenemez.");
        }
        if (lines.size() >= 50) {
            throw new IllegalStateException("Bir siparişte en fazla 50 kalem bulunabilir.");
        }
        lines.add(new OrderLine(productId, quantity, unitPrice));
    }

    public void cancel(String reason) {
        if (status == OrderStatus.SHIPPED) {
            throw new IllegalStateException("Kargoya verilmiş sipariş doğrudan iptal edilemez.");
        }
        this.status = OrderStatus.CANCELLED;
        // Spring Data repository.save(order) çağrıldığında bu olay otomatik yayınlanır!
        registerEvent(new OrderCancelledEvent(this.id, reason, Instant.now()));
    }

    public Money totalAmount(Currency currency) {
        return lines.stream()
                .map(OrderLine::subtotal)
                .reduce(new Money(BigDecimal.ZERO, currency), Money::add);
    }
}
```

> **Altın Kural:** Bir Aggregate'i mümkün olduğunca **küçük** tutun ve bir veritabanı transaction'ı içinde ideal olarak **sadece tek bir Aggregate** güncelleyin. Başka bir Aggregate'te değişiklik gerekiyorsa bunu **Domain Event** ile asenkron (eventual consistency) tetikleyin.

## Sık Yapılan Hatalar ve Tuzaklar

- **"Tanrı Aggregate" (God Aggregate) Tasarlamak:** `Customer` Aggregate'inin içine o müşterinin tüm `Order`, `Invoice` ve `SupportTicket` listelerini doldurmak. Müşterinin 5.000 siparişi olduğunda tek bir adres güncellemesi bile belleği şişirir ve eşzamanlı işlemlerde sürekli `OptimisticLockingFailureException` patlatır.
- **Her Yerde Ağır DDD Uygulamak:** DDD pahalı bir yatırımdır. Şirketinize asıl rekabet avantajı sağlayan **Core Domain**'de (örneğin fiyatlandırma motoru, eşleştirme algoritması, klinik randevu kuralları) DDD'nin tüm gücünü kullanın; ama "Ülke/Şehir Yönetimi" gibi bir **Generic Subdomain** için basit CRUD yazıp geçin.
- **Stratejiyi Atlayıp Sadece Taktiksel Kalıplara Dalmak:** İş birimiyle hiç konuşmadan, Bounded Context çizmeden sırf sınıf isimlerinin sonuna `AggregateRoot` ve `ValueObject` eklemek DDD değildir; sadece süslü isimlendirilmiş eski koddur.
- **Public Setter'larla Invariant Delmek:** Aggregate içine `cancel()` metodu koyup aynı zamanda `setStatus()` metodunu `public` bırakırsanız, bir geliştirici bir gün mutlaka `setStatus()` çağırıp iş kuralınızı bypass edecektir.

## Özet ve Altın Kurallar

- **Önce strateji, sonra kod:** DDD'nin %80'i doğru **Bounded Context** sınırları çizmek ve **Ubiquitous Language** konuşmaktır; kalan %20'si taktiksel Java sınıflarıdır.
- **Her kavram kendi bağlamında yaşar:** Satış'ın `Product`'ı ile Kargo'nun `ParcelItem`'ı ayrı modellerdir; onları tek tabloda birleştirmeye çalışmayın.
- **Value Object'ler için Java `record` kullanın:** `String email` veya `BigDecimal price` gibi ilkel takıntılardan (Primitive Obsession) kurtulun; doğrulamayı `record` kurucusuna gömün.
- **Aggregate = Transaction sınırı:** Aggregate Root'lar başka Aggregate'lere nesne referansı yerine ID ile bağlanır ve dış dünyayla **Domain Event** üzerinden haberleşir.

## Pratik Görev

Çalıştığınız (veya hayal ettiğiniz) bir e-ticaret ya da abonelik platformunda, içinde `public` getter/setter'lar ve `BigDecimal` + `String` ilkel tipleri bulunan bir `Subscription` (Abonelik) sınıfını ele alın:

1. `Money`, `EmailAddress` ve `BillingPeriod` kavramlarını kendi doğrulama kurallarını içeren Java `record` **Value Object**'lerine dönüştürün.
2. `Subscription` sınıfını gerçek bir **Aggregate Root** yapın: `public` setter'ları kaldırın; `upgradePlan(...)`, `cancel(...)` gibi Ortak Dil metotları ekleyin ve *"İptal edilmiş abonelik yükseltilemez"* kuralını (invariant) içeride koruyun.
3. Abonelik iptal edildiğinde `SubscriptionCancelledEvent` üretecek şekilde Spring Data `AbstractAggregateRoot` (veya olay listesi) mekanizmasını bağlayın ve iş kurallarını saf JUnit 5 testleriyle doğrulayın.

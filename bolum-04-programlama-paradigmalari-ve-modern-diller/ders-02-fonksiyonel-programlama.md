# Bölüm 4 — Ders 2: Fonksiyonel Programlama: Immutability, Stream API ve Kompozisyon

Bir Cuma akşamı saat 17:45'te production alarmı çaldığını hayal et: Bazı müşterilerin faturasında indirim iki kez uygulanmış, bazılarında ise `ConcurrentModificationException` patlamış. Kodu açıyorsun; ortada hiçbir veritabanı hatası yok. Tek suçlu, bir servis metodunun parametre olarak aldığı `List<OrderItem>` listesini **"şurada hızlıca sıralayıp iki eleman ekleyeyim"** diyerek yerinde değiştirmesi (`mutate` etmesi). O listeyi aynı anda okuyan başka bir akış ise verinin ayaklarının altından kaydığını fark ettiğinde iş işten çoktan geçmiş.

Ders 1'de nesne yönelimli tasarımın 2027'de kalıtımdan kompozisyona ve değişmez (`record`) verilere nasıl evrildiğini gördük. Şimdi o hikâyenin ikinci yarısındayız: **Fonksiyonel Programlama (FP)**. Merak etme, burada "Monad, Endofunctor kategorisindeki bir Monoid'dir" gibi kahveyi boğazında bırakacak akademik cümleler kurmayacağız. Modern Java (21–25 LTS) ve Spring Boot dünyasında FP'yi, hataları doğmadan engelleyen üç somut silah olarak kullanacağız: **Immutability (Değişmezlik)**, **Stream API (+ Java 24/25 Gatherers)** ve **Fonksiyonel Kompozisyon**.

---

## Immutability (Değişmezlik): Eşzamanlı Dünyanın Sigortası

Değiştirilebilir durum (**mutable state**), yazılım mühendisliğindeki en sinsi hata kaynağıdır. Bir nesne oluşturulduktan sonra kimse tarafından değiştirilemiyorsa:
- İki farklı thread (veya Ders 4'te göreceğimiz binlerce Virtual Thread) aynı nesneyi **kilit (`synchronized`) kullanmadan** güvenle okuyabilir.
- Bir metodu çağırdığında parametre olarak verdiğin nesnenin arka planda gizlice bozulmayacağından %100 emin olursun.
- **Saf fonksiyonlar (Pure Functions)** — yani dış dünyayı değiştirmeyen ve aynı girdiye her zaman aynı çıktıyı veren metotlar — birim test ve önbellekleme (caching) için cennettir.

Modern Java'da değişmez veri modeli kurarken tek bir tuzağa dikkat etmelisin: `record` kendi alanlarını `final` yapar ama içindeki bir `List` hâlâ değiştirilebilir (**shallow immutability**). Çözüm, **compact constructor** içinde `List.copyOf(...)` ile savunmacı kopyalama yapmaktır:

```java
package com.bible.cart.domain;

import java.math.BigDecimal;
import java.util.List;
import java.util.stream.Stream;

public record CartItem(String sku, BigDecimal unitPrice, int quantity) {
    public BigDecimal lineTotal() {
        return unitPrice.multiply(BigDecimal.valueOf(quantity));
    }
}

public record ShoppingCart(String cartId, List<CartItem> items) {
    public ShoppingCart {
        // Dışarıdan gelen mutable ArrayList'i anında değiştirilemez kopyaya çevir!
        items = List.copyOf(items);
    }

    // Mevcut sepeti bozmak yerine yeni bir sepet döndürür (Immutable Update)
    public ShoppingCart withAddedItem(CartItem newItem) {
        List<CartItem> updated = Stream.concat(items.stream(), Stream.of(newItem)).toList();
        return new ShoppingCart(cartId, updated);
    }

    public BigDecimal totalAmount() {
        return items.stream()
                .map(CartItem::lineTotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

> **Altın Kural:** Bir `record` içinde `List`, `Set` veya `Map` tutuyorsan compact constructor'da mutlaka `List.copyOf` / `Set.copyOf` / `Map.copyOf` kullan. Aksi hâlde "değişmez" sandığın nesne, elinde `ArrayList` referansı kalan herhangi bir metodun insafına kalır.

---

## Modern Stream API ve Java 24+ Gatherers Devrimi

Klasik imperatif kodda bilgisayara **"nasıl"** yapacağını adım adım tarif edersin (sayaç aç, geçici liste yarat, `if` ile kontrol et, ekle). Stream API ise **"ne"** istediğini beyan eden (**declarative**) bir veri boru hattı (**pipeline**) kurar. Üstelik ara işlemler (**intermediate operations**) tembeldir (**lazy**): terminal işlem çağrılana kadar tek bir eleman bile gereksiz yere işlenmez.

```text
[Kaynak: List<Order>]
        │
        ▼  filter(o -> o.isPaid())        ──▶ Ara işlem (Lazy)
        ▼  map(Order::toAuditEvent)       ──▶ Ara işlem (Lazy)
        ▼  gather(Gatherers.windowFixed(100)) ──▶ Java 24+ Gruplama/Batching!
        │
        ▼  forEach(kafkaPublisher::sendBatch) ──▶ Terminal işlem (Akışı tetikler)
```

Yıllarca Java geliştiricilerinin en büyük derdi şuydu: Stream'de bir listeyi 100'erli paketlere (**batch**) bölmek veya kayan pencere (**sliding window**) hesabı yapmak için `AtomicInteger` ve `Collectors.groupingBy` ile korkunç hileler yazmak zorundaydık. **Java 24 ile kalıcı hâle gelen ve Java 25 LTS'te standartlaşan Stream Gatherers (JEP 485)** bu işkenceyi bitirdi.

Spring Boot servisinde 10.000 faturayı harici bir API'ye 50'şerli paketler hâlinde yollamak artık bu kadar temiz:

```java
package com.bible.billing.application;

import org.springframework.stereotype.Service;
import java.util.List;
import java.util.stream.Gatherers;

@Service
public class InvoiceBatchDispatcher {

    private final ExternalInvoiceClient client;

    public InvoiceBatchDispatcher(ExternalInvoiceClient client) {
        this.client = client;
    }

    public int dispatchPaidInvoices(List<Invoice> invoices) {
        List<List<InvoicePayload>> batches = invoices.stream()
                .filter(Invoice::isPaid)
                .map(InvoicePayload::from)
                .gather(Gatherers.windowFixed(50)) // 50'şerli temiz paketler!
                .toList();

        batches.forEach(client::sendBatch);
        return batches.size();
    }
}
```

---

## Fonksiyonel Kompozisyon: Küçük Parçalardan Büyük İş Kuralları

Ders 1'de nesneleri nasıl birleştirdiğimizi görmüştük; fonksiyonel programlamada ise **fonksiyonları doğrudan birbirine zincirleriz**. Java'daki `Function<T, R>`, `UnaryOperator<T>` ve `Predicate<T>` arayüzleri `andThen`, `compose`, `and`, `or`, `negate` gibi yerleşik birleştirme metotlarıyla gelir.

Bir fiyatlandırma motoru düşün: Kurumsal indirim, sadakat puanı indirimi ve KDV ekleme kurallarını tek bir dev metoda gömmek yerine, her kuralı bağımsız bir `UnaryOperator<BigDecimal>` (veya küçük bir `@FunctionalInterface`) olarak tanımlayıp Spring Boot ile otomatik zincirleyebilirsin:

```java
package com.bible.pricing.application;

import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;
import java.math.BigDecimal;
import java.util.List;
import java.util.function.UnaryOperator;

@FunctionalInterface
public interface PricingStep extends UnaryOperator<BigDecimal> {}

@Component
@Order(1)
class LoyaltyDiscountStep implements PricingStep {
    @Override
    public BigDecimal apply(BigDecimal price) {
        return price.multiply(new BigDecimal("0.90")); // %10 sadakat indirimi
    }
}

@Component
@Order(2)
class VatAdditionStep implements PricingStep {
    @Override
    public BigDecimal apply(BigDecimal price) {
        return price.multiply(new BigDecimal("1.20")); // %20 KDV
    }
}

@Service
public class PricingPipeline {

    private final UnaryOperator<BigDecimal> composedPipeline;

    public PricingPipeline(List<PricingStep> steps) {
        // Tüm kuralları tek bir saf fonksiyonda birleştiriyoruz!
        this.composedPipeline = steps.stream()
                .map(step -> (UnaryOperator<BigDecimal>) step)
                .reduce(UnaryOperator.identity(), (first, second) -> price -> second.apply(first.apply(price)));
    }

    public BigDecimal calculateFinalPrice(BigDecimal basePrice) {
        return composedPipeline.apply(basePrice);
    }
}
```

Hangi yaklaşımı ne zaman seçmeli? İşte 2027 karar tablosu:

| Yaklaşım | En İyi Kullanım Alanı | Kaçınılması Gereken Durum |
| :--- | :--- | :--- |
| **Klasik `for` Döngüsü** | İndeks gerektiren algoritmalar, erken çıkış (`break`), aşırı performans kritik sıcak döngüler | Çok adımlı filtreleme, dönüştürme ve gruplama |
| **Stream API & Gatherers** | Veri filtreleme, dönüştürme, gruplama, `windowFixed`/`windowSliding` batch akışları | Yan etki (DB yazma, dış liste mutasyonu) içeren akışlar |
| **Fonksiyonel Kompozisyon** | Dinamik iş kuralları, validasyon/fiyatlandırma zincirleri, `Predicate` kombinasyonları | Tek seferlik, basit 3 satırlık iş mantığı (gereksiz soyutlama) |

> **Mühendis Notu:** Fonksiyonel programlama **kod golfü** değildir. Eğer 4 satırlık tertemiz bir `for` döngüsünü "daha fonksiyonel olsun" diye 18 satırlık iç içe `flatMap` + `Optional` + `reduce` bulamacına çeviriyorsan, ekibine iyilik değil kötülük yapıyorsun. Okunabilirlik her zaman paradigmadan önce gelir.

---

## Gerçek Hayatta Ne Zaman Patlar?

1. **I/O İşlemlerinde `parallelStream()` Felaketi:** `parallelStream()` arka planda tüm JVM'in paylaştığı `ForkJoinPool.commonPool()` havuzunu kullanır. İçinde veritabanı veya HTTP çağrısı yaparsan tüm Spring Boot uygulamasının CPU havuzunu kilitlersin. `parallelStream()` sadece **saf CPU-yoğun** büyük hesaplamalar içindir; I/O paralelliği için Ders 4'te göreceğimiz **Virtual Threads** kullanılır.
2. **Stream İçinde Gizli Yan Etki (Side Effect):** `.peek(item -> auditRepo.save(item))` veya `.forEach(x -> externalList.add(x))` gibi kullanımlar, özellikle lazy değerlendirme ve paralellikte öngörülemez sonuçlar doğurur. `peek()` sadece debug amaçlıdır; iş mantığı için asla güvenme.
3. **Stream İçinde N+1 Veritabanı Bombası:** `orderIds.stream().map(orderRepo::findById).toList()` masum ve şık görünür ama 500 sipariş için veritabanına 500 ayrı ağ çağrısı atar. Önce `orderRepo.findAllById(orderIds)` ile toplu çek, sonra bellek içi Stream ile işle.
4. **`Optional` Suistimali:** `Optional`'ı sınıf alanı (field) veya metot parametresi olarak kullanmak, ya da `if (opt.isPresent()) return opt.get();` yazmak `Optional`'ın varoluş amacına aykırıdır. `Optional` yalnızca **dönüş tipinde** "değer olmayabilir" sözleşmesini belirtmek ve `map` / `orElseThrow` ile zincirlemek içindir.

---

## Özet ve Altın Kurallar

- **Değişmezlik varsayılan refleksin olsun:** `record` + `List.copyOf()` ikilisiyle yan etkisiz, thread-safe veri modelleri kur.
- **Stream'i saf tut:** Veri boru hattı içinde dış değişkenleri değiştirme; yeni veri üret ve `toList()` ile kapat.
- **Java 24/25 Gatherers'ı kucakla:** Sabit paketleme (`windowFixed`), kayan pencere (`windowSliding`) gibi akış problemlerini artık çirkin sayaç hileleri yerine standart kütüphaneyle çöz.
- **Kompozisyonla ölçeklen:** Küçük `Predicate` ve `UnaryOperator` parçalarını birleştirerek okunabilir ve kolayca test edilebilir iş kuralları oluştur.
- **I/O için `parallelStream()` kullanma:** Paylaşılan ortak havuzu boğma; eşzamanlı I/O'yu doğru araca (Virtual Threads) bırak.

---

## Pratik Görev

Bir e-ticaret uygulamasında elinde şu `record` var:

```java
public record OrderEvent(String orderId, String customerTier, BigDecimal amount, boolean cancelled) {}
```

**Görevin:**
1. Yalnızca **iptal edilmemiş (`!cancelled`)** ve tutarı **1.000 TL üzerinde** olan siparişleri seçen, birleştirilebilir (`Predicate.and(...)`) iki ayrı `Predicate<OrderEvent>` kuralı yaz.
2. Bu filtrelenmiş siparişleri `customerTier` değerine göre gruplayıp her segmentin toplam cirosunu `Map<String, BigDecimal>` olarak hesaplayan **saf (yan etkisiz)** bir Stream pipeline'ı oluştur.
3. Aynı filtrelenmiş akışı bu kez Java 24+ `Gatherers.windowFixed(25)` kullanarak 25'erli paketlere bölüp bir `BatchEventSender` portuna gönderen Spring `@Service` metodunu yaz.
4. **Düşünce Sorusu:** Bu serviste `OrderEvent` nesnesinin içine sonradan `List<String> tags` alanı eklenseydi, değişmezliği korumak için `record` tanımında neyi değiştirmen gerekirdi?

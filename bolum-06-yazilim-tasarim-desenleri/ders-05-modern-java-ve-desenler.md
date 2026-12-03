# Bölüm 6 — Ders 5: Modern Java'da Desenler: Hangileri Hâlâ Gerekli, Hangileri Tarih Oldu?

Ünlü bilgisayar bilimci Peter Norvig, 1996 yılında yaptığı o meşhur sunumda şöyle demişti: *"Tasarım desenlerinin çoğu, programlama dilindeki eksik özelliklerin etrafından dolaşmak için icat edilmiş yamalardır."*

1994'te Gang of Four kitabı yazıldığında Java daha doğmamıştı bile! Ne Lambda vardı, ne `Stream`, ne `record`, ne `sealed` sınıflar, ne de Spring IoC. O günlerde bir problemi çözmek için 6 sınıf ve 2 soyut hiyerarşi yazmak zorundaydın. Bugün yıl 2027: **Java 21–25 LTS** ve **Spring Boot 3.4+/4.0** çağındayız. Eski alışkanlıklarla hâlâ `AbstractVisitorImpl` yazmak, elinde akıllı telefon varken telgraf çekmeye çalışmaktır.

Bölüm 6'nın bu final dersinde, 23 klasik GoF desenini 2027 masasına yatırıyoruz: Hangileri dilin içine eriyip tarih oldu, hangileri şekil değiştirdi ve hangileri bugün bile mimarimizin temel taşı?

---

## 1. Tarih Olan (Dilin İçine Eriyen) Desenler

Modern Java'nın **Data-Oriented Programming (Veri Odaklı Programlama)** araçları, bazı klasik desenleri tamamen müzeye kaldırdı:

### Visitor Deseni -> `sealed` + Pattern Matching & Record Deconstruction
Eskiden bir nesne hiyerarşisine yeni operasyon eklemek için `accept(Visitor v)` ve `visit(ConcreteA a)` diye akıl almaz bir double-dispatch dansı yapardık. Java 21–25'te `sealed interface`, `record` ayrıştırma (deconstruction) ve kullanılmayan alanlar için `_` (unnamed pattern) bu işi tek bir `switch` ifadesine indirdi:

```java
public sealed interface BillingEvent permits UsageCharge, SubscriptionRenewal, RefundIssued {}

public record UsageCharge(String tenantId, int tokens, BigDecimal unitPrice) implements BillingEvent {}
public record SubscriptionRenewal(String tenantId, String plan, BigDecimal amount) implements BillingEvent {}
public record RefundIssued(String tenantId, BigDecimal amount, String reason) implements BillingEvent {}

public final class BillingCalculator {

    // Visitor sınıfı yok, accept() yok, cast yok, default yok!
    public static BigDecimal netImpact(BillingEvent event) {
        return switch (event) {
            case UsageCharge(_, int tokens, BigDecimal price) -> price.multiply(BigDecimal.valueOf(tokens));
            case SubscriptionRenewal(_, _, BigDecimal amount) -> amount;
            case RefundIssued(_, BigDecimal amount, _)        -> amount.negate();
        };
    }
}
```

### Template Method -> Lambda / Fonksiyonel Callback
Eskiden bir algoritmanın iskeletini kurup değişen adımı alt sınıflara bırakmak için `abstract class` yazar, `protected abstract void doWork()` diye override ederdik. Artık kalıtıma gerek yok; değişen adımı **Lambda** olarak geçiyoruz. Spring'in modern `TransactionTemplate`, `RestClient` ve `JdbcClient` API'lerinin tamamı Template Method'un fonksiyonel evrimidir:

```java
// Kalıtım yok! İşin değişen kısmını Lambda ile enjekte ediyoruz.
public Order createOrderInTx(TransactionTemplate tx, OrderRequest req) {
    return tx.execute(status -> {
        var order = Order.create(req);
        return orderRepository.save(order);
    });
}
```

Buna ek olarak **Iterator** deseni `for-each` ve `Stream` API'sine, klasik **Singleton** ise Ders 1'de gördüğümüz gibi Spring IoC Container'a çoktan teslim oldu.

---

## 2. Şekil Değiştiren (Evrimleşen) Desenler

Bazı desenler ölmedi ama artık kitaptaki UML diyagramlarına hiç benzemiyor:

- **Chain of Responsibility (Sorumluluk Zinciri):** Elle `nextHandler.handle()` yazmıyoruz; **Spring Security `SecurityFilterChain`**, HTTP filtreleri ve **Spring AI `Advisor` zinciri** (RAG, guardrails, loglama adımlarını birbirine bağlayan yapı) bu desenin 2027'deki canlı halidir.
- **Strategy ve State:** Ders 3'te gördüğümüz gibi, ağır sınıf hiyerarşileri yerine `@FunctionalInterface` Lambda'lar ve `sealed` durum makineleri kullanıyoruz.
- **Null Object:** Her sınıf için `EmptyCustomer` yazmak yerine dönüş tiplerinde `Optional<T>` ve Spring Boot 4.0 ile standartlaşan **JSpecify** (`@Nullable` / `@NullMarked`) null-güvenliği kullanıyoruz.
- **Flyweight:** Manuel nesne havuzu yazmak yerine JVM'in String deduplication'ı, değişmez `record`'lar ve Caffeine cache mekanizmalarına güveniyoruz.

> **Altın Kural:** Bir deseni "kitapta öyle yazıyor" diye değil, sadece dilin ve framework'ün sana sunmadığı bir esnekliğe gerçekten ihtiyacın olduğunda yaz. Dil sana `switch` ve Lambda verdiyse, Visitor ve Template Method'u rahat bırak.

---

## 3. 2027'de Hâlâ Kral Olan (ve Yeni Nesil) Desenler

Ders 1–4 boyunca gördüğümüz dört klasik desen 2027'de her zamankinden daha kritik:
1. **Adapter:** Dış API'leri, LLM sağlayıcılarını ve MCP araçlarını domain'den yalıtmak için.
2. **Facade:** Spring Modulith modüllerinin dış dünyaya açılan temiz kapısı olarak.
3. **Proxy (Spring AOP):** Transaction, güvenlik, cache ve OpenTelemetry observability için.
4. **Builder:** Çok parametreli, değişmez (immutable) konfigürasyon ve `record` inşası için.

Ancak 2027'de kıdemli bir Java mühendisinin alet çantasında klasik GoF'un yanına **dağıtık sistem ve eşzamanlılık desenleri** eklendi:
- **Circuit Breaker, Bulkhead & Retry (Resilience4j):** Dış servis yavaşladığında tüm sistemi çökertmemek için.
- **Transactional Outbox (Spring Modulith):** Veritabanı ile mesaj kuyruğu (Kafka/RabbitMQ) arasında veri kaybetmemek için.
- **Scoped Values & Structured Concurrency (Java 21–25):** Milyonlarca **Virtual Thread** üzerinde eski `ThreadLocal` bellek sızıntılarını önleyip güvenli bağlam (tenantId, traceId) taşımak için.

### 2027 Java & Spring Boot Desen Karnesi

| Klasik GoF Deseni | 2027 Durumu | Modern Java (21–25) & Spring Boot (3.4+/4.0) Karşılığı |
| :--- | :--- | :--- |
| **Visitor** | Tarih Oldu | `sealed interface` + `record` + Pattern Matching `switch` |
| **Template Method** | Tarih Oldu | Lambda / `Function` callback (`TransactionTemplate`, `JdbcClient`) |
| **Singleton** | Tarih Oldu | Spring `@Service` / `@Component` (stateless singleton scope) |
| **Iterator** | Dilin Parçası | `Iterable`, enhanced `for`, `Stream` API |
| **Chain of Responsibility** | Evrimleşti | Spring Security `SecurityFilterChain`, Spring AI `Advisor` |
| **Strategy / State** | Evrimleşti | `@FunctionalInterface` Lambda, Spring `Map<K, Bean>`, `sealed` State Machine |
| **Adapter / Facade / Proxy** | Hâlâ Kral | Hexagonal Ports & Adapters, Spring Modulith Facade, Spring AOP |
| **Builder** | Hâlâ Kral | `record` (compact constructor) + Fluent Builder (5+ parametre için) |

> **Mühendis Notu:** Eski `ThreadLocal` kullanarak kullanıcı/tenant bilgisi taşıyorsan, Java 21–25'teki Virtual Threads dünyasında başın belaya girebilir (bellek şişmesi ve sızıntı). Yeni projelerde bağlam (context) taşımak için Java'nın modern **`ScopedValue`** yapısını ve OpenTelemetry context propagation'ı tercih et.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Nostaljiyle Kod Yazmak:** 2008'de öğrendiği `AbstractBaseService` (Template Method) veya `NodeVisitor` alışkanlığını Java 25 projesine taşımak, kodu gereksiz yere uzatır ve yeni nesil geliştiricileri boğar.
2. **`Optional`'ı Her Yere Koymak:** `Optional<T>` sadece **metot dönüş tipi** içindir. Entity alanlarında (`private Optional<String> phone;`) veya metot parametrelerinde `Optional` kullanmak serileştirme sorunları ve gereksiz karmaşa yaratır.
3. **Pattern Matching'de `default` Tuzağı:** `sealed interface` üzerinde `switch` yazarken `default:` eklersen, derleyicinin "yeni alt tip ekledin ama burayı unuttun!" uyarısını kendi ellerinle susturmuş olursun.
4. **Desenleri Amaç Sanmak:** Ders 4'te gördüğümüz gibi, tasarım desenleri ortak bir iletişim dilidir (ubiquitous language), bir zorunluluk listesi değil. Önce basit ve okunaklı kod; sonra gerekirse desen.

---

## Özet ve Altın Kurallar

- **Dil büyüdükçe desen küçülür:** Java 21–25'in `record`, `sealed`, Pattern Matching ve Lambda özellikleri Visitor, Template Method ve Iterator gibi klasik desenleri gereksiz kıldı.
- **Çekirdek mimari desenler ölümsüzdür:** Adapter, Facade, Proxy ve Builder; Spring Boot 4.0 ve mikroservis/modulith çağında hâlâ her gün kullandığımız temel yapı taşlarıdır.
- **2027'nin gerçek savaş alanı dağıtık sistemlerdir:** GoF desenlerini bilmek başlangıçtır; farkı Resilience4j (Circuit Breaker), Transactional Outbox ve Structured Concurrency gibi modern bulut desenleri yaratır.
- **Ortak dil, gereksiz kod değil:** Bir arkadaşına *"Buraya Adapter koyalım"* dediğinde tek kelimede anlaşıyorsan, tasarım desenleri görevini başarıyla yerine getirmiştir.

---

## Pratik Görev

Eski bir Java 8 projesinden kalma şu iki parçayı 2027 Java 21–25 standartlarına yükselt:

1. **Visitor Temizliği:** `Document` arayüzü ve `PdfDocument`, `MarkdownDocument`, `HtmlDocument` alt sınıfları için yazılmış 5 dosyalık bir `DocumentExportVisitor` yapısını; tek bir `sealed interface Document` + 3 `record` ve exhaustive `switch` (record deconstruction kullanarak) ile yeniden tasarla.
2. **Template Method Temizliği:** Alt sınıfların `executeStep()` metodunu override etmesini bekleyen soyut bir `AbstractTimedTask` sınıfını kaldır; bunun yerine çalışma süresini **Micrometer `Timer`** ile ölçen ve işi `Supplier<T>` (Lambda) olarak alan tek bir yardımcı metoda dönüştür.
3. **Kısa Mimari Değerlendirme:** Kendi mevcut projendeki (veya son yazdığın servisteki) sınıflara bak ve *"Burada boşuna yazılmış bir GoF deseni var, modern Java ile yarı yarıya sadeleşir"* dediğin 1 somut örnek bul.

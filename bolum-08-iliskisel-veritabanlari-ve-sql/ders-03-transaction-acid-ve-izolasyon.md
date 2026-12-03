# Bölüm 8 — Ders 3: Transaction, ACID, İzolasyon Seviyeleri ve Spring @Transactional Tuzakları

Konser biletleri satışa çıktığı an son 1 bilet kalmıştır. Aynı milisaniyede iki kullanıcı "Satın Al" butonuna basar. İki istek de veritabanından `stock = 1` okur, ikisi de `1 > 0` kontrolünden geçer, ikisi de ödemeyi alır ve veritabanında stok `-1` olur. Müşteri hizmetleri pazartesi sabahına 500 öfkeli e-postayla uyanır.

Ders 1’de sağlam veri modellemeyi, Ders 2’de milisaniyelik indekslemeyi hallettik. Ancak işin içine **eşzamanlılık (concurrency)** girdiğinde en mükemmel şema ve en hızlı indeks bile sizi kurtarmaz. Veritabanında birden fazla iş parçacığı aynı satıra dokunduğunda devreye **Transaction**, **ACID** ve **İzolasyon Seviyeleri** girer — ve Java dünyasında bu gücün direksiyonundaki `@Transactional` anotasyonu, yanlış kullanıldığında sessizce felaket üreten en meşhur tuzaklarla doludur.

---

## ACID ve MVCC: Veritabanı Kaosu Nasıl Engeller?

Bir transaction, veritabanında **"ya hep ya hiç"** kuralıyla çalışan mantıksal bir iş birimidir. **ACID** akronimini ders kitabı ezberinden kurtarıp üretim gözüyle okuyalım:

- **Atomicity (Atomiklik):** Cüzdandan 100 TL düşüp karşı tarafa eklerken ortada elektrik kesilirse ikisi de geri alınır (`ROLLBACK`); yarım kalmış veri olmaz.
- **Consistency (Tutarlılık):** Transaction öncesi ve sonrası tüm `CHECK`, `UNIQUE` ve `FOREIGN KEY` kısıtları geçerliliğini korur.
- **Isolation (İzolasyon):** Aynı anda çalışan iki transaction birbirinin ara durumlarını görmez; ne kadar izole olacaklarını siz seçersiniz.
- **Durability (Kalıcılık):** `COMMIT` yanıtı döndüğü an veri diske (PostgreSQL’de WAL — Write-Ahead Log’a) güvenle yazılmıştır; sunucu çökse bile kaybolmaz.

PostgreSQL, yüksek eşzamanlılığı **MVCC (Multi-Version Concurrency Control)** ile sağlar. Bir satır güncellendiğinde eskisi anında silinmez, yeni bir sürümü oluşturulur. Bu sayede **okuyucular yazıcıları, yazıcılar da okuyucuları kilitlemez**. Ancak aynı satırı iki farklı transaction aynı anda güncellemeye kalktığında veya okuduğu veriye dayanarak karar verdiğinde izolasyon seviyesi belirleyici olur.

---

## İzolasyon Seviyeleri ve Eşzamanlılık Anomalileri

SQL standardı dört izolasyon seviyesi tanımlar. İzolasyon arttıkça veri güvenliği artar, ancak eşzamanlılık performansı ve yeniden deneme (retry) ihtiyacı da yükselir:

| İzolasyon Seviyesi | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew | PostgreSQL Notu |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Read Uncommitted** | Olabilir | Olabilir | Olabilir | Olabilir | PostgreSQL’de `Read Committed` gibi davranır |
| **Read Committed** | Engellenir | Olabilir | Olabilir | Olabilir | **Varsayılan seviye**; her SQL ifadesi taze snapshot görür |
| **Repeatable Read** | Engellenir | Engellenir | Engellenir* | Olabilir | *PostgreSQL Snapshot Isolation sayesinde Phantom da önlenir |
| **Serializable** | Engellenir | Engellenir | Engellenir | Engellenir | Tam koruma; çakışmada `SQLSTATE 40001` atar, retry gerekir |

> **Altın Kural:** Varsayılan `READ COMMITTED` seviyesi günlük CRUD işlemlerinin %90’ı için idealdir; ancak **stok düşme, bakiye transferi veya kota kontrolü** gibi "oku-kontrol et-güncelle" akışlarında tek başına **Lost Update** (kayıp güncelleme) hatasını önlemez. Bunun için ya iyimser kilitleme (**Optimistic Locking — `version` kolonu**) ya da kötümser kilitleme (**`SELECT ... FOR UPDATE`**) kullanmalısınız.

Stok veya bakiye düşerken en temiz iki yaklaşım:
1. **Atomik Koşullu Güncelleme (En Hızlı):** `UPDATE tickets SET stock = stock - 1 WHERE id = :id AND stock >= 1` — Dönen etkilenen satır sayısı `0` ise stok bitmiştir!
2. **Kötümser Kilit (Karmaşık Kurallar İçin):** `SELECT balance FROM wallets WHERE id = :id FOR UPDATE` — Satırı transaction bitene kadar kilitler. Arka plan iş kuyruklarında (Outbox/Job worker) ise `FOR UPDATE SKIP LOCKED` kullanarak bekleyen işçilerin birbirini kilitlemeden sıradaki işi kapmasını sağlarsınız.

---

## Spring `@Transactional`’ın 5 Ünlü Tuzağı

Spring Framework, `@Transactional` anotasyonunu arka planda bir **AOP Proxy** ile uygular. Bu sihir harika çalışır — ta ki şu 5 klasik tuzağa düşene kadar:

```text
  [Dış Çağıran] ---> [Spring AOP Proxy] ---> [OrderService.createOrder()]
                      (TX Başlar!)                    |
                                                      |  this.saveAudit() (SELF-INVOCATION!)
                                                      v
                                            [OrderService.saveAudit()]
                                            (Proxy ATLANDI! @Transactional YOK SAYILIR!)
```

1. **Self-Invocation (Kendi Kendini Çağırma):** Aynı sınıf içindeki bir metot, `this.baskaMetot()` diyerek `@Transactional` (veya `REQUIRES_NEW`) işaretli başka bir metodu çağırırsa Spring Proxy’si devreye girmez ve anotasyon sessizce çalışmaz. Çözüm: Metodu ayrı bir `@Service` bean’ine taşımak veya **`TransactionTemplate`** kullanmak.
2. **Checked Exception Rollback Tuzağı:** Spring varsayılan olarak yalnızca `RuntimeException` ve `Error` fırlatıldığında rollback yapar. Bir `IOException` veya özel bir checked exception fırlattığınızda transaction **commit olur**! Gerekiyorsa `@Transactional(rollbackFor = Exception.class)` yazın.
3. **Transaction İçinde Ağ (HTTP / AI API) Çağrısı:** 2027’de Java 21–25 **Virtual Threads** ile binlerce eşzamanlı isteği zahmetsizce karşılıyoruz. Ancak bir `@Transactional` metot içinde 2 saniye süren bir ödeme veya LLM API çağrısı yaparsanız, o 2 saniye boyunca bir **HikariCP veritabanı bağlantısını** rehin tutarsınız. 50 eşzamanlı istek geldiğinde 20 bağlantılık havuz anında tükenir ve tüm uygulama kilitlenir!
4. **Okuma Metotlarında `readOnly = true` Unutmak:** `@Transactional(readOnly = true)` tanımlamak Hibernate’in gereksiz dirty-checking bellek yükünü kapatır ve varsa okuma replikalarına (Read Replica) yönlendirmeyi mümkün kılar.
5. **İç İçe `Propagation.REQUIRES_NEW` ile Havuz Kilitlenmesi:** Dış transaction 1. bağlantıyı tutarken içte `REQUIRES_NEW` 2. bağlantıyı ister. Havuzda boş bağlantı kalmamışsa tüm thread’ler 2. bağlantıyı beklerken 1. bağlantıyı bırakmaz — klasik **Connection Pool Deadlock**!

İşte bu tuzaklardan arınmış, harici ödeme çağrısını transaction dışına alan ve veritabanı sınırını **`TransactionTemplate`** ile jilet gibi çizen modern Spring Boot 3.4+ / Java 21+ örneği:

```java
@Service
public class TicketPurchaseService {

    private final JdbcClient jdbcClient;
    private final PaymentGatewayClient paymentClient;
    private final TransactionTemplate txTemplate;

    public TicketPurchaseService(
            JdbcClient jdbcClient,
            PaymentGatewayClient paymentClient,
            TransactionTemplate txTemplate) {
        this.jdbcClient = jdbcClient;
        this.paymentClient = paymentClient;
        this.txTemplate = txTemplate;
    }

    public PurchaseReceipt buyTicket(long eventId, long userId, BigDecimal amount) {
        // 1. Kısa TX: Atomik stok rezervasyonu (HTTP çağrısı YOK, DB bağlantısı ~3ms tutulur)
        long reservationId = txTemplate.execute(status -> {
            int updated = jdbcClient.sql("""
                UPDATE events
                SET available_seats = available_seats - 1
                WHERE id = :eventId AND available_seats >= 1
                """)
                .param("eventId", eventId)
                .update();

            if (updated == 0) {
                throw new SoldOutException("Etkinlikte boş koltuk kalmadı: " + eventId);
            }

            return jdbcClient.sql("""
                INSERT INTO reservations (event_id, user_id, status)
                VALUES (:eventId, :userId, 'RESERVED')
                RETURNING id
                """)
                .param("eventId", eventId)
                .param("userId", userId)
                .query(Long.class)
                .single();
        });

        // 2. Transaction DIŞINDA harici ödeme API çağrısı (DB bağlantısı serbest!)
        PaymentResult payment = paymentClient.charge(userId, amount, reservationId);

        // 3. Kısa TX: Ödeme sonucuna göre rezervasyonu kesinleştir veya iade et
        return txTemplate.execute(status -> {
            if (payment.succeeded()) {
                jdbcClient.sql("UPDATE reservations SET status = 'CONFIRMED' WHERE id = :id")
                    .param("id", reservationId)
                    .update();
                return new PurchaseReceipt(reservationId, "CONFIRMED", payment.transactionRef());
            }

            jdbcClient.sql("UPDATE reservations SET status = 'CANCELLED' WHERE id = :id")
                .param("id", reservationId)
                .update();
            jdbcClient.sql("UPDATE events SET available_seats = available_seats + 1 WHERE id = :id")
                .param("id", eventId)
                .update();
            throw new PaymentFailedException("Ödeme reddedildi: " + payment.errorCode());
        });
    }
}
```

> **Mühendis Notu:** Uzun süren transaction’lar yalnızca HikariCP havuzunu değil, PostgreSQL’in kendisini de zehirler. Açık kalmış bir transaction (özellikle `idle in transaction`), PostgreSQL `VACUUM` sürecinin eski satır sürümlerini temizlemesini engeller ve tablo şişmesine (table bloat) yol açar. Üretimde mutlaka `idle_in_transaction_session_timeout = '15s'` ayarını aktif edin.

---

## Gerçek Hayatta Ne Zaman Patlar?

- **Tutarsız Kilit Sırasından Doğan Deadlock:** Transaction A önce 10 numaralı cüzdanı kilitleyip 20 numaralı cüzdanı beklerken, Transaction B önce 20’yi kilitleyip 10’u beklerse veritabanı **Deadlock** tespit eder ve birini öldürür. Altın çözüm basittir: Birden fazla satırı kilitlemeden önce ID’leri her zaman artan sıraya (`Math.min(fromId, toId)`, `Math.max(fromId, toId)`) dizin!
- **`spring.jpa.open-in-view=true` Sessiz Katili:** Spring Boot’ta varsayılan olarak açık gelen OSIV (Open Session in View), HTTP yanıtı JSON’a çevrilene kadar veritabanı oturumunu açık tutar. Üretimde `spring.jpa.open-in-view=false` yapmak en ucuz ve en etkili performans kazanımlarından biridir.
- **`SERIALIZABLE` Kullanıp Retry Yazmamak:** `Isolation.SERIALIZABLE` seçtiğinizde veritabanı çakışma anında `CannotAcquireLockException` / `40001` fırlatır. Bunu yakalayıp sınırlı sayıda (ör. Resilience4j veya Spring Retry ile) yeniden denemezseniz kullanıcılar rastgele 500 hataları görür.

---

## Özet ve Altın Kurallar

- **Transaction’ı kısa tut:** İçine asla HTTP, e-posta, dosya sistemi veya LLM çağrısı koyma; veritabanı bağlantısı değerli bir kaynaktır.
- **Kilit stratejini bilinçli seç:** Basit sayaçlarda atomik `UPDATE ... WHERE`, yüksek çakışmalı kritik akışlarda `FOR UPDATE` veya `@Version` kullan.
- **Deadlock’u sırayla önle:** Birden fazla satırı kilitlerken her zaman aynı deterministik sırada (örn. `ORDER BY id ASC`) kilitle.
- **`@Transactional` proxy kurallarını bil:** Self-invocation’dan kaçın, okuma metotlarına `readOnly = true` ekle, hassas sınırlar için `TransactionTemplate` tercih et.
- **OSIV’i kapat ve timeout koy:** `spring.jpa.open-in-view=false` ve PostgreSQL `idle_in_transaction_session_timeout` ayarlarını standart yap.

---

## Pratik Görev

İki kullanıcı cüzdanı (`wallets (id, user_id, balance, version)`) arasında para transferi yapan bir `WalletTransferService.transfer(long fromWalletId, long toWalletId, BigDecimal amount)` metodu yazıyorsunuz. Transfer öncesinde harici bir `FraudDetectionClient.check(fromWalletId, toWalletId, amount)` servisine HTTP isteği atılması gerekiyor.

1. Fraud kontrolünü veritabanı bağlantısını kilitlemeden **transaction dışında** çalıştırın.
2. Ardından `TransactionTemplate` içinde iki cüzdan satırını **deadlock oluşmayacak şekilde** (deterministik ID sırasıyla `SELECT ... FOR UPDATE` ile) kilitleyin, bakiye yeterliliğini kontrol edin ve transferi atomik olarak gerçekleştirip `wallet_ledger` tablosuna hareket kaydı ekleyin.
3. Aynı anda A → B ve B → A yönünde paralel 20 istek atan bir **Testcontainers** entegrasyon testi taslağı yazarak hem toplam bakiyenin korunduğunu hem de sıfır deadlock oluştuğunu nasıl doğrulayacağınızı gösterin.

# Bölüm 8 — Ders 2: İndeksleme Mimarisi: B-Tree, GIN, Composite Index ve EXPLAIN ANALYZE

Test ortamında 500 satırla şimşek gibi çalışan o masum `GET /api/orders` endpoint’i, canlıya çıktıktan üç ay sonra bir Pazartesi sabahı tüm sistemi kilitler. Monitörlerde CPU %100, connection pool tükenmiş, alarm kanalları yanıyor. Suçlu ne Java’nın çöp toplayıcısıdır ne de Kubernetes; suçlu, 12 milyon satırlık `orders` tablosunda her istekte baştan sona tam tablo taraması (`Seq Scan`) yapan o tek bir eksik indekstir.

Bir veritabanı indeksi, kalın bir teknik kitabın arkasındaki dizin gibidir. "Virtual Threads" kavramını ararken kitabın 1. sayfadan 900. sayfaya kadar her satırını okumazsınız; dizine bakar, doğrudan 412. sayfaya atlarsınız. Ders 1’de sağlam bir 3NF şema kurmayı ve ne zaman kontrollü denormalize edeceğimizi gördük. Şimdi o şemayı milisaniyeler içinde uçuracak indeksleme mimarisine ve sorgu planlarını okumaya geçiyoruz.

---

## İndeks Türleri: Her Soruna B-Tree Çekiciyle Vurmak

PostgreSQL’de `CREATE INDEX` yazdığınızda varsayılan olarak **B-Tree** oluşturulur ve işlerin %85’inde doğru seçimdir. Ancak 2027’de modern uygulamalar sadece düz metin ve sayı tutmuyor; JSONB belgeleri, tam metin aramalar, zaman serileri ve coğrafi verilerle çalışıyoruz. Yanlış indeks türü seçmek, çorbayı çatalla içmeye benzer.

| İndeks Türü | Ne Zaman Kullanılır? | Desteklediği Operatörler / Kullanım | Maliyet & Karakteristik |
| :--- | :--- | :--- | :--- |
| **B-Tree** | Varsayılan; benzersiz anahtarlar, sıralama, aralık sorguları | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `ORDER BY`, `LIKE 'abc%'` | Dengeli okuma/yazma; en çok yönlü indeks |
| **GIN** | JSONB, diziler (`TEXT[]`), tam metin arama (`tsvector`) | `@>`, `?`, `?&`, `@@` | Arama çok hızlı, yazma (INSERT/UPDATE) daha maliyetli |
| **BRIN** | Yüz milyonlarca satırlık kronolojik log ve olay tabloları | Zaman/ID sırasına göre eklenen büyük bloklarda aralık sorguları | Diskte B-Tree’nin %1’i kadar yer kaplar; sadece fiziksel sıralı veride etkili |
| **GiST** | Coğrafi veri (PostGIS), zaman aralıkları (`tstzrange`), benzerlik | Örtüşme (`&&`), kapsama, en yakın komşu (KNN) | Karmaşık geometrik ve aralık sorguları için ideal |
| **Hash** | Yalnızca tam eşitlik aramaları (ör. token/hash eşleşmesi) | Sadece `=` | Aralık veya sıralama desteklemez; niş kullanım |

B-Tree’nin iki gizli süper gücü daha vardır: **Partial Index** (kısmi indeks) ve **Covering Index** (`INCLUDE`). Örneğin milyonlarca siparişin yalnızca %2’si `'PENDING'` durumundaysa, tüm tabloyu değil sadece bekleyenleri indeksleyebilirsiniz:

```sql
-- Sadece aktif bekleyen siparişleri indeksler: 50 kat daha küçük ve hızlı!
CREATE INDEX idx_orders_pending_created
    ON orders (created_at DESC)
    WHERE status = 'PENDING';

-- Covering Index: Tabloya (heap) hiç gitmeden Index-Only Scan sağlar
CREATE INDEX idx_orders_customer_covering
    ON orders (customer_id, created_at DESC)
    INCLUDE (status, total_amount);
```

---

## Composite Index ve En Sol Önek (Leftmost Prefix) Kuralı

Birden fazla sütunu filtreleyen sorgular için her sütuna ayrı ayrı tekil indeks koymak, amatörlerin en sık düştüğü tuzaktır. Veritabanı çoğu zaman bu tekil indekslerden yalnızca birini seçer ya da maliyetli bir `BitmapAnd` yapar. Bunun yerine **Composite Index** (bileşik indeks) kurmalısınız — ancak sütun sırası hayati önem taşır.

Bir telefon rehberini düşünün: Önce **Soyad**, sonra **Ad** sırasına göre dizilmiştir. Soyadı "Yılmaz" olanları veya "Yılmaz, Ahmet"i anında bulursunuz; ama sadece adı "Ahmet" olanları bulmak için tüm rehberi taramanız gerekir. İşte **En Sol Önek (Leftmost Prefix)** kuralı tam olarak budur:

```text
INDEX: (tenant_id, status, created_at DESC)

  Sorgu Koşulu                                            İndeks Kullanımı
  -------------------------------------------------------------------------
  WHERE tenant_id = 7                                     [EVET] Tam etkili
  WHERE tenant_id = 7 AND status = 'PAID'                 [EVET] Tam etkili
  WHERE tenant_id = 7 AND status = 'PAID'
        AND created_at >= '2027-01-01'                    [EVET] Mükemmel!
  WHERE status = 'PAID' AND created_at >= '2027-01-01'    [HAYIR] En sol sütun yok!
  WHERE tenant_id = 7 AND created_at >= '2027-01-01'      [KISMI] tenant_id kullanılır,
                                                                  aradaki status atlanır
```

> **Altın Kural:** Composite Index tasarlarken **Eşitlik Önce, Aralık Sonra (Equality First, Range Last)** prensibini uygula. `=` ile filtrelenen sütunları sola, `>`, `<`, `BETWEEN` veya `ORDER BY` kullanılan sütunu en sağa yerleştir.

---

## EXPLAIN (ANALYZE, BUFFERS): Veritabanının Röntgenini Çekmek

Bir sorgunun neden yavaş olduğunu tahmin etmek fal bakmaktır. Gerçek mühendisler `EXPLAIN (ANALYZE, BUFFERS)` çalıştırır. `EXPLAIN` sadece tahmini planı verir; `ANALYZE` sorguyu gerçekten çalıştırır (dikkat: `UPDATE`/`DELETE` için mutlaka `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;` içinde çalıştırın!), `BUFFERS` ise diskten veya bellekten kaç sayfa okunduğunu gösterir.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, total_amount
FROM orders
WHERE customer_id = 4201
ORDER BY created_at DESC
LIMIT 20;
```

İyi indekslenmiş bir çıktıda görmek istediğiniz tablo şuna benzer:

```text
Limit  (cost=0.43..14.82 rows=20 width=28) (actual time=0.041..0.068 rows=20 loops=1)
  Buffers: shared hit=5
  ->  Index Only Scan using idx_orders_customer_covering on orders
        Index Cond: (customer_id = 4201)
        Heap Fetches: 0
        Buffers: shared hit=5
Planning Time: 0.145 ms
Execution Time: 0.089 ms
```

Bu çıktıda üç kritik sinyale odaklanın:
1. **Tarama Tipi:** `Index Only Scan` > `Index Scan` > `Bitmap Index Scan` > `Seq Scan`. Milyonluk tabloda `Seq Scan` görüyorsanız alarm zili çalar.
2. **Tahmin vs Gerçek (`rows`):** Planlayıcı `rows=10` tahmin edip `actual rows=150000` buluyorsa tablo istatistikleri bayatlamıştır (`ANALYZE orders;` gerekir).
3. **Buffers (`shared hit` / `read`):** `shared hit=5` demek yalnızca 5 bellek sayfası (40 KB) okunarak işin bittiği anlamına gelir. `shared read=45000` görüyorsanız disk I/O darboğazındasınız.

---

## Java & Spring Boot Tarafında İndeks Dostu Sorgular ve Keyset Pagination

Veritabanında harika bir indeks kursanız bile, uygulama tarafında klasik `OFFSET 50000 LIMIT 20` sayfalama yapıyorsanız PostgreSQL ilk 50.000 satırı bulup çöpe atmak zorunda kalır. Sayfa numarası büyüdükçe gecikme doğrusal olarak patlar.

Çözüm: **Keyset (Seek/Cursor) Pagination**. Bir önceki sayfanın son `(created_at, id)` çiftini imleç olarak geçirerek B-Tree indeksinin tam doğru noktasına O(log N) hızında atlarız. İşte Java 21–25 ve Spring Boot 3.4+ ile `JdbcClient` kullanarak yazılmış, sıfır `OFFSET` maliyetli modern bir repository:

```java
public record OrderSummary(long id, String status, BigDecimal totalAmount, Instant createdAt) {}

public record OrderCursor(Instant lastCreatedAt, long lastId) {}

@Repository
public class OrderReadRepository {

    private final JdbcClient jdbcClient;

    public OrderReadRepository(JdbcClient jdbcClient) {
        this.jdbcClient = jdbcClient;
    }

    public List<OrderSummary> findCustomerOrders(long customerId, OrderCursor cursor, int pageSize) {
        // Composite Index: (customer_id, created_at DESC, id DESC) INCLUDE (status, total_amount)
        if (cursor == null) {
            return jdbcClient.sql("""
                SELECT id, status, total_amount, created_at
                FROM orders
                WHERE customer_id = :customerId
                ORDER BY created_at DESC, id DESC
                LIMIT :limit
                """)
                .param("customerId", customerId)
                .param("limit", pageSize)
                .query(OrderSummary.class)
                .list();
        }

        // Row-value comparison ile indeks üzerinden doğrudan hedef noktaya atla
        return jdbcClient.sql("""
            SELECT id, status, total_amount, created_at
            FROM orders
            WHERE customer_id = :customerId
              AND (created_at, id) < (:lastCreatedAt, :lastId)
            ORDER BY created_at DESC, id DESC
            LIMIT :limit
            """)
            .param("customerId", customerId)
            .param("lastCreatedAt", OffsetDateTime.ofInstant(cursor.lastCreatedAt(), ZoneOffset.UTC))
            .param("lastId", cursor.lastId())
            .param("limit", pageSize)
            .query(OrderSummary.class)
            .list();
    }
}
```

> **Mühendis Notu:** 2027’de performans regresyonlarını canlıya çıkınca değil CI hattında yakalıyoruz. **Testcontainers** ile ayağa kalkan gerçek PostgreSQL üzerinde kritik sorgularınız için `EXPLAIN (FORMAT JSON)` çalıştırıp planın `Seq Scan` içermediğini doğrulayan entegrasyon testleri yazabilir, canlıda ise OpenTelemetry / Micrometer ile p95 üstü yavaş sorguları otomatik izleyebilirsiniz.

---

## Sık Yapılan Hatalar ve Tuzaklar

- **İndeksi Bozan (Non-SARGable) İfadeler:** İndeksli bir sütunu fonksiyona sarmak indeksi anında devre dışı bırakır. `WHERE EXTRACT(YEAR FROM created_at) = 2027` yerine `WHERE created_at >= '2027-01-01' AND created_at < '2028-01-01'` yazın. Büyük/küçük harf duyarsız arama gerekiyorsa `LOWER(email)` üzerine **Expression Index** (`CREATE INDEX ON users (LOWER(email))`) tanımlayın.
- **Başı Jokerli `LIKE` Aramaları:** `LIKE '%telefon%'` ifadesi standart B-Tree indeksini kullanamaz. Bu tip alt metin aramaları için PostgreSQL’in `pg_trgm` eklentisiyle birlikte **GIN trigram indeksi** kurmalısınız.
- **İndeks Enflasyonu (Over-Indexing):** "Ne olur ne olmaz her kolona indeks koyalım" yaklaşımı `INSERT` ve `UPDATE` performansını yere çakar, disk alanını şişirir ve PostgreSQL’in HOT (Heap-Only Tuple) optimizasyonunu engeller. `pg_stat_user_indexes` görünümünden `idx_scan = 0` olan kullanılmayan indeksleri düzenli olarak temizleyin.
- **Düşük Kardinaliteli Boolean B-Tree:** Milyonluk tabloda yarı yarıya `true/false` dağılan `is_active` sütununa düz B-Tree koymak neredeyse hiç işe yaramaz; bunun yerine nadiren görülen durumu (ör. `WHERE is_active = false`) hedefleyen **Partial Index** kullanın.

---

## Özet ve Altın Kurallar

- **Doğru araca doğru indeks:** Sıralama ve aralıklar için B-Tree, JSONB/dizi/metin için GIN, dev zaman serileri için BRIN seç.
- **Composite Index’te sıra her şeydir:** En sol önek kuralını unutma; eşitlik (`=`) sütunlarını sola, aralık (`<`, `>`, `ORDER BY`) sütununu sağa koy.
- **Tahmin etme, ölç:** `EXPLAIN (ANALYZE, BUFFERS)` çıktısında `Seq Scan`, yüksek `shared read` ve sapmış `rows` tahminlerini avla.
- **Derin sayfalarda `OFFSET` kullanma:** Keyset Pagination ile 1. sayfa da 10.000. sayfa da aynı milisaniyede dönsün.
- **Her indeksin yazma bedeli vardır:** Kullanılmayan indeksleri düzenli olarak denetle ve sil.

---

## Pratik Görev

Bir SaaS platformunda 5 milyon satırlık `audit_logs (id, tenant_id, user_id, action, payload JSONB, created_at)` tablonuz var. Şu üç sorgu üretimde yavaş çalışıyor:

1. Belirli bir `tenant_id` için son 30 günün `'LOGIN_FAILED'` olaylarını en yeniden eskiye sayfalayarak getiren sorgu.
2. `payload` JSONB kolonu içinde `{"risk_level": "HIGH"}` içeren kayıtları bulan sorgu.
3. Yalnızca `EXTRACT(MONTH FROM created_at) = 11` şeklinde yazılmış bir aylık rapor sorgusu.

Bu üç sorgu için en uygun indeks stratejisini (Composite, Partial, GIN) `CREATE INDEX` ifadeleriyle tasarlayın, 3. sorguyu SARGable hâle getirerek yeniden yazın ve 1. sorgu için Spring Boot `JdbcClient` ile Keyset Pagination uygulayın.

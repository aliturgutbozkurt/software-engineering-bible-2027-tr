# Bölüm 8 — Ders 1: Veri Modelleme, Normalizasyon ve Ne Zaman Denormalize Edilir?

Bir Cuma akşamı, tam bilgisayarını kapatıp çıkacakken Slack’te kırmızı alarm yanar: *"Müşteri teslimat adresini güncellediğinde, 2 yıl önce kesilmiş tüm faturalarındaki adresler de değişmiş!"* Başka bir projede ise tam tersi bir dram yaşanır: Ana sayfadaki tek bir ürün kartını göstermek için veritabanı 11 tabloyu `JOIN` ediyor, CPU %98’de çığlık atıyor ve p99 gecikme süresi kahve demleme süresini geçmiş durumda.

Bu iki felaketin ortak bir sebebi var: **kötü veri modelleme**. Kodunuzu iki haftada yeniden yazabilirsiniz, ama üretimde milyonlarca satır birikmiş kötü bir veritabanı şemasını düzeltmek, uçak havadayken kanat değiştirmeye benzer. 2027 dünyasında yapay zekâ ajanları saniyeler içinde CRUD servisi üretebiliyor; ancak bir sistemin beş yıl sonra ayakta kalıp kalmayacağını hâlâ veriyi nasıl modellediğiniz belirliyor.

Gelin, akademik slaytların tozunu silkeleyelim ve gerçek üretim sistemlerinde işe yarayan veri modelleme, normalizasyon ve kontrollü denormalizasyon sanatına bakalım.

---

## Veri Modellemenin Temeli: Gerçekliği Tablolara Sığdırmak

İyi bir veri modeli, iş alanının (domain) kurallarını sadece Java koduna değil, doğrudan veritabanının kemik yapısına işler. Uygulama katmanındaki doğrulamalar (validation) bir gün bir batch job, bir migration script’i veya aceleyle yazılmış bir admin aracı tarafından atlanabilir; ama veritabanı kısıtları (`NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY`) asla uyumaz.

2027’de yeni bir ilişkisel şema tasarlarken şu üç temel karar en başta netleşmelidir:

1. **Birincil Anahtar (Primary Key) Seçimi:** Tek bir PostgreSQL kümesinde `BIGINT GENERATED ALWAYS AS IDENTITY` hâlâ en hızlı ve en az yer kaplayan seçenektir. Dağıtık sistemlerde veya ID’lerin dış dünyaya tahmin edilemez şekilde açılması gerektiğinde rastgele `UUIDv4` yerine **zaman sıralı `UUIDv7`** kullanın. `UUIDv4` indekslerde rastgele sayfa bölünmelerine (page split) yol açarken, `UUIDv7` hem benzersizdir hem de B-Tree indeks dostudur.
2. **Veri Tiplerinde Disiplin:** Para tutarları için asla `FLOAT` veya `DOUBLE` kullanmayın; her zaman `NUMERIC(12, 2)` (veya kuruş cinsinden `BIGINT`) seçin. Tarih-saat alanlarında ise mutlaka zaman dilimi farkındalığı olan `TIMESTAMPTZ` kullanın.
3. **Varlık ve İlişki Sınırları:** Bir kavramın zaman içinde değişen hâli ile değişmez geçmiş kaydı birbirinden ayrılmalıdır. Aşağıdaki e-ticaret şeması bu ayrımı net biçimde gösterir:

```text
+------------------+       1:N       +------------------------+
|    customers     |---------------->|         orders         |
+------------------+                 +------------------------+
| id (PK)          |                 | id (PK)                |
| email (UNIQUE)   |                 | customer_id (FK)       |
| full_name        |                 | status                 |
| current_address  |                 | shipping_address_snap  | <-- Değişmez kopya!
+------------------+                 | total_amount           |
                                     | created_at             |
                                     +-----------+------------+
                                                 | 1:N
                                                 v
+------------------+       1:N       +------------------------+
|     products     |---------------->|      order_items       |
+------------------+                 +------------------------+
| id (PK)          |                 | id (PK)                |
| sku (UNIQUE)     |                 | order_id (FK)          |
| title            |                 | product_id (FK)        |
| current_price    |                 | unit_price_at_purchase | <-- Zamansal anlık görüntü
+------------------+                 | quantity               |
                                     +------------------------+
```

Dikkat edin: `shipping_address_snap` ve `unit_price_at_purchase` alanları bir "normalizasyon hatası" değil, iş kurallarının gereğidir. Ürünün fiyatı yarın zamlandığında dün verilen siparişin tutarı değişmemelidir.

---

## Normalizasyon: 1NF, 2NF, 3NF ve Nerede Durmalı?

Normalizasyonun amacı tek bir cümleyle özetlenir: **Her gerçeği yalnızca tek bir yerde saklamak.** Böylece güncelleme (update), ekleme (insert) ve silme (delete) anomalilerinin önüne geçersiniz. Bir müşterinin adını 500 farklı satırda güncellemek zorunda kalmazsınız.

| Normal Form | Temel Kural | Klasik İhlal Örneği | Temiz Çözüm |
| :--- | :--- | :--- | :--- |
| **1NF (Birinci)** | Her hücre atomik (tek) değer taşır; tekrarlayan gruplar yoktur. | `tags` sütununda `'java,spring,sql'` tutmak. | Ayrı bir `article_tags` ilişki tablosu açmak. |
| **2NF (İkinci)** | 1NF sağlanır + birleşik anahtarın yalnızca bir parçasına bağlı sütun olmaz. | `(order_id, product_id)` anahtarlı tabloda `product_name` tutmak. | `product_name` alanını `products` tablosuna taşımak. |
| **3NF (Üçüncü)** | 2NF sağlanır + anahtar olmayan bir sütun başka bir anahtar olmayan sütuna bağlı olmaz. | `employees` tablosunda hem `department_id` hem `department_budget` tutmak. | `department_budget` alanını `departments` tablosuna almak. |
| **BCNF** | Her belirleyici (determinant) bir aday anahtar olmalıdır. | Çakışan birleşik aday anahtarların karmaşık bağımlılıkları. | Çakışan bağımlılığı ayrı tabloya bölmek. |

PostgreSQL üzerinde temiz, 3NF uyumlu ve kısıtlarla güçlendirilmiş bir başlangıç şeması şöyle görünür:

```sql
CREATE TABLE products (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku           VARCHAR(64) NOT NULL UNIQUE,
    title         VARCHAR(200) NOT NULL,
    current_price NUMERIC(12, 2) NOT NULL CHECK (current_price >= 0),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE orders (
    id                    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id           BIGINT NOT NULL REFERENCES customers(id),
    status                VARCHAR(32) NOT NULL
                          CHECK (status IN ('PENDING', 'PAID', 'SHIPPED', 'CANCELLED')),
    shipping_address_snap TEXT NOT NULL,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_items (
    order_id               BIGINT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id             BIGINT NOT NULL REFERENCES products(id),
    quantity               INT NOT NULL CHECK (quantity > 0),
    unit_price_at_purchase NUMERIC(12, 2) NOT NULL CHECK (unit_price_at_purchase >= 0),
    PRIMARY KEY (order_id, product_id)
);
```

> **Altın Kural:** Varsayılan başlangıç noktanız her zaman **3NF** olmalıdır. "Acıyana kadar normalize et, çalışana kadar denormalize et" sözü 30 yıldır eskimeyen nadir yazılım atasözlerindendir. Önce veri bütünlüğünü garanti altına alın, sonra gerçek trafik ve ölçüm verisiyle optimize edin.

---

## Ne Zaman ve Nasıl Denormalize Edilir?

Normalizasyon yazma (write) işlemlerini temiz ve tutarlı kılar; ancak okuma (read) trafiği yazmanın 100 katına çıktığında işler değişebilir. Bir ürün listeleme sayfasında her saniye 5.000 istek geliyorsa ve her istek `reviews` tablosunda milyonlarca satırı sayıp `AVG(rating)` hesaplıyorsa, veritabanınız kısa sürede beyaz bayrak çeker.

Denormalizasyonu yalnızca şu üç durumdan biri **ölçülerek kanıtlandığında** devreye alın:

1. **Ağır Toplulaştırmalar (Aggregations):** Anlık `COUNT(*)`, `SUM()`, `AVG()` hesapları her istekte tekrar çalışıyorsa (`review_count`, `avg_rating`, `order_total`).
2. **Derin ve Sık `JOIN` Zincirleri:** Okuma ağırlıklı bir ekran her seferinde 6–8 tabloyu birleştirmek zorunda kalıyorsa.
3. **Analitik ve Raporlama Görünümleri:** Operasyonel (OLTP) tabloları kilitlemeden hızlı dashboard sunmak gerekiyorsa.

Modern PostgreSQL ve Spring Boot ekosisteminde denormalizasyonu kontrolsüzce kolon kopyalayarak değil, **kontrollü mekanizmalarla** yaparız:

- **Türetilmiş Kolonlar (`GENERATED ALWAYS AS ... STORED`):** Satır içi hesaplanan değerleri (örneğin `line_total = quantity * unit_price_at_purchase`) veritabanının otomatik güncel tutmasını sağlar.
- **Materialized View:** Karmaşık rapor sorgularının sonucunu diske yazar; `REFRESH MATERIALIZED VIEW CONCURRENTLY` ile okumaları kilitlemeden güncellenir.
- **CQRS / Okuma Modeli (Read Model):** Yazma tarafı saf 3NF kalırken, okuma tarafı için özel bir özet tablosu (ör. `product_catalog_view`) aynı transaction içinde veya asenkron bir olayla (Spring Modulith / Outbox) beslenir.

Spring Boot 3.4+ ve Java 21–25 ile bu denormalize okuma modelini `JdbcClient` ve `record` kullanarak ne kadar yalın yönetebileceğimize bakalım:

```java
public record ProductCardView(
    long productId,
    String title,
    BigDecimal currentPrice,
    int reviewCount,
    BigDecimal averageRating
) {}

@Repository
public class ProductCatalogReadRepository {

    private final JdbcClient jdbcClient;

    public ProductCatalogReadRepository(JdbcClient jdbcClient) {
        this.jdbcClient = jdbcClient;
    }

    // Denormalize edilmiş özet alanlar sayesinde sıfır JOIN, tek indeks taraması
    public List<ProductCardView> findTopRated(int limit, int offset) {
        String sql = """
            SELECT id AS product_id, title, current_price, review_count, average_rating
            FROM products
            WHERE review_count >= 10
            ORDER BY average_rating DESC, id ASC
            LIMIT :limit OFFSET :offset
            """;

        return jdbcClient.sql(sql)
            .param("limit", limit)
            .param("offset", offset)
            .query(ProductCardView.class)
            .list();
    }

    // Yeni yorum eklendiğinde aynı transaction içinde sayaçların atomik güncellenmesi
    @Transactional
    public void addReviewAndUpdateSummary(long productId, long userId, int rating, String comment) {
        jdbcClient.sql("""
            INSERT INTO product_reviews (product_id, user_id, rating, comment)
            VALUES (:productId, :userId, :rating, :comment)
            """)
            .param("productId", productId)
            .param("userId", userId)
            .param("rating", rating)
            .param("comment", comment)
            .update();

        jdbcClient.sql("""
            UPDATE products
            SET average_rating = ((average_rating * review_count) + :rating) / (review_count + 1),
                review_count   = review_count + 1
            WHERE id = :productId
            """)
            .param("rating", rating)
            .param("productId", productId)
            .update();
    }
}
```

> **Mühendis Notu:** Denormalize ettiğiniz her kolon, artık **senkron tutmakla yükümlü olduğunuz bir veri borcudur**. O alanı güncelleyen tüm kod yollarını (ekleme, güncelleme, silme) tek bir servis/transaction sınırına hapsetmezseniz, birkaç ay içinde `review_count = 42` yazan ama aslında 37 yorumu olan hayalet verilerle boğuşursunuz.

---

## Sık Yapılan Hatalar ve Tuzaklar

- **EAV (Entity-Attribute-Value) Tuzağı:** *"Her şey çok esnek olsun, `entity_id, attr_name, attr_value` şeklinde tek tablo yapalım"* fikri kağıt üzerinde cazip görünür ama gerçekte bir SQL kâbusudur. Tip güvenliği kaybolur, indeksler işe yaramaz ve basit bir filtreleme bile kendi kendine 5 `JOIN` gerektirir. Dinamik özelliklere gerçekten ihtiyacınız varsa (Ders 4’te derinlemesine göreceğimiz gibi) PostgreSQL `JSONB` kullanın.
- **Virgülle Ayrılmış Liste Saklamak:** Bir `VARCHAR` kolonuna `"12,45,89"` şeklinde ID listesi yazmak 1NF ihlalidir. Ne `FOREIGN KEY` koyabilirsiniz ne de düzgün indeksleyebilirsiniz; `LIKE '%,45,%'` yazmaya başladığınız an yanlış yoldasınız demektir.
- **Erken Denormalizasyon (Premature Denormalization):** Daha ortada ölçüm yokken, `EXPLAIN ANALYZE` çalıştırmadan (Ders 2’nin konusu!) *"JOIN yavaş olur"* şehir efsanesiyle tabloları şişirmek en yaygın mimari hatadır. Modern veritabanları doğru indekslenmiş 3–4 tablolu `JOIN`’leri milisaniyenin altında çözer.
- **Veri Modelini ORM’e Teslim Etmek:** `spring.jpa.hibernate.ddl-auto=update` ile şemayı Hibernate’in keyfine bırakmak, eksik kısıtlar ve yanlış tipler üretir. Şemayı önce SQL olarak düşünün ve sürüm kontrolü altında (Ders 5: Flyway/Liquibase) yönetin.

---

## Özet ve Altın Kurallar

- **Önce 3NF ile başla:** Veri bütünlüğü ve tek doğruluk kaynağı (Single Source of Truth) varsayılan hedeftir.
- **Zamansal gerçekleri ayır:** Fatura adresi veya satın alma anındaki ürün fiyatı gibi geçmişe ait değişmez verileri anlık görüntü (snapshot) olarak sakla.
- **Kısıtları veritabanına koy:** `NOT NULL`, `CHECK`, `UNIQUE` ve `FOREIGN KEY` olmadan veri kalitesi sadece bir temennidir.
- **Ölçmeden denormalize etme:** Denormalizasyon bir performans aracıdır, tasarım alışkanlığı değil. Uyguladığında senkronizasyon stratejisini (transaction, trigger, materialized view veya outbox) netleştir.
- **Doğru tipleri seç:** Para için `NUMERIC`, zaman için `TIMESTAMPTZ`, dağıtık anahtarlar için `UUIDv7` kullan.

---

## Pratik Görev

Bir çevrimiçi eğitim platformu (Udemy benzeri) için veritabanı şeması tasarlıyorsunuz. Platformda **Eğitmenler**, **Kurslar**, **Öğrenciler**, **Kayıtlar (Enrollments)** ve **Kurs Değerlendirmeleri (Reviews)** bulunuyor.

1. Bu beş varlığı **3NF** kurallarına tam uyumlu şekilde PostgreSQL `CREATE TABLE` ifadeleriyle modelleyin (uygun `CHECK`, `UNIQUE` ve `FOREIGN KEY` kısıtlarını ekleyin).
2. Kursun fiyatı sonradan değişse bile öğrencinin kayıt olurken ödediği tutarın bozulmamasını garanti altına alın.
3. Ana sayfadaki "Popüler Kurslar" listesi saniyede 2.000 istek alıyor ve her kursta **eğitmen adı**, **toplam öğrenci sayısı** ile **ortalama puanı** göstermeniz gerekiyor. Bu okuma trafiğini rahatlatmak için kontrollü bir denormalizasyon stratejisi seçin (özet kolonlar veya Materialized View) ve bu veriyi Spring Boot `JdbcClient` + Java `record` kullanarak çeken repository metodunu yazın.

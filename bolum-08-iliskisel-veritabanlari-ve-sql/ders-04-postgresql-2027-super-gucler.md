# Bölüm 8 — Ders 4: PostgreSQL 2027: JSONB, pgvector, Partitioning ve Süper Güçler

Bundan birkaç yıl önce 20 bin kullanıcılı bir SaaS girişiminin mimari şemasına baktığınızda gözleriniz kamaşırdı: İlişkisel veriler için PostgreSQL, dinamik ürün özellikleri için MongoDB, arama için Elasticsearch, yapay zekâ vektörleri için Pinecone, iş kuyruğu için RabbitMQ… Sonuç? FinOps faturası tavan yapmış, mühendisler yeni özellik geliştirmek yerine bu beş veritabanı arasındaki senkronizasyon hatalarını (dual-write bugs) ayıklamakla ömür tüketiyordu.

2027’de kıdemli mimarların mottosu çok net: **"Önce PostgreSQL’in yetmediğini kanıtla."** Modern PostgreSQL artık sadece klasik bir ilişkisel veritabanı değil; ACID garantisi altında esnek JSON dokümanları, yapay zekâ vektör aramaları, devasa zaman serisi bölümlemeleri ve yüksek hızlı iş kuyruklarını tek çatı altında çalıştıran İsviçre çakısıdır. Gelin bu süper güçleri ne zaman ve nasıl kullanacağımıza bakalım.

---

## JSONB: İlişkisel Disiplin ile Esnek Şemanın Evliliği

Ders 1’de EAV (Entity-Attribute-Value) anti-pattern’inin ne kadar yıkıcı olduğundan bahsetmiştik. Bir e-ticaret sitesinde tişörtün bedeni ve kumaşı, dizüstü bilgisayarın ise işlemcisi ve RAM’i vardır; her kategori için yeni sütun açamazsınız. İşte burada PostgreSQL’in ikili (binary) formatta saklanan **`JSONB`** veri tipi devreye girer.

Düz metin `JSON` tipinden farklı olarak `JSONB` ayrıştırılmış ikili formatta tutulur, tekrar eden anahtarları eler ve Ders 2’de gördüğümüz **GIN indekslerini** doğrudan destekler:

```sql
CREATE TABLE catalog_products (
    id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku        VARCHAR(64) NOT NULL UNIQUE,
    category   VARCHAR(64) NOT NULL,
    price      NUMERIC(12, 2) NOT NULL,
    attributes JSONB NOT NULL DEFAULT '{}'::jsonb
);

-- jsonb_path_ops: Standart GIN'den %40-60 daha küçük ve @> sorgularında çok daha hızlı!
CREATE INDEX idx_catalog_attrs_gin
    ON catalog_products USING GIN (attributes jsonb_path_ops);

-- Milisaniyeler içinde çalışan yapısal + dinamik hibrit sorgu:
SELECT id, sku, price
FROM catalog_products
WHERE category = 'LAPTOP'
  AND price <= 65000
  AND attributes @> '{"ram_gb": 32, "cpu_family": "M4"}';
```

Kritik denge şudur: `id`, `sku`, `category`, `price` ve yabancı anahtarlar (FK) her zaman **normal ilişkisel sütun** olarak kalır; yalnızca kategoriye göre değişen esnek özellikler `attributes JSONB` içine girer.

---

## `pgvector` ve Spring AI: Tek Transaction’da Hibrit Yapay Zekâ Araması

2027’de neredeyse her kurumsal uygulamada RAG (Retrieval-Augmented Generation) veya anlamsal arama var. Harici bir vektör veritabanı kullandığınızda en büyük baş ağrısı **yetki ve veri senkronizasyonudur**: Bir belge PostgreSQL’de silinir veya kullanıcının erişim yetkisi kaldırılır, ama vektör veritabanı 3 dakika geriden geldiği için yapay zekâ gizli belgeyi sızdırır.

**`pgvector`** eklentisiyle vektör embedding’leri doğrudan PostgreSQL tablolarında, Ders 3’te gördüğümüz ACID transaction sınırının içinde yaşar. HNSW (Hierarchical Navigable Small World) indeksiyle milyonlarca 1536 boyutlu vektörde milisaniyeler içinde kosinüs benzerliği (`<=>`) arayabilirsiniz:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE knowledge_chunks (
    id         UUID PRIMARY KEY,
    tenant_id  BIGINT NOT NULL,
    visibility VARCHAR(16) NOT NULL CHECK (visibility IN ('PUBLIC', 'INTERNAL')),
    content    TEXT NOT NULL,
    embedding  vector(1536) NOT NULL
);

-- Yüksek hızlı yaklaşık en yakın komşu (ANN) araması için HNSW indeksi
CREATE INDEX idx_knowledge_embedding_hnsw
    ON knowledge_chunks
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);
```

Java 21–25 ve **Spring Boot 3.4+ / Spring AI** ile bu yapıya entegre olmak şaşırtıcı derecede temizdir. `PgVectorStore` sayesinde hem kiracı (tenant) izolasyonunu hem anlamsal eşiği tek bir sorguda birleştirebilirsiniz:

```java
@Service
public class KnowledgeSearchService {

    private final VectorStore vectorStore;

    public KnowledgeSearchService(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    public List<KnowledgeHit> searchForTenant(long tenantId, String userQuery) {
        var filter = new FilterExpressionBuilder()
            .and(
                new FilterExpressionBuilder().eq("tenant_id", tenantId),
                new FilterExpressionBuilder().eq("visibility", "INTERNAL")
            )
            .build();

        SearchRequest request = SearchRequest.builder()
            .query(userQuery)
            .topK(5)
            .similarityThreshold(0.78)
            .filterExpression(filter)
            .build();

        return vectorStore.similaritySearch(request).stream()
            .map(doc -> new KnowledgeHit(
                doc.getId(),
                doc.getText(),
                doc.getScore() != null ? doc.getScore() : 0.0
            ))
            .toList();
    }

    public record KnowledgeHit(String id, String content, double similarity) {}
}
```

> **Altın Kural:** Vektör sayınız 50 milyonun altındaysa ve belge izinleri/metadata sık değişiyorsa ayrı bir vektör veritabanı kurmayın. `pgvector` + HNSW + ilişkisel `WHERE` filtrelemesi hem operasyonel maliyeti (FinOps) düşürür hem de yetki sızıntısı riskini sıfırlar.

---

## Declarative Partitioning: Yüz Milyonlarca Satırı Evcilleştirmek

Denetim kayıtları (`audit_logs`), IoT telemetrisi veya ödeme hareketleri gibi sürekli büyüyen tablolar 100 milyon satırı geçtiğinde indeksler RAM’e sığmaz, `VACUUM` süreçleri yavaşlar ve eski kayıtları `DELETE` ile silmek diski kilitler.

PostgreSQL’in **Declarative Partitioning** özelliği, tek bir mantıksal tabloyu arka planda tarih veya kiracı bazlı küçük fiziksel tablolara böler:

```text
                       [ audit_logs (Ana Tablo - Partitioned) ]
                                          |
           +------------------------------+------------------------------+
           v                              v                              v
  [ audit_logs_2027_01 ]         [ audit_logs_2027_02 ]         [ audit_logs_2027_03 ]
   (Ocak 2027 - 12M satır)        (Şubat 2027 - 14M satır)       (Mart 2027 - 15M satır)
                                                                       ^
   WHERE created_at >= '2027-03-01' ---> SADECE bu bölüm taranır! (Partition Pruning)
```

```sql
CREATE TABLE audit_logs (
    id         BIGINT GENERATED ALWAYS AS IDENTITY,
    tenant_id  BIGINT NOT NULL,
    action     VARCHAR(64) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (id, created_at) -- Partition anahtarı PK içinde olmalı!
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_logs_2027_03 PARTITION OF audit_logs
    FOR VALUES FROM ('2027-03-01 00:00:00+00') TO ('2027-04-01 00:00:00+00');
```

Partitioning’in en büyük gizli avantajı **veri saklama (retention)** yönetimidir. İki yıl önceki 50 milyon satırı `DELETE FROM audit_logs WHERE created_at < ...` ile silmek saatler sürer ve tabloyu şişirir; oysa `DROP TABLE audit_logs_2025_01;` milisaniyeler içinde diski anında boşaltır!

> **Mühendis Notu:** Bölümleri (partition) her ay elle oluşturmayı unutursanız ayın 1’inde gece 00:00’da tüm `INSERT`’ler patlar. Üretimde mutlaka **`pg_partman`** eklentisiyle otomatik bölüm oluşturma ve eski bölümleri arşivleme/silme düzeni kurun.

---

## PostgreSQL’in Diğer Süper Güçleri ve Sınırları

Her aracın bir sınırı vardır. İyi bir mimar PostgreSQL’in neyi çözdüğünü olduğu kadar, ne zaman ayrı bir sisteme geçilmesi gerektiğini de bilir:

| Süper Güç | PostgreSQL Aracı | Tipik Kullanım | Ne Zaman Ayrı Sistem Gerekir? |
| :--- | :--- | :--- | :--- |
| **Doküman Veritabanı** | `JSONB` + `GIN (jsonb_path_ops)` | Dinamik özellikler, webhook payload, ayarlar | Yatay sharding gerektiren TB’larca şemasız veri |
| **Vektör Arama (AI)** | `pgvector` (HNSW / halfvec) | RAG, anlamsal arama, öneri sistemleri | Yüz milyonlarca/milyarlarca vektör, ultra-düşük gecikme |
| **Tam Metin Arama** | `tsvector` + `GIN` + `pg_trgm` | Türkçe/çok dilli ürün, makale ve belge araması | Karmaşık fasetli (faceted) e-ticaret araması (OpenSearch) |
| **İş Kuyruğu / Outbox** | `FOR UPDATE SKIP LOCKED` | Transactional Outbox, güvenilir arka plan işleri | Saniyede 50.000+ mesaj ve uzun süreli event replay (Kafka) |
| **Zaman Serisi / Log** | `PARTITION BY RANGE` + `BRIN` | Audit log, fatura geçmişi, uygulama olayları | Petabayt ölçeğinde analitik OLAP (ClickHouse) |

---

## Sık Yapılan Hatalar ve Tuzaklar

- **"PostgreSQL İçinde MongoDB" Anti-Pattern’i:** Tüm varlığı tek bir `data JSONB` kolonuna gömmek tip güvenliğini, yabancı anahtarları ve istatistik doğruluğunu yok eder. `JSONB` sadece gerçekten değişken alt özellikler içindir.
- **Partition Anahtarını `WHERE` Koşulunda Unutmak:** `audit_logs` tablosunu `created_at` ile bölüp sadece `WHERE tenant_id = 42` sorgusu atarsanız PostgreSQL tüm 36 aylık bölümü tek tek tarar (Partition Pruning devreye girmez) ve performans tek tablodan bile kötüleşir.
- **`pgvector` İle Sıkı Filtre + HNSW Tuzağı:** Bir kiracının yalnızca 100 belgesi varken 10 milyonluk HNSW indeksinde arama yaparsanız, standart HNSW taraması erken durup eksik sonuç döndürebilir. `pgvector 0.8+` sürümlerinde `SET hnsw.iterative_scan = relaxed_order;` açmak veya yüksek kiracı sayısında `tenant_id` bazlı bölümleme yapmak bu sorunu çözer.
- **Aşırı Büyük Vektör Maliyeti:** Her metin parçası için 3072 boyutlu `float32` vektör saklamak RAM’i hızla tüketir. `halfvec` (16-bit float) veya ikili kuantizasyon (`bit`) kullanarak kaliteyi neredeyse hiç kaybetmeden bellek tüketimini %50–%90 azaltabilirsiniz.

---

## Özet ve Altın Kurallar

- **Yığını sade tut:** PostgreSQL ile `JSONB`, `pgvector`, tam metin arama ve kuyruk ihtiyacını tek ACID sınırında çözerek operasyonel yükü ve FinOps maliyetini azalt.
- **Hibrit modelle:** Sabit çekirdek alanları ilişkisel sütunlarda, değişken özellikleri `GIN (jsonb_path_ops)` indeksli `JSONB` içinde tut.
- **AI verisini izinlerden koparma:** `pgvector` + Spring AI kullanarak yetki filtreleriyle anlamsal aramayı tek tutarlı sorguda birleştir.
- **Büyük tabloları zamanla böl:** `PARTITION BY RANGE` ve `pg_partman` ile hem sorguları hızlandır hem de eski verileri `DROP TABLE` ile milisaniyede temizle.
- **Sınırları bil:** Gerçekten ölçeklendiğinde Kafka, OpenSearch veya ClickHouse’a geçişi veriyle kanıtlayarak yap.

---

## Pratik Görev

Çok kiracılı (multi-tenant) bir müşteri destek platformu için PostgreSQL şeması tasarlıyorsunuz. Sistemde:
1. Destek talepleri (`support_tickets`) aylık milyonlarca satır üretiyor ve 12 aydan eski taleplerin anında silinmesi gerekiyor.
2. Her kiracı destek taleplerine kendi özel alanlarını (ör. `"order_no"`, `"device_model"`) ekleyebiliyor ve bu alanlarda filtreleme yapıyor.
3. Destek temsilcilerine benzer geçmiş çözümleri önermek için her çözülen talebin `resolution_embedding` vektörü saklanıyor.

Bu gereksinimler için `PARTITION BY RANGE (created_at)`, `JSONB` (`jsonb_path_ops` GIN indeksi) ve `pgvector` (HNSW indeksi) kullanan PostgreSQL DDL’ini yazın; ardından Spring AI `VectorStore` veya `JdbcClient` kullanarak belirli bir kiracının son 6 ayındaki benzer çözülmüş talepleri getiren Java servis metodunu oluşturun.

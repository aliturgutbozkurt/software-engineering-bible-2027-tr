# Bölüm 9 — Ders 3: Arama Motorları ve Vektör Veritabanları: Full-Text + Hibrit Semantik Arama

Bir kullanıcı e-ticaret sitenin arama kutusuna şunu yazıyor: *"yağmurlu akşam koşusu için hafif, ayağı terletmeyen ayakkabı"*. Veritabanında `WHERE description LIKE '%yağmurlu akşam koşusu%'` çalıştırırsan koca bir **0 sonuç** döner — çünkü ürün açıklamasında "Gore-Tex nefes alan ultra-light trail runner" yazıyordur. Ertesi gün bu sorunu çözmek için hevesle saf vektör aramasına geçiyorsun; bu sefer de başka bir müşteri tam stok kodunu (`SKU-8842-XL`) arıyor ve vektör veritabanı ona "anlamsal olarak en yakın" 10 alakasız ürünü getiriyor!

İşte 2027'de arama mühendisliğinin temel gerçeği: **Kelime eşleştirme (Lexical / BM25) kördür, saf vektör araması (Semantic) ise detayları kaçırır.** Gerçek üretim kalitesinde arama —ister bir e-ticaret kataloğu olsun, ister bir **Spring AI RAG (Retrieval-Augmented Generation)** asistanı— ikisinin evliliğinden, yani **Hibrit Arama (Hybrid Search)** mimarisinden doğar.

---

## Neden Tek Başına Ne BM25 Ne de Vektör Yeterli?

Geleneksel arama motorları (OpenSearch, Elasticsearch, PostgreSQL `tsvector`) **Ters İndeks (Inverted Index)** ve **BM25** algoritmasıyla çalışır: kelimeyi köklere ayırır, sıklığını ölçer ve tam eşleşmeleri yıldırım hızında bulur. Vektör veritabanları (pgvector, Qdrant, Milvus) ise metni bir **Embedding Modeli** ile 768 veya 1536 boyutlu sayısal vektörlere çevirir ve **HNSW (Hierarchical Navigable Small World)** graf indeksleri üzerinden kosinüs benzerliği (cosine similarity) ile *"anlamca en yakın"* komşuları (ANN — Approximate Nearest Neighbor) bulur.

| Özellik | Full-Text (BM25 / Inverted Index) | Vektör Arama (Dense / HNSW) | Hibrit Arama (BM25 + Vektör + RRF) |
| :--- | :--- | :--- | :--- |
| **Güçlü Yanı** | Tam eşleşme, SKU, hata kodu, özel isimler | Eş anlamlılar, niyet anlama, çok dilli arama | Hem kesinlik (precision) hem anlam (recall) |
| **Zayıf Yanı** | Eş anlamlıları ve bağlamı anlamaz | Sayısal kodlar, nadir terimler, kesin filtreler | İki indeksin bakımı ve skor birleştirme ayarı |
| **Tipik Gecikme** | 5–20 ms | 10–40 ms | 20–60 ms (+ reranker ile ~120 ms) |
| **2027 Kullanımı** | Log arama, kesin katalog filtreleri | Görsel/ses benzerliği, öneri | **RAG, modern site içi arama, doküman keşfi** |

> **Altın Kural:** Bir arama sistemini asla sadece vektör benzerliğiyle canlıya alma. Kullanıcıların %30'u hâlâ tam ürün kodu, marka adı veya belirli bir hata mesajı arar; BM25 olmadan onları kaybedersin.

---

## Hibrit Arama Mimarisi: RRF ve Reranking Boru Hattı

İki farklı dünyadan gelen sonuçları nasıl birleştirirsin? BM25'in skoru `14.8` olabilirken, kosinüs benzerliği `0.83` döner; bu iki sayıyı doğrudan toplayamazsın. Çözüm, 2027'de standart haline gelen **RRF (Reciprocal Rank Fusion)** algoritmasıdır. RRF ham skorları değil, her iki listedeki **sıralamaları (rank)** birleştirir:

$$\text{RRF\_Score}(d) = \frac{1}{k + \text{rank}_{\text{BM25}}(d)} + \frac{1}{k + \text{rank}_{\text{Vector}}(d)}$$

Burada $k$ genellikle `60` seçilen bir yumuşatma sabitidir. Hem BM25'te hem vektörde üst sıralarda çıkan belge otomatik olarak zirveye fırlar. Ardından en iyi 20–30 adayı küçük ama keskin bir **Cross-Encoder Reranker** modelinden geçirip ilk 5 sonucu kullanıcıya (veya LLM'e) sunarsın:

```text
                       [Kullanıcı Sorgusu]
                                |
               +----------------+----------------+
               |                                 |
               v                                 v
    [Full-Text (BM25)]                 [Embedding Modeli]
    (Inverted Index)                             |
               |                                 v
               |                       [Vektör Arama (HNSW)]
               |                                 |
       Top 30 Aday                       Top 30 Aday
               |                                 |
               +----------------+----------------+
                                |
                                v
               [Reciprocal Rank Fusion (RRF)]
                                |
                         Top 15 Aday
                                |
                                v
                 [Cross-Encoder Reranker]  (Opsiyonel ama yüksek isabet)
                                |
                                v
                   [İlk 5 Sonuç / RAG Bağlamı]
```

---

## Spring AI ve PostgreSQL (pgvector) ile Hibrit Arama

Ders 1'de PostgreSQL'in kurumsal işlerin %80'ini tek başına çözdüğünü söylemiştik. 2027'de **PostgreSQL + `pgvector`** (HNSW indeksi + `halfvec` 16-bit kuantizasyon) sayesinde 10–20 milyon vektöre kadar ayrı bir vektör veritabanı kurmadan, tek bir ACID veritabanında hibrit arama yapabilirsin.

Önce PostgreSQL tarafında hem full-text (`tsvector`) hem vektör (`vector`) sütunlarımızı ve indekslerimizi kuralım:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE knowledge_chunks (
    id          UUID PRIMARY KEY,
    tenant_id   TEXT NOT NULL,
    content     TEXT NOT NULL,
    fts_doc     TSVECTOR GENERATED ALWAYS AS (to_tsvector('turkish', content)) STORED,
    embedding   HALFVEC(1536) NOT NULL -- 16-bit float: %50 daha az RAM, neredeyse sıfır kalite kaybı
);

CREATE INDEX idx_chunks_fts ON knowledge_chunks USING GIN (fts_doc);
CREATE INDEX idx_chunks_hnsw ON knowledge_chunks USING hnsw (embedding halfvec_cosine_ops)
    WITH (m = 16, ef_construction = 64);
```

Şimdi **Spring Boot 3.4+/4.0**, **Spring AI** (`EmbeddingModel`) ve modern **Java 21–25 LTS** (`JdbcClient` + `record`) ile RRF tabanlı hibrit aramayı tek bir temiz sorguda çalıştıralım:

```java
package com.bible.search.service;

import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Service;

import java.util.Arrays;
import java.util.List;

@Service
public class HybridSearchService {

    private final EmbeddingModel embeddingModel;
    private final JdbcClient jdbcClient;

    public HybridSearchService(EmbeddingModel embeddingModel, JdbcClient jdbcClient) {
        this.embeddingModel = embeddingModel;
        this.jdbcClient = jdbcClient;
    }

    public record SearchHit(String id, String content, double rrfScore) {}

    public List<SearchHit> search(String tenantId, String query, int limit) {
        // 1. Sorgu metnini Spring AI ile vektöre dönüştür
        float[] queryVector = embeddingModel.embed(query);
        String vectorLiteral = Arrays.toString(queryVector); // "[0.012, -0.045, ...]"

        // 2. Tek SQL içinde BM25 (ts_rank) + HNSW Vektör araması + RRF (k=60)
        String sql = """
                WITH semantic AS (
                    SELECT id, ROW_NUMBER() OVER (ORDER BY embedding <=> CAST(:vec AS halfvec)) AS rank_v
                    FROM knowledge_chunks
                    WHERE tenant_id = :tenantId
                    ORDER BY embedding <=> CAST(:vec AS halfvec)
                    LIMIT 30
                ),
                lexical AS (
                    SELECT id, ROW_NUMBER() OVER (ORDER BY ts_rank_cd(fts_doc, plainto_tsquery('turkish', :q)) DESC) AS rank_f
                    FROM knowledge_chunks
                    WHERE tenant_id = :tenantId
                      AND fts_doc @@ plainto_tsquery('turkish', :q)
                    ORDER BY ts_rank_cd(fts_doc, plainto_tsquery('turkish', :q)) DESC
                    LIMIT 30
                )
                SELECT k.id::text, k.content,
                       COALESCE(1.0 / (60 + s.rank_v), 0.0) + COALESCE(1.0 / (60 + l.rank_f), 0.0) AS rrf_score
                FROM knowledge_chunks k
                LEFT JOIN semantic s ON k.id = s.id
                LEFT JOIN lexical  l ON k.id = l.id
                WHERE s.id IS NOT NULL OR l.id IS NOT NULL
                ORDER BY rrf_score DESC
                LIMIT :limit
                """;

        return jdbcClient.sql(sql)
                .param("tenantId", tenantId)
                .param("vec", vectorLiteral)
                .param("q", query)
                .param("limit", limit)
                .query(SearchHit.class)
                .list();
    }
}
```

> **Mühendis Notu:** Sık tekrarlanan kullanıcı sorgularının embedding'lerini her seferinde LLM/Embedding API'sine göndermek hem gecikme hem **FinOps** israfıdır. Ders 2'de öğrendiğimiz gibi, sorgu metninin SHA-256 özetini anahtar yapıp embedding vektörünü **Valkey**'de önbelleklemek API maliyetini %40–%60 oranında düşürür.

---

## Ne Zaman PostgreSQL (`pgvector`), Ne Zaman Qdrant veya OpenSearch?

- **PostgreSQL + `pgvector`:** 10–20 milyon vektöre kadar, özellikle sıkı **multi-tenant filtreleme** (`WHERE tenant_id = ? AND permissions @> ?`) ve ACID tutarlılığı gerekiyorsa rakipsizdir. EU AI Act kapsamında bir doküman silindiğinde vektörünün de aynı transaction'da silinmesini garanti eder.
- **OpenSearch / Elasticsearch:** Çok dilli karmaşık analizörler, facet/agregasyon (fiyat aralığı, marka sayıları), yazım hatası toleransı (fuzzy matching) ve yüz milyonlarca doküman söz konusuysa doğal seçimdir.
- **Qdrant / Milvus / Weaviate:** Yüz milyonlarca/milyarlarca vektör, agresif bellek içi kuantizasyon (Binary/Scalar Quantization) ve çok düşük p99 gecikme gerektiren devasa AI/RAG platformlarında sahneye çıkar.

---

## Gerçek Hayatta Ne Zaman Patlar?

1. **Kötü Parçalama (Chunking) Stratejisi:** 50 sayfalık bir PDF'i körü körüne her 500 karakterde bir bölersen, bir tablonun başlığı bir chunk'ta, rakamları başka chunk'ta kalır. En iyi vektör veritabanı bile çöp chunk'tan altın çıkaramaz. Başlık hiyerarşisini koruyan semantik/yapısal chunking ve `%10–%15` örtüşme (overlap) kullan.
2. **Embedding Modeli Değişince Eski Vektörlerin Çöp Olması:** `text-embedding-v3` modelinden yeni bir modele geçtiğinde iki farklı modelin vektör uzayları birbiriyle **uyumsuzdur**. Vektör tablosunda mutlaka `embedding_model_version` tut ve mavi-yeşil (blue-green) yeniden indeksleme planı yap.
3. **Post-Filtering Tuzağı:** Önce tüm veritabanında en yakın 20 vektörü bulup, sonra *"bunlardan `tenant_id = 'acme'` olanları al"* dersen, elinde **0 sonuç** kalabilir! Mutlaka *pre-filtering* (veya pgvector'ün iterative index scan özelliği) kullan.
4. **HNSW RAM Patlaması:** 10 milyon adet 1536 boyutlu `float32` vektör, HNSW grafıyla birlikte 80 GB'ın üzerinde RAM tüketir. `halfvec` (16-bit) veya **Binary Quantization** kullanarak bellek faturanı 2x–16x arasında düşürebilirsin.

---

## Özet ve Altın Kurallar

- **Hibrit Arama standarttır:** BM25 kesinliği yakalar, vektör araması anlamı yakalar; **RRF** ikisini adil biçimde birleştirir.
- **Başlangıç noktan PostgreSQL + `pgvector` olsun:** Milyonlarca kayda kadar ayrı bir dağıtık arama kümesi yönetme yükünden kurtulur, ACID ve EU AI Act silme garantisini bedavaya alırsın.
- **Kuantizasyon ve önbellek FinOps dostudur:** `halfvec` ile RAM'den, Valkey embedding cache ile API maliyetinden tasarruf et.
- **Arama kalitesini ölç:** Göz kararı test etme; Recall@10 ve MRR (Mean Reciprocal Rank) metrikleriyle altın bir test veri seti (evaluation dataset) üzerinden değişiklikleri doğrula.

---

## Pratik Görev

Şirketinin teknik destek ekibi için Türkçe ve İngilizce karışık 50.000 adet teknik kılavuz ve hata kodu (ör. `ERR-AUTH-4012`) içeren bir **RAG bilgi bankası** kuruyorsun.

**Görevin:**
1. **Testcontainers** (`pgvector/pgvector:pg17`) üzerinde `knowledge_chunks` tablosunu `TSVECTOR` (GIN indeksi) ve `HALFVEC` (HNSW indeksi) ile oluştur.
2. Spring Boot 3.4+/4.0 ve **Spring AI** `EmbeddingModel` kullanarak yukarıdaki `HybridSearchService` sınıfını implemente et; ayrıca sık aranan sorguların embedding vektörlerini **Valkey**'de 1 saatliğine önbellekle.
3. İki kritik test senaryosu yaz:
   - Tam hata kodu araması (`"ERR-AUTH-4012"`) → BM25 sayesinde 1. sırada dönmeli.
   - Anlamsal arama (`"kullanıcı giriş yaparken oturum hemen düşüyor"`) → Vektör benzerliği sayesinde ilgili token süresi dokümanını ilk 3 içinde getirmeli.

# Bölüm 22 — Ders 1: Üretim Kalitesinde RAG Mimarisi: Chunking, Embedding, pgvector ve Reranking

Cuma öğleden sonra 40 satır kodla bir RAG (Retrieval-Augmented Generation) demosu yazmak dünyanın en keyifli işidir. Bir PDF yüklersiniz, metni 500 karakterlik parçalara bölersiniz, vektör veritabanına atarsınız ve LLM şirketinizin dokümanlarından şakır şakır cevap vermeye başlar. Pazartesi sabahı bunu prodüksiyona aldığınızda ise gerçek hayat kapıyı tekmeler: Bir müşteri *"2026 Q4 kurumsal iade politikasındaki `ERR-4092` istisnası nedir?"* diye sorar; sisteminiz ya 2023 tarihli taslak dokümandan alakasız bir paragraf getirir ya da PDF'in "İçindekiler" sayfasını okuyup kendinden emin bir şekilde halüsinasyon uydurur.

2027 itibarıyla sektörün acı tecrübeyle öğrendiği en net gerçek şudur: **RAG bir LLM problemi değildir; RAG bir bilgi erişimi (Information Retrieval) ve veri mühendisliği problemidir.** En pahalı frontier modeli bile önüne çöp bağlam koyarsanız zarifçe saçmalar. Bu derste "hafta sonu demosu" ile "üretim kalitesinde (production-grade) RAG" arasındaki uçurumu kapatacak dört ana taşı — Chunking, Embedding, PostgreSQL `pgvector` hibrit araması ve Reranking — modern Java ve Spring Boot ile inşa edeceğiz.

## Üretim RAG Hattının Anatomisi

Üretim ortamında çalışan bir RAG sistemi iki ayrı boru hattından oluşur: **Veri İşleme (Ingestion)** ve **Sorgulama (Retrieval)**. Naif mimariler sadece vektör benzerliğine (dense search) güvenir; oysa vektörler anlamı yakalamakta harika, tam eşleşmede (`SKU-9918`, hata kodları, kanun madde numaraları) ise şaşırtıcı derecede kördür. Bu yüzden 2027 standardı **Hibrit Arama + Reranking** yaklaşımıdır.

```text
[INGESTION PIPELINE]
Doküman (PDF/HTML/MD) ─▶ Yapısal Parse ─▶ Akıllı Chunking ─▶ Bağlam Zenginleştirme
                                                                     │
                       ┌─────────────────────────────────────────────┘
                       ▼
           [Embedding Modeli (MRL)] ──▶ PostgreSQL (pgvector halfvec + tsvector)

[RETRIEVAL PIPELINE]
Kullanıcı Sorusu ─▶ Query Rewrite ─┬─▶ Dense Search (pgvector HNSW, Top-40) ──┐
                                   └─▶ Sparse Search (BM25 / tsvector, Top-40)┼─▶ RRF Füzyonu
                                                                              │
                                                                              ▼
LLM Yanıtı + Kaynakça ◀─ Prompt Montajı ◀─ Top-5 Seçimi ◀─ Cross-Encoder Reranker
```

> **Altın Kural:** LLM'in yanıt kalitesinin üst sınırını modelin zekâsı değil, retrieval katmanının getirdiği en iyi 5 parçanın (Recall@5 ve Precision@5) kalitesi belirler. Önce aramayı düzeltin, prompt'a sonra dokunun.

## Chunking ve Embedding: Veriyi Doğru Doğrama Sanatı

Bir dokümanı körlemesine "her 500 token'da bir böl" diyerek doğramak, bir ansiklopediyi giyotinle ortadan ikiye kesmeye benzer. Tablonun başlığı bir chunk'ta, rakamları diğerinde kalır; *"Bu kural yukarıdaki istisnalar için geçerli değildir"* cümlesi hangi kuraldan bahsettiğini tamamen kaybeder.

Üretim sistemlerinde kullanım senaryosuna göre şu stratejilerden biri seçilir:

| Strateji | Nasıl Çalışır? | Güçlü Yönü | Zayıf Yönü / Risk |
| :--- | :--- | :--- | :--- |
| **Sabit Boyut + Overlap** | Her N token'da böl, %10-15 örtüşme bırak | Basit, öngörülebilir maliyet | Cümle, kod bloğu ve tabloları parçalar |
| **Yapısal (Structure-Aware)** | Markdown başlıkları, HTML etiketleri, paragraflara göre böl | Doküman hiyerarşisini korur | Çok uzun bölümlerde ikincil bölme gerekir |
| **Parent-Child (Small-to-Big)** | Küçük chunk'ı (200 token) indeksle, LLM'e üst paragrafı (1000 token) ver | Hem keskin arama hem zengin bağlam | İki seviyeli depolama şeması gerektirir |
| **Contextual Retrieval** | Her chunk'ın başına doküman/bölüm özeti (context header) ekle | İzole kalmış zamir ve referansları çözer | Ingestion aşamasında ekstra LLM maliyeti |

Embedding tarafında ise 2027'de iki kritik kuralımız var:
1. **Türkçe ve Çok Dilli Performans:** Sadece İngilizce ağırlıklı modeller Türkçe eklemeli yapıda (ör. *"iade"*, *"iadesinin"*, *"iadelerimiz"*) ciddi anlam kayması yaşar. Çok dilli benchmark'larda kanıtlanmış (`bge-m3`, `multilingual-e5-large` veya `text-embedding-3-large` gibi) modelleri tercih edin.
2. **Matryoshka Representation Learning (MRL):** Modern embedding modelleri vektörü önem sırasına göre kodlar. 3072 boyutlu bir vektörü ilk 1024 veya 1536 boyuta kırptığınızda doğruluktan %1'den az kaybedip bellek ve disk maliyetini yarı yarıya düşürebilirsiniz.

Spring AI kullanarak dokümanları yapısal olarak bölüp her parçaya bağlam başlığı ekleyen temiz bir `DocumentTransformer` yazalım:

```java
package com.bible.rag.ingestion;

import org.springframework.ai.document.Document;
import org.springframework.ai.document.DocumentTransformer;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;

@Component
public class ContextualChunkEnricher implements DocumentTransformer {

    private final TokenTextSplitter splitter = TokenTextSplitter.builder()
            .withChunkSize(350)
            .withMinChunkSizeChars(120)
            .withKeepSeparator(true)
            .build();

    @Override
    public List<Document> apply(List<Document> documents) {
        return splitter.apply(documents).stream()
                .map(this::prependContextHeader)
                .toList();
    }

    private Document prependContextHeader(Document chunk) {
        Map<String, Object> meta = chunk.getMetadata();
        String title = String.valueOf(meta.getOrDefault("doc_title", "Bilinmeyen Doküman"));
        String section = String.valueOf(meta.getOrDefault("section", "Genel"));
        String version = String.valueOf(meta.getOrDefault("doc_version", "v1"));

        String enrichedText = """
                [Doküman: %s | Bölüm: %s | Sürüm: %s]
                %s
                """.formatted(title, section, version, chunk.getText());

        return chunk.mutate().text(enrichedText).build();
    }
}
```

Bu ufak dokunuş bile *"Madde 4 uyarınca iptal edilemez"* gibi bağlamdan kopuk bir cümlenin hangi dokümana ve hangi sürüme ait olduğunu hem embedding modeline hem de LLM'e net biçimde öğretir.

## PostgreSQL + pgvector ile Hibrit Arama (Hybrid Search)

*"Hangi vektör veritabanını kuralım?"* sorusunun 2027'deki cevabı, yüz milyonlarca vektör ölçeğinde değilseniz çok sıkıcı ama bir o kadar da kurtarıcıdır: **Zaten prodüksiyonda çalışan PostgreSQL + `pgvector` eklentisi.**

Neden mi? Çünkü veriniz zaten Postgres'te. ACID işlemler, rol bazlı erişim kontrolü (Row-Level Security), backup/restore, gözlemlenebilirlik ve sıfır ekstra dağıtık sistem karmaşası bedavaya gelir. Üstelik `pgvector` 0.8+ ile gelen `halfvec` (16-bit float) tipi bellek tüketimini %50 azaltır ve HNSW indeks boyutunu RAM'de tutmayı dramatik biçimde kolaylaştırır.

Hem anlamsal (dense) hem de kelime bazlı (sparse — PostgreSQL `tsvector`) aramayı **Reciprocal Rank Fusion (RRF)** ile birleştiren üretim şemamız ve sorgumuz şöyle görünür:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE knowledge_chunks (
    id          UUID PRIMARY KEY,
    tenant_id   UUID NOT NULL,
    doc_id      UUID NOT NULL,
    content     TEXT NOT NULL,
    metadata    JSONB NOT NULL DEFAULT '{}'::jsonb,
    embedding   halfvec(1536) NOT NULL,
    fts_vector  tsvector GENERATED ALWAYS AS (to_tsvector('turkish', content)) STORED
);

-- HNSW indeksi (halfvec kosinüs mesafesi)
CREATE INDEX idx_chunks_embedding_hnsw
    ON knowledge_chunks USING hnsw (embedding halfvec_cosine_ops)
    WITH (m = 16, ef_construction = 128);

-- Türkçe tam metin arama (Full-Text Search) indeksi
CREATE INDEX idx_chunks_fts_gin ON knowledge_chunks USING gin (fts_vector);
CREATE INDEX idx_chunks_tenant ON knowledge_chunks (tenant_id);
```

Sorgu anında iki farklı dünyadan (kosinüs mesafesi ve `ts_rank_cd`) gelen skorları doğrudan toplayamazsınız; çünkü ölçekleri farklıdır. Bunun yerine RRF formülünü (`1 / (k + rank)`, genelde `k = 60`) kullanırız:

```sql
WITH semantic_search AS (
    SELECT id, content, metadata,
           ROW_NUMBER() OVER (ORDER BY embedding <=> :queryEmbedding::halfvec) AS rank
    FROM knowledge_chunks
    WHERE tenant_id = :tenantId
    ORDER BY embedding <=> :queryEmbedding::halfvec
    LIMIT 40
),
keyword_search AS (
    SELECT id, content, metadata,
           ROW_NUMBER() OVER (ORDER BY ts_rank_cd(fts_vector, websearch_to_tsquery('turkish', :query)) DESC) AS rank
    FROM knowledge_chunks
    WHERE tenant_id = :tenantId
      AND fts_vector @@ websearch_to_tsquery('turkish', :query)
    ORDER BY ts_rank_cd(fts_vector, websearch_to_tsquery('turkish', :query)) DESC
    LIMIT 40
)
SELECT COALESCE(s.id, k.id) AS id,
       COALESCE(s.content, k.content) AS content,
       COALESCE(s.metadata, k.metadata) AS metadata,
       (COALESCE(1.0 / (60 + s.rank), 0.0) + COALESCE(1.0 / (60 + k.rank), 0.0)) AS rrf_score
FROM semantic_search s
FULL OUTER JOIN keyword_search k ON s.id = k.id
ORDER BY rrf_score DESC
LIMIT 30;
```

> **Mühendis Notu:** HNSW indekslerinde `WHERE tenant_id = ?` gibi seçici filtreler kullandığınızda, klasik post-filtering yaklaşımı beklediğiniz 40 sonuç yerine 3 sonuç döndürebilir. `pgvector` 0.8+ ile gelen `SET LOCAL hnsw.iterative_scan = relaxed_order;` ayarını sorgu transaction'ında açarak eksik sonuç tuzağını kökünden çözün.

## Reranking ve Spring AI ile Uçtan Uca Retrieval Akışı

Embedding modelleri **Bi-Encoder** mimarisindedir: Sorguyu ve dokümanı birbirinden habersiz ayrı ayrı vektöre çevirirler. Bu çok hızlıdır ama incelikleri kaçırır. **Cross-Encoder Reranker** modelleri (ör. Cohere Rerank, Jina Reranker veya kendi sunucunuzda ONNX/TEI ile koşan `bge-reranker-v2-m3`) ise sorguyu ve aday dokümanı *aynı anda* okuyup aralarındaki gerçek alaka düzeyini puanlar.

Milyonlarca dokümanda Cross-Encoder çalıştırmak imkânsız derecede yavaştır; ancak hibrit aramadan gelen **Top-30 adayı Top-5'e indirmek** sadece 40–80 ms sürer ve yanıt doğruluğunu genellikle %15–25 yukarı fırlatır.

Spring Boot 3.4+/4.0 ve Spring AI ile Java 25 `record` yapısını kullanarak uçtan uca, kaynakça döndüren üretim servisimizi kuralım:

```java
package com.bible.rag.query;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.UUID;
import java.util.stream.Collectors;

@Service
public class ProductionRagService {

    private final HybridSearchRepository hybridSearch;
    private final RerankerClient reranker;
    private final ChatClient chatClient;

    public ProductionRagService(HybridSearchRepository hybridSearch,
                                RerankerClient reranker,
                                ChatClient.Builder chatClientBuilder) {
        this.hybridSearch = hybridSearch;
        this.reranker = reranker;
        this.chatClient = chatClientBuilder.build();
    }

    public RagAnswer ask(UUID tenantId, String userQuestion) {
        // 1. Hibrit arama: Dense + Sparse (RRF ile Top-30 aday)
        List<Document> candidates = hybridSearch.search(tenantId, userQuestion, 30);
        if (candidates.isEmpty()) {
            return new RagAnswer("Bu konuda bilgi tabanında doğrulanmış kayıt bulunamadı.", List.of());
        }

        // 2. Cross-Encoder Reranking: Top-30 -> En keskin Top-5
        List<Document> topContext = reranker.rerank(userQuestion, candidates, 5);

        String formattedContext = topContext.stream()
                .map(doc -> "[Kaynak:%s]\n%s".formatted(doc.getId(), doc.getText()))
                .collect(Collectors.joining("\n---\n"));

        // 3. Yapısal (Structured) LLM çıktısı — Virtual Threads üzerinde non-blocking dostu
        return chatClient.prompt()
                .system("""
                        Yalnızca sana verilen [Kaynak] bloklarına dayanarak Türkçe yanıt ver.
                        Bilgi kaynaklarda yoksa kesinlikle tahmin yürütme ve bunu açıkça belirt.
                        Her iddianın dayandığı kaynak ID'sini citations listesine ekle.
                        """)
                .user("""
                        Bağlam:
                        %s

                        Soru: %s
                        """.formatted(formattedContext, userQuestion))
                .call()
                .entity(RagAnswer.class);
    }

    public record RagAnswer(String answer, List<Citation> citations) {}
    public record Citation(String chunkId, String quote) {}
}
```

Burada Spring AI'ın `entity(RagAnswer.class)` yeteneği sayesinde LLM yanıtı doğrudan tip güvenli bir Java `record` nesnesine parse edilir. Üstelik Spring Boot'ta `spring.threads.virtual.enabled=true` aktif olduğunda, hibrit DB sorgusu + Reranker HTTP çağrısı + LLM çağrısı zinciri platform thread'lerini bloklamadan binlerce eşzamanlı isteği zahmetsizce taşır.

## Sık Yapılan Hatalar ve Tuzaklar

- **Embedding Uzayı Uyumsuzluğu:** Prodüksiyonda embedding modelini `v2`'den `v3`'e yükseltip eski vektörleri yeniden indekslemeden yeni sorguları `v3` ile aramak. İki farklı modelin vektör uzayı birbirine yabancıdır; sonuçlar tamamen rastgele döner. Her zaman `embedding_model_version` kolonu tutun ve blue-green yeniden indeksleme yapın.
- **"Lost in the Middle" Sendromu:** *"Modelin 200K context penceresi var, Top-50 chunk'ı basayım gitsin"* tuzağı. Araştırmalar ve prodüksiyon metrikleri modellerin bağlamın ortasına gömülmüş kritik detayları atladığını, maliyetin katlandığını ve gecikmenin fırladığını gösterir. Az, öz ve rerank edilmiş 4–6 chunk her zaman daha iyidir.
- **Yetki Sızıntısı (ACL İhlali):** Doküman erişim yetkilerini retrieval sorgusuna (`WHERE tenant_id = ? AND role = ANY(allowed_roles)`) dahil etmeyip sadece UI'da gizlemeye çalışmak. Bir stajyerin sorduğu soruya İK'nın gizli maaş skalası PDF'inden cevap üretilmesi en klasik kurumsal skandaldır.
- **PDF Tablolarını Düz Metne Ezmek:** Standart PDF parser'lar çok sütunlu tabloları satır satır ezerek anlamsız kelime çorbasına çevirir. Tablo yoğun dokümanları mutlaka Markdown tablolarına dönüştüren (layout-aware) parser'larla işleyin.

## Özet ve Altın Kurallar

- **RAG bir arama mühendisliği disiplinidir:** Retrieval katmanını ölçmeden (Recall@K, MRR, NDCG) prompt mühendisliğiyle vakit kaybetmeyin.
- **Hibrit arama varsayılan olmalıdır:** Anlamsal arama (pgvector) + kelime bazlı arama (`tsvector` / BM25) + RRF füzyonu, hem kavramsal soruları hem de tam kod/isim eşleşmelerini yakalar.
- **PostgreSQL + `pgvector` çoğu ekibin en iyi dostudur:** `halfvec`, HNSW iterative scan ve RLS yetenekleriyle ayrı bir vektör veritabanı işletme yükünden kurtulursunuz.
- **Reranking en yüksek ROI'li adımdır:** Geniş bir aday havuzu (Top-30/40) çekip Cross-Encoder ile Top-5'e süzmek halüsinasyonları dramatik biçimde azaltır.

## Pratik Görev

Testcontainers (`pgvector/pgvector:pg17`) ve Spring Boot kullanarak kendi mini hibrit arama laboratuvarınızı kurun:

1. İçinde hem kavramsal açıklamalar hem de spesifik hata kodları (ör. `PAY-5012`, `AUTH-8841`) barındıran 20 adet Türkçe teknik destek dokümanını `knowledge_chunks` tablosuna indeksleyin.
2. **Sadece Vektör Arama** ile **Hibrit Arama (Dense + `turkish` tsvector + RRF)** yöntemlerini aynı 10 test sorusu üzerinde çalıştıran bir `@SpringBootTest` entegrasyon testi yazın.
3. Her iki yöntemin **Top-3 isabet oranını (Recall@3)** konsola raporlayın ve özellikle hata kodu içeren sorulardaki farkı gözlemleyin. Bir sonraki derste bu bilgi erişim motorunu kendi kararlarını alıp araç kullanabilen **Otonom AI Ajanlarına** nasıl bağlayacağımızı göreceğiz.

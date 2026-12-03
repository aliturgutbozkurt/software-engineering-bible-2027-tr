# Bölüm 24 — Ders 4: Vaka Analizi 3: Sosyal Medya Akışı (Feed) ve Gerçek Zamanlı Öneri Motoru

Ekranda parmağını aşağı doğru kaydırıyorsun ve 180 milisaniye içinde karşına tam da 10 dakika önce merak ettiğin kahve demleme videosu, en yakın arkadaşının tatil fotoğrafı ve bir teknoloji haberi düşüyor. Kullanıcı bunu "sıradan bir liste" sanır; oysa perde arkasında yüz milyonlarca gönderi arasından **sana özel 20 içeriği milisaniyeler içinde seçen** dev bir dağıtık orkestra çalışmaktadır.

Ders 2'de grup sohbetlerinde fan-out'un tehlikesine değinmiş, Ders 3'te ise ödemede güçlü tutarlılık için ter dökmüştük. Bu derste bambaşka bir dünyadayız: **Okuma/yazma oranı 100:1'in üzerinde**, bir beğeni sayacının 3 saniye geç güncellenmesinin kimseyi üzmediği ama **80 milyon takipçili bir ünlünün tek bir fotoğraf paylaşmasıyla** sistemin eriyebileceği bir sosyal medya akışı ve gerçek zamanlı öneri motoru tasarlıyoruz.

## 1. Kapsam ve Kapasite: 1000:1 Okuma Ağırlıklı Bir Canavar

Gereksinimleri netleştirelim:
- **Fonksiyonel:** Gönderi paylaşma, takip edilenlerin ve keşfet/öneri içeriklerinin harmanlandığı kişiselleştirilmiş ana akış ("For You"), anlık etkileşim sinyalleri (beğeni, izleme süresi, kaydırma hızı).
- **Fonksiyonel Olmayan (NFR):**
  - `p99` akış yükleme süresi: **`< 250 ms`** (100 ms gecikme bile kullanıcı bağlılığını ciddi düşürür).
  - **Tutarlılık:** Nihai tutarlılık (Eventual Consistency). Bir gönderi 2–5 saniye içinde takipçilere düşse yeterlidir.
  - **Kapasite (Peçete Arkası):** 100 milyon DAU, kullanıcı başına günde 20 akış yenileme → `2 milyar okuma/gün` → ortalama `20.000 QPS`, tepe yükte **`100.000+ okuma QPS`**. Yeni gönderi yazma hızı ise ortalama `1.000 – 3.000 yazma QPS`.

## 2. Hibrit Fan-Out: Normal Kullanıcılar Push, Ünlüler Pull

Bir kullanıcı gönderi paylaştığında, bu gönderi takipçilerinin akışına nasıl ulaşır? Sektördeki üç temel yaklaşımı yan yana koyalım:

| Strateji | Nasıl Çalışır? | Okuma Hızı | Yazma Maliyeti | Ne Zaman Seçilir? |
| :--- | :--- | :--- | :--- | :--- |
| **Fan-out-on-Write (Push)** | Gönderi anında her takipçinin Redis feed listesine yazılır | Çok hızlı (`O(1)`, ~5 ms) | Takipçi sayısıyla doğrusal artar | < 50.000 takipçili normal kullanıcılar |
| **Fan-out-on-Read (Pull)** | Akış açıldığında takip edilenlerin son postları anlık birleştirilir | Yavaş ve pahalı (çoklu sorgu) | Çok düşük (`O(1)`) | Çok yüksek takipçili ünlüler |
| **Hibrit (Hybrid) Model** | Normal hesaplar Push, ünlüler (`>50K`) Pull ile okuma anında harmanlanır | Hızlı (`~20-40 ms`) | Dengeli ve öngörülebilir | **2027 Endüstri Standardı** |

80 milyon takipçili bir futbolcu "Maça hazırız!" yazdığında bunu 80 milyon Redis listesine kopyalamaya kalkarsan (saf Push), arka plan kuyrukların 40 dakika boyunca tıkanır ve sıradan kullanıcıların paylaşımları gecikir. Hibrit modelde ünlünün gönderisi sadece kendi `celebrity_outbox` önbelleğine yazılır; kullanıcı akışını açtığında kendi önceden hazırlanmış Redis listesindeki gönderiler, takip ettiği 3–5 ünlünün son gönderileriyle okuma anında birleştirilir.

> **Altın Kural:** İnaktif kullanıcılara (ör. son 30 gündür uygulamayı açmamış hesaplara) asla fan-out yapma! Aktif olmayan milyonlarca hesaba her gün Redis listesi doldurmak, bulut faturanı (FinOps) boş yere katlar.

## 3. Çok Aşamalı Öneri Hunisi (Multi-Stage Ranking Funnel)

2027'de hiçbir büyük sosyal medya platformu sadece kronolojik akış sunmaz. Peki 50 milyon aktif gönderinin her birini ağır bir derin öğrenme / LLM modeliyle 250 ms içinde skorlayabilir misin? **İmkânsız!** Çözüm, huniyi kademeli daraltan **Çok Aşamalı Sıralama (Multi-Stage Ranking)** mimarisidir:

```text
[50.000.000 Aktif Gönderi]
            |
            v
+-------------------------------------------------------------------+
| 1. Aday Üretimi (Candidate Generation) — Bütçe: ~40 ms            |
|    Paralel kaynaklar:                                             |
|    - In-Network (Takip edilenler: Redis Push + Ünlü Pull) -> 400  |
|    - Out-of-Network (pgvector / Qdrant ANN vektör arama)  -> 400  |
|    - Gerçek Zamanlı Trendler & Bölgesel Popüler           -> 200  |
+-------------------------------------------------------------------+
            | (~1.000 Aday)
            v
+-------------------------------------------------------------------+
| 2. Hafif Eleme (Pre-Filtering & Deduplication) — Bütçe: ~15 ms    |
|    - Daha önce görülenler (Bloom Filter / Redis Set) elenir       |
|    - Engellenen yazarlar, NSFW / politika ihlalleri çıkarılır     |
+-------------------------------------------------------------------+
            | (~300 Aday)
            v
+-------------------------------------------------------------------+
| 3. Ağır Sıralama (ML Ranking + Feature Store) — Bütçe: ~80 ms     |
|    - Kullanıcı + İçerik özellikleri (Redis/Feast Feature Store)   |
|    - P(tıklama), P(izleme_süresi), P(paylaşım) tahmini (gRPC)     |
+-------------------------------------------------------------------+
            | (~50 Aday)
            v
+-------------------------------------------------------------------+
| 4. Yeniden Sıralama (Re-ranking & Çeşitlilik) — Bütçe: ~15 ms     |
|    - Aynı yazardan üst üste max 1 post, sponsorlu yerleşim        |
+-------------------------------------------------------------------+
            |
            v
    [Sonuç: 20 Gönderi — Toplam p99 ~150-180 ms]
```

Gerçek zamanlılık burada devreye girer: Kullanıcı bir kedi videosunu 12 saniye izleyip beğendiğinde, bu olay Kafka → Flink/Kafka Streams hattından geçerek **2–3 saniye içinde** kullanıcının Redis'teki kısa dönem ilgi vektörünü (short-term embedding) günceller. Bir sonraki kaydırmada PostgreSQL `pgvector` (veya özel vektör veritabanı) bu güncel vektöre en yakın yeni adayları çeker!

## 4. Zaman Bütçeli Paralel Akış Motoru (Java 25 & Spring Boot 4.0)

Akış servisinde en büyük risk **kuyruk gecikmesidir (tail latency amplification)**: 4 aday kaynağından biri 1,5 saniye yavaşlarsa, tüm kullanıcının ekranı donar. Modern Java'da **Virtual Threads** ve sıkı **zaman bütçeleriyle (deadline-aware execution)** paralel aday toplama ve zarif düşüş (graceful degradation) şöyle kurulur:

```java
import io.micrometer.observation.annotation.Observed;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.util.Comparator;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.stream.Stream;

@Service
public class PersonalizedFeedOrchestrator {

    private final InNetworkCandidateSource inNetworkSource;
    private final VectorDiscoverySource pgVectorSource; // PostgreSQL pgvector ANN arama
    private final MlRankerClient mlRankerClient;
    private final ExecutorService vtExecutor = Executors.newVirtualThreadPerTaskExecutor();

    public PersonalizedFeedOrchestrator(
            InNetworkCandidateSource inNetworkSource,
            VectorDiscoverySource pgVectorSource,
            MlRankerClient mlRankerClient) {
        this.inNetworkSource = inNetworkSource;
        this.pgVectorSource = pgVectorSource;
        this.mlRankerClient = mlRankerClient;
    }

    public record FeedItem(long postId, String authorId, double score, boolean fromFallback) {}

    @Observed(name = "feed.generate")
    public List<FeedItem> generateFeed(String userId, int pageSize) {
        // 1. Aday kaynaklarını paralel çağır; her birine sıkı 50 ms bütçe tanı
        var inNetworkFuture = CompletableFuture
                .supplyAsync(() -> inNetworkSource.fetch(userId, 300), vtExecutor)
                .completeOnTimeout(List.of(), 50, TimeUnit.MILLISECONDS)
                .exceptionally(ex -> List.of());

        var vectorFuture = CompletableFuture
                .supplyAsync(() -> pgVectorSource.findSimilarPosts(userId, 300), vtExecutor)
                .completeOnTimeout(List.of(), 50, TimeUnit.MILLISECONDS)
                .exceptionally(ex -> List.of());

        List<CandidatePost> candidates = Stream.concat(
                        inNetworkFuture.join().stream(),
                        vectorFuture.join().stream())
                .distinct()
                .toList();

        // 2. ML Sıralayıcıya 85 ms bütçe tanı; gecikirse zarif düşüş (Graceful Degradation)
        List<FeedItem> ranked = CompletableFuture
                .supplyAsync(() -> mlRankerClient.scoreBatch(userId, candidates), vtExecutor)
                .completeOnTimeout(fallbackHeuristicRank(candidates), 85, TimeUnit.MILLISECONDS)
                .exceptionally(ex -> fallbackHeuristicRank(candidates))
                .join();

        // 3. Çeşitlilik kuralı (aynı yazardan peş peşe en fazla 1 gönderi) + sayfalama
        return diversifyAndLimit(ranked, pageSize);
    }

    private List<FeedItem> fallbackHeuristicRank(List<CandidatePost> candidates) {
        // ML servisi çöktüğünde boş ekran göstermek yerine tazelik + etkileşim skoruyla devam et
        return candidates.stream()
                .sorted(Comparator.comparingDouble(CandidatePost::freshnessEngagementScore).reversed())
                .map(c -> new FeedItem(c.postId(), c.authorId(), c.freshnessEngagementScore(), true))
                .toList();
    }

    private List<FeedItem> diversifyAndLimit(List<FeedItem> items, int limit) {
        // Yazar çeşitliliği kuralı uygulanır
        return items.stream().limit(limit).toList();
    }
}
```

> **Mühendis Notu:** Öneri motoru çöktüğünde kullanıcıya `500 Internal Server Error` göstermek büyük günahtır. ML sıralayıcı 85 ms içinde dönmezse, uygulama sessizce `fallbackHeuristicRank` (tazelik + beğeni oranı) yöntemine düşmeli ve `fromFallback=true` metriğini Micrometer'a basmalıdır. Kullanıcı akışını görür, nöbetçi mühendis (on-call) uyarısını alır.

## Gerçek Hayatta Ne Zaman Patlar?

- **Görülme Geçmişinin (Seen Posts) Belleği Yutması:** Bir kullanıcının 2 yılda gördüğü 500.000 post ID'sini Redis Set'te tutmak terabaytlarca RAM yer. *Çözüm:* Son 7 günlük ID'ler için kompakt **Roaring Bitmap** veya **Bloom Filter** kullan (küçük bir yanlış-pozitif oranı sosyal medyada kabul edilebilir).
- **Aynı Yazar / Aynı Konu Yankı Odası (Filter Bubble):** Sadece tıklama olasılığını (`CTR`) maksimize eden model, kullanıcıya üst üste 10 tane aynı tonda clickbait post gösterir ve kullanıcı uygulamayı kapatır. Son aşamadaki **Re-ranking** katmanı çeşitlilik ve keşif (%10–15 keşif kotası) zorlamalıdır.
- **Soğuk Başlangıç (Cold Start):** Yeni kayıt olmuş veya yeni paylaşılmış sıfır etkileşimli bir gönderi nasıl önerilir? Yeni kullanıcılar için bölge/dil bazlı popüler havuz + ilk 5 saniyedeki etkileşim sinyalleri; yeni gönderiler için ise küçük bir rastgele kullanıcı grubuna (%1 keşif havuzu) gösterip ilk etkileşim hızını ölçme (Exploration vs. Exploitation) kullanılır.
- **Sıcak Anahtar (Hot Key) Viral Gönderi:** Tek bir gönderi 1 dakikada 2 milyon kez okunduğunda o gönderinin bulunduğu tek Redis shard'ı kilitlenir. *Çözüm:* Uygulama içi kısa TTL'li yerel önbellek (Caffeine, 5–10 sn) + okuma kopyaları (read replicas).

## Özet ve Altın Kurallar

- **Hibrit Fan-Out ile Ünlüleri Ayır:** Normal kullanıcılar Push, yüksek takipçili hesaplar Pull; inaktif hesaplara asla yazma yapma.
- **Öneri Motorunu Huni Olarak Tasarla:** Aday üretimi (hızlı, geniş) → Eleme → Ağır ML sıralama → Çeşitlilik katmanı.
- **Zaman Bütçesi ve Zarif Düşüş (Graceful Degradation):** Bir alt servisin yavaşlaması tüm ana sayfayı kilitlememeli; her çağrının milisaniye bütçesi ve fallback'i olmalı.
- **Gerçek Zamanlı Sinyaller = Canlı Akış:** Kullanıcının son 30 saniyedeki etkileşimleri, 3 hafta önceki profilinden çok daha değerlidir.

## Pratik Görev

Yukarıdaki `PersonalizedFeedOrchestrator` sınıfındaki `diversifyAndLimit` metodunu gerçek bir üretim kuralıyla tamamla:

1. Aynı yazarın (`authorId`) akışta **peş peşe gelmesini engelleyen** ve ilk 20 gönderi içinde bir yazarın **en fazla 2 kez** yer almasına izin veren algoritmayı Java 25 ile yaz.
2. Kullanıcıların son 24 saatte gördüğü gönderileri tekrar göstermemek için Redis'te **kullanıcı başına 1.000 elemanlı** bir `Set` yerine **Bloom Filter** kullanırsan 100 milyon kullanıcıda yaklaşık ne kadar RAM tasarrufu yaparsın? Ders 1'deki peçete arkası hesabıyla karşılaştır.

Bölümün son dersinde 2027'nin en sıcak mimari meydan okumasına geliyoruz: **Vaka Analizi 4 — Çok Kiracılı (Multi-Tenant) SaaS ve AI İş Akışı Platformu**. Son kahvemizi alıp başlayalım!

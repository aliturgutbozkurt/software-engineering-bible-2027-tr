# Bölüm 9 — Ders 1: NoSQL Dünyası: Doküman, Anahtar-Değer, Geniş Sütun ve Graf Veritabanları

Bir Cuma akşamı, saat 17:45. E-ticaret platformunun ürün kataloğuna yeni bir kategori ekleniyor: "Akıllı Ev Sensörleri". Pazartesi sabahı ürün yöneticisi kapını çalıyor: *"Tişörtte beden ve renk vardı, sensörde Zigbee protokolü, pil ömrü, çalışma sıcaklığı aralığı ve IP67 sertifikası var. Bir de gelecek hafta kahve makineleri geliyor."* İlişkisel veritabanında ya 40 sütunu `NULL` dolu dev bir tablo yaratacaksın ya da yazılım mühendisliğinin karanlık mağarası olan **EAV (Entity-Attribute-Value)** desenine düşüp 7 tabloluk `JOIN` sorgularının altında ezileceksin.

İşte tam bu tür anlarda birileri masaya yumruğunu vurup *"NoSQL'e geçelim!"* der. Ama dur, kahveni yudumla ve nefes al. NoSQL, *"SQL'e hayır"* değil, **"Not Only SQL" (Sadece SQL Değil)** demektir. 2027 dünyasında NoSQL seçimi bir moda akımı değil; **erişim desenini (access pattern)**, **ölçeklenme modelini** ve **FinOps (bulut maliyetini)** dengeleyen soğukkanlı bir mühendislik kararıdır.

---

## 2027'de Polyglot Persistence: PostgreSQL Yetmez mi?

Dürüst olalım: 2027 itibarıyla PostgreSQL o kadar güçlendi ki, `JSONB` sütunları, `pgvector` uzantısı, partitioning ve `UNLOGGED` tablolarıyla kurumsal uygulamaların yaklaşık %80'ini tek başına sırtlayabiliyor. *"Önce Postgres kullan, yetmediğini kanıtla"* yaklaşımı hâlâ en sağlıklı başlangıç noktasıdır.

Peki kalan %20'de ne oluyor?
- Saniyede 250.000 IoT sensör verisi veya sohbet mesajı yazarken tek bir birincil (primary) düğümün yazma darboğazına takıldığında,
- 50 milyon kullanıcı arasında 5 adım derinliğinde dolandırıcılık halkalarını (fraud rings) 15 milisaniyede taraman gerektiğinde,
- Milisaniye altı (sub-millisecond) gecikmeyle küresel oturum ve hız sınırlama (rate limiting) yönettiğinde,

ilişkisel motoru zorlamak hem mimariyi hem de bulut faturanı eritir. **Polyglot Persistence** (çok dilli kalıcılık), her iş yüküne kendi doğal ortamını vermektir — ama her mikroservise farklı bir veritabanı koyup operasyon ekibini gece 03:00'te uyandırmadan!

> **Altın Kural:** İlk refleksin her zaman ilişkisel veritabanı olsun. NoSQL'e geçmek için ölçülebilir bir erişim deseni, yatay ölçeklenme veya gecikme gerekçen yoksa sadece ekstra operasyonel karmaşıklık satın almış olursun.

---

## Dört Büyük NoSQL Ailesi: Kimi Ne Zaman Sahaya Sürmeli?

NoSQL tek bir teknoloji değildir; birbirinden tamamen farklı veri yapılarına sahip dört ana aileden oluşur. Yanlış aileyi seçmek, çiviyi tornavidayla çakmaya benzer: çok terlersin ve duvarı delersin.

| Aile | Veri Modeli | En Güçlü Olduğu Yer | Zayıf Karnı | 2027 Öne Çıkan Motorlar |
| :--- | :--- | :--- | :--- | :--- |
| **Doküman (Document)** | JSON / BSON ağaçları | Polimorfik kataloglar, CMS, DDD Aggregate'leri | Çoklu doküman join'leri, sınırsız büyüyen diziler | MongoDB, FerretDB, Couchbase |
| **Anahtar-Değer (Key-Value)** | `key -> blob / struct` | Önbellek, oturum, rate limit, liderlik tablosu | Değer içi karmaşık sorgulama ve filtreleme | **Valkey**, Redis, Dragonfly |
| **Geniş Sütun (Wide-Column)** | Partition Key + Clustering Key | Yazma ağırlıklı zaman serisi, mesaj geçmişi, IoT | Ad-hoc (öngörülmemiş) sorgular ve join'ler | ScyllaDB, Apache Cassandra 5, DynamoDB |
| **Graf (Graph)** | Düğüm (Node) + Kenar (Edge) | Dolandırıcılık tespiti, ReBAC yetki ağı, öneri | Büyük toplu analitik (full-scan) agregasyonlar | Neo4j, Amazon Neptune, Memgraph |

Her ailenin ruhunu tek cümlede yakalayalım:

1. **Doküman Veritabanları:** Domain-Driven Design'daki *Aggregate Root* kavramının diskteki fiziksel halidir. Sipariş ve kalemlerini 4 tabloya bölüp tekrar birleştirmek yerine tek bir dokümanda tutarsın. Okuma tek I/O'dur.
2. **Anahtar-Değer Depoları:** Saf $O(1)$ hız makinesidir. Redis'in lisans değişikliği sonrasında Linux Foundation çatısı altındaki **Valkey**, 2027'de bulut ortamlarının varsayılan açık kaynak standardı haline geldi. (Ders 2'de Valkey/Redis ile önbelleklemenin tüm inceliklerine dalacağız.)
3. **Geniş Sütun (Wide-Column):** *"Önce tabloyu değil, sorgunu tasarla"* (Query-First Design) felsefesiyle yaşar. Veriyi `Partition Key` ile düğümlere dağıtır, `Clustering Key` ile diskte sıralı yazar. ScyllaDB'nin C++ tabanlı shard-per-core mimarisi ve Cassandra 5.0'ın SAI indeksleri sayesinde yazma ağırlıklı iş yüklerinde rakipsizdir.
4. **Graf Veritabanları:** İlişkisel veritabanlarında `JOIN` pahalı bir çalışma zamanı hesabıdır; graf veritabanlarında ise ilişki (edge) diske doğrudan işaretçi (pointer) olarak yazılır (**Index-Free Adjacency**). 1 milyon kayıtta da 1 milyar kayıtta da bir kullanıcının 4. derece bağlantılarını gezmek sabit maliyetlidir.

---

## Modern Java ve Spring Boot ile NoSQL Modelleme

Teori güzel ama kod görmeden rahat edemeyiz. Başta konuştuğumuz o polimorfik e-ticaret kataloğunu **Java 21–25 LTS** (`record` + `sealed interface`) ve **Spring Boot 3.4+/4.0** (Spring Data MongoDB) ile ne kadar temiz modellediğimize bakalım:

```java
package com.bible.catalog.domain;

import org.springframework.data.annotation.Id;
import org.springframework.data.annotation.Version;
import org.springframework.data.mongodb.core.index.CompoundIndex;
import org.springframework.data.mongodb.core.mapping.Document;
import java.math.BigDecimal;

@Document(collection = "products")
@CompoundIndex(name = "category_price_idx", def = "{'category': 1, 'price': 1}")
public record ProductDocument(
        @Id String id,
        String sku,
        String category,
        BigDecimal price,
        int schemaVersion,          // Şemasızlık mitine karşı zırhımız!
        ProductSpecs specs,         // Polimorfik gömülü doküman
        @Version Long version       // Optimistic locking
) {}

public sealed interface ProductSpecs permits ApparelSpecs, SmartSensorSpecs {}

public record ApparelSpecs(String size, String color, String fabric) implements ProductSpecs {}

public record SmartSensorSpecs(
        String protocol,
        int batteryLifeMonths,
        String ipRating
) implements ProductSpecs {}
```

Gördüğün gibi sıfır `NULL` sütun, sıfır EAV tablosu, %100 tip güvenliği! Java'nın `sealed interface` ve pattern matching gücüyle, doküman veritabanının esnekliğini derleme zamanı disipliniyle birleştirdik.

Şimdi bir de madalyonun diğer yüzüne, yani ilişkilerin başrolde olduğu **Neo4j + Spring Data Neo4j** tarafına bakalım. Aynı cihazı veya kartı paylaşan şüpheli hesap halkalarını yakalayan bir Cypher sorgusu, ilişkisel SQL'de rekürsif CTE kâbusuna dönerken graf dünyasında şiir gibidir:

```java
package com.bible.fraud.repository;

import org.springframework.data.neo4j.repository.Neo4jRepository;
import org.springframework.data.neo4j.repository.query.Query;
import java.util.List;

public interface AccountGraphRepository extends Neo4jRepository<AccountNode, String> {

    @Query("""
           MATCH (a:Account {id: $accountId})-[:USES_DEVICE|USES_CARD*1..4]-(suspect:Account)
           WHERE suspect.id <> a.id AND suspect.riskScore > 0.75
           RETURN DISTINCT suspect.id
           LIMIT 50
           """)
    List<String> findLinkedHighRiskAccounts(String accountId);
}
```

> **Mühendis Notu:** Java 21+ **Virtual Threads** kullanırken NoSQL sürücülerinin (MongoDB, Lettuce/Valkey, Cassandra, Neo4j) güncel ve `synchronized` pinning'den arındırılmış sürümlerini kullandığından emin ol. Ayrıca mock'larla kendini kandırma; **Testcontainers** ile gerçek MongoDB, Valkey veya Neo4j konteynerlerine karşı entegrasyon testi yazmadan canlıya çıkma.

---

## Mimari Karar Ağacı: Hangi Veritabanı?

Yeni bir servis tasarlarken beyaz tahtada şu karar akışını izlemek seni gereksiz tartışmalardan kurtarır:

```text
                        [Veri İhtiyacı Nedir?]
                                  |
         +------------------------+------------------------+
         |                        |                        |
   Güçlü ACID +              Çoklu/Derin              Yüksek Ölçek /
  Karmaşık Sorgular         İlişki Gezinimi           Özel Erişim Deseni
         |                        |                        |
         v                        v                        v
  [PostgreSQL]           [Graf: Neo4j / Neptune]    Erişim Deseni Ne?
  (JSONB dahil)                                            |
                                    +----------------------+----------------------+
                                    |                      |                      |
                             Sadece Anahtar         Bağımsız Agregat /      Aşırı Yazma /
                              (Sub-ms hız)          Esnek Doküman           Zaman Serisi
                                    |                      |                      |
                                    v                      v                      v
                             [Key-Value]              [Document]            [Wide-Column]
                           (Valkey / Redis)            (MongoDB)         (ScyllaDB / Cassandra)
```

---

## Gerçek Hayatta Ne Zaman Patlar?

NoSQL veritabanları yanlış kullanıldığında sessizce yavaşlamaz; genellikle en yoğun trafikte görkemli bir şekilde patlar. İşte en yaygın dört tuzak:

1. **MongoDB'yi İlişkisel Gibi Kullanmak (`$lookup` Cehennemi):** Veriyi 6 ayrı koleksiyona bölüp her istekte `$lookup` ile birleştiriyorsan, aslında kötü bir ilişkisel veritabanı simülasyonu yazmışsındır. Ya veriyi erişim desenine göre denormalize et ya da PostgreSQL'e dön.
2. **Sınırsız Büyüyen Diziler (Unbounded Arrays):** Bir kullanıcının tüm yorumlarını veya aktivite loglarını tek bir dokümandaki diziye gömmek. MongoDB'nin 16 MB doküman sınırına çarptığın gün, en sadık müşterinin profili açılmaz hale gelir.
3. **Wide-Column'da Hot Partition Tuzağı:** Cassandra veya DynamoDB'de partition key olarak `country = "TR"` ya da `date = "2027-06-15"` seçersen, tüm yazma trafiği kümedeki (cluster) tek bir düğüme yığılır. 100 düğümlük kümen olur ama 1 düğümün CPU'su %100'de yanar. Çözüm: yüksek kardinaliteli bileşik anahtarlar veya *bucketing* (`sensorId + yyyyMMdd`).
4. **Şemasızlık (Schemaless) Miti:** Veritabanının şema zorlamaması, verinin şeması olmadığı anlamına gelmez; şema artık **uygulama kodundadır**. Dokümanlarına `schemaVersion` alanı koymazsan, 1 yıl sonra üç farklı formatta kalmış veriyi ayıklamak için veri arkeolojisi yaparsın.

---

## Özet ve Altın Kurallar

- **Erişim deseni kraldır:** İlişkisel veritabanında önce *veriyi* (3NF), NoSQL'de önce *sorguyu* (access pattern) modellersin.
- **Her aile kendi işinde ustadır:** Esnek agregatlar için Doküman, milisaniye altı hız için Anahtar-Değer (Valkey), devasa yazma hacmi için Geniş Sütun, çok adımlı ilişkiler için Graf.
- **Şema sorumluluğu kodundadır:** Java `record` ve `sealed interface` ikilisiyle doküman modellerini tip güvenli tut, her dokümana `schemaVersion` ekle.
- **Polyglot Persistence ölçülü olmalıdır:** Gerçek bir performans veya FinOps kazancı yoksa yeni bir veritabanı motoru eklemek sadece bakım borcu üretir.

---

## Pratik Görev

Çok satıcılı bir e-ticaret platformunun mimarı sensin. Sistemde üç kritik alt alan var:
1. **Ürün Kataloğu:** 50 farklı kategori, her kategorinin tamamen farklı teknik özellikleri var; ağırlıklı okuma yapılıyor.
2. **Anlık Sepet ve Hız Sınırlama:** Saniyede 40.000 istek, 5 ms altı yanıt süresi gerekiyor.
3. **Satıcı-Alıcı Dolandırıcılık Ağı:** Aynı IBAN, adres veya cihaz parmak izini paylaşan 3–4 adım uzaklıktaki sahte hesapları yakalamak gerekiyor.

**Görevin:**
1. Bu üç alt alan için hangi veritabanı ailelerini seçeceğini gerekçeleriyle (erişim deseni ve ölçeklenme açısından) eşleştir.
2. **Ürün Kataloğu** için Java 21+ `record` ve `sealed interface` kullanarak en az 3 farklı ürün tipini destekleyen bir Spring Data MongoDB doküman modeli yaz. Dokümana `schemaVersion` ve `@CompoundIndex` ekle.
3. **Testcontainers** (`MongoDBContainer`) ile en az iki farklı ürün tipini kaydedip kategori + fiyat aralığına göre sorgulayan bir Spring Boot `@DataMongoTest` entegrasyon testi yaz.

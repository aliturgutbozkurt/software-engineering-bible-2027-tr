# Bölüm 9 — Ders 4: Veri Ambarı, Lakehouse ve Modern Analitik Mimariler (OLTP vs. OLAP)

Pazartesi sabahı saat 09:12. Ödeme servisi aniden yanıt vermeyi bırakıyor, müşteriler sepette donup kalıyor. Panikle veritabanı izleme ekranını açıyorsun ve canlı PostgreSQL'in disk I/O'sunun %100'de çığlık attığını görüyorsun. Suçlu ne bir DDoS saldırısı ne de bozuk bir deploy: Finans ekibinden bir analist, canlı veritabanında son 3 yılın 400 milyon siparişini `JOIN` + `GROUP BY` ile tarayan bir *"Haftalık Ciro Raporu"* çalıştırmış!

Bu sahne, yazılım mühendisliğinin en eski ama hâlâ en sık yaşanan kazasıdır: **OLTP (Online Transaction Processing)** ile **OLAP (Online Analytical Processing)** iş yüklerini aynı motora yüklemek. Ders 1 ve 2'de operasyonel hızı nasıl uçuracağımızı gördük; şimdi veriyi canlı sistemi boğmadan nasıl altın değerinde analitik içgörülere dönüştüreceğimize bakalım.

---

## OLTP vs. OLAP: Satırlar ve Sütunların Savaşı

OLTP ve OLAP sadece "iki farklı kullanım şekli" değil; diskteki **fiziksel veri yerleşimi** bakımından birbirinin tam zıttıdır.

- **OLTP (Satır Tabanlı / Row-Oriented):** Bir kullanıcının siparişini tek hamlede yazmak veya ID ile okumak için tasarlanmıştır. Bir satırın tüm sütunları diskte yan yana durur.
- **OLAP (Sütun Tabanlı / Columnar — Apache Parquet):** *"Son 2 yılda İstanbul'daki toplam satış tutarı nedir?"* sorusunda 50 sütunun 48'ine ihtiyacın yoktur. Sütun tabanlı depolamada `city` ve `amount` sütunları ayrı ayrı ve sıkıştırılmış bloklar halinde durur; motor sadece o iki sütunu okuyup diğer %96'yı tamamen atlar. Üstelik aynı tipteki veriler yan yana olduğu için sıkıştırma oranı **5x–15x**'e çıkar!

| Özellik | OLTP (Operasyonel) | Klasik Veri Ambarı (DWH) | Modern Lakehouse (2027 Standardı) |
| :--- | :--- | :--- | :--- |
| **Fiziksel Format** | Satır tabanlı (B-Tree / LSM) | Sütun tabanlı (Proprietary) | Açık Sütun Tabanlı (**Parquet + Iceberg**) |
| **Tipik İş Yükü** | Saniyede binlerce kısa `INSERT`/`UPDATE` | Büyük `GROUP BY`, BI raporları | BI + Gerçek Zamanlı Analitik + AI/ML |
| **Depolama / Hesaplama** | Genellikle birleşik | Ayrışmış ama satıcıya bağımlı | Tamamen ayrışmış (S3/GCS + istediğin motor) |
| **2027 Öne Çıkanlar** | PostgreSQL, MySQL, ScyllaDB | Snowflake, BigQuery | **Apache Iceberg** + ClickHouse / DuckDB / Trino |

> **Altın Kural:** Canlı OLTP veritabanında asla ad-hoc analitik sorgu çalıştırma. En kötü ihtimalle ayrılmış bir *Read Replica* kullan; ama gerçek ölçekte OLTP verisini **CDC (Change Data Capture)** ile sütun tabanlı analitik katmana akıt.

---

## 2027'nin Kazananı: Açık Lakehouse ve Apache Iceberg

Eskiden iki ayrı dünya vardı: Ucuz ama kaotik **Data Lake** (S3'e atılmış binlerce JSON/CSV — kısa sürede *Data Swamp / Veri Bataklığı* olurdu) ve pahalı ama düzenli **Data Warehouse**. 2027'de bu savaş bitti ve kazanan belli: **Açık Lakehouse (Open Lakehouse)**.

Bu devrimin kalbinde **Apache Iceberg** yatıyor. Iceberg, ucuz nesne depolama (S3, GCS, MinIO) üzerindeki Parquet dosyalarına **ACID transaction**, **Time Travel** (verinin geçen Salı saat 14:00'teki halini sorgulama) ve **Schema Evolution** yetenekleri kazandırır. En güzel yanı? Satıcı kilidi (vendor lock-in) sıfırdır: Aynı Iceberg tablosunu bugün **Trino** ile, yarın **ClickHouse** ile, lokal makinede ise tek bir binary olan **DuckDB** ile okuyabilirsin.

Modern bir analitik veri akışı **Madalyon Mimarisi (Medallion Architecture)** ile üç katmanda temizlenir:

```text
  [Spring Boot Servisleri]
            | (ACID Commit)
            v
     [PostgreSQL (OLTP)]
            |
            |  Debezium CDC / Kafka (Sıfır OLTP sorgu yükü!)
            v
  +---------------------------------------------------------------+
  |              OPEN LAKEHOUSE (S3 / GCS + Apache Iceberg)       |
  |                                                               |
  |   [BRONZE]             [SILVER]              [GOLD]           |
  |   Ham CDC olayları --> Temiz, tekilleşmiş --> İş metrikleri   |
  |   (Değiştirilmez)      PII maskeli tablolar   (Günlük ciro)   |
  +---------------------------------------------------------------+
                                                     |
                    +--------------------------------+------------------------+
                    |                                |                        |
                    v                                v                        v
             [ClickHouse]                        [DuckDB]             [Spring AI / ML]
        (Müşteriye dönük canlı            (Hızlı embedded OLAP         (Model eğitimi &
         dashboard, <100 ms)               & geliştirici analizi)       özellik deposu)
```

---

## Spring Boot'tan Modern Analitiğe: Gerçek Zamanlı OLAP Entegrasyonu

Peki bir Java & Spring Boot mühendisi olarak bu ekosistemin neresindesin? İki kritik noktadasın:
1. **Veriyi Üretmek:** Operasyonel olayları (sipariş, ödeme) şeması belli (Avro/Protobuf) olaylar olarak Kafka'ya veya Outbox tablosuna yazmak.
2. **Analitiği Sunmak (User-Facing Analytics):** Müşterine kendi panelinde *"Son 90 günlük satış trendin"* grafiğini 50 milisaniyede göstermek!

Bunun için PostgreSQL'i yormak yerine, Kafka'dan beslenen bir **ClickHouse** (veya küçük/orta ölçekte doğrudan Parquet/Iceberg okuyan **DuckDB**) veri kaynağını Spring Boot 3.4+/4.0 içinde ikincil bir `JdbcClient` olarak bağlayabilirsin:

```java
package com.bible.analytics.repository;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;

@Repository
public class MerchantAnalyticsRepository {

    private final JdbcClient olapJdbcClient; // ClickHouse veya DuckDB veri kaynağı

    public MerchantAnalyticsRepository(@Qualifier("olapJdbcClient") JdbcClient olapJdbcClient) {
        this.olapJdbcClient = olapJdbcClient;
    }

    public record DailyRevenue(LocalDate day, long orderCount, BigDecimal totalRevenue) {}

    public List<DailyRevenue> getLast90DaysRevenue(String merchantId) {
        // Sütun tabanlı motorda (ClickHouse) sadece 3 sütun ve ilgili partition taranır!
        String sql = """
                SELECT toDate(event_time) AS day,
                       count()            AS order_count,
                       sum(net_amount)    AS total_revenue
                FROM gold_orders_distributed
                WHERE merchant_id = :merchantId
                  AND event_time >= today() - INTERVAL 90 DAY
                GROUP BY day
                ORDER BY day ASC
                """;

        return olapJdbcClient.sql(sql)
                .param("merchantId", merchantId)
                .query(DailyRevenue.class)
                .list();
    }
}
```

> **Mühendis Notu:** Spring Boot'ta hem OLTP (PostgreSQL) hem OLAP (ClickHouse) veri kaynağı kullanırken iki ayrı `DataSource` tanımla ve OLAP havuzuna kısa bir `queryTimeout` (örn. 5 saniye) koy. **DuckDB**'yi ise sadece veri bilimcilerin aracı sanma; Java JDBC sürücüsüyle tek bir Spring Boot pod'u içinde S3'teki gigabaytlarca Parquet dosyasını milisaniyeler içinde sorgulayabilirsin — hem de sıfır ekstra sunucu maliyetiyle!

---

## Analitikte FinOps: "SELECT *" Vergisi

Bulut çağında (BigQuery, Athena, Snowflake, Trino) çoğu analitik motor **taranan veri miktarı (TB başına ücret)** üzerinden faturalandırılır. Sütun tabanlı depolamada iki altın FinOps refleksi faturanı 10 kat düşürür:

1. **Asla `SELECT *` Yazma (Column Pruning):** 80 sütunlu bir Parquet tablosunda `SELECT *` dersen 80 sütunun tamamını okur ve parasını ödersin. Sadece `SELECT order_id, net_amount` dersen faturan %95 küçülür.
2. **Tarih/Tenant Partition'ı Kullan (Partition Pruning):** Iceberg tablolarını `days(event_time)` veya `bucket(16, merchant_id)` ile bölümle ve sorgularda mutlaka partition sütununa `WHERE` koşulu koy.

---

## Gerçek Hayatta Ne Zaman Patlar?

1. **Küçük Dosya Sorunu (Small Files Problem):** Kafka'dan gelen her tekil mesajı S3'e ayrı bir 4 KB'lık Parquet dosyası olarak yazarsan, 1 ay sonra elinde 50 milyon dosya olur ve metadata okuması sorgunun kendisinden uzun sürer. Çözüm: Mikro-batch yazım ve periyodik **Iceberg Compaction** (dosyaları 128–512 MB'lık sağlıklı bloklarda birleştirme).
2. **Gece Yarısı ETL Kilidi:** OLTP veritabanından her gece `SELECT * FROM orders WHERE updated_at > ...` çekmek hem silinen kayıtları kaçırır hem de indeks yoksa tabloyu kilitler. Log tabanlı **Debezium CDC** kullan.
3. **Şema Kayması (Schema Drift):** Backend ekibi bir alanı `price_cents` (`BIGINT`) yerine `price` (`DECIMAL`) yaptığında analitik boru hattı sessizce kırılır. Veri sözleşmeleri (**Data Contracts** — Avro/Protobuf + Schema Registry) olmadan üretim verisini lakehouse'a akıtma.
4. **PII / KVKK Sızıntısı:** Bronze katmanına ham kullanıcı verisi (TCKN, e-posta, sağlık verisi) kontrolsüzce aktığında unutulma hakkı (silme talebi) kâbusa dönüşür. Silver katmanında PII alanlarını maskele/tokenize et ve Iceberg'ün satır bazlı silme (row-level delete) yeteneğini otomasyona bağla.

---

## Özet ve Altın Kurallar

- **OLTP ve OLAP'ı kesin çizgiyle ayır:** Satır tabanlı motorlar yazma ve nokta okuma içindir; sütun tabanlı motorlar agregasyon içindir.
- **Açık Lakehouse (Apache Iceberg + Parquet)** ile depolamayı hesaplamadan ayır; satıcı kilidinden kurtul ve Time Travel kazan.
- **CDC + Madalyon Mimarisi (Bronze → Silver → Gold)** veriyi canlı sisteme yük bindirmeden analitiğe taşır.
- **FinOps refleksi edin:** Sütun budama (`SELECT *` yasağı), partition pruning ve periyodik compaction olmadan analitik maliyetler kontrolden çıkar.

---

## Pratik Görev

Bir pazar yeri uygulamasında satıcıların kendi panellerinde son 1 yılın günlük satış ve iade oranlarını 100 ms altında görmesi gerekiyor.

**Görevin:**
1. **Testcontainers** (`ClickHouseContainer`) kullanarak `gold_orders` tablosunu `MergeTree` motoru ve `(merchant_id, toDate(event_time))` sıralama anahtarıyla (`ORDER BY`) oluştur.
2. Spring Boot 3.4+/4.0 uygulamasında ikincil bir `olapJdbcClient` bean'i yapılandır ve `MerchantAnalyticsRepository` üzerinden son 90 günlük ciro + iade oranını dönen bir Java `record` projeksiyonu yaz.
3. Aynı sorguyu önce `SELECT *` ile, sonra sadece 3 sütun seçerek çalıştır ve ClickHouse `system.query_log` tablosundan `read_bytes` farkını ölçerek sütun tabanlı depolamanın (column pruning) etkisini kendi gözlerinle doğrula.

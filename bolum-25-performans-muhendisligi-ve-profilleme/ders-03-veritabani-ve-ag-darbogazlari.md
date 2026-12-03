# Bölüm 25 — Ders 3: Veritabanı ve Ağ Darboğazlarını Çözmek: N+1, HikariCP ve Batching

Ders 1'de Flamegraph okumayı, Ders 2'de ise JVM'in belleğini ve Generational ZGC'yi jilet gibi keskin hale getirmeyi öğrendik. Her şey harika görünüyor: CPU kullanımı yüzde 9, GC duraklamaları 0,15 milisaniye. Ama o da ne? Sipariş listeleme uç noktanız hâlâ **1,4 saniyede** yanıt veriyor! Wall-Clock Flamegraph'ına baktığınızda tüm sürenin `SocketInputStream.read` içinde bekleyerek eridiğini görüyorsunuz.

Hoş geldiniz: Modern kurumsal Java uygulamalarında performans sorunlarının yüzde 70'i işlemcide değil, **ağ ve veritabanı gidiş-gelişlerinde (RTT)** gizlidir. Bir mikroservisin içindeki bellek erişimi nanosaniyeler sürerken, aynı veri merkezindeki PostgreSQL'e yapılan tek bir gidiş-geliş ortalama 0,5–2 milisaniyedir. Bunu gereksiz yere 500 kez tekrarlarsanız, elinizde dünyanın en hızlı JVM'i bile olsa kullanıcıyı bekletirsiniz.

Bu derste üç büyük veritabanı/ağ darboğazını kökünden çözeceğiz: **N+1 sorgu felaketi**, yanlış boyutlandırılmış **HikariCP bağlantı havuzları** ve **JDBC/JPA Batching**.

## 1. Sessiz Katil: N+1 Sorgu Problemi ve RTT Matematiği

JPA/Hibernate geliştiriciye büyük konfor sunar, ama dikkatsiz kullanıldığında veritabanına sinsi bir DDoS saldırısı başlatır. 100 siparişi çekip her birinin `items` listesine dokunduğunuzda arka planda 1 + 100 = **101 ayrı SQL sorgusu** çalışır:

```text
KÖTÜ (N+1 Sorgu — 101 Ağ Gidiş-Gelişi):
App --[SELECT * FROM orders LIMIT 100]--> PostgreSQL (1.5 ms)
App --[SELECT * FROM items WHERE order_id=1]--> PostgreSQL (1.5 ms)
App --[SELECT * FROM items WHERE order_id=2]--> PostgreSQL (1.5 ms)
... (98 kez daha!) ...
Toplam Ağ Beklemesi: ~151 ms (bulut/cross-AZ ortamda 500+ ms!)

İYİ (Tek Sorgu / DTO Projeksiyonu — 1 Ağ Gidiş-Gelişi):
App --[SELECT o.*, i.* FROM orders o JOIN items i ...]--> PostgreSQL (3 ms)
Toplam Ağ Beklemesi: ~3 ms  (50x hızlanma!)
```

Çözüm için hem `@EntityGraph` / `JOIN FETCH` hem de salt okunur listelemelerde doğrudan **Java Record DTO projeksiyonu** kullanın. Ayrıca Spring Boot'ta varsayılan olarak açık gelen ve sessiz N+1'lerin baş sorumlusu olan `open-in-view` ayarını ilk günden kapatın:

```java
package com.bible.perf.order;

import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import java.util.List;

public interface OrderRepository extends JpaRepository<OrderEntity, Long> {

    // 1. İlişkili alt nesneleri tek sorguda getirmek için @EntityGraph
    @EntityGraph(attributePaths = {"items", "customer"})
    List<OrderEntity> findTop50ByStatusOrderByCreatedAtDesc(String status);

    // 2. Sadece özet gerekiyorsa entity yükleme, doğrudan Record projeksiyonu çek
    @Query("""
           select new com.bible.perf.order.OrderSummaryDto(
               o.id, c.fullName, o.totalKurus, count(i.id)
           )
           from OrderEntity o
           join o.customer c
           left join o.items i
           where o.status = :status
           group by o.id, c.fullName, o.totalKurus
           """)
    List<OrderSummaryDto> findSummariesByStatus(String status);
}
```

> **Mühendis Notu:** Spring Data JPA'da `@EntityGraph` veya `JOIN FETCH` ile birlikte `Pageable` (sayfalama) kullanırsanız, Hibernate `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory!` uyarısı verip **tüm tabloyu RAM'e çeker**. Sayfalı listelerde önce sadece ID'leri sayfalı çekin, ardından ikinci bir `WHERE id IN (:ids)` sorgusuyla ilişkileri doldurun (1+1 sorgu).

## 2. HikariCP Bağlantı Havuzu: "Daha Büyük Havuz = Daha Hızlı" Yanılgısı

Trafik arttığında yapılan en klasik hata şudur: *"HikariCP'den `Connection is not available` hatası alıyoruz, `maximum-pool-size`'ı 10'dan 200'e çıkaralım!"*

Bu karar veritabanınızı kurtarmaz, **boğar**. 8 çekirdekli bir PostgreSQL sunucusu aynı anda en fazla 8–16 sorguyu paralel işleyebilir. 5 uygulama pod'unun her birine 100 bağlantı açarsanız, veritabanında 500 bağlantı sürekli context-switch ve kilit kavgası yapar; toplam verim (throughput) artmak yerine **düşer**.

HikariCP ekibinin meşhur başlangıç formülü hâlâ geçerlidir:
`havuz_boyutu ≈ (DB_çekirdek_sayısı × 2) + etkin_disk_sayısı` (bulut SSD'ler için genellikle pod başına 10–25 arası idealdir).

Üstelik Java 21–25'in **Virtual Threads** (`spring.threads.virtual.enabled=true`) özelliğiyle aynı anda 10.000 sanal iş parçacığı açabilirsiniz, ama veritabanı bağlantınız hâlâ sınırlıdır. Bu nedenle kural basit: **Bağlantıyı al, sorguyu koş, bağlantıyı milisaniyeler içinde geri bırak.**

| HikariCP / JPA Ayarı | Önerilen Başlangıç | Neden Kritik? |
| :--- | :--- | :--- |
| `spring.jpa.open-in-view` | `false` | HTTP yanıtı boyunca bağlantıyı boşuna rehin tutmayı önler |
| `maximum-pool-size` | `10 – 20` (pod başına) | PostgreSQL'de bağlantı şişmesini ve context-switch'i engeller |
| `connection-timeout` | `3000` (3 sn) | 30 sn bekleyip tüm thread'leri yığmak yerine hızlı hata (fail-fast) |
| `leak-detection-threshold` | `5000` (5 sn, staging/prod) | Bağlantıyı uzun süre tutan `@Transactional` bloklarını loglar |
| `max-lifetime` | `1800000` (30 dk) | Ağ güvenlik duvarının kestiği "zombi" bağlantıları önler |

```yaml
# application.yml
spring:
  jpa:
    open-in-view: false
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true
        order_updates: true
  datasource:
    url: jdbc:postgresql://db.internal:5432/orders?reWriteBatchedInserts=true
    hikari:
      maximum-pool-size: 16
      minimum-idle: 16
      connection-timeout: 3000
      leak-detection-threshold: 5000
```

## 3. Toplu İşlem (Batching) Gücü: 1.000 Ağ Çağrısını 1'e İndirmek

Gece çalışan bir faturalama işiniz veya Kafka'dan gelen olayları topluca kaydeden bir tüketiciniz var. 5.000 satırı döngü içinde tek tek `repository.save(item)` ile kaydetmek 5.000 ayrı ağ gidiş-gelişi demektir.

JPA'da batching açsanız bile iki gizli tuzak yüzünden çalışmayabilir:
1. Entity ID stratejiniz `GenerationType.IDENTITY` ise Hibernate, ID'yi hemen öğrenmek için her `INSERT`'ü anında gönderir ve **batching'i sessizce devre dışı bırakır**. Bunun yerine `GenerationType.SEQUENCE` (ve `allocationSize = 50`) kullanın.
2. PostgreSQL JDBC sürücüsü varsayılan olarak toplu insert'leri tek çoklu `INSERT INTO ... VALUES (...), (...), (...)` cümlesine çevirmez; URL'ye **`reWriteBatchedInserts=true`** eklemeniz gerekir.

Yüksek hacimli toplu yazımlarda JPA'nın kirli kontrol (dirty checking) yükünü hiç ödememek için Spring'in `JdbcTemplate.batchUpdate` metodunu doğrudan kullanmak çoğu zaman 10–30 kat daha hızlıdır:

```java
package com.bible.perf.order;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;

@Repository
public class AuditBatchRepository {

    private final JdbcTemplate jdbcTemplate;

    public AuditBatchRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public record AuditRow(long orderId, String action, String actor) {}

    @Transactional
    public void insertBatch(List<AuditRow> rows) {
        String sql = "INSERT INTO order_audit (order_id, action, actor) VALUES (?, ?, ?)";
        jdbcTemplate.batchUpdate(sql, rows, 500, (ps, row) -> {
            ps.setLong(1, row.orderId());
            ps.setString(2, row.action());
            ps.setString(3, row.actor());
        });
    }
}
```

> **Altın Kural:** Bir `@Transactional` metodun içinde asla dış HTTP API, ödeme geçidi veya LLM/AI servisi çağırmayın! Karşı servis 4 saniye gecikirse, HikariCP bağlantınız 4 saniye boyunca boş boş bekler ve sadece 16 eşzamanlı kullanıcı tüm veritabanı havuzunuzu kilitleyebilir. Dış çağrıyı transaction dışına alın.

## Sık Yapılan Hatalar ve Tuzaklar

- **Transaction İçinde Ağ Çağrısı Yapmak:** Yukarıda vurguladığımız gibi, `@Transactional` blokları sadece veritabanı işini kapsamalıdır. Dış API çağrıları için *Transactional Outbox* deseni veya transaction öncesi/sonrası orkestrasyon kullanın.
- **`FetchType.EAGER` Kullanmak:** `@ManyToOne` ilişkiler JPA'da varsayılan olarak `EAGER` gelir. Her ilişkide açıkça `fetch = FetchType.LAZY` yazın; ihtiyacınız olan yerde `@EntityGraph` ile bilinçli olarak yükleyin.
- **Sorgu Planını (`EXPLAIN ANALYZE`) Kontrol Etmemek:** Uygulama tarafında N+1'i çözseniz bile, 10 milyon satırlık tabloda eksik bir indeks yüzünden *Seq Scan* yapan tek bir sorgu tüm CPU'yu eritir. Kritik sorguları mutlaka PostgreSQL'de `EXPLAIN (ANALYZE, BUFFERS)` ile doğrulayın.
- **HTTP İstemcisinde Bağlantı Havuzunu Unutmak:** Sadece veritabanı değil, mikroservisler arası çağrılar da ağ darboğazıdır. Spring Boot'un `RestClient`'ını varsayılan çıplak ayarlarla değil, Keep-Alive ve HTTP/2 (veya desteklenen uçlarda HTTP/3) destekli bir `HttpClient` bağlantı havuzuyla yapılandırın.

## Özet ve Altın Kurallar

- **N+1'i erken yakala:** `spring.jpa.open-in-view: false` yap, varsayılanları `LAZY` tut ve testlerde sorgu sayısını (örn. `datasource-proxy` ile) doğrula.
- **Salt okunur veride Record DTO çek:** Sadece ekranda göstereceğin veriler için Hibernate'in 1. seviye önbelleğini ve dirty-checking mekanizmasını yorma.
- **Bağlantı havuzunu küçük ve hızlı tut:** Büyük HikariCP havuzu çözüm değildir; kısa transaction'lar ve doğru `connection-timeout` gerçek çözümdür.
- **Toplu yazımlarda Batching + `reWriteBatchedInserts=true` kullan:** `IDENTITY` yerine `SEQUENCE` seç veya yüksek hacimde doğrudan `JdbcTemplate.batchUpdate` kullan.
- **İzlenebilirliği (Observability) unutma:** OpenTelemetry DB span'ları ve `hikaricp_connections_pending` metriğiyle havuz tıkanmasını kullanıcılar fark etmeden gör.

## Pratik Görev

Spring Boot + **Testcontainers (PostgreSQL)** kullanarak `OrderEntity` ve `OrderItemEntity` (1-N ilişki) içeren bir entegrasyon testi yazın. Veritabanına 200 sipariş ve her siparişe 5'er kalem (toplam 1.000 kalem) ekleyin.

1. İlk testte `reWriteBatchedInserts=true` olmadan tek tek `save()` ile 1.000 kaydın eklenme süresini ölçün; ardından `JdbcTemplate.batchUpdate` + `reWriteBatchedInserts=true` ile süreyi tekrar ölçüp kıyaslayın.
2. İkinci testte `spring.jpa.open-in-view=false` ayarlayıp 200 siparişi `findAll()` ile çektikten sonra döngüde `items` boyutunu okuyun (önce `LazyInitializationException` veya N+1 davranışını görün), ardından `@EntityGraph` ile toplam SQL sorgu sayısının **201'den 1'e** düştüğünü Hibernate istatistikleri (`spring.jpa.properties.hibernate.generate_statistics=true`) ile kanıtlayın.

Veritabanı ve ağ tıkanıklığını açtık. Peki sisteminiz saniyede 50.000 isteğe çıktığında hangi matematiksel yasalar devreye girer? Bir sonraki derste **Yüksek Verimli (High-Throughput) I/O ve Kuyruk Teorisi (Little's Law)** ile sistem kapasitesini bilimsel olarak modelleyeceğiz.

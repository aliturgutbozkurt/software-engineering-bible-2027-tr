# Bölüm 8 — Ders 5: Sıfır Kesintiyle Şema Göçü: Flyway/Liquibase ile Expand-and-Contract

Cuma öğleden sonra masum görünen bir Pull Request birleştirilir: `ALTER TABLE customers RENAME COLUMN full_name TO display_name;`. Kubernetes rolling update başlar; yeni sürüm (v2) ayağa kalkarken Flyway göç dosyasını çalıştırır. Saniyeler içinde hâlâ trafik alan 8 adet eski (v1) pod `ERROR: column "full_name" does not exist` hatasıyla kırmızıya döner. Üstelik o `ALTER TABLE` komutu arka planda çalışan bir rapor sorgusunun bitmesini beklerken `ACCESS EXCLUSIVE` kilidi kuyruğuna girdiği için, arkadan gelen tüm `SELECT` sorguları da donar ve 4 saniyede tüm sistem kilitlenir.

Ders 1’de şemayı ORM’e (`ddl-auto=update`) değil sürüm kontrolüne emanet etmemiz gerektiğini söylemiştik. Modern 2027 bulut mimarilerinde "gece 03:00’te bakım ekranı açıp veritabanını güncelleyelim" dönemi bitti. Eski ve yeni uygulama sürümleri aynı anda aynı veritabanına konuşurken şemayı sıfır kesintiyle (zero-downtime) değiştirmenin yolu, PostgreSQL kilit mekaniğini bilmek ve **Expand-and-Contract** desenini uygulamaktır.

---

## Neden "Sadece `ALTER TABLE`" Üretimi Çökertir?

PostgreSQL’de pek çok DDL komutu (`ALTER TABLE`, `DROP INDEX`, standart `CREATE INDEX`) tablo üzerinde **`ACCESS EXCLUSIVE`** veya yazmayı engelleyen kilitler ister. Asıl tehlike bu kilidin süresi değil, **kilit kuyruğudur (lock queue)**: Uzun süren tek bir `SELECT` çalışırken `ALTER TABLE` gelip kuyruğa girerse, o `ALTER TABLE`’ın arkasına dizilen tüm yeni `SELECT` ve `UPDATE` istekleri de beklemeye başlar. Sonuç: Domino etkisiyle tüm bağlantı havuzu saniyeler içinde tükenir.

Bu yüzden üretimde her tehlikeli DDL’nin mutlaka sıfır kesintili bir karşılığı kullanılmalıdır:

| Tehlikeli DDL (Üretimi Kilitler!) | Sıfır Kesintili (Safe) Alternatif | Neden Güvenli? |
| :--- | :--- | :--- |
| `CREATE INDEX idx ON t(col);` | `CREATE INDEX CONCURRENTLY idx ON t(col);` | Tabloda okuma ve yazmayı kilitlemeden indeksi kurar |
| `ALTER TABLE t ADD CONSTRAINT fk ...` | `ADD CONSTRAINT fk ... NOT VALID;` ardından `VALIDATE CONSTRAINT fk;` | İlk adım milisaniye sürer; doğrulama yazmaları kilitlemez |
| `ALTER TABLE t RENAME COLUMN a TO b;` | **Expand-and-Contract** (yeni kolon + dual-write + eskiyi sil) | v1 ve v2 pod’ları aynı anda hatasız çalışır |
| `ALTER TABLE t ALTER COLUMN c TYPE ...` | Yeni kolon aç, parça parça doldur, geçiş yap | Tabloyu baştan sona yeniden yazıp kilitlemez |
| `ALTER TABLE t ADD COLUMN c INT NOT NULL DEFAULT random();` | Sabit (volatile olmayan) default ver veya önce `NULL` ekle | PostgreSQL 11+ sabit default’ta tabloyu yeniden yazmaz |

> **Altın Kural:** Her Flyway/Liquibase göç dosyasının en başına **`SET lock_timeout = '3s';`** ekleyin. Göç işlemi 3 saniyede kilidi alamazsa üretimi kilitlemek yerine güvenle hata verip geri çekilsin; 10 saniye sonra tekrar denersiniz, kimse kesinti hissetmez.

---

## Expand-and-Contract Deseni: 3 Aşamada Sıfır Kesinti

Bir kolonu yeniden adlandırmak, tipini değiştirmek veya bir kolonu ikiye bölmek gibi geriye dönük uyumsuz (breaking) her şema değişikliği üç ayrı dağıtıma (deployment) bölünür: **Genişlet (Expand) → Taşı (Migrate/Dual-Write) → Daralt (Contract)**.

```text
  AŞAMA 1: EXPAND (v1 -> v2)        AŞAMA 2: BACKFILL & SWITCH       AŞAMA 3: CONTRACT (v3)
  --------------------------        --------------------------       ----------------------
  DB: display_name ekle (NULL)      DB: Eski satırları parça         DB: full_name kolonunu
  v1: full_name okur/yazar              parça doldur (batch)             güvenle DROP et!
  v2: Her iki kolona yazar          DB: NOT VALID constraint         v3: Sadece display_name
      (Dual-Write), okurken             ekle ve VALIDATE et              okur ve yazar.
      COALESCE kullanır.            v2->v3: Sadece display_name!
```

Gelin `customers.full_name` kolonunu `display_name` olarak değiştirme senaryosunu Flyway ve Spring Boot 3.4+ / Java 21+ ile adım adım görelim.

### 1. Aşama: Expand (Flyway Göçü + Dual-Write Kodu)

```sql
-- V20270301_01__expand_add_display_name.sql
SET lock_timeout = '3s';

ALTER TABLE customers
    ADD COLUMN IF NOT EXISTS display_name VARCHAR(200);
```

Şimdi v2 sürümünü canlıya alıyoruz. Bu sürüm hem eski hem yeni kolona yazar (**Dual-Write**), okurken ise yeni kolon henüz dolmadıysa eskisine düşer (`COALESCE`):

```java
@Repository
public class CustomerRepository {

    private final JdbcClient jdbcClient;

    public CustomerRepository(JdbcClient jdbcClient) {
        this.jdbcClient = jdbcClient;
    }

    // Aşama 1-2 (Dual-Write): v1 pod'ları ölmeden önce her iki kolon da güncel kalır
    public void updateDisplayName(long customerId, String newName) {
        jdbcClient.sql("""
            UPDATE customers
            SET full_name    = :name,
                display_name = :name
            WHERE id = :id
            """)
            .param("name", newName)
            .param("id", customerId)
            .update();
    }

    // Okuma tarafı her iki aşamada da güvenli çalışır
    public Optional<String> findDisplayName(long customerId) {
        return jdbcClient.sql("""
            SELECT COALESCE(display_name, full_name)
            FROM customers
            WHERE id = :id
            """)
            .param("id", customerId)
            .query(String.class)
            .optional();
    }
}
```

### 2. Aşama: Parça Parça Backfill ve Doğrulama

Tüm v1 pod’ları kapandıktan sonra eski satırlardaki boş `display_name` alanlarını doldururuz. **Asla** tek bir `UPDATE customers SET display_name = full_name WHERE display_name IS NULL;` çalıştırmayın! 20 milyon satırı tek transaction’da güncellemek Ders 3’te gördüğümüz gibi devasa WAL trafiği, kilitlenme ve tablo şişmesi (bloat) üretir. Bunun yerine bir Spring Boot batch job’ı veya script ile ID aralığına göre **2.000’er satırlık kısa transaction’larla** (aralarda 50–100 ms nefes payı bırakarak) veriyi doldurun.

Ardından kilitlemeden `NOT NULL` kısıtı ekleyin:

```sql
-- V20270308_01__validate_display_name_not_null.sql
SET lock_timeout = '3s';

ALTER TABLE customers
    ADD CONSTRAINT chk_customers_display_name_not_null
    CHECK (display_name IS NOT NULL) NOT VALID;

ALTER TABLE customers
    VALIDATE CONSTRAINT chk_customers_display_name_not_null;
```

### 3. Aşama: Contract (Temizlik)

Uygulamanın v3 sürümü artık yalnızca `display_name` kolonunu okuyup yazacak şekilde canlıya alındıktan ve eski v2 pod’ları tamamen kapandıktan sonra eski kolonu silebilirsiniz:

```sql
-- V20270315_01__contract_drop_full_name.sql
SET lock_timeout = '3s';

ALTER TABLE customers
    DROP COLUMN IF EXISTS full_name;
```

---

## Flyway mi, Liquibase mi? ve CI’da Güvenlik Ağı

2027’de Java & Spring Boot ekosisteminde iki araç standarttır:
- **Flyway:** "SQL-first" felsefesiyle son derece yalın, hızlı ve okunaklıdır. PostgreSQL’in özel özelliklerini (`CONCURRENTLY`, `pgvector`, `PARTITION`) doğrudan saf SQL ile yazmak isteyen ekiplerin bir numaralı tercihidir.
- **Liquibase:** YAML/XML/SQL formatlarını destekler, karmaşık kurumsal onay süreçleri, ön koşullar (preconditions) ve birden fazla veritabanı motorunu aynı anda destekleyen ürünler için güçlüdür.

Spring Boot tarafında kritik bir yapılandırma detayı: PostgreSQL’de `CREATE INDEX CONCURRENTLY` bir transaction bloğu içinde çalışamaz. Flyway’de bu tür dosyalar için aynı isimle bir `.sql.conf` dosyası (`V20270310_01__idx_concurrent.sql.conf`) açıp içine `executeInTransaction=false` yazmanız gerekir.

```yaml
# application.yaml (Spring Boot 3.4+ / 4.0)
spring:
  jpa:
    hibernate:
      ddl-auto: validate # Asla update veya create-drop değil!
  flyway:
    enabled: true
    baseline-on-migrate: false
    out-of-order: false
    postgresql:
      transactional-lock: true
```

> **Mühendis Notu:** Üretimde 10 Kubernetes pod’unu aynı anda ayağa kaldırıp her birinin açılışta Flyway çalıştırması yarış durumlarına ve yavaş başlangıca yol açar. Göçleri ya dağıtım boru hattında ayrı bir **Kubernetes Pre-Upgrade Job** olarak çalıştırın, ya da en azından CI aşamasında **Testcontainers** ile temiz bir PostgreSQL üzerinde tüm göç zincirini + `hibernate.ddl-auto=validate` kontrolünü her PR’da otomatik test edin.

---

## Sık Yapılan Hatalar ve Tuzaklar

- **Yayınlanmış Göç Dosyasını Düzenlemek:** Canlıya çıkmış bir `V012__...sql` dosyasına tek bir boşluk bile eklerseniz Flyway SHA-256 checksum uyuşmazlığı verir ve uygulama ayağa kalkmaz. Hata yaptıysanız her zaman yeni bir ileri göç dosyası (`V013__fix_...sql`) yazın.
- **Aynı Dağıtımda Hem Kodu Değiştirip Hem Kolonu Silmek:** Rolling update sırasında 30–120 saniye boyunca eski ve yeni pod’lar yan yana yaşar. Kolonu sildiğiniz an eski pod’lar çöker. `DROP COLUMN` her zaman kod değişikliğinden **bir sonraki** dağıtımda gelmelidir.
- **Geri Alma (Rollback) Yanılsaması:** `DROP COLUMN` veya veri dönüştüren bir göçü "down migration" ile geri almak üretimde çoğu zaman veri kaybı demektir. Expand-and-Contract’ın güzelliği, ilk iki aşamada eski uygulamanın hâlâ çalışabiliyor olmasıdır; sorun çıkarsa şemaya dokunmadan sadece uygulama sürümünü geri alırsınız.
- **`lock_timeout` Olmadan DDL Çalıştırmak:** Küçük bir `ALTER TABLE` bile bir rapor sorgusunun arkasına takılıp tüm trafiği durdurabilir; `lock_timeout` olmadan üretimde asla DDL çalıştırmayın.

---

## Özet ve Altın Kurallar

- **Geriye dönük uyumluluk şarttır:** Şema her zaman en az **N ve N-1** uygulama sürümlerini aynı anda desteklemelidir.
- **Kırıcı değişiklikleri üçe böl:** Expand (ekle & dual-write) → Migrate (parçalı backfill & validate) → Contract (eskiyi temizle).
- **Kilidi sınırla ve engelleme:** Her göçte `SET lock_timeout = '3s';` kullan; indeksleri `CONCURRENTLY`, kısıtları `NOT VALID` + `VALIDATE` ile ekle.
- **Büyük güncellemeleri böl:** Milyonluk backfill işlemlerini tek `UPDATE` ile değil, küçük batch’lerle yap.
- **CI’da otomatik doğrula:** Testcontainers + `ddl-auto=validate` ile her Pull Request’te şema göçünü canlıya çıkmadan kanıtla.

---

## Pratik Görev

Üretimde 15 milyon satırlık `users (id, email, full_name, created_at)` tablonuz var ve artık `full_name` kolonunu **`first_name`** ve **`last_name`** olarak iki ayrı zorunlu (`NOT NULL`) kolona ayırmak istiyorsunuz. Sistem 7/24 kesintisiz çalışıyor ve Kubernetes üzerinde rolling update ile dağıtılıyor.

1. Bu dönüşüm için **Expand-and-Contract** desenine uygun 3 ayrı Flyway SQL göç dosyasını (`lock_timeout`, `NOT VALID` + `VALIDATE CONSTRAINT` kurallarına uyarak) yazın.
2. Aşama 1–2 sırasında hem `full_name` hem de `first_name`/`last_name` alanlarını tutarlı tutan Spring Boot `JdbcClient` dual-write repository metodunu yazın.
3. 15 milyon satırın `first_name` ve `last_name` kolonlarını veritabanını kilitlemeden 2.000’er satırlık gruplar hâlinde dolduracak güvenli bir backfill SQL döngüsü (veya Java batch metodu) tasarlayın.

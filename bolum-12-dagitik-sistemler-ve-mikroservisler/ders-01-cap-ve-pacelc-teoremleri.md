# Bölüm 12 — Ders 1: CAP ve PACELC Teoremleri: Dağıtık Dünyanın Fizik Kuralları

Cuma akşamı saat 17:45. Haftanın son deploy'unu yapmış, kahveni almış tam bilgisayarını kapatacakken PagerDuty çalmaya başlıyor. Frankfurt ve Dublin veri merkezlerini birbirine bağlayan fiber optik hat, bir inşaat sahasındaki kepçe operatörünün "şurada bir kablo varmış" hamlesiyle ikiye bölünmüş. İki veri merkezi de ayakta, sunucuların ışıkları yemyeşil yanıyor ama birbirleriyle konuşamıyorlar. Tam o anda bir kullanıcı hesabındaki 5.000 TL'yi çekmek istiyor.

İşte mühendislik kariyerinin en acımasız yol ayrımındasın:
1. İşlemi reddedip kullanıcıya *"Şu an diğer veri merkeziyle mutabakat sağlayamıyorum, sonra tekrar dene"* mi diyeceksin?
2. Yoksa işlemi kabul edip, aynı kullanıcının 3 saniye sonra diğer veri merkezinden aynı 5.000 TL'yi bir daha çekme riskini mi göze alacaksın?

Tebrikler, az önce ışık hızı ve ağ fiziğiyle tanıştın. Dağıtık sistemlerde hiçbir sihirli framework, hiçbir yapay zekâ ajanı ve hiçbir bulut sağlayıcısı bu fizik kurallarını bükemez. Bu derste dağıtık mimarinin anayasası olan **CAP** ve onun gerçek hayata çok daha yakın abisi **PACELC** teoremlerini masaya yatıracağız.

---

## 1. CAP Teoremi: "Üçünden İkisini Seç" Efsanesi

Eric Brewer'ın 2000 yılında ortaya attığı ve Seth Gilbert ile Nancy Lynch'in 2002'de matematiksel olarak kanıtladığı **CAP Teoremi**, dağıtık bir veri deposunun şu üç garantiden en fazla ikisini aynı anda sağlayabileceğini söyler:

* **Consistency (Tutarlılık / Linearizability):** Her okuma işlemi, en son tamamlanan yazma işleminin sonucunu (veya hata) döner. Sistem dışarıdan tek bir makine gibi davranır.
* **Availability (Erişilebilirlik):** Çökmemiş her düğüme (node) gelen her istek, makul bir sürede hata vermeyen bir yanıt alır — en güncel veriyi içermese bile.
* **Partition Tolerance (Bölünme Toleransı):** Düğümler arasındaki ağ bağlantısı koptuğunda veya paketler kaybolduğunda sistem çalışmaya devam eder.

Burada junior mülakatlarında sıkça duyulan ama kıdemli mühendisleri hafifçe gülümseten bir klişe vardır: *"CAP'ten ikisini seçersin: CA, CP veya AP."* **Hayır, seçemezsin!** Dağıtık bir sistemde ağ her zaman bölünebilir; switch'ler yanar, BGP rotaları bozulur, GC duraklamaları (Stop-The-World) bir düğümü saniyelerce sağır eder. Yani **P bir tercih değil, fiziksel bir gerçekliktir.**

Gerçek tercih şudur: **Ağ bölündüğünde sistemin CP mi olacak, yoksa AP mi?**

```text
                [ Ağ Bölünmesi (Network Partition) ]
                                 |
      +------------------+       X       +------------------+
      |   Node A (IST)   |  ---/ /---    |   Node B (FRA)   |
      |   Bakiye: 5000   |               |   Bakiye: 5000   |
      +------------------+               +------------------+
               |                                  |
      Yazma: -5000 TL                     Okuma: Bakiye?
               |                                  |
  [CP Seçimi]  v                                  v  [AP Seçimi]
  "Node B'ye ulaşamıyorum,               "Bakiye: 5000 TL"
   işlemi REDDEDİYORUM!"                 (Erişilebilir ama
  (Tutarlı ama erişilemez)                eski/bayat veri!)
```

> **Altın Kural:** Dağıtık sistemlerde "CA" diye bir kategori yoktur. Ağ bölünmesine dayanıklı olmayan bir sistem dağıtık değil, tek düğümlü (single-node) bir sistemdir. Mimari kararın her zaman *"Bölünme anında tutarlılıktan mı, yoksa erişilebilirlikten mi vazgeçeceğim?"* sorusuna dayanır.

---

## 2. PACELC Teoremi: Ağ Sağlamken Bedeli Kim Ödüyor?

CAP teoreminin büyük bir kör noktası vardır: Sadece ağ bölündüğünde (Partition) ne olacağını söyler. Oysa iyi yönetilen bir üretim ortamında ağ %99,9 oranında sağlamdır. Peki normal bir salı öğleden sonrasında, tüm kablolar sapasağlamken neden hâlâ performans ve tutarlılık arasında sıkışıyoruz?

Daniel Abadi'nin 2012'de formüle ettiği ve 2027'de bulut-yerel (cloud-native) mimarilerin gerçek pusulası olan **PACELC Teoremi** bu boşluğu doldurur:

* **P**artition (Bölünme) varsa: **A**vailability ile **C**onsistency arasında seçim yap.
* **E**lse (Normal çalışma anında): **L**atency (Gecikme) ile **C**onsistency arasında seçim yap.

Normal zamanda iki kıta arasındaki iki düğümün her yazmada birbirini beklemesi (senkron replikasyon) sana güçlü tutarlılık (**C**) verir ama her isteğe 40–100 ms gecikme ekler. Asenkron replikasyon seçersen kullanıcıya 2 ms'de dönersin (**L**), ancak başka bir düğümden okuyan biri birkaç milisaniye boyunca eski veriyi görebilir.

Aşağıdaki tablo, 2027 ekosisteminde sıkça kullandığımız veri sistemlerinin PACELC haritasındaki yerini özetliyor:

| Sistem / Teknoloji | PACELC Sınıfı | Bölünme Anında (P) | Normal Zamanda (E) | Tipik Kullanım Alanı |
| :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL (Sync Repl.)** | **PC / EC** | Tutarlılık (C) | Tutarlılık (C) | Finansal kayıtlar, sipariş, ödeme |
| **PostgreSQL (Async Repl.)** | **PC / EL** | Tutarlılık (C) | Düşük Gecikme (L) | Çoğu SaaS uygulaması, okuma replikaları |
| **CockroachDB / Spanner** | **PC / EC** | Tutarlılık (C) | Tutarlılık (C) | Küresel ölçekte dağıtık SQL, envanter |
| **Apache Cassandra** | **PA / EL** | Erişilebilirlik (A) | Düşük Gecikme (L) | IoT telemetri, aktivite akışları, loglar |
| **DynamoDB (Varsayılan)** | **PA / EL** | Erişilebilirlik (A) | Düşük Gecikme (L) | Alışveriş sepeti, oturum, yüksek hacimli KV |
| **Redis Cluster** | **PA / EL** | Erişilebilirlik (A) | Düşük Gecikme (L) | Önbellek, rate limiting, geçici durumlar |

> **Mühendis Notu:** Birçok modern veritabanı artık tek bir kutuya hapsedilemez. Örneğin DynamoDB'de `ConsistentRead=true` parametresiyle okuma bazında `EL`'den `EC`'ye geçebilir, Cassandra'da `QUORUM` ayarlarıyla ibreyi tutarlılığa doğru kaydırabilirsin. Karar artık "hangi veritabanı?" değil, **"hangi sorgu için hangi tutarlılık?"** noktasına geldi.

---

## 3. Uygulama Kodunda CP ve AP Kararını Modellemek

CAP ve PACELC sadece veritabanı yöneticilerinin (DBA) derdi değildir. Java 21–25 LTS ve Spring Boot 3.4+/4.0 dünyasında, aynı mikroservisin içinde bile farklı iş akışlarına farklı tutarlılık politikaları uygulamak zorundayız.

Örneğin bir e-ticaret sistemini düşün:
* **Stok düşümü** kesinlikle **CP** olmalıdır (olmayan ürünü satarsan operasyon ekibi kapına dayanır).
* **Ürün fiyat/özet gösterimi** ise **AP** olabilir (ana veritabanı veya ağ geçici olarak yanıt vermezse 30 saniyelik önbellekten veri dönmek, kullanıcıya 500 hatası göstermekten iyidir).

Modern Java'nın `sealed interface`, `record` ve Pattern Matching özellikleri, bu mimari kararları kodun içinde açık ve tip güvenli (type-safe) hale getirmek için biçilmiş kaftandır:

```java
package com.bible.inventory;

import java.time.Instant;
import java.util.UUID;

public sealed interface InventoryResult
        permits InventoryResult.Confirmed,
                InventoryResult.StaleFallback,
                InventoryResult.RejectedForConsistency {

    record Confirmed(UUID productId, int remainingStock) implements InventoryResult {}

    record StaleFallback(UUID productId, int cachedStock, Instant cachedAt) implements InventoryResult {}

    record RejectedForConsistency(UUID productId, String reason) implements InventoryResult {}
}
```

Şimdi bu sonucu Spring Boot 3.4+/4.0'ın modern `JdbcClient` ve `@Transactional` yapısıyla birleştiren bir servis yazalım. Dikkat et: Kritik yazma işlemi **fail-fast (CP)** davranırken, okuma işlemi ağ/veritabanı kesintisinde **graceful degradation (AP)** yapıyor.

```java
package com.bible.inventory;

import org.springframework.dao.DataAccessException;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.Instant;
import java.util.UUID;

@Service
public class InventoryService {

    private final JdbcClient jdbcClient;
    private final LocalCatalogCache fallbackCache;

    public InventoryService(JdbcClient jdbcClient, LocalCatalogCache fallbackCache) {
        this.jdbcClient = jdbcClient;
        this.fallbackCache = fallbackCache;
    }

    // CP Stratejisi: Bölünme veya kilitlenme varsa asla tahmin yürütme, reddet!
    @Transactional
    public InventoryResult reserveStock(UUID productId, int quantity) {
        try {
            int updated = jdbcClient.sql("""
                    UPDATE products
                    SET stock = stock - :qty
                    WHERE id = :id AND stock >= :qty
                    """)
                    .param("qty", quantity)
                    .param("id", productId)
                    .update();

            if (updated == 0) {
                return new InventoryResult.RejectedForConsistency(
                        productId, "Yetersiz stok veya eşzamanlı güncelleme çakışması.");
            }

            int remaining = jdbcClient.sql("SELECT stock FROM products WHERE id = :id")
                    .param("id", productId)
                    .query(Integer.class)
                    .single();

            fallbackCache.put(productId, remaining, Instant.now());
            return new InventoryResult.Confirmed(productId, remaining);

        } catch (DataAccessException ex) {
            // Ağ bölünmesi / lider erişilemez -> Tutarlılığı koru, erişilebilirlikten vazgeç
            return new InventoryResult.RejectedForConsistency(
                    productId, "Ana veri deposu ile tutarlılık doğrulanamadı.");
        }
    }

    // AP Stratejisi: Ürün listelemede bayat veri, boş ekrandan iyidir.
    public InventoryResult getDisplayStock(UUID productId) {
        try {
            int stock = jdbcClient.sql("SELECT stock FROM products WHERE id = :id")
                    .param("id", productId)
                    .query(Integer.class)
                    .single();
            return new InventoryResult.Confirmed(productId, stock);
        } catch (DataAccessException ex) {
            return fallbackCache.get(productId)
                    .<InventoryResult>map(entry -> new InventoryResult.StaleFallback(
                            productId, entry.stock(), entry.cachedAt()))
                    .orElseGet(() -> new InventoryResult.RejectedForConsistency(
                            productId, "Veri deposu ve önbellek erişilemez."));
        }
    }
}
```

Controller katmanında da Java 21+ `switch` ifadesiyle istemciye (veya OpenTelemetry metriklerine) tam olarak hangi garantinin sunulduğunu şeffaf biçimde iletebiliriz:

```java
return switch (result) {
    case InventoryResult.Confirmed c -> ResponseEntity.ok(c);
    case InventoryResult.StaleFallback s -> ResponseEntity.ok()
            .header("X-Data-Freshness", "STALE")
            .body(s);
    case InventoryResult.RejectedForConsistency r -> ResponseEntity.status(503).body(r);
};
```

Gördüğün gibi, teorik bir bilgisayar bilimi teoremi doğrudan HTTP durum kodlarına (`200 OK` vs `503 Service Unavailable`) ve özel başlıklara (`X-Data-Freshness: STALE`) dönüştü. Bu sayede Ders 5'te göreceğimiz Resilience4j devre kesicileri (Circuit Breaker) de hangi hatanın geçici, hangisinin iş kuralı olduğunu netçe anlayabilecek.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **ACID'deki "C" ile CAP'teki "C"yi Karıştırmak:** Mülakatların klasik tuzağıdır. ACID'deki *Consistency*, verinin iş kurallarına ve kısıtlamalara (ör. `bakiye >= 0`, foreign key) uymasıdır. CAP'teki *Consistency* ise *Linearizability* demektir — yani farklı düğümlerdeki tüm kopyaların aynı anda aynı değeri göstermesi. İkisi tamamen farklı kavramlardır.
2. **Tüm Uygulama İçin Tek Bir CAP Kararı Vermek:** "Bizim sistemimiz AP olacak" demek, mimari tembelliktir. Bir bankacılık uygulamasında bile hesap bakiyesi **CP**, kampanya bildirimleri **AP** olmalıdır. Karar sistem geneline değil, **bounded context** (sınırlı bağlam) ve hatta işlem bazında verilir.
3. **Nihai Tutarlılığı (Eventual Consistency) "Sihirli Çözüm" Sanmak:** AP sistemler ağ düzeldiğinde er ya da geç tutarlı hale gelir; ama *nasıl*? İki farklı düğüm aynı kaydı farklı değerlerle güncellediyse hangisi kazanacak? Son yazan kazanır (Last-Write-Wins / LWW) stratejisi saat kayması (clock skew) yüzünden veri ezebilir. Gerçek AP sistemler, versiyon vektörleri (Vector Clocks) veya CRDT'ler gibi çakışma çözüm mekanizmaları gerektirir.
4. **Gecikmeyi (Latency) Ağ Bölünmesi Sanmamak:** Dağıtık sistemlerde yavaş bir düğüm ile ölmüş bir düğüm arasında fark yoktur. 30 saniye yanıt vermeyen bir servis, pratikte bir ağ bölünmesidir; timeout koymadığın her senkron çağrı sistemini sessizce kilitler.

---

## Özet ve Altın Kurallar

* **P kaçınılmazdır:** Dağıtık bir sistemde ağ bölünmesi mutlaka yaşanacaktır; mimari kararın yalnızca **CP** (doğruluk önce) ile **AP** (erişilebilirlik önce) arasındadır.
* **Normal günü unutma (PACELC):** Sistemin %99,9 zaman normal çalışır; bu yüzden gecikme (**L**) ile tutarlılık (**C**) arasındaki dengeyi baştan tasarla.
* **Tutarlılık bir spektrumdur:** Tek bir mikroservis içinde bile kritik finansal/stok yazmaları **CP**, katalog ve öneri okumaları **AP** olarak modellenebilir.
* **Belirsizliği kodda görünür kıl:** Modern Java'nın `sealed interface` ve `record` yapılarıyla bayat veri (stale read) ve tutarlılık reddi durumlarını açıkça modelle.

---

## Pratik Görev

Büyük bir konser için **online bilet satış platformu** tasarladığını hayal et. Sistemde şu üç temel akış var:
1. **Koltuk Rezervasyonu** (Aynı koltuk iki kişiye satılamaz)
2. **Etkinlik ve Sanatçı Detaylarını Görüntüleme** (Anlık 50.000 okuma/saniye)
3. **Kullanıcı Favori Etkinlik Listesi** (Kullanıcı mobilden ve web'den aynı anda ekleyebilir)

**Görevin:**
1. Bu üç akışın her biri için PACELC sınıflandırmanı (ör. `PC/EC`, `PA/EL`) ve seçeceğin veri deposunu gerekçesiyle belirle.
2. Spring Boot ve **Testcontainers + Toxiproxy** kullanarak yerel ortamında PostgreSQL bağlantısına yapay bir ağ kopması (partition) enjekte et. Yukarıdaki `InventoryService` desenini uygulayarak rezervasyon akışının `503 Service Unavailable`, etkinlik görüntüleme akışının ise `X-Data-Freshness: STALE` başlığıyla `200 OK` döndüğünü entegrasyon testiyle doğrula.

Bir sonraki derste bu fizik kurallarının gölgesinde servislerin birbirleriyle nasıl konuşacağını — **Senkron Çağrılar vs. Event-Driven Mimari** savaşını — inceleyeceğiz.

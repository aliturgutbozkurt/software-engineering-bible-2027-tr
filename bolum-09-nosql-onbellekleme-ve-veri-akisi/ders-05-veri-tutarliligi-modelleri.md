# Bölüm 9 — Ders 5: Veri Tutarlılığı Modelleri: Strong, Eventual ve Causal Consistency

Bir kullanıcı profil sayfasında teslimat adresini güncelliyor. Ekranda kocaman yeşil bir kutu çıkıyor: *"Adresiniz başarıyla kaydedildi!"* Kullanıcı içi rahat, sayfayı yeniliyor (F5) — ve ekranda hâlâ **eski adresi** duruyor! Tekrar kaydediyor, tekrar F5, yine eski adres. 30 saniye sonra destek hattına öfkeli bir mesaj düşüyor: *"Siteniz bozuk, adresimi kaydetmiyor!"*

Sistem aslında bozuk değildi; sadece **Read Replica replikasyon gecikmesi (replication lag)** o an 800 milisaniyeye çıkmıştı. Yazma işlemi *Primary* veritabanına gitti, hemen ardından gelen okuma isteği ise henüz güncellenmemiş bir *Replica*'ya düştü. Hoş geldin dağıtık sistemlerin en sinsi baş ağrısına: **Veri Tutarlılığı (Data Consistency)**!

Ders 1'de NoSQL ailelerini, Ders 2'de Valkey önbelleklemesini, Ders 4'te ise CDC ile analitik akışı konuştuk. Tüm bu dağıtık parçaların ortak sorusu şudur: *"Bir veriyi değiştirdiğimde, sistemin geri kalanı bu değişikliği ne zaman ve hangi sırada görecek?"*

---

## CAP Yetmez, 2027'de PACELC Konuşuyoruz

Mülakatlarda herkesin ezbere söylediği **CAP Teoremi** (Consistency, Availability, Partition Tolerance) aslında hikâyenin sadece yarısını anlatır. Ağ bölünmesi (network partition) haftada bir değil, belki yılda bir yaşanır. Peki ağ sapasağlam çalışırken ne oluyor?

İşte 2027 mimari tasarım incelemelerinde masaya koyduğumuz gerçek çerçeve **PACELC Teoremi**dir:
- **P (Partition) varsa:** **A**vailability (erişilebilirlik) ile **C**onsistency (tutarlılık) arasında seçim yap.
- **E (Else — normal durumda):** **L**atency (düşük gecikme) ile **C**onsistency (güçlü tutarlılık) arasında seçim yap!

Çünkü ışık hızını hâlâ aşamadık. İstanbul'daki bir veritabanı yazmasının Frankfurt ve Londra'daki tüm kopyalarda senkron onaylanmasını beklersen, her yazma işlemine fizik kuralları gereği 60–120 ms ek gecikme ödersin. Tutarlılık bedava değildir; faturasını **gecikme (latency)** ile ödersin.

> **Altın Kural:** Sistemin tamamı için tek bir tutarlılık modeli seçme. Banka bakiyesi ve stok düşümü **Strong Consistency** ister; ürün yorumu, beğeni sayısı ve analitik panel ise **Eventual Consistency** ile mutlu mesut yaşar.

---

## Tutarlılık Spektrumu: Strong, Causal ve Eventual

Tutarlılık siyah-beyaz bir anahtar değil, bir spektrumdur. Güçlüden zayıfa doğru en kritik dört modeli tanıyalım:

| Model | Garanti Ettiği Şey | Gecikme / Maliyet | Gerçek Hayat Kullanımı |
| :--- | :--- | :--- | :--- |
| **Strong (Linearizability)** | Yazma bittiği anda dünyadaki *herkes* yeni değeri görür. | Yüksek gecikme (Raft / Paxos / senkron replikasyon) | Ödeme, cüzdan bakiyesi, tekil koltuk rezervasyonu |
| **Causal Consistency** | Birbirine *neden-sonuç* bağıyla bağlı olaylar herkesçe aynı sırada görülür. | Orta-düşük gecikme (vektör saatleri / causal token) | Sohbet uygulamaları, yorum zincirleri, sosyal akış |
| **Read-Your-Own-Writes (RYOW)** | Kullanıcı *kendi* yaptığı değişikliği hemen görür; başkaları biraz geç görebilir. | Düşük gecikme (session/sticky routing) | Profil güncelleme, adres/ayar değişikliği, sepet |
| **Eventual Consistency** | Yeni yazma olmazsa tüm kopyalar *eninde sonunda* aynı değere yakınsar. | En düşük gecikme, en yüksek erişilebilirlik | Görüntülenme sayacı, Ders 4'teki OLAP panelleri, DNS |

**Causal Consistency** (Nedensel Tutarlılık), dağıtık sistemlerin *"tatlı noktası"*dır. Bir forumda Ali *"Akşam maç kaçta?"* diye sorup Ayşe *"21:00'de"* diye cevap verdiyse, saf Eventual Consistency altında başka bir kullanıcı önce *"21:00'de"* cevabını, 2 saniye sonra ise soruyu görebilir. Causal Consistency, bağımsız olayların sırasını umursamaz ama neden-sonuç zincirini asla bozmaz.

Ders 1'de gördüğümüz **Cassandra, ScyllaDB ve DynamoDB** gibi lider-siz (leaderless) sistemlerde ise tutarlılık **Quorum** matematiğiyle ayarlanır: Toplam replika sayısı $N$, yazma onayı $W$, okuma onayı $R$ olsun. Eğer $W + R > N$ (örneğin $N=3, W=2, R=2$) seçersen, okuma kümesi ile yazma kümesi mutlaka en az bir güncel düğümde kesişir.

---

## "Kaydettim Ama Yok!": Read-Your-Own-Writes ve Spring Boot Çözümü

Girişteki o meşhur *"Adresimi kaydettim, F5 attım, eski adres geldi"* krizini nasıl çözeriz? Tüm okumaları Primary veritabanına yığarsan Read Replica'ların anlamı kalmaz. Çözüm zariftir: **Kısa Süreli Yapışkan Yönlendirme (Sticky Write Window)** veya **Causal Token**!

```text
  [Kullanıcı: Adres Güncelle]
               |
               v
     [Spring Boot Servisi] ---(1)---> [Primary DB: UPDATE]
               |
               +---(2)---> [Valkey: SET "ryow:user-42" = "1" EX 5s]
               |
  [1 saniye sonra F5 / GET]
               |
               v
     [Spring Boot Routing] ---> Valkey'de "ryow:user-42" var mı?
                                  |-- EVET --> [Primary DB'den oku!] (Taze veri!)
                                  |-- HAYIR -> [Read Replica'dan oku!] (Hızlı & ucuz!)
```

Spring Boot 3.4+/4.0 ve **Valkey** (Ders 2'deki eski dostumuz!) ile bu `Read-Your-Own-Writes` korumasını temiz bir `@Service` + `AbstractRoutingDataSource` desenine nasıl dönüştüreceğimize bakalım:

```java
package com.bible.consistency.routing;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.jdbc.datasource.lookup.AbstractRoutingDataSource;
import org.springframework.stereotype.Component;

import java.time.Duration;

@Component
public class CausalReadTracker {

    private static final Duration REPLICA_LAG_WINDOW = Duration.ofSeconds(5);
    private final StringRedisTemplate valkey;

    public CausalReadTracker(StringRedisTemplate valkey) {
        this.valkey = valkey;
    }

    // Kullanıcı bir yazma yaptığında çağır (Transactional commit sonrası!)
    public void markRecentWrite(String userId) {
        valkey.opsForValue().set("ryow:" + userId, "1", REPLICA_LAG_WINDOW);
    }

    public boolean mustReadFromPrimary(String userId) {
        return Boolean.TRUE.equals(valkey.hasKey("ryow:" + userId));
    }
}

public class ConsistencyRoutingDataSource extends AbstractRoutingDataSource {

    public enum DbRoute { PRIMARY, REPLICA }

    @Override
    protected Object determineCurrentLookupKey() {
        // ScopedValue (Java 21-25 LTS) ile Virtual Thread dostu bağlam taşıma!
        return DbRouteContext.currentRoute();
    }
}
```

> **Mühendis Notu:** Java 21–25 LTS çağında `ThreadLocal` yerine **`ScopedValue`** kullanmak hem **Virtual Threads** ile bellek sızıntısını önler hem de yönlendirme bağlamının (PRIMARY vs. REPLICA) sadece belirli bir çağrı kapsamı içinde kalmasını garanti eder. Daha gelişmiş sistemlerde (PostgreSQL) zaman penceresi yerine doğrudan **LSN (Log Sequence Number)** token'ı istemciye dönülüp, replica'nın o LSN'e ulaşıp ulaşmadığı kontrol edilir.

---

## Eventual Consistency ile Barışmak: Outbox, Idempotency ve UX

Mikroservisler ve Ders 4'teki Lakehouse boru hatları doğası gereği **Eventual Consistency** ile çalışır. Bunu güvenle yönetmenin üç sacayağı vardır:

1. **Transactional Outbox (Spring Modulith):** Veritabanı güncellemesi ile Kafka/RabbitMQ mesajını aynı ACID transaction içinde `outbox` tablosuna yaz. Mesaj kaybolmaz, sistem *eninde sonunda* kesin tutarlı hale gelir.
2. **Idempotency (Eşgüçlülük):** Ağ koptuğunda mesaj iki kez gelebilir. Her kritik mutasyon isteğinde `Idempotency-Key` başlığı veya benzersiz `eventId` tutarak aynı işlemin iki kez uygulanmasını engelle.
3. **Dürüst UX Tasarımı:** Ödeme alındıktan sonra fatura PDF'i asenkron üretiliyorsa kullanıcıya *"Faturanız hazır"* diye yalan söyleme; *"Faturanız hazırlanıyor, 10 saniye içinde e-postanızda"* de. İyi UX, Eventual Consistency'nin en ucuz gizleyicisidir.

---

## Gerçek Hayatta Ne Zaman Patlar?

1. **NTP Saatlerine Güvenip Last-Write-Wins (LWW) Kullanmak:** İki sunucunun duvar saati (wall-clock) arasında 150 ms kayma varsa, aslında *daha eski* olan yazma daha büyük timestamp alıp yeni veriyi sessizce ezer! Çakışma çözümünde duvar saati yerine **Lamport / Hybrid Logical Clocks (HLC)** veya optimistik kilit (`@Version`) kullan.
2. **Read Replica'dan Kritik İş Kuralı Kontrol Etmek:** *"Önce Replica'dan bakiye yetiyor mu bak, yetiyorsa Primary'den düş"* dersen, iki eşzamanlı istek aynı anda geçer ve hesabın eksiye düşer. Finansal ve stok doğrulamaları **her zaman Primary** üzerinden (veya uygun izolasyon seviyesiyle) yapılmalıdır.
3. **Quorum ($W + R > N$) İllüzyonu:** Cassandra/DynamoDB'de `W=2, R=2, N=3` seçsen bile, ağ kopması sırasında **Sloppy Quorum / Hinted Handoff** açıksa okuma eski veriyi görebilir. Gerçek linearizability gerekiyorsa Lightweight Transactions (Paxos/Raft) veya Strong Consistent bir motor şarttır.
4. **Commit Öncesi Olay/Önbellek Tetiklemek:** `markRecentWrite()` veya Kafka event'ini DB transaction'ı henüz commit olmadan (veya rollback olma ihtimali varken) tetiklersen, dinleyen servisler veritabanında *hiç var olmamış* hayalet kayıtları arar. Her zaman `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` kullan.

---

## Özet ve Altın Kurallar

- **PACELC gerçeğini unutma:** Normal zamanda bile tutarlılığın bedeli gecikmedir; her veri için ihtiyacın kadar tutarlılık satın al.
- **Kullanıcıyı şaşırtma:** Read Replica kullanıyorsan mutlaka **Read-Your-Own-Writes (RYOW)** (kısa süreli Valkey sticky routing veya LSN token) uygula.
- **Nedenselliği koru:** Etkileşimli akışlarda (sohbet, yorum) **Causal Consistency**; finans ve stokta **Strong Consistency**; analitik ve sayaçlarda **Eventual Consistency** seç.
- **Eventual Consistency disiplin ister:** Transactional Outbox, Idempotency anahtarları ve `@Version` optimistik kilitleme olmadan dağıtık veri er ya da geç bozulur.

---

## Pratik Görev

Bir e-ticaret sisteminde kullanıcı profili ve teslimat adresleri PostgreSQL Primary'ye yazılıyor, yoğun okuma trafiği ise Read Replica'ya yönlendiriliyor. Kullanıcılar adres güncelledikten hemen sonra F5 yaptıklarında eski adresi gördüklerinden şikâyet ediyor.

**Görevin:**
1. Spring Boot 3.4+/4.0 içinde `AbstractRoutingDataSource` ve Java 21+ `ScopedValue` kullanarak `PRIMARY` / `REPLICA` yönlendirmesi yapan bir veri kaynağı yönlendiricisi yaz.
2. `AddressService.updateAddress()` metodu başarıyla commit olduktan sonra (`TransactionPhase.AFTER_COMMIT`), Valkey'de ilgili kullanıcı için 5 saniyelik `ryow:{userId}` anahtarı oluşturan `CausalReadTracker` bileşenini entegre et.
3. Bir entegrasyon testinde (Testcontainers + Valkey):
   - Yazma öncesi `GET /addresses` çağrısının `REPLICA` rotasına gittiğini,
   - `PUT /addresses` sonrası 5 saniye içinde yapılan `GET /addresses` çağrısının `PRIMARY` rotasına gittiğini,
   - 5 saniye dolduktan sonra trafiğin tekrar otomatik olarak `REPLICA` rotasına döndüğünü doğrula.

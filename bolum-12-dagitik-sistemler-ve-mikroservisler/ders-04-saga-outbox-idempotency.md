# Bölüm 12 — Ders 4: Dağıtık Transaction'lar: Saga, Transactional Outbox ve Idempotent Tüketiciler

Monolit günlerini bazen özlüyoruz, itiraf edelim. Tek bir `@Transactional` anotasyonu koyardın; sipariş tablosuna yaz, stoktan düş, ödemeyi kaydet — herhangi birinde hata mı çıktı? PostgreSQL tek bir `ROLLBACK` ile her şeyi hiç yaşanmamış gibi geri alırdı.

Sonra mikroservislere geçtik. Artık `OrderService` kendi PostgreSQL veritabanına, `InventoryService` kendi veritabanına, `PaymentService` ise bambaşka bir servise sahip. Ders 3'te kurduğumuz Kafka hattını düşün: Siparişi veritabanına kaydettin, tam `kafkaTemplate.send(...)` satırına geldiğinde Kubernetes pod'un OOMKill yedi (veya Kafka 2 saniyeliğine ulaşılamaz oldu). Sonuç? Veritabanında "Onaylandı" duran ama depoya, faturaya ve kargoya **asla bildirilmemiş** hayalet bir sipariş!

Bu meşhur kâbusa **Çift Yazma Sorunu (Dual-Write Problem)** denir. Bu derste dağıtık dünyada veri bütünlüğünü kaybetmeden nasıl yaşayacağımızı — **Transactional Outbox**, **Idempotent Tüketiciler** ve **Saga Deseni** üçlüsünü — 2027'nin modern Java ve Spring Boot pratikleriyle çözeceğiz.

---

## 1. 2PC Neden Öldü ve Çift Yazma (Dual-Write) Tuzağı

Eski kurumsal Java günlerinden gelenler *"XA / Two-Phase Commit (2PC) kullanalım!"* diyebilir. Ancak Ders 1'de gördüğümüz CAP ve PACELC fizik kuralları burada da acımasızdır: 2PC, tüm katılımcı veritabanlarında uzun süreli kilitler (locks) tutar, koordinatör çöktüğünde sistemi kilitler ve modern bulut mesaj broker'larının (Kafka, SQS) çoğu 2PC'yi desteklemez.

Çift yazma sorununa neden olan masum görünümlü ama tehlikeli kod şudur:

```java
@Transactional
public void placeOrder(OrderRequest req) {
    orderRepository.save(order);          // 1. PostgreSQL'e yaz (Transaction A)
    kafkaTemplate.send("orders", event);  // 2. Kafka'ya gönder (Ayrı sistem! Atomik DEĞİL!)
}
```

Burada iki korkunç senaryo vardır:
* **Senaryo A:** DB commit edilir, Kafka'ya gönderim başarısız olur → **Kayıp olay.**
* **Senaryo B:** Kafka'ya mesaj gider, ardından DB commit sırasında constraint hatası patlar → **Olmayan siparişin olayı yayınlandı!**

---

## 2. Transactional Outbox Deseni: Atomik Garanti

Çözüm şaşırtıcı derecede zariftir: **Aynı anda iki farklı sisteme yazma; sadece kendi veritabanına yaz!** Siparişi `orders` tablosuna kaydederken, yayınlayacağın olayı da **aynı ACID transaction içinde** `outbox_events` tablosuna yazarsın. Ya ikisi birden commit olur ya da ikisi birden geri alınır.

Ardından ayrı bir süreç — ya bir **Outbox Relay** (zamanlanmış iş) ya da **Debezium (Change Data Capture / CDC)** — PostgreSQL'in WAL (Write-Ahead Log) kayıtlarını okuyarak bu satırları Kafka'ya basar.

```text
                [ Tek Lokal ACID Transaction ]
               +-------------------------------+
OrderService ->| 1. INSERT INTO orders ...     |
               | 2. INSERT INTO outbox_events..|
               +---------------+---------------+
                               | (Commit!)
                               v
                  [ PostgreSQL WAL / Tablo ]
                               |
                (Debezium CDC veya Outbox Relay)
                               |
                               v
                        [ Apache Kafka ] ---> Tüketiciler (Idempotent!)
```

PostgreSQL'de `outbox_events` tablosu ve Spring Boot 3.4+/4.0 `JdbcClient` ile atomik yazım örneği:

```sql
CREATE TABLE outbox_events (
    id            UUID PRIMARY KEY,
    aggregate_id  UUID NOT NULL,
    event_type    VARCHAR(100) NOT NULL,
    payload       JSONB NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at  TIMESTAMPTZ
);
```

```java
package com.bible.order;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.UUID;

@Service
public class OutboxOrderService {

    private final JdbcClient jdbcClient;
    private final ObjectMapper objectMapper;

    public OutboxOrderService(JdbcClient jdbcClient, ObjectMapper objectMapper) {
        this.jdbcClient = jdbcClient;
        this.objectMapper = objectMapper;
    }

    @Transactional
    public UUID createOrder(UUID customerId, BigDecimal amount) throws Exception {
        UUID orderId = UUID.randomUUID();
        UUID eventId = UUID.randomUUID();

        // 1. İş verisini yaz
        jdbcClient.sql("INSERT INTO orders (id, customer_id, amount, status) VALUES (:id, :cid, :amt, 'PENDING')")
                .param("id", orderId)
                .param("cid", customerId)
                .param("amt", amount)
                .update();

        // 2. Olayı AYNI transaction içinde outbox tablosuna yaz
        String payload = objectMapper.writeValueAsString(
                new OrderCreatedPayload(eventId, orderId, customerId, amount));

        jdbcClient.sql("""
                INSERT INTO outbox_events (id, aggregate_id, event_type, payload)
                VALUES (:id, :aggId, 'OrderCreated', CAST(:payload AS jsonb))
                """)
                .param("id", eventId)
                .param("aggId", orderId)
                .param("payload", payload)
                .update();

        return orderId;
    }

    public record OrderCreatedPayload(UUID eventId, UUID orderId, UUID customerId, BigDecimal amount) {}
}
```

> **Mühendis Notu:** 2027'de Spring Boot projelerinde sıfırdan Outbox tablosu ve Relay yazmak zorunda değilsin! **Spring Modulith**'in dahili *Event Publication Registry* özelliği, `@Transactional` içindeki olayları otomatik olarak veritabanına kaydeder, dış broker'a (Kafka/RabbitMQ) güvenle aktarır ve başarısız olanları yeniden dener. Yüksek ölçekte ise **Debezium CDC** sıfır polling yüküyle altın standarttır.

---

## 3. Idempotent Tüketiciler: "Aynı Mesaj İki Kez Gelirse Ne Olur?"

Transactional Outbox sana **At-Least-Once (En az bir kez)** teslimat garantisi verir — *Exactly-Once* değil! Çünkü Relay mesajı Kafka'ya gönderip tam `published_at` alanını güncelleyecekken çökerse, yeniden başladığında aynı mesajı bir kez daha gönderir.

Bu yüzden her tüketici **Idempotent** (eşgüçlü) olmak zorundadır: Aynı `eventId` 1 kez de gelse, 5 kez de gelse sonuç birebir aynı olmalıdır (müşterinin kartından iki kez para çekilmemeli, puan iki kez eklenmemelidir).

En temiz ve güvenilir desen, tüketicinin kendi veritabanında bir `processed_events` tablosu tutup PostgreSQL'in `ON CONFLICT DO NOTHING` atomik kontrolünü kullanmaktır:

```java
package com.bible.loyalty;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;

@Service
public class IdempotentLoyaltyService {

    private final JdbcClient jdbcClient;

    public IdempotentLoyaltyService(JdbcClient jdbcClient) {
        this.jdbcClient = jdbcClient;
    }

    @Transactional
    public void awardPointsOnce(UUID eventId, UUID customerId, int points) {
        // Atomik tekillik kontrolü: Bu eventId daha önce işlendiyse 0 döner
        int inserted = jdbcClient.sql("""
                INSERT INTO processed_events (event_id, processed_at)
                VALUES (:eventId, now())
                ON CONFLICT (event_id) DO NOTHING
                """)
                .param("eventId", eventId)
                .update();

        if (inserted == 0) {
            return; // Zaten işlenmiş, sessizce ve güvenle çık!
        }

        // Aynı transaction içinde iş mantığını uygula
        jdbcClient.sql("""
                UPDATE customer_wallets
                SET points = points + :points
                WHERE customer_id = :customerId
                """)
                .param("points", points)
                .param("customerId", customerId)
                .update();
    }
}
```

> **Altın Kural:** Dağıtık bir sistemde *"Kafka'da `enable.idempotence=true` açtım, bana çift mesaj gelmez"* diyen mühendis, er ya da geç gece 03:00'te çift çekilmiş kredi kartı iadelerini elle düzeltir. Ağ hataları, consumer rebalance'ları ve retry'lar yüzünden **tüketici tarafında iş mantığı idempotency'si her zaman zorunludur**.

---

## 4. Saga Deseni: Dağıtık İş Akışları ve Telafi (Compensation)

Birden fazla mikroservisi kapsayan bir iş sürecin varsa (ör. Sipariş Oluştur → Stok Rezerve Et → Ödeme Al → Kargoya Ver) ve 3. adımda ödeme reddedilirse ne yapacaksın? Veritabanı `ROLLBACK` yapamazsın çünkü ilk iki adım çoktan commit edildi.

İşte **Saga Deseni**, uzun süren bir dağıtık işlemi, her biri kendi lokal ACID transaction'ına sahip adımlara böler. Bir adım başarısız olduğunda, önceki adımları geri alan **Telafi İşlemleri (Compensating Transactions)** çalıştırır (ör. `ReleaseStock`, `CancelOrder`).

Saga'yı uygulamanın iki yolu vardır:

| Kriter | Koreografi (Choreography) | Orkestrasyon (Orchestration) |
| :--- | :--- | :--- |
| **Koordinasyon** | Merkezi yönetici yok; servisler birbirinin olaylarını dinler | Merkezi bir Saga Orkestratörü (ör. `OrderSaga` veya Temporal) adımları yönetir |
| **Bağımlılık** | Gevşek bağlı (decoupled), az sayıda adım için çok sade | Orkestratör adımları bilir ama servisler birbirini bilmez |
| **Görünürlük** | 4+ adımdan sonra akışı takip etmek kâbusa döner | Tek bir yerden siparişin hangi aşamada olduğu net görülür |
| **İdeal Kullanım** | 2–3 servisli basit akışlar | 4+ servisli, dallanan, karmaşık finansal veya sipariş akışları |

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Telafi İşleminin Başarısız Olabileceğini Unutmak:** `ReleaseStock` çağrısı da ağ hatası alabilir! Telafi işlemleri mutlaka **idempotent** olmalı ve başarıya ulaşana kadar (retry + DLT) tekrarlanmalıdır.
2. **İzolasyon Eksikliğini (Dirty Read) Görmezden Gelmek:** Saga'larda ACID'deki **I (Isolation)** yoktur. Sipariş `PENDING` durumundayken henüz ödeme tamamlanmamıştır. Bu sürede başka bir akışın o siparişi kargoya vermesini engellemek için **Semantic Lock** (durum alanı: `PENDING` → `APPROVED` / `CANCELLED`) kullanmalısın.
3. **Outbox Tablosunu Temizlemeyi Unutmak:** Günde 1 milyon olay yazılan bir `outbox_events` tablosunu temizlemezsen 3 ay sonra PostgreSQL'in şişer ve sorgular sürünür. Yayınlanmış eski kayıtları düzenli olarak sil (veya PostgreSQL partition'larıyla düşür).
4. **3 Adımlık İş İçin Ağır Orkestratör Kurmak (veya 10 Adımlık İşe Koreografi Dayatmak):** Basit bir "sipariş → puan ekle" akışı için koca bir orkestrasyon motoru kurma; ama 8 servisli bir sigorta poliçesi onay sürecini de koreografiyle olay çorbasına çevirme.

---

## Özet ve Altın Kurallar

* **Çift yazmadan (Dual-Write) kaçın:** Veritabanı ve mesaj broker'ına aynı anda güvenle yazmanın yolu **Transactional Outbox** (veya Spring Modulith Event Publication Registry / Debezium CDC) kullanmaktır.
* **Her tüketiciyi Idempotent tasarla:** `eventId` üzerinden `processed_events` (`ON CONFLICT DO NOTHING`) kontrolüyle çift teslimatları zararsız hale getir.
* **Saga ile geri alma değil, telafi (compensation) tasarla:** Commit edilmiş lokal transaction'ları iş kurallarıyla geri al (`CancelOrder`, `RefundPayment`).
* **Semantic Lock kullan:** Saga devam ederken ara durumdaki verileri `PENDING` gibi açık durumlarla koru.

---

## Pratik Görev

Spring Boot 3.4+, **PostgreSQL (Testcontainers)** ve `JdbcClient` kullanarak uçtan uca bir **Outbox + Idempotent Tüketici** mini senaryosu kodla:
1. `OutboxOrderService.createOrder(...)` metodunu yaz; aynı `@Transactional` içinde hem `orders` hem `outbox_events` tablosuna kayıt atsın.
2. `IdempotentLoyaltyService.awardPointsOnce(eventId, customerId, points)` metodunu yaz.
3. Bir JUnit 5 entegrasyon testinde, aynı `eventId` ile `awardPointsOnce` metodunu **art arda 3 kez** (hatta Virtual Threads ile eşzamanlı olarak!) çağır ve müşterinin puanının yalnızca **1 kez** arttığını doğrula.

Bir sonraki ve bölümümüzün son dersinde, tüm bu dağıtık parçalar birbirine bağlandığında yaşanacak yavaşlık, kopma ve fırtınalara karşı zırhımızı kuşanacağız: **Dayanıklılık Desenleri: Resilience4j ile Circuit Breaker, Retry, Bulkhead ve Timeout**.

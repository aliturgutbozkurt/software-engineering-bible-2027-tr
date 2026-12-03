# Bölüm 12 — Ders 3: Mesaj Kuyrukları ve Event Streaming: Apache Kafka, Spring Kafka ve RabbitMQ

Ders 2'de servisler arasındaki o ölümcül senkron zincirleri kırıp Event-Driven (Olay Güdümlü) dünyaya adım attık. Şimdi kaçınılmaz soru kapıda: *"Bu olayları servisler arasında hangi boru hattıyla taşıyacağım? RabbitMQ mu, Apache Kafka mı?"*

İkisini birbirine karıştırmak, kargo şirketi ile noter defterini aynı kefeye koymaya benzer. **RabbitMQ** bir kargo şirketidir: Paketi alıcısına ulaştırır, "teslim aldım" imzasını (ACK) görür ve paketi depodan siler. **Apache Kafka** ise tarihsel bir noter defteridir (append-only log): Olayları kronolojik olarak yazar, kim okursa okusun silmez; yarın yeni bir ekip gelip *"Bana son 7 günün tüm sipariş olaylarını baştan oynat"* dediğinde hepsini sırayla tekrar okutabilir.

Bu derste iki devin 2027 mimarisini (ZooKeeper'sız **Kafka 4.0 KRaft** ve Quorum Queues destekli **RabbitMQ 4.0**) karşılaştıracak, ardından **Spring Kafka** ile üretime hazır, hataya dayanıklı bir olay hattı kuracağız.

---

## 1. İki Farklı Felsefe: Akıllı Broker vs. Dağıtık Log

İki teknoloji arasındaki en temel fark, zekânın nerede yaşadığıdır:

* **RabbitMQ (Akıllı Broker, Sade Tüketici):** Mesaj önce bir *Exchange*'e gider. Exchange, karmaşık yönlendirme kurallarına (Direct, Topic, Fanout, Headers) bakarak mesajı ilgili *Queue*'lara dağıtır. Broker mesajı tüketiciye iter (push) ve tüketici `ACK` gönderdiği an mesaj kuyruktan silinir.
* **Apache Kafka (Sade Broker, Akıllı Tüketici):** Kafka karmaşık yönlendirme yapmaz; mesajları **Topic** içindeki **Partition**'lara (bölümlere) yalnızca sonuna ekleyerek yazar. Tüketiciler (Consumer Groups) kendi kaldıkları satır numarasını (**offset**) takip ederek mesajları kendi hızlarında çeker (pull).

```text
[ RABBITMQ: Akıllı Broker — Teslim Et & Sil ]
Producer --> [ Exchange (Routing) ] --+--> [ Queue A ] --(push)--> Consumer A (ACK -> Sil!)
                                      +--> [ Queue B ] --(push)--> Consumer B (ACK -> Sil!)

[ APACHE KAFKA: Dağıtık Log — Yaz & Sakla ]
Producer --(key: orderId)--> [ Topic: orders.placed ]
                               | Partition 0: [0][1][2][3][4] <-- Group: Loyalty (offset=4)
                               | Partition 1: [0][1][2][3]    <-- Group: Analytics (offset=1)
```

> **Mühendis Notu:** 2027 itibarıyla Apache Kafka 4.0'da **ZooKeeper tamamen tarih oldu**; Kafka artık kendi dahili mutabakat protokolü olan **KRaft** ile çok daha sade ve hızlı çalışıyor. RabbitMQ 4.0 cephesinde ise klasik mirrored kuyruklar kalktı; yüksek erişilebilirlik için Raft tabanlı **Quorum Queues** ve yüksek hacimli tekrar okuma (replay) ihtiyacı için **RabbitMQ Streams** standart haline geldi.

---

## 2. Spring Kafka ile Üretime Hazır Producer, Consumer ve Non-Blocking Retry

Kafka'da iki kritik kural vardır:
1. **Sıralama yalnızca tek bir Partition içinde garanti edilir.** Aynı siparişe ait `OrderPlaced` ve `OrderCancelled` olaylarının ters sırada işlenmesini istemiyorsan, mesajın anahtarı (**key**) olarak mutlaka `orderId` kullanmalısın. Kafka aynı key'i hep aynı partition'a yollar.
2. **Zehirli Mesaj (Poison Pill) partition'ı kilitlememelidir.** Bir mesaj bozuksa veya veritabanı 5 saniye koptuysa, aynı consumer thread'ini sonsuza kadar bloklamak yerine **Non-Blocking Retry** ve **Dead Letter Topic (DLT)** kullanmalısın.

Önce `application.yml` ayarlarımızda veri kaybını sıfırlayan (`acks: all`) ve **OpenTelemetry** iz takibini açan 2027 üretim yapılandırmasını tanımlayalım:

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      acks: all # Lider + tüm senkron replikalar (ISR) onaylamadan dönme
      properties:
        enable.idempotence: true # Ağ retry'ında çift mesajı engelle
    consumer:
      group-id: loyalty-service
      auto-offset-reset: earliest
      enable-auto-commit: false # Offset'i Spring Kafka kontrollü commit etsin
    template:
      observation-enabled: true # OpenTelemetry traceparent otomatik yayılır
    listener:
      observation-enabled: true
      ack-mode: record
```

Şimdi Spring Kafka ile olay yayınlayan Producer'a bakalım. Partition key olarak `event.orderId().toString()` verdiğimize dikkat et:

```java
package com.bible.order.messaging;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

public record OrderPlacedEvent(
        UUID orderId,
        UUID customerId,
        BigDecimal totalAmount,
        Instant occurredAt
) {}

@Component
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderPlacedEvent> kafkaTemplate;

    public OrderEventPublisher(KafkaTemplate<String, OrderPlacedEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(OrderPlacedEvent event) {
        // Key = orderId -> Aynı siparişin tüm olayları aynı partition'a ve sırayla gider!
        kafkaTemplate.send("orders.placed", event.orderId().toString(), event);
    }
}
```

Tüketici tarafında ise Spring Kafka'nın en sevilen süper gücü olan **`@RetryableTopic`** devreye girer. Bir hata oluştuğunda ana partition'ı tıkamadan mesajı sırayla `orders.placed-retry-0`, `orders.placed-retry-1` topic'lerine aktarır; tüm denemeler başarısız olursa `orders.placed-dlt` (Dead Letter Topic) içine atıp alarm üretir:

```java
package com.bible.loyalty.messaging;

import com.bible.order.messaging.OrderPlacedEvent;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.kafka.annotation.DltHandler;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.annotation.RetryableTopic;
import org.springframework.kafka.retrytopic.DltStrategy;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.retry.annotation.Backoff;
import org.springframework.stereotype.Component;

@Component
public class LoyaltyOrderConsumer {

    private static final Logger log = LoggerFactory.getLogger(LoyaltyOrderConsumer.class);

    @RetryableTopic(
            attempts = "4",
            backoff = @Backoff(delay = 2000, multiplier = 2.0), // 2s, 4s, 8s
            dltStrategy = DltStrategy.FAIL_ON_ERROR,
            exclude = { IllegalArgumentException.class } // İş kuralı hatasını boşuna tekrar deneme!
    )
    @KafkaListener(topics = "orders.placed", groupId = "loyalty-service")
    public void consume(OrderPlacedEvent event,
                        @Header(KafkaHeaders.RECEIVED_PARTITION) int partition) {
        log.info("Puan hesaplanıyor. orderId={}, partition={}", event.orderId(), partition);
        // İş mantığı (Ders 4'te idempotent yapmayı göreceğiz!)
    }

    @DltHandler
    public void handleDlt(OrderPlacedEvent event,
                          @Header(KafkaHeaders.EXCEPTION_MESSAGE) String errorMessage) {
        log.error("Mesaj DLT'ye düştü! orderId={}, hata={}", event.orderId(), errorMessage);
        // Operasyon ekibine alert gönder veya inceleme tablosuna kaydet
    }
}
```

> **Altın Kural:** Kafka'da bir Consumer Group içinde aynı anda çalışabilecek maksimum tüketici sayısı, o topic'in **partition sayısı kadardır**. 4 partition'lı bir topic için 12 Kubernetes pod'u açarsan, 8 pod kahve içip boş boş oturur! Ölçekleme stratejini partition sayısıyla birlikte planla.

---

## 3. Kafka mı, RabbitMQ mu? (2027 Karar Tablosu)

İkisi de harika araçlar ama yanlış yere koyduğunda başına bela olurlar. İşte karar rehberin:

| Özellik | Apache Kafka (4.0 KRaft) | RabbitMQ (4.0 Quorum) |
| :--- | :--- | :--- |
| **Temel Model** | Dağıtık, kalıcı olay günlüğü (Event Log) | Akıllı mesaj yönlendirici (Message Broker) |
| **Tekrar Oynatma (Replay)** | Doğal özelliği (offset'i geri sar, tekrar oku) | Klasik kuyrukta yok (Streams eklentisi gerekir) |
| **Verim (Throughput)** | Çok yüksek (saniyede milyonlarca mesaj) | Orta-Yüksek (on binlerce mesaj/sn) |
| **Karmaşık Yönlendirme** | Zayıf (topic bazlı) | Çok güçlü (wildcard topic, headers, priority) |
| **Mesaj Önceliği (Priority)** | Yok (FIFO per partition) | Var (Priority Queues) |
| **İdeal Kullanım Alanı** | Event Streaming, CDC, analitik, mikroservis olay omurgası, denetim izi | Arka plan iş kuyrukları (PDF üret, e-posta at), karmaşık yönlendirme, RPC |

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Key Vermeden Mesaj Atmak:** `kafkaTemplate.send("orders", event)` yazıp key'i boş bırakırsan, aynı siparişin "Oluşturuldu" ve "İptal Edildi" olayları farklı partition'lara düşer. "İptal" olayı "Oluşturuldu"dan önce işlenir ve sisteminde hayalet siparişler ürer.
2. **Sadece Kafka'yı Bildiği İçin Her Yerde Kafka Kullanmak:** Günde 5.000 adet "şifre sıfırlama e-postası" göndermek için 3 broker'lı Kafka kümesi yönetmek, markete gitmek için tır kiralamaktır. Basit görev kuyruklarında RabbitMQ (hatta düşük hacimde PostgreSQL tabanlı kuyruk) çok daha az operasyonel yük getirir.
3. **Auto-Commit Tuzağı:** `enable-auto-commit: true` bırakırsan, consumer mesajı alıp henüz veritabanına yazamadan çöktüğünde Kafka o mesajı "işlendi" sayar ve veri sessizce kaybolur.
4. **Dead Letter Topic'i (DLT) "Çöplük" Yapmak:** Mesajları DLT'ye atıp kimsenin bakmadığı bir topic'te unutmak, hataları halının altına süpürmektir. DLT uzunluğu (lag) her zaman Grafana/Prometheus alarmına bağlı olmalıdır.

---

## Özet ve Altın Kurallar

* **İş kuyruğu ve karmaşık yönlendirme için RabbitMQ;** yüksek hacimli olay akışı, çoklu tüketici ve geçmişi tekrar oynatma (replay) için **Apache Kafka** seç.
* **Sıralama istiyorsan Partition Key şart:** Aynı varlığa ait olaylar (ör. `orderId`, `userId`) mutlaka aynı key ile yayınlanmalıdır.
* **Zehirli mesajlara karşı `@RetryableTopic` + DLT kullan:** Tek bir bozuk kayıt yüzünden milyonluk sipariş akışını tıkama.
* **At-least-once (en az bir kez) teslimata hazır ol:** Mesaj broker'ları ağ dalgalanmalarında aynı mesajı iki kez gönderebilir — bunu güvenli yönetmenin yolunu bir sonraki derste göreceğiz.

---

## Pratik Görev

Spring Boot 3.4+, **Spring Kafka** ve **Testcontainers (`KafkaContainer`)** kullanarak yerel ortamında küçük bir "Fatura Oluşturma" tüketici hattı kur:
1. `orders.placed` topic'ine `orderId` key'i ile 5 adet `OrderPlacedEvent` gönderen bir `OrderEventPublisher` yaz.
2. `@RetryableTopic` kullanarak 3 deneme sonunda hâlâ `TransientDatabaseException` fırlatan bir olayı yakalayıp `orders.placed-dlt` topic'ine düşüren `InvoiceConsumer` ve `@DltHandler` metotlarını implemente et.
3. Bir entegrasyon testiyle, bozuk mesaj DLT'ye düşerken diğer 4 sağlıklı siparişin hiç tıkanmadan işlendiğini doğrula.

Bir sonraki derste bu olayların en çetin sınavına geçiyoruz: Veritabanına yazarken broker çökerse ne olur? **Dağıtık Transaction'lar: Saga, Transactional Outbox ve Idempotent Tüketiciler**.

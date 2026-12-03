# Bölüm 24 — Ders 2: Vaka Analizi 1: Küresel Mesajlaşma ve Bildirim Platformu Tasarımı

Yılbaşı gecesi saat 23:59:58. Dünyanın yarısı aynı iki saniyede "Mutlu yıllar!" mesajı atarken, telefonuna hem 14 grup mesajı hem de bankadan "Kartınızla harcama yapıldı" OTP bildirimi aynı anda düşüyor. Eğer bir mesajlaşma ve bildirim platformu tasarlıyorsan, yılbaşı gecesi veya büyük bir derbi golü anı senin gerçek sınavındır: **Milyonlarca açık TCP/QUIC bağlantısını ayakta tutmak, mesajları doğru sırayla ve kayıpsız iletmek, üstelik kullanıcının telefonunu aynı bildirimle 5 kez titretmemek!**

Ders 1'de kurduğumuz dört adımlı sistem tasarımı çerçevesini (Kapsam → Kapasite → Mimari → Darboğaz) şimdi ilk büyük vaka analizimizde sahaya indiriyoruz.

## 1. Kapsam ve Kapasite: "Sadece Bir Chat Uygulaması" Neden Zor?

Masaya oturduğumuzda önce kapsamı çiziyoruz:
- **Fonksiyonel:** Bire bir (1:1) ve grup sohbeti (en fazla 500 kişi), okundu/iletildi bilgisi, çevrimiçi durum (presence) ve çevrimdışı kullanıcılar için çok kanallı bildirim (Push, E-posta, SMS).
- **Fonksiyonel Olmayan (NFR):**
  - `p99` mesaj iletim gecikmesi: aynı bölgede `< 150 ms`, kıtalar arası `< 400 ms`.
  - **Kayıpsız teslimat (At-Least-Once + istemci tekilleştirme):** Mesaj asla kaybolmaz, çift görünmez.
  - **Yüksek erişilebilirlik:** `%99,99` (yılda en fazla ~52 dakika kesinti).

Peçete arkası hesabımızı yapalım:
- **50 milyon DAU**, aynı anda **10 milyon eşzamanlı açık bağlantı**.
- Kullanıcı başına günde 40 mesaj → günde `2 milyar mesaj` → ortalama `~20.000 mesaj/sn`, yılbaşı/derbi tepe yükü (5x–10x) → **`200.000 mesaj/sn`**.
- **Bağlantı belleği:** Java 21–25 LTS Virtual Threads + Netty/HTTP/3 (WebSocket/WebTransport) kullanan optimize bir Gateway düğümü, bağlantı başına ~15–20 KB bellek harcar. 250.000 eşzamanlı bağlantı tek bir 16 GB RAM'li düğüme rahatça sığar. 10 milyon eşzamanlı bağlantı için **~50–60 Stateful Gateway düğümü** (yedeklilikle) yeterlidir.

## 2. Yüksek Seviye Mimari: Stateful Gateway ve Akıllı Yönlendirme

Klasik REST API'lerden farklı olarak mesajlaşma platformunun kalbi **stateful (durumlu)** WebSocket/WebTransport katmanıdır; ancak iş mantığını **stateless** tutmak hayati önem taşır.

```text
[Mobil / Web (HTTP/3 + WebSocket)]
        |
        v
[L4 Load Balancer (Anycast / Envoy)]
        |
        v
+----------------------------------+       +---------------------------+
|  Connection Gateway (Stateful)   | <---> |  Session / Presence Store |
|  (Java 25 + Virtual Threads)     |       |  (Redis / Valkey Cluster) |
+----------------------------------+       +---------------------------+
        | (gRPC / Kafka)
        v
+----------------------------------+       +---------------------------+
|   Chat & Routing Service         | ----> | Message Store (ScyllaDB / |
|   (Spring Boot 4.0 - Stateless)  |       | Partitioned PostgreSQL)   |
+----------------------------------+       +---------------------------+
        | (Kullanıcı çevrimdışıysa)
        v
+----------------------------------+       +---------------------------+
| Notification Orchestrator        | ----> | Priority Queues (Kafka)   |
| (Tercih, Rate Limit, Dedup)      |       | [P0: OTP] [P1: Chat] [P2] |
+----------------------------------+       +---------------------------+
                                                   |
                                      +------------+------------+
                                      v            v            v
                                  [APNs/FCM]     [SMS]       [Email]
```

Akış şöyle işler:
1. Ali uygulamayı açtığında en yakın bölgedeki **Connection Gateway** düğümüne (`gw-eu-14`) bağlanır. Gateway, Redis/Valkey kümesine `session:ali -> gw-eu-14` kaydını 60 saniyelik TTL ile yazar ve istemci her 25 saniyede bir hafif bir `heartbeat` gönderir.
2. Ali, Ayşe'ye mesaj attığında `Chat Service` mesajı önce **kalıcı veritabanına** yazar (yazmadan önce "iletildi" demek günah!), ardından Redis'ten Ayşe'nin hangi Gateway'de olduğunu sorgular.
3. Ayşe `gw-eu-07` üzerinde çevrimiçiyse mesaj doğrudan o düğüme yönlendirilir ve WebSocket üzerinden itilir. Çevrimdışıysa olay, **Notification Orchestrator** kuyruğuna düşer.

> **Altın Kural:** Bağlantıyı tutan katmanla (Connection Gateway) iş mantığını çalıştıran katmanı (Chat Service) mutlaka ayır. İş mantığına günde 10 kez deployment yaptığında 10 milyon kullanıcının soketini koparmak istemezsin!

## 3. Mesaj Sıralaması, Tekilleştirme ve Modern Java İmplementasyonu

Dağıtık sistemlerde iki sunucunun saati (NTP) milisaniyelerle de olsa kayabilir. Bu yüzden mesajları `created_at` zaman damgasına göre sıralamak sohbetin kronolojisini bozar. Çözüm: **Zaman sıralı 64-bit dağıtık ID (Snowflake / TSID / UUIDv7)** kullanmak ve aynı sohbet (`conversation_id`) içindeki mesajları Kafka'da aynı partition'a yönlendirmektir.

İstemci, zayıf metro internetinde "Gönder" tuşuna bastığında yanıt zaman aşımına uğrarsa aynı mesajı `clientMessageId` (idempotency key) ile tekrar yollar. Sunucu bunu yakalayıp çift kayıt oluşturmaz:

```java
import io.micrometer.observation.annotation.Observed;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.Instant;
import java.util.UUID;

@Service
public class MessageDispatchService {

    private final MessageRepository messageRepository;
    private final SessionDirectory sessionDirectory;
    private final GatewayPushClient gatewayPushClient;
    private final KafkaTemplate<String, NotificationEvent> kafkaTemplate;

    public MessageDispatchService(
            MessageRepository messageRepository,
            SessionDirectory sessionDirectory,
            GatewayPushClient gatewayPushClient,
            KafkaTemplate<String, NotificationEvent> kafkaTemplate) {
        this.messageRepository = messageRepository;
        this.sessionDirectory = sessionDirectory;
        this.gatewayPushClient = gatewayPushClient;
        this.kafkaTemplate = kafkaTemplate;
    }

    public record SendMessageCommand(
            UUID clientMessageId, // İstemci kaynaklı idempotency anahtarı
            String conversationId,
            String senderId,
            String recipientId,
            String body) {}

    public sealed interface DeliveryOutcome permits DeliveryOutcome.PushedLive,
            DeliveryOutcome.QueuedForNotification,
            DeliveryOutcome.DuplicateIgnored {
        record PushedLive(long messageId, String gatewayNode) implements DeliveryOutcome {}
        record QueuedForNotification(long messageId, String priorityTopic) implements DeliveryOutcome {}
        record DuplicateIgnored(long existingMessageId) implements DeliveryOutcome {}
    }

    @Observed(name = "chat.dispatch")
    @Transactional
    public DeliveryOutcome dispatch(SendMessageCommand cmd) {
        // 1. Idempotency kontrolü: Aynı clientMessageId daha önce işlendi mi?
        var existing = messageRepository.findByClientMessageId(cmd.clientMessageId());
        if (existing.isPresent()) {
            return new DeliveryOutcome.DuplicateIgnored(existing.get().messageId());
        }

        // 2. Zaman sıralı dağıtık ID (TSID / Snowflake) üret ve kalıcı kaydet
        long messageId = TsidGenerator.nextId();
        var saved = messageRepository.save(new MessageEntity(
                messageId, cmd.clientMessageId(), cmd.conversationId(),
                cmd.senderId(), cmd.recipientId(), cmd.body(), Instant.now()));

        // 3. Alıcı çevrimiçi mi? Pattern matching ile temiz yönlendirme
        return switch (sessionDirectory.findActiveGateway(cmd.recipientId())) {
            case SessionLookup.Online(String gatewayNode) -> {
                gatewayPushClient.pushAsync(gatewayNode, saved);
                yield new DeliveryOutcome.PushedLive(messageId, gatewayNode);
            }
            case SessionLookup.Offline() -> {
                var event = new NotificationEvent(messageId, cmd.recipientId(), "CHAT_MSG", cmd.body());
                // Aynı kullanıcı bildirimleri sırayı korusun diye key = recipientId
                kafkaTemplate.send("notifications.p1.chat", cmd.recipientId(), event);
                yield new DeliveryOutcome.QueuedForNotification(messageId, "notifications.p1.chat");
            }
        };
    }
}
```

## 4. Çok Kanallı Bildirim Motoru: Öncelik Kuyrukları ve Kanal Matrisi

Çevrimdışı kullanıcıya bildirim atarken yapılan en büyük hata, **tüm bildirimleri tek bir Kafka topic'ine atmaktır**. Pazarlama ekibi 5 milyon kullanıcıya "Hafta sonu indirimi!" bildirimi gönderdiğinde, bankacılık girişindeki 2FA/OTP SMS'i o 5 milyonluk kuyruğun arkasına düşerse kullanıcılar sisteme giremez!

Bu yüzden bildirim motoru mutlaka **öncelik izoleli kuyruklar** ve kanal bazlı koruma ile çalışır:

| Kanal | Tipik Gecikme | Maliyet | Birincil Kullanım | Kritik Risk & Önlem |
| :--- | :--- | :--- | :--- | :--- |
| **WebSocket / WebTransport** | `10 – 150 ms` | Çok düşük | Çevrimiçi anlık mesaj | Kopma fırtınası → Jitter'lı reconnect |
| **Mobile Push (APNs / FCM)** | `200 ms – 2 sn` | Düşük | Çevrimdışı chat / uyarı | Token geçersizleşmesi → Otomatik temizlik |
| **SMS (Twilio / Yerel Operatör)** | `1 – 5 sn` | Yüksek (FinOps!) | Kritik OTP / güvenlik | SMS pumping saldırısı → Sıkı rate limit |
| **E-posta (SES / Postmark)** | `2 – 30 sn` | Çok düşük | Özet, fatura, pazarlama | Spam skoru düşüşü → Ayrı IP havuzu |

> **Mühendis Notu:** Bildirim motorunda mutlaka kullanıcı bazlı **Rate Limiter + Sessiz Saatler (Quiet Hours)** filtresi koy. Bir grupta 1 saniyede 30 mesaj atıldığında kullanıcıya 30 ayrı Push göndermek yerine, 2 saniyelik bir pencereyle bunları tek bir *"Grup X: 30 yeni mesaj"* bildiriminde birleştir (coalescing). Hem kullanıcıyı delirtmezsin hem APNs/FCM kotanı korursun.

## Gerçek Hayatta Ne Zaman Patlar?

- **Yeniden Bağlanma Fırtınası (Thundering Herd):** Bir Gateway düğümü veya bölge düştüğünde 500.000 istemci aynı milisaniyede tekrar bağlanmaya çalışır ve ayakta kalan düğümleri de domino taşı gibi devirir. *Çözüm:* İstemcide zorunlu **Exponential Backoff + Full Jitter** (rastgele gecikme).
- **Dev Grup Fan-Out Patlaması:** 500 kişilik grupta her mesaj için 500 ayrı satır kopyalamak (fan-out-on-write) yazma hızını çökertir. Küçük sohbetlerde mesajı kullanıcı kutularına dağıt, büyük gruplarda tek bir `group_messages` tablosuna yazıp okuma anında çek (fan-out-on-read / hibrit yaklaşım).
- **Presence (Çevrimiçi) Fırtınası:** 10 milyon kullanıcının "son görülme" bilgisini her 5 saniyede bir tüm arkadaş listesine broadcast etmek ağ trafiğinin %80'ini yer. *Çözüm:* Presence bilgisini sadece kullanıcının o an ekranında açık olan sohbetler için abonelik (lazy subscription) ile çek.
- **Üçüncü Parti Sağlayıcı Yavaşlaması:** SMS sağlayıcısı 10 saniye yanıt vermediğinde tüketici thread'leri tıkanır. Her kanalın kendi izole Kafka consumer grubu ve Resilience4j Circuit Breaker'ı olmalı; birincil SMS sağlayıcı düşerse otomatik ikincile (failover) geçmeli.

## Özet ve Altın Kurallar

- **Stateful Gateway ile Stateless İş Mantığını Ayır:** Soketleri tutan katman ince ve uzun ömürlü, iş kuralları bağımsız ve hızla dağıtılabilir olmalı.
- **Önce Kalıcı Yaz, Sonra İlet:** Mesajı veritabanına güvenle yazmadan WebSocket'ten basmak veri kaybına davetiye çıkarır.
- **Idempotency + TSID/UUIDv7 Şart:** Ağ tekrar gönderir, sunucu saatleri kayar; sıralama ve tekilleştirme protokolün parçasıdır.
- **Bildirimleri Önceliklendir ve İzole Et:** Pazarlama kampanyası asla kritik OTP veya canlı sohbet bildirimini yavaşlatmamalı.

## Pratik Görev

Bir önceki derste kullandığın kapasite hesabını bu derse uygula ve aşağıdaki senaryoyu çöz:

1. Sisteminde **20.000 kişilik** bir "Duyuru Kanalı" açılmak isteniyor. Bir yönetici mesaj attığında bu mesajı 20.000 kişiye iletirken **fan-out-on-write** mı yoksa **fan-out-on-read** mi seçersin? Nedenini 3 maddeyle açıkla.
2. Yukarıdaki `MessageDispatchService` örneğine, bir kullanıcıya aynı sohbetten **5 saniye içinde en fazla 1 Push bildirimi** gönderilmesini sağlayan (coalescing / rate limit) bir Redis tabanlı koruma katmanı (`SET notif:cooldown:{userId}:{convId} 1 EX 5 NX`) ekleyen Java metodunu yaz.

Sıradaki derste işin içine gerçek para giriyor: **Vaka Analizi 2 — Yüksek Trafikli E-Ticaret ve Ödeme Sistemi (Çifte Çekim Olmadan!)**. Hazırsan kasayı açalım!

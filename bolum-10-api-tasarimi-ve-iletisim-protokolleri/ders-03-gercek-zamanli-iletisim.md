# Bölüm 10 — Ders 3: Gerçek Zamanlı İletişim: WebSockets, Server-Sent Events (SSE) ve WebRTC

Çocukken uzun araba yolculuklarında arka koltuktan iki dakikada bir "Geldik mi? Geldik mi? Peki şimdi geldik mi?" diye sormuşsunuzdur. İşte klasik HTTP'de **short polling** (istemcinin her 2 saniyede bir `GET /notifications` atması) tam olarak budur. 100 kullanıcınız varken şirin görünür; 50.000 eşzamanlı kullanıcıya ulaştığınızda saniyede 25.000 boş istek sunucunuzu ve veritabanınızı eritir, bulut faturanız roket gibi fırlar.

Ders 1 ve Ders 2'de klasik istek-yanıt (request-response) dünyasını —REST, GraphQL ve gRPC— inceledik. Ancak 2027'nin modern uygulamaları artık beklemiyor: Bir yapay zekâ asistanı cevabı kelime kelime akıtıyor, kurye haritada canlı ilerliyor, borsa tahtası milisaniyede güncelleniyor ya da iki kişi tarayıcıdan yüksek kaliteli görüntülü görüşme yapıyor. Sunucunun "Hey, yeni bir şey oldu!" diyerek inisiyatif alması gereken bu dünyada üç büyük oyuncu sahneye çıkar: **SSE**, **WebSockets** ve **WebRTC**. Gelin her birinin ne zaman hayat kurtardığına ve ne zaman başınıza iş açacağına yakından bakalım.

---

## Server-Sent Events (SSE): Basitliğin ve Yapay Zekâ Çağının Kralı

Birçok geliştirici "gerçek zamanlı" kelimesini duyar duymaz refleks olarak WebSockets'a koşar. Oysa senaryoların yaklaşık %70'inde —bildirim akışı, canlı skor, sipariş durumu takibi, ilerleme çubuğu ve özellikle **LLM/AI token streaming**— veri sadece **sunucudan istemciye** (tek yönlü) akar. İşte bu noktada **Server-Sent Events (SSE)** sessiz bir dahidir.

SSE ayrı bir protokol değildir; düpedüz standart HTTP (`Content-Type: text/event-stream`) üzerinden çalışır. Kurumsal güvenlik duvarlarından ve proxy'lerden sorunsuz geçer, tarayıcının yerleşik `EventSource` API'si bağlantı koptuğunda otomatik yeniden bağlanır ve `Last-Event-ID` başlığıyla kaldığı yerden devam eder. Üstelik HTTP/2 ve HTTP/3 ile eski "domain başına 6 bağlantı" sınırı da tarihe karıştı.

2027'de **Spring AI** ile bir yapay zekâ ajanının yanıtını istemciye anlık akıtmak ya da **MCP (Model Context Protocol)** üzerinden olay akışı sunmak Spring Boot'ta birkaç satırlık tertemiz bir koddur:

```java
@RestController
@RequestMapping("/api/v1/assistant")
public class AiStreamController {

    private final ChatClient chatClient;

    public AiStreamController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping(path = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> streamAnswer(@RequestParam String prompt) {
        return chatClient.prompt()
            .user(prompt)
            .stream()
            .content()
            .map(token -> ServerSentEvent.<String>builder()
                .event("token")
                .data(token)
                .build())
            .concatWithValues(ServerSentEvent.<String>builder()
                .event("done")
                .data("[DONE]")
                .build());
    }
}
```

Eğer reaktif `WebFlux` yerine klasik Spring MVC + Java 25 Virtual Threads kullanıyorsanız, aynı işi `SseEmitter` ile de kolayca yapabilirsiniz.

> **Altın Kural:** İstemciden sunucuya sürekli yüksek frekanslı mesaj göndermeniz gerekmiyorsa (sadece arada sırada normal `POST` atıp sunucudan akış dinliyorsanız), WebSockets ile kendinize operasyonel yük çıkarmayın. **SSE seçin, rahat uyuyun.**

---

## WebSockets: Tam Çift Yönlü (Full-Duplex) Canlı Sahne

Peki hem istemci hem de sunucu aynı anda, düşük gecikmeyle ve sık sık mesajlaşıyorsa ne olacak? Çok oyunculu bir oyun, Google Docs benzeri ortak metin editörü, canlı sohbet odası veya saniyede yüzlerce emir geçen bir trading platformu... Burada sahne **WebSockets**'ındır.

WebSocket bağlantısı standart bir HTTP `GET` isteğiyle (`Upgrade: websocket`, `101 Switching Protocols`) başlar ve ardından tek bir kalıcı TCP bağlantısı üzerinde **tam çift yönlü (full-duplex)**, ikili (binary) veya metin çerçeveleriyle çok düşük overhead ile akar.

Spring Boot'ta WebSockets'ı ya ham `WebSocketHandler` ile ya da **STOMP** (Simple Text Oriented Messaging Protocol) alt protokolüyle kullanırsınız. Ancak prodüksiyonda herkesin düştüğü bir tuzak vardır: **Yatay Ölçekleme (Horizontal Scaling).**

Kullanıcı A, Kubernetes'teki `Pod-1`'e; Kullanıcı B ise `Pod-2`'ye WebSocket ile bağlandığında, `Pod-1`'in bellek içi (in-memory) mesaj broker'ı Kullanıcı B'yi göremez! Bu yüzden prodüksiyonda Spring WebSocket arkasında mutlaka **Redis Pub/Sub**, **RabbitMQ** veya **NATS** gibi paylaşımlı bir mesaj omurgası (backplane) kullanmalısınız:

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws/chat")
            .setAllowedOriginPatterns("https://*.example.com");
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app");
        // Prodüksiyonda enableSimpleBroker yerine dış STOMP broker (RabbitMQ/ActiveMQ)
        registry.enableStompBrokerRelay("/topic", "/queue")
            .setRelayHost("rabbitmq.internal")
            .setRelayPort(61613);
    }
}
```

> **Mühendis Notu:** WebSocket bağlantıları durumludur (stateful). Kubernetes'te rolling deployment yaparken pod'u aniden kapatırsanız binlerce bağlantı aynı milisaniyede kopar ve istemcilerin tamamı aynı anda yeniden bağlanmaya çalışarak **Thundering Herd** (izdiham) yaratır. İstemci tarafında mutlaka **exponential backoff + jitter** (rastgele gecikme) uygulayın.

---

## WebRTC: Sunucuyu Aradan Çıkaran Ultra Düşük Gecikme

Görüntülü görüşme, sesli arama, ekran paylaşımı veya ultra düşük gecikmeli tarayıcılar arası dosya/veri aktarımı yapıyorsanız, saniyede megabaytlarca medya verisini TCP tabanlı bir WebSocket sunucusundan geçirmek hem gecikmeyi patlatır (head-of-line blocking) hem de bant genişliği maliyetinizi uçurur.

**WebRTC (Web Real-Time Communication)**, tarayıcılar ve mobil cihazlar arasında doğrudan (peer-to-peer) ve çoğunlukla **UDP** tabanlı (SRTP/DTLS ile uçtan uca şifreli) bir otoyol açar. Ancak iki cihaz birbirinin IP adresini ve güvenlik duvarı (NAT) arkasındaki portunu sihirli şekilde bilemez. İşte burada sizin Spring Boot backend'iniz **Signaling Server** (sinyal sunucusu) rolünü üstlenir:

```text
  [İstemci A]                                          [İstemci B]
       |                                                    |
       |-- 1. SDP Offer & ICE Candidates (WebSocket) ------>|
       |           (Spring Boot Signaling Server)           |
       |<-- 2. SDP Answer & ICE Candidates (WebSocket) -----|
       |                                                    |
       |====== 3. Doğrudan Şifreli Medya / Data (UDP) ======|
       |         (Gerekirse STUN ile NAT keşfi,             |
       |          katı firewall varsa TURN / SFU üzerinden) |
```

İki kişilik görüşmelerde P2P harikadır. Ancak 10 kişilik bir toplantıda herkes herkese ayrı video akışı gönderirse istemcinin işlemcisi ve interneti kilitlenir. Bu yüzden çok katılımlı görüşmelerde araya **SFU (Selective Forwarding Unit)** (örneğin LiveKit veya Mediasoup) girer; her katılımcı videoyu SFU'ya bir kez gönderir, SFU ise diğerlerine yönlendirir. Spring Boot uygulamanız ise kimlik doğrulama, oda yönetimi ve JWT erişim token'ı üretmekle ilgilenir.

---

## Hangisini Seçmeli? Gerçek Zamanlı Karar Tablosu

| Özellik | Server-Sent Events (SSE) | WebSockets | WebRTC |
|---|---|---|---|
| **İletişim Yönü** | Tek yönlü (Sunucu -> İstemci) | Çift yönlü (Full-Duplex) | Çift yönlü (P2P veya SFU) |
| **Taşıma Protokolü** | HTTP/1.1, HTTP/2, HTTP/3 (TCP/QUIC) | TCP (HTTP Upgrade) | UDP ağırlıklı (SRTP, SCTP) |
| **Veri Tipi** | UTF-8 Metin (JSON, AI token) | Metin ve İkili (Binary) | Ses, Video ve DataChannel |
| **Otomatik Yeniden Bağlanma** | Yerleşik (`Last-Event-ID`) | Manuel (backoff + jitter şart) | ICE Restart ile yönetilir |
| **Altyapı / Ölçekleme Zorluğu** | Düşük (standart HTTP/LB) | Orta (Redis/RabbitMQ backplane) | Yüksek (STUN, TURN, SFU) |
| **En İyi Kullanım Alanı** | LLM streaming, bildirim, canlı feed | Chat, canlı borsa, işbirliği araçları | Video/ses araması, ekran paylaşımı |

---

## Sık Yapılan Hatalar ve Tuzaklar

- **Reverse proxy tamponlamasını (buffering) unutmak:** Nginx veya API Gateway arkasında SSE çalıştırırken `X-Accel-Buffering: no` başlığını eklemezseniz, proxy yanıtı tamponlar ve kullanıcı 20 saniye bekleyip tüm AI cevabını tek seferde görür!
- **Heartbeat (kalp atışı) göndermemek:** Load balancer'lar ve kurumsal NAT cihazları 60 saniye sessiz kalan SSE veya WebSocket bağlantılarını sessizce keser. Her 15–30 saniyede bir hafif bir `ping`/yorum satırı (`: keep-alive\n\n`) gönderin.
- **WebSocket bağlantısını kimlik doğrulamasız bırakmak:** Tarayıcıdaki standart WebSocket API'si özel `Authorization` başlığı eklemenize izin vermez. Sakın uzun ömürlü JWT'yi query string'e (`?token=...`) koyup tüm access log'larına sızdırmayın; ya HttpOnly çerez (cookie) kullanın ya da kısa ömürlü (10 saniyelik, tek kullanımlık) bir **ticket/token** üretip el sıkışmayı onunla yapın.
- **TURN sunucusunu es geçmek:** WebRTC prototipiniz ofis Wi-Fi'sinde harika çalışır ama kurumsal VPN arkasındaki müşteride bağlanmaz. Gerçek dünyada bağlantıların %15–20'si simetrik NAT arkasındadır ve **TURN** sunucusu olmadan çalışmaz.

---

## Özet ve Altın Kurallar

1. **Tek yönlü akışta SSE varsayılan tercihiniz olsun:** Bildirimler, canlı durum takibi ve yapay zekâ token akışlarında WebSockets yerine SSE kullanın; daha basit, daha ucuz ve HTTP dostudur.
2. **WebSockets'ı ölçeklemek için dış omurga şart:** Birden fazla uygulama örneği (pod) çalışıyorsa, bağlantılar arası mesaj dağıtımı için Redis Pub/Sub veya RabbitMQ broker relay kullanın.
3. **Ses ve video için TCP'yi zorlamayın:** Düşük gecikmeli medya iletişimi WebRTC'nin işidir; Spring Boot'u medya taşıyıcısı değil, güvenli sinyal ve oda orkestratörü olarak konumlandırın.
4. **Bağlantı hijyeni kurun:** Heartbeat, idle timeout, backpressure (yavaş istemcinin belleği şişirmemesi) ve jitter'lı reconnect olmadan hiçbir gerçek zamanlı sistemi canlıya almayın.

---

## Pratik Görev

Spring Boot 3.4+/4.0 ile iki uçtan oluşan küçük bir **Canlı Sipariş ve Destek Paneli** geliştirin:
1. `GET /api/v1/orders/{id}/events` endpoint'ini **SSE** olarak yazın; her 2 saniyede bir sipariş durumunu (`PREPARING` -> `ON_THE_WAY` -> `DELIVERED`) yayınlasın, her olaya benzersiz bir `id` atasın ve bağlantı kopup `Last-Event-ID` başlığıyla tekrar gelindiğinde sadece kaçırılan olayları göndersin.
2. Aynı uygulamada `/ws/support` adresinde **WebSocket** tabanlı bir canlı destek odası açın. İki ayrı portta (8081 ve 8082) uygulamanızın iki kopyasını ayağa kaldırıp araya **Redis Pub/Sub** (Testcontainers veya Docker Compose ile) koyun; 8081'e bağlı istemcinin yazdığı mesajın 8082'deki istemciye ulaştığını kanıtlayın.

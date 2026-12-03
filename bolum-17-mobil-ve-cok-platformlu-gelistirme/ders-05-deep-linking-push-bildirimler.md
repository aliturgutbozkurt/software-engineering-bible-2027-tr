# Bölüm 17 — Ders 5: Derin Bağlantılar (Deep Linking), Push Bildirimler ve Backend Entegrasyonu

Bir e-posta veya SMS'ten gelen *"Randevunuz yarın 14:00'te, detayları görmek için tıklayın"* bağlantısına bastığınızı düşünün. Uygulama yüklü olduğu halde önce tarayıcı açılıyor, sonra "Uygulamayı aç?" diyen garip bir pop-up çıkıyor, tıklıyorsunuz ve... uygulama sizi randevu detayına değil, bomboş ana ekrana fırlatıyor! Ya da daha kötüsü: Bir push bildirimi gönderiyorsunuz, backend 500.000 cihazın tamamına senkron olarak HTTP isteği atmaya çalışırken veritabanı havuzu tükeniyor ve kampanya yerine kesinti (outage) yaşıyorsunuz.

Ders 3'te gördüğümüz gibi, pil dostu bir mobil uygulamanın sırrı sürekli polling yapmak değil, kullanıcıyı doğru anda uyandıran **Push Bildirimler** ve onu tek dokunuşla tam hedef ekrana indiren **Derin Bağlantılardır (Deep Linking)**. Bölüm 17'nin bu final dersinde, mobil uygulamanızı işletim sistemiyle ve Spring Boot backend'inizle kusursuz bir orkestra gibi nasıl konuşturacağınızı inceleyeceğiz.

## Derin Bağlantılar: Custom Scheme'den Universal ve App Links'e

Yıllar önce herkes `myapp://order/42` gibi özel şemalar (Custom URI Schemes) kullanırdı. 2027'de bunlar güvenlik ve kullanıcı deneyimi açısından **eski teknoloji** sayılır; çünkü herhangi bir kötü niyetli uygulama da aynı `myapp://` şemasını kaydedip bağlantınızı çalabilir (link hijacking). Üstelik uygulama yüklü değilse kullanıcı kırık bir hata sayfasıyla baş başa kalır.

Modern standart, standart HTTPS URL'lerini (`https://app.example.com/appointments/42`) doğrudan kriptografik olarak doğrulayan **iOS Universal Links** ve **Android App Links** ikilisidir:

| Tür | URL Formatı | Güvenlik / Sahiplik | Uygulama Yüklü Değilse | 2027 Tavsiyesi |
| :--- | :--- | :--- | :--- | :--- |
| **Custom URI Scheme** | `myapp://orders/42` | Zayıf (Her uygulama kaydedebilir) | Hata verir / Hiçbir şey olmaz | Sadece eski/dahili OAuth geri dönüşleri |
| **Universal / App Links** | `https://app.site.com/orders/42` | Yüksek (`/.well-known/` doğrulaması) | Sorunsuz web sayfasına düşer (Fallback) | **Varsayılan standart** |
| **Deferred Deep Link** | `https://app.site.com/invite/xyz` | Yüksek (Sunucu + Mağaza yönlendirme) | Mağazaya gider, kurulum sonrası hedefe açılır | Kampanya ve davet akışları |

İşletim sistemleri (iOS ve Android), alan adının gerçekten o mobil uygulamaya ait olduğunu doğrulamak için uygulamanız kurulurken sunucunuzdaki iki özel dosyayı sorgular:
- **iOS:** `https://app.example.com/.well-known/apple-app-site-association` (AASA)
- **Android:** `https://app.example.com/.well-known/assetlinks.json`

Spring Boot 3.4+/4.0 tarafında bu iki doğrulama dosyasını temiz, önbelleklenebilir ve `application/json` başlığıyla sunmak yalnızca birkaç satırdır:

```java
package com.bible.mobile.deeplink;

import org.springframework.http.CacheControl;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import java.time.Duration;
import java.util.List;
import java.util.Map;

@RestController
@RequestMapping("/.well-known")
public class WellKnownDeepLinkController {

    // iOS Universal Links doğrulaması (yönlendirme/301 OLMADAN 200 OK dönmelidir!)
    @GetMapping(value = "/apple-app-site-association", produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Map<String, Object>> appleAppSiteAssociation() {
        var body = Map.<String, Object>of(
                "applinks", Map.of(
                        "details", List.of(Map.of(
                                "appIDs", List.of("TEAMID1234.com.bible.mobile"),
                                "components", List.of(
                                        Map.of("/", "/appointments/*"),
                                        Map.of("/", "/messages/*"),
                                        Map.of("/", "/auth/magic-link", "exclude", true)
                                )
                        ))
                )
        );
        return ResponseEntity.ok()
                .cacheControl(CacheControl.maxAge(Duration.ofHours(6)).cachePublic())
                .body(body);
    }

    // Android App Links doğrulaması
    @GetMapping(value = "/assetlinks.json", produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<List<Map<String, Object>>> androidAssetLinks() {
        var body = List.of(Map.<String, Object>of(
                "relation", List.of("delegate_permission/common.handle_all_urls"),
                "target", Map.of(
                        "namespace", "android_app",
                        "package_name", "com.bible.mobile",
                        "sha256_cert_fingerprints", List.of("AA:BB:CC:11:22:33:...:FF")
                )
        ));
        return ResponseEntity.ok()
                .cacheControl(CacheControl.maxAge(Duration.ofHours(6)).cachePublic())
                .body(body);
    }
}
```

> **Mühendis Notu:** Apple'ın CDN'i `apple-app-site-association` dosyasını cihazlar adına önbellekler ve **HTTP 301/302 yönlendirmelerini kesinlikle kabul etmez**. Spring Security yapılandırmanızda `/.well-known/**` yolunun kimlik doğrulamasız (`permitAll()`) ve doğrudan `200 OK` döndüğünden emin olun; aksi halde Universal Links sessizce çalışmayı reddeder.

## Push Bildirim Mimarisi: APNs, FCM v1 ve Sessiz Uyandırma

Push bildirimler iki ana amaca hizmet eder:
1. **Kullanıcı Görünür Bildirimler (Alert / Live Activities):** *"Dr. Ayşe ile seansınız 15 dakika sonra başlıyor."* Dokunulduğunda içindeki `deepLink` URL'si uygulamayı doğrudan seans odasına açar.
2. **Sessiz / Veri Bildirimleri (Silent / Data-Only Push):** Ekranda ses veya banner çıkarmadan uygulamayı arka planda kısa süreliğine uyandırır ve Ders 2'deki **Delta Sync** motorunu tetikler. Böylece kullanıcı uygulamayı açtığında veriler çoktan yerel SQLite veritabanına inmiş olur!

Sağlam bir üretim mimarisinde iş servisiniz (ör. `AppointmentService`) doğrudan Apple (APNs) veya Google (FCM) sunucularına HTTP çağrısı yapmaz. Araya bir **Outbox + Kuyruk (Kafka / RabbitMQ / PostgreSQL Outbox)** koyarsınız:

```text
+--------------------+     (1) Aynı DB Tx      +------------------------+
| AppointmentService | ----------------------> |  notification_outbox   |
| (Randevu Onaylandı)|                         |  (PostgreSQL Tablosu)  |
+--------------------+                         +-----------+------------+
                                                           | (2) Asenkron Worker
                                                           v     (Virtual Threads)
                                               +-----------+------------+
                                               |   PushDispatchService  |
                                               | - Quiet Hours Kontrolü |
                                               | - Deduplication        |
                                               +-----+------------+-----+
                                                     |            |
                                       (APNs HTTP/2) v            v (FCM HTTP v1)
                                               [Apple APNs]   [Google FCM]
                                                     |            |
                                                     v            v
                                               (Kullanıcı dokunur -> Deep Link açılır!)
```

## Spring Boot ile Dayanıklı Push Gönderimi ve Token Hijyeni

Mobil cihazların push token'ları sonsuza kadar yaşamaz. Kullanıcı uygulamayı sildiğinde, telefonu sıfırladığında veya bildirim iznini kapattığında APNs/FCM size `UNREGISTERED` (410 Gone) hatası döner. Bu ölü token'ları temizlemezseniz her bildirimde boşuna ağ ve kota yakarsınız, hatta spam skoru yüzünden iletim hızınız düşürülür.

Gelin **Java 25 (Sealed Interfaces, Records, Pattern Matching)** ve **Spring Boot 3.4+/4.0** ile platform bağımsız, token temizliği yapan ve sessiz saatlere (Quiet Hours) saygı duyan bir `PushDispatchService` yazalım:

```java
package com.bible.mobile.push;

import java.net.URI;
import java.time.LocalTime;
import java.time.ZoneId;
import java.util.List;
import java.util.UUID;
import org.springframework.stereotype.Service;

public enum PushProvider { APNS, FCM }

public record DevicePushToken(UUID id, UUID userId, PushProvider provider, String token, ZoneId userTimeZone) {}

public sealed interface PushPayload permits PushPayload.Alert, PushPayload.SilentSync {
    record Alert(String title, String body, URI deepLink, String collapseKey) implements PushPayload {}
    record SilentSync(String entityType, long latestCursor) implements PushPayload {}
}

public sealed interface DeliveryResult permits DeliveryResult.Sent, DeliveryResult.TokenInvalid, DeliveryResult.RetryableError {
    record Sent(String providerMessageId) implements DeliveryResult {}
    record TokenInvalid(String reason) implements DeliveryResult {}
    record RetryableError(String reason) implements DeliveryResult {}
}

@Service
public class PushDispatchService {

    private final DeviceTokenRepository tokenRepository;
    private final ApnsGateway apnsGateway;
    private final FcmGateway fcmGateway;

    public PushDispatchService(DeviceTokenRepository tokenRepository,
                               ApnsGateway apnsGateway,
                               FcmGateway fcmGateway) {
        this.tokenRepository = tokenRepository;
        this.apnsGateway = apnsGateway;
        this.fcmGateway = fcmGateway;
    }

    public void dispatchToUser(UUID userId, PushPayload payload) {
        List<DevicePushToken> tokens = tokenRepository.findActiveByUserId(userId);

        for (DevicePushToken device : tokens) {
            // Sessiz Saatler (22:00 - 08:00): Alert gönderme ama SilentSync geçebilir!
            if (payload instanceof PushPayload.Alert && isQuietHours(device.userTimeZone())) {
                continue;
            }

            DeliveryResult result = switch (device.provider()) {
                case APNS -> apnsGateway.send(device.token(), payload);
                case FCM  -> fcmGateway.send(device.token(), payload);
            };

            switch (result) {
                case DeliveryResult.Sent ignored -> { /* Başarılı — metrik artır */ }
                case DeliveryResult.TokenInvalid(var reason) ->
                        tokenRepository.deactivateToken(device.id(), reason); // Token hijyeni!
                case DeliveryResult.RetryableError(var reason) ->
                        throw new TransientPushException("Geçici gönderim hatası: " + reason);
            }
        }
    }

    private boolean isQuietHours(ZoneId zone) {
        LocalTime now = LocalTime.now(zone);
        return now.isAfter(LocalTime.of(22, 0)) || now.isBefore(LocalTime.of(8, 0));
    }
}
```

> **Altın Kural:** Push bildirimleri **en iyi çaba (best-effort)** kanalıdır; asla %100 teslimat garantisi vermezler (telefon kapalı olabilir, pil tasarrufu modu sessiz push'u bastırabilir). Kritik iş verisini (ör. ödeme onayı veya mesaj içeriği) yalnızca push payload'ına güvenerek taşımayın; uygulama açıldığında mutlaka sunucudan veya yerel senkronizasyondan doğrulayın.

## Sık Yapılan Hatalar ve Tuzaklar

- **Push Bildirimine Hassas Veri (PII / Sağlık Verisi) Koymak:** Kilit ekranında *"Ahmet Bey, depresyon testi sonucunuz pozitif çıktı"* yazan bir bildirim hem KVKK/GDPR ihlali hem de kullanıcı güveninin anında çöküşüdür. Bildirim metnini daima genel tutun (*"Yeni bir mesajınız var"*), detayı kullanıcı biyometriyle (Ders 4) uygulamayı açtıktan sonra gösterin.
- **Derin Bağlantıda Yetki Kontrolünü Atlamak:** `https://app.example.com/appointments/992` linkine tıklayan başka bir kullanıcı oturumu, mobil yönlendirici (router) doğrudan ekrana atladığı için yetkisiz veriye erişmeye çalışmamalıdır. Hem mobil router'da oturum kontrolü hem de Spring Boot API'de sıkı sahiplik (ownership) kontrolü zorunludur.
- **Collapse Key Kullanmamak:** Bir sohbet odasında 15 mesaj geldiğinde kullanıcının telefonunu 15 kez art arda titretmek, bildirim izninin kapatılmasının en hızlı yoludur. APNs'te `apns-collapse-id`, FCM'de `collapse_key` kullanarak aynı konudaki bildirimleri akıllıca gruplayın.
- **Oturum Kapatıldığında (Logout) Push Token'ı Silmemek:** Paylaşımlı bir tablette A kullanıcısı çıkış yapıp B kullanıcısı girdiğinde, A'nın token'ı sunucudan düşürülmediyse A'ya ait özel bildirimler B'nin ekranına düşer! Logout akışı mutlaka cihazın push token'ını sunucudan ayırmalıdır.

## Özet ve Altın Kurallar

- **HTTPS tabanlı Universal Links ve App Links kullanın:** Custom URI şemaları yerine `/.well-known/` doğrulamalı derin bağlantılarla hem güvenliği hem de web fallback deneyimini garantiye alın.
- **Push gönderimini ana iş akışından ayırın:** Transactional Outbox + asenkron worker (Virtual Threads) ile APNs/FCM gecikmelerinin çekirdek API'nizi yavaşlatmasını engelleyin.
- **Token hijyenini ve kullanıcı huzurunu koruyun:** `TokenInvalid` yanıtlarında ölü token'ları anında devre dışı bırakın; sessiz saatler (Quiet Hours), `collapseKey` ve gizlilik kurallarına mutlaka uyun.
- **Bölüm 17'nin büyük resmi:** Doğru platform seçimi (Ders 1), Offline-First veri omurgası (Ders 2), pil ve ağ dostu performans (Ders 3), donanım destekli güvenlik + Mobile CI/CD (Ders 4) ve akıllı Deep Link + Push entegrasyonu (Ders 5) birleştiğinde, kullanıcıların telefonlarında yıllarca severek tutacağı birinci sınıf mobil deneyimler inşa edersiniz.

## Pratik Görev

Yukarıdaki `WellKnownDeepLinkController` ve `PushDispatchService` yapılarını birleştirerek uçtan uca bir bildirim & derin bağlantı akışı kurun:

1. Spring Boot'ta `POST /api/v1/mobile/devices/token` (token kaydı) ve `DELETE /api/v1/mobile/devices/token` (logout sırasında token kaldırma) uç noktalarını yazın; aynı fiziksel cihazda başka bir kullanıcı oturum açtığında eski kullanıcı bağlantısını otomatik temizleyin.
2. `PushDispatchService` için bir **Transactional Outbox** tablosu (`push_outbox`) oluşturun ve `PushPayload.Alert` içindeki `deepLink` URL'sinin yalnızca izin verilen alan adınıza (`https://app.example.com/...`) işaret ettiğini doğrulayan bir güvenlik kontrolü (Open Redirect koruması) ekleyin.
3. `@WebMvcTest` ile `/.well-known/apple-app-site-association` ve `/.well-known/assetlinks.json` uç noktalarının `200 OK`, `application/json` ve doğru `Cache-Control` başlıklarıyla yanıt verdiğini test edin.

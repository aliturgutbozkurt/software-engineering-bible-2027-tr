# Bölüm 17 — Ders 3: Mobil Performans, Pil Tüketimi ve Ağ Dayanıklılığı

Bir kullanıcı uygulamanızı indirdiğinde cebindeki cihaz ona hem cüzdan, hem harita, hem de iletişim aracıdır. Eğer uygulamanız 20 dakikalık kullanımda telefonun arkasını cep sobasına çeviriyor, pilin %18'ini sömürüyor ve listeyi kaydırırken kekeliyorsa, App Store'daki 1 yıldızlı yorumun gelmesi uzun sürmez: *"Uygulama güzel ama bataryamı içiyor, sildim."*

Sunucu tarafında CPU %80'e çıkınca Kubernetes otomatik pod ekler; ama kullanıcının cebindeki telefona "iki pod daha ekleyelim" diyemezsiniz. Mobil performans mühendisliği; **8,3 milisaniyelik kare bütçesi**, **hücresel radyo fiziği** ve **acımasız ağ geçişleri** arasında yürütülen bir hassas dengedir. Ders 1'de render motorlarından, Ders 2'de ise çevrimdışı mimariden bahsetmiştik. Şimdi bu mimariyi gerçekten *hızlı*, *pil dostu* ve *kurşun geçirmez* kılan 2027 pratiklerine inelim.

## 120Hz Çağı: Kare Bütçesi, Soğuk Başlangıç ve Pil Fiziği

2027'de orta segment telefonlarda bile **120Hz** ekranlar standart. Bu ne demek? Eskiden 60Hz ekranda bir kareyi çizmek için 16,6 ms süreniz vardı; şimdi **sadece 8,3 milisaniyeniz** var! Eğer ana iş parçacığında (Main/UI Thread) bir JSON parse ediyor, SQLite sorgusu atıyor veya yüksek çözünürlüklü bir görseli boyutlandırıyorsanız, o kare kaçar (dropped frame / jank) ve kullanıcı bunu anında "uygulama kasıyor" olarak hisseder.

Pil tüketiminde ise en büyük sessiz katil CPU değil, **hücresel radyonun kuyruk enerjisidir (Radio Tail Energy)**. Bir mobil cihaz 5G/4G üzerinden tek bir 200 baytlık HTTP isteği bile gönderse, modem yüksek güç durumuna geçer ve istek bittikten sonra **5 ila 12 saniye boyunca** yüksek güçte bekler (tail state). Eğer uygulamanız her 15 saniyede bir sunucuya "yeni bildirim var mı?" diye polling atıyorsa, telefonun modemi **hiçbir zaman** uyku moduna geçemez!

```text
Kötü Tasarım (Her 15 sn'de bir Polling — Radyo Hiç Uyumaz!):
Güç ^  [İstek][===Tail===]  [İstek][===Tail===]  [İstek][===Tail===]
    |  ███████████████████  ███████████████████  ███████████████████
    +-----------------------------------------------------------------> Zaman

İyi Tasarım (Batch + Push + Coalescing — Radyo %90 Uykuda!):
Güç ^  [Toplu Sync][===Tail===]                   (Derin Uyku / IDLE)
    |  ████████████████████████........................................
    +-----------------------------------------------------------------> Zaman
```

2027'de mobil ekiplerin takip etmesi gereken temel performans bütçesi şöyledir:

| Metrik | 2027 Hedef Bütçesi | Ölçüm Aracı | En Yaygın Kök Neden |
| :--- | :--- | :--- | :--- |
| **Cold Start (TTID)** | < 500 ms (p95) | Android Macrobenchmark / Xcode MetricKit | Açılışta gereksiz SDK init ve senkron disk I/O |
| **Frame Time (120Hz)** | < 8,3 ms (Jank < %1) | Perfetto / Impeller / Instruments | Ana thread'de JSON/DB işi, gereksiz re-render |
| **Ana Ekran Payload** | < 50 KB (sıkıştırılmış) | Proxyman / OpenTelemetry RUM | Over-fetching, sıkıştırılmamış görseller |
| **Arka Plan Pil Payı** | < %2 / 24 saat | Android Vitals / Xcode Energy Organizer | Agresif polling, sürekli GPS wake-lock |

> **Mühendis Notu:** Kullanıcıyı 500 ms'den kısa sürede anlamlı bir ekranla buluşturmanın sırrı, Ders 2'deki Offline-First yaklaşımla birleşir: Uygulama açıldığında önce yerel SQLite önbelleğinden son bilinen veriyi **anında** çizin; arka planda ise tek bir birleştirilmiş (aggregated) BFF isteğiyle güncel veriyi getirin.

## Ağ Dayanıklılığı: HTTP/3 (QUIC), ETag ve Sıkıştırma

Kullanıcı evinden çıkıp kapıyı kapattığı anda telefon Wi-Fi'dan 5G'ye geçer. Klasik HTTP/2 (TCP + TLS) bağlantısında IP adresi değiştiği için soket ölür; sıfırdan TCP + TLS el sıkışması (3–4 gidiş-geliş) gerekir. **2027'de mobil trafiğin altın standardı olan HTTP/3 (QUIC)** ise UDP tabanlıdır ve **Connection Migration (Bağlantı Göçü)** destekler: Telefonun IP'si değişse bile bağlantı kimliği (Connection ID) korunur, akış kesintisiz devam eder.

Ağ verimliliğini backend tarafında desteklemek için Spring Boot 3.4+/4.0 tarafında üç temel kaldıraç kullanmalıyız:
1. **Agresif Sıkıştırma (Zstd / Brotli / Gzip):** Mobil JSON yanıtlarını %70–85 oranında küçültür.
2. **Koşullu İstekler (`ETag` + `If-None-Match`):** Veri değişmediyse sunucu gövde göndermeden `304 Not Modified` döner — neredeyse sıfır veri transferi!
3. **Sohbetçi (Chatty) API'leri Birleştirmek:** Ana ekran için 7 ayrı mikroservis çağrısı yapmak yerine, Spring Boot BFF'de Java 25 **Virtual Threads** ile bu çağrıları paralel toplayıp mobil cihaza tek bir kompakt JSON (veya Protobuf) olarak dönmek.

```yaml
# application.yaml — Spring Boot 3.4+/4.0 Mobil Ağ Optimizasyonu
server:
  http2:
    enabled: true
  compression:
    enabled: true
    min-response-size: 1024
    mime-types: application/json,application/problem+json,application/x-protobuf

spring:
  threads:
    virtual:
      enabled: true # BFF paralel çağrıları için hafif Virtual Threads
```

Şimdi bir mobil ana ekran (dashboard) için hem **ETag tabanlı `304 Not Modified`** desteği sunan hem de **Resilience4j** ile mobil istemcilerden gelebilecek yeniden deneme fırtınalarına (**Retry Storm**) karşı backend'i koruyan modern bir Java 25 / Spring Boot BFF örneğine bakalım:

```java
package com.bible.mobile.performance;

import io.github.resilience4j.ratelimiter.annotation.RateLimiter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.http.CacheControl;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.time.Duration;
import java.util.HexFormat;
import java.util.List;
import java.util.concurrent.Executors;

public record MobileHomePayload(
        String userName,
        int unreadCount,
        List<AppointmentCard> upcoming,
        long serverTimestamp
) {}

public record AppointmentCard(String id, String title, String startsAtIso) {}

@RestController
@RequestMapping("/api/v1/mobile/home")
public class MobileHomeBffController {

    private final ProfileClient profileClient;
    private final NotificationClient notificationClient;
    private final AppointmentClient appointmentClient;
    private final MeterRegistry meterRegistry;

    public MobileHomeBffController(ProfileClient profileClient,
                                   NotificationClient notificationClient,
                                   AppointmentClient appointmentClient,
                                   MeterRegistry meterRegistry) {
        this.profileClient = profileClient;
        this.notificationClient = notificationClient;
        this.appointmentClient = appointmentClient;
        this.meterRegistry = meterRegistry;
    }

    @GetMapping
    @RateLimiter(name = "mobileHomeApi") // Retry storm'lara karşı nefes kesici koruma
    public ResponseEntity<MobileHomePayload> getHome(
            @RequestHeader("X-User-Id") String userId,
            @RequestHeader(value = "If-None-Match", required = false) String clientEtag) throws Exception {

        // 3 alt servisi Virtual Threads üzerinde paralel çek (tek ağ turu!)
        MobileHomePayload payload;
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            var profileFuture = executor.submit(() -> profileClient.fetchSummary(userId));
            var unreadFuture = executor.submit(() -> notificationClient.countUnread(userId));
            var upcomingFuture = executor.submit(() -> appointmentClient.fetchNextFive(userId));

            payload = new MobileHomePayload(
                    profileFuture.get().displayName(),
                    unreadFuture.get(),
                    upcomingFuture.get(),
                    System.currentTimeMillis()
            );
        }

        // İçerik bazlı güçlü ETag üret (timestamp hariç tutularak gerçek değişiklik ölçülür)
        String currentEtag = computeEtag(payload.userName(), payload.unreadCount(), payload.upcoming());

        if (currentEtag.equals(clientEtag)) {
            meterRegistry.counter("mobile.home.etag.hit").increment();
            return ResponseEntity.status(304)
                    .eTag(currentEtag)
                    .cacheControl(CacheControl.maxAge(Duration.ofSeconds(30)).cachePrivate())
                    .build();
        }

        meterRegistry.counter("mobile.home.etag.miss").increment();
        return ResponseEntity.ok()
                .eTag(currentEtag)
                .cacheControl(CacheControl.maxAge(Duration.ofSeconds(30)).cachePrivate())
                .body(payload);
    }

    private String computeEtag(Object... parts) throws Exception {
        MessageDigest md = MessageDigest.getInstance("SHA-256");
        for (Object part : parts) {
            md.update(String.valueOf(part).getBytes(StandardCharsets.UTF_8));
        }
        return "\"" + HexFormat.of().formatHex(md.digest()).substring(0, 16) + "\"";
    }
}
```

> **Altın Kural:** Mobil istemcide asla sabit aralıklı (`retry every 1s`) yeniden deneme yazmayın! Backend 30 saniye tökezlediğinde sahadaki 200.000 telefonun aynı saniyede yeniden istek atması (Thundering Herd / Retry Storm), iyileşmeye çalışan sunucuyu kendi ellerinizle DDoS'layıp öldürür. Daima **Exponential Backoff + Full Jitter** kullanın ve sunucunun döndüğü `Retry-After` başlığına saygı duyun.

## Sık Yapılan Hatalar ve Tuzaklar

- **4000x3000 Piksel Fotoğrafı 64x64 Avatar Kutusuna Basmak:** Sunucudan ham fotoğrafı indirip telefonda küçültmek hem mobil veriyi hem de RAM'i (bitmap belleği) patlatır. Görselleri mutlaka CDN/Image Proxy üzerinden ekran yoğunluğuna uygun boyutta ve **AVIF / HEIC / WebP** formatında servis edin.
- **Sınırsız Sayfalama ve Offset Tuzağı:** Mobil listelerde `page=50&size=20` (`OFFSET 1000`) hem veritabanını yavaşlatır hem de yeni kayıt eklendiğinde listede öğelerin tekrarlanmasına yol açar. Daima **Cursor-based Pagination** kullanın.
- **Arka Planda Unutulan Dinleyiciler ve Bellek Sızıntıları (Memory Leaks):** Konum (GPS), WebSocket veya sensör dinleyicileri ekran kapandığında serbest bırakılmazsa hem pil erir hem de OS uygulamanızı arka planda acımasızca öldürür (OOM Kill).
- **Hata Anında Sessizce Tekrar Deneyen Döngüler:** `401 Unauthorized` veya `400 Bad Request` gibi kalıcı hatalarda bile retry mekanizmasının çalışması, cihazın pilini boşa tüketirken sunucu loglarını çöpe çevirir.

## Özet ve Altın Kurallar

- **8,3 ms kutsaldır:** 120Hz ekranlarda akıcı deneyim için tüm I/O, JSON ayrıştırma ve görsel işleme işlemlerini ana iş parçacığının (UI Thread) dışına çıkarın.
- **Radyoyu uyutun:** Sık polling yerine toplu (batch) senkronizasyon, HTTP/3 (QUIC) ve sunucu itmeli bildirimler (Push / SSE) kullanarak Radio Tail Energy israfını önleyin.
- **Veri göndermemek en hızlı transferdir:** `ETag` / `304 Not Modified`, sıkıştırma ve BFF birleştirmesiyle hem mobil veri kullanımını hem de açılış gecikmesini dramatik biçimde düşürün.
- **Retry Storm'a karşı iki taraflı zırh kuşanın:** İstemcide Exponential Backoff + Jitter, Spring Boot backend'de ise Resilience4j `RateLimiter` ve `Retry-After` başlıkları standart olmalıdır.

## Pratik Görev

Yukarıdaki `MobileHomeBffController` örneğini gerçekçi bir ağ dayanıklılığı senaryosuna hazırlayın:

1. Spring Boot uygulamanızda **Resilience4j** ile `mobileHomeApi` hız sınırlayıcısını yapılandırın; limit aşıldığında `@RestControllerAdvice` üzerinden `429 Too Many Requests` yanıtıyla birlikte dinamik bir `Retry-After` başlığı ve RFC 9457 uyumlu `ProblemDetail` gövdesi dönün.
2. `MobileHomeBffController` içinde alt servislerden biri (`notificationClient`) 300 ms içinde yanıt vermezse tüm ana ekranı patlatmak yerine **zarif bozulma (graceful degradation)** uygulayıp `unreadCount = -1` (bilinmiyor) ile yanıt dönen bir timeout/fallback katmanı ekleyin.
3. **OpenTelemetry / Micrometer** metriklerini kullanarak `mobile.home.etag.hit` oranını ve p95 yanıt süresini doğrulayan bir entegrasyon testi yazın.

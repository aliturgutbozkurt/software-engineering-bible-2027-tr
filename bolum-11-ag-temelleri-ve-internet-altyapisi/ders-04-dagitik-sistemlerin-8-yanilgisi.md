# Bölüm 11 — Ders 4: Ağ Hataları ve Dağıtık Sistemlerin 8 Yanılgısı

Bir e-ticaret şirketinde yaşadığımız o meşhur Salı öğleden sonrasını hâlâ gülerek (ve hafifçe ürpererek) hatırlarım. Banka entegrasyonumuzda 4 saniyelik kısa bir ağ kesintisi oldu. Normalde 4 saniye sonra her şeyin düzelmesi gerekirdi, değil mi? Düzelmedi. Sistem tam **45 dakika** boyunca tamamen çöktü ve bazı müşterilerin kartından aynı sipariş için **3 kez** para çekildi.

Sebep? Kodda iyi niyetle yazılmış bir `retry` döngüsü, ağ hatası aldığında beklemeden anında tekrar deniyor, yüzlerce pod aynı anda bankaya saldırıp kendi kendimize DDoS atıyor (Retry Storm) ve üstüne üstlük `Idempotency-Key` olmadığı için timeout alan ama aslında bankada onaylanmış işlemleri tekrar tekrar çekiyordu.

Tek bir makinede çalışan monolit uygulamada metot çağrıları ya çalışır ya da exception fırlatır; arası yoktur. Dağıtık sistemlerde ise iki servis arasına **ağ** girdiği anda yeni, karanlık bir üçüncü durum doğar: **"Ne olduğunu bilmiyorum."**

## 1. Dağıtık Sistemlerin 8 Yanılgısı (30 Yıl Geçti, Hâlâ Düşüyoruz)

1994'te Sun Microsystems mühendisleri Peter Deutsch ve James Gosling, dağıtık sistem tasarlayan hemen her yazılımcının bilinçaltında doğru sandığı **8 büyük yanılgıyı** listeledi. 2027'de Kubernetes, Service Mesh ve yapay zekâ ajanları çağındayız ama bu 8 yanılgı hâlâ her hafta yeni bir post-mortem raporuna konu oluyor:

| # | Yanılgı | 2027 Bulut & Kubernetes Gerçeği |
| :--- | :--- | :--- |
| **1** | Ağ güvenilirdir | Switch yeniden başlar, BGP rotası şaşar, AWS/GCP bölgesinde paket kaybı yaşanır. |
| **2** | Gecikme (Latency) sıfırdır | Ders 1'de gördüğümüz gibi ışık hızı sınırlıdır; 10 ardışık mikroservis çağrısı P99'u mahveder. |
| **3** | Bant genişliği sonsuzdur | Mega-JSON payload'lar ve gereksiz `SELECT *` yanıtları NAT Gateway ve Cross-AZ faturanızı (FinOps!) şişirir. |
| **4** | Ağ güvenlidir | İç ağ (VPC) bile güvenilmezdir; **Zero Trust** ve mTLS olmadan hiçbir pakete güvenilmez. |
| **5** | Topoloji değişmez | Kubernetes pod'ları her dakika ölür, yeniden doğar ve IP'leri değişir. |
| **6** | Tek bir yönetici vardır | Ödeme bankası, kargo API'si, CDN ve sizin kümeniz farklı ekiplerin ve şirketlerin elindedir. |
| **7** | Taşıma maliyeti sıfırdır | JSON serileştirme, TLS şifreleme ve bulut veri çıkış (egress) ücretleri hem CPU hem dolar yakar. |
| **8** | Ağ homojendir | Kullanıcınız fiber internetten de gelebilir, asansördeki %5 paket kayıplı 4G'den de. |

## 2. Kısmi Hata (Partial Failure) ve "Belirsizlik Bölgesi"

Bir HTTP isteği attınız ve 3 saniye sonra `SocketTimeoutException` aldınız. Şimdi durun ve şu diyagrama bakın:

```text
Senaryo A (İstek yolda kayboldu):
İstemci ----X (Paket düştü)                  Sunucu (Hiç haberi olmadı)

Senaryo B (Sunucu hâlâ işliyor / yavaş):
İstemci -------------------> Sunucu [İşlem sürüyor... 4. saniyede bitecek]
(3. saniyede Timeout!)

Senaryo C (İşlem BAŞARILI ama yanıt kayboldu!):
İstemci -------------------> Sunucu [ÖDEME ALINDI! DB'ye yazıldı]
        (Yanıt yolda düştü!) X<----
```

İstemcinin bakış açısından Senaryo A, B ve C **birebir aynı görünür**: sadece bir timeout! Eğer Senaryo C'de körü körüne `POST /payments` isteğini tekrar gönderirseniz, müşteriden iki kez para çekersiniz.

Bu belirsizliği çözmenin tek profesyonel yolu **Idempotency (Eşgüçlülük)** tasarımıdır. İstemci her mantıksal işlem için benzersiz bir `Idempotency-Key` (örneğin bir UUIDv7) üretip HTTP başlığında gönderir. Sunucu bu anahtarı veritabanında (veya Redis'te) saklar; aynı anahtarla gelen ikinci bir isteği tekrar işlemek yerine, ilk işlemin kaydettiği sonucu aynen geri döner.

> **Altın Kural:** Bir isteği otomatik olarak tekrar denemeden (retry) önce kendinize tek bir soru sorun: *"Bu işlem karşı tarafta 2 kez çalışırsa felaket olur mu?"* Cevap evetse, ya `Idempotency-Key` ekleyin ya da o uçta asla otomatik retry yapmayın.

## 3. Hayatta Kalma Kitimiz: Timeout, Backoff + Jitter ve Circuit Breaker

Ağ hatalarını önleyemeyiz ama sistemin domino taşı gibi devrilmesini engelleyebiliriz. Bunun için Spring Boot 3.4+/4.0 dünyasında **Resilience4j** ile üç temel savunma hattı kurarız:

1. **Sıkı Timeout'lar:** Ders 1'de vurguladığımız gibi `connectTimeout` ve `readTimeout` olmadan hiçbir ağ çağrısı yapılmaz.
2. **Exponential Backoff + Jitter (Rastgele Gecikme):** Hata alındığında hemen tekrar denemek yerine bekleme süresini katlayarak artırın (200 ms → 400 ms → 800 ms) ve üzerine mutlaka **rastgele bir sapma (Jitter)** ekleyin. Jitter olmazsa, aynı anda hata alan 500 pod tam 200 ms sonra *tekrar aynı milisaniyede* sunucuya vurur (Thundering Herd).
3. **Circuit Breaker (Devre Kesici):** Karşı servis %50'nin üzerinde hata veriyorsa, ona istek yollamaya devam edip kendi kaynaklarınızı tüketmeyin. Sigortayı attırın (`OPEN`), hızlıca fallback dönün ve belirli bir süre sonra (`HALF_OPEN`) birkaç test isteğiyle karşı tarafın iyileşip iyileşmediğini yoklayın.

```yaml
# application.yaml — Resilience4j Yapılandırması
resilience4j:
  circuitbreaker:
    instances:
      bankApi:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 20
        failureRateThreshold: 50
        waitDurationInOpenState: 15s
        permittedNumberOfCallsInHalfOpenState: 3
  retry:
    instances:
      bankApi:
        maxAttempts: 3
        waitDuration: 300ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        enableRandomizedWait: true # Jitter! Retry fırtınasını önler
        randomizedWaitFactor: 0.5
        retryExceptions:
          - java.io.IOException
          - org.springframework.web.client.ResourceAccessException
```

Java tarafında bunu modern `RestClient` ve `Idempotency-Key` ile birleştirdiğimizde taş gibi sağlam bir istemci elde ederiz:

```java
import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

@Service
public class BankPaymentService {

    private final RestClient bankRestClient;

    public BankPaymentService(RestClient bankRestClient) {
        this.bankRestClient = bankRestClient;
    }

    // Dikkat: Spring AOP sırası gereği Retry dışta, CircuitBreaker içte veya ihtiyaca göre sıralanmalıdır
    @CircuitBreaker(name = "bankApi", fallbackMethod = "queueForLater")
    @Retry(name = "bankApi")
    public PaymentResult charge(ChargeCommand cmd, String idempotencyKey) {
        return bankRestClient.post()
                .uri("/v2/charges")
                .header("Idempotency-Key", idempotencyKey)
                .body(cmd)
                .retrieve()
                .body(PaymentResult.class);
    }

    private PaymentResult queueForLater(ChargeCommand cmd, String idempotencyKey, Throwable ex) {
        // Banka çöktüyse kullanıcıyı 30 saniye bekletme; işlemi Outbox/Kafka kuyruğuna at
        return PaymentResult.pending(idempotencyKey, "Ödemeniz sıraya alındı, kısa süre içinde onaylanacak.");
    }
}
```

## 4. Hataları Üretime Çıkmadan Test Etmek: Testcontainers & Toxiproxy

*"Ağ hatası olunca Resilience4j çalışır herhalde"* demek mühendislik değil, temennidir. 2027'de olgun ekipler ağ kaosunu CI/CD boru hattında doğrudan **Testcontainers + Toxiproxy** ile test eder. Toxiproxy, uygulamanız ile hedef servis arasına giren programlanabilir bir TCP proxy'dir; test kodunun içinden tek satırla 2 saniye gecikme, paket kaybı veya ani bağlantı kopması (`RESET_PEER`) enjekte edebilirsiniz:

```java
// Entegrasyon testinde ağ gecikmesi enjekte etme (Testcontainers + Toxiproxy)
proxy.toxics().latency("bank-slowdown", ToxicDirection.DOWNSTREAM, 3500);
// Şimdi bankPaymentService.charge(...) çağırıp timeout + CircuitBreaker fallback'ini doğrula!
```

> **Mühendis Notu:** Mikroservis zincirinizde (A → B → C → D) **her servis** kendi başına 3 kez retry yaparsa ne olur? D servisi yavaşladığında A'nın 1 isteği D'ye tam $3 \times 3 \times 3 = 27$ istek olarak çarpar (**Retry Amplification**)! Bu yüzden retry işlemini yalnızca en uçtaki (edge) katmanda yapın veya **Retry Budget** (toplam trafiğin en fazla %10'u retry olabilir) kuralı uygulayın.

## Sık Yapılan Hatalar ve Tuzaklar

- **4xx İstemci Hatalarını Retry Etmek:** Karşı sunucu `400 Bad Request` veya `401 Unauthorized` döndüyse, aynı isteği 3 kez daha göndermek sonucu değiştirmez; sadece logları ve CPU'yu kirletir. Yalnızca ağ hatalarını, `429 Too Many Requests` (`Retry-After` başlığına uyarak) ve `503 Service Unavailable` yanıtlarını tekrar deneyin.
- **Zaman Aşımı Bütçesini (Timeout Budget) Hesaplamamak:** Kullanıcıya 2 saniye içinde yanıt vermeniz gerekiyorsa, arka plandaki alt servis için 3 deneme × 2 saniye timeout koymak (toplam 6+ saniye) anlamsızdır; kullanıcı bağlantıyı çoktan kapatmış olur.
- **Bulkhead (Bölme) Kullanmamak:** Tek bir yavaş dış servis (örneğin kargo API'si), tüm bağlantı havuzunuzu veya thread'lerinizi tüketip uygulamanızın tamamen alakasız login/katalog sayfalarını da aşağı çekebilir. Kritik dış servisler için ayrı bağlantı havuzları veya Resilience4j `@Bulkhead` ile izolasyon kurun.
- **Devre Kesici Açıldığında Hata Metriklerini İzlememek:** Circuit Breaker sisteminizi kurtarır ama sessizce `OPEN` durumda kalıp saatlerce fallback dönüyorsa, OpenTelemetry/Micrometer alert'leriniz çalmadığı sürece kullanıcılarınız mağdur olur.

## Özet ve Altın Kurallar

- Dağıtık sistemlerde ağ güvenilmezdir, gecikme sıfır değildir ve kısmi hatalar (Partial Failure) kaçınılmazdır; kodunuzu "mutlu yol"a (happy path) göre değil, **hata yoluna** göre tasarlayın.
- Bir timeout, işlemin başarısız olduğu anlamına gelmez; durum değiştiren tüm kritik API'lerde mutlaka **`Idempotency-Key`** kullanın.
- Her otomatik tekrar deneme (**Retry**) mekanizması **Exponential Backoff + Jitter** içermelidir; aksi halde kendi sisteminize DDoS saldırısı düzenlersiniz.
- **Circuit Breaker** ile hasta servislere nefes aldırın ve **Testcontainers + Toxiproxy** kullanarak ağ hatalarını prodüksiyona çıkmadan önce testlerinizde bilerek patlatın.

## Pratik Görev

1. Bir Spring Boot projesinde dış bir REST API'ye istek atan servisinize **Resilience4j** (`@CircuitBreaker` ve `@Retry`) ekleyin.
2. **Testcontainers** ve **Toxiproxy** kullanarak iki adet JUnit 5 entegrasyon testi yazın:
   - İlk testte proxy üzerinden 4 saniyelik gecikme (`latency` toxic) enjekte edin ve `RestClient`'ın belirlediğiniz 1 saniyelik timeout ile hemen kesilip **Jitter'lı retry** yaptığını doğrulayın.
   - İkinci testte art arda 10 başarısız istek göndererek Circuit Breaker'ın `OPEN` durumuna geçtiğini ve 11. isteğin ağa hiç çıkmadan milisaniyeler içinde `fallback` metoduna düştüğünü kanıtlayın.

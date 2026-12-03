# Bölüm 11 — Ders 1: DNS'ten TLS 1.3'e: Bir HTTP İsteğinin Uçtan Uca Yolculuğu

Bir Cuma akşamı saat 17:45'te, tam bilgisayarınızı kapatmaya hazırlanırken Slack'te kırmızı alarm çalar: *"Ödeme servisi P99 gecikmesi 180 ms'den 1.4 saniyeye fırladı! Veritabanı sakin, CPU %12, bellek tertemiz."*

Klasik ilk tepki hemen uygulama kodunu suçlamaktır. Oysa çoğu zaman suçlu ne yazdığınız SQL sorgusudur ne de Garbage Collector. Suçlu, kodunuzdaki o masum `restClient.get().uri("https://api.odeme.com/v2/status")` satırının altında çalışan ve çoğu geliştiricinin "nasıl olsa çalışıyor" deyip kara kutu bıraktığı ağ katmanıdır.

Bir HTTP isteği, tarayıcıdan veya Spring Boot servisinizden çıkıp hedef sunucunun kapısından içeri girene kadar aslında tam bir diplomatik protokol zincirinden geçer: önce telefon rehberine bakar (**DNS**), sonra karşı tarafla el sıkışır (**TCP**), ardından şifreli ve kuantum-dayanıklı bir tünel kazar (**TLS 1.3**) ve ancak bundan sonra asıl meramını (**HTTP**) anlatır. Bu derste o kara kutunun kapağını açıyor, her milisaniyenin hesabını soruyoruz.

```text
İstemci (Spring Boot)                                       Sunucu (api.odeme.com)
   |                                                                  |
   |---- 1. DNS Sorgusu (UDP/53 veya DoH) ---> [Resolver / CoreDNS]   |
   |<--- IP Adresi: 203.0.113.42 (TTL: 30s) --------------------------|
   |                                                                  |
   |==== 2. TCP 3-Way Handshake (1 RTT) ==============================|
   |---- SYN -------------------------------------------------------->|
   |<--- SYN-ACK -----------------------------------------------------|
   |---- ACK -------------------------------------------------------->|
   |                                                                  |
   |==== 3. TLS 1.3 Handshake (1 RTT) ================================|
   |---- ClientHello (SNI, ALPN: h2, key_share: X25519MLKEM768) ----->|
   |<--- ServerHello + Certificate + Verify + Finished ---------------|
   |---- Finished + [ŞİFRELİ HTTP İSTEĞİ] --------------------------->|
   |<--- [ŞİFRELİ HTTP YANITI] ---------------------------------------|
```

## 1. İsimden IP'ye: DNS Çözümlemesi ve JVM'in Gizli Önbellek Tuzağı

İnternet `api.odeme.com` gibi okunabilir isimlerden anlamaz; yönlendiriciler yalnızca IP adresleriyle konuşur. Uygulamanız bir alan adına ilk kez istek attığında işletim sistemi önce yerel önbelleğe ve `/etc/hosts` dosyasına bakar. Bulamazsa isteği **Recursive Resolver**'a (örneğin bulut sağlayıcınızın resolver'ı veya Kubernetes içindeki CoreDNS) iletir. Resolver'ın önbelleğinde de yoksa şu hiyerarşi devreye girer:

1. **Root Nameserver (`.`):** `.com` uzantısını kimin bildiğini söyler.
2. **TLD Nameserver (`.com`):** `odeme.com` alan adının yetkili sunucusunu işaret eder.
3. **Authoritative Nameserver (`odeme.com`):** Nihai `A` (IPv4) veya `AAAA` (IPv6) kaydını ve bu kaydın ne kadar süre saklanacağını belirleyen **TTL (Time-To-Live)** değerini döner.

2027 dünyasında DNS trafiği artık çıplak UDP paketleriyle değil, gizlilik ve bütünlük için giderek daha fazla **DoH (DNS over HTTPS)** veya **DoT (DNS over TLS)** üzerinden akıyor. Ancak backend mühendislerinin başını ağrıtan asıl konu protokol değil, **JVM'in DNS önbellekleme davranışıdır**.

AWS ALB, Cloudflare veya Kubernetes Service arkasındaki IP adresleri dakikalar içinde değişebilir. Eğer JVM'iniz eski IP'yi fazla uzun süre önbellekte tutarsa, çoktan kapanmış bir sunucuya istek atıp `ConnectTimeoutException` yağmuruna tutulursunuz. Tersine, TTL'yi sıfırlarsanız her istekte CoreDNS'i döverek gereksiz gecikme yaratırsınız.

> **Mühendis Notu:** Modern JDK'larda (Java 21–25 LTS) varsayılan pozitif DNS önbellek süresi 30 saniye, başarısız (negatif) çözümleme önbelleği ise 10 saniyedir. Ancak bazı kurumsal konteyner imajlarında veya eski `java.security` ayarlarında pozitif önbellek `-1` (sonsuz) kalmış olabilir. Prod ortamda bunu açıkça sabitlemek hayat kurtarır.

```java
import java.security.Security;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class PaymentGatewayApplication {

    public static void main(String[] args) {
        // Bulut ortamında (ALB/K8s) IP rotasyonuna uyum için TTL'yi açıkça belirle
        Security.setProperty("networkaddress.cache.ttl", "15");
        // Başarısız DNS yanıtlarını uzun süre önbellekleme
        Security.setProperty("networkaddress.cache.negative.ttl", "2");

        SpringApplication.run(PaymentGatewayApplication.class, args);
    }
}
```

## 2. Kapıyı Çalmak: TCP 3-Way Handshake ve Fizik Kuralları

IP adresini öğrendik. Şimdi güvenilir bir veri akışı kurmak için **TCP 3-Way Handshake** başlar:

1. **SYN:** İstemci *"Merhaba, konuşmaya hazırım, sıra numaram X"* der.
2. **SYN-ACK:** Sunucu *"Seni duydum, X'i aldım, benim sıra numaram Y"* yanıtını döner.
3. **ACK:** İstemci *"Harika, Y'yi aldım, başlıyoruz"* diyerek bağlantıyı açar.

Bu süreç tam **1 RTT (Round-Trip Time)** sürer. Ve burada yazılım mühendisliğinin en acımasız gerçeğiyle tanışırsınız: **Işık hızı pazarlığa kapalıdır.** İstanbul'dan Frankfurt'a giden bir fiber optik sinyalin fiziksel gidiş-dönüş süresi yaklaşık 40–45 ms'dir. Kodunuzu ne kadar optimize ederseniz edin, yeni bir TCP bağlantısı açtığınız anda 45 ms'yi masaya bırakırsınız.

Bu yüzden yüksek trafikli sistemlerde her HTTP isteği için yeni TCP bağlantısı açmak intihardır. **HTTP Keep-Alive** ve **Connection Pooling** kullanarak mevcut açık TCP+TLS bağlantılarını yeniden kullanırız. Java 21–25 ile gelen **Virtual Threads** (`spring.threads.virtual.enabled=true`) sayesinde de bu ağ beklemeleri sırasında işletim sistemi thread'lerini bloklamadan on binlerce eşzamanlı isteği zahmetsizce yönetebiliriz.

## 3. Şifreli Tünel: TLS 1.3 El Sıkışması ve Spring Boot SSL Bundles

TCP bağlantısı kuruldu ama hat hâlâ şifresiz; aradaki herhangi bir yönlendirici kredi kartı numarasını okuyabilir. Devreye **TLS 1.3 (RFC 8446)** girer.

Eski TLS 1.2 el sıkışması, şifreleme algoritmalarında anlaşmak ve anahtar değişimi yapmak için **2 RTT** harcardı. TLS 1.3 ise mühendislik zarafetiyle bunu **1 RTT**'ye indirdi:

- **İyimser Anahtar Paylaşımı:** İstemci daha ilk `ClientHello` mesajında en yaygın anahtar değişimi parametrelerini (`key_share`) peşinen gönderir. 2027 itibarıyla JDK 24/25 ve modern CDN'lerde klasik Eliptik Eğri (`X25519`) ile **Post-Quantum ML-KEM** algoritmasının birleşimi olan hibrit anahtar değişimi (`X25519MLKEM768`) standart hale gelmiştir; yani bugünkü trafiğinizi kaydedip gelecekte kuantum bilgisayarla çözmeye çalışanlara ("Harvest Now, Decrypt Later") kapı kapatılır.
- **SNI ve ALPN:** İstemci `ClientHello` içinde hangi alan adına erişmek istediğini (**SNI** — aynı IP'de birden çok site barındırabilmek için) ve hangi uygulama protokolünü konuşmak istediğini (**ALPN** — örneğin `h2` yani HTTP/2) tek pakette bildirir.
- **0-RTT (Early Data):** Eğer istemci bu sunucuyla yakın zamanda konuştuysa, daha el sıkışma bitmeden ilk pakette şifreli HTTP verisini gönderebilir.

| Özellik | TLS 1.2 | TLS 1.3 (Standart) | TLS 1.3 (0-RTT) |
| :--- | :--- | :--- | :--- |
| **El Sıkışma Süresi** | 2 RTT | 1 RTT | 0 RTT (Tekrarlanan oturum) |
| **Forward Secrecy (İleri Gizlilik)** | Opsiyonel (RSA tehlikeli) | Zorunlu (Sadece ECDHE / ML-KEM) | Zorunlu |
| **Eski Zayıf Şifreler (SHA-1, RC4)** | Desteklenebiliyor | Tamamen kaldırıldı | Tamamen kaldırıldı |
| **Replay Attack Riski** | Yok | Yok | **Var!** (Sadece idempotent `GET` için) |

Spring Boot 3.4+ ve 4.0 ile birlikte TLS sertifika yönetimi artık kâbus gibi `KeyStore` boilerplate kodları gerektirmiyor. **SSL Bundles** sayesinde PEM sertifikalarını doğrudan yapılandırıp, uygulama yeniden başlatılmadan otomatik yenilenmesini (hot-reload) sağlayabiliyoruz:

```yaml
# application.yaml
spring:
  threads:
    virtual:
      enabled: true
  ssl:
    bundle:
      pem:
        payment-api:
          reload-on-update: true
          truststore:
            certificate: "classpath:certs/payment-ca.pem"
          keystore:
            certificate: "file:/etc/certs/client.crt"
            private-key: "file:/etc/certs/client.key"
```

Bu bundle'ı modern Spring `RestClient` ve Java `HttpClient` ile birleştirdiğimizde hem connection pooling, hem TLS 1.3, hem de sıfır kesintili sertifika yenileme tek seferde elimizde olur:

```java
import java.net.http.HttpClient;
import java.time.Duration;
import org.springframework.boot.ssl.SslBundles;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.JdkClientHttpRequestFactory;
import org.springframework.web.client.RestClient;

@Configuration
public class PaymentClientConfig {

    @Bean
    RestClient paymentRestClient(RestClient.Builder builder, SslBundles sslBundles) {
        var sslBundle = sslBundles.getBundle("payment-api");

        HttpClient jdkClient = HttpClient.newBuilder()
                .sslContext(sslBundle.createSslContext())
                .connectTimeout(Duration.ofSeconds(3))
                .version(HttpClient.Version.HTTP_2)
                .build();

        var requestFactory = new JdkClientHttpRequestFactory(jdkClient);
        requestFactory.setReadTimeout(Duration.ofSeconds(5));

        return builder
                .baseUrl("https://api.odeme.com")
                .requestFactory(requestFactory)
                .build();
    }
}
```

## 4. İsteğin Varışı ve Uçtan Uca Gecikme Bütçesi

Tüm bu hazırlık bittiğinde, HTTP isteğiniz (metot, başlıklar ve JSON gövdesi) şifreli tünelden akar, sunucu işler ve yanıtı döner. Peki o Cuma akşamı yaşanan 1.4 saniyelik gizemli yavaşlamanın sebebini nasıl görürsünüz? Tahmin ederek değil, **ölçerek**.

Terminalde `curl` ile her aşamayı milisaniye bazında ayırabilirsiniz:

```bash
curl -w "\nDNS: %{time_namelookup}s\nTCP Connect: %{time_connect}s\nTLS Handshake: %{time_appconnect}s\nTTFB (İlk Byte): %{time_starttransfer}s\nToplam: %{time_total}s\n" \
     -o /dev/null -s https://api.odeme.com/v2/status
```

Prod ortamda ise Spring Boot'un **Micrometer + OpenTelemetry** entegrasyonu sayesinde `http.client.requests` metrikleri ve dağıtık izleme (distributed tracing) span'ları size gecikmenin ağ katmanında mı yoksa karşı sunucunun iş mantığında mı yaşandığını anında söyler.

> **Altın Kural:** Bağlantı kurulumu (DNS + TCP + TLS) pahalıdır; veri taşımak ucuzdur. Eğer İstanbul–Frankfurt hattında 45 ms RTT varsa, soğuk bir bağlantıda daha tek satır iş mantığı çalışmadan 100+ ms kaybetmişsinizdir. Connection pooling ve Keep-Alive olmadan hiçbir mikroservis ölçeklenemez.

## Sık Yapılan Hatalar ve Tuzaklar

- **Her İstek İçin Yeni `HttpClient` Oluşturmak:** `RestClient` veya `HttpClient` nesnesini metot içinde `new` ile oluşturmak, connection pool'u çöpe atmak demektir. Her çağrıda yeniden TCP ve TLS el sıkışması yapılır; hem gecikme patlar hem de soketler `TIME_WAIT` durumunda birikip dosya tanımlayıcılarını (file descriptors) tüketir.
- **0-RTT'yi Durum Değiştiren İsteklerde Açmak:** TLS 1.3'ün 0-RTT özelliği harika görünür ama ağdaki bir saldırgan o ilk şifreli paketi yakalayıp tekrar gönderebilir (replay attack). `POST /api/payments` gibi idempotent olmayan uçlarda 0-RTT asla kabul edilmemelidir.
- **Eksik Sertifika Zinciri (Intermediate CA):** Sunucu yalnızca kendi yaprak sertifikasını gönderip ara (intermediate) sertifikayı unutursa, tarayıcılar bunu bazen önbellekten telafi eder ama Java `HttpClient` acımadan `PKIX path building failed` fırlatır.
- **Sonsuz DNS Önbelleği veya Timeout Koymamak:** `connectTimeout` ve `readTimeout` tanımlanmamış bir HTTP istemcisi, sessizce çöken bir ağ bağlantısında sonsuza kadar bekleyebilir. (Ağ hatalarının bu sessiz yıkımını Ders 4'te detaylıca inceleyeceğiz.)

## Özet ve Altın Kurallar

- Bir HTTPS isteği, veri akışından önce sırasıyla **DNS çözümlemesi**, **TCP 3-Way Handshake (1 RTT)** ve **TLS 1.3 Handshake (1 RTT)** aşamalarından geçer.
- Bulut ve Kubernetes ortamlarında JVM'in `networkaddress.cache.ttl` ayarını mutlaka bilinçli yapılandırın; aksi halde IP rotasyonlarında gizemli erişim hataları yaşarsınız.
- `RestClient` ve altındaki `HttpClient` nesnelerini mutlaka **Singleton Bean** olarak tanımlayıp connection pooling'den faydalanın; asla istek başına oluşturmayın.
- Spring Boot'un **SSL Bundles** (`reload-on-update: true`) özelliği ile TLS 1.3 sertifikalarını kesintisiz yönetin ve mTLS gerektiren servisler arası iletişimde standartlaştırın.
- Performans sorunu yaşadığınızda önce `DNS`, `TCP`, `TLS` ve `TTFB` sürelerini birbirinden ayırın; ölçmeden optimizasyon yapmayın.

## Pratik Görev

1. Yukarıdaki `curl -w` komutunu kullanarak en sık kullandığınız üç farklı API'ye (biri yerel/Türkiye sunucusu, biri Avrupa, biri ABD) ardışık ikişer istek atın; ilk istek ile bağlantı havuzunun devrede olduğu (`curl` içinde aynı komutta iki URL vererek `--next` kullanmadan) ikinci istek arasındaki `time_appconnect` (TLS) ve `time_total` farkını kaydedin.
2. Kendi Spring Boot projenizde (veya yeni bir Spring Boot 3.4+ projesinde) `RestClient` kullanan basit bir health-check istemcisi yazın. Önce her çağrıda yeni `HttpClient` üreterek 100 ardışık istek atın ve toplam süreyi ölçün; ardından `HttpClient`'ı `@Bean` olarak paylaşıp aynı testi tekrarlayın. Aradaki gecikme farkını ve `netstat`/`ss` ile açılan soket sayısını karşılaştırın.

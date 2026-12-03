# Bölüm 15 — Ders 5: Kaos Mühendisliği (Chaos Engineering) ve Felaket Kurtarma (DR)

Dağıtık sistemler dünyasında iki acı gerçek vardır: Birincisi, *"Test edilmemiş bir yedekleme (backup), yedekleme değildir; sadece umut dolu bir disk kullanımıdır."* İkincisi ise, felaketler her zaman ya yılbaşı gecesi ya da Kara Cuma indirimlerinin tam ortasında vurur.

Bölüm 15 boyunca harika bir savunma hattı kurduk: Ders 1'de sistemimizi görünür kıldık, Ders 2'de hata bütçemizi çizdik, Ders 3'te akıllı alarmları bağladık ve Ders 4'te kriz anında nasıl yöneteceğimizi öğrendik. Şimdi son ve en cesur adıma geldik: Felaketin bizi gece 03:00'te gafil avlamasını beklemek yerine, mesai saatinde, herkes kahvesini yudumlarken ve gözlerimiz dashboard'lardayken **sistemimizi kontrollü olarak kendimiz bozmak**. İşte **Kaos Mühendisliği** ve **Felaket Kurtarma (DR)** tam olarak bu aşılama pratiğidir.

## Kaos Mühendisliği Rastgele Fiş Çekmek Değildir

Kaos Mühendisliği duyulduğunda birçok yöneticinin gözünün önüne veri merkezinde rastgele sunucu fişi çeken çılgın bir mühendis gelir. Oysa Kaos Mühendisliği tamamen **bilimsel bir deney disiplinidir** ve beş net adımdan oluşur:

```text
[1. Kararlı Durumu Tanımla] -> [2. Hipotez Kur] -> [3. Küçük Patlama Yarıçapıyla Hata Enjekte Et]
       (SLI/SLO ölç)         ("Failover çalışır")    (Örn: Sadece 1 pod'a +800ms gecikme)
                                                               |
[5. Zayıflığı Onar & Otomatize Et] <--- [4. Gözlemle (OTel/SLI) & Gerekirse Acil Durdur (Abort)]
```

Örneğin hipotezimiz şu olsun: *"Ödeme servisimizin bağlandığı banka API'sine 2 saniye ağ gecikmesi enjekte ettiğimizde, Resilience4j Circuit Breaker 5 saniye içinde açılacak, sistem kuyruğa (fallback) geçecek ve genel başarı SLI'ımız %99.5'in altına düşmeyecektir."*

Eğer deney sırasında patlama yarıçapı (blast radius) büyür ve gerçek kullanıcılar etkilenmeye başlarsa, deney tek tıkla (**Big Red Button / otomatik abort**) durdurulur.

> **Altın Kural:** Ders 1'deki gözlemlenebilirlik ve Ders 2'deki SLO/Hata Bütçesi olmadan **asla** kaos deneyi yapma! Kör bir sisteme kaos enjekte etmek mühendislik değil, sadece kendi kendine kesinti çıkarmaktır. Ayrıca hata bütçen tükenmişse (Feature Freeze), üretim ortamında kaos deneyi yapılmaz.

## Spring Boot, Resilience4j ve Toxiproxy ile Kontrollü Kaos Testi

Kaos mühendisliğine ilk gün doğrudan prodüksiyon Kubernetes kümesinde (Chaos Mesh veya AWS FIS ile) başlamana gerek yok. En yüksek getiriyi, henüz kod CI pipeline'ındayken **Testcontainers + Toxiproxy** ile gerçek ağ arızaları (gecikme, paket kaybı, bağlantı kopması) enjekte ederek alırsın.

Önce Spring Boot 3.4+/4.0 uygulamamızda Resilience4j ile korunan bir dış servis istemcisine bakalım:

```java
package com.bible.payment;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

import java.math.BigDecimal;

@Service
public class ResilientBankClient {

    private static final Logger log = LoggerFactory.getLogger(ResilientBankClient.class);
    private final RestClient restClient;

    public ResilientBankClient(RestClient bankRestClient) {
        this.restClient = bankRestClient;
    }

    public record ChargeResponse(String status, boolean queuedForRetry) {}

    @CircuitBreaker(name = "bankGateway", fallbackMethod = "queuePaymentFallback")
    public ChargeResponse authorize(String orderId, BigDecimal amount) {
        return restClient.post()
                .uri("/v1/authorize")
                .body(new PaymentRequest(orderId, amount))
                .retrieve()
                .body(ChargeResponse.class);
    }

    // Banka API'si çöktüğünde veya zaman aşımına uğradığında devreye giren güvenli liman
    private ChargeResponse queuePaymentFallback(String orderId, BigDecimal amount, Throwable cause) {
        log.warn("Banka geçidi yanıt vermiyor, sipariş asenkron kuyruğa alınıyor: orderId={}, sebep={}",
                orderId, cause.getMessage());
        return new ChargeResponse("PENDING_ASYNC", true);
    }

    private record PaymentRequest(String orderId, BigDecimal amount) {}
}
```

Şimdi bu korumanın gerçekten çalışıp çalışmadığını varsaymak yerine, JUnit 5 + **Testcontainers + Toxiproxy** ile gerçek bir ağ gecikmesi (latency toxic) enjekte ederek kanıtlayalım:

```java
package com.bible.payment;

import eu.rekawek.toxiproxy.ToxiproxyClient;
import eu.rekawek.toxiproxy.model.ToxicDirection;
import org.junit.jupiter.api.Test;
import org.testcontainers.containers.Network;
import org.testcontainers.containers.ToxiproxyContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.math.BigDecimal;

import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
class BankGatewayChaosTest {

    static Network network = Network.newNetwork();

    @Container
    static ToxiproxyContainer toxiproxy = new ToxiproxyContainer("ghcr.io/shopify/toxiproxy:2.9.0")
            .withNetwork(network);

    @Test
    void shouldTriggerFallbackWhenBankNetworkLatencySpikes() throws Exception {
        var client = new ToxiproxyClient(toxiproxy.getHost(), toxiproxy.getControlPort());
        var proxy = client.createProxy("bank-api", "0.0.0.0:8666", "mock-bank:8080");

        // Kaos Enjeksiyonu: Upstream ağ hattına 3 saniye gecikme + 500ms jitter ekle!
        proxy.toxics().latency("extreme-latency", ToxicDirection.DOWNSTREAM, 3_000).setJitter(500);

        // RestClient 1 saniye timeout ile yapılandırılmış; CircuitBreaker fallback'e düşmeli
        var bankClient = buildBankClientPointingTo(toxiproxy.getHost(), toxiproxy.getMappedPort(8666));
        var response = bankClient.authorize("ORD-2027-99", new BigDecimal("499.90"));

        assertThat(response.queuedForRetry()).isTrue();
        assertThat(response.status()).isEqualTo("PENDING_ASYNC");
    }
}
```

İşte bu kadar net: Ağ bağlantısını kopardığında veya veritabanını 3 saniye yavaşlattığında sisteminin çökmeyip zarifçe **graceful degradation** (kontrollü yetenek kısma) yaptığını her build'de otomatik doğruluyorsun!

## Felaket Kurtarma (DR): RPO, RTO ve FinOps Dengesi

Kaos testleri tekil servis veya zone arızalarını kapsar. Peki ya tüm bir bulut bölgesi (örneğin `eu-central-1`) tamamen giderse veya fidye yazılımı (ransomware) birincil veritabanını şifrelerse? Burada **Felaket Kurtarma (Disaster Recovery — DR)** planın devreye girer ve iki temel metrikle ölçülür:

* **RPO (Recovery Point Objective):** *"En fazla ne kadarlık veri kaybını göze alabiliriz?"* (Örn: RPO = 5 dakika demek, en kötü senaryoda son 5 dakikalık işlemlerin kaybolabileceği anlamına gelir.)
* **RTO (Recovery Time Objective):** *"Sistemin yeniden ayağa kalkması en fazla ne kadar sürebilir?"* (Örn: RTO = 15 dakika.)

Tıpkı Ders 2'deki "Dokuzlar" ekonomisi gibi, RPO ve RTO'yu sıfıra yaklaştırdıkça bulut (FinOps) faturası katlanarak artar:

| DR Stratejisi | Tipik RPO | Tipik RTO | Maliyet (FinOps) | Nasıl Çalışır? |
| :--- | :--- | :--- | :--- | :--- |
| **Backup & Restore** | Saatler | Saatler | En düşük ($) | Sadece düzenli veritabanı snapshot'ı başka bölgeye (immutable bucket) kopyalanır. |
| **Pilot Light** | Dakikalar | 15–60 dakika | Düşük-Orta ($$) | İkinci bölgede sadece veritabanı replikası canlıdır; uygulama sunucuları kapalıdır, krizde Terraform ile açılır. |
| **Warm Standby** | Saniyeler–Dakikalar | Dakikalar | Orta-Yüksek ($$$) | İkinci bölgede sistemin küçültülmüş (ör. %20 kapasiteli) canlı bir kopyası sürekli çalışır; trafik DNS ile kaydırılır. |
| **Multi-Region Active-Active** | ~0 (Sıfıra yakın) | ~0 (Anlık) | En yüksek ($$$$) | İki veya daha fazla bölge aynı anda canlı trafik alır; biri düşerse diğeri kesintisiz devam eder. |

> **Mühendis Notu (GameDay Tatbikatları):** Kağıt üzerinde harika duran DR planlarının %70'i ilk gerçek tatbikatta patlar: İkinci bölgedeki KMS şifreleme anahtarı eksiktir, Terraform state'i kilitlidir veya DNS TTL değeri 24 saat unutulmuştur! 2027'nin en iyi mühendislik ekipleri yılda en az iki kez **GameDay** (Canlı Felaket Tatbikatı) düzenleyip birincil bölgeyi kontrollü olarak kapatır ve gerçekten RTO/RPO hedeflerini tutup tutmadıklarını kronometreyle ölçer.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Tekrar Deneme Fırtınası (Retry Storm):** Bir servis yavaşladığında ona bağlı 10 mikroservis aynı anda 5'er kez retry atarsa, trafiği 50 katına çıkarıp kendi kendini DDoS'larsın! Her zaman **Exponential Backoff + Jitter** ve **Retry Budget / Circuit Breaker** kullan.
2. **Yedekleri Aynı Hesapta ve Değiştirilebilir (Mutable) Tutmak:** Bir saldırgan ana bulut hesabını ele geçirdiğinde üretim veritabanıyla birlikte aynı hesaptaki tüm yedekleri de 10 saniyede silebilir. Yedekler mutlaka **ayrı bir güvenlik hesabında** ve **WORM / Object Lock (Immutable)** kilidiyle saklanmalıdır.
3. **Sadece Altyapı Kaosu Yapıp Uygulamayı Unutmak:** Pod öldürmek (Kubernetes Pod Chaos) kolaydır ama gerçek felaketler genelde *yavaşlayan* veritabanı bağlantılarından (connection pool exhaustion) veya bozuk üçüncü parti JSON yanıtlarından çıkar. Gecikme (latency) enjeksiyonu, pod öldürmekten çok daha öğreticidir.
4. **Sürpriz Prodüksiyon Kaosu:** Ekibe haber vermeden prodüksiyonda kaos testi açmak, nöbetçileri paniğe sürükler ve güveni yok eder. Kaos deneyleri (en azından ekip olgunlaşana kadar) planlı, duyurulmuş ve küçük patlama yarıçapıyla yapılmalıdır.

## Özet ve Altın Kurallar

* **Güvenilirlik varsayılmaz, kanıtlanır:** Kaos Mühendisliği, sisteminin arıza anında gerçekten beklediğin gibi davrandığını bilimsel deneylerle doğrulama sanatıdır.
* **Kaosu sola kaydır (Shift Left):** Prodüksiyona çıkmadan önce Testcontainers ve Toxiproxy ile ağ gecikmesi ve kopma senaryolarını CI testlerine göm.
* **RPO ve RTO'yu iş birimiyle birlikte belirle:** Her servisin Active-Active olmasına gerek yok; kritik ödeme çekirdeğine Warm Standby/Active-Active, raporlama servisine Backup & Restore uygulayarak FinOps dengesini koru.
* **GameDay olmadan DR planı sadece bir romandır:** Yedeklerini düzenli olarak geri yükle (restore test) ve failover adımlarını yılda en az iki kez canlı tatbikatla doğrula.

## Pratik Görev

Bölüm 15'i gerçek bir mühendislik şöleniyle kapat:

1. Ders 1–2'deki Spring Boot ödeme servisine yukarıdaki gibi `Resilience4j` Circuit Breaker ve 1 saniyelik `RestClient` timeout ekle.
2. `Testcontainers` + `Toxiproxy` kullanarak iki kaos testi yaz:
   * **Deney 1 (Gecikme):** Upstream banka servisine 2.500 ms gecikme enjekte et ve fallback mekanizmasının devreye girdiğini doğrula.
   * **Deney 2 (Kısmi İyileşme):** Toxic'i kaldır (`toxic.remove()`), Circuit Breaker'ın `HALF_OPEN` -> `CLOSED` durumuna geçerek sistemi otomatik iyileştirdiğini (self-healing) gözlemle.
3. Kendi şirketindeki veya hayali projenin en kritik 3 servisi için bir **DR Tablosu** çıkar: Her servisin RPO/RTO hedefini, seçtiğin DR stratejisini ve bir sonraki GameDay'de test edeceğin ilk 3 senaryoyu tek sayfada belgele. Tebrikler — artık sistemlerini sadece yazan değil, onları 7/24 gözlemleyen, koruyan ve fırtınada bile ayakta tutan gerçek bir SRE zihniyetine sahipsin!

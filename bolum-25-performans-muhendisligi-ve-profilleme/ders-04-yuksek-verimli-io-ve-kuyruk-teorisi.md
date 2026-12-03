# Bölüm 25 — Ders 4: Yüksek Verimli (High-Throughput) I/O ve Kuyruk Teorisi (Little's Law)

Bir kahve dükkanı hayal edin. Barista bir kahveyi ortalama 30 saniyede hazırlıyor. Dükkâna dakikada 1 müşteri geliyorsa herkes mutlu (doluluk %50). Dakikada 1,6 müşteri gelirse biraz beklersiniz ama işler yürür (doluluk %80). Peki dakikada 1,95 müşteri gelmeye başlarsa ne olur? Kuyruk sadece biraz uzamaz; **kapıdan sokağa taşar ve bekleme süresi sonsuza doğru fırlar**.

Yazılım sistemleri de tıpkı o kahve dükkanı gibi **Kuyruk Teorisi** yasalarına boyun eğer. Ders 3'te veritabanı ve ağ darboğazlarını temizledik; peki servisiniz saniyede 20.000 isteğe çıktığında kaç thread, kaç pod ve ne kadar bellek gerekeceğini nasıl hesaplayacaksınız? Göz kararıyla değil, kuyruk teorisinin en güçlü formülü olan **Little's Law** ve 2027'nin yüksek verimli I/O mimarileriyle.

## 1. Little's Law (L = λ × W): Kapasite Planlamasının Sihirli Formülü

1961'de John Little tarafından kanıtlanan bu yasa, istikrarlı her sistem için geçerlidir ve sadece üç harften oluşur:

**`L = λ × W`**
- **`L` (Concurrency):** Sistemin içinde aynı anda işlenen (veya bekleyen) istek sayısı.
- **`λ` (Throughput / Arrival Rate):** Saniyede sisteme gelen (ve tamamlanan) istek sayısı (RPS).
- **`W` (Latency / Response Time):** Bir isteğin sistemde geçirdiği ortalama toplam süre (saniye).

Hemen gerçek bir Spring Boot hesabıyla test edelim. Diyelim ki ödeme API'niz saniyede `λ = 1.000` istek alıyor ve her istek ortalama `W = 0,05` saniye (50 ms) sürüyor. Sistemde aynı anda kaç eşzamanlı işlem (thread/coroutine) bulunur?
`L = 1.000 × 0,05 = 50` eşzamanlı istek. Varsayılan 200 thread'li Tomcat havuzu bunu güle oynaya taşır.

Şimdi dış bankanın API'si yavaşlasın ve `W` bir anda `0,5` saniyeye (500 ms) çıksın:
`L = 1.000 × 0,5 = 500` eşzamanlı istek! Eğer Tomcat havuzunuz 200 ile sınırlıysa, geriye kalan 300 istek kuyrukta beklemeye başlar; kuyrukta beklemek `W`'yi daha da büyütür, `W` büyüdükçe `L` patlar ve sistem **hokey sopası (hockey-stick)** eğrisine girip kilitlenir:

```text
Gecikme (p99 Latency)
  ^
  |                                              *  (Sistem kilitlendi!)
  |                                             *
  |                                           *
  |                                        *
  |                                    *     <-- Kırılma noktası (%75-%80)
  |                            *  *
  |     *  *  *  *  *  *  *
  +------------------------------------------------> Doluluk Oranı (ρ)
  0%      20%     40%     60%     80%     95%   100%
```

> **Altın Kural:** Bir kaynağı (CPU, DB bağlantısı, thread havuzu) yüzde 100 dolulukla çalıştıramazsınız. Kuyruk teorisine göre (`bekleme ≈ ρ / (1 - ρ)`) yüzde 80 doluluktan sonra gecikme doğrusal değil, **üstel** artar. Trafik patlamaları için daima yüzde 25–30 kapasite payı (headroom) bırakın.

## 2. 2027'de Yüksek Verimli I/O: Virtual Threads mi, Reactive mi?

Yüksek eşzamanlılık (`L = 10.000+`) gerektiren I/O ağırlıklı servislerde klasik OS Platform Thread'leri (her biri ~1 MB stack belleği ve ağır çekirdek context-switch maliyeti) hızla duvara toslar. 2027'nin Java 21–25 LTS ekosisteminde önünüzde üç ana model vardır:

| I/O Modeli | Bellek / İstek | Kod Karmaşıklığı | En Güçlü Olduğu Senaryo |
| :--- | :--- | :--- | :--- |
| **Platform Threads (Klasik)** | ~1 MB stack | Düşük (okunaklı imperatif) | Düşük eşzamanlılık (`< 500`), CPU ağırlıklı işler |
| **Virtual Threads (Java 21–25)** | Birkaç KB | Düşük (senkron yaz, asenkron çalışsın) | Yüksek I/O eşzamanlılığı (`10k+`), Spring MVC, DB + REST/AI çağrıları |
| **Reactive (WebFlux / Netty)** | Çok düşük | Yüksek (reaktif operatörler, zor debug) | Ultra düşük gecikmeli API Gateway, streaming, backpressure yoğun boru hatları |

Java 24/25 ile gelen **JEP 491** sayesinde `synchronized` blokları içinde yaşanan *carrier thread pinning* sorunu da tarihe karıştı. Artık Spring Boot 3.4+/4.0 uygulamalarının büyük çoğunluğunda tek satırla Virtual Threads açmak hem okunabilirlik hem de yüksek verim (high-throughput) açısından kazanan stratejidir:

```yaml
# application.yml
spring:
  threads:
    virtual:
      enabled: true
server:
  tomcat:
    accept-count: 100 # Sınırsız kuyruk yerine kontrollü kabul kuyruğu
```

## 3. Geri Basınç (Backpressure) ve Yük Atma (Load Shedding)

Virtual Threads açtığınızda çok tehlikeli bir yanılgı doğar: *"Artık 100.000 eşzamanlı isteği kabul edebilirim!"* Evet, JVM 100.000 sanal thread açar; ama arkanızdaki PostgreSQL veya üçüncü parti LLM API'si aynı anda sadece 50 isteği kaldırabiliyorsa ne olur? Tüm 100.000 istek içeride birikir, bellek dolar ve kimse zamanında yanıt alamaz.

Çözüm **sınırlı eşzamanlılık (Bounded Concurrency)** ve **yük atma (Load Shedding)** uygulamaktır. Sınırsız kuyruklar sistemlerin en büyük düşmanıdır. Sistem kapasitesine ulaştığında gelen fazladan isteği 30 saniye bekletip timeout'a düşürmek yerine, **1 milisaniyede `503 Service Unavailable`** dönerek içerideki müşterileri kurtarın.

Spring Boot + **Resilience4j** (veya `java.util.concurrent.Semaphore`) ile dış bir servise veya pahalı bir I/O kaynağına giden Virtual Thread sayısını zarifçe sınırlayabilirsiniz:

```java
package com.bible.perf.io;

import io.github.resilience4j.bulkhead.BulkheadFullException;
import io.github.resilience4j.bulkhead.annotation.Bulkhead;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;
import org.springframework.web.server.ResponseStatusException;

@Service
public class RiskScoringClient {

    private final RestClient restClient;

    public RiskScoringClient(RestClient.Builder builder) {
        this.restClient = builder.baseUrl("https://risk.internal").build();
    }

    // Aynı anda en fazla 40 eşzamanlı I/O çağrısına izin ver; fazlasını hemen reddet
    @Bulkhead(name = "riskApi", type = Bulkhead.Type.SEMAPHORE, fallbackMethod = "shedLoad")
    public RiskScore evaluate(String userId) {
        return restClient.get()
                .uri("/v1/scores/{id}", userId)
                .retrieve()
                .body(RiskScore.class);
    }

    @SuppressWarnings("unused")
    private RiskScore shedLoad(String userId, BulkheadFullException ex) {
        // Kuyruğu şişirip tüm servisi çökertmek yerine kontrollü yük atma (Load Shedding)
        throw new ResponseStatusException(
                HttpStatus.SERVICE_UNAVAILABLE,
                "Risk servisi yoğun, lütfen kısa süre sonra tekrar deneyin."
        );
    }

    public record RiskScore(String userId, int score) {}
}
```

```yaml
# application.yml
resilience4j:
  bulkhead:
    instances:
      riskApi:
        max-concurrent-calls: 40
        max-wait-duration: 50ms # 50 ms'den fazla kuyrukta bekleme, hızlı reddet!
```

> **Mühendis Notu:** Virtual Threads kullanırken **asla thread havuzu (ThreadPoolBulkhead)** ile sınırlama yapmayın; Virtual Thread'ler havuzlanmak için değil, her görevde sıfırdan oluşturulup atılmak için tasarlanmıştır. Eşzamanlılığı daima `Semaphore` veya `Bulkhead.Type.SEMAPHORE` ile sınırlayın.

## Sık Yapılan Hatalar ve Tuzaklar

- **Sınırsız Kuyruklar (Unbounded Queues):** `Executors.newFixedThreadPool()` veya kapasitesiz `LinkedBlockingQueue` kullanımı, trafik patlamasında tüm istekleri bellekte biriktirir. Gecikme dakikalara çıkar, istemci çoktan vazgeçtiği (retry attığı) halde sunucu hâlâ ölü istekleri işler ve sonunda OOM ile çöker. Her kuyruğun mutlaka üst sınırı (bound) olmalıdır.
- **Koordineli İhmal (Coordinated Omission) Tuzağı:** Yük testi aracınız bir isteğin yanıtını bekleyip sonra yenisini gönderiyorsa (closed-loop), sunucu donduğunda test aracı da durur ve raporlarda gerçek p99 gecikmesini gizler. Gerçekçi testler için sabit varış hızı (open-loop, örn. `k6` `constant-arrival-rate`) kullanın.
- **Virtual Threads ile CPU-Bound İş Yapmak:** Virtual Threads sadece I/O beklerken (socket, disk, kilit) sihir yaratır. 10.000 sanal thread ile video işleme veya ağır kriptografi yaparsanız, toplam işlem hızı fiziksel CPU çekirdeği sayısını geçemez; aksine zamanlama yükü artar.
- **Timeout Olmadan Retry Yapmak:** Gecikme artınca (`W` büyüyünce) istemciler agresif retry atarsa, sisteme gelen hız (`λ`) bir anda 3 katına çıkar. Buna **Retry Storm** denir. Daima *exponential backoff + jitter* ve *circuit breaker* kullanın.

## Özet ve Altın Kurallar

- **Kapasiteyi Little's Law ile hesapla:** `L = λ × W` formülüyle hem normal trafikte hem de gecikme 5 katına çıktığında gereken eşzamanlılığı önceden bil.
- **%80 doluluk sınırına saygı duy:** Hokey sopası eğrisine girdikten sonra sistem kendi kendini kurtaramaz; autoscaling'i yüzde 65–70 dolulukta tetikle.
- **I/O ağırlıklı servislerde Virtual Threads seç:** Java 21–25'te imperatif kodun basitliğini koruyarak yüksek eşzamanlılık elde et; sınırlamayı `Semaphore` ile yap.
- **Sınırsız kuyruk kurma, yük at (Load Shedding):** Kapasite dolduğunda 100 kişiyi birden timeout'a düşürmek yerine, fazladan gelen 10 kişiye hızlıca `503` dön.
- **Yük testini open-loop yap:** Coordinated Omission yanılgısına düşmemek için sabit istek hızıyla test koş.

## Pratik Görev

Bir Spring Boot 3.4+/4.0 servisinde `spring.threads.virtual.enabled=true` açın ve içine 200 ms yapay gecikme (`Thread.sleep(200)`) eklenmiş bir `/api/quote` uç noktası yazın.

1. **Little's Law hesabı:** Bu uç noktaya saniyede `λ = 500` istek gönderdiğinizde sistemde aynı anda kaç aktif sanal thread (`L`) olacağını kâğıt üzerinde hesaplayın.
2. Uç noktaya Resilience4j `@Bulkhead(type = SEMAPHORE)` ekleyip `max-concurrent-calls: 80` ve `max-wait-duration: 20ms` tanımlayın.
3. `k6` (`constant-arrival-rate: 500/s`) ile 30 saniye yük gönderin; başarılı 200 yanıtlarının p99 gecikmesinin nasıl sabit (~210 ms) kaldığını, fazladan gelen trafiğin ise sistemi kilitlemeden temiz bir `503` ile nasıl elendiğini gözlemleyin.

Sistemimiz artık ışık hızında ve kaya gibi sağlam. Peki bu devasa veri merkezlerinin yaktığı elektrik ve karbon ayak izi ne olacak? Bölümümüzün final dersinde **Sürdürülebilir Yazılım (Green Software) ve Enerji Verimliliği** konusunu masaya yatıracağız.

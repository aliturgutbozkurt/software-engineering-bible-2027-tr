# Bölüm 15 — Ders 1: Log, Metrik ve Trace: OpenTelemetry ve Spring Boot Actuator/Micrometer

Saat gece 03:17. Telefonun acı acı çalıyor. E-ticaret platformunun ödeme servisi rastgele `500 Internal Server Error` fırlatıyor. Gözlerini ovuşturup dashboard'u açıyorsun: CPU %18, bellek tertemiz, veritabanı bağlantıları yemyeşil. "İzleme (monitoring) sistemim her şey yolunda diyor ama müşteriler Twitter'da bizi linç ediyor!" İşte o an, **monitoring** ile **observability (gözlemlenebilirlik)** arasındaki acı farkla tanıştığın andır.

Monitoring sana *bildiğin bilinmeyenleri* söyler: "CPU %90'ı geçti mi? Disk doldu mu?" Observability ise sistemini yeniden deploy etmeden, koduna yeni `System.out.println` satırları eklemeden *bilmediğin bilinmeyenleri* sorabilme yeteneğidir: "Neden sadece İstanbul'daki iOS kullanıcıları, 1000 TL üzeri sepetlerde ve üçüncü parti kampanya kuponu kullandığında timeout yiyor?" 2027'nin dağıtık, mikroservis ve AI ajanlarıyla örülü dünyasında gözlemlenebilirlik bir lüks değil, gece uyuyabilmenin temel şartıdır.

## Gözlemlenebilirliğin Üç Sütunu (ve Neden Tek Başlarına Yetmezler?)

Gözlemlenebilirliği bir acil servis doktorunun teşhis araçlarına benzetebilirsin:

* **Metrikler (Metrics):** Hastanın nabzı ve ateşidir. Sayısal zaman serileridir (örneğin saniyedeki istek sayısı, p99 gecikme, hata oranı). Çok ucuzdur, hızlıca alarm üretir ama *neden* sorusunu cevaplamaz.
* **Trace'ler (Distributed Traces):** Hastanın röntgenidir. Bir isteğin API Gateway'den girip 7 mikroservis ve 2 Kafka topic'inden geçerek veritabanına ulaşana kadar yaptığı yolculuğu milisaniye milisaniye gösterir. Darboğazın *nerede* olduğunu nokta atışı bulur.
* **Loglar (Structured Logs):** Doktorun detaylı muayene notlarıdır. O an o serviste tam olarak *ne* olduğunu (hata mesajı, iş kuralı ihlali, bağlam) anlatır.

| Sinyal | Cevapladığı Soru | Maliyet & Kardinalite | 2027 Java / Spring Ekosistemi | Tipik Örnek |
| :--- | :--- | :--- | :--- | :--- |
| **Metrik** | "Bir sorun var mı, ne kadar büyük?" | Çok düşük (düşük kardinalite zorunlu) | Micrometer + Prometheus / OTLP | `http_server_requests_seconds` p99 = 1.8s |
| **Trace** | "İstek nerede takıldı veya patladı?" | Orta (sampling ile yönetilir) | Micrometer Tracing + OpenTelemetry | `traceId=4bf92f...`, `payment-db` span'i 1.5s |
| **Log** | "Bu span içinde tam olarak ne oldu?" | Yüksek (metin/JSON depolama) | Spring Boot Structured Logging (ECS/JSON) | `{"level":"ERROR","traceId":"4bf92f...","msg":"Card declined"}` |

> **Altın Kural:** Birbirine bağlanmamış log, metrik ve trace sadece pahalı gürültüdür. Gerçek güç **korelasyondadır**: Metrikte ani bir p99 sıçraması gördüğünde (Exemplar üzerinden) tek tıkla ilgili `traceId`'ye, oradan da o isteğe ait filtrelenmiş JSON loglarına atlayabilmelisin.

## OpenTelemetry Mimarisi: Vendor Lock-in'e Elveda

Bundan birkaç yıl önce Datadog'dan Grafana Stack'e ya da New Relic'ten ClickHouse tabanlı kendi çözümüne geçmek demek, yüzlerce serviste ajan ve SDK değiştirmek demekti. 2027 itibarıyla bu tartışma kapandı: **OpenTelemetry (OTel)** artık tartışmasız endüstri standardı.

Buradaki gizli kahraman **OpenTelemetry Collector** bileşenidir. Uygulaman telemetri verisini doğrudan Prometheus'a veya Jaeger'a değil, standart **OTLP (OpenTelemetry Protocol)** üzerinden Collector'a yollar. Geri kalan tüm kirli işleri Collector halleder:

```text
+-------------------------------------------------------+
|  Spring Boot 3.4+ / 4.0 Uygulaması (Java 21–25 LTS)   |
|  [Micrometer Observation] + [Structured JSON Logging] |
+---------------------------+---------------------------+
                            | OTLP (gRPC / HTTP)
                            v
+-------------------------------------------------------+
|              OpenTelemetry Collector                  |
|  [Receivers] -> [Processors: Batch, PII Mask,         |
|                  Tail-Based Sampling] -> [Exporters]  |
+---------+--------------------+--------------------+---+
          |                    |                    |
          v                    v                    v
   +-------------+      +-------------+      +-------------+
   | Prometheus/ |      |   Tempo /   |      |   Loki /    |
   |    Mimir    |      |   Jaeger    |      | ClickHouse  |
   +-------------+      +-------------+      +-------------+
```

Bu mimariyle yarın observability satıcını değiştirmek istediğinde Java kodunda tek bir satır bile değiştirmezsin; sadece Collector'ın YAML dosyasındaki `exporters` bölümünü güncellersin.

## Spring Boot 3.4+/4.0 ile Tek API, Üç Sinyal: Micrometer Observation

Spring ekosisteminin en zarif hamlelerinden biri **Micrometer Observation API** oldu. Eskiden hem `MeterRegistry` ile sayaç/timer yazıp hem de ayrı bir `Tracer` ile span açardık. Artık tek bir `Observation` oluşturuyoruz; Spring bunu otomatik olarak hem **metriğe** (süre + sayı) hem de **trace span'ine** dönüştürüyor.

Üstelik Spring Boot 3.4+ ve 4.0 ile yerleşik gelen **Structured Logging** özelliği sayesinde Logback XML'leriyle boğuşmadan, tek bir özellik ile ECS veya Logstash uyumlu JSON logları üretebiliyoruz. `traceId` ve `spanId` alanları MDC üzerinden her JSON log satırına otomatik ekleniyor.

Modern Java (Java 21–25 LTS) ve Spring Boot ile gerçekçi bir ödeme servisi enstrümantasyonuna bakalım:

```java
package com.bible.payment;

import io.micrometer.common.KeyValue;
import io.micrometer.observation.Observation;
import io.micrometer.observation.ObservationRegistry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;

@Service
public class PaymentService {

    private static final Logger log = LoggerFactory.getLogger(PaymentService.class);
    private final ObservationRegistry observationRegistry;
    private final BankGatewayClient bankClient;

    public PaymentService(ObservationRegistry observationRegistry, BankGatewayClient bankClient) {
        this.observationRegistry = observationRegistry;
        this.bankClient = bankClient;
    }

    public record PaymentCommand(String orderId, String provider, BigDecimal amount) {}
    public record PaymentReceipt(String transactionId, String status) {}

    public PaymentReceipt charge(PaymentCommand cmd) {
        return Observation.createNotStarted("payment.charge", observationRegistry)
                // DİKKAT: Metrik etiketine gider -> sadece sınırlı sayıda değer (low cardinality)
                .lowCardinalityKeyValue("payment.provider", cmd.provider())
                // DİKKAT: Sadece Trace span'ine gider -> sonsuz değer olabilir (high cardinality)
                .highCardinalityKeyValue("order.id", cmd.orderId())
                .observe(() -> {
                    log.atInfo()
                       .addKeyValue("orderId", cmd.orderId())
                       .addKeyValue("provider", cmd.provider())
                       .log("Ödeme işlemi başlatılıyor");

                    var receipt = bankClient.authorize(cmd.orderId(), cmd.amount());

                    log.atInfo()
                       .addKeyValue("transactionId", receipt.transactionId())
                       .addKeyValue("status", receipt.status())
                       .log("Ödeme işlemi tamamlandı");
                    return receipt;
                });
    }
}
```

Burada iki kritik detay var:
1. `lowCardinalityKeyValue` hem metrik etiketi hem trace attribute'u olur. `provider` ("iyzico", "stripe", "garanti") gibi sınırlı değerler buraya konur.
2. `highCardinalityKeyValue` **sadece** trace span'ine eklenir; metrik veritabanını patlatmaz. `orderId` veya `userId` gibi benzersiz değerler mutlaka buraya yazılmalıdır.

Şimdi bu servisin `application.yaml` konfigürasyonuna bakalım:

```yaml
spring:
  application:
    name: payment-service
  threads:
    virtual:
      enabled: true # Java 21-25 Virtual Threads aktif

logging:
  structured:
    format:
      console: ecs # Elastic Common Schema JSON çıktısı (traceId/spanId otomatik dahil)

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  tracing:
    sampling:
      probability: 1.0 # Dev için 1.0; prod'da OTel Collector tail-sampling tercih et
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
    metrics:
      export:
        url: http://otel-collector:4318/v1/metrics
        step: 15s
```

> **Mühendis Notu (Virtual Threads ve Bağlam Taşıma):** Java 21–25 ile hayatımıza giren Virtual Threads milyonlarca eşzamanlı görevi ucuzlaştırırken, eski usul `ThreadLocal` tabanlı trace bağlamı taşıma alışkanlıklarını zorladı. Spring Boot 3.4+/4.0, `RestClient`, `WebClient` ve `@Async` katmanlarında Micrometer Context Propagation'ı otomatik olarak devralır. Ancak kendi `ExecutorService` havuzunu veya `StructuredTaskScope` yapını kuruyorsan, `ContextExecutorService.wrap(...)` kullanmayı unutma; yoksa alt thread'lerde `traceId` buhar olup uçar!

## Sık Yapılan Hatalar ve Tuzaklar

Üretim ortamında en tecrübeli ekipleri bile gece yarısı terleten dört klasik tuzak vardır:

1. **Yüksek Kardinalite Patlaması (High Cardinality Explosion):** Bir geliştirici iyi niyetle metrik tag'ine `userId`, `orderId` veya tam URL (`/orders/984723`) ekler. Prometheus milyonlarca yeni zaman serisi oluşturmaya çalışır ve 10 dakika içinde `OOMKilled` olur. Kural basit: Metrik etiketlerinin alabileceği farklı değer sayısı yüzlerle sınırlı kalmalıdır.
2. **%100 Head-Based Sampling Fatura Şoku:** Prodüksiyonda saniyede 5.000 istek alan bir sistemde her `200 OK` isteğinin trace'ini saklamak, ay sonunda bulut faturanı ikiye katlar. Çözüm: Uygulamadan Collector'a veriyi gönderip Collector tarafında **Tail-Based Sampling** yapmak — yani tüm hatalı (`5xx`) ve yavaş (`>500ms`) isteklerin %100'ünü saklarken, normal ve hızlı isteklerin sadece %1–5'ini tutmak.
3. **Loglara Hassas Veri (PII) Sızdırmak:** Java `record` nesnelerinin otomatik ürettiği `toString()` çıktısını doğrudan loglamak büyük bir tuzaktır. T.C. kimlik numarası, e-posta, kredi kartı veya JWT token loglara düştüğü an hem güvenlik ihlali hem KVKK/GDPR krizi doğar. Hassas alanları DTO'da maskele ve OTel Collector'da `transform`/`redaction` işlemcisiyle ikinci bir güvenlik ağı kur.
4. **Health Check Gürültüsü:** Kubernetes her 5 saniyede bir `/actuator/health/liveness` endpoint'ini dürter. Bu endpoint'leri trace'ten hariç tutmazsan (örneğin `ObservationPredicate` ile filtrelemezsen), trace depolama kotanın yarısını "evet hâlâ hayattayım" kayıtlarıyla doldurursun.

## Özet ve Altın Kurallar

* **Monitoring belirtileri, Observability kök nedeni gösterir:** Sistemini dışarıdan sorduğun yeni sorulara kod değiştirmeden cevap verebilecek şekilde tasarla.
* **Üç sinyali `traceId` ile birbirine dik:** Metrik alarmı çaldığında tek adımda ilgili trace'e ve JSON loglara inemiyorsan gözlemlenebilirliğin eksiktir.
* **OpenTelemetry + Micrometer Observation kombinasyonunu standartlaştır:** Uygulama kodunu satıcılardan (vendor) tamamen izole et; örnekleme ve maskelemeyi OTel Collector'a devret.
* **Kardinalite disiplinine sadık kal:** Sınırlı değerleri `lowCardinalityKeyValue`, benzersiz ID'leri yalnızca `highCardinalityKeyValue` veya structured log alanlarına yaz.

## Pratik Görev

Kendi lokalinde sıfırdan uçtan uca bir gözlemlenebilirlik döngüsü kur:

1. Spring Boot 3.4+ (Java 21+) projene `spring-boot-starter-actuator`, `micrometer-tracing-bridge-otel`, `opentelemetry-exporter-otlp` ve `micrometer-registry-otlp` bağımlılıklarını ekle.
2. Docker üzerinden tek komutla Grafana'nın resmi hepsi-bir-arada OTel yığınını kaldır:
   ```bash
   docker run -p 3000:3000 -p 4317:4317 -p 4318:4318 --rm grafana/otel-lgtm
   ```
3. Yukarıdaki `PaymentService` örneğini bir REST endpoint'ine bağla; isteklerin %20'sinde yapay olarak `Thread.sleep(600)` gecikmesi, %10'unda ise `IllegalStateException` fırlat.
4. `http://localhost:3000` (Grafana) arayüzünü açıp **Explore** ekranında önce Prometheus metriğindeki p99 sıçramasını gör, ardından Tempo'da yavaş/hatalı span'i bul ve `order.id` etiketiyle o isteğin Loki'deki (veya konsoldaki) JSON log satırını `traceId` üzerinden eşleştir. Bir sonraki derste bu metrikleri kullanarak nasıl **SLI, SLO ve Hata Bütçesi** tanımlayacağımızı konuşacağız!

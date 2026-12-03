# Bölüm 18 — Ders 4: Yük, Stres ve Performans Testleri (k6 ve Darboğaz Avı)

"Büyük İndirim Gecesi" saat 20:00'de başladı. Ders 3'te yazdığımız Testcontainers entegrasyon testleri yemyeşildi, tekil istekler 35 milisaniyede dönüyordu. 20:02'de eşzamanlı kullanıcı sayısı 4.000'e çıktı. Dashboard'a bakan yönetici gülümsedi: *"Ortalama yanıt süresi 180 ms, fena değil!"* Ama Twitter/X'te müşteriler isyan ediyordu. Çünkü **p99 gecikme (latency) 11.4 saniyeye** fırlamış, her 20 müşteriden biri ödeme ekranında timeout yiyip rakip siteye gitmişti.

İstatistikte acımasız bir gerçek vardır: Bir odaya Bill Gates girdiğinde odadaki herkesin ortalama serveti milyar dolar olur, ama kimsenin cebinde ekstra para yoktur. Performans mühendisliğinde de **ortalama (average) yalan söyler; p95 ve p99 (yüzdelik dilimler) gerçeği söyler.** Bu derste Grafana **k6** ile sistemimizi bilimsel olarak nasıl terleteceğimizi ve **Java 25 / Spring Boot 4.0** dünyasında gerçek darboğazı nasıl yakalayacağımızı göreceğiz.

---

## Beş Farklı Performans Testi ve Doğru Soruyu Sormak

"Hadi bir yük testi koşalım" demek tek başına anlamsızdır. Ne aradığını bilmeden koşulan test, röntgen çekmeden ameliyata girmeye benzer. 2027'de olgun mühendislik ekipleri beş temel performans testi türünü bilinçli olarak ayırır:

| Test Türü | Trafik Profili | Cevapladığı Soru | Neyi Yakalar? |
| :--- | :--- | :--- | :--- |
| **Smoke Test** | 1–5 sanal kullanıcı (VU), 1 dk | Test betiğim ve temel endpoint'ler ayakta mı? | Yanlış URL, bozuk auth token, temel konfigürasyon hatası. |
| **Load Test (Yük)** | Normal + beklenen tepe trafik (örn. 500 RPS) | Günlük zirve saatte SLO'larımızı (p95 < 200 ms) tutturuyor muyuz? | Yavaş SQL sorguları, eksik indeks, yetersiz connection pool. |
| **Stress Test (Stres)** | Kapasitenin %150–300'üne kademeli artış | Sistem nerede kırılıyor ve kırılırken zarifçe (graceful) mi çöküyor? | Thread/pool tükenmesi, OOM, Resilience4j rate-limiter eksikleri. |
| **Spike Test (Ani Zirve)** | 10 saniyede 10x ani trafik patlaması | Push bildirim veya kampanya anında autoscaler yetişebiliyor mu? | Cold start gecikmesi, HikariCP bekleme kuyruğu, Pod OOMKill. |
| **Soak Test (Dayanıklılık)** | Orta yükte 6–24 saat kesintisiz çalışma | Sistem uzun süre çalıştığında sızıntı yapıyor mu? | Memory leak, kapanmayan DB/HTTP bağlantıları, disk dolması. |

> **Altın Kural:** Performans testi "hızlı mı?" sorusuna değil, **"SLO bütçemizin sınırları içinde mi?"** sorusuna cevap verir. Her yük testinde mutlaka otomatik **geçti/kaldı eşikleri (thresholds)** tanımla ve bunları CI/CD kapısına (quality gate) bağla.

---

## Grafana k6 ile Gerçekçi Yük Senaryosu

2027'de JMeter'ın devasa XML dosyalarıyla uğraşan ekip neredeyse kalmadı. **Grafana k6**, Go ile yazılmış yüksek performanslı motoru ve Git'te kolayca code-review yapılabilen JavaScript/TypeScript betikleriyle endüstri standardı haline geldi.

Ancak k6 kullanırken yapılan en büyük hata, sabit sayıda sanal kullanıcı (`vus: 100`) verip döngüde istek atmaktır (**Closed Model**). Neden tehlikeli? Çünkü sunucu yavaşladığında k6 kullanıcıları da yanıt beklediği için daha az istek gönderir ve sistemin gerçekte ne kadar kötü çöktüğünü gizler! Buna performans literatüründe **Coordinated Omission (Koordineli İhmal)** denir.

Bunun yerine gerçek internet trafiğini simüle eden **Open Model (`ramping-arrival-rate`)** kullanmalısın: Sunucu ne kadar yavaşlarsa yavaşlasın, yeni kullanıcılar saniyede belirlenen hızda (RPS) gelmeye devam eder.

```javascript
// load-tests/checkout-load.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  scenarios: {
    checkout_peak: {
      executor: 'ramping-arrival-rate',
      startRate: 50,
      timeUnit: '1s',
      preAllocatedVUs: 100,
      maxVUs: 600,
      stages: [
        { duration: '1m', target: 150 }, // Isınma (JVM JIT warm-up)
        { duration: '3m', target: 400 }, // Beklenen tepe yük (400 RPS)
        { duration: '1m', target: 0 },   // Soğuma
      ],
    },
  },
  thresholds: {
    http_req_duration: ['p(95)<250', 'p(99)<600'], // SLO sınırları
    http_req_failed: ['rate<0.005'],               // Hata oranı < %0.5
  },
};

export default function () {
  const payload = JSON.stringify({
    customerId: `cust-${Math.floor(Math.random() * 100000)}`,
    amount: 199.90,
  });

  const res = http.post(`${__ENV.BASE_URL}/api/v1/orders`, payload, {
    headers: { 'Content-Type': 'application/json' },
    tags: { endpoint: 'create_order' },
  });

  check(res, {
    'status is 201': (r) => r.status === 201,
  });
}
```

Testi OpenTelemetry/Prometheus metriği basarak tek komutla koşabilirsin:

```bash
k6 run -e BASE_URL=https://staging.example.com \
  --out experimental-prometheus-rw load-tests/checkout-load.js
```

Eğer `p(99)` 600 ms'yi geçerse k6 sıfırdan farklı bir exit code döner ve CI pipeline'ı kırmızıya boyar. Performans gerilemesi (regression) daha production'a çıkmadan yakalanmış olur.

---

## Spring Boot 4.0, Virtual Threads ve Darboğaz Avı

Yük testini koştun ve `p(99)` 2.4 saniye çıktı. Şimdi gerçek mühendislik başlıyor: **Darboğaz nerede?** Tahmin yürütmek yasak; ölçmek zorunlu!

```text
  [ k6 (400 RPS) ]
         |
         v
  [ Spring Boot 4.0 + Java 25 Virtual Threads ] ---> Micrometer / OpenTelemetry Traces
         |                                      ---> JFR / async-profiler (CPU & Lock FlameGraph)
         v  (Darboğaz #1: 5000 Virtual Thread, 10'luk havuzda kuyruk olur!)
  [ HikariCP Connection Pool (max=20) ]
         |
         v  (Darboğaz #2: Eksik indeks -> Seq Scan / Row Lock)
  [ PostgreSQL 17 ]
```

Java 21–25 LTS ile hayatımıza giren **Virtual Threads** (`spring.threads.virtual.enabled=true`), Spring Boot'ta yüksek eşzamanlı I/O için harikadır; ancak sihirli değnek değildir. Eskiden 200 Tomcat platform thread'i seni veritabanını boğmaktan koruyordu. Virtual Threads açıldığında ise aynı anda 3.000 istek saniyesinde **HikariCP bağlantı havuzunun** kapısına dayanır. Havuz boyutu varsayılan `10` ise, 2.990 virtual thread `hikaricp_connections_pending` kuyruğunda bekler ve p99 roket gibi fırlar!

Spring Boot 3.4+/4.0'da darboğazı gözlemlenebilir kılmak için **Micrometer Observation API** ve doğru havuz konfigürasyonunu birlikte kurmalısın:

```yaml
# application.yaml
spring:
  threads:
    virtual:
      enabled: true
  datasource:
    hikari:
      maximum-pool-size: 30
      connection-timeout: 3000 # 30 sn bekletme, hızlı fail et (fail-fast)!

management:
  endpoints:
    web:
      exposure:
        include: health,prometheus,metrics
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
```

Kritik iş metodlarını `@Observed` ile sararak hem **OpenTelemetry distributed trace** hem de **Micrometer timer** metriğini tek satırda elde edebilirsin:

```java
package com.bible.order;

import io.micrometer.observation.annotation.Observed;
import org.springframework.stereotype.Service;

@Service
public class OrderCheckoutService {

    private final OrderRepository orderRepository;

    public OrderCheckoutService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Observed(name = "order.checkout", contextualName = "checkout-process")
    public Order createOrder(CreateOrderCommand cmd) {
        // İş mantığı ve veritabanı kaydı
        return orderRepository.save(Order.from(cmd));
    }
}
```

Darboğaz avı protokolün her zaman şu sırayla ilerlemeli:
1. **Makro Bakış (RED Metrikleri):** Rate (RPS), Errors, Duration (p95/p99) grafiklerine bak.
2. **Trace Analizi (OpenTelemetry):** Yavaş bir `p99` isteğinin trace'ini aç. Sürenin %80'i SQL sorgusunda mı, dış HTTP çağrısında mı, yoksa bağlantı beklerken mi gitmiş?
3. **Mikro Bakış (JFR / async-profiler):** Sorun CPU veya JVM içi kilitlenme (lock contention) ise **Java Flight Recorder (JFR)** kaydı alıp Flame Graph aç. En geniş tepe (plateau) senin gerçek suçlundur.

> **Mühendis Notu:** Java 21'de `synchronized` blokları içinde yapılan I/O işlemleri virtual thread'leri carrier thread'e sabitliyordu (pinning). Java 24/25 LTS'te (JEP 491) bu sorun büyük ölçüde çözüldü; ancak yine de eski JDBC sürücüleri veya üçüncü parti kütüphaneler kullanıyorsan yük testi sırasında `-Djdk.tracePinnedThreads=short` veya JFR `jdk.VirtualThreadPinned` olaylarını kontrol etmek hayat kurtarır.

---

## Gerçek Hayatta Ne Zaman Patlar?

1. **50 satırlık test veritabanında yük testi yapmak:** Staging veritabanında sadece 50 sipariş varken `SELECT * FROM orders WHERE customer_id = ?` indekssiz bile 1 ms sürer. Üretimde 20 milyon satır olduğunda aynı sorgu `Seq Scan` yapıp PostgreSQL CPU'sunu %100'e kilitler. Yük testi ortamını üretim hacmine yakın sentetik veriyle doldur.
2. **JVM ısınmasını (Warm-up) hesaba katmamak:** Java'nın JIT derleyicisi (C2) ilk birkaç bin istekte kodu optimize eder. İlk 30 saniyelik soğuk ölçümleri p99 raporuna katarsan yanlış alarm verirsin. k6'da mutlaka bir `ramp-up` aşaması ekle.
3. **Yük üretecini (k6) test edilen sunucuyla aynı makinede koşmak:** Kendi dizüstü bilgisayarında hem Docker PostgreSQL, hem Spring Boot, hem k6 çalıştırırsan aslında uygulamanı değil laptopunun fanını test etmiş olursun.
4. **Dış servisleri hesaba katmamak:** Staging'de ödeme sağlayıcısı mock'lu ve 2 ms dönüyorsa, ama üretimde gerçek banka 450 ms dönüyorsa, thread/connection havuzu hesabın üretimde tamamen şaşar. WireMock ile dış servislere gerçekçi gecikme (`lognormal` dağılım) ekle.

---

## Özet ve Altın Kurallar

- **Ortalamaya değil yüzdelik dilimlere bak:** p95 ve p99 gecikme, kullanıcıların gerçek acısını gösteren tek dürüst metriklerdir.
- **Open Model ile test et:** Coordinated Omission tuzağına düşmemek için k6'da sabit VU yerine `ramping-arrival-rate` kullan ve SLO eşiklerini (`thresholds`) koda göm.
- **Virtual Threads darboğazı yok etmez, yerini değiştirir:** Uygulama katmanı hızlandığında yük doğrudan HikariCP ve PostgreSQL'e biner; bağlantı havuzunu `fail-fast` timeout ile koru.
- **Önce ölç, sonra optimize et:** OpenTelemetry trace'leri ve JFR Flame Graph'ları olmadan yapılan optimizasyon sadece pahalı bir tahmindir.

---

## Pratik Görev

Elindeki bir Spring Boot API'sinin `GET /api/v1/products?category=electronics` ucu için bir **k6 Spike + Load** testi ve darboğaz avı planı hazırla:

1. `ramping-arrival-rate` kullanan bir `products-load.js` k6 betiği yaz: 30 saniye 20 RPS ısınma, ardından 2 dakika 200 RPS sabit yük, ardından 20 saniye 600 RPS ani zirve (spike). `p(95) < 150ms` ve `http_req_failed < %1` eşiklerini tanımla.
2. Spring Boot tarafında `spring.threads.virtual.enabled=true` ayarını açıp `hikari.maximum-pool-size` değerini kasıtlı olarak `5` yap ve testi koş.
3. `/actuator/prometheus` üzerinden `hikaricp_connections_pending` ve `hikaricp_connections_acquire_seconds` metriklerindeki patlamayı gözlemle; ardından havuzu optimize edip p99 farkını not et.

Sistemimiz artık hem doğru hem de yüksek yükte dayanıklı. Peki testlerimizin *kendisi* ne kadar kaliteli? Ders 5'te **AI Destekli Test Üretimi, Mutasyon Testi (PITest) ve Flaky Testlerle Mücadele** ile bölümün büyük finalini yapıyoruz!

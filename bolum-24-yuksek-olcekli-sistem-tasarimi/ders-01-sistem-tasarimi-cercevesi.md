# Bölüm 24 — Ders 1: Sistem Tasarımı Çerçevesi: Gereksinim, Kapasite Hesabı ve Darboğaz Analizi

Bir cuma akşamı saat 17:45'te, elinde üçüncü espresso'suyla yanına gelen ürün müdürünün şu cümlesini duymuşsundur: *"Basit bir özellik ya, kullanıcılar canlı etkinlikte alkış butonuna bassın, herkes anlık görsün."* Ertesi hafta o "basit özellik", 200 bin eşzamanlı kullanıcının aynı saniyede butona basmasıyla veritabanını eritip ödeme servisini bile aşağı çektiğinde anlarsın ki sorun kodun çalışmaması değil, **sistemin ölçekte nasıl davranacağının hiç hesaplanmamış olmasıdır**.

Yüksek ölçekli sistem tasarımı (System Design), beyaz tahtaya rastgele Kafka, Redis ve Kubernetes kutuları çizip "evet, şimdi ölçeklenir" demek değildir. Bir Staff Engineer için sistem tasarımı, belirsiz bir iş problemini disiplinli bir mühendislik çerçevesiyle ölçülebilir kısıtlara, matematiksel kapasite sınırlarına ve bilinçli ödünleşimlere (trade-off) dönüştürme sanatıdır. Bu bölümün geri kalan dört dersinde küresel mesajlaşmadan ödeme sistemlerine, sosyal medya akışından çok kiracılı AI platformlarına kadar gerçek dev sistemler tasarlayacağız. Ama önce masaya sağlam bir çerçeve koyalım.

## 1. Adım: Gereksinimleri Kazımak — Sınırları Çizmeden Kutular Çizme

Sistem tasarımında en pahalı hata, yanlış problemi mükemmel şekilde çözmektir. İlk 10 dakikada mimari çizmeye başlayan mühendis genellikle 30. dakikada "aa, biz burada güçlü tutarlılık (strong consistency) mı istiyorduk?" diye tüm şemayı siler. Bunu önlemek için dört aşamalı tekrarlanabilir bir akış kullanırız:

```text
[1. Kapsam & NFR] ---> [2. Kapasite Hesabı] ---> [3. Yüksek Seviye Mimari] ---> [4. Darboğaz & FinOps]
  - Ne yapacağız?        - QPS / Tepe Yük          - API & Veri Modeli            - Nerede kırılır?
  - SLO / SLA nedir?     - Depolama & Bant         - Okuma / Yazma Yolları        - Maliyet / Ödünleşim
```

Gereksinimleri ikiye ayırarak masaya yatır:

1. **Fonksiyonel Gereksinimler:** Sistemin ne yaptığı (ör. "Kullanıcı bildirim gönderir, alıcı 2 saniye içinde görür"). Kapsamı bilinçli olarak daralt; 3–4 çekirdek akışa odaklan.
2. **Fonksiyonel Olmayan Gereksinimler (NFR):** Sistemin *nasıl* davrandığı. Asıl mimariyi bunlar belirler:
   - **Gecikme (Latency):** Ortalama değil, `p95` ve `p99` hedefleri (ör. `p99 < 150 ms`).
   - **Erişilebilirlik (Availability):** Yüzde 99,9 (%99.9 = yılda ~8,76 saat kesinti) ile yüzde 99,99 (~52 dakika) arasında mimari maliyet katlanarak artar.
   - **Tutarlılık (Consistency):** Para mı transfer ediyoruz (Strong / ACID), yoksa beğeni sayacı mı güncelliyoruz (Eventual)?
   - **Okuma/Yazma Oranı:** 100:1 okuma ağırlıklı bir sistem (sosyal medya akışı) ile 1:10 yazma ağırlıklı bir sistem (IoT telemetri) bambaşka veri yapıları ister.

> **Altın Kural:** Kimse sana "sistemin p99 gecikmesi ne olsun?" diye sormaz; sen sormazsan, varsayılan beklenti "hem ışık hızında hem sıfır maliyetli hem de hiç çökmesin" olur. Sınırları baştan yazılı hale getir.

## 2. Adım: Peçete Arkası (Back-of-the-Envelope) Kapasite Hesabı

Kapasite hesabının amacı virgülden sonra dört basamak tutturmak değil, **büyüklük mertebesini (order of magnitude)** yakalamaktır. 1 sunucu mu lazım, 10 mu, yoksa 1.000 mi? Veritabanı tek bir PostgreSQL düğümüne sığar mı, yoksa sharding mi gerekir?

2027 yılı donanım ve bulut gerçekleriyle aklında tutman gereken temel referans tablosu şudur:

| Metrik / İşlem | 2027 Tipik Değer | Mimari Etkisi |
| :--- | :--- | :--- |
| L1/L2 Cache / RAM Erişimi | ~1 ns – 100 ns | Bellek içi yapılar neredeyse bedavadır |
| NVMe SSD Rastgele Okuma | ~20 – 100 µs | Modern diskler eski HDD'lerden 1000x hızlıdır |
| Aynı Bölge (AZ içi) Ağ Gidiş-Dönüşü | ~0,3 – 1 ms | Mikroservis sohbeti (chatty RPC) hâlâ tehlikelidir |
| Bölgeler Arası (EU ↔ US) Ağ RTT | ~80 – 120 ms | Işık hızı hâlâ değişmedi; coğrafi yönlendirme şart |
| Tek Modern PostgreSQL (NVMe + 64 vCPU) | ~15.000–30.000 yazma / ~100.000+ okuma QPS | Çoğu sistem sandığından çok daha geç sharding ister |
| Redis / Valkey Tek Düğüm | ~100.000 – 250.000 ops/sn | Ağ bant genişliği CPU'dan önce dolabilir |
| 1 Gün = Saniye | `86.400 ≈ 10^5` saniye | Kafadan bölme yapmak için en iyi yuvarlama |

Hızlı bir örnek yapalım: **50 milyon günlük aktif kullanıcı (DAU)** olan bir platformda her kullanıcı günde ortalama 20 istek atıyor olsun.

- **Günlük toplam istek:** `50M × 20 = 1 milyar (10^9) istek/gün`
- **Ortalama QPS:** `10^9 / 10^5 = 10.000 QPS`
- **Tepe (Peak) QPS:** Trafik güne eşit dağılmaz; genellikle ortalamanın **3x – 5x**'i alınır → `30.000 – 50.000 QPS`
- **Depolama:** İsteklerin %10'u yazma ve her kayıt 1 KB ise: günde `100M × 1 KB = 100 GB/gün` → yılda `~36 TB` (3x replikasyon ile `~110 TB`).

Gördüğün gibi 30 saniyede şu gerçeği yakaladık: Yılda 36 TB ham veri tek bir diske sığmaz; arşivleme/bölümleme (partitioning) veya yatay ölçekleme şarttır.

## 3. Adım: Darboğaz Analizi — Sistem Nereden Kırılır?

Bir sistem en zayıf halkası kadar hızlıdır. Kapasiteyi hesapladıktan sonra şu soruyu sor: *"Trafik 10 katına çıkarsa ilk hangi bileşen bağırır?"*

Darboğaz analizinin en keskin matematiksel aracı **Little Yasası'dır (Little's Law)**:

$$L = \lambda \times W$$

Burada $L$ sistemdeki eşzamanlı istek sayısı (concurrency), $\lambda$ saniyedeki gelen istek hızı (QPS), $W$ ise bir isteğin ortalama tamamlanma süresidir (saniye). Örneğin saniyede 2.000 istek alan bir serviste downstream ödeme API'si 50 ms yerine aniden 500 ms'ye çıkarsa, eşzamanlı bekleyen istek sayısı `2.000 × 0,05 = 100`'den `2.000 × 0,5 = 1.000`'e fırlar.

Java 21–25 LTS ile gelen **Virtual Threads** burada çok yanlış anlaşılan bir konudur. Virtual Threads, 100.000 eşzamanlı isteği bellek açısından ucuzca bekletebilmeni sağlar; ancak **veritabanı bağlantı havuzunu (HikariCP) büyütmez**! Eğer arkada 50 bağlantılık bir PostgreSQL havuzun varsa, 10.000 virtual thread'in 9.950'si havuzun önünde kuyrukta bekler ve kuyruk büyüdükçe tüm servisin `p99` gecikmesi çöker.

> **Mühendis Notu:** Virtual Threads CPU-bound işleri hızlandırmaz ve downstream darboğazlarını yok etmez; sadece bekleyen iş parçacıklarının işletim sistemi maliyeti yüzünden JVM'i öldürmesini engeller. Downstream'i korumak için mutlaka **eşzamanlılık sınırı (Concurrency Limit / Bulkhead)** ve **geri basınç (Backpressure)** koymalısın.

Modern bir Spring Boot 3.4+/4.0 servisinde, hem darboğazı gözlemlemek (OpenTelemetry / Micrometer) hem de veritabanını ezmeden yükü sınırlamak için temiz bir yaklaşım şöyle görünür:

```java
import io.github.resilience4j.bulkhead.annotation.Bulkhead;
import io.micrometer.observation.annotation.Observed;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.concurrent.Semaphore;

@Service
public class OrderIntakeService {

    // Virtual Threads kullanırken downstream DB/API'yi korumak için sabit eşzamanlılık sınırı
    private final Semaphore dbConcurrencyGuard = new Semaphore(64);
    private final OrderRepository orderRepository;

    public OrderIntakeService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public record OrderCommand(String tenantId, String sku, int quantity) {}

    public sealed interface IntakeResult permits IntakeResult.Accepted, IntakeResult.ShedLoad {
        record Accepted(String orderId, Instant acceptedAt) implements IntakeResult {}
        record ShedLoad(String reason, int retryAfterSeconds) implements IntakeResult {}
    }

    @Observed(name = "orders.intake", contextualName = "order-intake-pipeline")
    @Bulkhead(name = "orderIntake", fallbackMethod = "onOverload")
    public IntakeResult submit(OrderCommand command) {
        if (!dbConcurrencyGuard.tryAcquire()) {
            // Kuyruğu sonsuza dek büyütmek yerine hızlıca yük at (Load Shedding)
            return new IntakeResult.ShedLoad("Veritabanı eşzamanlılık sınırına ulaşıldı", 2);
        }
        try {
            String orderId = orderRepository.insertFast(command);
            return new IntakeResult.Accepted(orderId, Instant.now());
        } finally {
            dbConcurrencyGuard.release();
        }
    }

    private IntakeResult onOverload(OrderCommand command, Throwable ex) {
        return new IntakeResult.ShedLoad("Servis geçici olarak yoğun", 5);
    }
}
```

Ayrıca `application.yml` içinde Virtual Threads'i açarken bağlantı havuzu ile eşzamanlılık sınırının uyumunu göz önünde bulundur:

```yaml
spring:
  threads:
    virtual:
      enabled: true
  datasource:
    hikari:
      maximum-pool-size: 64
      connection-timeout: 1500 # Sonsuza dek bekletme, hızlı başarısız ol (fail-fast)
management:
  tracing:
    sampling:
      probability: 0.1 # Yüksek ölçekte %100 trace toplamak ağ ve FinOps darboğazı yaratır
```

## 4. Adım: Ödünleşimleri (Trade-off) Savunmak ve FinOps Gerçeği

2027 yılında mimari tasarım artık sadece teknik performans değil, aynı zamanda **FinOps (bulut maliyet mühendisliği)** disiplinidir. İki bölge arası gereksiz senkron replikasyon veya her mikroservisin birbirine JSON yerine optimize edilmemiş devasa yükler göndermesi, ayda on binlerce dolarlık egress (veri çıkış) faturası demektir.

Her mimari kararında masaya üç soruyu koy:
- **Ne kazanıyoruz?** (Örn. Redis önbelleği ile okuma gecikmesi 40 ms'den 2 ms'ye düşüyor.)
- **Ne kaybediyoruz?** (Örn. Önbellek tutarsızlığı riski, operasyonel karmaşıklık ve ek RAM maliyeti.)
- **Ne zaman bu karardan vazgeçeriz?** (Örn. Önbellek isabet oranı %80'in altına düşerse.)

## Gerçek Hayatta Ne Zaman Patlar?

- **Ortalama QPS'e göre tasarım yapmak:** Günlük ortalamanın 10 katına çıkan Black Friday veya maç sonu trafiğinde sistem saniyeler içinde kilitlenir. Her zaman tepe yükü (peak) ve ani sıçramaları (burst) hesapla.
- **Kuyruksuz değil, sınırsız kuyruklu sistem kurmak:** Sonsuz kuyruklar bellek sızıntısının (OOM) kibarcasıdır. Sınır koy, sınır dolduğunda `429 Too Many Requests` dönüp sistemi hayatta tut.
- **Erken dağıtıklaştırma (Premature Distribution):** Tek bir iyi indekslenmiş PostgreSQL + Spring Modulith yapısıyla 20.000 QPS kaldırabilecekken ilk günden 15 mikroservis ve sharding kurmak, darboğazı veritabanından ekibin hızına taşır.
- **Tek hata noktasını (SPOF) gözden kaçırmak:** Uygulama sunucularını 20 kopya çalıştırıp hepsini tek bir NAT Gateway, tek bir DNS sağlayıcı veya tek bir Redis primary düğümüne bağlamak klasik bir tuzaktır.

## Özet ve Altın Kurallar

- **Önce kısıtlar, sonra kutular:** `p99` gecikme, erişilebilirlik hedefi, tutarlılık modeli ve okuma/yazma oranı netleşmeden mimari çizilmez.
- **Büyüklük mertebesi her şeydir:** Peçete arkası kapasite hesabı, tek sunucu ile dağıtık küme arasındaki çizgiyi 2 dakikada görmeni sağlar.
- **Darboğazı Little Yasası ile avla:** Gecikme arttıkça eşzamanlılık patlar; Virtual Threads olsa bile downstream kaynakları `Semaphore`, `Bulkhead` ve kısa timeout'larla koru.
- **Kusursuz mimari yoktur, bilinçli ödünleşim vardır:** Her kutunun hem teknik hem FinOps bedelini savunabilmelisin.

## Pratik Görev

Kendi şirketinde veya hayali bir projede çalışan bir **URL Kısaltma ve Tıklama Analitiği Servisi** için 15 dakikalık bir tasarım belgesi (RFC özeti) çıkar:

1. Günde **100 milyon yeni URL** oluşturuluyor ve **okuma/yazma oranı 100:1** varsayımıyla ortalama/tepe QPS'i ve 5 yıllık depolama ihtiyacını hesapla.
2. En olası **iki darboğazı** (ör. sıcak/viral tek bir URL'ye gelen saniyede 50.000 yönlendirme isteği) belirle.
3. Spring Boot 4.0 + Java 25 üzerinde bu sıcak anahtar (hot key) darboğazını koruyacak bir yerel önbellek (ör. Caffeine) + eşzamanlılık sınırlayıcı (load shedding) katmanının taslak kodunu yaz.

Bir sonraki derste bu çerçeveyi doğrudan sahaya indireceğiz ve **Küresel Mesajlaşma ve Bildirim Platformu** tasarlayacağız. Kahveni tazele!

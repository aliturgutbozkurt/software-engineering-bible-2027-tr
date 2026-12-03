# Bölüm 25 — Ders 5: Sürdürülebilir Yazılım (Green Software) ve Enerji Verimliliği

Bölüm 25 boyunca performansın dört temel direğini diktik: Ders 1'de ölçmeyi, Ders 2'de JVM belleğini, Ders 3'te veritabanı ve ağı, Ders 4'te ise kuyruk teorisini ustalıkla ele aldık. Şimdi 2027 yılının en kritik sorusuna geliyoruz: **Yazdığımız kod gezegene ve şirketin elektrik faturasına ne kadara mal oluyor?**

Bir zamanlar "yazılım havada uçan soyut bir şey" sanılırdı. Oysa 2027'de küresel veri merkezleri ve devasa AI/LLM çıkarım kümeleri, orta büyüklükte bir ülkenin elektrik tüketimini çoktan geride bıraktı. Üstelik AB sürdürülebilirlik raporlamaları (CSRD) ve CFO'ların gözünden kaçmayan bulut faturaları sayesinde **GreenOps ile FinOps** artık aynı madalyonun iki yüzü. Her gereksiz CPU döngüsü, her unutulmuş zombi Kubernetes pod'u ve basit bir sınıflandırma için çağrılan her dev dil modeli, hem karbon salımı hem de doğrudan yakılan paradır.

## 1. Yazılımın Karbon Denklemi: SCI (ISO/IEC 21031)

Ders 1'deki sloganımız burada da geçerli: **Ölçemediğiniz karbonu azaltamazsınız.** Green Software Foundation tarafından geliştirilen ve **ISO/IEC 21031** standardına dönüşen **SCI (Software Carbon Intensity)** formülü, bir yazılımın iş birimi başına karbon maliyetini netleştirir:

**`SCI = ((E × I) + M) / R`**

- **`E` (Energy):** Yazılımın tükettiği elektrik enerjisi (kWh).
- **`I` (Carbon Intensity):** O an elektriğin üretildiği şebekenin karbon yoğunluğu (gCO₂eq/kWh — güneş/rüzgâr ağırlıklı bir bölgede 30, kömür ağırlıklı bir bölgede 700 olabilir!).
- **`M` (Embodied Carbon):** Sunucunun üretim ve geri dönüşüm aşamasındaki gömülü karbonunun sizin kullanım payınıza düşen kısmı.
- **`R` (Functional Unit):** İş birimi (örneğin 1.000 API isteği, 1 sipariş veya 1 milyon AI token'ı).

Kubernetes üzerinde çalışan Spring Boot servislerinizin gerçek watt tüketimini görmek için artık tahmine gerek yok: CNCF projesi **Kepler** (Kubernetes-based Efficient Power Level Exporter), Linux eBPF sayaçlarıyla her pod'un enerji tüketimini doğrudan Prometheus/OpenTelemetry'ye aktarır.

> **Mühendis Notu:** SCI bir *oran* (intensity) metriğidir. Kullanıcı sayınız iki katına çıktığında toplam enerji (`E`) artabilir, ancak `SCI` değeriniz düşüyorsa mimariniz ölçeklendikçe daha yeşil ve birim başına daha ucuz hale geliyor demektir.

## 2. Karbon Duyarlı Hesaplama: Zaman ve Mekân Kaydırma

SCI formülündeki **`I`** (şebeke karbon yoğunluğu) günün saatine ve coğrafi bölgeye göre dramatik biçimde değişir. Acil olmayan iş yüklerinizi (gece faturalama, veri ambarı ETL'leri, AI embedding/indeksleme işleri) elektriğin en temiz olduğu saatlere (**Time Shifting**) veya yenilenebilir enerji ağırlıklı bulut bölgelerine (**Location Shifting**) kaydırabilirsiniz:

```text
+-----------------------+     1. Karbon Yoğunluğunu Sor (gCO2/kWh)
| Spring Boot Batch Job | -----------------------------------------> [ Electricity Maps / ]
| (Embedding / Rapor)   | <----------------------------------------- [ Carbon Aware API   ]
+-----------+-----------+     2. Örn: eu-north-1 = 28 gCO2 (YEŞİL!)
            |                    eu-central-1 = 380 gCO2 (KIRMIZI)
            v
   [ Karbon Eşiği < 150? ]
      /              \
   EVET             HAYIR (ve son teslim süresi dolmadı)
    /                  \
   v                    v
Hemen Çalıştır!     30 dk Ertele (Time Shift) veya Temiz Bölgeye Yönlendir
```

Spring Boot 3.4+/4.0 içinde karbon duyarlı bir görev kapısı (gate) kurmak şaşırtıcı derecede basittir:

```java
package com.bible.perf.green;

import io.micrometer.core.instrument.MeterRegistry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;
import java.time.Instant;

@Component
public class CarbonAwareBatchDispatcher {

    private static final Logger log = LoggerFactory.getLogger(CarbonAwareBatchDispatcher.class);
    private static final double MAX_CARBON_INTENSITY = 150.0; // gCO2eq/kWh eşiği

    private final RestClient carbonApi;
    private final MeterRegistry metrics;

    public CarbonAwareBatchDispatcher(RestClient.Builder builder, MeterRegistry metrics) {
        this.carbonApi = builder.baseUrl("https://api.carbon-grid.internal").build();
        this.metrics = metrics;
    }

    @Scheduled(fixedDelayString = "PT15M")
    public void runIfGridIsGreen() {
        var grid = carbonApi.get()
                .uri("/v1/intensity?zone=EU-CENTRAL")
                .retrieve()
                .body(GridIntensity.class);

        if (grid == null) return;
        metrics.gauge("greenops.grid.carbon_intensity", grid.gCo2PerKwh());

        // Son teslim (SLA) yaklaşmadıysa ve şebeke kirliyse işi ertele
        if (grid.gCo2PerKwh() > MAX_CARBON_INTENSITY && !isDeadlineNear()) {
            log.info("Şebeke yoğunluğu yüksek ({} gCO2/kWh). Batch işi ertelendi.", grid.gCo2PerKwh());
            return;
        }

        log.info("Temiz enerji penceresi ({} gCO2/kWh). Ağır indeksleme başlatılıyor...", grid.gCo2PerKwh());
        executeHeavyReindexing();
    }

    private boolean isDeadlineNear() {
        return Instant.now().getEpochSecond() % 86400 > 79200; // Örn. 22:00 sonrası zorunlu çalıştır
    }

    private void executeHeavyReindexing() {
        // PostgreSQL pgvector toplu embedding veya raporlama işi...
    }

    public record GridIntensity(String zone, double gCo2PerKwh) {}
}
```

## 3. Java & Spring Boot'ta Yeşil Mühendislik Kaldıraçları (2027)

Kod satırlarında mikro-optimizasyon kovalamadan önce en büyük etkiyi (enerji + bulut faturası tasarrufunu) yaratan mimari kaldıraçlara odaklanın:

| Yeşil Mühendislik Kaldıracı | Tipik Enerji & Maliyet Tasarrufu | 2027 Java / Spring Boot Uygulaması |
| :--- | :--- | :--- |
| **ARM64 İşlemcilere Geçiş** | `%30 – %50` (watt başına verim) | JVM mimari bağımsızdır! Docker imajını `linux/arm64` (Graviton4 / Axion) için derle |
| **Project Leyden AOT / GraalVM Native** | `%40 – %70` soğuk başlangıç & RAM | Java 24/25 AOT Cache ile anlık açılış; gece sıfır trafikte *Scale-to-Zero* (KEDA) |
| **AI/LLM Akıllı Yönlendirme & Önbellek** | `%60 – %85` GPU enerjisi | Basit sınıflandırmayı küçük modele yönlendir; tekrarlı soruları `pgvector` semantic cache'ten dön |
| **Zombi Pod & Right-Sizing Temizliği** | `%25 – %45` boşa yanan enerji | Gece/hafta sonu boşta duran dev/staging ortamlarını otomatik kapat; aşırı CPU/RAM request'lerini kırp |
| **Veri & Ağ Diyeti** | `%15 – %30` ağ + CPU | Gereksiz dev JSON payload'larını kırp, Brotli/zstd sıkıştırma ve HTTP/2–3 kullan |

> **Altın Kural:** En yeşil işlemci, hiç çalıştırılmayan işlemcidir. Boşta duran (idle) bir fiziksel sunucu bile tam yükteki elektriğinin yüzde 30–40'ını yakmaya devam eder. Bu yüzden yüksek verimlilik (bin-packing), doğru pod boyutlandırma ve gece *scale-to-zero* politikaları tek başına devasa bir karbon tasarrufu sağlar.

## Sık Yapılan Hatalar ve Tuzaklar

- **Ölçmeden "Yeşil" İddiasında Bulunmak (Greenwashing):** Gerçek enerji veya SCI metriği olmadan "uygulamamızı hızlandırdık, demek ki yeşil olduk" demek yetmez. Performans artışı bazen ekstra bellek veya daha çok sunucu pahasına (Rebound Effect) elde edilir.
- **Her İş İçin Dev LLM Çağırmak:** 2027'nin en büyük enerji israfı, 5 satırlık deterministik Java koduyla veya küçük bir yerel modelle 1 milisaniyede çözülecek metin ayıklama işini, her seferinde devasa bir GPU kümesindeki frontier LLM'e göndermektir. Önce deterministik kod, sonra küçük model, en son büyük model!
- **Gömülü Karbonu (`M`) Unutmak:** Bir sunucunun toplam yaşam döngüsü karbonunun önemli bir kısmı daha fişe takılmadan üretim fabrikasında oluşur. Sırf yüzde 5 daha hızlı diye eski ama verimli çalışan donanımı erkenden çöpe atmak yerine yüksek kullanım oranıyla (utilization) mevcut kaynakları verimli tüketmek daha yeşildir.
- **Test/Staging Ortamlarını 7/24 Açık Bırakmak:** Mesai saatleri dışında kimsenin dokunmadığı 40 adet staging mikroservisi haftanın 128 saatini boşa elektrik yakarak geçirir. Basit bir Kubernetes CronJob ile mesai dışı kapatma, yıllık karbon ayak izinizi tek günde yüzde 30'un üzerinde düşürebilir.

## Özet ve Altın Kurallar

- **Performans = FinOps = GreenOps:** Ders 1–4'te yaptığınız her GC, N+1, batching ve Virtual Thread optimizasyonu doğrudan daha az sunucu, daha düşük fatura ve daha az karbon demektir.
- **SCI ile ölç:** `((E × I) + M) / R` standardıyla iş birimi başına karbon maliyetini takip et; Kepler/OpenTelemetry ile enerjiyi gözlemlenebilir kıl.
- **ARM64 ve AOT Cache'i kucakla:** Java 25'in ARM64 optimizasyonları ve Project Leyden AOT önbelleği, kod değiştirmeden watt başına verimi sıçratır.
- **Zaman ve mekân kaydır:** Acil olmayan batch ve AI indeksleme işlerini şebekenin en temiz olduğu saatlere veya yenilenebilir enerji bölgelerine taşı.
- **AI enerjisine saygı duy:** Semantic caching (`pgvector`) ve küçük/büyük model yönlendirmesiyle gereksiz GPU tüketimini engelle.

## Pratik Görev

Mevcut bir Spring Boot servisinizi (veya önceki derslerde kullandığınız örnek projeyi) alın ve bir **GreenOps + FinOps Denetimi** yapın:

1. Uygulamanın Docker imajını çoklu mimari (`docker buildx --platform linux/amd64,linux/arm64`) olarak derleyin; mümkünse bir ARM64 ortamda (Apple Silicon veya bulut ARM64 düğümü) aynı yük altında CPU ve bellek tüketimini karşılaştırın.
2. Java 24/25 **AOT Cache** (`-XX:AOTMode=record` / `-XX:AOTMode=on`) ile uygulamanın soğuk başlangıç süresini ölçün ve geceleri *scale-to-zero* yapılabilir hale gelip gelmediğini raporlayın.
3. Servisinizde gece çalışan (veya yapay olarak ekleyeceğiniz) bir `@Scheduled` toplu işine bu dersteki `CarbonAwareBatchDispatcher` mantığını ekleyin ve Micrometer üzerinden `greenops.grid.carbon_intensity` metriğini Prometheus'a aktarın.

Tebrikler! **Bölüm 25: Performans Mühendisliği ve Profilleme** yolculuğunu tamamladınız. Artık bir sisteme baktığınızda sadece çalışan kodu değil; alev grafiklerini, bellek kuşaklarını, ağ gidiş-gelişlerini, kuyruk matematiğini ve harcanan her watt'ın izini gören tam donanımlı bir Staff Engineer gibi düşünüyorsunuz.

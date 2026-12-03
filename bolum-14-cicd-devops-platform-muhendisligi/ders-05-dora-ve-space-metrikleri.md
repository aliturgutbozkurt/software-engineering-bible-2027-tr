# Bölüm 14 — Ders 5: DORA Metrikleri ve SPACE Çerçevesiyle Teslimat Performansı Ölçümü

Bir yönetici ofise girip şöyle der: *"Bu çeyrekte üretkenliği ölçeceğiz; en çok satır kod yazan ve en çok commit atan mühendislere ek prim vereceğiz."* İki hafta sonra kod tabanında 10 satırlık işler 200 satıra uzamış, tek bir `if` düzeltmesi 8 ayrı commit'e bölünmüş ve kimse birbirinin Pull Request'ini incelemeye vakit ayırmaz hâle gelmiştir.

İngiliz ekonomist Charles Goodhart bunu tek cümlede özetlemiştir: **Bir ölçü hedef hâline geldiğinde, artık iyi bir ölçü olmaktan çıkar.** Hele ki 2027'de Agentic Coding araçlarının saniyeler içinde binlerce satır kod üretebildiği bir dünyada "yazılan satır sayısı" (LOC) veya "kapatılan bilet adedi" ölçmek, bir uçağın kalitesini ağırlığına bakarak ölçmekten farksızdır.

Ders 1'den Ders 4'e kadar hızlı CI/CD boru hatları, Canary dağıtımları, ArgoCD ile GitOps ve Altın Yollu bir IDP kurduk. Peki bütün bu mühendislik yatırımlarının gerçekten işe yaradığını hislerle değil, **bilimsel ve manipülasyona dirençli verilerle** nasıl kanıtlarız? Cevap iki tamamlayıcı çerçevededir: **DORA** ve **SPACE**.

## DORA'nın Dört Metriği: Hız ve Kararlılık Dengesi

Google Cloud'un yıllara yayılan **DORA (DevOps Research and Assessment)** araştırması, yazılım teslimat performansını iki temel eksende — **Hız (Throughput)** ve **Kararlılık (Stability)** — dört çekirdek metrikle ölçer:

| DORA Metriği | Ekseni | Ne Ölçer? | Elit Seviye (2027) | Bölüm 14'teki Ana Kaldıracı |
| :--- | :--- | :--- | :--- | :--- |
| **Deployment Frequency (DF)** | Hız | Üretim ortamına ne sıklıkla dağıtım yapılıyor? | Günde birden fazla (isteğe bağlı) | Ders 1 (Hızlı CI) & Ders 4 (IDP) |
| **Lead Time for Changes (LT)** | Hız | Bir commit'in üretimde çalışır hâle gelme süresi | < 1 saat (veya < 1 gün) | Ders 1 (Paralel Test) & Ders 3 (GitOps) |
| **Change Failure Rate (CFR)** | Kararlılık | Üretimde arızaya/rollback'e yol açan dağıtım oranı | %0 – %5 | Ders 1 (Testcontainers) & Ders 2 (Canary) |
| **Failed Deployment Recovery Time** | Kararlılık | Hatalı bir dağıtımdan sonra servisin toparlanma süresi | < 1 saat | Ders 2 (Feature Flags) & Ders 3 (`git revert`) |

> **Mühendis Notu:** Yıllarca süren en büyük şehir efsanesi *"Hızlı gidersek kalite düşer"* varsayımıydı. DORA verileri bunun tam tersini kanıtlar: Küçük, sık ve otomatik dağıtım yapan ekipler (yüksek DF, düşük LT), ayda bir dev paketler çıkaran ekiplerden **çok daha düşük hata oranına (CFR)** sahiptir. Çünkü küçük değişikliğin kıracağı yer de, onarım süresi de küçüktür.

## DORA Metriklerini Otomatik Toplamak: Spring Boot & Micrometer

DORA metriklerini her Cuma öğleden sonra Excel tablolarında elle hesaplamaya kalkarsanız o girişim üçüncü haftada ölür. Metrikler, boru hattınızın doğal yan ürünü olarak **otomatik** toplanmalıdır.

Ders 1–3'teki GitHub Actions, ArgoCD ve olay yönetim (incident) sistemlerinden gelen webhook olaylarını dinleyip Micrometer / OpenTelemetry metriklerine dönüştüren modern Java 25 (`sealed interface`, `record`, Pattern Matching) tabanlı bir Spring Boot servisi şöyle tasarlanır:

```java
package com.acme.platform.dora;

import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.time.Instant;

@Service
public class DoraMetricsRecorder {

    private final MeterRegistry registry;

    public DoraMetricsRecorder(MeterRegistry registry) {
        this.registry = registry;
    }

    public void record(DeliveryEvent event) {
        switch (event) {
            case DeliveryEvent.DeploymentSucceeded(var service, var commitTime, var deployTime) -> {
                registry.counter("dora.deployments.total", "service", service, "outcome", "success")
                        .increment();
                registry.timer("dora.lead_time", "service", service)
                        .record(Duration.between(commitTime, deployTime));
            }
            case DeliveryEvent.DeploymentFailed(var service, var reason) ->
                registry.counter("dora.deployments.total", "service", service, "outcome", "failure",
                        "reason", reason).increment();

            case DeliveryEvent.IncidentResolved(var service, var detectedAt, var resolvedAt) ->
                registry.timer("dora.recovery_time", "service", service)
                        .record(Duration.between(detectedAt, resolvedAt));
        }
    }
}

sealed interface DeliveryEvent {
    record DeploymentSucceeded(String service, Instant commitTime, Instant deployTime) implements DeliveryEvent {}
    record DeploymentFailed(String service, String reason) implements DeliveryEvent {}
    record IncidentResolved(String service, Instant detectedAt, Instant resolvedAt) implements DeliveryEvent {}
}
```

Bu metrikler Prometheus'a aktığında, belirli bir servisin son 30 gündeki **Change Failure Rate** değerini tek bir PromQL sorgusuyla anında görebilirsiniz:

```promql
sum(increase(dora_deployments_total{service="order-service", outcome="failure"}[30d]))
/
sum(increase(dora_deployments_total{service="order-service"}[30d]))
```

## SPACE Çerçevesi: Makinenin Değil, İnsanın Performansını Görmek

DORA boru hattınızın röntgenini kusursuz çeker, ancak **tek başına kör bir noktası vardır**: Ekibin psikolojik sağlığını ve akış kalitesini ölçmez. Günde 15 kez üretim dağıtımı yapan ama her hafta sonu nöbetten tükenmiş, PR inceleme kuyruklarında boğulan bir ekip aslında iflasın eşiğindedir.

Microsoft Research ve GitHub araştırmacılarının geliştirdiği **SPACE** çerçevesi, geliştirici üretkenliğini beş dengeli boyutta ele alır:

```text
               ┌──────────────────────────────────────┐
               │       SPACE Üretkenlik Dengesi       │
               └──────────────────┬───────────────────┘
      ┌───────────────┬───────────┼───────────┬───────────────┐
      ▼               ▼           ▼           ▼               ▼
[S]atisfaction  [P]erformance [A]ctivity [C]ommunication [E]fficiency
Memnuniyet &    İş sonucu &   PR/Commit  İnceleme hızı,  Akış (Flow),
tükenmişlik     müşteri etki  hacmi      bilgi paylaşımı az bölünme
```

SPACE'in temel kuralı şudur: **Asla tek bir boyuttan (özellikle sadece Activity'den) ölçüm yapma; en az üç boyuttan dengeli metrik seç.**

Özellikle 2027'nin Agentic Coding gerçekliğinde SPACE kritik bir dengeleyici rol oynar. Yapay zekâ ajanları **Activity** (üretilen kod ve açılan PR sayısı) metriğini patlatırken, **Communication** (insanların PR inceleme süresi) ve **Efficiency/Flow** (kalite kontrol yükü) darboğaza girebilir. Sadece DORA ve kod hacmine bakan bir yönetici her şeyin harika gittiğini sanırken, SPACE anketleri ve PR bekleme süreleri ekibin inceleme yorgunluğu yaşadığını erkenden yakalar.

> **Altın Kural:** DORA ve SPACE metriklerini **asla bireysel performans değerlendirmesi, maaş zammı veya ekipler arası rekabet (leaderboard) aracı olarak kullanmayın**. Bu metrikler insanları yargılamak için değil, sistemdeki darboğazları bulup takımların kendi süreçlerini iyileştirmesi için vardır.

## Gerçek Hayatta Ne Zaman Patlar?

- **Metrik Oyunlaştırma (Gaming):** Yönetici "Lead Time 2 saatin altına insin" diye baskı kurarsa, ekipler test aşamalarını atlamaya veya değişiklikleri anlamsız mikro-PR'lara bölmeye başlar. Metrik yeşil yanar, ürün kalitesi çöker.
- **Sadece AI Kod Hacmini Alkışlamak:** Coding agent'larla PR sayısını 3 katına çıkarıp **Change Failure Rate** ve **Rework Rate** (aynı kodun kısa sürede tekrar düzeltilme oranı) metriklerini izlememek, teknik borcu fark etmeden katlamak demektir.
- **Bağlamsız Ekip Karşılaştırması:** Regülasyonlu bir çekirdek bankacılık servisinin Deployment Frequency değeriyle bir pazarlama açılış sayfasının değerini kıyaslamak anlamsızdır. Her takım yalnızca **kendi dünkü performansıyla** kıyaslanmalıdır.

## Özet ve Altın Kurallar

- **Hız ve kararlılığı birlikte ölçün:** DORA'nın dört metriği (DF, LT, CFR, Recovery Time) birbirini dengeler; birini düzeltirken diğerini bozmamalısınız.
- **Ölçümü otomatikleştirin:** Git, CI/CD ve ArgoCD olaylarını Micrometer/OpenTelemetry üzerinden toplayarak insan müdahalesi olmadan şeffaf panolar oluşturun.
- **İnsanı denklemden çıkarmayın:** DORA sistemin hızını, SPACE ise geliştiricinin akışını, iş birliğini ve memnuniyetini ölçer; ikisini birlikte kullanın.
- **Sistemi yargıla, insanı değil:** Metrikler bir sopa değil, ekibin kendi darboğazlarını görmesini sağlayan bir el feneridir.

## Pratik Görev

Kendi takımınız (veya üzerinde çalıştığınız ana servis) için tek sayfalık bir **Teslimat Sağlık Kartı** çıkarın:

1. Son 30 günlük Git ve dağıtım geçmişine bakarak servisinizin yaklaşık **Deployment Frequency**, **Lead Time for Changes** ve **Change Failure Rate** değerlerini hesaplayın.
2. En zayıf olan tek bir DORA metriğini seçin ve Bölüm 14'ün önceki derslerinden (Ders 1 Paralel CI, Ders 2 Canary/Feature Flags, Ders 3 GitOps, Ders 4 IDP Starter) hangisinin o darboğazı doğrudan çözeceğini belirleyin.
3. Ekibinizle 3 soruluk kısa bir **SPACE** nabız anketi planlayın (1: Mevcut geliştirme araçları ve CI hızından memnuniyet, 2: Günde kesintisiz odaklanabildiğiniz blok sayısı, 3: PR inceleme süreçlerinin verimliliği) ve sonucu yalnızca takım içi retrospektifte tartışın.

*Bölüm 14'ü tamamladınız! Artık kodu yalnızca yazan değil; hızlı, güvenli, bildirimsel, self-servis ve ölçülebilir bir mühendislik makinesiyle üretime taşıyan bir ekibin tüm araçlarına sahipsiniz.*

# Bölüm 13 — Ders 5: FinOps 2027: Bulut Maliyetlerini Mühendislik Gözüyle Optimize Etmek

Pazartesi sabahı saat 09:15. Daha kahvenin ilk yudumunu almadan CFO masana geliyor, elindeki tableti uzatıyor: *"Geçen ay 18.000 dolar olan bulut faturamız bu ay 43.000 dolar gelmiş. Müşteri sayımız ikiye mi katlandı, yoksa biri kripto mu kazıyor?"*

Merak etme, kimse kripto kazmıyor. Ama geçen ay bir geliştirici yeni AI özetleme özelliğinde önbellek (cache) koymayı unutmuş, bir başkası Kubernetes'teki Kafka trafiğini farklı Availability Zone'lar (AZ) arasında zıplatmış ve prod ortamında `DEBUG` logları açık unutulmuş. **Hoş geldin FinOps dünyasına!**

FinOps, muhasebe ekibinin mühendislere "sunucuları kapatın" diye kızması değildir. FinOps, **bulut maliyetini tıpkı gecikme (latency) ve hata oranı (error rate) gibi birinci sınıf bir mimari metrik hâline getirmektir.** Bu derste, Bölüm 13 boyunca öğrendiğimiz konteyner, Kubernetes, Serverless ve IaC bilgilerini birleştirip bulut faturasını mühendislik neşteriyle nasıl optimize edeceğimizi göreceğiz.

## Toplam Faturaya Değil, Birim Ekonomisine (Unit Economics) Bak

Bulut faturasının artması tek başına kötü bir şey değildir. Eğer faturan %40 arttıysa ama gelir getiren sipariş sayın %120 arttıysa harika iş çıkarıyorsun demektir! Bu yüzden olgun FinOps ekipleri toplam faturaya değil, **Birim Maliyete (Unit Cost)** bakar:

- 1.000 sipariş başına bulut maliyeti (ör. `$0.14`)
- Aktif kiracı (tenant) başına aylık altyapı maliyeti
- 1.000 AI sohbet yanıtı başına token + vektör arama maliyeti

Bunu görebilmek için FinOps'un üç aşamalı döngüsünü mühendislik akışına gömmek gerekir:

```text
   +-----------------------------------------------------------+
   |                     FINOPS DÖNGÜSÜ                        |
   |                                                           |
   |  1. INFORM (Görünürlük)     2. OPTIMIZE (Mühendislik)     |
   |  - Zorunlu IaC Etiketleri   - ARM64 + Spot + Right-Sizing |
   |  - PR'da Maliyet Tahmini    - AOT/Native + Semantic Cache |
   |              \                       /                    |
   |               v                     v                     |
   |                3. OPERATE (Otomasyon)                     |
   |                - Anomali Alarmları (Slack)                |
   |                - Birim Maliyet Dashboard'u                |
   +-----------------------------------------------------------+
```

Ders 4'te gördüğümüz IaC (OpenTofu/Pulumi) olmadan FinOps yapılamaz; çünkü her bulut kaynağında zorunlu `team`, `service`, `env` ve `cost-center` etiketleri (tags) yoksa faturadaki o meçhul 12.000 doların hangi mikroservisten geldiğini asla bulamazsın.

## 2027'nin 6 Büyük Maliyet Kaldıracı

Bulut faturasını %30 ila %60 arasında düşüren hamleler genellikle sunucu kapatmak değil, doğru mimari kararlardır:

| Maliyet Kalemi | Sık Görülen İsraf | 2027 Mühendislik Çözümü | Tahmini Tasarruf |
| :--- | :--- | :--- | :--- |
| **İşlemci (Compute)** | Eski nesil x86 makineler + %15 CPU kullanımı | **ARM64 (Graviton4 / Axion)** + Right-Sizing + Spot | **%30 – %55** |
| **Ağ (Data Transfer)** | Farklı AZ'ler arası yoğun mikroservis / DB trafiği | **Topology Aware Routing** + VPC Endpoint (NAT bypass) | **%20 – %40** |
| **AI & LLM Çağrıları** | Her sorguda en pahalı modeli çağırmak | **Model Routing** (küçük/büyük model) + Semantic Cache | **%40 – %75** |
| **Gözlemlenebilirlik** | Prod'da sınırsız log, yüksek kardinaliteli metrikler | Log örnekleme, tail-based trace sampling, kısa saklama | **%25 – %50** |
| **Ortamlar (Dev/QA)** | Gece ve hafta sonu 7/24 çalışan dev/staging cluster | **Mesai dışı otomatik kapatma** veya Serverless (scale-to-zero) | **%60 – %70** |
| **Depolama (Storage)** | Hiç okunmayan 3 yıllık S3 logları ve sahipsiz diskler | Lifecycle kuralları (Glacier/Archive) + sahipsiz EBS temizliği | **%30 – %60** |

> **Mühendis Notu:** Java 21–25 LTS ve Spring Boot, **ARM64** mimarisinde (AWS Graviton4, GCP Axion, Azure Cobalt) tek satır kod değiştirmeden çalışır. Ders 1'deki Docker build'ini multi-arch (`linux/amd64,linux/arm64`) yapmak, sadece işlemci mimarisini değiştirerek faturanı bir gecede %20–30 düşürmenin en zahmetsiz yoludur.

## Kod Seviyesinde FinOps: Spring Boot, Micrometer ve AI Maliyet Takibi

2027'de FinOps sadece altyapı ekibinin işi değil; doğrudan Java kodunun içindedir. Özellikle **Spring AI** ile LLM kullanan uygulamalarda, tek bir döngü hatası veya kötü yazılmış bir prompt bir saatte binlerce dolar yakabilir.

İşte Micrometer (OpenTelemetry uyumlu) ile her kiracının (tenant) hem işlem hacmini hem de gerçek zamanlı AI token maliyetini ölçen, aynı zamanda ucuz/pahalı model yönlendirmesi yapan bir Spring Boot 3.4+/4.0 servisi:

```java
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class CostAwareSummaryService {

    private final ChatClient fastModelClient;     // Düşük maliyetli model (ör. Flash/Mini)
    private final ChatClient frontierModelClient; // Yüksek maliyetli akıl yürütme modeli
    private final MeterRegistry meterRegistry;

    public CostAwareSummaryService(
            ChatClient fastModelClient,
            ChatClient frontierModelClient,
            MeterRegistry meterRegistry) {
        this.fastModelClient = fastModelClient;
        this.frontierModelClient = frontierModelClient;
        this.meterRegistry = meterRegistry;
    }

    public String summarize(String tenantId, String text, boolean requiresDeepReasoning) {
        // 1. Model Routing: Basit özetleme için asla en pahalı modeli kullanma
        ChatClient client = requiresDeepReasoning ? frontierModelClient : fastModelClient;
        double costPer1kTokensUsd = requiresDeepReasoning ? 0.015 : 0.0004;
        String tier = requiresDeepReasoning ? "frontier" : "fast";

        var response = client.prompt().user(text).call().chatResponse();
        long totalTokens = response.getMetadata().getUsage().getTotalTokens();
        double estimatedUsd = (totalTokens / 1000.0) * costPer1kTokensUsd;

        // 2. Birim Ekonomisi Metriği: Kiracı ve model katmanı bazlı maliyet
        Counter.builder("finops.ai.cost.usd")
                .tag("tenant", tenantId)
                .tag("tier", tier)
                .register(meterRegistry)
                .increment(estimatedUsd);

        return response.getResult().getOutput().getText();
    }
}
```

Kubernetes tarafında ise Ders 2'de konuştuğumuz `requests` şişkinliğini (over-provisioning) yakalamak için Prometheus'ta şu basit **PromQL** sorgusunu haftalık çalıştırmak bile gözünü açar:

```promql
# İstenen (request) CPU ile gerçekte kullanılan CPU arasındaki israf oranı
1 - (
  sum by (namespace, pod) (rate(container_cpu_usage_seconds_total{container!=""}[24h]))
  /
  sum by (namespace, pod) (kube_pod_container_resource_requests{resource="cpu"})
)
```

Bu oran `%70`'in üzerindeyse, bulut sağlayıcına kullanmadığın hava için kira ödüyorsun demektir.

> **Altın Kural:** Maliyeti **Shift-Left** yap (sola kaydır). Faturayı ay sonunda PDF olarak görmek otopsi yapmaktır. Ders 4'teki IaC Pull Request pipeline'ına **Infracost** ekle ki, bir geliştirici `db.r7g.4xlarge` eklediğinde daha kod merge edilmeden PR yorumunda *"Bu değişiklik aylık faturayı +$1.140 artıracak"* uyarısı çıksın.

## Gerçek Hayatta Ne Zaman Patlar?

- **NAT Gateway ve Cross-AZ tuzağı:** Özel (private) subnet'teki Pod'ların S3'e veya Docker registry'ye giderken NAT Gateway üzerinden geçmesi, GB başına ciddi trafik ücreti yazar. S3/DynamoDB/ECR için ücretsiz **VPC Gateway/Interface Endpoint** kullanmayı unutan şirketler ayda binlerce doları sadece ağ aktarımına yakar.
- **Körü körüne Spot Instance kullanmak:** Spot makineler %70 ucuzdur ama bulut sağlayıcı 2 dakika önceden haber verip makineyi elinden alabilir. Stateful veritabanlarını veya tek kopya çalışan kritik servisleri Spot'a koyma; Spot'u stateless Kubernetes worker'larına ve Ders 2'deki `PodDisruptionBudget` korumalı servislere sakla.
- **Taahhüt (Savings Plan / Reserved Instance) almadan 7/24 sabit yük koşmak:** Yıl boyu hiç kapanmayacağı kesin olan temel üretim altyapısını on-demand (anlık) fiyattan ödemek, aynı kahveye her gün %40 fazla para vermektir.
- **Gözlemlenebilirlik faturasının sunucu faturasını geçmesi:** OpenTelemetry metrik etiketine `user_id` veya `request_id` koyarsan (yüksek kardinalite), bir gecede milyonlarca zaman serisi oluşur ve Datadog/Grafana faturan bulut faturanı sollar!

## Özet ve Altın Kurallar

- **FinOps bir mühendislik disiplinidir:** Toplam faturaya değil, sipariş veya kullanıcı başına düşen **birim maliyete** odaklan.
- **Etiketsiz kaynak, sahipsiz maliyettir:** Tüm altyapıyı IaC ile zorunlu maliyet etiketleriyle kur ve PR aşamasında maliyet tahmini çalıştır.
- **Hızlı kazanımları topla:** Java servislerini **ARM64**'e geçir, `dev/staging` ortamlarını gece kapat, Kubernetes `requests` değerlerini gerçek kullanıma göre buda.
- **AI ve ağ maliyetlerini kör uçuşa bırakma:** Model routing + semantic cache kullan; Cross-AZ trafiği ve NAT Gateway geçişlerini VPC Endpoint'lerle kıs.

## Pratik Görev

Kendi (veya hayali) bir Spring Boot + PostgreSQL + AI destekli SaaS uygulaman için bir **"FinOps Sağlık Karnesi"** çıkar:

1. **Birim Maliyet Formülü:** Uygulamanın en temel iş birimini seç (ör. *1.000 fatura* veya *1 aktif müşteri*) ve bu birimin maliyetini oluşturan 4 bileşeni (Compute, DB, Network, AI Token) listele.
2. **PromQL & Telemetri:** Yukarıdaki `CostAwareSummaryService` yaklaşımını kendi projene uyarla; her önemli iş akışı için Micrometer ile bir maliyet/kullanım metriği tanımla.
3. **Shift-Left Kontrolü:** Ders 4'te yazdığın OpenTofu/Pulumi koduna zorunlu `cost_center`, `service` ve `environment` etiketlerini ekle; eğer `dev` ortamıysa daha küçük veritabanı sınıfı ve gece kapatma politikası uygulayan bir koşul yaz.

Tebrikler! **Bölüm 13: Konteynerler, Kubernetes ve Cloud-Native** yolculuğunu tamamladın. Artık tek bir Java sınıfından başlayıp onu jilet gibi ince bir konteynere sarmayı, Kubernetes ile kesintisiz yönetmeyi, gerektiğinde Serverless/Wasm ile sadeleştirmeyi, tüm bulutu IaC ile kodlamayı ve ay sonunda CFO'yu gülümsetecek bir FinOps mimarisi kurmayı biliyorsun. Kahveni tazele, bir sonraki bölümde dağıtık sistemlerin derinliklerine dalmaya devam ediyoruz!

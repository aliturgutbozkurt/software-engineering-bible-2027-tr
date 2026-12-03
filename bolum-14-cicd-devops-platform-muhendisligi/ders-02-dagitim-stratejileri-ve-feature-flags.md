# Bölüm 14 — Ders 2: Dağıtım Stratejileri: Blue-Green, Canary, Rolling ve Feature Flags

Bundan on yıl önce birçok yazılım ekibi için "yeni sürüm çıkma gecesi" demek, Pazar sabahı 03:00'te siteye kocaman bir *"Bakım Çalışması Nedeniyle Hizmet Veremiyoruz"* pankartı asıp, soğumuş pizza eşliğinde veritabanı betiği çalıştırmak demekti. 2027 yılında ise bir bankacılık ya da e-ticaret uygulamasını 15 dakika kapatmak yalnızca gelir kaybı değil, doğrudan itibar krizidir. Modern yazılım mühendisliği, **uçak havadayken motor değiştirebilme sanatıdır**.

Ders 1'de hızlı, tekrarlanabilir ve Cosign ile imzalanmış OCI konteyner imajlarımızı ürettik. Peki o tertemiz imajı, milyonlarca aktif kullanıcının tek bir `502 Bad Gateway` bile görmeden üretim ortamına nasıl indiririz? Cevap, riski küçük parçalara bölen modern dağıtım stratejilerinde gizlidir.

## Rolling Update ve Blue-Green: Trafiği Kesmeden Değişim

En temel iki yaklaşım **Rolling Update** ve **Blue-Green** dağıtımıdır.

**Rolling Update** (yuvarlanan güncelleme), Kubernetes'in varsayılan stratejisidir. Eski sürümü çalıştıran pod'ları tek tek (veya küçük gruplar hâlinde) yenileriyle değiştirir. Ekstra donanım maliyeti düşüktür, ancak geçiş sırasında sistemde aynı anda hem `v1` hem `v2` çalışır.

Bu geçişte hiçbir isteğin havada kalmaması için Spring Boot uygulamanızın Kubernetes ile kibarca vedalaşması şarttır. Spring Boot 3.4+ ve 4.0'da zarif kapanış (graceful shutdown) ve yaşam döngüsü yoklamalarını (probes) şöyle yapılandırırız:

```yaml
# application.yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s

management:
  endpoint:
    health:
      probes:
        enabled: true
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

Pod kapatma sinyali (`SIGTERM`) aldığında Spring Boot önce `ReadinessState.REFUSING_TRAFFIC` durumuna geçer, Kubernetes yeni trafik göndermeyi keser ve içerideki mevcut HTTP istekleri 30 saniye içinde tamamlandıktan sonra JVM kapanır.

**Blue-Green** stratejisinde ise iki özdeş üretim ortamı yaşar: Canlı trafiği karşılayan **Blue (`v1`)** ve arka planda hazırlanan **Green (`v2`)**. Green üzerinde tüm duman testleri (smoke tests) geçtikten sonra yük dengeleyici (Load Balancer / Ingress) tek hamlede trafiği Blue'dan Green'e çevirir. Bir sorun mu çıktı? Trafiği saniyeler içinde tekrar Blue'ya döndürürsünüz. Dezavantajı açıktır: Geçiş anında iki kat altyapı kaynağı (FinOps açısından dikkat edilmesi gereken bir maliyet) tüketirsiniz.

## Canary Dağıtım: Kömür Madenindeki Kanarya

İsmini eski kömür madenlerinde zehirli gazı erken fark etmek için kullanılan kanaryalardan alan **Canary dağıtım**, yeni sürümü önce trafiğin yalnızca küçük bir dilimine (örneğin `%5`) açar. Sistemin davranışını **OpenTelemetry / Micrometer** metrikleriyle (HTTP `5xx` hata oranı, `p99` gecikme, JVM bellek baskısı) canlı izler; her şey yolundaysa trafiği kademeli artırır:

```text
                        ┌─► [v1 Stabil]  (%95 → %75 → %50 → %0)
[Kullanıcı Trafiği] ────┤
  (Gateway / Mesh)      └─► [v2 Canary]  (%5  → %25 → %50 → %100)
                                 │
                                 ▼
                    [Otomatik Metrik Analizi]
                    p99 < 250ms && 5xx < %0.5 ?
                       ├─ EVET ─► Sonraki Adıma Geç
                       └─ HAYIR ─► Otomatik Rollback (v1'e %100)
```

2027'de bunu el yordamıyla yapmıyoruz; **Argo Rollouts** gibi Progressive Delivery araçları Prometheus/OpenTelemetry sorgularını otomatik değerlendirir:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: payment-service
spec:
  replicas: 10
  strategy:
    canary:
      steps:
        - setWeight: 5
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: slo-error-rate-check
        - setWeight: 25
        - pause: { duration: 10m }
        - setWeight: 100
```

Eğer `v2` sürümü `%5`'lik dilimde beklenmedik bir `NullPointerException` fırtınası koparırsa, kullanıcıların `%95`'i bunu hiç fark etmeden sistem kendini otomatik olarak `v1`'e geri çeker.

> **Mühendis Notu:** Canary analizinde yalnızca HTTP `5xx` sayısına bakmak yetmez. İş metriklerini (örneğin "dakikadaki başarılı ödeme sayısı") de Micrometer üzerinden dışa aktarın. `200 OK` dönüp boş sepet gösteren bir bug'ı sadece teknik metriklerle yakalayamazsınız.

## Dağıtımı Sürümden Ayırmak: Feature Flags ve OpenFeature

Dağıtım stratejilerinin en üst seviyesi şu gerçeği kabul etmektir: **Deployment (kodu sunucuya koymak) ile Release (özelliği kullanıcıya açmak) aynı şey değildir.**

Kodu `main` dalına alıp üretim ortamına dağıtabilirsiniz, ama yeni özelliği bir **Feature Flag** (özellik bayrağı) arkasında kapalı tutarsınız. Böylece yeni yapay zekâ destekli arama motorunuzu önce yalnızca şirket içi çalışanlara, sonra beta kullanıcılarının `%10`'una açabilir; ters giden bir durumda yeni bir dağıtım beklemeden tek tıkla (**kill-switch**) kapatabilirsiniz.

2027'de belirli bir SaaS sağlayıcısına kilitlenmemek için CNCF standardı **OpenFeature** SDK'sını kullanırız. Modern Java 25 `record` ve `sealed interface` yapısıyla temiz bir Spring Boot entegrasyonu şöyle görünür:

```java
package com.example.checkout;

import dev.openfeature.sdk.Client;
import dev.openfeature.sdk.MutableContext;
import org.springframework.stereotype.Service;

@Service
public class CheckoutPricingService {

    private final Client featureClient;
    private final LegacyPricingEngine legacyEngine;
    private final DynamicAiPricingEngine aiEngine;

    public CheckoutPricingService(
            Client featureClient,
            LegacyPricingEngine legacyEngine,
            DynamicAiPricingEngine aiEngine) {
        this.featureClient = featureClient;
        this.legacyEngine = legacyEngine;
        this.aiEngine = aiEngine;
    }

    public PriceQuote calculate(PricingRequest request) {
        var context = new MutableContext(request.customerId())
                .add("tier", request.membershipTier())
                .add("region", request.region());

        boolean useAiPricing = featureClient.getBooleanValue(
                "checkout-ai-dynamic-pricing", false, context);

        return useAiPricing
                ? aiEngine.calculate(request)
                : legacyEngine.calculate(request);
    }
}

record PricingRequest(String customerId, String membershipTier, String region) {}
record PriceQuote(long amountInCents, String engineUsed) {}
```

Burada kritik bir detay vardır: Feature Flag servisi anlık olarak erişilemez olursa `defaultValue` olan `false` devreye girer ve sistem güvenli eski yoldan (`legacyEngine`) çalışmaya devam eder.

### Stratejilerin Karşılaştırması

| Strateji | Rollback Hızı | Ekstra Altyapı Maliyeti | Etki Alanı (Blast Radius) | En İdeal Kullanım |
| :--- | :--- | :--- | :--- | :--- |
| **Rolling Update** | Orta (dakikalar) | Çok Düşük | Yüksek (geçişte artar) | Düşük riskli, geriye uyumlu standart güncellemeler |
| **Blue-Green** | Anında (saniyeler) | Yüksek (`2x` kapasite) | Ya hep ya hiç | Katı regülasyonlu, anında geçiş gereken kritik servisler |
| **Canary** | Otomatik / Saniyeler | Düşük-Orta | Çok Düşük (`%1–%5`) | Yüksek trafikli, SLO odaklı mikroservisler |
| **Feature Flags** | Milisaniyeler | İhmal edilebilir | Granüler (kullanıcı bazlı) | A/B testleri, kademeli ürün lansmanı, kill-switch |

> **Altın Kural:** Geriye dönük uyumlu olmayan (breaking) veritabanı değişikliklerini asla tek seferde yapmayın. **Expand & Contract** (Genişlet ve Daralt) desenini uygulayın: Önce yeni kolonu ekle (`v1` ve `v2` ikisi de çalışsın), veriyi taşı, `v2`'ye tam geçtikten sonra eski kolonu ayrı bir dağıtımda sil.

## Gerçek Hayatta Ne Zaman Patlar?

- **Veritabanı Şema Çakışmaları:** Canary veya Rolling Update sırasında `v1` ve `v2` aynı veritabanına konuşur. Eğer `v2` geçişinde `ALTER TABLE users DROP COLUMN phone` çalıştırdıysanız, hâlâ canlıda olan `v1` pod'ları saniyeler içinde alev alır.
- **Zombi Feature Flag'ler:** Geçici açılıp bir daha temizlenmeyen yüzlerce `if (flagEnabled)` bloğu, birkaç yıl içinde kod tabanını okunamaz bir labirente çevirir. Her release flag'ine bir **son kullanma tarihi (TTL)** ve temizlik bileti atayın.
- **Uzun Ömürlü Bağlantılar:** HTTP/2, HTTP/3, gRPC veya WebSocket kullanan istemciler aynı pod'a yapışık kalabilir. Pod'lar ölçeklenirken veya Canary ağırlığı değişirken L4 yerine L7 (uygulama katmanı) yük dengeleme kullanmazsanız trafik yeni sürüme eşit dağılmaz.

## Özet ve Altın Kurallar

- **Zarafetle kapanın:** Kubernetes üzerinde çalışan her Spring Boot servisi `server.shutdown=graceful` ve `readiness/liveness` yoklamalarını aktif etmelidir.
- **Riski dilimleyin:** Canary dağıtımı OpenTelemetry/Micrometer SLO metrikleriyle birleştirerek hataları kullanıcıların `%5`'inde otomatik durdurun.
- **Deployment ≠ Release:** Kodu güvenle üretim ortamına gönderin, özelliği OpenFeature bayraklarıyla kontrollü açın ve işi biten bayrakları mutlaka silin.
- **Veritabanını unutmayın:** Sıfır kesintili dağıtım yalnızca kodla değil, **Expand & Contract** şema geçiş disipliniyle mümkündür.

## Pratik Görev

Bir Spring Boot servisinizde şu iki adımı uygulayın:

1. `application.yaml` dosyanızda `graceful` shutdown ve Kubernetes liveness/readiness probe'larını etkinleştirin; yerel ortamda bir endpoint'e 5 saniyelik yapay gecikme koyup istek devam ederken `kill -TERM <pid>` göndererek isteğin kesilmeden `200 OK` döndüğünü gözlemleyin.
2. Servisinizdeki bir iş kuralını **OpenFeature** `Client` arayüzü arkasına alın ve varsayılan (`false`) değerde eski davranışın, bayrak açıldığında yeni davranışın çalıştığını doğrulayan iki birim testi yazın.

*Bir sonraki derste, bu dağıtımları insan eliyle `kubectl apply` çalıştırmadan nasıl tamamen Git merkezli ve kendi kendini onaran bir yapıya dönüştüreceğimizi — GitOps ve ArgoCD yaklaşımını — inceleyeceğiz.*

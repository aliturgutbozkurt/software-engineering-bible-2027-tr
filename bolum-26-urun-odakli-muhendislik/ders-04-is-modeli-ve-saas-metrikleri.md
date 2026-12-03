# Bölüm 26 — Ders 4: İş Modeli Okuryazarlığı: SaaS Metrikleri, Unit Economics ve Mühendislik Etkisi

Yeni çıkardığınız "Yapay Zekâ Destekli Belge Analizi" özelliği ortalığı kasıp kavuruyor. Ders 2'deki deney panoları yemyeşil, kullanıcılar özelliğe bayılmış. Ekipçe kutlama yaparken ay sonunda CFO'dan soğuk duş etkisi yaratan bir mesaj geliyor: *"Arkadaşlar, bu ayki LLM API ve vektör veritabanı faturamız \$44.000 geldi. Bu özelliği kullanan Pro müşterilerimizden aldığımız toplam aylık abonelik geliri ise \$29.000. Şu an her yeni müşteri kazandığımızda şirket biraz daha hızlı batıyor!"*

Tebrikler: Teknik olarak kusursuz çalışan, saniyede binlerce isteği Virtual Threads ile tereyağı gibi işleyen bir **para yakma makinesi** inşa ettiniz.

Ders 1'de problem çözmeyi, Ders 2'de veriyi, Ders 3'te kapsamı konuştuk. Ama bir mühendisi "iyi kod yazan" seviyesinden **Staff / Product Engineer** seviyesine sıçratan asıl kaldıraç, çalıştığı şirketin **nasıl para kazandığını ve nasıl para kaybettiğini** bilmesidir.

## Bir Mühendisin Bilmesi Gereken 6 Temel SaaS Metriği

Finansal okuryazarlık sadece MBA mezunlarının tekelinde değildir. Yazdığın her SQL sorgusu, seçtiğin her bulut bölgesi ve kurduğun her önbellek (cache) katmanı doğrudan şirketin gelir tablosuna dokunur. İşte masada konuşulan 6 temel metrik ve senin bunlara doğrudan etkin:

| Metrik | Ne Anlama Gelir? | Sağlıklı Hedef (SaaS) | Mühendisin Doğrudan Etkisi |
| :--- | :--- | :--- | :--- |
| **MRR / ARR** | Aylık / Yıllık Yinelenen Gelir | İstikrarlı büyüme | Ödeme akışı kesintisizliği, self-servis paket yükseltme (upgrade) hızı |
| **CAC** | Bir müşteriyi kazanma maliyeti | Ne kadar düşükse o kadar iyi | Hızlı onboarding, düşük sürtünmeli Passkeys/OAuth 2.1 kayıt akışı, SEO hızı |
| **LTV** | Bir müşterinin ömrü boyunca bıraktığı net değer | **LTV / CAC > 3** | Güvenilirlik (uptime), düşük hata oranı, ürünün vazgeçilmezliği |
| **Churn** | Aboneliğini iptal eden müşteri/gelir oranı | Aylık <%2 (B2B'de çok daha düşük) | Yavaş sayfalar ve 500 hataları sessiz churn sebebidir; performans churn'ü düşürür |
| **NRR** | Mevcut müşterilerden gelen net gelir büyümesi | **>%110–120** | Kullanım bazlı (usage-based) ek paketler, kurumsal SSO/audit özellikleri |
| **Gross Margin** | `(Gelir - COGS) / Gelir` (Brüt Kâr Marjı) | Klasik SaaS %75–85; AI SaaS %60+ | **FinOps!** DB sorgu maliyeti, LLM token tüketimi, CDN ve bulut verimliliği |

> **Altın Kural:** Teknik borç veya mimari iyileştirme için yöneticinden zaman isterken *"Kod çok çirkin, refactor lazım"* deme. *"Bu önbelleksiz AI çağrısı ve ağır sorgular müşteri başına COGS maliyetimizi \$3,20 artırıyor ve Brüt Kâr Marjımızı %6 eritiyor; 3 günlük iyileştirmeyle ayda \$14.000 tasarruf edeceğiz"* de. Bütçe ve sprint önceliği aynı toplantıda onaylanır.

## 2027'de Unit Economics ve AI FinOps: Bir İsteğin Gerçek Maliyeti

**Unit Economics (Birim Ekonomi)**, tek bir müşteriden (veya tek bir işlemden) elde ettiğin gelir ile o müşteriye hizmet vermenin sana olan değişken maliyeti (**COGS — Cost of Goods Sold**) arasındaki dengedir.

2018'de bir SaaS müşterisinin aylık sunucu ve veritabanı maliyeti birkaç sentti; dolayısıyla marjlar otomatik olarak %85 civarındaydı. **2027'de ise oyun kökten değişti.** Ürünlerin çoğu Spring AI, büyük dil modelleri (LLM), embedding çağrıları ve `pgvector` aramaları içeriyor. Artık tek bir hevesli kullanıcı, arka planda yüzlerce uzun bağlamlı (long-context) prompt çalıştırarak kendi \$29'lık aylık aboneliğini 48 saatte zarara sokabiliyor!

```text
  [Müşteri Aylık Geliri: $29.00]
                 │
                 ▼
  ┌──────────────────────────────────────────────────────────┐
  │ DEĞİŞKEN MALİYETLER (COGS / Müşteri Başına)              │
  │  • LLM Token Maliyeti (Input/Output) ........ $14.50     │
  │  • PostgreSQL + pgvector + Bulut ............ $ 2.10     │
  │  • SMS / E-posta / Ödeme Komisyonu .......... $ 1.40     │
  │  TOPLAM COGS ................................ $18.00     │
  └──────────────────────────┬───────────────────────────────┘
                             ▼
  [Brüt Kâr: $11.00 -> Marj: %37.9 (TEHLİKE!)]
                             │
         MÜHENDİSLİK KALDIRAÇLARI (FinOps)
         1. Model Routing (Basit iş -> Küçük/Ucuz Model)
         2. Semantic / Prompt Caching (%60 tekrar azalması)
         3. Paket Bazlı Bütçe Koruması (Tiered Quotas)
                             │
                             ▼
  [Yeni COGS: $4.80 -> Yeni Brüt Marj: %83.4 (SAĞLIKLI!)]
```

Gördüğün gibi, burada şirketi kurtaran şey fiyat artırmak değil; **akıllı bir mühendislik mimarisidir.**

## FinOps'u Kodun İçine Gömmek: Model Routing ve Maliyet Koruması

Modern Java (21–25) ve Spring Boot 3.4+/4.0 ile **Unit Economics'i doğrudan kodun içine bir iş kuralı olarak** yazabilirsin. Aşağıdaki örnekte her isteği körü körüne en pahalı frontier modele göndermek yerine, görevin karmaşıklığına ve müşterinin paketine göre **Model Routing** yapıyor, aynı zamanda maliyet bütçesini (`CostGuard`) ve Micrometer FinOps metriklerini takip ediyoruz:

```java
package com.bible.finops;

import io.micrometer.core.instrument.DistributionSummary;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.math.RoundingMode;

public enum PlanTier {
    FREE(new BigDecimal("0.50")),
    PRO(new BigDecimal("6.00")),
    ENTERPRISE(new BigDecimal("45.00"));

    private final BigDecimal monthlyAiCostCapUsd;
    PlanTier(BigDecimal cap) { this.monthlyAiCostCapUsd = cap; }
    public BigDecimal monthlyAiCostCapUsd() { return monthlyAiCostCapUsd; }
}

public sealed interface AiModelChoice permits AiModelChoice.FastCheap, AiModelChoice.Frontier {
    String modelId();
    BigDecimal costPer1kTokensUsd();

    record FastCheap() implements AiModelChoice {
        @Override public String modelId() { return "gemini-flash-lite"; }
        @Override public BigDecimal costPer1kTokensUsd() { return new BigDecimal("0.0004"); }
    }

    record Frontier() implements AiModelChoice {
        @Override public String modelId() { return "gemini-pro-2027"; }
        @Override public BigDecimal costPer1kTokensUsd() { return new BigDecimal("0.0080"); }
    }
}

@Service
public class AiUnitEconomicsService {

    private final TenantUsageRepository usageRepository;
    private final MeterRegistry meterRegistry;

    public AiUnitEconomicsService(TenantUsageRepository usageRepository, MeterRegistry meterRegistry) {
        this.usageRepository = usageRepository;
        this.meterRegistry = meterRegistry;
    }

    public AiModelChoice selectModel(PlanTier tier, boolean requiresDeepReasoning, String tenantId) {
        BigDecimal currentMonthCost = usageRepository.findMonthlyCostUsd(tenantId);

        // Paket maliyet tavanı aşıldıysa marjı korumak için ucuz modele düş veya kibar uyarı ver
        if (currentMonthCost.compareTo(tier.monthlyAiCostCapUsd()) >= 0) {
            meterRegistry.counter("finops.ai.budget_cap_hit", "tier", tier.name()).increment();
            return new AiModelChoice.FastCheap();
        }

        // Basit özetleme/sınıflandırma için Frontier model yakma!
        return (requiresDeepReasoning && tier != PlanTier.FREE)
                ? new AiModelChoice.Frontier()
                : new AiModelChoice.FastCheap();
    }

    public void recordTokenSpend(PlanTier tier, AiModelChoice model, int totalTokens, String tenantId) {
        BigDecimal costUsd = model.costPer1kTokensUsd()
                .multiply(BigDecimal.valueOf(totalTokens))
                .divide(BigDecimal.valueOf(1000), 6, RoundingMode.HALF_UP);

        // Detaylı faturalandırma ve tenant takibi PostgreSQL'e yazılır
        usageRepository.addMonthlyCost(tenantId, costUsd);

        // Prometheus/OpenTelemetry'ye SADECE düşük kardinaliteli etiketler gönderilir
        DistributionSummary.builder("finops.ai.request_cost_usd")
                .tag("tier", tier.name())
                .tag("model", model.modelId())
                .register(meterRegistry)
                .record(costUsd.doubleValue());
    }
}
```

Bu 60 satırlık kod, şirketin Brüt Kâr Marjını %40'lardan %80'lere taşıyabilecek kadar güçlüdür. Üstelik bunu kullanıcı deneyimini bozmadan, sadece **doğru işe doğru modeli** yönlendirerek yapar.

> **Mühendis Notu:** Micrometer veya OpenTelemetry metrik etiketlerine (tag) sakın `tenantId` veya `userId` basma! Binlerce müşteri olduğunda yüksek kardinalite (high cardinality) yüzünden Prometheus/Grafana faturanı patlatır, FinOps yaparken ikinci bir FinOps faciası yaratırsın. Tenant bazlı kuruş hesabını veritabanında (PostgreSQL/ClickHouse) tut; zaman serisi metriklerinde sadece `tier` ve `model` gibi sınırlı etiketler kullan.

## Gerçek Hayatta Ne Zaman Patlar?

1. **"Sınırsız" Planlarda Kötüye Kullanım:** Pazarlama ekibi "Sınırsız AI Asistanı!" sloganıyla paket sattığında, arka planda adil kullanım kotası (rate limit + maliyet tavanı) koymazsan, API'ni script'e bağlayan tek bir müşteri 200 normal müşterinin kârını bir gecede eritir.
2. **Yanlış Yerde Mikro-Optimizasyon:** Aylık bulut maliyeti \$15 olan bir Spring Boot pod'unun heap belleğini %10 küçültmek için 3 gün uğraşırken, her istekte 4.000 tokenlık statik sistem prompt'unu önbelleklemeden (prompt caching olmadan) gönderip ayda \$9.000 yakmak. Önce faturadaki en büyük kaleme saldır!
3. **Churn'ü Sadece Satış Ekibinin Derdi Sanmak:** Müşteriler çoğu zaman "rakip daha ucuz" diye değil, en kritik anda uygulaman 8 saniyede açıldığı veya 502 hatası verdiği için sessizce ayrılır. Güvenilirlik ve hız doğrudan **LTV'yi artıran** bir gelir özelliğidir.

## Özet ve Altın Kurallar

- **Kodun bir fiyat etiketi vardır:** Her mimari karar, şirketin CAC, LTV, Churn veya Brüt Kâr Marjı ibresini bir yöne oynatır.
- **2027'de AI COGS'u marj katilidir:** Model routing, prompt/semantic caching ve paket bazlı maliyet tavanları artık opsiyonel değil, hayatta kalma refleksidir.
- **Yönetimle para dilinde konuş:** Teknik iyileştirme önerilerini "daha temiz kod" yerine "düşen COGS, azalan Churn, artan marj" olarak çerçevele.
- **Kardinaliteye dikkat et:** FinOps ölçümü yaparken izleme sistemini yüksek kardinaliteli etiketlerle çökertme.

## Pratik Görev

Şirketinin **\$20/ay** fiyatlı "Pro" paketinde kullanıcılar ortalama ayda 400 kez AI asistanına soru soruyor. Şu an tüm sorular 1.000 token başına **\$0,012** maliyetli tek bir büyük modele gidiyor ve her soru ortalama **2.500 token** tüketiyor.

1. **Birim Ekonomi Hesabı:** Mevcut durumda tek bir Pro kullanıcının sadece AI kaynaklı aylık COGS maliyetini ve Brüt Kâr Marjını (diğer altyapı giderleri \$1,50 varsayımıyla) hesapla. Şirket şu an kârda mı, zararda mı?
2. **Mühendislik Çözümü:** Soruların %75'inin basit sınıflandırma/SSS olduğunu ve 1.000 token başına **\$0,0005** maliyetli küçük bir modelle (veya %30 oranında Redis/pgvector semantic cache ile) çözülebileceğini varsay. Yeni COGS'u ve yeni Brüt Kâr Marjını hesapla.
3. **Kodlama:** Yukarıdaki `AiUnitEconomicsService` örneğine basit bir **Semantic Cache kontrolü** (`Optional<String> findCachedAnswer(...)`) ekleyerek cache hit olduğunda `finops.ai.cache_saved_usd` metriğini artıran Spring Boot metodunu yaz.

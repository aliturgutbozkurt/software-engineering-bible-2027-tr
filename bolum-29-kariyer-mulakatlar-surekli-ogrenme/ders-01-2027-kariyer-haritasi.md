# Bölüm 29 — Ders 1: 2027'de Yazılım Mühendisliği Kariyer Haritası ve Uzmanlaşma

2018 yılında bir Java geliştiricisi olarak Spring MVC, Hibernate ve temel Docker bilgisiyle "Senior" unvanını kapıp rahat bir koltuğa oturabiliyordunuz. 2027'ye hoş geldiniz: bugün bir Agentic Coding aracı, standart bir CRUD mikroservisini, Flyway migrasyonlarını ve Testcontainers entegrasyon testlerini kahveniz soğumadan 45 saniyede yazıp PR açabiliyor.

Geçen yıl aynı takımda çalışan iki kıdemli mühendisin hikâyesi bu kırılmayı özetliyor. İlk mühendis, Jira'daki biletleri ışık hızıyla kapatmakta ustaydı; ancak işi "verilen speki koda çevirmek" ile sınırlıydı. AI ajanları o katmanı ucuzlattığında, şirketteki etkisi bir anda görünmez oldu. İkinci mühendis ise bilet açılmadan önce ürün ekibiyle masaya oturuyor, Spring Modulith sınırlarını çiziyor, PostgreSQL + `pgvector` maliyetini FinOps gözüyle hesaplıyor ve AI ajanlarının güvenle kod üretebileceği mimari korkulukları (guardrails) inşa ediyordu. İkisi de aynı yıl mezun olmuştu; biri "kod yazan kaynak", diğeri "sistem kuran Staff Engineer" olarak konumlandı.

Bu derste, 2027 gerçeklerinde yazılım mühendisliği kariyer haritasını nasıl okuyacağınızı, hangi yolda derinleşmeniz gerektiğini ve kod kalitesinin ötesinde nasıl **kaldıraç (leverage)** üreteceğinizi konuşacağız.

## 2027'nin İkili Kariyer Yolu: IC (Individual Contributor) vs. EM (Engineering Manager)

Eskiden "iyi kod yazan terfi eder, yönetici olur, bir daha da IDE yüzü görmez" gibi absürt bir kural vardı. Bugün olgun teknoloji organizasyonları **ikili kariyer merdiveni (dual-track career ladder)** kullanır. Senior seviyesine kadar yol ortaktır; oradan sonra iki eşit ağırlıklı ama bambaşka kaslar isteyen patika ayrılır:

```text
                      [ Junior Engineer ]
                              │
                              ▼
                     [ Mid-Level Engineer ]
                              │
                              ▼
                      [ Senior Engineer ]
                              │
              ┌───────────────┴───────────────┐
              │ (Teknik Kaldıraç)             │ (İnsan & Organizasyon Kaldıracı)
              ▼                               ▼
     [ Staff Engineer ]             [ Engineering Manager ]
              │                               │
              ▼                               ▼
   [ Principal Engineer ]          [ Senior EM / Head of Eng ]
              │                               │
              ▼                               ▼
  [ Distinguished Engineer ]          [ Director / VP of Eng ]
```

Bu çatallanma tek yönlü bir otoban değildir; sarkaç (pendulum) gibidir. İki yıl Engineering Manager yapıp tekrar Staff Engineer olarak teknik derinliğe dönmek, 2027'de zayıflık değil, aksine organizasyonu içeriden tanıyan müthiş bir süper güçtür.

> **Altın Kural:** Yönetici olmak bir "terfi" değil, **meslek değişikliğidir**. Kod yazmaktan, sistem darboğazlarını çözmekten ve JVM profiler çıktılarında kaybolmaktan keyif alıyorsanız IC (Staff+) hattında kalın; insanları büyütmek, bütçe yönetmek ve organizasyonel sürtünmeyi azaltmak sizi heyecanlandırıyorsa EM hattına geçin.

## Kod Yazan Değil, Sistem Kuran Mühendis: T-Shaped'den Comb-Shaped'e

Yıllarca bize "T-shaped ol, bir konuda derinleş, diğerlerinden haberdar ol" dendi. 2027'de tek bacaklı derinlik artık riskli. Modern piyasa **Comb-Shaped (tarak modeli)** mühendisleri ödüllendiriyor: iki veya üç kritik alanda jilet gibi derin (örneğin modern JVM/Spring Boot mimarisi + veri/PostgreSQL performansı + AI/MCP entegrasyonu), geri kalan alanlarda (FinOps, güvenlik, gözlemlenebilirlik, ürün stratejisi) ise doğru soruları sorabilecek kadar geniş bilgi.

2020'nin kıdemli mühendisi ile 2027'nin yüksek etkili mühendisi arasındaki farkı net görelim:

| Boyut | 2020 Kıdemli Mühendisi | 2027 Kıdemli / Staff+ Mühendisi |
| :--- | :--- | :--- |
| **Kod Üretimi** | Boilerplate ve CRUD'u elle, hızlı yazar | Agentic Coding araçlarını yönetir, mimari kontratı ve kalite kapılarını tasarlar |
| **Eşzamanlılık & JVM** | Thread pool ayarı, reaktif karmaşa | Java 21–25 LTS Virtual Threads, Structured Concurrency, sade ve okunabilir kod |
| **Veri & AI** | İlişkisel DB + temel cache | PostgreSQL + `pgvector`, Spring AI, MCP sunucuları, deterministik olmayan çıktıların testi |
| **Operasyon & Maliyet** | "Cloud halleder, auto-scale açık" | OpenTelemetry izlenebilirliği, istek başı maliyet (FinOps), Resilience4j ile kontrollü düşüş |
| **Regülasyon & Güvenlik** | Temel JWT ve OWASP kontrolü | Passkeys / OAuth 2.1, Zero Trust, EU AI Act uyumlu denetim izleri (audit trail) |

## Seviye Farkı Kodda Nasıl Görünür? (Senior vs. Staff+ Bakış Açısı)

Kariyer seviyesi sadece unvanla değil, **belirsizliği nasıl modelleyip sistem sınırlarına dönüştürdüğünüzle** ölçülür. Bir Mid-Level mühendis "çalısıyor mu?" diye sorar. Bir Senior mühendis "testi, hatası ve performansı tam mı?" diye sorar. Bir Staff+ mühendis ise "bu tasarım 6 ay sonra başka bir takım veya bir AI ajanı dokunduğunda kendini koruyabilir mi, maliyeti ölçülebilir mi?" diye sorar.

Bunu Java 25 ve Spring Boot 3.4+/4.0 dünyasından somut bir örnekle görelim. Diyelim ki şirketinizin AI destekli bir değerlendirme servisine yeni bir strateji ekliyorsunuz. Rastgele `String` bayrakları ve `if-else` blokları yerine, derleyicinin bile sizi koruduğu kapalı bir tip hiyerarşisi (`sealed interface`), `record` tabanlı değişmez kontratlar ve Micrometer/OpenTelemetry ile FinOps maliyet etiketi basan bir yapı kurmak, "sistem kuran mühendis" refleksidir:

```java
package com.bible.career.architecture;

import io.micrometer.observation.Observation;
import io.micrometer.observation.ObservationRegistry;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.Instant;

// Derleyici destekli kapalı karar modeli (Java 21-25 LTS)
public sealed interface ExecutionStrategy
        permits ExecutionStrategy.DeterministicRule,
                ExecutionStrategy.AgenticWorkflow,
                ExecutionStrategy.HumanInTheLoop {

    record DeterministicRule(String ruleId) implements ExecutionStrategy {}

    record AgenticWorkflow(String modelName, BigDecimal maxTokenBudgetUsd)
            implements ExecutionStrategy {}

    record HumanInTheLoop(String escalationQueue, Instant slaDeadline)
            implements ExecutionStrategy {}
}

public record DecisionOutcome(String traceSummary, BigDecimal estimatedCostUsd) {}

@Service
public class StrategyDispatcher {

    private final ObservationRegistry observationRegistry;

    public StrategyDispatcher(ObservationRegistry observationRegistry) {
        this.observationRegistry = observationRegistry;
    }

    public DecisionOutcome dispatch(ExecutionStrategy strategy) {
        return Observation.createNotStarted("decision.dispatch", observationRegistry)
                .lowCardinalityKeyValue("strategy.type", strategy.getClass().getSimpleName())
                .observe(() -> switch (strategy) {
                    case ExecutionStrategy.DeterministicRule(var ruleId) ->
                            new DecisionOutcome("Kural çalıştırıldı: " + ruleId, BigDecimal.ZERO);

                    case ExecutionStrategy.AgenticWorkflow(var model, var budget)
                            when budget.compareTo(new BigDecimal("0.50")) > 0 ->
                            throw new IllegalStateException(
                                    "FinOps korkuluğu tetiklendi! Bütçe limiti aşıldı: " + model);

                    case ExecutionStrategy.AgenticWorkflow(var model, var budget) ->
                            new DecisionOutcome("Spring AI / MCP akışı: " + model, budget);

                    case ExecutionStrategy.HumanInTheLoop(var queue, var deadline) ->
                            new DecisionOutcome("İnsan onay kuyruğunda: " + queue + " (SLA: " + deadline + ")",
                                    new BigDecimal("0.05"));
                });
    }
}
```

Buradaki inceliğe dikkat edin: Kod sadece iş mantığını çalıştırmıyor. `sealed interface` ile gelecekte eklenecek yeni bir stratejinin `switch` içinde unutulmasını derleme zamanında engelliyor, `when` koruyucusuyla FinOps bütçe limitini iş kuralına gömüyor ve `ObservationRegistry` üzerinden OpenTelemetry'ye düşük kardinaliteli (low-cardinality) metrik basıyor. İşte Staff+ seviyesi, bu "görünmez güvenlik ağlarını" her günün rutinine dönüştürmektir.

> **Mühendis Notu:** 2027'de değerinizi belirleyen şey saatte kaç satır Java kodu yazdığınız değil, **yanlış mimari kararları üretime çıkmadan önce ne kadar ucuz durdurabildiğinizdir**.

## 2027'de Yüksek Kaldıraçlı Uzmanlaşma Alanları

"Peki ben hangi alanda derinleşmeliyim?" sorusunun tek bir cevabı yok; ama 2027 piyasasında arz-talep makasının en açık olduğu dört ana uzmanlaşma kümesi öne çıkıyor:

1. **AI Engineering ve Agentic Sistemler:** Sadece prompt yazmak değil; Spring AI, MCP (Model Context Protocol) sunucuları, `pgvector` ile hibrit arama, değerlendirme (eval) boru hatları ve EU AI Act uyumlu denetlenebilir yapay zekâ mimarileri kurmak.
2. **Platform Engineering ve FinOps:** Geliştiricilerin "altın patika" (golden path) üzerinden güvenle üretim yapmasını sağlayan iç platformlar (IDP), OpenTelemetry gözlemlenebilirliği ve bulut/LLM faturasını %40 aşağı çeken mimari optimizasyonlar.
3. **Modern JVM ve Modüler Dağıtık Sistemler:** Gereksiz mikroservis çorbasını Spring Modulith ile disiplinli modüler monolitlere evirmek, Java 25 Virtual Threads ile yüksek eşzamanlılıkta düşük gecikme (tail latency) sağlamak.
4. **Güvenlik ve Kimlik Mimarisi:** Şifresiz dünya (Passkeys), OAuth 2.1, servisler arası Zero Trust ve tedarik zinciri güvenliği (SBOM).

## Sık Yapılan Hatalar ve Tuzaklar

- **Unvan Enflasyonuna (Title Inflation) Aldanmak:** 8 kişilik bir girişimde "Principal Architect" unvanı almak harika hissettirebilir; ama sektördeki karşılığı, sorumluluk kapsamınız (scope) ve çözdüğünüz belirsizliğin büyüklüğüdür.
- **Sadece Framework Ezberlemek:** Spring Boot 4'ün notasyonlarını bilmek araçtır, amaç değil. HTTP/3, veri tutarlılığı, kuyruk teorisi ve sistem tasarımı temelleri 15 yıl yaşar; framework API'leri 3 yılda değişir.
- **Görünmeyen "Glue Work" Tuzağı:** Takımın tüm toplantı notlarını tutmak, bozuk CI borularını sessizce tamir etmek ve yeni gelenleri sürekli mentorlamak değerlidir; ancak bunları stratejik teknik projelerle dengelemez ve görünür kılmazsanız terfi dönemlerinde "teknik etkisi yetersiz" damgası yiyebilirsiniz.
- **AI'a İnatlaşmak ya da Körlemesine Teslim Olmak:** "Ben kodumu elimle yazarım" diyenler hızda, "AI ne ürettiyse merge ettim" diyenler ise üretim kesintilerinde elenir. Kazananlar, AI'ı kıdemli bir stajyer gibi yönetip mimari disiplini elinde tutanlardır.

## Özet ve Altın Kurallar

- Kariyer merdiveni Senior'dan sonra **IC (Staff+)** ve **EM (Yönetim)** olarak ikiye ayrılır; geçişler kalıcı değil, sarkaç gibidir.
- 2027'de tek uzmanlıklı "T-shaped" profil yerine, 2–3 teknik sütunda derinleşmiş **Comb-Shaped** profil en yüksek pazar değerini üretir.
- Agentic Coding çağında rekabet avantajınız "kod yazma hızı" değil; **mimari sınır çizme, FinOps bilinci, gözlemlenebilirlik ve risk azaltma** becerisidir.
- Kıdem seviyeniz, unvanınızla değil, tek başınıza değil **takımlar arası kaldıraçla** çözdüğünüz belirsizlik miktarıyla ölçülür.

## Pratik Görev

Bu hafta kendinize 45 dakika ayırıp kişisel **2027 Kariyer ve Uzmanlaşma Radarı**nızı çıkarın:

1. Mevcut bilginizi 1'den 5'e kadar puanlayın: *(a) Modern JVM & Spring Boot mimarisi, (b) Veri & Performans, (c) AI/MCP & Agentic araçlar, (d) Gözlemlenebilirlik & FinOps, (e) Ürün ve iletişim etkisi.*
2. Önümüzdeki 6 ay için **en fazla 2 derinleşme sütunu** seçin (hepsine aynı anda saldırmayın).
3. Mevcut projenizde en çok sorun çıkaran veya belirsizliği en yüksek 1 iş akışını belirleyin; yukarıdaki `ExecutionStrategy` örneğindeki gibi `sealed interface` + `ObservationRegistry` kullanarak tip güvenli ve ölçülebilir bir kontrat taslağı (POC) yazıp takımınızla paylaşın. Bir sonraki derste, bu birikimi 2027'nin modern teknik mülakatlarında nasıl masaya koyacağımızı inceleyeceğiz.

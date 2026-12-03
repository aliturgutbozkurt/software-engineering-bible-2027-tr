# Bölüm 21 — Ders 4: Model Seçimi, Maliyet-Gecikme Dengesi ve Küçük Dil Modelleri (SLM/Local LLM)

200 metre ötedeki fırından ekmek almaya Formula 1 aracıyla gider misiniz? Elbette hayır; hem yakıt masrafı akıl almaz olur hem de dar sokakta manevra yapana kadar yürüyen komşunuz ekmeği alıp eve dönmüş olur. Ne var ki birçok yazılım ekibi canlı sistemlerinde tam olarak bunu yapıyor: Basit bir Türkçe duygu analizi veya 3 alanlık fatura sınıflandırması için en pahalı, en ağır **Frontier / Reasoning** modelini çağırıyor. Sonuç? Basit bir `{"priority": "HIGH"}` cevabı için 6 saniye bekleme süresi, gizli "düşünme token'ları" (thinking tokens) yüzünden şişen faturalar ve ay sonunda kapınızı çalan sinirli bir FinOps ekibi.

2027'de iyi bir AI mühendisi "En akıllı model hangisi?" diye sormaz; **"Bu işin kalite eşiğini geçen en küçük, en hızlı ve en ucuz model hangisi?"** diye sorar.

## 1. Model Katmanları ve Maliyet-Gecikme-Kalite Üçgeni

2027 itibarıyla LLM ekosistemi tek tip dev modellerden çıkıp net bir **katmanlı (tiered)** yapıya oturdu. Bir sistemde tek bir modele mahkûm olmak yerine, iş yükünü doğru katmana yönlendirmek artık temel mimari standarttır:

| Model Katmanı | Örnek Profil (2027) | Tipik TTFT Gecikmesi | Göreli Token Maliyeti | En Doğru Kullanım Alanı |
| :--- | :--- | :--- | :--- | :--- |
| **Frontier / Reasoning** | En üst düzey muhakeme modelleri | 1.5 – 8+ sn | `15x – 40x` | Karmaşık mimari analiz, zorlu kod üretimi, çok adımlı kararlar |
| **Hızlı / Mini Bulut** | Hafif ticari modeller (Mini / Flash) | 200 – 600 ms | `1x – 3x` | Sohbet, özetleme, standart RAG ve Ders 3'teki `@Tool` çağrıları |
| **Yerel SLM (On-Prem)** | 3B – 14B açık ağırlıklı (Qwen, Llama, Gemma) | 50 – 250 ms | Sabit GPU maliyeti | Sınıflandırma, PII maskeleme, yüksek hacimli extraction, KVKK/regülasyon |

> **Altın Kural:** Tüm trafiği en büyük modele yönlendirmek yerine **Model Routing (Kademeli Yönlendirme)** uygulayın. İsteklerin %80–85'i hızlı Mini modeller veya yerel SLM'lerle yüksek doğrulukla çözülebilir; Frontier modelleri yalnızca gerçekten derin muhakeme gerektiren veya düşük güven skoru dönen %15'lik zorlu dilim için saklayın.

## 2. Küçük Dil Modelleri (SLM) ve Local LLM Ne Zaman Kazanır?

2024'te 7–8 milyar parametreli küçük modeller oyuncak gibi görülüyordu. 2027'de ise damıtma (distillation), kaliteli sentetik veri ve 4-bit/8-bit kuantizasyon (quantization) teknikleri sayesinde tek bir orta seviye GPU'da **vLLM** veya **Ollama** üzerinde çalışan 8B–14B'lik bir SLM, dar kapsamlı kurumsal görevlerde dev modellere kafa tutabiliyor.

Yerel bir SLM'in bulut API'lerini kesin olarak yendiği üç senaryo vardır:
1. **Veri Egemenliği ve Yasal Uyum (KVKK / EU AI Act / Bankacılık & Sağlık):** Sağlık verisi, kimlik numarası veya ticari sır içeren metinlerin kurum ağından (VPC / On-Prem) dışarı çıkması yasaksa yerel SLM tek temiz yoldur.
2. **Yüksek ve Sürekli Hacim (QPS):** Günde milyonlarca kısa sınıflandırma veya PII maskeleme yapıyorsanız, token başına ödeme yapmak yerine sabit bir GPU sunucusu kiralamak maliyeti dramatik biçimde düşürür.
3. **Ultra Düşük Gecikme:** Genel internet çıkışını ve bulut rate-limit kuyruklarını aradan çıkardığınızda, aynı veri merkezindeki vLLM servisi milisaniyeler içinde yanıt verir.

Ancak kritik bir **FinOps gerçekçiliği** şart: Günde sadece 1.000 istek alan bir servis için 7/24 boşta yatan bir GPU makinesi tutmak, bulut API'sine göre çok daha pahalıdır. Yerel LLM yalnızca GPU kullanım oranınız (utilization) anlamlı bir eşiğe ulaştığında veya regülasyon zorunlu kıldığında ekonomik hale gelir.

## 3. Çoklu Model Yönlendirme ve Dayanıklılık Mimarisi

Üretimde tek bir modele veya tek bir sağlayıcıya bel bağlamak, tek veritabanı sunucusuyla yedeksiz çalışmaya benzer. Sağlayıcı `HTTP 429 (Rate Limit)` döndüğünde veya bölgesel kesinti yaşadığında sisteminizin ayakta kalması gerekir.

```text
                       [Spring Boot API İsteği]
                                  │
                                  ▼
                 ┌─────────────────────────────────┐
                 │    Smart Model Router (Java)    │
                 │  (PII Kontrolü + Karmaşıklık)   │
                 └──────┬─────────┬─────────┬──────┘
                        │         │         │
          PII / Basit   │  Standart         │ Derin Muhakeme
          Sınıflandırma │  Özet / Tool      │ / Düşük Güven
                        ▼         ▼         ▼
                ┌──────────┐ ┌──────────┐ ┌──────────────┐
                │ Local    │ │ Fast     │ │ Frontier     │
                │ SLM      │ │ Cloud    │ │ Reasoning    │
                │ (vLLM)   │ │ (Mini)   │ │ Model        │
                └──────────┘ └────┬─────┘ └──────┬───────┘
                                  │ 429 / Timeout │
                                  ▼               ▼
                      [Resilience4j Circuit Breaker Fallback]
```

> **Mühendis Notu:** Kullanıcıyla doğrudan etkileşen bir sohbette algılanan hızı belirleyen metrik toplam süre değil **TTFT (ilk token gecikmesi)**'dir; bu yüzden streaming (SSE) + Java 21–25 **Virtual Threads** kullanın. Arka planda gece çalışan fatura analizi gibi asenkron işlerde ise gecikme önemsizdir; sağlayıcıların %50 indirim sunan **Batch API**'lerini kullanarak maliyetinizi yarıya indirin.

## 4. Java 25 ve Spring AI ile Çoklu Model Router Uygulaması

Spring AI, aynı Spring Boot uygulaması içinde birden fazla `ChatClient` bean'ini (örneğin biri yerel Ollama/vLLM, diğeri hızlı bulut modeli, üçüncüsü Frontier model) yan yana yönetmenize olanak tanır. Aşağıda Java Pattern Matching ve **Resilience4j** ile korunmuş temiz bir yönlendirici servisi görüyoruz:

```java
package com.bible.ai.routing;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class SmartModelRouterService {

    private final ChatClient localSlmClient;
    private final ChatClient fastCloudClient;
    private final ChatClient frontierClient;

    public SmartModelRouterService(
            @Qualifier("localSlmChatClient") ChatClient localSlmClient,
            @Qualifier("fastCloudChatClient") ChatClient fastCloudClient,
            @Qualifier("frontierChatClient") ChatClient frontierClient) {
        this.localSlmClient = localSlmClient;
        this.fastCloudClient = fastCloudClient;
        this.frontierClient = frontierClient;
    }

    @CircuitBreaker(name = "cloudLlm", fallbackMethod = "fallbackToLocalSlm")
    public RoutedResponse execute(AiTaskRequest request) {
        ModelTier selectedTier = selectTier(request);
        ChatClient client = switch (selectedTier) {
            case LOCAL_SLM -> localSlmClient;
            case FAST_CLOUD -> fastCloudClient;
            case FRONTIER -> frontierClient;
        };

        String answer = client.prompt()
                .system(request.systemPrompt())
                .user(request.userInput())
                .call()
                .content();

        return new RoutedResponse(answer, selectedTier, false);
    }

    private ModelTier selectTier(AiTaskRequest request) {
        // 1. Kural: Hassas veri (KVKK/PII) kesinlikle kurum dışına çıkamaz
        if (request.containsSensitivePii()) {
            return ModelTier.LOCAL_SLM;
        }
        // 2. Kural: Görev profiline göre en ekonomik yeterli katmanı seç
        return switch (request.complexity()) {
            case CLASSIFICATION, EXTRACTION -> ModelTier.LOCAL_SLM;
            case SUMMARIZATION, STANDARD_QA -> ModelTier.FAST_CLOUD;
            case DEEP_REASONING -> ModelTier.FRONTIER;
        };
    }

    // Bulut sağlayıcı 429 veya timeout verirse servis çökmez; yerel SLM'e düşer
    @SuppressWarnings("unused")
    private RoutedResponse fallbackToLocalSlm(AiTaskRequest request, Throwable cause) {
        String degradedAnswer = localSlmClient.prompt()
                .system(request.systemPrompt())
                .user(request.userInput())
                .call()
                .content();
        return new RoutedResponse(degradedAnswer, ModelTier.LOCAL_SLM, true);
    }

    public enum TaskComplexity { CLASSIFICATION, EXTRACTION, SUMMARIZATION, STANDARD_QA, DEEP_REASONING }
    public enum ModelTier { LOCAL_SLM, FAST_CLOUD, FRONTIER }

    public record AiTaskRequest(
            String systemPrompt,
            String userInput,
            TaskComplexity complexity,
            boolean containsSensitivePii) {}

    public record RoutedResponse(String content, ModelTier usedTier, boolean fallbackTriggered) {}
}
```

Bu mimari sayesinde yalnızca maliyeti optimize etmekle kalmıyor, aynı zamanda **veri gizliliğini kod seviyesinde zorunlu kılıyor** ve bulut kesintilerinde kontrollü bozulma (graceful degradation) sağlıyorsunuz.

## Sık Yapılan Hatalar ve Tuzaklar

- **"Yerel LLM Bedava!" Yanılgısı:** API faturası sıfır görünür ama GPU sunucu kirası, elektrik, model güncelleme operasyonları ve yoğun trafikte VRAM dolduğunda oluşan kuyruk gecikmeleri göz ardı edilir. Toplam sahip olma maliyetini (TCO) mutlaka hesaplayın.
- **Gizli Düşünme Token'ları (Reasoning Tax):** Basit bir JSON dönüştürme işine Reasoning modeli verirseniz, model cevabı üretmeden önce arka planda 2.000 token "kendi kendine düşünüp" size 20 token cevap döner — ama siz 2.020 output token'ın parasını ve süresini ödersiniz.
- **Ölçmeden Model Küçültmek:** "Daha ucuz modele geçtik, 3 örnek denedim iyi çalıştı" diyerek canlıya çıkmak tehlikelidir. Her model değişikliği en az 50–100 gerçek vakalık otomatik bir değerlendirme (eval) setinden geçmelidir.
- **Timeout ve Retry Fırtınası:** Yavaşlayan bir LLM endpoint'ine agresif retry (ör. 5 kez hemen tekrar dene) koymak hem kullanıcıyı bekletir hem de 429 limitini daha hızlı patlatır. Retry yerine **Circuit Breaker + alternatif modele fallback** tercih edin.

## Özet ve Altın Kurallar

- **Doğru İşe Doğru Model:** Her görevi Frontier modele atmak mühendislik değil israftır; trafiği SLM, Mini ve Frontier katmanlarına akıllıca bölün.
- **Yerel SLM Stratejik Bir Silah:** KVKK/regülasyon gerektiren hassas verilerde ve yüksek QPS'li dar görevlerde yerel SLM'ler hem güvenlik hem maliyet şampiyonudur.
- **Dayanıklılık Şarttır:** LLM sağlayıcıları da çöker veya hız sınırına takılır; Resilience4j ile çoklu model/sağlayıcı fallback mekanizmasını baştan kurun.
- **Hız Algısını Yönetin:** Etkileşimli akışlarda TTFT ve streaming'e, arka plan işlerinde ise Batch API ve 1M token başına maliyete odaklanın.

## Pratik Görev

Testcontainers'ın `OllamaContainer` desteğini (veya yerel makinenizdeki Ollama'yı) kullanarak Spring Boot projenize 7B–8B parametreli bir yerel SLM bağlayın ve şu deneyi yapın:
1. Gerçekçi 30 adet Türkçe destek talebini 4 kategoriye (`FATURA`, `TEKNIK`, `IADE`, `GENEL`) ayıran bir test paketi hazırlayın.
2. Aynı 30 örneği hem yerel SLM ile hem de bir bulut Mini modeliyle çalıştırın.
3. İki modelin **doğruluk oranını (%)**, **P95 gecikmesini (ms)** ve aylık 500.000 istek varsayımıyla **tahmini aylık maliyetini** bir tabloda karşılaştırın. Ders 5'te ise model seçiminin ötesine geçip şu kritik soruyu yanıtlayacağız: *Bir modeli eğitmek (Fine-Tuning) mi, bağlam vermek (Prompting) mi, yoksa bilgi aratmak (RAG) mı?*

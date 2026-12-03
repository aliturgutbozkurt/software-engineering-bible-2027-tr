# Bölüm 22 — Ders 4: AI Sistemlerinde Eval (Değerlendirme) Mühendisliği ve Regresyon Testleri

Bir AI ekibinin en tehlikeli cümlesi şudur: *"Prompt'ta ufak bir değişiklik yaptım, üç beş soru denedim, harika cevap veriyor — canlıya alalım!"* Sektörde buna **Vibe-Driven Development (His Bazlı Geliştirme)** diyoruz. Salı günü prompt'a eklediğiniz *"Daha kısa ve samimi ol"* satırı, 3 manuel testte şahane görünür; Çarşamba sabahı ise Ders 1'deki RAG yanıtlarınızın kaynakçayı atladığını ve Ders 3'teki MCP `invoice_lookup` aracının artık hiç çağrılmadığını müşteri şikâyetlerinden öğrenirsiniz.

Klasik yazılımda `assertEquals(18500, total)` yeterlidir; kod deterministiktir. LLM tabanlı sistemler ise olasılıksaldır (stochastic): Aynı girdiye farklı cümlelerle doğru cevap verebilir veya küçük bir model sürüm güncellemesinde sessizce bozulabilir. İşte 2027'nin en kritik disiplinlerinden biri olan **Eval (Değerlendirme) Mühendisliği**, AI sistemleri için birim ve entegrasyon testlerinin karşılığıdır.

## Eval Piramidi: Neyi, Nasıl Ölçüyoruz?

Üretim kalitesinde bir AI sistemini tek bir "genel başarı puanı" ile ölçemezsiniz. Ders 1'deki RAG hattı, Ders 2'deki ajan döngüsü ve Ders 3'teki MCP araç çağrıları ayrı katmanlarda ölçülür:

| Eval Katmanı | Ölçülen Metrikler | Yöntem | Maliyet / Hız |
| :--- | :--- | :--- | :--- |
| **1. Deterministik Kontroller** | Geçerli JSON/`record`, kaynak ID varlığı, PII yokluğu, gecikme, token bütçesi | Saf Java assertion / Regex | Sıfır maliyet, milisaniye |
| **2. Retrieval Kalitesi** | Recall@K, MRR, NDCG, Context Relevance | Altın doküman ID karşılaştırması | Çok düşük |
| **3. Üretim (Generation)** | Faithfulness (Sadakat), Answer Relevance, Abstention (Bilmiyorum diyebilme) | LLM-as-a-Judge / Spring AI `Evaluator` | Orta (hakem LLM çağrısı) |
| **4. Ajan Yörüngesi (Trajectory)** | Doğru araç seçimi, geçerli parametreler, gereksiz adım oranı | Trace / Tool-call log analizi | Düşük–Orta |

İyi bir Eval mimarisi sadece CI/CD'de çalışıp bitmez; prodüksiyondaki OpenTelemetry trace'lerinden beslenen sürekli bir geri bildirim çarkı (flywheel) kurar:

```text
[PR / Prompt / Model Değişikliği]
               │
               ▼
   CI/CD Offline Eval Kapısı (Golden Dataset — JUnit 5)
   ├── Deterministik + Retrieval + LLM-as-a-Judge
   └── Eşik Geçildi mi? (Faithfulness >= 0.92, ToolAcc >= 0.95)
               │ Evet
               ▼
       [Prodüksiyon] ──▶ OpenTelemetry Trace + Kullanıcı Geri Bildirimi
               ▲                                      │
               └──── Yeni Hata Vakalarını Ekle ◀──────┘ (Online Sampling)
```

> **Altın Kural:** Deterministik kodla doğrulayabileceğiniz hiçbir şeyi LLM-as-a-Judge'a sormayın. Çıktının geçerli bir `record` olup olmadığını, doğru MCP aracının çağrılıp çağrılmadığını veya cevabın 300 kelimeyi aşıp aşmadığını düz Java koduyla test edin; pahalı hakem modelini yalnızca anlamsal yargı gerektiren işlere saklayın.

## Golden Dataset ve LLM-as-a-Judge Tasarımı

Her ciddi Eval sisteminin kalbi **Golden Dataset** (Altın Veri Seti) dosyasıdır. Başlangıç için 10.000 sentetik soruya ihtiyacınız yok; gerçek kullanıcı loglarından ve domain uzmanlarından toplanmış **60–150 keskin vaka** harikalar yaratır. Bu set mutlaka dört tipi içermelidir: (1) tipik sorular, (2) zorlu uç vakalar (hata kodları, karmaşık koşullar), (3) **cevaplanamaz sorular** (sistemin uydurmayıp *"bilmiyorum"* demesini test etmek için) ve (4) araç çağrısı gerektiren ajan senaryoları.

Anlamsal kaliteyi otomatik ölçmek için **LLM-as-a-Judge** (Hakem Model) desenini kullanırız. Ancak hakeme *"Bu cevaba 1 ile 10 arasında puan ver"* derseniz modeller istatistiksel olarak sürekli 7 veya 8 verip sizi yanıltır. Bunun yerine **ikili (PASS / FAIL)** karar ve **önce gerekçe (reasoning), sonra karar** (Chain-of-Thought) zorunluluğu getirin. Ayrıca değerlendirilen modelle hakem modelin farklı ailelerden veya hakemin daha güçlü bir model olması öz-kayırma (self-preference bias) riskini azaltır.

Spring AI ile kendi kalibre edilmiş `FaithfulnessJudge` (Halüsinasyon / Sadakat Hakemi) bileşenimizi yazalım:

```java
package com.bible.eval.judge;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class FaithfulnessJudge {

    private final ChatClient judgeClient;

    public FaithfulnessJudge(ChatClient.Builder judgeClientBuilder) {
        this.judgeClient = judgeClientBuilder
                .defaultSystem("""
                        Sen katı ve tarafsız bir AI kalite denetçisisin.
                        Sana verilen [ADAY YANIT] içindeki her olgusal iddianın [BAĞLAM] tarafından
                        doğrudan desteklenip desteklenmediğini kontrol et.
                        Önce adım adım gerekçeni yaz, ardından bağlamda karşılığı olmayan iddiaları listele.
                        Tek bir desteklenmeyen iddia bile varsa passed = false dön.
                        """)
                .build();
    }

    public JudgeVerdict evaluate(String context, String candidateAnswer) {
        return judgeClient.prompt()
                .user("""
                        [BAĞLAM]
                        %s

                        [ADAY YANIT]
                        %s
                        """.formatted(context, candidateAnswer))
                .call()
                .entity(JudgeVerdict.class);
    }

    public record JudgeVerdict(
            String reasoning,
            boolean passed,
            List<String> unsupportedClaims
    ) {}
}
```

## JUnit 5 ve CI/CD ile Otomatik AI Regresyon Kapısı

AI regresyon testleri tek bir örneğin geçip kalmasına değil, **istatistiksel eşiklere (aggregate thresholds)** bakmalıdır. Bir PR açıldığında — ister sistem prompt'u değişsin, ister Ders 1'deki chunk boyutu güncellensin, ister yeni bir LLM sürümüne geçilsin — CI/CD hattınız `@Tag("ai-eval")` ile işaretli regresyon paketini çalıştırır.

Java 25'in Virtual Threads yeteneği burada da zamandan büyük tasarruf sağlar: 100 vakalık Golden Dataset'i tek tek çalıştırmak 5 dakika sürerken, kontrollü paralellikle 20 saniyede tamamlayabilirsiniz:

```java
package com.bible.eval;

import com.bible.eval.judge.FaithfulnessJudge;
import com.bible.rag.query.ProductionRagService;
import org.junit.jupiter.api.Tag;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.List;
import java.util.UUID;
import java.util.concurrent.Executors;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Tag("ai-eval")
class RagRegressionEvalTest {

    @Autowired ProductionRagService ragService;
    @Autowired FaithfulnessJudge faithfulnessJudge;
    @Autowired GoldenDatasetLoader datasetLoader;

    @Test
    void shouldMeetProductionFaithfulnessAndLatencyThresholds() throws Exception {
        List<EvalCase> cases = datasetLoader.load("datasets/rag-golden-v2.json");
        UUID testTenant = UUID.fromString("00000000-0000-0000-0000-000000000001");

        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            var futures = cases.stream()
                    .map(c -> executor.submit(() -> runCase(testTenant, c)))
                    .toList();

            long passedCount = 0;
            for (var f : futures) {
                if (f.get()) passedCount++;
            }

            double passRate = (double) passedCount / cases.size();
            assertThat(passRate)
                    .as("Faithfulness regresyon eşiği aşılamadı! (%d/%d)", passedCount, cases.size())
                    .isGreaterThanOrEqualTo(0.92);
        }
    }

    private boolean runCase(UUID tenantId, EvalCase evalCase) {
        var response = ragService.ask(tenantId, evalCase.question());
        var verdict = faithfulnessJudge.evaluate(evalCase.expectedContext(), response.answer());
        return verdict.passed();
    }

    public record EvalCase(String id, String question, String expectedContext, String expectedTool) {}
}
```

> **Mühendis Notu:** 2027'de **EU AI Act** ve kurumsal denetim çerçeveleri, yüksek etkili AI sistemlerinde sistematik doğruluk, sağlamlık ve sürüm bazlı test kanıtı talep eder. CI/CD'de her release için üretilen Eval JSON raporlarını sürüm etiketiyle arşivlemek, hem teknik borcu önler hem de denetimlerde hayat kurtarır.

## Sık Yapılan Hatalar ve Tuzaklar

- **Veri Sızıntısı (Dataset Contamination):** Golden Dataset'teki zor soruları iyileştirme niyetiyle sistem prompt'una few-shot örnek olarak kopyalamak. Test skorunuz %99'a fırlar ama prodüksiyonda gerçek performansı hiç artmamıştır — model sadece cevap anahtarını ezberlemiştir.
- **Hakemi Kalibre Etmemek:** LLM-as-a-Judge çıktısına körü körüne güvenmek. Hakem modelin verdiği 30–50 kararı mutlaka insan domain uzmanının etiketleriyle karşılaştırın (uyum oranı en az %85–90 olmalı); aksi hâlde hatalı bir teraziyle ağırlık ölçersiniz.
- **"Bilmiyorum" Testini (Abstention) Unutmak:** Veri tabanında cevabı olmayan sorulara modelin uydurma yanıt vermemesini test setine koymamak. En yıkıcı halüsinasyonlar bu kategoriden çıkar.
- **Maliyet ve Gecikme Regresyonunu Görmezden Gelmek:** Prompt'u 2 sayfa uzatıp doğruluğu %1.5 artırmak ama p95 gecikmesini 4 saniyeye, aylık token faturasını 3 katına çıkarmak. Eval raporunuz mutlaka **Kalite + Gecikme + Token Maliyeti** üçlüsünü birlikte göstermelidir.

## Özet ve Altın Kurallar

- **Hislerle değil, verilerle geliştirin:** Prompt, chunking stratejisi, embedding modeli veya MCP araç şeması değişikliği tıpkı kod değişikliği gibi otomatik Eval kapısından geçmelidir.
- **Önce deterministik, sonra hakem model:** Yapısal doğrulamaları ve araç seçimlerini Java koduyla; sadakat ve anlamsal kaliteyi ikili (PASS/FAIL) kalibre edilmiş LLM-as-a-Judge ile ölçün.
- **Golden Dataset yaşayan bir varlıktır:** Prodüksiyonda yakalanan her yeni hata vakasını ve kullanıcı şikâyetini anonimleştirip regresyon setine ekleyin.
- **Kalite tek başına yetmez:** Her Eval koşusunda doğruluk metriklerinin yanında p95 gecikme ve ortalama token maliyetini de takip edin.

## Pratik Görev

Projenizde kendi otomatik AI regresyon kapınızı kurun:

1. İçinde 10 standart RAG sorusu, 5 bilgi tabanında **cevabı olmayan** soru ve 5 adet MCP araç çağrısı gerektiren vaka bulunan 20 maddelik bir `rag-golden-v1.json` dosyası hazırlayın.
2. Spring AI ve JUnit 5 (`@Tag("ai-eval")`) ile Virtual Threads üzerinde paralel koşan bir test sınıfı yazın: deterministik kontrolleri (boş olmayan kaynakça, beklenen araç adı) ve `FaithfulnessJudge` skorunu hesaplayın.
3. Sistem prompt'unuzdaki "Sadece verilen bağlama dayan" kuralını kasıtlı olarak silip testi tekrar çalıştırın ve CI kapısının regresyonu yakalayıp build'i kırmızıya düşürdüğünü doğrulayın. Son derste ise sistemimizi kasıtlı saldırılardan koruyacak **AI Güvenliği: Prompt Injection, Jailbreak, Guardrails ve Halüsinasyon Azaltma** konusuna dalacağız.

# Bölüm 22 — Ders 2: Otonom AI Ajanları: Planlama, Hafıza, Döngüler ve Çoklu Ajan Desenleri

Geçen yıl bir fintech ekibi, müşteri destek biletlerini otonom çözen ilk AI ajanını Cuma akşamı canlıya aldı. Cumartesi sabahı 06:00'da alarm çaldı: Ajan, legacy ERP servisinden dönen bozuk bir HTTP 400 hatasını *"Hmm, parametre formatını yanlış verdim galiba, bir daha deneyeyim"* diye yorumlamış, bütün gece boyunca **4.800 kez aynı aracı çağırarak** hem API bütçesinden 420 dolar yakmış hem de ERP'nin rate-limit'ini kilitlemişti.

Ders 1'de kurduğumuz üretim kalitesinde RAG hattı, tek seferlik soru sorup doğrulanmış kaynakla yanıt dönen disiplinli bir kütüphaneciydi. **Otonom AI Ajanı** ise kendisine verilen hedefe ulaşmak için hangi araca ne zaman başvuracağına, gelen çıktıyı nasıl yorumlayacağına ve bir sonraki adımın ne olacağına çalışma zamanında (runtime) kendisi karar veren bir saha mühendisidir. Bu esneklik büyüleyicidir; ancak mühendislik sınırları (guardrails, bütçe, hafıza ve durum yönetimi) olmadan canlıya çıkarsa en pahalı `while(true)` döngünüz hâline gelir.

## Ajan Döngüsü ve Planlama (ReAct ve Plan-and-Execute)

Bir ajan özünde bir **LLM + Araçlar (Tools) + Hafıza + Kontrol Döngüsü** bileşimidir. En yaygın çalışma modeli **ReAct (Reason + Act)** döngüsüdür: Model önce düşünür (Reason), bir araç çağırır (Act), aracın çıktısını okur (Observe) ve hedefe ulaşana — veya güvenlik sınırına çarpana — kadar döngüyü sürdürür.

```text
Kullanıcı Hedefi ──▶ [Planlama / Akıl Yürütme (LLM)] ◀──────────────────┐
                              │                                         │
              ┌───────────────┴────────────────┐                        │
              ▼                                ▼                        │
     [Araç Çağrısı Gerekli]            [Hedef Tamamlandı]               │
              │                                │                        │
              ▼                                ▼                        │
   [Bütçe & Adım Kontrolü]             [Yapısal Yanıt]                  │
   (maxSteps, maxTokens, HITL)                                          │
              │                                                         │
              ▼                                                         │
     [Araç Çalıştır (@Tool)] ──▶ [Gözlem (Observe) + Hafıza Güncelle] ──┘
```

Karmaşık görevlerde salt ReAct bazen yolunu kaybeder. Bu noktada iki üst düzey planlama deseni devreye girer:
- **Plan-and-Execute:** Ajan önce 4–5 adımlık açık bir kontrol listesi (plan) çıkarır, adımları sırayla yürütür; beklenmedik bir hata oluşursa yalnızca kalan planı revize eder.
- **Reflection (Öz-Eleştiri):** Üretilen ara çıktıyı (örneğin bir SQL sorgusunu veya müşteri yanıtını) ikinci bir eleştirmen çağrısıyla denetleyip gerekirse tek turda iyileştirir.

> **Altın Kural:** Deterministik bir iş akışı (if/else, state machine veya sabit pipeline) ile çözülebilen bir problemi asla otonom ajana devretmeyin. Otonomi bedava bir süper güç değil; öngörülemezlik ve maliyet bütçesidir.

Modern Java 25'in `sealed interface` ve pattern matching gücüyle ajan adımlarını tip güvenli biçimde modelleyebilir, Spring AI'ın `@Tool` anotasyonuyla kontrollü bir ajan döngüsü kurabiliriz:

```java
package com.bible.agent.core;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;

@Component
public class SupportTools {

    @Tool(description = "Sipariş numarasına göre güncel kargo ve ödeme durumunu getirir.")
    public OrderStatus getOrderStatus(
            @ToolParam(description = "ORD- ile başlayan sipariş kodu") String orderId) {
        return new OrderStatus(orderId, "DELAYED", new BigDecimal("1450.00"));
    }

    @Tool(description = "1000 TL altındaki gecikmiş siparişler için otomatik kısmi iade başlatır.")
    public RefundResult initiateRefund(
            @ToolParam(description = "Sipariş kodu") String orderId,
            @ToolParam(description = "İade tutarı (TL)") BigDecimal amount,
            @ToolParam(description = "Tekrar çağrıları önleyen benzersiz anahtar") String idempotencyKey) {
        if (amount.compareTo(new BigDecimal("1000.00")) > 0) {
            return new RefundResult("PENDING_HUMAN_APPROVAL", "Tutar limiti aşıyor; yönetici onayı gerekli.");
        }
        return new RefundResult("APPROVED", "İade kuyruğa alındı: " + idempotencyKey);
    }

    public record OrderStatus(String orderId, String status, BigDecimal totalAmount) {}
    public record RefundResult(String state, String message) {}
}
```

## Ajan Hafızası: Kısa, Uzun ve Epizodik Bellek

Hafızası olmayan bir ajan, her mesajda dünyaya yeni gözlerini açan bir balık gibidir. Üretim kalitesinde ajan sistemleri hafızayı üç katmanda yönetir:

1. **Çalışma Hafızası (Short-Term / Working Memory):** O anki oturumdaki mesajlar ve araç çıktılarıdır. Context penceresini şişirmemek için kayan pencere (sliding window) veya eski turları özetleyen `ChatMemory` stratejisi kullanılır.
2. **Uzun Süreli Anlamsal Hafıza (Long-Term Semantic Memory):** Kullanıcının tercihleri, şirket politikaları ve geçmiş gerçeklerdir. Ders 1'de kurduğumuz PostgreSQL + `pgvector` altyapısı burada doğrudan ajanın uzun süreli hafızası olarak görev yapar.
3. **Epizodik Hafıza (Episodic Memory):** Ajanın geçmişte başarıyla çözdüğü vakaların özetidir (*"Geçen ay X bankası POS hatasında Y sırasıyla çözüm üretilmişti"*). Benzer bir sorun geldiğinde bu tecrübe few-shot örnek olarak bağlama eklenir.

Şimdi adım limiti (step budget) ve zaman aşımı kontrolüne sahip, `sealed interface` ile sonucu açıkça tiplendiren üretim servisimize bakalım:

```java
package com.bible.agent.core;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.stereotype.Service;

import java.util.UUID;

@Service
public class BoundedSupportAgent {

    private final ChatClient chatClient;
    private final SupportTools supportTools;

    public BoundedSupportAgent(ChatClient.Builder builder,
                               ChatMemory chatMemory,
                               SupportTools supportTools) {
        this.supportTools = supportTools;
        this.chatClient = builder
                .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
                .defaultSystem("""
                        Sen kıdemli bir müşteri operasyon ajanısın.
                        Araçlardan dönen PENDING_HUMAN_APPROVAL durumunu asla aşmaya çalışma;
                        kullanıcıya işlemin onay kuyruğuna alındığını bildir.
                        """)
                .build();
    }

    public AgentOutcome handle(UUID conversationId, String goal) {
        String response = chatClient.prompt()
                .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId.toString()))
                .tools(supportTools)
                .user(goal)
                .call()
                .content();

        if (response != null && response.contains("PENDING_HUMAN_APPROVAL")) {
            return new AgentOutcome.NeedsApproval(conversationId, response);
        }
        return new AgentOutcome.Completed(response);
    }

    public sealed interface AgentOutcome {
        record Completed(String message) implements AgentOutcome {}
        record NeedsApproval(UUID conversationId, String reason) implements AgentOutcome {}
        record BudgetExceeded(int stepsUsed) implements AgentOutcome {}
    }
}
```

## Çoklu Ajan (Multi-Agent) Desenleri

Tek bir "Tanrı Ajan" (God Agent) yapıp ona 40 farklı araç ve 8 sayfa sistem prompt'u verdiğinizde modelin dikkati dağılır, araçları karıştırmaya başlar ve hata oranı tavan yapar. Tıpkı yazılım mimarisinde mikroservis/modüler monolit sınırları çizdiğimiz gibi, karmaşık AI iş yüklerini de **dar sorumluluklu uzman ajanlara** böleriz.

| Çoklu Ajan Deseni | Mimari Akış | Ne Zaman Kullanılır? | Temel Risk |
| :--- | :--- | :--- | :--- |
| **Supervisor (Orkestratör)** | Merkez ajan görevi parçalayıp uzmanlara dağıtır, sonuçları birleştirir | Paralel araştırma + sentez (fatura + teknik destek) | Supervisor'ın darboğaz ve tek hata noktası olması |
| **Sequential Pipeline** | Ajan A → Ajan B → Ajan C (sabit zincir) | Kod üretimi → güvenlik taraması → PR özeti | İlk aşamadaki hatanın zincir boyunca büyümesi |
| **Handoff (Devir)** | Ajan konuşmayı doğrudan başka uzman ajana devreder | Triyaj masası (satış → teknik → iade uzmanı) | Ajanlar arası ping-pong (sonsuz devir) döngüsü |
| **Evaluator-Optimizer** | Üretici ajan yazar, denetçi ajan puanlar ve geri gönderir | Regülasyona tabi içerik, karmaşık SQL/kod üretimi | Maksimum tur sınırı yoksa maliyet patlaması |

Java 21–25'in Virtual Threads yeteneği burada müthiş bir avantaj sağlar: Supervisor ajan, birbirinden bağımsız iki uzman ajanı (örneğin Ders 1'deki RAG bilgi ajanı ile sipariş takip ajanını) paralel çalıştırıp toplam gecikmeyi yarıya indirebilir:

```java
try (var executor = java.util.concurrent.Executors.newVirtualThreadPerTaskExecutor()) {
    var policyFuture = executor.submit(() -> policyRagAgent.checkEligibility(orderId));
    var orderFuture = executor.submit(() -> orderOpsAgent.fetchTimeline(orderId));

    String combinedBrief = synthesizerAgent.composeReply(policyFuture.get(), orderFuture.get());
}
```

> **Mühendis Notu:** Para transferi, veritabanı kaydı silme, dış API'ye yazma veya müşteriye e-posta gönderme gibi **geri döndürülemez (side-effect)** aksiyonlarda mutlaka **Human-in-the-Loop (HITL)** kapısı koyun. Ajan taslağı hazırlasın, insan tek tıkla onaylasın.

## Gerçek Hayatta Ne Zaman Patlar?

- **Hata Kartopu (Compounding Error):** Tek bir adımda %90 doğrulukla çalışan bir ajan kulağa harika gelir. Ama görev 10 ardışık adımdan oluşuyorsa başarı ihtimaliniz $0.9^{10} \approx \%34.8$'e düşer. Zinciri kısa tutun, kritik adımları deterministik kodla sabitleyin.
- **Sonsuz Döngü ve FinOps Felaketi:** Her ajan çalıştırmasında mutlaka üç sert sınır tanımlayın: `maxIterations` (ör. 6 adım), `maxTotalTokens` (ör. 15.000 token) ve `wallClockTimeout` (ör. 30 saniye). Bu sınırlar aşıldığında Resilience4j devre kesicisi gibi akışı durdurup güvenli fallback dönün.
- **Idempotency ve Checkpoint Eksikliği:** Ajan 5 adımlık sürecin 4. adımında Kubernetes pod yeniden başlamasına yakalanırsa ne olur? Ara durumu (checkpoint) veritabanında saklamaz ve araçlarınıza `idempotencyKey` geçirmezseniz, ajan en baştan başlayıp müşteriye ikinci kez fatura kesebilir.
- **Kötü Yazılmış Araç Açıklamaları:** LLM, Java metodunuzun gövdesini değil yalnızca `@Tool(description = ...)` ve parametre açıklamalarını okur. Belirsiz açıklamalar, ajanın sürekli yanlış tarih formatı veya eksik ID ile aracı çağırıp kendi kendini kilitlemesine yol açar.

## Özet ve Altın Kurallar

- **Önce basit iş akışı, sonra ajan:** Sadece yolun çalışma zamanında belirlendiği, belirsizliği yüksek görevlerde otonom ajan kullanın.
- **Her döngü sınırlı olmalıdır:** Maksimum adım, maksimum token bütçesi, zaman aşımı ve idempotency anahtarı olmayan hiçbir ajan prodüksiyona çıkmamalıdır.
- **Uzmanlaştır ve böl:** 40 araçlı tek bir ajan yerine, 4–5 araçlı odaklanmış uzman ajanları Supervisor veya Pipeline desenleriyle orkestre edin.
- **Hafızayı katmanla:** Oturum bağlamını `ChatMemory` ile, kurumsal bilgiyi Ders 1'deki `pgvector` ile, geçmiş başarıları epizodik kayıtlarla yönetin.

## Pratik Görev

Spring Boot ve Spring AI kullanarak kendi kontrollü **Supervisor + İki Uzman Ajan** akışınızı geliştirin:

1. Ders 1'de oluşturduğunuz RAG servisini `PolicyRagTool`, sipariş bilgilerini dönen servisi ise `OrderLookupTool` olarak tanımlayın.
2. Her ajan çağrısında adım sayısını ve harcanan token miktarını **Micrometer** metrikleriyle (`agent.steps.count`, `agent.tokens.total`) kaydeden bir sarmalayıcı (wrapper) yazın.
3. 1.000 TL üzeri iade taleplerinde döngüyü durdurup `NeedsApproval` dönen bir HITL kuralı ekleyin ve 5 adımı aşan yapay bir hata senaryosunda `BudgetExceeded` sonucunun temiz biçimde döndüğünü JUnit testiyle doğrulayın. Bir sonraki derste bu araçları her uygulamada sıfırdan yazmak yerine **MCP (Model Context Protocol)** ile nasıl standartlaştıracağımızı inceleyeceğiz.

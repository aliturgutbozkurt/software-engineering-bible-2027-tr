# Bölüm 20 — Ders 3: AI Regülasyonları (EU AI Act) ve Algoritmik Şeffaflık

Bir fintech ekibi, kredi başvurularını hızlandırmak için hafta sonu harika bir LLM + RAG ajan sistemi kuruyor. Pazartesi günü sistem canlıya alınıyor ve başvuru onay süresi 3 günden 4 saniyeye düşüyor. Herkes kutlama yaparken perşembe sabahı bir müşteri başvurusunun neden reddedildiğini soruyor. Destek ekibi kredi servisine, kredi servisi AI mühendisine soruyor. AI mühendisi loglara bakıp omuz silkiyor: *"Vallahi model temperature 0.2'de 'REJECT' demiş, neden dediğini biz de tam bilmiyoruz."*

2023'te bu diyalog komik bir Slack esprisi olabilirdi. **2027 yılında ise bu cümle, yıllık global cironuzun %7'sine veya 35 milyon Euro'ya varan bir EU AI Act cezasının başlangıç cümlesidir.**

Artık yapay zekâ sadece "cool bir demo" değil; kredi kararları veren, CV eleyen, sağlık triyajı yapan ve MCP (Model Context Protocol) üzerinden gerçek sistemlerde aksiyon alan otonom bir aktör. Avrupa Birliği'nin **EU AI Act** düzenlemesi 2025'te yasaklı sistemleri, 2026 Ağustos'ta ise yüksek riskli (High-Risk) sistemleri tam yürürlüğe soktu. Yani 2027'de hepimiz aktif denetim çağındayız. Gelin, hukuki metni paniğe kapılmadan temiz bir Java & Spring AI mimarisine çevirelim.

---

## EU AI Act 2027: Dört Risk Katmanı ve Mühendisin Kırmızı Çizgileri

EU AI Act teknolojiyi değil, **kullanım bağlamındaki riski** regüle eder. Aynı LLM modeli bir oyun NPC'sine diyalog yazarken "düşük riskli", bir adayın iş başvurusunu elerken "yüksek riskli" olur. Bir Staff Engineer olarak ürün toplantısında özellik dinlerken kafanızda şu 4 katmanlı radar sürekli dönmelidir:

| Risk Katmanı | EU AI Act Kapsamı & Örnekler | 2027 Mühendislik Yükümlülüğü |
|---|---|---|
| **Kabul Edilemez (Yasaklı)** | Sosyal skorlama, işyerinde/okulda duygu tanıma, bilinçaltı manipülasyon, izinsiz yüz tarama | **KODUNU BİLE YAZMA.** Doğrudan yasak; cironun %7'sine kadar ceza. |
| **Yüksek Riskli (High-Risk)** | Kredi/sigorta skorlama, İK/CV eleme, sağlık triyajı, adalet, kritik altyapı yönetimi | Zorunlu **Human-in-the-Loop (HITL)**, risk yönetimi, veri yönetişimi, tam karar izlenebilirliği, uyumluluk değerlendirmesi. |
| **Sınırlı Riskli (Şeffaflık)** | Müşteri destek chatbot'ları, sesli asistanlar, AI üretimi metin/görsel/video (deepfake) | **Art. 50 Bildirim Zorunluluğu:** Kullanıcıya yapay zekâ ile etkileşime geçtiğini açıkça bildir; sentetik içeriği işaretle (watermark/metadata). |
| **Minimal Riskli** | Spam filtreleri, kod tamamlama (IDE), oyun içi AI, basit öneri sistemleri | Ek yasal zorunluluk yok; gönüllü etik ilkeler ve temel güvenlik yeterli. |

> **Altın Kural:** Eğer yapay zekâ sisteminiz bir insanın **parasına, işine, sağlığına, eğitimine veya özgürlüğüne** doğrudan etki eden bir karar veriyorsa, o sistem High-Risk sınıfındadır. Otonom olarak "son sözü" söyleyemez; araya mutlaka denetlenebilir bir insan onayı ve açıklanabilirlik katmanı girmelidir.

---

## Algoritmik Şeffaflık ve Açıklanabilirlik (XAI): "Kara Kutu" Devri Bitti

Algoritmik şeffaflık iki temel soruyu yanıtlar:
1. **Dış Şeffaflık (Kullanıcıya Karşı):** Kullanıcı şu an bir insanla mı yoksa AI ile mi konuşuyor? Hakkında verilen kararın ana gerekçeleri neler ve bu karara nasıl itiraz edebilir?
2. **İç Şeffaflık (Denetçiye Karşı):** 6 ay önce verilen o kararda hangi model versiyonu, hangi sistem prompt'u, hangi RAG belgeleri ve hangi MCP araç çıktıları kullanıldı?

Ders 2'de kurduğumuz değiştirilemez (append-only) audit log mimarisi, burada **AI Decision Provenance (Karar Soykütüğü)** olarak karşımıza çıkar:

```text
[Kullanıcı İsteği]
        │
        ▼
[1. PII Redaction & Guardrail]  ──► Ders 1: Gereksiz PII'ı LLM'e hiç gönderme!
        │
        ▼
[2. Spring AI ChatClient + RAG/MCP]
        │  (Structured Output: Karar + Gerekçe + Güven Skoru + Kaynaklar)
        ▼
[3. Risk & Politika Kapısı]
        ├──► Düşük Risk / Yüksek Güven ──► Yanıt + "AI Üretimi" Metadata (Art. 50)
        └──► Yüksek Risk (Kredi/Sağlık) ──► [Human-in-the-Loop Onay Kuyruğu]
                                                    │
                                                    ▼
[4. Immutable AI Decision Audit Log] ◄── Model ID + Prompt Hash + Kaynak ID'leri + İnsan Onayı
```

---

## Spring AI ile Uyumlu Mimari: Guardrails, Şeffaflık ve Human-in-the-Loop

Modern Spring Boot 3.4+/4.0 ve **Spring AI** ile bu kuralları tek tek her controller'a kopyala-yapıştır yapmak yerine, merkezi bir `CallAdvisor` (interceptor) ve tip güvenli **Structured Output** (`record` + `sealed interface`) ile mimariye gömebilirsiniz.

Önce yüksek riskli bir değerlendirme için LLM'den sadece "EVET/HAYIR" değil, **gerekçeli, kaynaklı ve açıklanabilir** bir karar nesnesi isteyelim:

```java
package com.bible.privacy.ai;

import java.time.Instant;
import java.util.List;
import java.util.UUID;

// LLM'den zorunlu olarak dönmesini istediğimiz açıklanabilir karar şeması (Structured Output)
public record ExplainableAiAssessment(
    String recommendedAction,      // Örn: "APPROVE", "MANUAL_REVIEW", "DECLINE"
    double confidenceScore,        // 0.0 - 1.0
    List<String> keyFactors,       // Kararı etkileyen insan tarafından okunabilir nedenler
    List<String> citedPolicyIds,   // RAG ile çekilen kaynak belgelerin ID'leri
    String modelVersion,           // Örn: "gemini-2.5-pro" veya "claude-4-sonnet"
    boolean aiGenerated            // EU AI Act Art. 50 şeffaflık bayrağı
) {}

// High-Risk kararda son sözü insanın söylemesini garanti eden tip güvenli sonuç
public sealed interface DecisionOutcome permits DecisionOutcome.AutoApproved, DecisionOutcome.PendingHumanReview {
    UUID decisionId();
    ExplainableAiAssessment assessment();

    record AutoApproved(UUID decisionId, ExplainableAiAssessment assessment, Instant approvedAt)
        implements DecisionOutcome {}

    record PendingHumanReview(UUID decisionId, ExplainableAiAssessment assessment, String assignedQueue)
        implements DecisionOutcome {}
}
```

Şimdi tüm LLM çağrılarından önce ve sonra çalışan, hem prompt/model soykütüğünü (provenance) kaydeden hem de PII sızıntısını önleyen bir Spring AI `CallAdvisor` yazalım:

```java
package com.bible.privacy.ai;

import org.springframework.ai.chat.client.ChatClientRequest;
import org.springframework.ai.chat.client.ChatClientResponse;
import org.springframework.ai.chat.client.advisor.api.CallAdvisor;
import org.springframework.ai.chat.client.advisor.api.CallAdvisorChain;
import org.springframework.stereotype.Component;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.time.Instant;
import java.util.HexFormat;

@Component
public class EuAiActTransparencyAdvisor implements CallAdvisor {

    private final AiAuditRepository aiAuditRepository;

    public EuAiActTransparencyAdvisor(AiAuditRepository aiAuditRepository) {
        this.aiAuditRepository = aiAuditRepository;
    }

    @Override
    public String getName() {
        return "EuAiActTransparencyAdvisor";
    }

    @Override
    public int getOrder() {
        return 10; // PII maskeleme advisor'ından hemen sonra çalışır
    }

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
        String promptHash = sha256(request.prompt().getContents());
        Instant startedAt = Instant.now();

        ChatClientResponse response = chain.nextCall(request);

        String modelId = response.chatResponse() != null
            ? response.chatResponse().getMetadata().getModel()
            : "unknown";

        // Ders 2'deki gibi ham PII yerine prompt hash'i ve model metadata'sını kaydet
        aiAuditRepository.recordDecisionTrace(new AiDecisionTrace(
            modelId,
            promptHash,
            startedAt,
            Instant.now(),
            true // EU AI Act Art. 50: AI-generated disclosure enforced
        ));

        return response;
    }

    private String sha256(String text) {
        try {
            byte[] digest = MessageDigest.getInstance("SHA-256")
                .digest(text.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(digest);
        } catch (Exception e) {
            throw new IllegalStateException("Hash hesaplanamadı", e);
        }
    }
}
```

Son olarak, iş servisi yüksek riskli bir kararda `DECLINE` veya düşük güven skoru geldiğinde kararı **asla otomatik uygulamadığını** kod seviyesinde garanti altına alır:

```java
public DecisionOutcome evaluateApplication(UUID applicationId, SanitizedApplicationDto app) {
    ExplainableAiAssessment assessment = chatClient.prompt()
        .advisors(transparencyAdvisor)
        .system("Kararını yalnızca verilen politika maddelerine dayandır ve keyFactors listesini açıkça yaz.")
        .user(u -> u.text("Başvuru özeti: {summary}").param("summary", app.toMinimalSummary()))
        .call()
        .entity(ExplainableAiAssessment.class);

    UUID decisionId = UUID.randomUUID();

    // High-Risk kuralı: Red kararları veya <0.92 güven skorları MUTLAKA insan onayına düşer
    if (!"APPROVE".equals(assessment.recommendedAction()) || assessment.confidenceScore() < 0.92) {
        humanReviewQueue.enqueue(decisionId, applicationId, assessment);
        return new DecisionOutcome.PendingHumanReview(decisionId, assessment, "UNDERWRITING_TEAM");
    }

    return new DecisionOutcome.AutoApproved(decisionId, assessment, Instant.now());
}
```

> **Mühendis Notu:** Yapay zekâ ajanınız MCP (Model Context Protocol) üzerinden araç (tool) çağırıyorsa, `read-only` araçlar ile `state-mutating` (ödeme yap, hesap kapat, e-posta gönder) araçları kesinlikle ayırın. Durum değiştiren her MCP aracı için açık bir **Human-in-the-Loop onay token'ı** istemek, hem EU AI Act uyumu hem de prompt injection saldırılarına karşı en güçlü sigortanızdır.

---

## Gerçek Hayatta Ne Zaman Patlar? (Sık Yapılan Hatalar ve Tuzaklar)

1. **Sahte İnsan Onayı (Rubber-Stamping):** Arayüzde insan operatöre günde 800 tane AI kararı düşüyor ve operatör hepsine bakmadan "Onayla"ya basıyorsa, bu EU AI Act nezdinde **Human-in-the-Loop sayılmaz**! Arayüz, AI'ın gerekçelerini (`keyFactors`), kaynak belgelerini ve belirsizlik noktalarını açıkça göstermeli; operatörün gerçekten karar verebilecek zamanı ve reddetme yetkisi olmalıdır.
2. **Ham PII'ı Üçüncü Parti LLM API'lerine Göndermek:** Ders 1'de veritabanında AES-256 ile özenle şifrelediğiniz hasta notlarını veya T.C. kimlik numaralarını, prompt içine koyup ABD merkezli bir LLM API'sine gönderirseniz aynı anda hem KVKK yurt dışı veri aktarımı hem de GDPR ihlali yapmış olursunuz. Çözüm: LLM çağrısından önce PII tokenizasyonu/maskeleme veya AB/Türkiye bölgesinde barındırılan Zero-Data-Retention (ZDR) endpoint'leri kullanmak.
3. **Chatbot'u İnsan Gibi Pazarlamak:** Müşteri destek botuna "Selin - Müşteri Temsilcisi" adı ve insan fotoğrafı koyup yapay zekâ olduğunu gizlemek, EU AI Act Madde 50'nin doğrudan ihlalidir. Sohbetin ilk mesajında ve API yanıt header'larında (`X-AI-Generated: true`) şeffaf bildirim zorunludur.
4. **Proxy Değişkenlerle Gizli Önyargı (Bias):** "Modelimize cinsiyet veya etnik köken vermedik, önyargısız!" demek klasik bir yanılgıdır. Posta kodu, mezun olunan okul veya cihaz modeli gibi değişkenler, korunan sınıfların **vekil (proxy)** göstergesi olabilir. High-Risk modellerde periyodik **Fairness / Disparate Impact** testleri CI/CD hattının parçası olmalıdır.

---

## Özet ve Altın Kurallar

- **Riski kodlamadan önce sınıflandır:** Özelliğin EU AI Act'te Yasaklı, Yüksek Riskli, Sınırlı Riskli veya Minimal Riskli kategorilerden hangisine girdiğini tasarım dokümanına (RFC) yaz.
- **Kara kutu yerine açıklanabilir şema iste:** LLM'den sadece karar değil; gerekçe (`keyFactors`), kaynak referansı ve güven skoru içeren yapılandırılmış çıktı (`record`) al.
- **Yüksek riskte son söz insanındır:** Olumsuz veya düşük güvenli kararları `PendingHumanReview` akışına yönlendir; MCP ile durum değiştiren ajan aksiyonlarına onay kapısı koy.
- **AI şeffaflığını merkezi hâle getir:** Spring AI `CallAdvisor` ile her çağrının model versiyonunu, prompt özetini ve AI-üretimi bildirimini otomatik denetim izine işle.

---

## Pratik Görev

Spring Boot + Spring AI kullanarak küçük bir **AI Şeffaflık & Koruma Katmanı** tasarlayın:

1. `EuAiActTransparencyAdvisor` sınıfının önüne `order = 5` ile çalışan bir `PiiSanitizingAdvisor` ekleyin; prompt içindeki e-posta ve 11 haneli T.C. kimlik numarası desenlerini LLM'e gitmeden önce `[EMAIL_REDACTED]` ve `[TCKN_REDACTED]` şeklinde temizlesin.
2. Tüm AI yanıtlarını dönen REST controller'a otomatik olarak `X-AI-Generated: true` ve `X-AI-Model-Version` HTTP header'larını ekleyen bir `ResponseBodyAdvice` yazın.
3. Bir birim testinde, reddedilen bir başvurunun asla `AutoApproved` dönmediğini ve `humanReviewQueue` servisine gerekçeleriyle (`keyFactors`) birlikte düştüğünü doğrulayın.

Bir sonraki derste, hukuktan ve algoritmalardan doğrudan kullanıcı arayüzünün vicdanına geçiyoruz: **Yazılım Etiği: Karanlık Tasarımlara (Dark Patterns) Hayır Demek**.

# Bölüm 30 — Ders 2: Kendi Kendini İyileştiren Sistemler ve Otonom Operasyonlar (AIOps)

Saat gece 03:17. Eski günlerde bu saat, PagerDuty'nin insanın ruhunu bedeninden ayıran alarm sesiyle uyanmak, uykulu gözlerle 14 farklı Grafana panosuna bakmak, Slack'te "Bunu kim deploy etti?" diye söylenmek ve sonunda HikariCP bağlantı havuzu şişen servisi yeniden başlatıp tekrar yatağa dönmek demekti. 2027'de ise sabah 08:30'da kahveni yudumlarken Slack'te şu özeti okuyorsun:

> *"03:17'de `checkout-service` p99 gecikmesi 420 ms'den 3.8 saniyeye fırladı. AIOps ajanı, OpenTelemetry izlerinden `v4.12.0` sürümündeki yeni sorgunun bağlantı havuzunu tükettiğini tespit etti. Canary trafiği 38 saniyede `v4.11.9` sürümüne geri alındı. Müşteri etkisi: %0.02. İncelemen için Jira kaydı ve kök neden raporu hazır."*

Kulağa bilimkurgu gibi mi geliyor? Aslında hiç değil. Ders 1'de gördüğümüz **Deterministik Sandviç** mimarisini iş mantığından alıp operasyon (SRE ve Platform Engineering) katmanına uyguladığınızda, karşınıza tam olarak **Kendi Kendini İyileştiren Sistemler (Self-Healing Systems)** ve modern **AIOps** çıkar.

## Alarm Yorgunluğundan Kapalı Döngü (Closed-Loop) Operasyonlara

Geleneksel izleme sistemleri (monitoring) size sadece "Ev yanıyor!" diye bağırır. Gözlemlenebilirlik (observability — OpenTelemetry ile birleştirilmiş log, metrik ve trace'ler) size "Mutfaktaki tost makinesi yanıyor!" der. 2027'nin AIOps yaklaşımı ise bir adım ileri gider: Yangını teşhis eder, mutfağın sigortasını kapatır, itfaiyeye (size) haber verir ve sabah okumanız için raporu masanıza bırakır.

Bu mekanizma, kontrol teorisindeki kapalı döngü (closed-loop) prensibinin modern bir uyarlamasıdır:

```text
  [ Production: Spring Boot Servisleri + Kubernetes + PostgreSQL ]
                                │
             OpenTelemetry (Metrics + Logs + Traces)
                                │
                                ▼
┌────────────────────────────────────────────────────────────────┐
│ 1. ALGILAMA (Deterministik)                                    │
│    Micrometer / PromQL eşikleri & istatistiksel anomali tespiti│
└───────────────────────────────┬────────────────────────────────┘
                                │ Olay Paketi (IncidentSnapshot)
                                ▼
┌────────────────────────────────────────────────────────────────┐
│ 2. TEŞHİS (Olasılıksal - Spring AI + MCP)                      │
│    Logları, son deploy diff'ini ve trace'leri korele eder.     │
│    Yapısal öneri (DiagnosticProposal) üretir.                  │
└───────────────────────────────┬────────────────────────────────┘
                                │ Önerilen Runbook + Güven Skoru
                                ▼
┌────────────────────────────────────────────────────────────────┐
│ 3. DOĞRULAMA & İYİLEŞTİRME (Deterministik Guardrail)           │
│    • İzinli aksiyon mu? (Allowlist)                            │
│    • Cooldown süresi doldu mu? (Thrashing koruması)            │
│    • Etki yarıçapı (Blast Radius) sınır içinde mi?             │
└───────────────┬───────────────────────────────┬────────────────┘
                │ Güvenli & Yüksek Skor         │ Riskli / Düşük Skor
                ▼                               ▼
   [ Otomatik Runbook İcrası ]         [ İnsan Onayı (Slack/Pager) ]
   (Canary Rollback / Scale Out)       (Tek Tıkla Onay veya Red)
```

Buradaki kritik ayrım şudur: Yapay zekâ ajanı *teşhis koyar* ve *korelasyon yapar* — çünkü 50.000 satır logu, son 3 Git commit'ini ve 12 mikroservisin OpenTelemetry trace'ini 4 saniyede çapraz okumak tam olarak LLM'lerin süper gücüdür. Ama aksiyonu tetikleyen kapı bekçisi (guardrail) her zaman katı, deterministik Java kodudur.

## Otonom Operasyonlarda Güven Seviyeleri (L0 – L4)

Hiçbir aklı başında Staff Engineer, pazartesi sabahı tüm üretim kümesinin anahtarını bir yapay zekâ ajanına teslim etmez. 2027'de Platform Engineering ekipleri otonomluğu tıpkı otonom sürüşteki gibi kademeli olarak açar:

| Seviye | Adı | AI'ın Rolü | İnsanın Rolü | Örnek Aksiyon |
| :--- | :--- | :--- | :--- | :--- |
| **L0** | Manuel | Yok | Tespit, teşhis ve müdahale | Gece 03:00'te SSH ile log bakmak |
| **L1** | Gözlemci Copilot | Log/trace özetler, kök neden önerir | Karar verir ve uygular | Slack'te "Muhtemelen DB kilidi" özeti |
| **L2** | Onaylı Aksiyon | Runbook'u hazırlar, buton sunar | Tek tıkla onaylar | "Canary'yi geri alayım mı? [Evet/Hayır]" |
| **L3** | Sınırlı Otonomi | Geri alınabilir aksiyonları uygular | Sabah raporu inceler | Canary rollback, pod scale-out, cache temizleme |
| **L4** | Tam Kapalı Döngü | Kendi kendini optimize eder ve doğrular | Sadece politika ve SLO tanımlar | Otomatik trafik kaydırma + kapasite ayarı |

> **Altın Kural:** Otonom bir sistemin yapabileceği en tehlikeli şey, bozuk bir sistemi ışık hızında daha da bozmaktır. Otomasyon yetkisi her zaman küçük etki yarıçaplı (blast radius), idempotent ve geri alınabilir (reversible) aksiyonlarla başlamalıdır.

## Spring Boot, Micrometer ve Spring AI ile Otonom İyileştirme Motoru

Gelin, bir anomali tetiklendiğinde Spring AI ile kök neden analizi yapan, ardından deterministik bir politika ve **cooldown (soğuma)** kilidiyle güvenli aksiyonu seçen bir Java 25 & Spring Boot bileşeni yazalım.

```java
package com.bible.aiops.remediation;

import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.time.Instant;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

public record IncidentSnapshot(
        String serviceName,
        String activeVersion,
        double errorRatePercent,
        long p99LatencyMs,
        String topErrorStackTrace
) {}

public enum ProposedAction {
    ROLLBACK_CANARY, SCALE_OUT_REPLICAS, CLEAR_LOCAL_CACHE, RESTART_DATABASE, ESCALATE_HUMAN
}

public record DiagnosticProposal(
        String rootCause,
        ProposedAction action,
        double confidence,
        String postMortemDraft
) {}

public sealed interface RemediationOutcome {
    record ExecutedAutomatically(String service, ProposedAction action) implements RemediationOutcome {}
    record EscalatedToOnCall(String service, String reason, DiagnosticProposal proposal) implements RemediationOutcome {}
    record SuppressedByCooldown(String service, Instant nextAllowedAt) implements RemediationOutcome {}
}

@Service
public class AutonomousRemediationEngine {

    // Sadece geri alınabilir ve güvenli aksiyonlar L3 otonomiye açıktır
    private static final Set<ProposedAction> SAFE_AUTONOMOUS_ACTIONS = Set.of(
            ProposedAction.ROLLBACK_CANARY,
            ProposedAction.SCALE_OUT_REPLICAS,
            ProposedAction.CLEAR_LOCAL_CACHE
    );
    private static final Duration COOLDOWN_WINDOW = Duration.ofMinutes(15);
    private static final double MIN_AUTO_CONFIDENCE = 0.90;

    private final ChatClient chatClient;
    private final RunbookExecutor runbookExecutor;
    private final MeterRegistry meterRegistry;
    private final Map<String, Instant> lastActionByService = new ConcurrentHashMap<>();

    public AutonomousRemediationEngine(
            ChatClient.Builder chatClientBuilder,
            RunbookExecutor runbookExecutor,
            MeterRegistry meterRegistry) {
        this.chatClient = chatClientBuilder.build();
        this.runbookExecutor = runbookExecutor;
        this.meterRegistry = meterRegistry;
    }

    public RemediationOutcome handleIncident(IncidentSnapshot snapshot) {
        // 1. Thrashing koruması: Aynı servise 15 dakika içinde ikinci kez dokunma
        Instant lastRun = lastActionByService.get(snapshot.serviceName());
        if (lastRun != null && Instant.now().isBefore(lastRun.plus(COOLDOWN_WINDOW))) {
            return new RemediationOutcome.SuppressedByCooldown(
                    snapshot.serviceName(), lastRun.plus(COOLDOWN_WINDOW));
        }

        // 2. Olasılıksal Teşhis: OpenTelemetry & hata verisini analiz et
        DiagnosticProposal proposal = chatClient.prompt()
                .system("""
                        Sen kıdemli bir SRE teşhis ajanısın. Verilen metrik ve hata izine göre
                        kök nedeni belirle ve en güvenli iyileştirme aksiyonunu öner.
                        Emin değilsen confidence değerini düşük tut.
                        """)
                .user(snapshot.toString())
                .call()
                .entity(DiagnosticProposal.class);

        // 3. Deterministik Guardrail: Güvenli liste ve güven skoru kontrolü
        if (proposal == null
                || proposal.confidence() < MIN_AUTO_CONFIDENCE
                || !SAFE_AUTONOMOUS_ACTIONS.contains(proposal.action())) {
            meterRegistry.counter("aiops.remediation.escalated", "service", snapshot.serviceName()).increment();
            return new RemediationOutcome.EscalatedToOnCall(
                    snapshot.serviceName(), "POLICY_OR_CONFIDENCE_GUARD", proposal);
        }

        // 4. İdempotent, test edilmiş runbook'u çalıştır ve kayda geçir
        runbookExecutor.execute(snapshot.serviceName(), proposal.action());
        lastActionByService.put(snapshot.serviceName(), Instant.now());
        meterRegistry.counter("aiops.remediation.auto",
                "service", snapshot.serviceName(),
                "action", proposal.action().name()).increment();

        return new RemediationOutcome.ExecutedAutomatically(snapshot.serviceName(), proposal.action());
    }
}
```

Gördüğünüz gibi, AI ajanı ne kadar "bence veritabanını yeniden başlatalım (`RESTART_DATABASE`)" diye heveslenirse heveslensin, `SAFE_AUTONOMOUS_ACTIONS` duvarını aşamaz; istek anında nöbetçi mühendise (on-call) düşer. Üstelik `MeterRegistry` sayesinde otonom sistemin kendisini de izliyoruz — çünkü otomasyonu izlemiyorsanız, sadece daha karmaşık bir kör nokta yaratmışsınız demektir.

> **Mühendis Notu:** AIOps ajanına asla serbest shell komutu (`bash`, `kubectl delete`) veya ham SQL çalıştırma yetkisi verme. Ajan yalnızca MCP (Model Context Protocol) veya REST üzerinden önceden kodlanmış, test edilmiş ve parametreli deterministik runbook'ları tetikleyebilmelidir.

## Gerçek Hayatta Ne Zaman Patlar?

Otonom operasyonlara geçen ekiplerin en çok başını yakan dört gerçek dünya senaryosu vardır:

- **İyileştirme Salınımı (Remediation Thrashing):** Bir servis bellek sızıntısı yüzünden şişer, AIOps onu yeniden başlatır, 3 dakika sonra tekrar şişer, sistem tekrar başlatır. Cooldown penceresi ve maksimum deneme limiti yoksa, kendi kendinize DDoS yaparsınız.
- **Yara Bandı Kültürü (Maskelenen Kök Nedenler):** Her gece saat 02:00'de çöken bir servisi otomatik yeniden başlatıp "uptime %99.99!" diye kutlama yapmak mühendislik değil, halının altına çöp süpürmektir. Her otomatik müdahale, sabah incelenmek üzere otomatik bir teknik borç bileti açmalıdır.
- **Kör Telemetri (Çöp Girdi → Çöp Teşhis):** Mikroservisleriniz arasında OpenTelemetry `traceId` akmıyorsa, loglarınız yapılandırılmış (structured JSON) değilse, en pahalı LLM bile karanlıkta yazı tura atar. Önce gözlemlenebilirliği düzeltin, sonra AIOps ekleyin.
- **FinOps Kâbusu (Kontrolsüz Ölçeklendirme):** Kötü niyetli bir bot trafiğini gerçek yük sanıp 5 pod'u 250 pod'a çıkaran bir otonom ajan, sistemi ayakta tutar ama sabah CFO'nun kapınızı çalmasına sebep olur. Her scale-out kuralında mutlaka üst sınır (hard cap) ve bütçe alarmı bulunmalıdır.

## Özet ve Altın Kurallar

- **Gözlemlenebilirlik önce gelir:** Temiz OpenTelemetry verisi (metrik, log, trace korelasyonu) olmadan AIOps sadece pahalı bir tahmin makinesidir.
- **Kademeli güven inşa et:** L1 (özetleme) ve L2 (insan onaylı buton) ile başla; yalnızca veriyle kanıtlanmış, geri alınabilir aksiyonları L3 otonomiye taşı.
- **Salınımı ve bütçeyi kilitle:** Her otonom aksiyonun bir cooldown penceresi, üst limit (cap) sınırı ve acil durdurma şalteri (kill switch) olmalıdır.
- **Otonomi, kök neden çözümünün yerine geçmez:** Kendi kendini iyileştiren sistem sana gece uykunu geri verir; sabah ise o hatayı kalıcı olarak düzeltmen için zaman kazandırır.

## Pratik Görev

Yukarıdaki `AutonomousRemediationEngine` tasarımını bir adım ileri taşı:
1. Tek bir instance'ta çalışan `ConcurrentHashMap` tabanlı cooldown mekanizmasını, çoklu replica ortamında çalışacak şekilde **Redis** (veya PostgreSQL advisory lock) destekli dağıtık bir cooldown servisine dönüştür.
2. Aynı servis için son 1 saat içinde 2'den fazla otomatik aksiyon tetiklendiyse, 3. seferde otomatik iyileştirmeyi durdurup (`CIRCUIT_OPEN_ESCALATE`) doğrudan nöbetçi mühendise yüksek öncelikli uyarı gönderen deterministik kuralı yaz.
3. Bu senaryoyu Testcontainers ile gerçek bir Redis konteyneri ayağa kaldırarak entegrasyon testiyle doğrula.

Bir sonraki derste, 2027'nin en çok gürültü koparan üç cephesine — Kuantum hesaplama, Biyolojik hesaplama ve Uzamsal Bilişim dünyasına — mühendis gözlüğüyle bakıp neyin gerçek, neyin pazarlama köpüğü (hype) olduğunu ayıklayacağız.

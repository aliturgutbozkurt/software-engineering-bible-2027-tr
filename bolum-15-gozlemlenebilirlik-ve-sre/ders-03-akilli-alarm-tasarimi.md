# Bölüm 15 — Ders 3: Akıllı Alarm (Alerting) Tasarımı: Pager Yorgunluğunu Bitirmek

Bir nöbet (on-call) haftası düşün: Cuma akşamı 23:40'ta "CPU %82'ye çıktı" diye telefonun çalıyor; bakıyorsun, gece batch işi çalışmış, 2 dakika sonra inmiş. Cumartesi sabah 04:15'te "Pod yeniden başladı" alarmı; Kubernetes zaten yenisini ayağa kaldırmış. Pazar günü 38 tane daha "uyarı" geliyor. Pazartesi sabahı gerçekten ödeme veritabanı kilitlendiğinde, nöbetçi mühendis gelen 39. bildirimi refleksle *"Yine yalancı alarmdır"* diyerek susturuyor.

Bu senaryonun literatürdeki adı **Pager Yorgunluğu (Alert Fatigue)**, gerçek hayattaki sonucu ise hem tükenmiş (burnout) mühendisler hem de gözden kaçan büyük kesintilerdir. Ders 2'de tanımladığımız SLO ve Hata Bütçesi kavramlarının asıl parladığı yer tam olarak burasıdır: Gece 03:00'te bir insanı uykusundan uyandıracak alarm, sadece gerçekten **müşteri acı çekiyorsa ve insan müdahalesi gerekiyorsa** çalmalıdır.

## Belirti Odaklı (Symptom) vs. Sebep Odaklı (Cause) Alarm

Geleneksel izleme sistemleri **sebep odaklıdır**: CPU yüksek, disk %80 dolu, GC süresi uzadı, bir pod çöktü. Oysa modern bulut-yerel (cloud-native) bir sistemde bu olayların çoğu kendi kendini iyileştirir (self-healing). Kubernetes çöken pod'u 3 saniyede değiştirir, autoscaler CPU artınca yeni replika açar.

Akıllı alarm tasarımı ise **belirti odaklıdır (symptom-based)**: *"Müşteriler ödeme yapamıyor!"* veya *"İsteklerin %5'i 5xx dönüyor!"* Sebep metriklerini silmiyoruz; onları **dashboard'lara** koyuyoruz. Alarm belirtiden çalar, mühendis kök nedeni bulmak için sebep dashboard'larına (ve Ders 1'deki trace/loglara) bakar.

> **Altın Kural:** Bir alarm çaldığında nöbetçi mühendisin yapabileceği somut bir aksiyon yoksa (yani sadece "hmm ilginç" deyip kapatıyorsa), o bir **alarm değil, gürültüdür**. Acil aksiyon gerektirmeyen her şeyi telefon çağrısından (Page) çıkarıp mesai içi bilete (Ticket/Slack) düşür.

## Multi-Window, Multi-Burn-Rate (MWMBR) Matematiği

"Peki hata oranı tam olarak kaç olunca telefon çalsın?" sorusunun 2027'deki altın cevabı **Burn Rate (Yanma Hızı)** alarmlarıdır. Burn rate, Ders 2'deki 30 günlük hata bütçeni normalden kaç kat hızlı tükettiğini gösterir:

* **Burn Rate = 1:** Hata bütçeni tam 30 günde bitirecek hızdasın.
* **Burn Rate = 14.4:** Hata bütçenin **%2'sini sadece 1 saatte** yakıyorsun! Bu hızla gidersen 30 günlük bütçen 2 günde kül olur — **derhal insan uyandır!**

Ancak tek bir zaman penceresine bakmak yetmez. 1 saatlik pencerede alarm çalıp sorun 10 dakika içinde kendi kendine çözüldüğünde, alarm 50 dakika daha çalmaya devam etmesin diye **kısa pencere + uzun pencere (Multi-Window)** kuralı kullanılır: Hem son 1 saatte hem de son 5 dakikada yanma hızı 14.4'ün üzerindeyse alarm ateşlenir. Sorun düzeldiği an kısa pencere (5dk) düşer ve alarm hemen kapanır!

| Aciliyet Düzeyi | Burn Rate | Uzun / Kısa Pencere | Tüketilen Bütçe | Yönlendirme Kanalı |
| :--- | :--- | :--- | :--- | :--- |
| **Kritik (Hızlı Yanma)** | **14.4x** | 1 saat / 5 dakika | %2 (1 saatte) | **PAGE** (Telefon / PagerDuty — 7/24) |
| **Yüksek (Orta Yanma)** | **6x** | 6 saat / 30 dakika | %5 (6 saatte) | **PAGE** (Telefon / PagerDuty — 7/24) |
| **Orta (Yavaş Sızıntı)** | **3x** | 24 saat / 2 saat | %10 (1 günde) | **TICKET** (Jira / Slack — Mesai içi) |
| **Düşük (Trend)** | **1x** | 3 gün / 6 saat | %10 (3 günde) | **TICKET** (Haftalık bakım listesi) |

Bunu Prometheus/Alertmanager kuralına döktüğümüzde ne kadar temiz göründüğüne bakalım (SLO = %99.9, yani izin verilen hata oranı `0.001`):

```yaml
groups:
  - name: payment-slo-alerts
    rules:
      - alert: PaymentHighErrorBudgetBurn
        expr: |
          (
            job:payment_http_errors:ratio_rate1h > (14.4 * 0.001)
            and
            job:payment_http_errors:ratio_rate5m > (14.4 * 0.001)
          )
        labels:
          severity: page
          service: payment-service
        annotations:
          summary: "Ödeme servisi hata bütçesini 14.4x hızla yakıyor!"
          runbook_url: "https://runbooks.internal/payment-high-burn-rate"
```

## 2027'de Akıllı Alarm Yönlendirme ve Spring Boot ile Ön-Teşhis (Alert Enrichment)

2027'de kıdemli platform ekipleri ham Alertmanager JSON'ını doğrudan nöbetçinin yüzüne fırlatmaz. Arada **Alert Enrichment (Zenginleştirme) & Agentic Triage** katmanı bulunur:

```text
[Prometheus / OTel] --(Burn Rate > 14.4x)--> [Alertmanager: Gruplama & Susturma]
                                                        |
                                                        v (Webhook)
                                         [Spring Boot Triage Servisi]
                                          1. Runbook & Son Deploy Bilgisini Çek
                                          2. Hatalı Trace ID'leri & Sağlık Durumunu Ekle
                                          3. Gerekirse Güvenli Auto-Remediation Dene
                                                        |
                           +----------------------------+----------------------------+
                           v                                                         v
              [severity == PAGE]                                        [severity == TICKET]
       PagerDuty / Opsgenie (Zengin Özet)                           Slack / Jira (Mesai İçi)
```

Alertmanager'dan gelen webhook'u yakalayan, son hatalı `traceId` ve runbook bilgisini ekleyip yönlendiren modern bir Spring Boot 3.4+/4.0 (Java 21–25) bileşeni şöyle görünür:

```java
package com.bible.sre.alerting;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.time.Instant;
import java.util.List;
import java.util.Map;

@RestController
@RequestMapping("/internal/alerts")
public class AlertTriageController {

    private static final Logger log = LoggerFactory.getLogger(AlertTriageController.class);
    private final DiagnosticLookupService diagnostics;
    private final NotificationRouter router;

    public AlertTriageController(DiagnosticLookupService diagnostics, NotificationRouter router) {
        this.diagnostics = diagnostics;
        this.router = router;
    }

    public record AlertPayload(String status, List<AlertItem> alerts) {}
    public record AlertItem(String status, Map<String, String> labels, Map<String, String> annotations, Instant startsAt) {
        public String severity() { return labels.getOrDefault("severity", "ticket"); }
        public String service()  { return labels.getOrDefault("service", "unknown"); }
        public String runbook()  { return annotations.getOrDefault("runbook_url", "EKSİK_RUNBOOK!"); }
    }

    public record EnrichedAlert(AlertItem original, String lastDeployCommit, List<String> sampleErrorTraceIds) {}

    @PostMapping("/webhook")
    public ResponseEntity<Void> handleAlertmanagerWebhook(@RequestBody AlertPayload payload) {
        for (var alert : payload.alerts()) {
            if (!"firing".equalsIgnoreCase(alert.status())) {
                continue; // Resolved bildirimlerini ayrı kanala logla, insanı uyandırma
            }

            // Nöbetçi uyanmadan önce en son deploy commit'i ve örnek hatalı trace'leri hazırla
            var commit = diagnostics.fetchLatestDeployCommit(alert.service());
            var traceIds = diagnostics.findRecentErrorTraces(alert.service(), 3);
            var enriched = new EnrichedAlert(alert, commit, traceIds);

            switch (alert.severity()) {
                case "page" -> {
                    log.warn("KRİTİK ALARM YÖNLENDİRİLİYOR: service={}, runbook={}", alert.service(), alert.runbook());
                    router.pageOnCallEngineer(enriched);
                }
                case "ticket" -> router.createBacklogTicket(enriched);
                default -> log.info("Bilgilendirme alarmı arşivlendi: {}", alert.service());
            }
        }
        return ResponseEntity.accepted().build();
    }
}
```

> **Mühendis Notu (Runbook + Agentic Triage):** 2027'de her `page` seviyesindeki alarmın `annotations.runbook_url` alanı zorunludur — CI pipeline'ı runbook bağlantısı olmayan yeni alarm PR'larını reddetmelidir! Ayrıca birçok ekip bu webhook'u salt-okunur (read-only) bir **MCP / AI Triage Ajanına** bağlar; ajan nöbetçi daha laptop kapağını açmadan son 15 dakikanın diff'ini, hatalı trace'leri ve olası kök nedeni Slack'e özet olarak bırakır.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Çift Bildirim ve Alarm Fırtınası (Alert Storm):** Bir veritabanı düğümü düştüğünde ona bağlı 18 mikroservis aynı anda 18 ayrı telefon çağrısı üretir. Çözüm: Alertmanager'da `group_by: ['cluster', 'alertname']` ile gruplama ve **Inhibition Rules** (üst seviye `DatabaseDown` alarmı aktifken alt seviye servis hatalarını bastırma) kullanmak.
2. **Flapping (Bir Yanıp Bir Sönen) Alarmlar:** Eşik değer etrafında gidip gelen bir metrik 1 saat içinde 12 kez açılıp kapanır. Çoklu pencere (MWMBR) ve Prometheus `for:` süresi kullanarak anlık dalgalanmaları filtrele.
3. **"Resolved" Bildirimiyle Gece Tekrar Uyandırmak:** Alarm çalıp 3 dakika sonra kendi kendine düzeldiğinde telefonun ikinci kez çalması uykuyu tamamen böler. `resolved` bildirimleri sadece sessiz kanala (Slack/log) düşmelidir.
4. **Düşük Trafikte Yanlış Pozitifler:** Gece 04:00'te servise dakikada sadece 2 istek geliyorsa, tek bir ağ takılması hata oranını anında %50'ye fırlatır! Burn-rate kurallarına mutlaka minimum trafik eşiği (`and sum(rate(...[5m])) > 1`) ekle.

## Özet ve Altın Kurallar

* **Sadece aksiyon alınabilir belirtiler için insan uyandır:** CPU/bellek gibi sebep metrikleri dashboard içindir; telefon yalnızca kullanıcı acı çekiyorsa çalar.
* **Multi-Window, Multi-Burn-Rate (MWMBR) kullan:** Hızlı yanma (14.4x) telefonu çaldırır, yavaş sızıntı (1x–3x) mesai içi bilet açar; kısa pencere ise sorun bitince alarmı anında susturur.
* **Runbook'suz kritik alarm yasaktır:** Gece 03:00'te uyanan mühendise ne yapacağını adım adım anlatan bir rehber ve hazır `traceId` bağlamı sun.
* **Pager hijyenini ölç:** Her hafta nöbet devrinde (on-call handoff) çalan alarmları gözden geçir; aksiyon alınmamış her alarmı ya sil ya da iyileştir.

## Pratik Görev

Ekibinin (veya Ders 1–2'deki örnek projenin) alarm sağlığını test et:

1. Ödeme servisi için `%99.9` SLO bazlı iki Prometheus kuralı yaz: biri `14.4x` (1h/5m — `severity: page`), diğeri `3x` (24h/2h — `severity: ticket`). Düşük trafik korumasını (`min request rate`) eklemeyi unutma.
2. Yukarıdaki `AlertTriageController` sınıfına **deduplication (tekilleştirme)** ekle: aynı servis ve aynı alarm adı 15 dakika içinde tekrar gelirse ikinci kez `pageOnCallEngineer` çağrılmasın.
3. Kendi servislerinden birini seç ve şu soruyu dürüstçe cevapla: *"Bu serviste son 1 ayda çalan alarmların yüzde kaçında gerçekten koda veya altyapıya müdahale ettik?"* Oran %80'in altındaysa, bir sonraki sprintte ilk işin gürültülü alarmları temizlemek olsun. Bir sonraki derste o kritik alarm gerçekten çaldığında kaosa düşmeden **Olay Yönetimi (Incident Management) ve Suçlayıcı Olmayan Postmortem** sürecini nasıl yöneteceğimizi inceleyeceğiz!

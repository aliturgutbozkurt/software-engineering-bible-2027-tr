# Bölüm 29 — Ders 4: Tükenmişlikten (Burnout) Korunma ve Sürdürülebilir Çalışma Temposu

Bir üretim sunucusunun CPU kullanımı haftalarca %98'de çalışıyorsa ne yaparsınız? "Hadi biraz daha dayan koçum, cuma günü bakacağız" demezsiniz; hemen auto-scaling açar, rate limit koyar ve darboğazı bulursunuz. Çünkü bilirsiniz ki %98'de çalışan sistem bir sonraki küçük trafik dalgasında tamamen çöker. Peki iş kendi beynimize gelince neden aylarca %100 yükte çalışıp "tatile çıkınca geçer" diye kendimizi kandırıyoruz?

Ders 1'de kariyer haritasını, Ders 2'de mülakatları, Ders 3'te ise açık kaynak ve teknik yazarlığı konuştuk. Hepsi yüksek kaldıraçlı hedefler; ancak sürdürülebilir bir temponuz yoksa bu yarış 100 metrelik depar değil, 30 yıllık bir maratondur. Üstelik 2027'de tükenmişliğin yüzü değişti. Eskiden mühendisler "çok kod yazmaktan" yorulurdu; bugün ise **AI kaynaklı hız yorgunluğu (hyper-velocity fatigue)** yaşıyoruz. Aynı anda üç farklı Agentic Coding oturumunu yönetmek, günde 12 tane AI üretimi PR incelemek, Slack bildirimleri arasında zıplamak ve her hafta çıkan yeni model/framework haberleriyle FOMO'ya kapılmak, insan beyninin bağlam değiştirme (context switching) kapasitesini sessizce eritiyor.

Bu derste, tükenmişliği bir "zayıflık" olarak değil, **yanlış kapasite planlaması ve eksik backpressure (geri basınç) problemi** olarak ele alacağız.

## Tükenmişlik Sadece "Çok Çalışmak" Değildir

Haftada 60 saat çalışıp kendini harika hisseden mühendisler olduğu gibi, haftada 38 saat çalışıp sabah bilgisayarın kapağını açmak istemeyen mühendisler de vardır. Çünkü tükenmişliği tetikleyen asıl yakıt saat sayısı değil, **kontrolsüz yük + anlamsızlık + bitmeyen belirsizlik** üçgenidir.

Erken uyarı sisteminizi (observability) kendiniz için de kurmalısınız. Aşağıdaki tablo, üretimdeki metrikler gibi kendi zihinsel sağlığınızda takip etmeniz gereken dört erken sinyali özetler:

| Erken Sinyal (Metrik) | Günlük Hayattaki Belirtisi | Kök Neden (Genellikle) | Mühendislik Müdahalesi |
| :--- | :--- | :--- | :--- |
| **İnceleme Yorgunluğu** | AI veya takım PR'larına bakmadan "LGTM" basma isteği | Sınırsız WIP (aynı anda çok iş) ve devasa PR'lar | Günlük inceleme kotası + küçük PR + otomatik kalite kapıları |
| **Alaycılık (Cynicism)** | Her yeni ürün fikrine "zaten patlar" refleksi | Karar süreçlerinden kopukluk, anlamsız iş hissi | Kapsamı netleştirme, ürün etkisini görünür kılma |
| **Bilişsel Sis** | Basit bir SQL sorgusuna 20 dakika boş boş bakmak | Sürekli bildirim ve derin odak (deep work) eksikliği | Takvimde günde 2–3 saat dokunulmaz odak blokları |
| **Gece 03:00 Paranoyası** | Nöbet (on-call) yokken bile telefon titreyince irkilmek | Gürültülü alarmlar (alert fatigue) ve kırılgan üretim | Alarm bütçesi, otomatik iyileşme ve sessiz saat kuralları |

## Dağıtık Sistem Yasaları İnsan Beyni İçin de Geçerlidir

Bir JVM servisini ayakta tutmak için kullandığımız **Bulkhead (bölmeleme)**, **Rate Limiting** ve **Circuit Breaker** desenleri, aslında sürdürülebilir bir mühendislik kariyerinin de mimarisidir:

```text
  [ Gelen İstekler: Slack, AI PR'ları, Toplantılar, On-Call, Yan Projeler ]
                                    │
                                    ▼
              ┌──────────────────────────────────────────┐
              │   RATE LIMITER (Kişisel WIP Sınırı: 2)   │ ──► Fazlası kuyruğa / "Hayır"
              └──────────────────────────────────────────┘
                                    │
                  ┌─────────────────┴─────────────────┐
                  ▼                                   ▼
   ┌───────────────────────────┐       ┌───────────────────────────┐
   │  BULKHEAD 1: Derin Odak   │       │  BULKHEAD 2: İletişim &   │
   │  (09:30-12:00 Bildirim    │       │  PR Review / Toplantılar  │
   │   Kapalı, Mimari & Kod)   │       │  (13:30-16:30 Toplu İş)   │
   └───────────────────────────┘       └───────────────────────────┘
                                    │
                                    ▼
              ┌──────────────────────────────────────────┐
              │  CIRCUIT BREAKER (Akşam & Hafta Sonu)    │ ──► Tam Bağlantı Kesimi
              └──────────────────────────────────────────┘
```

> **Altın Kural:** AI ajanları 7/24 yorulmadan PR üretebilir; siz üretemezsiniz. Takımınızda **çalışan iş sınırı (WIP limit)** ve net inceleme SLA'sı yoksa, yapay zekânın hızı takımı hızlandırmaz — kıdemli mühendisleri insan darboğazına çevirip yakar.

## Takım Tükenmişliğini Kodla Önlemek: On-Call Alarm Gürültüsüne Karşı Kalkan

Tükenmişliğin en büyük kurumsal katillerinden biri, uykuyu bölen ama aslında acil olmayan gürültülü alarmlardır (alert fatigue). "Daha az stres yap" demek çözüm değildir; çözümü mimariye gömmektir.

Örneğin OpenTelemetry/Micrometer metriklerinden gelen olayları değerlendiren bir Spring Boot 3.4+/4.0 servisinde, gece yarısı sadece gerçekten kullanıcıyı etkileyen `CRITICAL` olayları nöbetçi mühendise (PagerDuty/Opsgenie) gönderip, kendini toparlayabilecek geçici hataları sessiz saatlerde sabah özetine (digest) yönlendiren basit bir **Alarm Yönlendirme Kalkanı** yazabilirsiniz:

```java
package com.bible.career.sustainability;

import io.github.resilience4j.ratelimiter.annotation.RateLimiter;
import org.springframework.stereotype.Service;

import java.time.Clock;
import java.time.LocalTime;

public record AlertEvent(String serviceName, Severity severity, String fingerprint, String summary) {
    public enum Severity { INFO, WARNING, CRITICAL }
}

public sealed interface RoutingDecision
        permits RoutingDecision.PageOnCall, RoutingDecision.QueueForMorningDigest, RoutingDecision.Deduplicated {
    record PageOnCall(String escalationPolicy) implements RoutingDecision {}
    record QueueForMorningDigest(String slackChannel) implements RoutingDecision {}
    record Deduplicated(String reason) implements RoutingDecision {}
}

@Service
public class BurnoutSafeAlertRouter {

    private static final LocalTime QUIET_START = LocalTime.of(22, 0);
    private static final LocalTime QUIET_END = LocalTime.of(8, 0);

    private final Clock clock;
    private final AlertDeduplicationCache dedupCache;

    public BurnoutSafeAlertRouter(Clock clock, AlertDeduplicationCache dedupCache) {
        this.clock = clock;
        this.dedupCache = dedupCache;
    }

    // Aynı servis için fırtına koparsa nöbetçiyi boğma (Resilience4j RateLimiter)
    @RateLimiter(name = "onCallPaging", fallbackMethod = "suppressStorm")
    public RoutingDecision route(AlertEvent event) {
        if (dedupCache.seenRecently(event.fingerprint())) {
            return new RoutingDecision.Deduplicated("Son 15 dakikada aynı alarm zaten işlendi");
        }
        dedupCache.markSeen(event.fingerprint());

        boolean quietHours = isQuietHours(LocalTime.now(clock));

        return switch (event.severity()) {
            case CRITICAL -> new RoutingDecision.PageOnCall("tier-1-primary");
            case WARNING when quietHours -> new RoutingDecision.QueueForMorningDigest("#ops-morning-digest");
            case WARNING -> new RoutingDecision.QueueForMorningDigest("#ops-live-triage");
            case INFO -> new RoutingDecision.Deduplicated("Bilgilendirme olayları çağrı açmaz");
        };
    }

    private RoutingDecision suppressStorm(AlertEvent event, Throwable ex) {
        return new RoutingDecision.QueueForMorningDigest("#ops-alert-storm-summary");
    }

    private boolean isQuietHours(LocalTime now) {
        return now.isAfter(QUIET_START) || now.isBefore(QUIET_END);
    }
}
```

Bu kodu sadece bir örnek olarak görmeyin: İyi bir Staff Engineer, takımın gece 03:00'te disk doluluğu %81 oldu diye uyanmasını "işin doğası" kabul etmez; onu otomasyonla ve akıllı alarm yönlendirmesiyle kalıcı olarak çözer.

> **Mühendis Notu:** "Hayır" demek agresiflik değil, **kapasite mühendisliğidir**. Bir yöneticiye *"Bunu yapamam"* yerine *"Şu an A ve B üzerinde çalışıyorum. C'yi bu sprint'e alırsak A'nın teslimi 4 gün kayar; hangisini önceliklendirelim?"* dediğinizde hem sınırınızı korursunuz hem de olgun bir lider gibi görünürsünüz.

## Sık Yapılan Hatalar ve Tuzaklar

- **Tatil İle Tükenmişliği Tedavi Etmeye Çalışmak:** Kırık bir çalışma düzenini değiştirmeden 1 hafta tatile gitmek, bellek sızıntısı (memory leak) olan bir JVM'i her pazar yeniden başlatmaya benzer. Pazartesi sabahı sızıntı kaldığı yerden devam eder.
- **Kahramanlık (Hero Culture) Bağımlılığı:** Her yangını tek başına söndüren kişi olmak kısa vadede alkış getirir, uzun vadede ise hem sizi tüketir hem de şirkette tek hata noktası (single point of failure) yaratır.
- **AI FOMO'su ile Akşamları Tüketmek:** Her akşam çıkan yeni bir LLM'i veya yeni bir kütüphaneyi denemeye çalışmak sizi daha iyi mühendis yapmaz; uyku borcunuzu büyütür. (Bilgi gürültüsünü nasıl filtreleyeceğimizi Ders 5'te ayrıntılı işleyeceğiz.)
- **Fiziksel Donanımı İhmal Etmek:** Beyniniz biyolojik bir donanımdır. 6 saatin altında kronik uyku, hareketsizlik ve gün boyu yüksek kafein ile yazılan mimari kararlar, teknik borcun en pahalı kaynağıdır.

## Özet ve Altın Kurallar

- 2027'de tükenmişlik sadece uzun mesailerden değil, **AI kaynaklı inceleme yorgunluğu, sürekli bağlam değiştirme ve alarm gürültüsünden** doğar.
- Dağıtık sistemlerdeki **Rate Limiting (WIP sınırı), Bulkhead (odak blokları) ve Circuit Breaker (mesai sonrası kopuş)** ilkelerini kendi takviminize uygulayın.
- "Hayır" demek yerine **ödünleşim (trade-off) sunarak** kapasitenizi profesyonelce koruyun.
- Ekibin uykusunu bölen kırılganlıkları kahramanlıkla değil, **otomasyon ve akıllı alarm hijyeniyle** çözün.

## Pratik Görev

Bu hafta kendiniz için 20 dakikalık bir **Sürdürülebilirlik ve Gürültü Denetimi** yapın:

1. Takviminizi açın ve önümüzdeki 2 hafta için her güne en az **2 saatlik tekrarlayan "Derin Odak (No Meetings / Slack DND)"** bloğu yerleştirin.
2. Son 7 günde size gelen tüm bildirimleri (Slack kanalları, GitHub/CI uyarıları, PagerDuty/email alarmları) gözden geçirin ve **aksiyon gerektirmediği hâlde dikkatinizi bölen en az 3 gürültü kaynağını** kapatın veya özet (digest) moduna alın.
3. Çalıştığınız projede sizi en çok yoran tekrarlı bir manuel işi (veya gürültülü alarmı) not edip, bir sonraki sprint'te otomasyon/düzeltme bileti olarak takıma önerin.

Bir sonraki ve bölümün son dersinde, 2027'nin baş döndüren teknoloji akışında boğulmadan nasıl güncel kalacağımızı — yani öğrenmeyi öğrenme ve bilgi filtreleme stratejisini — ele alacağız.

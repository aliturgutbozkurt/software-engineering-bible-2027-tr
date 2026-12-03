# Bölüm 27 — Ders 5: Uzaktan ve Asenkron Çalışma Kültüründe Yüksek Verimlilik

Bir keresinde tamamen uzaktan çalışan bir ekipte çalışan kıdemli bir Java mühendisi bana takvimini gösterdi. Sabah 09:30'dan akşam 17:30'a kadar tam yedi toplantı vardı; aralarında 30'ar dakikalık küçük boşluklar kalmıştı. Slack'te 38 okunmamış bildirim yanıp sönüyordu; yarısı *"Selam, 2 dakikan var mı?"* mesajlarıydı. Mühendis iç çekip şöyle dedi: *"Gündüzleri iş hakkında konuşuyoruz, akşam 21:00'de çocuklar uyuyunca gerçekten kod yazıyorum."*

Bu tablo uzaktan çalışma değildir; bu, **ofisin en kötü alışkanlıklarının Zoom ve Slack'e taşınmış halidir**. Uzaktan çalışmanın en büyük süper gücü — kesintisiz derin odak (Deep Work) ve küresel yetenek havuzu — senkron toplantı bağımlılığı yüzünden çöpe atılır.

Ders 1'de akış verimliliğini, Ders 3'te ise yazılı RFC ve ADR kültürünü ele almıştık. Bölüm 27'yi kapatırken, bu pratikleri birleştiren yapıştırıcıyı inceleyeceğiz: **Asenkron-öncelikli (Async-First)** mühendislik kültürü ve bu kültürü koruyan otomasyonlar.

## Senkron vs. Asenkron: Hangi İletişim Hangi Kanalda?

Paul Graham'ın meşhur **Üretici Takvimi vs. Yönetici Takvimi (Maker's vs. Manager's Schedule)** ayrımı, yazılım mühendisliğinin fizik yasasıdır. Bir yönetici günü 30 dakikalık dilimlerle yaşar; bir toplantıdan diğerine geçmek onun işidir. Bir mühendis ise karmaşık bir dağıtık sistem hatasını veya Spring Security akışını kafasında kurmak için en az **2–3 saatlik kesintisiz bloklara** ihtiyaç duyar. Saat 11:00'e konulan 15 dakikalık tek bir toplantı, sadece 15 dakikayı değil, bütün sabahı ikiye bölüp yok eder.

```text
SENKRON CEHENNEM (Takvim Tetrisi — Sıfır Derin Odak):
09:00 [Standup] 10:00 [Sync] 11:30 [Refinement] 13:30 [Demo] 15:00 [Quick Call] 16:30 [Chat]
       └─30dk─┘       └─45dk─┘                  └─30dk─┘     └─45dk─┘  (Kod yazmaya yer yok!)

ASENKRON-ÖNCELİKLİ TAKVİM (Maker's Schedule):
09:00 ██████████ DERİN ODAK BLOĞU 1 (3 saat) ██████████ 12:00 [Öğle] 13:00 [Overlap: 2s] 15:00 ████████ DERİN ODAK BLOĞU 2 ████████
      (Bildirimler kapalı, AI + Kod + Test)                               (Pairing, 1:1)       (PR Review + Async Yazışma)
```

Peki her şey asenkron mu olmalı? **Kesinlikle hayır.** Asenkron çalışma "asla konuşmamak" değil, **senkron zamanı en değerli mücevher gibi sadece hak eden işlere ayırmaktır**.

| İletişim Türü | Önerilen Mod | İdeal Kanal | Hedef Yanıt / SLA |
| :--- | :--- | :--- | :--- |
| **Günlük durum güncellemesi** | Asenkron | Otomatik Git/CI özeti veya Slack thread | Günde 1 kez (okumak isteğe bağlı) |
| **Mimari karar & teknik tartışma** | Asenkron | Git reposunda RFC / ADR (Ders 3) | 24–48 saat yorum penceresi |
| **Kod inceleme (PR Review)** | Asenkron | GitHub/GitLab PR + küçük açıklama videosu | Maksimum 4–8 iş saati |
| **Tıkalı tartışma (>10 mesaj)** | Senkron | 10 dakikalık Huddle + yazılı karar özeti | Anlık çözüm |
| **Production Incident (SEV-1)** | Senkron | War-room sesli kanal + yazılı zaman çizelgesi | Anlık (<5 dakika) |
| **1:1, kariyer, hassas geri bildirim** | Senkron | Kameralı 1:1 video görüşmesi | Haftalık/iki haftalık rutin |

> **Altın Kural:** Bir mesajı *"Merhaba, müsait misin?"* diye atıp beklemek, karşınızdakinin dikkatini iki kez bölmektir. **Tek mesajda tam bağlam** verin: *(1) Problem ne? (2) Ben ne denedim? (3) Önerim ne? (4) Ne zamana kadar cevaba ihtiyacım var?*

## Saat Dilimlerini Aşan Yüksek Bant Genişlikli İletişim

2027'de mühendislik ekipleri İstanbul, Berlin, Varşova ve Austin arasında dağılmış durumda. Saat dilimi farkı doğru yönetilmezse bir PR üç gün sürünür; doğru yönetilirse ekip **güneşi takip ederek (follow-the-sun)** kesintisiz ilerler.

Bunun için üç pratik altın değerindedir:

1. **Varsayılanı Açık Tut ve Harekete Geç (Bias for Action):** Karşı taraf uyurken bloklanmamak için *"Eğer yarın 12:00 UTC'ye kadar farklı bir itiraz gelmezse Option B ile devam edip PR'ı açıyorum"* deyin. Sessizlik onaydır; iş akışı beklemez.
2. **Kısa Asenkron Videolar:** Karmaşık bir UI akışını veya bir distributed trace analizini 6 paragraf yazmak yerine 2 dakikalık ekran kaydı çekip PR açıklamasına ekleyin. Herkes kendi saatinde 1.5x hızda izler.
3. **Agentic Özetleme ve Devir Teslim (Handoff):** 2027'de MCP entegreli botlar, gün sonunda açık PR'ları, başarısız Testcontainers senaryolarını ve bekleyen kararları otomatik özetleyerek bir sonraki saat dilimindeki ekip arkadaşına tertemiz bir devir teslim notu bırakır.

> **Mühendis Notu:** Bir Slack yazışması 3–4 gidip gelmeden sonra hâlâ netleşmiyorsa, asenkron inatçılığı bırakın. *"10 dakikalık bir huddle açalım mı?"* deyin, çözün ve kararın 3 satırlık özetini mutlaka aynı thread'e geri yazın ki toplantıda olmayanlar da öğrensin.

## Asenkron Kültürü Koda Dökmek: Saat Dilimi ve Odak Farkındalıklı PR Yönlendirici

Ders 1'de PR bekleme süresinin en büyük darboğaz olduğunu görmüştük. Dağıtık bir ekipte bu sorunu büyüten şey, otomatik atama botunun PR'ı şu an gece 02:00'de uyuyan veya derin odak bloğunda olan birine atamasıdır.

Aşağıda, modern Java 25 ve Spring Boot 4.0 ile yazılmış, ekip üyelerinin **yerel çalışma saatlerini (`ZoneId`)**, **derin odak pencerelerini** ve **mevcut PR inceleme yükünü (WIP)** dikkate alarak en doğru inceleyiciyi seçen bir `AsyncPrRouterService` görüyorsunuz:

```java
package dev.bible.agile.async;

import org.springframework.stereotype.Service;

import java.time.Clock;
import java.time.LocalTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.util.Comparator;
import java.util.List;
import java.util.Optional;

public record FocusWindow(LocalTime start, LocalTime end) {
    public boolean contains(LocalTime time) {
        return !time.isBefore(start) && time.isBefore(end);
    }
}

public record EngineerProfile(
        String githubHandle,
        ZoneId timeZone,
        LocalTime workStart,
        LocalTime workEnd,
        FocusWindow deepWorkWindow,
        int activeReviewCount,
        List<String> ownedModules
) {
    public boolean isAvailableForReview(ZonedDateTime nowUtc) {
        LocalTime localNow = nowUtc.withZoneSameInstant(timeZone).toLocalTime();
        boolean withinWorkHours = !localNow.isBefore(workStart) && localNow.isBefore(workEnd);
        boolean inDeepWork = deepWorkWindow != null && deepWorkWindow.contains(localNow);
        return withinWorkHours && !inDeepWork;
    }
}

public record PullRequestEvent(String prId, String authorHandle, String moduleName) {}

@Service
public class AsyncPrRouterService {

    private static final int MAX_CONCURRENT_REVIEWS = 3;
    private final Clock clock;

    public AsyncPrRouterService(Clock clock) {
        this.clock = clock;
    }

    public Optional<EngineerProfile> selectBestReviewer(
            PullRequestEvent pr,
            List<EngineerProfile> team) {

        ZonedDateTime nowUtc = ZonedDateTime.now(clock);

        return team.stream()
                // 1. PR'ı açan kişi kendi kodunu incelemesin
                .filter(e -> !e.githubHandle().equals(pr.authorHandle()))
                // 2. WIP koruması: Zaten yükü dolu olanı boğma
                .filter(e -> e.activeReviewCount() < MAX_CONCURRENT_REVIEWS)
                // 3. Şu an mesai saatinde olan ve derin odak bloğunda OLMAYAN kişileri seç
                .filter(e -> e.isAvailableForReview(nowUtc))
                // 4. Önce modül sahiplerine, sonra en az aktif PR yükü olana öncelik ver
                .min(Comparator
                        .comparing((EngineerProfile e) -> !e.ownedModules().contains(pr.moduleName()))
                        .thenComparingInt(EngineerProfile::activeReviewCount));
    }
}
```

Bu küçük servisin ekibin kültürüne etkisini düşünün: Bir mühendis sabah 09:00–12:00 arasını `FocusWindow` olarak tanımladığında, sistem onu o saatlerde yeni PR bildirimleriyle bölmüyor; işi şu an başka bir saat diliminde veya öğleden sonra inceleme penceresinde olan en müsait ekip arkadaşına yönlendiriyor. Kültür sadece güzel sloganlarla değil, **doğru davranışı kolaylaştıran araçlarla** yerleşir.

## Gerçek Hayatta Ne Zaman Patlar?

Uzaktan ve asenkron çalışma kültürünün en sık tökezlediği dört nokta şunlardır:

1. **"Her An Ulaşılabilir Olma" (Always-On) Yanılgısı:** Asenkron çalışmanın kuralı şudur: *Ben kendi saatimde yazabilirim, ama senden ancak senin mesai saatinde yanıt beklerim.* Yönetici gece 22:30'da Slack mesajı atıp "neden dönmedin?" tavrı takınırsa, tükenmişlik (burnout) kaçınılmazdır.
2. **Kıdemsiz Mühendisleri Yalnız Bırakmak:** Kıdemli bir Staff Engineer asenkron ortamda uçar; ancak ekibe yeni katılan bir junior geliştirici 4 saat boyunca basit bir Spring konfigürasyon hatasında takılıp yardım istemeye çekinebilir. Yeni başlayanlar için ilk 90 gün bilinçli **senkron pairing** ve buddy sistemi şarttır.
3. **Yazılı İletişimde Ton Yanlış Anlaşılması:** Yazılı metinde mimik ve ses tonu yoktur. *"Bu kod neden böyle?"* cümlesi yüz yüze meraklı, PR yorumunda ise saldırgan okunur. Asenkron kültürde nezaket, açıklık ve iyi niyet varsayımı (assume positive intent) teknik beceri kadar önemlidir.
4. **Sıfır Sosyal Bağ:** Tamamen iş odaklı, hiç yüz yüze veya keyifli etkileşimi olmayan ekiplerde güven zamanla aşınır; güven düşünce her teknik tartışma kişisel kavgaya döner. Yılda 1–2 kez ekip buluşması veya düzenli gönüllü kahve sohbetleri bu güven bankasını dolu tutar.

## Özet ve Altın Kurallar

- **Üretici takvimini koruyun:** Her gün en az 2–3 saatlik kesintisiz derin odak blokları açın; rutin durum güncellemelerini toplantıdan çıkarıp asenkron otomasyona taşıyın.
- **Tek mesajda tam bağlam verin:** "Müsait misin?" yerine problemi, denediklerinizi, önerinizi ve son karar saatini tek seferde yazın.
- **Senkron zamanı doğru işlere saklayın:** Olay anları (incident), tıkalı tartışmalar, 1:1 görüşmeler ve junior mentorluğu için senkron iletişimden çekinmeyin.
- **Kültürü araçlarla destekleyin:** Saat dilimi, odak penceresi ve WIP limitini gözeten otomasyonlarla ekibin bilişsel yükünü sistematik olarak koruyun.

## Pratik Görev

Önümüzdeki bir hafta boyunca kendi **Takvim ve Kesinti Denetiminizi** yapın:

1. Takviminizdeki her tekrarlayan toplantıyı inceleyin ve *"Bu toplantı bir asenkron GitHub/Slack özetine veya Ders 3'teki RFC formatına dönüştürülebilir mi?"* sorusunu sorun. En az **bir** haftalık toplantıyı asenkron hale getirmeyi ekibinize önerin.
2. Takviminizde her gün için 2,5 saatlik bir **"Derin Odak (Maker Block)"** kapatın ve bu saatlerde Slack/e-posta bildirimlerini otomatik susturun.
3. Haftanın sonunda, kesintisiz bloklarda ürettiğiniz çıktıyı ve PR inceleme hızınızı önceki haftayla kıyaslayın — sadece bu iki değişiklikle haftada neredeyse bir tam iş günü kazandığınızı göreceksiniz.

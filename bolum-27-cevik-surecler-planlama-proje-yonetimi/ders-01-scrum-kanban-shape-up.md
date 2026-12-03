# Bölüm 27 — Ders 1: Scrum, Kanban ve Shape Up: Ritüellerin Ötesinde Gerçek Çeviklik

Geçen yıl bir fintech ekibine danışmanlık verirken sabah 09:30'daki "günlük 15 dakikalık" stand-up toplantısına katıldım. Saat 10:12 olduğunda hâlâ sekizinci geliştirici dün Jira'da hangi ticket'ı "In Progress"ten "In Review"a çektiğini anlatıyordu. Kimse kimseyi dinlemiyordu; arka planda klavye sesleri geliyordu. Toplantı bitince ekip lideri gururla döndü ve "Biz tam anlamıyla Agile'ız, hiçbir Scrum ritüelini atlamayız" dedi. Aynı ekip, basit bir kredi kartı taksit kuralını canlıya almak için üç sprint — yani tam altı hafta — bekliyordu.

İşte yazılım dünyasında buna **Kargo Kültü Çevikliği (Cargo Cult Agile)** diyoruz. İkinci Dünya Savaşı'nda Pasifik adalarındaki yerliler, pistlere bambudan uçak maketleri koyunca gökten kargo uçaklarının ineceğine inanmışlardı. Bugün de pek çok ekip, tahtaya renkli post-it'ler yapıştırıp her iki haftada bir sprint planlama yapınca yazılımın mucizevi biçimde hızlanacağına inanıyor.

2027 yılındayız. Agentic Coding araçları, iyi tanımlanmış bir mikroservisin iskeletini, testlerini ve OpenAPI şemasını kahveniz soğumadan yazabiliyor. Kod yazma maliyeti dramatik biçimde düşerken, **yanlış işi hızla üretme** riski hiç olmadığı kadar büyüdü. Bu derste ritüelleri bir kenara bırakıp üç büyük yaklaşımı — Scrum, Kanban ve Shape Up — masaya yatıracak, gerçek çevikliğin nasıl mühendislik pratiğine ve koda döküldüğünü göreceğiz.

## Scrum, Kanban ve Shape Up: Hangi Araç Hangi Probleme?

Çevik Manifesto aslında dört değer ve on iki ilkeden ibarettir; içinde ne "Jira" geçer, ne "Story Point", ne de "Sprint". Scrum, Kanban ve Shape Up bu felsefeyi hayata geçiren farklı **işletim sistemleridir**. Her birinin parladığı ve çuvalladığı yerler bambaşkadır.

**Scrum**, zaman kutulu (time-boxed) öğrenme döngüleri üzerine kuruludur. Genellikle 1–2 haftalık sprint'ler sonunda çalışan, test edilmiş bir ürün parçası (increment) çıkarırsınız. Ürün yönünün sık değiştiği, müşteri geri bildiriminin kritik olduğu yeni ürün geliştirme süreçlerinde harikadır. Ancak sprint'i "iki haftalık mini şelale"ye çevirdiğiniz anda çeviklik ölür.

**Kanban**, sabit iterasyonlar yerine **akışa (flow)** odaklanır. En kritik mekanizması **WIP (Work in Progress) limitidir**: Aynı anda devam eden iş sayısını sınırlandırırsınız. Little Yasası bunu matematiksel olarak kanıtlar: `Cycle Time = WIP / Throughput`. Yani aynı anda 12 işe başlarsanız, hiçbiri zamanında bitmez. Platform Engineering, SRE, canlı destek ve öngörülemez kesintilerin yoğun olduğu ekipler için Kanban tartışmasız en sağlıklı modeldir.

**Shape Up** ise Basecamp ekibinin Scrum yorgunluğuna karşı geliştirdiği, 2027'de ürün odaklı ölçeklenen şirketlerde giderek daha popülerleşen bir yaklaşımdır. İki temel fikri devrimcidir: Birincisi, **sabit süre, esnek kapsam (fixed time, variable scope)**. Bir özelliğe "bu iş ne kadar sürer?" diye sormak yerine "bu problem için iştahımız (appetite) ne kadar — 2 hafta mı, 6 hafta mı?" diye sorarsınız. İkincisi, **devasa bir backlog tutmazsınız**. Önemli fikirler her döngü başında "Betting Table"da tekrar masaya gelir; gerçekten değerliyse seçilir, değilse sessizce unutulur. Altı haftalık geliştirme döngüsünü iki haftalık **cooldown** izler; bu iki haftada ekip teknik borç temizler, bağımlılık günceller, küçük hataları kapatır ve nefes alır.

| Boyut | Scrum | Kanban | Shape Up |
| :--- | :--- | :--- | :--- |
| **Çalışma Ritmi** | Sabit sprint'ler (1–2 hafta) | Sürekli akış (iterasyon yok) | 6 hafta geliştirme + 2 hafta cooldown |
| **Kapsam & Süre** | Sprint boyunca kapsam sabitlenmeye çalışılır | İşler önceliğe göre çekilir (pull) | Süre (appetite) sabit, kapsam esnek |
| **Backlog Yaklaşımı** | Sürekli sıralanan Product Backlog | Kısa "Ready" kuyruğu | Backlog yok; her döngüde yeni "pitch" |
| **Temel Kısıt** | Sprint süresi ve hedefi | Kolon bazlı WIP limitleri | Devre kesici (circuit breaker — uzatma yok) |
| **En İyi Olduğu Yer** | Keşif odaklı ürün ekipleri | Platform, SRE, bakım, yüksek kesintili işler | Olgun ürün ekipleri, otonom kıdemli takımlar |
| **Başlıca Tuzak** | Jira tiyatrosu ve velocity takıntısı | WIP limitsiz "yapılacaklar listesi" | Cooldown'ı yeni feature ile doldurmak |

> **Altın Kural:** Metodolojiye sadık kalmak zorunda değilsiniz; müşteriye değer üretme hızına ve ekibin sürdürülebilirliğine sadık kalmak zorundasınız. İşe yaramayan ritüeli acımadan silin.

## 2027'de Çeviklik: Agentic Coding ve Akış Darboğazları

Eskiden "kod yazmak" geliştirme sürecinin en büyük darboğazıydı. 2027'de bir geliştirici, Agentic Coding yardımcısıyla Spring Boot 4.0 üzerinde yeni bir endpoint, Flyway migration ve Testcontainers entegrasyon testini bir saatte çıkarabiliyor. Peki neden özellikler hâlâ haftalarca canlıya gidemiyor?

Çünkü **darboğaz yer değiştirdi**. Artık sistemlerimizi yavaşlatan şey kod üretimi değil; belirsiz gereksinimler, iki gün bekleyen Pull Request incelemeleri, kırılgan uçtan uca testler ve manuel onay kapılarıdır.

```text
[Fikir / Pitch] ──(2g)──> [Geliştirme + AI] ──(4s)──> [PR Review] ──(3g!)──> [CI/CD & Canary] ──(15dk)──> [Prod]
                                                          ▲
                                                          │
                                              GERÇEK DARBOĞAZ BURADA!
                                  (AI kodu 4 saatte yazar, PR 3 gün kuyrukta bekler)
```

Yukarıdaki diyagrama iyi bakın. Kodlama süresini yarıya indirseniz toplam teslimat süresinden sadece 2 saat kazanırsınız. Oysa WIP limitini düşürüp PR inceleme süresini 3 günden 4 saate çekerseniz ekibin gerçek hızını üçe katlarsınız.

Bu yüzden modern mühendislik ekipleri **Story Point Velocity** yerine **DORA Metrikleri** (Deployment Frequency, Lead Time for Changes, Change Failure Rate, Failed Deployment Recovery Time) ve **Akış Metrikleri** (Cycle Time, WIP, Flow Efficiency) ile çalışır.

> **Mühendis Notu:** Bir takımın kendi içindeki Story Point hızını başka bir takımla kıyaslamak, elma ile kilometreyi toplamaya benzer. Velocity sadece o ekibin kısa vadeli kapasite sezgisidir; yönetime sunulacak bir performans KPI'ı asla değildir.

## Süreci Koda Dökmek: Spring Boot ile Otomatik Akış Telemetrisi

İyi bir mühendislik yöneticisi, ekipten her Cuma Excel'e saat girmesini istemez. Akış metrikleri doğrudan iş akışı olaylarından (Git webhook'ları, deployment pipeline'ı veya dahili platform servisi) **otomatik** olarak toplanmalı ve OpenTelemetry / Micrometer üzerinden gözlemlenebilir olmalıdır.

Aşağıda, Java 25'in `sealed interface`, `record` ve pattern matching özellikleriyle yazılmış, Spring Boot + Micrometer tabanlı sade bir akış izleyici ve WIP koruyucu (guardrail) örneği görüyorsunuz. Bu servis, bir iş öğesinin durum geçişlerini doğrular, WIP limitini aşan geçişleri engeller ve gerçek zamanlı Cycle Time metriğini üretir:

```java
package dev.bible.agile.flow;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Timer;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.time.Instant;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

public sealed interface FlowState permits
        FlowState.Ready,
        FlowState.InProgress,
        FlowState.InReview,
        FlowState.Done {

    record Ready(Instant queuedAt) implements FlowState {}
    record InProgress(Instant startedAt, String assignee) implements FlowState {}
    record InReview(Instant startedAt, Instant reviewRequestedAt, String prUrl) implements FlowState {}
    record Done(Instant startedAt, Instant deployedAt) implements FlowState {}
}

public record WorkItem(String id, String team, FlowState state) {}

@Service
public class EngineeringFlowService {

    private static final int MAX_WIP_PER_TEAM = 4;

    private final Map<String, WorkItem> activeItems = new ConcurrentHashMap<>();
    private final AtomicInteger currentWip = new AtomicInteger(0);
    private final Timer cycleTimeTimer;
    private final Timer reviewWaitTimer;
    private final Counter wipLimitBlockedCounter;

    public EngineeringFlowService(MeterRegistry registry) {
        registry.gauge("engineering.flow.wip.active", currentWip);
        this.cycleTimeTimer = Timer.builder("engineering.flow.cycle_time")
                .description("İşin geliştirilmeye başlanmasından prod'a çıkışına kadar geçen süre")
                .publishPercentileHistogram()
                .register(registry);
        this.reviewWaitTimer = Timer.builder("engineering.flow.review_wait")
                .description("PR açılışından prod'a çıkışa kadar inceleme/onay bekleme süresi")
                .publishPercentileHistogram()
                .register(registry);
        this.wipLimitBlockedCounter = Counter.builder("engineering.flow.wip_blocked.total")
                .description("WIP limiti aşıldığı için durdurulan yeni iş başlatma girişimleri")
                .register(registry);
    }

    public WorkItem transition(String itemId, FlowState nextState) {
        WorkItem current = activeItems.get(itemId);
        if (current == null) {
            throw new IllegalArgumentException("İş öğesi bulunamadı: " + itemId);
        }

        // Pattern matching ile akış kurallarını ve metrikleri tek yerde yönet
        return switch (nextState) {
            case FlowState.InProgress inProgress -> {
                if (currentWip.get() >= MAX_WIP_PER_TEAM) {
                    wipLimitBlockedCounter.increment();
                    throw new IllegalStateException(
                            "WIP limiti (%d) dolu! Yeni işe başlamadan önce mevcut bir PR'ı inceleyin veya tamamlayın."
                                    .formatted(MAX_WIP_PER_TEAM));
                }
                currentWip.incrementAndGet();
                yield save(current, inProgress);
            }
            case FlowState.InReview inReview -> save(current, inReview);
            case FlowState.Done done -> {
                currentWip.updateAndGet(v -> Math.max(0, v - 1));
                cycleTimeTimer.record(Duration.between(done.startedAt(), done.deployedAt()));

                if (current.state() instanceof FlowState.InReview review) {
                    reviewWaitTimer.record(Duration.between(review.reviewRequestedAt(), done.deployedAt()));
                }
                activeItems.remove(itemId);
                yield new WorkItem(current.id(), current.team(), done);
            }
            case FlowState.Ready ready -> save(current, ready);
        };
    }

    private WorkItem save(WorkItem current, FlowState nextState) {
        WorkItem updated = new WorkItem(current.id(), current.team(), nextState);
        activeItems.put(updated.id(), updated);
        return updated;
    }
}
```

Burada dikkat çekici iki nokta var: Birincisi, `engineering.flow.cycle_time` metriğini histogram olarak yayınlıyoruz (`publishPercentileHistogram()`). Çünkü ortalama Cycle Time yalan söyler; ekibin gerçek acısını **p85 ve p95** değerleri gösterir. İkincisi, `review_wait` metriği ayrı ölçülüyor; böylece Grafana panosunda "kodlama 4 saat sürüyor ama inceleme 2,5 gün bekliyor" gerçeğini tartışmaya yer bırakmadan görebiliyorsunuz.

## Gerçek Hayatta Ne Zaman Patlar?

Çevik süreçler teoride kusursuz görünür; pratikte ise genellikle şu dört tuzakta patlar:

1. **Water-Scrum-Fall Sendromu:** Analiz 3 hafta önden gider, geliştirme 2 haftalık sprint'te yapılır, test ve canlıya çıkış sonraki 2 haftaya sarkar. Sonuç: Şelale modelinin stresini Scrum toplantılarının maliyetiyle birleştirmiş olursunuz.
2. **Goodhart Yasası ve Puan Enflasyonu:** "Bir ölçü hedef haline geldiğinde iyi bir ölçü olmaktan çıkar." Yönetici her sprint %10 daha fazla Story Point isterse, ekip eskiden 3 puan verdiği işe ertesi ay 8 puan vermeye başlar. Grafik yukarı gider, gerçek teslimat yerinde sayar.
3. **WIP Limitsiz Kanban:** Sadece "To Do / Doing / Done" kolonları açmak Kanban değildir. 5 kişilik ekipte "Doing" kolonunda 18 kart varsa, herkes bağlam değiştirme (context switching) vergisi öder ve bilişsel kapasitesinin yarısını çöpe atar.
4. **Cooldown Hırsızlığı:** Shape Up uygulayan ekiplerde ürün yönetimi, 2 haftalık cooldown dönemini "hazır boşluk varken şu küçük özelliği de sıkıştıralım" diyerek kemirmeye başlar. İki döngü sonra teknik borç patlar ve 6 haftalık döngüler tutmamaya başlar.

## Özet ve Altın Kurallar

- **Ritüel değil, geri bildirim döngüsü esastır:** Scrum, Kanban veya Shape Up birer din değil, araç kutusudur; ekibinizin iş doğasına göre seçin ve uyarlayın.
- **Darboğazı kodda değil, akışta arayın:** 2027'de Agentic Coding kod üretimini hızlandırdı; asıl kazanım küçük PR'lar, düşük WIP ve hızlı inceleme kültüründedir.
- **Başlatmayı durdurun, bitirmeye başlayın (Stop starting, start finishing):** WIP limitini disiplinle uygulamak, ekibe yeni kişi eklemekten daha hızlı sonuç verir.
- **Tahmini değil, gerçek akışı ölçün:** Story Point yerine DORA metrikleri ile p85 Cycle Time değerini otomatik telemetriyle izleyin.

## Pratik Görev

Kendi çalıştığınız (veya açık kaynaklı örnek bir) repoda son **15 birleştirilmiş Pull Request'i** inceleyin ve her biri için şu iki zaman farkını çıkarın:

1. İlk commit zamanı → PR açılış zamanı (**Kodlama Süresi**)
2. PR açılış zamanı → Merge/Deploy zamanı (**İnceleme ve Onay Bekleme Süresi**)

Ardından bu verilerin **p50 (medyan)** ve **p85** değerlerini hesaplayın. Eğer bekleme süresi kodlama süresinden büyükse, yukarıdaki `EngineeringFlowService` örneğini temel alarak ekibiniz için bir **WIP limiti kuralı** ve p85 inceleme süresi 24 saati geçtiğinde uyarı üreten bir Micrometer/Prometheus kuralı tasarlayın. Sonuçları bir sonraki retrospektifte ekibinizle paylaşın — tartışmanın tonunun nasıl değiştiğini hemen göreceksiniz.

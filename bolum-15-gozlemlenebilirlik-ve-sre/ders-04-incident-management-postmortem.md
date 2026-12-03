# Bölüm 15 — Ders 4: Olay Yönetimi (Incident Management) ve Suçlayıcı Olmayan Postmortem

Ders 3'te tasarladığımız o jilet gibi keskin `14.4x Burn Rate` alarmı sonunda gerçekten çaldı. Ödeme servisi alevler içinde. Slack'teki `#prod-acil` kanalına 3 dakika içinde 35 kişi doluşuyor. İki mühendis birbirinden habersiz aynı anda farklı versiyonlara `kubectl rollback` atıyor. CEO her 90 saniyede bir *"Ne zaman düzelecek?"* diye soruyor. Bir yandan da üç kişi *"Bunu kesin dün akşamki PR bozdu, kim merge etti bunu?"* tartışmasına girmiş durumda.

Bu sahneyi tanıdın mı? Eğer bir kriz anında kimin ne yapacağı önceden belli değilse, en yetenekli mühendisler bile birbirine çarpıp krizi büyütür. Bu derste, itfaiye teşkilatlarından teknoloji dünyasına uyarlanan **Incident Command System (ICS)** disiplinini, olay zaman çizelgesini kodla nasıl yöneteceğimizi ve kriz sonrası ekibi suçlamadan sistemi zırhlandıran **Blameless Postmortem** kültürünü inceliyoruz.

## Savaş Odasında Düzen: ICS Rolleri ve SEV Seviyeleri

Büyük bir kesintide (SEV1/SEV2) en tehlikeli şey herkesin aynı anda klavyeye sarılmasıdır. Modern SRE ekiplerinde olay yönetimi net rollerle bölünür:

| Rol | Sorumluluk Alanı | Ne Yapmaz? |
| :--- | :--- | :--- |
| **Incident Commander (IC)** | Orkestra şefi. Kararları onaylar, rolleri dağıtır, zamanı ve öncelikleri yönetir. | **Klavyeye dokunup kod/komut çalıştırmaz!** Büyük resmi kaybetmemelidir. |
| **Operations Lead (Ops)** | Teknik müdahale lideri. Teşhis, rollback, feature flag kapatma ve trafik yönlendirme işlerini yürütür. | Yönetici veya müşteri sorularına cevap vermez. |
| **Communications Lead (Comms)** | İç paydaşlara (yönetim, destek) ve dış müşterilere (Status Page) düzenli güncelleme geçer. | Teknik çözüm tartışmasına girmez. |
| **Scribe (Yazman)** | Kritik kararları, denenen komutları ve zaman damgalarını kaydeder (postmortem'in hammaddesi). | Müdahaleyi yavaşlatmaz; arka planda iz sürer. |

> **Altın Kural (Önce Kanamayı Durdur, Otopsiyi Sonra Yap!):** SEV1 sırasında ilk hedefin kök nedeni bulup şık bir bugfix yazmak **değildir**. İlk hedefin **MTTM (Mean Time to Mitigate)** süresini en aza indirmektir: Son deploy'u geri al (rollback), bozuk özelliğin *feature flag*'ini kapat, hatalı bölgeyi trafikten çek. Kanama durduktan ve müşteriler rahatladıktan sonra derinlemesine kök neden analizine (RCA) geçebilirsin.

## Olay Yaşam Döngüsü ve Spring Boot ile Olay Zaman Çizelgesi

Bir olayın başlangıcından öğrenilmiş derse dönüşmesine kadar izlediği akış şu şekildedir:

```text
[1. Tespit (MTTD)] -> [2. Sınıflandırma (SEV1-4)] -> [3. Kanamayı Durdur (MTTM)]
                                                               |
[6. Kalıcı Aksiyonlar] <- [5. Blameless Postmortem] <- [4. Tam Çözüm (MTTR)]
```

Kriz anında en zor şeylerden biri, ertesi gün postmortem yazarken *"Saat 03:24'te tam olarak neyi denemiştik?"* sorusunu hatırlamaktır. 2027'de olgun Platform Engineering ekipleri olay durumunu ve zaman çizelgesini (timeline) doğrudan merkezi bir servisle (Slack botu + Spring Boot API) kayıt altına alır. Modern Java 21–25'in `sealed interface`, `record` ve Pattern Matching gücüyle geçersiz durum geçişlerini derleme zamanında engelleyen bir `IncidentLifecycleService` tasarlayalım:

```java
package com.bible.sre.incident;

import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.List;
import java.util.UUID;

@Service
public class IncidentLifecycleService {

    public enum Severity { SEV1_CRITICAL, SEV2_MAJOR, SEV3_MINOR, SEV4_LOW }

    public sealed interface IncidentState permits Investigating, Mitigated, Resolved, PostmortemCompleted {}
    public record Investigating(String commander, Instant startedAt) implements IncidentState {}
    public record Mitigated(String commander, String mitigationAction, Instant mitigatedAt) implements IncidentState {}
    public record Resolved(Instant resolvedAt) implements IncidentState {}
    public record PostmortemCompleted(String postmortemUrl, List<String> actionTicketIds) implements IncidentState {}

    public record TimelineEvent(UUID incidentId, Instant occurredAt, String actor, String note) {}

    private final IncidentRepository repository;
    private final ApplicationEventPublisher eventPublisher;

    public IncidentLifecycleService(IncidentRepository repository, ApplicationEventPublisher eventPublisher) {
        this.repository = repository;
        this.eventPublisher = eventPublisher;
    }

    public IncidentState recordMitigation(UUID incidentId, String actor, String mitigationAction) {
        var current = repository.findStateById(incidentId);

        // Sadece 'Investigating' durumundaki bir olay 'Mitigated' aşamasına geçebilir
        IncidentState nextState = switch (current) {
            case Investigating(var ic, var ignored) ->
                new Mitigated(ic, mitigationAction, Instant.now());
            case Mitigated m ->
                throw new IllegalStateException("Olay zaten kontrol altına alınmış: " + m.mitigationAction());
            case Resolved _, PostmortemCompleted _ ->
                throw new IllegalStateException("Kapanmış bir olay tekrar mitigate edilemez.");
        };

        repository.updateState(incidentId, nextState);
        // Postmortem taslağı için zaman damgalı olay kaydı fırlat
        eventPublisher.publishEvent(new TimelineEvent(
            incidentId, Instant.now(), actor, "KANAMA DURDURULDU: " + mitigationAction
        ));
        return nextState;
    }
}
```

Bu mimari sayesinde olay kapandığı an, kaydedilen tüm `TimelineEvent` kayıtları otomatik olarak Markdown formatında bir postmortem taslağına dönüştürülür; mühendisler boş bir sayfaya bakmak yerine doğrudan analiz yapmaya başlar.

## Suçlayıcı Olmayan (Blameless) Postmortem Sanatı

Olay bitti, herkes uyudu, ertesi gün masaya oturuldu. İşte kültürün kaderini belirleyen an: **Suçlayıcı olmayan (Blameless) Postmortem**.

Birçok kişi "suçlayıcı olmamak" kavramını *"kimseye hesap sormamak, her şeyi halı altına süpürmek"* sanır. Tam tersidir! Suçlayıcı olmamak, **insan hatasını kök neden olarak kabul etmemek** demektir. Eğer yeni başlayan bir geliştirici tek bir komutla prodüksiyon veritabanını silebildiyse, sorun geliştiricinin dikkatsizliği değil, **sistemin o komuta izin veren korumasız tasarımıdır**.

Kişiyi suçlarsan ne olur? Mühendisler bir dahaki sefere hata yaptıklarında saklarlar, risk almazlar, yavaşlarlar ve şirket öğrenme fırsatını kaybeder. Sistemi sorgularsan (örneğin *"Neden staging'de yakalayamadık? Neden otomatik canary rollback devreye girmedi?"*), o hatayı bir daha kimsenin yapamayacağı kalıcı korkuluklar (guardrails) inşa edersin.

İyi bir Postmortem dokümanı şu 5 soruyu kısa ve net cevaplar:
1. **Etki (Impact):** Kaç kullanıcı, ne kadar süre etkilendi? Hata bütçesinden ne kadar yandı?
2. **Zaman Çizelgesi (Timeline):** Tespit, müdahale ve çözüm adımları (dakika dakika).
3. **Katkıda Bulunan Faktörler (Contributing Factors):** Tek bir "kök neden" değil, arızayı mümkün kılan sistemik faktörler zinciri.
4. **Ne İyi Gitti / Ne Kötü Gitti:** Hangi alarmlar, runbook'lar veya rollback mekanizmaları hayat kurtardı?
5. **Sahibi ve Tarihi Belli Aksiyon Maddeleri:** *"Daha dikkatli olunacak"* bir aksiyon maddesi değildir! *"CI pipeline'ına schema migration linter'ı eklenecek — Sahip: @ayse — Tarih: 15 Ocak"* gerçek bir aksiyon maddesidir.

> **Mühendis Notu (2027'de AI Scribe):** 2027'de birçok ekipte Scribe rolünü bir **AI Incident Scribe** (Slack/Teams + OTel trace entegrasyonlu ajan) destekliyor. Savaş odasındaki mesajları, çalıştırılan rollback komutlarını ve metrik grafiklerini gerçek zamanlı derleyip olay bitiminde ilk Postmortem taslağını 30 saniyede çıkarıyor. Ama unutma: Sistemik nedenleri tartışmak ve kültürel öğrenmeyi gerçekleştirmek hâlâ %100 insanların işidir.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Incident Commander'ın Klavyeye Dalması:** En kıdemli mühendis hem IC olup hem de log kazmaya başlarsa, kimse saati takip etmez, kimse müşteri iletişimini güncellemez ve ekip tünel görüşüne girer. IC sadece yönetir; teknik işi Ops Lead'e delege eder.
2. **"Daha Dikkatli Olacağız" Postmortem'leri:** Aksiyon listesinde sadece "PR'ları daha dikkatli inceleyelim" yazıyorsa aynı kesintiyi 3 ay sonra tekrar yaşayacağınız garantidir. İnsan dikkatine değil, **otomasyona** (test, linter, canary, circuit breaker) yatırım yap.
3. **Aksiyon Maddelerinin Backlog'da Çürümesi:** Postmortem yazılır, alkışlanır ve çıkarılan 6 iyileştirme bileti Jira'nın karanlık derinliklerinde unutulur. SEV1/SEV2 aksiyon maddeleri en yüksek öncelikle (P1) bir sonraki sprinte girmelidir.
4. **Sadece Büyük Felaketlerde Postmortem Yazmak:** "Az kalsın patlıyordu ama son anda yakaladık" (Near-Miss) anları altın değerindedir. Müşteri etkilenmeden yakalanan ciddi tehlikeler için de kısa birer mini-postmortem yazmak sistemi ucuza güçlendirir.

## Özet ve Altın Kurallar

* **Krizde hiyerarşi hayat kurtarır:** IC, Ops, Comms ve Scribe rollerini önceden tanımla; tek bir ses karar versin.
* **Önce kanamayı durdur (Mitigate First):** Rollback ve feature flag kapatma, kriz anında canlı debug yapmaktan her zaman daha hızlı ve güvenlidir.
* **İnsan hatası kök neden değildir, belirtidir:** Suçlayıcı olmayan (Blameless) kültür kur; kişileri değil, o hataya izin veren sistem eksiklerini onar.
* **Aksiyon olmadan postmortem sadece hikâyedir:** Her aksiyon maddesinin tek bir sahibi, net bir teslim tarihi ve ölçülebilir bir teknik çıktısı olmalıdır.

## Pratik Görev

Ekibinin bir sonraki gerçek kesintiye hazır olup olmadığını bu hafta 30 dakikalık bir masa başı tatbikatla (Tabletop Exercise) test et:

1. Hayali bir SEV1 senaryosu seç (örneğin: *"Ders 1'deki ödeme servisinin bağlandığı PostgreSQL birincil düğümü aniden yanıt vermeyi kesti ve hata oranı %45'e fırladı"*).
2. Ekip içinde o anlık **IC, Ops Lead, Comms Lead ve Scribe** rollerini dağıt ve 15 dakika boyunca gerçek bir Slack kanalında simülasyon yap.
3. Yukarıdaki `IncidentLifecycleService` tasarımına bir `exportMarkdownPostmortem(UUID incidentId)` metodu ekleyerek tüm `TimelineEvent` kayıtlarından otomatik Postmortem taslağı üreten kodu yaz. Bir sonraki ve bu bölümün son dersinde, bu krizlerin sürpriz olmaktan çıkması için sistemimizi kontrollü olarak kendimizin bozduğu **Kaos Mühendisliği ve Felaket Kurtarma (DR)** dünyasına giriyoruz!

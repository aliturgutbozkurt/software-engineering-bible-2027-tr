# Bölüm 26 — Ders 3: MVP, MLP ve Doğru Kapsam Yönetimi (Scope Creep ile Baş Etme)

Yazılım mühendisliği tarihinin en pahalı üç kelimesi hangisidir, biliyor musun? **"Hazır el atmışken..."**

Her şey masum bir 2 haftalık projeyle başlar: *"Hastalar randevularını unutuyor, 24 saat önce basit bir hatırlatma SMS'i atalım."* Üçüncü gün bir paydaş gelir: *"Hazır el atmışken WhatsApp da ekleyelim mi?"* Beşinci gün tasarımcı sorar: *"Kullanıcılar hatırlatma saatini kendileri seçebilsin, bir de özel şablon editörü koyalım."* Yedinci gün ekipten bir mühendis gözleri parlayarak atılır: *"Bu kadar bildirim kanalı olacaksa gelin bunu ayrı bir mikroservis yapalım, araya Kafka koyalım, geleceğe hazır olsun!"*

Sonuç? 2 haftalık iş 3,5 aya uzar. Canlıya çıktığınızda ise Ders 2'de konuştuğumuz gibi veriye bakarsınız: Kullanıcıların %94'ü şablon editörünü hiç açmamış, sadece 24 saat önceki o basit SMS'i istiyormuş. İşte **Scope Creep (Kapsam Kayması)** tam olarak böyle sessizce, hep iyi niyetli fikirlerin sırtında içeri sızar.

## MVP'den MLP'ye: 2027'de 'Çalışıyor İşte' Artık Yetmiyor

Yıllarca **MVP (Minimum Viable Product — En Yalın Uygulanabilir Ürün)** kavramı yanlış anlaşıldı. Pek çok ekip MVP'yi "yarım yamalak, hatalı, çirkin ama teknik olarak çalışan ilk sürüm" sandı. 2027 dünyasında bu artık intihardır; çünkü kullanıcıların alternatifi bol ve sabrı sıfır.

Bu yüzden modern ürün ekipleri artık **MLP (Minimum Lovable Product — En Yalın Sevilebilir Ürün)** hedefiyle çalışır. Fark şudur: Kapsam yine **jilet gibi dardır**, ama seçtiğin o tek işi **kusursuz, hızlı ve keyifli** yaparsın. Geniş ama bozuk bir ürün yerine, dar ama sevilen bir ürün çıkarırsın.

| Aşama | Temel Amaç | Kapsam | Teknik & UX Kalitesi | Ne Zaman Seçilir? |
| :--- | :--- | :--- | :--- | :--- |
| **Prototip / PoC** | Fikrin veya teknolojinin mümkün olduğunu görmek | Tek akış, sahte veri | Atılabilir (throwaway) | Riskli bir entegrasyon veya UI fikrini 1–2 günde sınarken |
| **MVP** | "Kullanıcı bunu gerçekten istiyor mu?" hipotezini doğrulamak | Sadece çekirdek problem | Temel işlevsellik, hızlı öğrenme | Sıfırdan yeni bir iş fikrini veya B2B iş akışını denerken |
| **MLP** | İlk kullanıcıları ürüne âşık etmek ve tutundurmak (retention) | Dar ama uçtan uca tamamlanmış | Yüksek hız, pürüzsüz UX, temiz sınırlar | Rekabetin yüksek olduğu pazarlarda ilk canlı lansmanda |
| **Olgun Ürün** | Ölçeklenmek ve farklı segmentleri kazanmak | Geniş, özelleştirilebilir | Yüksek erişilebilirlik, tam otomasyon | Ürün-Pazar Uyumu (PMF) kanıtlandıktan sonra |

> **Altın Kural:** Kapsamı daraltmak, kaliteden ödün vermek değildir. Kullanıcıya "10 özellikli ama 7'si bozuk bir panel" yerine, "en büyük acısını 5 saniyede çözen 1 özellikli tertemiz bir ekran" sunmak her zaman kazanır.

## Dikey Dilimleme (Vertical Slicing) ve Scope Creep'e Karşı Kalkan

Kapsamı kontrol altında tutmanın en etkili yolu işi **yatay (katman bazlı)** değil, **dikey (değer bazlı)** dilimlemektir. Yatay dilimlemede ilk hafta sadece veritabanı tabloları, ikinci hafta tüm REST API'ler, üçüncü hafta tüm frontend yazılır — yani 4. haftanın sonuna kadar elinde **çalışan hiçbir şey** yoktur. Dikey dilimlemede ise ilk 3 günde uçtan uca çalışan, test edilebilir bir değer dilimi çıkarırsın:

```text
  YATAY DİLİMLEME (Tuzak)              DİKEY DİLİMLEME (MLP Yaklaşımı)
  ────────────────────────             ───────────────────────────────
  Hafta 1: [ Tüm DB Şemaları ]         Dilim 1 (Gün 1-3):  [DB + API + SMS] -> CANLIDA!
  Hafta 2: [ Tüm Backend API ]         Dilim 2 (Gün 4-6):  [İptal Linki   ] -> ÖLÇÜLDÜ!
  Hafta 3: [ Tüm Frontend UI ]         Dilim 3 (Faz 2  ):  [WhatsApp Kanalı] -> GEREKİRSE!
  (4. haftaya kadar 0 değer!)          (3. günden itibaren gerçek kullanıcı geri bildirimi!)
```

2027'de Scope Creep'in yepyeni ve çok sinsi bir türü daha var: **AI-Accelerated Bloat (Yapay Zekâ Destekli Şişkinlik).** Agentic Coding araçları sayesinde artık "buna bir de CSV import, özel tema ve 5 farklı rol yetkisi ekle" demek dakikalar sürüyor. Ama unutma: **Kod yazmanın maliyeti düştü; o kodu okumanın, test etmenin, güvenli tutmanın ve 2 yıl boyunca bakımını yapmanın maliyeti düşmedi.** Yazmadığın kod, sıfır bug'lı ve sıfır bakım maliyetli tek koddur.

## Kapsamı Kodla Korumak: Evrimsel Mimari ve Spring Modulith

Peki bir mühendis olarak hem MLP'yi 3 günde canlıya alıp hem de ürün tutarsa sistemi çöpe atmadan nasıl büyüteceksin? Sır, **çift yönlü kapılarla (geri dönülebilir kararlar)** **tek yönlü kapıları (geri dönmesi pahalı kararlar)** ayırmaktır.

İlk sürümde Kafka kümesi ve 4 ayrı mikroservis kurmak erken optimizasyondur. Bunun yerine **Spring Boot 3.4+/4.0 + Spring Modulith** yaklaşımıyla temiz bir arayüz (*Port*) ve domain olayı tanımla. MLP'de basit ve senkron (veya Virtual Threads üzerinde hafif asenkron) tek bir kanal çalıştır; ürün gerçekten tutar ve WhatsApp/Push/Kafka gerekirse, çekirdek domain koduna tek satır dokunmadan yeni adaptörü tak:

```java
package com.bible.reminder;

import org.springframework.context.ApplicationEventPublisher;
import org.springframework.modulith.events.ApplicationModuleListener;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.UUID;

// 1. Çekirdek Domain Olayı — Kanaldan (SMS/WhatsApp/Kafka) tamamen bağımsız
public record AppointmentReminderDue(
        UUID appointmentId,
        String maskedPhone,
        Instant appointmentTime
) {}

// 2. Temiz Sınır (Port) — V1'de tek implementasyon, V2'de genişletmeye açık
public interface ReminderChannel {
    void send(AppointmentReminderDue event);
}

// 3. MLP Implementasyonu (V1): Sadece SMS, sıfır gereksiz soyutlama
@Component
class SmsReminderChannel implements ReminderChannel {
    @Override
    public void send(AppointmentReminderDue event) {
        // Sadece mevcut SMS sağlayıcısına HTTP çağrısı (Resilience4j retry ile)
        // Şablon editörü yok, kural motoru yok, Kafka yok — ama kaya gibi sağlam!
    }
}

// 4. Spring Modulith Listener: Yarın Kafka'ya geçmek istersen sadece burası değişir
@Service
class ReminderDispatcher {

    private final ReminderChannel channel;

    ReminderDispatcher(ReminderChannel channel) {
        this.channel = channel;
    }

    @ApplicationModuleListener
    void onReminderDue(AppointmentReminderDue event) {
        channel.send(event);
    }
}
```

Bu tasarımın güzelliğine bak: `AppointmentReminderDue` kaydı ve `ReminderChannel` arayüzü, sana 3 günde tertemiz bir MLP teslim etme hızı verirken, 6 ay sonra 100 kat trafiğe çıktığında sistemi yeniden yazmadan evrimleştirme özgürlüğü tanır.

> **Mühendis Notu:** "MVP yazıyoruz, o yüzden çöp kod yazabiliriz" sektörde en sık duyulan efsanedir. MVP'de **kapsamdan (özellik sayısından)** kısarsın, **temiz sınırlardan** değil. Modüler ve dar kapsamlı kod hızlıdır; spagetti kod ise sadece ilk 48 saat hızlı görünür, 3. haftada tüm ekibi kilitler.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Yanlış Şekilde "Hayır" Demek:** Bir paydaş yeni bir istek getirdiğinde *"Hayır, kapsam dışı, yapmıyoruz"* demek duvar örer. Bunun yerine **takas (trade-off) çerçevesi** kullan: *"Harika fikir! Bunu şimdi eklersek lansman 8 gün kayar ya da şu özelliği çıkarmamız gerekir. Önce mevcut haliyle çıkıp kullanıcı tepkisini görelim, bunu Faz 2'nin en üstüne koyalım mı?"* Kararı veriye ve maliyete dayandırdığında paydaşlar seni engelleyici değil, stratejik ortak olarak görür.
2. **Mühendis Kaynaklı Scope Creep:** En tehlikeli kapsam kayması bazen PM'den değil, doğrudan bizden gelir. *"Hazır bu tabloya dokunmuşken tüm eski sorguları da refactor edeyim"* veya *"Belki bir gün çoklu para birimi gerekir diye şimdiden kur dönüşüm motoru yazayım"* dürtüsünü dizginle. Ders 1'de gördüğümüz gibi, henüz doğrulanmamış bir hipotez için geleceğe yatırım yapmak israftır.
3. **Sonsuz MVP Sendromu:** MVP'nin amacı öğrenmektir. Ders 2'deki metrikler ürünün tuttuğunu kanıtladığı halde geçici çözümleri (örneğin manuel cron işlerini, eksik izlemeyi) kalıcı bırakıp üstüne sürekli yeni özellik yığarsan, birkaç çeyrek sonra her deploy'da kırılan kırılgan bir yapıya mahkûm olursun.

## Özet ve Altın Kurallar

- **MVP değil, MLP hedefle:** Kapsamı acımasızca daralt, ama o dar kapsamda kullanıcıyı mutlu eden temiz ve pürüzsüz bir deneyim sun.
- **Dikey dilimle:** Haftalarca gizli kalan katmanlar yerine, her birkaç günde bir uçtan uca çalışan ve ölçülebilir değer dilimleri çıkar.
- **AI çağında YAGNI daha da kritik:** Ajanların 5 dakikada üretebildiği her gereksiz özellik, ekibin omuzlarına yıllarca sürecek bakım borcu bindirir.
- **Takas (trade-off) diliyle yönet:** Scope Creep'e karşı "hayır" demek yerine zaman, risk ve öncelik takasını masaya koy.
- **Sınırları temiz, implementasyonu yalın tut:** Spring Modulith ve basit arayüzlerle hem bugün hızlı çık hem de yarın gerekirse güvenle ölçeklen.

## Pratik Görev

PM'in senden şu özelliği istiyor: **`"Kullanıcılarımız için gelişmiş bir 'Raporlama ve Analitik Merkezi' yapalım: 12 farklı grafik, PDF/Excel/CSV export, zamanlanmış haftalık e-posta gönderimi, özel SQL filtre oluşturucu ve rol bazlı paylaşım olsun."`** Hedef süre: 3 hafta.

1. **MLP Dilimleme:** Bu devasa isteği 3 haftada bitirilemeyecek bir "hayal" olmaktan çıkarıp, **5 iş gününde canlıya çıkabilecek 1. Dikey Dilime (MLP)** indirge. Neyi içeride bıraktığını ve neleri **Faz 2**'ye ertelediğini kısa gerekçeleriyle bir Markdown tablosunda listele.
2. **Trade-off Mesajı:** PM'e Slack üzerinden göndereceğin, yapıcı ve iş değeri odaklı 4–5 cümlelik kapsam önerisi mesajını yaz.
3. **Evrimsel Kod Sınırı:** Spring Boot + Java 21+ kullanarak, MLP'de sadece tek bir raporu (`MonthlySummaryReport`) üreten ama Faz 2'de yeni rapor türleri eklendiğinde mevcut kodu değiştirmeden genişleyebilen bir `sealed interface` veya `ReportGenerator` port/adaptör iskeleti tasarla.

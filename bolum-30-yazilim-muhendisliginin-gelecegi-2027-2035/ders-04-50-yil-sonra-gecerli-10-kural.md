# Bölüm 30 — Ders 4: Değişmeyen Mühendislik İlkeleri: 50 Yıl Sonra Bile Geçerli Olacak 10 Kural

1975 yılında Fred Brooks'un yazdığı *The Mythical Man-Month* kitabını veya David Parnas'ın 1972'deki modülerlik makalesini bugün elinize alıp okuduğunuzda tuhaf bir ürperti hissedersiniz. Ortada ne Kubernetes vardı, ne Spring Boot, ne PostgreSQL, ne de yapay zekâ ajanları. Ama adamlar bundan elli yıl önce, bizim dün Slack'te hararetle tartıştığımız sorunların kelimesi kelimesine aynısını yazmışlar!

Neden? Çünkü kütüphaneler, framework'ler ve bulut servisleri kelebek ömürlüdür; ama **bilgisayar biliminin matematiği, ışık hızı fiziği ve insan beyninin bilişsel sınırları** değişmez. Ders 3'te geleceğin parıltılı teknolojilerini ayıkladık. Şimdi tam tersi bir egzersiz yapalım: 2077 yılına ışınlanalım. Belki o gün kodun %95'ini otonom ajanlar yazacak, belki veri merkezleri yörüngede dönecek. Yine de bir yazılım sisteminin ayakta kalmasını sağlayacak **10 değişmeyen yasa** hiç yerinden oynamayacak.

## Mimari ve Tasarımın 5 Zamansız Yasası (Kurallar 1–5)

1. **Karmaşıklık yok edilmez, sadece taşınır (Tesler Yasası):** Bir iş problemi doğası gereği karmaşıksa, onu sihirli bir framework ile buharlaştıramazsın. Ya kullanıcıya yüklersin ya koda ya da operasyon ekibine. İyi mühendislik, karmaşıklığı en kolay yönetilebilecek sınıra (örneğin bir Spring Modulith modülüne) hapsetmektir.
2. **Geçersiz durumları imkânsız kıl (Make Illegal States Unrepresentable):** Bir ödeme hem "iptal edildi" hem "iade edildi" olamıyorsa, bunu dokümantasyona not düşmek yerine tip sistemiyle imkânsız hale getir. Derleyicinin yakaladığı hata, gece 03:00'te seni uyandırmaz.
3. **Gevşek bağlılık, yüksek uyum (Low Coupling, High Cohesion):** Birlikte değişen şeyler birlikte yaşar, farklı nedenlerle değişen şeyler ayrılır. 1972'de de böyleydi, 2027'de de böyle.
4. **Ağ güvenilmezdir ve ışık hızı sınırlıdır:** Dağıtık sistemlerin temel yanılgıları 2077'de fizik kuralları değişmediği sürece geçerlidir. Her ağ çağrısı zaman aşımına (timeout) uğrayabilir, paketler iki kez gelebilir. Bu yüzden **idempotency** (aynı işlemin tekrarında aynı güvenli sonucu üretme) sonsuza dek zorunludur.
5. **Veri yaşar, kod geçer:** Bugün özenle yazdığın servis 4 yıl sonra yeniden yazılır; ama veritabanındaki müşteri, sipariş ve klinik kayıtların 20 yıl yaşar. Veri modelini ve şema bütünlüğünü daima uygulama kodunun üstünde tut.

> **Altın Kural:** Yeni bir aracı veya framework'ü öğrenirken kendine şu soruyu sor: *"Bu araç 5 yıl sonra tarihe karıştığında, buradan cebimde hangi zamansız prensip kalacak?"* Kariyerini geçici araçlar üzerine değil, kalıcı ilkeler üzerine inşa et.

## Sistemler, İnsanlar ve Operasyonun 5 Zamansız Yasası (Kurallar 6–10)

6. **Her şey bozulur — hata için tasarla (Design for Failure):** Diskler dolar, sertifikalar süresini doldurur, Ders 1'de gördüğümüz gibi LLM'ler halüsinasyon görür. Ders 2'deki AIOps sistemleri bile arızayı yok etmez; sadece toparlanma süresini (MTTR) kısaltır.
7. **Ölçemediğin şeyi iyileştiremezsin:** Tahminle performans ayarı yapmak, gözü kapalı dart atmaktır. OpenTelemetry izleri, Micrometer metrikleri ve JFR (Java Flight Recorder) profilleri sistemin duyularıdır.
8. **Kod makineler için değil, okuyucular için yazılır:** Eskiden "insanlar için yazılır" derdik; 2027'de buna **Agentic Coding araçları** da eklendi. Açık, niyetini belli eden ve sürprizsiz kod; hem 6 ay sonraki seni hem de kod tabanında çalışan AI ajanlarını hatadan korur.
9. **Önce doğru çalıştır, sonra profillenmiş darboğazı hızlandır:** Kanıt olmadan yapılan erken optimizasyon, koda gereksiz karmaşıklık enjekte etmenin en kibar yoludur.
10. **Gümüş kurşun yoktur — her karar bir ödünleşimdir (Trade-off):** "En iyi mimari" diye bir şey yoktur. Sadece elindeki ekip, bütçe, gecikme hedefi ve yasal kısıtlar altında **en az can yakan ödünleşim** vardır.

Bu ilkelerin çağlar boyunca sadece kılık değiştirdiğini şu tabloda netçe görebilirsin:

| Zamansız İlke | 1977'deki Karşılığı | 2027'deki Karşılığı | 2077'de Neden Hâlâ Geçerli? |
| :--- | :--- | :--- | :--- |
| **Gevşek Bağlılık** | Alt programlar ve modül arayüzleri | Spring Modulith, Hexagonal Port/Adapter | Değişim hızını yönetmenin tek yolu sınır çizmektir |
| **Ağ Güvenilmezdir** | Seri hat protokolleri, retry sayaçları | Resilience4j, HTTP/3, Idempotency Keys | Işık hızı ve fiziksel arızalar müzakere edilemez |
| **Geçersiz Durumu Engelle** | Pascal/Ada güçlü tip tanımları | Java 25 `record`, `sealed interface` | İnsan ve AI hatalarını en ucuz yakalayan yer derleyicidir |
| **Ölçmeden İyileştirme** | CPU zaman paylaşımı istatistikleri | OpenTelemetry, Micrometer, FinOps panoları | Sezgi karmaşık sistemlerde her zaman yanılır |
| **Hata İçin Tasarla** | Yedekli donanım, checkpoint dosyaları | Circuit Breaker, AIOps, Canary Rollback | Entropi her zaman artar; sistemler mutlaka bozulur |

## Zamansız İlkeleri Modern Java 25 Kodunda Görmek

Kurallar 2 (geçersiz durumu imkânsız kıl), 4 (idempotency) ve 8'i (açık niyet) tek bir modern Spring Boot bileşeninde birleştirelim. Bu kodu 2035'te açıp okuyan bir mühendis (veya yapay zekâ ajanı), tek bir yorum satırına bile ihtiyaç duymadan sistemin tüm değişmezlerini anlar:

```java
package com.bible.principles.payment;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.Currency;
import java.util.Objects;

// Kural 2: Geçersiz bir ödeme komutu bellekte ASLA var olamaz (Compact Constructor)
public record PaymentCommand(
        String idempotencyKey,
        String accountId,
        BigDecimal amount,
        Currency currency
) {
    public PaymentCommand {
        if (idempotencyKey == null || idempotencyKey.isBlank()) {
            throw new IllegalArgumentException("Idempotency anahtarı zorunludur.");
        }
        Objects.requireNonNull(accountId, "Hesap ID boş olamaz.");
        Objects.requireNonNull(currency, "Para birimi boş olamaz.");
        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Ödeme tutarı sıfırdan büyük olmalıdır.");
        }
    }
}

// Kural 2 & 8: Olası tüm sonuçlar kapalı ve açıkça tanımlı (Sealed Interface)
public sealed interface PaymentOutcome {
    record Processed(String transactionId) implements PaymentOutcome {}
    record AlreadyProcessed(String originalTransactionId) implements PaymentOutcome {}
    record InsufficientFunds(String accountId) implements PaymentOutcome {}
}

@Service
public class IdempotentPaymentService {

    private final PaymentLedgerRepository ledger;
    private final AccountBalanceRepository accounts;

    public IdempotentPaymentService(PaymentLedgerRepository ledger, AccountBalanceRepository accounts) {
        this.ledger = ledger;
        this.accounts = accounts;
    }

    @Transactional
    public PaymentOutcome execute(PaymentCommand command) {
        // Kural 4: Ağ koptu ve istemci isteği tekrar gönderdi — müşteriden ikinci kez para çekme!
        var existing = ledger.findByIdempotencyKey(command.idempotencyKey());
        if (existing.isPresent()) {
            return new PaymentOutcome.AlreadyProcessed(existing.get().transactionId());
        }

        // Kural 5: Veri tutarlılığı — atomik bakiye düşümü
        boolean debited = accounts.debitIfSufficient(command.accountId(), command.amount());
        if (!debited) {
            return new PaymentOutcome.InsufficientFunds(command.accountId());
        }

        String txId = ledger.record(command);
        return new PaymentOutcome.Processed(txId);
    }
}
```

Burada hiç büyü yok, moda bir kütüphane yok, gösteriş yok. Sadece 50 yıl önce de doğru olan, 50 yıl sonra da doğru kalacak tertemiz mühendislik var.

> **Mühendis Notu:** 2027'de Agentic Coding araçları saniyeler içinde yüzlerce satır kod üretebiliyor. Ama bir `PaymentCommand` nesnesinin hangi sınır koşullarında geçersiz sayılacağına karar vermek ve idempotency sınırını doğru çizmek hâlâ tamamen kıdemli mühendisin alan bilgisine ve muhakemesine bağlıdır.

## Gerçek Hayatta Ne Zaman Patlar?

Zamansız ilkeler bile yanlış ellerde silaha dönüşebilir:

- **İlkeleri Dogmaya Dönüştürmek:** 3 kişinin kullandığı dahili bir raporlama aracına 12 katmanlı soyutlama, Kafka ve Event Sourcing kurmak, Kural 3'ü uygularken Kural 10'u (ödünleşim) çiğnemektir. Basit problem, basit çözüm ister.
- **Conway Yasasını Unutmak:** Bir organizasyonun iletişim yapısı nasılsa, ürettiği yazılım mimarisi de eninde sonunda ona benzer. Birbirleriyle konuşmayan üç ekibe tek bir paylaşımlı veritabanı dayatırsanız, en zarif modüler tasarım bile altı ayda spagettiye döner.
- **"Sonra Düzeltiriz" Yanılgısı:** Kural 2 ve Kural 5'i (tip güvenliği ve temiz veri şeması) "MVP yetiştiriyoruz" diyerek atlamak, gelecekte her yeni özellikte bileşik faiz ödeyeceğiniz bir borç yaratır.

## Özet ve Altın Kurallar

- **Araçlar eskir, ilkeler bileşik getiri sağlar:** Framework öğrenmek taktik, temel mühendislik ilkelerini içselleştirmek stratejidir.
- **Derleyiciyi ve veritabanını müttefikin yap:** Geçersiz durumları tip sistemiyle (`record`, `sealed interface`), veri bozulmasını ise şema kısıtlarıyla engelle.
- **Ödünleşimi yazıya dök:** Her büyük mimari kararda "neyi kazandık, neyden vazgeçtik?" sorusunu bir ADR (Architecture Decision Record) olarak kaydet.
- **Sadelik cesaret ister:** Karmaşık bir sistem kurmak kolaydır; bir sistemi yıllarca basit ve anlaşılır tutmak gerçek ustalıktır.

## Pratik Görev

Şu an üzerinde çalıştığın projeden (veya açık kaynak bir Spring Boot reposundan) en kritik **1 servis sınıfını** seç ve bu 10 kural süzgecinden geçir:
1. Servisin aldığı girdi parametrelerinde geçersiz bir durum (negatif sayı, boş string, çelişkili flag) oluşturulabiliyor mu? Bunu bir Java `record` compact constructor'ı ile imkânsız hale getir.
2. Servisin dışarıya yaptığı kritik bir çağrı (ödeme, e-posta, webhook) iki kez tetiklenirse ne oluyor? İdempotency koruması yoksa ekle.
3. Bu sınıftaki en önemli tek mimari ödünleşimi (trade-off) 5 satırlık bir `ADR` notu olarak repo'ya ekle.

Artık teknik ve zamansız temelleri tamamladık. Kitabın son dersinde, bu 30 bölümün tamamını sentezleyip **kendi mühendislik pusulanı** çizeceğiz.

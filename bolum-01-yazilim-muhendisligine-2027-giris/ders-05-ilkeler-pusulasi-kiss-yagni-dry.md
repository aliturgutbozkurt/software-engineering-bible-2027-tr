# Bölüm 1 — Ders 5: İlkeler Pusulası: KISS, YAGNI, DRY ve Pragmatik Düşünme

Bir zamanlar günde yalnızca 120 aktif kullanıcısı olan bir girişime danışmanlık yapıyordum. Kodu açtığımda gözlerime inanamadım: 9 ayrı mikroservis, 3 Kafka topic’i, kendi yazdıkları bir "Dinamik Kural Motoru" ve tek bir indirim yüzdesi hesaplamak için 7 sınıf ve 4 arayüzden oluşan `AbstractDiscountStrategyFactoryProvider` hiyerarşisi... Kurucu mühendise neden böyle yaptıklarını sorduğumda gururla cevap verdi: *"Ya bir gün Amazon kadar büyürsek ve 50 farklı indirim türü gerekirse?"* Üç ay sonra şirket nakit sıkıntısından kapandı; çünkü basit bir fatura özelliğini çıkarmak bile 4 hafta sürüyordu.

Ders 1’de erken aşırı mühendislik tuzağına değinmiş, Ders 4’te ise teknik borç ekonomisini incelemiştik. Peki bir mühendis, "yeterince sağlam tasarım" ile "gereksiz karmaşıklık" arasındaki o ince çizgiyi her gün nasıl tutturur? Cevap, dogmalara tapmak değil; elinizde sağlam bir **İlkeler Pusulası** taşımaktır: **KISS, YAGNI, DRY ve Pragmatik Düşünme.**

## Dört İlke, Tek Pusula

Bu ilkeler size ezberlenecek kurallar değil, tasarım anında kendinize soracağınız keskin sorular verir. Ancak dikkat: Her ilke dozu kaçtığında kendi zıddı kadar zararlı hale gelir.

| İlke | Özü (Kısa Soru) | Dozu Kaçarsa Ne Olur? | 2027 Java & Spring Boot Pratiği |
| :--- | :--- | :--- | :--- |
| **KISS** *(Keep It Simple, Stupid)* | "Bunun daha sade bir yolu yok mu?" | Aşırı basitleştirme, güvenlik/hata sınırlarını ihmal | Karmaşık kalıtım yerine `record` + `sealed interface` |
| **YAGNI** *(You Aren't Gonna Need It)* | "Buna gerçekten **bugün** ihtiyacımız var mı?" | Değişime tamamen kapalı, kaskatı tasarım | İlk günden 10 mikroservis yerine **Spring Modulith** |
| **DRY** *(Don't Repeat Yourself)* | "Bu iş kuralının tek bir kaynağı mı var?" | Yanlış soyutlama ve birbirine yapışık modüller | Bilgi tekrarı yok; ama farklı domain DTO’larını ayır |
| **Pragmatizm** | "Bağlamımız neyi gerektiriyor?" | İlkesizlik, "ne olsa gider" yaklaşımı | Ölçülü ödünleşim (trade-off) ve geri dönülebilir kararlar |

> **Altın Kural:** İlkeler **pusuladır, kelepçe değil**. Bir ilkeyi sırf kitapta yazıyor diye körü körüne uygulamak, o ilkenin varoluş amacına ihanet etmektir.

## KISS ve YAGNI: Karmaşıklığı Kökünden Budamak

Java dünyası uzun yıllar "gereksiz soyutlama mühendisliği" ile alay konusu oldu. Neyse ki Java 21–25 LTS ve Spring Boot 3.4+/4.0 ile sade ve ifade gücü yüksek kod yazmak artık çok kolay.

Önce YAGNI ve KISS ihlalinin klasik bir örneğine bakalım — yarın belki lazım olur diye yazılmış dev bir yapı:

```java
// YAGNI + KISS İHLALİ: Sadece 2 indirim türü için 4 dosya ve soyut fabrika!
public interface DiscountStrategy { BigDecimal apply(BigDecimal price, Map<String, Object> ctx); }
public interface DiscountStrategyFactory { DiscountStrategy resolve(String type); }
// ... + Reflection tabanlı kayıt mekanizması + 3 ayrı Bean konfigürasyonu
```

Şimdi aynı ihtiyacı 2027’nin modern Java’sıyla, sıfır gereksiz soyutlama ve tam tip güvenliğiyle yazalım:

```java
public sealed interface DiscountPolicy {
    record Percentage(int percent) implements DiscountPolicy {
        public Percentage {
            if (percent < 0 || percent > 100) {
                throw new IllegalArgumentException("Yüzde 0-100 aralığında olmalıdır");
            }
        }
    }
    record FixedAmount(BigDecimal amount) implements DiscountPolicy {}
    record None() implements DiscountPolicy {}
}

@Service
public class DiscountCalculator {

    public BigDecimal apply(BigDecimal price, DiscountPolicy policy) {
        return switch (policy) {
            case DiscountPolicy.Percentage(int p) ->
                    price.multiply(BigDecimal.valueOf(100 - p))
                         .divide(BigDecimal.valueOf(100), 2, RoundingMode.HALF_UP);
            case DiscountPolicy.FixedAmount(var amt) ->
                    price.subtract(amt).max(BigDecimal.ZERO);
            case DiscountPolicy.None() -> price;
        };
    }
}
```

Bakın ne oldu: `sealed interface` ve pattern matching sayesinde hem yeni bir indirim türü eklendiğinde derleyici sizi uyarır, hem de tek ekranda okunabilen, test etmesi 3 saniye süren tertemiz bir kod elde edersiniz. Yarın gerçekten 15 dinamik kural gerekirse? O gün gelince bunu strateji desenine çevirmek 20 dakikanızı alır.

## DRY Yanılgısı: Yanlış Soyutlama, Kopyadan Pahalıdır

Genç mühendislerin en çok yanlış anladığı ilke **DRY**’dır. DRY, "aynı iki satır kodu asla yan yana görme" demek **değildir**. DRY’ın gerçek tanımı şudur: *Her bir iş bilgisinin (business knowledge) sistemde tek ve yetkili bir temsili olmalıdır.*

Bunu karıştırdığınızda ne olur? Diyelim ki `Order` modülündeki `ShippingAddress` ile `Billing` modülündeki `InvoiceAddress` ilk gün aynı 4 alana (`city`, `district`, `postalCode`, `line1`) sahip. "DRY yapalım!" deyip tek bir `CommonAddress` sınıfında birleştirirseniz, 3 ay sonra fatura adresine `taxOffice` ve `vkn` alanları eklendiğinde kargo servisinizde alakasız alanlar ve `if (isBilling)` dalları patlamaya başlar.

```text
  SOYUTLAMA KARAR PUSULASI (Üç Kuralı — Rule of Three)

  Benzer kod 1. kez yazıldı ──▶ Sade bırak (KISS)
              │
  Benzer kod 2. kez yazıldı ──▶ Sadece benzer mi, yoksa AYNI iş kuralı mı?
              │                  ├─ Farklı domain/nedenle değişir ──▶ AYRI TUT!
              │                  └─ Aynı iş kuralı ──▶ Şimdilik izle
              ▼
  Benzer kod 3. kez yazıldı ──▶ Artık örüntü net! Temiz bir soyutlama çıkar (DRY)
```

> **Mühendis Notu:** Sandi Metz’in ölümsüz sözünü monitörünüzün köşesine yapıştırın: **"Kopya kod, yanlış soyutlamadan çok daha ucuzdur."** 2027’de AI ajanlarına "şu iki servisi DRY yap" dediğinizde, farklı domain’leri tehlikeli biçimde tek bir ortak sınıfa yapıştırabilirler; bu yüzden sınırları korumak sizin görevinizdir.

## Pragmatik Düşünme: Geri Dönülebilir Kararlar

Pragmatik bir 2027 mühendisi her kararı iki kategoriye ayırır:
- **Tek Yönlü Kapılar (Geri dönüşü zor):** Veritabanı şema mimarisi, public API sözleşmesi, güvenlik/kimlik doğrulama protokolü (örneğin Passkeys / OAuth 2.1 seçimi). Burada derinlemesine düşünür ve özen gösterirsiniz.
- **Çift Yönlü Kapılar (Geri dönüşü kolay):** İç sınıf yapısı, bir yardımcı metodun yeri, yerel önbellek stratejisi. Burada saatlerce tartışmak yerine en basit çözümü (KISS) seçer, ilerlersiniz.

## Sık Yapılan Hatalar ve Tuzaklar

- **Özgeçmiş Odaklı Geliştirme (Resume-Driven Development):** Projenin ihtiyacı olmadığı halde "CV’mde dursun" diye basit bir Spring Boot uygulamasını event-sourced mikroservis labirentine çevirmek.
- **Dogmatik DRY Takıntısı:** Birbirinden bağımsız iki modülün DTO’larını sırf alan isimleri aynı diye ortak bir `common-lib` paketine tıkıp tüm ekibi birbirine kilitlemek.
- **KISS’i "Temiz Kod Yazmama" Bahanesi Yapmak:** Sadelik, 600 satırlık tek bir spagetti metot yazmak değildir. Sadelik, gereksiz parçaları çıkardıktan sonra geriye kalan **net ve berrak** tasarımdır.
- **AI Ajanına "En Genişletilebilir Tasarımı Yap" Demek:** LLM’ler bu prompt’u duyduğunda gereksiz arayüzler, generic fabrikalar ve soyut sınıflarla dolu devasa bir mimari üretmeye bayılır. Ajanı her zaman *"En sade, doğrudan ve YAGNI uyumlu çözümü yaz"* diye kısıtlayın.

## Özet ve Altın Kurallar

- **Sadelik ustalık gerektirir:** Karmaşık kod yazmak kolaydır; karmaşık bir problemi sade bir Java/Spring Boot tasarımına indirgemek gerçek mühendisliktir.
- **Bugünün problemini çözün, yarının hayaletlerini değil:** YAGNI sizi hem zamandan hem de bakım kâbusundan kurtarır.
- **DRY, satırları değil bilgiyi tekilleştirir:** Farklı nedenlerle değişen domain modellerini birbirine bağlamayın; "Üç Kuralı"nı uygulayın.
- **Pragmatik olun:** Tek yönlü kararlara zaman ayırın, çift yönlü kararlarda en basit yoldan ilerleyin.

## Pratik Görev

Bölüm 1’i bitirirken elinizdeki bir projede (veya açık kaynak bir Spring Boot reposunda) **15 dakikalık bir "Sadeleştirme Denetimi"** yapın:

1. Yalnızca **tek bir implementasyonu** olan ama yine de ayrı bir `Interface` + `Impl` ikilisi olarak tutulmuş 2 sınıf bulun ve *"Bu arayüz gerçekten test/polimorfizm için gerekli mi, yoksa alışkanlık mı?"* diye sorgulayın.
2. İki farklı modülün gereksiz yere paylaştığı bir ortak DTO veya yardımcı sınıf varsa, gelecekte ayrışma riskini not alın.
3. Karmaşık `if-else` zinciri içeren küçük bir iş kuralını modern Java `sealed interface` ve `switch` pattern matching kullanarak sadeleştirip birim testiyle doğrulayın.

Tebrikler! **Bölüm 1**’i tamamladınız. Artık sadece kod yazan biri değil; zamanı, yapay zekâyı, değer akışını, teknik borç ekonomisini ve mühendislik ilkelerini bir bütün olarak gören bir **2027 Yazılım Mühendisi** zihniyetine sahipsiniz. Sıradaki bölümde bu temelin üzerine taş gibi mimari ve sistem tasarımı inşa edeceğiz.

# Bölüm 26 — Ders 5: Tasarımcılar ve Ürün Yöneticileriyle Süper İşbirliği

Çoğu yazılım şirketinde her sprint sessiz bir trajedi yaşanır. Adı: **Bayrak Yarışı (Handoff) Modeli.**

Önce Ürün Yöneticisi (PM) iki hafta odasına kapanır, 15 sayfalık bir PRD yazar ve duvarın üstünden Tasarımcıya fırlatır. Tasarımcı iki hafta boyunca Figma'da piksel mükemmelliğinde ekranlar çizer ve duvarın üstünden Mühendise fırlatır. Mühendis Figma dosyasını açar, 30 saniye bakar ve o meşhur cümleyi kurar: *"Bu ekrandaki canlı çapraz filtreleme bizim 80 milyon satırlık tabloda 14 saniye sürer, teknik olarak imkânsız!"*

Dört hafta çöpe gitti. PM sinirli, tasarımcı kırgın, mühendis yorgun. Oysa mühendis en başta sadece **20 dakika** o masada olsaydı, teknik kısıtı erken söyleyip çok daha hızlı ve şık bir deneyime kapı açacaktı. Bölüm 26'yı kapatırken, Ders 1–4'te kurduğumuz tüm ürün odaklı kasları ekibe yayacak o son halkaya geliyoruz: **Tasarımcılar ve PM'lerle süper işbirliği.**

## Duvarları Yıkmak: 'Bayrak Yarışı'ndan 'Product Trio'ya

Yüksek performanslı ürün ekiplerinde kararlar tek başına alınmaz; **Product Trio (Üçlü Ürün Takımı)** birlikte keşfeder:

- **Ürün Yöneticisi (PM):** İş değeri ve stratejiyi sahiplenir (*"Bu şirket için neden değerli?"*).
- **Ürün Tasarımcısı:** Kullanılabilirlik ve kullanıcı deneyimini sahiplenir (*"Kullanıcı bunu nasıl zahmetsizce çözer?"*).
- **Mühendis (Sen):** Fizibiliteyi, maliyeti ve teknik kaldıracı sahiplenir (*"Bunu en akıllı, en ucuz ve en sağlam nasıl inşa ederiz?"*).

```text
  ESKİ MODEL: BAYRAK YARIŞI (Duvarın Üstünden Fırlat)
  [PM] ──(PRD)──▶ [Tasarımcı] ──(Figma)──▶ [Mühendis] ──▶ "İmkânsız!" ──▶ BAŞA DÖN

  MODERN MODEL: PRODUCT TRIO (Erken ve Sürekli İşbirliği)
                 [ Ürün Yöneticisi ]
                  ╱               ╲
          Değer & Hedef       Fizibilite & Maliyet
                ╱                   ╲
       [ Tasarımcı ] ◀─────────▶ [ Mühendis ]
              Deneyim & Kenar Durumları
```

Günlük hayatta bu farkın iletişime nasıl yansıdığına bakalım:

| Günlük Senaryo | Klasik Refleks (Duvar Örer) | Süper İşbirlikçi Refleks (Köprü Kurar) |
| :--- | :--- | :--- |
| **Ağır bir Figma tasarımı geldi** | "Bu performanslı olmaz, yapamayız." | "Canlı arama 5 gün sürer; 300ms debounce + son aramalarla %95 aynı hissi 1 günde çıkaralım mı?" |
| **Eksik hata / boş ekranlar** | Kendi kafasına göre düz gri metin koyar, haber vermez. | Tasarımcıya yazar: "Boş liste, ağ kopması ve yetki hatası için 3 küçük durum eksik; 10 dk bakalım mı?" |
| **PM acil değişiklik istedi** | "Sprint kilitli, gelecek sprinte atın." | Ders 3'teki gibi takas sunar: "Bunu alabiliriz ama X işini 3 gün kaydırır; hangisi daha kritik?" |
| **Teknik borç / risk anlatımı** | "Distributed lock race condition yaratıyor." | "İki kişi aynı faturayı aynı saniyede onaylarsa çift ödeme olur; 1 günlük kilitleme koruması şart." |

> **Altın Kural:** Tasarımcıya "Bunu yapamayız" demek yaratıcılığı öldürür; *"Bu yaklaşım 6 gün sürer ama şu iki teknik alternatifle benzer kullanıcı hissini 1 günde yakalayabiliriz"* demek seni ekibin en çok aranan stratejik ortağı yapar.

## Mühendisin UX'e Süper Gücü: Kenar Durumları ve Hata Sözleşmeleri

Tasarımcılar doğası gereği önce **Mutlu Yolu (Happy Path)** tasarlar: Veri hızla gelir, liste doludur, ödeme onaylanır. Mühendisler ise doğası gereği **Kenar Durumlarını (Edge Cases)** görür: API zaman aşımına uğrarsa ne olacak? Kullanıcının adı 90 karakterse? Aynı anda iki sekmeden işlem yaparsa?

İşte bu yüzden bir mühendisin Figma aşamasında masada olması altın değerindedir. Daha da önemlisi: **Backend API tasarımın, kullanıcı deneyiminin görünmeyen yarısıdır.**

Eğer Spring Boot servisin bir hata durumunda sadece `400 Bad Request` ve `"Validation failed"` dönüyorsa, tasarımcının saatlerce uğraştığı o empatik arayüz yerle bir olur. Bunun yerine 2027'de standartlaşan **RFC 9457 (`ProblemDetail`)** sözleşmesini Spring Boot 3.4+/4.0 ile kullanarak frontend ve tasarım ekibine **aksiyon alınabilir, makine tarafından okunabilir** hata yanıtları sunabilirsin:

```java
package com.bible.api.error;

import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.net.URI;
import java.util.Map;

// Domain hatası: Sadece teknik sebep değil, UX aksiyon ipucu da taşır
public sealed interface CheckoutFailure permits
        CheckoutFailure.CardDeclined,
        CheckoutFailure.PriceChanged {

    record CardDeclined(String bankCode, boolean retryable) implements CheckoutFailure {}
    record PriceChanged(String oldPrice, String newPrice) implements CheckoutFailure {}
}

public class CheckoutDomainException extends RuntimeException {
    private final CheckoutFailure failure;
    public CheckoutDomainException(CheckoutFailure failure) { this.failure = failure; }
    public CheckoutFailure failure() { return failure; }
}

@RestControllerAdvice
public class UxFriendlyExceptionHandler {

    @ExceptionHandler(CheckoutDomainException.class)
    public ProblemDetail handleCheckoutFailure(CheckoutDomainException ex) {
        return switch (ex.failure()) {
            case CheckoutFailure.CardDeclined(var bankCode, var retryable) -> {
                var pd = ProblemDetail.forStatusAndDetail(
                        HttpStatus.PAYMENT_REQUIRED,
                        "Kartınız işlemi onaylamadı. Başka bir kart deneyebilir veya bankanızla görüşebilirsiniz."
                );
                pd.setType(URI.create("https://api.bible.dev/errors/card-declined"));
                pd.setTitle("Ödeme Onaylanmadı");
                // Tasarımcı ve Frontend bu standart alanlarla doğru UI aksiyonunu çizer
                pd.setProperty("errorCode", "CARD_DECLINED");
                pd.setProperty("retryable", retryable);
                pd.setProperty("suggestedAction", retryable ? "RETRY_OR_SWITCH_CARD" : "CONTACT_BANK");
                yield pd;
            }
            case CheckoutFailure.PriceChanged(var oldPrice, var newPrice) -> {
                var pd = ProblemDetail.forStatusAndDetail(
                        HttpStatus.CONFLICT,
                        "Sepetinizdeki ürünün fiyatı güncellendi. Yeni tutarı onaylayarak devam edebilirsiniz."
                );
                pd.setType(URI.create("https://api.bible.dev/errors/price-changed"));
                pd.setTitle("Fiyat Güncellendi");
                pd.setProperty("errorCode", "PRICE_CHANGED");
                pd.setProperty("meta", Map.of("oldPrice", oldPrice, "newPrice", newPrice));
                pd.setProperty("suggestedAction", "CONFIRM_NEW_PRICE");
                yield pd;
            }
        };
    }
}
```

Bak bu kodda ne oldu: `PriceChanged` hatası geldiğinde frontend sadece kırmızı bir "Hata oluştu!" kutusu göstermek zorunda kalmıyor; `oldPrice`, `newPrice` ve `suggestedAction: "CONFIRM_NEW_PRICE"` alanlarını okuyarak tasarımcının hazırladığı **"Fiyat güncellendi, yeni tutarla onayla"** kartını pürüzsüzce ekrana basıyor. İşte backend mühendisinin UX'e ve dönüşüm oranına doğrudan katkısı budur!

## 2027'de Ortak Prototipleme ve 'İnsan Dili'

2027'de Agentic Coding ve Figma Code Connect/MCP entegrasyonları sayesinde işbirliği bir seviye daha atladı: Artık statik ekran görüntüleri üzerinde üç gün boyunca "acaba bu liste kaydırılırken nasıl hissettirir?" diye tartışmak zorunda değilsin. Bir tasarımcıyla **30 dakika yan yana oturup** canlı, tıklanabilir bir prototip ayağa kaldırmak, 50 yorumluk bir Jira tartışmasından çok daha net cevaplar verir.

Ayrıca iletişimde **jargon filtresi** kullanmayı alışkanlık haline getir. PM'e *"PostgreSQL'de optimistic locking çakışması oluyor"* demek yerine *"İki yönetici aynı anda aynı randevuyu düzenlerse, ikinci kişiye 'Kayıt güncellendi, sayfayı yenile' uyarısı göstermeliyiz"* de. Teknik derinliğini saklama; sadece karşı tarafın karar alabileceği dile çevir.

> **Mühendis Notu:** Bir özelliğin canlıya alınmasından 10 dakika önce tasarımcıyla birlikte staging ortamında **5 dakikalık bir "Design QA" (Görsel ve Akış Kontrolü)** yap. Küçük bir hizalama kaymasını veya eksik bir yüklenme animasyonunu o 5 dakikada yakalamak, ekibin birbirine duyduğu saygıyı ve ürün kalitesini olağanüstü artırır.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Sessizce Tasarımı Değiştirmek:** Figma'daki bir detayı zor bulup tasarımcıya haber vermeden kendi kafana göre basitleştirip canlıya almak, ekip içi güveni bir gecede tüketir. Değiştirmeden önce 2 dakikalık bir mesaj at; çoğu zaman tasarımcı daha da iyi bir kısayol bulur.
2. **"Ben Backendçiyim, UX Beni İlgilendirmez" Kibri:** Bölüm 26 boyunca gördüğümüz gibi, kullanıcının anlamadığı, hata mesajından korkup kaçtığı veya 5 saniye beklediği bir sistemde, arka plandaki kodun ne kadar "temiz" olduğunun hiçbir ticari karşılığı yoktur.
3. **Sadece Sorun Getirmek, Çözüm Getirmemek:** PM ve tasarımcının karşısına sadece "bu yavaş olur", "bu güvenli değil" diyerek çıkma; her zaman en az bir **yapıcı alternatif** ve onun tahmini maliyetiyle gel.

## Özet ve Altın Kurallar

- **Product Trio olarak çalış:** Mühendis tasarım bittikten sonra değil, problem tanımlanırken masada olmalıdır.
- **Kenar durumları senin süper gücündür:** Boş durumlar, eşzamanlılık çakışmaları ve ağ hatalarını daha Figma aşamasında gündeme getir.
- **API tasarımı UX'in parçasıdır:** RFC 9457 (`ProblemDetail`) gibi standart ve aksiyon odaklı hata sözleşmeleriyle frontend ve tasarım ekibinin elini güçlendir.
- **Jargonu insan diline çevir:** Teknik kısıtları kullanıcı etkisi, zaman ve maliyet (Ders 4'teki iş dili) üzerinden anlat.
- **Bölüm 26'nın özeti:** Problem çözen (Ders 1), veriyle doğrulayan (Ders 2), kapsamı akıllıca dilimleyen (Ders 3), iş modelini anlayan (Ders 4) ve PM/tasarımcıyla omuz omuza yürüyen mühendis, 2027'de yeri doldurulamaz gerçek bir **Product Engineer**'dır.

## Pratik Görev

Ekibinin üzerinde çalıştığı (veya kendi hayal ettiğin) bir **"Kullanıcı Profili & Abonelik İptali"** ekranı için şu üç adımı uygula:

1. **Kenar Durumu Kontrol Listesi:** Tasarımcıyla 15 dakikalık bir tasarım incelemesine gireceğini varsay. Mutlu yolun dışında ona soracağın **5 kritik kenar durumunu** (ör. aktif ödenmemiş fatura varken iptal, eşzamanlı sekme işlemi, ağ kopması vb.) teknik jargonsuz, sade bir dille listele.
2. **UX Dostu API Sözleşmesi:** Spring Boot 3.4+/4.0 ve `ProblemDetail` (RFC 9457) kullanarak, abonelik iptalinin engellendiği 2 farklı iş kuralı hatasını (`ActiveUnpaidInvoice`, `PendingTeamTransfer`) `suggestedAction` alanıyla birlikte dönen küçük bir `sealed interface` + `@RestControllerAdvice` sınıfı yaz.
3. **Ortak Dil Pratiği:** Bir veritabanı kısıtını (ör. "Bu rapor son 365 günün verisini taradığı için senkron HTTP isteğinde 30 saniye timeout yer") bir PM ve tasarımcıya **2 cümlelik** kullanıcı odaklı bir açıklamaya ve alternatif çözüm önerisine dönüştür.

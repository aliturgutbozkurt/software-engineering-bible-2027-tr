# Bölüm 20 — Ders 4: Yazılım Etiği: Karanlık Tasarımlara (Dark Patterns) Hayır Demek

Bir streaming servisine abone olmanız tam 11 saniye sürüyor: dev bir yeşil buton, tek tık, Passkey ile onay, bitti. Üç ay sonra iptal etmek istiyorsunuz. Önce ayarlarda 4 menü derine iniyorsunuz, "İptal Et" linki gri üzerine açık gri yazılmış. Tıklıyorsunuz; karşınıza üzgün bir köpek yavrusu ve iki buton çıkıyor: Dev parlak yeşil **"HARİKA FIRSATLARI KORU"** ve altında mikroskopla okunan **"Hayır, paramı çöpe atmayı ve mutsuz olmayı seviyorum"**. Ona da tıklıyorsunuz; bu kez *"İptal işleminizi tamamlamak için hafta içi 09:00–12:00 arası çağrı merkezimizi arayın"* diyor!

Bu tasarım tesadüf veya "kötü UX" değil. Psikoloji bilimini kullanıcının iradesine karşı silah olarak kullanan, adına **Dark Pattern (Karanlık Tasarım / Deceptive Design)** dediğimiz bilinçli bir manipülasyon mühendisliğidir.

2027 yılında karanlık tasarımlar artık sadece "ayıp" değil, **doğrudan yasa dışıdır**. Avrupa'da **DSA (Digital Services Act) Madde 25**, ABD'de **FTC Click-to-Cancel** kuralları, Türkiye'de ise **E-Ticaret Kanunu (6563)** ve **KVKK** kararları yüzünden şirketler sırf "abonelik iptalini zorlaştırdı" diye yüz milyonlarca dolar ceza ödüyor. Üstelik Ders 3'te gördüğümüz gibi, EU AI Act de kullanıcıyı bilinçaltı veya kişiselleştirilmiş karanlık desenlerle manipüle eden AI sistemlerini doğrudan **yasaklı (Unacceptable Risk)** kategorisine koyuyor.

Bir yazılım mühendisi olarak "bana Figma böyle geldi, ben sadece kodladım" demek artık geçerli bir savunma değil. Gelin, karanlık tasarımları nasıl tanıyacağımızı ve backend'den frontend'e **etik mimariyi** nasıl kodlayacağımızı konuşalım.

---

## Karanlık Tasarım (Dark Pattern) Nedir? "Growth Hack" ile Manipülasyonun Sınırı

İyi bir büyüme mühendisliği (growth engineering), kullanıcının **zaten yapmak istediği** bir işi kolaylaştırır (örneğin Passkey ile tek tıkla giriş). Karanlık tasarım ise kullanıcının **yapmak istemediği** bir şeye onu kandırarak, yorarak veya utandırarak ikna eder.

Ürün toplantısında kulağınıza "conversion'ı %3 artırır" diye fısıldanan ama aslında karanlık tasarım olan en yaygın 5 kalıp şöyledir:

| Karanlık Desen | Ne Yapar? | Neden Sorunlu / Yasa Dışı? | Etik Mühendislik Karşılığı |
|---|---|---|---|
| **Roach Motel** (Hamamböceği Tuzağı) | Giriş 1 tık, çıkış 7 ekran + telefon araması | DSA Art. 25 & FTC Click-to-Cancel ihlali | **Simetrik Akış:** Abone olmak kaç tık ise iptal de o kadar tık |
| **Confirmshaming** (Utandırma) | *"Hayır, cahil kalmayı tercih ederim"* butonları | Kullanıcı iradesini duygusal manipülasyonla bozar | Nötr, saygılı metin: *"Aboneliği sürdür"* / *"İptal et"* |
| **Drip Pricing** (Gizli Ücret) | Sepette ₺500, ödeme son adımında ₺140 "hizmet bedeli" | 6563 E-Ticaret Kanunu & Tüketici Hakları ihlali | İlk ekrandan itibaren şeffaf `PriceBreakdown` sözleşmesi |
| **Fake Urgency** (Sahte Aciliyet) | Sayfayı yenileyince sıfırlanan "Son 04:59!" sayacı | Aldatıcı ticari uygulama (doğrudan ağır ceza) | Sadece gerçek sunucu stok/rezervasyon TTL'ine bağlı sayaç |
| **Consent Fatigue** (Rıza Yorgunluğu) | "Hepsini Kabul Et" 1 tık, "Reddet" 12 toggle | Ders 1'deki KVKK/GDPR geçersiz rıza ihlali | Aynı katmanda eşit ağırlıklı **"Kabul Et"** ve **"Reddet"** |

> **Altın Kural:** Bir özelliğin başarısını ölçerken sadece kısa vadeli dönüşüm oranına (conversion) değil, **pişmanlık metriklerine** (iade oranı, 24 saat içi iptal, destek bileti artışı, chargeback) de bakın. Kullanıcının "kandırıldım" hissiyle ürettiği gelir, en pahalı teknik borçtur.

---

## Roach Motel'den Click-to-Cancel'a: Backend'de Simetrik Akış Tasarımı

Karanlık tasarımlar genellikle sadece frontend meselesi sanılır. Oysa en sinsi karanlık tasarımlar **backend API'lerinde** yaşar: `POST /api/v1/subscriptions` endpoint'i herkese açıktır ama `DELETE /api/v1/subscriptions/{id}` diye bir endpoint bile yazılmamıştır; sadece destek panelinin çağırabildiği bir iç endpoint vardır!

```text
❌ ROACH MOTEL (Karanlık Akış):
[Abone Ol] ──► POST /subscriptions ──► 201 Created (1 adım, 10 sn)
[İptal Et] ──► Anket ──► Retention Teklifi ──► "Bizi Arayın" ──► 45 dk bekleme

✅ SİMETRİK AKIŞ (Click-to-Cancel):
[Abone Ol] ──► POST   /api/v1/subscriptions        ──► 201 Created
[İptal Et] ──► DELETE /api/v1/subscriptions/{id}   ──► 200 OK (Anında, idempotent, şeffaf)
               └─► Dönem sonu erişim tarihini ve iade özetini net döner
```

Spring Boot 3.4+/4.0'da etik ve yasalara tam uyumlu, **idempotent** bir abonelik iptal akışı tam olarak şöyle görünmelidir:

```java
package com.bible.ethics.subscription;

import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.time.Instant;
import java.util.UUID;

public record CancellationReceipt(
    UUID subscriptionId,
    String status,                // "CANCELLED_AT_PERIOD_END" veya "CANCELLED_IMMEDIATELY"
    Instant cancelledAt,
    Instant accessValidUntil,     // Kullanıcının ödediği dönemin sonuna kadar erişimi korunur
    boolean autoRenewalDisabled   // Açık garanti: Bir daha karttan çekim yapılmayacak
) {}

@RestController
@RequestMapping("/api/v1/subscriptions")
public class SubscriptionController {

    private final SubscriptionService subscriptionService;

    public SubscriptionController(SubscriptionService subscriptionService) {
        this.subscriptionService = subscriptionService;
    }

    // Click-to-Cancel: Kullanıcı abone olduğu kanaldan, ek engel veya zorunlu anket olmadan iptal edebilir.
    @DeleteMapping("/{subscriptionId}")
    public ResponseEntity<CancellationReceipt> cancelSubscription(
        @PathVariable UUID subscriptionId,
        @AuthenticationPrincipal AuthenticatedUser user,
        @RequestParam(required = false) String optionalFeedback // Zorunlu DEĞİL!
    ) {
        CancellationReceipt receipt = subscriptionService.cancelByOwner(
            subscriptionId, user.id(), optionalFeedback
        );
        return ResponseEntity.ok(receipt);
    }
}
```

Dikkat edin: `optionalFeedback` alanı `required = false`. Kullanıcı neden ayrıldığını söylemek zorunda değildir. Anketi zorunlu tutmak, iptal butonunu kilitlemek için kullanılan klasik bir sürtünme (friction) tuzağıdır.

---

## Şeffaf Fiyatlandırma ve Etik Sözleşmeler: Kodun İçine Vicdan Koymak

İkinci büyük tuzak **Drip Pricing** (son adımda çıkan sürpriz ücretler) ve **sahte aciliyet sayaçlarıdır**. Bir mühendis olarak, API sözleşmesini baştan şeffaf tasarlayarak karanlık tasarımın sisteme sızmasını yapısal olarak engelleyebilirsiniz.

```java
package com.bible.ethics.pricing;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.List;

public record FeeItem(String label, BigDecimal amount, boolean mandatory) {}

public record TransparentPriceQuote(
    BigDecimal basePrice,
    List<FeeItem> additionalFees,
    BigDecimal totalPayable,       // İlk ekrandan itibaren gösterilen NİHAİ tutar
    String currency,
    Instant quoteExpiresAt         // Sahte sayaç değil, gerçek sunucu rezervasyon süresi
) {
    // Compact Constructor: Gizli ücret veya matematiksel tutarsızlık derleme/çalışma anında reddedilir!
    public TransparentPriceQuote {
        BigDecimal mandatorySum = additionalFees.stream()
            .filter(FeeItem::mandatory)
            .map(FeeItem::amount)
            .reduce(BigDecimal.ZERO, BigDecimal::add);

        if (basePrice.add(mandatorySum).compareTo(totalPayable) != 0) {
            throw new IllegalArgumentException(
                "Şeffaflık ihlali: totalPayable, taban fiyat + zorunlu ücretlerin toplamına eşit olmalıdır."
            );
        }
    }
}
```

Frontend tarafında ise (özellikle Ders 1'deki çerez ve açık rıza banner'larında) görsel hiyerarşi simetrisi kritik önemdedir. İki buton aynı kontrastta, aynı boyutta ve aynı tıklama mesafesinde olmalıdır:

```html
<!-- ✅ Etik Rıza Arayüzü: Eşit görsel ağırlık, sıfır manipülasyon -->
<div role="dialog" aria-labelledby="consent-title" class="consent-banner">
  <h2 id="consent-title">Veri ve Çerez Tercihleriniz</h2>
  <p>Yalnızca zorunlu oturum çerezleri varsayılan olarak aktiftir. Analitik ve pazarlama tamamen isteğe bağlıdır.</p>
  <div class="consent-actions">
    <button type="button" class="btn-equal" onclick="saveConsent({ analytics: false, marketing: false })">
      Zorunlu Olanlarla Devam Et
    </button>
    <button type="button" class="btn-equal" onclick="saveConsent({ analytics: true, marketing: true })">
      Tümünü Kabul Et
    </button>
  </div>
</div>
```

> **Mühendis Notu:** Bir ürün yöneticisi veya büyüme ekibi sizden karanlık bir tasarım (örneğin sahte "Şu an 19 kişi bu odaya bakıyor" sayacı) kodlamanızı istediğinde, duygusal bir ahlak dersi vermek yerine **mühendislik ve risk diliyle** konuşun: *"Bu sahte sayaç DSA ve Tüketici Kanunu kapsamında yanıltıcı ticari uygulama sayılıyor; şirketimize doğrudan ceza riski yaratır ve güven kaybıyla churn'ü artırır. Bunun yerine gerçek Redis aktif oturum sayısını gösteren dürüst bir sayaç kuralım."* Veri ve hukuki riskle desteklenen etik itiraz, neredeyse her zaman kazanır.

---

## Gerçek Hayatta Ne Zaman Patlar? (Sık Yapılan Hatalar ve Tuzaklar)

1. **Frontend'de `Math.random()` ile "Kalan Stok / İzleyici" Üretmek:** Bir geliştirici hızlıca `const viewers = Math.floor(Math.random() * 15) + 5` yazar. Kullanıcı sayfayı yeniler, rakam 18'den 6'ya, sonra 19'a atlar; ekran görüntüsü X/LinkedIn'de viral olur ve ertesi gün Ticaret Bakanlığı inceleme başlatır. Canlı veri yoksa o bileşeni **hiç göstermeyin**.
2. **Ücretsiz Denemeyi Sessizce Yıllık Ödemeye Çevirmek (Forced Continuity):** 7 günlük deneme bitmeden 48 saat önce kullanıcıya hatırlatma e-postası/bildirimi göndermeden kartından yıllık abonelik çekmek, hem chargeback patlamasına (Stripe/iyzico hesabınızın askıya alınmasına kadar gider!) hem de ağır para cezalarına yol açar. Spring Scheduler ile dönem sonu öncesi proaktif hatırlatma gönderin.
3. **AI Chatbot'u Satış Baskısı İçin Prompt'lamak (Dark AI Patterns):** Ders 3'teki AI ajanına *"Kullanıcı iptal etmek istese bile en az 3 kez ikna etmeye çalış, iptal linkini ancak 4. ısrarda ver"* şeklinde sistem prompt'u yazmak, 2027'de EU AI Act ve DSA'nın tam hedef tahtasındadır.
4. **Varsayılan Olarak Açık Gelen Ek Hizmetler (Sneak into Basket):** Uçak bileti veya seans rezervasyonu alırken sepete kullanıcının haberi olmadan "seyahat sigortası" veya "SMS bilgilendirme ücreti" eklemek, opt-in değil opt-out tuzağıdır ve tüketici hukukuna açıkça aykırıdır.

---

## Özet ve Altın Kurallar

- **Simetri kuralını uygula:** Bir kullanıcı sisteme nasıl ve kaç adımda giriyorsa (kayıt, abonelik, rıza), aynı kolaylıkta ve aynı kanaldan çıkabilmelidir.
- **Şeffaflığı tip sistemine göm:** `TransparentPriceQuote` gibi değer nesneleriyle gizli ücretleri ve tutarsız fiyat kırılımlarını kod seviyesinde imkânsız hâle getir.
- **Sahte veri üretme:** Stok, geri sayım veya izleyici sayısı yalnızca gerçek sunucu durumunu yansıtmalıdır.
- **Pişmanlık metriklerini izle:** OpenTelemetry/Micrometer dashboard'larına sadece dönüşüm oranını değil; 24 saat içi iptal, şikâyet ve chargeback metriklerini de koy.
- **Hayır deme sorumluluğunu üstlen:** Staff Engineer'lık sadece sistem ölçeklemek değil, şirketi hukuki ve etik uçurumlardan koruyacak cesareti göstermektir.

---

## Pratik Görev

Mevcut veya örnek bir Spring Boot e-ticaret/SaaS uygulamasında aşağıdaki 3 adımlı **Etik Denetim ve İyileştirme** çalışmasını yapın:

1. Abonelik/üyelik servisinize idempotent bir `DELETE /api/v1/subscriptions/{id}` endpoint'i ekleyin; iptal sonrası `CancellationReceipt` döndüğünü ve ikinci kez çağrıldığında hata fırlatmak yerine aynı makbuzu döndüğünü entegrasyon testiyle doğrulayın.
2. Sepet/ödeme servisinde `TransparentPriceQuote` record'ını uygulayın ve `mandatory = true` bir ücretin `totalPayable` dışında bırakılması durumunda `IllegalArgumentException` fırlatıldığını birim testiyle kanıtlayın.
3. Projenizdeki tüm kullanıcı tercih/rıza formlarını tarayıp varsayılan değeri `true` olan herhangi bir isteğe bağlı checkbox/boolean alanı varsa `false` olarak düzeltin.

Bölümün son dersinde, yazılım dünyasının en çok gözden kaçırılan ama satın alma (M&A) ve yatırım turlarında şirketleri masadan kaldıran konusuna geçiyoruz: **Açık Kaynak Lisansları ve Hukuki Risk Yönetimi**.

# Bölüm 4 — Ders 3: Tip Sistemlerinin Gücü: Records, Sealed Classes ve Pattern Matching

Bir zamanlar her backend geliştiricisinin kâbusu olan o meşhur DTO sınıfını mutlaka görmüşsündür: `PaymentResponse`. İçinde `status`, `transactionId`, `errorCode`, `errorMessage`, `redirectUrl` ve `retryAfterSeconds` diye 8 tane nullable alan vardır. Ödeme başarılıysa `transactionId` doludur ama diğerleri `null`; 3D Secure gerekiyorsa `redirectUrl` doludur; hata aldıysa `errorCode` doludur. Ta ki bir gün yeni bir geliştirici `status = "SUCCESS"` dönüp `transactionId`'yi set etmeyi unutana ya da eklenen yeni `"REQUIRES_3DS"` durumu eski bir `switch`'in `default:` dalında sessizce yutulana kadar!

Ders 1'de kalıtımın yalnızca dar ve kontrollü alanlarda meşru olduğunu, Ders 2'de ise `record` ile değişmez verinin gücünü konuşmuştuk. Şimdi o iki parçayı Java 21–25 LTS'in en büyük devrimiyle birleştiriyoruz: **Veri Odaklı Programlama (Data-Oriented Programming — DOP)**. Bu dersin tek bir manifestosu var: **Geçersiz durumları temsil edilemez kıl (Make Illegal States Unrepresentable).** Hataları Cuma akşamı production loglarından değil, pazartesi sabahı derleyiciden (compiler) yakalayacağız.

---

## Cebirsel Veri Tipleri (ADT): Derleyiciyi Ekip Arkadaşı Yapmak

"Cebirsel Veri Tipi" kulağa matematik profesörü şakası gibi gelse de özü çocuk oyuncağıdır ve iki parçadan oluşur:
- **Çarpım Tipi (Product Type — `record`):** Bir verinin "VE" ilişkisidir. Örneğin bir onaylı ödeme: `transactionId` **VE** `approvedAt` alanlarına aynı anda sahiptir.
- **Toplam Tipi (Sum Type — `sealed interface`):** Bir kavramın "VEYA" ilişkisidir. Örneğin bir ödeme sonucu: ya `Approved` **VEYA** `Declined` **VEYA** `Requires3ds` **VEYA** `ProviderTimeout` olabilir; beşinci bir sürpriz alt sınıf dışarıdan türetilemez!

```text
                    «sealed interface»
                      PaymentOutcome
         ┌─────────────┬────┴────┬─────────────┐
         ▼             ▼         ▼             ▼
     Approved      Declined  Requires3ds  ProviderTimeout
   (txId, time)  (code, msg) (redirectUrl) (retrySeconds)

  -> Her durum YALNIZCA kendi anlamlı verisini taşır!
  -> Null alan yok, çelişkili durum yok, sürpriz alt sınıf yok.
```

Modern Java'da bu modelin tamamı tek bir dosyada, okunması roman kadar keyifli 15 satırda biter:

```java
package com.bible.payment.domain;

import java.net.URI;
import java.time.Instant;

public sealed interface PaymentOutcome {

    record Approved(String transactionId, Instant approvedAt) implements PaymentOutcome {}

    record Declined(String reasonCode, String message, boolean retryable) implements PaymentOutcome {}

    record Requires3ds(String challengeId, URI redirectUrl) implements PaymentOutcome {}

    record ProviderTimeout(int retryAfterSeconds) implements PaymentOutcome {}
}
```

Artık bir geliştirici yanlışlıkla `Approved` sonucuna `errorMessage` koyamaz ya da `Requires3ds` durumunu `redirectUrl` olmadan üretemez. Geçersiz durum, daha **derleme aşamasında** fiziksel olarak imkânsız hâle gelmiştir.

> **Altın Kural:** Bir `sealed interface` üzerinde `switch` yazarken **asla `default:` dalı ekleme!** `default:` koymadığın sürece, 6 ay sonra `PaymentOutcome` içine yeni bir `FraudReviewPending` durumu eklediğinde derleyici sana bu tipi kullanan tüm `switch` noktalarında kırmızı hata verir. Unutulan case = 0!

---

## Pattern Matching, Record Deconstruction ve Adsız Desenler (`_`)

Eski Java'da bir nesnenin tipini kontrol edip içindeki alanlara ulaşmak tam bir eziyetti (`if (x instanceof Approved) { Approved a = (Approved) x; ... }`). Java 21–25 ile gelen **Pattern Matching for `switch`**, **Record Patterns (Deconstruction)** ve Java 22+ **Adsız Desenler (`_`, JEP 456)** bu gürültüyü tamamen sildi.

Bunu bir Spring Boot 3.4+/4.0 REST Controller'ında, standart **RFC 9457 `ProblemDetail`** hata yanıtlarıyla birlikte görelim:

```java
package com.bible.payment.api;

import com.bible.payment.domain.PaymentOutcome;
import com.bible.payment.domain.PaymentOutcome.*;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestController
@RequestMapping("/api/v1/payments")
public class PaymentController {

    private final PaymentFacade paymentFacade;

    public PaymentController(PaymentFacade paymentFacade) {
        this.paymentFacade = paymentFacade;
    }

    @PostMapping
    public ResponseEntity<?> pay(@RequestBody PayRequest request) {
        PaymentOutcome outcome = paymentFacade.execute(request);

        // Kapsamlı (Exhaustive) switch + Record Deconstruction + Guarded 'when' + Adsız '_'
        return switch (outcome) {
            case Approved(var txId, var approvedAt) ->
                    ResponseEntity.ok(Map.of("transactionId", txId, "approvedAt", approvedAt));

            case Requires3ds(_, var redirectUrl) -> // challengeId burada lazım değil, '_' ile görmezden gel!
                    ResponseEntity.status(HttpStatus.ACCEPTED)
                            .body(Map.of("action", "3DS_REDIRECT", "url", redirectUrl));

            case Declined(var code, var msg, var retryable) when retryable -> {
                ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.PAYMENT_REQUIRED, msg);
                pd.setProperty("reasonCode", code);
                pd.setProperty("retryable", true);
                yield ResponseEntity.status(HttpStatus.PAYMENT_REQUIRED).body(pd);
            }

            case Declined(var code, var msg, _) -> {
                ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, msg);
                pd.setProperty("reasonCode", code);
                yield ResponseEntity.unprocessableEntity().body(pd);
            }

            case ProviderTimeout(var retryAfter) ->
                    ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE)
                            .header("Retry-After", String.valueOf(retryAfter))
                            .body(ProblemDetail.forStatusAndDetail(
                                    HttpStatus.SERVICE_UNAVAILABLE, "Ödeme sağlayıcı yanıt vermedi."));
        };
    }
}
```

Şu kodun berraklığına bak: Tek bir `cast` yok, tek bir `null` kontrolü yok, `when retryable` korumalı deseni (guarded pattern) ile iş kuralı kristal netliğinde ayrılmış ve `_` sayesinde kullanılmayan `challengeId` alanı için sahte değişken uydurmak zorunda kalmadık.

---

## Hata Yönetiminde Yeni Çağ: Exception Yerine Tipli Sonuçlar

Yıllarca Java'da beklenen iş dallanmalarını bile `InsufficientFundsException`, `CardExpiredException` gibi exception fırlatarak yönettik. Oysa exception oluşturmak stack trace topladığı için pahalıdır ve metodun imzasında (unchecked ise) görünmezdir; çağıran geliştirici hangi hataların dönebileceğini tahmin etmek zorunda kalır.

2027'de altın standart nettir: **Beklenen iş sonuçlarını `sealed interface` ile modelle, gerçek sistem arızalarını exception olarak bırak.**

| Kriter | Düz DTO + Nullable Alanlar / Exception | `sealed interface` + `record` + Pattern Matching |
| :--- | :--- | :--- |
| **Derleme Zamanı Güvenliği** | Zayıf — eksik `if`/`else` veya unutulan `catch` ancak runtime'da patlar | **Tam (Exhaustive)** — yeni durum eklendiğinde derleyici tüm tüketim noktalarını uyarır |
| **Geçersiz Durum Riski** | Yüksek (`status=OK` ama `txId=null` olabilir) | **Sıfır** — her alt tip yalnızca kendi zorunlu alanlarını barındırır |
| **Performans** | Exception fırlatmak stack trace maliyeti yaratır | Normal nesne dönüşü kadar ucuz (sıfır stack trace yükü) |
| **API / Swagger Okunabilirliği** | "Bu metot ne döner, ne fırlatır?" belirsiz | Metot imzası tüm olası iş sonuçlarını açıkça ilan eder |

> **Mühendis Notu:** "Artık hiç exception kullanmayalım!" aşırılığına da düşme. PostgreSQL bağlantısının kopması, diskin dolması veya bellek tükenmesi bir "iş sonucu" değil, beklenmeyen bir **teknik arızadır** — bunlar hâlâ exception fırlatmalı ve Spring'in `@RestControllerAdvice` katmanında merkezi olarak yakalanıp OpenTelemetry trace'lerine işlenmelidir.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Exhaustive `switch` İçine Alışkanlıktan `default:` Koymak:** Eski Java alışkanlığıyla `default -> throw new IllegalStateException()` yazarsan, `sealed` tipin en değerli özelliğini çöpe atarsın. Yeni bir alt tip eklendiğinde derleyici seni uyarmaz ve hata production'da patlar.
2. **JPA `@Entity` Olarak `record` Kullanmaya Çalışmak:** Hibernate/JPA proxy mekanizması argümansız kurucu ve değiştirilebilir alanlar bekler; `record` ise doğası gereği `final` ve değişmezdir. `record`'ları **DTO, API Request/Response, Domain Event, Value Object ve Spring Data JPA Projection** olarak kullan; `@Entity` sınıflarını ayrı tut.
3. **"Stringly-Typed" Programlama Hastalığı:** `void transfer(String fromAccountId, String toAccountId, String currency)` metodunda yanlışlıkla `currency` ile `toAccountId` yer değiştirse derleyici gıkını çıkarmaz. Tek alanlı küçük `record AccountId(UUID value)` ve `record CurrencyCode(String code)` değer tipleri kullanarak bu sınıf hataları kalıcı olarak bitir.
4. **Devasa `sealed` Hiyerarşileri:** Bir `sealed interface` 15–20 alt tipe ulaştıysa muhtemelen iki farklı domain kavramını aynı çatıya tıkmışsındır. Hiyerarşileri 3–7 anlamlı durum arasında, tek bir sorumluluk etrafında tut.

---

## Özet ve Altın Kurallar

- **Geçersiz durumları imkânsız kıl:** Nullable alanlarla dolu şişman DTO'lar yerine, her durumu kendi zorunlu verisiyle temsil eden `sealed interface` + `record` ikilisini kullan.
- **`default:` tuzağından kaçın:** `sealed` tiplerle yapılan `switch` ifadelerinde `default:` yazma ki derleyici her yeni iş durumunda seni korusun.
- **Modern desenleri kullan:** Record deconstruction (`case Approved(var id, _)`), `when` koşulları ve `_` adsız desenleriyle `instanceof`/cast gürültüsünü kodundan temizle.
- **İş dallanması ≠ Sistem arızası:** Beklenen iş sonuçlarını tipli `sealed` dönüş değerleriyle, beklenmeyen altyapı hatalarını ise exception'larla yönet.

---

## Pratik Görev

Bir SaaS abonelik sisteminde kullanıcının plan yükseltme (upgrade) isteğinin sonucunu modelleyeceksin.

**Görevin:**
1. `SubscriptionUpgradeResult` adında bir `sealed interface` tasarla ve şu 4 durumu iç `record` olarak tanımla:
   - `Upgraded(String subscriptionId, String planCode, Instant nextBillingDate)`
   - `PaymentActionRequired(String intentId, URI checkoutUrl)`
   - `InvalidCoupon(String couponCode, String reason)`
   - `SeatLimitExceeded(int currentSeats, int maxAllowedSeats)`
2. Bu sonucu alıp Spring Boot `ResponseEntity<?>` döndüren bir `mapToHttpResponse(SubscriptionUpgradeResult result)` metodu yaz:
   - `default:` **kullanma**.
   - `PaymentActionRequired` dalında `intentId` alanını adsız desen (`_`) ile yoksay.
   - `SeatLimitExceeded` dalında `when maxAllowedSeats == 0` korumalı desenini kullanarak "Kurumsal satış ekibiyle iletişime geçin" mesajı, diğer durumlarda standart limit aşımı `ProblemDetail` yanıtı döndür.
3. **Test Et:** Arayüze 5. bir durum (`AccountSuspended`) ekle ve `mapToHttpResponse` metodunun derleme anında seni nasıl yakaladığını kendi gözlerinle gör!

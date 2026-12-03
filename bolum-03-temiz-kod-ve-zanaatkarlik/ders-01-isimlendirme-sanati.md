# Bölüm 3 — Ders 1: İsimlendirme Sanatı: Kodu Yorum Satırsız Anlaşılır Kılmak

Saat gecenin 03:17'si. PagerDuty alarmı telefonunu çıldırtıyor, kahve makinesinin ısınmasını bekleyecek vaktin bile yok. Production'da ödeme kuyruğu şişmiş, müşteriler sepette kalmış. Laptopu açıyorsun, stack trace seni 420 satırlık bir sınıfın tam ortasına bırakıyor ve gözlerin şu satıra kilitleniyor:

```java
// Sadece VIP kullanıcılar için çalışır (2023-08)
var res = svc.proc(u, d, true, list2);
```

İşte o an anlarsın: Yazılım mühendisliğinde en pahalı şey CPU veya bulut faturası değildir; **uykulu bir mühendisin bir değişkenin ne işe yaradığını çözmeye çalışırken harcadığı zihinsel enerjidir.** Üstelik yukarıdaki yorum satırı muhtemelen 2024'ün başında yalan söylemeye başlamıştır; çünkü o `true` parametresi artık VIP'yi değil, "taksitli ödeme mi?" bilgisini taşıyordur.

Phil Karlton'un meşhur sözünü hepimiz duymuşuzdur: *"Bilgisayar biliminde yalnızca iki zor şey vardır: cache invalidation ve isimlendirme."* 2027 yılında bu söz hâlâ geçerli, hatta iki kat daha kritik. Çünkü bugün yazdığın kodu sadece ekip arkadaşların değil, kod tabanında otonom PR açan **Agentic Coding** araçları da okuyor. Kötü isimlendirilmiş bir kod tabanı, hem insanın bilişsel yükünü patlatır hem de AI asistanlarının bağlam penceresinde (context window) yanlış varsayımlar üretmesine neden olur. İyi seçilmiş bir isim ise hiçbir açıklamaya ihtiyaç duymadan niyeti doğrudan zihne aktarır.

## Niyetini Ele Veren İsimler ve Ortak Dil (Ubiquitous Language)

İyi isimlendirmenin birinci kuralı şudur: **İsim, kodun mekanik olarak ne tuttuğunu değil, iş alanında (domain) ne anlama geldiğini söylemelidir.** Bir değişkenin adı `days` ise okuyucunun aklında üç soru belirir: *Hangi günler? İptal süresi mi, fatura vadesi mi, abonelik deneme süresi mi?* Oysa `refundEligibilityWindowInDays` ya da daha iyisi, kendi kendini tanımlayan bir Java `record` tipi (`RefundWindow`) kullandığında soru işareti kalmaz.

Domain-Driven Design'ın en değerli armağanlarından biri olan **Ubiquitous Language (Ortak Dil)**, ürün yöneticisinin toplantıda kullandığı kavramlarla koddaki sınıf ve metot isimlerinin birebir örtüşmesini savunur. İş birimi "Ücretsiz İptal Penceresi" diyorsa, senin kodunda buna `cancelLimit` demek gereksiz bir çeviri katmanı yaratır.

Modern Java (Java 21–25 LTS) ile gelen `record` yapıları, primitif obsesyonu (her şeyi `String`, `int`, `BigDecimal` ile taşımak) kırıp isimlendirmeyi tip sistemine taşımanın en temiz yoludur. Aşağıdaki iki Spring Boot servis metodunu karşılaştıralım:

```java
// ❌ Kötü: Okuyucuyu dedektiflik yapmaya zorlar
@Service
public class OrderMgr {

    public boolean chk(Order o, int d, boolean f) {
        if (o.getSt() == 3) {
            return false;
        }
        var diff = Duration.between(o.getDt(), Instant.now()).toDays();
        return diff <= d && !f;
    }
}
```

Şimdi aynı mantığı niyeti ele veren isimler ve modern Java tipleriyle yeniden yazalım:

```java
// ✅ İyi: Kod, iş kuralını cümle gibi okutur
@Service
public class OrderCancellationPolicy {

    public boolean isEligibleForFreeCancellation(
            Order order,
            CancellationWindow gracePeriod,
            Clock clock) {
        if (order.isAlreadyShipped()) {
            return false;
        }
        Duration elapsedSincePurchase = Duration.between(order.purchasedAt(), clock.instant());
        return gracePeriod.contains(elapsedSincePurchase) && !order.hasDigitalDeliverables();
    }
}

public record CancellationWindow(Duration maxDuration) {
    public boolean contains(Duration elapsed) {
        return !elapsed.isNegative() && elapsed.compareTo(maxDuration) <= 0;
    }
}
```

Farkı görüyor musun? İkinci örnekte tek bir yorum satırı yok ama 5 saniyede tüm iş kuralını anlıyorsun: *Sipariş henüz kargolanmadıysa, satın alma üzerinden geçen süre ücretsiz iptal penceresinin içindeyse ve siparişte dijital ürün yoksa ücretsiz iptal edilebilir.* Ayrıca `Clock` enjekte edilerek test edilebilirlik de bedavaya gelmiş oldu.

> **Altın Kural:** Bir değişkenin veya metodun ne yaptığını açıklamak için yanına yorum satırı yazma ihtiyacı hissediyorsan, önce dur ve kendine şunu sor: *"Bu ismi nasıl değiştirsem o yorum tamamen gereksiz hale gelir?"*

## İsimlendirme Sözlüğü: Sınıflar, Metotlar ve Spring Bileşenleri

Büyük bir Spring Boot 3.4+/4.0 veya Spring Modulith projesinde onlarca mühendis aynı kod tabanında çalışır. Herkes kendi dilini konuşursa kod bir Babil Kulesi'ne döner. Bir sınıfta kullanıcıyı getiren metot `fetchUser`, yan sınıfta `retrieveMember`, üçüncüsünde `loadAccountData` olursa kimse ne bekleyeceğini bilemez.

Tutarlı bir **fiil sözlüğü** (vocabulary) belirlemek, tüm ekibin hızını doğrudan artırır. Örneğin ekibinizde şu kuralı koyabilirsiniz:
- `find*`: Kayıt olmayabilir, `Optional<T>` döner.
- `get*`: Kaydın var olması beklenir, yoksa domain exception fırlatır.
- `list*` veya `search*`: Sayfalanmış (`Page<T>` / `Slice<T>`) veya filtrelenmiş koleksiyon döner.

Aşağıdaki tablo, günlük pratikte en çok karşılaşılan isimlendirme kararları için hızlı bir pusula sunar:

| Kategori | ❌ Kaçınılması Gereken | ✅ Tercih Edilen | Neden? |
| :--- | :--- | :--- | :--- |
| **Sınıf / Spring Bean** | `PaymentManager`, `OrderUtil`, `DataHelper` | `PaymentGatewayClient`, `OrderCancellationPolicy`, `InvoicePdfRenderer` | `Manager` ve `Helper` her şeyi yutan çöp tenekeleridir; rolü net ifade etmez. |
| **Metot (Eylem)** | `process()`, `handle()`, `doWork()` | `authorizePayment()`, `dispatchShipment()`, `recalculateTax()` | Ne yapıldığı metodun gövdesine bakmadan anlaşılmalıdır. |
| **Boolean / Predicate** | `flag`, `status`, `isNotExpired` | `isEligible`, `hasActiveSubscription`, `canRetry` | Olumlu soru cümlesi gibi okunmalı; çifte olumsuzlama (`!isNotExpired`) beyin yakar. |
| **Kayıt / DTO (`record`)** | `UserDto2`, `ReqObj`, `Payload` | `CreateSubscriptionRequest`, `PaymentAuthorizedEvent` | Bağlamı ve yaşam döngüsündeki yerini doğrudan söyler. |
| **Veri Erişim Fiili** | `getOrNull()`, `fetchMaybe()` | `findByEmail()` (`Optional`), `getById()` (non-null) | Dönüş tipinin sözleşmesini isimden okumayı sağlar. |
| **Sabitler** | `MAX_NUM`, `TIME_LIMIT` | `MAX_RETRY_ATTEMPTS`, `SESSION_IDLE_TIMEOUT` | Sayının birimini ve bağlamını belirsiz bırakmaz. |

Spring ekosisteminde `*Controller`, `*Service`, `*Repository` son ekleri mimari katmanı gösterdiği için faydalıdır. Ancak bir modülde `UserService` 1.500 satıra ulaştıysa sorun Spring değil, her şeyi tek bir genel ismin altına tıkıştırmaktır. Bunun yerine `UserRegistrationService`, `PasswordResetService` veya `UserProfileQueryService` gibi tek bir amaca odaklanan isimler seçmek, hem isimlendirmeyi hem de mimariyi (bir sonraki derste derinlemesine göreceğimiz Tek Sorumluluk ilkesini) doğal olarak iyileştirir.

## Yorum Satırı Ne Zaman Dosttur, Ne Zaman İtirafname?

"Temiz kodda hiç yorum satırı olmaz" cümlesi, yazılım dünyasının en yanlış anlaşılan dogmalarından biridir. Yorum satırları düşman değildir; **kötü yorumlar** düşmandır.

Kötü yorum, kodun **ne yaptığını** tekrar eder:
```java
// Kullanıcının yaşını 18'den büyük mü diye kontrol et
if (user.age() >= 18) { ... }
```
Bu yorum gürültüden başka bir şey değildir. Daha kötüsü, birkaç ay sonra kural 21'e çıkarıldığında geliştirici kodu değiştirir ama yorumu unutur. Artık kod doğruyu söyler, yorum ise aktif olarak yalan söyler.

İyi yorum ise kodun **neden** öyle yazıldığını anlatır. Çünkü kod sana *nasıl* çalıştığını eksiksiz gösterir ama iş dünyasının garip regülasyonlarını, üçüncü parti ödeme sağlayıcısının dokümante edilmemiş bir hatasını ya da bir performans optimizasyonunun ardındaki benchmark sonucunu tek başına anlatamaz.

```java
// ✅ İyi: "Nasıl"ı kod anlatır, "Neden"i tek bir net yorum açıklar
public sealed interface FraudDecision permits FraudDecision.Approved, FraudDecision.ManualReview, FraudDecision.Rejected {
    record Approved() implements FraudDecision {}
    record ManualReview(String reason) implements FraudDecision {}
    record Rejected(String ruleCode) implements FraudDecision {}
}

public FraudDecision evaluate(PaymentAttempt attempt) {
    // BDDK 2026 düzenlemesi gereği 50.000 TL üzeri ilk kez kullanılan kart işlemleri
    // otomatik onaylanamaz; fraud skoru düşük olsa bile manuel incelemeye düşmelidir.
    if (attempt.isFirstTimeCard() && attempt.amount().isGreaterThan(MANUAL_REVIEW_THRESHOLD)) {
        return new FraudDecision.ManualReview("FIRST_TIME_HIGH_VALUE_CARD");
    }

    return switch (attempt.riskBand()) {
        case LOW -> new FraudDecision.Approved();
        case MEDIUM -> new FraudDecision.ManualReview("ELEVATED_RISK_SCORE");
        case HIGH -> new FraudDecision.Rejected("RISK_THRESHOLD_EXCEEDED");
    };
}
```

Burada Java'nın `sealed interface` ve Pattern Matching `switch` yapısı sayesinde akış adeta bir spesifikasyon belgesi gibi okunuyor. İçerideki tek yorum satırı ise 2 yıl sonra kodu okuyacak bir mühendisin *"Ya risk skoru düşük, bunu neden manuel incelemeye almışlar, sileyim gitsin"* diyerek yasal bir ihlale yol açmasını engelliyor. İşte bu yorum altın değerindedir.

> **Mühendis Notu:** 2027'de kod incelemelerinin (code review) önemli bir kısmında AI ajanları ilk tur taramayı yapıyor. Net domain isimleri ve yalnızca "neden"i açıklayan regülasyon/mimari yorumları, hem insan review süresini yarıya indirir hem de AI ajanlarının iş kuralını bozan "iyileştirme" önerileri üretmesini önler.

## Sık Yapılan Hatalar ve Tuzaklar

Tecrübeli ekiplerde bile zaman baskısı altında şu beş tuzak sıkça karşımıza çıkar:

1. **Kısaltma Bağımlılığı:** `usrCtx`, `invAmt`, `calcPrd`, `btnClkEvt`. 1980'lerde 80 karakterlik CRT monitörlerde yaşamıyoruz. IDE'ler otomatik tamamlamayı milisaniyeler içinde yapıyor. Kısaltma yazarken kazandığın 2 saniye, sonraki 3 yıl boyunca kodu okuyan herkesten dakikalar çalar. (Elbette `id`, `url`, `http`, `dto` gibi evrensel kısaltmalar hariç.)
2. **Bağlam Tekrarı (Redundant Context):** `Customer` sınıfının içinde `customerFirstName`, `customerEmail`, `customerAddress` yazmak. Zaten `Customer` sınıfının içindesin! `customer.email()` demek varken `customer.customerEmail()` demek gereksiz kekemeliktir.
3. **Sihirli Sayılar ve Dizeler (Magic Numbers/Strings):** `if (retryCount > 3)` veya `if (status.equals("PND_2"))`. Bu `3` neyin 3'ü? Sabitlere anlamlı isimler verin (`MAX_GATEWAY_RETRY_ATTEMPTS`) veya Java `enum` kullanın.
4. **Çifte Olumsuzlamalı Boolean'lar:** `if (!user.isNotVerified())` satırını okuyup 3 saniye duraksamayan mühendis yoktur. Boolean isimleri her zaman pozitif kurulmalıdır: `isVerified`, `isActive`, `isEligible`.
5. **Yorum Satırına Gömülmüş Eski Kodlar:** *"Belki lazım olur"* diyerek yorum satırına alınmış 40 satırlık eski metotlar. Git bunun için icat edildi; ölü kodu yorum yapma, sil.

## Özet ve Altın Kurallar

- **Kod bir kez yazılır, onlarca kez okunur:** İsim seçerken yazma kolaylığını değil, gecenin üçünde okuma kolaylığını optimize et.
- **Niyeti tip sistemine taşı:** Primitif tipleri çıplak dolaştırmak yerine Java `record` ve `enum` ile kendi kendini belgeleyen domain kavramları oluştur.
- **Ekip içi fiil sözlüğü kur:** `find`, `get`, `create`, `calculate`, `is/has` gibi önekleri tüm projede aynı anlamla kullan; eşanlamlı karmaşasına izin verme.
- **Yorum satırı "ne"yi değil, "neden"i anlatır:** Kodu açıklayan yorumu sil ve kodu yeniden adlandır; regülasyon, edge-case veya mimari karar içeren yorumu ise özenle koru.
- **"Manager" ve "Helper" alarm zili çalsın:** Bir sınıfa isim bulamıyorsan, o sınıf muhtemelen birden fazla iş yapıyordur.

## Pratik Görev

Aşağıdaki Spring Boot servis metodunu incele. Hem isimlendirme hem de yorum satırları açısından ciddi borç taşıyor:

```java
@Service
public class SubHelper {
    // kullanıcı aktif mi ve deneme bitti mi kontrol eder
    public int check(User u, List<Plan> pList, boolean flg) {
        // 14 gün deneme süresi
        if (u.getCrtDt().plusDays(14).isBefore(LocalDate.now()) && !u.isNotActive()) {
            // eğer flg true ise pro plana bak
            for (Plan p : pList) {
                if (flg && p.getTp() == 2) {
                    return p.getPr(); // fiyatı dön
                }
            }
        }
        // 0 dönüyoruz çünkü ücretsiz
        return 0;
    }
}
```

**Görevin:**
1. Bu sınıfı ve metodu modern Java (Java 21–25 `record`, `enum`, `Optional` veya uygun dönüş tipi) ve temiz isimlendirme ilkeleriyle yeniden tasarla.
2. Kodun *ne yaptığını* tekrar eden tüm yorum satırlarını sil; bunun yerine hayali bir iş gerekçesi (örneğin bir kampanya veya faturalama kısıtı) için yalnızca **1 adet gerçek "neden" yorumu** ekle.
3. Yeniden yazdığın kodu bir arkadaşına (veya kendi kendine sesli olarak) okut: Tek bir ek açıklama yapmadan iş kuralını tam olarak anlayabiliyor mu?

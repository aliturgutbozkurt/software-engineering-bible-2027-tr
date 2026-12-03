# Bölüm 4 — Ders 1: Nesne Yönelimli Programlama (OOP) ve SOLID'in Modern Yorumu

Bir dönem hepimiz aynı ders kitabından mezun olduk: `class Kedi extends Hayvan`, `class Kopek extends Hayvan`, ikisi de `sesCikar()` metodunu ezer ve herkes mutlu mesut evine gider. Sonra ilk gerçek işimize girdik ve karşımıza `AbstractBaseTransactionalOrderProcessorFactoryImpl` diye 6 katmanlı kalıtım zincirine sahip, 2.400 satırlık bir canavar çıktı. Bir ürün yöneticisi gelip *"Hibrid siparişlerde (hem fiziksel kargo hem dijital kupon) kargo ücreti farklı hesaplansın"* dediğinde, o görkemli kalıtım ağacı kağıttan kule gibi çöktü.

Bugün 2027 yılındayız ve internetin yarısı hâlâ "OOP öldü, yaşasın Fonksiyonel Programlama!" diye bağırıyor. Gerçek şu ki **OOP ölmedi; 1990'ların taksonomi fetişli, derin kalıtımlı ve her yeri `mutable` (değiştirilebilir) kötü OOP'si öldü.** Java 21–25 LTS ve Spring Boot 3.4+/4.0 ekosisteminde modern OOP bambaşka bir şeye evrildi: veriyi şeffaf ve değişmez (`record`) tutan, davranışı küçük arayüzler ve kompozisyonla birleştiren, katı hiyerarşiler yerine modüler sınırlar (Spring Modulith) çizen pragmatik bir mühendislik disiplini.

Kahveni tazele; çünkü bu derste SOLID prensiplerini birer dogma olmaktan çıkarıp, 2027'de production kodunu hayatta tutan gerçekçi birer tasarım aracına dönüştüreceğiz.

---

## Kalıtımın Çöküşü ve "Composition Over Inheritance" Devrimi

Kalıtım (`extends`), yazılım mühendisliğindeki en güçlü ama en tehlikeli bağlayıcıdır (**tight coupling**). Bir alt sınıf üst sınıftan miras aldığında sadece istediği metodu değil, üst sınıfın tüm iç durumunu, yaşam döngüsünü ve gelecekte yapılacak tüm değişikliklerin yan etkilerini de sırtlanır. Buna **Kırılgan Taban Sınıf (Fragile Base Class)** problemi denir. Üst sınıfta masumca değiştirdiğiniz tek bir `protected` alan, hiç haberinizin olmadığı 14 alt sınıfta gece 03:00'te production hatası patlatabilir.

Modern Java dünyasında kalıtımı artık neredeyse sadece iki yerde kullanıyoruz: dar ve kontrollü tip hiyerarşilerinde (`sealed interface` / `sealed class` — bunu Ders 3'te derinlemesine inceleyeceğiz) ve framework'ün mecbur bıraktığı istisnai genişletme noktalarında. İş mantığının %95'inde ise **Kompozisyon (Composition)** kazanır: *"Bir şeydir (is-a)"* yerine *"Bir şeye sahiptir (has-a)"*.

```text
ESKİ DÜNYA (Kırılgan Kalıtım Ağacı)         MODERN 2027 (Düz Kompozisyon Grafiği)
───────────────────────────────────         ─────────────────────────────────────
        BaseOrderService                              OrderOrchestrator
               │                                     ╱        │        ╲
     AbstractOnlineOrder                     PricingPolicy  PaymentPort  AuditPort
        ╱           ╲                             ▲            ▲            ▲
  DigitalOrder   PhysicalOrder               (Strategy)    (Adapter)    (Adapter)
                       │
              HybridOrder (Patladı!)         -> Yeni kural mı geldi? Sadece yeni bir
                                                bileşen tak, mevcut ağacı yıkma!
```

> **Altın Kural:** Bir sınıfı `extends` etmek üzereysen kendine şunu sor: *"Bu davranışı constructor üzerinden bir bileşen olarak enjekte etsem ne kaybederim?"* Cevap çoğunlukla "hiçbir şey"dir; kazancın ise bağımsız test edilebilirlik ve sıfır yan etkidir.

---

## 2027 Gözüyle SOLID: Dogma Değil, Değişim Yönetimi

Robert C. Martin'in (Uncle Bob) popülerleştirdiği SOLID prensipleri 20 yılı aşkın süredir hayatımızda. Sorun prensiplerin kendisinde değil, onları mekanik birer din kuralı gibi uygulamakta. Gelin 2000'lerin yanlış yorumları ile 2027'nin modern Java & Spring Boot pratiğini yan yana koyalım:

| Prensip | 2000'lerin Dogmatik Yorumu (Kötü) | 2027 Modern Java / Spring Boot Yorumu (İyi) |
| :--- | :--- | :--- |
| **S** — Single Responsibility | "Her sınıfta sadece 1 metot olsun." (Sınıf patlaması) | **Tek bir değişim ekseni (Actor):** Bir modül veya servis, yalnızca tek bir iş paydaşının/domain kuralının değişimiyle güncellenmelidir. |
| **O** — Open/Closed | "Her yer için soyut fabrika ve 4 katman kalıtım kur." | **Eklenti mimarisi:** Spring'in `List<Strategy>` veya `Map<String, Handler>` bean enjeksiyonu ile yeni davranışı mevcut kodu bozmadan ekle. |
| **L** — Liskov Substitution | "Alt sınıf üst sınıfın metodunu `UnsupportedOperationException` ile ezebilir." | **Davranışsal sözleşme:** Bir `interface`'i implement eden her sınıf, ön koşulları sıkılaştırmadan ve sürpriz hata fırlatmadan sözleşmeyi eksiksiz yerine getirmelidir. |
| **I** — Interface Segregation | "25 metotlu devasa `UserService` arayüzü yaz." | **Rol tabanlı küçük portlar:** Okuma (`UserReader`) ve yazma (`UserRegistrar`) arayüzlerini ayır; istemci kullanmadığı metoda bağımlı olmasın. |
| **D** — Dependency Inversion | "Her sınıfın başına mutlaka `I` koyup tek implementasyonlu interface aç." | **Mimari sınırda soyutlama:** İş mantığı (Domain) dış dünyaya (PostgreSQL, Stripe, Kafka) doğrudan değil, kendi tanımladığı Port arayüzleri üzerinden bağlanır. |

Dikkat ederseniz modern yorumun merkezinde tek bir kelime var: **Değişim maliyeti.** SOLID, kodunuzu "güzel" göstermek için değil, 6 ay sonra gelecek yeni iş kuralını 3 günde değil 30 dakikada, başka yerleri kırmadan canlıya alabilmeniz için vardır.

---

## Modern Java ve Spring Boot ile Temiz OOP Tasarımı

Teoriyi bir kenara bırakıp gerçek bir senaryoya bakalım. Bir e-ticaret sisteminde ödeme sağlayıcılarını (Stripe, Iyzico, Apple Pay) yönettiğimizi düşünelim. Kötü yaklaşımda tek bir `PaymentService` içinde `if (provider.equals("STRIPE")) ... else if (...)` uzar gider.

Modern Java 21–25 ve Spring Boot yaklaşımında ise **veri taşıyıcılarını değişmez `record`**, **davranış sınırını `interface`**, **yönlendirmeyi ise Spring'in kompozisyon gücüyle** kurarız:

```java
package com.bible.payment.domain;

import java.math.BigDecimal;

// 1. Değişmez (Immutable) Değer Nesneleri — sıfır boilerplate, güvenli veri akışı
public record PaymentCommand(String orderId, BigDecimal amount, String currency, PaymentProvider provider) {
    public PaymentCommand {
        if (amount == null || amount.signum() <= 0) {
            throw new IllegalArgumentException("Ödeme tutarı pozitif olmalıdır.");
        }
    }
}

public record PaymentReceipt(String transactionId, PaymentProvider provider, boolean approved) {}

public enum PaymentProvider { STRIPE, IYZICO, APPLE_PAY }

// 2. Küçük, odaklanmış Port arayüzü (ISP & DIP)
public interface PaymentGateway {
    PaymentProvider supports();
    PaymentReceipt charge(PaymentCommand command);
}
```

Şimdi iki farklı adaptör (sağlayıcı) yazalım. Dikkat edin: sınıflar `package-private` bile olabilir; dış dünya sadece `PaymentGateway` sözleşmesini bilmelidir (Spring Modulith'in en sevdiği kapsülleme tekniği!).

```java
package com.bible.payment.infrastructure;

import com.bible.payment.domain.*;
import org.springframework.stereotype.Component;
import java.util.UUID;

@Component
class StripeGateway implements PaymentGateway {
    @Override
    public PaymentProvider supports() {
        return PaymentProvider.STRIPE;
    }

    @Override
    public PaymentReceipt charge(PaymentCommand command) {
        // Stripe HTTP/3 API çağrısı (Resilience4j ile sarılmış)
        return new PaymentReceipt("str_" + UUID.randomUUID(), supports(), true);
    }
}

@Component
class IyzicoGateway implements PaymentGateway {
    @Override
    public PaymentProvider supports() {
        return PaymentProvider.IYZICO;
    }

    @Override
    public PaymentReceipt charge(PaymentCommand command) {
        // Iyzico entegrasyonu
        return new PaymentReceipt("iyz_" + UUID.randomUUID(), supports(), true);
    }
}
```

Ve işte **Open/Closed** ile **Dependency Inversion** prensiplerinin Spring Boot'ta şölene dönüştüğü an:

```java
package com.bible.payment.application;

import com.bible.payment.domain.*;
import org.springframework.stereotype.Service;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

@Service
public class PaymentOrchestrator {

    private final Map<PaymentProvider, PaymentGateway> gateways;

    // Constructor Injection: @Autowired yazmaya gerek yok, bağımlılıklar şeffaf ve final!
    public PaymentOrchestrator(List<PaymentGateway> gatewayList) {
        this.gateways = gatewayList.stream()
                .collect(Collectors.toUnmodifiableMap(
                        PaymentGateway::supports,
                        Function.identity()
                ));
    }

    public PaymentReceipt process(PaymentCommand command) {
        PaymentGateway gateway = gateways.get(command.provider());
        if (gateway == null) {
            throw new IllegalStateException("Desteklenmeyen sağlayıcı: " + command.provider());
        }
        return gateway.charge(command);
    }
}
```

Bu tasarımda yarın ürün ekibi *"Apple Pay de ekleyelim"* dediğinde `PaymentOrchestrator` sınıfının **tek bir satırına bile dokunmazsınız.** Sadece yeni bir `ApplePayGateway` bileşeni yazarsınız; Spring Boot onu otomatik keşfeder, haritaya ekler ve sistem çalışır. Üstelik `PaymentOrchestrator`'ı Spring context'ini hiç ayağa kaldırmadan, milisaniyeler içinde saf JUnit ile test edebilirsiniz.

> **Mühendis Notu:** "Her servisin bir interface'i olmalı" mitini 2027'de artık gömelim. Eğer `OrderValidator` sınıfının yalnızca tek bir gerçek implementasyonu varsa ve dış bir sistemle (DB, HTTP, Queue) konuşmuyorsa, boşuna `OrderValidatorImpl` açıp kod tabanını çöplüğe çevirmeyin. Soyutlamayı sadece **gerçek bir sınırda** veya **çoklu strateji** gerektiğinde kullanın.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Anemik Domain Model + Tanrı Servis (God Service) Sendromu:** JPA `@Entity` sınıflarını sadece Lombok `@Data` ile süslenmiş aptal veri poşetlerine çevirip, tüm iş kurallarını 1.800 satırlık `OrderService` içine yığmak. Çözüm: Durum değiştiren iş kurallarını (`order.cancel()`, `order.applyDiscount()`) nesnenin kendi içine koyun; servisler sadece akışı orkestre etsin.
2. **`@Autowired` Field Injection Bağımlılığı:** Alan enjeksiyonu, bir sınıfın gizlice 12 farklı servise bağımlı olduğunu saklar. Constructor injection kullandığınızda 7. parametreyi eklerken *"Dur bir dakika, bu sınıf çok fazla iş yapıyor (SRP ihlali!)"* diye acıyı hemen hissedersiniz.
3. **Aşırı DRY Uğruna Yanlış Soyutlama:** İki farklı iş kuralı bugün tesadüfen aynı koda sahip diye onları ortak bir `AbstractBaseService` içine tıkıştırmak. İki ay sonra kurallar ayrıştığında `if (isB2B)` bayraklarıyla dolu bir spagettiye kavuşursunuz. **Yanlış soyutlama, kod tekrarından çok daha pahalıdır.**
4. **LSP İhlali Yaratan "Yarım" Implementasyonlar:** Bir arayüzü implement edip işine gelmeyen metotta `throw new UnsupportedOperationException()` fırlatmak. Bu, arayüzün fazla şişman olduğunun (ISP ihlali) en net sinyalidir.

---

## Özet ve Altın Kurallar

- **Kompozisyon varsayılandır:** Kalıtımı (`extends`) yalnızca dar ve bilinçli tip hiyerarşilerinde kullanın; davranış paylaşımını constructor üzerinden enjekte edilen küçük bileşenlerle çözün.
- **Veriyi değişmez, davranışı modüler tutun:** Modern Java'da `record` ile güvenli veri taşıyıcıları kurun, iş kurallarını ilgili domain nesnelerinin içinde kapsülleyin.
- **SOLID bir kontrol listesi değil, pusuladır:** Her sınıf için anlamsız `Impl` açmak yerine, sadece gerçek değişim eksenlerinde ve mimari sınırlarda soyutlama yapın.
- **Constructor Injection zorunluluktur:** Hem bağımlılıkları `final` yaparak thread-safe (özellikle Virtual Threads çağında kritik) hâle getirir hem de şişen sınıfları anında ifşa eder.

---

## Pratik Görev

Eski bir projede karşınıza şu metot çıktı:

```java
@Service
public class NotificationService {
    @Autowired private SmtpClient smtpClient;
    @Autowired private TwilioClient twilioClient;
    @Autowired private FirebaseClient firebaseClient;

    public void send(String channel, String recipient, String message) {
        if ("EMAIL".equals(channel)) {
            smtpClient.sendMail(recipient, message);
        } else if ("SMS".equals(channel)) {
            twilioClient.sendSms(recipient, message);
        } else if ("PUSH".equals(channel)) {
            firebaseClient.push(recipient, message);
        } else {
            throw new IllegalArgumentException("Bilinmeyen kanal: " + channel);
        }
    }
}
```

**Görevin:**
1. Bu sınıfı modern Java 21–25 ve Spring Boot prensipleriyle yeniden tasarla:
   - `NotificationCommand` adında, boş alıcı/mesaj kontrolü yapan bir `record` ve `ChannelType` enum'u oluştur.
   - `NotificationSender` port arayüzünü tanımla ve `EMAIL`, `SMS`, `PUSH` adaptörlerini `package-private` Spring bileşenleri olarak ayır.
   - `NotificationService`'i `@Autowired` field injection'dan kurtarıp `Map<ChannelType, NotificationSender>` kullanan bir orkestratöre dönüştür.
2. **Bonus Düşünce Sorusu:** Bir kullanıcıya aynı anda hem `EMAIL` hem `PUSH` göndermek isteseydik, bu yeni tasarımda kodu bozmadan nasıl bir kompozisyon kurardın? (İpucu: Bir sonraki derste göreceğimiz Fonksiyonel Kompozisyon ve Stream API burada harika bir köprü kuracak!)

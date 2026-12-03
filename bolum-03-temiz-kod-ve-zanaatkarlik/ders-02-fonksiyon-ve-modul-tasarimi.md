# Bölüm 3 — Ders 2: Fonksiyon ve Modül Tasarımı: Tek Sorumluluk ve Bilişsel Yük

Ders 1'de `OrderMgr` gibi çöp tenekesi isimlerden kurtulup kodu cümle gibi okutmayı öğrendik. Ama itiraf edelim: Bir metoda dünyanın en şık ismini versen bile, içine 180 satır, beş kat iç içe geçmiş `if-else` bloğu, üç farklı veritabanı sorgusu ve bir de e-posta gönderimi tıkıştırdıysan, yaptığın tek şey spagettiye papyon takmaktır.

Bir gün production'da bir kampanya indirimi yanlış hesaplanıyor diye kodu açtığını düşün. `applyCheckoutRules` metoduna giriyorsun. 12. satırda bir `discount` değişkeni tanımlanmış, 48. satırda mutasyona uğramış, 93. satırda bir `if` bloğu içinde sıfırlanmış, 140. satırda ise gizlice bir Kafka eventi fırlatılmış. O an beynindeki RAM dolmaya başlar. Psikolojide buna **Bilişsel Yük (Cognitive Load)** denir: İnsan beyninin çalışma belleği aynı anda ortalama yalnızca **4 ila 5 bağımsız kavramı** tutabilir. Bir fonksiyonu anlamak için parmağını ekranda tutmak veya not defterine değişken değeri yazmak zorunda kalıyorsan, sorun sende değil; fonksiyonun tasarımındadır.

## Tek Sorumluluk (SRP) Yanılgısı: "Tek Bir İş" Ne Demek?

Tek Sorumluluk İlkesi (Single Responsibility Principle — SRP), yazılım dünyasında en çok ezberlenen ama en çok yanlış uygulanan ilkedir. Birçok geliştirici bunu *"Her fonksiyon en fazla 5–10 satır olmalı ve tek bir satırlık iş yapmalı"* şeklinde anlar. Sonuç? **Ravioli Code:** Bir iş akışını anlamak için 14 farklı tek satırlık yardımcı metot arasında pinpon topu gibi sekip durduğun bir dosya!

SRP aslında satır sayısıyla değil, **değişim ekseniyle** ilgilidir. Bir fonksiyonun veya sınıfın değişmek için yalnızca **tek bir nedeni** olmalıdır. Bir metot hem KDV hesaplıyor, hem stok düşüyor, hem de PDF fatura üretiyorsa üç farklı departmanın (finans, depo, tasarım) her talebinde aynı metoda dokunmak zorunda kalırsın.

Fonksiyonları okunabilir tutmanın asıl sırrı, satır saymak değil iki pratik tekniktir:
1. **Erken Çıkış (Guard Clauses):** Hata ve sınır durumlarını metodun en başında ele alıp çık. İç içe geçmiş "Hadouken" `if` piramitlerini düzleştir.
2. **Tek Soyutlama Seviyesi (SLAP — Single Level of Abstraction Principle):** Bir orkestrasyon metodunun içinde üst seviye iş adımları okunmalı; alt seviye JSON parse etme veya regex detayları ayrı yardımcı metotlara çekilmelidir.

Aşağıdaki klasik "piramit" tuzağına ve onun temizlenmiş haline bakalım:

```java
// ❌ Kötü: Yüksek bilişsel yük, iç içe dallanmalar, karışık soyutlama seviyeleri
@Service
public class CheckoutService {

    public Receipt checkout(Cart cart, Customer customer, boolean sendEmail) {
        if (cart != null && !cart.items().isEmpty()) {
            if (customer.isActive()) {
                BigDecimal total = BigDecimal.ZERO;
                for (CartItem item : cart.items()) {
                    total = total.add(item.price().multiply(BigDecimal.valueOf(item.qty())));
                }
                if (customer.tier() == Tier.GOLD) {
                    total = total.multiply(new BigDecimal("0.90"));
                }
                PaymentResult result = paymentGateway.charge(customer.cardToken(), total);
                if (result.isSuccess()) {
                    Receipt receipt = receiptRepository.save(Receipt.from(cart, total));
                    if (sendEmail) {
                        emailClient.send(customer.email(), "Siparişiniz alındı: " + receipt.id());
                    }
                    return receipt;
                } else {
                    throw new PaymentFailedException(result.errorCode());
                }
            } else {
                throw new InactiveCustomerException(customer.id());
            }
        } else {
            throw new EmptyCartException();
        }
    }
}
```

Şimdi aynı akışı erken çıkışlar, tek soyutlama seviyesi ve net sorumluluk dağılımıyla yeniden yazalım:

```java
// ✅ İyi: Düz akış, tek soyutlama seviyesi, okurken zihni yormaz
@Service
public class CheckoutService {

    private final PricingCalculator pricingCalculator;
    private final PaymentGateway paymentGateway;
    private final ReceiptRepository receiptRepository;
    private final ApplicationEventPublisher eventPublisher;

    public Receipt checkout(CheckoutCommand command) {
        validateCheckoutEligibility(command.cart(), command.customer());

        Money payableAmount = pricingCalculator.calculatePayableAmount(command.cart(), command.customer());
        paymentGateway.chargeOrThrow(command.customer().cardToken(), payableAmount);

        Receipt receipt = receiptRepository.save(Receipt.issue(command.cart(), payableAmount));
        eventPublisher.publishEvent(new CheckoutCompletedEvent(receipt.id(), command.customer().id()));
        return receipt;
    }

    private void validateCheckoutEligibility(Cart cart, Customer customer) {
        if (cart.isEmpty()) {
            throw new EmptyCartException();
        }
        if (!customer.isActive()) {
            throw new InactiveCustomerException(customer.id());
        }
    }
}

public record CheckoutCommand(Cart cart, Customer customer) {}
```

Dikkat et: `checkout` metodu artık 6 satırda tüm iş hikâyesini yukarıdan aşağıya düz bir çizgi halinde anlatıyor. E-posta gönderimi `boolean sendEmail` flag'inden kurtarılıp bir `CheckoutCompletedEvent` olayına devredildi; böylece ödeme akışı e-posta sunucusunun yavaşlığından veya şablon değişikliklerinden tamamen izole oldu.

> **Altın Kural:** Bir fonksiyonu okurken iç içe 2 seviyeden fazla girinti (indentation) görüyorsan, orada ya eksik bir erken çıkış (guard clause) ya da dışarı çıkarılmayı bekleyen bir domain kavramı vardır.

## Bilişsel Yükü Azaltmak: Derin Modüller vs. Sığ Modüller

John Ousterhout'un modern yazılım tasarımına kazandırdığı en güçlü metaforlardan biri **Derin Modül (Deep Module)** kavramıdır. Bir modülü dikdörtgen gibi düşün: Üst kenarı dışarıya açtığı arayüz (metot imzaları, parametreler, konfigürasyon), yüksekliği ise içeride üstlendiği gerçek işlevsellik ve gizlediği karmaşıklıktır.

```text
      SIĞ MODÜL (Shallow)                     DERİN MODÜL (Deep)
  +---------------------------+               +---------------+
  |  Geniş, karmaşık arayüz   |               | Basit arayüz  |
  |  (çok parametre, çok sınıf)|              +---------------+
  +---------------------------+               |               |
  |   Az iş, düşük gizleme    |               |  Zengin iş,   |
  +---------------------------+               |  kapsüllenmiş |
                                              |  karmaşıklık, |
  ❌ Okuyucu her detayı bilmek                |  güçlü        |
     zorunda kalır.                           |  varsayılanlar|
                                              +---------------+
                                              ✅ Okuyucu sadece
                                                 ne istediğini söyler.
```

İyi bir modül **derindir**: Dışarıya küçük, anlaşılır bir yüzey (örneğin 2–3 temiz metot) sunar; retry mekanizmasını, cache yönetimini, format dönüşümünü ve hata yakalamayı kendi içinde kapsüller. Örneğin Java'nın `HttpClient` veya Spring'in `RestClient` arayüzü derin modüllere güzel birer örnektir: Tek bir akıcı çağrıyla arka planda bağlantı havuzu, HTTP/2–HTTP/3 müzakeresi ve TLS el sıkışması halledilir.

Derin ve temiz bir arayüz için iki küçük ama etkili kural daha vardır:
- **Parametre Diyeti:** Bir metot 3'ten fazla parametre alıyorsa, o parametreler aslında bir arada yaşaması gereken bir kavramdır. Bunları bir Java `record` içine topla (`SearchInvoicesCriteria`, `CheckoutCommand`).
- **Komut-Sorgu Ayrımı (CQS — Command-Query Separation):** Bir metot ya bir soru sorup cevap döndürsün (*query*, yan etkisiz) ya da sistemin durumunu değiştirsin (*command*). `calculateDiscount()` metodunun gizlice veritabanına "indirim sorgulandı" kaydı atması, gelecekteki bir mühendise kurulmuş saatli bombadır.

## 2027'de Modül Tasarımı: Spring Modulith ile Gerçek Sınırlar

Son on yılın "her şey mikroservis olsun" rüzgârı 2027 itibarıyla yerini çok daha olgun bir mühendislik gerçeğine bıraktı: **Önce sınırları jilet gibi keskin bir Modüler Monolit kur; gerçekten ölçeklenme veya ekip ayrımı gerektiğinde ilgili modülü mikroservise çıkar.**

Klasik Spring projelerinde en büyük mimari hata, kodu teknik katmanlara göre paketlemektir (`com.app.controller`, `com.app.service`, `com.app.repository`). Bu yapı, projenin 6. ayında 150 sınıfın aynı klasörde birbirine dolandığı "büyük bir çamur topuna" (Big Ball of Mud) dönüşür.

Bunun yerine **özellik/modül bazlı paketleme (package-by-feature)** ve **Spring Modulith** kullanırız. Her iş alanı (`order`, `billing`, `inventory`) kendi kök paketinde yaşar. Dışarıya yalnızca açıkça izin verilen API ve olaylar (`record`) açılır; repository'ler ve iç servisler `internal` paketinde veya Java'nın `package-private` görünürlüğünde saklanır.

```text
com.acme.commerce
├── order
│   ├── OrderApi.java                  (public — dış sözleşme)
│   ├── OrderPlacedEvent.java          (public record — modüller arası olay)
│   └── internal
│       ├── OrderService.java          (modül içi uygulama)
│       └── OrderRepository.java       (başka modül erişemez!)
└── billing
    ├── BillingApi.java                (public)
    └── internal
        └── OrderEventListener.java    (@ApplicationModuleListener ile dinler)
```

Üstelik bu sınırları sadece "lütfen kurala uyalım" diyerek iyi niyete bırakmıyoruz. Spring Modulith ile tek bir JUnit testi yazarak mimari sınırları CI/CD pipeline'ında zorunlu kılıyoruz:

```java
class ModularityTests {

    @Test
    void verifiesModularStructure() {
        ApplicationModules modules = ApplicationModules.of(CommerceApplication.class);
        modules.verify(); // billing modülü order.internal paketine dokunursa build kırılır!
    }
}
```

> **Mühendis Notu:** Net modül sınırları 2027'de yalnızca ekiplerin birbirinin ayağına basmaması için değil, AI kodlama ajanlarına (coding agents) güvenli çalışma alanı çizmek için de hayati önem taşır. `modules.verify()` gibi otomatik mimari testler, hem insanın hem de AI ajanının yanlışlıkla modül sınırını delip spagetti bağımlılık üretmesini anında yakalar.

## Gerçek Hayatta Ne Zaman Patlar?

Fonksiyon ve modül tasarımında teoride her şey güzeldir, ama üretim ortamında en çok şu dört tuzak sistemi kilitler:

1. **Boolean Flag Parametreleri:** `generateReport(period, true, false)` gibi bir metot gördüğünde bil ki o metot aslında iki ya da dört farklı işi tek gövdeye sıkıştırmıştır. Boolean flag yerine niyeti açık ayrı metotlar (`generateSummaryReport`, `generateDetailedAuditReport`) veya tipli bir `enum` kullan.
2. **Aşırı Parçalama (Premature Decomposition):** "Kısa olsun" takıntısıyla birbiriyle sıkı sıkıya bağlı 15 satırlık bir algoritmayı 6 ayrı private metoda bölmek. Okuyucu her satırda yukarı aşağı kaydırma yapıyorsa bilişsel yükü azaltmamış, ikiye katlamışsındır.
3. **Gizli Zamansal Bağımlılık (Temporal Coupling):** `initContext()` çağrılmadan `calculate()` çağrıldığında sessizce yanlış sonuç dönen sınıflar. Nesne oluşturulduğu anda (constructor veya factory metodu ile) geçerli bir durumda olmalıdır; yarım yamalak başlatılmış nesneler production'da mutlaka patlar.
4. **Döngüsel Modül Bağımlılıkları (Circular Dependencies):** `order` modülü `billing`'i, `billing` de `order`'ı doğrudan çağırıyorsa artık iki modülün değil, tek bir devasa düğümün vardır. Bu düğümü çözmenin en temiz yolu `ApplicationEventPublisher` ile asenkron/olay güdümlü iletişim kurmaktır.

## Özet ve Altın Kurallar

- **Hedef satır sayısı değil, düşük bilişsel yüktür:** Bir fonksiyonu tek bakışta, zihninde 4'ten fazla değişken tutmadan anlayabiliyorsan boyutu doğrudur.
- **Düz akış ve tek soyutlama seviyesi kullan:** Guard clause'larla iç içe `if` piramitlerini yık; orkestrasyon metotlarını alt seviye detaylardan arındır.
- **Derin modüller tasarla:** Dışarıya dar ve sade bir arayüz sun, karmaşıklığı ve varsayılanları içeride kapsülle.
- **Katmana göre değil, iş alanına göre paketle:** Spring Modulith ve `package-private` görünürlük ile modül sınırlarını derleme ve test aşamasında garanti altına al.
- **Yan etkileri saklama:** Bir sorgu metodu veri değiştirmemeli; çapraz iş akışları (e-posta, bildirim, analitik) ana akışa gömülmek yerine olaylarla (events) ayrıştırılmalıdır.

## Pratik Görev

Aşağıdaki Spring Boot metodunu incele. İç içe koşullar, boolean parametre tuzağı ve karışık sorumluluklar barındırıyor:

```java
@Service
public class CourseEnrollmentService {

    public Enrollment enroll(Student student, Course course, boolean applyEarlyBird, boolean notifyAdvisor) {
        if (student != null && student.isActive()) {
            if (!course.isFull()) {
                BigDecimal fee = course.baseFee();
                if (applyEarlyBird && LocalDate.now().isBefore(course.earlyBirdDeadline())) {
                    fee = fee.multiply(new BigDecimal("0.80"));
                }
                if (student.walletBalance().compareTo(fee) >= 0) {
                    student.deduct(fee);
                    Enrollment saved = enrollmentRepository.save(new Enrollment(student.id(), course.id(), fee));
                    if (notifyAdvisor && student.advisorEmail() != null) {
                        mailService.send(student.advisorEmail(), "Yeni kayıt: " + course.title());
                    }
                    return saved;
                } else {
                    throw new InsufficientBalanceException();
                }
            } else {
                throw new CourseFullException();
            }
        } else {
            throw new IllegalStateException("Öğrenci aktif değil");
        }
    }
}
```

**Görevin:**
1. İç içe geçmiş tüm `if` bloklarını **guard clauses** kullanarak düz bir akışa çevir.
2. Fiyat hesaplamasını ayrı, test edilebilir bir sınıfa (`TuitionCalculator`) ve danışman bildirimini `ApplicationEventPublisher` ile yayınlanan bir `StudentEnrolledEvent` record'una ayır.
3. `applyEarlyBird` ve `notifyAdvisor` boolean flag'lerini ortadan kaldırarak metodun imzasını bir `EnrollmentRequest` record'u ile sadeleştir.

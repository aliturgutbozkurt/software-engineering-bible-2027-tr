# Bölüm 6 — Ders 4: Anti-Pattern Avcılığı: God Object, Spaghetti ve Over-Engineering

Yazılım dünyasında iki farklı cehennem vardır. Birinci cehennemde, 3.400 satırlık `OrderManagerService.java` dosyası yaşar: içinde 18 tane enjekte edilmiş repository, PDF üretimi, e-posta gönderimi, indirim hesabı ve bir de nedense kullanıcı şifre sıfırlama metodu bulunur. Herkes o dosyaya dokunmaktan korkar; bir satır değiştirsen alakasız bir yerde yangın çıkar.

İkinci cehennem ise çok daha "şık" görünür: Veritabanından tek bir kullanıcı kaydı okuyup JSON döneceksin ama karşında `AbstractUserRetrievalStrategyFactoryProviderImpl` diye 7 katmanlı bir labirent vardır. Geliştirici (ya da 2027'de başıboş bırakılmış bir **Agentic Coding** asistanı) 15 satırlık iş için 12 dosya ve 4 tasarım deseni üretmiştir.

İlk üç derste tasarım desenlerinin gücünü öğrendik. Şimdi o gücü zehre çeviren **Anti-Pattern**'leri yakalayıp masaya yatırma zamanı. Çünkü iyi bir Staff Engineer'ı junior'dan ayıran şey kaç tane desen bildiği değil, **ne zaman desen kullanmayacağını** bilmesidir.

---

## 1. God Object: Her Şeyi Bilen, Her PR'da Çakışan Dev Sınıflar

**God Object (Tanrı Nesnesi)**, tek sorumluluk ilkesini (SRP) paramparça edip sistemdeki tüm iş mantığını kendi üzerine çeken devasa sınıftır. Ders 1'de neden Constructor Injection kullanmamız gerektiğini söylemiştik; işte en büyük ödülü burada ortaya çıkar: Kurucusunda 10+ bağımlılık gören her mühendis, o sınıfın bir God Object'e dönüştüğünü ilk bakışta anlar!

```java
// KIRMIZI BAYRAK: 8+ bağımlılık, 4 farklı iş alanı tek sınıfta!
@Service
public class OrderSuperService {
    private final OrderRepository orders;
    private final StockRepository stocks;
    private final PaymentClient payments;
    private final SmtpClient mail;
    private final PdfGenerator pdf;
    private final LoyaltyRepository loyalty;
    private final KafkaTemplate<String, String> kafka;
    private final AuditRepository audits;

    // 1.800 satır karışık iş mantığı...
}
```

God Object'i tek gecede "her şeyi baştan yazalım" diyerek yok etmeye kalkarsan proje durur. Doğru ameliyat **kademeli parçalama (Incremental Decomposition)** yöntemidir:
1. Önce yan etkileri (e-posta, sadakat puanı, Kafka) Ders 3'teki gibi Spring Events ile dışarı çıkar.
2. İlgili veri ve davranışı kendi domain modeline taşı (örneğin `order.cancel(reason)` metodunu `OrderSuperService`'ten alıp `Order` sınıfının içine koy).
3. Geriye kalan orkestrasyonu sadece 3-4 net bileşene delege eden ince bir Facade (Ders 2) veya dikey dilim (Vertical Slice) servislerine böl.

> **Altın Kural:** Bir Spring servisinin kurucusunda **5'ten fazla bağımlılık** görüyorsan dur ve sor: *"Bu sınıf birden fazla iş bağlamının (bounded context) işini mi yapıyor?"* Çoğu zaman cevap evettir.

---

## 2. Spaghetti Code ve Big Ball of Mud: Görünmez Bağımlılık Ağları

**Spaghetti Code**, kontrol akışının ve bağımlılıkların düğümlendiği, bir ucu çektiğinde bambaşka bir modülün koptuğu koddur. Kurumsal Spring Boot projelerinde en yaygın hali şudur: `BillingModule` gider, `InventoryModule`'ün doğrudan `StockJpaRepository`'sini enjekte eder ve veritabanı tablosuna direkt yazar.

```text
  SPAGHETTI (Big Ball of Mud)               MODÜLER SINIRLAR (Spring Modulith)
  ===========================               ==================================

   [Order] <-----> [Billing]                 [Order API] ---Event---> [Billing]
      ^  \           /  ^                         |                       |
      |   \         /   |                    (internal)              (internal)
      v    v       v    v                         v                       v
  [Stock] <-----> [Shipping]                 [OrderRepo]            [InvoiceRepo]
  (Herkes herkesin DB tablosunda!)           (Dışarıdan erişim DERLEME/TEST HATASI!)
```

2027'de spagetti kodu sadece "code review'da dikkat edelim" diyerek engelleyemezsin; insan yorulur, deadline sıkıştırır. Bunun yerine mimari kuralları **otomatik testlere** bağlarsın. **Spring Modulith** ve **ArchUnit** bu işin bekçi köpekleridir:

```java
class ArchitectureFitnessTest {

    // 1. Spring Modulith: Modüller arası yasa dışı iç paket erişimlerini ve döngüleri yakalar
    @Test
    void verifyModularStructure() {
        ApplicationModules.of(EcommerceApplication.class).verify();
    }

    // 2. ArchUnit: Controller'ların doğrudan Repository'ye uzanmasını yasaklar
    @Test
    void controllersShouldNotAccessRepositoriesDirectly() {
        JavaClasses classes = new ClassFileImporter().importPackages("com.example.shop");

        noClasses()
                .that().resideInAPackage("..web..")
                .should().dependOnClassesThat().resideInAPackage("..repository..")
                .check(classes);
    }
}
```

Bu iki test CI pipeline'ında çalıştığı sürece, hiç kimse (ne aceleci bir geliştirici ne de bir AI kodlama ajanı) spagetti bağımlılıkları `main` branch'ine sokamaz.

---

## 3. Over-Engineering ve "Desen Bağımlılığı" (Patternitis)

Anti-pattern'lerin en sinsi olanı **Over-Engineering (Aşırı Mühendislik)**'tir; çünkü kendini *"Temiz Kod"* ve *"İleriye Dönük Tasarım"* maskesiyle gizler.

Şu senaryo tanıdık mı?
- Uygulamada sadece tek bir `UserService` implementasyonu var ve önümüzdeki 5 yıl boyunca ikincisi olmayacak; ama alışkanlıktan hem `UserService` arayüzü hem `UserServiceImpl` sınıfı yazılmış.
- Basit bir `GET /api/products/{id}` isteği şu yolculuğa çıkıyor: `Controller -> Facade -> Service -> Handler -> Strategy -> Mapper -> Repository -> Entity -> DomainModel -> ResponseDto`.
- Henüz 500 kullanıcısı olan bir girişim için 14 mikroservis, Kafka, Kubernetes service mesh ve CQRS kurulmuş.

> **Mühendis Notu (2027 Agentic Coding Uyarısı):** Yapay zekâ kodlama ajanları, *"enterprise-grade"* veya *"clean architecture"* dediğinde gereksiz arayüzler, tek kullanımlık factory'ler ve aşırı soyutlamalar üretmeye bayılır. Ajanlara prompt verirken mutlaka sınır koy: *"Tek implementasyon için interface açma, YAGNI ilkesine uy, en sade Java `record` yapısını kullan."*

Aşırı mühendisliğe karşı en etkili aşı **Üç Kuralı (Rule of Three)** ve **YAGNI (You Aren't Gonna Need It)** ilkeleridir:
- Bir deseni veya soyutlamayı **1. kez** gördüğünde doğrudan düz kod yaz.
- **2. kez** benzer bir ihtiyaç çıktığında biraz buruş ama hâlâ bekle.
- **3. kez** aynı değişim ekseni karşına çıktığında işte o zaman Strategy, Factory veya ortak soyutlama kur!

### Anti-Pattern Teşhis ve Tedavi Tablosu

| Anti-Pattern | Kırmızı Bayrak (Code Smell) | Cerrahi Tedavi |
| :--- | :--- | :--- |
| **God Object** | 8+ constructor bağımlılığı, 1.000+ satır sınıf, sürekli merge conflict | Sorumlulukları dikey dilimlere böl, yan etkileri Spring Events'e çıkar |
| **Spaghetti Code** | Derin `if-else` piramitleri, döngüsel bağımlılık, başka modülün repo'suna erişim | Guard clauses (early return), Spring Modulith sınırları ve ArchUnit testleri |
| **Over-Engineering** | Tek implementasyonlu `*Impl` sınıfları, gereksiz katman/DTO kopyalama | YAGNI + Üç Kuralı; kullanılmayan soyutlamaları cesurca sil |
| **Anemic Domain** | Tüm iş kuralları servislerde, entity'ler sadece boş getter/setter çantası | İş kurallarını (invariants) `record` compact constructor'a veya entity metotlarına taşı |

---

## Gerçek Hayatta Ne Zaman Patlar?

1. **Merge Conflict Fırtınası:** Ekip 4 kişiden 15 kişiye çıktığında, herkes aynı `OrderSuperService` dosyasına dokunduğu için haftanın yarısı rebase ve conflict çözmekle geçer.
2. **Yeni Geliştirici Felci (Onboarding Paralysis):** Aşırı mühendislik yapılmış bir projede yeni başlayan kıdemli bir mühendis bile *"Bu butona basınca veritabanına ne yazılıyor?"* sorusunun cevabını bulmak için 9 farklı sınıf gezmek zorunda kalır.
3. **Domino Etkisi Arızaları:** Spagetti kodda kargo ücretini değiştirdiğin bir commit, hiç beklemediğin bir yerde fatura kesimini bozar; çünkü iki modül gizlice aynı değişkeni paylaşıyordur.
4. **"Büyük Yeniden Yazım" (Big Rewrite) Tuzağı:** Kod çürüyünce ekipler *"Bunu atalım, 6 ayda sıfırdan temizini yazalım"* der. 6 ay 18 aya uzar, eski sistem yeni özellikler almaya devam eder ve yeni sistem de yarım kalır. Tedavi her zaman **Strangler Fig** yaklaşımıyla parça parça iyileştirmektir.

---

## Özet ve Altın Kurallar

- **Basitlik varsayılandır:** En iyi tasarım deseni, o problemi hiç desen kullanmadan 20 satırda tertemiz çözebildiğin durumdur.
- **Üç Kuralını uygula:** Henüz var olmayan "yarın bir gün belki lazım olur" senaryoları için soyutlama inşa etme.
- **Mimariyi testle koru:** Spagetti kodu engellemek için sadece insan dikkatine güvenme; ArchUnit ve Spring Modulith `verify()` testlerini CI'a ekle.
- **Büyük yeniden yazımlardan kaç:** God Object'leri tek gecede yıkma; her PR'da bir sorumluluğu dışarı çıkararak (Boy Scout Rule) sistemi canlıyken iyileştir.

---

## Pratik Görev

Bir arkadaşının *"çok temiz ve kurumsal oldu"* diyerek PR açtığı şu koda code review yapıyorsun:

```java
public interface TaxRateProvider { BigDecimal getRate(); }

@Component
public class StandardTaxRateProviderImpl implements TaxRateProvider {
    public BigDecimal getRate() { return new BigDecimal("0.20"); }
}

public interface TaxCalculationStrategyFactory {
    TaxCalculationStrategy create(String type);
}

@Service
public class InvoiceSuperManager {
    private final InvoiceRepo invoiceRepo;
    private final CustomerRepo customerRepo;
    private final ProductRepo productRepo;
    private final TaxCalculationStrategyFactory taxFactory;
    private final EmailSender emailSender;
    private final SlackNotifier slackNotifier;
    private final PdfExporter pdfExporter;
    // ...
}
```

**Görevin:**
1. Bu kodda hem **Over-Engineering** hem de **God Object** kokularını tek tek işaretle ve her biri için 1 cümlelik yapıcı code review yorumu yaz.
2. Sadece Türkiye'deki sabit KDV oranını dönen `TaxRateProvider` + `StandardTaxRateProviderImpl` + `TaxCalculationStrategyFactory` kalabalığını 2027 Java'sına yakışır tek bir sade yapıya indirge.
3. `InvoiceSuperManager` içindeki yan etkileri (`EmailSender`, `SlackNotifier`, `PdfExporter`) ayırmak için mimari bir sadeleştirme planı çıkar ve `web` katmanının `repository` katmanına doğrudan erişmesini engelleyen bir **ArchUnit** testi yaz.

# Bölüm 23 — Ders 3: Kod Tabanını AI Dostu Hale Getirmek: Modülerlik, Kurallar ve Dokümantasyon

Aynı 2027 model yapay zekâ ajanını iki farklı yazılım ekibine verin. A ekibinde ajan 8 dakikada tertemiz, testleri geçmiş, mimariye tam uyumlu bir PR açar. B ekibinde ise aynı ajan 40 dakika boyunca dönüp durur, yanlış servisi çağırır, eski bir utility sınıfını kopyalar ve sonunda derlemeyi kırar.

B ekibi hemen şikâyet eder: *"Bu AI modelleri gerçek projelerde işe yaramıyor!"* Oysa sorun modelde değil, **B ekibinin 2.400 satırlık `OrderManagerServiceImpl` sınıfındadır.**

2027'de acı ama özgürleştirici bir gerçeği keşfettik: **Bir kod tabanını AI dostu hale getiren kurallar, onu kıdemli bir insan mühendis için de harika yapan kurallarla birebir aynıdır.** Yüksek kohezyon, keskin modül sınırları, açık kurallar ve hızlı geri bildirim döngüleri. Eğer yeni işe başlayan bir geliştirici kod tabanınızda haritasız kayboluyorsa, kodlama ajanı da kaybolur — üstelik ışık hızında yanlış yöne koşarak.

## Bağlam Ekonomisi: Neden Spring Modulith Ajanların En İyi Dostudur?

Modern modellerin bağlam penceresi (context window) artık devasa boyutlara ulaştı; ancak bu, ajanın kafasına tüm repoyu boşaltmanın iyi bir fikir olduğu anlamına gelmez. Büyük bağlamda **dikkat dağılması (context rot)** hâlâ gerçektir. Ajan bir özelliği değiştirmek için 35 farklı paketten dosya okumak zorundaysa, hata yapma olasılığı katlanarak artar.

Klasik katmanlı paketleme (`controller/`, `service/`, `repository/`) yerine **Spring Modulith** ile özellik/alan bazlı modülerlik kullandığınızda, ajana tertemiz bir "çalışma odası" verirsiniz:

```text
src/main/java/com/example/shop/
├── orders/                         <-- Ajanın odaklandığı tek modül
│   ├── OrderService.java           (public API — dışarıya açık)
│   ├── OrderCompletedEvent.java    (public Domain Event)
│   └── internal/                   (dış modüllerin erişimi YASAK)
│       ├── OrderEntity.java
│       ├── OrderRepository.java
│       └── OrderValidator.java
├── billing/                        <-- Sadece OrderCompletedEvent dinler
│   ├── InvoiceService.java
│   └── internal/
│       └── InvoiceGenerator.java
└── shared/                         <-- Minimal ortak tip ve kayıtlar
    └── Money.java
```

Bu yapıda ajan `orders` üzerinde çalışırken `billing/internal` paketine bakmak zorunda kalmaz; zaten baksa bile derleme ve test aşamasında **Spring Modulith** buna izin vermez! Bunu garanti altına alan test yalnızca birkaç satırdır:

```java
package com.example.shop;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;
import org.springframework.modulith.docs.Documenter;

class ModularityVerificationTest {

    private final ApplicationModules modules = ApplicationModules.of(ShopApplication.class);

    @Test
    void verifiesModularStructure() {
        // Döngüsel bağımlılık veya 'internal' paket ihlali varsa testi anında kırar
        modules.verify();
    }

    @Test
    void generatesModuleDocumentation() {
        // Ajanların ve insanların okuyabileceği güncel C4/PlantUML diyagramlarını üretir
        new Documenter(modules)
                .writeModulesAsPlantUml()
                .writeIndividualModulesAsPlantUml();
    }
}
```

> **Altın Kural:** Bir modülün ne kadar "AI dostu" olduğunu anlamanın en kolay yolu **tek bakış testidir**: Bir değişiklik için açmanız gereken dosyaların %80'i aynı klasör altında toplanıyorsa, ajanlar o kod tabanında şov yapar.

## Proje Kurallarını Kodlamak: `AGENTS.md` ve Mimari Korkuluklar

Ders 1'de gördüğümüz Spec-Driven Development yaklaşımı tek bir özelliğin sınırlarını çizer; ancak ekibinizin **her PR'da geçerli olan evrensel mühendislik standartları** da vardır. Her prompt'ta *"Lombok yerine Java record kullan, `RestTemplate` değil `RestClient` kullan, `findAll()` çağırma"* diye tekrarlamak hem yorucu hem hataya açıktır.

Çözüm iki katmanlıdır: **Niyeti belgeleyen kısa bir kural dosyası (`AGENTS.md`)** ve **ihlal edildiğinde testi kıran ArchUnit korkulukları**.

Proje kökündeki `AGENTS.md` dosyası ansiklopedi değil, jilet gibi keskin bir kontrol listesi olmalıdır:

```text
# Proje Mühendislik Kuralları (Java 25 / Spring Boot 3.4+)

## Zorunlu Standartlar
- DTO ve Value Object'ler için yalnızca Java `record` kullan; Lombok `@Data` yasaktır.
- Dış HTTP çağrılarında yalnızca `RestClient` kullan; `RestTemplate` ve `WebClient` yasaktır.
- Tüm liste dönen Repository metotları `Pageable` almalıdır; sınırsız `findAll()` yasaktır.
- Controller sınıfları doğrudan Repository enjekte edemez.

## Doğrulama Komutları
- Birim + Mimari testleri: `./mvnw test`
- Tam entegrasyon (Testcontainers): `./mvnw verify`
```

Ancak iyi bir Staff Engineer şunu bilir: **Yazılı kurallar temennidir, otomatik testler ise kanundur.** Ajanın `AGENTS.md` dosyasındaki bir kuralı unuttuğu an yakalanması için aynı kuralları **ArchUnit** ile koda dökeriz:

```java
package com.example.shop.architecture;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;

@AnalyzeClasses(packages = "com.example.shop", importOptions = ImportOption.DoNotIncludeTests.class)
public class AiGuardrailsArchTest {

    @ArchTest
    static final ArchRule controllersMustNotAccessRepositoriesDirectly =
            noClasses().that().areAnnotatedWith(RestController.class)
                    .should().dependOnClassesThat().haveSimpleNameEndingWith("Repository")
                    .because("Controller katmanı iş kuralları ve transaction sınırları için Service katmanını çağırmalıdır.");

    @ArchTest
    static final ArchRule legacyRestTemplateIsForbidden =
            noClasses().should().dependOnClassesThat().areAssignableTo(RestTemplate.class)
                    .because("Spring Boot 3.4+ standardımız gereği timeout yapılandırılmış RestClient kullanılmalıdır.");
}
```

> **Mühendis Notu:** `because(...)` mesajlarını sıradan hata metni gibi değil, **doğrudan kodlama ajanına yazılmış bir düzeltme yönergesi** gibi yazın. Test kırıldığında ajan bu açıklamayı okur, neden hata aldığını anlar ve ikinci denemede doğru kütüphaneyi kullanarak kendi kendini düzeltir.

## Ajanlar İçin Yaşayan Dokümantasyon: ADR'ler ve İsimlendirme

Kod tabanınız ajana neyi *nasıl* yapacağını söyler; ama **neden** öyle yapıldığını söylemez. Örneğin bir projede neden `WebFlux` yerine **Java Virtual Threads** seçildiğini veya neden tüm dış API yanıtlarının `ProblemDetail` döndüğünü açıklamazsanız, ajan bir gün "iyileştirme" adı altında reaktif kod sokmaya çalışabilir.

İşte bu yüzden `docs/adr/` klasöründe tutulan 15–20 satırlık **ADR (Architecture Decision Records)** dosyaları 2027'de altın değerindedir. Aşağıdaki tablo, bir kod tabanının AI üretkenliğini nasıl doğrudan belirlediğini özetliyor:

| Özellik | AI Düşmanı Kod Tabanı | AI Dostu Kod Tabanı |
| :--- | :--- | :--- |
| **Paket Yapısı** | Katman bazlı, 1.500 satırlık God Class'lar | Spring Modulith ile özellik bazlı küçük modüller |
| **İsimlendirme** | `Helper`, `Manager`, `Util`, `processData()` | Alan diline uygun: `RefundEligibilityPolicy`, `IssueInvoiceUseCase` |
| **Standartlar** | Ekibin kafasında veya eski Confluence sayfalarında | Repoda versiyonlu `AGENTS.md` + çalışan `ArchUnit` |
| **Mimari Hafıza** | "Ali abi 2024'te öyle istemişti" | Kısa, güncel `docs/adr/*.md` dosyaları |
| **Geri Bildirim Hızı** | 12 dakikalık kırılgan testler | 15 saniyelik hızlı modül testleri + Testcontainers |

Ders 2'de konuştuğumuz üretim kalitesine ulaşmanın en sürdürülebilir yolu budur: Her PR'da aynı eksikleri elle yakalamak yerine, kaliteyi kod tabanının duvarlarına mimari test olarak kazımak.

## Sık Yapılan Hatalar ve Tuzaklar

1. **`AGENTS.md` Şişkinliği:** Kural dosyasına 15 sayfa boyunca Java'nın temel söz dizimini ve çelişkili tercihleri doldurmak, ajanın gerçekten önemli olan 10 kuralı gözden kaçırmasına yol açar. Kısa, net ve güncel tutun.
2. **Yavaş Geri Bildirim Döngüsü:** Ajanın yaptığı değişikliği doğrulamak için çalıştırdığı test komutu 8 dakika sürüyorsa, ajanik kodlamanın büyüsü bozulur. Modül bazlı testleri (ör. Spring Modulith `@ApplicationModuleTest`) saniyeler içinde çalışacak şekilde kurgulayın.
3. **Sihirli Soyutlamalar (Over-Abstraction):** 6 katmanlı gereksiz generic base-class hiyerarşileri hem insanları hem ajanları kör eder. Açık, düz ve okunabilir kod her zaman daha kolay üretilir ve bakımı yapılır.
4. **Kodu Güncelleyip ADR'yi Unutmak:** Çelişkili veya bayat dokümantasyon, hiç dokümantasyon olmamasından daha tehlikelidir; ajanı aktif olarak yanlış yönlendirir.

## Özet ve Altın Kurallar

- **AI dostu mimari, insan dostu mimaridir.** Küçük, yüksek kohezyonlu Spring Modulith modülleri ajanın bağlam ekonomisini korur.
- **Sözlü kuralları çalıştırılabilir testlere çevirin.** `AGENTS.md` ile yönü gösterin, `ArchUnit` ve `ApplicationModules.verify()` ile sınırları kilitleyin.
- **Hata mesajlarını ajanlar için optimize edin.** Açıklayıcı `because(...)` metinleri, ajanın kendi kendini düzeltme (self-healing) oranını dramatik biçimde artırır.
- **Kararların "neden"ini repoda saklayın.** Kısa ADR dosyaları ve alan diline sadık isimlendirme, halüsinasyonları en baştan engeller.

## Pratik Görev

Üzerinde çalıştığınız mevcut bir Spring Boot projesini seçin ve 30 dakikalık bir **"AI Hazırlık Makyajı"** yapın:

1. Proje köküne en fazla 25 satırlık, ekibinizin en kritik 5 kuralını ve test komutlarını içeren bir `AGENTS.md` dosyası ekleyin.
2. Projeye **ArchUnit** (veya Spring Modulith) bağımlılığını ekleyip ekibinizin en sık ihlal edilen 2 mimari kuralını (`Controller -> Repository` yasağı veya eski kütüphane yasağı gibi) açıklayıcı `because(...)` mesajlarıyla teste bağlayın.
3. Kodlama ajanınızdan bilerek bu kurallardan birini ihlal etmeye meyilli küçük bir özellik yazmasını isteyin; testin kırılıp ajanın kendi kendini nasıl düzelttiğini gözlemleyin.

# Bölüm 7 — Ders 4: Mimari Karar Kayıtları (ADR) ve Evrimsel Mimari (Evolutionary Architecture)

Her yeni ekibe katılan mühendisin ilk haftasında yaşadığı o klasik sahneyi bilirsiniz: Kodu açarsınız, tuhaf bir tasarım kararı görürsünüz ve içinizden *"Bunu kim, hangi kafayla böyle yazmış?!"* dersiniz. Kararı veren mimar 18 ay önce şirketten ayrılmıştır. Slack mesajları ücretli plan sınırında silinmiştir. Confluence'taki 40 sayfalık mimari doküman ise 2024'ten beri güncellenmemiştir.

Felsefede buna **Chesterton'ın Çiti (Chesterton's Fence)** denir: *Bir çitin oraya neden konduğunu anlamadan o çiti asla yıkma.* Yazılımda o çitin neden orada olduğunu anlatan hafıza kaydı **Mimari Karar Kayıtları (ADR — Architecture Decision Records)**, o çitin zamanla esnekçe dönüşmesini sağlayan disiplin ise **Evrimsel Mimari (Evolutionary Architecture)** dir.

## ADR (Architecture Decision Record): Kodun Yanında Yaşayan Kurumsal Hafıza

ADR, ne 30 sayfalık bürokratik bir tasarım belgesi ne de kimsenin okumadığı bir wiki sayfasıdır. Bir ADR, **tek bir önemli mimari kararı**, o kararın bağlamını, değerlendirilen alternatifleri ve kabul edilen ödünleşmeleri (trade-offs) anlatan 1–2 sayfalık, **doğrudan Git reposunda (`docs/adr/`) yaşayan** bir Markdown dosyasıdır.

En güzel yanı? Kodla birlikte Pull Request üzerinden incelenir, versiyonlanır ve asla silinmez. Bir karar değiştiğinde eski ADR silinmez; durumu `Superseded by ADR-0014` olarak güncellenir.

İşte 2027'nin en gerçekçi kararlarından birini anlatan, tertemiz bir ADR örneği:

```markdown
# ADR-0007: Semantik Arama İçin Ayrı Vektör DB Yerine PostgreSQL + pgvector Kullanımı

- **Durum:** Kabul Edildi (Accepted)
- **Tarih:** 2026-11-12
- **Karar Verenler:** Platform & Backend Mimarisi Ekibi

## Bağlam (Context)
Spring AI tabanlı yeni destek asistanımız için ~2 milyon doküman parçasında (embedding)
semantik arama yapmamız gerekiyor. Ekibimiz halihazırda PostgreSQL 17 işletiyor.

## Değerlendirilen Seçenekler
1. **Ayrı Yönetilen Vektör DB (Pinecone / Qdrant Cloud):** Çok yüksek ölçekte güçlü,
   ancak ek ağ gecikmesi, yeni bir veri senkronizasyon hattı ve aylık ek FinOps maliyeti getiriyor.
2. **PostgreSQL + pgvector (HNSW indeks):** Mevcut veritabanında ACID uyumlu,
   ilişkisel filtreleme (`tenant_id`, `role`) ile vektör aramasını tek SQL'de birleştiriyor.

## Karar (Decision)
İlk 10 milyon vektör eşiğine kadar **PostgreSQL + pgvector** kullanacağız.
Veri erişimini Ders 1'deki Hexagonal prensibe uygun olarak `VectorSearchPort` arkasına gizleyeceğiz.

## Sonuçlar ve Ödünleşmeler (Consequences)
- **Artılar:** Sıfır ek altyapı, tek backup/KVKK uyumu, düşük operasyonel yük.
- **Eksiler:** 20M+ vektör ölçeğinde RAM baskısı artabilir (p95 > 120ms olursa ADR-0007 gözden geçirilecek).
```

> **Mühendis Notu:** 2027'de `docs/adr/` klasörünün beklenmedik bir süper gücü daha ortaya çıktı: **AI Kodlama Ajanları (Agentic Coding)**. Repo içinde güncel ADR'ler bulunduğunda, AI ajanları *"Neden Kafka yerine Spring Modulith Outbox kullandık?"* bağlamını doğrudan okuyup mevcut mimariyle çelişmeyen kodlar üretiyor.

## Evrimsel Mimari: "Mükemmel İlk Tasarım" Mitosunun Sonu

Eski okul yazılım mühendisliği, projeye başlamadan önce 6 ay boyunca her detayı kusursuz planlamaya çalışırdı (Big Design Up Front). Sonuç hep aynıydı: Ürün piyasaya çıktığı gün gereksinimler değişir ve "kusursuz" mimari çökerdi.

Neal Ford ve Rebecca Parsons'ın tanımladığı **Evrimsel Mimari**, değişimi düşman değil **doğal durum** olarak kabul eder. Üç temel direği vardır:

1. **Kademeli ve Rehberli Değişim (Guided Incremental Change):** Büyük riskli yeniden yazımlar (Big Bang Rewrite) yerine küçük, güvenli adımlarla evrimleşmek.
2. **Uygunluk Fonksiyonları (Fitness Functions):** Mimari özelliklerin (performans, güvenlik, modülerlik, maliyet) bozulmadığını otomatik ölçen testler ve metrikler.
3. **Uygun Eşleşme (Appropriate Coupling):** Ders 1, 2 ve 3'te öğrendiğimiz Hexagonal, Spring Modulith ve Bounded Context sınırlarıyla değişimin etki alanını (blast radius) küçük tutmak.

```text
  [ Yeni İş İhtiyacı ] ──▶ [ Kısa ADR Yaz ] ──▶ [ Kodu & Fitness Function'ı Güncelle ]
           ▲                                                     │
           │                                                     ▼
  [ Evrimsel İyileştirme ] ◀── [ OpenTelemetry & FinOps ] ◀── [ CI/CD Doğrulaması ]
```

## Architectural Fitness Functions: Mimariyi Kodla Koruma Altına Almak

Bir mimari kural sadece toplantıda konuşulup bırakılırsa **dilektir**; CI/CD pipeline'ında veya üretim telemetrisinde otomatik ölçülüyorsa **Fitness Function**'dır.

Fitness Function'ları kapsamına ve çalışma zamanına göre dört grupta düşünebiliriz:

| Tür | Ne Zaman Çalışır? | Spring Boot & 2027 Örneği |
| :--- | :--- | :--- |
| **Atomik & Tetiklemeli** | Her PR / Build'de | ArchUnit ile `domain` paketinde Spring import yasağı; Spring Modulith `modules.verify()` |
| **Holistik & Tetiklemeli** | Staging / Release'de | Testcontainers ile uçtan uca kontrat testi, OWASP bağımlılık & SBOM taraması |
| **Atomik & Sürekli** | Üretimde (7/24) | Micrometer / OpenTelemetry ile p99 yanıt süresi < 200ms SLO alarmı |
| **Holistik & Sürekli** | Üretimde (7/24) | FinOps maliyeti (1.000 sipariş başına bulut maliyeti) veya kaos mühendisliği (Chaos) testleri |

Gelin modern bir Spring Boot 3.4+/4.0 projesinde hem katman sınırlarını hem de **Java 21–25 Virtual Threads** uyumluluğunu koruyan gerçek bir ArchUnit Fitness Function sınıfı yazalım:

```java
package com.bible.architecture;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;
import org.springframework.web.bind.annotation.RestController;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.*;
import static com.tngtech.archunit.library.dependencies.SlicesRuleDefinition.slices;

@AnalyzeClasses(
    packages = "com.bible.shop",
    importOptions = ImportOption.DoNotIncludeTests.class
)
class ArchitecturalFitnessTest {

    // 1. Ders 1 kuralı: Domain katmanı framework'lerden tamamen arınmış olmalı
    @ArchTest
    static final ArchRule domainMustBePureJava =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("org.springframework..", "jakarta.persistence..");

    // 2. Döngüsel bağımlılık (cyclic dependency) sıfır tolerans!
    @ArchTest
    static final ArchRule modulesMustBeFreeOfCycles =
        slices().matching("com.bible.shop.(*)..").should().beFreeOfCycles();

    // 3. Güvenlik & Kalite: Controller'lar doğrudan Repository'ye dokunamaz
    @ArchTest
    static final ArchRule controllersMustNotAccessRepositoriesDirectly =
        noClasses().that().areAnnotatedWith(RestController.class)
            .should().dependOnClassesThat().haveSimpleNameEndingWith("Repository");

    // 4. Kod hijyeni: System.out / printStackTrace yerine yapısal loglama (SLF4J/OTel)
    @ArchTest
    static final ArchRule noStandardOutStreams =
        noClasses().should().accessClassesThat().belongToAnyOf(System.class)
            .because("Üretimde OpenTelemetry uyumlu SLF4J logger kullanılmalıdır.");
}
```

> **Altın Kural:** Her önemli ADR'nin altına şu soruyu ekleyin: *"Bu kararın gelecekte çiğnenmesini hangi otomatik Fitness Function ile engelleyeceğiz?"* Ölçülemeyen mimari karar, ilk yoğun sprint'te buharlaşır.

## Sık Yapılan Hatalar ve Tuzaklar

- **Her Küçük Şey İçin ADR Yazmak:** "Lombok kullanalım mı?" veya "Dosya adını `camelCase` yapalım mı?" için ADR açmak ekibi bürokrasiye boğar. ADR sadece **geri dönüşü pahalı** (one-way door) mimari kararlar için yazılır.
- **Sadece Kazanan Seçeneği Yazmak:** Alternatiflerin neden elendiğini yazmayan bir ADR yarım kalmıştır. 2 yıl sonra bir mühendis *"Neden Redis yerine PostgreSQL seçtiniz?"* diye sorduğunda cevabı orada bulmalıdır.
- **Fitness Function'ları "Uyarı" Olarak Bırakmak:** Build'i kırmayan (fail etmeyen) ArchUnit testi kimsenin bakmadığı bir konsol çıktısına dönüşür. Kural ya gerçekten önemlidir ve build'i kırar, ya da gereksizdir ve silinir.
- **Eski ADR'leri Değiştirmek:** Tarihçeyi silip eski ADR'nin üstüne yazmak yerine, yeni bir ADR açıp eskisini `Superseded` işaretleyin. Mimari evrimin hikâyesi, en az son durumu kadar değerlidir.

## Özet ve Altın Kurallar

- **ADR = Hafıza + Gerekçe:** Mimari kararları kodun yanında, Git reposunda (`docs/adr/`), kısa ve dürüst ödünleşmelerle saklayın.
- **Evrimsel Mimari = Güvenli Değişim:** Geleceği kusursuz tahmin etmeye çalışmak yerine, değişime ucuzca uyum sağlayabilen sınırlar kurun.
- **Fitness Functions = Otomatik Bekçiler:** ArchUnit, Spring Modulith doğrulamaları, OpenTelemetry SLO'ları ve FinOps eşikleri ile mimari erozyonu insan dikkati yerine otomasyona emanet edin.
- **Geri dönüşü kolay kararlarda hızlı olun:** Sadece geri dönüşü pahalı kararlarda (veritabanı seçimi, iletişim protokolü, güvenlik modeli) ADR disiplini uygulayın.

## Pratik Görev

Mevcut projenizde (veya bir yan projenizde) son 6 ayda aldığınız ama yazılı bir kaydı olmayan en kritik mimari kararı seçin (örneğin *"OAuth 2.1 + Passkeys geçişi"*, *"Modüler Monolit'te kalma kararı"* veya *"PostgreSQL + pgvector seçimi"*):

1. Repo kökünde `docs/adr/0001-<karar-adi>.md` dosyasını oluşturun; Bağlam, En Az 2 Alternatif, Karar ve Ödünleşmeler bölümlerini 1 sayfayı aşmayacak netlikte doldurun.
2. Bu karardan türeyen en az **2 somut Architectural Fitness Function** kuralı belirleyin (birini ArchUnit JUnit testi olarak yazın, diğerini OpenTelemetry/Micrometer SLO veya CI kontrolü olarak ADR'nin sonuna ekleyin).

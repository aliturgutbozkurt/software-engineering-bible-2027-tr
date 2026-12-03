# Bölüm 5 — Ders 5: Monorepo vs. Polyrepo ve Modern PR Otomasyonları

Sadece tek bir satırlık değişiklik yapmak istiyorsun: Ortak `OrderCreatedEvent` DTO'suna `String currency` alanı eklenecek. Eğer kontrolsüz bir **Polyrepo** dünyasındaysan seni bekleyen ritüel şudur: `shared-events` reposuna PR aç → onay bekle → Maven Artifact `v1.4.2` yayınla → `order-service`, `billing-service`, `notification-service` repolarında ayrı ayrı `pom.xml` güncelle → 3 yeni PR aç → hepsini sırayla deploy et. Bir satır kod, iki gün efor!

Öbür uçta ise hazırlıksız bir **Monorepo** kâbusu vardır: Bir mikroservisteki README dosyasını güncellersin ve CI sistemi 75 alakasız servisi baştan derleyip 42 dakika boyunca seni bekletir.

Gördüğün gibi ne Monorepo ne de Polyrepo tek başına sihirli değnektir. 2027'de kazanan ekipler, depo (repository) topolojisini organizasyon yapısına göre seçen ve onu **modern PR otomasyonlarıyla** zırhlandıran ekiplerdir.

---

## Monorepo vs. Polyrepo: Efsaneler, Gerçekler ve 2027 Tercihi

Önce en büyük kavram yanılgısını temizleyelim: **Monorepo ≠ Monolith!** Tek bir Git reposunda birbirinden tamamen bağımsız deploy edilen 25 Spring Boot mikroservisi barındırabilirsin. Tam tersine, **Spring Modulith** kullanan tek bir modüler monolit uygulamayla hem Monorepo'nun geliştirici ergonomisini hem de sıfır dağıtık sistem maliyetini elde edebilirsin.

İki yaklaşımın 2027 gerçekleriyle karşılaştırması:

| Kriter | Monorepo | Polyrepo |
| :--- | :--- | :--- |
| **Servisler Arası Atomik Değişiklik** | Tek PR, tek commit (Mükemmel) | Çoklu PR + artifact versiyonlama (Zor) |
| **Kod & Kütüphane Paylaşımı** | Doğrudan proje referansı, tek versiyon | Internal Maven/Artifactory, "diamond dependency" riski |
| **CI/CD ve Araç İhtiyacı** | Yüksek (Build cache, path filter, Merge Queue şart) | Düşük (Her repo kendi basit pipeline'ına sahip) |
| **Erişim Kontrolü (RBAC)** | Klasör bazlı (`CODEOWNERS`), daha gevşek | Repo bazlı, katı güvenlik izolasyonu |
| **Git Performansı** | Büyük ölçekte `git sparse-checkout` gerekir | Küçük ve doğal olarak hızlı |
| **İdeal Kullanım** | Sıkı işbirliği yapan ürün ekipleri, ortak domain | Birbirinden kopuk organizasyonlar, harici taşeronlar, açık kaynak SDK'lar |

> **Mühendis Notu:** 2027'de **Agentic Coding** araçları (MCP ile bağlı IDE ve CI ajanları) Monorepo'larda dramatik biçimde daha yüksek başarı oranıyla çalışır. Çünkü bir AI ajanı hem REST/gRPC üreticisini hem de tüm tüketicilerini aynı bağlamda tek seferde görüp refactor edebilir; Polyrepo'da ise sınırların ötesini tahmin etmek zorunda kalır.

Büyük bir Java Monorepo'sunun hızlı kalması için üç temel kaldıraç vardır: **Git Sparse Checkout** (Ders 1'de gördüğümüz ağaç yapısının yalnızca senin çalıştığın alt klasörünü diske indirmek), **Gradle Build Cache / Develocity** veya **Maven Daemon (`mvnd`)** ile artımlı derleme ve **Bazel** gibi uzaktan önbellekli (remote cache) build sistemleri.

---

## Modern PR Otomasyonları: Path-Based CI, CODEOWNERS ve Merge Queue

Ders 2'deki Trunk-Based Development ve Ders 4'teki ego-siz code review kültürü, ekip büyüdüğünde tek bir fiziksel duvara çarpar: **Semantik Merge Çatışması**. PR-A `main`'e karşı test edilir ve yemyeşil geçer. Aynı dakika PR-B de `main`'e karşı test edilir ve yemyeşil geçer. İkisi arka arkaya merge edildiğinde, `main` kırılır!

2027'nin modern PR hattı bunu **Merge Queue** ve **akıllı otomasyon katmanlarıyla** çözer:

```text
[PR Açılır]
     │
     ▼
[1. Path Filter] ──► Sadece değişen modül (ör. services/billing) tetiklenir
     │
     ▼
[2. Hızlı CI + AI Ön-İnceleme] ──► Spotless + ArchUnit/Modulith + Testcontainers
     │
     ▼
[3. CODEOWNERS Onayı] ──► İlgili domain sahibi (insan) mimari onay verir
     │
     ▼
[4. Merge Queue] ──► PR'ı güncel `main` + sıradaki PR'larla spekülatif birleştirip test eder
     │
     ▼
[main (Her zaman %100 Yeşil & Deploy Edilebilir)]
```

Bunu bir **Spring Boot 3.4+/4.0 + Spring Modulith** reposunda somut olarak kuralım. Önce modüller arasındaki mimari sınırları her PR'da makineye doğrulatan bir test yazalım (böylece Monorepo'da modüller spagettiye dönüşmez):

```java
import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;

class ModularArchitectureTest {

    @Test
    void verifyModuleBoundariesAndPreventCycles() {
        ApplicationModules modules = ApplicationModules.of(CommerceApplication.class);
        // Döngüsel bağımlılık veya başka modülün internal paketine erişim varsa PR'ı anında kırar!
        modules.verify();
    }
}
```

Ardından `.github/CODEOWNERS` ile her klasörün sorumluluğunu netleştirip, GitHub Actions'ta yalnızca değişen servisi derleyen **path-filtered** bir pipeline tanımlarız:

```yaml
# .github/workflows/billing-ci.yml
name: Billing Service CI

on:
  pull_request:
    paths:
      - 'services/billing/**'
      - 'libs/shared-kernel/**'
  merge_group: # Merge Queue spekülatif doğrulama tetikleyicisi!

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '25'
          cache: 'maven'
      - name: Format, Modulith & Testcontainers Check
        run: ./mvnw -pl services/billing -am spotless:check verify
```

> **Altın Kural:** Günde 20'den fazla PR'ın aktığı bir repoda **Merge Queue** lüks değil, zorunluluktur. Ayrıca Renovate veya Dependabot gibi bağımlılık botlarını sadece kritik güvenlik/patch güncellemelerinde **otomatik merge** edecek şekilde kurgulayarak geliştiricileri `pom.xml` hamallığından kurtarabilirsin.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Araçsız Monorepo ("Spagetti Depo"):** Build cache, `CODEOWNERS`, modül sınır testleri (Spring Modulith / ArchUnit) ve path-based CI kurmadan tüm projeleri tek repoya doldurmak. Sonuç: 40 dakikalık CI kuyrukları ve herkesin herkesin iç paketini import ettiği dev bir çamur topu.
2. **Aşırı Parçalanmış Polyrepo ("Mikro-Repo Cehennemi"):** 8 kişilik bir ekipte 35 ayrı repo açmak. Yeni bir geliştiricinin ortamı ayağa kaldırması üç gün sürer; en ufak şema değişikliği koordinasyon kâbusuna döner.
3. **Bot Gürültüsü (Notification Fatigue):** Bir PR açıldığında 9 farklı botun (coverage, lint, AI özet, güvenlik, maliyet, lisans...) ayrı ayrı 9 yorum atması. İnsanlar bir süre sonra tüm bot yorumlarını okumadan geçer. Tüm otomatik kontrolleri GitHub Checks veya tek bir güncellenen özet yorum altında topla.
4. **Tedarik Zinciri Güvenliğini Unutmak:** 2027'de imzasız commit'ler ve kontrolsüz bağımlılık güncellemeleri ciddi güvenlik açığıdır. Branch protection kurallarında imzalı commit (SSH/Sigstore) ve SBOM (CycloneDX) üretimini CI'ın doğal parçası hâline getir.

---

## Özet ve Altın Kurallar

- **Topolojiyi organizasyona göre seç:** Sıkı etkileşimli ürün ekipleri için Monorepo (veya Spring Modulith), katı izolasyon gerektiren kopuk yapılar için Polyrepo kullan.
- **Sınırları kodla zorla:** Monorepo'nun spagettiye dönmesini engelleyen şey iyi niyet değil; `CODEOWNERS` ve CI'da çalışan Spring Modulith / ArchUnit testleridir.
- **Yalnızca değişeni derle, birleştirirken kuyruğa al:** Path-based CI geliştiriciyi hızlı tutar, **Merge Queue** ise `main` branch'inin asla kırılmamasını garanti eder.
- **Bölüm 5'in büyük resmi:** Git'in iç mimarisini bil (Ders 1), kısa dallarla `main`'e ak (Ders 2), krizde cerrahi araçlarını kullan (Ders 3), ego olmadan incele (Ders 4) ve tekrarlayan her şeyi PR otomasyonuna devret (Ders 5).

---

## Pratik Görev

İki modüllü (`orders` ve `billing`) ve bir ortak çekirdekli (`shared-kernel`) örnek bir Spring Boot multi-module (veya Spring Modulith) reposu kur ve şu üç modern PR otomasyonunu ekle:

1. `.github/CODEOWNERS` dosyası oluşturup `/services/orders/` için `@orders-team`, `/services/billing/` için `@billing-team` ve `/libs/shared-kernel/` için `@platform-architects` sahipliğini tanımla.
2. `orders` modülünün `billing`'in iç (internal) sınıflarına doğrudan erişmesini yasaklayan bir `ModularArchitectureTest` (Spring Modulith veya ArchUnit) yaz ve `./mvnw verify` ile doğrulandığını gör.
3. `.github/workflows/ci.yml` içine `paths:` filtresi ve `merge_group:` tetikleyicisi ekle; sadece `orders` değiştiğinde `billing` testlerinin gereksiz yere çalışmadığını, ama `shared-kernel` değiştiğinde her iki modülün de otomatik doğrulandığını test et.

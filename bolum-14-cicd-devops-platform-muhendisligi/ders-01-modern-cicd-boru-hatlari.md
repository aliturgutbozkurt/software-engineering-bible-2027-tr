# Bölüm 14 — Ders 1: Modern CI/CD Boru Hatları: Hızlı, Güvenilir ve Tekrarlanabilir Derlemeler

Cuma akşamı saat 17:45. Kritik bir ödeme hatasını düzelten üç satırlık pull request'i açtınız. Çayınızdan bir yudum alıp CI boru hattının yeşil yanmasını bekliyorsunuz. Dakika 12: Maven bağımlılıkları hâlâ indiriliyor. Dakika 28: Hiç dokunmadığınız bir entegrasyon testi rastgele zaman aşımına uğrayıp kırmızı yandı. "Flaky'dir ya, bir daha tetikleyeyim" deyip *Re-run* tuşuna bastınız. Saat 18:30 oldu, hâlâ yeşil ışık bekliyorsunuz.

Kötü tasarlanmış bir CI/CD boru hattı, Michelin yıldızlı bir şefi tek gözlü kamp ocağında servis vermeye zorlamak gibidir. Ekibiniz ne kadar yetenekli olursa olsun, kodu üretim ortamına (production) taşıyan montaj hattı yavaş, kırılgan ve tutarsızsa teslimat hızınız duvara çarpar. Özellikle 2027 dünyasında, Agentic Coding araçlarının dakikalar içinde onlarca PR üretebildiği bir çağda, **insan gözünden kaçanı yakalayan tek gerçek kalkanımız** disiplinli bir CI/CD boru hattıdır.

Bu derste, bir boru hattını sıradan bir bash betiğinden güvenilir bir mühendislik ürününe dönüştüren üç temel sütunu inceleyeceğiz: **tekrarlanabilirlik**, **hız** ve **tedarik zinciri güvenliği**.

## Tekrarlanabilir Derlemeler: "Benim Makinemde Çalışıyordu"ya Veda

Tekrarlanabilir (reproducible) bir derleme, aynı Git commit'ini bugün İstanbul'da bir MacBook'ta, yarın Frankfurt'ta bir CI runner'ında çalıştırdığınızda **bit-for-bit aynı sonucu** (veya en azından aynı davranışsal garantiyi) üretmesidir. "Dün geçiyordu, bugün niye patladı?" sorusunun cevabı neredeyse her zaman boru hattındaki gizli değişkenliktir.

Tekrarlanabilirliği sağlamak için üç basit ama tavizsiz kural uygularız:

1. **Araç Zincirini Sabitle:** Runner'da kurulu gelen rastgele JDK sürümüne güvenme. Gradle Toolchain veya `.sdkmanrc` ile **Java 25 LTS** sürümünü açıkça kilitle; Maven/Gradle Wrapper (`./mvnw`, `./gradlew`) kullan.
2. **Bağımlılık ve İmajları Kilitle:** `Dockerfile` içinde `FROM eclipse-temurin:25-jre` yerine SHA-256 özetiyle sabitlenmiş imajlar kullan (`@sha256:...`).
3. **Aynı Artefaktı Yürüt (Build Once, Deploy Many):** Staging için ayrı, production için ayrı JAR derleme. Derlenen tek bir OCI konteyner imajı, ortam değişkenleri (config) değişerek tüm ortamlardan geçer.

Spring Boot 3.4+ ve 4.0 ekosistemi, Cloud Native Buildpacks (Paketo) ve katmanlı (layered) JAR mimarisi sayesinde Dockerfile yazma zahmetini bile ortadan kaldırır. Üstelik derleme sırasında uygulamanın içinde hangi kütüphanelerin olduğunu belgeleyen **SBOM (Software Bill of Materials)** dosyasını otomatik üretebilirsiniz. Bunu uygulama içinde sağlık ve sürüm şeffaflığı için Actuator ile birleştirmek çocuk oyuncağıdır:

```java
package com.example.billing.actuator;

import org.springframework.boot.actuate.info.Info;
import org.springframework.boot.actuate.info.InfoContributor;
import org.springframework.boot.info.BuildProperties;
import org.springframework.boot.info.GitProperties;
import org.springframework.stereotype.Component;

import java.util.Map;

@Component
public class PipelineMetadataContributor implements InfoContributor {

    private final BuildProperties buildProperties;
    private final GitProperties gitProperties;

    public PipelineMetadataContributor(BuildProperties buildProperties, GitProperties gitProperties) {
        this.buildProperties = buildProperties;
        this.gitProperties = gitProperties;
    }

    @Override
    public void contribute(Info.Builder builder) {
        builder.withDetail("release", Map.of(
            "artifact", buildProperties.getArtifact(),
            "version", buildProperties.getVersion(),
            "commit", gitProperties.getShortCommitId(),
            "branch", gitProperties.getBranch(),
            "javaRuntime", Runtime.version().toString()
        ));
    }
}
```

Bu küçük bileşen, `/actuator/info` ucundan üretimde tam olarak hangi commit'in ve Java çalışma zamanının koştuğunu anında görmenizi sağlar. Hata ayıklarken "Acaba son PR canlıya gitti mi?" tahmin oyunu tarih olur.

## Hız Mühendisliği: 40 Dakikadan 4 Dakikaya İnmek

Geliştiricinin odak süresi (flow state) kırılgandır. 5 dakikadan uzun süren bir CI geri bildirimi, geliştiricinin başka bir işe dalmasına ve bağlam değiştirme (context switching) vergisi ödemesine yol açar. Modern bir boru hattı **hızlı başarısız ol (fail-fast)** prensibiyle paralel akmalıdır:

```text
[Git Push / PR]
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  Aşama 1: Hızlı Kapı (~45 sn)                            │
│  Derleme (Java 25) + Format/Checkstyle + Birim Testler   │
└──────────────┬───────────────────────────┬───────────────┘
               │ (Paralel)                 │ (Paralel)
               ▼                           ▼
┌────────────────────────────┐  ┌──────────────────────────┐
│ Aşama 2A: Entegrasyon (~2d)│  │ Aşama 2B: Güvenlik (~1d) │
│ Spring Modulith +          │  │ SBOM (CycloneDX) +       │
│ Testcontainers (Postgres)  │  │ CVE Tarama (Trivy/Grype) │
└──────────────┬─────────────┘  └─────────────┬────────────┘
               └──────────────┬───────────────┘
                              ▼
┌──────────────────────────────────────────────────────────┐
│  Aşama 3: Paketleme ve İmzalama (~1 dk)                  │
│  OCI Image (Paketo) → Registry Push → Cosign İmzalama    │
└──────────────────────────────────────────────────────────┘
```

Hızlanmanın en büyük sırrı, sahte (mock) veritabanlarıyla test yazıp üretimde patlamak değil; **Testcontainers** ve Spring Boot'un `@ServiceConnection` anotasyonuyla gerçek PostgreSQL üzerinde izole ama hızlı testler koşturmaktır. Test konteynerini test sınıfı genelinde paylaşıp Gradle/Maven uzak derleme önbelleği (Remote Build Cache) kullandığınızda süreler dramatik biçimde düşer:

```java
package com.example.billing;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class InvoiceRepositoryIntegrationTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17-alpine");

    @Autowired
    private InvoiceRepository invoiceRepository;

    @Test
    void shouldPersistInvoiceWithRealPostgresConstraints() {
        var saved = invoiceRepository.save(new Invoice(null, "TR-2027-001", 1499_00L));
        assertThat(saved.id()).isNotNull();
        assertThat(invoiceRepository.findByNumber("TR-2027-001")).isPresent();
    }
}
```

> **Mühendis Notu:** Birim testler ile entegrasyon testlerini aynı Maven/Gradle görevinde harmanlamayın. Birim testler ve `Spring Modulith` mimari sınır testleri (`ApplicationModules.of(App.class).verify()`) ilk 45 saniyede koşup anında geri bildirim vermeli; Testcontainers ve kontrat testleri ayrı paralel iş (job) olarak çalışmalıdır.

## Tedarik Zinciri Güvenliği: İmzalı Artefaktlar ve Kalite Kapıları

2027'de CI/CD yalnızca "kod derleniyor mu?" kontrolü değildir; **yazılım tedarik zincirinizin (supply chain) gümrük kapısıdır**. Özellikle yapay zekâ ajanlarının (coding agents) önerdiği yeni bir bağımlılığın kritik bir CVE barındırmadığını veya lisans ihlali yapmadığını otomatik doğrulamak zorundasınız.

| Özellik | Geleneksel CI/CD (2018) | Modern CI/CD (2027) |
| :--- | :--- | :--- |
| **Derleme Ortamı** | Paylaşımlı, durumu kirlenen Jenkins sunucuları | Geçici (ephemeral), hermetik konteyner runner'lar |
| **Test Stratejisi** | H2 in-memory DB ve kırılgan mock'lar | Testcontainers (`@ServiceConnection`) + Modulith doğrulama |
| **Artefakt Güveni** | Rastgele etiketli (`:latest`) imzasız Docker imajı | Digest sabitli OCI imajı + CycloneDX SBOM + Cosign imza |
| **Önbellekleme** | Yerel runner diski | İçerik tabanlı (content-addressed) Remote Build Cache |
| **Geri Bildirim Süresi** | 25–45 dakika | < 5 dakika (paralel aşamalar + fail-fast) |

Aşağıdaki GitHub Actions iş akışı, bir Spring Boot servisi için derleme, Testcontainers testi, SBOM üretimi ve SLSA uyumlu imaj imzalamayı tek bir temiz boru hattında birleştirir:

```yaml
name: spring-boot-ci

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write
  id-token: write # Sigstore Cosign OIDC anahtarsız imzalama için

jobs:
  verify:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '25'
          cache: gradle
      - name: Birim ve Entegrasyon Testleri + SBOM
        run: ./gradlew check cyclonedxBom --build-cache

  package-and-sign:
    needs: verify
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '25'
          cache: gradle
      - name: Paketo Buildpack ile OCI İmajı Üret ve Yükle
        run: |
          ./gradlew bootBuildImage \
            --imageName=ghcr.io/${{ github.repository }}:${{ github.sha }} \
            --publishImage
      - uses: sigstore/cosign-installer@v3
      - name: İmajı Anahtarsız (Keyless) İmzala
        run: cosign sign --yes ghcr.io/${{ github.repository }}:${{ github.sha }}
```

> **Altın Kural:** CI boru hattınızın güvenilirliği, en zayıf halkası kadardır. Kırmızı yanan bir testi "şimdilik `@Disabled` yapayım" diyerek geçiştirmek veya güvenlik taramasını `continue-on-error: true` ile susturmak, arabanın motor arıza ışığının üstüne siyah bant yapıştırmakla aynı şeydir.

## Sık Yapılan Hatalar ve Tuzaklar

- **Flaky Testlere "Re-run" Bağımlılığı:** Bir test ara sıra geçip ara sıra kalıyorsa ekip boru hattına güvenini kaybeder. Flaky testler derhal karantinaya alınmalı ve kök nedeni (genellikle `Thread.sleep`, paylaşımlı statik durum veya saat dilimi varsayımı) aynı sprint içinde çözülmelidir.
- **`:latest` Etiketi Kullanmak:** Hem temel imajlarda hem kendi çıktılarınızda `:latest` kullanmak geri almayı (rollback) imkânsızlaştırır. Her dağıtım, değiştirilemez bir Git SHA veya imaj özeti (digest) ile tanımlanmalıdır.
- **Uzun Yaşayan Statik Secret'lar:** CI ayarlarına süresi dolmayan AWS/GCP erişim anahtarları gömmek yerine OIDC (OpenID Connect) tabanlı kısa ömürlü kimlik belirteçleri kullanın.
- **Sadece `main` Dalında Koşan Ağır Testler:** Entegrasyon veya güvenlik testlerini "PR yavaşlamasın" diye yalnızca merge sonrası koşturursanız, kırık kodu ana dala sokmuş ve tüm ekibi kilitlemiş olursunuz.

## Özet ve Altın Kurallar

- **Tekrarlanabilirlik her şeydir:** Araç zincirini, bağımlılıkları ve temel imajları kilitleyin; tek bir artefakt üretin ve tüm ortamlara aynı artefaktı taşıyın.
- **5 dakika hedefi koyun:** Fail-fast aşamaları, uzak derleme önbelleği ve paralel işlerle geliştiricinin akışını bozmayan bir geri bildirim döngüsü kurun.
- **Gerçekçi test edin:** H2 gibi taklit veritabanları yerine `@ServiceConnection` ve Testcontainers ile üretim ortamına sadık entegrasyon testleri yazın.
- **Güvenliği boru hattına gömün:** SBOM üretimi, CVE taraması ve Cosign ile anahtarsız imzalama, modern bir CI/CD hattının opsiyonel süsü değil standart donanımıdır.

## Pratik Görev

Mevcut bir Spring Boot projenizde (veya yeni açacağınız bir örnek serviste) şu üç adımı tek bir PR içinde hayata geçirin:

1. H2 kullanan (veya henüz entegrasyon testi olmayan) bir repository katmanı için **Testcontainers + `@ServiceConnection`** ile gerçek PostgreSQL üzerinde çalışan bir entegrasyon testi ekleyin.
2. `build.gradle` veya `pom.xml` dosyanıza CycloneDX eklentisini ekleyerek her derlemede `bom.json` üretilmesini sağlayın.
3. CI yapılandırmanızda birim testler ile entegrasyon testlerini paralel iki aşamaya ayırıp toplam boru hattı süresini ölçün ve not alın.

*Bir sonraki derste, bu güvenilir ve imzalı artefaktları kullanıcılar tek bir hata bile hissetmeden üretim ortamına nasıl indireceğimizi — Blue-Green, Canary, Rolling ve Feature Flags stratejilerini — inceleyeceğiz.*

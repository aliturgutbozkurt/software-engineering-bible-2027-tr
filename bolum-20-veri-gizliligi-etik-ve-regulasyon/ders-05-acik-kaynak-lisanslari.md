# Bölüm 20 — Ders 5: Açık Kaynak Lisansları ve Hukuki Risk Yönetimi

Şirketiniz 40 milyon dolarlık Seri B yatırım turunun son haftasında. Hukukçular teknik **due diligence** kapsamında kod tabanınızı bir lisans tarayıcısından (FOSSA / Black Duck) geçiriyor. Cuma akşamı 18:45'te yatırımcının avukatından kırmızı bayraklı bir e-posta düşüyor: *"PDF fatura üreten servisinizde **AGPL-3.0** lisanslı bir kütüphane tespit edildi. Ya bu kütüphaneyi ticari lisansla değiştirin ya da tüm SaaS backend kaynak kodunuzu açık kaynak yayınlayın."*

Ekip şok içinde: *"Biz öyle bir şey eklemedik ki!"* Hemen `mvn dependency:tree` çalıştırıyorsunuz. Gerçekten de siz doğrudan eklememişsiniz; 14 ay önce eklediğiniz masum görünümlü bir raporlama kütüphanesinin **3. seviye alt bağımlılığı (transitive dependency)** AGPL-3.0'mış! Yatırım imzası iki hafta erteleniyor, tüm hafta sonunuz acil kütüphane değişimi ve regresyon testiyle geçiyor.

Açık kaynak (Open Source), "bedava ve istediğin gibi kullan" demek değildir. Açık kaynak, **belirli bir sözleşme (lisans) karşılığında** kullanabileceğiniz fikri mülkiyettir. Üstelik 2027 itibarıyla Avrupa'nın **Cyber Resilience Act (CRA)** düzenlemesiyle birlikte, ticari yazılım üreten herkesin **SBOM (Software Bill of Materials)** üretmesi ve tedarik zincirindeki lisans/zafiyet risklerini belgelemesi artık bir lüks değil, yasal zorunluluktur.

---

## Açık Kaynak Lisans Spektrumu: MIT'den AGPL ve Source-Available'a

Her yazılımcının ezbere bilmesi gereken 4 ana lisans ailesi vardır. Bir kütüphaneyi `pom.xml` veya `package.json` dosyanıza eklemeden önce hangi kutuya düştüğünü mutlaka kontrol edin:

| Lisans Ailesi | Örnekler | Ticari / Kapalı Kodda Kullanım | SaaS (Ağ Üzerinden Sunum) Etkisi | Patent Koruması |
|---|---|---|---|---|
| **İzin Verici (Permissive)** | MIT, BSD-2/3, Apache 2.0 | ✅ Serbest (telif/lisans bildirimi yeterli) | ✅ Ek yükümlülük yok | Apache 2.0: ✅ Açık patent lisansı |
| **Zayıf Copyleft (Weak)** | LGPL 2.1/3.0, MPL 2.0, EPL 2.0 | ⚠️ Dinamik link / dosya bazlı izolasyonla serbest | ✅ Kütüphaneyi değiştirmezseniz güvenli | MPL 2.0 / EPL 2.0: ✅ Var |
| **Güçlü Copyleft (Strong)** | GPL v2/v3, **AGPL v3** | ❌ Türetilen tüm eserin aynı lisansla açılması gerekir | GPL: ⚠️ Dağıtım yoksa gri alan; **AGPL: ❌ SaaS'ta bile kodu açtırır!** | GPLv3 / AGPLv3: ✅ Var |
| **Kaynak Erişilebilir (Source-Available)** | BSL 1.1, SSPL, Elastic License | ⚠️ Genellikle rakip SaaS kurmadıkça serbest | ⚠️ Bulut servisi olarak yeniden paketleyemezsiniz | Lisansa özel (hukuk onayı şart) |

> **Altın Kural:** Ticari bir Java/Spring Boot backend'inde **Apache 2.0, MIT ve BSD** yeşil ışık, **LGPL/MPL/EPL** sarı ışık (değiştirmeden kullan), **GPL ve özellikle AGPL** ise hukuk ekibinden yazılı ticari lisans onayı almadıkça **kesin kırmızı ışıktır**.

---

## Transitive Dependency Tuzağı ve AI Kodlama Çağında Telif Riski

2027'de açık kaynak riski sadece `mvn dependency:tree` ile sınırlı değil. İki yeni cephe daha açıldı:

1. **Sonradan Değişen Lisanslar (Rug Pulls):** 2023–2026 döneminde Redis, Terraform, Elasticsearch ve MongoDB gibi dev projelerin Apache/BSD'den **SSPL veya BSL** gibi source-available lisanslara geçtiğini gördük. Dependabot veya Renovate'in otomatik açtığı bir minor/major sürüm güncellemesini sadece "testler yeşil" diye merge ederseniz, gece yarısı lisans rejiminiz değişebilir!
2. **Agentic Coding ve LLM Telif Hijyeni:** Ders 3'te AI sistemlerinin şeffaflığını konuşmuştuk. Geliştiricilerin kullandığı kodlama ajanları bazen eğitim verisindeki **GPL lisanslı** bir algoritmayı birebir üretebiliyor veya lisansını kontrol etmeden eski/riskli bir Maven koordinatını `pom.xml`'e ekleyebiliyor. Bu yüzden AI tarafından üretilen her bağımlılık değişikliği, otomatik lisans kapısından geçmek zorundadır.

---

## Spring Boot 3.4+/4.0 ile Otomatik SBOM ve CI/CD Lisans Kapısı

İnsan gözü 250 tane alt bağımlılığın lisansını takip edemez. Bunu **Policy-as-Code** olarak build hattına gömmelisiniz:

```text
[Geliştirici / Coding Agent PR]
              │
              ▼
[Maven / Gradle Build]
   ├──► 1. CycloneDX Plugin ──► target/classes/META-INF/sbom/application.cdx.json
   ├──► 2. License Policy Gate ──► AGPL / GPL / SSPL var mı?
   │          ├─► VARSA  ──► ❌ BUILD FAIL (PR merge edilemez!)
   │          └─► YOKSA  ──► ✅ Geçer
   └──► 3. Spring Boot 3.4+/4.0 Actuator ──► GET /actuator/sbom/application (Denetim & CRA hazır)
```

Spring Boot 3.4 ve 4.0'ın en harika yeniliklerinden biri, **yerleşik SBOM desteği** sunmasıdır. `pom.xml` dosyanıza CycloneDX eklentisini eklediğinizde Spring Boot, oluşan `application.cdx.json` dosyasını otomatik algılar ve güvenlik ekibinin/denetçinin okuyabileceği `/actuator/sbom` endpoint'inden sunar:

```xml
<!-- pom.xml: Otomatik CycloneDX SBOM üretimi -->
<plugin>
    <groupId>org.cyclonedx</groupId>
    <artifactId>cyclonedx-maven-plugin</artifactId>
    <version>2.9.1</version>
    <executions>
        <execution>
            <phase>generate-resources</phase>
            <goals>
                <goal>makeAggregateBom</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <outputFormat>json</outputFormat>
        <outputName>META-INF/sbom/application.cdx</outputName>
        <includeLicenseText>false</includeLicenseText>
    </configuration>
</plugin>
```

```yaml
# application.yaml: SBOM endpoint'ini yalnızca iç ağ / admin rolüne aç
management:
  endpoints:
    web:
      exposure:
        include: health,info,sbom
  endpoint:
    sbom:
      access: read_only
```

Şimdi de üretilen CycloneDX SBOM dosyasını doğrudan JUnit 5 ile okuyup, **yasaklı lisansların veya lisanssız ("UNKNOWN") kütüphanelerin production'a sızmasını engelleyen** modern Java 21–25 test kapımızı yazalım:

```java
package com.bible.privacy.licensing;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;

import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

import static org.assertj.core.api.Assertions.assertThat;

class LicensePolicyComplianceTest {

    // Şirket politikasına göre izinli (allowlist) SPDX lisans tanımlayıcıları
    private static final Set<String> ALLOWED_LICENSES = Set.of(
        "MIT", "Apache-2.0", "BSD-2-Clause", "BSD-3-Clause",
        "EPL-2.0", "MPL-2.0", "ISC", "0BSD"
    );

    // Asla otomatik geçemeyecek yasaklı lisanslar (denylist)
    private static final Set<String> FORBIDDEN_LICENSES = Set.of(
        "AGPL-3.0-only", "AGPL-3.0-or-later",
        "GPL-2.0-only", "GPL-3.0-only", "SSPL-1.0"
    );

    public record LicenseViolation(String component, String version, String license) {}

    @Test
    void shouldNotContainForbiddenOrUnapprovedLicensesInSbom() throws Exception {
        Path sbomPath = Path.of("target/classes/META-INF/sbom/application.cdx.json");
        assertThat(sbomPath).exists();

        ObjectMapper mapper = new ObjectMapper();
        JsonNode root = mapper.readTree(Files.readString(sbomPath));
        List<LicenseViolation> violations = new ArrayList<>();

        for (JsonNode comp : root.path("components")) {
            String name = comp.path("name").asText();
            String version = comp.path("version").asText();
            JsonNode licenses = comp.path("licenses");

            if (!licenses.isArray() || licenses.isEmpty()) {
                violations.add(new LicenseViolation(name, version, "MISSING_LICENSE"));
                continue;
            }

            for (JsonNode lic : licenses) {
                String spdxId = lic.path("license").path("id").asText("UNKNOWN");
                if (FORBIDDEN_LICENSES.contains(spdxId) || !ALLOWED_LICENSES.contains(spdxId)) {
                    violations.add(new LicenseViolation(name, version, spdxId));
                }
            }
        }

        assertThat(violations)
            .as("Onaysız veya yasaklı açık kaynak lisansları tespit edildi! Hukuk onayı gerekir.")
            .isEmpty();
    }
}
```

> **Mühendis Notu:** Dikkat ettiyseniz sadece yasaklı listeye (`FORBIDDEN_LICENSES`) değil, **izinli listeye (Allowlist)** ve **lisanssız kütüphanelere (`MISSING_LICENSE`)** de bakıyoruz. Telif hukukunda bir GitHub reposunda `LICENSE` dosyası olmaması "herkese açık" değil, tam tersine **"Tüm Hakları Saklıdır — Kullanımı Yasaktır"** anlamına gelir!

---

## Gerçek Hayatta Ne Zaman Patlar? (Sık Yapılan Hatalar ve Tuzaklar)

1. **"GitHub'da Public Repo, Demek Ki Kullanabilirim" Yanılgısı:** `LICENSE` dosyası olmayan bir projeyi kopyalayıp kendi kodunuza almak doğrudan telif hakkı ihlalidir. Lisans yoksa kullanma; geliştiriciden açık bir SPDX lisansı eklemesini iste.
2. **Docker Base Image'larını ve Sistem Paketlerini Unutmak:** Maven bağımlılıklarınız tertemiz Apache 2.0 olabilir ama Dockerfile'da kurduğunuz bir Linux paketi veya FFmpeg'in `--enable-gpl` derlemesi imajın içine GPL/AGPL bileşen sokabilir. CI'da **Syft / Trivy** ile container imajının tamamı için de SBOM üretin.
3. **Çift Lisanslı (Dual-Licensed) Kütüphaneleri Yanlış Yorumlamak:** Örneğin iText veya bazı veritabanı sürücüleri `AGPL-3.0 OR Commercial` şeklinde çift lisanslıdır. Ticari lisans satın almadan kullanırsanız otomatik olarak **AGPL-3.0** hükümlerine tabi olursunuz.
4. **Apache 2.0'ın `NOTICE` Dosyasını Silmek:** Apache 2.0 çok dost canlısı bir lisanstır ama bir şartı vardır: Dağıtım yaparken (örneğin mobil uygulama, desktop app veya on-premise paket) orijinal telif bildirimlerini ve `NOTICE` dosyasını korumalısınız. Uygulamanızın "Hakkında / Açık Kaynak Lisansları" ekranını SBOM'dan otomatik üretmek bu işi zahmetsizce çözer.

---

## Özet ve Altın Kurallar

- **Lisanssız kod = Yasaklı kod:** Açık bir SPDX lisansı olmayan hiçbir kütüphaneyi veya kod parçasını projenize dahil etmeyin.
- **AGPL'e SaaS'ta ekstra dikkat:** Klasik GPL dağıtım odaklıdır ama AGPL-3.0 ağ üzerinden hizmet (SaaS) sunduğunuzda bile kaynak kodunuzu açmanızı şart koşar.
- **SBOM'u build'in doğal parçası yap:** Spring Boot 3.4+/4.0 + CycloneDX ile her derlemede güncel SBOM üret ve EU CRA ile due diligence süreçlerine daima hazır ol.
- **Allowlist yaklaşımıyla CI kapısı kur:** Hem insan hem de AI kodlama ajanlarının eklediği doğrudan/alt bağımlılıkları otomatik lisans testiyle denetle.
- **Bölüm 20'nin büyük resmi:** Ders 1'den Ders 5'e kadar gördüğümüz her şey — *Privacy by Design, değiştirilemez audit logları, EU AI Act şeffaflığı, karanlık tasarımlara hayır demek ve temiz açık kaynak yönetişimi* — aslında tek bir amaca hizmet eder: **Kullanıcının güvenini hak eden, hukuken sağlam ve yıllarca ayakta kalacak saygın yazılımlar inşa etmek.**

---

## Pratik Görev

Kendi Spring Boot projenizde (veya yeni bir Spring Initializr projesinde) uçtan uca bir **SBOM & Lisans Kapısı** kurun:

1. `cyclonedx-maven-plugin` (veya Gradle karşılığı `org.cyclonedx.bom`) ekleyip `mvn verify` sonrasında `application.cdx.json` dosyasının üretildiğini ve `/actuator/sbom/application` üzerinden yalnızca yetkili kullanıcıya döndüğünü doğrulayın.
2. Yukarıdaki `LicensePolicyComplianceTest` sınıfını projenize ekleyip çalıştırın; eğer `UNKNOWN` veya listede olmayan bir lisans (örneğin `LGPL-2.1-only`) çıkarsa bunun hangi transitive dependency'den geldiğini `mvn dependency:tree` ile bulun ve bilinçli bir karar verin.
3. Bilerek test amaçlı bir AGPL-3.0 bağımlılığı ekleyip CI/test kapısının build'i gerçekten kırmızıya düşürdüğünü doğrulayın, ardından bağımlılığı geri kaldırın.

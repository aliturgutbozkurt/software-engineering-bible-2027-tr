# Bölüm 19 — Ders 5: Yazılım Tedarik Zinciri Güvenliği: SBOM, Bağımlılık Taraması ve Zero Trust

Kendi yazdığınız 15.000 satır Java kodunun her satırını didik didik incelediniz. Ders 1'deki STRIDE analizini yaptınız, Ders 2'deki Passkeys + OAuth 2.1'i kurdunuz, Ders 3'teki açıkları kapattınız, Ders 4'teki AES-GCM'i jilet gibi yazdınız. Kendinizi yenilmez hissediyorsunuz.

Sonra `mvn dependency:tree` komutunu çalıştırıyorsunuz ve gerçeği görüyorsunuz: Uygulamanızın **%85'i sizin yazmadığınız** 180 adet geçişli (transitive) açık kaynak kütüphaneden oluşuyor. Log4Shell ve XZ Utils vakalarının öğrettiği acı gerçek, 2027'de **AI Slopsquatting** (kodlama ajanlarının halüsinasyonla uydurduğu paket isimlerini saldırganların önceden paket depolarına kaydetmesi) tehdidiyle yeni bir boyuta taşındı.

Kendi kodunuz kusursuz olsa bile tedarik zincirinizdeki tek bir zehirli halka tüm sistemi devirebilir. Bölüm 19'un bu final dersinde, **SBOM**, **otomatik bağımlılık taraması**, **imzalı yapıtlar (SLSA/Cosign)** ve **Zero Trust (Sıfır Güven)** mimarisiyle uçtan uca zırhlı bir yazılım hattı kuruyoruz.

## Yazılımın İçindekiler Listesi: SBOM (CycloneDX)

Marketten aldığınız bir çikolatanın arkasında "İçindekiler" listesi yazar; fıstık alerjiniz varsa paketi açmadan geri koyarsınız. **SBOM (Software Bill of Materials)**, yazılımınızın makine tarafından okunabilir içindekiler listesidir.

Yeni bir kritik CVE (örneğin bir XML ayrıştırıcısında 0-day açığı) patladığında, 40 mikroservisinizin hangisinde o kütüphanenin hangi sürümünün koştuğunu **saniyeler içinde** bilmenizi sağlar. Üstelik 2027'de **EU Cyber Resilience Act (CRA)** ve **EU AI Act** uyumluluğu nedeniyle SBOM üretmek artık sadece "iyi pratik" değil, kurumsal yazılım satışında yasal bir ön koşuldur.

Güzel haber: **Spring Boot 3.4+ ve 4.0**, **CycloneDX** SBOM formatını kutudan hazır destekler. `pom.xml` dosyanıza CycloneDX eklentisini koyduğunuzda Spring Boot, derleme sırasında `META-INF/sbom/application.cdx.json` dosyasını otomatik üretir ve isterseniz (yalnızca iç yönetim ağına açık!) `/actuator/sbom` uç noktasından sunar:

```xml
<!-- pom.xml: Derleme anında otomatik CycloneDX SBOM üretimi -->
<plugin>
    <groupId>org.cyclonedx</groupId>
    <artifactId>cyclonedx-maven-plugin</artifactId>
    <version>2.9.1</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>makeAggregateBom</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

> **Altın Kural:** `/actuator/sbom` uç noktasını asla dış internete açmayın! Aksi hâlde saldırganlara *"Buyurun, sistemimde kullandığım tüm kütüphanelerin tam listesi ve sürümleri"* diye davetiye çıkarmış olursunuz. SBOM dosyasını CI/CD hattında üretip güvenli bir merkeze (ör. Dependency-Track) gönderin veya yalnızca iç ağda yetkili erişime açın.

## CI/CD'de Tedarik Zinciri Zırhı: Tarama, İmza ve SLSA

Güvenli bir yazılım tedarik zinciri, kaynak koddan üretime kadar her adımın doğrulanabildiği (verifiable) bir boru hattıdır:

```text
[İmzalı Git Commit]
        |
        v
[CI Build (Maven/Gradle)] ---> CycloneDX SBOM üret + Kilitli sürüm kontrolü
        |
        v
[SCA & Konteyner Taraması] --> Trivy / Grype (CRITICAL CVE varsa build'i KIR!)
        |
        v
[Minimal Distroless İmaj] ---> Non-root kullanıcı, shell/curl YOK
        |
        v
[Sigstore / Cosign İmza] ----> OIDC ile anahtarsız imzalama + SLSA Provenance
        |
        v
[Kubernetes Admission] ------> İmzasız veya taranmamış imajı cluster'a ALMA!
```

2027'de tedarik zinciri tehditleri ve somut savunma araçları tablosu:

| Tedarik Zinciri Tehdidi | Saldırı Nasıl Gerçekleşir? | 2027 Savunma Katmanı |
| :--- | :--- | :--- |
| **Geçişli (Transitive) CVE** | Doğrudan eklemediğiniz alt bağımlılıkta kritik açık çıkar | CI'da Trivy/Grype kapısı + Renovate ile otomatik PR |
| **AI Slopsquatting / Typosquatting** | AI ajanı veya geliştirici yanlış/uydurma paket adı ekler | Kurumsal özel artefakt proxy'si (Artifactory/Nexus) + paket izin listesi |
| **Zehirli Temel İmaj (Base Image)** | `ubuntu:latest` gibi şişkin imajda gereksiz araçlar ve açıklar | `eclipse-temurin:25-jre-alpine` veya Distroless + SHA256 digest sabitleme |
| **Ele Geçirilmiş CI/CD Hattı** | Derleme aşamasında koda gizlice zararlı eklenir | **SLSA** provenance + Sigstore **Cosign** ile imzalı imaj doğrulaması |
| **İç Ağda Yatay Hareket** | Tek bir pod ele geçirilir, içerideki diğer servislere sızılır | **Zero Trust** mimarisi: mTLS + kısa ömürlü SPIFFE kimlikleri |

Bir GitHub Actions adımında imaj taraması ve Cosign ile imzalama bu kadar sadedir:

```yaml
- name: Konteyner ve SBOM güvenlik taraması (Trivy)
  uses: aquasecurity/trivy-action@0.28.0
  with:
    image-ref: 'ghcr.io/ornek/billing-service:${{ github.sha }}'
    severity: 'CRITICAL,HIGH'
    exit-code: '1' # Kritik açık varsa pipeline'ı fail-closed durdur

- name: Konteyner imajını Cosign ile imzala (Keyless OIDC)
  run: cosign sign --yes ghcr.io/ornek/billing-service@${{ steps.build.outputs.digest }}
```

## Zero Trust: İç Ağda Bile "Asla Güvenme, Her Zaman Doğrula"

Ders 1'de *"Bu istek iç ağdan geliyor, güvenlidir"* cümlesinin en pahalı güvenlik efsanesi olduğunu söylemiştik. **Zero Trust (Sıfır Güven)** bu efsaneyi tamamen yıkar: Ağ konumu (VPC, Kubernetes namespace veya aynı veri merkezi) artık bir güven kanıtı değildir.

Zero Trust'ın üç altın prensibi vardır:

1. **Açıkça Doğrula (Verify Explicitly):** Servisler arası her çağrı, karşılıklı TLS (**mTLS**) ve kısa ömürlü kriptografik iş yükü kimlikleriyle (SPIFFE/SPIRE) doğrulanır.
2. **En Az Yetki ve Mikro-Segmentasyon:** `billing-service`, yalnızca `payment-service`'e konuşabilmelidir; Kubernetes `NetworkPolicy` ile `analytics-db`'ye giden yol ağ katmanında kesilmelidir.
3. **İhlal Varsay (Assume Breach):** Bir servisin ele geçirildiğini varsayarak patlama yarıçapını (blast radius) minimumda tutun.

Modern **Spring Boot 3.4+/4.0**, mikroservisler arası mTLS ve dinamik sertifika yenileme (hot-reload) işini **SSL Bundles** özelliğiyle inanılmaz derecede kolaylaştırır:

```yaml
# application.yaml: Kubernetes/SPIRE tarafından yenilenen mTLS sertifikaları
spring:
  ssl:
    bundle:
      pem:
        internal-mtls:
          reload-on-update: true
          keystore:
            certificate: file:/var/run/secrets/spiffe/tls.crt
            private-key: file:/var/run/secrets/spiffe/tls.key
          truststore:
            certificate: file:/var/run/secrets/spiffe/ca.crt
```

Java tarafında bu mTLS demetini Spring'in modern `RestClient`'ına bağlamak yalnızca birkaç satırdır:

```java
package com.example.billing.client;

import org.springframework.boot.autoconfigure.web.client.RestClientSsl;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

@Configuration
public class ZeroTrustClientConfig {

    @Bean
    RestClient paymentRestClient(RestClient.Builder builder, RestClientSsl ssl) {
        return builder
                .baseUrl("https://payment-service.internal:8443")
                .apply(ssl.fromBundle("internal-mtls")) // Karşılıklı TLS + otomatik sertifika yenileme
                .build();
    }
}
```

> **Mühendis Notu:** `reload-on-update: true` satırı 2027'nin Zero Trust dünyasında hayat kurtarır. Kısa ömürlü (örneğin 24 saatlik) sertifikalar cert-manager veya SPIRE tarafından diskte yenilendiğinde, Spring Boot pod'u yeniden başlatmaya gerek kalmadan yeni sertifikayı belleğe alır — sıfır kesinti, sıfır süresi dolmuş sertifika krizi!

## Gerçek Hayatta Ne Zaman Patlar?

- **`:latest` Etiketine Güvenmek:** `FROM eclipse-temurin:25-jre` yerine imajı SHA256 digest ile sabitlemezseniz, dün güvenli olan Dockerfile yarın bambaşka bir katmanla derlenebilir.
- **Alert Fatigue (Uyarı Yorgunluğu):** Bağımlılık tarayıcısı her gün 300 adet düşük öncelikli CVE uyarısı atarsa ekip tamamını görmezden gelmeye başlar. Yalnızca **ulaşılabilir (reachable)** ve `HIGH/CRITICAL` açıklarla build'i kırın, gerisini haftalık otomatik Renovate PR'larıyla eritin.
- **Agentic Coding Paket Halüsinasyonunu Onaylamak:** Bir AI kodlama asistanı `pom.xml` veya `package.json`'a yeni bir kütüphane eklediğinde, PR incelemesinde o kütüphanenin gerçekliğini, sahibini ve indirme geçmişini mutlaka kontrol edin.
- **Root Kullanıcısıyla Çalışan Konteynerler:** Uygulamada bir RCE (uzaktan kod çalıştırma) açığı çıkarsa, konteyner `root` olarak koşuyorsa saldırganın hareket alanı katlanır. `USER 1001` ve salt okunur dosya sistemi (`readOnlyRootFilesystem: true`) standart olmalıdır.

## Özet ve Altın Kurallar

- **Ne çalıştırdığınızı bilin:** Her derlemede otomatik **CycloneDX SBOM** üretin ve bağımlılık envanterinizi canlı takip edin.
- **Tedarik zincirini imzalayın ve doğrulayın:** CI'da kritik CVE'leri engelleyin, minimal/non-root imajlar kullanın ve **Cosign** ile imzalanmamış hiçbir imajı üretime almayın.
- **İç ağa güvenmeyin:** Mikroservisler arası iletişimde **Spring Boot SSL Bundles + mTLS** ve ağ politikalarıyla gerçek Zero Trust uygulayın.
- **Güvenlik bir döngüdür:** Bölüm 19 boyunca gördüğümüz gibi —*Tasarım (STRIDE) → Kimlik (OAuth 2.1/Passkeys) → Kod Savunması (OWASP) → Kriptografi (AES-GCM/PQC) → Tedarik Zinciri (SBOM/Zero Trust)*— ancak beş halka birlikte çalıştığında sisteminiz gerçekten güvendedir.

## Pratik Görev

Mevcut bir Spring Boot projenizde (veya yeni bir demo servisinde) 2027 standardında bir tedarik zinciri kontrolü kurun:

1. `pom.xml` (veya `build.gradle`) dosyasına **CycloneDX** eklentisini ekleyip `mvn package` çalıştırarak `application.cdx.json` SBOM dosyasını üretin.
2. Yerelde `trivy sbom target/classes/META-INF/sbom/application.cdx.json` (veya `trivy fs .`) komutunu çalıştırıp çıkan bağımlılık açıklarını inceleyin; en az bir geçişli bağımlılığı güvenli sürüme yükseltin.
3. Projenin `Dockerfile`'ını **non-root kullanıcı** (`USER 1001`) ve **SHA256 digest ile sabitlenmiş** minimal bir Java 25 JRE temel imajı kullanacak şekilde sertleştirin.

Tebrikler — **Bölüm 19: Uygulama Güvenliği (AppSec) ve OWASP 2027** tamamlandı. Artık yalnızca çalışan değil, saldırı altında ayakta kalan sistemler tasarlayacak donanıma sahipsiniz.

# Bölüm 14 — Ders 4: Platform Mühendisliği (IDP): Geliştirici Deneyimini Ürünleştirmek

"You build it, you run it" (Sen yazarsan sen işletirsin) mottosu kulağa harika geliyordu — ta ki ödeme ekibindeki bir Java geliştiricisi, yeni bir fatura mikroservisi açmak için üç hafta boyunca tek satır iş mantığı yazamayana kadar. İlk hafta Terraform ile RDS ve IAM rolü boğuşması, ikinci hafta Ders 1–3'te gördüğümüz CI, Canary ve ArgoCD manifestlerini kopyala-yapıştır ile uyarlama, üçüncü hafta ise OpenTelemetry ve güvenlik taramalarını geçirme mücadelesi...

Sorun geliştiricinin yeteneksizliği değil, **bilişsel yük (cognitive load) patlamasıdır**. Bir ürün mühendisinin aynı anda hem domain uzmanı hem Kubernetes güvenlik mimarı hem de FinOps analisti olmasını beklemek sürdürülebilir değildir. İşte 2027'de **Platform Mühendisliği** tam bu yüzden DevOps'un doğal evrimi hâline geldi: Altyapıyı ve teslimat süreçlerini bir "bilet (ticket) kuyruğu" olmaktan çıkarıp, **iç müşterisi geliştiriciler olan bir yazılıma — Internal Developer Platform (IDP) ürününe — dönüştürmek**.

## Altın Yollar (Golden Paths) ve Bilişsel Yükün Azaltılması

Başarılı bir IDP'nin kalbinde **Altın Yol (Golden Path / Paved Road)** kavramı yatar. Altın Yol, bir organizasyonda yeni bir servis oluşturmak, test etmek, gözlemlemek ve canlıya almak için önceden döşenmiş, güvenliği ve uyumluluğu test edilmiş en pürüzsüz güzergâhtır.

Kritik ayrım şudur: Altın Yol bir **hapishane değil, otobandır**. Geliştirici isterse kendi özel Kubernetes mimarisini kurabilir (off-road yapabilir), ancak bakım ve güvenlik uyumluluğu sorumluluğunu da üstlenir. Altın Yolu seçtiğinde ise 5 dakika içinde üretime hazır bir servis iskeleti elde eder:

```text
                [Geliştirici — Self-Servis Portal (Backstage)]
                  "Yeni Spring Boot 4 Servisi + PostgreSQL Aç"
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Internal Developer Platform (IDP)                    │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────────┐  │
│  │ Software Catalog │  │ Golden Templates │  │ Infra Orchestrator    │  │
│  │ (Sahiplik, API)  │  │ (Java 25 + Boot) │  │ (Crossplane/Terraform)│  │
│  └────────┬─────────┘  └────────┬─────────┘  └───────────┬───────────┘  │
└───────────┼─────────────────────┼────────────────────────┼──────────────┘
            ▼                     ▼                        ▼
   [Git Repo + CI/CD]    [ArgoCD + Canary]       [PostgreSQL + Vault +
   (Cosign + SBOM)       (Ders 2 & Ders 3)        OTel + FinOps Tags]
```

> **Mühendis Notu:** Bir platform ekibinin başarısı "kaç tane CNCF aracı kurduk" sayısıyla ölçülmez. Gerçek başarı metriği **Time to First Hello World in Production** (yeni bir servisin ilk commit'ten canlıya çıkış süresi) ve geliştirici memnuniyetidir (DevEx).

## İç Geliştirici Portalı ve Self-Servis Şablonlar

Modern bir IDP'de (örneğin **Backstage** veya benzeri portallar) her mikroservisin kimlik kartı, kendi deposundaki tek bir `catalog-info.yaml` dosyasıdır. Bu dosya sayesinde gece 03:00'te bir servis alarm verdiğinde "Bunun sahibi kim, OpenAPI dokümanı nerede, maliyet merkezi ne?" diye Slack'te dedektiflik yapmazsınız:

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: invoice-service
  description: E-fatura ve vergi hesaplama servisi
  annotations:
    argocd/app-name: invoice-service-prod
    finops.acme.io/cost-center: CC-4200-BILLING
    backstage.io/techdocs-ref: dir:.
  tags:
    - java-25
    - spring-boot-4
    - golden-path-v3
spec:
  type: service
  lifecycle: production
  owner: team-billing
  system: commerce-core
  providesApis:
    - invoice-rest-api-v2
```

Ancak platform mühendisliği yalnızca YAML şablonları üretmek değildir. Java & Spring Boot ekosisteminde bir platform ekibinin geliştiricilere sunabileceği en güçlü silah, **kurumsal Spring Boot Auto-Configuration Starter** kütüphaneleridir.

## Altın Yolu Koda Dökmek: Kurumsal Spring Boot Starter

Şirketinizdeki 60 mikroservisin her birinde OpenTelemetry izlemeyi, FinOps maliyet etiketi eklemeyi, graceful shutdown ayarlarını ve güvenlik başlıklarını elle kopyalamak yerine tek bir `acme-platform-spring-boot-starter` bağımlılığı sunarsınız.

Aşağıdaki modern Java 25 + Spring Boot 3.4+/4.0 otomatik yapılandırması, bu starter'ı ekleyen her servisin Micrometer/OpenTelemetry metriklerine standart sahiplik ve maliyet merkezi etiketlerini (FinOps görünürlüğü için) sıfır ek kodla işler:

```java
package com.acme.platform.autoconfigure;

import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.boot.actuate.autoconfigure.metrics.MeterRegistryCustomizer;
import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.validation.annotation.Validated;
import jakarta.validation.constraints.NotBlank;

@AutoConfiguration
@ConditionalOnClass(MeterRegistry.class)
@EnableConfigurationProperties(PlatformServiceMetadata.class)
public class AcmeObservabilityAutoConfiguration {

    @Bean
    MeterRegistryCustomizer<MeterRegistry> platformCommonTags(
            PlatformServiceMetadata metadata) {
        return registry -> registry.config().commonTags(
                "service.name", metadata.name(),
                "service.owner", metadata.owner(),
                "finops.cost_center", metadata.costCenter(),
                "platform.golden_path", "v3"
        );
    }
}

@Validated
@ConfigurationProperties(prefix = "acme.platform.service")
record PlatformServiceMetadata(
        @NotBlank String name,
        @NotBlank String owner,
        @NotBlank String costCenter
) {}
```

Geliştirici yalnızca `application.yaml` içine 3 satırlık servis kimliğini yazar; geri kalan tüm gözlemlenebilirlik, FinOps etiketleme, Virtual Threads uyumluluğu ve güvenlik standartları otomatik devreye girer. Platform ekibi bir güvenlik yaması veya yeni bir OTel standardı getirdiğinde tek bir starter sürümü yükseltmesi tüm filoyu günceller.

### Ticket Ops'tan Platform Mühendisliğine Geçiş

| Kriter | Geleneksel Ops (Ticket Tabanlı) | Platform Mühendisliği (IDP) |
| :--- | :--- | :--- |
| **Etkileşim Modeli** | Jira bileti aç, 5 gün bekle | Self-servis portal ve API üzerinden 5 dakikada hazır |
| **Standartlaşma** | PDF dokümanları ve sözlü uyarılar | Çalışan kod (Golden Templates + Boot Starter) |
| **Geliştirici Odağı** | %40 altyapı & YAML, %60 ürün | %90 ürün ve iş mantığı, %10 platform yapılandırması |
| **Ölçeklenebilirlik** | Ekip büyüdükçe Ops darboğazı büyür | Tek platform ekibi onlarca ürün ekibini destekler |

> **Altın Kural:** Platform ekibinizi bir altyapı destek masası gibi değil, **bir ürün ekibi gibi** yönetin. İç kullanıcı araştırması yapın, benimsenme oranlarını (adoption rate) takip edin ve geliştiricilerin en çok zaman kaybettiği darboğazları (friction points) önceliklendirin.

## Gerçek Hayatta Ne Zaman Patlar?

- **Fildişi Kule Sendromu:** Platform ekibi, ürün geliştiricileriyle tek bir görüşme yapmadan 8 ay boyunca kusursuz sandığı bir portal inşa eder. Lansman günü geldiğinde geliştiricilerin gerçek derdine derman olmadığı anlaşılır ve kimse kullanmaz.
- **Kara Kutu (Leaky Abstraction) Tuzağı:** Basit durumlarda harika çalışan ama bir hata çıktığında geliştiriciye "Hata kodu: 500" dışında hiçbir şey göstermeyen aşırı soyutlanmış platformlar nefret toplar. Her soyutlamanın arkasında anlaşılır hata mesajları ve gerekirse "kaçış kapağı" (escape hatch) olmalıdır.
- **Zorunlu Kullanım Politikası:** Geliştiriciler Altın Yolu kullanmıyorsa sorun geliştiricilerde değil, yolun yeterince "altın" olmamasındadır. Zorunluluk koymadan önce deneyimi iyileştirin.

## Özet ve Altın Kurallar

- **Bilişsel yükü azaltın:** Ürün ekiplerini Kubernetes ve bulut detaylarında boğmak yerine, tekrar eden altyapı işlerini IDP üzerinden self-servis hâle getirin.
- **Altın Yolları kodla sunun:** Politika dokümanları okunmaz; Spring Boot Auto-Configuration starter'ları ve GitOps şablonları ise her gün kullanılır.
- **İç müşterinizi dinleyin:** Platform bir projeden ibaret değildir; geri bildirimle sürekli evrilen yaşayan bir iç üründür.
- **FinOps ve güvenliği varsayılan yapın:** Maliyet merkezleri, SBOM ve gözlemlenebilirlik sonradan eklenen yamalar değil, şablonun doğuştan parçası olmalıdır.

## Pratik Görev

Kendi ekibinizde (veya örnek bir çoklu servis projesinde) mini bir "Altın Yol Starter" tasarlayın:

1. `acme-platform-starter` adında ayrı bir Maven/Gradle modülü oluşturun ve içine yukarıdaki gibi bir `@AutoConfiguration` sınıfı ekleyin (`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` dosyasını unutmayın).
2. Bu starter'a hem ortak Micrometer etiketlerini hem de Ders 2'deki varsayılan `graceful` shutdown ve probe ayarlarını ekleyin.
3. Starter'ı boş bir Spring Boot projesine bağımlılık olarak ekleyip tek satır ekstra Java kodu yazmadan `/actuator/prometheus` çıktısında `service_owner` ve `finops_cost_center` etiketlerinin göründüğünü doğrulayın.

*Bölümün son dersinde, kurduğumuz tüm bu CI/CD, Canary, GitOps ve IDP yatırımlarının gerçekten işe yarayıp yaramadığını hislerle değil verilerle nasıl ölçeceğimizi — DORA metrikleri ve SPACE çerçevesini — inceleyeceğiz.*

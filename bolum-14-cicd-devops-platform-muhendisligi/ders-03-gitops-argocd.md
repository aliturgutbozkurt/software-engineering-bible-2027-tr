# Bölüm 14 — Ders 3: GitOps Yaklaşımı: ArgoCD ve Bildirimsel (Declarative) Altyapı

Bir akşam üretim ortamındaki `order-service` beklenmedik şekilde `OOMKilled` hatası vermeye başlar. Nöbetçi mühendis hızlıca çözüm üretmek için terminali açar, `kubectl edit deployment order-service` komutunu çalıştırır, bellek limitini `512Mi`'den `2Gi`'ye çıkarır ve rahat bir nefes alır. İki hafta sonra bir başka mühendis masum bir metin değişikliği için yeni sürüm çıkarır. CI boru hattı eski YAML dosyasını tekrar uygular, bellek limiti sessizce `512Mi`'ye düşer ve gece yarısı alarmlar yeniden çalmaya başlar.

Bu tanıdık kâbusun mühendislikteki adı **Configuration Drift** (yapılandırma kayması) sendromudur. Üretim ortamında gerçekte ne çalıştığını kimsenin tam olarak bilmediği, sözlü tarihle yönetilen sistemlerin kaçınılmaz sonudur.

**GitOps**, bu kaosu tek bir radikal kuralla bitirir: **Git, üretim ortamının tek gerçek kaynağıdır (Single Source of Truth).** Git'te yazmıyorsa üretimde de var olmamalıdır.

## Push Yerine Pull: Uzlaşma Döngüsünün Gücü

Ders 1'de kurduğumuz geleneksel CI boru hatları genellikle **Push** modeliyle çalışır: CI sunucusu derlemeyi bitirir, elindeki çok yetkili `kubeconfig` anahtarıyla üretim kümesine bağlanır ve `kubectl apply` komutunu iter. Bu modelde iki büyük tehlike vardır: Birincisi, CI sisteminiz ele geçirilirse saldırgan doğrudan üretim kümenizin anahtarını alır. İkincisi, dağıtım bittikten sonra kümede bir şey değişirse CI bunu asla fark etmez.

GitOps ise **Pull** modelini benimser. Kümenin içinde yaşayan bir **GitOps ajanı (ArgoCD)**, Git deposunu sürekli gözler (reconciliation loop). Git'teki arzulanan durum (desired state) ile kümedeki gerçek durum (live state) arasında en ufak bir sapma gördüğünde alarm verir — hatta isterseniz sapmayı saniyeler içinde otomatik olarak düzeltir (**self-healing**):

```text
[App Repo (Java)] ──► [CI Pipeline] ──► [OCI Registry (Cosign İmzalı)]
                            │
                            ▼ (Sadece imaj tag'ini güncelleyen PR/Commit)
                     [GitOps Config Repo]
                            ▲
                            │ (Sürekli Pull & Karşılaştır)
                 ┌──────────┴──────────┐
                 │  ArgoCD Controller  │  (Küme içinde, dışarıya port açmaz)
                 └──────────┬──────────┘
                            │ (Reconcile & Self-Heal)
                            ▼
                 [Kubernetes Production]
                 (Spring Boot + Rollouts)
```

| Boyut | Push Tabanlı Dağıtım | Pull Tabanlı GitOps (ArgoCD) |
| :--- | :--- | :--- |
| **Güvenlik Sınırı** | CI aracında üretim `cluster-admin` yetkisi gerekir | Küme kimlik bilgileri küme içinde kalır, dışarı çıkmaz |
| **Drift (Kayma) Tespiti** | Yok (bir sonraki deploy'a kadar fark edilmez) | Sürekli (saniyeler içinde tespit ve `selfHeal`) |
| **Geri Alma (Rollback)** | Eski CI işini bulup yeniden çalıştırma umudu | Tek komut: `git revert` |
| **Denetlenebilirlik (Audit)** | "Kim ne zaman çalıştırdı?" log kazısı | Her değişiklik imzalı Git commit ve PR geçmişinde |

## ArgoCD ile Bildirimsel Dağıtım ve Kendi Kendini Onarma

Bildirimsel (declarative) yaklaşımda sisteme *"şu komutu çalıştır, sonra şu dosyayı kopyala"* (imperative) demeyiz; *"üretimde `order-service` imajının `sha-9f3a21` sürümünden 4 kopya çalışıyor olmalı"* deriz. O hedefe nasıl ulaşacağını Kubernetes ve ArgoCD çözer.

Ders 2'deki Canary stratejisiyle tam uyumlu, kendi kendini onaran bir ArgoCD `Application` tanımı şöyle görünür:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: order-service-prod
  namespace: argocd
spec:
  project: commerce-core
  source:
    repoURL: https://github.com/acme/commerce-gitops-config.git
    targetRevision: main
    path: apps/order-service/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: commerce-prod
  syncPolicy:
    automated:
      prune: true      # Git'ten silinen kaynakları kümeden de temizle
      selfHeal: true   # Elle yapılan kubectl edit değişikliklerini geri al
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

Bu tanım sayesinde biri yanlışlıkla üretimde bir servisi silerse veya elle kurcalarsa, ArgoCD saniyeler içinde Git'teki onaylı hâli geri yükler. Ayrıca bir sürümde beklenmedik sorun çıktığında yapacağınız tek şey GitOps deposunda `git revert` yapmaktır; ArgoCD değişikliği görür ve kümeyi eski kararlı hâline çeker.

> **Mühendis Notu:** Uygulama kaynak kodunuz (`order-service`) ile dağıtım manifestlerinizin bulunduğu GitOps deposunu (`commerce-gitops-config`) birbirinden ayırın. Tek depoda tutmak hem CI döngülerinin birbirini sonsuza kadar tetiklemesine yol açar hem de üretim altyapısı için ayrı RBAC onay kuralları tanımlamanızı zorlaştırır.

## Spring Boot Tarafında Bildirimsel Konfigürasyon ve Secret Yönetimi

GitOps'u yeni öğrenen her ekibin ilk sorduğu soru şudur: *"Her şey Git'te duruyorsa veritabanı şifrelerini ve API anahtarlarını da mı Git'e koyacağız?"*

Kesinlikle **hayır!** 2027 standardında Git'e yalnızca şifrenin kendisi değil, **şifrenin nereden alınacağının bildirimsel tarifi** konur. Küme içinde çalışan **External Secrets Operator (ESO)**, HashiCorp Vault veya AWS/GCP Secret Manager'dan gizli veriyi çekip Kubernetes Secret olarak pod'a bağlar.

Spring Boot 3.4+ ve 4.0 tarafında ise bu gizli dosyaları `configtree` ile okuyup Java 25 `record` tabanlı, başlangıçta doğrulanan (`@Validated`) yapılandırma sınıflarına bağlamak en temiz desendir:

```java
package com.example.order.config;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Positive;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

import java.time.Duration;

@Validated
@ConfigurationProperties(prefix = "order.payment")
public record PaymentGatewayProperties(
        @NotBlank String endpointUrl,
        @NotBlank String apiKey,
        @Positive int maxRetries,
        Duration timeout
) {
    public PaymentGatewayProperties {
        if (timeout == null || timeout.isNegative() || timeout.isZero()) {
            timeout = Duration.ofSeconds(3);
        }
    }
}
```

Ve `application.yaml` içinde tek satırlık bağlantı:

```yaml
spring:
  config:
    import: optional:configtree:/etc/secrets/order-payment/
```

Bu tasarımın GitOps ile harika bir sinerjisi vardır: Eğer GitOps deposunda bir ortam değişkeni unutulur veya External Secret eşlenemezse, Spring Boot uygulaması başlangıçta **fail-fast** olarak hata verir ve pod `Ready` durumuna geçmez. ArgoCD ve Kubernetes bunu anında fark eder, yeni pod'a hiç trafik yönlendirmez ve rollout'u `Degraded` olarak durdurur.

> **Altın Kural:** Üretim kümesinde insanlara varsayılan olarak **yalnızca salt-okunur (`read-only`)** yetki verin. Acil durumlar için zaman sınırlı "break-glass" (camı kır) prosedürünüz olsun; normal işleyişte üretimdeki her değişiklik bir Pull Request'ten geçmelidir.

## Gerçek Hayatta Ne Zaman Patlar?

- **"Ortam Dalları" (Environment Branches) Tuzağı:** `dev`, `staging`, `prod` için ayrı Git branch'leri açıp aralarında sürekli `git merge` yapmak, bir süre sonra içinden çıkılmaz çakışmalara (merge hell) dönüşür. Bunun yerine tek bir `main` dalı kullanın; ortam farklarını Kustomize `overlays/staging` ve `overlays/prod` klasörleriyle yönetin.
- **Git Geçmişine Sızan Şifre:** Bir geliştirici yanlışlıkla gerçek bir API anahtarını GitOps deposuna gönderip sonraki commit'te silerse, o anahtar hâlâ Git geçmişindedir. Sızan her anahtar anında geçersiz kılınmalı (rotate) ve CI'da `gitleaks` gibi secret tarayıcıları zorunlu tutulmalıdır.
- **Büyük "Monolith" ArgoCD Uygulamaları:** Tüm şirketin 80 mikroservisini tek bir ArgoCD `Application` içine tıkarsanız, tek bir servisteki YAML yazım hatası tüm şirketin senkronizasyonunu kilitler. **ApplicationSet** kullanarak her servisi izole ama şablonlu biçimde yönetin.

## Özet ve Altın Kurallar

- **Tek Gerçek Kaynak Git'tir:** Üretimde çalışan her kaynak versiyonlanmış, gözden geçirilmiş ve değiştirilemez (immutable) bir Git commit'ine dayanmalıdır.
- **Pull Modeli Güvenliği Artırır:** ArgoCD gibi küme içi ajanlar sayesinde üretim kümesinin yazma anahtarlarını dışarıdaki CI sunucularına dağıtmazsınız.
- **Drift'i Öldürün:** `selfHeal: true` ve `prune: true` ayarlarıyla elle yapılan gizli müdahaleleri ve unutulmuş yetim kaynakları otomatik temizleyin.
- **Secret'ları Git'ten Uzak Tutun:** External Secrets Operator ve Spring Boot `configtree` + `@Validated` `record` yapısıyla hem güvenli hem fail-fast konfigürasyon kurun.

## Pratik Görev

Yerel makinenizde `kind` veya `k3d` ile hafif bir Kubernetes kümesi ayağa kaldırıp şu akışı 30 dakikada deneyimleyin:

1. Kümeye ArgoCD kurun ve bir Spring Boot servisi için `overlays/dev` ve `overlays/prod` klasör yapısına sahip küçük bir GitOps konfigürasyon deposu oluşturun.
2. `selfHeal: true` etkin bir ArgoCD `Application` tanımlayıp uygulamayı eşitleyin.
3. Terminalden bilerek `kubectl scale deployment <servis-adi> --replicas=5` çalıştırarak elle müdahale edin ve ArgoCD'nin birkaç saniye içinde kopya sayısını Git'teki değerine geri çektiğini canlı izleyin.

*Bir sonraki derste, tüm bu CI/CD, Canary ve GitOps altyapısını her ekibin sıfırdan kurmak zorunda kalmaması için nasıl bir iç ürüne dönüştüreceğimizi — Platform Mühendisliği (IDP) ve Altın Yolları — inceleyeceğiz.*

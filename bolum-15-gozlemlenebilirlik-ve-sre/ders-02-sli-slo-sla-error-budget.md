# Bölüm 15 — Ders 2: SLI, SLO, SLA ve Hata Bütçesi (Error Budget) Yönetimi

Ürün yöneticisi toplantı odasına girer ve cümlesini patlatır: *"Arkadaşlar, ödeme servisimiz bundan sonra %100 ayakta kalsın, tek bir hata bile istemiyoruz!"* O an odadaki kıdemli SRE mühendisi kahvesinden bir yudum alır ve gülümser: *"%100 güvenilirlik, neredeyse her yazılım sistemi için yanlış hedeftir."*

Neden mi? Çünkü kullanıcının cep telefonu zaten %99.9 güvenilir bir baz istasyonuna bağlıdır. Senin sistemini %99.99'dan %99.999'a çıkarmak, mühendislik ve bulut (FinOps) maliyetini 10 kat artırırken, son kullanıcı bu farkı **hissetmez bile**. Üstelik sıfır hata hedefi demek, sıfır deploy ve sıfır yeni özellik demektir. Ders 1'de OpenTelemetry ve Micrometer ile sistemimizin nabzını nasıl ölçeceğimizi gördük; şimdi bu ham veriyi ürün ve mühendislik ekipleri arasında ortak bir dile dönüştüren SRE'nin en güçlü mekanizmasını — **SLI, SLO, SLA ve Hata Bütçesi** üçgenini — masaya yatırıyoruz.

## Üç Harfli Kısaltmaların Gerçek Anlamı: SLI, SLO ve SLA

Bu üç kavram toplantılarda sıkça birbirine karıştırılır ama aralarındaki sınır jilet gibi nettir:

* **SLI (Service Level Indicator — Gösterge):** Kullanıcının deneyimlediği hizmet kalitesinin *ölçülen* sayısal değeridir. Formülü her zaman şudur:
  `SLI = (Başarılı Olay Sayısı / Toplam Geçerli Olay Sayısı) × 100`
  Örnek: "Son 30 günde 300 ms altında ve HTTP 5xx dönmeden tamamlanan `/api/v1/payments` isteklerinin oranı."
* **SLO (Service Level Objective — Hedef):** Mühendislik ve ürün ekibinin *kendi içinde* anlaştığı hedef eşiktir. Örnek: "30 günlük kayan pencerede ödeme SLI'ımız en az **%99.9** olmalıdır."
* **SLA (Service Level Agreement — Sözleşme):** Müşteriyle imzalanan, ihlal edildiğinde para iadesi, kredi veya hukuki yaptırım doğuran *resmi sözleşmedir*. SLA her zaman SLO'dan daha gevşek tutulur (örneğin SLO %99.95 ise SLA %99.9'dur) ki sözleşmeyi delmeden önce müdahale edecek tampon alanın kalsın.

> **Altın Kural:** CPU kullanımı veya bellek doluluğu **SLI değildir!** Kullanıcı senin sunucunun CPU'sunun %85 olmasını umursamaz; ödeme butonuna bastığında 300 ms içinde yanıt alıp almadığını umursar. SLI her zaman kullanıcı acısını doğrudan yansıtmalıdır.

## "Dokuzlar" Ekonomisi ve Hata Bütçesi (Error Budget)

SLO'nun en dahiyane yan ürünü **Hata Bütçesi**dir. Eğer SLO hedefin %99.9 ise, sisteminin 30 gün içinde **%0.1** oranında hata yapma veya yavaşlama "hakkı" vardır. Bu bütçe boşa harcanacak bir çöp değil, **inovasyon yakıtıdır**: yeni özellik çıkarken, veritabanı yükseltirken veya kaos testi yaparken bu bütçeden harcarsın.

| Güvenilirlik (SLO) | 30 Günlük Hata Bütçesi | Yıllık Hata Bütçesi | Mimari & FinOps Gerçeği | Tipik Kullanım Alanı |
| :--- | :--- | :--- | :--- | :--- |
| **%99.0 (2 Dokuz)** | 7 saat 18 dakika | 3.65 gün | Tek bölge (single-AZ), basit kurulum | İç yönetim panelleri, batch işler |
| **%99.9 (3 Dokuz)** | 43 dakika 49 saniye | 8 saat 46 dakika | Çoklu zone (multi-AZ), otomatik failover | Standart B2B SaaS, e-ticaret API'leri |
| **%99.95 (3.5 Dokuz)** | 21 dakika 55 saniye | 4 saat 23 dakika | Canary deploy, sıkı circuit breaker | Ödeme geçitleri, ana mobil API |
| **%99.99 (4 Dokuz)** | 4 dakika 23 saniye | 52 dakika 36 saniye | Çoklu bölge (multi-region) aktif-aktif | Küresel bankacılık, kimlik doğrulama |
| **%99.999 (5 Dokuz)** | 26 saniye | 5 dakika 15 saniye | Devasa maliyet, donanım yedekliliği | Telekom omurgası, havacılık, sağlık |

Hata bütçesi, "Ürün ekibi hep yeni özellik istiyor, SRE ekibi hep frenliyor!" kavgasını bilimsel olarak bitirir. Bütçe **pozitifse** (%20'den fazla kaldıysa) tam gaz yeni özellik deploy edilir. Bütçe **tükendiyse** (sıfıra indiyse) otomatik olarak *Feature Freeze* devreye girer: yeni özellik çıkışı durdurulur, tüm sprint güvenilirlik borcuna (bug fix, performans, test) ayrılır.

```text
  [Hata Bütçesi > %20]  --->  Tam Gaz Yeni Özellik & Deneysel Deploylar
            |
            v  (Arızalar bütçeyi yer)
  [Hata Bütçesi %1-20]  --->  Sadece Düşük Riskli Deploy + Canary Zorunlu
            |
            v  (Bütçe Tükendi!)
  [Hata Bütçesi <= %0]  --->  FEATURE FREEZE: Sadece P0 Fix & Güvenilirlik İşi
```

## Spring Boot ve Micrometer ile SLI Ölçümü ve Hata Bütçesi Politikası

Ders 1'de kurduğumuz Micrometer altyapısını SLO ölçümü için jilet gibi keskin hale getirmek çok kolaydır. Prometheus/OTLP histogramlarında rastgele ortalama (average) almak yerine, doğrudan SLO eşiğinize göre **histogram kovaları (SLO buckets)** tanımlamalısınız:

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        # 100ms, 300ms (SLO eşiğimiz) ve 1s için kesin kova sınırları
        http.server.requests: 100ms, 300ms, 1s
```

Bu konfigürasyon sayesinde PromQL tarafında 300 ms altında ve hatasız tamamlanan isteklerin (SLI) oranını tahmin yürütmeden, matematiksel kesinlikle hesaplayabilirsin:

```promql
# 300ms altında ve 5xx olmayan başarılı ödeme isteklerinin oranı (SLI)
sum(rate(http_server_requests_seconds_bucket{uri="/api/v1/payments", status!~"5..", le="0.3"}[30d]))
/
sum(rate(http_server_requests_seconds_count{uri="/api/v1/payments"}[30d]))
```

Peki bu hata bütçesini CI/CD hattına (örneğin bir Platform Engineering / Deployment Gate servisine) nasıl entegre edersin? Modern Java 21–25'in `record`, `sealed interface` ve **Pattern Matching** özellikleriyle tertemiz bir Hata Bütçesi Karar Motoru yazalım:

```java
package com.bible.sre.slo;

import org.springframework.stereotype.Component;

@Component
public class ErrorBudgetPolicyEngine {

    public record SloSnapshot(String serviceName, double sloTarget, long totalEvents, long goodEvents) {
        public double allowedErrorRatio() {
            return 1.0 - sloTarget;
        }

        public double actualErrorRatio() {
            if (totalEvents == 0) return 0.0;
            return (double) (totalEvents - goodEvents) / totalEvents;
        }

        public double remainingBudgetPercent() {
            if (allowedErrorRatio() <= 0.0) return 0.0;
            double consumed = actualErrorRatio() / allowedErrorRatio();
            return Math.max(0.0, (1.0 - consumed) * 100.0);
        }
    }

    public sealed interface ReleaseDecision permits AllowFullRelease, RequireCanaryOnly, FreezeFeatures {}
    public record AllowFullRelease(double remainingPercent) implements ReleaseDecision {}
    public record RequireCanaryOnly(double remainingPercent, String reason) implements ReleaseDecision {}
    public record FreezeFeatures(String serviceName, String actionRequired) implements ReleaseDecision {}

    public ReleaseDecision evaluate(SloSnapshot snapshot) {
        double remaining = snapshot.remainingBudgetPercent();
        if (remaining <= 0.0) {
            return new FreezeFeatures(
                snapshot.serviceName(),
                "Hata bütçesi tükendi. Sadece P0 hata düzeltmeleri ve güvenilirlik PR'ları onaylanır."
            );
        }
        if (remaining < 20.0) {
            return new RequireCanaryOnly(remaining, "Hata bütçesi kritik seviyede (%20 altı).");
        }
        return new AllowFullRelease(remaining);
    }

    public String describeDecision(ReleaseDecision decision) {
        return switch (decision) {
            case AllowFullRelease(var rem) ->
                "ONAYLANDI: Kalan hata bütçesi %.1f%%. Standart deploy serbest.".formatted(rem);
            case RequireCanaryOnly(var rem, var reason) ->
                "KISITLI ONAY (%.1f%%): %s Yalnızca %%5 canary rollout yapılabilir.".formatted(rem, reason);
            case FreezeFeatures(var svc, var action) ->
                "ENGEL (%s): %s".formatted(svc, action);
        };
    }
}
```

> **Mühendis Notu:** 2027'de iyi bir Platform Engineering ekibi bu karar motorunu CI/CD pipeline'ına (GitHub Actions / Argo Rollouts) otomatik bir "Release Gate" olarak bağlar. Ayrıca SLO tanımlarını kodun veya wiki'nin tozlu sayfalarında bırakmak yerine **OpenSLO** YAML standardıyla Git reposunda versiyonlar (SLO-as-Code) ve Sloth/Pyrra gibi araçlarla Prometheus kurallarını otomatik ürettirir.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Ortalama (Average) Gecikmeyi SLI Yapmak:** 99 isteğin 10 ms, 1 isteğin 10 saniye sürdüğü bir sistemde ortalama 109 ms çıkar ve her şey harika görünür — oysa en değerli müşterilerin ekran başında donakalmıştır. Gecikme SLI'ları her zaman **yüzdelik dilim (p95, p99)** veya yukarıdaki gibi **histogram eşiği** (`<= 300ms`) üzerinden tanımlanmalıdır.
2. **4xx İstemci Hatalarını Sunucu Hatası Saymak:** Kullanıcının şifresini yanlış girmesi (`401`) veya geçersiz kredi kartı numarası yazması (`400`) senin sisteminin arızalı olduğu anlamına gelmez. SLI paydasında veya hata tanımında `4xx` hatalarını (istisna: `429 Too Many Requests` kapasite sorunuysa) sunucu hatası olarak sayarsan hata bütçen yanlışlıkla erir.
3. **Dişsiz Hata Bütçesi Politikası:** Hata bütçesi sıfıra indiğinde yöneticiler "Ama bu özellik lansmana yetişmeli, bu seferlik istisna yapalım!" diyorsa ortada SRE kültürü değil, sadece süslü dashboard'lar vardır. Politika herkes tarafından önceden imzalanmalı ve istisnasız uygulanmalıdır.
4. **Dış Bağımlılıkları Hesaba Katmamak:** Ödeme altyapın %99.9 SLA veren bir banka API'sine senkron bağlıysa, senin kendi servisine %99.99 SLO koyman matematiksel olarak imkânsızdır (asenkron kuyruk veya yedek sağlayıcı/fallback mekanizman yoksa).

## Özet ve Altın Kurallar

* **%100 güvenilirlik hedef değil, tuzaktır:** Her ekstra "9", mühendislik ve bulut maliyetini katlar; kullanıcının mutlu olduğu *yeterince iyi* eşiği (SLO) seç.
* **SLI = Kullanıcı Deneyimi:** Altyapı metriklerini değil, kullanıcının başarısını (gecikme, erişilebilirlik, veri tazeliği) ölç.
* **SLO < SLA kuralını unutma:** İç hedefin (SLO) her zaman müşteriye verdiğin sözleşmeden (SLA) daha sıkı olsun.
* **Hata Bütçesini bir sözleşme gibi yönet:** Bütçe varsa hızlan, bütçe bittiyse dur ve sistemi sağlamlaştır.

## Pratik Görev

Ders 1'de kurduğun Spring Boot ödeme servisi için gerçek bir **SLO-as-Code** paketi tasarla:

1. Ödeme servisi için iki net SLI yaz: biri **Erişilebilirlik** (`status!~"5.."`), diğeri **Gecikme** (`<= 300ms`). 30 günlük SLO hedefini `%99.9` olarak belirle ve izin verilen maksimum hatalı istek sayısını (ayda 1.000.000 istek varsayımıyla) hesapla.
2. `application.yaml` dosyana `management.metrics.distribution.slo` kovalarını ekle ve `/actuator/prometheus` çıktısında `le="0.3"` kovasının oluştuğunu doğrula.
3. Yukarıdaki `ErrorBudgetPolicyEngine` sınıfına, birim testler (JUnit 5) yazarak kalan bütçenin `%50`, `%12` ve `%0` olduğu senaryolarda doğru `ReleaseDecision` döndüğünü doğrula. Bir sonraki derste bu SLO'ları kullanarak gece yarısı seni boş yere uyandırmayan **Akıllı Alarm (Burn-Rate Alerting)** tasarımına geçeceğiz!

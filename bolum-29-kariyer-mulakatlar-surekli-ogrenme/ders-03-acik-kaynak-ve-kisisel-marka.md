# Bölüm 29 — Ders 3: Açık Kaynak Katkısı, Teknik Yazarlık ve Kişisel Marka İnşası

Ders 2'de 2027'nin modern teknik mülakatlarını nasıl geçeceğimizi konuştuk. Peki size en iyi iş tekliflerinin, danışmanlık fırsatlarının ve konferans davetlerinin çoğunun **CV bile göndermeden** geldiğini söylesem?

Geçen yıl bir arkadaşım, kendi şirketinde Spring Boot + PostgreSQL `pgvector` ile yaşadığı bir bağlantı havuzu (connection pool) ve bellek sızıntısı sorununu üç gün boyunca araştırıp çözdü. Çözümü çekmecede bırakmak yerine iki şey yaptı: İlgili açık kaynak kütüphaneye 18 satırlık tertemiz bir düzeltme PR'ı açtı ve yaşadıklarını gerçek flamegraph grafikleriyle 1.200 kelimelik bir teknik yazıya döktü. O yazı Hacker News'te ilk sayfaya çıktı; ertesi ay üç farklı şirketten doğrudan Staff Engineer görüşme daveti aldı — üstelik mülakatın yarısı zaten o yazıyı tartışarak geçti.

2027'de internet, yapay zekânın ürettiği ruhsuz "Spring Boot'ta 10 Harika İpucu!" yazılarıyla ve açık kaynak repolarına yağan düşük kaliteli otomatik PR'larla dolup taşmış durumda. Bu gürültü denizi, ironik biçimde sizin için dev bir fırsat yaratıyor: **Gerçek üretim yaralarından doğan samimi mühendislik yazıları ve yüksek kaliteli açık kaynak katkıları hiç olmadığı kadar nadir ve değerli.**

## 2027'de Kişisel Marka: "Influencer" Olmak Değil, Güven İnşa Etmek

Birçok mühendis "kişisel marka" lafını duyunca yüzünü buruşturur; aklına LinkedIn'de kahve fotoğrafıyla motivasyon sözü paylaşanlar gelir. Mühendislikte kişisel marka o değildir. Kişisel marka, **siz odada yokken insanların teknik uzmanlığınız hakkında söyledikleridir**.

Bunu besleyen mekanizma tek yönlü bir reklam değil, kendi kendini büyüten bir kaldıraç çarkıdır (flywheel):

```text
  [ Üretimde Gerçek Bir Sorun Çöz ]
                 │
                 ▼
  [ Öğrendiklerini Belgele: Yazı / OSS PR ]
                 │
                 ▼
  [ Topluluk Eleştirisi & İyileştirme ] ──► (Daha Derin Teknik Anlayış)
                 │
                 ▼
  [ Görünür Güven & Doğal Fırsatlar ] ────► (Daha Zorlu Problemler)
```

> **Altın Kural:** "Ünlü olmak" için yazmayın; **6 ay önceki kendinize zaman kazandırmak için** yazın. En çok okunan ve en çok kapı açan teknik içerikler, "her şeyi biliyorum" diyenler değil, *"Şu hatayı aldık, şu üç hipotezi denedik, ikisi çuvalladı, üçüncüsü neden çalıştı?"* diye anlatanlardır.

## AI Gürültüsü Çağında Yüksek Sinyalli Açık Kaynak Katkısı

2027'de açık kaynak proje yöneticileri (maintainers) bir dertten yakınıyor: AI ajanlarıyla rastgele üretilmiş, test edilmemiş, projenin felsefesini anlamayan "PR spam'i". Bu yüzden "README'deki yazım hatasını düzelttim" dönemi bitti; güven kazandıran katkılar artık çok net ayrışıyor:

| Katkı Türü | Düşük Sinyal (2027'de Görmezden Gelinir) | Yüksek Sinyal (Kapı Açar, Saygı Kazandırır) |
| :--- | :--- | :--- |
| **Issue Açma** | "Çalışmıyor, acil yardım!" | `Testcontainers` ile hatayı tek komutla üreten minimal repo (MRE) |
| **Kod / PR** | AI'ın ürettiği bağlamdan kopuk 500 satırlık refactor | Küçük, iyi test edilmiş bug-fix veya temiz bir Spring Boot Starter |
| **Dokümantasyon** | Virgül düzeltme | Yeni bir özelliğin (ör. Spring AI MCP entegrasyonu) uçtan uca çalışan örneği |
| **Topluluk** | Sadece kendi linkini paylaşmak | GitHub Discussions'ta başka geliştiricilerin gerçek sorunlarını çözmek |

Kendi küçük açık kaynak paketinizi yayınlamak veya Spring ekosistemine katkı yapmak istiyorsanız, en değerli becerilerden biri **temiz bir Spring Boot Auto-Configuration** yazabilmektir. Örneğin şirketinizde OpenTelemetry izlerine otomatik FinOps maliyet etiketi ekleyen bir mekanizma kurdunuz; bunu herkese açık, tak-çalıştır bir Spring Boot 3.4+/4.0 starter'ına dönüştürmek düşündüğünüzden çok daha sadedir:

```java
package io.github.yourhandle.finops.autoconfigure;

import io.micrometer.observation.ObservationFilter;
import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;

// Java 21-25 LTS: Değişmez ve tip güvenli yapılandırma kaydı
@ConfigurationProperties(prefix = "finops.telemetry")
public record FinOpsTelemetryProperties(
        boolean enabled,
        String costCenter,
        String environment
) {
    public FinOpsTelemetryProperties {
        if (costCenter == null || costCenter.isBlank()) {
            costCenter = "unassigned";
        }
        if (environment == null || environment.isBlank()) {
            environment = "production";
        }
    }
}

@AutoConfiguration
@ConditionalOnClass(ObservationFilter.class)
@ConditionalOnProperty(prefix = "finops.telemetry", name = "enabled", havingValue = "true", matchIfMissing = true)
@EnableConfigurationProperties(FinOpsTelemetryProperties.class)
public class FinOpsTelemetryAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public ObservationFilter finOpsCostCenterFilter(FinOpsTelemetryProperties props) {
        return context -> context.addLowCardinalityKeyValue(
                io.micrometer.common.KeyValue.of("finops.cost_center", props.costCenter())
        ).addLowCardinalityKeyValue(
                io.micrometer.common.KeyValue.of("finops.env", props.environment())
        );
    }
}
```

Bu 40 satırlık kodda neden bir Staff Engineer imzası var? Çünkü `@ConditionalOnMissingBean` ile kullanıcının kendi bean'ini ezmesine izin verir, `@ConditionalOnProperty` ile tek satır YAML ayarıyla kapatılabilir ve `record` ile güvenli varsayılanlar sunar. Buna bir de `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` dosyasını ve `ApplicationContextRunner` kullanan 20 satırlık bir birim testini eklediğinizde, GitHub'da gururla sergileyebileceğiniz profesyonel bir açık kaynak kütüphaneniz hazır olur.

## Teknik Yazarlık: Zihninizi Keskinleştiren En İyi Debugger

Teknik yazı yazmanın gizli bir yan etkisi vardır: **Bir konuyu yazmaya kalktığınızda, aslında nereleri tam anlamadığınızı acımasızca fark edersiniz.**

Etkili bir teknik yazı üç basit soruya cevap verir:
1. **Bağlam ve Acı:** Hangi gerçek problemle karşılaştık? (Örn: *"Java 25'e geçtikten sonra Virtual Threads altında beklediğimiz bellek düşüşünü neden göremedik?"*)
2. **Kanıt ve Deney:** Hangi ölçümü yaptık? (Gerçek JFR profili, SQL `EXPLAIN ANALYZE` çıktısı veya OpenTelemetry grafiği — AI'ın uyduramayacağı tek şey **gerçek deney verisidir**.)
3. **Çıkarım ve Sınırlar:** Çözüm ne zaman işe yarar, ne zaman **kullanılmamalıdır**?

> **Mühendis Notu:** Yazarken AI'dan taslak düzenleme veya imla kontrolü desteği alabilirsiniz; ama **deneyimi, karar gerekçesini ve ses tonunuzu asla AI'a devretmeyin**. Okuyucu 2027'de "LLM kokan" jenerik bir paragrafı 3 saniyede tanır ve sekmeyi kapatır.

## Sık Yapılan Hatalar ve Tuzaklar

- **Mükemmeliyetçilik Felci:** "Henüz yeterince uzman değilim, ya biri yanlışımı bulursa?" korkusuyla ilk yazıyı veya ilk PR'ı yıllarca ertelemek. Birinin tekniğinizi düzeltmesi rezil olmak değil, bedava Staff Engineer mentorluğu almaktır.
- **Şirket Sırlarını Sızdırmak:** Kişisel marka inşa ederken çalıştığınız şirketin özel mimarisini, müşteri verisini veya iç kodlarını asla paylaşmayın. Örnekleri her zaman anonimleştirip genel bir domain'e (e-ticaret, kargo, rezervasyon) uyarlayın.
- **Nicelik İçin Nitelikten Ödün Vermek:** Her gün yüzeyselleşmiş paylaşım yapmak yerine, ayda bir tane derin, kanıta dayalı ve referans gösterilecek teknik içerik üretmek kariyerinizde 10 kat daha fazla iz bırakır.
- **Sadece "Büyük" Projelere Bakmak:** Spring Framework'ün çekirdeğine ilk günden PR atmaya çalışmak yerine, kullandığınız orta ölçekli bir kütüphanede (`Testcontainers`, `Resilience4j`, `Spring AI` topluluk araçları) çözülmeyi bekleyen gerçek bir issue ile başlamak çok daha verimlidir.

## Özet ve Altın Kurallar

- 2027'nin AI içerik enflasyonu içinde **gerçek üretim kanıtı taşıyan** teknik yazılar ve yüksek sinyalli OSS katkıları her zamankinden daha kıymetlidir.
- Kişisel marka bir şov değil, **ürettiğiniz teknik değerin herkese açık kanıtıdır (proof of work)**.
- Açık kaynağa en temiz giriş yolu dev özellikler yazmak değil; **minimal hata üreteci (MRE), dokümantasyon örneği veya küçük bir Spring Boot Auto-Configuration starter'ı** sunmaktır.
- Yazmak sadece dışarıya görünürlük sağlamaz; kendi mimari düşüncenizi test eden en keskin araçtır.

## Pratik Görev

Bu hafta sonuna kadar "sıfırdan görünür kanıt" üretmek için şu iki adımdan birini tamamlayın:

1. **Teknik Yazı Yolu:** Son 3 ayda işinizde çözdüğünüz en sinir bozucu teknik sorunu seçin. Şirket bilgilerini tamamen temizleyip 600–900 kelimelik *"Problem → Yanlış Varsayımımız → Gerçek Kanıt → Çözüm ve Öğrendiklerimiz"* formatında bir yazı taslağı çıkarın ve kendi blogunuzda veya GitHub üzerinde yayınlayın.
2. **Açık Kaynak Yolu:** Projelerinizde sıkça kopyala-yapıştır yaptığınız küçük bir yardımcı yapıyı (örneğin bir `ObservationFilter`, özel bir `RestClient` interceptor'ı veya `ProblemDetail` hata işleyicisi) yukarıdaki `@AutoConfiguration` şablonuyla bağımsız bir GitHub reposuna dönüştürün, içine bir `ApplicationContextRunner` testi ve temiz bir `README.md` ekleyin.

Bir sonraki derste, tüm bu kariyer hırsı, mülakatlar ve yan projeler arasında motoru yakmadan nasıl ilerleyeceğimizi — yani tükenmişlikten (burnout) korunmayı ve sürdürülebilir çalışma temposunu — konuşacağız.

# Bölüm 28 — Ders 1: Senior'dan Staff ve Principal Mühendisliğe Geçiş

Her şirkette o efsanevi Senior mühendis vardır: Sprint başına kırk ticket kapatır, Java 25'in en taze pattern matching özellikleriyle jilet gibi kod yazar, gece 03:00'te patlayan prod veritabanını tek başına ayağa kaldırır. Sonra terfi dönemi gelir ve Staff Engineer unvanını, kendisinden neredeyse yarı yarıya daha az satır kod yazan başka bir mühendis alır. Kahve makinesinin başında o meşhur soru yankılanır: *"İyi de ben ondan daha hızlı kod yazıyorum, neden o terfi etti?"*

Cevap acı ama özgürleştirici: **Staff mühendislik, "Senior++" değildir.** Bu bir hız artışı değil, bir faz değişimidir. Suyun 99 dereceden 100 dereceye geçip buhara dönüşmesi gibi, oyun kuralları tamamen değişir. Üstelik 2027 dünyasında, Agentic Coding araçları standart bir Spring Boot CRUD servisini, Testcontainers entegrasyon testleriyle birlikte üç dakikada ayağa kaldırabilirken, "en hızlı kod yazan kişi" olmak artık stratejik bir hendek değil. Senior seviyesinde değerin *kendi çıktılarınla* ölçülürken, Staff ve Principal seviyelerinde değerin *tüm organizasyonun çıktısını kaçla çarptığınla* ölçülür.

## Oyun Değişti: Senior, Staff ve Principal Arasındaki Gerçek Fark

Senior mühendis bir takımın motorudur; belirsiz bir özelliği alır, temiz tasarlar, prod'a çıkarır ve bakımını üstlenir. Staff mühendis ise birden fazla takımın kesişimindeki yapısal sorunları görür, darboğazları ortadan kaldırır ve mühendislik yönünü çizer. Principal (veya Distinguished) mühendis ise şirketin 1–3 yıllık teknik kaderini, iş stratejisiyle hizalar; bazen tek bir doğru mimari kararla şirkete milyonlarca dolarlık bulut faturası veya bir yıllık mühendislik emeği kazandırır.

Aşağıdaki tablo, bu üç seviyenin 2027 gerçeklerindeki net ayrımını özetler:

| Boyut | Senior Engineer | Staff Engineer | Principal Engineer |
| :--- | :--- | :--- | :--- |
| **Etki Kapsamı** | Tek takım / 1–2 servis | 2–5 takım / Bir iş alanı (Domain) | Tüm mühendislik organizasyonu |
| **Zaman Ufku** | Haftalar – 1 çeyrek | 2 çeyrek – 1 yıl | 1 – 3 yıl |
| **Belirsizlik** | Problemi netleştirilmiş işleri çözer | Belirsiz belirtilerden doğru problemi tanımlar | Şirketin henüz fark etmediği risk/fırsatları bulur |
| **Temel Kaldıraç** | Yüksek kaliteli bireysel teslimat | Altın yollar (Paved Roads), RFC'ler, mentorluk | Teknik strateji, mimari standartlar, kritik kararlar |
| **2027 Agentic Rolü** | AI ajanlarıyla hızlı özellik geliştirme | Ajanların uyması gereken guardrail ve standartları kurma | EU AI Act, Spring AI/MCP yönetişimi ve FinOps politikası |

Staff seviyesine geçerken tek bir kalıp da yoktur. Sektörde sıkça görülen dört ana arketip vardır: birden fazla takımı hizalayan **Tech Lead**, kritik alanların uzun vadeli evrimini yöneten **Architect**, organizasyonun en karmaşık yangınlarını kalıcı olarak söndüren **Solver** ve VP/CTO seviyesindeki liderlerin teknik uzantısı gibi çalışan **Right Hand**. Hangisi olursan ol, ortak payda aynıdır: Yerel optimizasyonu bırakıp sistem geneline bakmak.

> **Altın Kural:** Senior mühendis *"Bu işi en iyi nasıl yaparım?"* diye sorar. Staff mühendis *"Bu işi en iyi kimin yapmasını sağlamalıyım ve bunu yaparken bir daha aynı tuzağa düşmemeleri için sistemi nasıl kurmalıyım?"* diye sorar.

## Kaldıraç (Leverage) Mühendisliği: Kahramanlıktan Çarpan Etkisine

Kariyerinin başında kahramanlık ödüllendirilir. Cuma akşamı 19:00'da bellek sızıntısını bulup günü kurtarmak harika hissettirir. Ama Staff seviyesinde her hafta aynı yangını söndürüyorsan, ortada bir başarı değil, çözülmemiş bir sistem tasarımı sorunu vardır.

Bunu görselleştirelim:

```text
[Senior Yaklaşımı — Doğrusal Etki]
  Mühendis ──▶ Servis A'da timeout ekler   (+1 etki)
  Mühendis ──▶ Servis B'de log düzeltir    (+1 etki)
  Mühendis ──▶ PR'larda tek tek uyarır     (Darboğaz!)

[Staff / Principal Yaklaşımı — Çarpan Etkisi]
  Staff Müh. ──▶ "Altın Yol" (Spring Boot Starter + Mimari Testler)
                      │
        ┌─────────────┼─────────────┬─────────────┐
        ▼             ▼             ▼             ▼
    Takım A       Takım B       Takım C       AI Ajanları
  (Otomatik     (Otomatik     (Otomatik     (CI'da kural
   FinOps &      Resilience)   Modül Sınırı)  ihlali engeli)
   OTel)
```

Peki bir Staff mühendis "kaldıraçlı kod" yazdığında bu neye benzer? Somut bir 2027 senaryosu düşünelim: Şirketinde 25 ayrı Spring Boot 4.0 mikroservisi (veya Spring Modulith tabanlı modüler monoliti) var. FinOps ekibi her ay *"Hangi domain ne kadar CPU ve LLM token harcıyor bilmiyoruz!"* diye çığlık atıyor; takımlar da OpenTelemetry etiketlerini unutuyor.

Senior bir refleksle 25 repoya tek tek PR açmak yerine, Staff mühendis şirket içi bir **Platform Auto-Configuration** (Altın Yol) yazar. Takımlar sadece tek bir bağımlılık ekler ve doğru davranış varsayılan hale gelir:

```java
package com.acme.platform.observability;

import io.micrometer.core.instrument.Meter;
import io.micrometer.core.instrument.Tag;
import io.micrometer.core.instrument.config.MeterFilter;
import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;

import java.util.List;

@AutoConfiguration
@EnableConfigurationProperties(FinOpsGovernanceProperties.class)
public class FinOpsObservabilityAutoConfiguration {

    @Bean
    MeterFilter mandatoryFinOpsTagsFilter(FinOpsGovernanceProperties props) {
        props.validate(); // Eksik maliyet merkezi varsa uygulama fail-fast kapanır
        List<Tag> commonTags = List.of(
            Tag.of("domain", props.domain()),
            Tag.of("cost_center", props.costCenter()),
            Tag.of("tier", props.tier().name())
        );
        return new MeterFilter() {
            @Override
            public Meter.Id map(Meter.Id id) {
                return id.withTags(commonTags);
            }
        };
    }
}

@ConfigurationProperties(prefix = "acme.governance")
record FinOpsGovernanceProperties(
    String domain,
    String costCenter,
    ServiceTier tier
) {
    enum ServiceTier { CRITICAL, STANDARD, EXPERIMENTAL }

    void validate() {
        if (domain == null || domain.isBlank() || costCenter == null || costCenter.isBlank()) {
            throw new IllegalStateException(
                "FinOps kural ihlali: 'acme.governance.domain' ve 'cost-center' zorunludur!"
            );
        }
    }
}
```

Buradaki inceliğe dikkat et: Kimseye Slack'ten *"Arkadaşlar lütfen etiket ekleyin"* diye yalvarmıyorsun. Kurumsal standardı **fail-fast** çalışan bir Spring Boot Auto-Configuration paketine dönüştürüyorsun. Hem insanlar hem de kod üreten AI ajanları, bu kurala uymadan servisi ayağa bile kaldıramıyor.

Aynı kaldıraç mantığı mimari sınırlar için de geçerlidir. Principal veya Staff mühendis, dokümantasyon wikisinde tozlanan "Modüller birbirinin iç paketine erişmesin" kuralını, **Spring Modulith** ile CI hattında çalışan yaşayan bir teste çevirir:

```java
package com.acme.commerce;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;

class ArchitectureGuardrailsTest {

    private final ApplicationModules modules = ApplicationModules.of(CommerceApplication.class);

    @Test
    void shouldRespectDomainBoundariesAndPreventCycles() {
        // Döngüsel bağımlılıkları ve iç paket ihlallerini build aşamasında yakalar
        modules.verify();
    }
}
```

İşte Staff+ seviyesi kod budur: Daha karmaşık algoritmalar yazmak değil, **doğru işi yapmayı kolay, yanlış işi yapmayı imkânsız kılan sistemler** inşa etmek.

## Belirsizlikle Dans: Doğru Problemi Seçmek

Staff ve Principal seviyesindeki en büyük kırılma, eline gelen işin şeklidir. Artık kimse sana *"Sipariş servisine Resilience4j circuit breaker ekle"* demez. Bunun yerine VP Engineering kapını çalar ve şöyle der: *"Ödeme dönüşüm oranımız son iki ayda %4 düştü, bulut faturamız %35 arttı ve üç takım birbirini suçluyor. Bir bakar mısın?"*

Bu noktada üç kritik kas devreye girer:

1. **Problem Çerçeveleme (Problem Framing):** Belirtileri (yavaşlık, fatura) kök nedenlerden ayırmak. Bazen çözüm yeni bir teknoloji değil, iki takımın aynı veriyi iki kez işlemesini durdurmaktır.
2. **Yazılı İletişim (RFC ve ADR):** Kafandaki harika mimari, sadece senin kafandaysa değeri sıfırdır. Kısa, net, alternatifleri (trade-off'larıyla birlikte) ve *yapmama maliyetini* açıkça yazan RFC'ler (Request for Comments) hazırlamak, Staff mühendisin süper gücüdür.
3. **Stratejik "Hayır" Diyebilmek:** Principal mühendis, şirketi gereksiz karmaşıklıktan koruyan sigortadır. Her yeni hype çıktığında (örneğin basit bir kural motoruyla çözülecek iş için üç tane LLM ajanı ve vektör veritabanı kurmak istendiğinde) *"Buna gerçekten ihtiyacımız var mı?"* sorusunu veriyle sorabilmektir.

> **Mühendis Notu:** Staff+ seviyede en değerli çıktın bazen hiç yazılmamış koddur. Yanlış bir mikroservis parçalanmasını tasarım aşamasında durdurmak, o servisi kusursuz şekilde Java 25 Virtual Threads ile yazmaktan on kat daha değerlidir.

## Sık Yapılan Hatalar ve Tuzaklar

Senior'dan Staff'a geçerken parlak mühendislerin bile düştüğü dört klasik tuzak vardır:

- **Fildişi Kule Mimarı (Ivory Tower Architect):** Aylarca tek satır kod yazmadan, prod loglarına bakmadan sadece kutu-ok diyagramları çizmek. Gerçeklikten koptuğun gün, takımların sana olan güveni biter. Ellerin ara sıra çamura —en azından kritik prototiplere, zorlu bug'lara ve kod incelemelerine— değmelidir.
- **Süper Senior Sendromu:** Staff unvanını alıp hâlâ her kritik özelliği tek başına yazmaya çalışmak. Bu sadece kendi tükenmişliğini hızlandırır ve takımındaki Senior'ların büyüme alanını elinden alır.
- **Görünmez Tutkal İşi (Unrecognized Glue Work):** Stratejik teknik yön çizmek yerine sürekli toplantı notu tutmak, başkalarının yarım bıraktığı küçük işleri toplamak ve operasyonel sekreterya üstlenmek. Takımı bir arada tutan işler kıymetlidir ama teknik vizyonun yerini alırsa kariyerini dondurur.
- **CV Odaklı Mühendislik (Resume-Driven Development):** Şirketin gerçek derdi PostgreSQL indeksleme ve bağlantı havuzu optimizasyonuyken, sırf havalı diye tüm sistemi dağıtık olay akışına geçirmeye çalışmak. Principal mühendis teknolojiyi değil, iş sonucunu optimize eder.

## Özet ve Altın Kurallar

- **Faz değişimini kabul et:** Staff+ mühendislik daha hızlı kod yazmak değil; doğru problemi seçmek, belirsizliği gidermek ve tüm organizasyonun kaldıraç noktasını bulmaktır.
- **Standartları koda dök:** Wiki sayfaları unutulur; Spring Boot Auto-Configuration, ArchUnit ve Spring Modulith testleri gibi otomatik guardrail'ler her commit'te çalışır.
- **Ellerini prod'dan koparma:** Strateji çizerken teknik gerçekliğe bağlı kal; kod tabanının acılarını bizzat hissetmeyen mimari, kâğıt üstünde kalır.
- **Başkalarını parlat:** Gerçek Staff liderliği, odadaki en zeki kişi gibi görünmek değil; odadaki herkesin daha iyi kararlar almasını sağlamaktır.
- **Yazarak ölçeklen:** İyi yazılmış bir RFC veya ADR, sen tatildeyken bile beş takımın doğru yönde ilerlemesini sağlar.

## Pratik Görev

Bu hafta kendi takımında (veya komşu takımlarda) son üç ayda **en az üç kez tekrarlanan** bir teknik sürtünme noktası belirle (örneğin: tutarsız OpenTelemetry/Micrometer metrik etiketleri, eksik Resilience4j timeout politikaları, yanlış modül bağımlılıkları veya standart dışı hata yanıtları).

1. **1 Sayfalık Mini-RFC Yaz:** Problemin maliyetini (harcanan saat veya prod riski), önerdiğin çözümü, reddettiğin en az bir alternatifi ve başarı metriğini 300 kelimeyi geçmeden dokümante et.
2. **Kaldıraçlı Kodu Üret:** Bu kuralı insan hafızasına bırakmak yerine, ya tüm servislerin kullanabileceği küçük bir Spring Boot `@AutoConfiguration` sınıfı ya da CI'da çalışan bir Spring Modulith / ArchUnit mimari testi olarak implemente et ve ekibinle paylaş.

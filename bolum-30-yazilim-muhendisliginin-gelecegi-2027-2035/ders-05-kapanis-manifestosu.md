# Bölüm 30 — Ders 5: Kapanış Manifestosu: Kendi Mühendislik Pusulanı Çizmek

Otuz bölüm boyunca birlikte uzun bir yol yürüdük. Java'nın belleğinden dağıtık sistemlerin inceliklerine, PostgreSQL indekslerinden Kubernetes kümelerine, OpenTelemetry izlerinden Spring AI'ın olasılıksal dünyasına kadar modern yazılım mühendisliğinin neredeyse her köşesine dokunduk. Eğer buraya kadar geldiysen, önce kendine iyi bir kahve ısmarla — bunu fazlasıyla hak ettin.

Şimdi sana belki de bu kitaptaki en dürüst gerçeği söyleyeyim: **Bu kitaptaki araçların bir kısmı 5 yıl içinde değişecek.** Yeni bir Spring Boot majör sürümü çıkacak, bugün harika bulduğumuz yapay zekâ modelleri yarın antika sayılacak, yeni protokoller ve yeni regülasyonlar gelecek. Hızla değişen bir arazide elindeki harita altı ayda eskir. Seni 2027'den 2035'e ve ötesine güvenle taşıyacak şey bir harita değil, **kendi mühendislik pusulandır**.

## Mühendislik Pusulasının 4 Ana Yönü

Bir mimari kararda, bir kod incelemesinde (code review) veya bir kariyer kavşağında tıkandığında, yönünü kaybetmemek için dört ana eksene bak:

```text
                        KUZEY: ÜRÜN VE İNSAN DEĞERİ
                   "Bu kod hangi gerçek problemi çözüyor?"
                                     ▲
                                     │
                                     │
  BATI: TAKIM VE ÇARPAN ETKİSİ ◄─────┼─────► DOĞU: TEKNİK ZANAATKÂRLIK
  "Ekibimi daha iyi yapıyor muyum?"  │       "Basit, testli ve dayanıklı mı?"
                                     │
                                     ▼
                    GÜNEY: GÜVENLİK, ETİK VE SÜRDÜRÜLEBİLİRLİK
              "Veri güvende mi, maliyet kontrollü mü, yasal mı?"
```

- **Kuzey (Ürün ve İnsan Değeri):** Dünyanın en zarif mikroservis mimarisi, kimsenin kullanmadığı bir ürünü kurtaramaz. Kod bir amaç değil, gerçek insanların hayatını kolaylaştıran bir araçtır.
- **Doğu (Teknik Zanaatkârlık):** Ders 1'deki Deterministik Sandviç, Ders 2'deki kapalı döngü gözlemlenebilirlik ve Ders 4'teki 10 zamansız kural burada yaşar. Sadelik, tip güvenliği ve ölçülebilir kalite pazarlık konusu değildir.
- **Güney (Güvenlik, Etik ve Sürdürülebilirlik):** Ders 3'teki Post-Kuantum Kriptografi hazırlığı, kullanıcı mahremiyeti (KVKK, EU AI Act) ve FinOps maliyet bilinci birer "sonra bakarız" maddesi değil, mühendislik onurudur.
- **Batı (Takım ve Çarpan Etkisi):** Tek başına geceleri binlerce satır kod yazan "yalnız kurt" dönemi bitti. 2027'nin en değerli mühendisi; net dokümantasyon, nazik ama keskin kod incelemeleri ve iyi platform araçlarıyla tüm ekibini hızlandıran **çarpan (force multiplier)** kişidir.

> **Altın Kural:** 2027'de kod satırı üretmek yapay zekâ ajanlarıyla neredeyse bedava hale geldi. Ama *doğru problemi seçmek*, *sistemin sınırlarını çizmek* ve *üretimdeki sonuçların sorumluluğunu almak* her zamankinden daha nadir ve daha değerlidir.

## Posterdeki İlkelerden Çalıştırılabilir Mimariye (Fitness Functions)

Birçok ekip harika mühendislik manifestoları yazar, Confluence veya Notion'a asar ve altı ay sonra o sayfayı bir daha kimse açmaz. İyi niyetler zamanla çürür; **çalıştırılabilir testler ise çürümez.**

Kendi mühendislik pusulanı, her build'de hem insan geliştiricileri hem de Agentic Coding araçlarını hizaya sokan **Mimari Uygunluk Fonksiyonlarına (Architectural Fitness Functions)** dönüştür. İşte Spring Modulith ve ArchUnit kullanarak, Ders 1'deki hibrit sınırı ve Ders 4'teki modülerlik kuralını doğrudan CI/CD kapısına kilitleyen somut bir Java 25 testi:

```java
package com.bible.compass;

import com.tngtech.archunit.core.domain.JavaClasses;
import com.tngtech.archunit.core.importer.ClassFileImporter;
import com.tngtech.archunit.core.importer.ImportOption;
import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;

class ArchitectureCompassTest {

    private final JavaClasses productionClasses = new ClassFileImporter()
            .withImportOption(ImportOption.Predefined.DO_NOT_INCLUDE_TESTS)
            .importPackages("com.bible");

    @Test
    void modulerSinirlarVeDongusuzBagimlilikKorunmalidir() {
        // Spring Modulith: Modüller arası döngüsel bağımlılık ve kapsülleme ihlali build'i kırar
        ApplicationModules.of(Application.class).verify();
    }

    @Test
    void olasiliksalAiKatmaniDogrudanOdemeDefterineErisemez() {
        // Ders 1'in Altın Kuralı artık sadece bir söz değil, çalışan bir CI/CD kuralı!
        noClasses()
                .that().resideInAPackage("..ai..")
                .should().dependOnClassesThat().resideInAPackage("..payment.ledger..")
                .because("Olasılıksal AI katmanı, deterministik politika motorunu atlayıp deftere yazamaz.")
                .check(productionClasses);
    }

    @Test
    void domainKatmaniFrameworkBagimliligindanTemizKalmalidir() {
        // Ders 3 & 4: Teknoloji değişir, iş mantığı yaşar
        noClasses()
                .that().resideInAPackage("..domain..")
                .should().dependOnClassesThat().resideInAnyPackage("org.springframework.web..")
                .because("Domain kuralları HTTP veya sunum katmanından bağımsız olmalıdır.")
                .check(productionClasses);
    }
}
```

Bakın ne oldu? Pusulanız artık sadece slaytlarınızda duran güzel cümleler değil; her `mvn test` komutunda sisteminizin mimari bütünlüğünü savunan sadık bir nöbetçi haline geldi.

> **Mühendis Notu:** İster kıdemli bir takım arkadaşın ister otonom bir kodlama ajanı PR açsın; mimari pusulanı çalıştırılabilir uygunluk testleriyle koruduğun sürece, kod tabanının yıllar içinde sessizce spagettiye dönüşmesini (architectural drift) önlersin.

## 2027 ve Ötesinde "Sentezci Mühendis" Olmak

Eskiden tek bir dilin tüm detaylarını ezberlemek seni kıdemli yapardı. Sonra "T-şekilli" mühendis modeli geldi. 2027–2035 döneminin parlayan profili ise **Sentezci Mühendis (Synthesizer Engineer)** profilidir:

- Bir çekirdek disiplinde (örneğin JVM, Spring ekosistemi ve veri yoğun dağıtık sistemler) jilet gibi derindir.
- Yapay zekâ ajanlarını, MCP sunucularını ve AIOps akışlarını bir orkestra şefi gibi yönetir; ama üretilen her satırın ve her kararın hesabını verecek kadar temellere hâkimdir.
- Teknik kararları boşlukta değil; ürün stratejisi, bulut faturası (FinOps) ve yasal sorumluluk (veri gizliliği, güvenlik) bağlamında sentezler.

## Gerçek Hayatta Ne Zaman Patlar?

Mühendislik yolculuğunda pusulanın en sık şaştığı dört tuzak vardır:

- **Araç Fetişizmi:** Yeni çıkan her kütüphaneyi ve AI modelini üretim koduna sokup, asıl çözülmesi gereken kullanıcı problemini unutmak.
- **Kahramanlık Sendromu (Hero Culture):** Gece yarısı yangın söndürmekten gizli bir tatmin duyup kök nedeni çözmemek. En iyi mühendis, en çok yangın söndüren değil; yangın çıkmasına izin vermeyen ve ekibini huzurla uyutan mühendistir.
- **Etik Körlük:** *"Ben sadece istenen API'yi yazdım, kullanıcı verisiyle ne yaptıkları beni ilgilendirmez"* demek. Yazılım artık bankaları, hastaneleri, ulaşımı ve insan hayatını doğrudan yönetiyor; yazdığın her satırın ahlaki bir ağırlığı var.
- **Bilgi Obezitesi (FOMO):** Her gün çıkan 50 yeni teknoloji haberini takip etmeye çalışıp tükenmek. Neyi öğreneceğini seçmek kadar, **neyi bilinçli olarak görmezden geleceğini** seçmek de bir ustalık belirtisidir.

## Özet ve Altın Kurallar (Kapanış Manifestosu)

Bu kitabı kapatırken cebinde şu beş ilkeyle ayrılmanı istiyoruz:

1. **Önce problemi anla, sonra kodu yaz:** Yanlış problemi mükemmel bir mimariyle çözmek, sadece çok hızlı yanlış yere gitmektir.
2. **Sadelik için savaş:** Karmaşıklık kendiliğinden büyür; sadelik ise her gün bilinçli olarak koruman gereken bir bahçedir.
3. **Deterministik temeller kur, olasılıksal zekâyı akıllıca kullan:** Yapay zekâyı süper gücün yap, ama kontrolü ve sorumluluğu asla bırakma.
4. **Sistemi ölç, güvenliği ve etiği başa koy:** Gözlemlenebilirlik, mahremiyet ve güvenlik sonradan eklenen yamalar değil, mimarinin taşıyıcı kolonlarıdır.
5. **İnsan kal:** En ileri otonom sistemlerin ortasında bile yazılım mühendisliği özünde insanlar için, insanlarla birlikte yapılan yaratıcı bir zanaattır.

## Pratik Görev

Kitabı kapatmadan hemen önce kendine 30 dakika ayır ve bu iki somut adımı tamamla:
1. **Kendi 1 Sayfalık Mühendislik Pusulanı Yaz:** Yukarıdaki 4 yön (Ürün, Zanaatkârlık, Güvenlik/Etik, Takım) için kendi 2'şer kişisel kuralını belirle. Altına önümüzdeki 12 ayda **"Derinleşeceğim 3 Konu"** ve **"Bilinçli Olarak Görmezden Geleceğim 3 Hype"** listesini ekle.
2. **İlk Mimari Nöbetçini Dik:** Çalıştığın Spring Boot projesine (veya kişisel şablon repo'na) yukarıdaki `ArchitectureCompassTest` örneğine benzer en az iki mimari kural (modül sınırı ve katman izolasyonu) ekleyip CI/CD hattında çalıştır.

Pusulan elinde, temellerin sağlam. Şimdi git ve geleceğin sistemlerini — hem zekice hem sorumlulukla — inşa et. Yolun açık olsun!

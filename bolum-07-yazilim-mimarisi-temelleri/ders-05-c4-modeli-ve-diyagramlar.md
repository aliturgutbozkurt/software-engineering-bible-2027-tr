# Bölüm 7 — Ders 5: C4 Modeli ve Etkili Mimari Diyagram Çizme Sanatı

Bir mimari tasarım toplantısındasınız. Ekrana devasa bir diyagram yansıtılıyor: Sol üstte "Müşteri" ikonu, hemen yanında "AWS ALB", onun altında "`OrderServiceImpl.java`", sağ köşede "PostgreSQL `orders` tablosu" ve hepsini birbirine bağlayan 34 adet etiketsiz, çift yönlü ok. Renkler tamamen çizen kişinin o günkü ruh hâline göre seçilmiş. On beş dakika sonra odadaki herkes başını sallıyor ama kimse sistemin gerçekte nasıl çalıştığını anlamamış.

Bu klasik "kutu-ve-ok çorbası" hastalığının ilacı, Simon Brown'ın geliştirdiği **C4 Modeli**dir. C4, yazılım mimarisini tıpkı **Google Maps** gibi düşünür: Ülke haritasına bakarken sokak isimlerini görmezsiniz; mahalle haritasına zoom yaptığınızda ise kıtalar kaybolur. Her izleyiciye, tam o an ihtiyaç duyduğu yakınlaştırma (zoom) seviyesini verirsiniz.

## C4 Modeli: Yazılım Mimarisi İçin Google Maps

C4 ismi, mimariyi yukarıdan aşağıya tanımlayan dört soyutlama seviyesinin baş harflerinden gelir: **Context, Containers, Components, Code**.

| Seviye | Adı | Hedef Kitle | Ne Gösterir? | Güncelleme Sıklığı |
| :--- | :--- | :--- | :--- | :--- |
| **Seviye 1** | **System Context** | Herkes (CTO, PO, İş Birimi, Mühendis) | Sistemin büyük resmi: Kullanıcılar ve dış sistemler | Çok nadir (yılda 1–2) |
| **Seviye 2** | **Container** | Teknik ekipler, Platform/DevOps | Bağımsız çalışan her birim (API, SPA, DB, Cache, Queue) | Orta (yeni servis/DB eklenince) |
| **Seviye 3** | **Component** | Yazılım mühendisleri | Tek bir Container içindeki ana modüller / bileşenler | Sık (koddan otomatik üretilmeli!) |
| **Seviye 4** | **Code** | Geliştiriciler (sadece kritik yerlerde) | Sınıflar, arayüzler, UML detayları | **Asla elle çizilmez** (IDE üretir) |

> **Altın Kural:** C4'teki **Container** kelimesi "Docker konteyneri" demek değildir! Kendi başına çalışan veya veri saklayan her ayrı birim bir Container'dır: Spring Boot uygulamanız, React/Next.js önyüzünüz, PostgreSQL veritabanınız ve Redis önbelleğiniz birer Container'dır.

Örneğin Ders 2'de tasarladığımız Modüler Monolit e-ticaret sisteminin **Seviye 2 (Container)** diyagramı şu kadar net ve okunaklı olmalıdır:

```text
                        ┌──────────────────────┐
                        │       Müşteri        │
                        │      [Person]        │
                        └──────────┬───────────┘
                                   │ HTTPS / Passkeys (OAuth 2.1)
                                   ▼
 ┌─────────────────────────────────────────────────────────────────────────┐
 │                    E-Ticaret Platformu [System]                         │
 │                                                                         │
 │   ┌─────────────────────────┐          ┌────────────────────────────┐   │
 │   │    Web Uygulaması       │          │   Shop API (Modüler Monolit│   │
 │   │   [Container: Next.js]  │──HTTPS──▶│ [Container: Java 25,       │   │
 │   │  Müşteri vitrini ve     │  /JSON   │  Spring Boot 4.0, Virtual  │   │
 │   │  sepet arayüzü          │          │  Threads]                  │   │
 │   └─────────────────────────┘          └───────┬────────────┬───────┘   │
 │                                                │            │           │
 │                                     JDBC / SQL │            │           │
 │                                                ▼            │           │
 │                                      ┌───────────────────┐  │           │
 │                                      │ Ana Veritabanı    │  │           │
 │                                      │ [Container:       │  │           │
 │                                      │  PostgreSQL 17 +  │  │           │
 │                                      │  pgvector]        │  │           │
 │                                      └───────────────────┘  │           │
 └─────────────────────────────────────────────────────────────┼───────────┘
                                                               │ HTTPS / REST
                                                               ▼
                                                 ┌─────────────────────────┐
                                                 │    Ödeme Sağlayıcısı    │
                                                 │   [External System]     │
                                                 │  Kart tahsilatı ve iade │
                                                 └─────────────────────────┘
```

## Diagrams as Code: Structurizr DSL ve Spring Modulith ile Canlı Diyagramlar

Güzel bir çizim aracında (Draw.io, Miro, Lucidchart) sürükle-bırak ile çizilip Confluence'a PNG olarak yapıştırılan her diyagramın ömrü ortalama **üç haftadır**. Kod değişir, PNG eskide kalır ve yalan söyleyen bir diyagram, hiç diyagram olmamasından daha tehlikelidir.

2027'nin modern yaklaşımı **Diagrams as Code (Kod Olarak Diyagramlar)** ilkesidir. Seviye 1 ve Seviye 2 diyagramlarını **Structurizr DSL** (veya Mermaid) ile metin olarak yazıp Git reposunda, Ders 4'te oluşturduğunuz `docs/adr/` dosyalarının hemen yanında saklarsınız:

```text
// docs/architecture/workspace.dsl (Structurizr DSL — Git'te PR ile incelenir!)
workspace "Shop Platform" "C4 Mimari Modeli" {

    model {
        customer = person "Müşteri" "Online alışveriş yapan son kullanıcı."
        paymentGateway = softwareSystem "Ödeme Sağlayıcısı" "Harici kart tahsilat sistemi." "External"

        shopSystem = softwareSystem "E-Ticaret Platformu" "Sipariş, stok ve bildirim yönetimi." {
            webApp = container "Web Uygulaması" "Vitrin ve sepet ekranları." "Next.js / TypeScript"
            api = container "Shop API" "İş mantığı ve modüler monolit çekirdeği." "Java 25, Spring Boot 4.0"
            db = container "Veritabanı" "Siparişler, Outbox olayları ve embedding'ler." "PostgreSQL 17 + pgvector"
        }

        customer -> webApp "Ürünleri gezer ve sipariş verir" "HTTPS"
        webApp -> api "API çağrıları yapar" "HTTPS / JSON"
        api -> db "Okur ve yazar" "JDBC / SQL"
        api -> paymentGateway "Ödeme tahsil eder" "HTTPS / RestClient"
    }

    views {
        systemContext shopSystem "SystemContext" { include * autoLayout }
        container shopSystem "Containers" { include * autoLayout }
    }
}
```

Peki **Seviye 3 (Component)** diyagramlarını kim güncel tutacak? Hiç kimse — çünkü **Spring Modulith** onları her build'de doğrudan canlı Spring Boot kodunuzdan C4 formatında otomatik üretir!

```java
package com.bible.shop;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;
import org.springframework.modulith.docs.Documenter;
import org.springframework.modulith.docs.Documenter.DiagramOptions;

class ArchitectureDocumentationTest {

    @Test
    void generateLiveC4ComponentDiagrams() {
        var modules = ApplicationModules.of(ShopApplication.class);

        var diagramOptions = DiagramOptions.defaults()
                .withStyle(DiagramOptions.DiagramStyle.C4);

        // target/spring-modulith-docs altında her modül ve aralarındaki olaylar için
        // kodla %100 senkron C4 PlantUML bileşen diyagramları üretir!
        new Documenter(modules)
                .writeModulesAsPlantUml(diagramOptions)
                .writeIndividualModulesAsPlantUml(diagramOptions);
    }
}
```

> **Mühendis Notu:** Metin tabanlı diyagramların (`workspace.dsl`, PlantUML, Mermaid) 2027'deki en büyük avantajlarından biri de **Agentic Coding** uyumluluğudur. Bir AI ajanı PNG dosyasının içindeki mimari ilişkiyi güvenilir biçimde işleyemez; ama Git reposundaki `workspace.dsl` dosyasını ve Spring Modulith çıktılarını okuyarak sistemin tüm topolojisini saniyeler içinde anlar.

## Etkili Diyagram Çizmenin 5 Altın Tasarım Kuralı

C4 seviyelerini bilmek harika bir başlangıçtır, ama bir diyagramı gerçekten "bakınca anlaşılan" hâle getiren beş pratik tasarım disiplini daha vardır:

1. **Çıplak Ok Yasaktır:** Her okun üzerinde **ne yaptığı (fiil)** ve **nasıl yaptığı (teknoloji/protokol)** yazmalıdır. *"Sipariş olayı yayınlar [Kafka]"* yararlıdır; sadece bir ok çizmek ise bulmaca yaratır.
2. **Çift Yönlü Ok Kullanmayın:** `A <---> B` yazdığınızda kimin istemci, kimin sunucu olduğu (yani bağımlılık yönü) kaybolur. İsteği başlatandan hedefe doğru tek yönlü ok çizin.
3. **Her Kutu Kendini Anlatsın:** Bir kutunun içinde sadece `"Order"` yazması yetmez. **İsim**, **Teknoloji/Tip** ve **Tek Cümlelik Sorumluluk** mutlaka yer almalıdır.
4. **7 ± 2 Bilişsel Sınırına Uyun:** Tek bir diyagramda 15'ten fazla kutu varsa izleyicinin beyni kapanır. Görünümü odaklayın (örneğin sadece *"Ödeme Akışı"* konteynerleri) veya bir alt seviyeye bölün.
5. **Lejant (Key) ve Renk Tutarlılığı:** Renkler süs değil, bilgidir. Şirket içi sistemler mavi, harici sistemler gri, veritabanları silindir şeklinde olsun ve bunu diyagramın köşesinde bir lejantla açıklayın.

## Sık Yapılan Hatalar ve Tuzaklar

- **Soyutlama Seviyelerini Karıştırmak:** Sistem Bağlamı (Seviye 1) diyagramının içine Redis önbelleğini veya tek bir Java `@Service` sınıfını sokuşturmak. Her seviye kendi sınırında kalmalıdır.
- **Seviye 4 (Code) Diyagramını Elle Çizmek:** Sınıflar her gün değişir. Elle çizilen sınıf diyagramı ertesi gün çöp olur; bırakın onu IDE'niz veya statik analiz aracınız anlık üretsin.
- **Altyapı Detayını Mantıksal Mimariye Boğmak:** Container diyagramına her Load Balancer'ı, NAT Gateway'i ve Kubernetes Pod'unu koymayın; onlar için C4'ün ayrı bir **Deployment Diyagramı** görünümü vardır.
- **Diyagramı Dokümantasyonun Sonuna Atmak:** Diyagramı proje bittikten sonra "formalite" diye çizmek yerine, tasarım aşamasında (ADR yazarken) ekipçe tahtada veya DSL ile çizin; yanlış varsayımları daha tek satır kod yazmadan yakalarsınız.

## Özet ve Altın Kurallar

- **C4 = Ortak Görsel Dil:** Context, Container, Component ve Code seviyeleriyle her paydaşa tam ihtiyacı olan detayı sunun.
- **Diagrams as Code benimseyin:** Structurizr DSL veya Mermaid ile diyagramları Git'te kodla birlikte versiyonlayın ve PR'larda inceleyin.
- **Bileşen diyagramlarını otomasyona bırakın:** Ders 2'de kurduğunuz Spring Modulith `Documenter` ile Seviye 3 C4 diyagramlarını her build'de koddan otomatik üretin.
- **Netlik estetikten üstündür:** Tek yönlü etiketli oklar, tutarlı renkler ve tek cümlelik kutu açıklamalarıyla diyagramınızı sözlü anlatıma ihtiyaç duymadan anlaşılır kılın.

## Pratik Görev

Bölüm 7 boyunca öğrendiğimiz tüm mimari araçları (Hexagonal + Spring Modulith + DDD + ADR + C4) tek bir pratikte birleştirin:

1. Projenizde `docs/architecture/workspace.dsl` dosyasını oluşturun ve sisteminiz için **Seviye 1 (System Context)** ile **Seviye 2 (Container)** görünümlerini Structurizr DSL formatında yazın (her okta fiil + protokol belirtin, çift yönlü ok kullanmayın).
2. Spring Boot projenizde Spring Modulith `Documenter` testini `DiagramStyle.C4` ile yapılandırıp çalıştırın; üretilen **Seviye 3 (Component)** C4 diyagramının modülleriniz arasındaki gerçek bağımlılıkları ve Bounded Context sınırlarını doğru yansıtıp yansıtmadığını inceleyin.

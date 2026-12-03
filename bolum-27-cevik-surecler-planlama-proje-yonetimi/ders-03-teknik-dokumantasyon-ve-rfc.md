# Bölüm 27 — Ders 3: Teknik Dokümantasyon: RFC, Tasarım Dokümanı ve Yaşayan Bilgi Tabanı

Her şirketin karanlık bir köşesinde bir **Confluence Mezarlığı** vardır. Arama çubuğuna *"Ödeme Servisi Mimarisi"* yazarsınız; karşınıza dört yıl önce işten ayrılmış bir kıdemli mühendisin yazdığı, artık var olmayan bir RabbitMQ kuyruğundan bahseden ve altında *"TODO: Güvenlik bölümü eklenecek"* yazan bir sayfa çıkar. Yeni başlayan mühendis o sayfaya güvenip iki gün kaybeder, sonra kıdemli birine sorar ve şu efsane cevabı alır: *"Ha, o sayfa eski ya; doğrusunu Ahmet biliyor, ona Slack'ten yaz."*

İşte bu duruma **kabile bilgisi (tribal knowledge)** denir ve ölçeklenen her mühendislik organizasyonunun sessiz katilidir. Üstelik 2027 yılında iyi dokümantasyonun önemi ikiye katlandı: Artık dokümanlarınızı sadece yeni başlayan mühendisler değil, repolarınızda çalışan **Agentic Coding araçları** ve **MCP (Model Context Protocol)** sunucuları da okuyor. Dokümanınız güncel değilse, yapay zekâ ajanınız da eski mimariye göre yanlış kod üretir.

Ders 2'de belirsizlik konisini daraltmaktan bahsetmiştik. Koda tek satır dokunmadan önce belirsizliği en ucuz yoldan öldürmenin yolu, net yazılmış bir **RFC** veya **Tasarım Dokümanı**dır. Gelin, kimsenin okumadığı 40 sayfalık bürokrasi metinleri yerine, gerçekten yaşayan ve kodla birlikte nefes alan bir dokümantasyon sistemi kuralım.

## RFC, Tasarım Dokümanı ve ADR: Hangisi Ne Zaman Yazılır?

Birçok ekip her teknik metne "Design Doc" deyip geçer. Oysa her birinin hedef kitlesi, uzunluğu ve yaşam döngüsü farklıdır.

- **RFC (Request for Comments):** Birden fazla ekibi veya sistemin temel mimarisini etkileyen bir öneridir. Amaç onay almak değil, **erken aşamada kör noktaları yakalamaktır**. *"Hangi problemi çözüyoruz, neden şimdi, hangi alternatifleri eledik ve hangi sorular hâlâ açık?"* sorularını yanıtlar.
- **Tasarım Dokümanı (Design Doc):** Çözüm yönü netleştikten sonra işin mühendislik planını çıkarır: API sözleşmeleri, PostgreSQL şema değişiklikleri, Resilience4j devre kesici stratejileri, OpenTelemetry metrikleri ve **geri alma (rollback) planı**.
- **ADR (Architecture Decision Record):** Tek bir mimari kararın 1 sayfalık, değiştirilemez (append-only) kaydıdır. *"Neden Kafka yerine PostgreSQL Outbox seçtik?"* sorusuna iki yıl sonra cevap verir. Karar değişirse eski ADR silinmez; durumu `Superseded by ADR-0021` olarak işaretlenir.

| Format | Temel Amaç | İdeal Uzunluk | Yaşam Döngüsü | Ne Zaman Yazılır? |
| :--- | :--- | :--- | :--- | :--- |
| **RFC** | Fikir tartışmak, çapraz ekip hizalaması | 2–5 sayfa | Taslak → İnceleme → Kabul/Ret (Arşiv) | Büyük mimari değişiklikler, yeni platform araçları |
| **Design Doc** | Uygulama planı ve risk analizi | 3–8 sayfa | Canlı geliştirme boyunca referans | 1 haftadan uzun süren her özellik veya servis |
| **ADR** | Kararın "neden"ini kalıcı kılmak | 0,5–1 sayfa | Değiştirilemez (Yeni karar yeni ADR açar) | Kütüphane, veritabanı, protokol veya desen seçimi |
| **Runbook / Playbook** | Olay anında (incident) adım adım müdahale | 1–2 sayfa | Sürekli güncellenir (her incident sonrası) | Her production servisi ve kritik alarm için |

> **Altın Kural:** Dokümantasyonun amacı **"ne yaptığımızı"** değil, **"neden başka türlü değil de böyle yaptığımızı"** kaydetmektir. "Ne" sorusunun cevabı zaten kodun kendisindedir; kodun söyleyemediği tek şey elediğiniz alternatifler ve göze aldığınız ödünleşmelerdir (trade-offs).

## Docs-as-Code ve 2027'de Yaşayan Bilgi Tabanı

Wiki araçlarının çürümesinin temel sebebi **sürtünmedir**: Kod Git'te değişir, doküman başka bir sekmede kalır. Çözüm **Docs-as-Code** yaklaşımıdır. RFC'ler, ADR'ler ve servis README'leri doğrudan kodun yaşadığı Git reposunda (`docs/adr/`, `docs/rfcs/`) Markdown olarak tutulur; tıpkı Java kodu gibi Pull Request ile incelenir ve CI pipeline'ından geçer.

2027'de bu mimari bir adım daha ileri gitti: **Yaşayan Bilgi Tabanı (Living Knowledge Base)**. CI hattı, her `main` birleştirmesinde hem koddan otomatik mimari diyagramları üretir hem de güncel Markdown dokümanlarını bir **PostgreSQL + pgvector** indeksine veya kurumsal bir **MCP sunucusuna** aktarır.

```text
[Git Repo: Kod + docs/adr/*.md]
          │
          ▼  (Her Pull Request & Merge)
[CI Pipeline: Spring Modulith + ADR Lint Testleri]
          ├──► Otomatik C4/PlantUML Diyagramları + OpenAPI Spec
          └──► Vector Index (pgvector) & MCP Knowledge Server
                        │
          ┌─────────────┴─────────────┐
          ▼                           ▼
  [Yeni Mühendis]             [Agentic Coding]
 ("Neden Modulith?"          ("ADR-0014'e uygun yeni
  → 2 saniyede kaynaklı       modül iskeleti oluştur")
    cevap)
```

> **Mühendis Notu:** Bir doküman için en yüksek kalite göstergesi şudur: Production'da bir değişiklik yaptığınızda, eğer doküman güncellenmezse **build kırılıyor mu?** Kırılıyorsa o doküman yaşıyordur; kırılmıyorsa yakında yalan söylemeye başlayacaktır.

## Kendi Kendini Belgeleyen Mimari: Spring Modulith ve ADR Testleri

Dokümantasyonun kodla senkron kalmasını şansa bırakmayalım. Modern Java 25 ve **Spring Boot 3.4+/4.0 + Spring Modulith** ekosistemi bize muazzam bir süper güç veriyor: **Kodun kendisinden mimari dokümantasyon üretmek** ve **mimari kuralları JUnit testi olarak çalıştırmak**.

Aşağıdaki test sınıfı iki kritik işi tek seferde yapar:
1. Modüller arası yasadışı bağımlılıkları (örneğin `billing` modülünün `order` modülünün iç paketine sızmasını) CI'da yakalar.
2. Her build'de güncel C4 bileşen diyagramlarını (`components.puml`) ve her modülün dinlediği/yayınladığı event'leri gösteren **Application Module Canvas** dokümanlarını otomatik üretir.
3. `docs/adr/` klasöründeki ADR dosyalarının zorunlu bölümlere (`## Bağlam`, `## Karar`, `## Sonuçlar`) sahip olduğunu doğrular.

```java
package dev.bible.architecture;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;
import org.springframework.modulith.docs.Documenter;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.stream.Stream;

import static org.assertj.core.api.Assertions.assertThat;

class LivingDocumentationTest {

    private final ApplicationModules modules =
            ApplicationModules.of("dev.bible.platform");

    @Test
    void verifyModuleBoundariesAndGenerateDiagrams() {
        // 1. Mimari sınırları doğrula — ihlal varsa build kırılır
        modules.verify();

        // 2. Kodun gerçek halinden C4 PlantUML diyagramları ve modül kanvası üret
        new Documenter(modules)
                .writeModulesAsPlantUml()
                .writeIndividualModulesAsPlantUml()
                .writeModuleCanvases();
    }

    @Test
    void verifyAllAdrsFollowStandardStructure() throws IOException {
        Path adrDir = Path.of("docs/adr");
        if (!Files.exists(adrDir)) {
            return;
        }

        List<String> requiredSections = List.of(
                "## Durum",
                "## Bağlam",
                "## Karar",
                "## Sonuçlar"
        );

        try (Stream<Path> files = Files.list(adrDir)) {
            List<Path> adrs = files
                    .filter(p -> p.toString().endsWith(".md"))
                    .toList();

            assertThat(adrs).isNotEmpty();

            for (Path adr : adrs) {
                String content = Files.readString(adr);
                for (String section : requiredSections) {
                    assertThat(content)
                            .as("ADR dosyası zorunlu bölümü içermeli: %s -> %s",
                                    adr.getFileName(), section)
                            .contains(section);
                }
            }
        }
    }
}
```

Bu yaklaşımın güzelliğini düşünün: Artık kimse "mimari diyagramı güncellemeyi unuttum" diyemez. Çünkü diyagramı elle çizmiyorsunuz; çalışan Spring Boot uygulamanızın kendisi, her build'de doğru diyagramı üretiyor. Ayrıca `docs/adr/` klasörüne standart dışı, "neden"i eksik bir ADR eklemeye çalışan herkesi CI nazikçe uyarıyor.

## Gerçek Hayatta Ne Zaman Patlar?

Teknik dokümantasyon girişimleri genellikle iyi niyetle başlar ama şu dört tuzakta çöküşe geçer:

1. **Sonradan Yazılan (Rubber-Stamp) RFC:** Kodu üç haftada bitirip, prod'a çıkmadan bir gün önce "prosedür gereği" RFC açmak. Bu bir tartışma belgesi değil, zaman kaybıdır. RFC, koddan **önce** yazılır.
2. **Duvar Gibi Metinler (TL;DR Yokluğu):** İlk paragrafta problemi ve önerilen çözümü özetlemeyen 15 sayfalık bir dokümanı kimse okumaz. Üstte 5 satırlık bir **Özet (Executive Summary)** ve bir **Non-Goals (Neyi Yapmayacağız?)** bölümü mutlaka olmalıdır.
3. **"Neyi Yapmayacağız?" Bölümünü Atlamak:** Bir tasarım dokümanının en değerli kısmı bazen kapsam dışıdır. `Non-Goals` yazmazsanız, inceleme toplantısında herkes kendi hayalindeki özelliği dokümana eklemeye çalışır (scope creep).
4. **Sahipliği Belirsiz Dokümanlar:** Herkesin sorumlu olduğu dokümandan kimse sorumlu değildir. Her servis README'sinin ve Runbook'unun üstünde mutlaka bir `owner: @team-payments` ve `last_verified: 2026-11-15` etiketi bulunmalıdır.

## Özet ve Altın Kurallar

- **Doğru araca doğru format:** Çapraz ekip tartışması için **RFC**, mühendislik planı için **Design Doc**, kalıcı karar hafızası için **ADR** kullanın.
- **"Ne"yi değil, "Neden"i yazın:** Kodun nasıl çalıştığını IDE zaten gösterir; dokümanda bağlamı, elenen alternatifleri ve ödünleşmeleri anlatın.
- **Docs-as-Code uygulayın:** Dokümanlar kodla aynı repoda yaşasın, PR ile incelensin ve Spring Modulith gibi araçlarla mümkün olduğunca koddan otomatik üretilsin.
- **Hem insanlar hem AI ajanları için yazın:** 2027'de temiz, yapılandırılmış bir `docs/adr/` klasörü, ekibinizin ve Agentic Coding araçlarınızın en yüksek kaldıraçlı bilgi kaynağıdır.

## Pratik Görev

Çalıştığınız projede son 3 ayda alınmış önemli bir teknik kararı seçin (örneğin bir veritabanı seçimi, mesaj kuyruğu kararı, önbellek stratejisi veya kimlik doğrulama yöntemi). Projenizin kök dizininde `docs/adr/0001-<karar-adi>.md` dosyasını oluşturun ve şu dört başlığı 1 sayfayı geçmeyecek şekilde doldurun: `## Durum`, `## Bağlam`, `## Karar` (en az 2 elenen alternatifle birlikte) ve `## Sonuçlar` (hem olumlu hem olumsuz etkiler). Ardından yukarıdaki `verifyAllAdrsFollowStandardStructure` JUnit testini projenize ekleyip CI hattınızda çalıştırarak yaşayan bilgi tabanınızın ilk tuğlasını koyun.

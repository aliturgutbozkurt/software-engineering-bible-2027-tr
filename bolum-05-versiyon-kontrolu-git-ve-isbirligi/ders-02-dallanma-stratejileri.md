# Bölüm 5 — Ders 2: Dallanma Stratejileri: Trunk-Based Development vs. GitFlow

Bir yazılım ekibinin olgunluğunu anlamak için mimari diyagramlarına değil, `git branch -r | wc -l` çıktısına bak. Eğer karşına 184 tane sahipsiz branch ve üç haftadır `develop` ile birleşmeyi bekleyen `feature/yeni-odeme-altyapisi-v2-FINAL` çıkıyorsa, o ekipte her Cuma öğleden sonra **Merge Cehennemi (Merge Hell)** ayini yapılıyor demektir.

Ders 1'de gördüğümüz gibi Git'te bir branch oluşturmak yalnızca 41 byte'lık bir dosya yazmaktan ibaret. Bu harika özgürlük, disiplinle birleşmediğinde takımların kendi elleriyle labirent inşa etmesine yol açar. Peki 2027 yılında modern bir backend ekibi dallanma (branching) stratejisini nasıl seçmeli? İki büyük ekolü —**GitFlow** ve **Trunk-Based Development (TBD)**— masaya yatıralım.

---

## GitFlow: Neden Doğdu ve 2027'de Hâlâ Ne Zaman Mantıklı?

GitFlow, 2010 yılında Vincent Driessen tarafından popülerleştirildiğinde dünya farklıydı. Bulut ve günde 20 kez deployment henüz yaygın değildi; ekipler kutulu yazılımlar, kurumsal on-prem sürümler veya iki ayda bir çıkan büyük paketler geliştiriyordu.

GitFlow bu dünya için beş farklı branch tipi tanımlar: `main` (production), `develop` (entegrasyon), `feature/*`, `release/*` ve `hotfix/*`. Kâğıt üzerinde çok düzenli görünür. Ama modern bir SaaS veya Spring Boot mikroservis ekosisteminde şu sorunları doğurur:

- **Gecikmiş Entegrasyon:** İki geliştirici aynı servisi farklı uzun ömürlü branch'lerde 10 gün boyunca değiştirir. Birleşme günü geldiğinde kodlar sadece satır bazında değil, *semantik* olarak da çatışır.
- **Yavaş Teslimat (DORA Metrikleri):** Bir bug fix önce `hotfix` olur, sonra `main`'e, oradan `develop`'a geri merge edilir. Lead time uzar, bilişsel yük artar.
- **Kırılganlık:** Nitekim Vincent Driessen bile yıllar sonra kendi meşhur yazısına bir not ekleyerek *"Sürekli teslimat (Continuous Delivery) yapan web uygulamaları için GitFlow yerine daha basit akışlar kullanın"* dedi.

Yine de GitFlow'u tamamen çöpe atmak haksızlık olur. **Aynı anda birden fazla eski majör sürümü desteklemek zorundaysan** (örneğin açık kaynak bir Java kütüphanesinin `v3.x` ve `v4.x` sürümleri, on-prem bankacılık yazılımı veya katı mağaza onay süreçli mobil uygulamalar), sürüm branch'leri (`release/3.x`) hâlâ mantıklıdır.

---

## Trunk-Based Development (TBD): Yüksek Performanslı Ekiplerin Standardı

Modern bulut-yerel (cloud-native) ekiplerin ve 2027'nin yüksek hızlı Platform Engineering kültürünün tartışmasız standardı **Trunk-Based Development**'tır. Kuralı son derece basittir: **Tek bir ana dal (`main`) vardır ve herkes —insanlar da agentic coding asistanları da— günde en az bir kez bu dala küçük, test edilmiş parçalar hâlinde entegre olur.**

```text
GitFlow (Çok Şeritli Trafik):
main     ──●─────────────────────────────●───────► (v1.1)
            \                           /
release      \                    ●────●
              \                  /
develop  ──────●────●────●──────●────────●───────►
                     \        /
feature               ●──●──● (14 gün izole, yüksek conflict riski)

Trunk-Based Development (Hızlı, Sürekli Akış):
main     ──●──●──●──●──●──●──●──●──●──●──────────► (Her commit deploy edilebilir)
            \/    \/    \/
short PR    ●     ●     ●   (Ömrü < 24 saat, küçük PR + Merge Queue)
```

Büyük ölçekli ekiplerde (örneğin 50+ geliştirici aynı monorepo veya çekirdek serviste çalışıyorsa) `main`'e doğrudan push atılmaz; ömrü birkaç saat ile en fazla 1–2 gün arasında olan **kısa ömürlü branch'ler** açılır, hızlı bir PR incelemesi ve CI/Merge Queue kapısından geçip `main`'e katılır.

| Kriter | Trunk-Based Development | GitHub Flow | GitFlow |
| :--- | :--- | :--- | :--- |
| **Branch Ömrü** | Saatler (maks. 1–2 gün) | 1–3 gün | Günler / Haftalar |
| **Ana Dallar** | Sadece `main` | Sadece `main` | `main` + `develop` + `release/*` |
| **Merge Conflict Riski** | Çok düşük | Düşük-Orta | Yüksek |
| **CI/CD & DORA Uyumu** | Mükemmel | Çok iyi | Zayıf |
| **Feature Flag İhtiyacı** | Yüksek (zorunlu) | Orta | Düşük |
| **En İdeal Kullanım** | SaaS, mikroservisler, modern web | Küçük/orta ölçekli ürün ekipleri | Çoklu sürüm destekli SDK / On-prem |

> **Mühendis Notu:** DORA (DevOps Research and Assessment) araştırmaları yıllardır aynı gerçeği doğruluyor: Günde birden fazla kez production'a çıkabilen elit ekiplerin ortak paydası, kısa ömürlü branch'ler ve Trunk-Based Development'tır. Uzun ömürlü branch'ler, "Sürekli Entegrasyon (CI)" kavramının kelime anlamıyla zıttıdır; haftada bir birleştirilen kod sürekli entegre olmuyordur.

---

## Yarım Kalan Özelliği `main`'e Nasıl Atarsın? Feature Flags ve Branch by Abstraction

TBD anlattığımda ekipten ilk gelen itiraz her zaman aynıdır: *"İyi güzel de, yeni ödeme motorunu yazmak 2 hafta sürüyor. Yarım kalmış kodu `main`'e atarsam production'da müşteriler patlamaz mı?"*

İşte burada yazılım mühendisliğinin en güçlü ayrımlarından biri devreye girer:

> **Altın Kural:** **Deployment ≠ Release!** Kodu production sunucularına taşımak (deployment) teknik bir işlemdir ve günde 10 kez yapılabilir. Özelliği son kullanıcıya görünür kılmak (release) ise bir ürün/iş kararıdır ve **Feature Flag** ile kontrol edilir.

Bunu **Branch by Abstraction** deseniyle birleştirdiğinde, iki haftalık bir değişikliği `main`'i bir saniye bile bozmadan parça parça canlıya alabilirsin. İşte modern **Java 21–25 ve Spring Boot 3.4+/4.0** ile tertemiz bir uygulama:

```java
// 1. Önce soyutlama (abstraction) katmanını main'e merge et
public interface FraudCheckEngine {
    FraudResult evaluate(PaymentRequest request);
}

// 2. Tip-güvenli Feature Flag konfigürasyonu (Spring Boot @ConfigurationProperties + Record)
@ConfigurationProperties(prefix = "features.fraud")
public record FraudFeatureFlags(
        boolean useAiScoring,
        int rolloutPercentage
) {}
```

```java
// 3. Yönlendirici (Router) servis: Eski ve yeni motoru sıfır riskle yönetir
@Service
public class RoutingFraudCheckService {

    private final FraudCheckEngine legacyEngine;
    private final FraudCheckEngine aiScoringEngine;
    private final FraudFeatureFlags flags;

    public RoutingFraudCheckService(
            @Qualifier("ruleBasedFraudEngine") FraudCheckEngine legacyEngine,
            @Qualifier("springAiFraudEngine") FraudCheckEngine aiScoringEngine,
            FraudFeatureFlags flags) {
        this.legacyEngine = legacyEngine;
        this.aiScoringEngine = aiScoringEngine;
        this.flags = flags;
    }

    public FraudResult check(PaymentRequest request) {
        boolean enabledForUser = flags.useAiScoring()
                && Math.floorMod(request.customerId().hashCode(), 100) < flags.rolloutPercentage();

        return enabledForUser
                ? aiScoringEngine.evaluate(request)
                : legacyEngine.evaluate(request);
    }
}
```

Bu mimariyle çalışma akışın şöyle olur:
1. **1. Gün:** `FraudCheckEngine` arayüzünü ve `RoutingFraudCheckService`'i `useAiScoring=false` ile `main`'e atıp deploy edersin. Production etkilenmez.
2. **2–5. Gün:** `springAiFraudEngine` implementasyonunu küçük PR'larla geliştirip test edersin.
3. **6. Gün:** Flag'i önce `%5` trafiğe açarsın (canary release). OpenTelemetry metriklerinde gecikme veya hata yoksa `%100`'e çekersin.
4. **7. Gün:** Eski kodu ve feature flag'i temizleyip silersin.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Ortam Başına Branch Açmak (`dev`, `test`, `staging`, `prod`):** Bu en yaygın anti-pattern'dir. Kodu `staging` branch'ine merge edip test ettikten sonra `prod` branch'ine yeniden merge ettiğinde, aslında test etmediğin yeni bir commit/artifact üretmiş olursun. **Doğrusu:** `main`'den tek bir değişmez Docker imajı üret; aynı imajı yalnızca ortam değişkenlerini değiştirerek `staging` ve `prod`'a deploy et.
2. **Feature Flag Çöplüğü Oluşturmak:** Özellik `%100` açıldıktan sonra o `if (flags.isEnabled())` bloğunu silmeyi unutmak, bir yıl içinde kod tabanını okunmaz bir `if/else` ormanına çevirir. Her geçici release flag'i için bir **son kullanma tarihi (TTL)** ve temizlik bileti aç.
3. **Zayıf Test Altyapısıyla TBD'ye Geçmek:** Hızlı çalışan birim testleri ve Testcontainers ile doğrulanan entegrasyon testlerin yoksa, TBD `main` branch'ini sürekli kırmızıya boyayan bir stres kaynağına dönüşür.
4. **Adı TBD, Ruhu GitFlow Olan Branch'ler:** `main`'den dal açıp 12 gün boyunca merge etmiyorsan TBD yapmıyorsun; sadece `develop` branch'ini silmiş bir GitFlow yaşıyorsun.

---

## Özet ve Altın Kurallar

- **Branch ömrü kısaldıkça hız ve kalite artar:** Kısa ömürlü PR'lar (< 24 saat) merge çatışmalarını ve review yorgunluğunu yok eder.
- **Deployment ile Release'i ayır:** Yarım kalan özellikleri uzun branch'lerde saklamak yerine **Feature Flag** ve **Branch by Abstraction** ile güvenli biçimde `main`'e entegre et.
- **Ortamları branch ile değil, artifact ve konfigürasyonla yönet:** "Bir kez derle, her ortamda aynı imajı çalıştır."
- **Stratejiyi iş modeline göre seç:** Sürekli teslimat yapan web/mikroservis ürünlerinde TBD; çoklu eski sürüm destekleyen SDK ve on-prem ürünlerde sürüm branch'li yaklaşım kullan.

---

## Pratik Görev

Ekibinin bir Spring Boot e-ticaret uygulamasında ürün arama motorunu PostgreSQL `ILIKE` sorgularından **PostgreSQL + `pgvector` anlamsal aramaya (semantic search)** geçirdiğini düşün. Bu iş normalde 10 gün sürüyor.

Bir kâğıt veya Markdown dosyası aç ve bu 10 günlük işi, **hiçbir PR'ın ömrü 1 günü geçmeyecek ve `main` branch'i her gün production'a deploy edilebilir kalacak şekilde** 5 ayrı PR'a böl. Her PR için:
1. PR başlığını,
2. Hangi arayüz, veritabanı migrasyonu (expand-and-contract) veya feature flag adımını içerdiğini,
3. O PR canlıya çıktığında sistemin neden bozulmayacağını 2 cümleyle yaz.

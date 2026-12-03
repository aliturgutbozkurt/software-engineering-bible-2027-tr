# Bölüm 1 — Ders 3: SDLC 2027: Modern Yazılım Yaşam Döngüsü ve Değer Akışı

Geçen yıl bir fintech şirketinin mühendislik lideriyle kahve içiyorduk. Bana gururla şöyle dedi: *"Tüm ekibe en iyi AI kodlama ajanlarını aldık, PR açma hızımız 3 katına çıktı!"* Ben de tek bir soru sordum: *"Peki bir fikrin müşteriye ulaşma süresi kaç güne düştü?"* Kısa bir sessizlik oldu ve gülerek itiraf etti: *"Hâlâ 3 hafta. Çünkü kod 2 günde bitiyor ama manuel QA sırası, ortak staging ortamı kavgası ve Perşembe günkü Değişiklik Onay Kurulu (CAB) toplantısı 19 gün sürüyor."*

İşte **Darboğaz Teorisi**’nin canlı kanıtı! Ders 2’de otonom ajanların kod üretimini nasıl hızlandırdığını gördük. Ancak yazılım mühendisliğinde asıl ölçüt "dakikada kaç satır kod yazdığınız" değil, **fikirden kullanıcı değerine (idea-to-value) ne kadar hızlı, güvenli ve sürdürülebilir biçimde ulaştığınızdır**.

2027’de modern Yazılım Geliştirme Yaşam Döngüsü (SDLC), artık birbirinden kopuk "Analiz → Kod → Test → Operasyon" vagonlarından oluşan bir tren değil; **Platform Mühendisliği (Platform Engineering)**, otomasyon ve anlık telemetri ile beslenen kesintisiz bir **değer akışıdır (Value Stream)**.

## Lineer Süreçten Kapalı Döngü Değer Akışına

Eski SDLC modellerinde (Waterfall ya da yalnızca takvimi iki haftaya bölünmüş "Mini-Waterfall" Scrum’da) kod production’a çıktığında mühendisin işi biterdi. SDLC 2027’de ise deployment, hikâyenin sonu değil ortasıdır:

```text
  ┌─────────────────── KAPALI DEĞER AKIŞI (SDLC 2027) ───────────────────┐
  │                                                                      │
  │  [1. Keşif & Spec] ──▶ [2. Kod + AI Ajan] ──▶ [3. Otomatik Kapılar]  │
  │          ▲                 (Golden Path)        (Testcontainers,     │
  │          │                                       SBOM, ArchUnit)     │
  │          │                                             │             │
  │          │                                             ▼             │
  │  [6. Ürün & FinOps] ◀── [5. Telemetri & SLO] ◀── [4. Aşamalı Yayın]  │
  │      Öğrenimi            (OpenTelemetry)         (Feature Flag /     │
  │                                                   Canary Rollout)    │
  └──────────────────────────────────────────────────────────────────────┘
```

Bu döngüyü ayakta tutan üç modern sütun vardır:
1. **Golden Path (Altın Yol):** Platform mühendisliği ekibi, her yeni Spring Boot servisi için hazır CI/CD, OpenTelemetry, Dockerfile ve güvenlik ayarlarını şablon olarak sunar. Geliştirici 2 hafta altyapı kurmaz, 5 dakikada iş mantığına başlar.
2. **Trunk-Based Development:** Haftalarca yaşayan devasa feature branch’leri yerine `main` dalına günde birden fazla küçük, güvenli entegrasyon yapılır.
3. **Deploy ile Release’i Ayırmak:** Kodun sunucuya çıkması (**deploy**) ile özelliğin kullanıcılara açılması (**release**) birbirinden bağımsızdır.

> **Altın Kural:** Kod yazma hızını artırıp test ve yayınlama süreçlerini manuel bırakırsanız, sadece **daha hızlı kuyruk biriktirirsiniz**. Darboğazı kaldırmadan yapılan her yerel hızlandırma yanılsamadır.

## Shift-Left Doğrulama: Ortak Staging Kavgasına Son

Geleneksel SDLC’de değer akışını en çok tıkayan şey "staging ortamı bozuk, kimin migration’ı patlattı?" kaosudur. 2027’de Spring Boot 3.4+/4.0 ve **Testcontainers** (`@ServiceConnection`) sayesinde her PR, gerçek bir PostgreSQL veritabanı ayağa kaldırarak kendi izole ortamında doğrulanır:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class CheckoutValueStreamIT {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17-alpine");

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void shouldProcessCheckoutEndToEnd() {
        var request = new CheckoutRequest(UUID.randomUUID(), "SKU-2027", 2);
        var response = restTemplate.postForEntity("/api/v1/checkouts", request, CheckoutResponse.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().status()).isEqualTo("CONFIRMED");
    }
}
```

Burada H2 gibi sahte bellek-içi veritabanları kullanmıyoruz; üretimdeki PostgreSQL 17’nin birebir aynısıyla test ediyoruz. Böylece SQL diyalekt hataları veya index eksiklikleri Perşembe günkü yayın toplantısında değil, daha PR açılırken saniyeler içinde yakalanır.

## Shift-Right ve Aşamalı Yayın: Deploy ≠ Release

Kodun production’a çıkması, herkesin o özelliği hemen görmesi anlamına gelmemelidir. Aşağıdaki Spring Boot servisinde **Feature Flag** ve **Micrometer/OpenTelemetry** birleşimiyle yeni fiyatlandırma motorunu önce kullanıcıların yalnızca %5’ine açıp, hata veya gecikme yükselirse tek bir bayrakla 1 saniyede geri alabiliriz:

```java
@Service
public class PricingOrchestrator {

    private final FeatureFlagClient flags;
    private final LegacyPricingEngine legacyEngine;
    private final DynamicPricingEngine dynamicEngine;
    private final MeterRegistry meterRegistry;

    public PricingOrchestrator(
            FeatureFlagClient flags,
            LegacyPricingEngine legacyEngine,
            DynamicPricingEngine dynamicEngine,
            MeterRegistry meterRegistry) {
        this.flags = flags;
        this.legacyEngine = legacyEngine;
        this.dynamicEngine = dynamicEngine;
        this.meterRegistry = meterRegistry;
    }

    public PriceQuote calculate(PricingContext ctx) {
        boolean useDynamic = flags.isEnabled("pricing.dynamic-engine.v2", ctx.userId());
        String variant = useDynamic ? "dynamic_v2" : "legacy";

        return Timer.builder("pricing.calculate.duration")
                .tag("variant", variant)
                .register(meterRegistry)
                .record(() -> useDynamic
                        ? dynamicEngine.quote(ctx)
                        : legacyEngine.quote(ctx));
    }
}
```

Bu desen SDLC’nin stresini kökten değiştirir: "Ya yeni motor yavaşsa?" korkusuyla yayını 2 hafta ertelemek yerine, kodu hemen deploy eder, %5 trafikle `pricing.calculate.duration` metriğinin p99 değerini canlıda izler ve veriyle karar verirsiniz.

## Değer Akışını Nasıl Ölçeriz? DORA ve 2027 Metrikleri

Ölçemediğiniz bir akışı iyileştiremezsiniz. 2027’de olgun mühendislik ekipleri bireysel "satır sayısı" veya "story point" gibi sahte metrikleri çöpe atıp sistem düzeyinde **DORA** ve değer metriklerine bakar:

| Metrik | Ne Ölçer? | 2027 Elit Ekip Hedefi |
| :--- | :--- | :--- |
| **Deployment Frequency** | Production’a ne sıklıkla çıkılıyor? | Günde birden fazla (isteğe bağlı) |
| **Lead Time for Changes** | Commit’ten production’a geçen süre | < 1 gün (idealde saatler içinde) |
| **Change Failure Rate (CFR)** | Yayınların yüzde kaçı arıza/rollback üretiyor? | %0 – %5 |
| **Failed Deployment Recovery** | Arızalı yayından toparlanma süresi | < 1 saat (flag/otomatik rollback ile dakika) |
| **Unit Cost (FinOps)** | 1.000 işlem başına bulut maliyeti | Her sürümde izlenir, sürpriz artışa alarm |

> **Mühendis Notu:** Metrikler asla geliştiricileri yargılamak için sopaya dönüştürülmemelidir (**Goodhart Yasası:** *Bir ölçüt hedef haline geldiğinde, iyi bir ölçüt olmaktan çıkar*). DORA metrikleri kişileri değil, süreçteki tıkanıklıkları görmek içindir.

## Sık Yapılan Hatalar ve Tuzaklar

- **"Büyük Patlama" (Big-Bang) Sürümleri:** 40 geliştiricinin 3 haftalık kodunu tek seferde Cuma günü yayınlamak. Bir şey bozulduğunda hangi commit’in suçlu olduğunu bulmak samanlıkta iğne aramaya döner.
- **Unutulan Feature Flag Mezarlığı:** İşlevi kalmayan eski `if (flags.isEnabled(...))` dallarını temizlememek. Her feature flag’in bir son kullanma tarihi (TTL) ve temizlik bileti olmalıdır.
- **Onay Tiyatrosu (CAB Theater):** Kodu hiç okumamış 10 yöneticinin toplantıda "onaylıyorum" demesi güvenliği artırmaz; sadece Lead Time’ı öldürür. Güvenliği toplantı değil, otomatik testler, SBOM taraması ve canary rollback sağlar.
- **Üretimden Gelen Geri Bildirimi Görmezden Gelmek:** Özellik çıktıktan sonra kimsenin kullanıp kullanmadığına veya veritabanı maliyetini %40 artırıp artırmadığına bakmamak.

## Özet ve Altın Kurallar

- **Hız değil, akış kazandırır:** Kod yazmak kadar test, güvenlik taraması ve yayınlama da otomatik olmalıdır.
- **Deploy ile Release’i ayırın:** Feature flag ve aşamalı yayın (canary) ile üretim riskini saniyeler içinde yönetilebilir hale getirin.
- **Gerçek bağımlılıklarla erken test edin:** Spring Boot + Testcontainers ikilisiyle "staging’de çalışıyordu" bahanesini tarihe gömün.
- **Döngüyü telemetri ve FinOps ile kapatın:** Her sürümün hem kullanıcı değerini hem de p99 gecikme ve bulut maliyetini canlıda doğrulayın.

## Pratik Görev

Çalıştığınız (veya örnek aldığınız) bir Spring Boot projesinin **son 1 aylık değer akış haritasını** çıkarın:

1. Basit bir değişikliğin (örneğin yeni bir API alanı eklemenin) **fikir → kod → PR onayı → CI/test → production** adımlarında ortalama kaç saat *aktif çalışma* ve kaç saat *bekleme* yaşadığını kâğıda dökün.
2. En büyük bekleme darboğazını (örneğin yavaş CI, geç PR incelemesi veya manuel test) işaretleyin.
3. Projenize bir **Testcontainers** entegrasyon testi veya basit bir **Feature Flag** toggle mekanizması ekleyerek, bu darboğazı en az %30 kısaltacak somut bir ilk adım (PR) hazırlayın.

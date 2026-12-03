# Bölüm 3 — Ders 5: AI Üretimi Kodu İnceleme ve Temizleme Disiplini (2027 Pratiği)

2027'de yazılım mühendisliğinin en büyük paradoksu şudur: **Kod üretmek tarihte hiç olmadığı kadar ucuz, ama sinsi bir hatayı production'a sokmak da hiç olmadığı kadar kolay.**

Pazartesi sabahı kahveni alıp bilgisayarını açıyorsun. Ekibin kullandığı otonom coding ajanı, cuma akşamı bıraktığın Jira görevini çözmüş ve 11 dosyalık pırıl pırıl bir Pull Request açmış. İsimlendirmeler jilet gibi (Ders 1'i geçmiş!), metotlar kısa ve düzenli (Ders 2'yi geçmiş!), üstelik tüm birim testleri yemyeşil. "Harika, basayım merge'e" demeden önce Staff Engineer refleksin devreye giriyor ve satır aralarına yakından bakıyorsun. Ve bingo:
- Ajan, `@Transactional` bir metodun içinde harici ödeme API'sine HTTP çağrısı koymuş (trafik artınca veritabanı bağlantı havuzu saniyeler içinde kilitlenecek).
- Yetki kontrolünde sadece "kullanıcı giriş yapmış mı?" diye bakmış, ama faturanın *o kullanıcıya ait olup olmadığını* kontrol etmemiş (klasik bir IDOR güvenlik açığı!).
- Testlerin yarısı ise `assertThat(response).isNotNull()` diyerek kendi kendini alkışlıyor.

Ders 1'den Ders 4'e kadar inşa ettiğimiz temiz kod zanaatkarlığı, 2027'de yok olmadı; tam tersine biçim değiştirdi. Artık değerin yalnızca satır satır kod yazmak değil; **AI'ın saniyeler içinde ürettiği kodu cerrah titizliğiyle incelemek, gereksiz şişkinliği (AI slop) budamak ve mimari bütünlüğü korumaktır.**

## "Çalışıyor Gibi Görünen" Kodun Anatomisi: AI'ın 5 Klasik Kör Noktası

Büyük dil modelleri yerel sentaksı, tasarım desenlerini ve yaygın Spring Boot kalıplarını mükemmel üretir. Ancak sistemin tamamını ilgilendiren görünmez sınırlarda — eşzamanlılık, veritabanı bağlantıları, güvenlik ve domain kuralları — hâlâ tekrar eden kör noktaları vardır:

| Kör Nokta | AI'ın Tipik Üretimi | Production'daki Bedeli | Nasıl Yakalanır? |
| :--- | :--- | :--- | :--- |
| **Transaction + I/O Karışımı** | `@Transactional` içinde `RestClient` / e-posta çağrısı | DB connection pool tükenir, tüm servis kilitlenir. | Transaction sınırlarını ve ağ çağrılarını ayrı incele. |
| **Sessiz Performans / N+1** | `findAll()` çekip Java Stream ile filtrelemek | Veri büyüyünce `OutOfMemoryError` ve yüksek FinOps faturası. | Her sorguda `Pageable` ve DB seviyesinde filtre ara. |
| **Yüzeysel Güvenlik (IDOR)** | Sadece `@PreAuthorize("isAuthenticated()")` koymak | Bir kullanıcı URL'deki ID'yi değiştirip başkasının verisini okur. | Kaynak sahipliğini (`ownerId`) her zaman sorguya ekle. |
| **Tautolojik (Sahte) Testler** | Her şeyi mock'layıp sadece `verify()` / `isNotNull()` çağırmak | %95 coverage illüzyonu; gerçek bug production'da patlar. | Testcontainers ile davranış ve sınır (edge-case) testi iste. |
| **Kod Şişkinliği & Halüsinasyon** | Var olan `Money` sınıfını görmeyip yenisini yazmak veya gereksiz kütüphane eklemek | Çiftlenen domain modelleri, *slopsquatting* tedarik zinciri riski. | Yeni bağımlılıkları ve duplicate sınıfları sıkı denetle. |

## Gerçek Bir AI PR'ını Masaya Yatırmak: Önce ve Sonra

Aşağıdaki kodu incele. Bir AI ajanının "kullanıcının son faturalarını getirip güncel kur bilgisini ekle" görevi için ürettiği, ilk bakışta gayet derli toplu görünen bir Spring Boot servisi:

```java
// ❌ AI'ın ilk çıktısı: Temiz görünüyor ama 4 kritik üretim bombası barındırıyor
@Service
public class InvoiceOverviewService {

    private final InvoiceRepository invoiceRepository;
    private final ExchangeRateClient exchangeRateClient;

    @Transactional(readOnly = true)
    public List<InvoiceView> getUserInvoices(UUID userId) {
        try {
            // 1) Tüm tabloyu belleğe çekip Java'da filtreliyor!
            List<Invoice> invoices = invoiceRepository.findAll().stream()
                    .filter(inv -> inv.getOwnerId().equals(userId))
                    .toList();

            // 2) DB transaction açıkken harici HTTP çağrısı yapıyor!
            BigDecimal usdRate = exchangeRateClient.fetchRate("TRY", "USD");

            return invoices.stream()
                    .map(inv -> new InvoiceView(inv.getId(), inv.getAmount().multiply(usdRate)))
                    .toList();
        } catch (Exception e) {
            // 3) Hatayı yutup boş liste dönüyor (kullanıcıya "faturan yok" yalanı!)
            return List.of();
        }
    }
}
```

Bu kodu bir kıdemli mühendis gözüyle temizlediğimizde ortaya çıkan fark gece ile gündüz gibidir:

```java
// ✅ Temizlenmiş ve üretime hazır hali: Sayfalı, transaction-dışı I/O, net hata politikası
@Service
public class InvoiceOverviewService {

    private final InvoiceRepository invoiceRepository;
    private final ExchangeRateClient exchangeRateClient;

    public Page<InvoiceView> listUserInvoices(UUID authenticatedUserId, Pageable pageable) {
        // 1) Ağ çağrısı DB transaction'ı dışında yapılır (Circuit Breaker / cache destekli)
        Optional<BigDecimal> usdRate = exchangeRateClient.findCachedOrLiveRate("TRY", "USD");

        // 2) Kısa, odaklı ve sayfalı veritabanı sorgusu — sadece bu kullanıcıya ait kayıtlar
        Page<Invoice> page = invoiceRepository.findAllByOwnerId(authenticatedUserId, pageable);

        return page.map(inv -> new InvoiceView(
                inv.getId(),
                inv.getAmount(),
                usdRate.map(rate -> inv.getAmount().multiply(rate)).orElse(null)
        ));
    }
}
```

Ne değişti?
- `@Transactional` ağ çağrısının üzerinden kaldırıldı; bağlantı havuzu artık harici kur servisinin hızına rehin değil.
- `findAll()` bellek bombası yerine veritabanı seviyesinde sayfalanmış `findAllByOwnerId(authenticatedUserId, pageable)` kullanıldı.
- Ders 3'te gördüğümüz gibi, kur servisi geçici olarak erişilemezse hata yutulup *"hiç faturan yok"* yalanı söylenmiyor; faturalar TL tutarıyla gösteriliyor, yalnızca döviz karşılığı zarifçe (`Graceful Degradation`) boş bırakılıyor.

> **Altın Kural:** Kodu kimin — insanın mı yoksa AI ajanının mı — yazdığı production ortamının zerre kadar umurunda değildir. Pull Request'te "Approve & Merge" butonuna bastığın saniye, o kodun her satırının mühendislik sorumluluğu yüzde yüz senindir.

## 2027 İnceleme Protokolü: Otomatik Kapılar + İnsan Muhakemesi

AI ajanları günde onlarca PR üretebilir; eğer insan mühendis hâlâ parantez stili, import sırası veya unutulmuş `null` kontrolleriyle uğraşıyorsa inceleme kuyruğu çöker. 2027'de yüksek performanslı ekipler **iki katmanlı savunma hattı** kurar:

```text
  [ AI Ajanı veya İnsan PR Açar ]
                 │
                 ▼
  ┌──────────────────────────────────────────────────────┐
  │ KATMAN 1: Otomatik Kalite Kapıları (CI/CD — 0 İnsan) │
  │  • Derleme, SpotBugs / ErrorProne, Formatter         │
  │  • Spring Modulith modules.verify() (Mimari sınır)   │
  │  • Dependency & SBOM taraması (Slopsquatting avı)    │
  │  • Testcontainers ile gerçek DB entegrasyon testi    │
  └──────────────────────────┬───────────────────────────┘
                             │ (Hepsi Yeşil)
                             ▼
  ┌──────────────────────────────────────────────────────┐
  │ KATMAN 2: İnsan Muhakemesi (Derin İnceleme)          │
  │  • Domain kuralları ve edge-case'ler doğru mu?       │
  │  • Güvenlik / IDOR / PII (KVKK) sızıntısı var mı?    │
  │  • Transaction, concurrency ve maliyet (FinOps) OK?  │
  │  • Gereksiz yeni soyutlama / AI slop var mı?         │
  └──────────────────────────────────────────────────────┘
```

Bu protokol sayesinde insan mühendis zamanını yalnızca makinelerin tam olarak kestiremediği yüksek riskli kararlara harcar.

> **Mühendis Notu:** 2027 itibarıyla **EU AI Act** ve kurumsal güvenlik denetimleri kapsamında, kritik üretim sistemlerine giren AI destekli kodların otomatik güvenlik taramasından (SAST/SBOM) geçmesi ve anlamlı bir insan onayından (*human-in-the-loop*) geçerek denetlenebilir olması yalnızca iyi bir zanaatkarlık pratiği değil, doğrudan kurumsal uyumluluk gereksinimidir.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Tek Promptta 1.500 Satırlık PR Ürettirmek:** İnsan beyni 400 satırın üzerindeki diff'lerde detayları kaçırmaya başlar. AI ajanına görev verirken işi küçük, bağımsız ve doğrulanabilir PR'lara böl.
2. **Repo Kuralları Olmadan Ajan Çalıştırmak:** Projenin kök dizininde mimari kurallarını, mevcut ortak tiplerini ve yasak kalıplarını anlatan rehber dosyaları (örneğin `AGENTS.md` / proje kuralları) yoksa, AI her PR'da kendi farklı stilini icat edip kod tabanını yamalı bohçaya çevirir.
3. **Sadece "Testler Geçiyor" Diye Güvenmek:** AI, kendi yazdığı hatalı davranışı doğrulayan testler üretmekte ustadır. Önce testin *senaryosunu* ve *assertion'larını* oku; koddan önce testin gerçekten anlamlı bir şeyi kırabildiğini (mutation/negatif senaryo) doğrula.
4. **Anlamadığın Kodu Birleştirmek:** AI'ın ürettiği karmaşık bir regex, kriptografi veya concurrency bloğunu okuyup 60 saniyede açıklayamıyorsan o kodu merge etme. Açıklayamadığın kodu gecenin üçünde debug edemezsin.

## Özet ve Altın Kurallar

- **Üretim hızı ≠ Mühendislik kalitesi:** AI ile kod yazma hızın 5 kat arttıysa, inceleme ve doğrulama disiplinin de aynı oranda keskinleşmelidir.
- **Kör noktalara odaklan:** Transaction sınırları, N+1/pagination, yetkilendirme (IDOR), hata yutma ve sahte testler AI incelemesinin ilk beş kontrol maddesidir.
- **Mekanik denetimi CI'a devret:** ArchUnit/Spring Modulith, SBOM taraması ve Testcontainers kapıları geçilmeden insan review aşamasına geçilmemelidir.
- **AI slop'u acımadan buda:** Gereksiz yardımcı sınıfları, kullanılmayan arayüzleri ve mevcut domain tiplerinin kopyalarını silmekten çekinme.
- **Zanaatkarlık değişmedi, yükseldi:** Temiz isimlendirme, düşük bilişsel yük, sağlam hata yönetimi ve güvenli refactoring ilkeleri, AI çağında kıdemli mühendisi diğerlerinden ayıran en net imzadır.

## Pratik Görev

Bir AI ajanı aşağıdaki Spring Boot endpoint ve servisini üretti. Kod derleniyor ve Postman'de mutlu yolda çalışıyor gibi görünüyor:

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderCancelController {

    private final OrderCancelService cancelService;

    @PostMapping("/{orderId}/cancel")
    public ResponseEntity<String> cancel(@PathVariable UUID orderId) {
        cancelService.cancelOrder(orderId);
        return ResponseEntity.ok("OK");
    }
}

@Service
public class OrderCancelService {

    @Transactional
    public void cancelOrder(UUID orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.setStatus("CANCELLED");
        orderRepository.save(order);
        // Harici ödeme iadesi ve e-posta
        paymentGatewayClient.refund(order.getPaymentId(), order.getTotalAmount());
        emailClient.sendCancellationMail(order.getCustomerEmail());
    }
}
```

**Görevin:**
1. Bu kodda gizlenen en az **4 kritik üretim riskini** (güvenlik/IDOR, transaction içinde dış I/O, tutarsız durum/kısmi hata, magic string & eksik `ProblemDetail`) tespit et.
2. Kodu modern Java 21–25 ve Spring Boot pratikleriyle güvenli, dayanıklı ve temiz olacak şekilde yeniden yaz (örneğin `authenticatedUserId` doğrulaması, `enum` durum yönetimi, e-posta için domain eventi).
3. Bu hatalardan en az ikisinin gelecekte AI ajanları tarafından tekrar üretilmesini engellemek için CI/CD pipeline'ına veya proje kurallarına (`AGENTS.md`) ekleyeceğin **2 somut kural** yaz.

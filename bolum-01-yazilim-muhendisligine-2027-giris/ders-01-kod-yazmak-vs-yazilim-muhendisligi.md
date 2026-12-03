# Bölüm 1 — Ders 1: Kod Yazmak vs. Yazılım Mühendisliği: Farkı Anlamak

Cuma günü saat 17:45. Takımdaki genç ve hevesli bir geliştirici gururla Slack’e yazar: *"Ödeme servisi bitti, lokalde test ettim, taş gibi çalışıyor, deploy ediyorum!"* Pazartesi sabahı saat 09:00’da ise ortalık savaş alanıdır: hafta sonu kampanyasında aynı müşteriden üç kez çekim yapılmış, banka API’si 40 saniye yanıt vermeyince uygulamanın tüm thread’leri kilitlenmiş ve loglarda tek bir satır anlamlı iz bile yok.

Burada kötü bir **kod** yazılmamıştı; yazılan kod gerçekten de derleniyordu ve "mutlu yolda" (happy path) çalışıyordu. Eksik olan şey kod değil, **yazılım mühendisliğiydi**.

2027 yılındayız. Otonom kodlama ajanları (Agentic Coding) tek bir prompt ile saniyeler içinde çalışan bir Spring Boot servisi üretebiliyor. Yani "ekrana çalışan kod dökmek" artık neredeyse bedava bir emtia. Bugün kıdemli bir mühendisi yapay zekâdan ve yalnızca kod yazanlardan ayıran temel çizgi tam da burada başlıyor: **Kod yazmak bir anlık bir eylemdir; yazılım mühendisliği ise o kodun zaman, ölçek, değişim ve ekip dinamikleri altında hayatta kalmasını tasarlamaktır.**

## Zaman, Ölçek ve Değişim: Üç Görünmez Boyut

Bir problemi çözmek için 50 satır Java yazmak programlamadır. O 50 satırın 3 yıl sonra, başka bir ekip üyesi tarafından, gece 03:00’te bir kesinti sırasında güvenle değiştirilebilmesi ve bu sırada bulut faturasını patlatmaması ise yazılım mühendisliğidir.

```text
  KOD YAZMAK (Anlık Fotoğraf)
  [ Gereksinim ] ──▶ [ Kod ] ──▶ [ Lokalde Çalıştı! ]

  YAZILIM MÜHENDİSLİĞİ (Yaşam Döngüsü)
  [ Problem ] ──▶ [ Tasarım & Sınırlar ] ──▶ [ Kod + Test ]
                         ▲                         │
                         │                         ▼
              [ Evrim & Refactoring ] ◀── [ Production + Telemetri ]
                         ▲                         │
                         │                         ▼
              [ FinOps & Güvenlik ]   ◀── [ Hata Senaryoları & Ölçek ]
```

Bu farkı anlamak için yazılımın ömrüne bakmak yeterlidir. Bir kod parçası bir kez yazılır ama ortalama 10 kez okunur, 5 kez değiştirilir ve milyonlarca kez beklenmedik ağ koşulları altında çalışır. 2027’de bu denklem daha da sertleşti: Yapay zekâ araçlarıyla kod üretim hızı 5 kat artarken, üretim ortamındaki karmaşıklık ve regülasyon baskısı (örneğin EU AI Act veya sıkı veri gizliliği denetimleri) aynı oranda büyüdü.

> **Altın Kural:** Kod, bir çözümün **bugünkü** halidir; yazılım mühendisliği, o çözümün **yarın da** bozulmadan, anlaşılabilir ve ekonomik biçimde çalışmaya devam etmesini garanti eden disiplindir.

## Kodlayıcı vs. Mühendis: Aynı Probleme İki Farklı Bakış

"Ben zaten iyi kod yazıyorum, aradaki fark o kadar da büyük mü?" diye sorabilirsiniz. Aşağıdaki tablo, günlük karar anlarında iki yaklaşımın nasıl keskin biçimde ayrıştığını özetliyor:

| Boyut | Sadece Kod Yazmak | Yazılım Mühendisliği (2027) |
| :--- | :--- | :--- |
| **Temel Soru** | "Bu kod çalışıyor mu?" | "Bu sistem 6 ay sonra 10x yükte nasıl bozulur?" |
| **Hata Yaklaşımı** | `try-catch` ile logla veya yukarı fırlat | Timeout, Circuit Breaker, Idempotency ve açık sonuç tipleri |
| **Gözlemlenebilirlik** | `System.out.println` veya dağınık loglar | OpenTelemetry trace, Micrometer metrikleri, yapısal log |
| **Bağımlılık Yönetimi** | "Şu kütüphane işimi çözdü, ekleyeyim" | Lisans, CVE taraması, yükseltme maliyeti ve modül sınırı |
| **Yapay Zekâ Kullanımı** | Üretilen kodu kopyala-yapıştır | Ajanı mimari kısıtlarla yönlendir, çıktıyı kanıtla doğrula |
| **Maliyet Bilinci** | "Bulutta yer bol, ölçeklenir" | FinOps farkındalığı: bellek, CPU, I/O ve sorgu maliyeti |

Gördüğünüz gibi mesele daha karmaşık tasarım desenleri ezberlemek değil; **sistemin tamamının sorumluluğunu üstlenmektir**.

## Pratikte Fark: "Çalışan Kod" ile "Üretime Hazır Mühendislik"

Girişteki ödeme servisine dönelim. Önce "lokalde taş gibi çalışan" klasik yaklaşıma bakalım:

```java
@Service
public class NaivePaymentService {

    private final RestClient restClient;

    public NaivePaymentService(RestClient.Builder builder) {
        this.restClient = builder.baseUrl("https://api.bank.example").build();
    }

    public String charge(Long orderId, BigDecimal amount) {
        // Timeout yok, idempotency yok, hata tipi belirsiz, metrik yok!
        return restClient.post()
                .uri("/v1/charges")
                .body(Map.of("orderId", orderId, "amount", amount))
                .retrieve()
                .body(String.class);
    }
}
```

Bu kod derlenir, birim testte mock’lanınca yeşil yanar ve demo toplantısında alkış alır. Peki gerçek hayatta ne olur? Banka API’si yanıt vermezse çağrı sonsuza kadar bekler; müşteri "Öde" butonuna iki kez basarsa karttan iki kez para çekilir; banka `422 Insufficient Funds` döndüğünde ise tüm sistem jenerik bir `500 Internal Server Error` ile çöker.

Şimdi aynı problemi Java 21–25 LTS (Records, Sealed Interfaces, Virtual Threads) ve Spring Boot 3.4+/4.0 refleksleriyle bir yazılım mühendisi gibi ele alalım:

```java
public record ChargeCommand(String idempotencyKey, Long orderId, BigDecimal amount) {
    public ChargeCommand {
        if (idempotencyKey == null || idempotencyKey.isBlank()) {
            throw new IllegalArgumentException("Idempotency key zorunludur");
        }
        if (amount == null || amount.signum() <= 0) {
            throw new IllegalArgumentException("Tutar pozitif olmalıdır");
        }
    }
}

public sealed interface PaymentResult {
    record Approved(String transactionId) implements PaymentResult {}
    record Declined(String reasonCode) implements PaymentResult {}
    record TemporaryFailure(String message) implements PaymentResult {}
}
```

Artık domain sınırımız ve olası tüm sonuçlarımız derleyici tarafından zorlanıyor. Şimdi bunu gözlemlenebilir ve dayanıklı (resilient) servise bağlayalım:

```java
@Service
public class EngineeredPaymentService {

    private final RestClient bankClient; // Konfigürasyonda connect/read timeout tanımlı

    public EngineeredPaymentService(RestClient bankClient) {
        this.bankClient = bankClient;
    }

    @Observed(name = "payment.charge", contextualName = "bank-charge")
    @CircuitBreaker(name = "bankApi", fallbackMethod = "onBankUnavailable")
    public PaymentResult charge(ChargeCommand command) {
        return bankClient.post()
                .uri("/v1/charges")
                .header("Idempotency-Key", command.idempotencyKey())
                .body(command)
                .exchange((request, response) -> {
                    if (response.getStatusCode().is2xxSuccessful()) {
                        var body = response.bodyTo(BankApprovedDto.class);
                        return new PaymentResult.Approved(body.transactionId());
                    }
                    if (response.getStatusCode().value() == 422) {
                        var err = response.bodyTo(BankErrorDto.class);
                        return new PaymentResult.Declined(err.code());
                    }
                    throw new BankGatewayException("Beklenmeyen durum: " + response.getStatusCode());
                });
    }

    private PaymentResult onBankUnavailable(ChargeCommand command, Throwable ex) {
        return new PaymentResult.TemporaryFailure("Ödeme sağlayıcısına şu an ulaşılamıyor");
    }
}
```

İkinci örnekte fazladan sadece birkaç on satır var ama kazandırdığı mühendislik garantileri devasa:
1. **Değişmezlik ve Doğrulama:** `ChargeCommand` geçersiz bir tutar veya boş bir `idempotencyKey` ile yaratılamaz.
2. **Mükerrer Çekim Koruması:** `Idempotency-Key` başlığı sayesinde aynı istek ağ kopması yüzünden tekrar gönderilse bile müşteri ikinci kez ücretlendirilmez.
3. **Açık Hata Modellemesi:** `PaymentResult` bir `sealed interface` olduğu için çağıran taraf `switch` pattern matching ile her durumu (`Approved`, `Declined`, `TemporaryFailure`) ele almak zorundadır.
4. **Gözlemlenebilirlik ve Dayanıklılık:** `@Observed` otomatik olarak OpenTelemetry span’ı ve Micrometer gecikme metriği üretir; `@CircuitBreaker` ise banka yavaşladığında tüm sistemin domino taşı gibi devrilmesini önler.

> **Mühendis Notu:** Spring Boot’ta `spring.threads.virtual.enabled=true` ile Java 21–25 Virtual Threads açtığınızda bile dış API çağrılarına mutlaka açık `connectTimeout` ve `readTimeout` koyun. Virtual Threads ucuzdur ama sonsuz bekleyen soketler dosya tanımlayıcılarını (file descriptors) ve veritabanı havuzlarını sessizce tüketir.

## Sık Yapılan Hatalar ve Tuzaklar

- **Mutlu Yol (Happy Path) Bağımlılığı:** Kodu yalnızca her şeyin yolunda gittiği senaryoya göre yazmak. Unutmayın, production ortamında ağ paketleri kaybolur, saatler kayar ve üçüncü parti servisler mutlaka yavaşlar.
- **AI Çıktısını "Çalışıyor" Diye Birleştirmek:** 2027’nin en yaygın tuzağı, bir kodlama ajanının ürettiği şık görünümlü kodu mimari sınırları, güvenlik açıklarını ve bellek tüketimini sorgulamadan `main` dalına merge etmektir. Hızlı yazılan ama anlaşılmayan kod, yüksek faizli teknik borçtur.
- **Erken Aşırı Mühendislik (Over-Engineering):** Mühendislik, her basit CRUD uygulamasına Kafka ve 8 mikroservis kurmak değildir. Gereksiz karmaşıklık da en az ihmal kadar kötü mühendisliktir. (Bunu Ders 5’te KISS ve YAGNI ilkeleriyle derinlemesine inceleyeceğiz.)
- **Gözlemlenebilirliği "Sonra Ekleriz" Demek:** İlk kesinti yaşandığında elinizde trace, metrik ve korelasyon ID yoksa mühendislik değil, karanlıkta falcılık yaparsınız.

## Özet ve Altın Kurallar

- **Kod yazmak başlangıçtır, hedef değil:** Gerçek mühendislik, kod deploy edildikten sonra başlar.
- **Hataları birinci sınıf vatandaş yapın:** Modern Java’nın `sealed interface` ve `record` gücüyle beklenmedik durumları tip sistemine taşıyın.
- **Dış dünya her zaman güvenilmezdir:** Timeout, Idempotency ve Circuit Breaker lüks değil, temel üretim hijyenidir.
- **Okunabilirlik ve bakım maliyeti, yazma hızından önemlidir:** Yapay zekâ kodu saniyeler içinde üretebilir; o sistemin hesabını gece 03:00’te hâlâ mühendisler verir.

## Pratik Görev

Mevcut bir projenizde (veya sıfırdan açacağınız küçük bir Spring Boot 3.4+ servisinde) dış bir e-posta/SMS sağlayıcısına istek atan basit bir `NotificationService.send(...)` metodu seçin ya da yazın. Ardından bu metodu "sadece çalışan kod" seviyesinden "yazılım mühendisliği" seviyesine taşımak için şu 4 adımı uygulayın:

1. Giriş parametrelerini doğrulayan bir Java `record` ve olası sonuçları (`Sent`, `RateLimited`, `ProviderError`) temsil eden bir `sealed interface` tanımlayın.
2. `RestClient` bean’ine açık `connectTimeout` (örn. 2 sn) ve `readTimeout` (örn. 5 sn) ekleyin.
3. Metoda Micrometer `@Observed` anotasyonu ekleyip `/actuator/prometheus` çıktısında oluşan metriği doğrulayın.
4. Sağlayıcının 10 saniye boyunca yanıt vermediği senaryoyu bir entegrasyon testinde (örneğin WireMock veya Testcontainers ile) simüle edip servisinizin kilitlenmeden kontrollü bir sonuç döndüğünü kanıtlayın.

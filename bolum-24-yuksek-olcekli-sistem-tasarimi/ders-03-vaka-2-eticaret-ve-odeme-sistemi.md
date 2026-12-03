# Bölüm 24 — Ders 3: Vaka Analizi 2: Yüksek Trafikli E-Ticaret ve Ödeme Sistemi (Çifte Çekim Olmadan!)

Bir mesajlaşma uygulamasında bir mesaj 2 saniye geç giderse kullanıcı biraz homurdanır. Ama bir e-ticaret sitesinde kullanıcının kredi kartından **aynı sipariş için iki kez 45.000 TL çekersen** ya da elinde 100 adet olan indirimli kulaklığı 143 kişiye satarsan, sabah 09:00'da karşında sadece üzgün kullanıcıları değil, finans direktörünü, hukuk ekibini ve Twitter/X'te trend olmuş bir krizi bulursun.

Ders 1'de tutarlılık (consistency) seçiminin mimariyi baştan sona değiştirdiğini, Ders 2'de ise ağın güvenilmezliğine karşı `idempotency key` kullanmayı görmüştük. Şimdi bu iki kavramı **gerçek paranın ve sınırlı stoğun** döndüğü yüksek trafikli bir e-ticaret ve ödeme sisteminde uçtan uca birleştiriyoruz.

## 1. Kapsam, Tutarlılık ve Flash Sale Gerçeği

Bir e-ticaret platformunun tamamı aynı tutarlılık modelini istemez — her yeri güçlü tutarlı (ACID) yapmaya kalkarsan ilk büyük indirimde site çöker:

- **Ürün Kataloğu & Arama (Okuma 1000:1):** Nihai tutarlılık (Eventual Consistency) fazlasıyla yeterlidir. Bir ürünün açıklaması 5 saniye geç güncellense kimse batmaz; CDN + Redis + OpenSearch ile saniyede 200.000 okuma rahatça karşılanır.
- **Stok Rezervasyonu & Ödeme (Kritik Yazma Yolu):** **Güçlü tutarlılık (Strong Consistency) zorunludur.**
  - **Sıfır Çifte Çekim (Zero Double-Charge):** Kullanıcı "Öde" tuşuna panikle 4 kez bassa da, ağ kopsa da karttan tek sefer çekim yapılır.
  - **Sıfır Fazla Satış (Zero Overselling):** Stok asla eksiye düşmez.
  - **Tepe Yük:** Normal günde 500 ödeme/sn, "Efsane Kasım" flash sale anında **10.000 ödeme/sn** ve tek bir popüler ürüne (hot SKU) saniyede **5.000 stok düşme isteği**.

## 2. Yüksek Seviye Mimari: Rezervasyon, Saga ve Transactional Outbox

Ödeme sağlayıcıları (PSP — Stripe, Adyen, iyzico) dış dünyada yaşar ve **veritabanı transaction'ına katılmazlar**. Yani `@Transactional` bir metodun içine hem DB yazması hem de HTTP ile PSP çağrısı koyarsan, PSP parayı çektikten hemen sonra DB commit patladığında kullanıcının parası gider ama siparişi oluşmaz!

Bu yüzden ödeme akışını **açık bir durum makinesi (State Machine)**, **TTL'li stok rezervasyonu** ve **Transactional Outbox** deseniyle kurarız:

```text
[Client (Idempotency-Key: uuid)]
        |
        v
[Checkout API (Spring Boot 4.0)]
        |
        +---> 1. Stok Rezerve Et (TTL: 10 dk) ---> [Inventory Service (Redis/PG)]
        |
        +---> 2. PaymentIntent Oluştur (PENDING) -> [Payment DB + Outbox Table]
        |
        +---> 3. PSP Çağrısı (Aynı Idempotency-Key) -> [PSP: Stripe / iyzico]
                                                            |
        +---< 4. Webhook (Asenkron & İmzalı) <--------------+
        |
        v
[Payment Finalizer] ---> [Double-Entry Ledger (Immutable)]
                    ---> [Outbox -> Kafka -> Order Confirmed / Stock Commit]
```

Akışın güzelliğine dikkat et:
1. Kullanıcı sepeti onayladığında stok hemen kalıcı düşülmez; 10 dakikalık bir **rezervasyon** açılır. Kullanıcı kart bilgilerini girmeden sekmeyi kapatırsa rezervasyon otomatik geri salınır.
2. Ödeme kaydı veritabanına `PENDING` olarak yazılır ve PSP'ye **aynı `idempotencyKey`** ile istek atılır.
3. Ödeme kesinleştiğinde (senkron yanıt veya asenkron Webhook ile) tek bir atomik DB transaction'ı içinde: ödeme durumu `CAPTURED` yapılır, **Çift Taraflı Muhasebe Defterine (Double-Entry Ledger)** borç/alacak satırları eklenir ve `outbox_events` tablosuna `PaymentCaptured` olayı yazılır.

> **Altın Kural:** Finansal sistemlerde `UPDATE accounts SET balance = balance - 100` gibi üzerine yazan (mutable) modellerle asla yetinme. Her hareketi değiştirilemez (append-only) bir **Çift Taraflı Muhasebe Defterine (Double-Entry Ledger)** yaz; her işlemin borç ve alacak toplamı sıfır olmak zorundadır. Böylece "14 kuruş nereye kayboldu?" sorusunun cevabı her zaman denetlenebilir olur.

## 3. Çifte Çekimi İmkânsız Kılmak: Modern Java 25 & Spring Boot 4.0

Çifte çekimi önlemenin sırrı üç katmanlı savunmadır: **Veritabanında benzersiz `idempotency_key` kısıtı**, **durum geçiş kilidi** ve **parayı asla `double`/`float` değil kuruş cinsinden `long` (minor units) tutmak**.

```java
import io.micrometer.observation.annotation.Observed;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.support.TransactionTemplate;

import java.util.UUID;

@Service
public class PaymentOrchestrator {

    private final PaymentRepository paymentRepo;
    private final LedgerRepository ledgerRepo;
    private final OutboxRepository outboxRepo;
    private final PspGatewayClient pspClient;
    private final TransactionTemplate txTemplate;

    public PaymentOrchestrator(
            PaymentRepository paymentRepo,
            LedgerRepository ledgerRepo,
            OutboxRepository outboxRepo,
            PspGatewayClient pspClient,
            TransactionTemplate txTemplate) {
        this.paymentRepo = paymentRepo;
        this.ledgerRepo = ledgerRepo;
        this.outboxRepo = outboxRepo;
        this.pspClient = pspClient;
        this.txTemplate = txTemplate;
    }

    // Parayı her zaman en küçük birimle (kuruş/cent) ve para birimiyle birlikte taşı!
    public record ChargeCommand(UUID idempotencyKey, String orderId, long amountMinor, String currency) {}

    public sealed interface ChargeResult permits ChargeResult.Succeeded, ChargeResult.InProgress, ChargeResult.Failed {
        record Succeeded(String paymentId, String pspReference) implements ChargeResult {}
        record InProgress(String paymentId) implements ChargeResult {}
        record Failed(String reason) implements ChargeResult {}
    }

    @Observed(name = "payments.charge")
    public ChargeResult charge(ChargeCommand cmd) {
        // 1. Kısa TX: Benzersiz idempotency_key ile PENDING kaydı aç (PSP çağrısı TX DIŞINDA!)
        PaymentEntity payment = txTemplate.execute(status -> {
            try {
                return paymentRepo.insertPending(cmd.idempotencyKey(), cmd.orderId(), cmd.amountMinor(), cmd.currency());
            } catch (DataIntegrityViolationException duplicate) {
                return paymentRepo.findByIdempotencyKey(cmd.idempotencyKey()).orElseThrow();
            }
        });

        // Daha önce sonuçlandıysa veya hâlâ işleniyorsa PSP'ye ikinci kez gitme!
        return switch (payment.status()) {
            case CAPTURED -> new ChargeResult.Succeeded(payment.id(), payment.pspRef());
            case PROCESSING -> new ChargeResult.InProgress(payment.id());
            case FAILED -> new ChargeResult.Failed(payment.failureReason());
            case PENDING -> executeAtPsp(payment, cmd);
        };
    }

    private ChargeResult executeAtPsp(PaymentEntity payment, ChargeCommand cmd) {
        // 2. Dış PSP çağrısı (DB bağlantısı tutmadan! Virtual Thread burada parlar)
        PspResponse pspResp = pspClient.chargeWithIdempotency(
                cmd.idempotencyKey().toString(), cmd.amountMinor(), cmd.currency());

        // 3. Kısa TX: Durumu güncelle + Çift Taraflı Muhasebe + Outbox tek atomik işlemde
        return txTemplate.execute(status -> switch (pspResp) {
            case PspResponse.Approved(String ref) -> {
                paymentRepo.markCaptured(payment.id(), ref);
                ledgerRepo.recordDoubleEntry(payment.id(), "CUSTOMER_CARD", "MERCHANT_CLEARING", cmd.amountMinor(), cmd.currency());
                outboxRepo.append("PaymentCaptured", payment.id(), cmd.orderId());
                yield new ChargeResult.Succeeded(payment.id(), ref);
            }
            case PspResponse.Declined(String reason) -> {
                paymentRepo.markFailed(payment.id(), reason);
                yield new ChargeResult.Failed(reason);
            }
            case PspResponse.Timeout() -> {
                // ASLA hemen "başarısız" deme! Araf (ambiguous) durumunu mutabakat/webhook çözer.
                paymentRepo.markProcessing(payment.id());
                yield new ChargeResult.InProgress(payment.id());
            }
        });
    }
}
```

> **Mühendis Notu:** `@Transactional` anotasyonunu dış HTTP çağrısı (PSP) yapan metodun tepesine koyma! PSP 8 saniye geç yanıt verirse, o 8 saniye boyunca bir PostgreSQL bağlantısını (HikariCP) rehin tutarsın ve saniyede 100 ödeme gelirken havuzun saniyeler içinde kilitlenir. Yukarıdaki gibi `TransactionTemplate` ile **yalnızca DB adımlarını** milisaniyelik kısa transaction'lara böl.

## 4. Stok Yarışı (Overselling) ve Gece Mutabakatı

Aynı indirimli ürüne saniyede 5.000 istek geldiğinde stok stratejini doğru seçmezsen veritabanı kilit yarışında (lock contention) erir:

| Strateji | Nasıl Çalışır? | Güçlü Yönü | Zayıf Yönü / Kullanım Yeri |
| :--- | :--- | :--- | :--- |
| **Pessimistic Lock** (`SELECT ... FOR UPDATE`) | Satırı kilitler, diğerlerini bekletir | %100 kesin, basit | Hot SKU'da kuyruk patlar; normal trafikte iyi |
| **Optimistic Lock** (`version = version + 1`) | Güncellerken versiyon kontrol eder | Kilitsiz, hızlı okuma | Yüksek çakışmada sürekli retry fırtınası |
| **Redis Atomic Lua + Asenkron DB** | `DECRBY` ile bellek içi atomik rezervasyon | Saniyede 100.000+ op | Flash sale / bilet satışı; DB ile senkronizasyon şart |
| **Stok Bölümleme (Bucket Sharding)** | 100 stoğu 10 satıra (10'ar adet) böler | PG kilidini 10x dağıtır | RDBMS içinde hot-row kırmanın en temiz yolu |

Buna ek olarak, ne kadar mükemmel kod yazarsan yaz, dağıtık dünyada ağ kopmaları olur. Bu yüzden her ciddi ödeme sisteminin kalbinde **Otomatik Mutabakat Motoru (Reconciliation Engine)** bulunur: Her gece (veya saatlik) PSP'den gelen resmi mutabakat dosyası (settlement report) ile kendi Double-Entry Ledger'ımız otomatik karşılaştırılır; 1 kuruşluk sapma bile anında PagerDuty/Slack alarmı üretir.

## Gerçek Hayatta Ne Zaman Patlar?

- **PSP Zaman Aşımını (Timeout) "Başarısız" Sanmak:** PSP'ye istek attın, 5 saniyede yanıt gelmedi ve timeout aldın. Bu, paranın çekilmediği anlamına *gelmez*! PSP parayı çekmiş ama yanıt yolda düşmüş olabilir. Timeout'u `PROCESSING` (belirsiz) durumuna al ve aynı `idempotency_key` ile durum sorgula veya webhook bekle.
- **Webhook'ların Sırasız ve Tekrarlı Gelmesi:** PSP `payment.captured` webhook'unu aynı olay için 3 kez ya da `payment.refunded` olayını önce gönderebilir. Webhook alıcın mutlaka **imza doğrulamalı (HMAC)**, **idempotent** ve **sıra-dayanıklı (monotonic state transition)** olmalıdır.
- **`double` / `float` ile Para Hesabı:** `0.1 + 0.2 = 0.30000000000000004` klasiğiyle KDV ve indirim hesaplarında kuruş sapmaları oluşur ve muhasebe mutabakatı her gece kırmızı yanar. Her zaman `long` (kuruş/cent) veya kesin ölçekli `BigDecimal` kullan.
- **Geç Ödeme – Süresi Dolmuş Stok Yarışı:** 10 dakikalık stok rezervasyonu 10:00'da dolup başkasına satıldığı anda, ilk kullanıcının gecikmiş 3D Secure onayı 10:01'de dönerse ne olacak? Ödeme onaylandığında stok artık yoksa sistem bunu yakalayıp otomatik tam iade (auto-refund) tetiklemelidir.

## Özet ve Altın Kurallar

- **Tutarlılığı Katmanlandır:** Katalogda eventual consistency ile hız kazan, stok ve ödemede strong consistency ile güvenliği koru.
- **Dış API Çağrısını DB Transaction'ı Dışında Tut:** Kısa transaction + `idempotency_key` + Transactional Outbox üçlüsü hem çifte çekimi hem bağlantı havuzu tıkanmasını önler.
- **Double-Entry Ledger + Mutabakat Şart:** Para değişen (mutable) bir bakiye kolonu değil, değiştirilemez (append-only) muhasebe kayıtlarının toplamıdır.
- **Timeout ≠ Başarısızlık:** Belirsiz ağ durumlarını durum makinesinde açıkça modelle ve otomatik mutabakatla kapat.

## Pratik Görev

Yukarıdaki `PaymentOrchestrator` senaryosuna bir **PSP Webhook Alıcısı** (`POST /webhooks/psp`) tasarla ve Spring Boot 4.0 + Java 25 ile şu üç korumayı içeren taslak kodu yaz:

1. `X-PSP-Signature` başlığını HMAC-SHA256 ile doğrulayan güvenlik kontrolü (imza hatalıysa `401 Unauthorized`).
2. Aynı `eventId` ile gelen tekrarlı webhook'ları veritabanında tekilleştiren (`processed_webhooks` tablosu) idempotency katmanı.
3. `PENDING -> CAPTURED` geçişine izin verip, zaten `REFUNDED` olmuş bir ödemeyi eski `CAPTURED` durumuna geri döndürmeye çalışan sırasız (out-of-order) webhook'u güvenle yok sayan durum makinesi kuralı.

Bir sonraki derste nakit kasasından çıkıp yüz milyonlarca insanın parmak ucundaki akışa dalıyoruz: **Vaka Analizi 3 — Sosyal Medya Akışı (Feed) ve Gerçek Zamanlı Öneri Motoru**. Görüşmek üzere!

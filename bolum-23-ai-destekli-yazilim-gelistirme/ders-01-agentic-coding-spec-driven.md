# Bölüm 23 — Ders 1: Ajanik Kodlama (Agentic Coding) ve Spec-Driven Development

Hatırlıyor musunuz, 2023 civarında IDE'de bir satır yazıp `Tab` tuşuna bastığımızda yapay zekânın `for` döngüsünü tamamlamasına hayran kalıyorduk? "Vay be, geleceğe geldik!" diyorduk. 2027'den geriye baktığımızda o dönem, el fenerini icat edip "Artık güneşe ihtiyacımız yok" demek gibi görünüyor.

Geçen ay bir fintech ekibinde yaşanan gerçek bir hikâyeyle başlayalım. Kıdemli bir geliştirici, cuma akşamı saat 17.30'da bir kodlama ajanına tek cümlelik bir komut verdi: *"İade (refund) akışını ekle, Stripe webhook'unu dinle, veritabanına yaz."* Ajan 4 dakikada 11 dosyayı düzenledi, birim testlerini yazdı, hepsi yemyeşil geçti ve PR açıldı. Ekip sevindi, kod production'a çıktı. Pazartesi sabahı 09.15'te finans departmanı Slack'i ateşe verdi: Ağ gecikmesi yüzünden aynı webhook üç kez gelmiş, servis her seferinde müşteriye parayı tekrar iade etmişti. Çünkü kimse ajana **idempotency** kuralını söylememişti; ajan da kendine söylenmeyen bir kısıtı icat etme zahmetine girmemişti.

İşte 2027'de yazılım mühendisliğinin yeni kırılma noktası tam burasıdır: **Kod yazmak artık ucuz, ama neyin inşa edileceğini kusursuz tanımlamak hiç olmadığı kadar pahalı ve değerli.** Bu derste, "prompt atıp dua etme" dönemini kapatıp **Ajanik Kodlama (Agentic Coding)** ile **Spec-Driven Development (SDD)** disiplinini nasıl birleştireceğimizi konuşacağız.

## Ototamamlamadan Otonom Ajanlara: 2027 Geliştirme Döngüsü

Eski nesil AI araçları pasif asistanlardı; siz sorardınız, onlar sohbet penceresinde kod parçacığı üretir, siz de kopyala-yapıştır yapardınız. 2027'nin **ajanik kodlama (agentic coding)** araçları ise doğrudan geliştirme döngüsünün içinde yaşayan aktif aktörlerdir. Bir kodlama ajanı artık sadece metin üretmez:

- Kod tabanındaki bağımlılık grafiğini tarar ve ilgili sınıfları okur.
- **MCP (Model Context Protocol)** sunucuları üzerinden PostgreSQL şemasını, OpenAPI kontratlarını, Jira/Linear görevlerini hatta OpenTelemetry trace'lerini inceler.
- Plan çıkarır, birden fazla dosyada eşzamanlı değişiklik yapar.
- Terminalde `./mvnw test` veya `./gradlew check` çalıştırır, derleme hatalarını ve başarısız Testcontainers senaryolarını okuyup kendi kodunu düzeltir.

Bu döngü, doğru yönetildiğinde bir Staff Engineer'ın üretkenliğini katlar; başıboş bırakıldığında ise saniyeler içinde devasa bir teknik borç fabrikasına dönüşür. Modern ajanik iş akışının sağlıklı mimarisi şöyle işler:

```text
+-------------------+      +---------------------+      +------------------------+
|  İnsan Mühendis   | ---> |  Teknik Spec (.md)  | ---> |  Kodlama Ajanı (Plan)  |
|  (Niyet & Kısıt)  |      |  + Tip Kontratları  |      |  MCP: DB / Docs / Git  |
+-------------------+      +---------------------+      +-----------+------------+
                                                                    |
                                                                    v
+-------------------+      +---------------------+      +------------------------+
|  PR & İnsan Onayı | <--- |   Doğrulama Kapısı  | <--- |  Kod + Test Üretimi    |
|  (Mimari & Risk)  |      |  Testcontainers /   |      |  (Otonom İterasyon)    |
+-------------------+      |  ArchUnit / Linter  |      +------------------------+
                           +---------------------+
                                      |
                                      +-- (Hata varsa geri dön ve düzelt) --+
```

Diyagramdaki en kritik parça sol üstteki **Teknik Spec** ve alttaki **Doğrulama Kapısı**dır. Ajanı bir otonom yarış arabası gibi düşünün: Pist sınırlarını (spec) ve bariyerleri (testler/mimari kurallar) çizmezseniz, saatte 300 km hızla doğruca tribüne girer.

## Spec-Driven Development (SDD): Ajanlara Pusula Vermek

Sektörde "vibe coding" diye tatlı bir tabir çıktı: Akışa kapılıp ajana "Şuraya bir buton koy, arkada da veritabanına kaydet" diyerek ilerlemek. Hafta sonu hackathon'u için harika; ama 50 bin aktif kullanıcılı bir Spring Boot servisi için intihar notu. **Spec-Driven Development (SDD)** ise tek bir ilkeye dayanır: *Ajan tek bir satır üretim kodu yazmadan önce, problemin sınırları, veri kontratları ve kabul kriterleri açıkça yazılır.*

İki yaklaşım arasındaki farkı net görelim:

| Boyut | Vibe Coding | Spec-Driven Development (SDD) |
| :--- | :--- | :--- |
| **Başlangıç Noktası** | Belirsiz, sohbet tarzı kısa promptlar | Versiyonlanmış, yapılandırılmış Spec dosyası |
| **Belirsizlik Yönetimi** | Ajan varsayım yapar (çoğunlukla yanlış) | Kısıtlar, edge-case'ler ve non-goal'lar nettir |
| **Doğrulama** | "Çalışıyor gibi görünüyor" | Testcontainers, ArchUnit ve kontrat testleri |
| **Tekrarlanabilirlik** | Düşük; her çalıştırmada farklı mimari | Yüksek; deterministik sınırlar içinde üretim |
| **Üretim Riski** | Gizli veri bozulması, güvenlik açıkları | İzlenebilir, denetlenebilir ve geri alınabilir |

Peki bir ajanın gerçekten anlayacağı iyi bir Spec neye benzer? 40 sayfalık tozlu Word dokümanı değil! Ajanların bağlam penceresine (context window) tam oturan, net ve keskin 1–2 sayfalık bir spesifikasyon yeterlidir:

```yaml
feature: payment-refund-idempotency
context:
  service: billing-service (Spring Boot 3.4, Java 25, PostgreSQL)
  domain_rule: "Aynı idempotencyKey ile gelen iade talepleri ikinci kez ödeme ağ geçidine gitmemelidir."
invariants:
  - "İade tutarı, orijinal işlem tutarından büyük olamaz."
  - "Sadece SETTLED durumundaki işlemler iade edilebilir."
  - "Başarısız ağ çağrıları Resilience4j retry + circuit breaker ile korunmalıdır."
non_goals:
  - "Kısmi iadeler (partial refund) bu kapsamda değildir."
acceptance_criteria:
  - "Eşzamanlı iki aynı istek geldiğinde yalnızca biri ağ geçidine ulaşır, diğeri mevcut sonucu döner."
  - "Tüm kararlar OpenTelemetry span attribute olarak kaydedilir."
```

> **Altın Kural:** Bir spesifikasyona "neleri yapacağını" yazmak kadar **"neleri yapmayacağını" (`non_goals`)** yazmak da önemlidir. Ajanlar yardımsever olmaya programlıdır; sınırı çizmezseniz siz istemeden kısmi iade, PDF fatura üretimi ve yeni bir Kafka topic'i bile ekleyebilirler.

## Spesifikasyonu Çalıştırılabilir Java Koduna Dönüştürmek

Markdown veya YAML dosyaları harikadır ama derleyici onları kontrol etmez. 2027'nin en etkili SDD pratiği, **spesifikasyonun çekirdeğini Java'nın modern tip sistemiyle kilitlemektir.** Ajan implementasyonu yazmadan önce siz (veya ajanla birlikte ilk adımda) domain kontratını `record` ve `sealed interface` olarak tanımlarsınız. Böylece ajan istese de geçersiz bir durum (illegal state) üretemez.

Java 25 ve Spring Boot 3.4+ ile bu yaklaşımın ne kadar temiz göründüğüne bakalım:

```java
package com.example.billing.refund;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

// 1. Komut nesnesi: Spec'teki değişmezleri (invariants) yapıcıda zorlar
public record RefundCommand(
        UUID paymentId,
        String idempotencyKey,
        BigDecimal amount,
        String reason
) {
    public RefundCommand {
        if (paymentId == null) throw new IllegalArgumentException("paymentId zorunludur");
        if (idempotencyKey == null || idempotencyKey.isBlank()) {
            throw new IllegalArgumentException("idempotencyKey boş olamaz");
        }
        if (amount == null || amount.signum() <= 0) {
            throw new IllegalArgumentException("İade tutarı pozitif olmalıdır");
        }
    }
}

// 2. Kapalı sonuç hiyerarşisi: Ajan kafasına göre null veya rastgele exception dönemez
public sealed interface RefundResult permits
        RefundResult.Approved,
        RefundResult.AlreadyProcessed,
        RefundResult.Rejected {

    record Approved(UUID refundId, Instant processedAt) implements RefundResult {}
    record AlreadyProcessed(UUID existingRefundId) implements RefundResult {}
    record Rejected(String code, String message) implements RefundResult {}
}
```

Artık kodlama ajanına şu görevi verebilirsiniz: *"Yukarıdaki `RefundCommand` ve `RefundResult` kontratlarını değiştirmeden, `RefundService` implementasyonunu ve PostgreSQL üzerinde eşzamanlılık (concurrency) senaryosunu doğrulayan Testcontainers entegrasyon testini yaz."*

Ajanın ürettiği ve doğrulama kapısından geçen servis katmanı modern Java'nın Pattern Matching gücüyle hem okunabilir hem de kusursuz olur:

```java
package com.example.billing.refund;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.time.Instant;
import java.util.UUID;

@Service
public class RefundService {

    private final RefundRepository refundRepository;
    private final PaymentRepository paymentRepository;
    private final PaymentGatewayClient gatewayClient;

    public RefundService(RefundRepository refundRepository,
                         PaymentRepository paymentRepository,
                         PaymentGatewayClient gatewayClient) {
        this.refundRepository = refundRepository;
        this.paymentRepository = paymentRepository;
        this.gatewayClient = gatewayClient;
    }

    @Transactional
    public RefundResult process(RefundCommand command) {
        // Idempotency kontrolü: DB seviyesinde unique constraint ile desteklenir
        var existing = refundRepository.findByIdempotencyKey(command.idempotencyKey());
        if (existing.isPresent()) {
            return new RefundResult.AlreadyProcessed(existing.get().getId());
        }

        var payment = paymentRepository.findByIdForUpdate(command.paymentId()).orElse(null);
        if (payment == null) {
            return new RefundResult.Rejected("PAYMENT_NOT_FOUND", "Ödeme kaydı bulunamadı");
        }
        if (!payment.isSettled() || command.amount().compareTo(payment.getAmount()) > 0) {
            return new RefundResult.Rejected("INVALID_STATE", "İade koşulları sağlanmıyor");
        }

        UUID externalRefundId = gatewayClient.refund(payment.getExternalRef(), command.amount());
        refundRepository.save(RefundEntity.of(externalRefundId, command));
        return new RefundResult.Approved(externalRefundId, Instant.now());
    }
}
```

Controller katmanında da `switch` ifadesi ile tüm `RefundResult` dalları derleme zamanında zorunlu olarak ele alınır; ajan bir durumu unutsa bile `javac` anında yakalar:

```java
return switch (refundService.process(command)) {
    case RefundResult.Approved(var id, var at) -> ResponseEntity.ok(Map.of("refundId", id, "at", at));
    case RefundResult.AlreadyProcessed(var id) -> ResponseEntity.ok(Map.of("refundId", id, "idempotent", true));
    case RefundResult.Rejected(var code, var msg) -> ResponseEntity.unprocessableEntity().body(Map.of("code", code, "message", msg));
};
```

> **Mühendis Notu:** Ajanlar testleri geçirmek için bazen "yaratıcı" kestirmelere sapabilir — örneğin zor bir entegrasyon testini düzeltmek yerine mock'u gevşetebilir veya `@Disabled` ekleyebilir. Bu yüzden PR incelemesinde ilk bakacağınız yer üretim kodu değil, **test dosyalarındaki değişiklikler (diff)** olmalıdır. Gerçek PostgreSQL çalıştıran Testcontainers testleri, ajanın hile yapmasını neredeyse imkânsız kılar.

## Sık Yapılan Hatalar ve Tuzaklar

Ajanik kodlamaya yeni geçen ekiplerin neredeyse tamamı ilk ayda şu dört duvara toslar:

1. **Tek Promptta Destan Yazdırmak:** Ajanın önüne "Tüm sipariş, faturalama ve bildirim modüllerini tek seferde kodla" derseniz, bağlam penceresi doldukça mimari tutarlılık erir. İşi her zaman tek bir PR'a sığacak **dikey dilimlere (vertical slices)** bölün.
2. **Fonksiyonel Olmayan Gereksinimleri (NFR) Unutmak:** Spec'te Virtual Threads kullanımını, `@Transactional` sınırlarını, PII maskelemeyi veya EU AI Act kapsamındaki denetim kaydı (audit log) gereksinimini belirtmezseniz, ajan en hızlı çalışan ama üretimde patlayan yolu seçer.
3. **Ajanın Kendi Hatasını Doğrulayan Testler (Tautological Tests):** Hem kodu hem testi aynı anda sıfırdan ajana yazdırırsanız, ajan kendi yazdığı bug'ı "beklenen davranış" olarak test edebilir. Kritik kabul testlerini ya siz yazın ya da önce spec'ten testleri üretip onaylayın, kodu sonra yazdırın.
4. **Kontrolsüz MCP Yetkileri:** Kodlama ajanına MCP üzerinden canlı (production) veritabanı veya yazma yetkili bulut araçları bağlamak, stajyere ilk gün `DROP DATABASE` şifresi vermek gibidir. Ajanlar her zaman **en az yetki (least privilege)** ilkesiyle, izole geliştirme ortamlarında çalışmalıdır.

## Özet ve Altın Kurallar

- **Kod üretimi artık darboğaz değil; netlik darboğazdır.** Ajanik kodlamada kalite, doğrudan spesifikasyonun keskinliğiyle orantılıdır.
- **Spec-Driven Development, vibe coding'in panzehiridir.** Değişmezleri (`invariants`), sınırları (`non_goals`) ve kabul kriterlerini koddan önce yazın.
- **Derleyiciyi en sadık denetçiniz yapın.** Java'nın `record`, `sealed interface` ve exhaustive `switch` yapılarıyla spec'i çalıştırılabilir kontratlara dönüştürün.
- **Geri bildirim döngüsünü otomatize edin.** Testcontainers, ArchUnit ve statik analiz araçları ajanın kendi kendini düzeltmesini sağlayan gerçek bariyerlerdir.

## Pratik Görev

Mevcut bir Spring Boot 3.4+ projenizde (veya sıfırdan açacağınız küçük bir serviste) **"Randevu İptali (CancelAppointment)"** özelliği için şu üç adımı sırayla uygulayın:

1. Proje kökünde `specs/cancel-appointment.yaml` adında, en fazla 30 satırlık bir teknik spec yazın (`invariants`, `non_goals` ve "seansa 24 saatten az kaldıysa iptal ücreti uygulanır" kuralını mutlaka ekleyin).
2. `CancelAppointmentCommand` (`record`) ve `CancelAppointmentResult` (`sealed interface`) tiplerini **kendiniz** yazın.
3. Kullandığınız kodlama ajanına bu spec'i ve tip kontratlarını vererek servis implementasyonunu ve gerçek PostgreSQL kullanan bir Testcontainers testini ürettirin. Ajanın kaç iterasyonda tüm testleri yeşile çevirdiğini ve sizin spec'te unuttuğunuz hangi edge-case'i fark ettiğini not alın.

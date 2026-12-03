# Bölüm 19 — Ders 1: Güvenlik Zihniyeti ve Tehdit Modelleme (STRIDE ile Tasarım Aşamasında Güvenlik)

Cuma günü saat 16:30. Ekip haftalardır üzerinde çalıştığı yeni "Hızlı İade" özelliğini canlıya alıyor. Unit testler yemyeşil, Testcontainers ile yazılan entegrasyon testleri tıkır tıkır geçmiş, kod incelemesi iki onay almış. Pazartesi sabahı finans ekibinden gelen Slack mesajıyla kahveniz boğazınızda kalıyor: Bir kullanıcı, kendi sipariş ID'si yerine ardışık başka sipariş numaralarını göndererek başkalarının siparişlerini kendi cüzdanına iade etmiş. Üstelik bunu saniyede 40 istekle yapan küçük bir betikle başarmış.

Sorun neydi? Kodda sözdizimi hatası yoktu. Sorun, ekibin tasarım masasında şu basit soruyu hiç sormamasıydı: *"Kötü niyetli biri bu akışı nasıl istismar eder?"*

Güvenliği proje bittikten sonra pentest ekibine havale etmek, binayı bitirip perdeleri astıktan sonra "Bir de deprem yönetmeliğine bakalım" demeye benzer. 2027'nin yazılım dünyasında —özellikle Agentic Coding araçlarının dakikalar içinde yüzlerce satır kod ürettiği ve servislerin MCP (Model Context Protocol) üzerinden dış araçlarla konuştuğu bir çağda— güvenliği sonradan yamalayarak ayakta kalamazsınız. Bu derste, tek satır kod yazmadan önce saldırgan gibi düşünmeyi ve **STRIDE** ile tasarım aşamasında zırh örmeyi öğreneceğiz.

## Güvenlik Bir Özellik Değil, Bir Zihniyettir

Çoğu ekip güvenliği Jira'daki bir "epic" ya da yayın öncesi atılan bir onay kutusu sanır. Oysa güvenlik, performans ve gözlemlenebilirlik gibi sistemin DNA'sına işlenen bir mimari niteliktir. 2027'de "Shift-Left" (güvenliği geliştirme döngüsünün en soluna, yani tasarım aşamasına çekmek) artık bir moda sözcük değil, hayatta kalma refleksidir.

Özellikle yapay zekâ destekli kodlama ajanları (coding agents) ile geliştirme hızı katlandıkça yeni bir gerçekle yüzleştik: Yapay zekâ "mutlu yolu" (happy path) harika yazar ama sizin iş kurallarınıza özgü yetkilendirme sınırlarını veya kötüye kullanım senaryolarını kendiliğinden varsaymaz. Mimari güvenlik zihniyeti dört temel sütun üzerinde durur:

- **En Az Yetki (Least Privilege):** Bir kullanıcı, servis veya AI ajanı yalnızca işini yapmak için kesinlikle gereken en dar yetkiye sahip olmalıdır.
- **Derinlemesine Savunma (Defense in Depth):** Tek bir kapı kilidine güvenmeyin. API Gateway yetki kontrolü yapsa bile Spring Boot servisiniz kendi yetki ve veri sahipliği kontrolünü yine yapmalıdır.
- **Hata Anında Kapalı Kal (Fail-Closed):** Yetkilendirme servisi zaman aşımına uğrarsa veya beklenmeyen bir istisna fırlarsa, varsayılan karar her zaman **erişimi reddetmek** olmalıdır.
- **Örtük Güven Yoktur (Zero Implicit Trust):** "Bu istek iç ağdan geliyor, güvenlidir" cümlesi modern bulut mimarilerinde en pahalı efsanedir.

> **Altın Kural:** Bir sistemin güvenliği, en zayıf varsayımınız kadardır. "Kullanıcı arayüzünde o butonu gizledik, oraya kimse istek atamaz" dediğiniz an, saldırgan `curl` ile kapıyı çalmaya başlamıştır.

## Güven Sınırlarını Çizmek: Veri Akış Diyagramı (DFD)

Tehdit modellemesine başlamadan önce neyi koruduğunuzu görmeniz gerekir. Bunun en pratik yolu, beyaz tahtada (veya bir ADR belgesinde) 10 dakikada çizebileceğiniz bir **Veri Akış Diyagramı (Data Flow Diagram — DFD)** oluşturmaktır.

DFD'de bizi asıl ilgilendiren şey kutular değil, **güven sınırlarıdır (Trust Boundaries)**. Bir verinin veya isteğin bir güven bölgesinden diğerine geçtiği her çizgi, potansiyel bir saldırı yüzeyidir. 2027'de tipik bir Spring Boot 4.0 + Spring AI servisinin güven sınırlarına bakalım:

```text
[İstemci: Web / Mobil]
        |  (1) HTTPS / HTTP/3 + JWT / Passkey
========|============== GÜVEN SINIRI 1: İnternet -> Edge ==============
        v
[API Gateway / WAF]  ---> (Rate Limit, TLS Termination, Token Doğrulama)
        |  (2) mTLS + İletilen Kimlik Bağlamı
========|============== GÜVEN SINIRI 2: Edge -> İç Servisler ==========
        v
[Spring Boot Servisi]
   ├── REST Controller & Spring Security
   ├── Domain Logic (Java 25 Records & Sealed Types)
   └── Spring AI / MCP Client
        |                              |
        | (3) SQL (JDBC/R2DBC)         | (4) MCP Tool / Harici LLM API
========|==============================|=== GÜVEN SINIRI 3: Veri & Dış Dünya
        v                              v
[PostgreSQL + pgvector]        [Harici Ödeme / AI Sağlayıcı]
```

Bu diyagrama baktığınızda saldırı noktaları hemen parlar: **(1)** numaralı geçişte sahte kimlik ve manipüle edilmiş payload riski vardır. **(2)** numaralı geçişte iç ağda yetki yükseltme riski doğar. **(4)** numaralı geçişte ise 2027'nin en sıcak tehdidi olan prompt injection ile yetkisiz MCP aracı (tool) çağrısı riski pusuda bekler.

## STRIDE ile Tasarım Aşamasında Tehdit Modelleme

Tehdit modelleme, Adam Shostack'ın meşhur dört sorusuna sistematik yanıt arama sanatıdır:

1. Ne inşa ediyoruz? (DFD)
2. Neler ters gidebilir? (**STRIDE**)
3. Bunlara karşı ne yapacağız? (Mimari ve kod kontrolleri)
4. Yeterince iyi iş çıkardık mı? (Doğrulama ve test)

İkinci soruyu rastgele beyin fırtınasıyla değil, Microsoft'un geliştirdiği ve hâlâ endüstri standardı olan **STRIDE** çerçevesiyle yanıtlarız. Her harf bir tehdit kategorisini temsil eder:

| Harf | Tehdit Kategorisi | İhlal Edilen İlke | 2027 Gerçek Hayat Örneği | Spring Boot / Java Karşı Önlemi |
| :--- | :--- | :--- | :--- | :--- |
| **S** | **Spoofing** (Kimlik Taklidi) | Kimlik Doğrulama | Çalınmış oturum token'ı veya sahte webhook imzası ile başka kullanıcı/sistem gibi davranma | OAuth 2.1, Passkeys, webhook HMAC imza doğrulaması (Ders 2'de detaylandıracağız) |
| **T** | **Tampering** (Veri Kurcalama) | Bütünlük | İade tutarını veya sipariş durumunu API gövdesinde manipüle etme | Değişmez Java `record` tipleri, Bean Validation, sunucu taraflı fiyat/tutar hesaplama |
| **R** | **Repudiation** (İnkâr Etme) | İnkâr Edilemezlik | Bir yöneticinin veya AI ajanının yaptığı kritik iade işleminin kimin tarafından yapıldığının kanıtlanamaması | Değiştirilemez (append-only) denetim günlüğü (audit log), OpenTelemetry trace ID bağlama |
| **I** | **Information Disclosure** (Bilgi İfşası) | Gizlilik | Hata mesajlarında SQL sorgusu/stack trace sızdırma veya vektör DB'den (pgvector) başka kiracının verisini döndürme | RFC 9457 `ProblemDetail` ile güvenli hata yanıtları, satır düzeyi izolasyon, AES-GCM şifreleme |
| **D** | **Denial of Service** (Hizmet Engelleme) | Erişilebilirlik | Pahalı bir AI özetleme veya raporlama uç noktasına saniyede binlerce istek atarak kaynakları tüketme | Resilience4j RateLimiter, API Gateway kota yönetimi, Virtual Threads + zaman aşımları |
| **E** | **Elevation of Privilege** (Yetki Yükseltme) | Yetkilendirme | Standart kullanıcının `/api/admin/refunds` uç noktasına veya başka müşterinin kaydına erişmesi (IDOR) | Spring Security `@PreAuthorize`, kaynak sahipliği kontrolü, fail-closed varsayılanlar |

> **Mühendis Notu:** Tehdit modelleme, yılda bir kez yazılıp Confluence'ın tozlu raflarına kaldırılan 40 sayfalık bir Word belgesi değildir. Her yeni özellik tasarımında (RFC / ADR aşamasında) ekiple yapılan **30 dakikalık canlı bir oturumdur**. Kısa, tekrarlanabilir ve koda doğrudan bağlanan modelleme her zaman kazanır.

## Tehdit Modelini Koda Dönüştürmek: Java & Spring Boot Pratiği

Beyaz tahtada kalan tehdit modeli yalnızca güzel bir duvar süsüdür. STRIDE analizinden çıkan her bulgu, doğrudan koda bir **mimari bariyer** olarak yansımalıdır.

Girişteki "Hızlı İade" hikâyemizi hatırlayalım. STRIDE analizimiz üç kritik tehdit çıkardı: **Tampering** (negatif veya aşırı tutar gönderme), **Elevation of Privilege** (başkasının siparişini iade etme) ve **Repudiation** (iadeyi kimin tetiklediğinin izinin silinmesi). Modern Java (21–25 LTS) ve Spring Boot 3.4+/4.0 ile bu tehditleri tasarım düzeyinde nasıl kapattığımıza bakalım:

```java
package com.example.billing.refund;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

// 1. TAMPERING SAVUNMASI: Geçersiz durumun (invalid state) bellekte bile oluşmasını engelle
public record RefundCommand(UUID orderId, UUID requesterId, BigDecimal requestedAmount, String reason) {
    public RefundCommand {
        if (orderId == null || requesterId == null) {
            throw new IllegalArgumentException("Sipariş ve talep sahibi kimliği zorunludur.");
        }
        if (requestedAmount == null || requestedAmount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("İade tutarı sıfırdan büyük olmalıdır.");
        }
        if (reason == null || reason.isBlank() || reason.length() > 250) {
            throw new IllegalArgumentException("Geçerli bir iade nedeni belirtilmelidir.");
        }
    }
}

// 2. REPUDIATION SAVUNMASI: Kapalı (sealed) denetim olayları ile inkâr edilemez iz bırak
public sealed interface SecurityAuditEvent permits RefundApprovedEvent, RefundDeniedEvent {
    UUID actorId();
    UUID resourceId();
    Instant occurredAt();
}

public record RefundApprovedEvent(UUID actorId, UUID resourceId, BigDecimal amount, Instant occurredAt)
        implements SecurityAuditEvent {}

public record RefundDeniedEvent(UUID actorId, UUID resourceId, String denialReason, Instant occurredAt)
        implements SecurityAuditEvent {}
```

Şimdi de servis katmanında **Elevation of Privilege** (yetki yükseltme) ve **Fail-Closed** prensiplerini Spring Security ve olay yayımlama ile nasıl birleştirdiğimize bakalım:

```java
package com.example.billing.refund;

import org.springframework.context.ApplicationEventPublisher;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.Instant;

@Service
public class RefundService {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;
    private final ApplicationEventPublisher auditPublisher;

    public RefundService(OrderRepository orderRepository,
                         PaymentGateway paymentGateway,
                         ApplicationEventPublisher auditPublisher) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
        this.auditPublisher = auditPublisher;
    }

    @Transactional
    @PreAuthorize("hasAuthority('SCOPE_refund:write')")
    public RefundReceipt processRefund(RefundCommand command) {
        Order order = orderRepository.findById(command.orderId())
                .orElseThrow(() -> new AccessDeniedException("Erişim reddedildi."));

        // 3. ELEVATION OF PRIVILEGE & IDOR SAVUNMASI: Sahiplik kontrolü (Fail-Closed)
        if (!order.ownerId().equals(command.requesterId())) {
            auditPublisher.publishEvent(new RefundDeniedEvent(
                    command.requesterId(), command.orderId(), "OWNERSHIP_MISMATCH", Instant.now()));
            throw new AccessDeniedException("Bu sipariş üzerinde işlem yetkiniz yok.");
        }

        // Tutarın orijinal siparişi aşmadığını sunucu tarafında doğrula (Tampering)
        if (command.requestedAmount().compareTo(order.refundableBalance()) > 0) {
            auditPublisher.publishEvent(new RefundDeniedEvent(
                    command.requesterId(), command.orderId(), "AMOUNT_EXCEEDED", Instant.now()));
            throw new IllegalArgumentException("İade tutarı kalan bakiyeyi aşamaz.");
        }

        RefundReceipt receipt = paymentGateway.refund(order.id(), command.requestedAmount());

        // 4. REPUDIATION SAVUNMASI: Başarılı kritik aksiyonun denetim kaydı
        auditPublisher.publishEvent(new RefundApprovedEvent(
                command.requesterId(), order.id(), command.requestedAmount(), Instant.now()));

        return receipt;
    }
}
```

Buradaki küçük ama hayati bir ayrıntıya dikkat edin: Sipariş bulunamadığında `"Sipariş bulunamadı"` yerine bilinçli olarak genel bir `AccessDeniedException` fırlattık. Böylece **Information Disclosure** tehdidini (saldırganın hangi UUID'lerin sistemde var olduğunu yoklamasını) daha kaynağında kestik.

## Gerçek Hayatta Ne Zaman Patlar?

Tehdit modelleme kâğıt üzerinde harika görünür ama üretim ortamında ekiplerin en sık düştüğü dört tuzak vardır:

1. **"İç Mikroservislere Güveniyoruz" Yanılgısı:** Bir servis dış dünyaya kapalı diye doğrulama ve yetkilendirme atlanır. Oysa saldırgan başka bir servisteki SSRF açığı veya ele geçirilmiş bir konteyner üzerinden iç ağa sızdığında, korumasız tüm servisler domino taşı gibi devrilir.
2. **Fail-Open Hata Yönetimi:** Bir geliştirici, Redis tabanlı rate limiter veya yetki önbelleği hata verdiğinde "kullanıcı mağdur olmasın" diyerek `catch (Exception e) { return true; }` yazar. Saldırganın yapması gereken tek şey o önbelleği yormak ve kapıların sonuna kadar açılmasını izlemektir.
3. **Agentic Coding Körlüğü:** 2027'de AI kodlama ajanları yeni bir REST controller'ı saniyeler içinde yazar. Ancak ajana tehdit modelinizi (hangi rol, hangi sahiplik kontrolü, hangi hız limiti) bağlam olarak vermezseniz, ürettiği kod çalışır ama kapısı kilitli olmaz.
4. **Tek Seferlik Modelleme:** Mimariye altı ay sonra yeni bir Spring AI / MCP entegrasyonu veya webhook eklenir ama tehdit modeli güncellenmez. Yeni açılan güven sınırı, eski analizde görünmediği için kör nokta olarak kalır.

## Özet ve Altın Kurallar

- **Güvenlik tasarımda başlar:** Kod yazıldıktan sonra güvenlik eklemek pahalı, kırılgan ve yetersizdir; her RFC ve mimari kararda 30 dakikalık tehdit modelleme yapın.
- **Güven sınırlarını görünür kılın:** Basit bir DFD çizin ve bir güven sınırını aşan her oku düşmanca kabul edin.
- **STRIDE'ı koda bağlayın:** Her STRIDE bulgusu bir tip kısıtına (`record`), yetki kuralına (`@PreAuthorize`), hız limitine veya denetim olayına dönüşmelidir.
- **Daima Fail-Closed kalın:** Belirsizlik, zaman aşımı veya beklenmeyen hata anında varsayılan yanıt her zaman "Reddet" olmalıdır.

## Pratik Görev

Şu an üzerinde çalıştığınız projeden (veya hayali bir e-ticaret destek asistanından) kritik bir uç nokta seçin — örneğin *"Kullanıcının doğal dilde yazdığı destek talebine göre MCP aracı çağırarak abonelik iptali veya indirim tanımlayan"* bir Spring Boot uç noktası.

1. Bu akışın **Veri Akış Diyagramını (DFD)** çizin ve en az iki **güven sınırı** işaretleyin.
2. **STRIDE**'ın her bir harfi için bu uç noktaya özgü 1 somut saldırı senaryosu yazın (toplam 6 tehdit).
3. Belirlediğiniz tehditlerden en az ikisi için (örneğin *Tampering* ve *Elevation of Privilege*) modern Java `record` doğrulaması ve Spring Security `@PreAuthorize` içeren savunma kodunu yazıp bir birim testiyle reddedilme (fail-closed) davranışını doğrulayın.

Bir sonraki derste, STRIDE'ın ilk ve son harfleri olan **Spoofing** ve **Elevation of Privilege** cephelerini derinlemesine kapatacak; OAuth 2.1, OIDC, Passkeys ve Spring Security mimarisini masaya yatıracağız.

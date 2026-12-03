# Bölüm 20 — Ders 2: Denetim İzleri (Audit Logging), Veri Maskeleme ve Unutulma Hakkı

Bir e-ticaret şirketinde müşteri temsilcisi, meraktan ünlü bir futbolcunun adresini ve sipariş geçmişini açıp ekran görüntüsü alıyor. Ertesi gün haber sitelerinde manşet patlıyor, KVKK Kurumu kapıyı çalıyor ve ilk soru geliyor: *"Bu kayda son 90 günde kimler erişti?"*

Mühendislik ekibi loglara koşuyor. Uygulama logları 7 günlük retention ile silinmiş, veritabanında sadece `updated_at` kolonu var — yani **kimin okuduğuna (READ)** dair tek bir iz bile yok. İşte o an, "biz zaten `created_by` tutuyoruz" cümlesinin hukuk önünde hiçbir şey ifade etmediğini acı yoldan öğreniyorsunuz.

Ders 1'de veriyi toplamadan önce nasıl küçülteceğimizi ve AES-256-GCM ile nasıl şifreleyeceğimizi gördük. Şimdi ikinci savunma hattına geçiyoruz: **O veriye kimlerin dokunduğunu kanıtlamak (Audit Logging), yetkisiz gözlerden gizlemek (Veri Maskeleme) ve kullanıcı "beni sil" dediğinde gerçekten yok edebilmek (Unutulma Hakkı).**

---

## Denetim İzleri (Audit Logging): "Kim, Neye, Ne Zaman Baktı?"

Uygulama logları (`log.info(...)`) mühendisler içindir; hata ayıklamak için yazılır, gürültülüdür ve kısa ömürlüdür. **Denetim izleri (Audit Logs)** ise güvenlik, hukuk ve adli bilişim içindir. Yapılandırılmış, değiştirilemez (append-only) ve yıllarca (örneğin sağlık ve finans regülasyonlarında 2 ila 10 yıl) saklanabilir olmalıdır.

İyi bir audit kaydı şu 5 soruya net cevap verir: **Aktör** (kim?), **Aksiyon** (ne yaptı — READ, EXPORT, UPDATE, DELETE?), **Hedef** (hangi entity ve ID?), **Zaman** (UTC Instant) ve **Bağlam** (IP hash, correlation/trace ID, sonuç: SUCCESS/DENIED).

Spring Boot 3.4+/4.0'da bunu iş mantığını kirletmeden **özel bir anotasyon + Spring AOP + Spring Modulith/ApplicationEvent** ile kurmak en temiz yoldur:

```java
package com.bible.privacy.audit;

import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Audited {
    String action();       // Örn: "CLINICAL_NOTE_READ", "USER_DATA_EXPORT"
    String targetEntity(); // Örn: "ClientProfile"
}
```

```java
package com.bible.privacy.audit;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;

import java.time.Instant;
import java.util.UUID;

public record AuditTrailEvent(
    UUID eventId,
    String actorId,
    String action,
    String targetEntity,
    String targetId,
    String outcome,
    Instant occurredAt
) {}

@Aspect
@Component
public class AuditAspect {

    private final ApplicationEventPublisher publisher;

    public AuditAspect(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    @Around("@annotation(audited) && args(targetId,..)")
    public Object recordAccess(ProceedingJoinPoint pjp, Audited audited, UUID targetId) throws Throwable {
        String actor = SecurityContextHolder.getContext().getAuthentication().getName();
        String outcome = "SUCCESS";
        try {
            return pjp.proceed();
        } catch (Throwable ex) {
            outcome = "DENIED_OR_ERROR:" + ex.getClass().getSimpleName();
            throw ex;
        } finally {
            publisher.publishEvent(new AuditTrailEvent(
                UUID.randomUUID(), actor, audited.action(),
                audited.targetEntity(), targetId.toString(), outcome, Instant.now()
            ));
        }
    }
}
```

> **Mühendis Notu:** Audit kayıtlarını asla kullanıcıların veya normal uygulama rolünün `UPDATE`/`DELETE` yetkisi olan bir tabloya yazmayın. PostgreSQL'de `audit_logs` tablosuna uygulama kullanıcısı için sadece `INSERT` ve `SELECT` izni verin. Daha da iyisi, her satırda bir önceki satırın SHA-256 özetini (`previous_hash`) tutarak **tamper-evident (değiştirildiği anlaşılabilen)** bir zincir kurun.

---

## Veri Maskeleme: Logları ve API Yanıtlarını Temiz Tutmak

Ders 1'de Lombok `@ToString` ile hassas verinin loglara nasıl sızabileceğinden bahsetmiştik. Veri maskeleme (Data Masking), veriyi tamamen yok etmeden insan gözüne veya alt sistemlere sadece gerekli kısmını göstermektir: `ali.yilmaz@example.com` yerine `a***z@example.com`, kart numarası yerine `**** **** **** 4242`.

Maskeleme iki yerde kritik rol oynar:
1. **API / UI Katmanı (Dynamic Data Masking):** Destek ekibi kullanıcının telefonunun sadece son 4 hanesini görmeli; tam numaraya ihtiyacı yok.
2. **Gözlemlenebilirlik Katmanı (Log & Trace Sanitization):** OpenTelemetry span attribute'larına, Micrometer tag'lerine veya JSON loglara PII düşmesi engellenmeli.

Jackson 2.x/3.x ile Spring Boot'ta bildirimsel (declarative) bir `@Masked` serializer yazmak şaşırtıcı derecede basittir:

```java
package com.bible.privacy.masking;

import com.fasterxml.jackson.annotation.JacksonAnnotationsInside;
import com.fasterxml.jackson.core.JsonGenerator;
import com.fasterxml.jackson.databind.JsonSerializer;
import com.fasterxml.jackson.databind.SerializerProvider;
import com.fasterxml.jackson.databind.annotation.JsonSerialize;

import java.io.IOException;
import java.lang.annotation.*;

@Target({ElementType.FIELD, ElementType.RECORD_COMPONENT})
@Retention(RetentionPolicy.RUNTIME)
@JacksonAnnotationsInside
@JsonSerialize(using = PiiMaskingSerializer.class)
public @interface Masked {}

class PiiMaskingSerializer extends JsonSerializer<String> {
    @Override
    public void serialize(String value, JsonGenerator gen, SerializerProvider serializers) throws IOException {
        if (value == null || value.length() <= 4) {
            gen.writeString("****");
            return;
        }
        String visibleTail = value.substring(value.length() - 4);
        gen.writeString("*".repeat(value.length() - 4) + visibleTail);
    }
}

// Kullanımı — Java Record üzerinde tek anotasyon:
public record SupportTicketUserDto(
    String fullName,
    @Masked String phoneNumber, // JSON çıktısı: "*******4821"
    @Masked String nationalId   // JSON çıktısı: "*******9012"
) {}
```

Logback veya Log4j2 tarafında ise regex tabanlı bir `MaskingPatternLayout` (veya OpenTelemetry Collector'daki `redaction` processor'ı) ekleyerek, bir geliştirici yanlışlıkla T.C. kimlik no veya e-posta loglasa bile merkeze ulaşmadan `***REDACTED***` şeklinde temizlenmesini sağlayabilirsiniz.

---

## Unutulma Hakkı (Right to be Forgotten): Backup'lardaki Hayalet Veri Sorunu

GDPR Madde 17 ve KVKK Madde 7 kullanıcıya şunu deme hakkı verir: *"Artık seninle çalışmak istemiyorum, tüm kişisel verilerimi sil."*

Yeni mezun bir mühendis hemen `DELETE FROM users WHERE id = ?` yazar ve eve gider. Ertesi gün üç şey birden patlar:
1. **Foreign Key Kıyameti:** Kullanıcının 50 tane faturası vardır; mali mevzuat faturaları 10 yıl saklamanızı zorunlu kılar, `DELETE` ya patlar ya da yasal faturaları siler!
2. **Event Store & Kafka:** Kafka topic'lerinde ve audit loglarında o kullanıcının adı hâlâ duruyordur.
3. **Cold Backup'lar:** 3 hafta önceki PostgreSQL snapshot'ı S3 Glacier'da duruyor. Bir felaket kurtarma (DR) anında o backup'ı geri yüklerseniz, "sildiğiniz" kullanıcı zombi gibi geri dirilir!

İşte bu yüzden 2027'de silme stratejileri tek tip değildir. İhtiyaca göre doğru stratejiyi seçmek gerekir:

| Strateji | Nasıl Çalışır? | Backup & Event Store Uyumu | Yasal Saklama (Fatura/Sağlık) |
|---|---|---|---|
| **Hard Delete** | Satırı `DELETE` ile fiziksel olarak siler | ❌ Backup geri yüklenince veri döner | ❌ İlişkisel bütünlüğü ve yasal kayıtları bozar |
| **Soft Delete** | `deleted_at` kolonu doldurulur | ❌ Veri hâlâ plaintext durur (silme sayılmaz!) | ✅ İlişkileri korur ama KVKK/GDPR için yetersiz |
| **Anonimleştirme** | PII alanları geri dönülemez şekilde ezilir | ⚠️ Backup'ta eski hâli kalır | ✅ İstatistik ve faturalar bozulmadan korunur |
| **Crypto-Shredding** | Kullanıcıya özel şifreleme anahtarı (DEK) imha edilir | ✅ Backup & Kafka'daki veri kalıcı çöp olur | ✅ En temiz ve denetim dostu modern mimari |

### Crypto-Shredding (Kriptografik İmha) Nasıl Çalışır?

Prensip dahicedir: Her kullanıcının (veya tenant'ın) KMS/Vault içinde kendine ait bir **Data Encryption Key (DEK)** anahtarı vardır. Kullanıcının veritabanındaki, Kafka event'lerindeki ve backup'larındaki tüm PII alanları **o kullanıcının DEK'i ile** şifrelenir.

```text
[Kullanıcı "Beni Sil" Talebi]
             │
             ▼
[Erasure Orchestrator]
   ├──► 1. Yasal bekleme süresi (örn. 30 gün) & fatura kontrolü
   ├──► 2. PostgreSQL: PII alanlarını anonimleştir (email -> "anon-<uuid>@deleted.local")
   ├──► 3. Key Vault / KMS: Kullanıcı DEK'ini KALICI SİL (Crypto-Shred!)
   │         └─► S3 Backup'ları, Kafka logları, eski snapshot'lar
   │             artık matematiksel olarak ÇÖZÜLEMEZ!
   └──► 4. Audit Log: "USER_ERASURE_COMPLETED" (PII içermeden) kaydet
```

> **Altın Kural:** "Soft delete" (`is_deleted = true`) bir Unutulma Hakkı çözümü değildir! Denetçiye "kullanıcı görmüyor ama bizde hâlâ duruyor" derseniz ağır idari para cezası yersiniz. Gerçek çözüm, **Anonimleştirme + Crypto-Shredding** kombinasyonudur.

Spring Boot'ta bu süreci tek bir atomik akışta yürüten bir `AccountErasureService` örneği:

```java
package com.bible.privacy.erasure;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.Instant;
import java.util.UUID;

@Service
public class AccountErasureService {

    private final UserRepository userRepository;
    private final UserKeyManagementService kms;
    private final AuditService auditService;

    public AccountErasureService(UserRepository userRepository,
                                 UserKeyManagementService kms,
                                 AuditService auditService) {
        this.userRepository = userRepository;
        this.kms = kms;
        this.auditService = auditService;
    }

    @Transactional
    public void executeRightToBeForgotten(UUID userId, String requestedBy) {
        UserEntity user = userRepository.findById(userId)
            .orElseThrow(() -> new UserNotFoundException(userId));

        // 1. Kişisel tanımlayıcıları geri döndürülemez biçimde anonimleştir
        //    (Fatura/sipariş foreign key ilişkileri ve analitik sayılar bozulmaz)
        String anonToken = "anon-" + UUID.randomUUID();
        user.setDisplayName("Silinmiş Kullanıcı");
        user.setEmail(anonToken + "@erased.invalid");
        user.setPhoneNumber(null);
        user.setClinicalNotes(null);
        user.setErasedAt(Instant.now());
        userRepository.save(user);

        // 2. Crypto-Shredding: Kullanıcıya ait DEK'i KMS/Vault üzerinden yok et.
        //    Böylece cold backup'larda ve Kafka event'lerinde kalan şifreli blob'lar
        //    kalıcı olarak okunamaz hâle gelir.
        kms.destroyUserKey(userId);

        // 3. Yasal kanıt: Silme işlemini PII içermeden denetim izine yaz
        auditService.recordSystemEvent("USER_ERASURE_COMPLETED", "User", userId, requestedBy);
    }
}
```

---

## Gerçek Hayatta Ne Zaman Patlar? (Sık Yapılan Hatalar ve Tuzaklar)

1. **Audit Logunun Kendisinin PII Çöplüğüne Dönmesi:** "Değişiklik öncesi ve sonrası tüm JSON'ı audit tablosuna basayım" derseniz, kullanıcı silindikten sonra tüm özel verisi `audit_logs` tablosunda açık metin olarak yaşamaya devam eder! Audit logu **verinin kendisini değil**, sadece hangi alanın değiştiğini (`changedFields: ["phoneNumber"]`) ve ID'sini tutmalıdır.
2. **Audit Kaydını Ana Transaction İçinde Senkron Yazıp Performansı Öldürmek:** Her `GET` isteğinde ana veritabanına ağır bir audit insert'ü yapmak yüksek trafikte DB kilitlenmesine yol açar. Java 21–25 Virtual Threads + `@Async` veya ayrı bir Kafka topic'i / transactional outbox ile audit yazımını ana akıştan ayırın (ancak güvenlik-kritik işlemlerde kayıp olmaması için outbox garantisini koruyun).
3. **Arama Motorlarını ve Cache'leri Unutmak:** PostgreSQL'den kullanıcıyı anonimleştirdiniz ama Redis cache'inde, Elasticsearch/OpenSearch indeksinde veya `pgvector` embedding tablosunda kullanıcının adı ve metinleri hâlâ duruyor! Unutulma akışı, event-driven olarak tüm alt sistemlere (`UserErasedEvent`) yayılmalıdır.
4. **Hukuki Saklama Çakışmasını Görmezden Gelmek:** Kullanıcı "her şeyimi sil" dediğinde vergi mevzuatı gereği saklanması gereken fatura kayıtlarını silerseniz, bu kez Maliye'den ceza yersiniz. Kişisel profil verisi ile yasal saklama zorunluluğu olan mali/klinik kayıtları mimari olarak baştan ayırın.

---

## Özet ve Altın Kurallar

- **Okuma erişimini de denetle:** Hassas veride sadece `UPDATE`/`DELETE` değil, `READ` ve `EXPORT` işlemleri de değiştirilemez (append-only) audit loglarına yazılmalıdır.
- **Maskeleme varsayılan olsun:** Destek ekranlarında `@Masked` DTO'lar, log ve OpenTelemetry pipeline'larında otomatik PII temizleme (redaction) kullan.
- **Soft delete unutulma hakkı değildir:** Gerçek silme için ilişkileri koruyan **Anonimleştirme** ve backup/event store'daki kopyaları çöp eden **Crypto-Shredding** uygula.
- **Silme işlemini dağıtık düşün:** `UserErasedEvent` ile Redis, arama motorları, analitik depoları ve vektör veritabanlarındaki tüm kopyaları temizle.

---

## Pratik Görev

Ders 1'de oluşturduğunuz `ClientProfileEntity` servisine aşağıdaki üç yeteneği ekleyin:

1. `getClientClinicalNotes(UUID clientId)` metodunu `@Audited(action = "CLINICAL_NOTE_READ", targetEntity = "ClientProfile")` ile işaretleyin ve erişimleri `audit_logs` tablosuna (bir önceki kaydın SHA-256 özetiyle zincirlenmiş şekilde) kaydedin.
2. Destek ekibi için bir `SupportClientView` record'ı oluşturup `email` ve `phoneNumber` alanlarına `@Masked` anotasyonu uygulayın; MockMvc testi ile JSON çıktısının maskeli döndüğünü doğrulayın.
3. `AccountErasureService` içinde bir `UserErasedEvent` yayınlayın ve `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` ile bu kullanıcının sahte bir cache/search deposundan da temizlendiğini test edin.

Bir sonraki derste, gizlilikten yapay zekâ çağına geçiyoruz: **AI Regülasyonları (EU AI Act) ve Algoritmik Şeffaflık** — 2027'de LLM ve ajan tabanlı sistemleri hapse girmeden nasıl production'a alacağımızı konuşacağız.

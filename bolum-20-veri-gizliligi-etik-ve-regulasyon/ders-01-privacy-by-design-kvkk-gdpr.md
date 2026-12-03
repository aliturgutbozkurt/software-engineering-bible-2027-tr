# Bölüm 20 — Ders 1: Privacy by Design: KVKK, GDPR ve Veri Minimizasyonu

Bir zamanlar her startup'ın veritabanında şöyle bir `users` tablosu vardı: T.C. kimlik numarası, anne kızlık soyadı, kan grubu, en son ne zaman kahve içtiği, IP geçmişi ve `extra_data JSONB` adında içine ne bulsalar attıkları bir kara delik. "Şimdi lazım değil ama ileride ML modeli eğitiriz, dursun" cümlesi, yazılım tarihinin en pahalı cümlelerinden biridir. 2027 yılında bu cümleyi bir mimari toplantıda kurarsanız, sadece GDPR ve KVKK denetçilerinin değil, aynı zamanda güvenlik ekibinizin ve FinOps sorumlusunun da kahve fincanlarını masaya sertçe bıraktığını görürsünüz.

Çünkü veri artık "yeni petrol" değil; **işlenmemiş radyoaktif atıktır**. Doğru saklanıp kontrollü kullanıldığında enerji üretir, ama gereksiz yere depoladığınız her bayt sızıntı anında şirketinize hem itibar hem de yıllık cironun %4'üne varan cezalar olarak geri döner.

İşte bu yüzden veri gizliliği, ürün bittikten sonra hukuk departmanının web sitesinin en altına 8 puntoluk bir "Gizlilik Politikası" linki yapıştırmasıyla çözülmez. Gizlilik, tıpkı performans veya güvenlik gibi, ilk satır kodu yazmadan önce sistemin DNA'sına işlenmelidir. Buna **Privacy by Design (Tasarımla Gizlilik)** diyoruz.

---

## Privacy by Design Nedir? Hukuk Metnini Mimarinin Kalbine Yazmak

Privacy by Design (PbD), 1990'larda Ann Cavoukian tarafından ortaya atılmış, GDPR Madde 25 ve Türkiye'deki 6698 sayılı KVKK rehberleriyle yasal zorunluluğa dönüşmüş bir mühendislik yaklaşımıdır. Temel felsefesi basittir: **Gizlilik varsayılan ayardır (Privacy by Default).** Kullanıcı hiçbir kutucuğa dokunmasa bile sistem, onun verisini en az toplayan, en dar kapsamda işleyen ve en güvenli saklayan modda çalışır.

Bir backend mühendisi olarak hukukçularla aynı masaya oturduğunuzda şunu fark edersiniz: Hukukçular "amaçla sınırlılık" der, siz bunu **bounded context ve veri izolasyonu** olarak duyarsınız. Onlar "özel nitelikli kişisel veri" der, siz bunu **uygulama katmanında AES-256-GCM şifreleme ve KMS anahtar rotasyonu** olarak kodlarsınız.

> **Altın Kural:** Toplamadığınız veriyi kaybetmezsiniz, sızdırmazsınız, şifrelemek zorunda kalmazsınız ve mahkemede hesabını vermezsiniz. En güvenli veri, veritabanında hiç var olmayan veridir.

---

## KVKK ve GDPR: Mühendisin Bilmesi Gereken Temel İlkeler

2027 itibarıyla hem Avrupa Birliği'nin GDPR'ı hem de Türkiye'de 2024 reformlarıyla yurt dışına veri aktarımı ve standart sözleşmeler konusunda AB standartlarına yaklaşan KVKK, yazılımcıdan çok net teknik garantiler ister. Hukuki jargonun kod tarafındaki tam karşılığını aşağıdaki tabloda özetleyelim:

| Regülasyon İlkesi | KVKK / GDPR Dayanağı | Mühendislik Karşılığı (Java & Spring Boot) |
|---|---|---|
| **Veri Minimizasyonu** | KVKK md.4 / GDPR Art.5(1)(c) | Entity yerine dar kapsamlı Java `record` DTO'ları, JPA Projection, gereksiz alanların reddi |
| **Amaçla Sınırlılık** | KVKK md.4 / GDPR Art.5(1)(b) | Spring Modulith ile modül sınırları, servisler arası sadece izinli alanların paylaşımı |
| **Açık Rıza (Consent)** | KVKK md.5-6 / GDPR Art.6-7 | Versiyonlanmış `ConsentRecord` tablosu, geri çekilebilir (revocable) rıza kontrolü |
| **Özel Nitelikli Veri Koruma** | KVKK md.6 / GDPR Art.9 | Sağlık, biyometrik vb. verilerde DB seviyesinde AES-256-GCM (Envelope Encryption) |
| **Saklama Süresi Sınırı** | KVKK md.7 / GDPR Art.5(1)(e) | TTL politikaları, zamanlanmış anonimleştirme/silme job'ları (Ders 2'de detaylandıracağız) |
| **Aydınlatma & Şeffaflık** | KVKK md.10 / GDPR Art.13 | Rıza metni snapshot'ı, zaman damgası ve IP/User-Agent kaydı |

Bu tablo duvara asılacak cinstendir. Çünkü bir denetim geldiğinde denetçi size "KVKK'ya uyumlu musunuz?" diye sormaz; *"Kullanıcı rızasını 14:32'de geri çektiğinde, pazarlama servisinizin 14:33'te o kullanıcıya e-posta atmasını engelleyen mekanizmayı kodda gösterin"* der.

---

## Veri Minimizasyonu: "Lazım Olur" Hastalığına Son

Geleneksel mimarilerde yapılan en büyük hata, API'lerin ve servislerin veritabanı tablolarını olduğu gibi (tüm kolonlarıyla) taşımasıdır. Bir sipariş listeleme ekranı için `User` entity'sini çekip JSON'a çevirdiğinizde, istemciye farkında olmadan kullanıcının telefon numarasını, doğum tarihini, hatta hash'lenmiş parolasını bile sızdırabilirsiniz.

```text
[Client / API]
      │  (Sadece ad + şehir istiyor)
      ▼
[Spring Controller] ──► DTO Projection (record PublicUserSummary)
      │                       │
      ▼                       ▼ (Sadece 2 kolon SELECT edilir)
[PostgreSQL: users] ◄─── SELECT display_name, city FROM users WHERE id = ?
  ├── id
  ├── display_name     ✅ Taşınır
  ├── city             ✅ Taşınır
  ├── tckn_encrypted   🚫 Hiç okunmaz, belleğe bile alınmaz
  ├── health_notes     🚫 Hiç okunmaz, loglara sızma ihtimali SIFIR
  └── phone_number     🚫 Hiç okunmaz
```

Spring Boot 3.4+/4.0 ve Java 21–25 LTS dünyasında veri minimizasyonunun en temiz silahı, **Spring Data JPA Record Projections** ve **strict input DTO** kullanımıdır. Belleğe hiç almadığınız hassas veri, yanlışlıkla bir exception stack trace'ine veya OpenTelemetry span attribute'una da sızamaz.

```java
package com.bible.privacy.user;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.Optional;
import java.util.UUID;

// 1. Girdi Minimizasyonu: Kayıt anında gerçekten zorunlu olmayan hiçbir alan yok.
public record RegisterUserRequest(
    @NotBlank @Size(min = 2, max = 80) String displayName,
    @NotBlank @Email String email,
    boolean marketingConsent // Varsayılan her zaman false olmalı (Privacy by Default)
) {}

// 2. Çıktı Minimizasyonu: Sadece o ekranın ihtiyaç duyduğu alanlar
public record PublicProfileView(UUID id, String displayName, String city) {}

public interface UserRepository extends JpaRepository<UserEntity, UUID> {

    // Entity'nin tamamını Hibernate Persistence Context'e yüklemeden,
    // doğrudan sadece 3 kolonu çeken güvenli projeksiyon:
    @Query("""
        SELECT new com.bible.privacy.user.PublicProfileView(u.id, u.displayName, u.city)
        FROM UserEntity u
        WHERE u.id = :id AND u.deletedAt IS NULL
        """)
    Optional<PublicProfileView> findPublicProfileById(UUID id);
}
```

> **Mühendis Notu:** JPA'da `findById()` çağırıp sonra Java tarafında Mapper ile 3 alanı kopyalamak performans ve gizlilik açısından yarım çözümdür. Hassas kolonları DB'den hiç çekmemek hem ağ trafiğini azaltır hem de JVM heap dump alındığında bellekte gereksiz PII (Personally Identifiable Information) bulunmasını önler.

---

## Kod Seviyesinde Gizlilik: Açık Rıza ve AES-256-GCM Şifreleme

Veri minimizasyonunu yaptık, geriye gerçekten işlemek zorunda olduğumuz veriler kaldı. Şimdi iki kritik savunma hattı kurmamız gerekiyor: **Doğrulanabilir Rıza (Consent) Yönetimi** ve **Özel Nitelikli Verilerin Uygulama Katmanında Şifrelenmesi**.

### 1. Rıza Durumunu Tip Güvenli (Type-Safe) Modellemek

Boolean bir `isApproved` kolonu KVKK ve GDPR için tamamen yetersizdir. Hangi metne, hangi versiyona, ne zaman rıza verildi? Geri çekildi mi? Java 21–25'in `sealed interface` ve `record` yapıları bu iş için biçilmiş kaftandır:

```java
package com.bible.privacy.consent;

import java.time.Instant;
import java.util.UUID;

public enum ConsentPurpose {
    HEALTH_DATA_PROCESSING, // KVKK md.6 - Özel nitelikli veri
    MARKETING_EMAIL,        // Ticari elektronik ileti
    ANALYTICS_TELEMETRY     // Ürün analitiği
}

public sealed interface ConsentDecision permits ConsentDecision.Granted, ConsentDecision.Withdrawn {
    UUID userId();
    ConsentPurpose purpose();
    String policyVersion();
    Instant occurredAt();

    record Granted(
        UUID userId,
        ConsentPurpose purpose,
        String policyVersion,
        Instant occurredAt,
        String ipHash // Ham IP yerine günlük salt ile hash'lenmiş IP
    ) implements ConsentDecision {}

    record Withdrawn(
        UUID userId,
        ConsentPurpose purpose,
        String policyVersion,
        Instant occurredAt
    ) implements ConsentDecision {}
}
```

İş mantığınız özel nitelikli bir sağlık verisini işlemeden önce bu rızayı doğrular. Pattern Matching ile akış hem okunaklı hem de derleyici garantilidir:

```java
public void assertActiveConsent(UUID userId, ConsentPurpose purpose) {
    ConsentDecision latest = consentRepository.findLatest(userId, purpose)
        .orElseThrow(() -> new MissingConsentException(purpose));

    switch (latest) {
        case ConsentDecision.Granted g when g.policyVersion().equals(CURRENT_POLICY_VERSION) -> {
            // Geçerli ve güncel rıza var, işleme devam et.
        }
        case ConsentDecision.Granted g ->
            throw new OutdatedConsentException(purpose, g.policyVersion(), CURRENT_POLICY_VERSION);
        case ConsentDecision.Withdrawn w ->
            throw new ConsentWithdrawnException(purpose, w.occurredAt());
    }
}
```

### 2. Özel Nitelikli Verilerde Uygulama Katmanı Şifrelemesi (AES-256-GCM)

"Veritabanı diskimiz zaten AWS RDS'de şifreli (TDE - Encryption at Rest)" demek, özel nitelikli veriler için yeterli değildir. Çünkü SQL injection, yanlış yapılandırılmış bir backup dosyası veya yetkisiz bir DBA sorgusu disk şifrelemesini doğrudan aşar. Sağlık notları veya kimlik numaraları gibi alanlar, veritabanına gitmeden **uygulama katmanında** şifrelenmelidir.

Spring Boot + JPA `AttributeConverter` ile AES-256-GCM (Authenticated Encryption — hem gizlilik hem bütünlük sağlar) kullanan temiz bir örnek:

```java
package com.bible.privacy.crypto;

import jakarta.persistence.AttributeConverter;
import jakarta.persistence.Converter;
import org.springframework.stereotype.Component;

import javax.crypto.Cipher;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.security.SecureRandom;
import java.util.Base64;

@Component
@Converter
public class SensitiveDataConverter implements AttributeConverter<String, String> {

    private static final String ALGORITHM = "AES/GCM/NoPadding";
    private static final int IV_LENGTH_BYTES = 12;   // NIST önerisi: GCM için 96 bit
    private static final int TAG_LENGTH_BITS = 128;

    private final SecretKey dataEncryptionKey; // Production'da KMS / Vault üzerinden gelir
    private final SecureRandom secureRandom = new SecureRandom();

    public SensitiveDataConverter(SecretKey dataEncryptionKey) {
        this.dataEncryptionKey = dataEncryptionKey;
    }

    @Override
    public String convertToDatabaseColumn(String plaintext) {
        if (plaintext == null) return null;
        try {
            byte[] iv = new byte[IV_LENGTH_BYTES];
            secureRandom.nextBytes(iv); // Her kayıt için benzersiz IV!

            Cipher cipher = Cipher.getInstance(ALGORITHM);
            cipher.init(Cipher.ENCRYPT_MODE, dataEncryptionKey, new GCMParameterSpec(TAG_LENGTH_BITS, iv));
            byte[] ciphertext = cipher.doFinal(plaintext.getBytes(StandardCharsets.UTF_8));

            ByteBuffer buffer = ByteBuffer.allocate(iv.length + ciphertext.length);
            buffer.put(iv).put(ciphertext);
            return Base64.getEncoder().encodeToString(buffer.array());
        } catch (Exception e) {
            throw new IllegalStateException("Hassas veri şifrelenemedi", e);
        }
    }

    @Override
    public String convertToEntityAttribute(String dbData) {
        if (dbData == null) return null;
        try {
            byte[] decoded = Base64.getDecoder().decode(dbData);
            ByteBuffer buffer = ByteBuffer.wrap(decoded);

            byte[] iv = new byte[IV_LENGTH_BYTES];
            buffer.get(iv);
            byte[] ciphertext = new byte[buffer.remaining()];
            buffer.get(ciphertext);

            Cipher cipher = Cipher.getInstance(ALGORITHM);
            cipher.init(Cipher.DECRYPT_MODE, dataEncryptionKey, new GCMParameterSpec(TAG_LENGTH_BITS, iv));
            return new String(cipher.doFinal(ciphertext), StandardCharsets.UTF_8);
        } catch (Exception e) {
            throw new IllegalStateException("Hassas veri çözülemedi", e);
        }
    }
}
```

Artık entity üzerinde ilgili alana sadece `@Convert(converter = SensitiveDataConverter.class)` eklemeniz yeterli. Veritabanına bakan herkes sadece anlamsız Base64 blokları görür; anahtar olmadan o veri çöp yığınından ibarettir.

---

## Gerçek Hayatta Ne Zaman Patlar? (Sık Yapılan Hatalar ve Tuzaklar)

Teoride her şey harika, peki production'da bizi gece 03:00'te uyandıran gerçek hatalar neler?

1. **Lombok `@ToString` ve Log Faciası:** Entity'yi DB'de şifrelediniz ama uygulama belleğinde çözülmüş hali duruyor. Bir geliştirici `log.debug("Hasta kaydı işlendi: {}", patient)` yazdığında, Lombok'un ürettiği `toString()` tüm sağlık notlarını plaintext olarak Elasticsearch/Loki loglarına basar! **Çözüm:** Hassas alanları içeren Java `record` veya sınıflarda `toString()` metodunu açıkça ezin ve maskeleyin (Ders 2'de otomatik log maskelemeyi işleyeceğiz).
2. **Sabit IV (Initialization Vector) Kullanımı:** AES-GCM'de aynı anahtar ve aynı IV ile iki farklı metni şifrelerseniz, kriptografik güvenlik tamamen çöker. Her `convertToDatabaseColumn` çağrısında `SecureRandom` ile taze 12 byte IV üretmek zorunludur.
3. **Şifrelenmiş Kolonda `LIKE '%ahmet%'` Araması Yapmaya Çalışmak:** Rastgele IV ile şifrelenen veride birebir veya kısmi SQL araması yapamazsınız. Eğer e-posta veya T.C. kimlik numarası ile arama yapmanız gerekiyorsa, yanına HMAC-SHA256 ile üretilmiş bir **Blind Index** (`email_blind_index`) kolonu eklemelisiniz.
4. **Önceden İşaretlenmiş (Pre-checked) Rıza Kutucukları:** Frontend'de "Pazarlama iletilerini kabul ediyorum" kutusunun varsayılan olarak `true` gelmesi, GDPR ve KVKK'ya göre **geçersiz rızadır**. Backend'de de bu alanın varsayılanı mutlaka `false` olmalıdır.

---

## Özet ve Altın Kurallar

- **Gizlilik bir özellik değil, mimari kısıttır:** Privacy by Design, veriyi toplamadan önce başlar; varsayılan her ayar en mahrem seçenek olmalıdır.
- **Sadece ihtiyacın kadarını al, sadece ihtiyacın kadarını taşı:** Spring Data JPA Record Projections kullanarak hassas veriyi gereksiz yere JVM belleğine bile çekme.
- **Rızayı boolean değil, denetlenebilir olay (event) olarak sakla:** Kim, neye, hangi politika versiyonunda, ne zaman rıza verdi veya geri çekti — hepsi kanıtlanabilir olmalı.
- **Özel nitelikli veriyi uygulama katmanında şifrele:** Disk şifrelemesi (TDE) yetmez; AES-256-GCM + benzersiz IV + KMS/Vault anahtar yönetimi standarttır.
- **Loglar gizliliğin arka kapısıdır:** DB'de şifrelediğin veriyi `toString()` veya hata mesajlarıyla loglara sızdırma.

---

## Pratik Görev

Mevcut veya örnek bir Spring Boot projesinde bir `ClientProfileEntity` (ad, e-posta, telefon, `clinicalNotes`, `nationalId`) oluşturun ve aşağıdaki 3 adımı uygulayın:

1. `clinicalNotes` alanını yukarıdaki `SensitiveDataConverter` ile AES-256-GCM şifreleyin ve `toString()` metodunda `[REDACTED]` dönecek şekilde koruma altına alın.
2. `nationalId` (T.C. kimlik no) alanını hem şifreleyin hem de arama yapılabilmesi için ayrı bir `nationalIdBlindIndex` kolonunda HMAC-SHA256 ile saklayıp `findByNationalIdBlindIndex(...)` sorgusu yazın.
3. Testcontainers + PostgreSQL kullanarak bir entegrasyon testi yazın: Kayıt sonrası doğrudan `JdbcTemplate` ile ham SQL sorgusu atıp `clinical_notes` kolonunun veritabanında düz metin olarak **bulunmadığını** doğrulayın.

Bir sonraki derste, bu korunan verilerin etrafına **Denetim İzleri (Audit Logging), Otomatik Veri Maskeleme ve Unutulma Hakkı (Right to be Forgotten)** mimarisini kuracağız.

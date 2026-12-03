# Bölüm 19 — Ders 4: Kriptografi Temelleri: Hashing, AES-GCM, Anahtar Yönetimi ve Post-Kuantum Hazırlık

Bir gün kod incelemesinde şu satıra denk gelirsiniz: `private static final byte[] IV = "123456789012".getBytes();` Altında da gururla yazılmış bir yorum: *"AES-256-GCM kullandık, askeri düzeyde güvenlik!"*

Kahvenizden bir yudum alıp derin bir nefes alırsınız. Çünkü **AES-GCM**'de aynı anahtarla aynı IV'yi (nonce) iki kez kullanmak, o "askeri düzeyde" şifrelemeyi saniyeler içinde kâğıt mendile çevirir — saldırgan hem düz metinlerin XOR'unu çıkarır hem de doğrulama etiketini (auth tag) taklit edebilir.

Kriptografinin birinci yasası basittir: **Kendi kriptografi algoritmanı asla icat etme; standart algoritmaları da yanlış parametrelerle sabote etme.** Ders 1'de STRIDE'ın **Information Disclosure** ve **Tampering** tehditlerinden bahsetmiştik. Bu derste, veriyi hem diskte hem ağda matematiksel olarak korumanın 2027 standartlarını —**Argon2id**, **AES-256-GCM**, **Zarf Şifreleme (Envelope Encryption)** ve **Post-Kuantum Kriptografi (PQC)**— modern Java 25 & Spring Boot pratiğiyle öğreneceğiz.

## Doğru İşe Doğru Araç: 2027 Kriptografi Haritası

Geliştiricilerin kriptografide en çok yaptığı hata, *hashing* (geri döndürülemez özetleme), *encryption* (geri döndürülebilir şifreleme) ve *encoding* (Base64 gibi yalnızca format dönüştürme) kavramlarını birbirine karıştırmaktır. 2027 itibarıyla hangi iş için ne kullanacağınızın kesin tablosu:

| Kullanım Amacı | 2027 Standardı | Uzak Durulacaklar (Ölü/Zayıf) | Temel İlke |
| :--- | :--- | :--- | :--- |
| **Veri Bütünlüğü / Özetleme** | SHA-256, SHA-3, BLAKE3 | MD5, SHA-1 | Hızlı ve çakışmaya dirençli |
| **Parola Saklama (KDF)** | **Argon2id**, scrypt (veya bcrypt) | SHA-256 + salt, MD5 | Kasıtlı olarak **yavaş** ve bellek yoğun |
| **Simetrik Şifreleme (AEAD)** | **AES-256-GCM**, ChaCha20-Poly1305 | DES, 3DES, AES-ECB, AES-CBC (MAC'siz) | Hem gizlilik hem bütünlük (Authenticated) |
| **Asimetrik / İmza (Klasik + PQC)** | Ed25519 + **ML-DSA**, X25519 + **ML-KEM** | RSA-1024, DSA, saf klasik uzun ömürlü şifreleme | Hibrit ve kripto-çevik (crypto-agile) tasarım |

> **Altın Kural:** Parolaları asla SHA-256 ile saklamayın. SHA-256 hızlı olmak için tasarlanmıştır; modern bir GPU saniyede milyarlarca SHA-256 denemesi yapabilir. Ders 2'de gördüğümüz Passkeys önceliğimiz olsa da parola desteklemek zorundaysanız, Spring Security'nin `Argon2PasswordEncoder` sınıfını `DelegatingPasswordEncoder` ile birlikte kullanın.

## AES-256-GCM ile Doğrulanmış Şifreleme (AEAD)

Veritabanında T.C. kimlik numarası, sağlık notu veya API anahtarı gibi hassas alanları uygulama katmanında şifrelerken (field-level encryption) altın standart **AES-256-GCM**'dir. GCM bir **AEAD (Authenticated Encryption with Associated Data)** modudur; yani veriyi yalnızca gizlemez, kurcalandığında (Tampering) şifre çözme aşamasında `AEADBadTagException` fırlatarak sizi uyarır.

Üstelik çok az geliştiricinin bildiği süper bir gücü vardır: **AAD (Additional Authenticated Data)**. Şifreli veriyi örneğin `tenantId + ":" + recordId` bağlamına AAD ile kilitlerseniz, saldırgan veritabanına sızsa bile A kullanıcısının şifreli hücresini kopyalayıp B kullanıcısının satırına yapıştıramaz!

```java
package com.example.security.crypto;

import javax.crypto.Cipher;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.security.GeneralSecurityException;
import java.security.SecureRandom;
import java.util.Base64;

public final class AesGcmCryptoService {

    private static final String ALGORITHM = "AES/GCM/NoPadding";
    private static final int IV_LENGTH_BYTES = 12;      // GCM için standart 96-bit nonce
    private static final int TAG_LENGTH_BITS = 128;     // Maksimum 128-bit bütünlük etiketi
    private static final SecureRandom SECURE_RANDOM = new SecureRandom();

    public record EncryptedPayload(String keyVersion, String ciphertextBase64) {}

    public EncryptedPayload encrypt(String plaintext, String aadContext, String keyVersion, SecretKey dek) {
        try {
            byte[] iv = new byte[IV_LENGTH_BYTES];
            SECURE_RANDOM.nextBytes(iv); // Her şifrelemede benzersiz kriptografik nonce!

            Cipher cipher = Cipher.getInstance(ALGORITHM);
            cipher.init(Cipher.ENCRYPT_MODE, dek, new GCMParameterSpec(TAG_LENGTH_BITS, iv));
            cipher.updateAAD(aadContext.getBytes(StandardCharsets.UTF_8));

            byte[] cipherBytes = cipher.doFinal(plaintext.getBytes(StandardCharsets.UTF_8));
            byte[] combined = ByteBuffer.allocate(iv.length + cipherBytes.length)
                    .put(iv)
                    .put(cipherBytes)
                    .array();

            return new EncryptedPayload(keyVersion, Base64.getEncoder().encodeToString(combined));
        } catch (GeneralSecurityException ex) {
            throw new IllegalStateException("Şifreleme işlemi başarısız oldu.", ex);
        }
    }

    public String decrypt(EncryptedPayload payload, String aadContext, SecretKey dek) {
        try {
            byte[] combined = Base64.getDecoder().decode(payload.ciphertextBase64());
            ByteBuffer buffer = ByteBuffer.wrap(combined);

            byte[] iv = new byte[IV_LENGTH_BYTES];
            buffer.get(iv);
            byte[] cipherBytes = new byte[buffer.remaining()];
            buffer.get(cipherBytes);

            Cipher cipher = Cipher.getInstance(ALGORITHM);
            cipher.init(Cipher.DECRYPT_MODE, dek, new GCMParameterSpec(TAG_LENGTH_BITS, iv));
            cipher.updateAAD(aadContext.getBytes(StandardCharsets.UTF_8));

            return new String(cipher.doFinal(cipherBytes), StandardCharsets.UTF_8);
        } catch (GeneralSecurityException ex) {
            throw new SecurityException("Veri çözülemedi veya bütünlük doğrulaması başarısız.", ex);
        }
    }
}
```

## Anahtar Yönetimi ve Zarf Şifreleme (Envelope Encryption)

Kusursuz bir AES-256-GCM kodu yazıp anahtarı `application.yml` dosyasına koyarsanız, tüm emeğiniz ilk `git push` ile çöpe gider. Üretim ortamında anahtarlar asla kaynak kodda, Docker imajında veya düz metin konfigürasyonlarda durmaz.

Bunun yerine **KMS (AWS KMS, Google Cloud KMS, HashiCorp Vault)** tabanlı **Zarf Şifreleme (Envelope Encryption)** mimarisi kullanılır:

```text
[Uygulama (Spring Boot)]
    |
    |-- 1. Her kayıt/kiracı için rastgele DEK (Data Encryption Key) üret
    |-- 2. Hassas veriyi DEK ile AES-256-GCM şifrele -> Ciphertext
    |-- 3. DEK'i KMS'e gönder, KEK (Key Encryption Key) ile sardır -> Encrypted DEK
    v
[PostgreSQL]  <-- Saklananlar: { keyVersion, encryptedDek, ciphertext }
                  (KEK, KMS donanımından / HSM'den ASLA dışarı çıkmaz!)
```

Bu mimari size iki büyük avantaj verir: (1) Büyük verileri ağ üzerinden KMS'e taşımadan yerel hızda şifrelersiniz. (2) **Anahtar rotasyonu (Key Rotation)** kolaylaşır — her şifreli kaydın yanında `keyVersion` (ör. `v1`, `v2`) tuttuğunuz için eski verileri `v1` ile okuyup yeni yazmaları `v2` ile kesintisiz yapabilirsiniz.

Spring Security parola tarafında da aynı "versiyonlu göç" zekâsını `DelegatingPasswordEncoder` ile sunar:

```java
@Bean
PasswordEncoder passwordEncoder() {
    var argon2 = Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8();
    return new DelegatingPasswordEncoder("argon2", Map.of(
            "argon2", argon2,
            "bcrypt", new BCryptPasswordEncoder(12) // Eski kullanıcıları kesintisiz doğrulamak için
    ));
}
```

## Post-Kuantum Hazırlık (PQC): "Şimdi Topla, Sonra Çöz" Tehdidi

"Kuantum bilgisayarların RSA-2048'i kırmasına daha yıllar var, neden 2027'de bunu dert edelim?" sorusunun cevabı üç kelimede saklı: **Harvest Now, Decrypt Later (HNDL)**. Devlet destekli saldırganlar bugün şifreli ağ trafiğinizi ve yedeklerinizi kaydedip arşivliyor; birkaç yıl içinde yeterince güçlü kuantum bilgisayarlar hazır olduğunda bugünün 10–20 yıl gizli kalması gereken sağlık, finans ve ticari sırlarını çözecekler.

İyi haber şu: Simetrik **AES-256** ve **SHA-256**, kuantum saldırılarına (Grover algoritması) karşı hâlâ güçlüdür. Asıl kırılacak olanlar **RSA** ve **ECDH/ECDSA** gibi asimetrik algoritmalardır. NIST'in standartlaştırdığı **ML-KEM (FIPS 203)** anahtar kapsülleme ve **ML-DSA (FIPS 204)** dijital imza algoritmaları artık **Java 24/25 LTS** içinde yerleşik (JEP 496 & JEP 497) geliyor:

```java
import javax.crypto.KEM;
import java.security.KeyPair;
import java.security.KeyPairGenerator;

// Java 24/25 LTS yerleşik Post-Kuantum Anahtar Kapsülleme (ML-KEM-768)
KeyPairGenerator kpg = KeyPairGenerator.getInstance("ML-KEM-768");
KeyPair receiverKeys = kpg.generateKeyPair();

KEM kem = KEM.getInstance("ML-KEM");
KEM.Encapsulator encapsulator = kem.newEncapsulator(receiverKeys.getPublic());
KEM.Encapsulated encapsulated = encapsulator.encapsulate();
// encapsulated.key() -> paylaşılan simetrik sır; encapsulated.encapsulation() -> alıcıya gider
```

> **Mühendis Notu:** 2027'de her serviste elle PQC kodu yazmanız gerekmiyor; asıl hedefiniz **Kripto-Çeviklik (Crypto-Agility)** kazanmaktır. TLS 1.3 uç noktalarınızda (Ingress / API Gateway) hibrit anahtar değişimini (`X25519MLKEM768`) etkinleştirin, sertifika ve anahtar mekanizmalarınızı sabit kodlamayın ve uzun ömürlü hassas verileriniz için AES-256 + KMS zarf şifreleme kullanın.

## Gerçek Hayatta Ne Zaman Patlar?

- **Sabit IV / Nonce Yeniden Kullanımı:** AES-GCM'de rastgele olmayan veya sayaç taşmasına uğrayan IV, hem gizliliği hem bütünlüğü anında sıfırlar. Aynı anahtarla $2^{32}$ şifrelemeye yaklaşmadan anahtar rotasyonu yapın.
- **`java.util.Random` Kullanmak:** Kriptografik anahtar, token veya IV üretiminde `Random` ya da `ThreadLocalRandom` kullanmak tahmin edilebilir çıktılar üretir; daima `SecureRandom` kullanın.
- **Zamanlama Saldırısına (Timing Attack) Açık Karşılaştırma:** Webhook HMAC imzalarını `expected.equals(actual)` ile karşılaştırmak, ilk farklı baytta dönüş yaptığı için milisaniye farklarından imzanın tahmin edilmesine yol açar. Daima sabit zamanlı `MessageDigest.isEqual(a, b)` kullanın.
- **Sadece Disk Şifrelemesine Güvenmek:** "AWS RDS zaten şifreli" demek, yalnızca fiziksel disk çalınmasına karşı korur. Bir SQL Injection veya yetkisiz DB kullanıcısı veriyi yine açık metin okur; en hassas alanlar için uygulama katmanında AES-GCM şarttır.

## Özet ve Altın Kurallar

- **Doğru ilkel (primitive) seçin:** Parolalar için **Argon2id**, simetrik veri şifreleme için **AES-256-GCM (+ AAD)**, bütünlük için **SHA-256/SHA-3** kullanın.
- **Anahtarları koddan ayırın:** KMS/Vault tabanlı **Zarf Şifreleme (DEK + KEK)** ve `keyVersion` ile kesintisiz anahtar rotasyonu tasarlayın.
- **Sabit zamanlı ve rastgele olun:** IV/token için `SecureRandom`, imza/MAC karşılaştırması için `MessageDigest.isEqual` kullanın.
- **Kuantum çağına kripto-çevik hazırlanın:** Uzun ömürlü sırlar için hibrit TLS (`X25519MLKEM768`) ve Java 25'in yerleşik ML-KEM/ML-DSA desteğini radarınıza alın.

## Pratik Görev

Yukarıdaki `AesGcmCryptoService` sınıfını bir Spring Boot projesine ekleyin ve bir `PatientNote` (hasta notu) kaydını koruyan şu üç testi JUnit 5 ile yazın:

1. **Mutlu yol:** Aynı `aadContext` (`"tenant-1:note-42"`) ile şifrelenen metnin birebir çözüldüğünü doğrulayın.
2. **Bütünlük testi (Tampering):** Şifreli `ciphertextBase64` içindeki tek bir baytı değiştirip `decrypt` çağırdığınızda `SecurityException` fırlattığını kanıtlayın.
3. **Bağlam değiştirme testi (Row-Swapping):** `"tenant-1:note-42"` ile şifrelenmiş veriyi `"tenant-2:note-42"` bağlamıyla çözmeye çalıştığınızda reddedildiğini doğrulayın.

Bölümün son dersinde, kendi kodumuz kadar başkalarının yazdığı koda da bakacağız: **Yazılım Tedarik Zinciri Güvenliği: SBOM, Bağımlılık Taraması ve Zero Trust**.

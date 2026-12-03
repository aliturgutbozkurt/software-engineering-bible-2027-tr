# Bölüm 17 — Ders 4: Mobil Güvenlik, Biyometri ve Mağaza Yayın Süreçleri (Mobile CI/CD)

Bir fintech uygulamasının penetrasyon testi raporu masaya geldiğinde ekip donup kalmıştı. Uygulamanın "FaceID / Parmak İzi ile Giriş" özelliği şık animasyonlarla çalışıyordu, ama güvenlik araştırmacısı Frida adlı bir araçla uygulamanın belleğine bağlanıp tek bir fonksiyonun dönüş değerini `false` yerine `true` yapmıştı — ve biyometrik kilit tereyağından kıl çeker gibi açılmıştı! Çünkü geliştirici biyometriyi kriptografik bir anahtara değil, istemcideki bir `if (isAuthenticated)` satırına bağlamıştı.

Mobil güvenlikte değişmez bir doğa kanunu vardır: **Uygulamanız kullanıcının (ve dolayısıyla saldırganın) elindeki düşman bir ortamda çalışır.** IPA veya APK dosyanız dakikalar içinde tersine mühendislikle açılabilir, ağ trafiği araya girilerek (MITM) dinlenebilir. Ders 2'de yerel veritabanından, Ders 3'te ağ dayanıklılığından bahsetmiştik. Şimdi hem mobil uygulamanızı zırh gibi kuşanmayı hem de onu mağazalara (App Store & Google Play) sıfır stresle, otomatik CI/CD boru hatlarıyla yayınlamayı konuşalım.

## Gerçek Biyometri, Passkeys ve App Attestation (2027)

2027'de güvenli bir mobil kimlik doğrulama üç sütun üzerinde yükselir:

1. **OAuth 2.1 + PKCE ve Passkeys (FIDO2/WebAuthn):** Mobil uygulamanın içine asla bir `client_secret` gömmeyin; paket açıldığı an o sır artık herkese açıktır. OAuth 2.1'de PKCE zorunludur. Daha da iyisi, şifreleri tamamen ortadan kaldıran **Passkeys** ile kimlik bilgisi cihazın donanım modülünde (iOS **Secure Enclave**, Android **StrongBox Keystore**) yaşar ve phishing'e karşı bağışıktır.
2. **Kriptografik Biyometri (Crypto-Backed Biometrics):** Biyometri sadece bir "evet/hayır" diyalogu değildir. Doğru akışta sunucu tek kullanımlık bir **challenge (nonce)** üretir; cihazın Secure Enclave / StrongBox çipi yalnızca gerçek biyometrik doğrulama gerçekleştiğinde özel anahtarın (private key) kilidini açar ve o challenge'ı imzalar. Sunucu ise kayıtlı açık anahtarla (public key) imzayı doğrular. Frida ile `true` döndürmek artık işe yaramaz, çünkü özel anahtar donanım çipinden hiç dışarı çıkmaz!
3. **App Attestation (Apple App Attest & Google Play Integrity):** İsteğin gerçekten sizin imzaladığınız, kurcalanmamış uygulamanızdan ve root/jailbreak yapılmamış bir cihazdan geldiğini kriptografik olarak kanıtlar.

```text
+-------------------+                                    +------------------------+
|  Mobil Uygulama   | ---(1) Challenge İste (deviceId)-> |   Spring Boot Auth     |
| (Secure Enclave / | <--(2) Tek Kullanımlık Nonce ------ |   + Spring Security    |
|  StrongBox Çipi)  |                                    +------------------------+
+--------+----------+                                                 ^
         | (3) FaceID/Parmak İzi -> Donanım Çipi Nonce'u İmzalar      |
         +---(4) İmza + Attestation Token Gönder ---------------------+
                                                         (5) Public Key ile Doğrula
                                                             + JWT / Session Üret
```

> **Altın Kural:** İstemci tarafındaki hiçbir boolean kontrolüne (`isBiometricPassed`, `isRooted == false`, `isPremiumUser`) tek başına güvenmeyin. Güvenlik kararı mutlaka sunucu tarafında, kriptografik kanıt (imza, attestation token veya sunucu oturumu) ile doğrulanmalıdır.

## Spring Boot + Spring Security ile Biyometrik Challenge Doğrulaması

Gelin modern **Java 25** ve **Spring Boot 3.4+/4.0** ile yukarıdaki kriptografik biyometri doğrulamasını (ECDSA P-256 / Ed25519) nasıl uygulayacağımıza bakalım. Tek kullanımlık challenge'lar kısa ömürlü (ör. 60 saniye) olarak Redis'te saklanır ve kullanıldığı an silinir (replay saldırısı koruması):

```java
package com.bible.mobile.security;

import java.security.KeyFactory;
import java.security.PublicKey;
import java.security.SecureRandom;
import java.security.Signature;
import java.security.spec.X509EncodedKeySpec;
import java.time.Duration;
import java.util.Base64;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;

public record ChallengeResponse(String challenge, long expiresInSeconds) {}
public record BiometricVerifyRequest(String deviceId, String signatureBase64, String attestationToken) {}
public record AuthTokenResponse(String accessToken, String tokenType, long expiresIn) {}

@Service
public class BiometricAuthService {

    private static final Duration CHALLENGE_TTL = Duration.ofSeconds(60);
    private final StringRedisTemplate redis;
    private final DeviceKeyRepository deviceKeyRepository;
    private final AppAttestationVerifier attestationVerifier;
    private final JwtTokenIssuer jwtIssuer;
    private final SecureRandom secureRandom = new SecureRandom();

    public BiometricAuthService(StringRedisTemplate redis,
                                DeviceKeyRepository deviceKeyRepository,
                                AppAttestationVerifier attestationVerifier,
                                JwtTokenIssuer jwtIssuer) {
        this.redis = redis;
        this.deviceKeyRepository = deviceKeyRepository;
        this.attestationVerifier = attestationVerifier;
        this.jwtIssuer = jwtIssuer;
    }

    public ChallengeResponse issueChallenge(String deviceId) {
        byte[] bytes = new byte[32];
        secureRandom.nextBytes(bytes);
        String challenge = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
        redis.opsForValue().set("bio:challenge:" + deviceId, challenge, CHALLENGE_TTL);
        return new ChallengeResponse(challenge, CHALLENGE_TTL.toSeconds());
    }

    public AuthTokenResponse verifyAndIssueToken(BiometricVerifyRequest req) {
        // 1. Challenge'ı atomik olarak oku ve SİL (Replay saldırısını engelle)
        String key = "bio:challenge:" + req.deviceId();
        String expectedChallenge = redis.opsForValue().getAndDelete(key);
        if (expectedChallenge == null) {
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Challenge süresi dolmuş veya geçersiz");
        }

        // 2. Apple App Attest / Google Play Integrity doğrulaması
        if (!attestationVerifier.isTrustedDevice(req.attestationToken(), expectedChallenge)) {
            throw new ResponseStatusException(HttpStatus.FORBIDDEN, "Cihaz bütünlüğü doğrulanamadı");
        }

        // 3. Cihazın kayıtlı donanım Public Key'i ile ECDSA imzasını doğrula
        RegisteredDevice device = deviceKeyRepository.findActiveByDeviceId(req.deviceId())
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Kayıtlı cihaz bulunamadı"));

        if (!verifyEcdsaSignature(device.publicKeyPem(), expectedChallenge, req.signatureBase64())) {
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Biyometrik imza geçersiz");
        }

        return jwtIssuer.issueForUser(device.userId(), device.deviceId());
    }

    private boolean verifyEcdsaSignature(String publicKeyBase64, String challenge, String signatureBase64) {
        try {
            byte[] keyBytes = Base64.getDecoder().decode(publicKeyBase64);
            PublicKey publicKey = KeyFactory.getInstance("EC")
                    .generatePublic(new X509EncodedKeySpec(keyBytes));
            Signature sig = Signature.getInstance("SHA256withECDSA");
            sig.initVerify(publicKey);
            sig.update(challenge.getBytes());
            return sig.verify(Base64.getDecoder().decode(signatureBase64));
        } catch (Exception ex) {
            return false;
        }
    }
}
```

## Mağaza Yayın Süreçleri ve Mobile CI/CD

Web'de bir hatayı 3 dakikada geri alabilirsiniz (rollback). Mobilde ise "geri alma" diye bir buton yoktur! Hatalı bir sürüm App Store ve Google Play'e çıktıktan sonra, kullanıcılar o sürümü telefonlarında taşımaya devam eder. Bu yüzden **Mobile CI/CD** disiplin gerektirir:

- **Otomatik Kod İmzalama (Code Signing):** Sertifikaları ve provisioning profile'ları asla bir geliştiricinin MacBook'unda tutmayın. **Fastlane Match** veya bulut KMS / şifreli gizli depolarla (GitHub Secrets / Vault) CI ortamında dinamik imzalama yapın.
- **Kademeli Dağıtım (Phased Rollout):** Yeni sürümü asla ilk günden kullanıcıların %100'üne açmayın. %1 → %5 → %20 → %100 şeklinde kademeli ilerleyin; her adımda **Crash-Free Sessions > %99,5** eşiğinin korunduğunu otomatik kontrol edin.
- **Sunucu Güdümlü Kill-Switch ve Feature Flags:** Yeni bir özellik üretimde patlarsa mağaza incelemesini (24–48 saat) bekleyemezsiniz. Ders 1'deki `MobileBootstrapController` üzerinden o özelliği 10 saniyede kapatabilmelisiniz.

| Yayın Aşaması | Hedef Kitle | Otomasyon Aracı | Geçiş Kapısı (Quality Gate) |
| :--- | :--- | :--- | :--- |
| **1. PR & Build** | Geliştirici | GitHub Actions / Bitrise | Birim testleri, SAST, OWASP MASVS lint |
| **2. Dahili Beta** | QA & Ürün Ekibi | TestFlight / Firebase App Dist. | E2E (Maestro / Detox), Cold Start < 500 ms |
| **3. Kademeli Yayın** | %1 → %10 Kullanıcı | Fastlane Supply / Deliver | Crash-free > %99,5, ANR < %0,3, p95 API latency |
| **4. Tam Yayın** | %100 Kullanıcı | App Store / Play Console API | Otomatik release notes + sembol (dSYM/ProGuard) yükleme |

> **Mühendis Notu:** Çökme raporlarınız (Crashlytics / Sentry) okunaksız `a.b.c(Unknown Source:42)` satırlarıyla doluysa, CI/CD boru hattınızda **dSYM (iOS)** ve **ProGuard/R8 mapping (Android)** dosyalarını otomatik yüklemeyi unutmuşsunuz demektir. Sembolsüz bir crash raporu, karanlık odada siyah kedi aramaya benzer.

## Sık Yapılan Hatalar ve Tuzaklar

- **Token'ları `UserDefaults` / `SharedPreferences` İçinde Saklamak:** Bu dosyalar şifresiz XML/plist dosyalarıdır; yedeklemelerle veya root erişimiyle saniyeler içinde okunur. Hassas veriler yalnızca iOS Keychain ve Android EncryptedSharedPreferences / Keystore'da saklanmalıdır.
- **Yedek Pin Olmadan Certificate Pinning Yapmak:** Sunucu TLS sertifikasının süresi dolduğunda veya acil sertifika değişimi gerektiğinde, uygulamaya tek bir sertifika pin'lediyseniz sahadaki **tüm kullanıcılar kilitlenir** ve güncelleme dahi indiremez! Pinning yapıyorsanız mutlaka yedek (backup) bir açık anahtar hash'i (SPKI pin) bulundurun.
- **Cuma Akşamı %100 Yayın Çıkmak:** Mağaza onayı Cumartesi sabahı 04:00'te geldiğinde ve ödeme ekranı çöktüğünde, yeni bir sürümün onaylanması en iyi ihtimalle Pazar gecesini bulur. Yayınlarınızı hafta içi sabah saatlerine ve kademeli dağıtıma bağlayın.

## Özet ve Altın Kurallar

- **Biyometriyi kriptografiye bağlayın:** `if (ok)` yerine Secure Enclave / StrongBox destekli, tek kullanımlık challenge imzalaması ve sunucu doğrulaması kullanın.
- **İstemciye güvenmeyin, kanıt isteyin:** OAuth 2.1 + PKCE, Passkeys ve Apple App Attest / Play Integrity ile uygulama bütünlüğünü sunucuda doğrulayın.
- **Mobile CI/CD bir lüks değil, sigortadır:** Kod imzalama, sembol (dSYM/R8) yükleme ve kademeli dağıtım (Phased Rollout) süreçlerini tamamen otomatikleştirin.
- **Her zaman bir acil freniniz olsun:** Feature flag'ler ve sunucu güdümlü `forceUpdateRequired` / kill-switch mekanizmaları olmadan mağazaya çıkmayın.

## Pratik Görev

Yukarıdaki `BiometricAuthService` sınıfını gerçek bir Spring Boot güvenlik katmanına dönüştürün:

1. `POST /api/v1/auth/biometric/challenge` ve `POST /api/v1/auth/biometric/verify` uç noktalarını yazın; `verify` uç noktasını aynı `deviceId` için dakikada en fazla 5 başarısız denemeye izin verecek şekilde **Resilience4j** veya Redis tabanlı bir brute-force korumasıyla sarın.
2. Java'nın `KeyPairGenerator.getInstance("EC")` sınıfıyla sanal bir mobil cihaz anahtar çifti oluşturun; bir `@SpringBootTest` + **Testcontainers (Redis)** testinde geçerli imzanın `200 OK`, aynı imzanın ikinci kez gönderilmesinin (replay) ise `401 Unauthorized` döndüğünü doğrulayın.

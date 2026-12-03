# Bölüm 19 — Ders 2: Kimlik Doğrulama ve Yetkilendirme: OAuth 2.1, OIDC, Passkeys ve Spring Security

Havalimanında pasaportunuzu gösterdiğinizde kim olduğunuz doğrulanır (**Kimlik Doğrulama — Authentication / AuthN**). Ama o pasaport size uçağın kokpitine girme hakkı vermez; kokpite girmek için pilot yetkisine ihtiyacınız vardır (**Yetkilendirme — Authorization / AuthZ**).

Yazılım projelerinde en pahalı güvenlik ihlalleri, bu iki kavramın birbirine karıştırıldığı ya da "JWT ekledik, güvenlik tamam" rahatlığına kapılındığı anlarda doğar. Bir SaaS ekibi, kullanıcı deneyimi akıcı olsun diye 30 gün geçerli bir JWT'yi tarayıcının `localStorage` alanına koymuştu. Tek bir üçüncü parti analiz betiğindeki XSS açığıyla binlerce oturum token'ı çalındı — ve token'lar stateless olduğu için ekip saldırganları 30 gün boyunca sistemden atamadı.

Ders 1'de STRIDE ile işaretlediğimiz **Spoofing** (kimlik taklidi) ve **Elevation of Privilege** (yetki yükseltme) tehditlerini şimdi kökünden çözeceğiz. 2027'nin modern kimlik mimarisini —**OAuth 2.1**, **OIDC**, **Passkeys** ve **Spring Security**— masaya yatırıyoruz.

## OAuth 2.1 ve OIDC: Eski Alışkanlıklara Veda

Yıllarca geliştiriciler OAuth 2.0'ı kimlik doğrulama protokolü sandı. Oysa **OAuth 2.1** bir *yetkilendirme* (delegasyon) çerçevesidir; "Bu istemci benim adıma şu kapsamda (`scope`) işlem yapabilir" der. **OpenID Connect (OIDC)** ise OAuth'un üzerine oturan *kimlik doğrulama* katmanıdır ve size standart bir `ID Token` ile kullanıcının kim olduğunu söyler.

2027 itibarıyla OAuth 2.0'ın tehlikeli mirasları **OAuth 2.1** ile resmen tarihe gömüldü:

- **Implicit Grant ve ROPC (Password Grant) öldü:** Token'ın URL fragment içinde dönmesi veya uygulamanın kullanıcıdan doğrudan parola toplaması artık kesinlikle yasak.
- **PKCE (Proof Key for Code Exchange) herkes için zorunlu:** Sadece mobil/SPA değil, sunucu taraflı istemciler (confidential clients) de Authorization Code çalınmasına karşı PKCE kullanmak zorunda.
- **Birebir Redirect URI eşleşmesi:** Joker karakter (`*`) içeren yönlendirme adresleri yok.
- **Kısa ömürlü Access Token + Refresh Token Rotation:** Access token ömrü dakikalarla (5–15 dk) ölçülür; refresh token her kullanımda yenilenir ve çalınma şüphesinde tüm zincir iptal edilir. Yüksek güvenlikli API'lerde token'ı istemci anahtarına bağlayan **DPoP (Demonstrating Proof-of-Possession)** kullanılır.

Modern bir **OAuth 2.1 Authorization Code + PKCE + OIDC** akışının röntgeni:

```text
[Tarayıcı / Mobil]           [BFF / Spring Boot]           [Identity Provider (Keycloak/Auth0)]
       |                              |                                    |
       |-- 1. Giriş İsteği ---------->|                                    |
       |                              |-- 2. code_verifier üret            |
       |                              |      code_challenge = SHA256(...)  |
       |<-- 3. 302 Redirect (+challenge, state, nonce) --------------------|
       |                                                                   |
       |-- 4. Kullanıcı Passkey ile doğrulanır --------------------------->|
       |<-- 5. 302 Redirect (?code=XYZ&state=...) -------------------------|
       |                                                                   |
       |-- 6. Callback (?code=XYZ) -->|                                    |
       |                              |-- 7. POST /token (+code, verifier)>|
       |                              |<-- 8. ID Token + Access + Refresh -|
       |<-- 9. HttpOnly, Secure, SameSite=Lax Session Cookie --------------|
```

> **Mühendis Notu:** Tarayıcı tabanlı SPA'larda (React, Angular, Vue) token'ları `localStorage` veya `sessionStorage` içinde saklamayın. 2027'nin altın standardı **BFF (Backend-for-Frontend)** desenidir: Token'lar sunucu tarafında (Spring Cloud Gateway / Spring Security) kalır, tarayıcı yalnızca `HttpOnly`, `Secure` ve `SameSite` işaretli bir oturum çerezi taşır.

## Parolaların Ölümü: Passkeys (WebAuthn / FIDO2)

2027'de yapay zekâ destekli gerçek zamanlı oltalama (AiTM phishing) kitleri, hem parolayı hem de SMS/TOTP kodunu saniyeler içinde çalabiliyor. Parola politikalarını "en az 16 karakter, 1 emoji, 1 antik Rün harfi" yapmanın kimseye faydası yok.

Çözüm **Passkeys** (WebAuthn / FIDO2). Passkey mantığı son derece zariftir: Cihazınızın güvenli donanımında (Secure Enclave, TPM) veya parola yöneticinizde bir **asimetrik anahtar çifti** üretilir. Sunucu yalnızca **açık anahtarı (public key)** saklar; özel anahtar (private key) cihazdan asla çıkmaz. Daha da güzeli, tarayıcı bu imzayı alan adına (`rpId`, örneğin `app.ornek.com`) kriptografik olarak bağlar. Kullanıcı sahte `app-ornek.com` sitesine düşse bile tarayıcı o alan adı için imza üretmeyi reddeder.

| Yöntem | Phishing Direnci | Sızıntı Riski (DB Çalınırsa) | Kullanıcı Deneyimi |
| :--- | :--- | :--- | :--- |
| **Parola + SMS OTP** | Düşük (AiTM ile kolayca aşılır) | Yüksek (hash kırılabilir, SIM swap) | Yavaş ve sürtünmeli |
| **Parola + TOTP App** | Orta (gerçek zamanlı proxy aşabilir) | Orta (ortak gizli anahtar sızabilir) | Orta |
| **Passkeys (WebAuthn)** | **Çok Yüksek (Origin'e bağlı imza)** | **Minimum (DB'de sadece public key)** | **Tek dokunuş (FaceID / TouchID)** |

> **Altın Kural:** Yeni bir sistem kuruyorsanız Passkeys'i "sonra ekleriz" listesine atmayın. Spring Security 6.4+ ve 7.0 ile yerleşik WebAuthn/Passkeys desteği birkaç satır konfigürasyonla kutudan hazır gelir.

## Spring Security ile Modern Güvenlik Mimarisi

Şimdi bu teoriyi modern **Java 25 + Spring Boot 3.4+/4.0 + Spring Security** koduna dökelim. İlk olarak, hem Passkeys destekli kullanıcı girişini hem de OAuth 2.1 Resource Server (JWT doğrulama) korumasını temiz, fail-closed bir yapıda nasıl kurduğumuza bakalım.

### 1. API Katmanı: OAuth 2.1 Resource Server ve JWT Dönüştürücü

```java
package com.example.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.annotation.Order;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationConverter;
import org.springframework.security.oauth2.server.resource.authentication.JwtGrantedAuthoritiesConverter;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    @Order(1)
    SecurityFilterChain apiSecurityFilterChain(HttpSecurity http) throws Exception {
        return http
                .securityMatcher("/api/**")
                .csrf(csrf -> csrf.disable()) // Yalnızca stateless Bearer token API'leri için
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/public/health").permitAll()
                        .requestMatchers("/api/admin/**").hasRole("ADMIN")
                        .requestMatchers("/api/**").authenticated()
                        .anyRequest().denyAll() // Fail-Closed varsayılanı
                )
                .oauth2ResourceServer(oauth2 -> oauth2
                        .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthenticationConverter()))
                )
                .build();
    }

    @Bean
    @Order(2)
    SecurityFilterChain webLoginFilterChain(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/login", "/webauthn/**", "/error").permitAll()
                        .anyRequest().authenticated()
                )
                // Spring Security yerleşik Passkeys (WebAuthn) desteği
                .webAuthn(webAuthn -> webAuthn
                        .rpName("Ornek SaaS Platformu")
                        .rpId("app.ornek.com")
                        .allowedOrigins("https://app.ornek.com")
                )
                .build();
    }

    private JwtAuthenticationConverter jwtAuthenticationConverter() {
        var scopesConverter = new JwtGrantedAuthoritiesConverter();
        scopesConverter.setAuthorityPrefix("SCOPE_");
        scopesConverter.setAuthoritiesClaimName("scope");

        var converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(scopesConverter);
        return converter;
    }
}
```

### 2. İnce Taneli Yetkilendirme: RBAC Yetmez, ABAC/Sahiplik Şart

Kullanıcının `ROLE_USER` rolüne veya `SCOPE_invoice:read` kapsamına sahip olması, **herkesin** faturasını görebileceği anlamına gelmez. Spring Security'nin `@EnableMethodSecurity` özelliği ile rol kontrolünü kiracı (tenant) ve kaynak sahipliği kontrolüyle birleştiriyoruz:

```java
package com.example.billing;

import org.springframework.security.access.prepost.PostAuthorize;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.stereotype.Service;

import java.util.UUID;

@Service
public class InvoiceQueryService {

    private final InvoiceRepository invoiceRepository;

    public InvoiceQueryService(InvoiceRepository invoiceRepository) {
        this.invoiceRepository = invoiceRepository;
    }

    @PreAuthorize("hasAuthority('SCOPE_invoice:read')")
    @PostAuthorize("returnObject.tenantId().toString() == authentication.token.claims['tenant_id']")
    public InvoiceDto getInvoice(UUID invoiceId, @AuthenticationPrincipal Jwt jwt) {
        UUID tenantId = UUID.fromString(jwt.getClaimAsString("tenant_id"));
        // Veritabanı sorgusunu da en baştan tenantId ile sınırla (Defense in Depth)
        return invoiceRepository.findByIdAndTenantId(invoiceId, tenantId)
                .map(InvoiceDto::from)
                .orElseThrow(() -> new InvoiceNotFoundException(invoiceId));
    }
}
```

Burada Ders 1'deki **Derinlemesine Savunma (Defense in Depth)** ilkesini canlı görüyoruz: Hem SQL sorgusu `tenant_id` ile kısıtlı hem de `@PostAuthorize` dönen nesnenin gerçekten o kiracıya ait olduğunu ikinci kez doğruluyor.

## Gerçek Hayatta Ne Zaman Patlar?

Kimlik ve yetki katmanında en sık karşılaşılan dört üretim felaketi:

1. **JWT'yi "Şifreli" Sanmak:** Standart bir JWT (JWS) şifreli değil, yalnızca Base64Url ile kodlanmış ve imzalanmıştır. İçine T.C. kimlik numarası, maaş bilgisi veya gizli anahtar koyarsanız herkes `jwt.io` üzerinden okur.
2. **`aud` (Audience) ve `iss` (Issuer) Kontrolünü Atlamak:** Aynı kimlik sağlayıcıyı kullanan "Stajyer Portalı" için üretilmiş bir JWT, `aud` doğrulaması yapılmayan "Ödeme API'si" tarafından kabul edilirse ciddi bir yatay yetki ihlali yaşanır. Spring Security'de `spring.security.oauth2.resourceserver.jwt.audiences` özelliğini mutlaka tanımlayın.
3. **Stateless Token Tuzağı ve İptal (Revocation) Eksikliği:** Bir çalışanın işten ayrıldığı veya hesabının ele geçirildiği anda erişimi kesilemiyorsa access token ömrünüz çok uzundur. Kısa ömürlü token (ör. 5 dk) + sunucu taraflı iptal edilebilir refresh token (veya kritik aksiyonlarda token introspection) kullanın.
4. **Filtre Zincirinde `permitAll()` Sızıntısı:** İki `SecurityFilterChain` tanımlarken `@Order` ve `securityMatcher` sırasını yanlış kurmak, hassas bir `/api/internal/**` yolunun yanlışlıkla daha gevşek bir zincire düşmesine yol açabilir. Her zaman entegrasyon testiyle (`@WithMockUser` ve anonim isteklerle) reddedilme durumlarını doğrulayın.

## Özet ve Altın Kurallar

- **AuthN ve AuthZ'yi ayırın:** Kimlik doğrulama için **OIDC + Passkeys**, yetkilendirme için **OAuth 2.1 + ince taneli metod güvenliği** kullanın.
- **OAuth 2.1 disiplininden şaşmayın:** PKCE her istemcide zorunludur; Implicit ve Password Grant tarihe karıştı; SPA'larda token'ı tarayıcıda değil BFF arkasında tutun.
- **Parolayı emekli edin:** Passkeys (WebAuthn), alan adına bağlı kriptografik imza ile oltalama saldırılarını matematiksel olarak etkisiz kılar.
- **Yetkiyi hem sorguda hem katmanda doğrulayın:** Spring Security filtre zincirini `anyRequest().denyAll()` ile fail-closed kurun ve kaynak sahipliğini mutlaka kontrol edin.

## Pratik Görev

Spring Boot 3.4+ (veya 4.0) ile küçük bir `DocumentApi` servisi oluşturun:

1. `SecurityFilterChain` içinde `/api/documents/**` uç noktasını OAuth 2.1 JWT Resource Server ile koruyun ve `anyRequest().denyAll()` kuralını ekleyin.
2. `DocumentService.getDocument(UUID id)` metoduna `@PreAuthorize("hasAuthority('SCOPE_doc:read')")` ekleyin ve JWT içindeki `sub` (kullanıcı kimliği) ile belgenin sahibini karşılaştırın.
3. `MockMvc` ve `SecurityMockMvcRequestPostProcessors.jwt()` kullanarak şu üç testi yazın: (a) tokensız istek `401 Unauthorized` dönmeli, (b) yanlış scope'lu token `403 Forbidden` dönmeli, (c) doğru scope ama başka kullanıcının belgesi `403 Forbidden` dönmeli.

Bir sonraki derste, kimlik kapısından geçmeyi başaran (veya kapıyı dolanan) saldırganların en sevdiği silahlara geçiyoruz: **Injection, XSS, CSRF, SSRF ve IDOR** savunması.

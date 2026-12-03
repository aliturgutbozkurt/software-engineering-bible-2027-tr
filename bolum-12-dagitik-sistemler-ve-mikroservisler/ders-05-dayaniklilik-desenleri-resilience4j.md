# Bölüm 12 — Ders 5: Dayanıklılık Desenleri: Resilience4j ile Circuit Breaker, Retry, Bulkhead ve Timeout

Titanic'i hatırlarsın: Geminin gövdesi, bir bölme su aldığında tüm gemi batmasın diye su geçirmez bölmelere (**bulkhead**) ayrılmıştı. Evindeki sigorta kutusu da aynı mantıkla çalışır: Tost makinesi kısa devre yaptığında sigorta (**circuit breaker**) atar ve tüm evin yanmasını engeller.

Dağıtık sistemlerde de arıza bir ihtimal değil, takvim meselesidir. Ders 1'de ağın bölüneceğini, Ders 2'de senkron çağrıların domino etkisi yaratacağını, Ders 3 ve 4'te ise mesajlaşma ve dağıtık transaction'ların inceliklerini gördük. Şimdi Bölüm 12'nin finalinde, kaçınılmaz arızalar yaşandığında sistemimizin zarifçe ayakta kalmasını sağlayan dört büyük zırhı — **Timeout, Retry, Bulkhead ve Circuit Breaker** desenlerini — **Resilience4j** ve modern **Spring Boot** ile uygulamaya alıyoruz.

---

## 1. Dört Büyük Zırh: Kim Neyi Korur?

Tek bir desen her derde deva değildir; bu dört mekanizma bir arada, katmanlı bir savunma hattı oluşturur:

| Desen | Çözdüğü Problem | Ne Yapar? | En Kritik Ayar |
| :--- | :--- | :--- | :--- |
| **Timeout** | Sonsuza kadar asılı kalan ağ çağrıları | Belirli sürede yanıt gelmezse bağlantıyı keser | `connectTimeout` + `readTimeout` |
| **Retry (+ Jitter)** | Anlık ağ hıçkırıkları, geçici 503'ler | Başarısız isteği artan ve **rastgele** aralıklarla yineler | `maxAttempts`, `exponentialBackoff`, `jitter` |
| **Bulkhead** | Yavaş bir servisin tüm kaynakları sömürmesi | Her dış bağımlılığa sabit eşzamanlılık kotası ayırır | `maxConcurrentCalls` (Semaphore) |
| **Circuit Breaker** | Çökmüş bir servise boşuna yüklenmek | Hata oranı eşiği aşınca devreyi açar, anında fallback döner | `failureRateThreshold`, `waitDurationInOpenState` |

Circuit Breaker'ın çalışma mantığı, üç durumlu zarif bir durum makinesidir:

```text
               Hata oranı >= %50 (son 20 çağrı)
  +--------+ ------------------------------------> +--------+
  | CLOSED |                                       |  OPEN  | (Anında fallback!)
  +--------+ <---- Test çağrıları başarılı ------- +--------+
      ^                                                |
      |                                    waitDuration (örn. 30 sn)
      |                                                v
      |         Test çağrıları başarısız        +-----------+
      +-----------------------------------------| HALF_OPEN |
                                                +-----------+
```

* **CLOSED (Kapalı):** Her şey normal, trafik akar. Resilience4j arka planda kayan pencere (sliding window) ile hata ve yavaş çağrı oranını ölçer.
* **OPEN (Açık):** Karşı servis can çekişiyor! İstekler karşıya **hiç gönderilmeden** milisaniyeler içinde reddedilir (fail-fast) veya `fallback` çalışır. Hem kendi kaynaklarını korursun hem de karşı servise toparlanması için nefes aldırırsın.
* **HALF_OPEN (Yarı Açık):** Bekleme süresi dolunca devre az sayıda deneme isteği (ör. 3 istek) geçirir. Başarılıysa `CLOSED`'a döner; hâlâ bozuksa tekrar `OPEN` olur.

---

## 2. Spring Boot ve Resilience4j ile Zırhı Kuşanmak

İlk kural: **Resilience4j'den önce HTTP istemcine mutlaka Timeout koy!** Timeout olmadan Circuit Breaker'ın yavaşlığı fark etmesi çok geç olur. Spring Boot 3.4+/4.0'da `RestClient` ile net timeout tanımlamak çocuk oyuncağıdır:

```java
@Bean
RestClient paymentRestClient(RestClient.Builder builder) {
    var factory = new JdkClientHttpRequestFactory(
            HttpClient.newBuilder()
                    .connectTimeout(Duration.ofSeconds(2))
                    .build());
    factory.setReadTimeout(Duration.ofSeconds(3));

    return builder
            .baseUrl("https://payments.internal")
            .requestFactory(factory)
            .build();
}
```

Şimdi `application.yml` içinde Resilience4j ayarlarımızı yapalım. Dikkat et: Retry'da **`enableRandomizedWait: true` (Jitter)** açıyoruz ki 500 pod aynı milisaniyede tekrar saldırıp karşı servisi kendi ellerimizle DDoS'lamasın!

```yaml
resilience4j:
  circuitbreaker:
    instances:
      recommendationApi:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 20
        minimumNumberOfCalls: 10
        failureRateThreshold: 50
        slowCallRateThreshold: 80
        slowCallDurationThreshold: 2s
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
        recordExceptions:
          - java.io.IOException
          - org.springframework.web.client.HttpServerErrorException
        ignoreExceptions:
          - org.springframework.web.client.HttpClientErrorException$BadRequest # 400 devreyi açmasın!
  retry:
    instances:
      recommendationApi:
        maxAttempts: 3
        waitDuration: 500ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        enableRandomizedWait: true # Jitter! Thundering Herd'ü önler
  bulkhead:
    instances:
      recommendationApi:
        maxConcurrentCalls: 25
        maxWaitDuration: 100ms
```

Artık servis katmanımızda bu zırhı tertemiz anotasyonlarla uygulayabiliriz. `RecommendationService` çökerse veya yavaşlarsa, kullanıcı boş sayfa yerine popüler ürünlerden oluşan güvenli bir **fallback** listesi görecek:

```java
package com.bible.catalog;

import io.github.resilience4j.bulkhead.annotation.Bulkhead;
import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

import java.util.List;
import java.util.UUID;

@Service
public class RecommendationClientService {

    private static final Logger log = LoggerFactory.getLogger(RecommendationClientService.class);

    private final RestClient restClient;
    private final PopularProductsCache popularCache;

    public RecommendationClientService(RestClient restClient, PopularProductsCache popularCache) {
        this.restClient = restClient;
        this.popularCache = popularCache;
    }

    @Retry(name = "recommendationApi")
    @CircuitBreaker(name = "recommendationApi", fallbackMethod = "fallbackRecommendations")
    @Bulkhead(name = "recommendationApi")
    public List<ProductSummary> getPersonalized(UUID userId) {
        return restClient.get()
                .uri("/api/v1/recommendations/{userId}", userId)
                .retrieve()
                .body(new ParameterizedTypeReference<>() {});
    }

    // Fallback: Kesinlikle yeni bir kırılgan ağ çağrısı yapmamalı, hızlı ve güvenli olmalı!
    @SuppressWarnings("unused")
    private List<ProductSummary> fallbackRecommendations(UUID userId, Throwable cause) {
        log.warn("Öneri servisi devre dışı, popüler ürünlere dönülüyor. userId={}, sebep={}",
                userId, cause.getClass().getSimpleName());
        return popularCache.getTopTen();
    }

    public record ProductSummary(UUID id, String title, int priceCents) {}
}
```

> **Mühendis Notu:** Resilience4j, Spring Boot Actuator ve **Micrometer / OpenTelemetry** ile doğuştan entegredir. `resilience4j_circuitbreaker_state` metriğini Grafana panona eklediğinde, hangi dış bağımlılığın devresinin `OPEN` durumuna geçtiğini anında görebilirsin.

---

## 3. Sıralama ve 2027'nin Virtual Threads Gerçeği

Resilience4j anotasyonlarını aynı metotta birleştirdiğinde **çalışma sırası (aspect order)** hayati önem taşır. Varsayılan Spring Resilience4j sırası dıştan içe şöyledir:

```text
İstek -> Retry -> CircuitBreaker -> RateLimiter -> TimeLimiter -> Bulkhead -> [Dış Çağrı]
```

Neden `Retry`, `CircuitBreaker`'ın dışındadır? Çünkü devre `OPEN` olduğunda `CircuitBreaker` hemen `CallNotPermittedException` fırlatır ve `Retry` (eğer bu hatayı yoksayıyorsa) veya fallback devreye girer; aksi halde her bir Retry denemesi kapalı devreye gereksiz gürültü basardı.

> **Altın Kural:** Java 21–25 LTS ve **Virtual Threads** kullanıyorsan, `ThreadPoolBulkhead` yerine mutlaka **Semaphore Bulkhead** (`@Bulkhead`, varsayılan tip) tercih et! Virtual Threads zaten sınırsız ucuz thread sağlar; amacın thread havuzu açmak değil, karşı servise aynı anda giden eşzamanlı istek sayısını (`maxConcurrentCalls`) sınırlamaktır.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Idempotent Olmayan İsteklere Retry Koymak:** Ders 4'ü hatırla! `POST /payments/charge` isteğinde *read timeout* aldın diye otomatik Retry yaparsan, ödeme aslında karşıda işlenmişse müşteriden **iki kez para çekersin**. Retry'ı yalnızca `GET` gibi doğal olarak idempotent işlemlerde veya `Idempotency-Key` başlığı destekleyen API'lerde kullan.
2. **Jitter Olmadan Retry Yapmak (Retry Storm):** Servis 3 saniye koptuğunda 10.000 istemci aynı anda 1. saniyede, sonra 2. saniyede tekrar vurursa, tam ayağa kalkmaya çalışan veritabanını tekrar yere serersin. Exponential backoff + randomized jitter şarttır.
3. **4xx İstemci Hatalarıyla Devreyi Açmak:** Kullanıcının gönderdiği geçersiz TC kimlik numarası yüzünden karşı servis `400 Bad Request` döndü diye Circuit Breaker'ı açarsan, bir kullanıcının hatası tüm sistemi kilitler. `ignoreExceptions` ile 4xx hatalarını mutlaka dışarıda bırak.
4. **Kırılgan Fallback Yazmak:** Fallback metodunun içinde başka bir veritabanı sorgusu veya başka bir mikroservise HTTP çağrısı yapmak, yangını benzinle söndürmektir. Fallback ya bellek içi önbellekten dönmeli ya da statik/güvenli bir varsayılan değer üretmelidir.

---

## Özet ve Altın Kurallar

* **Timeout'suz ağ çağrısı üretimde saatli bombadır:** Her `RestClient`, gRPC ve veritabanı bağlantısına mutlaka sıkı connect/read timeout tanımla.
* **Retry'a mutlaka Exponential Backoff + Jitter ekle** ve yalnızca idempotent işlemlerde uygula.
* **Bulkhead ile hasarı izole et:** Virtual Threads çağında `Semaphore Bulkhead` kullanarak yavaş bir bağımlılığın tüm servisini boğmasını önle.
* **Circuit Breaker ile fail-fast ol:** Çökmüş bir servise saniyede binlerce istek yağdırmak yerine devreyi aç, güvenli bir fallback dön ve `resilience4j_circuitbreaker_state` metriklerini izle.

---

## Pratik Görev

Spring Boot 3.4+, **Resilience4j** ve **WireMock** kullanarak kendi dayanıklılık laboratuvarını kur:
1. WireMock ile `/api/v1/recommendations/{userId}` endpoint'ini ilk 10 istekte **500 Internal Server Error** (veya 5 saniye gecikme) dönecek şekilde yapılandır.
2. Yukarıdaki `RecommendationClientService` sınıfını `RestClient` timeout (2 sn), `@CircuitBreaker` (sliding window: 10, failure threshold: %50) ve `@Retry` (3 deneme, jitter açık) ile birlikte çalıştır.
3. Bir entegrasyon testinde 10 başarısız çağrıdan sonra Circuit Breaker'ın **OPEN** durumuna geçtiğini, 11. çağrının WireMock'a **hiç ulaşmadan** (< 5 ms içinde) `fallbackRecommendations` döndüğünü doğrula.

Böylece **Bölüm 12: Dağıtık Sistemler ve Mikroservis Mimarisi** yolculuğumuzu tamamladık. Artık dağıtık dünyanın fizik kurallarını, servislerin nasıl konuşacağını, olay akışlarını, dağıtık veri bütünlüğünü ve arızalara karşı nasıl zırhlanacağını biliyorsun!

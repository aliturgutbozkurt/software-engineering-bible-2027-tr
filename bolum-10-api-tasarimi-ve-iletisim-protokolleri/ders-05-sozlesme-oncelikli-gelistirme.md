# Bölüm 10 — Ders 5: Sözleşme Öncelikli Geliştirme: OpenAPI 3.1, Protobuf ve Contract Testing

Bir mikroservis projesinde en pahalı cümle hangisidir, bilir misiniz? *"Staging ortamında her şey çalışıyordu ama ödeme ekibi `status` alanını `PAID` yerine `COMPLETED` yapmış, kimseye söylememiş!"*

Eski usul ekiplerde işler şöyle yürür: Backend ekibi kodu yazar, üç hafta sonra Confluence'a (kimsenin güncellemediği) bir JSON örneği yapıştırır, frontend ve diğer servisler buna göre kod yazar. Sonra 20 servisi tek bir ortak test (staging) ortamında ayağa kaldırıp uçtan uca (E2E) test koşmaya çalışırsınız. Bir servis çöker, tüm şirketin deployment kuyruğu kilitlenir.

Bölüm 10 boyunca REST'ten (Ders 1), GraphQL ve gRPC'den (Ders 2), gerçek zamanlı akışlardan (Ders 3) ve API Gateway/BFF katmanından (Ders 4) konuştuk. Şimdi tüm bu parçaları birbirine milimetrik hassasiyetle bağlayan tutkalı yerleştiriyoruz: **Sözleşme Öncelikli Geliştirme (Contract-First Development)** ve **Contract Testing**. 2027'de API şemaları artık sadece insanlar için dokümantasyon değil; CI/CD boru hatlarının hakemi, kod üreteçlerinin kaynağı ve yapay zekâ kodlama ajanlarının (Agentic Coding) rehberidir.

---

## Code-First mü, Contract-First mü? Neden Şema Önce Gelir?

"Önce Java controller'ını yazalım, `springdoc-openapi` otomatik Swagger üretsin" yaklaşımı (**Code-First**) küçük ve tek ekibin yönettiği projelerde hızlıdır. Ama birden fazla ekip, mobil istemci, harici iş ortağı veya yapay zekâ ajanı aynı API'yi tükettiğinde **Contract-First (API-First)** açık ara kazanır.

| Kriter | Code-First | Contract-First (API-First) |
|---|---|---|
| **Başlangıç Hızı** | Tek ekip için çok hızlı | Başlangıçta kısa bir tasarım toplantısı gerektirir |
| **Paralel Geliştirme** | Frontend/tüketici backend'i bekler | Şemadan anında mock sunucu üretilir, herkes paralel çalışır |
| **Tasarım Kalitesi** | Kod detayları (Java/JPA) API'ye sızabilir | Tüketici odaklı, temiz ve tutarlı tasarım |
| **Breaking Change Kontrolü** | Genellikle prodüksiyonda fark edilir | PR aşamasında otomatik linter/diff ile yakalanır |

> **Altın Kural:** Bir API'yi yazmadan önce tüketici ekiple birlikte sadece 30 dakikalık bir şema incelemesi (Design Review) yapın. Yanlış bir alan adını PR'da düzeltmek 2 dakika, prodüksiyonda düzeltmek 2 yıl sürer.

---

## OpenAPI 3.1 ile REST Sözleşmeleri ve Kod Üretimi

**OpenAPI 3.1**, eski 3.0 sürümünün aksine **JSON Schema Draft 2020-12** ile %100 uyumludur. Artık `nullable: true` gibi garip özel anahtar kelimeler yerine standart `type: ["string", "null"]` kullanabilir, webhook'ları resmen tanımlayabilir ve Ders 1'de gördüğümüz RFC 9457 `ProblemDetail` şemalarını yeniden kullanılabilir bileşen olarak paylaşabilirsiniz:

```yaml
openapi: 3.1.0
info:
  title: Payment API
  version: 1.0.0
paths:
  /api/v1/payments:
    post:
      operationId: createPayment
      parameters:
        - name: Idempotency-Key
          in: header
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PaymentRequest'
      responses:
        '201':
          description: Ödeme oluşturuldu
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PaymentResponse'
        '422':
          description: İş kuralı ihlali (RFC 9457)
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/ProblemDetail'
```

Contract-First yaklaşımında bu YAML dosyasını Git'te tutarsınız ve Maven/Gradle aşamasında **`openapi-generator`** ile hem sunucu tarafındaki Spring Controller arayüzlerini (`record` DTO'larıyla birlikte) hem de Ders 2'de gördüğümüz **`@HttpExchange` Spring HTTP Interfaces** istemci kodlarını otomatik üretirsiniz. Kimse elle DTO kopyalayıp tip hatası yapmaz!

---

## Protobuf ve Buf ile Kırıcı Değişikliklere Kırmızı Kart

Ders 2'de gRPC ve Protobuf'un hızından bahsettik. Ancak Protobuf'un çok tehlikeli bir kuralı vardır: **Protobuf alan adlarını değil, alan numaralarını (tag) taşır.** Bir alanı silip onun numarasını (örneğin `2`) başka bir alana verirseniz, eski istemcilerle yeni sunucular sessizce bozuk veri okur!

Bu yüzden bir alanı kaldırdığınızda numarasını ve adını mutlaka **`reserved`** ile kilitlemelisiniz:

```protobuf
message PaymentEvent {
  reserved 2;
  reserved "legacy_card_type";

  string payment_id = 1;
  int64 amount_minor_units = 3;
  string currency = 4;
}
```

2027'de bunu insan dikkatine bırakmıyoruz. **Buf CLI** aracını CI/CD boru hattına tek satırla eklediğinizde, bir geliştirici yanlışlıkla kırıcı bir değişiklik (örneğin bir alanın tipini `int64`'ten `string`'e çevirmek) yaptığı anda Pull Request kırmızı yanar ve merge edilemez:

```bash
# Stil ve en iyi pratik kontrolü
buf lint

# main branch'ine göre kırıcı değişiklik (breaking change) kontrolü
buf breaking --against '.git#branch=main'
```

REST dünyasında ise aynı işi **`oasdiff`** veya **Spectral** linter ile OpenAPI 3.1 dosyalarınız üzerinde otomatik çalıştırabilirsiniz.

---

## Contract Testing: Staging Ortamını Yakmadan Güvenle Deploy Etmek

Şemanız harika, linter'lar yeşil. Peki Sipariş Servisi'nin (Consumer) Ödeme Servisi'nden (Provider) gerçekten beklediği alanları ve durum kodlarını bozmadığından nasıl emin olacaksınız? Her PR'da 20 servisi birden ayağa kaldırıp yavaş, kırılgan (flaky) E2E testler koşarak mı? Hayır!

**Consumer-Driven Contract Testing (CDCT)** (Pact veya Spring Cloud Contract) bu problemi tersine çevirir. Tüketici (Consumer) beklentisini bir sözleşme (Pact/Contract) dosyasına yazar, bu sözleşme bir Broker'a yüklenir ve Sağlayıcı (Provider) kendi CI boru hattında —diğer servisleri hiç ayağa kaldırmadan, sadece saniyeler içinde— bu sözleşmeyi karşıladığını doğrular:

```text
  [Order Service - Consumer]                     [Payment Service - Provider]
             |                                                |
   1. Unit testte beklentiyi                                  |
      Pact Mock ile doğrula                                   |
             |                                                |
             +--- 2. Sözleşmeyi (JSON) Broker'a yükle ------->|
                                                              |
                                      3. Provider CI'da sözleşmeyi çek,
                                         kendi controller'ına karşı koş!
                                                              |
             |<-- 4. "can-i-deploy?" -> YEŞİL (Güvenle çık) --+
```

Spring Boot ve JUnit 5 ile bir **Pact Consumer** testi yazmak son derece okunaklıdır:

```java
@ExtendWith(PactConsumerTestExt.class)
class PaymentClientPactTest {

    @Pact(consumer = "order-service", provider = "payment-service")
    V4Pact createPaymentPact(PactDslWithProvider builder) {
        return builder
            .given("Müşterinin yeterli bakiyesi var")
            .uponReceiving("Geçerli bir ödeme oluşturma isteği")
                .path("/api/v1/payments")
                .method("POST")
                .headers("Idempotency-Key", "550e8400-e29b-41d4-a716-446655440000")
                .body(new PactDslJsonBody()
                    .stringType("orderId", "ORD-101")
                    .integerType("amountMinorUnits", 15000))
            .willRespondWith()
                .status(201)
                .body(new PactDslJsonBody()
                    .uuid("paymentId")
                    .stringValue("status", "AUTHORIZED"))
            .toPact(V4Pact.class);
    }

    @Test
    @PactTestFor(pactMethod = "createPaymentPact")
    void shouldDeserializeAuthorizedPayment(MockServer mockServer) {
        PaymentClient client = PaymentClientFactory.create(mockServer.getUrl());
        PaymentResponse response = client.create("550e8400-e29b-41d4-a716-446655440000",
            new PaymentRequest("ORD-101", 15000));

        assertThat(response.status()).isEqualTo("AUTHORIZED");
    }
}
```

Eğer Ödeme Servisi yarın `status` alanını `AUTHORIZED` yerine `APPROVED` yaparsa, kendi CI pipeline'ındaki Provider Verification testi anında patlar ve hatayı daha kod merge edilmeden yakalarsınız.

> **Mühendis Notu:** Contract Testing, iş mantığını (business logic) test etmek için değildir! "İndirim %10 doğru hesaplandı mı?" sorusu unit testin işidir. Contract Testing sadece tek bir soruya cevap verir: **"İki servis hâlâ aynı dili konuşuyor mu?"**

---

## Sık Yapılan Hatalar ve Tuzaklar

- **Şemayı yazıp CI'a bağlamamak:** OpenAPI dosyanız koddan koptuğu gün sadece "süslü bir yalan" haline gelir. Ya şemadan kod üretin ya da her build'de gerçek controller'ların şemayla birebir uyuştuğunu doğrulayın.
- **Contract testlerde kesin değerlere (hardcoded) bağımlı olmak:** Sözleşmede `paymentId` için sabit bir UUID beklemek yerine tip/format eşleştiricileri (`uuid()`, `stringType()`, `integerType()`) kullanın; yoksa her rastgele ID üretiminde testleriniz kırılır.
- **Protobuf'ta alan numaralarını geri dönüştürmek:** Silinen bir alanın numarasını `reserved` yapmadan yeni bir alana atamak, dağıtık sistemlerde debug etmesi en zor sessiz veri bozulmasına yol açar.
- **Contract testleri tüm E2E testlerin yerine koymak:** Contract testler entegrasyon hatalarının %90'ını saniyeler içinde yakalar; ama prodüksiyon öncesi kritik iş akışları (örneğin uçtan uca gerçek bir ödeme) için hâlâ az sayıda, akıllıca seçilmiş smoke/E2E testine ihtiyacınız vardır.

---

## Özet ve Altın Kurallar

1. **Önce sözleşme, sonra kod:** Birden fazla ekibin dokunduğu her API'de OpenAPI 3.1 veya `.proto` şemasını ilk gün yaz; paralel geliştirmeyi ve yapay zekâ araçlarının doğruluğunu katla.
2. **Breaking change'i insana değil, CI'a bırak:** Protobuf için `buf breaking`, OpenAPI için `oasdiff` kontrollerini her Pull Request'te zorunlu kapı (quality gate) yap.
3. **E2E ortamı yerine Contract Testing ile ölçeklen:** Pact veya Spring Cloud Contract kullanarak servislerin bağımsız, hızlı ve korkusuzca prodüksiyona çıkabilmesini (`can-i-deploy`) sağla.
4. **Sözleşmeler yaşayan belgelerdir:** Bölüm 10'daki tüm ilkeler —RFC 9457 hataları, Cursor Pagination, Idempotency-Key ve versiyonlama— doğrudan OpenAPI/Protobuf sözleşmenizde açıkça yer almalıdır.

---

## Pratik Görev

Bölüm 10'u taçlandıracak küçük bir **Contract-First & Contract Testing** boru hattı kurun:
1. Bir `orders-api.yaml` (**OpenAPI 3.1**) dosyası yazın; içine Ders 1'deki `Idempotency-Key` başlığını, Cursor Pagination yanıtını ve RFC 9457 `422` hatasını ekleyin.
2. Maven/Gradle'da `openapi-generator` eklentisiyle bu dosyadan Java 25 `record` DTO'larını ve Spring Controller arayüzünü otomatik üretin.
3. Ardından `oasdiff` (veya bir `.proto` dosyası için `buf breaking`) komutunu yerel Git deponuzda çalıştırıp bir alanın tipini değiştirerek kırıcı değişikliğin (breaking change) nasıl otomatik yakalandığını gözlemleyin.
4. Son adım olarak bir tüketici servis için **Pact** (veya **Spring Cloud Contract**) testi yazıp sağlayıcı servisin doğrulama testini başarıyla geçirin. Tebrikler — artık 2027 standartlarında bir API mimarısınız!

# Bölüm 10 — Ders 2: GraphQL, gRPC ve Spring HTTP Interfaces: Hangisi Ne Zaman Parlar?

Ders 1'de RESTful API'lerin altın kurallarını konuştuk; kaynak odaklı URL'ler, RFC 9457 hataları ve idempotency ile jilet gibi bir servis yazdık. Ama gerçek hayatın bir huyu vardır: Tam "bu iş tamam" dediğinizde karşınıza iki farklı ekip çıkar.

Önce mobil ekip gelir: *"Ana ekranı çizmek için `/users/me`, `/orders?limit=5`, `/recommendations` ve `/notifications/unread` olmak üzere 4 ayrı REST çağrısı yapıyoruz. Üstelik `/orders` bize ihtiyacımız olmayan 42 alan dönüyor; kullanıcının 4G kotası ve pil ömrü eriyor!"* Beş dakika sonra ise platform ekibi kapıyı çalar: *"Ödeme servisi ile dolandırıcılık (fraud) motoru saniyede 40.000 kez konuşuyor. JSON serialize/deserialize etmekten CPU'nun %35'ini çöpe atıyoruz; bulut faturamız (FinOps) alarm veriyor!"*

İşte tam burada mühendisliğin en kritik sorusu devreye girer: **Her çiviye REST çekiciyle mi vuracağız, yoksa alet çantasındaki diğer ustaları mı sahneye alacağız?** 2027 ekosisteminde GraphQL, gRPC ve Spring'in modern `HTTP Interfaces` yaklaşımı birbirinin düşmanı değil; doğru yerde kullanıldığında birbirini tamamlayan süper güçlerdir. Gelin hangisinin nerede parladığına yakından bakalım.

---

## GraphQL: İstemciye "Ne İstiyorsan Onu Al" Özgürlüğü

GraphQL, istemcinin sunucuya sabit bir endpoint yerine bir **veri grafiği sorgusu** gönderdiği bir sorgulama dilidir. Over-fetching (ihtiyacından fazla alan çekme) ve under-fetching (tek ekran için 5 farklı istek atma) dertlerini tek hamlede çözer. Özellikle web, iOS, Android ve hatta yapay zekâ ajan arayüzlerinin aynı backend'den çok farklı veri kesitlerine ihtiyaç duyduğu senaryolarda parlar.

Ancak GraphQL'in ünlü bir karanlık tarafı vardır: **N+1 Problemi**. 20 siparişi çekip her siparişin müşteri bilgisini ayrı ayrı veritabanına sorarsanız, tek bir HTTP isteği arka planda 21 SQL sorgusuna dönüşür. Spring for GraphQL, bunu `@BatchMapping` (DataLoader deseni) ile zarifçe çözer:

```java
@Controller
public class OrderGraphQlController {

    private final OrderRepository orderRepository;
    private final CustomerService customerService;

    public OrderGraphQlController(OrderRepository orderRepository, CustomerService customerService) {
        this.orderRepository = orderRepository;
        this.customerService = customerService;
    }

    @QueryMapping
    public List<OrderDto> recentOrders(@Argument int limit) {
        return orderRepository.findRecent(Math.min(limit, 50));
    }

    // 20 sipariş için 20 ayrı sorgu yerine tek bir toplu (IN) sorgu atar!
    @BatchMapping(typeName = "Order", field = "customer")
    public Map<OrderDto, CustomerDto> customer(List<OrderDto> orders) {
        Set<UUID> customerIds = orders.stream()
            .map(OrderDto::customerId)
            .collect(Collectors.toSet());

        Map<UUID, CustomerDto> customersById = customerService.findAllByIds(customerIds);
        return orders.stream()
            .collect(Collectors.toMap(o -> o, o -> customersById.get(o.customerId())));
    }
}
```

> **Mühendis Notu:** GraphQL'i herkese açık (public) bir API olarak sunuyorsanız mutlaka **sorgu derinliği (max query depth)** ve **karmaşıklık (complexity) limiti** koyun. Aksi hâlde kötü niyetli biri `{ user { friends { friends { friends { ... } } } } }` gibi 15 katmanlı bir sorguyla veritabanınızı tek istekte dize getirebilir.

---

## gRPC ve Protobuf: Mikroservisler Arası Işık Hızında İletişim

İç ağdaki mikroservisler arası (east-west) iletişimde JSON'ın insan tarafından okunabilir olması bize hiçbir şey kazandırmaz; aksine bant genişliği ve CPU maliyeti olarak geri döner. **gRPC**, veriyi metin tabanlı JSON yerine ikili (binary) **Protocol Buffers (Protobuf)** formatında taşır ve altında **HTTP/2** (multiplexing, başlık sıkıştırma, çift yönlü akış/streaming) kullanır.

Sonuç? JSON/REST'e kıyasla genellikle **3 ila 7 kat daha düşük serileştirme gecikmesi**, çok daha küçük paket boyutları ve `.proto` dosyası sayesinde diller arası (Java servisinden Go veya Python AI servisine) taş gibi katı bir tip güvenliği!

Önce sözleşmeyi `.proto` dosyasında tanımlarsınız:

```protobuf
syntax = "proto3";
package fraud.v1;

service FraudCheckService {
  rpc Evaluate (FraudRequest) returns (FraudResponse);
}

message FraudRequest {
  string transaction_id = 1;
  int64 amount_minor_units = 2; // 150.50 TL -> 15050 (floating-point hatası yok!)
  string currency = 3;
}

message FraudResponse {
  bool approved = 1;
  double risk_score = 2;
}
```

2027 yılında Spring ekosisteminde resmi **Spring gRPC** desteği ve Java 21–25 **Virtual Threads** birleştiğinde, yüksek eşzamanlılıklı gRPC servisleri yazmak sıradan bir Spring bean yazmak kadar kolaydır:

```java
@Service
public class FraudCheckGrpcService extends FraudCheckServiceGrpc.FraudCheckServiceImplBase {

    private final RiskEngine riskEngine;

    public FraudCheckGrpcService(RiskEngine riskEngine) {
        this.riskEngine = riskEngine;
    }

    @Override
    public void evaluate(FraudRequest request, StreamObserver<FraudResponse> responseObserver) {
        RiskResult result = riskEngine.score(request.getTransactionId(), request.getAmountMinorUnits());

        FraudResponse response = FraudResponse.newBuilder()
            .setApproved(result.isApproved())
            .setRiskScore(result.score())
            .build();

        responseObserver.onNext(response);
        responseObserver.onCompleted();
    }
}
```

> **Altın Kural:** gRPC'yi tarayıcıdan (browser) doğrudan çağırmak için ekstra proxy (gRPC-Web veya Envoy) gerekir. Bu yüzden altın standart şudur: **Dış dünyada (north-south) REST veya GraphQL, iç ağda (east-west) yüksek trafikli servisler arasında gRPC.**

---

## Spring HTTP Interfaces: Feign'e Veda, Modern RestClient'a Merhaba

Peki her iç servis haberleşmesi için gRPC ve `.proto` derleme zinciri kurmak şart mı? Kesinlikle hayır! Saniyede 50–500 istek alan, basit CRUD veya üçüncü parti entegrasyonu yapan bir servis için gRPC bazen sineği top mermisiyle vurmaktır.

Eski günlerde Spring Cloud OpenFeign veya `RestTemplate` kullanırdık. 2027'de Spring Boot 3.4+/4.0 dünyasında ikisinin de pabucu dama atıldı. Artık elimizde **`RestClient`** (senkron ama Java Virtual Threads ile milyonlarca isteği bloke etmeden yönetebilen modern istemci) ve bunun üzerine oturan deklaratif **Spring HTTP Interfaces** (`@HttpExchange`) var.

Sıfır ek bağımlılık, sıfır boilerplate:

```java
@HttpExchange(url = "/api/v1/inventory", accept = "application/json")
public interface InventoryClient {

    @GetExchange("/{sku}")
    InventoryItemResponse getStock(@PathVariable String sku);

    @PostExchange("/reservations")
    ReservationResponse reserve(@RequestBody ReservationRequest request);
}
```

Spring Boot 4.0 ile gelen `@ImportHttpServices` veya standart `HttpServiceProxyFactory` üzerinden bu arayüzü doğrudan bir Spring Bean olarak enjekte edersiniz; üstelik Micrometer/OpenTelemetry izleme başlıkları (`traceparent`) ve Resilience4j devre kesicileri (circuit breaker) bu çağrıya kendiliğinden yapışır:

```java
@Configuration
@ImportHttpServices(group = "inventory", types = InventoryClient.class)
public class HttpClientsConfig {

    @Bean
    RestClientHttpServiceGroupConfigurer inventoryGroupConfigurer() {
        return groups -> groups.filterByName("inventory")
            .forEachClient((group, builder) -> builder
                .baseUrl("https://inventory.internal")
                .requestFactory(new JdkClientHttpRequestFactory()));
    }
}
```

`RestTemplate` gibi hantal değil, `WebClient` gibi reaktif zincir (`Mono`/`Flux`) karmaşası dayatmıyor ve Virtual Threads ile birleşince hem basit hem de yüksek verimli!

---

## Karar Matrisi: Hangisi Ne Zaman Parlar?

Mimari kararları "hype"a göre değil, ölçülebilir trade-off'lara göre veririz:

| Kriter | REST + JSON | GraphQL | gRPC + Protobuf | Spring HTTP Interfaces |
|---|---|---|---|---|
| **En Güçlü Yanı** | Evrensellik, HTTP caching, basitlik | Esnek sorgulama, tek turda çoklu veri | Düşük gecikme, streaming, katı kontrat | Sıfır boilerplate REST tüketimi |
| **Taşıma / Format** | HTTP/1.1–3 / JSON | Genellikle HTTP POST / JSON | HTTP/2 / Binary Protobuf | HTTP/1.1–3 / JSON (RestClient) |
| **Tarayıcı Desteği** | Doğal (Native) | Doğal (Native) | Proxy gerekir (gRPC-Web) | Sunucu-sunucu (JVM istemci) |
| **HTTP Caching (CDN)** | Çok güçlü (`ETag`, `Cache-Control`) | Zor (çoğunlukla `POST`) | Yok (uygulama içi cache) | HTTP standartlarına uyumlu |
| **İdeal Senaryo** | Public API'ler, kaynak odaklı CRUD | Mobil/Web BFF, karmaşık veri grafikleri | Yüksek trafikli iç mikroservisler, AI/ML | Servisler arası orta trafikli REST |

Modern bir 2027 e-ticaret veya SaaS mimarisinde bu teknolojilerin birlikte nasıl dans ettiğini şöyle görebilirsiniz:

```text
  [Web / Mobil İstemci]          [3. Parti İş Ortakları]
           |                                |
      GraphQL (BFF)                    REST (Public)
           |                                |
           v                                v
  +----------------------------------------------------+
  |           API Gateway / Edge Katmanı               |
  +----------------------------------------------------+
           |                                |
   gRPC (Yüksek Hız)            Spring HTTP Interfaces
           |                                |
           v                                v
  [Fraud & AI Scoring]            [Kargo & Bildirim]
```

---

## Sık Yapılan Hatalar ve Tuzaklar

- **Her servisi GraphQL yapmaya çalışmak:** İçerideki iki mikroservisin birbiriyle GraphQL üzerinden konuşması neredeyse her zaman gereksiz karmaşıklıktır; GraphQL bir istemci-sunucu (özellikle BFF) aracıdır, servisler arası RPC protokolü değildir.
- **gRPC'de `float`/`double` ile para tutmak:** `.proto` dosyasında parasal değerleri `double` yapmak yuvarlama felaketlerine yol açar; her zaman `int64` (kuruş/cent cinsinden) veya özel bir `Money` mesaj tipi kullanın.
- **GraphQL'de HTTP önbelleklemesini unutmak:** Tüm sorgular `POST /graphql` adresine gittiği için CDN önbelleklemesini kaybedersiniz; yoğun okunan verilerde **Persisted Queries** (önceden kayıtlı sorgu hash'leri ile `GET` çağrısı) kullanmayı ihmal etmeyin.
- **HTTP Interfaces'te timeout tanımlamamak:** Varsayılan sonsuz veya çok uzun timeout değerleri, yavaşlayan bir dış servisin tüm sisteminizi zincirleme kilitlemesine yol açar. `RestClient` yapılandırmasında her zaman `connectTimeout` ve `readTimeout` belirleyin.

---

## Özet ve Altın Kurallar

1. **Tek bir gümüş kurşun yoktur:** Dışarıya açık standart API'lerde REST, çoklu ekran/mobil esnekliğinde GraphQL, yüksek performanslı iç servis haberleşmesinde gRPC parlar.
2. **GraphQL'de `@BatchMapping` hayat kurtarır:** DataLoader/batching ve sorgu derinliği limiti olmadan GraphQL'i prodüksiyona çıkarmayın.
3. **Spring ekosisteminde `RestTemplate` ve OpenFeign devri kapandı:** Yeni servislerde HTTP tüketimi için `RestClient` + `@HttpExchange` (Spring HTTP Interfaces) ve Virtual Threads ikilisini tercih edin.
4. **Sözleşme her şeydir:** İster `.graphqls`, ister `.proto`, ister OpenAPI olsun; servis sınırlarınızı koddan önce şema ile netleştirin (Ders 5'te bunu derinlemesine inceleyeceğiz).

---

## Pratik Görev

İki küçük Spring Boot servisinden oluşan bir laboratuvar kurun: **Sipariş Servisi** ve **Stok/Fiyat Servisi**.
1. Önce Sipariş Servisi'nden Stok Servisi'ne **Spring HTTP Interfaces (`@HttpExchange` + `RestClient`)** ile çağrı yapın ve 10.000 isteklik bir yük testinde (örneğin `k6` veya `wrk` ile) p95 gecikmesini ve CPU kullanımını ölçün.
2. Aynı iletişimi bu kez **gRPC + Protobuf** ile yeniden yazın ve aynı 10.000 isteklik testi tekrarlayın.
3. Son olarak Sipariş Servisi'nin önüne küçük bir **Spring for GraphQL** katmanı koyup hem `@SchemaMapping` (N+1 üreten hali) hem de `@BatchMapping` (toplu sorgu hali) ile SQL loglarındaki sorgu sayısını gözlemleyin. Aradaki farkı kendi gözlerinizle gördüğünüzde mimari kararlarınız bir daha asla tahminlere dayanmayacak!

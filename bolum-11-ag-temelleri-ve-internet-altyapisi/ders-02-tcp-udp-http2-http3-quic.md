# Bölüm 11 — Ders 2: TCP, UDP, HTTP/2 ve HTTP/3 (QUIC): Modern Web Nasıl Hızlandı?

Metroya binip tünele girdiğinizde telefonunuzun Wi-Fi'dan 5G'ye geçtiği o anı düşünün. Bundan birkaç yıl önce, izlediğiniz video donar, mobil uygulamanızdaki sipariş ekranı sonsuz bir yükleme çemberine girer ve "Bağlantı koptu" uyarısı alırdınız. 2027'de ise çoğu modern uygulamada geçişi hissetmezsiniz bile. Sihir mi? Hayır; internetin 40 yıllık taşıma katmanı alışkanlıklarını kökten değiştiren **HTTP/3 ve QUIC**.

Ders 1'de gördüğümüz gibi, bir HTTP isteğinin yola çıkması için önce DNS, ardından TCP 3-Way Handshake ve TLS 1.3 el sıkışması gerekiyordu. Peki tünel açıldıktan sonra veriyi o borunun içinden *nasıl* akıtıyoruz? Bu derste, internetin otoyol kurallarını belirleyen TCP ve UDP ikilisinden başlayıp, HTTP/1.1'in tıkanıklıklarını, HTTP/2'nin zekice çözümlerini ve HTTP/3'ün neden TCP'yi kenara çekip UDP'nin sırtına bindiğini konuşacağız.

## 1. TCP vs. UDP: İki Farklı Felsefe

Ağ dünyasının iki efsane taşıma protokolünü iki farklı kargo şirketine benzetebiliriz:

- **TCP (Transmission Control Protocol):** İmza karşılığı çalışan, titiz ve takıntılı kargo şirketi. Her pakete sıra numarası verir, karşı taraf "Aldım" (`ACK`) demeden rahat etmez, kaybolan paketi tekrar gönderir, ağ tıkandığında hızını düşürür (congestion control). Banka transferi veya JSON API yanıtı için mükemmeldir; tek bir byte bile kaybolmaz.
- **UDP (User Datagram Protocol):** Paketi kapının önüne bırakıp kaçan kurye. El sıkışma yok, teslimat garantisi yok, sıralama yok. Ama inanılmaz hafiftir ve gecikmesi sıfıra yakındır. Canlı yayın, çevrimiçi oyunlar ve DNS sorguları yıllarca bu yüzden UDP kullandı.

Uzun yıllar web geliştiricileri olarak *"Güvenilirlik gerekiyorsa TCP, hız gerekiyorsa UDP"* ezberiyle yaşadık. Ta ki mobil ağlar ve modern web sayfaları TCP'nin en büyük yapısal kusurunu gün yüzüne çıkarana kadar.

## 2. HTTP/1.1'den HTTP/2'ye: Multiplexing ve Gizli Düşman

HTTP/1.1 döneminde bir tarayıcı, tek bir TCP bağlantısı üzerinden aynı anda yalnızca bir istek-yanıt çiftini sırayla işleyebiliyordu. Buna **HTTP Head-of-Line (HoL) Blocking** denir: öndeki ağır bir JSON yanıtı bitmeden arkadaki küçücük CSS dosyası geçemezdi. Tarayıcılar bu engeli aşmak için domain başına 6 paralel TCP bağlantısı açmaya başladı; geliştiriciler ise JS/CSS dosyalarını birleştirip "domain sharding" gibi taklalar atıyordu.

**HTTP/2** bu karmaşaya neşter vurdu:
- **Binary Framing:** Metin tabanlı başlıklar yerine ikili (binary) çerçevelere geçildi.
- **Multiplexing (Çoklama):** Tek bir TCP bağlantısı üzerinden yüzlerce bağımsız **stream** aynı anda paralel akabilir hale geldi.
- **HPACK:** Her istekte tekrarlanan `Authorization`, `User-Agent`, `Cookie` gibi dev başlıklar sıkıştırıldı.

Harika, değil mi? Kâğıt üzerinde evet. Ama gerçek dünyada, özellikle %2 paket kaybı olan bir 4G/5G bağlantısında büyük bir tuzak ortaya çıktı: **TCP Head-of-Line Blocking**.

```text
HTTP/2 (TCP Üzerinde) — Tek Paket Kaybı Her Şeyi Durdurur:
Stream 1 (HTML) : [1A] [1B]           (TCP 2A'yı beklediği için KİLİTLİ!)
Stream 2 (JSON) : [2A KAYIP!] [2B]    <-- Tüm bağlantı 2A'nın yeniden gelmesini bekler
Stream 3 (IMG)  : [3A] [3B]           (TCP 2A'yı beklediği için KİLİTLİ!)

HTTP/3 (QUIC / UDP Üzerinde) — Bağımsız Akışlar:
Stream 1 (HTML) : [1A] [1B] --------> Uygulamaya HEMEN teslim edilir!
Stream 2 (JSON) : [2A KAYIP!] [2B]    (Sadece Stream 2 tekrar gönderim bekler)
Stream 3 (IMG)  : [3A] [3B] --------> Uygulamaya HEMEN teslim edilir!
```

TCP, HTTP/2'nin içindeki farklı stream'lerden habersizdir; onun için tüm veri tek bir ardışık byte akışıdır. Stream 2'ye ait tek bir TCP paketi yolda kaybolduğunda, işletim sistemi çekirdeği o paket yeniden gelene kadar Stream 1 ve Stream 3'ün sapasağlam ulaşmış paketlerini bile uygulamaya teslim etmez.

## 3. HTTP/3 ve QUIC: TCP'yi Emekliye Ayıran Devrim

Mühendisler haklı olarak şu soruyu sordu: *"TCP işletim sistemi çekirdeğine gömülü olduğu için değiştirmesi on yıllar sürüyor. Neden güvenilirlik, akış kontrolü ve şifrelemeyi kullanıcı alanında (user-space) doğrudan **UDP** üzerine inşa etmeyelim?"*

İşte **QUIC (RFC 9000)** ve onun üzerinde çalışan **HTTP/3 (RFC 9114)** böyle doğdu. QUIC, UDP'yi çıplak bir taşıyıcı olarak kullanır ama üzerine TCP'den çok daha modern yetenekler ekler:

1. **Birleşik El Sıkışma (1-RTT ve 0-RTT):** Ders 1'de gördüğümüz ayrı TCP (1 RTT) + TLS 1.3 (1 RTT) süreçleri QUIC içinde birleştirilmiştir. TLS 1.3 artık protokolün opsiyonel bir katmanı değil, kalbidir. Soğuk bağlantı **1 RTT**, bilinen sunucuya yeniden bağlantı **0 RTT** sürer.
2. **HoL Blocking'in Sonu:** Her stream kendi bağımsız paket numarasına sahiptir. Bir görsel paketi kaybolsa bile API'den dönen JSON yanıtı milisaniye kaybetmeden akar.
3. **Connection Migration (Bağlantı Göçü):** TCP bağlantısı `(Kaynak IP, Kaynak Port, Hedef IP, Hedef Port)` dörtlüsüne kilitlidir; telefonunuz Wi-Fi'dan 5G'ye geçince IP değişir ve bağlantı kopar. QUIC ise bağlantıyı 64-bitlik bir **Connection ID** ile tanır. IP adresiniz değişse bile bağlantı kesintisiz devam eder!

| Özellik | HTTP/1.1 | HTTP/2 | HTTP/3 (QUIC) |
| :--- | :--- | :--- | :--- |
| **Taşıma Katmanı** | TCP | TCP | UDP (QUIC) |
| **Soğuk Bağlantı Kurulumu** | 2–3 RTT (TCP + TLS) | 2 RTT (TCP + TLS 1.3) | **1 RTT** (QUIC + TLS 1.3 birleşik) |
| **Multiplexing** | Yok (6 paralel bağlantı) | Var (Tek TCP bağlantısı) | Var (Bağımsız QUIC stream'leri) |
| **Paket Kaybında HoL Blocking** | Uygulama + TCP seviyesinde | Sadece TCP seviyesinde | **Yok** (Stream bazlı) |
| **Ağ Değişimi (Wi-Fi → 5G)** | Bağlantı kopar | Bağlantı kopar | **Kesintisiz (Connection Migration)** |
| **Başlık Sıkıştırma** | Yok | HPACK | QPACK |

> **Altın Kural:** HTTP/3 mucizevi bir "CPU hızlandırıcı" değildir; asıl zaferi yüksek gecikmeli, paket kayıplı mobil ağlarda ve sık bağlantı kurulan uç istemcilerde (son kullanıcı → Edge/CDN) gösterir. Veri merkezi içindeki düşük gecikmeli mikroservisler arası iletişimde HTTP/2 (özellikle gRPC) hâlâ altın standarttır.

## 4. Spring Boot & Java 21–25 ile Modern Protokol Yapılandırması

2027 prodüksiyon mimarilerinde HTTP/3 genellikle uç katmanda (Cloudflare, AWS CloudFront, Envoy veya NGINX) sonlandırılır; arka plandaki Spring Boot servisleri ise **HTTP/2 (h2 / h2c)** üzerinden yüksek verimle konuşur. Yine de Spring Boot 3.4+/4.0 uygulamalarınızda hem HTTP/2'yi etkinleştirmek hem de istemcilere HTTP/3 desteğini `Alt-Svc` başlığıyla bildirmek son derece temizdir.

İlk olarak `application.yaml` içinde HTTP/2 ve Virtual Threads'i aktif edelim:

```yaml
# application.yaml
server:
  port: 8443
  http2:
    enabled: true
  ssl:
    bundle: "server-tls" # Ders 1'de gördüğümüz SSL Bundles ile TLS 1.3
  compression:
    enabled: true
    mime-types: application/json,text/html,application/javascript

spring:
  threads:
    virtual:
      enabled: true
```

Eğer doğrudan uygulamanızın önünde bir HTTP/3 destekli Reverse Proxy (Envoy/NGINX) varsa veya Jetty 12 / Reactor Netty QUIC ile doğrudan HTTP/3 sunuyorsanız, tarayıcıların ilk HTTPS bağlantısından sonra bir sonraki istekte HTTP/3'e yükseltme yapabilmesi için `Alt-Svc` yanıt başlığını eklemeniz gerekir:

```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

@Component
public class Http3AdvertisementFilter extends OncePerRequestFilter {

    private static final String ALT_SVC_HEADER = "h3=\":443\"; ma=86400";

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        // Tarayıcıya bu domain'in 24 saat boyunca UDP/443 üzerinden HTTP/3 desteklediğini bildir
        response.setHeader("Alt-Svc", ALT_SVC_HEADER);
        filterChain.doFilter(request, response);
    }
}
```

İstemci tarafında ise Java 21–25'in standart `HttpClient` sınıfı HTTP/2 multiplexing'i kutudan çıktığı gibi destekler. Virtual Threads ile birleştiğinde, aynı anda yüzlerce alt servis çağrısını tek bir TCP bağlantısı üzerinden paralel akıtabilirsiniz:

```java
import java.net.http.HttpClient;
import java.util.List;
import java.util.concurrent.Executors;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

@Service
public class ProductAggregatorService {

    private final RestClient restClient;

    public ProductAggregatorService(RestClient.Builder builder) {
        var httpClient = HttpClient.newBuilder()
                .version(HttpClient.Version.HTTP_2)
                .build();
        this.restClient = builder
                .baseUrl("https://inventory.internal")
                .requestFactory(new org.springframework.http.client.JdkClientHttpRequestFactory(httpClient))
                .build();
    }

    public List<String> fetchStockParallel(List<String> productIds) {
        // Virtual Threads + HTTP/2 Multiplexing: Tek TCP bağlantısında paralel stream'ler
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            var futures = productIds.stream()
                    .map(id -> executor.submit(() ->
                            restClient.get()
                                    .uri("/api/v1/stock/{id}", id)
                                    .retrieve()
                                    .body(String.class)))
                    .toList();

            return futures.stream().map(f -> {
                try { return f.get(); }
                catch (Exception e) { throw new RuntimeException(e); }
            }).toList();
        }
    }
}
```

> **Mühendis Notu:** Doğrudan Java tarafında HTTP/3 istemci/sunucu ihtiyacınız varsa (örneğin bir edge gateway yazıyorsanız), JDK'nın yerleşik `HttpClient` API'sinin HTTP/3 desteği olgunlaşırken 2027 prodüksiyon sistemlerinde **Netty QUIC (`netty-incubator-codec-http3`)** ve **Jetty 12 HTTP/3** modülleri en yaygın ve savaş-testli seçeneklerdir.

## Sık Yapılan Hatalar ve Tuzaklar

- **UDP 443 Portunun Kurumsal Güvenlik Duvarlarında Engellenmesi:** Bazı kurumsal ağlar veya eski yönlendiriciler UDP 443 trafiğini hâlâ bloklar veya agresif şekilde kısıtlar. Bu yüzden hiçbir sistem "yalnızca HTTP/3" çalışmamalıdır. Tarayıcılar **Happy Eyeballs** algoritmasıyla HTTP/3 (UDP) ve HTTP/2 (TCP) bağlantılarını yarıştırır; UDP yanıt vermezse kullanıcı fark etmeden HTTP/2'ye düşer.
- **L4 Load Balancer Arkasında HTTP/2 Bağlantı Kilitlenmesi (Pinning):** HTTP/2 tüm istekleri tek bir uzun ömürlü TCP bağlantısından gönderdiği için, Katman 4 (TCP) tabanlı bir yük dengeleyici arkasında yeni pod'lar eklense bile tüm trafik eski tek pod'a akmaya devam eder! Mikroservisler arası HTTP/2 veya gRPC kullanıyorsanız mutlaka **Katman 7 (L7) Load Balancer** (Envoy, Istio, NGINX) veya istemci taraflı yük dengeleme kullanmalısınız. (Yük dengeleme mimarilerinin detaylarını Ders 3'te ele alacağız.)
- **HTTP/2 Server Push'a Güvenmek:** Bir zamanlar çok popüler olan HTTP/2 Server Push, önbellek çakışmaları nedeniyle Chrome başta olmak üzere modern tarayıcılar tarafından tamamen kaldırıldı. Yerine **HTTP 103 Early Hints** kullanın.
- **QUIC'in CPU Maliyetini Hesaba Katmamak:** TCP, işletim sistemi çekirdeğinde ve ağ kartı donanımında (NIC offload) on yıllardır optimize edilmiştir. Kullanıcı alanında çalışan UDP/QUIC ise özellikle çok yüksek throughput'ta daha fazla CPU tüketebilir; bu yüzden HTTP/3 sonlandırmasını genellikle özel Edge/Proxy katmanında yapmak daha verimlidir.

## Özet ve Altın Kurallar

- **TCP** güvenilir ve sıralıdır ama tek bir paket kaybında tüm akışı donduran **Head-of-Line Blocking** sorununa sahiptir.
- **HTTP/2**, tek bağlantı üzerinde **multiplexing** ve **HPACK** ile HTTP/1.1'in sınırlarını aştı; ancak TCP seviyesindeki HoL Blocking'den kurtulamadı.
- **HTTP/3 (QUIC)**, UDP üzerinde kendi güvenilirlik ve TLS 1.3 katmanını kurarak **1-RTT kurulum**, **bağımsız stream'ler** ve **Connection Migration** (Wi-Fi ↔ 5G kesintisiz geçiş) getirdi.
- HTTP/2 trafiğini asla saf bir L4 (TCP) yük dengeleyiciyle dağıtmaya çalışmayın; bağlantılar tek sunucuya yapışır.
- Spring Boot uygulamalarınızda **Virtual Threads + HTTP/2** ikilisini standart hale getirin, dış dünyaya bakan uçlarda ise CDN/Reverse Proxy üzerinden **HTTP/3 + Alt-Svc** sunun.

## Pratik Görev

1. Terminalde `curl --http3 -I https://cloudflare.com` (eğer `curl` sürümünüz HTTP/3 destekliyorsa; desteklemiyorsa `curl --http2 -I https://cloudflare.com` ve `Alt-Svc` başlığını kontrol ederek) komutunu çalıştırın ve yanıt başlıklarındaki protokol sürümü ile `alt-svc` değerini inceleyin.
2. Yukarıdaki `ProductAggregatorService` örneğini kendi yerel ortamınızda 20 paralel istek atacak şekilde çalıştırın. Önce `HttpClient.Version.HTTP_1_1`, ardından `HttpClient.Version.HTTP_2` ile aynı testi yapıp toplam süreyi ve açılan TCP bağlantı sayısını karşılaştırın.

# Bölüm 11 — Ders 3: Load Balancer, Reverse Proxy ve CDN Mimarisi

Büyük bir indirim kampanyasının başladığı gece yarısını düşünün. Tek bir Spring Boot sunucunuz var, normalde saniyede 200 isteği tereyağından kıl çeker gibi karşılıyor. Saat 00:00'da saniyede 15.000 kişi aynı anda "Sepete Ekle" butonuna basıyor. 3 saniye içinde bellek doluyor, CPU %100'e vuruyor ve siteniz beyaz bir ekrana gömülüyor.

Çözüm elbette daha büyük tek bir makine almak değil (dikey ölçeklemenin sınırına çok çabuk toslarsınız), trafiği akıllıca karşılayan, dağıtan ve mümkünse daha uygulama sunucularınıza hiç uğramadan yanıtlayan çok katmanlı bir ön cephe kurmaktır. İşte **CDN**, **Reverse Proxy** ve **Load Balancer** üçlüsü modern web mimarisinin bu görünmez kalkanıdır.

```text
                        [Kullanıcılar — İstanbul / Londra / Tokyo]
                                            |
                                   (Anycast + HTTP/3)
                                            v
                    +-----------------------------------------------+
                    |   CDN Edge PoP (Cloudflare / CloudFront)      |
                    |   Statik dosya + Cache'lenebilir API yanıtları|
                    +-----------------------------------------------+
                                            | (Cache Miss -> Origin Shield)
                                            v
                    +-----------------------------------------------+
                    |   L7 Load Balancer / Reverse Proxy (Envoy)    |
                    |   TLS 1.3 Sonlandırma, WAF, Rate Limit, Route |
                    +-----------------------------------------------+
                           /                |                \
                          v                 v                 v
                [Spring Boot Pod 1] [Spring Boot Pod 2] [Spring Boot Pod 3]
```

## 1. Reverse Proxy vs. Load Balancer: Aynı Şey mi?

Mülakatlarda en sık karıştırılan kavramlardan biriyle başlayalım. **Forward Proxy** istemcinin önünde durur ve istemciyi dış dünyadan gizler (örneğin kurumsal VPN veya şirket internet filtresi). **Reverse Proxy** ise sunucuların önünde durur; istemci gerçekte hangi arka uç makinesiyle konuştuğunu asla bilmez.

Tek bir arka uç sunucunuz olsa bile önüne Reverse Proxy (NGINX, Envoy, HAProxy, Traefik) koymak isteyebilirsiniz. Neden mi?
- **TLS Sonlandırma (TLS Termination):** Ders 1'de gördüğümüz şifreleme yükünü ve sertifika yönetimini tek merkezde toplar.
- **Sıkıştırma ve Statik Dosya Sunumu:** Brotli/Zstd sıkıştırmasını Java CPU'sunu yormadan halleder.
- **Güvenlik (WAF & Rate Limiting):** Kötü niyetli botları ve DDoS dalgalarını uygulamanıza ulaşmadan kapıda çevirir.

**Load Balancer (Yük Dengeleyici)** ise özelleşmiş bir Reverse Proxy'dir: gelen trafiği sağlıklı birden fazla sunucuya belirli bir algoritmayla dağıtır ve çöken bir sunucuyu havuzdan otomatik olarak çıkarır.

## 2. Katman 4 (L4) vs. Katman 7 (L7) Yük Dengeleme ve Algoritmalar

Yük dengeleyiciler OSI modelinde çalıştıkları katmana göre ikiye ayrılır:

| Özellik | Katman 4 (L4 — Taşıma) | Katman 7 (L7 — Uygulama) |
| :--- | :--- | :--- |
| **Gördüğü Veri** | Sadece IP adresi ve TCP/UDP portu | HTTP başlıkları, URL yolu, Cookie, gRPC metodu |
| **TLS Şifresini Çözer mi?** | Hayır (Paketi doğrudan iletir) | Evet (İçeriğe bakıp yönlendirme yapar) |
| **Performans / Gecikme** | Ultra yüksek throughput, mikro-saniye gecikme | L4'e göre biraz daha fazla CPU harcar |
| **HTTP/2 & gRPC Dağıtımı** | **Başarısız!** (Ders 2'deki bağlantı kilitlenmesi) | **Mükemmel** (İstek/stream bazlı dağıtım) |
| **Örnek Kullanım** | Veritabanı, Redis, TCP proxy, AWS NLB | API Gateway, Canary deploy, Envoy, AWS ALB |

L7 yük dengeleyici trafiği arkadaki pod'lara hangi algoritmayla dağıtır?
- **Round Robin:** Sırayla her sunucuya bir istek verir. Basittir ama bir istek 5 ms, diğeri 2 saniye sürüyorsa yük dengesizleşir.
- **Least Connections:** O an en az aktif isteği işleyen sunucuyu seçer.
- **Power of Two Choices (P2C) + EWMA:** 2027'de Envoy ve modern servis ağlarının (service mesh) gözdesi. Rastgele iki sunucu seçer ve son yanıt sürelerinin üstel hareketli ortalamasına (EWMA) göre daha hızlı/boş olanına gönderir. Hem $O(1)$ maliyetlidir hem de "sürü psikolojisi" (thundering herd) sorununu önler.
- **Consistent Hashing:** Belirli bir kullanıcı ID'si veya anahtarın hep aynı sunucuya düşmesini sağlar (yerel önbellek isabet oranını artırmak için).

> **Altın Kural:** Sunucularınızı **stateless (durumsuz)** tasarlayın ve "Sticky Sessions" (kullanıcıyı cookie ile hep aynı pod'a bağlamak) bağımlılığından kaçının. Oturum bilgisini Redis'te veya imzalı JWT/Passkey token'larında tutun ki yük dengeleyici trafiği özgürce dağıtabilsin.

## 3. CDN Mimarisi: İçeriği Kullanıcının Kapısına Getirmek

İstanbul'daki bir kullanıcı, Frankfurt'taki veya Virginia'daki veri merkezinizden ürün görseli ve katalog verisi çekiyorsa, her istekte okyanusları ve kıtaları aşmak zorunda kalır. **CDN (Content Delivery Network)**, dünyanın yüzlerce şehrinde bulunan **PoP (Point of Presence)** uç sunucularıyla içeriği kullanıcının fiziksel olarak en yakınına taşır.

Kullanıcı `cdn.magaza.com` adresine istek attığında, **Anycast BGP** yönlendirmesi sayesinde internet altyapısı paketi otomatik olarak coğrafi/ağ açısından en yakın PoP'a götürür. İçerik orada önbellekteyse (**Cache Hit**), yanıt 8–15 ms içinde döner; sunucunuzun haberi bile olmaz! Önbellekte yoksa (**Cache Miss**), istek **Origin Shield** adı verilen ara katmandan geçip sizin ana sunucunuza (Origin) ulaşır. Origin Shield, aynı anda 100 farklı PoP'un ana sunucunuza yüklenmesini engelleyip isteği tekilleştirir.

2027'de CDN'ler yalnızca `.png` ve `.js` dosyaları için değil, `Cache-Control` başlıklarıyla doğru yönetilen **GET API yanıtları** için de devasa bir ölçekleme silahıdır. Özellikle şu iki modern direktif hayat kurtarır:
- `stale-while-revalidate=60`: Önbellek süresi dolsa bile kullanıcıya eski veriyi anında (0 ms bekleme) dön, arka planda sessizce ana sunucudan tazesini çek.
- `stale-if-error=3600`: Ana sunucunuz çökerse (5xx), kullanıcıya hata sayfası göstermek yerine 1 saat boyunca önbellekteki son sağlam yanıtı servis et!

## 4. Spring Boot 3.4+/4.0 ile Proxy-Farkında ve CDN-Dostu Uygulama Tasarımı

Uygulamanız bir Reverse Proxy ve Load Balancer arkasında çalışıyorsa, Spring Boot'a iki hayati şeyi öğretmelisiniz: **gerçek istemci bilgisini doğru okumak** ve **sıfır kesintiyle kapanmak (graceful shutdown)**.

```yaml
# application.yaml
server:
  shutdown: graceful # Yeni istek alma, mevcut uçuş halindekileri bitirip kapan
  forward-headers-strategy: framework # X-Forwarded-For / X-Forwarded-Proto desteği

spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s

management:
  endpoint:
    health:
      probes:
        enabled: true # /actuator/health/liveness ve /readiness uçlarını açar
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

CDN'in API yanıtlarınızı akıllıca önbelleklemesi için Spring MVC'nin yerleşik `CacheControl` ve `ETag` desteğini kullanabilirsiniz:

```java
import java.time.Duration;
import org.springframework.http.CacheControl;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/v1/catalog")
public class CatalogController {

    private final CatalogService catalogService;

    public CatalogController(CatalogService catalogService) {
        this.catalogService = catalogService;
    }

    @GetMapping("/products/{id}")
    public ResponseEntity<ProductDto> getProduct(@PathVariable String id) {
        ProductDto product = catalogService.findById(id);

        // CDN'de 5 dk taze tut, süresi dolunca 1 dk arka planda yenile, hata olursa 1 saat eskisini sun
        CacheControl cacheControl = CacheControl.maxAge(Duration.ofMinutes(5))
                .cachePublic()
                .staleWhileRevalidate(Duration.ofMinutes(1))
                .staleIfError(Duration.ofHours(1));

        return ResponseEntity.ok()
                .cacheControl(cacheControl)
                .eTag("\"" + product.versionHash() + "\"")
                .body(product);
    }
}
```

> **Mühendis Notu:** `forward-headers-strategy: framework` açıldığında, Spring Boot gelen `X-Forwarded-For` başlığını gerçek kullanıcı IP'si sanabilir. Eğer uygulamanız doğrudan internete açıksa (önünde güvendiğiniz bir Reverse Proxy yoksa), bir saldırgan sahte `X-Forwarded-For` başlığı göndererek IP tabanlı Rate Limiter'ınızı kolayca atlatabilir! Uygulama portunuzu güvenlik duvarıyla yalnızca Load Balancer'a açık tutun.

## Sık Yapılan Hatalar ve Tuzaklar

- **Kişiye Özel Veriyi CDN'de `public` Önbelleklemek:** Güvenlik felaketlerinin klasiğidir. Kullanıcının sepetini veya profilini dönen bir uçta yanlışlıkla `Cache-Control: public` bırakırsanız, Ayşe'nin kredi kartı özeti CDN üzerinden Mehmet'e servis edilir. Kişisel veya kimlik doğrulamalı yanıtlarda mutlaka `Cache-Control: private, no-store` kullanın.
- **Graceful Shutdown Olmadan Deployment Yapmak:** Kubernetes yeni sürümü yayına alırken eski pod'a `SIGTERM` gönderir. Load Balancer'ın bu pod'u havuzdan çıkarması 1–2 saniye sürer. Eğer uygulamanız anında kapanırsa, yoldaki tüm istekler kullanıcılara **502 Bad Gateway** olarak patlar. `server.shutdown: graceful` ve Kubernetes `preStop` gecikmesi şarttır.
- **Liveness Probe İçine Veritabanı Kontrolü Koymak:** Veritabanı 3 saniyeliğine takıldığında, liveness probe başarısız olursa Kubernetes tüm Spring Boot pod'larınızı aynı anda yeniden başlatmaya çalışır; veritabanı geri geldiğinde bu kez açılış fırtınasıyla (thundering herd) sistemi siz çökertirsiniz. Veritabanı durumunu liveness'a değil, **readiness** kontrolüne (veya devre kesicilere) bağlayın.
- **L4 Load Balancer ile HTTP/2 Kullanmak:** Ders 2'de gördüğümüz gibi, tek TCP bağlantısı üzerinden akan HTTP/2 trafiği L4 yük dengeleyicide tek bir pod'a yapışır; yeni açılan pod'lar boş boş oturur.

## Özet ve Altın Kurallar

- **Reverse Proxy** sunucuları gizler, TLS sonlandırma ve WAF gibi işleri üstlenir; **Load Balancer** trafiği sağlıklı örneklere dağıtır; **CDN** içeriği kullanıcının kapısına getirir.
- HTTP/2 ve gRPC trafiğinde istek bazlı adil dağılım için **L7 Load Balancer** ve modern **P2C / EWMA** algoritmalarını tercih edin.
- `Cache-Control` başlıklarında `stale-while-revalidate` ve `stale-if-error` kullanarak hem hızı artırın hem de ana sunucu kesintilerinde ayakta kalın.
- Spring Boot uygulamalarında `server.shutdown: graceful`, `liveness/readiness` probe'ları ve güvenli `X-Forwarded-*` yapılandırması her prodüksiyon dağıtımının olmazsa olmazıdır.

## Pratik Görev

1. Yukarıdaki `CatalogController` örneğini küçük bir Spring Boot projesinde ayağa kaldırın ve önüne Docker ile basit bir **NGINX** veya **Envoy** Reverse Proxy koyun (`proxy_cache` aktif olacak şekilde).
2. Aynı `/api/v1/catalog/products/42` ucuna `curl -i` ile iki kez istek atın; yanıt başlıklarında `ETag`, `Cache-Control` ve proxy'nin eklediği `X-Cache-Status: MISS` → `HIT` geçişini doğrulayın. Ardından `If-None-Match` başlığıyla mevcut `ETag` değerini göndererek sunucunun gövde taşımadan **`304 Not Modified`** döndüğünü gözlemleyin.

# Bölüm 16 — Ders 2: Bileşen Mimarisi ve Durum Yönetimi: Local, Server ve URL State

2018'de bir frontend projesine girdiğinizde gördüğünüz manzara üç aşağı beş yukarı aynıydı: Devasa, kutsal bir **Global Store** (genellikle Redux) ve onun içine tıkıştırılmış akla gelebilecek her şey. Sunucudan gelen 500 ürünlük liste orada, "Sepet çekmecesi açık mı?" boolean'ı orada, kullanıcının arama kutusuna yazdığı son harf orada, hatta fare imlecinin hangi sekmenin üzerinde olduğu bile orada! Sonuç? Kullanıcı bir filtreye tıkladığında uygulamanın yarısı baştan çiziliyor, Ders 1'de gördüğümüz **INP** metriği kırmızıya dönüyor ve "Geri" tuşuna basıldığında kullanıcı filtrelerini kaybedip anasayfaya fırlatılıyordu.

2027 yılında modern frontend mühendisliğinin en büyük olgunlaşma sıçraması şu basit gerçeği kabullenmekle geldi: **Her veri aynı değildir; dolayısıyla her durum (state) aynı yerde yaşayamaz.**

Evinizdeki her eşyayı — tencereyi, pasaportu, diş fırçasını ve elektrik sayacını — salonun ortasındaki tek bir sandığa doldurmuyorsanız, uygulamanızın durumunu da tek bir global depoya tıkmamalısınız. Gelin hem bileşen mimarisini hem de durumun üç büyük krallığını (**Local**, **Server** ve **URL State**) jilet gibi keskin sınırlarla ayıralım.

## Modern Bileşen Mimarisi: Kompozisyon ve Render Sınırları

İyi bir bileşen mimarisi, tıpkı Spring Modulith'te modül sınırları çizmeye benzer: **Yüksek uyum (high cohesion), düşük bağımlılık (low coupling).**

Eski yaklaşımlarda üst bileşenden 6 kat aşağıya `user`, `theme`, `onSelect` gibi propları elden ele taşırdık (*Prop Drilling*). Bunu çözmek için her şeyi bir `Context` içine atınca da bu kez tepedeki tek bir alan değiştiğinde altındaki 400 bileşen gereksiz yere yeniden render olmaya başladı. 2027'nin modern yaklaşımı üç temel prensibe dayanır:

1. **Durumu Aşağı İt (State Colocation):** Bir durum sadece tek bir bileşeni (örneğin bir açılır menünün açık/kapalı olmasını) ilgilendiriyorsa, onu orada tutun. Gereksiz yere yukarı taşımak, render yarıçapını büyütür ve Ana İş Parçacığını yorar.
2. **Kompozisyon (Composition over Configuration):** Bir bileşene `showHeader`, `headerIcon`, `footerType`, `isCompact` gibi 18 tane boolean prop geçmek yerine `children` veya slot'lar kullanarak bileşenleri Lego parçaları gibi birleştirin.
3. **İnce Taneli Reaktivite (Fine-Grained Reactivity):** İster React Compiler'ın otomatik memoization'ı, ister Signals tabanlı yapılar (Solid, Angular Signals, Preact Signals) olsun; amaç değişen tek bir veri noktası için bütün DOM alt ağacını değil, sadece etkilenen düğümü güncellemektir.

> **Mühendis Notu:** Bir bileşen dosyanız 300 satırı geçmişse ve içinde hem `fetch` çağrısı, hem URL çözümlemesi, hem karmaşık form doğrulaması hem de 150 satır HTML/JSX barındırıyorsa orada bir "God Component" doğmuştur. Veri çekme/senkronizasyon katmanı ile görsel sunumu ayırın; test edilebilirlik bir gecede iki katına çıkar.

## Durumun Üç Krallığı: Local, Server ve URL State

Modern bir web uygulamasında karşılaştığınız durumların %95'i üç ana kategoriden birine girer. Geriye kalan %5'lik kısım (örneğin tema tercihi, açık bildirim kuyruğu) gerçek **Global Client State**'tir.

| Durum Türü | Gerçeklik Kaynağı (Source of Truth) | Örnekler | Nerede Yaşamalı? | Ömür (Lifecycle) |
| :--- | :--- | :--- | :--- | :--- |
| **Local UI State** | Sadece o bileşen | Modal açık/kapalı, aktif sekme, form taslağı, hover durumu | Bileşenin kendi içi (`useState`, Signal) | Bileşen ekrandan kalkınca (unmount) ölür |
| **Server State** | Backend veritabanı (PostgreSQL vb.) | Ürün listesi, kullanıcı profili, sipariş detayı, stok bilgisi | Sunucu Önbellek Katmanı (TanStack Query, SWR, RSC) | Stale/TTL süresi boyunca önbellekte, sunucuyla senkron |
| **URL State** | Tarayıcı adres çubuğu | Arama kelimesi (`?q=kahve`), sayfa (`?page=2`), sıralama, kategori | `URLSearchParams` / Router State | Link paylaşılabilir, yenilemede ve Geri tuşunda korunur |
| **Global Client State** | Tarayıcı oturumu | Karanlık/aydınlık tema, çok adımlı yerel taslak, toast kuyruğu | Hafif Store (Zustand, Signals Store) | Uygulama açık kaldığı sürece (veya `localStorage`) |

Bu üç katmanın birbirini nasıl beslediğini şu akışta netçe görebilirsiniz:

```text
  [ URL State: /products?category=coffee&sort=price_asc&page=1 ]
                              │
                   (Query Key olarak besler)
                              ▼
  [ Server State Cache (TanStack Query / SWR) ] ◀── HTTP/3 + ETag ──▶ [ Spring Boot API ]
                              │                                       (PostgreSQL / Cache)
                   (Salt-okunur veri akışı)
                              ▼
  [ Bileşen Ağacı ] ──▶ [ Local UI State: isQuickViewOpen, hoveredId ]
```

Bu mimarinin güzelliğine bakın: Kullanıcı filtreyi değiştirdiğinde doğrudan bir `fetch` tetiklemez; sadece **URL State'i** günceller. URL değiştiği anda Server State katmanı bunu yeni bir önbellek anahtarı (cache key) olarak görür, önbellekte taze veri varsa 0 milisaniyede gösterir, yoksa arka planda Spring Boot API'den çeker. Kullanıcı linki kopyalayıp iş arkadaşına Slack'ten attığında, arkadaşı birebir aynı ekranı görür!

> **Altın Kural:** Sunucudan gelen bir veriyi asla `useEffect` içinde çekip bir global store'a veya yerel state'e kopyalamayın. Sunucu verisi **sizin sahip olduğunuz bir state değil, sunucudaki gerçeğin geçici bir önbellek kopyasıdır (Server Cache).**

## Server State ve URL State İçin Backend Tasarımı: Spring Boot ile Temiz Sözleşmeler

Frontend durum yönetiminin temiz olması, backend API'nizin ne kadar disiplinli tasarlandığıyla doğrudan ilgilidir. Modern bir Spring Boot 3.4+/4.0 servisinde, URL State'i doğrudan tip güvenli bir Java `record` nesnesine bağlayıp, HTTP **ETag** ve **`stale-while-revalidate`** başlıklarıyla frontend'in Server State önbelleğine kanat takabiliriz:

```java
package com.bible.catalog.api;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.http.CacheControl;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.math.BigDecimal;
import java.time.Duration;
import java.util.List;

@RestController
@RequestMapping("/api/v1/products")
public class ProductCatalogController {

    private final ProductService productService;

    public ProductCatalogController(ProductService productService) {
        this.productService = productService;
    }

    // URL State (?category=coffee&q=espresso&page=0&size=20&sort=price,asc) doğrudan bağlanır
    public record ProductFilter(
            String category,
            String q,
            Integer page,
            Integer size,
            String sort
    ) {
        public PageRequest toPageRequest() {
            int safePage = (page == null || page < 0) ? 0 : page;
            int safeSize = (size == null || size < 1 || size > 50) ? 20 : size;
            Sort sorting = "price_desc".equals(sort)
                    ? Sort.by(Sort.Direction.DESC, "price")
                    : Sort.by(Sort.Direction.ASC, "price");
            return PageRequest.of(safePage, safeSize, sorting);
        }
    }

    public record ProductPageResponse(
            List<ProductSummary> items,
            int page,
            int totalPages,
            long totalElements,
            String catalogVersion
    ) {}

    public record ProductSummary(Long id, String name, BigDecimal price, long version) {}

    @GetMapping
    public ResponseEntity<ProductPageResponse> search(@ModelAttribute ProductFilter filter) {
        Page<ProductSummary> result = productService.search(filter, filter.toPageRequest());
        String etag = "\"" + productService.computeCatalogVersion(filter) + "\"";

        ProductPageResponse body = new ProductPageResponse(
                result.getContent(),
                result.getNumber(),
                result.getTotalPages(),
                result.getTotalElements(),
                etag
        );

        return ResponseEntity.ok()
                .eTag(etag)
                .cacheControl(CacheControl.maxAge(Duration.ofSeconds(30))
                        .staleWhileRevalidate(Duration.ofMinutes(5)))
                .body(body);
    }

    // Optimistic UI güncellemeleri için If-Match (ETag / @Version) ile çakışma koruması
    @PatchMapping("/{id}/price")
    public ResponseEntity<ProductSummary> updatePrice(
            @PathVariable Long id,
            @RequestHeader("If-Match") String ifMatchVersion,
            @RequestBody PriceUpdateRequest request) {

        long expectedVersion = Long.parseLong(ifMatchVersion.replace("\"", ""));
        return productService.updatePriceIfVersionMatches(id, expectedVersion, request.newPrice())
                .map(updated -> ResponseEntity.ok()
                        .eTag("\"" + updated.version() + "\"")
                        .body(updated))
                .orElseGet(() -> ResponseEntity.status(HttpStatus.PRECONDITION_FAILED).build());
    }

    public record PriceUpdateRequest(BigDecimal newPrice) {}
}
```

Frontend tarafında ise bu URL State ve Server State evliliği sadece birkaç satırda biter:

```typescript
const params = new URLSearchParams(window.location.search);
const filter = {
  category: params.get('category') ?? 'all',
  q: params.get('q') ?? '',
  page: Number(params.get('page') ?? 0),
  sort: params.get('sort') ?? 'price_asc',
};

// URL değiştiğinde queryKey değişir; önbellekleme, iptal (abort) ve arka plan yenileme otomatik!
const { data, isFetching } = useQuery({
  queryKey: ['products', filter],
  queryFn: ({ signal }) => fetchProducts(filter, { signal }),
  staleTime: 30_000,
});
```

Dikkat edin: `PATCH /api/v1/products/{id}/price` uç noktasında `If-Match` başlığını kullandık. İki yönetici aynı anda aynı ürünün fiyatını değiştirirken frontend **Optimistic Update** ile ekranı anında günceller; ancak biri eski sürüm üzerinden istek attıysa Spring Boot `412 Precondition Failed` döner ve frontend eski durumu güvenle geri alır (rollback). Sessiz veri kaybı sıfırlanır.

## Sık Yapılan Hatalar ve Tuzaklar

- **Sunucu Verisini Local/Global State'e Kopyalamak:** `const [products, setProducts] = useState([])` yazıp `useEffect` ile veri çekmek, yarış durumlarına (*race conditions*), eski verinin ekranda kalmasına ve aynı endpoint'e 4 bileşenin birden istek atmasına yol açar. Server State kütüphaneleri istek tekilleştirme (deduplication) ve iptal işini sizin yerinize yapar.
- **URL State'i Görmezden Gelmek:** Arama, filtreleme, sekme seçimi veya sayfalama bilgisini sadece bellekte tutmak; sayfa yenilendiğinde kullanıcının tüm emeğini çöpe atar ve destek ekibinin *"bana gördüğün ekranın linkini at"* demesini imkânsız kılar.
- **Türetilebilir Veriyi (Derived State) Ayrı State Yapmak:** `items` listeniz varken bir de `filteredItems` veya `totalPrice` için ayrı `useState` tutmak, iki durumun birbirinden kopmasına (*state desynchronization*) davetiye çıkarır. Hesaplanabilen her şeyi render sırasında türetin.
- **İyimser Güncellemede (Optimistic UI) Geri Alma Planı Yapmamak:** Kullanıcı "Beğen"e bastığında kalbi anında kırmızı yapmak harika bir his verir; ama sunucu `412` veya `500` döndüğünde o kalbi geri griye çevirip nazik bir hata mesajı göstermiyorsanız kullanıcıya yalan söylüyorsunuz demektir.

## Özet ve Altın Kurallar

- **Durumu doğasına göre ayırın:** Bileşene özgü anlık UI detayları **Local State**, tarayıcı geçmişi ve paylaşılabilir ekran bağlamı **URL State**, backend kaynaklı veriler ise **Server State (Cache)** katmanında yaşamalıdır.
- **Global Store'u diyet yaptırın:** Modern bir 2027 uygulamasında Global Client State toplam durumun %5'ini geçmemelidir.
- **URL, ücretsiz ve en güçlü durum yöneticisidir:** Filtre, sıralama, sayfa ve aktif görünüm bilgilerini URL'de tutarak yenileme ve link paylaşımını bedavaya getirin.
- **Backend sözleşmesi frontend mimarisini belirler:** Spring Boot tarafında `ETag`, `Cache-Control: stale-while-revalidate` ve `If-Match` ile iyimser kilitleme sunmak, frontend'in hem hızlı hem de tutarlı kalmasını sağlar.

## Pratik Görev

Mevcut bir listeleme ekranınızda (veya yukarıdaki `ProductCatalogController` örneğini ayağa kaldırarak) şu dönüşümü uygulayın:

1. Arama kutusu, kategori filtresi ve sayfa numarasını yerel state'ten çıkarıp tamamen **URL Search Params** (`?q=...&category=...&page=...`) üzerine taşıyın.
2. Backend tarafında `GET` uç noktasına `ETag` ve `stale-while-revalidate`, `PATCH` uç noktasına ise `@Version` tabanlı `If-Match` kontrolü ekleyin.
3. Aynı ürün sayfasını iki ayrı tarayıcı sekmesinde açın; ilk sekmede fiyatı güncelleyin, ardından ikinci sekmede sayfayı yenilemeden eski versiyonla güncelleme gönderip `412 Precondition Failed` yanıtının frontend'de güvenli bir rollback ve kullanıcı uyarısına dönüştüğünü doğrulayın.

Bir sonraki derste, bu bileşenleri nerede ve ne zaman HTML'e dönüştüreceğimizi — **SSR, SSG, RSC ve Islands Mimarisi** stratejilerini — tüm artı ve eksileriyle karşılaştıracağız.

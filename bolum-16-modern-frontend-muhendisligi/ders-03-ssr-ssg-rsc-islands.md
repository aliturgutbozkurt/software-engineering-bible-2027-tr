# Bölüm 16 — Ders 3: SSR, SSG, RSC ve Islands Mimarisi: Render Stratejileri Rehberi

Web mühendisliğinin tarihi dev bir sarkaç gibidir. 2005'te her şeyi sunucuda (JSP, PHP, Rails) HTML olarak üretiyorduk; kullanıcı bir tuşa bastığında tüm sayfa beyazlaşıp baştan yükleniyordu. 2015'te sarkaç diğer uca savruldu: Tek Sayfa Uygulamalar (SPA / CSR) ile tarayıcıya boş bir `<div id="root"></div>` ve yanında 3 megabaytlık JavaScript fırlatıp *"al bunu kendin çiz"* dedik. İlk yükleme yavaşladı, SEO bozuldu, telefonlar ısındı.

2027 yılında sarkaç nihayet akılcı bir dengeye oturdu. Artık "SPA mı yoksa SSR mı?" diye din savaşı yapmıyoruz. Bunun yerine bir restoran şefi gibi düşünüyoruz: Kruvasanı sabah fırından önceden çıkarıp rafa koyarsınız (**SSG**), bifteği sipariş gelince sıcak pişirirsiniz (**SSR**), başlangıcı bekletmeden masaya getirip ana yemeği arkasından servis edersiniz (**Streaming SSR / RSC**), salatayı ise müşterinin önündeki küçük bir istasyonda interaktif olarak hazırlarsınız (**Islands**).

Bu derste, HTML'in nerede ve ne zaman üretileceğine nasıl mühendislik disipliniyle karar vereceğimizi — ve Spring Boot backend'imizin bu stratejileri nasıl uçurabileceğini — inceleyeceğiz.

## Render Stratejileri Spektrumu: CSR, SSG, SSR, RSC ve Islands

Her render stratejisi, Ders 1'de gördüğümüz **TTFB, LCP ve INP** üçgeninde farklı bir ödünleşim (trade-off) yapar. "En iyi" strateji yoktur; "o rota için doğru" strateji vardır:

| Strateji | HTML Nerede Üretilir? | İstemci JS Yükü | Güçlü Yönü | Zayıf Yönü | İdeal Kullanım Alanı |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CSR (SPA)** | Tarayıcıda | Yüksek | Zengin etkileşim, ucuz statik hosting (CDN) | Yavaş LCP, zayıf SEO, boş ekran riski | Login arkası admin panelleri, CRM/ERP, Figma benzeri araçlar |
| **SSG / ISR** | Build anında (+ arka planda yenileme) | Düşük–Orta | İnanılmaz TTFB (< 50 ms) ve LCP, sonsuz ölçek | Kişiselleştirilmiş veride zorlanır | Blog, dokümantasyon, pazarlama sayfaları, ürün katalogları |
| **Streaming SSR** | İstek anında sunucuda (parça parça) | Orta | Güncel veri + hızlı ilk bayt + tam SEO | Sunucu CPU maliyeti, dikkatli önbellekleme ister | E-ticaret ürün detayları, haber portalları, arama sonuçları |
| **RSC** *(Server Components)* | Sunucuda (sıfır JS bileşen ağacı) | Çok Düşük | Ağır kütüphaneler (tarih, markdown) sunucuda kalır | Framework bağımlılığı, zihinsel model karmaşıklığı | Veri yoğun hibrit uygulamalar (Next.js, React 19+) |
| **Islands Mimarisi** | Statik HTML okyanusu + etkileşimli adalar | Minimum | Mükemmel LCP ve INP; sadece gereken adalar hydrate olur | Adalar arası karmaşık durum paylaşımı dikkat ister | İçerik odaklı siteler, e-ticaret vitrinleri (Astro, HTMX/Web Components) |

## Hydration Vergisi ve Çözümleri: RSC ile Islands Mimarisi

Klasik SSR'ın çok sinsi bir tuzağı vardır; buna **"Tekinsiz Vadi" (Uncanny Valley)** denir. Sunucu HTML'i 120 milisaniyede gönderir, ekran harika görünür (LCP yeşil!). Kullanıcı "Sepete Ekle" butonunu görür ve tıklar... ama hiçbir şey olmaz! Çünkü tarayıcı arka planda 700 KB'lık JavaScript paketini indirip tüm sayfanın olay dinleyicilerini DOM'a bağlamakla (**Hydration**) meşguldür. Ana İş Parçacığı kilitlidir ve Ders 1'de tanıdığımız **INP** metriği yerle bir olur.

2027'nin iki yıldızı — **Islands Mimarisi** ve **React Server Components (RSC)** — tam olarak bu "Hydration Vergisi"ni sıfırlamak için vardır:

```text
  KLASİK SSR (Tüm sayfa hydrate olur)         ISLANDS / RSC MİMARİSİ (Sadece adalar!)
  ┌─────────────────────────────────┐         ┌─────────────────────────────────┐
  │ [JS] Navbar                     │         │ [0 KB JS] Statik Navbar         │
  │ [JS] Ürün Başlığı & Açıklaması  │         │ [0 KB JS] Ürün Başlığı & Metin  │
  │ [JS] Sepete Ekle Butonu         │         │ [Ada #1: 8 KB] Sepete Ekle      │
  │ [JS] 40 Satır Yorum Listesi     │         │ [0 KB JS] Yorum Listesi (HTML)  │
  │ [JS] Footer & KVKK Linkleri     │         │ [0 KB JS] Footer (Asla JS yok!) │
  └─────────────────────────────────┘         └─────────────────────────────────┘
   Hydration: 650 KB JS -> Yavaş INP           Hydration: 8 KB JS -> Anında INP!
```

**Islands Mimarisi** sayfayı statik bir HTML okyanusu olarak görür; sadece gerçekten etkileşim gerektiren "Sepete Ekle" veya "Resim Galerisi" gibi bileşenler birer **ada** olarak işaretlenir ve tarayıcıya sadece o adaların JavaScript'i gönderilir (hatta çoğu zaman sadece kullanıcı o adaya kaydırdığında — `client:visible` — yüklenir). **RSC** ise bileşen düzeyinde benzer bir mucize yapar: Sadece sunucuda çalışan bileşenler veritabanına veya mikroservislere doğrudan erişir, çıktılarını hafif bir akış (payload) olarak gönderir ve kullandıkları kütüphaneler istemci paketine **hiç girmez**.

> **Mühendis Notu:** Bir bileşenin kullanıcı etkileşimine (`onClick`, `onChange`, tarayıcı API'leri) ihtiyacı yoksa, onun JavaScript kodunu kullanıcının telefonuna göndermek için tek bir geçerli sebebiniz bile yoktur. Footer bileşeni için 15 KB JavaScript göndermek dijital israftır.

## Spring Boot 4.0 + Java 25 ile Hibrit Render: Streaming SSR ve On-Demand ISR

Modern render stratejileri sadece Node.js dünyasına ait değildir. Java 21–25'in **Virtual Threads** gücüyle Spring Boot 3.4+/4.0, hem doğrudan **Streaming SSR** sunmak hem de Next.js/Astro gibi bir frontend katmanına ultra-hızlı **BFF (Backend for Frontend)** ve **On-Demand ISR Revalidation** sağlamak için olağanüstü bir motordur.

Aşağıdaki örnekte, ürün detay sayfası için kritik "Kabuk + Hero" bölümünü tarayıcıya ilk 15 milisaniyede gönderen (TTFB ve LCP'yi uçuran), ardından yavaş olan "Kişiselleştirilmiş Öneriler" servisi hazır olduğunda aynı HTTP/3 akışı üzerinden HTML parçası olarak akan bir **Progressive Streaming SSR** uç noktası ve ürün değiştiğinde CDN/ISR önbelleğini anında tazeleyen bir tetikleyici görüyoruz:

```java
package com.bible.render.ssr;

import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.client.RestClient;
import org.springframework.web.servlet.mvc.method.annotation.StreamingResponseBody;

import java.io.BufferedWriter;
import java.io.OutputStreamWriter;
import java.nio.charset.StandardCharsets;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

@RestController
@RequestMapping("/products")
public class ProductStreamingController {

    private final ProductCatalogService catalogService;
    private final RecommendationService recommendationService;
    private final RestClient frontendRevalidator;
    // Java 21+ Virtual Threads: Her paralel çağrı tüy kadar hafif
    private final ExecutorService vtExecutor = Executors.newVirtualThreadPerTaskExecutor();

    public ProductStreamingController(
            ProductCatalogService catalogService,
            RecommendationService recommendationService,
            RestClient.Builder restClientBuilder) {
        this.catalogService = catalogService;
        this.recommendationService = recommendationService;
        this.frontendRevalidator = restClientBuilder.baseUrl("https://edge.myshop.com").build();
    }

    @GetMapping(value = "/{id}", produces = MediaType.TEXT_HTML_VALUE)
    public ResponseEntity<StreamingResponseBody> streamProductPage(@PathVariable Long id) {
        // 1) Yavaş öneri servisini arka planda hemen başlat (waterfall yapma!)
        CompletableFuture<List<String>> recsFuture =
                CompletableFuture.supplyAsync(() -> recommendationService.findForProduct(id), vtExecutor);

        // 2) Hızlı ürün verisini (Redis/DB) çek
        var product = catalogService.findById(id);

        StreamingResponseBody stream = outputStream -> {
            try (var writer = new BufferedWriter(new OutputStreamWriter(outputStream, StandardCharsets.UTF_8))) {
                // İlk parça: Kritik HTML + LCP görseli + etkileşimli "Sepet Adası" anında tarayıcıya akar
                writer.write("""
                        <!doctype html>
                        <html lang="tr">
                        <head><meta charset="utf-8"><title>%s</title></head>
                        <body>
                          <main>
                            <h1>%s</h1>
                            <img src="%s" width="800" height="600" fetchpriority="high" alt="%s" />
                            <!-- Sadece bu Web Component / Ada istemcide hydrate olur -->
                            <add-to-cart-island product-id="%d" price="%s"></add-to-cart-island>
                          </main>
                        """.formatted(product.name(), product.name(), product.heroImageUrl(),
                        product.name(), product.id(), product.price()));
                writer.flush(); // Tarayıcı LCP'yi hemen boyamaya başlar!

                // İkinci parça: Öneriler hazır olunca akıştan gönderilir
                List<String> recommendations = recsFuture.join();
                writer.write("<section id=\"recs\"><h2>Bunları da Beğenebilirsiniz</h2><ul>");
                for (String rec : recommendations) {
                    writer.write("<li>" + rec + "</li>");
                }
                writer.write("</ul></section></body></html>");
                writer.flush();
            }
        };

        return ResponseEntity.ok()
                .header("X-Accel-Buffering", "no") // Reverse proxy'nin akışı tamponlamasını engelle
                .body(stream);
    }

    // Ürün güncellendiğinde SSG/ISR önbelleğini etiket bazlı (tag-based) anında yenile
    public void invalidateProductEdgeCache(Long productId) {
        frontendRevalidator.post()
                .uri("/api/revalidate?tag=product-" + productId)
                .header("X-Revalidate-Secret", "${app.edge.secret}")
                .retrieve()
                .toBodilessEntity();
    }
}
```

Gördüğünüz gibi burada iki kritik mimari hamle var: Birincisi, öneri servisini ürün sorgusundan **önce** Virtual Thread üzerinde başlattık; yani klasik SSR'ın baş belası olan *ardışık ağ şelalesi (waterfall)* oluşmadı. İkincisi, `writer.flush()` ile tarayıcıya ilk baytları ve LCP görselini bekletmeden yolladık; öneriler 400 ms sonra gelse bile kullanıcı sayfayı çoktan görmüş oldu!

> **Altın Kural:** Tüm uygulama için tek bir render stratejisi seçmek zorunda değilsiniz. Pazarlama ve blog sayfalarını **SSG**, ürün kataloglarını **ISR + Islands**, yüksek dinamik sayfaları **Streaming SSR / RSC**, oturum arkası karmaşık yönetim panellerini ise **CSR** olarak tasarlayın. Hibrit mimari 2027'nin varsayılan standardıdır.

## Sık Yapılan Hatalar ve Tuzaklar

- **Login Arkasındaki Yönetim Paneline Zorla SSR Yazmak:** SEO'nun sıfır öneme sahip olduğu, kullanıcıların günde 6 saat açık tuttuğu bir ERP/Admin ekranını SSR yapmaya çalışmak sunucu faturasını şişirir ve her sekme geçişinde gereksiz TTFB ekler. Orada temiz bir CSR + Ders 2'deki Server State önbelleği çok daha doğru bir tercihtir.
- **SSR İçinde Veri Şelalesi (Sequential Waterfall) Oluşturmak:** Sunucuda önce kullanıcıyı çek, bitince sepeti çek, o bitince önerileri çek şeklinde ardışık çağrılar yapmak TTFB'yi 2 saniyeye çıkarır. Bağımsız çağrıları daima paralel başlatın (`StructuredTaskScope` veya `CompletableFuture` + Virtual Threads).
- **Hydration Mismatch (Uyuşmazlık) Hataları:** Sunucuda render ederken `new Date()` veya `Math.random()` üretip istemcide farklı bir sonuç çıkması, tarayıcının tüm DOM'u çöpe atıp baştan çizmesine neden olur. Zamana veya tarayıcıya bağlı (`window.innerWidth`) değerleri asla ilk render'da doğrudan HTML'e gömmeyin.
- **Reverse Proxy Tamponlamasını (Buffering) Unutmak:** Spring Boot'ta mükemmel bir Streaming SSR yazarsınız, ama önündeki Nginx/Envoy yanıtın tamamını tamponlayıp (buffering) tek seferde gönderir. `X-Accel-Buffering: no` başlığını ve proxy ayarlarını mutlaka doğrulayın.

## Özet ve Altın Kurallar

- **Render stratejisi rota bazlı seçilir:** Statik içerikte **SSG/ISR**, dinamik ve SEO kritik sayfalarda **Streaming SSR / RSC + Islands**, kapalı devre karmaşık araçlarda **CSR** kazandırır.
- **Hydration bir vergidir:** İstemciye gönderdiğiniz her kilobayt JavaScript, INP metriğinden çalar. Sadece etkileşimli "adaları" hydrate edin.
- **Streaming ile TTFB ve LCP'yi kurtarın:** Yavaş yan servislerin tüm HTML yanıtını rehin almasına izin vermeyin; kritik kabuğu anında `flush` edip ikincil verileri arkadan akıtın.
- **On-Demand Revalidation ile SSG'yi dinamikleştirin:** Backend verisi değiştiğinde etiket bazlı (`product-{id}`) önbellek temizleme tetikleyerek hem statik hızı hem de taze veriyi aynı anda yakalayın.

## Pratik Görev

Yukarıdaki `ProductStreamingController` örneğini kendi yerel ortamınızda Spring Boot ile ayağa kaldırın:

1. `RecommendationService` içine yapay bir `Thread.sleep(1500)` gecikmesi koyun.
2. Önce klasik (tamamını bekleyen) bir `@GetMapping` ile sayfayı açın ve Chrome DevTools Network sekmesinde **TTFB** ile **LCP** sürelerini ölçün.
3. Ardından `StreamingResponseBody` + `flush()` sürümüne geçin ve aynı testi tekrarlayın. İlk başlık ve görselin 1.5 saniye beklemeden ekrana çizildiğini, önerilerin ise 1.5 saniye sonra akıştan gelip yerleştiğini gözlemleyin.

Bir sonraki derste, sayfalarımız ışık hızında çizildikten sonra onların tutarlı, bakımı kolay ve herkes tarafından kullanılabilir olmasını sağlayan **Tasarım Sistemleri (Design Systems), Erişilebilirlik (a11y) ve Modern CSS Mimarisi** konusuna geçeceğiz.

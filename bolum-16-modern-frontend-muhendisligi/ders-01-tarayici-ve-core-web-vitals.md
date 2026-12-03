# Bölüm 16 — Ders 1: Tarayıcı Nasıl Çalışır? DOM, Rendering Pipeline ve Core Web Vitals

Bir e-ticaret ekibinde klasik bir Cuma öğleden sonrası hayal edin. Backend ekibi Java 25 Virtual Threads, optimize edilmiş PostgreSQL sorguları ve Redis önbelleğiyle övünüyor; API'nin P99 yanıt süresi 18 milisaniye! Slack'te kutlama emojileri uçuşuyor. Derken Ürün Müdürü odaya girip o meşhur cümleyi kuruyor: *"Arkadaşlar, mobilde ürün sayfası 3,5 saniye beyaz ekranda donuyor, sepete ekle butonuna basınca yarım saniye tepki vermiyor ve dönüşüm oranı %14 düştü."*

Backend 18 milisaniyede cevap veriyorsa o 3,5 saniye nereye gitti?

Cevap basit: **Tarayıcı, sunucudan gelen HTML'i ekrana yansıtan pasif bir televizyon değildir.** Tarayıcı; kendi ağ yığını, çoklu işlem (multi-process) mimarisi, JavaScript motoru (V8, SpiderMonkey, JavaScriptCore), düzen hesaplayıcısı ve GPU hızlandırmalı kompozitörü olan devasa bir işletim sistemi gibidir. Michelin yıldızlı bir mutfakta yemeği 18 milisaniyede tabağa koyabilirsiniz; ama garson salona çıkıp masayı sıfırdan monte ediyor, karanlıkta 4 MB'lık menüyü okuyup sandalyelerin yerini üç kez değiştiriyorsa müşteri aç kalır.

2027 yılında "ben sadece backend yazıyorum" ya da "ben sadece React bileşeni yazıyorum" lüksümüz kalmadı. Frontend'in nasıl boyandığını bilmeyen bir mühendis, performans sorunlarının yarısını karanlıkta arar. Gelin kaputu açalım ve bir HTTP/3 paketinin ekrandaki piksellere dönüşme yolculuğuna yakından bakalım.

## Kritik Render Yolu (Critical Rendering Path): Baytlardan Piksellere

Kullanıcı adres çubuğuna URL'yi yazıp Enter'a bastığında, HTTP/3 (QUIC) bağlantısı üzerinden ilk HTML baytları tarayıcıya akar. Tarayıcı, dosyanın tamamının inmesini beklemez; gelen baytları akış (streaming) halinde işleyerek **Kritik Render Yolu (Critical Rendering Path - CRP)** adı verilen boru hattını çalıştırır:

```text
  [HTTP/3 Akışı]
        │
        ├──▶ HTML Baytları ──▶ Tokenizer ──▶ DOM Ağacı
        │                                        │
        └──▶ CSS Baytları  ──▶ CSS Parser ──▶ CSSOM Ağacı
                                                 │
                                                 ▼
                                         [ Render Tree ]
                                 (Sadece görünür düğümler)
                                                 │
                                                 ▼
                                      [ Layout / Reflow ]
                              (Geometri: x, y, genişlik, yükseklik)
                                                 │
                                                 ▼
                                            [ Paint ]
                              (Pikseller: renk, gölge, metin, kenarlık)
                                                 │
                                                 ▼
                                          [ Composite ]
                           (Katmanların GPU üzerinde birleştirilmesi)
```

Bu boru hattındaki her adımın maliyeti farklıdır ve asıl performans savaşları burada kazanılır:

1. **DOM ve CSSOM İnşası:** HTML ayrıştırıcısı etiketleri okuyup DOM (*Document Object Model*) ağacını kurar. Bu sırada bir `<link rel="stylesheet">` gördüğünde CSS'i indirip CSSOM'u oluşturur. CSS, **render-blocking** (çizimi engelleyen) bir kaynaktır; çünkü tarayıcı stil bilgisi olmadan sayfayı çizerse kullanıcı bir anlığına çirkin, stilsiz bir sayfa (FOUC) görür.
2. **Parser-Blocking JavaScript:** Tarayıcı düz bir `<script src="...">` etiketi gördüğünde HTML ayrıştırmayı durdurur. Çünkü o JavaScript kodu DOM'u değiştirebilir. Bu yüzden 2027'de `defer`, `async` veya `<script type="module">` kullanmadan senkron script koymak, otobanda el frenini çekmekle eşdeğerdir. Modern tarayıcılardaki **Preload Scanner**, ana ayrıştırıcı beklerken HTML'in ilerisine göz atıp kritik görsel ve fontları önceden indirmeye çalışır.
3. **Render Tree ve Layout (Reflow):** DOM ve CSSOM birleşerek sadece ekranda gerçekten görünecek elemanlardan oluşan Render Tree'yi oluşturur (`display: none` olanlar buraya girmez, `visibility: hidden` olanlar girer). Ardından **Layout** aşaması her kutunun ekrandaki kesin piksel koordinatlarını hesaplar.
4. **Paint ve Composite:** **Paint** aşaması her katmanı piksellere (renk, kenarlık, gölge) boyar. Son olarak **Composite** aşaması, bu katmanları doğru sırayla (z-index) üst üste bindirip GPU üzerinden ekrana basar.

> **Mühendis Notu:** Animasyon yaparken `top`, `left`, `width` veya `margin` özelliklerini değiştirmek her karede **Layout → Paint → Composite** zincirini tetikler ve Ana İş Parçacığını (Main Thread) boğar. Oysa `transform` ve `opacity` değişiklikleri doğrudan **Compositor Thread** üzerinde GPU ile işlenir; Layout ve Paint tamamen atlanır. 60/120 FPS akıcılığın sırrı budur.

## Core Web Vitals (2027 Standartları): Hızı Mühendis Gözüyle Ölçmek

"Sayfa hızlı açılıyor" bir mühendislik metriği değildir. Google ve web ekosisteminin 2027 itibarıyla standartlaştırdığı **Core Web Vitals (CWV)** üçlüsü, kullanıcının hissettiği deneyimi üç somut eksende ölçer: **Yükleme (LCP)**, **Etkileşim (INP)** ve **Görsel Kararlılık (CLS)**. (Eski dostumuz FID, yerini 2024'te çok daha dürüst bir metrik olan INP'ye bırakıp emekliye ayrıldı.)

| Metrik | Ne Ölçer? | İyi (Hedef) | Geliştirilmeli | Kötü | Başlıca Suçlular |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LCP** *(Largest Contentful Paint)* | Ekrandaki en büyük içerik öğesinin (hero görsel veya başlık) çizilme süresi | ≤ 2.5 sn | 2.5 – 4.0 sn | > 4.0 sn | Yavaş TTFB, sıkıştırılmamış görsel, `loading="lazy"` verilmiş hero resmi |
| **INP** *(Interaction to Next Paint)* | Kullanıcının tıklama/yazma anından bir sonraki karenin boyanmasına kadar geçen en kötü gecikme | ≤ 200 ms | 200 – 500 ms | > 500 ms | 50 ms üstü Long Tasks, ağır JS hydration, devasa DOM ağaçları |
| **CLS** *(Cumulative Layout Shift)* | Sayfa yüklenirken elemanların beklenmedik şekilde kayması | ≤ 0.1 | 0.1 – 0.25 | > 0.25 | Boyutsuz `<img>` / reklam alanları, geç yüklenen web fontları (FOUT) |
| **TTFB** *(Destekleyici)* | İlk baytın sunucudan gelme süresi | ≤ 800 ms | 800 – 1800 ms | > 1800 ms | Yavaş DB sorguları, soğuk önbellek, uzak CDN düğümü |

Burada kritik bir ayrım var: **Lab Data (Laboratuvar Verisi)** vs. **Field Data (Saha Verisi / RUM)**. Kendi fiber internetli, M4 işlemcili bilgisayarınızda Lighthouse çalıştırıp 99 puan almak egonuza iyi gelir ama gerçeği yansıtmaz. Asıl gerçek, metroda 4G'si tek çizgi çeken, 4 yıllık orta segment Android telefona sahip kullanıcınızın yaşadığı 75. yüzdelik (P75) deneyimdir.

> **Altın Kural:** Laboratuvar araçlarını (Lighthouse, Chrome DevTools) hata ayıklamak için, Saha Verilerini (RUM) ise karar almak için kullanın. Kullanıcılarınızın P75 metriklerini ölçmüyorsanız performans optimizasyonu değil, tahmin yürütüyorsunuz demektir.

## Backend Tarafından Tarayıcıyı Hızlandırmak: Spring Boot ile Render Optimizasyonu

"Peki Java ve Spring Boot yazan ekibin tarayıcı render boru hattıyla ne işi var?" Çok işi var! LCP süresinin neredeyse yarısı sunucunun tarayıcıya doğru ipuçlarını zamanında verip vermemesine bağlıdır.

İlk olarak, sunucu yanıt başlıklarına **`Link: rel=preload`** (HTTP/3 ve 103 Early Hints ile harika çalışır) ve **`Server-Timing`** başlıkları ekleyerek hem tarayıcının kritik LCP görselini HTML'i beklemeden indirmesini sağlayabilir hem de Chrome DevTools Network sekmesinde backend darboğazlarını doğrudan görebilirsiniz:

```java
package com.bible.frontendperf.web;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.HttpHeaders;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.concurrent.TimeUnit;

@Component
public class RenderingHintsFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        long startNanos = System.nanoTime();

        // Tarayıcı HTML'i ayrıştırmadan kritik LCP görseli ve fontu istemeye başlasın
        if (request.getRequestURI().startsWith("/products/")) {
            response.addHeader(HttpHeaders.LINK,
                    "</assets/hero-lcp.avif>; rel=preload; as=image; fetchpriority=high");
            response.addHeader(HttpHeaders.LINK,
                    "</assets/inter-var.woff2>; rel=preload; as=font; type=\"font/woff2\"; crossorigin");
        }

        filterChain.doFilter(request, response);

        long durationMs = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - startNanos);
        // Chrome DevTools -> Network -> Timing sekmesinde doğrudan görünür
        response.addHeader("Server-Timing", "app;dur=" + durationMs + ";desc=\"Spring Boot Render\"");
    }
}
```

İkinci olarak, sahadaki gerçek kullanıcıların Core Web Vitals verilerini toplayıp OpenTelemetry / Micrometer üzerinden Prometheus veya Grafana panolarınıza aktaran hafif bir **RUM Ingestion** uç noktası kuralım. Tarayıcı tarafında `web-vitals` kütüphanesi `navigator.sendBeacon()` ile sayfa kapanırken bile veriyi güvenle gönderir:

```javascript
import { onLCP, onINP, onCLS } from 'web-vitals';

const sendVital = ({ name, value, rating }) => {
  const payload = JSON.stringify({
    metric: name,
    value,
    rating,
    route: window.location.pathname
  });
  navigator.sendBeacon('/api/rum/vitals', new Blob([payload], { type: 'application/json' }));
};

onLCP(sendVital);
onINP(sendVital);
onCLS(sendVital);
```

Spring Boot tarafında ise bunu Java 21+ `record` ve Micrometer `DistributionSummary` ile saniyede binlerce isteği terlemeden yutacak şekilde karşılarız:

```java
package com.bible.frontendperf.rum;

import io.micrometer.core.instrument.DistributionSummary;
import io.micrometer.core.instrument.MeterRegistry;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.PositiveOrZero;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

import java.util.Set;

@RestController
@RequestMapping("/api/rum")
public class WebVitalsController {

    private static final Set<String> ALLOWED_METRICS = Set.of("LCP", "INP", "CLS", "TTFB");
    private final MeterRegistry meterRegistry;

    public WebVitalsController(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
    }

    public record WebVitalEvent(
            @NotBlank String metric,
            @PositiveOrZero double value,
            @NotBlank String rating,
            @NotBlank String route
    ) {}

    @PostMapping("/vitals")
    @ResponseStatus(HttpStatus.ACCEPTED)
    public void recordVital(@Valid @RequestBody WebVitalEvent event) {
        if (!ALLOWED_METRICS.contains(event.metric())) {
            return; // Bilinmeyen metriklerle cardinality patlamasını önle
        }

        DistributionSummary.builder("frontend.cwv." + event.metric().toLowerCase())
                .description("Real User Monitoring Core Web Vitals")
                .tag("rating", event.rating())
                .tag("route", normalizeRoute(event.route()))
                .publishPercentiles(0.5, 0.75, 0.95)
                .register(meterRegistry)
                .record(event.value());
    }

    private String normalizeRoute(String route) {
        // /products/98421 -> /products/{id} (Prometheus cardinality koruması!)
        return route.replaceAll("/\\d+", "/{id}");
    }
}
```

`normalizeRoute` metoduna dikkat ettiniz mi? Eğer her ürün ID'sini ayrı bir Micrometer etiketi olarak kaydederseniz Prometheus belleğiniz öğle yemeğinden önce alev alır. Frontend telemetrisinde bile backend disiplini şarttır.

## Sık Yapılan Hatalar ve Tuzaklar

- **Hero görseline `loading="lazy"` koymak:** En yaygın kendi ayağına sıkma hareketidir. Tarayıcıya "ekrandaki en önemli görseli en son indir" demiş olursunuz ve LCP bir anda 1,5 saniye fırlar. İlk ekrandaki (above-the-fold) LCP görseline `loading="eager"` ve `fetchpriority="high"` verin.
- **Layout Thrashing (Zorunlu Senkron Düzen):** Bir `for` döngüsü içinde önce DOM'dan geometrik veri okuyup (`element.offsetHeight`), hemen ardından stil yazmak (`element.style.width = ...`) tarayıcıyı her adımda tüm sayfanın Layout'unu baştan hesaplamaya zorlar. Okumaları tek blokta, yazmaları tek blokta toplayın.
- **Ana İş Parçacığını (Main Thread) Uzun Görevlerle Kilitlemek:** 50 milisaniyeyi aşan her JavaScript görevi bir **Long Task**'tır. Kullanıcı o sırada bir butona tıklarsa tarayıcı tepki veremez ve INP metriği kırmızıya döner. Ağır işleri `scheduler.yield()` ile bölün veya Web Worker'a taşıyın.
- **Boyutsuz Görsel ve Dinamik Banner'lar:** `<img>` etiketinde `width`/`height` (veya CSS `aspect-ratio`) belirtmemek, görsel indiğinde alttaki metnin zıplamasına yol açar. Kullanıcı tam "İptal"e basacakken sayfa kayıp "Satın Al"a tıkladığında CLS sadece bir metrik olmaktan çıkar, destek biletine dönüşür.

## Özet ve Altın Kurallar

- Tarayıcı bir akış motorudur: **DOM + CSSOM → Render Tree → Layout → Paint → Composite** sırasını bilmek, performans darboğazlarını saniyeler içinde teşhis etmenizi sağlar.
- Animasyonları daima GPU dostu `transform` ve `opacity` ile yapın; Layout tetikleyen özelliklerden uzak durun.
- 2027'de kullanıcı deneyiminin üç temel göstergesi **LCP (≤ 2.5 sn)**, **INP (≤ 200 ms)** ve **CLS (≤ 0.1)** metrikleridir; kararları daima gerçek kullanıcıların P75 (RUM) verilerine göre verin.
- Frontend performansı backend'de başlar: HTTP/3, `Link: rel=preload` başlıkları, `Server-Timing` gözlemlenebilirliği ve hızlı TTFB olmadan kusursuz bir LCP elde edemezsiniz.

## Pratik Görev

Mevcut bir Spring Boot web uygulamanıza (veya basit bir ürün detay sayfası sunan yeni bir demo projeye) yukarıdaki `RenderingHintsFilter` ve `WebVitalsController` bileşenlerini ekleyin. Ardından Chrome DevTools'u açın:

1. **Network** sekmesinde hızı *"Slow 4G"*, **Performance** sekmesinde CPU'yu *"4x slowdown"* olarak kısıtlayın.
2. Sayfayı yenileyip bir Performance kaydı (trace) alın; **LCP öğesini** ve **50 ms'den uzun en az bir Long Task'ı** tespit edin.
3. LCP öğesine `fetchpriority="high"` ve backend'den `Link: rel=preload` başlığı ekleyip ölçümü tekrarlayın; `Server-Timing` çıktısı ile yeni LCP süresini karşılaştırıp farkı kaydedin.

Bir sonraki derste, tarayıcının çizdiği bu arayüzü büyüyen ekiplerde spagettiye çevirmeden nasıl kurgulayacağımızı — **Bileşen Mimarisi ve Durum Yönetimi (Local, Server ve URL State)** konusunu — masaya yatıracağız.

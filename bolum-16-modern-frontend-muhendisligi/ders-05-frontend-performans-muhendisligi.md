# Bölüm 16 — Ders 5: Frontend Performans Mühendisliği: Bundle, Caching ve Algılanan Hız

Houston Havalimanı'nın meşhur bagaj hikâyesini bilir misiniz? Yolcular valizlerini 8 dakika beklemekten şikâyetçidir. Havalimanı yönetimi milyonlarca dolar harcayıp konveyör bandını hızlandırmak yerine akıllıca bir şey yapar: Uçakların yanaştığı kapıları bagaj bandından biraz daha uzağa taşır. Yolcular artık 6 dakika yürüyüp sadece 2 dakika bekler — toplam süre hâlâ 8 dakikadır ama şikâyetler neredeyse sıfıra iner!

Performans mühendisliğinin iki yarısı vardır: **Gerçek Hız** (daha küçük paketler, daha akıllı önbellekleme, Brotli/Zstd sıkıştırma) ve **Algılanan Hız** (insan beyninin beklediğini hissetmemesi). İlk dört derste tarayıcının nasıl çizdiğini, durumu nasıl yönettiğimizi, render stratejilerini ve erişilebilir CSS mimarisini kurduk. Şimdi bu bölümün finalinde, uygulamamızı hem laboratuvarda hem de kullanıcının zihninde *ışık hızına* taşıyacağız.

## Bundle Mühendisliği ve Performans Bütçeleri: Her Kilobaytın Hesabını Sormak

Ders 1'de gördüğümüz gibi, JavaScript sadece indirilen bir dosya değildir; tarayıcının onu sıkıştırmadan açması, ayrıştırması (parse), derlemesi ve çalıştırması gerekir. 1 MB'lık bir görsel ile 1 MB'lık bir JavaScript dosyasının maliyeti arasında uçurum vardır: Görsel sadece çözülür ve çizilir; 1 MB JavaScript ise orta segment bir telefonda Ana İş Parçacığını 1,5 saniye kilitler.

2027'de modern derleyicilerle (Vite / Rolldown, Turbopack) paket boyutunu disiplin altında tutmanın dört temel kuralı vardır:

1. **Rota ve Etkileşim Bazlı Bölme (Code Splitting):** Kullanıcı ana sayfayı açtığında, sadece "PDF Fatura İndir" butonuna basınca çalışacak 280 KB'lık grafik/PDF kütüphanesini indirmemelidir. Dinamik `import()` ile ağır modülleri sadece ihtiyaç anında yükleyin.
2. **Tree-Shaking Dostu Yazım:** ESM (`import/export`) kullanın ve devasa "barrel" (`index.ts`) dosyalarından tek bir fonksiyon çekmek için bütün klasörü pakete dahil etme tuzağına düşmeyin.
3. **Medya ve Font Diyeti:** Görsellerde **AVIF** (yedek WebP), fontlarda ise sadece Türkçe/Latin karakter alt kümesi çıkarılmış (**subsetted**) değişken **WOFF2** fontları kullanın.
4. **CI/CD Performans Bütçesi (Performance Budget):** Bir geliştirici yanlışlıkla koca bir tarih veya ikon kütüphanesini tek satırla içeri alabilir. Bütçeyi CI hattına koyun: *"Başlangıç JS paketi sıkıştırılmış (Brotli) 150 KB'ı geçerse build kırmızıya dönsün!"*

> **Altın Kural:** En hızlı JavaScript kodu, tarayıcıya hiç göndermediğiniz JavaScript kodudur. Her yeni NPM paketi eklemeden önce *"Bunu 2027'nin yerel tarayıcı API'si (`Intl`, `URLPattern`, `<dialog>`, `structuredClone`) zaten çözüyor mu?"* diye sorun.

## Çok Katmanlı HTTP Önbellekleme (Caching) ve Spring Boot Yapılandırması

Ağa hiç çıkmayan bir istek, her zaman 0 milisaniyedir. İyi kurgulanmış bir önbellek stratejisi, isteği Spring Boot sunucunuza ulaşmadan önce katman katman eritir:

```text
  [Kullanıcı Tıklaması]
         │
         ▼
  1. Tarayıcı Bellek / Disk Cache (0 ms — immutable statik varlıklar)
         │ (miss)
         ▼
  2. CDN Edge Sunucusu (15–30 ms — public, s-maxage, stale-while-revalidate)
         │ (miss)
         ▼
  3. Spring Boot Origin (HTTP/3 + Brotli/Gzip + ETag 304 Not Modified)
```

Ancak her kaynağın önbellek kuralı farklıdır. En sık yapılan hata, HTML ile hash'li JS dosyasına aynı başlığı vermektir. İşte 2027'nin eksiksiz `Cache-Control` haritası:

| Kaynak Türü | Örnek | Önerilen `Cache-Control` Başlığı | Neden? |
| :--- | :--- | :--- | :--- |
| **Giriş HTML'i** | `/index.html` | `public, no-cache` (+ `ETag`) | Her ziyarette sunucuya "değişti mi?" diye sorar; değişmediyse `304` döner, yeni deploy anında görünür |
| **Hash'li Statik Varlıklar** | `/assets/app.8f3a1c.js` | `public, max-age=31536000, immutable` | İçerik değişince dosya adı (hash) değişir; 1 yıl boyunca ağa hiç çıkılmaz |
| **Katalog / Genel API** | `/api/v1/products` | `public, max-age=30, stale-while-revalidate=300` | Kullanıcı eskiyi 0 ms'de görürken arka planda taze veri çekilir |
| **Kişisel / Hassas API** | `/api/v1/me/orders` | `private, no-store` | Asla paylaşımlı CDN'de veya disk önbelleğinde saklanmamalıdır (KVKK/güvenlik!) |

Spring Boot 3.4+/4.0 tarafında statik varlıklar için otomatik içerik hash'leme, `immutable` önbellekleme ve HTML için güvenli `no-cache` politikasını tek bir yapılandırma sınıfıyla jilet gibi kurabiliriz:

```java
package com.bible.perf.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.http.CacheControl;
import org.springframework.web.servlet.config.annotation.ResourceHandlerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
import org.springframework.web.servlet.resource.VersionResourceResolver;

import java.time.Duration;

@Configuration
public class FrontendCachingConfig implements WebMvcConfigurer {

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        // 1) İçerik hash'li varlıklar (JS, CSS, AVIF, WOFF2): 1 yıl immutable önbellek!
        registry.addResourceHandler("/assets/**")
                .addResourceLocations("classpath:/static/assets/")
                .setCacheControl(CacheControl.maxAge(Duration.ofDays(365))
                        .cachePublic()
                        .immutable())
                .resourceChain(true)
                .addResolver(new VersionResourceResolver().addContentVersionStrategy("/**"));

        // 2) index.html: Asla körü körüne saklama, ETag ile doğrula (no-cache != no-store!)
        registry.addResourceHandler("/index.html", "/")
                .addResourceLocations("classpath:/static/")
                .setCacheControl(CacheControl.noCache().cachePublic().mustRevalidate());
    }
}
```

Sunucu sıkıştırmasını ve HTTP/2–HTTP/3 aktarımını da `application.yaml` üzerinden açarak metin tabanlı yanıtları (HTML, JS, CSS, JSON) ortalama %70–80 küçültürüz:

```yaml
server:
  http2:
    enabled: true
  compression:
    enabled: true
    min-response-size: 1KB
    mime-types:
      - text/html
      - text/css
      - application/javascript
      - application/json
      - image/svg+xml
```

> **Mühendis Notu:** `Cache-Control: no-cache` başlığı "asla önbelleğe alma" demek **değildir!** "Önbelleğe al ama kullanmadan önce sunucuya `If-None-Match` (ETag) ile değişip değişmediğini sor" demektir. Gerçekten diske hiç yazılmasını istemediğiniz kişisel veriler ve sağlık kayıtları için daima `private, no-store` kullanın.

## Algılanan Hız (Perceived Performance): 0 Milisaniye İllüzyonu

Backend'iniz 90 milisaniyede cevap verse bile kullanıcıya dönen bir "yükleniyor çarkı (spinner)" gösterirseniz, beyin o 90 milisaniyeyi 500 milisaniye gibi algılar. 2027'de algılanan hızı zirveye taşıyan üç güçlü silahımız var:

1. **İskelet Ekranlar (Skeleton Screens) ve İyimser Arayüz (Optimistic UI):** Spinner kullanıcıya "bekliyorsun" der; gerçek sayfa düzenini taklit eden sabit boyutlu bir Skeleton ise hem **CLS** kaymasını sıfırlar hem de beyni içeriğe hazırlar. Ders 2'de gördüğümüz `If-Match` korumalı Optimistic UI ile birleştiğinde beğenme, kaydetme ve sepete ekleme anlık hissettirir.
2. **View Transitions API:** Sayfalar veya durumlar arası sert sıçramalar yerine tarayıcının yerel `document.startViewTransition()` motoruyla GPU hızlandırmalı, mobil uygulama tadında yumuşak geçişler sunun.
3. **Speculation Rules API (Önceden Render Etme):** Kullanıcı bir ürün linkinin üzerine fareyle geldiğinde (veya mobilde dokunmaya başladığında), tarayıcı o sayfayı arka planda gizlice **prerender** edebilir. Kullanıcı tıkladığı anda sayfa **0 milisaniyede** ekrana oturur!

```html
<script type="speculationrules">
{
  "prerender": [
    {
      "where": {
        "and": [
          { "href_matches": "/products/*" },
          { "not": { "href_matches": "/logout" } }
        ]
      },
      "eagerness": "moderate"
    }
  ]
}
</script>
```

Buradaki `"eagerness": "moderate"` ayarı çok akıllıdır: Sayfadaki tüm linkleri körü körüne indirmez; yalnızca kullanıcı fareyi bir linkin üzerinde 200 ms beklettiğinde (gerçek niyet gösterdiğinde) tetiklenir. Hem 0 ms geçiş kazanırsınız hem de sunucunuzu boşa yormazsınız.

## Sık Yapılan Hatalar ve Tuzaklar

- **`index.html` Dosyasına Uzun `max-age` Vermek:** Yeni sürüm çıktığınızda kullanıcıların yarısı eski `index.html`'i önbellekten açar, o dosya da artık sunucuda olmayan eski `app.oldhash.js`'yi ister ve karşınıza kıpkırmızı bir `404` beyaz ekran çıkar. HTML daima `no-cache`, hash'li varlıklar daima `immutable`!
- **Barrel Files (`index.ts`) ile Tree-Shaking'i Öldürmek:** 50 bileşeni tek bir `components/index.ts` dosyasından yeniden dışa aktarmak, çoğu derleyicide tek bir buton için 49 bileşenin yan etkilerini de pakete sürükler. Doğrudan dosya yolundan import edin veya `"sideEffects": false` beyanını doğrulayın.
- **Agresif (`immediate`) Prerender ile Kendi Kendine DDoS:** Bir listedeki 40 ürün linkinin tamamına `eagerness: "immediate"` verirseniz, her sayfa ziyareti Spring Boot sunucunuza anında 41 istek gönderir! `moderate` veya `conservative` kullanın ve `/logout`, `/checkout` gibi yan etkili rotaları mutlaka hariç tutun.
- **Sadece Masaüstünde Test Etmek:** 1 Gbps ofis internetinde 400 KB fark hissedilmez. Performans testlerini daima düşük bütçeli mobil CPU kısıtlaması ve orta halli 4G bağlantısı altında yapın.

## Özet ve Altın Kurallar

- **Bütçe yoksa disiplin yoktur:** CI/CD hattınızda sıkıştırılmış JS/CSS boyut bütçesi tanımlayın; her kilobaytın hesabını sorun.
- **Doğru önbellek stratejisi hayat kurtarır:** Hash'li varlıklara `max-age=31536000, immutable`, `index.html`'e `no-cache` (+ `ETag`), kişisel verilere `private, no-store` verin.
- **Algılanan hız, gerçek hız kadar önemlidir:** Skeleton ekranlar, Optimistic UI, View Transitions ve `moderate` Speculation Rules ile kullanıcıya 0 milisaniye deneyimi yaşatın.
- **Bölüm 16'nın büyük resmi:** Tarayıcı render boru hattını (Ders 1), temiz durum sınırlarını (Ders 2), hibrit render stratejilerini (Ders 3), erişilebilir tasarım sistemlerini (Ders 4) ve performans mühendisliğini (Ders 5) birleştirdiğinizde, 2027 standartlarında sarsılmaz bir frontend mimarisi kurmuş olursunuz.

## Pratik Görev

Kendi Spring Boot + Frontend projenizde aşağıdaki 3 adımlı performans sprintini tamamlayın:

1. `FrontendCachingConfig` sınıfını projenize ekleyip `/assets/**` için `immutable`, `/index.html` için `no-cache` başlıklarının döndüğünü `curl -I` veya Chrome DevTools Network sekmesiyle doğrulayın.
2. Frontend derleyicinizin paket analizörünü (`rollup-plugin-visualizer` veya `@next/bundle-analyzer`) çalıştırın; en büyük 3 bağımlılığı bulun ve bunlardan en az birini dinamik `import()` ile tembel yüklemeye (lazy-load) alın.
3. Ürün veya detay linklerinize `eagerness: "moderate"` ayarlı `<script type="speculationrules">` ekleyin; Chrome DevTools → **Application → Speculative loads** panelinden fareyle üzerine geldiğinizde sayfanın arka planda nasıl `prerender` edildiğini ve tıkladığınızda **0 ms**'de açıldığını gözlemleyin.

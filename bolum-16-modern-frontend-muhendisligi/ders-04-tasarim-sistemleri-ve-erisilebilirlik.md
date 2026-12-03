# Bölüm 16 — Ders 4: Tasarım Sistemleri (Design Systems), Erişilebilirlik (a11y) ve CSS Mimarisi

Bir şirkette frontend kod tabanının yaşını anlamanın en hızlı yolu, proje klasöründe `grep` ile kaç farklı "ana mavi" renk kodu tanımlandığına bakmaktır. Eğer karşınıza `#2563eb`, `#2462ea`, `#1d4ed8`, `#2b6cb0` ve adını kimsenin bilmediği bir `blue-new-final-v2` çıkıyorsa tebrikler: **Tasarım borcu** faiziyle birikmiş demektir. Üzerine bir de şirketin Avrupa pazarına açılırken *European Accessibility Act (EAA)* denetimine takılıp *"klavyeyle sepete ürün eklenemiyor, renk kontrastı WCAG 2.2 AA'yı geçmiyor"* raporu aldığını düşünün — bir anda "basit bir CSS işi" sandığınız konu yönetim kurulu gündemine oturur.

2027 yılında **Tasarım Sistemi (Design System)**, **Erişilebilirlik (a11y)** ve **Modern CSS Mimarisi** artık "görsel makyaj" değil; doğrudan bakım maliyetini, yasal uyumu ve Ders 1'de gördüğümüz CSSOM/INP performansını belirleyen çekirdek mühendislik disiplinleridir.

## Tasarım Sistemleri: Üç Katmanlı Design Token Mimarisi

Bir Tasarım Sistemi sadece Figma'daki buton çizimleri değildir; tasarım kararlarının kod, dokümantasyon ve erişilebilirlik sözleşmeleriyle **tek bir gerçeklik kaynağında (Single Source of Truth)** birleşmesidir. Bunun kalbinde **Design Tokens** yatar.

Token'ları doğrudan bileşenlere ham renk kodu (`#2563eb`) olarak bağlarsanız karanlık mod (Dark Mode) veya çok kiracılı (multi-tenant / white-label) bir marka desteği eklemek kâbusa dönüşür. Bunun yerine 2027'nin altın standardı olan **üç katmanlı token hiyerarşisini** kurarız:

```text
  [1. Primitive Tokens]       --blue-600: oklch(54.6% 0.245 262.88)
             │                 (Ham değerler: anlam taşımaz)
             ▼
  [2. Semantic Tokens]        --color-action-primary: var(--blue-600)
             │                 (Niyet taşır: tema/marka değişince burası güncellenir)
             ▼
  [3. Component Tokens]       --btn-primary-bg: var(--color-action-primary)
                               (Bileşene özel ince ayar sözleşmesi)
```

Bu katmanlama sayesinde karanlık moda geçerken veya B2B bir kurumsal müşteriye özel tema açarken tek bir bileşen dosyasını bile açmadan sadece **Semantic Tokens** katmanını değiştirmeniz yeterlidir.

## Erişilebilirlik (a11y): Sonradan Eklenen Bir Özellik Değil, Mühendislik Standardı

Erişilebilirlik (a11y — *accessibility*'nin ilk ve son harfi arasında 11 harf olduğu için) sadece görme engelli kullanıcılar için değildir. Güneş ışığında telefonuna bakan, tek eliyle bebek tutarken alışveriş yapan, kolu kırık olduğu için sadece klavye kullanan ya da yavaş bağlantıda ekran okuyucuyla gezen herkesi kapsar. Üstelik **WCAG 2.2 AA** uyumu 2025'ten bu yana Avrupa'da (EAA) ve pek çok regüle sektörde (finans, sağlık, kamu) yasal zorunluluktur.

Bir mühendisin her PR'da gözünü kırpmadan kontrol etmesi gereken dört temel a11y kuralı:

1. **Semantik HTML Her Zaman Kazanır:** `<div onClick={...}>Kaydet</div>` yazmayın! Yerel `<button>`, `<a href>`, `<dialog>`, `<nav>` ve `<main>` etiketleri klavye odaklamasını, Enter/Space tetiklemesini ve ekran okuyucu duyurularını **0 satır JavaScript** ile bedavaya verir.
2. **Klavye ve Odak Yönetimi (Focus Management):** Bir modal açıldığında odak modalın içine hapsolmalı (*focus trap*), `Esc` ile kapandığında odak onu açan butona geri dönmelidir. Ve lütfen: `outline: none` yazıp yerine belirgin bir `:focus-visible` halkası koymamak bir a11y suçudur.
3. **Headless UI Primitifleri Kullanın:** Karmaşık Combobox, DatePicker veya Menu bileşenlerini sıfırdan ARIA nitelikleriyle (`aria-expanded`, `aria-activedescendant`) yazmaya çalışmayın. Radix, React Aria veya Ark UI gibi erişilebilirliği kanıtlanmış *headless* primitiflerin üzerine kendi tasarım sisteminizi giydirin.
4. **Kontrast ve Hedef Boyutu:** Normal metinlerde kontrast oranı en az **4.5:1**, büyük metinlerde **3:1** olmalı; dokunmatik/tıklama hedefleri WCAG 2.2 gereği en az **24×24 CSS pikseli** (mobilde ideal 44×44 px) olmalıdır.

> **Altın Kural:** ARIA'nın birinci kuralı şudur: *"Kötü ARIA, hiç ARIA olmamasından daha kötüdür."* Yerel bir HTML etiketi işinizi görüyorsa ona `role="button"` ve beş tane `aria-*` özelliği ekleyip tarayıcıyla kavga etmeyin.

## 2027'de Modern CSS Mimarisi: Zero-Runtime ve Yerel Süper Güçler

Eskiden tarayıcı CSS'i yetersiz olduğu için Sass, Less veya çalışma zamanında JavaScript ile `<style>` enjekte eden *Runtime CSS-in-JS* kütüphanelerine mecburduk. Ders 3'te gördüğümüz **RSC (React Server Components)** ve sıkı **INP** bütçeleriyle birlikte Runtime CSS-in-JS artık mirasa (legacy) dönüştü; çünkü her render'da JS ile stil üretmek Ana İş Parçacığını gereksiz yere yorar.

| Yaklaşım (2027) | Çalışma Zamanı JS Maliyeti | RSC / SSR Uyumu | Özgüllük (Specificity) Kontrolü | İdeal Kullanım |
| :--- | :--- | :--- | :--- | :--- |
| **Utility-First (Tailwind CSS v4)** | 0 KB (Derleme zamanı) | Mükemmel | Çok Yüksek (CSS `@layer`) | Hızlı ürün ekipleri, Design Token odaklı uygulamalar |
| **CSS Modules + Modern CSS** | 0 KB (Derleme zamanı) | Mükemmel | Mükemmel (Yerel kapsam + `@layer`) | Framework bağımsız tasarım sistemleri, kütüphaneler |
| **Zero-Runtime CSS-in-JS (Vanilla Extract / Panda)** | 0 KB (Statik CSS üretir) | Mükemmel | Yüksek (Tip güvenli token'lar) | Büyük TypeScript monorepo'ları |
| **Runtime CSS-in-JS (Eski Styled-Components/Emotion)** | Yüksek (Stil enjeksiyonu) | Zayıf (RSC ile uyumsuz) | Orta | Sadece mevcut eski projelerin bakımı |

Üstelik modern tarayıcıların yerel CSS motoru 2027'de harikalar yaratıyor: **`@layer`** ile stil çakışmalarını (`!important` savaşlarını) tarihe gömüyor, **`@container`** sorguları ile bileşeni pencere genişliğine değil kendi kapsayıcısına göre uyarlıyor ve **`oklch()`** renk uzayında insan gözüne tutarlı algısal parlaklık elde ediyoruz:

```css
@layer tokens, base, components;

@layer tokens {
  :root {
    --color-surface: oklch(99% 0.004 260);
    --color-ink: oklch(22% 0.02 260);
    --color-action-primary: oklch(54% 0.22 262);
  }
}

@layer components {
  .product-card-wrapper {
    container-type: inline-size;
  }

  /* Pencereye değil, kartın kendi genişliğine göre düzen değişir! */
  @container (min-width: 420px) {
    .product-card {
      display: grid;
      grid-template-columns: 160px 1fr;
      gap: 1rem;
    }
  }
}
```

> **Mühendis Notu:** `@layer` kullanırken katmanların sırasını dosyanın en başında tek satırda (`@layer reset, tokens, base, components, utilities;`) bildirin. Bir katmanda tanımlanan kural, seçici karmaşıklığı ne olursa olsun sonraki katmandaki kuralı asla ezemez. `!important` ihtiyacınız neredeyse sıfıra iner.

## Backend'de Erişilebilir Tasarım Sistemi: Spring Boot ile White-Label Token ve WCAG Kontrast Doğrulaması

B2B SaaS ve çok kiracılı (multi-tenant) platformlarda müşteriler kendi marka renklerini seçmek ister. Müşteri sarı arka plan üzerine beyaz yazı rengi seçip *"kaydet"* dediğinde bunu veritabanına yazmadan önce **Spring Boot** tarafında WCAG 2.2 kontrast oranını hesaplayıp reddedebilir, geçerli temayı ise uzun ömürlü önbellekle doğrudan CSS değişkenleri olarak sunabiliriz:

```java
package com.bible.designsystem;

import org.springframework.http.CacheControl;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;

import java.time.Duration;

@RestController
@RequestMapping("/api/v1/tenants/{tenantId}/theme")
public class TenantThemeController {

    private final ThemeRepository themeRepository;

    public TenantThemeController(ThemeRepository themeRepository) {
        this.themeRepository = themeRepository;
    }

    public record ThemeTokensRequest(String primaryBgHex, String primaryInkHex, String surfaceHex) {}

    @PutMapping
    public ResponseEntity<Void> saveTheme(
            @PathVariable String tenantId,
            @RequestBody ThemeTokensRequest req) {

        double contrast = WcagContrastChecker.contrastRatio(req.primaryBgHex(), req.primaryInkHex());
        if (contrast < 4.5) {
            throw new ResponseStatusException(
                    HttpStatus.UNPROCESSABLE_ENTITY,
                    String.format("WCAG 2.2 AA ihlali: Kontrast oranı %.2f:1 (minimum 4.5:1 olmalı)", contrast)
            );
        }

        themeRepository.save(tenantId, req);
        return ResponseEntity.noContent().build();
    }

    @GetMapping(value = "/tokens.css", produces = "text/css; charset=UTF-8")
    public ResponseEntity<String> getThemeCss(@PathVariable String tenantId) {
        ThemeTokensRequest theme = themeRepository.findOrDefault(tenantId);
        String css = """
                :root {
                  --color-action-primary: %s;
                  --color-action-ink: %s;
                  --color-surface: %s;
                }
                """.formatted(theme.primaryBgHex(), theme.primaryInkHex(), theme.surfaceHex());

        return ResponseEntity.ok()
                .cacheControl(CacheControl.maxAge(Duration.ofHours(1)).cachePublic())
                .body(css);
    }

    // WCAG 2.2 Göreli Parlaklık (Relative Luminance) ve Kontrast Hesaplayıcı
    static final class WcagContrastChecker {
        static double contrastRatio(String hex1, String hex2) {
            double l1 = relativeLuminance(hex1);
            double l2 = relativeLuminance(hex2);
            double lighter = Math.max(l1, l2);
            double darker = Math.min(l1, l2);
            return (lighter + 0.05) / (darker + 0.05);
        }

        private static double relativeLuminance(String hex) {
            String clean = hex.replace("#", "");
            double r = linearize(Integer.parseInt(clean.substring(0, 2), 16) / 255.0);
            double g = linearize(Integer.parseInt(clean.substring(2, 4), 16) / 255.0);
            double b = linearize(Integer.parseInt(clean.substring(4, 6), 16) / 255.0);
            return 0.2126 * r + 0.7152 * g + 0.0722 * b;
        }

        private static double linearize(double c) {
            return (c <= 0.03928) ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
        }
    }
}
```

Bakın ne başardık: Erişilebilirlik sadece frontend geliştiricinin insafına bırakılmadı; backend domain kuralı haline geldi! Hiçbir kiracı, kontrast oranı 4.5:1'in altında kalan okunaksız bir butonu üretim ortamına sokamaz.

## Sık Yapılan Hatalar ve Tuzaklar

- **Tasarım Sistemini "Gereğinden Erken" Aşırı Soyutlamak:** Üç sayfalı bir MVP için 80 bileşenli, kendi NPM paketli dev bir tasarım sistemi kurmaya kalkmak ekibi aylarca kilitler. Önce temel token'ları ve 6–8 çekirdek bileşeni (Button, Input, Modal, Card, Table) sağlam kurun; sistemi gerçek ihtiyaçla büyütün.
- **Tıklanabilir `<div>` ve `<span>` Kullanımı:** Klavye navigasyonunu (`Tab`, `Enter`, `Space`) ve ekran okuyucuları anında bozar. Eylem tetikleyen her şey `<button>`, başka URL'ye götüren her şey `<a href>` olmalıdır.
- **Hareket Hassasiyetini (`prefers-reduced-motion`) Yoksaymak:** Vestibüler rahatsızlığı olan kullanıcılar için agresif parallax ve kayan animasyonlar baş dönmesine yol açar. `@media (prefers-reduced-motion: reduce)` ile animasyonları nazikçe kapatın.
- **A11y Testlerini Sadece Manuel Yapmak:** İnsan gözü unutur. CI/CD hattınıza `axe-core` (Playwright ile) ekleyerek kontrast, eksik `alt` metni ve hatalı ARIA rollerini PR aşamasında otomatik yakalayın.

## Özet ve Altın Kurallar

- **Token'ları üç katmanda kurun:** `Primitive → Semantic → Component` ayrımı, karanlık mod ve çoklu marka desteğini zahmetsiz kılar.
- **Erişilebilirlik (WCAG 2.2 AA) opsiyonel değildir:** Semantik HTML, klavye erişimi, yeterli kontrast ve Headless UI primitifleriyle baştan inşa edin.
- **Zero-Runtime CSS + Yerel CSS Süper Güçleri:** 2027'de `@layer`, `@container` ve `oklch()` ile hem RSC uyumlu hem de ışık hızında stil mimarileri kurun.
- **Kaliteyi otomatikleştirin:** Kontrast kurallarını backend doğrulamasına, DOM erişilebilirlik denetimlerini ise CI/CD boru hattına bağlayın.

## Pratik Görev

Mevcut uygulamanızda (veya küçük bir demo sayfasında) aşağıdaki iki adımlı denetimi uygulayın:

1. **Faresiz 5 Dakika Testi:** Farenizi masadan kaldırın. Sadece `Tab`, `Shift+Tab`, `Enter`, `Space` ve `Esc` tuşlarıyla ana sayfanızdan bir ürünü/kaydı bulup formu doldurarak işlemi tamamlamaya çalışın. Takıldığınız veya odak halkasını (`:focus-visible`) göremediğiniz her noktayı not edip semantik HTML ile düzeltin.
2. Yukarıdaki `WcagContrastChecker` sınıfını Spring Boot projenize (veya birim testine) ekleyip kendi tasarım sisteminizdeki tüm "arka plan + metin" token çiftlerinin **≥ 4.5:1** kontrast oranını geçtiğini doğrulayan bir JUnit 5 testi yazın.

Bölümün son dersinde (Ders 5), bütün bu mimariyi taçlandıracağımız **Frontend Performans Mühendisliği: Bundle Optimizasyonu, Önbellekleme (Caching) ve Algılanan Hız** konusunu ele alacağız.

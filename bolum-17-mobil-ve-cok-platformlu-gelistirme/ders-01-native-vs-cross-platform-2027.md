# Bölüm 17 — Ders 1: Native (Swift/Kotlin) vs. Cross-Platform (Flutter, React Native, KMP) 2027 Analizi

Bir Black Friday akşamı düşünün. Trafik tavan yapmış, kahveler soğumuş, Grafana ekranları yılbaşı ağacı gibi parlıyor. Tam o sırada müşteri destekten bir mesaj düşüyor: *"iOS uygulamasında 1.000 TL üzeri sepette kargo bedava oluyor ama Android uygulamasında 49 TL kargo kesiliyor!"* İki ayrı native ekip, aynı iş kuralını iki farklı dilde (Swift ve Kotlin) yazmış; Android tarafındaki `>=` yerine `>` gözden kaçmış. Sonuç: binlerce iade talebi, öfkeli kullanıcılar ve hafta sonunu acil hotfix + mağaza onayı bekleyerek geçiren yorgun mühendisler.

Yıllardır mobil dünyasındaki o meşhur sorunun — *"Native mi yazalım, Cross-Platform mu?"* — arkasında tam olarak bu gerilim yatar. 2015'te "bir kez yaz, her yerde çalıştır" sloganı çoğu zaman "bir kez yaz, her yerde garip bug'lar ayıkla" anlamına geliyordu. Ancak **2027 yılındayız** ve oyunun kuralları kökten değişti. Artık elimizde hantal köprüler (bridge) ya da yapay hissettiren WebView'ler yok; yüksek performanslı grafik motorları, derleme zamanı optimizasyonları ve paylaşımlı çekirdek mimarileri var. Gelin kahvenizi alın, 2027'nin dört büyük oyuncusunu masaya yatıralım.

## 2027 Mobil Ekosistem Haritası: Dört Büyük Oyuncu

Bugün sıfırdan bir mobil ürün tasarlarken veya mevcut bir uygulamayı modernize ederken önünüzde dört ciddi seçenek duruyor:

1. **Pure Native (Swift 6 + SwiftUI / Kotlin 2.x + Jetpack Compose):** Apple ve Google'ın kendi ev sahipleri. Swift 6'nın sıkı eşzamanlılık (strict concurrency) garantileri ve Jetpack Compose'un olgunluğu sayesinde geliştirici deneyimi hiç olmadığı kadar iyi. Donanıma (AR, Bluetooth LE, kamera pipeline'ları, Apple Intelligence / Gemini Nano gibi cihaz içi yapay zekâ API'leri) sıfır gecikmeyle erişirsiniz. Bedeli nedir? İki ayrı kod tabanı, iki ayrı ekip ve senkronize edilmesi gereken iki ayrı iş mantığı.
2. **Flutter (Dart 3 + Impeller):** Flutter, kendi piksellerini kendisi çizen radikal yaklaşımını **Impeller** render motoruyla iyice parlattı. Eskiden iOS tarafında baş ağrıtan shader derleme takılmaları (jank) artık tarih oldu. Marka kimliği çok güçlü, her iki platformda piksel piksel aynı görünmesi istenen fintech, e-ticaret ve süper-uygulamalarda hâlâ müthiş bir hız kazandırıyor. Tek dezavantajı, Dart dilinin mobil dışındaki backend ekosisteminde yaygın olmaması.
3. **React Native (Yeni Mimari — Fabric, TurboModules, JSI, Bridgeless):** React Native, o meşhur asenkron JSON köprüsünü (bridge) tarihe gömdü. **JSI (JavaScript Interface)** ve **Fabric** ile artık native bileşenlerle doğrudan C++ katmanı üzerinden senkron konuşabiliyor. Eğer elinizde zaten güçlü bir TypeScript/React web ekibi varsa ve tasarım sisteminizi web ile mobil arasında yakın tutmak istiyorsanız, 2027'de React Native son derece olgun ve hızlı bir seçenek.
4. **Kotlin Multiplatform (KMP) & Compose Multiplatform (CMP):** 2025–2027 döneminin en sessiz ama en güçlü yükselişi. KMP size "ya hep ya hiç" dayatmaz. İsterseniz sadece iş mantığını, ağ katmanını ve yerel veritabanını Kotlin ile ortak yazıp arayüzü iOS'ta **SwiftUI**, Android'de **Jetpack Compose** ile saf native bırakırsınız. İsterseniz Compose Multiplatform ile arayüzü de paylaşırsınız. Özellikle backend'i Java/Kotlin (Spring Boot) olan kurumsal ekipler için öğrenme eğrisi neredeyse sıfırdır.

| Kriter | Native (Swift / Kotlin) | Flutter (Impeller) | React Native (New Arch) | KMP (+ Compose MP) |
| :--- | :--- | :--- | :--- | :--- |
| **Render Yaklaşımı** | Platform Native UI | Özel Grafik Motoru (Impeller) | Native Bileşenler (Fabric) | Native UI veya Skia/Compose |
| **Performans (120Hz)** | Mükemmel (Referans) | Çok Yüksek | Yüksek | Mükemmel (Native UI ile) |
| **Kod Paylaşımı** | %0 (Sadece konsept) | %85 – %95 | %75 – %90 | %50 – %85 (Esnek) |
| **Ekip & İşe Alım** | 2 ayrı uzman ekip (Yüksek maliyet) | Tek ekip (Dart öğrenimi kolay) | Mevcut Web/TS ekibiyle sinerji | Android + JVM/Java ekipleriyle sinerji |
| **En İdeal Senaryo** | Ağır donanım, AR, oyun, OS-öncelikli | Hızlı MVP, özel marka tasarımı | Web-mobil ortak ürün ekipleri | Kurumsal uygulamalar, paylaşımlı domain |

> **Mühendis Notu:** "En hızlı framework hangisi?" sorusu 2027'de yanlış sorudur. Çoğu iş uygulamasında kullanıcı, 60/120 FPS sınırında Impeller ile SwiftUI arasındaki 1 milisaniyelik farkı değil, kötü tasarlanmış bir API çağrısının yarattığı 800 milisaniyelik boş ekranı hisseder. Seçimi mikro-benchmark'lara göre değil, **ekibinizin DNA'sına ve ürünün donanım bağımlılığına** göre yapın.

## Kod Paylaşım Spektrumu: Neyi Paylaşmalı, Neyi Native Bırakmalı?

Tecrübeli mimarların 2027'de uzlaştığı bir gerçek var: **İş mantığını iki kez yazmak israftır; ancak platformun ruhunu zorla tek tipleştirmek de UX cinayetidir.** Bir iOS kullanıcısı ekranın sol kenarından kaydırarak geri gelmeyi, iOS tarzı haptik titreşimi ve yerel paylaşım menüsünü bekler; Android kullanıcısı ise kendi sistem geri hareketini ve Material tasarım reflekslerini.

Dört yaklaşımın katman bazlı paylaşım haritasına bakalım:

```text
Katman             | Pure Native   | KMP (Native UI) | React Native  | Flutter / CMP
-------------------+---------------+-----------------+---------------+--------------
UI / Navigasyon    | SwiftUI / JC  | SwiftUI / JC    | Shared (TSX)  | Shared (Dart/Kt)
Presentation/State | Ayrı          | Paylaşımlı (Kt) | Shared (TS)   | Shared
Domain / İş Kuralı | Ayrı (Risk!)  | Paylaşımlı (Kt) | Shared (TS)   | Shared
Ağ / Offline DB    | Ayrı          | Paylaşımlı (Kt) | Shared / Mod  | Shared
-------------------+---------------+-----------------+---------------+--------------
Backend BFF        | ========= Spring Boot 3.4+/4.0 (Java 25, HTTP/3) =========
```

Bu diyagramda dikkat çeken en kritik satır **Domain / İş Kuralı** satırıdır. Fiyat hesaplama, doğrulama kuralları, çevrimdışı kuyruk yönetimi (Ders 2'de derinlemesine inceleyeceğiz) ve kimlik doğrulama akışları platformdan bağımsızdır. KMP'nin özellikle bankacılık, sigorta ve sağlık gibi büyük sistemlerde parlamasının nedeni budur: Kritik iş kurallarını tek bir tip-güvenli (type-safe) Kotlin çekirdeğinde toplarsınız, üstüne her platformun kendi yerel arayüzünü giydirirsiniz.

> **Altın Kural:** UI'ı paylaşmak size *hız* kazandırır; iş mantığını paylaşmak size *tutarlılık* kazandırır. Eğer projeniz uzun ömürlü bir kurumsal ürünse, önce iş mantığının tekilleştirilmesini (ya KMP gibi paylaşımlı çekirdekle ya da sunucu güdümlü BFF ile) garanti altına alın.

## Backend Tarafından Bakış: Çok Platformlu İstemciler İçin Spring Boot BFF

Birçok ekip mobil teknoloji seçimini yalnızca mobil geliştiricilerin odasında yapılan bir toplantı sanır. Oysa seçtiğiniz mimari, backend'inizi doğrudan etkiler. Örneğin:
- **React Native** veya **Server-Driven UI** yaklaşımlarında küçük arayüz değişiklikleri OTA (Over-the-Air) ile anında dağıtılabilirken, **Pure Native** ve **Flutter** (store kuralları gereği) mağaza inceleme kuyruğuna tabidir.
- Farklı platform sürümleri aynı anda sahada yaşar. Kullanıcıların %20'si hâlâ 8 ay önceki sürümü kullanıyor olabilir.
- iOS, Android, Flutter veya KMP istemcilerinin desteklediği medya formatları, derin bağlantı şemaları ve zorunlu güncelleme politikaları farklılaşabilir.

Bu yüzden 2027'de modern bir **Spring Boot 3.4+/4.0 (Java 25 LTS)** backend'i, mobil istemcileri kör birer HTTP çağırıcısı olarak görmez; istemcinin platformunu ve yeteneklerini tanıyan ince bir **Mobile BFF (Backend-for-Frontend)** katmanı sunar. Gelin bunu Java'nın **Sealed Interfaces**, **Records** ve **Pattern Matching** gücüyle nasıl temizce modelleyeceğimize bakalım:

```java
package com.bible.mobile.bff;

import java.util.Set;

// 1. İstemci platformlarını tip-güvenli (exhaustive) şekilde modelliyoruz
public sealed interface ClientPlatform permits
        ClientPlatform.NativeIos,
        ClientPlatform.NativeAndroid,
        ClientPlatform.Flutter,
        ClientPlatform.ReactNative,
        ClientPlatform.Kmp {

    String appVersion();

    record NativeIos(String appVersion, String iosVersion) implements ClientPlatform {}
    record NativeAndroid(String appVersion, int apiLevel) implements ClientPlatform {}
    record Flutter(String appVersion, boolean impellerEnabled) implements ClientPlatform {}
    record ReactNative(String appVersion, String otaBundleId) implements ClientPlatform {}
    record Kmp(String appVersion, String hostOs) implements ClientPlatform {}
}

// 2. İstemciye döneceğimiz açılış (bootstrap) yapılandırması
public record MobileBootstrapResponse(
        boolean forceUpdateRequired,
        String recommendedImageFormat,
        boolean otaEligible,
        Set<String> enabledFeatures
) {}
```

Şimdi bu modeli kullanarak her platformun gerçekliğine göre akıllı karar veren Spring Boot servisimizi ve REST uç noktamızı yazalım. **Virtual Threads** açık bir Spring Boot 3.4+/4.0 uygulamasında bu endpoint, yüksek eşzamanlılık altında bile milisaniyeler içinde yanıt döner:

```java
package com.bible.mobile.bff;

import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.*;
import java.util.Set;

@Service
public class MobileBootstrapService {

    public MobileBootstrapResponse resolveConfig(ClientPlatform platform) {
        return switch (platform) {
            case ClientPlatform.NativeIos(var ver, var iosVer) -> new MobileBootstrapResponse(
                    isBelowMinVersion(ver, "4.2.0"),
                    "HEIC",
                    false,
                    Set.of("PASSKEYS", "APPLE_PAY", "LIVE_ACTIVITIES")
            );
            case ClientPlatform.NativeAndroid(var ver, var api) -> new MobileBootstrapResponse(
                    isBelowMinVersion(ver, "4.2.0"),
                    "AVIF",
                    false,
                    api >= 34 ? Set.of("PASSKEYS", "PREDICTIVE_BACK") : Set.of("BIOMETRIC_LEGACY")
            );
            case ClientPlatform.Flutter(var ver, var impeller) -> new MobileBootstrapResponse(
                    isBelowMinVersion(ver, "4.1.0"),
                    "WEBP",
                    false,
                    impeller ? Set.of("RICH_ANIMATIONS", "PASSKEYS") : Set.of("REDUCED_MOTION", "PASSKEYS")
            );
            case ClientPlatform.ReactNative(var ver, var bundleId) -> new MobileBootstrapResponse(
                    isBelowMinVersion(ver, "4.0.0"),
                    "WEBP",
                    bundleId != null && !bundleId.isBlank(),
                    Set.of("OTA_HOTFIX", "PASSKEYS")
            );
            case ClientPlatform.Kmp(var ver, var hostOs) -> new MobileBootstrapResponse(
                    isBelowMinVersion(ver, "4.2.0"),
                    "ios".equalsIgnoreCase(hostOs) ? "HEIC" : "AVIF",
                    false,
                    Set.of("SHARED_OFFLINE_SYNC", "PASSKEYS")
            );
        };
    }

    private boolean isBelowMinVersion(String current, String minimum) {
        // SemVer karşılaştırması (üretimde Semver4j vb. kütüphane kullanın)
        return current.compareTo(minimum) < 0;
    }
}

@RestController
@RequestMapping("/api/v1/mobile")
public class MobileBootstrapController {

    private final MobileBootstrapService bootstrapService;

    public MobileBootstrapController(MobileBootstrapService bootstrapService) {
        this.bootstrapService = bootstrapService;
    }

    @GetMapping("/bootstrap")
    public MobileBootstrapResponse bootstrap(
            @RequestHeader("X-Client-Platform") String platformHeader,
            @RequestHeader("X-App-Version") String appVersion,
            @RequestHeader(value = "X-Client-Meta", required = false, defaultValue = "") String meta) {

        ClientPlatform platform = switch (platformHeader.toLowerCase()) {
            case "ios" -> new ClientPlatform.NativeIos(appVersion, meta);
            case "android" -> new ClientPlatform.NativeAndroid(appVersion, parseIntOrDefault(meta, 34));
            case "flutter" -> new ClientPlatform.Flutter(appVersion, Boolean.parseBoolean(meta));
            case "react-native" -> new ClientPlatform.ReactNative(appVersion, meta);
            case "kmp" -> new ClientPlatform.Kmp(appVersion, meta);
            default -> throw new IllegalArgumentException("Desteklenmeyen mobil platform: " + platformHeader);
        };

        return bootstrapService.resolveConfig(platform);
    }

    private int parseIntOrDefault(String value, int fallback) {
        try {
            return Integer.parseInt(value);
        } catch (NumberFormatException ex) {
            return fallback;
        }
    }
}
```

Gördüğünüz gibi `sealed interface` kullandığımız için yarın ekibe yeni bir hedef platform (örneğin `VisionOs` veya `HarmonyOs`) eklendiğinde Java derleyicisi `switch` ifadesinde eksik dal olduğunu anında yüzümüze vurur. Çalışma zamanı sürprizi yok, sessiz `default` tuzakları yok.

## Sık Yapılan Hatalar ve Tuzaklar

- **Hype-Driven Architecture:** Konferansta harika görünen bir framework'ü, elinizdeki 8 kişilik kıdemli React veya Kotlin ekibini hiçe sayarak seçmek. Teknoloji seçimi bir güzellik yarışması değil, ekip verimliliği ve bakım maliyeti optimizasyonudur.
- **"%100 Kod Paylaşımı" Takıntısı:** Cross-platform bir projede son %5'lik donanım/UI detayını (örneğin biyometrik kilit, kamera veya harita) zorla ortak yazmaya çalışmak, genellikle toplam sürenin %40'ını yer. Gerektiğinde native modül yazmaktan çekinmeyin.
- **İş Mantığını İstemciye Gömmek:** İndirim hesabı, yetki kontrolü veya abonelik kuralları mobilde kopyalandığı an, mağaza onay gecikmeleri yüzünden eski sürümlerle tutarsızlık başlar. Kritik iş kurallarının tek gerçek kaynağı (Single Source of Truth) her zaman backend'iniz olmalıdır.
- **Eski Sürüm Kuyruğunu Unutmak:** Web'de `F5` ile herkes yeni sürüme geçer; mobilde ise kullanıcılar 6 ay güncelleme yapmayabilir. Backend API'leriniz geriye dönük uyumlu (backward-compatible) ve `forceUpdateRequired` gibi acil fren mekanizmalarına sahip olmalıdır.

## Özet ve Altın Kurallar

- **Tek kazanan yoktur:** 2027'de Pure Native, Flutter, React Native ve KMP'nin her biri farklı ekip ve ürün profilleri için üretimde kanıtlanmış, olgun seçeneklerdir.
- **Ekip DNA'sına göre seçin:** Web/TypeScript ekibi için React Native, marka-odaklı tek arayüz ve hızlı teslimat için Flutter, JVM/Spring ağırlıklı kurumsal yapılar ve paylaşımlı domain mantığı için KMP, ağır donanım ve işletim sistemi öncelikli ürünler için Pure Native öne çıkar.
- **Backend'i mobil-farkında (Mobile-Aware) tasarlayın:** Spring Boot BFF katmanında platform yeteneklerini, görsel formatlarını (AVIF/HEIC/WebP) ve minimum sürüm politikalarını açıkça yönetin.
- **İş kurallarını asla çoğaltmayın:** Ya sunucuda tutun ya da tek bir paylaşımlı çekirdekte toplayın; aksi halde bir Black Friday akşamı iki platformun farklı fiyat hesapladığını görürsünüz.

## Pratik Görev

Çalıştığınız (veya hayalinizdeki) bir ürün için — örneğin bir **tele-sağlık / randevu uygulaması** veya **kurumsal saha satış uygulaması** — yukarıdaki dört mimariden birini seçin ve 5 maddelik bir **ADR (Architecture Decision Record)** yazın. Ardından dersteki `MobileBootstrapController` örneğini genişletin:

1. `ClientPlatform` sealed arayüzüne `WebPwa(String appVersion, boolean serviceWorkerActive)` kaydını ekleyin.
2. `X-Client-Platform` başlığına göre gelen istekleri **Micrometer** (`MeterRegistry`) ile platform ve sürüm bazında sayaçlara (`mobile.bootstrap.requests`) kaydedin; böylece sahada hangi platformun hangi sürümde olduğunu gerçek zamanlı görebilin.
3. Spring Boot `@WebMvcTest` ile her platformun doğru `recommendedImageFormat` ve `forceUpdateRequired` değerini döndürdüğünü doğrulayan birim testlerini yazın.

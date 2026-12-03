# Bölüm 2 — Ders 2: Büyük O (Big-O) Notasyonu: Gerçek Hayatta Performans Okuma

Kasım indirimlerinin ilk dakikasında alarm ekranı kıpkırmızı yanar. QA ortamında 500 ürünle 12 milisaniyede yanıt veren Spring Boot kampanya servisi, canlıda 50.000 ürün geldiği anda 18 saniyede zaman aşımına düşer. Kubernetes autoscaler panikle 40 yeni pod ayağa kaldırır, bulut FinOps bütçesi bir gecede erir. Kodu açtığında karşında masum görünümlü tek bir satır durur: bir `for` döngüsünün içine gizlenmiş `eligibleProducts.contains(item.sku())`.

İşte **Büyük O (Big-O)** notasyonu, mülakatlarda tahtaya çizip sonra unutacağın akademik bir sembol değildir. Büyük O, yazdığın kodun yarın kullanıcı sayısı 100 katına çıktığında **ayakta mı kalacağını yoksa sessizce infilak mı edeceğini** önceden söyleyen röntgen cihazıdır.

## Büyük O Nedir, Ne Değildir?

Büyük O, bir algoritmanın kaç milisaniyede çalışacağını söylemez; girdi boyutu (`N`) büyüdükçe **işlem veya bellek ihtiyacının nasıl büyüdüğünü** (büyüme hızını) gösterir.

Ders 1'de gördüğümüz gibi, aynı `O(N)` karmaşıklığına sahip iki kod parçası bellek yerleşimi ve CPU cache yerelliği yüzünden 12 kat farklı hızda çalışabilir. Büyük O bu sabit çarpanları (`2N`, `10N + 50`) ve donanım detaylarını bilerek göz ardı eder. Çünkü `N = 100.000` olduğunda, `10N` ile `N²` arasındaki farkı hiçbir süper bilgisayar kapatamaz.

```text
İşlem Sayısı
  ^
  |  O(N²)  /
  |        /
  |       /          O(N log N)
  |      /         . '
  |     /      . '      O(N)
  |    /   . '       _ - '
  |   / . '     _ - '
  |  /.'   _ - '            O(log N)
  | /._ - '  _ _ _ _ _ _ _ _ _ _ _ _
  +-----------------------------------> Girdi Boyutu (N)
```

Gerçek hayatta karşına en sık çıkacak karmaşıklık sınıflarını ve modern Java / Spring Boot dünyasındaki karşılıklarını şu tabloda netleştirelim:

| Notasyon | Adı | `N = 100` | `N = 100.000` | Java & Spring Boot Örneği |
| :--- | :--- | :--- | :--- | :--- |
| **`O(1)`** | Sabit | 1 | 1 | `HashMap.get()`, dizi indeksi `arr[i]` |
| **`O(log N)`** | Logaritmik | ~7 | ~17 | `Arrays.binarySearch()`, PostgreSQL B-Tree indeks araması |
| **`O(N)`** | Doğrusal | 100 | 100.000 | Tek geçişli `for` döngüsü, `Stream.filter()` |
| **`O(N log N)`** | Doğrusal-Log | ~664 | ~1,6 milyon | `List.sort()` (TimSort), verimli sıralama |
| **`O(N²)`** | Karesel | 10.000 | **10 milyar!** | İç içe döngü, döngü içinde `List.contains()` |
| **`O(2^N)`** | Üstel | Evrenin yaşı | İmkânsız | Önbelleksiz (naive) özyinelemeli kombinasyonlar |

> **Altın Kural:** `N = 100` iken `O(N²)` ile `O(N)` arasındaki farkı insan gözü fark etmez. Ama `N = 100.000` olduğunda `O(N)` milisaniyeler içinde biterken `O(N²)` servisi kilitler. Kod yazarken her zaman "Bu liste yarın 100 kat büyürse ne olur?" diye sor.

## Kodda Gizlenen Karmaşıklık: O(N²)'den O(N)'e Geçiş

Gerçek projelerde `O(N²)` nadiren iki açık `for` döngüsüyle gelir; çoğunlukla masum bir Stream veya koleksiyon metodunun arkasına saklanır. Aşağıdaki Java 25 & Spring Boot servisine bak:

```java
package com.bible.campaign;

import java.util.List;
import java.util.Set;
import java.util.stream.Collectors;
import org.springframework.stereotype.Service;

@Service
public class DiscountEligibilityService {

    public record OrderItem(String sku, long priceInCents) {}

    // KÖTÜ: O(N * M) — İki liste büyüdükçe O(N²) gibi patlar!
    // Her ürün için discountedSkus listesi baştan sona taranır.
    public List<OrderItem> findDiscountedSlow(
            List<OrderItem> cartItems, List<String> discountedSkus) {
        return cartItems.stream()
                .filter(item -> discountedSkus.contains(item.sku())) // Gizli O(M) döngüsü!
                .toList();
    }

    // İYİ: O(N + M) — Zaman-Bellek Takası (Time-Space Tradeoff)
    // Önce O(M) maliyetle HashSet kur, sonra her aramayı O(1) yap.
    public List<OrderItem> findDiscountedFast(
            List<OrderItem> cartItems, List<String> discountedSkus) {
        Set<String> discountIndex = Set.copyOf(discountedSkus); // O(M) kurulum, O(M) bellek
        return cartItems.stream()
                .filter(item -> discountIndex.contains(item.sku())) // O(1) arama!
                .toList();
    }
}
```

Burada klasik **Zaman–Bellek Takası (Time–Space Tradeoff)** yaptık: `Set.copyOf()` ile fazladan `O(M)` bellek harcadık ama çalışma süresini `O(N * M)`'den `O(N + M)`'e indirdik. 50.000 sepet kalemi ve 50.000 indirimli SKU varsa, 2,5 milyar karşılaştırma yerine sadece 100.000 işlem yaptık — yani **25.000 kat** daha az iş!

## Sistem Ölçeğinde Büyük O: Amortized Analiz ve N+1 Tuzağı

Büyük O sadece bellekteki döngüler için geçerli değildir; dağıtık sistemlerde ve veritabanlarında asıl felaket **I/O karmaşıklığında** yaşanır.

- **Amortized (Yayılmış) `O(1)`:** Bir `ArrayList`'e eleman eklemek (`add`) çoğu zaman `O(1)`'dir. Dizi dolduğunda kapasite %50 büyütülür ve eski elemanlar kopyalanır (`O(N)`). Ancak bu nadir yaşandığı için ortalama maliyet **amortized `O(1)`** kabul edilir. Yine de son boyutu biliyorsan başlangıç kapasitesi vermek gereksiz kopyalamaları sıfırlar.
- **Veritabanında N+1 Sorgu Felaketi:** Spring Data JPA / Hibernate ile 1.000 siparişi tek sorguda (`1`) çekip, ardından döngü içinde her siparişin müşteri bilgisini lazy-loading ile ayrı sorguda (`N`) çekersen, veritabanına `O(N)` adet ağ gidiş-dönüşü (round-trip) yaparsın. Ders 1'deki gecikme tablosunu hatırla: 1.000 adet 1 ms'lik ağ sorgusu = 1 tam saniye! Çözüm `JOIN FETCH`, `@EntityGraph` veya batch sorgu ile bunu `O(1)` sorgu sayısına indirmektir.

> **Mühendis Notu:** Büyük O'da iki farklı bağımsız girdi varsa ikisine de `N` deme! Örneğin `cartItems` boyutuna `N`, `discountedSkus` boyutuna `M` de. Böylece `O(N * M)` ile `O(N + M)` farkını doğru okursun; özellikle `M = 5` sabit bir listeyse `HashSet` kurmaya gerek olmadığını hemen görürsün.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Standart kütüphane metodlarını `O(1)` sanmak:** `ArrayList.contains()`, `ArrayList.remove(0)`, `LinkedList.get(i)` ve döngü içinde `String +=` (Java derleyicisi optimize edemezse her adımda yeni dizi kopyalar -> `O(N²)`) gizli performans tuzaklarıdır. Döngüde metin birleştiriyorsan `StringBuilder` kullan.
2. **Küçük `N` değerlerinde Büyük O'ya körü körüne tapmak:** `N = 10` elemanlı bir dizide doğrusal arama (`O(N)`), Ders 1'deki CPU cache yerelliği sayesinde hash hesaplamalı bir `HashSet` (`O(1)`) aramasından daha hızlı olabilir. Büyük O, `N` büyüdüğünde konuşur.
3. **Bellek Karmaşıklığını (Space Complexity) unutmak:** "Her şeyi `HashMap`'e atıp `O(1)` yapayım" derken 4 GB'lık PostgreSQL tablosunu JVM heap'ine yüklersen, servis hızlanmaz — Kubernetes tarafından `OOMKilled` ile öldürülür. Büyük veri setlerinde **sayfalama (pagination)** ve **akış (streaming)** şarttır.
4. **En kötü durumu (Worst-Case) görmezden gelmek:** Bir `HashMap` normalde `O(1)`'dir; ancak kötü yazılmış bir `hashCode()` metodu (örneğin hep sabit sayı döndüren) tüm anahtarları aynı kovaya yığar ve aramayı `O(N)`'e (Java 8+ ile ağaçlaşınca `O(log N)`'e) düşürür.

## Özet ve Altın Kurallar

- **Büyük O hızı değil, ölçeklenme davranışını ölçer:** Sabit çarpanları ve donanımı gizler; veri büyüdüğünde kodun ne zaman duvara çarpacağını gösterir.
- **Gizli döngülere dikkat et:** Stream zincirleri, `List.contains()`, `remove(0)` ve JPA lazy-loading çağrıları masum görünen `O(N²)` veya `O(N)` I/O tuzaklarıdır.
- **Zaman ve bellek arasında bilinçli takas yap:** `HashSet` / `HashMap` ile `O(N²)`'yi `O(N)`'e indirmek çoğu zaman altın hamledir; yeter ki heap sınırlarını ve pagination ihtiyacını unutma.
- **Büyük O + Donanım = Gerçek Performans:** Algoritmik karmaşıklığı doğru seç (Ders 2), sıcak yolda bellek dostu uygula (Ders 1) ve mutlaka OpenTelemetry / Micrometer ile ölç.

## Pratik Görev

Spring Boot (veya sade bir Java 25 uygulaması) içinde yukarıdaki `DiscountEligibilityService` örneğini hayata geçir:
1. `N = 100`, `N = 10.000` ve `N = 50.000` boyutlarında rastgele SKU listeleri üret.
2. Hem `findDiscountedSlow` (`List.contains`) hem de `findDiscountedFast` (`Set.copyOf`) metodlarını üç boyut için de ölç ve süreleri bir tabloya kaydet.
3. Ardından kendi çalıştığın (veya açık kaynaklı bir) projede `for` veya `.stream()` içindeki `.contains()`, `.indexOf()` veya veritabanı çağrılarını tara: Bakalım kaç tane gizli `O(N²)` veya N+1 tuzağı yakalayacaksın?

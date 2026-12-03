# Bölüm 2 — Ders 4: Algoritmik Düşünme: Arama, Sıralama ve Dinamik Programlama Sezgisi

2027'de bir junior geliştirici haklı olarak şunu sorabilir: *"Agentic Coding araçları zaten QuickSort'u yarım saniyede yazıyor; neden hâlâ arama, sıralama ve dinamik programlama sezgisi geliştiriyoruz?"*

Cevap basit: Yapay zekâ kodu çok hızlı yazar — **yanlış algoritmik yaklaşımla saniyeler içinde canlı sistemi kilitleyecek kodu da aynı hızla yazar.** Geçen çeyrekte bir e-ticaret ekibi, müşterinin sepetine en avantajlı kupon kombinasyonunu seçen bir servisi özyinelemeli (recursive) kaba kuvvetle (`O(2^N)`) canlıya aldı. 10 kuponda uçan servis, kampanya günü 40 kupon tanımlanınca `2^40` (1 trilyondan fazla!) olasılığı denemeye çalışıp tüm Kubernetes kümesini boğdu. Oysa aynı problem, 12 satırlık bir **Dinamik Programlama** tablosuyla **0,2 milisaniyede** çözülüyordu.

Algoritmik düşünme, formül ezberlemek değil; bir iş probleminin arkasındaki deseni (pattern) 10 saniyede tanıma sanatıdır.

## Arama: Sadece "Dizide Eleman Bulmak" Değil

Verin sırasızsa yapabileceğin tek şey baştan sona bakmaktır (**Doğrusal Arama — `O(N)`**). Ama verin sıralıysa **İkili Arama (Binary Search — `O(log N)`)** her adımda arama uzayını ikiye böler. Ders 2'deki tabloyu hatırla: 1 milyon kayıt içinde aradığın elemanı en fazla **20 karşılaştırmada** bulursun!

Kıdemli mühendislerin bildiği asıl sır ise şudur: Binary Search sadece sıralı bir dizide sayı aramak için değildir. **"Monoton" (tek yönlü değişen) her koşulda** çalışır. Buna **Cevap Üzerinde İkili Arama (Binary Search on Answer)** denir:
- *"10.000 işi 5 saniyelik SLA içinde bitirmek için minimum kaç worker gerekir?"*
- *"Hangi commit bu hatayı soktu?"* (`git bisect` tam olarak budur!)

```java
// Taşma (integer overflow) güvenli klasik Binary Search şablonu
public int findFirstMeetingCondition(int low, int high, java.util.function.IntPredicate isEnough) {
    int answer = high;
    while (low <= high) {
        int mid = low + (high - low) / 2; // (low + high) / 2 taşabilir!
        if (isEnough.test(mid)) {
            answer = mid;
            high = mid - 1; // Daha küçük bir değer de kurtarıyor mu?
        } else {
            low = mid + 1;
        }
    }
    return answer;
}
```

## Sıralama: Java'nın Kaputunun Altında Ne Var?

Gerçek hayatta sıfırdan Bubble Sort veya Merge Sort yazmazsın; Java standart kütüphanesi işini fazlasıyla yapar. Ama **neyi, ne zaman çağırdığını** bilmek kritik fark yaratır:

| Metod | Kullandığı Algoritma | Ortalama / En Kötü | Kararlı (Stable)? | Ne Zaman Parlar? |
| :--- | :--- | :--- | :--- | :--- |
| `Arrays.sort(int[])` | **Dual-Pivot Quicksort** | `O(N log N)` / `O(N²)`* | Hayır | Primitive diziler, yüksek CPU cache verimi |
| `List.sort()` / `Arrays.sort(T[])` | **TimSort** | `O(N log N)` / `O(N log N)` | **Evet** | Nesneler, kısmen sıralı gerçek hayat verisi (`O(N)`'e yaklaşır!) |

*\*Modern JDK'larda Dual-Pivot Quicksort, kötü senaryolarda HeapSort'a geçerek en kötü durumu da `O(N log N)`'de sabitler.*

Buradaki **Kararlılık (Stability)** kavramı Spring Boot API'lerinde altın değerindedir. Ürünleri önce fiyata, sonra kategoriye göre sıraladığını düşün. Kararlı bir sıralama (**TimSort**), aynı kategorideki ürünlerin önceki fiyat sırasını bozmaz. Üstelik gerçek dünyadaki veritabanı sonuçları zaten çoğunlukla *kısmen sıralıdır* (örneğin tarih veya ID'ye göre); TimSort bu hazır sıralı parçaları (*run*) fark eder ve neredeyse `O(N)` hızında işi bitirir.

> **Altın Kural:** Sıralama yapmadan önce kendine sor: *"Tüm listeyi gerçekten sıralamam gerekiyor mu?"* Sadece en büyük 5 elemanı arıyorsan Ders 3'te gördüğümüz `PriorityQueue` ile `O(N log K)` çözüm, tüm listeyi `O(N log N)` sıralamaktan çok daha ucuzdur.

## Dinamik Programlama Sezgisi: "Aynı Soruyu İki Kere Çözme!"

"Dinamik Programlama (DP)" ismi kulağa korkutucu gelir ama arkasındaki fikir şaşırtıcı derecede basittir: **Büyük bir problemi küçük alt problemlere bölüyorsan ve aynı alt problemi defalarca hesaplıyorsan, cevabını bir tabloya yaz ve bir daha hesaplama.**

Bunu bir çağrı ağacında netçe görelim:

```text
Kaba Kuvvet (Özyineleme - O(2^N)):          Dinamik Programlama (Tablo - O(N * K)):
          f(5)                               dp[0] -> dp[1] -> dp[2] -> ... -> dp[N]
         /    \                              Her alt problem SADECE BİR KEZ çözülür!
      f(4)    f(3)  <-- f(3) burada          Bitişik int[] dizisi -> L1 Cache dostu!
     /   \    /  \
  f(3)  f(2) f(2) f(1)  <-- f(3) ve f(2) tekrar!
```

İki temel yaklaşım vardır:
1. **Top-Down (Memoization):** Özyineleme ile büyükten küçüğe in, hesapladığın sonucu bir `Map` veya diziye kaydet.
2. **Bottom-Up (Tabulation):** Küçükten büyüğe doğru bir `int[]` / `long[]` tablosu doldur. Ders 1'den hatırlayacağın üzere, bitişik primitive dizi kullandığı için **hem `StackOverflowError` riski sıfırdır hem de CPU cache dostudur.**

Gerçek bir Spring Boot finans/kampanya servisinde bunu görelim: Müşterinin hedef hediye tutarını (örneğin 750 TL) eldeki sabit kupon değerleriyle (`50, 100, 200, 350`) **en az sayıda kupon kullanarak** tam olarak tamamlamak istiyoruz. Açgözlü (Greedy) yaklaşım "hep en büyüğü al" derdi (`350 + 350 + 50 = 3` kupon — şanslıysa tutar; ama hedef `400` ve kuponlar `350, 200, 50` olsaydı Greedy `350 + 50` yerine bazı senaryolarda çıkmaza girerdi, örn. `300, 200` ile `400` hedefi!). DP ise her zaman **kesin en iyi (optimal)** sonucu bulur:

```java
package com.bible.algorithms;

import java.util.Arrays;
import org.springframework.stereotype.Service;

@Service
public class VoucherOptimizerService {

    // Bottom-Up Dinamik Programlama: Zaman O(target * vouchers.length), Bellek O(target)
    public int minVouchersForAmount(int[] voucherValues, int targetAmount) {
        int impossible = targetAmount + 1;
        int[] dp = new int[targetAmount + 1];
        Arrays.fill(dp, impossible);
        dp[0] = 0; // 0 TL için 0 kupon gerekir

        for (int amount = 1; amount <= targetAmount; amount++) {
            for (int voucher : voucherValues) {
                if (voucher <= amount && dp[amount - voucher] + 1 < dp[amount]) {
                    dp[amount] = dp[amount - voucher] + 1;
                }
            }
        }
        return dp[targetAmount] > targetAmount ? -1 : dp[targetAmount];
    }
}
```

> **Mühendis Notu:** Bir problemde "en az maliyet", "en yüksek kâr", "kaç farklı yol" gibi ifadeler görüyorsan ve açgözlü (greedy) kararın sonraki adımları bozabildiğini fark ediyorsan, beyninde hemen **DP lambası** yanmalı. Ama problemde her yerel iyi karar global en iyiyi veriyorsa (örneğin en erken biten toplantıları seçmek), basit bir Greedy çözüm `O(N log N)` ile yeterlidir — DP'ye zorlama.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Sırasız listede Binary Search çağırmak:** `Collections.binarySearch()` listenin sıralı olduğunu kontrol etmez; sessizce anlamsız bir negatif indeks veya yanlış sonuç döner.
2. **`Comparator` içinde çıkarma işlemi yapmak:** `(a, b) -> a.amount() - b.amount()` yazmak klasik bir Java tuzağıdır; büyük negatif/pozitif sayılarda integer overflow üretir ve sıralamayı bozar. Her zaman `Comparator.comparingLong(Order::amount)` veya `Integer.compare(a, b)` kullan.
3. **Derin özyineleme (Recursion) ile `StackOverflowError` yemek:** Java'da Tail-Call Optimization (TCO) yoktur. `N = 50.000` derinliğinde Top-Down DP yazarsan JVM call stack'i taşar. Büyük girdilerde daima Bottom-Up döngüye geç.
4. **Durum uzayını (State Space) sınırlamamak:** Yukarıdaki örnekte `targetAmount` 10.000 TL değil de kuruş cinsinden 100.000.000 olursa `new int[100_000_001]` tek istekte ~400 MB RAM yer! DP tablosu kurmadan önce tablo boyutunun bellek bütçene sığdığını mutlaka hesapla.

## Özet ve Altın Kurallar

- **Binary Search'ü geniş düşün:** Sadece sıralı dizide eleman bulmak için değil, monoton olan her optimizasyon probleminde ("en az kaç kaynak?") `O(log N)` çözüm aracıdır.
- **Standart sıralamayı tanı:** Primitive'lerde Dual-Pivot Quicksort, nesnelerde kararlı ve kısmen sıralı veride süper hızlı **TimSort** çalışır.
- **DP = Alt problem + Hafıza:** Tekrarlanan hesaplamaları bitişik bir `dp[]` tablosuna taşıyarak üstel (`O(2^N)`) kâbusları polinom (`O(N * K)`) çözümlere indir.
- **AI çağında desen tanıma fark yaratır:** Kod üretimi ucuzladı; asıl mühendislik değeri, hangi problemin Greedy, hangisinin Binary Search, hangisinin DP istediğini baştan doğru teşhis etmektir.

## Pratik Görev

İki parçalı küçük bir egzersiz yap:
1. Yukarıdaki `VoucherOptimizerService.minVouchersForAmount` metodunu geliştir: Sadece minimum kupon *sayısını* değil, **hangi kuponların seçildiğini** (`List<Integer>`) de döndür (İpucu: `int[] lastUsedVoucher = new int[targetAmount + 1]` dizisi tutup sondan başa geri iz sür).
2. `findFirstMeetingCondition` şablonunu kullanarak bir **Kapasite Planlama** metodu yaz: Elinde `int[] jobDurationsMs` (iş süreleri) ve bir `maxBatchCount` (aynı anda çalışan worker sayısı) var. İşleri sırasını bozmadan ardışık gruplara böldüğünde, tüm işlerin bitmesi için gereken **en düşük maksimum süre** nedir? JUnit 5 ile 3 farklı senaryoda test et.

# Bölüm 2 — Ders 1: Bellek, CPU, Cache ve Neden 'Hızlı Kod' Donanımı Tanır?

Pazartesi sabahı kahveni yudumlarken alarm çalar: İki farklı ekibin yazdığı iki Java mikroservisi, birebir aynı 1 milyon sipariş kaydının toplam tutarını hesaplıyor. İkisi de teoride aynı karmaşıklığa sahip (`O(N)`), ikisi de Java 25 LTS üzerinde koşuyor, ikisi de aynı Kubernetes node'unda. Ama biri işi **4 milisaniyede** bitirirken diğeri **48 milisaniye** harcıyor, üstelik bulut FinOps faturasını üçe katlıyor.

"Aynı algoritma nasıl 12 kat yavaş çalışır?" diye sorduğunda cevap matematik kitaplarında değil, silikonun fiziksel gerçekliğinde saklıdır. Çoğu yazılımcı kodu soyut bir kara kutuda çalışıyor sanır. Oysa yazdığın her `new`, her `ArrayList`, her `LinkedList` ve her `record`, işlemcinin (CPU) içindeki milimetrik devrelerde fiziksel bir yolculuğa çıkar. Hızlı kod, sadece zeki algoritma yazan değil, **donanımın nasıl nefes aldığını bilen** koddur.

## Bellek Hiyerarşisi: CPU Neden Sürekli Bekliyor?

Modern bir işlemci saniyede milyarlarca komut işleyebilir; bir saat döngüsü (clock cycle) yaklaşık 0,3 nanosaniyedir. Fakat işlemcinin en büyük dramı şudur: **Veriyi işlemekten çok, verinin RAM'den gelmesini bekleyerek ömrünü tüketir.** Bilgisayar mimarisinde buna *Memory Wall* (Bellek Duvarı) denir.

Bunu bir şefin mutfağı gibi düşün:
- **CPU Register & L1 Cache:** Şefin elindeki bıçak ve önündeki kesme tahtası. Uzanması anlık.
- **L2 / L3 Cache:** Hemen arkasındaki tezgâh ve mutfak dolabı. Bir adım atması yeterli.
- **Ana Bellek (RAM):** Sokağın karşısındaki süpermarket. Gidip gelmek ciddi vakit alır.
- **NVMe SSD ve Ağ (Network):** Başka bir şehirdeki toptancı. Şef o sırada mutfakta boş boş tavanı izler.

Rakamlar arasındaki uçurumu "1 CPU döngüsü = 1 saniye" ölçeğine çevirdiğimizde tablo çarpıcı biçimde netleşir:

| Bellek Katmanı | Gerçek Gecikme | İnsan Ölçeği (1 döngü ≈ 1 sn) | Boyut (Tipik Sunucu) |
| :--- | :--- | :--- | :--- |
| **L1 Cache** | ~0,5 – 1 ns | ~3 saniye (masadan kalem almak) | 32 – 64 KB (çekirdek başı) |
| **L2 Cache** | ~3 – 5 ns | ~15 saniye (odadaki rafa yürümek) | 256 KB – 1 MB (çekirdek başı) |
| **L3 Cache** | ~12 – 20 ns | ~1 dakika (mutfaktan su almak) | 16 – 64 MB (paylaşımlı) |
| **Ana Bellek (RAM)** | ~80 – 100 ns | ~5 dakika (markete gidip gelmek) | 16 – 512 GB |
| **NVMe SSD Okuma** | ~20 – 100 µs | ~1 – 4 gün (şehirlerarası kargo) | 1 – 16 TB |
| **Ağ (Aynı Bölge RTT)** | ~500 µs – 2 ms | ~2 hafta – 2 ay | Sınırsız |

CPU, aradığı veriyi L1'de bulursa buna **Cache Hit** denir ve parti devam eder. Bulamazsa L2'ye, L3'e, en sonunda RAM'e düşer (**Cache Miss**). Tek bir RAM erişimi boyunca işlemci yüzlerce komut işleyebilecek fırsatı çöpe atar.

> **Altın Kural:** Modern sistemlerde performans darboğazı çoğunlukla "CPU ne kadar hesap yapıyor?" değil, "CPU veriyi beklerken ne kadar boş duruyor?" sorusudur.

## Cache Line, Mekânsal Yerellik ve Pointer Chasing

İşlemci RAM'den hiçbir zaman tek bir `byte` veya tek bir `int` çekmez. Veriyi **Cache Line** adı verilen, günümüz x86_64 ve ARM sunucularında genellikle **64 byte** boyutundaki bloklar hâlinde getirir.

Sen bir dizinin `arr[0]` elemanını okuduğunda, donanım "Bunu okuyan adam büyük ihtimalle birazdan `arr[1]`, `arr[2]` ve `arr[3]`'ü de okuyacaktır" der. Buna **Mekânsal Yerellik (Spatial Locality)** denir. Hatta işlemcinin içindeki **Hardware Prefetcher**, doğrusal ilerlediğini fark ederse sen daha istemeden sonraki 64 byte'lık blokları L1 cache'e önceden taşır.

Peki Java'da veriyi bellekte nasıl dizdiğimiz neden hayati önem taşır? Aşağıdaki bellek yerleşimine bak:

```text
1) BİTİŞİK BELLEK (long[] veya sıkışık veri — Cache Dostu)
RAM: [ 100 | 250 | 400 | 150 | 320 | 500 | 120 | 90 ]
     |<-------------- Tek 64-byte Cache Line ------------->|
     CPU tek seferde 8 adet long'u L1'e çeker -> Neredeyse %100 Cache Hit!

2) DAĞINIK BELLEK (LinkedList<Long> — Pointer Chasing Kabusu)
RAM: [Node A] ---> (heap'te bambaşka adres) ---> [Long(100)]
        |
        v (başka bir bellek sayfası)
     [Node B] ---> (yine başka adres) ----------> [Long(250)]
     Her adımda yeni adres, yeni Cache Miss, Prefetcher kör kalır!
```

İşte başlangıçtaki 12 katlık farkın sırrı budur: **Pointer Chasing** (İşaretçi Kovalama). `LinkedList<Long>` kullandığında her düğüm ayrı bir heap nesnesidir, içindeki `Long` da kutulanmış (boxed) ayrı bir heap nesnesidir. CPU her elemanda belleğin rastgele bir köşesine zıplar. 2027 itibarıyla Java ekosisteminde Project Valhalla'nın getirdiği Value Class yaklaşımları ve Generational ZGC gibi modern çöp toplayıcılar bellek yönetimini çok ileri taşıdı; ancak veri yapını bitişik (contiguous) kurmadığın sürece donanım mucize yaratamaz.

## Modern Java ve Spring Boot'ta Donanım Dostu Kod Yazmak

Gerçek bir Spring Boot 3.4+/4.0 finans servisinde, sıcak yolda (hot path) çalışan bir sipariş özetleme bileşeni düşünelim. Önce cache düşmanı, bol tahsisatlı (allocation) klasik hatayı, ardından donanım dostu hâlini görelim:

```java
// KÖTÜ: LinkedList + Boxed Integer/Long + her iterasyonda pointer chasing
public BigDecimal calculateTotalSlow(LinkedList<OrderEntity> orders) {
    BigDecimal total = BigDecimal.ZERO;
    for (OrderEntity order : orders) {
        if (order.isActive() && order.getAmount() != null) {
            total = total.add(order.getAmount()); // Her seferinde yeni BigDecimal nesnesi!
        }
    }
    return total;
}
```

Şimdi aynı işi, finansal tutarları kuruş cinsinden primitive `long` olarak taşıyan, bellek dostu ve OpenTelemetry/Micrometer ile ölçümlenmiş modern bir Spring servisinde yazalım:

```java
package com.bible.perf;

import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Timer;
import org.springframework.stereotype.Service;

@Service
public class OrderAggregationService {

    private final Timer aggregationTimer;

    public OrderAggregationService(MeterRegistry registry) {
        this.aggregationTimer = Timer.builder("orders.aggregation.duration")
                .description("Bitişik bellek üzerinden sipariş toplam hesaplama süresi")
                .register(registry);
    }

    // İYİ: Bitişik primitive diziler (Structure of Arrays - SoA yaklaşımı)
    // Cache Line başına 8 adet long sığar, zero-allocation, prefetcher tam verimde!
    public long calculateActiveTotalCents(long[] amountsInCents, boolean[] activeFlags) {
        return aggregationTimer.record(() -> {
            long total = 0L;
            int len = Math.min(amountsInCents.length, activeFlags.length);
            for (int i = 0; i < len; i++) {
                if (activeFlags[i]) {
                    total += amountsInCents[i];
                }
            }
            return total;
        });
    }
}
```

Bir de çok iş parçacıklı (multi-threaded) dünyanın gizli katili **False Sharing** (Sahte Paylaşım) konusuna dokunalım. İki farklı thread (veya yüksek trafikli bir Spring Boot servisinde Virtual Thread'lerin altında koşan carrier thread'ler), aynı 64 byte'lık Cache Line içinde yan yana duran iki *farklı* değişkeni sürekli güncellerse ne olur? Çekirdekler, birbirinin cache satırını sürekli geçersiz kılar (*cache-line ping-pong*) ve performans çakılır.

Yüksek eşzamanlı sayaçlarda tek bir `AtomicLong` yerine Java'nın cache-line dolgulama (padding) kullanan `LongAdder` sınıfını seçmek, donanımı tanıyan mühendisin klasik imzasıdır:

```java
// Yüksek trafikli metrik sayacı: AtomicLong yerine LongAdder
private final LongAdder processedOrders = new LongAdder();

public void recordProcessedOrder() {
    processedOrders.increment(); // Çekirdekler arası cache-line çatışmasını azaltır
}
```

> **Mühendis Notu:** "Spring Boot uygulamasında her yeri `long[]` yapalım!" demek değildir bu. CRUD endpoint'lerinde temiz `record` DTO'lar ve `ArrayList` kullan; `SoA` (Structure of Arrays) veya primitive dizi optimizasyonunu sadece profiler'da (JFR / async-profiler) sıcak nokta (hot path) olduğu kanıtlanan yerlere uygula.

## Sık Yapılan Hatalar ve Tuzaklar

1. **"JIT Compiler her şeyi optimize eder" yanılgısı:** HotSpot C2 JIT derleyicisi harika işler yapar (inlining, escape analysis, loop unrolling), ama heap'e saçılmış bir `LinkedList`'i sihirli biçimde bitişik diziye çeviremez. Veri yerleşimi senin sorumluluğundadır.
2. **`System.nanoTime()` ile ilkel benchmark yapmak:** JVM'in ısınma (warmup) sürecini, JIT derlemesini ve Dead Code Elimination'ı hesaba katmadan yapılan ölçümler seni yanıltır. Mikro-benchmark için her zaman **JMH (Java Microbenchmark Harness)** kullan.
3. **Körlemesine erken optimizasyon:** Bir API isteği veritabanına 30 ms, ağa 15 ms harcarken, 0,2 ms süren bir döngüyü cache-dostu yapmaya çalışmak zaman kaybıdır. Önce ölç (OpenTelemetry, Micrometer, JFR), sonra optimize et.
4. **Koleksiyon başlangıç kapasitesini unutmak:** 100.000 eleman koyacağını bildiğin bir `ArrayList`'i `new ArrayList<>()` diye açarsan, arkada defalarca dizi kopyalanır ve gereksiz bellek/cache baskısı oluşur. `new ArrayList<>(expectedSize)` kullan.

## Özet ve Altın Kurallar

- **Bellek gecikmesi doğrusal değildir:** L1 cache ile RAM arasında yaklaşık 100 kat, RAM ile SSD/Ağ arasında binlerce kat hız farkı vardır.
- **Bitişik veri kazanır:** `ArrayList`, diziler (`int[]`, `long[]`) ve kompakt `record` yapıları 64 byte'lık Cache Line'ı verimli doldurur; `LinkedList` ve aşırı kutulama (boxing) pointer chasing yaratır.
- **Yüksek eşzamanlılıkta Cache Line çatışmasından kaçın:** Çok güncellenen paylaşımlı sayaçlarda `AtomicLong` yerine `LongAdder` tercih et.
- **Ölçmeden optimize etme:** Donanım farkındalığı, tahminle değil **JMH**, **Java Flight Recorder (JFR)** ve **Micrometer/OpenTelemetry** verileriyle anlam kazanır.

## Pratik Görev

Kendi makinede küçük bir **JMH** (veya en az 5 ısınma turlu kontrollü bir Java 25) deneyi kur:
1. 5 milyon adet sipariş tutarını üç farklı yapıda sakla:
   - `LinkedList<Long>`
   - `ArrayList<Long>`
   - `long[]`
2. Üç yapı üzerinde de tüm elemanların toplamını hesaplayan döngüyü çalıştır ve ortalama süreleri (ms/op) karşılaştır.
3. Sonuçları not al ve şu soruyu yanıtla: Üçünün de teorik karmaşıklığı `O(N)` olmasına rağmen aradaki hız farkı kaç kat çıktı? Bir sonraki derste (Ders 2) Büyük O notasyonunun gerçek hayatta neyi gösterip neyi gizlediğini konuşurken bu deney sonuçlarını elinin altında tut!

# Bölüm 25 — Ders 2: CPU, Bellek ve JVM Garbage Collection (ZGC / G1GC) Optimizasyonu

Black Friday gecesi saat 21.00. Kubernetes kümenizdeki ödeme servisi saat gibi çalışıyor — ta ki her 45 saniyede bir tüm istekler 650 milisaniye boyunca donup ardından pod'lar gizemli bir `Exit Code 137 (OOMKilled)` hatasıyla birer birer düşmeye başlayana kadar. Ders 1'de öğrendiğimiz gibi hemen JFR kaydını açıp baktığınızda, suçlu ne veritabanı ne de bir regex çıkıyor: **Stop-The-World (STW) çöp toplama duraklamaları** ve saniyede 4 GB nesne üreten (allocation rate) açgözlü bir servis!

Çoğu geliştirici JVM Garbage Collection'ı (GC) ya "dokunulmaması gereken kara büyü" ya da Stack Overflow'dan kopyalanan 15 satırlık gizemli `-XX:` bayrağıyla çözülecek bir sihir sanır. Oysa 2027 itibarıyla Java 21–25 LTS dünyasında GC mimarisi hiç olmadığı kadar şeffaf, akıllı ve öngörülebilir durumda. Bu derste JVM'in bellek haritasını netleştirecek, **G1GC** ile **Generational ZGC** arasında doğru tercihi yapacak ve en önemlisi çöp toplayıcıyı yormadan kod yazmanın yollarını göreceğiz.

## 1. JVM Bellek Haritası ve Konteyner Tuzağı

Kubernetes'te bir pod'a `memory: 2Gi` limiti verip JVM'e de `-Xmx2g` yazdıysanız, o pod'un `OOMKilled` olması bir ihtimal değil, **matematiksel bir kesinliktir**. Çünkü JVM'in tükettiği toplam bellek sadece Heap'ten ibaret değildir:

```text
+-------------------------------------------------------------------+
|               Kubernetes Container Limit (örn. 2048 MiB)          |
|  +-------------------------------------------------------------+  |
|  |  JVM Heap (-XX:MaxRAMPercentage=70.0 -> ~1430 MiB)          |  |
|  |  [ Young Gen (Eden / Survivor) ]  [ Old Gen ]               |  |
|  +-------------------------------------------------------------+  |
|  |  Off-Heap (Native) Bellek Alanları (~400 - 500 MiB)         |  |
|  |  * Metaspace (sınıf tanımları)    * CodeCache (JIT kodu)    |  |
|  |  * Thread Stacks (platform + carrier)                       |  |
|  |  * Direct ByteBuffers (Netty / NIO) * GC dahili yapıları    |  |
|  +-------------------------------------------------------------+  |
|  |  OS / Page Cache / Güvenlik Payı (~150 MiB)                 |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+
```

Konteyner ortamında sabit `-Xmx` vermek yerine cgroups sınırlarını otomatik okuyan yüzdelik bayrakları kullanmak 2027'de standart pratiktir. Üstelik Java 24/25 ile gelen **Compact Object Headers** (JEP 450/519) sayesinde nesne başlıklarını 128 bitten 64 bite indirerek bellek ayak izinizi tek bayrakla yüzde 10–20 küçültebilirsiniz:

```yaml
# k8s/deployment.yaml (Spring Boot 3.4+/4.0 servisi için modern JVM ayarları)
env:
  - name: JAVA_TOOL_OPTIONS
    value: >-
      -XX:MaxRAMPercentage=70.0
      -XX:+UseZGC
      -XX:+UseCompactObjectHeaders
      -XX:MaxDirectMemorySize=256m
      -Xlog:gc*:stdout:time,level,tags
```

> **Mühendis Notu:** `-Xms` ve `-Xmx` (veya `InitialRAMPercentage` ile `MaxRAMPercentage`) değerlerini üretimde birbirine yakın tutmak, yük altında heap büyütme kaynaklı ani duraklamaları engeller. Ancak bulut maliyetlerini (FinOps) düşürmek için idle dönemde belleği işletim sistemine geri veren Generational ZGC'nin `-XX:ZUncommitDelay` özelliğini de değerlendirebilirsiniz.

## 2. G1GC mi, Generational ZGC mi? 2027'de Doğru Tercih

Modern çöp toplayıcıların tamamı **Zayıf Kuşak Hipotezi (Weak Generational Hypothesis)** üzerine kuruludur: *"Nesnelerin büyük çoğunluğu genç yaşta ölür."* Bir HTTP isteği boyunca oluşturduğunuz DTO'lar, JSON düğümleri ve geçici listeler milisaniyeler içinde çöpe döner.

Java 25 LTS dünyasında üretim için gerçekçi iki ana adayınız vardır: varsayılan **G1GC** ve artık tamamen kuşaksal (generational) mimariye geçen **Generational ZGC** (JDK 23+ ile `-XX:+UseZGC` doğrudan kuşaksal ZGC'yi açar).

| Özellik | G1GC (Varsayılan) | Generational ZGC (`-XX:+UseZGC`) |
| :--- | :--- | :--- |
| **Hedef Duraklama (STW)** | `10 ms – 200 ms` (varsayılan hedef: 200 ms) | **`< 1 ms`** (çoğunlukla `0.05 – 0.25 ms`) |
| **Heap Boyutu Ölçeği** | Küçük/orta heap'lerde çok verimli (`512 MB – 16 GB`) | Orta ve dev heap'lerde duraklama sabit (`1 GB – 16 TB`) |
| **Ham Verim (Throughput)** | Çok yüksek (CPU ek yükü düşük) | G1GC'ye çok yakın, ama eşzamanlı bariyerler biraz CPU ister |
| **Belirgin Risk** | Çok yüksek tahsiste *Humongous Object* parçalanması | Heap'e yeterli boş alan (headroom) bırakılmazsa *Allocation Stall* |
| **En İyi Kullanım Alanı** | Batch işler, CPU-kısıtlı küçük pod'lar, genel amaçlı API'ler | Sıkı p99/p99.9 SLA'lı API'ler, AI/LLM geçitleri, finans, büyük önbellekler |

Kısacası: CPU çekirdeğiniz 1 vCPU ile kısıtlı küçük bir mikroservisiniz varsa **G1GC** mükemmeldir. Ancak 2+ vCPU'lu, p99 gecikmesinin 50 ms altında kalması gereken bir Spring Boot servisiniz varsa **Generational ZGC** gecikme grafiğinizdeki testere dişlerini tek hamlede düzler.

## 3. GC'yi Ayarlamadan Önce Çöpü Azalt: Allocation Rate

Şu gerçeği asla unutmayın: **En hızlı çöp toplama, hiç üretilmeyen çöptür.** Ders 1'de gördüğümüz `async-profiler` allocation flamegraph'ı size saniyede kaç megabayt nesne ürettiğinizi gösterir. GC bayraklarıyla oynamadan önce şu klasik Java tuzaklarını temizleyin:

```java
package com.bible.perf.memory;

import java.util.List;

public class OrderMetricsCalculator {

    public record OrderLine(long productId, int quantity, long unitPriceKurus) {}

    // KÖTÜ: Her elemanda Long boxing + gereksiz ara koleksiyon üretir
    public long calculateTotalSlow(List<OrderLine> lines) {
        return lines.stream()
                .map(line -> Long.valueOf(line.quantity() * line.unitPriceKurus()))
                .reduce(0L, Long::sum);
    }

    // İYİ: Sıfır boxing, sıfır geçici nesne, CPU önbelleği (L1/L2) dostu
    public long calculateTotalFast(List<OrderLine> lines) {
        long total = 0L;
        for (int i = 0, size = lines.size(); i < size; i++) {
            OrderLine line = lines.get(i);
            total += line.quantity() * line.unitPriceKurus();
        }
        return total;
    }
}
```

Ayrıca büyük JSON veya CSV verilerini tek seferde `byte[]` ya da `List<T>` içine okuyup Heap'i şişirmek yerine **akış (streaming)** yaklaşımını kullanın. G1GC'de bir bölgenin (region) yarısından büyük her dizi *Humongous Object* sayılır ve doğrudan Old Generation'a düşerek bellek parçalanmasına yol açar.

Üretimde GC sağlığınızı körü körüne izlemek yerine Spring Boot Actuator + Micrometer ile şu üç kritik metriği Prometheus/OpenTelemetry panonuza mutlaka koyun:

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,prometheus,metrics
  metrics:
    tags:
      application: checkout-service
```

İzlemeniz gereken üç altın metrik:
1. `jvm_gc_memory_allocated_bytes_total` (Türevini alın: saniyedeki allocation rate kaç MB/s?)
2. `jvm_gc_pause_seconds_max` (En kötü STW duraklama süresi ne?)
3. `jvm_memory_used_bytes{area="heap"}` (GC sonrası taban bellek sürekli tırmanıyorsa **memory leak** vardır!)

> **Altın Kural:** Çöp toplayıcıyı değiştirerek bir **memory leak**'i çözemezsiniz; sadece kaçınılmaz çöküşü birkaç dakika ertelersiniz. GC sonrası canlı veri boyutu (live set) saatler içinde testere dişi şeklinde yükseliyorsa, `jcmd <PID> GC.heap_dump /tmp/heap.hprof` alıp Eclipse MAT ile sızıntıyı tutan referansı (GC Root) bulun.

## Sık Yapılan Hatalar ve Tuzaklar

- **2015'ten Kalma Bayrak Kopyalamak (Cargo-Cult Tuning):** `-XX:NewRatio=2`, `-XX:SurvivorRatio=8`, `-XX:+UseStringDeduplication` gibi onlarca bayrağı ölçmeden eklemek, modern JVM'in kendi uyarlanabilir ergonomi motorunu (adaptive sizing) bozar. Mümkün olan en az bayrakla başlayın.
- **ZGC'ye Yeterli Headroom Vermemek:** ZGC eşzamanlı çalışır; uygulama yeni nesne üretirken o arka planda temizlik yapar. Heap'iniz yüzde 90 doluysa ZGC yetişemez ve *Allocation Stall* yaşarsınız. ZGC için canlı veri boyutunuzun en az yüzde 25–35 üstünde boş alan bırakın.
- **Gereksiz Object Pooling:** 2000'lerin başında pahalı sanılan nesne oluşturma işlemi modern JVM'de TLAB (Thread-Local Allocation Buffer) sayesinde sadece bir pointer artırımından ibarettir. Kısa ömürlü DTO'ları havuzlamak (pool) onları Old Generation'a taşıyıp GC'yi hızlandırmak yerine yavaşlatır. Havuzlamayı sadece veritabanı bağlantısı gibi ağır native kaynaklara saklayın.
- **Kodun İçinde `System.gc()` Çağırmak:** Üretim kodunda asla `System.gc()` çağırmayın; tam bir Full GC tetikleyip tüm trafiği durdurabilirsiniz (ek güvenlik için `-XX:+DisableExplicitGC` kullanın).

## Özet ve Altın Kurallar

- **Konteyner belleği != Heap:** JVM'in Metaspace, CodeCache, Direct Memory ve thread yığınları için yer bırakın; `-XX:MaxRAMPercentage=70.0` civarında tutun.
- **Gecikme odaklıysan Generational ZGC seç:** Java 23–25 LTS'de `-XX:+UseZGC` milisaniye altı duraklamalarla p99 sıçramalarını ortadan kaldırır.
- **Önce allocation rate'i düşür:** Gereksiz boxing, dev geçici diziler ve akış yerine toplu yükleme alışkanlıkları en iyi GC'yi bile diz çöktürür.
- **Compact Object Headers'ı test et:** Java 24/25'te `-XX:+UseCompactObjectHeaders` ile kod değiştirmeden heap kullanımını ve CPU cache ıskalamalarını azaltın.
- **Sızıntı mı, baskı mı ayırt et:** GC sonrası bellek tabanı düşmüyorsa sorun GC ayarı değil, kapatılmamış bir cache veya statik koleksiyondur.

## Pratik Görev

Bir Spring Boot servisinde 100.000 adet `OrderLine` kaydı üretip toplama ve gruplama yapan bir uç nokta yazın. İlk versiyonda bilerek `Stream` + `Long` boxing ve her istekte büyük geçici `HashMap` kopyaları kullanın.

1. Uygulamayı `-Xmx512m -XX:+UseG1GC -Xlog:gc*:stdout:time` ile başlatıp `k6` ile 60 saniye yük verin; p99 gecikmesini ve maksimum GC duraklamasını not alın.
2. Aynı kodu bu kez `-Xmx512m -XX:+UseZGC -XX:+UseCompactObjectHeaders -Xlog:gc*:stdout:time` ile çalıştırıp p99 gecikmesi ve duraklama sürelerindeki farkı karşılaştırın.
3. Son olarak kodu primitif döngülerle bellek dostu hale getirip `jvm_gc_memory_allocated_bytes_total` metriğindeki düşüşü gözlemleyin.

JVM'in içini pırıl pırıl yaptık; peki uygulama CPU'su yüzde 10'dayken istekler neden hâlâ 2 saniye sürüyor? Bir sonraki derste, veritabanı ve ağ darboğazlarına — **N+1 sorguları, HikariCP ve Batching** — dalıyoruz.

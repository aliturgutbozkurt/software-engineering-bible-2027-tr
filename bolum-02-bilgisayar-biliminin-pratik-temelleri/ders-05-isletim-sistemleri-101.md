# Bölüm 2 — Ders 5: İşletim Sistemleri 101: Process, Thread, Virtual Threads ve Sanal Bellek

Trafik zirveye çıktığında izleme panelinde akıl almaz bir sahne görürsün: Spring Boot ödeme servisinin CPU kullanımı sadece **%14**, ama gelen istekler 15 saniye bekleyip zaman aşımına düşüyor. Hemen yanındaki raporlama pod'u ise hiçbir Java hatası bile basmadan Kubernetes tarafından sessizce öldürülüyor: `OOMKilled (Exit Code 137)`.

İki vakanın da sebebi kodundaki bir `if` bloğu değil; **işletim sisteminin (OS) kaynakları nasıl yönettiğini gözden kaçırmandır.** Birincisi klasik işletim sistemi thread havuzunun I/O beklerken tıkanması, ikincisi ise sanal bellek ile container limitlerinin çarpışmasıdır. Gel, Bölüm 2'yi bu iki mekanizmayı kristal netliğinde çözerek kapatalım.

## Process ve Thread: İşletim Sisteminin Sahne Arkası

İşletim sistemini dev bir restoran kompleksi gibi düşün:
- **Process (Süreç):** Bağımsız bir mutfaktır. Kendi izole bellek alanına (Virtual Address Space), kendi dosya tanıtıcılarına (file descriptors) ve kendi güvenlik sınırlarına sahiptir. Bir mutfakta yangın çıkarsa (bir JVM çökerse) yan mutfaktaki PostgreSQL süreci etkilenmez.
- **OS Thread (Platform Thread):** Aynı mutfağın içinde çalışan şeflerdir. Aynı kileri (**Heap**) paylaşırlar; bu yüzden aralarında veri alışverişi çok hızlıdır, ama iki şef aynı tencereye aynı anda el atarsa **Race Condition** çıkar. Her şefin kendi küçük çalışma tezgâhı (**Stack**, tipik ~1 MB) vardır.

İşletim sistemi binlerce thread'i kısıtlı sayıdaki CPU çekirdeğinde sırayla koştururken **Context Switch** (Bağlam Değiştirme) yapar. Bu geçişte çekirdek yazmaçları (registers) kaydedilir, yeni thread yüklenir ve Ders 1'de gördüğümüz **CPU L1/L2 cache satırları soğur**. 5.000 adet OS thread açarsan, sadece stack'ler ~5 GB RAM yer ve işlemci iş yapmak yerine thread değiştirmekten yorulur.

İşte 2027'de modern Java'nın (Java 21–25 LTS) oyunun kurallarını değiştirdiği yer burasıdır: **Virtual Threads**.

| Özellik | Process | OS (Platform) Thread | Java Virtual Thread |
| :--- | :--- | :--- | :--- |
| **Bellek Maliyeti** | Çok yüksek (MB – GB) | Yüksek (~1 MB sabit stack) | Çok düşük (~birkaç KB, dinamik) |
| **Oluşturma Süresi** | Milisaniyeler | ~100 µs – 1 ms | **< 1 µs (mikrosaniye)** |
| **Zamanlayıcı (Scheduler)** | İşletim Sistemi (Kernel) | İşletim Sistemi (Kernel) | **JVM (User-mode M:N)** |
| **Pratik Üst Sınır** | Onlarca – Yüzlerce | Birkaç bin | **Yüz binler – Milyonlar** |
| **İdeal Kullanım** | Güçlü izolasyon (servisler) | CPU-yoğun paralel hesaplama | **I/O-yoğun mikroservisler (HTTP, DB, AI API)** |

## Virtual Threads (Java 21–25 LTS): I/O Beklerken Çekirdeği Boşa Yakma

Bir Spring Boot mikroservisi ömrünün %95'ini hesap yaparak değil; PostgreSQL'den yanıt, Redis'ten veri veya bir LLM API'sinden token bekleyerek geçirir. Geleneksel Tomcat mimarisinde 200 OS thread'in 200'ü de ağ yanıtı beklerken kilitlenirse, CPU %14'te bile olsa 201. kullanıcı kapıda bekler.

**Virtual Thread**, doğrudan JVM tarafından yönetilen tüy siklet bir iş parçacığıdır. JVM, yüz binlerce Virtual Thread'i sadece birkaç adet OS **Carrier Thread** (taşıyıcı thread — genelde CPU çekirdek sayısı kadar) üzerine bindirir:

```text
Virtual Threads:  [VT-1] [VT-2] [VT-3] ... [VT-50.000]
                     │      │      │
       I/O beklerken │      │      │ (Unmount edilir -> Heap'te bekler!)
                     ▼      ▼
Carrier Threads:  [OS-Thread-1]  [OS-Thread-2]   (JVM ForkJoinPool)
                        │              │
CPU Çekirdekleri:    [Core 1]       [Core 2]
```

Bir Virtual Thread veritabanı sorgusuna veya HTTP çağrısına çarptığında, JVM onu taşıyıcı OS thread'inden anında indirir (**unmount**) ve sırada iş yapacak başka bir Virtual Thread'i bindirir (**mount**). Yanıt döndüğünde kaldığı yerden devam eder. Üstelik Java 24+ ve 25 LTS ile gelen **JEP 491** sayesinde, `synchronized` blokları içindeki eski *pinning* (taşıyıcıyı kilitleme) sorunu da tarihe karıştı!

Spring Boot 3.4+ / 4.0'da tüm web isteklerini Virtual Thread'lere geçirmek tek bir satır yapılandırmadır:

```yaml
# application.yaml
spring:
  threads:
    virtual:
      enabled: true
```

Uygulama içinde dış servislere paralel ama kontrollü (backpressure korumalı) çağrı yapmak içinse `Executors.newVirtualThreadPerTaskExecutor()` ile `Semaphore` ikilisi mükemmel çalışır:

```java
package com.bible.os;

import java.util.List;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.Semaphore;
import org.springframework.stereotype.Service;

@Service
public class PaymentFanOutService {

    // Dış banka API'sini veya DB havuzunu boğmamak için eşzamanlılık sınırı
    private final Semaphore downstreamLimit = new Semaphore(50);

    public List<String> fetchStatuses(List<String> paymentIds) throws Exception {
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            List<Future<String>> futures = paymentIds.stream()
                    .map(id -> executor.submit(() -> callBankApiSafely(id)))
                    .toList();

            return futures.stream().map(this::join).toList();
        }
    }

    private String callBankApiSafely(String paymentId) throws InterruptedException {
        downstreamLimit.acquire();
        try {
            // Burada bloke olan I/O (RestClient / JDBC) Carrier Thread'i kilitlemez!
            Thread.sleep(150);
            return "OK:" + paymentId;
        } finally {
            downstreamLimit.release();
        }
    }

    private String join(Future<String> f) {
        try { return f.get(); } catch (Exception e) { throw new RuntimeException(e); }
    }
}
```

> **Altın Kural:** Virtual Thread'leri asla havuzlama (`ThreadPoolExecutor` içine koyma). Her görev için yenisini açıp iş bitince çöpe atmak bedavadır. Aşağıdaki veritabanı veya üçüncü parti API'yi korumak için thread havuzu değil, **`Semaphore`** (veya Resilience4j Bulkhead) kullan.

## Sanal Bellek, Page Fault ve Kubernetes'te OOMKilled Gizemi

Her process, sanki makinedeki tüm RAM kendisine aitmiş ve 0'dan başlayıp bitişik gidiyormuş gibi bir illüzyon içinde yaşar. Buna **Sanal Bellek (Virtual Memory)** denir. Arka planda işletim sistemi ve işlemcinin **MMU (Memory Management Unit)** birimi, sanal bellek sayfalarını (genellikle 4 KB'lık *page*'ler) gerçek fiziksel RAM çerçevelerine eşler.

Aranan sayfa fiziksel RAM'de değil de diske atılmışsa (**Swap**), donanım bir **Major Page Fault** üretir. Ders 1'den hatırlayacağın üzere RAM'den diske düşmek nanosaniyelerden milisaniyelere çıkmaktır; sunucu bir anda nefes alamaz hâle gelir (*thrashing*). Bu yüzden üretimdeki Linux/Kubernetes düğümlerinde swap genellikle kapatılır.

Peki `-Xmx2g` verdiğin Spring Boot uygulaması, `limits.memory: 2Gi` tanımlı Kubernetes pod'unda neden **OOMKilled (Exit Code 137)** yer? Çünkü işletim sistemi ve Linux `cgroups`, sadece Java Heap'ini değil **sürecin toplam yerleşik belleğini (RSS)** sayar:

```text
Toplam Container Belleği = Java Heap (-Xmx)
                         + Metaspace (sınıf tanımları)
                         + Thread Stack'leri (OS thread sayısı x ~1 MB)
                         + Direct ByteBuffers (Netty / NIO / I/O tamponları)
                         + JIT Code Cache & Native (GC) bellek
```

`-Xmx` değerini container limitiyle aynı tutarsan, JVM heap'i dolmadan Metaspace ve native bellek yüzünden `2Gi` sınırı aşılır ve Linux **OOM Killer** sürecin fişini çeker.

> **Mühendis Notu:** Container ortamında sabit `-Xmx` yazmak yerine `-XX:MaxRAMPercentage=75.0` kullan (büyük pod'larda %75–80). Geriye kalan %20–25'lik payı Metaspace, Code Cache ve native bellek için nefes alma alanı olarak bırak.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Virtual Threads ile CPU-yoğun işi hızlandırmaya çalışmak:** 10.000 adet şifre hash'leme (Argon2/BCrypt) veya görüntü işleme görevini Virtual Thread'lere atmak hız kazandırmaz; çünkü elde yine sadece fiziksel CPU çekirdeği kadar işlem gücü vardır. Virtual Threads **I/O ölçeklenebilirliği** içindir.
2. **Virtual Thread'lerde `ThreadLocal` içinde ağır nesne önbellekleme:** Platform thread havuzunda 200 thread varken `ThreadLocal<SimpleDateFormat>` veya büyük tamponlar sorun çıkarmazdı. Ama 50.000 Virtual Thread açtığında her biri kendi kopyasını tutar ve bellek patlar! Java 25'te salt okunur bağlam taşımak için **`ScopedValue`** kullan.
3. **Veritabanı havuzunu (HikariCP) unutup sınırsız Virtual Thread salmak:** 10.000 eşzamanlı istek Virtual Thread ile Tomcat'ten rahatça geçer ama hepsi aynı anda 20 bağlantılık PostgreSQL havuzuna saldırırsa darboğaz sadece veritabanına taşınır.
4. **OOMKilled görünce sadece `-Xmx` artırmak:** Sorun Heap sızıntısı değil, Direct Buffer veya native thread sızıntısı olabilir. Önce `jcmd <pid> VM.native_memory summary` ile belleğin nereye gittiğini teşhis et.

## Özet ve Altın Kurallar

- **Process izolasyon, Thread paylaşım, Virtual Thread I/O ölçeğidir:** Doğru soyutlamayı iş yükünün doğasına (CPU-bound vs I/O-bound) göre seç.
- **I/O beklerken OS thread'ini kilitleme:** Spring Boot 3.4+/4.0 + Java 21–25 LTS üzerinde `spring.threads.virtual.enabled=true` ile yüksek eşzamanlılık için reaktif karmaşaya girmeden temiz, okunabilir kod yaz.
- **Eşzamanlılığı doğru araçla sınırla:** Virtual Thread'i havuzlama; kaynak koruması için `Semaphore` veya Bulkhead kullan.
- **JVM = Sadece Heap değildir:** Container bellek limitlerini planlarken Metaspace, Code Cache, Direct Buffers ve stack maliyetini hesaba kat.

## Pratik Görev

Spring Boot 3.4+ (Java 25 LTS) ile küçük bir karşılaştırma laboratuvarı kur:
1. İçinde `Thread.sleep(200)` (200 ms veritabanı/API gecikmesi simülasyonu) yapan tek bir `GET /api/slow-io` endpoint'i oluştur.
2. Önce `spring.threads.virtual.enabled=false` (varsayılan Tomcat 200 platform thread) ile uygulamayı başlat ve `hey -n 2000 -c 500 http://localhost:8080/api/slow-io` (veya `k6` / `wrk`) ile 500 eşzamanlı istek gönder; toplam süreyi ve p99 gecikmeyi not et.
3. Şimdi `spring.threads.virtual.enabled=true` yap, aynı yük testini tekrar koş ve sonuçları karşılaştır. Ardından uygulama çalışırken terminalden `jcmd <pid> VM.native_memory summary` çalıştırıp Heap dışındaki bellek kalemlerini kendi gözünle incele!

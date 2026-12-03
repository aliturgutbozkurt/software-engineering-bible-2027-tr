# Bölüm 4 — Ders 4: Eşzamanlılık (Concurrency) ve Paralellik: Virtual Threads & Structured Concurrency

Bir Black Friday akşamı monitöre bakıyorsun: Spring Boot uygulaman saniyede 400 isteğin ötesine geçemiyor, yanıt süreleri 8 saniyeye fırlamış, Tomcat'in 200'lük thread havuzu ağzına kadar dolu. Hemen CPU grafiğini açıyorsun: **%11!** Şaka gibi değil mi? Sunucunun işlemcisi neredeyse uyuyor ama sistem kilitlenmiş durumda. Sebebi basit: O 200 işletim sistemi (OS) thread'i hiçbir iş yapmadan sadece PostgreSQL'den ve ödeme API'sinden gelecek ağ yanıtlarını bekliyor.

Yıllarca Java dünyası bu sorunu çözmek için acı verici bir ikilemde kaldı: Ya 200 thread sınırına razı olup sunucu faturasını şişirecektin ya da tüm kodu Reactive/WebFlux (`Mono<Flux<Tuple3<...>>>`) labirentine çevirip stack trace okuyamadan akıl sağlığını kaybedecektin. **2027 yılında bu ikilem tarihe karıştı.** Ders 2'de *"I/O işleri için `parallelStream()` kullanma, doğru araç geliyor"* demiştik. İşte o araçlar: **Virtual Threads**, **Structured Concurrency** ve **Scoped Values**.

---

## Eşzamanlılık ≠ Paralellik ve Virtual Threads Devrimi

Önce iki kavramı jilet gibi ayıralım:
- **Eşzamanlılık (Concurrency):** Tek bir aşçının aynı anda çorbayı karıştırıp, fırındaki ekmeği kontrol edip, salata doğramasıdır. İşleri **sırayla ama bekleme anlarını değerlendirerek** yönetmektir (I/O-yoğun web servislerinin %90'ı budur).
- **Paralellik (Parallelism):** Mutfakta 8 aşçının aynı anda 8 ayrı soğan doğramasıdır. Birden fazla CPU çekirdeğini **gerçekten aynı anda** kullanmaktır (CPU-yoğun hesaplamalar).

Klasik **Platform Thread**'ler işletim sistemi thread'ine 1:1 bağlıdır; her biri ~1 MB bellek tüketir ve oluşturması pahalıdır. **Virtual Thread**'ler ise JVM tarafından yönetilen, yalnızca birkaç kilobaytlık hafif görevlerdir. Bir Virtual Thread, veritabanı veya HTTP yanıtı beklerken (blocking I/O) JVM onu nanosaniyeler içinde taşıyıcı OS thread'inden indirir (**unmount**) ve sıradaki başka bir Virtual Thread'i bindirir (**mount**).

```text
KLASİK PLATFORM THREAD (1:1)              MODERN VIRTUAL THREADS (M:N)
────────────────────────────              ────────────────────────────
Req 1 ─▶ [OS Thread 1] (DB bekliyor...)   Req 1..50.000 ─▶ [Virtual Threads]
Req 2 ─▶ [OS Thread 2] (HTTP bekliyor..)                        │ (mount/unmount)
Req 3 ─▶ [OS Thread 3] (Bloklandı!)                             ▼
  ...                                            [Carrier OS Threads (CPU kadar)]
Req 201 ─▶ KUYRUKTA BEKLİYOR!             -> I/O bekleyen iner, çalışan biner!
```

Spring Boot 3.4+ ve 4.0'da Tomcat, `@Async` ve zamanlanmış görevlerin tamamını Virtual Threads'e geçirmek için gereken ayar tam olarak **tek satır**:

```yaml
# application.yml
spring:
  threads:
    virtual:
      enabled: true
```

Peki 2027'de ne zaman hangi modeli seçeceğiz?

| Model | Bellek / Ölçek | Kod Okunabilirliği & Debug | 2027'de Ne Zaman Seçilir? |
| :--- | :--- | :--- | :--- |
| **Platform Threads** | Ağır (~1 MB/thread), birkaç yüz thread | Yüksek (senkron) | Saf CPU-yoğun işler (kriptografi, görüntü işleme, ML) |
| **Reactive (WebFlux)** | Çok hafif, on binlerce eşzamanlı akış | Düşük (karmaşık zincirler, zor stack trace) | Gerçek streaming/SSE/backpressure-yoğun ağ geçitleri (API Gateway) |
| **Virtual Threads** | Çok hafif (~KB), yüz binlerce eşzamanlı görev | **Çok yüksek** (bildiğimiz düz senkron kod + temiz stack trace!) | **Varsayılan seçim:** Neredeyse tüm mikroservisler, REST/gRPC, JDBC/HTTP I/O |

> **Altın Kural:** Virtual Threads tek bir isteği daha hızlı çalıştırmaz (CPU çekirdeği icat etmez!). Virtual Threads, I/O beklerken boşa giden bekleme zamanını yok ederek sistemin **toplam iş hacmini (throughput)** katlar.

---

## Structured Concurrency: Yetim (Orphan) Thread'lere Son!

Eski usul `ExecutorService.submit()` veya `CompletableFuture.supplyAsync()` ile paralel iş başlattığında gizli bir tehlike vardır: Diyelim ki bir ürün sayfası için aynı anda 3 servisi (Stok, Fiyat, Yorumlar) çağırdın. Stok servisi 20. milisaniyede hata fırlattı; ama Fiyat ve Yorumlar servisini çağıran thread'ler arka planda **yetim (orphan)** kalıp 3 saniye boyunca veritabanını boşuna yormaya devam eder.

**Structured Concurrency (`StructuredTaskScope`)**, eşzamanlı görevlerin yaşam döngüsünü kodun `try`-with-resources bloğuna kilitler. Bir alt görev bloğun dışına taşamaz; biri hata verirse kardeş görevler anında iptal edilir (**fail-fast**) ve OpenTelemetry trace hiyerarşisi bozulmadan korunur.

```java
package com.bible.dashboard.application;

import org.springframework.stereotype.Service;
import java.util.concurrent.StructuredTaskScope;

@Service
public class CustomerDashboardService {

    private final ProfileClient profileClient;
    private final OrderHistoryClient orderClient;
    private final LoyaltyClient loyaltyClient;

    public CustomerDashboardService(ProfileClient profileClient,
                                    OrderHistoryClient orderClient,
                                    LoyaltyClient loyaltyClient) {
        this.profileClient = profileClient;
        this.orderClient = orderClient;
        this.loyaltyClient = loyaltyClient;
    }

    public DashboardView loadDashboard(String customerId) throws InterruptedException {
        // Java 25 LTS StructuredTaskScope.open() (Java 21-24'te ShutdownOnFailure)
        // Herhangi bir alt görev patlarsa diğerleri anında iptal edilir!
        try (var scope = StructuredTaskScope.open()) {
            var profileTask = scope.fork(() -> profileClient.fetchProfile(customerId));
            var ordersTask  = scope.fork(() -> orderClient.fetchRecentOrders(customerId));
            var loyaltyTask = scope.fork(() -> loyaltyClient.fetchPoints(customerId));

            scope.join(); // Tüm görevler bitene (veya ilk hata gelene) kadar bekle

            return new DashboardView(
                    profileTask.get(),
                    ordersTask.get(),
                    loyaltyTask.get()
            );
        }
    }
}
```

Güzelliğe bak: 3 farklı HTTP `RestClient` çağrısı paralel olarak Virtual Thread'lerde koşuyor, hepsi bittiğinde Ders 2 ve 3'te gördüğümüz değişmez `DashboardView` record'una toplanıyor ve biri çökerse diğeri asla sızıntı yapmıyor.

---

## Scoped Values ve Java 24+ Pinning Çözümü

Eski Java'da bir isteğe ait `tenantId` veya `correlationId` bilgisini katmanlar arasında taşımak için `ThreadLocal` kullanırdık. Ama 100.000 Virtual Thread açtığın bir dünyada `ThreadLocal` iki büyük sorun yaratır: **değiştirilebilirdir** (kimse ne zaman temizlendiğini bilemez, memory leak yapar) ve alt thread'lere kopyalanması pahalıdır.

Java'nın modern çözümü **`ScopedValue`**: Değişmezdir, yalnızca tanımlandığı kod bloğu (ve onun `StructuredTaskScope` alt görevleri) boyunca yaşar, blok bitince otomatik yok olur:

```java
public final class RequestContext {
    public static final ScopedValue<String> TENANT_ID = ScopedValue.newInstance();
}

// Spring Filter / Interceptor içinde:
ScopedValue.where(RequestContext.TENANT_ID, tenantHeader).run(() -> {
    // Bu blok içindeki tüm servisler ve StructuredTaskScope alt görevleri
    // RequestContext.TENANT_ID.get() ile sıfır maliyetle okuyabilir!
    filterChain.doFilter(request, response);
});
```

Bir de 2027'nin en güzel sürprizini unutmayalım: Java 21 ilk çıktığında `synchronized` blokları içinde I/O yapmak Virtual Thread'i taşıyıcı OS thread'ine çiviliyordu (**pinning**), bu yüzden her yeri `ReentrantLock` ile değiştirmek zorundaydık. **Java 24 (JEP 491) ve Java 25 LTS ile bu sorun JVM seviyesinde tamamen çözüldü!** Artık `synchronized` bloklarında bile Virtual Thread güvenle unmount olabiliyor (yalnızca native JNI/FFM çağrıları hâlâ pinning yapar).

> **Mühendis Notu:** Virtual Thread ile 50.000 eşzamanlı istek açabiliyor olman, arkadaki PostgreSQL veritabanının veya ödeme sağlayıcının 50.000 eşzamanlı bağlantıyı kaldırabileceği anlamına gelmez! Sınırsız eşzamanlılık = kendi veritabanına DDoS atmaktır. Dış kaynakları mutlaka `Semaphore`, HikariCP havuz limiti veya Resilience4j `Bulkhead` ile koru.

---

## Gerçek Hayatta Ne Zaman Patlar?

1. **Virtual Thread'leri Havuzlamak (Pooling):** Eski refleksle `Executors.newFixedThreadPool` mantığıyla Virtual Thread havuzu kurmaya çalışmak. Virtual Thread'ler tek kullanımlıktır, asla havuzlanmaz; her görev için yenisi yaratılır (`Executors.newVirtualThreadPerTaskExecutor()`).
2. **Backpressure Unutkanlığı:** Bir batch işinde 100.000 kaydı aynı anda `scope.fork()` ile harici API'ye yollamak. Sonuç: Karşı API'den `429 Too Many Requests` yağmuru ve connection pool tükenmesi. Çözüm: Eşzamanlılığı `new Semaphore(20)` ile sınırla.
3. **`ThreadLocal` Cache Bombası:** Eski bir kütüphane performans için `ThreadLocal<byte[]>` içinde 1 MB buffer saklıyorsa, 200 Platform Thread'de 200 MB yer; ama 10.000 Virtual Thread'de **10 GB** yiyip `OutOfMemoryError` ile pod'unu öldürür.
4. **CPU-Yoğun İşleri Virtual Thread'e Atmak:** Binlerce Virtual Thread'e ağır şifreleme veya matris hesabı verirsen hepsi taşıyıcı CPU çekirdeklerini işgal eder ve normal I/O isteklerin aç kalır (starvation).

---

## Özet ve Altın Kurallar

- **Varsayılan olarak Virtual Threads:** Spring Boot'ta `spring.threads.virtual.enabled=true` ile I/O-yoğun servislerde karmaşık reactive kod yazmadan yüksek ölçek elde et.
- **Paralel alt görevleri yapılandır:** `CompletableFuture` spagettisi yerine `StructuredTaskScope` kullan; yetim thread bırakma, fail-fast iptal garantisi al.
- **`ThreadLocal` yerine `ScopedValue`:** Değişmez, sızıntısız ve alt görevlere ücretsiz aktarılan bağlam yönetimi kur.
- **Asla havuzlama, ama mutlaka sınırla:** Virtual Thread'leri havuzlama; fakat veritabanı ve harici API'leri korumak için `Semaphore` / `Bulkhead` ile eşzamanlılık sınırı koy.

---

## Pratik Görev

Bir e-ticaret ürün detay sayfası için `ProductAggregatorService` yazacaksın. Bu servis 3 bağımsız istemciyi çağırıyor: `CatalogClient.getProduct(id)`, `InventoryClient.getStock(id)` ve `ReviewClient.getSummary(id)`.

**Görevin:**
1. Spring Boot projesinde Virtual Threads'i aktif eden `application.yml` ayarını yaz.
2. `ProductAggregatorService.getProductDetail(String productId)` metodunu `StructuredTaskScope` kullanarak üç çağrıyı eşzamanlı yapacak ve sonucu değişmez bir `ProductDetailView` record'u olarak döndürecek şekilde implemente et.
3. Harici `ReviewClient` en fazla 15 eşzamanlı isteği kaldırabiliyor; bunu `Semaphore(15)` ile koruma altına al.
4. **Düşünce Sorusu:** `ReviewClient` çökerse ürün sayfasının tamamının hata vermesi yerine "yorumlar geçici olarak gösterilemiyor" diyerek devam etmek (graceful degradation) isteseydin, `StructuredTaskScope` tasarımında neyi değiştirirdin? (İpucu: Ders 3'teki `sealed interface` sonucunu hatırla!)

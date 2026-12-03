# Bölüm 25 — Ders 1: Tahmin Etme, Ölç! JFR, Flamegraph ve JMH Benchmarking Temelleri

Cuma akşamı saat 17.45. Dağıtım (deployment) az önce tamamlandı ve izleme ekranındaki p99 gecikme grafiği bir anda 45 milisaniyeden 1,8 saniyeye fırladı. Slack kanalı üç dakika içinde "bence" korosuna döner:
- "Kesin veritabanı indeksidir."
- "Yok ya, Jackson serileştirmesi kasıyordur, geçen ay da olmuştu."
- "Java 25'teki Virtual Threads sızdırıyor olabilir mi?"

Kıdemli mühendis ile acemi mühendisi performans krizinde ayıran tek bir refleks vardır: Kıdemli mühendis **tahmin etmez, ölçer**. Modern JVM'ler (Java 21–25 LTS), C2 JIT derleyicisi, kaçış analizi (escape analysis) ve CPU dallanma öngörücüleriyle o kadar karmaşık optimizasyonlar yapar ki, insan sezgisinin dar boğazı çıplak gözle bulma ihtimali yazı-tura atmakla yarışır. Kodu "hızlanacak" diye karmakarışık hale getirip sonunda toplam gecikmede yüzde 0,2'lik bir fark yaratmak, mühendislik tarihinin en pahalı zaman kaybıdır.

Bu derste, karanlıkta el yordamıyla hata aramayı bırakıp elimize üç profesyonel ölçüm aleti alacağız: üretim ortamının kara kutusu **JDK Flight Recorder (JFR)**, CPU ve bellek harcamasını tek bakışta gösteren **Flamegraph** ve mikro-optimizasyonları bilimsel kanıta bağlayan **JMH**.

## 1. Üretim Ortamının Kara Kutusu: JDK Flight Recorder (JFR)

Eskiden bir Java uygulamasını üretimde profillemek, uçak havadayken motorun kapağını açmaya benzerdi; profiler'ın kendisi uygulamayı yüzde 30 yavaşlatırdı. Bugün OpenJDK'nın kalbine gömülü olan **JDK Flight Recorder (JFR)**, yüzde 1'in altında performans maliyetiyle üretimde 7/24 açık bırakabileceğiniz bir uçuş kayıt cihazıdır.

Çalışan bir Spring Boot 3.4+/4.0 servisinde ani bir yavaşlama gördüğünüzde uygulamayı yeniden başlatmanıza gerek yoktur. Konteynerin içine bağlanıp `jcmd` ile anlık 60 saniyelik bir kayıt alabilirsiniz:

```bash
# Çalışan JVM PID'sini bul ve 60 saniyelik profil kaydı başlat
jcmd 1 JFR.start name=prod-spike settings=profile duration=60s filename=/tmp/spike.jfr

# Sürekli çalışan bir uçuş kaydının son 5 dakikasını anlık diske dök
jcmd 1 JFR.dump name=continuous filename=/tmp/last-5m.jfr
```

JFR sadece JVM iç olaylarını (GC duraklamaları, kilit çekişmeleri, Virtual Thread *pinning* olayları) değil, **kendi iş mantığınızı** da kaydedebilir. Spring Boot uygulamanızda kritik bir ödeme veya fiyatlama adımını sıfıra yakın maliyetle işaretlemek için özel bir JFR olayı tanımlamanız yeterlidir:

```java
package com.bible.perf.checkout;

import jdk.jfr.Category;
import jdk.jfr.Description;
import jdk.jfr.Event;
import jdk.jfr.Label;
import jdk.jfr.Name;
import org.springframework.stereotype.Service;

@Service
public class PricingService {

    @Name("com.bible.PricingCalculation")
    @Label("Fiyat Hesaplama")
    @Category({"Business", "Checkout"})
    @Description("Sepet indirim ve vergi hesaplama süresi")
    static final class PricingEvent extends Event {
        @Label("Sepet Kalem Sayısı")
        int itemCount;
        @Label("Kupon Kodu")
        String couponCode;
    }

    public PriceQuote calculate(CartRequest request) {
        var event = new PricingEvent();
        event.begin();
        try {
            event.itemCount = request.items().size();
            event.couponCode = request.couponCode();
            return computeInternal(request);
        } finally {
            event.commit(); // JFR kapalıysa JIT bunu neredeyse tamamen eler
        }
    }

    private PriceQuote computeInternal(CartRequest request) {
        // İş mantığı...
        return new PriceQuote(request.cartId(), 1499_00L);
    }

    public record CartRequest(String cartId, java.util.List<String> items, String couponCode) {}
    public record PriceQuote(String cartId, long totalKurus) {}
}
```

> **Mühendis Notu:** 2027 üretim ortamlarında artık sadece kriz anında `jcmd` çalıştırmıyoruz. **Sürekli Profilleme (Continuous Profiling)** — örneğin OpenTelemetry Profiling sinyalleri veya Grafana Pyroscope ile JFR verisinin sürekli akıtılması — sayesinde dün gece saat 03.12'de yaşanan 20 saniyelik bir darboğazın bile kaydına sabah kahvenizle bakabilirsiniz.

## 2. Flamegraph Okuma Sanatı: Alevlerin Söylediği Gerçek

Aldığınız `.jfr` dosyasını JDK Mission Control (JMC) ile açtığınızda ya da `async-profiler` ile bir HTML çıktısı ürettiğinizde karşınıza turuncu-kırmızı katmanlardan oluşan o meşhur grafik çıkar: **Flamegraph**.

Flamegraph okurken yapılan en büyük hata, yatay ekseni **zaman** sanmaktır. Oysa:
- **Y ekseni (Dikey):** Çağrı yığını (stack trace) derinliğidir. En altta `main` veya thread giriş noktası, en üstte o an CPU'yu doğrudan tüketen metot bulunur.
- **X ekseni (Yatay):** Zaman değildir! Alfabetik sıralanmış örneklem genişliğidir. Bir kutucuk ne kadar **genişse**, toplam CPU zamanının o kadar büyük bir dilimini yiyor demektir.

Aşağıdaki temsili Flamegraph'a bir bakın; sorun kendini anında ele veriyor:

```text
Üst (CPU'yu yakan uç metotlar - geniş platoları arayın!)
+-------------------------------------------------+-------------------+
| java.util.regex.Pattern.compile (58%)           | Jackson.writeVal  |
+-------------------------------------------------+-------------------+
| com.bible.ValidationService.isValidInput (61%)  | HttpMsgConverter  |
+-------------------------------------------------+-------------------+
| com.bible.CheckoutController.createOrder (82%)  | Spring Security   |
+-------------------------------------------------+-------------------+
| org.apache.tomcat.util.net.SocketProcessor (100%)                   |
+---------------------------------------------------------------------+
Alt (Çağrı yığınının başlangıcı)
```

Gördünüz mü? `CheckoutController.createOrder` toplam sürenin yüzde 82'sini kaplıyor, ama asıl "plato" (geniş düz tepe) en üstteki `Pattern.compile` metodunda. Geliştirici her istekte regex desenini yeniden derlemiş! Tahmin ederek günlerce veritabanı sorgusu kazmak yerine, tek bir grafiğe 10 saniye bakıp suçu yakaladık.

Üç farklı Flamegraph türünü ne zaman kullanacağınızı netleştirelim:

| Profilleme Aracı / Mod | Neyi Ölçer? | Production Maliyeti | Ne Zaman Kullanılır? |
| :--- | :--- | :--- | :--- |
| **JFR (CPU / Execution)** | JVM olayları, CPU, kilitler, GC, Virtual Thread pinning | `< %1` | 7/24 sürekli profilleme, üretimde anomali yakalama |
| **async-profiler (CPU)** | Donanım perf sayaçlarıyla safepoint-bağımsız CPU | `%1 – %2` | Safepoint bias olmadan gerçek sıcak metotları bulma |
| **async-profiler (Wall-Clock)** | CPU + uyuma/bekleme (I/O, lock, network) toplam süresi | `%1 – %2` | CPU düşükken p99 gecikme yüksekse (bloklanma analizi) |
| **async-profiler (Alloc)** | Heap tahsisleri (byte/nesne sayısı) | `%1 – %3` | GC baskısını azaltmak için gereksiz nesne üretimini bulma |
| **JMH** | İzole metotların nanosaniye/mikrosaniye verimi | Sadece test/CI | İki algoritmayı veya veri yapısını bilimsel kıyaslama |

## 3. Mikro-Ölçümün Bilimi: JMH (Java Microbenchmark Harness)

Diyelim ki Flamegraph'ta `Pattern.compile` darboğazını yakaladınız ve bunu önbelleklenmiş bir `Pattern` ile değiştirmek istiyorsunuz. Hemen bir `main` metodu açıp `System.nanoTime()` ile `for` döngüsü içinde 1 milyon kez çağırıp süreyi ölçtünüz. Tebrikler: **Büyük ihtimalle tamamen yanlış bir sayı ölçtünüz.**

Çünkü JIT derleyicisi sizden zekidir:
1. **Isınma (Warmup) eksikliği:** İlk birkaç bin çağrı yorumlayıcıda (interpreter) çalışır, C2 derleyicisi henüz devreye girmemiştir.
2. **Ölü Kod Eleme (Dead Code Elimination):** Metodun dönüş değerini kullanmıyorsanız, JIT "bunu hesaplamasam da kimse fark etmez" deyip bütün metodunuzu **hiç çalıştırmadan** siler.
3. **Sabit Katlama (Constant Folding):** Girdi her turda sabitse, JIT sonucu derleme anında hesaplayıp tek bir sabite çevirir.

Doğru mikro-ölçüm için OpenJDK ekibinin geliştirdiği **JMH** kullanılır. İşte regex derleme maliyetini bilimsel olarak kanıtlayan temiz bir JMH kıyaslaması:

```java
package com.bible.perf.bench;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;
import java.util.concurrent.TimeUnit;
import java.util.regex.Pattern;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 3, time = 2)
@Measurement(iterations = 5, time = 2)
@Fork(2)
@State(Scope.Benchmark)
public class RegexBenchmark {

    private static final String REGEX = "^[A-Z]{2}-[0-9]{6}-[A-Z0-9]{4}$";
    private static final Pattern PRECOMPILED = Pattern.compile(REGEX);

    @Param({"TR-202701-AB12", "INVALID-COUPON"})
    private String sampleInput;

    @Benchmark
    public void compileEveryTime(Blackhole bh) {
        // Kötü pratik: Her çağrıda Pattern yeniden derlenir
        bh.consume(Pattern.compile(REGEX).matcher(sampleInput).matches());
    }

    @Benchmark
    public void precompiledPattern(Blackhole bh) {
        // İyi pratik: Statik, thread-safe Pattern nesnesi
        bh.consume(PRECOMPILED.matcher(sampleInput).matches());
    }
}
```

> **Altın Kural:** Bir JMH metodunun sonucunu ya doğrudan `return` edin ya da `Blackhole.consume(...)` içine verin. Ayrıca `@Fork(0)` kullanmaktan kaçının; her fork temiz bir JVM süreci açarak profil kirliliğini (profile pollution) önler.

Bu testi çalıştırdığınızda `compileEveryTime` metodunun yüzlerce nanosaniye ve her çağrıda ciddi heap tahsisi harcadığını, `precompiledPattern` metodunun ise tek haneli-iki haneli nanosaniyelere indiğini şüpheye yer bırakmadan görürsünüz.

## Sık Yapılan Hatalar ve Tuzaklar

- **Safepoint Bias (Güvenli Nokta Sapması):** Eski veya yanlış yapılandırılmış profilleyiciler JVM'i sadece *safepoint* anlarında örnekler. Bu durum, uzun döngülerdeki veya native çağrılardaki gerçek sıcak noktaları gizleyip alakasız metotları suçlu gösterebilir. CPU analizi için `async-profiler` veya Java 25'in geliştirilmiş CPU-zamanı JFR profilleyicisini tercih edin.
- **JMH ile Veritabanı veya HTTP Testi Yapmak:** JMH mikro-kıyaslama içindir. Spring Context ayağa kaldırıp PostgreSQL'e sorgu atan bir testi JMH ile koşmak size sadece ağ ve disk gürültüsü verir. Uçtan uca yük testleri için `k6` veya `Gatling` kullanın.
- **Soğuk Yolu (Cold Path) Optimize Etmek:** Toplam sürenin yüzde 1'ini alan bir metodu 10 kat hızlandırsanız bile (Amdahl Yasası gereği) tüm sistem sadece yüzde 0,9 hızlanır. Önce Flamegraph ile en geniş platoyu bulun.
- **Sadece Ortalama (Mean) Süreye Bakmak:** Ortalama gecikme 20 ms iken p99 gecikmeniz 2 saniye olabilir. Kullanıcılar ortalamayı değil, kuyruk gecikmesini (tail latency) hisseder.

## Özet ve Altın Kurallar

- **Ölçmeden dokunma:** Performans optimizasyonu bir tahmin oyunu değil, hipotez-ölçüm-doğrulama döngüsüdür.
- **Üretimde JFR kullan:** Yüzde 1'in altındaki maliyetiyle JFR ve sürekli profilleme, sorunları canlı ortamda yakalamanın en güvenli yoludur.
- **Flamegraph'ta geniş platoları avla:** X ekseni zaman değil, tüketim payıdır; en geniş üst kutucuk en büyük fırsatınızdır.
- **CPU düşük ama sistem yavaşsa Wall-Clock profili al:** Sorun hesaplama değil, bloklanan I/O veya kilit beklemesi olabilir.
- **Mikro-kıyaslamayı JMH'ye bırak:** `System.nanoTime()` döngüleri JIT derleyicisinin illüzyonlarına yenilir; `Warmup`, `Fork` ve `Blackhole` olmadan hiçbir mikro-ölçüme güvenme.

## Pratik Görev

Mevcut bir Spring Boot servisinde (veya yeni oluşturacağınız küçük bir projede) gelen JSON metnini işleyen bir uç nokta yazın ve içine bilinçli olarak iki hata yerleştirin: her istekte yeni bir `ObjectMapper` oluşturmak ve her istekte `String.matches(...)` ile regex doğrulaması yapmak.

1. Uygulamayı ayağa kaldırıp `hey` veya `k6` ile 30 saniye boyunca yük gönderirken aynı anda `jcmd <PID> JFR.start settings=profile duration=30s filename=demo.jfr` komutunu çalıştırın.
2. `demo.jfr` dosyasını JDK Mission Control (veya `jfrconv` / Flamegraph görüntüleyici) ile açıp hangi metodun en geniş platoyu oluşturduğunu tespit edin.
3. Hatayı düzelttikten sonra eski ve yeni implementasyonu bir **JMH** sınıfında `@Benchmark`, `@Fork(2)` ve `Blackhole` kullanarak kıyaslayın; nanosaniye farkını ve birim zamanda yapılan işlem (throughput) artışını raporlayın.

Bir sonraki derste, Flamegraph'larda sıkça karşımıza çıkan bellek tahsisi baskısını ve JVM'in çöp toplayıcılarını (**ZGC** ve **G1GC**) derinlemesine inceleyeceğiz.

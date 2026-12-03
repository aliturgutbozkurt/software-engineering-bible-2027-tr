# Bölüm 11 — Ders 5: Edge Computing ve Küresel Düşük Gecikmeli (Low-Latency) Sistemler

Uygulamanız Frankfurt veri merkezinde (`eu-central-1`) tıkır tıkır çalışıyor. İstanbul'dan 45 ms, Londra'dan 20 ms yanıt alıyorsunuz. Derken ürününüz küresel pazara açılıyor ve Tokyo'dan, Sydney'den, São Paulo'dan kullanıcılar gelmeye başlıyor. Bir hafta sonra ilk şikâyet düşüyor: *"Uygulamanız çok yavaş, ekranlar 2 saniyede açılıyor!"*

Profilleyicileri açıyorsunuz; Spring Boot yanıt süreniz hâlâ **12 ms**. Sorun kodunuzda değil, fizikte. Ders 1'de gördüğümüz ışık hızı limiti burada tüm heybetiyle karşınıza dikilir: Fiber optik kabloda ışığın hızı saniyede yaklaşık 200.000 km'dir. Tokyo'dan Frankfurt'a tek bir gidiş-dönüş (RTT) fiziksel olarak en iyi ihtimalle ~240 ms sürer. Sayfanız ardışık 4 API çağrısı yapıyorsa, daha sunucunuz tek satır kod çalıştırmadan 1 saniyeyi okyanusların altındaki kablolarda kaybedersiniz.

İşte **Edge Computing (Uç Bilişim)** bu fizik engelini etrafından dolanarak çözme sanatıdır: Kullanıcıyı veri merkezinize getiremiyorsanız, kodunuzu ve verinizi kullanıcının şehrine götürürsünüz.

## 1. CDN'den Edge Computing'e: Kodu Kullanıcının Kapısına Taşımak

Ders 3'te CDN'lerin statik dosyaları ve önbelleklenebilir API yanıtlarını kullanıcının en yakınındaki **PoP (Point of Presence)** noktasından sunduğunu görmüştük. 2027 dünyasında ise o PoP noktaları artık sadece pasif birer önbellek deposu değil; milisaniyenin altında açılan **WebAssembly (Wasm)**, V8 Isolate (Cloudflare Workers, Fastly Compute) veya hafif konteyner ortamlarıyla doğrudan **dinamik kod çalıştıran** uç bilgisayarlara dönüştü.

Peki her şeyi Edge'e mi taşıyacağız? Kesinlikle hayır. Akıllı bir mimar iş yükünü **Uç (Edge)** ve **Merkez (Core Origin)** arasında böler:

```text
[Tokyo Kullanıcısı] --(8 ms, HTTP/3)--> [Tokyo Edge PoP]
                                          |-- JWT / Passkey doğrulama
                                          |-- Rate Limit & Bot koruması
                                          |-- A/B Test & Feature Flag kararı
                                          |-- Lokal Read Replica / Edge KV okuma
                                          |
                                          | (Sadece ACID Yazma veya Ağır İş Mantığı)
                                          v
                                   [Bölgesel Spring Boot Core (GraalVM Native)]
                                          |
                                          v
                                   [Primary PostgreSQL (EU / US / APAC)]
```

- **Edge'de Çalışması Gerekenler:** Kimlik doğrulama (JWT imza kontrolü), yönlendirme, coğrafi kişiselleştirme, A/B testi, bot filtreleme, okuma ağırlıklı katalog/içerik birleştirme ve hafif AI inference yönlendirmeleri.
- **Core (Spring Boot) Katmanında Kalması Gerekenler:** Finansal işlemler, stok düşme gibi güçlü tutarlılık (ACID) gerektiren yazmalar, karmaşık iş kuralları ve yoğun veritabanı birleştirmeleri.

## 2. Küresel Veri Mimarisi: İşin Zor Kısmı Kod Değil, Veridir

Kodu dünyanın 300 şehrine dağıtmak 2027'de tek bir `git push` kadar kolay. Asıl zorluk **veridir (State)**. Eğer Tokyo'daki Edge fonksiyonunuz, kullanıcının profilini okumak için Frankfurt'taki tek PostgreSQL sunucusuna bağlanıyorsa hiçbir şey kazanmadınız — sadece bekleyen aktörü değiştirdiniz.

Küresel sistemlerde en yaygın 3 veri stratejisi ve ödünleşimleri şöyledir:

| Mimari Model | Okuma Gecikmesi | Yazma Gecikmesi | Tutarlılık & Karmaşıklık | Ne Zaman Seçilmeli? |
| :--- | :--- | :--- | :--- | :--- |
| **Tek Bölge + CDN** | Çok Düşük (Cache Hit) | Yüksek (Uzak kullanıcı) | Güçlü tutarlılık, çok basit | Çoğu SaaS ve içerik platformu için ilk ve en doğru adım |
| **Bölgesel Read Replicas + Edge Compute** | **Çok Düşük** (Lokal okuma) | Orta–Yüksek (Primary'ye gider) | Eventual consistency (Replika gecikmesi ~50–200 ms) | Okuma/yazma oranı 90/10 olan küresel uygulamalar |
| **Active-Active Multi-Region** | **Çok Düşük** | **Çok Düşük** | Çok karmaşık (Çakışma çözümü / CRDT / CockroachDB) | Küresel ölçekli finans, oyun, sosyal medya devleri |

> **Altın Kural:** Erken aşamada "Active-Active Multi-Region" veritabanı kurmaya kalkmayın. Dağıtık yazma çakışmaları (write conflicts) ve çapraz bölge senkronizasyon maliyetleri, çoğu şirketin mühendislik bütçesini yutar. **CDN + Edge Compute + Bölgesel Read Replica** üçlüsü, küresel gecikme sorunlarının %90'ını çok daha düşük maliyetle çözer.

2027'de küresel veri mimarisini tasarlarken teknik sınırların yanında **yasal sınırları (Data Residency)** da gözetmek zorundasınız. **KVKK**, **GDPR** ve **EU AI Act** kuralları gereği, Türkiye veya Avrupa Birliği vatandaşlarının kişisel verilerini "hızlı olsun" diye rastgele ABD veya Asya düğümlerine kopyalayamazsınız. Modern küresel mimarilerde kullanıcı verisi **hücre tabanlı (Cell-Based / Geo-Partitioned)** olarak kullanıcının kendi bölgesindeki veritabanında tutulur; Edge katmanı yalnızca isteği doğru bölgesel hücreye yönlendirir.

## 3. Spring Boot 3.4+/4.0 ile Bölge-Farkında ve Düşük Gecikmeli Mimari

Java ve Spring Boot, bölgesel ve düşük gecikmeli kümelerde iki güçlü silahla öne çıkar:

1. **GraalVM Native Image & Project CRaC:** Eskiden Java uygulamalarının 10–15 saniyede açılması uç/sunucusuz (serverless) ortamlarda dezavantajdı. 2027'de Spring Boot 3.4+/4.0'ın AOT (Ahead-of-Time) motoru ve GraalVM Native Image ile bir Spring Boot mikroservisi **~40–60 ms içinde** ayağa kalkıp çok düşük bellekle bölgesel kümelere ölçeklenebilir.
2. **Read/Write Veritabanı Yönlendirmesi (`AbstractRoutingDataSource`):** `@Transactional(readOnly = true)` işaretli tüm okuma sorgularını otomatik olarak o bölgedeki en yakın **Read Replica**'ya, yazma sorgularını ise **Primary** veritabanına yönlendirebilirsiniz:

```java
import javax.sql.DataSource;
import org.springframework.jdbc.datasource.lookup.AbstractRoutingDataSource;
import org.springframework.transaction.support.TransactionSynchronizationManager;

public class RegionAwareRoutingDataSource extends AbstractRoutingDataSource {

    public enum DbTarget { PRIMARY, LOCAL_REPLICA }

    @Override
    protected Object determineCurrentLookupKey() {
        // Sadece okuma yapılan işlemler en yakın bölgesel replikaya gider
        boolean isReadOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
        return isReadOnly ? DbTarget.LOCAL_REPLICA : DbTarget.PRIMARY;
    }
}
```

## 4. Gecikme Bütçesi ve Gözlemlenebilirlik: `Server-Timing` & P99

Küresel bir sistemde **ortalama (average)** gecikme sizi kandırır. Kullanıcılarınızın %90'ı Avrupa'da 30 ms alırken, Asya'daki %10'luk kesim 900 ms bekliyorsa ortalamanız 117 ms gibi "fena değil" görünür ama Asya pazarını sessizce kaybedersiniz. Bu yüzden her zaman **P95 ve P99 (Tail Latency)** metriklerine odaklanmalısınız.

Uçtan uca gecikmenin nerede harcandığını hem OpenTelemetry izlerinde hem de tarayıcı DevTools içinde anında görebilmek için W3C standardı olan **`Server-Timing`** HTTP başlığını Spring Boot yanıtlarınıza ekleyebilirsiniz:

```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

@Component
public class ServerTimingFilter extends OncePerRequestFilter {

    private final String region;

    public ServerTimingFilter(@Value("${app.region:eu-central-1}") String region) {
        this.region = region;
    }

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        long startNanos = System.nanoTime();
        try {
            filterChain.doFilter(request, response);
        } finally {
            double durationMs = (System.nanoTime() - startNanos) / 1_000_000.0;
            // Tarayıcı DevTools > Network > Timing sekmesinde ve Edge loglarında doğrudan görünür
            response.addHeader("Server-Timing",
                    String.format("app;dur=%.2f;desc=\"Spring Boot (%s)\"", durationMs, region));
        }
    }
}
```

> **Mühendis Notu:** `Server-Timing` başlığını Edge katmanında da genişleterek (`cdn-cache;desc=MISS, app;dur=14.2`) tek bir yanıtta hem Edge süresini hem de arka uç Spring Boot süresini birlikte görebilirsiniz. Ancak prodüksiyon ortamında iç veritabanı sorgu detaylarını veya hassas topoloji bilgilerini bu başlığa sızdırmayın.

## Sık Yapılan Hatalar ve Tuzaklar

- **Edge'den Origin'e "Geveze" (Chatty) Çağrı Döngüsü:** Tokyo'daki bir Edge Worker, tek bir sayfa oluşturmak için Frankfurt'taki API'ye ardışık 5 `fetch()` isteği atıyorsa, toplam gecikme $5 \times 240\text{ ms} = 1.2$ saniyeye çıkar. Edge ile Origin arasındaki çağrıları tek bir toplu (batch/GraphQL/BFF) isteğe indirin veya paralel çalıştırın.
- **"Kendi Yazdığını Okuyamama" (Read-Your-Own-Writes) Hatası:** Kullanıcı profil fotoğrafını günceller (Primary DB'ye yazılır) ve 100 ms sonra sayfa yenilenir (henüz senkronize olmamış Lokal Read Replica'dan okunur). Kullanıcı eski fotoğrafını görünce sistemin bozuk olduğunu düşünür. Çözüm: Yazma işleminden sonraki birkaç saniye boyunca o kullanıcıyı kısa süreli bir cookie/token ile Primary'ye yönlendirin veya kritik okumalarda `readOnly = false` kullanın.
- **Veri Yerleşimini (Data Residency) İhlal Etmek:** Küresel önbellek veya replika kurarken KVKK/GDPR kapsamındaki kişisel verileri (PII) bölge dışındaki uç sunuculara kopyalamak ağır yasal cezalara yol açar. Edge'de yalnızca anonim veya bölge-içi verileri tutun.
- **Çapraz Bölge Veri Çıkış (Egress) Faturasını Unutmak:** Ders 4'te bahsettiğimiz Yanılgı #7 burada cüzdanınızı yakar. Bulut sağlayıcıları bölgeler arası veri transferini gigabyte başına ücretlendirir; gereksiz replikasyon ve sıkıştırılmamış dev yanıtlar FinOps ekibini kapınıza getirir.

## Özet ve Altın Kurallar

- Işık hızı kodla optimize edilemez; küresel düşük gecikme için hesaplamayı ve okuma verisini **Edge Computing** ve **bölgesel replikalarla** kullanıcıya yaklaştırın.
- **Edge** katmanında kimlik doğrulama, yönlendirme, rate limiting ve önbellekleme yapın; güçlü tutarlılık (ACID) gerektiren yazmaları **Core Spring Boot** katmanında tutun.
- Spring Boot 3.4+/4.0'da `AbstractRoutingDataSource` ile okuma/yazma trafiğini ayırın, **GraalVM Native Image** ile bölgesel ölçeklenmeyi hızlandırın ve `Server-Timing` başlığıyla P99 gecikme bütçenizi şeffaf biçimde ölçün.
- Küresel mimaride yalnızca milisaniyeleri değil, **Read-Your-Own-Writes** tutarlılığını, **FinOps** veri çıkış maliyetlerini ve **KVKK/GDPR** veri yerleşimi kurallarını birlikte tasarlayın.

## Pratik Görev

1. Yukarıdaki `ServerTimingFilter` bileşenini mevcut bir Spring Boot uygulamanıza ekleyin ve bir endpoint'e istek atıp tarayıcınızın **DevTools → Network → Timing** sekmesinde `Server-Timing` kırılımının nasıl göründüğünü inceleyin.
2. Ardından şu mimari egzersizi kâğıt üzerinde (veya bir ADR dokümanında) tasarlayın: İstanbul, Londra ve Tokyo'da aktif kullanıcıları olan bir e-ticaret uygulamasının **"Ürün Detay Sayfası"** ve **"Sipariş Ödeme"** akışlarını ele alın. Hangi veri Edge/CDN'de, hangisi bölgesel Read Replica'da, hangisi Primary veritabanında durmalı? Bir kullanıcı profilini güncellediğinde "Read-Your-Own-Writes" sorununu nasıl çözeceğinizi 1 paragrafta açıklayın.

# Bölüm 13 — Ders 3: Serverless, WebAssembly (Wasm) ve Ne Zaman Kubernetes Gerekmez?

Geçen yıl danışmanlık verdiğim 4 kişilik bir SaaS girişimine girdim. Günlük aktif kullanıcı sayıları? 350. Peki altyapıları neydi? Üç ayrı bölgede çalışan Kubernetes cluster'ları, service mesh, 40 tane Helm chart, özel operatörler ve ayda 4.200 dolarlık bulut faturası! Ekibin iki kıdemli mühendisi haftanın üç gününü müşteriye özellik yazmak yerine YAML debug etmeye harcıyordu. Buna sektörde acı bir tebessümle **RDD (Resume-Driven Development — Özgeçmiş Odaklı Geliştirme)** diyoruz.

Ders 2'de Kubernetes'in ne kadar güçlü bir orkestra şefi olduğunu gördük. Ama tek bir keman çalacaksan 90 kişilik senfoni orkestrası kiralamazsın. Bu derste, Kubernetes'e hiç bulaşmadan ölçeklenmenin modern yollarını — **Serverless Konteynerleri, FaaS'ı ve Sunucu Tarafı WebAssembly'yi (Wasm)** — inceleyecek ve "Ne zaman Kubernetes *gerekmez*?" sorusuna dürüst bir mühendislik cevabı vereceğiz.

## Serverless 2027: Sadece Lambda Değil, Serverless Konteynerler

"Serverless" kelimesi çoğu insanın aklına hâlâ sadece AWS Lambda gibi FaaS (Function-as-a-Service) ürünlerini getiriyor. Oysa 2027'de kurumsal Java dünyasında asıl patlamayı **Serverless Konteynerler** (Google Cloud Run, AWS App Runner, Azure Container Apps) yaptı.

Neden mi? Çünkü Ders 1'de paketlediğin standart Spring Boot konteynerini (tercihen AOT Cache veya GraalVM Native Image ile) doğrudan veriyorsun; altyapı senin yerine TLS sertifikasını, yük dengelemeyi, otomatik ölçeklenmeyi (0'dan 1000 kopyaya) ve trafik yokken **scale-to-zero** (sıfır maliyet) işini hallediyor. Cluster güncellemesi yok, node yaması yok, `kube-proxy` derdi yok.

Event-driven (olay güdümlü) ve çok kısa süreli işler içinse FaaS (ör. AWS Lambda + **SnapStart**) hâlâ rakipsiz. SnapStart, Java 21–25 LTS uygulamalarının başlangıç anlık görüntüsünü (Firecracker microVM snapshot) önceden alıp önbelleğe koyar; böylece klasik JVM bile 200 milisaniye altında uyanır. Spring Cloud Function ile iş mantığını bulut sağlayıcısına kilitlemeden (vendor-agnostic) yazabilirsin:

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import java.math.BigDecimal;
import java.util.function.Function;

@Configuration
public class InvoiceFunctions {

    public record InvoiceRequest(String tenantId, BigDecimal amount, String currency) {}
    public record InvoiceReceipt(String receiptNo, BigDecimal tax, BigDecimal total) {}

    @Bean
    public Function<InvoiceRequest, InvoiceReceipt> calculateInvoice() {
        return req -> {
            BigDecimal tax = req.amount().multiply(new BigDecimal("0.20"));
            BigDecimal total = req.amount().add(tax);
            String receiptNo = "INV-" + req.tenantId() + "-" + System.currentTimeMillis();
            return new InvoiceReceipt(receiptNo, tax, total);
        };
    }
}
```

Aynı `Function` bean'i bugün AWS Lambda'da, yarın Cloud Run'da, öbür gün standart bir Spring Boot HTTP endpoint'i olarak sıfır kod değişikliğiyle çalışır.

## WebAssembly (Wasm) Sunucuda: Konteynerin Küçük ve Aşırı Hızlı Kardeşi

Konteynerler milisaniyelerle değil, saniyelerle ölçülür; çünkü içlerinde koca bir Linux dosya sistemi ve runtime taşırlar. Peki ya bir kodu **1 milisaniyenin altında** başlatmak, sadece 2 MB bellek tüketmek ve **mutlak bir güvenlik kum havuzunda (sandbox)** çalıştırmak istersen? İşte 2027'de sunucu ve edge tarafında rüştünü ispatlayan **WebAssembly (Wasm)** ve **WASI 0.2 (Component Model)** sahneye çıkıyor.

Wasm'ın konteynerden en büyük farkı **capability-based security** (yetki tabanlı güvenlik) modelidir. Bir Wasm modülü, sen ona açıkça izin vermedikçe diski okuyamaz, ağa çıkamaz, ortam değişkenlerini göremez.

Peki bir Java & Spring Boot mühendisi Wasm'ı nerede kullanır? İki şahane senaryoda:

1. **Edge Computing (Uç Nokta):** Kullanıcıya en yakın veri merkezinde (Cloudflare Workers, Fastly Compute, Fermyon Spin) JWT doğrulama, A/B yönlendirme veya HTTP/3 başlık manipülasyonu yapmak.
2. **Güvenli Müşteri Eklentileri (In-Process Plugin Sistemi):** Düşün ki çok kiracılı (multi-tenant) bir e-ticaret veya ERP platformun var ve kurumsal müşterilerin kendi özel indirim/vergi kurallarını yazıp sisteme yüklemek istiyor. Müşterinin yazdığı kodu kendi JVM'inde doğrudan çalıştıramazsın (`System.exit(0)` veya sonsuz döngü atabilir). İşte burada saf Java ile yazılmış **Chicory** gibi bir Wasm runtime'ını doğrudan Spring Boot servisinin içine gömersin:

```java
import com.dylibso.chicory.runtime.Instance;
import com.dylibso.chicory.wasm.Parser;
import org.springframework.stereotype.Service;

import java.nio.file.Path;

@Service
public class TenantPricingPluginService {

    public long evaluateDiscountCents(Path tenantWasmModule, long orderTotalCents) {
        // Müşterinin Rust/Go/JS ile derlediği Wasm modülünü saf JVM içinde,
        // ağ ve dosya erişimi olmadan izole çalıştır
        var module = Parser.parse(tenantWasmModule);
        var instance = Instance.builder(module).build();

        var calculateFn = instance.export("calculate_discount");
        long[] result = calculateFn.apply(orderTotalCents);
        return result[0];
    }
}
```

Ağ çağrısı yok, ekstra mikroservis yok, konteyner ayağa kaldırma maliyeti yok; ama tam izolasyon var!

> **Mühendis Notu:** Wasm, Docker ve Kubernetes'i "öldürmeyecek". Büyük, veritabanı bağlantılı, uzun soluklu iş mantığı servisleri için konteynerler hâlâ kraldır. Wasm; edge fonksiyonları, proxy filtreleri (Envoy) ve güvenilmeyen eklentiler için cerrahi bir neşterdir.

## Ne Zaman Kubernetes Gerekmez? (Dürüst Karar Rehberi)

Kubernetes bir amaç değil, **karmaşıklık bütçesiyle satın alınan bir araçtır**. Eğer ekibinde tam zamanlı en az 1–2 platform/DevOps mühendisi yoksa ve yönettiğin servis sayısı tek elin parmaklarını geçmiyorsa, Kubernetes sana hız değil, operasyonel felç getirir.

Kendi mimari kararını verirken şu akışı takip et:

```text
  Uygulaman 7/24 sabit ve yoğun trafik mi alıyor?
     |
     +-- HAYIR (Düzensiz trafik, cron, webhook, MVP)
     |      |
     |      +--> Kısa event/fonksiyon mu?  --> FaaS (Lambda SnapStart) / Edge Wasm
     |      +--> HTTP API / Spring Boot?   --> Serverless Konteyner (Cloud Run / App Runner)
     |
     +-- EVET (Yüksek, kesintisiz trafik)
            |
            +--> 1–5 servis, küçük ekip?   --> Modular Monolith (Spring Modulith) + PaaS / VM
            +--> 15+ servis, çoklu ekip,   --> KUBERNETES (Yönetilen: EKS / GKE / AKS)
                 özel ağ/GPU/state ihtiyacı?
```

Daha net görmek için dört dünyayı yan yana koyalım:

| Kriter | Serverless Konteyner | FaaS (Lambda/SnapStart) | Sunucu/Edge Wasm | Kubernetes |
| :--- | :--- | :--- | :--- | :--- |
| **Operasyonel Yük** | Çok Düşük | Çok Düşük | Çok Düşük | **Yüksek** |
| **Soğuk Başlangıç** | 100 ms – 1.5 sn | 150 – 400 ms | **< 1 ms** | Yok (Sürekli ayakta) |
| **Scale-to-Zero** | Evet | Evet | Evet | Ek araçla (KEDA) |
| **Sürekli Yüksek Trafik Maliyeti** | Orta–Yüksek | Yüksek | Düşük (CPU bazlı) | **En Düşük (Optimize)** |
| **İdeal Senaryo** | Çoğu web API ve MVP | Event işleme, kuyruk | Edge, eklenti sandbox | Büyük ölçekli çoklu ekip |

> **Altın Kural:** Başlangıçta **Spring Modulith** ile temiz bir modüler monolit yazıp Serverless Konteyner veya tek bir yönetilen PaaS üzerinde koşmak ayıp değil, üst düzey kıdemli mühendisliktir. Kubernetes'e "belki bir gün büyürüz" diye değil, mevcut altyapının sınırlarına gerçekten çarptığında geç.

## Sık Yapılan Hatalar ve Tuzaklar

- **Yüksek ve sabit trafikte FaaS kullanmak:** Saniyede 5.000 istek alan bir API'yi Lambda'da çalıştırmak, aynı işi yapacak birkaç konteynerin 4–5 katı fatura çıkarır (bunu Ders 5 FinOps'ta rakamlarla göreceğiz).
- **Veritabanı bağlantı havuzu (Connection Pool) patlaması:** Serverless aniden 500 kopyaya ölçeklendiğinde her kopya PostgreSQL'e 10 bağlantı açarsa 5.000 bağlantı ile veritabanını saniyeler içinde kilitlersin. Serverless ile RDBMS arasına mutlaka bir connection pooler (PgBouncer / RDS Proxy) koy.
- **Scale-to-zero tuzağı:** Müşteriyle yüz yüze kritik bir ödeme API'sinde `min-instances: 0` bırakmak, sabah ilk gelen müşteriye 3 saniyelik soğuk başlangıç yaşatır. Kritik servislerde `min-instances: 1` tut.
- **State'i (durumu) konteyner belleğinde saklamak:** Serverless kopyaları her an ölebilir. Oturum (session), önbellek veya geçici dosyaları asla lokal diskte/RAM'de tutma; Redis veya Object Storage (S3) kullan.

## Özet ve Altın Kurallar

- **Kubernetes varsayılan seçim değildir:** Küçük ekiplerde ve erken aşama ürünlerde Kubernetes operasyonel vergi yaratır; önce Serverless Konteyner veya PaaS düşün.
- **Serverless Konteynerler Java için en zahmetsiz yoldur:** Ders 1'de öğrendiğin AOT Cache veya GraalVM Native imajını ver, altyapıyı buluta bırak.
- **Wasm, güvenli ve milisaniye altı izolasyon sunar:** Edge mantığı ve çok kiracılı uygulamalarda müşteri eklentilerini JVM içinde güvenle çalıştırmak için birebirdir.
- **Mimariyi özgeçmişine göre değil, trafiğine ve ekip boyutuna göre seç.**

## Pratik Görev

Şu senaryoyu bir mimar gözüyle değerlendir ve 1 sayfalık kısa bir **Mimari Karar Kaydı (ADR — Architecture Decision Record)** yaz:

> *"6 kişilik bir mühendislik ekibiyle Türkiye'de yeni bir B2B e-fatura ve finans platformu kuruyorsunuz. İlk yıl hedefi: 2.000 şirket, hafta içi 09:00–18:00 yoğun trafik, gece ve hafta sonu neredeyse sıfır trafik. Ay sonlarında ise fatura kesimi için 10 kat ani yük artışı oluyor. Ayrıca müşterilerin kendi özel muhasebe kurallarını sisteme tanımlaması gerekiyor."*

ADR'ında şu sorulara net cevap ver:
1. Ana uygulamayı Kubernetes'e mi yoksa Serverless Konteyner'e mi koyarsın? Neden?
2. Ay sonu fatura PDF üretimi için hangi çalışma modelini seçersin (FaaS, Kuyruk + Worker, Native Image)?
3. Müşteri kurallarını güvenli çalıştırmak için Wasm kullanır mısın?
4. PostgreSQL bağlantı havuzu patlamasını nasıl önlersin?

Hangi platformu seçersen seç — ister Kubernetes ister Serverless — altyapıyı konsoldan tıklayarak kurmak yasaktır! Ders 4'te tüm bulut altyapımızı kodla yönetmeyi: **Infrastructure as Code (Terraform, OpenTofu ve Pulumi)** öğreneceğiz.

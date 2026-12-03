# Bölüm 26 — Ders 1: 'Bilet Kapatan' Değil, Problem Çözen Mühendis Olmak

Bir Pazartesi sabahı Jira tahtanda şu bileti görüyorsun: **`OPS-4821: Sipariş listesine CSV dışa aktarma butonu ekle.`** Açıklama iki satır. Tasarım basit. Kahveni yudumluyorsun, "temiz iş" diyorsun ve işe koyuluyorsun. Spring Boot tarafında Virtual Threads destekli streaming bir endpoint yazıyorsun, 100.000 satırı belleği patlatmadan diske akıtıyorsun, birim testlerini geçiyorsun, PR'ı merge edip bileti **Done** sütununa sürüklerken içini o tanıdık dopamin kaplıyor.

İki hafta sonra meraktan telemetri panosuna bakıyorsun. Butona toplam **3 kez** tıklanmış — ikisi zaten senin staging testlerin.

Ne oldu? Operasyon ekibinden biriyle 5 dakikalık bir kahve molası verdiğinde gerçek ortaya çıkıyor: Kimse Excel'de veri analizi yapmak istemiyordu. Operasyon ekibi, ödeme ağ geçidinde takılı kalan siparişleri bulabilmek için tüm listeyi dışa aktarıp Excel'de `Ctrl+F` yapmayı planlamıştı; çünkü mevcut yönetim panelindeki arama kutusu "ödeme hatası kodu" ile filtreleme yapmıyordu! Sen üç gün boyunca harika bir CSV motoru yazdın ama gerçek problemi çözmedin. Operasyon ekibi ise hâlâ veritabanından manuel sorgu dileniyor.

İşte **Ürün Odaklı Mühendislik (Product Engineering)** tam bu kırılma noktasında başlar.

## 2027'de 'Bilet Kapatan' Mühendis Neden Tehlikede?

2020'lerin başında "bana net spec verin, ben tertemiz kodunu yazayım" yaklaşımı bir kariyer stratejisi olarak iş görüyordu. 2027 yılında ise bu yaklaşım doğrudan bir kariyer riski. Neden mi? Çünkü **Agentic Coding** araçları, iyi tanımlanmış bir Jira biletini okuyup Spring Boot controller'ı, servisi, Testcontainers entegrasyon testini ve migration dosyasını senin kahven soğumadan üretebiliyor.

Eğer bir mühendisin tek katma değeri "bileti koda çevirmek" ise, artık saniyede yüzlerce token üreten ajanlarla aynı kulvarda yarışıyor demektir. Yapay zekâ kod yazma maliyetini sıfıra yaklaştırırken, **doğru problemi seçme ve doğru şeyi inşa etme** değerini tavan yaptırdı.

Bu farkı netleştirmek için iki yaklaşımı yan yana koyalım:

| Boyut | Bilet Kapatan Mühendis (Feature Factory) | Problem Çözen Mühendis (Product Engineer) |
| :--- | :--- | :--- |
| **İşe Başlama Refleksi** | "Kabul kriterleri net mi? Hangi endpoint'i yazayım?" | "Bu özelliğe kimin, neden ihtiyacı var? Başarıyı nasıl ölçeceğiz?" |
| **Başarı Kriteri (Done)** | PR merge edildi, pipeline yeşil, bilet kapandı (**Output**). | Kullanıcının sorunu çözüldü, iş metriği kıpırdadı (**Outcome**). |
| **Belirsizlik Karşısında** | Bileti PM'e geri atar: "Eksik analiz, netleşince alırım." | PM ve kullanıcıyla 15 dakika konuşur, belirsizliği birlikte çözer. |
| **Teknik Kararlar** | En havalı mimariyi veya en kolay yamayı seçer. | İş değerine göre en yalın, ölçülebilir ve geri dönülebilir çözümü seçer. |
| **AI Çağında Konumu** | Ajanlarla doğrudan rekabet halindedir (emtialaşır). | Ajanları orkestre eder; problemi tanımlar, sonucu sahiplenir. |

> **Altın Kural:** Kullanıcılar —ve çoğu zaman paydaşlar— sana yaşadıkları problemi değil, kendi kafalarında kurdukları çözümü sipariş eder. Senin işin siparişi garson gibi mutfağa iletmek değil, hekim gibi semptomun altındaki teşhisi koymaktır.

## İsteğin Arkasındaki Gerçek Problemi Kazmak

Bir bileti aldığında hemen IDE'yi açmak yerine, zihninde kısa bir **keşif filtresinden** geçir. Bu süreç saatler süren toplantılar gerektirmez; çoğu zaman Slack'te sorulacak iki zeki soru veya 10 dakikalık bir ekran paylaşımı haftalarca boşa yazılacak kodu kurtarır.

```text
  [Ham İstek / Bilet]
  "CSV Export ekle"
          │
          ▼
  ┌────────────────────────────────────────────┐
  │ 1. "Bu çıktıyla ne yapacaksınız?"          │
  │ 2. "Şu an bu işi nasıl hallediyorsunuz?"   │
  │ 3. "Bunu yapmazsak ne kaybederiz?"         │
  └────────────────────────────────────────────┘
          │
          ▼
  [Gerçek Problem]
  "Ödeme hatasına düşen siparişleri bulamıyoruz"
          │
          ▼
  [Yüksek Etkili, Düşük Maliyetli Çözüm]
  Arama paneline 'paymentErrorCode' filtresi + hızlı aksiyon
          │
          ▼
  [Ölçülebilir Sonuç (Outcome)]
  Takılı sipariş çözüm süresi: 14 dk -> 45 sn
```

Burada kritik nokta **tonlama**dır. Problem sorgularken "Bu bilet saçma, bunu yapmam" diyen ukala mühendis olmak yerine; *"CSV export'u yapabiliriz ama 3 gün sürer. Eğer asıl amaç hatalı ödemeleri yakalamaksa, arama ekranına hata kodu filtresi eklemem yarım gün sürer ve işinizi doğrudan hızlandırır. Hangisi acınızı daha iyi dindirir?"* diyen mühendis ol. Hiçbir Ürün Yöneticisi (PM) daha az maliyetle daha büyük etki yaratan bir teklife hayır demez.

## Kodu Sadece 'Çalışsın' Diye Değil, Etkiyi Ölçsün Diye Yazmak

Ürün odaklı mühendislik sadece "soft skill" ve güzel sorular sormaktan ibaret değildir; **doğrudan yazdığın kodun mimarisine yansır.** Bir problemi gerçekten çözdüğünü nereden bileceksin? Hislerinle değil, **iş telemetrisi (business telemetry)** ile.

Klasik bir backend servisi genellikle sadece teknik metrikler üretir: HTTP 200 oranı, p99 gecikmesi, JVM bellek kullanımı. Bunlar sistemin *hayatta* olduğunu gösterir ama *işe yaradığını* göstermez. Modern Java (21–25) ve Spring Boot 3.4+/4.0 ekosisteminde **Micrometer + OpenTelemetry** kullanarak, yazdığın her kritik akışa doğrudan ürün sonucunu ölçen sinyaller gömebilirsin.

Yukarıdaki hikâyeye dönelim. CSV export yerine ödeme hatasına göre hızlı filtreleme ve tek tıkla yeniden deneme akışı yazdık. Şimdi bu çözümün operasyon ekibinin işini gerçekten hızlandırıp hızlandırmadığını kodun içinden nasıl ölçtüğümüze bakalım:

```java
package com.bible.order.investigation;

import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Timer;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.time.Instant;
import java.util.List;

// 1. Domain niyetini açıkça ifade eden Sealed hiyerarşisi (Java 21+)
public sealed interface InvestigationOutcome permits
        InvestigationOutcome.ResolvedByFilter,
        InvestigationOutcome.EscalatedToSupport,
        InvestigationOutcome.FallbackToManualExport {

    record ResolvedByFilter(String errorCode, Duration resolutionTime) implements InvestigationOutcome {}
    record EscalatedToSupport(String reason) implements InvestigationOutcome {}
    record FallbackToManualExport(int rowCount) implements InvestigationOutcome {}
}

@Service
public class OrderInvestigationService {

    private final OrderRepository orderRepository;
    private final MeterRegistry meterRegistry;

    public OrderInvestigationService(OrderRepository orderRepository, MeterRegistry meterRegistry) {
        this.orderRepository = orderRepository;
        this.meterRegistry = meterRegistry;
    }

    public List<OrderSummary> findStuckOrders(String paymentErrorCode, Instant openedAt) {
        var orders = orderRepository.findByPaymentErrorCode(paymentErrorCode);
        // Sadece "API çağrıldı" değil, hangi iş problemi için sonuç döndü?
        meterRegistry.counter("product.order_investigation.search",
                "error_code", paymentErrorCode,
                "has_results", String.valueOf(!orders.isEmpty())
        ).increment();
        return orders;
    }

    public void recordOutcome(InvestigationOutcome outcome) {
        // Pattern Matching ile her iş sonucunu ayrı ürün metriğine dönüştür
        switch (outcome) {
            case InvestigationOutcome.ResolvedByFilter(var code, var duration) -> {
                Timer.builder("product.order_investigation.resolution_time")
                        .description("Takılı siparişin yeni filtre ile çözülme süresi")
                        .tag("error_code", code)
                        .register(meterRegistry)
                        .record(duration);
            }
            case InvestigationOutcome.EscalatedToSupport(var reason) ->
                meterRegistry.counter("product.order_investigation.escalated", "reason", reason).increment();

            case InvestigationOutcome.FallbackToManualExport(var rowCount) ->
                // Eğer hâlâ manuel export'a kaçış varsa, hipotezimiz tam tutmamış demektir!
                meterRegistry.counter("product.order_investigation.fallback_export",
                        "bucket", rowCount > 1000 ? "large" : "small"
                ).increment();
        }
    }
}
```

Bu kodda dikkatini çeken şeye bak: `FallbackToManualExport` dalı! Ürün odaklı bir mühendis sadece mutlu yolu ölçmez; kullanıcının eski alışkanlığına (veya geçici çözüme) kaçıp kaçmadığını da ölçer. Bir hafta sonra Grafana panosunda `fallback_export` sayacının sıfıra indiğini ve `resolution_time` medyanının 14 dakikadan 45 saniyeye düştüğünü gördüğünde, işte o zaman gerçekten **"Done"** diyebilirsin.

> **Mühendis Notu:** Bir özelliğin canlıya (production) alınması işin bittiği an değil, hipotezinin gerçek dünyayla temas ettiği ilk andır. Canlıya çıktıktan 7 gün sonra yazdığın özelliğin metriklerine bakmıyorsan, sadece kod üretiyorsun; değer üretmiyorsun.

## Sık Yapılan Hatalar ve Tuzaklar

Problem çözen mühendis olma yolunda iyi niyetle düşülen üç klasik tuzak vardır:

1. **Her Bileti Felsefi Tartışmaya Çevirmek (Analiz Felci):** Ürün odaklı olmak, 2 satırlık metin düzeltmesi için 1 saatlik "Kullanıcı yolculuğumuzun özü nedir?" toplantısı açmak değildir. Sorgulama enerjini riski ve maliyeti yüksek (örneğin 2+ gün sürecek veya mimari etki yaratacak) işlere sakla.
2. **PM'in Rolünü Gasp Etmek:** Problemi sorgulamak ve alternatif önermek senin işin; ama ürün stratejisinin son karar vericisiyle sürekli güç savaşına girmek değil. Verini ve önerini masaya koy, tartış, karar verildiğinde ise **"disagree and commit"** (katılmasan da sahiplen) ilkesiyle en iyi şekilde uygula.
3. **Altın Kaplama Mühendislik (Gold-Plating):** Gerçek problemi bulduktan sonra "hazır el atmışken genel amaçlı bir rule-engine yazayım" tuzağına düşmek. Problemi doğrulamadan karmaşık soyutlamalar kurmak, henüz kanıtlanmamış bir hipoteze yüksek faizli teknik borç almaktır. (Bunu Ders 3'te MVP ve kapsam yönetimi bağlamında derinlemesine inceleyeceğiz.)

## Özet ve Altın Kurallar

- **Çıktı (Output) değil, Sonuç (Outcome) sahiplen:** Kapattığın bilet sayısı değil, çözdüğün kullanıcı acısı kıdemini belirler.
- **2027'nin gerçekliği:** Kod yazmak yapay zekâ ajanlarıyla hızlandı; doğru problemi çerçevelemek ise mühendisin en güçlü kalesi haline geldi.
- **Koda geçmeden 5 dakika dur:** "Kullanıcı bununla ne başarmak istiyor?" sorusu, yanlış özelliği mükemmel yazmaktan çok daha değerlidir.
- **İş telemetrisi yaz:** Servisin sadece teknik sağlığını değil, özelliğin gerçek kullanımını ve başarısızlık/kaçış sinyallerini de Micrometer/OpenTelemetry ile ölç.
- **Deploy sonrası geri dönüp bak:** Canlıya aldığın her önemli özelliğe 1 hafta sonra geri dön; veri sana yanıldığını söylüyorsa gurur yapma, öğren ve düzelt.

## Pratik Görev

Mevcut sprintindeki (veya son kapattığın) bir bileti seç. Eğer şu an elinde uygun bir bilet yoksa şu senaryoyu kullan: **`BILL-904: Müşteri paneline son 12 ayın faturalarını tek seferde ZIP olarak indirme butonu ekle.`**

1. **Problem Çerçeveleme:** Bu isteğin arkasındaki olası gerçek kullanıcı problemini tek cümleyle yaz ve bunu doğrulamak için PM'e veya bir müşteriye soracağın **3 net keşif sorusu** hazırla.
2. **Alternatif Öneri:** 3 günlük ZIP arşivi üretme servisi yerine, aynı problemi yarım günde çözebilecek daha yalın bir alternatif öner (örneğin muhasebe e-postasına otomatik aylık PDF gönderimi).
3. **Başarı Metriği ve Kod:** Bu çözümün gerçekten işe yaradığını kanıtlayacak **1 ana iş metriği** ve **1 kaçış (fallback) metriği** tanımla; ardından yukarıdaki `OrderInvestigationService` örneğine benzer şekilde Spring Boot + Micrometer kullanarak bu iki metriği kaydeden küçük bir Java `record` + servis metodu yaz.

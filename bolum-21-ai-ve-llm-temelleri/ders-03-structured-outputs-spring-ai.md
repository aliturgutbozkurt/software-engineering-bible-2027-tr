# Bölüm 21 — Ders 3: Yapılandırılmış Çıktılar, Tool Calling ve Spring AI ile Determinizm

Bir zamanlar her backend ekibinin yaşadığı o klasik cuma akşamı vakasını hatırlayın: Geliştirici prompt'un sonuna büyük harflerle `"LÜTFEN SADECE GEÇERLİ JSON DÖN, BAŞINA VE SONUNA HİÇBİR AÇIKLAMA VEYA MARKDOWN EKLEME!"` yazar. Test ortamında 20 istek sorunsuz geçer. Cuma 18:05'te canlıya çıkılır ve model bir anda aşırı kibar bir gününe denk gelir: *"Elbette! İşte talep ettiğiniz JSON çıktısı:"* — ve ardından gelen ` ```json ` bloğu yüzünden Jackson `JsonParseException` fırlatarak 4.000 isteği bir dakikada yere serer.

Bir LLM'e "lütfen JSON dön" demek bir yazılım sözleşmesi değildir; olsa olsa iyi niyet temennisidir. 2027'nin modern Java ve Spring AI dünyasında olasılıksal bir dil modeline regex ile yalvarmayız. Onu **Structured Outputs (Yapılandırılmış Çıktılar)**, **Tool Calling** ve Java'nın güçlü tip sistemiyle deterministik sınırların içine hapsederiz.

## 1. "Lütfen JSON Dön" Devri Bitti: Constrained Decoding

Ders 1'de Transformer'ın her adımda sözlükteki tüm token'lar için bir olasılık dağılımı ürettiğini görmüştük. Modern LLM API'leri ve yerel inference motorları **Structured Outputs** modunda çalışırken **Constrained Decoding (Kısıtlı Çözümleme)** tekniğini kullanır.

Sistem, sizin verdiğiniz JSON Schema'yı bir sonlu durum makinesine (FSM) dönüştürür. Model bir sonraki token'ı seçerken, o şemaya uymayan tüm token'ların olasılığı anında **sıfıra maskelenir**. Yani model istese bile `"Elbette!"` yazamaz, kapanmamış parantez bırakamaz veya `enum` dışına çıkamaz. Sonuç: **%100 sözdizimsel (syntactic) geçerlilik.**

Spring AI, bir Java `record` sınıfından otomatik olarak JSON Schema üretir, bunu modele iletir ve dönen yanıtı doğrudan tip güvenli Java nesnesine deserialize eder. Üstelik bunu tek bir `.entity(MyRecord.class)` çağrısıyla yapar.

## 2. Tool Calling: LLM'e Kontrollü Eller ve Gözler Vermek

Model sadece metin üretmekle kalmayıp canlı sipariş durumuna bakmak veya kargo takibi yapmak istediğinde devreye **Tool Calling (Function Calling)** girer. Burada kritik bir mimari gerçeği netleştirelim: **LLM sizin Java metodunuzu veya veritabanınızı asla doğrudan çalıştırmaz.**

Model yalnızca "Elimdeki araç listesinden `getOrderStatus` fonksiyonunu `{"orderNo": "ORD-9042"}` parametresiyle çağırman gerekiyor" şeklinde yapılandırılmış bir niyet (intent) üretir. Gerçek çalıştırmayı, yetkilendirmeyi ve hata yönetimini sizin Spring Boot uygulamanız yapar:

```text
  [Spring Boot Servisi]                    [LLM Sağlayıcı]                  [ERP / PostgreSQL]
            │                                     │                                 │
            │ 1. Prompt + @Tool Şemaları          │                                 │
            ├────────────────────────────────────►│                                 │
            │                                     │                                 │
            │ 2. ToolCall İsteği:                 │                                 │
            │    getOrderStatus("ORD-9042")       │                                 │
            │◄────────────────────────────────────┤                                 │
            │                                     │                                 │
            │ 3. Yetki Kontrolü + Metot Çağrısı   │                                 │
            ├──────────────────────────────────────────────────────────────────────►│
            │ 4. Gerçek Veri: {status: "SHIPPED"} │                                 │
            │◄──────────────────────────────────────────────────────────────────────┤
            │                                     │                                 │
            │ 5. Tool Sonucunu Bağlama Ekle       │                                 │
            ├────────────────────────────────────►│                                 │
            │ 6. Nihai Yapılandırılmış Çıktı      │                                 │
            │◄────────────────────────────────────┤                                 │
```

Uygulamanızın içindeki yerel metotları `@Tool` ile bağlarken, farklı mikroservisler veya harici sistemler arasındaki araç paylaşımı 2027'de **MCP (Model Context Protocol)** standardıyla çözülür; böylece her servis için özel yapıştırıcı kod yazma derdi ortadan kalkar.

> **Altın Kural:** Okuma yapan (`read-only`) araçlarla veri değiştiren (`mutating`) araçları asla aynı güven seviyesinde tutmayın. İade başlatma, kayıt silme veya e-posta gönderme gibi yan etkili araçlarda **idempotency key**, tutar üst limiti, Spring Security yetki doğrulaması ve yüksek riskli işlemlerde **Human-in-the-Loop (insan onayı)** zorunlu olmalıdır.

## 3. Java 25 ve Spring AI ile Tip Güvenli Çıktı ve `@Tool` Örneği

Ders 2'de kurduğumuz temiz bağlam disiplinini şimdi tip güvenli bir karar motoruna dönüştürelim. Aşağıdaki örnekte Spring AI'ın `@Tool` anotasyonları, Java `record` + `enum` sözleşmesi ve düşük `temperature` ayarı bir arada çalışıyor:

```java
package com.bible.ai.structured;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.prompt.ChatOptions;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;

@Component
public class OrderLookupTools {

    private final OrderRepository orderRepository;

    public OrderLookupTools(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Tool(description = "Verilen sipariş numarasına ait güncel teslimat ve tutar bilgisini getirir.")
    public OrderSnapshot getOrderStatus(
            @ToolParam(description = "ORD- ile başlayan sipariş numarası") String orderNo) {
        return orderRepository.findSnapshotForCurrentTenant(orderNo)
                .orElse(OrderSnapshot.notFound(orderNo));
    }

    public record OrderSnapshot(String orderNo, String status, BigDecimal totalAmount, boolean found) {
        static OrderSnapshot notFound(String orderNo) {
            return new OrderSnapshot(orderNo, "NOT_FOUND", BigDecimal.ZERO, false);
        }
    }
}

@Service
public class DeterministicTriageService {

    private final ChatClient chatClient;
    private final OrderLookupTools orderLookupTools;

    public DeterministicTriageService(ChatClient.Builder builder, OrderLookupTools orderLookupTools) {
        this.chatClient = builder.build();
        this.orderLookupTools = orderLookupTools;
    }

    public TriageDecision classifyTicket(String customerMessage) {
        TriageDecision decision = chatClient.prompt()
                .options(ChatOptions.builder()
                        .temperature(0.0) // Olasılıksal sapmayı en aza indir
                        .build())
                .system("""
                        Sen bir e-ticaret destek triyaj motorusun.
                        Gerekirse getOrderStatus aracını kullanarak siparişi doğrula.
                        Tahmin yürütme; sadece araçtan dönen gerçek verilere dayan.
                        """)
                .user(customerMessage)
                .tools(orderLookupTools)
                .call()
                .entity(TriageDecision.class);

        // Sözdizimsel geçerlilik yetmez; domain kurallarını Java'da doğrula
        if (decision == null || decision.confidence() < 0.70) {
            return TriageDecision.escalateToHuman("Düşük güven skoru");
        }
        return decision;
    }

    public enum Action { AUTO_REPLY, REFUND_REVIEW, HUMAN_ESCALATION }
    public enum Priority { LOW, MEDIUM, HIGH }

    public record TriageDecision(
            String orderNo,
            Action recommendedAction,
            Priority priority,
            double confidence,
            String shortReason) {

        static TriageDecision escalateToHuman(String reason) {
            return new TriageDecision(null, Action.HUMAN_ESCALATION, Priority.HIGH, 0.0, reason);
        }
    }
}
```

Buradaki kritik nokta şudur: Model `TriageDecision` record'unu doldurur, ancak son sözü yine **deterministik Java kodu** söyler. Güven skoru eşik değerinin altındaysa sistem otomatik aksiyon almak yerine kaydı güvenli biçimde insan operatöre devreder.

## 4. Olasılıksal Motoru Deterministik Sistemin İçine Hapsetmek

2027'de olgunlaşan AI mühendisliğinin temel mimari prensibi **"Sandviç Deseni"**dir: Deterministik Java kodu başlar (yetkilendirme + bağlam hazırlığı) → Olasılıksal LLM muhakeme yapar → Deterministik Java kodu bitirir (doğrulama + iş kuralı + veritabanı işlemi).

| Sorumluluk Alanı | LLM'e Bırakılmalı mı? | Doğru Sahibi |
| :--- | :--- | :--- |
| Serbest metinden niyet ve varlık (entity) çıkarma | **Evet** | LLM + Structured Outputs |
| Hangi bilgi aracının çağrılacağına karar verme | **Evet** | LLM + `@Tool` / MCP |
| KDV, indirim, kur ve bakiye hesaplamaları | **Asla** | Java (`BigDecimal`) |
| Kullanıcının bu siparişe erişim yetkisi var mı? | **Asla** | Spring Security + Tenant Filtresi |
| Ödeme/iade transaction'ı ve idempotency garantisi | **Asla** | Spring `@Transactional` + PostgreSQL |

> **Mühendis Notu:** `temperature = 0.0` ayarlamak çıktıyı büyük ölçüde tutarlı hale getirir, ancak **%100 matematiksel determinizm garanti etmez**. GPU üzerindeki paralel kayan nokta (floating-point) toplama sırası ve MoE (*Mixture of Experts*) yönlendirme farkları nedeniyle aynı prompt milimetrik sapmalar üretebilir. Bu yüzden finansal veya regülasyona tabi iş kurallarını asla tek başına LLM çıktısına bağlamayın.

## Gerçek Hayatta Ne Zaman Patlar?

- **Araç Zehirlenmesi (Tool Bloat):** Tek bir `ChatClient` çağrısına 50–60 tane `@Tool` bağlamak. Hem her istekte binlerce token araç şeması yüzünden çöpe gider hem de model birbirine benzeyen metotlar arasında kaybolup yanlış aracı çağırır. Bir çağrıda aktif araç sayısını ideal olarak 5–15 aralığında tutun.
- **Sonsuz Araç Döngüsü:** Araç hata döndüğünde (ör. 503 Timeout) model aynı çağrıyı art arda tekrarlayabilir. Araç metotlarınızda ham stack trace yerine *"Sipariş servisi geçici olarak erişilemiyor, kullanıcıya sonra denemesini söyle"* gibi net bir mesaj dönün ve maksimum iterasyon sınırını mutlaka koyun.
- **Şema Doğru, İçerik Halüsinasyon:** Constrained Decoding, `orderNo` alanının `String` olmasını garanti eder ama o siparişin gerçekten var olduğunu garanti etmez. Modelin döndürdüğü tüm ID ve referansları aksiyon almadan önce veritabanınızda doğrulayın.
- **Çok Derin ve Karmaşık JSON Şemaları:** İç içe 5 katmanlı, onlarca opsiyonel alan içeren dev şemalar modelin akıl yürütme kalitesini düşürür. Şemalarınızı düz (flat), kısa ve net alan adlarıyla tasarlayın.

## Özet ve Altın Kurallar

- **Regex Değil, Sözleşme Kullanın:** Yapılandırılmış veri için prompt'ta yalvarmak yerine Constrained Decoding destekli Structured Outputs (`.entity(...)`) kullanın.
- **LLM Karar Verir, Java Uygular:** Tool Calling'de modeli sadece niyet üretici olarak görün; yetkilendirme, hesaplama ve veritabanı yazma kontrolü her zaman Spring Boot tarafında kalmalıdır.
- **Sözdizimi ≠ İş Kuralı:** Geçerli bir JSON nesnesi iş mantığı açısından hâlâ hatalı olabilir; her yapılandırılmış çıktıyı Java tarafında doğrulama ve fallback kurallarıyla sarın.
- **Araçları Az ve Net Tutun:** Her `@Tool` ve `@ToolParam` açıklaması aslında modelin okuduğu bir API dokümantasyonudur; ne kadar açık ve sade olursa araç seçimi o kadar isabetli olur.

## Pratik Görev

Spring Boot ve Spring AI kullanarak bir **Fatura İtiraz Triyaj Servisi** yazın:
1. Sadece okuma yapan iki `@Tool` metodu tanımlayın: `getInvoiceDetails(invoiceId)` ve `getCustomerSegment(customerId)`.
2. Modelin çıktısını `InvoiceTriageResult(String invoiceId, DisputedCategory category, boolean requiresManualAudit, String justification)` şeklinde bir Java `record`'una bağlayın.
3. `temperature(0.0)` kullanın ve modelden dönen `invoiceId` değerinin gerçekten veritabanında mevcut olduğunu doğrulayan bir guard katmanı ekleyin. Var olmayan bir fatura numarasıyla gelen itirazda servisinizin halüsinasyon yerine kontrollü bir fallback döndüğünü JUnit 5 testiyle kanıtlayın. Ders 4'te bu servisleri hangi modelle, hangi maliyet-gecikme dengesinde çalıştıracağımızı inceleyeceğiz.

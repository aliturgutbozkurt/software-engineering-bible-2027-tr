# Bölüm 21 — Ders 1: Transformer, Token, Context Window ve Attention'ı Sezgisel Anlamak

Geçen yıl bir fintech ekibinde canlıya alınan müşteri destek asistanı, daha ilk haftasında aylık AI bütçesini dört kat aştı. Üstelik işin can sıkıcı tarafı sadece fatura değildi: Müşteriler uzun Türkçe fatura itirazları yazdığında model, metnin tam ortasındaki IBAN ve işlem numarasını görmezden gelip kibarca saçmalamaya başlıyordu. Ekip haftalarca "Acaba prompt'a *lütfen dikkatli ol* mu eklesek?" diye tartıştı. Oysa sorun ne prompt'un nezaketi ne de modelin zekâsıydı. Ekip, bir LLM'i sihirli bir REST endpoint'i gibi kullanıp altında çalışan **Token**, **Context Window** ve **Attention** mekaniklerini tamamen ıskalamıştı.

Bir Java mühendisinin Garbage Collector'ı veya JVM Heap'ini bilmeden bellek sızıntısı çözmeye çalışması ne kadar naifse, LLM mimarisini sezgisel olarak anlamadan üretim ortamında AI sistemi kurmak da o kadar risklidir. Bu derste lineer cebir boğuntusuna girmeden, bir Staff Engineer gözüyle "Bu makinelerin kaputunun altında gerçekten ne dönüyor ve bu benim yazdığım Spring Boot servisini nasıl etkiliyor?" sorusuna net cevaplar vereceğiz.

## 1. Token: LLM'in Dünya Görüşü Kelime Değil, Parçacıktır

İnsanlar metni kelimelerle okur; LLM'ler ise **token** adı verilen alt-kelime (subword) parçacıklarıyla. Bir metin modele ulaşmadan önce **Tokenizer** (genellikle BPE — *Byte Pair Encoding* türevi) tarafından parçalanır ve her parçaya sözlükteki tam sayı ID'si atanır.

İngilizcede sık kullanılan kelimeler çoğu zaman tek bir token'dır (`"spring"` → 1 token). Ancak Türkçe sondan eklemeli bir dil olduğu için aynı anlamı ifade etmek çok daha fazla token tüketir. Örneğin `"faturalandırılmamış"` kelimesi tek bir kavramdır ama tokenizer onu `["fatura", "land", "ır", "ılmam", "ış"]` şeklinde 4–5 parçaya bölebilir. Üstüne bir de okunaklı olsun diye girintilenmiş (pretty-printed) JSON payload'ları eklerseniz, görünmez boşluklar ve süslü parantezler faturanızı sessizce şişirir.

| Girdi Tipi | Örnek Metin | Yaklaşık Token Sayısı | Üretim Etkisi |
| :--- | :--- | :--- | :--- |
| İngilizce Düz Metin | `"Payment failed due to insufficient funds"` | ~7 token | En verimli oran (~1.3 token/kelime) |
| Türkçe Düz Metin | `"Yetersiz bakiye nedeniyle ödeme başarısız oldu"` | ~14–16 token | İngilizceye göre ~2x maliyet ve gecikme |
| Girintili JSON | `{\n  "status": "FAILED",\n  "code": 402\n}` | ~18–22 token | Gereksiz whitespace ve tırnak vergisi |
| Sıkıştırılmış Metin | `status=FAILED code=402` | ~7–8 token | Token bütçesinde %50+ tasarruf |

> **Mühendis Notu:** LLM API'leri sizi kelime veya karakter sayısına göre değil, **girdi (input) + çıktı (output) token** sayısına göre faturalandırır ve çıktı token'ları genellikle girdi token'larından 3 ila 5 kat daha pahalıdır. Türkçe ağırlıklı bir sistemde kapasite planlaması yaparken İngilizce benchmark'ları baz almak, doğrudan FinOps sürprizlerine davetiye çıkarmaktır.

## 2. Transformer ve Attention: "Bir Sonraki Token'ı Tahmin Et" Motoru

2017'de hayatımıza giren ve 2027'de hâlâ neredeyse tüm modern LLM'lerin omurgasını oluşturan **Transformer** mimarisi, özünde tek bir işi olağanüstü iyi yapar: *Verilen token dizisinden sonra gelmesi en olası bir sonraki token'ı tahmin etmek.*

Peki model, "Bankaya gittim, kredi çektim" cümlesindeki `"banka"` ile "Parktaki banka oturdum" cümlesindeki `"banka"` arasındaki farkı nasıl anlıyor? Cevap: **Self-Attention (Öz-Dikkat)**.

Attention mekanizmasını bir backend mühendisinin en iyi bildiği şeye, yani **esnek bir HashMap / veritabanı sorgusuna** benzetebilirsiniz. Cümledeki her token üç vektör üretir:
- **Query (Q):** "Ben şu an hangi bağlamı arıyorum?"
- **Key (K):** "Bende hangi tür bilgi var?"
- **Value (V):** "Eğer bana odaklanırsan sana vereceğim asıl anlam budur."

Her token'ın Query'si, cümledeki diğer tüm token'ların Key'leriyle karşılaştırılır. `"kredi"` kelimesi `"banka"` ile yüksek bir uyum skoru üretir; `"park"` ise başka bir anlamı öne çıkarır. Böylece model, kelimenin sözlük anlamını değil, **o anki bağlamdaki anlamını** dinamik olarak inşa eder.

```text
[Kullanıcı Metni]
       │
       ▼
  (Tokenizer) ──► [15496, 8421, 319, ...]  (Token ID Dizisi)
       │
       ▼
  (Embedding) ──► Anlam uzayında sayısal vektörler
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  Transformer Katmanları (N kez tekrarlanır)              │
│   ├─ Self-Attention (Q, K, V): Hangi token kime bakıyor? │
│   ├─ KV Cache: Önceki token'ların K/V hesaplarını sakla  │
│   └─ Feed-Forward Network: Bilgiyi işle ve zenginleştir  │
└──────────────────────────────────────────────────────────┘
       │
       ▼
  (Olasılık Dağılımı + Temperature / Top-P)
       │
       ▼
  [Bir Sonraki Token] ──► (Üretilen token sona eklenir, döngü başa döner)
```

Bu mimarinin üretim performansına iki kritik yansıması vardır:
1. **Prefill (TTFT — Time To First Token):** Girdiğiniz tüm prompt GPU'da paralel işlenir. Prompt ne kadar uzunsa ilk harfin ekrana düşme süresi o kadar artar.
2. **Decode (TPOT — Time Per Output Token):** Model cevabı token token, sırayla üretir. Her yeni token için geçmişi baştan hesaplamamak adına GPU belleğinde **KV Cache** tutulur. Uzun context'lerde asıl darboğaz işlem gücü değil, GPU VRAM bant genişliğidir.

## 3. Context Window: Sonsuz Hafıza Değil, Çalışma Belleği (RAM)

LLM'ler doğaları gereği **stateless (durumsuz)** sistemlerdir. Bir sohbet uygulamasında modelin 3 mesaj önce söylediğiniz şeyi "hatırlıyor" gibi görünmesinin tek sebebi, uygulamanızın her yeni HTTP isteğinde tüm konuşma geçmişini paketleyip modele tekrar göndermesidir.

İşte tek bir istekte modele verebileceğiniz girdi + üretebileceği çıktı token toplamının üst sınırına **Context Window (Bağlam Penceresi)** denir. 2027 itibarıyla 200K ile 2M token arası context window'lar artık standart hale geldi. Ancak burada dev bir yanılgı var: **Context window'un büyük olması, içine ne atarsanız kusursuz işleyeceği anlamına gelmez.**

Araştırmaların ve üretim deneyimlerinin defalarca kanıtladığı iki olgu vardır:
- **Lost in the Middle (Ortada Kaybolma):** Modeller bağlamın en başındaki (sistem talimatları) ve en sonundaki (güncel soru) bilgilere yüksek dikkat verirken, 100.000 token'lık bir yığının tam ortasına gömülmüş kritik bir detayı gözden kaçırma eğilimindedir.
- **Context Rot (Bağlam Çürümesi):** Pencere gereksiz loglar, eski sohbetler ve ilgisiz dokümanlarla doldukça attention mekanizmasının "dikkat bütçesi" seyrelir ve modelin akıl yürütme kalitesi gözle görülür biçimde düşer.

> **Altın Kural:** Context Window'u bir veritabanı veya sabit disk gibi değil, uygulamanızın **L1 Cache / RAM'i** gibi yönetin. İçine koyduğunuz her gereksiz token yalnızca para ve gecikme yakmaz, aynı zamanda modelin zekâsından da çalar. (Bu bağlamı mühendislik disipliniyle nasıl yöneteceğimizi Ders 2'de derinlemesine inceleyeceğiz.)

## 4. Java 25 ve Spring AI ile Token Bütçesi ve Gözlemlenebilirlik

Teoriyi doğrudan çalışan, üretime hazır bir Spring Boot 4 / Spring AI servisine dökelim. Modern bir Java servisinde bir LLM çağrısı yaparken en azından iki şeyi kontrol altına almalısınız: **İstek öncesi kaba boyut koruması** ve **istek sonrası gerçek token tüketiminin Micrometer ile ölçülmesi**.

```java
package com.bible.ai.core;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.metadata.Usage;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.stereotype.Service;

@Service
public class BudgetAwareAiService {

    // Türkçe metinlerde güvenli üst sınır tahmini (~2.5 karakter ≈ 1 token)
    private static final int MAX_ESTIMATED_INPUT_TOKENS = 4_000;

    private final ChatClient chatClient;
    private final Counter promptTokensCounter;
    private final Counter completionTokensCounter;

    public BudgetAwareAiService(ChatClient.Builder builder, MeterRegistry meterRegistry) {
        this.chatClient = builder.build();
        this.promptTokensCounter = Counter.builder("ai.llm.tokens.total")
                .tag("type", "prompt")
                .register(meterRegistry);
        this.completionTokensCounter = Counter.builder("ai.llm.tokens.total")
                .tag("type", "completion")
                .register(meterRegistry);
    }

    public AiReply analyzeSupportTicket(String systemRules, String ticketText) {
        int estimatedTokens = estimateTurkishTokens(systemRules) + estimateTurkishTokens(ticketText);
        if (estimatedTokens > MAX_ESTIMATED_INPUT_TOKENS) {
            throw new IllegalArgumentException(
                    "Context bütçesi aşıldı. Tahmini token: " + estimatedTokens);
        }

        ChatResponse response = chatClient.prompt()
                .system(systemRules)
                .user(ticketText)
                .call()
                .chatResponse();

        Usage usage = response.getMetadata().getUsage();
        promptTokensCounter.increment(usage.getPromptTokens());
        completionTokensCounter.increment(usage.getCompletionTokens());

        String content = response.getResult().getOutput().getText();
        return new AiReply(content, usage.getPromptTokens(), usage.getCompletionTokens());
    }

    private int estimateTurkishTokens(String text) {
        if (text == null || text.isBlank()) {
            return 0;
        }
        return (int) Math.ceil(text.length() / 2.5);
    }

    public record AiReply(String answer, long promptTokens, long completionTokens) {}
}
```

Burada dikkat etmeniz gereken üç mühendislik detayı var:
- **Fail-Fast Koruması:** İstemci yanlışlıkla 500 KB'lık bir stack trace veya ham JSON gönderdiğinde, bunu LLM sağlayıcısına yollayıp hem saniyelerce beklemek hem de gereksiz ücret ödemek yerine JVM sınırında engelliyoruz.
- **Gerçek Telemetri:** Tahmin sadece güvenlik ağıdır; gerçek FinOps ve anomali takibi için `response.getMetadata().getUsage()` üzerinden dönen kesin `promptTokens` ve `completionTokens` değerlerini OpenTelemetry/Micrometer metriklerine basıyoruz.
- **Java Record:** Yanıtı ham `String` yerine `AiReply` record'u ile taşıyarak üst katmanların da maliyet farkındalığına sahip olmasını sağlıyoruz.

## Gerçek Hayatta Ne Zaman Patlar?

- **Sohbet Geçmişinin Karesel Maliyet Tuzağı:** 20 turluk bir sohbette her turda tüm geçmişi eksiksiz geri gönderirseniz, toplam ödediğiniz input token sayısı sohbet uzunluğunun karesiyle (`O(n²)`) büyür. Kayan pencere (sliding window) veya özetleme stratejisi olmadan canlıya çıkan sohbet botları ilk trafik artışında bütçeyi eritir.
- **"1M Context Var, Tüm PDF'leri Atalım" Sendromu:** Büyük context window, arama (RAG) veya filtreleme ihtiyacını ortadan kaldırmaz. İlgisiz metinler hem TTFT gecikmesini saniyelerden dakikalara taşır hem de *Lost in the Middle* yüzünden doğruluk oranını düşürür.
- **Temperature Ayarını Unutmak:** Modelin olasılık dağılımından bir sonraki token'ı seçerken ne kadar "yaratıcı" davranacağını belirleyen `temperature` parametresi, veri çıkarma veya sınıflandırma gibi deterministik işlerde yüksek (örn. `0.8–1.0`) bırakılırsa sisteminiz her çağrıda farklı ve kırılgan çıktılar üretir.
- **Tokenizer Uyuşmazlığı:** GPT ailesi için hesapladığınız token sayısı ile Claude, Gemini veya açık kaynaklı Llama/Qwen modellerinin token sayıları birebir aynı değildir. Model değiştirdiğinizde context limitleri ve maliyet projeksiyonları mutlaka yeniden ölçülmelidir.

## Özet ve Altın Kurallar

- **Token = Maliyet + Gecikme + Hafıza Birimi:** LLM'ler kelime değil token işler; Türkçe metinlerde ve gereksiz biçimlendirilmiş JSON'larda token yoğunluğu dramatik biçimde artar.
- **Attention Sınırlı Bir Kaynaktır:** Transformer'lar her token'ı diğerleriyle ilişkilendirerek anlam kurar; bağlam büyüdükçe gürültü artar ve ortadaki kritik detaylar kaybolur (*Lost in the Middle*).
- **Context Window RAM'dir, Disk Değil:** LLM'ler durumsuzdur; her istekte yalnızca o karar için gerçekten gerekli olan, temizlenmiş ve yüksek sinyalli bilgiyi gönderin.
- **Ölçmediğiniz AI Sistemini Yönetemezsiniz:** Her LLM çağrısında `promptTokens`, `completionTokens` ve TTFT değerlerini Micrometer/OpenTelemetry metrikleriyle izleyin.

## Pratik Görev

Yukarıdaki `BudgetAwareAiService` örneğini kendi Spring Boot projenize uyarlayın ve aynı 20 adet müşteri destek kaydını modele iki farklı formatta gönderen küçük bir benchmark testi yazın:
1. İlk testte kayıtları girintili (pretty-printed) JSON olarak gönderin.
2. İkinci testte aynı veriyi başlık satırlı sade bir `key=value` veya kompakt tablo formatında gönderin.

Her iki koşuda `ChatResponse.getMetadata().getUsage()` üzerinden dönen gerçek `promptTokens` ve yanıt gecikmesini (ms) karşılaştırıp yüzde kaç tasarruf sağladığınızı kaydedin. Ders 2'de bu verimlilik disiplinini **Bağlam Mühendisliği (Context Engineering)** seviyesine taşıyacağız.

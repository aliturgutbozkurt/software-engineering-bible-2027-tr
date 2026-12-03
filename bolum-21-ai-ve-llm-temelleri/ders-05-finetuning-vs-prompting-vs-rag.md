# Bölüm 21 — Ders 5: Fine-Tuning vs. Prompting vs. RAG: Ne Zaman Hangisi Seçilir?

AI projelerinde her CTO'nun veya ürün yöneticisinin ilk toplantıda mutlaka kurduğu meşhur bir cümle vardır: *"Bizim 15.000 sayfalık şirket dokümanımız ve 5 yıllık destek arşivimiz var; hemen kendi LLM'imizi fine-tune edelim, her şeyi bilsin!"* İşte o an odadaki en kıdemli mühendis olarak kibarca elinizi kaldırıp şu benzetmeyi yapmalısınız: **Değişen şirket verilerini modele öğretmek için Fine-Tuning yapmak, PostgreSQL veritabanınızı her pazartesi sabahı ciltli bir ansiklopedi olarak matbaada bastırmaya benzer.**

Öte yandan, 20 sayfalık özel bir hukuk üslubunu veya karmaşık bir sınıflandırma refleksini her istekte prompt'un içine sıkıştırmaya çalışmak da hem token bütçenizi yakar hem de tutarlılığı bozar. Bölüm 21'in bu final dersinde, Ders 2'deki Bağlam Mühendisliği ve Ders 4'teki SLM/Model Routing bilgisini birleştirip AI mimarisinin en kritik karar çerçevesini kuruyoruz: **Prompting mi, RAG mı, Fine-Tuning mi?**

## 1. İki Farklı Problem: "Ne Biliyor?" vs. "Nasıl Davranıyor?"

Doğru tekniği seçmenin sırrı, yaşadığınız problemin doğasını tek bir soruyla ayırmaktır:
- **Sorun Bilgi Eksikliği mi ("Ne Biliyor?"):** Güncel ürün fiyatları, 2027 vergi mevzuatı, müşterinin dünkü siparişi veya şirket içi İK politikası gibi dinamik, özel ve denetlenebilir veriler. Bunun cevabı neredeyse her zaman **RAG (Retrieval-Augmented Generation)**'dır.
- **Sorun Davranış, Stil veya Hız mı ("Nasıl Davranıyor?"):** Modele özel bir formatı, belirli bir sektör jargonunu, katı bir üslubu kazandırmak ya da Ders 4'te gördüğümüz gibi Frontier modelin başarısını çok daha ucuz ve hızlı bir 7B–8B SLM'e aktarmak. Bunun yolu önce **Context Engineering / Few-Shot**, yetmezse **Fine-Tuning**'dir.

| Kriter | Prompting / Context Eng. | RAG (`pgvector` / Hybrid) | Fine-Tuning (LoRA / DPO) |
| :--- | :--- | :--- | :--- |
| **Ana Gücü** | Hızlı iterasyon, kural ve rol tanımı | Canlı, güncel ve kaynaklı bilgi erişimi | Özel üslup, domain jargonu, SLM hız/maliyet |
| **Veri Güncelliği** | Anlık (şablon değişimi) | Anlık (veritabanı `INSERT/UPDATE`) | Yavaş (yeniden eğitim + deployment) |
| **Kaynak Gösterimi (Citation)** | Sınırlı | **Mükemmel** (hangi dokümandan geldiği net) | Yok (bilgi ağırlıklara dağılır) |
| **KVKK "Unutulma Hakkı"** | Kolay | **Çok Kolay** (`DELETE FROM chunks`) | Çok Zor (modeli baştan eğitmek gerekir) |
| **İlk Maliyet ve Süre** | Saatler / Çok düşük | Günler / Orta | Haftalar / Yüksek (veri temizliği + GPU) |

> **Altın Kural:** Mühendislikte **Optimizasyon Merdiveni**'ni basamak atlamadan çıkın: (1) Önce iyi bir Context Engineering ve Few-Shot ile başlayın; (2) Kurum içi veya dinamik bilgi gerekiyorsa **RAG** ekleyin; (3) **Fine-Tuning**'e ancak ve ancak elinizde otomatik eval metrikleri, en az 500–1.000 adet temizlenmiş altın (golden) örnek ve kanıtlanmış bir stil/maliyet darboğazı varsa geçin.

## 2. Karar Ağacı: 60 Saniyede Doğru Mimariyi Seçmek

Bir sonraki mimari tasarım toplantısında beyaz tahtaya çizebileceğiniz net karar ağacı şudur:

```text
[Problem: Model istenen kalitede veya hızda sonuç vermiyor]
                            │
                            ▼
  Eksik veya sık değişen kurum bilgisi mi gerekiyor?
    ├── EVET ──► RAG (PostgreSQL + pgvector + Metadata Filtresi)
    │            (KVKK silme hakkı veya kaynak gösterimi şartsa KESİNLİKLE RAG!)
    └── HAYIR
          │
          ▼
  Bağlam temiz mi? Few-Shot ve Structured Outputs (Ders 2–3) denendi mi?
    ├── HAYIR ──► Önce Context Engineering + Eval Seti kur (Fine-tuning'e dokunma!)
    └── EVET
          │
          ▼
  Özel jargon/üslup hâlâ tutmuyor VEYA Frontier modeli ucuz bir 7B SLM'e
  damıtıp (distillation) gecikme/maliyeti 10x düşürmek mi istiyorsun?
    ├── HAYIR ──► Daha uygun model katmanına geç (Ders 4: Model Routing)
    └── EVET  ──► 500+ doğrulanmış örnek topla ──► Fine-Tuning (LoRA / QLoRA)
                  (Gerekirse Fine-Tuned SLM + RAG hibrit mimarisi kur!)
```

## 3. Fine-Tuning 2027'de Ne Zaman Gerçekten Parlar?

2027'de olgun ekipler Fine-Tuning'i "modele şirket PDF'lerini ezberletmek" için değil, iki keskin mühendislik hedefi için kullanıyor:

1. **Model Damıtma (Distillation):** Diyelim ki Frontier modeliniz karmaşık Türkçe tıbbi veya hukuki evrak sınıflandırmasında %97 başarı veriyor, ama istek başına 4 saniye sürüyor ve aylık faturanızı uçuruyor. Üretimdeki onaylı 3.000 Frontier çıktısını (insan denetiminden geçirerek) eğitim verisine dönüştürür ve 8B'lik yerel bir SLM'i **LoRA** ile ince ayardan geçirirsiniz. Sonuç: Yerel SLM'iniz %95+ doğrulukla, 120 ms'de ve 20 kat daha ucuza çalışır.
2. **Aşırı Dar ve Tutarlı Domain Davranışı:** Kısa prompt'larla sürekli sapma gösteren özel bir DSL (Domain-Specific Language) üretimi, katı marka sesi veya karmaşık çoklu araç kullanım reflekslerini modelin ağırlıklarına kazımak.

Üstelik **RAG ve Fine-Tuning birbirinin rakibi değil, güçlü bir ikilidir:** Fine-tune edilmiş küçük bir model şirketinizin dilini ve çıktı disiplinini kusursuz uygular; RAG ise ona bugünün güncel gerçeklerini anlık olarak besler.

> **Mühendis Notu:** **KVKK** ve **EU AI Act** açısından kritik bir uyarı: Müşteri kişisel verilerini Fine-Tuning eğitim setine sokarsanız, bir kullanıcı *"Verilerimi silin"* dediğinde o bilgiyi sinir ağının milyarlarca ağırlığından cımbızla çıkaramazsınız. Kişisel veya yetki gerektiren veriler her zaman erişim kontrolüne tabi **RAG** deposunda kalmalıdır.

## 4. Java 25, Spring AI ve PostgreSQL (`pgvector`) ile Güvenli RAG Hattı

Yeni bir vektör veritabanı kurup operasyon yükü almak yerine, 2027'de ekiplerin büyük çoğunluğu mevcut **PostgreSQL + `pgvector`** altyapısını Spring AI'ın `VectorStore` soyutlamasıyla kullanıyor. Aşağıda, çok kiracılı (multi-tenant) bir sistemde **yetki sızıntısını önleyen metadata filtreli**, kaynak izlenebilirliği sunan temiz bir RAG servisi görüyoruz:

```java
package com.bible.ai.rag;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.ai.vectorstore.filter.FilterExpressionBuilder;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class TenantAwareRagService {

    private final VectorStore vectorStore;
    private final ChatClient chatClient;

    public TenantAwareRagService(VectorStore vectorStore, ChatClient.Builder builder) {
        this.vectorStore = vectorStore;
        this.chatClient = builder.build();
    }

    public GroundedAnswer answerWithPolicy(String tenantId, String userQuestion) {
        // 1. Adım: Yetki sınırını (tenantId) vektör aramasının içine zorunlu filtre olarak göm
        var filterBuilder = new FilterExpressionBuilder();
        SearchRequest searchRequest = SearchRequest.builder()
                .query(userQuestion)
                .topK(4)
                .similarityThreshold(0.75)
                .filterExpression(filterBuilder.eq("tenantId", tenantId).build())
                .build();

        List<Document> relevantChunks = vectorStore.similaritySearch(searchRequest);
        if (relevantChunks.isEmpty()) {
            return new GroundedAnswer(
                    "Bu konuda yetkili olduğunuz güncel politika dokümanlarında bilgi bulunamadı.",
                    List.of());
        }

        // 2. Adım: Getirilen parçaları kaynak ID'leriyle birlikte XML bağlamına paketle
        String contextBlock = relevantChunks.stream()
                .map(doc -> "<doc id=\"%s\">%s</doc>".formatted(doc.getId(), doc.getText()))
                .collect(Collectors.joining("\n"));

        String answer = chatClient.prompt()
                .system("""
                        Yalnızca <verified_docs> içindeki bilgilere dayanarak yanıt ver.
                        Dokümanlarda olmayan bir bilgiyi kesinlikle uydurma.
                        """)
                .user("""
                        <verified_docs>
                        %s
                        </verified_docs>
                        <question>%s</question>
                        """.formatted(contextBlock, userQuestion))
                .call()
                .content();

        List<String> sourceIds = relevantChunks.stream()
                .map(Document::getId)
                .toList();

        return new GroundedAnswer(answer, sourceIds);
    }

    public record GroundedAnswer(String answer, List<String> citedDocumentIds) {}
}
```

Buradaki mühendislik disiplini açıktır: Vektör araması mutlaka `tenantId` filtresiyle izole edilir, benzerlik eşiği (`0.75`) altında kalan gürültülü parçalar bağlama hiç sokulmaz ve yanıt daima `citedDocumentIds` ile denetlenebilir biçimde döner.

## Gerçek Hayatta Ne Zaman Patlar?

- **Güncel Bilgiyi Fine-Tuning ile Öğretmeye Çalışmak:** Mevzuat veya fiyat listesi değiştiğinde model eski bilgiyi büyük bir özgüvenle savunmaya devam eder; her güncellemede yeniden eğitim maliyetine katlanmak zorunda kalırsınız.
- **Kirli Eğitim Verisi (Garbage In, Fine-Tuned Garbage Out):** Temizlenmemiş, çelişkili müşteri temsilcisi yazışmalarını doğrudan eğitim setine atmak, modelin en zayıf temsilcinizin hatalı alışkanlıklarını mükemmel biçimde taklit etmesine yol açar.
- **Yıkıcı Unutma (Catastrophic Forgetting):** Küçük ve tekdüze bir veri setiyle agresif fine-tuning yapmak, modelin genel akıl yürütme veya Ders 3'teki JSON/Tool Calling yeteneğini bozabilir. Fine-tuning sonrası yalnızca hedef görevi değil, genel regresyon testlerini de koşun.
- **Kör RAG (Filtresiz ve Hibrit Olmayan Arama):** Yalnızca anlamsal vektör araması (semantic search) yapmak bazen tam ürün kodu (`SKU-88412`) gibi birebir eşleşmeleri kaçırır; üretimde vektör aramasını anahtar kelime aramasıyla (PostgreSQL Full-Text Search / BM25) birleştiren **Hybrid Search** kullanın.

## Özet ve Altın Kurallar

- **Bilgi İçin RAG, Davranış ve Damıtma İçin Fine-Tuning:** Modelin *ne bileceğini* RAG ile, *nasıl davranacağını* önce Context Engineering sonra gerekirse Fine-Tuning ile yönetin.
- **Merdiveni Atlamayın:** Prompting/Context Engineering ve RAG'ı ölçüp sınırına dayanmadan Fine-Tuning projesine bütçe ayırmayın.
- **Uyum ve Güvenlik RAG'ı Zorunlu Kılar:** Kişisel veri, rol bazlı erişim ve anında silme (KVKK) gerektiren senaryolarda veri her zaman veritabanında kalmalı, ağırlıklara gömülmemelidir.
- **Bölüm 21'in Büyük Resmi:** Token ekonomisi (Ders 1) + Temiz bağlam (Ders 2) + Tip güvenli determinizm (Ders 3) + Akıllı model routing (Ders 4) + Doğru bilgi/eğitim stratejisi (Ders 5) bir araya geldiğinde, LLM bir "demo oyuncağı" olmaktan çıkıp güvenilir bir **yazılım mühendisliği bileşenine** dönüşür.

## Pratik Görev

Testcontainers'ın `PostgreSQLContainer("pgvector/pgvector:pg17")` imajını kullanarak yukarıdaki `TenantAwareRagService` sınıfı için bir entegrasyon testi yazın:
1. `VectorStore` içine `tenant-A` için *"İade süresi 30 gündür"* ve `tenant-B` için *"İade süresi 7 gündür"* bilgisini farklı metadata etiketleriyle kaydedin.
2. `tenant-A` bağlamıyla *"İade süremiz kaç gün?"* sorgusunu çalıştırın ve `tenant-B` verisinin asla sızmadığını, ayrıca `citedDocumentIds` listesinin yalnızca `tenant-A` dokümanını içerdiğini doğrulayın.
3. Ardından kendinize şu mimari soruyu yazılı olarak cevaplayın: Bu sistem günde 2 milyon sorguya ulaşırsa hangi bileşeni **SLM Fine-Tuning (Distillation)** ile hızlandırır, hangi bileşeni kesinlikle **RAG** olarak bırakırsınız?

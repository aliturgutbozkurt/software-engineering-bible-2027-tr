# Bölüm 28 — Ders 4: Teknik Anlaşmazlıkları Çözme ve Sağlıklı Karar Alma Kültürü

Bir toplantı odası hayal et. Tahtanın solunda, *"Yeni semantik arama özelliğini mutlaka ayrı bir vektör veritabanıyla kurmalıyız, yoksa ölçeklenemeyiz!"* diyen bir Senior mühendis. Sağında ise *"Elimizde zaten PostgreSQL + pgvector var, gereksiz altyapı ve FinOps maliyeti yaratmayalım!"* diye bastıran başka bir Senior mühendis. İkisi de zeki, ikisi de haklı noktalara basıyor ama toplantının 50. dakikasına gelindiğinde kimse kimseyi dinlemiyor; artık mimari değil, egolar çarpışıyor.

Ders 3'te kurduğumuz psikolojik güvenlik tam da bu anlar için vardır. Sağlıklı bir mühendislik kültüründe anlaşmazlık olmaması iyiye işaret değildir — aksine herkesin sustuğu veya kayıtsız kaldığı bir tehlike sinyalidir. Önemli olan anlaşmazlıktan kaçmak değil, **fikirleri sertçe çarpıştırırken insanlara nazik kalabilmek** ve tartışmayı sonsuz bir döngüye sokmadan net bir karara bağlayabilmektir.

## Tek Yönlü Kapı mı, İki Yönlü Kapı mı?

Mühendislik takımlarının zamanının yarısı, aslında 20 dakikada geri dönülebilecek kararlar üzerine 3 hafta boyunca toplantı yaparak erir. Karar alırken ilk soracağın soru her zaman şu olmalıdır: **Bu karar ne kadar kolay geri alınabilir?**

| Özellik | Tek Yönlü Kapı (Type 1 — Geri Dönüşü Zor) | İki Yönlü Kapı (Type 2 — Geri Dönüşü Kolay) |
| :--- | :--- | :--- |
| **Değiştirme Maliyeti** | Çok yüksek (aylar, veri göçü, müşteri etkisi) | Düşük (günler, konfigürasyon veya adaptör değişimi) |
| **Karar Süreci** | Yazılı RFC, geniş paydaş onayı, detaylı ADR | Küçük ekip kararı, hızlı prototip, kısa not |
| **Hız vs. Kesinlik** | Yavaş ama derinlemesine analiz şart | Hızlı karar al, öğren, gerekirse geri dön |
| **2027 Örnekleri** | Dışa açık API sözleşmesi, EU AI Act veri yerleşimi, temel veritabanı motoru seçimi | İç kütüphane seçimi, Spring AI prompt şablonu, bir arayüz arkasındaki vektör deposu adaptörü |

İşte kıdemli mühendisliğin en büyük hilesi burada gizlidir: **Mimari sınırları doğru çizerek, Tek Yönlü görünen birçok kapıyı İki Yönlü Kapıya çevirebilirsin.**

> **Altın Kural:** İki Yönlü bir kapının önünde Tek Yönlü kapı bürokrasisi kurmak takımı felç eder; Tek Yönlü bir kapıdan ise İki Yönlü kapı rahatlığıyla koşarak geçmek şirketi yakar. Tartışmaya başlamadan önce kapının türünü tahtaya yaz.

## Kilitlenen Tartışmayı Çözme Protokolü

İki taraf da kendi çözümünün en iyisi olduğuna inanıyorsa, *"Benim dediğim daha temiz"* yarışı hiçbir yere varmaz. Tartışmayı rayına oturtmak için şu akışı uygula:

```text
  [Teknik Anlaşmazlık]
           │
           ▼
  1. Önce Kısıtlarda ve Kriterlerde Anlaş (Çözümü konuşmayı yasakla!)
     Örn: "p99 < 120ms, aylık bütçe < $800, 2 haftada canlıya çıkış"
           │
           ▼
  2. Karar Tipini Belirle: Type 1 mi, Type 2 mi?
           │
     ┌─────┴──────────────────────────┐
     ▼ (Type 1)                       ▼ (Type 2)
  RFC + Trade-off Matrisi         Zaman Kutulu Spike (1–2 gün)
  + Net Karar Sahibi (DRI)        veya Arayüz Arkasında Test
     │                                │
     └──────────────┬─────────────────┘
                    ▼
  3. ADR (Architecture Decision Record) Yaz
     ("Neyi seçtik, neyi reddettik, hangi şartta geri döneriz?")
                    │
                    ▼
  4. Disagree and Commit (Katılmasan da Sahiplen!)
```

Birinci adım mucize yaratır: Çözümleri (A mı B mi?) kenara bırakıp **öncelik sırasını** (Hız mı, maliyet mi, düşük gecikme mi?) masaya koyduğunda, çoğu anlaşmazlığın aslında teknik değil, *gizli varsayım farkı* olduğu ortaya çıkar. Biri 10 milyon kullanıcı için, diğeri yarınki lansman için tasarlıyordur.

## Tartışmayı Kodla Bitirmek: Kararı Geri Döndürülebilir Kılmak

Baştaki `pgvector` vs. harici vektör veritabanı tartışmasına dönelim. Üç hafta boyunca PowerPoint slaytlarıyla savaşmak yerine, Staff mühendis tartışmayı **Hexagonal (Port/Adapter) mimari + Spring Boot 4.0 konfigürasyonu** ile İki Yönlü Kapıya dönüştürür.

Domain kodunu depolama teknolojisinden tek bir arayüzle ayırır, `@ConditionalOnProperty` ile stratejiyi değiştirilebilir yapar ve OpenTelemetry/Micrometer ile gerçek p99 gecikmesini ölçersin:

```java
package com.acme.search.application;

import java.util.List;

// 1. Domain'in bildiği tek şey bu sözleşme (Port)
public interface SemanticSearchPort {
    List<SearchMatch> findSimilar(float[] embedding, int topK);

    record SearchMatch(String documentId, double similarityScore) {}
}
```

```java
package com.acme.search.infrastructure;

import com.acme.search.application.SemanticSearchPort;
import io.micrometer.observation.annotation.Observed;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Component;

import java.util.List;

// 2. Varsayılan, sıfır ek altyapılı başlangıç: PostgreSQL + pgvector
@Component
@ConditionalOnProperty(name = "acme.search.engine", havingValue = "pgvector", matchIfMissing = true)
public class PgVectorSearchAdapter implements SemanticSearchPort {

    private final JdbcClient jdbcClient;

    public PgVectorSearchAdapter(JdbcClient jdbcClient) {
        this.jdbcClient = jdbcClient;
    }

    @Override
    @Observed(name = "search.semantic.query", contextualName = "pgvector-search")
    public List<SearchMatch> findSimilar(float[] embedding, int topK) {
        return jdbcClient.sql("""
                SELECT id, 1 - (embedding <=> :vec::vector) AS score
                FROM catalog_embeddings
                ORDER BY embedding <=> :vec::vector
                LIMIT :limit
                """)
            .param("vec", toPgVectorLiteral(embedding))
            .param("limit", topK)
            .query((rs, _) -> new SearchMatch(rs.getString("id"), rs.getDouble("score")))
            .list();
    }

    private String toPgVectorLiteral(float[] vec) {
        var sb = new StringBuilder("[");
        for (int i = 0; i < vec.length; i++) {
            if (i > 0) sb.append(',');
            sb.append(vec[i]);
        }
        return sb.append(']').toString();
    }
}
```

Şimdi masaya şu teklifle oturuyorsun: *"Bugün `pgvector` ile 2 günde canlıya çıkalım. ADR'ye de net bir **yeniden değerlendirme tetikleyicisi (revisit trigger)** yazalım: `search.semantic.query` p99 gecikmesi 150 ms'yi aşarsa veya katalog 5 milyon vektörü geçerse, tek bir yeni `SemanticSearchPort` adaptörü yazıp sıfır domain değişikliğiyle harici vektör veritabanına geçeriz."*

Böylece iki taraf da kazanır: Hız isteyen bugün teslim eder, ölçekten korkan ise elinde açık bir çıkış kapısı ve somut bir metrik eşiğiyle rahatlar.

## "Disagree and Commit" ve ADR Disiplini

Her kararda %100 fikir birliği (konsensüs) aramak, en yavaş karar alma biçimidir ve genellikle kimseyi mutlu etmeyen gri, zayıf tasarımlar üretir. Sağlıklı takımlar konsensüs değil, **net karar sahibi (DRI — Directly Responsible Individual)** ve **Disagree and Commit** kültürüyle çalışır.

Disagree and Commit şu demektir: Karar alınmadan önce itirazını tüm açıklığınla, verinle masaya koyarsın. Karar senin istediğin yönde çıkmasa bile, karar kesinleştiği an *"Ben demiştim"* diye kenara çekilip sabote etmez; o kararın başarılı olması için tüm gücünle destek verirsin.

> **Mühendis Notu:** Bir ADR'nin en değerli bölümü "Ne Seçtik?" değil, **"Neyi Reddettik ve Hangi Koşulda Kararı Yeniden Açarız?"** bölümüdür. Altı ay sonra takıma yeni katılan bir mühendis *"Neden bunu böyle yaptınız?"* dediğinde, o 15 satırlık ADR saatlerce sürecek tartışmayı saniyede bitirir.

## Sık Yapılan Hatalar ve Tuzaklar

- **Bisiklet Sundurması Etkisi (Bikeshedding):** Kritik bir veri tutarlılığı mimarisine 10 dakika ayırıp, DTO isimlendirme standardına veya JSON alan adlarına 2 saat harcamak. Tartışmanın enerjisini her zaman riskin büyüklüğüyle orantıla.
- **HiPPO Sendromu (Highest Paid Person's Opinion):** Odadaki en yüksek unvanlı kişinin fikrinin veri olmadan otomatik kabul edilmesi. Principal veya Staff isen, toplantılarda **en son konuş** ki takımın gerçek fikirleri seni memnun etme refleksiyle bastırılmasın.
- **Pasif Agresif Uyum (Sahte Onay):** Toplantıda sessiz kalıp *"Tamam"* demek, sonra Slack'te veya PR yorumlarında kararı yavaşlatmak. İtirazın varsa toplantıda veya RFC yorumlarında açıkça söyle; sustuysan sonradan şikâyet etme hakkını bırakmış olursun.
- **Kararsızlığı Karar Sanmak:** *"Haftaya bir daha konuşalım"* demek de aslında bir karardır — mevcut statükoyu seçme kararıdır. Her toplantı ya net bir kararla ya da tek bir sahibine atanmış zaman kutulu (time-boxed) bir araştırma göreviyle bitmelidir.

## Özet ve Altın Kurallar

- **Önce kısıtları hizala:** Çözümleri yarıştırmadan önce başarı kriterlerinde (gecikme, maliyet, süre, regülasyon) anlaş.
- **Kapının türünü bil:** İki Yönlü Kapılarda hızlan; Tek Yönlü Kapıları mümkünse temiz arayüzler ve adaptörlerle geri döndürülebilir hale getir.
- **Veri, egoyu yener:** İki makul tasarım arasında kilitlendiğinde, 1 günlük Testcontainers benchmark'ı veya Micrometer ölçümü 10 saatlik tartışmadan değerlidir.
- **ADR'yi yeniden değerlendirme şartıyla yaz:** Her karar bugünün bağlamında doğrudur; hangi metrik bozulursa kararı yeniden açacağını baştan kaydet.
- **Disagree and Commit:** Karar öncesi cesurca itiraz et, karar sonrası tek vücut olarak uygula.

## Pratik Görev

Takımında son bir aydır arada sırada gündeme gelip netleşmeyen bir teknik tartışma seç (örneğin: monolith içinde yeni modül vs. ayrı mikroservis, cache stratejisi, kütüphane seçimi veya AI model yönlendirmesi).

1. **Tek Sayfalık ADR Yaz:** Şu dört başlığı doldur: *Bağlam ve Kısıtlar*, *Değerlendirilen Seçenekler (en az 2)*, *Karar ve Gerekçesi*, *Yeniden Değerlendirme Tetikleyicisi (Revisit Trigger — somut bir metrik veya tarih)*.
2. **Çıkış Kapısı Tasarla:** Seçtiğin kararı geri döndürülebilir (Type 2) hale getirmek için araya koyacağın **tek bir Java arayüzünü (Port)** ve Spring Boot `@ConditionalOnProperty` geçiş noktasını tasarla.

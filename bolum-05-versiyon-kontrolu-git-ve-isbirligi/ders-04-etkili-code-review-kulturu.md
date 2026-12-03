# Bölüm 5 — Ders 4: Etkili Code Review Kültürü: Ego Olmadan Kaliteyi Yükseltmek

Yazılım dünyasının değişmeyen komik ama acı bir yasası vardır: **10 satırlık bir PR açarsan 18 yorum alırsın; 1.400 satırlık bir PR açarsan 45 saniyede "LGTM 🚀" onayı alırsın.**

Bunun adı *Bisiklet Parkı Etkisi (Bikeshedding)* ve bilişsel aşırı yüklenmedir. 1.400 satırlık bir değişikliğe bakan mühendis, nereden başlayacağını bilemez ve "herhalde test etmiştir" diye dua edip onaylar. 10 satırlık kodda ise herkes değişken adına, süslü paranteze ve boş satıra karışacak enerjiyi kendinde bulur.

Oysa etkili bir code review kültürü, ne "kim daha zeki" arenasıdır ne de insan gücüyle çalışan bir linter. Code review; **bilgi paylaşımının, mimari tutarlılığın ve production risklerini erkenden yakalamanın** en yüksek kaldıraçlı aracıdır. Gel, bunu egodan arındırıp 2027 standartlarına taşıyalım.

---

## İnsan Neye Bakmalı, Makine Neye Bakmalı?

2027 yılında iki kıdemli Java mühendisinin PR yorumlarında *"Burada import sırası bozuk"* ya da *"Optional.isPresent() yerine ifPresent() kullansak"* diye tartışması, şirketin en pahalı kaynağını çöpe atmaktır. **Otomatikleştirilebilen her kuralı makineye devret:**

- **Makinenin işi (CI & Botlar):** Kod formatı (Spotless / Palantir Java Format), statik analiz (Error Prone, SonarQube), mimari sınır kuralları (ArchUnit / Spring Modulith testleri), güvenlik taraması (Semgrep, Trivy) ve ilk tur AI ön-incelemesi.
- **İnsanın işi (Asıl değer):** İş mantığı doğruluğu, domain modelleme, eşzamanlılık (concurrency) riskleri, veritabanı işlem sınırları, güvenlik açıkları (ör. IDOR) ve kodun 6 ay sonra okunabilirliği.

Bunu gerçek bir **Spring Boot 3.4+/4.0 + Java 25** PR örneğiyle görelim. Aşağıdaki kod tüm linter'lardan ve birim testlerinden yemyeşil geçer; ama keskin gözlü bir reviewer burada production'ı kilitleyecek bir bomba görür:

```java
// ❌ PR'da gelen kod: Linter yeşil, ama Virtual Threads altında HikariCP katili!
@Service
public class InvoiceService {

    private final InvoiceRepository invoiceRepository;
    private final TaxAuthorityClient taxClient; // Dış HTTP servisi (ortalama 800 ms)

    @Transactional
    public Invoice issueInvoice(CreateInvoiceCommand cmd) {
        Invoice invoice = invoiceRepository.save(Invoice.draft(cmd));
        // DİKKAT: DB transaction açıkken dış HTTP çağrısı yapılıyor!
        TaxReceipt receipt = taxClient.register(invoice.getId(), invoice.getTotal());
        invoice.markRegistered(receipt.externalId());
        return invoice;
    }
}
```

Burada ne oluyor? **Java 21–25 Virtual Threads** sayesinde saniyede binlerce istek bu metoda akabilir. Ama `@Transactional` metot boyunca **HikariCP veritabanı bağlantısını kilitli tutar**; dış vergi servisi 800 ms (ya da bir yavaşlamada 10 saniye) yanıt vermezse, 20 bağlantılık DB havuzun saniyeler içinde tükenir ve tüm servis çöker!

İyi bir reviewer bunu ego yapmadan şu öneriyle düzeltir:

```java
// ✅ Reviewer önerisi: DB transaction'ını sadece veritabanı adımlarıyla sınırla
@Service
public class InvoiceService {

    private final InvoiceRepository invoiceRepository;
    private final TaxAuthorityClient taxClient;
    private final TransactionTemplate txTemplate;

    public Invoice issueInvoice(CreateInvoiceCommand cmd) {
        Invoice draft = txTemplate.execute(status ->
                invoiceRepository.save(Invoice.draft(cmd)));

        // Dış HTTP çağrısı transaction DIŞINDA: DB bağlantısı serbest!
        TaxReceipt receipt = taxClient.register(draft.getId(), draft.getTotal());

        return txTemplate.execute(status -> {
            Invoice managed = invoiceRepository.findById(draft.getId()).orElseThrow();
            managed.markRegistered(receipt.externalId());
            return managed;
        });
    }
}
```

İşte bir insan reviewer'ın gerçek değeri budur: **Stil polisi olmak değil, gece 03:00'te çalacak PagerDuty alarmını sabah 11:00'de durdurmak.**

---

## Ego Olmadan İletişim: Conventional Comments

Code review'da gerginliğin %90'ı teknik anlaşmazlıktan değil, **belirsiz üsluptan** çıkar. Yorumu okuyan geliştirici *"Bu engelleyici bir hata mı, yoksa ufak bir tercih mi? Bana kızıyor mu?"* diye tahmin yürütmek zorunda kalmamalıdır.

Bunun panzehiri **Conventional Comments** standardıdır. Her yorumun başına net bir etiket koyarsın:

| Etiket | Bloklar mı? | Ne Zaman Kullanılır? | Örnek Yorum |
| :--- | :---: | :--- | :--- |
| **`issue (blocking):`** | Evet | Bug, güvenlik açığı, performans/veri kaybı riski | `issue (blocking): @Transactional dış HTTP çağrısını kapsıyor; yük altında HikariCP havuzunu tüketir.` |
| **`suggestion:`** | Hayır* | Daha temiz tasarım veya okunabilirlik önerisi | `suggestion: Bu üç parametreyi bir Java record içine alırsak çağrı noktası daha okunaklı olur.` |
| **`question:`** | Hayır | Anlamadığın bir iş kuralını veya kararı sormak | `question: İptal edilen siparişlerde iade süresi 14 gün mü, yoksa ürün tipine göre değişiyor mu?` |
| **`nit:`** | Hayır | Önemsiz ufak detay (isimlendirme, typo) | `nit: Metodun adını fetch yerine find yaparsak repo standardıyla uyuşur (onayı engellemez).` |
| **`praise:`** | Hayır | Güzel bir çözümü, temiz testi takdir etmek | `praise: Testcontainers ile idempotency senaryosunu test etmen harika olmuş!` |

> **Altın Kural:** **Kodu eleştir, yazarı değil.** *"Burada neden böyle saçma bir sorgu yazdın?"* yerine *"Bu sorgu `orders` tablosunda tam tarama (full table scan) yapabilir; `(customer_id, created_at)` indeksi ekleyelim mi?"* de. "Sen" zamirini cümleden çıkardığında, savunma mekanizması anında düşer ve iki mühendis aynı tarafta, soruna karşı birlikte çalışmaya başlar.

---

## 2027 Gerçeği: AI-Generated PR'ları İncelemek ve Review SLA'ları

2027'de agentic coding araçları sayesinde bir geliştirici 30 saniyede 600 satır derlenen Java kodu üretebiliyor. Bu durum darboğazı kökten değiştirdi: **Artık kod yazmak ucuz, kodu doğrulamak ve incelemek pahalı.**

Bu yeni çağda iki katı disiplin şart:
1. **Yazar Sorumluluğu (Zero AI Slop):** Kodu bir AI ajanı yazmış olsa bile PR'ı açan insan her satırdan %100 sorumludur. Kendi okumadığın, Ders 3'te gördüğümüz gibi temiz commit'lere ayırmadığın ve ne yaptığını açıklayamadığın kodu asla ekip arkadaşının önüne atma.
2. **Küçük PR + Hızlı SLA:** Ders 2'deki Trunk-Based Development disipliniyle PR'ları **250–300 satırın altında** tut. Review bekleyen bir PR, geliştiricinin akışını (flow) böler; bu yüzden ekipte **4 iş saati** gibi net bir ilk yanıt SLA'sı belirle.

> **Mühendis Notu:** Google'ın yıllardır uyguladığı ve 2027'de hâlâ altın standart olan ilkeyi unutma: **Mükemmelin peşinde koşma.** Bir PR, kod tabanının genel sağlığını net olarak *iyileştiriyorsa* ve kritik bir hata/güvenlik riski taşımıyorsa onay ver. Mükemmeliyetçilik hızı öldürür, hız ölünce ekipler gizlice büyük PR'lar biriktirmeye başlar.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Rubber-Stamping ("LGTM" Refleksi):** Kodu gerçekten anlamadan sırf arkadaşını kırmamak veya aceleyle iş bitirmek için onay vermek. Bir bug canlıya çıktığında sorumluluk hem yazara hem onaylayana aittir.
2. **Bitmeyen Ping-Pong Döngüsü:** 15 küçük yorumu tek tek üç güne yaymak. Yorumların tümünü tek seferde (batch review) gönder; tartışma 3 mesajı geçiyorsa yazışmayı bırak, 5 dakikalık bir huddle/sesli görüşmeyle çözüp kararı PR'a özetle.
3. **Övgüyü (`praise:`) Unutmak:** Sadece eksikleri işaret eden bir ekipte code review zamanla cezalandırma mekanizması gibi hissedilir. İyi bir soyutlama veya akıllıca bir test gördüğünde bunu açıkça söylemek, takımın kalite çıtasını yukarı çeker.
4. **PR Açıklamasını Boş Bırakmak:** Reviewer'a *"Bu kod ne yapıyor?"* diye bulmaca çözdürme. Her PR'da **Neden (Why)**, **Ne değişti (What)** ve **Nasıl test edildi (How)** başlıklarını 3–5 satırda özetle.

---

## Özet ve Altın Kurallar

- **Linter'ı insana yaptırma:** Format, stil ve mimari sınırları CI'a (Spotless, ArchUnit, AI ön-inceleme) devret; insan zihnini mimari, concurrency ve güvenlik risklerine sakla.
- **Conventional Comments ile niyetini netleştir:** `issue (blocking):` ile `nit:` arasındaki farkı açıkça yaz; gereksiz sürtüşmeleri bitir.
- **Kodu eleştir, kişiyi değil:** "Sen" dilinden kaçın, kanıt ve alternatif öneri sun, güzel çözümleri öv.
- **Küçük PR, hızlı geri bildirim:** 300 satırı aşmayan PR'lar ve 4 saatlik review SLA'sı, hem kaliteyi hem teslimat hızını aynı anda zirveye taşır.

---

## Pratik Görev

Ekibinin son 10 PR'ını (veya kendi açık kaynak bir Java projeni) aç ve şu iki adımlı mini denetimi yap:

1. Son 10 PR'da insanların elle yazdığı yorumları incele ve **en az iki tanesini** makineye devredecek somut bir otomasyon kuralı yaz (örneğin bir `ArchUnit` testi: *"Controller sınıfları doğrudan Repository enjekte edemez"* veya Maven `spotless-maven-plugin` kuralı).
2. Ekibin için 15 satırlık bir `.github/PULL_REQUEST_TEMPLATE.md` dosyası oluştur; içinde *Neden*, *Risk/Rollback Planı* ve *AI Yardımı Kontrol Listesi ("Üretilen her satırı okudum ve doğruladım")* kutucukları yer alsın. İlk PR'ında Conventional Comments etiketlerini kullanarak farkı bizzat gözlemle.

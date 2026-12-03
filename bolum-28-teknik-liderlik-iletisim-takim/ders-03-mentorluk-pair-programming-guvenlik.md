# Bölüm 28 — Ders 3: Mentorluk, Pair Programming ve Psikolojik Güvenlik

Bir Cuma öğleden sonra prod alarmı çalıyor. Yeni katılan bir mühendis, iyi niyetle yaptığı küçük bir yapılandırma değişikliğiyle ödeme servisini 12 dakikalığına yere indirmiş. O an Slack kanalında yaşanacak ilk beş dakika, o takımın önümüzdeki iki yılını belirler. Eğer ilk mesaj *"Bunu kim merge etti?! Test etmediniz mi?!"* olursa, o mühendis bir daha asla inisiyatif almaz, riskli bug'ları halının altına süpürür ve altı ay sonra sessizce şirketten ayrılır. Ama ilk mesaj *"Sakin ol, rollback yaptık, sistem ayakta. Pazartesi birlikte bakıp sistemin bu hataya nasıl izin verdiğini bulalım"* olursa, o gün takıma ömür boyu güveneceği bir mühendis kazanırsın.

Ders 1'de kaldıraç gücünü, Ders 2'de yetkisiz etkiyi konuştuk. Şimdi bu ikisinin üzerinde durduğu görünmez zemine iniyoruz: **Mentorluk, Pair Programming ve Psikolojik Güvenlik.** Üstelik 2027'de, Agentic Coding araçlarının saniyeler içinde yüzlerce satır Spring Boot kodu ürettiği bir çağda, insan insana mentorluk ve eşli programlama hiç olmadığı kadar kritik hale geldi. Çünkü yapay zekâ sentaksı kusursuz yazar ama **üretim ortamı sezgisi, mimari muhakeme ve "bilmiyorum" diyebilme cesareti** hâlâ insandan insana geçer.

## Psikolojik Güvenlik: "Kibar Olmak" Değil, Gerçeği Korkusuzca Söylemek

Psikolojik güvenlik çoğu zaman yanlış anlaşılır. Herkesin birbirine gülümsediği, kimsenin kimsenin kodunu eleştirmediği sahte bir nezaket ortamı **değildir**. Tam tersine, yüksek standartlarla yüksek güvenin birleşimidir: Bir Junior'ın toplantıda Principal mühendise *"Bu mimaride şu uç durumu atlamış olabilir miyiz?"* diye sorabilmesi ve bir hata yaptığında suçlanmadan hızla el kaldırabilmesidir.

| Mühendislik Anı | Düşük Psikolojik Güvenlik (Korku Kültürü) | Yüksek Psikolojik Güvenlik (Öğrenme Kültürü) |
| :--- | :--- | :--- |
| **Prod Kesintisi** | *"Kim bozdu?"* — Kişi aranır, hatalar gizlenir. | *"Sistem buna nasıl izin verdi?"* — Blameless postmortem yapılır. |
| **PR İncelemesi** | *"Bu ne biçim kod, temel şeyleri bilmiyorsun."* | *"Bu çağrı transaction içinde kalmış; şunu birlikte inceleyelim mi?"* |
| **Belirsiz Gereksinim** | Bilmediğini saklar, yanlış varsayımla 1 hafta kod yazar. | İlk 10 dakikada *"Bunu bilmiyorum, biri 5 dakika anlatabilir mi?"* der. |
| **AI Üretimi Kod** | Ajanın yazdığı kodu anlamadan utana sıkıla merge eder. | *"Ajan bunu önerdi ama Virtual Thread etkisinden emin değilim, bakalım mı?"* |

> **Altın Kural:** Psikolojik güvenlik, standartları düşürmek değil; insanları değil, **fikirleri ve sistemleri** korkusuzca masaya yatırabilmektir. Güvenli olmayan takımda insanlar hatayı önlemek için değil, *hata yaparken yakalanmamak* için çalışır.

## 2027'de Pair Programming: Driver, Navigator ve AI Ajanı

Eskiden Pair Programming iki kişilik bir danstı: **Driver** (klavyedeki kişi, taktik detaylara odaklanır) ve **Navigator** (büyük resme, uç durumlara ve mimariye bakan kişi). 2027'de masada sessiz bir üçüncü koltuk var: **AI Kodlama Ajanı.**

Eğer doğru yönetilmezse bu üçlü felakete dönüşebilir; ajan saniyede 200 satır üretir, kimse okumadan onaylar. Doğru kullanıldığında ise muazzam bir öğrenme motorudur:

```text
           ┌──────────────────────────────────────────┐
           │     2027'de Sağlıklı Pairing Akışı       │
           └──────────────────────────────────────────┘
   [Navigator (Mentor)]              [Driver (Mentee)]
   • Mimari sınır & riskler          • Klavyede kontrol onda
   • Sokratik sorular sorar          • Kararları sesli düşünür
   • Klavyeyi ASLA kapmaz!           • AI çıktısını sorgular
              │                             │
              └──────────┬──────────────────┘
                         ▼
               [AI Ajanı (Asistan)]
               • Boilerplate & Testcontainers iskeleti üretir
               • Asla körü körüne güvenilmez; ikili birlikte doğrular
```

Buradaki en kritik kural **klavyeyi kapmamaktır.** Karşındaki kişi biraz yavaş yazıyor diye *"Ver ben iki dakikada halledeyim"* dediğin an, eşli programlama biter ve sıkıcı bir canlı yayın izleme seansına dönüşür.

## Mentorlukta Sokratik Yaklaşım: Kod Üzerinden Gerçek Bir Örnek

İyi bir mentor cevabı altın tepside sunmaz; doğru soruyu sorarak karşısındakinin "Aha!" anını yaşamasını sağlar. Diyelim ki takımındaki bir geliştirici (belki de bir AI ajanının yardımıyla) Spring Boot 4.0 + Java 25 projesinde şöyle bir PR açtı:

```java
// ÖNCE: AI'ın veya acemi geliştiricinin yazdığı masum görünen ama tehlikeli kod
@Service
public class OrderProcessingService {

    private final OrderRepository orderRepository;
    private final RestClient fraudRestClient;

    public OrderProcessingService(OrderRepository orderRepository, RestClient fraudRestClient) {
        this.orderRepository = orderRepository;
        this.fraudRestClient = fraudRestClient;
    }

    @Transactional
    public Order placeOrder(OrderRequest request) {
        Order order = orderRepository.save(Order.pending(request));

        // DİKKAT: DB transaction'ı açıkken dış HTTP çağrısı yapılıyor!
        FraudResult result = fraudRestClient.post()
            .uri("/api/v1/fraud-check")
            .body(request)
            .retrieve()
            .body(FraudResult.class);

        order.applyFraudDecision(result.approved());
        return orderRepository.save(order);
    }
}
```

**Kötü PR yorumu:** *"Transaction içinde HTTP çağrısı yapılmaz, bunu hâlâ bilmiyor musun? Düzelt."* (Psikolojik güvenliği yıkar, nedenini öğretmez.)

**Mentorluk yapan PR yorumu:** *"Harika temiz bir akış olmuş! Küçük bir prod senaryosunu birlikte düşünelim: Fraud servisi anlık 4 saniye yavaşlarsa ve eşzamanlı 500 Virtual Thread bu metoda girerse, HikariCP veritabanı bağlantı havuzumuza ne olur? İstersen 15 dakika pair yapıp transaction sınırını daraltalım."*

Sonra 15 dakikalık eşli programlamada, klavye mentee'de kalarak kodu birlikte şu hale getirirsiniz:

```java
// SONRA: Transaction sınırı daraltılmış, dış çağrı izole edilmiş güvenli tasarım
@Service
public class OrderProcessingService {

    private final OrderRepository orderRepository;
    private final RestClient fraudRestClient;
    private final TransactionTemplate transactionTemplate;

    public OrderProcessingService(
            OrderRepository orderRepository,
            RestClient fraudRestClient,
            TransactionTemplate transactionTemplate) {
        this.orderRepository = orderRepository;
        this.fraudRestClient = fraudRestClient;
        this.transactionTemplate = transactionTemplate;
    }

    public Order placeOrder(OrderRequest request) {
        // 1. Kısa DB işlemi: sadece siparişi PENDING kaydet ve bağlantıyı hemen bırak
        Order pendingOrder = transactionTemplate.execute(
            status -> orderRepository.save(Order.pending(request))
        );

        // 2. Dış HTTP çağrısı: DB bağlantısı tutmadan, Virtual Thread üstünde özgürce çalışır
        FraudResult result = fraudRestClient.post()
            .uri("/api/v1/fraud-check")
            .body(request)
            .retrieve()
            .body(FraudResult.class);

        // 3. Kısa DB işlemi: sonucu kaydet
        return transactionTemplate.execute(status -> {
            pendingOrder.applyFraudDecision(result.approved());
            return orderRepository.save(pendingOrder);
        });
    }
}
```

Farkı gördün mü? Sadece bir bug'ı önlemekle kalmadın; o mühendise **Virtual Threads çağında veritabanı bağlantı havuzu kıtlığı** kavramını ömür boyu unutmayacağı şekilde öğrettin. Bir sonraki serviste bu hatayı kendisi yakalayıp başkasına öğretecek. İşte gerçek kaldıraç budur.

> **Mühendis Notu:** Mentorluk ile **Sponsorluk** arasındaki farkı unutma. Mentorluk, kişiyle *birlikteyken* ona rehberlik etmektir; sponsorluk ise o kişi *odada yokken* (terfi komitesinde, kritik proje atamasında) onun adını masaya koymaktır. Harika Staff mühendisler ikisini birden yapar.

## Sık Yapılan Hatalar ve Tuzaklar

- **Mikro-Yönetim Kılığında Mentorluk:** Her değişken adını, her satır tasarımını kendi stiline zorlamak. Mentee'nin senin klonun olmasına gerek yok; doğru prensipleri (test edilebilirlik, net sınırlar, güvenlik) koruduğu sürece kendi üslubunu geliştirmesine alan tanı.
- **Sürekli Pair Programming Dayatması:** Günde 8 saat kesintisiz pairing yapmak, özellikle içe dönük mühendisleri tüketir. Pairing'i stratejik anlara sakla: karmaşık domain modelleme, kritik prod bug avı, onboarding veya zorlu mimari geçişler.
- **Sahte Suçsuzluk (Fake Blamelessness):** Postmortem'de *"Suçlu aramıyoruz"* deyip sonra 1:1'de *"Ama sen de biraz daha dikkatli olsaydın"* demek güveni tek seferde yok eder. Suçsuzluk kültürünün testi, gerçekten büyük bir kesinti yaşandığında verdiğin tepkidir.
- **AI Tembelliğini Görmezden Gelmek:** Genç bir mühendisin ajanla ürettiği karmaşık kodu açıklamakta zorlandığını fark edip geçiştirmek ona iyilik değil kötülüktür. Pair seansında *"Bu satırın neden burada olduğunu bana anlatabilir misin?"* diye nazikçe sormak, gerçek ustalığın yolunu açar.

## Özet ve Altın Kurallar

- **Hataları sisteme fatura et, kişiye değil:** Prod kesintileri, eksik guardrail'leri (test, canary, circuit breaker) keşfetmek için pahalı ama altın değerinde fırsatlardır.
- **Önce soru sor, sonra yönlendir:** Sokratik kod incelemeleri, emir kipli yorumlardan çok daha kalıcı öğrenme sağlar.
- **Klavyeyi bırak, sabırlı ol:** Pair programming'de gerçek değer, mentee'nin düşünme kasını çalıştırmasıdır; senin hızlı yazman değil.
- **AI çağında "neden"i öğret:** Ajanlar "nasıl" sorusunu saniyeler içinde çözer; mentorların görevi "neden" ve "ne zaman patlar?" sezgisini aktarmaktır.
- **Kırılganlık göster:** Kıdemli bir mühendisin *"Bunu ben de bilmiyorum, birlikte dokümantasyona bakalım"* demesi, takımdaki psikolojik güvenliği tek cümlede tavan yaptırır.

## Pratik Görev

Bu hafta kendi takımında iki somut adım uygula:

1. **Sokratik PR İncelemesi:** İnceleyeceğin ilk orta veya büyük ölçekli PR'da, doğrudan *"Şunu şöyle değiştir"* demek yerine en az **iki adet yönlendirici soru** sor (örneğin: *"Bu sorgu 10 milyon satırda nasıl davranır?"* veya *"Bu dış servis 5 saniye yanıt vermezse ne olur?"*) ve mutlaka PR'da beğendiğin bir tasarımı açıkça öv.
2. **45 Dakikalık Hedefli Pairing:** Takımından daha az kıdemli bir arkadaşınla (veya farklı bir alandan bir uzmanla) 45 dakikalık bir eşli programlama seansı planla. Kural şu: **Klavye tamamen onda olacak**, sen sadece Navigator rolünde kalacaksın. Seans sonunda 5 dakika ayırıp *"Neyi farklı yapsaydık daha verimli olurdu?"* diye kısaca geri bildirim al.

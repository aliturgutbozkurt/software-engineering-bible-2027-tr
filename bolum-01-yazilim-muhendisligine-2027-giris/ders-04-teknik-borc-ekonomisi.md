# Bölüm 1 — Ders 4: Teknik Borç Ekonomisi: Ne Zaman Ödenir, Ne Zaman Alınır?

Bir mühendislik ekibinin ürün müdürüne (PM) şu cümleyi kurduğunu mutlaka duymuşsunuzdur: *"Kod tabanı çok kirlendi, bize 2 sprint verin, hiç yeni özellik çıkarmadan teknik borcu temizleyelim."* Ürün müdürünün aklından geçen ise şudur: *"İki ay boyunca müşteriye hiçbir şey vermeyeceğiz ve sonunda uygulama yine aynı görünecek, öyle mi?"*

Bu iletişimsizliğin sebebi teknik borcu "kirli kod" sanmamızdır. Oysa Ward Cunningham bu kavramı ortaya atarken bir temizlik benzetmesi değil, **finansal bir benzetme** yaptı. Finansta borç kendi başına kötü değildir: İşinizi büyütecek bir fırsatı yakalamak için düşük faizli kredi çekmek akıllıcadır; ama geri ödeme planı olmadan tefeci faiziyle borçlanmak şirketi batırır.

Ders 2’de otonom ajanların kod üretimini nasıl hızlandırdığını, Ders 3’te ise değer akışındaki darboğazları inceledik. 2027’de teknik borç yönetimi her zamankinden daha kritik; çünkü yapay zekâ araçları sayesinde **eskiden 6 ayda biriktirdiğimiz mimari borcu artık bir öğleden sonrada üretebiliyoruz.**

## Teknik Borcun Dört Yüzü (2027 Kuadrantı)

Her kötü kod "stratejik teknik borç" değildir; bazen sadece özensizliktir. Martin Fowler’ın ünlü matrisini 2027 gerçekleriyle güncellediğimizde hangi borcu ne zaman alabileceğimiz netleşir:

| Tür | Bilinçli (Deliberate) | Bilinçsiz (Inadvertent) |
| :--- | :--- | :--- |
| **Sağduyulu (Prudent)** | **"Şimdi piyasaya çıkalım, sonra öderiz."** <br>*Örn:* Yeni kampanya modülünde kural motoru yerine şimdilik `switch` ile çıkıp, tutarsa dinamikleştirmek. (**İyi borç**) | **"Şimdi öğrendik, keşke böyle yapsaydık."** <br>*Örn:* Sistem büyüyünce Spring Modulith sınırlarını daha iyi ayırmak gerektiğini fark etmek. (**Doğal öğrenme**) |
| **Pervasız (Reckless)** | **"Tasarım ve teste vaktimiz yok!"** <br>*Örn:* Ödeme servisinde timeout ve idempotency olmadan canlıya çıkmak. (**Tefeci faizi**) | **"Katmanlı mimari de neymiş?"** <br>*Örn:* AI ajanının ürettiği birbirine yapışık 800 satırlık sınıfları incelemeden merge etmek. (**Sessiz felaket**) |

> **Altın Kural:** Stratejik bir teknik borç almanın üç şartı vardır: **Bilinçli** alınmalı, **yazılı** kaydedilmeli (ADR veya geri ödeme biletiyle) ve **ne zaman ödeneceği** baştan tanımlanmalıdır. Aksi halde buna borç değil, ihmal denir.

## Ne Zaman Ödenir? Faiz Oranı = Değişim Sıklığı × Karmaşıklık

Mühendislerin en büyük hatası, sistemdeki her eski kodu temizlemeye çalışmaktır. Oysa teknik borcun "faizi", o koda **ne sıklıkla dokunduğunuzla** doğru orantılıdır.

```text
  DEĞİŞİM SIKLIĞI (Git Churn)
       ▲
  Yüksek│  [ Güvenli Bölge ]        │  [ KRİTİK HOTSPOT! ]
       │  Temiz & sık değişen kod   │  Karmaşık + her sprint değişiyor
       │  (Sadece koru)             │  ──▶ HEMEN ÖDE (Yüksek Faiz!)
       ├────────────────────────────┼─────────────────────────────────
  Düşük │  [ İdeal Bölge ]          │  [ UYUYAN BORÇ ]
       │  Temiz & stabil kod        │  Çirkin ama 2 yıldır dokunulmadı
       │  (Dokunma)                 │  ──▶ ÖDEME! (Faiz ≈ %0)
       └────────────────────────────┴─────────────────────────────────▶
                  Düşük                         Yüksek      KARMAŞIKLIK
```

Yılda bir kez çalışan ve hiç değişmeyen eski bir raporlama sınıfı ne kadar çirkin olursa olsun **faiz üretmez**; onu refactor etmek zaman kaybıdır. Buna karşılık her hafta yeni kampanya eklenen `OrderPricingService` karmaşıksa veya her istekte veritabanına 50 gereksiz sorgu atıp FinOps bulut faturanızı şişiriyorsa, her gün bileşik faiz ödüyorsunuz demektir.

## Büyük Yeniden Yazım Yerine Kontrollü Ödeme (Java & Spring Boot)

"Her şeyi çöpe atıp sıfırdan yazalım" (Big Rewrite) cümlesi yazılım tarihinin en pahalı tuzağıdır; genelde 1 yıl sonra elinizde ikisi de yarım kalmış **iki** sistem olur. Bunun yerine yüksek faizli borcu **kademeli ve ölçülebilir** biçimde ödersiniz.

Örneğin, yüksek trafikli bir Spring Boot servisinde zamanla birikmiş klasik bir **performans + tasarım borcuna** bakalım:

```java
// BORÇLU KOD: Her sipariş için N+1 veritabanı sorgusu + Entity dışarı sızıyor
@Service
public class LegacyOrderQueryService {

    private final OrderRepository orderRepository;

    public LegacyOrderQueryService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Deprecated(since = "2027.1", forRemoval = true)
    @Transactional(readOnly = true)
    public List<OrderSummaryDto> getRecentOrders(UUID customerId) {
        return orderRepository.findTop20ByCustomerIdOrderByCreatedAtDesc(customerId)
                .stream()
                // Her döngüde lazy-load tetiklenir: 1 + 20 = 21 SQL sorgusu!
                .map(o -> new OrderSummaryDto(o.getId(), o.getItems().size(), o.getTotal()))
                .toList();
    }
}
```

Bu borç iki yerden faiz keser: Geliştirici bu koda her alan eklediğinde yavaşlar ve PostgreSQL CPU maliyeti (FinOps) gereksiz yere 10 kat artar. Bunu tüm uygulamayı durdurmadan, Spring Data JPA **DTO Projection** ve Java `record` ile tek bir küçük PR’da ödeyebilirsiniz:

```java
public record OrderSummaryView(UUID orderId, long itemCount, BigDecimal total) {}

public interface OrderReadRepository extends Repository<OrderEntity, UUID> {

    @Query("""
           select new com.company.order.OrderSummaryView(
               o.id, count(i.id), o.total
           )
           from OrderEntity o
           left join o.items i
           where o.customerId = :customerId
           group by o.id, o.total, o.createdAt
           order by o.createdAt desc
           """)
    List<OrderSummaryView> findRecentSummaries(UUID customerId, Limit limit);
}
```

Tek bir sorgu, sıfır lazy-loading sürprizi, %80 daha az bellek tüketimi ve değişmez (`record`) bir sözleşme! Üstelik eski metodu `@Deprecated(since = "2027.1", forRemoval = true)` ile işaretleyip Ders 3’te gördüğümüz gibi aşamalı geçişle eski çağıranları güvenle yeniye taşıyabilirsiniz.

> **Mühendis Notu:** Teknik borcu ürün ekibine "kod çok çirkin" diye değil, **ekonomik sonuçlarıyla** anlatın: *"Bu sorgu borcunu 2 günde ödersek, checkout p99 gecikmesi 420 ms’ten 45 ms’e düşecek ve aylık RDS faturamızdan \$1.800 tasarruf edeceğiz."* Finansal dil her zaman kapı açar.

## Sık Yapılan Hatalar ve Tuzaklar

- **"Teknik Borç Sprinti" Beklemek:** Temizliği her zaman "bir sonraki sprinte" ertelemek, o sprintin asla gelmemesi demektir. Bunun yerine her geliştirme döngüsünde kapasitenin sabit %15–20’sini sürekli iyileştirmeye ayırın (İzci Kuralı: *Kodu bulduğundan biraz daha temiz bırak*).
- **AI Kopya-Yapıştır Şişkinliği (Cognitive Debt):** 2027’de ajanların birkaç saniyede ürettiği benzer ama hafifçe farklı 5 yardımcı sınıfı "nasılsa çalışıyor" diye bırakmak. Bakım anında hangi sınıfın gerçek kaynak (source of truth) olduğunu kimse bilemez.
- **Sıfır Faizli Kodu Refactor Etmek:** Hiç değişmeyen, kimseye zararı olmayan stabil bir modülü "modern görünsün" diye yeniden yazıp yeni bug’lar üretmek.
- **Sürüm Borcunu (Upgrade Debt) Biriktirmek:** Java 17’den 21–25 LTS’e veya Spring Boot 3.x’ten 4.0’a geçişi yıllarca ertelemek. Küçük adımlarla yapılan güncellemeler ucuzdur; 4 yıl atlayarak yapılan yükseltmeler tam bir kâbustur.

## Özet ve Altın Kurallar

- **Borç bir araçtır, günah değil:** Pazar fırsatını yakalamak için bilinçli ve planlı borç almak akıllıca bir mühendislik kararı olabilir.
- **Önceliği faiz belirler:** Git geçmişinde en sık değişen ve en çok hata üreten *hotspot* alanlarını önce temizleyin; uyuyan kodu rahat bırakın.
- **Büyük yeniden yazımlardan kaçının:** `@Deprecated` sözleşmeleri, izole projeksiyonlar ve küçük PR’larla borcu iş akışını durdurmadan ödeyin.
- **İş ve FinOps diliyle konuşun:** Teknik borcu teslimat hızı, arıza oranı ve bulut maliyeti cinsinden ölçün.

## Pratik Görev

Çalıştığınız bir Git deposunun kök dizininde son 6 ayda en çok değiştirilen ilk 10 dosyayı şu komutla bulun:

```bash
git log --since="6 months ago" --name-only --pretty=format: | sort | uniq -c | sort -rn | head -n 10
```

Listede zirvede çıkan **en karmaşık 1 Java sınıfını** seçin ve şu kısa borç değerlendirmesini yapın:
1. Bu sınıf neden sürekli değişiyor? (Tek Sorumluluk ihlali mi, yoksa eksik soyutlama mı?)
2. Bu sınıfın ekibe veya bulut faturasına ödettiği somut "faiz" nedir?
3. Tüm sınıfı yeniden yazmadan, sadece **yarım günde** yapılabilecek en yüksek getirili tek iyileştirmeyi (örneğin bir `record` projeksiyonu, bir metodun ayrıştırılması veya eksik bir Testcontainers testi) uygulayın.

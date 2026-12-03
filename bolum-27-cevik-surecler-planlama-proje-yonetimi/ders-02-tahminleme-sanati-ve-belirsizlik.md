# Bölüm 27 — Ders 2: Tahminleme (Estimation) Sanatı ve Belirsizlik Yönetimi

Kariyerimdeki en pahalı cümle sadece altı kelimeden oluşuyordu: *"Alt tarafı bir webhook ekleyeceğiz, iki gün sürer."* Bir e-ticaret platformunda yeni bir ödeme sağlayıcısına geçiyorduk. İlk gün kod gerçekten bitti. İkinci gün sağlayıcının sandbox ortamının production'dan farklı JSON döndürdüğünü fark ettik. Beşinci gün idempotency anahtarlarının 10 dakika sonra sıfırlandığını gördük. On dördüncü gün hâlâ üçüncü parti ekiple mailleşiyorduk. İki günlük iş, tam üç haftada canlıya çıktı.

Sorun benim kötü kod yazmam değildi; sorun **tahminleme (estimation)** kavramını **taahhüt (commitment)** sanmamdı. Mühendisler "tahmin" dediğinde akıllarında *"her şey yolunda giderse muhtemelen şu kadar sürer"* vardır. İş birimleri ise aynı cümleyi *"o gün pazarlama kampanyasını başlatabiliriz, billboard'ları bastıralım"* diye duyar.

Ders 1'de Story Point enflasyonunun takımları nasıl yanılttığını görmüştük. Bu derste, yazılım mühendisliğinin en sancılı sorusuna — *"Bu ne zaman biter?"* — bilim, olasılık teorisi ve modern Java araçlarıyla nasıl yetişkin, dürüst ve yüksek isabetli yanıtlar vereceğimizi konuşacağız.

## Neden Yazılım Tahminleri Sürekli Şaşar?

Yazılım geliştirme, bir duvara tuğla örmeye benzemez; aynı tuğlayı bin kez üst üste koymazsınız. Her yeni özellik, daha önce çözülmemiş bir kombinasyondur. Bu yüzden yazılım projelerinde iki evrensel doğa yasası hüküm sürer:

1. **Planlama Yanılgısı (Planning Fallacy):** İnsan beyni iyimserdir. Tahmin yaparken "en iyi senaryoyu" (happy path) hayal eder; kod inceleme beklemesini, flaky CI testlerini, izinleri, acil prod hatalarını ve üçüncü parti API sürprizlerini hesaba katmaz.
2. **Belirsizlik Konisi (Cone of Uncertainty):** Projenin başında belirsizlik en üst düzeydedir (4x'e kadar sapma normaldir). Belirsizlik ancak kodu yazmaya, entegre etmeye ve kullanıcıya göstermeye başladıkça daralır.

```text
Tahmin Sapması
  +4x │\
      │ \
  +2x │  \__
      │     \____
   1x ├──────────\_____________________  Gerçek Maliyet
      │     ____/
  -2x │  __/
      │ /
  -4x │/
      └──────┬──────────┬──────────┬───► Zaman
           Fikir     Spike /    İlk Dikey
                    Prototip      Dilim
```

2027'de Agentic Coding araçları kod yazma süresini kısaltsa da belirsizlik konisini ortadan kaldırmaz. Yapay zekâ bir Spring Boot servisini 15 dakikada üretebilir; ama eski bir Oracle veritabanındaki belgesiz trigger'ı veya hukuk ekibinin EU AI Act uyumluluk talebini sihirli biçimde öngöremez.

> **Altın Kural:** Asla tek bir tarih veya tek bir saat vermeyin. Tek nokta tahmini bir tahmin değil, şans oyunudur. Her zaman **olasılıksal bir aralık ve güven seviyesi** sunun: *"Elimizdeki veriye göre %50 olasılıkla 3 hafta, %85 olasılıkla 5 hafta içinde tamamlanır."*

## Tahminleme Teknikleri: T-Shirt'ten Monte Carlo Simülasyonuna

Her karar aynı hassasiyeti gerektirmez. Bir yol haritası (roadmap) toplantısında saat hesabı yapmak nasıl saçmaysa, kritik bir regülasyon teslim tarihini sadece "bence medium" diyerek geçiştirmek de o kadar tehlikelidir.

| Teknik | Ne Zaman Kullanılır? | Girdi | Çıktı | En Büyük Tuzak |
| :--- | :--- | :--- | :--- | :--- |
| **T-Shirt Sizing (S/M/L/XL)** | Çeyreklik yol haritası, erken önceliklendirme | Ekip sezgiseli, benzer geçmiş işler | Kaba büyüklük sırası | XL işleri bölmeden sprint'e almak |
| **Üç Nokta / PERT** | Riskli ve belirsiz tekil mühendislik işleri | İyimser (O), Olası (M), Kötümser (P) | Ağırlıklı ortalama `(O + 4M + P) / 6` | Kötümser senaryoyu yeterince gerçekçi tutmamak |
| **#NoEstimates (Sağ-Boyutlandırma)** | Olgun Kanban/Scrum takımları | İşleri küçük, benzer parçalara bölme + geçmiş hız | Haftalık tamamlanan iş sayısı (Throughput) | Dev işleri bölmeden "hepsi 1 iş" saymak |
| **Monte Carlo Simülasyonu** | Yayın tarihi, yönetim taahhüdü, bütçe planı | Son 8–12 haftalık gerçek Throughput verisi | P50 / P85 / P95 teslimat tarihleri | Veri setine tatil veya ekip değişimini yansıtmamak |

**Monte Carlo Simülasyonu**, 2027'de veri odaklı mühendislik liderlerinin gizli silahıdır. Mantığı şaşırtıcı derecede basittir: Ekibiniz son 10 haftada haftada sırasıyla `[4, 6, 3, 5, 7, 2, 5, 4, 6, 5]` adet iş öğesi (PR/story) bitirdiyse, önünüzdeki 25 iş öğesinin kaç haftada biteceğini tahmin etmek için bilgisayar bu geçmiş listeden rastgele haftalar çekerek projeyi **10.000 kez simüle eder**. Sonuçta elinizde duygudan ve politikadan arınmış saf bir olasılık dağılımı olur.

## Java & Spring Boot ile Monte Carlo Teslimat Tahmincisi

Tahminlemeyi "bence 3 hafta" tartışmasından çıkarıp 50 satırlık deterministik bir mühendislik aracına dönüştürebiliriz. Ders 1'de topladığımız akış verilerini kullanan, modern Java 25 ve Spring Boot tabanlı bir Monte Carlo tahmin servisi şöyle görünür:

```java
package dev.bible.agile.estimation;

import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDate;
import java.util.Arrays;
import java.util.List;
import java.util.random.RandomGenerator;

public record ForecastRequest(
        int remainingItems,
        List<Integer> historicalWeeklyThroughput,
        LocalDate startDate,
        int simulations
) {
    public ForecastRequest {
        if (remainingItems <= 0) {
            throw new IllegalArgumentException("Kalan iş sayısı 0'dan büyük olmalıdır.");
        }
        if (historicalWeeklyThroughput == null || historicalWeeklyThroughput.isEmpty()) {
            throw new IllegalArgumentException("En az 1 haftalık geçmiş throughput verisi gerekir.");
        }
        if (historicalWeeklyThroughput.stream().allMatch(v -> v <= 0)) {
            throw new IllegalArgumentException("Geçmiş veride en az bir hafta pozitif teslimat olmalıdır.");
        }
        if (simulations < 1_000) {
            simulations = 10_000;
        }
    }
}

public record ForecastResult(
        int p50Weeks,
        LocalDate p50Date,
        int p85Weeks,
        LocalDate p85Date,
        int p95Weeks,
        LocalDate p95Date
) {}

@Service
public class MonteCarloForecastService {

    private final RandomGenerator random = RandomGenerator.getDefault();

    public ForecastResult forecast(ForecastRequest req) {
        int[] results = new int[req.simulations()];
        List<Integer> history = req.historicalWeeklyThroughput();

        for (int i = 0; i < req.simulations(); i++) {
            int completed = 0;
            int weeks = 0;
            while (completed < req.remainingItems()) {
                int sample = history.get(random.nextInt(history.size()));
                completed += sample;
                weeks++;
            }
            results[i] = weeks;
        }

        Arrays.sort(results);

        int p50 = percentile(results, 0.50);
        int p85 = percentile(results, 0.85);
        int p95 = percentile(results, 0.95);

        return new ForecastResult(
                p50, req.startDate().plusWeeks(p50),
                p85, req.startDate().plusWeeks(p85),
                p95, req.startDate().plusWeeks(p95)
        );
    }

    private int percentile(int[] sorted, double p) {
        int index = (int) Math.ceil(p * sorted.length) - 1;
        return sorted[Math.clamp(index, 0, sorted.length - 1)];
    }
}

@RestController
@RequestMapping("/api/v1/forecasts")
public class ForecastController {

    private final MonteCarloForecastService forecastService;

    public ForecastController(MonteCarloForecastService forecastService) {
        this.forecastService = forecastService;
    }

    @PostMapping
    public ForecastResult calculate(@RequestBody ForecastRequest request) {
        return forecastService.forecast(request);
    }
}
```

Bu servisin güzelliği şuradadır: Ürün yöneticisi *"Peki kapsamı 25 işten 18'e indirirsek lansman ne zaman olur?"* dediğinde, toplantıda tahmin yarıştırmak yerine POST isteğini günceller ve **P85 tarihinin 2 hafta öne çekildiğini** saniyeler içinde görürsünüz.

> **Mühendis Notu:** Mühendislik taahhütleri için **P85** değerini baz alın. P50 yazı-tura atmaktır — her iki projeden birinde sözünüzü tutamazsınız. P85 ise hem gerçekçi hem güven vericidir.

## Belirsizliği Yönetmek: Spike'lar ve Dikey Dilimler

Tahminleme sadece tarih söylemek değil, **riski erkenden söndürmektir**. Bir projede belirsizliği düşürmenin en etkili üç pratiği vardır:

- **Zaman Kutulu Keşif (Time-Boxed Spike):** Bilinmeyen bir teknoloji veya üçüncü parti entegrasyon varsa, *"önce 2 günlük bir spike açalım"* deyin. 2027'de Agentic Coding araçları sayesinde 1–2 günde çalışan, atılabilir (throwaway) bir prototip üretip performans, güvenlik ve API kısıtlarını gerçek ortamda doğrulayabilirsiniz. Spike'ın çıktısı prod kodu değil, **karar ve bilgidir**.
- **Önce En Riskli Parça (Risk-First / Steel Thread):** Ekipler genelde kolay işleri (login ekranı, CRUD endpoint'i) ilk haftalarda bitirip "yüzde 60 bitti!" yanılgısına kapılır. Oysa asıl risk en sondaki entegrasyondadır. İlk haftada uçtan uca ince bir **dikey dilim (steel thread)** kurup en riskli entegrasyonu canlı ortamda doğrulayın.
- **Kapsamı Kıs, Kaliteyi Asla:** Tarih sabitse ve sürpriz çıktıysa, testleri silmek veya güvenlik taramasını atlamak kısa vadeli illüzyondur; teknik borç faizi sizi ertesi hafta yakalar. Pazarlık her zaman **kapsam (scope)** üzerinden yapılır.

## Gerçek Hayatta Ne Zaman Patlar?

Tahminleme süreçlerinin sahada en sık çökme nedenleri şunlardır:

1. **Çapa Etkisi (Anchoring Bias):** Bir yönetici *"Bu iş 1 haftada biter değil mi?"* diye sorarsa, ekip bilinçaltında 1 haftaya çıpalanır ve gerçekte 4 hafta sürecek işi 1,5 hafta diye tahmin eder. Tahmin isterken asla önceden sayı söylemeyin.
2. **Görünmez İşleri Unutmak:** Geliştiriciler sadece kod yazmayı tahmin eder. Oysa PR inceleme, Testcontainers ile entegrasyon testi, veritabanı migration'ı, feature flag temizliği, FinOps maliyet kontrolü ve dokümantasyon toplam sürenin en az %40'ıdır.
3. **Kişi-Ay Yanılgısı (Brooks Yasası):** Geç kalan bir yazılım projesine yeni geliştirici eklemek, projeyi daha da geciktirir. Çünkü mevcut ekip yeni gelenlere onboarding yaparken hız kaybeder.
4. **Tahmini Güncellememek:** İlk gün yapılan tahmine kutsal metin gibi sarılmak hatadır. Her büyük keşif veya kapsam değişikliğinde Monte Carlo simülasyonunu yeniden çalıştırıp paydaşlara **erken haber** verin. Kötü haber bekledikçe güzelleşmez.

## Özet ve Altın Kurallar

- **Tahmin ≠ Taahhüt:** Tahmin bir olasılık dağılımıdır; taahhüt ise bu dağılımdan (genellikle P85) bilinçli olarak seçilen bir iş kararıdır.
- **Tek sayı değil, aralık verin:** Her zaman güven aralığı (P50 / P85) ile konuşun; belirsizliği gizlemeyin, görünür kılın.
- **Geçmiş veriye güvenin:** Sezgisel Story Point pazarlıkları yerine ekibin gerçek Throughput verisiyle Monte Carlo simülasyonu çalıştırın.
- **Bilinmeyeni erkenden öldürün:** Zaman kutulu spike'lar ve en riskli parçayı içeren ince dikey dilimlerle belirsizlik konisini hızla daraltın.

## Pratik Görev

Ekibinizin (veya kendi yan projenizin) son **8 haftasında** her hafta tamamladığı iş öğesi (kapatılan issue veya birleştirilen özellik PR'ı) sayısını çıkarın. Yukarıdaki `MonteCarloForecastService` sınıfını bir Spring Boot projesinde (veya basit bir JUnit 5 testinde) çalıştırarak sıradaki **20 iş öğesi** için P50, P85 ve P95 teslimat tarihlerini hesaplayın. Ardından şu deneyi yapın: En kötü haftanıza (örneğin 1 iş biten bir tatil/incident haftası) bir hafta daha ekleyin ve P85 tarihinin nasıl etkilendiğini gözlemleyin — kuyruk riskinin (tail risk) takvimleri nasıl kaydırdığını kendi gözlerinizle göreceksiniz.

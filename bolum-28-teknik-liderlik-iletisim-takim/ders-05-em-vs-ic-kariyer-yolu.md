# Bölüm 28 — Ders 5: Mühendislik Yönetimi (EM) vs. Bireysel Katkıcı (IC) Kariyer Yolu

Bir gün yöneticin 1:1 görüşmede kahvesinden bir yudum alıp o kader sorusunu sorar: *"Takım büyüyor, yeni bir Engineering Manager'a ihtiyacımız var. Bu rolü düşünür müsün, yoksa Staff yolunda mı devam etmek istersin?"* O an kafanda iki ses tartışmaya başlar. Birincisi: *"Yönetici olursam artık kod yazamam, teknik kaslarım erir!"* İkincisi: *"Yönetici olmazsam kariyerim tıkanır mı, terfi ve maaş tavanına çarpar mıyım?"*

Eski usul şirketlerde "yönetici olmak" tek terfi yoluydu; iyi bir geliştiriciyi ödüllendirmek için elinden klavyeyi alıp ona performans değerlendirme formları verirlerdi. Sonuç? Hem harika bir mühendis kaybedilir hem de mutsuz bir yönetici kazanılırdı. 2027'nin olgun mühendislik organizasyonlarında ise **Mühendislik Yönetimi (EM)** bir "terfi" değil, **tamamen farklı bir mesleğe yatay geçiş**tir. Ders 1'den bu yana konuştuğumuz teknik liderlik, yetkisiz etki, psikolojik güvenlik ve karar alma kasları, şimdi seni kariyerinin en önemli yol ayrımına getiriyor.

## Çift Raylı Merdiven ve "Sarkaç" Gerçeği

Modern mühendislik kariyeri tek bir merdiven değil, paralel ilerleyen **iki raydır**: Bireysel Katkıcı (IC — Individual Contributor) ve Mühendislik Yönetimi (EM). Üstelik en iyi haber şu: Bu karar **Ders 4'te konuştuğumuz Tek Yönlü Kapı değildir.** Sektörün en etkili liderlerinin çoğu kariyerinde **Mühendis/Yönetici Sarkacı (The Pendulum)** çizer — birkaç yıl EM yapıp organizasyonel zekâ kazanır, sonra Staff/Principal olarak tekrar derin tekniğe döner veya tam tersini yapar.

```text
                        ┌─▶ Staff Müh. ──▶ Principal Müh. ──▶ Distinguished
                        │       ▲                 ▲
  Junior ─▶ Mid ─▶ Senior       │  (Sarkaç /      │  (Yatay Geçişler
                        │       ▼   Pendulum)     ▼   Normal ve Sağlıklı!)
                        └─▶ Eng. Manager ─▶ Sr. EM / Director ─▶ VP Eng.
```

İki yolun gerçekçi karşılaştırmasına bakalım:

| Boyut | Bireysel Katkıcı (Staff / Principal IC) | Mühendislik Yöneticisi (EM / Director) |
| :--- | :--- | :--- |
| **Ana Sistem** | Teknik sistemler, mimari, kod tabanı | İnsan sistemleri, takım sağlığı, teslimat ve bütçe |
| **Başarı Ölçütü** | Teknik kaldıraç, mimari dayanıklılık, sistem ölçeği | Takımın büyümesi, öngörülebilir teslimat, düşük turnover |
| **Günlük Enerji** | Derin odaklanma (deep work), karmaşık teknik problemler | 1:1'ler, işe alım, kariyer koçluğu, paydaş hizalama |
| **En Zor Yanı** | Yetkisiz etki kurmak, belirsiz teknik yön çizmek | Zor performans konuşmaları, işten çıkarma, çatışma yönetimi |
| **2027 Agentic Etkisi** | AI ajanlarının mimari sınırlarını, Spring AI/MCP ve guardrail'leri yönetir | Daha küçük, yüksek kaldıraçlı (AI destekli) takımların bilişsel yükünü ve FinOps/EU AI Act uyumunu yönetir |

> **Altın Kural:** "İnsanlarla uğraşmayı sevmiyorum" diye IC olma — Ders 2 ve 3'te gördüğün gibi Staff+ IC de yoğun şekilde insanlarla çalışır. Aynı şekilde "Artık kod yazmaktan sıkıldım" diye de EM olma; yöneticilik koddan kaçış değil, insanların kariyerine ve mutluluğuna karşı ağır bir sorumluluktur.

## EM ve Staff IC Ortaklığı: Aynı Takıma İki Farklı Mercek

En yüksek performanslı takımlarda EM ile Staff IC birbirinin rakibi değil, **pilot ve yardımcı pilot** gibidir. İkisi de aynı sistemin sağlığını izler ama farklı sinyallere tepki verir:

- **EM sorar:** *"Bu çeyrek kimi terfiye hazırlıyoruz? Takımda on-call yorgunluğu var mı? Ürün ekibiyle önceliklerimiz çakışıyor mu? Bütçemiz ve işe alım planımız ne durumda?"*
- **Staff IC sorar:** *"Spring Modulith sınırlarımız temiz mi? p99 gecikmesi neden tırmanıyor? Java 25 + Virtual Threads geçişi için doğru sıra ne? Hangi teknik borç 6 ay sonra bizi kilitleyecek?"*

Bu iki bakış açısının aynı veri modeli üzerinde nasıl ayrıştığını modern bir Java 25 / Spring Boot 4.0 mühendislik sağlığı (Engineering Health) servisiyle somutlaştıralım:

```java
package com.acme.platform.health;

import org.springframework.stereotype.Service;

import java.time.Duration;
import java.util.List;

@Service
public class TeamHealthAdvisor {

    public sealed interface HealthSignal permits TechnicalSignal, OrganizationalSignal {}

    public record TechnicalSignal(
        String serviceName,
        Duration p99Latency,
        double errorBudgetBurnRate
    ) implements HealthSignal {}

    public record OrganizationalSignal(
        String teamName,
        Duration medianPrWaitTime,
        int weeklyAfterHoursPages
    ) implements HealthSignal {}

    public record ActionRecommendation(String ownerRole, String summary) {}

    public List<ActionRecommendation> triage(List<HealthSignal> signals) {
        return signals.stream()
            .map(this::routeToOwner)
            .toList();
    }

    private ActionRecommendation routeToOwner(HealthSignal signal) {
        return switch (signal) {
            case TechnicalSignal(var svc, var p99, var burn) when burn > 2.0 || p99.toMillis() > 800 ->
                new ActionRecommendation(
                    "Staff IC",
                    svc + " servisinde SLO/gecikme alarmı: mimari darboğazı ve Resilience4j/DB profilini incele."
                );

            case OrganizationalSignal(var team, var prWait, var pages) when pages > 5 ->
                new ActionRecommendation(
                    "EM + Staff IC (Ortak)",
                    team + " takımında on-call yanması (" + pages + " gece alarmı): EM sprint yükünü azaltır, IC kök nedeni kalıcı çözer."
                );

            case OrganizationalSignal(var team, var prWait, _) when prWait.toHours() > 24 ->
                new ActionRecommendation(
                    "Engineering Manager",
                    team + " PR bekleme süresi yüksek: takım içi iş yükü dengesini ve review kültürünü 1:1'lerde ele al."
                );

            default ->
                new ActionRecommendation("Takım", "Sinyaller sağlıklı aralıkta; rutin takibe devam.");
        };
    }
}
```

Kodun ortasındaki `OrganizationalSignal` + `pages > 5` dalına dikkat et: **En kritik problemler iki rolün kesişiminde çözülür.** Gece yarısı 5 kez pager çalan bir takımda EM tek başına "biraz dinlenin" dese kök neden çözülmez; Staff IC tek başına gece gündüz kod yazıp düzeltse takım o sırada tükenir. EM sprint'te alan açar, Staff IC mimari yangını söndürür.

## 2027'de Hangisini Seçmelisin? Üç Dürüst Test

Kendi yolunu seçerken unvanların parıltısına değil, **günlük enerjini neyin doldurduğuna** bak. Kendine şu üç soruyu dürüstçe sor:

1. **Enerji Testi:** Akşam eve döndüğünde hangisi seni daha çok heyecanlandırır? Zorlu bir dağıtık sistem bug'ını OpenTelemetry izleriyle çözüp mimariyi zarifçe sadeleştirmek mi; yoksa zorlanan bir takım arkadaşının 6 aylık gelişim planını kurup onun ilk büyük projesini başarıyla teslim edişini izlemek mi?
2. **Geri Bildirim Döngüsü Testi:** Kod yazarken geri bildirim hızlıdır — test yeşil yanar, derleyici geçer, prod metriği düzelir. Yöneticilikte ise geri bildirim döngüsü aylarca sürer; bazen bir 1:1 konuşmasının meyvesini dokuz ay sonra görürsün. Bu belirsizlikle barışık mısın?
3. **Teknik Yakınlık Testi:** 2027'de küçük ve AI destekli takımlarda EM'lerin teknik bağlamdan tamamen kopması lüksü kalmadı; yine de kritik üretim yolunda (critical path) her gün kod yazmayacaksın. Başkalarının yazdığı kodu ve kararları sadece uzaktan destekleyip direksiyonu onlara bırakmaya hazır mısın?

> **Mühendis Notu:** Eğer EM olmayı ciddi şekilde düşünüyorsan, önce bir **Tech Lead** veya **Geçici/Vekil EM (Interim EM)** dönemi iste. Kendi şirketinde 3–6 ay boyunca 1:1'ler, sprint planlama ve performans geri bildirimi süreçlerine ortak olarak suyu test et; beğenmezsen IC rayına tertemiz geri dönersin.

## Sık Yapılan Hatalar ve Tuzaklar

- **Gölge Tech Lead Olarak Kalan EM:** EM olup hâlâ takımın en kritik Java/Spring Boot modüllerini kendisi yazmaya çalışan yönetici, hem PR'larda darboğaz olur hem de ekibinin büyümesini engeller. Yöneticiliğe geçtiysen, takımı kodlayarak değil **ortamı ve insanları güçlendirerek** kazanacaksın.
- **Yönetici Olmadan Yönetim Yapmaya Çalışan IC:** Staff mühendis olarak başka bir mühendisin maaşına, iznine veya performans notuna müdahale etmeye çalışmak sınır ihlalidir. Teknik yön çizersin ama insan yönetimi yetkisi EM'dedir.
- **Unvan ve Ego İçin Yanlış Ray Seçmek:** Sadece "Manager" kelimesi CV'de daha büyük duruyor diye kod tutkusunu gömmek, birkaç yıl içinde derin bir mesleki tükenmişliğe yol açar. Olgun şirketlerde Principal mühendis, Director seviyesinde etki ve gelir elde eder.
- **Sarkacı Başarısızlık Sanmak:** EM'likten tekrar IC'ye dönmek bir "tenzili rütbe" değildir. Yönetici şapkasını takmış bir Staff mühendis; iş önceliklerini, işe alımı ve paydaş psikolojisini içeriden bilen nadir bir süper güce sahip olur.

## Özet ve Altın Kurallar

- **EM bir terfi değil, kariyer değişikliğidir:** Teknik derinlikten insan, organizasyon ve teslimat sistemlerine geçiş yaparsın.
- **Kariyer tek yönlü değildir:** Mühendis/Yönetici Sarkacı sayesinde her iki dünyada da tecrübe kazanıp kendine en çok yakışan rayda derinleşebilirsin.
- **İki rol birbirini tamamlar:** EM "kimi, ne zaman ve nasıl büyütüyoruz" sorusuna; Staff IC "neyi, hangi mimariyle ve nasıl ölçekliyoruz" sorusuna liderlik eder.
- **Enerji kaynağını takip et:** Kısa vadeli unvan yerine, önümüzdeki 3 yıl boyunca her pazartesi sabahı masana seni heyecanla oturtacak işi seç.
- **Önce dene, sonra karar ver:** Sorumluluğu küçük adımlarla (mentorluk, işe alım mülakatları, proje liderliği) test ederek kendi doğal ağırlık merkezini keşfet.

## Pratik Görev

Bu hafta sonu kendine 30 dakikalık sessiz bir kahve molası ayır ve bir **Kariyer Enerji Denetimi (Energy Audit)** yap:

1. Son bir ayda yaptığın tüm işleri iki sütuna ayır: **Beni Enerjilendirenler** (kod tasarımı, mimari RFC, derin debug, 1:1 koçluk, strateji toplantısı, işe alım vb.) ve **Enerjimi Emenler**.
2. Önümüzdeki 6 ay için tek bir net hipotez belirle (*"Staff IC yolunda derinleşeceğim"* veya *"EM yolunu test edeceğim"*) ve bir sonraki 1:1 görüşmende yöneticinle paylaşmak üzere bu hipotezi doğrulayacak **iki somut sorumluluk** (örneğin: bir çapraz-takım RFC sahipliği veya yeni bir geliştiricinin onboarding/mentorluk liderliği) talep et.

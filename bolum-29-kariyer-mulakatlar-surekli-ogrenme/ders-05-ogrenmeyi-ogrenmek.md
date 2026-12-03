# Bölüm 29 — Ders 5: Hızlı Değişen Teknolojide Öğrenmeyi Öğrenmek: Bilgi Filtreleme Stratejisi

Sabah kahvenizi alıp X (Twitter), Hacker News veya LinkedIn'i açıyorsunuz: *"Yeni çıkan X-Agent framework'ünü öğrenmeyen yazılımcılar 6 aya işsiz kalacak!"*, *"PostgreSQL öldü, yaşasın Y-DB!"*, *"Spring Boot yerine Z diline geçtik, %400 hızlandık!"* Öğle yemeğine varmadan 14 tarayıcı sekmesi açmış, hiçbirini bitirememiş ve Ders 4'te uyardığımız o tanıdık **AI FOMO'su** yüzünden yorgun düşmüşsünüz.

2027'de bir yazılım mühendisinin en büyük problemi bilgiye erişmek değil, **bilgi selinden sağ çıkmaktır**. Her hafta yeni bir LLM sürümü, yeni bir MCP eklentisi ve yeni bir JavaScript/Python paketi duyurulurken her şeyi öğrenmeye çalışmak, yangın hortumundan su içmeye benzer. Kıdemli ve Staff+ mühendislerin sırrı "daha hızlı okumaları" değil, **acımasızca filtreleyebilmeleridir**.

Bölüm 29'un bu son dersinde, 2027'nin baş döndüren hızında hem güncel kalıp hem derinleşmenizi sağlayacak **Bilgi Filtreleme Stratejisi**ni, Lindy Etkisi'ni ve yapay zekâyı pasif bir kopya makinesi yerine kişisel bir Sokratik öğretmene nasıl dönüştüreceğinizi inceleyeceğiz.

## Lindy Etkisi: Neye Derinleşmeli, Neyi Sadece İzlemeli?

Bilgiyi filtrelemenin en güçlü pusulası **Lindy Etkisi**dir: *Bir teknoloji veya kavram ne kadar uzun süredir hayattaysa, gelecekte de o kadar uzun süre hayatta kalma olasılığı yüksektir.*

Bu kuralı Ders 1'deki **Comb-Shaped** uzmanlaşma modelinizle birleştirdiğinizde, öğrenme bütçenizi nasıl böleceğiniz berraklaşır:

| Kategori | Yarılanma Ömrü | 2027 Örnekleri | Öğrenme Stratejisi |
| :--- | :--- | :--- | :--- |
| **Temel İlkeler (Lindy Yüksek)** | 15–30+ yıl | İlişkisel cebir, TCP/HTTP/3, eşzamanlılık, dağıtık tutarlılık, güvenlik (OAuth 2.1 / Zero Trust) | **Derinlemesine öğren (Just-in-Case):** Kitap oku, kaynak kod/RFC incele |
| **Olgun Ekosistemler** | 5–15 yıl | Java 21–25 LTS, Spring Boot 3.4+/4.0, PostgreSQL (+ `pgvector`), OpenTelemetry, Kubernetes | **Üretim pratiğiyle ustalaş:** Gerçek projede, profiler ve Testcontainers ile pekiştir |
| **Yükselen Standartlar** | 2–5 yıl | Spring AI, MCP (Model Context Protocol), Passkeys, EU AI Act uyumlu mimariler | **Kontrollü deney (Trial):** Hafta sonu küçük POC yap, sınırlarını gör |
| **Hype & Haftalık Araçlar** | 3–12 ay | "X'i öldüren" yeni wrapper'lar, 200 yıldızlı gizemli agent kütüphaneleri | **Sadece radarda tut (Assess/Hold):** Gerçek ihtiyaç doğana kadar dokunma |

> **Altın Kural:** Öğrenme zamanınızın **%70'ini yavaş değişen temellere ve olgun ekosisteme**, **%20'sini yükselen standartlara**, **en fazla %10'unu ise deneysel hype teknolojilerine** ayırın. Temeli sağlam bir mühendis yeni bir aracı 2 günde kavrar; temeli zayıf bir mühendis her yeni hype dalgasında sıfırdan başlar.

## Kişisel Bilgi Filtreleme Boru Hattı (JIT vs. JIC)

Öğrenmede iki farklı mod vardır: **Just-in-Case (Ne Olur Ne Olmaz)** ve **Just-in-Time (Tam Zamanında)**. Junior dönemlerde her şeyi "ne olur ne olmaz" diye yer imlerine kaydederiz; sonuç 400 okunmamış makale ve suçluluk hissidir. Staff+ mühendisler ise çok net bir filtreleme boru hattı çalıştırır:

```text
  [ Günlük Bilgi Akışı: Haberler, Bloglar, Duyurular, Sosyal Medya ]
                                  │
                                  ▼
             ┌─────────────────────────────────────────┐
             │  FİLTRE 1: Haftalık Kürasyon (Haftada   │ ──► Günlük feed'i kapat!
             │  1-2 kaliteli bülten + resmi changelog) │
             └─────────────────────────────────────────┘
                                  │
                                  ▼
             ┌─────────────────────────────────────────┐
             │  FİLTRE 2: 6 Ay Testi                   │ ──► "Önümüzdeki 6 ayda
             │  (İşimde veya hedef rolümde lazım mı?)  │     lazım değilse -> ARŞİVLE"
             └─────────────────────────────────────────┘
                                  │ (Evet ise)
                                  ▼
             ┌─────────────────────────────────────────┐
             │  AKTİF ÖĞRENME: İnşa Et + Kır + Anlat   │ ──► Küçük POC + Ders 3'teki
             │  (Sadece okuyarak öğrenme yanılsaması!) │     gibi kısa bir not/yazı
             └─────────────────────────────────────────┘
```

Sadece video izleyerek veya makale okuyarak bir teknolojiyi öğrendiğinizi sanmak, yüzme kitabı okuyup havuza atlamaya benzer (**yetkinlik yanılsaması — illusion of competence**). Gerçek öğrenme, parmaklarınız klavyeye değip ilk derleme hatasını veya ilk üretim anomalisini çözdüğünüz anda başlar.

## Yapay Zekâyı Kopya Makinesi Değil, Sokratik Öğretmen Olarak Kullanmak

2027'de AI araçları öğrenmeyi hem 5 kat hızlandırabilir hem de tamamen öldürebilir. Eğer AI'a *"Bana Spring Modulith ile olay tabanlı modül yaz"* deyip kopyala-yapıştır yapıyorsanız, kaslarınız erir. Ama AI'ı **size doğrudan cevap vermeyen, yanlış varsayımlarınızı soruyla yakalayan bir Sokratik mentor** olarak kurgularsanız, dünyanın en sabırlı Principal Engineer'ı cebinizde demektir.

Bunu Spring Boot 3.4+/4.0 ve **Spring AI (`ChatClient`)** ile kendi kişisel öğrenme aracınıza dönüştürmek sadece birkaç düzine satır modern Java kodu gerektirir:

```java
package com.bible.career.learning;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

import java.util.List;

public record StudyTopic(String concept, String currentUnderstanding, MasteryLevel targetLevel) {
    public enum MasteryLevel { FOUNDATIONAL, PRODUCTION_READY, ARCHITECTURAL }
}

public record SocraticFeedback(
        List<String> detectedGaps,
        String challengingQuestion,
        String miniLabExercise
) {}

@Service
public class SocraticLearningCoach {

    private final ChatClient chatClient;

    public SocraticLearningCoach(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder
                .defaultSystem("""
                        Sen kıdemli bir Principal Java & Dağıtık Sistemler mühendisisin.
                        Kullanıcıya asla doğrudan ders kitabı cevabı veya tam çalışan çözüm verme.
                        Bunun yerine:
                        1. Kullanıcının açıklamasındaki gizli yanlış varsayımları ve eksikleri tespit et.
                        2. Onu doğru sonuca kendisinin ulaşmasını sağlayacak keskin bir soru sor.
                        3. 15 dakikada Java 25 / Spring Boot ile deneyebileceği küçük bir kırılma testi öner.
                        """)
                .build();
    }

    public SocraticFeedback evaluateUnderstanding(StudyTopic topic) {
        // Spring AI Structured Output: LLM yanıtını doğrudan tip güvenli Java record'una bağla
        return chatClient.prompt()
                .user(u -> u.text("""
                        Konu: {concept}
                        Hedef Seviye: {level}
                        Benim Mevcut Anlayışım: {understanding}
                        """)
                        .param("concept", topic.concept())
                        .param("level", topic.targetLevel().name())
                        .param("understanding", topic.currentUnderstanding()))
                .call()
                .entity(SocraticFeedback.class);
    }
}
```

Buradaki mimari güzelliğe bakın: `Spring AI`'ın `.entity(SocraticFeedback.class)` yeteneğiyle serbest metin yerine doğrudan tip güvenli bir Java `record`'u alıyorsunuz. Bir konuyu okuduktan sonra (örneğin *Java 25 Virtual Threads ile JDBC bağlantı havuzu boyutu ilişkisi*) anladığınızı kendi cümlelerinizle yazıp bu koça verdiğinizde, size nerede çuvalladığınızı ve bunu kanıtlayacak 15 dakikalık mini laboratuvarı anında çıkarır.

> **Mühendis Notu:** Bir teknolojiyi gerçekten öğrenip öğrenmediğinizi test etmenin en ucuz yolu **Feynman Tekniği**dir: Konuyu boş bir sayfaya, hiçbir kaynağa bakmadan 5 paragrafta anlatın. Takıldığınız veya "işte orada sihirli bir şey oluyor" dediğiniz yer, tam olarak çalışmanız gereken boşluktur.

## Sık Yapılan Hatalar ve Tuzaklar

- **Eğitim Cehennemi (Tutorial Hell):** 40 saatlik kursları %1.5 hızda izleyip tek satır özgün kod yazmamak. Bir kursun %20'sini izleyip hemen kendi küçük projenizi kurmaya başlayın; takıldıkça geri dönün.
- **Kişisel Tech Radar'ı Olmamak:** Karşınıza çıkan her yeni araca "hadi hafta sonu bakayım" demek odağınızı parçalar. Kendi 4 sütunlu listenizi (`Adopt / Trial / Assess / Hold`) tutun ve `Trial` sütununda aynı anda **en fazla 2 konu** bulundurun.
- **Sadece İkincil Kaynaklardan Beslenmek:** Herkesin birbirinden kopyaladığı özet bloglar yerine; Java JEP dokümanlarını, Spring Boot sürüm notlarını (release notes), PostgreSQL resmi dokümantasyonunu ve kaliteli mühendislik postmortem'lerini okuyun.
- **Notları Mezarlığa Çevirmek:** Notion veya Obsidian'da binlerce kopyalanmış sayfa biriktirip bir daha hiç açmamak. Notlarınız kopya arşivi değil, **kendi cümlelerinizle damıtılmış kısa karar kartları** olsun.

## Özet ve Altın Kurallar

- 2027'de rekabet avantajı her şeyi okumak değil, **Lindy Etkisi ile yüksek kaliteli filtreleme** yapmaktır.
- Öğrenme bütçenizi **%70 temel ve olgun ekosistem, %20 yükselen standartlar, %10 deneysel teknoloji** şeklinde dengeleyin.
- **Just-in-Case** kaygısıyla yer imi biriktirmek yerine, **Just-in-Time** ve aktif üretim (inşa et, kır, belgele) döngüsünü benimseyin.
- AI araçlarını sizin yerinize düşünen bir koltuk değneği değil, **eksiklerinizi yakalayan Sokratik bir öğretmen** olarak kullanın.

## Pratik Görev

Bu bölümü somut bir sistemle kapatmak için bu akşam 30 dakikada kendi **2027 Kişisel Teknoloji Radarı**nızı oluşturun:

1. Tek sayfalık bir Markdown dosyası (`tech-radar-2027.md`) açın ve 4 başlık ekleyin: **Derinleşiyorum (Adopt)**, **Deniyorum (Trial — maks. 2 konu)**, **İzliyorum (Assess)** ve **Şimdilik Görmezden Geliyorum (Hold)**.
2. Son bir ayda tarayıcınızda açık kalan veya "sonra okurum" diye kaydettiğiniz tüm linkleri bu 4 kovaya dağıtın — `Hold` sütununa gönül rahatlığıyla en az 5 hype konusunu atın.
3. `Trial` sütunundaki tek bir konuyu seçin; hafta sonu 2 saat ayırıp küçük bir Spring Boot POC'si yazın ve ardından boş bir sayfaya **kaynağa bakmadan 10 maddelik öğrenme özeti** çıkarın.

Tebrikler! **Bölüm 29** boyunca kariyer haritanızı çizdiniz, 2027'nin modern mülakatlarına hazırlandınız, açık kaynak ve yazarlıkla güven inşa etmeyi öğrendiniz, tükenmişliğe karşı kalkanlarınızı kurdunuz ve öğrenme motorunuzu kalibre ettiniz. Artık teknoloji ne kadar hızlı değişirse değişsin, direksiyon sizin elinizde.

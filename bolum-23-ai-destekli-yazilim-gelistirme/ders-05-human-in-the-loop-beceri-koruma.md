# Bölüm 23 — Ders 5: İnsan Döngüde (Human-in-the-Loop): Sorumluluk, Güven ve Beceri Kaybını Önleme

Havacılık psikolojisinde çok ünlü bir kavram vardır: **Otomasyon Paradoksu (Automation Paradox).** Modern bir yolcu uçağı, uçuşun %95'inden fazlasını otopilotla kusursuz biçimde yönetir. Peki havayolları neden kokpitte hâlâ iki yüksek eğitimli pilot tutuyor? Çünkü her şey normalken otopilot harikadır; ama fırtınada sensörler çelişkili veri üretmeye başladığında uçağı kurtaracak olan şey insanın muhakemesidir — *tabii pilot yıllarca sadece "Onayla" tuşuna basıp uçuş kaslarını köreltmediyse!*

2027'de yazılım mühendisliği tam olarak bu kokpitte oturuyor. Ders 1'den Ders 4'e kadar kodlama ajanlarıyla nasıl spesifikasyon yazacağımızı, prototipi üretime nasıl sertleştireceğimizi, kod tabanını AI dostu hale nasıl getireceğimizi ve eski sistemleri nasıl modernize edeceğimizi gördük. Şimdi bölümün en kritik sorusuna geldik: **Her şeyi bu kadar hızlı üreten ajanların ortasında, insan mühendisin yeri, sorumluluğu ve geleceği nerede?**

## "AI Yazdı" Bir Mazeret Değildir: Hesap Verebilirlik ve Güven

Production'da müşteri verisi sızdığında, ödeme servisi çift çekim yaptığında veya bir güvenlik açığı patladığında kimse Postmortem toplantısında *"Kusura bakmayın, ajan öyle önermişti"* cümlesini ciddiye almaz. `git blame` kimin adını gösteriyorsa ve o PR'a `Approve` butonuna kim bastıysa, **mühendislik sorumluluğu %100 ona aittir.**

Üstelik 2027'de bu artık sadece etik bir mesele değil, yasal bir gerçekliktir. **EU AI Act** ve sektörel regülasyonlar, yüksek etkili sistemlerde **insan gözetimini (human oversight)** ve kararların **denetlenebilirliğini (auditability)** zorunlu kılar. Güven körü körüne verilmez; risk seviyesine göre kalibre edilir:

| Değişiklik / Karar Riski | Örnekler | İnsan Döngüde (HITL) Seviyesi | Doğrulama Gereksinimi |
| :--- | :--- | :--- | :--- |
| **Düşük Risk** | Dokümantasyon, test verisi, lokal stil temizliği | **Human-on-the-Loop** (Gözetim) | Otomatik CI + hızlı diff kontrolü |
| **Orta Risk** | Yeni iş kuralı, REST/MCP endpoint, lokal refactoring | **Human-in-the-Loop** (Aktif Onay) | Spec uyumu + kapsamlı PR incelemesi |
| **Yüksek Risk** | Auth/OAuth 2.1, ödeme, DB migration, PII, prod config | **Çift Göz + Manuel Kapı** | Kıdemli onay + güvenlik taraması + audit log |

> **Altın Kural:** Bir PR'a `Approve` bastığınızda imzaladığınız sözleşme *"AI güzel yazmış"* değildir; **"Bu kodun her satırını anlıyorum, risklerini tarttım ve gece 03.00'te production'da savunabilirim"** taahhüdüdür. Anlamadığınız kodu asla merge etmeyin.

## Sistemin İçinde Human-in-the-Loop Tasarlamak

İnsan döngüde (HITL) yaklaşımı yalnızca GitHub PR süreçleriyle sınırlı değildir; **yapay zekâ destekli Spring Boot uygulamalarımızın çalışma zamanında (runtime)** da temel bir mimari desendir. Örneğin bir finans veya sağlık platformunda AI destekli bir karar motoru, düşük riskli ve yüksek güvenli işlemleri otomatik onaylayabilir; ancak belirli bir tutarın üzerindeki veya düşük güven skorlu (confidence) kararları insan uzman onayına yönlendirmelidir:

```text
[ AI Önerisi: Aksiyon + Güven Skoru ]
                 |
                 v
       +-------------------+
       |  Policy Gate      |  (Tutar, Rol, Güven Eşiği)
       +-------------------+
          /             \
  (Düşük Risk &      (Yüksek Risk veya
   Yüksek Güven)      Düşük Güven)
        /                 \
       v                   v
+----------------+  +---------------------------+
| Otomatik İşle  |  | PENDING_HUMAN_APPROVAL    |
| + Audit Log    |  | -> Uzman Kuyruğu + Audit  |
+----------------+  +---------------------------+
```

Bunu Java 25 ve Spring Boot 3.4+ ile temiz, tip güvenli ve EU AI Act denetimlerine hazır biçimde şöyle kodlarız:

```java
package com.example.governance;

import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

@Service
public class AiDecisionGate {

    private static final BigDecimal AUTO_APPROVE_LIMIT = new BigDecimal("2500.00");
    private static final double MIN_AUTO_CONFIDENCE = 0.92;

    private final ApplicationEventPublisher auditPublisher;

    public AiDecisionGate(ApplicationEventPublisher auditPublisher) {
        this.auditPublisher = auditPublisher;
    }

    public record ProposedAction(UUID traceId, String actionType, BigDecimal financialImpact,
                                 double modelConfidence, String rationale) {}

    public sealed interface GateOutcome permits GateOutcome.AutoApproved, GateOutcome.RequiresHumanReview {
        record AutoApproved(UUID traceId, Instant decidedAt) implements GateOutcome {}
        record RequiresHumanReview(UUID traceId, String reason) implements GateOutcome {}
    }

    public record AiDecisionAuditEvent(UUID traceId, String decision, double confidence, Instant timestamp) {}

    public GateOutcome evaluate(ProposedAction action) {
        boolean withinLimit = action.financialImpact().compareTo(AUTO_APPROVE_LIMIT) <= 0;
        boolean highConfidence = action.modelConfidence() >= MIN_AUTO_CONFIDENCE;

        if (withinLimit && highConfidence) {
            auditPublisher.publishEvent(new AiDecisionAuditEvent(
                    action.traceId(), "AUTO_APPROVED", action.modelConfidence(), Instant.now()));
            return new GateOutcome.AutoApproved(action.traceId(), Instant.now());
        }

        String reason = !withinLimit ? "Finansal etki otomatik onay eşiğini aşıyor"
                                     : "Model güven skoru insan denetimi gerektiriyor";

        auditPublisher.publishEvent(new AiDecisionAuditEvent(
                action.traceId(), "ESCALATED_TO_HUMAN", action.modelConfidence(), Instant.now()));
        return new GateOutcome.RequiresHumanReview(action.traceId(), reason);
    }
}
```

> **Mühendis Notu:** İnsan denetimini tasarlarken en büyük düşmanınız **onay yorgunluğudur (alert/approval fatigue)**. Bir uzmanın önüne günde 400 tane önemsiz onay ekranı düşürürseniz, beyin otomatik pilota geçer ve 401. kritik hataya da bakmadan "Onayla" tıklar. İnsan dikkatini yalnızca yüksek etkili ve belirsiz kararlar için saklayın.

## Beceri Kaybını (Skill Atrophy) Önlemek: Mühendislik Kaslarını Zinde Tutmak

2027'nin en sessiz ama en tehlikeli tehdidi **beceri körelmesidir (skill atrophy)**. Aylar boyunca tek bir SQL sorgusunu elle optimize etmemiş, hiç bellek dökümü (heap dump) analiz etmemiş, her hatayı ajana çözdürmüş bir mühendis; ajanın tıkandığı o nadir ama felaket niteliğindeki production krizinde tamamen savunmasız kalır.

Bu yüzden kendi mühendislik zindeliğimizi ve ekibimizin gelişimini bilinçli olarak korumak zorundayız:

1. **Tasarım Kasını Asla Devretmeyin:** Ders 1'deki Spec'leri ve `sealed interface` / `record` kontratlarını önce kendi zihninizde şekillendirin. AI sizin yerinize düşünmemeli, sizin düşüncenize hız kazandırmalıdır.
2. **Sokratik Modu Kullanın:** Özellikle yeni bir konuda çalışırken ajana *"Çözümü yaz"* yerine *"Bu deadlock'un olası 3 kök nedenini açıkla ama kodu değiştirme"* deyin.
3. **"Anlat Bakalım" (Explain-Back) Kuralı:** PR incelemelerinde (özellikle junior ve mid geliştiricilerle) *"Bu `@Transactional` propagasyonu neden `REQUIRES_NEW`?"* veya *"Bu indeks neden bileşik (composite)?"* sorularını sorun. AI'ın yazdığı kodu savunabilen mühendis öğrenir; savunamayan kopyalayıp yapıştırıyordur.
4. **Haftalık "AI-Free" Antrenman:** Haftada en az 2 saat boyunca (örneğin bir algoritma, bir performans darboğazı veya yeni bir domain modeli çizerken) tüm kodlama ajanlarını kapatıp tamamen kendi zihninizle kod yazın.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Otomasyon Yanlılığı (Automation Bias):** AI'ın kendinden çok emin, akıcı ve kibar açıklamalarına kanıp gerçek veritabanı veya güvenlik etkisini kontrol etmemek.
2. **Devasa AI PR'ları:** Tek seferde 1.800 satır değiştiren bir PR'ı insanın sağlıklı incelemesi biyolojik olarak mümkün değildir. Ders 1 ve Ders 3'te konuştuğumuz gibi, küçük ve odaklı dikey dilimler halinde çalışın.
3. **Junior Yetiştirmeyi Bırakmak:** *"AI zaten junior işlerini yapıyor"* diyerek genç mühendis alımını ve mentorluğu durduran şirketler, 5 yıl içinde ajanları denetleyecek kıdemli mühendis bulamayacak.
4. **Gölge AI (Shadow AI) Kullanımı:** Şirket politikası dışındaki araçlara müşteri PII verisi, kaynak kodu veya gizli anahtar yapıştırmak, saniyeler içinde ağır veri ihlaline yol açar.

## Özet ve Altın Kurallar

- **Sorumluluk devredilemez.** Ajanlar kod üretebilir, test çalıştırabilir ve öneri sunabilir; ama mühendislik ve yasal hesap verebilirlik daima insana aittir.
- **Güven değil, doğrulama ölçeklenir.** Risk matrisi, çalışma zamanı onay kapıları (`AiDecisionGate`) ve değiştirilemez audit log'lar, HITL mimarisinin omurgasıdır.
- **Onay yorgunluğuyla savaşın.** Küçük PR'lar ve yüksek sinyalli onay kuyrukları, insan dikkatinin gerçekten işe yaramasını sağlar.
- **Beceri kaybına karşı bilinçli antrenman yapın.** Ajanlar en çok, temel bilgisayar bilimleri ve sistem tasarımı kasları güçlü olan mühendisleri süper kahramana dönüştürür.

## Pratik Görev

Ekibinizle (veya bireysel çalışma düzeninizde) bu hafta uygulayacağınız 1 sayfalık bir **"AI Kullanım ve İnsan Gözetimi Anlaşması"** oluşturun ve şu iki adımı hayata geçirin:

1. Repodaki `PULL_REQUEST_TEMPLATE.md` dosyasına şu iki kontrol maddesini ekleyin: `[ ] AI tarafından üretilen tüm kritik satırları anladım ve production sorumluluğunu alıyorum` ve `[ ] Risk seviyesi (Düşük/Orta/Yüksek) belirtildi`.
2. Önümüzdeki hafta sonu veya sakin bir öğleden sonra, 90 dakikalık bir **"AI-Free Mühendislik Seansı"** yapın: Tüm kodlama ajanlarını kapatın ve küçük bir Spring Boot bileşenini (örneğin yukarıdaki `AiDecisionGate` için bir rate-limit ve audit repository entegrasyonunu) yalnızca resmi dokümantasyon ve kendi bilginizle yazın. Hangi kaslarınızın hâlâ jilet gibi, hangilerinin paslanmaya başladığını bizzat gözlemleyin.

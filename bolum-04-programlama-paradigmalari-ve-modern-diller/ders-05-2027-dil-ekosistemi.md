# Bölüm 4 — Ders 5: 2027 Dil Ekosistemi: Java, Go, Rust, TypeScript ve Python Ne Zaman Seçilir?

On iki kişilik bir startup düşün. Başlangıçta harika bir fikirleri var ama teknik toplantıda "CV Odaklı Geliştirme (Resume-Driven Development)" virüsü yayılıyor: *"Fatura servisini Rust ile yazalım, bellekten tasarruf ederiz! Auth servisi Go olsun, çok havalı! Bildirim servisi TypeScript, raporlama Python, ana çekirdek Java!"* Altı ay sonra ortaya çıkan tablo şu: 5 farklı CI/CD hattı, 5 farklı OpenTelemetry konfigürasyonu, birbirinin nöbetini devralamayan yorgun mühendisler ve 12 MB RAM tüketen o "ışık hızındaki" Rust servisinin zamanının %96'sını 45 milisaniyelik bir PostgreSQL sorgusunu bekleyerek geçirmesi...

Bölüm 4 boyunca modern programlama paradigmalarını — OOP, Fonksiyonel Programlama, Cebirsel Tip Sistemleri ve Virtual Threads'i — modern Java & Spring Boot üzerinden iliklerimize kadar işledik. Şimdi helikoptere binip 2027 yılının tüm yazılım dil ekosistemine tepeden bakma zamanı. Çünkü bir Staff Engineer, "En iyi dil hangisi?" sorusuna asla tek bir isimle cevap vermez; **"Hangi problem, hangi ekip ve hangi FinOps bütçesi için?"** diye sorar.

---

## 2027 Dil Karar Matrisi: 5 Dev, 5 Süper Güç

2027 yılında dil seçimini etkileyen dev bir yeni faktör daha var: **Agentic Coding (Yapay Zekâ Destekli Geliştirme)**. AI kod asistanları, güçlü statik tip sistemine ve zengin derleyici geri bildirimine sahip dillerde (Java, Rust, TypeScript, Go) kendi hatalarını saniyeler içinde yakalayıp düzeltebiliyor; gevşek tipli dinamik dillerde ise sessiz runtime hataları üretme eğilimi çok daha yüksek.

İşte 2027'nin 5 ana oyuncusu ve gerçek dünyadaki konumları:

| Dil | Süper Gücü | FinOps (RAM / Başlatma) | Eşzamanlılık Modeli | En Doğru Kullanım Alanı |
| :--- | :--- | :--- | :--- | :--- |
| **Java (21–25 LTS)** | Olgun ekosistem (Spring Boot 4.0, Modulith, Spring AI), üstün JIT optimizasyonu | Orta (Project Leyden AOT / GraalVM ile çok düşük) | **Virtual Threads** + Structured Concurrency | Kurumsal çekirdek sistemler, fintech, yüksek hacimli B2B/B2C mikroservisler |
| **Go** | Basitlik, tek statik binary, hızlı derleme, bulut-yerel standart | Çok düşük (~15–30 MB, ms açılış) | **Goroutines** + Channels | Kubernetes operatörleri, CLI araçları, API Gateway, sidecar proxy'ler |
| **Rust** | Garbage Collector'sız bellek güvenliği, sıfır P99.9 gecikme sıçraması | En düşük (~5–15 MB, native hız) | `async/await` (Tokio) | Veritabanı motorları, yüksek frekanslı ticaret, WebAssembly, Python/JS altyapı araçları |
| **TypeScript** | Frontend tekeli, uçtan uca tip paylaşımı | Düşük–Orta (Node/Bun/Deno) | Tek thread Event Loop | Web UI, BFF (Backend for Frontend), hafif Edge / Serverless fonksiyonları |
| **Python** | Yapay zekâ, ML ve veri bilimi ekosistemi tekeli | Orta–Yüksek (C++/Rust eklentileriyle hızlanır) | `asyncio` + Free-Threaded (3.13+) | ML eğitimi (PyTorch), LLM/RAG deneyleri, veri bilimi, ML inference sarmalayıcıları |

> **Altın Kural:** Çekirdek iş mantığın (Core Domain) için ekibinin en derin bildiği, sıkıcı derecede güvenilir ve güçlü tipli tek bir ana dil seç. İkinci bir dili mimariye ancak **10 katlık yapısal bir avantaj** (örneğin Python'da PyTorch eğitimi veya Rust'ta milisaniye altı proxy) sunduğunda dahil et.

---

## Her Dilin Gerçek Sahnesi (ve Ne Zaman Seçilmemeli?)

- **Java (21–25 LTS + Spring Boot):** Ders 1'den 4'e kadar gördüğümüz gibi 2027'nin Java'sı artık 2010'un hantal Java'sı değil. `record`, `sealed interface`, Pattern Matching, Virtual Threads ve Spring Modulith birleştiğinde; karmaşık iş kuralları, uzun ömürlü ekip projeleri, güçlü güvenlik (Spring Security / OAuth 2.1) ve sürdürülebilirlik açısından hâlâ rakipsiz. **Ne zaman seçilmez?** 5 MB boyutunda tek dosyalık bir CLI aracı yazarken veya tarayıcı içinde çalışacak UI kodunda.
- **Go:** Platform Engineering ve Cloud-Native dünyasının İsviçre çakısıdır. Bir mühendis bir haftada üretken hâle gelir. **Ne zaman seçilmez?** Çok katmanlı, zengin domain kuralları (DDD) ve karmaşık tip ifadeleri gerektiren dev iş sistemlerinde tip sistemi zamanla kısıtlayıcı gelebilir.
- **Rust:** Bellek güvenliğini derleme zamanında garanti eden mühendislik şaheseri. Bugün Python'un `ruff`/`uv` araçlarından JavaScript'in `oxc` derleyicisine kadar tüm ekosistemin motoru Rust ile yazılıyor. **Ne zaman seçilmez?** Ürün-pazar uyumu arayan bir SaaS'ın standart CRUD ve iş akışı servislerinde — *borrow checker* ile savaşırken rakiplerin piyasayı ele geçirebilir.
- **TypeScript:** Web dünyasının tartışmasız dili. Next.js/React ön yüzü ile API arasındaki BFF katmanında ortak şema paylaşımı mükemmel hız kazandırır. **Ne zaman seçilmez?** Ağır CPU hesaplamaları veya yüksek güvenlikli, çok katmanlı finansal çekirdek işlemlerde.
- **Python:** Yapay zekâ çağının tartışmasız başkenti. **Ne zaman seçilmez?** Yüzlerce geliştiricinin aynı anda dokunduğu, yüksek eşzamanlılık ve katı işlem bütünlüğü (ACID) gerektiren çekirdek ödeme/ERP sistemlerinde.

---

## Pragmatik Çok Dilli (Polyglot) Mimari: Spring Boot Merkezli Entegrasyon

2027'de olgun bir teknoloji şirketinin kazanan mimarisi ne "her şey tek dil" fanatizmidir ne de "her servis başka dil" kaosudur. **Pragmatik Polyglot** yaklaşımda, her dil yalnızca en güçlü olduğu katmanda görev alır ve aradaki iletişim standart protokollerle (HTTP/3, gRPC, MCP) ve ortak OpenTelemetry izlemeyle kurulur:

```text
[Web / Mobil UI]  ──▶  TypeScript (Frontend + BFF)
        │
        ▼  (HTTP/3 + OAuth 2.1 / Passkeys)
[Çekirdek İş Mantığı] ──▶  Java 25 + Spring Boot 4.0 + Spring Modulith
        │                  (Ödeme, Sipariş, Abonelik, PostgreSQL + pgvector)
        ├─────────▶  [AI / Fraud Inference]  ──▶  Python (FastAPI / vLLM)
        └─────────▶  [Edge Proxy / Telemetry] ──▶  Go / Rust
```

Örneğin Java & Spring Boot çekirdek servisimiz, Python ile yazılmış bir dolandırıcılık (Fraud) ML modeline **Spring Boot'un deklaratif `@HttpExchange` arayüzü** ve **Resilience4j** devre kesicisiyle tereyağından kıl çeker gibi bağlanır:

```java
package com.bible.fraud.infrastructure;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.service.annotation.HttpExchange;
import org.springframework.web.service.annotation.PostExchange;

import java.math.BigDecimal;

public record FraudCheckRequest(String orderId, String userId, BigDecimal amount, String country) {}
public record FraudScoreResponse(double riskScore, String decision) {} // ALLOW, REVIEW, BLOCK

@HttpExchange(url = "/internal/v1/fraud", accept = "application/json", contentType = "application/json")
public interface PythonFraudClient {

    @PostExchange("/score")
    @CircuitBreaker(name = "fraudMlService", fallbackMethod = "fallbackScore")
    FraudScoreResponse evaluate(@RequestBody FraudCheckRequest request);

    // Python ML servisi yavaşlarsa veya çökerse ödeme akışını kilitleme!
    default FraudScoreResponse fallbackScore(FraudCheckRequest req, Throwable ex) {
        return new FraudScoreResponse(0.5, "REVIEW");
    }
}
```

Üstelik LLM orkestrasyonu ve araç çağırma (MCP — Model Context Protocol) için artık mecburen Python'a geçmene bile gerek yok; **Spring AI**, Java/Spring Boot içinden doğrudan LLM sağlayıcıları, vektör veritabanları (`pgvector`) ve MCP sunucularıyla konuşmanı standart hâle getirdi.

> **Mühendis Notu:** "Java çok RAM yiyor, bulut faturamızı patlatır" argümanı 2015'ten kalma bir fosildir. 2027'de **Project Leyden (AOT Cache)**, **CRaC** ve **GraalVM Native Image** ile Spring Boot servisleri milisaniyelerde açılıyor. FinOps hesabını yaparken şunu unutma: Bir pod'da fazladan harcanan 256 MB RAM ayda 3 dolar tutar; yanlış dil seçimi yüzünden 2 hafta geciken bir özellik ise şirkete 30.000 dolara mal olur.

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Dil Hayvanat Bahçesi (Polyglot Sprawl):** Küçük bir ekipte 4–5 farklı backend dili kullanmak. Her yeni dil; ayrı linter, ayrı güvenlik taraması (SBOM/CVE), ayrı kütüphane güncelleme yükü ve ayrı işe alım maliyeti demektir.
2. **"Hello World" Benchmark Aldatmacası:** Bir dilin sentetik HTTP benchmark'ında saniyede 500.000 istek karşılamasına aldanıp, gerçek uygulamanın darboğazının veritabanı indeksleri ve ağ gecikmesi olduğunu unutmak.
3. **AI Prototipini Doğrudan Çekirdek Backend Yapmak:** Veri bilimcilerin 2 günde Python ile yazdığı harika RAG prototipini alıp üzerine faturalandırma, yetkilendirme, çoklu kiracı (multi-tenancy) ve muhasebe yazmaya çalışmak. Prototipi izole bir ML/AI servisi olarak tut; kurumsal omurgayı sağlam bir mühendislik temeline kur.
4. **İşe Alım ve Ekip Gerçekliğini Yoksaymak:** Piyasada deneyimli mühendisini bulamadığın bir dille kritik sistem kurarsan, o sistemi yazan kişi işten ayrıldığında elinde kimsenin dokunmaya cesaret edemediği bir kara kutu kalır.

---

## Özet ve Altın Kurallar

- **Dil bir din değil, mühendislik aracıdır:** Seçimini fanatizme göre değil; iş yüküne, ekip yetkinliğine, işe alım pazarına ve toplam sahip olma maliyetine (TCO / FinOps) göre yap.
- **Güçlü tipler 2027'de çift kazandırır:** Hem derleme zamanında hataları öldürür hem de Agentic Coding araçlarının üretkenliğini katlar.
- **Pragmatik Polyglot ol:** Ana iş mantığı için tek bir güçlü çekirdek dil (örneğin Java 25 + Spring Boot 4.0) belirle; Python'u AI/ML'de, Go/Rust'ı altyapı ve uç performans noktalarında, TypeScript'i web/BFF katmanında konumlandır.
- **Optimizasyonu doğru yerde ara:** Çoğu sistemde darboğaz dilin hızı değil; kötü mimari, N+1 sorgular ve yanlış eşzamanlılık yönetimidir.

---

## Pratik Görev

20 kişilik büyüyen bir fintech şirketinde Principal Engineer olarak yeni nesil bir ürünün **Mimari Karar Kaydını (ADR — Architecture Decision Record)** yazacaksın. Sistem şu 4 bileşenden oluşuyor:
1. **Çekirdek Hesap Defteri ve Ödeme Motoru** (ACID işlemler, karmaşık düzenleyici kurallar, günde 5 milyon işlem).
2. **Gerçek Zamanlı Dolandırıcılık Tahmin Modeli** (PyTorch ile eğitilmiş derin öğrenme modeli).
3. **Müşteri Web Paneli ve Mobil BFF Katmanı**.
4. **Geliştiricilerin Kendi Bilgisayarında Çalıştıracağı Hafif API Test CLI Aracı**.

**Görevin:**
1. Bu 4 bileşenin her biri için 2027 ekosistemi içinden hangi dili seçeceğini **tek paragraflık somut gerekçeyle** (ekip boyutu, FinOps, bakım maliyeti ve ekosistem avantajı) yaz.
2. Toplam dil sayısını mümkün olan en makul seviyede tutmak için hangi iki bileşeni aynı dilde birleştirmenin mantıklı olacağını tartış.
3. Çekirdek Ödeme Motoru'nun (Spring Boot) Dolandırıcılık Modeli'ne bağlanacağı `@HttpExchange` sözleşmesini ve zaman aşımı/fallback stratejisini tasarla.

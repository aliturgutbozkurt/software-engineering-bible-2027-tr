# Önsöz: 2027'de Yazılım Mühendisi Olmak

Hoş geldin! Eğer elinde (ya da ekranında) bu kitap varsa, muhtemelen şu iki duygudan birini yaşıyorsun: Ya "Bu sektör her sabah yeni bir framework, yeni bir AI modeli ve yeni bir kısaltma çıkarıyor; hepsine nasıl yetişeceğim?" diyorsun, ya da "Kod yazabiliyorum ama gerçekten *büyük ölçekli, sağlam, geleceğe dayanıklı sistemler* tasarlayan bir mühendis olmak istiyorum" diye düşünüyorsun.

İkisinde de haklısın. Ve tam doğru yerdesin.

Son birkaç yılda yazılım dünyası, matbaanın icadından bu yana en büyük dönüşümünü yaşadı. Bir zamanlar Stack Overflow'da üç saat aradığımız kod parçalarını artık otonom ajanlar saniyeler içinde üretiyor. Peki bu, yazılım mühendisliğinin sonu mu? **Tam tersi!** Kod üretmenin maliyeti sıfıra yaklaştıkça, *doğru problemi seçmenin, temiz mimari kurmanın, güvenliği sağlamanın, dağıtık sistemlerde veri tutarlılığını korumanın ve üretilen kodu yargılayabilmenin* değeri tavan yaptı.

2027'de iyi bir yazılım mühendisi sadece klavyede hızlı tuşa basan kişi değildir. O, hem makinenin nasıl çalıştığını (CPU cache'ten PostgreSQL indeksine kadar) hem de işin neden yapıldığını anlayan; yapay zekâyı bir "kopyala-yapıştır değneği" değil, yüksek güçlü bir mühendislik orkestrası gibi yönetebilen bir sistem kurucusudur.

---

## Bu Kitap Neden Farklı?

Piyasada iki tür teknik kitap var:
1. Okurken uykunu getiren, her cümlesinde üç Latince terim geçen, 900 sayfalık akademik tuğlalar.
2. "5 dakikada her şeyi öğren!" deyip yüzeyde yüzen, üretim ortamında (production) ilk trafik dalgasında patlayan yüzeysel rehberler.

**Software Engineering Bible — 2027 Baskısı**, bu iki uçtan da kaçınmak için yazıldı:

- **Akıcı, anlaşılır ve eğlenceli dil:** Sanki kıdemli bir Staff Engineer ile kahve içerken beyaz tahtanın önünde sohbet ediyormuşsun gibi. Gerçek üretim krizleri, akılda kalan benzetmeler ve sıfır gereksiz kasıntı.
- **Modern Java & Spring Boot omurgası:** Kitap boyunca backend, mimari, tasarım deseni, güvenlik, test, performans ve AI entegrasyonu örneklerini modern **Java (21–25+ LTS)** ve **Spring Boot** ekosistemi (Virtual Threads, Records, Sealed Classes, Spring Modulith, Spring Security, Spring AI, Resilience4j, Testcontainers, OpenTelemetry/Micrometer) üzerinden göreceksin.
- **30 Bölüm, 150 Ders:** Bilgisayar biliminin çekirdeğinden dağıtık sistemlere, PostgreSQL'den Kubernetes ve FinOps'a, AppSec ve KVKK/EU AI Act uyumundan RAG, MCP ve Ajanik AI sistemlerine, Sistem Tasarımı vaka analizlerinden Staff+ liderliğine kadar eksiksiz bir müfredat.

---

## Bu Kitabı Nasıl Okumalısın?

Bu kitap hem **baştan sona bir maraton** hem de **ihtiyaç duyduğunda açacağın bir başucu ansiklopedisi** olacak şekilde tasarlandı:

| Kısım | Bölümler | Odak Alanı | Kimler Öncelik Vermeli? |
| :--- | :---: | :--- | :--- |
| **Kısım I** | 1 – 5 | Çekirdek, CS Temelleri, Temiz Kod, Paradigmalar, Git | Temelini taş gibi sağlamlaştırmak isteyen herkes |
| **Kısım II** | 6 – 10 | Desenler, Mimari, SQL/PostgreSQL, NoSQL, API | Backend ve Full-Stack geliştiriciler |
| **Kısım III** | 11 – 15 | Ağ, Dağıtık Sistemler, Docker/K8s, CI/CD, SRE | Ölçeklenen sistemler kuranlar ve DevOps/Cloud meraklıları |
| **Kısım IV** | 16 – 20 | Frontend, Mobil, Test, AppSec/OWASP, Gizlilik & Etik | Uçtan uca ürün sorumluluğu alan mühendisler |
| **Kısım V** | 21 – 25 | LLM/RAG/MCP/Ajanlar, AI İş Akışları, System Design, Performans | 2027'nin en sıcak yetkinliklerinde öne geçmek isteyenler |
| **Kısım VI** | 26 – 30 | Ürün Mühendisliği, Çevik Süreçler, Liderlik, Kariyer, Gelecek | Senior → Staff/Principal/EM yolundaki mühendisler |

> **Altın Tavsiye:** Her dersin sonundaki **Pratik Görev / Düşünce Deneyi** bölümünü atlama. Yazılım mühendisliği, yüzme gibidir; kenardan izleyerek değil, suya girerek öğrenilir.

Kahveni aldıysan, IDE'ni ısıttıysan ve merakını yanına koyduysan — başlıyoruz. **Bölüm 1, Ders 1** seni bekliyor!

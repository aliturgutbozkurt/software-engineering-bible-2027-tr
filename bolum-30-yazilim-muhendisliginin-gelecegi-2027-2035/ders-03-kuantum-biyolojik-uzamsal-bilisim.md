# Bölüm 30 — Ders 3: Kuantum, Biyolojik Hesaplama ve Uzamsal Bilişim: Gerçekler vs. Hype

Her yıl aynı sahneyi izliyoruz: Büyük bir teknoloji konferansında siyah boğazlı kazaklı bir konuşmacı sahneye çıkar ve dev ekrana üç cümle yansıtır: *"Kuantum bilgisayarlar yarın tüm şifreleri kırıyor! DNA'da evrenin tüm verisini saklıyoruz! Monitörler öldü, artık hepimiz AR gözlükle kod yazacağız!"* Salondan alkış kopar, LinkedIn iki hafta boyunca "Hazır mısınız?!" paylaşımlarıyla dolar, sonra pazartesi sabahı ofise gelirsiniz ve yine bir `NullPointerException` ile yavaş çalışan bir PostgreSQL sorgusunu ayıklarsınız.

Kıdemli bir yazılım mühendisinin en değerli ama en az konuşulan yeteneği **kalibre edilmiş bir hype dedektörüdür**. Geleceğe kör kalırsanız 2032'de modası geçmiş sistemlerin bekçisi olursunuz; ama her parlak sunuma atlayıp üretim mimarinizi bozarsanız da şirketin parasını ve ekibin akıl sağlığını yakarsınız. Ders 1 ve Ders 2'de bugünün üretim gerçeği olan Hibrit AI ve AIOps'u inşa ettik. Şimdi dürbünü 2027–2035 ufkuna çevirip üç büyük fütüristik cephede neyin **gerçek mühendislik**, neyin **pazarlama köpüğü** olduğunu masaya yatıralım.

## 2027–2035 Gerçeklik Radarı: Sisi Dağıtmak

Teknoloji doğrusal ilerlemez; uzun süre "hiçbir şey olmuyor" dedirtir, sonra bir sabah standart haline gelir. 2027 itibarıyla üç büyük alanın gerçek fotoğrafı şudur:

| Alan | Pazarlama Hype'ı | 2027 Üretim Gerçeği | Backend Mühendisi Bugün Ne Yapmalı? |
| :--- | :--- | :--- | :--- |
| **Kuantum Hesaplama (QPU)** | "Klasik sunucuların yerini alacak, her şey 1000x hızlanacak" | Gürültülü ama gelişen niş hızlandırıcılar (ilaç, malzeme, optimizasyon) | CRUD için unut; sadece niş optimizasyon problemlerinde hibrit API olarak izle |
| **Post-Kuantum Kriptografi (PQC)** | "Daha 15 yıl var, aceleye gerek yok" | **Acil ve gerçek!** "Şimdi topla, sonra çöz" tehdidi aktif; NIST ML-KEM/ML-DSA standart | Java 24/25 PQC API'lerine geç, sistemini *kriptografik çevik* (crypto-agile) yap |
| **Biyolojik & DNA Hesaplama** | "Biyolojik işlemcilerle veri merkezleri kapanıyor" | Laboratuvar & ultra-soğuk arşiv (cold archive) prototipleri; yazma/okuma çok yavaş | Günlük mimarinde yeri yok; sadece uzun vadeli arşivleme trendi olarak takip et |
| **Uzamsal Bilişim (AR/XR)** | "Herkes günde 8 saat kaskla IDE kullanacak" | Tüketici tarafı yavaş; endüstriyel bakım, tıp, dijital ikiz ve lojistikte güçlü ROI | Düşük gecikmeli senkronizasyon (HTTP/3, Edge, ikili protokoller) desenlerini öğren |

## Kuantum Hesaplama: CRUD'u Değiştirmez, Ama Şifrelemeni Bugün Değiştirir

Önce içinizi rahatlatalım: 2030'da da fatura kesen Spring Boot mikroservisiniz bir kuantum bilgisayarda çalışmayacak. Kuantum işlemciler (QPU), klasik CPU'ların yerini almaz; tıpkı GPU'ların yapay zekâ matris çarpımlarında CPU'nun yanında yardımcı hızlandırıcı olması gibi, QPU'lar da yalnızca moleküler simülasyon, karmaşık lojistik optimizasyonu ve kriptanaliz gibi çok özel matematiksel problemlerde devreye girer.

Ancak kuantum dünyasının **bugün, 2027'de** kapınızı çalan çok somut bir gölgesi var: **"Şimdi Topla, Sonra Çöz" (Harvest Now, Decrypt Later)** saldırıları. Kötü niyetli aktörler bugün ele geçirdikleri şifreli finans, sağlık veya kurumsal verileri depolayıp, 2030'ların başında yeterli kübit (qubit) kapasitesine ulaşıldığında RSA/ECC şifrelerini kırmayı planlıyor.

İşte tam bu yüzden NIST, kuantuma dayanıklı **ML-KEM** (anahtar değişimi) ve **ML-DSA** (dijital imza) standartlarını yayınladı ve **Java 24/25 LTS** bu algoritmaları doğrudan JDK'nın içine gömdü. Bugün bir Java mimarının kuantum için yapabileceği en gerçekçi yatırım, harici kütüphanelere bile ihtiyaç duymadan **Kriptografik Çeviklik (Crypto-Agility)** inşa etmektir:

```java
package com.bible.future.pqc;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import javax.crypto.KEM;
import javax.crypto.SecretKey;
import java.security.GeneralSecurityException;
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.PublicKey;

public record EncapsulatedPayload(byte[] encapsulation, SecretKey sharedSecret) {}

@Service
public class CryptoAgileKeyExchangeService {

    // Algoritma koda gömülü değil; konfigürasyonla ML-KEM-768 / ML-KEM-1024 arası geçiş yapılır
    private final String kemAlgorithm;

    public CryptoAgileKeyExchangeService(
            @Value("${security.pqc.kem-algorithm:ML-KEM-768}") String kemAlgorithm) {
        this.kemAlgorithm = kemAlgorithm;
    }

    public KeyPair generateQuantumSafeKeyPair() throws GeneralSecurityException {
        KeyPairGenerator generator = KeyPairGenerator.getInstance(kemAlgorithm);
        return generator.generateKeyPair();
    }

    public EncapsulatedPayload establishSharedSecret(PublicKey recipientPublicKey)
            throws GeneralSecurityException {
        KEM kem = KEM.getInstance("ML-KEM");
        KEM.Encapsulator encapsulator = kem.newEncapsulator(recipientPublicKey);
        KEM.Encapsulated encapsulated = encapsulator.encapsulate();

        // encapsulation ağ üzerinden alıcıya gider; sharedSecret AES-256-GCM oturum anahtarı olur
        return new EncapsulatedPayload(encapsulated.encapsulation(), encapsulated.key());
    }

    public SecretKey recoverSharedSecret(KeyPair recipientKeyPair, byte[] encapsulation)
            throws GeneralSecurityException {
        KEM kem = KEM.getInstance("ML-KEM");
        KEM.Decapsulator decapsulator = kem.newDecapsulator(recipientKeyPair.getPrivate());
        return decapsulator.decapsulate(encapsulation);
    }
}
```

Buradaki mühendislik güzelliğine dikkat edin: Uygulamanın geri kalanı hangi matematiksel kafesin (lattice) kullanıldığını bilmez. Yarın yeni bir standart çıkarsa veya anahtar uzunluğunu `ML-KEM-1024`'e yükseltmeniz gerekirse, 40 mikroservisi baştan yazmak yerine sadece konfigürasyonu ve anahtar rotasyon politikasını güncellersiniz.

> **Altın Kural:** Kuantum bilgisayarların RSA-2048'i tam olarak hangi yıl kıracağını tahmin etmeye çalışarak vakit kaybetme. Sistemini bugün **kriptografik olarak çevik (crypto-agile)** tasarla; uzun ömürlü (10+ yıl gizli kalması gereken) verilerini şimdiden hibrit PQC ile koru.

## Biyolojik Hesaplama ve Uzamsal Bilişim: Nişlerin Sessiz Yükselişi

Peki diğer iki fütüristik başlıkta durum ne?

**Biyolojik Hesaplama ve DNA Depolama:** Bir gram sentetik DNA'nın içine yüzlerce petabayt veri sığdırabiliyoruz ve üstelik bu veri sıfıra yakın enerjiyle yüzlerce yıl bozulmadan durabiliyor. "Harika, o zaman veritabanını DNA'ya taşıyalım!" demeden önce küçük bir detay: 2027 itibarıyla DNA'ya veri yazmak ve okumak milisaniyeler değil, saatler sürüyor ve maliyeti hâlâ yüksek. Dolayısıyla DNA depolama, PostgreSQL'in değil; bankacılık, hukuk ve ulusal arşivler için 2030'ların **"ultra-soğuk arşiv" (ultra-cold archive)** katmanının adayıdır. Beyin organoidleri ve nöromorfik çiplerle yapılan biyolojik hesaplama ise devasa GPU çiftliklerinin tükettiği megawatt'lara alternatif arayan ultra düşük enerjili AI çıkarımı için hâlâ erken araştırma-geliştirme aşamasındadır.

**Uzamsal Bilişim (Spatial Computing):** "2027'de herkes kafasında gözlükle Slack'e bakacak" tahmini tutmadı; çünkü insan burnu 500 gramlık bir bilgisayarı sekiz saat taşımak için evrimleşmedi. Ancak endüstride sessiz bir devrim yaşanıyor: Rüzgâr türbini tamir eden teknisyenin gözlüğünde canlı sensör şemasını görmesi, cerrahın ameliyat öncesi 3D organ modelinde plan yapması veya fabrikanın **Dijital İkiz (Digital Twin)** simülasyonunda gezinmek gerçek para kazandırıyor.

Bir backend mimarı olarak uzamsal bilişim projelerine dahil olduğunuzda karşılaşacağınız en büyük zorluk 3D gölgelendiriciler değil, **gecikme fiziğidir**. Kullanıcının başını çevirdiği an ile sahnenin güncellenmesi arasında 20 milisaniyeden fazla gecikme olursa mide bulantısı başlar. Bu yüzden mimari, merkezi tek bir veri merkezinden çıkıp kenara (edge) yaklaşır:

```text
[ AR Gözlük / Saha Cihazı ]
        │  HTTP/3 + QUIC / WebTransport (İkili Protokol, < 15 ms)
        ▼
[ Bölgesel Edge Sync Düğümü ] ──(Sadece konum/durum delta'ları)──► [ Diğer Katılımcılar ]
        │  Asenkron Olay Akışı (Kafka / NATS)
        ▼
[ Merkezi Spring Boot Çekirdeği + PostgreSQL/TimescaleDB (Dijital İkiz Kayıt Defteri) ]
```

> **Mühendis Notu:** Yeni bir donanım dalgası (XR, IoT, QPU) geldiğinde, kalıcı mühendislik değeri nadiren donanımın parlak arayüzünde kalır. Asıl değer, o yeni donanımı kurumsal verilerle güvenli, tutarlı ve düşük gecikmeli konuşturan kaya gibi sağlam entegrasyon mimarisindedir.

## Gerçek Hayatta Ne Zaman Patlar?

Fütüristik teknolojilerle ilk kez temas eden ekiplerin en sık düştüğü dört tuzak vardır:

- **Özgeçmiş Odaklı Mimari (Resume-Driven Development):** Klasik bir sezgisel (heuristic) algoritmayla 40 ms'de çözülen bir depo yerleştirme problemini, "CV'me kuantum yazayım" diye bulut QPU kuyruğuna sokup 10 kat maliyet ve 50 kat gecikme üretmek.
- **Sabit Kodlanmış Kriptografi (Hardcoded Crypto):** Şifreleme algoritmalarını, anahtar boyutlarını ve protokol sürümlerini doğrudan iş kodunun içine gömmek. PQC zorunluluğu veya bir algoritma zafiyeti geldiğinde sistemi yamamak aylarca sürer.
- **3D Sahneyi REST/JSON ile Beslemek:** Saniyede 60 kez pozisyon güncelleyen uzamsal bir işbirliği uygulamasını klasik HTTP/1.1 JSON istekleriyle yönetmeye çalışmak, hem ağı boğar hem kullanıcı deneyimini felç eder.
- **Standartlaşmamış SDK'ya Kilitlenmek:** Hızla değişen XR veya kuantum bulut sağlayıcılarının SDK'larını doğrudan domain katmanına sızdırmak. Bu tür deneysel teknolojiler her zaman **Port & Adapter (Hexagonal)** sınırının en dış halkasında, kolayca sökülüp takılabilir şekilde izole edilmelidir.

## Özet ve Altın Kurallar

- **Hype'ı takvimle ayır:** Kuantum işlemciler ve DNA depolama uzun vadeli niş yatırımlardır; ama **Post-Kuantum Kriptografi (PQC)** 2027'nin acil mühendislik gerçeğidir.
- **Kriptografik çeviklik inşa et:** Java 24/25'in yerleşik `KEM` ve `ML-KEM`/`ML-DSA` yeteneklerini kullanarak algoritmaları konfigürasyonla değiştirilebilir hale getir.
- **Donanım değişir, mimari ilkeler kalır:** Uzamsal bilişim veya QPU fark etmeksizin; düşük gecikme, kenar bilişim, olay güdümlü senkronizasyon ve gevşek bağlılık (loose coupling) seni her dalgada ayakta tutar.
- **Deneysel olanı izole et:** Henüz olgunlaşmamış her teknolojiyi bir arayüz (Port) arkasına sakla ki yarın teknoloji yön değiştirirse çekirdek sistemin çizik bile almasın.

## Pratik Görev

Çalıştığın projede (veya örnek bir Spring Boot uygulamasında) küçük bir **Kriptografi Envanteri ve PQC Hazırlık Denetimi** yap:
1. Kod tabanında `Cipher.getInstance`, `KeyPairGenerator`, JWT imzalama ve TLS ayarlarının geçtiği tüm noktaları listele; kaç tanesi sabit kodlanmış (hardcoded), kaç tanesi konfigürasyonla değişebiliyor?
2. Yukarıdaki `CryptoAgileKeyExchangeService` sınıfını Java 24/25 LTS ile çalıştırıp `ML-KEM-768` üzerinden gönderici-alıcı arasında ortak gizli anahtar (`SecretKey`) üreten ve bu anahtarla `AES/GCM/NoPadding` şifreleme-çözme yapan bir JUnit 5 testi yaz.

Teknolojiler hızla gelip geçiyor; ama bir sonraki derste tam tersine bakacağız: 50 yıl sonra, kuantum da biyolojik çipler de sıradanlaştığında bile hâlâ sapasağlam ayakta kalacak **10 değişmeyen mühendislik ilkesini** keşfedeceğiz.

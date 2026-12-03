# Bölüm 9 — Ders 2: Önbellekleme Stratejileri: Redis/Valkey, Spring Cache, Stampede ve Invalidation

Saat 20:00:00. Büyük bir kampanyanın ana sayfası saniyede 35.000 istek alıyor ve her şey tereyağı gibi akıyor — çünkü veri önbellekte. Saat 20:00:01 olduğunda ise PostgreSQL'in CPU'su %100'e vuruyor, bağlantı havuzu (HikariCP) tükeniyor ve uygulama domino taşı gibi devriliyor. Ne mi oldu? Herkesin eriştiği o popüler kampanya anahtarının 10 dakikalık TTL (Time-To-Live) süresi tam 20:00:00'da doldu ve **35.000 istek aynı milisaniyede** önbelleği ıskalayıp (cache miss) doğrudan veritabanına hücum etti. Hoş geldin **Cache Stampede**!

Ders 1'de gördüğümüz gibi, Linux Foundation çatısı altındaki **Valkey** (ve ekosistem kardeşi Redis) 2027'de milisaniye altı anahtar-değer hızının varsayılan motoru haline geldi. Ancak önbelleği sadece "hızlandırıcı bir kutu" olarak görmek tehlikelidir; önbellek aslında **kontrollü bir tutarsızlık (controlled staleness)** mimarisidir. Gel, bu gücü sistemi patlatmadan nasıl yöneteceğimizi konuşalım.

---

## Önbellekleme Desenleri: Veriyi Nereden Okuyup Nereye Yazmalı?

Her iş yüküne aynı önbellek stratejisini uygulamak, kışın parmak arası terlikle yürümeye benzer. Uygulamanın okuma/yazma oranına ve tutarlılık toleransına göre dört temel desenden birini seçersin:

| Desen | Nasıl Çalışır? | Artısı | Eksisi / Riski | Ne Zaman Kullanmalı? |
| :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy Loading)** | Uygulama önce cache'e bakar; yoksa DB'den okur, cache'e yazar. | Sadece gerçekten istenen veri cache'lenir; cache çökse de sistem yaşar. | İlk istek yavaştır (cache miss); bayat veri riski vardır. | Okuma ağırlıklı genel servisler (Varsayılan tercih) |
| **Read-Through** | Uygulama sadece cache katmanıyla konuşur; cache miss'te DB'yi cache kütüphanesi doldurur. | Uygulama kodu tertemiz kalır; okuma mantığı merkezileşir. | Cache katmanına sıkı bağımlılık; özel kütüphane/eklenti gerekir. | Aynı veriyi okuyan çoklu servis/modüller |
| **Write-Through** | Yazma işlemi önce cache'e, senkron olarak DB'ye yapılır. | Cache her zaman tazedir; okuma sonrası tutarlılık yüksektir. | Yazma gecikmesi artar; hiç okunmayacak veri de RAM'i doldurur. | Güncel verinin kritik olduğu profil/fiyat servisleri |
| **Write-Behind (Write-Back)** | Uygulama sadece cache'e yazar; DB'ye asenkron ve toplu (batch) yazılır. | Aşırı yüksek yazma hızı (write throughput). | Cache düğümü çökerse DB'ye ulaşmamış veri kaybolabilir! | Beğeni sayacı, görüntülenme, telemetri |

> **Altın Kural:** Önbelleği asla "tek gerçek kaynak" (Source of Truth) olarak tasarlama. Valkey kümesi bir anda tamamen boşalsa bile sistemin —daha yavaş da olsa— veritabanından kendini toparlayabilmelidir.

---

## Spring Boot 3.4+/4.0 ile Çok Katmanlı Önbellekleme: Caffeine + Valkey

Mikroservis çağında Valkey'e ağ üzerinden gitmek 0.5–1.5 ms sürer. Çoğu zaman harikadır ama saniyede 100.000 kez okunan sabit bir konfigürasyon veya döviz kuru için ağa bile çıkmak istemezsin. İşte 2027'de yüksek trafikli Spring Boot servislerinin gözdesi **L1 + L2 Hibrit Önbellek** mimarisi:

```text
  [HTTP İsteği]
        |
        v
+-----------------------+   Hit (~50 ns)
|  L1: Caffeine (JVM)   | ------------------> [Yanıt]
+-----------------------+
        | Miss
        v
+-----------------------+   Hit (~1 ms)
|  L2: Valkey / Redis   | ------------------> [L1'e yaz -> Yanıt]
+-----------------------+
        | Miss (Singleflight / Lock)
        v
+-----------------------+
|  PostgreSQL / Kaynak  | ------------------> [L2 & L1'e yaz -> Yanıt]
+-----------------------+
```

Spring Cache soyutlaması bu işi neredeyse zahmetsiz hale getirir. Modern Java `record` ve Spring Boot 3.4+/4.0 ile hem **Jackson JSON serileştirme** (asla varsayılan Java Serialization kullanma!) hem de **TTL Jitter** (rastgele sapma) eklenmiş güvenli bir Valkey `CacheManager` yapılandırmasına bakalım:

```java
package com.bible.cache.config;

import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.cache.RedisCacheManager;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializationContext;

import java.time.Duration;
import java.util.Map;
import java.util.concurrent.ThreadLocalRandom;

@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        var jsonSerializer = RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer());

        var defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .serializeValuesWith(jsonSerializer)
                .prefixCacheNameWith("bible:v1:"); // Şema değişince v2 yap, eskiyi unut!

        // Kritik cache'lere farklı TTL + rastgele jitter vererek aynı anda dolmalarını engelle
        var productTtl = Duration.ofMinutes(15)
                .plusSeconds(ThreadLocalRandom.current().nextLong(0, 120));

        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(defaultConfig)
                .withInitialCacheConfigurations(Map.of(
                        "products", defaultConfig.entryTtl(productTtl),
                        "campaigns", defaultConfig.entryTtl(Duration.ofMinutes(5))
                ))
                .enableStatistics() // Micrometer / OpenTelemetry metrikleri için şart!
                .build();
    }
}
```

Servis katmanında ise Spring Cache'in en az bilinen ama hayat kurtaran parametresini kullanıyoruz: `sync = true`.

```java
package com.bible.cache.service;

import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;

@Service
public class ProductPricingService {

    private final ProductRepository repository;

    public ProductPricingService(ProductRepository repository) {
        this.repository = repository;
    }

    // sync = true: Aynı JVM içinde aynı key için cache miss olursa
    // sadece 1 thread DB'ye gider, diğerleri onun sonucunu bekler!
    @Cacheable(cacheNames = "products", key = "#sku", sync = true)
    public ProductPriceDto getPrice(String sku) {
        return repository.findPriceBySku(sku)
                .orElse(ProductPriceDto.NOT_FOUND); // Null caching (Cache Penetration koruması)
    }

    @CacheEvict(cacheNames = "products", key = "#sku")
    public void updatePrice(String sku, ProductPriceDto newPrice) {
        repository.savePrice(sku, newPrice);
    }
}
```

> **Mühendis Notu:** `@Cacheable(sync = true)` tek bir JVM (pod) içindeki izdihamı önler, ancak Kubernetes'te 20 pod'un varsa her pod'dan 1 istek (toplam 20) DB'ye gidebilir. Çoğu sistem 20 eşzamanlı sorguyu rahatça kaldırır; kaldıramayacağın kadar ağır bir sorgun varsa **distributed lock (Redisson / Valkey SET NX PX)** veya arka planda **Proactive Cache Refresh** (TTL dolmadan önce yenileme) kullanmalısın.

---

## Cache Invalidation: Bilgisayar Biliminin En Zor Problemi

Phil Karlton'un meşhur sözü 2027'de hâlâ geçerli: *"Bilgisayar biliminde iki zor şey vardır: cache invalidation ve isimlendirme."*

Bir ürünü PostgreSQL'de güncelledin, hemen ardından `@CacheEvict` ile Valkey'den sildin. Peki ya DB commit'i başarılı olup Valkey'e giden ağ paketi tam o an düşerse? Müşteri TTL dolana kadar eski fiyatı görür! Bunu çözmenin üç olgun yolu vardır:

1. **Kısa TTL + Jitter (Pragmatik Yol):** 2–5 dakikalık bayatlığı iş birimi tolere edebiliyorsa, karmaşık senkronizasyon yazma. Kısa TTL + rastgele jitter ver, geç.
2. **Event-Driven Invalidation (Spring Modulith / Kafka / Valkey Pub-Sub):** DB güncellemesiyle aynı transaction içinde bir Outbox kaydı (veya Debezium CDC) yaz. Olay yayınlandığında dinleyici servis Valkey'deki anahtarı siler ve L1 Caffeine kullanan tüm pod'lara Valkey Pub/Sub üzerinden "bu anahtarı bellekten at" sinyali gönderir.
3. **Anahtar Versiyonlama (Versioned Keys):** Veriyi silmekle uğraşmak yerine anahtarın içine sürüm koy (`product:SKU-42:v3`). Eski anahtar TTL süresi dolunca sessizce buharlaşır.

---

## Üç Büyük Kâbus: Stampede, Penetration ve Avalanche

Önbellek mimarisinde üç klasik saldırı/arıza deseni vardır ve her birinin panzehiri bellidir:

- **Cache Stampede (Thundering Herd):** Popüler bir anahtarın süresi dolduğunda binlerce isteğin aynı anda DB'ye vurması. **Çözüm:** `sync = true` (singleflight), TTL jitter ve kritik anahtarlar için *Probabilistic Early Expiration* (TTL bitmeden düşük bir olasılıkla arka planda yenileme).
- **Cache Penetration (Delip Geçme):** Saldırganın veya hatalı bir istemcinin veritabanında *hiç olmayan* rastgele ID'leri (`product:-99999`) saniyede 10.000 kez sorması. Cache'te olmadığı için her istek DB'ye geçer. **Çözüm:** Yokluğu da kısa süreli önbellekle (**Null/Sentinel Caching**, yukarıdaki `ProductPriceDto.NOT_FOUND` gibi) veya Valkey önünde bir **Bloom Filter** kullan.
- **Cache Avalanche (Çığ):** Binlerce anahtarın gece 00:00'da toplu yüklenip ertesi gün tam 00:00'da aynı saniyede expire olması ya da Valkey kümesinin çökmesi. **Çözüm:** Her TTL'ye `%10–%20` rastgele **jitter** ekle ve veritabanı önünde **Resilience4j** Circuit Breaker + Bulkhead bulundur.

---

## Gerçek Hayatta Ne Zaman Patlar?

1. **Java Default Serialization Kullanmak:** Spring'in varsayılan `JdkSerializationRedisSerializer`'ı hem ağı şişirir hem de bir sınıfa tek bir alan eklediğinde `InvalidClassException` ile tüm önbelleği patlatır. Her zaman JSON veya Protobuf kullan ve önbellek ön ekine (`bible:v1:`) versiyon koy.
2. **Self-Invocation Tuzağı:** Aynı Spring `@Service` sınıfı içindeki `methodA()`, doğrudan `this.methodB()` çağırırsa Spring AOP proxy devreye girmez ve `@Cacheable` sessizce **çalışmaz**!
3. **`KEYS *` Komutunu Production'da Çalıştırmak:** Valkey/Redis tek iş parçacıklı (single-threaded) komut döngüsüyle çalışır. Milyonlarca anahtar üzerinde `KEYS *` çalıştırmak tüm sistemi saniyelerce dondurur; her zaman iteratif `SCAN` kullan.
4. **Hit-Ratio İzlememek:** Micrometer + OpenTelemetry üzerinden `cache.gets{result="hit"}` oranını izlemiyorsan, %15 hit-ratio ile çalışan bir önbellek için boşuna RAM faturası (FinOps israfı) ödüyor olabilirsin. İyi bir önbellekte hit-ratio genellikle %80'in üzerindedir.

---

## Özet ve Altın Kurallar

- **Cache-Aside varsayılan başlangıçtır;** ancak her zaman TTL'ye rastgele **jitter** ekleyerek çığ (avalanche) etkisini önle.
- **Sıcak veride L1 (Caffeine) + L2 (Valkey)** hibrit mimarisi ağ gecikmesini nanosaniyelere indirir; L1 invalidation için Pub/Sub kullan.
- **Stampede için `sync = true`**, **Penetration için kısa TTL'li Null Caching veya Bloom Filter** uygula.
- **Metriksiz önbellek kör uçuştur:** `enableStatistics()` ile Micrometer hit/miss oranlarını ve p99 gecikmelerini sürekli izle.

---

## Pratik Görev

Bir e-ticaret uygulamasında `GET /api/v1/campaigns/{id}` uç noktası kampanya günlerinde saniyede 20.000 istek alıyor ve kampanya bitiş saatinde veritabanını kilitliyor.

**Görevin:**
1. Spring Boot 3.4+/4.0 üzerinde `RedisCacheManager` (Valkey uyumlu) yapılandır: değerleri JSON olarak serileştir, `campaigns:v1:` ön eki kullan ve 5 dakikalık temel TTL'ye `0–60` saniye arası rastgele jitter ekle.
2. `CampaignService` içinde `@Cacheable(sync = true)` ile Stampede koruması, var olmayan kampanya ID'leri için 60 saniyelik sentinel/null önbellekleme (Penetration koruması) uygula.
3. **Testcontainers** (`GenericContainer("valkey/valkey:8-alpine")`) ve **Java 21+ Virtual Threads** (`Executors.newVirtualThreadPerTaskExecutor()`) kullanarak aynı kampanya ID'sine eşzamanlı 100 istek atan bir entegrasyon testi yaz; veritabanı repository'sinin tam olarak **1 kez** çağrıldığını (`verify(repo, times(1))`) doğrula.

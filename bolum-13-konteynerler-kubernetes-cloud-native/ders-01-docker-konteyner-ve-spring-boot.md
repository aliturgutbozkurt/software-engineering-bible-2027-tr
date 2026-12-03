# Bölüm 13 — Ders 1: Docker ve Konteyner İç Yapısı: Multi-Stage Build, Layered JAR ve GraalVM Native

Cuma akşamı saat 17:45. Küçük bir vergi hesaplama düzeltmesi yaptın, kodu push ettin ve kahveni yudumlayarak CI/CD pipeline'ının yeşile dönmesini bekliyorsun. Üç dakika geçti, beş dakika geçti... Pipeline hâlâ Docker imajını registry'ye gönderiyor. Loglara bir bakıyorsun: tek bir `if` satırı değiştirdiğin Spring Boot servisinin imajı **1.18 GB**! Üstüne üstlük, deployment bitip pod ayağa kalktığında iki dakika sonra `OOMKilled (Exit Code 137)` yiyerek çakılıyor.

"Benim makinemde çalışıyordu" laneti konteynerlerle tarih oldu sanıyorsan yanılıyorsun; sadece şekil değiştirdi. 2027'de yeni lanetimiz şu: **"Konteyner build oldu ama prod'da bellek patlattı ve soğuk başlangıçta timeout yedi."** Bu derste Docker'ın kaputunu açıp konteynerin aslında ne olduğunu görecek, ardından modern Java 25 ve Spring Boot uygulamalarını jilet gibi ince, hızlı ve güvenli imajlara dönüştürmenin mühendislik sanatını öğreneceğiz.

## Konteyner Aslında Nedir? Linux Çekirdeğinin Üç Sihri

Birçok geliştirici konteyneri "hafif bir sanal makine" gibi düşünür. Teknik olarak bu tamamen yanlıştır. Konteynerin kendi işletim sistemi çekirdeği (kernel) yoktur; konteyner, ana makinenin Linux çekirdeği üzerinde çalışan **sıradan bir Linux prosesidir**. Sadece ona çok ikna edici bir "yalnızsın ve kendi makinen var" illüzyonu yaşatılır. Bu illüzyonu üç çekirdek özelliği yaratır:

1. **Namespaces (İzolasyon):** Prosese "neyi görebileceğini" söyler. `PID` namespace'i sayesinde konteyner içindeki Java uygulaması kendini `PID 1` sanır; `NET` namespace'i ona kendi sanal ağ kartını ve IP'sini verir; `MNT` namespace'i ise kendi dosya sistemini izole eder.
2. **cgroups v2 (Kaynak Sınırları):** Prosese "ne kadar tüketebileceğini" dikte eder. CPU payını, bellek limitini (örneğin `512Mi`) ve I/O kotasını belirler. Eğer JVM bu limiti aşarsa Linux çekirdeğinin OOM Killer'ı acımadan prosesi öldürür.
3. **OverlayFS (Katmanlı Dosya Sistemi):** İmajlar tek bir dev dosya değil, üst üste dizilmiş salt-okunur (read-only) katmanlardır. Konteyner başladığında en üste ince, yazılabilir bir katman eklenir (Copy-on-Write).

İşte Docker'ın hızının ve disk tasarrufunun sırrı bu katmanlı yapıdır. Alt katmanlar değişmediği sürece önbellekten (cache) kullanılır ve ağ üzerinden tekrar taşınmaz:

```text
+-------------------------------------------------------+  <-- Yazılabilir Konteyner Katmanı (R/W)
| [Katman 4] application/app.jar       (~50 KB)         |  <-- Her commit'te değişir
+-------------------------------------------------------+
| [Katman 3] snapshot-dependencies/    (~2 MB)          |  <-- Nadiren değişir
+-------------------------------------------------------+
| [Katman 2] dependencies/lib/*.jar    (~85 MB)         |  <-- Kütüphane güncellenince değişir
+-------------------------------------------------------+
| [Katman 1] Distroless / Slim JRE 25  (~110 MB)        |  <-- Ayda bir güvenlik yamasıyla değişir
+-------------------------------------------------------+
               Linux Host Kernel (cgroups v2 + Namespaces)
```

> **Mühendis Notu:** Katman sıralaması bir mimari karardır. En az değişen şeyi en alta, en sık değişen şeyi (senin iş mantığını) en üste koymazsan Docker'ın katman önbelleğini her build'de çöpe atarsın.

## Multi-Stage Build ve Spring Boot Layered JAR Sanatı

Acemi bir Dockerfile, içine tam JDK'yı, Maven'ı, kaynak kodları ve bazen yanlışlıkla `.git` klasörünü bile doldurur. Sonuç? İçinde `curl`, `bash`, derleyici ve yüzlerce gereksiz paket barındıran, hem devasa hem de saldırı yüzeyi (attack surface) kocaman bir imaj.

Çözüm iki silahı birleştirmekten geçer: **Multi-Stage Build** ve Spring Boot'un modern **`jarmode=tools`** katman ayrıştırması. İlk aşamada (builder) kodu derleyip fat JAR'ı katmanlarına ayırırız; ikinci aşamada (runtime) ise sadece çalıştırmak için gereken minimal JRE ve ayrıştırılmış dosyaları alırız. Üstelik bunu `non-root` bir kullanıcıyla yaparız.

Aşağıdaki üretim ortamına hazır (production-grade) `Dockerfile` örneğine bakalım:

```dockerfile
# --- 1. AŞAMA: Derleme ve Katman Ayrıştırma ---
FROM eclipse-temurin:25-jdk-alpine AS builder
WORKDIR /workspace

# Önce sadece bağımlılık dosyalarını kopyala (cache dostu)
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .
RUN ./mvnw dependency:go-offline -B

# Şimdi kaynak kodu kopyala ve paketle
COPY src src
RUN ./mvnw package -DskipTests -B

# Spring Boot 3.4+/4.0 modern katman ayrıştırma (jarmode=tools)
RUN java -Djarmode=tools -jar target/*.jar extract --layers --destination extracted

# --- 2. AŞAMA: Minimal, Güvenli Çalışma Zamanı ---
FROM eclipse-temurin:25-jre-alpine AS runtime
WORKDIR /app

# Güvenlik: Asla root olarak çalışma
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

# Katmanları değişim sıklığına göre sırayla kopyala
COPY --from=builder --chown=spring:spring /workspace/extracted/dependencies/ ./
COPY --from=builder --chown=spring:spring /workspace/extracted/spring-boot-loader/ ./
COPY --from=builder --chown=spring:spring /workspace/extracted/snapshot-dependencies/ ./
COPY --from=builder --chown=spring:spring /workspace/extracted/application/ ./

EXPOSE 8080

# Konteyner bellek farkındalığı ve Virtual Threads uyumlu başlatma
ENTRYPOINT ["java", \
  "-XX:MaxRAMPercentage=75.0", \
  "-XX:+ExitOnOutOfMemoryError", \
  "-jar", "app.jar"]
```

Buradaki inceliğe dikkat et: `jarmode=tools` ile ayrıştırılan yapı, eski `JarLauncher` karmaşasına gerek kalmadan doğrudan `java -jar app.jar` ile çalışır. Bir sonraki commit'te sadece bir Controller metodu değiştirdiğinde Docker ilk üç katmanı önbellekten alır ve registry'ye sadece ~50 KB'lık son katmanı gönderir.

Spring Boot tarafında da konteyner ortamına uyum sağlamak için `application.yaml` içinde zarif kapanmayı (graceful shutdown) ve Java 21–25 LTS'in yıldızı Virtual Threads'i mutlaka aktif etmelisin:

```yaml
spring:
  threads:
    virtual:
      enabled: true
  lifecycle:
    timeout-per-shutdown-phase: 20s

server:
  shutdown: graceful
```

Konteyner durdurulduğunda Kubernetes önce `SIGTERM` gönderir. `server.shutdown: graceful` açık değilse o an işlenen ödemeler veya veritabanı işlemleri yarıda kesilir.

## GraalVM Native Image, AOT Cache ve 2027'de Doğru Seçim

Yıllarca "Java konteynerde yavaş açılır, çok RAM yer" klişesini dinledik. 2027'de elimizde üç güçlü seçenek var ve her biri farklı bir probleme ilaç oluyor:

1. **Standart JVM (JIT):** En yüksek uzun vadeli işlem hacmini (peak throughput) verir. JIT derleyicisi çalışma zamanında sıcak kod yollarını (hot paths) profilleyip optimize eder. Ancak soğuk başlangıcı (cold start) 2–4 saniye sürer.
2. **Java 25 AOT Cache (Project Leyden / CDS):** Tatlı nokta! Uygulamanın sınıf yükleme ve bağlama işini build sırasında bir kez kaydedip (`-XX:AOTCacheOutput=app.aot`) çalışma zamanında (`-XX:AOTCache=app.aot`) okursun. Başlangıç süresini %50–70 düşürürken JIT'in tüm dinamik gücünü korursun.
3. **GraalVM Native Image:** Bytecode'u doğrudan makine koduna derler (Ahead-of-Time). JVM yok, JIT yok. Uygulama **40–80 milisaniyede** ayağa kalkar ve üçte bir oranında bellek tüketir. Ancak reflection, proxy ve dinamik sınıf yükleme konularında build zamanında ipucu (hint) ister.

Spring Boot ile Native Image üretmek için Dockerfile bile yazmak zorunda değilsin; Cloud Native Buildpacks (Paketo) bunu tek komutla halleder:

```bash
./mvnw -Pnative spring-boot:build-image -DskipTests
```

Eğer özel bir reflection veya kaynak dosyasına (örneğin bir PDF şablonuna) erişiyorsan, bunu Native Image derleyicisine temiz bir `RuntimeHintsRegistrar` ile bildirirsin:

```java
import org.springframework.aot.hint.RuntimeHints;
import org.springframework.aot.hint.RuntimeHintsRegistrar;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.ImportRuntimeHints;

@Configuration
@ImportRuntimeHints(InvoiceNativeHints.class)
public class NativeConfig {
}

class InvoiceNativeHints implements RuntimeHintsRegistrar {

    @Override
    public void registerHints(RuntimeHints hints, ClassLoader classLoader) {
        hints.resources().registerPattern("templates/invoice-*.pdf");
    }
}
```

Peki hangisini ne zaman seçmelisin? İşte 2027 karar matrisi:

| Kriter | Standart JVM (Java 25) | JVM + AOT Cache (Leyden) | GraalVM Native Image |
| :--- | :--- | :--- | :--- |
| **Başlangıç Süresi** | 2.0 – 4.0 sn | 0.6 – 1.2 sn | **0.04 – 0.09 sn** |
| **Bellek Tüketimi (RSS)** | Orta–Yüksek (~250–400 MB) | Orta (~220–350 MB) | **Çok Düşük (~60–110 MB)** |
| **Peak Throughput** | **En Yüksek** | **En Yüksek** | İyi (%10–15 daha düşük) |
| **Build Süresi** | Hızlı (15–30 sn) | Hızlı (25–45 sn) | Yavaş (2–5 dk, yüksek RAM) |
| **En İyi Kullanım** | 7/24 çalışan yüksek trafikli servisler | Çoğu modern mikroservis (varsayılan tercih) | Serverless, scale-to-zero, CLI, edge servisler |

> **Altın Kural:** Sırf havalı olduğu için her mikroservisi GraalVM Native Image yapma. 7/24 ayakta duran, saniyede binlerce istek işleyen bir sipariş servisinde JIT'in peak performansını kaybedip CI build sürelerini 5 katına çıkarmak kötü mühendisliktir. Native Image'ı hızlı ölçeklenme (scale-to-zero) ve düşük bellek gereken yerlere sakla.

## Sık Yapılan Hatalar ve Tuzaklar

- **Konteyneri `root` olarak çalıştırmak:** Varsayılan Docker kullanıcısı `root`'tur. Uygulamanda bir RCE açığı çıkarsa saldırgan konteyner içinde tam yetki alır; bir çekirdek açığıyla host makineye sıçrama riski katlanır. Daima `USER` direktifiyle yetkisiz kullanıcı tanımla.
- **`:latest` etiketiyle Rus ruleti oynamak:** `FROM eclipse-temurin:latest` yazdığında bugün Java 25, yarın uyumsuz bir sürüm çekebilirsin. İmajları her zaman tam sürüm ve mümkünse SHA-256 digest ile sabitle.
- **Heap'i konteyner limitine eşitlemek:** Konteyner limitin `512Mi` ise `-Xmx512m` vermek intihardır. JVM sadece Heap kullanmaz; Metaspace, Code Cache, Direct Buffers ve thread stack'leri (off-heap) toplamda %20–25 ek bellek yer. `-XX:MaxRAMPercentage=75.0` ile nefes alma payı bırak.
- **`.dockerignore` dosyasını unutmak:** `.dockerignore` yoksa `COPY . .` komutu `target/`, `.git/`, lokal `.env` dosyalarını ve test verilerini Docker daemon'a gönderir; hem build yavaşlar hem sırların (secrets) imaja sızma riski doğar.

## Özet ve Altın Kurallar

- **Konteyner bir VM değil, izole bir Linux prosesidir:** Namespaces izolasyonu, cgroups v2 kaynak limitini, OverlayFS ise katmanlı önbelleği yönetir.
- **Multi-Stage Build ve Layered JAR standarttır:** Build araçlarını asla production imajına taşıma; `jarmode=tools` ile bağımlılıkları iş mantığından ayır.
- **Bellek hesabını cgroups'a göre yap:** Heap'i konteyner belleğinin %70–75'i ile sınırla, off-heap bellek için pay bırak ve `server.shutdown: graceful` ayarını aç.
- **Doğru çalışma zamanını seç:** Çoğu Spring Boot servisi için **Java 25 + AOT Cache** en dengeli seçimdir; **GraalVM Native Image**'ı milisaniyelik başlangıç gereken senaryolara sakla.

## Pratik Görev

Mevcut (veya sıfırdan `start.spring.io` ile oluşturduğun) basit bir Spring Boot 3.4+/4.0 REST servisini al ve şu üç deneyi kendi bilgisayarında yap:

1. Önce tek aşamalı, standart fat JAR kopyalayan ilkel bir `Dockerfile` ile imaj oluştur (`app:naive`).
2. Ardından bu dersteki Multi-Stage + `jarmode=tools` + `non-root` yapısıyla ikinci bir imaj oluştur (`app:layered`).
3. Son olarak `./mvnw -Pnative spring-boot:build-image` (veya GraalVM Native destekli bir build) ile üçüncü imajı üret (`app:native`).

Üç imajı da `docker images`, `docker history` ve `docker run --memory=256m` komutlarıyla karşılaştır; imaj boyutlarını, başlangıç sürelerini (ms) ve boşta (idle) RAM tüketimlerini bir tabloya not et. Controller'da tek bir metin değiştirip tekrar build aldığında `app:naive` ile `app:layered` arasındaki build ve push farkını kendi gözlerinle gör. Bir sonraki derste bu jilet gibi imajları Kubernetes'in ellerine teslim edeceğiz.

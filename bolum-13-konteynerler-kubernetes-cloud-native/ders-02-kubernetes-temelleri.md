# Bölüm 13 — Ders 2: Kubernetes Temelleri: Pod, Deployment, Service, Probes ve Gateway API

Ders 1'de jilet gibi ince, güvenli ve hızlı açılan Spring Boot imajımızı hazırladık. Tek bir konteyneri kendi laptopunda `docker run` ile çalıştırmak harika hissettirir. Peki ya Kara Cuma gecesi trafiğin 10 katına çıktığında, bir sunucunun diski yandığında veya yeni versiyonu sıfır kesintiyle (zero-downtime) 12 kopyaya yayman gerektiğinde ne olacak? Gece 03:00'te SSH ile sunuculara bağlanıp konteyner restart etmek istemiyorsan, orkestra şefine ihtiyacın var: **Kubernetes**.

Kubernetes'i anlamak için en iyi benzetme bir restoran mutfağı değil, **otomatik pilotlu bir hava trafik kontrol kulesidir**. Sen kuleye "şu an 3 kopya çalıştır, yeni sürüm gelince teker teker değiştir, biri hastalanırsa yenisini kaldır" diye *arzulanan durumu* (desired state) bildirirsin. Kule de (Control Plane) sonsuz bir kontrol döngüsüyle (reconciliation loop) gerçek dünyayı senin arzuna eşitlemeye çalışır.

## Temel Yapı Taşları: Pod, Deployment ve Service

Kubernetes dünyasında doğrudan "konteyner çalıştır" demezsin; her şey üç temel nesne etrafında döner:

- **Pod:** Kubernetes'te dağıtılabilen en küçük birimdir. Genellikle tek bir uygulama konteyneri (örneğin Spring Boot servisin) barındırır; bazen yanına log toplayıcı veya proxy gibi bir *sidecar* eklenir. **Önemli gerçek:** Pod'lar ölümlüdür (ephemeral). Bir Pod öldüğünde iyileştirilmez, çöpe atılır ve yeni bir IP ile yenisi doğar.
- **Deployment:** Pod'ların yöneticisidir. "Bu uygulamadan her zaman 3 kopya (replica) ayakta olsun, yeni imaj gelince Rolling Update ile kesintisiz güncelle" emrini tutar.
- **Service:** Pod'ların IP'leri sürekli değiştiği için istemciler doğrudan Pod IP'sine bağlanamaz. Service, arkasındaki sağlıklı Pod'lara sabit bir DNS adı (ör. `order-service.prod.svc.cluster.local`) ve dahili yük dengeleme (load balancing) sağlar.

Trafiğin dış dünyadan Spring Boot uygulamana ulaşma yolculuğu 2027'de şöyle görünür:

```text
  İstemci (HTTPS / HTTP/3)
             |
             v
  +-----------------------+
  |   Gateway (Altyapı)   |  <-- Platform ekibi yönetir (TLS, IP, Port)
  +-----------------------+
             |
             v
  +-----------------------+
  | HTTPRoute (Yönlendirme)| <-- Uygulama ekibi yönetir (/api/orders, %90/%10 canary)
  +-----------------------+
             |
             v
  +-----------------------+
  |  Service (ClusterIP)  |  <-- Sabit DNS + Sağlıklı Pod'lara yük dengeleme
  +-----------------------+
        /          \
       v            v
  +---------+  +---------+
  |  Pod 1  |  |  Pod 2  |   <-- Spring Boot 4 / Java 25 (Probes ile izlenir)
  +---------+  +---------+
```

## Sağlık Kontrolleri (Probes) ve Spring Boot Entegrasyonu

Kubernetes bir Pod'un "çalışıyor" (Running) olduğunu gördüğünde, içindeki Spring Boot uygulamasının gerçekten trafik almaya hazır olduğunu nereden bilsin? Bilmez! Eğer sen söylemezsen, Spring context daha bean'leri oluştururken trafiği üzerine salar ve kullanıcılar `502 Bad Gateway` yağmuruna tutulur.

Bunun için üç farklı yoklama (probe) vardır:

| Probe Türü | Sorduğu Soru | Başarısız Olursa Ne Olur? | Spring Boot Endpoint'i |
| :--- | :--- | :--- | :--- |
| **Startup Probe** | "Uygulama ilk açılışını tamamladı mı?" | Diğer probe'ları bekletir; süre aşarsa Pod'u restart eder. | `/actuator/health/liveness` |
| **Readiness Probe** | "Şu an trafik almaya hazır mısın?" | Pod'u Service'ten **çıkarır** (trafik kesilir, restart edilmez). | `/actuator/health/readiness` |
| **Liveness Probe** | "Hâlâ canlı mısın yoksa kilitlendin (deadlock) mi?" | Konteyneri **öldürür ve yeniden başlatır**. | `/actuator/health/liveness` |

Spring Boot 3.4+/4.0, Kubernetes ortamını otomatik algılar ve bu iki durumu ayrı endpoint olarak sunar. Yapman gereken tek şey `application.yaml` içinde açıkça etkinleştirmektir:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState, db, broker
        liveness:
          include: livenessState
```

> **Altın Kural:** Liveness probe'a **asla** veritabanı (`db`), Redis veya dış API kontrolü ekleme! Veritabanı 10 saniye yavaşlarsa Liveness başarısız olur, Kubernetes tüm Pod'larını aynı anda restart eder ve zaten zorlanan veritabanını "thundering herd" ile tamamen gömersin. Dış bağımlılıklar sadece **Readiness** grubunda yer almalıdır.

Eğer iş kritik özel bir kontrolün varsa (örneğin ödeme ağ geçidi token yenileme durumu), bunu Java'da temiz bir `HealthIndicator` olarak ekleyip `readiness` grubuna dahil edebilirsin:

```java
import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

@Component("broker")
public class EventBrokerHealthIndicator implements HealthIndicator {

    private final BrokerClient brokerClient;

    public EventBrokerHealthIndicator(BrokerClient brokerClient) {
        this.brokerClient = brokerClient;
    }

    @Override
    public Health health() {
        return brokerClient.isConnected()
                ? Health.up().withDetail("cluster", "kafka-prod-eu").build()
                : Health.down().withDetail("reason", "Broker bağlantısı koptu").build();
    }
}
```

Şimdi bu Spring Boot servisini üretim standartlarında bir Kubernetes `Deployment` manifestine yerleştirelim:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: app
          image: ghcr.io/acme/order-service:2.4.1
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              memory: "512Mi"
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
            failureThreshold: 12
            periodSeconds: 5
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8080 }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
            periodSeconds: 15
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]
```

Yukarıdaki YAML'da iki ustalık detayı gizli: Birincisi, `preStop` içinde 5 saniyelik `sleep` var. Çünkü Pod sonlandırılırken Kubernetes bir yandan uygulamaya `SIGTERM` yollar, diğer yandan `kube-proxy` yönlendirme kurallarını günceller. Bu iki işlem asenkron olduğu için 5 saniye beklemek, yolda olan son isteklerin `Connection Refused` yemesini önler.

İkincisi: `limits` altında **CPU limiti yok**, sadece bellek limiti var!

> **Mühendis Notu:** Bellek sıkıştırılamaz bir kaynaktır (dolunca OOM yersin), bu yüzden `requests.memory == limits.memory` yapmak öngörülebilirlik sağlar. Ancak CPU sıkıştırılabilir bir kaynaktır. Düşük gecikme (low latency) beklenen JVM servislerinde sert CPU limiti koymak, Linux CFS scheduler'ın GC veya trafik patlaması anında prosesi gereksiz yere yavaşlatmasına (CPU throttling) yol açar. Node üzerinde boş CPU varken uygulamanı neden boğasın?

## Ingress Öldü, Yaşasın Gateway API!

Eski Kubernetes derslerinde dış trafiği içeri almak için `Ingress` anlatılırdı. Ancak `Ingress` o kadar yetersizdi ki, basit bir canary yönlendirme veya header bazlı routing için bile `nginx.ingress.kubernetes.io/...` şeklinde onlarca satır, satıcıya bağımlı (vendor-locked) annotation yazmak zorunda kalırdık.

2027'de Kubernetes trafiğinin resmi ve modern standardı **Gateway API**'dır. Gateway API rolleri temizce ayırır: Altyapı/Platform ekibi `Gateway` kaynağını (TLS sertifikaları, portlar, load balancer) yönetir; uygulama geliştiricisi ise sadece kendi `HTTPRoute` tanımını yazar. Üstelik canary deployment (trafiğin %10'unu yeni versiyona yönlendirme) yerleşik ve taşınabilir olarak gelir:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: order-service-route
spec:
  parentRefs:
    - name: prod-gateway
      namespace: gateway-system
  hostnames:
    - "api.acme.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api/v1/orders
      backendRefs:
        - name: order-service-v1
          port: 80
          weight: 90
        - name: order-service-v2
          port: 80
          weight: 10
```

Annotation çorbası yok, Envoy/Cilium/Istio/NGINX arasında geçiş yaparken sıfır yeniden yazım, doğrudan tip güvenli (typed) YAML. İşte modern platform mühendisliği budur.

## Gerçek Hayatta Ne Zaman Patlar?

- **PodDisruptionBudget (PDB) unutmak:** Altyapı ekibi node güncellemesi (node drain) yaparken PDB tanımlı değilse 3 kopyanın 3'ü birden aynı anda kapatılabilir. En azından `minAvailable: 1` (veya `maxUnavailable: 1`) tanımla.
- **Liveness ve Readiness'ı aynı endpoint'e bağlayıp içine DB koymak:** Küçük bir veritabanı dalgalanması tüm cluster'ı `CrashLoopBackOff` cehennemine çevirir.
- **`requests` değerlerini sallamak:** `requests` değeri, Kubernetes Scheduler'ın Pod'u hangi node'a koyacağına karar verirken baktığı tek sayıdır. Gerçekte 600 MB yiyen Spring Boot servisine `requests.memory: 128Mi` yazarsan node aşırı yüklenir ve rastgele Pod'lar tahliye (evict) edilir.
- **Graceful shutdown + `preStop` ikilisini atlamak:** Rolling update sırasında kullanıcıların %1'i sürekli `502/503` hatası alır ve "deploy ederken site hep kısa bir an gidiyor" şikayeti gelir.

## Özet ve Altın Kurallar

- **Pod'lar ölümlüdür, kimlikleri yoktur:** Sabit erişim için `Service`, süreklilik ve kesintisiz güncelleme için `Deployment` kullan.
- **Üç probe'u doğru ayır:** `startupProbe` yavaş açılışı korur, `readinessProbe` trafiği yönetir, `livenessProbe` sadece kilitlenmiş prosesi kurtarır (asla dış bağımlılık içermez).
- **Sıfır kesinti bir takım oyunudur:** `server.shutdown: graceful` + `preStop: sleep 5` + `PodDisruptionBudget` üçlüsü olmadan gerçek zero-downtime deployment olmaz.
- **Yeni projelerde Ingress yerine Gateway API kullan:** Rol ayrımı, tip güvenliği ve yerleşik canary/header routing ile geleceğe uyumlu kal.

## Pratik Görev

Yerel makinenizde `kind` veya `k3d` ile tek node'lu bir Kubernetes cluster'ı ayağa kaldır (5 dakikanı alır). Ders 1'de oluşturduğun Spring Boot imajını bu cluster'a şu özelliklerle deploy et:

1. `replicas: 2`, `startupProbe`, `readinessProbe` ve `livenessProbe` tanımlı bir `Deployment` ve `Service` yaz.
2. Uygulamaya `/api/boom` adında, çağrıldığında özel bir `HealthIndicator`'ı `DOWN` durumuna çeken bir test endpoint'i ekle.
3. Pod'lardan birine `/api/boom` isteği attığında `kubectl get endpoints` çıktısını izle: o Pod'un saniyeler içinde trafikten çıkarıldığını ama **restart edilmediğini** doğrula.
4. Ardından yeni bir imaj etiketiyle `kubectl rollout restart` yaparken başka bir terminalden `while true; do curl -s -o /dev/null -w "%{http_code}\n" ...; sleep 0.2; done` ile tek bir `502` hatası bile almadan geçiş yapıp yapamadığını test et.

Harika, Kubernetes'in temelini cebe attık. Peki her proje gerçekten Kubernetes'i hak ediyor mu? Ders 3'te şapkamızı ters çevirip soracağız: **Serverless, WebAssembly ve Ne Zaman Kubernetes Gerekmez?**

# Bölüm 13 — Ders 4: Infrastructure as Code (IaC): Terraform, OpenTofu ve Pulumi

Bir zamanlar her şey güzeldi. Bir mühendis gece 02:00'de prod'daki bir gecikme sorununu çözmek için AWS veya GCP konsoluna girdi, iki güvenlik grubu (Security Group) kuralı ekledi, bir cache boyutunu artırdı, "sonra dokümante ederim" deyip uyudu. Altı ay sonra o mühendis başka şirkete geçti. Ertesi hafta felaket kurtarma (Disaster Recovery) tatbikatında "hadi aynı ortamı ikinci bölgede sıfırdan kuralım" denildiğinde kimse sistemin neden çalıştığını bilmiyordu. Buna sektörde **ClickOps (Tıklama Mühendisliği)** ve ortaya çıkan o eşsiz, tekrarlanamaz sunuculara da **Kar Tanesi Sunucu (Snowflake Server)** diyoruz.

Ders 2'de Kubernetes'in *arzulanan durum* (desired state) felsefesini görmüştük. **Infrastructure as Code (IaC)**, bu felsefeyi tüm bulut altyapına — ağlara, veritabanlarına, DNS kayıtlarına, IAM rollerine, hatta Ders 3'teki Serverless servislerine — taşır. Altyapın artık konsolda tıklanan büyülü ayarlar değil; Git'te versiyonlanan, Code Review'dan geçen ve otomatik test edilen **koddur**.

## State (Durum) Dosyası ve Bildirimsel (Declarative) Güç

IaC araçlarının kalbinde tek bir kavram yatar: **State (Durum) Dosyası**. Sen koda "bana bir PostgreSQL 17 veritabanı ve bir S3 bucket ver" yazarsın. IaC motoru üç şeyi karşılaştırır:

1. **Kodun** (Ne olmasını istiyorsun?)
2. **State dosyan** (En son ne kurduğunu biliyorsun?)
3. **Gerçek Bulut** (Şu an bulutta gerçekten ne var?)

Aradaki farkı hesaplar ve sana bir **`plan`** (değişiklik özeti) sunar: *"2 kaynak eklenecek, 1 kaynak güncellenecek, 0 kaynak silinecek."* Onay verdiğinde **`apply`** çalışır. Üretim ortamında bu döngü yerel bilgisayardan değil, mutlaka Pull Request üzerinden yürür:

```text
  Geliştirici (Git PR)
         |
         v
  +--------------------+     +-----------------------+
  | CI: tofu plan      | --> | Policy Check (OPA)    |  <-- "S3 public olamaz!"
  +--------------------+     +-----------------------+
         | (PR Yorumuna Plan Çıktısı + Takım Onayı)
         v
  +--------------------+     +-----------------------+
  | CD: tofu apply     | <-> | Remote State + Lock   |  <-- Şifreli S3/GCS + Kilit
  +--------------------+     +-----------------------+
         |
         v
  Bulut Altyapısı (VPC, PostgreSQL, Cloud Run / EKS, Secrets)
```

> **Altın Kural:** State dosyasını (`terraform.tfstate`) **asla** Git'e commit etme ve asla tek bir mühendisin laptopunda tutma! State dosyası şifreler, erişim anahtarları ve tüm altyapının haritasını içerir. Her zaman **Remote State** (şifreli S3/GCS) + **State Locking** (iki kişinin aynı anda `apply` yapıp altyapıyı bozmasını engelleyen kilit) kullan.

## 2027'nin Üç Büyük Oyuncusu: Terraform, OpenTofu ve Pulumi

2023'te HashiCorp'un Terraform lisansını BSL'ye (kaynak erişimli ama açık kaynak olmayan lisans) çevirmesiyle ekosistem kalıcı olarak değişti. Linux Foundation çatısı altında doğan **OpenTofu**, 2027 itibarıyla açık kaynak dünyasının fiili standardı hâline geldi ve Terraform'un uzun yıllar eksik bıraktığı **yerleşik istemci tarafı state şifreleme (client-side state encryption)** gibi kritik özelliklerle öne geçti.

Öte yandan, HCL gibi özel bir yapılandırma dili (DSL) yerine gerçek bir programlama diliyle (Java, TypeScript, Go, Python) altyapı yazmak isteyen ekiplerin favorisi ise **Pulumi**.

| Kriter | Terraform | OpenTofu | Pulumi |
| :--- | :--- | :--- | :--- |
| **Lisans** | BSL (Ticari kısıtlı) | **MPL 2.0 (Tam Açık Kaynak)** | **Apache 2.0 (Tam Açık Kaynak)** |
| **Dil** | HCL (DSL) | HCL (Terraform uyumlu) | **Java, TypeScript, Go, Python, C#** |
| **State Şifreleme** | Harici (S3/KMS bağımlı) | **Yerleşik (Client-side)** | Yerleşik (KMS/Passphrase) |
| **Soyutlama & Test** | Modüller + `tofu test` | Modüller + `tofu test` | **JUnit 5, IDE autocomplete, OOP** |
| **En İyi Seçim** | Mevcut HashiCorp/IBM ekosistemi | Standart, açık kaynak HCL arayanlar | Altyapıyı uygulama diliyle (Java) birleştirmek isteyenler |

## Pratikte Kod: OpenTofu (HCL) vs. Pulumi (Java 25) + Spring Boot Entegrasyonu

Diyelim ki Spring Boot sipariş servisimiz için yönetilen bir PostgreSQL veritabanı ve bir gizli anahtar deposu (Secret) kuracağız. Önce **OpenTofu (HCL)** ile nasıl göründüğüne bakalım:

```hcl
terraform {
  encryption {
    key_provider "pbkdf2" "state_key" {
      passphrase = var.state_passphrase
    }
    method "aes_gcm" "encrypted_state" {
      keys = key_provider.pbkdf2.state_key
    }
    state {
      method   = method.aes_gcm.encrypted_state
      enforced = true
    }
  }
}

resource "aws_db_instance" "orders_db" {
  identifier              = "orders-prod-db"
  engine                  = "postgres"
  engine_version          = "17.2"
  instance_class          = "db.t4g.medium"
  allocated_storage       = 50
  storage_encrypted       = true
  backup_retention_period = 14
  deletion_protection     = true
}
```

Şimdi aynı felsefeyi, ekibinin zaten ustası olduğu **Java** ile **Pulumi**'de yazalım. Tip güvenliği, IDE tamamlama ve döngü/koşul gücü anında elinin altında:

```java
import com.pulumi.Pulumi;
import com.pulumi.aws.rds.Instance;
import com.pulumi.aws.rds.InstanceArgs;
import com.pulumi.aws.secretsmanager.Secret;
import com.pulumi.aws.secretsmanager.SecretArgs;

public class OrdersInfra {
    public static void main(String[] args) {
        Pulumi.run(ctx -> {
            var env = ctx.stackName(); // "dev", "staging", "prod"
            boolean isProd = "prod".equals(env);

            var db = new Instance("orders-db-" + env, InstanceArgs.builder()
                    .engine("postgres")
                    .engineVersion("17.2")
                    .instanceClass(isProd ? "db.r7g.large" : "db.t4g.micro")
                    .allocatedStorage(isProd ? 100 : 20)
                    .storageEncrypted(true)
                    .deletionProtection(isProd)
                    .build());

            var dbSecret = new Secret("orders-db-secret-" + env, SecretArgs.builder()
                    .name("orders/" + env + "/db-credentials")
                    .build());

            ctx.export("dbEndpoint", db.endpoint());
            ctx.export("secretName", dbSecret.name());
        });
    }
}
```

Peki IaC'nin oluşturduğu bu veritabanı ve sırlar (secrets), Spring Boot uygulamamıza **hiçbir şifre kopyala-yapıştır yapmadan** nasıl ulaşır? Modern Spring Boot 3.4+/4.0 + Spring Cloud AWS (veya Kubernetes External Secrets) ile uygulama açılırken sırları doğrudan Secrets Manager'dan çeker:

```yaml
spring:
  application:
    name: order-service
  config:
    import: "aws-secretsmanager:orders/${APP_ENV}/db-credentials"
  datasource:
    url: jdbc:postgresql://${db.host}:5432/orders
    username: ${db.username}
    password: ${db.password}
```

> **Mühendis Notu:** IaC ile uygulama arasındaki köprü **asla** Slack'ten atılan şifreler olmamalıdır. IaC altyapıyı ve boş/otomatik üretilen gizli anahtarı yaratır; Spring Boot servisi ise IAM rolü (IRSA / Workload Identity) sayesinde bu sırrı çalışma zamanında güvenle okur.

## Sık Yapılan Hatalar ve Tuzaklar

- **Drift (Kayma) ve Konsoldan Acil Müdahale:** Birisi yangın söndürürken konsoldan manuel ayar değiştirir ve IaC kodunu güncellemezse **Configuration Drift** oluşur. Bir sonraki `apply` o manuel düzeltmeyi sessizce ezer ve yangın tekrar çıkar! Haftalık otomatik drift taraması (`plan -detailed-exitcode`) çalıştır ve konsolda yazma yetkisini (Break-Glass hariç) kapat.
- **Dev Monolitik State Dosyası:** Tüm şirketin ağını, 15 veritabanını ve 30 mikroservisini tek bir dev state dosyasına koymak, tek bir yanlış değişikliğin tüm şirketi uçurma (blast radius) riskini yaratır ve `plan` süresini 10 dakikaya çıkarır. State'i yaşam döngüsüne göre böl: `network`, `data-platform`, `orders-service`.
- **`deletion_protection` ve `prevent_destroy` unutmak:** Küçük bir isim değişikliği bazen IaC'nin veritabanını "sil ve yeniden oluştur (`-/+`)" planı çıkarmasına neden olur. Veritabanları ve kritik depolama alanlarında mutlaka yok etme koruması aç ve `plan` çıktısındaki kırmızı `destroy` satırlarını iki kez oku.
- **Ortamlar arası kopyala-yapıştır (Copy-Paste):** `dev`, `staging` ve `prod` için tamamen farklı dosyalar kopyalamak yerine aynı modülü farklı parametrelerle çağır. Aksi hâlde staging'de test ettiğin şey prod ile aynı olmaz.

## Özet ve Altın Kurallar

- **ClickOps yasaktır:** Üretimde ve staging'de hiçbir altyapı değişikliği konsoldan elle yapılmamalıdır; tek gerçek kaynak Git'tir.
- **State kutsaldır:** Remote, kilitli (locked), şifreli (encrypted) ve küçük parçalara (düşük blast radius) bölünmüş olmalıdır.
- **Doğru aracı seç:** Standart, açık kaynak HCL ekosistemi için **OpenTofu**; altyapıyı Java/TypeScript ile tip güvenli ve JUnit testli yazmak için **Pulumi** seç.
- **Uygulama ile altyapıyı sır paylaşmadan bağla:** IAM/Workload Identity ve Secrets Manager entegrasyonuyla `application.yaml` içinde tek bir açık şifre bile bırakma.

## Pratik Görev

Yerel makinenizde gerçek bir bulut hesabı harcamadan **LocalStack** (AWS emülatörü) ve **OpenTofu** (veya **Pulumi Java**) kur:

1. LocalStack'i Docker ile ayağa kaldır.
2. OpenTofu veya Pulumi Java ile LocalStack üzerinde bir **S3 bucket** (`invoices-bucket`) ve bir **SQS kuyruğu** (`invoice-events`) tanımla; S3 bucket'ta public erişimi engelleyen politikayı ekle.
3. `plan` ve `apply` adımlarını çalıştır.
4. Şimdi bilinçli bir **Drift** yarat: AWS CLI ile LocalStack'teki SQS kuyruğunun bir özelliğini (örneğin `VisibilityTimeout`) elle değiştir, ardından tekrar `plan` çalıştırıp IaC'nin bu kaymayı nasıl yakaladığını gözlemle.

Altyapımız artık kod oldu, tekrarlanabilir ve güvenli. Peki bu güzelim altyapı ay sonunda CFO'nun kalbine indirecek bir bulut faturası çıkarırsa ne yapacağız? Ders 5'te Bölüm 13'ü taçlandırıyoruz: **FinOps 2027: Bulut Maliyetlerini Mühendislik Gözüyle Optimize Etmek**.

# Bölüm 5 — Ders 1: Git'in İç Mimarisi: Commit, Tree, Blob ve Branch Nasıl Çalışır?

Cuma akşamı saat 17:45. Takımdaki bir geliştirici —ya da 2027'de sıkça gördüğümüz üzere fazla hevesli bir agentic coding asistanı— terminalde ne olduğunu tam anlamadığı bir komutu çalıştırıyor ve ekranda o meşhur kırmızı uyarı beliriyor: `You are in 'detached HEAD' state.` Ardından gelen panik mesajı her ekibin ortak travmasıdır: *"Branch'im kayboldu, iki günlük kodum uçtu!"*

Kahveni al ve arkana yaslan; sana güzel bir haberim var: **Kodun hiçbir yere gitmedi.** Git, çoğu geliştiricinin sandığı gibi sihirli ve kırılgan bir kara kutu değildir. Aksine, özünde son derece sade, değiştirilemez (immutable) bir **içerik adreslemeli dosya sistemidir (Content-Addressable Storage — CAS)**. Üzerine de yönlü çevrimsiz bir graf (**DAG — Directed Acyclic Graph**) giydirilmiştir.

`.git` klasörünün kapağını bir kez kaldırdığında, `rebase` yaparken ellerin titremeyi bırakır, `detached HEAD` seni korkutmaz ve Git komutlarını ezberlemek yerine mantığıyla çıkarırsın. Gel, kaputu açalım.

---

## İçerik Adreslemeli Depolama: `.git/objects` Dünyası

Git'i anlamanın ilk adımı şu efsaneyi yıkmaktır: **Git, varsayılan olarak dosyalar arasındaki farkları (diff) değil, projenin anlık görüntülerini (snapshot) saklar.** Bir dosyayı değiştirdiğinde Git, o dosyanın yeni hâlini sıkıştırır, içeriğinin kriptografik özetini (hash) alır ve bu özetle `.git/objects` altına kaydeder.

Buradaki kritik nokta şudur: **Aynı içeriğe sahip iki dosya, farklı klasörlerde ve farklı isimlerle dursa bile Git veritabanında tek bir nesne olarak saklanır.** Çünkü adres, dosya adına değil, içeriğin hash'ine göre belirlenir.

> **Mühendis Notu:** Git tarih boyunca 40 karakterlik SHA-1 hash kullandı. Ancak 2027 itibarıyla yeni kurumsal projelerde ve güvenlik hassasiyeti yüksek repolarda `git init --object-format=sha256` ile **SHA-256** nesne formatı artık standartlaşmış durumda. Kavramsal mimari birebir aynı; sadece adresler 64 karakterlik, çarpışmaya (collision) dayanıklı özetlerden oluşuyor.

Git'in tüm evreni yalnızca **dört temel nesne tipinden** oluşur:

| Nesne Tipi | Ne Saklar? | Dosya Adı İçerir mi? | Kısa Benzetme |
| :--- | :--- | :---: | :--- |
| **`blob`** | Dosyanın saf içeriği (byte dizisi) | Hayır | İçinde metin olan etiketsiz zarf |
| **`tree`** | Klasör yapısı: izinler, nesne hash'i ve dosya/klasör adları | Evet | Zarfları listeleyen klasör fihristi |
| **`commit`** | Kök `tree` hash'i, ebeveyn commit(ler), yazar, tarih ve mesaj | Hayır | Fihristin tarihli fotoğrafı |
| **`tag`** | Belirli bir commit'e işaret eden imzalı/açıklamalı etiket | Hayır | Fotoğraf albümündeki kalıcı ayraç |

"Peki her commit'te bütün dosyaların kopyasını tutuyorsa disk patlamıyor mu?" diye sorabilirsin. Değişmeyen dosyalar için Git yeni `blob` üretmez; yeni `tree`, eski `blob`'un hash'ine işaret eder. Üstelik `git gc` (garbage collection) devreye girdiğinde Git, benzer nesneleri arka planda **packfile** (`.git/objects/pack`) formatında delta sıkıştırmasıyla paketler. Yani hem snapshot basitliğini hem delta verimliliğini aynı anda alırsın.

---

## Commit, Tree, Blob ve Branch: Büyük Resim

Şimdi bu parçaların bir Spring Boot mikroservis reposunda nasıl birbirine bağlandığına bakalım:

```text
  [HEAD] ──► (refs/heads/main) ──► [Commit C2: "feat: add virtual threads"]
                                      │           │
                                   parent       tree
                                      ▼           ▼
                              [Commit C1]    [Tree T2 (root)]
                                                  ├── pom.xml        ──► [Blob a1b2...]
                                                  └── src/           ──► [Tree T3]
                                                                            └── App.java ──► [Blob c3d4...]
```

Bu diyagramda dikkatini çekmesi gereken en çarpıcı detay **branch** kavramıdır. Eski nesil versiyon kontrol sistemlerinde yeni bir branch açmak, tüm klasörü kopyalamak anlamına geliyordu. Git'te ise bir **branch, `.git/refs/heads/` klasöründe duran ve içinde yalnızca tek bir commit hash'i yazan 41 byte'lık (SHA-256'da 65 byte) düz bir metin dosyasıdır.**

Hepsi bu! `git switch -c feature/payment` dediğinde Git sadece yeni bir 41 byte'lık dosya oluşturur ve `HEAD` dosyasının içeriğini `ref: refs/heads/feature/payment` olarak günceller. Bu yüzden Git'te dallanma mikrosaniyeler sürer.

Peki o meşhur **detached HEAD** nedir? Normalde `HEAD` bir branch'e (sembolik referansa) işaret eder. Sen `git checkout <commit-hash>` diyerek doğrudan bir commit'e gidersen, `HEAD` artık bir branch adına değil, doğrudan o commit'in hash'ine işaret eder. Yani "başın bir dala bağlı değil" demektir. Orada yeni commit atarsan kaybolmaz; sadece bir branch oluşturup (`git switch -c kurtarma`) o commit'i bir dala bağlaman yeterlidir.

Kendi repoda bunu çıplak gözle görmek için Git'in alt seviye (*plumbing*) komutlarını çalıştırabilirsin:

```bash
# HEAD şu an neye işaret ediyor?
cat .git/HEAD
# Çıktı: ref: refs/heads/main

# main branch'inin tuttuğu commit hash'ini gör
cat .git/refs/heads/main

# O commit nesnesinin ham içeriğini (tree, parent, author) incele
git cat-file -p HEAD

# Commit'in işaret ettiği kök tree'yi (klasör yapısını) listele
git cat-file -p HEAD^{tree}
```

> **Altın Kural:** Git'te bir commit'in hash'i; kendi `tree` hash'i, ebeveyn commit hash'i, yazar bilgisi ve zaman damgasının özetidir. Geçmişteki tek bir satırı veya virgülü değiştirirsen, o commit'ten başlayarak yukarıdaki tüm commit'lerin hash'leri domino taşı gibi değişir. Git'in tarihçesi bu yüzden kriptografik olarak kurcalamaya karşı korumalıdır.

---

## Git'in Nesne Modelini Modern Java 25 ile Modellemek

Bir kavramı gerçekten anlamanın en iyi yolu, onun minyatür bir sürümünü kodlamaktır. Git'in bir `blob` nesnesini nasıl paketleyip hash'lediğini **Java 21–25**'in `sealed interface`, `record` ve Pattern Matching özellikleriyle birkaç satırda modelleyebiliriz:

```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.HexFormat;
import java.util.List;

public sealed interface GitObject permits GitObject.Blob, GitObject.Tree, GitObject.Commit {

    record Blob(byte[] content) implements GitObject {}

    record TreeEntry(String mode, String name, String hash) {}
    record Tree(List<TreeEntry> entries) implements GitObject {}

    record Commit(String treeHash, List<String> parentHashes, String author, String message)
            implements GitObject {}

    default String typeName() {
        return switch (this) {
            case Blob _   -> "blob";
            case Tree _   -> "tree";
            case Commit _ -> "commit";
        };
    }

    static String computeHash(GitObject object, byte[] body) throws Exception {
        // Git formatı: "<tip> <boyut>\0<içerik>"
        byte[] header = "%s %d\0".formatted(object.typeName(), body.length)
                .getBytes(StandardCharsets.UTF_8);

        MessageDigest digest = MessageDigest.getInstance("SHA-256");
        digest.update(header);
        digest.update(body);
        return HexFormat.of().formatHex(digest.digest());
    }
}
```

Gördüğün gibi Git'in kalbinde ne gizemli bir veritabanı motoru ne de karmaşık bir ikili protokol var; yalnızca `<tip> <boyut>\0<içerik>` formatının hash'i ve zlib sıkıştırması bulunuyor.

Peki bu iç mimari **Spring Boot 3.4+/4.0** üretim ortamında ne işimize yarar? Production'da bir hata patladığında "Acaba şu an Kubernetes pod'unda hangi kod çalışıyor?" sorusunun tek kesin cevabı commit hash'idir. `git-commit-id-maven-plugin` ile build anında üretilen `git.properties` dosyasını Spring Boot Actuator otomatik okur; hatta bunu OpenTelemetry trace'lerine de bağlayabilirsin:

```java
import org.springframework.boot.info.GitProperties;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
public class BuildMetadataController {

    private final GitProperties gitProperties;

    public BuildMetadataController(GitProperties gitProperties) {
        this.gitProperties = gitProperties;
    }

    @GetMapping("/internal/version")
    public Map<String, String> version() {
        return Map.of(
                "branch", gitProperties.getBranch(),
                "commit", gitProperties.getShortCommitId(),
                "commitTime", gitProperties.getCommitTime().toString()
        );
    }
}
```

Böylece bir hata raporundaki `commit` hash'i, doğrudan Git DAG'ındaki değişmez snapshot'a 1-e-1 eşlenir. "Bende çalışıyordu" devri resmen kapanır.

---

## Sık Yapılan Hatalar ve Tuzaklar

Git'in iç mimarisini bilmemek, gerçek hayatta şu dört pahalı tuzağa düşmeye yol açar:

1. **Hassas veriyi (API key, `.env`) commit'leyip sonraki commit'te silmek:** Dosyayı `C2` commit'inde silsen bile `C1`'in işaret ettiği `blob` hâlâ `.git/objects` içinde dipdiri durur. Push ettiğin anda o anahtar sızmıştır. Çözüm geçmişi temizlemek değil, **o anahtarı derhal iptal edip (revoke) yenilemektir**.
2. **Büyük ikili (binary) dosyaları doğrudan repoya atmak:** 50 MB'lık bir test videosunu veya yerel AI model ağırlığını her güncellediğinde Git yeni bir `blob` saklar. Birkaç ay sonra ekibe yeni katılan geliştirici `git clone` yaparken gigabyte'larca tarihçe indirmek zorunda kalır. Büyük binary'ler için **Git LFS** veya dış artifact deposu kullan.
3. **"Branch sildim, kodlarım sonsuza kadar gitti" paniği:** `git branch -D` yalnızca 41 byte'lık o işaretçi dosyasını siler. Commit nesneleri `git gc` temizleyene kadar (varsayılan 30–90 gün) diskte kalır. Ders 3'te göreceğimiz `git reflog` ile saniyeler içinde geri alınabilir.
4. **Üç ağaç modelini karıştırmak:** Git aynı anda üç yerle çalışır: **Working Directory** (diskteki dosyaların), **Index / Staging Area** (bir sonraki commit için hazırladığın taslak `tree`) ve **HEAD** (son commit). `git add` yaptığında dosya içeriği daha commit atmadan `.git/objects` içine `blob` olarak yazılır!

---

## Özet ve Altın Kurallar

- **Git bir dosya sistemi ve DAG'dır:** Diff değil snapshot saklar; nesneler içerik hash'iyle adreslenir ve değiştirilemezdir.
- **Dört yapı taşı her şeyi açıklar:** `blob` içeriktir, `tree` klasördür, `commit` tarihli snapshot'tır, `tag` sabit etikettir.
- **Branch sadece bir etikettir:** Bir commit hash'ini tutan küçücük bir metin dosyasıdır; silinmesi commit'leri anında yok etmez.
- **Hash = Güvenilirlik:** Bir commit hash'i, o andaki tüm kod tabanının ve geçmişinin kriptografik garantisidir; production izlenebilirliğinde (Actuator, OpenTelemetry) bunu mutlaka kullan.

---

## Pratik Görev

Mevcut bir Java/Spring Boot projenin kök dizininde terminali aç ve şu adımları uygula:

1. `cat .git/HEAD` komutuyla aktif branch'i bul, ardından `git cat-file -p HEAD` ve `git cat-file -p HEAD^{tree}` komutlarıyla kök klasörden bir `.java` dosyasının `blob` içeriğine kadar adım adım in.
2. Ardından Java 21+ kullanarak kendi küçük **Git nesne okuyucunu** yaz: `.git/HEAD` dosyasını okuyup aktif commit hash'ini çözen, `.git/objects/<ilk-2-karakter>/<kalan-hash>` dosyasını `java.util.zip.InflaterInputStream` ile açıp ham commit metnini konsola yazdıran 30–40 satırlık bir `main` metodu geliştir. Git'in perde arkasındaki ham metni kendi Java kodunla ekranda gördüğünde, Git'e bakışın kalıcı olarak değişecek.

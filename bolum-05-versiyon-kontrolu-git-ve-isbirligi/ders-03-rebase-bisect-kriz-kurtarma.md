# Bölüm 5 — Ders 3: Rebase, Cherry-Pick, Bisect ve Kriz Anında Git Kurtarma Operasyonları

Salı sabahı saat 10:15. Ödeme servisinin p99 gecikmesi aniden 40 ms'den 900 ms'ye fırlamış. Son iki haftada `main` branch'ine 40'tan fazla commit atılmış ve hiçbiri ilk bakışta şüpheli görünmüyor. Aynı dakikada masanın öbür ucundan acı bir feryat yükseliyor: *"Yanlışlıkla `git reset --hard HEAD~3` yaptım, bütün sabah yazdığım kod gitti!"*

İşte kıdemli mühendis ile panikleyen geliştirici arasındaki fark tam bu anlarda ortaya çıkar. Git sadece `add`, `commit`, `push` üçlüsünden ibaret değildir; doğru kullanıldığında seni en karanlık production krizlerinden tereyağından kıl çeker gibi çıkaran cerrahi bir alet çantasıdır. Gel, bu çantanın en keskin dört aracına —**rebase**, **cherry-pick**, **bisect** ve **reflog**— yakından bakalım.

---

## `git rebase`: Tarihçeyi Temizlemek mi, Ateşle Oynamak mı?

Ders 1'de gördüğümüz gibi her commit, ebeveyninin hash'ini kendi kimliğine gömer. `git merge` iki dalı yeni bir *merge commit* ile birleştirirken, `git rebase` senin dalındaki commit'leri alır, hedef dalın ucuna tek tek yeniden uygular ve **yepyeni hash'lere sahip tertemiz bir doğrusal geçmiş** üretir:

```text
Rebase Öncesi:
main     ── A ── B ── C
                  \
feature            D ── E

git rebase main Sonrası:
main     ── A ── B ── C
                       \
feature                 D' ── E'   (Yeni ebeveyn = yeni hash!)
```

Rebase'in gerçek süper gücü **interaktif moddur (`git rebase -i`)**. Gün içinde `"wip"`, `"test denemesi"`, `"typo"`, `"bu sefer kesin çalışır"` diye 9 tane dağınık commit attın diyelim. PR açmadan önce `git rebase -i main` (veya `git commit --fixup` + `git rebase -i --autosquash main`) ile bunları 1–2 anlamlı, atomik commit'te birleştirirsin. Code review yapan ekip arkadaşın (veya 2027'de PR'ını özetleyen AI inceleme botu) sana minnettar kalır.

> **Altın Kural:** **Paylaşılan (public) bir branch'te asla rebase yapma!** `main` gibi herkesin üzerine kod yazdığı bir dalın geçmişini değiştirirsen, ekibin geri kalanının yerel tarihçesi bozulur. Kendi kişisel PR branch'ini rebase ettikten sonra push ederken de `git push --force` yerine mutlaka **`git push --force-with-lease`** kullan; böylece o sırada başka biri (ya da bir CI botu) dalına commit attıysa Git seni uyarır ve başkasının emeğini sessizce ezmezsin.

---

## `git cherry-pick` ve `git revert`: Cerrahi Müdahale Araçları

Bazen tüm bir dalı değil, yalnızca **tek bir commit'i** başka bir dala taşımak istersin. Örneğin `main` üzerinde kritik bir Spring Security yetki açığını kapattın ve aynı yamayı müşterilerin kullandığı `release/2.4` dalına da acilen uygulaman gerekiyor. İşte burada `git cherry-pick` devreye girer:

```bash
git switch release/2.4
# -x bayrağı, commit mesajına kaynak hash'i otomatik ekler (denetim izi için şart)
git cherry-pick -x 9f8a7b6c
```

Peki ya `main` branch'ine merge edilmiş bir commit production'ı bozduysa? Sakın geçmişi silmeye kalkma! **`git revert <commit-hash>`** kullan. `revert`, bozuk commit'i silmez; onun tam tersi değişiklikleri yapan **yeni bir commit** oluşturur. Hem ekip arkadaşlarının yerel reposu bozulmaz, hem de finansal sistemler ve EU AI Act gibi regülasyonların şart koştuğu değiştirilemez denetim izi (audit trail) korunmuş olur.

---

## `git bisect`: 1.000 Commit Arasında Suçluyu 10 Adımda Bulmak

Yazının başındaki gizemli p99 gecikmesine veya sinsice araya karışmış bir iş mantığı hatasına dönelim. 1.024 commit geriye tek tek bakmak saatler sürer. `git bisect` ise Git DAG'ı üzerinde **ikili arama (binary search)** yapar: $\log_2(1024) = 10$ adımda suçlu commit'i şak diye önüne koyar!

Daha da güzeli: Bunu elle yapmak zorunda değilsin. Hatanın tekrarlanabilir bir **JUnit 5 regresyon testini** yazıp `git bisect run` komutuna verirsen, sen kahveni yudumlarken Git suçluyu otomatik bulur.

Diyelim ki Spring Boot sipariş servisimizde kampanya indirimi hesaplaması son haftalarda kuruş hatası vermeye başladı. Önce hatayı yakalayan bağımsız bir regresyon testi yazalım (bu dosyayı commit'lemeden, untracked olarak çalışma dizininde bırakabiliriz):

```java
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import static org.assertj.core.api.Assertions.assertThat;

class OrderPricingRegressionTest {

    @Test
    void shouldApplyPercentageDiscountWithHalfEvenRounding() {
        var pricingService = new OrderPricingService();

        BigDecimal result = pricingService.calculateTotal(
                new BigDecimal("199.95"),
                new BigDecimal("0.15")
        );

        assertThat(result).isEqualByComparingTo("169.96");
    }
}
```

Şimdi Git'e "Şu an bozuk (`HEAD`), iki hafta önceki `v2.14.0` etiketi sağlamdı; aradaki suçluyu bu testle bul" diyoruz:

```bash
git bisect start
git bisect bad HEAD
git bisect good v2.14.0

# Test 0 dönerse commit "good", 1 dönerse "bad" işaretlenir
git bisect run ./mvnw test -Dtest=OrderPricingRegressionTest -q

# Suçlu bulunduğunda normale dön
git bisect reset
```

> **Mühendis Notu:** Ders 2'de konuştuğumuz gibi `main` üzerindeki her commit'in derlenebilir ve yeşil kalması, `git bisect run` için altın değerindedir. Eğer eski bir commit derlenmiyorsa, çalıştırdığın script'in **`exit 125`** döndürmesi Git'e *"bu commit'i test edemedim, atla ve komşusuna bak"* mesajını verir.

---

## Kriz Anında Kurtarma: `git reflog` ve Acil Durum Rehberi

Gelelim `git reset --hard HEAD~3` yapıp yüzü bembeyaz olan arkadaşımıza. Ders 1'de söz verdiğimiz o kurtarıcıyla tanışma vakti: **`git reflog`**.

`reflog` (reference log), Git'in senin bilgisayarındaki **uçuş kara kutusudur**. `HEAD`'in son 30–90 gün içinde yaptığı her hareketi —`checkout`, `commit`, `rebase`, `reset`, `merge`— kronolojik olarak kaydeder.

```bash
git reflog -n 5
# a1b2c3d HEAD@{0}: reset: moving to HEAD~3
# 9f8e7d6 HEAD@{1}: commit: feat: add idempotency key to checkout
# 4c5d6e7 HEAD@{2}: commit: test: add Testcontainers redis test

# Kayboldu sanılan commit'i tek satırda yeni bir dala bağlayıp kurtar!
git switch -c kurtarma 9f8e7d6
```

Kriz anında elinin altında bulunması gereken hızlı başvuru tablosu:

| Kriz Senaryosu | Ne Oldu? | Güvenli Kurtarma Komutu |
| :--- | :--- | :--- |
| `reset --hard` ile commit kaybettim | `HEAD` geriye çekildi, nesneler hâlâ `.git/objects`'te | `git reflog` → `git switch -c kurtarma <sha>` |
| Yanlışlıkla branch sildim (`-D`) | 41 byte'lık ref dosyası silindi | `git reflog` → `git branch <dal-adi> <sha>` |
| `main`'e bozuk commit push'ladım | Paylaşılan tarihçeyi bozmadan geri almalısın | `git revert <sha>` |
| Rebase sırasında conflict içinde kayboldum | Yarım kalmış rebase durumundasın | `git rebase --abort` |
| Commit attım ama 1 dosyayı unuttum (push yok) | Son commit'i güncellemek istiyorsun | `git add <dosya>` → `git commit --amend --no-edit` |

---

## Sık Yapılan Hatalar ve Tuzaklar

1. **Hiç commit'lenmemiş kodun `reflog` ile kurtulacağını sanmak:** `reflog` yalnızca commit'lenmiş (veya `git stash` / `git add` ile `.git/objects`'e girmiş) verileri korur. Hiç `add` veya `commit` yapmadan `git reset --hard` çalıştırırsan o satırlar gerçekten gider. Şüpheye düştüğünde önce `git stash push -u` yap!
2. **`--force` ile başkasının işini buharlaştırmak:** Ortak bir PR branch'inde ya da CI'ın otomatik format commit'i attığı bir dalda `git push --force` kullanmak sessiz veri kaybına yol açar. Daima `--force-with-lease` kullan.
3. **`cherry-pick`'i günlük birleştirme aracı yapmak:** Sürekli `cherry-pick` ile dal taşımak aynı değişikliğin farklı hash'lerle kopyalarını üretir ve ileride kâbus gibi merge conflict'lere yol açar. Sadece acil hotfix ve sürüm backport'ları için sakla.
4. **Kriz anında panikle rastgele Git komutları denemek:** İşler sarpa sardığında dur, `git status` ve `git reflog` çıktısını oku, hatta gerekirse tüm proje klasörünün bir yedeğini (`cp -r`) al; sonra müdahale et.

---

## Özet ve Altın Kurallar

- **Rebase yerel temizlik içindir:** Kişisel PR branch'ini temizle, paylaşılan dalların geçmişine dokunma ve her zaman `--force-with-lease` kullan.
- **Production'da geri alma = `git revert`:** Geçmişi silme, ters commit ile güvenli ve denetlenebilir biçimde geri dön.
- **Tahmin etme, `git bisect` ile ölç:** Binlerce commit arasında gizlenen regresyonu JUnit 5 testinle otomatik olarak $O(\log N)$ adımda yakala.
- **`reflog` senin güvenlik ağındır:** Commit'lenmiş hiçbir iş, `git gc` çalışana kadar gerçekten kaybolmaz.

---

## Pratik Görev

Kendi bilgisayarında boş bir klasörde küçük bir Java/Maven (veya Gradle) projesi başlat ve şu **10 dakikalık kriz tatbikatını** uygula:

1. `DiscountCalculator` adında basit bir sınıf yaz ve ardışık **8 küçük commit** at. 4. commit'te hesaplama formülüne bilinçli olarak küçük bir hata (örneğin yuvarlama veya yüzde hatası) ekle, 5–8. commit'lerde ise başka masum değişiklikler yap.
2. Ardından çalışma dizininde (commit'lemeden) bu hatayı yakalayan bir JUnit 5 testi oluştur ve `git bisect start HEAD HEAD~7` + `git bisect run ./mvnw test -Dtest=DiscountCalculatorRegressionTest` çalıştırarak Git'in 4. commit'i kendi kendine bulmasını izle.
3. Son olarak `git reset --hard HEAD~2` yap, ardından `git reflog` kullanarak o iki commit'i tek parça hâlinde geri getir. Bu tatbikatı bir kez yapan mühendis, bir daha asla Git'ten korkmaz.

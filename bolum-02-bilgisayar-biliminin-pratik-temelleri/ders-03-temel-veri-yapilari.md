# Bölüm 2 — Ders 3: Temel Veri Yapıları: Dizi, HashMap, Ağaç ve Graf Ne Zaman Seçilir?

Eski bir mühendislik atasözü der ki: *"Elindeki tek alet `ArrayList` ise, her problem sana `for` döngüsü gibi görünür."*

Geçen yıl incelediğim bir Spring Boot lojistik servisinde ekip, 200.000 kargo gönderisini bir `ArrayList` içinde tutuyor, her istekte "en acil 10 kargo"yu bulmak için tüm listeyi baştan sıralıyor, sonra da hangi depodan hangi depoya aktarma yapılacağını iç içe 4 döngüyle arıyordu. Kod çalışıyordu ama CPU fanları uçak motoru gibi bağırıyordu. Çözüm sihirli bir bulut paketi değil, **doğru veri yapısını seçmekti**. Doğru veri yapısı, karmaşık bir algoritmayı üç satıra indirir; yanlış veri yapısı ise en temiz kodu bile darboğaza sürükler.

## Dört Büyükler: Ne Zaman Hangisi?

Bir probleme başlamadan önce kendine şu soruyu sor: *"Bu veriye en çok nasıl erişeceğim?"* Cevap, seni doğrudan doğru veri yapısına götürür:

| Veri Yapısı | Modern Java Karşılığı | Güçlü Yönü (Karmaşıklık) | Ne Zaman Seçilir? |
| :--- | :--- | :--- | :--- |
| **Dizi / Liste / Kuyruk** | `ArrayList`, `ArrayDeque`, `T[]` | İndeksle erişim `O(1)`, ardışık okuma cache dostu | Sıralı veri, sabit indeks erişimi, Stack/Queue (LIFO/FIFO) |
| **Hash Tablosu** | `HashMap`, `HashSet`, `ConcurrentHashMap` | Anahtarla arama/ekleme/silme ortalama `O(1)` | ID ile anlık erişim, tekillik (dedup), gruplama, önbellek |
| **Ağaç & Heap** | `TreeMap`, `TreeSet`, `PriorityQueue` | Sıralı tutma, aralık sorgusu, öncelik `O(log N)` | Tarih/fiyat aralığı sorguları, "En yüksek/acil K eleman" |
| **Graf** | `Map<Node, List<Node>>` (Komşuluk Listesi) | İlişki ve yol taraması `O(V + E)` | Rota bulma, modül/servis bağımlılığı, sosyal ağ, öneri |

## Dizi ve HashMap: Günlük İşlerin %80'ini Çözen İkili

Gerçek dünya backend geliştirmenin neredeyse %80'inde elin iki yapıya gider: **bitişik diziler** ve **hash tabloları**.

- **`ArrayList` ve `ArrayDeque`:** Ders 1'de gördüğümüz cache yerelliği yüzünden `ArrayList`, modern Java'da neredeyse her senaryoda `LinkedList`'i ezer. Kuyruk (FIFO) veya yığın (LIFO) ihtiyacın olduğunda ise 1990'lardan kalma senkronize `java.util.Stack` veya `LinkedList` yerine **her zaman `ArrayDeque`** kullan; hem daha az bellek harcar hem de cache dostudur.
- **`HashMap` ve `ConcurrentHashMap`:** Ders 2'de `O(N²)` darboğazını `HashSet` ile nasıl `O(N)`'e indirdiğimizi hatırlıyorsun. Bir Spring Boot servisinde birden fazla Virtual Thread veya platform thread'i aynı haritaya erişiyorsa düz `HashMap` veri bozulmasına yol açar; eşzamanlı senaryolarda mutlaka `ConcurrentHashMap` seç.

> **Altın Kural:** `HashMap` anahtarı olarak asla değiştirilebilir (mutable) bir nesne kullanma! Anahtarın içindeki alan sonradan değişirse `hashCode()` da değişir ve değer haritanın içinde "hayalet" gibi kaybolur. Java 21–25'te `record` kullanarak değişmez (immutable) anahtarlar tanımlamak bu bug'ı kökünden bitirir.

## Ağaçlar ve Heap: Sıra ve Öncelik Önemli Olduğunda

`HashMap` harikadır ama tek bir kör noktası vardır: **Sıra bilmez.** Sana "14:00 ile 16:00 arasındaki tüm randevuları getir" veya "sistemdeki en acil 5 destek talebini ver" dendiğinde `HashMap` tüm elemanları taramak zorunda kalır (`O(N)`).

İşte burada ağaç tabanlı yapılar sahneye çıkar:
- **`TreeMap` (Red-Black Tree):** Anahtarları her zaman sıralı tutar. `subMap(baslangic, bitis)` ile tarih, saat veya fiyat aralığı sorgularını `O(log N + K)` maliyetle şimşek gibi yanıtlar. (PostgreSQL'deki B-Tree indeksleri de aynı fikrin disk/sayfa dostu kuzenidir.)
- **`PriorityQueue` (Binary Heap):** Tüm veriyi sıralı tutmakla uğraşmaz; sadece en küçük (veya en öncelikli) elemanı her an tepede (`peek()` -> `O(1)`) hazır bekletir. Yeni eleman eklemek ve tepeden çekmek `O(log N)`'dir.

Bunu bir Spring Boot destek/triyaj servisinde birlikte görelim:

```java
package com.bible.structures;

import java.time.Instant;
import java.util.Comparator;
import java.util.NavigableMap;
import java.util.PriorityQueue;
import java.util.TreeMap;
import org.springframework.stereotype.Service;

@Service
public class SupportTriageService {

    public record Ticket(String id, int severity, Instant createdAt) {}

    // 1) En yüksek öncelikli (küçük severity = daha acil) bileti O(1) görmek için Heap
    private final PriorityQueue<Ticket> urgentQueue =
            new PriorityQueue<>(Comparator.comparingInt(Ticket::severity));

    // 2) Zaman aralığı sorguları için sıralı Red-Black Tree
    private final NavigableMap<Instant, Ticket> timelineIndex = new TreeMap<>();

    public void submit(Ticket ticket) {
        urgentQueue.offer(ticket);                    // O(log N)
        timelineIndex.put(ticket.createdAt(), ticket); // O(log N)
    }

    public Ticket nextMostUrgent() {
        return urgentQueue.poll(); // O(log N) - Tüm listeyi sıralamaya gerek yok!
    }

    public java.util.Collection<Ticket> findBetween(Instant from, Instant to) {
        return timelineIndex.subMap(from, true, to, true).values(); // O(log N + K)
    }
}
```

## Graflar: Gerçek Dünyanın İlişki Haritası

Ağaçlar hiyerarşiktir (bir kök, dallar, döngü yok). Ama gerçek dünya çoğu zaman karmaşık ilişkiler ağıdır: Mikroservislerin birbirine bağımlılığı, Spring Modulith modülleri, harita rotaları, sosyal ağlar veya 2027'de yapay zekâ uygulamalarında `pgvector` ile kullandığımız HNSW vektör indeksleri... Hepsi birer **Graftır**.

Bir mikroservis mimarisindeki bağımlılık grafını (DAG — Yönlü Döngüsüz Graf) şöyle görselleştirebiliriz:

```text
  [api-gateway] ──► [order-service] ──► [payment-service]
                           │
                           ▼
                   [inventory-service] ──► [warehouse-db]
```

Java'da seyrek (sparse) grafları temsil etmenin en temiz yolu **Komşuluk Listesi (Adjacency List)** yani `Map<String, List<String>>` yapısıdır. Örneğin `warehouse-db` çökerse veya bir servis yeni bir bağımlılık eklerse, genişlik öncelikli tarama (**BFS**) ile etkilenen servisleri `O(V + E)` karmaşıklıkla anında bulabiliriz:

```java
package com.bible.structures;

import java.util.*;

public class ServiceDependencyGraph {

    private final Map<String, List<String>> adjacency = new HashMap<>();

    public void addDependency(String service, String dependsOn) {
        adjacency.computeIfAbsent(service, k -> new ArrayList<>()).add(dependsOn);
    }

    // BFS ile bir servisin doğrudan ve dolaylı tüm bağımlılıklarını bulur: O(V + E)
    public Set<String> findAllDependencies(String startService) {
        Set<String> visited = new LinkedHashSet<>();
        Deque<String> queue = new ArrayDeque<>();
        queue.offer(startService);

        while (!queue.isEmpty()) {
            String current = queue.poll();
            for (String dep : adjacency.getOrDefault(current, List.of())) {
                if (visited.add(dep)) {
                    queue.offer(dep);
                }
            }
        }
        return visited;
    }
}
```

> **Mühendis Notu:** Spring Boot projesinde bir graf veya ağaç yazmadan önce şunu kontrol et: "Bu veri bellekte mi yaşayacak, yoksa kalıcı mı olacak?" 500 servislik bir topolojiyi RAM'de `Map<String, List<String>>` ile tutmak harikadır. Ama 50 milyon kullanıcının arkadaşlık grafını JVM heap'ine doldurmaya kalkma; orada iş veritabanının (PostgreSQL recursive CTE veya Neo4j gibi graf veritabanlarının) alanıdır.

## Sık Yapılan Hatalar ve Tuzaklar

1. **Alışkanlıktan `LinkedList` veya eski `Stack` kullanmak:** "Kuyruk lazım, `LinkedList` açayım" devri bitti. `ArrayDeque` neredeyse her durumda hem daha hızlıdır hem daha az bellek tüketir.
2. **Sadece "ilk 5" için tüm listeyi sıralamak:** 1 milyon ürün içinden en ucuz 5 ürünü bulmak için `list.sort()` yapmak `O(N log N)` maliyetlidir. Boyutu 5 ile sınırlı bir `PriorityQueue` ile bunu `O(N log 5)` yani pratikte `O(N)` sürede çözersin.
3. **Graf taramalarında `visited` setini unutmak:** Gerçek hayat graflarında döngü (cycle) her zaman olabilir (`A -> B -> A`). `visited` kontrolü koymazsan BFS/DFS sonsuz döngüye girer ve `StackOverflowError` ya da `OutOfMemoryError` ile patlar.
4. **Eşzamanlı erişimde `TreeMap` veya `PriorityQueue` paylaşmak:** Bu sınıflar thread-safe değildir. Çok iş parçacıklı Spring bean'lerinde `ConcurrentSkipListMap` ve `PriorityBlockingQueue` gibi eşzamanlı karşılıklarını kullan.

## Özet ve Altın Kurallar

- **Erişim desenine göre seç:** İndeks ve ardışık tarama için `ArrayList`/`ArrayDeque`; anahtarla anlık erişim için `HashMap`/`ConcurrentHashMap`; aralık ve sıralama için `TreeMap`; öncelik için `PriorityQueue`; ilişkiler için Graf.
- **Değişmez anahtar kuralı:** Hash ve ağaç tabanlı koleksiyonların anahtarlarını mutlaka `record` gibi immutable tiplerden seç.
- **Eski sınıfları müzeye kaldır:** `Vector`, `Hashtable` ve `Stack` yerine modern Java koleksiyonlarını (`ArrayList`, `ConcurrentHashMap`, `ArrayDeque`) kullan.
- **Her şey belleğe sığmaz:** Veri seti büyüdükçe aynı veri yapılarının veritabanı karşılıklarını (B-Tree indeks, Redis Sorted Set, Graf DB) devreye sok.

## Pratik Görev

Yukarıdaki `ServiceDependencyGraph` sınıfını genişlet ve bir **Döngüsel Bağımlılık Dedektörü** ekle:
1. 6 mikroservisten oluşan bir bağımlılık grafı tanımla (`gateway`, `order`, `payment`, `inventory`, `notification`, `fraud`).
2. `hasCycle()` metodunu yaz (DFS ve 3 renkli durum takibi — `UNVISITED`, `VISITING`, `VISITED` — kullanarak) ve `fraud -> order` gibi bir döngü eklendiğinde `true` döndürdüğünü JUnit 5 testiyle doğrula.
3. Kendine şu soruyu sor: Spring Framework başlangıçta bean'ler arasındaki döngüsel bağımlılıkları (`BeanCurrentlyInCreationException`) tespit ederken sence arkada hangi algoritmayı çalıştırıyor?

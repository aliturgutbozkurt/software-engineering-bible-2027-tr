# Bölüm 17 — Ders 2: Offline-First Mimari, Yerel Depolama ve Senkronizasyon Çakışmaları

İstanbul metrosunda M2 hattında, tünelin tam ortasında telefonunuzda önemli bir görev listesini veya saha denetim formunu doldurduğunuzu hayal edin. "Kaydet" butonuna basıyorsunuz. Ekranda dönen o sonsuz çark... 15 saniye sonra kırmızı bir uyarı: *"Ağ hatası! Lütfen tekrar deneyin."* Ve en kötüsü: O sinirle geri tuşuna bastığınızda 20 dakikadır yazdığınız tüm notlar buharlaşıp uçmuş!

Ofisteki gigabit fiber internette test edilen çoğu mobil uygulama, gerçek dünyanın asansörlerinde, yeraltı otoparklarında ve dalgalı 5G/4G geçişlerinde işte böyle dağılır. **Offline-First (Önce Çevrimdışı)** mimari, internetin "her zaman var olan bir lütuf" değil, **"arada bir uğrayan geçici bir misafir"** olduğu gerçeğini kabul eder. Ders 1'de gördüğümüz gibi, ister Native ister Flutter, React Native ya da KMP seçin; yerel veritabanı ve senkronizasyon motoru uygulamanızın kalp atışıdır.

## Offline-First Akış Mimarisi ve Yerel Depolama (2027)

Klasik "Online-First" uygulamalarda arayüz doğrudan REST/GraphQL API'ye bağlanır; ağ yoksa uygulama felç olur. Offline-First yaklaşımda ise **tek gerçek kaynak (UI açısından) cihazın içindeki yerel veritabanıdır**. Arayüz daima yerel DB'den okur ve yerel DB'ye yazar; ağ senkronizasyonu arka planda, sessizce çalışan bir motorun işidir.

```text
+------------------+       (1) Anında Oku/Yaz        +------------------------+
|   Mobil Arayüz   | <=============================> |  Yerel DB (SQLite)     |
| (SwiftUI/Compose |                                 |  - Domain Tabloları    |
|  Flutter/RN)     |                                 |  - Outbox (Mutation Q) |
+------------------+                                 +-----------+------------+
                                                                 |
                                           (2) Ağ Gelince        | (3) Delta Çek
                                               Batch Gönder      v (Cursor/Sync)
                                                     +-----------+------------+
                                                     |   Spring Boot Sync API |
                                                     | (Idempotency + Version)|
                                                     +-----------+------------+
                                                                 |
                                                                 v
                                                     +------------------------+
                                                     |   PostgreSQL (Sunucu)  |
                                                     +------------------------+
```

2027 itibarıyla mobil yerel depolamada tahtın tartışmasız kralı hâlâ **SQLite** (ve şifreli sürümü **SQLCipher**). Farklı ekosistemlerde üstüne harika katmanlar giydiriliyor:
- **KMP / Android:** SQLDelight veya Room KMP (Ders 1'de bahsettiğimiz paylaşımlı veri katmanının bel kemiği).
- **Flutter:** Drift (tip-güvenli SQLite) veya PowerSync entegrasyonları.
- **React Native:** WatermelonDB, Expo SQLite (JSI tabanlı senkron erişim) veya OP-SQLite.
- **Küçük Anahtar-Değer Verileri:** Ayarlar ve bayraklar için MMKV / DataStore; **token ve gizli anahtarlar** için asla düz SQLite değil, mutlaka iOS Keychain / Android Keystore (Ders 4'te detaylandıracağız).

> **Mühendis Notu:** İstemci tarafında **Outbox (Giden Kutusu)** deseni kullanın. Kullanıcı bir notu güncellediğinde bunu hem yerel `notes` tablosuna yazın hem de aynı SQLite transaction'ı içinde `pending_mutations` tablosuna bir `mutationId` (UUIDv7) ile ekleyin. Böylece uygulama tam o milisaniyede çökse bile değişiklik asla kaybolmaz.

## Senkronizasyon Çakışmaları (Conflict Resolution)

Her şey güzel, ta ki aynı kayıt hem çevrimdışı kalan telefonda hem de web panelinde aynı anda değiştirilene kadar! Telefon tünelden çıkıp internete kavuştuğunda sunucuyla göz göze gelir: *"Ben bu müşteri kaydını saat 14:02'de güncelledim."* Sunucu cevap verir: *"Güzel, ama ofisteki arkadaşın da 14:03'te başka bir alanı değiştirdi. Hangimiz haklıyız?"*

Tek bir sihirli çözüm yoktur; veri tipinize göre strateji seçmelisiniz:

| Strateji | Nasıl Çalışır? | Avantajı | Risk / Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **Last-Write-Wins (LWW)** | En son zaman damgası (tercihen sunucu zamanı veya HLC) kazanır. | Uygulaması çok basit. | Sessiz veri kaybı riski! Ayarlar, profil biyografisi için uygun; finans/tıbbi kayıt için tehlikeli. |
| **Alan Bazlı Birleştirme (Field-Level Merge)** | Sadece değişen sütunlar (patch) karşılaştırılır; farklı alanlar otomatik birleşir. | Çoğu iş çakışmasını sessizce ve kayıpsız çözer. | CRM, hasta/danışan kartları, görev yönetimi için ideal. |
| **CRDT (Conflict-Free Replicated Data Types)** | Matematiksel olarak sıradan bağımsız birleşen veri yapıları (LWW-Element-Set, RGA). | Merkezi hakem olmadan %100 otomatik yakınsama. | Ortak belge düzenleme, sepet/stok sayaçları, not uygulamaları. |
| **İyimser Kilitleme + Kullanıcıya Sor** | Sürüm uyuşmazsa sunucu `409 Conflict` döner, istemci iki sürümü yan yana gösterir. | Sıfır veri kaybı, tam şeffaflık. | Hukuki metinler, klinik seans notları, kritik finansal onaylar. |

> **Altın Kural:** Cihaz saatine (wall-clock time) asla güvenmeyin! Kullanıcının telefon saati 5 dakika ileride veya 2 yıl geride olabilir. Sıralama için **monotonik sunucu versiyon numaraları (`version`)** veya **Hybrid Logical Clocks (HLC)** kullanın.

## Spring Boot ile Dayanıklı Senkronizasyon Motoru

Offline-First bir mobil uygulamanın backend'i sıradan bir CRUD API olamaz; **idempotent (tekrarlanabilir)**, **toplu işlem (batch) destekli** ve **versiyon farkında** olmalıdır. Çünkü mobil istemci tam yanıtı alırken tünelin diğer ucuna girebilir ve aynı isteği 30 saniye sonra tekrar gönderebilir.

Gelin **Java 25 (Records, Sealed Interfaces, Pattern Matching)** ve **Spring Boot 3.4+/4.0** ile üretim kalitesinde, iyimser kilitlemeli (`version`) ve idempotent bir senkronizasyon servisi yazalım:

```sql
-- PostgreSQL tarafında versiyon ve idempotency takibi
CREATE TABLE clinical_notes (
    id          UUID PRIMARY KEY,
    content     TEXT NOT NULL,
    tags        TEXT[] NOT NULL DEFAULT '{}',
    version     BIGINT NOT NULL DEFAULT 0,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE processed_mutations (
    mutation_id UUID PRIMARY KEY,
    note_id     UUID NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Şimdi istemciden gelen `SyncMutation` paketini işleyen Java 25 domain modellerini ve Spring Boot servisini görelim:

```java
package com.bible.mobile.sync;

import java.util.List;
import java.util.UUID;

public record NoteMutation(
        UUID mutationId,      // İstemcide üretilen UUIDv7 (Idempotency anahtarı)
        UUID noteId,
        long baseVersion,     // İstemcinin düzenlemeye başladığı sürüm
        String newContent,
        List<String> newTags
) {}

public sealed interface MutationOutcome permits
        MutationOutcome.Applied,
        MutationOutcome.AlreadyProcessed,
        MutationOutcome.Conflict {

    UUID mutationId();

    record Applied(UUID mutationId, long newVersion) implements MutationOutcome {}
    record AlreadyProcessed(UUID mutationId, long currentVersion) implements MutationOutcome {}
    record Conflict(
            UUID mutationId,
            long serverVersion,
            String serverContent,
            List<String> serverTags
    ) implements MutationOutcome {}
}
```

Ve bu mutasyonları tek bir batch çağrısında işleyen Spring Boot servisi ve controller'ı:

```java
package com.bible.mobile.sync;

import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@Service
public class NoteSyncService {

    private final ClinicalNoteRepository noteRepository;
    private final ProcessedMutationRepository mutationRepository;

    public NoteSyncService(ClinicalNoteRepository noteRepository,
                           ProcessedMutationRepository mutationRepository) {
        this.noteRepository = noteRepository;
        this.mutationRepository = mutationRepository;
    }

    @Transactional
    public MutationOutcome applySingle(NoteMutation mutation) {
        // 1. Idempotency kontrolü: Ağ kopup aynı mutasyon tekrar geldiyse çift işlem yapma!
        if (mutationRepository.existsById(mutation.mutationId())) {
            long currentVer = noteRepository.findVersionById(mutation.noteId()).orElse(0L);
            return new MutationOutcome.AlreadyProcessed(mutation.mutationId(), currentVer);
        }

        ClinicalNoteEntity entity = noteRepository.findById(mutation.noteId())
                .orElseThrow(() -> new IllegalArgumentException("Kayıt bulunamadı: " + mutation.noteId()));

        // 2. Versiyon (Optimistic Lock) kontrolü
        if (entity.getVersion() != mutation.baseVersion()) {
            return new MutationOutcome.Conflict(
                    mutation.mutationId(),
                    entity.getVersion(),
                    entity.getContent(),
                    entity.getTags()
            );
        }

        try {
            entity.setContent(mutation.newContent());
            entity.setTags(mutation.newTags());
            ClinicalNoteEntity saved = noteRepository.saveAndFlush(entity); // @Version otomatik artar
            mutationRepository.record(mutation.mutationId(), mutation.noteId());
            return new MutationOutcome.Applied(mutation.mutationId(), saved.getVersion());
        } catch (OptimisticLockingFailureException ex) {
            ClinicalNoteEntity latest = noteRepository.findById(mutation.noteId()).orElseThrow();
            return new MutationOutcome.Conflict(
                    mutation.mutationId(),
                    latest.getVersion(),
                    latest.getContent(),
                    latest.getTags()
            );
        }
    }
}

@RestController
@RequestMapping("/api/v1/sync")
public class NoteSyncController {

    private final NoteSyncService syncService;

    public NoteSyncController(NoteSyncService syncService) {
        this.syncService = syncService;
    }

    @PostMapping("/notes/batch")
    public List<MutationOutcome> pushBatch(@RequestBody List<NoteMutation> mutations) {
        // Her mutasyon bağımsız sonuç üretir; biri çakıştı diye tüm kuyruğu bozma!
        return mutations.stream()
                .map(syncService::applySingle)
                .toList();
    }
}
```

Buradaki mimari zarafete dikkat edin: İstemci 12 offline değişikliği tek bir HTTP/3 isteğiyle gönderdiğinde, 11'i `Applied` olarak işlenirken yalnızca çakışan 1 kayıt `Conflict` olarak geri döner. Mobil uygulama o 1 kaydı kullanıcıya "Sunucudaki sürüm vs. Senin sürümün" ekranında gösterir; geri kalan 11 kayıt çoktan güvenle senkronize olmuştur.

## Gerçek Hayatta Ne Zaman Patlar?

- **Zehirli Kuyruk (Poison Pill Mutation):** Senkronizasyon kuyruğunun en başındaki 1. mutasyon bir doğrulama hatasıyla (`400 Bad Request`) reddedilir ve istemci bunu sonsuza dek yeniden denerse, arkasındaki 50 geçerli mutasyon sonsuza dek kilitlenir. Kalıcı hataları (4xx) ölü-mektup (dead-letter) durumuna alıp kullanıcıya bildirin; yalnızca geçici hatalarda (5xx, timeout) üstel geri çekilme (exponential backoff) uygulayın.
- **Unutulan "Tombstone" (Mezar Taşı) Kayıtları:** Bir kaydı sunucudan `DELETE FROM ...` ile fiziksel olarak silerseniz, 3 gün çevrimdışı kalan telefon o kaydın silindiğini asla öğrenemez; hayalet kayıtlar (zombie records) geri dirilir. Senkronize edilen tablolarda mutlaka `deleted_at` (soft delete / tombstone) sütunu kullanın ve temizliği belirli bir saklama penceresinden (ör. 30 gün) sonra yapın.
- **Tüm Veritabanını Baştan Çekmek:** Her uygulama açılışında `GET /api/notes` ile 10.000 kaydı indirmek hem pili hem de backend'i eritir. Daima **cursor/checkpoint tabanlı delta senkronizasyonu** (`GET /api/v1/sync/notes?sinceCursor=10492&limit=200`) kullanın.

## Özet ve Altın Kurallar

- **Yerel DB bir önbellek değil, birincil veri kaynağıdır:** UI her zaman yerel SQLite veritabanından beslenir; ağ senkronizasyonu arka planda akar.
- **Her yazma işlemi idempotent olmalıdır:** İstemci tarafında üretilen `UUIDv7` tabanlı `mutationId` ile tekrarlanan ağ isteklerinden sıfır hasarla çıkın.
- **Kısmi başarıyı (Partial Success) destekleyin:** Batch senkronizasyonda tek bir çakışma tüm kuyruğu düşürmemeli; her mutasyon kendi `Applied`, `AlreadyProcessed` veya `Conflict` sonucunu dönmelidir.
- **Silme işlemlerinde Tombstone kullanın:** Fiziksel silme yerine `deleted_at` damgasıyla tüm çevrimdışı cihazların silme olayını güvenle yakalamasını sağlayın.

## Pratik Görev

Yukarıdaki `NoteSyncController` örneğini **Delta Pull (Sunucudan Çekme)** yeteneğiyle tamamlayın:

1. `GET /api/v1/sync/notes?sinceVersion={cursor}&limit=100` uç noktasını Spring Boot ile yazın. Yanıt olarak `{ items: [...], nextCursor: ..., hasMore: boolean }` formatında bir Java `record` dönün (sayfalamalı ve `deleted_at` alanını içeren).
2. **Testcontainers (PostgreSQL)** kullanarak bir entegrasyon testi yazın: Aynı `noteId` için iki eşzamanlı mutasyon gönderin (`Virtual Threads` / `ExecutorService` ile); birinin `Applied`, diğerinin `Conflict` döndüğünü ve aynı `mutationId` tekrar gönderildiğinde `AlreadyProcessed` sonucunun üretildiğini doğrulayın.

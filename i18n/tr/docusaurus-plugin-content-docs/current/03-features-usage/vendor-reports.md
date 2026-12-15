---
id: vendor-reports
title: Bayi Raporları & İtirazlar
sidebar_label: Bayi Raporları
sidebar_position: 12
slug: /features-usage/vendor-reports
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info React SPA (v4.40.0'dan beri)
Bayi Raporları yönetici sayfası v4.40.0 sürümünde (Faz 6) bir **React SPA**'ya taşındı. Veri `/wp-json/mhm-rentiva/v1/vendor-reports/*` REST uç noktaları üzerinden çekilir. Bileşenler: `VendorReportsPage`, `FilterBar`, `ReportTable`, `DetailView`, `ActionForm`, `StatusBadge`. Flash mesajları `window.mhmRentivaVendorReports.flash` desenini kullanır (PHP `enqueue_assets()`, `history.replaceState` parametreleri silmeden önce `$_GET['updated']`/`$_GET['error']` okur).
:::

Bayi Rapor sistemi bayilere platform yöneticisine sorun iletmeleri ve otomatik aksiyonlara (örn. çekme cezaları) itiraz etmeleri için yapılandırılmış bir kanal sunar. Tek custom table, tek paylaşılan modal, tek admin sayfası — beş farklı bağlam tetikliyor. **Pro lisans gerektirir.**

[v4.35.0](/blog/rentiva-v4.35.0-release) ile tanıtıldı.

---

## Bayi raporu nedir?

Bayi raporu, bayiden size, yöneticiye giden yapılandırılmış bir mesajdır. Müşteriye dönük bir mesaj **değildir** ve herkese açık bir yorum **değildir**. Sistem beş bağlamı destekler:

| Bağlam | Ne için | Bayi nereden başlatır (bayi paneli) |
| :--- | :--- | :--- |
| `booking` | Müşteri sorunları (gelmeme, hasar, anlaşmazlık) ya da bayinin karşılayamadığı rezervasyon | Rezervasyon satırındaki ve rezervasyonun **Ayrıntılar** sayfasındaki **Sorun bildir** |
| `mhmrentiva_vehicle` | Panelden düzenlenemeyen ilan değişikliği (kategori, fiyat, fotoğraf) ya da duraklatılmış ilanla ilgili sorun | İlan satırındaki **Sorun bildir** ve **Güven puanı** geçmişindeki duraklatma satırı |
| `vehicle_action` | Geri çekerken ya da duraklatırken verilen gerekçe: cezayı askıya alır | Bayi **Geri çek** ya da **Duraklat**'a tıklayınca açılan pencere |
| `penalty` | Kesilmiş bir cezaya itiraz | **Güven puanı** geçmişindeki **Cezaya itiraz et** |
| `general` | Size serbest mesaj | **Güven puanı** ve **Profilim** sayfalarındaki **Yöneticiye yaz** |

Beşi de aynı veri yapısını (`wp_mhmrentiva_vendor_reports` içinde tek satır) ve aynı yönetici ekranını kullanır. Bayi yalnızca kendi ilanını, kendi aracındaki bir rezervasyonu ya da kendisine yazılmış bir cezayı raporlayabilir.

---

## Bayi akışı — rapor gönderme

### Bir rezervasyondan
1. Bayi, bayi panelinde **Rezervasyonlar** sekmesini açar.
2. Her satırda **Sorun bildir** vardır (rezervasyonun **Ayrıntılar** sayfasında da).
3. Başlık ve açıklama (en az 20 karakter) içeren bir pencere açılır.
4. Gönderince rapor `open` olarak kaydedilir ve size e-posta gider.

### Bir ilanı geri çekme ya da duraklatma
Varsayılan olarak ilanı geri çekmek güven puanına mal olur ve deftere bir ceza yazar: bayinin aylık ortalama gelirinin son 12 aydaki geri çekme sayısıyla artan bir payı (varsayılan %10, %25 ve %50; **Ayarlar > Bayi Pazar Yeri > Geri Çekilme Cezası Ayarları** altında). Bayi nedenini açıklayabilir:

1. **İlanlarım** sayfasında bayi **Geri çek**'e (ya da **Duraklat**'a) tıklar.
2. Pencere bedeli gösterir: şimdiye kadarki geri çekmeler, para cezası, güven puanının önceki ve sonraki değeri ve yeniden listelemeden önceki bekleme süresi.
3. Sebep isteğe bağlıdır. **Boş:** bayi cezayı kabul eder. **En az 20 karakter:** itiraz sayılır, `vehicle_action` raporu olarak kaydedilir ve ceza kararınıza kadar askıda kalır.
4. İlan her iki durumda da hemen geri çekilir (ya da duraklatılır).
5. İtiraz açıkken ya da incelemedeyken ceza askıdadır. Reddederseniz ceza kesilir; kabul ederseniz ceza geri alınır ve geri çekme sayılmaz.

İtiraz açıkken yeniden geri çeken bayi yeni sebebi aynı rapora ekler; tutarlar toplanır ve kararınız hepsini kapsar. Karar bir kez verilir: kapanmış rapor yeniden açılamaz. Bayinin geri çekemediği ilanda itiraz açılmaz. **Duraklat** güven puanına mal olur ama para cezası getirmez; itiraz edilecek bir ceza yoktur.

### Kesilmiş bir cezaya itiraz
**Güven puanı > Puan ve ceza geçmişi** içinde kesilmiş cezanın yanında **Cezaya itiraz et** vardır. Bayi gerekçeyi yazar ve rapor `penalty` olarak kaydedilir. Satır sonra itirazın durumunu gösterir (**Açık**, **İncelemede**, **Çözüldü**, **Reddedildi**). Kabul edilen itiraz cezayı geri verir ve geçmişte *İtiraz kabul edildi* görünür.

### Yöneticiye yazma
**Yöneticiye yaz** (**Güven puanı** ve **Profilim** sayfalarında) `general` bağlamıyla bir pencere açar: öneriler, hesap soruları ya da diğer dört bağlama uymayan her şey için serbest mesaj. Site ile yazışmak için bayi **Mesajlar > Site yönetimine yaz**'ı da kullanabilir.

---

## Admin akışı — raporu çözümleme

### Liste sayfası

**MHM Rentiva > Bayi Raporları** durum (varsayılan: `open`) ve bağlam ile filtrelenmiş sayfalı liste açar. Sütunlar:

- Rapor ID
- Bayi adı + ID
- Bağlam etiketi (Rezervasyon / Araç / Araç işlemi / Ceza itirazı / Genel)
- Başlık (detay linki)
- Durum etiketi
- Oluşturma tarihi
- Aksiyon butonu (Detay aç)

### Detay sayfası

Bir rapora tıklamak detay görünümünü açar:

- Rapor başlığı (heading)
- Durum, bayi, bağlam (geçerliyse context_id linki)
- Gönderilme zaman damgası
- Stillendirilmiş blokta tam açıklama
- Mevcut yönetici notu (varsa)
- Aksiyon formu (sadece terminal olmayan raporlar için):
  - İsteğe bağlı yönetici notu textarea'sı
  - Üç gönder butonu: **Çözüldü Olarak İşaretle**, **Reddet**, **İncelemeye Al**

### Çözümleme yan etkileri

| Bağlam | "Çözüldü Olarak İşaretle" | "Reddet" |
| :--- | :--- | :--- |
| `booking` | Durum güncelleme + bayiye e-posta | Aynı |
| `mhmrentiva_vehicle` | Aynı | Aynı |
| `vehicle_action` | Geri çekme sayılmaz ve askıdaki ceza geri alınır | Askıdaki ceza kesilir: puan düşer ve ledger borcu yazılır |
| `penalty` | Ceza geri alınır (telafi eden bir ledger kaydı) ve geçmişte *İtiraz kabul edildi* görünür | Ceza kalır; itiraz kapanır |
| `general` | Durum güncelleme + e-posta | Aynı |

İki çözümleme de bayiye e-posta gönderir (`vendor_report_resolved` template'i) yönetici notu ve yeni durumla birlikte.

### İncelemeye Al

`status=in_review` olarak işaretler. Ceza askıya alma aktif kalır (in_review filter callback için "open" sayılır). Bayiye e-posta yok — bu sıralama için iç bayrak.

---

## Ceza filtresi — `mhmrentiva_before_apply_penalty`

İki filter hook noktası puan düşüşünü ve ledger girişini sarmalıyor. Eklentiler veya temalar bu filtreyi hook'layarak bayi raporlarının ötesinde ek askıya alma sebepleri tanıtabilir:

```php
/**
 * @param bool   $apply      Cezanın uygulanıp uygulanmayacağı. Varsayılan true.
 * @param int    $vehicle_id Araç post ID.
 * @param int    $vendor_id  Bayi user ID.
 * @param string $reason     Ceza sebebi ('withdrawal').
 * @param float  $penalty    Hesaplanmış ceza miktarı.
 */
add_filter('mhmrentiva_before_apply_penalty', function ($apply, $vehicle_id, $vendor_id, $reason, $penalty) {
    if ($reason === 'withdrawal' && my_holiday_freeze_active()) {
        return false; // platform-wide freeze sırasında cezaları askıya al
    }
    return $apply;
}, 20, 5);
```

Eklentinin kendi `PenaltySuspensionHook`'u priority 10'da kayıtlı. `false` döndüren herhangi bir filter callback'i o hook çağrısı için cezayı bloklar; açık vendor_action raporu birden fazla olası sebebten sadece biri.

---

## Veritabanı

Yeni custom table `{prefix}mhmrentiva_vendor_reports`:

| Sütun | Tip | Notlar |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED AUTO_INCREMENT | Primary key |
| `vendor_id` | BIGINT UNSIGNED | İndeksli |
| `context_type` | VARCHAR(20) | `booking` / `mhmrentiva_vehicle` / `vehicle_action` / `penalty` / `general` |
| `context_id` | VARCHAR(64) | Integer ID, ledger UUID, veya NULL |
| `title` | VARCHAR(255) | |
| `description` | LONGTEXT | Servis katmanında min 20 karakter zorlanır |
| `status` | VARCHAR(20) | `open` / `in_review` / `resolved` / `rejected` |
| `admin_note` | LONGTEXT | İlk admin aksiyonuna kadar NULL |
| `admin_user_id` | BIGINT UNSIGNED | İlk admin aksiyonuna kadar NULL |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |
| `resolved_at` | DATETIME | Status terminal'e (resolved/rejected) geçtiğinde set edilir |

İndeksler: `vendor_id`, `context_type`, `context_id`, `status`, composite `(vendor_id, status)`, composite `(context_type, context_id, status)` (açık-rapor lookup hot path'i), `created_at`.

Migration sınıfı: `src/Core/Database/Migrations/VendorReportsMigration.php`. `DatabaseMigrator::run_migrations()` içine kayıtlı. `DatabaseMigrator::CURRENT_VERSION` 3.5.0 → 3.6.0 bump (mevcut kurulumlarda migration tetiklenmesi için).

---

## Lite ve Pro

Tüm bayi rapor sistemi `Mode::canUseVendorMarketplace()` ile gate'li. Lite planlarında:

- Admin "Bayi Raporları" alt menüsü kayıtlı değil.
- AJAX handler 403 döndürüyor.
- Paylaşılan modal enqueue edilmiyor.
- Ceza filtresi callback'i hâlâ kayıtlı ama her zaman `apply`'ı değiştirmeden döndürüyor (açık rapor olamaz çünkü bayi dosyalayamaz).

Etkili olarak, Lite bayiler araçları eski yöntemle çekiyorlar — direkt ceza, sebep yakalama yok, itiraz yolu yok. Pro yükseltmesi tam sistemi açar.

Bunu yerelde denemek için yerel siteye gerçek bir lisans etkinleştirin — 5.0.0'dan itibaren Pro'yu doğrulanmış lisans token'ı olmadan açan bir sabit veya ayar yoktur.

---

## Geliştirici uzantı noktaları

| Hook / Sınıf | Amaç |
| :--- | :--- |
| `mhmrentiva_before_apply_penalty` | Filter — puan düşüşünü ve ledger girişini gate'ler. 5 argümanlı imza. |
| `mhmrentiva_vendor_report_created` | Action — bir rapor kaydedildikten sonra ateşlenir. E-posta alt sistemi dinler. 3 arg. |
| `mhmrentiva_vendor_report_resolved` | Action — durum terminal'e değiştikten sonra ateşlenir. 3 arg (report_id, vendor_id, new_status). |
| `VendorReportRepository` | Public API: `create()`, `find()`, `update_status()`, `find_by_vendor()`, `has_open_report_for()`, `reset_has_open_cache()` |
| `VendorReportService` | Public API: `create_report()`, `resolve_report()`, `reject_report()` |

---

## React Bileşenleri (v4.40.0+)

| Bileşen | Amaç |
| :--- | :--- |
| `VendorReportsPage` | Kök — liste görünümü + detay görünümü orkestrasyonu |
| `FilterBar` | Durum ve bağlam filtre kontrolleri |
| `ReportTable` | Sayfalandırılmış, filtrelenebilir rapor listesi |
| `DetailView` | Bayi bilgisi ve açıklamayla tam rapor detayı |
| `ActionForm` | Yönetici notuyla Çöz / Reddet / İncelemeye Al formu |
| `StatusBadge` | Renk kodlu durum etiketi (open / in_review / resolved / rejected) |

**REST Uç Noktaları:**
- `GET /wp-json/mhm-rentiva/v1/vendor-reports` — sayfalandırılmış liste, duruma ve bağlama göre filtrelenebilir
- `GET /wp-json/mhm-rentiva/v1/vendor-reports/{id}` — tekil rapor detayı

Tüm uç noktalar `manage_options` yetkisi gerektirir.

---

### Değişiklik Günlüğü

| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Addan önceki sayılar (gün, rezervasyon, araç) ve en az uzunluk iletisi paketteki her dilde tekil/çoğul biçim kullanır. |
| 01.12.2026 | Pro 6.7.0 | Bayi tarafı yeniden kurulan bayi paneline göre yeniden yazıldı: her raporun nereden başladığı, geri çekme ve duraklatma penceresi, itirazlar, kabul ve ret kararları. |
| 06.05.2026 | 4.40.0 | Tam React SPA geçişi. VendorReportsPage, FilterBar, ReportTable, DetailView, ActionForm, StatusBadge. `window.mhmRentivaVendorReports.flash` üzerinden flash flag deseni. |
| 23.04.2026 | 4.27.2 | Dokümantasyon mevcut eklenti sürümüyle senkronize edildi. |
| 05.04.2026 | 4.35.0 | İlk sürüm — bayi rapor sistemi tanıtıldı. 5 bağlam (booking, vehicle, vehicle_action, penalty, general), ceza askıya alma filtresi, özel DB tablosu. |

---

## Ayrıca bakın

- [v4.35.0 sürüm notları](/blog/rentiva-v4.35.0-release) — özellik tanıtımı
- [Vehicle Lifecycle](./vehicle-lifecycle) — `vehicle_action` bağlamının entegre olduğu pause/withdraw/expire akışı
- [Bayi Başvuru](./shortcodes/vendor-apply) — bayilerin pazaryerine ilk olarak nasıl katıldığı

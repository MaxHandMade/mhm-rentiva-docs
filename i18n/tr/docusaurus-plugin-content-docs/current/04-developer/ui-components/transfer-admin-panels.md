---
id: transfer-admin-panels
title: Transfer Admin Panelleri (UI & Dashboards)
sidebar_label: Transfer Admin Panelleri
sidebar_position: 7
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
Bu sayfa, MHM Rentiva'nın araç transferi (Havalimanı VIP, Şehirlerarası vb.) operasyonlarını yöneten admin arayüzlerinin teknik mimarisini ve veri giriş kurallarını açıklar.
:::

# 🛣️ Transfer Admin Panelleri

Transfer modülü, standart araç kiralamadan farklı olarak konum bazlı bir ağ yapısı üzerinde çalışır. `TransferAdmin` sınıfı, bu ağın yönetildiği tek ekranı denetler: **MHM Rentiva > Konumlar**, bir **Konumlar** ve bir **Güzergâhlar** sekmesiyle. Site sahibinin bakışı için [Konum Yönetimi](../../03-features-usage/locations.md) ve [Transfer Güzergâhları](../../03-features-usage/transfer-routes.md) sayfalarına bakın.

---

## 🏗️ Mimari bileşenler

- **Sayfa:** `TransferAdmin::PAGE` (`mhm-rentiva-transfer-locations`). PHP sayfası yalnızca başlığı, bildirim işaretçisini ve bir React kökünü basar. Ekran, `transfer-places` React girişidir (`src-react/admin/transfer-places`).
- **Sekmeler:** Sekme (`tab=routes`) ve güzergâhların konum süzgeci (`location=<id>`) URL'de durur; böylece yenileme, yer imi ve Geri/İleri kaldığı yere döner. Adresi `TransferAdmin::screen_url( $tab )` üretir.
- **Veri:** Ekran, `Places\PlacesRestController` REST denetleyicisi üzerinden okur ve yazar, bkz. [Locations REST](../../08-api/v1/locations-rest.md). Aynı kurallar ve depolama hem REST rotalarının hem eski form işleyicilerinin arkasındadır: `Places\PlaceRules` (girdi kuralları), `Places\PlaceStore` (kaydet ve sil), `Places\PlaceUsage` (bir kaydı neyin kullandığı), `Places\PlaceView` (ekranın okuduğu).
- **Eski adres:** `mhm-rentiva-transfer-routes` sayfası artık menüde yoktur. Kayıtlı kalır ve `TransferAdmin::redirect_old_routes_page()` onu Güzergâhlar sekmesine yönlendirir. Yalnızca sekme taşınır; eski bir `action=edit&id=` bağlantısı sade sekmeyi açar.

---

## 📊 Kartlar

Her sekme, listesinin üstünde üç kart gösterir.

- **Konumlar sekmesi:** konum sayısı (kiralamaya ve transfere açık olanların sayısıyla), güzergâh sayısı ve son transfer rezervasyonu.
- **Güzergâhlar sekmesi:** güzergâh sayısı (vitrindekilerin sayısıyla), araçları olan güzergâhlar (araç sayısıyla) ve km başı fiyatlı güzergâhlar (sabit fiyatlı sayısıyla).

---

## Konum türleri

`TransferAdmin::get_location_types()` yerleşik türleri ve **Transfer Ayarları**'ndaki özel türleri döndürür ve `mhmrentiva_location_types` süzgecinden geçirir:
- **airport**, **hotel**, **port**, **station**, **city_center**, **hospital**.

### Konum formu alanları

| Alan | Tür | Açıklama |
|---|---|---|
| `name` | VARCHAR(255) | Konum adı |
| `city` | VARCHAR(100) | Şehir listesinden seçilen şehir; bayiler yalnızca kendi şehirlerindeki konumları görür |
| `type` | VARCHAR(50) | Yukarıdaki tür anahtarlarından biri |
| `priority` | INT | Listelerdeki sıra, küçük önce |
| `allow_rental` | TINYINT | Araç kiralama aramalarına açık |
| `allow_transfer` | TINYINT | Transfer aramalarına açık |

---

## Güzergâh formu ve fiyat alanları

| Alan | Tür | Açıklama |
|---|---|---|
| `origin_id` | BIGINT | Kalkış konumu (transfere açık olmalı) |
| `destination_id` | BIGINT | Varış konumu (transfere açık olmalı) |
| `distance_km` | FLOAT | Mesafe (km), sıfırdan büyük |
| `duration_min` | INT | Tahmini süre (dk), sıfırdan büyük |
| `pricing_method` | ENUM | `fixed` ya da `calculated` (km başı) |
| `base_price` | DECIMAL(10,2) | Fiyat ya da km başı fiyat. Zorunlu: boş değer reddedilir |
| `min_price` | DECIMAL(10,2) | En düşük bayi fiyatı (km başı güzergâhta toplamda en düşük fiyat) |
| `max_price` | DECIMAL(10,2) | En yüksek bayi fiyatı, 0 yok demektir |
| `is_featured` | TINYINT | Popüler güzergâhlar bölümünde ilk sırada gösterilir |

Bayi pazaryerinde bayiler kendi fiyatlarını `min_price`/`max_price` aralığında belirler.

### `PlaceRules` kuralları

- Kalkış ve varış farklı olmalıdır; aynı kalkış ve varış için ikinci güzergâh reddedilir (ters yön ayrı bir güzergâhtır).
- `max_price`, `min_price`'tan ve sabit güzergâhta `base_price`'tan düşük olamaz.
- Yeni bir güzergâh `with_reverse` taşıyabilir: ters yön aynı mesafe, süre ve fiyatlarla oluşturulur. İkisi de önce doğrulanır; biri reddedilecekse hiçbiri yazılmaz.

### Silme koruması

`PlaceStore::delete_location()` ve `delete_route()`, kayıt kullanımdayken 409 `in_use` hatasıyla reddeder. Bir konumu şunlar kullanır: bir güzergâh ucu, bir aracın kiralama konumu (`_mhmrentiva_location_id`), bir aracın transfer konumları (`_mhmrentiva_transfer_locations`), bir bayi konumu (`_mhmrentiva_vendor_location_id`), her yaştaki bir transfer rezervasyonu (`_mhmrentiva_transfer_origin_id` / `_destination_id`) ya da `mhmrentiva_default_rental_location` ayarı. Bir güzergâhı, onu listeleyen (`_mhmrentiva_transfer_routes`) ya da fiyatlayan (`_mhmrentiva_transfer_route_prices`) her araç kullanır. Ekran, **Sil** düğmesini aynı sayılardan devre dışı bırakır.

---

## Bayi araç meta kutusu (`VehicleTransferMetaBox.php`)

Admin panelinde bir bayinin aracı düzenlenirken `VehicleTransferMetaBox`, bayinin şehir bilgisini gösterir. Bu sayede yönetici, bayinin hangi şehrin güzergâhlarına erişebildiğini görebilir.

---

## Veri kaydetme ve güvenlik

Ekranın REST rotaları `manage_options` yetkisi ve bir REST nonce'ı gerektirir. Eski `admin_post` işleyicileri, yer imli ve dış formlar için bir sürüm daha kayıtlı kalır; yetki ve nonce denetimlerini korur ve aynı `PlaceStore`'u çağırır:

```php
add_action('admin_post_mhmrentiva_save_route', array(self::class, 'handle_save_route'));
add_action('admin_post_mhmrentiva_delete_route', array(self::class, 'handle_delete_route'));
```

Bir konumu kaydetmek ya da silmek `LocationProvider` önbelleğini, bir güzergâh değişikliği `TransferRouteProvider` önbelleğini temizler.

---

## 📦 Veritabanı geriye dönük uyumluluğu (DB Fallback)

Transfer tabloları modern `rentiva_` öneki ile çalışır. `PlaceTables`, eski sitelerden kalan `mhm_rentiva_transfer_*` tablolarını da bulur; ikisi de varsa güncel adı kullanır.

## Bölüm özeti
- Transfer yönetimi, bir **Konumlar** ve bir **Güzergâhlar** sekmesi olan tek bir React ekranıdır.
- Ekran `Places\PlacesRestController` ile konuşur; kurallar `PlaceRules` ve `PlaceStore` içindedir.
- Kullanımdaki kayıt, ekranda da sunucuda da silinemez.
- **min_price/max_price** alanları bayi fiyat aralığını belirler.
- `VehicleTransferMetaBox`, bayi aracı düzenlenirken şehir bilgisini gösterir.

## Değişiklik günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Konumlar ve Transfer Güzergâhları, REST rotaları üzerinde iki sekmeli tek bir React ekranı oldu; silme koruması ve güzergâh kuralları eklendi; eski Transfer Güzergâhları sayfası Güzergâhlar sekmesine yönleniyor. |
| 27.03.2026 | 4.23.0 | Konum formuna şehir alanı, güzergâh formuna max_price alanı, VehicleTransferMetaBox bayi şehir bilgisi eklendi. |
| 19.03.2026 | 4.21.2 | Sayfa, TransferAdmin istatistik kartlarını ve modern konum yapısını yansıtacak şekilde güncellendi. |

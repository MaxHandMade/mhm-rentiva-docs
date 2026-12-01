---
id: locations-rest
title: Konum Servisleri (Locations REST)
sidebar_label: Locations REST
sidebar_position: 60
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, sistemde tanımlı kiralama ve transfer konumlarını (havaalanları, oteller, şehir merkezleri vb.) listeleyen uç noktayı ve Konumlar ekranının konum ve güzergâhları yönetmek için kullandığı yönetici uç noktalarını anlatır.
:::

:::note Pro
Her iki uç nokta grubu da MHM Rentiva Pro'ya aittir. Liste uç noktası için etkin bir Pro lisansı gerekir.
:::

# 📍 Konum Servisleri Endpointi

Konum verileri, hem "Rent-a-Car" (Kiralama) hem de "Transfer" modülleri için merkezi bir kaynaktan beslenir. `LocationProvider` sınıfı, bu endpoint üzerinden gelen verileri işleyerek UI bileşenlerini doldurur.

---

## 📍 Endpoint bilgileri
- **URL:** `/wp-json/mhm-rentiva/v1/locations`
- **Metot:** `GET`
- **İzin:** Geçerli bir REST nonce'ı (`X-WP-Nonce` başlığı; eklentinin kendi sayfaları gönderir) ya da oturum açmış bir yönetici (`manage_options`). İstekler IP adresi başına hız sınırına tabidir.

---

## 🔍 1. Sorgu parametreleri

| Parametre | Tür | Değerler | Açıklama |
|---|---|---|---|
| `service_type` | `string` | `rental`, `transfer`, `both` | Hangi konumların döneceği: kiralamaya açık olanlar, transfere açık olanlar ya da tüm etkin konumlar (varsayılan: `both`). |

Yalnızca etkin konumlar döner; sıra numarasına, sonra ada göre sıralanır.

---

## 📤 2. Yanıt yapısı örneği

Yanıt düz bir JSON dizisidir:

```json
[
  {
    "id": "101",
    "name": "İstanbul Havalimanı (IST)",
    "type": "airport",
    "city": "İstanbul",
    "allow_rental": "1",
    "allow_transfer": "1"
  },
  {
    "id": "102",
    "name": "Taksim Ofis",
    "type": "city_center",
    "city": "İstanbul",
    "allow_rental": "1",
    "allow_transfer": "0"
  }
]
```

Değerler doğrudan veritabanından geldiği için sayılar metin olarak gelir. `type`, tür anahtarıdır (`airport`, `hotel`, `port`, `station`, `city_center`, `hospital` ya da özel bir anahtar).

---

## ⚡ 3. Performans ve önbellek

Konum listesi verisi seyrek değiştiği için `LocationProvider` listeyi `service_type` başına bir saat boyunca önbellekler. Konumlar ekranında bir konumu kaydetmek ya da silmek önbelleği temizler.

---

## 🛠️ 4. Yönetici uç noktaları (Konumlar ekranı)

Konumlar ekranı bu rotalar üzerinden okur ve yazar. Hepsi `manage_options` yetkisi ve bir REST nonce'ı gerektirir. Bir sürüm daha kalacak eski form işleyicilerinin yerini alırlar.

| Metot ve yol | Amaç |
|---|---|
| `GET /mhm-rentiva/v1/admin/places/locations` | Tüm konumlar, onları kullananlar, kart sayıları, tür listesi ve şehir listesi. |
| `POST /mhm-rentiva/v1/admin/places/locations` | Konum ekler (201). |
| `POST /mhm-rentiva/v1/admin/places/locations/{id}` | Konumu günceller. |
| `DELETE /mhm-rentiva/v1/admin/places/locations/{id}` | Konumu siler (204). |
| `GET /mhm-rentiva/v1/admin/places/routes` | Tüm güzergâhlar, araçları ve kart sayıları. |
| `POST /mhm-rentiva/v1/admin/places/routes` | Güzergâh ekler (201). `with_reverse` verilirse ters yön de eklenir ve yanıt `item` ile `reverse` taşır. |
| `POST /mhm-rentiva/v1/admin/places/routes/{id}` | Güzergâhı günceller. |
| `DELETE /mhm-rentiva/v1/admin/places/routes/{id}` | Güzergâhı siler (204). |

**Konum gövdesi:** `name`, `city`, `type`, `priority`, `allow_rental`, `allow_transfer`.

**Güzergâh gövdesi:** `origin_id`, `destination_id`, `distance_km`, `duration_min`, `pricing_method` (`fixed` ya da `calculated`), `base_price`, `min_price`, `max_price`, `is_featured` ve yeni güzergâhta `with_reverse`.

### Hatalar

- **422:** Bir kural çiğnendi. Hata verisi ilgili `field` alanını taşır; örneğin kalkışı varışıyla aynı olan güzergâh, aynı çift için ikinci güzergâh, boş `base_price` ya da fiyattan düşük `max_price`. Yeni güzergâhın ters yönü reddedilecekse iki güzergâh da kaydedilmez.
- **409 `in_use`:** Konum ya da güzergâh hâlâ kullanımda (konum için güzergâhlar, araçlar, bayiler, transfer rezervasyonları ya da varsayılan kiralama konumu ayarı; güzergâh için araçlar). İleti, onu neyin kullandığını söyler; hata verisi sayıları taşır.
- **404:** Konum ya da güzergâh yok.

---

## 🚀 5. Operasyonel notlar
- **Transfer entegrasyonu:** Transfer mesafe ve fiyat hesapları bu endpoint'ten dönen ID'ler üzerinden çalışır.
- **Arama formları:** `name` ve `city` alanları arama formlarındaki konum listelerini besler.

## Bölüm özeti
- Locations endpoint'i, konum tabanlı tüm modüllerin temelidir.
- Hizmet türüne (`rental`, `transfer`, `both`) göre süzer ve bir saat önbelleklenir.
- Yönetici places rotaları Konumlar ekranının konum ve güzergâh eklemesini, değiştirmesini ve silmesini sağlar; kayıt hâlâ kullanımdaysa silmeyi reddeder.

## Değişiklik günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Parametreler, izin ve yanıt koda göre düzeltildi; yönetici places rotaları eklendi. |
| 19.03.2026 | 4.21.2 | Koordinat desteği, hizmet türü filtreleri ve önbellek detayları eklendi. |

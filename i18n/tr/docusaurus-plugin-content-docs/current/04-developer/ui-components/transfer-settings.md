---
id: transfer-settings
title: Transfer Settings (Global Config)
sidebar_label: Transfer Settings
sidebar_position: 8
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
Bu sayfa, transfer modülünün global davranışını (ödeme kuralları, kapora oranları, özel kategoriler ve havalimanı alışı kuralları) belirleyen `TransferSettings` sınıfını açıklar.
:::

# ⚙️ Transfer Settings

`TransferSettings`, transfer operasyonlarının finansal ve yapısal kurallarını belirleyen merkezi sınıftır. MHM Rentiva'nın modern `SettingsHelper` ve `SettingsCore` mimarisine tam entegre çalışır.

---

## 🏗️ Ayar Grupları ve Sahalar

Sınıf, admin panelinde `mhmrentiva_transfer_section` ID'si ile aşağıdaki ayarları yönetir:

### 1. Ödeme Davranışı (Payment Type)
Müşterinin transfer rezervasyonu sırasında yapacağı ödeme modelini belirler:
- **Full Payment Required:** Ücretin tamamı rezervasyon anında tahsil edilir.
- **Deposit (Percentage):** Sadece belirlenen bir yüzde (depozito) tahsil edilir. Kendi kapora oranı olan araç bunun yerine o oranı kullanır.

### 2. Depozito Oranları (Deposit Rate)
Eğer ödeme modeli "Percentage" seçildiyse uygulanacak orandır.
- **Default:** %20
- **Range:** %1 - %100 (Type-safe `number_field` doğrulaması).

### 3. Özel Lokasyon Tipleri (Custom Location Types)
Varsayılan lokasyon tiplerine (Havalimanı, Otel vb.) ek olarak operasyonel ihtiyaçlara göre elle girilen tiplerdir.
- **Format:** Her satıra bir kategori gelecek şekilde `textarea_field` üzerinden girilir.
- **Örnek:** `Stadium`, `Exhibition Center`, `Yacht Marina`.

### 4. Havalimanı alışı
İkinci bir bölüm, `mhmrentiva_transfer_airport_section`, `airport` türündeki bir konumdan başlayan transferlerin kurallarını tutar. "Havaalanı" adlı özel bir tür sayılmaz; yalnızca yerleşik anahtar sayılır.
- `mhmrentiva_transfer_free_wait_min`: iniş saatinden sonra ücretsiz bekleme dakikası. Varsayılan 60, 0–240 aralığına kırpılır (`WaitPolicy::MAX_FREE_MIN`).
- `mhmrentiva_transfer_wait_fee`: sitenin para biriminde her 15 dakika için bir tutar; bilgi amaçlı gösterilir, şoföre ödenir. Varsayılan boştur. `CurrencyHelper::to_amount()` ile okunur ("12,5" 12.5 olur); 0'dan büyük olmayan ya da 100000'i aşan değer boş saklanır.
- `mhmrentiva_transfer_ask_flight`: isteğe bağlı uçuş numarası alanının gösterilip gösterilmeyeceği. Varsayılan olarak açık.

`WaitPolicy::current()` bunları canlı okur. `WaitPolicy::for_booking( $id )` bir rezervasyonun oluşturulduğu andaki değerleri (`_mhmrentiva_free_wait_min`, `_mhmrentiva_wait_fee`, `_mhmrentiva_wait_fee_currency`) döndürür; böylece sonraki bir ayar değişikliği mevcut müşteriye gösterileni değiştirmez.

---

## 🛠️ Teknik Entegrasyon

### Kayıt (Registration)
Ayar sahaları `SettingsHelper` üzerinden tip güvenliği ile kaydedilir:

```php
SettingsHelper::select_field(
    $page_slug,
    'mhmrentiva_transfer_deposit_type',
    __( 'Payment Type', 'mhm-rentiva' ),
    $options,
    $description,
    self::SECTION_TRANSFER
);
```

### Erişim (Accessors)
Kodun diğer kısımlarından bu ayarlara güvenli erişim için statik metodlar mevcuttur:
- `TransferSettings::get_deposit_type()`
- `TransferSettings::get_deposit_rate()`
- Havalimanı değerleri için `WaitPolicy::current()`, `WaitPolicy::for_booking( $booking_id )` ve `WaitPolicy::ask_flight()`

---

## 🛡️ Doğrulama Kuralları

- **Sanitization:** String veriler `sanitize_text_field`, textarea verileri `sanitize_textarea_field` ile süzülür.
- **Validation:** Sayısal alanlar `absint` ile tam sayıya zorlanır ve belirtilen min/max değerleri dışına çıkamaz.

## Bölüm Sonu Özeti
- Transfer modülünün tüm global kuralları bu sınıf tarafından yönetilir.
- Ayarlar MHM Rentiva'nın genel ayar sayfasında entegre bir bölüm olarak sunulur.
- Ödeme kuralları doğrudan `TransferBookingHandler` tarafından referans alınır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Havalimanı alışı ayarları eklendi; kapora oranı aralığı 1–100 olarak düzeltildi. |
| 19.03.2026 | 4.21.2 | TransferSettings sınıfı, ödeme modelleri ve lokasyon tiplerine göre güncellendi. |

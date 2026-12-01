---
title: Transfer results
description: Transfer results modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 16
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
Bu sayfa, Transfer results modülü konusunu teknik ve operasyonel açıdan standart bir referans formatında açıklar.
:::

# 🚗 Transfer results

## İçindekiler
- Kullanım
- Özellikler
- Geliştirici Notları

Transfer sonuçları modülü, bir ziyaretçinin [arama formuyla](./transfer-search.md) aradığı transferi yapabilecek araçları listeler.

## Kullanım

:::tip GÖRSEL GELECEK
Buraya bu modülün frontend (kullanıcı tarafı) görünümünü temsil eden bir ekran görüntüsü eklenecektir.
:::

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_transfer_results]
```

Gutenberg blok editöründe **"MHM Rentiva -> Transfer results"** bloğunu seçerek görsel olarak da ekleyebilirsiniz.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `layout` | `list` | `list` satır başına bir geniş kart, `grid` birden çok kart gösterir. Ziyaretçiler **Liste** ve **Izgara** düğmeleriyle geçiş yapabilir. |
| `columns` | `2` | Izgara görünümünde satırdaki kart sayısı (1 ile 4 arası). |
| `order` | `asc` | `asc` en ucuzu, `desc` en pahalıyı başa koyar. Sayfa bu sırayla açılır, yüklenirken yeniden sıralanmaz. |
| `show_price` | `1` | Her kartta fiyat. |
| `show_booking_button` | `1` | **Seç** düğmesi. |
| `show_passenger_count` | `1` | Her kartta "En fazla N yolcu". |
| `show_luggage_info` | `1` | Her kartta bagaj kapasitesi. |
| `show_route_info` | `1` | Her kartta mesafe. |
| `show_vehicle_details` | `1` | Her kartta süre. |
| `show_favorite_button`, `show_compare_button` | `1` | Favori ve karşılaştır düğmeleri. |
| `show_summary_route`, `show_summary_date`, `show_summary_pax` | `1` | Arama özetinde güzergâh, tarih ve saat, kişi ve bagaj sayısı. |

## Sayfanın gösterdikleri

- **Aramanız:** Güzergâh, tarih ve saat, kişi ve bagaj sayısı; arama formuna dönen bir **Aramayı değiştir** bağlantısı.
- **Araç türü:** Bir süzgeç satırı (**Tümü** ve her araç türü) ve güzergâhtaki araç sayısı.
- **Sırala:** **Fiyat: düşükten yükseğe**, **Fiyat: yüksekten düşüğe** ya da **Kapasite: en büyük önce**.
- **Liste ya da ızgara:** Her araç; fotoğrafı, türü, kapasitesi, bagajı ve süresiyle ayrı bir karttır; **Toplam** fiyat gösterilir. Birden çok kişi seyahat ediyorsa kişi başı fiyat da görünür. Telefonda kart; fiyatı, favori düğmesini ve **Seç** düğmesini tek satırda gösterir.
- **Bayi satırı:** Bir bayiye ait araçta **Bayi** etiketi, bayinin adı (bayi profiline bağlantı) ve varsa puanı bulunur.
- **Seç:** **Yolculuğunuzu tamamlayın** penceresini açar (havalimanı alışı için uçuş numarası, ek hizmetler ve toplam); ardından transferi sepete ekler. Bkz. [VIP Transfer](../vip-transfer.md).
- **Sonuç yoksa:** "Transfer bulunamadı" ve bir **Aramayı değiştir** düğmesi.

## Özellikler

### 📱 Responsive Tasarım
- **Mobil:** Tek sütun düzeni.
- **Tablet (782px altı):** Optimize edilmiş görünüm.
- **Masaüstü:** Ayarlanan sütun veya genişlikte tam görünüm.

### 🚀 Performans Odaklı
- **Akıllı Önbellek:** Veritabanı sorguları sistem tarafından optimize edilerek önbelleğe alınır.
- **Koşullu Yükleme:** Statik dosyalar sadece modülün kullanıldığı sayfalarda yüklenir.

## Geliştirici Notları

- **HTML Yapısı:** Sayfa, `.rvs-transfer-results` sınıfına sahip bir öğeyle sarılır; her araç kartı `.rvs-transfer-card` sınıfını kullanır.
- **Özelleştirme:** CSS değişkenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.

## Bölüm Sonu Özeti
- Sonuç sayfası her araç için bir kart, bir tür süzgeci, sıralama, liste ya da ızgara görünümü ve bayi satırı gösterir.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Sonuç sayfası yeniden çizildi: güzergâh özeti, tür süzgeci, sıralama, liste ve ızgara, bayi satırı; parametreler listelendi. |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak sıralandı ve görsel yer tutucusu eklendi. |

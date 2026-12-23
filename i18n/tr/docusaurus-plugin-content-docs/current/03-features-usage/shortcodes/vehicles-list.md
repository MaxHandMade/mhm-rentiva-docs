---
title: Vehicles list
description: Vehicles list modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 23
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, Vehicles list modülü konusunu teknik ve operasyonel açıdan standart bir referans formatında açıklar.
:::

# 🚗 Vehicles list

## İçindekiler
- Kullanım
- Özellikler
- Geliştirici Notları

Vehicles list modülü, MHM Rentiva platformundaki **vehicle** süreçlerini yönetmek ve kullanıcılara sunmak için tasarlanmıştır.

## Kullanım

![Bu kısa kodun ön yüz görünümü](/img/docs/screens/sc-vehicles-list.webp)

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_vehicles_list limit="12"]
```

Gutenberg blok editöründe **"MHM Rentiva -> Vehicles list"** bloğunu seçerek görsel olarak da ekleyebilirsiniz.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `limit` | `12` | Görüntülenecek maksimum öğe sayısı. |
| `columns` | `1` | Modülün **general** davranışını kontrol eder. |
| `orderby` | `title` | Sıralama: `title`, `date`, `price`, `featured` ya da bir puan sıralaması. `price` fiyatı olmayan aracı dışarıda bırakır; `featured` hiçbir aracı gizlemez (öne çıkanlar başta olsun isterseniz `order="DESC"` kullanın). Eşit araçlar yeniden eskiye dizilir. |
| `order` | `ASC` | Modülün **general** davranışını kontrol eder. |
| `category` | `(boş)` | Modülün **feature** davranışını kontrol eder. |
| `featured` | `0` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_image` | `1` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_title` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_price` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_features` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_rating` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_booking_button` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_favorite_button` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_category` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_brand` | `0` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_description` | `1` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_compare_button` | `1` | Modülün **general** davranışını kontrol eder. |
| `enable_lazy_load` | `1` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `enable_ajax_filtering` | `0` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `enable_infinite_scroll` | `0` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `image_size` | `medium` | Modülün **layout** davranışını kontrol eder. |
| `ids` | `(boş)` | Virgülle ayrılmış ID listesi (Örn: `12,15,44`). |
| `max_features` | `5` | Modülün **feature** davranışını kontrol eder. |
| `class` | `(boş)` | Modülün **general** davranışını kontrol eder. |
| `custom_css_class` | `(boş)` | Modülün **layout** davranışını kontrol eder. |
| `min_rating` | `(boş)` | Modülün **query** davranışını kontrol eder. |
| `min_reviews` | `(boş)` | Modülün **query** davranışını kontrol eder. |


## Özellikler

### 📱 Responsive Tasarım
- **Mobil:** Tek sütun düzeni.
- **Tablet (782px altı):** Optimize edilmiş görünüm.
- **Masaüstü:** Ayarlanan sütun veya genişlikte tam görünüm.

### 🚀 Performans Odaklı
- **Akıllı Önbellek:** Veritabanı sorguları sistem tarafından optimize edilerek önbelleğe alınır.
- **Koşullu Yükleme:** Statik dosyalar sadece modülün kullanıldığı sayfalarda yüklenir.

## Araç kartı ayrıntıları

- **Toplamda zorunlu hizmetler:** sayfa tarihlerle açıldığında (örneğin bir aramadan), her kart dönem toplamını gösterir. Bazı ek hizmetleri zorunlu işaretlediyseniz toplamın altındaki satır onları adıyla söyler; örneğin "Zorunlu hizmet dahil: Tam sigorta ₺25" (birden çok hizmet virgülle sıralanır ve tek bir toplam tutar yazılır; günlük ücretli hizmet gün sayısıyla çarpılır). Tarihsiz kartta günlük fiyat görünür, bu satır görünmez.
- **Tarihlerle günlük fiyat:** tarihler seçildiğinde karttaki günlük fiyat, toplamla aynı hesaptan gelir; sezon ve hafta sonu fiyatları ikisinde de görünür.
- **Bayi satırı (Pro):** bir bayiye ait kiralık aracın kartında, başlığın altında **Bayi** etiketi, bayinin adı (bayi profiline bağlantı) ve varsa puanı görünür. Geliştiriciler `mhmrentiva_vehicle_card_dealer_line` süzgeciyle oraya kendi satırlarını yazdırabilir ([Kancalar ve Süzgeçler](../../04-developer/core/hooks-and-filters.md) sayfasına bakın).
- **Fiyat ve düğme düzeni:** düzeni kartın kendi genişliği belirler. Dar kartta (örneğin ana sayfadaki öne çıkan araçlar ya da üç sütunlu araçlar sayfası) fiyat, **Rezervasyon yap** düğmesinin üstünde durur; geniş kartta (örneğin tarihli arama sonuçları) yan yana durur. Aynı satırdaki kartlar her zaman aynı görünür.
- **Sayı biçimi:** kilometre ve motor hacmi sayfanın diline göre yazılır: İngilizce "18,500 km" ve "1.6 L", Türkçe "18.500 km" ve "1,6 L".

## Geliştirici Notları

- **HTML Yapısı:** Tüm kapsayıcılar `.mhm-rentiva-vehicles-list-wrapper` sınıfı ile başlar.
- **Özelleştirme:** CSS değişkenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.

## Bölüm Sonu Özeti
- Vehicles list sayfası, tekil referans başlıklarıyla standart dokümantasyon yapısına alınmıştır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 24.12.2026 | 6.7.0 | `orderby="price"` ve `"featured"` belgelendiği gibi sıralar; eşit araçların sırası sabittir. |
| 02.12.2026 | 6.5.1 | Tarihlerle günlük fiyat toplamla aynı hesabı kullanır; Bayi satırı (Pro). |
| 18.11.2026 | 6.4.0 | Araç kartı ayrıntıları: zorunlu hizmet satırı, fiyat/düğme düzeni, sayı biçimi. |
| 11.10.2026 | 6.2.0 | `show_badges`, `show_availability` ve `price_format` kaldırıldı: 6.2.0 bunları artık okumuyor. |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak sıralandı ve görsel yer tutucusu eklendi. |

---
title: Unified search
description: Unified search modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 18
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, Unified search modülü konusunu teknik ve operasyonel açıdan standart bir referans formatında açıklar.
:::

# 🚗 Unified search

## İçindekiler
- Kullanım
- Özellikler
- Geliştirici Notları

Unified search modülü, MHM Rentiva platformundaki **vehicle** süreçlerini yönetmek ve kullanıcılara sunmak için tasarlanmıştır.

## Kullanım

![Bu kısa kodun ön yüz görünümü](/img/docs/screens/sc-unified-search.webp)

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_unified_search default_tab="default"]
```

Gutenberg blok editöründe **"MHM Rentiva -> Unified search"** bloğunu seçerek görsel olarak da ekleyebilirsiniz.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `default_tab` | `default` | Modülün **workflow** davranışını kontrol eder. |
| `default_tab_alias` | `defaultTab` | Modülün **feature** davranışını kontrol eder. |
| `show_rental_tab` | `default` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_transfer_tab` | `default` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_location_select` | `default` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_time_select` | `default` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_date_picker` | `default` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_dropoff_location` | `default` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_pax` | `default` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_luggage` | `default` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `service_type` | `both` | Modülün **feature** davranışını kontrol eder. |
| `redirect_page` | `default` | Modülün **workflow** davranışını kontrol eder. |
| `search_layout` | `horizontal` | `horizontal` ya da `vertical` (alanları alt alta dizer). 6.2.0'ın artık okumadığı `layout` yerine kullanılır. |
| `style` | `glass` | Modülün **layout** davranışını kontrol eder. |
| `location_required` | `0` | Lokasyon seçiminin zorunlu olup olmadigini kontrol eder. `1` (Zorunlu) veya `0` (Opsiyonel). |
| `class` | `(boş)` | Modülün **general** davranışını kontrol eder. |

### Alan Zorunluluğu Davranışı

Arama formundaki alanların zorunluluk davranışı sekmeye göre farklılık gösterir:

- **Kiralama (Rental) sekmesi:** Alan zorunluluğu `mhmrentiva_fields_required` genel ayarina bağlı olarak koşullu çalışır. Varsayılan değer `0` (zorunlu değil).
- **Kiralama günü:** arama çubuğu, sabit 3 gün yerine rezervasyon ayarlarındaki **Varsayılan kiralama günleri** ile açılır (en az kiralama süresinin altına inmez). Araç sayfasındaki rezervasyon kartı da bunu izler.
- **Transfer sekmesi:** Transfer alanları (`origin_id`, `destination_id`, `date`, `luggage_count`, `luggage_large`) her zaman zorunludur (hardcoded `required`). Transfer rota-bazli bir servis olduğu için bu alanlar bos birakilamaz.

:::tip Ayar Yönetimi
`mhmrentiva_fields_required` değeri **MHM Rentiva > Ayarlar** üzerinden degistirilebilir. Bu ayar yalnızca kiralama sekmesini etkiler; transfer sekmesi daima zorunlu kalir.
:::

## Özellikler

### 📱 Responsive Tasarım
- **Mobil:** Tek sütun düzeni.
- **Tablet (782px altı):** Optimize edilmiş görünüm.
- **Masaüstü:** Ayarlanan sütun veya genişlikte tam görünüm.

### 🚀 Performans Odaklı
- **Akıllı Önbellek:** Veritabanı sorguları sistem tarafından optimize edilerek önbelleğe alınır.
- **Koşullu Yükleme:** Statik dosyalar sadece modülün kullanıldığı sayfalarda yüklenir.

## Teslim alma yerleri

Teslim alma yeri listesi, her yerin şehrine göre gruplanır. Şehri olmayan yerler **Diğer** altında yer alır. Tek grup kalırsa liste düz kalır.

## Rezerve edilemeyen tarihler

Ziyaretçi teslimden önce bir dönüş tarihi ya da geçmişte kalmış bir teslim alma saati seçerse sonuç sayfası "müsait araç yok" demek yerine sorunu açıklar ve **Tarihleri değiştir** bağlantısı sunar.

## Geliştirici Notları

- **HTML Yapısı:** Tüm kapsayıcılar `.mhm-rentiva-unified-search-wrapper` sınıfı ile başlar.
- **Özelleştirme:** CSS değişkenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.

## Bölüm Sonu Özeti
- Unified search sayfası, tekil referans başlıklarıyla standart dokümantasyon yapısına alınmıştır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 15.12.2026 | 6.6.2 | Teslim alma yerleri şehre göre gruplanır. |
| 02.12.2026 | 6.5.1 | Arama çubuğu Varsayılan kiralama günleri ile açılır. |
| 18.11.2026 | 6.4.0 | Rezerve edilemeyen tarihler notu eklendi. |
| 11.10.2026 | 6.2.0 | `filter_categories` ve `layout` kaldırıldı: 6.2.0 bunları artık okumuyor. `layout` yerine `search_layout="vertical"` kullanın. |
| 27.03.2026 | 4.22.1 | `location_required` parametresi eklendi. Alan zorunluluğu (fields_required) davranışı belgelendi: rental koşullu, transfer daima zorunlu. |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak sıralandı ve görsel yer tutucusu eklendi. |

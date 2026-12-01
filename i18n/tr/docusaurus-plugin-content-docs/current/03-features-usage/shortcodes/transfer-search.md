---
title: Transfer search form
description: Transfer search form modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 17
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
Bu sayfa, Transfer search form modülü konusunu teknik ve operasyonel açıdan standart bir referans formatında açıklar.
:::

# 🚗 Transfer search form

## İçindekiler
- Kullanım
- Özellikler
- Geliştirici Notları

Transfer arama formu, ziyaretçilerin **transfer** aradığı arama çubuğudur. Transferin nereden nereye, ne zaman ve kaç kişi ile kaç bagajla yapılacağını seçerler; [sonuç sayfası](./transfer-results.md) bunu yapabilecek araçları gösterir.

## Kullanım

:::tip GÖRSEL GELECEK
Buraya bu modülün frontend (kullanıcı tarafı) görünümünü temsil eden bir ekran görüntüsü eklenecektir.
:::

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_transfer_search]
```

Gutenberg blok editöründe **"MHM Rentiva -> Transfer search form"** bloğunu seçerek görsel olarak da ekleyebilirsiniz.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `button_text` | boş | Arama düğmesinin metni. Boşsa "Transfer ara" yazar. |
| `show_pickup` | `1` | `0`, **Başlangıç** alanını gizler. |
| `show_dropoff` | `1` | `0`, **Varış noktası** alanını gizler. |

## Çubuğun içeriği

- **Başlangıç** ve **Varış noktası:** Transfere açık konumların listeleri. Aralarındaki düğme ikisini yer değiştirir. İkisi için aynı yeri seçmek reddedilir; aralarında güzergâh olmayan çift de reddedilir.
- **Tarih** ve **Saat.**
- **Yolcu ve bagaj:** Kısa bir özet gösteren tek düğme, örneğin "2 yolcu · 1 bagaj". **Yetişkin** (12 yaş ve üzeri, en az 1), **Çocuk** (11 yaşa kadar), **Büyük Çanta** ve **Küçük Çanta** sayaçlarını açar; **Tamam** ile kapanır.
- **Transfer ara:** Sonuç sayfasını açar.

[Popüler güzergâhlar](./popular-routes.md) bölümündeki bir bağlantı, çubuğu **Başlangıç** ve **Varış noktası** seçili olarak açar (`origin_id` ve `destination_id` sorgu parametreleri).

## Özellikler

### 📱 Responsive Tasarım
- **Mobil:** Tek sütun düzeni.
- **Tablet (782px altı):** Optimize edilmiş görünüm.
- **Masaüstü:** Ayarlanan sütun veya genişlikte tam görünüm.

### 🚀 Performans Odaklı
- **Akıllı Önbellek:** Veritabanı sorguları sistem tarafından optimize edilerek önbelleğe alınır.
- **Koşullu Yükleme:** Statik dosyalar sadece modülün kullanıldığı sayfalarda yüklenir.

## Geliştirici Notları

- **HTML Yapısı:** Çubuk, `.rvs-transfer-search` sınıfına sahip bir öğeyle sarılır.
- **Özelleştirme:** CSS değişkenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.

## Bölüm Sonu Özeti
- Arama çubuğu bir güzergâh, bir tarih, bir saat ve birleşik tek bir yolcu ve bagaj denetimi alır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Arama çubuğu yeniden çizildi: değiştirme düğmesi ve tek yolcu ve bagaj denetimi; parametreler listelendi. |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak sıralandı ve görsel yer tutucusu eklendi. |

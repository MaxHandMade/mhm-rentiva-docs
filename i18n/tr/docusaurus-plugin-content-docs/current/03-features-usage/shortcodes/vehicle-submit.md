---
title: Vendor vehicle submission
description: Vendor vehicle submission modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 25
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, Vendor vehicle submission modülü konusunu teknik ve operasyonel açıdan standart bir referans formatında açıklar.
:::

# 🚗 Vendor vehicle submission

## İçindekiler
- Kullanım
- Özellikler
- Geliştirici Notları

Vendor vehicle submission modülü, MHM Rentiva platformundaki **vendor** süreçlerini yönetmek ve kullanıcılara sunmak için tasarlanmıştır.

## Kullanım

:::tip GÖRSEL GELECEK
Buraya bu modülün frontend (kullanıcı tarafı) görünümünü temsil eden bir ekran görüntüsü eklenecektir.
:::

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_vehicle_submit]
```

Gutenberg blok editöründe **"MHM Rentiva -> Vendor vehicle submission"** bloğunu seçerek görsel olarak da ekleyebilirsiniz.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| - | - | Bu kısa kod parametre almaz. |


## Özellikler

### 📱 Responsive Tasarim
- **Mobil:** Tek sutun düzeni.
- **Tablet (782px alti):** Optimize edilmis gorunum.
- **Masaustu:** Ayarlanan sutun veya genislikte tam gorunum.

### 🚀 Performans Odakli
- **Akilli Önbellek:** Veritabanı sorgulari sistem tarafından optimize edilerek onbellege alınır.
- **Koşullu Yükleme:** Statik dosyalar sadece modulun kullanildigi sayfalarda yüklenir.

### 🚗 Transfer Lokasyon ve Rota Seçimi (v4.23.0)

v4.23.0 ile araç ekleme formuna transfer modulune ozel alanlar eklenmiştir:

#### Şehir-Filtrelenms Lokasyon Seçimi
Vendor'in `_vendor_city` meta değerine gore transfer lokasyonlari otomatik filtrelenir. `LocationProvider::get_by_city()` ile sorgulama yapilir. Vendor yalnızca kendi sehrine ait lokasyonlari gorebilir ve secebilir.

- **Meta key:** `_mhmrentiva_transfer_locations` (array)
- **Meta key:** `_mhmrentiva_transfer_routes` (array)

#### Rota Basi Fiyat Girişi
Her secilen rota için vendor, admin tarafından belirlenen `min_price` / `max_price` araligi dahilinde kendi fiyatini girebilir. Aralik disinda fiyat kabul edilmez.

- **Meta key:** `_mhmrentiva_transfer_route_prices` (JSON)
- **Fallback:** Vendor fiyati yoksa rotanin `base_price` değeri kullanılır.

#### Yolcu ve Bagaj Kapasitesi
- **Yolcu kapasitesi:** Aracın tasiyabilecegi maksimum yolcu sayısı.
- **Buyuk bagaj:** Maksimum buyuk valiz kapasitesi.
- **Kucuk bagaj:** Maksimum kucuk valiz/canta kapasitesi.

#### Araç Belgesi (Ruhsat) Yükleme
Vendor, araç ruhsat belgesini form üzerinden yukleyebilir. Bu belge admin tarafından doğrulama için incelenir.

### 🖥️ Bayi panelinde (6.7.0)

Bayi panelindeki **+ Yeni ilan** bu formu panelin içinde açar ([Bayi Yönetimi](/docs/vendor/vendor-management#vendor-panel)). Bölümler: **Araç Ayrıntıları**, **Kısa Açıklama**, **Fiyat ve Teknik Ayrıntılar**, **Hizmet Türü**, **Araç Özellikleri ve Ekipmanları** ve **Belgeler ve fotoğraflar**.

- **Şehir:** bayinin **Profilim** sayfasından gelir ve salt okunurdur (profile bir bağlantı vardır). Sunucu şehri, konumu ve güzergâhı da buna göre sınırlar.
- **Teslim Alma Konumu:** bayinin seçebileceği kiralama konumları varsa sorulur; yalnızca transfer olan araçlarda sorulmaz. Renk ve kilometre isteğe bağlıdır. Elektrikli araçta **Motor Hacmi (L)** sorulmaz.
- **Fotoğraflar:** bayi ekledikçe birikir; ilki ana görseldir, her biri kaldırılabilir ve bir sayaç kaç tane eklendiğini gösterir (**Ayarlar > Bayi Pazar Yeri** altında belirlenen en az ve en çok arasında; varsayılan 4 ve 8).
- **Belgeler:** **Araç Ruhsat Belgesi** ve **Araç Sigortası** yalnızca site yöneticisi tarafından görülür.
- **Gönderdikten sonra:** ilan ücreti varsa bayi ödeme sayfasına gider ve ilan ödeme yapılınca incelemeye girer; yoksa hemen incelemeye girer. Onaylanınca ilan süresi boyunca yayında kalır. **İlanlarıma git** panele döner.

## Geliştirici Notları

- **HTML Yapısı:** Tum kapsayıcılar `.mhm-rentiva-vehicle-submit-wrapper` sınıfı ile başlar.
- **Ozellestirme:** CSS degiskenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.
- **Transfer alanları:** Hizmet turu "Transfer" veya "Her Ikisi" secildiginde JS ile gosterilir/gizlenir (hide/show toggle).

## Bölüm Sonu Özeti
- Vendor araç ekleme formu, temel araç bilgilerinin yaninda transfer lokasyon/rota seçimi, rota basi fiyatlandırma ve kapasite alanlarıni icerir.
- Şehir bazli filtreleme ile vendor yalnızca kendi bolgesindeki lokasyonlari gorebilir.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Bayi panelindeki form belgelendi. |
| 27.03.2026 | 4.23.0 | Şehir-filtrelenmiş transfer lokasyon/rota seçimi, rota basi fiyatlandırma, kapasite alanları, ruhsat yükleme dokumante edildi. |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak siralandi ve görsel yer tutucusu eklendi. |

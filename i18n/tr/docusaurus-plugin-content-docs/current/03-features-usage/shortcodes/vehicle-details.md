---
title: Vehicle details
description: Vehicle details modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 20
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, Vehicle details modülü konusunu teknik ve operasyonel açıdan standart bir referans formatında açıklar.
:::

# 🚗 Vehicle details

## İçindekiler
- Kullanım
- Özellikler
- Geliştirici Notları

Vehicle details modülü, MHM Rentiva platformundaki **vehicle** süreçlerini yönetmek ve kullanıcılara sunmak için tasarlanmıştır.

## Kullanım

![Bu kısa kodun ön yüz görünümü](/img/docs/screens/sc-vehicle-details.webp)

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_vehicle_details vehicle_id=""]
```

Gutenberg blok editöründe **"MHM Rentiva -> Vehicle details"** bloğunu seçerek görsel olarak da ekleyebilirsiniz.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `vehicle_id` | `(boş)` | Modülün **feature** davranışını kontrol eder. |
| `show_gallery` | `1` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_features` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_pricing` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_booking` | `1` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_calendar` | `1` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |
| `show_price` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_booking_button` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_favorite_button` | `1` | Modülün **general** davranışını kontrol eder. |
| `show_compare_button` | `1` | Modülün **general** davranışını kontrol eder. |
| `class` | `(boş)` | Modülün **general** davranışını kontrol eder. |


## Özellikler

### 📱 Responsive Tasarım
- **Mobil:** Tek sütun düzeni.
- **Tablet (782px altı):** Optimize edilmiş görünüm.
- **Masaüstü:** Ayarlanan sütun veya genişlikte tam görünüm.

### 🚀 Performans Odaklı
- **Akıllı Önbellek:** Veritabanı sorguları sistem tarafından optimize edilerek önbelleğe alınır.
- **Koşullu Yükleme:** Statik dosyalar sadece modülün kullanıldığı sayfalarda yüklenir.

## Bilmekte fayda var

- **Galeri:** fotoğraflar iki satırlık bir ızgarada durur. Beş ya da daha çok fotoğrafta ilki büyüktür, yanında dört küçük fotoğraf yer alır; beşten fazla fotoğraf varsa son kare "Tüm fotoğraflar (N)" yazar. Bir ila dört fotoğrafta ızgara aynı iki satırı korur (tek fotoğraf genişliği doldurur; dört fotoğrafta büyük bir fotoğraf, yanında iki kare ve altında geniş bir fotoğraf olur); böylece rezervasyon kutusu aşağı itilmez. Tıklayınca tam ekran görüntüleyici açılır. Telefonda fotoğraflar "1 / 4" gibi bir sayaçla yana kayar.
- **Tarayıcı başlığı:** tarayıcı sekmesi, arama sonucu ve paylaşılan bağlantı aracın adını, ardından site adını gösterir. Adres bir araç belirtmiyorsa sayfa kendi başlığını korur; başlığı kendisi belirleyen bir SEO eklentisi bu başlığı yönetmeye devam eder.
- **Dolu tarihler:** sayfa, zaten rezerve edilmiş tarihlerle açılırsa (örneğin bir aramadan) rezervasyon kartı toplam ya da kapora yerine günlük fiyatı gösterir ve "Alternatif araçlar" başlığı altında o tarihlerde boş, en fazla iki benzer araç önerir. Her birinde, aynı tarihlerle o aracın sayfasını açan **Bu aracı seç** düğmesi vardır. Müşteri tarihleri değiştirince müsaitlik ve fiyat hemen yenilenir.
- **Takvimlerde tutulan günler:** kartın teslim alma ve dönüş takvimleri, başka bir rezervasyonun tuttuğu ve elle kapatılan günleri [rezervasyon formu](./booking-form.md) gibi işaretler: kırmızı, üstü çizili, seçilemez; dönüş aralığı tutulan günü aşamaz; başka bir kiralamanın başladığı gün, o kiralamanın başlangıç saatine kadar son dönüş günüdür; yalnız kısa bir tutma olan gün tutmadan önce ve sonra açık kalır.
- **Kiralama günü:** rezervasyon kartı, arama çubuğu gibi rezervasyon ayarlarındaki **Varsayılan kiralama günleri** değerini izler (en az kiralama süresinin altına inmez).
- **Geçmiş ya da geçersiz tarihler:** geçmişte kalmış teslim alma saati ya da teslimden önceki dönüş fiyatlanmaz; kart nedenini söyler ("Teslim alma zamanı geçti. Lütfen daha ileri bir tarih veya saat seçin." / "Dönüş tarihi teslim alma tarihinden sonra olmalıdır.").
- **Telefon:** müsaitlik açıklaması (Seçili, Kısmen müsait, Rezerve, Kapalı) taşmaz, ikinci satıra geçer.
- **Sayı biçimi:** kilometre ve motor hacmi sayfanın diline göre yazılır (İngilizce "18,500 km" ve "1.6 L", Türkçe "18.500 km" ve "1,6 L").
- **Bu araç hakkında soru sor (Pro):** rezervasyon kutusunun altında bir satır kimin yanıtladığını söyler: bayi (ad, puan ve bayi en az üç kez yanıt verdikten sonra "Genelde 2 saat içinde yanıtlar") ya da "Sorunuz mu var? Site yönetimi yanıtlar." **Bu araç hakkında soru sor** düğmesi soru formunu Hesabım > Mesajlar'da açar; giriş yapmamış ziyaretçi önce giriş yapar ve forma döner. Satır, kendi ilanınızda ve yazılamayan bir bayide görünmez. Bkz. [Mesajlaşma Sistemi](../messages.md).
- **Çok dilli siteler:** Polylang ya da WPML kullanan sitede müsaitlik mesajı her ziyaretçiye kendi dilinde gösterilir.
- **Tarih seçmeden açılış:** rezervasyon kartı, aracın boş olduğu tarihlerle başlar.
- **Olmayan araç:** var olmayan ya da yayında olmayan bir aracın adresi sitenizin "sayfa bulunamadı" (404) sayfasını gösterir.
- **Örnek araç:** ziyaretçi rezervasyon kartının yerinde **Bu örnek araçtır, kiralanamaz.** yazısını görür. Bkz. [Örnek araçlar](../setup-wizard.md#sample-vehicles).

## Geliştirici Notları

- **HTML Yapısı:** Tüm kapsayıcılar `.mhm-rentiva-vehicle-details-wrapper` sınıfı ile başlar.
- **Özelleştirme:** CSS değişkenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.

## Bölüm Sonu Özeti
- Vehicle details sayfası, tekil referans başlıklarıyla standart dokümantasyon yapısına alınmıştır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 27.12.2026 | 6.8.0 | Boş tarihlerle açılır; olmayan araç 404 verir; örnek araç uyarısı. |
| 15.12.2026 | 6.6.2 | Kartın takvimleri başka rezervasyonun tuttuğu ve elle kapatılan günleri işaretler. |
| 02.12.2026 | 6.5.1 | Rezervasyon kartı Varsayılan kiralama günlerini izler. |
| 01.12.2026 | 6.5.0 / Pro 6.7.0 | Bir ila dört fotoğraflı galeri, tarayıcı başlığında aracın adı, rezervasyon kutusunun altında "Bu araç hakkında soru sor". |
| 18.11.2026 | 6.4.0 | Dolu tarih önerileri, tarih mesajları, sayı biçimi ve çok dilli müsaitlik mesajı. |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak sıralandı ve görsel yer tutucusu eklendi. |

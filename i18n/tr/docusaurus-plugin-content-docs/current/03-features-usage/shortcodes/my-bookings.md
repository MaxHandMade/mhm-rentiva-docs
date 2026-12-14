---
title: Account bookings
description: Account bookings modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 2
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, Account bookings modülü konusunu teknik ve operasyonel açıdan standart bir referans formatında açıklar.
:::

# 🚗 Account bookings

## İçindekiler
- Kullanım
- Özellikler
- Geliştirici Notları

Account bookings modülü, MHM Rentiva platformundaki **account** süreçlerini yönetmek ve kullanıcılara sunmak için tasarlanmıştır.

## Kullanım

:::tip GÖRSEL GELECEK
Buraya bu modülün frontend (kullanıcı tarafı) görünümünü temsil eden bir ekran görüntüsü eklenecektir.
:::

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_my_bookings limit="10"]
```

Gutenberg blok editöründe **"MHM Rentiva -> Account bookings"** bloğunu seçerek görsel olarak da ekleyebilirsiniz.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `limit` | `10` | Görüntülenecek maksimum öğe sayısı. |
| `status` | `(boş)` | Modülün **workflow** davranışını kontrol eder. |
| `order` | `DESC` | Modülün **general** davranışını kontrol eder. |
| `hide_nav` | `false` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |

**Gezinmeyi gizle** ve **Aracın görselini göster** seçenekleri artık düzenleyicilerde sunulmuyor. WooCommerce etkinken (MHM Rentiva onu gerektirir) hiçbir zaman etkileri olmadı; bu yüzden hâlâ taşıyan sayfalar aynı görünür.


## Hesabım Sayfası {#my-account-page}

Rezervasyonlar, favoriler, ödemeler ve mesajlar ekranları WooCommerce'in **Hesabım** sayfasının içinde yer alır. Menü, **içeriğin üstünde tek satır sekmedir**. Sayfa genişliğine sığmayan sekmeler **Daha fazla** menüsüne girer; telefonda satır yana kayar. Sayılacak bir şey varsa sekme sayıyı da gösterir; örneğin yaklaşan rezervasyonlar için "Rezervasyonlarım (2)".

### Rezervasyon ayrıntısı

Bir rezervasyonu açtığınızda aracını, tarihlerini, tutarlarını ve zaman çizelgesini görürsünüz.

Kalan ödeme siparişleri zaman çizelgesinde **Kalan ödendi** olarak görünür (6.6.1'den beri).

- **Teslim alma** ve **Dönüş**, tarih ve saati gösterir; konum her birinin altındadır.
- **Transfer** rezervasyonunda ikinci satırın adı **Varış**'tır: teslim alma satırı kalkış noktasını, varış satırı varış noktasını gösterir; zaman çizelgesi de aynı iki yeri kullanır. Yazdırılabilir özet **Güzergâh** (kalkış → varış) gösterir. Kiralamada aracın konumu görünmeye devam eder.
- Rezervasyonda kalan tutar varsa **Kalan tutarı öde** düğmesi bunun için bir ödeme açar. Kalan tutar çevrimiçi ödeniyorsa rezervasyon ayrıca son ödeme zamanını ve ödenmezse ne olacağını gösterir (bkz. [Kalan Ödeme](../../02-core-configuration/payments.md#remaining-payment)). Böyle bir rezervasyonda dekont yükleme sunulmaz.
- Kalan tutar teslimde ödeniyorsa ve kapora henüz alınmadıysa **Kalan tutarı öde** düğmesi görünmez; rezervasyonda "Kaporanız henüz alınmadı. Ödeme için sizinle iletişime geçeceğiz." yazar.
- Havale dekontu JPG, PNG ya da PDF olabilir; en fazla 5 MB (sunucunun yükleme sınırı daha düşükse o).

![Hesabım rezervasyon ayrıntısı](/img/docs/screens/account-booking-remaining.webp)

*Hesabım > kalanı çevrimiçi ödenen kaporalı bir rezervasyonun ayrıntısı*

## Özellikler

### 📱 Responsive Tasarım
- **Mobil:** Tek sütun düzeni.
- **Tablet (782px altı):** Optimize edilmiş görünüm.
- **Masaüstü:** Ayarlanan sütun veya genişlikte tam görünüm.

### 🚀 Performans Odaklı
- **Akıllı Önbellek:** Veritabanı sorguları sistem tarafından optimize edilerek önbelleğe alınır.
- **Koşullu Yükleme:** Statik dosyalar sadece modülün kullanıldığı sayfalarda yüklenir.

## Geliştirici Notları

- **HTML Yapısı:** Tüm kapsayıcılar `.mhm-rentiva-my-bookings-wrapper` sınıfı ile başlar.
- **Özelleştirme:** CSS değişkenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.

## Bölüm Sonu Özeti
- Account bookings sayfası, tekil referans başlıklarıyla standart dokümantasyon yapısına alınmıştır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 15.12.2026 | 6.6.1 | Kalan ödeme siparişleri rezervasyon zaman çizelgesinde **Kalan ödendi** olarak görünür. |
| 03.12.2026 | 6.5.2 | Kapora alınmadan Kalan tutarı öde düğmesi yok; dekont boyut sınırı. |
| 02.12.2026 | 6.5.1 | Gezinmeyi gizle ve Aracın görselini göster seçenekleri düzenleyicilerden kaldırıldı (etkisi yoktu). |
| 01.12.2026 | 6.5.0 | Hesabım menüsü Daha fazla menülü sekme satırı oldu; rezervasyon ayrıntısında transfer kalkış ve varış noktaları; kalan ödeme satırları. |
| 11.10.2026 | 6.2.0 | `orderby` kaldırıldı: 6.2.0 bunu artık okumuyor. |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak sıralandı ve görsel yer tutucusu eklendi. |

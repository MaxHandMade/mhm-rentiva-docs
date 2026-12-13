---
title: Account payments
description: Account payments modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 5
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, Account payments modülü konusunu teknik ve operasyonel açıdan standart bir referans formatında açıklar.
:::

# 🚗 Account payments

## İçindekiler
- Kullanım
- Özellikler
- Geliştirici Notları

Account payments modülü, MHM Rentiva platformundaki **account** süreçlerini yönetmek ve kullanıcılara sunmak için tasarlanmıştır.

## Kullanım

:::tip GÖRSEL GELECEK
Buraya bu modülün frontend (kullanıcı tarafı) görünümünü temsil eden bir ekran görüntüsü eklenecektir.
:::

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_payment_history limit="20"]
```

Gutenberg blok editöründe **"MHM Rentiva -> Account payments"** bloğunu seçerek görsel olarak da ekleyebilirsiniz.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `limit` | `20` | Görüntülenecek maksimum öğe sayısı. |
| `hide_nav` | `false` | Görünürlük kontrolü. `1` (Açık) veya `0` (Kapalı). |

**Gezinmeyi gizle** seçeneği artık düzenleyicilerde sunulmuyor. WooCommerce etkinken (MHM Rentiva onu gerektirir) hiçbir zaman etkisi olmadı; bu yüzden hâlâ taşıyan sayfalar aynı görünür.

WooCommerce dışında yapılan bir ödemenin yöntemi **Çevrim dışı ödeme** olarak görünür; rezervasyon e-postaları da aynı etiketi kullanır.


## Özellikler

### 📱 Responsive Tasarım
- **Mobil:** Tek sütun düzeni.
- **Tablet (782px altı):** Optimize edilmiş görünüm.
- **Masaüstü:** Ayarlanan sütun veya genişlikte tam görünüm.

### 🚀 Performans Odaklı
- **Akıllı Önbellek:** Veritabanı sorguları sistem tarafından optimize edilerek önbelleğe alınır.
- **Koşullu Yükleme:** Statik dosyalar sadece modülün kullanıldığı sayfalarda yüklenir.

## Geliştirici Notları

- **HTML Yapısı:** Tüm kapsayıcılar `.mhm-rentiva-payment-history-wrapper` sınıfı ile başlar.
- **Özelleştirme:** CSS değişkenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.

## Bölüm Sonu Özeti
- Account payments sayfası, tekil referans başlıklarıyla standart dokümantasyon yapısına alınmıştır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 03.12.2026 | 6.5.2 | Ham yöntem anahtarı yerine Çevrim dışı ödeme. |
| 02.12.2026 | 6.5.1 | Gezinmeyi gizle seçeneği düzenleyicilerden kaldırıldı (etkisi yoktu). |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak sıralandı ve görsel yer tutucusu eklendi. |

---
title: Account messages
description: Account messages modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 4
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
Bu sayfa, Account messages modülünü anlatır: giriş yapmış bir müşterinin yazışmalarını okuyup yazdığı ekran. Hesabım'ın **Mesajlar** sekmesidir ve istenen herhangi bir sayfaya da konabilir.
:::

# 🚗 Account messages

## İçindekiler
- Kullanım
- Müşterinin gördükleri
- Özellikler
- Geliştirici Notları

Account messages modülü, müşteriye sorduğu bayilerle ve site yönetimiyle olan yazışmalarını gösterir. Yöneticiler aynı yazışmaları **MHM Rentiva > Mesajlar** altında okur; bkz. [Mesajlaşma Sistemi](../messages.md).

## Kullanım

:::tip GÖRSEL GELECEK
Buraya bu modülün frontend (müşteri tarafı) görünümünü temsil eden bir ekran görüntüsü eklenecektir.
:::

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_messages]
```

Gutenberg blok editöründe **"MHM Rentiva -> Account messages"** bloğunu ya da **İletilerim** Elementor widget'ını seçerek görsel olarak da ekleyebilirsiniz. Giriş yapmamış ziyaretçiden önce giriş istenir.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `hide_nav` | `0` | `1`, mesajların üstündeki Hesabım gezinmesini gizler. |
| `show_thread_preview` | `0` | `1`, her konunun altında son mesajın ilk sözcüklerini gösterir. |
| `class` | `(boş)` | Modüle kendi CSS sınıfınızı ekler. |

**Gezinmeyi gizle** seçeneği artık düzenleyicilerde sunulmuyor. WooCommerce etkinken (MHM Rentiva onu gerektirir) hiçbir zaman etkisi olmadı; bu yüzden hâlâ taşıyan sayfalar aynı görünür.

## Müşterinin gördükleri

- **Liste ve yazışma** yan yana durur; telefonda müşteri birini görür. Her satır yazışmanın kiminle olduğunu, konuyu, en son ne zaman hareket ettiğini ve bir etiketi (örneğin **Yeni yanıt**, **Yanıt bekliyor**, **Cevaplandı** ya da **Kapalı**) gösterir. **Tümü**, **Bayiler** ve **Site yönetimi** süzgeçleri listeyi daraltır.
- **Yeni mesaj:** müşteri **Kime** listesinden rezervasyonlarından birini (bayinin aracının rezervasyonu bayiye, sitenin kendi aracınınki site yönetimine gider) ya da genel bir konuyu seçer. **Kategori** yalnızca genel konuda sorulur. Bir bayinin profilinden ya da araç sayfasından gelen soru daha kısa bir form açar: bayiye ya da site yönetimine **Bayiye soru**, isteğe bağlı **Hangi araç?** listesiyle.
- **Bir yazışmanın içinde** müşteri yanıt yazabilir, **Yöneticiye bildir** ile bildirebilir (yalnız site yönetiminin okuduğu kısa bir not) ve konuşmayı kapatabilir. Kapatılan konuşmaya artık yazılamaz.
- **Karşı tarafın yazdığı telefon numaraları, e-posta adresleri ve bağlantılar**, müşterinin o bayiyle onaylanmış bir rezervasyonu olana kadar gizlenir; "telefon gizlendi" gibi küçük bir etiket neresinin çıkarıldığını gösterir.
- **Sınırlar:** bir mesaj en çok 2.000 karakter olabilir; bir müşteri saatte 5 yeni yazışma açabilir ve 30 mesaj gönderebilir. Aynı araç ya da rezervasyon hakkındaki ikinci soru açık yazışmaya eklenir. Her metin kutusu sınırını gösterir ("En fazla 2.000 karakter.").

## Özellikler

### 📱 Responsive Tasarım
- **Mobil:** Tek sütun düzeni.
- **Tablet (782px altı):** Optimize edilmiş görünüm.
- **Masaüstü:** Liste ve yazışma yan yana.

### 🚀 Performans Odaklı
- **Önbelleğe alınmaz:** ekran tek bir kişinin yazışmalarını gösterir; bu yüzden her ziyarette sunucuda çizilir, HTML olarak hiç önbelleğe alınmaz.
- **Koşullu Yükleme:** Statik dosyalar sadece modülün kullanıldığı sayfalarda yüklenir.

## Geliştirici Notları

- **HTML Yapısı:** Modülün kök öğesi `.rvs-msgs` sınıfını taşır.
- **Özelleştirme:** CSS değişkenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.
- **REST:** müşteri ekranı artık REST yolu kullanmaz; eski `/customer/messages*` yolları kaldırıldı. Bkz. [Mesajlaşma REST](../../08-api/v1/messages-rest-endpoints.md).
- **Kanca:** `mhmrentiva_message_reported`, bir müşteri ya da bayi bir yazışmayı bildirdiğinde çalışır. Bağımsız değişkenleri yazışma kimliği ve bildiren taraftır.

## Bölüm Sonu Özeti
- Account messages, müşterinin kendi mesaj ekranıdır: liste, yazışma, yeni mesaj ve bildirim.
- İletişim bilgileri rezervasyon onaylanana kadar gizli kalır; sınırlar bayileri mesaj yağmurundan korur.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | Gezinmeyi gizle seçeneği düzenleyicilerden kaldırıldı (etkisi yoktu). |
| 01.12.2026 | Pro 6.7.0 | Ekran yeniden yapıldı: liste ve yazışma yan yana, yeni mesaj ve bayiye soru formları, bildirim, sınırlar. `hide_nav` ve `show_thread_preview` parametreleri belgelendi. |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak sıralandı ve görsel yer tutucusu eklendi. |

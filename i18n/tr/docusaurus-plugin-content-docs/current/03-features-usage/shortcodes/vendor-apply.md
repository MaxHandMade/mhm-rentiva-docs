---
title: Vendor application form
description: Vendor application form modülünün kullanım kılavuzu ve teknik detayları.
sidebar_position: 24
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
Bu sayfa, Vendor application form modülü konusunu teknik ve operasyonel açıdan standart bir referans formatında açıklar.
:::

# 🚗 Vendor application form

## İçindekiler
- Kullanım
- Özellikler
- Geliştirici Notları

Vendor application form modülü, MHM Rentiva platformundaki **vendor** süreçlerini yönetmek ve kullanıcılara sunmak için tasarlanmıştır.

## Kullanım

:::tip GÖRSEL GELECEK
Buraya bu modülün frontend (kullanıcı tarafı) görünümünü temsil eden bir ekran görüntüsü eklenecektir.
:::

Bu modülü herhangi bir sayfaya veya yazıya eklemek için aşağıdaki kısa kodu (shortcode) kullanabilirsiniz:

```shortcode
[rentiva_vendor_apply]
```

Gutenberg blok editöründe **"MHM Rentiva -> Vendor application form"** bloğunu seçerek görsel olarak da ekleyebilirsiniz.

### Parametreler

Aşağıdaki parametreler kısa kod içerisinde kullanılabilir:

| Parametre | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| - | - | Bu kısa kod parametre almaz. |


## Özellikler

### 📱 Responsive Tasarım
- **Mobil:** Tek sütun düzeni.
- **Tablet (782px altı):** Optimize edilmiş görünüm.
- **Masaüstü:** Ayarlanan sütun veya genişlikte tam görünüm.

### 🚀 Performans Odaklı
- **Akıllı Önbellek:** Veritabanı sorguları sistem tarafından optimize edilerek önbelleğe alınır.
- **Koşullu Yükleme:** Statik dosyalar sadece modülün kullanıldığı sayfalarda yüklenir.

### 📜 Bayi sözleşmesi

**Bayi sözleşmesini zorunlu kıl** açıkken (**Ayarlar → Bayi Pazar Yeri → Bayi Sözleşmesi**) form, sözleşme metnini ve zorunlu bir onay kutusunu gösterir; kutu işaretlenmeden başvuru gönderilemez. Metin boşsa onun yerine hazır bir şablon gösterilir. Şablon bir başlangıç noktasıdır, hukuki görüş değildir: gözden geçirip işletmenize ve yerel mevzuata göre düzenleyin. Metin `# Başlık`, `**kalın**`, `- madde` ve `---` kabul eder. Bkz. [Bayi başvurusu ve onboarding](/docs/vendor/onboarding).

### 📝 Form bölümleri ve durumlar

Formun bölümleri: **Kişisel Bilgiler** (ad ve e-posta hesaptan gelir; telefon ve şehir sorulur), **Finansal Bilgiler** (**Hesap Sahibi Adı**, **IBAN**, isteğe bağlı **Vergi Dairesi** ve **Vergi Numarası**), **Hakkınızda** (**Kısa Biyografi**), **Gerekli Belgeler** ve sözleşme açıksa **Bayi Sözleşmesi**. IBAN form gönderilirken denetlenir. Aynı form Hesabım'daki **Bayi Ol** sekmesinde de açılır.

Ziyaretçi form yerine şunlardan birini görebilir: giriş istemi (giriş yapmamış); gönderdikten sonra *Başvurunuz inceleniyor.*; **Bayi paneline git** ile birlikte *Bu sitede zaten bayisiniz.*; *Bayi hesabınız askıya alındı.*; yeni başvuruların kapalı olduğunu söyleyen bir not; bayiliğini iptal edip engellediğiniz hesap için **Araçlara göz at** ve **Site yönetimine yaz** ile birlikte *Bu hesap bayi olmak için başvuramaz.* Bkz. [Bayi başvurusu](/docs/vendor/onboarding).

## Geliştirici Notları

- **HTML Yapısı:** Tüm kapsayıcılar `.mhm-rentiva-vendor-apply-wrapper` sınıfı ile başlar.
- **Özelleştirme:** CSS değişkenleri (`--mhm-color-primary` vb.) global `css-variables.css` dosyasından miras alınır.

## Bölüm Sonu Özeti
- Vendor application form sayfası, tekil referans başlıklarıyla standart dokümantasyon yapısına alınmıştır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Form bölümleri ve ziyaretçinin gördüğü durumlar belgelendi. |
| 18.11.2026 | Pro 6.5.0 | Formda gösterilen bayi sözleşmesi ve metin boşken hazır şablon belgelendi. |
| 19.03.2026 | 4.21.0-docs | Sayfa alfabetik olarak sıralandı ve görsel yer tutucusu eklendi. |

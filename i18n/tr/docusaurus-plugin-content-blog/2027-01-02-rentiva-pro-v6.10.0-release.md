---
slug: rentiva-pro-v6.10.0-release
title: "MHM Rentiva Pro 6.10.0 — Araçta ödenen transferler ve her dilde bayi sayfaları"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, multilingual]
date: 2027-01-02T16:00
---


6.10.0 ile transfer araçta ödenebilir ve yolcunun nereden alınacağı sorulur. Bayi sayfaları çok dilli sitenin her dilinde açılır. **Önce Pro'yu, sonra [MHM Rentiva 6.10.0](/blog/rentiva-v6.10.0-release)'ı güncelleyin.** Pro 6.10.0, MHM Rentiva 6.7.0 veya üstünü ister; dil bölümü, araçta ödeme ve ortak sipariş iadesi için MHM Rentiva 6.10.0 gerekir. İki veritabanı adımı kendiliğinden çalışır, verileriniz korunur. Lisanslı siteler Eklentiler ekranında MHM Rentiva Pro'nun altında 6.10.0'ın hazır olduğunu görür; ZIP'i wpalemi.com hesabınızdan indirip yükleyin.

<!--truncate-->

## Transferler

- **Araçta ödeme:** kendi araçlarınızla yapılan transferler için yeni ödeme türü. Ziyaretçi talep gönderir, siz onaylarsınız, yolcu araçta öder. Siz seçene kadar kapalıdır; bayi araçları eskisi gibi ödenir.
- **Yolcunun adresi:** transfer, havaalanı olmayan her uç için adres sorar. Adresi rezervasyon ekranında ve transfer listesinde görürsünüz.
- **Adres önerileri:** kendi Geoapify anahtarınızla, yolcu yazarken adres önerilir. Anahtar ziyaretçinin tarayıcısına, ziyaretçinin IP adresi de Geoapify'a hiç gitmez.
- **Gerçekten alınabilecekleri gösteren arama:** geçmiş saatler ve bakımdaki araçlar çıkmaz, yalnız aralarında güzergâh olan yerler sunulur. Çok araçlı bir sitede yanıt saniyeden kısa sürede gelir.
- **Anlaşılır bagaj bilgisi:** kartlar kaç büyük ve kaç küçük bavul sığdığını yazar. Yolcu sayısı, bagaj ve uçuş numarası sepette, siparişte ve e-postalarında görünür.

Bkz. [Transfer Ayarları](/docs/core-configuration/transfer-settings).

## Bayiler ve diller

- Bayi dizininin ve bayi sayfalarının her dilde bir adresi vardır; dil menüsü aynı bayiye götürür.
- Dil eklentisinin menüsü içindeyken Pro kapalı görünüyordu, çünkü lisans adresteki dili başka bir site sanıyordu. Düzeltildi; bugün lisanslı siteler lisansını korur.
- Pro artık İngilizcenin yanında dokuz dille geliyor: Felemenkçe, Lehçe ve Rusça yeni.

## Rezervasyonlar

- Aynı anda kaydedilen araç değişikliği, uçuş gecikmesi ya da satış artık bir araca iki rezervasyon yazamaz.
- İptal edilen rezervasyon siparişini başka bir bayinin rezervasyonuyla paylaşıyorsa payı kendiliğinden iade edilmez; kararı siz verirsiniz.
- Konum, ziyaretçi için adres, telefon, çalışma saatleri ve harita konumu taşıyabilir. Bkz. [Konumlar](/docs/features-usage/locations).

---

**Nereden alınır?** MHM Rentiva Pro'yu [wpalemi.com](https://wpalemi.com) hesabınızdan indirebilirsiniz. Önceki güncelleme [Pro 6.9.1 sürüm notlarındadır](/blog/rentiva-pro-v6.9.1-release).

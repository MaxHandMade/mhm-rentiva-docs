---
slug: rentiva-pro-v6.8.1-release
title: "MHM Rentiva Pro 6.8.1 — Eksiksiz hesap anonimleştirmesi, bayi defterinde durum adları, çocuk koltuğu notu ve raporlarda tekil/çoğul sayılar"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, reports]
date: 2026-12-15T12:30
---

6.8.1, otomatik hesap temizliğinin hesap anonimleştirmesini eksiksiz ve dürüst yapar, askıya alınmış ya da engellenmiş bayileri bu temizliğin dışında tutar, bayi defterindeki her durumu adıyla gösterir, çocuk koltuğu notunda ters eğik çizgiyi korur ve rapor sayılarında tekil/çoğul biçim kullanır. **Pro bu güncellemede veritabanı adımı çalıştırmaz.** **MHM Rentiva'yı (Lite) da birlikte 6.6.1'e güncelleyin:** Pro 6.8.1, MHM Rentiva 6.6.0 ya da daha yenisini ister. Lisanslı siteler Eklentiler ekranında MHM Rentiva Pro'nun altında "6.8.1 mevcut" satırını görür; ZIP'i wpalemi.com hesabınızdan indirip yükleyin.

<!--truncate-->

## Hesap anonimleştirmesi

- **Dürüst sonuç.** Temizlik, WordPress güncellemeyi reddettiğinde hesabı artık "anonimleştirildi" olarak işaretlemez. Günlüğe "User anonymization failed" yazar ve sonraki temizlikte yeniden dener.
- **Eksiksiz.** Hesabı anonimleştirmek kullanıcı adını (`anonymous_<kimlik>`), e-postayı (`anonymous_<kimlik>@anonymized.invalid`) ve görünen adı ("Anonymous User") değiştirir. Profili (ad, soyad, takma ad, açıklama, web sitesi), MHM Rentiva telefon ve adresini, WooCommerce fatura ve teslimat alanlarını ve kayıtlı ödeme kartlarını, uygulama parolalarını, oturumları ve kalıcı sepeti siler, parolayı değiştirir. Eski adrese "e-postanız değişti" postası gitmez; "bana e-posta gönderme" tercihi korunur.
- **Multisite.** Yalnızca bu siteye üye olan ve süper yönetici olmayan hesap anonimleştirilir.
- **Tutulan hesaplar günlükte.** Yasal saklama nedeniyle tutulan hesap varsayılan günlük düzeyinde görünür ("User retained…", kullanıcı başına günde bir).
- **Bayiler kalır.** Askıya alınmış ya da engellenmiş bayi hesabı (rolü müşteriye dönmüş olsa bile) temizlikte ne silinir ne anonimleştirilir; bayi kaydı yasal saklamadadır.

Bkz. [Gizlilik ve kişisel veriler](/docs/features-usage/privacy-personal-data).

## Bayiler, ek hizmetler ve raporlar

- **Bayi defteri.** Her durum çevrilmiş adı ve tonuyla görünür; tutulan kayıt **Beklemede** olarak okunur.
- **Çocuk koltuğu notu.** Ek hizmetin notu kaydedilirken ters eğik çizgiyi korur.
- **Rapor sayıları.** Adın önündeki sayılar (gün, rezervasyon, araç) ve bayi raporunun en az uzunluk iletisi paketteki her dilde tekil/çoğul biçim kullanır.
- **İspanyolca.** "Transfer" (araç transfer hizmeti) artık "Traslado"; banka havalesi ifadeleri değişmedi.

---

**Nereden alınır.** MHM Rentiva Pro [wpalemi.com](https://wpalemi.com) hesabınızda. Bir önceki güncelleme [Pro 6.8.0 sürüm notlarında](/blog/rentiva-pro-v6.8.0-release).

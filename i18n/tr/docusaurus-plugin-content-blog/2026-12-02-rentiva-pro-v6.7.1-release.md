---
slug: rentiva-pro-v6.7.1-release
title: "MHM Rentiva Pro 6.7.1 — Onaylanan bayilere profil adresi, araç kartlarında bayi ve iadeleri ayrı satırda gösteren ödeme makbuzları"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, license]
date: 2026-12-02T12:30
---

6.7.1, bayi pazaryeri için küçük bir güncelleme. Onayladığınız bir bayi artık profil adresini alıyor; böylece dizindeki kartı bayinin sayfasına bağlanıyor. Onaylı bir bayi, kullanıcı profilini kaydettiğinizde bayi rolünü koruyor. Kiralık araç kartlarında bayi görünüyor ve ödeme makbuzu müşteri iadelerini kendi satırında gösteriyor. **Önce MHM Rentiva'yı (Lite) 6.5.1'e güncelleyin, sonra Pro'yu:** eski bir Lite ile birlikte Pro 6.7.1 bir uyarıyla kendini kapatır. Pro bu güncellemede veritabanı adımı çalıştırmaz. Lisanslı sitelerde Eklentiler ekranında MHM Rentiva Pro'nun altında "6.7.1 mevcut" satırı görünür; ZIP'i wpalemi.com hesabınızdan indirip yükleyin.

<!--truncate-->

## Bayiler

- **Bir bayiyi onaylamak ona profil adresini verir;** böylece dizindeki bayi kartı bayinin sayfasına bağlanır.
- **Onaylı ya da askıdan çıkarılmış bir bayi,** bir yönetici kullanıcı profilini kaydettiğinde bayi rolünü korur.
- **Kiralık araç kartlarında bayi görünür:** **Bayi** etiketi, bağlantı olarak bayinin adı ve puanı.
- **Bayi defteri:** **Durum** sütunu çevrildi.
- **Bayi başvuru ekranı:** **Sözleşme kabul edildi** zamanı sitenin saat diliminde gösterilir.
- **"Bayi komisyonları kaydedilmiyor" uyarısı** bayisi olmayan sitede gizlenir.

## Ödeme makbuzları

- **Müşteri iadeleri ayrı bir "Dönem iadeleri" satırıdır,** artık ceza sayılmaz. Daha önce düzenlenmiş makbuzlarda her iade bir kez görünür. Toplamlar değişmez.

## Konumlar

- **Konumlar > Son transfer** son transfer rezervasyonunun tarihini gösterir.

## Lisans

- **Etkinleştirme sırasındaki site denetimi** yalnızca site karmasıyla yanıt verir. `MHM_RENTIVA_LICENSE_PING_SECRET` sabiti artık okunmaz; onu `wp-config.php` dosyasından kaldırabilirsiniz.

## Düzenleyiciler

- **Mesajlar:** **Gezinmeyi gizle** seçeneği düzenleyicilerden kaldırıldı. Etkisi yoktu; mevcut sayfalar değişmez.

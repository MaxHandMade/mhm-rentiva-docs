---
slug: rentiva-pro-v6.9.0-release
title: "MHM Rentiva Pro 6.9.0 — Araca özel dönem fiyatı ve dönem için en az gün"
authors: [maxhandmade]
tags: [release, rentiva, pro, pricing]
date: 2026-12-23T12:30
---

6.9.0, MHM Rentiva 6.7.0'ın fiyat takvimi üzerine kurulur: tek bir aracın bir sezonda ya da özel dönemde kendi fiyatı olabilir, bir dönem en az kiralama günü isteyebilir. **Önce MHM Rentiva'yı (Lite) 6.7.0'a, sonra Pro'yu güncelleyin:** daha eski bir Lite'ın yanında Pro 6.9.0 bir bildirimle kendini kapatır. Pro bu güncellemede veritabanı adımı çalıştırmaz. Lisanslı siteler Eklentiler ekranında MHM Rentiva Pro'nun altında 6.9.0'ın hazır olduğunu görür; ZIP'i wpalemi.com hesabınızdan indirip yükleyin.

<!--truncate-->

## Araca özel dönem fiyatı

Araç düzenleme ekranında yeni bir **Dönem fiyatları** kutusu var. Araç her sezon ve yaklaşan özel dönem için genel kuralı izler, kendi çarpanını (0,1–100) ya da sabit bir günlük fiyat alır. Siz yazarken bir günün sonucu gösterilir.

![Bir aracın Dönem fiyatları kutusu: Yaz için sabit günlük fiyat, Yılbaşı için farklı çarpan](/img/docs/screens/pricing-calendar-vehicle-periods-tr.webp)

Örnek: günlüğü 1.950 ₺ olan bir aracın Yaz için sabit fiyatı 2.800 ₺ ise Temmuz'da beş gün 14.000 ₺ tutar. Sabit fiyatta haftanın günü çarpanı uygulanmaz; aracın kendi günlük fiyatı girilmiş olmalıdır.

## Dönem için en az gün

Sezon ve özel dönem formlarında **En az gün** alanı var. Ücretli en az bir günü döneme düşen kiralama o kadar gün olmalıdır; birden çok döneme değiyorsa en yükseği geçerlidir. Yaz için 3 gün girildiyse Temmuz'da iki günlük kiralama reddedilir.

İkisi de yalnızca takvimde sezon fiyatları açıkken uygulanır. Bkz. [Pro: dönemde en az gün ve araca özel dönem fiyatı](/docs/features-usage/pricing-calendar#pro).

## Araç değişimi

Yeni araç, eskisinin karşıladığı minimum ya da maksimum kiralama gününü bozuyorsa değişim reddedilir. İleti, personelin kural dışı kaydedebildiği rezervasyon düzenleme ekranını gösterir. Transferler muaftır.

---

**Nereden alınır?** MHM Rentiva Pro'yu [wpalemi.com](https://wpalemi.com) hesabınızdan indirebilirsiniz. Önceki güncelleme [Pro 6.8.1 sürüm notlarındadır](/blog/rentiva-pro-v6.8.1-release).

---
slug: rentiva-pro-v6.9.1-release
title: "MHM Rentiva Pro 6.9.1 — Teslimde ödemeye hazır raporlar ve satırlarını koruyan metinler"
authors: [maxhandmade]
tags: [release, rentiva, pro, reports]
date: 2026-12-29T12:00
---


6.9.1, Pro'yu [MHM Rentiva 6.9.0](/blog/rentiva-v6.9.0-release)'ın **Teslimde ödeme** türüne hazırlar. **Bu ödeme türünü açmadan önce Pro'yu güncelleyin.** Pro 6.9.1, MHM Rentiva 6.7.0 veya üstünü ister; ikisini istediğiniz sırayla güncelleyebilirsiniz. Veritabanı adımı çalışmaz. Lisanslı siteler Eklentiler ekranında MHM Rentiva Pro'nun altında 6.9.1'in hazır olduğunu görür; ZIP'i wpalemi.com hesabınızdan indirip yükleyin.

<!--truncate-->

## Gelir, para alınınca sayılır

Raporlar, müşteri tutarları ve bayi hareketleri, teslimde ödenen rezervasyonu talep onaylanınca değil, **ödemesi işaretlenince** gelir sayar. Öteki rezervasyonlar eskisi gibi sayılır.

**Teslimde ödeme** ayarı artık bayi araçlarının ve transferlerin her zamanki gibi ödendiğini de yazar. Bkz. [Teslimde ödeme](/docs/core-configuration/payments#pay-at-pickup).

## Metinleriniz satırlarını korur

Bayi sözleşmesi, hakediş makbuzundaki şirket adresi ve makbuzun alt notu, bütün ayarlar birlikte kaydedildiğinde (örneğin kurulum sihirbazında) satır sonlarını artık kaybetmez. Bir metniniz daha önce tek uzun satıra dönüştüyse satır sonlarını yeniden ekleyip kaydedin.

## PHP 8.2

Pro artık, 6.7.1'den beri MHM Rentiva'nın da istediği gibi PHP 8.2 veya üstünü ister.

---

**Nereden alınır?** MHM Rentiva Pro'yu [wpalemi.com](https://wpalemi.com) hesabınızdan indirebilirsiniz. Önceki güncelleme [Pro 6.9.0 sürüm notlarındadır](/blog/rentiva-pro-v6.9.0-release).

---
slug: rentiva-pro-v6.8.0-release
title: "MHM Rentiva Pro 6.8.0 — Kiralama belgelerinde bayi araçları ve saklama süresi boyunca tutulan kayıtlar"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, documents, privacy]
date: 2026-12-14T12:30
---

6.8.0, MHM Rentiva 6.6.0'ın kiralama belgeleri ve saklama süresiyle birlikte çalışır. Bir bayinin aracına ait belgeler sitenizi aracı platform olarak anar ve bayiyi araç sahibi olarak taşır; kişisel veri silme, çöp boşaltma ve otomatik hesap temizliği ise bir rezervasyona ait olanı ayarladığınız saklama süresi boyunca tutar. **Önce MHM Rentiva'yı (Lite) 6.6.0'a, sonra Pro'yu güncelleyin:** daha eski bir Lite'ın yanında Pro 6.8.0 bir bildirimle kendini kapatır. Pro bu güncellemede veritabanı adımı çalıştırmaz. Lisanslı sitelerde Eklentiler ekranında MHM Rentiva Pro'nun altında "6.8.0 mevcut" satırı görünür; ZIP'i wpalemi.com hesabınızdan indirip yükleyin.

<!--truncate-->

## Kiralama belgelerinde bayi araçları

Rezervasyonu yapılan araç bir bayiye aitse belgeleri (kiralama sözleşmesi ile teslim ve iade tutanakları) yine sitenizin işletme bilgilerini taşır, ancak artık **Aracı platform** başlığı altında; ayrıca bayinin bilgilerini içeren bir **Araç sahibi** satırı ekler: hesap sahibinin adı (ya da görünen ad), şehir ve 10 haneli vergi numarasıyla vergi dairesi. 11 haneli bir numara kişisel kimlik numarasıdır ve kiracının belgesine asla girmez. Her öğe en fazla 120 karakterlik düz bir satırdır ve belge mühürlendiğinde sabitlenir. Bilgiler bayinin kendi beyanıdır ve doğrulanmaz.

Personel, rezervasyonun **Belgeler** kutusunda bir bildirim görür: "Bu araç bir bayiye ait. Belgelerindeki işletme bilgileri sitenin kendi bilgileridir." Bayisi olmayan siteler bir değişiklik görmez ve lisans bittikten sonra da çalışmayı sürdürür. Bkz. [Bayi yönetimi](/docs/vendor/vendor-management) ve [Kiralama Belgeleri](/docs/features-usage/rental-documents).

## Ayarladığınız saklama süresi boyunca tutulur

- **Kişisel veri silme**, saklama süresi içindeki bir rezervasyonun mesaj dizilerini tutar ve tutulan olarak bildirir: "N mesaj dizisi, bağlı rezervasyonların saklama süresi bitene kadar tutulur." Sürenin ardından yapılan yeni bir talep onları siler. Rezervasyonu denetlenemeyen bir dizi de silinmez ve bu şekilde bildirilir.
- **WordPress'in otomatik çöp boşaltması**, rezervasyonu saklama süresi içinde olan çöpteki bir yazışmayı tutar; süre bitince kaldırılır. Elle kalıcı olarak silmek yine çalışır.
- **Otomatik hesap temizliği**, rezervasyonu saklama süresi içinde olan ya da rezervasyonları okunamayan bir hesabı ne siler ne anonimleştirir.

Bkz. [Mesajlar](/docs/features-usage/messages) ve [Gizlilik ve Kişisel Veriler](/docs/features-usage/privacy-personal-data).

## Ad

Kullanıcıya görünen metinler ürünü tam adıyla, MHM Rentiva olarak anar: lisans bildirimleri, bayi ekranları ve bayi rolü. "Rentiva Vendor" adıyla oluşturulmuş bir bayi rolü bir kez yeniden adlandırılır.

---

**Nereden alınır.** MHM Rentiva Pro [wpalemi.com](https://wpalemi.com) hesabınızda. Bir önceki güncelleme [Pro 6.7.2 sürüm notlarında](/blog/rentiva-pro-v6.7.2-release).

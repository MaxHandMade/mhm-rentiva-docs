---
slug: rentiva-pro-v6.7.2-release
title: "MHM Rentiva Pro 6.7.2 — Lisans düşmüşken de kaydedilen bayi komisyonları, bayisinde kalan ödenmiş rezervasyonlar, e-posta ve rapor düzeltmeleri"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, reports]
date: 2026-12-03T12:30
---

6.7.2 bayinin hesabını eksiksiz tutar. Lisansın süresi dolmuşken ya da lisans yenilenirken de komisyonlar kaydedilir, ödenmiş bir rezervasyon bayisinde kalır ve İşleniyor'a geri alınan kapıda ödeme siparişinin komisyonu bekletilir. Pro'nun kayıtlı e-postaları etiket değerlerini düz metin olarak basar, müşteri raporu da her müşteriyi sayar. **Önce MHM Rentiva'yı (Lite) 6.5.2'ye, sonra Pro'yu güncelleyin:** daha eski bir Lite'ın yanında Pro 6.7.2 bir bildirimle kendini kapatır. Pro bu güncellemede veritabanı adımı çalıştırmaz. Lisanslı sitelerde Eklentiler ekranında MHM Rentiva Pro'nun altında "6.7.2 mevcut" satırı görünür; ZIP'i wpalemi.com hesabınızdan indirip yükleyin.

<!--truncate-->

## Bayi komisyonları

- **Lisans düşmüşken de kaydedilir.** Pro etkin olduğu sürece krediler, iadeler ve bekletmeler, lisansın süresi dolmuş ya da yenilenmekte olsa da yazılır; böylece lisansı yenilediğinizde bayinin kazancı eksiksizdir. Ödemeler (ödeme talepleri, ekstreler, bakiyenin serbest kalması, bayi paneli) yine lisans ister. Pro devre dışıyken ödenen siparişler kaydedilmez.
- **Kalan tutar çevrimiçi kalır:** lisans düşmüşken bayinin aracı kalan tutarı lisanslıyken olduğu gibi çevrimiçi alır.
- **Ödenmiş rezervasyon bayisinde kalır.** Para işlenmiş bir rezervasyon aynı bayinin diğer araçlarına taşınabilir, başka bir bayinin aracına taşınamaz: "Ödemesi alınmış bir rezervasyon başka bir bayinin aracına taşınamaz. İptal edip yeni bir rezervasyon oluşturun." MHM Rentiva 6.5.2 gerektirir.
- **İşleniyor'a geri alınan kapıda ödeme.** Tamamlandı'dan İşleniyor'a geri alınan siparişin bayi komisyonu bekletilir; sipariş notu komisyonu yalnızca ödeme alındıktan sonra serbest bırakmanızı söyler. Sipariş yeniden tamamlanınca komisyon serbest kalır.
- **Bayi paneli:** bekleyen komisyon ödemeden 7 gün sonra serbest kalır; panel önceden kiralama bitince serbest kalacağını söylüyordu.

## Güvenlik

- **Pro'nun kayıtlı e-posta gövdeleri** (bayi, mesaj, ödeme ve araç e-postaları) müşteri adı ya da mesaj gibi etiket değerlerini düz metin olarak basar. MHM Rentiva 6.5.2 gerektirir.

## Bayiler, raporlar ve Lisans sayfası

- **Bayi avatarları:** baş harf avatarı `uploads/mhm-rentiva-avatars/` altında gerçek bir dosyadır. Oturum açmış bayinin başlıktaki avatarı artık kırık görünmez, bayi vitrininin yapısal verisi de görsel olarak `data:` adresi taşımaz.
- **Müşteri raporu:** 100'den fazla müşterisi olan sitede toplamlar, gruplar ve yeni / yeniden kiralayan sayıları dönemin tüm müşterilerini kapsar. Liste ilk 50 müşteriyi gösterir.
- **Lisans sayfası:** **Bu sitede devre dışı bırak** açılınca taşıma kartının metni artık sıkışmaz; onay metnin altında açılır.

## Geliştiriciler için

- **Süzgeç** `mhmrentiva_pro_unpaid_processing_methods( array $methods, WC_Order $order )`: **İşleniyor** durumunun paranın henüz alınmadığı anlamına geldiği ödeme yöntemleri (varsayılan `cod`). Yukarıdaki kapıda ödeme kurallarını izlerler.
- **Kaldırıldı:** `[rentiva_vendor_bookings]` kısa kodunun kullanılmayan `hide_nav` özniteliği. Onu kullanan sayfalar eskisi gibi görünür.

---

**Nereden alınır.** MHM Rentiva Pro [wpalemi.com](https://wpalemi.com) hesabınızda. Bir önceki güncelleme [Pro 6.7.1 sürüm notlarında](/blog/rentiva-pro-v6.7.1-release).

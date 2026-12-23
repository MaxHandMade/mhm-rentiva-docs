---
id: pricing-calendar
title: "Fiyat Takvimi"
sidebar_label: "Fiyat Takvimi"
sidebar_position: 5.5
slug: /features-usage/pricing-calendar
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Fiyat takvimi, bir aracın her gün kaça kiralanacağını belirler. Sezonlar, tek seferlik tarihler ve haftanın günü farkları tek sayfada ayarlanır; ön izleme, kaydetmeden önce sonucu gösterir. **MHM Rentiva > Fiyat takvimi** altından açılır.

MHM Rentiva'ya 6.7.0 sürümüyle geldi. İki seçeneği, dönem başına en az gün ve araca özel dönem fiyatı, [MHM Rentiva Pro](#pro) ister.

Dört sezon ve iki özel dönemle ekranın görünümü. Ön izleme, her günü hangi kuralın fiyatladığını gösterir (büyütmek için görsele tıklayın):

[![Fiyat takvimi ekranı: on iki aylık ön izleme, bir güne bakma, sezonlar, özel dönemler ve haftanın günü çarpanları](/img/docs/screens/pricing-calendar-tr.webp)](/img/docs/screens/pricing-calendar-tr.webp)

---

## Bir günün fiyatı nasıl hesaplanır

Kiralamanın her günü ayrı fiyatlanır, sonra günler toplanır:

1. Aracın günlük fiyatı × **Temel fiyat çarpanı**.
2. × günün içinde olduğu **özel dönemin** çarpanı; özel dönem yoksa **sezonun** çarpanı; ikisi de yoksa 1,00.
3. × **haftanın gününün** çarpanı.

**Örnek.** Araç günlük 1.000 ₺, Yaz çarpanı 1,30, Cumartesi çarpanı 1,20. Temmuz'da bir Cumartesi 1.000 × 1,30 × 1,20 = **1.560 ₺** olur. O Cumartesi 1,50 çarpanlı bir özel dönemin de içindeyse özel dönem sezonun yerine geçer: 1.000 × 1,50 × 1,20 = 1.800 ₺.

Bir sezondan ötekine geçen kiralamada her gün kendi kuralıyla fiyatlanır. Kapora ve kalan tutar bu toplamdan hesaplanır.

---

## Sezonlar

Sezonlar her yıl tekrarlanır ve istediğiniz günde başlayıp biter. **Sezon ekle**'ye tıklayın; ad, başlangıç, bitiş (bitiş günü dahildir) ve çarpan girin, sonra **Değişiklikleri uygula** deyin.

- Sezon yılbaşını aşabilir: örneğin 1 Aralık – 28 Şubat.
- Sezonlar birbiriyle çakışamaz.
- Hiçbir sezona girmeyen günlerde araçlar günlük fiyatından kiralanır.

Sezonların listesi:

![Sezon tablosu: tarihleri, çarpanı, etkisi ve en az günüyle İlkbahar, Yaz, Sonbahar ve Kış](/img/docs/screens/pricing-calendar-seasons-tr.webp)

Bir sezonun formu. **En az gün** alanı Pro ister:

![Yaz sezonunun formu: ad, başlangıç, bitiş, çarpan ve en az gün](/img/docs/screens/pricing-calendar-season-form-tr.webp)

## Özel dönemler

Özel dönemin tarihleri tek seferliktir: bayram, fuar, yılbaşı. O günlerde sezonun yerine geçer; haftanın günü çarpanı yine üstüne biner. Özel dönemler birbiriyle çakışamaz. Tarihi geçen dönem listede **Geçti** olarak kalır ve artık hiçbir fiyatı etkilemez.

## Haftanın günleri ve temel fiyat çarpanı

- **Haftanın günleri:** her gün için ayrı çarpan. 1,00 değişiklik yok demektir. Eski hafta sonu çarpanı artık Cumartesi ve Pazar günlerinde.
- **Temel fiyat çarpanı:** önce ve bütün araçlara uygulanır. 1,00 fiyatları olduğu gibi bırakır, 1,10 hepsini %10 artırır.

## Sezon fiyatlarını açma ve kapatma

**Sezon ve özel dönem fiyatlarını uygula** kutusu sezonları ve özel dönemleri silmeden açar ya da kapatır. Temel çarpan ve haftanın günü çarpanları her zaman uygulanır.

---

## Kaydetmeden önce kontrol edin

- **Ön izleme** on iki ayı ve her günü hangi kuralın fiyatladığını gösterir; henüz kaydetmediğiniz değişiklikler de dahildir.
- **Bir güne bak**, tek bir tarih ve örnek bir günlük fiyat için hesabı gösterir.
- **Değişiklikleri kaydet**'e tıklayana kadar müşterileriniz hiçbir şey görmez. Açık bir dönem formu varsa önce uygulayın ya da iptal edin.
- Siz çalışırken takvimi başkası kaydettiyse kaydınız reddedilir; böylece kimse ötekinin değişikliğini ezmez. **Değişiklikleri at ve yeniden yükle** onun sürümünü açar.

Burada 17 Temmuz 2027 Cumartesi gününe bakılıyor: 1.000 × Yaz 1,30 × Cumartesi 1,20 = 1.560.

![Her sezonu ayrı renkle gösteren on iki aylık ön izleme ve Bir güne bak: 17 Temmuz 2027 günü 1.560 ₺](/img/docs/screens/pricing-calendar-preview-tr.webp)

---

## Müşteri ne görür

- Tarih seçilmemiş araç kartları taban fiyatı gösterir. Tarihli arama, rezervasyon formu ve sepet o günlerin gerçek fiyatını gösterir.
- Sepetteki araç güncel takvimi izler. Toplam değiştiyse ödeme sayfası yeni toplamı gösterir ve müşteriden bir kez daha onay ister.
- Eklentinin önbelleği yüzünden sayfalar kayıttan sonra en çok beş dakika eski fiyatı gösterebilir. Kendi sayfa önbelleğiniz daha uzun tutabilir; fiyat değişikliğinden sonra temizleyin.
- **Mevcut rezervasyonların fiyatı değişmez.** Bir rezervasyon ancak aracını, tarihlerini ya da hizmetlerini değiştirdiğinizde yeniden fiyatlanır.

Örnek: günlüğü 1.950 ₺ olan araç, 15 Temmuz Perşembe'den 19 Temmuz Pazartesi'ye kiralanıyor. Yaz fiyatıyla (× 1,30) dört gün 10.140 ₺ tutar; Cumartesi ve Pazar (× 1,20) için **Gün farkı** satırına 1.014 ₺ eklenir:

![Rezervasyon formunun özeti: 4 günlük kiralama, gün farkı, toplam ve kapora](/img/docs/screens/pricing-calendar-customer-price-tr.webp)

---

## Pro: dönemde en az gün ve araca özel dönem fiyatı {#pro}

Bu ikisi MHM Rentiva Pro 6.9.0 ve MHM Rentiva 6.7.0 ister.

**Dönemin en az günü.** Sezon ve özel dönem formlarında **En az gün** alanı vardır. Kiralamanın ücretli bir günü bile döneme düşerse uygulanır. Kiralama birden çok döneme değiyorsa en büyüğü geçerlidir. Boş bırakırsanız ayarlardaki genel en az gün kullanılır. Örnek: Yaz için 3 gün girildiyse Temmuz'da iki günlük kiralama reddedilir.

Yaz için en az 3 gün istenirken iki gün seçen müşterinin gördüğü ileti:

![Rezervasyon formu Temmuz'da iki günlük kiralamayı reddediyor: minimum kiralama süresi 3 gün](/img/docs/screens/pricing-calendar-min-days-tr.webp)

**Tek aracın dönem fiyatları.** Aracı düzenleyin ve **Dönem fiyatları** kutusunu bulun. Her dönem için seçin:

| Seçim | Ne yapar |
| --- | --- |
| **Genel kuralı kullan** | Fiyat takvimindeki çarpan. |
| **Farklı çarpan** | Yalnız bu araç için çarpan, 0,1 ile 100 arası. |
| **Sabit günlük fiyat** | Günlük bu fiyat. Haftanın günü çarpanı uygulanmaz. Aracın kendi günlük fiyatı girilmiş olmalıdır. |

Örnek: araç günlük 1.950 ₺ ve Yaz için sabit fiyatı 2.800 ₺. Temmuz'da beş gün 14.000 ₺ tutar.

Yaz için sabit fiyat, Yılbaşı için farklı çarpan girilmiş kutu. **Bir günü** sütunu, siz yazarken sonucu gösterir:

![Bir aracın Dönem fiyatları kutusu: Yaz için sabit günlük fiyat, Yılbaşı için farklı çarpan](/img/docs/screens/pricing-calendar-vehicle-periods-tr.webp)

Bir dönemi sildiğinizde araçlardaki satırları da kalkar. Sezon fiyatları kapalıyken iki seçenek de uygulanmaz.

---

## 6.6'dan güncelledikten sonra

Eski sezon ve hafta sonu ayarlarınız takvime kendiliğinden taşınır, fiyatlar aynı kalır. İki durumu bilmekte yarar var:

- Sunucunuzla siteniz farklı saat dilimindeyse ayın ilk ya da son günleri eskiden yanlış ayın çarpanıyla fiyatlanabiliyordu. Takvim doğrudan rezervasyon tarihini kullanır; bu yüzden o günlerin fiyatı değişip doğrusuna gelebilir. Sitenizi ilgilendiriyorsa bir bildirim bunu söyler.
- Bir geliştirici 0,1 ile 100 dışında bir temel çarpan yazdıysa değer en yakın sınıra çekilir.

6.6'ya geri dönüp sezon ayarlarını orada değiştirir ve sonra yeniden güncellerseniz ilk güncellemedeki takvim korunur.

---

## Fiyatlar hesaplanamıyorsa

| İleti | Ne yapmalı |
| --- | --- |
| "Fiyat takvimi okunamıyor, bu yüzden fiyatlar hesaplanamıyor ve rezervasyonlar durduruldu." | Fiyat takvimini açın, değerleri kontrol edin, sezonlarınızı yeniden girip kaydedin. Kaydetmek takvimi onarır. |
| "Fiyat takvimi bulunamadı, bu yüzden standart fiyatlar geçerli." | Fiyat takvimini açıp bir kez kaydedin. |
| "Fiyatlar şu anda hesaplanamıyor. Lütfen tekrar deneyin." (müşteri görür) | Çoğu zaman kısa bir veritabanı sorunudur. Sürüyorsa yönetim panelinde yukarıdaki iki iletiye bakın. |

---

## Geliştiriciler için

- `mhmrentiva_pricing_rule_for_date` ( $rule, $vehicle_id, $date, $context ) filtresi: bir aracın bir günkü kuralını değiştirir.
- `mhmrentiva_min_rental_days` ( $min, $vehicle_id, $start_ts, $end_ts, $context ) filtresi: en az gün sayısını değiştirir.
- REST, yalnız yöneticiler: `GET` ve `PUT mhm-rentiva/v1/pricing-calendar`, `POST mhm-rentiva/v1/pricing-calendar/preview`.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Sayfa oluşturuldu. |

---
id: vehicle-management
title: Araç Yönetimi (Ayarlar)
sidebar_label: Araç Yönetimi
sidebar_position: 2
slug: /core-configuration/vehicle-management
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Araç Yönetimi sekmesi filonuzun rezervasyon kurallarını tutar: bir araç ne kadar süreyle, ne kadar önceden ve nereden kiralanabilir. **MHM Rentiva > Ayarlar > Araç Yönetimi** altından ulaşılır.

---

## 💰 Fiyatlar Fiyat takviminde

6.7.0'dan beri bu sekmede fiyat alanı yoktur. Temel fiyat çarpanı, haftanın günü çarpanları (eski hafta sonu çarpanı), sezonlar ve özel dönemler tek sayfadadır: [Fiyat takvimi](../03-features-usage/pricing-calendar.md). Eski değerleriniz güncellemeyle oraya taşındı, fiyatlar değişmedi.

Vergiler WooCommerce'ten gelir (**WooCommerce > Ayarlar > Vergi**).

---

## 📅 Araç Kullanılabilirlik Ayarları

Müşterilerin araçları hangi sürelerle ve hangi şartlarda kiralayabileceğine dair kurallar burada belirlenir.

- **Minimum / Maksimum Kiralama:** Araçların en az ve en fazla kaç gün için kiralanabileceği (Varsayılan: 1 - 30 Gün). Kural rezervasyon formunda, sepette ve ödemede, elle rezervasyonda ve rezervasyon düzenlerken denetlenir. Personel istisna yapabilir, bkz. [Rezervasyonlar](../03-features-usage/bookings.md).
- **Önceden rezervasyon gün sayısı:** Müşterilerin bugünden itibaren ne kadar ileriye rezervasyon yapabileceği (örn. 365 gün).
- **Aynı gün rezervasyona izin ver:** İşaretliyse müşteriler bugün için de rezervasyon talebi oluşturabilir (acil kiralama).
- **Default Rental Location (Varsayılan Lokasyon):** Eğer bir aracın veya aracın sahibinin (vendor) özel bir lokasyonu tanımlanmamışsa, sistem bu "Kurtarıcı (Fallback)" lokasyonu kullanır.

**Önceden rezervasyon gün sayısı** ve **Aynı gün rezervasyona izin ver** 6.8.0'dan itibaren yalnız takvimde değil sunucuda da denetlenir: rezervasyon formunda, fiyatta, müsaitlik yanıtlarında (REST dahil), aramada, sepette ve ödemede. Tarihi artık kabul edilmeyecek duruma gelene kadar sepette bekleyen kiralama bir iletiyle sepetten çıkarılır. Zamanında yapılmış ve tarihlerini hâlâ tutan bir rezervasyon yine ödenebilir. Transferler etkilenmez.

Personelinizin rezervasyon ekranından girdiği kayda sınır **uygulanmaz**. Herkese açık rezervasyon formunu kullanan site yöneticisine, her ziyaretçiye olduğu gibi sınır uygulanır.

---

### Bölüm Özeti
- Fiyatları [Fiyat takviminde](../03-features-usage/pricing-calendar.md) ayarlayın.
- **Kullanılabilirlik Limitleri** ile operasyonel sınırlarınızı (min/max gün) çizin.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Aynı gün ve ileri rezervasyon kuralları bütün müşteri yollarında sunucuda da denetleniyor. |
| 23.12.2026 | 6.7.0 | Fiyat alanları Fiyat takvimine taşındı; kiralama günü sınırları her yolda denetleniyor. |
| 19.03.2026 | 4.21.2 | Araç Yönetimi (Ayarlar) dökümanı panel ekran görüntüsü ve kod analizine göre oluşturuldu. |

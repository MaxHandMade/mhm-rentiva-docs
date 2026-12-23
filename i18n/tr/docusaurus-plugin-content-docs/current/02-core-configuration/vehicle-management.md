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
- **Önceden Rezervasyon Günleri:** Müşterilerin bugünden itibaren ne kadar ileriye yönelik rezervasyon yapabileceği (Örn: 365 Gün).
- **Aynı Gün Rezervasyona İzin Ver:** İşaretlendiğinde, müşteriler içinde bulunulan gün için (acil kiralama) rezervasyon talebi oluşturabilirler.
- **Default Rental Location (Varsayılan Lokasyon):** Eğer bir aracın veya aracın sahibinin (vendor) özel bir lokasyonu tanımlanmamışsa, sistem bu "Kurtarıcı (Fallback)" lokasyonu kullanır.

---

### Bölüm Özeti
- Fiyatları [Fiyat takviminde](../03-features-usage/pricing-calendar.md) ayarlayın.
- **Kullanılabilirlik Limitleri** ile operasyonel sınırlarınızı (min/max gün) çizin.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 | Fiyat alanları Fiyat takvimine taşındı; kiralama günü sınırları her yolda denetleniyor. |
| 19.03.2026 | 4.21.2 | Araç Yönetimi (Ayarlar) dökümanı panel ekran görüntüsü ve kod analizine göre oluşturuldu. |

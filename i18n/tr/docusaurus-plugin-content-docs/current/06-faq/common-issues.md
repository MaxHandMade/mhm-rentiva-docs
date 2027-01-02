---
id: common-issues
title: Yaygın Sorunlar ve Çözümleri
sidebar_label: Yaygın Sorunlar
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, MHM Rentiva kullanıcılarının ve yöneticilerinin karşılaşabileceği en yaygın teknik/operasyonel sorunları ve bunların hızlı çözüm yollarını içerir.
:::

# 🛠️ Yaygın Sorunlar ve Çözümleri

Aşağıdaki başlıklar, destek taleplerinde en sık karşılaşılan senaryolara göre düzenlenmiştir.

---

## 📅 1. Rezervasyon ve Takvim Sorunları

### Rezervasyon kaydı oluşuyor ama takvimde görünmüyor?
- **Neden:** Takvim `pending` (beklemede), `confirmed`, `in_progress` ve `completed` statüsündeki rezervasyonları gösterir. İptal edilmiş, iade edilmiş ya da gelmedi olarak işaretlenmiş rezervasyon ile çöpteki rezervasyon gösterilmez.
- **Çözüm:** Rezervasyon listesinden statüyü kontrol edin. Rezervasyon takvimi doldurmalıysa yeniden açın ya da çöpten geri yükleyin.

### "Selected dates are not available" hatası alıyorum?
- **Neden:** İlgili günlerde başka bir onaylı rezervasyon var veya araç "Bakım" modunda.
- **Çözüm:** `Vehicle Settings > Availability` sekmesinden özel kısıtlamaları veya `Util::has_overlap()` çakışmalarını kontrol edin.

### Ziyaretçiler "Fiyatlar şu anda hesaplanamıyor. Lütfen tekrar deneyin." iletisini görüyor?
- **Neden:** Fiyat takvimi okunamadı. Yanlış fiyat göstermek yerine fiyat gösterilmez ve rezervasyon alınmaz.
- **Çözüm:** Çoğunlukla kısa süreli bir veritabanı sorunudur ve kendiliğinden geçer. Sürerse **MHM Rentiva > Fiyat takvimi** ekranını açın, değerleri kontrol edip **Değişiklikleri kaydet**'e basın; kaydetmek takvimi onarır. Bkz. [Fiyat takvimi](../03-features-usage/pricing-calendar.md).

### Rezervasyon gün sayısı yüzünden reddediliyor?
- **Neden:** Kiralama, **Ayarlar > Araç yönetimi** altındaki sınırlardan kısa ya da uzun; veya fiyat takvimindeki bir dönemin en az gününden kısa (Pro).
- **Çözüm:** Sınırları değiştirin ya da rezervasyonu kendiniz girip **Kiralama kuralları dışında kaydet** kutusunu işaretleyin. Bkz. [Kiralama günü sınırları](../03-features-usage/bookings.md#rental-day-limits).

---

## 💳 2. Ödeme ve WooCommerce Entegrasyonu

### Ödeme başarılı ancak rezervasyon statüsü değişmiyor?
- **Neden:** WooCommerce Webhook veya IPN (Instant Payment Notification) sinyali MHM Rentiva'ya ulaşmıyor.
- **Çözüm:** 
    1. WooCommerce > Durum > Günlükler sekmesinden hata kayıtlarını inceleyin.
    2. Manuel tetikleme için `Order > Actions > Re-send Payment Notification` seçeneğini kullanın.
    3. `WooCommerceBridge` sınıfının statü eşleşmelerini doğrulayın.

### Ödeme sayfasında "No payment methods available" hatası?
- **Neden:** Araç için tanımlanan para birimi ile ödeme yönteminin kabul ettiği para birimi uyuşmuyor.
- **Çözüm:** `CurrencyHelper` ayarlarını ve WooCommerce ödeme yöntemi kısıtlamalarını kontrol edin.

### Kapora seçeneği yok, kupon reddediliyor ya da bir rezervasyon ödenmeyen kalan tutar yüzünden iptal edildi?
- **Neden:** **Ayarlar > Rezervasyon Yönetimi** altında **Kalan ödeme** ayarı **Çevrimiçi** durumda. Kapora yalnızca kalanı ödemeye zaman varsa sunulur, çevrimiçi ödenen rezervasyon kuponsuz ve tek başına ödenir, ödenmeyen kalan tutar da rezervasyonu son tarihte iptal eder.
- **Çözüm:** Bkz. [Çevrimiçi Kalan Ödeme: Sık Sorulanlar](./payment-troubleshooting.md#remaining-payment-faq).

---

## 👤 3. Tedarikçi (Vendor) Sorunları

### Tedarikçi paneline erişilemiyor (403 Hatası)?
- **Neden:** Kullanıcıya `rentiva_vendor` rolü atanmamış veya hesap "Askıya Alındı" durumunda.
- **Çözüm:** Kullanıcı profilinden hesabı aktife alın ve rolü doğrulayın.

### Tedarikçi bakiyesi 0 görünüyor?
- **Neden:** Rezervasyon henüz `completed` (tamamlandı) statüsüne geçmemiş veya Ledger (defter) kaydı henüz "cleared" olmamış.
- **Çözüm:** `Payouts & Ledger` dökümantasyonundaki "Hak Ediş Döngüsü" bölümünü inceleyin.

---

## ⚡ 4. Performans ve Arayüz Sorunları

### Değişiklikler frontend tarafında yansımıyor?
- **Neden:** Agresif bir sayfa önbellekleme (WP Rocket, Litespeed vb.) veya tarayıcı önbelleği.
- **Çözüm:** 
    1. MHM Rentiva ayarlarından "Cache Flush" yapın.
    2. Kısa kodlarda `cache="false"` parametresini kullanmayı deneyin.

### Polylang ya da WPML kullanan sitede ziyaretçiler başka bir dilin adlarını görüyor?
- **6.4.0'dan beri:** araç sayfasının müsaitlik mesajı ile arama kenar çubuğunun yakıt, vites ve kategori adları her ziyaretçiye kendi dilinde gösterilir. MHM Rentiva'nın paylaşılan önbellekleri metin tutmaz; kategori adları çeviri eklentinizin terimlerinden okunur.
- **Bir dilde hâlâ yanlış ad görünüyorsa:** araç kategorilerini çeviri eklentinizde çevirin ve sayfa önbelleğinizi temizleyin.

### Birden çok dilde bir site nasıl kurulur? {#multilingual-site}
6.10.0'dan itibaren bağlantılar, araç adresleri, dil menüsü ve hreflang ziyaretçiyi kendi dilindeki sayfaya götürür. Polylang ile denendi.
1. **Sayfalar:** her MHM Rentiva sayfasını her dil için bir kez oluşturun ve dil eklentinizde birbirinin çevirisi olarak bağlayın.
2. **Araçlar:** çevirmeyin. Her araçtan tek kopya tutun; araç her dilde görünür. Dil eklentiniz her dil için ayrı kopya tutarsa her kopyanın kendi takvimi olur ve aynı araç iki kez kiralanabilir. MHM Rentiva bu durumda sizi uyarır.
3. **Sepet, ödeme ve Hesabım:** bu sayfalar WooCommerce'indir; onları dil eklentinizin WooCommerce eki eşler. Yalnız ücretsiz Polylang varsa ödeme sayfası ana dilde açılır.
4. **Bayi sayfaları (Pro):** bayi dizininin ve her bayi sayfasının her dilde bir adresi vardır. Adresteki kelime her dilde aynıdır.

### Harita veya Konum servisleri çalışmıyor?
- **Neden:** Geçersiz Google Maps API anahtarı veya kısıtlanmış HTTP referer.
- **Çözüm:** MHM Rentiva > Ayarlar > API sekmesinden anahtarı test edin.

---

## 📝 Denetim Listesi (Troubleshooting Checklist)
Sorun devam ederse şu adımları izleyin:
1. `WP_DEBUG` modunu açın.
2. `AdvancedLogger` kayıtlarını (Sistem Günlükleri) inceleyin.
3. Eklenti çakışması testi için diğer eklentileri geçici olarak devre dışı bırakın.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 02.01.2027 | 6.10.0 | Birden çok dilde site kurulumu. |
| 23.12.2026 | 6.7.0 | Hesaplanamayan fiyat ve gün sayısı yüzünden reddedilen rezervasyon. |
| 01.12.2026 | 6.5.0 | Kalan ödeme sorusu eklendi. |
| 18.11.2026 | 6.4.0 | Çok dilli (Polylang/WPML) notu eklendi. |
| 19.03.2026 | 4.21.2 | Rezervasyon, ödeme ve tedarikçi bazlı detaylı sorun giderme maddeleri eklendi. |

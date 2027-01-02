---
id: installation
title: Kurulum ve Başlangıç
sidebar_label: Kurulum
sidebar_position: 2
slug: /getting-started/installation
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva, WordPress sitenizi güçlü bir araç kiralama platformuna dönüştürmek için tasarlanmış profesyonel bir eklentidir. Bu rehberde, eklentinin sıfırdan kurulumunu ve ilk yapılandırma adımlarını bulacaksınız.

:::tip Eğitim Videosu
Eklentinin kurulumunu adım adım izlemek için aşağıdaki video kutusuna tıklayabilirsiniz.
<div className="video-placeholder" style={{ border: '2px dashed #0f766e', padding: '40px', textAlign: 'center', borderRadius: '8px', background: '#f0fdfa', marginBottom: '20px' }}>
  <p><strong>🎥 Eğitim Videosu Yakında Gelecektir</strong></p>
  <small>Resmi YouTube kanalımızda yayına girdiğinde burada izlenebilir olacak.</small>
</div>
:::

---

## 1. Sistem Gereksinimleri

Eklentinin stabil çalışması için sunucunuzun ve WordPress kurulumunuzun aşağıdaki minimum gereksinimleri karşılaması gerekir:

| Gereksinim | Minimum Versiyon | Notlar |
| :-- | :-- | :-- |
| **WordPress** | 7.0+ | WordPress 7.2'ye kadar test edildi. En güncel kararlı sürüm önerilir. |
| **PHP** | 8.2+ | Güvenlik ve performans için zorunludur. |
| **WooCommerce** | Aktif, güncel sürüm | Tüm frontend ödeme akışları için **zorunludur**. O olmadan eklenti etkinleşmez. |
| **MHM Rentiva Pro** (isteğe bağlı) | MHM Rentiva 6.7.0+ | Pro 6.9.0, MHM Rentiva 6.7.0 veya üstünü gerektirir; daha eski MHM Rentiva ile Pro kendini kapatır ve yönetici bildirimi gösterir. |
| **SSL Sertifikası** | HTTPS | Ödeme ağ geçitlerinin (Stripe, iyzico vb.) çalışması için gereklidir. |
| **Permalink Yapısı** | Yazı İsmi | `%postname%` yapısı SEO ve rotalar için önerilir. |

---

## 2. Adım Adım Kurulum

MHM Rentiva [WordPress.org eklenti dizininde](https://wordpress.org/plugins/mhm-rentiva/) yayınlanmıştır; olağan yol WordPress'in kendi sunduğu yoldur. Diğer iki yöntem, güncel sürüm yerine **belirli bir yapıyı** kurmak içindir.

### Yöntem A: WordPress.org dizininden (Önerilen)
1. WordPress panelinizden **Eklentiler > Yeni Ekle** sayfasına gidin.
2. **MHM Rentiva** araması yapın.
3. **Şimdi Kur** butonuna basın ve işlem tamamlandığında **Etkinleştir**'e tıklayın.

Bundan sonra WordPress eklentiyi, dizindeki diğer eklentileri güncellediği gibi kendisi güncel tutar — elle bir şey indirmeniz gerekmez.

---

![Eklentiler > Yeni Ekle arama sonuçlarında MHM Rentiva](/img/docs/screens/plugin-search.webp)

*Eklentiler > Yeni Ekle arama sonuçlarında MHM Rentiva'yı gösteren ekran görüntüsü*

---

### Yöntem B: ZIP dosyası yükleyerek
Bunu, dizindeki güncel sürüm yerine belirli bir yapıya ihtiyacınız olduğunda kullanın — örneğin [GitHub releases sayfasındaki](https://github.com/MaxHandMade/mhm-rentiva/releases) bir sürüm.

1. **Eklentiler > Yeni Ekle** sayfasına gidip **Eklenti Yükle** butonuna tıklayın.
2. ZIP dosyasını seçip **Şimdi Kur** butonuna basın.
3. İşlem tamamlandığında **Eklentiyi Etkinleştir**'e tıklayın.

---

![MHM Rentiva etkinleştirildikten sonra Eklentiler ekranı](/img/docs/screens/plugin-activated.webp)

*Eklenti başarıyla yüklendiğinde "Eklentiyi Etkinleştir" butonunun olduğu ekran*

---

### Yöntem C: FTP/SFTP Üzerinden
1. Eklentinin ZIP dosyasını bilgisayarınızda bir klasöre çıkarın.
2. FTP istemciniz (örneğin FileZilla) ile sunucunuza bağlanın.
3. Çıkardığınız klasörü `/wp-content/plugins/` dizinine yükleyin.
4. WordPress panelinizden eklentiyi etkinleştirin.

---

## 3. Kurulum Sonrası Otomatik İşlemler

Eklenti etkinleştirildiğinde arka planda aşağıdaki işlemler otomatik olarak gerçekleştirilir:

1. **Veritabanı Tabloları:** `payment_log`, `sessions`, `transfer_routes` gibi fonksiyonel tablolar oluşturulur.
2. **CPT Kaydı:** `mhmrentiva_vehicle` (Araçlar), `mhmrentiva_booking` (Rezervasyonlar) ve `mhmrentiva_addon` (Ek Hizmetler) özel yazı tipleri ve ilgili taksonomiler sisteme tanıtılır.
3. **Müşteri Rolü:** `mhmrentiva_customer` adında özelleştirilmiş bir kullanıcı rolü eklenir.
4. **Rewrite Rules:** Kalıcı bağlantılar araç sayfaları için otomatik olarak yenilenir.

---

## 4. İlk Kurulum Sihirbazı

Eklentiyi ilk kez etkinleştirdiğinizde sistem sizi otomatik olarak **Kurulum Sihirbazı**'na yönlendirecektir. Bu sihirbaz:
- Sunucunuzu denetler (PHP, WordPress, WooCommerce, HTTPS, WP-Cron, e-posta teslimatı).
- Gerekli sayfaları (Rezervasyon formu, Araç arama, Arama sonuçları, Araç ayrıntıları, Araç listesi, İletişim formu) otomatik oluşturur.
- E-postalar için gönderen bilgilerini ve temel görünüm ile kiralama günü varsayılanlarını ayarlar.

:::info Manuel Yönlendirme
Eğer sihirbaz otomatik açılmazsa, WordPress admin menüsünden **MHM Rentiva > Kurulum sihirbazı** yolunu izleyerek manuel olarak başlatabilirsiniz.
:::

**Diller:** MHM Rentiva Türkçe, Almanca, İspanyolca, Fransızca, İtalyanca, Brezilya Portekizcesi, Felemenkçe, Lehçe ve Rusça için tam çevrilmiş olarak gelir (arayüz, uyarılar ve e-postalar). WordPress'te **Ayarlar > Genel** altında seçili **Site Dili**'ni izler; başka diller çevrilebilir.

---

## Teknik Detaylar (Geliştiriciler İçin)

Eklenti etkinleştirme sırasında `register_activation_hook` kullanarak `mhmrentiva_single_site_activation()` fonksiyonunu tetikler. Bu fonksiyon `DatabaseMigrator` sınıfı üzerinden veritabanı şemasını güncel tutar.

Geliştirme aşamasında `WP_DEBUG` açıksa, kurulum hataları PHP loglarına veya ekranın üst kısmındaki hata bildirim kutularına yansıyacaktır.

---

## Güncelleme

WordPress, MHM Rentiva'yı dizindeki diğer eklentiler gibi günceller. **MHM Rentiva Pro** da kullanıyorsanız önce MHM Rentiva'yı (Lite), sonra Pro'yu güncelleyin.

:::info 6.10.0'a güncelleme
MHM Rentiva Pro kullanıyorsanız **önce Pro'yu 6.10.0'a**, sonra MHM Rentiva'yı güncelleyin. 6.7.x veya daha yeni bir sürümden güncellerken MHM Rentiva veritabanı adımı çalıştırmaz; Pro iki adım çalıştırır ve verileriniz korunur. Ardından sayfa önbelleğinizi temizleyin. Çalışan bir sitede **Tek sayfada rezervasyon** kapalı kalır, ödeme süreleriniz de değişmez.
:::

:::info 6.4.0'da değişti
MHM Rentiva artık WordPress 7.0 veya üstünü gerektirir (önceden 6.7). Güncellemeden sonra **sayfa önbelleğinizi temizleyin** (barındırma firmanız, LiteSpeed Cache, WP Rocket vb.): 6.3.x'in önbelleğe aldığı bir sayfa eski rezervasyon formu ve takvim işaretlemesini tutar, yeni betikler onun üzerinde çalışmaz. MHM Rentiva'nın kendi kısa süreli önbelleği kendiliğinden yenilenir.
:::

:::info 6.7.1'e güncelleme
MHM Rentiva artık PHP 8.2 veya üstünü gerektirir (önceden 8.1). PHP 8.1 kullanan bir sunucuda WordPress bu güncellemeyi gösterir ama kurmaz ve site mevcut sürümünde kalır; barındırma firmanızdan daha yeni bir PHP sürümüne geçmesini isteyin (8.3 iyi bir seçimdir). 6.7.0'dan güncelliyorsanız veritabanı adımı çalışmaz ve Pro 6.9.0 bu sürümle olduğu gibi çalışır. 6.6.x veya daha eski bir sürümden güncelliyorsanız aşağıdaki 6.7.0 notu da geçerlidir.
:::

:::info 6.7.0'a güncelleme
Bu güncellemede bir veritabanı adımı çalışır: sezon ve hafta sonu ayarlarınızı yeni [fiyat takvimine](../03-features-usage/pricing-calendar.md) taşır. MHM Rentiva Pro kullanıyorsanız önce MHM Rentiva'yı 6.7.0 veya üstüne, sonra Pro'yu 6.9.0'a güncelleyin: Pro 6.9.0, MHM Rentiva 6.7.0 veya üstünü gerektirir; daha eski sürümde özelliklerini kapatır ve yönetici bildirimi gösterir.
:::

:::info 6.6.1'e güncelleme
Bu güncellemede veritabanı adımı çalışmaz. MHM Rentiva Pro kullanıyorsanız Pro'yu da 6.8.1'e güncelleyin: Pro 6.8.1, MHM Rentiva 6.6.0 ya da daha yenisini ister ve ikisinin birlikte güncellenmesi önerilir.
:::

:::info 6.6.0'a güncelleme
Bu güncellemede veritabanı adımı çalışmaz. MHM Rentiva Pro kullanıyorsanız önce MHM Rentiva'yı 6.6.0'a, sonra Pro'yu 6.8.0'a güncelleyin: Pro 6.8.0, MHM Rentiva 6.6.0 veya daha yenisini gerektirir; daha eski bir MHM Rentiva'nın yanında özelliklerini kapatır ve yönetici bildirimi gösterir. Yeni ayarların hepsi boş ya da kapalı başlar; siz açana kadar siteniz eskisi gibi davranır.
:::

:::info 6.5.2'ye güncelleme
Bu güncellemede veritabanı adımı çalışmaz. MHM Rentiva Pro kullanıyorsanız önce MHM Rentiva'yı 6.5.2'ye, sonra Pro'yu 6.7.2'ye güncelleyin: Pro 6.7.2, MHM Rentiva 6.5.2 veya daha yenisini gerektirir; daha eski bir MHM Rentiva'nın yanında özelliklerini kapatır ve yönetici bildirimi gösterir. İkisini aynı gün güncelleyin: Pro'nun kendi e-postaları yer tutucu değerlerini yalnızca Pro 6.7.2'den itibaren düz metin olarak basar.
:::

:::info 6.5.1'e güncelleme
Bu güncellemede veritabanı adımı çalışmaz. MHM Rentiva Pro kullanıyorsanız önce MHM Rentiva'yı 6.5.1'e, ardından Pro'yu 6.7.1'e güncelleyin: Pro 6.7.1, MHM Rentiva 6.5.1 veya daha yenisini gerektirir; eski bir MHM Rentiva ile birlikte özelliklerini kapatır ve yönetim panelinde bir uyarı gösterir.
:::

:::info 6.5.0'a güncelleme
Bu güncellemede veritabanı adımı çalışmaz. Sonrasında **sayfa önbelleğinizi temizleyin**; böylece 6.4.x ile önbelleğe alınmış sayfalar yeni rezervasyon kartını ve Hesabım işaretlemesini alır. MHM Rentiva Pro kullanıyorsanız Pro'yu, Lite 6.5.0'dan sonra 6.7.0'a güncelleyin: Pro 6.7.0, MHM Rentiva 6.5.0 veya üstünü gerektirir; daha eski bir Lite'ın yanında özelliklerini kapatır ve "MHM Rentiva Pro, MHM Rentiva X veya üstünü gerektirir…" biçiminde bir yönetici bildirimi gösterir. Pro 6.6.0, siz güncelleyene kadar Lite 6.5.0 ile çalışmaya devam eder.
:::

---

### Bölüm Özeti
- En az **WordPress 7.0**, **PHP 8.2** ve **WooCommerce** gereklidir.
- Kurulum sonrası **Setup Wizard** takip edilmelidir.
- Veritabanı tabloları aktivasyonda otomatik kurulur.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | 6.10.0 güncelleme notu; birlikte gelen dillere Felemenkçe, Lehçe ve Rusça eklendi. |
| 24.12.2026 | 6.7.1 | En düşük PHP sürümü 8.2 oldu; 6.7.1 ve 6.7.0 güncelleme notları; MHM Rentiva Pro 6.9.0, MHM Rentiva 6.7.0 veya üstünü gerektirir. |
| 15.12.2026 | 6.6.1 | 6.6.1 güncelleme notu; MHM Rentiva Pro 6.8.1, MHM Rentiva 6.6.0 ya da daha yenisini ister ve onunla birlikte güncellenmesi önerilir. |
| 14.12.2026 | 6.6.0 | WordPress 7.2'ye kadar test edildi; 6.6.0 güncelleme notu; MHM Rentiva Pro 6.8.0, MHM Rentiva 6.6.0 veya daha yenisini gerektirir. |
| 03.12.2026 | 6.5.2 | 6.5.2 güncelleme notu; Pro 6.7.2, MHM Rentiva 6.5.2 veya daha yenisini gerektirir. |
| 02.12.2026 | 6.5.1 | 6.5.1 güncelleme notu; Pro 6.7.1, MHM Rentiva 6.5.1 veya daha yenisini gerektirir. |
| 01.12.2026 | 6.5.0 | 6.5.0 güncelleme notları ve Pro 6.7.0 gereksinimi; paketli diller. |
| 18.11.2026 | 6.4.0 | En düşük WordPress sürümü 7.0 oldu; Pro gereksinimi ve güncelleme notları (sayfa önbelleği) eklendi; sihirbaz açıklaması güncellendi. |
| 23.08.2026 | 6.0.7 | Kurulum artık WordPress.org dizininden başlıyor; etkinleştirme sonrası tanımlayıcılar 6.0.0 yeniden adlandırmasına göre güncellendi. |
| 18.03.2026 | 4.21.2 | Tasarım revizyonu yapıldı ve içerik zenginleştirildi. |
| 26.02.2026 | 4.21.0 | İlk sürüm oluşturuldu. |


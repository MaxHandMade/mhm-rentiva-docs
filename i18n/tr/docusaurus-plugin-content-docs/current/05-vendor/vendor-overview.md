---
id: vendor-overview
title: Vendor Ekonomisi ve Yönetimi
sidebar_label: Genel Bakış
sidebar_position: 1
hide_table_of_contents: true
---

import Link from '@docusaurus/Link';

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

# 🤝 Vendor Ekonomisi ve Yönetimi

MHM Rentiva portalı üzerinden araçlarını kiralayan tedarikçilerin (Vendor) yaşam döngüsünü, finansal operasyonlarını ve pazaryeri kurallarını kapsayan dökümantasyon merkezi.

:::tip TEDARİKÇİ YÖNETİMİ
Aşağıdaki kartlar üzerinden tedarikçi oryantasyonu, hakediş (Payout) süreçleri ve güvenlik standartları hakkında detaylı bilgi alabilirsiniz.
:::

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #0f766e' }}>
      <h3 className="cardTitle">🚀 Vendor Oryantasyonu</h3>
      <p className="cardDescription">Yeni tedarikçi kaydı, profil onayı ve araçlarını sisteme yükleme rehberi.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/onboarding">Oryantasyon Rehberi</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #3578e5' }}>
      <h3 className="cardTitle">💳 Payout & Ledger</h3>
      <p className="cardDescription">Finansal defter kayıtları, hakediş talepleri ve ödeme periyotları yönetimi.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/payouts-ledger">Finansal Detaylar</Link>
    </div>
  </div>
</div>

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #e5ad24' }}>
      <h3 className="cardTitle">📊 Analiz & Performans</h3>
      <p className="cardDescription">Tedarikçi bazlı gelir istatistikleri, araç doluluk oranları ve performans verileri.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/analytics">Vendor İstatistikleri</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #df3c29' }}>
      <h3 className="cardTitle">🛡️ Güvenlik & Gizlilik</h3>
      <p className="cardDescription">Kişisel verilerin korunması, tedarikçi sözleşmeleri ve güvenli işlem protokolleri.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/security-privacy">Güvenlik Rehberi</Link>
    </div>
  </div>
</div>

---

<div className="row">
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #7c3aed' }}>
      <h3 className="cardTitle">💰 Ücretli İlan Sistemi</h3>
      <p className="cardDescription">WooCommerce tabanlı ilan ücreti: yeni araç, yenileme ve yeniden listeleme için ödeme kapısı.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-ücretli-i̇lan-sistemi-v4241">İlan Ücreti Detayları</Link>
    </div>
  </div>
  <div className="col col--6 margin-bottom--lg">
    <div className="card padding--lg cardContainer shadow--md" style={{ height: '100%', borderTop: '4px solid #059669' }}>
      <h3 className="cardTitle">🔄 Araç Yaşam Döngüsü</h3>
      <p className="cardDescription">90 günlük listeleme süresi, duraklatma, yenileme, geri çekilme ve güvenilirlik skoru.</p>
      <Link className="button button--secondary button--block" to="/docs/vendor/vendor-management#-araç-yaşam-döngüsü-yönetimi-v4240">Yaşam Döngüsü</Link>
    </div>
  </div>
</div>

## 🔝 Hızlı Başvurular
- 💰 [Payout Talebi Nasıl Oluşturulur?](/docs/vendor/payout-requests)
- 🏢 [Bayi paneli: bayinin gördükleri](/docs/vendor/vendor-management#vendor-panel)
- 🛠️ [Bayi Yönetimi ekranı: uyarı, askıya alma, engel](/docs/vendor/vendor-management#vendor-management-screen)
- 💵 [Komisyon ve kalan tutar](/docs/vendor/vendor-management#commission-and-the-remainder)
- 💳 [Ücretli İlan Sistemi](/docs/vendor/vendor-management#-ücretli-i̇lan-sistemi-v4241)

---

### Bölüm Özeti
- Bu alan, Admin ve Vendor arasındaki ticari ve teknik köprüyü tanımlar.
- Tüm finansal işlemler yalnızca eklenebilen **MHM Ledger** defterine yazılır.
- Bayiler bayi panelinde çalışır; başvuruları, uyarıları, ödemeleri ve engelleri **MHM Rentiva > Bayi Yönetimi** ve **MHM Rentiva > Bayi Ödeme Talepleri** altından yönetirsiniz.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Hızlı başvurular yeniden kurulan bayi paneline ve Bayi Yönetimi ekranına götürür. |
| 01.04.2026 | 4.24.1 | Ücretli İlan Sistemi ve Araç Yaşam Döngüsü kartları eklendi. Hızlı başvurular güncellendi. |
| 28.03.2026 | 4.23.1 | Versiyon rozeti güncellendi; v4.23.1 vendor form yeniden tasarımı ve SelectWoo migrasyonu referansları. |
| 26.03.2026 | 4.23.0 | Versiyon rozeti güncellendi; v4.23.0 transfer lokasyon mimarisi referansları. |
| 19.03.2026 | 4.21.2 | Vendor kategorisi için premium kart tasarımlı Genel Bakış sayfası oluşturuldu. |

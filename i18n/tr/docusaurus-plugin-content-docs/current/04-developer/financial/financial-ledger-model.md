---
id: financial-ledger-model
title: Ledger Veri Modeli (Schema & Logic)
sidebar_label: Ledger Modeli
sidebar_position: 11
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
Bu sayfa, MHM Rentiva finansal sisteminin temeli olan Değişmez Defter (Immutable Ledger) veri şemasını, depolama kurallarını ve finansal mantığını detaylandırır.
:::

# 🧾 Ledger Veri Modeli

`wp_mhmrentiva_ledger` tablosu, tüm finansal olayların nihai kayıt yeridir. Bu tablo **Append-Only** (Sadece Ekleme) yapısındadır; mevcut satırlar asla güncellenmez veya silinmez.

---

## 🏗️ SQL Şeması (Technical Schema)

Sistemde kullanılan ana tablo yapısı aşağıdadır. Hassas finansal hesaplamalar için `DECIMAL(12,2)` kullanılmaktadır.

```sql
CREATE TABLE wp_mhmrentiva_ledger (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    tenant_id BIGINT UNSIGNED NOT NULL DEFAULT 1,
    transaction_uuid CHAR(36) NOT NULL, -- Idempotency Key
    vendor_id BIGINT UNSIGNED NOT NULL,
    booking_id BIGINT UNSIGNED NULL,
    order_id BIGINT UNSIGNED NULL,
    type VARCHAR(30) NOT NULL,          -- İşlem Türü
    amount DECIMAL(12,2) NOT NULL,      -- Net Etki Tutarı
    gross_amount DECIMAL(12,2) NULL,    -- WC Sipariş Toplamı
    status VARCHAR(30) NOT NULL,        -- 'pending', 'cleared', 'reserved', 'revoked', 'held'
    policy_id BIGINT UNSIGNED NULL,     -- İlişkili Policy ID
    policy_version_hash CHAR(64) NULL,  -- Denetim için Policy Hash
    created_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY (transaction_uuid),      -- Mükerrer Kayıt Engeli
    INDEX (vendor_id, status, created_at)
) ENGINE=InnoDB;
```

---

## 🔄 İşlem Türleri ve Bakiye Etkisi

`type` kolonu, işlemin satıcı bakiyesine nasıl etki edeceğini belirler:

| İşlem Türü (`type`) | Bakiye Etkisi | Açıklama |
| :--- | :--- | :--- |
| `commission_credit` | **Pozitif (+)** | Tamamlanan bir satıştan gelen hakediş. |
| `commission_refund` | **Negatif (-)** | İade edilen bir siparişin ters kaydı. |
| `payout_debit` | **Negatif (-)** | Satıcıya yapılan başarılı ödeme (Çıkış). |
| `payout_reversal` | **Pozitif (+)** | Başarısız/Geri dönen bir ödemenin iadesi. |

---

## 🛡️ Domain Kuralları ve Güvenlik

### 1. Immutability (Değişmezlik)
Finansal denetim (Audit) standartları gereği, bu tabloda `UPDATE` veya `DELETE` işlemi yapılması kesinlikle yasaktır. Bir hata düzeltilmesi gerekiyorsa, hatayı nötralize eden yeni bir ters kayıt (Correction/Refund) eklenmelidir.

### 2. Transaction UUID (Idempotency)
Her finansal olay (Sipariş ödemesi, Payout onayı), kaynağında bir UUID üretir. Veritabanı seviyesindeki `UNIQUE` kısıtlaması, sistemin aynı olayı yanlışlıkla iki kez işlemesini donanım seviyesinde engeller.

### 3. Zamanlama (Temporal Audit)
Tüm işlemler `created_at` kolonu üzerinden UTC olarak damgalanır. `policy_id` ve `policy_version_hash` alanları sayesinde, işlemin yapıldığı tarihteki komisyon politikası ile tutarlılığı 2 yıl sonra bile doğrulanabilir.

---

## 📊 Bakiye Hesaplama Mantığı

Bayinin kullanılabilir bakiyesi "cleared" ve "reserved" satırların toplanmasıyla bulunur. `pending` kredi henüz ödenebilir değildir (yazılmasından 7 gün sonra bir iş onaylar); `held` kredi (siparişi tam iade olmadan ödenmiş olmaktan çıktı) bir yönetici serbest bırakana dek hiçbir bakiye, bekleyen tutar, kazanç toplamı ya da ödeme tarafından sayılmaz:

```sql
SELECT SUM(amount) FROM wp_mhmrentiva_ledger 
WHERE vendor_id = %d AND status IN ('cleared', 'reserved');
```

## Bölüm Sonu Özeti
- Veri tipi her zaman **DECIMAL**'dır (Float yasaktır).
- Tablo yapısı **Append-Only** ve **Tenant-Isolated**'dır.
- Her kaydın benzersiz bir **UUID**'si vardır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Durum değerleri (`held` dahil) ve bakiye kuralı düzeltildi. |
| 19.03.2026 | 4.21.2 | Sayfa, LedgerMigration şeması ve bakiye etkisi matrisi ile güncellendi. |

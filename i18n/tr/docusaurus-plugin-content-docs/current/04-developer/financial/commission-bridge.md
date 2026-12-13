---
id: commission-bridge
title: WooCommerce Commission Bridge (Komisyon Köprüsü)
sidebar_label: Commission Bridge
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
Bu sayfa, `CommissionBridge` bileşeninin WooCommerce siparişleri ile MHM Rentiva finansal çekirdeği (Ledger) arasındaki veri akışını nasıl yönettiğini açıklar.
:::

# 🌉 WooCommerce Commission Bridge

`CommissionBridge`, e-ticaret katmanı (WooCommerce) ile finansal kayıt katmanı (Ledger) arasında bir tercüman görevi görür. Sipariş olaylarını dinler ve bunları finansal defter kayıtlarına dönüştürür.

## 🚀 Tetikleyici Olaylar (Hooks)

Köprü, WooCommerce üzerindeki şu kritik olayları izleyerek çalışır:

- **`woocommerce_payment_complete`**: Ödeme başarıyla tamamlandığında tetiklenir.
- **`woocommerce_order_status_processing`**: Sipariş İşleniyor durumuna geçtiğinde tetiklenir. Komisyon para elde olur olmaz burada yazılır.
- **`woocommerce_order_status_completed`**: Sipariş manuel veya otomatik olarak tamamlandığında tetiklenir.
- **`woocommerce_order_status_changed`**: Ödenmiş bir sipariş ödenmiş olmaktan çıkınca krediyi askıya almak için kullanılır.
- **`woocommerce_order_refunded`**: İade işlemlerinde ters kayıt (Reverse Entry) oluşturmak için kullanılır.

### Komisyon ne zaman yazılır

Bayi aracındaki bir rezervasyonun **ödenen her siparişi** için (kapora, kalan tutar, fiyat değişikliği) sipariş İşleniyor, Tamamlandı ya da İade Edildi durumundayken, her biri kendi UUID'siyle bir kredi yazılır. `mhmrentiva_pro_unpaid_processing_methods` süzgecindeki ödeme yöntemlerinde (varsayılan `array( 'cod' )`, kapıda ödeme) sipariş para alınmadan İşleniyor olur; bu yüzden komisyonları yalnızca sipariş **Tamamlandı** olunca yazılır.

### Askıdaki krediler

Ödenmiş bir sipariş tam iade olmadan `cancelled`, `on-hold`, `pending` ya da `failed` durumuna geçerse ters kayıt yazılmaz. Kredinin defter durumu `held` olur; hiçbir bakiye, bekleyen tutar, kazanç toplamı ya da ödeme bunu saymaz ve tahsilat işi atlar. Bir yönetici bildirimi (**Komisyonu serbest bırak**, **Siparişi iade et**, **Siparişi aç**) karar verir; WooCommerce'teki tam iade, yazdığı iade satırları krediyi dengelediğinde askıyı kaldırır. Çevrimiçi ödenen bir rezervasyonu başka ürünlerle birlikte taşıyan sipariş ilişkilendirilemez: kredi yazılmaz ve bildirim **Komisyonsuz kapat** seçeneğini sunar.

---

## 🔄 Finansal İşleme Akışı

Bir sipariş ödendiğinde sistem şu adımları izler:

```mermaid
sequenceDiagram
    participant WC as WooCommerce
    participant CB as CommissionBridge
    participant CR as CommissionResolver
    participant L as Ledger
    
    WC->>CB: Payment Complete
    CB->>CB: Parse Booking ID & Vendor
    CB->>CR: Calculate(Amount, VendorID)
    CR-->>CB: Commission Logic Result
    CB->>CB: Generate UUID (pay_cmp_...)
    CB->>L: add_entry(LedgerEntry)
    L-->>CB: Entry Recorded
    CB->>CB: Flush Metric Cache
```

---

## 🛠️ Temel Özellikler ve Mantık

### 1. Idempotency (Mükerrer Kayıt Engelleme)
Her kayıt için `pay_cmp_{order_id}_{booking_id}` formatında benzersiz bir **UUID** üretilir. WooCommerce aynı olayı birden fazla kez tetiklese bile, `Ledger` sınıfı bu UUID sayesinde mükerrer kayıt oluşmasını engeller.

### 2. İade ve Ters Kayıt (Refund Handling)
Sipariş iade edildiğinde (`on_order_refunded`), sistem mevcut kaydı silmek yerine tam tersi değerlere sahip (`-` bakiye) yeni bir **Refund Entry** oluşturur. Bu, finansal denetim (Audit Trail) bütünlüğü için zorunludur.

### 3. Metrik Senkronizasyonu
Bir finansal kayıt deftere işlendiği anda, `MetricCacheManager` tetiklenerek Vendor ve Araç bazlı performans grafiklerinin anında güncellenmesi sağlanır.

---

## 📋 Veri Eşleme (Mapping)

| WooCommerce Alanı | Ledger Alanı | Açıklama |
| :--- | :--- | :--- |
| `order_id` | `parent_id` / `source_id` | Kaynağın WC siparişi olduğunu belirtir. |
| `order_total` | `gross_amount` | Vergi dahil toplam tutar. |
| `currency` | `currency` | Siparişin para birimi. |
| `_mhmrentiva_booking_id` | `reference_id` | MHM Rentiva rezervasyon referansı. |

## Bölüm Sonu Özeti
- `CommissionBridge`, WooCommerce olaylarını finansal "Transaction" yapılarına dönüştürür.
- **Ters kayıt mantığı** ile veri silinmesinin önüne geçilir.
- **UUID** kullanımı ile veri tutarlılığı (idempotency) sağlanır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Komisyon ödenen her siparişte İşleniyor aşamasında yazılır; askıdaki krediler. |
| 19.03.2026 | 4.21.2 | Sayfa, Refund mantığı ve Idempotency detaylarıyla güncellendi. |

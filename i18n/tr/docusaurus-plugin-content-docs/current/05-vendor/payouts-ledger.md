---
id: payouts-ledger
title: Ödemeler ve Finansal Defter (Payouts & Ledger)
sidebar_label: Payouts & Ledger
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
MHM Rentiva, "Model B" olarak adlandırılan, değişmez (immutable) ve her zaman denetlenebilir bir finansal motor kullanır. Bu doküman, tedarikçi kazançlarının nasıl hesaplandığını ve ödeme süreçlerinin nasıl atomik olarak yönetildiğini açıklar.
:::

# 💳 Finansal Motor ve Payout Döngüsü

Sistem, tedarikçi bakiyelerini dinamik bir bakiye alanı yerine, append-only (sadece ekleme yapılabilen) bir defter üzerinden hesaplar.

---

## 🏗️ 1. Model B Ledger Yapısı

Ledger, sistemdeki tek finansal gerçeklik kaynağıdır (`Single Source of Truth`).

### Değişmezlik (Immutability) İlkesi
- **Update/Delete Yasaktır:** Hiçbir ledger satırı güncellenemez veya silinemez.
- **Düzeltme Kayıtları:** Hatalı bir işlem ancak ters yönlü bir kayıtla (reversal) düzeltilebilir.
- **SaaS İzolasyonu:** Her kayıt bir `tenant_id` ile ilişkilendirilmiştir.

### Kayıt Tipleri (`Entry Types`)
| Tip | Yön | Açıklama |
|---|---|---|
| `commission_credit` | `+` | Bir rezervasyonun ödenen tek bir siparişinden gelen hak ediş; sipariş İşleniyor olunca yazılır (kapıda ödeme: Tamamlandı). |
| `payout_debit` | `−` | Onaylanan ödeme talebi sonucu bakiye düşümü. |
| `refund` | `−` | İptal edilen rezervasyonun geri iadesi. |

### Kredi Kime Yazılır, İadeler Nasıl İşler

- **Kredi aracın sahibine yazılır.** Komisyon kredisi, kiralanan aracın sahibi olan bayiye yazılır; rezervasyonu kimin açtığı (ödemede müşteri ya da elle giren yönetici) fark etmez. Bayi panelindeki **Beklemede (tahsilat sürecinde)** tutarı ve **Rezervasyonlar, son 30 gün** o bayinin araçlarının rezervasyonlarını sayar.
- **Sitenin kendi filosu satır yazmaz.** Bayiye değil siteye ait bir araç defterde satır oluşturmaz.
- **İade, izlediği krediyi ters çevirir.** İade, kredisini ters çevirdiği bayiden, o kredinin komisyon oranıyla düşülür; araç sonradan el değiştirmiş olsa bile.
- **Kredi yoksa borç da yok.** Hiç ödenmemiş bir siparişe yapılan iade (örneğin işleniyorken iade edilen havale) bir şey yazmaz; bayiye borç kaydedilmez. Sipariş sonradan ödenirse kredi ve iade birlikte, kredinin komisyon oranıyla yazılır; havale siparişi ödenmeden tam iade edilirse bayinin hesabına hiçbir şey yazılmaz.
- **Bayi profil rozeti,** kiralama tamamlandığında güncellenir.
- **Lisans düşmüşken:** Pro etkin olduğu sürece defter, lisansın süresi dolmuş ya da yenilenmekte olsa da yazılmaya devam eder. Ödemeler lisansı bekler.

### Kredi durumu

| Durum | Anlamı |
|---|---|
| `pending` | Yeni yazıldı. Bayi panelinde **Beklemede (tahsilat sürecinde)** görünür; henüz ödenebilir değildir. |
| `cleared` | Saatlik bir iş, krediyi yazılmasından 7 gün sonra onaylar. **Kullanılabilir bakiye**ye yalnızca onaylanmış krediler sayılır. |
| `held` | Sipariş tam iade olmadan ödenmiş olmaktan çıktı. Hiçbir bakiye, bekleyen tutar, kazanç toplamı ya da ödeme bunu saymaz; bayi panelinde **Beklemede** görünür. Siz serbest bırakırsınız ya da siparişi WooCommerce'te iade edersiniz (tam iade askıyı kendiliğinden kaldırır). Tamamlandı'dan İşleniyor'a geri alınan kapıda ödeme siparişi ödenmemiş sayılır. |

Kredinin ne zaman yazıldığı ve bildirimin nasıl çalıştığı için bkz. [Bayi Yönetimi](/docs/vendor/vendor-management#commission-and-the-remainder).

:::info Pro 6.5.0'da değişti
6.5.0 öncesinde komisyon rezervasyonu açan müşteriye yazılabiliyor, sitenin kendi aracındaki iade müşteriye borç yazabiliyordu. Güncellemeden önce yazılmış satırlar düzeltilmez.
:::

Bayi panelinde her defter satırı durumunu ham İngilizce sözcükle değil, çevrilmiş adı ve tonuyla gösterir: tutulan kayıt **Beklemede** olarak görünür (Pro 6.8.1'den beri).

---

## ⚛️ 2. Atomik Ödeme Süreci (`AtomicPayoutService`)

Ödemelerin onaylanması, veritabanı seviyesinde bir **Transaction** içinde gerçekleşir. Bu, sistemin bir adımda hata alması durumunda tüm sürecin geri alınmasını (Rollback) sağlar.

### İşlem Adımları:
1. **Pre-flight Check:** Bakiye ve statü kontrolü (Transaction dışı).
2. **START TRANSACTION:** DB kilidi başlatılır.
3. **Concurrent Guard:** `post_status` DB'den tekrar okunur (Race condition engelleme).
4. **Ledger Write:** `payout_pending_debit` kaydı atılır.
5. **CPT Update:** Payout postu `publish` durumuna getirilir.
6. **COMMIT:** Tüm işlemler başarılıysa kalıcı hale getirilir.

---

## 🛡️ 3. Çift Ödemeyi Engelleme Katmanları

Double-spending riskine karşı 4 katmanlı koruma mevcuttur:

| Katman | Mekanizma | Seviye |
|---|---|---|
| **L1: Uygulama** | `vendor_has_pending_payout()` kontrolü. | PHP / AJAX |
| **L2: Bakiye** | `Ledger::get_balance() >= amount` doğrulaması. | Domain Logic |
| **L3: Transaction** | InnoDB Row Lock ve concurrent status guard. | Database |
| **L4: Idempotency** | `payout_{id}` formatında benzersiz UUID. | DB Unique Key |

---

## ⚙️ 4. Teknik API Referansı

### Bakiye Sorgulama
```php
// Sadece 'cleared' ve 'reserved' durumundaki kayıtların toplamını döner.
$balance = Ledger::get_balance($vendor_id);
```

### Ödeme Talebi Oluşturma
```php
// PayoutService::request_payout()
// 1. Minimum limit (mhmrentiva_min_payout_amount) kontrol edilir.
// 2. Bekleyen talep olup olmadığı denetlenir.
// 3. mhmrentiva_payout postu oluşturulur.
```

---

## 📧 5. Bildirimler ve Hook'lar

| Hook | Tetiklenme Anı | Alıcı |
|---|---|---|
| `mhmrentiva_payout_approved` | Ödeme atomik olarak onaylandığında. | Vendor |
| `mhmrentiva_payout_rejected` | Ödeme admin tarafından reddedildiğinde. | Vendor |

## Bölüm Sonu Özeti
- Ledger tablosu `APPEND-ONLY` mimaridedir.
- `AtomicPayoutService` veritabanı tutarlılığını transaction ile garanti eder.
- Çift ödeme engelleme (Idempotency) UUID seviyesinde zorunlu tutulmuştur.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 15.12.2026 | Pro 6.8.1 | Bayi defteri her durumu çevrilmiş adıyla gösterir; tutulan kayıt **Beklemede** olarak görünür. |
| 03.12.2026 | Pro 6.7.2 | Lisans düşmüşken de defter yazılır; İşleniyor'a geri alınan kapıda ödeme siparişi bekletilir. |
| 01.12.2026 | Pro 6.7.0 | Kredi, ödenen her siparişte İşleniyor aşamasında yazılır; `held` durumu belgelendi. |
| 18.11.2026 | Pro 6.5.0 | Komisyonun aracın sahibine yazılması, iadelerin özgün krediye karşı işlenmesi ve sitenin kendi filosu için satır yazılmaması belgelendi. |
| 19.03.2026 | 4.21.2 | Model B Engine, Atomic Transactions ve SaaS izolasyonu detayları eklendi. |

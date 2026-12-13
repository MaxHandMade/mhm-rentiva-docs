---
id: hooks-and-filters
title: Kancalar ve Süzgeçler
sidebar_label: Kancalar ve Süzgeçler
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, eklenti ve tema geliştiricilerinin müşteriye dönük ekranlarda, e-postalarda ve kalan ödeme akışında kullandığı MHM Rentiva (Lite) uzantı noktalarını listeler. 6.5.0 sürümünden itibaren kullanılabilir.
:::

---

## 🧩 Eylemler (Actions)

### `mhmrentiva_vehicle_booking_box_after`

Araç sayfasındaki rezervasyon kutusunun sonunda, güvence satırlarının altında çalışır.

```php
do_action( 'mhmrentiva_vehicle_booking_box_after', int $vehicle_id );
```

Kendi bloğunuzu yazdırın (örneğin bir "Sahibine sor" bağlantısı). `$vehicle_id` araç yazısının kimliğidir.

### `mhmrentiva_booking_detail_notice`

Hesabım'daki rezervasyon ayrıntısında araç bölümünün üstünde çalışır. Dinleyici, kendi sarmalayıcısı ve işaretlemesiyle eksiksiz bir bildirim bloğu yazdırır ya da hiçbir şey yazdırmaz. Çıktı önce toplanır ve bildirim, yalnızca bir şey yazdırıldığında kendi satırını alır; kimsenin eklemediği bir sayfa düzenini korur.

```php
do_action( 'mhmrentiva_booking_detail_notice', int $booking_id );
```

Yazdırılan içerik, aşağıdaki `mhmrentiva_booking_detail_notice_allowed_html` süzgecinin döndürdüğü listeye göre `wp_kses()` ile süzülür.

### `mhmrentiva_booking_detail_rows`

Rezervasyon ayrıntısında teslim alma ve dönüş satırlarından sonra, satır listesinin içinde çalışır. Dinleyici eksiksiz satırlar yazdırır.

```php
do_action( 'mhmrentiva_booking_detail_rows', int $booking_id );
// Her satır: <div><dt>Etiket</dt><dd>Değer</dd></div>
```

---

## 🎚️ Süzgeçler (Filters)

### Hesabım

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_account_menu_counts` | `array<string,int> $counts`, `int $user_id`. Menü kısa adı => sayı. 0 sayısı hiçbir şey göstermez. | Hesabım menüsü ön yüzde çizilirken. Lite yaklaşan rezervasyonları ve favorileri kendisi sayar; bunu, uzantınızın eklediği bir öğeye sayı eklemek için kullanın, örneğin "Mesajlar (3)". |
| `mhmrentiva_account_rvs_screens` | `array<int,string> $screens`. Uç nokta kısa adları ve kısa kod etiketleri. | MHM Rentiva bir Hesabım ekranının hangi stil dosyalarına ihtiyaç duyduğuna karar verirken. Uzantınızın MHM Rentiva'nın yenilenmiş hesap katmanıyla çizdiği ekranları adlandırın; böylece eski stiller yerine yeni stilleri alırlar. |
| `mhmrentiva_booking_detail_notice_allowed_html` | `array $allowed`, `wp_kses()` biçiminde. | `mhmrentiva_booking_detail_notice` çıktısı temizlenirken. Bildiriminizin ihtiyaç duyduğu etiketleri ve öznitelikleri döndürün. |
| `mhmrentiva_receipt_max_bytes` | `int $bytes`, varsayılan `5242880` (5 MB). | Müşteri bir havale dekontu yüklerken. Sınır hiçbir zaman WordPress'in kendi yükleme sınırını aşmaz. |
| `mhmrentiva_booking_shown_end` | `?int $end_ts`, `int $booking_id`. Unix zaman damgası. | Müşteriye bir dönüş tarihi yazdırılırken: Hesabım, yazdırılabilir özet ve rezervasyon e-postaları. Takvim ve uygunluk rezervasyonun kendi bitişini korur. |

`mhmrentiva_booking_shown_end` bitişi değiştirebilir, gizleyemez: pozitif bir tam sayıdan başka her değer rezervasyonun kendi bitişini korur. Rezervasyon ayrıntısı ve e-postalar rezervasyonun `_mhmrentiva_end_ts` değerini geçirir; zaman çizelgesi, bırakma verisinden okuduğu dönüş tarihini ve saatini geçirir. Bitişi kaydırırsanız `$end_ts`'in bir kaydırması yerine kendi anınızı döndürün; böylece her ekran aynı anı yazdırır.

### Yanıt bağlantıları

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_answer_page_handled` | `bool $handled`, varsayılan `false`. | `mhmrentiva_answer` sorgu değişkenini taşıyan bir istekte (bir eklentinin gönderdiği, oturum gerektirmeyen yanıt bağlantısı). Eklentiniz isteği yanıtladığında `true` döndürün. |

Böyle bir bağlantıyı hiçbir şey yanıtlamazsa (eklenti kapalı, lisansı bitmiş) ziyaretçi sitenin ana sayfası yerine, 410 HTTP durumu ve `Referrer-Policy: no-referrer` ile tek bir düz cümle görür: "Bu bağlantı artık geçerli değil."

### E-postalar

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_email_layout_allowed_html` | `array $allowed`. Varsayılan: `wp_kses_allowed_html( 'post' )` etiketleri ve öznitelikleri. | Bir e-posta şablonunun gövdesi düzene sarılmadan önce temizlenirken. |

E-posta şablonları kutulardan (`div`), düğme görünümlü bağlantılardan ve küçük yazıdan oluşur; bunların `class` ve `style` özniteliklerine ihtiyacı vardır. Varsayılan liste bunları korur; betikler, olay işleyicileri ve betik adresleri kaldırılır, stil değerleri çekirdeğin güvenli CSS süzgecinden geçer. Geri çağrı e-posta gövdesi işaretlemesi döndürür: asla `script` etiketi ya da olay işleyici özniteliği eklemeyin.

### Kalan ödeme

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_remaining_policy` | `string $policy` (`'pickup'` ya da `'online'`), `int $vehicle_id`. | MHM Rentiva yeni bir rezervasyon için bir aracın kalan ödeme politikasına ihtiyaç duyduğunda. Varsayılan, **Kalan ödeme** ayarıdır. |
| `mhmrentiva_vehicle_owner_side` | `string $side` (`'site'` ya da `'vendor'`, varsayılan `'site'`), `int $vehicle_id`. | MHM Rentiva bir aracı kimin kiraya verdiğini bilmek istediğinde. Ödenmiş bir rezervasyon kendi tarafında kalır; bu yüzden diğer taraftaki bir araca taşınamaz. |
| `mhmrentiva_booking_vehicle_move_refusal` | `string $refusal` (varsayılan `''`), `int $booking_id`, `int $from_vehicle`, `int $to_vehicle`. | Yönetici, para işlenmiş (tahsil edilmiş ya da siparişi yolda) bir rezervasyonu aynı taraftaki başka bir araca taşırken. Taşımayı reddetmek için bir mesaj döndürün: araç kalır, Güncelle'nin geri kalanı kaydedilir ve mesaj gösterilir. MHM Rentiva Pro bunu ödenmiş rezervasyonu bayisinde tutmak için kullanır. |

Rezervasyon, oluşturulduğu politikayı kaydeder; bu yüzden ayarın (ya da bu süzgeçlerin) sonradan değişmesi var olan bir rezervasyonu yeniden yorumlamaz. MHM Rentiva Pro iki süzgeci de kullanır: bir bayinin aracı kalan tutarı çevrimiçi tahsil eder ve bayi tarafında yer alır.

### Bayi komisyonu (MHM Rentiva Pro)

| Süzgeç | Değer ve argümanlar | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_pro_unpaid_processing_methods` | `string[] $methods` (varsayılan `['cod']`), `WC_Order $order`. | Pro, **İşleniyor** durumundaki bir siparişin ödenmiş olup olmadığına karar verirken. Bu ödeme yöntemlerinde İşleniyor, paranın henüz alınmadığı anlamına gelir: komisyon **Tamamlandı** durumunda yazılır ve Tamamlandı'dan İşleniyor'a geri alınan siparişin komisyonu bekletilir. |

### Rezervasyon kilidi

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_booking_lock_wait` | `int $seconds` (varsayılan 10), `int $booking_id`. | Bir rezervasyon üzerindeki karar (iptal, iade ya da kalan ödemenin işlenmesi) rezervasyonun kilidini beklemeden önce. Değer 1 ile 50 saniye arasında tutulur. |

Kilit zamanında alınamazsa rezervasyon meşgul olarak bildirilir.

### Araç kartları

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Varsayılan olarak boştur. | Kiralık bir araç kartı çizilirken, iki kart şablonunda da. İşaretleme, `wp_kses_post()` süzgecinden geçtikten sonra aracın başlığının altına yazdırılır. |

---

## 📐 Bilinmesi Gereken Değişiklikler

- **Tema geçersiz kılmaları.** Şu şablonlar değişti: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` ve `templates/account/booking-detail.php`. Bunlardan birini geçersiz kılan bir tema eski kopyasını korur; kalan ödeme satırları ve yeni kancalar olmaz: geçersiz kılmayı güncelleyin.
- **İadeler.** `Payment\Refunds\Service::process()` ve `processFullRefund()`, rezervasyon meşgulken `WP_Error` döndürebilir.
- **Kaldırılanlar.** `RemainingPaymentHandler::is_stamped()`. Müşteriler alt sayfaları artık `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` ve `rv-cust-detail-page` sarmalayıcılarını yazdırmaz.
- **Sayfa önbelleği.** Güncellemeden sonra sayfa ön belleğinizi temizleyin; böylece 6.4.x ile önbelleğe alınmış sayfalar yeni rezervasyon kartını ve Hesabım işaretlemesini alır.

---

### Bölüm Özeti
- Üç eylem ve yukarıdaki süzgeçler; rezervasyon kartı, rezervasyon ayrıntısı, Hesabım menüsü, e-posta düzeni ve kalan ödeme için desteklenen uzantı noktalarıdır.
- `mhmrentiva_booking_detail_notice` ve e-posta gövdeleriyle yazdırılan içerik süzülür; listeleri ilgili `*_allowed_html` süzgeçleriyle genişletin.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Yeni süzgeçler `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` ve `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Yeni süzgeç `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Sayfa; rezervasyon kutusu, rezervasyon ayrıntısı, Hesabım, yanıt bağlantısı, e-posta düzeni, kalan ödeme ve rezervasyon kilidi kancalarıyla oluşturuldu. |

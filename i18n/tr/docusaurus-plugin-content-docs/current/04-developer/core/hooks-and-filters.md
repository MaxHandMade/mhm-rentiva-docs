---
id: hooks-and-filters
title: Kancalar ve Süzgeçler
sidebar_label: Kancalar ve Süzgeçler
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Bu sayfa, eklenti ve tema geliştiricilerinin müşteriye dönük ekranlarda, e-postalarda ve kalan ödeme akışında kullandığı MHM Rentiva (Lite) uzantı noktalarını listeler. 6.5.0 sürümünden itibaren kullanılabilir; aşağıda "6.6.0'dan beri" ile işaretlenen rezervasyon belgesi, saklama ve ödeme kancaları MHM Rentiva 6.6.0 ile geldi.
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

### `mhmrentiva_legal_doc_sealed`

6.6.0'dan beri. Bir rezervasyonda bir hukuki belge (kiralama sözleşmesi, teslim ya da iade tutanağı) mühürlendikten sonra çalışır.

```php
do_action( 'mhmrentiva_legal_doc_sealed', int $booking_id, array $doc );
```

`$doc`, mühürlenen zarftır.

### `mhmrentiva_agreement_frozen`

6.6.0'dan beri. Kiracının kabul ettiği sözleşme bir rezervasyonda mühürlendikten sonra çalışır.

```php
do_action( 'mhmrentiva_agreement_frozen', int $booking_id, array $doc );
```

`$doc`, mühürlenen `rental_agreement` zarfıdır.

### `mhmrentiva_handover_sealed`

6.6.0'dan beri. Bir teslim ya da iade tutanağı mühürlendikten sonra, kiracıya verilmeden önce çalışır.

```php
do_action( 'mhmrentiva_handover_sealed', int $booking_id, string $type, array $doc );
```

`$type`, `'handover_pickup'` ya da `'handover_return'` değerindedir; `$doc` mühürlenen zarftır.

### `mhmrentiva_handover_delivered`

6.6.0'dan beri. Bir teslim ya da iade tutanağının teslimi kaydedildikten sonra çalışır.

```php
do_action( 'mhmrentiva_handover_delivered', int $booking_id, string $type, array $row );
```

`$row` teslimin kendisidir: `method`, `at`, `to`, `delivered_to_renter`, `test_mode`, `mail_ok` ve `handed_by`.

### `mhmrentiva_setup_finished`

Kurulum sihirbazında **Kurulumu tamamla** düğmesinden sonra, tarayıcı panoya gönderilmeden önce çalışır. 6.8.0'dan itibaren. Parametresi yoktur.

### `mhmrentiva_setup_skipped`

**Sihirbazı atla** seçildikten sonra, tarayıcı panoya gönderilmeden önce çalışır. 6.8.0'dan itibaren. Parametresi yoktur.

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

### Fiyat ve kiralama günü

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_pricing_rule_for_date` | `array $rule`, `int $vehicle_id`, `string $date`, `array $context`. 6.7.0'dan itibaren. | Fiyat takviminden bir günün kuralı seçilirken. Bkz. [Fiyat takvimi](../../03-features-usage/pricing-calendar.md). |
| `mhmrentiva_min_rental_days` | `int $min`, `int $vehicle_id`, `int $start_ts`, `int $end_ts`, `array $context`. 6.7.0'dan itibaren. | En az kiralama günü denetlenirken, her rezervasyon yolunda. 1'in altına inmez. |

### Araç kartları

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Varsayılan olarak boştur. | Kiralık bir araç kartı çizilirken, iki kart şablonunda da. İşaretleme, `wp_kses_post()` süzgecinden geçtikten sonra aracın başlığının altına yazdırılır. |

### İşletme bilgileri ve ülke profilleri

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_business_identity` | `array $identity`, `int $booking_id`. 6.6.0'dan beri. Anahtarlar: `legal_name`, `address`, `tax_id`, `registry_id`, `phone`, `email`, `incident_contact`, `extra` (dizi), `source`, `warnings` (string[]). | Bir rezervasyonun belgelerinin taşıdığı işletme bilgileri okunurken, bir belge mühürlenmeden önce. `'site'` dışındaki bir `source`, bloğu "Aracı platform" başlığıyla açar; `extra['vendor_note']` (düz metin) araç sahibinin bilgileri olarak yazdırılır. MHM Rentiva Pro bunu bir bayinin aracı için kullanır. |
| `mhmrentiva_country_profiles` | `array<string,CountryProfile> $profiles`, profilin `id()` değeriyle anahtarlanır. 6.6.0'dan beri. | Kullanılabilir ülke profilleri toplanırken. `CountryProfile` olmayan ya da kendi `id()` değerinden başka bir anahtarın altında duran girdi dışarıda bırakılır. **Ülke profili** seçicisi yalnızca bir profil kaydedildiğinde görünür. |

Bir `CountryProfile`, `id()`, `label()`, `recommended()`, `fields()` ve `register()` yöntemlerini uygular.

### Rezervasyon belgeleri ve kayıtları

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_legal_doc_render` | `string $html`, `string $doc_type`, `array $doc`, `string $context` (`'email'` ya da `'print'`). 6.6.0'dan beri. | Bir belgenin HTML'si oluşturulurken. Sonuç `wp_kses_post()` süzgecinden geçer. |
| `mhmrentiva_legal_doc_type_labels` | `array<string,string> $labels`, belge türü => ad. 6.6.0'dan beri. | Bir belge türünün adına ihtiyaç duyulduğunda. |
| `mhmrentiva_legal_doc_export_payload` | `array $payload`, `array $doc`. 6.6.0'dan beri. | Bir belge kişisel veri dışa aktarımına girerken. `$payload`, belgenin personel ve ek sürücüler olmadan içeriğidir. |
| `mhmrentiva_handover_validate` | `WP_Error $errors` (başlangıçta boş), `string $type`, `array $payload`, `int $booking_id`. 6.6.0'dan beri. | Bir teslim ya da iade tutanağı mühürlenmeden önce. Eksik her öğe için, iletisi öğeyi adlandıran bir hata ekleyin; personel yazılı bir gerekçeyle devam edebilir. |
| `mhmrentiva_handover_notice` | `string $text` (düz metin), `string $key`, `int $booking_id`. 6.6.0'dan beri. | **Teslim ve iade** kutusunun bir notu gösterilirken. `$key`, `'no_agreement'`, `'no_pickup_doc'`, `'contactless_not_electronic'` ya da `'found_items'` değerindedir. |

Belge türleri `rental_agreement`, `agreement_addendum`, `handover_pickup` ve `handover_return`'dür.

### Saklama kilidi

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_legal_lock_allows_delete` | `bool $allows` (varsayılan `false`), `int $booking_id`, `string $until` (rezervasyonun artık tutulmadığı ilk gün). 6.6.0'dan beri. | Ayarladığınız saklama süresi içindeki bir rezervasyon çöpe taşınmak, silinmek ya da anonimleştirilmek üzereyken. Tarihinden önce gitmesine izin vermek için `true` döndürün, örneğin kendi temizlik aracınızdan. |

### Ön ödeme bildirimi ve banka havalesi süresi

| Süzgeç | Değer ve bağımsız değişkenler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_prepayment_notice_text` | `string $text` (düz metin, tutar doldurulmuş), `array $context`: `surface` (`'checkout'` ya da `'order_pay'`), `amount`, `currency` ve order-pay'de `order_id`. 6.6.0'dan beri. | Ön ödeme bildirimi metni oluşturulurken. |
| `mhmrentiva_transfer_payment_methods` | `string[] $methods`, WooCommerce ağ geçidi kimlikleri, varsayılan `array( 'bacs' )`. 6.6.0'dan beri. | **Banka havalesi ödeme süresi (dakika)** değerini hangi ödeme yöntemlerinin alacağına karar verilirken. |

### Kurulum sihirbazı

| Süzgeç | Değer ve parametreler | Ne zaman çalışır |
| :--- | :--- | :--- |
| `mhmrentiva_setup_steps` | `array $steps` (anahtar adım kimliği), `int $api_version` (`SetupSteps::API_VERSION`, 1). 6.8.0'dan itibaren. | Kurulum sihirbazının adımları okunurken. Bir tema, eklentinin adımlarının yerine kendininkileri koyabilir. |

Her adım `label`, `render` (çağrılabilir), `is_complete` (çağrılabilir), `capability` ve isteğe bağlı `save` (adım formunun `admin_post_*` işleyicisi) ile `enqueue` (yalnız adım açıkken dosya yükler) alanlarını taşır. Kimlik, `sanitize_key()` sonucunda değişmeyen ve sayı olmayan bir metin olmalıdır. Etiketi, yetkisi, çağrılabilir `render` ya da `is_complete` alanı eksik adım atlanır. Geçerli adım kalmazsa eklentinin kendi adımları kullanılır.

---

## 🚙 Örnek araçlar (tema paketleri için) {#sample-vehicles-api}

6.8.0'dan itibaren. Sınıflar `MHMRentiva\Admin\Vehicle\Samples` ad alanındadır.

**`SampleVehicles::create( array $record, array $image_ids )`** yayında bir örnek araç oluşturur; kimliğini ya da `WP_Error` döndürür. `$record` anahtarları: `token` (çalıştırma kimliği), `key` ve `title` (ikisi zorunlu), `content`, `excerpt`, `category`, `brand`, `model`, `year`, `price`, `seats`, `transmission`, `fuel`, `features`, `featured`. İlk görsel kapak, kalanları galeridir.

- Aynı `key` ile ikinci çağrı var olan aracı döndürür ve **verdiğiniz fotoğrafları almaz**. Fotoğraf yüklemeden önce aracın var olup olmadığına bakın.
- Araç `SampleVehicles::META` (`_mhmrentiva_sample`) meta anahtarıyla işaretlenir. Araçları başka yolla işaretlemeyin.
- `SampleVehicles::is_sample( $vehicle_id )` ve `SampleVehicles::count()` sitede ne olduğunu söyler.

**`SampleGate::refuses( $vehicle_id )`**, araç örnek olduğu için geçerli kullanıcı onu kiralayamıyorsa doğru döner. Yalnız `manage_options` yetkisi olanlar kiralayabilir. **`SampleGate::message()`** ziyaretçiye gösterilen cümleyi döndürür. Kendi kodunuzun ziyaretçiye kiralama yaptırdığı her yerde bunu sorun.

**REST** (yöneticiler, `manage_options`):

| Yöntem ve yol | Ne yapar |
| :--- | :--- |
| `GET /wp-json/mhm-rentiva/v1/sample-vehicles` | `groups` (`deletable`, `changed`, `booked`), `count` ve `own` (sizin eklediğiniz araçlar) döndürür. |
| `DELETE /wp-json/mhm-rentiva/v1/sample-vehicles` | Dokunulmamış örnekleri ve `also` dizisinde kimliği verilen değiştirilmiş örnekleri siler. İstek başına en çok 5; `remaining` 0'dan büyükse yeniden çağırın. Ayrıca `deleted`, `kept`, `failed`, `kept_media` ve yeni listeyi döndürür. |

---

## 📐 Bilinmesi Gereken Değişiklikler

- **Tema geçersiz kılmaları.** Şu şablonlar değişti: `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` ve `templates/account/booking-detail.php`. Bunlardan birini geçersiz kılan bir tema eski kopyasını korur; kalan ödeme satırları ve yeni kancalar olmaz: geçersiz kılmayı güncelleyin.
- **İadeler.** `Payment\Refunds\Service::process()` ve `processFullRefund()`, rezervasyon meşgulken `WP_Error` döndürebilir.
- **Kaldırılanlar.** `RemainingPaymentHandler::is_stamped()`. Müşteriler alt sayfaları artık `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` ve `rv-cust-detail-page` sarmalayıcılarını yazdırmaz.
- **Sayfa önbelleği.** Güncellemeden sonra sayfa ön belleğinizi temizleyin; böylece 6.4.x ile önbelleğe alınmış sayfalar yeni rezervasyon kartını ve Hesabım işaretlemesini alır.

---

### Bölüm Özeti
- Yukarıdaki eylemler ve süzgeçler; rezervasyon kartı, rezervasyon ayrıntısı, Hesabım menüsü, e-posta düzeni, kalan ödeme, rezervasyon belgeleri, saklama kilidi ve ön ödeme bildirimi için desteklenen uzantı noktalarıdır.
- `mhmrentiva_booking_detail_notice` ve e-posta gövdeleriyle yazdırılan içerik süzülür; listeleri ilgili `*_allowed_html` süzgeçleriyle genişletin.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Kurulum sihirbazı süzgeci ve eylemleri; örnek araç sınıfları ve REST yolu. |
| 23.12.2026 | 6.7.0 | Yeni süzgeçler: `mhmrentiva_pricing_rule_for_date` ve `mhmrentiva_min_rental_days`. |
| 14.12.2026 | 6.6.0 | Yeni eylemler `mhmrentiva_legal_doc_sealed`, `mhmrentiva_agreement_frozen`, `mhmrentiva_handover_sealed` ve `mhmrentiva_handover_delivered`; yeni süzgeçler `mhmrentiva_business_identity`, `mhmrentiva_country_profiles`, `mhmrentiva_legal_doc_render`, `mhmrentiva_legal_doc_type_labels`, `mhmrentiva_legal_doc_export_payload`, `mhmrentiva_handover_validate`, `mhmrentiva_handover_notice`, `mhmrentiva_legal_lock_allows_delete`, `mhmrentiva_prepayment_notice_text` ve `mhmrentiva_transfer_payment_methods`. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Yeni süzgeçler `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` ve `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Yeni süzgeç `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Sayfa; rezervasyon kutusu, rezervasyon ayrıntısı, Hesabım, yanıt bağlantısı, e-posta düzeni, kalan ödeme ve rezervasyon kilidi kancalarıyla oluşturuldu. |

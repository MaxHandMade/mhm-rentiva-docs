---
id: notification-templates
title: Bildirim Şablonları
sidebar_label: Bildirim Şablonları
sidebar_position: 9
slug: /core-configuration/notification-templates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Bildirim Şablonları sekmesi, müşterilere ve yöneticilere giden tüm e-posta içeriklerini (HTML) özelleştirebileceğiniz, test edebileceğiniz ve "Altın Standart" (Gold Standard) tasarımına geri dönebileceğiniz merkezdir. **MHM Rentiva > Ayarlar > Bildirim şablonları** altından ulaşılır. Bir alan boşsa sistem Altın Standart düzenini kullanır.

---

## 🛠️ Yönetim Araçları

Sayfanın sağ üst kısmında iki kritik buton bulunur:
- **E-posta ayarları:** Gönderen ismi ve renk gibi global ayarlara hızlı geçiş sağlar.
- **Gold Standard'ı geri yükle:** Şablonlarda yapılan hataları düzeltmek veya orijinal profesyonel tasarıma dönmek için kullanılır.

---

## 📂 Şablon Kategorileri

Bildirimler sekmeler altında gruplanmıştır:

### 1. Rezervasyon bildirimleri
Müşterinin kiralama süreciyle ilgili temel mesajlar. Her birinin kendi **Etkin** anahtarı (uygun olduğunda), **Konu** ve **İçerik (HTML)** alanı vardır:
- **Yeni rezervasyon e-postası:** Rezervasyon oluşturulduğunda müşteriye gider. Varsayılan konusu "Rezervasyon alındı: #…" şeklindedir — rezervasyon alınmıştır, henüz onaylanmış değildir; onay, ödeme geldiğinde durum e-postasıyla müşteriye ulaşır.
- **Rezervasyon durumu değişikliği e-postası:** Onaylandı, Beklemede gibi durum güncellemeleri.
- **Yönetici bildirim e-postası:** Yeni rezervasyon geldiğinde size giden uyarı (alıcı adresini siz seçersiniz).
- **Otomatik iptal e-postası:** Ödeme süresi dolduğunda gider.
- **Manuel iptal e-postası:** Personel bir rezervasyonu iptal ettiğinde gider.
- **Size giden iptal e-postası:** yöneticiye giden iptal e-postası kopyasının, müşterinin metni yerine sizin için yazılmış kendi metni vardır.
- **Her iptalde tek bildirim** (6.6.1'den beri): bir rezervasyon MHM Rentiva'nın iptal akışıyla (Hesabım'dan iptal, kapora ekranı ya da iade incelemesi) iptal edildiğinde yalnızca iptal bildirimini alırsınız, ayrıca **Durum değişikliği (yönetici)** postasını almazsınız. Düzenleme ekranından durum değişikliği, otomatik iptal ve iptal edilen WooCommerce siparişi **Durum değişikliği (yönetici)** postasını göndermeye devam eder.
- **Teslim alma hatırlatma e-postası:** Teslim almadan kısa süre önce gider; teslim alma ve dönüşü listeler.
- **Müşteri karşılama e-postası:** Müşterinin ilk rezervasyonundan sonra gider.
- **Kalan ödeme e-postaları:** çevrimiçi kalan ödeme için dört müşteri e-postası (bkz. [Kalan Ödeme](./payments.md#remaining-payment)). Her birinin yalnızca **Etkin** anahtarı vardır; metinleri burada düzenlenmez.
  - **Kalan ödeme hatırlatması (müşteri):** ödeme son tarihinden 24 saat önce gider.
  - **İptal: kalan ödeme alınmadı (müşteri):** ödenmeyen kalan tutar rezervasyonu iptal ettiğinde gider.
  - **Rezervasyon değişti: kalan ödeme (müşteri):** ekibinizin yaptığı bir değişiklik ödeme son tarihini kaydırdığında gider; rezervasyon otomatik iptal edilmez.
  - **İptalden sonra gelen ödeme (müşteri):** rezervasyon iptal edildikten sonra bir ödeme geldiğinde gider.
  Ödeme bağlantısının kendisi, bir rezervasyonda **Ödeme bağlantısı gönder**'e bastığınızda **Kalan ödeme bağlantısı (müşteri)** ile gönderilir.
- **Kiralama belgesi e-postaları** (6.6.0'dan beri): bir rezervasyon belgesini taşıyan üç müşteri e-postası; belgeyi kiracıya rezervasyonun **Belgeler** ya da **Teslim ve iade** kutusundan verdiğinizde gider (bkz. [Kiralama Belgeleri](../03-features-usage/rental-documents.md)):
  - **Kira sözleşmesi nüshası (müşteri):** kiracının kabul ettiği sözleşmenin nüshası.
  - **Araç teslim tutanağı (müşteri):** teslimde aracın durumunu gösteren tutanak.
  - **Araç iade tutanağı (müşteri):** iadede aracın durumunu gösteren tutanak.
- **Rezervasyon talebi e-postaları** (6.9.0 sürümünden beri): [Teslimde ödeme](./payments.md#pay-at-pickup) için üç müşteri e-postası. Bu ödeme türü seçiliyken listelenir; konularını ve metinlerini değiştirebilirsiniz. Başka bir ödeme türü seçtiğinizde bekleyen talepler bu e-postaları yine alır.
  - **Rezervasyon talebi alındı (müşteri):** müşteri talep gönderdiğinde yeni rezervasyon e-postasının yerine gider.
  - **Rezervasyon talebi onaylandı (müşteri):** talebi onayladığınızda gider.
  - **Rezervasyon talebi onaylanmadı (müşteri):** talebi reddettiğinizde ya da süresinde yanıtlamadığınızda gider.

Bu alanlarda gördüğünüz konu ve içerik, gönderilenin kendisidir. Ayarlar ekranını eski bir varsayılan konuyla kaydettiyseniz yeni varsayılan konu görünür ve kullanılır; kendi yazdığınız konu korunur.

### 2. İade e-postaları
İade süreçlerine özel şablonlar:
- **Müşteri iade e-postası:** İade edilen tutar, rezervasyon numarası ve paranın müşteriye nasıl ulaşacağı.
- **Yönetici iade e-postası:** Muhasebe ve operasyon takibi için yöneticiye giden bilgi.

İade havale ya da nakit gibi yollarla elle geri ödendiğinde müşteri, WooCommerce'in "siparişiniz iade edildi" e-postası yerine MHM Rentiva'nın "iade size manuel olarak aktarılacaktır" e-postasını alır. MHM Rentiva e-postası kapalıysa ya da rezervasyonda geçerli bir adres yoksa WooCommerce'inki eskisi gibi gönderilir. Ödeme ağ geçidinin kendisinin geri verdiği iadede WooCommerce e-postası değişmez. İadenin elden transferini onayladığınızda müşteriye ikinci bir e-posta gider: "… tutarındaki iadeniz size aktarıldı"; bir referans yazdıysanız aktarım referansı da eklenir.

### 3. Mesaj ve Bayi bildirimleri (Pro)
> Bu sekmeler **MHM Rentiva Pro** etkin olduğunda görünür.

- **Mesaj Bildirimleri:** Personele yeni mesaj uyarısı, müşteriye yanıt e-postası ve otomatik teyit.
- **Bayi Bildirimleri:** Bayi pazaryeri için e-postalar. **Rezervasyon Bildirimleri** bölümü (**Yeni rezervasyon (bayi)** ve **Rezervasyon durumu değişti (bayi)**) şu yer tutucuları kabul eder: `{{customer.name}}`, `{{vehicle.title}}`, `{{booking.display_id}}`, `{{booking.pickup_date}}`, `{{booking.return_date}}`, `{{booking.total_price}}`, `{{booking.service_type_label}}` (hizmet türü, **Araç Kiralama** ya da **Transfer**), `{{booking.payment_status_label}}` ve `{{status_change.new_status_label}}`. Kendi yazdığınız gövdede transfer güzergâh tablosu yoktur; varsayılan şablon transferlerde bir tablo gösterir.
- Bayinin kendi yaptığı durum değişikliği kendisine e-postayla bildirilmez. Sistemin yaptığı değişiklik (süresi dolan rezervasyonun iptali, tamamlanma) bayiye her zaman ulaşır.
- **Bayi Hesabı** şablonları (**Konu** ve **İçerik (HTML)** ile düzenlenir; **Etkin** anahtarları yoktur): **Bayi Onaylandı**, **Bayi Reddedildi**, **Bayi Askıya Alındı**, **Site Uyarısı** (site bayiyi uyardığında yalnızca bayiye gider), **Bayilik İptal Edildi** (site bayilik durumunu iptal edip hesabı engellediğinde bir kez gider), **Banka Bilgisi Site Tarafından Kaydedildi** (bayiliği iptal edilmiş bir bayiye, site banka bilgilerini her kaydettiğinde gider), **Başvuru Alındı** ve **Yeni Başvuru (Yönetici)**.
- **Transfer e-postaları (Pro).** Transfer akışı gönderir. **Etkin** anahtarları yoktur ve metinleri bu sayfada düzenlenmez: **Uçuş rötarı çakışması (bayi)** ve **Uçuş rötarı çakışması (yönetici)** (bildirilen uçuş rötarı aracın sonraki rezervasyonuna taşar), **Araç değişikliği (müşteri)** (müşteriye yedek aracı sorar), **Araç değişikliği (bayi ve yönetici)** (müşterinin yanıtı ya da ekibin onayı) ve **Müşteriyi arayın (bayi ve yönetici)** (teslime iki saatten az kaldı ve müşteri onaylamadı).

### 4. E-posta ön izleme
Aşağıya bakın.

---

## 🔍 E-posta Önizleme ve Test

Şablonların canlı halini kontrol etmek için **E-posta ön izleme** sekmesini kullanın:
- **Canlı Önizleme:** E-postanın müşterinin gelen kutusunda nasıl görüneceğini gösterir.
- **Test Gönderimi:** Belirli bir şablonu seçip istediğiniz bir adrese "Test e-postası" göndererek gönderimi doğrulayabilirsiniz.

---

## 🎨 Şablonlarda Kutular ve Düğmeler

Şablon içeriği kutular (`div`), düğme görünümlü bağlantılar (`cta-button` sınıfı) ve küçük yazı kullanabilir. Bunlar e-postada sınıflarını ve biçimlerini korur; böylece düğme ya da bilgi kutusu düz bağlantı yerine tasarlandığı gibi görünür. Betikler, olay işleyicileri ve betik adresleri yine kaldırılır. Geliştiriciler izin verilen HTML'i `mhmrentiva_email_layout_allowed_html` süzgeciyle genişletebilir (bkz. [Kancalar ve Süzgeçler](../04-developer/core/hooks-and-filters.md)).

---

## 🏷️ Kullanılabilir Dinamik Etiketler (Placeholders)

Şablon içeriklerine `{}` parantezleri içinde aşağıdaki kodları ekleyerek verilerin otomatik gelmesini sağlayabilirsiniz. Etiket listesi her sekmenin üstünde de yazılıdır. Tam liste [E-posta ve Bildirimler](./emails.md) sayfasındadır:
- `{booking_id}`: Rezervasyon numarası.
- `{vehicle_title}`: Araç adı.
- `{pickup_date}` / `{dropoff_date}`: Tarihler.
- `{pickup_time}` / `{return_time}`: Saatler.
- `{pickup_datetime}` / `{return_datetime}`: Tarih ve saat birlikte (saat kayıtlı değilse yalnızca tarih).
- `{total_price}`: Toplam tutar.
- `{contact_name}` / `{salutation_name}`: Müşteri adı; ikincisi selamlama içindir ve ad yoksa "değerli müşterimiz" yazar.
- `{site_name}`: Sitenizin adı.
- Yalnız üç rezervasyon talebi e-postasında: `{request_reference}` (rezervasyon numarası; birden çok araç birlikte istendiyse aracın adıyla), `{request_deadline}` (son yanıt saati), `{request_due_label}` ve `{request_due}` (teslimde ödenecek tutarın etiketi ve kendisi) ile `{request_note_received}`, `{request_note_approved}`, `{request_note_declined}` (ödemenin durumuna göre değişen cümle, örneğin "Şimdi ödemeniz gereken bir tutar yok.").

**Değerler düz metin olarak basılır.** Bir etiketin e-posta gövdesine koyduğu değer (müşteri adı, araç başlığı, mesaj) HTML olarak değil metin olarak basılır; bir ada yazılmış bağlantı ya da biçimlendirme e-postada bağlantıya dönüşmez. Adı `url` ile biten etiketler (örneğin `{my_account_url}`) bağlantı adresi olarak süzülür. Konu satırı değişmedi. MHM Rentiva Pro'nun kayıtlı e-posta gövdeleri (bayi, mesaj, ödeme ve araç e-postaları) Pro 6.7.2'den itibaren aynı şekilde çalışır.

**Havale son tarihi.** Otomatik iptal açıkken, havale ile verilen siparişte müşterinin rezervasyon e-postası havalenin en geç gönderileceği saatle biter. Bilgi gövdenin sonuna eklenir; düzenlenmiş bir gövde de onu korur (bkz. [Ödemeler](./payments.md)).

![Havale son tarihli rezervasyon e-postası](/img/docs/screens/email-transfer-deadline.webp)

*Havale ile verilen rezervasyonun e-postası, sonunda havale son gönderim kutusuyla*

---

## ✉️ Rezervasyondan müşteriye e-posta gönderme

Bir rezervasyonun düzenleme ekranındaki **Müşteriye e-posta gönder** kutusunda bir tür seçersiniz: Rezervasyon onayı, Rezervasyon hatırlatması, Rezervasyon iptali veya Özel ileti. Konu ve gövde buradaki şablondan dolar ve göndermeden önce değiştirebilirsiniz. Değiştirilmemiş şablon otomatik e-postayla aynı gider; konuyu değiştirirseniz e-postanın başlığı o olur. Gönderim kapalıysa ya da test kipindeyse kutu bunu söyler; müşteri bildirimleri kapattıysa bir not düşülür. Gönderim rezervasyon geçmişine yazılır.

---

![Ayarlar > Bildirim Şablonları sekmesi](/img/docs/screens/settings-email-templates.webp)

*Ayarlar > Bildirim şablonları sekmesi, şablon listesi ve önizleme aracı*

---

### Bölüm Özeti
- **Gold Standard** ile profesyonel bir e-posta tasarımıyla başlayın.
- **Dinamik Etiketler** ile mesajları kişiselleştirin.
- **Önizleme Aracı** ile hataları yayına girmeden önce düzeltin.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| XX.01.2027 | 6.9.0 | Rezervasyon talebinin üç e-postası ve etiketleri. |
| 15.12.2026 | 6.6.1 | MHM Rentiva'nın iptal akışıyla yapılan iptal, yöneticiye iki yerine tek bildirim gönderir. |
| 14.12.2026 | 6.6.0 | Üç kiralama belgesi e-postası eklendi: Kira sözleşmesi nüshası, Araç teslim tutanağı ve Araç iade tutanağı (müşteri). |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Etiket değerleri düz metin olarak basılır; rezervasyon e-postasının sonunda havale son tarihi. |
| 02.12.2026 | 6.5.1 | Yöneticiye giden iptal e-postası kopyasının kendi metni var. |
| 01.12.2026 | 6.5.0 | Dört kalan ödeme e-postası, şablonlarda kutular ve düğmeler ve bayi yer tutucu listesi eklendi. |
| 18.11.2026 | 6.4.0 | Şablon türleri, tarih-saat etiketleri, `{salutation_name}`, yeni rezervasyon konusu "Rezervasyon alındı", elle yapılan iadelerde iade e-postaları ve "Müşteriye e-posta gönder" kutusu belgelendi. |
| 19.03.2026 | 4.21.2 | Bildirim Şablonları dökümanı 4 farklı sekme ve önizleme aracı detaylarıyla oluşturuldu. |

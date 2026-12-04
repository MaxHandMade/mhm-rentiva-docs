---
id: booking-settings
title: Rezervasyon Yönetimi (Ayarlar)
sidebar_label: Rezervasyon Yönetimi
sidebar_position: 3
slug: /core-configuration/booking-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Rezervasyon Yönetimi sekmesi, kiralama sürecinin zamanlama kurallarını, otomatik iptal mekanizmalarını ve e-posta bildirim tercihlerini yapılandırdığınız alandır. **MHM Rentiva > Ayarlar > Rezervasyon Yönetimi** altından ulaşılır.

---

## 📋 Temel Rezervasyon Ayarları

- **Varsayılan Kiralama Günleri:** Rezervasyon formunda (frontend) tarih seçilmeden önce varsayılan olarak seçili gelecek kiralama süresidir (Örn: 1 Gün). Arama çubuğu da bu değerle açılır (en az kiralama süresinin altına inmez); eskiden sabit 3 günle açılırdı. Araç sayfasındaki rezervasyon kartı da bunu izler. Değer, en az ve en çok kiralama günü arasında kalır.

---

## ⏳ Zaman Yönetimi Ayarları

Rezervasyonların yaşam döngüsü ve operasyonel hazırlık süreleri buradan yönetilir.

- **İptal Son Tarihi (Saat):** Rezervasyon başlamadan ne kadar süre öncesine kadar müşterinin iptal hakkı olduğunu belirler (Örn: 24 Saat).
- **Ödeme Son Tarihi (Dakika):** Rezervasyon oluşturulduktan sonra ödemenin tamamlanması için tanınan süredir. `0` girilirse süre sınırı devre dışı kalır.
- **Otomatik İptal'i Etkinleştir:** Ödeme süresi dolan rezervasyonların sistem tarafından otomatik olarak "İptal Edildi" statüsüne alınmasını sağlar. Bu ayar açıkken havale ile ödeyen müşteri, havaleyi en geç ne zaman göndermesi gerektiğini (rezervasyon anı + **Ödeme Son Tarihi (Dakika)**) teşekkür sayfasında ve rezervasyon e-postasının sonunda görür. Bkz. [Ödemeler](./payments.md).
- **Kalan ödeme:** Kapora ödenen bir rezervasyonun geri kalanının nasıl tahsil edileceği. **Teslimde** (varsayılan) eskisi gibi çalışır. **Çevrimiçi, ücretsiz iptal süresi bitene kadar** seçildiğinde müşteri kalanı ücretsiz iptal süresi bitmeden bir ödeme bağlantısıyla öder; o son tarihte hâlâ ödenmemiş rezervasyon iptal edilir ve kapora iade edilmez. Ayarı Çevrimiçi olarak kaydetmek neyin değiştiğini anlatan bir uyarı gösterir. Var olan rezervasyonlar yapıldıkları koşulları korur. Bkz. [Kalan Ödeme](./payments.md#remaining-payment).
- **Tampon Süresi (Dakika):** İki rezervasyon arasına eklenen "hazırlık ve temizlik" payıdır. Bu süre içinde araç takvimde meşgul görünür.

---

![Ayarlar > Rezervasyon Yönetimi sekmesi](/img/docs/screens/settings-booking.webp)

*Ayarlar > Rezervasyon Yönetimi sekmesi, süreler ve "Çevrimiçi" seçili Kalan ödeme alanı*

---

## 🔔 Bildirim Ayarları

Süreçteki kritik adımlarda gönderilecek otomatik e-posta bildirimlerini kontrol eder.

- **Onay E-postaları Gönder:** Rezervasyon onaylandığında müşteriye otomatik bilgi gider.
- **Hatırlatma E-postaları Gönder:** Rezervasyon başlangıç saatinden önce müşteriye hatırlatma e-postası gönderilir.
- **Yönetici Bildirimleri:** Yeni bir rezervasyon oluşturulduğunda site yöneticisine e-posta bildirimi gider.
- **Otomatik İptal E-postası Gönder:** Ödeme zaman aşımı nedeniyle sistem tarafından iptal edilen kayıtlar için müşteriye bilgilendirme yapılır.

Çevrimiçi kalan ödeme akışının dört e-postasının kendi **Etkin** anahtarları [Bildirim Şablonları](./notification-templates.md) sayfasındadır.

---

## 📜 Kiralama Sözleşmesi

Müşterinin rezervasyondan önce rezervasyon formunda okuyup kabul ettiği sözleşme.

- **Kiralama sözleşmesi zorunlu olsun:** Açıkken müşteriler rezervasyondan önce sözleşmeyi kabul etmek zorundadır. Kabul zamanı ve kabul edilen metnin sürümü rezervasyonla birlikte kaydedilir. Varsayılan olarak kapalıdır; böylece güncelleme yapan site rezervasyon formunu olduğu gibi korur.
- **Sözleşme metni:** Hazır şablonu kullanmak için boş bırakın (yedi bölüm; Türkçe sitelerde çevirili). Şablon bir başlangıçtır, hukuki görüş değildir: işletmenize ve yerel mevzuata göre gözden geçirip düzenleyin. Biçim: `# Başlık`, `**kalın**`, `- madde`, `---` çizgi.

Açıkken olanlar:

- Rezervasyon formu, ek hizmetlerin altında kaydırılabilir bir **Kiralama sözleşmesi** kutusu ve "Kiralama sözleşmesini okudum ve kabul ediyorum." işaret kutusu gösterir. İşaretsiz rezervasyon, tarayıcıda ve sunucuda reddedilir. Bkz. [Rezervasyon formu](../03-features-usage/shortcodes/booking-form.md).
- Metni değiştirirseniz, sayfası değişiklikten önce açık ya da önbellekte olan müşteriden sayfayı yenileyip yeni metni incelemesi istenir.
- Rezervasyon düzenleme ekranında **Müşteri hesabı** kutusu, tarih ve sürümle birlikte "Kiralama sözleşmesi: Kabul edildi" gösterir. Elle girdiğiniz rezervasyonda "Kabul kaydı yok (yönetici rezervasyonu)" yazar.
- Kabul kaydı kişisel veri dışa aktarımında da yer alır ("Kiralama sözleşmesi kabul edildi").
- Sözleşme transfer rezervasyonlarında gösterilmez.

---

## 💡 Teknik Notlar

:::important Cron Bağımlılığı
"Otomatik İptal" ve "Hatırlatma E-postaları" fonksiyonlarının çalışması için WordPress Cron sisteminin aktif olması gereklidir. Bu görevleri **Ayarlar > Cron İş Monitörü** sekmesinden takip edebilirsiniz.
:::

---

### Bölüm Özeti
- **Zaman Yönetimi** ile ödeme ve iptal kurallarını netleştirin.
- **Tampon Süresi (Buffer)** ile operasyonel hazırlığınıza zaman ayırın.
- **Otomatik Bildirimler** ile müşteri ve yönetici arasındaki iletişimi otomatize edin.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 03.12.2026 | 6.5.2 | Varsayılan kiralama günleri en az ve en çok gün arasında kalır; otomatik iptal açıkken havale müşterisi son ödeme saatini görür. |
| 02.12.2026 | 6.5.1 | Varsayılan kiralama günleri artık arama çubuğunu ve araç sayfasındaki rezervasyon kartını da belirler. |
| 01.12.2026 | 6.5.0 | Kalan ödeme ayarı eklendi. |
| 18.11.2026 | 6.4.0 | Kiralama sözleşmesi bölümü eklendi. |
| 19.03.2026 | 4.21.2 | Rezervasyon Yönetimi dökümanı panel ekran görüntüsü ve kod analizine göre güncellendi. |

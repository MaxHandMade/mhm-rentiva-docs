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
- **Ödeme son tarihi (dakika):** Rezervasyon oluşturulduktan sonra ödemenin tamamlanması için tanınan süredir; rezervasyonun yapıldığı andan itibaren sayılır. En az 5 dakikadır. Geç ödeme yüzünden rezervasyonların iptal edilmesini istemiyorsanız bir sayı girmek yerine **Otomatik iptali etkinleştir** seçeneğini kapatın.
- **Banka havalesi ödeme süresi (dakika):** Banka havalesiyle ödeyen müşteriye ödemenin onaylanması için tanınan süredir (5 ile 10080 dakika arası). Boş bırakılırsa ödeme son tarihini izler. Araç bu süre boyunca tutulur; ödeme onaylanmazsa (otomatik iptal açıkken) rezervasyon otomatik olarak iptal edilir. Havaleleri mesai saatlerinde onaylıyorsanız süreyi uzun tutun (örneğin 1440 = 24 saat); aksi halde gece gelen ödemeler iptal edilir. Daha uzun bir süre, ödeme yapmayan birinin aracı daha uzun süre tutabileceği anlamına da gelir. 6.6.0'dan beri. Bkz. [Ödemeler](./payments.md).
    - 6.10.0'dan itibaren **ilk kurulum** 1440 dakikayla (24 saat) başlar. MHM Rentiva'yı zaten kullanan site kendi değerini korur; bu değer bir günden kısaysa yönetim ekranı bir kez sorar: **Havaleye 24 saat ver** ya da **… dakika kalsın**.
    - Alış saati daha önceyse süre alış saatinde biter.
- **Otomatik iptali etkinleştir:** Ödeme süresi dolan rezervasyonların sistem tarafından otomatik olarak "İptal Edildi" statüsüne alınmasını sağlar. Bu ayar açıkken havale ile ödeyen müşteri, havaleyi en geç ne zaman göndermesi gerektiğini (rezervasyon anı + **Ödeme Son Tarihi (Dakika)**) teşekkür sayfasında ve rezervasyon e-postasının sonunda görür. Bkz. [Ödemeler](./payments.md).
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
- 6.6.0'dan beri müşterinin kabul ettiği metin, rezervasyon yapılırken bir belge olarak mühürlenir; böylece kiracıya sonradan birebir bir nüsha verebilirsiniz. Mühürleme başarısız olursa rezervasyon ve ödemesi yine tamamlanır; rezervasyonun **Belgeler** kutusu sonradan mühürlemek için bir düğme sunar. Bkz. [Kiralama Belgeleri](../03-features-usage/rental-documents.md).

---

## 🧾 Ön ödeme (kapora) bildirimi {#-prepayment-notice}

![Ayarlar > Rezervasyon Yönetimi: Ön ödeme (kapora) bildirimi](/img/docs/screens/settings-prepayment-notice.webp)

Müşteriye, rezervasyonu vermeden önce ön ödemeyi kabul ettiği tutarı bildirir. Her onay rezervasyonla birlikte kaydedilir. Varsayılan olarak kapalıdır; böylece güncelleme yapan site ödeme sayfasını olduğu gibi korur. 6.6.0'dan beri.

- **Ön ödeme bildirimini göster:** Bildirimi ödeme sayfasında rezervasyonu onaylayan düğmenin üstünde ve sonradan ödenen rezervasyonun ödeme sayfasında gösterir. Kalan tutar ödenirken gösterilmez.
- **Nasıl onaylanır:** **Metin olarak gösterilir** (müşteri yalnızca okur) ya da **Müşteri bir kutuyu işaretler** (kutu işaretlenmeden rezervasyon verilemez).
- **Bildirim metni:** Varsayılan cümleyi kullanmak için boş bırakın. `{prepayment_amount}`, rezervasyon verilirken ödenecek tutarla değiştirilir (kapora alınıyorsa kapora tutarı).

Her gösterim rezervasyona kaydedilir: nerede gösterildiği, metin, tutar, onay ve sayfanın bildirimi gerçekten gösterip göstermediği. Temanız bildirimi ödeme sayfasından kaldırırsa kayıtta "doğrulanamadı" yazar. Bkz. [Ödemeler](./payments.md) ve [Kiralama Belgeleri](../03-features-usage/rental-documents.md) sayfasındaki rezervasyonun **Belgeler** kutusu.

---

## 🏢 İşletme bilgileri ve rezervasyon kayıtları

![Ayarlar > Rezervasyon Yönetimi: İşletme bilgileri ve rezervasyon kayıtları](/img/docs/screens/settings-business-details.webp)

Rezervasyon belgelerinin işletmeyi nasıl andığı ve bu belgelerin ne kadar saklanacağı. 6.6.0'dan beri. Buradaki her şey boş ya da kapalı başlar; siz doldurana kadar güncelleme hiçbir şeyi değiştirmez.

- **İşletmenin resmî unvanı:** Araçları kiraya veren işletmenin tescilli adı.
- **İşletme adresi:** Birden çok satır girilebilir.
- **Vergi numarası**, **Ticaret sicil numarası**, **İşletme telefonu**, **İşletme e-postası**.
- **Arıza ve kaza iletişimi:** Kiracının arıza ya da kazadan sonra arayacağı kişi veya numara, örneğin her saat ulaşılabilen bir telefon.
- **Rezervasyon belgelerini sakla (yıl):** 0 ile 10 arası. Varsayılan **0**, saklama kilidini kapalı tutar. 0'dan büyükse, belge taşıyan bir rezervasyon bu kadar yıl silinemez ve anonimleştirilemez. Sayıyı düşürmek, mevcut belgeler için belirlenmiş tarihi kısaltmaz. Kilidin nasıl işlediği ve bir yöneticinin onu nasıl kaldırdığı [Kiralama Belgeleri](../03-features-usage/rental-documents.md) sayfasında anlatılır.
- **Ülke profili:** Yalnızca bir eklenti profil kaydettiğinde görünür. Bir ülkenin belge alanlarını ekler ve önerdiği ayarları gösterir; siz uygulayana kadar hiçbir şey değişmez. Seçtiğiniz profilin eklentisi kapatılırsa seçim kalır ve "(eklentisi etkin değil)" yazar.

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
| 02.01.2027 | 6.10.0 | İlk kurulumda havaleye 24 saat; süre en geç alış saatinde biter. |
| 14.12.2026 | 6.6.0 | Ön ödeme bildirimi, İşletme bilgileri ve rezervasyon kayıtları (saklama süresiyle birlikte) ve Banka havalesi ödeme süresi eklendi; kabul edilen sözleşme mühürlenir; ödeme son tarihi artık 0 kabul etmez. |
| 03.12.2026 | 6.5.2 | Varsayılan kiralama günleri en az ve en çok gün arasında kalır; otomatik iptal açıkken havale müşterisi son ödeme saatini görür. |
| 02.12.2026 | 6.5.1 | Varsayılan kiralama günleri artık arama çubuğunu ve araç sayfasındaki rezervasyon kartını da belirler. |
| 01.12.2026 | 6.5.0 | Kalan ödeme ayarı eklendi. |
| 18.11.2026 | 6.4.0 | Kiralama sözleşmesi bölümü eklendi. |
| 19.03.2026 | 4.21.2 | Rezervasyon Yönetimi dökümanı panel ekran görüntüsü ve kod analizine göre güncellendi. |

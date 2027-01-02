---
id: locations
title: Konum Yönetimi (Locations)
sidebar_label: Konum Yönetimi
sidebar_position: 7
slug: /features-usage/locations
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Konumlar ekranı, araç kiralama ve transfer hizmetinizin çalıştığı yerleri (havaalanı, otel, şehir merkezi vb.) ve bu yerler arasındaki transfer güzergâhlarını tanımladığınız bölümdür. **MHM Rentiva > Konumlar** menüsünden açılır.

Ekranda iki sekme vardır: **Konumlar** ve **Güzergâhlar**. Bu sayfa Konumlar sekmesini anlatır. Güzergâhlar sekmesi [Transfer Güzergâhları](./transfer-routes.md) sayfasındadır.

:::note Güncelleyenler için
Ayrı **Transfer Güzergâhları** menü öğesi kalktı. Eski bir yer imi ya da bağlantı bu ekranın **Güzergâhlar** sekmesini açar.
:::

---

## 📍 Konumlar sekmesi

Listenin üstünde üç kart bulunur: konum sayısı (kaç tanesinin kiralamaya, kaç tanesinin transfere açık olduğuyla), güzergâh sayısı ve son transfer rezervasyonunun tarihi.

Liste ada göre aranabilir; tür, şehir ve hizmete (Kiralama ya da Transfer) göre süzülebilir. Her satırda konumun şehri, türü, açık olduğu hizmetler, o konumdan başlayan ya da orada biten güzergâh sayısı ve sırası görünür. Güzergâh sayısını seçerseniz Güzergâhlar sekmesi o konuma göre süzülmüş olarak açılır.

---

## ➕ Konum ekleme ve düzenleme

Listenin yanındaki formu kullanın (telefonda liste üstünde katlı durur). Alanlar şunlardır:

- **Ad:** Müşterinin göreceği ad, örneğin "Dalaman Havalimanı".
- **Şehir:** Şehri listeden seçin. Bayiler yalnızca kendi şehirlerindeki konumları ve güzergâhları görür.
- **Tür:** Havaalanı, Otel, Liman / Kruvaziyer, Tren / Otobüs Terminali, Şehir Merkezi, Hastane / Klinik ya da kendi eklediğiniz türler ([Transfer Ayarları](../02-core-configuration/transfer-settings.md) sayfasına bakın). **Havaalanı** konumundan başlayan bir transfer, [havalimanı alışı](./vip-transfer.md#airport-pickup) özelliklerini alır.
- **Sıra:** Küçük sayılar listelerde önce gelir.
- **Nerede görünsün:** Yer kiralamada teslim alma ve iade noktası olabilecekse **Araç kiralama aramaları** seçeneğini, bir transfer güzergâhının kalkış ya da varış noktası olabilecekse **Transfer aramaları** seçeneğini işaretleyin. Transferi kapalı bir konum yeni güzergâhta kullanılamaz. Onu zaten kullanan güzergâh kalır, "Konum transferde kapalı" etiketi alır ve aramalarda görünmez.
- **Ziyaretçiye bilgi (isteğe bağlı)** (Pro 6.10.0'dan beri): **Açık adres**, **Telefon**, **Çalışma saatleri** ve **Harita konumu**. Konum için haritada yere sağ tıklayın, iki sayıyı kopyalayıp buraya yapıştırın. Bunu destekleyen tema bu bilgileri ziyaretçiye gösterir.

Yeni bir konum, bir güzergâha bağlanana kadar transfer aramalarında görünmez.

---

![Konumlar sekmesi](/img/docs/screens/locations-tab.webp)

*Konumlar > Konumlar sekmesi: kartlar, süzgeçler, konum listesi ve form*

---

## 🗑️ Konum silme

Kullanımda olan bir konum silinemez: **Sil** düğmesi devre dışıdır ve sunucu da isteği reddeder. Bir konum, şunlardan biri ona işaret ediyorsa kullanımdadır:

- bir güzergâh (kalkış ya da varış olarak),
- bir aracın kiralama konumu,
- bir aracın transfer konumları,
- bir bayinin konumu,
- geçmişte kalanlar dahil bir transfer rezervasyonu,
- varsayılan kiralama konumu ayarı.

Silme reddedilirse ileti, konumu neyin kullandığını sayar. Yer artık gerekmiyorsa silmek yerine **Araç kiralama aramaları** ve **Transfer aramaları** seçeneklerini kapatın.

---

## 🚘 Araçlarla ilişkilendirme

Bir araç, kiralama konumu aracılığıyla bir konuma bağlanır. Müşteri bir konum seçtiğinde yalnızca o konuma hizmet veren araçlar listelenir.

---

## 🗺️ Transfer bağlantısı

Konumlar, VIP Transfer güzergâhlarının kalkış ve varış noktalarıdır. Güzergâhın yerleri burada tanımlanıp transfere açılmadıkça güzergâh oluşturulamaz.

### Şehir → nokta hiyerarşisi

Her konumun bir **şehri** vardır. Bu, bayileri kendi bölgeleriyle sınırlar:
- **Yönetici:** Tüm konumları ve güzergâhları görür ve düzenler.
- **Bayi:** Yalnızca kendi şehrindeki konumları görür. Araç ekleme formunda yalnızca o şehrin konumları ve güzergâhları listelenir.
- **Arama:** Güzergâh bazlı arama, müşteriye yalnızca ilgili şehirdeki etkin araçları gösterir.

---

### Bölüm özeti
- **Noktalarınızı** Konumlar sekmesinde tanımlayın, Güzergâhlar sekmesinde güzergâhlarla bağlayın.
- **Nerede görünsün** ayarı, bir yerin kiralamada mı, transferde mi, yoksa ikisinde de mi kullanılacağını belirler.
- **Kullanımdaki konum silinemez;** onun yerine kapatın.

### Değişiklik günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Ziyaretçi için adres, telefon, çalışma saatleri ve harita konumu. |
| 01.12.2026 | Pro 6.7.0 | Konumlar ve Güzergâhlar tek ekranda iki sekme oldu; kullanımdaki konum silinemez; formda bulunmayan alanlar bu sayfadan kaldırıldı. |
| 26.03.2026 | 4.23.0 | Şehir (city) alanı ve Şehir→Nokta hiyerarşisi dokümantasyonu eklendi. |
| 19.03.2026 | 4.21.2 | Konum Yönetimi (Locations) kullanım rehberi oluşturuldu. |

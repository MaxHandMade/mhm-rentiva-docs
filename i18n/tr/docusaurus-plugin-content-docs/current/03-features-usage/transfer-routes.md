---
id: transfer-routes
title: Transfer Güzergâhları ve Rota Yönetimi
sidebar_label: Transfer Güzergâhları
sidebar_position: 8
slug: /features-usage/transfer-routes
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Güzergâhlar, iki yer arasındaki bağlantılar ve o yolun fiyatıdır. Konumlar ekranının **Güzergâhlar** sekmesinden yönetilir: **MHM Rentiva > Konumlar**, ardından **Güzergâhlar**.

Artık ayrı bir Transfer Güzergâhları menü öğesi yoktur. Eski bir yer imi Güzergâhlar sekmesini açar. Güzergâhın bağladığı yerler öbür sekmede tanımlanır, bkz. [Konum Yönetimi](./locations.md).

---

## Güzergâhlar sekmesi

Listenin üstünde üç kart bulunur: güzergâh sayısı (kaçının vitrinde olduğuyla), araç bağlı güzergâh sayısı (kaç araç olduğuyla) ve km başı fiyatlı güzergâh sayısı (kaçının sabit fiyatlı olduğuyla).

Listede arama yapabilir, konuma ya da vitrine göre süzebilirsiniz. Konumlar sekmesinden seçilen bir konum süzgeci "Konum: …" olarak görünür ve yanında süzgeci kaldıran bir bağlantı bulunur. Her satırda güzergâh, mesafe ve süre, fiyat, bayi tavanı ve araç sayısı yer alır. Araç sayısını seçerseniz güzergâhı sunan araçlar listelenir.

Kalkış ya da varış konumu sonradan transfere kapatılan güzergâh listede kalır, "Konum transferde kapalı" etiketi alır ve aramalarda görünmez.

---

## Güzergâh ekleme ve düzenleme

Listenin yanındaki formu kullanın. Bir güzergâhın alanları şunlardır:

- **Kalkış** ve **Varış:** Yalnızca transfere açık konumlar listelenir.
- **Mesafe (km)** ve **Süre (dk):** İkisi de sıfırdan büyük olmalıdır.
- **Fiyatlandırma:** **Sabit fiyat** ya da **Km başı**.
- **Fiyat:** Sabit fiyat ya da km başı fiyat.
- **Bayi alt sınırı** (sabit fiyat) ya da **En az fiyat** (km başı): Bayinin isteyebileceği en düşük fiyat. Alt sınır istemiyorsanız boş bırakın. Km başı güzergâhta aynı zamanda müşterinin ödeyeceği en düşük tutardır.
- **Bayi tavanı:** Bayinin bu güzergâhta isteyebileceği en yüksek fiyat. Tavan istemiyorsanız boş bırakın. Fiyattan ya da en az fiyattan düşük olamaz.
- **Vitrin:** Güzergâhı [popüler güzergâhlar](./shortcodes/popular-routes.md) bölümünde ilk sırada gösterir.
- **Ters yönünü de ekle** (yalnızca yeni güzergâhta): Varıştan kalkışa, aynı mesafe, süre ve fiyatlarla ikinci güzergâhı da oluşturur. Ters yönde zaten bir güzergâh varsa kullanılamaz. Ters yön eklenemiyorsa iki güzergâh da kaydedilmez.

Km başı güzergâhta form, "12 km × 1,50 = 18,00. Müşteri 18,00 görür." gibi bir önizleme gösterir; en az fiyat devreye giriyorsa bunu da söyler.

Güzergâhın bir fiyatı olmalıdır. Boş fiyat reddedilir; böylece güzergâh yanlışlıkla ücretsiz kalamaz. Kendiniz yazdığınız 0 fiyatı korunur.

### Formun uyguladığı kurallar

- Kalkış ve varış farklı yerler olmalıdır.
- Aynı iki yer arasında aynı yönde ikinci bir güzergâh reddedilir. Ters yön ayrı bir güzergâhtır.
- Bayi tavanı fiyattan ya da en az fiyattan düşük olamaz.

---

![Güzergâhlar sekmesi](/img/docs/screens/routes-tab.webp)

*Güzergâhlar sekmesi: km başı fiyatlı güzergâh formu, önizlemesi ve "Ters yönünü de ekle"*

![Araç listesi açık Güzergâhlar sekmesi](/img/docs/screens/routes-vehicle-list.webp)

*Güzergâhlar sekmesi: Araç sütunundan açılan güzergâh araç listesi*

---

## Güzergâh silme

Araçların hâlâ sunduğu ya da fiyatladığı bir güzergâh silinemez. **Sil** düğmesi devre dışıdır ve sunucu da isteği reddeder. Önce güzergâhı aracın transfer güzergâhlarından çıkarın; satırdaki araç sayısı araçları listeler.

---

## Bayi fiyatlandırması

Çok bayili yapıda her bayi, hizmet verdiği güzergâhlar için sizin belirlediğiniz aralıkta kendi fiyatını girer:

- Güzergâhı oluştururken fiyatı, **Bayi alt sınırı**nı ve **Bayi tavanı**nı siz belirlersiniz.
- Bayi, araç ekleme formunda bu aralık içinde bir fiyat girer.
- Transfer araması bayinin fiyatını kullanır. Bayi fiyat girmediyse güzergâh fiyatı kullanılır.

---

## Transfer araması

Müşteri arama yaptığında seçilen kalkış ve varışa uyan güzergâhlar bulunur; bu güzergâhlara atanmış araçlar yolcu ve bagaj kapasitesine göre süzülür. Aynı güzergâh için farklı bayilerin fiyatları karşılaştırılabilir. Aramanın kendisi [VIP Transfer](./vip-transfer.md) sayfasında anlatılır.

---

### Bölüm özeti
- Transfere açık yerler arasında **güzergâh** tanımlayın.
- **Sabit fiyat** ya da **km başı fiyat** ile bir bayi aralığı seçin.
- İki yönü birden oluşturmak için **Ters yönünü de ekle** seçeneğini kullanın.
- Bir aracın sunduğu güzergâh silinemez.

### Değişiklik günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Güzergâhlar, Konumlar ekranının Güzergâhlar sekmesine taşındı; ters yön, km başı önizleme ve araç listesi eklendi; kullanımdaki güzergâh silinemez; aynı yerli ve yinelenen güzergâh reddedilir; boş fiyat reddedilir. |
| 26.03.2026 | 4.23.0 | Bayi fiyat modeli, max_price, güzergâh bazlı arama motoru ve Şehir→Nokta hiyerarşisi eklendi. |
| 19.03.2026 | 4.21.2 | Transfer Güzergâhları (Rota Yönetimi) kullanım rehberi oluşturuldu. |

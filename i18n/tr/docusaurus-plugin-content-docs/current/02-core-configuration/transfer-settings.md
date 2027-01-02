---
id: transfer-settings
title: Transfer Ayarları
sidebar_label: Transfer Ayarları
sidebar_position: 4
slug: /core-configuration/transfer-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Transfer Ayarları sekmesi, VIP transfer hizmetleri için ödemeyi, kapora oranlarını, özel konum türlerini ve havalimanı alışı kurallarını yapılandırdığınız bölümdür. **MHM Rentiva > Ayarlar > Transfer Ayarları** sekmesinden ulaşılır.

---

## 🛠️ Hızlı erişim araçları

Sayfanın sağ üst köşesinde iki kısayol düğmesi bulunur:

- **Konum Yönetimi:** Havaalanı, otel ya da özel bölgeleri tanımlayabileceğiniz Konumlar ekranının **Konumlar** sekmesini açar.
- **Rotaları Yönet:** Aynı ekranın **Güzergâhlar** sekmesini, yani konumlar arasındaki transfer fiyatlarını ve hatlarını tanımladığınız bölümü açar.

---

## 💳 Transfer yapılandırması

Müşterilerin transfer rezervasyonları için nasıl ödeme yapacağını belirleyen kurallar:

- **Ödeme türü:**
    - **Tam ödeme gerekli:** Rezervasyon sırasında tutarın tamamı tahsil edilir.
    - **Kapora (yüzde):** Yalnızca belirlenen yüzde çevrimiçi tahsil edilir; kalanı daha sonra ödenir. Kendi kapora oranı olan araç, bu ayar yerine o oranı kullanır.
    - **Araçta ödeme** (Pro 6.10.0'dan beri): Sitede ödeme yapılmaz. Ziyaretçi talep gönderir, siz onaylarsınız, yolcu araçta öder. Kendi araçlarınızda geçerlidir; bayi aracıyla yapılan transferler eskisi gibi ödenir. MHM Rentiva 6.10.0 gerekir.
- **Kapora oranı (%):** Ödeme türü kapora ise, aracın kendi kapora oranı yoksa çevrimiçi tahsil edilecek yüzdeyi belirler (1 ile 100 arası, varsayılan 20).
- **Özel Konum Türleri:** Standart türlerin (Havaalanı, Otel, Liman / Kruvaziyer, Tren / Otobüs Terminali, Şehir Merkezi, Hastane / Klinik) dışındaki özel kategori adlarını buraya girin, örneğin Stadyum ya da Fuar Merkezi. Her satıra bir tane yazın. **MHM Rentiva > Konumlar** altında konum oluştururken **Tür** listesine eklenirler.
- **Adresi sor** (Pro 6.10.0'dan beri): Transferin havaalanı olmayan her ucu için isteğe bağlı bir adres alanı gösterir; örneğin yolcunun alınacağı ya da bırakılacağı otel veya ev. Varsayılan olarak açıktır. Adres, rezervasyon ekranında ve transfer listesinde görünür.
- **Adres önerileri (Geoapify API anahtarı)** (Pro 6.10.0'dan beri): Yolcu yazarken adres önerir. Ücretsiz planı olan harita hizmeti Geoapify'dan aldığınız kendi anahtarınızı girin. Yazılan metin Geoapify'a siteniz üzerinden gider: anahtar ziyaretçinin tarayıcısına, ziyaretçinin IP adresi de Geoapify'a hiç gitmez. Öneri istemiyorsanız boş bırakın.

---

## ✈️ Havalimanı alışı

Bu ayarlar, **Havaalanı** türündeki bir konumdan başlayan transferler için geçerlidir. Nasıl çalıştıkları için [VIP Transfer](../03-features-usage/vip-transfer.md#airport-pickup) sayfasına bakın.

- **Uçak inince ücretsiz bekleme (dakika):** Şoförün iniş saatinden sonra ücretsiz bekleyeceği süre. 0, ücretsiz bekleme yok demektir (varsayılan 60, en çok 240).
- **Ücretsiz süreden sonra bekleme ücreti:** Sitenin para biriminde her 15 dakika için bir tutar; yalnızca bilgi olarak gösterilir ve şoföre ödenir, site tahsil etmez. Ücret satırını göstermek istemiyorsanız boş bırakın. Ondalık ayracı olarak virgül kabul edilir ("12,5").
- **Uçuş numarasını sor:** Müşteriye isteğe bağlı bir uçuş numarası alanı gösterir (varsayılan olarak açık).

Değişiklikler yalnızca yeni rezervasyonlara uygulanır.

---

### 🖼️ GÖRSEL: TRANSFER AYARLARI PANELİ
*(Ayarlar > Transfer Ayarları sekmesi: ödeme, özel konum türü ve havalimanı alışı alanları)*

---

## 💡 İlgili bağlantılar
Transfer sisteminden tam yararlanmak için şu belgelere bakın:
- [Konum Yönetimi](../03-features-usage/locations.md)
- [Transfer Güzergâhları ve Fiyatlandırma](../03-features-usage/transfer-routes.md)
- [VIP Transfer](../03-features-usage/vip-transfer.md)

---

### Bölüm özeti
- Tahsilat stratejinizi (tam/kısmi) **Ödeme türü** ile belirleyin.
- Konum türleri listesini **Özel Konum Türleri** ile genişletin.
- Ücretsiz bekleme süresini ve uçuş numarası sorusunu **Havalimanı alışı** bölümünden ayarlayın.
- **Hızlı erişim** düğmeleriyle Konumlar ve Güzergâhlar sekmelerine geçin.

### Değişiklik günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Araçta ödeme, Adresi sor ve Adres önerileri eklendi. |
| 01.12.2026 | Pro 6.7.0 | Havalimanı alışı bölümü eklendi; hızlı erişim düğmeleri Konumlar ekranının sekmelerini açıyor; ödeme türleri eklentiyle uyumlu hale getirildi. |
| 19.03.2026 | 4.21.2 | Transfer Ayarları belgesi panel ekran görüntüsüne ve kod analizine göre güncellendi. |

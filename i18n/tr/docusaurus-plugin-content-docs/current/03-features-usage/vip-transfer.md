---
id: vip-transfer
title: VIP Transfer Modülü
sidebar_label: VIP Transfer
sidebar_position: 10
slug: /features-usage/vip-transfer
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

VIP Transfer modülü, standart araç kiralamadan farklı olarak, şoförlü ulaşım hizmetlerini (havalimanı transferi, şehirlerarası ulaşım vb.) yönetmek için tasarlanmıştır. Bu modül, güzergâh bazlı fiyatlandırma ve kapasite kontrolü üzerine inşa edilmiştir.

---

## Yerler ve güzergâhlar

Hizmet vereceğiniz noktaları ve aralarındaki fiyatları tanımlamak için **MHM Rentiva > Konumlar** menüsünü kullanın. Ekranda iki sekme vardır:

1. **Konumlar:** Transferlerin başladığı ya da bittiği yerler (havaalanı, otel, şehir merkezi vb.), bkz. [Konum Yönetimi](./locations.md).
2. **Güzergâhlar:** İki yer arasındaki bağlantı; sabit ya da km başı fiyat, bayi fiyat aralığı ve ters yönü tek adımda ekleme seçeneği, bkz. [Transfer Güzergâhları](./transfer-routes.md).

Kullanımdaki bir konum ve bir aracın sunduğu güzergâh silinemez.

---

## Kapasite ve araç uyumluluğu

Transfer rezervasyonlarında en kritik etken yolcu ve bagaj sayısıdır.
- **Yolcu sayısı:** Süzme, araç ruhsatında belirtilen koltuk kapasitesine göre yapılır.
- **Bagaj kapasitesi:** Rezervasyon formunda belirtilen bagaj sayısı, aracın bagaj hacmiyle karşılaştırılır.

:::warning Önemli
8 kişi kapasiteli bir "VIP Minibüs", 10 kişilik bir grup arama yaptığında sonuçlarda görünmez.
:::

---

## Güzergâh bazlı arama

- Araçlar, seçilen alış ve bırakış noktalarına uyan güzergâhlara göre süzülür.
- Bayi fiyatı varsa o kullanılır; yoksa güzergâh fiyatı geçerlidir.
- Yolcu ve bagaj kapasitesi otomatik doğrulanır.

---

## Müşterinin gördüğü akış

1. **Arama:** [Arama çubuğunda](./shortcodes/transfer-search.md) **Başlangıç** ve **Varış noktası** (aralarında değiştirme düğmesi), **Tarih**, **Saat** ve yetişkin, çocuk, büyük çanta ve küçük çanta sayaçlarını açan tek bir **Yolcu ve bagaj** düğmesi bulunur.
2. **Sonuçlar:** [Sonuç sayfası](./shortcodes/transfer-results.md) güzergâhı ve aramayı **Aramayı değiştir** bağlantısıyla gösterir; araç türü süzgeci, fiyata ya da kapasiteye göre sıralama ve liste ya da ızgara görünümü sunar. Her araç ayrı bir karttır; toplam fiyatı ve birden çok yolcuda kişi başı fiyatı gösterir. Bayiye ait araçta bayinin adını (bayi profiline bağlantı) ve puanını taşıyan bir **Bayi** etiketi bulunur.
3. **Ek hizmet ve uçuş:** **Seç** düğmesi **Yolculuğunuzu tamamlayın** penceresini açar. Havalimanı alışında önce uçuş numarası sorulur; altında transfer ek hizmetleri fiyatlarıyla ve güncel toplamla listelenir. **Ek hizmet olmadan devam et** isteğe bağlı olanları atlar; zorunlu ek hizmetler yine eklenir.
4. **Ödeme:** Araç ve ek hizmetleri WooCommerce sepetine gider. Ön ödeme sepette ve ödeme adımında gösterilir.
5. **Onay:** Yönetim panelinde "Transfer" türünde bir rezervasyon görünür.

Ana sayfanızdaki [popüler güzergâhlar](./shortcodes/popular-routes.md) kartları bu aramaya güzergâh seçili olarak götürür.

### Transfer ek hizmetleri

Transfer ek hizmeti, türü **Yalnızca transfer** ya da **Her ikisi** olan sıradan bir ek hizmettir.

- **En çok adet:** Bir ek hizmetin **En çok adet** değeri 1'den büyükse pencere bir adet adımlayıcısı gösterir ve fiyat adetle çarpılır. Sepet ve sipariş satırında örneğin "Bebek Koltuğu × 2" yazar.
- **Çocuk koltuğu:** Ek hizmetin düzenleme ekranında **Çocuk koltuğu: çocuklu transferde önceden işaretli gelir** kutusunu işaretleyin. Aramada çocuk varsa bu ek hizmet, zorunlu olsa bile, çocuk sayısı kadar (en çok adedine kadar) önceden işaretli gelir. Müşteri işareti kaldırabilir. Altındaki **Müşteriye not**, ek hizmetle birlikte gösterilir; boş bırakırsanız yasal kuralı anlatan bir not görünür (150 cm ve 36 kg altındaki çocuklar çocuk koltuğu kullanmalıdır, 135 cm üstü çocuk arka koltukta kemer takabilir).

---

## ✈️ Havalimanı alışı {#airport-pickup}

Bir transfer, türü **Havaalanı** olan bir konumdan başladığında rezervasyon bir uçuş numarası ve ücretsiz bekleme süresi taşıyabilir; bildirilen bir uçuş gecikmesi alış saatini kaydırır.

### Ayarlar

**MHM Rentiva > Ayarlar > Transfer Ayarları** altında **Havalimanı alışı** bölümü şunları içerir:

- **Uçak inince ücretsiz bekleme (dakika):** Şoförün iniş saatinden sonra ücretsiz bekleyeceği süre. 0, ücretsiz bekleme yok demektir. En çok 240 girilebilir.
- **Ücretsiz süreden sonra bekleme ücreti:** Sitenin para biriminde, her 15 dakika için bir tutar. Yalnızca bilgi olarak gösterilir ve şoföre ödenir; site tahsil etmez. Ücret satırını göstermek istemiyorsanız boş bırakın.
- **Uçuş numarasını sor:** İsteğe bağlı bir uçuş numarası alanı gösterir.

Değişiklikler yalnızca yeni rezervasyonlara uygulanır. Rezervasyon, müşteriye gösterilen bekleme koşullarını korur.

### Müşterinin gördüğü

**Yolculuğunuzu tamamlayın** penceresinde havalimanı alışı için **Uçuşunuz** başlığı altında isteğe bağlı **Uçuş numarası** alanı görünür (havayolu kodu ve numara, örneğin TK 1984). Altında müşteri, uçuş gecikirse alışın ücretsiz kayacağını, kaç dakikanın ücretsiz olduğunu ve daha uzun bekleme için ücreti okur. Uçuş numarası rezervasyonda saklanır. **Uçuş numarasını sor** seçeneğini kapatırsanız hiçbir numara sorulmaz ve saklanmaz.

Bekleme süresi aracın takviminde tutulur; ancak müşteriye rezervasyonun bitişi bekleme süresi eklenmeden gösterilir.

### Gecikme bildirme

Yönetici, rezervasyon ekranındaki **Gecikme bildir** kutusundan gecikmeyi bildirir. Kutu, bekleyen ya da onaylanmış havalimanı alışlarında, planlanan alış ve ücretsiz bekleme geçene kadar görünür. Aracın bayisi aynı işi bayi panelindeki rezervasyon sayfasında **Gecikme bildir** düğmesiyle yapabilir; hesabı etkin olmayan bayi yapamaz.

1. **Yeni tahmini iniş** değerini (tarih ve saat) girin. Tarih planlanan günle başlar; gece yarısından sonraki iniş için değiştirin. Planlanandan erken olamaz.
2. İsterseniz bir not ekleyin.
3. Kutu, yeni alış saatini ve aracın sonraki rezervasyonuyla tampon süresi dahil **çakışıp çakışmadığını** önizler.
4. **Gecikmeyi kaydet.** Çakışma olsa da rezervasyon kaydedilir. **Gecikmeyi kaldır** rezervasyonu eski haline döndürür.

Alış ve dönüş, rezervasyon içinde birlikte kayar. Müşteriye e-posta gitmez; **Hesabım** planlanan ve yeni alış saatini gösterir. Rezervasyonun tarihlerini elle düzenlemek ya da aracını değiştirmek gecikme kaydını kaldırır.

### Sonraki rezervasyonla çakışma

Bir gecikme aynı aracın sonraki rezervasyonuna dayandığında:

- yöneticiye ve bayiye e-posta gider (konu: "Uçuş rötarı #… numaralı rezervasyonla çakışıyor"),
- rezervasyon listesinde bir kutu, **Rezervasyonlar** menü öğesinde bir sayı görünür,
- WordPress panosundaki **Transfer operasyonu** kutusu çakışmaları ve önümüzdeki 24 saatin havalimanı alışlarını listeler.

Tampon süresindeki bir değişiklik yeni bir çakışma doğurursa o da bildirilir.

:::tip Sistem cron'u kullanın
Çakışma denetimleri ve aşağıdaki hatırlatmalar WP-Cron ile çalışır; WP-Cron ancak sitenize ziyaretçi geldiğinde çalışır. Trafiği az sitelerde gerçek bir sistem cron'u kurun (örneğin her dakika `wp cron event run --due-now`).
:::

### Sonraki rezervasyona başka araç atama

Çakışma, sonraki rezervasyonu başka bir araca vererek çözülebilir. Çakışan rezervasyonu açın (rezervasyon ekranından, listeden ya da pano kutusundan) ve **Aracı ata** bölümünü kullanın. Bunu yönetici ya da aracın sahibi etkin bayi, başlamamış, bekleyen ya da onaylanmış bir rezervasyon için yapabilir.

- Pencere uyan araçları **Aynı sınıf** ya da **Üst sınıf** olarak listeler. Uymayan araçlar nedenleriyle **Listede yok** altında görünür. Bir araç şu durumda uyar: aynı filodadır (aynı bayi ya da sitenin kendi filosu), aynı şehirdedir, vitesi aynıdır, koltuk sayısı en az aynıdır, sınıfı aynı ya da üsttür (günlük fiyatı daha düşük araç olmaz) ve rezervasyon tarihlerinde, tampon dahil, boştur.
- Müşterinin ödediği tutar ve bayinin hakedişi değişmez.
- Müşteriye **Onaylıyorum** ve **Onaylamıyorum** düğmeli bir e-posta gider. Düğmeler, oturum açmadan yanıt verilen bir onay sayfasını açar; aynı yanıt Hesabım'dan da verilebilir. Bağlantı alış saatine kadar geçerlidir.
- Rezervasyon **Onaylandı** durumunda kalır; yanında bir rozet görünür: **Araç değişikliği onay bekliyor**, **Müşteri onayladı**, **Müşteri onaylamadı** ya da **Yanıt yok, yeni araç geçerli**.
- Müşteri onaylamazsa çakışma açık kalır: başka araç atayın ya da tam iadeyle elle iptal edin. Otomatik iptal ya da iade yapılmaz. Müşteri alış saatine kadar yanıt vermezse yeni araç geçerli kalır.
- Müşteri onaylamadıysa ya da e-posta gönderilemediyse alıştan iki saat önce ekibe "Müşteriyi arayın" e-postası gider.
- Müşterinin e-posta adresi yoksa telefonla görüştüğünüzü onaylayan kutuyu işaretleyin; rezervasyon "Telefonla onaylandı (beyan)" olarak işaretlenir.

Üç e-posta (müşteri, bayi ve yönetici, arama hatırlatması) e-posta şablonları ekranından düzenlenebilir.

Onay bağlantısını yanıtlayan eklenti etkin değilse (Pro kapalıysa ya da lisansı bittiyse) bağlantı yalnızca "Bu bağlantı artık geçerli değil." yazan sade bir sayfa açar.

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Görsel Bekleniyor: Transfer Arama Formu</strong><br/>
  <em>Frontend taraftaki transfer arama motoru görünümü.</em>
</div>

---

### Bölüm özeti
- **Transfer**, güzergâh ve kapasite odaklı bir modüldür.
- **Fiyatlandırma** sabit ya da mesafeye bağlı olabilir.
- **Kapasite sınırları** (yolcu/bagaj) sistem tarafından otomatik uygulanır.
- **Havalimanı alışları** uçuş numarası, ücretsiz bekleme süresi ve bildirilen uçuş gecikmesi alır; çakışma, sonraki rezervasyona başka araç atanarak çözülebilir.

### Değişiklik günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Yeniden çizilen arama, sonuçlar ve ek hizmet penceresi; ek hizmet adedi ve çocuk koltuğu ayarı; uçuş numaralı, bekleme süreli havalimanı alışı, gecikme bildirimi, çakışma uyarıları ve araç değişikliği; Konumlar ve Güzergâhlar tek ekranda. |
| 26.03.2026 | 4.23.0 | Güzergâh bazlı arama motoru, bayi fiyatlandırması, max_price ve Şehir→Nokta hiyerarşisi eklendi. |
| 18.03.2026 | 4.21.2 | İçerik hibrit modele göre güncellendi. |
| 26.02.2026 | 4.21.0 | İlk sürüm oluşturuldu. |

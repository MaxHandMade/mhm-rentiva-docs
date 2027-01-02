---
id: payments
title: Ödeme Yapılandırması
sidebar_label: Ödeme Ayarları
sidebar_position: 4
slug: /core-configuration/payments
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva, finansal işlemlerini dünyanın en popüler e-ticaret altyapısı olan **WooCommerce** üzerine inşa eder. Bu sayede yüzlerce ödeme ağ geçidini (Stripe, PayPal, iyzico vb.) ek bir geliştirme yapmadan kullanabilirsiniz.

---

## 💳 Ödeme Akış Senaryoları

Sistem, ödemeleri iki temel kanal üzerinden yönetir:

### 1. Frontend (Müşteri) Ödemeleri
Web siteniz üzerinden müşterilerin yaptığı tüm kiralama işlemleri **WooCommerce** sepeti üzerinden döner.
- **Süreç:** Müşteri aracı seçer > Tarih belirler > "Hemen Kirala" der > Ürün sepete eklenir > Ödeme sayfasında kart bilgileri girilir.
- **Kritik Not:** Müşteri ödemeyi tamamladığında WooCommerce siparişi "Processing" veya "Completed" olur; buna bağlı olarak MHM Rentiva rezervasyonu da otomatik "Confirmed" olur.
- **Misafirler:** Giriş yapmamış bir ziyaretçi hesap açmadan rezervasyon yapabilir. Rezervasyon formu ek bilgi istemez; ödeme sayfasındaki fatura bilgilerinden ad, e-posta ve telefon rezervasyona yazılır.

### 2. Sepet ve Ödeme Sayfası Görünümü

Sepet ve ödeme sayfaları, WooCommerce formunun üstünde rezervasyon adımlarını ve kiralamanın özetini (araç, tarihler, fiyat dökümü) gösterir. Tutarlar müşterinin ne ödediğine göre adlandırılır:

| Nerede | Etiket | Anlamı |
| :--- | :--- | :--- |
| Sepet ve ödeme sayfası | **Şimdi ödenecek** | Şimdi tahsil edilen tutar (kapora ya da tam fiyat; [rezervasyon talebinde](#pay-at-pickup) 0). |
| Rezervasyon özeti | **Teslimde ödenecek** | Araç teslim edilirken ödenen kalan tutar. Kalan tutar çevrimiçi ödeniyorsa bu satırda bunun yerine örneğin **24 Aralık 2026 10:00 tarihine kadar çevrimiçi ödenir** yazar. |
| Teşekkür sayfası | **Kapora ödendi** / **Gönderilecek kapora** | Kapora satırı paranın durumunu izler: ödeme alındı ya da havale henüz gönderilecek. |

Sepette bir kiralamayla birlikte başka ürünler varsa, ödeme sayfasındaki ödeme seçenekleri kapora kartının vurgu rengini kullanır. Tema geliştiricileri için: bu durumda `--rvs-*` vurgu belirteçleri `#payment` üzerinde tanımlanır; tema bunları `#payment` üzerinde ya da altındaki bir öğede okur.

### 3. Klasik Sepet Sayfası

Sepette bir kiralama varken, sayfalarınız Sepet veya Ödeme bloğu kullansa bile MHM Rentiva WooCommerce'in **klasik** sepet ve ödeme sayfalarını gösterir; böylece rezervasyon adımları, kapora ve kalan tutar görünür. Yalnızca mağaza ürünü olan sepet Sepet bloğunu korur, rezervasyonsuz bir sipariş yine Ödeme bloğunu kullanır.

- **Ayar:** MHM Rentiva > Ayarlar > Ödeme sekmesi > **Klasik sepet sayfası** (varsayılan olarak açık). Bunu yalnızca Sepet bloğunun içinde yaptığınız özelleştirmeleri korumak istiyorsanız kapatın.
- Klasik sepet, o sepet boşaltılana kadar yerinde kalır.
- Sepet veya ödeme sayfanız bir blok kullanıyorsa, yöneticiye MHM Rentiva ekranlarında ve Eklentiler sayfasında bunu anlatan bir bilgi notu gösterilir. Notu gizlemek için **Anladım, bunu bir daha gösterme** düğmesine tıklayın; seçim yönetici başına kaydedilir.
- Ayar kapalıyken Ödeme bloğu bir kiralama için de tüm ödeme yöntemlerini listeleyebilir; ancak kiralamalarda izin verilmeyen bir yöntem (aşağıya bakın) seçilince reddedilir.

### 4. Kiralamada Kapıda Ödeme Sunulmaz

WooCommerce'in **Kapıda ödeme** yöntemi kiralamada hiçbir zaman sunulmaz: kapıda ödenen kapora kapora sayılmaz, kalan tutar zaten teslimde ödenir. Bu, rezervasyon içeren her sepet için geçerlidir; karışık sepet de dahildir (bir siparişin tek ödeme yöntemi olur). Mağazanızın kendi kapıda ödeme ayarı değişmez; yalnızca mağaza ürünü içeren siparişlerde kullanılmaya devam eder.

- Kapıda ödeme etkin tek yöntemse müşteri şunu görür: "Kiralamalarda kapıda ödeme sunulmuyor ve henüz başka bir ödeme yöntemi tanımlanmadı. Rezervasyonunuzu tamamlamak için lütfen bizimle iletişime geçin." WooCommerce > Ayarlar > Ödemeler bölümünden başka bir yöntem (kart, havale) etkinleştirin.
- Yine de seçilirse (örneğin klasik sepet ayarı kapalıyken Ödeme bloğunda) "Rezervasyonlarda kapıda ödeme kullanılamaz. Lütfen başka bir ödeme yöntemi seçin." iletisiyle reddedilir ve rezervasyon yapılmaz.

### 5. Misafire Hesap Önerisi

Sepette kiralama varken misafir, mağaza ayarınızda ödemede hesap oluşturma kapalı olsa bile ödeme sayfasında WooCommerce'in "Hesap oluştur?" kutusunu görür. Mağaza ayarının kendisi değişmez, diğer sepetler ona uymaya devam eder. Hesap açan misafir rezervasyonunu **Hesabım**'da görür; açmayan misafirin Hesabım sayfası olmadığı için rezervasyonu teşekkür sayfasından ve e-postalardan takip eder.

### 6. Aynı Aracı Yeniden Seçmek

Aynı araç çakışan tarihlerle sepete yeniden gönderilirse (örneğin müşteri tarayıcının geri tuşuna basıp yeniden "Hemen Kirala" derse), yeni seçim eski satırın yanına eklenmez, onun **yerine geçer**. Müşteri şunu görür: "Sepetinizde "Araç" çakışan tarihler için zaten vardı. Sepet artık son seçiminizi tutuyor (tarih - tarih)." Tutar ikiye katlanmaz. Farklı bir araç ya da art arda tarihler (biri teslim edilirken diğeri alınıyorsa) ayrı satır olarak kalır.

Sepet yine de aynı aracı çakışan tarihlerle iki kez tutuyorsa ödeme sayfası bunu başka bir müşteriye yüklemez; şunu der: "Sepetinizde "Araç" çakışan tarihler için birden fazla kez var. Devam etmek için fazla satırı kaldırın."

İki müşteri aynı tarihler için yarışırsa kaybeden müşteri, aracın o tarihlerde artık müsait olmadığını söyleyen tek bir ileti görür. Sepet sayfasında satır, bu neden gösterilerek kaldırılır.

### 7. Backend (Yönetici) ve Offline Ödemeler
Yönetim panelinden manuel oluşturulan rezervasyonlar için kullanılır.
- **Elden Tahsilat:** Aracı teslim ederken nakit ödeme alıyorsanız, rezervasyon detayından "Offline Payment" olarak işaretleyebilirsiniz.
- **Banka Havalesi:** WooCommerce üzerindeki "BACS" (Banka Havalesi) yöntemiyle entegre çalışır. Havale siparişinden sonra teşekkür sayfasında, sipariş numarasını referans olarak, gönderilecek tutarı (WooCommerce'in tahsil ettiği sipariş toplamı; vergi, kupon ve ücretler dahil) ve teslimde ödenecek tutarı gösteren **Havaleniz** kartı çıkar. Giriş yapmış müşteri dekontu Hesabım'daki rezervasyondan yükler (**Dekont yükle**); misafirden dekontu sipariş numarasıyla birlikte mağazanın e-posta adresine göndermesi istenir. Ödemeyi onayladığınızda rezervasyon kesinleşir.
  - **Son ödeme saati:** **Otomatik iptali etkinleştir** açıkken kartta ayrıca saatle birlikte **Son gönderim** satırı (rezervasyon anı + **Ödeme son tarihi (dakika)**) ve "Ödeme bu saate kadar onaylanmazsa rezervasyon otomatik olarak iptal edilir." cümlesi görünür. Müşterinin rezervasyon e-postası da aynı bilgiyle, tarih ve saatle biter ("Havale için son gönderim: …"); e-posta gövdesini değiştirmiş olsanız da ve e-postayı rezervasyon ekranından yeniden gönderdiğinizde de eklenir. Kalan tutarın havalesinde, otomatik iptal kapalıyken ve otomatik iptal edilmeyen bir rezervasyonda (örneğin elle çevrim dışı girdiğiniz ya da iade incelemesi bekleyen bir rezervasyon) görünmez.
  - **Hesap bilgileriniz (6.10.0'dan beri):** onay e-postası ve Hesabım'daki rezervasyon da banka hesaplarınızı, açıklama numarasını ve gönderilecek tutarı gösterir; hem ilk ödeme hem kalan tutar için.
  - **Dekont dosyası:** JPG, PNG ya da PDF, en fazla 5 MB (sunucunun yükleme sınırı daha düşükse o). Daha büyük dosya "Dekont çok büyük. En fazla 5 MB yükleyebilirsiniz." mesajıyla reddedilir.
- **Ödenmemiş siparişler:** Arkasında rezervasyon olmayan bir sipariş (örneğin yarıda kesilen bir ödeme sayfası) ödenemez; böylece rezervasyonsuz para gelmez.

![Teşekkür sayfasında havale kartı](/img/docs/screens/thankyou-transfer-send-by.webp)

*Teşekkür sayfası: banka bilgileri ve "Son gönderim" satırıyla havale kartı*

### 8. Tek Sayfada Rezervasyon {#one-page-booking}

6.10.0'dan beri. **MHM Rentiva > Ayarlar > Ödeme sekmesi** altındaki **Tek sayfada rezervasyon** açıkken, tarihi seçilmiş bir araçta **Rezervasyon yap** doğrudan ödeme sayfasına götürür. Müşteri tarihleri ve ek hizmetleri orada seçer, kiralama sözleşmesini kabul eder, bilgilerini girer ve öder. Ayrı bir rezervasyon adımı yoktur.

- **İlk kurulumda açık, MHM Rentiva'yı zaten kullanan sitede kapalıdır**; siz açana kadar kapalı kalır.
- Sepet o zaman aynı anda tek kiralama tutar.
- Teslimde ödenen kiralamalar, transferler ve başka ürün taşıyan sepetler iki adımı korur.

---

## 💰 Depozito Sistemi

MHM Rentiva, gelişmiş bir depozito (ön ödeme) mantığına sahiptir. 
- **Ayarlama:** Kaporayı araç bazında ya da MHM Rentiva > Ayarlar > Ödeme sekmesinden tüm site için belirleyin: **Kiralama ödeme türü** (*Tam ödeme gerekli*, *Kapora (yüzde)* ya da [*Teslimde ödeme*](#pay-at-pickup)) ve **Kapora oranı (%)**. Kendi kapora oranı olan araç bu ayar yerine o oranı kullanır. Site genelindeki varsayılan kapora %10'dur.
- **Çalışma Biçimi:** Araç toplam kirası 1000 TL ise ve %20 depozito aktifse, WooCommerce sepetine sadece 200 TL yansıtılır. Kalan 800 TL **Teslimde ödenecek** olarak görünür; kalan tutar çevrimiçi ödeniyorsa **24 Aralık 2026 10:00 tarihine kadar çevrimiçi ödenir** yazar (aşağıya bakın).
- **İki parça her zaman toplamı verir.** Kalan tutar, toplamdan kaporanın çıkarılmasıyla bulunur; bu yüzden kapora ödenen bir rezervasyon toplamından bir kuruş fazla tutmaz.

:::tip Geliştirici Notu
Depozito hesaplamaları için `DepositCalculator::calculate_deposit()` sınıfı kullanılır. Bu sınıf, ekstraları ve vergileri de hesaba katar.
:::

---

## ⏰ Kalan Ödeme: Teslimde ya da Çevrimiçi {#remaining-payment}

Kapora ödenen bir rezervasyonda **Kalan ödeme** ayarı, geri kalanın nasıl tahsil edileceğini belirler. **MHM Rentiva > Ayarlar > Rezervasyon Yönetimi** altında, **Zaman yönetimi ayarları** bölümünden yapılır.

| Seçenek | Ne olur |
| :--- | :--- |
| **Teslimde** (varsayılan) | Müşteri kalan tutarı araç teslim edilirken öder. MHM Rentiva her zaman böyle çalıştı. |
| **Çevrimiçi, ücretsiz iptal süresi bitene kadar** | Müşteri kalan tutarı ücretsiz iptal süresi bitmeden, bir ödeme bağlantısıyla siteniz üzerinden öder. O zamana kadar ödenmezse rezervasyon iptal edilir ve kapora iade edilmez. |

Ücretsiz iptal süresi, aynı bölümdeki **İptal son tarihi (saat)** ayarıdır. Ödeme son tarihi, teslimden o kadar saat öncesidir.

Ayarı **Çevrimiçi** olarak kaydettiğinizde bir uyarı neyin değiştiğini sıralar: kendi araçlarınızda kalan tutarı nakit ödendi olarak işaretleyemezsiniz (ödeme bağlantısıyla ödenir), bu araçlardaki elle rezervasyonlar çevrim dışı ödeme yerine ödeme bağlantısıyla, tam ödemeli oluşturulur ve teslime iptal süresi artı 24 saatten az kaldığında kapora seçeneği sunulmaz.

:::info Mevcut rezervasyonlar değişmez
Rezervasyon, kalan ödeme koşullarını yapıldığı anda kaydeder: politikayı, ücretsiz iptal saatlerini ve son tarihi. Ayarı sonradan değiştirmek var olan rezervasyonlara dokunmaz. 6.5.0 öncesinde yapılan rezervasyonlar eskisi gibi teslimde ödenir. Güncellemede veritabanı adımı çalışmaz.
:::

### Müşteri ne görür

- **Araç sayfası:** kapora satırında "Rezervasyonda ödenir; kalan tutar ücretsiz iptal süresi bitmeden çevrimiçi ödenir." yazar.
- **Sepet ve ödeme sayfası:** eskiden **Teslimde ödenecek** yazan satırda örneğin **24 Aralık 2026 10:00 tarihine kadar çevrimiçi ödenir** yazar; altında "Kalan 24 Aralık 2026 10:00 tarihine kadar ödenmezse rezervasyon iptal edilir ve kapora iade edilmez." cümlesi bulunur. Rezervasyon özeti, havale kartı ve onay e-postası aynı ifadeyi kullanır.
- **Hesabım:** rezervasyonda son ödeme zamanı ve **Kalan tutarı öde** düğmesi görünür. Düğme, ödenmemiş tutar için bir WooCommerce siparişi açar; siteniz üzerinde etkin her ödeme yöntemiyle ödenir.
- **E-posta:** son tarihten 24 saat önce tutarı ve ödeme bağlantısını içeren bir hatırlatma gider.

Kapora yalnızca kalanı ödemeye zaman varsa sunulur: teslime ücretsiz iptal saati artı 24 saatten az kaldığında müşteri tutarın tamamını öder.

![Kalanı çevrimiçi ödenen araç sayfası rezervasyon kartı](/img/docs/screens/booking-card-remaining-online.webp)

*Araç sayfası: kapora ve kalan tutar için "… tarihine kadar çevrimiçi ödenir" satırıyla rezervasyon kartı*

![Kalanı çevrimiçi ödenen ödeme sayfası](/img/docs/screens/checkout-remaining-online.webp)

*Ödeme sayfası: kapora, kalan tutar ve son tarihiyle rezervasyon özeti*

!["Kalan tutarı öde" ile Hesabım rezervasyon ayrıntısı](/img/docs/screens/account-booking-remaining.webp)

*Hesabım > rezervasyon ayrıntısı: ilerleme, kalan tutarın son tarihi ve "Kalan tutarı öde"*

### Yönetici olarak neler yapabilirsiniz

Rezervasyonun düzenleme ekranında, **Ödeme yönetimi** kutusunda:

- **Ödeme bağlantısı gönder**, müşteriye kalan tutarın bağlantısını istediğiniz an e-postayla gönderir.
- **İadesiz iptal et**, müşterinin süresi dolup kalan tutar hâlâ ödenmemişse görünür. Nedeni yazın (zorunludur ve rezervasyon geçmişine işlenir) ve onaylayın. Müşteriye iade yapılmaz; otomatik iptaldekiyle aynı e-postayı alır.
- **Ödeme alındı olarak işaretle**, **Kalan tutarı işle** ve müşterinin dekont yüklemesi bu rezervasyonlarda sunulmaz; çünkü her ödeme bir WooCommerce siparişinden geçer. Banka havalesi dekontunu onaylama da sunulmaz.

MHM Rentiva ayrıca sizin ilgilenmeniz gereken durumlar için rezervasyon listesinde ve panoda uyarılar gösterir: araç teslim edildikten sonra kalan borç, ödenmeden dolan bekletme, iptalden sonra gelen ödeme, son tarihten sonra bekleyen havale ve kimsenin ödemediği elle girilmiş rezervasyon. Her uyarı ilgili rezervasyonlara bağlanır.

### Son tarihte ne olur

- Kalan tutarı hâlâ ödenmemiş rezervasyon **iade yapılmadan iptal edilir**; bu yalnızca teslimden önce olur. Müşterinin ödediği tutar kalır ve müşteriye iptal e-postası gider.
- **Bekleyen havale iptali erteler.** WooCommerce'te **Beklemede** (on-hold) olan bir sipariş (henüz onaylamadığınız bir havale) sizin yerinize iptal edilmez: havaleyi onaylayın ya da **İadesiz iptal et**'i kullanın. Yalnızca **Ödeme bekleniyor** (pending) olan sipariş iptali ertelemez.
- Müşteri istemeden değiştirilen rezervasyonu (teslimi kaydırdınız, yeniden fiyatlandırdınız ya da iptalden sonra yeniden açtınız) sistem **iptal etmez**. Müşteriye e-posta gider ve ödemek ya da ücretsiz iptal etmek için en az 24 saati olur. Sonrasında karar sizindir.
- Ödemeleri birbirinden ayırt edilemeyen rezervasyon (başka ürünlerin de bulunduğu bir sipariş, birden fazla para biriminde ödeme ya da birbirini tutmayan kayıtlar) iptal edilmek yerine size bırakılır ve iade otomatik yapılmaz. WooCommerce'te çözüme kavuşturun.
- **İptalden sonra gelen ödeme işlenmez** ve rezervasyonu yeniden açmaz. Rezervasyonda **Bu ödemeyi iade et** ve **Rezervasyonu yeniden aç** seçenekleriyle bir uyarı görürsünüz; müşteriye ödemenin incelendiği e-postayla bildirilir.

### Tek başına ödenir

Kalan tutarı çevrimiçi ödenen rezervasyon tek başına ödenir:

- Başka ürünler bulunan bir sepete eklenemez, yanına da başka bir şey eklenemez. Müşteri şunu görür: "Bu rezervasyon tek başına ödenir. Önce sepetinizdeki diğer ürünleri tamamlayın ya da kaldırın, sonra bu rezervasyonu yeniden ekleyin."
- Şimdilik **kupon kullanılamaz**: "Kalanı son tarihe kadar çevrimiçi ödenen bir rezervasyonda kupon kullanılamaz."

### E-postalar

Bu akışa dört müşteri e-postası bağlıdır. Her birinin **Bildirim şablonları** sayfasında (**MHM Rentiva > Ayarlar > Bildirim şablonları**) kendi **Etkin** anahtarı vardır; metinleri orada düzenlenmez: **Kalan ödeme hatırlatması (müşteri)**, **İptal: kalan ödeme alınmadı (müşteri)**, **Rezervasyon değişti: kalan ödeme (müşteri)** ve **İptalden sonra gelen ödeme (müşteri)**. Ödeme bağlantısı e-postası, **Kalan ödeme bağlantısı (müşteri)**, **Ödeme bağlantısı gönder**'e bastığınızda gider. Bkz. [Bildirim Şablonları](./notification-templates.md).

:::info MHM Rentiva Pro
MHM Rentiva Pro 6.7.0 ile bir bayinin aracı, bu ayar ne olursa olsun kalan tutarı her zaman çevrimiçi tahsil eder. Bayilerin ve müşterilerinin ne gördüğü için bayi sayfalarına bakın.
:::

---

## 🤝 Teslimde Ödeme: Sitede Ödeme Alınmaz {#pay-at-pickup}

6.9.0 sürümünden beri. Tutarın tamamını aracı teslim ederken alıyorsanız **Teslimde ödeme**'yi seçin. Site o zaman kart, havale ya da kapora istemez. Ziyaretçi **rezervasyon talebi** gönderir, siz onaylar ya da reddedersiniz; rezervasyon onayınızla kesinleşir. Ayar varsayılan olarak kapalıdır.

:::warning Açmadan önce
- **MHM Rentiva Pro kullanıyorsanız önce Pro'yu son sürümüne güncelleyin**, sonra bu ayarı açın. Eski Pro sürümü ödenmemiş talepleri gelir sayar.
- Gelir için **MHM Rentiva'nın kendi raporlarına** bakın. WooCommerce Analytics henüz ödenmemiş talepleri de sayar.
:::

### Nasıl açılır

1. **MHM Rentiva > Ayarlar > Ödeme sekmesinde** **Kiralama ödeme türü**'nü **Teslimde ödeme** yapın.
2. **Talep onay süresi (saat)** değerini girin: varsayılan 24, en az 1, en çok 720. Bu sürede onaylamadığınız talep iptal edilir, araç yeniden kiraya açılır ve müşteriye e-posta gider. Teslim saati daha yakınsa süre o saatte biter.
3. Kaydedin. Ekran ödeme sayfanızın olmadığını söylüyorsa **Ödeme sayfasını oluştur**'a basın. Sayfanın yayında olmadığını söylüyorsa **Sayfayı düzenle** ile açıp yayımlayın. Bu sayfa olmadan ziyaretçi talep gönderemez.

Talebin üç müşteri e-postasından biri kapalıysa ikinci bir uyarı çıkar, çünkü müşteriler o zaman sizden haber alamaz.

![Ödeme ayarlarında Teslimde ödeme](/img/docs/screens/pickup-settings-tr.webp)

*Ayarlar > Ödeme sekmesi, "Teslimde ödeme" seçili*

Bu ayar açıkken kendi araçlarınızda araca özel kapora oranı, **Kalan ödeme** ayarı ve **Ön ödeme bildirimi** kullanılmaz. Hiçbiri silinmez; başka bir ödeme türü seçtiğinizde yeniden çalışır.

### Nerede geçerlidir

**Kendi araçlarınızın** kiralamalarında geçerlidir. Şunlar, burada ne seçerseniz seçin, eskisi gibi ödenir:

- bayi araçları (Pro),
- transferler,
- mağazanızdaki öteki ürünler.

Bunlar rezervasyon talebiyle aynı sepette durmaz. Müşteriye önce talebi göndermesi ya da kaldırması söylenir.

### Ziyaretçi ne görür

- **Ödeme sayfası:** araç, tarihler ve fiyat, müşterinin bilgileri ve ödeme yöntemlerinin yerinde **Ödeme araç tesliminde** kutusu. **Şimdi ödenecek** 0'dır, tutarın tamamı **Teslimde ödenecek** satırındadır. Düğmede **Rezervasyon talebi gönder** yazar.
- **Teşekkür sayfası:** "Talebinizi aldık"; talep numarası, tarihler ve en geç ne zaman yanıt vereceğiniz yazar.
- **Hesabım:** rezervasyon **Bekleyen** durumundadır, tutarın altında **Teslimde ödenecek** yazar. Ödeme düğmesi yoktur.
- **Birden çok araç** tek talepte istenebilir. Her araç ayrı bir rezervasyondur: her birini ayrı onaylar, reddeder ve ödemesini ayrı işaretlersiniz.

![Rezervasyon talebinin ödeme sayfası](/img/docs/screens/pickup-checkout-tr.webp)

*Ödeme sayfası: talep ödeme alınmadan gönderilir*

### Talebi yanıtlamak

Talep, rezervasyon listesinde **Bekleyen** olarak durur; durumun altında son yanıt saati yazar. Satırdaki **Onayla** ya da **Reddet** bağlantısını veya rezervasyonun **Ödeme yönetimi** kutusundaki **Talebi onayla** ve **Talebi reddet** düğmelerini kullanın.

- **Onayla** rezervasyonu kesinleştirir. Tarihler bu arada dolduysa nedeni yazarak reddeder; önce rezervasyonu başka tarihe ya da araca taşıyın.
- **Reddet** rezervasyonu iptal eder. Araç yeniden kiraya açılır.
- **Süresinde yanıt verilmezse** talep kendiliğinden iptal olur. Bu, **Otomatik iptali etkinleştir** kapalıyken de çalışır.

Her birinde müşteriye bir e-posta gider. Metinler [Bildirim Şablonları](./notification-templates.md) sayfasındadır.

![Talebin Ödeme yönetimi kutusu](/img/docs/screens/pickup-box-tr.webp)

*Rezervasyon düzenleme ekranı: talep yanıtınızı bekliyor*

### Ödemeyi işaretlemek

Tutarı aracı teslim ederken alın, sonra **Ödeme yönetimi** kutusunda **Ödeme alındı olarak işaretle**'ye basın. Rezervasyon bundan sonra gelire sayılır.

- Onaylanmış rezervasyon **ödenmedi diye iptal edilmez**. Teslim saati geçince, siz işaretleyene kadar listede ve kutuda **Ödeme işaretlenmedi** yazar.
- **Yanlışlıkla mı işaretlediniz?** **Ödeme işaretini geri al**'a basın. Rezervasyonun durumu değişmez, gelirden düşer. Kayıtlı bir iade yokken yapılabilir.
- Ödenmiş rezervasyonun fiyatı değiştirilemez. Önce işareti geri alın.
- **İade elle yapılır.** İadeyi rezervasyona siz kaydedersiniz; site hiç para almadığı için para kendiliğinden geri gitmez.

### Sahte taleplere karşı koruma

Talep göndermek ücretsizdir ve siz yanıtlayana kadar aracı tutar. Bu yüzden yanıtlanmamış taleplerde sınır vardır:

- aynı e-posta adresi ya da hesap için 5, aynı internet adresi için 10,
- tek talepte 10 araç.

Son 7 günde yanıtlanmadan süresi dolan talepler de sayılır. Son 7 günde bu sınır yüzünden geri çevrilen talep varsa sayısı ayarın altında yazar.

Bu, kötüye kullanımı yavaşlatır, tam koruma değildir. Daha fazlası için **WooCommerce > Ayarlar > Hesaplar ve Gizlilik** bölümünde misafir alışverişini kapatın.

:::note Vekil sunucu ya da CDN arkasındaki siteler
Siteniz Cloudflare gibi bir vekil sunucunun arkasındaysa bütün ziyaretçiler onun adresinden geliyor görünebilir. Otel ya da ofis ağı da tek adres kullanır. Geliştiriciler güvenilen vekil başlıklarını `mhmrentiva_trusted_proxy_ip_headers` süzgeciyle tanıtabilir, sınırları `mhmrentiva_pickup_request_limits` ile değiştirebilir; 0 sınırı kapatır.
:::

### Eski sürüme dönmeden önce

MHM Rentiva 6.8.x talepleri tanımaz: onları gelir sayar ve ödenmemiş olanları iptal edebilir. Dönmeden önce başka bir ödeme türü seçip kaydedin, bekleyen talepleri yanıtlayın ve aldığınız ödemeleri işaretleyin.

---

## 🧾 Ödeme Sayfasında Ön Ödeme Bildirimi

6.6.0'dan beri müşteriye, rezervasyonu vermeden önce ön ödemeyi kabul ettiği tutarı gösterebilirsiniz. Varsayılan olarak kapalıdır; [Rezervasyon Yönetimi (Ayarlar)](./booking-settings.md#-prepayment-notice) sayfasındaki **Ön ödeme (kapora) bildirimi** bölümünden açın ve metin ya da işaret kutusu seçin.

- Bildirim, ödeme sayfasında rezervasyonu onaylayan düğmenin üstünde ve sonradan ödenen rezervasyonun ödeme sayfasında durur. Tutar, şu an ödenecek tutardır: kapora alınan rezervasyonda kapora, aksi halde tam fiyat.
- Müşteri kalan tutarı öderken gösterilmez.
- **Müşteri bir kutuyu işaretler** kipinde, kutu işaretlenmeden rezervasyon verilemez.
- Her gösterim rezervasyona kaydedilir ve rezervasyonun **Belgeler** kutusunda görünür (bkz. [Kiralama Belgeleri](../03-features-usage/rental-documents.md)). Temanız bildirimi sayfadan kaldırırsa kayıtta "doğrulanamadı" yazar.
- Sepette bir kiralama varken ödeme sayfası klasik sayfada kalır; bildirim orada görünür. Sayfayı kullanmadan doğrudan WooCommerce Store API'sine gönderilen bir ödeme, kutu kipi açıkken isteğin içinde ön ödemeyi onaylamak zorundadır.

---

## 🔎 İptal Edilen Ödenmiş Siparişler ve İade İncelemesi {#-cancelled-paid-orders-and-refund-review}

WooCommerce'te ödenmiş bir siparişi iptal ettiğinizde rezervasyon da iptal edilir; siparişte hâlâ iade edilebilir para varsa rezervasyon **iade incelemesine** alınır. 6.6.0'dan beri.

- Tek bir e-posta alırsınız, siparişe not düşülür ve rezervasyon geçmişine kaydedilir. İnceleme, [Rezervasyonlar](../03-features-usage/bookings.md#cancellation-and-refund) sayfasında **İnceleme gerekiyor** altında anlatılanla aynıdır: siparişi iade edin (ortak siparişte yalnız bu rezervasyonun satırını) ya da incelemeyi **İade yapılmayacak** ve bir gerekçeyle kapatın.
- Daha önce "İade yapılmayacak" ile kapattığınız bir inceleme yeniden açılmaz; bunun yerine siparişe bir not, günlüğe bir satır eklenir.
- İnceleme açıkken sipariş yeniden açılırsa inceleme açık kalır.
- **Saatlik denetim.** Eklenti saatte bir, bu sürümden önce iptal edilenler dahil, hâlâ ödenmiş para tutan iptal edilmiş siparişleri arar. Rezervasyonun durumunu hiçbir zaman değiştirmez. 6.6.0'a güncelledikten sonra ilk denetimler eski iptal edilmiş siparişlerden de geçer; bu yüzden her biri için bir inceleme e-postası alabilirsiniz.
- **Uyarı.** Bekleyen rezervasyonlar varken rezervasyon listesi ve pano kalıcı bir uyarı gösterir; örneğin "1 rezervasyon iade incelemesi bekliyor: kararınızı bekleyen ödenmiş para tutuyor", filtrelenmiş listeye bir bağlantıyla.

### Birkaç rezervasyon ya da ürün içeren sipariş

6.10.0'dan itibaren böyle bir siparişteki bir rezervasyonu iptal etmek **yalnız onun payını iade eder**; iade siparişin ödeme yöntemiyle yapılır. Öteki rezervasyonlara ve ürünlere dokunulmaz. Pay kesin olarak hesaplanamazsa hiçbir tutar kendiliğinden iade edilmez: rezervasyon **İnceleme gerekiyor** durumunda bekler ve **İade** kutusu ne yapılacağını yazar. Adımlar [Rezervasyonlar](../03-features-usage/bookings.md#shared-orders) sayfasında.

### Gönderilmiş ama siparişte kaydı olmayan iade {#refund-without-record}

Ödeme yöntemi iadeyi gönderdiği hâlde WooCommerce onu siparişe kaydedemeyebilir. 6.10.0'dan itibaren rezervasyonun **İade** kutusu bu durumda **İade gönderildi ama siparişte kaydı yok** yazar ve MHM Rentiva o siparişte yeni iade başlatmaz.

**Tekrar iade etmeyin.** İadeyi ödeme yönteminizde kontrol edin, sonra WooCommerce siparişine elle kaydedin.

---

## ⏱️ Ödeme Son Tarihi ve Ödeme Yöntemi

- **Ödeme son tarihi rezervasyon anından itibaren sayılır** ve rezervasyonla birlikte saklanır. Otomatik iptal bu saklanan zamanı okur. Kartı reddedilip banka havalesine geçen müşteri daha uzun bir son tarih alır, hiçbir zaman daha kısa değil. Banka havaleleri, belirlediyseniz **Banka havalesi ödeme süresi (dakika)** değerini kullanır (bkz. [Rezervasyon Yönetimi (Ayarlar)](./booking-settings.md)).
- **Banka havalesi, aracın alış saatinden daha uzun beklemez** (6.10.0'dan beri). Alış saati ödeme süresinden önceyse süre alış saatinde biter.
- **Gerçek ödeme yöntemi gösterilir.** **Ödeme yönetimi** kutusu ve rezervasyon listesi, genel bir "Çevrimiçi" yerine WooCommerce siparişinin ödeme yöntemini, örneğin banka havalesi ağ geçidinizin başlığını gösterir.
- **WooCommerce sipariş ekranı** artık MHM Rentiva'nın iç anahtarlarını özel alanlar arasında listelemez; bir **Rezervasyon: #N** bağlantısı sizi rezervasyona götürür.

:::note Önceki sürümden güncelleme
Güncellemeden önce açılmış rezervasyonlar, son tarih artık rezervasyon anından sayıldığı için bir kez beklenenden birkaç dakika erken iptal edilebilir.
:::

---

## 🔄 Fiyat Değişikliği ve Yeniden Denenen Ödeme {#price-changes-and-retries}

6.7.0'dan itibaren:

- **Açık sepet güncel fiyatı izler.** Bir kiralama sepette beklerken [fiyat takvimini](../03-features-usage/pricing-calendar.md) değiştirirseniz sepet yeni fiyata geçer. Toplam değiştiyse ya da kapora artık mümkün değilse sipariş bir kez "Kiralamanızın fiyatı değişti. Lütfen yeni toplamı kontrol edin." iletisiyle reddedilir; müşteri ödemeden önce yeni toplamı görür. Fiyatı hesaplanamayan araç adıyla söylenir.
- **Kiralama günü sınırları sepette ve ödemede de geçerlidir.** Kiralama sepete eklendikten sonra minimumu yükseltirseniz satır bir iletiyle sepetten çıkar. Ödenmiş sipariş asla reddedilmez, transferler muaftır.
- **Ödemesi reddedilen müşteri** aynı kaporayla yeniden deneyebilir ya da **Kapora** ile **Tam ödeme** arasında geçiş yapabilir. Yeni sipariş kendi rezervasyonunu alır. Ödenmemiş ilk rezervasyon iptal edilir, geçmişine yeni siparişin numarası yazılır ve müşteriye iptal e-postası gitmez.
- **Kalan ödemenin son tarihine bir saatten az kaldıysa kapora alınmaz;** bu, siparişin ödeme sayfasında da geçerlidir. Müşteri tutarın tamamını öder.
- **Sipariş düğmesi bekler:** müşteri kapora ile tam ödeme arasında geçiş yapınca düğme, yeni toplam sayfaya gelene kadar beklemede kalır. Başka ürünler de olan sepette **Kapora** seçili kalır.
- **Tamamı ödenen kiralama** artık rezervasyon ekranında ve kiralama sözleşmesinde kapora artığı olmadan kaydedilir.
- **Sipariş başarısız olur ya da beklemeye alınırsa** başlamış kiralama durumunu korur, iptal edilmiş rezervasyon iptal kalır ve elle kaydettiğiniz ödeme silinmez. Siparişe bir not düşer.

---

## 🔁 Bilmeye Değer Ödeme Ayrıntıları

- **Reddedilen kart rezervasyonu iptal etmez.** Rezervasyon ödemeyi bekler ve müşteri WooCommerce'in **Öde** bağlantısıyla yeniden ödeyebilir. Yalnızca **Ödeme son tarihi (dakika)** içinde ödeme gelmezse otomatik iptal edilir (bkz. [Rezervasyon Ayarları](./booking-settings.md)).
- **Kapora için çok geç rezerve edilen transfer** (Pro): aracın kalan tutarı çevrimiçi ödeniyorsa, başlangıcına ücretsiz iptal saati artı 24 saatten az kalan transfer, kiralamadaki gibi tam ödenir. Kalan tutarı her zaman çevrimiçi tahsil eden bayi aracı da buna dahildir.
- **Rezervasyonu başka bir araca taşımak**, kapora ödemesi hâlâ sürerken (örneğin beklemedeki bir havale) rezervasyonun ödeme koşullarını korur; kalan tutar kaybolmaz. Kendi araçlarınızla bayi araçları arasındaki taşıma, ödeme tamamlanana ya da siparişi iptal edilene kadar bekler.
- **Kalan ödeme siparişi bakiyeyi yalnızca yeni parayla kapatır.** Rezervasyonun güncel bağlantısından gelen ve borcun tamamını karşılayan ödeme bakiyeyi kapatır. Güncel olmayan bir bağlantı ya da önceki bir ödemeden sonra yeniden ödendi durumuna geçen bir sipariş bakiyeyi olduğu gibi bırakır ve siz **Kontrol ettim**'e tıklayana kadar rezervasyonda bir uyarı tutar.
- **Fiyatları vergisiz giren mağazalar:** kapora ödendikten sonra bir rezervasyon yeniden fiyatlandırıldığında kalan tutar kaporanın vergisini hesaba katar; MHM Rentiva ne kadar para elinde kaldığını hesaplarken iadeler vergileri çıkarılarak sayılır.
- **Sepetteki transfer** güzergâhını ve alış saatini gösterir; dönüş tarihi göstermez.
- **İptal edilmiş ya da iade edilmiş bir kiralamanın teşekkür sayfası** artık rezervasyonun alındığını söylemez ve ödeme için havale bilgilerini göstermez.

---

## 🛠️ Desteklenen Ödeme Yöntemleri

WooCommerce ile uyumlu tüm eklentiler MHM Rentiva ile çalışır. En sık kullanılanlar:
- **Global:** Stripe, PayPal, Square.
- **Yerel (Türkiye):** iyzico, PayTR, Param.

---

![Ayarlar > Ödeme Ayarları sekmesi](/img/docs/screens/settings-payment.webp)

*MHM Rentiva > Ayarlar > Ödeme sekmesindeki depozito ve diğer ayarları gösteren ekran*

---

---

### Bölüm Özeti
- Frontend ödemeleri için **WooCommerce zorunludur**.
- Kiralamalarda klasik sepet ve ödeme sayfaları kullanılır; **kapıda ödeme** kiralamada sunulmaz.
- **Depozito** özelliği ile ön ödeme alabilirsiniz.
- Manuel rezervasyonlar için **Offline** ödeme desteği mevcuttur.
- **Teslimde ödeme** ile sitede ödeme almadan rezervasyon talebi toplarsınız.
- **Kalan ödeme** ayarı, kaporanın geri kalanını ücretsiz iptal süresi bitmeden çevrimiçi tahsil etmenizi sağlar.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Tek sayfada rezervasyon; iptal edilen rezervasyon ortak siparişte yalnız kendi payını iade eder; kaydı olmayan iade; e-postada ve Hesabım'da banka bilgileri; havale süresi alış saatinde biter. |
| 29.12.2026 | 6.9.0 | **Teslimde ödeme**: sitede ödeme alınmadan rezervasyon talebi. |
| 27.12.2026 | 6.8.0 | Tek siparişte birkaç rezervasyon ya da ürün: birini iptal etmek siparişi iade etmez; rezervasyonun satırını iade edin. |
| 23.12.2026 | 6.7.0 | Açık sepette fiyat değişikliği, ödemede kiralama günü sınırları, reddedilen ödemeyi yeniden deneme, geç kalan kapora, başarısız ya da beklemedeki siparişler. |
| 14.12.2026 | 6.6.0 | Ön ödeme bildirimi, iptal edilen ödenmiş siparişlerin iade incelemesi, saatlik denetim ve uyarı, rezervasyon anından sayılan ödeme son tarihi, gerçek ödeme yöntemi ve daha temiz WooCommerce sipariş ekranı. |
| 03.12.2026 | 6.5.2 | Havale kartında ve rezervasyon e-postasında son ödeme saati; dekont boyut sınırı. |
| 02.12.2026 | 6.5.1 | Karışık sepette ödeme seçenekleri kapora kartının vurgu rengini kullanır. |
| 01.12.2026 | 6.5.0 | Kalan ödeme ayarı (Teslimde ya da Çevrimiçi), son tarihte olanlar, tek başına ödeme kuralı, reddedilen kart, araç taşıma ve vergi notları eklendi. |
| 18.11.2026 | 6.4.0 | Klasik sepet sayfası ayarı, ödeme sayfası etiketleri, kapıda ödeme kuralı, misafire hesap önerisi ve havale kartı eklendi. |
| 18.03.2026 | 4.21.2 | İçerik hibrit modele göre güncellendi. |
| 26.02.2026 | 4.21.0 | İlk sürüm oluşturuldu. |


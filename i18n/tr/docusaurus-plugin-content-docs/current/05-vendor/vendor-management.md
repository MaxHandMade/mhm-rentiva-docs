---
id: vendor-management
title: Bayi Ekosistemi (Bayi Yönetimi)
sidebar_label: Bayi Yönetimi
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
MHM Rentiva, tek bir kiralama sitesini çok bayili bir pazar yerine dönüştürebilir. Bu sayfa pazar yerini iki taraftan anlatır: bayinin **bayi panelinde** gördükleri ve yönetici olarak **Bayi Yönetimi** ekranında yaptıklarınız.
:::

# 🤝 Bayi Yönetimi

Bayi Yönetimi **MHM Rentiva > Bayi Yönetimi** altındadır. Sayfa tek sayfalık bir uygulamadır (React): aşağıdaki sekmeler sayfa yenilenmeden açılır.

---

## 🏗️ 1. Bayi Rolü ve Yetkilendirme

### `rentiva_vendor` Rolü
Onaylanan her bayiye bu rol verilir. Rolün yetkileri:
- `edit_posts`: Kendi araçlarını ekleyebilir.
- `upload_files`: Araç görselleri yükleyebilir.
- `read`: Bayi panelini açabilir.

### Bayi durumları
Bir bayi hesabı şu durumlardan birindedir:

| Durum | Anlamı |
| :--- | :--- |
| **Aktif** | Normal durum. Panel açıktır, ilanlar yayındadır. |
| **Askıya Alındı** | Sizin verdiğiniz karar. İlanlar gizlenir, müşteriler bayiye yazamaz, panel bölümler yerine kısa bir not gösterir. |
| **İptal edildi ve engellendi** | **İptal et ve engelle** ile sizin verdiğiniz karar. Bayi rolü kalkar, hesap yeniden başvuramaz. Hesap müşteri hesabı olarak kalır. |
| **İptal edildi, engel kaldırıldı** | Engelini kaldırdığınız hesap. Yeniden başvurabilir; rol kendiliğinden geri gelmez. |

### 🛡️ Mülkiyet Zorunluluğu (`VendorOwnershipEnforcer`)
Bayiler birbirinin araçlarına ve rezervasyonlarına ulaşamaz:
- Bayi yalnızca kendisine ait araçları düzenleyebilir.
- wp-admin'deki araç listesi bayinin kendi kayıtlarıyla sınırlanır.
- Ortam kütüphanesinde bayi yalnızca kendi yüklediği dosyaları görür.

---

## 📋 2. Başvurular

Başvuru verileri `mhmrentiva_vendor_app` kayıtları olarak saklanır: `Beklemede` → `Onaylandı` / `Reddedildi`. Form, belgeler ve sözleşme [Bayi Başvurusu](/docs/vendor/onboarding) sayfasında anlatılır.

**Bekleyen Başvurular** sekmesi: bir başvuruyu açıp okuyabilir, belgelere bakabilir (her açılış kaydedilir) ve onaylayabilir ya da reddedebilirsiniz. Onayda kullanıcıya `rentiva_vendor` rolü verilir, başvuru verileri kullanıcının profiline kopyalanır ve hoş geldin e-postası gider. Onay ayrıca bayiye herkese açık profil adresini verir; böylece dizin kartı bayinin sayfasına bağlanır. Onayladığınız ya da yeniden etkinleştirdiğiniz bir bayi, bir yönetici kullanıcı profilini kaydettiğinde bayi rolünü korur.

---

## 🖥️ Bayi paneli (bayinin gördükleri) {#vendor-panel}

Bayi paneli **Bayi Paneli** adlı sayfadır. MHM Rentiva bu sayfayı kendisi oluşturur; adresi varsayılan olarak `/satici-panel/` olur. Bayi panele Hesabım'daki **Bayi Paneli** sekmesinden ulaşır. Giriş yapmamış ziyaretçi giriş sayfasına, bayi olmayan giriş yapmış müşteri başvuru formuna (başvurular kapalıyken Hesabım'a) yönlendirilir. Başvurusu beklemede olan ya da hesabı askıya alınmış bayi, bölümler yerine kısa bir not görür. Yönetici olarak siz de paneli açabilirsiniz; panel bayi verisi göstermez ve bunu söyler.

### Yerleşim
- **Üst satır:** bayinin adı ve `★ 4,8 · 214 değerlendirme · 38 ilan · 31 aktif` gibi bir özet (değerlendirme yoksa *Henüz değerlendirme yok*).
- **Düğmeler:** **+ Yeni ilan** ve **Çıkış**.
- **Menü:** içeriğin üstünde, Hesabım gibi tek satırlık sekmeler. Sığmayan sekmeler **Daha fazla** altına iner; telefonda satır yana kayar.
- **Sayfa başlığı:** gösterilen bölümün adı.

### Bölümler

| Sekme | Ne gösterir |
| :--- | :--- |
| **Panel** (başlığı **Genel bakış**) | Okunmamış en yeni **site uyarısı**, sonra kartlar: **Aktif ilanlar**, **Rezervasyonlar, son 30 gün**, **Hakediş, son 30 gün**, **Kullanılabilir bakiye** (**Ödeme talep et** ile) ve **Güven puanı** (**Puanı neler etkiliyor?** ile). Altında **Yapılacaklar** listesi (boşsa görünmez) ve **Son rezervasyonlar** ile **Tüm rezervasyonlar**. |
| **İlanlarım** | Her ilan bir satır; sayfada 50 ilan. |
| **Rezervasyonlar** | Bayinin araçlarındaki tüm rezervasyonlar. |
| **Hakediş ve Ödemeler** | Bakiye kartları, ödeme talebi, ödeme geçmişi ve hesap hareketleri. |
| **Yorumlar** | Ortalama puan ve bayinin araçlarına yazılan tüm yorumlar. |
| **Güven puanı** | Puanın nasıl hesaplandığı, Doğrulanmış bayi rozeti, site uyarıları, kurallar ve geçmiş. |
| **Mesajlar** | Müşterilerle ve site yönetimiyle yazışmalar (yalnız mesajlaşma lisanslıysa görünür). |
| **Profilim** | Genel profil bilgileri ve ödeme hesabı. |

Sekme adının yanındaki sayılar: ilan sayısı (**İlanlarım**), güven puanı (**Güven puanı**) ve bayiyi bekleyen yazışmalar (**Mesajlar**).

#### Genel bakış: yapılacaklar
**Yapılacaklar** listesi en acilden başlayarak en fazla beş kalem taşır: süresi dolmuş ama hâlâ yenilenebilir ilan (**Yenile**), **Süresi doluyor** uyarısı olan ilan, **İlan ücreti bekliyor** (**Ödemeyi tamamla**), **İncelemede** olan bir ceza gerekçesi, **Yanıtınızı bekliyor** diyen bir müşteri (**Yanıtla**) ve site yönetiminden gelen yeni bir yanıt.

![Bayi paneli, Genel bakış](/img/docs/screens/vendor-panel-overview.webp)

*Bayi paneli > Genel bakış: kartlar, yapılacaklar ve son rezervasyonlar*

#### İlanlarım
Sütunlar: **Araç** (ad, plaka ve yıl), **Kategori**, **Günlük fiyat**, **Süre**, **Durum**, **Eylemler**. **Süre** sütunu ilanın ne kadar süre daha yayında kalacağını aciliyet rengiyle gösterir.

| İlan durumu | Düğmeler |
| :--- | :--- |
| Aktif | **Duraklat**, **Geri çek**, **Sorun bildir** |
| Duraklatıldı | **Devam ettir**, **Geri çek** |
| Süresi doldu | **Yenile** (yenileme süresi içinde; sonra ilan kendiliğinden geri çekilir) |
| Geri çekildi | **Yeniden Listeleme** (bekleme süresinden sonra; yeniden listelenen ilan tekrar incelenir) |
| Ödeme bekleniyor | **Ödemeyi tamamla** (ilan ücreti ödenmemiştir) |
| Reddedildi | Sizin yazdığınız gerekçe |

İlanın kategorisi, fiyatı ve fotoğrafları panelden düzenlenemez; bayi değişiklik için **Sorun bildir** ile size yazar.

**Geri çek** ve **Duraklat** önce bedeli gösteren bir pencere açar: son 12 aydaki geri çekme sayısı, para cezası, güven puanının önceki ve sonraki değeri ve yeniden listelemeden önceki bekleme süresi. Sebep isteğe bağlıdır. Boş bırakılırsa işlem ceza kabul edilerek yapılır; en az 20 karakter yazılırsa itiraz sayılır ve ceza kararınıza kadar askıda kalır. Duraklatmak güven puanına mal olur, para cezası yoktur; pencere ve ilan satırı bu ay kaç duraklatma hakkı kaldığını gösterir.

![Bayi paneli, İlanlarım](/img/docs/screens/vendor-panel-listings.webp)

*Bayi paneli > İlanlarım: Duraklat, Geri çek ve Sorun bildir düğmeleriyle ilan tablosu*

![Aracı çek penceresi](/img/docs/screens/vendor-panel-withdraw.webp)

*Aracı çek penceresi: son 12 aydaki geri çekmeler, ceza, güven puanı ve yeniden yayın*

#### Yeni ilan
**+ Yeni ilan** ilan formunu panelin içinde açar (**İlanlarım** sekmesi seçili kalır). Aynı form `[rentiva_vehicle_submit]` kısa koduyla ayrı bir sayfada da kullanılabilir: bkz. [Bayi araç gönderimi](../03-features-usage/shortcodes/vehicle-submit.md). Telefonda form üst satır ve menü olmadan açılır; geri dönmek için **İlanlarım** bağlantısı vardır.

#### Rezervasyonlar
**Tümü**, **Yaklaşan**, **Geçmiş** ve **İptal** sekmeleri (her biri sayılı), sayfada 20 rezervasyon. Sütunlar: **No.**, **Araç**, **Müşteri**, **Tarihler**, **Toplam**, **Durum**, **Eylemler** (**Ayrıntılar** ve **Sorun bildir**). Ödenen sipariş rezervasyonu kendiliğinden onaylar; bayinin onaylayacağı bir şey yoktur. Bayi müşterinin rezervasyonunu iptal edemez; bir rezervasyonu karşılayamıyorsa **Sorun bildir** ile size yazar.

**Ayrıntılar** sayfası rezervasyon numarasını, hizmet türünü, aracı, teslim alma ve dönüşü, toplamı, **Ödeme durumu** ve müşteriyi gösterir. Müşteri bölümünde ad her zaman görünür. Telefon ile il / ülke rezervasyon onaylanınca görünür (o zamana kadar *Rezervasyon onaylanınca görünür* yazar); e-posta adresi hiçbir zaman gösterilmez. Transfer rezervasyonlarında güzergâh, yolcu ve bagaj da eklenir.

Rezervasyonun kalan tutarı çevrimiçi ödeniyorsa (bayi aracında her zaman böyledir, bkz. [Komisyon ve kalan tutar](#commission-and-the-remainder)) bir **Kalan tutar** satırı durumu gösterir:

| Satır | Anlamı |
| :--- | :--- |
| *Kalan tutarın son ödeme tarihi: (tarih ve saat)* | Müşterinin o zamana kadar süresi var. |
| *Kalan tutar için havale bekleniyor — süre doldu (karar siteye ait)* | Havale bekleniyor ve süre doldu; karar sizindir. |
| *Beklemede — karar siteye ait* | Rezervasyonu beklemeye aldınız ya da kayıtları otomatik okunamıyor. |
| *Ödenmemiş borç* | Kiralama başladı ya da bitti, kalan tutar hâlâ ödenmedi. |
| *Ödendi* | Ödenecek bir şey kalmadı. |

Kalan tutarı teslimde ödenecek rezervasyonda sayfa bunun yerine **Teslimde ödenecek** gösterir.

#### Hakediş ve Ödemeler
- **Bakiye kartları:** **Kullanılabilir bakiye**, **Beklemede (tahsilat sürecinde)** ve **Toplam ödenen**. Eksi bakiyenin nedeni kartta yazar: iadeler ya da cezalar tahsil edilmiş kazancı aştı; ödeme talep edilmeden önce sonraki kazançlar farkı kapatır. Başka para biriminde tutulan tutarlar ayrı listelenir ve ödeme taleplerine dahil değildir. Bekleyen komisyon kiralama bitince değil, ödemeden 7 gün sonra serbest kalır ("Ödemeden 7 gün sonra serbest kalır.").
- **Ödeme talep et:** bayi bir tutar girer. Form en az ödeme tutarını, ödemenin gideceği maskeli IBAN'ı ve **IBAN'ı değiştir** bağlantısını gösterir. Kullanılabilir IBAN yoksa ya da bakiye asgari tutarın altındaysa form yerine nedeni yazılır. Açık bir talep varken form yerine **Bekleyen ödeme talebi** kartı görünür: bir bayinin aynı anda tek açık talebi olabilir.
- **Ödeme talepleri:** talep, son değişiklik, tutar, durum ve **Makbuz**; talep reddedildiyse ret gerekçeniz. Makbuz fatura değildir.
- **Hesap hareketleri:** sayfada 20 hareket; tarih, açıklama (sipariş, araç, tür), **Brüt**, **Komisyon**, **Net** ve durum. Siparişi artık ödenmiş olmayan bir kredi **Beklemede** görünür ([Komisyon ve kalan tutar](#commission-and-the-remainder)). **Durum** sütunu sitenin dilinde gösterilir.

#### Güven puanı
Puan 0 ile 100 arasındadır ve her gün yeniden hesaplanır. Sayfa **Doğrulanmış bayi rozeti**ni (her koşul *tamam* ya da *henüz değil* işaretiyle), puanı satır satır açıklayan bir tabloyu, puana sayılan **Site uyarıları**nı, duraklatma, geri çekme ve iptal kurallarını ve **Puan ve ceza geçmişi**ni gösterir. Geçmişte kesilmiş bir cezanın yanında **Cezaya itiraz et** düğmesi vardır; açık itirazın durumu görünür. **Yöneticiye yaz** size serbest bir mesaj açar.

#### Profilim
- **Dizinde ve profilde görünenler:** profil fotoğrafı (JPG veya PNG, en fazla 2 MB), genel profil adresi (eski adres yenisine yönlendirir; başka bir bayinin bıraktığı adres alınamaz), telefon (genel profilde görünmez), şehir (yeni ilanların şehri buradan gelir) ve **Hakkında**. **Profilimi görüntüle** genel sayfayı açar.
- **Ödeme hesabı:** maskeli IBAN. Değiştirmek için bayi yeni IBAN'ı girer, e-postasına 6 haneli bir kod gelir (15 dakika geçerli, tek kullanımlık) ve talebi gönderir; talebi siz **IBAN Talepleri** altında onaylarsınız. O zamana kadar ödemeler kayıtlı IBAN'a gider. Kayıtlı IBAN'ı olmayan bayi ilk IBAN'ını aynı yoldan girer. Hesabın e-posta adresi son 72 saatte değiştiyse değişiklik talebi alınmaz.

#### Panelde site uyarıları
Bir bayiyi uyardığınızda (aşağıya bakın) **Genel bakış**'ın en üstünde bir kutu görünür: sebep, tarih, yazışmaya bağlantı, notunuz, düşen güven puanı ve hesabın askıya almaya ne kadar yaklaştığı. **Okudum** kutuyu kapatır, **Site yönetimine yaz** size mesaj açar; okunmamış başka uyarılar sayılır. **Güven puanı** sayfası sayılan her uyarıyı **Site uyarıları** altında listeler. Adınız hiçbir zaman gösterilmez. Geri alınmış ya da süresi geçmiş uyarı bayiye görünmez.

#### Mesajlar
**Mesajlar** sekmesi bayinin yazışmalarını geniş ekranda iki sütunda (liste ve yazışma), telefonda tek tek gösterir. Süzgeçler: **Yanıt bekliyor**, **Tümü** ve **Site yönetimi**. Sekmenin yanındaki sayı ve **Yapılacaklar** kalemleri bayiyi bekleyen yazışmaları sayar. En az 3 yanıttan sonra sayfa *Genelde (süre) içinde yanıtlıyorsunuz* der ve 24 saat yanıtlanmayan sorunun site yönetimine bildirileceğini hatırlatır. **Site yönetimine yaz** sizinle bir yazışma başlatır. Rezervasyon onaylanmadan önce müşteri mesajındaki telefon, e-posta ve bağlantılar gizlenir. Müşteri tarafı ve yönetici Mesajlar ekranınız için bkz. [Mesajlar](../03-features-usage/messages.md).

![Bayi paneli, Mesajlar](/img/docs/screens/vendor-panel-messages.webp)

*Bayi paneli > Mesajlar: yanıt bekleyen müşteri sorusu ve yanıt kutusu*

#### Bayiye rezervasyon e-postası
Bayi, aracına rezervasyon yapıldığında ve rezervasyonun durumu değiştiğinde e-posta alır (**Yeni rezervasyon (bayi)** ve **Rezervasyon durumu değişti (bayi)** şablonları). E-postada müşterinin adı, rezervasyon numarası, tarihler, mağaza para biriminde toplam ve rezervasyon listesindeki adıyla **Ödeme durumu** bulunur. Müşterinin e-posta adresi, telefonu ve iptal gerekçesi e-postaya hiç girmez. Sitenin kendi araçları için, askıdaki ya da engelli bayiye e-posta gitmez. Düğme **Rezervasyonlar** sekmesini açar.

---

## 🛠️ Bayi Yönetimi ekranı (sizin yaptıklarınız) {#vendor-management-screen}

Sekmeler: **Aktif Bayiler**, **Bekleyen Başvurular**, **IBAN Talepleri**, **Komisyon** ve **Engellenenler**; sizi bekleyen işi olanların üzerinde sayaç vardır. **Bayi Ödeme Talepleri** ve **Bayi ayarları** bağlantıları sayfa başlığındadır.

### Aktif Bayiler
Aranabilir bir tablo (durum süzgeci: **Aktif**, **Askıya Alındı**, **İptal edildi, engel kaldırıldı** ya da herkes); şehir, araç sayısı, komisyon oranı ve puan gösterir. **Ayrıntılar** bayinin sayfasını açar.

Bayinin sayfasında şunlar vardır:
- **Göstergeler:** kullanılabilir bakiye, ödenen rezervasyon, iadeler ve güvenilirlik puanı.
- **Komisyon:** geçerli oran ve kaynağı, bir de **Bayiye özel oran** alanı ([Komisyon Oranları](/docs/vendor/commission-rates)).
- **Durum:** bayinin durumu, **Bayiyi askıya al** / **Bayiyi yeniden etkinleştir** ve **Bayiyi uyar**.
- **İletişim** ve **Hizmet şehri** (şehri değiştirebilirsiniz), **Ödeme ve vergi bilgileri** (IBAN maskelidir; **Göster** açar ve açılış kaydedilir; **IBAN'ı sıfırla** IBAN'ı kaldırır, bayi yenisini girer).
- **Başvuru:** tarihler, kimin onayladığı, sözleşme kabulü ve **Belgeler** (her açılış kaydedilir). **Sözleşme kabul edildi** zamanı sitenin saat diliminde gösterilir.
- **Uyarılar**, **Güvenilirlik ve ceza geçmişi**, **Ödeme Geçmişi** ve **Araçlar** listesi.

### Askıya alma ve yeniden etkinleştirme
**Bayiyi askıya al** yalnızca aktif bayide, **Bayiyi yeniden etkinleştir** yalnızca askıdaki bayide çalışır; başka istek reddedilir. Askıya alma bayi rolünü kaldırır, bayinin yayındaki ve bekleyen araçlarını taslağa çeker (siteden kalkarlar), müşterilerin bayiye yazmasını durdurur ve bayiye e-posta gönderir. **Bayiyi yeniden etkinleştir** rolü geri verir ve araçları incelemeye alır: siz onayladıkça yeniden yayına girerler.

### Bayiyi uyarma
**Bayiyi uyar** bayinin sayfasında ve bayi yazışmaları için **Mesajlar** ekranında bulunur. Pencerede bir neden (*Müşteriyi site dışına yönlendirme*, *İletişim bilgisi paylaşma*, *Kaba ya da saygısız dil*, *Yanıltıcı bilgi* ya da *Diğer*), bayiye not (en fazla 500 karakter) ve bir yazışmadan açıldıysa **Müşterinin bildirimini de kapat** seçeneği vardır. Uyarıyı yalnızca bayi görür: panelinde ve e-postayla (**Site uyarısı (bayi)** şablonu).

Uyarı belli bir ay boyunca güvenilirlik puanına ve askıya alma önerisine sayılır, sonra soluk bir satır olarak kayıtta kalır. Yanlışlıkla verilen uyarıyı **Geri al** ile geri alabilirsiniz; puanı geri gelir. Sayılan uyarı sayısı eşiğe ulaşınca sayfa bayiyi askıya almayı önerir; kendiliğinden hiçbir şey olmaz. Üç sayı **Ayarlar > Bayi Pazar Yeri > Güvenilirlik Skoru Ağırlıkları** altındadır:

| Ayar | Varsayılan |
| :--- | :--- |
| Site Uyarısı Başına Düşülen Puan | 10 |
| Uyarının Geçerli Kaldığı Ay | 12 |
| Askıya Almanın Önerildiği Uyarı Sayısı | 3 |

### İptal et ve engelle
Bayinin sayfasının altındaki **İptal et ve engelle…** bayilik ilişkisini bitirir. Bir gerekçe (kayıtta kalır ve bayiye e-postayla gider) yazar ve *Geri alınamayacağını anladım* kutusunu işaretlersiniz. Sonra:
- bayi rolü kalkar ve panel kapanır;
- ilanlar siteden kalkar;
- açık yazışmalar kapanır ve kayıtta kalır;
- kalan bakiyenin tamamı için tek bir ödeme talebi açılır (asgari tutar aranmaz);
- bayiye tek bir e-posta gider (**Bayilik iptal edildi (bayi)**);
- engeli kaldırana dek hesap ve e-posta adresi bir daha başvuramaz.

Yapılmış rezervasyonlar sürer; onları müşterilerle siz çözersiniz. Hesap müşteri hesabı olarak kalır ve kiralama yapabilir. Engellenen hesabın sayfasında bir **Kalan bakiye** kartı (talep açılmadıysa **Kalan bakiye için ödeme talebi oluştur**) ve bir **Banka bilgisi** kartı görünür: iptal edilen hesap kendi IBAN'ını giremez, bu yüzden IBAN'ı ve hesap sahibini orada siz girersiniz (şifreli saklanır; bayiye son dört haneyi içeren bir e-posta gider).

### Engellenenler
**Engellenenler** sekmesi engellenen hesapları listeler: hesap, e-posta, tarih, neden, uyarı sayısı ve bakiye. **Engeli kaldır** hesabın yeniden başvurmasına izin verir; bayi rolünü, ilanları ya da yazışmaları geri vermez ve kaldırma kayıtta (kim, ne zaman) kalır.

### IBAN Talepleri ve Komisyon
**IBAN Talepleri** bayilerin istediği IBAN değişikliklerini listeler (geçerli IBAN maskeli, istenen IBAN); her birini onaylar ya da reddedersiniz. Satır, bayinin e-posta adresinin en son değiştiği tarihi gösterir; siz karar verirken talep değiştiyse karar reddedilir ve yeniden karar verirsiniz. **Komisyon** sekmesi genel oranı ve hacim kademelerini taşır: bkz. [Komisyon Oranları](/docs/vendor/commission-rates).

### Geliştiriciler için: uyarılar
- REST (`mhm-rentiva/v1` ad alanı, yalnız yöneticiler): `GET` ve `POST /vendors/vendors/{id}/warnings` uyarıları listeler ve uyarı verir; `POST /vendors/vendors/{id}/warnings/{warning_id}/revoke` bir uyarıyı geri alır.
- `mhmrentiva_vendor_warned( int $vendor_id, array $warning )` eylemi uyarı kaydedildikten sonra çalışır (bayi e-postası bunu dinler).

### Rezervasyon belgelerinde bayi araçları {#vendor-documents}

MHM Rentiva Pro 6.8.0'dan beri (MHM Rentiva 6.6.0 veya daha yenisini gerektirir). Bir rezervasyonun belgelerindeki işletme bilgileri sitenin kendi bilgileridir (**Ayarlar > Rezervasyon yönetimi**). Bir bayinin sahibi olduğu araç için bu, gerçeğin yalnızca yarısıdır: kiralamaya site aracılık etti, aracı ise bayi kiraya veriyor. Bu yüzden bir bayinin aracının rezervasyonunda:

- **Personel uyarısı.** Rezervasyonun **Belgeler** kutusunda "Bu araç bir bayiye ait. Belgelerindeki işletme bilgileri sitenin kendi bilgileridir." yazısını görürsünüz.
- **Başlık.** Kiralama sözleşmesi ile teslim ve iade tutanakları sizin bloğunuzu "Aracı platform" başlığıyla açar.
- **Araç sahibi.** Belgeler, bayinin bilgilerini taşıyan bir **Araç sahibi** satırı ekler; bilgiler belge mühürlenirken alınır, böylece her nüsha (e-posta, basılı çıktı, kişisel veri dışa aktarımı) onları taşır: hesap sahibi adı (yoksa görünen ad), şehir ve 10 haneli vergi numarasıyla vergi dairesi. 11 haneli numara kişisel kimlik numarasıdır ve hiçbir zaman yazdırılmaz. Her kalem düz metinden tek satırdır ve en fazla 120 karakterdir.

Bilgiler bayinin profilinden gelir ve bayinin kendi beyanıdır; site bunları doğrulamaz. Hesap sahibi adı bir ödeme alanıdır; bu yüzden bir bayi oraya başkasının adını yazdıysa o ad yazdırılır. Yeni bir bayinin belgelerini vermeden önce bilgileri bayinin profilinde kontrol edin. Bu, Pro lisansı bitmiş olsa da çalışır; böylece bir bayinin aracı hiçbir zaman sitenin kendi kiraya verdiği araç gibi görünmez. Bayisiz bir site değişiklik görmez. Bkz. [Kiralama Belgeleri](../03-features-usage/rental-documents.md).

### İlgili ekranlar
- **MHM Rentiva > Bayi Ödeme Talepleri**: ödemeleri onaylama ve reddetme, bkz. [Ödeme Talepleri](/docs/vendor/payout-requests).
- **MHM Rentiva > Bayi Raporları**: bayilerin bildirdikleri ve itirazları, bkz. [Bayi Raporları](../03-features-usage/vendor-reports.md).
- **MHM Rentiva > Ayarlar > Bayi Pazar Yeri**: ödemeler (**Tüm bayi ödemelerini dondur**, **Minimum Ödeme Tutarı**), ilan ve geri çekme kuralları, güvenilirlik skoru ağırlıkları, **İlan Ücreti**, **Bayi Sözleşmesi** ve **Hakediş Makbuzu**.

:::note IBAN ve kimlik belgeleri için şifreleme anahtarı
IBAN'lar ve kimlik belgeleri şifreli saklanır. En güçlü koruma için `wp-config.php` dosyasına kendi anahtarınızı ekleyin. Anahtar tanımlı değilken Bayi Yönetimi sayfası hazır bir satırla bir uyarı gösterir; satırı bir kez, "That's all, stop editing!" satırının üstüne `wp-config.php` içine kopyalayın. Sonra silmeyin: bu anahtarla kaydedilen veri anahtarsız okunamaz, farklı ya da kayıp anahtar veriyi okunamaz bırakır. Siteyi taşırken satırı WordPress anahtarlarıyla birlikte taşıyın. **Anladım, bunu bir daha gösterme** uyarıyı sizin için gizler; öneri **Araçlar > Site Sağlığı** altında kalır. Bkz. [Güvenlik ve Gizlilik](/docs/vendor/security-privacy).
:::

---

## 🚐 5. Bayi Transfer Konum ve Güzergâh Yönetimi (v4.23.0)

Bayiler transfer hizmeti için konum ve güzergâh seçebilir.

### Şehre Göre Filtreleme
Bayi araç formunda (`[rentiva_vehicle_submit]`) yalnızca bayi profilindeki şehrin **konumları** ve **güzergâhları** listelenir. Bayinin şehri **Profilim**'den gelir; sunucu da ilanın şehrini, konumunu ve güzergâhını buna göre sınırlar.

### Güzergâh Bazlı Fiyat
- Bayi hizmet vermek istediği güzergâhları seçer.
- Her güzergâh için, sizin belirlediğiniz en az ve en çok fiyat arasında kendi fiyatını girer.
- Kapasite bilgileri (yolcu, bagaj) araç düzeyinde tanımlanır.

### Yönetici Görünümü
Araç düzenleme ekranında bayinin şehri ile seçtiği konumlar ve güzergâhlar görünür.

---

## 🔄 Araç Yaşam Döngüsü Yönetimi (v4.24.0)

| Özellik | Ayrıntı |
|---------|-------|
| **Durumlar** | Aktif / Duraklatıldı / Geri çekildi / Süresi doldu / İnceleme bekliyor |
| **İlan süresi** | **Ayarlar > Bayi Pazar Yeri > İlan ve Süre Ayarları** altında belirlenir, bayi yenileyebilir |
| **Geri çekme cezası** | Kademeli: kayan dönemdeki 1., 2. ve 3. ve sonraki geri çekme için bayinin aylık ortalama gelirinin yüzdesi (varsayılan %10, %25, %50); **Geri Çekilme Cezası Ayarları** altında |
| **Güvenilirlik puanı** | 0–100 performans puanı |
| **Duraklatma** | Aylık ve duraklatma başına sınırlıdır; güven puanına mal olur, para cezası yoktur |
| **Bekleme süresi** | Geri çekmeden sonra bayi yeniden listelemeden önce bekler; yeniden listelenen ilan tekrar incelenir |

Bayi bunların hepsini yukarıda anlatıldığı gibi **İlanlarım** ve **Güven puanı** sayfalarında görür.

---

## 💰 Ücretli İlan Sistemi (v4.24.1)

Bayilerden ilan yayınlamak için WooCommerce üzerinden ödeme istenebilir. Bu özelliği açıp kapatabilirsiniz.

### Yönetici Ayarları (Ayarlar → Bayi Pazar Yeri → İlan Ücreti)

| Ayar | Tür | Varsayılan | Açıklama |
|------|-----|-----------|----------|
| İlan ücretini etkinleştir | Onay kutusu | Kapalı | Ücretli ilan sistemini açar/kapatır |
| Ücret modeli | Seçim | Tek seferlik | `one_time` ya da `per_period` (her ilan döneminde) |
| İlan ücreti tutarı | Sayı | 0 | Mağaza para biriminde ücret |

### Ödeme Akışı

```mermaid
graph TD
    A[Bayi: Araç Ekle / Yenile / Yeniden Listele] --> B{İlan ücreti açık mı?}
    B -- Hayır --> C[Mevcut ücretsiz akış]
    B -- Evet --> D[Araç taslak olarak kaydedilir]
    D --> E[İlan ücreti ürünü WC sepetine eklenir]
    E --> F[WC ödeme sayfasına yönlendirme]
    F --> G{Ödeme tamamlandı mı?}
    G -- Evet --> H[Araç: İnceleme bekliyor / Yenilendi]
    G -- Hayır --> I[Araç taslak kalır, bayi yeniden deneyebilir]
```

Panelde ödenmemiş ilan **Ödeme bekleniyor** olarak ve **Ödemeyi tamamla** düğmesiyle görünür; Genel bakış'taki **Yapılacaklar** listesi de bayiyi hatırlatır.

### Tetik Noktaları

| Eylem | Ücretsiz Akış | Ücretli Akış |
|-------|---------------|-------------|
| **Yeni Araç** | Form → İnceleme bekliyor | Form → Taslak → WC Ödeme → İnceleme bekliyor |
| **Yenileme** (süresi dolmuş) | AJAX → Yaşam döngüsü yenilemesi | AJAX → WC Ödeme → Yaşam döngüsü yenilemesi |
| **Yeniden listeleme** (geri çekilmiş) | AJAX → Yaşam döngüsü yeniden listeleme | AJAX → WC Ödeme → Yaşam döngüsü yeniden listeleme |

### WooCommerce Ürünü

- **Tür:** `WC_Product_Simple` (sanal, gizli)
- **SKU:** `mhm-rentiva-listing-fee`
- **Görünürlük:** Mağazada gizli (mağaza/arama sonuçlarında çıkmaz)
- **Fiyat:** Yönetici ayarlarından dinamik okunur
- **Sepet meta:** `_mhmrentiva_listing_vehicle_id`, `_mhmrentiva_listing_action` (new/renew/relist)
- **Otomatik oluşturma:** Özellik ilk kez etkinleştirilince kendiliğinden oluşur

### Mevcut İlan Kuralı

- Özellik açıldığında mevcut aktif araçlar etkilenmez
- İlan süresi dolunca yenileme ödemesi gerekir
- Geriye dönük ücret alınmaz

### Komisyonla İlişkisi

İlan ücreti ve komisyon **birbirinden bağımsızdır:**
- Bayi ilan ücretini öder (peşin, ilan başına)
- Bayi komisyon öder (yüzde, rezervasyon başına)
- İkisi arasında indirim ya da mahsup yoktur

### Teknik Sınıf

**`ListingFeeManager`** (`src/Admin/Vehicle/ListingFeeManager.php`):
- `is_enabled()` — Özelliğin açık olup olmadığını denetler
- `requires_payment(string $action)` — Eylem için ödeme gerekip gerekmediğini belirler
- `get_or_create_product()` — WC ürününü oluşturur ya da mevcut olanı döndürür
- `add_to_cart(int $vehicle_id, string $action)` — Sepete ekler ve ödeme adresini döndürür
- `on_order_completed()` — Sipariş tamamlanınca aracı yayınlar

---

## 💵 Komisyon ve kalan tutar {#commission-and-the-remainder}

Bu kurallar bir bayiye ait araçlar için geçerlidir. Sitenin kendi araçları Lite'ın **Kalan ödeme** ayarına uyar ve komisyon yazmaz.

- **Kalan tutar her zaman çevrimiçi ödenir.** Bayinin aracında müşteri, kapora ödenen rezervasyonun kalanını ücretsiz iptal süresi bitmeden bir ödeme bağlantısıyla öder. Lite'ın **Ayarlar > Rezervasyon > Kalan ödeme** ayarı yalnızca sitenin kendi araçlarına uygulanır. Kapora almak için çok geç yapılan bayi transferi tam ödenir. Süre dolduğunda kalanı ödenmemiş rezervasyon, Lite'ta anlatıldığı gibi iade yapılmadan iptal edilir.
- **Komisyon rezervasyonun ödenen her siparişi için yazılır:** kapora, kalan tutar ve fiyat değişikliği; her biri ayrı bir kredi olarak, sipariş **İşleniyor** durumuna geçtiği anda. Kapıda ödeme sipariş **Tamamlandı** olunca yazılır. Böyle bir siparişi Tamamlandı'dan **İşleniyor**'a geri alırsanız komisyonu bekletilir (ödeme henüz alınmamış sayılır) ve sipariş notu komisyonu yalnızca ödeme alındıktan sonra serbest bırakmanızı söyler. Sipariş yeniden tamamlanınca komisyon kendiliğinden serbest kalır.
- **Bir sipariş ödenmiş olmaktan çıkarsa** (iptal, beklemede, bekleyen ya da başarısız) ve tam iade yoksa komisyonu **askıda tutulur**: bayinin bakiyesinden, bekleyen tutarlardan ve ödemelerden çıkar, bayinin hesap hareketlerinde **Beklemede** görünür. Yönetici bildirimi siparişi anar ve **Komisyonu serbest bırak**, **Siparişi iade et** (WooCommerce'te) ya da **Siparişi aç** seçeneklerini sunar. Tam iade, askıyı kendiliğinden kaldırır. Çevrimiçi ödenen bir rezervasyonun başka ürünlerle aynı siparişte olması kredi yazmayı engeller; bildirim bu durumda **Komisyonsuz kapat** seçeneğini sunar.
- **Parası ödenmiş ya da ödemesi sürmekte olan rezervasyon, sitenin araçları ile bayi araçları arasında taşınamaz.** Aynı tarafta kalırsa rezervasyon koşullarını korur.
  MHM Rentiva Pro 6.7.2'den itibaren aynı kural başka bir bayinin aracı için de geçerlidir: rezervasyon yalnızca aynı bayinin diğer araçlarına taşınabilir.
- **Lisans düşmüşken de komisyon kaydedilir.** Pro etkin olduğu sürece krediler, iadeler ve bekletmeler, lisansın süresi dolmuş ya da yenilenmekte olsa da yazılır; böylece lisans geri geldiğinde bayinin kazancı eksiksizdir. Ödemeler (ödeme talepleri, ekstreler, bakiyenin serbest kalması, bayi paneli) yine lisans ister. Bayinin aracı kalan tutarı çevrimiçi almaya devam eder. Pro devre dışıyken ödenen siparişler kaydedilmez.

Rakamlar için bkz. [Hakediş ve Ödemeler](/docs/vendor/payouts-ledger) ve [Komisyon Oranları](/docs/vendor/commission-rates).

---

## 🔗 WooCommerce Hesabım — Bayi Paneli Sekmesi {#my-account-vendor-panel-tab}

Bayi, Hesabım'da bayi paneli sayfasını açan bir **Bayi Paneli** sekmesi görür. Diğer herkes **Bayi Ol** (başvuru) sekmesini, başvuru yapmış olan ise **Bayi başvurum** sekmesini görür. Bayi panelinin eski Hesabım adresi panel sayfasına yönlenir.

---

## Bölüm Sonu Özeti
- Başvuruları, bayileri, IBAN değişikliklerini, komisyonu ve engelleri tek ekrandan, **MHM Rentiva > Bayi Yönetimi**'nden yönetirsiniz.
- Bayiler bayi panelinde çalışır: genel bakış, ilanlar, rezervasyonlar, hakediş ve ödemeler, yorumlar, güven puanı, mesajlar ve profil.
- Uyarı, askıya alma ve **İptal et ve engelle** kural ihlaline karşı araçlarınızdır; bayi uyarıları panelinde görür.
- Komisyon ödenen her siparişte yazılır, sipariş ödenmiş olmaktan çıkınca askıya alınır.
- Bir bayinin aracının belgeleri siteyi aracı platform olarak anar ve bayiyi araç sahibi olarak yazdırır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Bir bayinin aracının rezervasyon belgeleri siteyi aracı platform olarak anar ve bayinin bilgilerini araç sahibi olarak yazdırır. |
| 03.12.2026 | Pro 6.7.2 | Lisans düşmüşken de komisyon kaydedilir; İşleniyor'a geri alınan kapıda ödeme siparişi bekletilir; ödenmiş rezervasyon bayisinde kalır; bekleyen komisyon ödemeden 7 gün sonra serbest kalır. |
| 02.12.2026 | Pro 6.7.1 | Onay profil adresini verir; bayi rolü profil kaydında korunur; Durum sütunu ve sözleşme zamanı yerelleştirildi. |
| 01.12.2026 | Pro 6.7.0 | Yeniden kurulan bayi paneli (genel bakış, ilanlar, rezervasyonlar, hakediş ve ödemeler, güven puanı, mesajlar, profil), site uyarıları, İptal et ve engelle ile Engellenenler sekmesi, askıya alma ve yeniden etkinleştirme kuralları, bayi araçlarında her zaman çevrimiçi kalan tutar, askıdaki komisyon. |
| 07.05.2026 | 4.43.0 | Askıdan alma eylemi. |
| 06.05.2026 | 4.40.0 | Tek sayfalık React Bayi Yönetimi ekranı. |
| 01.04.2026 | 4.24.1 | Ücretli ilan sistemi, kalan süre gösterimi, Hesabım menü bağlantısı. |
| 29.03.2026 | 4.24.0 | Araç yaşam döngüsü sistemi. |
| 26.03.2026 | 4.23.0 | Bayi transfer konum/güzergâh yönetimi ve güzergâh bazlı fiyat. |
| 19.03.2026 | 4.21.2 | Roller, mülkiyet zorunluluğu ve başvuru ayrıntıları. |

---
id: messages
title: Mesajlaşma Sistemi
sidebar_position: 12
slug: /features-usage/messages
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Mesajlar; müşterileriniz, bayileriniz ve sizin aranızdaki yazışmalardır. Müşteri **Hesabım > Mesajlar** sayfasından, bayi bayi panelinin **Mesajlar** sekmesinden yazar; her şeyi **MHM Rentiva > Mesajlar** altında okur ve yanıtlarsınız. Menü öğesindeki sayı kaç yazışmanın okunmadığını gösterir.

:::note İletişim formundan gelen mesajlar
Ziyaretçilerin sitenizdeki [iletişim formu](./shortcodes/contact.md) üzerinden gönderdiği mesajlar ayrı bir listedir: **MHM Rentiva > İletişim iletileri**. Seçilen rezervasyon mesajda görünür, tür süzgeci formdaki türlerle aynıdır; formun spam koruması ve **Spam** süzgeci de orada bulunur. Bu sayfa, giriş yapmış müşteri ve bayilerin yazışmalarını anlatır.
:::

---

## Müşterinin sorusu kime gider {#who-gets-a-customers-question}

Müşteri kime yazacağını seçmez; bunu site belirler:

- **Bir bayinin aracı** ya da **bir bayinin profili** hakkındaki soru o bayiye gider. Yazışmayı siz de görür ve içine yazabilirsiniz.
- **Sitenin kendi aracı** hakkındaki soru ve **genel sorular** size gelir.
- Bir **rezervasyon** hakkındaki soru, kiralanan aracın bayisine; araç sitenin kendisine aitse size gider.

Bütün soruların size gelmesini isterseniz: **MHM Rentiva > Mesajlar** sayfasında **Mesaj ayarları**'nı açın, **Müşteri soruları** sekmesinde **Site yönetimine**'yi seçin. Bkz. [Mesaj Ayarları](../02-core-configuration/message-settings.md#customer-questions). Bayi pazar yeri kapalıysa bütün sorular size gelir.

Mesajlaşmayı daha önce kullanan bir site güncellenince bir bildirim, müşteri sorularının artık bayiye gittiğini bir kez söyler; **Ayarla** ayara götürür, **Kapat** bildirimi kapatır.

---

## Mesajlar ekranı

En üstte üç sayı görünür: **Yanıt bekleyen**, **Okunmamış** ve **Toplam yazışma**. Liste altında iki yolla daraltılır.

**Kutular** (bayi pazar yeri açıkken görünür) yazışmaları kiminle olduğuna göre ayırır:

| Kutu | İçindekiler |
| :--- | :--- |
| **Tümü** | Bütün yazışmalar. |
| **Kendi araçlarım** | Kendi araçlarınız ve rezervasyonlarınız hakkındaki sorular. |
| **Genel sorular** | Bir araçla ilgili olmayan sorular. |
| **Bayi yazışmaları** | Bir müşteri ile bir bayi arasındaki yazışmalar. |
| **Bildirilenler** | Bir müşterinin ya da bayinin size bildirdiği yazışmalar. |
| **24 saattir yanıtsız** | 24 saattir kimsenin yanıtlamadığı bayi yazışmaları. |

Listenin üstündeki bir satır, müşteri sorularının şu anda nereye gittiğini söyler; **Değiştir** bağlantısı ayara götürür.

**Durum sekmeleri** (**Tümü**, **Beklemede**, **Cevaplandı**, **Kapalı**) listeyi daha da daraltır; arama kutusu ile kategori ve öncelik süzgeçleri ikisinin üstünde çalışır. Sütunlar: **Konu**, **Müşteri**, kutuya göre değişen bir sütun (kime gittiği, araç, rezervasyon, kategori ya da bayi), **Durum**, **Öncelik** ve **Son hareket**. Birkaç satırı işaretleyip **Toplu işlemler** ile durumlarını birlikte değiştirebilir ya da çöpe taşıyabilirsiniz.

782 px ve daha dar ekranlarda her satır bir karta dönüşür.

---

## Bir yazışmayı okumak ve yanıtlamak

Bir yazışmayı açınca bütün ileti dizisini, müşterinin bilgilerini ve ilgili rezervasyonu görürsünüz. Altta yanıtınızı yazarsınız; **Yanıtla ve kapat** tek adımda yanıtlar ve kapatır. Yan sütunda **Durum**, **Öncelik** ve **Kategori**'yi değiştirebilirsiniz; değişiklik hemen kaydedilir. Kapalı bir yazışma **Yazışmayı yeniden aç** ile yeniden açılır.

Bir bayi yazışmasında yazdığınızı iki taraf da görür.

### Bayi yazışması hakkında

Bir müşteri ile bir bayi arasındaki yazışmada müşteriyi, bayiyi, aracı ve rezervasyonu adıyla gösteren bir **Bu konuşma hakkında** kutusu bulunur.

- **İletişim bilgileri gizlenir.** Müşterinin o bayiyle onaylanmış, süren ya da tamamlanmış bir rezervasyonu olana kadar telefon numaraları, e-posta adresleri ve bağlantılar iletilerden karşı taraf için çıkarılır. Siz her zaman aslını görürsünüz: **Gizlenenleri göster** çıkarılanı vurgular, konu da yazıldığı haliyle görünür.
- **Bildirimler.** İki taraftan biri bir yazışmayı size bildirebilir. Kutu her tarafın bildirdiğini gösterir; **Bildirimi kapat**, bildirime baktığınızı söyler. Yazışmanın kendisi olduğu gibi kalır.

### Bayiyi uyarmak

Bir bayi yazışmada kuralları çiğnerse aynı kutuda **Bayiyi uyar**'ı seçin. Açılan pencere bir **Neden** (müşteriyi site dışına yönlendirme, iletişim bilgisi paylaşma, kaba ya da saygısız dil, yanıltıcı bilgi veya diğer) ve en çok 500 karakterlik bir **Bayiye not** ister; bayinin şimdiden kaç uyarısı olduğunu ve kaçıncı uyarıda askıya almanın önerildiğini söyler. Aynı adımda müşterinin bildirimini de kapatabilirsiniz. Uyarıyı yalnızca bayi görür: bayi panelinde ve e-postayla; müşteri görmez. Etkin olmayan bir bayi için düğme devre dışıdır.

Uyarılar, güven puanı ve bayiyi askıya alma için bkz. [Bayi Yönetimi](../05-vendor/vendor-management.md).

---

## 24 saatlik hatırlatma

Bir müşterinin bayiye yazdığı mesaj 24 saattir yanıtsız kalırsa site, o yazışma için bayiye (hâlâ yazılabiliyorsa) ve size birer e-posta gönderir. Bekleme, sizinki de dahil herhangi bir yanıtla ya da yazışma kapanınca biter. Aynı yazışmalar **24 saattir yanıtsız** kutusunu doldurur.

---

## Bir rezervasyonla ilgili yazışmalar ve ayarladığınız saklama süresi {#retention}

MHM Rentiva Pro 6.8.0'dan beri (MHM Rentiva 6.6.0 veya daha yenisini gerektirir). Rezervasyon belgeleri için bir saklama süresi belirlediyseniz (bkz. [Rezervasyon Yönetimi (Ayarlar)](../02-core-configuration/booking-settings.md) ve [Kiralama Belgeleri](./rental-documents.md)), o süre boyunca tutulan bir rezervasyon yazışmalarını da tutar. Bir yazışmanın ilk mesajı ya da herhangi bir yanıtı o rezervasyonla ilgiliyse yazışma rezervasyona bağlı sayılır.

- **Kişisel veri silme.** Yazışma silinmez. Silme sonucu "N mesaj dizisi, bağlı rezervasyonun saklama süresi bitene kadar tutulur." der. Bu bir başarısızlık değildir; çeyrek saat sonra yeniden çalıştıracak bir şey yoktur. Süre bittiğinde ya da bir yönetici rezervasyondaki kilidi kaldırdığında yeni bir silme isteği yazışmayı siler.
- **Rezervasyon denetlenemiyorsa** (örneğin rezervasyon o anda okunamadıysa) yazışma yine silinmez ve sonuç "rezervasyonu denetlenemedi" nedenini söyler. Silmeyi daha sonra yeniden çalıştırın.
- **WordPress'in otomatik çöp boşaltması.** Çöpteki bir yazışma (ya da yanıtlarından biri), rezervasyonu tutulduğu sürece 30 gün sonra silinmek yerine orada kalır. Süre bittiğinde ya da kilit kaldırıldığında silinir.
- **Kalıcı olarak sil.** Bir yazışmayı elle **Kalıcı olarak sil** ile silmek bilinçli bir işlemdir ve engellenmez.
- **Daha eski bir MHM Rentiva ile** (6.6.0'dan önce) saklama kilidi yoktur; yazışmalar eskisi gibi silinir.

---

## Müşteri ve bayi neler görür

- **Müşteriler:** **Hesabım > Mesajlar** sayfası yazışma listesini ve açık yazışmayı yan yana gösterir (telefonda birer birer), bir **Yeni mesaj** düğmesi ve **Tümü**, **Bayiler** ve **Site yönetimi** süzgeçleri vardır. Bir yazışmanın içinde müşteri yanıt yazabilir, **Yöneticiye bildir** ile bildirebilir ve konuşmayı kapatabilir. Bkz. [Hesap mesajları](./shortcodes/messages.md).
- **Bayiler:** bayi panelinde **Yanıt bekliyor**, **Tümü** ve **Site yönetimi** süzgeçli bir **Mesajlar** sekmesi ve **Site yönetimine yaz** düğmesi bulunur. En az üç yanıttan sonra bayinin genelde ne kadar sürede yanıtladığı da gösterilir.
- **Bu araç hakkında soru sor:** araç sayfasında rezervasyon kutusunun altındaki bir satır kimin yanıtladığını söyler (bayinin adı, puanı ve genelde yanıtlama süresi ya da "Sorunuz mu var? Site yönetimi yanıtlar.") ve **Bu araç hakkında soru sor** soru formunu Hesabım'da açar. Giriş yapmamış ziyaretçiden önce giriş istenir, giriş sonrası forma dönülür. Müşterinin o araç hakkında açık bir yazışması varsa yeni form yerine o açılır.

### Sınırlar

| Kural | Değer |
| :--- | :--- |
| Müşteri başına yeni yazışma | saatte 5 |
| Müşteri başına mesaj (yanıtlar dahil) | saatte 30 |
| Bir mesajın uzunluğu | 2.000 karakter |
| Bir bildirimin uzunluğu | 500 karakter |

Aynı araç ya da rezervasyon hakkındaki ikinci soru açık yazışmaya eklenir. Bayinin yanıtları sınıra sayılmaz.

---

## E-postalar

- Bir yazışmadaki yeni mesaj karşı tarafa, yani bayiye ya da müşteriye e-postayla bildirilir. O taraf yazışmayı okuyana ya da bir gün geçene kadar tek e-posta gider. E-postada metin vardır ama adres yoktur; yanıt, e-postayı yanıtlayarak değil sitede yazılır.
- Bir bildirim her seferinde size gelir.
- 24 saatlik hatırlatma bayiye ve size gider.

Bu e-postaların metnini **MHM Rentiva > Ayarlar > Bildirim şablonları** altında düzenleyebilirsiniz; bkz. [Bildirim Şablonları](../02-core-configuration/notification-templates.md).

---

### Bölüm Özeti
- Müşteri ve bayiler Hesabım ile bayi panelinden yazar; her şeyi **MHM Rentiva > Mesajlar** altında okursunuz.
- Müşteri sorularının nereye gideceğini **Mesaj ayarları > Müşteri soruları** ile seçin.
- İletişim bilgileri rezervasyon onaylanana kadar gizli kalır; bayiyi yazışmanın içinden uyarabilirsiniz.
- Bir müşteri saatte 5 yeni yazışma açabilir ve 30 mesaj gönderebilir.
- Ayarladığınız saklama süresi boyunca tutulan bir rezervasyonla ilgili yazışma, kişisel veri silmede ve çöpte de rezervasyonla birlikte tutulur (Pro 6.8.0).

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 13.12.2026 | Pro 6.8.0 | Ayarladığınız saklama süresi boyunca tutulan bir rezervasyonla ilgili yazışmalar, kişisel veri silmede ve otomatik çöp boşaltmada tutulur. |
| 01.12.2026 | Pro 6.7.0 | Müşteri ve bayi mesaj ekranları, altı yönetici kutusu, soru yönlendirme, bildirimler, uyarılar, sınırlar ve 24 saatlik hatırlatma. |
| 11.05.2026 | 4.48.0 | Mesaj tablosu için mobil yığılmış düzen (≤782px). |
| 11.05.2026 | 4.40.0 | Mesajlar ekranının tam React SPA geçişi. |
| 19.03.2026 | 4.21.2 | Mesaj dökümanı, yanıt akışı ve rezervasyon ilişkilendirme özellikleriyle gerçek arayüze göre güncellendi. |
| 26.02.2026 | 4.21.0 | İlk sürüm oluşturuldu. |

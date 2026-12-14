---
id: privacy-personal-data
title: Gizlilik ve Kişisel Veriler
sidebar_label: Gizlilik ve Kişisel Veriler
sidebar_position: 17
slug: /features-usage/privacy-personal-data
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva, WordPress'in kendi kişisel veri araçlarına bağlanır. Bir müşteri hakkında neler tuttuğunuzu sorduğunda ya da verilerinin silinmesini istediğinde talebi **Araçlar > Kişisel Verileri Dışa Aktar** ve **Araçlar > Kişisel Verileri Sil** ekranlarından yürütürsünüz; MHM Rentiva verilerini ikisine de ekler. Ayrıca gizlilik politikası rehberinize hazır bir bölüm ekler.

> **(Pro)** ile işaretli kısımlar **MHM Rentiva Pro** gerektirir. Lisans bittikten sonra da çalışmaya devam ederler; çünkü veriler ve müşterinin bu veriler üzerindeki hakları sürer.

---

## Kişisel Verileri Dışa Aktar

Müşterinin e-posta adresini girin; dışa aktarma şunları toplar (WordPress hesabını WordPress'in kendi araçları, fatura alanlarını WooCommerce dışa aktarır). Mesaj yazışmaları **Araçlar > Dışa aktar** ile alınan içerik dosyasında yer almaz; yalnız burada dışa aktarılır:

| Grup | Neler dahil |
| :--- | :--- |
| **MHM Rentiva rezervasyonları** | Kişinin tüm rezervasyonları, misafir rezervasyonları dahil (e-posta adresiyle eşleşir): numara, durum, araç, alış ve dönüş tarihleri, ad, e-posta, telefon, notlar, toplam, ödeme durumu, iptal ve iade bilgileri, dekont bağlantısı ve notu, **Kiralama sözleşmesi kabul edildi** satırı (tarih ve metin sürümü) ve rezervasyon geçmişi notları (personel notları dahil). İptali kimin yaptığı ve dahili işlem günlüğü dışarıda kalır. |
| **MHM Rentiva iletişim mesajları** | Tarih, tür, ad, e-posta, telefon, şirket, mesaj, onay, IP adresi, tarayıcı ve ek dosya adı. |
| **MHM Rentiva rezervasyon belgeleri** | Kişinin rezervasyonlarındaki her belge ayrı bir satır olarak, örneğin "Rezervasyon belgesi: Araç teslim tutanağı (sürüm 1)": ne zaman mühürlendiği, parmak izi (sha256) ve içeriği; ayrıca belgenin verildiği her yol için bir teslim satırı (e-postayla gönderildi, basılı olarak elden verildi, gönderilemedi ya da test modunda gönderildi; test adresi yazılmaz). Rezervasyonun kilidi kaldırıldıysa kaldırmanın tarihi ve gerekçesi de eklenir. "Saklama süresi sonu" yalnızca rezervasyon tutulurken görünür; kilidi kaldırılmış bir rezervasyonda böyle bir tarih yoktur. Belgeyi düzenleyen ya da elden veren personel ve ek sürücüler dışa aktarılmaz. |
| **MHM Rentiva e-posta günlüğü** | Gönderilen e-postaların tarihi ve konusu. |
| **MHM Rentiva hesap bilgileri** | Telefon, adres, favori araçlar, karşılaştırılacak araçlar, son giriş ve etkinlik ile bildirim tercihleri (hoş geldin e-postası, rezervasyon bildirimleri, pazarlama e-postaları). |
| **MHM Rentiva Pro mesajları (Pro)** | Kişinin mesaj yazışmaları: konu, rezervasyon numarası ve her mesaj (kimin yazdığıyla: kişi, bayi ya da site) ile varsa kişinin site yönetimine bildirimi. Yazışma hesabın e-posta adresiyle, ayrıca silinmiş bir hesabın son adresiyle de bulunur. |
| **MHM Rentiva Pro müşterilere yazılan iletiler (Pro)** | Bir bayinin müşterilere yazdıkları (tarihleriyle) ve bayinin kendi bildirimleri. |
| **MHM Rentiva Pro bayi verileri (Pro)** | Bayi profili, tüm başvurular, tüm ödemeler (reddedilenler dahil, durumuyla) ve raporlar; sayfa sayfa. Banka hesabı (IBAN) yalnızca **son 4 hanesiyle** görünür. |
| **MHM Rentiva Pro bayi uyarıları ve engeli (Pro)** | Sitenin bir bayiye verdiği uyarılar (neden, not, tarih, geldiği yazışma, bayinin ne zaman okuduğu ve ne zaman geri alındığı) ve bayilik iptal edilip engellendiyse engel kaydı (tarih, gerekçe). Engel kaldırıldıktan sonra kayıt adresle bulunur ve düz adresi göstermez. |
| **MHM Rentiva Pro onay kayıtları (Pro)** | Gizlilik onayının ne zaman verildiği ya da geri çekildiği. |

---

## Kişisel Verileri Sil

Silme şu kurallara göre çalışır:

- **Rezervasyonlar:** tamamlanmış, iptal edilmiş, iade edilmiş ve gelmedi rezervasyonlar **anonimleştirilir**: ad, iletişim bilgileri ve notlar kaldırılır; tarih, araç ve tutar muhasebeniz için kalır, bağlı WooCommerce sipariş satırındaki kopya da anonimleştirilir. Rezervasyonun belgeleri ve teslim kayıtları onunla birlikte kaldırılır. Bekleyen, onaylı ve devam eden rezervasyonlar **tutulur** ve sonuçta listelenir; çünkü süren bir kiralamada kişiye ulaşılabilmesi gerekir. Bunlar bittikten sonra silmeyi yeniden çalıştırın.
- **Saklama kilidi altındaki rezervasyonlar:** ayarladığınız saklama süresi boyunca bütün olarak tutulan bir rezervasyon (bkz. [Kiralama Belgeleri](./rental-documents.md)) anonimleştirilmez. Sonuç "#N numaralı rezervasyon, belirlediğiniz saklama süresi bitene kadar (tarih) bütün olarak saklanır. Anonimleştirilmesi için bu tarihten sonra yeniden talepte bulunun." der ve talep kapatılır. Bu tarihten sonra ya da bir yönetici kilidi kaldırdıktan sonra yeni bir talep onu anonimleştirir. Belgeler mühürlü kayıtlardır; bu yüzden silme hiçbir belgeyi düzenlemez, yalnızca anonimleştirilen rezervasyonla birlikte kaldırır. Bir rezervasyon tam anonimleştirilemezse sonuç bunu söyler; 15 dakika sonra yeniden çalıştırın.
- **İletişim mesajları, e-posta günlüğü ve uygulama günlüğü:** silinir. Tutulan bir rezervasyonun e-posta günlüğü kayıtları da **tutulur** ve sonuç "N e-posta günlüğü kaydı, bağlı rezervasyonun saklama süresi bitene kadar tutulur." der. Bu, belge e-postalarını ve olağan onay ile durum e-postalarını kapsar.
- **Zamanlanmış işlem:** talep geldiğinde rezervasyon üzerinde çalışılıyorsa (örneğin bir belge gönderiliyorsa) rezervasyon yaklaşık iki dakika bekler ve silme yeniden çalışır; sonuç yeniden denemenizi söyler.
- **Hesap bilgileri:** MHM Rentiva'nın hesap bilgileri silinir. WordPress kullanıcı hesabı **silinmez**; gerekirse **Kullanıcılar**'dan silin. Müşteri bir e-posta bildirimini **kapatmışsa** bu tercih korunur; böylece silinen hesap yeniden e-posta almaya başlamaz.
- **Bağlı WooCommerce siparişleri** fatura bilgilerini WooCommerce gizlilik ayarınıza göre korur.
- **Mesajlar (Pro):** kişinin yazışmaları, sizin yanıtlarınız dahil tümüyle silinir. Açık bildirimi olan bir yazışma, siz bildirimi kapatana kadar kalır; sonuç bunu söyler. İlk mesajı ya da herhangi bir yanıtı, ayarladığınız saklama süresi boyunca tutulan bir rezervasyona ait olan yazışma **silinmez**: sonuç "N mesaj dizisi, bağlı rezervasyonun saklama süresi bitene kadar tutulur." der (bu bir başarısızlık değildir). Süre bitince ya da kilit kaldırılınca yeni bir talep onu siler. Rezervasyon denetlenemiyorsa dizi yine silinmez ve sonuç "rezervasyonu denetlenemedi" der.
- **Otomatik çöp boşaltma (Pro):** çöpteki, tutulan bir rezervasyona ait mesaj yazışması WordPress'in otomatik çöp boşaltmasıyla (30 gün) silinmez; kilit bitene kadar çöpte kalır. Elle **Kalıcı olarak sil** ile silmek bilinçli bir işlemdir ve engellenmez.
- **Otomatik hesap temizliği (Pro):** etkin olmayan müşteri hesaplarının temizliği, rezervasyonu ayarladığınız saklama süresi içinde olan (çöptekiler dahil) ya da rezervasyonları okunamayan müşteriyi tutar. Anonimleştirme açık olsa bile o hesabı ne siler ne anonimleştirir.
- **Müşterilere yazılan iletiler (Pro):** bir bayinin yazışmaları müşterilerde kalır; kapatılır, bayinin adı ve iletişim bilgileri çıkarılır.
- **Bayi verileri (Pro):** başvurular, ödemeler, defter ve raporlar yasal saklama için **tutulur**; sonuç bunu belirtir.
- **Bayi uyarıları ve engeli (Pro):** uyarılar silinir ve bayinin güven puanı yeniden hesaplanır. Engel kaydı, engellenmiş bir adresin yeniden başvuru yapamaması için kötüye kullanımı önlemek amacıyla **tutulur**; sonuç bunu belirtir. Uyarılar o anda silinemezse sonuç silmeyi yeniden çalıştırmanızı ister.
- **Onay kayıtları (Pro):** silinir. Sonuç ayrıca rapor önbelleklerindeki kopyaların 24 saat içinde yenilendiğini hatırlatır.

- **Hesabı anonimleştirmek ne yapar (Pro 6.8.1):** otomatik hesap temizliği kullanıcı adını `anonymous_<kimlik>`, e-postayı `anonymous_<kimlik>@anonymized.invalid` ve görünen adı "Anonymous User" ile değiştirir. Profili (ad, soyad, takma ad, açıklama, web sitesi), MHM Rentiva telefon ve adresini, WooCommerce fatura ve teslimat alanlarını ve kayıtlı ödeme kartlarını, uygulama parolalarını, oturumları ve kalıcı sepeti siler, parolayı değiştirir. Eski adrese "e-postanız değişti" postası gitmez. "Bana e-posta gönderme" tercihi korunur. Multisite'ta yalnızca bu siteye üye olan ve süper yönetici olmayan hesap anonimleştirilir.
- **Bir adım tutmazsa:** WordPress güncellemeyi reddederse ya da bir adım tamamlanmazsa hesap "anonimleştirildi" olarak işaretlenmez, hata günlüğüne "User anonymization failed" yazılır ve sonraki temizlik yeniden dener.
- **Bayiler:** askıya alınmış ya da engellenmiş bayi hesabı (rolü müşteriye dönmüş olsa bile) temizlikte ne silinir ne anonimleştirilir; bayi kaydı yasal saklamadadır.
- **Günlükte tutulan hesaplar:** yasal saklama nedeniyle tutulan hesap varsayılan günlük düzeyinde görünür ("User retained…", kullanıcı başına günde bir).

---

## Politika rehberi metni

**Ayarlar > Gizlilik** altındaki politika rehberine MHM Rentiva iki öneri ekler; kendi gizlilik politikanıza kopyalarsınız. Sitenize uyanları tutun ve saklama sürelerini kendinize göre düzenleyin:

- **MHM Rentiva:** **Rezervasyonlar**, **İletişim formu**, **E-postalar ve günlükler** ve **Hesabınız** bölümleri; ayrıca MHM Rentiva'nın veritabanı araçlarıyla alınan yedeklerin bu verileri içerdiği ve silme talebiyle değişmediği, eski yedekleri kendinizin silmesi gerektiği hatırlatması.
- **Saklama paragrafı:** **Rezervasyon belgelerini sakla (yıl)** 0'dan büyükken **Rezervasyonlar** bölümüne bir paragraf eklenir: gerçekleşen bir rezervasyon saklama süresi bitene kadar bütün olarak tutulur ve bu tarihten önce yapılan silme talebi, rezervasyon saklanıyor olarak işaretlenerek kapatılır; süre bittikten sonra yeniden talepte bulunulur.
- **MHM Rentiva Pro (Pro):** **Mesajlar** (bayinin müşterinin adını ve soyadının baş harfini görmesi ile iletişim bilgilerinin rezervasyon onaylanana kadar gizlenmesi dahil), **Bayiler** (uyarılar ve engel kaydı dahil) ve **Onay** bölümleri; ayrıca rapor önbelleklerinin müşteri adı ve e-posta kopyalarını en fazla 24 saat tuttuğu, `uploads/mhm-rentiva-exports/` içine kaydedilen rapor CSV dosyalarının otomatik silinmediği (artık gerekmediğinde silin) ve hangi personelin banka ya da belge bilgisine baktığını kaydeden yönetici denetim günlüğünün tutulduğu hatırlatması.

---

## Hesabım gizlilik denetimleri (Pro)

Müşteriler bunları **Hesabım**'da görür:

- **Onay kartı:** müşteri henüz onay vermemişken Hesabım panosunun üstünde, sayfanın içinde **Kabul et** ve **Reddet** düğmeli bir kart çıkar. Artık diğer sayfaların üstünde açılan bir kutu değildir. Kartın metni KVKK'yı anar: "Kişisel verilerinizi 6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) kapsamında işlemek için onayınıza ihtiyacımız var."
- **Gizlilik denetimleri** bölümü: **Veri Dışa Aktarma Talebi**, **Veri Silme Talebi** ve yalnız müşteri onay verdikten sonra **Onayı geri çek**.

**Veri Dışa Aktarma Talebi** ve **Veri Silme Talebi**, müşterinin e-postayla onayladığı standart bir WordPress talebi açar (yeni onay e-postası 10 dakikada bir gönderilebilir). Onaylandıktan sonra talebi yukarıdaki **Araçlar** ekranlarından işlersiniz. Kartta verilen onay, rezervasyon formunun onay denetiminin okuduğu yanıtla aynıdır.

:::info 6.4.0'da değişti
Kişisel veri dışa aktarma ve silme, politika rehberi metni ve Hesabım talepleri 6.4.0 ile geldi. **Onayı geri çek** artık yalnız müşteri onay verdikten sonra görünür; onay kartı sayfanın üstünde bir kutu olarak açılmak yerine Hesabım panosunun üstünde durur.
:::

---

### Önerilen politika paragrafı

Bunu sitenize ve saklama sürenize göre düzenleyin:

> Bir saklama süresi belirlenmişse, gerçekleşen bir rezervasyon (size belgesi verilmiş ya da ödenip onaylanmış olan) bu süre bitene kadar bütün olarak saklanır. Bu tarihten önce yapılan silme talebi, rezervasyon saklanıyor olarak işaretlenerek kapatılır; anonimleştirilmesi için süre bittikten sonra yeniden talepte bulunun.

---

## E-posta günlüğü temizliği ve tutulan rezervasyonlar

E-posta ayarlarındaki **Günlük saklama süresi (gün)** ile e-posta günlüğü, belirlediğiniz gün sayısından sonra eski kayıtları siler. Bu günlük temizlik, ayarladığınız saklama süresi boyunca tutulan bir rezervasyonun kayıtlarını atlar; 30 günde bir yeniden bakar ve kilit bitince siler. Bkz. [E-posta Yapılandırması](../02-core-configuration/email-configuration.md).

:::info 6.6.0'dan beri
Rezervasyon belgelerinin dışa aktarımı, silmede saklama kilidi ve tutulan e-posta günlüğü kayıtları 6.6.0 ile geldi; tutulan mesaj yazışmaları ve hesap temizliği MHM Rentiva Pro 6.8.0 ile geldi.
:::

### Bölüm Özeti
- **Araçlar > Kişisel Verileri Dışa Aktar / Sil** kullanın; MHM Rentiva rezervasyonları, rezervasyon belgelerini, iletişim mesajlarını, e-posta günlüğünü, hesap bilgilerini ve uygulama günlüğünü (yalnız silme) ekler. Pro; mesajları, bayi verilerini, bayi uyarıları ve engel kayıtlarını ve onay kayıtlarını ekler.
- Kapanmış rezervasyonlar anonimleştirilir, süren rezervasyonlar tutulur; ayarladığınız saklama süresi içindeki rezervasyonlar da öyle (e-posta günlüğü kayıtlarıyla ve Pro ile mesaj yazışmalarıyla birlikte).
- Politika rehberi bölümlerini gizlilik politikanıza kopyalayın.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Otomatik hesap temizliğindeki anonimleştirme kullanıcı adını, e-postayı ve görünen adı değiştirir; profil, MHM Rentiva, WooCommerce ve kayıtlı kart verilerini siler; tutmayan adım tamamlandı sayılmaz ve yeniden denenir; askıya alınmış ya da engellenmiş bayiler artık silinmez ya da anonimleştirilmez; tutulan hesaplar günlüğe yazılır. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Dışa aktarmada rezervasyon belgeleri; silme, e-posta günlüğü temizliği, mesaj yazışmaları ve hesap temizliği ayarladığınız saklama süresine uyar. |
| 01.12.2026 | Pro 6.7.0 | Yazışmalar **Araçlar > Dışa aktar** dosyasında yok ve silinmiş hesabın son adresiyle bulunur; bayi uyarıları, engel kaydı ve müşterilere yazılan iletiler için dışa aktarıcı ve silici. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Sayfa oluşturuldu: kişisel veri dışa aktarma ve silme, politika rehberi metni, Hesabım gizlilik denetimleri. |

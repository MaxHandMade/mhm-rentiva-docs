---
id: export
title: Dışa Aktarım
sidebar_position: 13
slug: /features-usage/export
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Dışa Aktar ekranı, kiralama verilerinizi analiz, muhasebe veya yedekleme için bir dosyaya yazar. **MHM Rentiva > Dışa Aktar** menüsünden ya da rezervasyon listesinin sağ üstündeki **Dışa Aktar** düğmesinden açılır.

:::info Kimler dışa aktarabilir
Ekranı yalnızca **seçenekleri yönetme** iznine sahip kullanıcılar (yöneticiler) açabilir, dosya indirebilir ve REST yollarını kullanabilir. Yalnızca WordPress "dışa aktar" izni olan bir rol 403 hatasıyla reddedilir.
:::

---

## Neyi dışa aktaracağınızı seçin

Her biri tuttuğu kayıt sayısını gösteren üç sekme vardır:

1. **Rezervasyonlar:** müşteri, araç ve ödeme bilgileriyle rezervasyon kayıtları.
2. **Araçlar:** araç envanteri, özellikleri ve fiyatları.
3. **Uygulama kayıtları:** uygulama günlüğü kayıtları.

Seçtiğiniz sekme sayfa adresinde tutulur.

![Dışa aktar ekranı](/img/docs/screens/export-screen.webp)

*Dışa aktar: sekmeler, süzgeçler, önizleme, dosya kutusu ve dışa aktarma geçmişi*

---

## Süzgeçler

**Hangi rezervasyonlar / Hangi araçlar / Hangi kayıtlar** kutusu dosyayı daraltır. Boş bırakılan süzgeç tüm kayıtları alır.

| Sekme | Süzgeçler |
| :--- | :--- |
| **Rezervasyonlar** | **Oluşturulma dönemi** (Her zaman, Bugün, Dün, Son 7 gün, Son 30 gün, Bu ay, Geçen ay, Bu yıl, Geçen yıl ya da başlangıç ve bitiş tarihli Özel aralık), **Rezervasyon durumu**, **Ödeme durumu**, **Ödeme yöntemi** |
| **Araçlar** | **Kategori**, **Yayın durumu** (Yayımlandı ya da Tüm durumlar), **Sahibi** (Tüm sahipler, Bu site ya da Bayiler) |
| **Uygulama kayıtları** | **Oluşturulma dönemi** |

Tarih süzgeci, kaydın oluşturulduğu güne ve sitenizin saat dilimine göre çalışır. Başlangıç tarihi bitişten sonraysa hiçbir şey gönderilmeden reddedilir. Telefonda süzgeç kutusu katlanabilir.

## Önizleme

**Önizle**, kaç kaydın eşleştiğini ve beş satırlık bir örneği gösterir (rezervasyon örneğinde iletişim bilgisi yoktur). Herhangi bir süzgeci değiştirmek önizlemeyi temizler; eski bir sayı yeni süzgeçlerin yanında kalmaz.

Hiçbir kayıt eşleşmezse ekran bunu söyler (rezervasyonlarda ilk onaylı rezervasyonun ne zaman yapıldığını da bildirir) ve indirme düğmesi **İndirilecek kayıt yok** yazar. Boş dosya hiçbir zaman indirilmez; yine de boş bir seçim gönderirseniz bir bildirimle ekrana dönersiniz.

## Dosya kutusu

- **Biçim:** **CSV** (Excel, Numbers ve Google E-Tablolar'da açılır) ya da **JSON** (verileri başka bir sisteme taşımak için).
- **Dosyaya girecek sütunlar:** dosyada olacak sütunların listesi.
- **İndir:** önizleme aldıktan sonra düğme, dosyadaki kayıt sayısını gösterir.

### CSV dosyaları

- Bayt sırası işaretli UTF-8; Excel aksanlı harfleri doğru okur.
- **Başlıklar sitenin dilindedir.** Tarih ve saatler **sitenizin saatindedir** ve `2026-11-30 14:30` gibi yazılır. Tutarlar iki ondalıklıdır; kimlikler ve tutarlar sayı olarak kalır.
- Rezervasyon dosyalarında şu sütunlar bulunur: ID, Oluşturuldu, Durumu, Ödeme durumu, Ödeme yolu, Araç, Teslim alma, İade, Alış yeri, İade yeri, Araç konumu (bugün), Toplam, Ödenen tutar, Para birimi, Müşteri adı, Müşteri e-postası ve Müşteri telefonu. Teslim alma ve iade **yerleri** yalnızca transfer rezervasyonlarında dolar. **Araç konumu (bugün)**, aracın rezervasyon anındaki değil bugünkü kiralama konumudur; transferlerde boştur.
- **Formül kaçışı:** bir e-tablonun formül olarak çalıştırabileceği hücrenin (başında `=`, `+`, `-` ya da `@` olan, öncesinde görünmez karakter olsa da olmasa da) önüne `'` konur; böylece düz metin olarak açılır. Aynı denetim hücre içindeki `;`, `,`, sekme, `|` ya da satır sonundan sonra da yapılır, çünkü bazı dillerdeki (Türkçe ve Almanca gibi) e-tablolar CSV dosyasını `;` yerinden böler. Bu, Pro'nun yazdığı her CSV ve XLS dosyası için geçerlidir: dışa aktarmalar, rapor dosyaları ve ödeme CSV'si.

### JSON dosyaları

- Alan adları İngilizcedir ve değişmez. Tarihler sitenizin saat farkıyla ISO 8601 biçimindedir; sayılar sayıdır.
- JSON dışa aktarma 50 satırda kesilmez ve kayıt sayısı önizlemeyle aynıdır.

:::caution Kullanımdan kalkan JSON anahtarları, 7.0'da kaldırılacak
Rezervasyon ve kayıt JSON dosyalarında eski `date` anahtarı (rezervasyonlarda ayrıca eski `contact` bloğu), yeni `created` ile `customer_name`, `customer_email`, `customer_phone` anahtarlarının yanında durmaya devam ediyor. Eski anahtarlar 7.0'da kaldırılacak; yenilerini okuyun.
:::

---

## Geçmiş

İndirdiğiniz her dosya **Geçmiş** tablosuna eklenir: tarihi, kayıt türü, biçimi, satır sayısı ve kullanıcı. Tablo **son 50** dışa aktarmayı tutar. **Sil** yalnızca geçmişteki girdiyi kaldırır; dosyanın kendisi silinmez.

---

## Geliştiriciler için

`/wp-json/mhm-rentiva/v1/admin/export/` altındaki yollar (hepsi `manage_options` gerektirir):

- `GET history` geçmişi döndürür.
- `DELETE {id}` bir geçmiş girdisini kaldırır.
- `POST preview` seçilen tür ve süzgeçler için kayıt sayısını ve beş satırlık örneği döndürür.

Dosyanın kendisi, bir nonce ile `admin-post.php`'ye (eylem `mhmrentiva_export`) yapılan düz bir form POST'udur.

---

### Bölüm özeti
- Rezervasyonları, Araçları ya da Uygulama kayıtlarını süzgeç ve önizlemeyle CSV veya JSON olarak dışa aktarın.
- Yalnızca yöneticiler (seçenekleri yönetme izni) dışa aktarabilir; her e-tablo dosyası formülleri kaçırır.
- Boş seçim hiçbir şey indirmez; geçmiş son 50 dışa aktarmayı tutar.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Dışa aktarma yeniden yapıldı: Rezervasyonlar, Araçlar ve Uygulama kayıtları sekmeleri, süzgeçler, önizleme, dosya kutusu, son 50 dışa aktarmanın geçmişi. Seçenekleri yönetme izni gerekir. CSV tarihleri site saatinde, yeni rezervasyon sütunları, sitenin dilinde başlıklar, JSON düzeltmeleri, her CSV ve XLS dosyasında formül kaçışı. Rezervasyon listesinde Dışa Aktar düğmesi. |
| 12.05.2026 | 4.52.0 | Tam React SPA geçişi. Canlı kayıt önizlemesi, girdi başına silme özellikli REST destekli dışa aktarma geçmişi, korunan admin-post.php CSV indirme. ~780 satır eski PHP render kaldırıldı. |
| 26.03.2026 | 4.23.0 | 4 kritik dışa aktarım hatası düzeltildi (post_type, kayıt sayısı, geçmiş silme, PHP 8 tip hatası). |
| 19.03.2026 | 4.21.2 | Dışa aktarma modülleri, filtreleme seçenekleri ve ihracat geçmişi gerçek arayüze göre açıklandı. |
| 26.02.2026 | 4.21.0 | İlk sürüm oluşturuldu. |
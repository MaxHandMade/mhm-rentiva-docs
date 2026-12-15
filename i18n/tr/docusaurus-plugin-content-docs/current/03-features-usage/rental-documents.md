---
id: rental-documents
title: Kiralama Belgeleri
sidebar_label: Kiralama Belgeleri
sidebar_position: 6.5
slug: /features-usage/rental-documents
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info 6.6.0'dan beri
Kiralama belgeleri 6.6.0 ile geldi. Buradaki her şey varsayılan olarak kapalı ya da boştur; siz açana kadar güncelleme hiçbir şeyi değiştirmez.
:::

:::caution Sorumluluk reddi
MHM Rentiva bir yazılımdır. Belge kaydeder ve düzenler, ancak yasal yükümlülükleriniz size aittir. Kullandığınız sözleşme metnini ve bildirimleri avukatınızla gözden geçirin.
:::

MHM Rentiva, müşteriye söylenenin ve müşterinin kabul ettiğinin, ayrıca aracın hangi durumda teslim edilip iade edildiğinin mühürlü bir kaydını tutabilir. Bu kayıtlarla rezervasyon ekranında, iki kutudan çalışırsınız: **Belgeler** ve **Teslim ve iade**.

Önce işletme bilgilerinizi ve saklama süresini kurun: bkz. [Rezervasyon Yönetimi (Ayarlar)](../02-core-configuration/booking-settings.md), **İşletme bilgileri ve rezervasyon kayıtları** bölümü. Belgeler işletmenizi bu bilgilerle anar. Türkiye'deki 2027 kiralama yönetmeliği için bkz. [Motorlu Kara Taşıtı Kiralama Yönetmeliği (2027) ve MHM Rentiva](../02-core-configuration/tr-kiralama-yonetmeligi-2027.md).

## Neler saklanır

Bir belge yapıldığı anda **mühürlenir**: içeriği sabitlenir ve bir parmak izi alır; bu yüzden sonradan değiştirilemez. Düzeltme hiçbir zaman bir belgenin üzerine yazmaz; yeni bir sürüm açar ve önceki sürüm kayıtta kalır.

| Belge | Ne zaman yapılır |
| :--- | :--- |
| **Ön ödeme bildirimi** | Bildirim ödeme sayfasında her gösterildiğinde (ön ödeme bildirimi açıkken). Kayıt metin sürümünü, tutarı, kipi, müşterinin kutuyu işaretleyip işaretlemediğini ve sayfanın bildirimi gerçekten gösterip göstermediğini tutar. |
| **Kiralama sözleşmesi** | Müşteri sözleşme metnini ödeme sayfasında kabul ettiğinde (**Kiralama sözleşmesi zorunlu olsun** açıkken). Müşterinin kabul ettiği metin; işletme, kiracı, araç, tarihler, teslim alma ve iade yerleri, ek hizmetler, toplamlar ve iptal koşullarıyla birlikte mühürlenir. |
| **Araç teslim tutanağı** | **Teslim ve iade** kutusundan düzenlediğinizde. |
| **Araç iade tutanağı** | **Teslim ve iade** kutusundan düzenlediğinizde. |

:::note Kaydedilmemiş rezervasyonlar
Henüz kaydedilmemiş bir rezervasyonun belgesi yoktur. **Belgeler** kutusu "Önce rezervasyonu kaydedin: belgeler kaydedilmiş bir rezervasyon için düzenlenir." der. Rezervasyonu kaydedin, sonra belgeleri düzenleyin.
:::

## Belgeler kutusu

![Rezervasyondaki Belgeler kutusu: ön ödeme bildirimi, kiralama sözleşmesi, araç teslim tutanağı ve Saklama satırı](/img/docs/screens/booking-documents-box.webp)

**Belgeler** kutusu rezervasyon ekranının yan sütunundadır. Şunları gösterir:

- **Ön ödeme bildirimi:** her gösterim, metin sürümü ve bildirimin ödeme sayfasında gösterilip gösterilmediği ("Ödeme sayfasında gösterildi") ya da sayfada gösterildiği doğrulanmadan onaylanıp onaylanmadığı ("Onaylandı; sayfada gösterildiği doğrulanamadı"). Temanız ödeme sayfasındaki bildirim kancasını kaldırırsa sayfa doğrulanamaz.
- **Kiralama sözleşmesi:** sürüm, müşterinin ne zaman kabul ettiği, çevrim içi mi ("Çevrim içi kabul") yoksa kâğıt üzerinde mi imzalandığı, teslim durumu, parmak izi ve **Saklama** satırı.
- **Teslim ve iade tutanakları;** sürümleri ve teslim durumlarıyla.

### Sözleşmeyi mühürlemek

Kabul edilen sözleşme metni rezervasyon yapılırken otomatik olarak mühürlenir. Mühürleme başarısız olursa ödeme yine tamamlanır ve kutuda bir **Mühürle** düğmesi görünür; müşterinin kabul ettiği metni mühürlemek için ona basın. Kabul kaydı olmayan bir rezervasyonda (sözleşme kapalıydı ya da rezervasyonu personel girdi) verilecek nüsha yoktur ve kutu nedenini söyler.

### Nüshayı kiracıya vermek

- **Nüshayı ver**, mühürlü sözleşmeyi kiracıya e-postayla gönderir (e-posta şablonu **Kira sözleşmesi nüshası (müşteri)**).
- **Yazdır** basılı bir görünüm açar. Elden verdikten sonra kaydetmek için **Elden verildi olarak işaretle**ye basın.
- E-posta adresi olmayan bir rezervasyonda nüsha yalnızca basılı olarak verilebilir.
- Kiracı kabul ettikten sonra araç, tarihler ya da toplam değiştiyse nüsha, iki değeri de gösteren **Kabulden sonraki değişiklikler** adlı bir ek taşır. Aynı değişiklik bir kez eklenir.

Her teslim kaydedilir: "E-postayla verildi", "Basılı olarak elden verildi" ya da e-posta gönderilemedi.

- Kiracı kabul ettikten sonra araç, tarih ya da toplam değiştiyse ve değişiklik listesi henüz kaydedilmediyse, **Yazdır**'ı açmak listeyi artık kendiliğinden kaydetmez. Sayfa "Bu nüshayı vermeyin" uyarısını gösterir ve listeyi kaydedip sözleşmeyi onunla birlikte yeniden açan **Kaydet ve yazdır** düğmesini sunar.
- Basılı nüsha (**Teslim ve iade** kutusunda **Basılı sözleşmeyi ve tutanağı elden verildi olarak işaretle**, **Belgeler** kutusunda **Elden verildi olarak işaretle**) yalnızca değişiklik listesi kaydedilmişse ve nüsha son değişiklikten sonra basılmışsa onaylanır. Aksi halde Yazdır'ı açıp **Kaydet ve yazdır**'ı seçmeniz, o nüshayı vermeniz, sonra onaylamanız istenir; nüsha değişiklikten önce basıldıysa yeniden basın. E-postayla verilen nüsha listeyi eskisi gibi kendisi kaydeder.
- Çöpteki rezervasyona teslim/iade tutanağı, sözleşme nüshası ya da teslim kaydı düzenlenmez. Önce geri yükleyin; sonra yeniden düzenlenebilir.

### Test modu

E-posta test modu açıkken ([E-posta Yapılandırması](../02-core-configuration/email-configuration.md) sayfasına bakın) kutudan gönderilen nüsha yalnızca test adresinize gider. Kutu "Test modunda gönderildi — kiracıya ulaşmadı" yazar. Test modunda gönderilen nüsha verilmiş sayılmaz: test modunu kapattığınızda kiracı yine gerçek bir nüsha alır. Test modunda yapılan bir teslim, rezervasyon geçmişine bir not düşer.

## Teslim ve iade kutusu

![Teslim ve iade kutusunun Teslim sekmesi, tutanak düzenlenmeden önce](/img/docs/screens/booking-handover-form.webp)

![İade sekmesi: teslimdeki değerler iadedeki değerlerin yanında](/img/docs/screens/booking-return-tab.webp)

**Teslim ve iade** kutusunun **Teslim** ve **İade** sekmeleri vardır. Rezervasyonu yeniden kaydetmeden çalışır ve her sekme kiracının tutanağı nasıl alacağını gösterir.

**Teslim tutanağı.** Zamanı ve yeri, kilometreyi, yakıt ya da şarj düzeyini, aracın üzerinde önceden bulunan hasar ve arızaları, ekipman kontrolünü (işaretsiz bir öğe eksik olarak kaydedilir), sürücüleri (ad ve ehliyetin görülüp görülmediği ve araca uygun olup olmadığı; ehliyet numaraları kaydedilmez), personeli ve bir notu girin. Tek bir eylem önce kiracıya sözleşme nüshasını, sonra tutanağı verir. Rezervasyonun kabul kaydı yoksa devam etmek için bir gerekçe yazarsınız ve gerekçe tutanağa işlenir. Tutanağı düzenlerken rezervasyon durumunu devam ediyor olarak da ayarlayabilirsiniz. Hasar ve arıza notları çok satırlıdır: satır sonları tutanakta ve basılı nüshada korunur ("Araçta nerede" tek satır kalır).

**İade tutanağı.** Teslimdeki değerleri iadedeki değerlerin yanında gösterir. Teslimdeki hasar "teslimde" olarak gelir, yeni hasar eklenir. **Temassız iade (kiracı aracı bırakıp gitti)**, kiracının aracı ne zaman bıraktığını kaydeder; tutanak e-postayla gönderilmiyorsa kutu sizi uyarır. Araçta bulunan eşyaları kaydedebilir ve rezervasyonu tamamlandı olarak ayarlayabilirsiniz. İade tutanağı, kiracının aldığı bir teslim tutanağı ister; yoksa bir gerekçe yazarsınız ve gerekçe tutanağa işlenir.

**Teslim.** E-postayı, basılı nüshayı ya da ikisini seçin. Basılı yolda sözleşme, ek ve tutanak tek sayfada basılır ve **Basılı sözleşmeyi ve tutanağı elden verildi olarak işaretle** hepsini birlikte kaydeder. Teslim onaylanana kadar kutu **E-postayla gönder** ve **Yazdır** ile birlikte "Mühürlendi, kiracıya henüz verilmedi" yazar.

**Düzeltmeler.** Verilmiş bir tutanak düzenlenemez. **Düzeltme yap (N. sürümü açar)** yeni bir sürüm açar; önceki sürümün gerekçeleri taşınır ve yeni sürüm düzenlenene kadar önceki sürüm geçerli kalır. İptal edilmiş ya da iade edilmiş bir rezervasyona yeni tutanak düzenlenemez.

E-posta şablonları **Araç teslim tutanağı (müşteri)** ve **Araç iade tutanağı (müşteri)**'dir; arıza ve kaza iletişimi olarak belirlediğiniz itiraz kanalını taşırlar.

Dar ekranlarda yakıt düzeyi kısayolları (¼, ½, ¾ ve dolu) birlikte alt satıra iner (6.6.1'den beri).

## Bayi araçları (Pro)

Bir araç **MHM Rentiva Pro**'nun bir bayisine aitse belgelerindeki işletme bilgileri yine sitenin kendi bilgileridir. Belgeler site bloğunu **Aracı platform** başlığıyla açar ve bayinin bilgileriyle bir **Araç sahibi** satırı ekler: hesap sahibinin adı (yoksa görünen ad), şehir, vergi dairesi ve 10 haneli vergi numarası. 11 haneli numara kişisel kimlik numarasıdır ve kiracının belgesine hiçbir zaman girmez. Bilgiler bayinin kendi beyanıdır ve doğrulanmaz; hesap sahibi bir ödeme alanıdır, bu yüzden gösterilen ad bayinin girdiği addır. Satır, belge mühürlenirken sabitlenir.

**Belgeler** kutusunda personel şu uyarıyı görür: "Bu araç bir bayiye ait. Belgelerindeki işletme bilgileri sitenin kendi bilgileridir." Bayisi olmayan siteler değişiklik görmez. Bu, lisans bittikten sonra da çalışmaya devam eder.

## Saklama kilidi

**Rezervasyon belgelerini sakla (yıl)** 0'dan büyükken gerçekleşen bir rezervasyon, ayarladığınız saklama süresi bitene kadar bütün olarak tutulur. Rezervasyon, kiracıya bir belge verildiğinde ya da ödenip ardından onaylandığında, devam ettiğinde ya da tamamlandığında gerçekleşmiş sayılır.

**Kilit ne yapar:**

- Rezervasyon çöpe taşınamaz ya da silinemez; çöp ve silme bağlantıları gösterilmez.
- Kişisel veri silme talebi onu anonimleştirmez. Talep, rezervasyonun bir tarihe kadar tutulduğu bildirilerek kapatılır; o tarihten sonra yeniden talepte bulunun.
- Toplu **Çöpe taşı**, **Kalıcı olarak sil** ve **Çöpü boşalt** kilitli rezervasyonları atlar ve bir uyarı kaç tanesinin tutulduğunu bildirir: "N rezervasyon ayarladığınız saklama süresi bitene kadar tutuldu (en erken: tarih)".
- Rezervasyonun e-posta günlüğü kayıtları da tutulur (bkz. [Gizlilik ve Kişisel Veriler](./privacy-personal-data.md)).

**Ne zaman başlar ve biter.** Süre son belgeden, ya da rezervasyonun ilk kez koşulları sağladığı andan sayılır (güncellemeden önce var olan bir rezervasyonda kiralamanın bitişinden). Yıl sayısını düşürmek mevcut bir tarihi kısaltmaz; artırmak onu son belgeden uzatır. Kilit bir kez başladıktan sonra, durum ya da ödeme sonradan geri alınsa bile sürer.

**Saklama satırı.** **Belgeler** kutusu tarihi gösterir: tarihine kadar saklanır. Bunu yalnızca rezervasyon kilitliyken gösterir; kilidi kaldırılmış bir rezervasyonda "saklanır" tarihi yoktur.

### Gerekçeyle kilidi kaldırmak

Bir yönetici **Saklama kilidini kaldır**'a basabilir, **Gerekçe**yi yazıp **Kilidi kaldır** ile onaylar. Bunu yalnızca belgelerin artık saklanması gerekmediğinde, örneğin bir mahkeme ya da kurum kararıyla ya da bir rezervasyon yanlışlıkla ödendi işaretlendiğinde kullanın. Kaldırma adınız, zamanı ve gerekçesiyle kaydedilir ve rezervasyon geçmişine bir not düşer. Kiralama sürerken yapılamaz; araç iade edildikten sonra yapın. Sonradan yeni bir belge mühürlenirse kilit geri gelir.

:::caution Eklentiyi kaldırmak
MHM Rentiva'yı **KALDIRMADA TÜM VERİLERİ SİL** açıkken kaldırırsanız, ayarladığınız saklama süresi içindeki rezervasyonlar kayıtlarıyla birlikte tutulur. Kaldırma raporu kaç tanesinin tutulduğunu söyler. Diğer veriler her zamanki gibi silinir. Bkz. [Bakım ve Veri Tabanı Temizliği](../02-core-configuration/maintenance.md).
:::

Bir sözleşmenin yazdırma sayfasını açmak kaldırılmış kilidi geri getirmez; yalnızca kaydetmek getirir. Değişiklik listesini kaydetmek kilidi geri getirecekse, **Kaydet ve yazdır** düğmesinin üstündeki metin bunu söyler (6.6.1'den beri).

## Kişisel verileri silinmiş rezervasyonlar

Bir rezervasyonun kişisel verileri silinmişse kutularında düğme yoktur ve "Bu rezervasyonun kişisel verileri silindi; yeni belge düzenlenemez." yazar. O sırada bir nüsha gönderiliyorsa ve silme önce gerçekleştiyse e-posta gönderilir ancak teslim kaydedilmez ve bir uyarı bunu söyler. Bir belge gönderilirken gelen silme talebi rezervasyonu yaklaşık iki dakika bekletir ("Bu istek hâlâ işleniyor. Birkaç saniye sonra yeniden deneyin.") ve sonra yeniden çalışır.

### Bölüm Özeti
- Belgeler rezervasyon ekranından yapılır (**Belgeler**, **Teslim ve iade**); mühürlü bir belge hiçbir zaman düzenlenmez, yalnızca yeni bir sürümle düzeltilir.
- Her tutanağı e-postayla ya da kâğıt üzerinde verin; test modu hiçbir zaman verilmiş sayılmaz.
- **Rezervasyon belgelerini sakla (yıl)** 0'dan büyükken gerçekleşen rezervasyonlar, ayarladığınız saklama süresi bitene kadar silinemez ya da anonimleştirilemez. Gerekirse kilidi bir gerekçeyle kaldırın.
- Kaydedilmemiş rezervasyonlar ve kişisel verileri silinmiş rezervasyonlar yeni belge almaz.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.2 | Teslim ve iade tutanaklarındaki hasar ve arıza notları çok satırlıdır. |
| 15.12.2026 | 6.6.1 | Sözleşmenin yazdırma sayfası hiçbir şey kaydetmez ve kaldırılmış saklama kilidini geri getirmez; **Kaydet ve yazdır** değişiklik listesini kaydeder; basılı nüsha yalnızca güncel değişiklikleriyle onaylanır; çöpteki rezervasyona belge ya da teslim kaydı düzenlenmez; yakıt kısayolları dar ekranda birlikte alt satıra iner. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Sayfa oluşturuldu: belgeler kutusu, teslim ve iade tutanakları, bayi araçları, saklama kilidi. |

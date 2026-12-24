---
id: tr-rental-regulation-2027
title: Motorlu Kara Taşıtı Kiralama Yönetmeliği (2027) ve MHM Rentiva
sidebar_label: Kiralama Yönetmeliği 2027
sidebar_position: 17
slug: /core-configuration/tr-rental-regulation-2027
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::caution Sorumluluk reddi
MHM Rentiva bir yazılımdır. Bu araçlar 'Motorlu Kara Taşıtlarının Kiralanması Hakkında Yönetmelik' kapsamındaki yükümlülükleriniz için alan, ayar ve belge sağlar. Yükümlülük işletmenize aittir. MHM Rentiva yasal uyumu garanti etmez ve hukuki tavsiye vermez. Şablon ve örnek metinler bir başlangıç noktasıdır; avukatınızla gözden geçirin.
:::

Bu sayfa, 6.6.0 sürümüyle gelen kayıt ve belge araçlarının ne yaptığını anlatır. Yönetmeliğin yorumunu yapmaz; hangi maddenin ne öngördüğünü Resmî Gazete metninden alıntılar ve MHM Rentiva'nın o konuda ne kaydettiğini, nerede gösterdiğini yazar. Pro'ya ait özellikler sayfada **(Pro)** ile belirtilir.

---

## 📌 1. Kapsam

Yönetmelik 33341 sayılı Resmî Gazete'de yayımlandı ve 1/1/2027 tarihinde yürürlüğe girer.

md.2/2 şunu öngörür: «Uzun süreli kiralamalar, kiracısı tüketici niteliğini haiz olmayan kısa süreli kiralamalar, paylaşımlı kiralamalar ve kamp taşıtı kiralamaları bu Yönetmeliğin kapsamı dışındadır.»

md.4/1-a, aracı platformu şöyle tanımlar: «Başkalarına ait motorlu kara taşıtlarının kiralanmasına yönelik ilanların yayımlanmasına elektronik ortam sağlayan ve bu ortam üzerinden rezervasyon veya ödeme yapılmasına ya da kira sözleşmesi kurulmasına imkân sağlayan aracı hizmet sağlayıcıyı»

Bölüm 3-8 kendi araçlarını kiralayan bir site için, bölüm 9 bayilerin araç eklediği (Pro) bir site için geçerlidir.

---

## ✅ 2. 6.6.0 ile varsayılan olarak ne değişir?

**Hiçbir şey.** Her özellik kapalı ya da boş gelir. Eklentiyi güncellemek mevcut sitenizin davranışını değiştirmez; aşağıdakiler siz açana kadar devrede olmaz:

- İşletme bilgileri alanları boştur.
- Ön ödeme bildirimi kapalıdır.
- Saklama süresi `0`'dır (saklama kilidi kapalı).

---

## 🗺️ 3. Hangi madde, MHM Rentiva'da şu an ne var

| Madde | Yönetmelik ne öngörür | MHM Rentiva'da şu an |
|---|---|---|
| md.10/1 | Sözleşme nüshasının taşıt tesliminden önce kiracıya verilmesi veya elektronik ortamda gönderilmesi | Kabul edilen sözleşme metni mühürlenir; "Nüshayı ver" e-postayla gönderir, "Yazdır" basılı görünümü açar (bölüm 6) |
| md.11/3 | Onaydan hemen önce ön ödeme yükümlülüğünün bildirilmesi | İsteğe bağlı ön ödeme bildirimi; her gösterim rezervasyona kaydedilir (bölüm 5) |
| md.12/3 | Teslimde, mevcut hasar ve arızaları gösteren teslim belgesi | "Teslim ve iade" kutusunda teslim tutanağı (bölüm 7) |
| md.12/4 | İadede iade belgesi; temassız iadede aynı gün elektronik gönderim | İade tutanağı; temassız iade için kiracının aracı bıraktığı an ayrıca sorulur (bölüm 7) |
| md.12/5 | Araçta kalan eşyanın bildirilmesi | İade tutanağında "araçta bulunan eşya" alanı |
| md.4/1-a, 10/4, 11/1 | Aracı platformun işletmeyle müşterek sorumluluğu | Bayi aracında belgeler siteyi "Aracı platform" diye anar **(Pro)** (bölüm 9) |

MHM Rentiva'nın bu sürümde hiç kaydetmediği ya da sunmadığı şeyler bölüm 11'de listelenir.

---

## 💳 4. "Ön ödeme (kapora)" ile "depozito" farklı şeylerdir

MHM Rentiva'da **ön ödeme (kapora)**, rezervasyon sırasında ödenen tutardır; kapora modunda ödenecek tutar kaporadır.

Yönetmelik ise **depozito**yu ayrı tanımlar. md.4/1-ç şunu öngörür: «Kira bedelinin ödenmesini ve kiracının sözleşmeden doğan diğer mali yükümlülüklerini yerine getirmesini garanti altına alan, işletme veya aracı platform tarafından kredi kartı, banka kartı ya da ön ödemeli kart üzerinden ön provizyon veya blokaj şeklinde alınan ya da Bakanlıkça belirlenen diğer yöntemlerle tahsil edilen bedeli»

md.14/1 şunu öngörür: «İşletme tarafından taşıt sınıfına göre kiracıdan altı gün ve altındaki kiralamalarda en fazla üç günlük, yedi ila yirmi dokuz günlük veya haftalık kiralamalarda ise en fazla yedi günlük kira bedeli tutarında depozito alınabilir.»

MHM Rentiva'da şu an: mühürlenen sözleşme metni bir "depozito notu" taşır. Depozito için ayrı bir tahsilat ya da blokaj aracı bu sayfanın kapsamında anlatılmaz.

---

## 🔔 5. Ön ödeme bildirimi

md.11/3 şunu öngörür: «İşletme, rezervasyonun kiracı tarafından onaylanmasından hemen önce, rezervasyon onayının ön ödeme yükümlülüğü anlamına geldiği hususunda kiracıyı açık ve anlaşılır şekilde bilgilendirmekle yükümlüdür. Bu bilgilendirmenin yapılmaması durumunda, kiracı rezervasyonla bağlı ve ön ödeme yapmakla yükümlü değildir.»

MHM Rentiva'da şu an:

- **Nasıl açılır:** **MHM Rentiva > Ayarlar > Rezervasyon yönetimi** altındaki **Ön ödeme (kapora) bildirimi** bölümünde **Ön ödeme bildirimini göster** seçeneği. Varsayılan kapalıdır.
- **Nerede görünür:** Ödeme sayfasında rezervasyonu onaylayan düğmenin üstünde, "`{prepayment_amount}` tutarında ön ödeme" metniyle. Sonradan ödenen rezervasyonun ödeme sayfasında da görünür; kalan tutar ödenirken görünmez. **Bildirim metni** boş bırakılırsa varsayılan cümle kullanılır.
- **İki kip** (**Nasıl onaylanır**): **Metin olarak gösterilir** ya da **Müşteri bir kutuyu işaretler**. Kutu kipinde kutu işaretlenmeden rezervasyon tamamlanamaz.
- **Kayıt nerede:** Her gösterim rezervasyona kaydedilir: gösterildiği sayfa, metnin sürümü, tutar, para birimi, kip, müşterinin onayı ve sayfanın bildirimi gerçekten gösterip göstermediği. Kayıtlar rezervasyon ekranındaki **Belgeler** kutusunda listelenir.
- **Temanızla ilgili not:** Tema ödeme sayfasındaki `woocommerce_review_order_before_submit` ya da `woocommerce_pay_order_before_submit` kancasını kaldırmışsa kayıtta "Onaylandı; sayfada gösterildiği doğrulanamadı" yazar. Blok ödeme sayfası klasik ödeme sayfasına zorlanır; Store API'ye doğrudan istek gönderen bir uygulamada kutu kipi için `extensions.mhmrentiva.prepayment_accepted: true` gerekir.

---

## 🏢 6. İşletme bilgileri ve sözleşme

### İşletme bilgileri

**MHM Rentiva > Ayarlar > Rezervasyon yönetimi** altındaki **İşletme bilgileri ve rezervasyon kayıtları** bölümünde şu alanlar bulunur; rezervasyon belgeleri işletmeyi bunlarla anar:

- **İşletmenin resmî unvanı**, **İşletme adresi** (çok satırlı), **Vergi numarası**, **Ticaret sicil numarası**
- **İşletme telefonu**, **İşletme e-postası**
- **Arıza ve kaza iletişimi** (örneğin her saat ulaşılabilen bir telefon numarası)

Alanlar boş başlar. **Ülke profili** seçicisi, yalnızca bir eklenti profil kaydettiğinde görünür (bölüm 10).

### Sözleşmenin kabul anında mühürlenmesi

md.10/1 şunu öngörür: «Motorlu kara taşıtı kiralamasında işletme ile kiracı arasında yazılı olarak veya elektronik ortamda kira sözleşmesi yapılır ve sözleşmenin bir nüshası taşıt tesliminden önce işletme tarafından kiracıya verilir veya elektronik ortamda gönderilir.»

md.10/3 şunu öngörür: «Kira sözleşmesi, sözleşmenin taraflarca imzalanması veya işletmenin sözleşme teklif ve şartlarını kiracının elektronik ortamda kabulü ile kurulur.»

MHM Rentiva'da şu an:

- Sözleşme onayı açıkken, müşterinin ödeme sırasında kabul ettiği metin rezervasyon oluşunca **belge olarak mühürlenir**: işletme, kiracı, araç, tarih ve teslim yeri, ek hizmetler, toplam / ön ödeme / kalan tutar, depozito notu ve iptal koşulu. Mühürlenen belge değiştirilemez; belge parmak izi (sha256) taşır.
- Mühürleme başarısız olursa ödeme yine tamamlanır; **Belgeler** kutusunda **Mühürle** düğmesi çıkar.
- Rezervasyon ekranının yan sütunundaki **Belgeler** kutusunda ön ödeme bildirimi kayıtları, kiralama sözleşmesi (sürüm, kabul anı, nüsha durumu, parmak izi, saklama tarihi) ile teslim ve iade tutanakları listelenir.
- **Nüshayı ver** nüshayı e-postayla gönderir. E-posta test modundaysa "Test modunda gönderildi — kiracıya ulaşmadı" yazar; test modu kapanınca kiracıya gerçek nüsha gider. **Yazdır** basılı görünümü açar; **Elden verildi olarak işaretle** basılı teslimi kaydeder. E-postası olmayan rezervasyonda yalnızca basılı yol vardır. E-posta şablonu: "Kira Sözleşmesi Nüshası (Müşteri)".
- Kabulden sonra araç, tarih ya da toplam değiştiyse nüsha "Kabulden sonraki değişiklikler" ekini (kabulde / şimdi) taşır.
- Kabul kaydı olmayan rezervasyonda (sözleşme onayı kapalıydı ya da rezervasyonu personel girdi) nüsha düğmesi kapalıdır ve nedeni yazılıdır.

---

## 🚗 7. Teslim ve iade tutanağı

md.12/3 şunu öngörür: «Kiralanan taşıt işletme tarafından kiracıya teslim edilirken, taşıtın mevcut hasar ve arızalarını gösteren taşıt teslim belgesi düzenlenir ve belgenin bir nüshası kiracıya verilir veya elektronik ortamda gönderilir.»

md.12/4 şunu öngörür: «İşletme tarafından taşıt iade alınırken, taşıtın hasarsız teslim alındığını veya iade anındaki hasar durumunu gösteren taşıt iade belgesi düzenlenir ve belgenin bir nüshası kiracıya verilir veya elektronik ortamda gönderilir. Bu hüküm, taşıt iadesinin fiziki olarak karşı karşıya gelinmeden yapılması durumunda uygulanmaz. Bu durumda, taşıtın işletme tarafından fiilen teslim alındığı gün içinde taşıt iade belgesi düzenlenerek kiracıya elektronik ortamda gönderilir.»

md.12/5 şunu öngörür: «Taşıtta kaldığı tespit edilen her türlü eşya aynı gün kiracıya bildirilir ve bildirim tarihinden itibaren en az bir ay süreyle işletmenin iş yerinde muhafaza edilir.»

md.16/6 şunu öngörür: «Taşıt teslim belgesi ve taşıt iade belgesi düzenlenmeyen kiralamalar ile taşıt iade belgesinde belirtilmeyen hasar ve arızalar için kiracıdan herhangi bir bedel talep ve tahsil edilemez.»

MHM Rentiva'da şu an: rezervasyon ekranında, kaydetmeden çalışan **Teslim ve iade** kutusu vardır (**Teslim** ve **İade** sekmeleri; her sekmede kiracıya nasıl ulaştığını söyleyen bir rozet).

**Teslim tutanağı** şunları kaydeder: teslim anı ve yeri, kilometre, yakıt/şarj düzeyi, araçta önceden bulunan hasar ve arızalar, aracın ekipman listesinden kontrol (işaretsiz = teslimde eksik), sürücüler (yalnızca ad ve "ehliyet görüldü / sınıfı araca uygun"), personel ve not.

- Tek eylem önce kiracının sözleşme nüshasını, sonra tutanağı verir. Kabul kaydı yoksa yazılı bir gerekçeyle devam edilir.
- **E-posta yolu:** onaylanana kadar "Mühürlendi, kiracıya henüz verilmedi" rozeti ve **E-postayla gönder** düğmesi görünür. Test modunda gönderilmişse, test modu kapanınca gerçek adrese gider.
- **Basılı yol:** sözleşme, değişiklik eki ve tutanak tek sayfada basılır; **Basılı olarak elden verildi işaretle** hepsini birden kaydeder.
- İsteğe bağlı olarak rezervasyon durumu "Devam ediyor" yapılır.

**İade tutanağı** teslimdeki değerlerin yanında iade anını, kilometreyi ve düzeyi kaydeder. Teslimdeki hasarlar "teslimde" diye gelir; yeni hasar eklenir. **Temassız iade** seçildiğinde kiracının aracı bıraktığı an ayrıca sorulur; e-posta seçilmemişse uyarı çıkar. Araçta bulunan eşya kaydedilir. İsteğe bağlı olarak rezervasyon durumu "Tamamlandı" yapılır. İade, kiracıya verilmiş bir teslim tutanağı ister; yoksa yazılı gerekçeyle açılır.

**Düzeltme:** Verilen tutanak değiştirilemez. **Düzeltme yap** yeni bir sürüm açar ve önceki sürümün gerekçeleri taşınır. İptal edilmiş ya da iade edilmiş rezervasyonda tutanak düzenlenemez.

E-posta şablonları: "Araç Teslim Tutanağı (Müşteri)" ve "Araç İade Tutanağı (Müşteri)". Şablonlardaki itiraz kanalı, **Arıza ve kaza iletişimi** ayarından gelir.

---

## 🔒 8. Saklama süresi ve kilit

Saklama süresi **MHM Rentiva > Ayarlar > Rezervasyon yönetimi** altındaki **Rezervasyon belgelerini sakla (yıl)** alanıdır (0-10). Varsayılan `0` kilidi kapalı tutar. Bu sayfada geçen süre, her yerde **ayarladığınız saklama süresi** demektir; süreyi siz belirlersiniz.

Saklama süresi `0`'dan büyükse, şu rezervasyonlar **ayarladığınız saklama süresi bitene kadar bütün olarak saklanır**:

- kiracıya belgesi verilmiş rezervasyonlar,
- ödenmiş ve "onaylandı", "devam ediyor" ya da "tamamlandı" durumuna gelmiş rezervasyonlar.

Süre, son belgeden (belgesi olmayan rezervasyonda kilidin başladığı andan; eski bir rezervasyonda kiralama bitişinden) sayılır. Süreyi kısaltmak, mevcut belgelerin tarihini kısaltmaz; uzatmak son belgeden uzatır. Kilit bir kez başladıktan sonra durum ya da ödeme geri alınsa da sürer.

MHM Rentiva'da şu an, kilitli bir rezervasyonda:

- **Çöpe taşıma ve silme reddedilir.** Liste ve düzenleme ekranında çöp/sil bağlantısı çıkmaz. Toplu "Çöpe taşı / Kalıcı sil / Çöpü boşalt" kilitli rezervasyonları atlar ve kaç rezervasyonun tutulduğunu, en erken hangi tarihte serbest kalacağını bildiren bir iletisi gösterir.
- **Kişisel veri silme isteği** rezervasyonu anonimleştirmez; "saklanıyor (tarih)" diye raporlar ve isteği kapatır. Süre bitince yeni bir istek rezervasyonu anonimleştirir.
- **Belge e-postalarının günlük kayıtları** silme isteğinde tutulur. Günlük temizlik (**E-posta günlüğü saklama** süresi dolan kayıtları siler) kilitli rezervasyonun e-posta kayıtlarını silmez; 30 günde bir yeniden bakar, kilit bitince siler. Bilinen sınır: bir kaydın meta yazımı kalıcı olarak başarısızsa (örneğin süzgeç ya da bozuk tablo nedeniyle), arıza sürdükçe arkadaki eski kayıtların silinmesi gecikebilir; kilitli kayıt hiçbir durumda silinmez.
- **Kişisel veri dışa aktarımı** her belgeyi ayrı satır olarak içerir (mühür anı, saklama tarihi, belge parmak izi, teslim satırları, varsa kilit kaldırma tarihi ve gerekçesi). Test modu gönderimlerinde test adresi yazılmaz.
- **Pro:** kişisel veri silme isteğinde, kökü ya da herhangi bir yanıtı saklama süresi süren bir rezervasyona bağlı mesaj dizisi silinmez; "N mesaj dizisi, bağlı rezervasyonun saklama süresi bitene kadar tutulur." yazar. WordPress'in 30 günlük otomatik çöp boşaltması da bu dizileri silmez; çöpte kalır, kilit bitince silinir. Yöneticinin elle yaptığı "Kalıcı olarak sil" bilinçli bir işlemdir ve engellenmez. Otomatik hesap temizliği, rezervasyonu saklama süresinde olan (çöptekiler dahil) ya da rezervasyonları okunamayan müşterinin hesabını silmez; bunu günde bir kez günlüğe "bilgi" düzeyinde yazar. Bilinen sınır: önceki sürümlerden kalma çok adımlı bir mesaj zincirinde, kilidi yalnızca en uçtaki yanıt adlandırıyorsa kök mesaj silinebilir.
- Önerilen gizlilik politikası metnine, süre açıkken bir paragraf eklenir.

### Kilidi kaldırmak

**Belgeler** kutusundaki **Saklama** satırı "belirlediğiniz saklama süresi bitene kadar silinemez (tarih)" der. Yönetici (`manage_options` yetkisi) **Saklama kilidini kaldır** ile, gerekçe yazarak kilidi kaldırabilir. Kaldırma adı, zamanı ve gerekçesiyle kaydedilir ve rezervasyon geçmişine not düşer. Kiralama devam ederken kilit kaldırılamaz. Kaldırmadan sonra yeni bir belge mühürlenirse kilit yeniden başlar.

Örnek: bir rezervasyon yanlışlıkla "ödendi" işaretlendiyse kilit başlar; kilit bu yolla gerekçeyle kaldırılır.

### Eklentiyi veri silerek kaldırmak

Eklenti verileri silinerek kaldırılırsa kilitli rezervasyonlar ve kayıtları silinmez; sonuçta "N rezervasyon, saklama süresi bitene kadar kendi kayıtlarıyla tutuldu" yazar. Eklenti kaldırıldığı için, süre bittiğinde bu tutulan kayıtlara erişip silecek kişisel veri silici de kalmaz.

### Yedekten geri yükleme

Eski bir yedeği geri yüklemek, silinmiş ya da anonimleştirilmiş bilgiyi geri getirebilir.

---

## 🛒 9. Pazar yeri: bayi araçları (Pro)

md.10/4 şunu öngörür: «Kira sözleşmesinin aracı platform üzerinden kurulması durumunda, ön bilgilendirmede bulunulması ve sözleşmenin gönderilmesinden işletme ve aracı platform müştereken sorumludur. Aracı platformun sorumluluğu, işletme tarafından kendisine iletilen bilgi ve belgelerin kiracıya tam ve doğru olarak aktarılmasıyla sınırlıdır.»

md.11/1 şunu öngörür: «Kira sözleşmesinin aracı platform üzerinden kurulması durumunda, formun düzenlenmesi ve kiracıya iletilmesinden işletme ve aracı platform müştereken sorumludur.»

MHM Rentiva'da şu an, bayi aracının rezervasyonunda:

- Belgeler, siteyi **Aracı platform** başlığıyla anar ve bayinin bilgilerini **Araç sahibi** satırında taşır. Bu, kira sözleşmesinde, teslim tutanağında, e-postada, basılı nüshada ve kişisel veri dışa aktarımında geçerlidir; mühür anında donar. Bayisiz sitede değişiklik yoktur.
- **Araç sahibi** satırında şunlar bulunur: hesap sahibi adı (yoksa görünen ad), şehir, vergi dairesi ve 10 haneli vergi numarası. 11 haneli numara kişisel kimlik numarasıdır; kiracının belgesine basılmaz. Her kalem tek satırdır, düz metindir ve en çok 120 karakterdir.
- **Belgeler** kutusunda personele şu uyarı gösterilir: "Bu araç bir bayiye ait. Belgelerindeki işletme bilgileri sitenin kendi bilgileridir."
- **Hesap sahibi bir ödeme alanıdır.** Bayi başkasının banka hesabını yazdıysa belgede o kişinin adı görünür.
- Bu bilgiler bayinin kendi beyanıdır; MHM Rentiva bunları doğrulamaz.

Yönetmeliğin geçiş hükümleri (geçici md.1) şunları öngörür:

- «Bu Yönetmeliğin yürürlüğe girdiği tarih itibarıyla motorlu kara taşıtı kiralama faaliyetinde bulunan işletmelerin, faaliyetlerine devam edebilmeleri için 1/7/2027 tarihine kadar yetki belgesi almaları gerekir.»
- «18 inci maddenin birinci fıkrasında aracı platform ile ilan platformları için öngörülen yükümlülükler, 1/1/2028 tarihine kadar uygulanmaz.»
- «Bakanlık bu maddede belirtilen süreleri bir yıla kadar uzatmaya yetkilidir.»

Aracı platform ile işletme arasındaki ticari ilişkiyi düzenleyen md.19 hükümleri bu sayfanın kapsamı dışındadır; metni için Resmî Gazete'ye bakın.

---

## 🇹🇷 10. Türkiye profili: MHM Türkiye Kiralama Paketi (ayrı, ücretsiz eklenti)

**MHM Türkiye Kiralama Paketi**, MHM Rentiva'ya "Türkiye" ülke profilini ekleyen ayrı ve ücretsiz bir eklentidir. MHM Rentiva 6.6.0 veya üstünü ister. Kurup etkinleştirmek tek başına bir şey değiştirmez; profili siz seçersiniz. Eklentiyi [GitHub sürüm sayfasından](https://github.com/MaxHandMade/mhm-turkiye-rental-pack/releases/latest) indirip **Eklentiler > Yeni ekle** ekranından yükleyin; bu sayfadan kurulan kopya kendini güncellemez.

**Nasıl açılır:** **MHM Rentiva > Ayarlar > Rezervasyon yönetimi** altındaki **İşletme bilgileri ve rezervasyon kayıtları** bölümünde **Ülke profili** seçicisinden **Türkiye**'yi seçip kaydedin. Profil seçiliyken:

- **Türkiye sekmesi** ayarlara eklenir (Rezervasyon yönetimi'nin altında). Burada **Yetki belgesi numarası**, **İşletmenin kayıtlı olduğu sistem** (MERSİS ya da ESBİS) ve **İşletme sahibinin adı soyadı** alanları vardır. Bu bilgiler bundan sonra mühürlenen sözleşmelere, teslim ve iade tutanaklarına yazılır; vergi numarasının önüne de adı gelir. İşletmenin kayıtlı olduğu sistemi seçtiyseniz sicil numarası o adla yazılır. İşletme sahibinin adı yalnız ESBİS seçiliyken yazılır. Mühürlenmiş belgeler değişmez.
- **Önerilen ayarlar tablosu** aynı sekmededir. Altı ayarın şu anki değerini, profilin önerdiği değeri ve önerinin dayandığı maddenin metnini yan yana gösterir. Tablo ayarlarınızı kendiliğinden değiştirmez: yalnız işaretlediğiniz satırlar, **İşaretli ayarları uygula** düğmesine bastığınızda yazılır.
- **Rezervasyon yönetimi sekmesindeki rozetler** aynı ayarların yanında "Önerilen değerde" ya da "Farklı" yazar.
- **Teslim ve iade kutusu** boş kalan bilgileri sayar: kilometre, yakıt ya da şarj düzeyi, işletme unvanı ve vergi numarası, teslimde ayrıca sürücü belgesi görülmüş bir sürücü. Tutanak engellenmez; bilgileri doldurursunuz ya da boş bırakma nedenini yazarsınız ve neden tutanakta kalır.

| Ayar | Profilin önerdiği değer | Dayandığı madde |
|---|---|---|
| Ödeme adımında ön ödeme bildirimi | Açık | md.11/3 |
| Müşterinin bildirimi onaylama biçimi | Müşteri bir kutuyu işaretler | md.11/3 |
| Rezervasyondan önce kiralama sözleşmesi | Açık | md.10/3 |
| Rezervasyon belgelerini saklama | 5 yıl | md.21/1-c |
| Arıza ve kaza iletişimi | Dolu | md.16/3 |
| İptal son tarihi | En çok 24 saat | md.11/7 |

Son iki satır yalnız karşılaştırma gösterir; değerlerini Rezervasyon yönetimi sekmesinde siz girersiniz. md.11/7'nin iptal koşullarınıza nasıl uygulanacağı yoruma açıktır.

Profili kapatmak için **Ülke profili** seçicisinden **Yok** seçeneğine dönün: sekme, rozetler ve ek kontroller kalkar. Uyguladığınız ayarlar ve mühürlenmiş belgeler olduğu gibi kalır. Eklentiyi silmek yalnız onun kendi alanlarını siler.

Ekranlardaki yönetmelik alıntıları her dilde Türkçe kalır.

---

## 🚧 11. Bu sürümde olmayanlar ve MHM Rentiva'nın kapsamadığı yükümlülükler

**6.6.0'da olmayanlar:**

- **Türkiye profili** MHM Rentiva'nın parçası değildir; ayrı ve ücretsiz bir eklentiyle gelir (bölüm 10).
- **Kâğıt üzerinde imzalı bir nüsha alındı** (ıslak imza) seçeneği bu sürümde kullanılamaz. Belgeler yalnızca çevrim içi kabul ya da basılı nüshanın elden verildiği kaydıyla yürür.
- **Ehliyet numarası** bu sürümde kaydedilmez; teslim tutanağı yalnızca "ehliyet görüldü / sınıfı araca uygun" bilgisini tutar.

**MHM Rentiva'nın kapsamadığı yükümlülükler:** Yönetmeliğin Motorlu Kara Taşıtı Kiralama Bilgi Sistemi'ne kayıt, yetki belgesi başvurusu, araç nitelikleri, KABİS ve mesleki yeterlilik gibi idari konuları, MHM Rentiva'nın alan, ayar ve belge araçlarının dışındadır. Bunlar için yetkili idarenin ve Bakanlığın açıklamalarına bakın.

---

## 🔗 İlgili sayfalar

- [Rezervasyon Yönetimi (Ayarlar)](./booking-settings.md)
- [Kiralama Belgeleri](../03-features-usage/rental-documents.md)

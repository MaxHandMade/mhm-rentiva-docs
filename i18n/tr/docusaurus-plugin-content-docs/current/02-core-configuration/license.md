---
id: license-management
title: Lisans Yönetimi
sidebar_label: Lisans Yönetimi
sidebar_position: 8
slug: /core-configuration/license
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva (Lite) ücretsizdir ve lisans anahtarı istemez. **MHM Rentiva Pro** ayrı bir eklentidir; onun özellikleri (VIP Transfer, Mesajlaşma, Gelişmiş Raporlar, bayi pazaryeri ve diğerleri) geçerli bir lisans anahtarıyla açılır. Pro kuruluysa anahtarınızı **MHM Rentiva > Lisans** menüsünden yönetirsiniz.

---

## 💻 Yerel ve staging ortamları

**Lisans anahtarı her ortamda gereklidir** — yerel ve staging siteleri dahil.

Önceki sürümlerde `.dev`, `.local`, `.test`, `.staging` veya `.localhost` ile biten adreslerde Pro kendiliğinden açılıyordu ("Geliştirici Modu"). Bu davranış **5.0.0**'da kaldırıldı: `.dev` gerçek ve herkese açık kayıt edilebilir bir alan adı uzantısıdır, dolayısıyla bir üretim sitesi ücretli özellikleri kazara açabiliyordu. Artık bir özelliği yalnızca doğrulanan imzalı lisans token'ı açar; bunu atlayan hiçbir sabit, ayar veya filtre yoktur.

Yerel ya da staging kopyada çalışmak için lisansınızı orada da normal şekilde etkinleştirin. Anahtara aynı anda birden fazla sitede ihtiyacınız varsa, işiniz biten sitede önce devre dışı bırakın (aşağıya bakın).

---

## 🔁 Etkinleştirme Sırasında Site Denetimi

Bir anahtarı etkinleştirdiğinizde lisans sunucusu, isteğin gerçekten sitenizden geldiğini doğrulamak için siteye geri döner. Site yalnızca site karmasıyla yanıt verir. `MHM_RENTIVA_LICENSE_PING_SECRET` sabiti artık okunmaz; bu yüzden onu `wp-config.php` dosyasından kaldırabilirsiniz, orada kalması bir şey değiştirmez.

---

## 🟢 Lisans Durumu ve Etkinleştirme

**MHM Rentiva > Lisans**, ilk etkinleştirmeden süresi dolmuş bir anahtara kadar lisansınızın durumunu her zaman gösteren tek bir ekrandır. Tam anahtarı hiçbir yerde yazdırmaz: anahtar maskeli gösterilir ve etkinleştirdikten sonra bir daha tam olarak görünmez.

Ekran şu durumlardan birini gösterir:

1. **Lisansınızı etkinleştirin** (henüz anahtar yok): satın alma e-postanızdaki anahtarı **Lisans anahtarı** alanına yapıştırıp **Lisansı etkinleştir**'e basın. Anahtar bu sitede saklanır.
2. **Lisans etkin:** hap etiketi **Güncellemeler açık** der; kart bu sitede açık olanları, maskeli **Anahtar**'ı, **Son kontrol**'ü ve **Abonelik** altında bir **Aboneliği yönet** düğmesini listeler.
3. **Lisans yakında bitiyor:** 30 gün ya da daha az kaldığında görünür. Bitiş tarihini ve kalan günleri söyler (7 gün ve altında etiket kırmızıya döner); **Aboneliği yönet** düğmesi ile yenilemenin nasıl işlediğini açıklayan bir bağlantı sunar. Pro bitişe kadar açık kalır.
4. **Çevrim dışı ek süre:** lisans sunucusuna ulaşılamıyor ama son kontrol yedi günden daha yeni. Pro özellikleri kalan günler boyunca açık kalır; bağlantı bu sürede geri gelirse hiçbir şey değişmez.
5. **Lisans sunucusuna 7 gündür ulaşılamadı:** ek süreden sonra kart, sunucuya 7 gündür ulaşılamadığını, bu yüzden Pro özelliklerinin duraklatıldığını ve kiralamanın çalışmaya devam ettiğini söyler. Sitenin bağlantısını kontrol edin ve **Şimdi kontrol et**'e basın. Etkinleştirme korunur; özellikler bir sonraki başarılı kontrolde geri gelir.
6. **Doğrulanamadı:** anahtar kaydedildi ama bu sitede doğrulanamıyor. Pro özellikleri ve güncellemeler şimdilik kapalı. Kart adımları sıralar: **Şimdi kontrol et**'e basın; site adresini değiştirdiyseniz ya da siteyi kopyaladıysanız lisansı bu sitede devre dışı bırakıp yeniden etkinleştirin; sürerse **Destekle iletişime geç**.
7. **Lisansın süresi doldu** ya da **Lisans etkin değil:** bitiş tarihi geçti (ya da anahtar reddedildi). **Lisansı yenile** düğmesi ve yeni bir lisans anahtarı alanı sunulur. Kiralama çalışmaya devam eder; yalnızca Pro özellikleri, güncellemeler ve destek durur. Pro etkin olduğu sürece bayi komisyonları kaydedilmeye devam eder; böylece lisansı yenilediğinizde bayinin kazancı eksiksizdir. Ödemeler lisansı bekler (bkz. [Bayi Yönetimi](/docs/vendor/vendor-management#commission-and-the-remainder)).

İki durum birden uyuyorsa ekran şu sırayla ilk uyanı seçer: çevrim dışı ek süre, ek süre sonrası çevrim dışı, doğrulanamadı, süresi doldu, etkin değil, yakında bitiyor, etkin. **Şimdi kontrol et**, lisans sunucusuna hemen yeniden sorar.

**Lisansı başka bir siteye taşıyın:** bir lisans tek sitede çalışır. **Bu sitede devre dışı bırak** (**Evet, devre dışı bırak** ile onayladıktan sonra) lisansı serbest bırakır; anahtarı başka bir sitede etkinleştirebilirsiniz. Aksi hâlde yeni site, lisansın çok fazla etkinleştirmesi olduğunu söyleyebilir. Onay, kartın metninin altında açılır.

---
## 💎 Lite'ta neler var, Pro neler ekler

Lite'ta **araç, rezervasyon, müşteri ya da ek hizmet sınırı yoktur; süreli özellik ya da kilitli ekran da yoktur**. Pro, Lite'taki hiçbir sınırı kaldırmaz, çünkü kaldırılacak sınır yoktur; kendi modüllerini ekler. Her Pro modülü yalnızca lisansınız onu kapsıyorsa açılır.

| Alan | Lite'ta var | Pro ile eklenir |
| :--- | :--- | :--- |
| **Araç, rezervasyon, müşteri, ek hizmet** | İstediğiniz kadar, sınır yok | Ek bir şey yok (kaldırılacak sınır yok) |
| **Araç galerisi** | Ayarlarda belirlenen görsel sayısına kadar (varsayılan araç başına 50) | Ek bir şey yok |
| **Pano** | İstatistik kartları, gelir grafiği, son rezervasyonlar, yaklaşan operasyonlar, durum ve ödeme özetleri | Ek bir şey yok |
| **Raporlar** | Yalnız pano metrikleri | **Raporlar** ekranı: gelir, rezervasyon ve müşteri raporları |
| **Dışa aktarma** | Müşteri listesi CSV olarak | **Genişletilmiş Dışa Aktarım**: rezervasyonlar, araçlar ve günlükler CSV ya da JSON olarak, filtreli |
| **E-posta** | Düzenlenebilir 14 şablon (rezervasyon, durum, iptal, hatırlatma, iade, hoş geldin, çevrimdışı dekont, kalan ödeme) | Pro'nun kendi modülleri için ek şablonlar (bayi, ilan, ödemeler, mesajlar) |
| **Mesajlaşma** | İletişim formu ve İletişim Mesajları ekranı | **Mesajlar**: müşteri ile yönetici arasındaki yazışmalar, müşterinin Hesabım sayfasında da |
| **Bayi pazaryeri ve ödemeler** | — | Bayi başvuruları, bayi paneli, komisyonlar, bayi ödemeleri ve bayi raporları |
| **VIP Transfer** | — | Lokasyonlar, rotalar, transfer arama ve rezervasyon (herhangi bir etkin Pro lisansıyla açılır) |
| **Gizlilik / KVKK** | WordPress gizlilik araçlarında kişisel veri dışa aktarma ve silme (rezervasyonlar, iletişim mesajları, e-posta günlüğü, hesap bilgileri, uygulama günlüğü) ve politika rehberi metni | Hesabım onay kartı ve veri talepleri, Pro'nun mesajları, bayi verileri ve onay kayıtları için dışa aktarma ve silme, saklama süresi temizliği (bkz. [Gizlilik ve Kişisel Veriler](../03-features-usage/privacy-personal-data.md)) |

---

## ⏰ Yenileme hatırlatması ve bağlantı sorunları (Pro)

- **Yenileme hatırlatması:** Lisansın bitmesine son 14 günde, **bitiş tarihini** yazan ve Lisans sayfasını açan **Lisansı yönet** düğmeli bir bildirim görünür. Yalnız MHM Rentiva ekranlarında, **Eklentiler**'de ve WordPress panosunda görünür; her yönetici sayfasında değil. **3 gün sonra hatırlat** bildirimi sizin için üç gün gizler; düğme yalnız bitişe en az dört gün varken sunulur ve son gün hatırlatma hep görünür.
- **Lisans sunucusu sorunları:** Lisans sunucusuna ulaşılamazsa, sunucu geçici bir hata (HTTP 5xx) ya da istek sınırı (HTTP 429) yanıtı verirse veya gelen yanıt sunucunun kendi yanıtı değilse (örneğin bir ağ giriş sayfası) Pro kapanmaz: son başarılı lisans denetiminden itibaren en fazla **yedi gün** çalışmaya devam eder ve **Bağlantı Uyarısı** bildirimi gösterir.
- **Yedi günden uzun sürerse:** Lisans yedi günün sonunda hâlâ doğrulanamıyorsa Pro özelliklerini **duraklatır** ve **Şimdi kontrol et** düğmeli bir bildirim gösterir. Lisans ekranı sunucuya 7 gündür ulaşılamadığını söyler. Etkinleştirme korunur: özellikler bir sonraki başarılı denetimde kendiliğinden geri gelir (zamanlanmış denetim altı saatte bir çalışır; **Şimdi kontrol et** hemen denetler); lisansı yeniden etkinleştirmeniz gerekmez.
- **Gerçek bir ret:** Lisans sunucusundan gelen her ret (örneğin geçersiz, iptal edilmiş ya da bilinmeyen lisans) Pro'yu yine kapatır.

:::info Pro 6.5.0'da değişti
Yenileme hatırlatması bitiş tarihini yazar, Lisans sayfasına bağlantı verir ve artık her yönetici sayfasında görünmez.
:::

:::info Pro 6.5.1'de değişti
Lisans yedi günden uzun süre doğrulanamazsa Pro sitenin etkinleştirmesini silmek yerine duraklar ve bir sonraki başarılı denetimde kendiliğinden geri gelir.
:::

---

### Bölüm Özeti
- Lite lisanssız çalışır ve sınırı yoktur; lisans anahtarı yalnız MHM Rentiva Pro'nun modüllerini açar.
- Lisansınız **MHM Rentiva > Lisans** menüsünden tek tuşla aktifleştirilir veya iptal edilir.
- Lisans her yerde gereklidir — yerel ve staging siteleri dahil; 5.0.0'dan itibaren Pro'yu lisanssız açan bir ortam yoktur.
- Domain taşıma öncesi eski lisans mutlaka **Devre Dışı Bırak** butonuyla serbest bırakılmalıdır.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 03.12.2026 | Pro 6.7.2 | Lisans düşmüşken de bayi komisyonları kaydedilir; devre dışı bırakma onayı taşıma kartının metninin altına iner. |
| 02.12.2026 | Pro 6.7.1 | Etkinleştirme sırasındaki site denetimi yalnızca site karmasıyla yanıt verir; PING_SECRET sabiti artık okunmaz. |
| 01.12.2026 | Pro 6.7.0 | Lisans ekranı yeniden tasarlandı: maskeli anahtar, sabit sırada her durum için bir kart, çevrim dışı ek süreden sonra açık bir ileti ve telefona sığan düzen. |
| 19.11.2026 | Pro 6.5.1 | Lisans yedi günden uzun doğrulanamadığında duraklama ve yeniden etkinleştirmeden geri gelme belgelendi. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Yenileme hatırlatması, lisans sunucusu sorunlarında yedi günlük ek süre ve Gizlilik / KVKK'nın Lite ile Pro arasındaki ayrımı belgelendi. |
| 09.11.2026 | 6.3.1 | Düzeltme: Lite'ta 5.2.0'dan beri araç, rezervasyon, müşteri ya da ek hizmet sınırı yok. Eski "Lite (Sınır) / Pro (Limitsiz)" tablosunun yerine, eklenti koduna karşı denetlenmiş "Lite'ta var / Pro ile eklenir" tablosu kondu. "Tam REST API" ve "E-posta Bildirimleri" Pro'ya özel kalemler arasından çıkarıldı. |
| 27.03.2026 | 4.23.0 | Lite limitleri güncellendi (araç: 3→5, müşteri: 3→10, galeri: 3→5). Pro-only özellikler ayrıştı: Vendor & Payout, GDPR, E-posta Bildirimleri. |
| 19.03.2026 | 4.21.2 | Lisans yönetimi rehberi görseller ve teknik notlarla modernize edildi. |
| 26.02.2026 | 4.21.0 | İlk sürüm oluşturuldu. |

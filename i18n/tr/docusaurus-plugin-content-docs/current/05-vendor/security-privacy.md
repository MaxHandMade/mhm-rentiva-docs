---
id: security-privacy
title: Güvenlik ve Gizlilik Mimarisi (Vendor Security & Privacy)
sidebar_label: Security & Privacy
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Amaç
MHM Rentiva, tedarikçilerin finansal verilerini ve kişisel bilgilerini korumak için çok katmanlı bir güvenlik mimarisi (Defense-in-Depth) kullanır. Bu sayfa, şifreleme yöntemleri, veri izolasyonu ve denetim izi mekanizmalarını açıklar.
:::

# 🛡️ Güvenlik ve Gizlilik Katmanları

Tedarikçi verileri, veritabanı seviyesinden uygulama arayüzüne kadar dört ana katmanla korunur.

---

## 🔒 1. Finansal Veri Şifreleme (IBAN ve belgeler)

Bayilerin IBAN'ları ve kimlik belgeleri hiçbir zaman düz metin olarak saklanmaz.

- **Şifreleme:** modern, kimlik doğrulamalı şifreleme (XChaCha20-Poly1305). Değer sahibine ve alanına bağlıdır; başka bir kayda kopyalanırsa açılmaz. MHM Rentiva'nın 6.3.0'dan önce sakladığı IBAN'lar güncellemede dönüştürüldü; dönüştürülemeyen bir IBAN bir bildirimde listelenir, bayi onu **Profilim** altında yeniden girer (siz onaylarsınız).
- **Anahtar:** varsayılan olarak WordPress anahtarlarından (salt) türetilir. Kendi anahtarınızı ekleyebilirsiniz: `wp-config.php` içinde `MHM_RENTIVA_SENSITIVE_KEY` tanımlayın (base64 kodlu 32 baytlık değer). Tanımlı değilken Bayi Yönetimi sayfası hazır bir satırla bir uyarı gösterir. Satırı bir kez, "That's all, stop editing!" satırının üstüne ekleyin ve aynı düzenlemede WordPress anahtarlarını değiştirmeyin. Salt'larınız `wp-config.php` içindeyse **Anladım, bunu bir daha gösterme** uyarıyı sizin için gizler; öneri **Araçlar > Site Sağlığı** altında kalır.
- **Satırı silmeyin.** Anahtarla kaydedilen veri anahtarsız okunamaz. Anahtar kayıpsa ya da farklıysa bir hata bildirimi görürsünüz ve IBAN'lar ile belgeler okunamaz; önceki değeri geri koymak çözer, yeni anahtar tanımlamak hiçbir şeyi kurtarmaz. Siteyi taşırken satırı WordPress anahtarlarıyla birlikte taşıyın.
- **Görüntüleme kaydedilir.** IBAN her yerde maskelidir; bayinin sayfasında ya da onay penceresinde **Göster** açar. Her açılış, her belge açılışı, IBAN kararı, ödeme kararı ve komisyon değişikliği yönetici ve saatle birlikte bir denetim günlüğüne yazılır.
- **Belgeler** herkese açık ortam kütüphanesinde değil, özel depoda tutulur.

:::warning Anahtarlar
Yalnızca WordPress anahtarlarına güveniyorsanız, bunları `wp-config.php` içinde değiştirmek mevcut IBAN'ları ve belgeleri okunamaz yapar. Anahtarları yedekleyin ya da `MHM_RENTIVA_SENSITIVE_KEY` tanımlayın.
:::

---

## 🚦 2. Kritiği Yüksek Alan Değişiklik Onayı

Bayi IBAN'ını tek başına değiştiremez; **Yönetici Onayı** süreci işler.

### IBAN Değişiklik Akışı
1. **Talep:** bayi, bayi panelinde (**Profilim > Ödeme hesabı**) yeni IBAN'ı girer ve kod ister.
2. **Kod:** hesabın e-posta adresine 6 haneli bir kod gider (15 dakika geçerli, tek kullanımlık). Bayi talebi göndermek için kodu girer. Hesabın e-posta adresi son 72 saatte değiştiyse talep alınmaz.
3. **Bekleme:** yeni IBAN şifreli, bekleyen bir talep olarak saklanır; ödemeler kayıtlı IBAN'a gitmeye devam eder. Size ve bayiye e-posta gider.
4. **Karar:** **Bayi Yönetimi > IBAN Talepleri** altında onaylar ya da reddedersiniz. Sonuç bayiye e-postayla gider.

Bayinin sayfasındaki **IBAN'ı sıfırla** IBAN'ı kaldırır (bayiye e-posta gider) ve bayi yenisini aynı yoldan girer. İptal edilen hesap için banka bilgilerini siz girersiniz.

## 📁 3. Veri ve Medya İzolasyonu

Tedarikçiler, sistemdeki diğer kullanıcıların verilerine veya medya dosyalarına erişemez.

- **Medya İzolasyonu:** `ajax_query_attachments_args` filtresi ile tedarikçiler sadece kendi yükledikleri görselleri görebilir.
- **Dashboard İzolasyonu:** `VendorOwnershipEnforcer` sınıfı, tüm veritabanı sorgularına otomatik olarak `post_author` filtresi ekleyerek yetkisiz erişimi engeller.

---

## 📝 4. Denetim İzi (Audit Trail)

Tüm kritik güvenlik olayları `AdvancedLogger` üzerinden kayıt altına alınır.

| Olay | İçerik | Seviye |
|---|---|---|
| IBAN Değişikliği | "Tedarikçi #X IBAN değişikliği talep etti." | `INFO` |
| Giriş Denemesi | Başarısız tedarikçi paneli girişleri. | `WARNING` |
| Ödeme Onayı | "Admin #Y, Tedarikçi #X için ödemeyi onayladı." | `CRITICAL` |

Kayıtlar, admin panelindeki **Sistem Günlükleri** bölümünden takip edilebilir ve `mhmrentiva_log_retention_days` ayarına göre otomatik temizlenir.

---

## 🧾 5a. Rezervasyon Belgelerindeki Bayi Bilgileri

MHM Rentiva Pro 6.8.0'dan beri. Bir bayinin aracı için kiracıya verilen rezervasyon belgesi (kiralama sözleşmesi, teslim ve iade tutanakları) bir **Araç sahibi** satırı yazdırır. Bayi profilinden yalnızca şu kalemler ona ulaşır ve yalnızca düz metin olarak, her biri tek satır, en fazla 120 karakter:

- hesap sahibi adı (yoksa görünen ad) ve şehir;
- vergi dairesi ve **10 haneli** vergi numarası. 11 haneli numara kişisel kimlik numarasıdır ve hiçbir zaman yazdırılmaz.

IBAN, e-posta adresi, telefon numarası ve yüklenen belgeler hiçbir zaman yazdırılmaz. Bilgiler bayinin kendi beyanıdır ve doğrulanmaz. Belge mühürlenirken belgeye kopyalanırlar; bu yüzden kiracının nüshası, basılı çıktı ve kişisel veri dışa aktarımı onları o günkü hâliyle taşır ve belge, diğer her belge gibi ayarladığınız saklama süresi boyunca tutulur. Lisans bitmiş olsa da satır eklenir. Bkz. [Kiralama Belgeleri](../03-features-usage/rental-documents.md).

---

## ⚙️ 5. Teknik Güvenlik Özeti

| Mekanizma | Korunma Tipi | Detay |
|---|---|---|
| **Nonce (CSRF)** | Form Güvenliği | Her AJAX ve Form işlemi için benzersiz token. |
| **Capability** | Yetkilendirme | `rentiva_vendor` rolü dışındaki erişimler engellenir. |
| **Masking** | Gizlilik | Arayüzlerde IBAN'ların sadece son 4 hanesi gösterilir. |

## Bölüm Sonu Özeti
- IBAN'lar ve kimlik belgeleri şifreli saklanır; isterseniz `wp-config.php` içinde kendi anahtarınızla.
- Kritik değişiklikler admin onayına tabidir.
- Çok katmanlı izolasyon ile tedarikçi verileri birbirinden ayrıştırılır.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 13.12.2026 | Pro 6.8.0 | Bayinin aracı için rezervasyon belgelerine yazdırılan bayi bilgileri belgelendi. |
| 01.12.2026 | Pro 6.7.0 | Şifreleme, isteğe bağlı `MHM_RENTIVA_SENSITIVE_KEY`, e-postayla gelen kodla bayi tarafı IBAN değişikliği ve denetim günlüğü belgelendi. |
| 19.03.2026 | 4.21.2 | Veri şifreleme, IBAN onay akışı ve medya izolasyonu detayları eklendi. |

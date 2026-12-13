---
id: payout-requests
title: Ödeme Talepleri (Payout Requests)
sidebar_label: Payout Talepleri
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Bayi pazar yeri etkinken bayilere kazandıklarının ödenmesi **MHM Rentiva > Bayi Ödeme Talepleri** ekranından yönetilir.

:::info MHM Rentiva para aktarmaz
Ödemeyi kendi bankanızdan, talepte görünen IBAN'a siz gönderirsiniz. MHM Rentiva'da talebi onaylamak yalnızca ödediğinizi kaydeder: bayiye makbuz e-postayla gider ve tutar bakiyesinden düşer.
:::

---

## 📅 Ödeme Talep Akışı

1. **Talep:** bayi ödemeyi bayi panelinden ister (**Hakediş ve Ödemeler > Ödeme talep et**). Tutar asgari ödeme tutarına ulaşmalı ve bayinin kayıtlı bir IBAN'ı olmalıdır. Bir bayinin aynı anda tek açık talebi olabilir. Yönetici de talep açabilir: bayilik iptal edilip hesap engellendiğinde kalan bakiyenin tamamı asgari tutar aranmadan tek bir talebe konur (**Kapanış talebi** olarak işaretlenir).
2. **İnceleme:** bekleyen talepleri ekranda görürsünüz.
3. **Ödeme:** tutarı bankanızdan gönderirsiniz.
4. **Onay:** talebi onaylar ve bankanın dekont numarasını yazarsınız. Makbuz kesilir ve talep **Ödendi** olur.

### Ekran
- **Kartlar:** **Bekleyen talep**, **Bekleyen toplam**, **Bu ay ödenen** ve **En eski bekleyen**.
- **Sekmeler:** **Bekleyen**, **Ödendi**, **Reddedildi**, **Başarısız** ve **Tümü**; bayi araması ve **CSV olarak indir**.
- **Tablo:** talep, bayi, tutar, kullanılabilir bakiye, IBAN, tarih, durum ve **Onayla** ile **Reddet** düğmeleri. IBAN'ı olmayan talepte *IBAN yok* yazar ve banka bilgisini alabileceğiniz bayi sayfasına bağlantı verir.
- **Onayla:** pencere bayiyi, tutarı ve IBAN'ı gösterir (IBAN'ın görüntülenmesi kaydedilir). *Tutarı bu IBAN'a kendi bankamdan gönderdim* kutusunu işaretler, isterseniz makbuza yazılacak **Banka dekont no** girersiniz. **Onayla ve makbuz gönder** işlemi bitirir. Birkaç satırı seçip **Seçilenleri onayla** ile birlikte onaylayabilirsiniz.
- **Reddet:** **Ret gerekçesi** zorunludur. Tutar bayinin bakiyesinde kalır; gerekçe bayiye e-postayla gider ve panelinde gösterilir.
- **Dondurulmuş ödemeler:** **Ayarlar > Bayi Pazar Yeri > Bayi Ödemeleri > Tüm bayi ödemelerini dondur** açıkken hiçbir talep onaylanamaz ve ekran bunu söyler. **Minimum Ödeme Tutarı** aynı bölümdedir.

## 🏧 Kazanç Hesaplama Parametreleri

Sistem şu kalemleri hesaba katar:
- **Toplam Kirası:** Aracın net kiralama bedeli.
- **Platform Komisyonu:** Yöneticiye kalan pay.
- **Ekstra Gelirler:** Sigorta, çocuk koltuğu vb. servislerden gelen ekstralar.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Görsel Bekleniyor: Payout Talep Listesi</strong><br/>
  <em>Buraya MHM Rentiva payout yönetim ekranı gelecek.</em>
</div>

---

## 📄 Hakediş Makbuzları (v4.61.0)

Bir ödemeyi onayladığınızda sistem, o ödemenin kapsadığı döneme ait bir **hakediş makbuzu** otomatik olarak oluşturur. Makbuz **sıra numaralıdır** (ör. `MKB-2026-0001`) ve onay anında **değiştirilemez bir kayıt** olarak dondurulur — sonradan asla yeniden yazılmaz, böylece her zaman bayinin ödendiği andaki rakamları yansıtır.

Makbuz, dönemdeki tüm defter hareketlerini — hakedişleri ve varsa cezaları — dönem toplamları ve ödenen tutarla birlikte listeler. Bayi, panelinden görüntüleyip yazdırabileceği bir bağlantıyı içeren bir **e-posta**yı otomatik olarak alır.

### Nereden bulunur

- **Yönetici:** makbuz numarası ve bir **Görüntüle** bağlantısı, onaylanan ödemenin yanında **Bayi Ödeme Talepleri** ekranında görünür.
- **Bayi:** makbuz, bayinin ödeme taleplerinde (**Makbuz**) yer alır ve e-posta doğrudan ona bağlanır (panelde bayinin kendi oturumundan açılır).

### Komisyon dökümü

Makbuzdaki her hakediş satırı tam dökümü gösterir; böylece bayi, netinin tam olarak nasıl hesaplandığını görür:

| Sütun | Anlamı |
| :--- | :--- |
| **Brüt** | Komisyon öncesi toplam rezervasyon tutarı. |
| **Komisyon** | Platformun oranı ve kesilen tutar (ör. `%20 · 400,00`). |
| **Net** | Bayinin gerçekte kazandığı tutar (Brüt − Komisyon). |

Döneme ait bir **"Toplam komisyon kesintisi"** satırı, makbuzdaki tüm hakedişlerin komisyonunu toplar. Ceza ve iade satırları Brüt/Komisyon için "—" gösterir (komisyon taşımazlar). **v4.61.0'dan önce** oluşturulmuş makbuzlar bu ayrıntıyla kaydedilmemişti ve yalnızca net tutarı gösterir.

**Dönem iadeleri.** Müşteri iadeleri ayrı bir satırda, **Dönem iadeleri** olarak gösterilir ve ceza sayılmaz. Daha önce düzenlenmiş makbuzlarda her iade bir kez görünür. Toplamlar değişmez.

### Makbuz markalama

Makbuz firma kimliğinizi taşır. **Ayarlar → Bayi Pazar Yeri → Hakediş Makbuzu** altında şunları ayarlayabilirsiniz:

- Firma adı, adres, vergi dairesi ve vergi numarası, telefon ve e-posta
- Bir firma **logosu**
- Özel bir **dipnot** (ör. yasal bir ibare)

Markalama, makbuz **görüntülendiğinde** uygulanır; dolayısıyla bu ayarları güncellemek, halihazırda oluşturulmuş olanlar dahil her makbuza anında yansır.

---

## 🛠️ Teknik Altyapı

Tüm kazanç logları `mhmrentiva_ledger` tablosunda atomik olarak saklanır. Bir iade, kredisini tersine çevirdiği bayiye borç olarak yazılır. Makbuzlar, onaylanan ödeme kaydında değiştirilemez bir anlık görüntü olarak saklanır ve talep üzerine oluşturulur.

---

### Bölüm Özeti
- **Payout**, vendorların hakkedişlerini yöneten sistemdir.
- **Bakiye takibi** her rezervasyon sonrası otomatik güncellenir.
- **Talepler** yönetici onayıyla finalize edilir.

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Müşteri iadeleri makbuzda ayrı bir Dönem iadeleri satırıdır. |
| 01.12.2026 | Pro 6.7.0 | Bayi Ödeme Talepleri ekranı anlatıldı: ödemeyi siz gönderirsiniz, dekont no ile onaylar ya da gerekçeyle reddedersiniz; toplu onay, CSV, kapanış talepleri, bayi başına tek açık talep. |
| 29.06.2026 | 4.61.0 | Hakediş makbuzları (numaralı, yazdırılabilir), komisyon dökümü ve makbuz markalama dokümante edildi. |
| 18.03.2026 | 4.21.2 | Yeni döküman oluşturuldu. |

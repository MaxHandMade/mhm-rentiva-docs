---
id: reports
title: Raporlama
sidebar_position: 11
slug: /features-usage/reports
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro özelliği
Bu sayfa **MHM Rentiva Pro** eklentisinin bir yeteneğini anlatır. WordPress.org'daki ücretsiz
Lite sürümünün parçası değildir; Lite'ın yanına kurulu Pro ve geçerli bir lisans gerektirir.
Tam ayrım için: [Sürümler — Lite ve Pro farkı](/docs/). Pro'yu edinmek için: [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Raporlar, rezervasyonlarınızı rakamlara ve grafiklere dönüştürür. **MHM Rentiva > Raporlar** menüsünden açılır. Beş sekmesi (Genel bakış, Gelir, Rezervasyon, Araçlar, Müşteriler) ve hepsi için geçerli tek bir **Dönem** denetimi vardır.

:::caution Lite / Pro farkı
**Raporlar** ekranı MHM Rentiva Pro ile gelir ve lisansınız gelişmiş raporlar özelliğini kapsıyorsa açılır. Lite'ta Raporlar ekranı yoktur; Lite panosunun kendi istatistik kartları, gelir grafiği ve yaklaşan operasyonları vardır.
:::

:::info Rakamlar 6.6.0'dan farklı olabilir
Birkaç rakam artık farklı hesaplanıyor ([Her rakam nasıl hesaplanır](#how-figures-are-computed) bölümüne bakın). Aynı dönem için günlük ortalama, ortalama doluluk, kiralanan günler, araç geliri ve yeni müşteriler 6.6.0'da gördüğünüzden farklı çıkabilir. Yeni rakamlar doğru olanlardır.
:::

---

## Dönem

**Dönem** denetimi sekmelerin yanındadır. **Son 7 gün**, **Son 30 gün**, **Son 90 gün**, **Bu yıl** ya da **Özel aralık…** seçin (özel aralıkta başlangıç ve bitiş tarihini seçip **Uygula**'ya basın). Ekran son 90 günle açılır.

- Dönem, sitenizin takvim günlerinden oluşur; **ilk ve son gün dahildir**.
- Seçtiğiniz sekme ve dönem sayfa adresinde tutulur; bir görünümü yer imine ekleyebilir ya da bağlantısını paylaşabilirsiniz.
- Çoğu sekmenin ilk kartı, **önceki dönemle** karşılaştırmayı gösterir: hemen öncesindeki aynı uzunlukta dönem. O dönemde gelir sayılan rezervasyon yoksa kart yüzde göstermez, karşılaştıracak bir şey olmadığını söyler.
- Dönemde hiç rezervasyon yapılmamışsa Genel bakış bunu söyler, ilk rezervasyonun ne zaman yapıldığını bildirir ve **Son 90 güne dön** düğmesini sunar.

## Sekmeler

- **Genel bakış:** Gelir, Rezervasyon (tamamlanan ve iptal edilen sayılarıyla), Ortalama doluluk ve Müşteriler kartları; aylık gelir, rezervasyon durumu, en çok kazandıran beş araç ve ödeme yöntemine göre gelir. Bağlantılar her bölümün tam raporuna götürür.
- **Gelir:** Toplam gelir, Günlük ortalama, Rezervasyon başına ve İptal Edildi kartları. **Gün**, **Hafta** veya **Ay** olarak gruplayabileceğiniz gelir grafiği, ödeme yöntemine göre gelir (her yöntemin payıyla) ve günlere göre iptal edilen gelir tablosu.
- **Rezervasyon:** Rezervasyon, İptal oranı, Ortalama kiralama ve Onay bekliyor kartları; duruma göre (her sayı o durumdaki rezervasyonları açar), haftanın gününe ve günün saatine göre rezervasyonlar.
- **Araçlar:** Araçlar, Ortalama doluluk, Gelir getiren araç başı gelir ve En çok kazandıran kartları; sıralanabilir, aranabilir araç tablosu (kategoriye göre süzülür; rezervasyon, kiralanan gün, doluluk, gelir) ve kategoriye göre tablo.
- **Müşteriler:** Müşteriler, Yeniden kiraladı, Ortalama harcama ve Yeni müşteriler kartları; en çok harcayanlar, harcamaya göre iki grup ve Yeni / Yeniden kiraladı özeti. Ekran yalnızca müşteri adlarını gösterir: e-posta adresleri artık tarayıcıya gönderilmez, Raporlar REST yolu da bunları döndürmez.

![Raporlar, Genel bakış sekmesi](/img/docs/screens/reports-overview.webp)

*Raporlar > Genel bakış: dönem seçimi, özet kartlar ve grafikler*

![Raporlar, Gelir sekmesi](/img/docs/screens/reports-revenue.webp)

*Raporlar > Gelir: günlük ortalama, rezervasyon başına gelir, iptal edilen gelir ve ödeme yöntemi tablosu*

### Grafikler ve tablolar

Her grafiğin ekran okuyucular için kısa bir metin özeti vardır; altındaki **Tablo olarak göster** aynı rakamları tablo olarak açar.

![Raporlar, Araçlar sekmesi](/img/docs/screens/reports-vehicles-table.webp)

*Raporlar > Araçlar: rezervasyon, kiralanan gün, doluluk ve gelirle araç tablosu*

---

## Her rakam nasıl hesaplanır {#how-figures-are-computed}

Eklentinin şimdi hesapladığı biçimiyle kısa tanımlar.

**Gelir sayılan nedir:** durumu **Onaylandı** ya da **Tamamlandı** olan rezervasyonların toplam fiyatı. İptal edilen, iade edilen, bekleyen ve ödenmemiş rezervasyonlar gelir değildir. Gelir, teslim alma gününe değil, **rezervasyonun yapıldığı güne** yazılır.

| Rakam | Tanım |
| :--- | :--- |
| **Toplam gelir** | Dönemde yapılan gelir rezervasyonlarının toplamı. |
| **Günlük ortalama** | Toplam gelirin **dönemin tüm günlerine** bölünmesi; gelir gelmeyen günler de sayılır. (6.6.0 yalnızca kazanç olan güne bölüyordu.) |
| **Rezervasyon başına** | Toplam gelirin gelir rezervasyonu sayısına bölünmesi. |
| **İptal Edildi** | Dönemde yapılan iptal edilmiş rezervasyonların fiyatı. Gelir sayılmaz. |
| **Ödeme yöntemi** | Rezervasyonda kayıtlı yöntem. Ödeme yolu kaydedilmeden onaylanan rezervasyon **Belirtilmemiş** görünür. |
| **Rezervasyon** | Dönemde **yapılan** rezervasyonlar; durumları ne olursa olsun. |
| **İptal oranı** | İptal edilen rezervasyonların, dönemde yapılan tüm rezervasyonlara oranı. |
| **Ortalama kiralama** | Teslim almadan iadeye kadar gün cinsinden ortalama süre. |
| **Onay bekliyor** | Beklemede olan rezervasyonlar: onayınızı bekleyenler. |
| **Kiralanan günler** (araç başına) | Beklemede, onaylı, sürüyor ya da tamamlanmış bir rezervasyonun aracı tuttuğu dönem günleri. Konaklama döneme göre kırpılır ve başlanan her gün sayılır; yani **dönemin son günü de sayılır**. İptal edilen ve iade edilen rezervasyonlar aracı tutmaz. |
| **Doluluk** (araç başına) | Kiralanan günlerin dönem gününe bölünmesi. |
| **Ortalama doluluk** | **Yayımlanmış tüm araçların** doluluk ortalaması; dönemde hiç kiralanmayanlar da dahildir. (6.6.0 onları dışarıda bırakıyordu.) |
| **Araç geliri** | O araç için dönemde yapılan rezervasyonların geliri. Toplam her aracı kapsar; artık 20'de kesilmez. |
| **Gelir getiren araç başı gelir** | Araç gelirinin, dönemde kazanç getiren araç sayısına bölünmesi. |
| **En çok kazandıran** | Dönemde en çok gelir getiren araç. |
| **Müşteriler** | Dönemde gelir sayılan rezervasyon yapan, e-posta adresine göre sayılan müşteriler. |
| **Yeniden kiraladı** | Bu müşterilerden dönemde **birden fazla** gelir rezervasyonu yapanların oranı. |
| **Ortalama harcama** | Toplam harcamanın müşteri sayısına bölünmesi. İptal edilen rezervasyonlar harcama sayılmaz. |
| **Yeni müşteriler** | **İlk** gelir rezervasyonu dönemin içine düşen müşteriler. (6.6.0 geri dönen müşterileri de sayıyordu.) Bir müşteri hem yeni hem yeniden kiralayan olabilir. |
| **Harcamaya göre gruplar** | **Yüksek harcayan**: dönemde 5.000 ve üzeri harcayan; **Düzenli**: 1.000'den 5.000'e kadar harcayan. Tutarlar para biriminizdedir ve şimdilik sabittir. |

:::note Müşteriler sekmesi
Toplamlar, gruplar ve yeni / yeniden kiralayan sayıları dönemin tüm müşterilerini kapsar (Pro 6.7.2'den önce yalnızca en çok harcayan 100 müşteri). Liste ilk 50 müşteriyi gösterir.
:::

:::info Kaldırıldı
"Bölgesel dağılım" rakamı hep boştu. Artık gösterilmiyor ve rapor verisinden 7.0'da kaldırılacak.
:::

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>GÖRSEL: RAPORLAMA VE ANALİZ PANELLERİ</strong><br/>
  <em>mhm-rentiva-reports-all-tabs</em>
</div>

---

### Bölüm özeti
- Tek **Dönem** denetimi her sekmeyi yönetir; çoğu sekmenin ilk kartı önceki dönemle karşılaştırır.
- Gelir, Onaylandı ve Tamamlandı rezervasyonlar demektir; yapıldıkları güne yazılır.
- Grafiklerin ekran okuyucu özeti ve tablo görünümü vardır.

## Geliştiriciler için

Ekran bir React sayfasıdır. Verisi `GET /wp-json/mhm-rentiva/v1/reports` yolundan gelir (`tab`, `start_date`, `end_date` parametreleri; `manage_options` gerekir). Her sekmenin `kpis` bloğu her kartın değerini ve `previous` (önceki) dönem için aynı rakamı taşır (karşılaştıracak bir şey yoksa `null`). Yol müşteri e-posta adreslerini döndürmez.

---

### Değişiklik Günlüğü
| Tarih | Sürüm | Not |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Addan önceki sayılar (gün, rezervasyon, araç) ve en az uzunluk iletisi paketteki her dilde tekil/çoğul biçim kullanır. |
| 03.12.2026 | Pro 6.7.2 | Müşteriler sekmesindeki rakamlar dönemin tüm müşterilerini kapsar. |
| 01.12.2026 | Pro 6.7.0 | Raporlar yeniden yapıldı: tek dönem denetimi, önceki dönemle karşılaştırma, tablo görünümlü grafikler. Her rakamın tanımı belgelendi; günlük ortalama, ortalama doluluk, son gün, araç geliri toplamı ve yeni müşteriler düzeltildi. |
| 09.11.2026 | 6.3.1 | Düzeltme: Lite / Pro notu doğru hâline getirildi: Raporlar ekranı bir Pro modülüdür; panodaki gelir grafiği ve yaklaşan operasyonlar Lite'tadır. |
| 12.05.2026 | 4.49.0 | Tarih filtresi dikey yığılma mobil düzeltmesi (782px breakpoint). |
| 11.05.2026 | 4.48.0 | İstatistik grid'i 2 sütun mobil düzen. |
| 06.05.2026 | 4.37.x | Chart.js ile tam React SPA geçişi. 9 eski PHP/JS dosyası kaldırıldı. ReportsRestController + 5 sekme bileşeni. |
| 27.03.2026 | 4.23.0 | Lite/Pro gating (Gelir Grafigi + Yaklasan Ops), stats widget 2x2 grid tasarimi, timezone düzeltmeleri (`wp_date`), iptal dataset'i, cache key prefix düzeltmesi dokumante edildi. |
| 19.03.2026 | 4.21.2 | Raporlar sayfası 5 farkli sekme ve tum grafik detaylariyla gerçek arayuze gore güncellendi. |
| 26.02.2026 | 4.21.0 | İlk sürüm oluşturuldu. |
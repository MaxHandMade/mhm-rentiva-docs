---
slug: rentiva-pro-v6.7.0-release
title: "MHM Rentiva Pro 6.7.0 — Mesajlaşmalı yeni bayi paneli, yeni Raporlar, Dışa aktar ve Konumlar ekranları ve formül çalıştıramayan tablo dosyaları"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, messages, reports, export, transfer, security]
date: 2026-12-01T12:30
---

6.7.0 bayilerin ve yöneticilerin çalıştığı ekranları yeniden kuruyor. Bayi panelinin genel bakış, ilanlar, rezervasyonlar, kazançlar, güven puanı, profil ve mesajlarla yeni bir kabuğu var; müşteri ve bayi Hesabım ile bayi panelinden birbirine yazıyor, yönetici bir bayiyi uyarabiliyor, askıya alabiliyor ya da engelleyebiliyor. Raporlar, Dışa aktar, Konumlar ve Bayi ödeme talepleri yeni yönetici ekranları; lisans ekranı yeniden tasarlandı. Pro'nun yazdığı her CSV ve XLS dosyası artık tablo formüllerini etkisizleştiriyor ve Dışa aktar ekranı ayarları yönetme yetkisi istiyor. Bayi aracında kalan tutar ücretsiz iptal süresi bitmeden çevrimiçi ödeniyor ve bayi komisyonu her ödenen sipariş için yazılıyor. **Önce MHM Rentiva'yı (Lite) 6.5.0'a, sonra Pro'yu güncelleyin:** Pro 6.7.0 daha eski bir Lite'ın yanında bir uyarıyla kendini kapatır. Pro bu güncellemede veritabanı adımı çalıştırmaz. Lisanslı sitelerde Eklentiler ekranında MHM Rentiva Pro'nun altında "6.7.0 sürümü mevcut." satırı çıkar; ZIP'i wpalemi.com hesabınızdan indirip yükleyin.

<!--truncate-->

:::caution Bayinin aracı hakkındaki müşteri soruları artık o bayiye gidiyor
Güncellemeden sonra müşterinin bir bayi aracı hakkındaki sorusu bayiye ulaşır. Soruları kendiniz almaya devam etmek için Ayarlar > Mesajlar > Müşteri soruları'nı siteye ayarlayın. Bayi pazar yeri kapalıysa her şey yine siteye gider.
:::

:::caution Aynı dönemin rapor rakamları 6.6.0'dakinden farklı olabilir
Birkaç rapor hesabı yanlıştı ve düzeltildi (aşağıda Raporlar'a bakın); aynı dönem öncekinden farklı rakamlar gösterebilir.
:::

:::caution Dışa aktar ekranı "ayarları yönet" yetkisi istiyor
Yalnız "export" yetkisi olan rol artık Dışa aktar ekranında, indirmelerinde ve REST uçlarında reddediliyor (403).
:::

## Güvenlik

- **Pro'nun yazdığı her CSV ve XLS dosyası** (dışa aktarmalar, rapor dosyaları, ödeme CSV'si) tablo formüllerini etkisizleştiriyor; Türkçe ve Almanca gibi ; ayırıcılı dillerde ayırıcıdan ya da satır sonundan sonra gelen formül de dahil.
- **Dışa aktar ekranı, indirmeleri ve REST uçları "ayarları yönet" yetkisi istiyor** (yukarıdaki kutuya bakın).
- **Bayinin profil fotoğrafının türü** tarayıcının bildirdiğinden değil dosyanın kendisinden okunuyor; ilanın şehri, konumu ve güzergâhı sunucuda da bayinin şehriyle sınırlı.

## Müşteri ile bayi arasında mesajlar

- **Müşteri (Hesabım) ve bayi (bayi paneli) için mesajlar:** liste ve konuşma yan yana, yeni mesaj, bayiye soru, siteye bildirme ve yeni mesajda e-posta. Araç sayfasında rezervasyon kutusunun altında kimin yanıtlayacağı yazıyor ve "Bu araç hakkında soru sor" soru formunu açıyor.
- **Sınırlar:** müşteri saatte 5 yeni konuşma açabilir ve 30 mesaj gönderebilir; her mesaj en çok 2.000 karakter. Aynı araç ya da rezervasyon hakkındaki ikinci soru açık konuşmaya eklenir. Rezervasyondan önce mesajlardaki telefon numarası, e-posta adresi ve bağlantılar gizlenir.
- **Yönetici Mesajlar ekranında altı kutu var:** Tümü, Kendi araçlarım, Genel sorular, Bayi yazışmaları, Bildirilenler ve 24 saattir yanıtsız. 24 saattir yanıtsız konuşmalar için hatırlatma e-postası gider.
- **Konuşmalar artık WordPress dışa aktarma dosyasında yer almıyor** (Araçlar > Dışa aktar). Hesabı silinen müşterinin konuşmaları son e-posta adresinden gelen gizlilik isteğiyle bulunabiliyor.

## Yeniden kurulan bayi paneli

- **Yeni kabuk:** sayfa başlığı bölümün adı, bayinin adı ve puanı üstte, menü Hesabım'daki gibi içeriğin üstünde bir sekme satırı, "+ Yeni ilan" formu panelin içinde açıyor ve "Çıkış" onun yanında.
- **Genel bakış, ilanlar ve rezervasyonlar yeniden çizildi:** bakiye kartları, yapılacaklar listesi, alış ve dönüş saatleri, rezervasyon ayrıntı sayfası ve "sorun bildir". Yeni ekranlar güven puanını, Profilim'i (fotoğraf, genel adres, telefon, şehir, hakkında) ve rezervasyon arşivini (Tümü, Yaklaşan, Geçmiş, İptal) gösteriyor.
- **Güvenli IBAN değişikliği:** bayi Profilim'den başka bir ödeme IBAN'ı ister; e-postaya 6 haneli kod gelir, site sahibi onaylar ve o zamana kadar ödemeler kayıtlı IBAN'a gitmeye devam eder.
- **Bayi dizini, profili ve başvuru sayfaları yeniden çizildi,** blok temalarda temanın üst ve alt bölümü arasında açılıyor. Bayi profili bütün aktif araçları listeliyor (kimsenin puanlamadığı araçlar dışarıda kalıyordu); Hesabım'daki Bayi Ol sekmesi diğer sekmeler kadar geniş.
- **Panelde düzeltilenler:** rapor ve itiraz penceresi hiç açılmıyordu; reddedilen geri çekmeden sonra itiraz açık kalıp yine de ceza yazabiliyordu; aynı ceza iki kez iade edilebiliyordu; kabul edilen rapor ilanı kalıcı olarak mazeretli yapıyordu; bir bayi başka bayinin ilanını, rezervasyonunu ya da cezasını raporlayabiliyor ya da başka bayinin eski profil adresini alabiliyordu. Rezervasyon tablosu artık düğmelerini kesmiyor, rezervasyon ayrıntı sayfası stilini ve mağazanın tutar biçimini kullanıyor, hesap hareketleri okunur adlarla görünüyor, reddedilecek bir talep için ödeme formu çizilmiyor, yeni ilan formunun mesajları çevrilebiliyor, ikinci fotoğraf ilkini silmiyor ve boş motor hacmi artık "0" görünmüyor.

## Bayi ödemeleri ve bayi hesapları

- **Bayi ödeme talepleri ekranı.** Talepler bankanın transfer numarasıyla tek tek onaylanır ve numara makbuza yazılır ya da gerekçeyle reddedilir; bayi yönetiminde "IBAN'ı sıfırla" var. Bayi makbuz bağlantısını ve ret gerekçesini görür; bir bayinin aynı anda tek açık ödeme talebi olabilir.
- **Bayiyi uyarmak:** bir konuşmadan ya da bayinin sayfasından; bayiye e-posta gider, uyarıyı panelde görür ve uyarılar on iki ay boyunca askıya alma önerisine sayılır. Askıya alma yalnız etkin bayide, askının kaldırılması yalnız askıdaki bayide çalışır; aksi halde istek reddedilir (409).
- **Bayi hesabını iptal edip engellemek:** ilanlar kaldırılır, açık konuşmalar kapanır, kalan bakiye tek bir ödeme talebine yazılır ve bayiye e-posta gider. Engellenenler sekmesi bu hesapları listeler, engellenen bayi yeniden başvuramaz ve Araçlar > Kişisel Verileri Dışa Aktar uyarıları ve engel kaydını da içerir.
- **Düzeltildi:** "tüm bayi ödemelerini dondur" ayarı artık ödemeleri durduruyor, ödeme talebi reddedilebiliyor, bekleyen talep doğru tarihi gösteriyor ve hiç gönderilmeyen bir e-posta şablonu gönderiliyor.

## Bayi rezervasyonlarında para

- **Bayi aracında kalan tutar her zaman ücretsiz iptal süresi bitmeden çevrimiçi ödenir;** Lite'ın Kalan ödeme ayarı sitenin kendi araçlarına uygulanır. Kapora için geç kalınmış bayi transfer rezervasyonu tam ödenir. Bayi panelinin rezervasyon sayfası "Teslimde ödenecek" yerine kalan tutarın durumunu gösteriyor (son tarih, havale bekleniyor, beklemede, ödenmemiş, ödendi).
- **Bayi komisyonu rezervasyonun her ödenen siparişi için yazılır** (kapora, kalan tutar, fiyat değişikliği); yalnız Tamamlandı'da değil, sipariş Hazırlanıyor durumuna geçince. Kapıda ödemede yine Tamamlandı'da yazılır.
- **Ödenmiş sipariş tam iade olmadan ödendi durumundan çıkarsa** komisyonu bayinin bakiyesi, bekleyen rakamları ve ödemeleri dışında bekletilir; yönetici uyarısı komisyonu bırakmayı ya da siparişi WooCommerce'te iade etmeyi önerir.
- **Ödemesi yapılmış ya da süren rezervasyon takaslanamaz:** sitenin araçlarıyla bayi araçları arasında geçemez; aynı tarafta koşullarını korur.
- **Bayiye e-posta gidiyor:** aracında rezervasyon yapıldığında ya da durumu değiştiğinde, `ALTERNATE_WP_CRON` açık sitelerde değişiklik bayinin kendi sayfa ziyaretinde çalışsa da. E-posta müşterinin yalnız ad soyadını, görünen rezervasyon numarasını ve mağaza para birimini taşıyor, artık "Payment Status: Unknown" yazmıyor; şablon düzenleyicide kaydedilen gövde tutarı, ödeme durumunu ya da "Araç Kiralama"yı sabit metin olarak dondurmuyor.

## Raporlar

- **Raporlar ekranı yeniden kuruldu:** tüm sekmeler için tek dönem seçici, önceki döneme göre karşılaştırma, ekran okuyucu özeti ve tablo hâli olan grafikler.
- **Düzeltilen hesaplar:** günlük ortalama gelir yalnız gelir olan günlere bölünüyordu; ortalama doluluk hiç kiralanmayan araçları saymıyordu; dönemin son günü kiralanan gün sayılmıyordu; araç gelir toplamı 20 araçta kesiliyordu; "yeni müşteri" daha önce gelmiş müşterileri de sayıyordu; kaydı olmayan ödeme yöntemi çevrilmemiş "Unknown" görünüyordu.

## Dışa aktar

- **Dışa aktar ekranı yeniden kuruldu:** Rezervasyonlar, Araçlar ve Uygulama günlükleri sekmeleri, süzgeçler, önizleme, dosya kutusu ve geçmiş. CSV tarihleri GMT yerine site saatinde; rezervasyon dosyaları aracı, alış ve dönüş saatlerini ve transfer noktalarını da taşıyor; CSV başlıkları site diline uyuyor. Geçmiş bir hafta yerine son 50 dışa aktarmayı tutuyor. Lisanslı yönetici rezervasyon listesinde Dışa aktar kısayolu görüyor.
- **Düzeltildi:** araç JSON dosyaları artık uygulama günlüğü alanlarını taşımıyor, JSON dışa aktarımlar 50 satırda kesilmiyor, önizleme sayısı dosyayla aynı ve kaydı olmayan dışa aktarma bir şey indirmiyor, bunu söylüyor.
- **Kullanımdan kalkıyor:** JSON dışa aktarımlarda eski date ve contact anahtarları yeni `created` ve `customer_*` anahtarlarının yanında duruyor, 7.0'da kalkacak. Boş kalan "bölgesel dağılım" rapor rakamı da 7.0'da kalkacak.

## Konumlar, güzergâhlar ve VIP transfer

- **Konumlar ve Transfer Güzergâhları iki sekmeli tek ekran;** eski Transfer Güzergâhları menü girdisi kalktı, adresi Güzergâhlar sekmesini açıyor. Güzergâh dönüş yönünü de ekleyebiliyor, km başı fiyat önizlemesi gösteriyor ve araçlarını listeliyor.
- **Düzeltildi:** ilan, araç, bayi ya da geçmiş rezervasyonların hâlâ kullandığı bir konum veya güzergâh silinebiliyor, onlar yer adını kaybediyordu; artık Sil kapalı ve sunucu da reddediyor. Aynı iki yer arasında ikinci güzergâh ve kalkışı varışıyla aynı güzergâh reddediliyor. Boş fiyatla kaydedilen güzergâh artık ücretsiz görünmüyor.
- **VIP transfer arama çubuğu, sonuçlar, ek hizmet penceresi ve popüler güzergâhlar yeniden çizildi;** çocuk koltuğu ayarı ve bayi satırı eklendi. Transfer ek hizmeti kendi azami adedine kadar birden fazla alınabiliyor.
- **Havalimanı transferleri uçuş numarası ve ücretsiz bekleme süresi taşıyor.** Bildirilen uçuş gecikmesi alış saatini rezervasyonun içinde kaydırır, yöneticiye ve bayiye haber verir, çakışmaları uyarır ve panoda bir kutuda görünür. Gecikme aynı araçtaki sonraki rezervasyona taşarsa yönetici ya da bayi o rezervasyona aynı sınıf veya daha üst bir araç verebilir; müşteri e-postadaki bağlantıdan onaylar ya da reddeder.

## Lisans ekranı, çeviriler ve yönetici görünümü

- **Lisans ekranı yeniden tasarlandı:** anahtar maskeli, on açık durum (yok, etkin, bitiyor, ek süre, süresi dolmuş ve diğerleri) ve telefona sığan bir düzen. Süresi dolmuş anahtarı artık "Lite sürüm etkin" diye göstermiyor; ek süre bittikten sonra "0 gün daha" yerine sitenin çok uzun süre çevrimdışı kaldığını söylüyor.
- **Almanca, İspanyolca, Fransızca, İtalyanca ve Brezilya Portekizcesi çeviriler** Türkçenin yanında Pro ile birlikte geliyor.
- **Pro yönetici ekranları MHM Rentiva'nın yönetici görünümünü paylaşıyor:** 4 px kartlar, yuvarlak durum rozetleri, tek blok aralığı ve sayfa başlığının altında uyarılar. Telefonda geniş tablolar kendi kutusunda kayıyor ve Raporlar tutarları taşmıyor. İçerik sütunu dar temalarda bayi panelinin Mesajlar ekranı konuşmayı satırda tek kelimeye sıkıştırmak yerine listeyi ya da konuşmayı gösteriyor.
- **Ayrıca:** IBAN'lara ve kimlik belgelerine ayrı bir şifreleme anahtarı verme önerisi "Anladım, bunu bir daha gösterme" ile kaldırılabiliyor ve Araçlar > Site Sağlığı'nda duruyor. Kişinin yazdığı metinler (ilan markası, notlar, mesajlar, raporlar, ret gerekçeleri, makbuzlar, Hakkında metni) "%10" ve ters bölüyü koruyor; daha önce kaydedilmiş metin geri gelmez. WordPress içe aktarımından sonra yönetici artık hiç var olmamış bir "Transfer İçe Aktarma" sayfasına yönlendiren uyarı görmüyor; Almanca Lisans ekranı artık "noch" kelimesini iki kez yazmıyor.

## Geliştiriciler ve site sahipleri için

- **Kaldırıldı:** `/customer/messages*` ve `/customer/bookings` REST uçları. Yönetici konum ve güzergâh ekranı yeni `admin/places` REST uçlarını kullanıyor; eski form işleyicileri bu sürüm boyunca duruyor.
- **Yeni süzgeç** `mhmrentiva_pro_unpaid_processing_methods` komisyonu Tamamlandı'yı bekleyen ödeme yöntemlerini listeler (varsayılan kapıda ödeme). Hesap defteri satırları hiçbir bakiyenin ya da ödemenin saymadığı yeni `held` durumunu taşıyabilir.
- **Güncellemede:** dışa aktarma geçmişi ilk okumada bir haftalık önbellekten kalıcı bir seçeneğe taşınır, rapor önbellekleri ilk açılışta yeniden kurulur ve yanıtsız konuşmalar için saatlik hatırlatma görevi bir sonraki sayfa yüklemesinde planlanır.

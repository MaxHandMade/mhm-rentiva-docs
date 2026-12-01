---
id: messages-rest-endpoints
title: Mesajlaşma ve İletişim API (Messages REST)
sidebar_label: Mesajlaşma REST
sidebar_position: 70
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Amaç
Mesajlaşma API'si, yöneticinin Mesajlar ekranının arkasındaki REST yollarını anlatır. Müşteriler ve bayiler REST kullanmaz: onların ekranları (Hesabım ve bayi paneli) sunucuda çizilir.
:::

# 💬 Mesajlaşma ve İletişim API'si

Yollar, mesajlaşmayı içeren bir lisansla **MHM Rentiva Pro** gerektirir; yoksa kayıt edilmezler. `mhm-rentiva/v1` ad alanındadır ve her yol `manage_options` yetkisi ister (REST nonce'lı, giriş yapmış bir yönetici).

---

## 🏗️ 1. Yazışmalar ve kimlikler

Yazışma, altında yanıtları olan bir kök mesajdır. Her yol bir yazışmanın kimliğini alır ve onun köküne işler: bir yanıtın kimliği verilirse o yanıtın yazışması üzerinde çalışır; başka bir yazının (örneğin bir rezervasyonun) kimliği 404 döner.

Kayıt noktası: `MHMRentiva\Admin\Messages\REST\Messages::register()`

---

## 👨‍💼 2. Yönetici yolları

| Uç nokta | Metot | İşlev |
|---|---|---|
| `/messages` | `GET` | Yazışmaları listeler; varsayılan sayfa başına 20. |
| `/messages/{id}` | `GET` | Bir yazışmayı tüm mesajlarıyla döner. |
| `/messages/{id}` | `DELETE` | Yazışmayı çöpe taşır. Taşınamadıysa `200` ve `trashed: false` döner. |
| `/messages/{id}/reply` | `POST` | Yöneticinin yanıtını gönderir; `close_thread` yazışmayı aynı anda kapatır. |
| `/messages/{id}/status` | `POST` | Durumu (`pending`, `answered`, `closed`) ayarlar; `reopen: true` ile kapalı yazışmayı yeniden açar. |
| `/messages/{id}/meta` | `POST` | `priority` ve/veya `category` ayarlar. Bilinmeyen değer `400` döner. |
| `/messages/{id}/read` | `POST` | Yazışmayı site için okundu işaretler. |
| `/messages/{id}/report/close` | `POST` | Müşterinin ya da bayinin açık bildirimini kapatır; yazışmanın kendisi olduğu gibi kalır. |
| `/messages/bulk` | `POST` | En çok 100 yazışmaya tek bir işlem uygular: `status:pending`, `status:answered`, `status:closed` ya da `trash`. |

### Liste süzgeçleri

`GET /messages` şu parametreleri kabul eder:

| Parametre | Değerler |
|---|---|
| `status` | boş, `pending`, `answered` ya da `closed` |
| `box` | boş (tümü), `own`, `general`, `vendor`, `reported`, `waiting` (24 saattir yanıtsız) |
| `category`, `priority` | Mesaj ayarlarındaki bir anahtar |
| `search` | düz metin |
| `page`, `per_page` | `per_page` 1 ile 100 arası |

Yanıt `items`, `total`, `pages`, `page`, `counts` (duruma göre), `box_counts` (kutuya göre) ve `stats` (`pending`, `unread`, `answered`, `total`) taşır.

### Toplu işlem yanıtı

Her kimliğin kendi sonucu vardır: `{ "id": 45, "ok": true }` ya da `{ "id": 45, "ok": false, "error": "not_found" }` / `"not_allowed"`. İki kimlikle bulunan bir yazışma bir kez değiştirilir. Toplu işlemler e-posta göndermez.

---

## 👤 3. Müşteri ve bayi yolları — kaldırıldı

Önceki sürümlerde müşteri ekranları için `/customer/messages*` ve `/customer/bookings` yolları vardı. Artık yoktur; bunlara yapılan istek 404 döner, ekranlar veriyi sunucuda okur. Bir entegrasyon bunları kullanıyorsa yazışmaları yukarıdaki yönetici yollarıyla okuyun ya da PHP eylemlerine (`mhmrentiva_message_created` ve `mhmrentiva_message_reported`; yazışma kimliği ve bildiren taraf) bağlanın.

---

## 🛡️ 4. Yetki ve güvenlik

1. **Rol denetimi:** her yol yalnızca `manage_options` yetkisine sahip kullanıcılara açıktır.
2. **Düz metin:** mesaj düz metin olarak saklanır ve döndürülür; işaretleme girerken kaldırılır.
3. **İletişim maskesi:** müşteri ile bayinin birbirine yazdıklarında telefon numaraları, e-posta adresleri ve bağlantılar rezervasyon onaylanana kadar çıkarılır. Yönetici yolları çıkarılanı da döner; böylece ikisini de okuyabilirsiniz.

---

## 📤 5. Yanıt örneği (bir yazışma)

```json
{
  "id": 45,
  "subject": "Araç Rezervasyonu Hakkında",
  "status": "pending",
  "kind": "vendor",
  "messages": [
    {
      "id": 46,
      "author_type": "customer",
      "author_name": "Ahmet Y.",
      "content_text": "Araçta bebek koltuğu mevcut mu?",
      "date_iso": "2026-03-19T14:30:00+00:00"
    }
  ]
}
```

Gerçek yanıt ayrıca öncelik ve kategoriyi, müşteri kartını, ilgili rezervasyonu, aracı, bayiyi (bayi yazışmasında etkin uyarı sayısıyla) ve bildirim durumunu da taşır.

## Bölüm Sonu Özeti
- Mesajlaşma REST yalnızca yöneticinin Mesajlar ekranı içindir.
- Müşteri ve bayi yolları kaldırıldı; ekranları sunucuda çalışır.
- Her yol `manage_options` ve Pro ister.

## Değişiklik Günlüğü
| Tarih | Sürüm | Not |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Sayfa gerçek yollara (`/messages…`) göre yeniden yazıldı; `/customer/messages*` ve `/customer/bookings` kaldırıldı; `box` süzgeci ve bildirim yolları eklendi. |
| 19.03.2026 | 4.21.2 | Thread mimarisi, Sahiplik (Ownership) kontrolü ve formatlanmış yanıt yapısı eklendi. |

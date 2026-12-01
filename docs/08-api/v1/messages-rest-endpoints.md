---
id: messages-rest-endpoints
title: Messaging and Communication API (Messages REST)
sidebar_label: Messaging REST
sidebar_position: 70
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Purpose
The Messaging API describes the REST routes behind the administrator's Messages screen. Customers and vendors do not use REST: their screens (My Account and the vendor panel) are rendered on the server.
:::

# 💬 Messaging and Communication API

The routes need **MHM Rentiva Pro** with a licence that includes messaging; without it they are not registered. They live in the `mhm-rentiva/v1` namespace and every route needs the `manage_options` capability (a logged-in administrator with a REST nonce).

---

## 🏗️ 1. Conversations and IDs

A conversation is a root message with replies below it. Every route takes the ID of a conversation and works on its root: giving the ID of a reply works on its conversation, and the ID of any other post (a booking, for example) answers 404.

Registration point: `MHMRentiva\Admin\Messages\REST\Messages::register()`

---

## 👨‍💼 2. Administrator routes

| Endpoint | Method | Function |
|---|---|---|
| `/messages` | `GET` | Lists conversations, 20 per page by default. |
| `/messages/{id}` | `GET` | Returns one conversation with all its messages. |
| `/messages/{id}` | `DELETE` | Moves the conversation to the trash. Answers `200` with `trashed: false` when it could not be moved. |
| `/messages/{id}/reply` | `POST` | Sends the administrator's reply; `close_thread` closes the conversation at the same time. |
| `/messages/{id}/status` | `POST` | Sets the status (`pending`, `answered`, `closed`) or, with `reopen: true`, opens a closed conversation again. |
| `/messages/{id}/meta` | `POST` | Sets `priority` and/or `category`. An unknown value answers `400`. |
| `/messages/{id}/read` | `POST` | Marks the conversation as read for the site. |
| `/messages/{id}/report/close` | `POST` | Closes an open report from the customer or the vendor; the conversation itself stays as it is. |
| `/messages/bulk` | `POST` | Applies one action to up to 100 conversations: `status:pending`, `status:answered`, `status:closed` or `trash`. |

### List filters

`GET /messages` accepts these parameters:

| Parameter | Values |
|---|---|
| `status` | empty, `pending`, `answered` or `closed` |
| `box` | empty (all), `own`, `general`, `vendor`, `reported`, `waiting` (24 hours unanswered) |
| `category`, `priority` | a key from the Messages settings |
| `search` | plain text |
| `page`, `per_page` | `per_page` from 1 to 100 |

The answer carries `items`, `total`, `pages`, `page`, `counts` (per status), `box_counts` (per box) and `stats` (`pending`, `unread`, `answered`, `total`).

### Bulk answer

Each ID gets its own result: `{ "id": 45, "ok": true }`, or `{ "id": 45, "ok": false, "error": "not_found" }` / `"not_allowed"`. A conversation reached by two IDs is changed once. Bulk actions send no e-mail.

---

## 👤 3. Customer and vendor routes — removed

Earlier versions listed `/customer/messages*` and `/customer/bookings` routes for the customer screens. They no longer exist. A request to them answers 404; the screens read the data on the server. If an integration used them, read the conversations through the administrator routes above instead, or build on the PHP action `mhmrentiva_message_created` and `mhmrentiva_message_reported` (the conversation ID and the party that reported).

---

## 🛡️ 4. Permission and security

1. **Role check:** every route is open only to users with `manage_options`.
2. **Plain text:** a message is stored and returned as plain text; markup is removed on the way in.
3. **Contact masking:** what a customer and a vendor write to each other has phone numbers, e-mail addresses and links taken out until a booking is confirmed. The administrator routes also return what was hidden, so that you can read both.

---

## 📤 5. Response example (one conversation)

```json
{
  "id": 45,
  "subject": "Regarding Vehicle Booking",
  "status": "pending",
  "kind": "vendor",
  "messages": [
    {
      "id": 46,
      "author_type": "customer",
      "author_name": "Ahmet Y.",
      "content_text": "Is a child seat available in the vehicle?",
      "date_iso": "2026-03-19T14:30:00+00:00"
    }
  ]
}
```

The real answer also carries the priority and category, the customer card, the related booking, the vehicle, the vendor (for a vendor conversation, with the number of active warnings) and the report state.

## Section Summary
- Messaging REST is for the administrator's Messages screen only.
- The customer and vendor routes were removed; their screens run on the server.
- Every route needs `manage_options` and Pro.

## Changelog
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Page rewritten to the real routes (`/messages…`); `/customer/messages*` and `/customer/bookings` removed; `box` filter and report routes added. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 19.03.2026 | 4.21.2 | Thread architecture, Ownership control, and formatted response structure added. |

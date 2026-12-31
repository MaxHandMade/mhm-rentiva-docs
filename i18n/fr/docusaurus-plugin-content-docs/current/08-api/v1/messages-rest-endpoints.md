---
id: messages-rest-endpoints
title: "API de messagerie et de communication (Messages REST)"
sidebar_label: "Messagerie REST"
sidebar_position: 70
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
L’API de messagerie décrit les routes REST qui se trouvent derrière l’écran Messages de l’administrateur. Les clients et les vendeurs n’utilisent pas REST : leurs écrans (Mon compte et l’espace vendeur) sont générés côté serveur.
:::

# 💬 API de messagerie et de communication

Les routes nécessitent **MHM Rentiva Pro** avec une licence incluant la messagerie ; sans elle, elles ne sont pas enregistrées. Elles se trouvent dans l’espace de noms `mhm-rentiva/v1` et chaque route exige la capacité `manage_options` (un administrateur connecté disposant d’un nonce REST).

---

## 🏗️ 1. Conversations et identifiants

Une conversation est un message racine accompagné de ses réponses. Chaque route prend l’identifiant d’une conversation et agit sur sa racine : fournir l’identifiant d’une réponse agit sur sa conversation, et l’identifiant de toute autre publication (une réservation, par exemple) renvoie une erreur 404.

Point d’enregistrement : `MHMRentiva\Admin\Messages\REST\Messages::register()`

---

## 👨‍💼 2. Routes administrateur

| Point de terminaison | Méthode | Fonction |
|---|---|---|
| `/messages` | `GET` | Liste les conversations, 20 par page par défaut. |
| `/messages/{id}` | `GET` | Renvoie une conversation avec tous ses messages. |
| `/messages/{id}` | `DELETE` | Déplace la conversation dans la corbeille. Renvoie `200` avec `trashed: false` lorsqu’elle n’a pas pu être déplacée. |
| `/messages/{id}/reply` | `POST` | Envoie la réponse de l’administrateur ; `close_thread` ferme la conversation en même temps. |
| `/messages/{id}/status` | `POST` | Définit l’état (`pending`, `answered`, `closed`) ou, avec `reopen: true`, rouvre une conversation fermée. |
| `/messages/{id}/meta` | `POST` | Définit `priority` et/ou `category`. Une valeur inconnue renvoie `400`. |
| `/messages/{id}/read` | `POST` | Marque la conversation comme lue pour le site. |
| `/messages/{id}/report/close` | `POST` | Clôt un signalement ouvert par le client ou le vendeur ; la conversation elle-même reste inchangée. |
| `/messages/bulk` | `POST` | Applique une action à 100 conversations au maximum : `status:pending`, `status:answered`, `status:closed` ou `trash`. |

### Filtres de liste

`GET /messages` accepte les paramètres suivants :

| Paramètre | Valeurs |
|---|---|
| `status` | vide, `pending`, `answered` ou `closed` |
| `box` | vide (tous), `own`, `general`, `vendor`, `reported`, `waiting` (24 heures sans réponse) |
| `category`, `priority` | une clé issue des réglages Messages |
| `search` | texte brut |
| `page`, `per_page` | `per_page` de 1 à 100 |

La réponse contient `items`, `total`, `pages`, `page`, `counts` (par état), `box_counts` (par boîte) et `stats` (`pending`, `unread`, `answered`, `total`).

### Réponse groupée

Chaque identifiant obtient son propre résultat : `{ "id": 45, "ok": true }`, ou `{ "id": 45, "ok": false, "error": "not_found" }` / `"not_allowed"`. Une conversation atteinte par deux identifiants n’est modifiée qu’une seule fois. Les actions groupées n’envoient aucun e-mail.

---

## 👤 3. Routes client et vendeur — supprimées

Les versions précédentes répertoriaient des routes `/customer/messages*` et `/customer/bookings` pour les écrans client. Elles n’existent plus. Une requête vers ces routes renvoie une erreur 404 ; les écrans lisent les données côté serveur. Si une intégration les utilisait, lisez plutôt les conversations au moyen des routes administrateur ci-dessus, ou appuyez-vous sur l’action PHP `mhmrentiva_message_created` et `mhmrentiva_message_reported` (l’identifiant de la conversation et la partie à l’origine du signalement).

---

## 🛡️ 4. Autorisations et sécurité

1. **Vérification du rôle :** chaque route n’est accessible qu’aux utilisateurs disposant de `manage_options`.
2. **Texte brut :** un message est enregistré et renvoyé en texte brut ; le balisage est supprimé à l’entrée.
3. **Masquage des coordonnées :** dans ce qu’un client et un vendeur s’écrivent, les numéros de téléphone, adresses e-mail et liens sont retirés jusqu’à la confirmation d’une réservation. Les routes administrateur renvoient également ce qui a été masqué, afin que vous puissiez lire les deux.

---

## 📤 5. Exemple de réponse (une conversation)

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

La réponse réelle contient également la priorité et la catégorie, la fiche client, la réservation associée, le véhicule, le vendeur (pour une conversation avec un vendeur, avec le nombre d’avertissements actifs) et l’état du signalement.

## Résumé de la section
- La messagerie REST est réservée à l’écran Messages de l’administrateur.
- Les routes client et vendeur ont été supprimées ; leurs écrans fonctionnent côté serveur.
- Chaque route nécessite `manage_options` et la version Pro.

## Historique des modifications
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Page réécrite selon les routes réelles (`/messages…`) ; `/customer/messages*` et `/customer/bookings` supprimés ; filtre `box` et routes de signalement ajoutés. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout de l’architecture des fils de discussion, du contrôle de propriété et de la structure de réponse formatée. |

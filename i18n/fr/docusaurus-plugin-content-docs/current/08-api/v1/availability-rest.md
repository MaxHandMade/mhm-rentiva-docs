---
id: availability-rest
title: "Vérification de disponibilité (REST de disponibilité)"
sidebar_label: "REST de disponibilité"
sidebar_position: 40
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Ce point de terminaison vérifie si un véhicule donné est disponible à la location sur une plage de dates et d’heures sélectionnée, et calcule le tarif en vigueur.
:::

# 🚗 Point de terminaison de vérification de disponibilité

La vérification de disponibilité est la première étape, et la plus critique, du processus de réservation. Elle renvoie des résultats en temps réel à l’aide des classes `Util::has_overlap()` et `PricingEngine`.

---

## 📍 Détails du point de terminaison
- **URL :** `/wp-json/mhm-rentiva/v1/availability`
- **Méthode :** `POST`
- **Autorisation :** Public (s’il ne s’agit pas d’une interface d’administration/vendeur)

---

## 📥 Paramètres de la requête (corps JSON)

| Paramètre | Type | Obligatoire | Description |
|---|---|---|---|
| `vehicle_id` | `int` | Oui | L’ID du véhicule à vérifier. |
| `pickup_date` | `string` | Oui | Date de prise en charge (`YYYY-MM-DD`). |
| `pickup_time` | `string` | Oui | Heure de prise en charge (`HH:MM`). |
| `return_date` | `string` | Oui | Date de restitution (`YYYY-MM-DD`). |
| `return_time` | `string` | Oui | Heure de restitution (`HH:MM`). |
| `location_id` | `int` | Non | Lieu de livraison (peut influer sur le tarif). |

---

## 📤 Exemple de réponse réussie

```json
{
  "success": true,
  "data": {
    "available": true,
    "pricing": {
      "base_price": 1200.00,
      "service_fee": 150.00,
      "total_price": 1350.00,
      "currency": "TRY"
    },
    "duration": {
      "days": 3,
      "hours": 0
    }
  }
}
```

---

## 🛡️ Sécurité et validation
1. **Ordre des dates :** la date de restitution ne peut pas précéder la date de prise en charge.
2. **Contrôle de l’heure :** l’heure de prise en charge doit respecter les règles de durée minimale de réservation.
3. **`RateLimiter` :** les requêtes multiples provenant de la même IP en moins d’une seconde sont automatiquement limitées.
4. **Assainissement :** toutes les données saisies sont assainies via `Sanitizer::absint()` et `sanitize_text_field()`.

---

## ❌ Cas d’erreur

| Code | Message | Raison |
|---|---|---|
| **400** | `INVALID_DATE_RANGE` | Les dates de prise en charge/restitution sont incohérentes. |
| **404** | `VEHICLE_NOT_FOUND` | Aucun véhicule trouvé avec l’ID indiqué. |
| **409** | `VEHICLE_NOT_AVAILABLE` | Le véhicule est déjà réservé pour les dates indiquées. |
| **429** | `TOO_MANY_REQUESTS` | Limite de requêtes dépassée. |

## 📅 Règles de dates (depuis la 6.8.0)

`/availability` et `/availability/with-alternatives` appliquent les réglages de réservation le jour même et de réservation anticipée. Une requête refusée répond avec un HTTP **400**, `"ok": false`, un `message` destiné au client et l’une de ces valeurs dans `code` :

| `code` | Raison |
|---|---|
| `past_pickup` | L’heure de prise en charge est passée. `/availability` refuse également ce cas depuis la 6.8.0. |
| `pickup_date_refused` | La date de prise en charge n’est pas proposée : le jour même alors que cette option est désactivée, ou au-delà du nombre de jours de réservation anticipée. |

## Résumé de la section
- Le point de terminaison `availability` fournit à la fois les informations de disponibilité et de tarif.
- `Util::has_overlap()` détecte les conflits en quelques secondes.
- Utilisé pour les mises à jour réactives dans les calendriers et formulaires de réservation côté front-end.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 27.12.2026 | 6.8.0 | Nouveau refus `pickup_date_refused` ; `/availability` refuse aussi une prise en charge dans le passé (`past_pickup`). |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Schéma JSON de requête/réponse et codes d’erreur détaillés. |

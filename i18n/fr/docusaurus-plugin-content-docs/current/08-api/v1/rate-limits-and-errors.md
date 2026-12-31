---
id: rate-limits-and-errors
title: "Gestion des erreurs de l'API et limitation du débit"
sidebar_label: "Limites de débit et codes d'erreur"
sidebar_position: 90
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Ensemble de règles servant à assurer la continuité des services de l'API MHM Rentiva et à signaler les états d'erreur dans un langage standardisé.
:::

# 🚦 Gestion des erreurs de l'API et limitation du débit

Le système utilise les classes `RateLimiter` et `ErrorHandler` à la fois pour bloquer les attaques malveillantes (force brute, DoS) et pour renvoyer des messages d'erreur cohérents aux clients.

---

## 🛑 1. Limitation du débit

Les limites de débit sont appliquées par clé d'API (v1) ou par adresse IP (Public).

| Couche | Limite (requêtes/minute) | Résultat en cas de dépassement |
|---|---|---|
| **API publique** | 30 | HTTP 429 |
| **Authentifiée (clé d'API)** | 60 | HTTP 429 |
| **Admin/interne** | 120 | HTTP 429 |

**Protections :**
- **`RateLimiter::check()` :** applique la limite de requêtes dans des fenêtres de temps définies (fenêtre glissante).
- **Journalisation :** les dépassements de limite sont enregistrés via `AdvancedLogger` au niveau `SECURITY_WARNING`.

---

## ❌ 2. Codes d'erreur standard

Toutes les réponses de l'API utilisent des codes de statut HTTP standard et des codes d'erreur applicatifs personnalisés.

| Code HTTP | Code applicatif | Description |
|---|---|---|
| **400** | `INVALID_PARAMS` | Paramètre manquant ou mal formaté. |
| **401** | `AUTH_REQUIRED` | En-tête d'authentification manquant ou invalide. |
| **403** | `PERMISSION_DENIED` | L'utilisateur ou la clé n'a pas l'autorisation d'effectuer cette opération. |
| **404** | `RESOURCE_NOT_FOUND` | Aucun enregistrement trouvé avec l'ID indiqué. |
| **409** | `STATE_CONFLICT` | L'opération est incompatible avec l'état actuel de la ressource (par ex. réservation d'un véhicule indisponible). |
| **429** | `RATE_LIMIT_EXCEEDED` | Limite de requêtes par minute dépassée. |
| **500** | `INTERNAL_ERROR` | Une erreur serveur inattendue s'est produite. |

---

## 🛠️ 3. Journalisation et Correlation ID

Le système génère un **Correlation ID** (par ex. `req_abc123`) avec chaque réponse d'erreur :
- **Conseil pour les développeurs :** les détails techniques de l'erreur (trace d'appels, etc.) ne sont jamais renvoyés dans le corps de l'erreur. À la place, un ID est renvoyé pour vous aider à retrouver l'entrée correspondante dans les journaux.
- **`ErrorHandler::format_error()` :** intercepte et journalise toutes les erreurs de manière centralisée, puis les transmet aux clients dans un format JSON sécurisé.

---

## 📤 4. Exemple de réponse d'erreur

```json
{
  "success": false,
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "Bu işlem için 'rentiva_vendor' yetkisi gereklidir.",
    "correlation_id": "err_1773849524"
  }
}
```

## Résumé de la section
- `RateLimiter` protège le système ; `ErrorHandler` standardise la communication.
- Les erreurs ne sont jamais renvoyées sous forme d'erreurs PHP brutes, mais en JSON formaté.
- Le Correlation ID facilite le suivi des erreurs en production.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Ajout des couches de limitation du débit, des codes d'erreur applicatifs et des détails sur le Correlation ID. |

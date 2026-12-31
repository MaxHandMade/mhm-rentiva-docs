---
id: financial-rest-callbacks
title: "API de rappel de paiement (rappel de versement)"
sidebar_label: "API de rappel de versement"
sidebar_position: 50
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Ce point de terminaison sert à recevoir de manière sécurisée les résultats de versement provenant des processeurs de paiement externes (banques, établissements de paiement) et à mettre à jour les enregistrements du Ledger en conséquence.
:::

# 🧾 API de rappel de paiement

L’API de rappel de versement constitue la dernière étape du cycle financier. Elle met à jour l’état financier du système en fonction des signaux « Succès » ou « Échec » reçus de l’extérieur.

---

## 📍 Détails du point de terminaison
- **URL :** `/wp-json/mhm-rentiva/v1/payouts/{id}/callback`
- **Méthode :** `POST`
- **Vérification :** HMAC SHA-256 (obligatoire)

---

## 🛡️ 1. Sécurité et vérification (HMAC)

Pour empêcher les notifications falsifiées, chaque requête doit inclure les en-têtes suivants :
- **`X-MHM-Timestamp` :** horodatage UTC du moment où la requête a été effectuée. Si l’écart avec l’heure du serveur dépasse 300 secondes, la requête est rejetée.
- **`X-MHM-Signature` :** la valeur de hachage `HMAC SHA-256` générée à partir de la charge utile de la requête et de la clé secrète.

---

## 📥 Corps de la requête (charge utile)

```json
{
  "status": "confirmed",
  "external_reference": "TRX_998877",
  "reason": "" 
}
```

- **`status` :** `confirmed` (succès) ou `failed` (échec).
- **`external_reference` :** le numéro de référence de la transaction fourni par l’établissement de paiement.
- **`reason` :** le motif du rejet en cas d’échec.

---

## ⚙️ 2. Règles métier et mise à jour du Ledger

Le système effectue des opérations atomiques sur le Ledger en fonction du statut reçu :

| Statut | Opération | Description |
|---|---|---|
| **confirmed** | Mise à jour du statut | L’enregistrement du versement est marqué comme `completed`. Aucune nouvelle ligne n’est ajoutée au Ledger (le solde a déjà été déduit). |
| **failed** | `payout_reversal` | Le paiement ayant échoué, le solde précédemment déduit est restitué au vendeur. Une écriture inverse est ajoutée au Ledger. |
| **Requête en double** | Idempotence | Si le `payout_id` concerné est déjà dans un statut final, aucune action n’est effectuée et `200 OK` est renvoyé. |

---

## 🚦 3. Gestion des erreurs
- **401 Unauthorized :** échec de la vérification de la signature.
- **404 Not Found :** identifiant de versement (Payout ID) invalide.
- **429 Too Many Requests :** limite de débit (20 requêtes/minute) dépassée.

## Résumé de la section
- L’API de rappel utilise la vérification HMAC pour garantir l’intégrité des données financières.
- Un mécanisme automatique de remboursement du solde (`reversal`) s’exécute en cas de statut `failed`.
- Toutes les opérations sont enregistrées sous forme de piste d’audit via `AdvancedLogger`.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout des détails de la vérification HMAC et de la logique d’annulation (Reversal). |

---
id: financial-data-dictionary
title: "Dictionnaire des données financières"
sidebar_label: "Dictionnaire financier"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité du module complémentaire **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page constitue la documentation de référence standard pour l’ensemble des mots-clés, champs de base de données et définitions techniques utilisés dans le module financier de MHM Rentiva.
:::

# 📖 Dictionnaire des données financières

Dans l’écosystème MHM Rentiva, les données financières sont stockées sur trois couches principales : **Réglages globaux (Options)**, **Informations utilisateur (User Meta)** et **Détails des transactions (Payout/Booking Meta)**.

## ⚙️ Réglages globaux (Options)
Configurations financières à l’échelle du système, stockées dans la table `wp_options` :

| Clé | Type | Description |
| :--- | :--- | :--- |
| `mhmrentiva_min_payout_amount` | `float` | Solde minimum dont un vendeur doit disposer pour demander un versement. |
| `mhmrentiva_global_payout_freeze` | `bool` | Interrupteur d’urgence qui suspend tous les versements à l’échelle du système. |
| `mhmrentiva_payout_webhook_secret`| `string` | Clé secrète signée HMAC utilisée pour les notifications de versement. |
| `mhmrentiva_commission_tiers` | `json` | Valeurs de seuil qui déterminent les taux de remise en fonction du volume des ventes. |

---

## 👤 Données financières des vendeurs (User Meta)
Données stockées pour chaque vendeur dans la table `wp_usermeta` :

| Clé | Type | Description |
| :--- | :--- | :--- |
| `_mhmrentiva_vendor_commission_rate` | `float` | Taux de commission fixe défini spécifiquement pour ce vendeur (remplacement). |
| `_mhmrentiva_vendor_payout_freeze` | `bool` | Statut de blocage qui empêche uniquement ce vendeur de recevoir des versements. |
| `_mhmrentiva_vendor_tier_id` | `string` | Le niveau de performance auquel le vendeur appartient actuellement. |

---

## 💰 Données de versement (Post Meta)
Métadonnées stockées sous le type de publication `mhmrentiva_payout` :

| Clé | Type | Description |
| :--- | :--- | :--- |
| `_mhmrentiva_payout_amount` | `float` | Montant net demandé ou versé. |
| `_mhmrentiva_payout_status` | `string` | Statut : `pending`, `processing`, `completed`, `rejected`. |
| `_mhmrentiva_payout_external_ref` | `string` | Numéro de référence fourni par la banque ou la passerelle de paiement (Stripe, etc.). |
| `_mhmrentiva_payout_rejection_reason` | `string` | Texte d’explication saisi pour les demandes rejetées. |

---

## 🔑 Capacités
Capacités WordPress requises pour gérer les opérations financières :

- **`mhmrentiva_approve_payout`** : autorisation d’approuver les demandes de versement.
- **`mhmrentiva_freeze_payout`** : autorisation de geler/bloquer les versements.
- **`mhmrentiva_view_financial_audit`** : autorisation de consulter les journaux d’audit et les détails du registre (Ledger).

---

## 🔄 Carte des relations entre les données

```mermaid
graph LR
    U[User Meta] -- overrides --> P[Policy]
    O[Options] -- defines --> P
    P -- resolves --> C[Commission]
    C -- records --> L[Ledger]
    L -- sums to --> PM[Payout Meta]
```

## Résumé de la section
- Toutes les clés financières sont stockées avec le préfixe `_mhmrentiva_` (méta privée).
- Les opérations critiques (par exemple `payout_status`) ne peuvent être modifiées que par des utilisateurs autorisés (disposant des capacités requises).
- Pour les champs de la table du registre (Ledger), consultez la page [Modèle du registre](./financial-ledger-model).

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour pour refléter les clés Meta et Option actuelles de l’extension. |

---
id: payouts-ledger
title: "Versements et grand livre"
sidebar_label: "Versements et grand livre"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
MHM Rentiva utilise un moteur financier appelé « Model B » — immuable et toujours auditable. Ce document explique comment les gains des vendeurs sont calculés et comment les processus de versement sont gérés de manière atomique.
:::

# 💳 Moteur financier et cycle de versement

Le système calcule les soldes des vendeurs à l’aide d’un grand livre en ajout seul (append-only) plutôt qu’à l’aide d’un champ de solde dynamique.

---

## 🏗️ 1. Structure du grand livre Model B

Le grand livre est la source de vérité unique pour toutes les données financières du système.

### Principe d’immuabilité
- **Mise à jour/suppression interdites :** aucune ligne du grand livre ne peut être modifiée ni supprimée.
- **Écritures de correction :** une transaction erronée ne peut être corrigée que par une écriture d’annulation.
- **Isolation SaaS :** chaque écriture est associée à un `tenant_id`.

### Types d’écritures
| Type | Sens | Description |
|---|---|---|
| `commission_credit` | `+` | Gains issus d’une commande payée d’une réservation, enregistrés lorsque la commande est En cours (paiement à la livraison : Terminée). |
| `payout_debit` | `−` | Réduction du solde à la suite d’une demande de versement approuvée. |
| `refund` | `−` | Remboursement d’une réservation annulée. |

### Qui est crédité et comment fonctionnent les remboursements

- **Le propriétaire du véhicule reçoit le crédit.** Le crédit de commission est attribué au vendeur propriétaire du véhicule loué, quelle que soit la personne ayant créé la réservation (un client lors de la validation de commande ou un administrateur qui la saisit manuellement). Le montant **En attente (compensation)** et le nombre de **Réservations, 30 derniers jours** de l’espace vendeur comptabilisent les réservations des véhicules de ce vendeur.
- **Votre propre flotte ne génère aucune ligne.** Un véhicule qui appartient au site plutôt qu’à un vendeur ne produit aucune ligne dans le grand livre.
- **Un remboursement annule le crédit auquel il se rapporte.** Un remboursement est déduit du vendeur dont il annule le crédit, au taux de commission de ce crédit, même si le véhicule a changé de propriétaire par la suite.
- **Pas de crédit, pas de débit.** Un remboursement sur une commande qui n’a jamais été payée (par exemple un virement bancaire remboursé alors qu’il était encore en cours de traitement) n’enregistre rien et le vendeur n’est pas débité. Si la commande est payée ultérieurement, le crédit et le remboursement sont enregistrés ensemble, au taux de commission du crédit ; une commande par virement bancaire intégralement remboursée avant d’être payée ne laisse rien sur le compte du vendeur.
- **Le badge du profil vendeur** est mis à jour lorsqu’une location est terminée.
- **Licence expirée :** tant que Pro est actif, le grand livre continue d’être alimenté, y compris lorsque la licence a expiré ou est en cours de renouvellement. Les versements attendent la licence.

### Statut des crédits

| Statut | Signification |
|---|---|
| `pending` | Vient d’être enregistré. Affiché comme **En attente (compensation)** dans l’espace vendeur ; pas encore payable. |
| `cleared` | Une tâche horaire compense un crédit 7 jours après son enregistrement. Seuls les crédits compensés sont pris en compte dans le **Solde disponible**. |
| `held` | La commande a cessé d’être payée sans remboursement intégral (une commande en paiement à la livraison repassée de Terminée à En cours est considérée comme non payée). Aucun solde, montant en attente, total des gains ni versement ne le prend en compte ; l’espace vendeur affiche **En attente**. Vous le libérez, ou vous remboursez la commande dans WooCommerce (un remboursement intégral le libère automatiquement). |

Consultez [Gestion des vendeurs](/docs/vendor/vendor-management#commission-and-the-remainder) pour savoir quand un crédit est enregistré et comment fonctionne la notification.

:::info Modifié dans Pro 6.5.0
Avant la version 6.5.0, la commission pouvait être créditée au client ayant effectué la réservation, et un remboursement sur un véhicule appartenant au site pouvait débiter le client. Les lignes enregistrées avant la mise à jour ne sont pas corrigées.
:::

Dans l’espace vendeur, chaque écriture du grand livre affiche son statut sous un nom traduit et avec une couleur, et non sous le mot anglais brut : une écriture retenue s’affiche **En attente** (depuis Pro 6.8.1).

---

## ⚛️ 2. Processus de versement atomique (`AtomicPayoutService`)

Les approbations de versement s’effectuent au sein d’une **transaction** au niveau de la base de données. Cela garantit que l’ensemble du processus est annulé si une étape échoue.

### Étapes du processus :
1. **Vérification préalable :** contrôle du solde et du statut (hors transaction).
2. **START TRANSACTION :** verrouillage de la base de données initié.
3. **Protection contre la concurrence :** `post_status` est relu depuis la base de données (prévention des situations de concurrence).
4. **Écriture dans le grand livre :** l’écriture `payout_pending_debit` est créée.
5. **Mise à jour du CPT :** la publication de versement passe au statut `publish`.
6. **COMMIT :** toutes les opérations sont enregistrées en cas de succès.

---

## 🛡️ 3. Couches de prévention de la double dépense

Quatre couches de protection existent contre le risque de double dépense :

| Couche | Mécanisme | Niveau |
|---|---|---|
| **L1 : Application** | Vérification `vendor_has_pending_payout()`. | PHP / AJAX |
| **L2 : Solde** | Validation `Ledger::get_balance() >= amount`. | Logique métier |
| **L3 : Transaction** | Verrou de ligne InnoDB et protection du statut contre la concurrence. | Base de données |
| **L4 : Idempotence** | UUID unique au format `payout_{id}`. | Clé unique de la base de données |

---

## ⚙️ 4. Référence technique de l’API

### Requête de solde
```php
// Returns the sum of entries with 'cleared' and 'reserved' statuses only.
$balance = Ledger::get_balance($vendor_id);
```

### Création d’une demande de versement
```php
// PayoutService::request_payout()
// 1. Minimum limit (mhmrentiva_min_payout_amount) is checked.
// 2. Presence of a pending request is verified.
// 3. mhmrentiva_payout post is created.
```

---

## 📧 5. Notifications et hooks

| Hook | Déclencheur | Destinataire |
|---|---|---|
| `mhmrentiva_payout_approved` | Lorsque le versement est approuvé de manière atomique. | Vendeur |
| `mhmrentiva_payout_rejected` | Lorsque le versement est rejeté par l’administrateur. | Vendeur |

## Résumé de la section
- La table du grand livre utilise une architecture `APPEND-ONLY`.
- `AtomicPayoutService` garantit la cohérence de la base de données grâce aux transactions.
- La prévention de la double dépense (idempotence) est appliquée au niveau de l’UUID.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 15.12.2026 | Pro 6.8.1 | Le grand livre du vendeur affiche chaque statut sous son nom traduit ; une écriture retenue s’affiche **En attente**. |
| 03.12.2026 | Pro 6.7.2 | Grand livre alimenté pendant l’expiration de la licence ; un paiement à la livraison repassé à En cours est retenu. |
| 01.12.2026 | Pro 6.7.0 | Crédit enregistré par commande payée au statut En cours ; statut `held` documenté. |
| 18.11.2026 | Pro 6.5.0 | Documentation de la commission créditée au propriétaire du véhicule, des remboursements imputés sur le crédit d’origine et de l’absence de ligne pour la flotte propre du site. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout des détails sur le moteur Model B, les transactions atomiques et l’isolation SaaS. |

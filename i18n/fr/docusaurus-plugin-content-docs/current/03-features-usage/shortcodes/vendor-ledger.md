---
title: "Registre du vendeur"
description: "Guide d'utilisation et référence technique du code court de registre financier côté vendeur — historique paginé des transactions avec filtrage."
sidebar_position: 29
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu'une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page documente le code court `[rentiva_vendor_ledger]` — le registre financier côté vendeur qui liste chaque transaction (crédits de commission sur les réservations, remboursements, versements) du compte du vendeur connecté. Il n'est pas destiné à un emplacement public ; l’espace vendeur dispose de son propre onglet **Revenus et versements**.
:::

# 📊 Registre du vendeur (transactions financières)

## Sommaire
- Présentation de ce code court
- Authentification et contrôle du rôle
- Types de transactions affichés
- Utilisation en front-end (filtres d'URL)
- Pagination
- États vides
- Place dans l’espace vendeur

## Présentation de ce code court

`[rentiva_vendor_ledger]` affiche l'historique des transactions financières du vendeur — crédits gagnés par réservation, remboursements annulant des crédits et versements effectués — en s'appuyant sur le service central `Ledger`. Chaque ligne indique le type de transaction, la réservation concernée (le cas échéant), le montant (mis en forme selon les réglages de devise de WooCommerce) et l'horodatage. La colonne **État** s'affiche dans la langue du site.

Il s'agit de l'**enregistrement transparent** qui sous-tend le montant des revenus du vendeur affiché sur le tableau de bord. Lorsqu'un client réserve et paie l'un des véhicules du vendeur, une écriture de crédit est ajoutée ici automatiquement ; le crédit revient toujours au vendeur propriétaire du véhicule. Lorsque l'administrateur traite un versement, un débit correspondant est ajouté ici. Lorsqu'une réservation est remboursée, une écriture inverse est enregistrée au compte du vendeur dont elle annule le crédit, de sorte que le registre n'est jamais déséquilibré. Le remboursement d'une commande qui n'a jamais été payée n'écrit rien tant que la commande n'est pas payée (le crédit et le remboursement sont alors écrits ensemble), et les véhicules propres au site n'écrivent aucune ligne.

## Authentification et contrôle du rôle

Le code court effectue deux vérifications :

1. `is_user_logged_in()` — les visiteurs anonymes reçoivent une chaîne vide.
2. L'utilisateur connecté doit avoir le rôle `rentiva_vendor` — les utilisateurs non vendeurs voient l'avis « Accès refusé. Seuls les vendeurs peuvent consulter le registre financier. ».

Le contrôle Pro est **hérité de la page** — l'emplacement typique est une page destinée aux vendeurs, qui nécessite la fonctionnalité Pro `vendor_marketplace`.

## Types de transactions affichés

| Type | Source | Sens |
| :--- | :--- | :--- |
| Commission de réservation | Écrite pour chaque commande payée de la réservation (acompte, solde, modification de prix) lorsque la commande est En cours (paiement à la livraison : Terminée), au profit du propriétaire du véhicule loué. Un crédit dont la commande cesse d'être payée passe **En attente** et n'est comptabilisé nulle part tant que vous ne le libérez pas | Crédit (+) |
| Remboursement | Écrit lorsque la commande est remboursée, en regard du crédit qu'il annule | Débit (−) |
| Versement | L'envoi d'un versement par l'administrateur écrit via `Ledger::debit()` | Débit (−) |
| Ajustement manuel | Écritures manuelles dans le registre côté administration (rares) | Les deux |

Le solde courant affiché sur le tableau de bord du vendeur est `SUM(credits) - SUM(debits)` sur le registre du vendeur.

## Utilisation en front-end

```shortcode
[rentiva_vendor_ledger]
```

Aucun attribut de code court — le code court lit les filtres dans la chaîne de requête de l'URL, ce qui permet de partager, de mettre en favori ou de lier chaque combinaison de filtres depuis un contrôle de pagination du vendeur :

| Paramètre de requête | Rôle |
| :--- | :--- |
| `paged` | Numéro de page (côté serveur, 1 par défaut) |
| Autres arguments de filtre | Type, plage de dates, ID de réservation — gérés dans `Ledger::query()` |

Le code court valide chaque paramètre de requête au moyen de fonctions utilitaires dédiées `get_query_int()` / `get_query_string()` ; le docblock indique « complex code court wrappers limiting inputs securely via GET processing. »

## Pagination

Côté serveur. La taille de page par défaut est de **15 entrées** par page ; `?paged=N` fait avancer. Le contrôle de pagination en bas de la grille affichée conserve tous les filtres d'URL actifs, de sorte que passer à la page 2 conserve la plage de dates ou le filtre de type que l'utilisateur avait appliqué sur la page 1.

## États vides

| État | Affichage |
| :--- | :--- |
| Vendeur sans aucune transaction | Texte indicatif « Aucune transaction pour l'instant » (par ex. vendeur tout juste inscrit) |
| Le filtre exclut toutes les lignes | « Aucune transaction ne correspond à ces filtres » avec un lien « Effacer les filtres » |
| Utilisateur non vendeur | Avis « Accès refusé. Seuls les vendeurs peuvent consulter le registre financier. » |
| Utilisateur déconnecté | Chaîne vide (silencieux) |

## Place dans l’espace vendeur

L’espace vendeur ne construit plus son écran financier à partir de ce code court : son onglet **Revenus et versements** comporte des cartes de solde, un formulaire de demande de versement, l'historique des versements avec justificatifs et les mouvements du compte, décrits dans [Gestion des vendeurs](/docs/vendor/vendor-management#vendor-panel). `[rentiva_vendor_ledger]` reste disponible sous forme de simple liste de transactions pour une page vendeur personnalisée.

L'équivalent côté client pour l'historique des transactions est `[rentiva_payment_history]` ([référence](./payment-history)), qui présente les paiements du client plutôt que les revenus du vendeur.

## Architecture associée

- **Service `Ledger`** (`MHMRentiva\Core\Financial\Ledger`) — la source de vérité unique pour les transactions des vendeurs. Toutes les écritures du registre passent par cette classe afin que le solde courant ne dérive jamais.
- **`CommissionBridge`** — écoute les événements de paiement, de finalisation et de remboursement de WooCommerce et écrit le crédit ainsi que les écritures de remboursement en sens inverse, afin que la piste d'audit reste bidirectionnelle.

## Voir aussi

- [Code court des réservations du vendeur](./vendor-bookings) — boîte de réception des réservations côté vendeur
- [Code court de l'historique des paiements du client](./payment-history) — l'équivalent côté client
- [Intégration des vendeurs](/docs/vendor/onboarding) — guide opérationnel
- [Documentation du registre des versements](/docs/vendor/payouts-ledger) — flux de versement côté administration + modèle comptable


## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 02.12.2026 | Pro 6.7.1 | La colonne État est traduite. |
| 01.12.2026 | Pro 6.7.0 | Commission écrite pour chaque commande payée au statut En cours ; crédits en attente ; le code court ne fait plus partie de l’espace vendeur. |
| 18.11.2026 | Pro 6.5.0 | Le crédit revient au propriétaire du véhicule loué ; les remboursements suivent le crédit d'origine ; sources corrigées. |
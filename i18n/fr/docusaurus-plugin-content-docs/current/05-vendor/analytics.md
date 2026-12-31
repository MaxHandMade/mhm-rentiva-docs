---
id: analytics
title: "Analyses des vendeurs"
sidebar_label: "Analyses"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
MHM Rentiva fournit aux vendeurs une Business Intelligence en temps réel. Ce document explique les calculs des cartes KPI, l’analyse des tendances et les stratégies d’agrégation des données au niveau de la base de données.
:::

# 📊 Système d’analyse et de reporting

La **source unique de vérité** pour les analyses financières est la table Ledger. Les analyses opérationnelles sont calculées dynamiquement en fonction des statuts de réservation.

---

## 🏗️ 1. Stratégie d’agrégation des données (`AnalyticsService`)

`AnalyticsService` opère sur la table Ledger à l’aide des filtres `status = 'cleared'` et `vendor_id`.

### Indicateurs financiers
- **Chiffre d’affaires net :** la somme des entrées `commission_credit` (positives) et `commission_refund` (négatives) sur une plage de dates donnée.
- **Valeur moyenne de réservation (ABV) :** le chiffre d’affaires net total divisé par le nombre de valeurs `booking_id` distinctes.

### Indicateurs opérationnels
- **Taux d’occupation :** `(Rented Days / Total Available Days) * 100`.
- **Taux d’annulation :** `(Cancelled Bookings / Total Requests) * 100`.

---

## 📉 2. Analyse de croissance et de tendance

Le système calcule les taux de croissance en comparant la plage de dates sélectionnée à la période équivalente précédente.

### Modèle de calcul
`Growth = ((Current Period - Previous Period) / Previous Period) * 100`

**Détails techniques :**
- **Fenêtre miroir :** si les 7 derniers jours sont sélectionnés, les 7 jours précédents (sans chevauchement) servent de référence.
- **Protection contre la division par zéro :** si le chiffre d’affaires de la période précédente est égal à 0, le taux de croissance renvoie `NULL` au lieu de `0%`. Cette valeur est masquée par « — » dans l’interface.

---

## 📈 3. Structure des données des sparklines

La méthode `get_sparkline_data()` est utilisée pour les graphiques de tendance du tableau de bord.

- **Remplissage rétroactif :** les dates sans activité, renvoyées vides par la base de données, sont automatiquement complétées par `0.0` côté PHP.
- **Normalisation UTC :** tous les regroupements par date utilisent la fonction MySQL `DATE()` sur l’UTC afin d’éviter les décalages de fuseau horaire.

---

## ⚡ 4. Performances et mise en cache (`MetricCacheManager`)

Les données d’analyse impliquent des requêtes SQL coûteuses ; un mécanisme de cache multicouche est donc utilisé.

| Couche | Durée | Invalidation |
|---|---|---|
| **Transients** | 15 minutes | Nouvelle réservation, confirmation de paiement ou changement de statut. |
| **Object Cache** | Par session | Aucune nouvelle requête lors du changement d’onglet du tableau de bord. |
| **Contournement** | — | Le cache est désactivé pour les recherches sur une plage de dates personnalisée. |

---

## ⚙️ 5. Référence de l’API technique

### Calcul du chiffre d’affaires
```php
// AnalyticsService::get_revenue_period($vendor_id, $from_ts, $to_ts)
// PostgreSQL/MySQL compatible UTC normalization.
```

### Performances par véhicule
```php
// AnalyticsService::get_vehicle_performance($vehicle_id, $from_ts, $to_ts)
// Returns occupancy and revenue report for a specific vehicle.
```

## Résumé de la section
- Seules les entrées `cleared` du registre servent de base aux rapports financiers ; les crédits `pending` ou `held` (la commande a cessé d’être payée) ne sont pas comptabilisés.
- Les taux de croissance sont calculés à l’aide d’un algorithme de décalage temporel linéaire.
- `MetricCacheManager` réduit au minimum la charge de la base de données.

## Historique des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Documentation des analyses basées sur le registre et des formules de croissance. |

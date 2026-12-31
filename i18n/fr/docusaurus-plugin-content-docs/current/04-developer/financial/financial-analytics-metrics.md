---
id: financial-analytics-metrics
title: "Métriques financières et analytiques"
sidebar_label: "Métriques analytiques"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit la logique et les sources de données à l’origine des métriques financières et opérationnelles calculées par `AnalyticsService`.
:::

# 📊 Analyses et métriques financières

MHM Rentiva utilise exclusivement la table `mhmrentiva_ledger` comme **source unique de vérité** pour les métriques financières. Les métriques opérationnelles (taux d’occupation, etc.) sont combinées avec les métadonnées des réservations.

## 🛠️ Principes fondamentaux

- **Vérité issue du registre uniquement :** les calculs de chiffre d’affaires proviennent toujours de la table Ledger, jamais de la table des commandes.
- **Normalisation UTC :** toutes les fenêtres temporelles sont normalisées en UTC et utilisent des périodes sans chevauchement.
- **Assainissement :** les requêtes de métriques incluent toujours les filtres `status = 'cleared'` et `type IN ('commission_credit', 'commission_refund')`.

---

## 📈 Métriques financières

Principaux indicateurs financiers calculés par le système :

| Métrique | Méthode | Logique de calcul |
| :--- | :--- | :--- |
| **Chiffre d’affaires net** | `get_revenue_period()` | `Sum(commission_credit) - Sum(commission_refund)` |
| **Taux de croissance** | `get_growth_rate()` | `((Current - Previous) / Previous) * 100` |
| **Réservation moyenne** | `get_avg_booking_value()` | `Total_Net / Unique_Booking_Count` |
| **Sparkline** | `get_sparkline_data()` | Points de solde normalisés sur une base quotidienne. |

---

## ⚙️ Métriques opérationnelles

Métriques utilisées pour l’analyse des performances par véhicule et par vendeur :

### 1. Taux d’occupation
Calculé via la méthode `get_vehicle_performance()`. Il s’agit du rapport entre le nombre de jours pendant lesquels le véhicule a été réservé (completed, confirmed, in_progress) et le nombre total de jours de la fenêtre temporelle indiquée.

### 2. Taux d’annulation
Le pourcentage d’enregistrements `cancelled` et `refunded` parmi l’ensemble des réservations.

---

## 🔄 Flux de calcul des métriques

```mermaid
graph TD
    A[Ledger Filters: cleared + audited] --> B[get_revenue_period]
    B --> C[get_growth_rate]
    B --> D[get_sparkline_data]
    C --> E[Dashboard KPI: Revenue, Growth, Sparkline]
    D --> E
    
    F[Booking Meta: active_dates] --> G[get_vehicle_performance]
    G --> H[Occupancy vs Cancellation Rate]
```

---

## 🛡️ Détails essentiels

- **NULL ou 0.0 :** dans `get_growth_rate()`, si la période précédente ne contient aucune donnée, le résultat renvoie `NULL`. Cela permet de distinguer « aucune variation » (0.0) de « données insuffisantes » (NULL) dans les rapports financiers.
- **Remplissage des sparklines :** pour les jours sans activité, le système insère automatiquement `0.0` afin que les graphiques ne présentent aucune discontinuité.
- **Arrondi bancaire sûr :** `PHP_ROUND_HALF_UP` est utilisé pour tous les calculs de pourcentage afin de préserver la précision financière.

## Résumé de la section
- Les métriques financières reposent uniquement sur la table **Ledger**.
- Les métriques opérationnelles sont protégées par des contrôles de fenêtre temporelle (intersection de fenêtres).
- Toutes les données sont produites en UTC et de manière cohérente (idempotente).

## Historique des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Page mise à jour pour refléter la structure des métriques Ledger et opérationnelles d’AnalyticsService. |

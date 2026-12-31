---
id: trend-service-and-metrics
title: "TrendService et infrastructure des métriques"
sidebar_label: "TrendService et métriques"
sidebar_position: 14
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour connaître la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page explique comment sont calculés les taux de croissance, les données de tendance et les métriques périodiques affichés sur le tableau de bord. `TrendService` joue le rôle d’« intelligence analytique » du système.
:::

# 📈 TrendService et infrastructure des métriques

`TrendService` est un moteur central qui analyse des métriques dynamiques (réservations, messages, prises en charge, etc.) sur des fenêtres temporelles précises.

---

## 🏗️ Architecture

Le système fournit une structure de métriques extensible :
1.  **MetricRegistry :** chaque métrique (par exemple `total_bookings`) est enregistrée dans le système sous la forme d’une classe contenant sa propre logique de calcul.
2.  **TrendService :** utilise les métriques enregistrées pour comparer « la semaine dernière » et « cette semaine ».
3.  **TrendMath :** convertit les résultats de la comparaison en croissance en pourcentage (%) et en information de direction (hausse/baisse).

---

## 🔄 Flux de calcul des métriques

```mermaid
graph LR
    A[Dashboard Request] --> B[TrendService::get_trend]
    B --> C{Cache Check?}
    C -- Hit --> D[Return Cached Data]
    C -- Miss --> E[MetricRegistry::get]
    
    E --> F[7-Day Window: Current]
    E --> G[14-7 Day Window: Previous]
    
    F & G --> H[TrendMath::calculate]
    H --> I[Growth % & Direction]
    I --> J[JSON Response]
```

---

## ⏱️ Fenêtres temporelles (fenêtrage)

`TrendService` utilise deux fenêtres de **7 jours** pour l’analyse comparative :
-   **Période actuelle :** les 7 derniers jours (aujourd’hui inclus).
-   **Période précédente :** les 7 jours qui précèdent (d’il y a 14 jours à il y a 7 jours).

Cela fournit aux utilisateurs des données telles que « X % de croissance/baisse par rapport à la semaine dernière ».

---

## 📋 Types de métriques disponibles

| Clé de métrique | Contexte | Description |
| :--- | :--- | :--- |
| `total_bookings` | `customer` | Nombre total de réservations de l’utilisateur et nombre sur la période récente. |
| `upcoming_pickups`| `customer` | Nombre de prises en charge de véhicules dans les 7 prochains jours. |
| `unread_messages` | `customer` | Tendance des messages non lus reçus des vendeurs. |
| `net_revenue` | `vendor` | Tendance de croissance des revenus du vendeur (basée sur le registre comptable). |

---

## ⚡ Performances et mise en cache

Les calculs de métriques peuvent générer une charge `WP_Query` sur les bases de données volumineuses. Grâce à `MetricCacheManager` :
-   Les tendances calculées sont stockées sous forme de transients pendant **1 heure**.
-   Les clés de cache reposent sur `context`, `metric` et `subject_id` (ID ou e-mail de l’utilisateur).
-   Lorsqu’une nouvelle réservation ou un nouveau message arrive, le cache concerné est automatiquement invalidé.

## Résumé de la section
-   Les tendances reposent toujours sur une **comparaison sur 7 jours**.
-   De nouveaux types de métriques peuvent être ajoutés facilement via `MetricRegistry`.
-   Toutes les données sont servies par une **couche de cache** virtualisée.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page entièrement réécrite pour refléter l’architecture TrendService et MetricRegistry. |

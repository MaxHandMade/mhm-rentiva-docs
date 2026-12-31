---
id: dashboard-widgets
title: "Architecture des widgets du tableau de bord (interface et analyses)"
sidebar_label: "Widgets du tableau de bord"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit l’architecture des cartes KPI, des widgets et des composants d’analyse utilisés à la fois dans le panneau d’administration WordPress et dans les tableaux de bord utilisateur du front-end.
:::

# Architecture des widgets du tableau de bord

Dans la documentation de MHM Rentiva, « Widget » désigne des blocs d’interface indépendants qui visualisent des données et proposent des interactions. Ces blocs fonctionnent sur deux couches principales : **Front-end (Elementor)** et **Administration (Custom List Tables)**.

---

## 1. Couche des widgets front-end (Elementor)

Tous les composants visuels des panneaux front-end (Client/Vendeur) sont gérés par la classe `ElementorIntegration`.

### Widgets KPI principaux
Toutes les cartes KPI récupèrent leurs données de manière asynchrone via `TrendService` :
- **Widget Mes réservations :** affiche le nombre de réservations actives et les tendances de croissance.
- **Widget Historique des paiements :** présente les gains du vendeur et l’historique de ses paiements sous forme de tableau.
- **Widget Mes messages :** reflète en temps réel le nombre de messages non lus.

---

## 2. Couche des widgets d’administration

Les widgets du panneau d’administration sont gérés par les classes `DashboardPage.php`, `Reports.php`, `Messages.php` et `RevenueReport.php`.

### Widget Statistiques (Stats)
- **Design :** grille 2×2 avec icônes et couleurs via du CSS en ligne.
- **Cache :** préfixe de clé de cache `mhmrentiva_dashboard_stats` (corrigé en v4.23.0 ; ancien préfixe incorrect : `mhm_dashboard_stats`).
- **Fichier :** `Reports.php`

### Graphique des revenus
- **Format de date :** dates localisées via `date_i18n(get_option('date_format'))`.
- **Jeu de données des annulations :** les réservations annulées sont affichées séparément avec une ligne rouge en pointillés.
- **Fuseau horaire :** utilise `wp_date('Y-m-01')` au lieu de `gmdate('Y-m-01')` (pour les dates des revenus mensuels).
- **Fichiers :** `RevenueReport.php` + `reports-charts.js`

### Opérations à venir
- **Affichage de l’heure :** `start_date + start_time` sont combinés et affichés (ancien bug de l’heure 00:00 corrigé).
- **ID affiché :** l’ID de commande WC est affiché via `mhmrentiva_get_display_id()` avec un lien cliquable.
- **Fichier :** `Reports.php`

### Réservations récentes
- **Affichage de l’ID :** compatibilité avec l’ID de commande WC via `mhmrentiva_get_display_id()`.
- **Fichiers :** `recent-bookings.php` + `transfer-widget.php`

### Widget Messages
- **Design :** CSS en ligne autonome, badge de messages non lus, initiales en avatar et format « il y a… ».
- **Fichier :** `Messages.php`

### Fenêtre contextuelle du calendrier
- **Affichage de l’heure :** champs `_mhmrentiva_start_time`/`_mhmrentiva_end_time` via `get_post_meta()` (au lieu d’un SQL JOIN).
- **Fichier :** `BookingColumns.php`

### Tableau de liste des versements (`PayoutListTable.php`)
Le tableau central des opérations financières, qui contient :
- **Colonnes d’analyse :** solde actuel, montant demandé et statut de la transaction.
- **Actions groupées :** approbation groupée des paiements en attente en un clic.
- **Compatibilité bancaire :** met à jour en temps réel les statuts des transactions (Confirmé / Échoué) depuis la couche Processor.

---

## 3. Contrôle d’accès aux widgets Lite / Pro

Aucun widget du tableau de bord d’administration n’est réservé à la version Pro :

| Widget | Accès | Garde |
|---|---|---|
| Widget Statistiques | Lite + Pro | — |
| Réservations récentes | Lite + Pro | — |
| Graphique des revenus | Lite + Pro | — |
| Opérations à venir | Lite + Pro | — |
| Actions rapides Pro (Rapports, Vendeurs, Messages, Export) | Pro | chacune selon sa propre fonctionnalité de licence, via le filtre `mhmrentiva_dashboard_quick_actions` |

---

## 4. Gestion du fuseau horaire et des dates

Depuis la v4.23.0, tous les widgets du tableau de bord utilisent le fuseau horaire de WordPress :

| Précédent (incorrect) | Actuel (correct) | Description |
|---|---|---|
| `time()` | `current_time('timestamp')` | Calculs de compte à rebours |
| `strtotime('today')` | `strtotime(wp_date('Y-m-d'))` | Début de journée |
| `gmdate('Y-m-01')` | `wp_date('Y-m-01')` | Dates des revenus mensuels |

**Fichiers :** `DashboardPage.php`, `upcoming-operations.php`, `Reports.php`

---

## 5. Synchronisation des statuts

Les appels `update_post_meta` ne déclenchent pas le hook `save_post`. Des hooks supplémentaires ont été ajoutés pour que le tableau de bord reflète correctement les statuts :
- `updated_post_meta` — lorsqu’une méta existante change
- `added_post_meta` — lorsqu’une nouvelle méta est ajoutée

**Fichier :** `DashboardPage.php`

---

## 6. Intégration WooCommerce

- **Image du véhicule dans les e-mails :** le filtre `woocommerce_order_item_thumbnail` ajoute une image du véhicule aux e-mails de commande WC.
- **Fichier :** `WooCommerceBridge.php`

---

## 7. Flux de données et performances

Les widgets utilisent une couche de **cache de niveau 1 (Tier-1 Cache)** pour réduire au minimum la charge de la base de données :

```mermaid
graph TD
    A[Widget Render] --> B{Cache Hit?}
    B -- Yes --> C[Fast Render]
    B -- No --> D[TrendService::get_trend]
    D --> E[WP_Query / Ledger Sum]
    E --> F[Save to Cache - 1 Hour]
    F --> C
```

---

## 8. Règles de sécurité

- **Isolation des données :** un vendeur ne peut voir que ses propres données (correspondance `post_author`).
- **Vérification des capacités :** le bouton d’approbation groupée sur `PayoutListTable` n’est visible que pour les utilisateurs disposant de la capacité `mhmrentiva_approve_payout`.
- **Sécurité par nonce :** toutes les requêtes AJAX effectuées via les widgets Elementor sont vérifiées avec la clé de nonce `mhmrentiva_elementor`.

## Résumé de la section
- Les widgets front-end sont basés sur **Elementor** et utilisent `TrendService`.
- Les widgets d’administration sont gérés par les classes `DashboardPage`, `Reports`, `Messages` et `RevenueReport`.
- Le graphique des revenus et les opérations à venir fonctionnent dans la version Lite ; la version Pro ajoute uniquement des raccourcis d’actions rapides vers ses propres écrans.
- Tous les widgets utilisent le fuseau horaire de WordPress (`current_time`, `wp_date`).
- Préfixe de clé de cache : `mhmrentiva_dashboard_stats`.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 09.11.2026 | 6.3.1 | Correction : le graphique des revenus et les opérations à venir ne sont pas réservés à la version Pro ; la ligne invérifiable du widget Messages a été supprimée et les actions rapides de la version Pro ont été ajoutées. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 27.03.2026 | 4.23.0 | 12 correctifs des widgets du tableau de bord documentés : fuseau horaire, synchronisation des statuts, heure du calendrier, compatibilité des ID, image dans les e-mails WC, design des messages, graphique des revenus, cache des statistiques, restriction Lite/Pro. |
| 19.03.2026 | 4.21.2 | Page mise à jour pour refléter l’intégration Elementor et la structure KPI de TrendService. |

---
id: reports
title: "Rapports"
sidebar_position: 11
slug: /features-usage/reports
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installée en plus de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Les rapports transforment vos réservations en chiffres et en graphiques. Ouvrez-les depuis **MHM Rentiva > Rapports**. L’écran comporte cinq onglets (Vue d’ensemble, Chiffre d’affaires, Réservations, Véhicules, Clients) et un seul contrôle **Période** qui s’applique à tous.

:::caution Différence Lite / Pro
L’écran **Rapports** est fourni avec MHM Rentiva Pro et s’ouvre lorsque votre licence inclut la fonctionnalité de rapports avancés. Lite ne dispose pas d’écran Rapports ; le tableau de bord de Lite possède ses propres cartes de statistiques, son graphique de chiffre d’affaires et ses opérations à venir.
:::

:::info Les chiffres peuvent différer de la version 6.6.0
Plusieurs chiffres sont désormais calculés différemment (voir [Comment chaque chiffre est calculé](#how-figures-are-computed)). Pour une même période, la moyenne quotidienne, le taux d’occupation moyen, les jours loués, le chiffre d’affaires par véhicule et les nouveaux clients peuvent différer de ce qu’affichait la version 6.6.0. Ce sont les nouveaux chiffres qui sont corrects.
:::

---

## La période

Le contrôle **Période** se trouve à côté des onglets. Choisissez **7 derniers jours**, **30 derniers jours**, **90 derniers jours**, **Cette année** ou **Plage personnalisée…** (sélectionnez **De** et **À**, puis cliquez sur **Appliquer**). L’écran s’ouvre sur les 90 derniers jours.

- Une période est une suite de jours calendaires de votre site, **le premier et le dernier jour étant tous deux inclus**.
- L’onglet et la période choisis sont conservés dans l’adresse de la page : vous pouvez donc ajouter une vue à vos favoris ou partager son lien.
- La première carte de la plupart des onglets affiche l’évolution par rapport à la **période précédente** : la période de même durée qui la précède immédiatement. Si rien n’a été comptabilisé comme chiffre d’affaires pendant cette période antérieure, la carte indique qu’il n’y a rien à comparer au lieu d’afficher un pourcentage.
- Si aucune réservation n’a été effectuée pendant la période, la Vue d’ensemble l’indique, précise la date de la première réservation et propose **Revenir aux 90 derniers jours**.

## Les onglets

- **Vue d’ensemble :** cartes Chiffre d’affaires, Réservations (avec le nombre de réservations terminées et annulées), Taux d’occupation moyen et Clients ; chiffre d’affaires mensuel, statut des réservations, les cinq véhicules les plus rentables et chiffre d’affaires par mode de paiement. Des liens mènent au rapport complet de chaque partie.
- **Chiffre d’affaires :** cartes Chiffre d’affaires total, Moyenne quotidienne, Par réservation et Annulé. Un graphique du chiffre d’affaires que vous pouvez regrouper par **Jour**, **Semaine** ou **Mois**, le chiffre d’affaires par mode de paiement (avec la part de chaque mode) et un tableau du chiffre d’affaires annulé par jour.
- **Réservations :** cartes Réservations, Taux d’annulation, Location moyenne et En attente d’approbation ; réservations par statut (chaque nombre ouvre les réservations ayant ce statut), par jour de la semaine et par heure de la journée.
- **Véhicules :** cartes Véhicules, Taux d’occupation moyen, Chiffre d’affaires par véhicule rentable et Le plus rentable ; un tableau des véhicules triable et consultable par recherche (filtre par catégorie ; réservations, jours loués, occupation, chiffre d’affaires) et un tableau par catégorie.
- **Clients :** cartes Clients, Ont reloué, Dépense moyenne et Nouveaux clients ; les clients ayant le plus dépensé, deux groupes selon la dépense et un récapitulatif Nouveaux / Ont reloué. L’écran n’affiche que les noms des clients : les adresses e-mail ne sont plus envoyées au navigateur et la route REST des rapports ne les renvoie pas.

![Rapports, onglet Vue d’ensemble](/img/docs/screens/reports-overview.webp)

*Rapports > Vue d’ensemble : contrôle de période, cartes récapitulatives et graphiques*

![Rapports, onglet Chiffre d’affaires](/img/docs/screens/reports-revenue.webp)

*Rapports > Chiffre d’affaires : moyenne quotidienne, chiffre d’affaires par réservation, chiffre d’affaires annulé et tableau des modes de paiement*

### Graphiques et tableaux

Chaque graphique dispose d’un résumé textuel pour les lecteurs d’écran, et le lien **Afficher sous forme de tableau** situé en dessous présente les mêmes chiffres sous forme de tableau.

![Rapports, onglet Véhicules](/img/docs/screens/reports-vehicles-table.webp)

*Rapports > Véhicules : le tableau des véhicules avec les réservations, les jours loués, l’occupation et le chiffre d’affaires*

---

## Comment chaque chiffre est calculé {#how-figures-are-computed}

Définitions courtes, telles que l’extension les calcule désormais.

**Ce qui compte comme chiffre d’affaires :** le prix total des réservations ayant le statut **Confirmée** ou **Terminée**. Les réservations annulées, remboursées, en attente et impayées ne constituent pas du chiffre d’affaires. Le chiffre d’affaires est rattaché au jour où la **réservation a été effectuée**, et non au jour de la prise en charge.

| Chiffre | Définition |
| :--- | :--- |
| **Chiffre d’affaires total** | La somme des réservations génératrices de chiffre d’affaires effectuées pendant la période. |
| **Moyenne quotidienne** | Le chiffre d’affaires total divisé par **tous les jours de la période**, y compris les jours sans chiffre d’affaires. (La version 6.6.0 ne divisait que par les jours ayant généré du chiffre d’affaires.) |
| **Par réservation** | Le chiffre d’affaires total divisé par le nombre de réservations génératrices de chiffre d’affaires. |
| **Annulé** | Le prix des réservations annulées effectuées pendant la période. Il n’est pas comptabilisé comme chiffre d’affaires. |
| **Mode de paiement** | Le mode enregistré sur la réservation. Une réservation confirmée sans moyen de paiement enregistré apparaît comme **Non renseigné**. |
| **Réservations** | Les réservations **effectuées** pendant la période, quel que soit leur statut. |
| **Taux d’annulation** | Les réservations annulées divisées par l’ensemble des réservations effectuées pendant la période. |
| **Location moyenne** | La durée moyenne, en jours, entre la prise en charge et la restitution. |
| **En attente d’approbation** | Les réservations en attente : elles attendent votre confirmation. |
| **Jours loués** (par véhicule) | Les jours de la période pendant lesquels une réservation en attente, confirmée, en cours ou terminée mobilise le véhicule. Un séjour est tronqué à la période et chaque jour entamé est compté : le **dernier jour de la période est donc compté**. Les réservations annulées et remboursées ne mobilisent pas de véhicule. |
| **Occupation** (par véhicule) | Les jours loués divisés par les jours de la période. |
| **Taux d’occupation moyen** | L’occupation moyenne de **tous les véhicules publiés**, y compris ceux qui n’ont jamais été loués pendant la période. (La version 6.6.0 les excluait.) |
| **Chiffre d’affaires par véhicule** | Le chiffre d’affaires des réservations effectuées pendant la période pour ce véhicule. Le total couvre tous les véhicules ; il ne s’arrête plus à 20. |
| **Chiffre d’affaires par véhicule rentable** | Le chiffre d’affaires des véhicules divisé par le nombre de véhicules ayant rapporté quelque chose pendant la période. |
| **Le plus rentable** | Le véhicule ayant généré le plus de chiffre d’affaires pendant la période. |
| **Clients** | Les clients, comptés par adresse e-mail, ayant effectué une réservation génératrice de chiffre d’affaires pendant la période. |
| **Ont reloué** | La part de ces clients ayant effectué **plus d’une** réservation génératrice de chiffre d’affaires pendant la période. |
| **Dépense moyenne** | La dépense totale divisée par le nombre de clients. Les réservations annulées ne constituent pas une dépense. |
| **Nouveaux clients** | Les clients dont la **toute première** réservation génératrice de chiffre d’affaires tombe dans la période. (La version 6.6.0 comptait aussi les clients récurrents.) Un même client peut être à la fois nouveau et avoir reloué. |
| **Groupes selon la dépense** | Les **Gros dépensiers** ont dépensé 5 000 ou plus pendant la période ; les **Habituels** ont dépensé de 1 000 jusqu’à 5 000. Les montants sont exprimés dans votre devise et sont fixes pour le moment. |

:::note Onglet Clients
Les totaux, les groupes et les nombres de nouveaux clients / clients ayant reloué couvrent tous les clients de la période (avant Pro 6.7.2, seulement les 100 ayant le plus dépensé). La liste affiche les 50 premiers.
:::

:::info Supprimé
Le chiffre « répartition régionale » était toujours vide. Il n’est plus affiché et il est supprimé des données du rapport dans la version 7.0.
:::

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGE : PANNEAUX DE RAPPORTS ET D’ANALYSE</strong><br/>
  <em>mhm-rentiva-reports-all-tabs</em>
</div>

---

### Résumé de la section
- Un seul contrôle **Période** pilote tous les onglets ; la première carte de la plupart des onglets établit une comparaison avec la période précédente.
- Le chiffre d’affaires correspond aux réservations Confirmées et Terminées, rattachées au jour où elles ont été effectuées.
- Les graphiques disposent d’un résumé pour les lecteurs d’écran et d’une forme tableau.

## Pour les développeurs

L’écran est une page React. Ses données proviennent de `GET /wp-json/mhm-rentiva/v1/reports` (paramètres `tab`, `start_date`, `end_date` ; `manage_options` obligatoire). Le bloc `kpis` de chaque onglet contient la valeur de chaque carte et le même chiffre pour la période `previous` (`null` lorsqu’il n’y a rien à comparer). La route ne renvoie pas les adresses e-mail des clients.

---

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Les nombres placés devant un nom (jours, réservations, véhicules) et le message de durée minimale utilisent les formes du singulier et du pluriel dans toutes les langues incluses. |
| 03.12.2026 | Pro 6.7.2 | Les chiffres de l’onglet Clients couvrent tous les clients de la période. |
| 01.12.2026 | Pro 6.7.0 | Rapports reconstruits : un seul contrôle de période, comparaison avec la période précédente, graphiques avec une forme tableau. Définition de chaque chiffre documentée ; moyenne quotidienne, taux d’occupation moyen, dernier jour, total du chiffre d’affaires par véhicule et nouveaux clients corrigés. |
| 09.11.2026 | 6.3.1 | Correction : la note Lite / Pro indique désormais ce qui est exact : l’écran Rapports est un module Pro ; le graphique de chiffre d’affaires et les opérations à venir du tableau de bord font partie de Lite. |
| 12.05.2026 | 4.49.0 | Correction de l’empilement vertical du filtre de dates sur mobile (point de rupture à 782px). |
| 11.05.2026 | 4.48.0 | Grille de statistiques sur 2 colonnes sur mobile. |
| 06.05.2026 | 4.37.x | Migration complète vers une SPA React avec Chart.js. 9 anciens fichiers PHP/JS supprimés. ReportsRestController + 5 composants d’onglets. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 27.03.2026 | 4.23.0 | Documentation de la restriction Lite/Pro (graphique de chiffre d’affaires + opérations à venir), de la grille 2x2 du widget de statistiques, des corrections de fuseau horaire (`wp_date`), du jeu de données des annulations et de la correction du préfixe de clé de cache. |
| 19.03.2026 | 4.21.2 | Page Rapports mise à jour d’après l’interface réelle, avec 5 onglets et tous les détails des graphiques. |
| 26.02.2026 | 4.21.0 | Version initiale créée. |
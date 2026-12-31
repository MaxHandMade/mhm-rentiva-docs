---
id: dashboard
title: "Tableau de bord"
sidebar_label: "Tableau de bord"
sidebar_position: 2
slug: /features-usage/dashboard
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Le tableau de bord vous donne une vue d’ensemble de votre activité : chiffres des réservations, montants encore dus, les sept prochains jours et des raccourcis rapides. Vous y accédez via **MHM Rentiva > Tableau de bord**. Le titre de la page indique « Tableau de bord », avec le sous-titre « MHM Rentiva · Vue d’ensemble ».

![Tableau de bord MHM Rentiva](/img/docs/screens/dashboard.webp)

Les notifications d’administration s’affichent sous le titre de la page, comme sur tous les écrans de MHM Rentiva. Les notifications propres à WordPress concernant les mises à jour, la maintenance et la version de PHP s’affichent également ici (elles étaient masquées avant la version 6.6.0). Lorsqu’un paiement en ligne du solde restant nécessite une décision (une dette impayée après la prise en charge, une préautorisation expirée, un paiement reçu après une annulation, etc.), une notification indique ici le nombre de réservations concernées et renvoie vers celles-ci ; consultez [Paiement du solde restant](../02-core-configuration/payments.md#remaining-payment). Sur un téléphone, les tableaux larges comme **Réservations récentes** défilent dans leur propre cadre au lieu d’élargir la page.

---

## 📊 Cartes récapitulatives

Quatre cartes se trouvent en haut de la page. Elles affichent les chiffres cumulés depuis le début, avec le chiffre du mois en cours et l’évolution par rapport au mois précédent :

- **Total des réservations :** toutes les réservations, à l’exception des réservations annulées et remboursées, avec le nombre du mois en cours.
- **Valeur des réservations :** le prix des réservations confirmées, en cours et terminées. Il s’agit du montant réservé, et non de l’argent encaissé ; les montants encore dus figurent dans le bloc **Paiements**.
- **Véhicules actifs :** les véhicules actuellement actifs, par rapport à votre nombre total de véhicules.
- **En location ce mois-ci :** le nombre de clients distincts ayant effectué une réservation ce mois-ci (les réservations annulées et remboursées ne sont pas comptabilisées).

:::info Modifié dans la version 6.4.0
Les réservations annulées et remboursées ne sont plus comptabilisées dans **Total des réservations**, dans le nombre du mois en cours ni dans **En location ce mois-ci** ; elles apparaissent dans le bloc **États des réservations**. La carte « Chiffre d’affaires total » s’intitule désormais **Valeur des réservations**, et le sélecteur « 30 derniers jours », qui ne fonctionnait pas, a été retiré en haut à droite.
:::

---

## 📈 Graphiques et listes

- **Valeur des nouvelles réservations (7 derniers jours) :** un graphique en barres du montant réservé par jour sur les sept derniers jours, avec le total sous **Cette semaine**. Les jours sont comptés selon la date de création de la réservation, et non selon la date de location. Les nombres de l’axe du graphique suivent la langue de l’administration.
- **Réservations récentes :** les dernières réservations, les plus récemment créées en premier, avec les colonnes Véhicule, Client, Date, Montant et État, ainsi qu’une pagination **← Précédent / Suivant →**.
- **Opérations à venir :** les locations (véhicule, immatriculation, dates de prise en charge → restitution, client et état) et les transferts (Pro) qui débutent dans les 7 prochains jours (« Aucune opération prévue dans les 7 prochains jours. » lorsqu’il n’y en a aucune).
- **États des réservations :** le nombre de réservations dans chaque état, y compris les réservations annulées et remboursées.
- **Paiements :** deux chiffres.
  - **Paiement en attente :** ce que les réservations doivent encore, calculé de la même façon que dans la colonne **Paiement** de la liste des réservations : le solde restant après un acompte, les réservations qui n’ont pas du tout été payées (y compris les réservations hors ligne) et les réservations en attente de paiement. Les réservations annulées, remboursées et entièrement payées ne doivent rien.
  - **Acompte (retenu) :** les acomptes des réservations confirmées et en cours qui ont été réglées par un acompte.

---

## ⚡ Actions rapides

Raccourcis vers **Ajouter une réservation**, **Toutes les réservations**, **Ajouter un véhicule**, **Tous les véhicules**, **Réglages**, **Clients** et **Services supplémentaires** (depuis la version 6.6.0, ce dernier ouvre l’écran des services supplémentaires). MHM Rentiva Pro ajoute des raccourcis vers ses propres écrans (Rapports, Vendeurs, Messages, Exportation) ; chacun n’apparaît que si votre licence inclut la fonctionnalité correspondante.

---

## Lite et Pro

Tous les blocs du tableau de bord fonctionnent dans la version Lite. Aucun bloc n’est réservé à la version Pro.

---

### Résumé de la section
- Les cartes et les blocs comptabilisent ce qui a été **réservé** ; **Paiement en attente** indique ce qui reste dû.
- Les réservations annulées et remboursées sont exclues des totaux et affichées sous **États des réservations**.
- Le tableau de bord est le premier écran que vous voyez après l’installation de l’extension.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 14.12.2026 | 6.6.0 | Les notifications WordPress de mise à jour, de maintenance et de PHP s’affichent sur les écrans de l’extension ; le raccourci Services supplémentaires ouvre l’écran des services supplémentaires. |
| 02.12.2026 | 6.5.1 | L’axe numérique du graphique suit la langue de l’administration. |
| 01.12.2026 | 6.5.0 | Notifications sous le titre, notifications de paiement du solde restant, mise en page sur téléphone. |
| 18.11.2026 | 6.4.0 | Tableau de bord réécrit pour l’écran actuel : carte Valeur des réservations, réservations annulées non comptabilisées, Paiement en attente inclut les soldes après acompte et les réservations hors ligne impayées, réservations les plus récemment créées en premier, sélecteur « 30 derniers jours » retiré. |
| 09.11.2026 | 6.3.1 | Correction : le graphique du chiffre d’affaires et les Opérations à venir ne sont pas réservés à Pro ; tous les widgets du tableau de bord fonctionnent dans la version Lite. Les raccourcis d’actions rapides de Pro sont mentionnés. |
| 10.05.2026 | 4.36.0 | Migration complète vers une SPA React. Anciens widgets PHP supprimés. |
| 19.03.2026 | 4.6.3 | Guide du tableau de bord mis à jour avec les indicateurs réels de l’interface. |

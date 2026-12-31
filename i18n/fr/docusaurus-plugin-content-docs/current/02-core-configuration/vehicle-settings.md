---
id: vehicle-settings
title: "Réglages des véhicules"
sidebar_label: "Réglages des véhicules"
sidebar_position: 6
slug: /core-configuration/vehicle-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La page Réglages des véhicules est le centre de contrôle où vous définissez à la fois la structure des données (transmission, type de carburant, numéro d'immatriculation, etc.) et le format de présentation des véhicules de votre flotte. Elle se gère via deux onglets principaux, depuis le menu **MHM Rentiva > Réglages des véhicules**.

---

## 1. Définitions des champs

Dans cet onglet, vous déterminez quels champs de données sont actifs pour chaque fiche véhicule et chaque page de détail, et lesquels sont obligatoires.

### 🏠 Détails du véhicule
Gérez les données techniques affichées sur les fiches véhicules et les pages de détail :
- **Détails de base :** prix journalier, immatriculation, modèle, année du modèle, marque, acompte et statut de disponibilité.
- **Caractéristiques et détails personnalisés :** kilométrage, nombre de places, type de transmission, cylindrée, couleur, nombre de portes et type de carburant.

### ⚙️ Caractéristiques du véhicule
Sélectionnez les équipements de confort dont les véhicules sont dotés (climatisation, ABS, direction assistée, Bluetooth, etc.) et ajoutez des caractéristiques personnalisées.

### 🎒 Équipements du véhicule
Gérez les accessoires physiques disponibles dans le véhicule (roue de secours, trousse de premiers secours, traceur GPS, etc.).

### ➕ Ajout de champs personnalisés
Vous souhaitez ajouter un champ qui n'est pas prédéfini dans le système ? Saisissez le libellé souhaité dans le champ « Nom de la caractéristique personnalisée », sélectionnez le type de données (Texte, Nombre, etc.) et créez vos propres champs techniques.

---

### 🖼️ IMAGE : DÉFINITIONS DES CHAMPS DES VÉHICULES
*(Capture d'écran de l'onglet MHM Rentiva > Réglages des véhicules > Définitions des champs)*

---

## 2. Options d'affichage

Cet onglet contrôle la mise en page et la visibilité des champs que vous avez définis dans l'interface publique (côté utilisateur).

### 🔄 Éléments visibles des fiches et ordre d'affichage
- **Glisser-déposer :** déterminez quelles informations apparaissent en premier sur les fiches véhicules (page de liste) en faisant glisser et en déposant les éléments.
- **Masquer :** retirez les éléments indésirables de la liste « Éléments visibles » en cliquant sur le bouton `x` situé à côté.

### 🌟 Caractéristiques mises en avant
Sur les pages de détail des véhicules, indépendamment du tableau des caractéristiques techniques, gérez l'ordre et la présence des caractéristiques mises en avant en haut de page (champs avec icônes en surbrillance).

### 📊 Réglages du tableau comparatif
Lorsqu'un utilisateur utilise la fonctionnalité de comparaison de véhicules, sélectionnez individuellement les détails, caractéristiques ou équipements comparés dans le tableau.

---

### 🖼️ IMAGE : RÉGLAGES D'AFFICHAGE ET D'ORDRE
*(Capture d'écran de l'onglet MHM Rentiva > Réglages des véhicules > Options d'affichage)*

---

## 💡 Notes techniques et recommandations

:::important Sécurité des données
Si vous désactivez un champ dans « Définitions des champs », les données que vous avez saisies précédemment pour ce champ ne sont **pas supprimées** : elles sont simplement masquées aux utilisateurs. Les données réapparaissent lorsque vous réactivez le champ.
:::

- **Ordre d'affichage :** l'ordre défini par glisser-déposer s'applique aux tableaux de véhicules, aux vues en liste et aux listes de la page « Mon compte ».
- **Icônes :** le système attribue automatiquement les icônes appropriées aux caractéristiques et équipements standard.

### Résumé de la section
- **Définitions des champs :** détermine quelles données sont collectées.
- **Options d'affichage :** détermine comment et dans quel ordre les données sont présentées.
- **Champs personnalisés :** permet d'ajouter un nombre illimité de détails techniques.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout détaillé des définitions des champs et des options d'affichage. |
| 26.02.2026 | 4.21.0 | Création de la version initiale. |

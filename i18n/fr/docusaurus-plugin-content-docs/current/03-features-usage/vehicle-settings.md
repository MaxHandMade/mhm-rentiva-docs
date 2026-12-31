---
id: vehicle-settings-usage
title: "Réglages globaux des véhicules"
sidebar_label: "Réglages des véhicules"
sidebar_position: 5
slug: /features-usage/vehicle-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Les réglages globaux des véhicules vous permettent de gérer les comportements communs à tous les véhicules du système, les champs de données affichés et les listes d’équipements. Vous y accédez via **MHM Rentiva > Réglages des véhicules**.

---

## Définitions des champs

Cet onglet est le point de gestion central de tous les champs de données qui constituent l’identité technique d’un véhicule.

### 1. Détails du véhicule
Utilisez le bouton « Modifier les noms » pour localiser ou renommer les champs prédéfinis tels que **Prix journalier, Année du modèle, Immatriculation, Marque, Modèle, Acompte**.
- **Ajouter un détail personnalisé :** ajoutez de nouveaux champs de données au format Texte ou Nombre en plus des champs standard (par ex. « Historique des sinistres », « Type d’assurance »).

### 2. Caractéristiques du véhicule
Équipements de confort et de sécurité tels que la climatisation, l’ABS et le Bluetooth. Ajoutez de nouveaux équipements à votre liste depuis le champ « Nom de l’équipement personnalisé ».

### 3. Équipements du véhicule
Les équipements physiques tels que la roue de secours et la trousse de premiers secours sont définis ici.

---

## Options d’affichage

Depuis cet onglet, contrôlez où et comment les champs que vous avez définis apparaissent sur le front-end.

### Éléments visibles sur la carte (glisser-déposer)
Déterminez par glisser-déposer quelles données techniques sont affichées sur les cartes de liste des véhicules (Grille/Liste) dans les résultats de recherche.
- **Tri :** faites glisser les éléments vers le haut ou vers le bas pour modifier l’ordre de priorité (par ex. d’abord le type de carburant, puis la transmission).
- **Masquage :** déposez un élément dans la colonne de droite (Éléments disponibles) pour le rendre inactif et le masquer de la carte.

### Caractéristiques mises en avant dans les détails du véhicule
En haut de la page du véhicule, sélectionnez les 4 à 5 caractéristiques les plus importantes (par ex. nombre de places, transmission, climatisation) que vous souhaitez que le client voie au premier coup d’œil.

### Réglages du tableau de comparaison des véhicules
Lorsque les clients comparent plusieurs véhicules, utilisez la liste de cases à cocher pour choisir quels détails, caractéristiques et équipements apparaissent dans le tableau de comparaison.
- **Actions groupées :** utilisez « Tout sélectionner » pour inclure tous les équipements dans le tableau de comparaison.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGE : OPTIONS D’AFFICHAGE ET RÉGLAGES DES CARTES</strong><br/>
  <em>mhm-rentiva-display-options-drag-drop</em>
</div>

---

### Résumé de la section
- Structurez votre base de données avec les **Définitions des champs**.
- Optimisez le design et l’expérience utilisateur avec les **Options d’affichage**.
- Personnalisez les vues en liste sans écrire de code grâce à l’interface **glisser-déposer**.

### Historique des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 19.03.2026 | 4.21.2 | Options d’affichage et réglages de glisser-déposer détaillés d’après l’interface réelle. |
| 26.02.2026 | 4.21.0 | Version initiale créée. |

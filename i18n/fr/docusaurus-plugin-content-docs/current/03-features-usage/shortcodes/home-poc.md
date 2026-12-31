---
title: "Code court expérimental POC"
description: "Guide d’utilisation et référence technique du module Code court expérimental POC."
sidebar_position: 11
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Code court expérimental POC sous forme de référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Code court expérimental POC

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Code court expérimental POC est conçu pour gérer et présenter aux visiteurs les processus d’**assistance** sur la plateforme MHM Rentiva.

## Utilisation

:::tip IMAGE BIENTÔT DISPONIBLE
Une capture d’écran montrant l’apparence côté front-end (côté visiteur) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_home_poc]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Experimental POC Code court »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| - | - | Ce code court n’accepte aucun paramètre. |


## Fonctionnalités

### 📱 Design adaptatif
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes de base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-home-poc-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Code court expérimental POC a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |

---
title: "Formulaire de candidature vendeur"
description: "Guide d’utilisation et référence technique du module Formulaire de candidature vendeur."
sidebar_position: 24
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit le module Formulaire de candidature vendeur comme référence standard, en couvrant à la fois les aspects techniques et opérationnels.
:::

# 🚗 Formulaire de candidature vendeur

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Formulaire de candidature vendeur est conçu pour gérer et présenter aux visiteurs les processus d’intégration des **vendeurs** sur la plateforme MHM Rentiva.

## Utilisation

:::tip IMAGE À VENIR
Une capture d’écran montrant l’apparence côté front-end (visible par les visiteurs) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à une page ou un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_vendor_apply]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Formulaire de candidature vendeur »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| - | - | Ce code court n’accepte aucun paramètre. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes de base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

### 📜 Contrat vendeur

Lorsque **Exiger le contrat vendeur** est activé (**Réglages → Place de marché des vendeurs → Contrat vendeur**), le formulaire affiche le texte du contrat et une case de consentement obligatoire ; la candidature ne peut pas être envoyée sans elle. Si le texte est vide, un modèle intégré est affiché à la place. Il s’agit d’un point de départ, et non d’un conseil juridique : relisez-le et adaptez-le à votre activité et à la législation locale. Le texte accepte `# Heading`, `**bold**`, `- list item` et `---`. Consultez [Intégration des vendeurs](/docs/vendor/onboarding).

### 📝 Sections et états du formulaire

Le formulaire comporte les sections **Informations personnelles** (le nom et l’adresse e-mail proviennent du compte ; le téléphone et la ville sont demandés), **Informations financières** (**Nom du titulaire du compte**, **IBAN**, et facultativement **Centre des impôts** et **Numéro fiscal**), **À propos de vous** (**Courte biographie**), **Documents obligatoires** et, lorsque le contrat est activé, **Contrat vendeur**. L’IBAN est vérifié lors de l’envoi du formulaire. Le même formulaire s’ouvre dans l’onglet **Devenir vendeur** de Mon compte.

Ce qu’un visiteur voit à la place du formulaire : une invitation à se connecter (s’il n’est pas connecté) ; *Your application is under review.* après l’envoi ; *You are already a vendor on this site.* avec **Accéder à l’espace vendeur** ; *Your vendor account is suspended.* ; un avis indiquant que les nouvelles candidatures sont fermées ; et, pour un compte que vous avez annulé et exclu, *This account cannot apply to become a vendor.* avec **Parcourir les véhicules** et **Écrire à l’administration**. Consultez [Intégration des vendeurs](/docs/vendor/onboarding).

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-vendor-apply-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Formulaire de candidature vendeur a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Historique des modifications
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Documentation des sections du formulaire et des états affichés au visiteur. |
| 18.11.2026 | Pro 6.5.0 | Documentation de l’affichage du contrat vendeur dans le formulaire, avec le modèle intégré en cas de texte vide. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |

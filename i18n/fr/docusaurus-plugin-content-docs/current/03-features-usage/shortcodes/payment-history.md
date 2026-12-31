---
title: "Paiements du compte"
description: "Guide d’utilisation et référence technique du module Paiements du compte."
sidebar_position: 5
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Paiements du compte sous forme de référence standard, en couvrant à la fois ses aspects techniques et opérationnels.
:::

# 🚗 Paiements du compte

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Paiements du compte est conçu pour gérer et présenter aux visiteurs l’historique des paiements du **compte** sur la plateforme MHM Rentiva.

## Utilisation

:::tip IMAGE À VENIR
Une capture d’écran montrant l’apparence côté front-end (côté visiteur) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_payment_history limit="20"]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Account Payments »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `limit` | `20` | Nombre maximal d’éléments à afficher. |
| `hide_nav` | `false` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |

L’option **Hide navigation** n’est plus proposée dans les éditeurs. Lorsque WooCommerce est actif (MHM Rentiva l’exige), elle n’a jamais eu d’effet ; les pages qui la contiennent encore s’affichent donc de la même manière.

Un paiement effectué en dehors de WooCommerce affiche **Paiement hors ligne** comme moyen de paiement ; les e-mails de réservation utilisent le même libellé.


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes à la base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-payment-history-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Paiements du compte a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 03.12.2026 | 6.5.2 | Paiement hors ligne au lieu de la clé brute du moyen de paiement. |
| 02.12.2026 | 6.5.1 | Hide navigation retiré des éditeurs (sans effet). |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |

---
title: "Détails du véhicule"
description: "Guide d’utilisation et référence technique du module Détails du véhicule."
sidebar_position: 20
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Détails du véhicule en tant que référence standard, en couvrant à la fois ses aspects techniques et opérationnels.
:::

# 🚗 Détails du véhicule

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Détails du véhicule est conçu pour gérer et présenter aux visiteurs les informations détaillées d’un **véhicule** sur la plateforme MHM Rentiva.

## Utilisation

![Vue front-end de ce code court](/img/docs/screens/sc-vehicle-details.webp)

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_vehicle_details vehicle_id=""]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Détails du véhicule »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Contrôle le comportement du filtre des **caractéristiques** du module. |
| `show_gallery` | `1` | Activation de l’affichage. `1` (activé) ou `0` (désactivé). |
| `show_features` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `show_pricing` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `show_booking` | `1` | Activation de l’affichage. `1` (activé) ou `0` (désactivé). |
| `show_calendar` | `1` | Activation de l’affichage. `1` (activé) ou `0` (désactivé). |
| `show_price` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `show_booking_button` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `show_favorite_button` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `show_compare_button` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `class` | `(empty)` | Contrôle le comportement de mise en page **général** du module. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes en base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Bon à savoir

- **Galerie :** les photos sont disposées dans une grille de deux rangées. À partir de cinq photos, la première est grande et quatre petites se placent à côté ; s’il y en a plus de cinq, le dernier carré affiche « Toutes les photos (N) ». Avec une à quatre photos, la grille conserve les deux mêmes rangées (une seule photo occupe toute la largeur ; quatre photos donnent une grande photo, deux carrés à côté et une photo large en dessous), de sorte que l’encadré de réservation n’est pas repoussé vers le bas. Un clic ouvre la visionneuse en plein écran. Sur téléphone, les photos défilent horizontalement avec un compteur tel que « 1 / 4 ».
- **Titre dans le navigateur :** l’onglet du navigateur, un résultat de recherche et un lien partagé affichent le nom du véhicule suivi du nom du site. Lorsque l’adresse ne désigne aucun véhicule, la page conserve son propre titre, et une extension SEO qui définit elle-même le titre en garde le contrôle.
- **Dates déjà prises :** si la page est ouverte avec des dates déjà réservées (par exemple depuis une recherche), la carte de réservation affiche le prix journalier au lieu d’un total ou d’un acompte, et sous « Véhicules alternatifs » elle propose jusqu’à deux véhicules similaires disponibles à ces dates. Chacun dispose d’un bouton **Choisir ce véhicule** qui ouvre la page de ce véhicule avec les mêmes dates. Lorsque le client modifie les dates, la disponibilité et le prix sont actualisés immédiatement.
- **Jours bloqués dans les calendriers :** les calendriers de prise en charge et de restitution de la carte signalent les jours bloqués par une autre réservation et les jours fermés manuellement, comme le fait le [formulaire de réservation](./booking-form.md) : en rouge, barrés, non sélectionnables ; la période de restitution ne peut pas chevaucher un jour bloqué ; le jour où commence une autre location est le dernier jour de restitution possible, jusqu’à l’heure de début de cette location ; un jour comportant seulement un blocage court reste ouvert avant et après ce blocage.
- **Jours de location :** la carte de réservation suit le réglage **Durée de location par défaut (jours)** des paramètres de réservation (jamais en dessous de la durée minimale de location), comme la barre de recherche.
- **Dates passées ou invalides :** une heure de prise en charge déjà passée ou une restitution antérieure à la prise en charge ne donne lieu à aucun calcul de prix ; la carte en indique la raison (« L’heure de prise en charge est déjà passée. Veuillez choisir une date ou une heure ultérieure. » / « La date de restitution doit être postérieure à la date de prise en charge. »).
- **Sur téléphone :** la légende de disponibilité (Sélectionné, Partiellement disponible, Réservé, Fermé) passe sur une deuxième ligne au lieu de déborder.
- **Format des nombres :** le kilométrage et la cylindrée suivent la langue de la page (« 18,500 km » et « 1.6 L » en anglais, « 18.500 km » et « 1,6 L » en turc).
- **Poser une question sur ce véhicule (Pro) :** sous l’encadré de réservation, une ligne indique qui répond : le vendeur (nom, note et « Répond généralement en moins de 2 heures » dès que le vendeur a répondu au moins trois fois) ou « Une question ? L’administration du site vous répond. ». Le bouton **Poser une question sur ce véhicule** ouvre le formulaire de question dans Mon compte > Messages ; un visiteur non connecté se connecte d’abord, puis revient au formulaire. Cette ligne ne s’affiche pas sur votre propre annonce ni pour un vendeur auquel il n’est pas possible d’écrire. Voir [Système de messagerie](../messages.md).
- **Plusieurs langues :** sur un site Polylang ou WPML, le message de disponibilité s’affiche dans la langue de chaque visiteur.
- **Ouverture sans dates :** la carte de réservation démarre sur des dates auxquelles le véhicule est disponible.
- **Véhicule inconnu :** l’adresse d’un véhicule qui n’existe pas, ou qui n’est pas publié, affiche la page « page introuvable » (404) de votre site.
- **Véhicule d’exemple :** les visiteurs voient **Ceci est un véhicule d’exemple et ne peut pas être loué.** au lieu de la carte de réservation. Voir [Véhicules d’exemple](../setup-wizard.md#sample-vehicles).

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-vehicle-details-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Détails du véhicule a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Historique des modifications
| Date | Version | Note |
|---|---|---|
| 27.12.2026 | 6.8.0 | Ouverture sur des dates disponibles ; un véhicule inconnu renvoie une 404 ; avis pour les véhicules d’exemple. |
| 15.12.2026 | 6.6.2 | Les calendriers de la carte signalent les jours bloqués par une autre réservation et les jours fermés manuellement. |
| 02.12.2026 | 6.5.1 | La carte de réservation suit la Durée de location par défaut (jours). |
| 01.12.2026 | 6.5.0 / Pro 6.7.0 | Galerie avec une à quatre photos, nom du véhicule dans le titre du navigateur, « Poser une question sur ce véhicule » sous l’encadré de réservation. |
| 18.11.2026 | 6.4.0 | Suggestions pour les dates déjà prises, messages sur les dates, format des nombres et message de disponibilité multilingue. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |

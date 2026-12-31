---
title: "Calendrier de disponibilité"
description: "Guide d’utilisation et référence technique du module Calendrier de disponibilité."
sidebar_position: 6
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Calendrier de disponibilité sous forme de référence standard, en couvrant ses aspects techniques et opérationnels.
:::

# 🚗 Calendrier de disponibilité

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Calendrier de disponibilité est conçu pour gérer et présenter aux visiteurs les disponibilités de **réservation** sur la plateforme MHM Rentiva.

## Utilisation

![Aperçu côté site de ce code court](/img/docs/screens/sc-availability-calendar.webp)

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_availability_calendar vehicle_id=""]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Calendrier de disponibilité »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Contrôle le comportement du filtre de **fonctionnalités** du module. |
| `show_pricing` | `apply_filters(mhmrentiva_availability_calendar_show_pricing` | Contrôle le comportement d’affichage **général** du module. |
| `show_booking_button` | `apply_filters(` | Contrôle le comportement d’affichage **général** du module. |
| `theme` | `apply_filters(mhmrentiva_availability_calendar_theme` | Contrôle le comportement d’affichage **général** du module. |
| `months_ahead` | `apply_filters(mhmrentiva_availability_calendar_months_ahead` | Contrôle le comportement d’affichage **général** du module. |
| `months_to_show` | `apply_filters(mhmrentiva_availability_calendar_months_to_show` | Contrôle le comportement d’affichage **général** du module. |
| `start_month` | `(empty)` | Contrôle le comportement d’affichage **général** du module. |
| `show_weekends` | `apply_filters(mhmrentiva_availability_calendar_show_weekends` | Contrôle le comportement d’affichage **général** du module. |
| `show_past_dates` | `apply_filters(mhmrentiva_availability_calendar_show_past_dates` | Contrôle le comportement d’affichage **général** du module. |
| `class` | `(empty)` | Contrôle le comportement de mise en page **général** du module. |


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782px) :** affichage optimisé.
- **Ordinateur :** affichage complet selon le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes à la base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Lire le calendrier

| Jour | Signification |
| :--- | :--- |
| Disponible | Libre toute la journée. |
| Partiellement disponible | Une réservation se termine ou commence ce jour-là. Un jour de restitution affiche « 11:00 → » (heure de restitution plus le temps tampon, arrondie à la demi-heure supérieure) ; un jour de prise en charge affiche « → 09:00 » (heure de prise en charge moins le temps tampon, arrondie à la demi-heure inférieure). La cellule est à moitié colorée ; sur un téléphone, l’heure abrégée est affichée. |
| Réservé | Occupé par une réservation. |
| Fermé (barré) | Vous avez fermé le jour manuellement. Il n’est plus affiché comme « Réservé ». |

La légende sous le calendrier liste Disponible, Partiellement disponible, Réservé, Fermé et Passé.

Si un client choisit un jour de restitution comme date de début, l’heure de prise en charge est déplacée à cette heure, le panneau l’indique (« Le … le véhicule est libre à partir de … ; l’heure a été ajustée en conséquence. ») et le lien de réservation transmet l’heure. Un jour marqué « → 09:00 » ne peut être qu’un jour de restitution ; si l’heure de restitution choisie est postérieure, le calendrier affiche un avertissement (« Le … le véhicule est libre jusqu’à … Choisissez un jour de restitution antérieur. »).

### « Véhicule introuvable. »
Si le `vehicle_id` du code court désigne un véhicule qui n’existe plus ou qui ne peut pas être loué, le calendrier affiche **Véhicule introuvable.** Vérifiez l’ID dans le code court.

:::info Cache de page après la mise à jour vers 6.4.0
Après la mise à jour, videz votre cache de page (celui de votre hébergeur, LiteSpeed Cache, WP Rocket, etc.). Une page mise en cache sous 6.3.x conserve l’ancien balisage du formulaire de réservation et du calendrier, et les nouveaux scripts ne peuvent pas s’y exécuter. Le cache court propre à MHM Rentiva se rafraîchit de lui-même. Consultez [Performance et cache](../../06-faq/performance-cache.md).
:::

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-availability-calendar-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Calendrier de disponibilité a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 18.11.2026 | 6.4.0 | Jours partiellement disponibles et fermés, indications horaires, « Véhicule introuvable. » et note sur le cache de page. |
| 11.10.2026 | 6.2.0 | `show_seasonal_prices`, `show_discounts`, `start_date` et `integrate_pricing` supprimés : la version 6.2.0 ne les lit plus. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |

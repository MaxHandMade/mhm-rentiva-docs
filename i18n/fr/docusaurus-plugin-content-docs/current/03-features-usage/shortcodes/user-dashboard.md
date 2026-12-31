---
title: "Tableau de bord du compte principal (retiré)"
description: "Le code court, le bloc et le widget Elementor du tableau de bord client ont été retirés dans MHM Rentiva 6.2.0 ; les clients utilisent la page Mon compte."
sidebar_position: 13
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::warning Retiré dans la version 6.2.0
Le tableau de bord client distinct est retiré. L’espace d’accueil d’un client est désormais la page **Mon compte** (la page de compte de WooCommerce), où sont listés ses réservations, favoris et paiements. Retirez `[rentiva_user_dashboard]`, son bloc ou son widget Elementor de vos pages.
:::

# 🚗 Tableau de bord du compte principal (retiré)

## Sommaire
- Ce qu’affiche désormais le code court
- Où vont les clients à la place
- Notes pour les développeurs

## Ce qu’affiche désormais le code court

Le code court est toujours enregistré, de sorte qu’une page qui le contient ne se casse pas :

```shortcode
[rentiva_user_dashboard]
```

Depuis MHM Rentiva 6.2.0, le code court, le bloc **Master Account Dashboard** et le widget Elementor n’affichent plus de tableau de bord :

| Qui consulte la page | Ce qu’il voit |
| :--- | :--- |
| Client connecté | Une ligne indiquant que le compte a été déplacé, et un lien **Accéder à mon compte** vers la page Mon compte. |
| Visiteur (non connecté) | La même ligne et le même lien **Accéder à mon compte** qu’un client. |
| Administrateur | La même ligne et le même lien, ainsi qu’un avis indiquant que ce tableau de bord est obsolète et doit être retiré de la page. Seuls les administrateurs voient cet avis. |

- Le bloc et le widget Elementor sont masqués dans les éditeurs ; ils ne peuvent donc plus être ajoutés à de nouvelles pages.
- **MHM Rentiva > Pages de codes courts** ne propose plus de créer cette page.
- Sur une page dont le slug est `panel`, les visiteurs et les utilisateurs connectés non administrateurs sont redirigés vers Mon compte ; les administrateurs peuvent toujours l’ouvrir.
- Le code court n’accepte aucun paramètre.
- **Les visiteurs non connectés** voient désormais la même ligne « Votre compte a été déplacé » et le même lien **Accéder à mon compte** que les clients (auparavant, ils voyaient une page vide). Seule la page `/panel/` propre à l’extension renvoie un visiteur ailleurs : elle le redirige vers la page Mon compte, où se trouve le formulaire de connexion.

## Où vont les clients à la place

Utilisez la page **Mon compte**. Ses sections sont documentées ici :

- [Mes réservations](./my-bookings)
- [Mes favoris](./my-favorites)
- [Historique des paiements](./payment-history)

## Notes pour les développeurs

- **Structure HTML :** l’avis est enveloppé dans `.mhm-rentiva-retired-dashboard` ; l’avis destiné aux administrateurs est `.mhm-rentiva-retired-dashboard__admin`.
- **Filtre :** `mhmrentiva_retired_dashboard_notice` filtre le balisage affiché (`$html`, `$role` = `customer` ou `admin`).
- **Supprimé dans la version 6.2.0 :** les classes du tableau de bord client (`CustomerDashboard`, `DashboardConfig`, `DashboardContext`, `DashboardDataProvider`, `DashboardNavigation`) et les hooks `mhmrentiva_dashboard_*`. Consultez l’[article de publication de la version 6.2.0](/blog/rentiva-v6.2.0-release).

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 18.11.2026 | 6.4.0 | Les visiteurs voient désormais la ligne « le compte a été déplacé » au lieu d’une page vide. |
| 11.10.2026 | 6.2.0 | Page réécrite : le tableau de bord client est retiré ; les clients utilisent Mon compte. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et espace réservé pour image ajouté. |

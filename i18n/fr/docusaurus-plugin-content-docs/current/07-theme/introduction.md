---
id: introduction
title: "Présentation du thème"
sidebar_label: "Introduction"
slug: /theme/introduction
---
![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Le `mhm-rentiva-theme` est un thème **Full Site Editing (FSE)** moderne et hautement performant, conçu spécialement pour compléter la suite d’extensions `mhm-rentiva`. Il offre un langage visuel cohérent et unifié, tant pour le contenu statique que pour les fonctionnalités de location dynamiques.
:::

## Vue d’ensemble

Contrairement aux thèmes WordPress traditionnels, le `mhm-rentiva-theme` tire parti des dernières fonctionnalités à base de blocs de WordPress. Ainsi, chaque partie du site — de l’en-tête et du pied de page jusqu’aux listes de véhicules et au tableau de bord vendeur — peut être personnalisée directement dans l’éditeur de site.

### Pourquoi c’est « l’association idéale »

Le thème et l’extension sont développés conjointement afin de garantir :
1. **Un langage visuel unifié** : utilisation cohérente de la typographie (Plus Jakarta Sans) et des palettes de couleurs.
2. **Des mises en page optimisées** : compositions de blocs préconçues pour les scénarios de location courants (recherche Hero, détails du véhicule, grille de résultats).
3. **Des performances** : logique PHP minimale, reposant sur les blocs Gutenberg standard et un système d’utilitaires CSS léger.
4. **De la réactivité** : prise en charge native des composants AJAX de l’extension (tableau de bord, versements, recherche).

---

## Pile technique

- **Cœur** : API de blocs WordPress (Gutenberg).
- **Styles** : `theme.json` pour les styles globaux + utilitaires CSS atomiques pour les micro-ajustements.
- **Typographie** : `Plus Jakarta Sans` pour les titres et `Inter` pour le corps du texte.
- **Icônes** : `Material Symbols Outlined` (Google Fonts).
- **Modèles FSE** : modèles HTML pour les types de publication standard et personnalisés (par ex. `single-vehicle`, `archive-vehicle`).

---

## Hiérarchie visuelle (structure des blocs)

Les pages principales suivent une structure de blocs modulaire :

### Page de détail du véhicule (`single-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│         [Vehicle Images Slider]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│ [Vehicle Specs]   │  [Booking Widget]    │
│ [Description]     │  (Sticky in Sidebar) │
│ [Features List]   │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│        [Similar Vehicles Pattern]        │
├──────────────────────────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Répertoires clés

- `/templates` : structure HTML des pages et des articles.
- `/parts` : parties de site réutilisables comme `header` et `footer`.
- `/patterns` : assemblages de blocs complexes (par ex. Hero de la page d’accueil, grille des services).
- `/assets` : composants CSS propres au thème et JavaScript pour l’interactivité de l’interface.

---

## Journal des modifications
| Date | Version | Note |
|------|---------|------|
| 2026-03-09 | 1.0.0-docs | Documentation initiale de présentation du thème. |

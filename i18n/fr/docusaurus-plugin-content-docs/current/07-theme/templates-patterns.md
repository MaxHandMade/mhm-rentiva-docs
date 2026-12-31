---
id: templates-patterns
title: "Modèles personnalisés et compositions de blocs"
sidebar_label: "Modèles et compositions"
slug: /theme/templates-patterns
---
![Version](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page documente les modèles de blocs et les compositions qui assurent la représentation visuelle des annonces de location, des résultats de recherche et des interfaces de gestion des vendeurs.
:::

## Modèles principaux (`/templates`) — 10 au total

Ces modèles HTML définissent la mise en page structurelle de base pour des types de publication et des vues spécifiques :

| Modèle | Fichier | Description |
|--------|-------|----------|
| **Page d’accueil** | `front-page.html` | Mise en page de la page d’accueil du site. |
| **Page générale** | `page.html` | Mise en page `content-wide` pour les pages WordPress standard. |
| **Véhicule individuel** | `single-vehicle.html` | Mise en page de la page d’annonce d’un véhicule. |
| **Archive des véhicules** | `archive-vehicle.html` | Résultats de recherche et archive générale des véhicules. |
| **Page du compte** | `page-account.html` | Structure unifiée du tableau de bord vendeur. |
| **Page 404** | `404.html` | Page d’erreur personnalisée pour les contenus introuvables. |
| **Archive générale** | `archive.html` | Modèle d’archive par défaut. |
| **Index principal** | `index.html` | Modèle de repli par défaut de WordPress. |
| **Rechercher** | `search.html` | Page des résultats de recherche de WordPress. |
| **Article individuel** | `single.html` | Modèle d’article de blog standard. |

### Mise en page de l’archive des véhicules (`archive-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│           [Search Hero Pattern]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│   [Filter Block]  │    [Results Grid]    │
│   (Collapsible on │    (3-column card)   │
│    Mobile)        │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Compositions de blocs (`/patterns`) — 31 au total

Les compositions de blocs sont des assemblages de blocs Gutenberg préconfigurés, enregistrés dans la catégorie `rentiva`. La v0.3.0 compte 31 compositions :

### Compositions de la page d’accueil

| Composition | Fichier | Description |
|-------|-------|----------|
| **Hero** | `homepage-hero.php` | Section hero de la page d’accueil. |
| **Hero de recherche** | `rentiva-search-hero.php` | Recherche mise en évidence avec champs de lieu et de date. |
| **Bandeau de confiance** | `homepage-trust-strip.php` | Logos de marques de confiance. |
| **Comment ça marche** | `homepage-how-it-works.php` | Guide d’utilisation étape par étape. |
| **Services supplémentaires** | `homepage-services.php` | Section de présentation des services. |
| **Grille d’informations** | `homepage-info-grid.php` | Grille de cartes d’information. |
| **Véhicules mis en avant** | `homepage-featured-vehicles.php` | Section de présentation des véhicules sur la page d’accueil. |
| **Appel à l’action de réservation** | `homepage-booking-cta.php` | Appel à l’action pour la réservation. |
| **Témoignages** | `homepage-testimonials.php` | Section des avis clients. |

### Compositions de pages

| Composition | Fichier | Description |
|-------|-------|----------|
| **À propos** | `rentiva-about-page.php` | Contenu de la page À propos. |
| **Contact** | `rentiva-contact-page.php` | Formulaire de la page de contact. |
| **FAQ** | `rentiva-faq-page.php` | Questions fréquentes. |
| **Confidentialité** | `rentiva-privacy-page.php` | Politique de confidentialité. |
| **Conditions** | `rentiva-terms-page.php` | Conditions d’utilisation. |
| **Candidature vendeur** | `rentiva-vendor-apply-page.php` | Page de candidature des vendeurs. |

### Compositions de composants

| Composition | Fichier | Description |
|-------|-------|----------|
| **Structure du compte** | `rentiva-account-shell.php` | Conteneur principal du tableau de bord vendeur. |
| **Détails du véhicule** | `rentiva-vehicle-details.php` | Grille d’informations d’un véhicule. |
| **Grille de véhicules** | `rentiva-vehicles-grid-section.php` | Grille de cartes de véhicules. |
| **Véhicules mis en avant** | `rentiva-featured-vehicles-section.php` | Section des véhicules mis en avant. |
| **Comparaison de véhicules** | `rentiva-vehicle-comparison-page.php` | Page de comparaison de véhicules. |
| **Avis sur les véhicules** | `rentiva-vehicle-reviews.php` | Avis et notes des véhicules. |
| **Résultats de recherche** | `rentiva-search-results.php` | Mise en page des résultats de recherche. |
| **Recherche de transferts** | `rentiva-transfer-search.php` / `rentiva-transfer-search-page.php` | Formulaire et page de recherche de transferts. |
| **Résultats de transfert** | `rentiva-transfer-results.php` / `rentiva-transfer-results-page.php` | Mise en page des résultats de transfert. |
| **Marques** | `rentiva-brands.php` | Section des marques de véhicules. |
| **Appel à l’action principal** | `rentiva-primary-cta.php` | Appel à l’action général. |
| **Appel à l’action de réservation** | `rentiva-booking-cta.php` | Appel à l’action pour la réservation. |
| **Équipes de confiance** | `rentiva-trusted-teams.php` | Partenaires commerciaux de confiance. |
| **Contenu 404** | `404-content.php` | Contenu de la page 404. |

---

## Mise en œuvre du design responsive

Le thème adopte une approche « Typographie et espacements fluides » :

```json
/* theme.json - Fluid Header font size example */
"fontSizes": [
  {
    "slug": "xx-large",
    "size": "clamp(2rem, 4vw, 3rem)",
    "name": "XX Large"
  }
]
```

**Système de grille mobile first** :
- Toutes les compositions sont conçues avec **CSS Grid** ou **Flexbox**.
- La composition Grille de résultats utilise `repeat(auto-fill, minmax(300px, 1fr))` pour l’ajustement automatique des colonnes.

---

## Comment personnaliser les modèles

Comme il s’agit d’un thème FSE, les modèles peuvent être remplacés dans l’éditeur de site WordPress :
1. Rendez-vous dans **Apparence → Éditeur → Modèles**.
2. Sélectionnez le modèle (par exemple `Single Vehicle`).
3. Ajoutez, supprimez ou réorganisez les blocs selon vos besoins.
4. **Publier** : vos modifications sont enregistrées dans la base de données, sans toucher aux fichiers du thème.

### Remplacement via un thème enfant (facultatif)
Si vous préférez une personnalisation basée sur des fichiers, vous pouvez créer un thème enfant et y placer vos modèles HTML en respectant la même structure de dossiers.

---

## Journal des modifications
| Date | Version | Remarque |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Traduction anglaise appliquée aux sections en turc. |
| 27.03.2026 | v0.3.0 | Liste complète des modèles (10) et des compositions (31) mise à jour. |
| 09.03.2026 | 1.0.0-docs | Création de la documentation des modèles et compositions. |

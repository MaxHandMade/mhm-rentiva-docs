---
title: "Annuaire des vendeurs"
description: "Guide d'utilisation et référence technique du module Annuaire des vendeurs — catalogue public des vendeurs actifs avec filtres par ville, badge et note."
sidebar_position: 27
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition
Lite gratuite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page documente le module Annuaire des vendeurs — le catalogue public réservé à Pro, accessible à `/vendors/` (EN) / `/bayiler/` (TR), qui liste tous les vendeurs actifs avec des filtres par ville, badge et note minimale. Elle couvre l'utilisation opérationnelle, la référence des attributs, le schéma/SEO et les points d'extension pour les développeurs.

Introduit dans la [v4.38.0](/blog/rentiva-v4.38.0-release)ـ la parité du cycle de vie du nombre de véhicules, la correction du typage strict de la pagination et les garde-fous de parité SEO/cache sont arrivés dans la [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 🗂️ Annuaire des vendeurs

## Sommaire
- Présentation du module
- Structure des URL (`/vendors/` EN, `/bayiler/` TR)
- Utilisation en front-end (code court / bloc Gutenberg / widget Elementor)
- Interface de filtrage (ville, badge, note minimale, tri)
- Pagination
- Référence des attributs (8 attributs)
- JSON-LD Schema.org `ItemList` + `BreadcrumbList`
- Stratégie de cache (transient de 30 min + invalidation par préfixe générique)
- Points d'extension pour les développeurs (5 hooks de filtre + interrupteur d'arrêt `seo_disable`)
- Restriction Pro à deux niveaux
- États vides

L'Annuaire des vendeurs boucle le parcours de découverte de la place de marché. Les pages de profil existent (introduites dans la [v4.37.0](/blog/rentiva-v4.37.0-release)), mais elles ne sont pas accessibles sans liste. L'annuaire est cette liste — rendue côté serveur, compatible sans JavaScript, pensée d'abord pour le SEO, à la manière de Dokan.

## Présentation du module

Une **surface de découverte des vendeurs**, de la même manière que `[rentiva_vehicles_grid]` est une surface de découverte des véhicules. Les clients ne connaissent généralement pas les noms des vendeurs à l'avance ; ils veulent parcourir une liste, filtrer par lieu et cliquer pour accéder à un profil. L'Annuaire des vendeurs est cette liste à parcourir, avec une structure que les robots d'indexation et les lecteurs d'écran comprennent également.

Trois surfaces de rendu partagent un même moteur de rendu canonique (contrat de parité de rendu) :

| Surface | Identifiant |
| :--- | :--- |
| Code court | `[rentiva_vendor_directory]` |
| Bloc Gutenberg | `mhm-rentiva/vendor-directory` (intitulé « MHM Vendor Directory ») |
| Widget Elementor | `mhmrentiva_vendor_directory` (intitulé « MHM Vendor Directory ») |

Le bloc et le widget délèguent au code court via `do_shortcode()`. Tout ce que rend le code court, le bloc et le widget le rendent à l'identique — pas de double chemin de code.

En plus du placement manuel, le module enregistre une **règle de réécriture** qui sert automatiquement une page complète à `/{base}/` — aucune page WordPress n'est nécessaire.

## Structure des URL

Le segment de base est traduisible :

| Langue | URL |
| :--- | :--- |
| EN (par défaut) | `/vendors/` |
| TR | `/bayiler/` (traduction `.po` de `_x('vendors', 'URL slug', ...)`) |
| Personnalisée | Remplacez-la avec le filtre `mhmrentiva_vendor_directory_url_base` |

Cette base est voisine de (mais distincte de) la base du profil vendeur — le profil concerne un seul vendeur avec un groupe de capture pour le slug (`/vendor/{slug}/`), tandis que l'annuaire n'utilise que la base (`/vendors/`).

L'état des filtres, du tri et de la pagination est transmis dans la chaîne de requête :

```
/vendors/?city=Istanbul&badge=verified&min_rating=4&sort=rating&paged=2
```

Chaque combinaison est une URL unique et indexable — les moteurs de recherche explorent l'ensemble de la matrice de filtres.

## Utilisation en front-end

### Placement manuel (page ou article)

Insérez le code court dans n'importe quelle page :

```shortcode
[rentiva_vendor_directory]
```

Cela affiche le rendu par défaut — 12 vendeurs par page, tri par note décroissante, toutes les sections de l'interface visibles.

Exemple configuré :

```shortcode
[rentiva_vendor_directory
    per_page="12"
    default_sort="rating"
    show_filter_bar="yes"
    show_breadcrumb="yes"
    show_pagination="yes"
    empty_message="Şu an aktif bayi bulunmuyor."]
```

### Bloc Gutenberg

Ajoutez le bloc **MHM Vendor Directory** depuis l'outil d'insertion (catégorie : Widgets). Les contrôles de l'inspecteur exposent chaque attribut du code court via les panneaux de l'inspecteur.

### Widget Elementor

Ajoutez le widget **MHM Vendor Directory** depuis le panneau Elementor (catégorie : MHM Rentiva). Des contrôles automatiquement alignés correspondent aux attributs du code court.

## Interface de filtrage

La barre de filtres par défaut est une rangée horizontale de quatre listes déroulantes `<select>` + un bouton d'envoi « Appliquer » (`<form method="get">`). Chaque contrôle est un élément HTML natif — le formulaire fonctionne sans JavaScript. La couche JS (lorsqu'elle est activée) ajoute en option un envoi automatique sur l'événement `change`, à titre d'amélioration progressive.

| Contrôle | Paramètre de requête | Options |
| :--- | :--- | :--- |
| Ville | `city` | Toutes les villes (sièges des vendeurs ∪ lieux de prise en charge des véhicules, sans doublons) |
| Badge | `badge` | Tous les vendeurs / Vérifiés uniquement / Nouveaux uniquement |
| Note minimale | `min_rating` | Toutes les notes / 3 étoiles et plus / 4 étoiles et plus / 5 étoiles |
| Tri | `sort` | Les mieux notés (par défaut) / Les plus récents / A → Z |

Sur mobile (≤600px), la barre de filtres se replie en deux boutons (« Filtrer (N) » + « Trier ») qui ouvrent un panneau plein écran via un élément natif `<details>` — toujours sans JS.

### Tri par défaut : note décroissante, départage par ancienneté

Le tri par note décroissante est la valeur par défaut, car il fait remonter en premier les vendeurs les plus solides. Les vendeurs sans note (ou ayant une note identique) sont départagés par `user_registered` décroissant — à note égale, les comptes récents apparaissent au-dessus des plus anciens, afin qu'une place de marché récente ne paraisse pas figée.

## Ce qu'affiche l'annuaire

Chaque carte affiche la photo du vendeur, son nom, sa ville et son nombre de véhicules, l'étiquette **Vendeur vérifié** ou **Nouveau vendeur**, la note avec le nombre d'avis, ainsi que **Voir le profil →**. Sous la grille, une note explique le badge : *le badge « Vendeur vérifié » est attribué aux entreprises qui sont vendeurs depuis au moins N jours, ont un score de confiance d'au moins N et au moins N locations terminées ; les autres sont affichées comme « Nouveau vendeur »* (valeurs par défaut : 180 jours, 80 et 10 ; réglez-les dans **Réglages > Place de marché des vendeurs**). Un vendeur doit disposer d'une adresse de profil public pour être lié ; sans elle, il est affiché sous forme de carte simple. Un vendeur obtient cette adresse lorsque vous approuvez sa candidature.

## Pagination

Pagination classique par numéros de page (boutons précédent et suivant et *Page 1 / 3*) — paramètre de requête `?paged=N`, sans AJAX. La valeur par défaut est de 12 par page (4 colonnes × 3 lignes sur ordinateur, 2 × 6 sur tablette, 1 × 12 sur mobile). Le sélecteur `.current` est limité à `.mhm-vendor-directory-pagination` afin d'empêcher les règles `.current` du thème de détourner la mise en forme (vérifié par des tests de régression depuis la [v4.38.1](/blog/rentiva-v4.38.1-release)).

## Référence des attributs

Les 9 attributs acceptent la forme canonique en snake_case (utilisée par le code court) et un alias en camelCase (utilisé par le bloc / widget).

| Attribut | Par défaut | Type | Rôle |
| :--- | :--- | :--- | :--- |
| `per_page` | `12` | int (1-50) | Cartes par page. Valeur bornée à la plage. |
| `default_sort` | `rating` | enum | Tri par défaut lorsque `?sort=` est absent. Options : `rating`, `newest`, `alpha`. |
| `show_filter_bar` | `yes` | bool | Affiche la barre de filtres au-dessus de la grille. |
| `show_breadcrumb` | `yes` | bool | Affiche le fil d'Ariane `Anasayfa › Bayiler` de l'extension (désactivé automatiquement lorsqu'une extension SEO est active — voir Schéma/SEO ci-dessous). |
| `show_pagination` | `yes` | bool | Affiche la navigation par numéros de page en bas de la grille. |
| `show_heading` | `no` | bool | Affiche le titre **Vendeurs** propre à la page avec un bouton **Devenir vendeur** à côté (le bouton mène au formulaire de candidature et n'est affiché qu'aux visiteurs autorisés à postuler). La page automatique `/vendors/` l'active. |
| `empty_message` | vide | string | Remplace le texte « Aucun vendeur ne correspond à ces critères. » (cas de résultat de filtre vide). |
| `class` | vide | string | Classe(s) CSS supplémentaire(s) sur le conteneur. Plusieurs valeurs acceptées ; chacune est nettoyée individuellement. |
| `id` | vide | string | id DOM sur l'élément conteneur. Nettoyé via `sanitize_html_class()`. |

## JSON-LD Schema.org `ItemList` + `BreadcrumbList`

Le module émet deux blocs `<script type="application/ld+json">` dans `<head>` pour la page de l'annuaire :

- **`ItemList`** — liste ordonnée des URL de profil des vendeurs (uniquement la page affichée, pas l'ensemble complet des résultats, afin de limiter la taille des données).
- **`BreadcrumbList`** — le chemin `Home › Vendors`, reflet du fil d'Ariane visible.

L'encodage JSON utilise `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — les caractères turcs sont préservés, les injections `</script>` malveillantes sont encodées en hexadécimal.

### Détection des extensions SEO — retrait automatique

L'émission JSON-LD et le fil d'Ariane visuel sont tous deux **inactifs lorsqu'une extension SEO majeure est active**. Éléments détectés :

- Yoast SEO (constante `WPSEO_VERSION` ou classe `WPSEO_Frontend`)
- Rank Math (constante `RANK_MATH_VERSION` ou classe `RankMath`)
- All in One SEO (constante `AIOSEO_VERSION` ou classe `AIOSEO\Plugin\AIOSEO`)
- SEOPress (constante `SEOPRESS_VERSION`)
- The SEO Framework (constante `THE_SEO_FRAMEWORK_VERSION`)
- SmartCrawl (constante `SMARTCRAWL_VERSION` ou classe `Smartcrawl_Init`)

Google pénalise les schémas en double, et ces extensions disposent d'interfaces de réglages plus riches que la nôtre ; nous leur laissons donc la main. La détection s'exécute à la fois lors du retour anticipé `register()` (depuis la [v4.38.1](/blog/rentiva-v4.38.1-release)) et dans chaque callback, en tant que seconde couche défensive (au cas où une extension SEO se chargerait après l'exécution de notre câblage).

Le titre de la page (par défaut : `Vendors — {site name}`) et la méta-description (par défaut : `Discover all our vendors. {N} vendors · {M} vehicles`) suivent la même détection — ils ne sont émis que si aucune extension SEO n'est active. Vous pouvez remplacer l'une ou l'autre valeur par défaut via un filtre (voir Points d'extension pour les développeurs).

## Stratégie de cache

Chaque combinaison unique de filtre + tri + page est mise en cache dans un transient avec une durée de vie de 30 minutes :

```
mhmrentiva_vendor_dir_{md5(query_args)}
```

L'invalidation est un **sous-ensemble de l'invalidateur du profil vendeur** — seuls les champs qui affectent la liste de l'annuaire déclenchent une purge :

- modification du user_meta `_mhmrentiva_vendor_status` (actif ↔ suspendu)
- modification du user_meta `_mhmrentiva_vendor_city` (liste déroulante du filtre + ensemble de résultats par ville)
- modification du user_meta `_mhmrentiva_vendor_reliability_score` (catégories du filtre de badge)
- `save_post_mhmrentiva_vehicle` (l'ajout/la suppression d'un véhicule modifie vehicle_count + l'ensemble des villes)
- `mhmrentiva_vehicle_lifecycle_changed` (actif/retiré/en pause affecte l'inclusion)
- `transition_comment_status` (l'approbation d'un avis modifie l'agrégat des notes)
- `profile_update` (la modification du nom affiché affecte le libellé de la carte + le tri alphabétique)

Les modifications de biographie et les téléversements d'avatar ne sont **volontairement pas invalidés** — les cartes de l'annuaire n'affichent pas ces champs, une purge serait donc un travail inutile. Le cache s'appuie sur un `DELETE` SQL par préfixe générique (une seule requête supprime d'un coup toutes les variantes en cache).

Lorsque le statut du cycle de vie ne change pas réellement, l'invalidateur ne fait rien (parité avec l'absence d'action sur le statut des commentaires depuis la [v4.38.1](/blog/rentiva-v4.38.1-release)) — les réenregistrements de véhicules sans transition de cycle de vie n'annulent pas le cache.

## Points d'extension pour les développeurs

### `mhmrentiva_vendor_directory_url_base`

Remplace le segment de base de l'URL. Utile pour des slugs de place de marché personnalisés.

```php
add_filter('mhmrentiva_vendor_directory_url_base', function ($base) {
    return 'firmalar';
});
```

Le mécanisme de surveillance des changements de langue détecte la nouvelle valeur et purge automatiquement les règles de réécriture.

### `mhmrentiva_vendor_directory_per_page`

Remplace le plafond par page depuis l'extérieur du code court. Permet de définir une règle à l'échelle du site sans modifier chaque instance de bloc/widget.

```php
add_filter('mhmrentiva_vendor_directory_per_page', function () {
    return 24;
});
```

### `mhmrentiva_vendor_directory_empty_message`

Filtre le texte « aucun vendeur trouvé ». Deux contextes :

- Résultat de filtre vide (l'utilisateur a filtré jusqu'à zéro correspondance)
- Zéro à l'échelle du site (aucun vendeur actif nulle part)

Remplacement selon le contexte :

```php
add_filter('mhmrentiva_vendor_directory_empty_message', function ($message, $context) {
    if ($context === 'site_wide_zero') {
        return 'Henüz kayıtlı bayimiz yok. Yakında!';
    }
    return $message;
}, 10, 2);
```

### `mhmrentiva_vendor_directory_page_title`

Remplace le titre de la page (par défaut : `Vendors — {site name}`). Renvoyé par `VendorDirectorySeo::build_title()`. Inactif lorsqu'une extension SEO est active.

### `mhmrentiva_vendor_directory_meta_description`

Remplace la méta-description. Le filtre reçoit trois arguments — le texte par défaut, le nombre de vendeurs, le nombre de véhicules — afin que vous puissiez construire un texte adapté au contexte.

```php
add_filter('mhmrentiva_vendor_directory_meta_description',
    function (string $default, int $vendor_count, int $vehicle_count): string {
        return sprintf(
            'Antalya rent-a-car marketplace — %d aktif bayi, %d araç.',
            $vendor_count,
            $vehicle_count
        );
    },
    10,
    3
);
```

### `mhmrentiva_vendor_directory_seo_disable`

Interrupteur d'arrêt global pour l'émission du JSON-LD du schéma et du titre/de la description. Renvoie `false` par défaut ; définissez-le sur `true` pour le désactiver entièrement (généralement parce que votre thème gère à sa manière les métadonnées de l'annuaire).

```php
add_filter('mhmrentiva_vendor_directory_seo_disable', '__return_true');
```

## Restriction Pro à deux niveaux

L'Annuaire des vendeurs est une **fonctionnalité réservée à Pro** — elle nécessite l'indicateur `vendor_marketplace`. Les utilisateurs de Lite se heurtent à deux barrières :

1. **Barrière au moment de la distribution** — le gestionnaire `template_redirect` renvoie une erreur 404 WordPress pour les requêtes `/{base}/` lorsque `Mode::canUseVendorMarketplace()` vaut false. L'utilisateur voit la page 404 du thème.
2. **Barrière au moment du rendu** — l'utilisation manuelle du code court par les utilisateurs de Lite (bloc / widget / code court dans une page) renvoie une chaîne vide. Pas de fenêtre modale d'incitation à la mise à niveau, pas de journal d'erreurs, pas de HTML à moitié rendu.

Les invitations à la mise à niveau se trouvent sur `/pricing` et sur le code court existant `[mhmrentiva_pricing_table]`.

## États vides

| État | Rendu |
| :--- | :--- |
| Résultat de filtre vide (des vendeurs actifs existent, les filtres les excluent tous) | « Bu kriterlere uyan bayi bulunamadı. » + lien « Filtreleri Temizle » renvoyant vers `/{base}/` |
| Zéro à l'échelle du site (aucun vendeur actif nulle part) | « Henüz kayıtlı bayimiz yok. Yakında! » — personnalisable via un filtre |
| Utilisateur Lite | 404 WordPress (barrière de distribution) ou chaîne vide (placement manuel) |

## Voir aussi

- [Notes de version v4.38.0](/blog/rentiva-v4.38.0-release) — introduction initiale de la fonctionnalité
- [Notes de version v4.38.1](/blog/rentiva-v4.38.1-release) — parité du cycle de vie du nombre de véhicules, correction du typage strict de la pagination, garde-fous de parité SEO/cache
- [Code court du profil public du vendeur](./vendor-profile) — la page de destination vers laquelle renvoie chaque carte de l'annuaire
- [Code court du formulaire de candidature vendeur](./vendor-apply) — le formulaire d'inscription
- [Intégration des vendeurs](/docs/vendor/onboarding) — comment les vendeurs entrent dans l'annuaire au départ

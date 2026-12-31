---
title: "Profil public du vendeur"
description: "Guide d’utilisation et référence technique du module Profil public du vendeur — code court, bloc Gutenberg et widget Elementor."
sidebar_position: 26
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page documente le module Profil public du vendeur — la page de confiance publique sur laquelle arrivent les clients avant de réserver auprès d’un vendeur. Elle couvre l’utilisation opérationnelle, la référence complète des attributs, le comportement schema/SEO et les points d’extension pour les développeurs.

Introduit dans [v4.37.0](/blog/rentiva-v4.37.0-release) ; câblage du filtre de badge + repli sur les métadonnées d’avis ajoutés dans [v4.37.1](/blog/rentiva-v4.37.1-release) ; finitions UX (avatar, miniatures des véhicules, détection SEO, point de rupture mobile) dans [v4.37.2](/blog/rentiva-v4.37.2-release) ; correction de collision lors de la modification du slug par l’administrateur dans [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 👤 Profil public du vendeur

## Sommaire
- Présentation du module
- Structure des URL (`/vendor/{slug}/` EN, `/bayi/{slug}/` TR)
- Flux d’administration — slug, avatar, éligibilité au badge
- Utilisation en front-end (code court / bloc Gutenberg / widget Elementor)
- Référence des attributs (12 attributs)
- JSON-LD Schema.org `LocalBusiness` + détection des extensions SEO
- Points d’extension pour les développeurs (6 hooks de filtre)
- Comportement Lite ou Pro
- États vides

Le module Profil public du vendeur offre à chaque vendeur approuvé une page de confiance dédiée, accessible via une URL propre et facile à partager. Les visiteurs peuvent consulter l’identité du vendeur, le statut de son badge, un aperçu de sa flotte, ses avis récents et sa localisation avant de réserver — comblant ainsi le déficit de confiance entre « Je vois un véhicule qui me plaît » et « Je suis prêt à transmettre mes coordonnées à cette personne ».

## Présentation du module

Une **surface de conversion pour la place de marché**, et non un panneau d’administration. Le formulaire de candidature vendeur (`[rentiva_vendor_apply]`) gère l’intégration ; la page Espace vendeur (MHM Rentiva Pro 6.2.0+) gère les opérations. Le Profil public du vendeur est la vue publique en lecture seule qu’un client voit lorsqu’il clique sur « voir le vendeur » sur une fiche de véhicule ou qu’il y arrive via une recherche ou un partage.

Trois surfaces de rendu partagent un unique moteur de rendu canonique (contrat de parité de rendu) :

| Surface | Identifiant |
| :--- | :--- |
| Code court | `[rentiva_vendor_profile]` |
| Bloc Gutenberg | `mhm-rentiva/vendor-profile` (intitulé « MHM Vendor Profile ») |
| Widget Elementor | `mhmrentiva_vendor_profile` (intitulé « MHM Vendor Profile ») |

Le bloc et le widget délèguent au code court via `do_shortcode()`. Tout ce que rend le code court, le bloc et le widget le rendent à l’identique — pas de double chemin de code.

En plus du placement manuel, le module enregistre une **règle de réécriture** qui sert automatiquement une page complète à l’adresse `/{base}/{slug}/`. Dès qu’un slug est attribué à un vendeur (manuellement ou généré automatiquement), la page est accessible sans que vous ayez à créer une page WordPress pour elle.

## Structure des URL

Le segment de base est traduisible :

| Langue | URL |
| :--- | :--- |
| EN (par défaut) | `/vendor/{slug}/` |
| TR | `/bayi/{slug}/` (traduction `.po` de `_x('vendor', 'URL slug', ...)`) |
| Personnalisé | Remplacez-le avec le filtre `mhmrentiva_vendor_profile_url_base` |

Le slug est toujours en ASCII (latin) — `sanitize_title(remove_accents($display_name))`. Les diacritiques turcs du nom affiché (p. ex. « Akif Ötömötiv Şirketi ») sont convertis en ASCII (`akif-otomotiv-sirketi`) afin que l’URL fonctionne dans tous les navigateurs, clients e-mail et anciennes cibles de partage.

Les changements de slug génèrent une **redirection 301** permanente depuis l’ancienne URL — le slug précédent est ajouté à une métadonnée d’historique limitée à 10 entrées, et `VendorProfileRewrite::handle_request()` reconnaît les anciens slugs et redirige vers le slug actuel.

## Flux d’administration

### 1. Slug et avatar — profil utilisateur du vendeur

Allez dans **Utilisateurs → Modifier l’utilisateur** pour le vendeur. Trois nouveaux champs apparaissent sous « Réglages vendeur MHM Rentiva » :

- **Agence/localisation par défaut** — opérationnel, sans lien avec le profil public.
- **Avatar du vendeur** — image personnalisée téléversée via la médiathèque WP. Si ce champ est vide, le profil public se rabat sur Gravatar (e-mail correspondant), puis en dernier recours sur un avatar SVG déterministe à initiales dérivé du nom affiché (enregistré comme fichier dans `uploads/mhm-rentiva-avatars/` ; si l’écriture dans le dossier uploads est impossible, l’avatar par défaut de WordPress est utilisé) (ainsi, chaque vendeur obtient une identité visuelle distincte, indépendante du thème et sans silhouette anonyme).
- **Slug de l’URL du profil public** — à définir manuellement ou à laisser vide pour une génération automatique à partir du nom affiché. Le modifier crée automatiquement une redirection 301 depuis l’ancienne URL.

L’enregistrement passe par `VendorSlugManager::change_slug()` (depuis [v4.38.1](/blog/rentiva-v4.38.1-release)) afin que les suffixes de collision (`-2`, `-3`, ...) soient appliqués automatiquement lorsque deux vendeurs soumettent le même slug brut.

### 2. Éligibilité au badge — automatisée

Le badge « ✓ Vendeur vérifié » dépend entièrement de seuils. Un vendeur est vérifié lorsque **les trois** conditions sont remplies :

| Seuil | Par défaut | Clé de réglage |
| :--- | :--- | :--- |
| Ancienneté du compte (jours depuis l’approbation) | 180 | `vendor_badge_min_age_days` |
| Score de fiabilité (0-100) | 80 | `vendor_badge_min_score` |
| Réservations terminées (au total) | 10 | `vendor_badge_min_completed_bookings` |

Ajustez-les dans **MHM Rentiva → Réglages → Place de marché des vendeurs** (ou remplacez-les vendeur par vendeur avec le filtre `mhmrentiva_vendor_badge_eligibility`, voir Points d’extension pour les développeurs).

Les vendeurs qui n’ont pas atteint les trois seuils reçoivent à la place une étiquette « Yeni Bayi » — une présentation positive pour les nouveaux comptes, sans signal négatif dans un sens comme dans l’autre.

### 3. Bio, ville — reprises de l’intégration

La section « À propos » lit `_mhmrentiva_vendor_bio` (collecté lors de l’intégration). La ligne « 📍 Ville · Membre AAAA » de l’en-tête lit `_mhmrentiva_vendor_city` et `_mhmrentiva_vendor_approved_at`. Les vendeurs peuvent mettre à jour ces deux informations depuis leur tableau de bord à tout moment — les modifications invalident automatiquement le cache transitoire d’une heure.

## Utilisation en front-end

### Placement manuel (page ou article)

La plupart des installations laissent la règle de réécriture faire le travail : le slug d’un vendeur suffit, aucune page n’a besoin d’être créée. Mais vous pouvez aussi insérer le code court n’importe où :

```shortcode
[rentiva_vendor_profile slug="akif-otomotiv"]
```

Exemple configuré :

```shortcode
[rentiva_vendor_profile
    slug="akif-otomotiv"
    show_badge="yes"
    show_about="yes"
    show_vehicles="yes"
    max_vehicles="6"
    vehicle_sort="rating-newest"
    show_reviews="yes"
    max_reviews="10"
    show_location="no"]
```

Lorsque `slug` est vide ET que la page est routée par réécriture, le slug est lu automatiquement depuis la variable de requête `mhmrentiva_vendor_slug`.

### Bloc Gutenberg

Ajoutez le bloc **MHM Vendor Profile** depuis l’outil d’insertion (catégorie : Widgets). Les contrôles de l’inspecteur exposent chaque attribut du code court via des panneaux de l’inspecteur.

### Widget Elementor

Ajoutez le widget **MHM Vendor Profile** depuis le panneau Elementor (catégorie : MHM Rentiva). Les contrôles en parité automatique correspondent aux attributs du code court ; les contrôles de style standard du conteneur Elementor (marge, marge intérieure, couleur, typographie) enveloppent le HTML rendu.

## Référence des attributs

Les 12 attributs acceptent la forme canonique snake_case (utilisée par le code court) et un alias camelCase (utilisé par le bloc / widget). Le CAM (Canonical Attribute Mapper) de l’extension normalise les deux vers la même forme interne.

| Attribut | Par défaut | Type | Rôle |
| :--- | :--- | :--- | :--- |
| `slug` | vide | string | Slug du vendeur. Vide + page routée par réécriture : lecture depuis la variable de requête. |
| `show_badge` | `yes` | bool | Affiche l’étiquette « ✓ Vendeur vérifié » / « Yeni Bayi » dans l’en-tête. |
| `show_rating` | `yes` | bool | Affiche la barre de note globale (★★★★½ 4.6) et le nombre d’avis dans l’en-tête. |
| `show_about` | `yes` | bool | Affiche la section À propos (masquée si `_mhmrentiva_vendor_bio` est vide). |
| `show_vehicles` | `yes` | bool | Affiche la section de la grille des véhicules actifs. |
| `max_vehicles` | `6` | int (1-50) | Nombre maximal de fiches de véhicules affichées. Valeur ramenée dans la plage. |
| `vehicle_sort` | `rating-newest` | enum | Ordre de tri de la grille de véhicules. Actuellement un seul mode (note DESC, puis `post_date` DESC). |
| `show_reviews` | `yes` | bool | Affiche la section des avis récents. |
| `max_reviews` | `10` | int (1-50) | Nombre maximal d’avis affichés. Chaque avis renvoie vers le véhicule concerné. |
| `show_location` | `yes` | bool | Affiche la section Localisation dédiée (la ville). |
| `empty_vehicles_message` | vide | string | Remplace le texte « Ce vendeur ne propose actuellement aucun véhicule. ». |
| `empty_reviews_message` | vide | string | Remplace le texte « Aucun avis pour le moment. ». |
| `class` | vide | string | Classe(s) CSS supplémentaire(s) sur le conteneur. Plusieurs valeurs acceptées ; chacune est nettoyée individuellement. |

### Contrat de confidentialité

Les clés user_meta suivantes ne sont **jamais** affichées sur le profil public, même avec des combinaisons d’attributs extrêmes :

- `_mhmrentiva_vendor_phone` — collectée pour l’intégration du vendeur, réservée à l’administration (protection contre la collecte automatisée par les spammeurs).
- `_mhmrentiva_vendor_iban` — financière.
- `_mhmrentiva_vendor_account_holder` — financière.
- `_mhmrentiva_vendor_tax_number` — financière.

La classe `VendorProfileProvider` n’autorise (liste blanche) que les champs qui alimentent le tableau de rendu ; les champs sensibles ne sont pas lus. Le docblock du filtre `mhmrentiva_vendor_profile_data` avertit qu’injecter des valeurs sensibles via ce filtre les exposerait dans le transient d’une heure — gardez les callbacks du filtre en lecture seule.

## JSON-LD Schema.org `LocalBusiness` + détection des extensions SEO

Le module émet un bloc `<script type="application/ld+json">` avec un schéma `LocalBusiness` dans `<head>` pour chaque page de profil vendeur active. Champs renseignés :

- `@type: LocalBusiness`
- `name` (nom affiché, encodé en hexadécimal contre l’injection `</script>` — option JSON_HEX_TAG)
- `url` (URL canonique du profil)
- `address.addressLocality` (ville du vendeur, si elle est définie)
- `aggregateRating` (moyenne pondérée au niveau du vendeur + nombre d’avis, s’il existe au moins 1 avis)
- `image` (l’avatar du vendeur, s’il est défini, sous forme d’adresse de fichier ; jamais une adresse `data:`)

L’encodage JSON utilise `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — les caractères turcs sont préservés (`Ö` littéral), les injections `</script>` malveillantes sont encodées en hexadécimal.

Le titre de la page (`{vendor name} — {site name}`) et la méta-description (bio du vendeur, tronquée à 155 caractères à la fin d’un mot) sont émis **uniquement lorsqu’aucune extension SEO n’est active**. La détection couvre Yoast SEO, Rank Math, AIOSEO, SEOPress, The SEO Framework et SmartCrawl ; si l’une d’elles est active, notre émission du titre et de la description est désactivée (Google interdit les métadonnées en double, et ces extensions disposent d’interfaces de réglage plus riches).

La sortie JSON-LD Schema.org s’aligne également sur le filtre de balise canonique de l’extension SEO via `wpseo_canonical` (Yoast) et `rank_math/frontend/canonical` (Rank Math) avec la priorité `PHP_INT_MAX - 10`, afin que l’URL canonique reste cohérente.

## Ce qu’affiche le profil (6.7.0)

- **En-tête :** photo, nom, étiquette (**Vendeur vérifié** / **Nouveau vendeur**), note, ville, *Membre depuis (année)*, **Voir les véhicules** et, si la messagerie est couverte par la licence, **Poser une question**. La question est envoyée au vendeur et reste sur ce site (ou est adressée à l’équipe du site, avec le nom du vendeur ajouté, lorsque les questions des clients sont dirigées vers le site dans **Réglages > Messages**). Pour en savoir plus, consultez [Messages](../messages.md).
- **Véhicules (N) :** tous les véhicules actifs du vendeur, y compris ceux que personne n’a encore notés. Les `max_vehicles` premiers sont affichés ; **Afficher plus de véhicules (N)** en ajoute 24 à chaque fois.
- **Avis récents :** le nom de l’auteur de l’avis est abrégé en prénom suivi d’une initiale, comme sur la page du véhicule.
- **Localisation :** la ville (la section est activée par défaut).
- Le téléphone, l’IBAN et les informations fiscales ne sont jamais affichés. Le vendeur modifie la photo, l’adresse publique, la ville et le texte À propos dans **Mon profil** de l’espace vendeur ; voir [Gestion des vendeurs](/docs/vendor/vendor-management#vendor-panel).

## Points d’extension pour les développeurs

### `mhmrentiva_vendor_profile_url_base`

Remplace le segment de base de l’URL. Utile lorsque vous souhaitez un slug personnalisé comme `/dealers/` ou `/firmalar/`, quelle que soit la langue.

```php
add_filter('mhmrentiva_vendor_profile_url_base', function ($base) {
    return 'firmalar';
});
```

Le détecteur de changement de langue repérera la nouvelle valeur et régénérera automatiquement les règles de réécriture.

### `mhmrentiva_vendor_profile_data`

Filtre le tableau complet des données de rendu (identité, état du badge, liste des véhicules, agrégat des avis, données de schéma) avant l’exécution du template. Utilisez-le pour injecter des champs supplémentaires lus par un template partiel personnalisé, ou pour masquer des champs selon la page.

```php
add_filter('mhmrentiva_vendor_profile_data', function (array $data) {
    $data['custom_extra_text'] = 'Member of Antalya Tourism Association';
    return $data;
});
```

**En lecture seule par convention.** Injecter ici des valeurs sensibles les exposerait dans le cache transitoire d’une heure.

### `mhmrentiva_vendor_badge_eligibility`

Remplace le résultat du badge pour un vendeur donné. Usage typique : ignorer les seuils pour les vendeurs « mis en avant », ou retirer temporairement le badge d’un vendeur en cours d’examen.

```php
add_filter('mhmrentiva_vendor_badge_eligibility', function (bool $eligible, int $vendor_id, array $context) {
    if (in_array($vendor_id, get_option('featured_vendor_ids', []), true)) {
        return true;
    }
    return $eligible;
}, 10, 3);
```

`$context` contient `age_days`, `score`, `completed_bookings`.

### `mhmrentiva_vendor_completed_bookings_count`

Remplace le nombre total de réservations terminées utilisé par `VendorBadgeEligibility`. Le callback par défaut délègue à `ReliabilityScoreCalculator::count_completed_bookings()`. Remplacez-le pour une stratégie de comptage personnalisée (p. ex. ne compter que certaines catégories de produits).

### `mhmrentiva_vendor_profile_view_all_url`

Filtre la cible du lien « Voir tous les véhicules → » dans la section des véhicules. Lorsqu’elle est vide, le lien est masqué — utile pour les installations qui n’ont pas encore de page de résultats de recherche.

### `mhmrentiva_vendor_profile_seo_disable`

Interrupteur global pour l’émission du titre + de la méta-description. Renvoie `false` par défaut ; définissez-le sur `true` pour la désactiver entièrement (généralement parce que votre thème gère les métadonnées des vendeurs à sa manière).

```php
add_filter('mhmrentiva_vendor_profile_seo_disable', '__return_true');
```

## Comportement Lite ou Pro

Le Profil public du vendeur est une **fonctionnalité réservée à Pro** — elle nécessite le drapeau `vendor_marketplace`. Pour les utilisateurs Lite :

- La règle de réécriture est enregistrée, mais `template_redirect` renvoie une 404 pour Lite (`Mode::canUseVendorMarketplace()` renvoie false).
- L’utilisation manuelle du code court sur une page renvoie une chaîne vide.
- Le bloc et le widget Elementor n’affichent rien (ils délèguent au code court).

Les invitations à passer à Pro se trouvent sur `/pricing` et sur le code court `[mhmrentiva_pricing_table]` existant.

## États vides

| État | Rendu |
| :--- | :--- |
| Vendeur introuvable / suspendu / slug manquant | 404 WordPress (en-tête de statut 404, modèle 404 du thème) |
| 0 véhicule actif | « Ce vendeur ne propose actuellement aucun véhicule. » (personnalisable via `empty_vehicles_message`) |
| 0 avis | « Aucun avis pour le moment. » (personnalisable via `empty_reviews_message`) |
| 0 véhicule + 0 avis (nouveau vendeur) | Les deux états vides s’affichent. L’en-tête reste visible. L’étiquette « Yeni Bayi » apporte du contexte. |

## Voir aussi

- [Notes de version v4.37.0](/blog/rentiva-v4.37.0-release) — introduction initiale de la fonctionnalité
- [Notes de version v4.37.1](/blog/rentiva-v4.37.1-release) — correctif du câblage du badge + repli sur les métadonnées d’avis
- [Notes de version v4.37.2](/blog/rentiva-v4.37.2-release) — finitions UX (avatar, miniatures des véhicules, détection SEO, point de rupture mobile)
- [Notes de version v4.38.1](/blog/rentiva-v4.38.1-release) — correction de collision lors de la modification du slug par l’administrateur
- [Code court de l’annuaire des vendeurs](./vendor-directory) — la page catalogue qui liste tous les vendeurs actifs
- [Code court du formulaire de candidature vendeur](./vendor-apply) — le formulaire d’intégration
- [Intégration des vendeurs](/docs/vendor/onboarding) — guide opérationnel pour l’approbation des vendeurs

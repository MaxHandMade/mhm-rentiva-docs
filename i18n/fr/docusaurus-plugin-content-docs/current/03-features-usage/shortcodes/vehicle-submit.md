---
title: "Soumission de véhicules par les vendeurs"
description: "Guide d’utilisation et référence technique du module de soumission de véhicules par les vendeurs."
sidebar_position: 25
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module de soumission de véhicules par les vendeurs à titre de référence standard, en couvrant ses aspects techniques et opérationnels.
:::

# 🚗 Soumission de véhicules par les vendeurs

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module de soumission de véhicules par les vendeurs est conçu pour gérer et présenter aux visiteurs les processus de soumission de véhicules des **vendeurs** sur la plateforme MHM Rentiva.

## Utilisation

:::tip IMAGE À VENIR
Une capture d’écran montrant l’apparence front-end (côté visiteur) de ce module sera ajoutée ici.
:::

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_vehicle_submit]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Vendor Vehicle Submission »**.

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

### 🚗 Sélection des lieux et itinéraires de transfert (v4.23.0)

Depuis la v4.23.0, le formulaire de soumission de véhicule comprend des champs propres au module de transfert.

#### Sélection des lieux filtrée par ville
Les lieux de transfert sont automatiquement filtrés en fonction de la méta-valeur `_vendor_city` du vendeur. Ils sont interrogés via `LocationProvider::get_by_city()`. Les vendeurs ne peuvent voir et sélectionner que les lieux appartenant à leur propre ville.

- **Clé méta :** `_mhmrentiva_transfer_locations` (tableau)
- **Clé méta :** `_mhmrentiva_transfer_routes` (tableau)

#### Saisie du prix par itinéraire
Pour chaque itinéraire sélectionné, le vendeur peut saisir son propre prix dans la fourchette `min_price` / `max_price` définie par l’administrateur. Les prix hors de cette fourchette sont refusés.

- **Clé méta :** `_mhmrentiva_transfer_route_prices` (JSON)
- **Valeur de repli :** si aucun prix vendeur n’est défini, la valeur `base_price` de l’itinéraire est utilisée.

#### Capacité en passagers et en bagages
- **Capacité en passagers :** nombre maximal de passagers que le véhicule peut transporter.
- **Grands bagages :** capacité maximale en grandes valises.
- **Petits bagages :** capacité maximale en petits sacs/bagages à main.

#### Téléversement du document du véhicule (immatriculation)
Le vendeur peut téléverser le certificat d’immatriculation du véhicule via le formulaire. Le document est examiné par l’administrateur à des fins de vérification.

### 🖥️ Dans l’espace vendeur (6.7.0)

**+ Nouvelle annonce** dans l’espace vendeur ouvre ce formulaire à l’intérieur du panneau ([Vendor Management](/docs/vendor/vendor-management#vendor-panel)). Sections : **Détails du véhicule**, **Description courte**, **Prix et caractéristiques techniques**, **Type de service**, **Caractéristiques et équipements du véhicule** et **Documents et photos**.

- **Ville :** provient de **Mon profil** du vendeur et est en lecture seule (un lien mène au profil). Le serveur limite également la ville, le lieu et l’itinéraire à celle-ci.
- **Lieu de prise en charge :** demandé lorsque le vendeur dispose de lieux de location parmi lesquels choisir ; les véhicules uniquement destinés au transfert ne l’ont pas. La couleur et le kilométrage sont facultatifs. **Cylindrée (L)** n’est pas demandée pour un véhicule électrique.
- **Photos :** elles s’accumulent au fur et à mesure que le vendeur les ajoute ; la première est l’image principale, chacune peut être supprimée et un compteur indique combien ont été ajoutées (entre le minimum et le maximum définis sous **Réglages > Place de marché des vendeurs** ; 4 et 8 par défaut).
- **Documents :** le **Certificat d’immatriculation du véhicule** et l’**Assurance du véhicule** ne sont visibles que par l’administrateur du site.
- **Après l’envoi :** si des frais d’annonce s’appliquent, le vendeur est dirigé vers la page de paiement et l’annonce passe en examen une fois payée ; sinon, elle passe immédiatement en examen. Une fois approuvée, elle reste en ligne pendant la durée de l’annonce. **Aller à mes annonces** ramène au panneau.

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-vehicle-submit-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.
- **Champs de transfert :** affichés/masqués via une bascule JS lorsque le type de service est défini sur « Transfert » ou « Les deux ».

## Résumé de la section
- Le formulaire de soumission de véhicules par les vendeurs comprend, en plus des informations de base sur le véhicule, la sélection des lieux/itinéraires de transfert, la tarification par itinéraire et des champs de capacité.
- Le filtrage par ville garantit que les vendeurs ne peuvent voir que les lieux situés dans leur propre région.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Documentation du formulaire dans l’espace vendeur. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 27.03.2026 | 4.23.0 | Documentation de la sélection des lieux/itinéraires de transfert filtrée par ville, de la tarification par itinéraire, des champs de capacité et du téléversement de l’immatriculation. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et emplacement d’image ajouté. |

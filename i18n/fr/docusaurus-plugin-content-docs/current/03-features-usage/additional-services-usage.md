---
id: additional-services-usage
title: "Gestion des services supplémentaires"
sidebar_label: "Services supplémentaires"
sidebar_position: 9
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Les services supplémentaires constituent l'espace de gestion où vous définissez les produits qui apportent une valeur ajoutée aux réservations de location de véhicules (siège bébé, GPS, assurance tous risques, bagages au port, etc.). Accédez à cette section via **MHM Rentiva > Services supplémentaires**.

Ces services s'ajoutent au total de la réservation et améliorent l'efficacité opérationnelle.

---

## 🧺 Créer un nouveau service supplémentaire

Lors de l'ajout d'un produit ou d'un service, les paramètres suivants sont configurés :

- **Nom du service :** le nom que le client voit dans le panier (par ex. Siège bébé).
- **Description :** informations détaillées sur le produit et ses conditions d'utilisation.
- **Tarification :**
    - **Prix journalier :** facturé pour chaque jour de location (par ex. 50 $ / jour).
    - **Prix fixe :** facturé une seule fois par réservation (par ex. Pack assurance 500 $).
- **Service obligatoire :** lorsque cette case est cochée, le client ne peut pas finaliser une réservation sans ce service (par ex. Assurance standard).
- **Quantité maximale :** le nombre d'unités pouvant être sélectionnées pour un même véhicule (par ex. 2 sièges bébé au maximum). Elle s'applique également aux services supplémentaires de transfert : le sélecteur de transfert permet au client d'en choisir jusqu'à ce nombre.

---

### 🖼️ IMAGE : GESTION DES SERVICES SUPPLÉMENTAIRES
*(Liste des services supplémentaires et paramètres de tarification)*

---

## 🚘 Compatibilité des véhicules (attribution)

Tous les services ne conviennent pas forcément à chaque véhicule.
- **Spécifique au véhicule :** vous pouvez définir un service bagages pour 8 à 9 personnes réservé exclusivement au groupe « Minibus ».
- **Attribution globale :** certains services (par ex. autorisation de sortie internationale) sont automatiquement appliqués à l'ensemble de la flotte.

---

## 🛒 Sélection par le client et gestion du panier

Le client voit ces services sous forme de liste sur la page de détail du véhicule ou à l'étape de paiement.
- **Calcul en temps réel :** lorsqu'un service supplémentaire est sélectionné, le montant total se met à jour instantanément via Ajax.
- **Récapitulatif :** les services supplémentaires sélectionnés sont détaillés ligne par ligne à la fois dans l'e-mail du client et dans la fiche de réservation du panneau d'administration.

---

---

## 🆕 v4.36.0 — Contexte et type de tarification

À partir de la v4.36.0, chaque service supplémentaire dispose de deux nouveaux champs sur l'écran de modification :

### Contexte (taxonomie `mhmrentiva_addon_context`)

Une metabox à boutons radio dans le panneau latéral, avec trois options :

| Contexte | Signification |
| :--- | :--- |
| **Location uniquement** | Affiché uniquement dans le parcours de réservation de location |
| **Transfert uniquement** | Affiché uniquement dans le parcours de réservation de transfert (sélecteur en fenêtre modale) |
| **Les deux** | Affiché dans les deux parcours |

(Pro) Sous la zone **Contextes**, l'écran de modification du service supplémentaire propose également une option **Siège enfant : pour un transfert avec enfants, coché d'avance**. Lorsqu'elle est activée, le service supplémentaire est coché d'avance pour un transfert avec enfants et le client peut le décocher. **Note pour le client** est le texte affiché avec cette option ; laissez-le vide pour afficher la note par défaut concernant les sièges enfants.

- **Par défaut :** `Location uniquement` (les services supplémentaires existants sont migrés automatiquement vers cette valeur lors de la mise à jour)
- **Où le client le voit :**
    - Location : les cases à cocher existantes du formulaire de réservation. Sur un téléphone, un service supplémentaire avec quantité (un siège enfant, par exemple) garde son nom sur une seule ligne, et le sélecteur de quantité passe sur une deuxième ligne lorsque la ligne est étroite.
    - Transfert : une indication « + N services supplémentaires disponibles » au-dessus du bouton « Ajouter au panier » sur chaque carte de résultat de recherche ; un clic sur le bouton ouvre un sélecteur en fenêtre modale

La **Note pour le client** du siège enfant conserve les barres obliques inverses à l'enregistrement ; par exemple, `Isofix\Group 1` reste tel que saisi (depuis Pro 6.8.1).

### Type de tarification (post meta `_mhmrentiva_addon_pricing_type`)

Un champ de sélection dans la metabox principale, avec trois options :

| Type | Calcul | Valable pour |
| :--- | :--- | :--- |
| **Par réservation (fixe)** | `mhmrentiva_addon_price` (forfaitaire) | Les deux contextes |
| **Par jour** | `addon_price × rental_days` | Location |
| **Par passager** | `addon_price × (adults + children)` | Transfert |

- **Par défaut :** `Par réservation (fixe)` (les services supplémentaires existants sont migrés automatiquement)
- **Interface d'administration dynamique :** lorsque vous modifiez le bouton radio Contexte, le champ Type de tarification désactive les options incompatibles avec un suffixe `(incompatible with context)`. Piloté en JS, aucun enregistrement n'est nécessaire pour l'aperçu.
- **Garde-fou côté serveur :** si un contournement du JS parvient malgré tout à enregistrer une combinaison invalide (par ex. `Location uniquement` + `par passager`), le serveur rétablit le type de tarification sur `Par réservation (fixe)` et affiche une notification d'administration.

### Aperçu de la fenêtre modale de transfert

Lorsqu'un client clique sur « Ajouter au panier » sur un résultat de recherche de transfert et qu'au moins un service supplémentaire de contexte transfert existe :

```
┌─ Modal ──────────────────────────────────┐
│ Add-ons for your VIP transfer            │
│ İstanbul Havalimanı ➝ Taksim Ofis        │
├──────────────────────────────────────────┤
│ ☑ Welcome Banner (required)  +30 ₺       │
│ ☐ Child Seat                  +25 ₺      │
│ ☐ VIP Assistant   +15 ₺ × 3 yolcu = 45 ₺ │
├──────────────────────────────────────────┤
│ Vehicle 280 ₺ + add-ons 95 ₺ = 375 ₺     │
│           [ Cancel ]   [ Add to cart ]   │
└──────────────────────────────────────────┘
```

- Les services supplémentaires obligatoires apparaissent en haut, cochés d'avance et verrouillés.
- Le total se met à jour en direct à mesure que le client coche ou décoche les cases.
- « Annuler » ferme la fenêtre sans rien envoyer ; « Ajouter au panier » soumet la sélection avec les données de transfert existantes.
- Si aucun service supplémentaire de contexte transfert n'est configuré, la fenêtre modale n'est pas affichée et le comportement d'ajout direct existant reste inchangé.

### Migration

Lors du premier `init` après la mise à jour vers la v4.36.0, chaque enregistrement `vehicle_addon` hérité reçoit automatiquement :
- `addon_context = rental`
- `_mhmrentiva_addon_pricing_type = per_booking`

Cette opération est **idempotente** : une modification manuelle par l'opérateur (passage du contexte à `transfer` ou du type de tarification à `per_day`) n'est jamais écrasée lors des démarrages suivants. La migration est contrôlée par un indicateur d'option interne.

### Aucune limite de services supplémentaires

La version Lite n'impose **aucune limite au nombre de services supplémentaires**. Publiez-en autant que nécessaire ; la version Pro ne change rien à cela.

---

### Résumé de la section
- Proposez de nombreuses options de services pour créer des **sources de revenus supplémentaires**.
- Couvrez vos coûts grâce aux **stratégies de tarification** (par jour / fixe / par réservation / par passager).
- Utilisez la **présentation spécifique au véhicule** et le **ciblage par contexte** pour afficher les bons services supplémentaires dans le bon parcours.
- Les clients du transfert voient un **sélecteur en fenêtre modale** ciblé, avec des totaux en direct tenant compte des multiplicateurs.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | La note du siège enfant conserve les barres obliques inverses à l'enregistrement. |
| 01.12.2026 | 6.5.0 | Mise en page sur téléphone d'un service supplémentaire avec quantité. |
| 09.11.2026 | 6.3.1 | Correction : la note « Lite limitée à 4 services supplémentaires publiés » a été supprimée. La version Lite n'a aucune limite de services supplémentaires. |
| 29.04.2026 | 4.36.0 | Ajout de la taxonomie `mhmrentiva_addon_context` (location / transfert / les deux) et de `_mhmrentiva_addon_pricing_type` (per_booking / per_day / per_passenger). Sélecteur en fenêtre modale pour le transfert avec total en direct. Migration idempotente des données. |
| 19.03.2026 | 4.21.2 | Création du guide d'utilisation des services supplémentaires. |

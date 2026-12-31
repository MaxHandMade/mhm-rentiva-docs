---
title: "Formulaire de réservation"
description: "Guide d’utilisation et référence technique du module Formulaire de réservation."
sidebar_position: 8
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page décrit le module Formulaire de réservation en tant que référence standard, en couvrant à la fois ses aspects techniques et opérationnels.
:::

# 🚗 Formulaire de réservation

## Sommaire
- Utilisation
- Fonctionnalités
- Notes pour les développeurs

Le module Formulaire de réservation est conçu pour gérer et présenter les processus de **réservation** aux visiteurs sur la plateforme MHM Rentiva.

## Utilisation

![Vue front-end de ce code court](/img/docs/screens/sc-booking-form.webp)

Pour ajouter ce module à une page ou à un article, utilisez le code court ci-dessous :

```shortcode
[rentiva_booking_form vehicle_id=""]
```

Vous pouvez également l’insérer visuellement depuis l’éditeur de blocs Gutenberg en sélectionnant **« MHM Rentiva → Booking Form »**.

### Paramètres

Les paramètres suivants sont disponibles dans le code court :

| Paramètre | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Contrôle le comportement du filtre de **fonctionnalités** du module. |
| `start_date` | `(empty)` | Contrôle le comportement d’affichage **général** du module. |
| `end_date` | `(empty)` | Contrôle le comportement du **flux de travail** du module. |
| `show_vehicle_selector` | `1` | Contrôle le comportement d’affichage **général** du module. |
| `default_days` | `(from settings)` | Contrôle le comportement du **flux de travail** du module. |
| `show_addons` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `class` | `(empty)` | Contrôle le comportement de mise en page **générale** du module. |
| `redirect_url` | `(empty)` | Contrôle le comportement du **flux de travail** du module. |
| `enable_deposit` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `form_title` | `(empty)` | Contrôle le comportement du **contenu** du module. |
| `show_vehicle_info` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |
| `show_time_select` | `1` | Bascule de visibilité. `1` (activé) ou `0` (désactivé). |

### Acompte et solde restant

Lorsque **Solde restant** est réglé sur **En ligne, avant la fin de la période d’annulation gratuite** (voir [Solde restant](../../02-core-configuration/payments.md#remaining-payment)), l’option d’acompte indique « Payez l’acompte maintenant et le solde restant en ligne avant la fin de la période d’annulation gratuite ». L’option d’acompte n’est pas proposée lorsque la prise en charge a lieu dans un délai inférieur au nombre d’heures d’annulation gratuite plus 24 heures ; le client paie alors le montant total. Une réservation effectuée de cette manière est payée séparément : elle ne peut pas partager un panier avec d’autres articles, et les codes promo ne peuvent pas être utilisés.


## Fonctionnalités

### 📱 Design responsive
- **Mobile :** mise en page sur une seule colonne.
- **Tablette (moins de 782 px) :** affichage optimisé.
- **Ordinateur :** affichage complet avec le nombre de colonnes ou la largeur configurés.

### 🚀 Axé sur la performance
- **Mise en cache intelligente :** les requêtes de base de données sont optimisées et mises en cache par le système.
- **Chargement conditionnel :** les ressources statiques ne sont chargées que sur les pages où le module est utilisé.

## Bon à savoir

### Contrat de location
Si vous activez **Exiger le contrat de location** (voir [Réglages des réservations](../../02-core-configuration/booking-settings.md)), le formulaire affiche une section **Contrat de location** sous les services supplémentaires : une zone de texte défilante et une case à cocher **J’ai lu et j’accepte le contrat de location.**. Un client qui ne la coche pas voit le message « Pour finaliser votre réservation, acceptez le contrat de location. » et la réservation est refusée, dans le navigateur puis à nouveau sur le serveur. La date et l’heure de l’acceptation ainsi que la version du texte sont enregistrées avec la réservation. Le message s’affiche une seule fois, sous la zone de texte, et le focus clavier se place dessus.

Si vous modifiez le texte alors qu’un client a déjà la page ouverte (ou une copie en cache de celle-ci), sa soumission est refusée avec le message « Le contrat de location a changé. Rechargez la page et relisez-le avant de réserver. » et il relit le nouveau texte. Le contrat n’est pas affiché pour les réservations de transfert.

### Dates de restitution et de prise en charge
- Si la restitution est antérieure (ou identique) à la prise en charge, le formulaire affiche « La date de restitution doit être postérieure à la date de prise en charge. » et garde **Effectuer la réservation** verrouillé jusqu’à ce que les dates soient corrigées.
- Une heure de prise en charge déjà passée ne peut être ni tarifée ni réservée par un client : « L’heure de prise en charge est déjà passée. Veuillez choisir une date ou une heure ultérieure. » Un administrateur peut toujours saisir manuellement une réservation passée.

### Heures et dates acceptées par le formulaire
- Les heures de prise en charge et de restitution sont proposées par demi-heure, de sorte qu’une prise en charge à 10:30 choisie sur la page du véhicule est conservée.
- Si le formulaire est ouvert avec une date de prise en charge qui ne peut pas être réservée (passée, le jour même alors que cette option est désactivée, ou trop éloignée), il en indique la raison et démarre avec des dates vides.
- La date de restitution peut dépasser la limite de réservation à l’avance, dans la limite du nombre maximal de jours de location. Une location longue qui commence à l’intérieur de cette limite n’est pas raccourcie.
- Les visiteurs ne peuvent pas choisir un [véhicule d’exemple](../setup-wizard.md#sample-vehicles).

### Jours bloqués pour le véhicule
Une fois un véhicule choisi, les calendriers de prise en charge et de restitution affichent ce qu’affiche le calendrier de la page du véhicule. Les jours occupés par une autre réservation et les jours que vous avez fermés manuellement sont en rouge, barrés et ne peuvent pas être sélectionnés.

- **Prise en charge :** le jour où commence une autre location ne peut pas être sélectionné. Le jour où une location se termine (« libre après \<time> ») peut l’être.
- **Restitution :** une fois la prise en charge choisie, la période ne peut pas dépasser le premier jour bloqué. Les jours libres situés au-delà sont en gris : ils ne sont pas réservés, simplement hors d’atteinte avec cette prise en charge.
- Le jour où commence une autre location peut être le dernier jour de restitution si l’heure de restitution n’est pas postérieure à l’heure jusqu’à laquelle le calendrier indique ce jour comme libre : le début de cette location, ou plus tôt si vous avez défini un délai tampon entre les locations.
- Un jour comportant seulement un court blocage (quelques heures, par exemple une réservation saisie par le personnel) reste ouvert pour une restitution avant ce blocage et une prise en charge après celui-ci.

La vérification des conflits côté serveur reste inchangée.

### Lorsque le véhicule est déjà pris
Si le véhicule choisi est réservé pour ces dates, le formulaire affiche « Le véhicule sélectionné n’est pas disponible, mais nous pouvons vous proposer des véhicules similaires : » et liste les véhicules libres aux mêmes dates, chacun avec un bouton **Choisir ce véhicule** qui conserve les dates.

:::info Cache de page après la mise à jour vers 6.4.0
Videz votre cache de page une fois après la mise à jour. Voir [Performance et cache](../../06-faq/performance-cache.md).
:::

## Notes pour les développeurs

- **Structure HTML :** tous les conteneurs commencent par la classe `.mhm-rentiva-booking-form-wrapper`.
- **Personnalisation :** les variables CSS (`--mhm-color-primary`, etc.) sont héritées du fichier global `css-variables.css`.

## Résumé de la section
- La page Formulaire de réservation a été alignée sur la structure de documentation standard, avec des titres de référence cohérents.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 27.12.2026 | 6.8.0 | Heures par demi-heure ; une date de prise en charge refusée ouvre un formulaire vide avec la raison ; date de restitution au-delà de la limite de réservation à l’avance ; véhicules d’exemple. |
| 15.12.2026 | 6.6.2 | Les calendriers de prise en charge et de restitution affichent les jours occupés par une autre réservation et les jours fermés manuellement. |
| 02.12.2026 | 6.5.1 | Le message du contrat s’affiche une seule fois sous la zone de texte et prend le focus. |
| 18.11.2026 | 6.4.0 | Documentation du contrat de location, des contrôles de dates et des suggestions de véhicules similaires. |
| 01.12.2026 | 6.5.0 | Libellé et règles de l’option d’acompte avec paiement en ligne du solde restant. |
| 11.10.2026 | 6.2.0 | `min_days`, `max_days`, `show_payment_options` et `default_payment` supprimés : la version 6.2.0 ne les lit plus ; les réglages globaux s’appliquent toujours. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.0-docs | Page classée par ordre alphabétique et ajout d’un espace réservé pour l’image. |

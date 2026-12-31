---
id: transfer-settings
title: "Paramètres de transfert (configuration globale)"
sidebar_label: "Paramètres de transfert"
sidebar_position: 8
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit la classe `TransferSettings`, qui définit le comportement global du module de transfert (règles de paiement, taux d’acompte, types d’emplacements personnalisés et règles de prise en charge à l’aéroport).
:::

# ⚙️ Paramètres de transfert

`TransferSettings` est la classe centrale qui définit les règles financières et structurelles des opérations de transfert. Elle est entièrement intégrée à l’architecture moderne `SettingsHelper` et `SettingsCore` de MHM Rentiva.

---

## 🏗️ Groupes de paramètres et champs

La classe gère les paramètres suivants dans le panneau d’administration, sous l’ID `mhmrentiva_transfer_section` :

### 1. Comportement de paiement (type de paiement)
Détermine le modèle de paiement utilisé par le client lorsqu’il effectue une réservation de transfert :
- **Paiement intégral obligatoire :** le montant total est encaissé au moment de la réservation.
- **Acompte (pourcentage) :** seul un pourcentage défini (l’acompte) est encaissé. Un véhicule disposant de son propre taux d’acompte utilise ce taux à la place.

### 2. Taux d’acompte
Le taux appliqué lorsque le modèle de paiement est défini sur « Pourcentage ».
- **Par défaut :** 20 %
- **Plage :** 1 % – 100 % (validation `number_field` à typage sûr).

### 3. Types d’emplacements personnalisés
Types saisis manuellement pour répondre aux besoins opérationnels, en plus des types d’emplacements par défaut (Aéroport, Hôtel, etc.).
- **Format :** saisis via un `textarea_field`, une catégorie par ligne.
- **Exemple :** `Stadium`, `Exhibition Center`, `Yacht Marina`.

### 4. Prise en charge à l’aéroport
Une seconde section, `mhmrentiva_transfer_airport_section`, contient les règles applicables aux transferts qui partent d’un emplacement de type `airport`. Un type personnalisé nommé « Aéroport » n’est pas pris en compte ; seule la clé intégrée l’est.
- `mhmrentiva_transfer_free_wait_min` : minutes d’attente gratuites après l’heure d’atterrissage. 60 par défaut, limité à 0–240 (`WaitPolicy::MAX_FREE_MIN`).
- `mhmrentiva_transfer_wait_fee` : un montant par tranche de 15 minutes dans la devise du site, affiché à titre informatif et versé au chauffeur. Vide par défaut. Il est lu avec `CurrencyHelper::to_amount()` (ainsi « 12,5 » vaut 12.5), et une valeur qui n’est pas supérieure à 0 ou qui dépasse 100000 est enregistrée vide.
- `mhmrentiva_transfer_ask_flight` : indique si le champ facultatif du numéro de vol est affiché. Activé par défaut.

`WaitPolicy::current()` lit ces valeurs en direct. `WaitPolicy::for_booking( $id )` renvoie les valeurs avec lesquelles une réservation a été créée (`_mhmrentiva_free_wait_min`, `_mhmrentiva_wait_fee`, `_mhmrentiva_wait_fee_currency`), de sorte qu’une modification ultérieure des paramètres ne réécrit pas ce qui a été affiché à un client existant.

---

## 🛠️ Intégration technique

### Enregistrement
Les champs de paramètres sont enregistrés avec un typage sûr via `SettingsHelper` :

```php
SettingsHelper::select_field(
    $page_slug,
    'mhmrentiva_transfer_deposit_type',
    __( 'Payment Type', 'mhm-rentiva' ),
    $options,
    $description,
    self::SECTION_TRANSFER
);
```

### Accesseurs
Des méthodes statiques sont disponibles pour accéder de manière sûre à ces paramètres depuis d’autres parties du code :
- `TransferSettings::get_deposit_type()`
- `TransferSettings::get_deposit_rate()`
- `WaitPolicy::current()`, `WaitPolicy::for_booking( $booking_id )` et `WaitPolicy::ask_flight()` pour les valeurs liées à l’aéroport

---

## 🛡️ Règles de validation

- **Assainissement :** les valeurs de type chaîne sont filtrées via `sanitize_text_field` ; les valeurs de zone de texte via `sanitize_textarea_field`.
- **Validation :** les champs numériques sont convertis en entiers via `absint` et ne peuvent pas dépasser les valeurs min/max définies.

## Résumé de la section
- Toutes les règles globales du module de transfert sont gérées par cette classe.
- Les paramètres sont présentés sous forme de section intégrée dans la page des paramètres généraux de MHM Rentiva.
- Les règles de paiement sont référencées directement par `TransferBookingHandler`.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Ajout des paramètres de prise en charge à l’aéroport ; plage du taux d’acompte corrigée à 1–100. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Mise à jour de la classe TransferSettings pour refléter les modèles de paiement et les types d’emplacements. |

---
id: payout-csv-exporter
title: "Exportateur CSV des versements (reporting)"
sidebar_label: "Exportateur CSV des versements"
sidebar_position: 13
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite l’installation de Pro aux côtés de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit le fonctionnement technique et les règles de sécurité des données du composant `PayoutCsvExporter`, qui permet l’export groupé des enregistrements financiers de versement.
:::

# 📊 Exportateur CSV des versements

`PayoutCsvExporter` est une classe utilitaire employée par les administrateurs pour auditer l’historique des versements ou récupérer des données en masse pour les intégrations bancaires. Elle transmet les données en flux directement au navigateur sans les charger en mémoire, ce qui garantit des performances élevées.

---

## 🛠️ Fonctionnement technique

### 1. Accès et sécurité
L’opération d’export s’exécute via un hook WordPress standard `admin_post` :
- **Point de terminaison :** `/wp-admin/admin-post.php?action=mhmrentiva_export_payouts`
- **Vérification des capacités :** seuls les utilisateurs disposant de la capacité `manage_options` (administrateur) peuvent y accéder.
- **Vérification du nonce :** la validité de la requête est vérifiée au moyen d’un **nonce WP** associé à la clé `mhmrentiva_export_payouts`.

### 2. Format des données (compatibilité Excel)
Le système utilise l’**UTF-8 avec BOM (Byte Order Mark)** pour que les fichiers CSV s’ouvrent correctement dans Excel :
- **BOM :** la séquence de caractères `\xEF\xBB\xBF` est ajoutée au début du fichier.
- **Délimiteur :** la virgule standard (`,`) est utilisée comme délimiteur.
- **Échappement des formules :** chaque cellule est soumise à la même règle que les autres exports Pro (`CsvCell`). Une cellule qui commence par `=`, `+`, `-` ou `@` (y compris après des caractères invisibles, ou après un `;`, un `,`, une tabulation, un `|` ou un saut de ligne à l’intérieur de la cellule) reçoit un `'` en préfixe, afin qu’un tableur l’ouvre comme du texte. Les noms de vendeurs sont le type de valeur que cette règle protège.

---

## 📋 Structure des colonnes CSV (correspondance)

Les colonnes du fichier exporté et leurs sources sont les suivantes :

| Nom de la colonne | Source des données | Description |
| :--- | :--- | :--- |
| `Payout ID` | `Post ID` | Identifiant unique attribué par le système. |
| `Vendor Name` | Nom d’affichage `WP_User` | Nom complet du vendeur payé. |
| `Amount` | `_mhmrentiva_payout_amount` | Montant du versement (format décimal). |
| `Currency` | Devise WC | Devise de base de WooCommerce. |
| `CPT Status` | `post_status` | Statut côté WordPress (en attente, approuvé, etc.). |
| `Processor Status`| `_mhmrentiva_payout_status` | Code de statut renvoyé par le processeur de paiement (n/a si en attente). |
| `Requested At` | `post_date_gmt` | Horodatage UTC de la demande. |

---

## 🔒 Protocoles de sécurité

### Masquage des PII (données personnelles)
Les exports CSV étant conçus pour l’audit financier, les informations sensibles des vendeurs (IBAN, numéro fiscal) ne sont pas incluses par défaut dans cet export. Ces données ne sont accessibles que via la couche de métadonnées chiffrée de l’enregistrement de versement.

### Journalisation
Chaque opération d’export est enregistrée dans la table `mhmrentiva_payout_audit` avec l’action « export_triggered ». Il est ainsi possible de retracer dans le système d’analyse forensique qui a téléchargé les données, et quand.

---

## 💡 Notes pour les développeurs

Utilisez la méthode suivante côté PHP pour générer dynamiquement le lien d’export :

```php
// Get a secure (Nonce-protected) Export URL
$export_url = \MHMRentiva\Admin\PostTypes\Payouts\PayoutCsvExporter::get_export_url();
```

## Résumé de la section
- `PayoutCsvExporter` utilise la méthode de **streaming** pour les volumes de données importants.
- L’ensemble de l’opération est protégé par des vérifications de **nonce** et de **capacités**.
- Les exports sont au format **prêt pour Excel (UTF-8 BOM)**.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Échappement des formules dans chaque cellule documenté. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour pour refléter la logique de streaming et la structure BOM pour Excel dans PayoutCsvExporter. |

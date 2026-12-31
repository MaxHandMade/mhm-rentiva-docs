---
id: export
title: "Exporter"
sidebar_position: 13
slug: /features-usage/export
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en plus de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

L’écran d’export écrit vos données de location dans un fichier à des fins d’analyse, de comptabilité ou de sauvegarde. Ouvrez-le depuis **MHM Rentiva > Exporter**, ou via le bouton **Exporter** en haut à droite de la liste des réservations.

:::info Qui peut exporter
Seuls les utilisateurs disposant de la permission **manage options** (administrateurs) peuvent ouvrir l’écran, télécharger un fichier ou utiliser ses routes REST. Un rôle qui ne dispose que de la permission « export » de WordPress est refusé avec une erreur 403.
:::

---

## Choisir ce qu’il faut exporter

Trois onglets, chacun avec le nombre d’enregistrements qu’il contient :

1. **Réservations :** les enregistrements de réservation avec les détails du client, du véhicule et du paiement.
2. **Véhicules :** l’inventaire des véhicules, leurs caractéristiques et leurs prix.
3. **Journaux de l’application :** les enregistrements du journal de l’application.

L’onglet choisi est conservé dans l’adresse de la page.

![Écran d’export](/img/docs/screens/export-screen.webp)

*Export : onglets, filtres, prévisualisation, zone du fichier et historique des exports*

---

## Filtres

La zone **Quelles réservations / Quels véhicules / Quels enregistrements** restreint le contenu du fichier. Un filtre vide prend tous les enregistrements.

| Onglet | Filtres |
| :--- | :--- |
| **Réservations** | **Créé durant** (Toutes les dates, Aujourd’hui, Hier, 7 derniers jours, 30 derniers jours, Ce mois-ci, Le mois dernier, Cette année, L’année dernière, ou Période personnalisée avec une date de début et une date de fin), **Statut de la réservation**, **État du paiement**, **Mode de paiement** |
| **Véhicules** | **Catégorie**, **État de publication** (Publié ou Tous les états), **Propriétaire** (Tous les propriétaires, Ce site ou Vendeurs) |
| **Journaux de l’application** | **Créé durant** |

Le filtre de date porte sur le jour de création de l’enregistrement, dans le fuseau horaire de votre site. Une date de début postérieure à la date de fin est refusée avant tout envoi. Sur un téléphone, la zone des filtres peut être repliée.

## Prévisualisation

**Prévisualiser** affiche le nombre d’enregistrements correspondants et un échantillon de cinq lignes (un échantillon de réservations ne contient aucune coordonnée). La modification d’un filtre efface la prévisualisation, de sorte qu’un ancien décompte ne côtoie jamais de nouveaux filtres.

Si rien ne correspond, l’écran l’indique (pour les réservations, il précise aussi la date de la première réservation confirmée) et le bouton de téléchargement affiche **Rien à télécharger**. Un fichier vide n’est jamais téléchargé ; si vous soumettez malgré tout une sélection vide, vous revenez à l’écran avec un avertissement.

## La zone du fichier

- **Format :** **CSV** (s’ouvre dans Excel, Numbers et Google Sheets) ou **JSON** (pour transférer les données vers un autre système).
- **Colonnes du fichier :** la liste des colonnes que contiendra le fichier.
- **Télécharger :** le bouton indique le nombre d’enregistrements contenus dans le fichier, une fois la prévisualisation effectuée.

### Fichiers CSV

- UTF-8 avec marque d’ordre des octets (BOM), afin qu’Excel lise correctement les lettres accentuées.
- **Les en-têtes sont dans la langue du site.** Les dates et heures sont exprimées à l’**heure de votre site**, au format `2026-11-30 14:30`. Les montants ont deux décimales ; les identifiants et les montants restent des nombres.
- Les fichiers de réservations contiennent : ID, Créé, Statut, État du paiement, Passerelle, Véhicule, Prise en charge, Restitution, Lieu de prise en charge, Lieu de restitution, Position du véhicule (aujourd’hui), Total, Montant payé, Devise, Nom du client, E-mail du client et Téléphone du client. Les **lieux** de prise en charge et de restitution ne sont renseignés que pour les réservations de transfert. **Position du véhicule (aujourd’hui)** correspond à l’emplacement de location du véhicule aujourd’hui, et non au moment de la réservation ; elle est vide pour les transferts.
- **Neutralisation des formules :** une cellule qu’un tableur pourrait exécuter comme une formule (elle commence par `=`, `+`, `-` ou `@`, avec ou sans caractères invisibles devant) est précédée d’un `'`, afin de s’ouvrir en texte brut. La même vérification s’applique après un `;`, un `,`, une tabulation, un `|` ou un saut de ligne à l’intérieur d’une cellule, car les tableurs de certaines langues (comme le turc et l’allemand) découpent un fichier CSV au niveau de `;`. Cela s’applique à tous les fichiers CSV et XLS générés par Pro : exports, fichiers de rapports et CSV des versements.

### Fichiers JSON

- Les noms de champs sont en anglais et fixes. Les dates sont au format ISO 8601 avec le décalage horaire de votre site ; les nombres sont des nombres.
- Un export JSON n’est pas limité à 50 lignes, et son nombre d’enregistrements est égal à celui de la prévisualisation.

:::caution Clés JSON obsolètes, supprimées en 7.0
Les fichiers JSON de réservations et de journaux contiennent encore l’ancienne clé `date` (et, pour les réservations, l’ancien bloc `contact`) à côté des nouvelles clés `created` et `customer_name`, `customer_email`, `customer_phone`. Les anciennes clés seront supprimées en 7.0 ; lisez les nouvelles.
:::

---

## Historique

Chaque fichier que vous téléchargez est ajouté au tableau **Historique** : sa date, le type d’enregistrement, le format, le nombre de lignes et l’utilisateur. Le tableau conserve les **50 derniers** exports. **Supprimer** retire uniquement une entrée de l’historique ; le fichier lui-même n’est pas supprimé.

---

## Pour les développeurs

Routes sous `/wp-json/mhm-rentiva/v1/admin/export/` (toutes nécessitent `manage_options`) :

- `GET history` renvoie l’historique.
- `DELETE {id}` supprime une entrée de l’historique.
- `POST preview` renvoie le nombre d’enregistrements et un échantillon de cinq lignes pour le type et les filtres sélectionnés.

Le fichier lui-même est obtenu par un simple envoi de formulaire POST vers `admin-post.php` (action `mhmrentiva_export`) avec un nonce.

---

### Résumé de la section
- Exportez les Réservations, les Véhicules ou les Journaux de l’application au format CSV ou JSON, avec des filtres et une prévisualisation.
- Seuls les administrateurs (manage options) peuvent exporter ; tous les fichiers de tableur neutralisent les formules.
- Les sélections vides ne téléchargent rien ; l’historique conserve les 50 derniers exports.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Export reconstruit : onglets Réservations, Véhicules et Journaux de l’application, filtres, prévisualisation, zone du fichier, historique des 50 derniers exports. Permission manage options requise. Dates CSV à l’heure du site, nouvelles colonnes de réservation, en-têtes dans la langue du site, corrections JSON, neutralisation des formules dans tous les fichiers CSV et XLS. Bouton Exporter dans la liste des réservations. |
| 12.05.2026 | 4.52.0 | Migration complète vers une SPA React. Prévisualisation des enregistrements en direct, historique des exports via REST avec suppression par entrée, téléchargement CSV via admin-post.php conservé. Environ 780 lignes de rendu PHP hérité supprimées. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 26.03.2026 | 4.23.0 | 4 bogues critiques de l’export corrigés (post_type, nombre d’enregistrements, suppression de l’historique, erreur de type PHP 8). |
| 19.03.2026 | 4.21.2 | Modules d’export, options de filtre et historique des exports expliqués d’après l’interface réelle. |
| 26.02.2026 | 4.21.0 | Version initiale créée. |
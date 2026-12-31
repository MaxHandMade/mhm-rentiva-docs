---
id: framework-architecture
title: "Architecture du framework de location (Leasing Framework)"
sidebar_label: "Architecture et personnalisation"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page explique comment MHM Rentiva gère son modèle d’actifs de location, les différences techniques entre les versions Lite et Pro, ainsi que le système d’attributs flexible.
:::

# 🏗️ Architecture du framework de location

MHM Rentiva n’est pas seulement une extension de location de véhicules ; c’est un **framework de location** flexible qui peut être personnalisé pour des voitures, des vélos, des bateaux ou des actifs de location similaires.

## 🛠️ Architecture modulaire (Lite ou Pro)

La version Lite ne comporte aucune couche de licence. L’ancienne classe `MHMRentiva\Admin\Licensing\Mode` a été supprimée de Lite dans la version 5.2.0, et avec elle toutes les limites de capacité : Lite n’impose **aucune limite de véhicules, de réservations, de clients, de galerie ni de services supplémentaires**.

La gestion des licences se trouve uniquement dans le module complémentaire MHM Rentiva Pro. Pro vérifie son propre contrôle, `MHMRentiva\Pro\Edition`, avant d’enregistrer chacun de ses modules.

### 📊 Fonctionnalités de la licence Pro
| Module Pro | Contrôle |
| :--- | :--- |
| Place de marché des vendeurs, versements, rapports des vendeurs, cycle de vie des annonces | `Edition::canUseVendorMarketplace()` (fonctionnalité de licence `vendor_marketplace`) |
| Messages | `Edition::canUseMessages()` (`messaging`) |
| Rapports | `Edition::canUseAdvancedReports()` (`advanced_reports`) |
| Exportation étendue (CSV et JSON) | `Edition::canUseExport()` (`export`) |
| Outils RGPD | `Edition::canUseGdpr()` (`gdpr_tools`) |
| Transfert VIP | `Edition::isPro()` (toute licence active) |

Le serveur de licences émet également `full_rest_api` et `custom_emails`, mais aucun code ne les lit : ils ne débloquent rien.

---

## 🧬 Séparation entre champs principaux et attributs

La plateforme répartit les données en deux groupes principaux selon leur priorité opérationnelle :

### 1. Champs principaux
:::danger Ne peuvent pas être supprimés / désactivés
Ces champs sont indispensables au moteur de calcul des tarifs, de réservation et de facturation du système.
:::
- **Tarification :** prix de base journalier et taux de taxe.
- **Disponibilité :** contrôle du stock basé sur le calendrier.
- **Identité de l’actif :** plaque d’immatriculation, numéro de série ou identifiant unique.

### 2. Champs d’attributs
:::tip Personnalisables
Champs pouvant être ajoutés ou entièrement supprimés selon le modèle économique.
:::
- **Détails de l’actif :** type de carburant, transmission, nombre de places.
- **Paramètres supplémentaires :** champs gérés via `MHMRentiva\Core\Attribute\AllowlistRegistry` et utilisables comme paramètres dans les codes courts.

---

## 🧩 Flexibilité des modules (Clean Slate)

L’extension applique une politique de **« Clean Slate »** (table rase). Cela vous permet de simplifier l’interface en désactivant les fonctionnalités dont vous n’avez pas besoin :

- **Réglages de l’extension :** les champs inutilisés peuvent être masqués dans les onglets sous `MHM Rentiva > Réglages`.
- **Pipeline de l’interface :** lorsqu’un champ est masqué, il est automatiquement retiré à la fois des formulaires d’administration et du tableau des caractéristiques en façade.

## Résumé de la section
- Le système applique des limites via la classe `Mode`.
- **Pro** supprime toutes les limites techniques, permettant une montée en charge illimitée.
- L’architecture s’adapte à des modèles de location au-delà des véhicules (en modifiant les attributs techniques).

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 09.11.2026 | 6.3.1 | Correction : le tableau des capacités de Lite (3 véhicules, 50 réservations…) a été supprimé ; ces limites et la classe `Mode` ont quitté Lite dans la version 5.2.0. Les contrôles Pro `Edition` et leurs fonctionnalités de licence sont listés à la place. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec les limites Lite/Pro et les détails actuels de l’architecture. |

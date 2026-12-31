---
id: technical-architecture
title: "Architecture des modules de MHM Rentiva"
sidebar_label: "Architecture des modules"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Ce document rassemble, à titre de référence technique, les limites de responsabilité, le flux de données et la hiérarchie des dépendances entre services des modules de MHM Rentiva.
:::

# 🧱 Architecture des modules de MHM Rentiva

MHM Rentiva est construit selon une approche de **« monolithe modulaire »** (Modular Monolith). Chaque module est conçu comme un « Service » ou un « Manager » autonome, mais l’ensemble du système est coordonné par la classe racine `MHMRentiva\Plugin` (graphe de services).

## 🚀 Graphe de services et amorçage

Pour des raisons de performance et de prévisibilité, l’extension suit un ordre strict d’initialisation des services. La méthode `Plugin::initialize_services()` gère cette hiérarchie.

### 📊 Hiérarchie entre les modules

```mermaid
graph TD
    A[Plugin::bootstrap] --> B[Core Services]
    B --> C[Post Types & Taxonomy]
    C --> D[Admin Services]
    C --> E[Frontend Services]
    D --> F[Financial Services]
    E --> G[Booking & Layout]
    F --> H[Vendor & Payout]
```

---

## 📂 Catégories de modules et responsabilités

| Catégorie | Espace de noms | Responsabilité |
| :--- | :--- | :--- |
| **Core** | `MHMRentiva\Core` | Base de données (migrations), sécurité (gouvernance), vérifications de licence (Licensing). |
| **Admin** | `MHMRentiva\Admin` | Interfaces d’administration, tableaux de listes (ListTables), pages de réglages. |
| **Financial** | `MHMRentiva\Core\Financial` | Écritures du registre comptable (Ledger), politiques de commission, gestion des versements. |
| **Mise en page** | `MHMRentiva\Layout` | Validation du manifeste, importation atomique, gestion des jetons de design. |
| **API** | `MHMRentiva\Api` | Points de terminaison de l’API REST, gestionnaires de webhooks et sorties JSON. |

---

## 🛠️ Principes architecturaux fondamentaux

### 1. Singleton et accès statique
Les classes principales (par exemple `Plugin.php`) utilisent le patron Singleton. Cela empêche les services d’être initialisés plus d’une fois par requête et optimise l’utilisation de la mémoire.

### 2. Injection de dépendances (couplage faible)
Les modules ne sont pas fortement couplés les uns aux autres. L’exécution ou non d’un module est déterminée dynamiquement par des vérifications `is_class_available()` et par le contrôle de licence.

### 3. Architecture événementielle (hooks)
Le système est extensible grâce à l’écosystème `add_action` et `add_filter` de WordPress. Par exemple, lorsqu’une réservation est finalisée (`mhmrentiva_booking_completed`), les écritures financières (Ledger) sont déclenchées automatiquement.

---

## 🛡️ Sécurité et conformité

Chaque module doit respecter les protocoles de sécurité suivants :
- **Assainissement (Sanitization) :** toutes les entrées sont nettoyées via des classes utilitaires telles que `Sanitizer::text_field_safe()`.
- **Nonce et capacités :** les vérifications `current_user_can()` et `check_admin_referer()` sont la norme pour chaque requête côté administration.
- **Journaux d’audit :** chaque opération financière ou architecturale critique est enregistrée via `AdvancedLogger`.

## Résumé de la section
- Le système repose sur un graphe basé sur les services (Service Graph).
- Le module **Core** constitue la fondation, à la base, qui soutient l’ensemble du système.
- La communication entre modules s’effectue par des hooks (approche événementielle) ou par des appels à des services centraux.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Documentation traduite en anglais. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec les détails sur le graphe de services et le monolithe modulaire. |

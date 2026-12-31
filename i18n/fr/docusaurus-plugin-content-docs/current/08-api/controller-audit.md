---
id: controller-audit
title: "Architecture des contrôleurs et logique métier"
sidebar_label: "Audit des contrôleurs"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
MHM Rentiva vise à déléguer la logique métier à des classes de service afin d’éviter l’anti-pattern du « Fat Controller ». Cette page est un rapport d’audit technique des contrôleurs actuels.
:::

# 🧬 Architecture des contrôleurs et de la couche de services

L’architecture de l’extension repose sur le principe que les contrôleurs se contentent de recevoir les requêtes, d’effectuer les vérifications d’autorisation et de déléguer le travail aux classes de service concernées.

---

## 🏗️ 1. Modèles de conception des contrôleurs

Toutes les classes `*Controller.php` doivent respecter les règles suivantes :
- **Présentation uniquement :** elles ne doivent effectuer aucun calcul de données.
- **Validation :** elles doivent valider les données d’entrée de la requête.
- **Autorisation :** elles doivent effectuer les vérifications de capacités via `current_user_can` ou `SecurityHelper`.

---

## 📊 2. Rapport sur les contrôleurs AJAX

### A. AnalyticsController (contrôleur léger)
- **Fichier :** `src/Core/Dashboard/AnalyticsController.php`
- **Rôle :** traite les requêtes de statistiques.
- **Logique métier :** les données de chiffre d’affaires, de taux d’occupation et de graphiques se trouvent entièrement dans `AnalyticsService`.
- **Résultat :** ✅ **Conforme aux standards.**

### B. PayoutAjaxController (contrôleur léger)
- **Fichier :** `src/Core/Financial/PayoutAjaxController.php`
- **Rôle :** initie les demandes de versement.
- **Logique métier :** les classes `PayoutService` et `AtomicPayoutService` (Transaction) exécutent l’opération.
- **Résultat :** ✅ **Conforme aux standards.**

---

## 🌐 3. Rapport sur les contrôleurs REST

### A. HealthController (statut d’audit)
- **Fichier :** `src/Api/REST/HealthController.php`
- **Observation :** certaines requêtes de vérification de l’état de la base de données se trouvent directement dans le contrôleur.
- **Recommandation :** la migration de cette logique vers une classe `SystemHealthService` est prévue.
- **Résultat :** ⚠️ **Amélioration en attente.**

### B. PayoutCallbackController (contrôleur de transactions)
- **Fichier :** `src/Api/REST/PayoutCallbackController.php`
- **Rôle :** traite les callbacks de paiement avec leurs justificatifs.
- **Sécurité :** la vérification de la signature HMAC est gérée de manière centralisée via `AuthHelper`.
- **Résultat :** ✅ **Conforme aux standards.**

---

## 🛠️ 4. Standards et recommandations d’architecture

Les méthodes suivantes sont utilisées pour standardiser la gestion des erreurs :
1. **`ErrorHandler::format_error()` :** toutes les réponses d’erreur sont standardisées au moyen de cette méthode.
2. **Classes DTO :** lors du renvoi de charges utiles JSON volumineuses, des classes DTO sont utilisées à la place de tableaux afin de garantir un contrat de données.
3. **`Sanitizer::*` :** toutes les variables entrantes passent par la couche d’assainissement au lieu d’être traitées comme des données brutes.

## Résumé de la section
- Les contrôleurs restent « légers ».
- La logique métier est centralisée dans les classes « Service ».
- La sécurité de l’API est assurée par `AuthHelper` et `SecurityHelper`.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout du rapport d’audit des contrôleurs et des modèles de conception. |

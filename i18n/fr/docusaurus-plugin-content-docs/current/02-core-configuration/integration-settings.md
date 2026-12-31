---
id: integration-settings
title: "Réglages d’intégration (API REST)"
sidebar_label: "Réglages d’intégration"
sidebar_position: 13
slug: /core-configuration/integration-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’onglet Réglages d’intégration est la section où vous gérez l’infrastructure de l’API REST qui permet à MHM Rentiva de communiquer avec des applications externes (applications mobiles, sites web tiers, etc.). Vous y accédez via **MHM Rentiva > Réglages > Réglages d’intégration**.

---

## ⚡ Configuration de l’API REST

Paramètres essentiels de l’API pour préserver les performances et la sécurité du système :

### 1. Limitation du débit
- **Limitation du débit de l’API :** restreint la fréquence des requêtes afin d’empêcher toute utilisation malveillante.
- **Limite de requêtes authentifiées :** nombre maximal de requêtes par minute pour les utilisateurs authentifiés (par ex. 60).
- **Limite de requêtes publiques :** nombre maximal de requêtes par minute pour les visiteurs anonymes (par ex. 10).

### 2. Réglages des jetons
- **Expiration du jeton (heures) :** durée de validité des clés API émises (par ex. 24 heures).
- **Actualisation du jeton :** permet de remplacer les anciens jetons par de nouveaux, en assurant la continuité de la session.

### 3. Réglages de sécurité
- **Exiger HTTPS :** impose le chiffrement SSL pour toutes les communications de l’API.
- **Filtre User-Agent :** bloque les robots et les outils d’extraction de données tels que `curl` et `wget`.
- **Liste blanche d’adresses IP :** limite l’accès à certaines adresses IP uniquement (liste séparée par des virgules).

### 4. Mise en cache de l’API
- Stocke les réponses de l’API pendant une durée définie (en secondes) afin de réduire la charge sur la base de données.

---

## 🔑 Jetons d’accès sécurisés à l’API

Créez ici des clés d’accès personnalisées pour permettre à des applications externes d’accéder à vos données :

- **ID client :** nom indiquant à quelle application la clé est destinée (par ex. « Application Android »).
- **Niveau d’autorisation :**
    - **READ :** peut uniquement lister les données.
    - **WRITE :** peut créer ou mettre à jour des réservations.
    - **ADMIN :** accès complet.

---

### 🖼️ IMAGE : PANNEAU DE GESTION DE L’API
*(Onglet Réglages > Réglages d’intégration, zone de limitation du débit et de gestion des clés API)*

---

## 📚 Référence des points de terminaison pour les développeurs

Cette section répertorie tous les points de terminaison de l’API proposés par l’extension. Pour chaque point de terminaison, les informations suivantes sont fournies :

- **Méthode :** GET, POST, etc.
- **Point de terminaison :** adresse de l’API (par ex. `mhm-rentiva/v1/vehicles`).
- **Espace de noms :** `mhm-rentiva/v1` par défaut.

:::note Diagnostic avancé
Pendant le développement, activez « Journalisation des erreurs » pour suivre en détail les erreurs de l’API. Laissez cette option désactivée sur les sites en production, pour des raisons de sécurité.
:::

---

### Résumé de la section
- Utilisez la **sécurité de l’API** pour protéger vos données contre tout accès externe non autorisé.
- Utilisez les **jetons d’accès** pour connecter vos propres applications mobiles à l’extension.
- Utilisez la **liste des points de terminaison** comme référence technique prête à l’emploi pour vos développeurs.

### Historique des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Création de la documentation des Réglages d’intégration (API REST) avec tous les détails sur la sécurité et la gestion des clés. |

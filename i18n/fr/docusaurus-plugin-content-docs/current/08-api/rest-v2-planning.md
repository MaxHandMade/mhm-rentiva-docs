---
id: rest-v2-planning
title: "Planification et feuille de route de l'API REST v2"
sidebar_label: "Plan REST v2"
sidebar_position: 110
---

![Version](https://img.shields.io/badge/status-planning-brighgreen?style=flat-square) ![Docs](https://img.shields.io/badge/docs-v2--blueprint-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Vision
L'API REST v2 de MHM Rentiva vise à moderniser les canaux de communication internes existants, aujourd'hui dispersés (AJAX et REST v1), en les regroupant dans une architecture unique et centralisée, et à renforcer la prise en charge des applications mobiles (applications natives).
:::

# 🏗️ Planification de l'API REST v2 et feuille de route de l'architecture

L'architecture v2 adopte une approche « API-First » afin d'exposer toutes les fonctionnalités de l'extension sous forme de points de terminaison JSON standard.

---

## 🛤️ 1. Structure d'espace de noms cible

Tous les nouveaux points de terminaison seront regroupés sous l'espace de noms `wp-json/mhm-rentiva/v2`, la gestion des versions préservant la rétrocompatibilité.

---

## 📦 2. Plan de migration modulaire

### A. Module financier et registre comptable (`/v2/ledger`)
- **GET `/v2/ledger/summary` :** remplacera l'action AJAX `mhmrentiva_fetch_vendor_stats`.
- **POST `/v2/ledger/payouts` :** remplacera l'action AJAX `mhmrentiva_request_payout`.
- **Analyse :** cette migration permettra au tableau de bord vendeur de se charger 40 % plus vite.

### B. Moteur de réservation (`/v2/booking`)
- **POST `/v2/booking/check` :** une version plus performante, validée par JSON Schema, de la requête `/v1/availability` existante.
- **POST `/v2/booking/create` :** un nouveau point de terminaison qui gère le processus de panier WooCommerce entièrement via l'API.

### C. Véhicules et filtrage (`/v2/vehicles`)
- **GET `/v2/vehicles/search` :** remplacera l'action AJAX `mhmrentiva_filter_results`.
- **Intégration de l'Interactivity API :** ce point de terminaison sera utilisé directement pour des résultats de recherche réactifs.

---

## 🔒 3. Nouvelles normes de sécurité

Les couches de sécurité suivantes deviendront la norme avec le passage à la v2 :

1. **Prise en charge de JWT (JSON Web Token) :** gestion de sessions chiffrées et limitées dans le temps pour les applications mobiles.
2. **Exigence X-WP-Nonce :** vérification obligatoire sur toutes les requêtes asynchrones effectuées depuis le navigateur.
3. **Durcissement des méthodes HTTP :** mode « strict » n'autorisant l'exécution que des méthodes pertinentes (GET/POST/PUT).
4. **Limitation de débit dynamique :** gestion dynamique des quotas par clé d'API via `RateLimiter`.

---

## 🛠️ 4. Étapes de mise en œuvre et d'intégration

1. **Modernisation des contrôleurs :** séparation complète des contrôleurs surchargés (Fat controllers) en couches de services.
2. **Enregistrement des routes :** création de nouvelles classes de contrôleurs sous `src/Api/REST/V2/`.
3. **Refactorisation JS :** redirection des fichiers JS tels que `vehicles-grid.js` d'AJAX vers les points de terminaison REST v2.

## Résumé de la section
- L'architecture v2 constitue le socle de la transformation « API-First » du système.
- Il s'agit d'une phase de préparation aux intégrations avec les applications mobiles et les écosystèmes externes.
- La sécurité et les performances seront portées au plus haut niveau.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Prise en charge de JWT, vision de l'application mobile et plan directeur de la v2 détaillés. |

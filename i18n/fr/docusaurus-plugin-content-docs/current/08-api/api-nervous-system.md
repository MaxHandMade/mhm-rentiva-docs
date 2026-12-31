---
id: api-nervous-system
title: "Système nerveux (communication interne)"
sidebar_label: "Système nerveux"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
MHM Rentiva utilise une architecture de communication à trois couches (« Système nerveux ») pour gérer les interactions des utilisateurs et synchroniser les données entre les modules : **AJAX**, **API REST (v1)** et l’**Interactivity API**.
:::

# 🧠 Système nerveux : canaux de communication

L’architecture de communication interne de l’extension est optimisée pour des performances élevées et une faible latence.

---

## ⚡ 1. Couche AJAX (admin-ajax.php)

Le canal principal utilisé pour le tableau de bord vendeur et les interactions avec les formulaires côté public.

| Hook (action) | Contrôleur responsable | Fonction |
| :--- | :--- | :--- |
| `mhmrentiva_fetch_vendor_stats` | `AnalyticsController` | Récupère les indicateurs clés (KPI) et les données Sparkline du tableau de bord. |
| `mhmrentiva_request_payout` | `PayoutAjaxController` | Lance les demandes de versement de manière atomique. |
| `mhmrentiva_filter_results` | `SearchResults` | Filtre la liste des véhicules sans rechargement de la page. |
| `mhmrentiva_approve_iban` | `VendorOnboardingController` | Approuve les modifications d’IBAN depuis le panneau d’administration. |

---

## 🌐 2. API REST v1 (mhm-rentiva/v1)

L’architecture qui communique avec les services externes (prestataires de paiement, applications mobiles) et gère les configurations complexes.

### Points de terminaison principaux :
- **`/locations` :** fournit les données de localisation géographique pour les modules de transfert et de réservation.
- **`/health` :** contrôle les tables de la base de données, l’état de la licence et l’environnement PHP.
- **`/payouts/{id}/callback` :** utilise une vérification HMAC pour rejeter les requêtes non signées provenant des systèmes de paiement.
- **`/availability` :** effectue en temps réel les vérifications de disponibilité du calendrier et le calcul des prix via le moteur de tarification (Pricing Engine).

---

## 🧪 3. Interactivity API (WP 6.5+)

Utilisée pour les interfaces réactives et basées sur des blocs, conformément aux nouvelles normes de WordPress.

- **`mhmLive.endpoint` :** permet de refléter en temps réel côté public un changement d’état survenu côté serveur (par exemple, le compteur de favoris).
- **Filtrage :** assure le chargement asynchrone des données à l’aide de `data-wp-context`.
- **Micro-interactions :** les animations des boutons et les retours de validation des formulaires utilisent cette couche.

---

## 🛡️ 4. Sécurité et vérification

Les couches de sécurité suivantes sont obligatoires sur tous les canaux de communication :
- **Nonce (CSRF) :** vérification du champ `_wpnonce` à chaque requête AJAX.
- **Capacité :** contrôle d’accès basé sur les rôles via `current_user_can`.
- **AuthHelper :** vérification par clé d’API pour les accès externes.

## Résumé de la section
- AJAX est optimisé pour les interactions avec le tableau de bord utilisateur.
- L’API REST v1 est la passerelle vers l’intégrité du système et le monde extérieur.
- L’Interactivity API propose des méthodes réactives pour une expérience utilisateur moderne et fluide.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Ajout des détails sur l’Interactivity API et l’audit AJAX. |

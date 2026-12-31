---
id: rest-api-v1
title: "Présentation de l'API REST v1"
sidebar_label: "API REST"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
L'API REST v1 de MHM Rentiva fournit les points de terminaison essentiels pour l'intégration de systèmes externes, la prise en charge des applications mobiles et les opérations asynchrones. Tous les points de terminaison sont servis sous l'espace de noms `wp-json/mhm-rentiva/v1`.
:::

# 🌐 Structure de l'API REST v1

La couche API v1 offre un accès aux données sécurisé et rapide tout en préservant la rétrocompatibilité.

---

## 🔑 1. Authentification et sécurité

L'accès aux points de terminaison de l'API est assuré par trois méthodes différentes selon le type d'opération :

| Méthode | Cas d'utilisation | Détails |
|---|---|---|
| **Public** | Emplacements, disponibilité | Aucune authentification requise pour les données accessibles publiquement. |
| **Nonce** | Interactions AJAX/Web | Vérification de l'en-tête/du paramètre `_wpnonce` requise. |
| **Clé API** | Intégrations de services externes | Authentification via `X-Rentiva-API-Key` ou jeton Bearer. |

---

## 🚀 2. Points de terminaison principaux

### A. État du système (`/health`)
- **Méthode :** `GET`
- **Fonction :** vérifie l'existence des tables de la base de données, la version de l'extension et l'état de la licence.
- **Réponse :** `{"status": "ok", "version": "4.21.2"}`

### B. Services d'emplacement (`/locations`)
- **Méthode :** `GET`
- **Fonction :** renvoie les emplacements actifs définis pour les modules de réservation et de transfert.
- **Paramètres :** `?type=airport`, `?city=istanbul`

### C. Disponibilité et tarification (`/availability`)
- **Méthode :** `POST`
- **Fonction :** vérifie la disponibilité pour des dates précises et un ID de véhicule, et calcule le prix net via le moteur de tarification (Pricing Engine).
- **Entrée :** `vehicle_id`, `pickup_date`, `return_date`

---

## 🛡️ 3. Couche de sécurité (AuthHelper)

`AuthHelper` intervient pour toutes les opérations d'« écriture » (POST/PUT/DELETE) :
- **Limitation du débit :** limite de requêtes par minute pour chaque clé API.
- **Vérification HMAC :** garantit l'intégrité des données lors des rappels de webhook.

---

## 📊 4. Format des réponses et des erreurs

Le système renvoie des réponses JSON standard :

```json
{
  "success": true,
  "data": { ... },
  "message": "İşlem başarılı."
}
```

En cas d'erreur :
```json
{
  "success": false,
  "error_code": "INVALID_PARAMS",
  "message": "Eksik parametre gönderildi."
}
```

---

## ⚛️ 5. Points de terminaison des SPA React d'administration (v4.36.0+)

Depuis la v4.36.0, toutes les principales pages d'administration ont été migrées vers des SPA React. Chaque page s'appuie sur un contrôleur REST dédié. Tous les points de terminaison exigent la capacité `manage_options`.

### Tableau de bord (v4.36.0)

| Méthode | Point de terminaison | Description |
| :--- | :--- | :--- |
| `GET` | `/dashboard/stats` | Cartes KPI : total des réservations, chiffre d'affaires, véhicules actifs, clients |
| `GET` | `/dashboard/recent-bookings` | Widget paginé des réservations récentes |
| `GET` | `/dashboard/recent-transfers` | Aperçu des transferts à venir |

### Rapports (v4.37.x)

| Méthode | Point de terminaison | Description |
| :--- | :--- | :--- |
| `GET` | `/reports/overview` | Statistiques récapitulatives tous onglets confondus |
| `GET` | `/reports/revenue` | Données du graphique à barres du chiffre d'affaires + liste détaillée par jour |
| `GET` | `/reports/bookings` | Répartition des réservations par statut |
| `GET` | `/reports/vehicles` | KPI de performance des véhicules + meilleurs véhicules |
| `GET` | `/reports/customers` | Graphique du cycle de vie client + indicateurs récapitulatifs |

Tous les points de terminaison de rapports acceptent `?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD` pour le filtrage par plage de dates.

### Clients (v4.39.0)

| Méthode | Point de terminaison | Description |
| :--- | :--- | :--- |
| `GET` | `/customers` | Liste paginée — prend en charge `?search=`, `?sort_by=`, `?sort_order=`, `?page=` |
| `GET` | `/customers/{id}` | Détail d'un client (nombre de réservations, total dépensé, première/dernière réservation) |
| `DELETE` | `/customers/bulk` | Suppression groupée — accepte un tableau `ids[]` dans le corps de la requête |

### Messages (v4.40.0)

| Méthode | Point de terminaison | Description |
| :--- | :--- | :--- |
| `GET` | `/messages` | Boîte de réception paginée — filtrable par statut, priorité, catégorie |
| `GET` | `/messages/{id}` | Vue de la conversation pour un message |
| `POST` | `/messages/{id}/reply` | Envoyer une réponse dans une conversation |
| `POST` | `/messages/{id}/status` | Mettre à jour le statut du message (en attente/répondu/clôturé) |

### Signalements de vendeurs (v4.40.0)

| Méthode | Point de terminaison | Description |
| :--- | :--- | :--- |
| `GET` | `/vendor-reports` | Liste paginée — filtrable par statut et type de contexte |
| `GET` | `/vendor-reports/{id}` | Détail d'un signalement avec description complète et piste d'audit |
| `POST` | `/vendor-reports/{id}/resolve` | Marquer comme résolu (déclenche la levée ou l'application de la pénalité selon le contexte) |
| `POST` | `/vendor-reports/{id}/reject` | Rejeter le signalement (déclenche une pénalité différée pour le contexte vehicle_action) |

### Gestion des vendeurs (v4.40.0)

| Méthode | Point de terminaison | Description |
| :--- | :--- | :--- |
| `GET` | `/vendor-management/applications` | Candidatures de vendeurs en attente |
| `GET` | `/vendor-management/vendors` | Liste des vendeurs actifs avec recherche/filtre |
| `GET` | `/vendor-management/{id}` | Détail d'un vendeur (IBAN masqué, documents, statistiques) |
| `POST` | `/vendor-management/{id}/approve` | Approuver une candidature en attente |
| `POST` | `/vendor-management/{id}/reject` | Rejeter une candidature en attente |
| `POST` | `/vendor-management/{id}/suspend` | Suspendre un vendeur actif |
| `POST` | `/vendor-management/{id}/unsuspend` | Lever la suspension d'un vendeur (v4.43.0) |
| `GET` | `/vendor-management/{id}/audit-log` | Journal d'audit des commissions + pénalités (v4.43.0) |

### Exportation (v4.52.0)

| Méthode | Point de terminaison | Description |
| :--- | :--- | :--- |
| `GET` | `/admin/export/history` | Journal d'exportation paginé — stocké dans un transient, 50 entrées maximum, durée de vie d'une semaine |
| `DELETE` | `/admin/export/{id}` | Supprimer une entrée précise de l'historique d'exportation |
| `POST` | `/admin/export/preview` | Nombre total d'enregistrements + échantillon de 5 lignes pour le type de publication et les filtres de date sélectionnés |

---

## Résumé de la section
- L'API v1 est servie sous `mhm-rentiva/v1`.
- La méthode d'authentification varie selon la criticité de l'opération.
- Toutes les opérations sont auditées via les composants centraux `AuthHelper` et `ErrorHandler`.
- Les points de terminaison des SPA React d'administration (v4.36.0+) exigent tous la capacité `manage_options`.

## Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 12.05.2026 | 4.52.0 | Contrôleur REST d'exportation : `/admin/export/history`, `/admin/export/{id}`, `/admin/export/preview`. |
| 07.05.2026 | 4.43.0 | Ajout des points de terminaison `/vendor-management/{id}/unsuspend` + `/vendor-management/{id}/audit-log`. |
| 06.05.2026 | 4.40.0 | Ajout des contrôleurs REST Messages, Signalements de vendeurs et Gestion des vendeurs (12 nouveaux points de terminaison). |
| 10.04.2026 | 4.39.0 | Contrôleur REST Clients : `GET /customers`, `/customers/{id}`, `DELETE /customers/bulk`. |
| 05.04.2026 | 4.37.x | Contrôleur REST Rapports : 5 points de terminaison d'onglets avec filtre de plage de dates. |
| 10.05.2026 | 4.36.0 | Contrôleur REST Tableau de bord : /dashboard/stats, /dashboard/recent-bookings, /dashboard/recent-transfers. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Mise à jour de l'architecture de l'API v1 et des couches de sécurité. |

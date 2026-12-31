---
id: auth-and-security
title: "Authentification et sécurité de l'API"
sidebar_label: "Authentification et sécurité"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Présente les protocoles de sécurité utilisés pour garantir l'intégrité et la confidentialité des échanges de données dans la couche API de MHM Rentiva.
:::

# 🔐 Architecture de sécurité de l'API

Le système applique une stratégie de vérification multicouche, aussi bien pour les requêtes internes qu'externes.

---

## 🛡️ 1. Méthodes d'authentification

### A. Protection par nonce (CSRF) (interne)
Utilisée pour les requêtes AJAX internes et les requêtes de l'Interactivity API.
- **En-tête :** `X-WP-Nonce`
- **Vérification :** `check_ajax_referer()` ou `rest_cookie_check_errors()`.

### B. Clé API (externe)
Gérée via `AuthHelper` pour les intégrations externes.
- **En-tête :** `X-Rentiva-API-Key`
- **Fonction :** la clé API détermine le niveau d'autorisation (lecture/écriture) attribué à cette clé.

### C. Vérification de signature HMAC (webhook)
Une étape de sécurité essentielle pour les callbacks de paiement.
- **En-tête :** `X-Rentiva-Signature`
- **Logique :** le hachage produit à partir du corps JSON reçu et de la clé secrète est comparé à la valeur figurant dans l'en-tête.

---

## 🚦 2. Autorisation

Après l'authentification, le système vérifie que l'utilisateur est autorisé à effectuer l'opération :
- **`current_user_can('manage_options')` :** opérations de niveau administrateur.
- **`current_user_can('rentiva_vendor')` :** opérations de niveau vendeur.
- **`Mode::featureEnabled()` :** restriction des fonctionnalités selon le niveau de licence.

---

## 🚀 3. Sécurité et assainissement des requêtes

### Validation des paramètres
Tous les points de terminaison valident les données au moyen d'un tableau `args` :
```php
'id' => [
    'validate_callback' => function($param) {
        return is_numeric($param);
    },
    'sanitize_callback' => 'absint',
]
```

### Limitation du débit
Les requêtes excessives provenant de la même adresse IP ou de la même clé API sont bloquées via la méthode `RateLimiter::check()`. Limite par défaut : 60 requêtes par minute.

---

## 📦 4. Sécurité du transport des données
- **HTTPS :** HTTPS est obligatoire pour tous les points de terminaison de l'API.
- **Secrets :** les clés API sont stockées chiffrées dans la base de données.
- **Requête préliminaire (CORS) :** seules les requêtes provenant d'origines autorisées sont acceptées.

## Liste de vérification
1. Une vérification du nonce est-elle effectuée sur toutes les requêtes POST ?
2. La vérification de la clé API est-elle effectuée via `AuthHelper` ?
3. Les valeurs sensibles sont-elles masquées dans les réponses JSON ?
4. `RateLimiter` est-il actif ?

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout des détails sur le nonce, la clé API, HMAC et la limitation du débit. |

---
id: transfer-and-webhook-testing
title: "Stratégie de test des transferts et des webhooks"
sidebar_label: "Tests transfert/webhook"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page documente les processus de test du module de transfert de MHM Rentiva, qui fonctionne de manière asynchrone, ainsi que des points de terminaison webhook exposés à l'extérieur.
:::

# 🛰️ Modèle de test des transferts et des webhooks

Les couches transfert et webhook constituent les points de terminaison les plus critiques par lesquels le système communique avec le monde extérieur. C'est pourquoi les scénarios de test reposent sur le principe du « rejet sûr » (Safe Reject).

---

## 🛣️ Tests des transferts et des lieux

Les tests exécutés via `HybridLocationTest.php` vérifient la logique de recherche par lieu et de calcul d'itinéraire :
- **Logique de données hybride :** vérifie que les lieux sont récupérés de manière cohérente à la fois depuis les métadonnées et depuis les tables personnalisées.
- **Intégrité des itinéraires :** vérifie si le système produit le bon « Fallback » (message d'erreur ou itinéraire alternatif) pour les itinéraires non définis.
- **Recherche asynchrone :** exécute des tests de performance et d'exactitude sur les requêtes de recherche par lieu provenant du front-end.

---

## 🛡️ Sécurité des webhooks et limitation du débit

Les notifications provenant de sources externes (banque, prestataire de paiement, etc.) sont soumises à un contrôle strict avec `WebhookRateLimiterTest.php` :
- **Limitation du débit :** blocage immédiat des pics de trafic anormaux (attaques DDoS ou tentatives de force brute) provenant d'une même IP ou d'une même source.
- **Validation de la charge utile :** vérification de la signature (HMAC) et validation du schéma JSON des données entrantes.
- **Idempotence :** prévention du double traitement d'une même notification webhook.

---

## ⚠️ Scénarios négatifs (cas limites)

Les situations suivantes sont systématiquement testées afin de mesurer la résilience du système :
- **Conflit entre lignes :** tentative de réserver un véhicule sur deux itinéraires de transfert différents simultanément.
- **Signature de webhook invalide :** les requêtes dont la signature est incorrecte ou expirée doivent renvoyer `401 Unauthorized`.
- **Paramètre manquant :** traitement des requêtes envoyées avec des coordonnées ou des données de ville manquantes lors du calcul d'itinéraire.

---

## 📊 Diagramme du flux de test (webhook)

```mermaid
graph LR
    A[External Request] --> B{Rate Limiter?}
    B -- Valid --> C{Signature Check?}
    B -- Blocked --> H[429 Too Many Requests]
    C -- Valid --> D[Message Processing]
    C -- Invalid --> I[401 Unauthorized]
    D --> E[Ledger Update]
```

## Résumé de la section
- Les tests des webhooks placent la sécurité au centre.
- Les tests des transferts valident l'architecture « Hybrid Location ».
- Les deux modules sont soumis à des tests de résilience face aux erreurs asynchrones (délai d'expiration, situation de concurrence).

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Page mise à jour conformément aux standards HybridLocationTest et WebhookRateLimiterTest. |

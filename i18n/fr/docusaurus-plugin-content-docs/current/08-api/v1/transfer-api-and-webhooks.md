---
id: transfer-api-and-webhooks
title: "Services de transfert et flux de webhooks"
sidebar_label: "API de transfert et webhooks"
sidebar_position: 100
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page présente la structure des opérations asynchrones du module Transfert, le processus d'ajout au panier et les échanges par webhook avec les services externes.
:::

# 🛣️ Services de transfert et flux de webhooks

Contrairement au module de location, le module Transfert intègre une tarification point à point et des calculs d'itinéraires personnalisés. Ces processus sont gérés de manière hybride via AJAX et l'API REST.

---

## 🛒 1. Flux de réservation de transfert (front-end)

Les interactions côté client sont exécutées via AJAX pour de hautes performances :

- **Action :** `rentiva_transfer_add_to_cart`
- **Sécurité :** une vérification `rentiva_transfer_nonce` est requise.
- **Modèle de données :** ajouté au panier WooCommerce avec une étiquette `booking_type=transfer`.
- **Déroulement :** le type de véhicule sélectionné, le nombre de passagers et les informations de trajet sont validés par `TransferPricingEngine` avant d'être répercutés dans le panier.
- **Services supplémentaires :** `selected_addons` liste les ID des services supplémentaires choisis, et `addon_qty` associe un ID de service supplémentaire à sa quantité. Une quantité est plafonnée à la **Quantité maximale** du service supplémentaire ; un service supplémentaire facultatif demandé 0 fois est retiré, et une requête sans quantités en reçoit un de chaque. La ligne du panier et de la commande indique « Nom × 2 » lorsque plus d'un exemplaire est pris.
- **Numéro de vol :** `flight_number` n'est lu que lorsque le lieu de prise en charge est un aéroport et que l'option **Demander le numéro de vol** est activée. Il est enregistré sur la réservation en majuscules, avec des espaces simples, et compte au maximum 16 caractères.

---

## 📡 2. Mécanisme de webhook et de callback

La communication avec les prestataires de paiement externes et les partenaires de transfert est gérée via des endpoints REST.

### Callback de versement et de réservation
- **Route :** `/mhm-rentiva/v1/payouts/{id}/callback`
- **Vérification :** contrôle de signature basé sur `HMAC-SHA256`.
- **Déroulement :** après réception d'un signal « Succès » du service de paiement, `TransferService` confirme la réservation et envoie des notifications aux parties concernées (client/vendeur).

---

## 🏥 3. Contrôle de l'état du système (endpoint Health)

Fournit une observabilité externe (surveillance) du système.

- **URL :** `/wp-json/mhm-rentiva/v1/health`
- **Cas d'usage :** surveillance de la disponibilité (uptime), smoke tests et contrôles de bon fonctionnement après CI/CD.
- **Données renvoyées :** état des tables de la base de données, droits d'écriture du répertoire `/tmp` et compatibilité de la version de PHP.

---

## 🛡️ 4. Sécurité et limitation du débit

- **Limite générale :** 30 requêtes par minute pour les endpoints de recherche de transfert.
- **Limite des callbacks :** des limites spécifiques sont appliquées par identité de PSP, et non par IP.
- **Idempotence :** les requêtes répétées avec le même ID de notification ne sont pas traitées, mais `200 OK` est renvoyé.

## Résumé de la section
- Le module Transfert utilise conjointement les couches AJAX (front-end) et REST (back-end/externe).
- Toutes les interactions financières sont soumises à une vérification par signature (`HMAC`).
- L'endpoint `Health` permet de surveiller en temps réel l'état opérationnel du système.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Ajout des quantités de services supplémentaires (`addon_qty`) et du numéro de vol à la requête d'ajout au panier. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Ajout de l'intégration de TransferPricingEngine, des détails de l'endpoint Health et du flux de vérification HMAC. |

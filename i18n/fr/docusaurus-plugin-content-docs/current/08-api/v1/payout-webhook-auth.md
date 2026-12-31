---
id: payout-webhook-auth
title: "Authentification des webhooks de paiement"
sidebar_label: "Auth. webhook versements"
sidebar_position: 80
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
`PayoutWebhookAuth` est une couche de sécurité spécialisée utilisée pour vérifier l’authenticité des notifications (webhooks) provenant de services de paiement externes.
:::

# 🔒 Authentification des webhooks de paiement

MHM Rentiva soumet chaque notification de paiement reçue du monde extérieur à un processus de vérification strict afin de préserver l’intégrité des données financières.

---

## 🛡️ 1. Modèle d’authentification

Ce composant fonctionne comme une extension de la classe `AuthHelper` et utilise uniquement les clés dédiées définies pour les prestataires de services de paiement (PSP).

- **Vérification de la source :** vérifie que les requêtes proviennent uniquement d’adresses IP connues ou disposent d’une identité d’application valide.
- **Clé secrète :** une `Webhook Secret` unique est définie pour chaque intégration PSP.

---

## ✍️ 2. Vérification de la signature

La méthode de sécurité la plus couramment utilisée est `HMAC-SHA256`. Le processus comprend les étapes suivantes :

1. **Extraction de l’en-tête :** la valeur `X-Rentiva-Signature` est récupérée dans l’en-tête de la requête.
2. **Génération du hachage :** un nouveau hachage est calculé côté serveur à partir du corps brut de la requête entrante et de la `Webhook Secret` du système.
3. **Comparaison :** le hachage calculé est comparé à la signature figurant dans l’en-tête à l’aide de `hash_equals()` (protégé contre les attaques temporelles).

---

## ⏳ 3. Protection contre la réexécution et limitation du débit

### Vérification de l’horodatage
L’horodatage contenu dans la requête est comparé à l’heure du serveur. Si l’écart dépasse 5 minutes (300 s), la requête est considérée comme une « attaque par rejeu » (Replay Attack) et rejetée.

### Limiteur de débit des webhooks
- Si plus d’une notification arrive pour le même identifiant de transaction en une seconde, le système ne traite que la première.
- La classe `WebhookRateLimiter` gère les appels en double (nouvelles tentatives) provenant du prestataire de paiement.

---

## ⚙️ 4. Stratégie d’opération idempotente

Si le prestataire de services de paiement envoie à nouveau la même notification de réussite (`confirmed`) :
- Le système vérifie le statut de cette opération dans la base de données.
- Si l’opération est déjà « Terminée », aucune opération n’est effectuée dans le registre (Ledger), mais `200 OK` est renvoyé au prestataire de services pour lui signaler que le processus est terminé.

## Résumé de la section
- `PayoutWebhookAuth` est la couche de sécurité la plus critique pour empêcher toute manipulation financière.
- L’utilisation de `hash_equals` protège contre les attaques temporelles.
- La protection contre le rejeu empêche la réexécution de requêtes anciennes ou interceptées.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout des détails sur HMAC-SHA256, hash_equals et la protection contre les attaques par rejeu (Replay Attack). |

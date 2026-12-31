---
id: api-key-manager
title: "Gestion des clés API (API Key Manager)"
sidebar_label: "API Key Manager"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
`APIKeyManager` est le point central de gestion des clés qui permet à MHM Rentiva de communiquer de manière sécurisée avec le monde extérieur. Cette page explique le cycle de vie des clés et les normes de sécurité qui les régissent.
:::

# 🔑 Gestion des clés API

Les clés API sont des identités numériques qui permettent à des logiciels tiers (applications mobiles, systèmes ERP, logiciels de comptabilité, etc.) d’accéder aux données de MHM Rentiva.

---

## 🏗️ 1. Rôle du composant et architecture

La classe `APIKeyManager` fonctionne en coordination avec `AuthHelper` pour assurer les tâches suivantes :
- **Unicité :** garantit que chaque clé est unique dans l’ensemble du système.
- **Attribution des autorisations :** attribue des autorisations `read_only` ou `read_write` aux clés.
- **Surveillance :** enregistre quelle clé a été utilisée, quand et depuis quelle adresse IP, via `AdvancedLogger`.

---

## 🔄 2. Cycle de vie des clés

### Génération
- Les clés sont générées à partir de chaînes aléatoires cryptographiquement sûres (`wp_generate_password`).
- La version hachée de la clé générée est stockée dans la base de données.

### Activation et utilisation
- Une clé devient active dès qu’elle est générée.
- Elle est envoyée via l’en-tête `X-Rentiva-API-Key` lors des requêtes.

### Rotation
- **Politique de sécurité :** il est recommandé d’effectuer une rotation des clés tous les 90 jours.
- **Période de grâce :** lorsqu’une nouvelle clé est générée, l’ancienne peut continuer à fonctionner pendant 24 heures « jusqu’à son invalidation » (selon la configuration).

---

## 🛡️ 3. Règles de sécurité et de confidentialité

- **Journalisation interdite :** la valeur en clair des clés API ne doit jamais être écrite dans les fichiers journaux (`debug.log`).
- **Sécurité de la base de données :** les clés sont stockées dans la base de données hachées avec `MD5` ou `SHA-256` (conformément aux normes WP).
- **Restriction IP :** certaines clés API peuvent être restreintes afin de n’accepter que les requêtes provenant d’adresses IP définies.

---

## 🛠️ 4. Recommandations opérationnelles

1. **Séparation des environnements :** utilisez toujours des clés différentes pour les environnements de préproduction et de production.
2. **Moindre privilège :** si une intégration ne fait que lire des données, ne lui attribuez jamais l’autorisation `read_write`.
3. **Révocation immédiate :** en cas de suspicion de fuite, la clé concernée doit être révoquée en un seul clic depuis le panneau d’administration.

## Résumé de la section
- `APIKeyManager` est au cœur de toute la sécurité REST.
- Les clés ne sont jamais stockées ni partagées en clair.
- La rotation périodique et la restriction IP sont considérées comme de bonnes pratiques.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout des détails sur le cycle de vie des clés, la période de grâce et la restriction IP. |

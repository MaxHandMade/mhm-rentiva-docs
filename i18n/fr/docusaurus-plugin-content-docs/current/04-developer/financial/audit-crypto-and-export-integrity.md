---
id: audit-crypto-and-export-integrity
title: "Cryptographie d'audit et intégrité des exports"
sidebar_label: "Crypto d'audit et intégrité"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page décrit les modèles de signature numérique, de gestion des clés et d'intégrité des données (Hash-Chain) utilisés dans les processus d'audit financier.
:::

# 🔐 Cryptographie d'audit et intégrité

MHM Rentiva utilise des standards cryptographiques de niveau militaire pour garantir que les rapports financiers et les données exportées n'ont pas été falsifiés.

## 🛠️ Composants techniques

La couche de sécurité cryptographique est gérée par les services suivants :

| Service | Responsabilité | Algorithme |
| :--- | :--- | :--- |
| `ExportSignatureService` | Signe les fichiers exportés (CSV/JSON). | **Ed25519** (détachée) |
| `KeyPairManager` | Gère les paires de clés du système (privée/publique). | Basé sur **Libsodium** |
| `HashChainService` | Relie les événements financiers en une séquence chaînée. | **SHA-256** |

---

## ⚡ Modèle Hash-Chain (chaîne d'intégrité)

Chaque transaction financière est enregistrée en faisant référence à la valeur de hachage de la transaction précédente. Cette structure garantit que si une seule ligne de la base de données est modifiée, la chaîne est rompue et la manipulation est immédiatement détectée.

```mermaid
graph LR
    subgraph "Hash Chain Workflow"
    A[Transaction 1 <br/> Hash: 0000...] --> B[Transaction 2 <br/> Prev: Hash1 <br/> Hash: ABC...]
    B --> C[Transaction 3 <br/> Prev: Hash2 <br/> Hash: XYZ...]
    C --> D[Action: Chain Verification]
    end
```

---

## 🖋️ Flux de signature des fichiers (Ed25519)

Lorsqu'un rapport d'audit (Audit Export) est généré, le processus suivant s'exécute :

1.  **Préparation de la charge utile :** les données sont produites au format CSV ou JSON.
2.  **Génération du hachage hexadécimal :** le contenu du fichier est haché à l'aide de `SHA-256` (hachage du fichier).
3.  **Signature numérique :** cette empreinte est signée avec la `Private Key` active du système, à l'aide de l'algorithme Ed25519.
4.  **Clé de vérification :** la `Key ID` est incluse dans le paquet d'export avec la signature.

:::important Vérification
Seule la `Public Key` est nécessaire pour vérifier la signature. Cela permet à l'auditeur qui reçoit les données de prouver qu'elles proviennent du système MHM Rentiva et qu'elles n'ont pas été modifiées pendant leur transmission.
:::

---

## 🔑 Gestion des clés

- **Génération silencieuse :** les clés sont générées lors de la première installation ou manuellement via `KeyPairManager`.
- **Stockage sécurisé :** la `Private Key` est stockée chiffrée dans la base de données ou peut être lue depuis une variable d'environnement (Env).
- **Rotation :** une rotation périodique des clés est recommandée ; les anciennes clés doivent être passées au statut « Archive ».

## Résumé de la section
- Le système utilise **Ed25519** pour une signature sécurisée et performante.
- La structure **Hash-Chain** rend impossible toute manipulation rétroactive des données.
- Les données financières sont protégées à la fois dans la base de données et lors de l'export.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec les détails de l'architecture Ed25519 et Hash-Chain. |

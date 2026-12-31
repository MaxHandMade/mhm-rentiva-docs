---
id: layout-import-pipeline
title: "Pipeline d'importation des mises en page"
sidebar_label: "Pipeline de mise en page"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page explique comment les manifestes de design (JSON) sont importés dans le système, les étapes de validation et le processus d'importation atomique.
:::

# 🏗️ Pipeline d'importation des mises en page

MHM Rentiva utilise un système de design indépendant du thème. Ce système fonctionne en traitant des fichiers JSON appelés **manifestes de mise en page** (Layout Manifests). Le processus passe par un pipeline de validation multicouche afin d'empêcher qu'un design défectueux ne casse le système.

## 🛠️ Composants principaux

Le système est coordonné par les classes suivantes :

| Composant | Rôle |
| :--- | :--- |
| `BlueprintValidator` | Vérifie l'exactitude structurelle et logique du fichier JSON du manifeste. |
| `AtomicImporter` | Applique les modifications au sein d'une seule transaction de base de données. |
| `ContractRules` | Définit les règles strictes que le design doit respecter (par ex. interdiction des classes Tailwind). |
| `LayoutRollbackService` | Rétablit le système au design stable précédent en cas d'erreur. |

---

## 🔄 Flux de travail (séquence du pipeline)

Lorsqu'un fichier de design est téléversé, il passe par les étapes suivantes :

```mermaid
graph TD
    A[Load JSON Manifest] --> B{BlueprintValidator}
    B -- Invalid --> C[Report Error & Stop]
    B -- Valid --> D{ContractRules Check}
    D -- Forbidden Pattern Found --> E[Security Rejection]
    D -- Clean --> F[Start AtomicImporter]
    F --> G[Update Site Settings & Tokens]
    G --> H[Build Page Compositions]
    H --> I[Success: New Design Live]
```

---

## 🛡️ Règles de sécurité et de validation

### 1. Validation structurelle (`BlueprintValidator`)
Les clés racines suivantes doivent être présentes dans le fichier manifeste :
- `version` : version du manifeste (v1.x prise en charge).
- `pages` : designs des pages et définitions des slugs.
- `tokens` : variables de couleur, de typographie et d'espacement.
- `components` : liste des composants utilisés.

### 2. Analyse des motifs interdits (`ContractRules`)
L'architecture actuelle interdit l'utilisation de classes **Tailwind CSS** ou de définitions de styles en ligne lourdes dans les manifestes, afin d'éviter les fuites CSS et les problèmes de performances. Lorsque `BlueprintValidator` détecte ces motifs, il interrompt automatiquement l'opération.

---

## 💾 Opérations atomiques et restauration

L'opération d'importation fonctionne selon un principe **atomique** (tout ou rien).
- Si une erreur survient à la page 9 d'un manifeste de 10 pages, les 8 pages déjà mises à jour sont également rétablies dans leur état précédent.
- Ce mécanisme est géré par `LayoutRollbackService` et préserve l'intégrité de la base de données.

---

## 🛠️ Notes pour les développeurs

- **Version du manifeste :** actuellement, seuls les designs basés sur `1.0.0` sont pris en charge.
- **Cache :** après une importation réussie, le cache d'objets (Object Cache) de la plateforme (Redis/Memcached) est automatiquement vidé.
- **Journal :** toutes les opérations d'importation peuvent être suivies dans `AdvancedLogger` via le canal `layout_ingestion`.

## Résumé de la section
- Le pipeline fonctionne selon le principe **« Valider d'abord, écrire ensuite »**.
- Les erreurs de design sont détectées au moment de l'importation, et non à l'exécution.
- En cas d'échec, le système revient automatiquement à la version stable précédente.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page normalisée selon l'architecture v1.9 et les règles actuelles du validateur. |

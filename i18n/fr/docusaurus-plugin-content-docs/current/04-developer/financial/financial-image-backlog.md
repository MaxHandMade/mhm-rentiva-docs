---
id: financial-image-backlog
title: "Inventaire des visuels financiers (ressources)"
sidebar_label: "Inventaire des visuels financiers"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page suit l’état actuel des diagrammes, schémas techniques et ressources multimédias utilisés dans la documentation financière.
:::

# 🖼️ Inventaire des visuels financiers

Le système de documentation utilise désormais une approche hybride combinant des **diagrammes Mermaid dynamiques** et des icônes **SVG statiques**. La liste ci-dessous indique sur quelle ressource visuelle s’appuie chaque page technique.

## 📊 Inventaire des diagrammes et images

| Code | Chemin du fichier / Type | Statut | Page de référence |
| :--- | :--- | :--- | :--- |
| **FIN-MERMAID-OVERVIEW** | `Mermaid Code` | ✅ À jour | Vue d’ensemble financière |
| **FIN-IMG-LEDGER-001** | `ledger-001.svg` | 🔄 Révision en attente | Modèle de grand livre |
| **FIN-MERMAID-POLICY** | `Mermaid Code` | ✅ À jour | Commission et règles |
| **FIN-MERMAID-GOV** | `Mermaid Code` | ✅ À jour | Contrôles de gouvernance |
| **FIN-IMG-ANALYTICS-001** | `analytics-001.svg`| ✅ À jour | Indicateurs analytiques |
| **FIN-IMG-DB-001** | `db-001.svg` | ⚠️ Manquant (V4.21) | Architecture de la base de données |
| **FIN-MERMAID-SIG** | `Mermaid Code` | ✅ À jour | Cryptographie d’audit et intégrité |

---

## 🛠️ Normes visuelles

1. **Utilisation de Mermaid :** Mermaid doit toujours être privilégié pour les flux d’architecture et les diagrammes de séquence. Cela permet de mettre facilement à jour les diagrammes à chaque mise à jour de la documentation.
2. **Format SVG :** les fichiers SVG situés dans `/static/img/docs/financial/` sont utilisés pour les schémas fixes et les relations entre tables.
3. **Convention de nommage :** respectez strictement le format `fin-fin-img-{category}-{index}.svg`.

---

## 📅 Ajouts à venir (TODO)

- [ ] **Carte du parcours de versement :** diagramme de séquence montrant le parcours d’une demande de versement, de l’utilisateur final jusqu’à la banque.
- [ ] **Visualiseur de chaîne de hachage cryptographique :** illustration technique montrant comment les maillons de la chaîne SHA-256 sont reliés entre eux.
- [ ] **Diagramme des flux de taxes :** diagramme de répartition des lignes de taxes (TVA, retenue à la source) dans le grand livre.

## Résumé de la section
- L’inventaire des visuels est la liste de contrôle centrale des ressources dynamiques et statiques.
- Tous les nouveaux diagrammes Mermaid doivent être enregistrés dans cette liste.

## Historique des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Inventaire des visuels modernisé pour refléter la migration vers Mermaid et la nouvelle structure des ressources. |
| 26.02.2026 | 4.21.0-docs | Page normalisée selon le modèle standard unique. |

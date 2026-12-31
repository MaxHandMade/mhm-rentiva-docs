---
id: testing-checklists
title: "Listes de contrôle des tests"
sidebar_label: "Listes de contrôle"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page contient les listes de contrôle essentielles à compléter lors du développement d’une nouvelle fonctionnalité ou avant la publication d’une version.
:::

# ✅ Listes de contrôle des tests

Au-delà des tests automatisés, les listes de contrôle suivantes doivent être exécutées manuellement ou de manière semi-automatique afin de préserver l’intégrité du système.

---

## 🛠️ Processus de développement (vérifications locales)

Il s’agit de la dernière étape avant l’envoi du code vers l’environnement de préproduction :
- [ ] **Typage strict :** tous les nouveaux fichiers PHP contiennent-ils `declare(strict_types=1);` ?
- [ ] **Nettoyage :** toutes les valeurs `$_POST` et `$_GET` ont-elles été nettoyées ?
- [ ] **Échappement :** toutes les sorties HTML ont-elles été filtrées avec `esc_html` ou `wp_kses` ?
- [ ] **i18n :** toutes les chaînes visibles par l’utilisateur ont-elles été marquées avec le domaine de texte `mhm-rentiva` ?

---

## 💰 Tests financiers et de scénarios

Pour les modifications qui affectent la couche financière, les scénarios suivants doivent être vérifiés :
- [ ] **Intégrité du registre :** le solde est-il correctement reflété dans `Ledger` après la transaction ?
- [ ] **Double validation :** le principe Maker-Checker fonctionne-t-il ? (Blocage de l’auto-validation.)
- [ ] **Export CSV :** la liste des paiements peut-elle être exportée dans un format compatible avec Excel (UTF-8 BOM) ?
- [ ] **Flux négatif :** les erreurs de solde insuffisant ou de date invalide sont-elles bien interceptées ?

---

## 🚀 Liste de contrôle avant publication

Étapes à effectuer avant les versions mineures/majeures :
- [ ] **Vérification des migrations :** les migrations SQL (up/down) sont-elles prêtes pour les nouvelles tables ou colonnes ?
- [ ] **Vidage du cache :** les anciens transients ont-ils été supprimés via `CacheManager` ?
- [ ] **Audit des codes courts :** tous les codes courts front-end (`[rentiva_...]`) s’affichent-ils correctement ?
- [ ] **Limitation de débit :** la limitation de débit est-elle active sur les points de terminaison de l’API ?

---

## 📱 Contrôle qualité UI/UX

- [ ] **Design responsive :** les widgets Elementor s’affichent-ils correctement sur mobile et tablette ?
- [ ] **Sélecteur de date :** le sélecteur de calendrier fonctionne-t-il dans tous les navigateurs (Chrome, Safari, Firefox) ?
- [ ] **Interface d’erreur :** les messages d’erreur des formulaires guident-ils correctement l’utilisateur ?

## Résumé de la section
- Les listes de contrôle garantissent la qualité opérationnelle du système.
- Compléter les éléments financiers n’est **pas facultatif**.
- Chaque liste de contrôle complétée est documentée dans le `Sprint Report`.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec les éléments de dette technique et de test de résistance financière. |

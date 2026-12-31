---
id: system-diagnostics-usage
title: "Santé du système et test des réglages"
sidebar_label: "Santé du système"
sidebar_position: 18
slug: /features-usage/system-diagnostics
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La santé du système et le test des réglages vous permettent de vérifier que tous les composants de l’extension (passerelles de paiement, e-mail, tâches cron, inventaire des véhicules) fonctionnent correctement. Accédez-y via l’onglet **MHM Rentiva > Réglages > Test des réglages**.

Il est recommandé d’exécuter ces tests régulièrement pour assurer le bon fonctionnement de votre activité.

---

## Tests par catégorie

Le système de diagnostic analyse votre activité selon les rubriques suivantes :

- **Envoi des e-mails :** teste si les notifications parviennent bien aux clients.
- **Droits d’écriture des répertoires :** vérifie les permissions des dossiers destinés aux images des véhicules et aux rapports générés.
- **Liens des pages essentielles :** vérifie que les pages de recherche, de réservation et de paiement sont en ligne.
- **État de WP Cron :** surveille si les tâches planifiées (rappels, calculs des versements) sont correctement mises en file d’attente.

---

### 🖼️ IMAGE : RAPPORT DE DIAGNOSTIC DU SYSTÈME
*(Page de test des réglages et notifications de réussite/d’erreur)*

---

## Résolution des erreurs et actions

Lorsqu’un test échoue, le système propose les solutions suivantes :
- **Correction en un clic :** si le problème est simple — par exemple une page manquante —, il crée la page automatiquement.
- **Journal détaillé :** affiche le détail technique de l’erreur (par ex. erreur serveur 500) pour faciliter l’obtention d’assistance.
- **Nouvelle analyse :** après avoir résolu le problème, relancez le test pour vérifier l’état.

---

### Résumé de la section
- **Garantie de fonctionnement :** évitez de perdre des clients à cause de configurations incorrectes.
- **Diagnostic rapide :** déterminez en quelques secondes si un problème provient du serveur ou de la configuration.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 19.03.2026 | 4.21.2 | Création du guide d’utilisation de la santé du système et du test des réglages. |

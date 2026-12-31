---
id: cron-monitor
title: "Moniteur des tâches cron"
sidebar_label: "Moniteur des tâches cron"
sidebar_position: 15
slug: /core-configuration/cron-monitor
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’onglet Moniteur des tâches cron est l’espace d’administration dans lequel vous surveillez en temps réel l’état des tâches automatisées (opérations planifiées) que MHM Rentiva exécute en arrière-plan. Vous y accédez via **MHM Rentiva > Réglages > Moniteur des tâches cron**.

L’extension utilise le système WP-Cron pour des opérations telles que l’envoi des e-mails, l’annulation des réservations et le nettoyage des données.

---

## 🕒 Principales tâches suivies

Depuis ce panneau, vous pouvez consulter toutes les files d’attente et tâches planifiées propres à l’extension :

- **Annulation automatique des réservations :** supprime automatiquement du système les réservations en attente de paiement dont le délai a expiré.
- **File d’attente des e-mails :** met en file d’attente et envoie aux clients les messages de confirmation, de rappel ou de remerciement prévus.
- **Politiques de conservation des données :** supprime les anciens journaux et les données temporaires selon les durées de conservation définies dans les Réglages.
- **Vérification de la licence et des mises à jour :** effectue une validation périodique de la licence et vérifie la disponibilité de nouvelles versions de l’extension.

---

### 🖼️ IMAGE : PANNEAU DU MONITEUR DES TÂCHES CRON
*(Onglet Réglages > Moniteur des tâches cron — liste des tâches actives et boutons « Exécuter maintenant »)*

---

:::tip Intervention manuelle
Si une tâche apparaît comme « Planifié » mais semble bloquée, ou si vous avez besoin qu’elle s’exécute immédiatement, cliquez sur le bouton **« Exécuter maintenant »** à côté de la tâche concernée pour la déclencher manuellement.
:::

---

### Résumé de la section
- Profitez de la **transparence en arrière-plan** pour savoir quelles tâches le système effectuera et à quel moment.
- **Simplifiez la détection des erreurs** — une tâche cron qui ne s’exécute pas peut interrompre l’envoi des e-mails.
- Gardez le **contrôle opérationnel** en déclenchant manuellement les tâches critiques (par ex. l’annulation) chaque fois que nécessaire.

### Historique des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Documentation du Moniteur des tâches cron créée en tant que page autonome. |

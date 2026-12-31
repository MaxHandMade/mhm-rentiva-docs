---
id: settings-test
title: "Test des réglages (tests de diagnostic)"
sidebar_label: "Test des réglages"
sidebar_position: 16
slug: /core-configuration/settings-test
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’onglet Test des réglages est un outil de diagnostic qui vérifie automatiquement si toutes les parties de l’extension (base de données, e-mail, système de fichiers, intégration WooCommerce, etc.) sont correctement configurées. Accédez-y via **MHM Rentiva > Réglages > Test des réglages**.

Il garantit que votre système répond à toutes les exigences après l’installation de l’extension ou après des modifications du serveur.

---

## 🩺 Catégories de tests complètes

Le système effectue une analyse approfondie selon les rubriques principales suivantes :

- **Infrastructure e-mail :** connexion SMTP, nom de l’expéditeur des e-mails, disponibilité des modèles et délivrabilité du message de test.
- **Permissions du système de fichiers :** vérifie que les fichiers CSS, JS et de journal peuvent être écrits dans les répertoires prévus (par ex. `/uploads/mhm-rentiva/`).
- **Configuration de la sécurité :** validité des clés d’authentification, et activation des mécanismes de restriction d’IP et de la protection contre les attaques par force brute.
- **Intégration WooCommerce :** vérifie que les moyens de paiement, les règles de taxe et la synchronisation des produits sont entièrement compatibles avec l’extension.
- **État interne du système :** adéquation du mode SQL pour les performances, version de PHP et exactitude des réglages principaux de WordPress (fuseau horaire, etc.).

---

### 🛡️ Résultats du rapport de diagnostic

Signification de chaque ligne de l’écran du rapport :

| Icône | Statut | Description |
| :---: | :--- | :--- |
| ✅ | **RÉUSSI** | Le composant système concerné répond à toutes les exigences et fonctionne sans problème. |
| ❌ | **ÉCHEC** | Une erreur de configuration critique (par ex. permission d’écriture de fichier manquante). Doit être corrigée. |
| ⚠️ | **AVERTISSEMENT** | Le système est opérationnel, mais une amélioration des performances ou de la configuration est recommandée. |

---

### 🖼️ IMAGE : RAPPORT DU TEST DES RÉGLAGES
*(Réglages > onglet Test des réglages — liste des résultats de diagnostic et écran de synthèse du rapport)*

---

### Résumé de la section
- Exécutez ce test après chaque modification de configuration pour un **dépannage rapide**.
- Communiquez les résultats de cette page à notre équipe avant toute **demande d’assistance** afin d’accélérer le processus de diagnostic.
- Effectuez une **installation sécurisée** pour que vos clients ne rencontrent pas d’erreurs pendant le processus de réservation.

### Historique des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Documentation du Test des réglages (diagnostic) créée en tant que page autonome. |

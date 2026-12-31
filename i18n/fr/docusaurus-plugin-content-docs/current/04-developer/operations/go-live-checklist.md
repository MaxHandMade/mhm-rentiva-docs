---
id: go-live-checklist
title: "Liste de contrôle de mise en production (protocole de publication)"
sidebar_label: "Mise en production"
sidebar_position: 3
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Avertissement critique
Tous les éléments doivent être « verts » (validés) avant la mise en production. En particulier, l’exactitude des clés financières évite des erreurs de données irrécupérables.
:::

# 🚀 Liste de contrôle de mise en production

Ce protocole est conçu pour garantir la continuité du système et la sécurité des données lors des changements de version de MHM Rentiva.

---

## 🏗️ 1. Vérifications de l’infrastructure et de la licence

- [ ] **Activation du mode Pro :** la clé de licence a-t-elle été validée sur le serveur de production pour les vérifications `Mode::featureEnabled()` ?
- [ ] **Migrations SQL :** les scripts `up()` requis pour les tables `{$wpdb->prefix}mhmrentiva_*` se sont-ils exécutés sans erreur ?
- [ ] **HTTPS obligatoire :** a-t-on confirmé que le trafic des versements et des webhooks transite uniquement via HTTPS ?
- [ ] **SMTP / Mailer :** un e-mail de test a-t-il été correctement délivré via `Mailer::send()` ?

---

## 💰 2. Paramètres de sécurité financière

- [ ] **Secrets HMAC :** les jeux de clés et secrets API dédiés à l’environnement de production ont-ils été saisis correctement ?
- [ ] **Idempotence des webhooks :** a-t-on vérifié que des rappels répétés ne créent pas d’entrées en double dans `Ledger` (avec le mode test désactivé) ?
- [ ] **Codes de devise :** a-t-on confirmé que les réglages de devise actuels de WooCommerce sont compatibles avec MHM Rentiva `CurrencyHelper` ?
- [ ] **Gel de la gouvernance :** les autorisations financières critiques (approbation groupée) ont-elles été attribuées exclusivement aux rôles `Checker` autorisés ?

---

## ⚡ 3. Application et performances

- [ ] **Minification des ressources :** les fichiers CSS et JS ont-ils été minifiés pour l’environnement de production ?
- [ ] **Vidage du cache :** les transients et caches d’objets hérités de la version précédente ont-ils été vidés via `CacheManager` ?
- [ ] **Audit des codes courts :** les codes courts `[rentiva_...]` des pages de réservation critiques s’affichent-ils correctement ?
- [ ] **État des tâches cron :** les tâches de reporting financier déclenchées via `wp-cron` sont-elles actives ?

---

## 🚨 4. Préparation aux urgences (retour arrière)

- [ ] **Sauvegarde de la base de données :** l’accessibilité d’une sauvegarde récente de la base de données a-t-elle été vérifiée ?
- [ ] **Retour à une version antérieure :** un tag `git` ou une sauvegarde du paquet est-il prêt pour revenir à la version stable précédente en cas d’erreur ?
- [ ] **Communication :** toutes les parties prenantes (vendeurs, équipe des opérations) ont-elles été informées de la fenêtre de publication ?

## Résumé de la section
- Le protocole de mise en production fait partie intégrante du processus de publication des versions.
- Une seule lacune dans les éléments financiers place la publication au statut « Bloqué ».

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page enrichie avec l’activation PRO et les éléments de sécurité financière. |

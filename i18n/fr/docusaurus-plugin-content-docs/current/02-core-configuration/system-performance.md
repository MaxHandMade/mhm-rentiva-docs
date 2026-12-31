---
id: system-performance
title: "Réglages système et performances"
sidebar_label: "Système et performances"
sidebar_position: 11
slug: /core-configuration/system-performance
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La vitesse (mise en cache) et la sécurité (WAF — pare-feu d’application web) de l’extension sont gérées depuis ce centre. Configurez toutes les protections et optimisations de vitesse depuis l’onglet **MHM Rentiva > Réglages > Système et performances**.

---

## ⚡ Système et performances (mise en cache)

MHM Rentiva utilise une couche avancée de cache d’objets pour réduire la charge de la base de données.

- **Activer le cache d’objets :** lorsqu’il est actif, les requêtes de base de données sont stockées en mémoire, ce qui augmente considérablement la vitesse de chargement des pages.
- **Durées de vie (TTL) du cache :**
    - **Par défaut :** durée de stockage des données générales (heures).
    - **Listes :** durée de mise en cache des listes de véhicules et de réservations (minutes).
    - **Rapports et graphiques :** fréquence d’actualisation des statistiques (minutes).
- **Limite de requêtes meta :** nombre maximal de requêtes meta par requête. Une valeur basse permet de garder le système plus léger.

---

### 🖼️ IMAGE : RÉGLAGES SYSTÈME ET PERFORMANCES
*(Réglages > onglet Système et performances, réglages du cache et du TTL)*

---

## 🛡️ Contrôle des IP et pare-feu

Appliquez des restrictions par IP et par pays pour tenir les utilisateurs malveillants et les robots de spam à l’écart de votre système.

- **Liste blanche :** ajoutez ici les adresses IP de votre bureau ou de votre équipe de direction pour vous assurer qu’elles ne soient jamais bloquées.
- **Liste noire :** bloquez définitivement les IP malveillantes connues.
- **Restriction par pays :** ajoutez à la liste des pays autorisés uniquement ceux que vous desservez (par ex. TR, DE) et bloquez le reste du monde en un seul clic.

---

## 🔓 Règles de sécurité avancées

Règles de protection intégrées contre les types d’attaques les plus courants auxquels le système peut être confronté :

- **Protection contre la force brute :** verrouille temporairement les comptes en cas de tentatives répétées avec un mot de passe incorrect.
- **Protection contre les injections SQL et le XSS :** nettoie les données provenant des formulaires pour garantir la sécurité de la base de données.
- **Protection CSRF :** bloque les requêtes falsifiées et la manipulation des formulaires.

---

### 🖼️ IMAGE : PANNEAU SÉCURITÉ ET PARE-FEU
*(Onglet Réglages — interface de restriction des IP et des règles de sécurité)*

---

## 🚥 Limites de trafic et contrôle des requêtes (Limitation du débit)

Définissez des limites par IP et par minute pour empêcher l’utilisation abusive des ressources du système.

| Type de limite | Description |
| :--- | :--- |
| **Limite globale de requêtes** | Nombre total d’appels qu’un utilisateur peut effectuer vers les fonctions de l’extension. |
| **Requête de réservation** | Combien de nouvelles tentatives de réservation peuvent être effectuées depuis une même IP par minute ? |
| **Requête de paiement** | Limite les tentatives auprès de la passerelle de paiement pour prévenir les transactions frauduleuses. |

---

## 🩺 Maintenance et état du système

Consultez en temps réel les informations essentielles de votre serveur dans la section **« État du système »** en bas de la page :
- Versions de PHP / WordPress
- Type de serveur (Apache, Nginx, etc.)
- **Mode SQL :** vérifie si vous fonctionnez en mode `High Performance` pour des performances optimales.

### Résumé de la section
- Le **cache d’objets** augmente la vitesse et réduit la charge de la base de données.
- La **Limitation du débit** stoppe les attaques de robots et les tentatives de force brute.
- Les **règles WAF** fournissent un bouclier de sécurité au niveau logiciel.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Création du guide Système, performances et sécurité (WAF). |

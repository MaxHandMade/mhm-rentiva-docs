---
id: comments
title: "Avis et notes (Réglages)"
sidebar_label: "Avis"
sidebar_position: 7
slug: /core-configuration/comments
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’onglet Avis est le point central de gestion des retours clients, des notes et de la protection contre le spam après une expérience de location de véhicule. Vous y accédez via **MHM Rentiva > Réglages > Avis**.

---

## ⚙️ Configuration générale

Les règles de fonctionnement essentielles du système d’avis sont définies ici :

- **Approuver automatiquement les avis :** lorsque cette option est cochée, les avis sont publiés immédiatement, sans passer par la modération de l’administrateur.
- **Exiger la connexion :** limite la soumission d’avis aux seuls utilisateurs connectés.
- **Autoriser les avis des invités :** permet aux utilisateurs non inscrits de soumettre un avis avec leur nom et leur adresse e-mail.

---

## 🎨 Réglages d’affichage

Préférences d’affichage sur le front-end :

- **Avis par page :** nombre d’avis listés sur une seule page (par ex. 10).
- **Afficher les évaluations :** active ou désactive le système de notation par étoiles.
- **Afficher les avatars :** affiche les photos de profil des utilisateurs (Gravatar).
- **Modifier et supprimer :** permet aux utilisateurs de modifier ou de supprimer leurs propres avis dans un délai défini (en minutes).

---

## 🛡️ Spam et sécurité

Protège le système contre les contenus malveillants et les robots :

- **Protection anti-spam :** active le système de filtrage intelligent.
- **Activer la limitation de fréquence :** empêche un même utilisateur de soumettre trop d’avis en peu de temps (par ex. une limite de 1 avis par minute).
- **Mots bloqués :** liste noire de mots qui bloquent automatiquement le contenu s’ils figurent dans un avis. Ajoutez les entrées séparées par des virgules (par ex. spam, casino, viagra).

---

### 🖼️ IMAGE : PANNEAU DES RÉGLAGES DES AVIS
*(Onglet Réglages > Avis, groupes de réglages organisés en accordéon)*

---

## ⚡ Cache et performances

Utilisé pour réduire la charge de la base de données sur les sites à fort trafic :

- **Activer le cache des avis :** stocke les listes d’avis en mémoire temporaire.
- **Durée du cache (minutes) :** durée pendant laquelle les listes restent à jour (par ex. 5 min).

---

### Résumé de la section
- Utilisez le **processus d’approbation** pour contrôler la qualité du contenu.
- Utilisez les **filtres anti-spam** pour conserver un espace d’avis propre.
- Utilisez le **système de notation** pour apporter une preuve sociale aux autres clients.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Documentation Avis (Réglages) créée à partir d’une capture d’écran du panneau et de l’analyse du code. |

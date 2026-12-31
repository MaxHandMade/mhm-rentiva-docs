---
id: vehicle-management
title: "Gestion des véhicules (Réglages)"
sidebar_label: "Gestion des véhicules"
sidebar_position: 2
slug: /core-configuration/vehicle-management
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’onglet Gestion des véhicules regroupe les règles de réservation de votre flotte : pour quelle durée, combien de temps à l’avance et où un véhicule peut être loué. Vous y accédez via **MHM Rentiva > Réglages > Gestion des véhicules**.

---

## 💰 Les prix se trouvent dans le calendrier tarifaire

Depuis la version 6.7.0, cet onglet ne contient plus de champs de prix. Le multiplicateur de prix de base, les multiplicateurs par jour de la semaine (l’ancien multiplicateur de week-end), les saisons et les périodes spéciales se trouvent sur une seule page : [Calendrier tarifaire](../03-features-usage/pricing-calendar.md). Vos anciennes valeurs y ont été déplacées lors de la mise à jour ; les prix n’ont pas changé.

Les taxes proviennent de WooCommerce (**WooCommerce > Réglages > Taxe**).

---

## 📅 Réglages de disponibilité des véhicules

Les règles qui déterminent pour quelle durée et à quelles conditions les clients peuvent louer des véhicules sont définies ici.

- **Durée de location minimale / maximale :** le nombre minimal et maximal de jours pendant lesquels les véhicules peuvent être loués (par défaut : 1 – 30 jours). La règle est vérifiée dans le formulaire de réservation, dans le panier et lors de la validation de commande, pour les réservations manuelles et lorsque vous modifiez une réservation. Le personnel peut faire une exception, voir [Réservations](../03-features-usage/bookings.md).
- **Jours de réservation à l’avance :** combien de temps à l’avance, à partir d’aujourd’hui, les clients peuvent effectuer une réservation (par ex. 365 jours).
- **Autoriser la réservation le jour même :** lorsque cette option est cochée, les clients peuvent créer une demande de réservation pour le jour en cours (location d’urgence).
- **Lieu de location par défaut (solution de repli) :** si aucun lieu spécifique n’est défini pour un véhicule ou pour le propriétaire du véhicule (vendeur), le système utilise ce lieu « de repli ».

Depuis la version 6.8.0, **Jours de réservation à l’avance** et **Autoriser la réservation le jour même** sont vérifiés par le serveur, et pas seulement par le calendrier : dans le formulaire de réservation, le prix, les réponses de disponibilité (REST comprise), la recherche, ainsi que dans le panier et lors de la validation de commande. Une location restée dans le panier jusqu’à ce que sa date ne soit plus autorisée est supprimée avec un message. Une réservation déjà effectuée à temps, et dont les dates sont toujours bloquées, peut encore être payée. Les transferts ne sont pas concernés.

Une réservation saisie par votre personnel sur l’écran de réservation n’est **pas** limitée. Un administrateur du site qui utilise le formulaire de réservation public est limité comme n’importe quel visiteur.

---

### Résumé de la section
- Définissez les prix dans le [Calendrier tarifaire](../03-features-usage/pricing-calendar.md).
- Utilisez les **Limites de disponibilité** pour définir vos limites opérationnelles (jours min./max.).

### Historique des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Les règles de réservation le jour même et à l’avance sont vérifiées par le serveur sur chaque parcours client. |
| 23.12.2026 | 6.7.0 | Les champs de prix ont été déplacés vers le calendrier tarifaire ; les limites de jours de location sont vérifiées sur chaque parcours. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Documentation Gestion des véhicules (Réglages) créée à partir d’une capture d’écran du panneau et d’une analyse du code. |

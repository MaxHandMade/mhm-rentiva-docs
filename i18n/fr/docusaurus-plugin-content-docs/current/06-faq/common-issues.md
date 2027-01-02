---
id: common-issues
title: "Problèmes courants et solutions"
sidebar_label: "Problèmes courants"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page présente les problèmes techniques et opérationnels les plus courants que peuvent rencontrer les utilisateurs et administrateurs de MHM Rentiva, ainsi que les étapes de résolution rapide.
:::

# 🛠️ Problèmes courants et solutions

Les sujets ci-dessous sont organisés autour des scénarios les plus fréquemment rencontrés dans les demandes d’assistance.

---

## 📅 1. Problèmes de réservation et de calendrier

### Une réservation est créée mais n’apparaît pas dans le calendrier ?
- **Motif :** le calendrier affiche les réservations ayant le statut `pending`, `confirmed`, `in_progress` ou `completed`. Une réservation annulée, remboursée, marquée comme non présentée ou placée dans la corbeille n’est pas affichée.
- **Solution :** vérifiez le statut dans la liste des réservations. Si la réservation doit occuper le calendrier, rouvrez-la ou restaurez-la.

### Vous obtenez l’erreur « Les dates sélectionnées ne sont pas disponibles » ?
- **Motif :** une autre réservation confirmée existe sur ces dates, ou le véhicule est en mode « Maintenance ».
- **Solution :** vérifiez les restrictions personnalisées sous `Vehicle Settings > Availability` ou examinez les conflits `Util::has_overlap()`.

### Les visiteurs voient « Les prix ne peuvent pas être calculés pour le moment. Veuillez réessayer. » ?
- **Motif :** le calendrier des prix n’a pas pu être lu. Plutôt que d’afficher un prix erroné, aucun prix n’est affiché et aucune réservation n’est effectuée.
- **Solution :** il s’agit généralement d’un problème de base de données passager qui se résout de lui-même. S’il persiste, ouvrez **MHM Rentiva > Calendrier des prix**, vérifiez les valeurs et cliquez sur **Enregistrer les modifications** ; l’enregistrement répare le calendrier. Consultez [Si les prix ne peuvent pas être calculés](../03-features-usage/pricing-calendar.md#if-prices-cannot-be-calculated).

### Une réservation est refusée en raison du nombre de jours ?
- **Motif :** la location est plus courte ou plus longue que les limites définies sous **Réglages > Gestion des véhicules**, ou plus courte que le nombre minimum de jours d’une période du calendrier des prix (Pro).
- **Solution :** modifiez les limites, ou saisissez vous-même la réservation et cochez **Enregistrer en dehors des règles de location**. Consultez [Limites de jours de location](../03-features-usage/bookings.md#rental-day-limits).

---

## 💳 2. Paiement et intégration WooCommerce

### Le paiement a réussi mais le statut de la réservation n’a pas changé ?
- **Motif :** le signal Webhook ou IPN (Instant Payment Notification) de WooCommerce ne parvient pas à MHM Rentiva.
- **Solution :**
    1. Vérifiez les journaux d’erreurs sous WooCommerce > État > Journaux.
    2. Utilisez `Order > Actions > Re-send Payment Notification` pour un déclenchement manuel.
    3. Vérifiez les correspondances de statuts dans la classe `WooCommerceBridge`.

### Erreur « Aucun moyen de paiement disponible » sur la page de paiement ?
- **Motif :** la devise définie pour le véhicule ne correspond pas à la devise acceptée par le moyen de paiement.
- **Solution :** vérifiez les réglages `CurrencyHelper` et les restrictions des moyens de paiement WooCommerce.

### L’option d’acompte est absente, un code promo est refusé ou une réservation a été annulée pour un solde restant impayé ?
- **Motif :** **Solde restant** est réglé sur **En ligne** sous **Réglages > Gestion des réservations**. L’acompte n’est proposé que s’il reste du temps pour payer le reste, une réservation payée en ligne est réglée séparément, sans code promo, et un solde restant impayé annule la réservation à l’échéance.
- **Solution :** consultez [Solde restant : questions fréquentes](./payment-troubleshooting.md#remaining-payment-faq).

---

## 👤 3. Problèmes liés aux vendeurs

### Impossible d’accéder au tableau de bord vendeur (erreur 403) ?
- **Motif :** le rôle `rentiva_vendor` n’a pas été attribué à l’utilisateur, ou le compte est au statut « Suspendu ».
- **Solution :** activez le compte depuis le profil utilisateur et vérifiez le rôle.

### Le solde du vendeur affiche 0 ?
- **Motif :** la réservation n’est pas encore passée au statut `completed`, ou l’écriture du registre (Ledger) n’a pas encore été `cleared`.
- **Solution :** consultez la section « Cycle des gains » dans la documentation `Payouts & Ledger`.

---

## ⚡ 4. Problèmes de performance et d’interface

### Les modifications ne sont pas visibles sur le site public ?
- **Motif :** mise en cache agressive des pages (WP Rocket, LiteSpeed, etc.) ou cache du navigateur.
- **Solution :**
    1. Effectuez une « purge du cache » depuis les réglages de MHM Rentiva.
    2. Essayez d’utiliser le paramètre `cache="false"` dans les codes courts.

### Sur un site Polylang ou WPML, les visiteurs voient des noms dans une autre langue ?
- **Depuis la version 6.4.0 :** le message de disponibilité de la page du véhicule ainsi que les noms de carburant, de transmission et de catégorie de la barre latérale de recherche s’affichent dans la langue de chaque visiteur. Les caches partagés de MHM Rentiva ne contiennent aucun texte ; les noms de catégories sont lus depuis les termes de votre extension de traduction.
- **Solution si une langue affiche encore des noms erronés :** traduisez les catégories de véhicules dans votre extension de traduction, puis videz le cache de vos pages.

### Comment configurer un site en plusieurs langues ? {#multilingual-site}
Depuis la version 6.10.0, les liens, les adresses des véhicules, le menu des langues et le hreflang mènent à la page dans la langue du visiteur. Cela a été testé avec Polylang.
1. **Pages :** créez chaque page MHM Rentiva une fois par langue et liez les pages comme traductions les unes des autres dans votre extension de traduction.
2. **Véhicules :** ne les traduisez pas. Conservez un seul exemplaire de chaque véhicule ; il est affiché dans toutes les langues. Si votre extension de traduction conserve une copie pour chaque langue, chaque copie a son propre calendrier et le même véhicule peut être loué deux fois. MHM Rentiva vous en avertit.
3. **Panier, validation de la commande et Mon compte :** ces pages appartiennent à WooCommerce, c’est donc le module WooCommerce de votre extension de traduction qui les associe. Avec Polylang gratuit seul, la page de commande s’affiche dans la langue principale.
4. **Pages des vendeurs (Pro) :** l’annuaire des vendeurs et chaque page de vendeur ont une adresse dans chaque langue. Le mot dans l’adresse est le même dans toutes les langues.

### Les services de carte ou de localisation ne fonctionnent pas ?
- **Motif :** clé d’API Google Maps non valide ou référent HTTP restreint.
- **Solution :** testez la clé depuis MHM Rentiva > Réglages > onglet API.

---

## 📝 Liste de contrôle de dépannage
Si le problème persiste, suivez ces étapes :
1. Activez le mode `WP_DEBUG`.
2. Consultez les enregistrements `AdvancedLogger` (journaux système).
3. Désactivez temporairement les autres extensions pour détecter d’éventuels conflits.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 02.01.2027 | 6.10.0 | Configuration d’un site multilingue. |
| 23.12.2026 | 6.7.0 | Prix impossibles à calculer et réservations refusées en raison du nombre de jours. |
| 01.12.2026 | 6.5.0 | Ajout de la question sur le solde restant. |
| 18.11.2026 | 6.4.0 | Ajout d’une remarque sur le multilingue (Polylang/WPML). |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Ajout d’éléments de dépannage détaillés pour les réservations, les paiements et les vendeurs. |

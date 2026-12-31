---
slug: rentiva-pro-v6.8.1-release
title: "MHM Rentiva Pro 6.8.1 — Anonymisation complète des comptes, noms des statuts du registre des vendeurs, note du siège enfant et pluriels dans les compteurs des rapports"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, reports]
date: 2026-12-15T12:30
---

6.8.1 rend l’anonymisation des comptes du nettoyage automatique des comptes complète et fiable, exclut de ce nettoyage les vendeurs suspendus ou bannis, nomme chaque statut du registre des vendeurs, conserve les barres obliques inverses dans la note du siège enfant et utilise le singulier et le pluriel dans les compteurs des rapports. **Pro n’exécute aucune opération sur la base de données lors de cette mise à jour.** **Mettez à jour MHM Rentiva (Lite) vers la version 6.6.1 en même temps :** Pro 6.8.1 nécessite MHM Rentiva 6.6.0 ou une version ultérieure. Les sites disposant d’une licence voient une ligne « 6.8.1 est disponible » sous MHM Rentiva Pro dans l’écran Extensions ; téléchargez le fichier ZIP depuis votre compte wpalemi.com, puis téléversez-le.

<!--truncate-->

## Anonymisation des comptes

- **Résultat fiable.** Le nettoyage ne marque plus un compte comme anonymisé lorsque WordPress a refusé la mise à jour. Il consigne « User anonymization failed » dans le journal et réessaie lors du nettoyage suivant.
- **Complète.** L’anonymisation d’un compte remplace l’identifiant (`anonymous_<id>`), l’adresse e-mail (`anonymous_<id>@anonymized.invalid`) et le nom affiché (« Anonymous User »). Elle efface le profil (prénom et nom, pseudonyme, description, site web), le téléphone et l’adresse MHM Rentiva, les champs de facturation et de livraison WooCommerce ainsi que les cartes de paiement enregistrées, les mots de passe d’application, les sessions et le panier persistant, et modifie le mot de passe. Aucun message « votre adresse e-mail a changé » n’est envoyé à l’ancienne adresse, et un choix « ne pas m’envoyer d’e-mail » est conservé.
- **Multisite.** Seul un compte qui appartient uniquement à ce site et qui n’est pas super administrateur est anonymisé.
- **Les comptes conservés sont consignés.** Un compte conservé au titre de la conservation légale est consigné au niveau de journalisation par défaut (« User retained… », une fois par jour et par utilisateur).
- **Les vendeurs restent.** Le compte d’un vendeur suspendu ou banni, même si son rôle est redevenu client, n’est ni supprimé ni anonymisé par le nettoyage ; la fiche du vendeur est soumise à la conservation légale.

Consultez [Confidentialité et données personnelles](/docs/features-usage/privacy-personal-data).

## Vendeurs, services supplémentaires et rapports

- **Registre des vendeurs.** Chaque statut s’affiche avec son nom traduit et sa couleur ; une écriture retenue affiche **En attente**.
- **Note du siège enfant.** La note d’un service supplémentaire conserve les barres obliques inverses lors de l’enregistrement.
- **Compteurs des rapports.** Les nombres placés devant un nom (jours, réservations, véhicules) et le message de durée minimale du rapport des vendeurs utilisent le singulier et le pluriel dans toutes les langues fournies.
- **Espagnol.** « Transfer » (le service de transfert de véhicules) s’affiche désormais « Traslado » ; les libellés relatifs au virement bancaire sont inchangés.

---

**Où l’obtenir.** MHM Rentiva Pro est disponible depuis votre compte [wpalemi.com](https://wpalemi.com). La mise à jour précédente est décrite dans les [notes de version de Pro 6.8.0](/blog/rentiva-pro-v6.8.0-release).

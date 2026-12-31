---
slug: rentiva-pro-v6.7.1-release
title: "MHM Rentiva Pro 6.7.1 — Une adresse de profil pour les vendeurs approuvés, les vendeurs sur les fiches de véhicules et des relevés de versement qui affichent les remboursements sur une ligne distincte"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, license]
date: 2026-12-02T12:30
---

La version 6.7.1 est une petite mise à jour de la place de marché des vendeurs. Un vendeur que vous approuvez reçoit désormais son adresse de profil, de sorte que sa fiche dans l’annuaire renvoie vers sa page, et un vendeur approuvé conserve le rôle de vendeur lorsque vous enregistrez son profil utilisateur. Les fiches de véhicules de location affichent le vendeur, et le relevé de versement présente les remboursements clients sur une ligne distincte. **Mettez d’abord à jour MHM Rentiva (Lite) vers la version 6.5.1, puis Pro :** avec une version plus ancienne de Lite, Pro 6.7.1 se désactive en affichant un avis. Pro n’exécute aucune opération sur la base de données lors de cette mise à jour. Les sites disposant d’une licence voient une ligne « 6.7.1 est disponible » sous MHM Rentiva Pro dans l’écran Extensions ; téléchargez le ZIP depuis votre compte wpalemi.com et téléversez-le.

<!--truncate-->

## Vendeurs

- **L’approbation d’un vendeur lui attribue son adresse de profil,** de sorte que la fiche du vendeur dans l’annuaire renvoie vers sa page.
- **Un vendeur approuvé ou dont la suspension est levée conserve le rôle de vendeur** lorsqu’un administrateur enregistre son profil utilisateur.
- **Les fiches de véhicules de location affichent le vendeur :** une étiquette **Concessionnaire**, le nom du vendeur sous forme de lien et la note.
- **Registre des vendeurs :** la colonne **État** est traduite.
- **Écran de candidature des vendeurs :** **Contrat accepté** affiche l’heure dans le fuseau horaire du site.
- **L’avertissement « Les commissions des vendeurs ne sont pas enregistrées »** est masqué sur un site sans vendeurs.

## Relevés de versement

- **Les remboursements clients figurent sur une ligne distincte « Remboursements de la période »,** et ne sont plus comptabilisés comme des pénalités. Les relevés antérieurs affichent chaque remboursement une seule fois. Les totaux restent inchangés.

## Localisations

- **Localisations > Dernier transfert** affiche la date de la dernière réservation de transfert.

## Licence

- **La vérification du site lors de l’activation** ne renvoie que l’empreinte (hash) du site. La constante `MHM_RENTIVA_LICENSE_PING_SECRET` n’est plus lue ; vous pouvez donc la supprimer de `wp-config.php`.

## Éditeurs

- **Messages :** l’option **Masquer la navigation** est retirée des éditeurs. Elle n’avait aucun effet, et les pages existantes restent inchangées.

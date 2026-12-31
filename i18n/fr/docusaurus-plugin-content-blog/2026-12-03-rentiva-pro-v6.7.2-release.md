---
slug: rentiva-pro-v6.7.2-release
title: "MHM Rentiva Pro 6.7.2 — Commissions des vendeurs enregistrées pendant l'expiration de la licence, réservations payées conservées chez leur vendeur, et corrections des e-mails et rapports"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, reports]
date: 2026-12-03T12:30
---

La version 6.7.2 préserve l'intégralité du compte d'un vendeur. Les commissions sont enregistrées pendant que la licence est expirée ou en cours de renouvellement, une réservation payée reste chez son vendeur, et une commande en paiement à la livraison repassée à l'état En cours conserve sa commission en attente. Les e-mails enregistrés de Pro affichent les valeurs des balises sous forme de texte, et le rapport clients compte tous les clients. **Mettez d'abord à jour MHM Rentiva (Lite) vers la version 6.5.2, puis Pro :** avec une version plus ancienne de Lite, Pro 6.7.2 se désactive en affichant un avertissement. Pro n'exécute aucune étape de base de données lors de cette mise à jour. Les sites sous licence voient une ligne « 6.7.2 est disponible » sous MHM Rentiva Pro sur l'écran Extensions ; téléchargez le fichier ZIP depuis votre compte wpalemi.com et téléversez-le.

<!--truncate-->

## Commissions des vendeurs

- **Enregistrées pendant l'expiration de la licence.** Tant que Pro est actif, les crédits, remboursements et retenues sont enregistrés même lorsque la licence a expiré ou est en cours de renouvellement, de sorte que les gains d'un vendeur sont complets lorsque vous renouvelez. Les versements (demandes de versement, relevés, apurement du solde, espace vendeur) nécessitent toujours la licence. Les commandes payées pendant que Pro est désactivé ne sont pas enregistrées.
- **Le solde restant reste en ligne** sur le véhicule d'un vendeur pendant l'expiration de la licence, comme avec une licence.
- **Une réservation payée reste chez son vendeur.** Une réservation pour laquelle de l'argent est engagé peut être déplacée vers d'autres véhicules du même vendeur, mais pas vers le véhicule d'un autre vendeur : « Une réservation payée ne peut pas être déplacée vers le véhicule d'un autre vendeur. Annulez-la et créez une nouvelle réservation. » Nécessite MHM Rentiva 6.5.2.
- **Paiement à la livraison repassé à l'état En cours.** Une commande repassée de Terminée à **En cours** met en attente la commission de son vendeur, avec une note de commande indiquant de ne la libérer qu'une fois le paiement reçu. Terminer à nouveau la commande la libère.
- **Espace vendeur :** une commission en attente est libérée 7 jours après le paiement ; le panneau indiquait auparavant qu'elle était libérée à la fin de la location.

## Sécurité

- **Les corps d'e-mails enregistrés de Pro** (e-mails de vendeur, de message, de versement et de véhicule) affichent les valeurs des balises, telles que le nom d'un client ou un message, sous forme de texte. Nécessite MHM Rentiva 6.5.2.

## Vendeurs, rapports et page Licence

- **Avatars des vendeurs :** l'avatar à initiales est un véritable fichier situé sous `uploads/mhm-rentiva-avatars/`. L'avatar d'en-tête d'un vendeur connecté n'affiche plus d'image cassée, et les données structurées de la vitrine du vendeur ne contiennent plus une adresse `data:` comme image.
- **Rapport clients :** sur un site comptant plus de 100 clients, les totaux, les groupes et les décomptes de nouveaux clients / clients ayant reloué couvrent tous les clients de la période. La liste affiche les 50 premiers.
- **Page Licence :** l'ouverture de **Désactiver sur ce site** ne comprime plus le texte de la carte de transfert ; la confirmation s'ouvre en dessous.

## Pour les développeurs

- **Filtre** `mhmrentiva_pro_unpaid_processing_methods( array $methods, WC_Order $order )` : moyens de paiement pour lesquels l'état **En cours** signifie que l'argent n'est pas encore encaissé (par défaut `cod`). Ils suivent les règles de paiement à la livraison ci-dessus.
- **Supprimé :** l'attribut inutilisé `hide_nav` de `[rentiva_vendor_bookings]`. Les pages qui le définissent s'affichent comme auparavant.

---

**Où l'obtenir.** MHM Rentiva Pro est disponible depuis votre compte [wpalemi.com](https://wpalemi.com). La mise à jour précédente est décrite dans les [notes de version de Pro 6.7.1](/blog/rentiva-pro-v6.7.1-release).

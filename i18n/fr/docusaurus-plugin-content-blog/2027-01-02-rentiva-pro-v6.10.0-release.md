---
slug: rentiva-pro-v6.10.0-release
title: "MHM Rentiva Pro 6.10.0 — Des transferts payés dans le véhicule et des pages vendeurs dans toutes les langues"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, multilingual]
date: 2027-01-02T16:00
---


Avec la version 6.10.0, un transfert peut être payé dans le véhicule, et le formulaire demande où le passager est pris en charge. Les pages des vendeurs répondent dans toutes les langues d’un site multilingue. **Mettez d’abord Pro à jour, puis [MHM Rentiva 6.10.0](/blog/rentiva-v6.10.0-release).** Pro 6.10.0 nécessite MHM Rentiva 6.7.0 ou une version ultérieure ; la partie linguistique, le paiement dans le véhicule et les remboursements d’une commande partagée nécessitent MHM Rentiva 6.10.0. Deux étapes de base de données s’exécutent automatiquement et conservent vos données. Les sites disposant d’une licence voient une ligne « 6.10.0 est disponible » sous MHM Rentiva Pro dans l’écran Extensions ; téléchargez le fichier ZIP depuis votre compte wpalemi.com, puis téléversez-le.

<!--truncate-->

## Transferts

- **Paiement dans le véhicule :** un nouveau type de paiement pour les transferts avec vos propres véhicules. Le visiteur envoie une demande, vous l’approuvez et le passager paie dans le véhicule. Il est désactivé tant que vous ne le choisissez pas ; les véhicules des vendeurs sont payés comme avant.
- **L’adresse du passager :** un transfert demande l’adresse à chaque extrémité qui n’est pas un aéroport. Vous la voyez sur l’écran de la réservation et dans la liste des transferts.
- **Suggestions d’adresses :** avec votre propre clé Geoapify, des adresses sont proposées pendant que le passager saisit. Le navigateur du visiteur ne reçoit jamais la clé, et Geoapify ne reçoit jamais l’adresse IP du visiteur.
- **Une recherche qui propose ce qui est réellement possible :** pas d’heures passées ni de véhicules en maintenance, et seulement des lieux reliés par un itinéraire. Sur un site avec beaucoup de véhicules, elle répond en une fraction de seconde.
- **Les bagages en termes clairs :** les cartes indiquent combien de grandes et de petites valises peuvent tenir. Les passagers, les bagages et le numéro de vol figurent dans le panier, la commande et ses e-mails.

Consultez [Réglages des transferts](/docs/core-configuration/transfer-settings).

## Vendeurs et langues

- L’annuaire des vendeurs et les pages des vendeurs ont une adresse dans toutes les langues, et le menu des langues mène au même vendeur.
- Dans le menu d’une extension de traduction, Pro semblait désactivé, car la licence prenait la langue de l’adresse pour un autre site. C’est corrigé, et les sites disposant aujourd’hui d’une licence la conservent.
- Pro est désormais fourni en neuf langues en plus de l’anglais : le néerlandais, le polonais et le russe sont nouveaux.

## Réservations

- Un changement de véhicule, un retard de vol ou une vente enregistrés au même moment ne peuvent plus placer deux réservations sur un même véhicule.
- Lorsqu’une réservation annulée partage sa commande avec la réservation d’un autre vendeur, sa part n’est pas remboursée automatiquement ; c’est vous qui décidez.
- Une localisation peut comporter une adresse, un numéro de téléphone, des horaires d’ouverture et une position sur la carte pour les visiteurs. Consultez [Localisations](/docs/features-usage/locations).

---

**Où l’obtenir.** MHM Rentiva Pro est disponible depuis votre compte [wpalemi.com](https://wpalemi.com). La mise à jour précédente est décrite dans les [notes de version de Pro 6.9.1](/blog/rentiva-pro-v6.9.1-release).

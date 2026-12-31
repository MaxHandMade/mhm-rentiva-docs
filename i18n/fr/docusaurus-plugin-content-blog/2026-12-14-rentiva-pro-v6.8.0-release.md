---
slug: rentiva-pro-v6.8.0-release
title: "MHM Rentiva Pro 6.8.0 — Véhicules des vendeurs sur les documents de location et données conservées pendant la durée de conservation"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, documents, privacy]
date: 2026-12-14T12:30
---

6.8.0 fonctionne avec les documents de location et la durée de conservation de MHM Rentiva 6.6.0. Les documents relatifs au véhicule d’un vendeur désignent votre site comme plateforme intermédiaire et mentionnent le vendeur comme propriétaire du véhicule, et l’effacement des données personnelles, le vidage de la corbeille et le nettoyage automatique des comptes conservent ce qui appartient à une réservation pendant la durée de conservation que vous avez définie. **Mettez d’abord à jour MHM Rentiva (Lite) vers la version 6.6.0, puis Pro :** avec une version de Lite plus ancienne, Pro 6.8.0 se désactive en affichant un avis. Pro n’exécute aucune opération sur la base de données lors de cette mise à jour. Les sites disposant d’une licence voient une ligne « 6.8.0 est disponible » sous MHM Rentiva Pro sur l’écran Extensions ; téléchargez le fichier ZIP depuis votre compte wpalemi.com et téléversez-le.

<!--truncate-->

## Véhicules des vendeurs sur les documents de location

Lorsqu’un véhicule réservé appartient à un vendeur, ses documents — le contrat de location ainsi que les procès-verbaux de prise en charge et de restitution — portent toujours les coordonnées professionnelles de votre site, désormais sous l’intitulé **Plateforme intermédiaire**, et ajoutent une ligne **Propriétaire du véhicule** avec les coordonnées du vendeur : le nom du titulaire du compte (ou le nom public), la ville, ainsi que le centre des impôts avec un numéro fiscal à 10 chiffres. Un numéro à 11 chiffres est un numéro d’identité personnel et n’apparaît jamais sur le document du locataire. Chaque élément tient sur une seule ligne de texte brut de 120 caractères au maximum, figée lorsque le document est scellé. Ces coordonnées sont déclarées par le vendeur lui-même et ne sont pas vérifiées.

Le personnel voit un avis dans le bloc **Documents** de la réservation : « Ce véhicule appartient à un vendeur. Les coordonnées professionnelles figurant sur ses documents sont celles du site. » Les sites sans vendeurs ne constatent aucun changement, et la fonctionnalité continue de fonctionner après l’expiration d’une licence. Consultez [Gestion des vendeurs](/docs/vendor/vendor-management) et [Documents de location](/docs/features-usage/rental-documents).

## Conservé pendant la durée de conservation que vous avez définie

- **L’effacement des données personnelles** conserve les fils de messages d’une réservation pendant la durée de conservation et les signale comme conservés : « N fils de messages sont conservés jusqu’à la fin de la durée de conservation de leur réservation. » Une nouvelle demande après cette durée les efface. Un fil dont la réservation ne peut pas être vérifiée n’est pas effacé non plus, et il est signalé comme tel.
- **Le vidage automatique de la corbeille de WordPress** conserve une conversation mise à la corbeille dont la réservation est encore dans la durée de conservation ; elle est supprimée une fois cette durée écoulée. La suppression définitive manuelle reste possible.
- **Le nettoyage automatique des comptes** ne supprime ni n’anonymise un compte dont une réservation est encore dans la durée de conservation, ou dont les réservations ne peuvent pas être lues.

Consultez [Messages](/docs/features-usage/messages) et [Confidentialité et données personnelles](/docs/features-usage/privacy-personal-data).

## Nom

Les textes visibles par les utilisateurs désignent le produit par son nom complet, MHM Rentiva : avis de licence, écrans des vendeurs et rôle de vendeur. Un rôle de vendeur créé sous le nom « Rentiva Vendor » est renommé une seule fois.

---

**Où l’obtenir.** MHM Rentiva Pro est disponible depuis votre compte [wpalemi.com](https://wpalemi.com). La mise à jour précédente est décrite dans les [notes de version de Pro 6.7.2](/blog/rentiva-pro-v6.7.2-release).

---
slug: rentiva-pro-v6.9.1-release
title: "MHM Rentiva Pro 6.9.1 — Des rapports prêts pour le paiement à la prise en charge, et des textes qui conservent leurs retours à la ligne"
authors: [maxhandmade]
tags: [release, rentiva, pro, reports]
date: 2026-12-29T12:00
---


La version 6.9.1 prépare Pro au type de paiement **Paiement à la prise en charge** de [MHM Rentiva 6.9.0](/blog/rentiva-v6.9.0-release). **Mettez Pro à jour avant d’activer ce type de paiement.** Pro 6.9.1 nécessite MHM Rentiva 6.7.0 ou une version ultérieure, vous pouvez donc mettre à jour les deux dans l’ordre de votre choix. Aucune étape de base de données n’est exécutée. Les sites disposant d’une licence voient une ligne « 6.9.1 est disponible » sous MHM Rentiva Pro dans l’écran Extensions ; téléchargez le fichier ZIP depuis votre compte wpalemi.com, puis téléversez-le.

<!--truncate-->

## Le chiffre d’affaires est comptabilisé quand l’argent est là

Les rapports, les chiffres clients et l’activité d’un vendeur comptabilisent une réservation payée à la prise en charge **une fois son paiement marqué**, et non lorsque la demande est approuvée. Les autres réservations sont comptabilisées comme auparavant.

Le réglage **Paiement à la prise en charge** indique désormais aussi que les véhicules des vendeurs et les transferts sont payés comme d’habitude. Consultez [Paiement à la prise en charge](/docs/core-configuration/payments#pay-at-pickup).

## Vos textes conservent leurs retours à la ligne

Le contrat vendeur, l’adresse de l’entreprise sur les relevés et le pied de page des relevés ne perdent plus leurs retours à la ligne lorsque tous les réglages sont enregistrés en même temps, par exemple par l’assistant de configuration. Si un texte est déjà devenu une seule longue ligne, ajoutez à nouveau les retours à la ligne et enregistrez.

## PHP 8.2

Pro requiert désormais PHP 8.2 ou une version plus récente, comme MHM Rentiva lui-même depuis la version 6.7.1.

---

**Où l’obtenir.** MHM Rentiva Pro est disponible depuis votre compte [wpalemi.com](https://wpalemi.com). La mise à jour précédente est décrite dans les [notes de version de Pro 6.9.0](/blog/rentiva-pro-v6.9.0-release).

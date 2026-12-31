---
id: tr-rental-regulation-2027
title: "Réglementation turque sur la location de véhicules (2027) et MHM Rentiva"
sidebar_label: "Réglementation turque 2027"
sidebar_position: 17
slug: /core-configuration/tr-rental-regulation-2027
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::caution Avertissement
MHM Rentiva est un logiciel. Ces outils fournissent des champs, des réglages et des documents pour vos obligations au titre du règlement turc « Motorlu Kara Taşıtlarının Kiralanması Hakkında Yönetmelik » (Règlement sur la location de véhicules terrestres à moteur, Journal officiel 33341, en vigueur au 1/1/2027). Ces obligations restent les vôtres. MHM Rentiva ne garantit pas la conformité juridique et ne fournit aucun conseil juridique. Les modèles et exemples de textes sont un point de départ ; faites-les relire par votre avocat.
:::

Ce que MHM Rentiva 6.6.0 enregistre pour les entreprises de location turques. Tout est désactivé ou vide par défaut ; la mise à jour ne modifie rien tant que vous ne l’activez pas.

- **Coordonnées de l’entreprise** (Réglages > Gestion des réservations) : raison sociale, adresse, numéros fiscal et d’immatriculation au registre du commerce, contacts ; les documents de réservation désignent l’entreprise avec ces informations.
- **Avis de prépaiement (kapora) :** texte ou case à cocher facultatif avant la confirmation de la commande ; chaque affichage est enregistré avec la réservation.
- **Scellement du contrat :** le texte du contrat accepté par le client est scellé par une empreinte ; une copie est envoyée par e-mail ou remise sous forme imprimée ; les modifications ultérieures sont ajoutées sous forme d’avenant.
- **Procès-verbaux de remise et de restitution :** émis depuis l’écran de réservation, par e-mail ou imprimés ; les corrections ouvrent une nouvelle version.
- **Verrouillage de conservation :** avec une durée de conservation supérieure à 0 an, les réservations documentées ou payées sont conservées intégralement jusqu’à la fin de la durée que vous avez définie. Un administrateur peut lever le verrouillage en indiquant un motif, qui est enregistré.
- **Véhicules des vendeurs Pro :** les documents désignent le site comme « Aracı platform » (plateforme intermédiaire) et indiquent le vendeur comme « Araç sahibi » (propriétaire du véhicule) (déclaration du vendeur lui-même, non vérifiée).
- **Profil pays Türkiye (extension gratuite distincte, MHM Türkiye Rental Pack) :** ajoute un onglet Türkiye avec les informations de certificat et de registre pour les documents, compare six réglages avec des valeurs suggérées et n’applique que ceux que vous cochez, et liste les informations manquantes sur les procès-verbaux de remise et de restitution sans les bloquer. Nécessite MHM Rentiva 6.6.0 ou une version ultérieure. Téléchargez-le depuis sa [page des versions GitHub](https://github.com/MaxHandMade/mhm-turkiye-rental-pack/releases/latest).
- Non inclus : une option de signature manuscrite et les numéros de permis de conduire.

Comment utiliser ces documents sur l’écran de réservation : [Documents de location](../03-features-usage/rental-documents.md).

Le guide complet est disponible en turc : [Türkçe rehber](https://maxhandmade.github.io/mhm-rentiva-docs/tr/docs/core-configuration/tr-rental-regulation-2027).

---
slug: rentiva-pro-v6.4.0-release
title: "MHM Rentiva Pro 6.4.0 — Les transferts prélèvent l’acompte que vous avez défini, le panier de transfert est tarifé sur le serveur et les aperçus dans les éditeurs sont sécurisés"
authors: [maxhandmade]
tags: [release, rentiva, pro, transfer, payments, elementor, security]
date: 2026-10-24T06:30
---

La version 6.4.0 fait en sorte que les transferts facturent ce que prévoient vos réglages. Le panier de transfert calcule désormais le prix de chaque transfert sur le serveur et prélève l’acompte défini dans Réglages > Transfert ; auparavant, il reprenait le prix envoyé par le navigateur et facturait toujours le montant intégral. Les widgets Pro affichent des aperçus sécurisés dans les éditeurs, et les e-mails Pro bénéficient de noms traduits et de la langue du site. Aucune opération sur la base de données n’est exécutée lors de la mise à jour. **Mettez d’abord à jour MHM Rentiva (Lite) vers la version 6.3.0, puis Pro.** Aux côtés de MHM Rentiva 6.2.1 ou d’une version antérieure, Pro 6.4.0 désactive ses fonctionnalités jusqu’à la mise à jour de MHM Rentiva : effectuez donc les deux mises à jour l’une après l’autre.

<!--truncate-->

:::caution Vérifiez vos acomptes de transfert
Les transferts prélèvent désormais l’acompte défini dans **Réglages > Transfert** au lieu du montant intégral. **Le taux d’acompte propre à un véhicule l’emporte :** un véhicule qui enregistre son propre taux (l’ancienne valeur par défaut inscrivait 10) prélève également cet acompte sur les transferts, même lorsque le réglage de transfert est « Paiement intégral obligatoire ». Videz le champ d’acompte du véhicule pour qu’il suive le réglage de transfert. **La commission du vendeur est calculée sur le montant encaissé en ligne** : sur un tel transfert, elle est donc calculée sur l’acompte ; un solde restant encaissé hors ligne ne crée aucun enregistrement de commission.
:::

## Les transferts facturent ce que prévoient vos réglages

- **Le réglage d’acompte de transfert s’applique.** Quel que soit le choix effectué dans Réglages > Transfert (« Type de paiement » / « Taux d’acompte (%) »), les transferts étaient facturés en totalité. Le panier prélève désormais l’acompte que vous avez défini.
- **Le taux d’acompte propre à un véhicule prime sur le réglage de transfert**, comme pour les locations — voir l’encadré ci-dessus.
- **Les véhicules des vendeurs** ne reçoivent plus un acompte fixe de 20 % ; ils suivent le réglage global du site.
- Dans Réglages > Transfert, le champ du taux d’acompte commence à 1 (choisissez « Paiement intégral obligatoire » pour ne pas appliquer d’acompte), et l’écran explique que le taux propre à un véhicule l’emporte.
- Les types d’emplacements personnalisés enregistrés dans l’onglet Transfert sont désormais pris en compte ; une ancienne valeur enregistrée ne les masque plus.

## Un panier de transfert tarifé sur le serveur

- **Chaque transfert est tarifé sur le serveur.** Un prix envoyé par le navigateur est ignoré.
- **Un véhicule que la recherche de transfert ne propose pas pour cet itinéraire ne peut pas être ajouté** — non proposé pour le transfert, occupé, itinéraire non attribué ou capacité insuffisante.
- **Le formulaire de véhicule du vendeur n’accepte plus une valeur d’acompte qu’il n’affiche pas.** Un vendeur pouvait en envoyer une manuellement et réduire à la fois l’acompte et la base de calcul de la commission.
- **Les lignes du panier et de la commande indiquent « Transfert VIP : A ➝ B »** dans le panier en bloc, le mini-panier et la commande enregistrée, au lieu du nom générique de réservation. Chaque service supplémentaire est listé une seule fois avec son prix, la ligne supplémentaire « Total des services supplémentaires » a disparu, la ligne de date de restitution est masquée dans toutes les langues du site, et la ligne « Durée » des commandes devient « Durée estimée », comme dans le panier.

## Elementor et les éditeurs

- **Les widgets Elementor Transfer Results (11 réglages) et Mes messages (1 réglage)** disposent d’une section « Réglages supplémentaires » proposant les mêmes réglages que leurs blocs. Les valeurs par défaut correspondent à l’affichage actuel : les pages enregistrées restent donc identiques.
- **Aperçus sécurisés.** Dans Elementor et l’éditeur de blocs, Transfer Results, Vendor Profile, Mes messages, Transfer Search, Itinéraires populaires et Vendor Directory s’affichent dans le même cadre d’aperçu que les widgets de MHM Rentiva. Tant que vous n’avez pas choisi d’emplacements de recherche ou de vendeur, ils affichent des transferts d’exemple, un vendeur d’exemple et des fils de messages d’exemple, accompagnés d’une note ; des emplacements choisis lancent une véritable recherche et un vendeur choisi affiche son profil. Vos propres messages n’apparaissent jamais et les formulaires sont inactifs. Vendor Profile indique lorsqu’aucun vendeur n’est trouvé au lieu d’afficher un cadre vide.
- **Les blocs Pro sont traduits** et figurent dans la catégorie « MHM Rentiva » aux côtés des blocs MHM Rentiva. Le préfixe « MHM » a été retiré des noms des widgets et blocs Pro, et deux titres de blocs ont changé : « Messages » devient « Mes messages » et « Itinéraires de transfert populaires » devient « Itinéraires populaires ».

## E-mails

- **L’aperçu des e-mails liste les 31 modèles Pro sous leur nom traduit** (ils affichaient « Vendor approved », « Payout approved », etc. en anglais), chacun étant rempli de données d’exemple de vendeur, de versement, de commission, de rapport et de message au lieu de champs vides.
- **Les e-mails Pro utilisent la langue du site**, tout comme ceux de MHM Rentiva, même lorsqu’un administrateur dont le profil utilise une autre langue est en train de travailler.

## Corrections

- L’export des données personnelles inclut de nouveau les véhicules favoris du client.
- Les messages d’erreur de l’écran Mes messages affichent leur texte ; quatre d’entre eux étaient vides.
- Transfer Results ne renvoie plus un résultat en cache obsolète lorsque les réglages changent deux fois dans la même seconde, et son réglage `columns` a un minimum de 1 : une valeur de 0 ou non numérique ne produit donc plus une grille vide.
- L’unité de durée du transfert (« min ») est traduite.
- **Turc :** « Deposit Rate (%) » s’affiche désormais « Kapora oranı », « Full Payment Required » s’affiche « Tam ödeme gerekli », les chaînes des e-mails utilisent « etkin », et la formulation de la prise en charge / restitution évolue vers « Teslim alma / Dönüş ».

:::caution Limitation connue (inchangée depuis la 6.3.0)
Un vendeur dont l’IBAN n’a pas pu être lu après la mise à jour 6.3.0 ne peut pas demander de versement tant que l’IBAN n’a pas été saisi de nouveau, et la version 6.4.0 ne propose toujours aucun formulaire pour le saisir. La notification d’administration liste chacun de ces vendeurs.
:::

## Pour les développeurs

Nécessite MHM Rentiva 6.3.0 (au lieu de 6.2.0). Supprimés : une ancienne page de réglages de transfert qu’aucun menu ni lien n’atteignait, son gestionnaire d’enregistrement et l’action `admin_post_mhmrentiva_save_transfer_settings`. Le panier de transfert lit uniquement les clés `mhmrentiva_transfer_deposit_*` de l’onglet Transfert, et non plus `rentiva_transfer_deposit_*`. Pro se branche sur `mhmrentiva_cart_item_name`, `mhmrentiva_email_template_labels`, `mhmrentiva_email_preview_context` et `mhmrentiva_parity_labels` de MHM Rentiva. Les filtres `_html` de Vendor Directory, Vendor Profile et Itinéraires populaires reçoivent désormais aussi les sorties vides précoces, avec des attributs normalisés.

---

**Où l’obtenir.** Pro 6.4.0 est publié sur GitHub sous `v6.4.0` et distribué via le téléchargement MHM Rentiva Pro sur wpalemi.com. Mettez d’abord [MHM Rentiva à jour vers la version 6.3.0](/blog/rentiva-v6.3.0-release). Le journal des modifications complet est fourni avec l’extension dans les deux langues.

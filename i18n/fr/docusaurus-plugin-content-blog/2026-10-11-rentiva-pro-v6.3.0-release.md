---
slug: rentiva-pro-v6.3.0-release
title: "MHM Rentiva Pro 6.3.0 — IBAN et documents des vendeurs chiffrés au repos, messages reconstruits en conversations et tous les réglages des vendeurs au même endroit"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, security, messages, admin]
date: 2026-10-11T06:30
---

La version 6.3.0 protège ce que les vendeurs vous transmettent : les IBAN, les pièces d’identité et les documents des véhicules sont chiffrés et tenus à l’écart de la médiathèque. Les messages sont reconstruits sous forme de conversations, et la Gestion des vendeurs se dote d’une page de détail par vendeur et d’un emplacement unique pour tous les réglages des vendeurs. **Mettez d’abord à jour MHM Rentiva (Lite) vers la version 6.2.0, puis Pro.** MHM Rentiva Pro 6.1.0 ou antérieure s’arrête sur une erreur dans l’espace vendeur lorsqu’elle fonctionne avec MHM Rentiva 6.2.0 ; effectuez donc les deux mises à jour l’une après l’autre.

<!--truncate-->

## Les IBAN et documents des vendeurs sont chiffrés au repos

- **Les IBAN et les pièces d’identité** (carte d’identité, permis de conduire, justificatif de domicile) sont chiffrés et stockés en dehors de la médiathèque. Les documents ne sont acceptés qu’aux formats JPG, PNG ou PDF, et leur type et leur taille sont vérifiés. Les administrateurs affichent un IBAN avec Afficher / Copier / Masquer et ouvrent les documents par des routes qui enregistrent qui les a consultés ; les relevés de versement affichent un IBAN masqué.
- **Les documents d’immatriculation et d’assurance des véhicules** quittent eux aussi la médiathèque publique. L’écran de modification du véhicule comporte une boîte Documents du véhicule avec un lecteur dont les consultations sont enregistrées, et l’administrateur reçoit un e-mail lorsqu’un vendeur renouvelle un document.
- **Lors de la mise à jour, les IBAN et documents existants sont convertis, et les anciennes pièces jointes des documents sont supprimées de la médiathèque une fois copiées** dans le stockage chiffré. Les entrées de galerie ou de couverture qui pointaient vers un tel fichier sont retirées.

**Recommandé :** sans configuration supplémentaire, les clés de chiffrement proviennent des clés WordPress de `wp-config.php` ; modifier ces clés rend donc illisibles les IBAN et documents stockés. Définissez `MHM_RENTIVA_SENSITIVE_KEY` dans `wp-config.php` pour attribuer à ces données une clé propre — une notification d’administration le recommande, explique où la placer et affiche une ligne `define()` prête à l’emploi avec une nouvelle clé.

:::caution Limitation connue
Un vendeur dont l’IBAN n’a pas pu être lu après la mise à jour — par exemple parce que les clés WordPress de `wp-config.php` ont été modifiées après l’approbation du vendeur — **ne peut pas demander de versement tant que l’IBAN n’a pas été saisi à nouveau, et la version 6.3.0 ne propose aucun formulaire pour le saisir.** La notification d’administration nomme chacun de ces vendeurs et fournit un lien vers lui.
:::

## Les messages, reconstruits en conversations

Une conversation se compose d’un premier message et de ses réponses. Une nouvelle boîte de réception d’administration et une nouvelle vue de fil sont disponibles — priorité, dernière activité, client, statut et réservation associée — avec des cartes latérales repliables qui mémorisent leur état. Les clients ne voient que leurs propres conversations, en texte brut. Les règles d’envoi des e-mails sont claires : un e-mail de statut uniquement pour une modification individuelle faite par un administrateur, exactement un e-mail par réponse d’un administrateur, aucun pour les actions groupées ni pour la mise à jour, et une réponse automatique uniquement pour une nouvelle conversation. Les messages disposent de leurs propres droits. Les messages existants sont convertis une seule fois, lors de la mise à jour, sans envoi d’e-mail. Les notifications par e-mail des messages peuvent désormais réellement être désactivées.

## Gestion des vendeurs

- **Une page de détail du vendeur :** chiffres, coordonnées (ville modifiable), paiement et fiscalité avec l’affichage audité de l’IBAN, la candidature approuvée et ses documents, la fiabilité et le badge, la commission effective et son origine, les réservations et avis sur les véhicules du vendeur, ainsi que la suspension / réactivation.
- **La Gestion des vendeurs s’ouvre sur les Vendeurs actifs**, avec pour chaque vendeur l’e-mail, la ville, le nombre de véhicules, la commission effective et la note, une bande de compteurs et une carte « Chiffre d’affaires par ville ». Les actions d’approbation, de refus, d’IBAN et de suspension sont confirmées dans la page plutôt que dans une fenêtre surgissante du navigateur. Une candidature est refusée si ses trois documents ne sont pas joints.
- **Tous les réglages des vendeurs sont déplacés dans Réglages de l’extension > Place de marché des vendeurs**, et la Gestion des vendeurs perd son onglet Réglages. Un nouvel interrupteur « Accepter les nouvelles candidatures de vendeurs » est activé par défaut. Les réglages des frais d’annonce sont désormais réellement enregistrés. Les huit options vendeurs isolées y sont déplacées lors de la mise à jour.
- Sur l’écran **Clients** de MHM Rentiva, les vendeurs portent un badge « Vendeur » ou « Vendeur suspendu », et l’écran **Réservations** gagne un filtre et une colonne Vendeur.

## Corrections

- **Une nouvelle installation sans taux de commission enregistré ne bloque plus les paiements, finalisations et remboursements WooCommerce.** La commission est mise en attente avec une note de commande et inscrite au taux enregistré ultérieurement ; une notification d’administration indique combien sont en attente.
- Une candidature de vendeur en attente ne vide plus le tableau de bord de tous les autres clients connectés.
- Les e-mails des vendeurs (13 modèles et le relevé de versement) renvoient vers la section correspondante de l’espace vendeur au lieu de renvoyer les vendeurs vers Mon compte.
- Les rapports sur les clients, les véhicules et le chiffre d’affaires ne comptent que les réservations terminées et confirmées, et des modifications simultanées du taux global ne s’écrasent plus mutuellement.
- Les six widgets Elementor de Pro appliquent tous les réglages qui y sont enregistrés, et les réglages enregistrés mais ignorés s’appliquent désormais — par exemple la mise en page « Vertical » de la Recherche de transfert et le filtre de type d’origine des Itinéraires populaires, qui liste maintenant vos types de lieux enregistrés. Les réglages qui n’avaient jamais aucun effet ont été retirés du bloc Messages, des Résultats de transfert, de la Recherche de transfert et des Itinéraires populaires.

## Pour les développeurs

Supprimés : l’action `mhmrentiva_message_read`, le filtre `mhmrentiva_account_vendor_panel`, les anciens gestionnaires de formulaire de message et des méthodes telles que `Message::mark_as_read()`, `VendorApplicationManager::encrypt_iban()` / `decrypt_iban()`, ainsi que les routes REST `GET/POST /vendors/settings`. `mhmrentiva_message_status_changed` transmet désormais l’identifiant du premier message de la conversation et `array( 'actor' => … )`. **Le format des IBAN stockés change :** le code qui lit directement la méta IBAN cesse de fonctionner. Cinq étapes de base de données s’exécutent une seule fois lors de la mise à jour.

---

**Où l’obtenir.** Pro 6.3.0 est publiée sur GitHub sous `v6.3.0` et distribuée via le téléchargement MHM Rentiva Pro sur wpalemi.com. Mettez d’abord [MHM Rentiva à jour vers la version 6.2.0](/blog/rentiva-v6.2.0-release). Le journal des modifications complet est fourni avec l’extension dans les deux langues.

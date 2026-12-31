---
slug: rentiva-pro-v6.7.0-release
title: "MHM Rentiva Pro 6.7.0 — Un espace vendeur reconstruit avec messagerie, de nouveaux écrans Rapports, Export et Lieux, et des fichiers tableur qui ne peuvent pas exécuter de formules"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, messages, reports, export, transfer, security]
date: 2026-12-01T12:30
---

La version 6.7.0 reconstruit les espaces de travail des vendeurs et des administrateurs. L’espace vendeur dispose d’une nouvelle structure avec une vue d’ensemble, les annonces, les réservations, les gains, le score de confiance, le profil et les messages ; les clients et les vendeurs s’écrivent depuis Mon compte et l’espace vendeur, et les administrateurs peuvent avertir, suspendre ou bannir un vendeur. Rapports, Export, Lieux et Demandes de versement sont de nouveaux écrans d’administration, et l’écran de licence a été repensé. Chaque fichier CSV et XLS écrit par Pro neutralise désormais les formules de tableur, et l’écran Export nécessite la permission « manage options ». Sur le véhicule d’un vendeur, le solde restant est payé en ligne avant la fin de l’annulation gratuite, et la commission du vendeur est enregistrée pour chaque commande payée. **Mettez d’abord à jour MHM Rentiva (Lite) vers la version 6.5.0, puis Pro :** avec une version Lite plus ancienne, Pro 6.7.0 se désactive en affichant un avis. Pro n’exécute aucune étape de base de données lors de cette mise à jour. Les sites sous licence voient une ligne « 6.7.0 est disponible » sous MHM Rentiva Pro dans l’écran Extensions ; téléchargez le ZIP depuis votre compte wpalemi.com et téléversez-le.

<!--truncate-->

:::caution Les questions des clients sur le véhicule d’un vendeur sont désormais adressées à ce vendeur
Après la mise à jour, la question d’un client sur le véhicule d’un vendeur parvient au vendeur. Pour continuer à les recevoir vous-même, réglez Réglages > Messages > Questions des clients sur le site. Sans la place de marché des vendeurs, tout est toujours adressé au site.
:::

:::caution Les chiffres des rapports pour une même période peuvent différer de ceux de la 6.6.0
Plusieurs calculs de rapports étaient erronés et ont été corrigés (voir Rapports ci-dessous) ; une même période peut donc afficher des chiffres différents d’auparavant.
:::

:::caution L’écran Export nécessite la permission « manage options »
Un rôle qui ne dispose que de la permission « export » est désormais refusé (403) sur l’écran Export, ses téléchargements et ses routes REST.
:::

## Sécurité

- **Chaque fichier CSV et XLS écrit par Pro** (exports, fichiers de rapports, CSV des versements) neutralise les formules de tableur, y compris après un séparateur ou un saut de ligne dans les langues utilisant le séparateur ; comme le turc et l’allemand.
- **L’écran Export, ses téléchargements et ses routes REST nécessitent la permission « manage options »** (voir l’encadré ci-dessus).
- **Le type de la photo de profil d’un vendeur est lu dans le fichier,** et non d’après ce qu’indique le navigateur, et la ville, le lieu et l’itinéraire d’une annonce sont également limités à la ville du vendeur côté serveur.

## Messages entre clients et vendeurs

- **Les clients (Mon compte) et les vendeurs (espace vendeur) disposent d’une messagerie :** la liste et la conversation côte à côte, un nouveau message, une question à un vendeur, un signalement au site et un e-mail lors d’un nouveau message. Sous le bloc de réservation d’une page véhicule, une ligne indique qui répond, et « Poser une question sur ce véhicule » ouvre le formulaire de question.
- **Limites :** un client peut ouvrir 5 nouvelles conversations et envoyer 30 messages par heure, de 2 000 caractères maximum chacun. Une deuxième question sur le même véhicule ou la même réservation rejoint la conversation ouverte. Avant une réservation, les numéros de téléphone, adresses e-mail et liens figurant dans les messages sont masqués.
- **L’écran d’administration Messages comporte six boîtes :** Tous, Véhicules propres, Questions générales, Conversations vendeurs, Signalés et Sans réponse depuis 24 heures. Un e-mail de rappel est envoyé pour les conversations restées sans réponse pendant 24 heures.
- **Les conversations ne sont plus incluses dans le fichier d’export de WordPress** (Outils > Exporter). Les conversations d’un client supprimé peuvent être retrouvées à partir d’une demande de confidentialité grâce à sa dernière adresse e-mail.

## Un espace vendeur reconstruit

- **Une nouvelle structure :** le titre de la page est le nom de la section, le nom et la note du vendeur figurent au-dessus, le menu est une rangée d’onglets au-dessus du contenu (comme dans Mon compte), « + Nouvelle annonce » ouvre le formulaire dans le panneau, et « Déconnexion » se trouve à côté.
- **La vue d’ensemble, les annonces et les réservations sont redessinées :** cartes de solde, liste de tâches, heures de prise en charge et de restitution, page de détails de la réservation et « signaler un problème ». De nouveaux écrans affichent le score de confiance, Mon profil (photo, adresse publique, téléphone, ville, à propos) et des archives des réservations (Toutes, À venir, Passées, Annulées).
- **Un nouvel IBAN de versement, en toute sécurité :** un vendeur demande un autre IBAN depuis Mon profil ; un code à 6 chiffres est envoyé par e-mail, le propriétaire du site donne son approbation, et les versements continuent d’être effectués sur l’IBAN enregistré jusque-là.
- **Les pages de l’annuaire des vendeurs, du profil et de candidature sont redessinées** et s’affichent entre l’en-tête et le pied de page du thème sur les thèmes à blocs. Le profil d’un vendeur liste tous les véhicules actifs (les véhicules que personne n’avait notés étaient omis), et l’onglet Devenir vendeur dans Mon compte est aussi large que les autres onglets.
- **Corrections dans le panneau :** la fenêtre de signalement et de recours ne s’ouvrait jamais ; après un retrait refusé, un recours pouvait rester ouvert et enregistrer malgré tout une pénalité ; une même pénalité pouvait être remboursée deux fois ; un signalement accepté rendait l’annonce définitivement excusée ; un vendeur pouvait signaler l’annonce, la réservation ou la pénalité d’un autre vendeur, ou reprendre l’ancienne adresse de profil d’un autre vendeur. Le tableau des réservations ne coupe plus ses boutons, la page de détails de la réservation dispose de ses styles et du format de montant de la boutique, les mouvements du registre affichent des noms lisibles, aucun formulaire de versement n’est affiché pour une demande qui serait refusée, les messages du formulaire de nouvelle annonce sont traduisibles, une deuxième photo ne supprime plus la première, et une cylindrée vide ne s’affiche plus sous la forme « 0 ».

## Versements et comptes vendeurs

- **L’écran Demandes de versement.** Les demandes sont approuvées une par une avec le numéro de virement de la banque, qui est imprimé sur le reçu, ou refusées avec un motif ; la gestion des vendeurs dispose de « Réinitialiser l’IBAN ». Le vendeur voit le lien du reçu et le motif du refus, et un vendeur ne peut avoir qu’une seule demande de versement ouverte à la fois.
- **Avertissez un vendeur** depuis une conversation ou la page du vendeur : le vendeur est averti par e-mail et voit l’avertissement dans le panneau, et les avertissements comptent pendant douze mois pour une suggestion de suspension. La suspension ne fonctionne que sur un vendeur actif et sa levée uniquement sur un vendeur suspendu ; sinon, la requête est refusée (409).
- **Résiliez et bannissez un compte vendeur :** les annonces sont retirées, les conversations ouvertes sont fermées, le solde restant est regroupé dans une seule demande de versement et le vendeur est averti par e-mail. Un onglet Bannis liste ces comptes, un vendeur banni ne peut plus postuler, et Outils > Exporter les données personnelles inclut les avertissements et l’enregistrement du bannissement.
- **Corrections :** le réglage « geler tous les versements des vendeurs » bloque désormais les versements, une demande de versement peut être refusée, une demande en attente affiche la bonne date, et un modèle d’e-mail qui n’était jamais envoyé est envoyé.

## Argent sur les réservations des vendeurs

- **Sur le véhicule d’un vendeur, le solde restant est toujours payé en ligne avant la fin de l’annulation gratuite ;** le réglage Paiement du solde de Lite s’applique aux véhicules propres du site. Un transfert de vendeur réservé trop tard pour un acompte est payé intégralement. La page de réservation de l’espace vendeur indique où en est le solde restant (dû avant une date, virement bancaire en attente, en attente, impayé, payé) au lieu de « À régler à la prise en charge ».
- **La commission du vendeur est enregistrée pour chaque commande payée** d’une réservation (acompte, solde restant, modification de prix) lorsque la commande est En cours, au lieu de seulement lorsqu’elle est Terminée ; le paiement à la livraison est toujours enregistré à Terminée.
- **Pour une commande payée qui quitte son état payé sans remboursement intégral,** la commission est retenue hors du solde du vendeur, des montants en attente et des versements, et un avis d’administration propose de la libérer ou de rembourser la commande dans WooCommerce.
- **Une réservation avec un paiement effectué ou en cours ne peut pas être basculée** entre les véhicules du site et les véhicules des vendeurs ; du même côté, elle conserve ses conditions.
- **Les vendeurs reçoivent un e-mail** lorsqu’une réservation est effectuée sur leur véhicule ou que son état change, y compris lorsque le changement s’exécute pendant la visite de page du vendeur lui-même sur les sites utilisant `ALTERNATE_WP_CRON`. L’e-mail ne contient que le nom du client, le numéro de réservation visible et la devise de la boutique, n’indique plus « Statut du paiement : Inconnu », et un corps enregistré dans l’éditeur de modèles ne fige plus le montant, l’état du paiement ou « Location de voiture » en texte fixe.

## Rapports

- **L’écran Rapports est reconstruit :** un seul contrôle de période pour tous les onglets, une comparaison avec la période précédente, et des graphiques avec un résumé pour lecteur d’écran et une forme de tableau.
- **Calculs corrigés :** le chiffre d’affaires quotidien moyen n’était divisé que par les jours ayant généré des revenus ; le taux d’occupation moyen ignorait les véhicules jamais loués ; le dernier jour de la période n’était pas compté comme loué ; le total du chiffre d’affaires par véhicule s’arrêtait à 20 véhicules ; « nouveau client » comptait les clients réguliers ; un moyen de paiement non enregistré affichait « Unknown » non traduit.

## Export

- **L’écran Export est reconstruit** avec les onglets Réservations, Véhicules et Journaux de l’application, des filtres, un aperçu, une boîte de fichiers et un historique. Les dates des CSV sont à l’heure du site au lieu de GMT ; les fichiers de réservations incluent désormais le véhicule, les heures de prise en charge et de restitution et les lieux du transfert ; les en-têtes CSV suivent la langue du site. L’historique conserve les 50 derniers exports au lieu d’une semaine. Un administrateur sous licence dispose d’un raccourci Export sur la liste des réservations.
- **Corrections :** les fichiers JSON de véhicules ne contiennent plus de champs des journaux de l’application, les exports JSON ne sont plus coupés à 50 lignes, le nombre affiché dans l’aperçu correspond au fichier, et un export sans enregistrement ne télécharge rien et l’indique.
- **Obsolète :** dans les exports JSON, les anciennes clés de date et de contact restent à côté des nouvelles clés `created` et `customer_*`, et seront supprimées dans la version 7.0. Le chiffre vide « répartition régionale » du rapport sera également supprimé dans la version 7.0.

## Lieux, itinéraires et transferts VIP

- **Lieux et Itinéraires de transfert forment un seul écran à deux onglets ;** l’ancienne entrée de menu Itinéraires de transfert a disparu et son adresse ouvre l’onglet Itinéraires. Un itinéraire peut ajouter son trajet retour, affiche un aperçu du prix au km et liste ses véhicules.
- **Corrections :** un lieu ou un itinéraire encore utilisé par des annonces, des véhicules, des vendeurs ou des réservations passées pouvait être supprimé, et ceux-ci perdaient leur nom de lieu ; désormais, Supprimer est désactivé et le serveur refuse l’opération. Un deuxième itinéraire entre les deux mêmes lieux, ainsi qu’un itinéraire qui commence là où il se termine, sont refusés. Un itinéraire enregistré avec un prix vide ne s’affiche plus comme gratuit.
- **La barre de recherche des transferts VIP, les résultats, la fenêtre des services supplémentaires et les itinéraires populaires sont redessinés,** avec un réglage pour le siège enfant et une ligne vendeur. Un service supplémentaire de transfert peut être pris plusieurs fois, dans la limite de son propre maximum.
- **Les transferts aéroport comportent un numéro de vol et une période d’attente gratuite.** Un retard de vol signalé décale la prise en charge au sein de la réservation, prévient l’administrateur et le vendeur, avertit des chevauchements et s’affiche dans un bloc du tableau de bord. Lorsqu’un retard empiète sur la réservation suivante du même véhicule, un administrateur ou le vendeur peut attribuer à cette réservation un autre véhicule de catégorie égale ou supérieure, et le client accepte ou refuse via un lien envoyé par e-mail.

## Écran de licence, traductions et apparence de l’administration

- **L’écran de licence est repensé,** avec la clé affichée masquée, dix états clairs (aucune, active, expirant bientôt, période de grâce, expirée, etc.) et une mise en page adaptée aux téléphones. Il n’affiche plus une clé expirée comme « Édition Lite active », et après la période de grâce, il indique que le site est resté hors ligne trop longtemps au lieu de « 0 jour(s) restant(s) ».
- **Les traductions allemande, espagnole, française, italienne et portugaise du Brésil sont fournies avec Pro,** en plus du turc.
- **Les écrans d’administration de Pro partagent l’apparence de l’administration de MHM Rentiva :** cartes de 4 px, badges d’état arrondis, un espacement de bloc unique et des avis sous le titre de la page. Sur un téléphone, les tableaux larges défilent à l’intérieur de leur cadre et les montants des Rapports ne débordent plus. Sur les thèmes avec une colonne de contenu étroite, l’écran Messages de l’espace vendeur affiche la liste ou la conversation au lieu de comprimer la conversation à un mot par ligne.
- **Également :** le conseil de doter les IBAN et les pièces d’identité de leur propre clé de chiffrement peut être masqué (« Compris, ne plus afficher ») et reste disponible dans Outils > Santé du site. Le texte saisi par une personne (marque de l’annonce, notes, messages, signalements, motifs de refus, reçus, texte À propos) conserve « %10 » et les barres obliques inverses ; le texte enregistré auparavant n’est pas restauré. Après une importation WordPress, l’administration n’affiche plus d’avis renvoyant vers une page « Transfer Import » qui n’a jamais existé, et l’écran de licence en allemand n’affiche plus « noch » deux fois.

## Pour les développeurs et les propriétaires de sites

- **Supprimé :** les routes REST `/customer/messages*` et `/customer/bookings`. Les lieux et itinéraires de l’administration utilisent de nouvelles routes REST `admin/places` ; les anciens gestionnaires de formulaires sont conservés pour cette version.
- **Nouveau filtre** `mhmrentiva_pro_unpaid_processing_methods` : il liste les moyens de paiement dont la commission attend l’état Terminée (le paiement à la livraison par défaut). Les lignes du registre peuvent porter le nouvel état `held`, qui n’est pris en compte par aucun solde ni aucun versement.
- **Lors de la mise à jour :** l’historique des exports passe de son cache d’une semaine à une option enregistrée lors de la première lecture, les caches des rapports sont reconstruits lors du premier affichage, et une tâche de rappel horaire pour les conversations sans réponse est planifiée au chargement de page suivant.

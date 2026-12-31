---
slug: rentiva-pro-v6.5.0-release
title: "MHM Rentiva Pro 6.5.0 — Commission créditée au bon vendeur, demandes de confidentialité par e-mail, un contrat vendeur fonctionnel et des rapports dans le fuseau horaire du site"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, security]
date: 2026-11-18T22:30
---

La version 6.5.0 corrige la gestion de l’argent des vendeurs, des annulations et des données personnelles. La commission est désormais attribuée au vendeur propriétaire du véhicule réservé ; auparavant, elle pouvait être attribuée au client ayant effectué la réservation. Un remboursement n’annule plus qu’une commission effectivement créditée. Les messages, les données des vendeurs et les enregistrements de consentement apparaissent désormais dans les outils de confidentialité de WordPress, et les boutons « Demander l’exportation des données » et « Demander l’effacement des données » de Mon compte lancent une demande de confidentialité confirmée par e-mail. L’activation de « Exiger le contrat vendeur » affiche désormais toujours un contrat, avec un modèle de départ lorsque le texte est vide. Les rapports et les statistiques des vendeurs suivent le fuseau horaire du site. **Pro 6.5.0 nécessite WordPress 7.0 ou une version ultérieure et MHM Rentiva (Lite) 6.4.0 ou une version ultérieure : mettez d’abord Lite à jour, puis Pro.**

<!--truncate-->

:::caution Les lignes de commission enregistrées avant cette mise à jour ne sont pas corrigées
La commission est désormais attribuée au propriétaire du véhicule réservé, et les véhicules propres au site n’enregistrent aucune ligne de commission. Les lignes enregistrées avant cette mise à jour ne sont pas corrigées.
:::

:::caution Les boutons de confidentialité de Mon compte n’agissent plus immédiatement
« Demander l’exportation des données » et « Demander l’effacement des données » ouvrent désormais une demande de confidentialité WordPress que le client confirme par e-mail. Rien n’est téléchargé ni supprimé depuis le bouton.
:::

## La commission est attribuée au bon vendeur

- **La commission est créditée au vendeur propriétaire du véhicule.** Elle était créditée au client ayant effectué la réservation (ou à personne), et un remboursement sur un véhicule propre au site débitait le client. Désormais, un remboursement débite le vendeur dont il annule le crédit, et les gains ainsi que le compteur « réservations, 30 derniers jours » de l’espace vendeur prennent en compte les bonnes réservations.
- **Un remboursement ne crée une ligne que face à un crédit existant.** Un remboursement arrivé avant le paiement de la commande (par exemple un virement bancaire remboursé alors qu’il était encore en cours de traitement) laissait au vendeur un débit pour un montant qui n’avait jamais été crédité. Un remboursement en attente est désormais enregistré lorsque le paiement est finalisé, au taux de commission de ce crédit.
- **Les blocages liés aux annulations ne s’appliquent qu’aux véhicules des vendeurs.** Un administrateur qui annulait une réservation sur son propre véhicule depuis l’écran de modification de la réservation bloquait les dates de ce véhicule pendant 30 jours. Le blocage ne s’applique désormais qu’aux véhicules proposés par un vendeur.
- **Le score de fiabilité compte les bonnes annulations.** Il comptait toute annulation portant l’ID utilisateur du vendeur, y compris celle effectuée par un administrateur devenu vendeur par la suite ou par un vendeur annulant sa propre location depuis Mon compte, et il comptait selon la date de création de la réservation, si bien qu’une réservation effectuée il y a sept mois et annulée hier n’était pas prise en compte. Il ne compte désormais que les annulations effectuées en tant que vendeur, selon la date de l’annulation, dans le fuseau horaire du site. Les dates ne sont plus bloquées lorsqu’un vendeur annule sa propre location depuis Mon compte.
- **Réglages masqués :** « Cancelled Booking Re-block Period (Days) » et « Points Deducted per Cancellation » sont masqués dans les réglages Vendor Marketplace, car aucun écran ne permet encore à un vendeur d’annuler la réservation d’un client. Les valeurs enregistrées sont conservées et continuent de s’appliquer.
- **Jours de pénalité :** les jours de pénalité liés aux annulations des vendeurs sont désormais considérés comme réservés dans la recherche de véhicules et sont levés automatiquement après 30 jours (le jour de l’annulation plus 29). « Apply to all » et « Remove from all » ne copient ni n’effacent plus les jours de pénalité. Les dates que vous avez bloquées manuellement sont conservées.

## Outils de confidentialité

- **Trois entrées Pro dans les outils de confidentialité de WordPress.** Outils > Exporter les données personnelles et Effacer les données personnelles incluent désormais les Messages (les fils de discussion du client), les Données vendeur (candidatures, profil, versements, signalements et score de fiabilité, y compris pour les candidats refusés) et les Enregistrements de consentement. Ils fonctionnent même lorsque la licence a expiré. Les comptes bancaires ne sont exportés que sous la forme de leurs quatre derniers chiffres. Les enregistrements des vendeurs sont conservés lors de l’effacement (conservation légale) et le résultat l’indique. Le texte suggéré pour la politique de confidentialité comporte une section Pro supplémentaire.
- **L’export vendeur est complet.** Il parcourt désormais toutes les candidatures, tous les versements et tous les signalements ; auparavant, il s’arrêtait à 20 candidatures et à 500 versements ou signalements tout en indiquant toujours qu’il était terminé, et les versements refusés étaient omis.
- **Les demandes depuis Mon compte sont confirmées par e-mail** (voir l’encadré ci-dessus). L’e-mail de confirmation n’est pas renvoyé dans les 10 minutes pour le même compte et la même action, et l’ancien export, qui incluait aussi les jetons de session et l’IBAN chiffré, a été supprimé.
- **Une seule réponse de consentement.** La carte de consentement à la confidentialité de Mon compte et la vérification lors de la réservation lisaient des réponses différentes, si bien qu’un client ayant accepté la carte pouvait encore être considéré comme n’ayant pas donné son consentement. Les deux lisent désormais une seule et même réponse.
- **Turc :** la mention de consentement cite la KVKK (loi n° 6698) au lieu du RGPD.

## Un contrat vendeur toujours affiché

Lorsque « Exiger le contrat vendeur » était activé et que le texte était vide, les candidats ne voyaient aucun contrat et l’administrateur ne recevait aucun avertissement. Un texte vide affiche désormais un modèle intégré et traduisible couvrant les annonces, les réservations, la commission et les versements, les annulations, les dommages et l’assurance, les données personnelles, la suspension et la résiliation, ainsi que les modifications. Il s’agit d’un point de départ à relire, et non d’un conseil juridique. Le contrat affiche également une mise en forme légère (titres #, **gras**, listes -, séparateurs ---) au lieu des symboles bruts.

## Rapports dans le fuseau horaire du site

Les dates de réservation dans les rapports Clients et Réservations et dans l’export CSV, les jours réservés du rapport sur les véhicules, les périodes par défaut des rapports, l’expiration du blocage lié aux annulations et le regroupement par jour des statistiques des vendeurs suivent désormais le fuseau horaire du site ; ainsi, une réservation effectuée vers minuit ne tombe plus sur le mauvais jour.

## Corrections et améliorations

- **Les barres obliques inverses sont conservées.** Une barre oblique inverse saisie dans le formulaire de véhicule du vendeur (titre, description, marque, modèle, couleur, kilométrage, plaque, ville), dans les champs de candidature vendeur et la note de refus, dans la référence externe d’un versement (« BANK\6 » était enregistré sous la forme « BANK6 »), dans les lignes de services supplémentaires de transfert et dans l’historique du score du vendeur était perdue lors de l’enregistrement.
- **Le tableau des vendeurs :** modifier un filtre en page 2 envoyait la page 2 avec le nouveau filtre, puis la page 1, et une réponse lente pouvait écraser une réponse plus récente. La page et les filtres changent désormais ensemble en une seule requête, le tableau et la pagination restent visibles pendant le chargement, et « Chargement en cours… » ne s’affiche qu’avant la première réponse.
- **Écran de modification du véhicule.** Il affiche les blocs Pro dans l’ordre de la nouvelle présentation, après les blocs latéraux de Lite (sauf si vous avez organisé les blocs vous-même), chacun avec une étiquette « Pro ». Le bloc Cycle de vie affiche le statut sous forme de pastille colorée avec un avertissement lorsqu’il reste 10 jours ou moins, et ses couleurs sont lisibles sur fond blanc. Les blocs Documents et Transfert utilisent les mêmes styles, et « location uniquement » masque immédiatement les champs de transfert au lieu de les faire glisser.
- **La carte d’un véhicule réservé au transfert** n’a plus de bouton de comparaison ; la comparaison ne contient donc que des véhicules pouvant être loués.
- **Compatible avec Lite 6.4.0.** Pro fonctionne avec le formulaire de réservation, Mon compte, la comparaison, le calendrier, le contact et les avis repensés de Lite 6.4.0. La fenêtre des services supplémentaires de transfert affiche le symbole de la devise du site seul, et la page des réservations du vendeur charge ses propres styles. La modification des lieux ou l’exécution d’une importation de transferts actualise la liste des lieux en cache.
- **Rappel de licence.** Au cours des 14 derniers jours, il indique la date d’expiration, renvoie vers la page de la licence et propose « Me le rappeler dans 3 jours » ; il s’affiche sur les écrans MHM Rentiva, la page Extensions et le tableau de bord WordPress au lieu de chaque page d’administration.
- **Turc :** « Details » se traduit partout par « Ayrıntı », comme dans Lite, le titre du panneau de filtres de l’annuaire des vendeurs indique « Filtre » et le bouton d’application du registre des vendeurs « Filtrele ».

## Points à vérifier après la mise à jour

- **Ordre de mise à jour :** d’abord MHM Rentiva (Lite) 6.4.0, puis Pro 6.5.0. Les deux nécessitent WordPress 7.0 ou une version ultérieure (auparavant 6.7).
- **Commission :** les lignes enregistrées avant cette mise à jour ne sont pas corrigées ; examinez les gains passés des vendeurs en tenant compte de ce point.
- **Contrat vendeur :** si « Exiger le contrat vendeur » est activé, lisez le texte que voient désormais les candidats, en particulier si le vôtre était vide.
- **Demandes de confidentialité :** informez vos clients que les boutons de Mon compte envoient désormais un e-mail de confirmation.
- **Réglages Vendor Marketplace :** les deux réglages d’annulation sont masqués, mais leurs valeurs enregistrées continuent de s’appliquer.

---

**Où l’obtenir.** Pro 6.5.0 est disponible au même endroit qu’auparavant, pour les détenteurs de licence sur wpalemi.com. Mettez d’abord [MHM Rentiva à jour vers la version 6.4.0](/blog/rentiva-v6.4.0-release). Le journal des modifications complet est fourni avec l’extension dans les deux langues.

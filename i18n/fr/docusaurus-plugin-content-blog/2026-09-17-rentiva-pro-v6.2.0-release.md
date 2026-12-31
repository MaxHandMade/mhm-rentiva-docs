---
slug: rentiva-pro-v6.2.0-release
title: "MHM Rentiva Pro 6.2.0 — Un espace dédié aux vendeurs, une seule devise dans le registre et des remboursements qui annulent exactement la commission"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, money, security]
date: 2026-09-17T06:30
---

Les vendeurs disposent désormais de leur propre espace, et l’argent qui le sous-tend repose sur une base unique : une seule devise dans le registre, et des remboursements qui reprennent exactement la commission qui avait été créditée. **Mettez d’abord MHM Rentiva à jour vers la version 6.1.5, puis Pro.** Si Pro détecte une version plus ancienne de MHM Rentiva, il se désactive en affichant un avertissement et ne crée rien.

<!--truncate-->

## Un espace à partir duquel les vendeurs peuvent travailler

Pro crée automatiquement une page **Espace vendeur**, à l’adresse `satici-panel`, comportant cinq sections : Tableau de bord, Mes annonces, Réservations, Revenus et versements et Avis. L’ancien espace vendeur situé sous Mon compte redirige désormais vers cette page de manière permanente.

- Depuis **Mes annonces**, un vendeur met en pause, reprend, retire, renouvelle et republie une annonce. Seules les actions autorisées par l’état actuel de l’annonce sont affichées ; une annonce qui n’a jamais été approuvée n’en affiche aucune, et une annonce en attente du paiement de ses frais de publication affiche *Finaliser le paiement*. Une annonce refusée affiche la note de refus, et une annonce retirée conserve son historique de réservations.
- Depuis **Revenus et versements**, un vendeur demande un versement. Tant qu’une demande est en attente, l’espace affiche cette demande à la place du formulaire.
- Un administrateur peut ouvrir l’espace pour voir ce que voient les vendeurs. Un vendeur suspendu voit pourquoi son accès a été interrompu, et un candidat dont la candidature est toujours en attente en voit le statut au lieu d’être renvoyé vers le formulaire de candidature.

## Une seule devise dans le registre

Le registre des vendeurs enregistre désormais chaque montant dans **la devise de base de la boutique**, avec la précision décimale propre à la boutique — même lorsqu’un visiteur a payé dans une autre devise via Currency Switcher. La commission issue d’une telle commande est convertie avec **le taux de change enregistré sur cette commande**, c’est pourquoi cette version nécessite MHM Rentiva 6.1.5 : la version 6.1.5 empêche le nettoyage de la base de données de MHM Rentiva de supprimer précisément ce taux enregistré.

Les soldes et les totaux ne comptabilisent que les montants dans la devise de base. Un solde qu’un vendeur détient encore dans une autre devise est mentionné séparément sur la carte Solde disponible au lieu d’y être ajouté discrètement. Les colonnes monétaires du registre passent à quatre décimales grâce à une mise à jour ponctuelle de la base de données ; l’empreinte d’audit de chaque ligne existante du registre reste inchangée.

## Les remboursements reprennent exactement ce qui a été crédité

Un remboursement annule désormais la commission de manière **cumulative**, en étant rattaché à la commission à laquelle il se rapporte. Toute série de remboursements partiels — y compris un remboursement enregistré avant la commission elle-même — reprend exactement ce qui a été crédité, dans la devise de cette commission. Les remboursements d’une même commande sont traités un par un, de sorte que deux remboursements arrivant simultanément ne peuvent plus annuler chacun la totalité de la commission.

## « Total versé » affichait 0 après un versement réel

Les versements approuvés depuis l’écran Versements étaient enregistrés sous un type que les totaux ne reconnaissaient pas, et comme *réservés* plutôt que payés — un état dont rien ne les faisait jamais sortir. Le « Total versé » du vendeur affichait 0 et les revenus comptabilisaient le versement comme négatif. Les versements sont désormais enregistrés comme payés, et ceux approuvés de cette manière avant cette version sont corrigés au prochain chargement d’une page d’administration.

## À lire avant la mise à jour

- **Sécurité.** Lorsque les frais de publication étaient activés, une demande de renouvellement ou de republication plaçait l’annonce dans le panier du vendeur demandeur **avant de vérifier que l’annonce lui appartenait** — un vendeur actif pouvait renouveler ou republier l’annonce d’un autre vendeur. La propriété est désormais vérifiée en premier.
- Lorsque les frais de publication étaient activés, un renouvellement ou une republication payant prélevait également les frais **avant** de vérifier si l’annonce pouvait être renouvelée ou republiée : un renouvellement au-delà de son délai de grâce était payé et l’annonce restait expirée, et une republication contournait son délai d’attente. Les règles sont désormais vérifiées avant le paiement, puis à nouveau lorsque le paiement est finalisé.
- Sur un site où MHM Rentiva avait été activé avant Pro — le seul ordre que Pro autorise —, les tables propres à Pro (registre des vendeurs, audit des versements, registre des clés, politique de commission, rapports vendeurs et tables de transfert) n’étaient jamais créées, si bien que **la commission n’était pas enregistrée sans qu’aucun message n’en indique la raison**. Pro crée désormais toute table manquante au prochain chargement d’une page d’administration et réessaie jusqu’à ce qu’elles existent toutes.
- La vérification d’intégrité du registre écrivait son verdict à l’intérieur de sa propre transaction en lecture seule, de sorte qu’une incohérence détectée n’était jamais enregistrée. Elle l’est désormais.

## Également dans cette version

Les dates du registre s’affichent dans le fuseau horaire de votre site au lieu de l’UTC. L’espace vendeur ne plante plus lorsque WooCommerce est désactivé en dehors de l’écran de l’extension, et deux visites arrivant simultanément lors du premier chargement ne peuvent plus créer deux pages Espace vendeur. Sur les écrans Gestion des vendeurs et Rapports vendeurs, les avis d’administration sont en place dès le premier affichage de l’écran. L’espace vendeur et les messages relatifs aux frais de publication sont traduits en turc.

---

**Où l’obtenir.** Pro 6.2.0 est publié sur GitHub sous `v6.2.0` et distribué via le téléchargement MHM Rentiva Pro sur wpalemi.com. Mettez d’abord à jour [MHM Rentiva vers la version 6.1.5](/blog/rentiva-v6.1.5-release). Le journal des modifications complet est fourni avec l’extension dans les deux langues.

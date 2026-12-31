---
slug: rentiva-pro-v6.0.0-release
title: "MHM Rentiva Pro 6.0.0 — Une nomenclature cohérente partout, et la suspension signifie enfin suspension"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendors, security, breaking]
date: 2026-08-29T05:00
---

Il s'agit d'une version majeure, et de la première version de Pro publiée depuis la 5.2.3 fin juillet. Deux phrases suffisent pour la plupart des propriétaires de sites : **mettez d'abord à jour MHM Rentiva vers la 6.1.3, puis Pro**, et vos données migrent d'elles-mêmes la prochaine fois que vous ouvrez l'administration. Pour tous les autres — toute personne ayant du code personnalisé branché sur Pro —, une courte liste est à lire d'abord, car 70 noms de hooks ont changé et rien ne vous avertit lorsque l'un d'eux cesse de se déclencher.

<!--truncate-->

## À lire en premier si vous avez du code personnalisé

Les identifiants de Pro ont été regroupés sous un préfixe unique et cohérent, de la même manière que ceux de l'extension gratuite l'ont été dans sa propre version 6.0.0. C'est une bonne chose à faire une fois pour toutes et une mauvaise chose à découvrir par hasard, alors voici l'ensemble des changements.

**La règle pour les hooks tient en une étape.** Remplacez `mhm_rentiva_` par `mhmrentiva_`. Ainsi, `mhm_rentiva_payout_approved` devient `mhmrentiva_payout_approved`. Trois hooks de messages utilisaient un simple préfixe `mhm_` et suivent la même règle : `mhm_message_created`, `mhm_message_read` et `mhm_message_status_changed`.

**Un hook que la règle ne couvre pas.** `mhm_rentiva/currency_symbol` utilisait une barre oblique là où tous les autres noms utilisaient un tiret bas. Il s'appelle désormais `mhmrentiva_currency_symbol`.

**Un filtre a été supprimé plutôt que renommé.** `mhm_rentiva_vendor_apply_endpoint_slug` avait été basculé vers le nouveau préfixe comme tout le reste, et il a maintenant été purement et simplement supprimé — parce qu'il n'a jamais fonctionné. Il n'était appliqué qu'à l'endroit où la redirection après envoi est construite, alors que le code qui *enregistre* le point de terminaison de candidature vendeur ne le lisait jamais, ni dans cette version ni dans la 5.2.3. Quiconque l'avait défini était redirigé vers une adresse dont WordPress n'avait pas connaissance, et atterrissait sur une erreur 404. Nous l'avons supprimé plutôt que de le raccorder, car l'adresse d'un point de terminaison est ici un identifiant fixé selon la langue de votre site, et non un libellé que d'autre code pourrait réécrire.

**Ce qui piège les gens, ce ne sont pas nos noms de hooks.** Les trois types de contenu de Pro ont été renommés, ce qui modifie les hooks WordPress qui en dérivent :

| Avant | Désormais |
| --- | --- |
| `mhm_message` | `mhmrentiva_message` |
| `mhm_payout` | `mhmrentiva_payout` |
| `mhm_vendor_app` | `mhmrentiva_vendor` |

Ainsi, `save_post_mhm_payout` devient `save_post_mhmrentiva_payout`, et il en va de même pour les familles `add_meta_boxes_*` et `manage_*_posts_columns`. Toute vérification `WP_Query`, `get_posts` ou `pre_get_posts` portant sur un ancien type ne correspond désormais plus à rien, sans aucun avertissement.

Notez la troisième ligne. `mhm_vendor_app` n'est **pas** devenu `mhmrentiva_vendor_app` — ce nom compte 21 caractères et WordPress stocke un type de contenu dans une colonne de 20 caractères ; son enregistrement échouerait donc purement et simplement, et le type de contenu cesserait tout bonnement d'exister. Il s'agit de `mhmrentiva_vendor`.

**Avant la mise à jour, recherchez dans votre code personnalisé** `mhm_rentiva`, `mhm_message_`, `save_post_mhm_payout`, ainsi que les valeurs entre guillemets `'mhm_message'`, `'mhm_payout'` et `'mhm_vendor_app'`.

**Vos codes courts n'ont volontairement pas été modifiés.** `rentiva_vendor_profile`, `rentiva_vendor_directory`, `rentiva_vendor_ledger`, `rentiva_transfer_search`, `rentiva_transfer_results`, `rentiva_popular_routes` et `rentiva_messages` conservent les noms qu'ils ont toujours eus, car ces noms sont enregistrés dans le contenu de vos pages. Les renommer aurait vidé des pages en ligne. Les pages construites avec eux ne nécessitent aucune intervention.

## Vos données migrent d'elles-mêmes

Vingt réglages, quatre tables de base de données — le registre des commissions, la politique de commission, les rapports des vendeurs et la file des tâches en arrière-plan —, dix tâches planifiées et les champs personnalisés des types de contenu de Pro sont tous transférés vers les nouveaux noms par une migration qui s'exécute une seule fois, la première fois qu'un administrateur, WP-CLI ou une tâche planifiée accède au site après la mise à jour. Rien n'est supprimé et rien ne doit être ressaisi.

## Mettez d'abord à jour l'extension gratuite

Pro a toujours déclaré la version de MHM Rentiva dont il a besoin. Jusqu'à présent, il ne la vérifiait jamais : le seul test consistait à savoir si l'extension gratuite était installée, jamais si elle était suffisamment récente.

Désormais, il la vérifie, et il nécessite la **6.1.1 ou une version plus récente**. En dessous, Pro n'enregistre rien, ne touche à aucune donnée et affiche un avis indiquant les deux versions — c'est aussi pourquoi effectuer les mises à jour dans le mauvais ordre est sans danger plutôt que destructeur. Il attend simplement. Dans la 5.2.3, la même incompatibilité provoquait une erreur fatale sur l’espace vendeur au lieu d'un message.

## La suspension signifie désormais suspension

Trois problèmes coexistaient ici, et ensemble ils rendaient un vendeur suspendu moins suspendu que ce qu'affichait l'écran.

Un vendeur suspendu **conservait la possibilité de modifier et de supprimer ses propres annonces de véhicules**. La suspension retire le rôle de vendeur et repasse ces annonces en brouillon, mais un filtre de permissions redonnait les droits de modification et de suppression sur tout véhicule dont l'appelant était l'auteur. Historique des réservations compris. La moitié de ce filtre qui accorde des droits vérifie désormais si le vendeur est actif ; la moitié qui restreint conserve exactement la même portée qu'auparavant.

La suspension était aussi **un aller sans retour**. Elle fonctionnait, et toute tentative ultérieure de la lever échouait avec « vendeur introuvable » — définitivement —, tandis que l'écran continuait d'afficher le vendeur comme suspendu et de proposer le bouton. Cinq points de terminaison demandaient un rôle que la suspension retire. Un opérateur ne pouvait pas non plus corriger la ville ou le taux de commission d'un vendeur suspendu.

Enfin, la **demande de modification de compte bancaire en attente** d'un vendeur suspendu disparaissait de l'onglet de l'opérateur et de son compteur, car ceux-ci listaient eux aussi par rôle. Une demande arrivée juste avant une suspension peut désormais toujours être traitée.

Par ailleurs, deux anciens gestionnaires de formulaires prenaient un identifiant utilisateur directement dans la requête et y inscrivaient un statut de vendeur — en les pointant vers n'importe quel compte, on pouvait marquer un inconnu comme vendeur suspendu et repasser en brouillon tout ce dont il était l'auteur. Rien dans l'extension ne génère les jetons requis par ces gestionnaires, ils étaient donc inaccessibles en pratique, mais il s'agissait de la même opération derrière une protection plus faible que celle des routes réellement utilisées. Tous deux vérifient désormais la cible et refusent de manière visible.

## Cinq écrans d'administration qui ne fonctionnaient pas

Cinq écrans d'administration de Pro lisaient la liste des points de terminaison REST de l'extension gratuite, qui ne décrit pas ceux de Pro — chaque écran se chargeait donc, puis échouait. Pro embarque désormais sa propre table, et une vérification compare cette table aux routes réellement enregistrées. Deux autres écrans, qui devenaient vides au lieu d'afficher une erreur lorsque des données manquaient, sont désormais circonscrits, de sorte que le reste de la page reste intact.

Le tableau de bord vendeur est également corrigé : un vendeur disposant d'une licence valide était identifié comme client, ce qui lui faisait perdre sa navigation et son panneau, et les chiffres financiers en haut de page affichaient zéro au lieu de lire le registre des commissions.

## Vous serez désormais informé de la sortie d'une nouvelle version de Pro

Pro est distribué depuis wpalemi.com et non depuis le répertoire WordPress.org ; la vérification des mises à jour de WordPress n'a donc jamais rien eu à en dire — et jusqu'à présent, nous non plus. L'écran Extensions affiche désormais une ligne qui nous est propre lorsqu'une version plus récente est disponible. Elle ne s'intègre pas au processus de mise à jour de WordPress ; elle vous informe simplement.

## Autres corrections

Un ensemble de fonctionnalités payantes avait cessé de fonctionner lorsque l'extension gratuite a retiré du code que Pro empruntait : le groupe de contexte des services supplémentaires, le groupe fiabilité et pénalités des véhicules, le corps des e-mails de notification de messages, les modèles d'e-mails déplacés ainsi que toutes les personnalisations que vous aviez enregistrées, les définitions d'attributs des codes courts payants, la feuille de style premium des résultats de transfert et le rôle de vendeur lui-même.

Pro ne chargeait pas non plus son propre catalogue de traductions, si bien que sa traduction turque n'apparaissait jamais. Des services supplémentaires réservés aux transferts étaient proposés côté location. L'écran des rapports écrivait un libellé traduit dans le champ de statut d'une réservation. Enfin, les migrations de base de données fonctionnent désormais sous MySQL 8 comme sous MariaDB.

---

Le journal des modifications complet est fourni avec l'extension dans les deux langues. Si vous effectuez la mise à jour depuis la 5.2.3, tout ce qui précède s'est produit entre-temps.

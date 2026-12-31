---
slug: rentiva-pro-v6.1.0-release
title: "MHM Rentiva Pro 6.1.0 — Un bouton de suppression que seul un client peut actionner"
authors: [maxhandmade]
tags: [release, rentiva, pro, privacy, gdpr, security, money]
date: 2026-09-08T02:00
---

Cette version porte essentiellement sur une question : que se passe-t-il lorsqu’un compte est supprimé ? En 6.0.0, la réponse était moins bonne qu’elle n’aurait dû l’être à trois endroits distincts — et l’un d’eux détruisait les messages d’un client sur des sites qui n’avaient même jamais acheté la fonctionnalité de conformité. **Mettez d’abord à jour MHM Rentiva en 6.1.4, puis Pro.** Il n’y a cette fois ni migration de données ni renommage de hooks.

<!--truncate-->

## Le bouton de suppression en libre-service était actif pour tout le monde

Les outils RGPD de Pro placent un bouton « supprimer mes données » dans l’espace compte du client. Son accès n’était conditionné qu’à une seule chose : être connecté.

N’importe quel utilisateur connecté y avait accès — un éditeur, un gestionnaire de boutique, **un administrateur**. Saisir DELETE puis confirmer lançait la suppression de compte WordPress sur le propre compte de la session en cours. Tout ce dont ce compte était l’auteur disparaissait avec lui, et les fichiers joints ne sont pas envoyés à la corbeille sauf si un site active explicitement cette option : les fichiers téléversés étaient donc purement et simplement détruits, sans possibilité de récupération. Tout autre type de contenu dont le compte était l’auteur — dont les modèles Elementor — était supprimé de la même manière.

Le gestionnaire refuse désormais tout compte qui ne possède pas le rôle client, et uniquement celui-ci. Un administrateur qui appuie sur le bouton est informé que le compte ne peut pas être effacé en libre-service.

## Une protection contre la perte de données placée derrière la mauvaise licence

Pro exclut les vendeurs, les versements et les messages de la suppression d’un compte. Cette protection était rattachée à la fonctionnalité des outils RGPD — mais le type de contenu qu’elle protège le plus, **les messages**, est enregistré par une autre fonctionnalité de licence.

Ainsi, un site sous licence pour la messagerie mais *pas* pour les outils RGPD enregistrait le type de contenu message sans rattacher aucune protection. Un message a un auteur et n’est ni un article ni une page, ce qui signifie que WordPress le supprime définitivement au lieu de le mettre à la corbeille. Supprimer ce client depuis l’écran Clients de l’extension gratuite détruisait la part du client dans chacune des conversations auxquelles il avait participé, sans rien à restaurer dans la corbeille, et laissait les réponses de l’autre partie dans un fil qui ne se lit plus comme tel.

La protection est désormais rattachée dès que Pro se charge, quelle que soit la licence. Il s’agit d’un bouclier contre la perte de données, pas d’une fonctionnalité — il doit couvrir les suppressions que Pro ne lance pas lui-même.

## Le nettoyage de rétention ne vérifiait pas à qui appartenait le compte

Pro peut supprimer les données des clients inactifs après une période de rétention. En 6.0.0, la requête qui sélectionnait les comptes posait trois questions : ce compte est-il inactif depuis assez longtemps, a-t-il été enregistré depuis assez longtemps, et n’a-t-il aucune réservation ? Elle ne demandait pas **à qui appartenait le compte**, et aucune vérification de rôle n’était faite non plus dans la boucle.

Un compte inactif sans réservation était donc candidat quel qu’il soit : un vendeur, un gestionnaire de boutique, un administrateur.

La requête effectue désormais le même filtrage, et une seconde passe ne conserve que les comptes dont les rôles se limitent au rôle client. Elle penche du côté de la non-suppression, ce qui est la bonne direction pour un code dont la fonction est de détruire des données.

Trois autres points dans le même sous-système :

- **La période de rétention ne peut pas être inférieure à un an.** Toute valeur plus faible, configurée ou transmise, est portée à 365 jours et la substitution est consignée dans le journal.
- **L’effacement planifié efface désormais réellement.** La fonction de suppression de compte de WordPress se trouve dans un fichier réservé à l’administration qu’une exécution planifiée ne charge jamais ; sur le chemin cron, l’étape de suppression ne faisait donc absolument rien, en silence. Mesure effectuée dans un vrai contexte cron : la fonction était absente avant le correctif et présente après.
- **L’adresse e-mail du client effacé ne fait plus partie de ce que le nettoyage consigne.** Seul l’identifiant du compte est enregistré. Par ailleurs, deux avertissements de sécurité — dont celui qui se déclenche lorsqu’un compte n’a pas pu être supprimé et a été anonymisé à la place — étaient écrits à un niveau que la configuration par défaut ignore. Ce sont désormais des erreurs, et ils sont donc réellement enregistrés.

## Sur un réseau multisite, la suppression échoue désormais honnêtement

WordPress ne peut pas retirer un compte d’un réseau depuis un site unique — son appel de suppression retire seulement l’utilisateur de ce site, et le compte comme son adresse subsistent sur l’ensemble du réseau.

La demande recevait une réponse comme si elle avait été exécutée. Elle est désormais refusée, avec une erreur indiquant que la suppression de compte n’est pas disponible sur cette installation.

Il s’agit d’un changement de comportement : une personne qui voyait auparavant « Data deletion completed » verra désormais une erreur. L’erreur est la réponse véridique. Rien n’était supprimé auparavant non plus.

**Un point qui n’a pas changé et qu’il est utile de connaître :** lorsqu’un client s’efface lui-même, ses propres réservations disparaissent avec le compte. Il est la personne concernée par la demande ; elles sont donc supprimées plutôt que conservées — définitivement, pas mises à la corbeille. La protection ci-dessus couvre les vendeurs, les versements et les messages, pas les propres réservations du demandeur. Il n’existe aucun réglage par site pour cela en 6.1.0. Une version qui anonymise la réservation au lieu de la supprimer constitue la prochaine étape de ce travail.

## Une seule source de référence pour la devise

Dix endroits de Pro déterminaient eux-mêmes la devise lorsque WooCommerce n’était pas disponible — et ne s’accordaient pas entre eux. Six indiquaient TRY et un USD ; le symbole était écrit deux fois avec le signe de la livre turque et une fois avec le signe du dollar.

Il s’agit de solutions de repli : elles s’exécutent donc précisément lorsque la condition qu’elles couvrent est vraie — une exécution planifiée, une boutique désactivée, un rappel de paiement qui arrive avant que WooCommerce n’ait démarré. Dans cet intervalle, un même versement pouvait être marqué en USD alors que l’export CSV, l’écriture de pénalité au registre, le rappel du webhook et le relevé imprimé portant sur la même somme indiquaient tous TRY.

Les dix interrogent désormais le même utilitaire, qui consulte WooCommerce lorsqu’il est actif et le réglage de devise propre à l’extension dans le cas contraire. L’audit préalable à la publication a ensuite relevé cinq autres zones de la même catégorie — le panneau d’analyse des vendeurs, le repli propre au relevé imprimé en cas de devise manquante, l’écriture au registre d’annulation de pénalité, l’e-mail de relevé disponible et l’indication de prix du formulaire de véhicule du vendeur — et elles ont elles aussi été rattachées à l’utilitaire.

Deux bogues financiers ont été corrigés au passage, et tous deux atteignaient un vendeur :

- **Une pénalité envoyée par e-mail à un vendeur ressemblait à un crédit.** Lorsque WooCommerce était indisponible, la notification formatait elle-même le montant et en prenait la valeur absolue. Les pénalités étant enregistrées en montants négatifs, le vendeur recevait le montant de la déduction sans signe — la même chaîne que celle produite par un paiement.
- **Le relevé de versement imprimé pouvait être faux d’un facteur mille.** Ses chiffres proviennent de données stockées, et une valeur déjà formatée sous la forme `1.234.567,89` était convertie directement en nombre, ce qui donne `1.234` — en silence, sur le document qu’un vendeur conserve.

## Quatre raccourcis sont de retour sur le tableau de bord

Rapports, Vendeurs, Messages et Export ont quitté le tableau de bord avec la séparation WordPress.org de l’extension gratuite le 8 août, et rien ne pouvait les y remettre tant que l’extension gratuite n’ouvrait pas de point d’extension pour cela. Les pages sont restées dans le menu d’administration pendant tout ce temps ; elles avaient simplement perdu leurs raccourcis.

Chacun est fourni selon la fonctionnalité de licence : une licence qui ne peut pas ouvrir un écran ne reçoit pas de lien vers celui-ci, et une installation sans licence n’en fournit aucun. Le transfert n’en fait volontairement pas partie — il mène aux emplacements et aux itinéraires, qui se configurent une fois pour toutes.

C’est aussi pourquoi **Pro requiert désormais MHM Rentiva 6.1.4 ou version ultérieure**, exigence relevée de 6.1.3 lors de l’audit préalable à la publication : les raccourcis s’appuient sur un filtre que l’extension gratuite n’ouvre qu’à partir de la 6.1.4. Sur un site en 6.1.3, l’association aurait été acceptée et les raccourcis ne seraient tout simplement jamais apparus, sans rien pour en expliquer la raison. Si Pro détecte une extension gratuite plus ancienne, il se désactive avec un avis et ne touche à aucune donnée.

## Également dans cette version

Le sous-système de surveillance a été supprimé — un journal de messages, un gestionnaire de surveillance et un moniteur de performances, soit environ 1 400 lignes qu’aucun chemin de code ne pouvait atteindre. La bibliothèque d’interface MHM partagée est passée de la 0.4 à la 0.9.4, au même rythme que l’extension gratuite.

---

Le journal des modifications complet est fourni avec l’extension dans les deux langues.

---
id: license-management
title: "Gestion de la licence"
sidebar_label: "Gestion de la licence"
sidebar_position: 8
slug: /core-configuration/license
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva (Lite) est gratuit et ne nécessite aucune clé de licence. **MHM Rentiva Pro** est une extension distincte, et ses fonctionnalités (Transfert VIP, Messagerie, Rapports avancés, la place de marché des vendeurs, etc.) nécessitent une clé de licence valide. Une fois Pro installé, gérez votre clé via le menu **MHM Rentiva > Licence**.

---

## 💻 Environnements locaux et de préproduction

**Une clé de licence valide est requise dans tous les environnements**, y compris les sites locaux et de préproduction.

Les versions précédentes débloquaient automatiquement Pro sur les hôtes se terminant par `.dev`, `.local`, `.test`, `.staging` ou `.localhost` (« Mode développeur »). Ce comportement a été supprimé en **5.0.0** : `.dev` est un vrai domaine que tout le monde peut enregistrer, si bien qu’un site de production pouvait se retrouver avec des fonctionnalités payantes débloquées par accident. Une fonctionnalité n’est désormais accordée que par un jeton de licence signé et vérifié — aucune constante, option ni aucun filtre ne permet d’en ouvrir une sans lui.

Pour travailler sur une copie locale ou de préproduction, activez-y votre licence comme sur n’importe quel autre site. Si vous avez besoin de la clé sur plusieurs sites en même temps, désactivez-la d’abord sur le site dont vous n’avez plus besoin (voir ci-dessous).

---

## 🔁 La vérification du site lors de l’activation

Lorsque vous activez une clé, le serveur de licences contacte votre site pour confirmer que la demande provient bien de lui. Le site répond uniquement avec son empreinte (hash) de site. La constante `MHM_RENTIVA_LICENSE_PING_SECRET` n’est plus lue : vous pouvez donc la retirer de `wp-config.php` ; la laisser n’a aucun effet.

---

## 🟢 État et activation de la licence

**MHM Rentiva > Licence** est un écran unique qui affiche toujours l’état de votre licence, de la première activation jusqu’à une clé expirée. Il n’affiche jamais la clé complète : la clé est masquée et n’est plus affichée en entier après l’activation.

L’écran affiche l’un des états suivants :

1. **Activez votre licence** (pas encore de clé) : collez la clé reçue dans votre e-mail d’achat dans **Clé de licence** et cliquez sur **Activer la licence**. La clé est enregistrée sur ce site.
2. **Licence active :** le badge indique **Mises à jour actives**, et la carte liste ce qui est activé pour ce site, la **Clé** masquée, la **Dernière vérification** et, sous **Abonnement**, un bouton **Gérer l’abonnement**.
3. **La licence se termine bientôt :** affiché lorsqu’il reste 30 jours ou moins. Il indique la date de fin et le nombre de jours restants (le badge devient rouge à 7 jours ou moins) et propose **Gérer l’abonnement** ainsi qu’une explication du fonctionnement du renouvellement. Pro reste actif jusqu’à la fin.
4. **Période de grâce hors connexion :** le serveur de licences est injoignable, mais la dernière vérification date de moins de sept jours. Les fonctionnalités Pro restent actives pendant les jours restants, et rien ne change si la connexion revient à temps.
5. **Serveur de licences injoignable depuis 7 jours :** après la période de grâce, la carte indique que le serveur n’a pas pu être joint depuis 7 jours ; les fonctionnalités Pro sont donc suspendues, tandis que les locations continuent de fonctionner. Vérifiez la connexion du site et cliquez sur **Vérifier maintenant**. L’activation est conservée ; les fonctionnalités reviennent à la prochaine vérification réussie.
6. **Vérification impossible :** la clé est enregistrée mais ne peut pas être vérifiée sur ce site. Les fonctionnalités Pro et les mises à jour sont désactivées pour le moment. La carte liste les étapes : cliquez sur **Vérifier maintenant** ; si vous avez changé l’adresse du site ou copié le site, désactivez la licence sur ce site puis activez-la de nouveau ; si le problème persiste, **Contacter l’assistance**.
7. **Licence expirée** ou **Licence inactive :** la date de fin est dépassée (ou la clé a été refusée). **Renouveler la licence** et un champ **Nouvelle clé de licence** sont proposés. Les locations continuent de fonctionner ; seules les fonctionnalités Pro, les mises à jour et l’assistance s’arrêtent. Les commissions des vendeurs continuent d’être enregistrées tant que Pro est actif, de sorte que les gains d’un vendeur sont complets lorsque vous renouvelez ; les versements attendent la licence (voir [Gestion des vendeurs](/docs/vendor/vendor-management#commission-and-the-remainder)).

Lorsque deux états pourraient s’appliquer, l’écran choisit le premier qui convient dans cet ordre : grâce hors ligne, hors ligne après la période de grâce, vérification impossible, expirée, inactive, bientôt expirée, active. **Vérifier maintenant** interroge de nouveau immédiatement le serveur de licences.

**Déplacer la licence vers un autre site :** une licence fonctionne sur un seul site. **Désactiver sur ce site** (après confirmation avec **Oui, désactiver**) la libère, afin que vous puissiez activer la clé sur un autre site. Sinon, le nouveau site peut répondre que la licence compte trop d’activations. La confirmation s’ouvre sous le texte de la carte.

---
## 💎 Ce que Lite inclut et ce que Pro ajoute

Lite n’a **aucune limite de véhicules, de réservations, de clients ou de services supplémentaires, aucune minuterie de fonctionnalité et aucun écran verrouillé**. Pro ne relève aucune limite de Lite ; il ajoute ses propres modules. Chaque module Pro ne s’ouvre que si votre licence l’inclut.

| Domaine | Inclus dans Lite | Ajouts avec Pro |
| :--- | :--- | :--- |
| **Véhicules, réservations, clients, services supplémentaires** | Autant que nécessaire, sans limite | Rien de plus (il n’y a aucune limite à lever) |
| **Galerie du véhicule** | Jusqu’au nombre d’images défini dans les réglages (50 par véhicule par défaut) | Rien de plus |
| **Tableau de bord** | Cartes de statistiques, graphique des revenus, réservations récentes, opérations à venir, résumés des statuts et des paiements | Rien de plus |
| **Rapports** | Indicateurs du tableau de bord uniquement | L’écran **Rapports** : rapports sur les revenus, les réservations et les clients |
| **Exporter** | Liste des clients en CSV | **Exportation étendue** : réservations, véhicules et journaux en CSV ou JSON, avec filtres |
| **E-mail** | 14 modèles modifiables (réservation, statut, annulation, rappel, remboursement, bienvenue, reçu hors ligne, paiement du solde restant) | Modèles supplémentaires pour les modules propres à Pro (vendeurs, annonces, versements, messages) |
| **Messagerie** | Formulaire de contact et écran Messages de contact | **Messages** : conversations entre clients et administrateurs, également dans Mon compte du client |
| **Place de marché des vendeurs et versements** | — | Candidatures des vendeurs, espace vendeur, commissions, versements et rapports vendeurs |
| **Transfert VIP** | — | Lieux, itinéraires, recherche et réservation de transferts (s’ouvre avec toute licence Pro active) |
| **Confidentialité / RGPD** | Export et effacement des données personnelles dans les outils de confidentialité de WordPress (réservations, messages de contact, journal des e-mails, détails du compte, journal de l’application) et texte du guide de politique | La carte de consentement dans Mon compte et les demandes de données, l’export et l’effacement des messages, des données vendeurs et des enregistrements de consentement de Pro, le nettoyage selon la durée de conservation des données (voir [Confidentialité et données personnelles](../03-features-usage/privacy-personal-data.md)) |

---

## ⏰ Rappel de renouvellement et problèmes de connexion (Pro)

- **Rappel de renouvellement :** au cours des 14 derniers jours avant l’expiration de la licence, une notification indique la **date d’expiration** et propose un bouton **Gérer la licence** qui ouvre la page Licence. Elle s’affiche uniquement sur les écrans MHM Rentiva, sur **Extensions** et sur le tableau de bord WordPress, et non sur chaque page d’administration. **Me le rappeler dans 3 jours** la masque pour vous pendant trois jours ; ce bouton n’est proposé que tant qu’il reste au moins quatre jours, et le dernier jour le rappel s’affiche toujours.
- **Problèmes de serveur de licences :** si le serveur de licences est injoignable, répond par une erreur temporaire (HTTP 5xx) ou une limitation de débit (HTTP 429), ou si la réponse ne provient pas du serveur lui-même (par exemple une page de portail captif), Pro ne se désactive pas : il continue de fonctionner jusqu’à **sept jours** après la dernière vérification de licence réussie et affiche une notification **Avertissement de connexion**.
- **Au-delà de sept jours :** si la licence ne peut toujours pas être vérifiée après sept jours, Pro **suspend** ses fonctionnalités et affiche une notification avec un bouton **Vérifier maintenant** ; l’écran Licence indique que le serveur n’a pas pu être joint depuis 7 jours. L’activation est conservée : les fonctionnalités reviennent d’elles-mêmes à la prochaine vérification réussie (la vérification planifiée s’exécute toutes les six heures ; **Vérifier maintenant** vérifie immédiatement), vous n’avez donc pas besoin de réactiver.
- **Un véritable refus :** tout refus du serveur de licences (par exemple une licence invalide, révoquée ou inconnue) désactive toujours Pro.

:::info Modifié dans Pro 6.5.0
Le rappel de renouvellement indique la date d’expiration, renvoie vers la page Licence et n’apparaît plus sur chaque page d’administration.
:::

:::info Modifié dans Pro 6.5.1
Lorsque la licence ne peut pas être vérifiée pendant plus de sept jours, Pro se met en pause au lieu de supprimer l’activation du site, et reprend de lui-même à la prochaine vérification réussie.
:::

---

### Résumé de la section
- Lite fonctionne sans licence et n’a aucune limite ; une clé de licence débloque uniquement les modules de MHM Rentiva Pro.
- Votre licence s’active ou se désactive en une seule étape depuis le menu **MHM Rentiva > Licence**.
- Une licence valide est requise partout, y compris sur les sites locaux et de préproduction — depuis la 5.0.0, aucun environnement ne débloque Pro sans licence.
- Avant de changer de domaine, libérez toujours l’ancienne licence à l’aide du bouton **Désactiver**.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 03.12.2026 | Pro 6.7.2 | Commissions des vendeurs enregistrées pendant que la licence est expirée ; confirmation de désactivation sous le texte de la carte de transfert. |
| 02.12.2026 | Pro 6.7.1 | La vérification du site lors de l’activation répond uniquement avec l’empreinte du site ; la constante PING_SECRET n’est plus lue. |
| 01.12.2026 | Pro 6.7.0 | Refonte de l’écran Licence : clé masquée, une carte par état dans un ordre fixe, un message clair après la période de grâce hors ligne et une mise en page adaptée aux téléphones. |
| 19.11.2026 | Pro 6.5.1 | Documentation de la pause après sept jours sans licence vérifiée et du rétablissement sans nouvelle activation. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Documentation du rappel de renouvellement, du délai de sept jours en cas de problème de serveur de licences et de la répartition Confidentialité / RGPD entre Lite et Pro. |
| 09.11.2026 | 6.3.1 | Correction : Lite n’a plus aucune limite de véhicules, de réservations, de clients ou de services supplémentaires depuis la 5.2.0. L’ancien tableau « Lite (Limite) / Pro (Illimité) » a été remplacé par ce que Lite inclut et ce que Pro ajoute, vérifié par rapport au code de l’extension. « API REST complète » et « Notifications par e-mail » ont été retirés des éléments réservés à Pro. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 27.03.2026 | 4.23.0 | Limites de Lite mises à jour (véhicules : 3→5, clients : 3→10, galerie : 3→5). Fonctionnalités réservées à Pro séparées : Vendeurs et versements, RGPD, Notifications par e-mail. |
| 19.03.2026 | 4.21.2 | Guide de gestion de la licence modernisé avec des visuels et des notes techniques. |
| 26.02.2026 | 4.21.0 | Version initiale créée. |

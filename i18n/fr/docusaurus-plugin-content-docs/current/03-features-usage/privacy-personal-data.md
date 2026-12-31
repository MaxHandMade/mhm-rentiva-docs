---
id: privacy-personal-data
title: "Confidentialité et données personnelles"
sidebar_label: "Confidentialité"
sidebar_position: 17
slug: /features-usage/privacy-personal-data
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva s’intègre aux outils de données personnelles de WordPress. Lorsqu’un client vous demande quelles données vous détenez à son sujet, ou vous demande de les effacer, vous traitez la demande depuis **Outils > Exporter les données personnelles** et **Outils > Effacer les données personnelles**, et MHM Rentiva ajoute ses données aux deux. Il ajoute également une section prête à l’emploi à votre guide de politique de confidentialité.

> Les parties marquées **(Pro)** nécessitent **MHM Rentiva Pro**. Elles continuent de fonctionner après l’expiration d’une licence, car les données et les droits du client sur celles-ci demeurent.

---

## Exporter les données personnelles

Saisissez l’adresse e-mail du client ; l’export rassemble les éléments suivants (les outils de WordPress exportent le compte WordPress et ceux de WooCommerce les champs de facturation). Les conversations de messages ne font pas partie du fichier de contenu de **Outils > Exporter** ; elles ne sont exportées qu’ici :

| Groupe | Contenu inclus |
| :--- | :--- |
| **Réservations MHM Rentiva** | Chaque réservation de la personne, réservations d’invité incluses (associées par adresse e-mail) : numéro, statut, véhicule, dates de prise en charge et de restitution, nom, e-mail, téléphone, notes, total, statut du paiement, détails d’annulation et de remboursement, lien et note du justificatif de paiement, la ligne **Contrat de location accepté** (date et version du texte) et les notes d’historique de la réservation, notes du personnel incluses. L’auteur de l’annulation et le journal interne des actions sont exclus. |
| **Messages de contact MHM Rentiva** | Date, type, nom, e-mail, téléphone, entreprise, message, consentement, adresse IP, navigateur et nom de la pièce jointe. |
| **Documents de réservation MHM Rentiva** | Chaque document des réservations de la personne sur sa propre ligne, par exemple « Document de réservation : Procès-verbal de remise du véhicule (version 1) » : date de scellement, empreinte (sha256) et contenu, ainsi qu’une ligne de remise pour chaque mode de transmission (envoyé par e-mail, remis sur papier, n’a pas pu être envoyé, ou envoyé en mode test ; l’adresse de test n’est pas indiquée). Si la réservation a été déverrouillée, la date et le motif du déverrouillage sont inclus. « Conservé jusqu’au » n’apparaît que tant que la réservation est conservée ; une réservation déverrouillée n’affiche pas cette date. Les membres du personnel ayant émis ou remis un document et les conducteurs supplémentaires ne sont pas exportés. |
| **Journal des e-mails MHM Rentiva** | Date et objet des e-mails envoyés. |
| **Détails du compte MHM Rentiva** | Téléphone, adresse, véhicules favoris, véhicules à comparer, dernière connexion et dernière activité, ainsi que les choix de notification (e-mail de bienvenue, notifications de réservation, e-mails marketing). |
| **Messages MHM Rentiva Pro (Pro)** | Les conversations de messages de la personne : objet, numéro de réservation et chaque message, avec son auteur (la personne, le vendeur ou le site), ainsi que le signalement de la personne au site s’il en existe un. Une conversation est retrouvée par l’adresse du compte, ainsi que par la dernière adresse d’un compte supprimé depuis. |
| **Messages MHM Rentiva Pro aux clients (Pro)** | Ce qu’un vendeur a écrit aux clients, avec la date, et les propres signalements du vendeur au site. |
| **Données vendeur MHM Rentiva Pro (Pro)** | Profil du vendeur, chaque candidature, chaque versement (y compris les versements rejetés, avec leur statut) et les rapports, page par page. Le compte bancaire (IBAN) apparaît sous la forme de ses **4 derniers chiffres uniquement**. |
| **Avertissements et bannissement du vendeur MHM Rentiva Pro (Pro)** | Les avertissements du site à un vendeur (motif, note, date, conversation d’origine, date de lecture par le vendeur et date de retrait) et l’enregistrement de bannissement si le vendeur a été résilié et exclu (date, motif). Après la levée d’un bannissement, l’enregistrement est retrouvé par l’adresse et n’affiche plus l’adresse en clair. |
| **Enregistrements de consentement MHM Rentiva Pro (Pro)** | Date à laquelle le consentement de confidentialité a été donné ou retiré. |

---

## Effacer les données personnelles

L’effacement suit les règles suivantes :

- **Réservations :** les réservations terminées, annulées, remboursées et non honorées sont **anonymisées** : le nom, les coordonnées et les notes sont supprimés ; la date, le véhicule et le montant sont conservés pour votre comptabilité, et la copie sur la ligne de la commande WooCommerce associée est également anonymisée. Les documents et les enregistrements de remise de la réservation sont supprimés avec elle. Les réservations en attente, confirmées ou en cours sont **conservées** et listées dans le résultat, car une location en cours nécessite toujours de pouvoir joindre quelqu’un. Relancez l’effacement une fois qu’elles sont terminées.
- **Réservations sous verrou de conservation :** une réservation conservée intégralement en raison de la durée de conservation que vous avez définie (voir [Documents de location](./rental-documents.md)) n’est pas anonymisée. Le résultat indique « La réservation n° N est conservée intégralement jusqu’à la fin de la durée de conservation que vous avez définie (date). Renouvelez la demande après cette date pour qu’elle soit anonymisée. » et la demande est clôturée. Après cette date, ou après qu’un administrateur a levé le verrou, une nouvelle demande l’anonymise. Les documents sont des enregistrements scellés, l’effacement n’en modifie donc jamais aucun ; il les supprime uniquement avec une réservation anonymisée. Si une réservation ne peut pas être entièrement anonymisée, le résultat l’indique ; relancez l’opération dans 15 minutes.
- **Messages de contact, journal des e-mails et journal de l’application :** supprimés. Les entrées du journal des e-mails d’une réservation conservée sont également **conservées**, et le résultat indique « N entrées du journal des e-mails sont conservées jusqu’à la fin de la durée de conservation de leur réservation. » Cela concerne les e-mails de documents ainsi que les e-mails ordinaires de confirmation et de statut.
- **Traitement planifié :** si la réservation est en cours de traitement à l’arrivée de la demande (par exemple, un document est en cours d’envoi), la réservation attend environ deux minutes et l’effacement est relancé ; le résultat vous invite à réessayer.
- **Détails du compte :** les détails du compte MHM Rentiva sont supprimés. Le compte utilisateur WordPress n’est **pas** supprimé ; supprimez-le depuis **Comptes** si nécessaire. Si le client avait **désactivé** une notification par e-mail, ce choix est conservé afin que le compte supprimé ne recommence pas à recevoir des e-mails.
- **Les commandes WooCommerce associées** conservent leurs informations de facturation selon votre réglage de confidentialité WooCommerce.
- **Messages (Pro) :** les conversations de la personne sont entièrement supprimées, vos réponses incluses. Une conversation faisant l’objet d’un signalement ouvert est conservée jusqu’à ce que vous clôturiez le signalement, et le résultat l’indique. Une conversation dont le premier message ou l’une des réponses concerne une réservation conservée en raison de la durée de conservation que vous avez définie n’est **pas** supprimée : le résultat indique « N fils de messages sont conservés jusqu’à la fin de la durée de conservation de leur réservation. » (il ne s’agit pas d’un échec). Une fois la durée écoulée, ou le verrou levé, une nouvelle demande la supprime. Si la réservation ne peut pas être vérifiée, le fil n’est pas supprimé non plus et le résultat indique « sa réservation n’a pas pu être vérifiée ».
- **Vidage automatique de la corbeille (Pro) :** une conversation de messages dans la corbeille qui appartient à une réservation conservée n’est pas supprimée par le vidage automatique de la corbeille de WordPress (30 jours) ; elle reste dans la corbeille jusqu’à la fin du verrou. La supprimer manuellement avec **Supprimer définitivement** est une action délibérée et n’est pas bloquée.
- **Nettoyage automatique des comptes (Pro) :** le nettoyage des comptes clients inactifs conserve un client dont une réservation est soumise à la durée de conservation que vous avez définie (réservations dans la corbeille incluses) ou dont les réservations ne peuvent pas être lues. Il ne supprime ni n’anonymise ce compte, même lorsque l’anonymisation est activée.
- **Messages aux clients (Pro) :** les conversations d’un vendeur restent chez les clients, clôturées, sans le nom ni les coordonnées du vendeur.
- **Données vendeur (Pro) :** les candidatures, les versements, le registre et les rapports sont **conservés** au titre de la conservation légale, et le résultat l’indique.
- **Avertissements et bannissement du vendeur (Pro) :** les avertissements sont supprimés et le score de confiance du vendeur est recalculé. L’enregistrement de bannissement est **conservé** pour prévenir les abus, afin qu’une adresse exclue ne puisse pas postuler à nouveau, et le résultat l’indique. Si les avertissements ne peuvent pas être effacés à ce moment-là, le résultat vous invite à relancer l’effacement.
- **Enregistrements de consentement (Pro) :** effacés. Le résultat vous rappelle également que les copies présentes dans les caches des rapports sont actualisées sous 24 heures.

- **Effet de l’anonymisation d’un compte (Pro 6.8.1) :** le nettoyage automatique des comptes remplace l’identifiant par `anonymous_<id>`, l’e-mail par `anonymous_<id>@anonymized.invalid` et le nom affiché par « Anonymous User ». Il efface le profil (prénom et nom, pseudonyme, description, site web), le téléphone et l’adresse MHM Rentiva, les champs de facturation et de livraison WooCommerce ainsi que les cartes de paiement enregistrées, les mots de passe d’application, les sessions et le panier persistant, et modifie le mot de passe. Aucun message « votre e-mail a été modifié » n’est envoyé à l’ancienne adresse. Un choix « ne pas m’envoyer d’e-mails » est conservé. Sur un multisite, seul un compte appartenant uniquement à ce site et qui n’est pas super administrateur est anonymisé.
- **En cas d’échec d’une étape :** si WordPress refuse la mise à jour ou si une étape n’aboutit pas, le compte n’est pas marqué comme anonymisé, le journal des erreurs indique « User anonymization failed » et le nettoyage suivant réessaie.
- **Vendeurs :** un compte vendeur suspendu ou banni (même si son rôle est redevenu client) n’est ni supprimé ni anonymisé par le nettoyage ; l’enregistrement du vendeur est soumis à la conservation légale.
- **Comptes conservés dans le journal :** un compte conservé au titre de la conservation légale est consigné au niveau de journalisation par défaut (« User retained… », une fois par jour et par utilisateur).

---

## Texte du guide de politique

Dans **Réglages > Confidentialité** (le guide de politique), MHM Rentiva ajoute deux suggestions que vous pouvez copier dans votre propre politique de confidentialité. Conservez ce qui s’applique à votre site et ajustez les durées de conservation :

- **MHM Rentiva :** des sections pour **Réservations**, **Formulaire de contact**, **E-mails et journaux** et **Votre compte**, ainsi qu’un rappel indiquant que les sauvegardes de base de données réalisées avec les outils de base de données de MHM Rentiva contiennent ces données et ne sont pas modifiées par une demande d’effacement : supprimez vous-même les anciennes sauvegardes.
- **Paragraphe sur la conservation :** tant que **Conserver les documents de réservation (années)** est supérieur à 0, la section **Réservations** ajoute un paragraphe : une réservation qui a eu lieu est conservée intégralement jusqu’à la fin de la durée de conservation, et une demande d’effacement formulée avant cette date est clôturée avec la réservation marquée comme conservée ; renouvelez la demande après cette durée.
- **MHM Rentiva Pro (Pro) :** des sections pour **Messages** (précisant notamment qu’un vendeur voit le prénom et l’initiale du client, et que les coordonnées sont masquées jusqu’à la confirmation d’une réservation), **Vendeurs** (y compris les avertissements et l’enregistrement de bannissement) et **Consentement**, ainsi qu’un rappel indiquant que les caches des rapports contiennent des copies des noms et adresses e-mail des clients pendant 24 heures au maximum, que les fichiers CSV de rapports enregistrés dans `uploads/mhm-rentiva-exports/` ne sont pas supprimés automatiquement (supprimez-les lorsque vous n’en avez plus besoin), et que le journal d’audit des administrateurs, qui consigne quel membre du personnel a consulté des informations bancaires ou de documents, est conservé.

---

## Contrôles de confidentialité dans Mon compte (Pro)

Les clients voient ces éléments dans **Mon compte** :

- **Carte de consentement de confidentialité :** tant que le client n’a pas donné son consentement, une carte avec **Accepter** et **Refuser** apparaît en haut du tableau de bord Mon compte, dans la page. Il ne s’agit plus d’une fenêtre contextuelle superposée aux autres pages.
- Section **Contrôles de confidentialité** : **Demander l’exportation des données**, **Demander l’effacement des données** et, uniquement après que le client a donné son consentement, **Retirer le consentement**.

**Demander l’exportation des données** et **Demander l’effacement des données** ouvrent une demande WordPress standard que le client confirme par e-mail (un nouvel e-mail de confirmation peut être envoyé toutes les 10 minutes). Une fois la demande confirmée, vous la traitez depuis les écrans **Outils** mentionnés ci-dessus. Le consentement affiché sur la carte est la même réponse que celle lue par la case de consentement du formulaire de réservation.

:::info Modifié dans la version 6.4.0
L’export et l’effacement des données personnelles, le texte du guide de politique et les demandes depuis Mon compte sont nouveaux dans la version 6.4.0. **Retirer le consentement** n’apparaît désormais qu’après que le client a donné son consentement, et la carte de consentement se trouve en haut du tableau de bord Mon compte au lieu de s’ouvrir dans une boîte superposée à la page.
:::

---

### Paragraphe de politique suggéré

Adaptez-le à votre site et à votre durée de conservation :

> Si une durée de conservation est définie, une réservation qui a eu lieu (pour laquelle un document vous a été remis, ou qui a été payée et confirmée) est conservée intégralement jusqu’à la fin de cette durée. Une demande d’effacement formulée avant cette date est clôturée avec la réservation marquée comme conservée ; renouvelez la demande après cette durée pour qu’elle soit anonymisée.

---

## Nettoyage du journal des e-mails et réservations conservées

Avec **Conservation des journaux (jours)** dans les réglages des e-mails, le journal des e-mails supprime les anciennes entrées après le nombre de jours que vous avez défini. Ce nettoyage quotidien ignore les entrées d’une réservation conservée en raison de la durée de conservation que vous avez définie ; il revérifie tous les 30 jours et les supprime une fois le verrou levé. Voir [Configuration des e-mails](../02-core-configuration/email-configuration.md).

:::info Depuis la version 6.6.0
L’export des documents de réservation, le verrou de conservation lors de l’effacement et les entrées conservées du journal des e-mails sont nouveaux dans la version 6.6.0 ; les conversations de messages conservées et le nettoyage des comptes sont nouveaux dans MHM Rentiva Pro 6.8.0.
:::

### Résumé de la section
- Utilisez **Outils > Exporter / Effacer les données personnelles** ; MHM Rentiva ajoute les réservations, les messages de contact, le journal des e-mails, les détails du compte et le journal de l’application (effacement uniquement). Pro ajoute les messages, les données vendeur, les avertissements et enregistrements de bannissement des vendeurs, ainsi que les enregistrements de consentement.
- Les réservations clôturées sont anonymisées, celles en cours sont conservées, de même que les réservations soumises à la durée de conservation que vous avez définie (avec leurs entrées du journal des e-mails et, avec Pro, leurs conversations de messages).
- Copiez les sections du guide de politique dans votre politique de confidentialité.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | L’anonymisation des comptes dans le nettoyage automatique des comptes remplace l’identifiant, l’e-mail et le nom affiché et efface le profil du compte ainsi que ses données MHM Rentiva, WooCommerce et de cartes enregistrées ; une étape échouée n’est pas marquée comme effectuée et est réessayée ; les vendeurs suspendus ou bannis ne sont plus supprimés ni anonymisés ; les comptes conservés sont consignés dans le journal. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Documents de réservation dans l’export ; l’effacement, le nettoyage du journal des e-mails, les conversations de messages et le nettoyage des comptes respectent la durée de conservation que vous avez définie. |
| 01.12.2026 | Pro 6.7.0 | Les conversations ne figurent pas dans le fichier **Outils > Exporter** et sont retrouvées par la dernière adresse d’un compte supprimé ; outils d’export et d’effacement pour les avertissements des vendeurs, l’enregistrement de bannissement et les messages aux clients. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Création de la page : export et effacement des données personnelles, texte du guide de politique, contrôles de confidentialité dans Mon compte. |

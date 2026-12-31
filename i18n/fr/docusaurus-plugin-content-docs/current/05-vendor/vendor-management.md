---
id: vendor-management
title: "Écosystème des vendeurs (gestion des vendeurs)"
sidebar_label: "Gestion des vendeurs"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en plus de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
MHM Rentiva peut transformer un simple site de location en place de marché multi-vendeurs. Cette page présente la place de marché sous ses deux angles : ce que voit un vendeur dans l’**espace vendeur**, et ce que vous faites en tant qu’administrateur sur l’écran **Gestion des vendeurs**.
:::

# 🤝 Gestion des vendeurs

La gestion des vendeurs se trouve dans **MHM Rentiva > Gestion des vendeurs**. La page est une application monopage (React) : les onglets ci-dessous se chargent sans rechargement complet de la page.

---

## 🏗️ 1. Rôle vendeur et autorisations

### Rôle `rentiva_vendor`
Chaque vendeur approuvé reçoit ce rôle, qui s’accompagne des capacités suivantes :
- `edit_posts` : peut ajouter ses propres véhicules.
- `upload_files` : peut téléverser des images de véhicules.
- `read` : peut ouvrir l’espace vendeur.

### États d’un vendeur
Un compte vendeur se trouve dans l’un des états suivants :

| État | Signification |
| :--- | :--- |
| **Actif** | Normal. L’espace est ouvert et les annonces sont en ligne. |
| **Suspendu** | Défini par vous. Les annonces sont masquées, les clients ne peuvent pas écrire au vendeur et l’espace affiche un court avis à la place de ses sections. |
| **Annulé et interdit** | Défini par vous avec **Annuler et bannir**. Le rôle vendeur est retiré et le compte ne peut plus postuler. Le compte reste un compte client. |
| **Annulé, bannissement levé** | Un compte banni dont vous avez levé le bannissement. Il peut postuler de nouveau ; le rôle n’est pas rétabli automatiquement. |

### 🛡️ Contrôle de la propriété (`VendorOwnershipEnforcer`)
Les vendeurs ne peuvent pas accéder aux véhicules ni aux réservations des autres :
- Un vendeur ne peut modifier que les véhicules qui lui appartiennent.
- La liste des véhicules dans wp-admin est filtrée sur les enregistrements du vendeur.
- Dans la médiathèque, un vendeur ne voit que les fichiers qu’il a téléversés.

---

## 📋 2. Candidatures

Les données des candidats sont stockées sous forme d’enregistrements `mhmrentiva_vendor_app` : `Pending` → `Approved` / `Rejected`. Le formulaire, les documents et le contrat sont décrits dans [Intégration des vendeurs](/docs/vendor/onboarding).

Onglet **Candidatures en attente** : ouvrez une candidature pour la lire, consulter les documents (chaque ouverture est enregistrée) et l’approuver ou la refuser. À l’approbation, l’utilisateur reçoit le rôle `rentiva_vendor`, les données de la candidature sont copiées dans son profil et un e-mail de bienvenue est envoyé. L’approbation attribue aussi au vendeur l’adresse de son profil public, de sorte que la fiche de l’annuaire renvoie vers sa page. Un vendeur que vous avez approuvé ou réactivé conserve le rôle vendeur lorsqu’un administrateur enregistre son profil utilisateur.

---

## 🖥️ L’espace vendeur (ce que voit le vendeur) {#vendor-panel}

L’espace vendeur est la page intitulée **Espace vendeur**. MHM Rentiva la crée automatiquement ; son adresse par défaut est `/satici-panel/`. Un vendeur y accède depuis l’onglet **Espace vendeur** de Mon compte. Les visiteurs non connectés sont redirigés vers la page de connexion, et un client connecté qui n’est pas vendeur est redirigé vers le formulaire de candidature (ou vers Mon compte lorsque les candidatures sont fermées). Un vendeur dont la candidature est encore en attente, ou dont le compte est suspendu, voit un court avis à la place des sections. En tant qu’administrateur, vous pouvez aussi ouvrir l’espace ; il n’affiche aucune donnée de vendeur et l’indique.

### Disposition
- **Ligne du haut :** le nom du vendeur et un résumé tel que `★ 4.8 · 214 reviews · 38 listings · 31 active` (ou *Aucun avis pour le moment*).
- **Boutons :** **+ Nouvelle annonce** et **Déconnexion**.
- **Menu :** une rangée d’onglets au-dessus du contenu, comme dans Mon compte. Les onglets qui ne tiennent pas passent sous **Plus** ; sur un téléphone, la rangée défile horizontalement.
- **Titre de la page :** le nom de la section affichée.

### Sections

| Onglet | Contenu |
| :--- | :--- |
| **Panneau** (titre **Vue d’ensemble**) | Le plus récent **avertissement du site** non lu, puis des cartes : **Annonces actives**, **Réservations, 30 derniers jours**, **Gains, 30 derniers jours**, **Solde disponible** (avec **Demander un versement**) et le **Score de confiance** (avec **Qu’est-ce qui influence le score ?**). En dessous : une liste **À faire** (masquée lorsqu’elle est vide) et les **Réservations récentes** avec **Toutes les réservations**. |
| **Mes annonces** | Une ligne par annonce, 50 par page. |
| **Réservations** | Toutes les réservations portant sur les véhicules du vendeur. |
| **Revenus et versements** | Cartes de solde, demande de versement, historique des versements et mouvements du compte. |
| **Avis** | La note moyenne et tous les avis reçus par les véhicules du vendeur. |
| **Score de confiance** | Le mode de calcul du score, le badge de vendeur vérifié, les avertissements du site, les règles et l’historique. |
| **Messages** | Les conversations avec les clients et avec le site (affiché uniquement lorsque les messages sont couverts par la licence). |
| **Mon profil** | Les informations du profil public et le compte de versement. |

Les nombres affichés à côté du nom d’un onglet sont le nombre d’annonces (**Mes annonces**), le score de confiance (**Score de confiance**) et les conversations qui attendent le vendeur (**Messages**).

#### Vue d’ensemble : à faire
La liste **À faire** contient jusqu’à cinq éléments, les plus urgents en premier : une annonce expirée qui peut encore être renouvelée (**Renouveler**), une annonce qui **Expire bientôt**, des **Frais d'annonce à régler** (**Finaliser le paiement**), un motif de pénalité **En cours d'examen**, un client qui **Attend votre réponse** (**Répondre**) et une nouvelle réponse de l’administration du site.

![Vendor panel, Overview](/img/docs/screens/vendor-panel-overview.webp)

*Espace vendeur > Vue d’ensemble : cartes, liste des tâches et réservations récentes*

#### Mes annonces
Colonnes : **Véhicule** (nom, immatriculation et année), **Catégorie**, **Prix journalier**, **Durée**, **État**, **Actions**. La colonne **Durée** indique le temps restant de l’annonce, dans la couleur correspondant à son urgence.

| État de l’annonce | Boutons |
| :--- | :--- |
| Active | **Mettre en pause**, **Retirer**, **Signaler un problème** |
| En pause | **Reprendre**, **Retirer** |
| Expirée | **Renouveler** (pendant la période de renouvellement, après quoi l’annonce est retirée automatiquement) |
| Retirée | **Republier** (après le délai d’attente ; une annonce republiée est de nouveau examinée) |
| En attente de paiement | **Finaliser le paiement** (les frais d’annonce ne sont pas encore payés) |
| Refusée | Le motif que vous avez indiqué |

La catégorie, le prix et les photos d’une annonce ne peuvent pas être modifiés depuis l’espace ; le vendeur utilise **Signaler un problème** pour vous demander une modification.

**Retirer** et **Mettre en pause** ouvrent une fenêtre qui affiche d’abord le coût : le nombre de retraits au cours des 12 derniers mois, la pénalité, le score de confiance avant et après, et le délai d’attente avant de republier. Le motif est facultatif. Laissez-le vide pour continuer en acceptant la pénalité, ou saisissez au moins 20 caractères pour la contester : la pénalité attend alors votre décision. La mise en pause coûte des points de confiance mais pas d’argent ; la fenêtre et la ligne de l’annonce indiquent le nombre de pauses restantes ce mois-ci.

![Vendor panel, My listings](/img/docs/screens/vendor-panel-listings.webp)

*Espace vendeur > Mes annonces : le tableau des annonces avec Mettre en pause, Retirer et Signaler un problème*

![Withdraw vehicle window](/img/docs/screens/vendor-panel-withdraw.webp)

*La fenêtre de retrait du véhicule : retraits au cours des 12 derniers mois, pénalité, score de confiance et republication*

#### Nouvelle annonce
**+ Nouvelle annonce** ouvre le formulaire d’annonce dans l’espace (l’onglet **Mes annonces** reste en surbrillance). Le même formulaire est aussi disponible sur une page dédiée avec le code court `[rentiva_vehicle_submit]` : voir [Soumission de véhicules par les vendeurs](../03-features-usage/shortcodes/vehicle-submit.md). Sur un téléphone, le formulaire s’ouvre sans la ligne du haut ni le menu, avec un lien **Mes annonces** pour revenir en arrière.

#### Réservations
Onglets **Tous**, **À venir**, **Passé** et **Annulé**, chacun avec un compteur, 20 réservations par page. Colonnes : **N°**, **Véhicule**, **Client**, **Dates**, **Total**, **État**, **Actions** (**Détails** et **Signaler un problème**). Une commande payée confirme automatiquement la réservation : le vendeur n’a rien à approuver. Un vendeur ne peut pas annuler la réservation d’un client ; si une réservation ne peut pas être honorée, le vendeur vous écrit avec **Signaler un problème**.

La page **Détails** affiche le numéro de réservation, le type de service, le véhicule, la prise en charge et la restitution, le total, l’**État du paiement** et le client. Le bloc client affiche toujours le nom. Le téléphone ainsi que la ville et le pays apparaissent une fois la réservation confirmée (jusque-là, il indique *Affiché une fois la réservation confirmée*) ; l’adresse e-mail n’est jamais affichée. Les réservations de transfert ajoutent l’itinéraire, les passagers et les bagages.

Lorsque le solde de la réservation est payé en ligne (toujours le cas pour le véhicule d’un vendeur, voir [Commission et solde](#commission-and-the-remainder)), une ligne **Solde** indique où il en est :

| Ligne | Signification |
| :--- | :--- |
| *Solde dû avant le (date et heure)* | Le client a encore jusqu’à cette échéance. |
| *Virement bancaire du solde en attente — échéance dépassée (le site décide)* | Un virement bancaire est attendu et l’échéance est dépassée ; c’est vous qui décidez. |
| *En attente — le site décide* | Vous avez mis la réservation en attente, ou ses enregistrements ne peuvent pas être lus automatiquement. |
| *Dette impayée* | La location a commencé ou s’est terminée et le solde n’est toujours pas payé. |
| *Payé* | Il ne reste rien à payer. |

Pour une réservation dont le solde est payé à la prise en charge, la page affiche à la place **À régler à la prise en charge**.

#### Revenus et versements
- **Cartes de solde :** **Solde disponible**, **En attente (compensation)** et **Total versé**. Une commission en attente est libérée 7 jours après le paiement (« Libérée 7 jours après le paiement. »), et non à la fin de la location. Un solde négatif est expliqué sur la carte : les remboursements ou les pénalités ont dépassé les gains compensés, et les gains suivants comblent l’écart avant qu’un versement puisse être demandé. Les montants détenus dans une autre devise sont listés séparément et ne font pas partie des demandes de versement.
- **Demander un versement :** le vendeur saisit un montant. Le formulaire affiche le montant minimal de versement, l’IBAN masqué vers lequel le paiement est envoyé et un lien **Modifier l’IBAN**. Lorsqu’il n’y a pas d’IBAN utilisable, ou que le solde est inférieur au minimum, le formulaire est remplacé par le motif. Tant qu’une demande est ouverte, la carte **Demande de versement en attente** remplace le formulaire : un vendeur ne peut avoir qu’une seule demande ouverte à la fois.
- **Vos demandes de versement :** demande, dernière modification, montant, état et **Reçu**, avec votre motif de refus lorsqu’une demande a été refusée. Un reçu n’est pas une facture.
- **Mouvements du compte :** 20 par page, avec la date, la description (commande, véhicule, type), **Brut**, **Commission**, **Net** et l’état. Un crédit dont la commande n’est plus payée apparaît comme **En attente** (voir [Commission et solde](#commission-and-the-remainder)). La colonne **État** s’affiche dans la langue du site.

#### Score de confiance
Le score va de 0 à 100 et est recalculé chaque jour. La page affiche le **Badge de vendeur vérifié** (chaque condition étant marquée *remplie* ou *pas encore remplie*), un tableau qui détaille le score ligne par ligne, les **Avertissements du site** pris en compte, les règles de mise en pause, de retrait et d’annulation, ainsi que l’**Historique du score et des pénalités**. Dans l’historique, une pénalité appliquée comporte un bouton **Contester la pénalité** ; une contestation ouverte affiche son état. **Écrire à l’administrateur** ouvre un message libre qui vous est adressé.

#### Mon profil
- **Affiché dans l’annuaire et sur votre profil :** photo de profil (JPG ou PNG, 2 Mo maximum), adresse du profil public (une ancienne adresse redirige vers la nouvelle ; une adresse abandonnée par un autre vendeur ne peut pas être reprise), téléphone (non affiché sur le profil public), ville (les nouvelles annonces reprennent leur ville d’ici) et **À propos**. **Voir mon profil** ouvre la page publique.
- **Compte de versement :** l’IBAN masqué. Pour le modifier, le vendeur saisit le nouvel IBAN, reçoit par e-mail un code à 6 chiffres (valable 15 minutes, à usage unique) et envoie la demande ; vous l’approuvez sous **Demandes d’IBAN**. D’ici là, les versements continuent d’être envoyés vers l’IBAN enregistré. Un vendeur sans IBAN enregistré saisit le premier de la même manière. Si l’adresse e-mail du compte a été modifiée au cours des 72 dernières heures, aucune demande de modification n’est acceptée.

#### Avertissements du site dans l’espace
Lorsque vous avertissez un vendeur (voir ci-dessous), la **Vue d’ensemble** affiche un encadré tout en haut : le motif, la date, un lien vers la conversation, votre note, les points de confiance retirés et la proximité du compte avec une suspension. **J’ai lu** ferme l’encadré et **Écrire à l’administration** ouvre un message qui vous est adressé ; les autres avertissements non lus sont comptabilisés. La page **Score de confiance** liste chaque avertissement pris en compte sous **Avertissements du site**. Votre nom n’est jamais affiché. Un avertissement retiré ou expiré n’est pas montré au vendeur.

#### Messages
L’onglet **Messages** liste les conversations du vendeur sur deux colonnes sur un écran large (la liste et la conversation), une à la fois sur un téléphone. Filtres : **En attente de réponse**, **Tous** et **Administration du site**. Le nombre affiché à côté de l’onglet, ainsi que les éléments **À faire**, comptent les conversations qui attendent le vendeur. Après au moins 3 réponses, la page indique *Vous répondez généralement en (durée)*, et rappelle au vendeur qu’une question restée sans réponse pendant 24 heures est signalée à l’administration du site. **Écrire à l’administration** lance une conversation avec vous. Avant qu’une réservation soit confirmée, les numéros de téléphone, adresses e-mail et liens figurant dans le message d’un client sont masqués. Le côté client et votre propre écran Messages sont décrits dans [Messages](../03-features-usage/messages.md).

![Vendor panel, Messages](/img/docs/screens/vendor-panel-messages.webp)

*Espace vendeur > Messages : une question de client en attente de réponse, avec la zone de réponse*

#### E-mails au vendeur concernant les réservations
Un vendeur reçoit un e-mail lorsqu’une réservation est effectuée sur l’un de ses véhicules et lorsque son état change (modèles **Nouvelle réservation (vendeur)** et **Changement d’état de la réservation (vendeur)**). L’e-mail contient le nom du client, le numéro de réservation, les dates, le total dans la devise de la boutique et l’**État du paiement** tel que le nomme la liste des réservations. Il ne contient jamais l’adresse e-mail du client, son numéro de téléphone ni un motif d’annulation. Rien n’est envoyé pour les véhicules propres au site, ni à un vendeur suspendu ou banni. Le bouton ouvre l’onglet **Réservations**.

---

## 🛠️ L’écran Gestion des vendeurs (ce que vous faites) {#vendor-management-screen}

Onglets : **Vendeurs actifs**, **Candidatures en attente**, **Demandes d’IBAN**, **Commission** et **Bannis**, avec des compteurs sur ceux qui attendent votre intervention. Les liens **Demandes de versement** et **Réglages des vendeurs** se trouvent dans l’en-tête de la page.

### Vendeurs actifs
Un tableau consultable (filtre par état : **Actif**, **Suspendu**, **Annulé, bannissement levé** ou tous) avec la ville, le nombre de véhicules, le taux de commission et la note. **Détails** ouvre la page du vendeur.

La page du vendeur affiche :
- **Chiffres clés :** le solde disponible, les réservations payées, les remboursements et le score de fiabilité.
- **Commission :** le taux en vigueur et sa source, ainsi que le champ **Taux du vendeur** (voir [Taux de commission](/docs/vendor/commission-rates)).
- **État :** l’état, **Suspendre le vendeur** / **Réactiver le vendeur** et **Avertir le vendeur**.
- **Contact** et **Ville d’activité** (vous pouvez modifier la ville), **Coordonnées de paiement et fiscales** (l’IBAN est masqué ; **Afficher** le révèle et la consultation est enregistrée ; **Réinitialiser l’IBAN** le supprime pour que le vendeur en saisisse un nouveau).
- **Candidature :** les dates, l’auteur de l’approbation, l’acceptation du contrat et les **Documents** (chaque ouverture est enregistrée). **Contrat accepté** affiche l’heure dans le fuseau horaire du site.
- **Avertissements**, **Historique de fiabilité et des pénalités**, **Historique des versements** et la liste **Véhicules**.

### Suspendre et réactiver
**Suspendre le vendeur** ne fonctionne que sur un vendeur actif, et **Réactiver le vendeur** que sur un vendeur suspendu ; toute autre demande est refusée. La suspension retire le rôle vendeur, passe les véhicules publiés et en attente du vendeur en brouillon (ils disparaissent donc du site), empêche les clients d’écrire au vendeur et envoie un e-mail au vendeur. **Réactiver le vendeur** rétablit le rôle et met les véhicules en relecture : ils sont de nouveau en ligne une fois que vous les avez approuvés.

### Avertir un vendeur
**Avertir le vendeur** se trouve sur la page du vendeur et, pour une conversation avec un vendeur, sur l’écran **Messages**. La fenêtre propose un motif (*Détourner le client hors du site*, *Partage de coordonnées*, *Propos grossiers ou irrespectueux*, *Informations trompeuses* ou *Autre*), une note au vendeur (jusqu’à 500 caractères) et, depuis une conversation, **Fermer aussi le signalement du client**. Seul le vendeur voit un avertissement : dans l’espace et par e-mail (modèle **Avertissement du site (vendeur)**).

Un avertissement est pris en compte dans le score de fiabilité et en vue d’une suspension pendant un certain nombre de mois, puis reste dans l’historique sous forme de ligne grisée. Vous pouvez **Retirer** un avertissement donné par erreur ; ses points sont rendus. Lorsque le nombre d’avertissements pris en compte atteint le seuil, la page suggère de suspendre le vendeur ; rien ne se produit automatiquement. Les trois valeurs se trouvent sous **Réglages > Place de marché des vendeurs > Pondération du score de fiabilité** :

| Réglage | Valeur par défaut |
| :--- | :--- |
| Points retirés par avertissement du site | 10 |
| Durée de prise en compte d’un avertissement (mois) | 12 |
| Avertissements avant suggestion de suspension | 3 |

### Pour les développeurs : avertissements
- REST (espace de noms `mhm-rentiva/v1`, administrateurs uniquement) : `GET` et `POST /vendors/vendors/{id}/warnings` listent et donnent un avertissement ; `POST /vendors/vendors/{id}/warnings/{warning_id}/revoke` en retire un.
- L’action `mhmrentiva_vendor_warned( int $vendor_id, array $warning )` se déclenche après l’enregistrement d’un avertissement (l’e-mail au vendeur s’y rattache).

### Annuler et bannir
En bas de la page du vendeur, **Annuler et bannir…** met fin à la relation avec le vendeur. Vous indiquez un motif (conservé dans l’historique et envoyé par e-mail au vendeur) et cochez *Je comprends que cette action est irréversible*. Ensuite :
- le rôle vendeur est retiré et l’espace se ferme ;
- les annonces sont retirées du site ;
- les conversations ouvertes sont fermées et conservées dans l’historique ;
- l’intégralité du solde restant fait l’objet d’une seule demande de versement (sans montant minimal) ;
- le vendeur reçoit un seul e-mail (**Statut de vendeur annulé (vendeur)**) ;
- le compte et son adresse e-mail ne peuvent plus jamais postuler, jusqu’à ce que vous leviez le bannissement.

Les réservations déjà effectuées se poursuivent ; vous les gérez avec les clients. Le compte reste un compte client et peut toujours louer. La page d’un compte banni affiche une carte **Solde restant** (**Créer une demande de versement pour le solde restant** si elle n’a pas été créée) et une carte **Coordonnées bancaires** : un compte annulé ne peut pas saisir son propre IBAN, c’est donc vous qui y saisissez l’IBAN et le titulaire du compte (stockés chiffrés ; le vendeur reçoit un e-mail avec les quatre derniers chiffres).

### Bannis
L’onglet **Bannis** liste les comptes bannis : compte, e-mail, date, motif, nombre d’avertissements et solde. **Lever le bannissement** permet au compte de postuler de nouveau ; cela ne rétablit ni le rôle vendeur, ni les annonces, ni les conversations, et la levée reste dans l’historique.

### Demandes d’IBAN et commission
**Demandes d’IBAN** liste les modifications d’IBAN demandées par les vendeurs (IBAN actuel masqué, IBAN demandé) ; approuvez ou refusez chacune d’elles. Une ligne indique la date de la dernière modification de l’adresse e-mail du vendeur ; si la demande a changé pendant que vous décidiez, la décision est refusée et vous devez décider de nouveau. L’onglet **Commission** contient le taux global et les paliers de volume : voir [Taux de commission](/docs/vendor/commission-rates).

### Véhicules des vendeurs sur les documents de réservation {#vendor-documents}

Depuis MHM Rentiva Pro 6.8.0 (nécessite MHM Rentiva 6.6.0 ou une version plus récente). Les informations de l’entreprise sur les documents d’une réservation sont celles du site (**Réglages > Gestion des réservations**). Pour un véhicule appartenant à un vendeur, ce n’est que la moitié de la réalité : le site a servi d’intermédiaire pour la location et c’est le vendeur qui loue le véhicule. Ainsi, pour une réservation portant sur le véhicule d’un vendeur :

- **Avis à l’équipe.** Dans l’encadré **Documents** de la réservation, vous voyez « Ce véhicule appartient à un vendeur. Les informations de l’entreprise sur ses documents sont celles du site. »
- **Intitulé.** Le contrat de location et les procès-verbaux de remise et de restitution intitulent votre bloc « Plateforme intermédiaire ».
- **Propriétaire du véhicule.** Les documents ajoutent une ligne **Propriétaire du véhicule** avec les informations du vendeur, relevées au moment où le document est scellé, de sorte que chaque exemplaire (e-mail, impression, export des données personnelles) les contient : le nom du titulaire du compte (le nom public s’il n’y en a pas), la ville, et le centre des impôts avec un numéro fiscal à 10 chiffres. Un numéro à 11 chiffres est un numéro d’identification personnel et n’est jamais imprimé. Chaque élément occupe une ligne de texte brut, de 120 caractères au maximum.

Ces informations proviennent du profil du vendeur et relèvent de sa propre déclaration ; le site ne les vérifie pas. Le nom du titulaire du compte est un champ de versement : si un vendeur y a saisi le nom d’une autre personne, c’est ce nom qui est imprimé. Vérifiez les informations du profil du vendeur avant de remettre les documents d’un nouveau vendeur. Cela fonctionne même lorsque la licence Pro a expiré, de sorte que le véhicule d’un vendeur n’apparaît jamais comme un véhicule loué par le site lui-même. Un site sans vendeurs ne constate aucun changement. Voir [Documents de location](../03-features-usage/rental-documents.md).

### Écrans associés
- **MHM Rentiva > Demandes de versement** : approbation et refus des versements, voir [Demandes de versement](/docs/vendor/payout-requests).
- **MHM Rentiva > Signalements des vendeurs** : ce que les vendeurs signalent ou contestent, voir [Signalements des vendeurs](../03-features-usage/vendor-reports.md).
- **MHM Rentiva > Réglages > Place de marché des vendeurs** : versements (**Geler tous les versements aux vendeurs**, **Montant minimal de versement**), règles des annonces et des retraits, pondération du score de fiabilité, **Frais d’annonce**, **Contrat vendeur** et **Relevé de versement**.

:::note Clé de chiffrement des IBAN et des pièces d’identité
Les IBAN et les pièces d’identité sont stockés chiffrés. Pour une protection optimale, ajoutez votre propre clé dans `wp-config.php`. Tant qu’aucune n’est définie, la page Gestion des vendeurs affiche un avis avec une ligne prête à l’emploi ; copiez cette ligne une seule fois dans `wp-config.php` au-dessus de « C’est tout, ne touchez pas à ce qui suit ! ». Ne la supprimez pas ensuite : les données enregistrées avec elle ne peuvent pas être lues sans elle, et une clé différente ou absente les rend illisibles. Déplacez cette ligne avec les clés WordPress lorsque vous migrez le site. **Compris, ne plus afficher** masque l’avis pour vous ; la recommandation reste disponible sous **Outils > Santé du site**. Voir [Sécurité et confidentialité](/docs/vendor/security-privacy).
:::

---

## 🚐 5. Gestion des lieux et itinéraires de transfert des vendeurs (v4.23.0)

Les vendeurs peuvent sélectionner des lieux et des itinéraires pour les services de transfert.

### Filtrage par ville
Dans le formulaire de véhicule du vendeur (`[rentiva_vehicle_submit]`), seuls les **lieux** et **itinéraires** situés dans la ville du profil du vendeur sont proposés. La ville du vendeur provient de **Mon profil**, et le serveur limite également la ville, le lieu et l’itinéraire d’une annonce à celle-ci.

### Tarification par itinéraire
- Le vendeur sélectionne les itinéraires qu’il souhaite desservir.
- Pour chaque itinéraire, il saisit son propre prix dans les limites minimale et maximale que vous avez définies.
- Les informations de capacité (passagers, bagages) sont définies au niveau du véhicule.

### Vue administrateur
Sur l’écran de modification du véhicule, la ville du vendeur ainsi que les lieux et itinéraires qu’il a sélectionnés sont affichés.

---

## 🔄 Gestion du cycle de vie des véhicules (v4.24.0) {#-vehicle-lifecycle-management-v4240}

| Fonctionnalité | Détail |
|---------|-------|
| **États** | Actif / En pause / Retiré / Expiré / En attente de relecture |
| **Durée de l’annonce** | Définie sous **Réglages > Place de marché des vendeurs > Réglages des annonces et de la durée**, renouvelable par le vendeur |
| **Pénalité de retrait** | Progressive : 1er, 2e et 3e retrait ou suivants sur une période glissante, en pourcentage du chiffre d’affaires mensuel moyen du vendeur (par défaut 10 %, 25 %, 50 %), sous **Réglages des pénalités de retrait** |
| **Score de fiabilité** | Note de performance de 0 à 100 |
| **Mise en pause** | Limitée par mois et par pause ; coûte des points de confiance, pas d’argent |
| **Délai d’attente** | Après un retrait, le vendeur doit attendre avant de republier ; une annonce republiée est de nouveau examinée |

Le vendeur voit tout cela dans **Mes annonces** et **Score de confiance**, comme décrit ci-dessus.

---

## 💰 Système d’annonces payantes (v4.24.1) {#-paid-listing-system-v4241}

Les vendeurs peuvent être tenus de payer via WooCommerce pour publier une annonce de véhicule. Vous pouvez activer ou désactiver cette option.

### Réglages administrateur (Réglages → Place de marché des vendeurs → Frais d’annonce)

| Réglage | Type | Valeur par défaut | Description |
|------|-----|-----------|----------|
| Activer les frais d’annonce | Case à cocher | Désactivé | Active ou désactive le système d’annonces payantes |
| Modèle de frais | Liste déroulante | Unique | `one_time` ou `per_period` (à chaque période d’annonce) |
| Montant des frais d’annonce | Nombre | 0 | Montant des frais dans la devise de la boutique |

### Processus de paiement

```mermaid
graph TD
    A[Vendor: Add / Renew / Relist Vehicle] --> B{Listing Fee Enabled?}
    B -- No --> C[Existing free flow]
    B -- Yes --> D[Vehicle saved as draft]
    D --> E[Listing fee product added to WC cart]
    E --> F[Redirect to WC checkout]
    F --> G{Payment completed?}
    G -- Yes --> H[Vehicle: Pending Review / Renewed]
    G -- No --> I[Vehicle remains draft, vendor can retry]
```

Dans l’espace, une annonce non payée affiche **En attente de paiement** avec un bouton **Finaliser le paiement**, et la liste **À faire** de la Vue d’ensemble le rappelle au vendeur.

### Points de déclenchement

| Action | Processus gratuit | Processus payant |
|-------|---------------|-------------|
| **Nouveau véhicule** | Formulaire → En attente de relecture | Formulaire → Brouillon → Paiement WC → En attente de relecture |
| **Renouvellement** (expiré) | AJAX → Renouvellement du cycle de vie | AJAX → Paiement WC → Renouvellement du cycle de vie |
| **Republier** (retiré) | AJAX → Republication du cycle de vie | AJAX → Paiement WC → Republication du cycle de vie |

### Produit WooCommerce

- **Type :** `WC_Product_Simple` (virtuel, masqué)
- **UGS :** `mhm-rentiva-listing-fee`
- **Visibilité :** masqué dans la boutique (n’apparaît pas dans la boutique ni dans les résultats de recherche)
- **Prix :** lu dynamiquement depuis les réglages administrateur
- **Métadonnées du panier :** `_mhmrentiva_listing_vehicle_id`, `_mhmrentiva_listing_action` (new/renew/relist)
- **Création automatique :** créé automatiquement lors de la première activation de la fonctionnalité

### Règle des droits acquis

- Les véhicules actifs existants ne sont pas concernés lorsque la fonctionnalité est activée
- Un paiement de renouvellement est requis à l’expiration de la durée de l’annonce
- Aucuns frais rétroactifs ne sont appliqués

### Lien avec la commission

Les frais d’annonce et la commission sont **indépendants l’un de l’autre :**
- Le vendeur paie les frais d’annonce (à l’avance, par annonce)
- Le vendeur paie la commission (pourcentage, par réservation)
- Il n’existe ni remise ni compensation entre les deux

### Classe technique

**`ListingFeeManager`** (`src/Admin/Vehicle/ListingFeeManager.php`) :
- `is_enabled()` — Vérifie si la fonctionnalité est active
- `requires_payment(string $action)` — Détermine si un paiement est requis pour l’action donnée
- `get_or_create_product()` — Crée le produit WC ou renvoie celui qui existe
- `add_to_cart(int $vehicle_id, string $action)` — Ajoute au panier et renvoie l’URL de paiement
- `on_order_completed()` — Publie le véhicule lorsque la commande est terminée

---

## 💵 Commission et solde {#commission-and-the-remainder}

Ces règles s’appliquent aux véhicules appartenant à un vendeur. Les véhicules propres au site suivent le réglage **Solde restant** de Lite et n’enregistrent aucune commission.

- **Le solde est toujours payé en ligne.** Pour le véhicule d’un vendeur, le client paie le reste d’une réservation avec acompte via un lien de paiement avant la fin de l’annulation gratuite. Le réglage **Réglages > Réservation > Solde restant** de Lite ne s’applique qu’aux véhicules propres au site. Un transfert d’un vendeur réservé trop tard pour percevoir un acompte est payé intégralement. Un solde impayé à l’échéance annule la réservation sans remboursement, comme le décrit Lite.
- **La commission est enregistrée pour chaque commande payée d’une réservation :** l’acompte, le solde et toute modification de prix, chacun sous forme de crédit distinct, au moment où la commande passe à **En cours**. Le paiement à la livraison est enregistré lorsque la commande est **Terminée** ; si vous repassez une telle commande de Terminée à **En cours**, sa commission est mise en attente (le paiement est considéré comme non encore perçu) et une note de commande indique de ne la libérer qu’une fois le paiement reçu. Terminer de nouveau la commande la libère.
- **Si une commande cesse d’être payée** (annulée, en attente, en attente de paiement ou échouée) sans remboursement intégral, sa commission est **mise en attente** : elle sort du solde du vendeur, des montants en attente et des versements, et apparaît comme **En attente** dans les mouvements du compte du vendeur. Un avis administrateur indique la commande et propose **Libérer la commission**, **Rembourser la commande** (dans WooCommerce) ou **Ouvrir la commande**. Un remboursement intégral lève automatiquement la mise en attente. Une réservation payée en ligne avec d’autres articles dans une même commande ne peut pas être créditée ; l’avis propose alors **Clôturer sans commission**.
- **Une réservation pour laquelle de l’argent a été engagé ne peut pas être déplacée entre les véhicules du site et ceux d’un vendeur, ni vers le véhicule d’un autre vendeur.** Elle peut être déplacée vers d’autres véhicules du même vendeur, et conserve ses conditions.
- **La commission est enregistrée pendant que la licence est expirée.** Tant que Pro est actif, les crédits, remboursements et mises en attente sont enregistrés même lorsque la licence a expiré ou est en cours de renouvellement, de sorte que les gains d’un vendeur sont complets lorsque la licence est rétablie. Les versements (demandes de versement, relevés, compensation des soldes, espace vendeur) nécessitent toujours la licence. Le véhicule d’un vendeur continue d’encaisser le solde en ligne. Les commandes payées pendant que Pro est désactivé ne sont pas enregistrées.

Voir [Versements et grand livre](/docs/vendor/payouts-ledger) et [Taux de commission](/docs/vendor/commission-rates) pour les chiffres.

---

## 🔗 Mon compte WooCommerce — onglet Espace vendeur {#my-account-vendor-panel-tab}

Un vendeur voit un onglet **Espace vendeur** dans Mon compte ; il ouvre la page de l’espace vendeur. Tous les autres utilisateurs voient **Devenir vendeur** (la candidature), et un candidat voit **Ma candidature de vendeur**. L’ancienne adresse de l’espace vendeur dans Mon compte redirige vers la page de l’espace.

---

## Résumé de la section
- Vous gérez les candidatures, les vendeurs, les modifications d’IBAN, la commission et les bannissements sur un seul écran, **MHM Rentiva > Gestion des vendeurs**.
- Les vendeurs travaillent dans l’espace vendeur : vue d’ensemble, annonces, réservations, revenus et versements, avis, score de confiance, messages et profil.
- Les avertissements, la suspension et **Annuler et bannir** sont vos outils contre les infractions aux règles ; le vendeur voit les avertissements dans son espace.
- La commission est enregistrée par commande payée et mise en attente lorsqu’une commande cesse d’être payée.
- Les documents du véhicule d’un vendeur désignent le site comme plateforme intermédiaire et impriment le vendeur comme propriétaire du véhicule.

## Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Les documents de réservation du véhicule d’un vendeur désignent le site comme plateforme intermédiaire et impriment les informations du vendeur en tant que propriétaire du véhicule. |
| 03.12.2026 | Pro 6.7.2 | Commission enregistrée pendant que la licence est expirée ; paiement à la livraison repassé à En cours mis en attente ; une réservation payée reste chez son vendeur ; commission en attente libérée 7 jours après le paiement. |
| 02.12.2026 | Pro 6.7.1 | L’approbation attribue l’adresse du profil ; le rôle vendeur est conservé à l’enregistrement du profil ; colonne État et heure du contrat localisées. |
| 01.12.2026 | Pro 6.7.0 | Espace vendeur reconstruit (vue d’ensemble, annonces, réservations, revenus et versements, score de confiance, messages, profil), avertissements du site, Annuler et bannir et onglet Bannis, règles de suspension/réactivation, solde toujours en ligne pour les véhicules des vendeurs, commission mise en attente. |
| 07.05.2026 | 4.43.0 | Action de levée de suspension. |
| 06.05.2026 | 4.40.0 | Écran Gestion des vendeurs monopage en React. |
| 01.04.2026 | 4.24.1 | Système d’annonces payantes, affichage du temps restant, lien dans le menu Mon compte. |
| 29.03.2026 | 4.24.0 | Système de cycle de vie des véhicules. |
| 26.03.2026 | 4.23.0 | Gestion des lieux et itinéraires de transfert des vendeurs et tarification par itinéraire. |
| 19.03.2026 | 4.21.2 | Rôles, contrôle de la propriété et informations d’intégration. |

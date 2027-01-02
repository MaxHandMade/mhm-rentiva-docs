---
id: payments
title: "Configuration des paiements"
sidebar_label: "Réglages de paiement"
sidebar_position: 4
slug: /core-configuration/payments
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentation](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva fonde ses opérations financières sur **WooCommerce**, la plateforme de commerce électronique la plus populaire au monde. Vous pouvez ainsi utiliser des centaines de passerelles de paiement (Stripe, PayPal, iyzico, etc.) sans aucun développement supplémentaire.

---

## 💳 Scénarios de flux de paiement

Le système gère les paiements par deux canaux principaux :

### 1. Paiements côté front-end (client)
Toutes les transactions de location effectuées par les clients sur votre site passent par le panier **WooCommerce**.
- **Processus :** le client sélectionne un véhicule > définit les dates > clique sur « Louer maintenant » > le produit est ajouté au panier > les données de carte sont saisies sur la page de paiement.
- **Remarque essentielle :** lorsque le client termine le paiement, la commande WooCommerce passe à « En cours » ou « Terminée » ; la réservation MHM Rentiva passe alors automatiquement à « Confirmée ».
- **Invités :** un visiteur non connecté peut réserver sans compte. Le formulaire de réservation ne demande rien de plus ; le nom, l’e-mail et le téléphone figurant dans les informations de facturation de la page de paiement sont enregistrés sur la réservation.

### 2. Apparence des pages panier et paiement

Les pages panier et paiement affichent les étapes de réservation et un récapitulatif de la location (véhicule, dates, détail du prix) au-dessus du formulaire WooCommerce. Les montants sont libellés selon ce que paie le client :

| Emplacement | Libellé | Signification |
| :--- | :--- | :--- |
| Page panier et page de paiement | **À payer maintenant** | Le montant débité maintenant (l’acompte ou le prix total ; 0 pour une [demande de location](#pay-at-pickup)). |
| Récapitulatif de la réservation | **À régler à la prise en charge** | Le solde restant payé lors de la remise du véhicule. Lorsque le solde restant est payé en ligne, cette ligne indique à la place, par exemple, **En ligne avant le 24 décembre 2026 10:00**. |
| Page de remerciement | **Acompte payé** / **Acompte à envoyer** | La ligne de l’acompte reflète l’état du paiement : paiement reçu, ou virement bancaire encore à envoyer. |

Lorsque le panier contient une location ainsi que d’autres produits, les options de paiement de la page de paiement utilisent la couleur d’accentuation de la carte d’acompte. Développeurs de thèmes : dans ce cas, les jetons d’accentuation `--rvs-*` sont déclarés sur `#payment` ; un thème les lit donc sur `#payment` ou sur un élément situé en dessous.

### 3. Page panier classique

Lorsque le panier contient une location, MHM Rentiva affiche les pages panier et paiement **classiques** de WooCommerce, même si vos pages utilisent le bloc Panier ou Validation de commande, afin que les étapes de réservation, l’acompte et le solde restant soient affichés. Un panier ne contenant que des produits de la boutique conserve le bloc Panier, et une commande sans réservation utilise toujours le bloc Validation de commande.

- **Réglage :** MHM Rentiva > Réglages > onglet Paiement > **Page panier classique** (activé par défaut). Désactivez-le uniquement si vous avez personnalisé le bloc Panier lui-même.
- Le panier classique reste en place jusqu’à ce que ce panier soit vidé.
- Si votre page panier ou de validation de commande utilise un bloc, un administrateur voit une notification l’expliquant sur les écrans MHM Rentiva et sur la page Extensions. Cliquez sur **Compris, ne plus afficher** pour la masquer ; ce choix est enregistré pour chaque administrateur.
- Lorsque le réglage est désactivé, le bloc Validation de commande peut toujours lister tous les moyens de paiement pour une location, mais un moyen non autorisé pour les locations (voir ci-dessous) est refusé lorsqu’il est choisi.

### 4. Le paiement à la livraison n’est pas proposé pour les locations

Le moyen **Paiement à la livraison** de WooCommerce n’est jamais proposé pour une location : un acompte payé à la porte n’est pas un acompte, et le reste est de toute façon payé à la prise en charge. Cela s’applique à tout panier contenant une réservation, y compris un panier mixte (une commande n’a qu’un seul moyen de paiement). Votre propre réglage de paiement à la livraison n’est pas modifié ; les commandes contenant uniquement des produits de la boutique le conservent donc.

- Si le paiement à la livraison est le seul moyen activé, le client voit : « Le paiement à la livraison n’est pas proposé pour les locations, et aucun autre moyen de paiement n’est encore configuré. Veuillez nous contacter pour finaliser votre réservation. » Activez un autre moyen (carte, virement bancaire) dans WooCommerce > Réglages > Paiements.
- Si ce moyen est malgré tout choisi (par exemple dans le bloc Validation de commande avec le réglage du panier classique désactivé), il est refusé avec le message « Le paiement à la livraison n’est pas disponible pour une réservation. Veuillez choisir un autre moyen de paiement. » et aucune réservation n’est créée.

### 5. Proposition de compte aux invités

Tant qu’une location se trouve dans le panier, un invité voit la case « Créer un compte ? » de WooCommerce sur la page de paiement, même si le réglage de votre boutique pour la création de compte lors de la commande est désactivé. Ce réglage de la boutique n’est pas modifié et les autres paniers le respectent. Un invité qui crée un compte voit la réservation dans **Mon compte** ; un invité qui n’en crée pas n’a pas de page Mon compte : il voit donc la réservation sur la page de remerciement et dans les e-mails.

### 6. Nouvelle sélection du même véhicule

Si le même véhicule est de nouveau envoyé au panier avec des dates qui se chevauchent (par exemple lorsque le client clique sur le bouton Retour du navigateur puis de nouveau sur « Louer maintenant »), le nouveau choix **remplace** la ligne précédente au lieu de s’y ajouter. Le client voit : « Votre panier contenait déjà “Véhicule” pour des dates qui se chevauchent. Il contient désormais votre dernier choix (date - date). » Le montant n’est pas doublé. Un véhicule différent ou des dates consécutives (une location restituée au moment où la suivante est prise en charge) restent des lignes distinctes.

Si un panier contient malgré tout deux fois le même véhicule pour des dates qui se chevauchent, la page de paiement n’en attribue pas la faute à un autre client ; elle indique : « Votre panier contient “Véhicule” plusieurs fois pour des dates qui se chevauchent. Supprimez la ligne en trop pour continuer. »

Lorsque deux clients se disputent les mêmes dates, celui qui perd voit un seul message indiquant que le véhicule n’est plus disponible pour ces dates. Sur la page panier, la ligne est supprimée et ce motif est affiché.

### 7. Paiements côté back-end (administration) et hors ligne
Utilisés pour les réservations créées manuellement depuis le panneau d’administration.
- **Encaissement en espèces :** si vous encaissez des espèces lors de la remise du véhicule, vous pouvez l’indiquer comme « Paiement hors ligne » depuis les détails de la réservation.
- **Virement bancaire :** fonctionne de manière intégrée avec le moyen « BACS » (virement bancaire) de WooCommerce. Après une commande par virement, la page de remerciement affiche une carte **Votre virement** avec le numéro de commande comme référence, le montant à envoyer (le total de la commande tel que WooCommerce le facture, taxes, codes promo et frais inclus) et le montant à régler à la prise en charge. Un client connecté téléverse le justificatif de virement depuis la réservation dans Mon compte (**Téléverser le justificatif**) ; il est demandé à un invité d’envoyer le justificatif par e-mail, avec le numéro de commande, à l’adresse e-mail de la boutique. La réservation est confirmée dès que vous approuvez le paiement.
  - **Date limite de paiement :** tant que **Activer l’annulation automatique** est activé (Réglages > Réservation), la carte affiche également **À envoyer avant** avec l’heure (l’heure de réservation plus le **Délai de paiement (minutes)**) et la phrase « Si le paiement n’est pas approuvé d’ici là, la réservation est annulée automatiquement. » L’e-mail de réservation du client se termine par le même avis, avec la date et l’heure (« Envoyez votre virement avant : … ») ; il est ajouté même si vous avez modifié le corps de l’e-mail, ainsi que lorsque vous renvoyez l’e-mail depuis l’écran de la réservation. Il n’est pas affiché pour un virement du solde restant, lorsque l’annulation automatique est désactivée, ni pour une réservation qui n’est pas annulée automatiquement (par exemple une réservation saisie manuellement comme hors ligne, ou en attente d’une vérification de remboursement).
  - **Vos coordonnées bancaires (depuis la version 6.10.0) :** l’e-mail de confirmation et la réservation dans Mon compte affichent aussi vos comptes bancaires, la référence et le montant à envoyer, pour le premier paiement et pour le solde restant.
  - **Fichier du justificatif :** JPG, PNG ou PDF, jusqu’à 5 Mo (ou la limite de téléversement du serveur, si elle est inférieure). Un fichier plus volumineux est refusé avec le message « Le justificatif est trop volumineux. La taille maximale est de 5 Mo. »
- **Commandes impayées :** une commande sans réservation associée (par exemple une page de paiement interrompue) ne peut pas être payée ; aucun argent ne peut donc arriver sans réservation.

![Carte de virement bancaire sur la page de remerciement](/img/docs/screens/thankyou-transfer-send-by.webp)

*Page de remerciement : coordonnées bancaires et carte de virement avec « À envoyer avant »*

### 8. Réservation sur une seule page {#one-page-booking}

Depuis la version 6.10.0. Avec **Réservation sur une seule page** sous **MHM Rentiva > Réglages > onglet Paiement**, le bouton **Réserver** d’une voiture avec des dates mène directement à la page de commande. Le client y choisit les dates et les options, accepte le contrat de location, saisit ses informations et paie. Il n’y a pas d’étape de réservation séparée.

- Elle est **activée lors d’une première installation et désactivée sur un site qui utilise déjà MHM Rentiva**, jusqu’à ce que vous l’activiez.
- Le panier contient alors une seule location à la fois.
- Les locations payées à la prise en charge, les transferts et les paniers contenant d’autres produits conservent les deux étapes.

---

## 💰 Système d’acompte

MHM Rentiva dispose d’une logique d’acompte (paiement initial) avancée.
- **Configuration :** définissez l’acompte par véhicule, ou pour tout le site dans MHM Rentiva > Réglages > onglet Paiement : **Type de paiement de la location** (*Paiement intégral obligatoire*, *Acompte (pourcentage)* ou [*Paiement à la prise en charge*](#pay-at-pickup)) et **Taux d’acompte (%)**. Un véhicule disposant de son propre taux d’acompte utilise ce taux à la place. L’acompte par défaut pour tout le site est de 10 %.
- **Fonctionnement :** si le coût total de location du véhicule est de 1000 et que l’acompte est fixé à 20 %, seuls 200 figurent dans le panier WooCommerce. Les 800 restants apparaissent comme **À régler à la prise en charge**, ou comme **En ligne avant le 24 décembre 2026 10:00** lorsque le solde restant est payé en ligne (voir ci-dessous).
- **Les deux parties correspondent toujours au total.** Le solde restant est le total moins l’acompte ; une réservation avec acompte ne coûte donc jamais un centime de plus que son total.

:::tip Note pour les développeurs
La classe `DepositCalculator::calculate_deposit()` est utilisée pour les calculs d’acompte. Cette classe prend également en compte les services supplémentaires et les taxes.
:::

---

## ⏰ Solde restant : à la prise en charge ou en ligne {#remaining-payment}

Pour une réservation avec acompte, **Solde restant** détermine la manière dont le reste est encaissé. Définissez-le dans **MHM Rentiva > Réglages > Gestion des réservations**, section **Réglages de gestion du temps**.

| Option | Ce qui se passe |
| :--- | :--- |
| **À la prise en charge** (par défaut) | Le client paie le solde restant lors de la remise du véhicule. C’est ainsi que MHM Rentiva a toujours fonctionné. |
| **En ligne, avant la fin de la période d’annulation gratuite** | Le client paie le solde restant sur votre site, via un lien de paiement, avant la fin de l’annulation gratuite. S’il n’est pas payé d’ici là, la réservation est annulée et l’acompte n’est pas remboursé. |

La période d’annulation gratuite correspond au **Délai d’annulation (heures)** de la même section. La date limite de paiement se situe ce nombre d’heures avant la prise en charge.

Lorsque vous enregistrez le réglage sur **En ligne**, une notification liste ce qu’il modifie : vous ne pouvez plus marquer un solde restant comme payé en espèces pour vos propres véhicules (il est payé via un lien de paiement), les réservations manuelles sur ces véhicules sont créées en totalité avec un lien de paiement au lieu d’un paiement hors ligne, et l’option d’acompte n’est pas proposée lorsque la prise en charge a lieu dans moins que la période d’annulation plus 24 heures.

:::info Les réservations existantes ne changent pas
Une réservation enregistre ses conditions de solde restant au moment où elle est effectuée : la politique, les heures d’annulation gratuite et la date limite. Modifier le réglage ultérieurement n’affecte pas les réservations existantes. Les réservations effectuées avant la version 6.5.0 sont payées à la prise en charge, comme auparavant. Aucune opération sur la base de données n’est exécutée lors de la mise à jour.
:::

### Ce que voit le client

- **Page du véhicule :** la ligne d’acompte indique « Payé lors de la réservation ; le reste en ligne avant la fin de la période d’annulation gratuite. »
- **Page panier et page de paiement :** la ligne qui indiquait **À régler à la prise en charge** indique, par exemple, **En ligne avant le 24 décembre 2026 10:00**, avec une phrase en dessous : « Si le reste n’est pas payé avant le 24 décembre 2026 10:00, la réservation est annulée et l’acompte n’est pas remboursé. » Le récapitulatif de la réservation, la carte de virement bancaire et l’e-mail de confirmation utilisent la même formulation.
- **Mon compte :** la réservation indique la date limite de paiement et un bouton **Payer le solde restant**. Celui-ci ouvre une commande WooCommerce pour le montant dû, payable avec n’importe quel moyen de paiement actif sur votre site.
- **E-mail :** un rappel indiquant le montant et le lien de paiement est envoyé 24 heures avant la date limite.

Un acompte n’est proposé que s’il reste du temps pour payer le reste : lorsque la prise en charge a lieu dans moins que les heures d’annulation gratuite plus 24 heures, le client paie le montant total.

![Carte de réservation de la page du véhicule avec le reste en ligne](/img/docs/screens/booking-card-remaining-online.webp)

*Page du véhicule : la carte de réservation avec l’acompte et « En ligne avant … » pour le reste*

![Validation de commande avec le reste en ligne](/img/docs/screens/checkout-remaining-online.webp)

*Validation de commande : le récapitulatif de la réservation avec l’acompte, le reste et sa date limite*

![Détail de la réservation dans Mon compte avec Payer le solde restant](/img/docs/screens/account-booking-remaining.webp)

*Mon compte > détail de la réservation : progression, date limite du reste et « Payer le solde restant »*

### Ce que vous pouvez faire en tant qu’administrateur

Sur l’écran de modification de la réservation, dans la boîte **Gestion des paiements** :

- **Envoyer le lien de paiement** envoie au client par e-mail le lien du solde restant, à tout moment.
- **Annuler sans remboursement** apparaît dès que le délai du client a expiré et que le solde restant est toujours impayé. Saisissez le motif (il est obligatoire et figure dans l’historique de la réservation) et confirmez. Le client n’est pas remboursé et reçoit le même e-mail que pour l’annulation automatique.
- **Marquer le paiement comme reçu**, **Traiter le solde restant** et le téléversement du justificatif par le client ne sont pas proposés pour ces réservations, car chaque paiement passe par une commande WooCommerce. L’approbation d’un justificatif de virement bancaire n’est pas non plus proposée.

MHM Rentiva affiche également des notifications sur sa liste des réservations et son tableau de bord pour les cas qui nécessitent votre intervention : une dette impayée après la remise du véhicule, une mise en attente expirée sans paiement, un paiement arrivé après l’annulation, un virement bancaire toujours en attente après la date limite, et une réservation saisie manuellement que personne n’a payée. Chacune renvoie vers les réservations concernées.

### Ce qui se passe à la date limite

- Une réservation dont le solde restant est encore dû est **annulée sans remboursement**, et uniquement avant la prise en charge. Ce que le client a payé est conservé, et le client reçoit l’e-mail d’annulation.
- **Un virement bancaire en attente reporte l’annulation.** Une commande en attente dans WooCommerce avec le statut **En attente** (un virement que vous n’avez pas encore confirmé) n’est pas annulée à votre place : confirmez le virement ou utilisez **Annuler sans remboursement**. Une commande seulement **En attente** de paiement ne la reporte pas.
- Une réservation **n’est pas annulée par le système** lorsqu’elle a été modifiée sans demande du client (vous avez déplacé la prise en charge, recalculé son prix ou l’avez rouverte après une annulation). Le client est prévenu par e-mail et dispose d’au moins 24 heures pour payer ou annuler gratuitement. Ensuite, la décision vous appartient.
- Une réservation dont les paiements ne peuvent pas être distingués (une commande contenant aussi d’autres articles, des paiements dans plusieurs devises ou des enregistrements qui ne concordent pas) est mise de côté pour vous au lieu d’être annulée, et aucun remboursement n’est effectué automatiquement. Réglez-la dans WooCommerce.
- **Un paiement arrivé après l’annulation n’est pas appliqué** et ne rouvre pas la réservation. Vous voyez un avertissement sur la réservation avec **Rembourser ce paiement** et **Rouvrir la réservation**, et le client est informé par e-mail que le paiement est en cours d’examen.

### Payée séparément

Une réservation dont le solde restant est payé en ligne est payée séparément :

- Elle ne peut pas être ajoutée à un panier contenant d’autres articles, et rien d’autre ne peut être ajouté à côté. Le client voit : « Cette réservation est payée séparément. Finalisez ou supprimez d’abord les autres articles de votre panier, puis ajoutez de nouveau cette réservation. »
- **Les codes promo ne peuvent pas être utilisés** avec elle pour le moment : « Les codes promo ne peuvent pas être utilisés avec une réservation dont le reste est payé en ligne avant une date limite. »

### E-mails

Quatre e-mails destinés au client font partie de ce flux. Chacun dispose de son propre interrupteur **Activé** dans **MHM Rentiva > Réglages > Modèles de notification** (leur texte n’y est pas modifiable) : **Rappel du solde restant (client)**, **Annulée : solde restant non reçu (client)**, **Réservation modifiée : solde restant (client)** et **Paiement reçu après l’annulation (client)**. L’e-mail contenant le lien de paiement, **Lien de paiement du solde restant (client)**, est envoyé lorsque vous cliquez sur **Envoyer le lien de paiement**. Voir [Modèles de notification](./notification-templates.md).

:::info MHM Rentiva Pro
Avec MHM Rentiva Pro 6.7.0, le véhicule d’un vendeur encaisse toujours le solde restant en ligne, quel que soit ce réglage. Consultez les pages consacrées aux vendeurs pour savoir ce que voient les vendeurs et leurs clients.
:::

---

## 🤝 Paiement à la prise en charge : aucun paiement sur le site {#pay-at-pickup}

Depuis la version 6.9.0. Si vous encaissez la totalité du montant lors de la remise du véhicule, choisissez **Paiement à la prise en charge**. Le site ne demande alors ni carte, ni virement bancaire, ni acompte. Le visiteur envoie une **demande de location**, vous l’approuvez ou la refusez, et la réservation est définitive dès que vous l’approuvez. Ce réglage est désactivé par défaut.

:::warning Avant de l’activer
- **Utilisateurs de MHM Rentiva Pro : mettez d’abord Pro à jour vers sa dernière version**, puis activez ce réglage. Une version plus ancienne de Pro compte comme chiffre d’affaires des demandes que personne n’a payées.
- Consultez le chiffre d’affaires dans **les rapports propres à MHM Rentiva**. WooCommerce Analytics compte aussi les demandes qui ne sont pas encore payées.
:::

### Activation

1. Rendez-vous dans **MHM Rentiva > Réglages > onglet Paiement** et définissez **Type de paiement de la location** sur **Paiement à la prise en charge**.
2. Définissez **Délai pour approuver une demande (heures)** : 24 par défaut, de 1 à 720. Une demande que vous n’approuvez pas dans ce délai est annulée, le véhicule peut de nouveau être loué et le client reçoit un e-mail. Si la prise en charge a lieu plus tôt, le délai prend fin à la prise en charge.
3. Enregistrez. Si l’écran indique que votre page de validation de commande est manquante, cliquez sur **Créer la page de validation de commande**. S’il indique que la page n’est pas publiée, ouvrez-la avec **Modifier la page** et publiez-la. Sans cette page, les visiteurs ne peuvent pas envoyer de demande.

Un second avertissement apparaît lorsque certains des trois e-mails client liés à une demande sont désactivés, car les clients n’auraient alors pas de nouvelles de votre part.

![Paiement à la prise en charge dans les réglages de paiement](/img/docs/screens/pickup-settings-en.webp)

*Réglages > onglet Paiement avec « Paiement à la prise en charge »*

Tant que ce réglage est actif, les taux d’acompte des véhicules individuels, le réglage **Solde restant** et l’**Avis de prépaiement** ne sont pas utilisés pour vos propres véhicules. Rien n’est supprimé : ils fonctionnent de nouveau lorsque vous choisissez un autre type de paiement.

### Champ d’application

Il s’applique aux locations de **vos propres véhicules**. Les éléments suivants sont payés comme auparavant, quel que soit votre choix ici :

- les véhicules des vendeurs (Pro),
- les transferts,
- les autres produits de votre boutique.

Ils ne peuvent pas partager un panier avec une demande de location. Le client est invité à envoyer ou supprimer d’abord la demande.

### Ce que voit le visiteur

- **Page de validation de commande :** le véhicule, les dates et le prix, les coordonnées du client, et la boîte **Paiement à la prise en charge** à la place des moyens de paiement. **À payer maintenant** vaut 0 et la totalité du montant est **À régler à la prise en charge**. Le bouton indique **Envoyer la demande de location**.
- **Page de remerciement :** « Nous avons reçu votre demande », avec le numéro de la demande, les dates et l’heure limite à laquelle vous répondez.
- **Mon compte :** la réservation est **En attente**, avec **À régler à la prise en charge** sous le montant. Il n’y a pas de bouton de paiement.
- **Plusieurs véhicules** peuvent être demandés en une seule demande. Chacun constitue sa propre réservation : vous approuvez, refusez et marquez le paiement de chacun séparément.

![Validation de commande d’une demande de location](/img/docs/screens/pickup-checkout-en.webp)

*Page de validation de commande : la demande est envoyée sans paiement*

### Répondre à une demande

Une demande attend dans la liste des réservations avec le statut **En attente**, avec l’heure limite de réponse sous son statut. Utilisez **Approuver** ou **Refuser** dans la ligne, ou **Approuver la demande** et **Refuser la demande** dans la boîte **Gestion des paiements** de la réservation.

- **Approuver** confirme la réservation. Si les dates ont été prises entre-temps, l’approbation est refusée avec le motif : déplacez d’abord la réservation vers d’autres dates ou un autre véhicule.
- **Refuser** annule la réservation. Le véhicule peut de nouveau être loué.
- **Pas de réponse dans le délai :** la demande est annulée d’elle-même. Cela fonctionne aussi lorsque **Activer l’annulation automatique** est désactivé.

Le client reçoit un e-mail pour chacun de ces cas. Les textes se trouvent dans [Modèles de notification](./notification-templates.md).

![Boîte Gestion des paiements d’une demande](/img/docs/screens/pickup-box-en.webp)

*Écran de modification de la réservation : la demande attend votre réponse*

### Marquer le paiement

Encaissez le montant lors de la remise du véhicule, puis cliquez sur **Marquer le paiement comme reçu** dans la boîte **Gestion des paiements**. À partir de ce moment, la réservation compte dans le chiffre d’affaires.

- Une réservation approuvée **n’est pas annulée parce qu’elle est impayée**. Une fois l’heure de prise en charge passée, la liste et la boîte indiquent **Paiement non marqué** jusqu’à ce que vous le marquiez.
- **Marqué par erreur ?** Cliquez sur **Retirer la marque de paiement**. Le statut de la réservation ne change pas et elle sort du chiffre d’affaires. C’est possible tant qu’aucun remboursement n’est enregistré.
- Le prix d’une réservation payée ne peut pas être modifié. Retirez d’abord la marque.
- **Un remboursement est remis en main propre.** Vous l’enregistrez sur la réservation ; aucun argent n’est déplacé automatiquement, car le site n’en a jamais encaissé.

### Protection contre les fausses demandes

Envoyer une demande ne coûte rien et bloque le véhicule jusqu’à votre réponse ; une limite s’applique donc aux demandes restées sans réponse :

- 5 pour la même adresse e-mail ou le même compte, 10 pour la même adresse IP,
- 10 véhicules par demande.

Les demandes expirées sans réponse au cours des 7 derniers jours sont également comptées. Si des demandes ont été refusées en raison de la limite au cours des 7 derniers jours, leur nombre est affiché sous le réglage.

Cela freine les abus, mais ne constitue pas une protection complète. Pour aller plus loin, désactivez la commande en tant qu’invité dans **WooCommerce > Réglages > Comptes et confidentialité**.

:::note Sites derrière un proxy ou un CDN
Si votre site se trouve derrière un proxy tel que Cloudflare, tous les visiteurs peuvent sembler provenir de l’adresse du proxy. Le réseau d’un hôtel ou d’un bureau partage également une seule adresse. Les développeurs peuvent désigner les en-têtes de proxy de confiance avec le filtre `mhmrentiva_trusted_proxy_ip_headers` et modifier les limites avec `mhmrentiva_pickup_request_limits` ; 0 désactive une limite.
:::

### Avant de revenir à une version antérieure

MHM Rentiva 6.8.x ne connaît pas les demandes : il les compterait comme chiffre d’affaires et pourrait annuler celles qui ne sont pas payées. Avant de revenir en arrière, choisissez un autre type de paiement, enregistrez, répondez aux demandes en attente et marquez les paiements que vous avez reçus.

---

## 🧾 Avis de prépaiement lors de la validation de commande

Depuis la version 6.6.0, vous pouvez indiquer au client le montant qu’il accepte de prépayer avant qu’il ne passe la réservation. Cette option est désactivée par défaut ; activez-la et choisissez un texte ou une case à cocher sous **Avis de prépaiement** dans les [Réglages de réservation](./booking-settings.md#-prepayment-notice).

- L’avis se trouve au-dessus du bouton qui confirme la réservation lors de la validation de commande, ainsi que sur la page de paiement d’une réservation payée ultérieurement. Le montant correspond à ce qui est dû maintenant : l’acompte pour une réservation avec acompte, sinon le prix total.
- Il n’est pas affiché lorsque le client paie le solde restant.
- Avec **Le client coche une case**, une réservation ne peut pas être passée tant que la case n’est pas cochée.
- Chaque affichage est enregistré avec la réservation et apparaît dans sa boîte **Documents** (voir [Documents de location](../03-features-usage/rental-documents.md)). Si votre thème retire l’avis de la page, l’enregistrement indique « non vérifié ».
- La validation de commande reste sur la page classique lorsqu’une location se trouve dans le panier ; l’avis y apparaît donc. Un paiement envoyé directement à l’API Store de WooCommerce, sans passer par la page, doit confirmer le prépaiement dans la requête lorsque le mode case à cocher est activé.

---

## 🔎 Commandes payées annulées et vérification de remboursement {#-cancelled-paid-orders-and-refund-review}

Lorsque vous annulez une commande payée dans WooCommerce, la réservation est annulée avec elle et, si la commande contient encore de l’argent remboursable, la réservation est soumise à une **vérification de remboursement**. Depuis la version 6.6.0.

- Vous recevez un e-mail, une note est ajoutée à la commande et l’historique de la réservation l’enregistre. La vérification est celle décrite sous **À vérifier** dans [Réservations](../03-features-usage/bookings.md#cancellation-and-refund) : remboursez la commande (dans une commande partagée, uniquement la ligne de cette réservation), ou clôturez la vérification avec **Aucun remboursement n’est dû** et un motif.
- Une vérification que vous avez déjà clôturée avec « Aucun remboursement n’est dû » n’est pas rouverte ; une note est ajoutée à la commande et une ligne au journal à la place.
- Si la commande est rouverte pendant que la vérification est ouverte, la vérification reste ouverte.
- **Contrôle horaire.** Une fois par heure, l’extension recherche les commandes annulées contenant encore de l’argent payé, y compris les commandes annulées avant cette version. Elle ne modifie jamais le statut d’une réservation. Après la mise à jour vers 6.6.0, les premiers contrôles parcourent aussi les anciennes commandes annulées ; vous pouvez donc recevoir un e-mail de vérification pour chacune d’elles.
- **Notification.** Tant que des réservations sont en attente, la liste des réservations et le tableau de bord affichent une notification persistante, par exemple « 1 réservation attend une vérification de remboursement : elle contient de l’argent payé qui nécessite votre décision », avec un lien vers la liste filtrée.

### Une commande avec plusieurs réservations ou produits

Depuis la version 6.10.0, l’annulation d’une réservation d’une telle commande **ne rembourse que sa propre part**, par le moyen de paiement de la commande. Les autres réservations et produits ne sont pas touchés. Lorsque la part ne peut pas être déterminée avec certitude, rien n’est remboursé automatiquement : la réservation attend dans **À vérifier**, et sa boîte **Remboursement** indique ce qu’il faut faire. Les étapes sont décrites dans [Réservations](../03-features-usage/bookings.md#shared-orders).

### Un remboursement envoyé mais absent de la commande {#refund-without-record}

Il peut arriver que le moyen de paiement envoie un remboursement, mais que WooCommerce ne puisse pas l’enregistrer sur la commande. Depuis la version 6.10.0, le bloc **Remboursement** de la réservation indique alors **Le remboursement a été envoyé, mais la commande n’en garde aucune trace**, et MHM Rentiva ne lance aucun autre remboursement sur cette commande.

**Ne remboursez pas une seconde fois.** Vérifiez le remboursement auprès de votre moyen de paiement, puis enregistrez-le manuellement sur la commande WooCommerce.

---

## ⏱️ Date limite de paiement et moyen de paiement

- **La date limite de paiement est calculée à partir de l’heure de réservation** et est enregistrée avec la réservation. L’annulation automatique lit cette heure enregistrée. Un client dont la carte échoue et qui passe ensuite au virement bancaire obtient une date limite plus longue, jamais plus courte. Les virements bancaires utilisent le **Délai de paiement par virement bancaire (minutes)** lorsque vous le définissez (voir [Réglages de réservation](./booking-settings.md)).
- **Un virement bancaire n’attend jamais au-delà de la prise en charge** (depuis la version 6.10.0). Lorsque la prise en charge a lieu avant la fin du délai de paiement, le délai se termine à la prise en charge.
- **Le moyen de paiement réel est affiché.** La boîte **Gestion des paiements** et la liste des réservations affichent le moyen de paiement de la commande WooCommerce, par exemple le titre de votre passerelle de virement bancaire, au lieu d’un « En ligne » générique.
- **L’écran de commande WooCommerce** ne liste plus les clés internes de MHM Rentiva parmi les champs personnalisés ; un lien **Réservation : #N** vous mène à la réservation.

:::note Mise à jour depuis une version antérieure
Les réservations ouvertes avant la mise à jour peuvent, une seule fois, être annulées quelques minutes plus tôt que prévu, car la date limite est désormais calculée à partir de l’heure de réservation.
:::

---

## 🔄 Changements de prix et nouvelles tentatives de paiement {#price-changes-and-retries}

Depuis la version 6.7.0 :

- **Un panier ouvert suit le prix actuel.** Si vous modifiez le [calendrier tarifaire](../03-features-usage/pricing-calendar.md) pendant qu’une location attend dans un panier, le panier passe au nouveau prix. Si le total a changé ou si un acompte n’est plus possible, la commande est refusée une fois avec le message « Le prix de votre location a changé. Veuillez vérifier le nouveau total. », et le client voit le nouveau total avant de payer. Un véhicule dont le prix ne peut pas être calculé est nommé.
- **Les limites de jours de location s’appliquent aussi dans le panier et lors de la validation de commande.** Si vous augmentez le minimum après l’ajout d’une location, sa ligne est supprimée du panier avec un message. Une commande payée n’est jamais refusée, et les transferts en sont exemptés.
- **Après un paiement refusé**, le client peut réessayer avec le même acompte, ou basculer entre **Acompte** et **Paiement intégral**. La nouvelle commande reçoit sa propre réservation. La première réservation impayée est annulée, son historique indique le numéro de la nouvelle commande, et le client ne reçoit pas d’e-mail d’annulation.
- **Un acompte n’est plus encaissé** lorsqu’il reste moins d’une heure avant la date d’échéance du solde restant, y compris sur la page de paiement de la commande. Le client paie alors le montant total.
- **Le bouton de commande attend** après que le client a basculé entre acompte et paiement intégral, jusqu’à ce que le nouveau total s’affiche sur la page. Dans un panier contenant d’autres produits, **Acompte** reste sélectionné.
- **Une location payée intégralement** est enregistrée sans reliquat d’acompte, sur l’écran de la réservation et dans le contrat de location.
- **Lorsqu’une commande échoue ou passe en attente,** une location en cours conserve son statut, une réservation annulée reste annulée et un paiement que vous avez enregistré manuellement est conservé. Une note est ajoutée à la commande.

---

## 🔁 Détails de paiement utiles

- **Une carte refusée n’annule pas la réservation.** La réservation attend le paiement et le client peut payer de nouveau via le lien **Payer** de WooCommerce. Elle n’est annulée automatiquement que si aucun paiement n’arrive dans le **Délai de paiement (minutes)** (voir [Réglages de réservation](./booking-settings.md)).
- **Un transfert réservé trop tard pour un acompte** (Pro) : lorsque le solde restant du véhicule est payé en ligne, un transfert dont le départ a lieu dans moins que les heures d’annulation gratuite plus 24 heures est payé intégralement, comme une location. Cela inclut le véhicule d’un vendeur, qui encaisse toujours le solde restant en ligne.
- **Déplacer une réservation vers un autre véhicule** alors que le paiement de son acompte est encore en cours (par exemple un virement bancaire en attente) conserve les conditions de paiement de la réservation, et le solde restant n’est pas perdu. Un déplacement entre vos propres véhicules et des véhicules de vendeurs attend que le paiement soit finalisé ou que sa commande soit annulée.
- **Une commande de solde restant ne solde le reliquat qu’avec de l’argent nouveau.** Un paiement via le lien actuel de la réservation, pour la totalité du montant dû, solde le reliquat. Un lien obsolète, ou une commande payée de nouveau après un paiement antérieur, laisse le reliquat inchangé et ajoute un avertissement sur la réservation jusqu’à ce que vous cliquiez sur **J’ai vérifié**.
- **Boutiques qui saisissent les prix hors taxes :** lorsqu’une réservation voit son prix recalculé après le paiement de son acompte, le solde restant tient compte de la taxe de l’acompte, et les remboursements sont comptés hors taxes lorsque MHM Rentiva calcule le montant conservé.
- **Un transfert dans le panier** affiche son itinéraire et son heure de prise en charge, sans date de restitution.
- **La page de remerciement d’une location annulée ou remboursée** n’indique plus que la réservation a été reçue et n’affiche plus de coordonnées bancaires pour la payer.

---

## 🛠️ Moyens de paiement pris en charge

Toutes les extensions compatibles avec WooCommerce fonctionnent avec MHM Rentiva. Les plus utilisées :
- **International :** Stripe, PayPal, Square.
- **Local (Turquie) :** iyzico, PayTR, Param.

---

![Réglages > onglet Réglages de paiement](/img/docs/screens/settings-payment.webp)

*MHM Rentiva > Réglages > onglet Paiement — écran de l’acompte et des autres réglages*

---

---

### Résumé de la section
- **WooCommerce est requis** pour les paiements côté front-end.
- Les locations utilisent les pages panier et paiement classiques ; le **paiement à la livraison** n’est pas proposé pour les locations.
- La fonctionnalité **Acompte** vous permet d’encaisser des paiements initiaux.
- La prise en charge des paiements **Hors ligne** est disponible pour les réservations créées manuellement.
- **Paiement à la prise en charge** accepte des demandes de location sans paiement sur le site.
- Le réglage **Solde restant** vous permet d’encaisser en ligne le reste d’un acompte, avant la fin de l’annulation gratuite.

### Historique des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Réservation sur une seule page ; une réservation annulée rembourse sa propre part d’une commande partagée ; remboursements sans trace ; coordonnées bancaires dans l’e-mail et dans Mon compte ; le délai de virement se termine à la prise en charge. |
| 29.12.2026 | 6.9.0 | **Paiement à la prise en charge** : demandes de location sans paiement sur le site. |
| 27.12.2026 | 6.8.0 | Plusieurs réservations ou produits dans une même commande : l’annulation de l’une d’elles ne rembourse jamais la commande ; remboursez la ligne de la réservation. |
| 23.12.2026 | 6.7.0 | Changements de prix dans un panier ouvert, limites de jours de location lors de la validation de commande, nouvelle tentative après un paiement refusé, acomptes tardifs, et commandes échouées ou en attente. |
| 14.12.2026 | 6.6.0 | Avis de prépaiement, vérification de remboursement des commandes payées annulées, contrôle horaire et notification, date limite de paiement calculée à partir de l’heure de réservation, moyen de paiement réel et écran de commande WooCommerce épuré. |
| 03.12.2026 | 6.5.2 | Date limite de paiement sur la carte de virement bancaire et dans l’e-mail de réservation ; limite de taille du justificatif. |
| 02.12.2026 | 6.5.1 | Les options de paiement d’un panier mixte utilisent la couleur d’accentuation de la carte d’acompte. |
| 01.12.2026 | 6.5.0 | Ajout du réglage Solde restant (À la prise en charge ou En ligne), de ce qui se passe à la date limite, de la règle de paiement séparé, de la carte refusée, du déplacement de véhicule et des remarques sur les taxes. |
| 18.11.2026 | 6.4.0 | Ajout du réglage Page panier classique, des libellés de la page de paiement, de la règle du paiement à la livraison, de la proposition de compte aux invités et de la carte de virement bancaire. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 18.03.2026 | 4.21.2 | Contenu mis à jour vers le modèle hybride. |
| 26.02.2026 | 4.21.0 | Création de la version initiale. |

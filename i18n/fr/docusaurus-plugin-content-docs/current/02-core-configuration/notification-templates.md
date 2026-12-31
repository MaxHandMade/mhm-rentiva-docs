---
id: notification-templates
title: "Modèles de notification"
sidebar_label: "Modèles de notification"
sidebar_position: 9
slug: /core-configuration/notification-templates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’onglet Modèles de notification est l’endroit central où vous pouvez personnaliser, tester et restaurer tous les contenus d’e-mail (HTML) envoyés aux clients et aux administrateurs — y compris revenir au design « Gold Standard ». Accédez-y via **MHM Rentiva > Réglages > Modèles de notification**. Si un champ est vide, le système utilise la mise en page Gold Standard.

---

## 🛠️ Outils de gestion

Deux boutons essentiels apparaissent en haut à droite de la page :
- **Réglages e-mail :** donne un accès rapide aux réglages globaux tels que le nom de l’expéditeur et la couleur.
- **Restaurer le Gold Standard :** permet de corriger les erreurs dans les modèles ou de revenir au design professionnel d’origine.

---

## 📂 Catégories de modèles

Les notifications sont regroupées dans des onglets :

### 1. Notifications de réservation
Messages essentiels liés au processus de location du client. Chacun dispose de son propre interrupteur **Activé** (lorsque cela s’applique), de son **Objet** et de son **Contenu (HTML)** :
- **E-mail de nouvelle réservation :** envoyé au client lorsqu’une réservation est créée. Son objet par défaut est « Réservation reçue : #… » — la réservation est reçue, pas encore confirmée ; la confirmation parvient au client par l’e-mail de changement d’état lorsque le paiement arrive.
- **E-mail de changement d’état de réservation :** mises à jour d’état telles que Confirmée ou En attente.
- **E-mail de notification à l’administration :** l’alerte qui vous est envoyée lorsqu’une nouvelle réservation arrive (vous choisissez l’adresse du destinataire).
- **E-mail d’annulation automatique :** envoyé lorsque le délai de paiement expire.
- **E-mail d’annulation manuelle :** envoyé lorsque le personnel annule une réservation.
- **E-mail d’annulation qui vous est adressé :** la copie d’un e-mail d’annulation destinée à l’administrateur possède son propre texte, rédigé pour vous plutôt que la formulation destinée au client.
- **Un seul avis par annulation** (depuis la version 6.6.1) : lorsqu’une réservation est annulée via le processus d’annulation de MHM Rentiva (une annulation depuis Mon compte, l’écran d’acompte ou l’examen du remboursement), vous recevez uniquement l’avis d’annulation, et non également **Modification d’état (admin)**. Un changement d’état depuis l’écran de modification, une annulation automatique et une commande WooCommerce annulée envoient toujours **Modification d’état (admin)**.
- **E-mail de rappel de prise en charge :** envoyé peu avant la prise en charge ; indique la prise en charge et la restitution.
- **E-mail de bienvenue client :** envoyé après la première réservation du client.
- **E-mails de paiement du solde restant :** quatre e-mails client pour le paiement en ligne du solde restant (voir [Paiement du solde restant](./payments.md#remaining-payment)). Chacun ne dispose que d’un interrupteur **Activé** ; leur texte ne se modifie pas ici.
  - **Rappel du solde restant (client) :** envoyé 24 heures avant l’échéance du paiement.
  - **Annulée : solde restant non reçu (client) :** envoyé lorsqu’un solde restant impayé entraîne l’annulation de la réservation.
  - **Réservation modifiée : solde restant (client) :** envoyé lorsqu’une modification effectuée par votre équipe déplace la date limite de paiement ; la réservation n’est pas annulée automatiquement.
  - **Paiement reçu après l’annulation (client) :** envoyé lorsqu’un paiement arrive après l’annulation de la réservation.
  Le lien de paiement lui-même est envoyé par **Lien de paiement du solde restant (client)** lorsque vous cliquez sur **Envoyer le lien de paiement** dans une réservation.
- **E-mails de documents de location** (depuis la version 6.6.0) : trois e-mails client contenant un document de réservation, envoyés lorsque vous remettez le document au locataire depuis l’encadré **Documents** ou **Remise et retour** de la réservation (voir [Documents de location](../03-features-usage/rental-documents.md)) :
  - **Copie du contrat de location (Client) :** la copie du contrat accepté par le locataire.
  - **Procès-verbal de remise du véhicule (Client) :** le relevé de l’état du véhicule lors de la remise.
  - **Procès-verbal de retour du véhicule (Client) :** le relevé de l’état du véhicule lors de la restitution.
- **E-mails de demande de location** (depuis la version 6.9.0) : trois e-mails client pour le [paiement à la prise en charge](./payments.md#pay-at-pickup). Ils sont listés tant que ce type de paiement est choisi, et vous pouvez modifier leur objet et leur texte. Les demandes en attente lorsque vous choisissez un autre type de paiement les reçoivent toujours.
  - **Demande de location reçue (client) :** envoyé à la place de l’e-mail de nouvelle réservation lorsqu’un client envoie une demande.
  - **Demande de location approuvée (client) :** envoyé lorsque vous approuvez la demande.
  - **Demande de location refusée (client) :** envoyé lorsque vous refusez la demande ou n’y répondez pas à temps.

L’objet et le contenu que vous voyez dans ces champs sont exactement ceux qui sont envoyés. Si vous avez enregistré l’écran des réglages avec un ancien objet par défaut, le nouvel objet par défaut est affiché et utilisé ; un objet que vous avez rédigé vous-même est conservé.

### 2. E-mails de remboursement
Modèles propres aux processus de remboursement :
- **E-mail de remboursement client :** le montant remboursé, le numéro de réservation et la manière dont l’argent parvient au client.
- **E-mail de remboursement à l’administration :** informations envoyées à l’administrateur pour le suivi comptable et opérationnel.

Lorsqu’un remboursement est effectué manuellement (virement bancaire, espèces), le client reçoit l’e-mail de MHM Rentiva « le remboursement vous sera transféré manuellement » au lieu de l’e-mail WooCommerce « votre commande a été remboursée ». Si l’e-mail de MHM Rentiva est désactivé, ou si la réservation n’a pas d’adresse valide, l’e-mail de WooCommerce est envoyé comme auparavant. Pour un remboursement restitué par la passerelle de paiement elle-même, l’e-mail WooCommerce reste inchangé. Lorsque vous confirmez la remise en main propre d’un remboursement, le client reçoit un second e-mail : « …votre remboursement vous a été transféré », avec la référence de l’opération si vous en avez saisi une.

### 3. Notifications de messages et de vendeurs (Pro)
> Ces onglets apparaissent lorsque **MHM Rentiva Pro** est actif.

- **Notifications de messages :** alerte de nouveau message pour le personnel, e-mail de réponse au client et accusé de réception automatique.
- **Notifications des vendeurs :** e-mails pour la marketplace des vendeurs. Sa partie **Notifications de réservation** (**Nouvelle réservation (vendeur)** et **Changement d’état de la réservation (vendeur)**) accepte ces variables : `{{customer.name}}`, `{{vehicle.title}}`, `{{booking.display_id}}`, `{{booking.pickup_date}}`, `{{booking.return_date}}`, `{{booking.total_price}}`, `{{booking.service_type_label}}` (le type de service, **Location de voiture** ou **Transfert**), `{{booking.payment_status_label}}` et `{{status_change.new_status_label}}`. Un contenu que vous rédigez vous-même ne comporte pas de tableau d’itinéraire de transfert ; le modèle par défaut en affiche un pour les transferts.
- Un changement d’état effectué par le vendeur lui-même ne lui est pas renvoyé par e-mail. Un changement effectué par le système (l’annulation d’une réservation expirée, une finalisation) parvient toujours au vendeur.
- Modèles **Compte vendeur** (modifiez-les avec **Objet** et **Contenu (HTML)** ; ils n’ont pas d’interrupteur **Activé**) : **Vendeur approuvé**, **Vendeur refusé**, **Vendeur suspendu**, **Avertissement du site** (envoyé uniquement au vendeur, lorsque le site lui adresse un avertissement), **Statut de vendeur annulé** (envoyé une seule fois lorsque le site annule le statut de vendeur et bloque le compte), **Coordonnées bancaires enregistrées par le site** (envoyé à un vendeur dont le statut a été annulé chaque fois que le site enregistre ses coordonnées bancaires), **Candidature reçue** et **Nouvelle candidature (admin)**.
- **E-mails de transfert (Pro).** Ils sont envoyés par le processus de transfert. Ils n’ont pas d’interrupteur **Activé** et leur texte ne se modifie pas sur cette page : **Chevauchement dû à un retard de vol (vendeur)** et **Chevauchement dû à un retard de vol (administrateur)** (un retard de vol signalé empiète sur la réservation suivante du véhicule), **Changement de véhicule (client)** (demande l’avis du client sur le véhicule de remplacement), **Changement de véhicule (vendeur et administrateur)** (la réponse du client, ou la confirmation de l’équipe) et **Appeler le client (vendeur et administrateur)** (moins de deux heures avant la remise et le client n’a pas donné son accord).

### 4. Aperçu de l’e-mail
Voir ci-dessous.

---

## 🔍 Aperçu et test des e-mails

Utilisez l’onglet **Aperçu de l’e-mail** pour vérifier l’état actuel des modèles :
- **Aperçu en direct :** montre comment l’e-mail apparaîtra dans la boîte de réception du client.
- **Envoyer un test :** sélectionnez un modèle précis et envoyez un « E-mail de test » à n’importe quelle adresse pour vérifier la livraison.

---

## 🎨 Encadrés et boutons dans les modèles

Le contenu des modèles peut utiliser des encadrés (`div`), des liens en forme de bouton (la classe `cta-button`) et des petits caractères. Ils conservent leur classe et leur style dans l’e-mail, de sorte qu’un bouton ou un encadré d’information s’affiche tel qu’il a été conçu et non comme un simple lien. Les scripts, gestionnaires d’événements et adresses de scripts sont toujours supprimés. Les développeurs peuvent élargir le HTML autorisé avec le filtre `mhmrentiva_email_layout_allowed_html` (voir [Hooks et filtres](../04-developer/core/hooks-and-filters.md)).

---

## 🏷️ Balises dynamiques disponibles (variables)

Ajoutez les codes suivants entre crochets `{}` dans le contenu des modèles pour que les données soient renseignées automatiquement. La liste des balises est également affichée au-dessus de chaque onglet. La liste complète figure sur la page [E-mails et notifications](./emails.md) :
- `{booking_id}` : numéro de réservation.
- `{vehicle_title}` : nom du véhicule.
- `{pickup_date}` / `{dropoff_date}` : dates.
- `{pickup_time}` / `{return_time}` : heures.
- `{pickup_datetime}` / `{return_datetime}` : date et heure ensemble (date seule si aucune heure n’est enregistrée).
- `{total_price}` : montant total.
- `{contact_name}` / `{salutation_name}` : nom du client ; la seconde est destinée aux formules de salutation et affiche « cher client » lorsqu’il n’y a pas de nom.
- `{site_name}` : le nom de votre site.
- Uniquement dans les trois e-mails de demande de location : `{request_reference}` (le numéro de réservation, avec le nom du véhicule lorsque plusieurs véhicules ont été demandés ensemble), `{request_deadline}` (l’heure limite de réponse), `{request_due_label}` et `{request_due}` (le libellé et le montant à payer à la prise en charge), et `{request_note_received}`, `{request_note_approved}`, `{request_note_declined}` (une phrase qui suit le paiement, par exemple « Vous n’avez rien à payer maintenant. »).

**Les valeurs sont affichées sous forme de texte.** Ce qu’une balise insère dans le corps de l’e-mail (le nom d’un client, le titre d’un véhicule, un message) est affiché sous forme de texte et non de HTML ; ainsi, un lien ou du balisage saisi dans un nom ne devient pas un lien dans l’e-mail. Les balises dont le nom se termine par `url` (par exemple `{my_account_url}`) sont nettoyées comme une adresse de lien. La ligne d’objet reste inchangée. Les corps d’e-mail enregistrés de MHM Rentiva Pro (e-mails vendeurs, messages, versements et véhicules) fonctionnent de la même manière à partir de Pro 6.7.2.

**Date limite du virement bancaire.** Lorsque l’annulation automatique est activée, l’e-mail de réservation envoyé au client pour une commande par virement bancaire se termine par l’heure limite d’envoi du virement. Elle est ajoutée après le corps de l’e-mail, de sorte qu’un corps modifié la conserve (voir [Paiements](./payments.md)).

![E-mail de réservation avec la date limite du virement bancaire](/img/docs/screens/email-transfer-deadline.webp)

*E-mail de réservation pour un virement bancaire, se terminant par « Envoyez votre virement avant le »*

---

## ✉️ Envoyer un e-mail à un client depuis une réservation

Sur l’écran de modification d’une réservation, l’encadré **Envoyer un e-mail au client** vous permet de choisir un type — Confirmation de réservation, Rappel de réservation, Annulation de réservation ou Message personnalisé. L’objet et le corps sont préremplis ici à partir du modèle et vous pouvez les modifier avant l’envoi. Un modèle non modifié est envoyé exactement comme l’e-mail automatique ; si vous modifiez l’objet, celui-ci devient le titre de l’e-mail. Si l’envoi est désactivé ou si le mode test est activé, l’encadré vous en informe ; si le client a désactivé les notifications, une remarque est ajoutée. L’envoi est consigné dans l’historique de la réservation.

---

![Réglages > onglet Modèles de notification](/img/docs/screens/settings-email-templates.webp)

*Réglages > onglet Modèles de notification, liste des modèles et outil d’aperçu*

---

### Résumé de la section
- Démarrez avec un design d’e-mail professionnel grâce au **Gold Standard**.
- Personnalisez les messages avec les **balises dynamiques**.
- Utilisez l’**outil d’aperçu** pour corriger les erreurs avant publication.

### Historique des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 29.12.2026 | 6.9.0 | Trois e-mails de demande de location et leurs balises. |
| 15.12.2026 | 6.6.1 | Une annulation via le processus d’annulation de MHM Rentiva envoie à l’administrateur un seul avis au lieu de deux. |
| 14.12.2026 | 6.6.0 | Ajout de trois e-mails de documents de location : Copie du contrat de location, Procès-verbal de remise du véhicule et Procès-verbal de restitution du véhicule (client). |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Valeurs des balises affichées sous forme de texte ; date limite du virement bancaire à la fin de l’e-mail de réservation. |
| 02.12.2026 | 6.5.1 | La copie de l’e-mail d’annulation destinée à l’administrateur possède son propre texte. |
| 01.12.2026 | 6.5.0 | Ajout de quatre e-mails de paiement du solde restant, des encadrés et boutons dans les modèles, et de la liste des variables vendeurs. |
| 18.11.2026 | 6.4.0 | Documentation des types de modèles, des balises de date et d’heure, de `{salutation_name}`, de l’objet « Réservation reçue » pour les nouvelles réservations, des e-mails de remboursement pour les remboursements manuels et de l’encadré « Envoyer un e-mail au client ». |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Création de la documentation des modèles de notification avec 4 onglets et les détails de l’outil d’aperçu. |

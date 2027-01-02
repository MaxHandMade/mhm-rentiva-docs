---
id: booking-settings
title: "Gestion des réservations (Réglages)"
sidebar_label: "Gestion des réservations"
sidebar_position: 3
slug: /core-configuration/booking-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’onglet Gestion des réservations vous permet de configurer les règles de délai du processus de location, les mécanismes d’annulation automatique et les préférences de notification par e-mail. Vous y accédez via **MHM Rentiva > Réglages > Gestion des réservations**.

---

## 📋 Réglages de base des réservations

- **Durée de location par défaut (jours) :** la durée de location présélectionnée par défaut dans le formulaire de réservation côté client avant le choix d’une date (par ex. 1 jour). La barre de recherche s’ouvre également sur cette valeur (jamais en dessous de la durée de location minimale) ; elle s’ouvrait auparavant sur une durée fixe de 3 jours. La carte de réservation de la page du véhicule suit cette valeur. La valeur reste comprise entre le nombre minimal et le nombre maximal de jours de location.

---

## ⏳ Réglages de gestion du temps

Le cycle de vie et les délais opérationnels des réservations sont gérés ici.

- **Délai d’annulation (heures) :** définit jusqu’à combien d’heures avant le début de la réservation le client conserve le droit d’annuler (par ex. 24 heures).
- **Délai de paiement (minutes) :** le temps accordé pour effectuer le paiement après la création d’une réservation, compté à partir du moment où la réservation est effectuée. 5 minutes au minimum. Pour éviter que des réservations soient annulées pour retard de paiement, désactivez **Activer l’annulation automatique** au lieu de saisir un nombre.
- **Délai de paiement par virement bancaire (minutes) :** le temps accordé à un client qui paie par virement bancaire pour que le paiement soit confirmé (de 5 à 10080 minutes). Laissé vide, il suit le délai de paiement. Le véhicule est bloqué pendant ce temps, et la réservation est annulée automatiquement si le paiement n’est pas confirmé (lorsque l’annulation automatique est activée). Si vous confirmez les virements pendant la journée de travail, allongez-le (par exemple 1440 = 24 heures), sinon les paiements qui arrivent la nuit sont annulés ; un délai plus long signifie aussi qu’une personne qui ne paie pas peut bloquer le véhicule plus longtemps. Depuis la version 6.6.0. Voir [Paiements](./payments.md).
    - Depuis la version 6.10.0, une **première installation** commence avec 1440 minutes (24 heures). Un site qui utilise déjà MHM Rentiva conserve sa propre valeur ; tant qu’elle est inférieure à une journée, le tableau de bord pose la question une fois, avec les boutons **Accorder 24 heures aux virements** et **Garder … minutes**.
    - Lorsque la prise en charge a lieu plus tôt, le délai se termine à la prise en charge.
- **Activer l’annulation automatique :** fait passer automatiquement au statut « Annulé » les réservations dont la période de paiement a expiré. Lorsqu’elle est activée, un client qui paie par virement bancaire voit l’heure limite d’envoi du virement (heure de réservation plus **Délai de paiement (minutes)**) sur la page de remerciement et à la fin de l’e-mail de réservation. Voir [Paiements](./payments.md).
- **Solde restant :** la manière dont le reste d’une réservation avec acompte est encaissé. **À la prise en charge** (par défaut) fonctionne comme auparavant. **En ligne, avant la fin de la période d’annulation gratuite** oblige le client à payer le reste via un lien de paiement avant la fin de l’annulation gratuite ; une réservation toujours impayée à cette échéance est annulée et l’acompte n’est pas remboursé. L’enregistrement du réglage sur En ligne affiche un avis qui explique ce qui change. Les réservations existantes conservent les conditions sous lesquelles elles ont été effectuées. Voir [Solde restant](./payments.md#remaining-payment).
- **Temps tampon (minutes) :** un intervalle de « préparation et nettoyage » inséré entre deux réservations. Pendant cette période, le véhicule apparaît comme occupé dans le calendrier.

---

![Onglet Réglages > Gestion des réservations](/img/docs/screens/settings-booking.webp)

*Onglet Réglages > Gestion des réservations, délais et champ Solde restant réglé sur En ligne*

---

## 🔔 Réglages des notifications

Contrôle les notifications automatiques par e-mail envoyées aux étapes clés du processus.

- **Envoyer les e-mails de confirmation :** envoie au client une notification automatique lorsqu’une réservation est confirmée.
- **Envoyer les e-mails de rappel :** envoie au client un e-mail de rappel avant le début de la réservation.
- **Notifications administrateur :** envoie à l’administrateur du site une notification par e-mail lorsqu’une nouvelle réservation est créée.
- **Envoyer l’e-mail d’annulation automatique :** informe le client lorsqu’une réservation est annulée automatiquement en raison de l’expiration du délai de paiement.

Les quatre e-mails du processus de paiement du solde en ligne disposent de leurs propres interrupteurs **Activé** sur la page [Modèles de notification](./notification-templates.md).

---

## 📜 Contrat de location

Un contrat que le client lit et accepte dans le formulaire de réservation avant de réserver.

- **Exiger le contrat de location :** lorsque cette option est activée, les clients doivent accepter le contrat avant de réserver. L’heure et la version du texte qu’ils ont accepté sont enregistrées avec la réservation. Désactivée par défaut, afin qu’un site mis à jour conserve son formulaire de réservation tel quel.
- **Texte du contrat :** laissez vide pour utiliser le modèle intégré (sept sections, traduit pour les sites en turc). Le modèle est un point de départ, pas un conseil juridique : relisez-le et adaptez-le à votre activité et à la législation locale. Mise en forme : `# Heading`, `**bold**`, `- list item`, ligne `---`.

Ce qui se passe lorsque l’option est activée :

- Le formulaire de réservation affiche, sous les services supplémentaires, un encadré **Contrat de location** défilant, avec une case à cocher « J’ai lu et j’accepte le contrat de location. ». Une réservation sans cette case cochée est refusée, dans le navigateur et sur le serveur. Voir [Formulaire de réservation](../03-features-usage/shortcodes/booking-form.md).
- Si vous modifiez le texte, un client dont la page était ouverte ou mise en cache avant la modification est invité à recharger la page et à relire le nouveau texte.
- Sur l’écran de modification de la réservation, l’encadré **Compte client** affiche « Contrat de location : accepté » avec la date et la version. Une réservation que vous avez saisie manuellement affiche « Aucune acceptation (réservation par l’administration) ».
- L’acceptation est incluse dans l’export des données personnelles (sous la forme « Contrat de location accepté »).
- Le contrat n’est pas affiché pour les réservations de transfert.
- Depuis la version 6.6.0, le texte accepté par le client est scellé sous forme de document au moment de la réservation, afin que vous puissiez ultérieurement remettre au locataire une copie exacte. Si le scellement échoue, la réservation et son paiement sont tout de même finalisés, et l’encadré **Documents** de la réservation propose un bouton pour le sceller par la suite. Voir [Documents de location](../03-features-usage/rental-documents.md).

---

## 🧾 Avis de prépaiement {#-prepayment-notice}

![Réglages > Gestion des réservations : Avis de prépaiement](/img/docs/screens/settings-prepayment-notice.webp)

Indique au client, avant qu’il passe une réservation, le montant qu’il accepte de prépayer. Chaque confirmation est enregistrée avec la réservation. Désactivé par défaut, afin qu’un site mis à jour conserve sa page de paiement telle quelle. Depuis la version 6.6.0.

- **Afficher l’avis de prépaiement :** affiche l’avis au-dessus du bouton qui confirme la réservation lors du paiement, ainsi que sur la page de paiement lorsqu’une réservation est payée ultérieurement. Il n’est pas affiché lors du paiement du solde restant.
- **Mode de confirmation :** **Affiché sous forme de texte** (le client le lit seulement) ou **Le client coche une case** (une réservation ne peut pas être passée tant que la case n’est pas cochée).
- **Texte de l’avis :** laissez vide pour utiliser la phrase par défaut. `{prepayment_amount}` est remplacé par le montant dû au moment de la réservation (l’acompte, lorsqu’un acompte est encaissé).

Chaque affichage est enregistré avec la réservation : l’endroit où il a été affiché, le texte, le montant, la confirmation et si la page a réellement affiché l’avis. Si votre thème supprime l’avis de la page de commande ou de paiement, l’enregistrement indique « non vérifié ». Voir [Paiements](./payments.md) et l’encadré **Documents** de la réservation dans [Documents de location](../03-features-usage/rental-documents.md).

---

## 🏢 Coordonnées de l’entreprise et registres des réservations

![Réglages > Gestion des réservations : Coordonnées de l’entreprise et registres des réservations](/img/docs/screens/settings-business-details.webp)

L’entreprise de location telle que la désignent les documents de réservation, et la durée de conservation de ces documents. Depuis la version 6.6.0. Tout ici est initialement vide ou désactivé, de sorte que la mise à jour ne change rien tant que vous ne l’avez pas renseigné.

- **Raison sociale :** le nom enregistré de l’entreprise qui loue les véhicules.
- **Adresse de l’entreprise :** plusieurs lignes sont autorisées.
- **Numéro fiscal**, **Numéro d’immatriculation au registre du commerce**, **Téléphone de l’entreprise**, **E-mail de l’entreprise**.
- **Contact en cas de panne ou d’accident :** la personne que le locataire appelle après une panne ou un accident, par exemple un numéro de téléphone joignable à toute heure.
- **Conserver les documents de réservation (années) :** de 0 à 10. La valeur par défaut, **0**, désactive le verrou de conservation. Au-delà de 0, une réservation comportant des documents ne peut pas être supprimée ni anonymisée pendant ce nombre d’années. Réduire ce nombre ne raccourcit pas la date déjà fixée pour les documents existants. Le fonctionnement du verrou, et la manière dont un administrateur peut le lever, sont décrits dans [Documents de location](../03-features-usage/rental-documents.md).
- **Profil de pays :** n’apparaît que lorsqu’une extension enregistre un profil. Il ajoute les champs de documents propres à un pays et affiche les réglages qu’il suggère ; rien ne change tant que vous ne les appliquez pas. Si l’extension d’un profil que vous avez sélectionné est désactivée, le choix est conservé et affiche « (extension non active) ».

---

## 💡 Notes techniques

:::important Dépendance au cron
Les fonctionnalités « Annulation automatique » et « E-mails de rappel » nécessitent que le système Cron de WordPress soit actif. Vous pouvez surveiller ces tâches depuis l’onglet **Réglages > Moniteur des tâches cron**.
:::

---

### Résumé de la section
- Utilisez la **Gestion du temps** pour clarifier les règles de paiement et d’annulation.
- Utilisez le **Temps tampon** pour prévoir du temps pour la préparation opérationnelle.
- Utilisez les **Notifications automatiques** pour automatiser la communication entre les clients et les administrateurs.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Les virements bancaires disposent de 24 heures lors d’une première installation ; le délai se termine au plus tard à la prise en charge. |
| 14.12.2026 | 6.6.0 | Ajout de l’avis de prépaiement, des coordonnées de l’entreprise et registres des réservations (avec la durée de conservation) et du délai de paiement par virement bancaire ; le contrat accepté est scellé ; le délai de paiement n’accepte plus 0. |
| 03.12.2026 | 6.5.2 | La durée de location par défaut reste comprise entre le minimum et le maximum ; les clients payant par virement bancaire voient l’heure limite de paiement lorsque l’annulation automatique est activée. |
| 02.12.2026 | 6.5.1 | La durée de location par défaut définit aussi la barre de recherche et la carte de réservation de la page du véhicule. |
| 01.12.2026 | 6.5.0 | Ajout du réglage Solde restant. |
| 18.11.2026 | 6.4.0 | Ajout de la section Contrat de location. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Documentation de la gestion des réservations mise à jour à partir d’une capture d’écran du panneau et de l’analyse du code. |

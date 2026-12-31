---
id: rental-documents
title: "Documents de location"
sidebar_label: "Documents de location"
sidebar_position: 6.5
slug: /features-usage/rental-documents
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentation](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Depuis la 6.6.0
Les documents de location sont nouveaux dans la version 6.6.0. Tout ce qui est décrit ici est désactivé ou vide par défaut ; la mise à jour ne change rien tant que vous ne l’activez pas.
:::

:::caution Avertissement
MHM Rentiva est un logiciel. Il enregistre et émet des documents, mais vos obligations légales restent les vôtres. Faites relire par votre avocat le texte du contrat et les avis que vous utilisez.
:::

MHM Rentiva peut conserver un enregistrement scellé de ce qui a été communiqué au client et de ce qu’il a accepté, ainsi que de l’état dans lequel le véhicule a été remis et restitué. Vous travaillez avec ces enregistrements sur l’écran de la réservation, dans deux boîtes : **Documents** et **Remise et retour**.

Configurez d’abord les coordonnées de votre entreprise et la durée de conservation : voir [Réglages des réservations](../02-core-configuration/booking-settings.md), section **Coordonnées de l’entreprise et dossiers de réservation**. Les documents identifient votre entreprise à l’aide de ces coordonnées. Pour la réglementation turque de 2027 sur la location, voir [Réglementation turque de la location 2027](../02-core-configuration/tr-kiralama-yonetmeligi-2027.md).

## Ce qui est stocké

Un document est **scellé** au moment de sa création : son contenu est figé et reçoit une empreinte, de sorte qu’il ne peut plus être modifié par la suite. Une correction n’écrase jamais un document ; elle ouvre une nouvelle version, et la version précédente reste enregistrée.

| Document | Moment de création |
| :--- | :--- |
| **Avis de prépaiement** | À chaque affichage de l’avis lors du paiement (lorsque l’avis de prépaiement est activé). L’enregistrement conserve la version du texte, le montant, le mode, si le client a coché la case et si la page l’a réellement affiché. |
| **Contrat de location** | Lorsque le client accepte le texte du contrat lors du paiement (**Exiger le contrat de location** activé). Le texte accepté par le client est scellé avec l’entreprise, le locataire, le véhicule, les dates, les lieux de prise en charge et de restitution, les services supplémentaires, les totaux et les conditions d’annulation. |
| **Procès-verbal de remise du véhicule** | Lorsque vous l’émettez depuis **Remise et retour**. |
| **Procès-verbal de restitution du véhicule** | Lorsque vous l’émettez depuis **Remise et retour**. |

:::note Réservations non enregistrées
Une réservation qui n’est pas encore enregistrée n’a aucun document. La boîte **Documents** indique « Enregistrez d’abord la réservation : les documents sont émis pour une réservation enregistrée. » Enregistrez la réservation, puis émettez les documents.
:::

## La boîte Documents

![La boîte Documents d’une réservation : avis de prépaiement, contrat de location, procès-verbal de remise du véhicule et ligne Conservation](/img/docs/screens/booking-documents-box.webp)

La boîte **Documents** se trouve dans la colonne latérale de l’écran de la réservation. Elle affiche :

- **Avis de prépaiement :** chaque affichage, avec la version du texte et l’indication s’il a été affiché sur la page de paiement (« Affiché sur la page de paiement ») ou confirmé sans que la page ait été vérifiée (« Confirmé ; l’affichage sur la page n’a pas été vérifié »). La page n’est pas vérifiée lorsque votre thème supprime le hook d’avis du paiement.
- **Contrat de location :** la version, le moment où le client l’a accepté, s’il a été accepté en ligne (« Accepté en ligne ») ou signé sur papier, l’état de remise, l’empreinte et la ligne **Conservation**.
- **Procès-verbaux de remise et de restitution,** avec leurs versions et leur état de remise.

### Sceller le contrat

Le texte du contrat accepté est scellé automatiquement lors de la création de la réservation. Si le scellement échoue, le paiement est tout de même finalisé et la boîte affiche un bouton **Sceller** ; cliquez dessus pour sceller le texte accepté par le client. Une réservation sans enregistrement d’acceptation (le contrat était désactivé, ou un membre du personnel a saisi la réservation) n’a aucune copie à remettre, et la boîte en indique la raison.

### Remettre la copie au locataire

- **Remettre la copie** envoie le contrat scellé au locataire par e-mail (modèle d’e-mail **Copie du contrat de location (Client)**).
- **Imprimer** ouvre une vue imprimable. Après l’avoir remise, cliquez sur **Marquer comme remise** pour l’enregistrer.
- Une réservation sans adresse e-mail ne peut être remise que sur papier.
- Si le véhicule, les dates ou le total ont changé après l’acceptation par le locataire, la copie comporte un avenant, **Modifications après acceptation**, indiquant les deux valeurs. Une même modification n’est ajoutée qu’une seule fois.

Chaque remise est enregistrée : « Envoyé par e-mail », « Remis sur papier », ou l’e-mail n’a pas pu être envoyé.

- Si le véhicule, les dates ou le total ont changé après l’acceptation par le locataire et que la liste des modifications n’est pas encore enregistrée, ouvrir **Imprimer** ne l’enregistre plus automatiquement. La page avertit « Ne remettez pas cette copie » et propose **Enregistrer et imprimer**, qui enregistre la liste et rouvre le contrat avec celle-ci.
- Une copie papier n’est confirmée (**Marquer le contrat et le procès-verbal imprimés comme remis** dans la boîte **Remise et retour**, **Marquer comme remise** dans la boîte **Documents**) que si la liste des modifications est enregistrée et que la copie a été imprimée après la dernière modification. Sinon, il vous est demandé d’ouvrir Imprimer, de choisir **Enregistrer et imprimer**, de remettre cette copie, puis de confirmer ; si la copie a été imprimée avant la modification, imprimez-la à nouveau. Une copie envoyée par e-mail enregistre elle-même la liste, comme auparavant.
- Une réservation placée dans la corbeille ne reçoit aucun procès-verbal de prise en charge ou de restitution, aucune copie de contrat ni aucun enregistrement de remise. Restaurez-la d’abord ; elle pourra ensuite être à nouveau modifiée.

### Mode test

Lorsque le mode test des e-mails est activé (voir [Configuration des e-mails](../02-core-configuration/email-configuration.md)), une copie envoyée depuis la boîte est adressée uniquement à votre adresse de test. La boîte affiche « Envoyé en mode test — n’a pas atteint le locataire ». Une copie envoyée en mode test n’est pas considérée comme remise : lorsque vous désactivez le mode test, le locataire reçoit tout de même une copie réelle. Une remise effectuée en mode test laisse une note dans l’historique de la réservation.

## La boîte Remise et retour

![L’onglet Remise de la boîte Remise et retour, avant l’émission du procès-verbal](/img/docs/screens/booking-handover-form.webp)

![L’onglet Restitution, avec les valeurs à la remise à côté des valeurs à la restitution](/img/docs/screens/booking-return-tab.webp)

La boîte **Remise et retour** comporte les onglets **Remise** et **Restitution**. Elle fonctionne sans avoir à réenregistrer la réservation, et chaque onglet indique comment le locataire recevra le procès-verbal.

**Procès-verbal de remise.** Saisissez l’heure et le lieu, le kilométrage, le niveau de carburant ou de charge, les dommages et défauts déjà présents sur le véhicule, le contrôle des équipements (un élément non coché est enregistré comme manquant), les conducteurs (nom et indication que le permis a été vu et correspond au véhicule ; les numéros de permis ne sont pas enregistrés), le membre du personnel et une note. Une seule action remet d’abord au locataire la copie du contrat, puis le procès-verbal. Si la réservation n’a pas d’enregistrement d’acceptation, vous indiquez une justification pour continuer et elle est inscrite sur le procès-verbal. Vous pouvez également passer le statut de la réservation à « en cours » lors de l’émission. Les notes sur les dommages et défauts peuvent tenir sur plusieurs lignes : les retours à la ligne sont conservés dans le procès-verbal et sur la copie imprimée (« Où sur le véhicule » reste sur une seule ligne).

**Procès-verbal de restitution.** Il affiche les valeurs de la remise à côté des valeurs à la restitution. Les dommages constatés à la remise sont repris avec la mention « à la remise », et les nouveaux dommages sont ajoutés. Un **Retour sans contact (le locataire a laissé le véhicule)** enregistre le moment où le locataire a laissé le véhicule ; si le procès-verbal n’est pas envoyé par e-mail, la boîte vous avertit. Vous pouvez enregistrer les objets trouvés dans le véhicule et passer la réservation à « terminée ». Un procès-verbal de restitution nécessite un procès-verbal de remise reçu par le locataire ; à défaut, vous indiquez une justification et elle est inscrite sur le procès-verbal.

**Remise.** Choisissez l’e-mail, une copie imprimée, ou les deux. En version imprimée, le contrat, l’avenant et le procès-verbal s’impriment sur une seule page, et **Marquer le contrat et le procès-verbal imprimés comme remis** les enregistre ensemble. Tant que la remise n’est pas confirmée, la boîte affiche « Scellé, pas encore remis au locataire », avec **Envoyer par e-mail** et **Imprimer**.

**Corrections.** Un procès-verbal remis ne peut pas être modifié. **Effectuer une correction (ouvre la version N)** ouvre une nouvelle version ; les justifications de la version précédente sont reprises, et la version précédente reste valide jusqu’à l’émission de la nouvelle. Une réservation annulée ou remboursée ne peut pas recevoir de nouveau procès-verbal.

Les modèles d’e-mail sont **Procès-verbal de remise du véhicule (Client)** et **Procès-verbal de retour du véhicule (Client)** ; ils indiquent le canal de contestation que vous avez défini comme contact en cas de panne et d’accident.

Sur les écrans étroits, les raccourcis de niveau de carburant (quart, moitié, trois quarts et plein) passent ensemble à la ligne suivante (depuis la 6.6.1).

## Véhicules des vendeurs (Pro)

Lorsqu’un véhicule appartient à un vendeur de **MHM Rentiva Pro**, les coordonnées de l’entreprise figurant sur ses documents restent celles du site. Les documents intitulent le bloc du site **Plateforme intermédiaire** et ajoutent une ligne **Propriétaire du véhicule** avec les coordonnées du vendeur : le nom du titulaire du compte (ou le nom public), la ville, ainsi que le centre des impôts et le numéro fiscal à 10 chiffres. Un numéro à 11 chiffres est un numéro d’identité personnel et ne figure jamais sur le document du locataire. Ces coordonnées sont déclarées par le vendeur lui-même et ne sont pas vérifiées ; le titulaire du compte est le champ de paiement, le nom affiché est donc celui saisi par le vendeur. La ligne est figée au moment du scellement du document.

Dans la boîte **Documents**, le personnel voit un avis : « Ce véhicule appartient à un vendeur. Les coordonnées de l’entreprise figurant sur ses documents sont celles du site. » Les sites sans vendeurs ne voient aucun changement. Ce fonctionnement continue après l’expiration d’une licence.

## Verrou de conservation

Avec **Conserver les documents de réservation (années)** supérieur à 0, une réservation qui a été menée à bien est conservée intégralement jusqu’à la fin de la durée de conservation que vous avez définie. Une réservation est considérée comme menée à bien lorsqu’un document a été remis au locataire, ou lorsqu’elle a été payée puis confirmée, mise en cours ou terminée.

**Ce que fait le verrou :**

- La réservation ne peut être ni placée dans la corbeille ni supprimée ; les liens de mise à la corbeille et de suppression ne sont pas affichés.
- Une demande d’effacement des données personnelles ne l’anonymise pas. La demande est clôturée en indiquant que la réservation est conservée jusqu’à une date donnée ; renouvelez la demande après cette date.
- Les actions groupées **Déplacer dans la corbeille**, **Supprimer définitivement** et **Vider la corbeille** ignorent les réservations verrouillées et un avis indique combien ont été conservées : « N réservations conservées jusqu’à la fin de la durée de conservation que vous avez définie (au plus tôt : date) ».
- Les entrées du journal des e-mails de la réservation sont également conservées (voir [Confidentialité et données personnelles](./privacy-personal-data.md)).

**Début et fin.** La durée est calculée à partir du dernier document, ou à partir du moment où la réservation a rempli les conditions pour la première fois (pour une réservation existant avant la mise à jour, à partir de la fin de la location). Réduire le nombre d’années ne raccourcit pas une date existante ; l’augmenter la prolonge à partir du dernier document. Une fois activé, le verrou est maintenu même si le statut ou le paiement est annulé par la suite.

**La ligne Conservation.** La boîte **Documents** affiche la date : « conservée jusqu’au » suivi de la date. Elle ne l’affiche que tant que la réservation est verrouillée ; une réservation non verrouillée n’affiche aucune date de conservation.

### Déverrouiller avec une justification

Un administrateur peut cliquer sur **Lever le verrou de conservation**, rédiger la **Justification** et confirmer avec **Lever le verrou**. N’utilisez cette option que lorsque les documents n’ont plus besoin d’être conservés, par exemple sur décision d’un tribunal ou d’une autorité, ou lorsqu’une réservation a été marquée comme payée par erreur. La levée est enregistrée avec votre nom, l’heure et la justification, et une note est ajoutée à l’historique de la réservation. Elle n’est pas possible tant que la location est en cours ; effectuez-la après la restitution du véhicule. Si un nouveau document est scellé ultérieurement, le verrou est rétabli.

:::caution Suppression de l’extension
Si vous supprimez MHM Rentiva avec **EFFACER TOUTES LES DONNÉES À LA DÉSINSTALLATION** activé, les réservations encore soumises à la durée de conservation que vous avez définie sont conservées avec leurs enregistrements. Le rapport de désinstallation vous indique leur nombre. Les autres données sont supprimées comme d’habitude. Voir [Maintenance](../02-core-configuration/maintenance.md).
:::

Ouvrir la page d’impression d’un contrat ne rétablit pas un verrou levé ; seul l’enregistrement le fait. Lorsque l’enregistrement de la liste des modifications rétablirait le verrou, le texte au-dessus du bouton **Enregistrer et imprimer** l’indique (depuis la 6.6.1).

## Réservations dont les données personnelles ont été effacées

Lorsque les données personnelles d’une réservation ont été effacées, ses boîtes n’ont plus de boutons et indiquent : « Les données personnelles de cette réservation ont été effacées ; aucun nouveau document ne peut être émis. » Si une copie était en cours d’envoi à ce moment-là et que l’effacement a eu lieu en premier, l’e-mail est envoyé mais aucune remise n’est enregistrée, et un avis le signale. Une demande d’effacement qui arrive pendant l’envoi d’un document bloque la réservation pendant environ deux minutes (« Cette demande est encore en cours de traitement. Réessayez dans quelques secondes. ») puis est relancée.

### Résumé de la section
- Les documents sont créés depuis l’écran de la réservation (**Documents**, **Remise et retour**) ; un document scellé n’est jamais modifié, seulement corrigé par une nouvelle version.
- Remettez chaque document par e-mail ou sur papier ; le mode test n’est jamais considéré comme une remise.
- Avec **Conserver les documents de réservation (années)** supérieur à 0, les réservations menées à bien ne peuvent être ni supprimées ni anonymisées avant la fin de la durée de conservation que vous avez définie. Levez le verrou avec une justification si nécessaire.
- Les réservations non enregistrées et celles dont les données personnelles ont été effacées ne reçoivent aucun nouveau document.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.2 | Les notes sur les dommages et défauts des procès-verbaux de remise et de restitution peuvent tenir sur plusieurs lignes. |
| 15.12.2026 | 6.6.1 | La page d’impression d’un contrat n’enregistre rien et ne rétablit pas un verrou de conservation levé ; **Enregistrer et imprimer** enregistre la liste des modifications ; une copie papier n’est confirmée qu’avec ses modifications actuelles ; une réservation placée dans la corbeille ne reçoit aucun document ni enregistrement de remise ; les raccourcis de carburant passent ensemble à la ligne sur les écrans étroits. |
| 14.12.2026 | 6.6.0 / Pro 6.8.0 | Création de la page : boîte des documents, procès-verbaux de remise et de restitution, véhicules des vendeurs, verrou de conservation. |

---
id: bookings
title: "Gestion des réservations"
sidebar_label: "Réservations"
sidebar_position: 6
slug: /features-usage/bookings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Les réservations constituent le cœur opérationnel et financier du système MHM Rentiva. Utilisez **MHM Rentiva > Réservations** pour suivre l’ensemble des réservations, créer de nouveaux enregistrements et gérer les flux financiers.

Pour les pages de panier et de validation de commande que voit le client (les libellés « Payer maintenant » et d’acompte, les comptes invités, les raisons pour lesquelles une commande impayée ne peut pas être payée), consultez [Paiements](../02-core-configuration/payments.md).

---

## 📊 Liste des réservations et filtres

En haut de la page, quatre cartes présentent l’état actuel de votre flotte :
- **Total des réservations :** toutes les réservations qui ne sont pas dans la corbeille, avec le nombre de réservations créées ce mois-ci.
- **En attente :** les réservations qui attendent encore une approbation ou un paiement, avec le nombre de réservations créées cette semaine.
- **Terminée :** les locations achevées, avec leur nombre pour ce mois-ci.
- **Valeur des réservations ce mois-ci :** le prix réservé (et non les sommes encaissées) des réservations confirmées, en cours et terminées créées ce mois-ci, ainsi que l’évolution par rapport au mois précédent.

Sous les cartes, une rangée de pastilles d’état filtre la liste : **Tous**, **En attente**, **Confirmée**, **En cours**, **Terminée** et **Annulé** sont toujours affichées, chacune avec son nombre. Les autres états (par exemple Remboursé) n’apparaissent que si au moins une réservation les possède.

À côté des pastilles, les listes déroulantes **Tous les paiements** et **Tous les moyens de paiement**, ainsi que les champs **ID de réservation** et **Plaque d’immatriculation**, permettent d’affiner la liste.
- Le filtre de paiement propose les mêmes états que la colonne **Paiement** : Impayé, En attente, Payé, Partiellement payé, Partiellement remboursé, Remboursé, Annulé, etc. Seuls les états possédés par au moins une réservation sont proposés.
- **Payé** ne renvoie pas les réservations avec acompte dont un solde reste dû ; celles-ci figurent sous **Partiellement payé**.
- Le filtre de paiement se combine avec la pastille d’état et fonctionne également dans la vue Corbeille.

**Colonnes de la liste :** Client, ID de réservation, Véhicule, Dates, Total, Montant de l’acompte, Solde restant, Paiement, État et Type de réservation. Un petit **M** à côté du type signale une réservation saisie manuellement. La colonne **Paiement** indique aussi le véritable moyen de paiement de la commande, par exemple votre passerelle de virement bancaire (depuis la version 6.6.0). Dans la colonne Paiement, le badge affiche Impayé ou En attente (jaune), Payé (vert), Partiellement payé (bleu), ou Remboursé / Échoué / Annulé (rouge). Les colonnes **ID de réservation**, **Type de réservation** et **Montant de l’acompte** sont masquées par défaut ; affichez-les via **Options de l’écran** en haut de la page. Le **Solde restant** d’une réservation annulée ou remboursée est affiché barré.

Sur une réservation **En attente**, la ligne comporte un lien **Approuver** qui la confirme sans ouvrir la réservation.

Tant qu’une durée de conservation est définie, les actions groupées **Déplacer dans la corbeille**, **Supprimer définitivement** et **Vider la corbeille** ignorent les réservations conservées, et la liste indique combien ont été conservées ainsi que la date la plus proche à laquelle elles pourront être supprimées (voir [Documents de location](../03-features-usage/rental-documents.md)).

(Pro) Lorsque votre licence inclut l’export, les administrateurs voient aussi un bouton **Exporter** dans la barre d’outils de la liste. Il ouvre l’écran d’export. Les éditeurs, ainsi que les sites sans la fonctionnalité d’export, ne le voient pas.

### Vue calendrier

Le sélecteur **Liste** / **Calendrier** au-dessus du tableau affiche les mêmes réservations sous forme de calendrier de flotte : une ligne par véhicule, une colonne par jour du mois sélectionné. Utilisez les flèches de mois pour naviguer d’un mois à l’autre ; les pastilles d’état et les filtres s’appliquent aussi au calendrier. Les véhicules sont classés selon leur prochaine prise en charge (réservations en attente ou confirmées, transferts compris), la plus proche en premier, sur l’ensemble des pages ; les véhicules sans réservation à venir suivent, par ordre de nom.

**Couleurs des cellules (légende) :**
- <span style={{color: '#f0c33c'}}>●</span> **En attente**
- <span style={{color: '#2f80c4'}}>●</span> **Confirmée**
- <span style={{color: '#37a24a'}}>●</span> **En cours**
- <span style={{color: '#b8bbc0'}}>●</span> **Terminée** (gris clair)
- Rayures diagonales rouges : **Jour bloqué** (un jour fermé dans l’écran de modification du véhicule)
- Blanc : **Disponible**

Les réservations annulées et remboursées n’occupent pas de véhicule ; elles ne sont donc pas colorées. Si vous choisissez la pastille **Annulé** dans le calendrier, la page vous invite à passer à la vue Liste.

Cliquez sur une cellule colorée pour ouvrir un récapitulatif comprenant le client, le véhicule, la plaque, les heures de prise en charge et de restitution, le prix total et un bouton **Modifier la réservation**. Lorsque plusieurs réservations tombent le même jour, elles sont toutes listées.

![Réservations > Vue calendrier, calendrier mensuel d’occupation](/img/docs/screens/bookings-calendar.webp)

![Récapitulatif de réservation ouvert depuis un jour réservé : client, véhicule, prise en charge et restitution avec les heures, total et date de création](/img/docs/screens/bookings-calendar-popup.webp)

---

## ➕ Nouvelle réservation

Utilisez **Ajouter une réservation** pour saisir les demandes reçues par téléphone ou en personne. L’en-tête de la page indique « ← Réservations · Nouvel enregistrement · ajouté par un administrateur ». Le formulaire comporte les sections suivantes :

1.  **Véhicule et client :** sélectionnez le véhicule, puis un client existant, ou choisissez **+ Créer un nouveau client** et renseignez le prénom, le nom, l’adresse e-mail et le téléphone.
2.  **Dates et durée :** date et heure de prise en charge et de restitution. La restitution doit être postérieure à la prise en charge.
3.  **Services supplémentaires :** cochez les services supplémentaires demandés par le client et définissez les quantités. Un service facturé à la journée est affiché multiplié par le nombre de jours de location.
4.  **Paiement et notes :** choisissez le **Type de paiement** (**Paiement intégral** ou **Acompte** ; Acompte est présélectionné), le **Moyen de paiement** (**Hors ligne** est présélectionné, ou **En ligne**), l’**État** (**En attente** ou **Confirmée** ; Confirmée est présélectionné) et d’éventuelles notes. Avec **En ligne**, une note indique que le lien de paiement est envoyé séparément.

Cliquez sur **Calculer le prix**. Le panneau de prix affiche le total du véhicule, les services supplémentaires et le total général ; avec un acompte, il affiche aussi les lignes **Acompte** et **Restant**. Cliquez ensuite sur **Créer la réservation**. Il n’y a pas de champ pour le nombre de personnes.

**Pays et région d’un nouveau client.** La carte du nouveau client comporte des champs facultatifs **Pays** et région. La liste des pays provient de WooCommerce (les pays vers lesquels votre boutique vend, le pays de la boutique étant présélectionné). Pour un pays disposant d’une liste de régions, vous choisissez dans cette liste ; pour un pays qui n’en a pas, vous saisissez la région ; pour un pays qui n’utilise pas de régions, ou dont la page de commande masque le champ région (par exemple Chypre, la Bosnie-Herzégovine, le Botswana), le champ n’est pas affiché. Les valeurs sont enregistrées dans le pays et la région de facturation WooCommerce du client.

**Compte client.** Lorsqu’un nouveau client est créé ici, il reçoit un e-mail pour définir son propre mot de passe, et le message de confirmation l’indique.

### Réservations payées en dehors du site

Une réservation que vous saisissez manuellement avec le moyen de paiement **Hors ligne** (espèces ou carte à la prise en charge, virement que vous vérifiez vous-même) n’a pas de date limite de paiement. Elle n’est pas annulée automatiquement à l’expiration du délai de paiement ni une fois le jour de prise en charge passé, et le client ne reçoit pas d’e-mail « délai de paiement expiré ». Une réservation saisie manuellement avec le moyen **En ligne**, ainsi que toute réservation effectuée sur le site, conserve sa date limite de paiement (**Délai de paiement (minutes)** sous **Réglages › Réservation**, utilisé avec **Activer l’annulation automatique**).

:::info Modifié dans la version 6.4.0
Les réservations hors ligne saisies manuellement étaient auparavant annulées par le nettoyage automatique. Lors de la mise à jour, les anciennes réservations annulées de cette manière bloquent à nouveau leur véhicule. Si un autre client a réservé ces dates entre-temps, la réservation est laissée telle quelle et un avertissement lié à cette réservation apparaît dans **Journaux**.
:::

### Limites de jours de location et panneau de prix {#rental-day-limits}

Depuis la version 6.7.0, le nombre minimum et maximum de jours de location (**Réglages › Gestion des véhicules**, et avec MHM Rentiva Pro les **Jours minimum** d’une période dans le [calendrier tarifaire](./pricing-calendar.md)) s’appliquent également aux réservations saisies par le personnel :

- **Calculer le prix** affiche un avertissement lorsque les dates sont en dehors des limites, et **Créer la réservation** est refusé.
- Si vous en avez convenu avec le client, cochez **Enregistrer en dehors des règles de location** sous les dates et enregistrez à nouveau. L’historique de la réservation indique qui l’a enregistrée et quelle règle n’a pas été respectée.
- Sur une réservation existante, la même vérification s’effectue lorsque vous modifiez le véhicule, les dates ou les heures. Une mise à jour qui ne modifie qu’une note ou l’état n’est pas concernée.

Le panneau de prix affiche une ligne **Différence selon le jour** lorsqu’une saison, une période spéciale ou un coefficient par jour de la semaine modifie le prix journalier. Elle remplace l’ancienne ligne week-end.

---

## 📝 Modifier la réservation (disposition de l’écran)

Ouvrez une réservation depuis la liste pour la modifier. L’en-tête indique « ← Réservations · Détails du client, du véhicule et du paiement ». La disposition par défaut est la suivante :

**Colonne de droite**
- **État de la réservation :** un bref récapitulatif (véhicule, jours, total), le bouton **Annuler la réservation** accompagné de la note « L’annulation lance le remboursement du montant payé et envoie une notification au client. », ainsi que les boutons habituels **Mettre à jour** et **Déplacer dans la corbeille**. Pour une commande qui contient aussi d’autres réservations ou produits, seule la part de cette réservation est remboursée (voir [ci-dessous](#shared-orders)).
- **Compte client :** le nom et l’adresse e-mail du client, un lien **Voir le profil client** et une ligne **Pays / région** (le pays et la région de facturation WooCommerce du client). Si aucun compte n’est lié et que la réservation comporte une adresse e-mail, **Créer un compte client** en crée un et le client reçoit un e-mail pour définir son mot de passe. Le bloc affiche aussi la ligne **Contrat de location** : **Accepté** avec la date et la version du texte, ou « Aucune acceptation (réservation par l’administration) » pour une réservation que vous avez saisie manuellement.
- **Justificatif de paiement :** affiché uniquement lorsque le client a téléversé un justificatif de virement bancaire. Voir [Justificatif du client](#customer-receipt).
- **Remboursement :** l’état du remboursement et les actions de remboursement. Voir [Annulation et remboursement](#cancellation-and-refund).
- **Envoyer un e-mail au client :** voir [Envoyer un e-mail au client](#send-email-to-customer).

**Colonne de gauche**
- **Modifier les détails de la réservation :** référence et type de réservation, véhicule, date et heure de prise en charge et de restitution, état, services supplémentaires avec leurs quantités, et notes particulières. Il n’y a pas de champ pour le nombre de personnes (une valeur déjà enregistrée est conservée).
- **Gestion des paiements :** montants, état du paiement, échéances, historique des paiements, historique de la réservation et saisie de notes (voir ci-dessous).
- **Documents** et **Remise et retour** (depuis la version 6.6.0) : le contrat de location de la réservation, les enregistrements d’avis de prépaiement, les enregistrements de remise et de retour, et le verrou de conservation. Voir [Documents de location](../03-features-usage/rental-documents.md). Ils ne sont pas disponibles sur une réservation qui n’a pas encore été enregistrée.

Les blocs peuvent être déplacés par glisser-déposer et la disposition est mémorisée pour chaque utilisateur ; l’ordre ci-dessus s’applique tant que vous ne les réorganisez pas.

**Badges d’état du paiement** dans le bloc Gestion des paiements : Payé est vert ; Partiellement payé, En attente et En attente de vérification sont jaunes ; Impayé, Échoué et Annulé sont rouges ; Remboursé et Partiellement remboursé sont bleus.

### Le véhicule est dans la corbeille

Si le véhicule de la réservation a été déplacé dans la corbeille ou n’est plus publié, la liste des véhicules l’affiche toujours comme sélectionné avec « — Dans la corbeille » à côté de son nom, et une note en dessous indique que les clients ne peuvent plus ouvrir sa page et que vous pouvez le restaurer depuis la liste des véhicules ou choisir un autre véhicule. Choisir un autre véhicule masque la note.

### Changer de véhicule

Vous pouvez transférer une réservation vers un autre véhicule avec **Mettre à jour**. Le résultat dépend des sommes en jeu :

- **Rien n’a encore été payé :** la réservation est traitée comme si elle avait été faite sur le nouveau véhicule et adopte les conditions de paiement du solde de ce véhicule. Sur un véhicule dont le solde restant se paie en ligne, elle devient une réservation à paiement intégral réglée par lien de paiement.
- **Un paiement a été encaissé ou est en cours** (par exemple un virement bancaire en attente, une commande non finalisée ou un paiement par carte pouvant être relancé) : la réservation conserve les conditions sous lesquelles elle a été payée, et le solde restant n’est pas perdu. Vous pouvez la transférer vers un autre véhicule du même type : vos propres véhicules entre eux, ou les véhicules des vendeurs entre eux. Avec MHM Rentiva Pro 6.7.2, la réservation d’un vendeur ne peut être transférée que vers les véhicules de ce même vendeur ; un transfert vers le véhicule d’un autre vendeur est refusé avec le message « Une réservation payée ne peut pas être transférée vers le véhicule d’un autre vendeur. Annulez-la et créez une nouvelle réservation. » (ou, tant qu’un paiement est en cours, un avis vous invitant à attendre le paiement ou à annuler sa commande).
- **Entre vos propres véhicules et ceux des vendeurs**, une réservation dont l’argent a été encaissé ou est en cours de versement n’est pas transférée. Le véhicule reste inchangé, le reste du formulaire est enregistré et un avis vous invite à attendre le paiement ou à annuler sa commande, ou, pour une réservation payée, à l’annuler et à en créer une nouvelle.

### Dates et jours fermés

La date et l’heure de restitution doivent être postérieures à la prise en charge. Si ce n’est pas le cas, le navigateur bloque l’enregistrement, et si une plage incorrecte parvient malgré tout au serveur, elle n’est pas enregistrée et les dates restent inchangées. Si le véhicule a des jours fermés pendant la période, la réservation est enregistrée et un avis les indique.

### Justificatif du client {#customer-receipt}

Lorsque le client a téléversé un justificatif de virement bancaire, le bloc **Justificatif de paiement** affiche le fichier (**Voir / Télécharger**), son état (Envoyé, Approuvé ou Rejeté), une **Note de l’administration** et les boutons **Approuver le justificatif** et **Rejeter le justificatif**.

---

## 🔄 Quand le prix est-il recalculé ?

**Mettre à jour** ne recalcule le prix que si un élément qui l’influence a changé : le véhicule, la date ou l’heure de prise en charge ou de restitution, ou les services supplémentaires et leurs quantités. Si vous modifiez uniquement l’état ou une note d’une réservation payée, son total et ses lignes de services supplémentaires restent inchangés.

Lorsque le prix change :
- **Le montant déjà encaissé est conservé.** Si vous prolongez une réservation payée ou en augmentez le prix, elle devient une réservation avec acompte : ce qui a été payé constitue l’acompte, la différence devient le **Solde restant**, et vous l’encaissez avec **Traiter le solde restant** ou en envoyant un lien de paiement.
- **Un nouveau total inférieur au montant encaissé n’est pas enregistré.** Le véhicule, les dates et les services supplémentaires restent tels qu’enregistrés (les notes et les autres champs sont enregistrés) et un message vous invite à annuler la réservation, à rembourser le paiement et à créer une nouvelle réservation.
- **Le total ne peut pas être modifié** tant qu’un lien de paiement du solde existe pour la réservation, lorsqu’une réservation remboursée obtiendrait un total plus élevé, lorsque la réservation a été payée en plusieurs devises ou dans une devise différente de celle de la boutique, ou lorsqu’elle a été payée dans une commande contenant aussi d’autres réservations ou produits. Le message indique le cas concerné ; pour modifier le prix dans ces cas, annulez la réservation et créez-en une nouvelle.

Pour une réservation avec acompte qui n’a pas du tout été payée (aucun paiement encaissé, aucune commande WooCommerce), un acompte en pourcentage suit le nouveau total au taux avec lequel la réservation a été effectuée : un acompte de 10 % reste égal à 10 % du nouveau total, et le solde restant est ajusté en conséquence. Le taux d’acompte actuellement défini dans les réglages ne s’applique pas à une réservation existante.

**Boutiques qui saisissent les prix hors taxes.** Lorsqu’une telle réservation est recalculée après le paiement de son acompte, le solde restant tient compte de la taxe de l’acompte, et l’écran de modification accepte tout nouveau total valide. Lorsque MHM Rentiva calcule le montant conservé après un remboursement, il compte le remboursement hors taxes. Un acompte à montant fixe, une réservation liée à une commande ou une réservation comportant un paiement conserve son acompte tel quel ; seul le solde restant suit le nouveau total.

---

## 💰 Acompte et paiement du solde

Le bloc **Gestion des paiements** affiche le **Type de paiement** (Acompte ou Paiement intégral), le **Moyen de paiement** (En ligne ou Hors ligne), le **Montant total**, le **Montant de l’acompte**, le **Solde restant**, les **Jours de location** et le **Type d’acompte**, suivis de l’état du paiement, de la **Politique d’annulation** (l’échéance et la possibilité ou non d’annuler encore la réservation) et de la **Date limite de paiement**.

Une réservation avec acompte dont l’acompte est payé mais qui doit encore un solde affiche **Partiellement payé** dans le bloc et dans la liste. Une réservation effectuée avant l’existence du système d’acompte affiche une note indiquant que les informations d’acompte ne sont pas disponibles.

**Boutons :**
- **Marquer le paiement comme reçu :** pour une réservation En attente ou Confirmée et pas encore payée (par exemple un virement bancaire que vous avez vérifié). Il marque le paiement comme reçu et confirme la réservation.
- **Traiter le solde restant :** pour une réservation avec acompte dont l’acompte est payé et dont un solde reste dû. Il enregistre le solde comme encaissé ; la réservation devient Confirmée, ou Terminée si la location est déjà achevée.
- **Envoyer le lien de paiement :** envoie par e-mail au client un lien de paiement pour le solde restant. Il n’est pas proposé lorsque l’acompte a été payé en dehors de WooCommerce ; utilisez alors **Traiter le solde restant**.
- **Annuler sans remboursement :** uniquement sur une réservation dont le solde restant se paie en ligne (voir [Solde restant](../02-core-configuration/payments.md#remaining-payment)), une fois expiré le délai accordé au client pour payer. Vous devez saisir un motif pour l’historique de la réservation ; une demande sans motif est refusée (« Saisissez d’abord le motif pour l’historique de la réservation. »). Ce que le client a payé est conservé et le client reçoit l’e-mail d’annulation.

Sur une réservation dont le solde restant se paie en ligne, **Marquer le paiement comme reçu** et **Traiter le solde restant** ne sont pas affichés, et le client ne peut pas téléverser de justificatif : chaque paiement passe par une commande WooCommerce. Si une somme reste due après la remise du véhicule, le bloc affiche une ligne **Dette impayée** ; envoyez un lien de paiement au client.

**Réservations annulées et clôturées** (depuis la version 6.6.1)

- **Traiter le solde restant** et **Marquer le paiement comme reçu** sont masqués sur une réservation annulée, remboursée, non présentée ou placée dans la corbeille, et une demande envoyée malgré tout est refusée. Rouvrez d’abord la réservation.
- Lorsque **Traiter le solde restant** enregistre le solde, une réservation remise (en cours) ou terminée conserve son état ; une réservation en attente ou confirmée devient Confirmée, ou Terminée si sa location est déjà achevée. Une réservation en attente n’est confirmée que si le véhicule est encore libre pour ses dates.
- **Marquer le paiement comme reçu** s’affiche aussi lorsqu’une réservation attend un paiement et lorsqu’un justificatif de paiement attend une vérification. Il est masqué dès que la réservation est remise ou clôturée.

### Demandes de location : paiement à la prise en charge {#rental-requests}

Avec le [paiement à la prise en charge](../02-core-configuration/payments.md#pay-at-pickup), une réservation provenant du site arrive sous forme de demande et rien n’est payé en ligne.

| Dans la liste | Signification |
| :--- | :--- |
| **En attente**, avec « jusqu’au … » en dessous | La demande attend votre réponse. La ligne comporte **Approuver** et **Refuser**. |
| **À régler à la prise en charge** | Rien n’a encore été payé. La totalité du montant figure sous **Solde restant**. |
| **Paiement non marqué** | L’heure de prise en charge est passée et personne n’a marqué le paiement. |
| **Payé** | Vous avez marqué le paiement comme reçu. |

Le bloc **Gestion des paiements** n’affiche que l’étape suivante requise par la réservation : **Approuver la demande** et **Refuser la demande**, puis **Marquer le paiement comme reçu**, puis **Retirer la marque de paiement**.

- **Les réservations que vous saisissez manuellement** pour vos propres véhicules suivent les mêmes règles tant que ce type de paiement est sélectionné : la totalité du montant est due à la prise en charge, et aucun acompte ni lien de paiement n’est proposé. Elles n’ont pas de limite de temps ; une réservation En attente bloque le véhicule jusqu’à ce que vous la modifiiez.
- **Une demande payée qui n’a pas pu être approuvée.** Si vous marquez la commande comme payée dans WooCommerce alors que les dates sont déjà prises, la réservation reste En attente et le bloc en indique la raison. Modifiez les dates ou le véhicule pour le même prix et approuvez-la, ou refusez-la et rendez l’argent manuellement.
- **Un véhicule parmi plusieurs :** refuser ou annuler une réservation d’une demande n’affecte pas les autres.

### Le client paie le solde restant

Pour une réservation avec acompte, le client peut cliquer sur **Payer le solde restant** dans **Mon compte**, dans le détail de la réservation. Une petite commande WooCommerce est créée pour le montant dû et le client la paie avec n’importe quel moyen de paiement actif sur votre site. Si l’acompte a été payé en dehors du site, la page indique à la place que vous contacterez le client pour encaisser le solde. Si le solde restant se paie à la prise en charge et que l’acompte n’a pas encore été encaissé (aucun paiement enregistré et aucune commande WooCommerce payée), le bouton n’est pas affiché et le client lit « Votre acompte n’a pas encore été reçu. Nous vous contacterons au sujet du paiement. » ; vous pouvez toujours envoyer un lien de paiement depuis le bloc d’acompte.

- Seul le lien de paiement actuel de la réservation accepte un paiement. Un lien plus ancien indique que le montant n’est plus à jour et que le client doit en demander un nouveau. Une carte refusée peut être réessayée sur le même lien.
- Si la commande du solde restant échoue ou est annulée, la réservation n’est pas annulée. Si une commande de solde payée est annulée ultérieurement, l’argent reste sur cette commande ; c’est à vous de le rembourser ou de le restaurer.
- Un paiement via le lien actuel ne solde le compte que s’il couvre la totalité du montant dû. Une commande payée antérieurement puis repassée à l’état payé (par exemple depuis En attente ou Annulée) n’efface jamais une dette ajoutée plus tard ; un avertissement indique que son paiement a été reçu avant le changement d’état. Un lien créé par la version 6.3 ou antérieure suit la même règle ; sur une boutique avec taxes, un tel ancien lien peut déclencher cet avertissement.
- Si un paiement arrive pour un montant qui n’est plus à jour, le solde restant n’est pas remis à zéro. Un avertissement reste affiché sur l’écran de modification de la réservation avec le numéro de commande, le montant encaissé et le solde restant, jusqu’à ce que vous cliquiez sur **J’ai vérifié** ; corrigez le solde manuellement.

:::info Modifié dans la version 6.4.0
Un lien de paiement du solde créé avant la mise à jour peut être refusé lors de la commande en raison de différences de taxes ou de devise. Le client demande alors un nouveau lien.
:::

**Argent reçu via un lien de paiement remplacé** (depuis la version 6.6.1)

- Lorsqu’une réservation dont le solde se paie à la prise en charge est recalculée, un nouveau lien de paiement est créé et l’ancien n’est pas annulé. Un paiement via l’ancien lien est toujours refusé, mais si un paiement avait déjà commencé et aboutit plus tard, cet argent est pris en compte dans le montant payé et remboursable de la réservation.
- Le personnel voit un avertissement qui nomme la commande (« un paiement est arrivé via la commande n° N, qui n’a plus de lien de paiement ; veuillez la vérifier »). Une commande payée de ce type remplace un paiement que vous avez enregistré manuellement ; vérifiez-la donc lorsque vous voyez l’avertissement.
- Tant que cette commande reste payée, l’argent que vous avez enregistré manuellement sur la réservation n’est plus pris en compte, et un remboursement effectué sur la commande remplace un remboursement enregistré manuellement. L’avertissement le précise.
- Rembourser les deux commandes dans WooCommerce enregistre le total dans l’historique des remboursements de la réservation.
- Un ancien lien impayé et abandonné n’empêche plus de changer de véhicule ou de vendeur. Une ancienne commande en attente d’un virement bancaire l’empêche toujours : annulez cette commande si le virement n’arrivera pas.
- Dans **Mon compte**, la chronologie de la réservation affiche les commandes de solde restant comme **Solde payé**, y compris lorsque c’est la première commande qui a été payée.

---

## 🧾 Historique de la réservation

Le bloc **Gestion des paiements** se termine par l’**Historique de la réservation**.

- **Ajouter une note :** rédigez une note, choisissez le **Type** (**Note** ou **Contact client**) et cliquez sur **Ajouter une note**. Une note vide est refusée sans bloquer **Mettre à jour**, et le résultat s’affiche dans le bloc. MHM Rentiva rédige lui-même les lignes d’état, de paiement et système.
- **Historique :** les plus récentes en premier, chaque ligne avec son type (Note, Changement d’état, Mise à jour du paiement, Contact client, Système), sa date et le nom de l’auteur (« Par »). Les lignes rédigées par les tâches automatiques affichent **Système**. Seules les cinq dernières sont dépliées ; les autres se trouvent derrière « + N entrées supplémentaires ».
- Chaque changement de paiement correspond à une ligne, par exemple « Paiement : En attente → Partiellement payé ». L’approbation de l’acompte, le paiement du solde, une commande WooCommerce, un remboursement, une annulation automatique, un recalcul du prix lors de **Mettre à jour** et un changement de type de paiement génèrent tous une telle ligne.
- Autres lignes : la clôture de la remise en main propre d’un remboursement, le motif lorsqu’aucun remboursement n’est dû, un e-mail envoyé au client, et la création ou l’envoi par e-mail du lien de paiement du solde.
- Les notes sont incluses dans l’export des données personnelles du client. La chronologie de Mon compte du client n’affiche pas les lignes de paiement.

---

## ❌ Annulation et remboursement {#cancellation-and-refund}

**Annuler la réservation** dans le bloc **État de la réservation** annule une réservation En attente ou Confirmée. Cela lance le remboursement de ce qui a été payé (sauf dans une [commande partagée](#shared-orders)) et envoie une notification au client et à l’administrateur. Une location déjà commencée ne peut pas être annulée ici.

Choisir **Annulé** dans la liste **État** et cliquer sur **Mettre à jour** produit exactement le même effet. Les autres modifications effectuées en même temps dans le formulaire ne sont pas enregistrées, et l’écran l’indique (« modifiez d’abord la réservation, puis annulez-la »). Un utilisateur sans droits sur les opérations financières ne voit pas **Annulé** dans la liste des états.

**Délai d’annulation.** Le délai est compté à rebours à partir de la prise en charge (**Réglages › Réservation › Délai d’annulation (heures)**). Un client ne peut plus annuler une fois ce délai passé. L’annulation par l’administrateur ignore le délai et rembourse la totalité du solde remboursable, sauf dans une [commande partagée](#shared-orders). Dans le bloc Gestion des paiements, les phrases « Cette réservation peut être annulée. » et « Le délai d’annulation est dépassé. » n’apparaissent que sur les réservations ouvertes ; les réservations annulées, terminées et remboursées n’affichent que les lignes d’échéance.

**Bloc Remboursement.** Sa première ligne est **État du remboursement :** (par exemple Remboursement en cours, En attente de remise en main propre, Remise en main propre confirmée, Remboursé via la passerelle de paiement, Aucun remboursement n’était dû).
- **Traiter le remboursement** apparaît pour une réservation annulée présentant un solde remboursable ; il effectue ou relance le remboursement. Si une partie de l’argent a déjà été rendue, il propose le reste.
- Une réservation WooCommerce payée et non annulée affiche « Il peut être remboursé depuis l’écran de commande WooCommerce. »
- Pour l’argent hors ligne, le bloc affiche **Canal**, **Payé**, **Déjà remboursé** et **Reste remboursable**.

**Remise en main propre (espèces, virement bancaire).** Lorsque le remboursement est restitué manuellement, l’état indique **En attente de remise en main propre**. Une fois l’argent remis, saisissez si vous le souhaitez une **Référence de paiement (facultatif)** et cliquez sur **Confirmer la remise en main propre**. L’historique de la réservation l’enregistre et, lorsqu’une référence est saisie, le client reçoit un e-mail indiquant que le remboursement lui a été remis avec cette référence. Pour un remboursement restitué manuellement, le client reçoit l’e-mail de MHM Rentiva « le remboursement vous sera remis manuellement » et non l’e-mail « commande remboursée » de WooCommerce ; lorsque l’e-mail de MHM Rentiva est désactivé ou qu’il n’y a pas d’adresse, celui de WooCommerce est conservé. Un remboursement restitué via la passerelle de paiement conserve l’e-mail de WooCommerce.

**À vérifier.** Lorsqu’une annulation automatique trouve une commande payée sans qu’aucun mouvement d’argent n’ait eu lieu, l’état indique **À vérifier**. **Annuler et lancer le remboursement** annule la réservation et lance le remboursement. **Aucun remboursement n’est dû** clôture la vérification ; vous devez indiquer le motif dans **Pourquoi aucun remboursement n’est-il dû ?**, et il est enregistré dans l’historique. Si la réservation est déjà annulée, remboursez d’abord la commande payée depuis l’écran de commande WooCommerce. Dans une [commande partagée](#shared-orders), remboursez uniquement la ligne de cette réservation.

Depuis la version 6.6.0, une réservation passe aussi à l’état **À vérifier** lorsque vous annulez sa commande payée dans WooCommerce (voir [Commandes payées annulées et vérification des remboursements](../02-core-configuration/payments.md#-cancelled-paid-orders-and-refund-review)). Tant que des réservations sont en attente, la liste des réservations affiche un avis permanent indiquant leur nombre, par exemple « 1 réservation attend une vérification de remboursement : elle détient de l’argent payé qui nécessite votre décision », ainsi qu’un lien vers la liste filtrée sur ces réservations.

### Une commande avec plusieurs réservations ou produits {#shared-orders}

Un client peut payer deux locations, ou une location et un produit de la boutique, dans une seule commande. Depuis la version 6.10.0, **l’annulation de l’une de ces réservations ne rembourse que sa propre part**, par le moyen de paiement de la commande, et n’affecte pas les autres réservations. Le bloc **Remboursement** affiche le montant avant l’annulation. Un moyen de paiement qui ne peut pas renvoyer l’argent lui-même, comme un virement bancaire, laisse la part à l’état **En attente de remise en main propre**.

**Quand une personne décide.** Si la part ne peut pas être déterminée avec certitude, rien n’est remboursé automatiquement. Avec Pro, c’est aussi le cas lorsque la commande contient la réservation d’un autre vendeur. La réservation annulée vous attend alors à l’état **À vérifier** :

1. Ouvrez la réservation. Le bloc **Remboursement** indique chaque commande et le montant qui correspond à cette réservation, par exemple « Commande n° 123, uniquement la ligne de cette réservation : … ».
2. Suivez ce lien vers l’écran de commande WooCommerce et remboursez **la ligne de cette réservation**, de ce montant. Ne remboursez pas la commande entière.
3. Revenez à la réservation. Ce qu’affiche désormais le bloc dépend de l’émetteur du remboursement :
   - Le moyen de paiement l’a renvoyé : **À vérifier — le paiement de cette réservation a été remboursé**. Il ne reste rien à payer.
   - WooCommerce l’a seulement enregistré (le bouton de remboursement manuel, un virement bancaire) : **À vérifier — le remboursement est enregistré ; vérifiez que l’argent a été envoyé**. Vérifiez que le montant est bien parvenu au client ; si ce n’est pas le cas, remettez-le manuellement. N’enregistrez pas le remboursement une seconde fois.
4. Rédigez une courte note et cliquez sur **Clôturer la vérification**. L’historique de la réservation l’enregistre.

**Remboursez toujours une ligne.** Un montant saisi sans choisir de ligne n’est attribué à aucune réservation, et les réservations de cette commande sont placées en vérification de remboursement. La commande reçoit une note. Si l’argent était destiné à une réservation, supprimez ce remboursement et saisissez-le de nouveau sur la ligne de cette réservation avec le bouton de remboursement manuel : il n’envoie pas d’argent une seconde fois.

Mon compte, les e-mails et les écrans de réservation affichent ce qui a été payé et remboursé pour cette réservation, et non pour la commande entière.

**Le remboursement a été envoyé, mais la commande n’en garde aucune trace.** Vous voyez ce message lorsque le moyen de paiement a envoyé l’argent et que WooCommerce n’a pas pu enregistrer le remboursement. Ne remboursez pas une seconde fois : vérifiez auprès du moyen de paiement, puis enregistrez-le manuellement sur la commande. D’ici là, MHM Rentiva ne lance aucun autre remboursement sur cette commande.

**Remboursement depuis l’écran de commande WooCommerce.** Si une commande y est intégralement remboursée :
- Une réservation qui n’a pas commencé (En attente, En attente de paiement, Confirmée) est annulée et ses dates sont libérées ; l’état du paiement devient Remboursé.
- Une location terminée reste à l’état **Remboursé**.
- Une location en cours conserve ses dates, car le véhicule est chez le client ; c’est à vous de la clôturer.
- Le client reçoit un seul e-mail de remboursement, et aucun e-mail distinct « réservation annulée ».

**Un remboursement qui n’aboutit que partiellement** (depuis la version 6.6.1). Lorsqu’un remboursement portant sur plusieurs commandes ne réussit que partiellement, l’écran affiche un avertissement jaune avec le montant restitué, au lieu d’un échec en rouge, et la page ne se recharge pas automatiquement. Consultez le bloc de remboursement pour connaître ce qui reste dû.

**Une commande qui n’est pas encore payée.** Depuis la version 6.9.0, l’annulation d’une réservation d’une telle commande ne retire que sa ligne ; le client paie le reste. La commande reçoit une note. Si le client avait déjà commencé un paiement à ce moment-là, celui-ci peut encore arriver pour le montant précédent : comparez le total de la commande avec celui de votre prestataire de paiement. WooCommerce ne rembourse pas plus que le total de la commande ; restituez donc la différence depuis le tableau de bord du prestataire de paiement.

---

## ✉️ Envoyer un e-mail au client {#send-email-to-customer}

Le bloc **Envoyer un e-mail au client** affiche le nom et l’adresse e-mail du client, puis :
1.  **Type d’e-mail :** **Confirmation de réservation**, **Rappel de réservation**, **Annulation de réservation** ou **Message personnalisé**.
2.  **Objet** et **Message :** choisir un type remplit ces deux champs à partir du modèle correspondant dans **Réglages → Modèles d’e-mail** ; vous pouvez les modifier avant l’envoi (changer de type à nouveau demande confirmation avant de remplacer vos modifications). **Message personnalisé** démarre vide et nécessite un objet et un message.
3.  **Envoyer l’e-mail.**

Le type **Annulation de réservation** remplit l’objet et le message, puis envoie l’e-mail. Si le client a désactivé les notifications automatiques, le bloc l’indique ; un e-mail que vous envoyez ici part tout de même. Un e-mail envoyé est consigné dans l’historique de la réservation.

---

## 🆔 Identifiant affiché

Les listes et widgets de réservation affichent le numéro de commande WooCommerce lorsque l’intégration WooCommerce est active ; sinon, ils affichent le numéro propre à la réservation. Ainsi, le numéro que voit le client est identique à celui du panneau d’administration.

---

### Résumé de la section
- Filtrez la **liste** par état, paiement, moyen, ID de réservation ou plaque, ou passez au **Calendrier**.
- **Nouvelle réservation** permet de saisir les demandes par téléphone et les clients sans rendez-vous ; les réservations hors ligne que vous saisissez ne sont jamais annulées automatiquement.
- **Mettre à jour** ne recalcule le prix que si un élément du prix change et ne diminue jamais le montant encaissé.
- Suivez les acomptes et les soldes dans **Gestion des paiements** ; utilisez **Traiter le solde restant** ou **Envoyer le lien de paiement**.
- **Annuler la réservation** et **Annulé + Mettre à jour** ont le même effet et lancent le remboursement, sauf dans une commande partagée avec d’autres réservations ou produits.
- L’**Historique de la réservation** enregistre chaque modification de paiement, d’état et d’e-mail.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Une réservation annulée rembourse sa propre part d’une commande partagée ; un remboursement envoyé mais absent de la commande est signalé et n’est pas renvoyé. |
| 29.12.2026 | 6.9.0 | Demandes de location : approuver ou refuser, marquer le paiement et retirer la marque. |
| 27.12.2026 | 6.8.0 | L’annulation d’une réservation d’une commande partagée ne rembourse plus la commande : remboursez sa ligne, puis clôturez la vérification. |
| 23.12.2026 | 6.7.0 | Limites de jours de location pour les réservations saisies ou modifiées par le personnel, **Enregistrer en dehors des règles de location**, et ligne Différence selon le jour. |
| 15.12.2026 | 6.6.2 | L’avertissement relatif à un paiement via un lien de paiement du solde remplacé précise aussi que l’argent et les remboursements enregistrés manuellement sont remplacés par la commande payée. |
| 15.12.2026 | 6.6.1 | Boutons de paiement masqués sur les réservations annulées, remboursées, non présentées et placées dans la corbeille ; l’enregistrement du solde conserve l’état d’une réservation remise ou terminée ; **Marquer le paiement comme reçu** également sur les réservations en attente de paiement ; remboursement partiel affiché sous forme d’avertissement ; argent reçu via un lien de paiement du solde remplacé pris en compte et remboursé ; **Solde payé** dans la chronologie de Mon compte. |
| 14.12.2026 | 6.6.0 | Avis de vérification des remboursements et liste filtrée, véritable moyen de paiement dans la liste, blocs Documents et Remise et retour, réservations conservées ignorées par la mise à la corbeille et la suppression groupées. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Annuler sans remboursement exige aussi un motif côté serveur ; pas de Payer le solde restant avant l’encaissement de l’acompte ; une réservation payée reste chez son vendeur (Pro). |
| 02.12.2026 | 6.5.1 | Vue calendrier triée par prise en charge la plus proche ; colonnes ID, Type et Acompte masquées par défaut ; solde restant barré. |
| 01.12.2026 | 6.5.0 | Paiement du solde en ligne dans l’écran de modification (Annuler sans remboursement, boutons masqués), changement de véhicule pendant un paiement en cours, recalcul hors taxes, règle des commandes de solde restant, et bouton Exporter (Pro). |
| 18.11.2026 | 6.4.0 | Cartes, filtres et calendrier de flotte de la liste des réservations ; disposition des écrans de nouvelle réservation et de modification ; bloc Gestion des paiements avec historique ; règles de recalcul du prix ; annulation et remboursement depuis l’écran de modification ; confirmation de remise en main propre ; les réservations manuelles hors ligne ne sont plus annulées automatiquement. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 27.03.2026 | 4.23.0 | Documentation des informations horaires de la fenêtre contextuelle du calendrier, de l’identifiant affiché et des hooks d’état. |
| 19.03.2026 | 4.21.2 | Liste des réservations, calendrier, saisie manuelle et gestion des paiements réécrits d’après l’interface réelle. |
| 18.03.2026 | 4.21.0 | Création de la version initiale. |

---
id: vip-transfer
title: "Module de transfert VIP"
sidebar_label: "Transfert VIP"
sidebar_position: 10
slug: /features-usage/vip-transfer
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page décrit une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en plus de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Le module de transfert VIP est conçu pour gérer les services de transport avec chauffeur (transferts aéroport, trajets interurbains, etc.) séparément des locations de véhicules classiques. Ce module repose sur une tarification par itinéraire et un contrôle de la capacité.

---

## Lieux et itinéraires

Utilisez **MHM Rentiva > Localisations** pour définir les points que vous desservez et les prix entre eux. L’écran comporte deux onglets :

1. **Localisations :** les lieux où les transferts commencent ou se terminent (aéroport, hôtel, centre-ville, etc.), voir [Gestion des localisations](./locations.md).
2. **Itinéraires :** la liaison entre deux lieux, avec un prix fixe ou un prix au kilomètre, une fourchette de prix pour les vendeurs et la possibilité d’ajouter le trajet retour en une seule étape, voir [Itinéraires de transfert](./transfer-routes.md).

Une localisation utilisée, ainsi qu’un itinéraire proposé par un véhicule, ne peuvent pas être supprimés.

---

## Capacité et compatibilité des véhicules

Le facteur le plus déterminant dans les réservations de transfert est le nombre de passagers et de bagages.
- **Nombre de passagers :** le filtrage se base sur le nombre de places assises indiqué dans la fiche du véhicule.
- **Capacité de bagages :** le nombre de bagages indiqué dans le formulaire de réservation est comparé au volume de bagages du véhicule.

:::warning Important
Si un véhicule est un « Minibus VIP » d’une capacité de 8 personnes, il n’apparaîtra pas dans les résultats lorsqu’un groupe de 10 personnes effectue une recherche.
:::

---

## Recherche par itinéraire

- Les véhicules sont filtrés selon les itinéraires correspondant aux points de prise en charge et d’arrivée sélectionnés.
- Si un prix vendeur existe, il est utilisé ; sinon, le prix de l’itinéraire s’applique.
- La capacité en passagers et en bagages est vérifiée automatiquement.

---

## Ce que voit le client

1. **Recherche :** la [barre de recherche](./shortcodes/transfer-search.md) comporte **De** et **Point d'arrivée** (avec un bouton pour les inverser), **Date**, **Heure** et un bouton **Passagers et bagages** qui ouvre les compteurs d’adultes, d’enfants, de grands bagages et de petits bagages.
2. **Résultats :** la [page de résultats](./shortcodes/transfer-results.md) affiche l’itinéraire et la recherche, avec **Modifier la recherche**, un filtre par type de véhicule, un tri par prix ou par capacité, et un affichage en liste ou en grille. Chaque véhicule dispose de sa propre carte avec le prix total et, pour plusieurs passagers, le prix par personne. Un véhicule proposé par un vendeur porte une étiquette **Concessionnaire** avec le nom du vendeur (un lien vers son profil) et sa note.
3. **Services supplémentaires et vol :** **Sélectionner** ouvre la fenêtre **Complétez votre trajet**. Pour une prise en charge à l’aéroport, elle demande d’abord le numéro de vol ; en dessous, les services supplémentaires pour les transferts sont listés avec leurs prix et un total mis à jour en continu. **Continuer sans services supplémentaires** ignore les services facultatifs ; les services obligatoires sont tout de même ajoutés.
4. **Paiement :** le véhicule et ses services supplémentaires sont ajoutés au panier WooCommerce. L’acompte est affiché dans le panier et lors de la validation de commande.
5. **Confirmation :** une réservation de type « Transfert » apparaît dans le panneau d’administration.

Les cartes des [itinéraires populaires](./shortcodes/popular-routes.md) de votre page d’accueil mènent à cette recherche avec l’itinéraire déjà choisi.

### Services supplémentaires de transfert

Un service supplémentaire de transfert est un service supplémentaire normal dont le type est **Transfert uniquement** ou **Les deux**.

- **Quantité maximale :** lorsque la **Quantité maximale** d’un service supplémentaire est supérieure à 1, la fenêtre affiche un sélecteur de quantité, et le prix est multiplié par celle-ci. La ligne du panier et de la commande indique, par exemple, « Siège enfant × 2 ».
- **Siège enfant :** sur l’écran de modification du service supplémentaire, cochez **Siège enfant : pour un transfert avec enfants, coché d'avance**. Lorsque la recherche inclut des enfants, ce service est déjà coché, avec un siège par enfant dans la limite de sa quantité maximale, même lorsqu’il est obligatoire. Le client peut le décocher. La **Note pour le client** située en dessous est affichée avec le service ; si vous la laissez vide, une note sur la règle légale est affichée (les enfants de moins de 150 cm et de 36 kg doivent utiliser un siège enfant, et ceux de plus de 135 cm peuvent utiliser la ceinture de sécurité à l’arrière).

---

## ✈️ Prise en charge à l’aéroport {#airport-pickup}

Lorsqu’un transfert commence dans une localisation de type **Aéroport**, la réservation peut comporter un numéro de vol et une période d’attente gratuite, et un retard de vol signalé décale la prise en charge.

### Réglages

Dans **MHM Rentiva > Réglages > Réglages des transferts**, la section **Prise en charge à l’aéroport** comprend :

- **Attente gratuite (minutes) :** la durée pendant laquelle le chauffeur attend sans frais après l’heure d’atterrissage. 0 signifie aucune attente gratuite. La valeur maximale est 240.
- **Frais d’attente après la durée gratuite :** un montant par tranche de 15 minutes, dans la devise du site. Il est affiché à titre informatif uniquement et payé au chauffeur ; le site ne l’encaisse pas. Laissez-le vide pour masquer la ligne de frais.
- **Demander le numéro de vol :** affiche un champ facultatif pour le numéro de vol.

Les modifications s’appliquent uniquement aux nouvelles réservations. Une réservation conserve les conditions d’attente présentées au client.

### Ce que voit le client

Dans la fenêtre **Complétez votre trajet**, une prise en charge à l’aéroport affiche **Votre vol** avec le champ facultatif **Numéro de vol** (code de la compagnie et numéro, par exemple TK 1984). En dessous, le client lit qu’un vol retardé décale la prise en charge sans frais, combien de minutes gratuites sont incluses et le tarif de l’attente supplémentaire. Le numéro de vol est enregistré dans la réservation. Si vous désactivez **Demander le numéro de vol**, aucun numéro n’est demandé ni conservé.

Le temps d’attente est bloqué dans le calendrier du véhicule, mais l’heure de fin de réservation présentée au client ne l’inclut pas.

### Signaler un retard

Un administrateur signale un retard depuis la boîte **Signaler un retard** de l’écran de la réservation. Cette boîte apparaît sur les prises en charge à l’aéroport en attente ou confirmées, jusqu’à ce que l’heure de prise en charge prévue plus l’attente gratuite soit dépassée. Le vendeur du véhicule peut faire de même avec **Signaler un retard** sur la page de la réservation dans le tableau de bord vendeur ; un vendeur dont le compte n’est pas actif ne le peut pas.

1. Saisissez la **Nouvelle heure d’atterrissage estimée** (date et heure). La date commence au jour prévu ; modifiez-la pour un atterrissage après minuit. Elle ne peut pas être antérieure à l’heure prévue.
2. Ajoutez éventuellement une note.
3. La boîte affiche un aperçu de la nouvelle heure de prise en charge et indique si elle **chevauche** la réservation suivante du véhicule, temps tampon compris.
4. **Enregistrer le retard.** La réservation est enregistrée même en cas de chevauchement. **Supprimer le retard** rétablit la réservation.

La prise en charge et la restitution sont décalées ensemble au sein de la réservation. Aucun e-mail n’est envoyé au client ; **Mon compte** affiche l’heure de prise en charge prévue et la nouvelle. Modifier manuellement les dates de la réservation, ou lui attribuer un autre véhicule, supprime l’enregistrement du retard.

### Chevauchements avec la réservation suivante

Lorsqu’un retard empiète sur la réservation suivante du même véhicule :

- l’administrateur et le vendeur reçoivent un e-mail (« Un retard de vol empiète sur la réservation n°… »),
- la liste des réservations affiche un encadré, et l’entrée de menu **Réservations** un compteur,
- la boîte **Opérations de transfert** du tableau de bord WordPress liste les chevauchements et les prises en charge à l’aéroport des prochaines 24 heures.

Un nouveau chevauchement est également signalé lorsqu’une modification du temps tampon en est la cause.

:::tip Utilisez un cron système
Les vérifications de chevauchement et les rappels ci-dessous s’exécutent via WP-Cron, qui ne fonctionne que lorsque le site reçoit des visiteurs. Sur un site peu fréquenté, configurez un véritable cron système (par exemple `wp cron event run --due-now` toutes les minutes).
:::

### Attribuer un autre véhicule à la réservation suivante

Un chevauchement peut être résolu en déplaçant la réservation suivante vers un autre véhicule. Ouvrez la réservation qui chevauche (depuis l’écran de la réservation, la liste ou la boîte du tableau de bord) et choisissez **Attribuer un véhicule**. L’administrateur, ou le vendeur actif propriétaire du véhicule, peut le faire pour une réservation en attente ou confirmée qui n’a pas commencé.

- La fenêtre liste les véhicules qui conviennent, marqués **Même classe** ou **Classe supérieure**. Les véhicules qui ne conviennent pas sont listés sous **Non proposés** avec la raison. Un véhicule convient lorsqu’il appartient à la même flotte (le même vendeur, ou celle du site), se trouve dans la même ville, a la même transmission et au moins autant de places, est de classe identique ou supérieure (aucun véhicule avec un prix journalier inférieur) et est disponible aux dates de la réservation, temps tampon compris.
- Le paiement du client et les revenus du vendeur ne changent pas.
- Le client reçoit un e-mail avec **J’approuve** et **Je n’approuve pas**. Les boutons ouvrent une page d’approbation (sans connexion nécessaire) où le client donne sa réponse ; la même réponse peut être donnée dans Mon compte. Le lien fonctionne jusqu’à l’heure de prise en charge.
- La réservation reste **Confirmée**, avec un badge à côté : **Changement de véhicule en attente d’approbation**, **Client approuvé**, **Client non approuvé** ou **Sans réponse, le nouveau véhicule est maintenu**.
- Si le client refuse, le chevauchement reste ouvert : attribuez un autre véhicule, ou annulez avec un remboursement intégral effectué manuellement. Rien n’est annulé ni remboursé automatiquement. Si le client ne répond pas avant l’heure de prise en charge, le nouveau véhicule est maintenu.
- Deux heures avant la prise en charge, lorsque le client a refusé ou que l’e-mail n’a pas pu être envoyé, l’équipe reçoit un e-mail « Appeler le client ».
- Si le client n’a pas d’adresse e-mail, confirmez que vous lui avez parlé par téléphone et cochez cette case ; la réservation est marquée « Confirmé par téléphone (déclaré) ».

Les trois e-mails (client, vendeur et administrateur, et le rappel d’appel) peuvent être modifiés sur l’écran des modèles d’e-mails.

Si l’extension qui traite un lien d’approbation n’est pas active (Pro désactivé ou licence expirée), le lien ouvre une simple page « Ce lien n’est plus valide. ».

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMAGE À VENIR : Formulaire de recherche de transfert</strong><br/>
  <em>Vue côté client du moteur de recherche de transferts.</em>
</div>

---

### Résumé de la section
- Le **transfert** est un module axé sur les itinéraires et la capacité.
- La **tarification** peut être fixe ou basée sur la distance.
- Les **limites de capacité** (passagers/bagages) sont appliquées automatiquement par le système.
- Les **prises en charge à l’aéroport** gèrent un numéro de vol, une période d’attente gratuite et le signalement d’un retard de vol ; un chevauchement peut être résolu en attribuant un autre véhicule à la réservation suivante.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Recherche, résultats et fenêtre des services supplémentaires redessinés ; quantité des services supplémentaires et réglage du siège enfant ; prise en charge à l’aéroport avec numéro de vol, période d’attente, signalement de retard, alertes de chevauchement et changement de véhicule ; Localisations et Itinéraires sur un seul écran. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 26.03.2026 | 4.23.0 | Ajout du moteur de recherche par itinéraire, de la tarification vendeur, de max_price et de la hiérarchie Ville-Point. |
| 18.03.2026 | 4.21.2 | Contenu mis à jour selon le modèle hybride. |
| 26.02.2026 | 4.21.0 | Création de la version initiale. |

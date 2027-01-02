---
id: locations
title: "Gestion des localisations"
sidebar_label: "Gestion des localisations"
sidebar_position: 7
slug: /features-usage/locations
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour connaître la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

L’écran Localisations vous permet de définir les lieux (aéroport, hôtel, centre-ville, etc.) à partir desquels fonctionnent votre service de location de véhicules et votre service de transfert, ainsi que les itinéraires de transfert qui les relient. Ouvrez-le depuis **MHM Rentiva > Localisations**.

L’écran comporte deux onglets : **Localisations** et **Itinéraires**. Cette page traite de l’onglet Localisations. L’onglet Itinéraires est décrit dans [Itinéraires de transfert](./transfer-routes.md).

:::note Mise à niveau
L’entrée de menu distincte **Itinéraires de transfert** a disparu. Un ancien favori ou lien vers celle-ci ouvre l’onglet **Itinéraires** de cet écran.
:::

---

## 📍 L’onglet Localisations

Trois cartes se trouvent au-dessus de la liste : le nombre de localisations (avec le nombre de celles ouvertes à la location et de celles ouvertes aux transferts), le nombre d’itinéraires et la date de la dernière réservation de transfert.

La liste peut être recherchée par nom et filtrée par type, ville et service (Location ou Transfert). Chaque ligne affiche la ville de la localisation, son type, les services pour lesquels elle est ouverte, le nombre d’itinéraires qui y commencent ou s’y terminent, ainsi que son ordre. Sélectionnez le nombre d’itinéraires pour ouvrir l’onglet Itinéraires filtré sur cette localisation.

---

## ➕ Ajouter ou modifier une localisation

Utilisez le formulaire situé à côté de la liste (sur un téléphone, il se replie au-dessus de la liste). Il comporte les champs suivants :

- **Nom :** Ce que voit le client, par exemple « Aéroport de Dalaman ».
- **Ville :** Choisissez la ville dans la liste. Les vendeurs ne voient que les localisations et les itinéraires de leur propre ville.
- **Type :** Aéroport, Hôtel, Port / Croisière, Gare ferroviaire / routière, Centre-ville, Hôpital / Clinique, ou l’un de vos propres types (voir [Réglages des transferts](../02-core-configuration/transfer-settings.md)). Un transfert qui commence à une localisation de type **Aéroport** bénéficie des fonctionnalités de [prise en charge à l’aéroport](./vip-transfer.md#airport-pickup).
- **Ordre :** Les numéros les plus bas apparaissent en premier dans les listes.
- **Où cela s’affiche :** Cochez **Recherches de location de voiture** si le lieu peut servir de point de prise en charge et de restitution pour les locations, et **Recherches de transfert** s’il peut être le départ ou l’arrivée d’un itinéraire de transfert. Une localisation dont le transfert est désactivé ne peut pas être utilisée sur un nouvel itinéraire. Un itinéraire qui l’utilise déjà est conservé, est marqué « Localisation fermée aux transferts » et n’apparaît plus dans les recherches.
- **Informations pour les visiteurs (facultatif)** (depuis Pro 6.10.0) : **Adresse**, **Téléphone**, **Horaires d’ouverture** et **Position sur la carte**. Pour la position, faites un clic droit sur le lieu dans une carte, copiez les deux nombres et collez-les. Un thème qui le prend en charge affiche ces informations aux visiteurs.

Une nouvelle localisation n’apparaît pas dans les recherches de transfert tant que vous ne l’avez pas associée à un itinéraire.

---

![Onglet Localisations](/img/docs/screens/locations-tab.webp)

*Localisations > onglet Localisations : cartes, filtres, liste des localisations et formulaire*

---

## 🗑️ Supprimer une localisation

Une localisation encore utilisée ne peut pas être supprimée : son bouton **Supprimer** est désactivé, et le serveur refuse également la requête. Une localisation est considérée comme utilisée lorsque l’un des éléments suivants y fait référence :

- un itinéraire (comme départ ou arrivée),
- la localisation de location d’un véhicule,
- les localisations de transfert d’un véhicule,
- la localisation d’un vendeur,
- une réservation de transfert, y compris les réservations passées,
- le réglage de localisation de location par défaut.

Si une suppression est refusée, le message indique ce qui utilise la localisation. Si vous n’avez plus besoin de ce lieu, désactivez plutôt **Recherches de location de voiture** et **Recherches de transfert** pour celui-ci.

---

## 🚘 Affectation des véhicules

Un véhicule est lié à une localisation par sa localisation de location. Lorsqu’un client choisit une localisation, seuls les véhicules qui la desservent sont affichés.

---

## 🗺️ Lien avec les transferts

Les localisations sont les points de départ et d’arrivée des itinéraires de transfert VIP. Un itinéraire ne peut pas être créé tant que ses lieux n’existent pas ici et ne sont pas ouverts aux transferts.

### Hiérarchie ville → point

Chaque localisation possède une **ville**. Cela limite les vendeurs à leur propre zone :
- **Administrateur :** Voit et modifie toutes les localisations et tous les itinéraires.
- **Vendeur :** Ne voit que les localisations de sa propre ville. Le formulaire de soumission de véhicule ne liste que les localisations et les itinéraires de cette ville.
- **Recherche :** La recherche par itinéraire ne montre au client que les véhicules actifs de la ville concernée.

---

### Résumé de la section
- **Définissez vos points** dans l’onglet Localisations, puis reliez-les par des itinéraires dans l’onglet Itinéraires.
- **Où cela s’affiche** détermine si un lieu est utilisé pour les locations, les transferts ou les deux.
- **Une localisation utilisée ne peut pas être supprimée ;** désactivez-la plutôt.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Adresse, téléphone, horaires d’ouverture et position sur la carte pour les visiteurs. |
| 01.12.2026 | Pro 6.7.0 | Localisations et Itinéraires forment un seul écran à deux onglets ; une localisation utilisée ne peut pas être supprimée ; les champs absents du formulaire ont été retirés de cette page. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 26.03.2026 | 4.23.0 | Ajout de la documentation du champ Ville et de la hiérarchie Ville → Point. |
| 19.03.2026 | 4.21.2 | Création du guide d’utilisation de la gestion des localisations. |

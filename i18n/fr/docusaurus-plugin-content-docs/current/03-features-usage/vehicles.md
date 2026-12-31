---
id: vehicles
title: "Gestion des véhicules"
sidebar_label: "Liste des véhicules"
sidebar_position: 3
slug: /features-usage/vehicles
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Les véhicules sont les éléments de base du système MHM Rentiva. **MHM Rentiva > Véhicules** est l’écran de gestion principal où tous les véhicules de votre flotte sont listés, où leurs états sont suivis et où de nouveaux véhicules sont ajoutés.

---

## Liste des véhicules et actions rapides

La liste des véhicules offre une vue d’ensemble de votre flotte. Quatre cartes figurent au-dessus : **Total des véhicules** (avec le nombre de véhicules réservés ce mois-ci), **Actifs aujourd’hui** (véhicules actuellement chez des clients), **Taux d’occupation du mois** et **Valeur des réservations ce mois-ci** (comparée au mois dernier). Le sélecteur **Liste / Cartes / Calendrier** modifie l’affichage de la flotte.

- **Colonnes de la liste :** Véhicule (photo, titre, puis plaque d’immatriculation, catégorie et nom de l’auteur en dessous), Emplacement (uniquement lorsque la fonctionnalité Emplacements est active), Caractéristiques (places, transmission et carburant), Prix/jour, Cette semaine (une bande de disponibilité sur 7 jours), Disponible, Cycle de vie et Mis en avant. Dans **Cette semaine**, les jours libres et les jours réservés sont affichés à la même taille. Sur les écrans larges (1700 px et plus), la colonne **Disponible** se réduit à son contenu, ce qui laisse de la place à **Cycle de vie**.
- **Modification rapide :** utilisez l’action de ligne **« Modification rapide »** pour mettre à jour la plaque, le prix, la disponibilité et les autres champs rapides sans recharger la page.
- **Filtrage :** filtrez les véhicules par catégorie, état de disponibilité, emplacement (lorsque la fonctionnalité est active) ou état du cycle de vie (Actif, En pause, Expiré, Retiré ou Archivé).
- **Vue calendrier :** les véhicules sont listés selon leur prochaine prise en charge (réservations en attente ou confirmées, transferts compris), de la plus proche à la plus lointaine, sur toutes les pages ; les véhicules sans prise en charge à venir suivent, par ordre alphabétique.
- **Valeur des réservations :** la carte « Valeur des réservations ce mois-ci » additionne le prix des réservations confirmées, en cours et terminées de ce mois. Il s’agit du montant réservé, et non de l’argent encaissé ; les réservations annulées ou remboursées ne sont pas comptées.

![Liste des véhicules avec cartes récapitulatives et puces de catégories](/img/docs/screens/vehicles-list.webp)

## Libellés d’état et d’exemple

- **État :** un véhicule non publié affiche son état à côté de son nom dans la liste, par exemple **Brouillon** ou **En attente**.
- **Exemple :** un véhicule ajouté par un pack de thème à titre d’exemple porte le libellé **Exemple**. Tant que des exemples sont présents sur le site, une notice au-dessus de la liste indique leur nombre et précise que les visiteurs ne peuvent pas les louer. Son lien, **Supprimer les exemples**, ouvre l’écran de suppression : voir [Véhicules d’exemple](./setup-wizard.md#sample-vehicles).

---

## Ajout et modification de véhicules

L’écran de modification d’un véhicule comporte un lien **« ← Véhicules »** et le nom du véhicule sous le titre de la page. La colonne principale contient, de haut en bas, les boîtes **Galerie du véhicule**, **Détails du véhicule** et **Dates bloquées**. La colonne latérale contient **Publier**, **Mis en avant**, **Catégories de véhicules** et **Image du véhicule**, suivies des boîtes (Pro) **État du cycle de vie**, **Documents du véhicule** et **Réglages de transfert (module VIP)**. Si vous faites glisser les boîtes dans votre propre ordre, cet ordre est conservé.

Lors de l’ajout d’un nouveau véhicule ou de la modification d’un véhicule existant, il est recommandé de remplir tous les champs de la boîte **« Détails du véhicule »**. Les champs qui y apparaissent se définissent dans **Réglages des véhicules** (voir [Réglages des véhicules](./vehicle-settings.md)).

Vous pouvez faire glisser les détails, caractéristiques et équipements dans l’ordre souhaité ; l’ordre est enregistré avec **Mettre à jour**, séparément pour chaque véhicule.

### 1. Données techniques principales
- **Disponibilité :** indique si le véhicule est actif ou inactif dans le système.
- **Emplacement :** l’agence ou la région du vendeur à laquelle appartient le véhicule.
- **Prix et finances :** tarif de location journalier et montant de l’acompte.
- **Informations d’identification :** plaque d’immatriculation, marque, modèle et année du modèle.
- **Capacité :** nombre de places et nombre de portes.
- **Mécanique :** type de transmission (automatique/manuelle), type de carburant (essence, diesel, hybride, électrique, GPL, GNC ou hydrogène) et cylindrée du moteur.

---

## Caractéristiques et équipements

Deux listes de cases à cocher principales sont disponibles pour chaque véhicule, que les clients peuvent utiliser pour filtrer :

### Caractéristiques du véhicule
Climatisation, direction assistée, ABS, airbags, verrouillage centralisé, vitres/rétroviseurs électriques, feux antibrouillard, régulateur de vitesse, Bluetooth, navigation, toit ouvrant et sièges chauffants.

### Équipements du véhicule
Roue de secours, trousse de premiers secours, extincteur, triangle de signalisation, housse de voiture, siège enfant, traceur GPS, caméra embarquée et kit de nettoyage.

---

## Réglages de transfert (module VIP) (Pro)

> La boîte Réglages de transfert fait partie de **MHM Rentiva Pro**.

MHM Rentiva Pro prend en charge les opérations de transfert VIP en plus des locations classiques. Configurez les réglages suivants dans la boîte **Réglages de transfert (module VIP)** de la colonne latérale du véhicule :

- **Type de service :** location uniquement, transfert uniquement, ou les deux.
- **Capacité en passagers :** nombre maximal de passagers.
- **Limites de bagages :** capacités maximales en grands et petits bagages (pour le calcul par points).
- **Multiplicateur de prix :** attribuez un multiplicateur de prix propre à certains véhicules (par ex. 1,2x pour les véhicules VIP).

---

## Gestion de la galerie et des images

- **Image du véhicule :** la photo principale affichée dans les résultats de recherche.
- **Galerie du véhicule :** jusqu’à 50 photos par défaut, montrant les détails intérieurs et extérieurs du véhicule. La boîte de galerie indique la limite réelle (depuis la 6.6.0 ; elle indiquait auparavant 10).

---

## Documents du véhicule (v4.23.1)

Le formulaire de soumission de véhicule (`[rentiva_vehicle_submit]`) contient deux champs de téléversement de documents :

### Certificat d’immatriculation du véhicule
Le vendeur téléverse le certificat d’immatriculation du véhicule via le formulaire. Il est examiné par l’administrateur à des fins de vérification.

### Attestation d’assurance du véhicule
Ajoutée dans la v4.23.1. Cette section, qui apparaît juste après le certificat d’immatriculation, permet de téléverser l’attestation d’assurance du véhicule.

- **Clé meta :** `_mhmrentiva_vehicle_insurance_doc`
- **Traitement :** géré par le gestionnaire AJAX `VehicleSubmit.php` et stocké dans la médiathèque WordPress.
- **Historique :** ce champ se trouvait auparavant dans le formulaire de candidature vendeur. Dans la v4.23.1, il a été déplacé vers le formulaire de soumission de véhicule afin de pouvoir téléverser une attestation d’assurance par véhicule.

---

## Dates bloquées

Utilisez la boîte **Dates bloquées** pour fermer un véhicule à des dates précises. Cliquez sur des jours du calendrier pour les fermer (sur ordinateur, le calendrier affiche ce mois-ci et le suivant côte à côte ; sur un écran étroit, il affiche un seul mois) ; les jours fermés s’affichent en rouge et un badge indique **« N jours bloqués »**. Chaque jour fermé est listé sous **Jours bloqués** avec une note facultative (**« Ajouter une note… (facultatif) »**), et **Tout effacer** rouvre tous les jours de ce véhicule. Les modifications sont enregistrées avec **Mettre à jour**.

- **Appliquer à tous les véhicules :** remplace les jours fermés de tous les autres véhicules publiés par les jours fermés de ce véhicule.
- **Retirer de tous les véhicules :** retire uniquement les jours fermés de ce véhicule de tous les autres véhicules publiés ; leurs autres jours fermés sont conservés.

(Pro) Les jours fermés par une pénalité d’annulation d’un vendeur ne sont ni copiés ni retirés par ces boutons ; ils se lèvent d’eux-mêmes au bout de 30 jours. Les dates que vous avez fermées manuellement sont conservées.

Ces deux boutons agissent sur toute la flotte ; ils ne sont donc disponibles que pour les utilisateurs autorisés à modifier le contenu d’autres personnes (administrateurs).

Les notes peuvent contenir n’importe quel caractère, y compris les lettres turques et les guillemets.

### Blocage rapide depuis le calendrier mensuel des réservations (v4.61.0)

Vous pouvez également bloquer ou rouvrir un jour directement depuis le **calendrier mensuel des réservations**, sans ouvrir le véhicule en modification :

- **Cliquez sur un jour libre** pour le fermer aux nouvelles réservations.
- **Cliquez sur un jour bloqué** pour le rouvrir.

Les jours qui ont déjà une réservation ne changent pas : ils conservent leur fenêtre contextuelle de réservation et ne peuvent pas être bloqués de cette façon.

---

## Prix par période (Pro) {#period-prices}

Avec MHM Rentiva Pro 6.9.0, l’écran de modification du véhicule comporte une boîte **Prix par période**. Elle liste les saisons et périodes spéciales du [calendrier tarifaire](./pricing-calendar.md). Pour chacune, choisissez **Utiliser la règle générale**, **Autre multiplicateur** ou **Prix journalier fixe** pour ce véhicule, puis enregistrez avec **Mettre à jour**. Un prix fixe est appliqué sans le multiplicateur de jour de la semaine, et le véhicule doit avoir son propre prix journalier.

Exemple : un véhicule coûte 1 950 par jour et a un prix fixe d’été de 2 800. Cinq jours en juillet coûtent 14 000. Voir [Pro : durée minimale et prix par période par véhicule](./pricing-calendar.md#pro).

---

## Mise à la corbeille et restauration d’un véhicule

Vous pouvez placer un véhicule dans la corbeille depuis l’action de ligne, l’action groupée ou l’écran de modification. Un véhicule ayant encore des réservations à venir n’est pas refusé : les réservations conservent le véhicule, mais les clients ne peuvent plus ouvrir la page du véhicule. Ainsi, lorsque vous mettez un tel véhicule à la corbeille, la liste des véhicules affiche un avertissement avec le nombre de réservations à venir, un lien vers chaque réservation (les cinq premières, puis « et N autres ») et un bouton **Restaurer le véhicule**.

**Restaurer le véhicule** (et **Restaurer** dans la corbeille) rétablit le véhicule dans l’état qu’il avait avant sa mise à la corbeille : un véhicule publié est donc de nouveau publié et sa page s’ouvre à nouveau.

---

## Portée d’AssetManager dans l’administration

Depuis la v4.22.0, `AssetManager::enqueue_admin_assets()` ne s’exécute que sur les pages d’administration de MHM Rentiva (protégé par `is_rentiva_admin_page()`). Dans la v4.22.1, les types de contenu `mhmrentiva_vehicle`, `mhmrentiva_booking` et `mhmrentiva_addon` ont également été ajoutés à cette protection. Cela garantit que les variables CSS (`css-variables.css`) se chargent correctement et que les cartes KPI ne sont pas cassées.

---

### Résumé de la section
- Les véhicules sont stockés sous forme de **CPT** (Custom Post Type, type de contenu personnalisé) et chaque véhicule possède son propre ensemble de champs meta.
- Gagnez en rapidité opérationnelle avec la **modification rapide**.
- Gérez les capacités de transfert et les multiplicateurs de prix avec le **module VIP**.
- **Dates bloquées** utilise désormais une charge utile JSON pour la fonction « Appliquer à tous ».

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | État affiché à côté du nom du véhicule ; libellé et notice Exemple. |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Boîte **Prix par période** (Pro). |
| 02.12.2026 | 6.5.1 | La vue calendrier liste les véhicules selon leur prochaine prise en charge. |
| 14.12.2026 | 6.6.0 | La boîte de galerie indique la limite réelle de 50 images. |
| 01.12.2026 | 6.5.0 | Le calendrier Dates bloquées affiche deux mois sur ordinateur ; notes sur les colonnes de la liste des véhicules. |
| 18.11.2026 | 6.4.0 | Documentation des cartes et colonnes de la liste des véhicules, de la nouvelle disposition de l’écran de modification du véhicule, de la boîte Dates bloquées et de l’avertissement de corbeille avec Restaurer le véhicule. |
| 29.06.2026 | 4.61.0 | Documentation de la colonne « Ajouté par » (vendeur/opérateur) de la liste des véhicules et du blocage rapide d’un jour depuis le calendrier mensuel des réservations. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 28.03.2026 | 4.23.1 | Ajout de la section de téléversement de l’attestation d’assurance du véhicule. Sélection de la ville convertie en SelectWoo. |
| 27.03.2026 | 4.23.0 | Documentation du correctif « Appliquer à tous » des Dates bloquées et de la protection d’administration d’AssetManager. |
| 19.03.2026 | 4.21.2 | Détails du véhicule, caractéristiques, équipements et module VIP mis à jour d’après l’interface réelle. |
| 26.02.2026 | 4.21.0 | Création de la version initiale. |

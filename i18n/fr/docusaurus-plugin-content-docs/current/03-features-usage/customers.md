---
id: customers
title: "Gestion des clients"
sidebar_label: "Clients"
sidebar_position: 10
slug: /features-usage/customers
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info SPA React (depuis la v4.39.0)
Dans la v4.39.0, la page Clients a été entièrement migrée vers une **SPA React** reposant sur l’API REST. Les anciens fichiers `CustomersListTable.php`, `CustomersListPage.php` et `customers.js`, ainsi que les fichiers CSS associés, ont été supprimés. La page se charge désormais instantanément, avec une recherche en direct, des colonnes triables, un panneau de détails coulissant et une suppression groupée, le tout sans rechargement de page.
:::

La gestion des clients est la section centrale pour fidéliser votre clientèle et suivre l’historique des réservations. Accédez à l’ensemble de la base de données clients via **MHM Rentiva > Clients**.

---

## 📊 Statistiques clients (indicateurs principaux)

En haut de la page, quatre cartes présentent la croissance et l’activité de votre clientèle :

:::info Aucune limite de clients
La version Lite ne limite pas le nombre de clients ; aucun avis de limite n’apparaît donc sur cet écran.
:::

- **Total des clients :** le nombre total de clients dans le système.
- **Nouveaux ce mois-ci :** le nombre de clients inscrits au cours des 30 derniers jours.
- **Clients actifs :** les clients ayant effectué une réservation au cours des 90 derniers jours.
- **Dépense moy. :** le montant moyen dépensé par client.

---

![Liste des clients avec les cartes récapitulatives](/img/docs/screens/customers.webp)

---

## 👥 Liste des clients et récapitulatif financier

Le tableau des clients vous permet de mesurer la valeur (LTV - Lifetime Value, valeur vie client) que chaque utilisateur apporte à votre activité :

Les colonnes sont **Client** (nom et e-mail), **Téléphone**, **Réservations**, **Total dépensé** et **État** (VIP, Nouveau ou Actif). Utilisez le filtre **Tous / Actifs / Nouveaux / VIP** au-dessus du tableau pour affiner la liste.

Sur un téléphone, la page s’adapte à l’écran et le tableau défile horizontalement dans son propre cadre, de sorte que toutes les colonnes restent accessibles.

- **Réservations :** nombre total de transactions de location/transfert réalisées par le client.
- **Total dépensé :** chiffre d’affaires total généré par l’ensemble des transactions du client (avec le symbole de la devise).

---

## ➕ Ajouter un nouveau client

L’écran d’enregistrement manuel des clients est simplifié pour gagner en rapidité opérationnelle. Cliquez sur **« Ajouter un client »** pour ouvrir l’écran **Ajouter un client** (un lien **Tous les clients** en haut vous ramène à la liste) et saisissez les informations suivantes :

- **Nom du client :** (obligatoire)
- **E-mail :** (obligatoire) — l’identifiant unique dans le système.
- **Téléphone :** à des fins de communication.
- **Adresse :** informations d’adresse de base pour la facturation ou l’identification du point de livraison.

---

## 🖱️ Panneau coulissant de détails du client (v4.39.0+)

Cliquez sur n’importe quelle ligne du tableau des clients pour ouvrir un **panneau de détails coulissant** sans recharger la page :

- **Nom, e-mail, téléphone, adresse**
- **Date d’inscription**
- **Total des réservations** et **Total dépensé**
- Dates de **première / dernière réservation**
- Liens rapides : **Modifier le client**, **Voir les réservations**

Les écrans client complets (**Détails du client**, **Modifier le client** et **Ajouter un client**) commencent par un lien de retour : **Tous les clients** sur les écrans de détails et d’ajout, **Retour aux détails du client** sur l’écran de modification.

Appuyez sur **Échap** ou cliquez en dehors du panneau pour le fermer.

Le nom du client dans une ligne ouvre le même panneau au clavier : placez le focus dessus avec **Tab** et appuyez sur **Entrée** (depuis la 6.6.1).

---

## 🔍 Recherche en direct et tri des colonnes (v4.39.0+)

- **Recherche en direct :** temporisation (debounce) de 300 ms — sans rechargement de page.
- **Colonnes triables :** **Client**, **Réservations** et **Total dépensé**. Utilisez le bouton dans l’en-tête de colonne : le premier clic trie de la plus grande valeur à la plus petite (ordre décroissant), un second clic sur la même colonne inverse l’ordre. La colonne triée est annoncée aux lecteurs d’écran.
- **Tout sélectionner :** la case « tout sélectionner » affiche une marque en tiret (état mixte) lorsque seules certaines lignes sont sélectionnées, et les lignes sélectionnées sont teintées en bleu clair. Modifier le tri efface la sélection.
- **Suppression groupée :** sélectionnez les lignes à l’aide des cases à cocher, puis cliquez sur « Supprimer la sélection ». Une demande de confirmation du navigateur empêche toute suppression accidentelle.
- **Export CSV :** télécharge tous les clients (par pages) ou uniquement les ID sélectionnés. L’action est traitée côté serveur via admin-post.php. Les colonnes **Réservations** et **Total dépensé** sont écrites sous forme de nombres, afin qu’un tableur puisse les additionner. Tout texte qu’un tableur pourrait exécuter comme une formule (commençant par =, +, - ou @, y compris après des caractères invisibles, des signes pleine chasse, ou après un ;, ,, une tabulation, un | ou un saut de ligne dans la cellule) est précédé d’un ', afin de s’ouvrir en texte brut. Une apostrophe peut donc apparaître dans une cellule, par exemple dans une liste de numéros de téléphone.


---

## Composants React (v4.39.0+)

| Composant | Rôle |
| :--- | :--- |
| `StatsCards` | Quatre cartes KPI en dégradé en haut de la page |
| `SearchBar` | Champ de recherche en direct avec temporisation |
| `FilterBar` | Contrôles de filtre par état / segment |
| `CustomerTable` | Tableau triable et paginé |
| `CustomerPanel` | Panneau de détails coulissant |
| `Pagination` | Contrôles de navigation entre les pages |

**Points de terminaison REST :**
- `GET /wp-json/mhm-rentiva/v1/customers` — pagination, recherche, tri
- `GET /wp-json/mhm-rentiva/v1/customers/{id}` — détails
- `DELETE /wp-json/mhm-rentiva/v1/customers/bulk` — suppression groupée

Tous les points de terminaison nécessitent la capacité `manage_options`.

---

### Résumé de la section
- Suivez la croissance de votre clientèle grâce aux **cartes statistiques**.
- Identifiez vos clients VIP grâce à la colonne **Total dépensé**.
- Consultez instantanément les détails d’un client avec le **panneau coulissant** (sans rechargement de page).
- Associez toutes les réservations aux clients via la **base de données centrale**.

### Journal des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 15.12.2026 | 6.6.1 | Les lignes client ouvrent le panneau de détails au clavier. |
| 01.12.2026 | 6.5.0 | L’export CSV des clients neutralise les formules après les séparateurs et les sauts de ligne, avec des caractères invisibles en début de cellule et des signes pleine chasse ; Réservations et Total dépensé restent des nombres. Les écrans de détails, de modification et d’ajout disposent d’un lien de retour. Sur un téléphone, le tableau Clients défile dans son cadre. |
| 18.11.2026 | 6.4.0 | Documentation du tri du tableau Clients depuis l’en-tête de colonne avec annonce aux lecteurs d’écran, de la marque mixte de la case « tout sélectionner » et des lignes sélectionnées teintées ; cartes, colonnes et filtre corrigés selon l’écran actuel. |
| 09.11.2026 | 6.3.1 | Correction : l’encadré « avis de limite Lite » a été supprimé. La version Lite n’a pas de limite de clients et n’affiche aucun avis de limite. |
| 11.05.2026 | 4.39.0 | Migration complète vers une SPA React. Recherche en direct, colonnes triables, panneau coulissant, suppression groupée, export CSV. Ancien tableau de liste PHP et jQuery supprimés. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 27.03.2026 | 4.23.0 | Documentation de la position de l’avis Lite (sous les cartes KPI). |
| 19.03.2026 | 4.21.2 | Liste des clients, cartes statistiques et formulaire d’enregistrement mis à jour d’après l’interface réelle. |
| 26.02.2026 | 4.21.0 | Création de la version initiale. |

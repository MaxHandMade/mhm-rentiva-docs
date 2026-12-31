---
id: setup-wizard
title: "Assistant de configuration"
sidebar_label: "Assistant de configuration"
sidebar_position: 15
slug: /features-usage/setup-wizard
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’assistant de configuration vous guide pour préparer MHM Rentiva sur une nouvelle installation WordPress et en configurer les réglages. Vous pouvez rouvrir cet assistant à tout moment via **MHM Rentiva > Assistant de configuration**. Il comporte cinq étapes numérotées, chacune affichée sous forme de carte : vérification du système, pages requises, réglages des e-mails, interface publique et affichage, et récapitulatif et tests.

Sur un écran étroit (un téléphone ou une petite fenêtre), la barre des étapes est remplacée par une seule ligne, par exemple **Étape 2 sur 5 : Pages requises**.

---

## Étape 1 : Configuration requise (vérification du système)

Cette étape analyse votre environnement WordPress pour confirmer que MHM Rentiva peut fonctionner de manière fiable. Chaque ligne affiche la valeur actuelle, la valeur recommandée et un statut. Résolvez tout ce qui est marqué comme requis avant de continuer :

- **WooCommerce :** le statut Installé et Actif est vérifié (requis).
- **Version de PHP :** comparée au minimum requis par l’extension (PHP 8.2+).
- **Version de WordPress :** comparée au minimum requis par l’extension (WordPress 7.0+).
- **Version de la base de données :** MySQL 5.7+ ou MariaDB 10.3+ est recommandé.
- **Limite de mémoire PHP :** 256 Mo sont recommandés. En dessous, l’étape affiche une note indiquant la ligne à ajouter à `wp-config.php`.
- **PHP `max_execution_time` :** *Avertissement* en dessous de 60 secondes ; augmentez cette valeur pour les importations volumineuses.
- **HTTPS / SSL :** *Avertissement* si aucun certificat SSL valide n’est détecté.
- **WP-Cron :** *Avertissement* si WP-Cron est désactivé ; les e-mails programmés et les rappels en ont besoin, ou bien d’une véritable tâche cron sur le serveur.
- **Envoi des e-mails :** *Avertissement* si aucun fournisseur SMTP n’est détecté.

Les versions minimales de PHP et de WordPress sont lues directement depuis l’extension ; cette étape correspond donc toujours aux exigences réelles de l’extension.

**Tant qu’une vérification marquée Requis échoue, vous ne pouvez pas continuer.** Le bouton est grisé et la ligne à côté indique « Résolvez les éléments marqués « Requis » pour continuer. » Corrigez ces lignes et rechargez la page. **Passer l’assistant** reste disponible.

---

## Étape 2 : Pages requises

MHM Rentiva utilise des pages WordPress personnalisées pour la recherche, les détails du véhicule, la réservation et le contact (pages de codes courts). Vous pouvez créer ces pages avec le bouton **Créer les pages manquantes**, ou ouvrir **Ouvrir les pages de codes courts** pour associer des pages existantes. Les pages configurées par l’assistant (avec leurs URL recommandées) sont :

1. **Formulaire de réservation** (`[rentiva_booking_form]`) -> `/booking-form/`
2. **Recherche unifiée** (`[rentiva_unified_search]`) -> `/unified-search/`
3. **Résultats de recherche** (`[rentiva_search_results]`) -> `/search-results/`
4. **Détails du véhicule** (`[rentiva_vehicle_details]`) -> `/vehicle-details/`
5. **Liste de véhicules** (`[rentiva_vehicles_list]`) -> `/vehicles-list/`
6. **Formulaire de contact** (`[rentiva_contact]`) -> `/contact-form/`

Le tableau des pages affiche l’adresse réelle d’une page qui existe déjà ; pour une page manquante, il affiche l’adresse que **Créer les pages manquantes** va créer, c’est-à-dire le nom de la page dans la langue du site (un nombre est ajouté si l’adresse est déjà prise). Sur un site utilisant les permaliens Simple, le tableau affiche à la place des liens `?page_id=`. Les pages créées utilisent la mise en page large.

:::info Pages facultatives
Les pages **Grille de véhicules** (`[rentiva_vehicles_grid]`) et **Comparaison de véhicules** (`[rentiva_vehicle_comparison]`) sont facultatives et ne sont pas requises par l’assistant. Vous pouvez les créer manuellement selon vos besoins.
:::

Un statut « Présente » ou « Manquant » s’affiche à côté de chaque page, ainsi qu’un lien « Modifier » pour les pages existantes.

---

## Étape 3 : Réglages des e-mails et notifications

L’écran sur lequel vous configurez les informations de l’expéditeur et les notifications automatiques par e-mail pour les réservations.
*L’assistant avertit d’emblée que le système d’envoi d’e-mails par défaut de WordPress peut être peu fiable et recommande une extension SMTP comme WP Mail SMTP ou Fluent SMTP.*

**Champs de configuration :**
- **Nom de l’expéditeur** et **E-mail de l’expéditeur :** le nom et l’adresse utilisés dans les e-mails envoyés aux clients.
- **Adresse de réponse :** l’adresse à laquelle l’e-mail est envoyé lorsqu’un client clique sur « Répondre ».
- **Mode test** et **Adresse e-mail de test :** tant que le mode test est activé, chaque e-mail est envoyé uniquement à l’adresse de test. Désactivez-le avant la mise en production.

**Options d’automatisation :**
- **Envoi des e-mails activé**
- **Envoi automatique des e-mails activé** (par exemple lorsque le statut d’une réservation change)
- **Journaliser les e-mails dans le type de publication du journal des e-mails :** conserve une trace des e-mails envoyés.

---

## Étape 4 : Interface publique et affichage

Les réglages essentiels de tarification, de durée et de couleur qui apparaissent côté client, dans les formulaires de réservation et les cartes de véhicules :

- **Devise et position de la devise :** *MHM Rentiva s’intègre à WooCommerce.* Lorsque WooCommerce est actif, l’assistant affiche « Géré par WooCommerce : … » et ne modifie pas la devise ; un lien vous mène aux réglages de WooCommerce si vous devez la changer.
- **Durée de location par défaut (jours) :** la durée de location par défaut préremplie dans les formulaires (1 à 30).
- **Durée minimale de location (jours) :** le nombre minimal de jours accepté par le système.
- **Durée maximale de location (jours) :** une limite qui empêche les locations excessivement longues.
- **Couleur d’accentuation :** le même réglage que **Réglages > Interface publique et affichage > Couleurs** (Auto ou Personnalisée, avec un aperçu).

:::info Modifié dans la version 6.4.0
Les interrupteurs « Afficher les badges de caractéristiques » et « Afficher le badge de disponibilité » des cartes de véhicules ont été supprimés ; ces éléments sont contrôlés par les paramètres des codes courts (`show_features`, `show_badges`, etc.).
:::

---

## Étape 5 : Récapitulatif et tests

Cette étape liste chaque étape avec son statut. Si votre structure de permaliens est « Simple », un avertissement vous demande de la modifier (par exemple en « Titre de la publication ») pour que les pages publiques fonctionnent. Utilisez **Ouvrir les réglages**, **Vérifier les pages de codes courts** ou **Envoyer un e-mail de test** pour effectuer vos vérifications, puis cliquez sur **Terminer la configuration**.

## Véhicules d’exemple {#sample-vehicles}

Depuis la version 6.8.0, un paquet de thème peut ajouter des véhicules d’exemple afin qu’un nouveau site ne paraisse pas vide. MHM Rentiva lui-même n’en ajoute aucun.

**Ce que voient les visiteurs.** Les exemples apparaissent dans vos listes de véhicules et disposent de leurs propres pages, mais les visiteurs ne peuvent pas les louer. Sur la page du véhicule, la carte de réservation est remplacée par la phrase **Ceci est un véhicule d’exemple et ne peut pas être loué.** Les cartes n’ont pas de bouton de réservation et la comparaison n’affiche pas de lien de sélection pour ces véhicules.

**Votre réservation de test.** Un administrateur du site peut tout de même réserver un exemple, pour tester le site. Un exemple associé à une réservation ou à une commande ne peut pas être supprimé tant que vous n’avez pas supprimé cette réservation.

**Modifier un exemple n’en fait pas votre véhicule.** Il reste un exemple et les visiteurs ne peuvent toujours pas le louer. Pour louer votre propre voiture, ajoutez un nouveau véhicule.

### Supprimer les véhicules d’exemple

Tant que des exemples sont présents sur le site, une notification au-dessus de **MHM Rentiva > Véhicules** indique leur nombre. Cliquez sur **Supprimer les exemples** dans cette notification. L’écran **Supprimer les véhicules d’exemple** les répartit en trois groupes :

| Groupe | Ce qui se passe |
| :--- | :--- |
| **… véhicules d’exemple seront supprimés** | Les exemples que vous n’avez pas modifiés. **Afficher la liste** les énumère. |
| **Vous avez modifié … véhicules** | Vous avez modifié le nom, le prix, les photos ou les détails. Ils sont conservés, sauf si vous cochez **Supprimer celui-ci aussi** à côté d’un véhicule. |
| **… véhicules ne peuvent pas être supprimés** | Ils ont une réservation ou figurent dans une commande. L’écran fournit un lien vers celle-ci. S’il s’agit de votre propre réservation de test, supprimez-la d’abord (y compris de la corbeille), puis revenez. |

Cliquez sur le bouton de suppression et confirmez avec **Oui, supprimer**. **Cette action est irréversible :** les véhicules et leurs photos sont supprimés définitivement.

Ce qui est conservé :
- les véhicules que vous avez ajoutés, vos pages et votre menu,
- un exemple associé à une réservation ou à une commande,
- une photo utilisée ailleurs, ou dont vous avez modifié le texte,
- une catégorie de véhicules qui contient encore un véhicule ou une autre catégorie, ou que vous avez modifiée.

---

### Résumé de la section
- L’assistant de configuration commence par une vérification du système et s’appuie sur WooCommerce pour la devise, ce qui vous offre une base solide.
- Une fois l’assistant terminé, les pages requises, les codes courts et l’automatisation des e-mails sont prêts.

### Historique des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Le bouton Continuer est verrouillé tant qu’une vérification requise échoue ; libellé d’étape sur une seule ligne sur les écrans étroits ; véhicules d’exemple et comment les supprimer. |
| 24.12.2026 | 6.7.1 | La version minimale de PHP est 8.2. |
| 02.12.2026 | 6.5.1 | Les adresses de pages recommandées sont les adresses réelles ; les pages créées utilisent la mise en page large. |
| 18.11.2026 | 6.4.0 | L’assistant reflète les cinq étapes réelles (l’étape de licence ne fait pas partie de l’assistant) ; ajout de la couleur d’accentuation ; mise à jour des étapes e-mails et affichage ; minimums lus depuis l’extension. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 27.03.2026 | 4.22.1 | Liste des pages requises mise à jour : ajout de `rentiva_vehicle_details`, retrait de `rentiva_vehicles_grid` et `rentiva_vehicle_comparison` (désormais facultatives). 7 -> 6 pages. |
| 19.03.2026 | 4.21.2 | Création du guide d’utilisation. |

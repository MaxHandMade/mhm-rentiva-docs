---
id: frontend-display
title: "Réglages de l’interface publique et de l’affichage"
sidebar_label: "Interface publique et affichage"
sidebar_position: 12
slug: /core-configuration/frontend-display
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

L’onglet Interface publique et affichage est une zone d’administration complète dans laquelle vous personnalisez l’apparence de l’extension côté utilisateur, les libellés des boutons, les messages d’alerte et les URL des pages. Vous y accédez via **MHM Rentiva > Réglages > Interface publique et affichage**.

---

## 🎨 Couleurs

La section **Couleurs** apparaît en premier dans l’onglet. Elle définit l’unique couleur d’accentuation (principale) que l’extension utilise sur votre site : boutons principaux, liens, jours sélectionnés du calendrier et léger arrière-plan teinté des écrans de réservation. L’interface publique de MHM Rentiva utilise également la police Plus Jakarta Sans, servie depuis les fichiers propres de l’extension (aucune requête vers Google), ainsi que des coins arrondis de 4 px sur les cartes, les boutons et les blocs de réservation.

Sous **Couleur d’accentuation**, vous choisissez un mode :

- **Automatique — utiliser la couleur du site :** MHM Rentiva lit la couleur depuis votre site. Il vérifie ces sources dans l’ordre et utilise la première couleur réelle qu’il trouve :
  1. **Réglage du thème :** la couleur principale d’un thème pris en charge (thèmes Thembay, Avanam, listeo, politic, upstudy et Astra). Si vous ne l’avez jamais modifiée, la valeur par défaut du thème est utilisée et la ligne de source indique « valeur par défaut du thème ».
  2. **Couleur globale Elementor :** la couleur globale **Accentuation**, puis **Principale**. Les couleurs d’usine d’Elementor sont ignorées : seule une couleur que vous avez définie est prise en compte.
  3. **Palette de couleurs du thème (theme.json) :** la couleur des boutons d’un thème basé sur les blocs, puis les couleurs de palette `primary` et `accent`.
  4. **Valeur par défaut de MHM Rentiva :** un bleu (`#2271b1`) lorsqu’aucune des sources ci-dessus ne fournit de couleur.
- **Couleur personnalisée :** choisissez votre propre couleur avec le sélecteur de couleur. Elle remplace le résultat automatique.

Sous le sélecteur, vous voyez :

- **Source :** la source dont provient la couleur actuelle, avec un échantillon et le code hexadécimal, par exemple « Source : réglage du thème (Astra) ».
- **Aperçu :** un petit échantillon (bouton, lien, trois jours du calendrier, étiquette « Confirmée ») qui se met à jour lorsque vous changez la couleur.
- **Deux avertissements de lisibilité**, affichés uniquement si nécessaire :
  - « Cette couleur est trop claire pour le texte de la page... » La couleur d’accentuation reste utilisée comme fond des boutons, mais les liens et le texte utilisent une nuance plus foncée afin de rester lisibles. La nuance de survol est calculée automatiquement ; avec une couleur d’accentuation très foncée, elle s’éclaircit au lieu de s’assombrir.
  - « Cette couleur claire se distingue difficilement d’un arrière-plan blanc. »

:::tip Videz le cache de vos pages
Les couleurs sont inscrites directement dans la page. Si vous utilisez une extension de cache de pages ou si votre hébergeur met les pages en cache, videz ce cache après avoir changé la couleur, comme la section elle-même vous le rappelle.
:::

:::info Modifié dans la version 6.4.0
Les couleurs suivent désormais automatiquement votre site. Dans les versions précédentes, l’interface publique utilisait toujours un bleu fixe.
:::

### Pour les développeurs
Trois filtres permettent à un thème ou à une extension personnalisée d’intervenir. `mhmrentiva_accent_color` reçoit la couleur hexadécimale et l’identifiant de la source, et renvoie la couleur finale (il a le dernier mot, même en mode Personnalisé, et la ligne de source indique alors « filtre développeur »). `mhmrentiva_accent_sources` modifie la liste ordonnée des sources automatiques, et `mhmrentiva_theme_adapters` ajoute la prise en charge d’un autre thème. Sur une page de paiement dont le panier contient une location et d’autres produits, les jetons d’accentuation `--rvs-*` sont déclarés sur `#payment` ; un thème les lit sur `#payment` ou en dessous.

---

## 🖼️ Réglages principaux d’affichage des véhicules

Contrôlez la hiérarchie visuelle des pages de liste des véhicules :

- **Véhicules par page :** le nombre maximal de véhicules affichés sur une seule page (par ex. 12).
- **Ordre de tri par défaut :** le critère selon lequel la page de liste est triée au premier chargement (prix croissant, année décroissante, etc.).

:::note Réglages supprimés (v4.22.1)
Les réglages **Afficher les images des véhicules** (`mhmrentiva_vehicle_show_images`), **Afficher les équipements** (`mhmrentiva_vehicle_show_features`) et **Afficher la disponibilité** (`mhmrentiva_vehicle_show_availability`) présents dans les versions précédentes ont été supprimés dans la v4.22.1, car ils n’étaient pas utilisés dans le code. Ces contrôles d’affichage sont désormais gérés directement via les paramètres des codes courts (`show_features`, `show_badges`, etc.).
:::

---

## ✍️ Libellés et textes personnalisés

Modifiez en quelques secondes n’importe quel texte de bouton ou de formulaire de l’extension pour l’adapter à votre langue ou au ton de votre marque. Cette section est organisée en accordéon :

- **Boutons généraux :** libellés de boutons tels que « Louer maintenant », « Voir les détails », « Effectuer une réservation ».
- **Messages de notification :** alertes instantanées telles que « Ajouté aux favoris », « Vous devez être connecté », « Traitement en cours… ».
- **Libellés de formulaire :** noms des champs du formulaire de réservation tels que « Prénom », « Nom », « Téléphone ».
- **Paiement et validation :** messages système essentiels tels que « Calcul en cours… », « Paiement réussi », « Sélection de date non valide ».

---

![Réglages > onglet Interface publique et affichage](/img/docs/screens/settings-frontend.webp)

*Réglages > onglet Interface publique et affichage, groupes de libellés et réglages d’affichage*

---

## 🔗 Permaliens et structure des URL des pages

Définissez manuellement les chemins des pages indispensables au bon fonctionnement de l’extension :

- **URL du formulaire de réservation :** l’adresse complète de la page contenant le code court `[rentiva_booking_form]`.
- **Page de connexion et d’inscription :** les pages personnalisées de connexion et d’inscription vers lesquelles les clients sont redirigés.

:::tip Détection automatique
Si vous laissez ces champs vides, le système analysera automatiquement la base de données pour trouver les pages contenant les codes courts concernés. Toutefois, si vous avez une structure de pages personnalisée, il est recommandé de saisir ici l’URL complète.
:::

---

### Résumé de la section
- **Personnalisez tous les boutons** pour les adapter à la langue de votre public cible et offrir une meilleure expérience utilisateur.
- **Harmonisez la mise en page** des pages de liste avec le design de votre site.
- **Définissez les URL des pages** pour garantir un parcours de réservation sans interruption.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 02.12.2026 | 6.5.1 | Jetons d’accentuation sur #payment pour un panier mixte. |
| 18.11.2026 | 6.4.0 | Ajout de la section Couleurs (couleur automatique du site, couleur personnalisée, avertissements, filtres). |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 27.03.2026 | 4.22.1 | Ajout d’une note sur la suppression des réglages de contrôle d’affichage inutilisés (`show_images`, `show_features`, `show_availability`). |
| 19.03.2026 | 4.21.2 | Création de la documentation Interface publique et affichage avec tous les groupes de libellés et la configuration des URL. |

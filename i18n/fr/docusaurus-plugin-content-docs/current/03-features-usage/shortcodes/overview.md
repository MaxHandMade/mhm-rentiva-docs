---
id: shortcodes-overview
title: "Liste de tous les codes courts"
sidebar_label: "Liste des codes courts"
sidebar_position: 1
slug: /features-usage/shortcodes/overview
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La section Codes courts est le pivot central de l’architecture qui intègre toutes les fonctionnalités front-end de MHM Rentiva à WordPress. Le système comprend au total **28 codes courts actifs**. Vous pouvez les placer n’importe où sur votre site, avec l’éditeur de texte classique ou via les intégrations de constructeurs de pages.

---

## 🏗️ Prise en charge des blocs Gutenberg et d’Elementor

MHM Rentiva adopte l’architecture moderne de WordPress. Les **28 codes courts listés** ici produisent tous, en interne, une sortie de rendu (« Render Output ») standard.

- **Blocs Gutenberg :** tous les codes courts sont disponibles sous forme de blocs natifs en glisser-déposer dans l’éditeur Gutenberg — aucune saisie manuelle de code court n’est nécessaire. Les paramètres des codes courts sont repris dans le panneau des réglages du bloc (Inspecteur) à droite.
- **Widgets Elementor :** les composants propres à l’extension sont disponibles sous forme de widgets dans le panneau Elementor. Avec Elementor, vous pouvez ajouter le composant concerné et configurer ses réglages visuels sans saisir de code court (`[rentiva_...]`).

Dans les deux cas, le moteur de rendu (Render Parity) repose sur une source unique : l’infrastructure de codes courts décrite sur cette page.

---

## 📋 Les 28 codes courts actifs et leur utilisation

Le système propose des codes courts classés en 6 catégories principales selon leur fonction. Vous trouverez ci-dessous chaque code court avec des exemples de paramètres.

### 1. Module de réservation
Codes courts essentiels pour démarrer et finaliser le parcours de location :

**1. Formulaire de réservation :** formulaire de sélection des dates de location, de l’assurance et des services supplémentaires.
*   **Code court :** `[rentiva_booking_form]`
*   **Paramètres principaux :** `vehicle_id`, `show_addons`
*   **Exemple :** `[rentiva_booking_form vehicle_id="101" show_addons="1"]`

**2. Calendrier de disponibilité :** affiche le calendrier de disponibilité mensuel ou journalier d’un véhicule.
*   **Code court :** `[rentiva_availability_calendar]`
*   **Paramètres principaux :** `vehicle_id`, `months_to_show`, `show_pricing`
*   **Exemple :** `[rentiva_availability_calendar vehicle_id="101" months_to_show="2" show_pricing="1"]`

### 2. Module de liste et de recherche de véhicules
Présente visuellement aux clients le filtrage des véhicules et le détail de chaque véhicule :

**3. Détails du véhicule :** liste tous les attributs d’un véhicule.
*   **Code court :** `[rentiva_vehicle_details]`
*   **Paramètres principaux :** `vehicle_id`, `show_gallery`, `show_features`, `show_similar_vehicles`
*   **Exemple :** `[rentiva_vehicle_details vehicle_id="45" show_gallery="1"]`

**4. Liste des véhicules (vue en liste) :**
*   **Code court :** `[rentiva_vehicles_list]`
*   **Paramètres principaux :** `limit`, `category`, `orderby`, `order`
*   **Exemple :** `[rentiva_vehicles_list limit="10" order="asc"]`

**5. Véhicules mis en avant :**
*   **Code court :** `[rentiva_featured_vehicles]`
*   **Paramètres principaux :** `limit`, `autoplay`, `layout`
*   **Exemple :** `[rentiva_featured_vehicles limit="6" autoplay="1" layout="grid"]`

**6. Grille des véhicules (vue en grille) :**
*   **Code court :** `[rentiva_vehicles_grid]`
*   **Paramètres principaux :** `limit`, `columns`, `category`, `show_price`
*   **Exemple :** `[rentiva_vehicles_grid limit="12" columns="3" category="suv"]`

**7. Recherche unifiée :** formulaire combiné de recherche de location.
*   **Code court :** `[rentiva_unified_search]`
*   **Paramètres principaux :** `default_tab`, `show_location_select`, `style`
*   **Exemple :** `[rentiva_unified_search default_tab="rental" style="glass"]`

**8. Affichage des résultats de recherche :** grille de véhicules renvoyée par la recherche.
*   **Code court :** `[rentiva_search_results]`
*   **Paramètres principaux :** `layout`, `results_per_page`, `show_filters`
*   **Exemple :** `[rentiva_search_results layout="grid" results_per_page="12"]`

**9. Comparaison de véhicules :** comparaison des caractéristiques côte à côte.
*   **Code court :** `[rentiva_vehicle_comparison]`
*   **Paramètres principaux :** `max_vehicles`, `show_prices`
*   **Exemple :** `[rentiva_vehicle_comparison max_vehicles="4" show_prices="1"]`

### 3. Module de compte utilisateur
(**Auth=Oui** — actif uniquement pour les utilisateurs connectés) :

**10. Tableau de bord client (retiré en 6.2.0) :** affiche au client connecté une ligne et un lien vers Mon compte ; les visiteurs ne voient rien. Utilisez plutôt la page Mon compte.
*   **Code court :** `[rentiva_user_dashboard]`
*   **Paramètres principaux :** -
*   **Référence :** [Tableau de bord principal du compte (retiré)](./user-dashboard)

**11. Mes réservations :** liste des réservations en cours ou passées.
*   **Code court :** `[rentiva_my_bookings]`
*   **Paramètres principaux :** `limit`, `status`
*   **Exemple :** `[rentiva_my_bookings limit="10" status="confirmed"]`

**12. Mes favoris :** véhicules enregistrés en favoris par l’utilisateur.
*   **Code court :** `[rentiva_my_favorites]`
*   **Paramètres principaux :** `limit`, `columns`, `show_availability_status`
*   **Exemple :** `[rentiva_my_favorites columns="4"]`

**13. Historique des paiements :** reçus et enregistrements des transactions.
*   **Code court :** `[rentiva_payment_history]`
*   **Paramètres principaux :** `limit`, `show_payment_method`
*   **Exemple :** `[rentiva_payment_history limit="20"]`

**14. Résolveur de commission :** système propre aux affiliés / vendeurs.
*   **Code court :** `[rentiva_commission_resolver]`
*   **Paramètres principaux :** -
*   **Exemple :** `[rentiva_commission_resolver]`

### 4. Module des services de transfert

**15. Formulaire de recherche de transfert :** sélection du lieu de prise en charge / de dépose du passager.
*   **Code court :** `[rentiva_transfer_search]`
*   **Paramètres principaux :** `show_pickup`, `show_dropoff`
*   **Exemple :** `[rentiva_transfer_search show_pickup="1" show_dropoff="1"]`

**16. Résultats de transfert :** liste des tarifs de transfert.
*   **Code court :** `[rentiva_transfer_results]`
*   **Paramètres principaux :** `limit`, `show_luggage_info`
*   **Exemple :** `[rentiva_transfer_results limit="10" show_luggage_info="1"]`

**17. Itinéraires populaires (v4.34.0+) :** vitrine des itinéraires de transfert VIP sur la page d’accueil ; les cartes cliquables renvoient directement vers la recherche de transfert.
*   **Code court :** `[rentiva_popular_routes]`
*   **Paramètres principaux :** `limit`, `columns`, `order`, `featured_only`, `filter_origin_city`
*   **Exemple :** `[rentiva_popular_routes columns="3" limit="6" order="featured"]`
*   **Référence :** [Itinéraires populaires](./popular-routes)

### 5. Module d’assistance et d’engagement

**18. Messages (système de tickets) :**
*   **Code court :** `[rentiva_messages]`
*   **Paramètres principaux :** `show_thread_preview`
*   **Exemple :** `[rentiva_messages show_thread_preview="1"]`

**19. Formulaire de contact et de commentaires :**
*   **Code court :** `[rentiva_contact]`
*   **Paramètres principaux :** `email_to`, `type`, `show_booking_id_field`
*   **Exemple :** `[rentiva_contact email_to="info@rentiva.com" show_booking_id_field="1"]`

**20. Témoignages / avis :**
*   **Code court :** `[rentiva_testimonials]`
*   **Paramètres principaux :** `limit`, `columns`, `filter_rating`
*   **Exemple :** `[rentiva_testimonials limit="5" columns="3" filter_rating="5"]`

**21. Formulaire de notation et d’avis sur un véhicule :**
*   **Code court :** `[rentiva_vehicle_rating_form]`
*   **Paramètres principaux :** `vehicle_id`, `show_form`, `show_ratings_list`
*   **Exemple :** `[rentiva_vehicle_rating_form vehicle_id="45"]`

**22. Preuve de concept (POC) de la page d’accueil :**
*   **Code court :** `[rentiva_home_poc]`
*   **Paramètres principaux :** (expérimental)
*   **Exemple :** `[rentiva_home_poc]`

### 6. Module vendeur
Pour les partenaires commerciaux qui souhaitent proposer leurs véhicules à la location sur la plateforme :

**23. Formulaire de candidature vendeur / entreprise :**
*   **Code court :** `[rentiva_vendor_apply]`
*   **Paramètres principaux :** -
*   **Exemple :** `[rentiva_vendor_apply]`

**24. Écran de soumission de véhicule :**
*   **Code court :** `[rentiva_vehicle_submit]`
*   **Paramètres principaux :** (paramètres de vérification du compte)
*   **Exemple :** `[rentiva_vehicle_submit]`

**25. Profil public du vendeur (v4.37.0+) :**
*   **Code court :** `[rentiva_vendor_profile]`
*   **Paramètres principaux :** `slug`, `show_badge`, `show_about`, `show_vehicles`, `show_reviews`, `show_location`, `max_vehicles`, `max_reviews`
*   **Exemple :** `[rentiva_vendor_profile slug="akif-otomotiv"]`
*   **Référence :** [Profil public du vendeur](./vendor-profile)

**26. Annuaire des vendeurs (v4.38.0+) :**
*   **Code court :** `[rentiva_vendor_directory]`
*   **Paramètres principaux :** `per_page`, `default_sort`, `show_filter_bar`, `show_breadcrumb`, `show_pagination`, `empty_message`
*   **Exemple :** `[rentiva_vendor_directory per_page="12" default_sort="rating"]`
*   **Référence :** [Annuaire des vendeurs](./vendor-directory)

**27. Boîte de réception des réservations du vendeur (panneau uniquement) :**
*   **Code court :** `[rentiva_vendor_bookings]`
*   **Paramètres principaux :** `limit` (taille de page, 10 par défaut)
*   **Exemple :** `[rentiva_vendor_bookings limit="10"]`
*   **Référence :** [Liste des réservations du vendeur](./vendor-bookings)

**28. Registre du vendeur (panneau uniquement, transactions financières) :**
*   **Code court :** `[rentiva_vendor_ledger]`
*   **Paramètres principaux :** aucun (filtres d’URL uniquement — `paged`, type, plage de dates)
*   **Exemple :** `[rentiva_vendor_ledger]`
*   **Référence :** [Registre du vendeur](./vendor-ledger)

---

## 🛠️ Gestion et vérification des pages manquantes

L’écran MHM Rentiva > Pages de codes courts (tableau de bord) fournit les informations suivantes pour aider les administrateurs :

*   **Messages des 19 pages actives :** lors de l’installation de l’extension, celle-ci crée automatiquement les **pages d’URL principales liées à 19 de ces codes courts** (`/booking/`, `/support/`, etc.) et les affiche comme « Actif ». Les autres codes courts peuvent être ajoutés à des pages supplémentaires selon vos besoins (par ex. `/vendor-panel/`).
*   **Débogage et cache :** si un code court est supprimé par erreur d’une page, le compteur **« Pages manquantes »** et le bouton « Debug » du panneau vous permettent d’identifier la fonction qui n’est plus en ligne.

### Résumé de la section
- **28 codes courts :** couvrent chaque aspect de votre projet, des réservations au B2B.
- **Rendu à source unique :** utilisez les codes courts dans l’éditeur classique, Elementor ou Gutenberg — tous reposent sur le même système central.
- **Flexibilité des paramètres :** transmettez des données externes à chaque code court pour modifier la mise en page, les limites de requête, etc.

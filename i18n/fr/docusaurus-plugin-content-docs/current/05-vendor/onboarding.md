---
id: onboarding
title: "Intégration des vendeurs"
sidebar_label: "Intégration"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite vs Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Cette page fournit une explication technique du processus d’intégration des vendeurs — du formulaire de candidature à l’approbation par l’administrateur, en passant par l’attribution du rôle et la synchronisation des données.
:::

# 🚀 Processus d’intégration des vendeurs

Le module d’intégration de MHM Rentiva utilise un **mécanisme d’approbation en deux étapes** afin de garantir une structure de place de marché maîtrisée.

---

## 📝 1. Formulaire de candidature et code court

Les candidatures des vendeurs sont envoyées via un formulaire affiché par le code court `[rentiva_vendor_apply]`.

### Mise en œuvre technique
- **Classe :** `MHMRentiva\Admin\Frontend\Shortcodes\Vendor\VendorApply`
- **Gestionnaire AJAX :** s’exécute via la méthode `handle_ajax()` sur l’action `mhmrentiva_vendor_apply`.
- **Sécurité :** la protection CSRF est assurée à l’aide de `wp_create_nonce('mhmrentiva_vendor_apply_nonce')` pour chaque candidature.

### Champs obligatoires
| Champ | Clé méta | Type | Chiffré |
|---|---|---|---|
| Nom complet | `_vendor_full_name` | Texte | Non |
| Téléphone | `_vendor_phone` | Texte | Non |
| Ville / Région | `_vendor_city` | SelectWoo | Non |
| **IBAN** | `_vendor_iban` | Texte | **Oui (chiffré)** |
| **Titulaire du compte** | `_vendor_account_holder` | Texte | Non |
| Pièce d’identité | `_vendor_doc_id` | Fichier | Non |
| Permis de conduire | `_vendor_doc_license` | Fichier | Non |
| Justificatif de domicile | `_vendor_doc_address` | Fichier | Non |

### Champs facultatifs
| Champ | Clé méta | Type | Remarque |
|---|---|---|---|
| Centre des impôts | `_vendor_tax_office` | Texte | Ajouté en v4.23.1 |

:::info Modifications du formulaire en v4.23.1
- **Zones de service :** la section de cases à cocher a été supprimée et remplacée par une note d’information.
- **Assurance du véhicule :** retirée du formulaire de candidature et déplacée vers le formulaire de soumission de véhicule (`[rentiva_vehicle_submit]`).
- **Sélection de la ville :** convertie d’un champ texte (`<datalist>`) en un composant `<select>` + SelectWoo de WooCommerce (`CityHelper::render_select()`).
- **Titulaire du compte :** nouveau champ obligatoire — informations sur le titulaire du compte bancaire.
- **Centre des impôts :** nouveau champ facultatif.
:::

### Contrat vendeur (v4.61.0)

Vous pouvez exiger que les candidats lisent et acceptent un **contrat vendeur** avant de pouvoir envoyer leur candidature.

- Activez **Exiger le contrat vendeur** dans **Réglages → Place de marché des vendeurs → Contrat vendeur**. Le champ **Texte du contrat** situé en dessous contient le texte présenté aux candidats.
- Lorsque cette option est activée, le formulaire de candidature affiche le contrat ainsi qu’une **case de consentement obligatoire** — le formulaire ne peut pas être envoyé tant qu’elle n’est pas cochée. La même exigence est appliquée **côté serveur**, de sorte que cette étape ne peut pas être contournée en manipulant le formulaire.
- L’acceptation est enregistrée comme preuve (avec un **horodatage**) sur la candidature et affichée dans le détail de la candidature, ce qui vous permet de garder une trace de qui a accepté et quand.
- **Texte vide :** si vous activez le contrat en laissant le texte vide, les candidats voient un modèle intégré comportant huit sections : vos véhicules et annonces, les réservations, la commission et les versements, les annulations, les dommages, l’assurance et la responsabilité, les données personnelles, la suspension et la fin du contrat, et les modifications. Ce modèle est un point de départ, pas un conseil juridique : relisez-le et adaptez-le à votre activité et à la législation locale.
- **Mise en forme :** le texte accepte une mise en forme légère : `# Heading`, `**bold**`, `- list item` et `---` pour une ligne. Aucun autre HTML n’est affiché.

---

## 🛡️ 2. Contrôles d’éligibilité (`Eligibility`)

Avant qu’un utilisateur puisse postuler, les règles suivantes sont vérifiées via `VendorApplicationManager::can_apply()` :
1. L’utilisateur ne doit pas déjà disposer du rôle `rentiva_vendor`.
2. Aucune candidature en attente ne doit déjà exister.
3. La vérification `Mode::canUseVendorMarketplace()` doit confirmer que la licence prend en charge cette fonctionnalité.

---

## 🔒 3. Stockage et sécurité des données

Les candidatures sont enregistrées en tant qu’entrées du CPT `mhmrentiva_vendor_app`.

### Chiffrement de l’IBAN et des documents
Les IBAN et les pièces d’identité ne sont jamais écrits en clair dans la base de données ; ils sont chiffrés et liés à leur enregistrement, et les documents sont conservés dans un stockage privé. Vous pouvez les protéger avec votre propre clé. Consultez [Sécurité et confidentialité](/docs/vendor/security-privacy).

---

## ⚙️ 4. Approbation par l’administrateur et attribution du rôle

### Processus d’approbation (`Approve`)
Lorsque l’on clique sur « Approuver » dans l’interface d’administration, `VendorOnboardingController::approve()` effectue successivement les opérations suivantes :
1. **Mise à niveau du rôle :** le rôle `rentiva_vendor` est attribué à l’utilisateur.
2. **Synchronisation des métadonnées :** les données de la publication de candidature (`_vendor_*`) sont copiées dans les tables de métadonnées utilisateur (`_mhmrentiva_vendor_*`). Depuis la v4.23.1, les champs `_vendor_account_holder` et `_vendor_tax_office` sont également synchronisés.
3. **Journalisation :** la date d’approbation et l’ID de l’administrateur ayant approuvé sont enregistrés.
4. **Notification :** le hook `mhmrentiva_vendor_approved` est déclenché.

### Processus de refus (`Reject`)
Lorsque l’administrateur refuse une candidature :
1. Le statut de la candidature passe à `trash`.
2. Le motif du refus est écrit dans `_vendor_rejection_note`.
3. Le hook `mhmrentiva_vendor_rejected` est déclenché.

---

## 📧 5. Notifications par e-mail

Tous les changements de statut au cours du cycle de vie du vendeur sont gérés par la classe `VendorNotifications` :
- **Candidature reçue :** le candidat est informé que sa candidature est en cours d’examen.
- **Approuvée :** un message de bienvenue et les informations d’accès au tableau de bord sont envoyés.
- **Refusée :** un e-mail d’information indiquant le motif du refus est envoyé.

---

## 🚗 6. Processus de soumission de véhicule (v4.23.0)

Une fois approuvé, le vendeur peut ajouter des véhicules à l’aide du formulaire `[rentiva_vehicle_submit]`. Fonctionnalités ajoutées en v4.23.0 :

### Sélection des lieux et trajets filtrée par ville
Les lieux et trajets de transfert sont filtrés en fonction de la valeur méta `_vendor_city` du vendeur. `LocationProvider::get_by_city()` est utilisé pour effectuer la requête par ville.

### Tarification par trajet
Les vendeurs peuvent définir leur propre prix pour chaque trajet. La fourchette `min_price` / `max_price` définie par l’administrateur est appliquée. Clé méta : `_mhmrentiva_transfer_route_prices` (JSON).

### Champs de capacité
- **Capacité en passagers :** nombre maximal de passagers.
- **Limites de bagages :** capacités en grands et petits bagages.

### Téléversement du certificat d’immatriculation
Les vendeurs peuvent téléverser le certificat d’immatriculation du véhicule via le formulaire. Ce document est examiné par l’administrateur à des fins de vérification.

### Téléversement de l’attestation d’assurance du véhicule (v4.23.1)
Une attestation d’assurance peut être téléversée en plus du certificat d’immatriculation. Clé méta : `_mhmrentiva_vehicle_insurance_doc`. Ce champ a été déplacé du formulaire de candidature vers le formulaire de soumission de véhicule — ce qui permet une attestation d’assurance distincte pour chaque véhicule.

### Étape d’annonce payante (v4.24.1)

Si le système d’annonces payantes est activé par l’administrateur, le véhicule est enregistré en tant que **brouillon** lorsque le vendeur envoie le formulaire, et le vendeur est redirigé vers la page de paiement WooCommerce. Une fois le paiement effectué, le véhicule passe automatiquement au statut « En attente de relecture ». Consultez [Système d’annonces payantes](/docs/vendor/vendor-management#-paid-listing-system-v4241) pour plus de détails.

### Modification et nouvel examen
Lorsqu’un vendeur modifie un champ critique (marque, modèle, numéro d’immatriculation, etc.), le véhicule est automatiquement remis en file d’attente pour examen (`VendorVehicleReviewManager`). Les modifications mineures (prix, description) sont publiées immédiatement.

### Badge vendeur
Les véhicules des vendeurs sont signalés par un badge vendeur sur les fiches véhicules.

---

### Ce que voit le candidat (6.7.0)
Le formulaire (**Informations personnelles**, **Informations financières**, **À propos de vous**, **Documents obligatoires** et, s’il est activé, **Contrat vendeur**) se trouve également dans l’onglet **Devenir vendeur** de Mon compte. Les champs **Numéro fiscal** (10 ou 11 chiffres) et **Centre des impôts** sont facultatifs ; la **Courte biographie** est affichée sur le profil public. L’IBAN est vérifié lors de l’envoi du formulaire. Après l’envoi, le candidat voit *Votre candidature est en cours d’examen.* et reçoit le résultat par e-mail. Un vendeur suspendu voit *Votre compte vendeur est suspendu.* Un vendeur approuvé voit *Vous êtes déjà vendeur sur ce site.* avec un bouton **Accéder à l’espace vendeur**. Un compte dont vous avez annulé le statut de vendeur et que vous avez bloqué voit *Ce compte ne peut pas postuler pour devenir vendeur.* avec **Parcourir les véhicules** et **Écrire à l’administration**.

### Le formulaire d’annonce dans l’espace vendeur (6.7.0)
**+ Nouvelle annonce** dans l’espace vendeur ouvre le formulaire de véhicule à l’intérieur de l’espace. La ville est celle indiquée dans **Mon profil** et est en lecture seule ; le lieu de prise en charge n’est pas demandé pour les véhicules uniquement destinés au transfert ; la couleur et le kilométrage sont facultatifs ; la cylindrée n’est pas demandée pour un véhicule électrique. Les photos s’ajoutent au fur et à mesure que le vendeur les ajoute (la première est la photo principale, chacune peut être supprimée, un compteur indique combien sont utilisées par rapport au minimum et au maximum). Le certificat d’immatriculation et l’attestation d’assurance ne sont visibles que par vous. En cas de frais d’annonce, le vendeur est redirigé vers la page de paiement après l’envoi ; sinon, l’annonce est soumise à examen et, une fois approuvée, reste en ligne pendant la durée de l’annonce.

## Résumé de la section
- Le processus d’intégration repose entièrement sur AJAX et ne nécessite aucune actualisation de la page.
- Les données financières sensibles (IBAN) et les pièces d’identité sont stockées sous forme chiffrée.
- La synchronisation du rôle et des métadonnées s’exécute comme une opération atomique.
- Le formulaire de candidature prend en charge le téléversement de 3 documents (pièce d’identité, permis, justificatif de domicile). L’attestation d’assurance a été déplacée vers le formulaire de soumission de véhicule en v4.23.1.
- Le formulaire de soumission de véhicule comprend la sélection des lieux et trajets filtrée par ville, la tarification par trajet et le téléversement de l’attestation d’assurance.
- La sélection de la ville utilise le composant SelectWoo dans tous les formulaires (v4.23.1).
- Si la fonctionnalité d’annonces payantes est activée, l’envoi du formulaire de véhicule redirige vers la page de paiement WC (v4.24.1).

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Mise à jour des états de candidature, du formulaire d’annonce dans l’espace vendeur et du chiffrement des IBAN et des documents. |
| 18.11.2026 | Pro 6.5.0 | Documentation du modèle de contrat intégré pour un texte vide et de la mise en forme légère. |
| 29.06.2026 | 4.61.0 | Documentation de l’étape du contrat vendeur : case de consentement obligatoire sur le formulaire de candidature, application côté serveur et preuve d’acceptation horodatée sur la candidature. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 01.04.2026 | 4.24.1 | Étape d’annonce payante : ajout du flux soumission du véhicule → brouillon → paiement WC → en attente d’examen. |
| 28.03.2026 | 4.23.1 | Formulaire de candidature : suppression des Zones de service et de l’Assurance du véhicule. Ajout du Titulaire du compte (obligatoire) et du Centre des impôts (facultatif). Sélection de la ville convertie en SelectWoo. Attestation d’assurance du véhicule déplacée vers le formulaire de soumission de véhicule. Mise à jour de la synchronisation des métadonnées. |
| 27.03.2026 | 4.23.0 | Ajout du téléversement de documents (4 types), du processus de soumission de véhicule, de la sélection des trajets filtrée par ville, de la tarification par trajet, des champs de capacité et du mécanisme de nouvel examen. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec les détails du chiffrement HMAC et de la synchronisation des métadonnées. |

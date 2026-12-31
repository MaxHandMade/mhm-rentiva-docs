---
id: post-types
title: "Types de publication personnalisés"
sidebar_label: "Types de publication personnalisés"
sidebar_position: 10
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
MHM Rentiva étend les tables standard de WordPress avec une architecture de types de publication personnalisés (Custom Post Types, CPT) afin de gérer une logique métier complexe.
:::

# 🗄️ Types de publication personnalisés

L’extension stocke les données en deux groupes principaux : « Opérationnel » (véhicules/réservations) et « Système » (versements/journaux).

---

## 💰 1. Types de publication financiers

### `mhmrentiva_payout` (demandes de versement)
Gère les demandes de paiement des vendeurs dans le cadre du flux de travail Model B.
- **Utilisation :** contient les statuts du flux de travail hors registre comptable (En attente, Approuvé, En cours de traitement).
- **Sécurité :** seuls les utilisateurs disposant de la capacité `manage_options` ou `rentiva_financial_manager` peuvent consulter ces enregistrements.
- **Relation :** chaque enregistrement de versement correspond à des lignes `mhmrentiva_ledger` dans la base de données via l’ID de transaction.

---

## 💬 2. Types de publication de communication

### `mhmrentiva_message` (messages)
Gère le trafic de messagerie entre les clients, les vendeurs et les administrateurs.
- **Gestion des fils de discussion :** regroupe les messages via la clé méta `_mhmrentiva_thread_id`.
- **Prise en charge des UUID :** les ID de fil de discussion acceptent à la fois le format entier et le format UUID (chaîne).
- **Visibilité :** masqué dans le menu d’administration standard ; géré via une interface de messagerie dédiée.

---

## 🪵 3. Types de publication système et d’audit

### `mhmrentiva_app_log` (journaux de l’application)
Stocke les erreurs système, les appels API critiques et les pistes d’audit.
- **Nettoyage automatique (conservation) :** la routine `LogRetention::purge()`, exécutée quotidiennement, supprime par défaut les enregistrements datant de plus de 30 jours.
- **Catégories :** journalise aux niveaux de gravité Error, Info et Critical.

---

## 4. Types de publication opérationnels

L’extension fonctionne avec les CPT suivants :
- **`mhmrentiva_vehicle` :** parc de véhicules de location.
- **`mhmrentiva_booking` :** enregistrements de réservation et calendrier.
- **`mhmrentiva_addon` :** services supplémentaires pour les véhicules (siège enfant, GPS, assurance, etc.).

---

### Méta des enregistrements de réservation depuis la version 6.6.0

Les documents de réservation, le verrou de conservation et la fenêtre de paiement stockent ces clés méta sur une publication `mhmrentiva_booking`. Lisez les documents via les classes propres à l’extension plutôt que via les lignes brutes : un document est une enveloppe JSON canonique scellée, accompagnée d’un hachage sha256.

| Clé méta | Contenu |
| :--- | :--- |
| `_mhmrentiva_legal_doc` | Un document scellé par ligne (contrat de location, avenant, procès-verbal de remise ou de restitution) : enveloppe JSON et hachage sha256. Une correction constitue une nouvelle ligne ; la ligne corrigée est conservée. Non modifiable. |
| `_mhmrentiva_legal_delivery` | Une ligne par envoi d’un document au locataire (e-mail, copie imprimée, échec, mode test). |
| `_mhmrentiva_handover_pickup_delivered_at` | Date à laquelle le locataire a reçu pour la première fois un procès-verbal de remise. |
| `_mhmrentiva_handover_return_delivered_at` | Date à laquelle le locataire a reçu pour la première fois un procès-verbal de restitution. |
| `_mhmrentiva_agreement_seal_failed` | Un échec de scellement du contrat de location accepté : date et code d’erreur. Effacé par un scellement réussi. |
| `_mhmrentiva_prepayment_notice` | Une ligne par affichage de l’avis de prépaiement (emplacement, version du texte, montant, devise, mode, confirmation, et si la page l’a réellement affiché). |
| `_mhmrentiva_legal_lock_started_at` | Date à laquelle le verrou de conservation a commencé sur la réservation. |
| `_mhmrentiva_legal_retain_until` | La date jusqu’à laquelle la réservation est conservée (la durée de conservation que vous avez définie, calculée à partir du dernier document). |
| `_mhmrentiva_legal_unlock` | Une ligne par levée du verrou : administrateur, heure et motif. |
| `_mhmrentiva_privacy_retained_at` | Date à laquelle un effacement de données personnelles a conservé la réservation pour la dernière fois, afin qu’un traitement portant sur de nombreuses réservations conservées puisse avancer. |
| `_mhmrentiva_payment_window_minutes` | La fenêtre de paiement sous laquelle la réservation a été effectuée, afin qu’une modification ultérieure du réglage ne la change pas. |

Utilisez `LegalLock::is_locked( $booking_id )` pour savoir si une réservation est conservée ; le filtre `mhmrentiva_legal_lock_allows_delete` permet d’en libérer une. Consultez [Hooks et filtres](./core/hooks-and-filters.md).

---

## 5. Types de publication de la place de marché des vendeurs (Pro)

### `mhmrentiva_vendor_app` (candidatures de vendeurs)
Gère les candidatures des vendeurs au sein de la place de marché des vendeurs.
- **Slug du CPT :** `mhmrentiva_vendor_app` (14 caractères — conforme à la limite de 20 caractères de WordPress). **REMARQUE :** ce n’est PAS `mhmrentiva_vendor_application`.
- **Utilisation :** le processus d’intégration des vendeurs (candidature, approbation, refus, suspension) passe par ce CPT.
- **Gestion :** opérations CRUD via `VendorApplicationManager` ; transitions de statut (approuver/refuser/suspendre) via `VendorOnboardingController`.
- **Sécurité :** les données IBAN sont chiffrées en AES-256-CBC (indicateur `OPENSSL_RAW_DATA`). Si OpenSSL n’est pas disponible, une chaîne vide est renvoyée — le texte en clair n’est JAMAIS stocké.
- **Fichier :** `src/Admin/Vendor/PostType/VendorApplication.php`

## Résumé de la section
- Les CPT sont optimisés avec `no_found_rows` et des requêtes méta limitées afin de réduire la charge de la base de données.
- Les enregistrements financiers (`mhmrentiva_payout`) ne sont jamais supprimés directement de la base de données ; ils sont archivés via un changement de statut.
- Les journaux (`mhmrentiva_app_log`) sont purgés régulièrement pour des raisons de performances.
- Les candidatures de vendeurs sont stockées dans le CPT `mhmrentiva_vendor_app` (14 caractères, dans la limite de 20 caractères de WP).

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 14.12.2026 | 6.6.0 | Ajout des méta d’enregistrement de réservation pour les documents, le verrou de conservation et la fenêtre de paiement. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 27.03.2026 | 4.23.0 | Ajout des CPT `mhmrentiva_addon` et `mhmrentiva_vendor_app` et des détails sur la place de marché des vendeurs. |
| 19.03.2026 | 4.21.2 | Ajout des détails sur `mhmrentiva_payout`, `mhmrentiva_message` et `LogRetention`. |

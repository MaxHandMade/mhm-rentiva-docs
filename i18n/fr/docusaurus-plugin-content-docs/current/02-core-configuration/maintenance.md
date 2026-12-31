---
id: maintenance
title: "Maintenance et nettoyage de la base de données"
sidebar_label: "Nettoyage de la base"
sidebar_position: 14
slug: /core-configuration/maintenance
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Supprimer régulièrement les données inutiles et optimiser les tables de la base de données est essentiel pour les performances du système sur le long terme. Ces opérations se gèrent depuis l’onglet **MHM Rentiva > Réglages > Nettoyage de la base de données**.

---

## 🧹 Outils de nettoyage de la base de données

Le panneau propose six boutons que vous pouvez lancer en un seul clic :

1.  **Analyser la base de données :** analyse la base de données et remplit le **Rapport de nettoyage de la base de données** ci-dessous (le bouton affiche ensuite *Analyze Integrity*).
2.  **Nettoyer les métadonnées orphelines :** supprime les métadonnées laissées par des véhicules ou des réservations supprimés.
3.  **Nettoyer les transients expirés :** supprime les données système temporaires (transients) expirées.
4.  **Optimiser le chargement automatique :** optimise les options `autoload` que WordPress charge à chaque requête, ce qui améliore la vitesse.
5.  **Optimiser les tables :** récupère l’espace perdu (overhead) dans les tables MySQL et actualise les index.
6.  **Purger les anciens journaux :** supprime définitivement les journaux et les entrées de file d’attente de plus de 30 jours.

Les **clés méta invalides** se nettoient depuis le rapport lui-même : après une analyse, la ligne *Invalid Meta Keys* affiche un bouton **Nettoyer** lorsqu’il y a quelque chose à supprimer. Depuis la version 6.1.5, ce nettoyage ne touche pas aux clés sous `_mhmcs_` : elles appartiennent à MHM Currency Switcher (les prix fixes de chaque produit et, lorsque les commandes sont stockées sous forme d’articles, la devise et le taux de change enregistrés sur chaque commande), et non à MHM Rentiva.

:::info Pas de sauvegarde, pas de suppression (6.1.5)
Les nettoyages des métadonnées invalides, des métadonnées orphelines et des anciens journaux copient d’abord ce qu’ils s’apprêtent à supprimer dans une table de sauvegarde. Si cette table de sauvegarde ne peut pas être créée ou remplie, le nettoyage **ne supprime rien**, vous en indique la raison et supprime la table de sauvegarde qu’il n’a pas pu remplir. Les sauvegardes créées à chaque exécution sont listées sous **Sauvegardes incrémentielles de nettoyage**.
:::

---

### 🖼️ IMAGE : PANNEAU DE NETTOYAGE DE LA BASE DE DONNÉES
*(Onglet Réglages > Nettoyage de la base de données et tableau du rapport de nettoyage)*

---

## 💾 Instantané du système (sauvegarde)

Avant toute opération critique, vous pouvez effectuer une sauvegarde complète de toutes vos données de location (véhicules, définitions, réservations).

- **Stockage sécurisé :** les sauvegardes sont stockées dans un répertoire protégé, sans accès public depuis le Web.
- **Restauration (retour arrière) :** en cas d’erreur, vous pouvez revenir à un état antérieur en un seul clic depuis la liste « Sauvegardes incrémentielles de nettoyage ».

:::caution Avertissement critique
Les opérations de nettoyage sont irréversibles. Créez toujours une copie de votre système à l’aide du bouton **« Créer un instantané »** avant de continuer.
:::

---

## 📊 Rapport de nettoyage de la base de données

Après une opération, le système fournit un rapport détaillé indiquant la quantité de données (en nombre et en taille) nettoyée dans chaque catégorie.

### Suivi des tables personnalisées
Vous pouvez surveiller en temps réel, depuis cet écran, le nombre de lignes et la taille sur disque des tables propres à l’extension, telles que `payment_log`, `transfer_routes` et `message_logs`.

---

## Désinstallation et nettoyage des tables

Lorsque l’extension est entièrement retirée (supprimée), le programme de désinstallation supprime son contenu et ses propres tables.

**Contenu supprimé.** Les véhicules, les réservations, les services supplémentaires, les messages de contact et les deux types de journaux sont des articles WordPress, et non des tables, et sont supprimés en tant qu’articles : `mhmrentiva_vehicle`, `mhmrentiva_booking`, `mhmrentiva_addon`, `mhmrentiva_contact`, `mhmrentiva_app_log`, `mhmrentiva_email_log`. Les enregistrements qui portent encore les types de publication antérieurs à la version 6.0.0, `vehicle` et `vehicle_booking`, sont supprimés avec eux.

**Tables supprimées.**

- File d’attente et rapports : `mhmrentiva_queue`, `mhmrentiva_report_queue`, `mhmrentiva_notification_queue`
- Évaluations : `mhmrentiva_ratings`
- Enregistrements de paiement : `mhmrentiva_payment_log`
- Sessions : `mhmrentiva_sessions`
- Journaux des messages : `mhmrentiva_message_logs`
- Suivi multisite : `mhmrentiva_tenants`, `mhmrentiva_usage_metrics`
- Copies de récupération : `mhmrentiva_backup_records`
- Lieux de transfert : `rentiva_transfer_locations` (+ ancienne table `mhm_rentiva_transfer_locations`)
- Itinéraires de transfert : `rentiva_transfer_routes` (+ ancienne table `mhm_rentiva_transfer_routes`)

Les anciennes graphies de ces noms, antérieures à la version 6.0.0, sont également supprimées, et tout ce qui subsiste sous le préfixe de table propre à l’extension, `mhmrentiva_`, est ensuite balayé.

:::info Les six tables du module complémentaire ne sont PAS supprimées
Le registre des commissions, la politique de commission, les rapports des vendeurs, les tâches en arrière-plan, la piste d’audit des versements et le registre des clés appartiennent au module complémentaire payant, et la suppression de la version Lite les laisse intacts. Ils contiennent un historique financier en ajout seul, et un site qui supprime la version Lite s’apprête peut-être à la réinstaller. Chaque extension supprime ses propres données ; désinstallez le module complémentaire pour supprimer celles-ci.
:::

:::caution
La désinstallation est irréversible. Les données des véhicules, des réservations et des transferts sont définitivement supprimées. L’exception concerne une réservation soumise à la durée de conservation que vous avez définie (voir [Documents de location](../03-features-usage/rental-documents.md)) : elle est conservée avec ses enregistrements, et le rapport de désinstallation vous indique combien ont été conservées.

**Les comptes clients sont conservés.** Les clients sont des utilisateurs WordPress, et le programme de désinstallation ne supprime ni les utilisateurs ni leurs données de profil, seulement les réservations qui y faisaient référence.
:::

---

## Gestion du cache

Le cache du système se gère depuis l’accordéon **Cache** de l’onglet **Maintenance**. Cette section est rendue par `MaintenanceSettings::render_group_cache()` et fournit un point de contrôle unique (le problème de double rendu a été corrigé dans la v4.22.1).

---

### Résumé de la section
- Effectuez un **nettoyage périodique** pour éviter que la base de données ne s’alourdisse.
- Le système d’**instantanés** offre un filet de sécurité avant chaque opération.
- Les journaux peuvent être configurés pour être nettoyés automatiquement après 30 jours.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 17.09.2026 | 6.1.5 | Libellés des outils alignés sur l’écran ; nettoyage des métadonnées invalides, clés de Currency Switcher et règle « pas de sauvegarde, pas de suppression » documentés. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 27.03.2026 | 4.22.1 | 5 tables manquantes ajoutées au programme de désinstallation. Section Cache documentée comme point de rendu unique. |
| 19.03.2026 | 4.21.2 | Détails sur le nettoyage de la base de données et la sauvegarde ajoutés. |

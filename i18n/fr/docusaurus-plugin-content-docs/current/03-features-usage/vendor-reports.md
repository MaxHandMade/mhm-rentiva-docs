---
id: vendor-reports
title: "Signalements et contestations des vendeurs"
sidebar_label: "Signalements des vendeurs"
sidebar_position: 12
slug: /features-usage/vendor-reports
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité du module complémentaire **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info SPA React (depuis la v4.40.0)
La page d’administration Signalements des vendeurs a été migrée vers une **SPA React** en v4.40.0 (Faz 6). Les données sont récupérées via les points de terminaison REST `/wp-json/mhm-rentiva/v1/vendor-reports/*`. Composants : `VendorReportsPage`, `FilterBar`, `ReportTable`, `DetailView`, `ActionForm`, `StatusBadge`. Les messages flash utilisent le modèle `window.mhmRentivaVendorReports.flash` (le PHP `enqueue_assets()` lit `$_GET['updated']`/`$_GET['error']` avant que `history.replaceState` ne supprime les paramètres).
:::

Le système de signalements des vendeurs offre aux vendeurs un canal structuré pour faire remonter des problèmes à l’administrateur de la plateforme et pour contester des actions automatiques (comme les pénalités de retrait). Une table personnalisée, une fenêtre modale partagée, une page d’administration — cinq contextes différents la déclenchent. **Nécessite une licence Pro.**

Introduit dans la [v4.35.0](/blog/rentiva-v4.35.0-release).

---

## Qu’est-ce qu’un signalement de vendeur ?

Un signalement de vendeur est un message structuré qu’un vendeur vous adresse, à vous, l’administrateur. Ce n’est **pas** un message destiné aux clients et **pas** un avis public. Le système prend en charge cinq contextes :

| Contexte | Utilisé pour | Où le vendeur le lance (espace vendeur) |
| :--- | :--- | :--- |
| `booking` | Problèmes avec un client (absence, dommages, litige), ou une réservation que le vendeur ne peut pas honorer | **Signaler un problème** sur une ligne de réservation et sur la page **Détails** de la réservation |
| `mhmrentiva_vehicle` | Une modification d’annonce que le panneau ne permet pas (catégorie, prix, photos), ou un problème avec une annonce mise en pause | **Signaler un problème** sur une ligne d’annonce, et sur une ligne mise en pause dans l’historique du **Score de confiance** |
| `vehicle_action` | Motif donné lors d’un retrait ou d’une mise en pause : il suspend la pénalité | La fenêtre qui s’ouvre lorsque le vendeur clique sur **Retirer** ou **Mettre en pause** |
| `penalty` | Contester une pénalité déjà appliquée | **Contester la pénalité** dans l’historique du **Score de confiance** |
| `general` | Un message libre à votre attention | **Écrire à l’administrateur** sur **Score de confiance** et **Mon profil** |

Les cinq partagent une même structure de données (une ligne dans `wp_mhmrentiva_vendor_reports`) et le même écran d’administration. Un vendeur ne peut signaler que sa propre annonce, une réservation portant sur son propre véhicule ou une pénalité qui lui a été attribuée.

---

## Parcours vendeur — envoyer un signalement

### Depuis une réservation
1. Le vendeur ouvre **Réservations** dans l’espace vendeur.
2. Chaque ligne propose **Signaler un problème** (la page **Détails** de la réservation le propose également).
3. Une fenêtre s’ouvre avec un titre et une description (au moins 20 caractères).
4. L’envoi enregistre le signalement en tant que `open` et vous envoie un e-mail.

### Retirer ou mettre en pause une annonce
Par défaut, retirer une annonce coûte des points de confiance et inscrit une pénalité dans le registre : une part du chiffre d’affaires mensuel moyen du vendeur, qui augmente avec le nombre de retraits au cours des 12 derniers mois (par défaut 10 %, 25 % et 50 %, sous **Réglages > Place de marché des vendeurs > Réglages des pénalités de retrait**). Le vendeur peut expliquer pourquoi :

1. Dans **Mes annonces**, le vendeur clique sur **Retirer** (ou **Mettre en pause**).
2. La fenêtre affiche le coût : les retraits déjà effectués, la pénalité, le score de confiance avant et après, et le délai d’attente avant de pouvoir republier.
3. Le motif est facultatif. **Vide :** le vendeur accepte la pénalité. **Au moins 20 caractères :** il s’agit d’une contestation, enregistrée comme signalement `vehicle_action`, et la pénalité attend votre décision.
4. L’annonce est retirée (ou mise en pause) immédiatement dans les deux cas.
5. Tant que la contestation est ouverte ou en cours d’examen, la pénalité est suspendue. Si vous la refusez, la pénalité est appliquée ; si vous l’acceptez, la pénalité est annulée et le retrait n’est pas comptabilisé.

Un vendeur qui effectue un nouveau retrait alors qu’une contestation est ouverte ajoute le nouveau motif au même signalement ; les montants s’additionnent et votre décision les couvre tous. Une décision n’est prise qu’une seule fois : un signalement clôturé ne peut pas être rouvert. Une annonce que le vendeur ne peut pas retirer ne donne lieu à aucune contestation. **Mettre en pause** coûte des points de confiance mais pas d’argent, il n’y a donc aucune pénalité à contester.

### Contester une pénalité appliquée
Dans **Score de confiance > Historique du score et des pénalités**, une pénalité appliquée propose **Contester la pénalité**. Le vendeur rédige le motif et le signalement est enregistré en tant que `penalty`. La ligne affiche ensuite l’état de la contestation (**Ouvrir**, **En cours d’examen**, **Résolu**, **Rejeté**). Une contestation acceptée annule la pénalité et l’historique affiche *Contestation acceptée*.

### Contacter l’administrateur
**Écrire à l’administrateur** (sur **Score de confiance** et **Mon profil**) ouvre la fenêtre avec le contexte `general` pour un message libre : suggestions, questions sur le compte ou tout ce qui ne relève d’aucun des quatre autres contextes. Pour échanger avec le site, le vendeur peut aussi utiliser **Messages > Écrire à l’administration**.

---

## Parcours administrateur — traiter un signalement

### Page de liste

**MHM Rentiva > Signalements des vendeurs** ouvre une liste paginée filtrée par statut (par défaut : `open`) et par contexte. Colonnes :

- ID du signalement
- Nom du vendeur + ID
- Libellé du contexte (Réservation / Véhicule / Action sur le véhicule / Contestation de pénalité / Général)
- Titre (lien vers le détail)
- Pastille de statut
- Date de création
- Bouton d’action (ouvrir le détail)

### Page de détail

Cliquer sur un signalement ouvre la vue détaillée avec :

- Titre du signalement (en-tête)
- Statut, vendeur, contexte (avec lien context_id le cas échéant)
- Horodatage de l’envoi
- Description complète dans un bloc mis en forme
- Note d’administrateur existante (le cas échéant)
- Formulaire d’action (uniquement pour les signalements non finalisés) :
  - Zone de texte facultative pour la note d’administrateur
  - Trois boutons d’envoi : **Marquer comme résolu**, **Refuser**, **Marquer en cours d’examen**

### Effets de la résolution

| Contexte | « Marquer comme résolu » | « Refuser » |
| :--- | :--- | :--- |
| `booking` | Mise à jour du statut + e-mail au vendeur | Identique |
| `mhmrentiva_vehicle` | Identique | Identique |
| `vehicle_action` | Le retrait n’est pas comptabilisé et la pénalité suspendue est annulée | La pénalité suspendue est appliquée : le score baisse et le débit est inscrit au registre |
| `penalty` | La pénalité est annulée (une écriture compensatoire dans le registre) et l’historique affiche *Contestation acceptée* | La pénalité est maintenue ; la contestation est clôturée |
| `general` | Mise à jour du statut + e-mail | Identique |

Les deux résolutions envoient au vendeur un e-mail (modèle `vendor_report_resolved`) contenant la note d’administrateur et le nouveau statut.

### Marquer en cours d’examen

Définit `status=in_review`. La suspension de la pénalité reste active (in_review compte comme « ouvert » pour le callback du filtre). Aucun e-mail au vendeur — il s’agit d’un indicateur interne de tri.

---

## Le filtre de pénalité — `mhmrentiva_before_apply_penalty`

Deux points d’accroche de filtre encadrent la déduction du score et l’écriture dans le registre. Les extensions ou thèmes peuvent s’accrocher à ce filtre pour introduire des motifs de suspension supplémentaires au-delà des signalements des vendeurs :

```php
/**
 * @param bool   $apply      Whether to apply the penalty. Default true.
 * @param int    $vehicle_id Vehicle post ID.
 * @param int    $vendor_id  Vendor user ID.
 * @param string $reason     Penalty reason ('withdrawal').
 * @param float  $penalty    Pre-calculated penalty amount.
 */
add_filter('mhmrentiva_before_apply_penalty', function ($apply, $vehicle_id, $vendor_id, $reason, $penalty) {
    if ($reason === 'withdrawal' && my_holiday_freeze_active()) {
        return false; // suspend penalties during a platform-wide freeze
    }
    return $apply;
}, 20, 5);
```

Le `PenaltySuspensionHook` propre à l’extension s’enregistre avec la priorité 10. Tout callback de filtre qui renvoie `false` bloque la pénalité pour ce déclenchement du hook ; un signalement vendor_action ouvert n’est qu’un des motifs possibles parmi d’autres.

---

## Base de données

Nouvelle table personnalisée `{prefix}mhmrentiva_vendor_reports` :

| Colonne | Type | Remarques |
| :--- | :--- | :--- |
| `id` | BIGINT UNSIGNED AUTO_INCREMENT | Clé primaire |
| `vendor_id` | BIGINT UNSIGNED | Indexée |
| `context_type` | VARCHAR(20) | `booking` / `mhmrentiva_vehicle` / `vehicle_action` / `penalty` / `general` |
| `context_id` | VARCHAR(64) | ID entier, UUID du registre ou NULL |
| `title` | VARCHAR(255) | |
| `description` | LONGTEXT | Minimum de 20 caractères imposé au niveau de la couche service |
| `status` | VARCHAR(20) | `open` / `in_review` / `resolved` / `rejected` |
| `admin_note` | LONGTEXT | NULL jusqu’à la première action de l’administrateur |
| `admin_user_id` | BIGINT UNSIGNED | NULL jusqu’à la première action de l’administrateur |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |
| `resolved_at` | DATETIME | Défini lorsque le statut passe à un état final (resolved/rejected) |

Index : `vendor_id`, `context_type`, `context_id`, `status`, composite `(vendor_id, status)`, composite `(context_type, context_id, status)` (le chemin critique de recherche des signalements ouverts), `created_at`.

Classe de migration : `src/Core/Database/Migrations/VendorReportsMigration.php`. Enregistrée dans `DatabaseMigrator::run_migrations()`. `DatabaseMigrator::CURRENT_VERSION` passé de 3.5.0 à 3.6.0 pour déclencher la migration sur les installations existantes.

---

## Lite ou Pro

L’ensemble du système de signalements des vendeurs est conditionné par `Mode::canUseVendorMarketplace()`. Avec les offres Lite :

- Le sous-menu d’administration **Signalements des vendeurs** n’est pas enregistré.
- Le gestionnaire AJAX renvoie 403.
- La fenêtre modale partagée n’est pas chargée.
- Le callback du filtre de pénalité est toujours enregistré mais renvoie toujours `apply` sans modification (aucun signalement ouvert, puisque les vendeurs ne peuvent en déposer aucun).

En pratique, les vendeurs Lite retirent leurs véhicules à l’ancienne — pénalité directe, aucune saisie de motif, aucune voie de contestation. Le passage à Pro débloque le système complet.

Pour tester cela en local, activez une vraie licence sur le site local — depuis la version 5.0.0, aucune constante ni aucun réglage ne permet de débloquer Pro sans jeton de licence vérifié.

---

## Points d’extension pour les développeurs

| Hook / Classe | Rôle |
| :--- | :--- |
| `mhmrentiva_before_apply_penalty` | Filtre — conditionne la déduction du score et l’écriture dans le registre. Signature à 5 arguments. |
| `mhmrentiva_vendor_report_created` | Action — se déclenche après l’enregistrement d’un signalement. Le sous-système d’e-mails l’écoute. 3 arguments. |
| `mhmrentiva_vendor_report_resolved` | Action — se déclenche après le passage du statut à un état final. 3 arguments (report_id, vendor_id, new_status). |
| `VendorReportRepository` | API publique : `create()`, `find()`, `update_status()`, `find_by_vendor()`, `has_open_report_for()`, `reset_has_open_cache()` |
| `VendorReportService` | API publique : `create_report()`, `resolve_report()`, `reject_report()` |

---

## Composants React (v4.40.0+)

| Composant | Rôle |
| :--- | :--- |
| `VendorReportsPage` | Racine — orchestration de la vue liste et de la vue détail |
| `FilterBar` | Contrôles de filtre par statut et par contexte |
| `ReportTable` | Liste de signalements paginée et filtrable |
| `DetailView` | Détail complet du signalement avec les informations du vendeur et la description |
| `ActionForm` | Formulaire Résoudre / Refuser / Marquer en cours d’examen avec note d’administrateur |
| `StatusBadge` | Pastille de statut à code couleur (open / in_review / resolved / rejected) |

**Points de terminaison REST :**
- `GET /wp-json/mhm-rentiva/v1/vendor-reports` — liste paginée, filtrable par statut et par contexte
- `GET /wp-json/mhm-rentiva/v1/vendor-reports/{id}` — détail d’un signalement

Tous les points de terminaison nécessitent la capacité `manage_options`.

---

### Journal des modifications

| Date | Version | Remarque |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Les nombres précédant un nom (jours, réservations, véhicules) et le message de longueur minimale utilisent les formes du singulier et du pluriel dans toutes les langues fournies. |
| 01.12.2026 | Pro 6.7.0 | Partie vendeur réécrite pour l’espace vendeur reconstruit : point de départ de chaque signalement, fenêtre de retrait et de mise en pause, contestations, décisions acceptées et refusées. |
| 06.05.2026 | 4.40.0 | Migration complète vers une SPA React. VendorReportsPage, FilterBar, ReportTable, DetailView, ActionForm, StatusBadge. Modèle d’indicateur flash via `window.mhmRentivaVendorReports.flash`. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 05.04.2026 | 4.35.0 | Version initiale — introduction du système de signalements des vendeurs. 5 contextes (booking, vehicle, vehicle_action, penalty, general), filtre de suspension des pénalités, table personnalisée en base de données. |

---

## Voir aussi

- [Notes de version v4.35.0](/blog/rentiva-v4.35.0-release) — introduction de la fonctionnalité
- [Cycle de vie des véhicules](./vehicle-lifecycle) — flux de mise en pause/retrait/expiration auquel s’intègre le contexte `vehicle_action`
- [Candidature vendeur](./shortcodes/vendor-apply) — comment les vendeurs rejoignent la place de marché au départ

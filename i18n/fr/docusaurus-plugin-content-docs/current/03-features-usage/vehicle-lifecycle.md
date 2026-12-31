---
id: vehicle-lifecycle
title: "Gestion du cycle de vie des véhicules"
sidebar_label: "Cycle de vie"
sidebar_position: 4
slug: /features-usage/vehicle-lifecycle
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page décrit une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

La gestion du cycle de vie des véhicules contrôle toute la durée de vie de chaque véhicule sur la plateforme — de l’activation à l’expiration, du retrait à la remise en ligne — au moyen d’une machine à états fondée sur des règles. **Nécessite une licence Pro.**

---

## Machine à états

Chaque véhicule se trouve dans l’un des 5 états suivants :

| État | Description |
|-------|-------------|
| `pending_review` | Véhicule en attente de vérification, pas encore en ligne |
| `active` | Le véhicule est actif ; les clients peuvent le consulter et le louer |
| `paused` | Le vendeur l’a mis en pause temporairement ; le véhicule est masqué |
| `expired` | La période de publication de 90 jours est écoulée ; le véhicule est retiré des annonces |
| `withdrawn` | Le vendeur l’a retiré ; le véhicule a quitté la plateforme |

### Transitions autorisées

```
pending_review → active         (admin approval)
active         → paused         (vendor pause)
active         → withdrawn      (vendor withdraw)
paused         → active         (vendor resume)
paused         → withdrawn      (vendor withdraw)
expired        → active         (vendor renew)
withdrawn      → active         (vendor re-list)
```

Les transitions non définies sont rejetées par `VehicleLifecycleManager`.

---

## Période de publication de 90 jours

- Lorsqu’un véhicule passe à l’état `active`, un **compte à rebours de 90 jours** démarre.
- Une tâche cron quotidienne identifie les véhicules dont le délai est écoulé et les fait passer à l’état `expired`.
- Des e-mails d’avertissement sont automatiquement envoyés au vendeur :
  - **10 jours** avant l’expiration
  - **3 jours** avant l’expiration

> Un vendeur peut relancer une nouvelle période de 90 jours pour un véhicule expiré à l’aide de l’action **« Renouveler »**.

---

## Actions en libre-service des vendeurs

Les vendeurs peuvent gérer leurs véhicules sans intervention de l’administrateur :

### Mettre en pause
Le véhicule actif est temporairement retiré des annonces. Cela n’affecte pas les réservations en attente — le véhicule ne peut simplement plus recevoir de nouvelles réservations.

### Reprendre
Le véhicule en pause est réactivé. Le temps de publication restant reprend son cours (le décompte est suspendu tant que le véhicule est en pause).

### Retirer
Le véhicule est définitivement retiré de la plateforme. **Une pénalité peut s’appliquer** (voir ci-dessous).

### Renouveler
Un véhicule expiré est réactivé et une nouvelle période de 90 jours commence.

### Remettre en ligne
Un véhicule retiré est réintégré à la plateforme. L’historique du compteur de pénalités est conservé.

---

## Système de pénalités de retrait

Une pénalité progressive est appliquée afin de dissuader les vendeurs de retirer arbitrairement leurs véhicules :

| Nombre de retraits | Taux de pénalité |
|------------------|--------------|
| 1er retrait | Gratuit |
| 2e retrait | **10 %** du chiffre d’affaires mensuel moyen |
| 3e et suivants | **25 %** du chiffre d’affaires mensuel moyen |

**Fenêtre glissante de 12 mois :** le compteur de pénalités comptabilise les retraits effectués au cours des 12 derniers mois. Les retraits de plus de 12 mois sont exclus du décompte.

Les déductions sont automatiquement enregistrées dans le registre comptable et soustraites du calcul du prochain versement.

### Saisie du motif de retrait et contestation (v4.35.0)

Depuis la [v4.35.0](/blog/rentiva-v4.35.0-release), les vendeurs peuvent indiquer un motif lors du retrait d’un véhicule. L’ancienne boîte de dialogue `confirm()` du navigateur a été remplacée par la **fenêtre modale de signalement vendeur** partagée, qui demande un motif (20 caractères minimum). Lorsqu’un motif est fourni :

1. Un signalement `vehicle_action` est enregistré avec `status=open` avant l’exécution de la requête AJAX de retrait.
2. Dans `VehicleLifecycleManager::withdraw()`, le nouveau filtre `mhmrentiva_before_apply_penalty` vérifie la présence du signalement ouvert. Le callback `PenaltySuspensionHook` renvoie `false`, **suspendant à la fois la déduction du score et le débit dans le registre**.
3. Le véhicule passe tout de même à l’état `withdrawn` (statut de la publication, méta de cycle de vie et date de délai de carence sont tous définis), mais la pénalité financière est suspendue dans l’attente de l’examen par l’administrateur.

L’administrateur examine la contestation dans **MHM Rentiva → Bayi Raporları** :

- **Résolu** (motif du vendeur accepté) → aucune action. Le score et le registre n’ont jamais été modifiés. Le vendeur ne perd aucun point et aucune TL.
- **Rejeté** (l’administrateur maintient la pénalité) → `apply_deferred_penalty()` s’exécute : `ReliabilityScoreCalculator::update()` recalcule le score (le retrait étant enregistré dans l’état, le score baisse), et `PenaltyRecorder::record_penalty()` inscrit le débit différé dans le registre. La pénalité s’applique rétroactivement.

Les soumissions sans paramètre POST `reason` restent rétrocompatibles — elles appliquent la pénalité immédiatement, comme auparavant. Consultez la page [Signalements des vendeurs](./vendor-reports) pour la documentation complète du système.

---

## Anti-contournement : protection des dates bloquées

Pour empêcher la manipulation des prix :

- Un vendeur ne peut pas annuler un véhicule ayant une réservation active pour le remettre en ligne aux mêmes dates à un prix plus élevé.
- Les dates des réservations annulées par le vendeur restent fermées aux nouvelles réservations pendant **30 jours**.
- `AntiGamingBlocker` stocke ces blocages à l’aide de la clé méta `_mhmrentiva_anti_gaming_blocks`.

---

## Score de fiabilité des vendeurs

Un score de fiabilité compris entre 0 et 100 est calculé pour chaque vendeur :

- Recalculé quotidiennement par `ReliabilityScoreCalculator`.
- **Facteurs pris en compte dans la formule :**
  - Taux de réservations terminées (positif)
  - Taux d’annulation (négatif)
  - Fréquence des retraits (négatif)
  - Durée des pauses (légèrement négatif)

| Score | Interprétation |
|-------|----------------|
| 80–100 | Vendeur fiable |
| 60–79 | Moyen |
| 40–59 | Nécessite une attention |
| 0–39 | Risque élevé |

L’administrateur voit le score actuel de chaque vendeur dans la liste des utilisateurs.

---

## Notifications par e-mail du cycle de vie

Des modèles d’e-mails automatiques existent pour toutes les transitions d’état :

| Événement | Destinataire |
|-------|-----------|
| Véhicule activé | Vendeur |
| Véhicule mis en pause | Vendeur |
| Pause terminée | Vendeur |
| Véhicule retiré | Vendeur + administrateur |
| Avertissement à 10 jours | Vendeur |
| Avertissement à 3 jours | Vendeur |
| Période de publication expirée | Vendeur + administrateur |
| Véhicule renouvelé | Vendeur |
| Véhicule remis en ligne | Vendeur |

---

## Interface d’administration

### Colonne de la liste des véhicules
Le statut de cycle de vie de chaque véhicule est affiché au moyen d’un badge de couleur :
- Vert Actif
- Jaune En pause
- Rouge Expiré
- Noir Retiré

### Boîte méta de modification du véhicule
La boîte méta **« Cycle de vie »** de l’écran de modification du véhicule affiche :
- L’indicateur du statut actuel
- Le bouton de changement de statut (transitions autorisées)
- La date d’expiration de la période de publication
- Le compteur de pénalités de retrait

### Liste des utilisateurs
Une colonne de score de fiabilité a été ajoutée aux lignes des vendeurs.

---

## Filtre des véhicules actifs en front-end

6 codes courts front-end excluent désormais automatiquement les véhicules en maintenance ou dans un état passif :

- `[rentiva_vehicles_grid]`
- `[rentiva_vehicles_list]`
- `[rentiva_featured_vehicles]`
- `[rentiva_vehicle_details]`
- `[rentiva_search_results]`
- `[rentiva_transfer_results]`

Les véhicules à l’état `expired` ou `withdrawn` sont automatiquement exclus des requêtes via `MetaQueryHelper`.

---

> **Note :** la gestion du cycle de vie des véhicules nécessite une licence **Pro**. Dans l’édition Lite, les véhicules sont gérés uniquement par le statut de publication WordPress (`publish`/`draft`) ; la machine à états, le système de pénalités et le score de fiabilité ne sont pas disponibles.

---
id: commission-rates
title: "Configuration des taux de commission"
sidebar_label: "Taux de commission"
sidebar_position: 11
slug: /vendor/commission-rates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Ce document explique comment MHM Rentiva détermine **quel taux de commission** s’applique à une réservation donnée, et où se trouve chacun des quatre écrans de configuration dans wp-admin. Pour savoir comment l’écriture `commission_credit` qui en résulte dans le registre est créée, validée et versée, consultez [Versements et grand livre](/docs/vendor/payouts-ledger).
:::

# 💰 Configuration des taux de commission

La commission est enregistrée pour chaque commande payée d’une réservation (acompte, solde, modification de prix) lorsque la commande est **En cours** ; le paiement à la livraison est enregistré lorsque la commande est **Terminée**. Consultez [Gestion des vendeurs](/docs/vendor/vendor-management#commission-and-the-remainder).

Chaque réservation payée d’un véhicule appartenant à un vendeur génère un crédit de commission pour le vendeur propriétaire de ce véhicule, quelle que soit la personne qui a créé la réservation. Les véhicules appartenant au site lui-même, et non à un vendeur, n’en génèrent aucun. Le **taux** utilisé pour ce calcul est déterminé selon une hiérarchie à 4 niveaux : le niveau le plus spécifique qui possède une valeur l’emporte, et tout niveau laissé vide renvoie simplement au niveau suivant.

---

## 🏗️ 1. La hiérarchie des taux

| Priorité | Niveau | Où il est défini | S’applique à |
|---|---|---|---|
| 1 (la plus haute) | **Taux spécifique au véhicule** | Aucun écran ; uniquement un taux enregistré auparavant sur le véhicule | Un seul véhicule |
| 2 | **Taux spécifique au vendeur** | Gestion des vendeurs → page du vendeur → carte Commission → champ **Taux du vendeur** | Toutes les réservations d’un vendeur (sauf si un taux spécifique au véhicule s’applique) |
| 3 | **Palier de remise sur volume** | Gestion des vendeurs → onglet Commission → « Paliers de remise sur volume » | Vendeurs dont le chiffre d’affaires validé sur les 30 derniers jours dépasse un seuil |
| 4 (la plus basse) | **Taux global** | Gestion des vendeurs → onglet Commission → taux actuel | La valeur par défaut pour toute la plateforme ; toujours définie |

:::tip Fonctionnement d’un champ « vide »
Laisser vide le champ du taux spécifique au véhicule ou au vendeur ne signifie **pas** « 0 % de commission » : cela signifie « aucun taux spécifique ici, vérifier le niveau inférieur ». Une valeur littérale `0` est un taux spécifique réel et délibéré (0 % de commission pour ce véhicule ou ce vendeur).

L’avertissement « Vendor commissions are not being recorded: no platform commission rate is set. » est masqué sur un site qui n’a aucun vendeur.
:::

---

## 🚗 2. Taux spécifique au véhicule

Aucun écran ne permet de définir un taux par véhicule dans cette version. Un taux enregistré auparavant sur un véhicule reste pris en compte et l’emporte sur tous les autres niveaux ; un véhicule sans taux renvoie au taux du vendeur. Pour négocier un taux avec un vendeur, utilisez le taux spécifique au vendeur ci-dessous.

---

## 🧑‍💼 3. Taux spécifique au vendeur

**Emplacement :** Gestion des vendeurs → **Vendeurs actifs** → **Détails** → carte **Commission** → champ **Taux du vendeur**.

Saisissez un pourcentage pour appliquer un taux de commission fixe à toutes les réservations de ce vendeur (tout véhicule sans taux spécifique propre). Laissez vide pour revenir au palier de remise sur volume du vendeur ou au taux global.

Utilisez cette option pour les contrats négociés individuellement avec des vendeurs, sans avoir à modifier chacun des véhicules qu’ils proposent.

---

## 📉 4. Paliers de remise sur volume

**Emplacement :** Gestion des vendeurs → onglet **Commission** → section **Paliers de remise sur volume**.

Les vendeurs sans taux spécifique manuel bénéficient automatiquement d’une remise sur le taux global dès que leur **chiffre d’affaires net validé** sur les 30 derniers jours dépasse un seuil. Il existe toujours exactement **3 paliers** : les seuils et les montants de remise (en points de pourcentage) sont modifiables, mais il n’est pas possible d’ajouter ou de supprimer des paliers.

| Palier par défaut | Seuil de chiffre d’affaires sur 30 jours | Remise |
|---|---|---|
| 1 | 30 000 | −6 points |
| 2 | 15 000 | −4 points |
| 3 | 5 000 | −2 points |

Exemple : avec les valeurs par défaut ci-dessus, un vendeur dont le chiffre d’affaires validé sur les 30 derniers jours s’élève à 18 000 bénéficie de la remise du palier 2 (−4 points) sur le taux global.

---

## 🌐 5. Taux global

**Emplacement :** Gestion des vendeurs → onglet **Commission** → section supérieure.

Le taux par défaut pour toute la plateforme. C’est le seul niveau qui possède toujours une valeur : c’est le socle auquel chaque réservation revient lorsqu’aucun taux spécifique au véhicule, taux spécifique au vendeur ni remise de palier ne s’applique. Le modifier crée une nouvelle version de la politique de taux ; les réservations existantes déjà créditées conservent le taux avec lequel elles ont été calculées à l’origine (consultez [Versements et grand livre](/docs/vendor/payouts-ledger) pour savoir comment les instantanés de taux protègent les transactions passées contre les modifications ultérieures de taux).

---

## 📐 6. Exemple détaillé

Une réservation est enregistrée pour un véhicule dont le vendeur n’a pas de taux spécifique, mais le véhicule lui-même a un taux spécifique de `4%` :

1. **Taux spécifique au véhicule** → `4%` est présent → **ce taux est utilisé**, aucun niveau inférieur n’est vérifié.

Si ce même véhicule n’avait pas de taux spécifique, mais que le vendeur avait un taux spécifique de `10%` :

2. **Taux spécifique au véhicule** → vide → passage au niveau suivant.
3. **Taux spécifique au vendeur** → `10%` est présent → **ce taux est utilisé**.

Si ni le véhicule ni le vendeur n’avaient de taux spécifique, et que le chiffre d’affaires validé du vendeur sur 30 jours est de 20 000 (dépassant le palier de 15 000) :

4. **Taux spécifique au véhicule** → vide → passage au niveau suivant.
5. **Taux spécifique au vendeur** → vide → passage au niveau suivant.
6. **Palier de remise sur volume** → correspond au palier 2 → le taux global moins 4 points est utilisé.

---

## Résumé de la section
- La hiérarchie aboutit toujours à une valeur : un champ vide signifie « vérifier le niveau suivant », jamais « 0 % ».
- Les taux spécifiques au **véhicule** et au **vendeur** sont destinés aux accords ponctuels et négociés.
- Les **paliers** récompensent automatiquement les vendeurs à fort volume, sans intervention manuelle pour chaque vendeur.
- Le **taux global** est la valeur de repli permanente et le seul niveau qui ne peut jamais être vide.

## Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | L’avertissement concernant les commissions de vendeurs non enregistrées est masqué sur un site sans vendeurs. |
| 01.12.2026 | Pro 6.7.0 | La commission est enregistrée pour chaque commande payée lorsque la commande est En cours (paiement à la livraison : Terminée). Le champ du taux du vendeur se trouve sur la carte Commission du vendeur ; aucun écran ne permet de définir un taux par véhicule. |
| 18.11.2026 | Pro 6.5.0 | Le crédit revient au vendeur propriétaire du véhicule réservé ; les véhicules propres au site n’enregistrent aucune commission. |
| 07.07.2026 | Non publiée | Version initiale : documente les écrans d’administration du taux spécifique au véhicule, du taux spécifique au vendeur et des paliers de remise sur volume. |

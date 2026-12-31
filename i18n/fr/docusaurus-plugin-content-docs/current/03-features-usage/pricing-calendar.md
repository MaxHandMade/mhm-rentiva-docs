---
id: pricing-calendar
title: "Calendrier des prix"
sidebar_label: "Calendrier des prix"
sidebar_position: 5.5
slug: /features-usage/pricing-calendar
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Le calendrier des prix détermine le prix d’un véhicule pour chaque jour. Les saisons, les dates ponctuelles et les majorations selon le jour de la semaine se définissent ici, sur une seule page, et une prévisualisation affiche le résultat avant l’enregistrement. Ouvrez-le via **MHM Rentiva > Calendrier des prix**.

Il fait partie de MHM Rentiva depuis la version 6.7.0. Deux de ses options, le nombre minimum de jours par période et les prix par période propres à chaque véhicule, nécessitent [MHM Rentiva Pro](#pro).

L’écran avec quatre saisons et deux périodes spéciales. La prévisualisation indique quelle règle fixe le prix de chaque jour (cliquez sur l’image pour l’agrandir)Mention :

[![Écran du calendrier des prix : prévisualisation sur douze mois, consultation d’un jour, saisons, périodes spéciales et multiplicateurs par jour de la semaine](/img/docs/screens/pricing-calendar-en.webp)](/img/docs/screens/pricing-calendar-en.webp)

---

## Comment le prix d’un jour est calculé

Chaque jour d’une location est tarifé séparément, puis les jours sont additionnés :

1. Le prix journalier du véhicule × le **Multiplicateur du prix de base**.
2. × le multiplicateur de la **période spéciale** dans laquelle se trouve le jour ; à défaut, celui de sa **saison** ; sans l’un ni l’autre, 1,00.
3. × le multiplicateur du **jour de la semaine**.

**Exemple.** Un véhicule coûte 1 000 par jour, l’Été vaut 1,30 et le samedi 1,20. Un samedi de juillet coûte 1 000 × 1,30 × 1,20 = **1 560**. Si ce samedi se trouve aussi dans une période spéciale à 1,50, la période spéciale remplace la saison : 1 000 × 1,50 × 1,20 = 1 800.

Une location qui passe d’une saison à une autre paie chaque jour selon sa propre règle. L’acompte et le solde restant sont calculés à partir de ce total.

---

## Saisons

Les saisons se répètent chaque année et commencent et se terminent le jour de votre choix. Cliquez sur **Ajouter une saison**, indiquez un nom, un début, une fin (le jour de fin est inclus) et un multiplicateur, puis cliquez sur **Appliquer les modifications**.

- Une saison peut chevaucher le Nouvel An, par exemple du 1er décembre au 28 février.
- Les saisons ne peuvent pas se chevaucher.
- Les jours sans saison, les véhicules sont loués à leur prix journalier.

La liste des saisons :

![Tableau des saisons : Printemps, Été, Automne et Hiver avec dates, multiplicateur, effet et nombre minimum de jours](/img/docs/screens/pricing-calendar-seasons-en.webp)

Le formulaire d’une saison. Le champ **Jours minimum** nécessite Pro :

![Formulaire de la saison Été : nom, début, fin, multiplicateur et nombre minimum de jours](/img/docs/screens/pricing-calendar-season-form-en.webp)

## Périodes spéciales

Une période spéciale a des dates ponctuelles : un jour férié, un salon professionnel, le Nouvel An. Pendant ces jours, elle remplace la saison ; le multiplicateur du jour de la semaine s’applique toujours en plus. Les périodes spéciales ne peuvent pas se chevaucher. Une période passée reste dans la liste avec la mention **Passé** et n’affecte plus aucun prix.

## Jours de la semaine et multiplicateur du prix de base

- **Jours de la semaine :** un multiplicateur pour chaque jour de la semaine. 1,00 signifie aucun changement. L’ancien multiplicateur du week-end s’applique désormais au samedi et au dimanche.
- **Multiplicateur du prix de base :** appliqué en premier, à tous les véhicules. 1,00 laisse les prix inchangés, 1,10 les augmente tous de 10 %.

## Activer ou désactiver les prix saisonniers

**Appliquer les prix des saisons et des périodes spéciales** active ou désactive les saisons et les périodes spéciales sans les supprimer. Le multiplicateur de base et les multiplicateurs par jour de la semaine s’appliquent toujours.

---

## Vérifier avant d’enregistrer

- La zone **Prévisualiser** affiche douze mois et la règle qui fixe le prix de chaque jour, y compris les modifications pas encore enregistrées.
- **Consulter un jour** affiche le calcul pour une date et un exemple de prix journalier.
- Rien n’est visible par vos clients tant que vous n’avez pas cliqué sur **Enregistrer les modifications**. Si un formulaire de période est encore ouvert, appliquez-le ou annulez-le d’abord.
- Si quelqu’un d’autre a enregistré le calendrier pendant que vous travailliez, votre enregistrement est refusé, afin que personne n’écrase le travail de l’autre. **Abandonner et recharger** charge sa version.

Ici, on consulte le 17 juillet 2027, un samedi : 1 000 × Été 1,30 × samedi 1,20 = 1 560.

![Prévisualisation de douze mois avec une couleur par saison, et Consulter un jour : le 17 juillet 2027 coûte 1 560](/img/docs/screens/pricing-calendar-preview-en.webp)

---

## Ce que voient les clients

- Les fiches de véhicules sans dates affichent le prix de base. Une recherche avec dates, le formulaire de réservation et le panier affichent le prix réel de ces jours.
- Un véhicule déjà présent dans un panier suit le calendrier actuel. Si son total a changé, la page de paiement affiche le nouveau total et demande au client de le confirmer à nouveau.
- Les pages peuvent afficher un ancien prix jusqu’à cinq minutes après l’enregistrement, en raison du cache de l’extension. Votre propre cache de pages peut le conserver plus longtemps ; videz-le après une modification de prix.
- **Les réservations existantes conservent leur prix.** Une réservation n’est recalculée que si vous modifiez son véhicule, ses dates ou ses services.

Exemple : un véhicule à 1 950 par jour, loué du jeudi 15 au lundi 19 juillet. Quatre jours au prix de l’Été (× 1,30) donnent 10 140 ; le samedi et le dimanche (× 1,20) ajoutent une **Différence selon le jour** de 1 014 :

![Récapitulatif du formulaire de réservation : location de 4 jours, différence selon le jour, total et acompte](/img/docs/screens/pricing-calendar-customer-price-en.webp)

---

## Pro : nombre minimum de jours et prix par période par véhicule {#pro}

Ces deux options nécessitent MHM Rentiva Pro 6.9.0 avec MHM Rentiva 6.7.0.

**Nombre minimum de jours d’une période.** Les formulaires des saisons et des périodes spéciales comportent un champ **Jours minimum**. Il s’applique dès qu’un seul jour facturé de la location tombe dans la période. Lorsqu’une location touche plusieurs périodes, le minimum le plus élevé s’applique. Laissez-le vide pour utiliser le minimum général des réglages. Exemple : avec 3 jours pour l’Été, une location de deux jours en juillet est refusée.

Ce que voit le client avec un minimum de 3 jours en Été et une location de deux jours :

![Formulaire de réservation refusant une location de deux jours en juillet : la durée minimale de location est de 3 jours](/img/docs/screens/pricing-calendar-min-days-en.webp)

**Prix par période d’un véhicule.** Modifiez un véhicule et repérez la boîte **Prix par période**. Pour chaque période, choisissez :

| Choix | Effet |
| --- | --- |
| **Utiliser la règle générale** | Le multiplicateur du calendrier des prix. |
| **Autre multiplicateur** | Un multiplicateur propre à ce véhicule, de 0,1 à 100. |
| **Prix journalier fixe** | Ce prix par jour. Le multiplicateur du jour de la semaine n’est pas appliqué. Le véhicule doit avoir son propre prix journalier. |

Exemple : un véhicule coûte 1 950 par jour et a un prix fixe de 2 800 en Été. Cinq jours en juillet coûtent 14 000.

La boîte avec un prix fixe pour l’Été et un autre multiplicateur pour Noël. **Un jour** affiche le résultat pendant la saisie :

![Boîte Prix par période d’un véhicule : prix journalier fixe en Été et multiplicateur propre à Noël](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Lorsque vous supprimez une période, ses lignes sur les véhicules sont également supprimées. Tant que les prix saisonniers sont désactivés, aucune de ces deux options ne s’applique.

---

## Après la mise à jour depuis la version 6.6

Vos anciens réglages de saisons et de week-end sont automatiquement transférés dans le calendrier, et les prix restent identiques. Deux cas sont à connaître :

- Si votre serveur et votre site utilisent des fuseaux horaires différents, les jours situés tout au début ou à la fin d’un mois pouvaient auparavant être tarifés selon le mauvais mois. Le calendrier utilise la date de réservation elle-même ; ces jours peuvent donc désormais avoir un prix différent, et correct. Une notification vous indique si cela concerne votre site.
- Si un développeur avait enregistré un multiplicateur de base en dehors de la plage 0,1 à 100, il est ramené à la limite la plus proche.

Si vous revenez à la version 6.6, y modifiez les réglages des saisons, puis effectuez de nouveau la mise à jour, le calendrier issu de votre première mise à jour est conservé.

---

## Si les prix ne peuvent pas être calculés {#if-prices-cannot-be-calculated}

| Message | Que faire |
| --- | --- |
| « Le calendrier des prix ne peut pas être lu ; les prix ne peuvent donc pas être calculés et les réservations sont bloquées. » | Ouvrez le calendrier des prix, vérifiez les valeurs, saisissez à nouveau vos saisons et enregistrez. L’enregistrement répare le calendrier. |
| « Le calendrier des prix est introuvable ; les prix standard s’appliquent donc. » | Ouvrez le calendrier des prix et enregistrez-le une fois. |
| « Les prix ne peuvent pas être calculés pour le moment. Veuillez réessayer. » (affiché aux clients) | Généralement un bref problème de base de données. S’il persiste, consultez les deux messages ci-dessus dans votre administration. |

---

## Pour les développeurs

- Filtre `mhmrentiva_pricing_rule_for_date` ( $rule, $vehicle_id, $date, $context ) : modifie la règle d’un jour pour un véhicule.
- Filtre `mhmrentiva_min_rental_days` ( $min, $vehicle_id, $start_ts, $end_ts, $context ) : modifie le nombre minimum de jours.
- REST, administrateurs uniquement : `GET` et `PUT mhm-rentiva/v1/pricing-calendar`, ainsi que `POST mhm-rentiva/v1/pricing-calendar/preview`.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Page créée. |

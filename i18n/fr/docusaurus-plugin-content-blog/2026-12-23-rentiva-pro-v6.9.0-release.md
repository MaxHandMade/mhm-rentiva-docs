---
slug: rentiva-pro-v6.9.0-release
title: "MHM Rentiva Pro 6.9.0 — Prix par période pour un véhicule et nombre minimum de jours par période"
authors: [maxhandmade]
tags: [release, rentiva, pro, pricing]
date: 2026-12-23T12:30
---

 La version 6.9.0 s'appuie sur le calendrier tarifaire de MHM Rentiva 6.7.0 : un véhicule peut avoir son propre prix pendant une saison ou une période spéciale, et une période peut exiger un nombre minimum de jours de location. **Mettez d'abord à jour MHM Rentiva (Lite) vers la version 6.7.0, puis Pro :** avec une version Lite plus ancienne, Pro 6.9.0 se désactive en affichant un avis. Pro n'exécute aucune étape de base de données lors de cette mise à jour. Les sites sous licence voient une ligne « 6.9.0 est disponible » sous MHM Rentiva Pro dans l'écran Extensions ; téléchargez le fichier ZIP depuis votre compte wpalemi.com et téléversez-le.

<!--truncate-->

## Prix par période pour un véhicule

L'écran de modification du véhicule comporte une nouvelle boîte **Prix par période**. Pour chaque saison et chaque période spéciale à venir, le véhicule suit la règle générale, dispose de son propre multiplicateur (de 0,1 à 100) ou d'un prix journalier fixe. **Un jour** affiche le résultat pendant la saisie.

![Boîte Prix par période d'un véhicule : prix journalier fixe en été et multiplicateur propre à Noël](/img/docs/screens/pricing-calendar-vehicle-periods-en.webp)

Exemple : un véhicule coûte 1 950 par jour et a un prix fixe de 2 800 pour l'été. Cinq jours en juillet coûtent 14 000. Le multiplicateur du jour de la semaine ne s'applique pas à un prix fixe, et le véhicule doit avoir son propre prix journalier.

## Nombre minimum de jours d'une période

Les formulaires des saisons et des périodes spéciales comportent un champ **Jours minimum**. Une location comptant au moins un jour facturé dans la période doit atteindre ce nombre de jours ; lorsqu'elle chevauche plusieurs périodes, la valeur la plus élevée s'applique. Avec 3 jours pour l'été, une location de deux jours en juillet est refusée.

Ces deux fonctionnalités ne s'appliquent que lorsque les prix saisonniers sont activés dans le calendrier. Consultez [Pro : nombre minimum de jours et prix par période par véhicule](/docs/features-usage/pricing-calendar#pro).

## Changements de véhicule

Un changement est refusé lorsque le nouveau véhicule ne respecte pas le nombre minimum ou maximum de jours de location que l'ancien respectait. Le message renvoie vers l'écran de modification de la réservation, où le personnel peut enregistrer en dehors des règles. Les transferts ne sont pas concernés.

---

**Où l'obtenir.** MHM Rentiva Pro est disponible depuis votre compte [wpalemi.com](https://wpalemi.com). La mise à jour précédente est décrite dans les [notes de version de Pro 6.8.1](/blog/rentiva-pro-v6.8.1-release).

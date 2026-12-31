---
id: performance-cache
title: "Gestion des performances et du cache"
sidebar_label: "Performances et cache"
sidebar_position: 40
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Explique l’architecture de cache utilisée par MHM Rentiva pour fonctionner efficacement sur les sites de location de véhicules à fort trafic, ainsi que la manière de résoudre les problèmes de performances courants.
:::

# ⚡ Gestion des performances et du cache

Le système assure l’optimisation sur trois couches principales : Object Cache, transients et cache de page.

---

## 🛠️ 1. Couches de cache

### Transients WordPress (niveau base de données)
- **Utilisation :** calculs de prix, requêtes complexes de listes de véhicules et statistiques des vendeurs.
- **TTL (durée de vie) :** généralement 15 minutes (`900 seconds`) pour les données critiques.
- **Important :** si les transients s’accumulent dans la base de données sans être vidés, ils peuvent ralentir l’ensemble du site. Utilisez `mhmrentiva_flush_cache` pour un nettoyage manuel.

### Object Cache (niveau mémoire)
- **Utilisation :** si Redis ou Memcached est actif, le système récupère toutes les données d’objet depuis la mémoire.
- **Avantage :** réduit le nombre de requêtes SQL jusqu’à 80 %.
- **Attention :** si vous constatez des incohérences de données, désactivez temporairement Redis et testez le problème.

---

## 🐢 2. Problèmes de performances courants

### Résultats de recherche de véhicules lents
- **Motif :** recherche sur un trop grand nombre de clés méta `WP_Query`.
- **Solution :** activez la fonctionnalité « Meta Optimizer » de MHM Rentiva. Envisagez de stocker les métadonnées fréquemment utilisées (marque, modèle, année, etc.) dans une table séparée ou une structure d’index optimisée.

### Pages de gestion de l’administration lentes
- **Motif :** un volume important de données de réservation (plus de 10 000) affiché en même temps.
- **Solution :** réduisez le nombre d’éléments par page (par défaut : 20). Désactivez les colonnes inutiles depuis le menu « Options de l’écran ».

---

## 🕒 3. Problèmes de données obsolètes

### J’ai modifié un réglage, mais il ne s’affiche pas sur l’interface publique ?
- **Motifs possibles :**
    1. **Cache de page :** le cache de page d’extensions comme WP Rocket ou LiteSpeed n’est pas à jour.
    2. **Cache de fragments :** certaines zones, comme le tableau des tarifs ou la FAQ, peuvent avoir leur propre cache.
- **Solution :** cliquez sur le bouton de réinitialisation du cache dans MHM Rentiva > Actions rapides > Réinitialiser le cache.

---

### Après la mise à jour de MHM Rentiva (6.4.0)
Videz votre cache de page une fois après la mise à jour (cache de votre hébergeur, LiteSpeed Cache, WP Rocket, etc.). Une page mise en cache sous 6.3.x conserve l’ancien balisage du formulaire de réservation et du calendrier, et les nouveaux scripts ne peuvent pas s’y exécuter. Le cache court propre à MHM Rentiva se rafraîchit de lui-même. Il en va de même après la modification de la couleur d’accentuation de l’interface publique dans **Réglages > Interface publique et affichage > Couleurs**.

---

## 📈 4. Surveillance et mesure

Surveillez les éléments suivants pour suivre les performances de votre site :
- **TTFB (Time to First Byte) :** vitesse du serveur et temps d’exécution PHP.
- **Nombre de requêtes (requêtes SQL) :** utilisez l’extension « Query Monitor » pour voir la part des requêtes MHM Rentiva dans le total.
- **Tâches cron :** vérifiez que les mises à jour financières ou les tâches de nettoyage s’exécutent comme prévu.

## Liste de contrôle
1. Vérifiez l’état de Redis/Memcached.
2. Vérifiez les exclusions du cache de page (la page de paiement doit être exclue).
3. Optimisez les requêtes méta inutiles.
4. Effectuez régulièrement un « Nettoyage de la base de données ».

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 18.11.2026 | 6.4.0 | Remarque sur le cache de page pour les mises à jour et les changements de couleur. |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout des scénarios Object Cache, transients et données obsolètes. |

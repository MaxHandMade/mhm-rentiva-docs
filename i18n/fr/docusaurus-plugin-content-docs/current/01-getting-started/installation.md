---
id: installation
title: "Installation et prise en main"
sidebar_label: "Installation"
sidebar_position: 2
slug: /getting-started/installation
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva est une extension professionnelle conçue pour transformer votre site WordPress en une plateforme de location de véhicules performante. Ce guide vous accompagne dans l’installation de l’extension depuis le début et dans les premières étapes de configuration.

:::tip Vidéo tutoriel
Cliquez sur le cadre vidéo ci-dessous pour regarder une démonstration de l’installation étape par étape.
<div className="video-placeholder" style={{ border: '2px dashed #0f766e', padding: '40px', textAlign: 'center', borderRadius: '8px', background: '#f0fdfa', marginBottom: '20px' }}>
  <p><strong>🎥 Vidéo tutoriel bientôt disponible</strong></p>
  <small>Elle sera disponible ici dès sa publication sur notre chaîne YouTube officielle.</small>
</div>
:::

---

## 1. Configuration requise

Pour un fonctionnement stable, votre serveur et votre installation WordPress doivent répondre aux exigences minimales suivantes :

| Exigence | Version minimale | Remarques |
| :-- | :-- | :-- |
| **WordPress** | 7.0+ | Testé jusqu’à WordPress 7.2. La dernière version stable est recommandée. |
| **PHP** | 8.2+ | Requis pour la sécurité et les performances. |
| **WooCommerce** | Actif, version actuelle | **Obligatoire** pour tous les parcours de paiement côté client. L’extension ne s’active pas sans lui. |
| **MHM Rentiva Pro** (facultatif) | MHM Rentiva 6.7.0+ | Pro 6.9.0 nécessite MHM Rentiva 6.7.0 ou une version ultérieure ; avec une version plus ancienne de MHM Rentiva, Pro se désactive de lui-même et affiche une notification d’administration. |
| **Certificat SSL** | HTTPS | Requis pour le fonctionnement des passerelles de paiement (Stripe, iyzico, etc.). |
| **Structure des permaliens** | Titre de la publication | `%postname%` est recommandé pour le référencement et le routage. |

---

## 2. Installation étape par étape

MHM Rentiva est publiée dans le [répertoire des extensions WordPress.org](https://wordpress.org/plugins/mhm-rentiva/) ; la méthode habituelle est donc celle que WordPress propose lui-même. Les deux autres méthodes servent à installer une **version précise** plutôt que la version actuelle.

### Méthode A : depuis le répertoire WordPress.org (recommandée)
1. Depuis votre tableau de bord WordPress, allez dans **Extensions > Ajouter**.
2. Recherchez **MHM Rentiva**.
3. Cliquez sur **Installer maintenant** puis, une fois le processus terminé, cliquez sur **Activer**.

À partir de là, WordPress maintient l’extension à jour de la même manière que toute autre extension du répertoire : vous n’avez plus besoin de télécharger quoi que ce soit manuellement.

---

![Résultats de recherche Extensions > Ajouter avec MHM Rentiva dans la liste](/img/docs/screens/plugin-search.webp)

*Capture d’écran montrant les résultats de recherche Extensions > Ajouter avec MHM Rentiva dans la liste*

---

### Méthode B : téléversement d’un fichier ZIP
Utilisez cette méthode lorsque vous avez besoin d’une version particulière, par exemple une version issue de la [page des versions GitHub](https://github.com/MaxHandMade/mhm-rentiva/releases), plutôt que celle actuellement disponible dans le répertoire.

1. Allez dans **Extensions > Ajouter** et cliquez sur le bouton **Téléverser une extension**.
2. Choisissez le fichier ZIP et cliquez sur **Installer maintenant**.
3. Une fois le processus terminé, cliquez sur **Activer l’extension**.

---

![Écran Extensions après l’activation de MHM Rentiva](/img/docs/screens/plugin-activated.webp)

*L’écran affichant le bouton « Activer l’extension » après un téléversement réussi*

---

### Méthode C : via FTP/SFTP
1. Décompressez le fichier ZIP de l’extension dans un dossier de votre ordinateur.
2. Connectez-vous à votre serveur avec un client FTP (comme FileZilla).
3. Téléversez le dossier décompressé dans le répertoire `/wp-content/plugins/`.
4. Activez l’extension depuis votre tableau de bord WordPress.

---

## 3. Actions automatiques après l’installation

Lors de l’activation de l’extension, les actions suivantes s’exécutent automatiquement en arrière-plan :

1. **Tables de base de données :** des tables fonctionnelles telles que `payment_log`, `sessions` et `transfer_routes` sont créées.
2. **Enregistrement des CPT :** les types de publication personnalisés `mhmrentiva_vehicle`, `mhmrentiva_booking` et `mhmrentiva_addon` ainsi que leurs taxonomies associées sont enregistrés.
3. **Rôle client :** un rôle utilisateur personnalisé nommé `mhmrentiva_customer` est ajouté.
4. **Règles de réécriture :** les permaliens sont automatiquement actualisés pour les pages de véhicules.

---

## 4. Assistant de configuration initiale

La première fois que vous activez l’extension, le système vous redirige automatiquement vers l’**Assistant de configuration**. Cet assistant :
- Vérifie votre serveur (PHP, WordPress, WooCommerce, HTTPS, WP-Cron, envoi des e-mails).
- Crée automatiquement les pages nécessaires (formulaire de réservation, recherche, résultats de recherche, détails du véhicule, liste des véhicules, formulaire de contact).
- Définit les informations d’expéditeur des e-mails ainsi que les réglages par défaut de base pour l’affichage et les jours de location.

:::info Accès manuel
Si l’assistant ne s’ouvre pas automatiquement, vous pouvez le lancer manuellement via **MHM Rentiva > Assistant de configuration** dans le menu d’administration de WordPress.
:::

**Langues :** MHM Rentiva est livrée entièrement traduite en turc, allemand, espagnol, français, italien, portugais du Brésil, néerlandais, polonais et russe (interface, notifications et e-mails). Elle suit la **Langue du site** définie dans **Réglages > Général** de WordPress ; toute autre langue peut être traduite.

---

## Détails techniques (pour les développeurs)

Lors de l’activation, l’extension utilise `register_activation_hook` pour déclencher la fonction `mhmrentiva_single_site_activation()`. Cette fonction maintient le schéma de la base de données à jour au moyen de la classe `DatabaseMigrator`.

Lorsque `WP_DEBUG` est activé pendant le développement, les erreurs d’installation apparaissent dans les journaux PHP ou dans les encadrés de notification d’erreur en haut de l’écran.

---

## Mise à jour

WordPress met à jour MHM Rentiva comme n’importe quelle extension du répertoire. Si vous utilisez également **MHM Rentiva Pro**, mettez d’abord à jour MHM Rentiva (Lite), puis Pro.

:::info Mise à jour vers la version 6.10.0
Si vous utilisez MHM Rentiva Pro, mettez d’abord **Pro à jour vers la version 6.10.0**, puis MHM Rentiva. Depuis la version 6.7.x ou plus récente, MHM Rentiva lui-même n’exécute aucune étape de base de données ; Pro en exécute deux et conserve vos données. Videz ensuite le cache de vos pages. Sur un site existant, **Réservation sur une seule page** reste désactivée et vos délais de paiement restent inchangés.
:::

:::info Modifié dans la version 6.4.0
MHM Rentiva nécessite désormais WordPress 7.0 ou une version ultérieure (auparavant 6.7). Après la mise à jour, **videz votre cache de pages** (celui de votre hébergeur, LiteSpeed Cache, WP Rocket, etc.) : une page mise en cache par la version 6.3.x conserve l’ancien balisage du formulaire de réservation et du calendrier, et les nouveaux scripts ne s’y exécuteront pas. Le cache de courte durée propre à MHM Rentiva s’actualise de lui-même.
:::

:::info Mise à jour vers la version 6.7.1
MHM Rentiva nécessite désormais PHP 8.2 ou une version ultérieure (auparavant 8.1). Sur un serveur en PHP 8.1, WordPress affiche la mise à jour mais ne l’installe pas, et le site conserve sa version actuelle ; demandez à votre hébergeur de passer à une version plus récente de PHP (8.3 est un bon choix). Depuis la version 6.7.0, aucune étape de base de données ne s’exécute, et Pro 6.9.0 fonctionne tel quel avec cette version. Depuis la version 6.6.x ou antérieure, la remarque concernant la version 6.7.0 ci-dessous s’applique également.
:::

:::info Mise à jour vers la version 6.7.0
Cette mise à jour exécute une étape de base de données : elle transfère vos réglages de saisons et de week-ends vers le nouveau [calendrier tarifaire](../03-features-usage/pricing-calendar.md). Si vous utilisez MHM Rentiva Pro, mettez d’abord à jour MHM Rentiva vers la version 6.7.0 ou ultérieure, puis Pro vers la version 6.9.0 : Pro 6.9.0 nécessite MHM Rentiva 6.7.0 ou une version ultérieure et, avec une version plus ancienne de MHM Rentiva, il désactive ses fonctionnalités et affiche une notification d’administration.
:::

:::info Mise à jour vers la version 6.6.1
Aucune étape de base de données ne s’exécute lors de cette mise à jour. Si vous utilisez MHM Rentiva Pro, mettez également Pro à jour vers la version 6.8.1 : Pro 6.8.1 nécessite MHM Rentiva 6.6.0 ou une version ultérieure, et les deux sont conçus pour être mis à jour ensemble.
:::

:::info Mise à jour vers la version 6.6.0
Aucune étape de base de données ne s’exécute lors de cette mise à jour. Si vous utilisez MHM Rentiva Pro, mettez d’abord à jour MHM Rentiva vers la version 6.6.0, puis Pro vers la version 6.8.0 : Pro 6.8.0 nécessite MHM Rentiva 6.6.0 ou une version ultérieure et, avec une version plus ancienne de MHM Rentiva, il désactive ses fonctionnalités et affiche une notification d’administration. Chaque nouveau réglage est vide ou désactivé au départ ; votre site se comporte donc comme auparavant tant que vous ne l’activez pas.
:::

:::info Mise à jour vers la version 6.5.2
Aucune étape de base de données ne s’exécute lors de cette mise à jour. Si vous utilisez MHM Rentiva Pro, mettez d’abord à jour MHM Rentiva vers la version 6.5.2, puis Pro vers la version 6.7.2 : Pro 6.7.2 nécessite MHM Rentiva 6.5.2 ou une version ultérieure et, avec une version plus ancienne de MHM Rentiva, il désactive ses fonctionnalités et affiche une notification d’administration. Mettez les deux à jour le même jour : les e-mails propres à Pro n’affichent les valeurs des variables sous forme de texte simple qu’à partir de Pro 6.7.2.
:::

:::info Mise à jour vers la version 6.5.1
Aucune étape de base de données ne s’exécute lors de cette mise à jour. Si vous utilisez MHM Rentiva Pro, mettez d’abord à jour MHM Rentiva vers la version 6.5.1, puis Pro vers la version 6.7.1 : Pro 6.7.1 nécessite MHM Rentiva 6.5.1 ou une version ultérieure et, avec une version plus ancienne de MHM Rentiva, il désactive ses fonctionnalités et affiche une notification d’administration.
:::

:::info Mise à jour vers la version 6.5.0
Aucune étape de base de données ne s’exécute lors de cette mise à jour. **Videz ensuite votre cache de pages** afin que les pages mises en cache par la version 6.4.x récupèrent le nouveau balisage de la carte de réservation et de Mon compte. Si vous utilisez MHM Rentiva Pro, mettez Pro à jour vers la version 6.7.0 après Lite 6.5.0 : Pro 6.7.0 nécessite MHM Rentiva 6.5.0 ou une version ultérieure et, avec une version plus ancienne de Lite, il désactive ses fonctionnalités et affiche la notification « MHM Rentiva Pro requires MHM Rentiva 6.5.0 or newer. Version X is active, so Pro features are switched off until MHM Rentiva is updated. » Pro 6.6.0 continue de fonctionner avec Lite 6.5.0 jusqu’à ce que vous le mettiez à jour.
:::

---

### Résumé de la section
- **WordPress 7.0+**, **PHP 8.2+** et **WooCommerce** sont obligatoires.
- L’**Assistant de configuration** doit être complété après l’installation.
- Les tables de base de données sont créées automatiquement lors de l’activation.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Note de mise à jour pour la version 6.10.0 ; néerlandais, polonais et russe ajoutés aux langues fournies. |
| 24.12.2026 | 6.7.1 | Version minimale de PHP relevée à 8.2 ; remarques de mise à jour pour les versions 6.7.1 et 6.7.0 ; MHM Rentiva Pro 6.9.0 nécessite MHM Rentiva 6.7.0 ou une version ultérieure. |
| 15.12.2026 | 6.6.1 | Remarque de mise à jour pour la version 6.6.1 ; MHM Rentiva Pro 6.8.1 nécessite MHM Rentiva 6.6.0 ou une version ultérieure et est conçu pour être mis à jour en même temps. |
| 14.12.2026 | 6.6.0 | Testé jusqu’à WordPress 7.2 ; remarque de mise à jour pour la version 6.6.0 ; MHM Rentiva Pro 6.8.0 nécessite MHM Rentiva 6.6.0 ou une version ultérieure. |
| 03.12.2026 | 6.5.2 | Remarque de mise à jour pour la version 6.5.2 ; Pro 6.7.2 nécessite MHM Rentiva 6.5.2 ou une version ultérieure. |
| 02.12.2026 | 6.5.1 | Remarque de mise à jour pour la version 6.5.1 ; Pro 6.7.1 nécessite MHM Rentiva 6.5.1 ou une version ultérieure. |
| 18.11.2026 | 6.4.0 | Version minimale de WordPress relevée à 7.0 ; ajout de l’exigence Pro et des remarques de mise à jour (cache de pages) ; description de l’assistant mise à jour. |
| 01.12.2026 | 6.5.0 | Remarques de mise à jour pour la version 6.5.0 et l’exigence de Pro 6.7.0 ; langues incluses. |
| 23.08.2026 | 6.0.7 | L’installation commence désormais dans le répertoire WordPress.org ; identifiants post-activation mis à jour suite aux renommages de la version 6.0.0. |
| 23.04.2026 | 4.27.2 | Documentation synchronisée avec la version actuelle de l’extension. |
| 18.03.2026 | 4.21.2 | Révision de la mise en page et contenu enrichi. |
| 26.02.2026 | 4.21.0 | Création de la version initiale. |

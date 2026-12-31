---
id: payment-settings
title: "Architecture de la classe PaymentSettings (interface et intégration)"
sidebar_label: "Réglages de paiement (technique)"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page explique l’architecture des réglages de paiement de MHM Rentiva et la manière dont la classe `PaymentSettings` sert de passerelle vers **WooCommerce** pour la gestion des passerelles de paiement, au lieu de les gérer directement.
:::

# 💳 Classe PaymentSettings

Pour la sécurité et la flexibilité des paiements, MHM Rentiva applique le principe « Ne pas réinventer la roue » et délègue l’intégralité du traitement des paiements à la couche **WooCommerce**. `PaymentSettings` est un centre de contrôle qui surveille le bon fonctionnement de cette intégration.

---

## 🏗️ Stratégie architecturale : la délégation

Le cœur de MHM Rentiva ne traite pas directement les données de carte de crédit ni les données bancaires. À la place :
1.  **Front-end :** lorsque le formulaire de réservation est rempli, une commande WooCommerce est créée.
2.  **PaymentSettings :** cette classe vérifie si WooCommerce est actif et dirige l’administrateur vers l’emplacement adéquat dans les réglages de WC.
3.  **Conformité légale :** les données de paiement sont stockées selon les standards de WC ; MHM Rentiva ne fait référence qu’à l’ID de transaction.

---

## 🛡️ Surveillance de l’état de l’intégration

La méthode `render_payment_section_description()` vérifie en temps réel si le système est en mesure d’accepter des paiements :

```php
// Is WooCommerce loaded?
if ( class_exists( 'WooCommerce' ) ) {
    // Quick link to WC Settings and Status Active badge
} else {
    // Critical warning prompting the admin to install WC
}
```

---

## 🔗 Enregistrement et Settings API

`PaymentSettings` est enregistrée en tant que section sur la page de réglages centrale de MHM Rentiva (`SettingsCore::PAGE`).

-   **ID de section :** `mhmrentiva_general_payment_section`
-   **Hook :** `admin_init` (via le `SettingsManager` central).

---

## 📋 Classes associées

Les réglages de paiement ne se limitent pas à cette seule classe ; les réglages opérationnels sont répartis entre les classes suivantes :

| Classe | Responsabilité |
| :--- | :--- |
| `WooCommerceBridge` | Correspondances entre produits et commandes. |
| `EmailSettings` | Configuration des e-mails de confirmation après paiement. |
| `MaintenanceSettings` | Limitation du débit et règles de sécurité sur les pages de paiement. |

## Résumé de la section
- MHM Rentiva ne gère pas les passerelles de paiement ; il utilise **WooCommerce** comme moteur.
- `PaymentSettings` affiche les réglages et l’état de connexion de cette passerelle.
- Les réglages propres à chaque passerelle (iyzico, Stripe, etc.) sont toujours configurés via WC.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page entièrement réécrite pour refléter la stratégie de délégation à WooCommerce. |

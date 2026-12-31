---
id: settings
title: "Réglages généraux"
sidebar_label: "Réglages généraux"
sidebar_position: 1
slug: /core-configuration/settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La page Réglages généraux est le point de départ où vous configurez les principes de fonctionnement essentiels de l'extension, la devise et l'identité de votre entreprise. Accédez-y depuis l'onglet **MHM Rentiva > Réglages > Réglages généraux**.

---

## ⚙️ Configuration générale

Cette section définit les préférences d'affichage et de devise essentielles du système.

- **Devise :** MHM Rentiva fonctionne en intégration complète avec WooCommerce. Si WooCommerce est actif sur votre site, la devise est reprise de WooCommerce et le réglage ci-dessous se contente de la suivre. Sans WooCommerce, l'extension utilise son propre réglage de devise, dont la valeur par défaut est **USD**.
- **Position de la devise :** les réglages de placement, comme le symbole à gauche ou à droite, sont également gérés de manière centralisée via WooCommerce.
- **Mode sombre :** définit le jeu de couleurs du panneau d'administration.
    - **Auto (système) :** bascule automatiquement selon le mode de votre système d'exploitation (nuit/jour).
    - **Clair / Sombre :** vous pouvez choisir une apparence fixe.

---

### 🖼️ IMAGE : ÉCRAN DE CONFIGURATION GÉNÉRALE
*(Onglet Réglages > Réglages généraux, zone des préférences de devise et d'apparence)*

---

## 🏢 Informations sur la marque et de contact

Les informations que vous saisissez ici sont automatiquement utilisées comme variables de substitution dans les e-mails destinés aux clients, les factures PDF et les formulaires de contact.

- **Nom de la marque :** le nom complet de votre entreprise ou de votre marque.
- **E-mail du support :** l'adresse e-mail utilisée pour le service client.
- **Téléphone de contact :** le numéro de contact officiel de votre entreprise (format +90 555... recommandé).
- **Horaires du support :** les heures d'ouverture pendant lesquelles vous assurez l'assistance client (par ex. 09:00 – 18:00).

---

## 💡 Notes techniques

:::info
Si vous souhaitez modifier la devise et que WooCommerce est installé, effectuez la modification dans **WooCommerce > Réglages > Général**. MHM Rentiva détectera la modification instantanément.
:::

---

### Résumé de la section
- La **devise** principale du système fonctionne en synchronisation avec WooCommerce.
- L'apparence du panneau d'administration (mode sombre) se configure via **Configuration générale**.
- Les **informations sur la marque** constituent l'identité de l'entreprise dans les documents et les modèles d'e-mails.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Documentation des Réglages généraux mise à jour d'après une capture d'écran du panneau. |

---
id: transfer-settings
title: "Réglages des transferts"
sidebar_label: "Réglages des transferts"
sidebar_position: 4
slug: /core-configuration/transfer-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

L’onglet Réglages des transferts vous permet de configurer le paiement, les taux d’acompte, les types de lieux personnalisés et les règles de prise en charge à l’aéroport pour les services de transfert VIP. Vous y accédez depuis l’onglet **MHM Rentiva > Réglages > Réglages des transferts**.

---

## 🛠️ Outils d’accès rapide

Deux boutons de raccourci apparaissent dans le coin supérieur droit de la page :

- **Gérer les localisations :** ouvre l’onglet **Localisations** de l’écran Localisations, où vous définissez les aéroports, les hôtels ou les zones personnalisées.
- **Gérer les itinéraires :** ouvre l’onglet **Itinéraires** du même écran, où vous définissez les tarifs de transfert et les lignes entre les lieux.

---

## 💳 Configuration des transferts

Règles qui déterminent la manière dont les clients paient les réservations de transfert :

- **Type de paiement :**
    - **Paiement intégral obligatoire :** le montant total est encaissé au moment de la réservation.
    - **Acompte (pourcentage) :** seul un pourcentage défini est encaissé en ligne ; le reste est payé ultérieurement. Un véhicule disposant de son propre taux d’acompte utilise ce taux à la place de ce réglage.
    - **Paiement dans le véhicule** (depuis Pro 6.10.0) : rien n’est payé sur le site. Le visiteur envoie une demande, vous l’approuvez et le passager paie dans le véhicule. Cela s’applique à vos propres véhicules ; les transferts avec le véhicule d’un vendeur sont payés comme avant. Nécessite MHM Rentiva 6.10.0.
- **Taux d’acompte (%) :** si le type de paiement est un acompte, il s’agit du pourcentage encaissé en ligne lorsque le véhicule n’a pas de taux d’acompte propre (de 1 à 100, 20 par défaut).
- **Types de lieux personnalisés :** saisissez les noms de catégories personnalisées au-delà des types standard (Aéroport, Hôtel, Port / Croisière, Gare ferroviaire / routière, Centre-ville, Hôpital / Clinique), par exemple Stade ou Centre d’exposition. Saisissez-en un par ligne. Ils sont ajoutés à la liste **Type** lorsque vous créez un lieu dans **MHM Rentiva > Localisations**.
- **Demander l’adresse** (depuis Pro 6.10.0) : affiche un champ d’adresse facultatif pour chaque extrémité du transfert qui n’est pas un aéroport, comme l’hôtel ou le domicile où le passager est pris en charge ou déposé. Activé par défaut. L’adresse est affichée sur l’écran de la réservation et dans la liste des transferts.
- **Suggestions d’adresses (clé API Geoapify)** (depuis Pro 6.10.0) : propose des adresses pendant que le passager saisit. Saisissez votre propre clé de Geoapify, un service cartographique qui propose une offre gratuite. Le texte saisi est transmis à Geoapify par votre site : le navigateur du visiteur ne reçoit jamais la clé, et Geoapify ne reçoit jamais l’adresse IP du visiteur. Laissez vide pour ne pas avoir de suggestions.

---

## ✈️ Prise en charge à l’aéroport

Ces réglages s’appliquent aux transferts qui commencent à un lieu de type **Aéroport**. Consultez [Transfert VIP](../03-features-usage/vip-transfer.md#airport-pickup) pour savoir comment ils fonctionnent.

- **Attente gratuite (minutes) :** durée pendant laquelle le chauffeur attend gratuitement après l’heure d’atterrissage. 0 signifie aucune attente gratuite (60 par défaut, 240 au maximum).
- **Frais d’attente après la durée gratuite :** montant par tranche de 15 minutes dans la devise du site, affiché à titre informatif uniquement et payé au chauffeur ; le site ne l’encaisse pas. Laissez ce champ vide pour masquer la ligne des frais. La virgule est acceptée comme séparateur décimal (« 12,5 »).
- **Demander le numéro de vol :** affiche au client un champ facultatif pour le numéro de vol (activé par défaut).

Les modifications s’appliquent uniquement aux nouvelles réservations.

---

### 🖼️ IMAGE : PANNEAU DES RÉGLAGES DES TRANSFERTS
*(Onglet Réglages > Réglages des transferts : champs de paiement, de type de lieu personnalisé et de prise en charge à l’aéroport)*

---

## 💡 Liens connexes
Pour une utilisation complète du système de transfert, consultez la documentation suivante :
- [Gestion des lieux](../03-features-usage/locations.md)
- [Itinéraires de transfert et tarification](../03-features-usage/transfer-routes.md)
- [Transfert VIP](../03-features-usage/vip-transfer.md)

---

### Résumé de la section
- Utilisez **Type de paiement** pour définir votre stratégie d’encaissement (intégral/partiel).
- Utilisez **Types de lieux personnalisés** pour étendre la liste des types de lieux.
- Utilisez la section **Prise en charge à l’aéroport** pour définir la période d’attente gratuite et la question sur le numéro de vol.
- Utilisez les boutons d’**accès rapide** pour accéder directement aux onglets Localisations et Itinéraires.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 02.01.2027 | Pro 6.10.0 | Ajout de Paiement dans le véhicule, Demander l’adresse et Suggestions d’adresses. |
| 01.12.2026 | Pro 6.7.0 | Ajout de la section Prise en charge à l’aéroport ; les boutons d’accès rapide ouvrent les onglets de l’écran Localisations ; les types de paiement correspondent à l’extension. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Mise à jour de la documentation des Réglages des transferts d’après la capture d’écran du panneau et l’analyse du code. |

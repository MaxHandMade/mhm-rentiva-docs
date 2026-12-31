---
id: financial-operations-runbook
title: "Runbook des opérations financières (N1/N2)"
sidebar_label: "Runbook des opérations"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Ce guide définit les routines quotidiennes et les étapes d’intervention critiques pour l’équipe des opérations financières et les administrateurs système de MHM Rentiva.
:::

# 📖 Runbook des opérations financières

Les opérations financières se composent d’étapes successives destinées à préserver la trésorerie et l’intégrité des données du système.

---

## 🕒 Rapprochement quotidien

Les vérifications suivantes doivent être effectuées au début de chaque jour ouvré :
1. **Versements en attente :** examinez l’ancienneté des demandes en attente via le `Payout List Table`. Signalez pour examen toute demande datant de plus de 48 heures.
2. **Solde du grand livre :** vérifiez que le solde total débit/crédit des tables du grand livre (Ledger) est cohérent avec le `Net Balance` indiqué par le système.
3. **Webhooks en échec :** parcourez la table `WebhookLog` afin d’identifier les notifications de paiement en échec.

---

## ⚖️ Opérations de gouvernance

Procédures d’intervention via `GovernanceService` pour les situations critiques :

### ❄️ Gel d’un vendeur
Lorsqu’une activité suspecte est détectée :
- Saisissez l’ID du vendeur dans le panneau `Governance`.
- Activez l’indicateur **Freeze**.
- Cette action suspend tous les versements en attente du vendeur et l’empêche de créer de nouvelles demandes.

### 🔓 Cycle d’approbation des versements (Maker-Checker)
- **Maker :** le responsable des opérations examine la demande et l’inscrit dans la liste.
- **Checker :** le responsable financier effectue l’action `Bulk Approve` après avoir confirmé que le responsable des opérations n’a pas approuvé un versement sur son propre compte.

---

## 📝 Vérification du journal d’audit

En cas de litige financier :
1. Repérez l’ID de transaction dans la table `mhmrentiva_ledger`.
2. Vérifiez qu’il correspond à l’enregistrement d’audit créé par `GovernanceService::log_decision()`.
3. Confirmez l’intégrité forensique en contrôlant la cohérence de l’horodatage et de l’adresse IP.

---

## 🔄 Gestion des contre-passations

Pour les paiements erronés ou en double :
- Utilisez la méthode `Ledger::record_reversal()` pour ajouter une nouvelle écriture « Reversal » (contre-passation).
- Ne supprimez ou ne modifiez **jamais** un enregistrement existant du grand livre.

## Résumé de la section
- L’autorisation « Supprimer » n’existe à aucun niveau dans les étapes opérationnelles.
- Chaque intervention doit laisser un enregistrement d’audit.
- Le rapprochement quotidien est obligatoire pour la santé financière du système.

## Journal des modifications
| Date | Version | Note |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec les étapes opérationnelles de rapprochement et de gouvernance. |

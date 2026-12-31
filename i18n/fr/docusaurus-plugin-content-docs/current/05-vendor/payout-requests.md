---
id: payout-requests
title: "Demandes de versement"
sidebar_label: "Demandes de versement"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mis à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page décrit une fonctionnalité de l'extension **MHM Rentiva Pro**. Elle ne fait pas partie de l'édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu'une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Lorsque la place de marché des vendeurs est active, le paiement aux vendeurs des sommes qu'ils ont gagnées se gère depuis l'écran **MHM Rentiva > Demandes de versement**.

:::info MHM Rentiva ne transfère aucun argent
Vous envoyez le paiement depuis votre propre banque, vers l'IBAN indiqué dans la demande. Approuver une demande dans MHM Rentiva ne fait qu'enregistrer que vous avez payé : le vendeur reçoit le reçu par e-mail et le montant est déduit de son solde.
:::

---

## 📅 Déroulement d'une demande de versement

1. **Demande :** le vendeur demande un versement depuis l’espace vendeur (**Revenus et versements > Demander un versement**). Le montant doit atteindre le montant minimal de versement et le vendeur doit avoir un IBAN enregistré. Un vendeur ne peut avoir qu'une seule demande ouverte à la fois. Un administrateur peut également en ouvrir une : lorsqu'un vendeur est annulé et banni, la totalité du solde restant fait l'objet d'une seule demande, sans minimum (elle est marquée **Demande de clôture**).
2. **Examen :** vous voyez les demandes en attente sur l'écran.
3. **Paiement :** vous envoyez le montant depuis votre banque.
4. **Approbation :** vous approuvez la demande et saisissez le numéro de virement fourni par la banque. Le reçu est émis et la demande passe au statut **Payé**.

### L'écran
- **Cartes :** **Demandes en attente**, **Total en attente**, **Payé ce mois-ci** et **Attente la plus longue**.
- **Onglets :** **En attente**, **Payé**, **Rejeté**, **Échoué** et **Tous**, avec une recherche par vendeur et **Télécharger en CSV**.
- **Tableau :** demande, vendeur, montant, solde disponible, IBAN, date, statut et les boutons **Approuver** et **Refuser**. Une demande sans IBAN affiche *Aucun IBAN* et renvoie vers la page du vendeur, où vous pouvez obtenir les coordonnées bancaires.
- **Approuver :** la fenêtre affiche le vendeur, le montant et l'IBAN (la consultation de l'IBAN est journalisée). Vous cochez *J'ai envoyé le montant à cet IBAN depuis ma propre banque* et pouvez ajouter la **Référence bancaire**, qui est imprimée sur le reçu. **Approuver et envoyer le reçu** termine l'opération. Sélectionnez plusieurs lignes et utilisez **Approuver la sélection** pour les approuver ensemble.
- **Refuser :** un **Motif du refus** est obligatoire. Le montant reste dans le solde du vendeur ; le vendeur reçoit le motif par e-mail et le voit dans son panneau.
- **Versements gelés :** tant que **Réglages > Place de marché des vendeurs > Versements aux vendeurs > Geler tous les versements aux vendeurs** est activé, aucune demande ne peut être approuvée et l'écran l'indique. Le **Montant minimal de versement** se trouve dans la même section.

## 🏧 Paramètres de calcul des revenus

Le système prend en compte les éléments suivants :
- **Montant total de la location :** le montant net de la location du véhicule.
- **Commission de la plateforme :** la part conservée par l'administrateur.
- **Revenus supplémentaires :** revenus additionnels provenant de services tels que l'assurance, le siège enfant, etc.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>📸 Image à venir : liste des demandes de versement</strong><br/>
  <em>L'écran de gestion des versements de MHM Rentiva apparaîtra ici.</em>
</div>

---

## 📄 Relevés de versement (v4.61.0)

Lorsque vous approuvez un versement, le système génère automatiquement un **relevé de paiement** (_hakediş makbuzu_) pour la période couverte par ce versement. Le relevé est **numéroté séquentiellement** (p. ex. `MKB-2026-0001`) et figé en tant qu'**enregistrement immuable** au moment de l'approbation — il n'est jamais réécrit par la suite, de sorte qu'il reflète toujours les montants tels qu'ils étaient au moment où le vendeur a été payé.

Le relevé liste chaque mouvement du registre sur la période — revenus et éventuelles pénalités — avec les totaux de la période et le montant payé. Le vendeur reçoit automatiquement un **e-mail** contenant un lien pour le consulter et l'imprimer depuis son panneau.

### Où le trouver

- **Administrateur :** le numéro du relevé et un lien **Voir** apparaissent sur l'écran **Demandes de versement**, à côté du versement approuvé.
- **Vendeur :** le relevé apparaît dans les demandes de versement du vendeur (**Reçu**), et l'e-mail renvoie directement vers celui-ci (ouvert depuis la session du vendeur dans son panneau).

### Détail des commissions

Chaque ligne de revenu du relevé affiche la répartition complète, afin que le vendeur voie exactement comment son montant net a été calculé :

| Colonne | Signification |
| :--- | :--- |
| **Brut** | Le montant total de la réservation avant commission. |
| **Commission** | Le taux de la plateforme et le montant déduit (p. ex. `%20 · 400.00`). |
| **Net** | Ce que le vendeur a réellement gagné (Brut − Commission). |

Une ligne **« Total des commissions déduites »** pour la période additionne les commissions de tous les revenus du relevé. Les lignes de pénalité et de remboursement affichent « — » pour Brut/Commission (elles ne comportent aucune commission). Les relevés émis **avant la v4.61.0** n'ont pas été enregistrés avec ce niveau de détail et n'affichent que le montant net.

**Remboursements de la période.** Les remboursements clients figurent sur une ligne distincte, **Remboursements de la période**, et ne sont pas comptés comme des pénalités. Un relevé antérieur affiche chaque remboursement une seule fois. Les totaux sont inchangés.

### Personnalisation du relevé

Le relevé porte l'identité de votre entreprise. Dans **Réglages → Place de marché des vendeurs → Relevé de versement**, vous pouvez définir :

- Nom de l'entreprise, adresse, centre des impôts et numéro fiscal, téléphone et e-mail
- Un **logo** d'entreprise
- Une **note de pied de page** personnalisée (p. ex. une mention légale)

La personnalisation est appliquée **au moment de l'affichage du relevé** ; toute modification de ces réglages se reflète donc immédiatement sur chaque relevé — y compris ceux déjà émis.

---

## 🛠️ Infrastructure technique

Tous les journaux de revenus sont enregistrés de manière atomique dans la table `mhmrentiva_ledger`. Un remboursement est inscrit comme un débit au compte du vendeur dont il annule le crédit. Les relevés sont stockés sous forme d'instantané immuable dans l'enregistrement du versement approuvé et générés à la demande.

---

### Résumé de la section
- Le **versement** est le système qui gère les revenus des vendeurs.
- Le **suivi du solde** est mis à jour automatiquement après chaque réservation.
- Les **demandes** sont finalisées après approbation de l'administrateur.

### Historique des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | Les remboursements clients figurent sur une ligne distincte « Remboursements de la période » du relevé de versement. |
| 01.12.2026 | Pro 6.7.0 | Documentation de l'écran Demandes de versement : vous envoyez le paiement, approuvez avec la référence bancaire ou refusez avec un motif, approbation groupée, CSV, demandes de clôture, une seule demande ouverte par vendeur. |
| 29.06.2026 | 4.61.0 | Documentation des relevés de versement (numérotés, imprimables), du détail des commissions et de la personnalisation des relevés. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 18.03.2026 | 4.21.2 | Création du document. |

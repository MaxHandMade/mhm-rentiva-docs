---
id: financial-troubleshooting
title: "Dépannage financier et matrice des erreurs"
sidebar_label: "Dépannage financier"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page est un guide pour diagnostiquer les erreurs techniques des modules financiers et les résoudre rapidement.
:::

# 🔍 Dépannage financier

Les erreurs financières proviennent généralement d’interruptions réseau, de permissions manquantes ou d’incohérences de données.

---

## 🛠️ Matrice des codes d’erreur et des résolutions

| Code d’erreur | Signification | Première action |
|---|---|---|
| `401 Unauthorized` | Erreur HMAC / de signature | Vérifiez la correspondance de la clé secrète de l’API et l’heure du serveur (NTP). |
| `403 Forbidden` | Blocage de gouvernance | Vérifiez via `GovernanceService` si le vendeur est dans un état `Freeze`. |
| `409 Invalid State` | Conflit de statut | Vérifiez que le rappel du webhook n’arrive que pour des versements au statut `Processing` ou `Approved`. |
| `429 Too Many Requests` | Limite de requêtes dépassée | Effacez les enregistrements `WebhookRateLimiter` ou assouplissez les limites. |
| `Atomic Failure` | Annulation (rollback) de la base de données | La connexion a peut-être été interrompue pendant la transaction. Vérifiez qu’il n’y a pas d’entrées en double dans `Ledger`. |

---

## 🚩 Scénarios courants et diagnostic

### 1. Le solde attendu est incorrect (incohérence de solde)
Si le tableau de bord du vendeur ne correspond pas aux tables du grand livre (Ledger)  :
- **Diagnostic :** recherchez dans la table `mhmrentiva_ledger` avec un filtre `source_type`.
- **Résolution :** déclenchez `Ledger::calculate_net_balance()` de manière asynchrone pour forcer un recalcul dans la base de données.

### 2. Le versement reste « Approuvé » (aucun rappel)
Si un paiement approuvé ne passe pas au statut « Confirmée » :
- **Diagnostic :** examinez les enregistrements `WebhookLog` pour trouver l’erreur de notification provenant de la banque.
- **Résolution :** relancez manuellement le webhook (via cURL avec simulation de signature).

### 3. Double écriture
Si deux enregistrements du grand livre ont été créés avec le même identifiant de transaction :
- **Diagnostic :** exécutez le script `ForensicHardeningTest` pour cet utilisateur.
- **Résolution :** neutralisez le second enregistrement avec `record_reversal()`. **Ne supprimez jamais manuellement.**

---

## 📄 Procédure d’analyse des journaux

Surveillez les canaux de journalisation suivants pour localiser l’origine d’un problème :
- **WP Debug Log :** pour les erreurs PHP et les avertissements `Util`.
- **Journaux Stitch / API :** pour valider le contenu de la charge utile (payload) du webhook.
- **Journaux d’audit :** pour les refus de permission enregistrés par `GovernanceService`.

## Résumé de la section
- La plupart des erreurs proviennent de problèmes **HMAC** ou **NTP** (synchronisation de l’heure).
- Pour les incohérences du grand livre, la référence est toujours constituée des lignes de la base de données (WPDB).
- Les journaux constituent des preuves d’investigation du problème et ne doivent pas être supprimés.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout de la matrice des erreurs et des problèmes de solde asynchrone. |

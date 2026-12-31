---
id: financial-test-strategy
title: "Stratégie de test et assurance financières"
sidebar_label: "Stratégie de test financière"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::important Avertissement critique
Les tests de la couche financière doivent réussir avec une couverture de 100 %. Tout échec entraîne le verrouillage de l’ensemble du système de paiement.
:::

# 🛡️ Stratégie de test financière

La couche financière de MHM Rentiva utilise une stratégie de test multicouche pour suivre les flux d’argent et empêcher les transactions erronées. Les principes fondamentaux de cette stratégie sont l’**immuabilité** et l’**atomicité**.

---

## 🏗️ Couches de test

### 1. Tests du registre comptable
`LedgerTest.php` vérifie que les écritures du registre ne peuvent jamais être supprimées ni modifiées.
- **Règle :** seules les opérations `INSERT` sont autorisées.
- **Vérification :** contrôles de solde négatif et cohérence du solde total (somme de contrôle).

### 2. Atomicité et régression (`AtomicPayoutServiceTest`)
Garantit que le système reste cohérent lorsqu’une transaction de paiement est interrompue (situation de concurrence).
- **Scénario de test :** la transaction est entièrement annulée lorsque la connexion à la base de données est perdue.
- **Idempotence :** une même demande de paiement ne peut pas être traitée deux fois.

### 3. Isolation des locataires (`TenantIsolationTest`)
Vérifie que les données de transfert et de paiement ne se mélangent jamais entre différents vendeurs (locataires).
- **Contrôle :** l’accès de `vendor_a` aux données du registre de `vendor_b` est bloqué.

---

## 🔒 Tests de renforcement de la sécurité (renforcement forensique)

`ForensicHardeningTest.php` audite la sécurité des données selon des normes forensiques :
- **Détection de falsification :** détection de toute modification non autorisée des enregistrements historiques.
- **Cohérence de l’audit :** vérification que les décisions de gouvernance correspondent aux journaux forensiques.

---

## 🧪 Tests de gouvernance et de gel

Les classes `GovernanceFreezeTest.php` et `GovernanceAuthorizationTest.php` vérifient :
- **Gel :** le blocage immédiat des demandes de paiement d’un vendeur à haut risque.
- **Autorisation :** que le principe Maker-Checker (impossibilité de s’auto-approuver) n’a pas été enfreint.

---

## 🔄 Diagramme du flux de test

```mermaid
graph TD
    A[Start Transaction] --> B{Atomic Lock?}
    B -- Yes --> C[Ledger Entry]
    B -- No --> D[Error & Rollback]
    C --> E{Governance Filter}
    E -- Approved --> F[Payout Executed]
    E -- Denied --> G[Ledger Reversal]
```

## Résumé de la section
- Tous les tests financiers se trouvent dans le répertoire `tests/Core/Financial`.
- Le **renforcement forensique** préserve la valeur probante du système.
- Les tests de régression s’exécutent automatiquement avant chaque version.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Page mise à jour suite aux tests de renforcement forensique et d’isolation des locataires. |

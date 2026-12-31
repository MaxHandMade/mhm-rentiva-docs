---
id: security-and-privacy-operations
title: "Opérations de sécurité et de confidentialité"
sidebar_label: "Sécurité et confidentialité"
sidebar_position: 4
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, ainsi qu’une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
Ce guide traite de la protection des données dans l’infrastructure MHM Rentiva, de la conformité RGPD/KVKK et des processus de réponse aux incidents.
:::

# 🔒 Opérations de sécurité et de confidentialité

MHM Rentiva fonctionne selon le principe de « sécurité dès la conception » (Security by Design) et maintient un contrôle strict sur les données, depuis leur collecte jusqu’à leur destruction.

---

## 🛡️ Couches et outils de sécurité

### 🔑 Contrôle d’accès (`AuthHelper`)
Tous les accès d’administration et à l’API passent par `AuthHelper::verify_request()`.
- **Vérification des capacités :** les actions opérationnelles peuvent être restreintes à l’aide de la capacité personnalisée `rentiva_financial_manager` au lieu de `manage_options`.
- **Rotation des clés API :** les clés API doivent être renouvelées tous les 90 jours, par précaution contre une éventuelle compromission.

### 🛡️ Sécurité des entrées (`SecurityHelper`)
Chaque valeur entrant dans la base de données passe par les méthodes `SecurityHelper::validate_*` :
- **Protection XSS :** le contenu HTML est filtré selon une liste blanche via `wp_kses`.
- **Protection contre les injections SQL :** le SQL brut est interdit ; toutes les requêtes sont paramétrées à l’aide de `$wpdb->prepare()`.

---

## ⚖️ Confidentialité des données (confidentialité et RGPD)

### 🧹 Anonymisation des données
Lorsqu’un compte utilisateur est supprimé ou que la durée légale de conservation expire :
- `PrivacyManager::anonymize_user_data()` est déclenché et masque les noms, adresses e-mail et adresses IP sous la forme `deleted_u_{id}`.
- **Règle :** les enregistrements financiers `Ledger` sont anonymisés mais pas supprimés, afin de préserver l’intégrité comptable.

- **Durée de conservation que vous définissez (Pro 6.8.0) :** le nettoyage automatique des comptes clients inactifs ne supprime ni n’anonymise un client dont une réservation est conservée pendant la durée de conservation que vous avez définie (réservations dans la corbeille comprises), ou dont les réservations ne peuvent pas être lues. Cela vaut aussi bien pour la suppression que pour l’anonymisation. Le nettoyage écrit une entrée de journal par jour et par client, au niveau « info » ; elle n’apparaît donc pas avec le niveau de journalisation par défaut « error ».

### 📅 Politique de conservation des données
- **Journaux web :** purgés automatiquement au bout de 30 jours.
- **Journaux d’audit :** conservés en lecture seule pendant 2 ans, conformément à la loi.

---

## 🚨 Protocole de réponse aux incidents

Lorsqu’une violation de données ou une anomalie est détectée :
1. **Isolement :** les adresses IP concernées sont bloquées globalement via `RateLimiter`.
2. **Instantané :** l’état actuel de la base de données est sauvegardé pour une analyse forensique.
3. **Analyse :** les enregistrements `AdvancedLogger` sont examinés afin de déterminer l’étendue de la violation.
4. **Notification :** les utilisateurs concernés et les autorités sont informés dans le délai légal (72 heures pour le RGPD).

---

## 🔄 Diagramme du flux de sécurité

```mermaid
graph TD
    A[Request] --> B{AuthHelper?}
    B -- Denied --> C[403 Forbidden]
    B -- Approved --> D{SecurityHelper?}
    D -- Clean --> E[Process]
    D -- Malicious --> F[WAF Block & Log]
```

## Résumé de la section
- Les opérations de sécurité suivent le principe du « moindre privilège ».
- Les données `Ledger` constituent la partie la plus sensible du système ; toute intervention directe est interdite.
- La confidentialité et la sécurité sont garanties par une surveillance continue.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Page mise à jour avec SecurityHelper et les protocoles d’anonymisation. |

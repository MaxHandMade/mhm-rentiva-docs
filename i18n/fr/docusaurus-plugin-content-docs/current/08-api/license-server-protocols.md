---
id: license-server-protocols
title: "Serveur de licences et protocoles de sécurité"
sidebar_label: "Protocoles de licence"
sidebar_position: 105
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-security_hardened-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
MHM Rentiva gère les processus de validation et d’activation des licences avec le serveur de licences externe (`https://api.maxhandmade.com/v1`) au moyen d’un protocole asynchrone hautement sécurisé.
:::

# 🛡️ Serveur de licences et protocoles de sécurité

Le système impose la signature **HMAC-SHA256** et le chiffrement des données afin d’empêcher toute manipulation des clés de licence et les attaques de type « Man-in-the-Middle ».

---

## 🏗️ 1. Architecture de communication

L’extension gère toutes les opérations de licence via le service `LicenseManager`.

| Critère | Détail technique |
| :--- | :--- |
| **Méthode de signature** | HMAC-SHA256 (Hash-based Message Authentication Code) |
| **Chiffrement** | Le flux de données est chiffré via `TLS 1.2/1.3` (HTTPS). |
| **Vérification** | Contrôle de signature bidirectionnel à l’aide d’un secret HMAC partagé. |
| **Clé API** | `MHMRENTIVA_LICENSE_API_KEY` est utilisée pour l’identification du serveur. |

---

## ✍️ 2. Génération de la signature

Une signature est générée dynamiquement pour chaque requête et envoyée via l’en-tête `X-MHM-SIGNATURE`.

### A. Structure canonique du message
Avant la signature, les données suivantes sont concaténées pour former le message brut :
1. **Méthode HTTP :** (par ex. `POST`)
2. **Chemin canonique :** (par ex. `/v1/licenses/validate`)
3. **Horodatage :** (par ex. `1709825400`)
4. **Corps brut :** le jeu de données envoyé au format JSON.

### B. Exemple de code PHP de signature
```php
$message   = "POST" . "/v1/licenses/validate" . "1709825400" . $raw_body;
$signature = hash_hmac('sha256', $message, $hmac_secret);
```

---

## 📡 3. En-têtes de sécurité HTTP

En-têtes personnalisés utilisés pour garantir la sécurité des requêtes :

- **`X-MHM-API-KEY` :** clé API de licence servant à l’identification.
- **`X-MHM-TIMESTAMP` :** horodatage de la requête (tolérance de +/- 300 secondes).
- **`X-MHM-SIGNATURE` :** signature numérique générée avec `HMAC-SHA256`.
- **`X-MHM-SITE-HASH` :** identité unique du site, chiffrée de manière irréversible.
- **`X-Environment` :** mode (`production`, `staging`, `development`).

---

## ⏳ 4. Gestion des erreurs et période de grâce

Lorsque la connexion au serveur est perdue, l’extension n’est pas désactivée immédiatement :

1. **Période de grâce de 7 jours :** si le site était auparavant actif et que moins de 7 jours se sont écoulés depuis la dernière vérification réussie, l’extension conserve le statut « Actif » même en cas d’erreur de connexion.
2. **Contrôle en mode hors ligne :** les fonctions critiques (par ex. l’acceptation des paiements) ne sont pas restreintes pendant cette période, mais si aucune vérification valide ne peut être effectuée avant la fin du 7e jour, les fonctionnalités Pro sont désactivées.
3. **Vérification SSL :** la vérification du certificat SSL est obligatoire dans les environnements de production.

## Résumé de la section
- Le protocole de licence protège la propriété intellectuelle de l’extension et l’intégrité des données des utilisateurs.
- HMAC-SHA256 garantit que les requêtes n’ont pas été altérées (intégrité).
- Le mécanisme de période de grâce garantit que les pannes du serveur n’affectent pas l’expérience utilisateur.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Architecture de signature HMAC, période de grâce et règles du mode hors ligne détaillées. |

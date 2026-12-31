---
id: security-privacy
title: "Architecture de sécurité et de confidentialité des vendeurs"
sidebar_label: "Sécurité et confidentialité"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Mise à jour](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Fonctionnalité Pro
Cette page documente une fonctionnalité de l’extension **MHM Rentiva Pro**. Elle ne fait pas partie de l’édition gratuite
Lite disponible sur WordPress.org et nécessite que Pro soit installé en complément de Lite, avec une licence valide.
Consultez [Éditions — Lite ou Pro](/docs/) pour la répartition complète, ou procurez-vous Pro sur [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Objectif
MHM Rentiva utilise une architecture de sécurité multicouche (défense en profondeur) pour protéger les données financières et les informations personnelles des vendeurs. Cette page présente les méthodes de chiffrement, l’isolation des données et les mécanismes de journal d’audit.
:::

# 🛡️ Couches de sécurité et de confidentialité

Les données des vendeurs sont protégées par quatre couches principales, du niveau de la base de données jusqu’à l’interface de l’application.

---

## 🔒 1. Chiffrement des données financières (IBAN et documents)

Les IBAN et les pièces d’identité des vendeurs ne sont jamais stockés en clair.

- **Algorithme de chiffrement :** chiffrement authentifié moderne (XChaCha20-Poly1305). Chaque valeur est liée à son propriétaire et à son champ : elle ne peut donc pas être copiée dans un autre enregistrement et rester déchiffrable. Les IBAN enregistrés par MHM Rentiva avant la version 6.3.0 ont été convertis lors de la mise à jour ; un IBAN qui n’a pas pu être converti est signalé dans une notification, et le vendeur le saisit de nouveau dans **Mon profil** (vous l’approuvez).
- **Clé :** par défaut, elle est dérivée des clés WordPress (salts). Vous pouvez ajouter votre propre clé : définissez `MHM_RENTIVA_SENSITIVE_KEY` dans `wp-config.php` (une valeur de 32 octets encodée en base64). Tant qu’aucune clé n’est définie, la page Gestion des vendeurs affiche une notification contenant une ligne prête à l’emploi. Ajoutez-la une seule fois, au-dessus de « That's all, stop editing! » (« C’est tout, ne touchez pas à ce qui suit ! » dans la version française), et ne modifiez pas les clés WordPress lors de la même modification. **Compris, ne plus afficher** masque la notification pour vous lorsque vos salts se trouvent dans `wp-config.php` ; la recommandation reste disponible dans **Outils > Santé du site**.
- **Conservez la ligne.** Les données enregistrées avec la clé ne peuvent pas être lues sans elle. Si la clé est absente ou différente, une notification d’erreur s’affiche et les IBAN et documents ne peuvent pas être lus ; remettre la valeur précédente résout le problème, tandis que définir une nouvelle clé ne permet de rien récupérer. Déplacez la ligne en même temps que les clés WordPress lorsque vous migrez le site.
- **La consultation est enregistrée.** L’IBAN est masqué partout ; **Afficher** sur la page du vendeur ou dans la fenêtre d’approbation le révèle, et chaque affichage, chaque ouverture de document, chaque décision concernant un IBAN ou un versement et chaque modification de commission est inscrit dans un journal d’audit avec l’administrateur concerné et l’heure.
- Les **Documents** sont conservés dans un stockage privé, et non dans la médiathèque publique.

:::warning Clés
Si vous vous appuyez uniquement sur les clés WordPress, les modifier dans `wp-config.php` rend illisibles les IBAN et documents existants. Sauvegardez les clés, ou définissez `MHM_RENTIVA_SENSITIVE_KEY`.
:::

---

## 🚦 2. Approbation des modifications de champs hautement critiques

Un vendeur ne peut pas modifier son IBAN de lui-même ; un **processus d’approbation par l’administrateur** s’applique.

### Processus de modification de l’IBAN
1. **Demande :** dans l’espace vendeur (**Mon profil > Compte de versement**), le vendeur saisit le nouvel IBAN et demande un code.
2. **Code :** un code à 6 chiffres est envoyé par e-mail à l’adresse du compte (valable 15 minutes, à usage unique). Le vendeur le saisit pour envoyer la demande. Si l’adresse e-mail du compte a été modifiée au cours des 72 dernières heures, aucune demande n’est acceptée.
3. **Attente :** le nouvel IBAN est stocké chiffré sous forme de demande en attente ; les versements continuent d’être effectués sur l’IBAN enregistré. Vous et le vendeur êtes avertis par e-mail.
4. **Décision :** dans **Gestion des vendeurs > Demandes d’IBAN**, vous l’approuvez ou la refusez. Le vendeur reçoit le résultat par e-mail.

**Réinitialiser l’IBAN** sur la page du vendeur supprime l’IBAN (le vendeur est averti par e-mail), et le vendeur en saisit un nouveau de la même manière. Pour un compte résilié, c’est vous qui saisissez les coordonnées bancaires.

## 📁 3. Isolation des données et des médias

Les vendeurs ne peuvent pas accéder aux données ni aux fichiers médias des autres utilisateurs.

- **Isolation des médias :** le filtre `ajax_query_attachments_args` limite l’affichage des vendeurs aux seules images qu’ils ont eux-mêmes téléversées.
- **Isolation du tableau de bord :** la classe `VendorOwnershipEnforcer` ajoute automatiquement un filtre `post_author` à toutes les requêtes de base de données, empêchant tout accès non autorisé.

---

## 📝 4. Journal d’audit

Tous les événements de sécurité critiques sont journalisés via `AdvancedLogger`.

| Événement | Contenu | Niveau |
|---|---|---|
| Modification d’IBAN | « Le vendeur n° X a demandé une modification d’IBAN. » | `INFO` |
| Tentative de connexion | Tentatives de connexion échouées au tableau de bord vendeur. | `WARNING` |
| Approbation de versement | « L’administrateur n° Y a approuvé un versement pour le vendeur n° X. » | `CRITICAL` |

Les journaux peuvent être consultés depuis la section **Journaux système** du panneau d’administration et sont automatiquement purgés selon le réglage `mhmrentiva_log_retention_days`.

---

## 🧾 5a. Informations du vendeur sur les documents de réservation

Depuis MHM Rentiva Pro 6.8.0. Un document de réservation remis à un locataire (contrat de location, procès-verbaux de prise en charge et de restitution) pour le véhicule d’un vendeur comporte une ligne **Propriétaire du véhicule**. Seuls les éléments suivants du profil du vendeur y figurent, uniquement en texte brut, une ligne chacun, 120 caractères au maximum :

- le nom du titulaire du compte (ou le nom affiché s’il n’y en a pas) et la ville ;
- le centre des impôts et un numéro fiscal à **10 chiffres**. Un numéro à 11 chiffres est un numéro d’identification personnel et n’est jamais imprimé.

L’IBAN, l’adresse e-mail, le numéro de téléphone et les documents téléversés ne sont jamais imprimés. Ces informations sont déclarées par le vendeur lui-même et ne sont pas vérifiées. Elles sont copiées dans le document au moment de son scellement : l’exemplaire du locataire, l’impression et l’export des données personnelles les reproduisent donc telles qu’elles étaient à ce moment-là, et le document est conservé pendant la durée de conservation que vous avez définie, comme tout autre document. La ligne est ajoutée même lorsque la licence a expiré. Consultez [Documents de location](../03-features-usage/rental-documents.md).

---

## ⚙️ 5. Récapitulatif technique de la sécurité

| Mécanisme | Type de protection | Détail |
|---|---|---|
| **Nonce (CSRF)** | Sécurité des formulaires | Jeton unique pour chaque opération AJAX et chaque formulaire. |
| **Capacité** | Autorisation | Tout accès en dehors du rôle `rentiva_vendor` est bloqué. |
| **Masquage** | Confidentialité | Seuls les 4 derniers chiffres des IBAN sont affichés dans l’interface. |

## Résumé de la section
- Les IBAN et les pièces d’identité sont stockés chiffrés, éventuellement avec votre propre clé dans `wp-config.php`.
- Les modifications critiques sont soumises à l’approbation de l’administrateur.
- L’isolation multicouche maintient les données des vendeurs séparées les unes des autres.

## Historique des modifications
| Date | Version | Remarque |
|---|---|---|
| 14.12.2026 | Pro 6.8.0 | Documentation des informations du vendeur imprimées sur les documents de réservation du véhicule d’un vendeur. |
| 01.12.2026 | Pro 6.7.0 | Documentation du chiffrement, de la clé facultative `MHM_RENTIVA_SENSITIVE_KEY`, de la modification d’IBAN côté vendeur avec code envoyé par e-mail et du journal d’audit. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Ajout des détails sur le chiffrement des données, le processus d’approbation des IBAN et l’isolation des médias. |

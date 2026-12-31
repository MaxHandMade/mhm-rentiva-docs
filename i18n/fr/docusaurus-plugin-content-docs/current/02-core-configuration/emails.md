---
id: emails
title: "E-mails et notifications"
sidebar_label: "Configuration des e-mails"
sidebar_position: 5
slug: /core-configuration/emails
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva comprend un système de notifications par e-mail qui tient l’administrateur comme le client informés à chaque étape du processus de réservation. Les informations d’expéditeur et l’apparence des e-mails se règlent dans **MHM Rentiva > Réglages > E-mail**ᅟ; le contenu de chaque e-mail se modifie dans **MHM Rentiva > Réglages > Modèles de notification**.

---

## 📧 Configuration générale des e-mails

Configurez les éléments de base pour que tous les e-mails aient un aspect professionnel (consultez [Configuration des e-mails](./email-configuration.md) pour le détail de chaque champ) :
- **Nom de l’expéditeur et e-mail de l’expéditeur :** le nom et l’adresse que vos clients verront dans leur boîte de réception.
- **Image d’entête (URL du logo) :** le logo de l’entreprise qui apparaît en haut des e-mails.
- **Couleur de base :** une couleur assortie à votre marque pour les boutons et les titres.

:::important Recommandation SMTP
La fonction `mail()` par défaut de WordPress fait souvent atterrir les e-mails dans le dossier « Indésirable ». Pour une distribution fiable, nous vous recommandons vivement de connecter un serveur SMTP — comme SendGrid, Mailgun ou le vôtre — à l’aide d’une extension telle que **WP Mail SMTP**.
:::

---

## 📝 Variables de modèle (balises dynamiques)

Utilisez les balises dynamiques suivantes pour personnaliser les modèles. Le système remplace ces balises par les données réelles lors de l’envoi de l’e-mail. Dans le corps de l’e-mail, les valeurs sont affichées en texte brut (un lien ou du balisage saisi dans un nom reste du texte brut) ; les balises se terminant par `url` sont nettoyées en tant qu’adresses de lien :

| Balise | Description |
| :--- | :--- |
| `{salutation_name}` | Le nom du client pour la formule de salutation (« `Dear {salutation_name},` »). Lorsque la réservation ne comporte aucun nom, la balise affiche « cher client », afin qu’un client ne lise jamais « Bonjour , ». |
| `{contact_name}` / `{customer_name}` | Le nom complet du client. |
| `{contact_email}` | L’adresse e-mail du client. |
| `{booking_id}` | Le numéro de réservation affiché au client (le numéro de commande s’il en existe un). |
| `{vehicle_title}` | Le titre du véhicule loué. |
| `{pickup_date}` | La date de prise en charge. |
| `{dropoff_date}` / `{return_date}` | La date de restitution. |
| `{pickup_time}` | L’heure de prise en charge. |
| `{return_time}` / `{dropoff_time}` | L’heure de restitution. |
| `{pickup_datetime}` | La date et l’heure de prise en charge ensemble, par exemple « 01/07/2099, 10:00 ». Affiche uniquement la date si aucune heure n’est enregistrée. |
| `{return_datetime}` / `{dropoff_datetime}` | La date et l’heure de restitution ensemble ; uniquement la date si aucune heure n’est enregistrée. |
| `{total_price}` | Coût total de la location (avec le symbole monétaire). |
| `{status}` | Le statut de la réservation. |
| `{site_name}` | Le nom de votre site web. |
| `{site_url}` | L’adresse de votre site web. |
| `{my_account_url}` | La page Mon compte du client. |

Les e-mails de remboursement acceptent également `{amount}`, `{currency}` et `{reason}`.

:::info Dates et heures
Les dates et heures des e-mails suivent le format de date, le format d’heure, le fuseau horaire et la langue de votre site (**Réglages > Général** dans WordPress), et les e-mails de réservation par défaut affichent la date accompagnée de l’heure. L’e-mail de rappel indique à la fois la prise en charge et la restitution, et l’e-mail d’annulation affiche également les dates.
:::

---

## 🧪 Test et aperçu

Vérifiez toujours les modifications de vos modèles avant de les mettre en production :
1. **Aperçu :** utilisez l’onglet **Aperçu de l’e-mail** de la page Modèles de notification pour voir le rendu dans votre navigateur.
2. **Envoyer un e-mail de test :** envoyez un véritable message de test à une adresse e-mail donnée pour vérifier la compatibilité mobile.

---

![Réglages > onglet Modèles de notification, éditeur de modèle](/img/docs/screens/settings-email-templates.webp)

*MHM Rentiva > Réglages > onglet Modèles de notification — écran de l’éditeur de modèle*

---

## Note technique : journaux des e-mails

Lorsque l’option **Activer les journaux de communication** est activée, l’extension enregistre les e-mails envoyés sous le type de contenu personnalisé (CPT) `EmailLog`. Si un client affirme « Je n’ai pas reçu d’e-mail », vous pouvez vérifier depuis l’administration de WordPress si l’e-mail a bien été expédié en consultant ces journaux.

```php
// Use the Mailer class for programmatic email sending:
Mailer::send($to, $subject, $template_id, $data);
```

---

### Résumé de la section
- **L’utilisation du SMTP** est essentielle pour une bonne distribution.
- Les modèles peuvent être personnalisés à l’aide de **balises dynamiques**.
- Tous les envois peuvent être suivis dans le journal des e-mails.

### Historique des modifications
| Date | Version | Note |
| :--- | :--- | :--- |
| 03.12.2026 | 6.5.2 | Valeurs des balises affichées en texte brut dans le corps de l’e-mail. |
| 18.11.2026 | 6.4.0 | La liste des balises correspond désormais à l’extension (ajout de `{salutation_name}` et des balises d’heure et de date-heure ; suppression de `{vehicle_name}` et `{site_title}` : elles ne sont pas prises en charge) ; la date et l’heure suivent le format du site ; noms des réglages corrigés. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 18.03.2026 | 4.21.2 | Contenu mis à jour pour le modèle hybride ; ajout de notes sur le SMTP. |
| 26.02.2026 | 4.21.0 | Création de la version initiale. |

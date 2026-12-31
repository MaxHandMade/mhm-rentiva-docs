---
id: email-delivery
title: "Problèmes d’envoi et de délivrabilité des e-mails"
sidebar_label: "Délivrabilité des e-mails"
sidebar_position: 20
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
MHM Rentiva s’appuie largement sur le système d’e-mails pour les confirmations de réservation et les notifications aux vendeurs. Cette page explique comment diagnostiquer et résoudre les échecs d’envoi d’e-mails.
:::

# 📧 Problèmes d’envoi et de délivrabilité des e-mails

Les e-mails système (`Mailer::send`) utilisent la fonction WordPress par défaut `wp_mail()`. Les problèmes de délivrabilité sont généralement liés à la configuration du serveur ou au fournisseur de services d’e-mail.

---

## ❌ 1. Aucun e-mail n’est envoyé (erreurs système)

### Vérification des journaux
- **Diagnostic :** Consultez les erreurs d’e-mail dans l’onglet MHM Rentiva > Journaux système (AdvancedLogger). Le type de publication `EmailLog` enregistre chaque tentative d’envoi.
- **Solution :** Mettez à jour vos réglages SMTP en fonction du message d’erreur renvoyé par la classe `Mailer`.

### Configuration SMTP
- **Motif :** La fonction PHP `mail()` est bloquée sur de nombreux serveurs modernes.
- **Solution :** Configurez un fournisseur SMTP (SendGrid, Mailgun, etc.) à l’aide d’une extension comme « WP Mail SMTP » ou directement depuis les réglages de MHM Rentiva.

---

## 📂 2. Les e-mails arrivent dans les spams

### Enregistrements SPF, DKIM et DMARC
- **Motif :** L’autorisation d’envoi d’e-mails de votre domaine n’est peut-être pas correctement définie.
- **Solution :** Vérifiez les enregistrements suivants dans vos réglages DNS :
    - **SPF :** Doit inclure l’adresse IP du serveur qui envoie les e-mails.
    - **DKIM :** Permet la signature numérique des e-mails.
    - **DMARC :** Définit une politique contre les e-mails usurpés.

### Incohérence de l’adresse de l’expéditeur
- **Motif :** Le champ « E-mail de l’expéditeur » des réglages ne correspond peut-être pas à l’adresse e-mail du compte SMTP.
- **Solution :** Faites correspondre l’adresse de l’expéditeur (`From:`) à l’adresse SMTP autorisée.

---

## 🕒 3. Retards de livraison et problèmes de file d’attente

### État de WordPress Cron (WP-Cron)
- **Motif :** Le système traite les envois groupés ou les notifications différées via WP-Cron. Si votre site ne reçoit aucun trafic, Cron peut ne pas s’exécuter.
- **Solution :** Mettez en place une véritable tâche Cron côté serveur pour déclencher `wp-cron.php` toutes les minutes.

### Limites du fournisseur de services
- **Motif :** Les offres d’hébergement mutualisé peuvent imposer des limites horaires d’envoi d’e-mails.
- **Solution :** Vérifiez vos limites ou passez à un service professionnel d’envoi d’e-mails.

---

## 🛠️ 4. Mode test et débogage

### Mode test des e-mails
- **Vérification :** Si le réglage `mhmrentiva_email_test_mode` est activé, les e-mails sont uniquement consignés dans `AdvancedLogger` au lieu d’être envoyés aux destinataires réels.
- **Solution :** Assurez-vous que le mode test est désactivé avant la mise en production.

### Erreurs de modèle
- **Motif :** Si un modèle HTML personnalisé (`EmailTemplates`) est utilisé, un code PHP défectueux peut bloquer l’envoi.
- **Solution :** Testez l’envoi avec le modèle par défaut.

## Liste de vérification
1. Vérifiez le type de publication `EmailLog`.
2. Testez la connexion SMTP.
3. Vérifiez les enregistrements DNS du domaine (SPF/DKIM).
4. Confirmez que le mode test est désactivé.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 23.04.2026 | 4.27.2 | Traduction anglaise ajoutée. |
| 19.03.2026 | 4.21.2 | Ajout des détails sur SMTP, DNS (SPF/DKIM) et le mode test. |

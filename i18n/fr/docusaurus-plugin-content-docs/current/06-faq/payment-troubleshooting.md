---
id: payment-troubleshooting
title: "Dépannage des paiements et des finances"
sidebar_label: "Dépannage des paiements"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Un guide technique pour diagnostiquer et résoudre les incohérences entre les processus de paiement (WooCommerce, iyzico, Stripe, etc.) et le registre financier (Ledger).
:::

# 💳 Dépannage des paiements et des finances

Les erreurs de paiement proviennent généralement des connexions API, de la correspondance des états ou de verrous de la base de données.

---

## 🛑 1. Codes d’erreur courants et solutions

### HTTP 400 / 401 (Bad Request / Unauthorized)
- **Motif :** les clés API (clé publique/privée) ont été saisies de manière incorrecte, ou les modes Test/Live ne correspondent pas.
- **Solution :** vérifiez les clés et le « Mode de fonctionnement » dans l’onglet MHM Rentiva > Réglages de paiement.

### HTTP 403 (Accès refusé)
- **Motif :** les adresses IP du prestataire de paiement peuvent être bloquées par le pare-feu du serveur (WAF/Cloudflare).
- **Solution :** ajoutez à la liste blanche les plages d’adresses IP du prestataire de paiement (par exemple iyzico, Stripe).

### HTTP 500 (Erreur serveur)
- **Motif :** une erreur PHP ou un conflit de base de données pendant le processus de rappel (callback).
- **Solution :** examinez le fichier `wp-content/debug.log` et déboguez les erreurs dans la méthode `WooCommerceBridge::handle_webhook()`.

---

## 🔄 2. Problèmes de correspondance des états

### Paiement à l’état « Terminée » mais réservation toujours « En attente » ?
- **Vérification :** assurez-vous que l’état de la commande WooCommerce est `processing` ou `completed`.
- **Détail technique :** MHM Rentiva écoute les hooks d’état de WooCommerce (`woocommerce_order_status_changed`). Si le déclenchement automatique ne se produit pas, il peut y avoir un conflit d’extensions.
- **Solution :** effectuez une mise à jour manuelle de la commande et vérifiez si l’état MHM Rentiva se synchronise.

---

## 📖 3. Incohérences du registre (Ledger)

### Tentatives de double dépense
- **Situation :** une demande de versement semble approuvée, mais le solde n’a pas été diminué.
- **Motif :** `AtomicPayoutService` est peut-être resté bloqué sur un verrou de transaction.
- **Solution :** vérifiez par SQL s’il existe un enregistrement dans la table `mhmrentiva_ledger` avec le `UUID` concerné.

### Crédit de commission non créé ?
- **Motif :** le moteur de commission (`CommissionEngine`) ne traite que les réservations à l’état `completed` (trajet terminé).
- **Solution :** vérifiez que la réservation est réellement terminée et que son état est `completed`.

---

## 🛠️ 4. Test de connexion API (idempotence)

Une clé `idempotency` est utilisée dans tous les appels API :
- **Diagnostic :** l’envoi multiple d’une même demande de paiement est empêché.
- **Solution :** si vous recevez une erreur de rappel (callback), recherchez la valeur `transaction_id` fournie par le prestataire de paiement dans `AdvancedLogger` et vérifiez s’il existe une entrée en double.

## 🙋 5. Panier, page de paiement et invités : questions fréquentes

### Pourquoi mon panier ou ma page de paiement a-t-il un aspect « classique » alors que j’utilise le bloc Panier/Validation de commande ?
Tant qu’une location se trouve dans le panier, MHM Rentiva affiche le panier classique de WooCommerce, ainsi que la page de paiement classique, afin que les étapes de réservation, l’acompte et le solde restant apparaissent. Un panier ne contenant que des produits de la boutique conserve le bloc Panier. Pour conserver le bloc Panier, désactivez **Page panier classique** dans MHM Rentiva > Réglages > onglet Paiement ; consultez [Réglages de paiement](../02-core-configuration/payments.md).

### Pourquoi le « Paiement à la livraison » n’est-il pas proposé pour une location ?
Il n’est jamais proposé pour une réservation : un acompte payé à la porte n’est pas un acompte, et le solde restant est de toute façon payé à la prise en charge. Les commandes ne contenant que des produits de la boutique le conservent. Si le paiement à la livraison est votre seul moyen de paiement activé, activez la carte ou le virement bancaire dans WooCommerce > Réglages > Paiements. S’il est tout de même choisi (par exemple dans le bloc Validation de commande lorsque le réglage du panier classique est désactivé), il est affiché mais refusé lorsqu’il est sélectionné, avec le message « Le paiement à la livraison n’est pas disponible pour une réservation. Veuillez choisir un autre moyen de paiement. »

### Pourquoi y a-t-il deux lignes pour le même véhicule dans le panier, ou pourquoi une ligne a-t-elle changé ?
Choisir à nouveau le même véhicule pour des dates qui se chevauchent (par exemple après avoir utilisé le bouton Retour du navigateur) remplace la ligne précédente, et le client est informé par le message « Votre panier contenait déjà ... Il contient désormais votre dernier choix ». Le montant n’est pas doublé. Un véhicule différent, ou des dates qui se suivent sans se chevaucher, restent des lignes distinctes. Si un panier contient encore deux fois le même véhicule pour des dates qui se chevauchent, la page de paiement indique « Votre panier contient ... plus d’une fois pour des dates qui se chevauchent. Supprimez la ligne en trop pour continuer. » et le client supprime la ligne en trop.

### Un client indique que le véhicule est devenu indisponible au moment du paiement.
Un autre client a réservé ces dates en premier. Le client voit un message unique indiquant que le véhicule n’est plus disponible pour ces dates, et sur la page panier la ligne est supprimée avec ce motif. Il peut choisir d’autres dates ou un autre véhicule.

### Un bouton indique « Compris, ne plus afficher ». À quoi sert-il ?
Il masque, pour vous uniquement, l’avis concernant les pages panier ou de paiement basées sur des blocs ; les autres administrateurs continuent de le voir. L’avis n’apparaît que sur les écrans MHM Rentiva et sur la page Extensions.

### Le client est un invité. Comment peut-il voir sa réservation ?
Sur la page de paiement, un invité voit la case **Créer un compte ?** de WooCommerce tant qu’une location se trouve dans le panier. S’il crée un compte, la réservation apparaît dans **Mon compte**. Sans compte, il n’a pas de page Mon compte ; la page de remerciement et les e-mails contiennent les détails de la réservation.

## 🙋 6. Paiement du solde restant en ligne : questions fréquentes {#remaining-payment-faq}

Ces questions s’appliquent lorsque **Solde restant** est réglé sur **En ligne, avant la fin de la période d’annulation gratuite**. Consultez [Solde restant](../02-core-configuration/payments.md#remaining-payment).

### Pourquoi une réservation a-t-elle été annulée sans remboursement ?
Le client n’a pas payé le solde restant avant l’échéance (prise en charge moins le **Délai d’annulation (heures)**). Les sommes versées sont conservées, et le client a reçu l’e-mail d’annulation. L’historique de la réservation en indique la raison. Si vous souhaitez annuler vous-même une telle réservation une fois le délai du client écoulé, utilisez **Annuler sans remboursement** dans la zone **Gestion des paiements**.

### L’échéance est passée et la réservation n’a pas été annulée.
MHM Rentiva n’annule pas automatiquement lorsqu’un virement bancaire pour le solde restant est **En attente** dans WooCommerce (confirmez-le ou utilisez **Annuler sans remboursement**), lorsque la réservation a été modifiée sans que le client l’ait demandé (le client dispose d’au moins 24 heures après l’e-mail), ou lorsque ses paiements ne peuvent pas être distingués (une commande partagée avec d’autres articles, plusieurs devises, ou des enregistrements qui ne concordent pas). Un avis sur la liste des réservations et sur le tableau de bord compte ces réservations et renvoie vers elles.

### Le client a payé après l’annulation de la réservation.
Le paiement n’est pas appliqué et la réservation n’est pas rouverte. Un avertissement sur la réservation propose **Rembourser ce paiement** ou **Rouvrir la réservation** (si les dates sont encore libres). Le client est informé que son paiement est en cours d’examen.

### L’option d’acompte n’est pas proposée pour une réservation.
Avec le paiement du solde restant en ligne, un acompte n’est proposé que lorsque la prise en charge a lieu dans un délai supérieur au nombre d’heures d’annulation gratuite plus 24 heures. En deçà, le client paie la totalité.

### Un client ne peut pas ajouter un autre article, ni utiliser un code promo, avec une réservation.
Une réservation dont le solde restant est payé en ligne est payée séparément, et les codes promo ne peuvent pas être utilisés avec elle pour le moment. Le client la finalise d’abord, puis continue ses achats.

### « Marquer le paiement comme reçu », « Traiter le solde restant » ou l’envoi du justificatif est absent.
Ces options ne sont pas proposées pour une réservation dont le solde restant est payé en ligne, car chaque paiement passe par une commande WooCommerce. Utilisez **Envoyer le lien de paiement** pour encaisser le reste.

### Une carte a été refusée. La réservation est-elle annulée ?
Non. La réservation reste en attente de paiement, et le client peut payer à nouveau à partir du lien **Payer** de WooCommerce. Elle n’est annulée automatiquement que si aucun paiement n’arrive dans le **Délai de paiement (minutes)**.

### Les visiteurs ne peuvent pas envoyer de demande de location (paiement à la prise en charge).
Ouvrez MHM Rentiva > Réglages > onglet Paiement. La page de validation de commande doit exister et être publiée ; l’écran vous avertit si ce n’est pas le cas. Si le visiteur lit « Veuillez attendre une réponse à vos demandes en attente avant d’en envoyer une nouvelle. », répondez d’abord aux demandes en attente. « Une de vos demandes précédentes n’a pas pu être confirmée à temps. Veuillez nous contacter pour réserver. » signifie que plusieurs de ses demandes ont expiré sans réponse au cours des 7 derniers jours. Consultez [Paiement à la prise en charge](../02-core-configuration/payments.md#pay-at-pickup).

### WooCommerce Analytics affiche plus de chiffre d’affaires que MHM Rentiva.
Avec le paiement à la prise en charge, WooCommerce Analytics comptabilise également les demandes qui ne sont pas encore payées. Utilisez les rapports de MHM Rentiva : ils comptabilisent une réservation dès que vous marquez son paiement comme reçu.

## Liste de vérification
1. Validité des clés API (Test ou Live).
2. Blocages du pare-feu (WAF).
3. Exactitude de l’URL de webhook/callback.
4. Synchronisation des états WooCommerce.
5. Un moyen de paiement autre que le paiement à la livraison est activé pour les locations.

## Journal des modifications
| Date | Version | Remarque |
|---|---|---|
| 29.12.2026 | 6.9.0 | Questions sur le paiement à la prise en charge. |
| 01.12.2026 | 6.5.0 | Ajout des questions sur le solde restant. |
| 01.12.2026 | 6.5.0 | Ajout des questions sur le solde restant. |
| 18.11.2026 | 6.4.0 | Ajout des questions sur le panier, la page de paiement et les invités. |
| 23.04.2026 | 4.27.2 | Ajout de la traduction anglaise. |
| 19.03.2026 | 4.21.2 | Ajout des codes d’erreur API, de la correspondance des états et des détails sur la cohérence du registre (Ledger). |

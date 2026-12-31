---
id: hooks-and-filters
title: "Hooks et filtres"
sidebar_label: "Hooks et filtres"
sidebar_position: 6
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Objectif
Cette page répertorie les points d’extension de MHM Rentiva (Lite) que les développeurs de modules complémentaires et de thèmes utilisent sur les écrans côté client, dans les e-mails et dans le parcours de paiement du solde restant. Ils sont disponibles depuis la 6.5.0 ; les hooks de documents de réservation, de conservation et de paiement marqués « Depuis la 6.6.0 » ci-dessous sont nouveaux dans MHM Rentiva 6.6.0.
:::

---

## 🧩 Actions

### `mhmrentiva_vehicle_booking_box_after`

Se déclenche à la fin du bloc de réservation de la page du véhicule, sous les garanties.

```php
do_action( 'mhmrentiva_vehicle_booking_box_after', int $vehicle_id );
```

Affichez votre propre bloc (par exemple un lien « Demander au propriétaire »). `$vehicle_id` est l’ID de la publication du véhicule.

### `mhmrentiva_booking_detail_notice`

Se déclenche au-dessus de la section véhicule du détail de la réservation dans Mon compte. Un écouteur affiche un bloc d’avis complet (avec son propre conteneur et son propre balisage), ou rien. La sortie est d’abord collectée, et l’avis n’obtient sa propre ligne que si quelque chose a été affiché ; ainsi, une page à laquelle personne n’ajoute rien conserve sa mise en page.

```php
do_action( 'mhmrentiva_booking_detail_notice', int $booking_id );
```

Ce qui est affiché est filtré avec `wp_kses()` selon la liste renvoyée par le filtre `mhmrentiva_booking_detail_notice_allowed_html` ci-dessous.

### `mhmrentiva_booking_detail_rows`

Se déclenche après les lignes de prise en charge et de restitution du détail de la réservation, à l’intérieur de la liste des lignes. Un écouteur affiche des lignes complètes.

```php
do_action( 'mhmrentiva_booking_detail_rows', int $booking_id );
// Each row: <div><dt>Label</dt><dd>Value</dd></div>
```

### `mhmrentiva_legal_doc_sealed`

Depuis la 6.6.0. Se déclenche après qu’un document juridique (un contrat de location, un procès-verbal de remise ou de restitution) a été scellé sur une réservation.

```php
do_action( 'mhmrentiva_legal_doc_sealed', int $booking_id, array $doc );
```

`$doc` est l’enveloppe scellée.

### `mhmrentiva_agreement_frozen`

Depuis la 6.6.0. Se déclenche après que le contrat accepté par le locataire a été scellé sur une réservation.

```php
do_action( 'mhmrentiva_agreement_frozen', int $booking_id, array $doc );
```

`$doc` est l’enveloppe `rental_agreement` scellée.

### `mhmrentiva_handover_sealed`

Depuis la 6.6.0. Se déclenche après qu’un procès-verbal de remise ou de restitution a été scellé, avant qu’il ne soit remis au locataire.

```php
do_action( 'mhmrentiva_handover_sealed', int $booking_id, string $type, array $doc );
```

`$type` vaut `'handover_pickup'` ou `'handover_return'` ; `$doc` est l’enveloppe scellée.

### `mhmrentiva_handover_delivered`

Depuis la 6.6.0. Se déclenche après l’enregistrement de la transmission d’un procès-verbal de remise ou de restitution.

```php
do_action( 'mhmrentiva_handover_delivered', int $booking_id, string $type, array $row );
```

`$row` est la transmission : `method`, `at`, `to`, `delivered_to_renter`, `test_mode`, `mail_ok` et `handed_by`.

### `mhmrentiva_setup_finished`

Se déclenche après **Terminer la configuration** dans l’assistant de configuration, avant que le navigateur ne soit redirigé vers le tableau de bord. Depuis la 6.8.0. Aucun argument.

### `mhmrentiva_setup_skipped`

Se déclenche après **Passer l’assistant**, avant que le navigateur ne soit redirigé vers le tableau de bord. Depuis la 6.8.0. Aucun argument.

---

## 🎚️ Filtres

### Mon compte

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_account_menu_counts` | `array<string,int> $counts`, `int $user_id`. Slug du menu => nombre. Un nombre de 0 n’affiche rien. | Pendant l’affichage du menu Mon compte en front-end. Lite compte lui-même les réservations à venir et les favoris ; utilisez ce filtre pour ajouter un compteur à un élément que votre extension enregistre, par exemple « Messages (3) ». |
| `mhmrentiva_account_rvs_screens` | `array<int,string> $screens`. Slugs d’endpoints et balises de code court. | Lorsque MHM Rentiva détermine les feuilles de style dont un écran Mon compte a besoin. Indiquez les écrans que votre extension affiche avec la couche de compte repensée de MHM Rentiva, afin qu’ils reçoivent les nouveaux styles au lieu des anciens. |
| `mhmrentiva_booking_detail_notice_allowed_html` | `array $allowed`, au format `wp_kses()`. | Lorsque la sortie de `mhmrentiva_booking_detail_notice` est nettoyée. Renvoyez les balises et attributs dont votre avis a besoin. |
| `mhmrentiva_receipt_max_bytes` | `int $bytes`, par défaut `5242880` (5 Mo). | Lorsqu’un client téléverse un justificatif de virement bancaire. La limite ne dépasse jamais la limite de téléversement propre à WordPress. |
| `mhmrentiva_booking_shown_end` | `?int $end_ts`, `int $booking_id`. Un horodatage Unix. | Lorsqu’une date de restitution est affichée au client : Mon compte, le récapitulatif imprimable et les e-mails de réservation. Le calendrier et la disponibilité conservent la fin propre à la réservation. |

`mhmrentiva_booking_shown_end` peut remplacer la fin, mais pas la masquer : toute valeur autre qu’un entier positif conserve la fin propre à la réservation. Le détail de la réservation et les e-mails transmettent le `_mhmrentiva_end_ts` de la réservation ; la chronologie transmet la date et l’heure de restitution qu’elle lit dans les données de restitution. Si vous déplacez la fin, renvoyez votre propre instant, et non un décalage de `$end_ts`, afin que chaque écran affiche le même moment.

### Liens de réponse

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_answer_page_handled` | `bool $handled`, par défaut `false`. | Lors d’une requête qui porte la variable de requête `mhmrentiva_answer` (un lien de réponse sans connexion envoyé par un module complémentaire). Renvoyez `true` une fois que votre module complémentaire a répondu à la requête. |

Lorsque rien ne répond à un tel lien (le module complémentaire est désactivé, sa licence a expiré), le visiteur reçoit une simple phrase, « Ce lien n’est plus valide. », avec le statut HTTP 410 et `Referrer-Policy: no-referrer`, au lieu de la page d’accueil du site.

### E-mails

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_email_layout_allowed_html` | `array $allowed`. Par défaut : les balises et attributs de `wp_kses_allowed_html( 'post' )`. | Lorsque le corps d’un modèle d’e-mail est nettoyé avant d’être intégré dans la mise en page. |

Les modèles d’e-mail sont construits à partir de boîtes (`div`), de liens en forme de bouton et de petits caractères, qui nécessitent `class` et `style`. La liste par défaut les conserve ; les scripts, les gestionnaires d’événements et les adresses de script sont supprimés, et les valeurs de style passent par le filtre CSS sûr du cœur. Un callback renvoie du balisage de corps d’e-mail : n’ajoutez jamais de balises `script` ni d’attributs de gestionnaire d’événements.

### Solde restant

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_remaining_policy` | `string $policy` (`'pickup'` ou `'online'`), `int $vehicle_id`. | Lorsque MHM Rentiva a besoin de la politique de paiement du solde restant d’un véhicule pour une nouvelle réservation. La valeur par défaut est le réglage **Solde restant**. |
| `mhmrentiva_vehicle_owner_side` | `string $side` (`'site'` ou `'vendor'`, par défaut `'site'`), `int $vehicle_id`. | Lorsque MHM Rentiva doit savoir qui loue un véhicule. Une réservation qui a été payée reste de son côté ; elle ne peut donc pas être déplacée vers un véhicule de l’autre côté. |
| `mhmrentiva_booking_vehicle_move_refusal` | `string $refusal` (par défaut `''`), `int $booking_id`, `int $from_vehicle`, `int $to_vehicle`. | Lorsqu’un administrateur déplace vers un autre véhicule du même côté une réservation pour laquelle de l’argent est engagé (encaissé, ou une commande en cours). Renvoyez un message pour refuser le déplacement : le véhicule reste inchangé, le reste de la mise à jour est enregistré et le message s’affiche. MHM Rentiva Pro l’utilise pour qu’une réservation payée reste chez son vendeur. |

Une réservation enregistre la politique sous laquelle elle a été créée ; une modification ultérieure du réglage (ou de ces filtres) ne réinterprète donc jamais une réservation existante. MHM Rentiva Pro utilise les deux filtres : le véhicule d’un vendeur encaisse le solde restant en ligne et se situe du côté du vendeur.

### Commission des vendeurs (MHM Rentiva Pro)

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_pro_unpaid_processing_methods` | `string[] $methods` (par défaut `['cod']`), `WC_Order $order`. | Lorsque Pro détermine si une commande à l’état **En cours** est payée. Pour ces moyens de paiement, En cours signifie que l’argent n’est pas encore perçu : la commission est enregistrée à l’état **Terminée**, et une commande repassée de Terminée à En cours met sa commission en attente. |

### Verrou de réservation

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_booking_lock_wait` | `int $seconds` (par défaut 10), `int $booking_id`. | Avant qu’une décision sur une réservation n’attende le verrou de la réservation (une annulation, un remboursement ou le règlement d’un solde restant). La valeur est maintenue entre 1 et 50 secondes. |

Si le verrou ne peut pas être obtenu à temps, la réservation est signalée comme occupée.

### Prix et jours de location

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_pricing_rule_for_date` | `array $rule`, `int $vehicle_id`, `string $date`, `array $context`. Depuis la 6.7.0. | Lorsque la règle d’un jour est choisie dans le calendrier de tarification. Voir [Calendrier de tarification](../../03-features-usage/pricing-calendar.md). |
| `mhmrentiva_min_rental_days` | `int $min`, `int $vehicle_id`, `int $start_ts`, `int $end_ts`, `array $context`. Depuis la 6.7.0. | Lorsque le nombre minimal de jours de location est vérifié, sur chaque parcours de réservation. Jamais inférieur à 1. |

### Cartes de véhicule

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_vehicle_card_dealer_line` | `string $html`, `int $vehicle_id`. Vide par défaut. | Pendant l’affichage d’une carte de véhicule de location, dans les deux modèles de carte. Le balisage est affiché sous le titre du véhicule après être passé par `wp_kses_post()`. |

### Informations sur l’entreprise et profils de pays

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_business_identity` | `array $identity`, `int $booking_id`. Depuis la 6.6.0. Clés : `legal_name`, `address`, `tax_id`, `registry_id`, `phone`, `email`, `incident_contact`, `extra` (tableau), `source`, `warnings` (string[]). | Lorsque les informations sur l’entreprise figurant dans les documents d’une réservation sont lues, avant qu’un document ne soit scellé. Une valeur `source` autre que `'site'` place le bloc sous l’intitulé « Plateforme intermédiaire » ; `extra['vendor_note']` (texte brut) est affiché comme coordonnées du propriétaire du véhicule. MHM Rentiva Pro l’utilise pour le véhicule d’un vendeur. |
| `mhmrentiva_country_profiles` | `array<string,CountryProfile> $profiles`, indexé par le `id()` du profil. Depuis la 6.6.0. | Lorsque les profils de pays disponibles sont collectés. Une entrée qui n’est pas un `CountryProfile`, ou qui se trouve sous une clé autre que son propre `id()`, est ignorée. Le sélecteur **Profil de pays** ne s’affiche que lorsqu’un profil est enregistré. |

Un `CountryProfile` implémente `id()`, `label()`, `recommended()`, `fields()` et `register()`.

### Documents et procès-verbaux de réservation

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_legal_doc_render` | `string $html`, `string $doc_type`, `array $doc`, `string $context` (`'email'` ou `'print'`). Depuis la 6.6.0. | Lorsque le HTML d’un document est construit. Le résultat passe par `wp_kses_post()`. |
| `mhmrentiva_legal_doc_type_labels` | `array<string,string> $labels`, type de document => nom. Depuis la 6.6.0. | Lorsque le nom d’un type de document est nécessaire. |
| `mhmrentiva_legal_doc_export_payload` | `array $payload`, `array $doc`. Depuis la 6.6.0. | Lorsqu’un document est inclus dans l’export des données personnelles. `$payload` est la charge utile du document, sans le personnel ni les conducteurs supplémentaires. |
| `mhmrentiva_handover_validate` | `WP_Error $errors` (vide au départ), `string $type`, `array $payload`, `int $booking_id`. Depuis la 6.6.0. | Avant qu’un procès-verbal de remise ou de restitution ne soit scellé. Ajoutez une erreur par élément manquant, dont le message nomme l’élément ; le membre du personnel peut poursuivre en indiquant un motif écrit. |
| `mhmrentiva_handover_notice` | `string $text` (texte brut), `string $key`, `int $booking_id`. Depuis la 6.6.0. | Lorsqu’une note de la boîte **Remise et retour** est affichée. `$key` vaut `'no_agreement'`, `'no_pickup_doc'`, `'contactless_not_electronic'` ou `'found_items'`. |

Les types de document sont `rental_agreement`, `agreement_addendum`, `handover_pickup` et `handover_return`.

### Verrou de conservation

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_legal_lock_allows_delete` | `bool $allows` (par défaut `false`), `int $booking_id`, `string $until` (le premier jour où la réservation n’est plus conservée). Depuis la 6.6.0. | Lorsqu’une réservation soumise à la durée de conservation que vous avez définie est sur le point d’être mise à la corbeille, supprimée ou anonymisée. Renvoyez `true` pour la laisser partir avant sa date, par exemple depuis votre propre outil de nettoyage. |

### Avis de prépaiement et délai de virement bancaire

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_prepayment_notice_text` | `string $text` (texte brut, montant renseigné), `array $context` : `surface` (`'checkout'` ou `'order_pay'`), `amount`, `currency` et, sur la page de paiement de la commande, `order_id`. Depuis la 6.6.0. | Lorsque le texte de l’avis de prépaiement est construit. |
| `mhmrentiva_transfer_payment_methods` | `string[] $methods`, ID des passerelles WooCommerce, par défaut `array( 'bacs' )`. Depuis la 6.6.0. | Lorsque sont déterminés les moyens de paiement auxquels s’applique le **Délai de paiement par virement bancaire (minutes)**. |

### Assistant de configuration

| Filtre | Valeur et arguments | Quand il s’exécute |
| :--- | :--- | :--- |
| `mhmrentiva_setup_steps` | `array $steps`, indexé par id d’étape, `int $api_version` (`SetupSteps::API_VERSION`, 1). Depuis la 6.8.0. | Lorsque les étapes de l’assistant de configuration sont lues. Un thème peut remplacer les étapes de l’extension par les siennes. |

Chaque étape contient `label`, `render` (callable), `is_complete` (callable), `capability` et, facultativement, `save` (le gestionnaire `admin_post_*` du formulaire de l’étape) et `enqueue` (ressources, chargées uniquement lorsque l’étape est ouverte). L’id doit correspondre à ce que laisse `sanitize_key()` et ne pas être un nombre. Une étape sans libellé, sans capacité, sans `render` callable ou sans `is_complete` callable est ignorée. S’il ne reste aucune étape valide, les étapes propres à l’extension sont utilisées.

---

## 🚙 Véhicules d’exemple (pour les packages de thèmes) {#sample-vehicles-api}

Depuis la 6.8.0. Les classes se trouvent dans `MHMRentiva\Admin\Vehicle\Samples`.

**`SampleVehicles::create( array $record, array $image_ids )`** crée un véhicule d’exemple publié et renvoie son ID ou un `WP_Error`. Clés de `$record` : `token` (ID de l’exécution), `key` et `title` (tous deux obligatoires), `content`, `excerpt`, `category`, `brand`, `model`, `year`, `price`, `seats`, `transmission`, `fuel`, `features`, `featured`. La première image sert d’image de couverture, les autres forment la galerie.

- Un second appel avec le même `key` renvoie le véhicule existant et **ne prend pas les images que vous transmettez**. Vérifiez que le véhicule existe avant de téléverser des images.
- Le véhicule est marqué avec la clé méta définie dans `SampleVehicles::META` (`_mhmrentiva_sample`). Ne marquez pas les véhicules d’une autre manière.
- `SampleVehicles::is_sample( $vehicle_id )` et `SampleVehicles::count()` indiquent ce qui se trouve sur le site.

**`SampleGate::refuses( $vehicle_id )`** vaut true lorsque l’utilisateur actuel ne peut pas louer le véhicule parce qu’il s’agit d’un exemple. Seuls les utilisateurs disposant de `manage_options` le peuvent. **`SampleGate::message()`** renvoie la phrase affichée aux visiteurs. Interrogez-la partout où votre propre code permet à un visiteur de louer.

**REST** (administrateurs, `manage_options`) :

| Méthode et route | Ce qu’elle fait |
| :--- | :--- |
| `GET /wp-json/mhm-rentiva/v1/sample-vehicles` | Renvoie `groups` (`deletable`, `changed`, `booked`), `count` et `own` (véhicules que vous avez ajoutés). |
| `DELETE /wp-json/mhm-rentiva/v1/sample-vehicles` | Supprime les exemples non modifiés, ainsi que les exemples modifiés listés dans `also` (tableau d’ID). 5 au maximum par requête ; relancez l’appel tant que `remaining` est supérieur à 0. Renvoie également `deleted`, `kept`, `failed`, `kept_media` et la nouvelle liste. |

---

## 📐 Changements à connaître

- **Surcharges de thème.** Ces modèles ont changé : `templates/partials/vehicle-details/booking-card.php`, `templates/partials/rvs/account-booking-detail.php`, `templates/partials/rvs/breakdown.php`, `templates/partials/rvs/checkout-bank-transfer.php` et `templates/account/booking-detail.php`. Un thème qui en surcharge un conserve son ancienne copie, sans les lignes du solde restant ni les nouveaux hooks : mettez à jour la surcharge.
- **Remboursements.** `Payment\Refunds\Service::process()` et `processFullRefund()` peuvent renvoyer un `WP_Error` lorsque la réservation est occupée.
- **Supprimé.** `RemainingPaymentHandler::is_stamped()`. Les sous-pages Clients n’affichent plus les conteneurs `mhm-customer-view-wrap`, `mhm-customer-edit-wrap` et `rv-cust-detail-page`.
- **Cache de page.** Videz votre cache de page après la mise à jour, afin que les pages mises en cache par la 6.4.x récupèrent le nouveau balisage de la carte de réservation et de Mon compte.

---

### Résumé de la section
- Les actions et filtres ci-dessus sont les points d’extension pris en charge pour la carte de réservation, le détail de la réservation, le menu Mon compte, la mise en page des e-mails, le solde restant, les documents de réservation, le verrou de conservation et l’avis de prépaiement.
- La sortie affichée via `mhmrentiva_booking_detail_notice` et les corps d’e-mail sont filtrés ; élargissez les listes avec les filtres `*_allowed_html` correspondants.

### Journal des modifications
| Date | Version | Remarque |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Filtre et actions de l’assistant de configuration ; classes de véhicules d’exemple et route REST. |
| 23.12.2026 | 6.7.0 | Nouveaux filtres `mhmrentiva_pricing_rule_for_date` et `mhmrentiva_min_rental_days`. |
| 14.12.2026 | 6.6.0 | Nouvelles actions `mhmrentiva_legal_doc_sealed`, `mhmrentiva_agreement_frozen`, `mhmrentiva_handover_sealed` et `mhmrentiva_handover_delivered` ; nouveaux filtres `mhmrentiva_business_identity`, `mhmrentiva_country_profiles`, `mhmrentiva_legal_doc_render`, `mhmrentiva_legal_doc_type_labels`, `mhmrentiva_legal_doc_export_payload`, `mhmrentiva_handover_validate`, `mhmrentiva_handover_notice`, `mhmrentiva_legal_lock_allows_delete`, `mhmrentiva_prepayment_notice_text` et `mhmrentiva_transfer_payment_methods`. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Nouveaux filtres `mhmrentiva_booking_vehicle_move_refusal`, `mhmrentiva_receipt_max_bytes` et `mhmrentiva_pro_unpaid_processing_methods`. |
| 02.12.2026 | 6.5.1 | Nouveau filtre `mhmrentiva_vehicle_card_dealer_line`. |
| 01.12.2026 | 6.5.0 | Page créée avec les hooks du bloc de réservation, du détail de la réservation, de Mon compte, des liens de réponse, de la mise en page des e-mails, du solde restant et du verrou de réservation. |

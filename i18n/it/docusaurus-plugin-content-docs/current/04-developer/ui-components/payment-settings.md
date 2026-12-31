---
id: payment-settings
title: "Architettura della classe PaymentSettings (UI e integrazione)"
sidebar_label: "Impostazioni di pagamento (tecnico)"
sidebar_position: 5
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina spiega l'architettura delle impostazioni di pagamento di MHM Rentiva e come la classe `PaymentSettings` funge da ponte verso **WooCommerce** per la gestione dei gateway di pagamento, anziché gestirli direttamente.
:::

# 💳 Classe PaymentSettings

Per garantire sicurezza e flessibilità nei pagamenti, MHM Rentiva segue il principio "Non reinventare la ruota", delegando tutta l'elaborazione dei pagamenti al livello **WooCommerce**. `PaymentSettings` è un centro di controllo che monitora lo stato di questa integrazione.

---

## 🏗️ Strategia architetturale: delega

Il core di MHM Rentiva non elabora direttamente dati di carte di credito o bancari. Invece:
1.  **Frontend:** quando il modulo di prenotazione viene completato, viene creato un ordine WooCommerce.
2.  **PaymentSettings:** questa classe verifica se WooCommerce è attivo e indirizza l'amministratore alla posizione corretta nelle impostazioni di WC.
3.  **Conformità legale:** i dati di pagamento vengono conservati secondo gli standard di WC; MHM Rentiva fa riferimento solo all'ID della transazione.

---

## 🛡️ Monitoraggio dello stato dell'integrazione

Il metodo `render_payment_section_description()` verifica in tempo reale se il sistema è in grado di accettare pagamenti:

```php
// Is WooCommerce loaded?
if ( class_exists( 'WooCommerce' ) ) {
    // Quick link to WC Settings and Status Active badge
} else {
    // Critical warning prompting the admin to install WC
}
```

---

## 🔗 Registrazione e Settings API

`PaymentSettings` è registrata come sezione nella pagina centrale delle impostazioni di MHM Rentiva (`SettingsCore::PAGE`).

-   **ID sezione:** `mhmrentiva_general_payment_section`
-   **Hook:** `admin_init` (tramite il `SettingsManager` centrale).

---

## 📋 Classi correlate

Le impostazioni di pagamento non si limitano a questa sola classe; le impostazioni operative sono distribuite tra le seguenti classi:

| Classe | Responsabilità |
| :--- | :--- |
| `WooCommerceBridge` | Mappature di prodotti e ordini. |
| `EmailSettings` | Configurazione delle email di conferma dopo il pagamento. |
| `MaintenanceSettings` | Limitazione delle richieste (rate limiting) e regole di sicurezza nelle pagine di pagamento. |

## Riepilogo della sezione
- MHM Rentiva non gestisce i gateway di pagamento; usa **WooCommerce** come motore.
- `PaymentSettings` visualizza le impostazioni e lo stato di connessione di questo ponte.
- Le impostazioni specifiche dei gateway (iyzico, Stripe, ecc.) si configurano sempre tramite WC.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Pagina riscritta da zero per riflettere la strategia di delega a WooCommerce. |

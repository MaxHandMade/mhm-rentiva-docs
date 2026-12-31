---
id: transfer-settings
title: "Impostazioni transfer (configurazione globale)"
sidebar_label: "Impostazioni transfer"
sidebar_position: 8
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite più una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure acquista Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive la classe `TransferSettings`, che definisce il comportamento globale del modulo transfer (regole di pagamento, percentuali di acconto, tipi di località personalizzati e regole per il ritiro in aeroporto).
:::

# ⚙️ Impostazioni transfer

`TransferSettings` è la classe centrale che definisce le regole finanziarie e strutturali per le operazioni di transfer. È completamente integrata con l'architettura moderna `SettingsHelper` e `SettingsCore` di MHM Rentiva.

---

## 🏗️ Gruppi di impostazioni e campi

La classe gestisce le seguenti impostazioni nel pannello di amministrazione con l'ID `mhmrentiva_transfer_section`:

### 1. Comportamento del pagamento (tipo di pagamento)
Determina il modello di pagamento che il cliente utilizza quando effettua una prenotazione di transfer:
- **Pagamento completo richiesto:** l'importo totale viene riscosso al momento della prenotazione.
- **Acconto (percentuale):** viene riscossa solo una percentuale specificata (acconto). Un veicolo con una propria percentuale di acconto utilizza invece quella percentuale.

### 2. Percentuale di acconto
La percentuale applicata quando il modello di pagamento è impostato su "Percentuale".
- **Predefinito:** 20%
- **Intervallo:** 1% – 100% (validazione `number_field` con controllo del tipo).

### 3. Tipi di località personalizzati
Tipi inseriti manualmente per soddisfare esigenze operative, in aggiunta ai tipi di località predefiniti (Aeroporto, Hotel, ecc.).
- **Formato:** inseriti tramite un `textarea_field`, una categoria per riga.
- **Esempio:** `Stadium`, `Exhibition Center`, `Yacht Marina`.

### 4. Ritiro in aeroporto
Una seconda sezione, `mhmrentiva_transfer_airport_section`, contiene le regole per i transfer che partono da una località di tipo `airport`. Un tipo personalizzato chiamato "Aeroporto" non conta; vale solo la chiave integrata.
- `mhmrentiva_transfer_free_wait_min`: minuti di attesa gratuita dopo l'orario di atterraggio. Predefinito 60, limitato a 0–240 (`WaitPolicy::MAX_FREE_MIN`).
- `mhmrentiva_transfer_wait_fee`: un importo ogni 15 minuti nella valuta del sito, mostrato a titolo informativo e pagato all'autista. Vuoto per impostazione predefinita. Viene letto con `CurrencyHelper::to_amount()` (quindi "12,5" corrisponde a 12.5), e un valore non superiore a 0 o superiore a 100000 viene salvato vuoto.
- `mhmrentiva_transfer_ask_flight`: indica se il campo facoltativo del numero di volo viene mostrato. Attivo per impostazione predefinita.

`WaitPolicy::current()` legge questi valori in tempo reale. `WaitPolicy::for_booking( $id )` restituisce i valori con cui è stata creata una prenotazione (`_mhmrentiva_free_wait_min`, `_mhmrentiva_wait_fee`, `_mhmrentiva_wait_fee_currency`), così una successiva modifica delle impostazioni non riscrive ciò che è stato mostrato a un cliente esistente.

---

## 🛠️ Integrazione tecnica

### Registrazione
I campi delle impostazioni vengono registrati con controllo del tipo tramite `SettingsHelper`:

```php
SettingsHelper::select_field(
    $page_slug,
    'mhmrentiva_transfer_deposit_type',
    __( 'Payment Type', 'mhm-rentiva' ),
    $options,
    $description,
    self::SECTION_TRANSFER
);
```

### Metodi di accesso
Sono disponibili metodi statici per accedere in modo sicuro a queste impostazioni da altre parti del codice:
- `TransferSettings::get_deposit_type()`
- `TransferSettings::get_deposit_rate()`
- `WaitPolicy::current()`, `WaitPolicy::for_booking( $booking_id )` e `WaitPolicy::ask_flight()` per i valori dell'aeroporto

---

## 🛡️ Regole di validazione

- **Sanificazione:** i valori stringa vengono filtrati tramite `sanitize_text_field`; i valori delle textarea tramite `sanitize_textarea_field`.
- **Validazione:** i campi numerici vengono convertiti in interi tramite `absint` e non possono superare i valori min/max specificati.

## Riepilogo della sezione
- Tutte le regole globali del modulo transfer sono gestite da questa classe.
- Le impostazioni vengono presentate come sezione integrata nella pagina delle impostazioni generali di MHM Rentiva.
- Le regole di pagamento sono richiamate direttamente da `TransferBookingHandler`.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Aggiunte le impostazioni per il ritiro in aeroporto; corretto l'intervallo della percentuale di acconto a 1–100. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Classe TransferSettings aggiornata per riflettere i modelli di pagamento e i tipi di località. |

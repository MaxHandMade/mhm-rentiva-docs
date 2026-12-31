---
title: "Calendario delle disponibilità"
description: "Guida all'uso e riferimento tecnico per il modulo Calendario delle disponibilità."
sidebar_position: 6
---
![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina descrive il modulo Calendario delle disponibilità come riferimento standard, coprendo sia gli aspetti tecnici sia quelli operativi.
:::

# 🚗 Calendario delle disponibilità

## Indice
- Utilizzo
- Funzionalità
- Note per sviluppatori

Il modulo Calendario delle disponibilità è progettato per gestire e mostrare ai visitatori la disponibilità per le **prenotazioni** sulla piattaforma MHM Rentiva.

## Utilizzo

![Vista frontend di questo shortcode](/img/docs/screens/sc-availability-calendar.webp)

Per aggiungere questo modulo a qualsiasi pagina o articolo, usa lo shortcode seguente:

```shortcode
[rentiva_availability_calendar vehicle_id=""]
```

Puoi anche inserirlo visivamente dall'editor a blocchi Gutenberg selezionando **"MHM Rentiva → Availability Calendar"**.

### Parametri

I seguenti parametri sono disponibili all'interno dello shortcode:

| Parametro | Predefinito | Descrizione |
| :--- | :--- | :--- |
| `vehicle_id` | `(empty)` | Controlla il comportamento del filtro delle **funzionalità** del modulo. |
| `show_pricing` | `apply_filters(mhmrentiva_availability_calendar_show_pricing` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_booking_button` | `apply_filters(` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `theme` | `apply_filters(mhmrentiva_availability_calendar_theme` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `months_ahead` | `apply_filters(mhmrentiva_availability_calendar_months_ahead` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `months_to_show` | `apply_filters(mhmrentiva_availability_calendar_months_to_show` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `start_month` | `(empty)` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_weekends` | `apply_filters(mhmrentiva_availability_calendar_show_weekends` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `show_past_dates` | `apply_filters(mhmrentiva_availability_calendar_show_past_dates` | Controlla il comportamento di visualizzazione **generale** del modulo. |
| `class` | `(empty)` | Controlla il comportamento del layout **generale** del modulo. |


## Funzionalità

### 📱 Design responsive
- **Mobile:** layout a colonna singola.
- **Tablet (sotto i 782px):** visualizzazione ottimizzata.
- **Desktop:** visualizzazione completa con il numero di colonne o la larghezza configurati.

### 🚀 Orientato alle prestazioni
- **Cache intelligente:** le query al database sono ottimizzate e memorizzate nella cache dal sistema.
- **Caricamento condizionale:** le risorse statiche vengono accodate solo nelle pagine in cui il modulo è utilizzato.

## Leggere il calendario

| Giorno | Significato |
| :--- | :--- |
| Disponibile | Libero per tutto il giorno. |
| Parzialmente disponibile | Una prenotazione termina o inizia quel giorno. Un giorno di riconsegna mostra "11:00 →" (orario di riconsegna più il tempo di margine, arrotondato per eccesso alla mezz'ora); un giorno di ritiro mostra "→ 09:00" (orario di ritiro meno il margine, arrotondato per difetto). La cella è colorata per metà; su un telefono viene mostrato l'orario abbreviato. |
| Prenotato | Occupato da una prenotazione. |
| Chiuso (barrato) | Hai chiuso il giorno manualmente. Non viene più mostrato come "Prenotato". |

La legenda sotto il calendario elenca Disponibile, Parzialmente disponibile, Prenotato, Chiuso e Passato.

Se un cliente sceglie un giorno di riconsegna come inizio, l'orario di ritiro si sposta a quell'orario, il pannello lo segnala ("Il ... il veicolo è libero dalle ...; l'orario è stato impostato di conseguenza.") e il link di prenotazione riporta l'orario. Un giorno contrassegnato con "→ 09:00" può essere solo un giorno di riconsegna; se l'orario di riconsegna scelto è successivo, il calendario avvisa ("Il ... il veicolo è libero fino alle ... Scegli un giorno di riconsegna precedente.").

### "Veicolo non trovato."
Se il parametro `vehicle_id` dello shortcode punta a un veicolo che non esiste più o non può essere noleggiato, il calendario mostra **Veicolo non trovato.** Controlla l'ID nello shortcode.

:::info Cache delle pagine dopo l'aggiornamento alla 6.4.0
Dopo l'aggiornamento, svuota la cache delle pagine (del tuo hosting, di LiteSpeed Cache, WP Rocket e così via). Una pagina memorizzata nella cache con la 6.3.x mantiene il vecchio markup del modulo di prenotazione e del calendario, e i nuovi script non possono funzionarvi. La cache breve di MHM Rentiva si aggiorna da sola. Vedi [Prestazioni e cache](../../06-faq/performance-cache.md).
:::

## Note per sviluppatori

- **Struttura HTML:** tutti i contenitori iniziano con la classe `.mhm-rentiva-availability-calendar-wrapper`.
- **Personalizzazione:** le variabili CSS (`--mhm-color-primary`, ecc.) sono ereditate dal file globale `css-variables.css`.

## Riepilogo della sezione
- La pagina Calendario delle disponibilità è stata allineata alla struttura standard della documentazione con intestazioni di riferimento coerenti.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 18.11.2026 | 6.4.0 | Giorni parzialmente disponibili e chiusi, indicazioni sugli orari, "Veicolo non trovato." e nota sulla cache delle pagine. |
| 11.10.2026 | 6.2.0 | `show_seasonal_prices`, `show_discounts`, `start_date` e `integrate_pricing` rimossi: la 6.2.0 non li legge più. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per l'immagine. |

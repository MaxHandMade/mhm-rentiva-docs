---
title: "Dashboard account principale (ritirata)"
description: "Lo shortcode, il blocco e il widget Elementor della dashboard cliente sono stati ritirati in MHM Rentiva 6.2.0; i clienti usano la pagina Il mio account."
sidebar_position: 13
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::warning Ritirata nella 6.2.0
La dashboard cliente separata è stata ritirata. La pagina di riferimento del cliente è la pagina **Il mio account** (la pagina account di WooCommerce), dove sono elencati prenotazioni, preferiti e pagamenti. Rimuovi `[rentiva_user_dashboard]`, il suo blocco o il suo widget Elementor dalle tue pagine.
:::

# 🚗 Dashboard account principale (ritirata)

## Contenuti
- Cosa mostra ora lo shortcode
- Dove vanno invece i clienti
- Note per sviluppatori

## Cosa mostra ora lo shortcode

Lo shortcode è ancora registrato, quindi una pagina che lo contiene non si rompe:

```shortcode
[rentiva_user_dashboard]
```

Da MHM Rentiva 6.2.0 lo shortcode, il blocco **Master Account Dashboard** e il widget Elementor non visualizzano più una dashboard:

| Chi visualizza la pagina | Cosa vede |
| :--- | :--- |
| Cliente connesso | Una riga che indica che l'account è stato spostato e un link **Vai al mio account** alla pagina Il mio account. |
| Visitatore (non connesso) | La stessa riga e lo stesso link **Vai al mio account** di un cliente. |
| Amministratore | La stessa riga e lo stesso link, più un avviso che questa dashboard è deprecata e va rimossa dalla pagina. Solo gli amministratori vedono l'avviso. |

- Il blocco e il widget Elementor sono nascosti negli editor, quindi non possono più essere aggiunti a nuove pagine.
- **MHM Rentiva > Pagine shortcode** non offre più la creazione di questa pagina.
- Su una pagina con lo slug `panel`, i visitatori e gli utenti connessi non amministratori vengono reindirizzati a Il mio account; gli amministratori possono ancora aprirla.
- Lo shortcode non accetta parametri.
- **I visitatori non connessi** ora vedono la stessa riga "Il tuo account è stato spostato" e lo stesso link **Vai al mio account** dei clienti (prima vedevano una pagina vuota). Solo la pagina `/panel/` del plugin stesso manda via un visitatore: reindirizza alla pagina Il mio account, dove si trova il modulo di accesso.

## Dove vanno invece i clienti

Usa la pagina **Il mio account**. Le sue sezioni sono documentate qui:

- [Le mie prenotazioni](./my-bookings)
- [I miei preferiti](./my-favorites)
- [Cronologia pagamenti](./payment-history)

## Note per sviluppatori

- **Struttura HTML:** l'avviso è racchiuso in `.mhm-rentiva-retired-dashboard`; l'avviso per l'amministratore è `.mhm-rentiva-retired-dashboard__admin`.
- **Filtro:** `mhmrentiva_retired_dashboard_notice` filtra il markup stampato (`$html`, `$role` = `customer` o `admin`).
- **Rimossi nella 6.2.0:** le classi della dashboard cliente (`CustomerDashboard`, `DashboardConfig`, `DashboardContext`, `DashboardDataProvider`, `DashboardNavigation`) e gli hook `mhmrentiva_dashboard_*`. Consulta l'[articolo sul rilascio della 6.2.0](/blog/rentiva-v6.2.0-release).

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 18.11.2026 | 6.4.0 | I visitatori ora vedono la riga "l'account è stato spostato" invece di una pagina vuota. |
| 11.10.2026 | 6.2.0 | Pagina riscritta: la dashboard cliente è stata ritirata; i clienti usano Il mio account. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.0-docs | Pagina ordinata alfabeticamente e aggiunto un segnaposto per le immagini. |

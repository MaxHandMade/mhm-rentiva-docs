---
id: performance-cache
title: "Gestione delle prestazioni e della cache"
sidebar_label: "Prestazioni e cache"
sidebar_position: 40
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Spiega l'architettura di caching che MHM Rentiva utilizza per funzionare in modo efficiente su siti di noleggio veicoli ad alto traffico e come risolvere i problemi di prestazioni più comuni.
:::

# ⚡ Gestione delle prestazioni e della cache

Il sistema offre ottimizzazione su tre livelli principali: Object Cache, Transient e cache delle pagine.

---

## 🛠️ 1. Livelli di cache

### Transient di WordPress (livello database)
- **Utilizzo:** calcoli dei prezzi, query complesse per l'elenco dei veicoli e analisi dei venditori.
- **TTL (durata):** in genere 15 minuti (`900 seconds`) per i dati critici.
- **Importante:** se i transient si accumulano nel database senza essere eliminati, possono causare rallentamenti su tutto il sito. Usa `mhmrentiva_flush_cache` per la pulizia manuale.

### Object Cache (livello memoria)
- **Utilizzo:** se Redis o Memcached sono attivi, il sistema recupera tutti i dati degli oggetti dalla memoria.
- **Vantaggio:** riduce il numero di query SQL fino all'80%.
- **Attenzione:** se riscontri incoerenze nei dati, disattiva temporaneamente Redis e verifica il problema.

---

## 🐢 2. Problemi di prestazioni comuni

### Risultati della ricerca veicoli lenti
- **Motivo:** ricerca su troppe meta key `WP_Query`.
- **Soluzione:** attiva la funzionalità "Meta Optimizer" di MHM Rentiva. Valuta di memorizzare i meta dati usati più spesso (marca, modello, anno, ecc.) in una tabella separata o in una struttura di indici ottimizzata.

### Pagine di gestione del pannello di amministrazione lente
- **Motivo:** un grande volume di dati di prenotazione (oltre 10.000) elencati contemporaneamente.
- **Soluzione:** riduci il numero di elementi per pagina (predefinito: 20). Disattiva le colonne non necessarie dal menu "Impostazioni schermata".

---

## 🕒 3. Problemi di dati obsoleti

### Ho modificato un'impostazione ma non si riflette sul frontend?
- **Possibili motivi:**
    1. **Cache delle pagine:** la cache delle pagine di plugin come WP Rocket o LiteSpeed non è aggiornata.
    2. **Cache dei frammenti:** aree come la tabella dei prezzi o le FAQ possono avere cache indipendenti.
- **Soluzione:** premi il pulsante di reset della cache in MHM Rentiva > Azioni rapide > Reimposta cache.

---

### Dopo l'aggiornamento di MHM Rentiva (6.4.0)
Svuota la cache delle pagine una volta dopo l'aggiornamento (la cache del tuo hosting, LiteSpeed Cache, WP Rocket e così via). Una pagina memorizzata in cache con la versione 6.3.x mantiene il vecchio markup del modulo di prenotazione e del calendario, e i nuovi script non possono funzionarvi. La cache breve di MHM Rentiva si aggiorna da sola. Lo stesso vale dopo aver modificato il colore di accento del front-end in **Impostazioni > Frontend e visualizzazione > Colori**.

---

## 📈 4. Monitoraggio e misurazione

Monitora i seguenti elementi per tenere traccia delle prestazioni del tuo sito:
- **TTFB (Time to First Byte):** velocità del server e tempo di esecuzione PHP.
- **Numero di query (query SQL):** usa il plugin "Query Monitor" per vedere le query di MHM Rentiva come quota del totale.
- **Cron job:** verifica che gli aggiornamenti finanziari o le attività di pulizia vengano eseguiti come pianificato.

## Checklist
1. Controlla lo stato di Redis/Memcached.
2. Verifica le esclusioni della cache delle pagine (la pagina di checkout deve essere esclusa).
3. Ottimizza le meta query non necessarie.
4. Esegui periodicamente la "Pulizia del database".

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 18.11.2026 | 6.4.0 | Nota sulla cache delle pagine per aggiornamenti e modifiche dei colori. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti gli scenari Object Cache, Transient e dati obsoleti. |

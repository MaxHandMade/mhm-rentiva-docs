---
id: introduction
title: "Introduzione al tema"
sidebar_label: "Introduzione"
slug: /theme/introduction
---
![Versione](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Il `mhm-rentiva-theme` è un tema **Full Site Editing (FSE)** moderno e ad alte prestazioni, progettato specificamente per integrarsi con la suite di plugin `mhm-rentiva`. Offre un linguaggio di design unificato e coerente sia per i contenuti statici sia per le funzionalità di noleggio dinamiche.
:::

## Panoramica

A differenza dei temi WordPress tradizionali, il `mhm-rentiva-theme` sfrutta le più recenti funzionalità a blocchi di WordPress. Ciò significa che ogni parte del sito — dall'header e dal footer agli elenchi dei veicoli e alla bacheca del venditore — può essere personalizzata direttamente nell'Editor del sito.

### Perché è l'"abbinamento perfetto"

Il tema e il plugin vengono sviluppati in parallelo per garantire:
1. **Linguaggio di design unificato**: uso coerente della tipografia (Plus Jakarta Sans) e delle palette di colori.
2. **Layout ottimizzati**: pattern di blocchi predefiniti per gli scenari di noleggio più comuni (ricerca nella sezione Hero, dettagli del veicolo, griglia dei risultati).
3. **Prestazioni**: logica PHP minima, basata su blocchi Gutenberg standard e su un sistema di utility CSS leggero.
4. **Reattività**: supporto integrato per i componenti del plugin basati su AJAX (bacheca, pagamenti ai venditori, ricerca).

---

## Stack tecnico

- **Core**: WordPress Block API (Gutenberg).
- **Stili**: `theme.json` per gli stili globali + utility CSS atomiche per le micro-regolazioni.
- **Tipografia**: `Plus Jakarta Sans` per i titoli e `Inter` per il testo del corpo.
- **Icone**: `Material Symbols Outlined` (Google Fonts).
- **Template FSE**: template basati su HTML per i tipi di contenuto standard e personalizzati (ad es. `single-vehicle`, `archive-vehicle`).

---

## Gerarchia visiva (struttura dei blocchi)

Le pagine principali seguono una struttura a blocchi modulare:

### Pagina di dettaglio del veicolo (`single-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│         [Vehicle Images Slider]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│ [Vehicle Specs]   │  [Booking Widget]    │
│ [Description]     │  (Sticky in Sidebar) │
│ [Features List]   │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│        [Similar Vehicles Pattern]        │
├──────────────────────────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Directory principali

- `/templates`: struttura HTML per pagine e articoli.
- `/parts`: parti del sito riutilizzabili come `header` e `footer`.
- `/patterns`: composizioni di blocchi complesse (ad es. Hero della homepage, griglia dei servizi).
- `/assets`: componenti CSS specifici del tema e JavaScript per l'interattività dell'interfaccia.

---

## Registro delle modifiche
| Data | Versione | Nota |
|------|---------|------|
| 2026-03-09 | 1.0.0-docs | Documentazione iniziale di introduzione al tema. |

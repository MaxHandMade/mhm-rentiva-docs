---
id: templates-patterns
title: "Template personalizzati e pattern di blocchi"
sidebar_label: "Template e pattern"
slug: /theme/templates-patterns
---
![Version](https://img.shields.io/badge/version-v0.3.0-blue?style=flat-square) ![FSE](https://img.shields.io/badge/FSE-Full_Site_Editing-success?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina documenta i template di blocchi e i pattern che determinano la rappresentazione visiva degli annunci di noleggio, dei risultati di ricerca e delle interfacce di gestione dei venditori.
:::

## Template principali (`/templates`) — 10 in totale

Questi template HTML definiscono il layout strutturale di base per specifici tipi di contenuto e viste:

| Template | File | Descrizione |
|--------|-------|----------|
| **Homepage** | `front-page.html` | Layout della homepage del sito. |
| **Pagina generica** | `page.html` | Layout `content-wide` per le pagine standard di WordPress. |
| **Veicolo singolo** | `single-vehicle.html` | Layout della pagina del singolo annuncio di veicolo. |
| **Archivio veicoli** | `archive-vehicle.html` | Risultati di ricerca e archivio generale dei veicoli. |
| **Pagina account** | `page-account.html` | Contenitore unificato per la bacheca del venditore. |
| **Pagina 404** | `404.html` | Pagina di errore personalizzata per i contenuti non trovati. |
| **Archivio generico** | `archive.html` | Template di archivio predefinito. |
| **Indice principale** | `index.html` | Template di fallback predefinito di WordPress. |
| **Cerca** | `search.html` | Pagina dei risultati di ricerca di WordPress. |
| **Articolo singolo** | `single.html` | Template standard per gli articoli del blog. |

### Layout dell'archivio veicoli (`archive-vehicle.html`)
```text
┌──────────────────────────────────────────┐
│              [Header Part]               │
├──────────────────────────────────────────┤
│           [Search Hero Pattern]          │
├───────────────────┬──────────────────────┤
│                   │                      │
│   [Filter Block]  │    [Results Grid]    │
│   (Collapsible on │    (3-column card)   │
│    Mobile)        │                      │
│                   │                      │
├───────────────────┴──────────────────────┤
│              [Footer Part]               │
└──────────────────────────────────────────┘
```

---

## Pattern di blocchi (`/patterns`) — 31 in totale

I pattern di blocchi sono insiemi di blocchi Gutenberg preconfigurati, registrati nella categoria `rentiva`. La v0.3.0 arriva a 31 pattern:

### Pattern per la homepage

| Pattern | File | Descrizione |
|-------|-------|----------|
| **Hero** | `homepage-hero.php` | Sezione hero della homepage. |
| **Hero di ricerca** | `rentiva-search-hero.php` | Ricerca in evidenza con campi per luogo e date. |
| **Fascia di fiducia** | `homepage-trust-strip.php` | Loghi di marchi affidabili. |
| **Come funziona** | `homepage-how-it-works.php` | Guida all'uso passo passo. |
| **Servizi aggiuntivi** | `homepage-services.php` | Sezione di presentazione dei servizi. |
| **Griglia informativa** | `homepage-info-grid.php` | Griglia di schede informative. |
| **Veicoli in evidenza** | `homepage-featured-vehicles.php` | Sezione vetrina dei veicoli nella homepage. |
| **CTA prenotazione** | `homepage-booking-cta.php` | Invito all'azione per la prenotazione. |
| **Testimonianze** | `homepage-testimonials.php` | Sezione delle recensioni dei clienti. |

### Pattern per le pagine

| Pattern | File | Descrizione |
|-------|-------|----------|
| **Chi siamo** | `rentiva-about-page.php` | Contenuto della pagina Chi siamo. |
| **Contatto** | `rentiva-contact-page.php` | Modulo della pagina dei contatti. |
| **FAQ** | `rentiva-faq-page.php` | Domande frequenti. |
| **Privacy** | `rentiva-privacy-page.php` | Informativa sulla privacy. |
| **Termini** | `rentiva-terms-page.php` | Termini di utilizzo. |
| **Candidatura venditore** | `rentiva-vendor-apply-page.php` | Pagina di candidatura per i venditori. |

### Pattern di componenti

| Pattern | File | Descrizione |
|-------|-------|----------|
| **Contenitore account** | `rentiva-account-shell.php` | Contenitore principale della bacheca del venditore. |
| **Dettagli del veicolo** | `rentiva-vehicle-details.php` | Griglia di informazioni del singolo veicolo. |
| **Griglia veicoli** | `rentiva-vehicles-grid-section.php` | Griglia di schede dei veicoli. |
| **Veicoli in evidenza** | `rentiva-featured-vehicles-section.php` | Sezione dei veicoli in evidenza. |
| **Confronto veicoli** | `rentiva-vehicle-comparison-page.php` | Pagina di confronto dei veicoli. |
| **Recensioni veicolo** | `rentiva-vehicle-reviews.php` | Recensioni con valutazione del veicolo. |
| **Risultati della ricerca** | `rentiva-search-results.php` | Layout dei risultati di ricerca. |
| **Ricerca transfer** | `rentiva-transfer-search.php` / `rentiva-transfer-search-page.php` | Modulo e pagina di ricerca transfer. |
| **Risultati transfer** | `rentiva-transfer-results.php` / `rentiva-transfer-results-page.php` | Layout dei risultati dei transfer. |
| **Marchi** | `rentiva-brands.php` | Sezione dei marchi di veicoli. |
| **CTA principale** | `rentiva-primary-cta.php` | Invito all'azione generico. |
| **CTA prenotazione** | `rentiva-booking-cta.php` | Invito all'azione per la prenotazione. |
| **Team di fiducia** | `rentiva-trusted-teams.php` | Partner commerciali affidabili. |
| **Contenuto 404** | `404-content.php` | Contenuto della pagina 404. |

---

## Implementazione del design responsive

Il tema utilizza un approccio di "tipografia e spaziatura fluide":

```json
/* theme.json - Fluid Header font size example */
"fontSizes": [
  {
    "slug": "xx-large",
    "size": "clamp(2rem, 4vw, 3rem)",
    "name": "XX Large"
  }
]
```

**Sistema a griglia mobile-first**:
- Tutti i pattern sono progettati con **CSS Grid** o **Flexbox**.
- Il pattern della griglia dei risultati utilizza `repeat(auto-fill, minmax(300px, 1fr))` per l'adattamento automatico delle colonne.

---

## Come personalizzare i template

Poiché si tratta di un tema FSE, i template possono essere sovrascritti nell'Editor del sito di WordPress:
1. Vai su **Aspetto → Editor → Template**.
2. Seleziona il template (ad es. `Single Vehicle`).
3. Aggiungi, rimuovi o riordina i blocchi secondo le tue esigenze.
4. **Pubblica**: le modifiche vengono salvate nel database, lasciando intatti i file del tema.

### Sovrascrittura tramite tema child (facoltativo)
Se preferisci una personalizzazione basata sui file, puoi creare un tema child e inserire i tuoi template HTML nella stessa struttura di cartelle.

---

## Registro delle modifiche
| Data | Versione | Nota |
|-------|-------|-----|
| 23.04.2026 | v0.3.0 | Traduzione in inglese applicata alle sezioni in turco. |
| 27.03.2026 | v0.3.0 | Aggiornato l'elenco completo di template (10) e pattern (31). |
| 09.03.2026 | 1.0.0-docs | Creata la documentazione di template e pattern. |

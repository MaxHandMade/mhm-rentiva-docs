---
id: financial-image-backlog
title: "Backlog delle immagini finanziarie (risorse)"
sidebar_label: "Backlog immagini finanziarie"
sidebar_position: 10
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina tiene traccia dello stato attuale di diagrammi, disegni tecnici e risorse multimediali utilizzati nella documentazione finanziaria.
:::

# 🖼️ Backlog delle immagini finanziarie

Il sistema di documentazione ora utilizza **diagrammi Mermaid dinamici** e icone **SVG statiche** con un approccio ibrido. L'elenco seguente mostra quale pagina tecnica si basa su quale risorsa visiva.

## 📊 Inventario di diagrammi e immagini

| Codice | Percorso file / Tipo | Stato | Pagina di riferimento |
| :--- | :--- | :--- | :--- |
| **FIN-MERMAID-OVERVIEW** | `Mermaid Code` | ✅ Aggiornato | Panoramica finanziaria |
| **FIN-IMG-LEDGER-001** | `ledger-001.svg` | 🔄 In attesa di revisione | Modello del registro contabile |
| **FIN-MERMAID-POLICY** | `Mermaid Code` | ✅ Aggiornato | Commissioni e policy |
| **FIN-MERMAID-GOV** | `Mermaid Code` | ✅ Aggiornato | Controlli di governance |
| **FIN-IMG-ANALYTICS-001** | `analytics-001.svg`| ✅ Aggiornato | Metriche di analisi |
| **FIN-IMG-DB-001** | `db-001.svg` | ⚠️ Mancante (V4.21) | Architettura del database |
| **FIN-MERMAID-SIG** | `Mermaid Code` | ✅ Aggiornato | Crittografia e integrità dell'audit |

---

## 🛠️ Standard visivi

1. **Uso di Mermaid:** per i flussi architetturali e i diagrammi di sequenza va sempre preferito Mermaid. In questo modo i diagrammi possono essere aggiornati facilmente ogni volta che si aggiorna la documentazione.
2. **Formato SVG:** i file SVG in `/static/img/docs/financial/` vengono utilizzati per schemi fissi e relazioni tra tabelle.
3. **Convenzione di denominazione:** segui rigorosamente il formato `fin-fin-img-{category}-{index}.svg`.

---

## 📅 Aggiunte previste (TODO)

- [ ] **Mappa del percorso di pagamento al venditore:** diagramma di sequenza che mostra il percorso di una richiesta di pagamento al venditore dall'utente finale alla banca.
- [ ] **Visualizzatore della catena di hash crittografici:** illustrazione tecnica che mostra come si collega la catena SHA-256.
- [ ] **Diagramma del flusso fiscale:** diagramma di distribuzione delle voci fiscali (IVA, ritenuta d'acconto) nel registro contabile.

## Riepilogo della sezione
- Il backlog delle immagini è la checklist centrale per le risorse dinamiche e statiche.
- Tutti i diagrammi Mermaid aggiunti di recente devono essere registrati in questo elenco.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Backlog delle immagini modernizzato per riflettere la migrazione a Mermaid e la nuova struttura delle risorse. |
| 26.02.2026 | 4.21.0-docs | Pagina normalizzata secondo lo standard a modello unico. |

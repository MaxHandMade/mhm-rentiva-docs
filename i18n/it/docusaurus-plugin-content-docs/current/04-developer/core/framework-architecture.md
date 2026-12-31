---
id: framework-architecture
title: "Architettura del framework di noleggio (Leasing Framework)"
sidebar_label: "Architettura e personalizzazione"
sidebar_position: 2
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
Questa pagina spiega come MHM Rentiva gestisce il proprio modello di beni a noleggio, le differenze tecniche tra la versione Lite e la versione Pro e il sistema flessibile di attributi.
:::

# 🏗️ Architettura del framework di noleggio

MHM Rentiva non è solo un plugin per il noleggio di veicoli: è un **framework di noleggio** flessibile che può essere personalizzato per auto, biciclette, barche o beni a noleggio simili.

## 🛠️ Architettura modulare (Lite vs Pro)

La versione Lite non ha alcun livello di licenza. La vecchia classe `MHMRentiva\Admin\Licensing\Mode` è stata rimossa da Lite nella versione 5.2.0 e, con essa, ogni limite di capacità: Lite **non ha limiti su veicoli, prenotazioni, clienti, gallerie o servizi aggiuntivi**.

La gestione delle licenze si trova solo nell'add-on MHM Rentiva Pro. Pro verifica il proprio controllo, `MHMRentiva\Pro\Edition`, prima di registrare ciascuno dei suoi moduli.

### 📊 Funzionalità della licenza Pro
| Modulo Pro | Controllo |
| :--- | :--- |
| Marketplace dei venditori, pagamenti ai venditori, report dei venditori, ciclo di vita degli annunci | `Edition::canUseVendorMarketplace()` (funzionalità di licenza `vendor_marketplace`) |
| Messaggi | `Edition::canUseMessages()` (`messaging`) |
| Report | `Edition::canUseAdvancedReports()` (`advanced_reports`) |
| Esportazione estesa (CSV e JSON) | `Edition::canUseExport()` (`export`) |
| Strumenti GDPR | `Edition::canUseGdpr()` (`gdpr_tools`) |
| Transfer VIP | `Edition::isPro()` (qualsiasi licenza attiva) |

Il server delle licenze rilascia anche `full_rest_api` e `custom_emails`, ma nessun codice li legge: non sbloccano nulla.

---

## 🧬 Separazione tra campi principali e attributi

La piattaforma suddivide i dati in due gruppi principali in base alla priorità operativa:

### 1. Campi principali (Core)
:::danger Non possono essere eliminati / disattivati
Questi campi sono obbligatori per il motore di calcolo dei prezzi, di prenotazione e di fatturazione del sistema.
:::
- **Prezzi:** prezzo base giornaliero e aliquote fiscali.
- **Disponibilità:** controllo delle disponibilità basato sul calendario.
- **Identità del bene:** targa, numero di serie o ID univoco.

### 2. Campi attributo
:::tip Personalizzabili
Campi che possono essere aggiunti o rimossi completamente in base al modello di business.
:::
- **Dettagli del bene:** tipo di carburante, cambio, numero di posti.
- **Parametri aggiuntivi:** campi gestiti tramite `MHMRentiva\Core\Attribute\AllowlistRegistry` e utilizzabili come parametri negli shortcode.

---

## 🧩 Flessibilità dei moduli (Clean Slate)

Il plugin adotta una politica **"Clean Slate"**. Questo ti permette di semplificare l'interfaccia disattivando le funzionalità che non ti servono:

- **Impostazioni del plugin:** i campi non utilizzati possono essere nascosti dalle schede in `MHM Rentiva > Settings`.
- **Pipeline dell'interfaccia:** quando un campo viene nascosto, viene rimosso automaticamente sia dai moduli di amministrazione del backend sia dalla tabella delle specifiche del frontend.

## Riepilogo della sezione
- Il sistema applica i limiti tramite la classe `Mode`.
- **Pro** rimuove tutti i limiti tecnici, consentendo una scalabilità illimitata.
- L'architettura si adatta a modelli di noleggio che vanno oltre i veicoli (modificando gli attributi tecnici).

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 09.11.2026 | 6.3.1 | Correzione: è stata rimossa la tabella delle capacità di Lite (3 veicoli, 50 prenotazioni…); quei limiti e la classe `Mode` sono stati eliminati da Lite nella versione 5.2.0. Al loro posto sono elencati i controlli `Edition` di Pro e le relative funzionalità di licenza. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione in inglese. |
| 19.03.2026 | 4.21.2 | Pagina aggiornata con i limiti Lite/Pro e i dettagli attuali dell'architettura. |

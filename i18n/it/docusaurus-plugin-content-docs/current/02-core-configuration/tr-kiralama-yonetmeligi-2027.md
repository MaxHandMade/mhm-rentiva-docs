---
id: tr-rental-regulation-2027
title: "Regolamento turco sul noleggio di veicoli (2027) e MHM Rentiva"
sidebar_label: "Regolamento turco 2027"
sidebar_position: 17
slug: /core-configuration/tr-rental-regulation-2027
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::caution Esclusione di responsabilità
MHM Rentiva è un software. Questi strumenti forniscono campi, impostazioni e documenti per i tuoi obblighi ai sensi del "Motorlu Kara Taşıtlarının Kiralanması Hakkında Yönetmelik" turco (Regolamento sul noleggio di veicoli terrestri a motore, Gazzetta Ufficiale 33341, in vigore dall'1/1/2027). Gli obblighi restano a tuo carico. MHM Rentiva non garantisce la conformità legale e non fornisce consulenza legale. I modelli e i testi di esempio sono un punto di partenza; falli verificare dal tuo avvocato.
:::

Cosa registra MHM Rentiva 6.6.0 per le attività di noleggio turche. Tutto è disattivato o vuoto per impostazione predefinita; l'aggiornamento non cambia nulla finché non lo attivi.

- **Dati dell'attività** (Impostazioni > Gestione prenotazioni): ragione sociale, indirizzo, numero fiscale e numero di iscrizione al registro delle imprese, contatti; i documenti della prenotazione identificano l'attività con questi dati.
- **Avviso di pagamento anticipato (kapora):** testo o casella di spunta facoltativi prima della conferma dell'ordine; ogni visualizzazione viene salvata con la prenotazione.
- **Sigillo del contratto:** il testo del contratto accettato dal cliente viene sigillato con un'impronta digitale; una copia viene inviata via e-mail o consegnata stampata; le modifiche successive vengono aggiunte come addendum.
- **Verbali di consegna e riconsegna:** emessi dalla schermata della prenotazione, via e-mail o stampati; le correzioni aprono una nuova versione.
- **Blocco di conservazione:** con un periodo di conservazione superiore a 0 anni, le prenotazioni documentate o pagate vengono conservate integralmente fino alla fine del periodo impostato. Un amministratore può rimuovere il blocco indicando un motivo che viene registrato.
- **Veicoli dei venditori Pro:** i documenti indicano il sito come "Aracı platform" (Piattaforma intermediaria) e riportano il venditore come "Araç sahibi" (Proprietario del veicolo) (dichiarazione del venditore stesso, non verificata).
- **Profilo paese Türkiye (componente aggiuntivo gratuito separato, MHM Türkiye Rental Pack):** aggiunge una scheda Türkiye con i dati del certificato e del registro per i documenti, confronta sei impostazioni con i valori suggeriti e applica solo quelle che selezioni, ed elenca i dati mancanti nei verbali di consegna e riconsegna senza bloccarli. Richiede MHM Rentiva 6.6.0 o successiva. Scaricalo dalla sua [pagina delle release su GitHub](https://github.com/MaxHandMade/mhm-turkiye-rental-pack/releases/latest).
- Non inclusi: un'opzione di firma autografa e i numeri di patente del conducente.

Come lavorare con questi documenti nella schermata della prenotazione: [Documenti di noleggio](../03-features-usage/rental-documents.md).

La guida completa è disponibile in turco: [Türkçe rehber](https://maxhandmade.github.io/mhm-rentiva-docs/tr/docs/core-configuration/tr-rental-regulation-2027).

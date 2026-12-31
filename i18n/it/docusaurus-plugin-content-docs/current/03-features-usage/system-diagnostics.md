---
id: system-diagnostics-usage
title: "Stato del sistema e test delle impostazioni"
sidebar_label: "Stato del sistema"
sidebar_position: 18
slug: /features-usage/system-diagnostics
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Stato del sistema e test delle impostazioni ti permette di verificare che tutti i componenti del plugin (gateway di pagamento, email, cron job, inventario dei veicoli) funzionino correttamente. Puoi accedervi dalla scheda **MHM Rentiva > Impostazioni > Settings Test**.

Ti consigliamo di eseguire periodicamente questi test per mantenere la tua attività sempre operativa senza intoppi.

---

## Test per categoria

Il sistema di diagnostica analizza la tua attività secondo le seguenti voci:

- **Invio delle email:** verifica se le notifiche arrivano ai clienti.
- **Permessi di scrittura delle directory:** controlla i permessi delle cartelle per le immagini dei veicoli e i report generati.
- **Link alle pagine critiche:** verifica che le pagine di ricerca, prenotazione e pagamento siano attive.
- **Stato di WP Cron:** controlla che le attività pianificate (promemoria, calcolo dei pagamenti ai venditori) siano messe in coda correttamente.

---

### 🖼️ IMMAGINE: REPORT DI DIAGNOSTICA DEL SISTEMA
*(Pagina di test delle impostazioni e notifiche di successo/errore)*

---

## Risoluzione degli errori e azioni

Quando un test non va a buon fine, il sistema offre le seguenti soluzioni:
- **Correzione con un clic:** se il problema è semplice, come una pagina mancante, crea la pagina automaticamente.
- **Log dettagliato:** mostra i dettagli tecnici dell'errore (ad es. errore del server 500) per semplificare la richiesta di assistenza.
- **Nuova scansione:** dopo aver risolto il problema, esegui di nuovo il test per verificarne lo stato.

---

### Riepilogo della sezione
- **Affidabilità operativa:** evita la perdita di clienti causata da configurazioni errate.
- **Diagnosi rapida:** stabilisci in pochi secondi se un problema dipende dal server o dalla configurazione.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 19.03.2026 | 4.21.2 | Creata la guida all'uso di Stato del sistema e test delle impostazioni. |

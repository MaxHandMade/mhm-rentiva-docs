---
id: settings-test
title: "Test delle impostazioni (test diagnostico)"
sidebar_label: "Test impostazioni"
sidebar_position: 16
slug: /core-configuration/settings-test
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La scheda Test delle impostazioni è uno strumento diagnostico che verifica automaticamente se tutte le parti del plugin (database, email, file system, integrazione con WooCommerce, ecc.) sono configurate correttamente. Puoi accedervi da **MHM Rentiva > Impostazioni > Test delle impostazioni**.

Ti garantisce che il sistema soddisfi tutti i requisiti dopo l'installazione del plugin o dopo modifiche al server.

---

## 🩺 Categorie di test complete

Il sistema esegue una scansione approfondita nelle seguenti aree principali:

- **Infrastruttura email:** connessione SMTP, nome del mittente delle email, disponibilità dei template e recapitabilità del messaggio di prova.
- **Permessi del file system:** verifica che i file CSS, JS e di log possano essere scritti nelle directory previste (ad es. `/uploads/mhm-rentiva/`).
- **Configurazione della sicurezza:** validità delle chiavi di autenticazione e attivazione dei meccanismi di restrizione IP e della protezione dagli attacchi brute force.
- **Integrazione con WooCommerce:** verifica che metodi di pagamento, regole fiscali e sincronizzazione dei prodotti siano pienamente compatibili con il plugin.
- **Stato interno del sistema:** idoneità della modalità SQL per le prestazioni, versione di PHP e correttezza delle impostazioni principali di WordPress (fuso orario, ecc.).

---

### 🛡️ Risultati del report diagnostico

Il significato di ciascuna riga nella schermata del report:

| Icona | Stato | Descrizione |
| :---: | :--- | :--- |
| ✅ | **SUPERATO** | Il componente di sistema interessato soddisfa tutti i requisiti e funziona senza problemi. |
| ❌ | **NON RIUSCITO** | Un errore di configurazione critico (ad es. permesso di scrittura dei file mancante). Deve essere corretto. |
| ⚠️ | **AVVISO** | Il sistema è operativo, ma è consigliato un miglioramento delle prestazioni o della configurazione. |

---

### 🖼️ IMMAGINE: REPORT DEL TEST DELLE IMPOSTAZIONI
*(Impostazioni > scheda Test delle impostazioni — elenco dei risultati diagnostici e schermata di riepilogo del report)*

---

### Riepilogo della sezione
- Esegui questo test dopo ogni modifica della configurazione per una **risoluzione rapida dei problemi**.
- Condividi i risultati di questa pagina con il nostro team prima delle **richieste di assistenza** per velocizzare la diagnosi.
- Esegui un'**installazione sicura** per evitare che i tuoi clienti incontrino errori durante il processo di prenotazione.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Creata la documentazione del Test delle impostazioni (diagnostica) come pagina autonoma. |

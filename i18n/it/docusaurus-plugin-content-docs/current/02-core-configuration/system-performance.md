---
id: system-performance
title: "Impostazioni di sistema e prestazioni"
sidebar_label: "Sistema e prestazioni"
sidebar_position: 11
slug: /core-configuration/system-performance
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La velocità (cache) e la sicurezza (WAF — Web Application Firewall) del plugin vengono gestite da questo pannello centrale. Configura tutte le ottimizzazioni di protezione e velocità dalla scheda **MHM Rentiva > Impostazioni > Sistema e prestazioni**.

---

## ⚡ Sistema e prestazioni (cache)

MHM Rentiva utilizza un livello avanzato di cache degli oggetti per ridurre il carico sul database.

- **Abilita la cache degli oggetti:** quando è attiva, le query al database vengono memorizzate in memoria, aumentando notevolmente la velocità di caricamento delle pagine.
- **Durate TTL della cache:**
    - **Predefinita:** durata di conservazione dei dati generali (ore).
    - **Elenchi:** durata della cache per gli elenchi di veicoli e prenotazioni (minuti).
    - **Report e grafici:** frequenza con cui vengono aggiornate le statistiche (minuti).
- **Limite meta query:** numero massimo di meta query per richiesta. Mantenere questo valore basso rende il sistema più leggero.

---

### 🖼️ IMMAGINE: IMPOSTAZIONI DI SISTEMA E PRESTAZIONI
*(Scheda Impostazioni > Sistema e prestazioni, impostazioni della cache e del TTL)*

---

## 🛡️ Controllo IP e firewall

Applica restrizioni basate su IP e su paese per tenere lontani dal tuo sistema utenti malintenzionati e bot di spam.

- **Whitelist:** aggiungi qui gli indirizzi IP del tuo ufficio o del team di gestione per assicurarti che non vengano mai bloccati.
- **Blacklist:** blocca in modo permanente gli IP malevoli noti.
- **Restrizione per paese:** aggiungi all'elenco consentito solo i paesi che servi (ad es. TR, DE) e blocca il resto del mondo con un solo clic.

---

## 🔓 Regole di sicurezza avanzate

Regole di protezione integrate contro i tipi di attacco più comuni che il sistema può subire:

- **Protezione brute-force:** blocca temporaneamente gli account in caso di ripetuti tentativi con password errata.
- **Protezione da SQL injection e XSS:** sanifica i dati provenienti dai moduli per garantire la sicurezza del database.
- **Protezione CSRF:** blocca le richieste contraffatte e la manipolazione dei moduli.

---

### 🖼️ IMMAGINE: PANNELLO SICUREZZA E FIREWALL
*(Scheda Impostazioni — interfaccia di restrizione IP e regole di sicurezza)*

---

## 🚥 Limiti di traffico e controllo delle richieste (Limitazione delle richieste)

Imposta limiti per IP e per minuto per evitare l'abuso delle risorse di sistema.

| Tipo di limite | Descrizione |
| :--- | :--- |
| **Limite globale di richieste** | Limite totale di chiamate che un utente può effettuare alle funzioni del plugin. |
| **Richiesta di prenotazione** | Quanti nuovi tentativi di prenotazione possono essere effettuati da un IP al minuto? |
| **Richiesta di pagamento** | Limita i tentativi sul gateway di pagamento per prevenire transazioni fraudolente. |

---

## 🩺 Manutenzione e stato del sistema

Visualizza in tempo reale le informazioni principali del tuo server dalla sezione **"Stato del sistema"** in fondo alla pagina:
- Versioni di PHP / WordPress
- Tipo di server (Apache, Nginx, ecc.)
- **Modalità SQL:** verifica se stai utilizzando la modalità `High Performance` per prestazioni ottimali.

### Riepilogo della sezione
- La **cache degli oggetti** aumenta la velocità e riduce il carico sul database.
- La **Limitazione delle richieste** blocca gli attacchi dei bot e i tentativi di brute-force.
- Le **regole WAF** forniscono uno scudo di sicurezza a livello software.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Creata la guida a sistema, prestazioni e sicurezza (WAF). |

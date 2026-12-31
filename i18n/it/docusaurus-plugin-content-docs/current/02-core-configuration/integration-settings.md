---
id: integration-settings
title: "Impostazioni di integrazione (REST API)"
sidebar_label: "Impostazioni di integrazione"
sidebar_position: 13
slug: /core-configuration/integration-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La scheda Impostazioni di integrazione è la sezione in cui gestisci l'infrastruttura REST API che consente a MHM Rentiva di comunicare con applicazioni esterne (app mobili, siti web di terze parti, ecc.). Puoi accedervi da **MHM Rentiva > Impostazioni > Impostazioni di integrazione**.

---

## ⚡ Configurazione REST API

Parametri API essenziali per mantenere le prestazioni e la sicurezza del sistema:

### 1. Limitazione delle richieste
- **Limitazione delle richieste API:** limita la frequenza delle richieste per prevenire usi malevoli.
- **Limite richieste autenticate:** numero massimo di richieste al minuto per gli utenti autenticati (es. 60).
- **Limite di richieste pubbliche:** numero massimo di richieste al minuto per i visitatori anonimi (es. 10).

### 2. Impostazioni token
- **Scadenza token (ore):** il periodo di validità delle chiavi API emesse (es. 24 ore).
- **Aggiornamento token:** consente di sostituire i token vecchi con token nuovi, mantenendo la continuità della sessione.

### 3. Impostazioni di sicurezza
- **Richiedi HTTPS:** impone la crittografia SSL per tutte le comunicazioni API.
- **Filtro User-Agent:** blocca bot e strumenti di scraping come `curl` e `wget`.
- **Whitelist IP:** limita l'accesso solo a specifici indirizzi IP (elenco separato da virgole).

### 4. Cache API
- Memorizza le risposte API per un periodo definito (in secondi) per ridurre il carico sul database.

---

## 🔑 Token di accesso API sicuri

Qui puoi creare chiavi di accesso personalizzate per consentire ad applicazioni esterne di accedere ai tuoi dati:

- **Client ID:** un nome che identifica l'applicazione a cui è destinata la chiave (es. "App Android").
- **Livello di autorizzazione:**
    - **READ:** può solo elencare i dati.
    - **WRITE:** può creare o aggiornare prenotazioni.
    - **ADMIN:** accesso completo.

---

### 🖼️ IMMAGINE: PANNELLO DI GESTIONE API
*(Scheda Impostazioni > Impostazioni di integrazione, area di limitazione delle richieste e gestione delle chiavi API)*

---

## 📚 Riferimento endpoint per sviluppatori

Questa sezione elenca tutti gli endpoint API offerti dal plugin. Per ogni endpoint vengono fornite le seguenti informazioni:

- **Metodo:** GET, POST, ecc.
- **Endpoint:** indirizzo API (es. `mhm-rentiva/v1/vehicles`).
- **Namespace:** predefinito `mhm-rentiva/v1`.

:::note Diagnostica avanzata
Durante lo sviluppo, attiva "Registrazione errori" per tracciare in dettaglio gli errori API. Per motivi di sicurezza, mantienila disattivata sui siti in produzione.
:::

---

### Riepilogo della sezione
- Usa **Sicurezza API** per proteggere i tuoi dati da accessi esterni non autorizzati.
- Usa i **Token di accesso** per collegare le tue applicazioni mobili al plugin.
- Usa l'**Elenco endpoint** come riferimento tecnico pronto all'uso per i tuoi sviluppatori.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Creata la documentazione delle Impostazioni di integrazione (REST API) con tutti i dettagli su sicurezza e gestione delle chiavi. |

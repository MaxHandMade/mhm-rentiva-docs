---
id: api-key-manager
title: "Gestione delle chiavi API (API Key Manager)"
sidebar_label: "API Key Manager"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Scopo
`APIKeyManager` è il centro di gestione delle chiavi che consente a MHM Rentiva di comunicare in modo sicuro con il mondo esterno. Questa pagina illustra il ciclo di vita delle chiavi e gli standard di sicurezza che le regolano.
:::

# 🔑 Gestione delle chiavi API

Le chiavi API sono identità digitali che permettono a software di terze parti (app mobili, sistemi ERP, software di contabilità, ecc.) di accedere ai dati di MHM Rentiva.

---

## 🏗️ 1. Ruolo e architettura del componente

La classe `APIKeyManager` lavora in coordinamento con `AuthHelper` per svolgere i seguenti compiti:
- **Unicità:** garantisce che ogni chiave sia unica in tutto il sistema.
- **Assegnazione dei permessi:** assegna alle chiavi i permessi `read_only` o `read_write`.
- **Monitoraggio:** registra tramite `AdvancedLogger` quale chiave è stata usata, quando e da quale IP.

---

## 🔄 2. Ciclo di vita delle chiavi

### Generazione
- Le chiavi vengono generate a partire da stringhe casuali crittograficamente sicure (`wp_generate_password`).
- Nel database viene salvata la versione hash della chiave generata.

### Attivazione e utilizzo
- Una chiave diventa attiva nel momento in cui viene generata.
- Viene inviata tramite l'header `X-Rentiva-API-Key` durante le richieste.

### Rotazione
- **Policy di sicurezza:** si consiglia di ruotare le chiavi ogni 90 giorni.
- **Periodo di tolleranza:** quando viene generata una nuova chiave, quella precedente può continuare a funzionare per 24 ore "fino all'invalidazione" (a seconda della configurazione).

---

## 🛡️ 3. Regole di sicurezza e privacy

- **Divieto di logging:** il valore in chiaro delle chiavi API non deve mai essere scritto nei file di log (`debug.log`).
- **Sicurezza del database:** le chiavi vengono salvate nel database con hash `MD5` o `SHA-256` (secondo gli standard di WP).
- **Restrizione IP:** è possibile limitare specifiche chiavi API in modo che accettino richieste solo da indirizzi IP definiti.

---

## 🛠️ 4. Raccomandazioni operative

1. **Separazione degli ambienti:** usa sempre chiavi diverse per gli ambienti di staging e di produzione.
2. **Privilegio minimo:** se un'integrazione legge soltanto i dati, non assegnarle mai il permesso `read_write`.
3. **Revoca immediata:** in caso di sospetta fuga di dati, la chiave interessata deve essere revocata con un solo clic dal pannello di amministrazione.

## Riepilogo della sezione
- `APIKeyManager` è il cuore di tutta la sicurezza REST.
- Le chiavi non vengono mai salvate né condivise in chiaro.
- La rotazione periodica e la restrizione IP sono considerate best practice.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti dettagli su ciclo di vita delle chiavi, periodo di tolleranza e restrizione IP. |

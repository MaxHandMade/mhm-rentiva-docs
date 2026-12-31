---
id: vehicle-settings
title: "Impostazioni veicoli"
sidebar_label: "Impostazioni veicoli"
sidebar_position: 6
slug: /core-configuration/vehicle-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La pagina Impostazioni veicoli è il centro di controllo in cui definisci sia la struttura dei dati (cambio, tipo di carburante, numero di targa, ecc.) sia il formato di presentazione dei veicoli della tua flotta. Si gestisce tramite due schede principali dal menu **MHM Rentiva > Impostazioni veicoli**.

---

## 1. Definizioni dei campi

In questa scheda stabilisci quali campi dati sono attivi per ogni scheda veicolo e pagina di dettaglio, e quali sono obbligatori.

### 🏠 Dettagli del veicolo
Gestisci i dati tecnici mostrati nelle schede dei veicoli e nelle pagine di dettaglio:
- **Dettagli di base:** Prezzo giornaliero, Targa, Modello, Anno del modello, Marca, Acconto e Stato di disponibilità.
- **Caratteristiche e dettagli personalizzati:** Chilometraggio, Numero di posti, Tipo di cambio, Cilindrata, Colore, Numero di porte e Tipo di carburante.

### ⚙️ Caratteristiche del veicolo
Seleziona le dotazioni di comfort di cui sono dotati i veicoli (Aria condizionata, ABS, Servosterzo, Bluetooth, ecc.) e aggiungi caratteristiche personalizzate.

### 🎒 Equipaggiamento del veicolo
Gestisci gli accessori fisici disponibili nel veicolo (Ruota di scorta, Kit di pronto soccorso, Dispositivo di localizzazione GPS, ecc.).

### ➕ Aggiunta di campi personalizzati
Vuoi aggiungere un campo non predefinito nel sistema? Digita l'etichetta desiderata nella casella "Nome del dettaglio personalizzato", seleziona il tipo di dato (Testo, Numero, ecc.) e crea i tuoi campi tecnici.

---

### 🖼️ IMMAGINE: DEFINIZIONI DEI CAMPI DEL VEICOLO
*(Screenshot della scheda MHM Rentiva > Impostazioni veicoli > Definizioni dei campi)*

---

## 2. Opzioni di visualizzazione

Questa scheda controlla il layout e la visibilità dei campi che hai definito nell'interfaccia frontend (rivolta agli utenti).

### 🔄 Elementi visibili della scheda e ordinamento
- **Trascina e rilascia:** stabilisci quali informazioni compaiono per prime nelle schede dei veicoli (pagina dell'elenco) trascinando e rilasciando gli elementi.
- **Nascondi:** rimuovi gli elementi che non desideri dall'elenco "Elementi visibili" facendo clic sul pulsante `x` accanto a essi.

### 🌟 Caratteristiche in evidenza
Nelle pagine di dettaglio dei veicoli, indipendentemente dalla tabella delle specifiche tecniche, gestisci l'ordine e la presenza delle caratteristiche evidenziate in alto (campi con icone in evidenza).

### 📊 Impostazioni della tabella di confronto
Quando un utente utilizza la funzione di confronto dei veicoli, seleziona singolarmente quali dettagli, caratteristiche o equipaggiamenti vengono confrontati nella tabella.

---

### 🖼️ IMMAGINE: IMPOSTAZIONI DI VISUALIZZAZIONE E ORDINAMENTO
*(Screenshot della scheda MHM Rentiva > Impostazioni veicoli > Opzioni di visualizzazione)*

---

## 💡 Note tecniche e consigli

:::important Sicurezza dei dati
Se disattivi un campo in "Definizioni dei campi", i dati inseriti in precedenza per quel campo **non vengono eliminati**: vengono semplicemente nascosti agli utenti. I dati ricompaiono quando riattivi il campo.
:::

- **Ordinamento:** l'ordinamento tramite trascinamento si applica alle tabelle dei veicoli, alle viste elenco e agli elenchi nella pagina "Il mio account".
- **Icone:** il sistema assegna automaticamente icone appropriate alle caratteristiche e agli equipaggiamenti standard.

### Riepilogo della sezione
- **Definizioni dei campi:** determina quali dati vengono raccolti.
- **Opzioni di visualizzazione:** determina come e in quale ordine vengono presentati i dati.
- **Campi personalizzati:** consente di aggiungere un numero illimitato di dettagli tecnici.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunte in dettaglio le definizioni dei campi e le opzioni di visualizzazione. |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |

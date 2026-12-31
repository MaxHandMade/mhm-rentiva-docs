---
id: vehicle-settings-usage
title: "Impostazioni globali dei veicoli"
sidebar_label: "Impostazioni veicoli"
sidebar_position: 5
slug: /features-usage/vehicle-settings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Le impostazioni globali dei veicoli ti permettono di gestire i comportamenti comuni di tutti i veicoli presenti nel sistema, i campi dati visualizzati e gli elenchi delle dotazioni. Puoi accedervi da **MHM Rentiva > Impostazioni veicoli**.

---

## Definizioni dei campi

Questa scheda è il punto di gestione centrale di tutti i campi dati che costituiscono l'identità tecnica di un veicolo.

### 1. Dettagli del veicolo
Usa il pulsante "Modifica nomi" per localizzare o rinominare i campi predefiniti come **Prezzo giornaliero, Anno del modello, Targa, Marca, Modello, Acconto**.
- **Aggiungi dettaglio personalizzato:** aggiungi nuovi campi dati in formato Testo o Numero oltre ai campi standard (ad es. "Registro danni", "Tipo di assicurazione").

### 2. Caratteristiche del veicolo
Dotazioni di comfort e sicurezza come aria condizionata, ABS e Bluetooth. Aggiungi nuove dotazioni al tuo elenco dal campo "Nome della caratteristica personalizzata".

### 3. Dotazioni del veicolo
Qui si definiscono le dotazioni fisiche come la ruota di scorta e il kit di pronto soccorso.

---

## Opzioni di visualizzazione

Da questa scheda puoi controllare dove e come i campi che hai definito vengono mostrati nel frontend.

### Elementi visibili nella scheda (Trascina e rilascia)
Stabilisci, tramite trascinamento, quali dati tecnici vengono mostrati nelle schede dell'elenco veicoli (Griglia/Elenco) nei risultati di ricerca.
- **Ordinamento:** trascina gli elementi verso l'alto o verso il basso per cambiare l'ordine di priorità (ad es. prima Tipo di carburante, poi Cambio).
- **Nascondere:** rilascia un elemento nella colonna di destra (Elementi disponibili) per disattivarlo e nasconderlo dalla scheda.

### Specifiche in evidenza nei dettagli del veicolo
Nella parte superiore della pagina del veicolo, seleziona le 4–5 specifiche più importanti (ad es. Numero di posti, Cambio, Aria condizionata) che vuoi che il cliente veda a colpo d'occhio.

### Impostazioni della tabella di confronto dei veicoli
Quando i clienti confrontano più veicoli, usa l'elenco di caselle di controllo per scegliere quali Dettagli, Caratteristiche e Dotazioni compaiono nella tabella di confronto.
- **Azioni di gruppo:** usa "Seleziona tutto" per includere tutte le dotazioni nella tabella di confronto.

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>IMMAGINE: OPZIONI DI VISUALIZZAZIONE E IMPOSTAZIONI DELLE SCHEDE</strong><br/>
  <em>mhm-rentiva-display-options-drag-drop</em>
</div>

---

### Riepilogo della sezione
- Struttura il tuo database con **Definizioni dei campi**.
- Ottimizza il design e l'esperienza utente con **Opzioni di visualizzazione**.
- Personalizza le visualizzazioni a elenco senza scrivere codice grazie all'interfaccia **Trascina e rilascia**.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con l'attuale versione del plugin. |
| 19.03.2026 | 4.21.2 | Opzioni di visualizzazione e impostazioni di trascinamento descritte nel dettaglio in base all'interfaccia reale. |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |

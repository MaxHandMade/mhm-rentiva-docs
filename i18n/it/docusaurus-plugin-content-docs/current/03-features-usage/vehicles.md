---
id: vehicles
title: "Gestione dei veicoli"
sidebar_label: "Elenco veicoli"
sidebar_position: 3
slug: /features-usage/vehicles
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

I veicoli sono gli elementi fondamentali del sistema MHM Rentiva. **MHM Rentiva > Veicoli** è la schermata di gestione principale, in cui sono elencati tutti i veicoli della tua flotta, se ne monitorano gli stati e si inseriscono nuovi veicoli.

---

## Elenco veicoli e azioni rapide

L'elenco dei veicoli offre una panoramica generale della tua flotta. Sopra di esso si trovano quattro schede: **Veicoli totali** (con il numero di veicoli prenotati questo mese), **Attivi oggi** (veicoli attualmente presso i clienti), **Occupazione di questo mese** e **Valore prenotazioni questo mese** (confrontato con il mese precedente). Il selettore **Elenco / Schede / Calendario** cambia il modo in cui viene mostrata la flotta.

- **Colonne dell'elenco:** Veicolo (foto, titolo e, sotto, targa, categoria e nome dell'autore), Posizione (solo quando la funzione Posizioni è attiva), Caratteristiche (posti, cambio e carburante), Prezzo/giorno, Questa settimana (una striscia di disponibilità di 7 giorni), Disponibile, Ciclo di vita e In evidenza. In **Questa settimana**, i giorni liberi e quelli prenotati sono disegnati con la stessa dimensione. Sugli schermi larghi (da 1700 px in su) la colonna **Disponibile** si restringe al suo contenuto, lasciando spazio a **Ciclo di vita**.
- **Modifica rapida:** usa l'azione di riga **"Modifica rapida"** per aggiornare targa, prezzo, disponibilità e gli altri campi rapidi senza ricaricare la pagina.
- **Filtri:** filtra i veicoli per categoria, stato di disponibilità, posizione (se attiva) o stato del ciclo di vita (Attivo, In pausa, Scaduto, Ritirato o Archivio).
- **Vista calendario:** i veicoli sono elencati in base al ritiro imminente più vicino (prenotazioni in attesa o confermate, transfer inclusi), dal più vicino, su tutte le pagine; seguono, in ordine di nome, i veicoli senza nulla in programma.
- **Valore prenotazioni:** la scheda "Valore prenotazioni questo mese" somma il prezzo delle prenotazioni confermate, in corso e completate di questo mese. Si tratta dell'importo prenotato, non del denaro incassato, e le prenotazioni annullate o rimborsate non vengono conteggiate.

![Elenco veicoli con schede di riepilogo e chip delle categorie](/img/docs/screens/vehicles-list.webp)

## Etichette di stato ed Esempio

- **Stato:** un veicolo non pubblicato mostra il suo stato accanto al nome nell'elenco, ad esempio **Bozza** o **In attesa**.
- **Esempio:** un veicolo aggiunto come esempio da un pacchetto del tema riporta l'etichetta **Esempio**. Finché sul sito sono presenti degli esempi, un avviso sopra l'elenco indica quanti sono e che i visitatori non possono noleggiarli. Il suo link, **Elimina gli esempi**, apre la schermata di eliminazione: vedi [Veicoli di esempio](./setup-wizard.md#sample-vehicles).

---

## Aggiungere e modificare i veicoli

La schermata di modifica del veicolo ha un link **"← Veicoli"** e il nome del veicolo sotto il titolo della pagina. La colonna principale contiene, dall'alto verso il basso, i box **Galleria del veicolo**, **Dettagli del veicolo** e **Date bloccate**. La colonna laterale contiene **Pubblica**, **In evidenza**, **Categorie veicoli** e **Immagine del veicolo**, seguiti dai box (Pro) **Stato del ciclo di vita**, **Documenti del veicolo** e **Impostazioni transfer (modulo VIP)**. Se trascini i box in un ordine personalizzato, il tuo ordine viene mantenuto.

Quando aggiungi un nuovo veicolo o ne modifichi uno esistente, è consigliabile compilare tutti i campi del box **"Dettagli del veicolo"**. I campi che vi compaiono si impostano in **Impostazioni veicoli** (vedi [Impostazioni veicoli](./vehicle-settings.md)).

Puoi trascinare dettagli, caratteristiche e dotazioni nell'ordine che preferisci; l'ordine viene salvato con **Aggiorna**, separatamente per ciascun veicolo.

### 1. Dati tecnici principali
- **Disponibilità:** indica se il veicolo è attivo o inattivo nel sistema.
- **Posizione:** l'ufficio o la regione del venditore a cui appartiene il veicolo.
- **Prezzo e finanza:** tariffa di noleggio giornaliera e importo dell'acconto.
- **Dati identificativi:** targa, marca, modello e anno del modello.
- **Capacità:** numero di posti e numero di porte.
- **Meccanica:** tipo di cambio (automatico/manuale), tipo di carburante (benzina, diesel, ibrido, elettrico, GPL, metano o idrogeno) e cilindrata.

---

## Caratteristiche e dotazioni

Per ogni veicolo sono disponibili due elenchi di controllo principali, che i clienti possono usare come filtri:

### Caratteristiche del veicolo
Aria condizionata, servosterzo, ABS, airbag, chiusura centralizzata, alzacristalli/specchietti elettrici, fendinebbia, cruise control, Bluetooth, navigatore, tettuccio apribile e sedili riscaldati.

### Dotazioni del veicolo
Ruota di scorta, kit di pronto soccorso, estintore, triangolo di emergenza, telo copriauto, seggiolino per bambini, localizzatore GPS, dashcam e kit di pulizia.

---

## Impostazioni transfer (modulo VIP) (Pro)

> Il box Impostazioni transfer fa parte di **MHM Rentiva Pro**.

Oltre ai noleggi standard, MHM Rentiva Pro supporta le operazioni di transfer VIP. Configura le seguenti impostazioni nel box **Impostazioni transfer (modulo VIP)** nella colonna laterale del veicolo:

- **Tipo di servizio:** solo noleggio, solo transfer o entrambi.
- **Capacità passeggeri:** numero massimo di passeggeri.
- **Limiti bagagli:** capacità massima di bagagli grandi e piccoli (per il calcolo a punti).
- **Moltiplicatore di prezzo:** assegna un moltiplicatore di prezzo specifico per determinati veicoli (ad es. 1,2x per i veicoli VIP).

---

## Gestione della galleria e delle immagini

- **Immagine del veicolo:** la foto principale del profilo mostrata nei risultati di ricerca.
- **Galleria del veicolo:** fino a 50 foto per impostazione predefinita, che mostrano i dettagli interni ed esterni del veicolo. Il box della galleria indica il limite reale (dalla 6.6.0; prima indicava 10).

---

## Documenti del veicolo (v4.23.1)

Il modulo di invio del veicolo (`[rentiva_vehicle_submit]`) contiene due campi per il caricamento di documenti:

### Documento di immatricolazione del veicolo
Il venditore carica il documento di immatricolazione del veicolo tramite il modulo. L'amministratore lo esamina per la verifica.

### Documento assicurativo del veicolo
Aggiunto nella v4.23.1. Questa sezione, che compare subito dopo il documento di immatricolazione, consente di caricare il documento assicurativo del veicolo.

- **Meta key:** `_mhmrentiva_vehicle_insurance_doc`
- **Elaborazione:** gestita dall'handler AJAX `VehicleSubmit.php` e archiviata nella Libreria media di WordPress.
- **Cronologia:** in precedenza questo campo si trovava nel modulo di candidatura del venditore. Nella v4.23.1 è stato spostato nel modulo di invio del veicolo, in modo da poter caricare un documento assicurativo per ogni veicolo.

---

## Date bloccate

Usa il box **Date bloccate** per chiudere un veicolo in date specifiche. Fai clic sui giorni del calendario per chiuderli (su desktop il calendario mostra affiancati questo mese e il successivo; su uno schermo stretto mostra un solo mese); i giorni chiusi sono evidenziati in rosso e un badge mostra **"N giorni bloccati"**. Ogni giorno chiuso è elencato in **Giorni bloccati** con una nota facoltativa (**"Aggiungi una nota... (facoltativa)"**), e **Cancella tutto** riapre tutti i giorni di questo veicolo. Le modifiche vengono salvate con **Aggiorna**.

- **Applica a tutti i veicoli:** sostituisce i giorni chiusi di ogni altro veicolo pubblicato con i giorni chiusi di questo veicolo.
- **Rimuovi da tutti i veicoli:** rimuove da ogni altro veicolo pubblicato solo i giorni chiusi di questo veicolo; gli altri loro giorni chiusi restano.

(Pro) I giorni chiusi dalla penale di cancellazione di un venditore non vengono né copiati né rimossi da questi pulsanti; si sbloccano da soli dopo 30 giorni. Le date che hai chiuso manualmente vengono mantenute.

Entrambi i pulsanti agiscono sull'intera flotta, quindi sono disponibili solo per gli utenti che possono modificare i contenuti altrui (amministratori).

Le note possono contenere qualsiasi carattere, comprese le lettere turche e le virgolette.

### Blocco rapido dal Calendario mensile delle prenotazioni (v4.61.0)

Puoi anche bloccare o riaprire un singolo giorno direttamente dal **Calendario mensile delle prenotazioni**, senza aprire il veicolo in modifica:

- **Fai clic su un giorno libero** per chiuderlo alle nuove prenotazioni.
- **Fai clic su un giorno bloccato** per riaprirlo.

I giorni che hanno già una prenotazione restano invariati: mantengono il popup della prenotazione e non possono essere bloccati in questo modo.

---

## Prezzi per periodo (Pro) {#period-prices}

Con MHM Rentiva Pro 6.9.0 la schermata di modifica del veicolo ha un box **Prezzi per periodo**. Elenca le stagioni e i periodi speciali del [calendario dei prezzi](./pricing-calendar.md). Per ciascuno scegli **Usa la regola generale**, un **Moltiplicatore diverso** o un **Prezzo giornaliero fisso** per questo veicolo, poi salva con **Aggiorna**. Un prezzo fisso viene applicato senza il moltiplicatore del giorno della settimana, e il veicolo deve avere un proprio prezzo giornaliero.

Esempio: un veicolo costa 1.950 al giorno e ha un prezzo fisso estivo di 2.800. Cinque giorni a luglio costano 14.000. Vedi [Pro: giorni minimi e prezzi per periodo per veicolo](./pricing-calendar.md#pro).

---

## Spostare nel cestino e ripristinare un veicolo

Puoi spostare un veicolo nel cestino dall'azione di riga, dall'azione di gruppo o dalla schermata di modifica. Un veicolo che ha ancora prenotazioni imminenti non viene rifiutato: le prenotazioni mantengono il veicolo, ma i clienti non possono più aprirne la pagina. Per questo, quando sposti nel cestino un veicolo di questo tipo, l'elenco Veicoli mostra un avviso con il numero di prenotazioni imminenti, un link a ciascuna prenotazione (le prime cinque, poi "e altre N") e un pulsante **Ripristina veicolo**.

**Ripristina veicolo** (e **Ripristina** nel cestino) riporta il veicolo allo stato che aveva prima di essere spostato nel cestino, quindi un veicolo pubblicato torna pubblicato e la sua pagina torna accessibile.

---

## Ambito amministrativo di AssetManager

Dalla v4.22.0, `AssetManager::enqueue_admin_assets()` viene eseguito solo nelle pagine di amministrazione di MHM Rentiva (protetto da `is_rentiva_admin_page()`). Nella v4.22.1 sono stati aggiunti al controllo anche i post type `mhmrentiva_vehicle`, `mhmrentiva_booking` e `mhmrentiva_addon`. In questo modo le variabili CSS (`css-variables.css`) vengono caricate correttamente e le schede KPI non risultano danneggiate.

---

### Riepilogo della sezione
- I veicoli sono memorizzati come **CPT** (Custom Post Type) e ogni veicolo ha il proprio insieme di meta field.
- Velocizza le operazioni con la **Modifica rapida**.
- Gestisci le capacità di transfer e i moltiplicatori di prezzo con il **modulo VIP**.
- **Date bloccate** ora utilizza un payload JSON per la funzione "Applica a tutti".

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Stato mostrato accanto al nome del veicolo; etichetta e avviso Esempio. |
| 23.12.2026 | 6.7.0 / Pro 6.9.0 | Box **Prezzi per periodo** (Pro). |
| 02.12.2026 | 6.5.1 | La vista calendario elenca i veicoli in base al ritiro imminente più vicino. |
| 14.12.2026 | 6.6.0 | Il box della galleria indica il limite reale di 50 immagini. |
| 01.12.2026 | 6.5.0 | Il calendario Date bloccate mostra due mesi su desktop; note sulle colonne dell'elenco veicoli. |
| 18.11.2026 | 6.4.0 | Documentati le schede e le colonne dell'elenco veicoli, il nuovo layout della schermata di modifica del veicolo, il box Date bloccate e l'avviso del cestino con Ripristina veicolo. |
| 29.06.2026 | 4.61.0 | Documentati la colonna "Aggiunto da" (venditore/operatore) nell'elenco veicoli e il blocco rapido dei giorni dal Calendario mensile delle prenotazioni. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 28.03.2026 | 4.23.1 | Aggiunta la sezione per il caricamento del documento assicurativo del veicolo. Selezione della città convertita in SelectWoo. |
| 27.03.2026 | 4.23.0 | Documentati la correzione di "Applica a tutti" in Date bloccate e il controllo amministrativo di AssetManager. |
| 19.03.2026 | 4.21.2 | Dettagli, caratteristiche, dotazioni del veicolo e modulo VIP aggiornati in base all'interfaccia reale. |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |

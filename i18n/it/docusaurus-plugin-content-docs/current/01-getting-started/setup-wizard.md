---
id: setup-wizard
title: "Configurazione guidata"
sidebar_label: "Configurazione guidata"
sidebar_position: 3
slug: /getting-started/setup-wizard
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Quando attivi MHM Rentiva per la prima volta, una **Configurazione guidata** interattiva ti accompagna nei passaggi di configurazione essenziali. La procedura guidata ti permette di completare le impostazioni fondamentali necessarie perché il plugin funzioni senza problemi con il tuo sito, il tutto in pochi minuti. Ogni passaggio è una scheda numerata; i passaggi sono elencati nella parte superiore dello schermo. Su uno schermo stretto l'elenco dei passaggi viene sostituito da una sola riga, ad esempio "Passaggio 2 di 5: Pagine necessarie".

---
![Configurazione guidata, passaggio Controllo del sistema](/img/docs/screens/setup-wizard.webp)

*Uno screenshot ampio che mostra i passaggi numerati e la scheda Controllo del sistema*

---

## Passaggi della procedura guidata

La Configurazione guidata è composta da 5 passaggi:

### 1. Controllo del sistema
Il primo passaggio verifica che il tuo server sia pronto per eseguire MHM Rentiva.
- Vengono controllati lo stato di WooCommerce, la **versione di PHP**, la **versione di WordPress**, la versione del database, il limite di memoria PHP, `max_execution_time`, HTTPS, WP-Cron e l'invio delle email.
- Le versioni minime di PHP e WordPress mostrate sono quelle richieste dal plugin stesso. Finché un controllo contrassegnato come **Obbligatorio** non viene superato, il pulsante Continua resta bloccato e la schermata ne indica il motivo.
- Puoi uscire dalla procedura guidata in qualsiasi momento con **Salta la procedura guidata**.

### 2. Pagine necessarie
Il plugin richiede pagine dedicate per funzionalità come la ricerca, l'elenco, i dettagli e la prenotazione dei veicoli.
- Con un **solo clic** (**Crea pagine mancanti**) puoi creare automaticamente tutte le pagine obbligatorie insieme ai relativi shortcode. Vengono controllate in totale **6 pagine obbligatorie**: Modulo di prenotazione, Ricerca unificata, Risultati della ricerca, Dettagli del veicolo, Elenco veicoli e Modulo di contatto.
- La tabella delle pagine mostra l'indirizzo reale di una pagina già esistente; per una pagina mancante mostra l'indirizzo che **Crea pagine mancanti** creerà, ovvero il nome della pagina nella lingua del sito (se l'indirizzo è già occupato viene aggiunto un numero). Su un sito con permalink semplici la tabella mostra invece link `?page_id=`. Le pagine create usano il layout di pagina ampio.
- Se queste pagine esistono già, la procedura guidata le rileva e le contrassegna come "Presente".
- **Nota:** le pagine Griglia veicoli (`rentiva_vehicles_grid`) e Confronto veicoli (`rentiva_vehicle_comparison`) sono facoltative e non vengono imposte dalla procedura guidata.

### 3. Impostazioni email
Imposta i dati del mittente per le conferme di prenotazione e le comunicazioni con i clienti.
- Qui si configurano **Nome mittente**, **Email mittente** e **Indirizzo di risposta (Reply-To)**.
- **Modalità test** invia ogni email solo all'**Indirizzo email di test** finché non sei pronto per andare online.
- **Automazione:** attiva o disattiva l'invio delle email, l'invio automatico e il registro delle email.
- **Nota SMTP:** è vivamente consigliato usare un plugin SMTP esterno (WP Mail SMTP o Fluent SMTP) per evitare problemi di recapito delle email sul tuo sito.

### 4. Frontend e visualizzazione
Definisci i valori predefiniti per i moduli di prenotazione e le schede dei veicoli sul tuo sito.
- **Valuta e posizione della valuta:** se WooCommerce è installato, sono gestite da WooCommerce e mostrate a titolo informativo; modificale nelle impostazioni di WooCommerce. La procedura guidata non modifica la valuta.
- **Giorni di noleggio predefiniti, minimi e massimi:** le durate di noleggio usate nei moduli e nei limiti.
- **Colore in risalto:** la stessa impostazione di **Impostazioni > Frontend e visualizzazione > Colori** (Automatico o Personalizzato).

### 5. Riepilogo e test
Viene presentata una checklist finale che mostra lo stato di ogni passaggio.
- Se i permalink di WordPress sono impostati su "Semplice", un avviso ti chiede di passare a una struttura come "Nome articolo", perché le pagine del frontend ne hanno bisogno.
- Usa **Apri impostazioni**, **Controlla le pagine shortcode** o **Invia email di prova** per un ultimo controllo, poi **Completa la configurazione** (oppure **Vai alla bacheca**).

:::info Licenza
La procedura guidata non prevede un passaggio per la licenza. Se usi MHM Rentiva Pro, attiva la tua chiave dalla pagina **Licenza**.
:::

:::tip Veicoli di esempio
Se il tuo tema ha aggiunto veicoli di esempio, i visitatori li vedono ma non possono noleggiarli. Consulta [Veicoli di esempio](../03-features-usage/setup-wizard.md#sample-vehicles) per sapere come eliminarli.
:::

---

## Riavviare la procedura guidata

Se pensi di aver commesso un errore nelle impostazioni dopo aver completato la procedura guidata, o se vuoi ricreare le pagine mancanti:

1. Vai su **MHM Rentiva > Configurazione guidata** nel pannello di amministrazione di WordPress.
2. Segui di nuovo i passaggi dall'inizio per aggiornare la configurazione.

:::important Avviso di perdita di dati
Eseguire di nuovo la procedura guidata **non** elimina i tuoi dati esistenti (veicoli, prenotazioni): aggiorna solo le impostazioni generali e le assegnazioni delle pagine.
:::

---

## Nota tecnica: reindirizzamento automatico (per sviluppatori)

Alla prima installazione, il plugin imposta l'opzione `mhmrentiva_setup_redirect` su `1`. L'hook `admin_init` controlla questa opzione, reindirizza l'utente alla procedura guidata ed elimina l'opzione. Il reindirizzamento viene saltato quando vengono attivati più plugin contemporaneamente.

Per verificare lo stato della procedura guidata a livello di codice:
```php
$is_completed = get_option('mhmrentiva_setup_completed'); // '1' means completed
```

---

### Riepilogo della sezione
- La Configurazione guidata è composta da **5 passaggi**.
- La funzione di **creazione automatica delle pagine** velocizza il processo di configurazione.
- La procedura guidata può essere chiusa una volta completata la configurazione.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Continua resta bloccato finché un controllo obbligatorio non viene superato; riga dei passaggi sugli schermi stretti; rimando ai veicoli di esempio. |
| 02.12.2026 | 6.5.1 | Gli indirizzi di pagina consigliati sono quelli reali; le pagine create usano il layout ampio. |
| 18.11.2026 | 6.4.0 | Nuovo aspetto con passaggi numerati; colore di accento aggiunto al passaggio Frontend e visualizzazione; rimossi gli interruttori delle schede veicolo; passaggi elencati come nel plugin (nessun passaggio per la licenza). |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.22.1 | Elenco delle pagine obbligatorie aggiornato: aggiunta `rentiva_vehicle_details`, rimosse `rentiva_vehicles_grid` e `rentiva_vehicle_comparison` (ora facoltative). 7 → 6 pagine. |
| 18.03.2026 | 4.21.2 | Contenuto aggiornato al modello ibrido (utente + tecnico). |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |

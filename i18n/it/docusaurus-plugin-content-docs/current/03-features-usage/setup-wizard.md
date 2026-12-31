---
id: setup-wizard
title: "Configurazione guidata"
sidebar_label: "Configurazione guidata"
sidebar_position: 15
slug: /features-usage/setup-wizard
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La Configurazione guidata ti accompagna nella preparazione di MHM Rentiva su una nuova installazione di WordPress e nella configurazione delle sue impostazioni. Puoi riaprire la procedura guidata in qualsiasi momento da **MHM Rentiva > Configurazione guidata**. È composta da cinque passaggi numerati, ognuno mostrato come una scheda: Verifica del sistema, Pagine richieste, Impostazioni email, Frontend e visualizzazione e Riepilogo e test.

Su uno schermo stretto (un telefono o una finestra piccola) la barra dei passaggi viene sostituita da una sola riga, ad esempio **Passaggio 2 di 5: Pagine richieste**.

---

## Passaggio 1: Requisiti di sistema (Verifica del sistema)

Analizza il tuo ambiente WordPress per confermare che MHM Rentiva possa funzionare in modo affidabile. Ogni riga mostra il valore attuale, il valore consigliato e uno stato. Risolvi tutto ciò che è contrassegnato come richiesto prima di continuare:

- **WooCommerce:** viene verificato lo stato Installato e Attivo (richiesto).
- **Versione PHP:** confrontata con la versione minima richiesta dal plugin (PHP 8.2+).
- **Versione di WordPress:** confrontata con la versione minima richiesta dal plugin (WordPress 7.0+).
- **Versione del database:** si consiglia MySQL 5.7+ o MariaDB 10.3+.
- **Limite di memoria PHP:** si consigliano 256 MB. Al di sotto di questo valore, il passaggio mostra una nota con la riga da aggiungere a `wp-config.php`.
- **PHP `max_execution_time`:** *Avviso* al di sotto dei 60 secondi; aumentalo per le importazioni di grandi dimensioni.
- **HTTPS / SSL:** *Avviso* se non viene rilevato un certificato SSL valido.
- **WP-Cron:** *Avviso* se WP-Cron è disattivato; le email programmate e i promemoria ne hanno bisogno, oppure serve un vero cron job sul server.
- **Invio delle email:** *Avviso* se non viene rilevato alcun provider SMTP.

Le versioni minime di PHP e WordPress vengono lette dal plugin stesso, quindi questo passaggio corrisponde sempre ai requisiti reali del plugin.

**Finché una verifica contrassegnata come Richiesto non viene superata, non puoi continuare.** Il pulsante è disattivato in grigio e la riga accanto a esso riporta "Risolvi gli elementi contrassegnati come "Richiesto" per continuare." Correggi quelle righe e ricarica la pagina. **Salta la procedura guidata** continua a funzionare.

---

## Passaggio 2: Pagine richieste

MHM Rentiva utilizza pagine WordPress personalizzate per la ricerca, i dettagli del veicolo, la prenotazione e i contatti (pagine shortcode). Puoi creare queste pagine con il pulsante **Crea pagine mancanti**, oppure aprire **Apri pagine shortcode** per collegare quelle esistenti. Le pagine configurate dalla procedura guidata (con i relativi URL consigliati) sono:

1. **Modulo di prenotazione** (`[rentiva_booking_form]`) -> `/booking-form/`
2. **Ricerca unificata** (`[rentiva_unified_search]`) -> `/unified-search/`
3. **Risultati della ricerca** (`[rentiva_search_results]`) -> `/search-results/`
4. **Dettagli del veicolo** (`[rentiva_vehicle_details]`) -> `/vehicle-details/`
5. **Elenco veicoli** (`[rentiva_vehicles_list]`) -> `/vehicles-list/`
6. **Modulo di contatto** (`[rentiva_contact]`) -> `/contact-form/`

La tabella delle pagine mostra l'indirizzo reale di una pagina già esistente; per una pagina mancante mostra l'indirizzo che verrà creato da **Crea pagine mancanti**, ovvero il nome della pagina nella lingua del sito (viene aggiunto un numero se l'indirizzo è già occupato). Su un sito con permalink Semplici la tabella mostra invece i link `?page_id=`. Le pagine create utilizzano il layout di pagina largo.

:::info Pagine facoltative
Le pagine **Griglia veicoli** (`[rentiva_vehicles_grid]`) e **Confronto veicoli** (`[rentiva_vehicle_comparison]`) sono facoltative e non sono richieste dalla procedura guidata. Puoi crearle manualmente in base alle tue esigenze.
:::

Accanto a ogni pagina viene mostrato lo stato "Presente" o "Mancante", insieme a un link "Modifica" per le pagine esistenti.

---

## Passaggio 3: Impostazioni email e notifiche

La schermata in cui configuri i dati del mittente e le notifiche email automatiche per le prenotazioni.
*La procedura guidata avverte fin dall'inizio che il sistema di posta predefinito di WordPress può essere poco affidabile e consiglia un plugin SMTP come WP Mail SMTP o Fluent SMTP.*

**Campi di configurazione:**
- **Nome mittente** e **Email mittente:** il nome e l'indirizzo utilizzati nelle email inviate ai clienti.
- **Indirizzo di risposta (Reply-To):** dove arriva l'email quando un cliente fa clic su "Rispondi".
- **Modalità test** e **Indirizzo email di test:** mentre la modalità test è attiva, ogni email viene inviata solo all'indirizzo di prova. Disattivala prima di andare online.

**Opzioni di automazione:**
- **Invio email abilitato**
- **Invio automatico delle email abilitato** (ad esempio quando cambia lo stato di una prenotazione)
- **Registra le email nel post type del registro email:** conserva una traccia delle email inviate.

---

## Passaggio 4: Frontend e visualizzazione

Impostazioni fondamentali relative a importi, durata e colori che compaiono sul lato rivolto ai clienti, nei moduli di prenotazione e nelle schede dei veicoli:

- **Valuta e posizione della valuta:** *MHM Rentiva si integra con WooCommerce.* Con WooCommerce attivo, la procedura guidata mostra "Gestito da WooCommerce: …" e non modifica la valuta; un link ti porta alle impostazioni di WooCommerce se devi cambiarla.
- **Giorni di noleggio predefiniti:** la durata di noleggio predefinita precompilata nei moduli (1–30).
- **Giorni minimi di noleggio:** il numero minimo di giorni che il sistema accetta.
- **Giorni massimi di noleggio:** un limite che impedisce noleggi eccessivamente lunghi.
- **Colore in risalto:** la stessa impostazione di **Impostazioni > Frontend e visualizzazione > Colori** (Automatico o Personalizzato, con anteprima).

:::info Modificato nella 6.4.0
Gli interruttori "Mostra badge delle caratteristiche" e "Mostra badge di disponibilità" per le schede dei veicoli sono stati rimossi; questi elementi si controllano tramite i parametri degli shortcode (`show_features`, `show_badges` ecc.).
:::

---

## Passaggio 5: Riepilogo e test

Elenca ogni passaggio con il relativo stato. Se la struttura dei permalink è "Semplice", un avviso ti chiede di modificarla (ad esempio in "Nome articolo") affinché le pagine del frontend funzionino. Usa **Apri impostazioni**, **Controlla le pagine shortcode** o **Invia email di prova** per fare le verifiche, quindi premi **Completa la configurazione**.

## Veicoli di esempio {#sample-vehicles}

Dalla versione 6.8.0 un pacchetto del tema può aggiungere veicoli di esempio, in modo che un nuovo sito non sembri vuoto. MHM Rentiva di per sé non ne aggiunge nessuno.

**Cosa vedono i visitatori.** Gli esempi compaiono negli elenchi dei veicoli e hanno le proprie pagine, ma i visitatori non possono noleggiarli. Nella pagina del veicolo la scheda di prenotazione è sostituita dalla frase **Questo è un veicolo di esempio e non può essere noleggiato.** Le schede non hanno il pulsante di prenotazione e il confronto non ha un link di selezione per questi veicoli.

**La tua prenotazione di prova.** Un amministratore del sito può comunque prenotare un veicolo di esempio per provare il sito. Un veicolo di esempio con una prenotazione o un ordine non può essere eliminato finché non elimini quella prenotazione.

**Modificare un esempio non lo rende tuo.** Rimane un esempio e i visitatori continuano a non poterlo noleggiare. Per noleggiare la tua auto, aggiungi un nuovo veicolo.

### Elimina i veicoli di esempio

Finché sul sito sono presenti degli esempi, un avviso sopra **MHM Rentiva > Veicoli** indica quanti sono. Fai clic su **Elimina gli esempi** nell'avviso. La schermata **Elimina i veicoli di esempio** li suddivide in tre gruppi:

| Gruppo | Cosa succede |
| :--- | :--- |
| **… veicoli di esempio verranno eliminati** | Gli esempi che non hai modificato. **Mostra l’elenco** ne riporta i nomi. |
| **Hai modificato … veicoli** | Hai modificato il nome, il prezzo, le foto o i dettagli. Vengono mantenuti, a meno che tu non spunti **Elimina anche questo** accanto a un veicolo. |
| **… veicoli non possono essere eliminati** | Hanno una prenotazione o sono in un ordine. La schermata fornisce il link corrispondente. Se si tratta di una tua prenotazione di prova, eliminala prima (anche dal Cestino), poi torna qui. |

Premi il pulsante di eliminazione e conferma con **Sì, elimina**. **L'operazione non può essere annullata:** i veicoli e le loro foto vengono eliminati definitivamente.

Cosa viene mantenuto:
- i veicoli che hai aggiunto, le tue pagine e il tuo menu,
- un veicolo di esempio con una prenotazione o un ordine,
- una foto utilizzata da qualcos'altro o di cui hai modificato il testo,
- una categoria di veicoli che contiene ancora un veicolo o un'altra categoria, o che hai modificato.

---

### Riepilogo della sezione
- La Configurazione guidata inizia con una verifica del sistema e utilizza WooCommerce per la valuta, offrendoti una base solida.
- Una volta completata la procedura guidata, le pagine richieste, gli shortcode e l'automazione delle email sono pronti.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Il pulsante Continua è bloccato finché una verifica richiesta non viene superata; etichetta del passaggio su una sola riga sugli schermi stretti; veicoli di esempio e come eliminarli. |
| 24.12.2026 | 6.7.1 | La versione minima di PHP è la 8.2. |
| 02.12.2026 | 6.5.1 | Gli indirizzi di pagina consigliati sono quelli reali; le pagine create utilizzano il layout largo. |
| 18.11.2026 | 6.4.0 | La procedura guidata riflette i cinque passaggi reali (il passaggio della licenza non fa parte della procedura guidata); aggiunto il colore di accento; aggiornati i passaggi email e visualizzazione; requisiti minimi letti dal plugin. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 27.03.2026 | 4.22.1 | Elenco delle pagine richieste aggiornato: aggiunta `rentiva_vehicle_details`, rimosse `rentiva_vehicles_grid` e `rentiva_vehicle_comparison` (ora facoltative). Da 7 a 6 pagine. |
| 19.03.2026 | 4.21.2 | Creata la guida all'uso. |

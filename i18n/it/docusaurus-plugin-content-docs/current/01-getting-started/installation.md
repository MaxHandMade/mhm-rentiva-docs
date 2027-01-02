---
id: installation
title: "Installazione e primi passi"
sidebar_label: "Installazione"
sidebar_position: 2
slug: /getting-started/installation
---

![Versione](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Documentazione](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aggiornato](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva è un plugin professionale pensato per trasformare il tuo sito WordPress in una potente piattaforma di noleggio veicoli. Questa guida ti accompagna nell'installazione del plugin da zero e nel completamento dei passaggi di configurazione iniziali.

:::tip Video tutorial
Fai clic sul riquadro video qui sotto per guardare una procedura di installazione passo passo.
<div className="video-placeholder" style={{ border: '2px dashed #0f766e', padding: '40px', textAlign: 'center', borderRadius: '8px', background: '#f0fdfa', marginBottom: '20px' }}>
  <p><strong>🎥 Video tutorial in arrivo</strong></p>
  <small>Sarà disponibile qui non appena verrà pubblicato sul nostro canale YouTube ufficiale.</small>
</div>
:::

---

## 1. Requisiti di sistema

Per un funzionamento stabile, il tuo server e la tua installazione di WordPress devono soddisfare i seguenti requisiti minimi:

| Requisito | Versione minima | Note |
| :-- | :-- | :-- |
| **WordPress** | 7.0+ | Testato fino a WordPress 7.2. Si consiglia l'ultima versione stabile. |
| **PHP** | 8.2+ | Necessario per sicurezza e prestazioni. |
| **WooCommerce** | Attivo, versione aggiornata | **Obbligatorio** per tutti i flussi di pagamento sul frontend. Senza di esso il plugin non si attiva. |
| **MHM Rentiva Pro** (facoltativo) | MHM Rentiva 6.7.0+ | Pro 6.9.0 richiede MHM Rentiva 6.7.0 o successivo; con una versione precedente di MHM Rentiva, Pro si disattiva da solo e mostra un avviso nell'amministrazione. |
| **Certificato SSL** | HTTPS | Necessario per il funzionamento dei gateway di pagamento (Stripe, iyzico, ecc.). |
| **Struttura dei permalink** | Nome articolo | `%postname%` è consigliato per la SEO e il routing. |

---

## 2. Installazione passo passo

MHM Rentiva è pubblicato nella [directory dei plugin di WordPress.org](https://wordpress.org/plugins/mhm-rentiva/), quindi la strada abituale è quella offerta da WordPress stesso. Gli altri due metodi servono per installare una **build specifica** anziché la versione corrente.

### Metodo A: dalla directory di WordPress.org (consigliato)
1. Dalla bacheca di WordPress, vai su **Plugin > Aggiungi nuovo**.
2. Cerca **MHM Rentiva**.
3. Fai clic su **Installa ora** e, al termine del processo, fai clic su **Attiva**.

Da questo momento WordPress mantiene aggiornato il plugin nello stesso modo in cui aggiorna qualsiasi altro plugin della directory: non dovrai più scaricare nulla manualmente.

---

![Risultati di ricerca in Plugin > Aggiungi nuovo con MHM Rentiva in elenco](/img/docs/screens/plugin-search.webp)

*Screenshot dei risultati di ricerca in Plugin > Aggiungi nuovo con MHM Rentiva in elenco*

---

### Metodo B: caricamento di un file ZIP
Usa questo metodo quando ti serve una build particolare, ad esempio una versione dalla [pagina delle release su GitHub](https://github.com/MaxHandMade/mhm-rentiva/releases), anziché quella attualmente presente nella directory.

1. Vai su **Plugin > Aggiungi nuovo** e fai clic sul pulsante **Carica plugin**.
2. Scegli il file ZIP e fai clic su **Installa ora**.
3. Al termine del processo, fai clic su **Attiva plugin**.

---

![Schermata Plugin dopo l'attivazione di MHM Rentiva](/img/docs/screens/plugin-activated.webp)

*La schermata che mostra il pulsante "Attiva plugin" dopo un caricamento riuscito*

---

### Metodo C: tramite FTP/SFTP
1. Estrai il file ZIP del plugin in una cartella sul tuo computer.
2. Connettiti al server con un client FTP (ad esempio FileZilla).
3. Carica la cartella estratta nella directory `/wp-content/plugins/`.
4. Attiva il plugin dalla bacheca di WordPress.

---

## 3. Azioni automatiche dopo l'installazione

Quando il plugin viene attivato, le seguenti azioni vengono eseguite automaticamente in background:

1. **Tabelle del database:** vengono create tabelle funzionali come `payment_log`, `sessions` e `transfer_routes`.
2. **Registrazione dei CPT:** vengono registrati i tipi di contenuto personalizzati `mhmrentiva_vehicle`, `mhmrentiva_booking` e `mhmrentiva_addon` e le relative tassonomie.
3. **Ruolo cliente:** viene aggiunto un ruolo utente personalizzato denominato `mhmrentiva_customer`.
4. **Regole di riscrittura:** i permalink vengono aggiornati automaticamente per le pagine dei veicoli.

---

## 4. Configurazione guidata iniziale

La prima volta che attivi il plugin, il sistema ti reindirizza automaticamente alla **Configurazione guidata**. Questa procedura guidata:
- Controlla il tuo server (PHP, WordPress, WooCommerce, HTTPS, WP-Cron, invio delle email).
- Crea automaticamente le pagine necessarie (Modulo di prenotazione, Ricerca, Risultati della ricerca, Dettagli veicolo, Elenco veicoli, Modulo di contatto).
- Imposta i dati del mittente per le email e i valori predefiniti di base per la visualizzazione e i giorni di noleggio.

:::info Avvio manuale
Se la procedura guidata non si apre automaticamente, puoi avviarla manualmente da **MHM Rentiva > Configurazione guidata** nel menu di amministrazione di WordPress.
:::

**Lingue:** MHM Rentiva è fornito completamente tradotto in turco, tedesco, spagnolo, francese, italiano, portoghese brasiliano, olandese, polacco e russo (interfaccia, avvisi ed e-mail). Segue la **Lingua del sito** impostata in **Impostazioni > Generale** di WordPress; qualsiasi altra lingua può essere tradotta.

---

## Dettagli tecnici (per sviluppatori)

Durante l'attivazione, il plugin usa `register_activation_hook` per richiamare la funzione `mhmrentiva_single_site_activation()`. Questa funzione mantiene aggiornato lo schema del database tramite la classe `DatabaseMigrator`.

Se durante lo sviluppo `WP_DEBUG` è abilitato, gli errori di installazione compariranno nei log di PHP o nei riquadri di avviso degli errori nella parte superiore della schermata.

---

## Aggiornamento

WordPress aggiorna MHM Rentiva come qualsiasi plugin della directory. Se usi anche **MHM Rentiva Pro**, aggiorna prima MHM Rentiva (Lite), poi Pro.

:::info Aggiornamento alla 6.10.0
Se usi MHM Rentiva Pro, aggiorna prima **Pro alla 6.10.0**, poi MHM Rentiva. Dalla 6.7.x o successiva, MHM Rentiva stesso non esegue alcun passaggio sul database; Pro ne esegue due e conserva i tuoi dati. Poi svuota la cache delle pagine. In un sito esistente **Prenotazione su una sola pagina** resta disattivata e i tuoi termini di pagamento restano invariati.
:::

:::info Modificato nella 6.4.0
MHM Rentiva ora richiede WordPress 7.0 o successivo (prima era la 6.7). Dopo l'aggiornamento, **svuota la cache delle pagine** (quella del tuo hosting, LiteSpeed Cache, WP Rocket e così via): una pagina memorizzata in cache dalla 6.3.x mantiene il vecchio markup del modulo di prenotazione e del calendario, e i nuovi script non funzioneranno su di essa. La cache a breve durata di MHM Rentiva si aggiorna da sola.
:::

:::info Aggiornamento alla 6.7.1
MHM Rentiva ora richiede PHP 8.2 o successivo (prima era 8.1). Su un server con PHP 8.1, WordPress mostra l'aggiornamento ma non lo installa, e il sito mantiene la versione attuale; chiedi al tuo hosting di passare a una versione di PHP più recente (8.3 è una buona scelta). Se provieni dalla 6.7.0, non viene eseguito alcun passaggio sul database e Pro 6.9.0 funziona con questa versione così com'è. Se provieni dalla 6.6.x o precedenti, vale anche la nota per la 6.7.0 qui sotto.
:::

:::info Aggiornamento alla 6.7.0
Questo aggiornamento esegue un passaggio sul database: sposta le impostazioni di stagione e fine settimana nel nuovo [calendario dei prezzi](../03-features-usage/pricing-calendar.md). Se usi MHM Rentiva Pro, aggiorna prima MHM Rentiva alla 6.7.0 o successiva, poi Pro alla 6.9.0: Pro 6.9.0 richiede MHM Rentiva 6.7.0 o successivo e, accanto a una versione precedente di MHM Rentiva, disattiva le sue funzionalità e mostra un avviso nell'amministrazione.
:::

:::info Aggiornamento alla 6.6.1
Con questo aggiornamento non viene eseguito alcun passaggio sul database. Se usi MHM Rentiva Pro, aggiorna anche Pro alla 6.8.1: Pro 6.8.1 richiede MHM Rentiva 6.6.0 o successivo, e i due sono pensati per essere aggiornati insieme.
:::

:::info Aggiornamento alla 6.6.0
Con questo aggiornamento non viene eseguito alcun passaggio sul database. Se usi MHM Rentiva Pro, aggiorna prima MHM Rentiva alla 6.6.0, poi Pro alla 6.8.0: Pro 6.8.0 richiede MHM Rentiva 6.6.0 o successivo e, accanto a una versione precedente di MHM Rentiva, disattiva le sue funzionalità e mostra un avviso nell'amministrazione. Ogni nuova impostazione parte vuota o disattivata, quindi il tuo sito si comporta come prima finché non la attivi.
:::

:::info Aggiornamento alla 6.5.2
Con questo aggiornamento non viene eseguito alcun passaggio sul database. Se usi MHM Rentiva Pro, aggiorna prima MHM Rentiva alla 6.5.2, poi Pro alla 6.7.2: Pro 6.7.2 richiede MHM Rentiva 6.5.2 o successivo e, accanto a una versione precedente di MHM Rentiva, disattiva le sue funzionalità e mostra un avviso nell'amministrazione. Aggiornali entrambi nello stesso giorno: le e-mail di Pro stampano i valori segnaposto come solo testo solo a partire da Pro 6.7.2.
:::

:::info Aggiornamento alla 6.5.1
Con questo aggiornamento non viene eseguito alcun passaggio sul database. Se usi MHM Rentiva Pro, aggiorna prima MHM Rentiva alla 6.5.1, poi Pro alla 6.7.1: Pro 6.7.1 richiede MHM Rentiva 6.5.1 o successivo e, accanto a una versione precedente di MHM Rentiva, disattiva le sue funzionalità e mostra un avviso nell'amministrazione.
:::

:::info Aggiornamento alla 6.5.0
Con questo aggiornamento non viene eseguito alcun passaggio sul database. Al termine, **svuota la cache delle pagine**, così le pagine memorizzate in cache dalla 6.4.x riceveranno il nuovo markup della scheda di prenotazione e de Il mio account. Se usi MHM Rentiva Pro, aggiorna Pro alla 6.7.0 dopo Lite 6.5.0: Pro 6.7.0 richiede MHM Rentiva 6.5.0 o successivo e, accanto a una versione precedente di Lite, disattiva le sue funzionalità e mostra l'avviso "MHM Rentiva Pro richiede MHM Rentiva 6.5.0 o successivo. È attiva la versione X, quindi le funzionalità Pro sono disattivate finché MHM Rentiva non viene aggiornato." Pro 6.6.0 continua a funzionare con Lite 6.5.0 finché non lo aggiorni.
:::

---

### Riepilogo della sezione
- Sono richiesti **WordPress 7.0+**, **PHP 8.2+** e **WooCommerce**.
- Dopo l'installazione è necessario completare la **Configurazione guidata**.
- Le tabelle del database vengono create automaticamente all'attivazione.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Nota di aggiornamento per la 6.10.0; olandese, polacco e russo aggiunti alle lingue incluse. |
| 24.12.2026 | 6.7.1 | Versione minima di PHP portata a 8.2; note di aggiornamento per la 6.7.1 e la 6.7.0; MHM Rentiva Pro 6.9.0 richiede MHM Rentiva 6.7.0 o successivo. |
| 15.12.2026 | 6.6.1 | Nota di aggiornamento per la 6.6.1; MHM Rentiva Pro 6.8.1 richiede MHM Rentiva 6.6.0 o successivo ed è pensato per essere aggiornato insieme a esso. |
| 14.12.2026 | 6.6.0 | Testato fino a WordPress 7.2; nota di aggiornamento per la 6.6.0; MHM Rentiva Pro 6.8.0 richiede MHM Rentiva 6.6.0 o successivo. |
| 03.12.2026 | 6.5.2 | Nota di aggiornamento per la 6.5.2; Pro 6.7.2 richiede MHM Rentiva 6.5.2 o successivo. |
| 02.12.2026 | 6.5.1 | Nota di aggiornamento per la 6.5.1; Pro 6.7.1 richiede MHM Rentiva 6.5.1 o successivo. |
| 18.11.2026 | 6.4.0 | Versione minima di WordPress portata a 7.0; aggiunti il requisito per Pro e le note di aggiornamento (cache delle pagine); aggiornata la descrizione della procedura guidata. |
| 01.12.2026 | 6.5.0 | Note di aggiornamento per la 6.5.0 e il requisito di Pro 6.7.0; lingue incluse. |
| 23.08.2026 | 6.0.7 | L'installazione ora parte dalla directory di WordPress.org; identificatori post-attivazione aggiornati in base alle ridenominazioni della 6.0.0. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 18.03.2026 | 4.21.2 | Revisione del design e contenuti ampliati. |
| 26.02.2026 | 4.21.0 | Creata la versione iniziale. |

---
id: frontend-display
title: "Impostazioni Frontend e visualizzazione"
sidebar_label: "Frontend e visualizzazione"
sidebar_position: 12
slug: /core-configuration/frontend-display
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

La scheda Frontend e visualizzazione è un'area di amministrazione completa in cui personalizzi l'aspetto del plugin rivolto agli utenti, le etichette dei pulsanti, i messaggi di avviso e gli URL delle pagine. Puoi accedervi da **MHM Rentiva > Impostazioni > Frontend e visualizzazione**.

---

## 🎨 Colori

La sezione **Colori** è la prima della scheda. Imposta l'unico colore in risalto (principale) che il plugin usa sul tuo sito: pulsanti primari, link, giorni selezionati del calendario e lo sfondo tenue colorato delle pagine di prenotazione. Il front end di MHM Rentiva usa inoltre il font Plus Jakarta Sans, servito dai file del plugin stesso (nessuna richiesta a Google), e angoli di 4 px su schede, pulsanti e riquadri di prenotazione.

In **Colore in risalto** scegli una modalità:

- **Automatico — usa il colore del sito:** MHM Rentiva legge il colore dal tuo sito. Controlla queste fonti nell'ordine indicato e usa il primo colore effettivo che trova:
  1. **Impostazione del tema:** il colore principale di un tema supportato (temi Thembay, Avanam, listeo, politic, upstudy e Astra). Se non l'hai mai modificato, viene usato il valore predefinito del tema e la riga della fonte indica "predefinito del tema".
  2. **Colore globale di Elementor:** il colore globale **In risalto**, poi **Primario**. I colori di fabbrica di Elementor vengono ignorati, quindi conta solo un colore che hai impostato tu.
  3. **Tavolozza colori del tema (theme.json):** il colore dei pulsanti di un tema a blocchi, poi i colori della tavolozza `primary` e `accent`.
  4. **Predefinito di MHM Rentiva:** un blu (`#2271b1`) quando nessuna delle fonti precedenti fornisce un colore.
- **Colore personalizzato:** scegli un colore a tuo piacimento con il selettore colore. Sostituisce il risultato automatico.

Sotto il selettore vedi:

- **Fonte:** da quale fonte proviene il colore attuale, con un campione e il codice esadecimale, ad esempio "Fonte: impostazione del tema (Astra)".
- **Anteprima:** un piccolo esempio (pulsante, link, tre giorni del calendario, etichetta "Confermato") che si aggiorna mentre cambi il colore.
- **Due avvisi di leggibilità**, mostrati solo quando necessario:
  - "Questo colore è troppo chiaro per il testo della pagina..." Il colore in risalto rimane come riempimento dei pulsanti, ma link e testo usano una tonalità più scura per restare leggibili. La tonalità al passaggio del mouse viene ricavata automaticamente; con un colore in risalto molto scuro diventa più chiara anziché più scura.
  - "Questo colore chiaro è difficile da distinguere da uno sfondo bianco."

:::tip Svuota la cache delle pagine
I colori vengono scritti direttamente nella pagina. Se usi un plugin di cache delle pagine o il tuo hosting memorizza le pagine in cache, svuota quella cache dopo aver cambiato il colore, come ti ricorda la sezione stessa.
:::

:::info Modificato nella 6.4.0
Ora i colori seguono automaticamente il tuo sito. Nelle versioni precedenti il front end usava sempre un blu fisso.
:::

### Per gli sviluppatori
Tre filtri permettono a un tema o a un plugin personalizzato di intervenire. `mhmrentiva_accent_color` riceve il colore esadecimale e l'id della fonte e restituisce il colore finale (ha l'ultima parola, anche in modalità Personalizzato, e in quel caso la riga della fonte indica "filtro sviluppatore"). `mhmrentiva_accent_sources` modifica l'elenco ordinato delle fonti automatiche e `mhmrentiva_theme_adapters` aggiunge il supporto per un altro tema. In una pagina di pagamento il cui carrello contiene un noleggio e altri prodotti, i token del colore in risalto `--rvs-*` sono dichiarati su `#payment`; un tema li legge su `#payment` o a un livello inferiore.

---

## 🖼️ Impostazioni principali di visualizzazione dei veicoli

Controlla la gerarchia visiva nelle pagine di elenco dei veicoli:

- **Veicoli per pagina:** il numero massimo di veicoli elencati in una singola pagina (es. 12).
- **Ordinamento predefinito:** il criterio con cui viene ordinata la pagina di elenco al primo caricamento (prezzo crescente, anno decrescente, ecc.).

:::note Impostazioni rimosse (v4.22.1)
Le impostazioni **Mostra immagini dei veicoli** (`mhmrentiva_vehicle_show_images`), **Mostra caratteristiche** (`mhmrentiva_vehicle_show_features`) e **Mostra disponibilità** (`mhmrentiva_vehicle_show_availability`) presenti nelle versioni precedenti sono state rimosse nella v4.22.1 perché non venivano usate nel codice. Questi controlli di visualizzazione sono ora gestiti direttamente tramite i parametri degli shortcode (`show_features`, `show_badges`, ecc.).
:::

---

## ✍️ Etichette e testi personalizzati

Modifica in pochi secondi qualsiasi testo di pulsanti o moduli del plugin per adattarlo alla tua lingua o al tono del tuo marchio. Questa sezione è strutturata a fisarmonica:

- **Pulsanti generali:** etichette dei pulsanti come "Noleggia ora", "Visualizza dettagli", "Effettua una prenotazione".
- **Messaggi di notifica:** avvisi immediati come "Aggiunto ai preferiti", "Devi aver effettuato l'accesso", "Elaborazione in corso...".
- **Etichette dei moduli:** nomi dei campi del modulo di prenotazione come "Nome", "Cognome", "Telefono".
- **Pagamento e convalida:** messaggi di sistema critici come "Calcolo in corso...", "Pagamento riuscito", "Selezione della data non valida".

---

![Impostazioni > scheda Frontend e visualizzazione](/img/docs/screens/settings-frontend.webp)

*Impostazioni > scheda Frontend e visualizzazione, gruppi di etichette e impostazioni di visualizzazione*

---

## 🔗 Permalink e struttura degli URL delle pagine

Definisci manualmente i percorsi delle pagine fondamentali per il corretto funzionamento del plugin:

- **URL del modulo di prenotazione:** l'indirizzo completo della pagina che contiene lo shortcode `[rentiva_booking_form]`.
- **Pagina di accesso e registrazione:** le pagine personalizzate di accesso e registrazione a cui vengono reindirizzati i clienti.

:::tip Rilevamento automatico
Se lasci vuoti questi campi, il sistema analizzerà automaticamente il database per trovare le pagine che contengono gli shortcode pertinenti. Tuttavia, se hai una struttura di pagine personalizzata, ti consigliamo di inserire qui l'URL completo.
:::

---

### Riepilogo della sezione
- **Personalizza tutti i pulsanti** in base alla lingua del tuo pubblico per una migliore esperienza utente.
- **Allinea il layout visivo** delle pagine di elenco al design del tuo sito.
- **Imposta gli URL delle pagine** per garantire che il flusso di prenotazione funzioni senza interruzioni.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 02.12.2026 | 6.5.1 | Token del colore in risalto su #payment per un carrello misto. |
| 18.11.2026 | 6.4.0 | Aggiunta la sezione Colori (colore automatico del sito, colore personalizzato, avvisi, filtri). |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 27.03.2026 | 4.22.1 | Aggiunta una nota sulla rimozione delle impostazioni di controllo della visualizzazione non utilizzate (`show_images`, `show_features`, `show_availability`). |
| 19.03.2026 | 4.21.2 | Creata la documentazione Frontend e visualizzazione con tutti i gruppi di etichette e la configurazione degli URL. |

---
id: security-privacy
title: "Architettura di sicurezza e privacy dei venditori"
sidebar_label: "Sicurezza e privacy"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
MHM Rentiva utilizza un'architettura di sicurezza a più livelli (Defense-in-Depth) per proteggere i dati finanziari e le informazioni personali dei venditori. Questa pagina illustra i metodi di cifratura, l'isolamento dei dati e i meccanismi di audit trail.
:::

# 🛡️ Livelli di sicurezza e privacy

I dati dei venditori sono protetti da quattro livelli principali, dal livello del database fino all'interfaccia dell'applicazione.

---

## 🔒 1. Cifratura dei dati finanziari (IBAN e documenti)

Gli IBAN e i documenti d'identità dei venditori non vengono mai memorizzati in chiaro.

- **Cifrario:** cifratura autenticata moderna (XChaCha20-Poly1305). Un valore è legato al suo proprietario e al suo campo, quindi non può essere copiato in un altro record e restare comunque decifrabile. Gli IBAN memorizzati da MHM Rentiva prima della 6.3.0 sono stati convertiti durante l'aggiornamento; un IBAN che non è stato possibile convertire viene elencato in un avviso e il venditore lo inserisce di nuovo in **Il mio profilo** (sei tu ad approvarlo).
- **Chiave:** per impostazione predefinita è derivata dalle chiavi di WordPress (salt). Puoi aggiungere una chiave tua: definisci `MHM_RENTIVA_SENSITIVE_KEY` in `wp-config.php` (un valore di 32 byte codificato in base64). Finché non ne è impostata nessuna, la pagina Gestione venditori mostra un avviso con una riga già pronta. Aggiungila una sola volta, sopra "That's all, stop editing!", e non modificare le chiavi di WordPress nella stessa modifica. **Ho capito, non mostrarlo più** nasconde l'avviso per te quando i tuoi salt si trovano in `wp-config.php`; il consiglio resta disponibile in **Strumenti > Salute del sito**.
- **Conserva la riga.** I dati salvati con la chiave non possono essere letti senza di essa. Se la chiave manca o è diversa, vedi un avviso di errore e gli IBAN e i documenti non possono essere letti; ripristinare il valore precedente risolve il problema, mentre definire una nuova chiave non recupera nulla. Quando sposti il sito, sposta la riga insieme alle chiavi di WordPress.
- **La visualizzazione viene registrata.** L'IBAN è mascherato ovunque; **Visualizza** nella pagina del venditore o nella finestra di approvazione lo rivela, e ogni rivelazione, ogni apertura di un documento, ogni decisione sull'IBAN, ogni decisione su un pagamento al venditore e ogni modifica della commissione viene scritta in un registro di audit con l'amministratore e l'orario.
- I **Documenti** sono conservati in uno spazio di archiviazione privato, non nella libreria media pubblica.

:::warning Chiavi
Se ti affidi solo alle chiavi di WordPress, modificarle in `wp-config.php` rende illeggibili gli IBAN e i documenti esistenti. Esegui un backup delle chiavi oppure definisci `MHM_RENTIVA_SENSITIVE_KEY`.
:::

---

## 🚦 2. Approvazione delle modifiche ai campi ad alta criticità

Un venditore non può modificare l'IBAN da solo; si applica un **processo di approvazione da parte dell'amministratore**.

### Flusso di modifica dell'IBAN
1. **Richiesta:** nel pannello del venditore (**Il mio profilo > Conto per i pagamenti**) il venditore inserisce il nuovo IBAN e richiede un codice.
2. **Codice:** un codice di 6 cifre viene inviato via e-mail all'indirizzo dell'account (valido per 15 minuti, monouso). Il venditore lo inserisce per inviare la richiesta. Se l'indirizzo e-mail dell'account è stato modificato nelle ultime 72 ore, nessuna richiesta viene accettata.
3. **Attesa:** il nuovo IBAN viene memorizzato cifrato come richiesta in sospeso; i pagamenti al venditore continuano ad andare all'IBAN registrato. Tu e il venditore ricevete un'e-mail.
4. **Decisione:** in **Gestione venditori > Richieste IBAN** approvi o rifiuti la richiesta. Il venditore riceve l'esito via e-mail.

**Reimposta l'IBAN** nella pagina del venditore rimuove l'IBAN (il venditore riceve un'e-mail) e il venditore ne inserisce uno nuovo nello stesso modo. Per un account cancellato inserisci tu stesso le coordinate bancarie.

## 📁 3. Isolamento dei dati e dei media

I venditori non possono accedere ai dati o ai file media di altri utenti.

- **Isolamento dei media:** il filtro `ajax_query_attachments_args` limita la visualizzazione dei venditori alle sole immagini che hanno caricato.
- **Isolamento della dashboard:** la classe `VendorOwnershipEnforcer` aggiunge automaticamente un filtro `post_author` a tutte le query del database, impedendo gli accessi non autorizzati.

---

## 📝 4. Audit trail

Tutti gli eventi di sicurezza critici vengono registrati tramite `AdvancedLogger`.

| Evento | Contenuto | Livello |
|---|---|---|
| Modifica IBAN | "Il venditore #X ha richiesto una modifica dell'IBAN." | `INFO` |
| Tentativo di accesso | Tentativi di accesso non riusciti alla dashboard del venditore. | `WARNING` |
| Approvazione del pagamento al venditore | "L'amministratore #Y ha approvato un pagamento per il venditore #X." | `CRITICAL` |

I log possono essere monitorati dalla sezione **Log di sistema** del pannello di amministrazione e vengono eliminati automaticamente in base all'impostazione `mhmrentiva_log_retention_days`.

---

## 🧾 5a. Dati del venditore nei documenti di prenotazione

Da MHM Rentiva Pro 6.8.0. Un documento di prenotazione consegnato a un cliente del noleggio (contratto di noleggio, verbali di consegna e di riconsegna) per il veicolo di un venditore riporta una riga **Proprietario del veicolo**. Solo questi elementi del profilo del venditore vi compaiono, e solo come testo semplice, uno per riga, con un massimo di 120 caratteri:

- il nome dell'intestatario del conto (il nome visualizzato se non è presente) e la città;
- l'ufficio delle imposte e un codice fiscale di **10 cifre**. Un numero di 11 cifre è un numero di identificazione personale e non viene mai stampato.

L'IBAN, l'indirizzo e-mail, il numero di telefono e i documenti caricati non vengono mai stampati. I dati sono una dichiarazione del venditore stesso e non vengono verificati. Vengono copiati nel documento al momento della sigillatura, quindi la copia del cliente, la stampa e l'esportazione dei dati personali li riportano così com'erano allora, e il documento viene conservato per il periodo di conservazione che hai impostato, come qualsiasi altro. La riga viene aggiunta anche quando la licenza è scaduta. Consulta [Documenti di noleggio](../03-features-usage/rental-documents.md).

---

## ⚙️ 5. Riepilogo della sicurezza tecnica

| Meccanismo | Tipo di protezione | Dettaglio |
|---|---|---|
| **Nonce (CSRF)** | Sicurezza dei moduli | Token univoco per ogni operazione AJAX e di modulo. |
| **Capability** | Autorizzazione | L'accesso al di fuori del ruolo `rentiva_vendor` è bloccato. |
| **Mascheramento** | Privacy | Nell'interfaccia vengono mostrate solo le ultime 4 cifre degli IBAN. |

## Riepilogo della sezione
- Gli IBAN e i documenti d'identità sono memorizzati in forma cifrata, facoltativamente con una chiave tua in `wp-config.php`.
- Le modifiche critiche sono soggette all'approvazione dell'amministratore.
- L'isolamento a più livelli mantiene separati i dati dei diversi venditori.

## Registro delle modifiche
| Data | Versione | Nota |
|---|---|---|
| 14.12.2026 | Pro 6.8.0 | Documentati i dati del venditore stampati nei documenti di prenotazione del veicolo di un venditore. |
| 01.12.2026 | Pro 6.7.0 | Documentati la cifratura, la `MHM_RENTIVA_SENSITIVE_KEY` facoltativa, la modifica dell'IBAN lato venditore con codice inviato via e-mail e il registro di audit. |
| 23.04.2026 | 4.27.2 | Aggiunta la traduzione inglese. |
| 19.03.2026 | 4.21.2 | Aggiunti dettagli su cifratura dei dati, flusso di approvazione dell'IBAN e isolamento dei media. |

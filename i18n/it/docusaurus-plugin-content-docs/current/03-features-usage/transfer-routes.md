---
id: transfer-routes
title: "Percorsi di transfer e gestione dei percorsi"
sidebar_label: "Percorsi di transfer"
sidebar_position: 8
slug: /features-usage/transfer-routes
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità del componente aggiuntivo **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite e Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

I percorsi sono i collegamenti tra due luoghi, con il prezzo per percorrerli. Li gestisci nella scheda **Percorsi** della schermata Località: **MHM Rentiva > Località**, poi **Percorsi**.

Non esiste più una voce di menu separata Percorsi di transfer. Un vecchio segnalibro che vi puntava apre la scheda Percorsi. I luoghi collegati da un percorso sono definiti nell'altra scheda, vedi [Gestione delle località](./locations.md).

---

## La scheda Percorsi

Sopra l'elenco si trovano tre riquadri: il numero di percorsi (e quanti sono in vetrina), quanti percorsi hanno veicoli assegnati (e quanti veicoli) e quanti percorsi hanno un prezzo per chilometro (e quanti hanno un prezzo fisso).

Puoi cercare nell'elenco e filtrarlo per località o per vetrina. Un filtro per località scelto dalla scheda Località viene mostrato come "Località: …" con un link per rimuoverlo. Ogni riga mostra il percorso, la sua distanza e durata, il prezzo, il massimale del venditore e il numero di veicoli. Seleziona il numero di veicoli per elencare i veicoli che offrono il percorso.

Un percorso la cui località di partenza o di arrivo è stata in seguito chiusa ai transfer resta nell'elenco, contrassegnato con "Località chiusa ai trasferimenti", e non compare nelle ricerche.

---

## Aggiungere o modificare un percorso

Usa il modulo accanto all'elenco. Un percorso ha questi campi:

- **Partenza** e **Arrivo:** vengono elencate solo le località aperte ai transfer.
- **Distanza (km)** e **Durata (min):** entrambi devono essere maggiori di zero.
- **Tariffazione:** **Prezzo fisso** o **Per chilometro**.
- **Prezzo:** il prezzo fisso oppure il prezzo al km.
- **Minimo del venditore** (prezzo fisso) o **Prezzo minimo** (per chilometro): il prezzo più basso che un venditore può chiedere. Lascialo vuoto per non avere un minimo. Su un percorso per chilometro è anche l'importo minimo che paga un cliente.
- **Massimale del venditore:** il prezzo più alto che un venditore può chiedere su questo percorso. Lascialo vuoto per non avere un massimale. Non può essere inferiore al prezzo o al minimo.
- **Vetrina:** mostra il percorso per primo nella sezione [percorsi popolari](./shortcodes/popular-routes.md).
- **Aggiungi anche il ritorno** (solo per i nuovi percorsi): crea anche il percorso dall'arrivo alla partenza con la stessa distanza, durata e gli stessi prezzi. Non è disponibile quando esiste già un percorso di ritorno. Se il ritorno non può essere aggiunto, nessuno dei due percorsi viene salvato.

Su un percorso per chilometro il modulo mostra un'anteprima, ad esempio "12 km × 1.50 = 18.00. Il cliente vede 18.00.", e ti avvisa quando si applica invece il prezzo minimo.

Un percorso deve avere un prezzo. Un prezzo vuoto viene rifiutato, quindi un percorso non può più risultare gratuito per errore. Un prezzo pari a 0 inserito da te viene mantenuto.

### Regole applicate dal modulo

- Partenza e arrivo devono essere luoghi diversi.
- Un secondo percorso tra gli stessi due luoghi nella stessa direzione viene rifiutato. Il ritorno è un percorso separato.
- Il massimale del venditore non può essere inferiore al prezzo o al prezzo minimo.

---

![Scheda Percorsi](/img/docs/screens/routes-tab.webp)

*Scheda Percorsi: il modulo del percorso con prezzo per chilometro, con la sua anteprima e "Aggiungi anche il ritorno"*

![Scheda Percorsi con un elenco di veicoli aperto](/img/docs/screens/routes-vehicle-list.webp)

*Scheda Percorsi: l'elenco dei veicoli di un percorso aperto dalla colonna Veicolo*

---

## Eliminare un percorso

Un percorso che dei veicoli offrono ancora o per cui hanno un prezzo non può essere eliminato. **Elimina** è disattivato e il server rifiuta la richiesta. Rimuovi prima il percorso dai percorsi di transfer del veicolo; il numero di veicoli nella riga elenca i veicoli.

---

## Prezzi dei venditori

In una configurazione multi-venditore ogni venditore imposta il proprio prezzo per i percorsi che serve, entro l'intervallo che hai definito:

- Imposti il prezzo, il **Minimo del venditore** e il **Massimale del venditore** quando crei il percorso.
- Il venditore inserisce un prezzo entro quell'intervallo nel modulo di invio del veicolo.
- La ricerca dei transfer usa il prezzo del venditore. Se il venditore non ne ha impostato uno, usa il prezzo del percorso.

---

## Ricerca dei transfer

Quando un cliente effettua una ricerca, vengono trovati i percorsi corrispondenti alla partenza e all'arrivo scelti, e i veicoli assegnati a quei percorsi vengono filtrati in base alla capacità di passeggeri e bagagli. È possibile confrontare i prezzi di venditori diversi per lo stesso percorso. La ricerca stessa è descritta in [Transfer VIP](./vip-transfer.md).

---

### Riepilogo della sezione
- Definisci i **percorsi** tra luoghi aperti ai transfer.
- Scegli un **prezzo fisso** o un **prezzo per chilometro**, e un intervallo per i venditori.
- Usa **Aggiungi anche il ritorno** per creare entrambe le direzioni in una volta.
- Un percorso offerto da un veicolo non può essere eliminato.

### Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Percorsi spostati nella scheda Percorsi della schermata Località; aggiunti il ritorno, l'anteprima per chilometro e l'elenco dei veicoli; un percorso in uso non può essere eliminato; percorsi con lo stesso luogo e duplicati rifiutati; un prezzo vuoto viene rifiutato. |
| 23.04.2026 | 4.27.2 | Documentazione sincronizzata con la versione attuale del plugin. |
| 26.03.2026 | 4.23.0 | Aggiunti modello di prezzi dei venditori, max_price, motore di ricerca basato sui percorsi e gerarchia Città-Punto. |
| 19.03.2026 | 4.21.2 | Creata la guida all'uso dei Percorsi di transfer (Gestione dei percorsi). |

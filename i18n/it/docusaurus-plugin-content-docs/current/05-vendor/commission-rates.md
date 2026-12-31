---
id: commission-rates
title: "Configurazione delle aliquote di commissione"
sidebar_label: "Aliquote di commissione"
sidebar_position: 11
slug: /vendor/commission-rates
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite e Pro a confronto](/docs/) per la suddivisione completa, oppure acquista Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questo documento spiega come MHM Rentiva stabilisce **quale aliquota di commissione** si applica a una determinata prenotazione e dove si trova ciascuna delle quattro schermate di configurazione in wp-admin. Per sapere come la voce di registro `commission_credit` risultante viene creata, maturata e liquidata, consulta [Pagamenti ai venditori e registro](/docs/vendor/payouts-ledger).
:::

# 💰 Configurazione delle aliquote di commissione

La commissione viene registrata per ogni ordine pagato di una prenotazione (acconto, importo residuo, variazione di prezzo) quando l'ordine è **In lavorazione**; il pagamento alla consegna viene registrato quando l'ordine è **Completato**. Consulta [Gestione venditori](/docs/vendor/vendor-management#commission-and-the-remainder).

Ogni prenotazione pagata di un veicolo di un venditore genera un credito di commissione per il venditore proprietario di quel veicolo, chiunque abbia aperto la prenotazione. I veicoli che appartengono al sito stesso, e non a un venditore, non ne generano alcuno. L'**aliquota** usata per questo calcolo viene determinata tramite una gerarchia a 4 livelli: vince il livello più specifico che ha un valore, e qualsiasi livello lasciato vuoto passa semplicemente al successivo.

---

## 🏗️ 1. La gerarchia delle aliquote

| Priorità | Livello | Dove si imposta | Si applica a |
|---|---|---|---|
| 1 (massima) | **Override del veicolo** | Nessuna schermata; solo un'aliquota salvata in precedenza sul veicolo | Un singolo veicolo |
| 2 | **Override del venditore** | Gestione venditori → pagina del venditore → scheda Commissione → campo **Commissione del venditore** | Tutte le prenotazioni di un venditore (a meno che non si applichi un override del veicolo) |
| 3 | **Fascia di sconto per volume** | Gestione venditori → scheda Commissione → "Fasce di sconto per volume" | Venditori il cui fatturato maturato degli ultimi 30 giorni supera una soglia |
| 4 (minima) | **Aliquota globale** | Gestione venditori → scheda Commissione → aliquota attuale | Il valore predefinito per tutta la piattaforma; sempre definito |

:::tip Come funziona il valore "vuoto"
Lasciare vuoto il campo Override del veicolo o Override del venditore **non** significa "commissione dello 0%", ma significa "nessun override qui, controlla il livello successivo". Un `0` letterale è un override reale e intenzionale (commissione dello 0% per quel veicolo/venditore).

L'avviso "Le commissioni dei venditori non vengono registrate: non è impostata alcuna aliquota di commissione della piattaforma." è nascosto sui siti che non hanno venditori.
:::

---

## 🚗 2. Override a livello di veicolo

In questa versione nessuna schermata imposta un'aliquota per singolo veicolo. Un'aliquota salvata in precedenza su un veicolo viene comunque rispettata e prevale su tutti gli altri livelli; un veicolo che non ne ha una passa all'aliquota a livello di venditore. Per negoziare un'aliquota per un singolo venditore, usa l'override a livello di venditore descritto qui sotto.

---

## 🧑‍💼 3. Override a livello di venditore

**Posizione:** Gestione venditori → **Venditori attivi** → **Dettagli** → scheda **Commissione** → campo **Commissione del venditore**.

Imposta una percentuale per applicare un'aliquota di commissione fissa a tutte le prenotazioni di quel venditore (qualsiasi veicolo senza un proprio override). Lascia vuoto per ricorrere alla fascia di sconto per volume del venditore o all'aliquota globale.

Usalo per i contratti negoziati individualmente con i venditori, senza dover intervenire su ogni veicolo che pubblicano.

---

## 📉 4. Fasce di sconto per volume

**Posizione:** Gestione venditori → scheda **Commissione** → sezione **Fasce di sconto per volume**.

I venditori senza un override manuale ricevono automaticamente uno sconto sull'aliquota globale quando il loro **fatturato netto maturato** degli ultimi 30 giorni supera una soglia. Le fasce sono sempre esattamente **3**: le soglie e gli importi degli sconti (in punti percentuali) sono modificabili, ma non è possibile aggiungere o rimuovere fasce.

| Fascia predefinita | Soglia di fatturato a 30 giorni | Sconto |
|---|---|---|
| 1 | 30.000 | −6 punti |
| 2 | 15.000 | −4 punti |
| 3 | 5.000 | −2 punti |

Esempio: con i valori predefiniti sopra indicati, un venditore il cui fatturato maturato degli ultimi 30 giorni è di 18.000 riceve lo sconto della fascia 2 (−4 punti) sull'aliquota globale.

---

## 🌐 5. Aliquota globale

**Posizione:** Gestione venditori → scheda **Commissione** → sezione superiore.

L'aliquota predefinita per tutta la piattaforma. È l'unico livello che ha sempre un valore: è la base a cui ogni prenotazione ricorre quando non si applica alcun override del veicolo, override del venditore o sconto per fascia. Modificarla crea una nuova versione della politica delle aliquote; le prenotazioni esistenti già accreditate mantengono l'aliquota con cui sono state calcolate in origine (consulta [Pagamenti ai venditori e registro](/docs/vendor/payouts-ledger) per sapere come le istantanee delle aliquote proteggono le transazioni passate dalle successive modifiche delle aliquote).

---

## 📐 6. Esempio pratico

Viene acquisita una prenotazione per un veicolo il cui venditore non ha un override a livello di venditore, ma il veicolo stesso ha un override del `4%` impostato:

1. **Override del veicolo** → `4%` è presente → **viene usata questa aliquota**, nessun livello inferiore viene controllato.

Se lo stesso veicolo non avesse un override, ma il venditore avesse un override del `10%`:

2. **Override del veicolo** → vuoto → si passa oltre.
3. **Override del venditore** → `10%` è presente → **viene usata questa aliquota**.

Se né il veicolo né il venditore avessero un override e il fatturato maturato del venditore degli ultimi 30 giorni fosse di 20.000 (superando la fascia da 15.000):

4. **Override del veicolo** → vuoto → si passa oltre.
5. **Override del venditore** → vuoto → si passa oltre.
6. **Fascia di sconto per volume** → corrisponde alla fascia 2 → viene usata l'aliquota globale meno 4 punti.

---

## Riepilogo della sezione
- La gerarchia restituisce sempre un valore: un campo vuoto significa "controlla il livello successivo", mai "0%".
- Gli override del **veicolo** e del **venditore** servono per accordi specifici e negoziati.
- Le **fasce** premiano automaticamente i venditori con volumi elevati, senza lavoro manuale per ciascun venditore.
- L'**aliquota globale** è il fallback permanente e l'unico livello che non può mai essere vuoto.

## Registro delle modifiche
| Data | Versione | Nota |
| :--- | :--- | :--- |
| 02.12.2026 | Pro 6.7.1 | L'avviso sulle commissioni dei venditori non registrate è nascosto sui siti senza venditori. |
| 01.12.2026 | Pro 6.7.0 | La commissione viene registrata per ogni ordine pagato quando l'ordine è In lavorazione (pagamento alla consegna: Completato). Il campo dell'aliquota del venditore si trova nella scheda Commissione del venditore; nessuna schermata imposta un'aliquota per singolo veicolo. |
| 18.11.2026 | Pro 6.5.0 | Il credito va al venditore proprietario del veicolo prenotato; i veicoli del sito stesso non registrano alcuna commissione. |
| 07.07.2026 | Non rilasciata | Versione iniziale: documenta le schermate di amministrazione Override del veicolo, Override del venditore e Fascia di sconto per volume. |

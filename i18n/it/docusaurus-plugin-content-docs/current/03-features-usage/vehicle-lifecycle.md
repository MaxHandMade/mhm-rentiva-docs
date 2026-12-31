---
id: vehicle-lifecycle
title: "Gestione del ciclo di vita dei veicoli"
sidebar_label: "Ciclo di vita"
sidebar_position: 4
slug: /features-usage/vehicle-lifecycle
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

La gestione del ciclo di vita dei veicoli controlla l'intera vita di ogni veicolo sulla piattaforma — dall'attivazione alla scadenza, dal ritiro dalla piattaforma alla ripubblicazione — tramite una macchina a stati basata su regole. **Richiede una licenza Pro.**

---

## Macchina a stati

Ogni veicolo si trova in uno dei 5 stati seguenti:

| Stato | Descrizione |
|-------|-------------|
| `pending_review` | Veicolo in attesa di revisione, non ancora pubblicato |
| `active` | Il veicolo è attivo; i clienti possono visualizzarlo e noleggiarlo |
| `paused` | Il venditore lo ha messo temporaneamente in pausa; il veicolo è nascosto |
| `expired` | Il periodo di pubblicazione di 90 giorni è trascorso; il veicolo non è più in elenco |
| `withdrawn` | Il venditore lo ha ritirato; il veicolo ha lasciato la piattaforma |

### Transizioni consentite

```
pending_review → active         (admin approval)
active         → paused         (vendor pause)
active         → withdrawn      (vendor withdraw)
paused         → active         (vendor resume)
paused         → withdrawn      (vendor withdraw)
expired        → active         (vendor renew)
withdrawn      → active         (vendor re-list)
```

Le transizioni non definite vengono rifiutate da `VehicleLifecycleManager`.

---

## Periodo di pubblicazione di 90 giorni

- Quando un veicolo passa a `active`, inizia un **conto alla rovescia di 90 giorni**.
- Un cron giornaliero individua i veicoli il cui tempo è scaduto e li sposta in `expired`.
- Al venditore vengono inviate automaticamente email di avviso:
  - **10 giorni** prima della scadenza
  - **3 giorni** prima della scadenza

> Un venditore può avviare un nuovo periodo di 90 giorni per un veicolo scaduto usando l'azione **"Rinnova"**.

---

## Azioni self-service del venditore

I venditori possono gestire i propri veicoli senza l'intervento dell'amministratore:

### Metti in pausa
Il veicolo attivo viene temporaneamente rimosso dall'elenco. Questo non influisce sulle prenotazioni in sospeso — il veicolo semplicemente non può ricevere nuove prenotazioni.

### Riprendi
Il veicolo in pausa viene riattivato. Il tempo di pubblicazione residuo continua (il tempo non scorre mentre il veicolo è in pausa).

### Ritira
Il veicolo viene rimosso definitivamente dalla piattaforma. **Può essere applicata una penale** (vedi sotto).

### Rinnova
Un veicolo scaduto viene riattivato e inizia un nuovo periodo di 90 giorni.

### Ripubblica
Un veicolo ritirato viene aggiunto di nuovo alla piattaforma. Il contatore storico delle penali viene mantenuto.

---

## Sistema di penali per il ritiro

Viene applicata una penale progressiva per scoraggiare i ritiri arbitrari dei veicoli da parte dei venditori:

| Numero di ritiri | Percentuale della penale |
|------------------|--------------|
| 1° ritiro | Gratuito |
| 2° ritiro | **10%** del ricavo medio mensile |
| 3° e successivi | **25%** del ricavo medio mensile |

**Finestra mobile di 12 mesi:** il contatore delle penali conta i ritiri effettuati negli ultimi 12 mesi. I ritiri più vecchi di 12 mesi sono esclusi dal conteggio.

Le detrazioni vengono registrate automaticamente nel registro contabile e sottratte dal successivo calcolo della liquidazione.

### Registrazione del motivo del ritiro e ricorso (v4.35.0)

Dalla [v4.35.0](/blog/rentiva-v4.35.0-release), i venditori possono indicare un motivo quando ritirano un veicolo. La precedente finestra di dialogo `confirm()` del browser è stata sostituita dalla **finestra modale di segnalazione del venditore** condivisa, che richiede un motivo (minimo 20 caratteri). Quando viene fornito un motivo:

1. Viene inoltrata una segnalazione `vehicle_action` con `status=open` prima che venga eseguita la richiesta AJAX di ritiro.
2. All'interno di `VehicleLifecycleManager::withdraw()`, il nuovo filtro `mhmrentiva_before_apply_penalty` verifica la presenza della segnalazione aperta. Il callback `PenaltySuspensionHook` restituisce `false`, **sospendendo sia la detrazione del punteggio sia l'addebito nel registro contabile**.
3. Il veicolo passa comunque a `withdrawn` (stato del post, meta del ciclo di vita e data di cooldown vengono tutti impostati), ma la penale economica resta sospesa in attesa della revisione dell'amministratore.

L'amministratore esamina il ricorso in **MHM Rentiva → Bayi Raporları**:

- **Risolta** (motivo del venditore accettato) → nessuna operazione. Punteggio e registro contabile non sono mai stati toccati. Il venditore non ha perso alcun punto né alcuna TL.
- **Rifiutato** (l'amministratore conferma la penale) → viene eseguito `apply_deferred_penalty()`: `ReliabilityScoreCalculator::update()` ricalcola (il ritiro è registrato nello stato, quindi il punteggio scende) e `PenaltyRecorder::record_penalty()` scrive l'addebito differito nel registro contabile. La penale si applica retroattivamente.

Gli invii senza il parametro POST `reason` restano retrocompatibili — applicano immediatamente la penale come in precedenza. Consulta la pagina [Segnalazioni dei venditori](./vendor-reports) per la documentazione completa del sistema.

---

## Anti-abuso: protezione delle date bloccate

Per prevenire la manipolazione dei prezzi:

- Un venditore non può annullare un veicolo che ha una prenotazione attiva e ripubblicarlo per le stesse date a un prezzo più alto.
- Le date delle prenotazioni annullate dal venditore restano chiuse a nuove prenotazioni per **30 giorni**.
- `AntiGamingBlocker` memorizza questi blocchi usando la meta key `_mhmrentiva_anti_gaming_blocks`.

---

## Punteggio di affidabilità del venditore

Per ogni venditore viene calcolato un punteggio di affidabilità compreso tra 0 e 100:

- Ricalcolato ogni giorno da `ReliabilityScoreCalculator`.
- **Fattori inclusi nella formula:**
  - Tasso di prenotazioni completate (positivo)
  - Tasso di cancellazione (negativo)
  - Frequenza dei ritiri (negativo)
  - Durata delle pause (leggermente negativo)

| Punteggio | Interpretazione |
|-------|----------------|
| 80–100 | Venditore affidabile |
| 60–79 | Nella media |
| 40–59 | Richiede attenzione |
| 0–39 | Rischio elevato |

L'amministratore vede il punteggio attuale di ogni venditore nell'elenco utenti.

---

## Notifiche email del ciclo di vita

Esistono template email automatici per tutte le transizioni di stato:

| Evento | Destinatario |
|-------|-----------|
| Veicolo attivato | Venditore |
| Veicolo messo in pausa | Venditore |
| Pausa terminata | Venditore |
| Veicolo ritirato | Venditore + Amministratore |
| Avviso a 10 giorni | Venditore |
| Avviso a 3 giorni | Venditore |
| Periodo di pubblicazione scaduto | Venditore + Amministratore |
| Veicolo rinnovato | Venditore |
| Veicolo ripubblicato | Venditore |

---

## Interfaccia di amministrazione

### Colonna nell'elenco veicoli
Lo stato del ciclo di vita di ogni veicolo viene mostrato con un badge colorato:
- Verde Attivo
- Giallo In pausa
- Rosso Scaduto
- Nero Ritirato

### Meta box nella modifica del veicolo
Il meta box **"Ciclo di vita"** nella schermata di modifica del veicolo mostra:
- Indicatore dello stato attuale
- Pulsante di transizione di stato (transizioni consentite)
- Data di scadenza del periodo di pubblicazione
- Contatore delle penali per il ritiro

### Elenco utenti
È stata aggiunta una colonna con il punteggio di affidabilità nelle righe dei venditori.

---

## Filtro dei veicoli attivi nel frontend

6 shortcode del frontend ora escludono automaticamente i veicoli in manutenzione o in uno stato passivo:

- `[rentiva_vehicles_grid]`
- `[rentiva_vehicles_list]`
- `[rentiva_featured_vehicles]`
- `[rentiva_vehicle_details]`
- `[rentiva_search_results]`
- `[rentiva_transfer_results]`

I veicoli nello stato `expired` o `withdrawn` vengono esclusi automaticamente dalle query tramite `MetaQueryHelper`.

---

> **Nota:** la gestione del ciclo di vita dei veicoli richiede una licenza **Pro**. Nell'edizione Lite, i veicoli sono gestiti solo tramite lo stato del post di WordPress (`publish`/`draft`); la macchina a stati, il sistema di penali e il punteggio di affidabilità non sono disponibili.

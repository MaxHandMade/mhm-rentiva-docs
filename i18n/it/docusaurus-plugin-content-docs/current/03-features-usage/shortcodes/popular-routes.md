---
title: "Percorsi popolari"
description: "Guida all'uso e riferimento tecnico per il modulo vetrina Percorsi popolari."
sidebar_position: 18
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina descrive il modulo Percorsi popolari — la vetrina in homepage per i percorsi di transfer VIP — e ne tratta l'uso operativo, il riferimento completo degli attributi e i punti di estensione per gli sviluppatori.

Introdotto nella [v4.34.0](/blog/rentiva-v4.34.0-release); le schede cliccabili e la precompilazione tramite deep link sono arrivate nella [v4.34.1](/blog/rentiva-v4.34.1-release).
:::

# 🌟 Percorsi popolari

## Contenuti
- Che cos'è questo modulo
- Flusso di lavoro dell'amministratore — fissare i percorsi
- Uso nel frontend (shortcode / blocco Gutenberg / widget Elementor)
- Riferimento degli attributi (16 attributi)
- Comportamento al clic sulla scheda — precompilazione tramite deep link
- Punti di estensione per sviluppatori (filter hook)
- Comportamento Lite vs Pro
- Stato vuoto

Il modulo Percorsi popolari mette in evidenza in homepage i tuoi percorsi di transfer VIP più forti sotto forma di schede A → B (origine → destinazione, durata media, distanza, prezzo di partenza). Ogni scheda è un link cliccabile che porta direttamente al modulo di ricerca transfer con l'origine e la destinazione scelte già selezionate, così il visitatore deve solo aggiungere data/ora e inviare.

## Che cos'è questo modulo

Una **superficie di conversione per il modulo transfer**, non un'interfaccia di ricerca. Il modulo transfer include già il modulo di ricerca (`[rentiva_transfer_search]`) e l'elenco dei risultati (`[rentiva_transfer_results]`). Percorsi popolari è la spinta a monte che comunica ai visitatori che il transfer VIP è disponibile e offre loro un percorso con un solo clic da "vedo un percorso che mi interessa" a "il modulo di ricerca l'ha già preselezionata".

Tre superfici di rendering condividono un unico renderer canonico (contratto Render Parity):

| Superficie | Identificatore |
| :--- | :--- |
| Shortcode | `[rentiva_popular_routes]` |
| Blocco Gutenberg | `mhm-rentiva/popular-routes` (intitolato "MHM Popular Transfer Routes") |
| Widget Elementor | `mhmrentiva_popular_routes` (intitolato "MHM Popular Routes") |

Il blocco e il widget delegano allo shortcode tramite `do_shortcode()`. Qualunque cosa renderizzi lo shortcode, il blocco e il widget la renderizzano in modo identico — nessun doppio percorso di codice.

## Flusso di lavoro dell'amministratore — fissare i percorsi

Il modulo legge i tuoi percorsi di transfer — non esiste una fonte dati separata per i "percorsi popolari". Sei tu a decidere quali percorsi sono popolari spuntando una casella.

### 1. Definisci i tuoi percorsi

Vai su **MHM Rentiva → Località** e apri la scheda **Percorsi**. Crea o modifica i percorsi nel modo consueto: scegli partenza e arrivo, imposta distanza e durata, scegli un metodo di prezzo (prezzo fisso o al chilometro) e inserisci il prezzo. Consulta [Percorsi di transfer](../transfer-routes.md).

### 2. Fissa i percorsi che vuoi in homepage

Il modulo del percorso contiene una casella di spunta:

> **In vetrina**
>
> Mostrato per primo nella sezione dei percorsi popolari.

Spunta la casella e salva. Il percorso ora riporta l'etichetta "In vetrina" nell'elenco dei percorsi ed è fissato in cima alla sezione Percorsi popolari su ogni superficie che renderizza lo shortcode/blocco/widget. Sulla scheda, i visitatori vedono l'etichetta "In evidenza".

La cache transient (TTL di 1 ora) viene invalidata automaticamente a ogni salvataggio ed eliminazione, quindi le modifiche diventano visibili alla successiva richiesta di pagina.

## Uso nel frontend

### Shortcode

Inserisci lo shortcode in qualsiasi pagina o articolo:

```shortcode
[rentiva_popular_routes]
```

Questo renderizza la configurazione predefinita — sei schede, tre colonne su desktop, ordinamento "in evidenza per prime", tutte le opzioni di visibilità attive, tema chiaro.

Un esempio più configurato:

```shortcode
[rentiva_popular_routes
    columns="3"
    limit="6"
    order="featured"
    heading="Popüler Transfer Rotaları"
    subheading="En çok tercih edilen güzergahlar"
    filter_origin_city="Istanbul"
    show_view_all="true"]
```

### Blocco Gutenberg

Aggiungi il blocco **MHM Popular Transfer Routes** dall'inseritore di blocchi (categoria: Widget). I controlli dell'Inspector sono raggruppati in quattro pannelli:

| Pannello | Controlli |
| :--- | :--- |
| Layout | Colonne (2/3/4), numero massimo di schede, tema (chiaro/scuro) |
| Intestazione | Titolo, sottotitolo, interruttore "Mostra tutti", URL personalizzato per "Mostra tutti" |
| Ordinamento e filtri | Ordinamento (5 opzioni), interruttore solo fissate, filtro città di origine, filtro tipo di origine |
| Visualizzazione scheda | Mostra durata, mostra distanza, mostra nota sul traffico, mostra prezzo di partenza, simbolo della valuta |

Il blocco usa `ServerSideRender`, quindi l'anteprima nell'editor corrisponde esattamente al frontend.

### Widget Elementor

Aggiungi il widget **MHM Popular Routes** dal pannello di Elementor (categoria: MHM Rentiva). Sono disponibili le stesse quattro sezioni di controlli, oltre ai controlli di stile standard del contenitore di Elementor (margine, padding, colore, tipografia).

## Riferimento degli attributi

Tutti i 16 attributi accettano la forma canonica snake_case (usata dallo shortcode) e un alias camelCase (usato dal blocco / widget). Il CAM (Canonical Attribute Mapper) del plugin normalizza entrambe nella stessa forma interna.

| Attributo | Predefinito | Tipo | Scopo |
| :--- | :--- | :--- | :--- |
| `limit` | `6` | int (1-50) | Numero massimo di schede renderizzate. |
| `columns` | `3` | enum | Colonne della griglia su desktop: `2`, `3` o `4`. Su tablet sempre 2, su mobile sempre 1. |
| `order` | `featured` | enum | `featured` / `price_asc` / `price_desc` / `alphabetical` / `newest` |
| `heading` | "Percorsi popolari" | string | Titolo della sezione (traducibile). |
| `subheading` | "I percorsi di transfer VIP più richiesti" | string | Sottotitolo della sezione (traducibile). |
| `show_view_all` | `true` | bool | Mostra il link "Cerca transfer" nell'intestazione della sezione. |
| `view_all_url` | vuoto | url | Sovrascrive la destinazione del link. Se vuoto, viene usato il filtro `mhmrentiva_popular_routes_view_all_url`; se anche questo è vuoto, il link viene nascosto. |
| `show_duration` | `true` | bool | Renderizza la riga "Circa X min" su ogni scheda. |
| `show_distance` | `true` | bool | Renderizza la riga "X km" su ogni scheda. |
| `show_traffic_note` | `true` | bool | Renderizza l'avviso "Può variare in base al traffico". |
| `show_price` | `true` | bool | Renderizza la riga del prezzo di partenza su ogni scheda. |
| `currency_symbol` | `₺` | string | Prefisso del prezzo (un singolo carattere o un codice breve). |
| `filter_origin_city` | vuoto | string | Mostra solo i percorsi la cui località di origine si trova in questa città (senza distinzione tra maiuscole e minuscole). |
| `filter_origin_type` | vuoto | enum | Mostra solo i percorsi la cui origine è di questo tipo — un tipo di località memorizzato: `airport` / `hotel` / `port` / `station` / `city_center` / `hospital`, oppure un tipo personalizzato che hai aggiunto. Da Pro 6.3.0 gli editor elencano questi tipi; le vecchie opzioni fisse `train` e `marina` non corrispondevano a nessuna località e sono state rimosse. |
| `featured_only` | `false` | bool | Renderizza solo i percorsi che hanno **In vetrina** spuntato. |
| `theme` | `light` | enum | `light` / `dark` (il tema chiaro è il predefinito testato in produzione). |

### Dettagli sull'ordinamento

- **`featured`** — prima i percorsi fissati (in ordine `created_at DESC` all'interno dell'insieme fissato), poi i percorsi non fissati (anch'essi `created_at DESC`). Questo è il valore predefinito e l'ordinamento previsto per la vetrina.
- **`price_asc`** / **`price_desc`** — ordina in base a `min_price` (prezzo calcolato) o `base_price` (prezzo fisso) in ordine crescente o decrescente.
- **`alphabetical`** — ordina per nome dell'origine, poi per nome della destinazione.
- **`newest`** — puro `created_at DESC` indipendentemente dallo stato di fissaggio.

### Icone del tipo di origine

Nella parte superiore della scheda, accanto alla città, un'icona indica il tipo della località di origine:

| Tipo | Icona predefinita |
| :--- | :--- |
| `airport` | ✈️ |
| `station` | 🚆 |
| `hotel` | 🏨 |
| `port` | ⛵ |
| `city_center` | 🏙️ |
| (altro) | ↗ |

Sovrascrivi l'associazione con il filtro `mhmrentiva_popular_routes_type_icon` (vedi Punti di estensione per sviluppatori più sotto).

## Cosa mostra una scheda

Ogni scheda è un unico link. Dall'alto verso il basso mostra:

- l'icona del tipo di origine e la sua città (in maiuscolo), e un'etichetta **In evidenza** sui percorsi in vetrina;
- il percorso nella forma "da — a";
- la durata approssimativa e la distanza (quando sono attivate);
- **A partire da** e il prezzo (quando il prezzo è attivato);
- **Vedi i veicoli →**.

## Comportamento al clic sulla scheda — precompilazione tramite deep link

Ogni scheda è racchiusa in un elemento `<a>`. Facendo clic si arriva alla pagina di ricerca transfer (determinata tramite filtri, vedi sotto) con `origin_id` e `destination_id` scelti aggiunti come parametri di query:

```
.../transfer/?origin_id=73&destination_id=76
```

Lo shortcode di ricerca transfer legge questi parametri di query e preseleziona le opzioni corrispondenti nei suoi elenchi. Il visitatore vede:

> **Da:** Istanbul Airport (IST)
> **Punto di arrivo:** Taksim Office
> **Data:** _(vuoto — lo inserisce il visitatore)_
> **Ora:** 10:00

…e deve solo aggiungere la data e inviare. Il percorso da "clic su una scheda in homepage" a "vedere i risultati" richiede due interazioni invece di quattro.

La precompilazione è **retrocompatibile**: una pagina di ricerca transfer caricata senza parametri di query si comporta esattamente come prima della v4.34.1. La modifica è puramente additiva.

## Punti di estensione per sviluppatori

### Markup della scheda

Le schede usano le classi `.rvs-transfer-routes`, `.rvs-transfer-routes__grid` e `.rvs-transfer-route` (con `.rvs-transfer-route__line`, `__meta` e `__go`). Le vecchie classi `mhm-popular-route-card*` e `mhm-popular-route-duration|distance` non esistono più: il CSS personalizzato o un tema che le usa deve essere aggiornato.

### `mhmrentiva_popular_routes_view_all_url`

Filtro per la destinazione del **link nell'intestazione della sezione** (link "Cerca transfer"). Restituito da `resolve_view_all_url()`.

```php
add_filter('mhmrentiva_popular_routes_view_all_url', function ($url) {
    return home_url('/transfer/');
});
```

Quando questo filtro restituisce un valore vuoto, il link nell'intestazione della sezione viene nascosto — utile per le installazioni che non hanno ancora una pagina di ricerca transfer.

### `mhmrentiva_popular_routes_search_url`

Filtro per l'URL di base della **destinazione del clic sulla scheda** (introdotto nella v4.34.1). È indipendente dal link nell'intestazione della sezione, quindi i temi possono indirizzarli a pagine diverse.

```php
add_filter('mhmrentiva_popular_routes_search_url', function ($url) {
    return home_url('/transfer-search/');
});
```

Se vuoto, ripiega sul filtro `mhmrentiva_popular_routes_view_all_url`, che a sua volta ripiega su `home_url('/transfer/')`.

### `mhmrentiva_popular_routes_type_icon`

Filtra l'icona del tipo di origine. Riceve l'icona predefinita e lo slug del tipo.

```php
add_filter('mhmrentiva_popular_routes_type_icon', function ($icon, $type) {
    if ($type === 'airport') {
        return '🛫';
    }
    return $icon;
}, 10, 2);
```

Utile quando l'identità del brand richiede emoji diverse o brevi glifi testuali.

### `TransferRouteProvider::get_popular_routes()`

La classe repository fa parte dell'API semi-pubblica. Accetta un array di argomenti sanificato e restituisce oggetti percorso con i dati di origine/destinazione uniti. I temi che vogliono renderizzare un proprio markup per le schede possono chiamarla direttamente:

```php
$routes = \MHMRentiva\Admin\Transfer\Engine\TransferRouteProvider::get_popular_routes([
    'limit'              => 6,
    'order'              => 'featured',
    'featured_only'      => false,
    'filter_origin_city' => 'Istanbul',
    'filter_origin_type' => 'airport',
]);

foreach ($routes as $route) {
    // $route->origin_name, $route->destination_name, $route->min_price,
    // $route->is_featured, $route->origin_type, etc.
}
```

Il risultato della query viene memorizzato in cache transient per 1 ora. Chiamare `TransferRouteProvider::clear_cache()` invalida tutte le varianti in cache — il salvataggio o l'eliminazione di un percorso lo fa automaticamente.

## Comportamento Lite vs Pro

Il Transfer VIP, e con esso questo shortcode, è incluso in MHM Rentiva Pro e si attiva con qualsiasi licenza Pro attiva. Non c'è un limite di percorsi: l'amministratore può definire tutti i percorsi necessarie e la sezione renderizza tante schede quante ne richiede l'attributo `limit` (predefinito 6, massimo 50). Senza una licenza Pro attiva il tag non renderizza nulla.

## Stato vuoto

Se nessun percorso supera il filtro di idoneità (entrambi gli estremi `is_active=1` E `allow_transfer=1`, più eventuali filtri forniti dall'utente), la sezione non renderizza **assolutamente nulla** — nessun segnaposto "Prossimamente...", nessuna griglia vuota, nessun rumore nella console. Le nuove installazioni appaiono pulite; quelle già popolate mostrano solo ciò che hanno.

È una scelta voluta. Una sezione presente ma vuota sembra rotta; una sezione assente è invisibile.

## Vedi anche

- [Note di rilascio v4.34.0](/blog/rentiva-v4.34.0-release) — introduzione originale della funzionalità
- [Note di rilascio v4.34.1](/blog/rentiva-v4.34.1-release) — schede cliccabili + precompilazione tramite deep link
- [Note di rilascio v4.34.2](/blog/rentiva-v4.34.2-release) — hotfix per lo stile delle icone delle schede transfer
- [Shortcode di ricerca transfer](./transfer-search) — il modulo a cui rimandano i deep link di Percorsi popolari
- [Shortcode dei risultati transfer](./transfer-results) — la pagina dei risultati renderizzata dopo l'invio della ricerca
- [Modulo Transfer VIP](../vip-transfer) — guida operativa per la funzionalità transfer nel suo complesso

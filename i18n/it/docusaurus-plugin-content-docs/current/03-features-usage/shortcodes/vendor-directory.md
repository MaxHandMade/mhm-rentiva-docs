---
title: "Directory dei venditori"
description: "Guida all'uso e riferimento tecnico per il modulo Vendor Directory: catalogo pubblico dei venditori attivi con filtri per città, badge e valutazione."
sidebar_position: 27
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina documenta il modulo Vendor Directory, il catalogo pubblico riservato a Pro disponibile in `/vendors/` (EN) / `/bayiler/` (TR), che elenca tutti i venditori attivi con filtri per città, badge e valutazione minima. Tratta l'uso operativo, il riferimento degli attributi, schema/SEO e i punti di estensione per sviluppatori.

Introdotto nella [v4.38.0](/blog/rentiva-v4.38.0-release); la parità del ciclo di vita del conteggio veicoli, la correzione strict-type della paginazione e le protezioni di parità SEO/cache sono arrivate nella [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 🗂️ Directory dei venditori

## Contenuti
- Cos'è questo modulo
- Struttura degli URL (`/vendors/` EN, `/bayiler/` TR)
- Uso nel frontend (shortcode / blocco Gutenberg / widget Elementor)
- Interfaccia dei filtri (città, badge, valutazione minima, ordinamento)
- Paginazione
- Riferimento degli attributi (8 attributi)
- JSON-LD Schema.org `ItemList` + `BreadcrumbList`
- Strategia di cache (transient di 30 minuti + invalidazione con prefisso wildcard)
- Punti di estensione per sviluppatori (5 filter hook + kill switch `seo_disable`)
- Doppio controllo Pro
- Stati vuoti

La Vendor Directory completa il ciclo di scoperta del marketplace. Le pagine profilo esistono (introdotte nella [v4.37.0](/blog/rentiva-v4.37.0-release)), ma non sono raggiungibili senza un elenco. La directory è proprio quell'elenco: renderizzato lato server, funzionante senza JS, orientato alla SEO, in stile Dokan.

## Cos'è questo modulo

Una **superficie di scoperta per i venditori**, parallela a ciò che `[rentiva_vehicles_grid]` è per i veicoli. Di solito i clienti non conoscono in anticipo i nomi dei venditori; vogliono scorrere un elenco, filtrare per località e aprire un profilo. La Vendor Directory è quell'elenco da scorrere, con una struttura comprensibile anche per i crawler e gli screen reader.

Tre superfici di rendering condividono un unico renderer canonico (contratto di Render Parity):

| Superficie | Identificatore |
| :--- | :--- |
| Shortcode | `[rentiva_vendor_directory]` |
| Blocco Gutenberg | `mhm-rentiva/vendor-directory` (con titolo "MHM Vendor Directory") |
| Widget Elementor | `mhmrentiva_vendor_directory` (con titolo "MHM Vendor Directory") |

Il blocco e il widget delegano allo shortcode tramite `do_shortcode()`. Qualunque cosa renderizzi lo shortcode, il blocco e il widget la renderizzano in modo identico: nessun doppio percorso di codice.

Oltre al posizionamento manuale, il modulo registra una **regola di rewrite** che fornisce automaticamente un wrapper a pagina intera su `/{base}/`, senza bisogno di una pagina WordPress.

## Struttura degli URL

Il segmento base è traducibile:

| Lingua | URL |
| :--- | :--- |
| EN (predefinito) | `/vendors/` |
| TR | `/bayiler/` (traduzione `.po` di `_x('vendors', 'URL slug', ...)`) |
| Personalizzato | Sovrascrivilo con il filtro `mhmrentiva_vendor_directory_url_base` |

La base è affiancata (ma separata) alla base del Vendor Profile: il profilo riguarda un singolo venditore con un gruppo di cattura per lo slug (`/vendor/{slug}/`), mentre la directory usa solo la base (`/vendors/`).

Lo stato di filtri, ordinamento e paginazione viene trasmesso nella query string:

```
/vendors/?city=Istanbul&badge=verified&min_rating=4&sort=rating&paged=2
```

Ogni combinazione è un URL unico e indicizzabile: i motori di ricerca scansionano l'intera matrice dei filtri.

## Uso nel frontend

### Posizionamento manuale (pagina o articolo)

Inserisci lo shortcode in qualsiasi pagina:

```shortcode
[rentiva_vendor_directory]
```

Questo renderizza la configurazione predefinita: 12 venditori per pagina, ordinamento per valutazione decrescente, tutte le sezioni dell'interfaccia visibili.

Esempio configurato:

```shortcode
[rentiva_vendor_directory
    per_page="12"
    default_sort="rating"
    show_filter_bar="yes"
    show_breadcrumb="yes"
    show_pagination="yes"
    empty_message="Şu an aktif bayi bulunmuyor."]
```

### Blocco Gutenberg

Aggiungi il blocco **MHM Vendor Directory** dall'inseritore (categoria: Widget). I controlli dell'Inspector espongono ogni attributo dello shortcode tramite i pannelli dell'Inspector.

### Widget Elementor

Aggiungi il widget **MHM Vendor Directory** dal pannello di Elementor (categoria: MHM Rentiva). I controlli in parità automatica corrispondono agli attributi dello shortcode.

## Interfaccia dei filtri

La barra dei filtri predefinita è una riga orizzontale con quattro menu a discesa `<select>` + un pulsante di invio "Applica" (`<form method="get">`). Ogni controllo è un elemento HTML nativo: il modulo funziona senza JavaScript. Il livello JS (quando attivo) aggiunge un invio automatico opzionale sull'evento `change` come miglioramento progressivo.

| Controllo | Parametro di query | Opzioni |
| :--- | :--- | :--- |
| Città | `city` | Tutte le città (sedi dei venditori ∪ luoghi di ritiro dei veicoli, senza duplicati) |
| Badge | `badge` | Tutti i venditori / Solo verificati / Solo nuovi |
| Valutazione minima | `min_rating` | Tutte le valutazioni / 3+ stelle / 4+ stelle / 5 stelle |
| Ordina | `sort` | Valutazione più alta (predefinito) / Più recenti / A → Z |

Su dispositivi mobili (≤600px), la barra dei filtri si riduce a due pulsanti ("Filtra (N)" + "Ordina") che aprono un pannello a schermo intero tramite un elemento nativo `<details>`, sempre senza bisogno di JS.

### Ordinamento predefinito: valutazione decrescente con spareggio per data più recente

L'ordinamento per valutazione decrescente è quello predefinito perché mostra per primi i venditori migliori. I venditori senza valutazioni (o con valutazioni identiche) vengono spareggiati in base a `user_registered` decrescente: a parità di valutazione, gli account più recenti compaiono sopra quelli più vecchi, così un marketplace giovane non sembra fermo.

## Cosa mostra la directory

Ogni scheda mostra la foto del venditore, il nome, la città e il numero di veicoli, l'etichetta **Venditore verificato** o **Nuovo venditore**, la valutazione con il numero di recensioni e **Visualizza profilo →**. Sotto la griglia una nota spiega il badge: *il badge "Venditore verificato" viene assegnato alle aziende che sono venditori da almeno N giorni, hanno un punteggio di affidabilità di almeno N e almeno N noleggi completati; gli altri vengono mostrati come "Nuovo venditore"* (valori predefiniti 180 giorni, 80 e 10; puoi impostarli in **Impostazioni > Marketplace dei venditori**). Un venditore ha bisogno di un indirizzo di profilo pubblico per essere collegato; senza di esso viene mostrato come una scheda semplice. Un venditore ottiene quell'indirizzo quando approvi la sua candidatura.

## Paginazione

Paginazione classica con numeri di pagina (pulsanti precedente e successivo e *Pagina 1 / 3*): parametro di query `?paged=N`, senza AJAX. Il valore predefinito è 12 per pagina (4 colonne × 3 righe su desktop, 2 × 6 su tablet, 1 × 12 su mobile). Il selettore `.current` è circoscritto sotto `.mhm-vendor-directory-pagination` per evitare che le regole `.current` del tema ne prendano il controllo dello stile (verificato nei test di regressione dalla [v4.38.1](/blog/rentiva-v4.38.1-release)).

## Riferimento degli attributi

Tutti i 9 attributi accettano la forma canonica snake_case (usata dallo shortcode) e un alias camelCase (usato dal blocco / widget).

| Attributo | Predefinito | Tipo | Scopo |
| :--- | :--- | :--- | :--- |
| `per_page` | `12` | int (1-50) | Schede per pagina. Limitato all'intervallo. |
| `default_sort` | `rating` | enum | Ordinamento predefinito quando `?sort=` è assente. Opzioni: `rating`, `newest`, `alpha`. |
| `show_filter_bar` | `yes` | bool | Renderizza la barra dei filtri sopra la griglia. |
| `show_breadcrumb` | `yes` | bool | Renderizza il breadcrumb `Anasayfa › Bayiler` del plugin (disattivato automaticamente quando è attivo un plugin SEO; vedi Schema/SEO più avanti). |
| `show_pagination` | `yes` | bool | Renderizza la navigazione con i numeri di pagina in fondo alla griglia. |
| `show_heading` | `no` | bool | Renderizza l'intestazione **Venditori** della pagina con un pulsante **Diventa venditore** accanto (il pulsante porta al modulo di candidatura ed è mostrato solo ai visitatori che possono candidarsi). La pagina automatica `/vendors/` lo attiva. |
| `empty_message` | vuoto | string | Sovrascrive il testo "No vendors matched these criteria." (ramo vuoto del risultato dei filtri). |
| `class` | vuoto | string | Classe/i CSS aggiuntive sul wrapper. Sono accettati più token; ognuno viene sanificato singolarmente. |
| `id` | vuoto | string | ID DOM sull'elemento wrapper. Sanificato tramite `sanitize_html_class()`. |

## JSON-LD Schema.org `ItemList` + `BreadcrumbList`

Il modulo emette due blocchi `<script type="application/ld+json">` in `<head>` per la pagina della directory:

- **`ItemList`**: elenco ordinato degli URL dei profili dei venditori (solo la pagina renderizzata, non l'intero insieme di risultati, per mantenere limitato il payload).
- **`BreadcrumbList`**: il percorso `Home › Vendors`, che rispecchia il breadcrumb visibile.

La codifica JSON usa `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES`: i caratteri turchi vengono preservati e le iniezioni ostili di `</script>` vengono codificate in esadecimale.

### Rilevamento dei plugin SEO: si fa da parte automaticamente

Sia l'emissione del JSON-LD sia il breadcrumb visivo sono **inattivi quando è attivo uno dei principali plugin SEO**. Il set di rilevamento:

- Yoast SEO (costante `WPSEO_VERSION` o classe `WPSEO_Frontend`)
- Rank Math (costante `RANK_MATH_VERSION` o classe `RankMath`)
- All in One SEO (costante `AIOSEO_VERSION` o classe `AIOSEO\Plugin\AIOSEO`)
- SEOPress (costante `SEOPRESS_VERSION`)
- The SEO Framework (costante `THE_SEO_FRAMEWORK_VERSION`)
- SmartCrawl (costante `SMARTCRAWL_VERSION` o classe `Smartcrawl_Init`)

Google penalizza gli schema duplicati e questi plugin hanno interfacce di impostazione più ricche della nostra, quindi lasciamo a loro il compito. Il rilevamento viene eseguito sia nel return anticipato di `register()` (dalla [v4.38.1](/blog/rentiva-v4.38.1-release)) sia in ogni callback come secondo livello difensivo (nel caso in cui un plugin SEO venga caricato dopo l'esecuzione del nostro collegamento).

Il titolo della pagina (predefinito: `Vendors — {site name}`) e la meta description (predefinita: `Discover all our vendors. {N} vendors · {M} vehicles`) seguono lo stesso rilevamento: vengono emessi solo quando non è attivo alcun plugin SEO. Puoi sovrascrivere entrambi i valori predefiniti tramite filtro (vedi Punti di estensione per sviluppatori).

## Strategia di cache

Ogni combinazione unica di filtro + ordinamento + pagina viene memorizzata in un transient con un TTL di 30 minuti:

```
mhmrentiva_vendor_dir_{md5(query_args)}
```

L'invalidazione è un **sottoinsieme dell'invalidatore del Vendor Profile**: solo i campi che influiscono sull'elenco della directory attivano uno svuotamento:

- modifica dello user_meta `_mhmrentiva_vendor_status` (attivo ↔ sospeso)
- modifica dello user_meta `_mhmrentiva_vendor_city` (menu a discesa del filtro + insieme di risultati per città)
- modifica dello user_meta `_mhmrentiva_vendor_reliability_score` (gruppi del filtro badge)
- `save_post_mhmrentiva_vehicle` (l'aggiunta/rimozione di veicoli modifica vehicle_count + l'insieme delle città)
- `mhmrentiva_vehicle_lifecycle_changed` (attivo/ritirato/in pausa influisce sull'inclusione)
- `transition_comment_status` (l'approvazione di una recensione modifica l'aggregato delle valutazioni)
- `profile_update` (la modifica del nome visualizzato influisce sull'etichetta della scheda + ordinamento alfabetico)

Le modifiche alla biografia e i caricamenti dell'avatar **non vengono invalidati di proposito**: le schede della directory non mostrano questi campi, quindi uno svuotamento in quei casi sarebbe lavoro sprecato. La cache si basa su un `DELETE` SQL con prefisso wildcard (una sola query elimina in un colpo tutte le varianti in cache).

Quando lo stato del ciclo di vita non cambia davvero, l'invalidatore non fa nulla (in parità con il no-op sullo stato dei commenti dalla [v4.38.1](/blog/rentiva-v4.38.1-release)): i nuovi salvataggi dei veicoli senza transizioni del ciclo di vita non vanificano la cache.

## Punti di estensione per sviluppatori

### `mhmrentiva_vendor_directory_url_base`

Sovrascrive il segmento base dell'URL. Utile per slug personalizzati del marketplace.

```php
add_filter('mhmrentiva_vendor_directory_url_base', function ($base) {
    return 'firmalar';
});
```

Il monitor dei cambi di lingua rileva il nuovo valore e svuota automaticamente le regole di rewrite.

### `mhmrentiva_vendor_directory_per_page`

Sovrascrive il limite per pagina dall'esterno dello shortcode. Ti permette di impostare una regola valida per tutto il sito senza modificare ogni istanza di blocco/widget.

```php
add_filter('mhmrentiva_vendor_directory_per_page', function () {
    return 24;
});
```

### `mhmrentiva_vendor_directory_empty_message`

Filtra il testo "nessun venditore trovato". Due contesti:

- Risultato dei filtri vuoto (l'utente ha filtrato fino a zero corrispondenze)
- Zero in tutto il sito (nessun venditore attivo da nessuna parte)

Sovrascrivi in base al contesto:

```php
add_filter('mhmrentiva_vendor_directory_empty_message', function ($message, $context) {
    if ($context === 'site_wide_zero') {
        return 'Henüz kayıtlı bayimiz yok. Yakında!';
    }
    return $message;
}, 10, 2);
```

### `mhmrentiva_vendor_directory_page_title`

Sovrascrive il titolo della pagina (predefinito: `Vendors — {site name}`). Restituito da `VendorDirectorySeo::build_title()`. Inattivo quando è attivo un plugin SEO.

### `mhmrentiva_vendor_directory_meta_description`

Sovrascrive la meta description. Il filtro riceve tre argomenti (testo predefinito, numero di venditori, numero di veicoli), così puoi creare un testo adatto al contesto.

```php
add_filter('mhmrentiva_vendor_directory_meta_description',
    function (string $default, int $vendor_count, int $vehicle_count): string {
        return sprintf(
            'Antalya rent-a-car marketplace — %d aktif bayi, %d araç.',
            $vendor_count,
            $vehicle_count
        );
    },
    10,
    3
);
```

### `mhmrentiva_vendor_directory_seo_disable`

Kill switch globale sia per il JSON-LD dello schema sia per l'emissione di titolo/descrizione. Restituisce `false` per impostazione predefinita; impostalo su `true` per disattivarli completamente (di solito perché il tuo tema gestisce i metadati della directory a modo suo).

```php
add_filter('mhmrentiva_vendor_directory_seo_disable', '__return_true');
```

## Doppio controllo Pro

La Vendor Directory è una **funzionalità solo Pro**: richiede il flag `vendor_marketplace`. Gli utenti Lite incontrano due controlli:

1. **Controllo in fase di dispatch**: l'handler `template_redirect` restituisce un 404 di WordPress per le richieste `/{base}/` quando `Mode::canUseVendorMarketplace()` è false. L'utente vede la pagina 404 del tema.
2. **Controllo in fase di rendering**: l'uso manuale dello shortcode da parte degli utenti Lite (blocco / widget / shortcode in una pagina) restituisce una stringa vuota. Nessuna finestra di upsell, nessun log di errore, nessun HTML renderizzato a metà.

Gli inviti all'aggiornamento si trovano su `/pricing` e nello shortcode esistente `[mhmrentiva_pricing_table]`.

## Stati vuoti

| Stato | Rendering |
| :--- | :--- |
| Risultato dei filtri vuoto (esistono venditori attivi, ma i filtri li escludono tutti) | "Bu kriterlere uyan bayi bulunamadı." + link "Filtreleri Temizle" che riporta a `/{base}/` |
| Zero in tutto il sito (nessun venditore attivo da nessuna parte) | "Henüz kayıtlı bayimiz yok. Yakında!" — sovrascrivibile tramite filtro |
| Utente Lite | 404 di WordPress (controllo di dispatch) o stringa vuota (posizionamento manuale) |

## Vedi anche

- [Note di rilascio v4.38.0](/blog/rentiva-v4.38.0-release): introduzione originale della funzionalità
- [Note di rilascio v4.38.1](/blog/rentiva-v4.38.1-release): parità del ciclo di vita del conteggio veicoli, correzione strict-type della paginazione, protezioni di parità SEO/cache
- [Shortcode del profilo pubblico del venditore](./vendor-profile): la pagina di destinazione a cui rimanda ogni scheda della directory
- [Shortcode del modulo di candidatura venditore](./vendor-apply): il modulo di onboarding
- [Onboarding dei venditori](/docs/vendor/onboarding): come i venditori entrano nella directory

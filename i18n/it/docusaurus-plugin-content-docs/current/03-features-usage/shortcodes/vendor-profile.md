---
title: "Profilo pubblico del venditore"
description: "Guida all'uso e riferimento tecnico del modulo Profilo pubblico del venditore: shortcode, blocco Gutenberg e widget Elementor."
sidebar_position: 26
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funzionalità Pro
Questa pagina documenta una funzionalità dell'add-on **MHM Rentiva Pro**. Non fa parte dell'edizione gratuita
Lite su WordPress.org e richiede Pro installato insieme a Lite, oltre a una licenza valida.
Consulta [Edizioni — Lite vs Pro](/docs/) per la suddivisione completa, oppure ottieni Pro su [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Scopo
Questa pagina documenta il modulo Profilo pubblico del venditore, la pagina pubblica di fiducia su cui arrivano i clienti prima di prenotare con un venditore. Copre l'uso operativo, il riferimento completo degli attributi, il comportamento di schema/SEO e i punti di estensione per gli sviluppatori.

Introdotto nella [v4.37.0](/blog/rentiva-v4.37.0-release); collegamento del filtro del badge + fallback dei meta delle recensioni aggiunti nella [v4.37.1](/blog/rentiva-v4.37.1-release); rifinitura UX (avatar, miniature dei veicoli, rilevamento SEO, breakpoint mobile) nella [v4.37.2](/blog/rentiva-v4.37.2-release); correzione della collisione nella modifica dello slug da amministrazione nella [v4.38.1](/blog/rentiva-v4.38.1-release).
:::

# 👤 Profilo pubblico del venditore

## Indice
- Che cos'è questo modulo
- Struttura degli URL (`/vendor/{slug}/` EN, `/bayi/{slug}/` TR)
- Flusso di lavoro amministrativo — slug, avatar, idoneità al badge
- Uso nel frontend (shortcode / blocco Gutenberg / widget Elementor)
- Riferimento degli attributi (12 attributi)
- JSON-LD Schema.org `LocalBusiness` + rilevamento dei plugin SEO
- Punti di estensione per sviluppatori (6 filter hook)
- Comportamento Lite vs Pro
- Stati vuoti

Il modulo Profilo pubblico del venditore offre a ogni venditore approvato una pagina di fiducia dedicata, con un URL pulito e condivisibile. I visitatori possono vedere in anteprima l'identità del venditore, lo stato del badge, una panoramica della flotta, le recensioni recenti e la località prima di prenotare, colmando il divario di fiducia tra "vedo un veicolo che mi piace" e "sono disposto a inviare i miei dati a questa persona".

## Che cos'è questo modulo

Una **superficie di conversione per il marketplace**, non un pannello di amministrazione. Il modulo di candidatura del venditore (`[rentiva_vendor_apply]`) gestisce l'onboarding; la pagina Pannello venditore (MHM Rentiva Pro 6.2.0+) gestisce le operazioni. Il Profilo pubblico del venditore è la vista pubblica in sola lettura che il cliente vede quando fa clic su "visualizza venditore" nella scheda di un veicolo o quando arriva tramite ricerca/condivisione.

Tre superfici di rendering condividono un unico renderer canonico (contratto di parità di rendering):

| Superficie | Identificatore |
| :--- | :--- |
| Shortcode | `[rentiva_vendor_profile]` |
| Blocco Gutenberg | `mhm-rentiva/vendor-profile` (intitolato "MHM Vendor Profile") |
| Widget Elementor | `mhmrentiva_vendor_profile` (intitolato "MHM Vendor Profile") |

Il blocco e il widget delegano allo shortcode tramite `do_shortcode()`. Qualunque cosa visualizzi lo shortcode, il blocco e il widget la visualizzano in modo identico: nessun doppio percorso di codice.

Oltre al posizionamento manuale, il modulo registra una **regola di rewrite** che serve automaticamente un wrapper a pagina intera su `/{base}/{slug}/`. Una volta che a un venditore è assegnato uno slug (manuale o generato automaticamente), la pagina è raggiungibile senza che tu debba creare una pagina WordPress apposita.

## Struttura degli URL

Il segmento di base è traducibile:

| Lingua | URL |
| :--- | :--- |
| EN (predefinita) | `/vendor/{slug}/` |
| TR | `/bayi/{slug}/` (`.po` traduzione di `_x('vendor', 'URL slug', ...)`) |
| Personalizzata | Sovrascrivi con il filtro `mhmrentiva_vendor_profile_url_base` |

Lo slug è sempre ASCII (latino) — `sanitize_title(remove_accents($display_name))`. I segni diacritici turchi nel nome visualizzato (ad es. "Akif Ötömötiv Şirketi") vengono convertiti in ASCII (`akif-otomotiv-sirketi`), così l'URL è sicuro in ogni browser, client e-mail e destinazione di condivisione legacy.

Le modifiche dello slug generano un **reindirizzamento 301** permanente dal vecchio URL: lo slug precedente viene aggiunto a un meta di cronologia limitato a 10 voci, e `VendorProfileRewrite::handle_request()` riconosce i vecchi slug e reindirizza a quello attuale.

## Flusso di lavoro amministrativo

### 1. Slug e avatar — profilo utente del venditore

Vai su **Utenti → Modifica utente** per il venditore. Sotto "Impostazioni venditore MHM Rentiva" compaiono tre nuovi campi:

- **Filiale/località predefinita** — operativo, non collegato al profilo pubblico.
- **Avatar del venditore** — caricamento personalizzato tramite la libreria media di WP. Se vuoto, il profilo pubblico ricorre a Gravatar (in base all'e-mail) e infine a un avatar SVG deterministico con le iniziali derivato dal nome visualizzato (salvato come file in `uploads/mhm-rentiva-avatars/`; se non è possibile scrivere negli upload, viene usato l'avatar predefinito di WordPress) (così ogni venditore ottiene un'immagine identificativa distinta, indipendente dal tema e senza la sagoma anonima).
- **Slug URL del profilo pubblico** — impostalo manualmente o lascialo vuoto per la generazione automatica dal nome visualizzato. Modificarlo crea automaticamente un reindirizzamento 301 dal vecchio URL.

Il salvataggio passa attraverso `VendorSlugManager::change_slug()` (dalla [v4.38.1](/blog/rentiva-v4.38.1-release)), così i suffissi anti-collisione (`-2`, `-3`, ...) vengono applicati automaticamente quando due venditori inviano lo stesso slug grezzo.

### 2. Idoneità al badge — automatica

Il badge "✓ Venditore verificato" è interamente basato su soglie. Un venditore è verificato quando sono soddisfatte **tutte e tre** le condizioni:

| Soglia | Predefinito | Chiave dell'impostazione |
| :--- | :--- | :--- |
| Anzianità dell'account (giorni dall'approvazione) | 180 | `vendor_badge_min_age_days` |
| Punteggio di affidabilità (0-100) | 80 | `vendor_badge_min_score` |
| Prenotazioni completate (totali) | 10 | `vendor_badge_min_completed_bookings` |

Regolale in **MHM Rentiva → Impostazioni → Marketplace dei venditori** (oppure sovrascrivile per singolo venditore con il filtro `mhmrentiva_vendor_badge_eligibility`, vedi Punti di estensione per sviluppatori).

I venditori che non hanno raggiunto tutte e tre le soglie ricevono invece l'etichetta "Yeni Bayi": una presentazione positiva per i nuovi account, senza alcun segnale negativo in nessuna direzione.

### 3. Bio, città — copiate dall'onboarding

La sezione "Info" legge da `_mhmrentiva_vendor_bio` (raccolto durante l'onboarding). La riga "📍 Città · Membro AAAA" nella sezione principale legge da `_mhmrentiva_vendor_city` e `_mhmrentiva_vendor_approved_at`. I venditori possono aggiornare entrambi dalla propria dashboard in qualsiasi momento: le modifiche invalidano automaticamente la cache transient di 1 ora.

## Uso nel frontend

### Posizionamento manuale (pagina o articolo)

Nella maggior parte delle installazioni basta la regola di rewrite: lo slug del venditore è sufficiente, non serve creare alcuna pagina. Puoi comunque inserire lo shortcode ovunque:

```shortcode
[rentiva_vendor_profile slug="akif-otomotiv"]
```

Esempio configurato:

```shortcode
[rentiva_vendor_profile
    slug="akif-otomotiv"
    show_badge="yes"
    show_about="yes"
    show_vehicles="yes"
    max_vehicles="6"
    vehicle_sort="rating-newest"
    show_reviews="yes"
    max_reviews="10"
    show_location="no"]
```

Quando `slug` è vuoto E la pagina è instradata tramite rewrite, lo slug viene letto automaticamente dalla query var `mhmrentiva_vendor_slug`.

### Blocco Gutenberg

Aggiungi il blocco **MHM Vendor Profile** dall'inseritore (categoria: Widget). I controlli dell'Inspector espongono ogni attributo dello shortcode tramite i pannelli dell'Inspector.

### Widget Elementor

Aggiungi il widget **MHM Vendor Profile** dal pannello di Elementor (categoria: MHM Rentiva). I controlli con parità automatica corrispondono agli attributi dello shortcode; i controlli di stile standard del wrapper Elementor (margine, padding, colore, tipografia) avvolgono l'HTML visualizzato.

## Riferimento degli attributi

Tutti i 12 attributi accettano la forma canonica snake_case (usata dallo shortcode) e un alias camelCase (usato dal blocco / widget). Il CAM (Canonical Attribute Mapper) del plugin normalizza entrambe nella stessa forma interna.

| Attributo | Predefinito | Tipo | Scopo |
| :--- | :--- | :--- | :--- |
| `slug` | vuoto | string | Slug del venditore. Se vuoto e la pagina è instradata tramite rewrite, viene letto dalla query var. |
| `show_badge` | `yes` | bool | Mostra l'etichetta "✓ Venditore verificato" / "Yeni Bayi" nella sezione principale. |
| `show_rating` | `yes` | bool | Mostra la barra della valutazione complessiva (★★★★½ 4.6) e il numero di recensioni nella sezione principale. |
| `show_about` | `yes` | bool | Visualizza la sezione Info (nascosta se `_mhmrentiva_vendor_bio` è vuoto). |
| `show_vehicles` | `yes` | bool | Visualizza la sezione con la griglia dei veicoli attivi. |
| `max_vehicles` | `6` | int (1-50) | Numero massimo di schede veicolo visualizzate. Limitato all'intervallo. |
| `vehicle_sort` | `rating-newest` | enum | Ordinamento della griglia dei veicoli. Attualmente un'unica modalità (valutazione DESC, poi `post_date` DESC). |
| `show_reviews` | `yes` | bool | Visualizza la sezione delle recensioni recenti. |
| `max_reviews` | `10` | int (1-50) | Numero massimo di recensioni visualizzate. Ogni recensione rimanda al veicolo di origine. |
| `show_location` | `yes` | bool | Visualizza la sezione dedicata Località (la città). |
| `empty_vehicles_message` | vuoto | string | Sovrascrive il testo "Al momento questo venditore non ha veicoli in elenco.". |
| `empty_reviews_message` | vuoto | string | Sovrascrive il testo "Ancora nessuna recensione.". |
| `class` | vuoto | string | Classi CSS aggiuntive sul wrapper. Sono accettati più token; ciascuno viene sanificato singolarmente. |

### Contratto sulla privacy

Le seguenti chiavi user_meta **non** vengono **mai** visualizzate nel profilo pubblico, nemmeno con combinazioni estreme di attributi:

- `_mhmrentiva_vendor_phone` — raccolto per l'onboarding del venditore, riservato all'amministrazione (contro lo scraping a fini di spam).
- `_mhmrentiva_vendor_iban` — finanziario.
- `_mhmrentiva_vendor_account_holder` — finanziario.
- `_mhmrentiva_vendor_tax_number` — finanziario.

La classe `VendorProfileProvider` consente esplicitamente solo i campi che alimentano l'array di rendering; i campi sensibili non vengono letti. Il docblock del filtro `mhmrentiva_vendor_profile_data` avverte che iniettare valori sensibili tramite questo filtro li esporrebbe nel transient di 1 ora: mantieni le callback del filtro in sola lettura.

## JSON-LD Schema.org `LocalBusiness` + rilevamento dei plugin SEO

Il modulo emette un blocco `<script type="application/ld+json">` con uno schema `LocalBusiness` in `<head>` per ogni pagina di profilo venditore attiva. Campi compilati:

- `@type: LocalBusiness`
- `name` (nome visualizzato, codificato in esadecimale contro l'iniezione di `</script>` — flag JSON_HEX_TAG)
- `url` (URL canonico del profilo)
- `address.addressLocality` (città del venditore, se impostata)
- `aggregateRating` (media ponderata a livello di venditore + numero di recensioni, quando esiste almeno 1 recensione)
- `image` (l'avatar del venditore, se impostato, come indirizzo di file; mai un indirizzo `data:`)

La codifica JSON usa `JSON_HEX_TAG | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES`: i caratteri turchi vengono preservati (`Ö` letterale), le iniezioni ostili di `</script>` vengono codificate in esadecimale.

Il titolo della pagina (`{vendor name} — {site name}`) e la meta description (bio del venditore, troncata a 155 caratteri al confine di una parola) vengono emessi **solo quando non è attivo alcun plugin SEO**. Il rilevamento copre Yoast SEO, Rank Math, AIOSEO, SEOPress, The SEO Framework e SmartCrawl; se uno di questi è attivo, la nostra emissione di titolo/descrizione resta inattiva (Google vieta i metadati duplicati e questi plugin offrono interfacce di impostazione più ricche).

Anche l'output JSON-LD Schema.org cede il passo al filtro del tag canonico del plugin SEO tramite `wpseo_canonical` (Yoast) e `rank_math/frontend/canonical` (Rank Math) con priorità `PHP_INT_MAX - 10`, così l'URL canonico resta coerente.

## Cosa mostra il profilo (6.7.0)

- **Sezione principale:** foto, nome, etichetta (**Venditore verificato** / **Nuovo venditore**), valutazione, città, *Membro dal (anno)*, **Visualizza i veicoli** e, con la licenza dei messaggi, **Fai una domanda**. La domanda va al venditore e resta su questo sito (oppure va al team del sito, con l'aggiunta del nome del venditore, quando le domande dei clienti sono impostate sul sito in **Impostazioni > Messaggi**). Scopri di più in [Messaggi](../messages.md).
- **Veicoli (N):** tutti i veicoli attivi del venditore, compresi quelli che nessuno ha ancora valutato. Vengono mostrati i primi `max_vehicles`; **Mostra altri veicoli (N)** ne aggiunge 24 ogni volta.
- **Recensioni recenti:** il nome di chi recensisce viene abbreviato al nome di battesimo e a un'iniziale, come nella pagina del veicolo.
- **Località:** la città (la sezione è attiva per impostazione predefinita).
- Telefono, IBAN e dati fiscali non vengono mai mostrati. Il venditore modifica la foto, l'indirizzo pubblico, la città e il testo Info in **Il mio profilo** nel pannello del venditore; vedi [Gestione dei venditori](/docs/vendor/vendor-management#vendor-panel).

## Punti di estensione per sviluppatori

### `mhmrentiva_vendor_profile_url_base`

Sovrascrive il segmento di base dell'URL. Utile quando vuoi uno slug personalizzato come `/dealers/` o `/firmalar/` indipendentemente dalla lingua.

```php
add_filter('mhmrentiva_vendor_profile_url_base', function ($base) {
    return 'firmalar';
});
```

Il monitoraggio del cambio di lingua rileverà il nuovo valore e aggiornerà automaticamente le regole di rewrite.

### `mhmrentiva_vendor_profile_data`

Filtra l'intero array di dati di rendering (identità, stato del badge, elenco dei veicoli, aggregato delle recensioni, dati dello schema) prima dell'esecuzione del template. Usalo per iniettare campi aggiuntivi letti da un template parziale personalizzato o per oscurare campi in base alla pagina.

```php
add_filter('mhmrentiva_vendor_profile_data', function (array $data) {
    $data['custom_extra_text'] = 'Member of Antalya Tourism Association';
    return $data;
});
```

**In sola lettura per convenzione.** Iniettare qui valori sensibili li esporrebbe nella cache transient di 1 ora.

### `mhmrentiva_vendor_badge_eligibility`

Sovrascrive il risultato del badge per singolo venditore. Uso tipico: ignorare le soglie per i venditori "in evidenza" o revocare temporaneamente il badge a un venditore sotto verifica.

```php
add_filter('mhmrentiva_vendor_badge_eligibility', function (bool $eligible, int $vendor_id, array $context) {
    if (in_array($vendor_id, get_option('featured_vendor_ids', []), true)) {
        return true;
    }
    return $eligible;
}, 10, 3);
```

`$context` contiene `age_days`, `score`, `completed_bookings`.

### `mhmrentiva_vendor_completed_bookings_count`

Sovrascrive il conteggio totale delle prenotazioni completate usato da `VendorBadgeEligibility`. La callback predefinita delega a `ReliabilityScoreCalculator::count_completed_bookings()`. Sostituiscila per una strategia di conteggio personalizzata (ad es. contare solo determinate categorie di prodotto).

### `mhmrentiva_vendor_profile_view_all_url`

Filtra la destinazione del link "Visualizza tutti i veicoli →" nella sezione dei veicoli. Se vuoto, il link viene nascosto: utile per le installazioni che non hanno ancora una pagina dei risultati di ricerca.

### `mhmrentiva_vendor_profile_seo_disable`

Interruttore globale per l'emissione di titolo + meta description. Restituisce `false` per impostazione predefinita; impostalo su `true` per disattivarla completamente (in genere perché il tuo tema gestisce i metadati dei venditori a modo suo).

```php
add_filter('mhmrentiva_vendor_profile_seo_disable', '__return_true');
```

## Comportamento Lite vs Pro

Il Profilo pubblico del venditore è una **funzionalità solo Pro**: richiede il flag `vendor_marketplace`. Gli utenti Lite vedono:

- La regola di rewrite è registrata, ma `template_redirect` restituisce un 404 per Lite (`Mode::canUseVendorMarketplace()` restituisce false).
- L'uso manuale dello shortcode in una pagina restituisce una stringa vuota.
- Il blocco e il widget Elementor non visualizzano nulla (delegano allo shortcode).

Gli inviti all'upgrade si trovano in `/pricing` e nello shortcode esistente `[mhmrentiva_pricing_table]`.

## Stati vuoti

| Stato | Visualizzazione |
| :--- | :--- |
| Venditore non trovato / sospeso / slug mancante | 404 di WordPress (header di stato 404, template 404 del tema) |
| 0 veicoli attivi | "Al momento questo venditore non ha veicoli in elenco." (sovrascrivibile tramite `empty_vehicles_message`) |
| 0 recensioni | "Ancora nessuna recensione." (sovrascrivibile tramite `empty_reviews_message`) |
| 0 veicoli + 0 recensioni (nuovo venditore) | Vengono visualizzati entrambi gli stati vuoti. La sezione principale viene comunque mostrata. L'etichetta "Yeni Bayi" aggiunge contesto. |

## Vedi anche

- [Note di rilascio v4.37.0](/blog/rentiva-v4.37.0-release) — introduzione originale della funzionalità
- [Note di rilascio v4.37.1](/blog/rentiva-v4.37.1-release) — hotfix del collegamento del badge + fallback dei meta delle recensioni
- [Note di rilascio v4.37.2](/blog/rentiva-v4.37.2-release) — rifinitura UX (avatar, miniature dei veicoli, rilevamento SEO, breakpoint mobile)
- [Note di rilascio v4.38.1](/blog/rentiva-v4.38.1-release) — correzione della collisione nella modifica dello slug da amministrazione
- [Shortcode della directory dei venditori](./vendor-directory) — la pagina catalogo che elenca tutti i venditori attivi
- [Shortcode del modulo di candidatura del venditore](./vendor-apply) — il modulo di onboarding
- [Onboarding dei venditori](/docs/vendor/onboarding) — guida operativa all'approvazione dei venditori

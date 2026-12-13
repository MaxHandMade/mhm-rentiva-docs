---
title: "Beliebte Routen"
description: "Nutzungsanleitung und technische Referenz für das Schaufenster-Modul „Beliebte Routen“."
sidebar_position: 18
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite dokumentiert eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Siehe [Editionen – Lite vs. Pro](/docs/) für die vollständige Aufteilung oder hol dir Pro unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
Diese Seite beschreibt das Modul „Beliebte Routen“ – das Schaufenster auf der Startseite für VIP-Transferrouten – und behandelt die praktische Nutzung, die vollständige Attributreferenz sowie die Erweiterungspunkte für Entwickler.

Eingeführt in [v4.34.0](/blog/rentiva-v4.34.0-release); anklickbare Karten und Deep-Link-Vorausfüllung kamen mit [v4.34.1](/blog/rentiva-v4.34.1-release).
:::

# 🌟 Beliebte Routen

## Inhalt
- Was dieses Modul ist
- Admin-Ablauf – Routen anheften
- Verwendung im Frontend (Shortcode / Gutenberg-Block / Elementor-Widget)
- Attributreferenz (16 Attribute)
- Verhalten beim Klick auf eine Karte – Deep-Link-Vorausfüllung
- Erweiterungspunkte für Entwickler (Filter-Hooks)
- Verhalten in Lite vs. Pro
- Leerer Zustand

Das Modul „Beliebte Routen“ präsentiert deine stärksten VIP-Transferrouten auf der Startseite als A → B-Karten (Start → Ziel, durchschnittliche Dauer, Entfernung, Startpreis). Jede Karte ist ein anklickbarer Link, der per Deep-Link zum Transfer-Suchformular führt, in dem Start und Ziel bereits ausgewählt sind – der Besucher ergänzt nur noch Datum/Uhrzeit und sendet ab.

## Was dieses Modul ist

Eine **Conversion-Fläche für das Transfer-Modul**, keine Suchoberfläche. Das Transfer-Modul enthält bereits das Suchformular (`[rentiva_transfer_search]`) und die Ergebnisliste (`[rentiva_transfer_results]`). „Beliebte Routen“ ist der vorgelagerte Anstoß, der Besuchern zeigt, dass VIP-Transfer angeboten wird, und ihnen einen Ein-Klick-Weg von „Ich sehe eine Route, die ich möchte“ zu „Das Suchformular hat sie bereits vorausgewählt“ bietet.

Drei Darstellungsflächen teilen sich einen einzigen kanonischen Renderer (Render-Parity-Vertrag):

| Fläche | Bezeichner |
| :--- | :--- |
| Shortcode | `[rentiva_popular_routes]` |
| Gutenberg-Block | `mhm-rentiva/popular-routes` (Titel „MHM Popular Transfer Routes“) |
| Elementor-Widget | `mhmrentiva_popular_routes` (Titel „MHM Popular Routes“) |

Block und Widget delegieren über `do_shortcode()` an den Shortcode. Was immer der Shortcode ausgibt, geben Block und Widget identisch aus – kein doppelter Codepfad.

## Admin-Ablauf – Routen anheften

Das Modul liest aus deinen Transferrouten – es gibt keine separate Datenquelle für „beliebte Routen“. Du legst fest, welche Routen beliebt sind, indem du ein Kästchen ankreuzt.

### 1. Routen definieren

Gehe zu **MHM Rentiva → Standorte** und öffne den Tab **Routen**. Erstelle oder bearbeite Routen wie gewohnt: Wähle Abfahrt und Ankunft, lege Entfernung und Dauer fest, wähle eine Preismethode (Festpreis oder pro Kilometer) und gib den Preis ein. Siehe [Transferrouten](../transfer-routes.md).

### 2. Gewünschte Routen auf der Startseite anheften

Das Routenformular enthält ein Kontrollkästchen:

> **Schaufenster**
>
> Wird im Bereich der beliebten Routen zuerst angezeigt.

Kreuze das Kästchen an und speichere. Die Route trägt nun in der Routenliste die Kennzeichnung „In der Vitrine“ und ist auf jeder Fläche, die den Shortcode/Block/das Widget ausgibt, oben im Bereich „Beliebte Routen“ angeheftet. Auf der Karte sehen Besucher die Markierung „Hervorgehoben“.

Der Transient-Cache (TTL von 1 Stunde) wird bei jedem Speichern und Löschen automatisch invalidiert, sodass Änderungen beim nächsten Seitenaufruf live sind.

## Verwendung im Frontend

### Shortcode

Füge den Shortcode in eine beliebige Seite oder einen Beitrag ein:

```shortcode
[rentiva_popular_routes]
```

Dies gibt die Standardansicht aus – sechs Karten, drei Spalten auf dem Desktop, Sortierung „hervorgehobene zuerst“, alle Sichtbarkeitsoptionen aktiv, helles Theme.

Ein stärker konfiguriertes Beispiel:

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

### Gutenberg-Block

Füge den Block **MHM Popular Transfer Routes** über den Block-Inserter hinzu (Kategorie: Widgets). Die Inspector-Steuerelemente sind in vier Bereiche gruppiert:

| Bereich | Steuerelemente |
| :--- | :--- |
| Layout | Spalten (2/3/4), maximale Kartenanzahl, Theme (hell/dunkel) |
| Überschrift | Titel, Untertitel, Schalter für „Alle anzeigen“, URL-Überschreibung für „Alle anzeigen“ |
| Sortierung & Filter | Sortierung (5 Optionen), Schalter „nur angeheftete“, Filter nach Startstadt, Filter nach Starttyp |
| Kartenanzeige | Dauer anzeigen, Entfernung anzeigen, Verkehrshinweis anzeigen, Startpreis anzeigen, Währungssymbol |

Der Block verwendet `ServerSideRender`, sodass die Vorschau im Editor exakt dem Live-Frontend entspricht.

### Elementor-Widget

Füge das Widget **MHM Popular Routes** über das Elementor-Panel hinzu (Kategorie: MHM Rentiva). Es stehen dieselben vier Steuerbereiche zur Verfügung, dazu die Standard-Steuerelemente von Elementor für das Wrapper-Styling (Außenabstand, Innenabstand, Farbe, Typografie).

## Attributreferenz

Alle 16 Attribute akzeptieren die kanonische snake_case-Form (vom Shortcode verwendet) und einen camelCase-Alias (von Block / Widget verwendet). Der CAM (Canonical Attribute Mapper) des Plugins normalisiert beide auf dieselbe interne Form.

| Attribut | Standard | Typ | Zweck |
| :--- | :--- | :--- | :--- |
| `limit` | `6` | int (1-50) | Maximale Anzahl ausgegebener Karten. |
| `columns` | `3` | enum | Rasterspalten auf dem Desktop: `2`, `3` oder `4`. Tablet immer 2, Mobilgerät immer 1. |
| `order` | `featured` | enum | `featured` / `price_asc` / `price_desc` / `alphabetical` / `newest` |
| `heading` | „Beliebte Routen“ | string | Titel des Bereichs (übersetzbar). |
| `subheading` | „Beliebteste VIP-Transferrouten“ | string | Untertitel des Bereichs (übersetzbar). |
| `show_view_all` | `true` | bool | Zeigt den Link „Transfers suchen“ im Kopf des Bereichs. |
| `view_all_url` | leer | url | Überschreibt das Linkziel. Ist es leer, wird der Filter `mhmrentiva_popular_routes_view_all_url` verwendet; ist auch dieser leer, wird der Link ausgeblendet. |
| `show_duration` | `true` | bool | Gibt auf jeder Karte die Zeile „Ca. X Min.“ aus. |
| `show_distance` | `true` | bool | Gibt auf jeder Karte die Zeile „X km“ aus. |
| `show_traffic_note` | `true` | bool | Gibt den Hinweis „Kann je nach Verkehr variieren“ aus. |
| `show_price` | `true` | bool | Gibt auf jeder Karte die Startpreis-Zeile aus. |
| `currency_symbol` | `₺` | string | Präfix für den Preis (einzelnes Zeichen oder kurzes Kürzel). |
| `filter_origin_city` | leer | string | Zeigt nur Routen, deren Startort in dieser Stadt liegt (ohne Beachtung der Groß-/Kleinschreibung). |
| `filter_origin_type` | leer | enum | Zeigt nur Routen, deren Start diesem Typ entspricht – einem gespeicherten Standorttyp: `airport` / `hotel` / `port` / `station` / `city_center` / `hospital` oder einem eigenen, von dir hinzugefügten Typ. Seit Pro 6.3.0 listen die Editoren diese Typen auf; die alten festen Optionen `train` und `marina` passten zu keinem Standort und wurden entfernt. |
| `featured_only` | `false` | bool | Gibt nur Routen aus, bei denen **Schaufenster** angekreuzt ist. |
| `theme` | `light` | enum | `light` / `dark` (hell ist der im Produktivbetrieb getestete Standard). |

### Details zur Sortierung

- **`featured`** – angeheftete Routen zuerst (innerhalb der angehefteten Gruppe in `created_at DESC`-Reihenfolge), danach nicht angeheftete Routen (ebenfalls `created_at DESC`). Dies ist der Standard und die vorgesehene Schaufenster-Reihenfolge.
- **`price_asc`** / **`price_desc`** – sortiert auf- oder absteigend nach `min_price` (berechnete Preise) bzw. `base_price` (Festpreise).
- **`alphabetical`** – sortiert nach dem Namen des Starts, dann nach dem Namen des Ziels.
- **`newest`** – reine `created_at DESC`-Reihenfolge, unabhängig vom Anheftstatus.

### Symbole für den Starttyp

Oben auf der Karte zeigt neben der Stadt ein Symbol den Typ des Startorts an:

| Typ | Standardsymbol |
| :--- | :--- |
| `airport` | ✈️ |
| `station` | 🚆 |
| `hotel` | 🏨 |
| `port` | ⛵ |
| `city_center` | 🏙️ |
| (sonstige) | ↗ |

Überschreibe die Zuordnung mit dem Filter `mhmrentiva_popular_routes_type_icon` (siehe Erweiterungspunkte für Entwickler weiter unten).

## Was eine Karte anzeigt

Jede Karte ist ein Link. Von oben nach unten zeigt sie:

- das Typsymbol des Starts und seine Stadt (in Großbuchstaben) sowie bei Schaufenster-Routen die Markierung **Hervorgehoben**;
- die Route als „von – nach“;
- die ungefähre Dauer und die Entfernung (sofern aktiviert);
- **Ab** und den Preis (sofern der Preis aktiviert ist);
- **Fahrzeuge ansehen →**.

## Verhalten beim Klick auf eine Karte – Deep-Link-Vorausfüllung

Jede Karte ist in ein `<a>`-Element eingebettet. Ein Klick führt zur Transfer-Suchseite (über Filter ermittelt, siehe unten), wobei die gewählten Werte `origin_id` und `destination_id` als Query-Parameter angehängt werden:

```
.../transfer/?origin_id=73&destination_id=76
```

Der Transfer-Such-Shortcode liest diese Query-Parameter aus und wählt die passenden Optionen in seinen Listen vor. Der Besucher sieht:

> **Von:** Istanbul Airport (IST)
> **Zielort:** Taksim Office
> **Datum:** _(leer – vom Besucher einzugeben)_
> **Uhrzeit:** 10:00

…und muss nur noch das Datum ergänzen und absenden. Der Weg von „Klick auf eine Karte auf der Startseite“ bis „Ergebnisse sehen“ umfasst zwei statt vier Interaktionen.

Die Vorausfüllung ist **abwärtskompatibel**: Eine Transfer-Suchseite, die ohne Query-Parameter geladen wird, verhält sich genau wie vor v4.34.1. Die Änderung ist rein additiv.

## Erweiterungspunkte für Entwickler

### Karten-Markup

Die Karten verwenden die Klassen `.rvs-transfer-routes`, `.rvs-transfer-routes__grid` und `.rvs-transfer-route` (mit `.rvs-transfer-route__line`, `__meta` und `__go`). Die älteren Klassen `mhm-popular-route-card*` und `mhm-popular-route-duration|distance` entfallen: Eigenes CSS oder ein Theme, das sie anspricht, muss angepasst werden.

### `mhmrentiva_popular_routes_view_all_url`

Filter für das Ziel des **Links im Kopf des Bereichs** (Link „Transfers suchen“). Wird von `resolve_view_all_url()` zurückgegeben.

```php
add_filter('mhmrentiva_popular_routes_view_all_url', function ($url) {
    return home_url('/transfer/');
});
```

Gibt dieser Filter einen leeren Wert zurück, wird der Link im Kopf des Bereichs ausgeblendet – nützlich für Installationen, die noch keine Transfer-Suchseite haben.

### `mhmrentiva_popular_routes_search_url`

Filter für die Basis-URL des **Klickziels der Karten** (eingeführt in v4.34.1). Unabhängig vom Link im Kopf des Bereichs, sodass Themes beide auf unterschiedliche Seiten leiten können.

```php
add_filter('mhmrentiva_popular_routes_search_url', function ($url) {
    return home_url('/transfer-search/');
});
```

Ist er leer, wird auf den Filter `mhmrentiva_popular_routes_view_all_url` zurückgegriffen, der seinerseits auf `home_url('/transfer/')` zurückfällt.

### `mhmrentiva_popular_routes_type_icon`

Filtert das Symbol für den Starttyp. Erhält das Standardsymbol und den Typ-Slug.

```php
add_filter('mhmrentiva_popular_routes_type_icon', function ($icon, $type) {
    if ($type === 'airport') {
        return '🛫';
    }
    return $icon;
}, 10, 2);
```

Nützlich, wenn die Markenkommunikation andere Emojis oder kurze Textzeichen verlangt.

### `TransferRouteProvider::get_popular_routes()`

Die Repository-Klasse ist Teil der halböffentlichen API. Sie akzeptiert ein bereinigtes Argument-Array und gibt Routenobjekte mit verknüpften Start-/Zieldaten zurück. Themes, die ihr eigenes Karten-Markup ausgeben möchten, können sie direkt aufrufen:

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

Das Abfrageergebnis wird 1 Stunde lang als Transient zwischengespeichert. Ein Aufruf von `TransferRouteProvider::clear_cache()` invalidiert alle zwischengespeicherten Varianten – das Speichern oder Löschen einer Route erledigt dies automatisch.

## Verhalten in Lite vs. Pro

VIP-Transfer und damit auch dieser Shortcode sind Teil von MHM Rentiva Pro und werden mit jeder aktiven Pro-Lizenz freigeschaltet. Es gibt kein Routenkontingent: Der Admin kann beliebig viele Routen definieren, und der Bereich gibt so viele Karten aus, wie das Attribut `limit` verlangt (Standard 6, maximal 50). Ohne aktive Pro-Lizenz gibt das Tag nichts aus.

## Leerer Zustand

Erfüllt keine Route den Eignungsfilter (beide Endpunkte `is_active=1` UND `allow_transfer=1` sowie alle vom Benutzer angegebenen Filter), gibt der Bereich **überhaupt nichts** aus – keinen Platzhalter „Demnächst verfügbar …“, kein leeres Raster, keine Konsolenmeldungen. Neue Installationen wirken aufgeräumt; befüllte Installationen zeigen nur, was vorhanden ist.

Das ist beabsichtigt. Ein leerer, aber vorhandener Bereich wirkt defekt; ein fehlender Bereich fällt nicht auf.

## Siehe auch

- [Versionshinweise zu v4.34.0](/blog/rentiva-v4.34.0-release) – ursprüngliche Einführung der Funktion
- [Versionshinweise zu v4.34.1](/blog/rentiva-v4.34.1-release) – anklickbare Karten und Deep-Link-Vorausfüllung
- [Versionshinweise zu v4.34.2](/blog/rentiva-v4.34.2-release) – Hotfix für das Styling der Symbole auf Transferkarten
- [Transfer-Such-Shortcode](./transfer-search) – das Formular, zu dem „Beliebte Routen“ per Deep-Link führt
- [Transfer-Ergebnis-Shortcode](./transfer-results) – die Ergebnisseite, die nach dem Absenden der Suche ausgegeben wird
- [VIP-Transfer-Modul](../vip-transfer) – Betriebsanleitung für die übergeordnete Transfer-Funktion

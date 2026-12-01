---
id: vip-transfer
title: "VIP-Transfer-Modul"
sidebar_label: "VIP-Transfer"
sidebar_position: 10
slug: /features-usage/vip-transfer
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und erfordert, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Die vollständige Aufteilung findest du unter [Editionen — Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Das VIP-Transfer-Modul dient dazu, Beförderungsleistungen mit Chauffeur (Flughafentransfers, Fahrten zwischen Städten usw.) getrennt von der normalen Fahrzeugvermietung zu verwalten. Das Modul basiert auf routenbasierter Preisgestaltung und Kapazitätskontrolle.

---

## Orte und Routen

Unter **MHM Rentiva > Standorte** legst du die Orte fest, die du bedienst, sowie die Preise zwischen ihnen. Die Seite hat zwei Tabs:

1. **Standorte:** Die Orte, an denen Transfers beginnen oder enden (Flughafen, Hotel, Stadtzentrum usw.), siehe [Standortverwaltung](./locations.md).
2. **Routen:** Die Verbindung zwischen zwei Orten mit einem Festpreis oder einem Preis pro Kilometer, einer Preisspanne für Anbieter und der Möglichkeit, die Rückfahrt in einem Schritt hinzuzufügen, siehe [Transferrouten](./transfer-routes.md).

Ein Standort, der verwendet wird, und eine Route, die ein Fahrzeug anbietet, können nicht gelöscht werden.

---

## Kapazität und Fahrzeugeignung

Der wichtigste Faktor bei Transferbuchungen ist die Anzahl der Fahrgäste und Gepäckstücke.
- **Anzahl der Fahrgäste:** Gefiltert wird anhand der in den Fahrzeugpapieren angegebenen Sitzplatzkapazität.
- **Gepäckkapazität:** Die im Buchungsformular angegebene Anzahl an Gepäckstücken wird mit dem Gepäckvolumen des Fahrzeugs verglichen.

:::warning Wichtig
Ist ein Fahrzeug ein „VIP-Minibus“ mit einer Kapazität von 8 Personen, erscheint es nicht in den Ergebnissen, wenn eine Gruppe von 10 Personen sucht.
:::

---

## Routenbasierte Suche

- Fahrzeuge werden anhand der Routen gefiltert, die zu den gewählten Abhol- und Zielorten passen.
- Gibt es einen Anbieterpreis, wird dieser verwendet; andernfalls gilt der Routenpreis.
- Die Kapazität für Fahrgäste und Gepäck wird automatisch geprüft.

---

## Was der Kunde sieht

1. **Suche:** Die [Suchleiste](./shortcodes/transfer-search.md) enthält **Von** und **Zielort** (mit einer Schaltfläche zum Vertauschen), **Datum**, **Uhrzeit** und eine Schaltfläche **Fahrgäste und Gepäck**, die Zähler für Erwachsene, Kinder, große und kleine Gepäckstücke öffnet.
2. **Ergebnisse:** Die [Ergebnisseite](./shortcodes/transfer-results.md) zeigt die Route und die Suche mit **Suche ändern**, einem Filter nach Fahrzeugtyp, Sortierung nach Preis oder Kapazität sowie einer Listen- oder Rasteransicht. Jedes Fahrzeug hat eine eigene Karte mit dem Gesamtpreis und, bei mehreren Fahrgästen, dem Preis pro Person. Ein Fahrzeug eines Anbieters trägt ein Etikett **Händler** mit dem Namen des Anbieters (ein Link zu dessen Profil) und seiner Bewertung.
3. **Zusatzleistungen und Flug:** **Auswählen** öffnet den Dialog **Vervollständigen Sie Ihre Fahrt**. Bei einer Flughafenabholung wird zuerst nach der Flugnummer gefragt; darunter werden die Zusatzleistungen für Transfers mit ihren Preisen und einer laufenden Gesamtsumme aufgelistet. **Ohne Zusatzleistungen fortfahren** überspringt die optionalen; Pflicht-Zusatzleistungen werden trotzdem hinzugefügt.
4. **Zahlung:** Das Fahrzeug und seine Zusatzleistungen landen im WooCommerce-Warenkorb. Die Anzahlung wird im Warenkorb und an der Kasse angezeigt.
5. **Bestätigung:** Im Adminbereich erscheint eine Buchung vom Typ „Transfer“.

Die Karten mit [beliebten Routen](./shortcodes/popular-routes.md) auf deiner Startseite führen mit bereits gewählter Route in diese Suche.

### Transfer-Zusatzleistungen

Eine Transfer-Zusatzleistung ist eine normale Zusatzleistung, deren Typ **Nur Transfer** oder **Beide** ist.

- **Maximale Menge:** Ist die **Maximale Menge** einer Zusatzleistung größer als 1, zeigt der Dialog eine Mengenauswahl, und der Preis wird damit multipliziert. Im Warenkorb und in der Bestellposition steht dann zum Beispiel „Kindersitz × 2“.
- **Kindersitz:** Hake auf der Bearbeitungsseite der Zusatzleistung **Kindersitz: bei einem Transfer mit Kindern bereits angehakt** an. Enthält die Suche Kinder, ist diese Zusatzleistung bereits angehakt, mit einem Sitz pro Kind bis zu ihrer maximalen Menge, auch wenn sie verpflichtend ist. Der Kunde kann den Haken entfernen. Der **Hinweis für den Kunden** darunter wird bei der Zusatzleistung angezeigt; lässt du ihn leer, wird ein Hinweis zur gesetzlichen Regelung angezeigt (Kinder unter 150 cm und 36 kg benötigen einen Kindersitz, ab 135 cm dürfen sie auf der Rückbank den Sicherheitsgurt verwenden).

---

## ✈️ Flughafenabholung {#airport-pickup}

Beginnt ein Transfer an einem Standort vom Typ **Flughafen**, kann die Buchung eine Flugnummer und eine kostenlose Wartezeit enthalten, und eine gemeldete Flugverspätung verschiebt die Abholung.

### Einstellungen

Unter **MHM Rentiva > Einstellungen > Transfer-Einstellungen** enthält der Abschnitt **Flughafenabholung**:

- **Kostenlose Wartezeit (Minuten):** Wie lange der Fahrer nach der Landezeit kostenlos wartet. 0 bedeutet keine kostenlose Wartezeit. Der Höchstwert ist 240.
- **Wartegebühr nach der kostenlosen Zeit:** Ein Betrag pro 15 Minuten in der Währung der Website. Er wird nur zur Information angezeigt und an den Fahrer gezahlt; die Website kassiert ihn nicht. Lass das Feld leer, um die Gebührenzeile auszublenden.
- **Nach der Flugnummer fragen:** Zeigt ein optionales Feld für die Flugnummer an.

Änderungen gelten nur für neue Buchungen. Eine Buchung behält die Wartebedingungen, die dem Kunden angezeigt wurden.

### Was der Kunde sieht

Im Dialog **Vervollständigen Sie Ihre Fahrt** zeigt eine Flughafenabholung **Ihr Flug** mit dem optionalen Feld **Flugnummer** (Airline-Code und Nummer, zum Beispiel TK 1984). Darunter liest der Kunde, dass ein verspäteter Flug die Abholung kostenlos verschiebt, wie viele kostenlose Minuten enthalten sind und welche Gebühr für längeres Warten anfällt. Die Flugnummer wird in der Buchung gespeichert. Deaktivierst du **Nach der Flugnummer fragen**, wird keine abgefragt oder gespeichert.

Die Wartezeit wird im Kalender des Fahrzeugs reserviert, dem Kunden wird jedoch die Endzeit der Buchung ohne sie angezeigt.

### Eine Verspätung melden

Ein Administrator meldet eine Verspätung über die Box **Verspätung melden** auf der Buchungsseite. Die Box erscheint bei ausstehenden oder bestätigten Flughafenabholungen, bis die geplante Abholzeit plus kostenlose Wartezeit verstrichen ist. Der Anbieter des Fahrzeugs kann dasselbe mit **Verspätung melden** auf der Seite der Buchung im Anbieterbereich tun; ein Anbieter, dessen Konto nicht aktiv ist, kann das nicht.

1. Gib die **Neue voraussichtliche Landung** (Datum und Uhrzeit) ein. Das Datum ist auf den geplanten Tag voreingestellt; ändere es bei einer Landung nach Mitternacht. Es darf nicht früher als geplant sein.
2. Füge optional eine Notiz hinzu.
3. Die Box zeigt eine Vorschau der neuen Abholzeit und ob sie sich mit der nächsten Buchung des Fahrzeugs **überschneidet**, inklusive Pufferzeit.
4. **Verspätung speichern.** Die Buchung wird auch bei einer Überschneidung gespeichert. **Verspätung entfernen** setzt die Buchung zurück.

Abholung und Rückgabe verschieben sich innerhalb der Buchung gemeinsam. Der Kunde erhält keine E-Mail; unter **Mein Konto** werden die geplante und die neue Abholzeit angezeigt. Werden die Daten der Buchung von Hand geändert oder wird ihr ein anderes Fahrzeug zugewiesen, wird der Verspätungseintrag entfernt.

### Überschneidungen mit der nächsten Buchung

Wenn eine Verspätung in die nächste Buchung desselben Fahrzeugs hineinreicht:

- erhalten der Administrator und der Anbieter eine E-Mail („Eine Flugverspätung überschneidet sich mit Buchung #…“),
- zeigt die Buchungsliste eine Box und der Menüeintrag **Buchungen** eine Anzahl,
- listet die Box **Transferbetrieb** im WordPress-Dashboard die Überschneidungen und die Flughafenabholungen der nächsten 24 Stunden auf.

Eine neue Überschneidung wird auch gemeldet, wenn sie durch eine Änderung der Pufferzeit entsteht.

:::tip Verwende einen System-Cron
Überschneidungsprüfungen und die unten beschriebenen Erinnerungen laufen über WP-Cron, das nur ausgeführt wird, wenn die Website Besucher hat. Richte auf einer wenig besuchten Website einen echten System-Cron ein (zum Beispiel `wp cron event run --due-now` jede Minute).
:::

### Der nächsten Buchung ein anderes Fahrzeug zuweisen

Eine Überschneidung lässt sich lösen, indem die nächste Buchung auf ein anderes Fahrzeug verlegt wird. Öffne die überschneidende Buchung (über die Buchungsseite, die Liste oder die Dashboard-Box) und wähle **Fahrzeug zuweisen**. Das kann der Administrator oder der aktive Anbieter, dem das Fahrzeug gehört, bei einer ausstehenden oder bestätigten Buchung tun, die noch nicht begonnen hat.

- Der Dialog listet die passenden Fahrzeuge auf, gekennzeichnet mit **Gleiche Klasse** oder **Höhere Klasse**. Nicht passende Fahrzeuge stehen mit Begründung unter **Nicht aufgeführt**. Ein Fahrzeug passt, wenn es zur selben Flotte gehört (derselbe Anbieter oder die eigene Flotte der Website), in derselben Stadt ist, dasselbe Getriebe und mindestens gleich viele Sitze hat, derselben oder einer höheren Klasse angehört (kein Fahrzeug mit niedrigerem Tagespreis) und für den Zeitraum der Buchung inklusive Pufferzeit frei ist.
- Die Zahlung des Kunden und die Einnahmen des Anbieters ändern sich nicht.
- Der Kunde erhält eine E-Mail mit **Ich bestätige** und **Ich bestätige nicht**. Die Schaltflächen öffnen eine Bestätigungsseite (ohne Anmeldung), auf der der Kunde antwortet; dieselbe Antwort kann auch unter „Mein Konto“ gegeben werden. Der Link funktioniert bis zur Abholzeit.
- Die Buchung bleibt **Bestätigt**, daneben erscheint ein Badge: **Fahrzeugwechsel wartet auf Bestätigung**, **Kunde hat bestätigt**, **Kunde hat nicht bestätigt** oder **Keine Antwort, neues Fahrzeug gilt**.
- Lehnt der Kunde ab, bleibt die Überschneidung offen: Weise ein anderes Fahrzeug zu oder storniere mit vollständiger Erstattung von Hand. Es wird nichts automatisch storniert oder erstattet. Antwortet der Kunde bis zur Abholzeit nicht, gilt das neue Fahrzeug.
- Zwei Stunden vor der Abholung erhält das Team eine E-Mail „Kunden anrufen“, wenn der Kunde abgelehnt hat oder die E-Mail nicht gesendet werden konnte.
- Hat der Kunde keine E-Mail-Adresse, bestätige, dass du telefonisch mit ihm gesprochen hast, und hake das entsprechende Kästchen an; die Buchung wird dann als „Telefonisch bestätigt (angegeben)“ markiert.

Die drei E-Mails (Kunde, Anbieter und Administrator sowie die Anruf-Erinnerung) kannst du auf der Seite der E-Mail-Vorlagen bearbeiten.

Ist das Add-on, das einen Bestätigungslink beantwortet, nicht aktiv (Pro deaktiviert oder Lizenz abgelaufen), öffnet der Link eine einfache Seite „Dieser Link ist nicht mehr gültig.“.

---

<div style={{ border: '1px solid #e5e7eb', padding: '20px', borderRadius: '8px', background: '#f9fafb', marginBottom: '20px' }}>
  <strong>BILD FOLGT IN KÜRZE: Transfer-Suchformular</strong><br/>
  <em>Frontend-Ansicht der Transfer-Suchmaschine.</em>
</div>

---

### Zusammenfassung des Abschnitts
- **Transfer** ist ein auf Routen und Kapazität ausgerichtetes Modul.
- Die **Preisgestaltung** kann fest oder entfernungsabhängig sein.
- **Kapazitätsgrenzen** (Fahrgäste/Gepäck) werden vom System automatisch durchgesetzt.
- **Flughafenabholungen** unterstützen eine Flugnummer, eine kostenlose Wartezeit und gemeldete Flugverspätungen; eine Überschneidung lässt sich lösen, indem der nächsten Buchung ein anderes Fahrzeug zugewiesen wird.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 01.12.2026 | Pro 6.7.0 | Suche, Ergebnisse und Zusatzleistungs-Dialog neu gestaltet; Menge für Zusatzleistungen und Kindersitz-Einstellung; Flughafenabholung mit Flugnummer, Wartezeit, Verspätungsmeldung, Überschneidungswarnungen und Fahrzeugwechsel; Standorte und Routen auf einer Seite. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 26.03.2026 | 4.23.0 | Routenbasierte Suchmaschine, Anbieterpreise, max_price und Stadt-zu-Ort-Hierarchie hinzugefügt. |
| 18.03.2026 | 4.21.2 | Inhalt auf das Hybridmodell aktualisiert. |
| 26.02.2026 | 4.21.0 | Erste Version erstellt. |

---
id: vendor-management
title: "Anbieter-Ökosystem (Anbieterverwaltung)"
sidebar_label: "Anbieterverwaltung"
sidebar_position: 1
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Aktualisiert](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion des Add-ons **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und setzt voraus, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Die vollständige Aufteilung findest du unter [Editionen – Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Zweck
MHM Rentiva kann eine einzelne Vermietungswebsite in einen Marktplatz mit mehreren Anbietern verwandeln. Diese Seite erklärt den Marktplatz von beiden Seiten: was ein Anbieter im **Anbieterbereich** sieht und was du als Administrator auf dem Bildschirm **Anbieterverwaltung** erledigst.
:::

# 🤝 Anbieterverwaltung

Die Anbieterverwaltung findest du unter **MHM Rentiva > Anbieterverwaltung**. Die Seite ist eine Single-Page-App (React): Die unten beschriebenen Tabs laden, ohne dass die ganze Seite neu geladen wird.

---

## 🏗️ 1. Anbieterrolle & Berechtigungen

### `rentiva_vendor` Rolle
Jeder freigegebene Anbieter erhält diese Rolle, die folgende Berechtigungen mitbringt:
- `edit_posts`: Kann eigene Fahrzeuge hinzufügen.
- `upload_files`: Kann Fahrzeugbilder hochladen.
- `read`: Kann den Anbieterbereich öffnen.

### Anbieterzustände
Ein Anbieterkonto befindet sich in einem dieser Zustände:

| Zustand | Bedeutung |
| :--- | :--- |
| **Aktiv** | Normalzustand. Der Bereich ist geöffnet und die Inserate sind online. |
| **Gesperrt** | Von dir gesetzt. Die Inserate sind ausgeblendet, Kunden können dem Anbieter nicht schreiben und der Bereich zeigt statt seiner Abschnitte einen kurzen Hinweis. |
| **Gekündigt und gesperrt** | Von dir mit **Kündigen und ausschließen** gesetzt. Die Anbieterrolle ist entfernt und das Konto kann sich nicht erneut bewerben. Das Konto bleibt ein Kundenkonto. |
| **Gekündigt, Ausschluss aufgehoben** | Ein ausgeschlossenes Konto, dessen Ausschluss du aufgehoben hast. Es darf sich erneut bewerben; die Rolle kommt nicht von selbst zurück. |

### 🛡️ Durchsetzung der Eigentumsrechte (`VendorOwnershipEnforcer`)
Anbieter haben keinen Zugriff auf die Fahrzeuge oder Buchungen anderer Anbieter:
- Ein Anbieter kann nur Fahrzeuge bearbeiten, die ihm gehören.
- Die Fahrzeugliste in wp-admin ist auf die eigenen Datensätze des Anbieters gefiltert.
- In der Mediathek sieht ein Anbieter nur die Dateien, die er selbst hochgeladen hat.

---

## 📋 2. Bewerbungen

Die Daten der Bewerber werden als `mhmrentiva_vendor_app`-Datensätze gespeichert: `Pending` → `Approved` / `Rejected`. Das Formular, die Dokumente und die Vereinbarung sind unter [Anbieter-Onboarding](/docs/vendor/onboarding) beschrieben.

Tab **Ausstehende Bewerbungen**: Öffne eine Bewerbung, um sie zu lesen, die Dokumente anzusehen (jedes Öffnen wird protokolliert) und sie freizugeben oder abzulehnen. Bei der Freigabe erhält der Benutzer die Rolle `rentiva_vendor`, die Bewerbungsdaten werden in das Benutzerprofil übernommen und eine Willkommens-E-Mail wird versendet. Mit der Freigabe erhält der Anbieter außerdem seine öffentliche Profiladresse, sodass die Karte im Verzeichnis auf seine Seite verlinkt. Ein Anbieter, den du freigegeben oder wieder aktiviert hast, behält die Anbieterrolle, wenn ein Administrator sein Benutzerprofil speichert.

---

## 🖥️ Der Anbieterbereich (was der Anbieter sieht) {#vendor-panel}

Der Anbieterbereich ist die Seite mit dem Namen **Anbieterbereich**. MHM Rentiva legt sie selbst an; ihre Adresse ist standardmäßig `/satici-panel/`. Ein Anbieter erreicht sie über den Tab **Anbieterbereich** in „Mein Konto“. Nicht angemeldete Besucher werden zur Anmeldeseite weitergeleitet, und ein angemeldeter Kunde, der kein Anbieter ist, wird zum Bewerbungsformular geleitet (oder zu „Mein Konto“, solange Bewerbungen geschlossen sind). Ein Anbieter, dessen Bewerbung noch aussteht oder dessen Konto gesperrt ist, sieht statt der Abschnitte einen kurzen Hinweis. Auch du als Administrator kannst den Bereich öffnen; er zeigt dann keine Anbieterdaten an und weist darauf hin.

### Aufbau
- **Kopfzeile:** der Name des Anbieters und eine Zusammenfassung wie `★ 4.8 · 214 reviews · 38 listings · 31 active` (oder *Noch keine Bewertungen*).
- **Buttons:** **+ Neues Inserat** und **Abmelden**.
- **Menü:** eine Reihe von Tabs über dem Inhalt, wie in „Mein Konto“. Tabs, die keinen Platz haben, wandern unter **Mehr**; auf dem Smartphone lässt sich die Reihe seitlich scrollen.
- **Seitentitel:** der Name des angezeigten Abschnitts.

### Abschnitte

| Tab | Inhalt |
| :--- | :--- |
| **Panel** (Titel **Übersicht**) | Die neueste ungelesene **Website-Verwarnung**, dann Karten: **Aktive Inserate**, **Buchungen, letzte 30 Tage**, **Einnahmen, letzte 30 Tage**, **Verfügbares Guthaben** (mit **Auszahlung anfordern**) und der **Vertrauenswert** (mit **Was beeinflusst den Vertrauenswert?**). Darunter: eine Liste **Zu erledigen** (ausgeblendet, wenn leer) und die **Letzte Buchungen** mit **Alle Buchungen**. |
| **Meine Inserate** | Eine Zeile pro Inserat, 50 pro Seite. |
| **Buchungen** | Alle Buchungen für die Fahrzeuge des Anbieters. |
| **Einnahmen & Auszahlungen** | Guthabenkarten, Auszahlungsanfrage, Auszahlungsverlauf und Kontobewegungen. |
| **Bewertungen** | Die Durchschnittsbewertung und alle Bewertungen, die die Fahrzeuge des Anbieters erhalten haben. |
| **Vertrauenswert** | Wie der Wert berechnet wird, das Abzeichen „Verifizierter Anbieter“, Website-Verwarnungen, die Regeln und der Verlauf. |
| **Nachrichten** | Unterhaltungen mit Kunden und mit der Website (nur sichtbar, wenn Nachrichten lizenziert sind). |
| **Mein Profil** | Öffentliche Profildaten und das Auszahlungskonto. |

Die Zahlen neben einem Tab-Namen sind die Anzahl der Inserate (**Meine Inserate**), der Vertrauenswert (**Vertrauenswert**) und die Unterhaltungen, die auf den Anbieter warten (**Nachrichten**).

#### Übersicht: Zu erledigen
Die Liste **Zu erledigen** enthält bis zu fünf Einträge, die dringendsten zuerst: ein abgelaufenes Inserat, das noch erneuert werden kann (**Erneuern**), ein Inserat mit **Läuft bald ab**, eine **Anzeigengebühr offen** (**Zahlung abschließen**), eine Strafbegründung **In Prüfung**, ein Kunde mit **Wartet auf deine Antwort** (**Antworten**) und eine neue Antwort der Website-Verwaltung.

![Anbieterbereich, Übersicht](/img/docs/screens/vendor-panel-overview.webp)

*Anbieterbereich > Übersicht: Karten, Aufgaben und letzte Buchungen*

#### Meine Inserate
Spalten: **Fahrzeug** (Name, Kennzeichen und Baujahr), **Kategorie**, **Tagespreis**, **Laufzeit**, **Status**, **Aktionen**. Die Spalte **Laufzeit** zeigt, wie lange das Inserat noch läuft, in der Farbe seiner Dringlichkeit.

| Zustand des Inserats | Buttons |
| :--- | :--- |
| Aktiv | **Pausieren**, **Zurückziehen**, **Problem melden** |
| Pausiert | **Fortsetzen**, **Zurückziehen** |
| Abgelaufen | **Erneuern** (innerhalb des Verlängerungszeitraums, danach wird das Inserat automatisch zurückgezogen) |
| Zurückgezogen | **Erneut inserieren** (nach der Wartezeit; ein erneut eingestelltes Inserat wird erneut geprüft) |
| Zahlung ausstehend | **Zahlung abschließen** (die Einstellgebühr ist noch nicht bezahlt) |
| Abgelehnt | Der von dir angegebene Grund |

Kategorie, Preis und Fotos eines Inserats können im Bereich nicht bearbeitet werden; der Anbieter bittet dich über **Problem melden** um eine Änderung.

**Zurückziehen** und **Pausieren** öffnen ein Fenster, das zuerst die Kosten zeigt: die Anzahl der Rückzüge in den letzten 12 Monaten, die Strafe, den Vertrauenswert vorher und nachher und die Wartezeit bis zum erneuten Inserieren. Die Begründung ist optional. Lässt der Anbieter sie leer, wird fortgefahren und die Strafe akzeptiert; schreibt er mindestens 20 Zeichen, legt er Einspruch ein: Die Strafe wartet dann auf deine Entscheidung. Pausieren kostet Vertrauenspunkte, aber kein Geld; das Fenster und die Inseratszeile zeigen, wie viele Pausen in diesem Monat noch übrig sind.

![Anbieterbereich, Meine Inserate](/img/docs/screens/vendor-panel-listings.webp)

*Anbieterbereich > Meine Inserate: Inseratstabelle mit Pausieren, Zurückziehen und Problem melden*

![Fenster „Fahrzeug zurückziehen“](/img/docs/screens/vendor-panel-withdraw.webp)

*Fenster „Fahrzeug zurückziehen“: Rückzüge der letzten 12 Monate, Strafe, Vertrauenswert und erneutes Einstellen*

#### Neues Inserat
**+ Neues Inserat** öffnet das Inseratsformular innerhalb des Bereichs (der Tab **Meine Inserate** bleibt hervorgehoben). Dasselbe Formular steht auch auf einer eigenen Seite mit dem Shortcode `[rentiva_vehicle_submit]` zur Verfügung: siehe [Fahrzeugeinreichung durch Anbieter](../03-features-usage/shortcodes/vehicle-submit.md). Auf dem Smartphone öffnet sich das Formular ohne Kopfzeile und Menü, mit einem Link **Meine Inserate** zum Zurückkehren.

#### Buchungen
Tabs **Alle**, **Bevorstehend**, **Vergangen** und **Storniert**, jeweils mit Anzahl, 20 Buchungen pro Seite. Spalten: **Nr.**, **Fahrzeug**, **Kunde**, **Daten**, **Gesamtsumme**, **Status**, **Aktionen** (**Details** und **Problem melden**). Eine bezahlte Bestellung bestätigt die Buchung von selbst, der Anbieter muss also nichts freigeben. Ein Anbieter kann die Buchung eines Kunden nicht stornieren; kann eine Buchung nicht erfüllt werden, schreibt der Anbieter dir über **Problem melden**.

Die Seite **Details** zeigt die Reservierungsnummer, die Serviceart, das Fahrzeug, Abholung und Rückgabe, die Gesamtsumme, den **Zahlungsstatus** und den Kunden. Im Kundenblock wird der Name immer angezeigt. Telefonnummer sowie Stadt und Land erscheinen, sobald die Buchung bestätigt ist (bis dahin steht dort *Wird angezeigt, sobald die Buchung bestätigt ist*); die E-Mail-Adresse wird nie angezeigt. Bei Transfer-Buchungen kommen Route, Fahrgäste und Gepäck hinzu.

Wird der Restbetrag der Buchung online bezahlt (bei einem Fahrzeug eines Anbieters immer der Fall, siehe [Provision und der Restbetrag](#commission-and-the-remainder)), zeigt eine Zeile **Restbetrag** den Stand:

| Zeile | Bedeutung |
| :--- | :--- |
| *Restbetrag fällig bis (Datum und Uhrzeit)* | Der Kunde hat noch bis zu diesem Zeitpunkt Zeit. |
| *Banküberweisung für den Restbetrag ausstehend – Frist abgelaufen (die Website entscheidet)* | Eine Banküberweisung wird erwartet und die Frist ist abgelaufen; du entscheidest. |
| *In Wartestellung – die Website entscheidet* | Du hast die Buchung angehalten, oder ihre Datensätze können nicht automatisch gelesen werden. |
| *Unbezahlte Forderung* | Die Miete hat begonnen oder ist beendet und der Restbetrag ist weiterhin unbezahlt. |
| *Bezahlt* | Es ist nichts mehr zu zahlen. |

Bei einer Buchung, deren Restbetrag bei der Abholung bezahlt wird, zeigt die Seite stattdessen **Fällig bei Abholung**.

#### Einnahmen & Auszahlungen
- **Guthabenkarten:** **Verfügbares Guthaben**, **Ausstehend (in Abrechnung)** und **Insgesamt ausgezahlt**. Ein negatives Guthaben wird auf der Karte erklärt: Erstattungen oder Strafen haben die abgerechneten Einnahmen überstiegen, und die nächsten Einnahmen schließen die Lücke, bevor eine Auszahlung angefordert werden kann. Beträge in einer anderen Währung werden separat aufgeführt und sind nicht Teil von Auszahlungsanfragen. Eine ausstehende Provision wird 7 Tage nach der Zahlung freigegeben („Wird 7 Tage nach der Zahlung freigegeben.“), nicht am Ende der Miete.
- **Auszahlung anfordern:** Der Anbieter gibt einen Betrag ein. Das Formular zeigt den Mindestbetrag für Auszahlungen, die maskierte IBAN, an die die Zahlung geht, und einen Link **IBAN ändern**. Gibt es keine nutzbare IBAN oder liegt das Guthaben unter dem Mindestbetrag, wird das Formular durch den Grund ersetzt. Solange eine Anfrage offen ist, ersetzt die Karte **Ausstehende Auszahlungsanfrage** das Formular: Ein Anbieter kann immer nur eine offene Anfrage haben.
- **Deine Auszahlungsanfragen:** Anfrage, letzte Änderung, Betrag, Status und **Beleg**, mit deinem Ablehnungsgrund, wenn eine Anfrage abgelehnt wurde. Ein Beleg ist keine Rechnung.
- **Kontobewegungen:** 20 pro Seite, mit Datum, Beschreibung (Bestellung, Fahrzeug, Art), **Brutto**, **Provision**, **Netto** und Status. Eine Gutschrift, deren Bestellung nicht mehr bezahlt ist, wird als **In Wartestellung** angezeigt (siehe [Provision und der Restbetrag](#commission-and-the-remainder)). Die Spalte **Status** wird in der Sprache der Website angezeigt.

#### Vertrauenswert
Der Wert reicht von 0 bis 100 und wird täglich neu berechnet. Die Seite zeigt das **Abzeichen „Verifizierter Anbieter“** (mit jeder Bedingung als *erfüllt* oder *noch nicht erfüllt* markiert), eine Tabelle, die den Wert Zeile für Zeile erklärt, die angerechneten **Website-Verwarnungen**, die Regeln für Pausieren, Zurückziehen und Stornieren sowie den **Verlauf von Wert und Strafen**. Im Verlauf hat eine berechnete Strafe einen Button **Einspruch gegen die Strafe**; ein offener Einspruch zeigt seinen Stand. **Dem Administrator schreiben** öffnet eine freie Nachricht an dich.

#### Mein Profil
- **Im Verzeichnis und in deinem Profil angezeigt:** Profilfoto (JPG oder PNG, bis 2 MB), öffentliche Profiladresse (eine alte Adresse leitet auf die neue weiter; eine Adresse, die ein anderer Anbieter aufgegeben hat, kann nicht übernommen werden), Telefon (nicht im öffentlichen Profil sichtbar), Stadt (neue Inserate übernehmen ihre Stadt von hier) und **Über**. **Mein Profil ansehen** öffnet die öffentliche Seite.
- **Auszahlungskonto:** die maskierte IBAN. Um sie zu ändern, gibt der Anbieter die neue IBAN ein, erhält per E-Mail einen 6-stelligen Code (15 Minuten gültig, einmalig verwendbar) und sendet die Anfrage ab; du gibst sie unter **IBAN-Anfragen** frei. Bis dahin gehen Auszahlungen weiter an die hinterlegte IBAN. Ein Anbieter ohne hinterlegte IBAN gibt die erste auf dieselbe Weise ein. Wurde die E-Mail-Adresse des Kontos in den letzten 72 Stunden geändert, wird keine Änderungsanfrage angenommen.

#### Website-Verwarnungen im Bereich
Wenn du einen Anbieter verwarnst (siehe unten), zeigt die **Übersicht** ganz oben einen Kasten: den Grund, das Datum, einen Link zur Unterhaltung, deine Notiz, die abgezogenen Vertrauenspunkte und wie nah das Konto an einer Sperrung ist. **Ich habe es gelesen** schließt den Kasten und **Der Website-Verwaltung schreiben** öffnet eine Nachricht an dich; weitere ungelesene Verwarnungen werden gezählt. Die Seite **Vertrauenswert** listet jede angerechnete Verwarnung unter **Website-Verwarnungen** auf. Dein Name wird nie angezeigt. Eine zurückgenommene oder abgelaufene Verwarnung wird dem Anbieter nicht angezeigt.

#### Nachrichten
Der Tab **Nachrichten** listet die Unterhaltungen des Anbieters auf einem breiten Bildschirm in zwei Spalten (Liste und Unterhaltung), auf dem Smartphone nacheinander. Filter: **Wartet auf Antwort**, **Alle** und **Website-Verwaltung**. Die Zahl neben dem Tab und die Einträge unter **Zu erledigen** zählen die Unterhaltungen, die auf den Anbieter warten. Nach mindestens 3 Antworten zeigt die Seite *Du antwortest normalerweise innerhalb von (Zeit)* und erinnert den Anbieter daran, dass eine Frage, die 24 Stunden unbeantwortet bleibt, der Website-Verwaltung gemeldet wird. **Der Website-Verwaltung schreiben** beginnt eine Unterhaltung mit dir. Bevor eine Buchung bestätigt ist, werden Telefonnummern, E-Mail-Adressen und Links in der Nachricht eines Kunden ausgeblendet. Die Kundenseite und dein eigener Nachrichten-Bildschirm sind unter [Nachrichten](../03-features-usage/messages.md) beschrieben.

![Anbieterbereich, Nachrichten](/img/docs/screens/vendor-panel-messages.webp)

*Anbieterbereich > Nachrichten: eine Kundenfrage, die auf Antwort wartet, mit Antwortfeld*

#### E-Mails an den Anbieter zu Buchungen
Ein Anbieter erhält eine E-Mail, wenn eines seiner Fahrzeuge gebucht wird und wenn sich der Status der Buchung ändert (Vorlagen **Neue Reservierung (Anbieter)** und **Reservierungsstatus geändert (Anbieter)**). Die E-Mail enthält den Namen des Kunden, die Reservierungsnummer, die Daten, die Gesamtsumme in der Shop-Währung und den **Zahlungsstatus**, wie ihn die Buchungsliste nennt. Sie enthält nie die E-Mail-Adresse oder Telefonnummer des Kunden oder einen Stornierungsgrund. Für die eigenen Fahrzeuge der Website wird nichts gesendet, ebenso wenig an einen gesperrten oder ausgeschlossenen Anbieter. Der Button öffnet den Tab **Buchungen**.

---

## 🛠️ Der Bildschirm „Anbieterverwaltung“ (was du tust) {#vendor-management-screen}

Tabs: **Aktive Anbieter**, **Ausstehende Bewerbungen**, **IBAN-Anfragen**, **Provision** und **Ausgeschlossen**, mit Zählern an denen, die auf dich warten. Die Links **Auszahlungsanfragen** und **Anbietereinstellungen** befinden sich im Seitenkopf.

### Aktive Anbieter
Eine durchsuchbare Tabelle (Filter nach Status: **Aktiv**, **Gesperrt**, **Gekündigt, Ausschluss aufgehoben** oder alle) mit Stadt, Anzahl der Fahrzeuge, Provisionssatz und Bewertung. **Details** öffnet die Seite des Anbieters.

Die Seite des Anbieters zeigt:
- **Kennzahlen:** verfügbares Guthaben, bezahlte Buchungen, Erstattungen und den Zuverlässigkeitswert.
- **Provision:** den geltenden Satz und seine Quelle sowie das Feld **Anbietersatz** (siehe [Provisionssätze](/docs/vendor/commission-rates)).
- **Status:** den Zustand, **Anbieter sperren** / **Anbieter reaktivieren** und **Anbieter verwarnen**.
- **Kontakt** und **Einsatzstadt** (du kannst die Stadt ändern), **Zahlungs- und Steuerdaten** (die IBAN ist maskiert; **Anzeigen** blendet sie ein und das Ansehen wird protokolliert; **IBAN zurücksetzen** entfernt sie, sodass der Anbieter eine neue eingibt).
- **Bewerbung:** Daten, wer freigegeben hat, die Annahme der Vereinbarung und die **Dokumente** (jedes Öffnen wird protokolliert). **Vereinbarung akzeptiert** zeigt die Zeit in der Zeitzone der Website.
- **Verwarnungen**, **Zuverlässigkeits- und Strafenverlauf**, **Auszahlungsverlauf** und die Liste **Fahrzeuge**.

### Sperren und reaktivieren
**Anbieter sperren** funktioniert nur bei einem aktiven Anbieter und **Anbieter reaktivieren** nur bei einem gesperrten; jede andere Anfrage wird abgelehnt. Beim Sperren wird dem Anbieter die Anbieterrolle entzogen, seine veröffentlichten und ausstehenden Fahrzeuge werden auf Entwurf gesetzt (sodass sie von der Website verschwinden), Kunden können ihm nicht mehr schreiben und er erhält eine E-Mail. **Anbieter reaktivieren** gibt die Rolle zurück und setzt die Fahrzeuge in Prüfung: Sie gehen wieder online, sobald du sie freigibst.

### Einen Anbieter verwarnen
**Anbieter verwarnen** findest du auf der Seite des Anbieters und, bei einer Anbieter-Unterhaltung, auf dem Bildschirm **Nachrichten**. Das Fenster bietet einen Grund (*Kunden von der Website weglenken*, *Kontaktdaten weitergeben*, *Unhöfliche oder respektlose Sprache*, *Irreführende Informationen* oder *Sonstiges*), eine Notiz an den Anbieter (bis zu 500 Zeichen) und, aus einer Unterhaltung heraus, **Auch die Meldung des Kunden schließen**. Nur der Anbieter sieht eine Verwarnung: im Bereich und per E-Mail (Vorlage **Website-Verwarnung (Anbieter)**).

Eine Verwarnung zählt eine bestimmte Anzahl von Monaten für den Zuverlässigkeitswert und für eine Sperrung und bleibt danach als ausgegraute Zeile gespeichert. Eine versehentlich erteilte Verwarnung kannst du mit **Zurücknehmen** zurücknehmen; ihre Punkte werden zurückgegeben. Erreicht die Zahl der zählenden Verwarnungen den Schwellenwert, schlägt die Seite vor, den Anbieter zu sperren; von selbst passiert nichts. Die drei Werte findest du unter **Einstellungen > Anbieter-Marktplatz > Gewichtung des Zuverlässigkeitswerts**:

| Einstellung | Standard |
| :--- | :--- |
| Abgezogene Punkte pro Website-Verwarnung | 10 |
| Monate, die eine Verwarnung zählt | 12 |
| Verwarnungen, bevor eine Sperrung vorgeschlagen wird | 3 |

### Für Entwickler: Verwarnungen
- REST (Namespace `mhm-rentiva/v1`, nur für Administratoren): `GET` und `POST /vendors/vendors/{id}/warnings` listen bzw. erteilen eine Verwarnung; `POST /vendors/vendors/{id}/warnings/{warning_id}/revoke` nimmt eine zurück.
- Die Action `mhmrentiva_vendor_warned( int $vendor_id, array $warning )` wird ausgelöst, nachdem eine Verwarnung gespeichert wurde (die E-Mail an den Anbieter hört darauf).

### Kündigen und ausschließen
Ganz unten auf der Seite des Anbieters beendet **Kündigen und ausschließen…** die Geschäftsbeziehung mit dem Anbieter. Du gibst einen Grund an (er wird gespeichert und dem Anbieter per E-Mail mitgeteilt) und setzt das Häkchen bei *Ich verstehe, dass dies nicht rückgängig gemacht werden kann*. Dann:
- wird die Anbieterrolle entfernt und der Bereich geschlossen;
- werden die Inserate von der Website genommen;
- werden offene Unterhaltungen geschlossen und bleiben gespeichert;
- geht das gesamte Restguthaben in eine einzige Auszahlungsanfrage (ohne Mindestbetrag);
- erhält der Anbieter eine E-Mail (**Anbieterstatus gekündigt (Anbieter)**);
- können sich das Konto und seine E-Mail-Adresse nie wieder bewerben, bis du den Ausschluss aufhebst.

Bereits getätigte Buchungen laufen weiter; du klärst sie mit den Kunden. Das Konto bleibt ein Kundenkonto und kann weiterhin mieten. Die Seite eines ausgeschlossenen Kontos zeigt eine Karte **Restguthaben** (**Auszahlungsanfrage für das Restguthaben anlegen**, falls sie nicht angelegt wurde) und eine Karte **Bankdaten**: Ein gekündigtes Konto kann keine eigene IBAN eingeben, daher gibst du dort IBAN und Kontoinhaber ein (verschlüsselt gespeichert; der Anbieter erhält eine E-Mail mit den letzten vier Ziffern).

### Ausgeschlossen
Der Tab **Ausgeschlossen** listet ausgeschlossene Konten auf: Konto, E-Mail, Datum, Grund, Anzahl der Verwarnungen und Guthaben. **Ausschluss aufheben** erlaubt dem Konto, sich erneut zu bewerben; die Anbieterrolle, die Inserate und die Unterhaltungen werden dadurch nicht zurückgegeben, und die Aufhebung bleibt gespeichert.

### IBAN-Anfragen und Provision
**IBAN-Anfragen** listet die IBAN-Änderungen auf, die Anbieter beantragt haben (aktuelle IBAN maskiert, beantragte IBAN); gib jede frei oder lehne sie ab. Eine Zeile zeigt das Datum, an dem die E-Mail-Adresse des Anbieters zuletzt geändert wurde; hat sich die Anfrage geändert, während du entschieden hast, wird die Entscheidung abgelehnt und du entscheidest erneut. Der Tab **Provision** enthält den globalen Satz und die Volumenstaffeln: siehe [Provisionssätze](/docs/vendor/commission-rates).

### Fahrzeuge von Anbietern auf Buchungsdokumenten {#vendor-documents}

Seit MHM Rentiva Pro 6.8.0 (benötigt MHM Rentiva 6.6.0 oder neuer). Die Unternehmensangaben auf den Dokumenten einer Buchung sind die der Website (**Einstellungen > Buchungsverwaltung**). Bei einem Fahrzeug, das einem Anbieter gehört, ist das nur die halbe Wahrheit: Die Website hat die Miete vermittelt, und der Anbieter vermietet das Fahrzeug. Daher gilt bei einer Buchung für das Fahrzeug eines Anbieters:

- **Hinweis für das Team.** Im Feld **Dokumente** der Buchung siehst du „Dieses Fahrzeug gehört einem Anbieter. Die Unternehmensangaben auf seinen Dokumenten sind die der Website.“.
- **Überschrift.** Der Mietvertrag und die Übergabe- und Rückgabeprotokolle stellen deinem Block die Überschrift „Vermittlungsplattform“ voran.
- **Fahrzeugeigentümer.** Die Dokumente ergänzen eine Zeile **Fahrzeugeigentümer** mit den Angaben des Anbieters, die beim Versiegeln des Dokuments übernommen werden, sodass jede Kopie (E-Mail, Ausdruck, Export personenbezogener Daten) sie trägt: der Name des Kontoinhabers (der Anzeigename, falls es keinen gibt), die Stadt und das Finanzamt mit einer 10-stelligen Steuernummer. Eine 11-stellige Nummer ist eine persönliche Ausweisnummer und wird nie gedruckt. Jede Angabe ist eine Zeile einfacher Text, höchstens 120 Zeichen.

Die Angaben stammen aus dem Profil des Anbieters und sind seine eigene Erklärung; die Website überprüft sie nicht. Der Name des Kontoinhabers ist ein Auszahlungsfeld; hat ein Anbieter dort den Namen einer anderen Person eingetragen, wird dieser Name gedruckt. Prüfe die Angaben im Profil des Anbieters, bevor du Dokumente eines neuen Anbieters herausgibst. Das funktioniert auch, wenn die Pro-Lizenz abgelaufen ist, sodass das Fahrzeug eines Anbieters nie wie eines wirkt, das die Website selbst vermietet. Eine Website ohne Anbieter sieht keine Änderung. Siehe [Mietdokumente](../03-features-usage/rental-documents.md).

### Verwandte Bildschirme
- **MHM Rentiva > Auszahlungsanfragen**: Auszahlungen freigeben und ablehnen, siehe [Auszahlungsanfragen](/docs/vendor/payout-requests).
- **MHM Rentiva > Anbietermeldungen**: was Anbieter melden oder anfechten, siehe [Anbietermeldungen](../03-features-usage/vendor-reports.md).
- **MHM Rentiva > Einstellungen > Anbieter-Marktplatz**: Auszahlungen (**Alle Anbieter-Auszahlungen einfrieren**, **Mindestbetrag für Auszahlungen**), Regeln für Inserate und Rückzüge, Gewichtung des Zuverlässigkeitswerts, **Einstellgebühr**, **Anbietervereinbarung** und **Auszahlungsabrechnung**.

:::note Verschlüsselungsschlüssel für IBANs und Ausweisdokumente
IBANs und Ausweisdokumente werden verschlüsselt gespeichert. Für den stärksten Schutz füge `wp-config.php` einen eigenen Schlüssel hinzu. Solange keiner gesetzt ist, zeigt die Seite „Anbieterverwaltung“ einen Hinweis mit einer fertigen Zeile; kopiere diese Zeile einmalig in `wp-config.php` oberhalb von „That's all, stop editing!“. Entferne sie danach nicht: Damit gespeicherte Daten können ohne sie nicht gelesen werden, und ein anderer oder fehlender Schlüssel macht sie unlesbar. Verschiebe die Zeile zusammen mit den WordPress-Schlüsseln, wenn du die Website umziehst. **Verstanden, nicht mehr anzeigen** blendet den Hinweis für dich aus; der Hinweis bleibt unter **Werkzeuge > Website-Zustand** erhalten. Siehe [Sicherheit & Datenschutz](/docs/vendor/security-privacy).
:::

---

## 🚐 5. Transfer-Standorte & Routenverwaltung für Anbieter (v4.23.0)

Anbieter können Standorte und Routen für Transfer-Services auswählen.

### Filterung nach Stadt
Im Fahrzeugformular für Anbieter (`[rentiva_vehicle_submit]`) werden nur die **Standorte** und **Routen** in der Stadt aus dem Profil des Anbieters aufgeführt. Die Stadt des Anbieters stammt aus **Mein Profil**, und auch der Server beschränkt Stadt, Standort und Route eines Inserats darauf.

### Preise pro Route
- Der Anbieter wählt die Routen aus, die er bedienen möchte.
- Für jede Route gibt er seinen eigenen Preis innerhalb des von dir festgelegten Minimums und Maximums ein.
- Kapazitätsangaben (Fahrgäste, Gepäck) werden auf Fahrzeugebene festgelegt.

### Admin-Ansicht
Auf dem Bearbeitungsbildschirm des Fahrzeugs werden die Stadt des Anbieters sowie seine ausgewählten Standorte und Routen angezeigt.

---

## 🔄 Verwaltung des Fahrzeug-Lebenszyklus (v4.24.0) {#-vehicle-lifecycle-management-v4240}

| Funktion | Detail |
|---------|-------|
| **Status** | Aktiv / Pausiert / Zurückgezogen / Abgelaufen / Prüfung ausstehend |
| **Inseratslaufzeit** | Festgelegt unter **Einstellungen > Anbieter-Marktplatz > Einstellungen für Inserate & Laufzeit**, vom Anbieter verlängerbar |
| **Rücktrittsgebühr** | Gestaffelt: 1., 2. sowie 3. und jeder weitere Rückzug innerhalb eines rollierenden Zeitraums, als Prozentsatz des durchschnittlichen Monatsumsatzes des Anbieters (Standard 10 %, 25 %, 50 %), unter **Einstellungen für Strafen beim Zurückziehen** |
| **Zuverlässigkeitswert** | Leistungsbewertung von 0–100 |
| **Pausieren** | Begrenzt pro Monat und pro Pause; kostet Vertrauenspunkte, kein Geld |
| **Wartezeit** | Nach einem Rückzug wartet der Anbieter, bevor er erneut inseriert; ein erneut eingestelltes Inserat wird erneut geprüft |

Der Anbieter sieht all das unter **Meine Inserate** und **Vertrauenswert**, wie oben beschrieben.

---

## 💰 Kostenpflichtiges Inseratssystem (v4.24.1) {#-paid-listing-system-v4241}

Anbieter können verpflichtet werden, über WooCommerce zu bezahlen, um ein Fahrzeuginserat zu veröffentlichen. Du kannst dies ein- oder ausschalten.

### Admin-Einstellungen (Einstellungen → Anbieter-Marktplatz → Einstellgebühr)

| Einstellung | Typ | Standard | Beschreibung |
|------|-----|-----------|----------|
| Einstellgebühr aktivieren | Checkbox | Aus | Aktiviert/deaktiviert das kostenpflichtige Inseratssystem |
| Gebührenmodell | Auswahl | Einmalig | `one_time` oder `per_period` (pro Inseratslaufzeit) |
| Höhe der Einstellgebühr | Zahl | 0 | Gebührenbetrag in der Shop-Währung |

### Zahlungsablauf

```mermaid
graph TD
    A[Vendor: Add / Renew / Relist Vehicle] --> B{Listing Fee Enabled?}
    B -- No --> C[Existing free flow]
    B -- Yes --> D[Vehicle saved as draft]
    D --> E[Listing fee product added to WC cart]
    E --> F[Redirect to WC checkout]
    F --> G{Payment completed?}
    G -- Yes --> H[Vehicle: Pending Review / Renewed]
    G -- No --> I[Vehicle remains draft, vendor can retry]
```

Im Bereich zeigt ein unbezahltes Inserat **Zahlung ausstehend** mit einem Button **Zahlung abschließen**, und die Liste **Zu erledigen** in der Übersicht erinnert den Anbieter daran.

### Auslösepunkte

| Aktion | Kostenloser Ablauf | Kostenpflichtiger Ablauf |
|-------|---------------|-------------|
| **Neues Fahrzeug** | Formular → Prüfung ausstehend | Formular → Entwurf → WC-Zahlung → Prüfung ausstehend |
| **Verlängerung** (abgelaufen) | AJAX → Lebenszyklus-Verlängerung | AJAX → WC-Zahlung → Lebenszyklus-Verlängerung |
| **Erneut inserieren** (zurückgezogen) | AJAX → Lebenszyklus-Neueinstellung | AJAX → WC-Zahlung → Lebenszyklus-Neueinstellung |

### WooCommerce-Produkt

- **Typ:** `WC_Product_Simple` (virtuell, versteckt)
- **Artikelnummer (SKU):** `mhm-rentiva-listing-fee`
- **Sichtbarkeit:** Im Shop ausgeblendet (nicht in Shop- oder Suchergebnissen angezeigt)
- **Preis:** Dynamisch aus den Admin-Einstellungen gelesen
- **Warenkorb-Meta:** `_mhmrentiva_listing_vehicle_id`, `_mhmrentiva_listing_action` (new/renew/relist)
- **Automatische Erstellung:** Wird automatisch angelegt, wenn die Funktion zum ersten Mal aktiviert wird

### Bestandsschutzregel

- Bestehende aktive Fahrzeuge sind nicht betroffen, wenn die Funktion aktiviert wird
- Bei Ablauf der Inseratslaufzeit ist eine Verlängerungszahlung erforderlich
- Es werden keine Gebühren rückwirkend erhoben

### Verhältnis zur Provision

Einstellgebühr und Provision sind **voneinander unabhängig:**
- Der Anbieter zahlt die Einstellgebühr (im Voraus, pro Inserat)
- Der Anbieter zahlt Provision (prozentual, pro Buchung)
- Es gibt keinen Rabatt und keine Verrechnung zwischen beiden

### Technische Klasse

**`ListingFeeManager`** (`src/Admin/Vehicle/ListingFeeManager.php`):
- `is_enabled()` — Prüft, ob die Funktion aktiv ist
- `requires_payment(string $action)` — Ermittelt, ob für die jeweilige Aktion eine Zahlung erforderlich ist
- `get_or_create_product()` — Erstellt das WC-Produkt oder gibt das vorhandene zurück
- `add_to_cart(int $vehicle_id, string $action)` — Legt es in den Warenkorb und gibt die Zahlungs-URL zurück
- `on_order_completed()` — Veröffentlicht das Fahrzeug, wenn die Bestellung abgeschlossen ist

---

## 💵 Provision und der Restbetrag {#commission-and-the-remainder}

Diese Regeln gelten für Fahrzeuge, die einem Anbieter gehören. Die eigenen Fahrzeuge der Website folgen der Lite-Einstellung **Restzahlung** und erzeugen keine Provision.

- **Der Restbetrag wird immer online bezahlt.** Bei einem Fahrzeug eines Anbieters zahlt der Kunde den Rest einer Buchung mit Anzahlung über einen Zahlungslink, bevor die kostenlose Stornierung endet. Die Lite-Einstellung **Einstellungen > Buchung > Restzahlung** gilt nur für die eigenen Fahrzeuge der Website. Ein Transfer eines Anbieters, der zu spät gebucht wird, um eine Anzahlung zu nehmen, wird vollständig bezahlt. Ein zur Frist unbezahlter Restbetrag storniert die Buchung ohne Erstattung, wie in Lite beschrieben.
- **Provision wird für jede bezahlte Bestellung einer Buchung verbucht:** die Anzahlung, den Restbetrag und jede Preisänderung, jeweils als eigene Gutschrift, in dem Moment, in dem die Bestellung **In Bearbeitung** ist. Bei Nachnahme wird sie verbucht, wenn die Bestellung **Abgeschlossen** ist. Setzt du eine solche Bestellung von Abgeschlossen auf **In Bearbeitung** zurück, wird ihre Provision zurückgehalten (die Zahlung gilt als noch nicht eingegangen), und eine Bestellnotiz sagt, sie erst nach Zahlungseingang freizugeben. Wird die Bestellung erneut abgeschlossen, wird sie freigegeben.
- **Ist eine Bestellung nicht mehr bezahlt** (storniert, angehalten, ausstehend oder fehlgeschlagen), ohne dass sie vollständig erstattet wurde, wird ihre Provision **zurückgehalten**: Sie verschwindet aus dem Guthaben des Anbieters, den ausstehenden Beträgen und den Auszahlungen und wird in den Kontobewegungen des Anbieters als **In Wartestellung** angezeigt. Ein Admin-Hinweis nennt die Bestellung und bietet **Provision freigeben**, **Bestellung erstatten** (in WooCommerce) oder **Bestellung öffnen** an. Eine vollständige Erstattung hebt die Zurückhaltung von selbst auf. Eine Buchung, die zusammen mit anderen Artikeln in einer Bestellung online bezahlt wurde, kann nicht gutgeschrieben werden; der Hinweis bietet dann **Ohne Provision schließen** an.
- **Eine Buchung, für die bereits Geld gebunden ist, kann nicht zwischen den Fahrzeugen der Website und den Fahrzeugen eines Anbieters verschoben werden.** Innerhalb derselben Seite behält die Buchung ihre Bedingungen.
  Ab MHM Rentiva Pro 6.7.2 gilt dieselbe Regel für das Fahrzeug eines anderen Anbieters: Die Buchung lässt sich nur auf die übrigen Fahrzeuge desselben Anbieters verschieben.
- **Provision wird auch bei abgelaufener Lizenz verbucht.** Solange Pro aktiv ist, werden Gutschriften, Erstattungen und Zurückhaltungen auch dann geschrieben, wenn die Lizenz abgelaufen ist oder verlängert wird; so sind die Einnahmen des Anbieters vollständig, wenn die Lizenz zurückkommt. Auszahlungen (Auszahlungsanträge, Abrechnungen, Freigabe des Guthabens, das Anbieter-Panel) benötigen weiterhin die Lizenz. Das Fahrzeug eines Anbieters zieht den Restbetrag weiter online ein. Bestellungen, die bezahlt werden, während Pro deaktiviert ist, werden nicht erfasst.

Die Zahlen findest du unter [Auszahlungen & Hauptbuch](/docs/vendor/payouts-ledger) und [Provisionssätze](/docs/vendor/commission-rates).

---

## 🔗 WooCommerce „Mein Konto“ – Tab „Anbieterbereich“ {#my-account-vendor-panel-tab}

Ein Anbieter sieht in „Mein Konto“ einen Tab **Anbieterbereich**; er öffnet die Seite des Anbieterbereichs. Alle anderen sehen **Anbieter werden** (die Bewerbung), und ein Bewerber sieht **Meine Anbieter-Bewerbung**. Die alte „Mein Konto“-Adresse des Anbieterbereichs leitet auf die Bereichsseite weiter.

---

## Zusammenfassung des Abschnitts
- Du verwaltest Bewerbungen, Anbieter, IBAN-Änderungen, Provision und Ausschlüsse auf einem Bildschirm, **MHM Rentiva > Anbieterverwaltung**.
- Anbieter arbeiten im Anbieterbereich: Übersicht, Inserate, Buchungen, Einnahmen und Auszahlungen, Bewertungen, Vertrauenswert, Nachrichten und Profil.
- Verwarnungen, Sperrung und **Kündigen und ausschließen** sind deine Werkzeuge gegen Regelverstöße; der Anbieter sieht die Verwarnungen im Bereich.
- Provision wird pro bezahlter Bestellung verbucht und zurückgehalten, wenn eine Bestellung nicht mehr bezahlt ist.
- Dokumente für das Fahrzeug eines Anbieters nennen die Website als Vermittlungsplattform und drucken den Anbieter als Fahrzeugeigentümer.

## Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Buchungsdokumente für das Fahrzeug eines Anbieters nennen die Website als Vermittlungsplattform und drucken die Angaben des Anbieters als Fahrzeugeigentümer. |
| 03.12.2026 | Pro 6.7.2 | Provision wird auch bei abgelaufener Lizenz verbucht; eine auf In Bearbeitung zurückgesetzte Nachnahme-Bestellung wird zurückgehalten; eine bezahlte Buchung bleibt bei ihrem Anbieter; ausstehende Provision wird 7 Tage nach der Zahlung freigegeben. |
| 02.12.2026 | Pro 6.7.1 | Die Freigabe vergibt die Profiladresse; die Anbieterrolle bleibt beim Speichern des Profils erhalten; Spalte Status und Zeit der Vereinbarung lokalisiert. |
| 01.12.2026 | Pro 6.7.0 | Neu aufgebauter Anbieterbereich (Übersicht, Inserate, Buchungen, Einnahmen und Auszahlungen, Vertrauenswert, Nachrichten, Profil), Website-Verwarnungen, „Kündigen und ausschließen“ und der Tab „Ausgeschlossen“, Regeln für Sperren/Reaktivieren, Restbetrag bei Anbieterfahrzeugen immer online, zurückgehaltene Provision. |
| 07.05.2026 | 4.43.0 | Aktion zum Aufheben der Sperrung. |
| 06.05.2026 | 4.40.0 | Anbieterverwaltung als React-Single-Page-Bildschirm. |
| 01.04.2026 | 4.24.1 | Kostenpflichtiges Inseratssystem, Anzeige der Restlaufzeit, Menülink in „Mein Konto“. |
| 29.03.2026 | 4.24.0 | System für den Fahrzeug-Lebenszyklus. |
| 26.03.2026 | 4.23.0 | Verwaltung von Transfer-Standorten/-Routen für Anbieter und Preise pro Route. |
| 19.03.2026 | 4.21.2 | Rollen, Durchsetzung der Eigentumsrechte und Details zum Onboarding. |

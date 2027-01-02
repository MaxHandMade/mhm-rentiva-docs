---
id: bookings
title: "Buchungsverwaltung"
sidebar_label: "Buchungen"
sidebar_position: 6
slug: /features-usage/bookings
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Aktualisiert](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Buchungen sind der operative und finanzielle Kern des MHM-Rentiva-Systems. Unter **MHM Rentiva > Buchungen** überwachst du den gesamten Buchungsverkehr, legst neue Einträge an und verwaltest die Zahlungsflüsse.

Zu den Warenkorb- und Kassenseiten, die der Kunde sieht (die Beschriftungen „Jetzt bezahlen“ und Anzahlung, Gastkonten, warum eine unbezahlte Bestellung nicht bezahlt werden kann), siehe [Zahlungen](../02-core-configuration/payments.md).

---

## 📊 Buchungsliste und Filter

Oben auf der Seite zeigen vier Karten den aktuellen Stand deiner Flotte:
- **Buchungen gesamt:** Alle Buchungen, die sich nicht im Papierkorb befinden, und wie viele davon in diesem Monat erstellt wurden.
- **Ausstehend:** Buchungen, die noch auf Freigabe oder Zahlung warten, und wie viele davon in dieser Woche erstellt wurden.
- **Abgeschlossen:** Beendete Mieten, und wie viele davon in diesem Monat.
- **Buchungswert diesen Monat:** Der gebuchte Preis (nicht die eingenommenen Beträge) der in diesem Monat erstellten bestätigten, laufenden und abgeschlossenen Buchungen sowie die Veränderung gegenüber dem Vormonat.

Unter den Karten filtert eine Reihe von Status-Chips die Liste: **Alle**, **Ausstehend**, **Bestätigt**, **Laufend**, **Abgeschlossen** und **Storniert** werden immer angezeigt, jeweils mit ihrer Anzahl. Andere Status (zum Beispiel Erstattet) erscheinen nur, wenn mindestens eine Buchung diesen Status hat.

Neben den Chips grenzen die Dropdowns **Alle Zahlungen** und **Alle Zahlungsmethoden** sowie die Felder **Buchungs-ID** und **Kennzeichen** die Liste weiter ein.
- Der Zahlungsfilter bietet dieselben Status, die die Spalte **Zahlung** anzeigt: Unbezahlt, Ausstehend, Bezahlt, Teilweise bezahlt, Teilweise erstattet, Erstattet, Storniert usw. Es werden nur Status aufgeführt, die mindestens eine Buchung hat.
- **Bezahlt** liefert keine Anzahlungsbuchungen, bei denen noch ein Restbetrag offen ist; diese findest du unter **Teilweise bezahlt**.
- Der Zahlungsfilter wirkt zusammen mit dem Status-Chip und funktioniert auch in der Papierkorb-Ansicht.

**Listenspalten:** Kunde, Buchungs-ID, Fahrzeug, Zeitraum, Gesamt, Anzahlungsbetrag, Restbetrag, Zahlung, Status und Buchungstyp. Ein kleines **M** neben dem Typ kennzeichnet eine manuell eingegebene Buchung. Die Spalte **Zahlung** nennt außerdem die tatsächliche Zahlungsmethode der Bestellung, zum Beispiel dein Überweisungs-Gateway (seit 6.6.0). In der Spalte Zahlung lautet das Badge Unbezahlt oder Ausstehend (gelb), Bezahlt (grün), Teilweise bezahlt (blau) oder Erstattet / Fehlgeschlagen / Storniert (rot). Die Spalten **Buchungs-ID**, **Buchungstyp** und **Anzahlungsbetrag** sind standardmäßig ausgeblendet; du kannst sie oben auf der Seite unter **Ansicht anpassen** einblenden. Der **Restbetrag** einer stornierten oder erstatteten Buchung wird durchgestrichen angezeigt.

Bei einer **ausstehenden** Buchung hat die Zeile einen Link **Freigeben**, der sie bestätigt, ohne die Buchung zu öffnen.

Solange eine Aufbewahrungsfrist festgelegt ist, überspringen die Sammelaktionen **In den Papierkorb verschieben**, **Endgültig löschen** und **Papierkorb leeren** aufbewahrte Buchungen, und die Liste nennt, wie viele aufbewahrt wurden und ab welchem frühesten Datum sie entfernt werden können (siehe [Mietdokumente](../03-features-usage/rental-documents.md)).

(Pro) Wenn deine Lizenz den Export umfasst, sehen Administratoren in der Werkzeugleiste der Liste außerdem einen Button **Export**. Er öffnet die Export-Ansicht. Redakteure und Websites ohne die Export-Funktion sehen ihn nicht.

### Kalenderansicht

Der Umschalter **Liste** / **Kalender** über der Tabelle zeigt dieselben Buchungen als Flottenkalender: eine Zeile pro Fahrzeug, eine Spalte pro Tag des ausgewählten Monats. Mit den Monatspfeilen wechselst du zwischen den Monaten; die Status-Chips und Filter gelten auch für den Kalender. Die Fahrzeuge sind nach ihrer nächsten bevorstehenden Abholung sortiert (ausstehende oder bestätigte Buchungen, Transfers eingeschlossen), die früheste zuerst, über alle Seiten hinweg; Fahrzeuge ohne anstehende Buchung folgen nach Namen.

**Zellenfarben (Legende):**
- <span style={{color: '#f0c33c'}}>●</span> **Ausstehend**
- <span style={{color: '#2f80c4'}}>●</span> **Bestätigt**
- <span style={{color: '#37a24a'}}>●</span> **Laufend**
- <span style={{color: '#b8bbc0'}}>●</span> **Abgeschlossen** (hellgrau)
- Rote diagonale Streifen: **Gesperrter Tag** (ein Tag, der in der Bearbeitungsansicht des Fahrzeugs geschlossen wurde)
- Weiß: **Verfügbar**

Stornierte und erstattete Buchungen belegen kein Fahrzeug und werden daher nicht eingefärbt. Wenn du im Kalender den Chip **Storniert** auswählst, weist dich die Seite darauf hin, zur Listenansicht zu wechseln.

Klicke auf eine eingefärbte Zelle, um eine Zusammenfassung mit Kunde, Fahrzeug, Kennzeichen, Abhol- und Rückgabezeiten, Gesamtpreis und einem Button **Buchung bearbeiten** zu öffnen. Fallen mehrere Buchungen auf denselben Tag, werden alle aufgelistet.

![Buchungen > Kalenderansicht, monatlicher Belegungskalender](/img/docs/screens/bookings-calendar.webp)

![Buchungszusammenfassung, geöffnet über einen gebuchten Tag: Kunde, Fahrzeug, Abholung und Rückgabe mit Uhrzeiten, Gesamtbetrag und Erstellungsdatum](/img/docs/screens/bookings-calendar-popup.webp)

---

## ➕ Neue Buchung

Mit **Neue Buchung hinzufügen** erfasst du Anfragen, die telefonisch oder persönlich eingehen. Der Seitenkopf lautet „← Buchungen · Neuer Eintrag · von einem Administrator hinzugefügt“. Das Formular hat folgende Abschnitte:

1.  **Fahrzeug & Kunde:** Wähle das Fahrzeug, dann einen bestehenden Kunden, oder wähle **+ Neuen Kunden erstellen** und gib Vorname, Nachname, E-Mail und Telefon ein.
2.  **Daten & Dauer:** Datum und Uhrzeit von Abholung und Rückgabe. Die Rückgabe muss nach der Abholung liegen.
3.  **Zusatzleistungen:** Hake die vom Kunden gewünschten Zusatzleistungen an und lege die Mengen fest. Eine Leistung mit Tagespreis wird multipliziert mit der Anzahl der Miettage angezeigt.
4.  **Zahlung & Notizen:** Wähle die **Zahlungsart** (**Vollständige Zahlung** oder **Anzahlung**; Anzahlung ist vorausgewählt), die **Zahlungsart** (**Offline** ist vorausgewählt, oder **Online**), den **Status** (**Ausstehend** oder **Bestätigt**; Bestätigt ist vorausgewählt) und eventuelle Notizen. Bei **Online** weist ein Hinweis darauf hin, dass der Zahlungslink separat gesendet wird.

Klicke auf **Preis berechnen**. Das Preisfeld zeigt den Fahrzeugbetrag, die Zusatzleistungen und den Gesamtbetrag; bei einer Anzahlung zeigt es außerdem die Zeilen **Anzahlung** und **Verbleibend**. Klicke dann auf **Buchung erstellen**. Ein Feld für die Anzahl der Gäste gibt es nicht.

**Land und Bundesland eines neuen Kunden.** Die Karte für neue Kunden hat optionale Felder für **Land** und Bundesland. Die Länderliste stammt aus WooCommerce (die Länder, in die dein Shop verkauft, wobei das Land des Shops vorausgewählt ist). Für ein Land mit einer Bundeslandliste wählst du daraus aus; für ein Land ohne Liste gibst du die Region ein; für ein Land, das keine Bundesländer verwendet oder dessen Kasse das Bundeslandfeld ausblendet (zum Beispiel Zypern, Bosnien und Herzegowina, Botswana), wird das Feld nicht angezeigt. Die Werte werden als Rechnungsland und -bundesland des Kunden in WooCommerce gespeichert.

**Kundenkonto.** Wenn hier ein neuer Kunde erstellt wird, erhält der Kunde eine E-Mail, um sein eigenes Passwort festzulegen, und die Erfolgsmeldung weist darauf hin.

### Buchungen, die außerhalb der Website bezahlt werden

Eine Buchung, die du manuell mit der Zahlungsart **Offline** eingibst (Bar- oder Kartenzahlung bei Abholung, eine Überweisung, die du selbst prüfst), hat keine Zahlungsfrist. Sie wird nicht automatisch storniert, wenn das Zahlungsfenster abläuft oder der Abholtag verstreicht, und der Kunde erhält keine E-Mail „Zahlungsfrist abgelaufen“. Eine manuell eingegebene Buchung mit der Zahlungsart **Online** sowie jede auf der Website getätigte Buchung behält ihre Zahlungsfrist (**Zahlungsfrist (Minuten)** unter **Einstellungen › Buchung**, verwendet zusammen mit **Automatische Stornierung aktivieren**).

:::info Geändert in 6.4.0
Manuell eingegebene Offline-Buchungen wurden früher durch den automatischen Durchlauf storniert. Beim Update blockieren ältere Buchungen, die auf diese Weise storniert wurden, ihr Fahrzeug wieder. Hat in der Zwischenzeit ein anderer Kunde diese Daten gebucht, bleibt die Buchung unverändert und unter **Protokolle** erscheint eine Warnung mit Link zu dieser Buchung.
:::

### Grenzen für Miettage und das Preisfeld {#rental-day-limits}

Seit 6.7.0 gelten die Mindest- und Höchstmietdauer (**Einstellungen › Fahrzeugverwaltung** und mit MHM Rentiva Pro die **Mindesttage** eines Zeitraums im [Preiskalender](./pricing-calendar.md)) auch für Buchungen, die Mitarbeitende eintragen:

- **Preis berechnen** zeigt einen Hinweis, wenn die Daten außerhalb der Grenzen liegen, und **Buchung erstellen** wird abgelehnt.
- Hast du es mit dem Kunden so vereinbart, setze unter den Daten das Häkchen bei **Außerhalb der Mietregeln speichern** und speichere erneut. Der Buchungsverlauf hält fest, wer gespeichert hat und welche Regel nicht erfüllt war.
- Bei einer bestehenden Buchung läuft dieselbe Prüfung, wenn du Fahrzeug, Daten oder Uhrzeiten änderst. Eine Aktualisierung, die nur eine Notiz oder den Status ändert, ist nicht betroffen.

Das Preisfeld zeigt die Zeile **Tagesdifferenz**, wenn eine Saison, ein Sonderzeitraum oder ein Wochentagsmultiplikator den Tagespreis verändert. Sie ersetzt die frühere Wochenendzeile.

---

## 📝 Buchung bearbeiten (Aufbau der Ansicht)

Öffne eine Buchung aus der Liste, um sie zu bearbeiten. Der Seitenkopf lautet „← Buchungen · Kunden-, Fahrzeug- und Zahlungsdetails“. Der Standardaufbau ist:

**Rechte Spalte**
- **Buchungsstatus:** eine kurze Zusammenfassung (Fahrzeug, Tage, Gesamtbetrag), der Button **Buchung stornieren** mit dem Hinweis „Die Stornierung startet die Erstattung des gezahlten Betrags und sendet dem Kunden eine Benachrichtigung.“ sowie die üblichen Buttons **Aktualisieren** und **In den Papierkorb verschieben**. Enthält die Bestellung auch andere Buchungen oder Produkte, wird nur der Anteil dieser Buchung erstattet (siehe [unten](#shared-orders)).
- **Kundenkonto:** Name und E-Mail des Kunden, ein Link **Kundenprofil anzeigen** und eine Zeile **Land / Bundesland** (Rechnungsland und -bundesland des Kunden in WooCommerce). Ist kein Konto verknüpft und hat die Buchung eine E-Mail-Adresse, erstellt **Kundenkonto erstellen** eines und der Kunde erhält eine E-Mail, um sein Passwort festzulegen. Die Box zeigt außerdem die Zeile **Mietvertrag**: **Akzeptiert** mit Datum und Version des Textes oder „Keine Zustimmung (Admin-Buchung)“ bei einer Buchung, die du manuell eingegeben hast.
- **Zahlungsbeleg:** wird nur angezeigt, wenn der Kunde einen Beleg für eine Banküberweisung hochgeladen hat. Siehe [Beleg des Kunden](#customer-receipt).
- **Erstattung:** der Erstattungsstatus und die Erstattungsaktionen. Siehe [Stornierung und Erstattung](#cancellation-and-refund).
- **E-Mail an Kunden senden:** siehe [E-Mail an Kunden senden](#send-email-to-customer).

**Linke Spalte**
- **Buchungsdetails bearbeiten:** Buchungsreferenz und -typ, Fahrzeug, Datum und Uhrzeit von Abholung und Rückgabe, Status, Zusatzleistungen mit Mengen und besondere Hinweise. Ein Feld für die Anzahl der Gäste gibt es nicht (ein bereits gespeicherter Wert bleibt erhalten).
- **Zahlungsverwaltung:** Beträge, Zahlungsstatus, Fristen, Zahlungsverlauf, Buchungsverlauf und Notizeingabe (siehe unten).
- **Dokumente** und **Übergabe und Rückgabe** (seit 6.6.0): der Mietvertrag der Buchung, die Einträge zum Hinweis zur Vorauszahlung, die Übergabe- und Rückgabeprotokolle und die Aufbewahrungssperre. Siehe [Mietdokumente](../03-features-usage/rental-documents.md). Bei einer Buchung, die noch nicht gespeichert wurde, stehen sie nicht zur Verfügung.

Die Boxen lassen sich verschieben, und der Aufbau wird pro Benutzer gespeichert; die obige Reihenfolge gilt, bis du sie umordnest.

**Zahlungsstatus-Badges** in der Box Zahlungsverwaltung: Bezahlt ist grün; Teilweise bezahlt, Ausstehend und Ausstehende Prüfung sind gelb; Unbezahlt, Fehlgeschlagen und Storniert sind rot; Erstattet und Teilweise erstattet sind blau.

### Das Fahrzeug ist im Papierkorb

Wurde das Fahrzeug der Buchung in den Papierkorb verschoben oder ist es nicht mehr veröffentlicht, zeigt die Fahrzeugliste es weiterhin als ausgewählt an, mit „— Im Papierkorb“ neben dem Namen, und ein Hinweis darunter erklärt, dass Kunden seine Seite nicht mehr öffnen können und dass du es aus der Fahrzeugliste wiederherstellen oder ein anderes Fahrzeug wählen kannst. Wählst du ein anderes Fahrzeug, verschwindet der Hinweis.

### Fahrzeug wechseln

Mit **Aktualisieren** kannst du eine Buchung auf ein anderes Fahrzeug verlegen. Was dann passiert, hängt vom Geld ab:

- **Noch nichts bezahlt:** Die Buchung wird so behandelt, als wäre sie für das neue Fahrzeug getätigt worden, und übernimmt dessen Bedingungen für die Restzahlung. Bei einem Fahrzeug, dessen Restbetrag online bezahlt wird, wird sie zu einer Buchung mit vollständiger Zahlung, die per Zahlungslink bezahlt wird.
- **Eine Zahlung eingegangen oder in Bearbeitung** (zum Beispiel eine zurückgestellte Banküberweisung, ein noch nicht abgeschlossener Bezahlvorgang oder eine Kartenzahlung, die wiederholt werden kann): Die Buchung behält die Bedingungen, unter denen sie bezahlt wurde, und der Restbetrag geht nicht verloren. Du kannst sie auf ein anderes Fahrzeug derselben Art verlegen: deine eigenen Fahrzeuge untereinander oder Fahrzeuge von Anbietern untereinander. Mit MHM Rentiva Pro 6.7.2 lässt sich die Buchung eines Anbieters nur auf Fahrzeuge desselben Anbieters verschieben; das Verschieben auf das Fahrzeug eines anderen Anbieters wird mit „Eine bezahlte Buchung kann nicht auf das Fahrzeug eines anderen Anbieters verschoben werden. Storniere sie und lege eine neue Buchung an.“ abgelehnt (oder, bei einer laufenden Zahlung, mit einem Hinweis, auf die Zahlung zu warten oder ihre Bestellung zu stornieren).
- **Zwischen deinen eigenen Fahrzeugen und Fahrzeugen von Anbietern** wird eine Buchung, für die Geld eingegangen oder unterwegs ist, nicht verlegt. Das Fahrzeug bleibt unverändert, der Rest des Formulars wird gespeichert und ein Hinweis fordert dich auf, die Zahlung abzuwarten oder ihre Bestellung zu stornieren, bzw. bei einer bezahlten Buchung diese zu stornieren und eine neue zu erstellen.

### Daten und geschlossene Tage

Datum und Uhrzeit der Rückgabe müssen nach der Abholung liegen. Ist das nicht der Fall, verhindert der Browser das Speichern, und falls ein ungültiger Zeitraum dennoch den Server erreicht, wird er nicht gespeichert und die Daten bleiben unverändert. Hat das Fahrzeug im Zeitraum geschlossene Tage, wird die Buchung gespeichert und ein Hinweis nennt diese Tage.

### Beleg des Kunden {#customer-receipt}

Hat der Kunde einen Beleg für eine Banküberweisung hochgeladen, zeigt die Box **Zahlungsbeleg** die Datei (**Anzeigen/Herunterladen**), ihren Status (Eingereicht, Freigegeben oder Abgelehnt), eine **Admin-Notiz** und die Buttons **Beleg freigeben** und **Beleg ablehnen**.

---

## 🔄 Wann der Preis neu berechnet wird

**Aktualisieren** berechnet den Preis nur dann neu, wenn sich etwas geändert hat, das ihn beeinflusst: das Fahrzeug, Datum oder Uhrzeit von Abholung oder Rückgabe oder die Zusatzleistungen und ihre Mengen. Änderst du bei einer bezahlten Buchung nur den Status oder eine Notiz, bleiben Gesamtbetrag und Zeilen der Zusatzleistungen unverändert.

Wenn sich der Preis ändert:
- **Der bereits eingenommene Betrag bleibt erhalten.** Verlängerst du eine bezahlte Buchung oder wird sie teurer, wird sie zu einer Anzahlungsbuchung: Das Gezahlte ist die Anzahlung, die Differenz ist der **Restbetrag**, und du ziehst ihn mit **Restbetrag verarbeiten** oder über einen Zahlungslink ein.
- **Ein neuer Gesamtbetrag unter dem eingenommenen Betrag wird nicht gespeichert.** Fahrzeug, Daten und Zusatzleistungen bleiben wie gespeichert (Notizen und andere Felder werden gespeichert), und eine Meldung fordert dich auf, die Buchung zu stornieren, die Zahlung zu erstatten und eine neue Buchung zu erstellen.
- **Der Gesamtbetrag kann nicht geändert werden**, solange für die Buchung ein Link für die Restzahlung existiert, wenn eine erstattete Buchung einen höheren Gesamtbetrag erhalten würde, wenn die Buchung in mehr als einer Währung oder in einer anderen Währung als der des Shops bezahlt wurde oder wenn sie in einer Bestellung bezahlt wurde, die auch andere Buchungen oder Produkte enthält. Die Meldung nennt den jeweiligen Fall; um den Preis in diesen Fällen zu ändern, storniere die Buchung und erstelle eine neue.

Bei einer Anzahlungsbuchung, die noch gar nicht bezahlt wurde (keine Zahlung eingegangen, keine WooCommerce-Bestellung), folgt eine prozentuale Anzahlung dem neuen Gesamtbetrag mit dem Satz, zu dem die Buchung getätigt wurde: Eine Anzahlung von 10 % bleibt 10 % des neuen Gesamtbetrags, und der Restbetrag wird entsprechend eingetragen. Der aktuelle Anzahlungssatz in den Einstellungen wird nicht auf eine bestehende Buchung angewendet.

**Shops, die Preise ohne Steuer eingeben.** Wird eine solche Buchung neu berechnet, nachdem ihre Anzahlung bezahlt wurde, berücksichtigt der Restbetrag die Steuer der Anzahlung, und die Bearbeitungsansicht akzeptiert jeden gültigen neuen Gesamtbetrag. Wenn MHM Rentiva ermittelt, wie viel Geld nach einer Erstattung einbehalten wurde, zählt es die Erstattung ohne ihre Steuer. Eine Anzahlung mit festem Betrag, eine mit einer Bestellung verknüpfte Buchung oder eine Buchung mit einer Zahlung behält ihre Anzahlung unverändert; nur der Restbetrag folgt dem neuen Gesamtbetrag.

---

## 💰 Anzahlung und Restzahlung

Die Box **Zahlungsverwaltung** zeigt **Zahlungsart** (Anzahlung oder Vollständige Zahlung), **Zahlungsart** (Online oder Offline), **Gesamtbetrag**, **Anzahlungsbetrag**, **Restbetrag**, **Miettage** und **Anzahlungsart**, gefolgt vom Zahlungsstatus, den **Stornierungsbedingungen** (die Frist und ob die Buchung noch storniert werden kann) und der **Zahlungsfrist**.

Eine Anzahlungsbuchung, deren Anzahlung bezahlt ist, bei der aber noch ein Restbetrag offen ist, zeigt in der Box und in der Liste **Teilweise bezahlt**. Eine Buchung, die vor Einführung des Anzahlungssystems getätigt wurde, zeigt einen Hinweis, dass keine Anzahlungsinformationen verfügbar sind.

**Buttons:**
- **Zahlung als erhalten markieren:** für eine Buchung, die ausstehend oder bestätigt und noch nicht bezahlt ist (zum Beispiel eine Banküberweisung, die du geprüft hast). Er markiert die Zahlung als erhalten und bestätigt die Buchung.
- **Restbetrag verarbeiten:** für eine Anzahlungsbuchung, deren Anzahlung bezahlt ist und bei der ein Restbetrag offen ist. Er erfasst den Restbetrag als eingenommen; die Buchung wird bestätigt oder abgeschlossen, wenn die Miete bereits beendet ist.
- **Zahlungslink senden:** sendet dem Kunden per E-Mail einen Zahlungslink für den Restbetrag. Er wird nicht angeboten, wenn die Anzahlung außerhalb von WooCommerce bezahlt wurde; verwende dort **Restbetrag verarbeiten**.
- **Ohne Erstattung stornieren:** nur bei einer Buchung, deren Restbetrag online bezahlt wird (siehe [Restzahlung](../02-core-configuration/payments.md#remaining-payment)), sobald die Zahlungsfrist des Kunden abgelaufen ist. Du musst einen Grund für den Buchungsverlauf angeben. Was der Kunde bezahlt hat, wird einbehalten, und der Kunde erhält die Stornierungs-E-Mail. Eine Anfrage ohne Grund wird auch auf dem Server abgelehnt („Gib zuerst den Grund für den Buchungsverlauf ein.“).

Bei einer Buchung, deren Restbetrag online bezahlt wird, werden **Zahlung als erhalten markieren** und **Restbetrag verarbeiten** nicht angezeigt, und der Kunde kann keinen Beleg hochladen: Jede Zahlung läuft über eine WooCommerce-Bestellung. Ist nach der Übergabe des Fahrzeugs noch Geld offen, zeigt die Box eine Zeile **Offener Betrag**; sende dem Kunden einen Zahlungslink.

**Stornierte und abgeschlossene Buchungen** (seit 6.6.1)

- **Restbetrag verarbeiten** und **Zahlung als erhalten markieren** werden bei einer stornierten, erstatteten, als Nichterscheinen markierten oder im Papierkorb liegenden Buchung nicht angezeigt; eine trotzdem gesendete Anfrage wird abgelehnt. Öffne die Buchung zuerst wieder.
- Wenn **Restbetrag verarbeiten** den Restbetrag erfasst, behält eine bereits übergebene (laufende) oder abgeschlossene Buchung ihren Status; eine ausstehende oder bestätigte Buchung wird bestätigt, oder abgeschlossen, wenn die Miete bereits beendet ist. Eine ausstehende Buchung wird nur bestätigt, solange das Fahrzeug für ihre Termine noch frei ist.
- **Zahlung als erhalten markieren** wird auch angezeigt, solange eine Buchung auf Zahlung wartet und solange ein Zahlungsbeleg auf Prüfung wartet. Nach Übergabe oder Abschluss der Buchung wird es ausgeblendet.

### Mietanfragen: Zahlung bei Abholung {#rental-requests}

Mit [Zahlung bei Abholung](../02-core-configuration/payments.md#pay-at-pickup) kommt eine Buchung von der Website als Anfrage an und online wird nichts bezahlt.

| In der Liste | Bedeutung |
| :--- | :--- |
| **Ausstehend**, darunter „bis …“ | Die Anfrage wartet auf deine Antwort. In der Zeile stehen **Freigeben** und **Ablehnen**. |
| **Fällig bei Abholung** | Es ist noch nichts bezahlt. Der gesamte Betrag steht unter **Restbetrag**. |
| **Zahlung nicht markiert** | Die Abholzeit ist vorbei und niemand hat die Zahlung markiert. |
| **Bezahlt** | Du hast die Zahlung als erhalten markiert. |

Das Feld **Zahlungsverwaltung** zeigt nur den nächsten Schritt: **Anfrage freigeben** und **Anfrage ablehnen**, dann **Zahlung als erhalten markieren**, dann **Zahlungsmarkierung zurücknehmen**.

- **Buchungen, die du von Hand einträgst**, folgen bei deinen eigenen Fahrzeugen denselben Regeln, solange diese Zahlungsart gewählt ist: Der gesamte Betrag ist bei Abholung fällig, Anzahlung und Zahlungslink werden nicht angeboten. Sie haben keine Frist; eine ausstehende Buchung hält das Fahrzeug, bis du sie änderst.
- **Bezahlte Anfrage, die nicht freigegeben werden konnte.** Markierst du die Bestellung in WooCommerce als bezahlt, während die Daten schon vergeben sind, bleibt die Buchung ausstehend und das Feld nennt den Grund. Ändere die Daten oder das Fahrzeug zum gleichen Preis und gib sie frei, oder lehne sie ab und gib das Geld von Hand zurück.
- **Eines von mehreren Fahrzeugen:** Lehnst du eine Buchung einer Anfrage ab oder stornierst sie, bleiben die anderen unberührt.

### Der Kunde bezahlt den Restbetrag

Bei einer Anzahlungsbuchung kann der Kunde unter **Mein Konto** in den Buchungsdetails auf **Restbetrag bezahlen** klicken. Für den offenen Betrag wird eine kleine WooCommerce-Bestellung erstellt, und der Kunde bezahlt sie mit einer beliebigen auf deiner Website aktiven Zahlungsmethode. Wurde die Anzahlung außerhalb der Website bezahlt, teilt die Seite stattdessen mit, dass du den Kunden kontaktierst, um den Restbetrag einzuziehen. Wird der Restbetrag bei der Abholung bezahlt und ist die Anzahlung noch nicht eingegangen (keine erfasste Zahlung und keine bezahlte WooCommerce-Bestellung), wird der Button nicht angezeigt und der Kunde liest „Deine Anzahlung ist noch nicht eingegangen. Wir melden uns wegen der Zahlung bei dir.“; einen Zahlungslink kannst du weiterhin über die Anzahlungsbox senden.

- Nur der aktuelle Zahlungslink der Buchung nimmt Zahlungen an. Ein älterer Link meldet, dass der Betrag nicht mehr aktuell ist und der Kunde einen neuen anfordern soll. Eine abgelehnte Karte kann über denselben Link erneut versucht werden.
- Schlägt die Bestellung für die Restzahlung fehl oder wird sie storniert, wird die Buchung nicht storniert. Wird eine bezahlte Restzahlungsbestellung später storniert, bleibt das Geld bei dieser Bestellung; ob du es erstattest oder wiederherstellst, liegt bei dir.
- Eine Zahlung über den aktuellen Link schließt den Restbetrag nur, wenn sie den gesamten fälligen Betrag abdeckt. Eine Bestellung, die früher bezahlt wurde und dann wieder auf Bezahlt wechselt (zum Beispiel von Wartend oder Storniert), löscht nie einen später hinzugekommenen offenen Betrag; eine Warnung weist darauf hin, dass ihre Zahlung vor der Statusänderung erfolgt ist. Ein Link, der mit 6.3 oder früher erstellt wurde, folgt derselben Regel; in einem Shop mit Steuern kann ein solcher alter Link diese Warnung auslösen.
- Geht eine Zahlung für einen Betrag ein, der nicht mehr aktuell ist, wird der Restbetrag nicht auf null gesetzt. In der Bearbeitungsansicht der Buchung bleibt eine Warnung mit Bestellnummer, eingenommenem Betrag und Restbetrag stehen, bis du auf **Ich habe es geprüft** klickst; korrigiere den Restbetrag manuell.

:::info Geändert in 6.4.0
Ein vor dem Update erstellter Link für die Restzahlung kann an der Kasse wegen Steuer- oder Währungsunterschieden abgelehnt werden. Der Kunde fordert dann einen neuen Link an.
:::

**Geld aus einem ersetzten Zahlungslink** (seit 6.6.1)

- Wird eine Buchung, deren Restbetrag bei der Abholung bezahlt wird, neu berechnet, entsteht ein neuer Zahlungslink; der alte wird nicht storniert. Eine Zahlung über den alten Link wird weiterhin abgelehnt. Hatte eine Zahlung aber schon begonnen und wird später abgeschlossen, zählt dieses Geld zum bezahlten und erstattungsfähigen Betrag der Buchung.
- Mitarbeiter sehen eine Warnung mit der Bestellung („Über Bestellung #N, die keinen Zahlungslink mehr hat, ist eine Zahlung eingegangen; bitte prüfen“). Eine so bezahlte Bestellung ersetzt eine von Hand erfasste Zahlung; prüfe sie, sobald du die Warnung siehst.
- Solange diese Bestellung bezahlt bleibt, wird Geld, das du von Hand in der Buchung erfasst hast, nicht mehr gezählt, und eine Erstattung auf der Bestellung ersetzt eine von Hand erfasste Erstattung. Die Warnung sagt das ebenfalls.
- Werden beide Bestellungen in WooCommerce erstattet, wird die Summe im Erstattungsdatensatz der Buchung erfasst.
- Ein unbezahlter, aufgegebener alter Link blockiert einen Fahrzeug- oder Anbieterwechsel nicht mehr. Eine alte Bestellung, die auf eine Überweisung wartet, blockiert ihn weiterhin: Storniere diese Bestellung, wenn die Überweisung nicht kommt.
- In **Mein Konto** listet die Buchungszeitleiste Restzahlungsbestellungen als **Restbetrag bezahlt**, auch wenn die erste Bestellung die bezahlte war.

---

## 🧾 Buchungsverlauf

Die Box **Zahlungsverwaltung** endet mit dem **Buchungsverlauf**.

- **Notiz hinzufügen:** Schreibe eine Notiz, wähle den **Typ** (**Notiz** oder **Kundenkontakt**) und klicke auf **Notiz hinzufügen**. Eine leere Notiz wird abgelehnt, ohne **Aktualisieren** zu blockieren, und das Ergebnis wird in der Box angezeigt. Die Status-, Zahlungs- und Systemzeilen schreibt MHM Rentiva selbst.
- **Verlauf:** neueste zuerst, jede Zeile mit ihrem Typ (Notiz, Statusänderung, Zahlungsaktualisierung, Kundenkontakt, System), Datum und dem Namen unter „Von“. Zeilen, die von automatischen Vorgängen geschrieben wurden, zeigen **System**. Nur die neuesten fünf sind aufgeklappt; der Rest verbirgt sich hinter „+ N weitere Einträge“.
- Jede Zahlungsänderung ist eine Zeile, zum Beispiel „Zahlung: Ausstehend → Teilweise bezahlt“. Freigabe der Anzahlung, Restzahlung, eine WooCommerce-Bestellung, eine Erstattung, eine automatische Stornierung, eine Neuberechnung beim **Aktualisieren** und eine Änderung der Zahlungsart schreiben jeweils eine solche Zeile.
- Weitere Zeilen: der Abschluss der manuellen Auszahlung einer Erstattung, der Grund, wenn keine Erstattung fällig ist, eine an den Kunden gesendete E-Mail sowie die Erstellung oder der E-Mail-Versand des Links für die Restzahlung.
- Die Notizen sind im Export der personenbezogenen Daten des Kunden enthalten. Die Zeitleiste unter „Mein Konto“ des Kunden zeigt keine Zahlungszeilen.

---

## ❌ Stornierung und Erstattung {#cancellation-and-refund}

**Buchung stornieren** in der Box **Buchungsstatus** storniert eine ausstehende oder bestätigte Buchung. Damit wird die Erstattung des gezahlten Betrags gestartet (nicht bei einer [gemeinsamen Bestellung](#shared-orders)) und eine Benachrichtigung an den Kunden und an den Administrator gesendet. Eine bereits begonnene Miete kann hier nicht storniert werden.

Wenn du in der Liste **Status** die Option **Storniert** wählst und **Aktualisieren** klickst, passiert genau dasselbe. Andere gleichzeitig im Formular vorgenommene Änderungen werden nicht gespeichert, und die Ansicht weist darauf hin („bearbeite zuerst die Buchung und storniere sie dann“). Ein Benutzer ohne Berechtigungen für Zahlungen sieht **Storniert** nicht in der Statusliste.

**Stornierungsfrist.** Die Frist wird ab der Abholung rückwärts gezählt (**Einstellungen › Buchung › Stornierungsfrist (Stunden)**). Danach kann ein Kunde nicht mehr stornieren. Die Stornierung durch den Administrator ignoriert die Frist und erstattet den gesamten erstattungsfähigen Betrag, außer bei einer [gemeinsamen Bestellung](#shared-orders). In der Box Zahlungsverwaltung erscheinen die Sätze „Diese Buchung kann storniert werden.“ und „Stornierungsfrist abgelaufen.“ nur bei offenen Buchungen; stornierte, abgeschlossene und erstattete Buchungen behalten nur die Zeilen zur Frist.

**Box Erstattung.** Ihre erste Zeile ist **Erstattungsstatus:** (zum Beispiel Erstattung läuft, Wartet auf manuelle Auszahlung, Manuelle Auszahlung bestätigt, Über das Zahlungs-Gateway erstattet, Keine Erstattung fällig).
- **Rückerstattung durchführen** erscheint bei einer stornierten Buchung mit erstattungsfähigem Betrag; damit wird die Erstattung abgeschlossen oder erneut versucht. Wurde bereits ein Teil des Geldes zurückgezahlt, wird der Rest angeboten.
- Eine bezahlte WooCommerce-Buchung, die nicht storniert ist, zeigt „Sie kann in der WooCommerce-Bestellansicht erstattet werden.“
- Bei Offline-Zahlungen listet die Box **Kanal**, **Bezahlt**, **Bereits erstattet** und **Noch erstattungsfähig** auf.

**Manuelle Auszahlung (bar, Banküberweisung).** Wird die Erstattung manuell zurückgezahlt, lautet der Status **Wartet auf manuelle Auszahlung**. Sobald du das Geld ausgezahlt hast, gib optional eine **Zahlungsreferenz (optional)** ein und klicke auf **Manuelle Auszahlung bestätigen**. Der Buchungsverlauf hält dies fest, und wenn eine Referenz eingegeben wurde, erhält der Kunde eine E-Mail, dass die Erstattung mit dieser Referenz ausgezahlt wurde. Bei einer manuell ausgezahlten Erstattung erhält der Kunde die E-Mail von MHM Rentiva „die Erstattung wird dir manuell ausgezahlt“ und nicht die WooCommerce-E-Mail „Bestellung erstattet“; ist die E-Mail von MHM Rentiva deaktiviert oder gibt es keine Adresse, bleibt die von WooCommerce. Bei einer über das Zahlungs-Gateway zurückgezahlten Erstattung bleibt die E-Mail von WooCommerce.

**Prüfung erforderlich.** Findet eine automatische Stornierung eine bezahlte Bestellung, ohne dass Geld bewegt wurde, lautet der Status **Prüfung erforderlich**. **Stornieren und Erstattung starten** storniert und startet die Erstattung. **Keine Erstattung fällig** schließt die Prüfung ab; du musst den Grund unter **Warum ist keine Erstattung fällig?** angeben, und er wird im Verlauf festgehalten. Ist die Buchung bereits storniert, erstatte zuerst die bezahlte Bestellung in der WooCommerce-Bestellansicht. Bei einer [gemeinsamen Bestellung](#shared-orders) erstatte nur die Position dieser Buchung.

Seit 6.6.0 landet eine Buchung auch dann in **Prüfung erforderlich**, wenn du ihre bezahlte Bestellung in WooCommerce stornierst (siehe [Stornierte bezahlte Bestellungen und Erstattungsprüfung](../02-core-configuration/payments.md#-cancelled-paid-orders-and-refund-review)). Solange Buchungen warten, zeigt die Buchungsliste einen dauerhaften Hinweis mit der Anzahl der wartenden, zum Beispiel „1 Buchung wartet auf eine Erstattungsprüfung: Sie hält bezahltes Geld, über das du entscheiden musst“, und einen Link zur darauf gefilterten Liste.

### Eine Bestellung mit mehreren Buchungen oder Produkten {#shared-orders}

Ein Kunde kann zwei Mieten oder eine Miete und ein Shop-Produkt in einer Bestellung bezahlen. Seit 6.10.0 gilt: **Stornierst du eine dieser Buchungen, wird nur ihr eigener Anteil erstattet**, über die Zahlungsmethode der Bestellung, und die anderen Buchungen bleiben unberührt. Die Box **Erstattung** zeigt den Betrag, bevor du stornierst. Bei einer Zahlungsmethode, die Geld nicht selbst zurücksenden kann, etwa einer Banküberweisung, bleibt der Anteil auf **Wartet auf manuelle Auszahlung**.

**Wenn ein Mensch entscheidet.** Lässt sich der Anteil nicht sicher berechnen, wird nichts von selbst erstattet. Mit Pro ist das auch der Fall, wenn die Bestellung die Buchung eines anderen Anbieters enthält. Die stornierte Buchung wartet dann in **Prüfung erforderlich** auf dich:

1. Öffne die Buchung. Die Box **Erstattung** nennt jede Bestellung und den Betrag dieser Buchung, zum Beispiel „Bestellung #123, nur die Position dieser Buchung: …“.
2. Folge dem Link zur WooCommerce-Bestellansicht und erstatte **die Position dieser Buchung** mit diesem Betrag. Erstatte nicht die ganze Bestellung.
3. Gehe zurück zur Buchung. Was in der Box steht, hängt davon ab, wer das Geld gesendet hat:
   - Die Zahlungsmethode hat es zurückgesendet: **Prüfung erforderlich – die Zahlung dieser Buchung wurde erstattet**. Es ist nichts mehr zu zahlen.
   - WooCommerce hat die Erstattung nur erfasst (Schaltfläche für manuelle Erstattung, Banküberweisung): **Prüfung erforderlich – die Erstattung ist erfasst; prüfe, ob das Geld gesendet wurde**. Prüfe, ob der Betrag beim Kunden angekommen ist; falls nicht, überweise ihn von Hand. Erfasse die Erstattung nicht noch einmal.
4. Schreibe eine kurze Notiz und klicke auf **Prüfung abschließen**. Der Buchungsverlauf hält das fest.

**Erstatte immer eine Position.** Ein Betrag, den du ohne Auswahl einer Position eingibst, wird bei keiner Buchung erfasst, und die Buchungen dieser Bestellung kommen zur Erstattungsprüfung. Die Bestellung bekommt eine Notiz. War das Geld für eine bestimmte Buchung, lösche diese Erstattung und gib sie mit dem Button für die manuelle Erstattung auf der Position dieser Buchung neu ein: Er sendet kein zweites Mal Geld.

Mein Konto, die E-Mails und die Buchungsansichten zeigen, was für diese Buchung bezahlt und erstattet wurde, nicht für die ganze Bestellung.

**Die Erstattung wurde gesendet, aber die Bestellung enthält keinen Eintrag dazu.** Das siehst du, wenn die Zahlungsmethode das Geld gesendet hat und WooCommerce die Erstattung nicht speichern konnte. Erstatte sie nicht noch einmal: Prüfe sie bei der Zahlungsmethode und trage sie dann von Hand in der Bestellung ein. Bis dahin startet MHM Rentiva für diese Bestellung keine weitere Erstattung.

**Erstattung in der WooCommerce-Bestellansicht.** Wird eine Bestellung dort vollständig erstattet:
- Eine noch nicht begonnene Buchung (Ausstehend, Zahlung ausstehend, Bestätigt) wird storniert und ihre Daten werden freigegeben; der Zahlungsstatus wird zu Erstattet.
- Eine abgeschlossene Miete bleibt **Erstattet**.
- Eine laufende Miete behält ihre Daten, da sich das Fahrzeug beim Kunden befindet; du schließt sie selbst ab.
- Der Kunde erhält eine einzige Erstattungs-E-Mail und keine separate E-Mail „Buchung storniert“.

**Eine Erstattung, die nur teilweise gelingt** (seit 6.6.1). Gelingt eine Erstattung über mehrere Bestellungen nur teilweise, zeigt der Bildschirm statt eines roten Fehlers eine gelbe Warnung mit dem erstatteten Betrag, und die Seite lädt sich nicht von selbst neu. Im Erstattungsfeld siehst du, was noch aussteht.

**Eine noch nicht bezahlte Bestellung.** Seit 6.9.0 gilt: Stornierst du eine Buchung einer solchen Bestellung, wird nur ihre Position entfernt; der Kunde bezahlt den Rest. Die Bestellung bekommt eine Notiz. Hatte der Kunde in diesem Moment schon eine Zahlung begonnen, kann sie noch über den alten Betrag eingehen: Vergleiche die Bestellsumme mit deinem Zahlungsanbieter. WooCommerce erstattet höchstens die Bestellsumme; zahle die Differenz im Konto deines Zahlungsanbieters zurück.

---

## ✉️ E-Mail an Kunden senden {#send-email-to-customer}

Die Box **E-Mail an Kunden senden** zeigt Name und E-Mail-Adresse des Kunden, dann:
1.  **E-Mail-Typ:** **Buchungsbestätigung**, **Buchungserinnerung**, **Buchungsstornierung** oder **Individuelle Nachricht**.
2.  **Betreff** und **Nachricht:** Bei Auswahl eines Typs werden beide aus der passenden Vorlage unter **Einstellungen → E-Mail-Templates** befüllt; du kannst sie vor dem Senden bearbeiten (ein erneuter Wechsel des Typs fragt nach, bevor deine Änderungen ersetzt werden). **Individuelle Nachricht** beginnt leer und benötigt sowohl einen Betreff als auch eine Nachricht.
3.  **E-Mail senden.**

Der Typ **Buchungsstornierung** befüllt Betreff und Nachricht und sendet. Hat der Kunde automatische Benachrichtigungen deaktiviert, weist die Box darauf hin; eine hier gesendete E-Mail wird trotzdem verschickt. Eine gesendete E-Mail wird im Buchungsverlauf festgehalten.

---

## 🆔 Angezeigte ID

Buchungslisten und Widgets zeigen die WooCommerce-Bestellnummer, wenn die WooCommerce-Integration aktiv ist; andernfalls zeigen sie die eigene Nummer der Buchung. So bleibt die Nummer, die der Kunde sieht, identisch mit der im Admin-Bereich.

---

### Zusammenfassung des Abschnitts
- Filtere die **Liste** nach Status, Zahlung, Zahlungsmethode, Buchungs-ID oder Kennzeichen oder wechsle zum **Kalender**.
- **Neue Buchung** erfasst telefonische Anfragen und Laufkundschaft; von dir eingegebene Offline-Buchungen werden nie automatisch storniert.
- **Aktualisieren** berechnet den Preis nur neu, wenn sich eine Preisangabe ändert, und senkt nie den eingenommenen Betrag.
- Verfolge Anzahlungen und Restbeträge in der **Zahlungsverwaltung**; verwende **Restbetrag verarbeiten** oder **Zahlungslink senden**.
- **Buchung stornieren** und **Storniert + Aktualisieren** bewirken dasselbe und starten die Erstattung, außer bei einer Bestellung mit weiteren Buchungen oder Produkten.
- Der **Buchungsverlauf** hält jede Zahlungs-, Status- und E-Mail-Änderung fest.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Eine stornierte Buchung erstattet ihren eigenen Anteil an einer gemeinsamen Bestellung; eine gesendete Erstattung, die in der Bestellung fehlt, wird benannt und nicht noch einmal gesendet. |
| 29.12.2026 | 6.9.0 | Mietanfragen: freigeben oder ablehnen, Zahlung markieren und Markierung zurücknehmen. |
| 27.12.2026 | 6.8.0 | Die Stornierung einer Buchung aus einer gemeinsamen Bestellung erstattet die Bestellung nicht mehr: Position erstatten, dann Prüfung abschließen. |
| 23.12.2026 | 6.7.0 | Grenzen für Miettage bei Buchungen, die Mitarbeitende eintragen oder ändern, **Außerhalb der Mietregeln speichern** und die Zeile Tagesdifferenz. |
| 15.12.2026 | 6.6.2 | Die Warnung zu einer Zahlung über einen ersetzten Restzahlungslink sagt auch, dass die bezahlte Bestellung von Hand erfasstes Geld und Erstattungen ersetzt. |
| 15.12.2026 | 6.6.1 | Zahlungsschaltflächen bei stornierten, erstatteten, als Nichterscheinen markierten und im Papierkorb liegenden Buchungen ausgeblendet; das Erfassen des Restbetrags lässt den Status einer übergebenen oder abgeschlossenen Buchung unverändert; **Zahlung als erhalten markieren** auch bei Buchungen, die auf Zahlung warten; Teilerstattung als Warnung; Geld aus einem ersetzten Restzahlungslink wird gezählt und erstattet; **Restbetrag bezahlt** in der Zeitleiste von Mein Konto. |
| 14.12.2026 | 6.6.0 | Hinweis und gefilterte Liste zur Erstattungsprüfung, tatsächliche Zahlungsmethode in der Liste, die Felder Dokumente und Übergabe und Rückgabe, aufbewahrte Buchungen werden bei Sammelaktionen zum Papierkorb und Löschen übersprungen. |
| 03.12.2026 | 6.5.2 / Pro 6.7.2 | Ohne Erstattung stornieren verlangt auch auf dem Server einen Grund; kein Restbetrag bezahlen vor der Anzahlung; eine bezahlte Buchung bleibt bei ihrem Anbieter (Pro). |
| 02.12.2026 | 6.5.1 | Der Kalender sortiert nach der nächsten Abholung; die Spalten ID, Typ und Anzahlung sind standardmäßig ausgeblendet; durchgestrichener Restbetrag. |
| 01.12.2026 | 6.5.0 | Online-Restzahlung in der Bearbeitungsansicht (Ohne Erstattung stornieren, ausgeblendete Buttons), Fahrzeugwechsel während einer laufenden Zahlung, Neuberechnung bei Preisen ohne Steuer, Regel für Restzahlungsbestellungen und der Button Export (Pro). |
| 18.11.2026 | 6.4.0 | Karten, Filter und Flottenkalender der Buchungsliste; Aufbau der Ansichten Neue Buchung und Bearbeiten; Box Zahlungsverwaltung mit Verlauf; Regeln für die Neuberechnung; Stornierung und Erstattung aus der Bearbeitungsansicht; Bestätigung der manuellen Auszahlung; manuelle Offline-Buchungen werden nicht mehr automatisch storniert. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 27.03.2026 | 4.23.0 | Zeitangaben im Kalender-Popup, angezeigte ID und Status-Hooks dokumentiert. |
| 19.03.2026 | 4.21.2 | Buchungsliste, Kalender, manuelle Eingabe und Zahlungsverwaltung anhand der tatsächlichen Oberfläche neu geschrieben. |
| 18.03.2026 | 4.21.0 | Erste Version erstellt. |

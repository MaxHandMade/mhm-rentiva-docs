---
slug: rentiva-pro-v6.7.0-release
title: "MHM Rentiva Pro 6.7.0 — Ein neu aufgebautes Anbieter-Panel mit Nachrichten, neue Seiten für Berichte, Export und Standorte sowie Tabellendateien, die keine Formeln ausführen können"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, messages, reports, export, transfer, security]
date: 2026-12-01T12:30
---

6.7.0 baut die Arbeitsbereiche von Anbietern und Administratoren neu auf. Das Anbieter-Panel hat einen neuen Rahmen mit Übersicht, Inseraten, Buchungen, Einnahmen, Vertrauenswert, Profil und Nachrichten; Kunden und Anbieter schreiben einander über „Mein Konto“ und das Anbieter-Panel, und Administratoren können einen Anbieter verwarnen, sperren oder ausschließen. Berichte, Export, Standorte und Auszahlungsanfragen sind neue Admin-Seiten, und die Lizenzseite wurde neu gestaltet. Jede CSV- und XLS-Datei, die Pro schreibt, maskiert jetzt Tabellenformeln, und die Export-Seite erfordert die Berechtigung „manage options“. Bei einem Fahrzeug eines Anbieters wird der Restbetrag online bezahlt, bevor die kostenlose Stornierung endet, und die Anbieter-Provision wird für jede bezahlte Bestellung verbucht. **Aktualisiere zuerst MHM Rentiva (Lite) auf 6.5.0, dann Pro:** Neben einer älteren Lite-Version schaltet sich Pro 6.7.0 mit einem Hinweis selbst ab. Pro führt bei diesem Update keinen Datenbankschritt aus. Lizenzierte Websites sehen auf der Plugins-Seite unter MHM Rentiva Pro die Zeile „6.7.0 ist verfügbar“; lade die ZIP-Datei aus deinem wpalemi.com-Konto herunter und lade sie hoch.

<!--truncate-->

:::caution Kundenfragen zum Fahrzeug eines Anbieters gehen jetzt an diesen Anbieter
Nach dem Update erreicht die Frage eines Kunden zum Fahrzeug eines Anbieters den Anbieter. Wenn du sie weiterhin selbst erhalten möchtest, stelle Einstellungen > Nachrichten > Kundenfragen auf die Website. Ohne den Anbieter-Marktplatz geht weiterhin alles an die Website.
:::

:::caution Berichtszahlen für denselben Zeitraum können von 6.6.0 abweichen
Mehrere Berichtsberechnungen waren falsch und wurden korrigiert (siehe Berichte unten), daher kann derselbe Zeitraum andere Zahlen als zuvor zeigen.
:::

:::caution Die Export-Seite erfordert die Berechtigung „manage options“
Eine Rolle, die nur die Berechtigung „export“ hat, wird jetzt auf der Export-Seite, bei deren Downloads und deren REST-Routen abgewiesen (403).
:::

## Sicherheit

- **Jede CSV- und XLS-Datei, die Pro schreibt** (Exporte, Berichtsdateien, die Auszahlungs-CSV), maskiert Tabellenformeln, auch nach einem Trennzeichen oder einem Zeilenumbruch in Gebietsschemas mit Semikolon als Trennzeichen wie Türkisch und Deutsch.
- **Die Export-Seite, ihre Downloads und ihre REST-Routen erfordern die Berechtigung „manage options“** (siehe Kasten oben).
- **Der Dateityp des Profilfotos eines Anbieters wird aus der Datei gelesen,** nicht aus der Angabe des Browsers, und Stadt, Standort und Route eines Inserats werden auch auf dem Server auf die Stadt des Anbieters beschränkt.

## Nachrichten zwischen Kunden und Anbietern

- **Kunden („Mein Konto“) und Anbieter (Anbieter-Panel) haben Nachrichten:** Liste und Unterhaltung nebeneinander, eine neue Nachricht, eine Frage an einen Anbieter, Meldung an die Website und eine E-Mail bei einer neuen Nachricht. Unter dem Buchungsfeld auf einer Fahrzeugseite steht eine Zeile, wer antwortet, und „Frage zu diesem Fahrzeug stellen“ öffnet das Frageformular.
- **Limits:** Ein Kunde kann pro Stunde 5 neue Unterhaltungen beginnen und 30 Nachrichten senden, jeweils bis zu 2.000 Zeichen. Eine zweite Frage zum selben Fahrzeug oder zur selben Buchung wird der offenen Unterhaltung hinzugefügt. Vor einer Buchung werden Telefonnummern, E-Mail-Adressen und Links in Nachrichten ausgeblendet.
- **Die Admin-Seite „Nachrichten“ hat sechs Felder:** Alle, Eigene Fahrzeuge, Allgemeine Fragen, Anbieter-Unterhaltungen, Gemeldet und 24 Stunden unbeantwortet. Für Unterhaltungen, die 24 Stunden unbeantwortet sind, wird eine Erinnerungs-E-Mail versendet.
- **Unterhaltungen sind nicht mehr in der WordPress-Exportdatei enthalten** (Werkzeuge > Daten exportieren). Die Unterhaltungen eines gelöschten Kunden lassen sich über eine Datenschutzanfrage anhand seiner letzten E-Mail-Adresse finden.

## Ein neu aufgebautes Anbieter-Panel

- **Ein neuer Rahmen:** Der Seitentitel ist der Name des Bereichs, Name und Bewertung des Anbieters stehen darüber, das Menü ist eine Reihe von Tabs über dem Inhalt (wie in „Mein Konto“), „+ Neues Inserat“ öffnet das Formular innerhalb des Panels, und „Abmelden“ steht daneben.
- **Übersicht, Inserate und Buchungen sind neu gestaltet:** Saldo-Karten, eine Aufgabenliste, Abholungs- und Rückgabezeiten, eine Buchungsdetailseite und „Problem melden“. Neue Seiten zeigen den Vertrauenswert, „Mein Profil“ (Foto, öffentliche Adresse, Telefon, Stadt, Über mich) und ein Buchungsarchiv (Alle, Bevorstehend, Vergangen, Storniert).
- **Eine neue Auszahlungs-IBAN, sicher:** Ein Anbieter beantragt unter „Mein Profil“ eine andere IBAN; ein 6-stelliger Code wird per E-Mail gesendet, der Websitebetreiber genehmigt, und Auszahlungen gehen bis dahin weiter an die hinterlegte IBAN.
- **Anbieterverzeichnis, Profil- und Bewerbungsseiten sind neu gestaltet** und stehen bei Block-Themes zwischen Header und Footer des Themes. Ein Anbieterprofil listet jedes aktive Fahrzeug auf (Fahrzeuge, die niemand bewertet hatte, fehlten bisher), und der Tab „Anbieter werden“ in „Mein Konto“ ist so breit wie die anderen Tabs.
- **Im Panel behoben:** Das Fenster für Meldungen und Einsprüche öffnete sich nie; nach einer abgelehnten Auszahlung konnte ein Einspruch offen bleiben und trotzdem eine Strafe verbuchen; dieselbe Strafe konnte zweimal erstattet werden; eine angenommene Meldung machte das Inserat dauerhaft entschuldigt; ein Anbieter konnte das Inserat, die Buchung oder die Strafe eines anderen Anbieters melden oder die alte Profiladresse eines anderen Anbieters übernehmen. Die Buchungstabelle schneidet ihre Buttons nicht mehr ab, die Buchungsdetailseite hat ihre Styles und das Betragsformat des Shops, Kontobuchungen zeigen lesbare Namen, für eine Anfrage, die abgelehnt würde, wird kein Auszahlungsformular angezeigt, die Meldungen des Formulars für neue Inserate sind übersetzbar, ein zweites Foto verdrängt das erste nicht mehr, und ein leerer Hubraum wird nicht mehr als „0“ angezeigt.

## Auszahlungen und Anbieterkonten

- **Die Seite „Auszahlungsanfragen“.** Anfragen werden einzeln mit der Überweisungsnummer der Bank genehmigt, die auf dem Beleg gedruckt wird, oder mit einer Begründung abgelehnt; die Anbieterverwaltung hat „IBAN zurücksetzen“. Der Anbieter sieht den Link zum Beleg und die Ablehnungsbegründung, und ein Anbieter kann jeweils nur eine offene Auszahlungsanfrage haben.
- **Einen Anbieter verwarnen** aus einer Unterhaltung oder von der Seite des Anbieters: Der Anbieter erhält eine E-Mail und sieht die Verwarnung im Panel, und Verwarnungen zählen zwölf Monate lang für einen Sperrvorschlag. Sperren funktioniert nur bei einem aktiven Anbieter und das Aufheben nur bei einem gesperrten; andernfalls wird die Anfrage abgewiesen (409).
- **Ein Anbieterkonto kündigen und ausschließen:** Inserate werden entfernt, offene Unterhaltungen geschlossen, der Restsaldo geht in eine Auszahlungsanfrage und der Anbieter erhält eine E-Mail. Ein Tab „Ausgeschlossen“ listet diese Konten auf, ein ausgeschlossener Anbieter kann sich nicht erneut bewerben, und Werkzeuge > Personenbezogene Daten exportieren enthält die Verwarnungen und den Ausschlussdatensatz.
- **Behoben:** Die Einstellung „alle Anbieter-Auszahlungen einfrieren“ stoppt jetzt Auszahlungen, eine Auszahlungsanfrage kann abgelehnt werden, eine ausstehende Anfrage zeigt das richtige Datum, und eine E-Mail-Vorlage, die nie versendet wurde, wird versendet.

## Geld bei Anbieter-Buchungen

- **Bei einem Fahrzeug eines Anbieters wird der Restbetrag immer online bezahlt, bevor die kostenlose Stornierung endet;** die Lite-Einstellung für die Restzahlung gilt für die eigenen Fahrzeuge der Website. Ein Anbieter-Transfer, der zu spät für eine Anzahlung gebucht wird, wird vollständig bezahlt. Die Buchungsseite im Anbieter-Panel zeigt den Stand des Restbetrags (fällig bis zu einem Datum, Banküberweisung ausstehend, angehalten, unbezahlt, bezahlt) statt „Fällig bei Abholung“.
- **Die Anbieter-Provision wird für jede bezahlte Bestellung** einer Buchung (Anzahlung, Restbetrag, Preisänderung) verbucht, sobald die Bestellung „In Bearbeitung“ ist, statt erst bei „Abgeschlossen“; Nachnahme wird weiterhin bei „Abgeschlossen“ verbucht.
- **Bei einer bezahlten Bestellung, die ihren Bezahlt-Status ohne vollständige Erstattung verlässt,** wird die Provision aus dem Saldo des Anbieters, den ausstehenden Beträgen und den Auszahlungen herausgehalten, und ein Admin-Hinweis bietet an, sie freizugeben oder die Bestellung in WooCommerce zu erstatten.
- **Eine Buchung mit einer geleisteten oder laufenden Zahlung kann nicht** zwischen den Fahrzeugen der Website und Anbieter-Fahrzeugen getauscht werden; auf derselben Seite behält sie ihre Konditionen.
- **Anbieter erhalten eine E-Mail,** wenn eine Buchung für ihr Fahrzeug erstellt wird oder sich ihr Status ändert, auch wenn die Änderung beim Seitenaufruf des Anbieters selbst erfolgt, auf Websites mit `ALTERNATE_WP_CRON`. Die E-Mail enthält nur den Namen des Kunden, die sichtbare Buchungsnummer und die Shop-Währung, zeigt nicht mehr „Zahlungsstatus: Unbekannt“, und ein im Vorlagen-Editor gespeicherter Text friert den Betrag, den Zahlungsstatus oder „Autovermietung“ nicht mehr als festen Text ein.

## Berichte

- **Die Seite „Berichte“ ist neu aufgebaut:** eine Zeitraumauswahl für alle Tabs, ein Vergleich mit dem vorherigen Zeitraum und Diagramme mit einer Zusammenfassung für Screenreader und einer Tabellenansicht.
- **Korrigierte Berechnungen:** Der durchschnittliche Tagesumsatz wurde nur durch die Tage mit Einnahmen geteilt; die durchschnittliche Auslastung ignorierte nie vermietete Fahrzeuge; der letzte Tag des Zeitraums wurde nicht als vermietet gezählt; die Summe der Fahrzeugeinnahmen endete bei 20 Fahrzeugen; „Neukunde“ zählte wiederkehrende Kunden; eine nicht erfasste Zahlungsmethode zeigte ein unübersetztes „Unknown“.

## Export

- **Die Export-Seite ist neu aufgebaut** mit den Tabs Buchungen, Fahrzeuge und App-Logs, Filtern, einer Vorschau, einem Dateifeld und einem Verlauf. CSV-Datumsangaben stehen in der Zeit der Website statt in GMT; Buchungsdateien enthalten zusätzlich das Fahrzeug, die Abholungs- und Rückgabezeiten und die Transfer-Orte; CSV-Kopfzeilen folgen der Website-Sprache. Der Verlauf behält die letzten 50 Exporte statt einer Woche. Ein lizenzierter Administrator erhält in der Buchungsliste eine Export-Verknüpfung.
- **Behoben:** Fahrzeug-JSON-Dateien enthalten keine App-Log-Felder mehr, JSON-Exporte werden nicht mehr bei 50 Zeilen abgeschnitten, die Anzahl in der Vorschau entspricht der Datei, und ein Export ohne Datensätze lädt nichts herunter und weist darauf hin.
- **Veraltet:** In JSON-Exporten bleiben die alten Datums- und Kontaktschlüssel neben den neuen Schlüsseln `created` und `customer_*` erhalten und werden in 7.0 entfernt. Die leere Berichtskennzahl „regionale Verteilung“ wird ebenfalls in 7.0 entfernt.

## Standorte, Routen und VIP-Transfers

- **Standorte und Transfer-Routen sind eine Seite mit zwei Tabs;** der alte Menüeintrag „Transfer-Routen“ ist entfallen, und seine Adresse öffnet den Tab „Routen“. Eine Route kann ihre Rückfahrt hinzufügen, zeigt eine Vorschau des Preises pro km und listet ihre Fahrzeuge auf.
- **Behoben:** Ein Standort oder eine Route, die noch von Inseraten, Fahrzeugen, Anbietern oder vergangenen Buchungen verwendet wurde, konnte gelöscht werden, und diese verloren ihren Ortsnamen; jetzt ist „Löschen“ deaktiviert und der Server lehnt es ab. Eine zweite Route zwischen denselben beiden Orten und eine Route, die dort beginnt, wo sie endet, werden abgelehnt. Eine mit leerem Preis gespeicherte Route wird nicht mehr als kostenlos angezeigt.
- **Suchleiste, Ergebnisse, Dialog für Zusatzleistungen und beliebte Routen des VIP-Transfers sind neu gestaltet,** mit einer Kindersitz-Einstellung und einer Anbieter-Zeile. Eine Transfer-Zusatzleistung kann mehrfach gewählt werden, bis zu ihrem eigenen Maximum.
- **Flughafentransfers enthalten eine Flugnummer und ein kostenloses Wartezeitfenster.** Eine gemeldete Flugverspätung verschiebt die Abholung innerhalb der Buchung, informiert den Admin und den Anbieter, warnt vor Überschneidungen und erscheint in einem Dashboard-Feld. Wenn eine Verspätung in die nächste Buchung desselben Fahrzeugs hineinreicht, kann ein Administrator oder der Anbieter dieser Buchung ein anderes Fahrzeug derselben oder einer höheren Klasse zuweisen, und der Kunde stimmt über einen per E-Mail gesendeten Link zu oder lehnt ab.

## Lizenzseite, Übersetzungen und das Admin-Design

- **Die Lizenzseite ist neu gestaltet,** mit maskiert angezeigtem Schlüssel, zehn eindeutigen Zuständen (keine, aktiv, läuft bald ab, Kulanzzeit, abgelaufen und weitere) und einem Layout, das auf ein Smartphone passt. Ein abgelaufener Schlüssel wird nicht mehr als „Lite-Edition aktiv“ angezeigt, und nach der Kulanzzeit meldet sie, dass die Website zu lange offline war, statt „noch 0 Tage“.
- **Übersetzungen ins Deutsche, Spanische, Französische, Italienische und brasilianische Portugiesisch werden mit Pro ausgeliefert,** neben Türkisch.
- **Die Pro-Admin-Seiten teilen das Admin-Design von MHM Rentiva:** 4-px-Karten, runde Status-Badges, einheitliche Blockabstände und Hinweise unter dem Seitentitel. Auf einem Smartphone scrollen breite Tabellen innerhalb ihres Felds, und Beträge in den Berichten laufen nicht mehr über. Bei Themes mit schmaler Inhaltsspalte zeigt die Seite „Nachrichten“ im Anbieter-Panel die Liste oder die Unterhaltung, statt die Unterhaltung auf ein Wort pro Zeile zusammenzudrücken.
- **Außerdem:** Der Hinweis, IBANs und Ausweisdokumenten einen eigenen Verschlüsselungsschlüssel zu geben, lässt sich ausblenden („Verstanden, nicht mehr anzeigen“) und bleibt unter Werkzeuge > Website-Zustand verfügbar. Von Personen geschriebener Text (Marke des Inserats, Notizen, Nachrichten, Meldungen, Ablehnungsbegründungen, Belege, der Über-mich-Text) behält „%10“ und Backslashes; früher gespeicherter Text wird nicht wiederhergestellt. Nach einem WordPress-Import zeigt der Admin-Bereich keinen Hinweis mehr auf eine „Transfer-Import“-Seite, die nie existiert hat, und die deutsche Lizenzseite sagt nicht mehr zweimal „noch“.

## Für Entwickler und Websitebetreiber

- **Entfernt:** die REST-Routen `/customer/messages*` und `/customer/bookings`. Die Admin-Standorte und -Routen verwenden neue `admin/places`-REST-Routen; die alten Formular-Handler bleiben für dieses Release erhalten.
- **Der neue Filter** `mhmrentiva_pro_unpaid_processing_methods` listet die Zahlungsmethoden auf, deren Provision auf „Abgeschlossen“ wartet (standardmäßig Nachnahme). Kontobuchungszeilen können den neuen Status `held` tragen, den kein Saldo und keine Auszahlung berücksichtigt.
- **Beim Update:** Der Exportverlauf wird beim ersten Lesen aus seinem einwöchigen Cache in eine gespeicherte Option verschoben, Berichts-Caches werden beim ersten Aufruf neu aufgebaut, und ein stündlicher Erinnerungsjob für unbeantwortete Unterhaltungen wird beim nächsten Seitenaufruf geplant.

---
id: setup-wizard
title: "Einrichtungsassistent"
sidebar_label: "Einrichtungsassistent"
sidebar_position: 15
slug: /features-usage/setup-wizard
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Der Einrichtungsassistent führt dich durch die Vorbereitung von MHM Rentiva auf einer neuen WordPress-Installation und die Konfiguration der Einstellungen. Du kannst den Assistenten jederzeit über **MHM Rentiva > Einrichtungsassistent** erneut öffnen. Er umfasst fünf nummerierte Schritte, die jeweils als Karte angezeigt werden: Systemprüfung, Erforderliche Seiten, E-Mail-Einstellungen, Frontend & Darstellung sowie Zusammenfassung & Tests.

Auf einem schmalen Bildschirm (Telefon oder kleines Fenster) ersetzt eine einzelne Zeile die Schrittleiste, zum Beispiel **Schritt 2 von 5: Erforderliche Seiten**.

---

## Schritt 1: Systemanforderungen (Systemprüfung)

Prüft deine WordPress-Umgebung, um sicherzustellen, dass MHM Rentiva zuverlässig läuft. Jede Zeile zeigt den aktuellen Wert, den empfohlenen Wert und einen Status. Behebe alle als erforderlich markierten Punkte, bevor du fortfährst:

- **WooCommerce:** Der Status „Installiert“ und „Aktiv“ wird geprüft (erforderlich).
- **PHP-Version:** Wird mit der vom Plugin geforderten Mindestversion verglichen (PHP 8.2+).
- **WordPress-Version:** Wird mit der vom Plugin geforderten Mindestversion verglichen (WordPress 7.0+).
- **Datenbankversion:** MySQL 5.7+ oder MariaDB 10.3+ wird empfohlen.
- **PHP-Speicherlimit:** 256 MB werden empfohlen. Liegt der Wert darunter, zeigt der Schritt einen Hinweis mit der Zeile, die du in `wp-config.php` einfügen musst.
- **PHP `max_execution_time`:** *Warnung* unter 60 Sekunden; erhöhe den Wert für große Importe.
- **HTTPS / SSL:** *Warnung*, wenn kein gültiges SSL-Zertifikat erkannt wird.
- **WP-Cron:** *Warnung*, wenn WP-Cron deaktiviert ist; geplante E-Mails und Erinnerungen benötigen WP-Cron oder einen echten Server-Cronjob.
- **E-Mail-Zustellung:** *Warnung*, wenn kein SMTP-Anbieter erkannt wird.

Die Mindestversionen für PHP und WordPress werden direkt aus dem Plugin ausgelesen, sodass dieser Schritt immer den tatsächlichen Anforderungen des Plugins entspricht.

**Solange eine als Erforderlich markierte Prüfung fehlschlägt, kommst du nicht weiter.** Der Button ist ausgegraut, und daneben steht „Beheben Sie die mit "Erforderlich" markierten Punkte, um fortzufahren.“ Behebe diese Zeilen und lade die Seite neu. **Assistent überspringen** funktioniert weiterhin.

---

## Schritt 2: Erforderliche Seiten

MHM Rentiva verwendet eigene WordPress-Seiten für Suche, Fahrzeugdetails, Buchung und Kontakt (Shortcode-Seiten). Du kannst diese Seiten mit der Schaltfläche **Fehlende Seiten erstellen** anlegen oder über **Shortcode-Seiten öffnen** bestehende Seiten verknüpfen. Folgende Seiten werden vom Assistenten eingerichtet (mit ihren empfohlenen URLs):

1. **Buchungsformular** (`[rentiva_booking_form]`) -> `/buchungsformular/`
2. **Einheitliche Suche** (`[rentiva_unified_search]`) -> `/einheitliche-suche/`
3. **Suchergebnisse** (`[rentiva_search_results]`) -> `/suchergebnisse/`
4. **Fahrzeugdetails** (`[rentiva_vehicle_details]`) -> `/fahrzeugdetails/`
5. **Fahrzeugliste** (`[rentiva_vehicles_list]`) -> `/fahrzeugliste/`
6. **Kontaktformular** (`[rentiva_contact]`) -> `/kontaktformular/`

Die Seitentabelle zeigt die tatsächliche Adresse einer vorhandenen Seite; bei einer fehlenden Seite zeigt sie die Adresse, die **Fehlende Seiten erstellen** anlegen wird, nämlich den Seitennamen in der Sprache der Website (ist die Adresse vergeben, wird eine Zahl angehängt). Auf einer Website mit einfachen Permalinks zeigt die Tabelle stattdessen `?page_id=`-Links. Die Seiten, die er anlegt, verwenden das breite Seitenlayout.

:::info Optionale Seiten
Die Seiten **Fahrzeugraster** (`[rentiva_vehicles_grid]`) und **Fahrzeugvergleich** (`[rentiva_vehicle_comparison]`) sind optional und werden vom Assistenten nicht vorausgesetzt. Du kannst sie bei Bedarf manuell erstellen.
:::

Neben jeder Seite wird der Status „Vorhanden“ oder „Fehlt“ angezeigt, bei bestehenden Seiten zusätzlich ein Link „Bearbeiten“.

---

## Schritt 3: E-Mail-Einstellungen und Benachrichtigungen

In diesem Schritt konfigurierst du die Absenderdaten und die automatischen E-Mail-Benachrichtigungen für Buchungen.
*Der Assistent weist vorab darauf hin, dass das Standard-Mailsystem von WordPress unzuverlässig sein kann, und empfiehlt ein SMTP-Plugin wie WP Mail SMTP oder Fluent SMTP.*

**Konfigurationsfelder:**
- **Absendername** und **Absender-E-Mail:** Name und Adresse, die in E-Mails an Kunden verwendet werden.
- **Antwortadresse (Reply-To):** Wohin die E-Mail geht, wenn ein Kunde auf „Antworten“ klickt.
- **Testmodus** und **Test-E-Mail-Adresse:** Solange der Testmodus aktiv ist, wird jede E-Mail ausschließlich an die Testadresse gesendet. Deaktiviere ihn, bevor du live gehst.

**Automatisierungsoptionen:**
- **E-Mail-Versand aktiviert**
- **Automatischer E-Mail-Versand aktiviert** (zum Beispiel bei einer Änderung des Buchungsstatus)
- **E-Mails im Beitragstyp „E-Mail-Protokoll“ protokollieren:** speichert einen Nachweis der gesendeten E-Mails.

---

## Schritt 4: Frontend und Darstellung

Grundlegende Einstellungen zu Finanzen, Mietdauer und Farben, die auf der Kundenseite, in Buchungsformularen und auf Fahrzeugkarten erscheinen:

- **Währung und Währungsposition:** *MHM Rentiva ist mit WooCommerce integriert.* Bei aktivem WooCommerce zeigt der Assistent „Von WooCommerce verwaltet: …“ an und ändert die Währung nicht; über einen Link gelangst du zu den WooCommerce-Einstellungen, falls du etwas ändern möchtest.
- **Standard-Miettage:** Die standardmäßige Mietdauer, die in Formularen vorausgefüllt wird (1–30).
- **Minimale Miettage:** Die minimale Anzahl an Tagen, die das System akzeptiert.
- **Maximale Miettage:** Ein Limit, das übermäßig lange Mieten verhindert.
- **Akzentfarbe:** Dieselbe Einstellung wie unter **Einstellungen > Frontend & Darstellung > Farben** (Automatisch oder Benutzerdefiniert, mit Vorschau).

:::info Geändert in 6.4.0
Die Schalter „Merkmal-Badges anzeigen“ und „Verfügbarkeits-Badge anzeigen“ für Fahrzeugkarten entfallen; diese werden über Shortcode-Parameter gesteuert (`show_features`, `show_badges` usw.).
:::

---

## Schritt 5: Zusammenfassung & Tests

Listet jeden Schritt mit seinem Status auf. Wenn deine Permalink-Struktur auf „Einfach“ steht, fordert dich eine Warnung auf, sie zu ändern (zum Beispiel auf „Beitragsname“), damit die Frontend-Seiten funktionieren. Nutze **Einstellungen öffnen**, **Shortcode-Seiten prüfen** oder **Test-E-Mail senden**, um alles zu überprüfen, und klicke dann auf **Einrichtung abschließen**.

## Beispielfahrzeuge {#sample-vehicles}

Seit 6.8.0 kann ein Theme-Paket Beispielfahrzeuge hinzufügen, damit eine neue Website nicht leer aussieht. MHM Rentiva selbst fügt keine hinzu.

**Was Besucher sehen.** Beispiele erscheinen in deinen Fahrzeuglisten und haben eigene Seiten, aber Besucher können sie nicht mieten. Auf der Fahrzeugseite steht statt der Buchungskarte **Dies ist ein Beispielfahrzeug und kann nicht gemietet werden.** Karten haben keinen Buchungsbutton, der Vergleich hat keinen Auswahllink für sie.

**Deine Testbuchung.** Ein Administrator kann ein Beispiel trotzdem buchen, um die Website auszuprobieren. Ein Beispiel mit einer Buchung oder Bestellung lässt sich erst löschen, wenn diese Buchung gelöscht ist.

**Ein geändertes Beispiel wird nicht zu deinem Fahrzeug.** Es bleibt ein Beispiel, und Besucher können es weiterhin nicht mieten. Um dein eigenes Auto zu vermieten, lege ein neues Fahrzeug an.

### Beispielfahrzeuge löschen

Solange Beispiele auf der Website sind, nennt ein Hinweis über **MHM Rentiva > Fahrzeuge** ihre Anzahl. Klicke darin auf **Beispiele löschen**. Die Ansicht **Beispielfahrzeuge löschen** teilt sie in drei Gruppen:

| Gruppe | Was passiert |
| :--- | :--- |
| **… Beispielfahrzeuge werden gelöscht** | Beispiele, die du nicht angefasst hast. **Liste anzeigen** nennt sie. |
| **Sie haben … Fahrzeuge geändert** | Du hast Name, Preis, Fotos oder Angaben geändert. Sie bleiben, außer du hakst beim Fahrzeug **Auch dieses löschen** an. |
| **… Fahrzeuge können nicht gelöscht werden** | Sie haben eine Buchung oder stehen in einer Bestellung. Die Ansicht verlinkt dorthin. Ist es deine eigene Testbuchung, lösche sie zuerst (auch aus dem Papierkorb) und komm dann zurück. |

Drücke den Löschbutton und bestätige mit **Ja, löschen**. **Das lässt sich nicht rückgängig machen:** Die Fahrzeuge und ihre Fotos werden endgültig gelöscht.

Erhalten bleiben:
- die von dir angelegten Fahrzeuge, deine Seiten und dein Menü,
- ein Beispiel mit Buchung oder Bestellung,
- ein Foto, das auch anderswo verwendet wird oder dessen Texte du geändert hast,
- eine Fahrzeugkategorie, die noch ein Fahrzeug oder eine Unterkategorie enthält oder die du geändert hast.

---

### Zusammenfassung des Abschnitts
- Der Einrichtungsassistent beginnt mit einer Systemprüfung und nutzt WooCommerce für die Währung – so erhältst du eine solide Grundlage.
- Nach Abschluss des Assistenten sind die erforderlichen Seiten, Shortcodes und die E-Mail-Automatisierung einsatzbereit.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 27.12.2026 | 6.8.0 | Weiter ist gesperrt, solange eine erforderliche Prüfung fehlschlägt; Schrittzeile auf schmalen Bildschirmen; Beispielfahrzeuge und ihr Löschen. |
| 24.12.2026 | 6.7.1 | Die Mindestversion von PHP ist 8.2. |
| 02.12.2026 | 6.5.1 | Die empfohlenen Seitenadressen sind die tatsächlichen; angelegte Seiten verwenden das breite Layout. |
| 18.11.2026 | 6.4.0 | Assistent bildet die tatsächlichen fünf Schritte ab (der Lizenzschritt ist nicht Teil des Assistenten); Akzentfarbe hinzugefügt; E-Mail- und Darstellungsschritte aktualisiert; Mindestversionen werden aus dem Plugin ausgelesen. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 27.03.2026 | 4.22.1 | Liste der erforderlichen Seiten aktualisiert: `rentiva_vehicle_details` hinzugefügt, `rentiva_vehicles_grid` und `rentiva_vehicle_comparison` entfernt (jetzt optional). 7 -> 6 Seiten. |
| 19.03.2026 | 4.21.2 | Anleitung erstellt. |

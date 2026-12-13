---
id: license-management
title: "Lizenzverwaltung"
sidebar_label: "Lizenzverwaltung"
sidebar_position: 8
slug: /core-configuration/license
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva (Lite) ist kostenlos und benötigt keinen Lizenzschlüssel. **MHM Rentiva Pro** ist ein separates Add-on-Plugin, und seine Funktionen (VIP-Transfer, Nachrichten, erweiterte Berichte, der Anbieter-Marktplatz und mehr) benötigen einen gültigen Lizenzschlüssel. Wenn Pro installiert ist, verwaltest du deinen Schlüssel über das Menü **MHM Rentiva > Lizenz**.

---

## 💻 Lokale und Staging-Umgebungen

**Ein gültiger Lizenzschlüssel ist in jeder Umgebung erforderlich**, auch auf lokalen und Staging-Websites.

Frühere Versionen haben Pro auf Hosts, die auf `.dev`, `.local`, `.test`, `.staging` oder `.localhost` enden, automatisch freigeschaltet („Entwicklermodus“). Das wurde in **5.0.0** entfernt: `.dev` ist eine echte, öffentlich registrierbare Domain, sodass bei einer Produktiv-Website versehentlich kostenpflichtige Funktionen freigeschaltet sein könnten. Eine Funktion wird jetzt nur noch durch ein signiertes Lizenz-Token gewährt, das sich verifizieren lässt – es gibt keine Konstante, keine Option und keinen Filter, die eine Funktion ohne dieses Token freischalten.

Um an einer lokalen oder Staging-Kopie zu arbeiten, aktivierst du deine Lizenz dort wie auf jeder anderen Website. Wenn du den Schlüssel gleichzeitig auf mehr als einer Website benötigst, deaktiviere ihn zuerst auf der Website, mit der du fertig bist (siehe unten).

---

## 🔁 Die Websiteprüfung bei der Aktivierung

Wenn du einen Schlüssel aktivierst, fragt der Lizenzserver bei deiner Website nach, ob die Anfrage wirklich von ihr stammt. Die Website antwortet nur mit ihrem Site-Hash. Die Konstante `MHM_RENTIVA_LICENSE_PING_SECRET` wird nicht mehr gelesen; du kannst sie aus der `wp-config.php` entfernen, sie dort zu lassen bewirkt nichts.

---

## 🟢 Lizenzstatus & Aktivierung

**MHM Rentiva > Lizenz** ist ein einziger Bildschirm, der immer den Zustand deiner Lizenz anzeigt – von der ersten Aktivierung bis zu einem abgelaufenen Schlüssel. Der vollständige Schlüssel wird nie ausgegeben: Er wird maskiert angezeigt und nach der Aktivierung nicht mehr vollständig dargestellt.

Der Bildschirm zeigt einen dieser Zustände:

1. **Lizenz aktivieren** (noch kein Schlüssel): Füge den Schlüssel aus deiner Kauf-E-Mail in **Lizenzschlüssel** ein und klicke auf **Lizenz aktivieren**. Der Schlüssel wird auf dieser Website gespeichert.
2. **Lizenz aktiv:** Das Abzeichen zeigt **Updates aktiv**, und die Karte listet auf, was für diese Website aktiv ist, den maskierten **Schlüssel**, die **Letzte Prüfung** sowie unter **Abonnement** einen Button **Abonnement verwalten**.
3. **Lizenz endet bald:** wird angezeigt, wenn noch 30 Tage oder weniger übrig sind. Er nennt das Enddatum und die verbleibenden Tage (das Abzeichen wird bei 7 Tagen oder weniger rot) und bietet **Abonnement verwalten** sowie eine Erklärung, wie die Verlängerung funktioniert. Pro bleibt bis zum Ende aktiv.
4. **Offline-Kulanzzeitraum:** Der Lizenzserver ist nicht erreichbar, aber die letzte Prüfung liegt weniger als sieben Tage zurück. Pro-Funktionen bleiben für die verbleibenden Tage aktiv, und es ändert sich nichts, wenn die Verbindung rechtzeitig zurückkommt.
5. **Lizenzserver seit 7 Tagen nicht erreicht:** Nach dem Kulanzzeitraum zeigt die Karte an, dass der Server seit 7 Tagen nicht erreicht wurde. Die Pro-Funktionen werden daher pausiert, während die Vermietung weiter funktioniert. Prüfe die Verbindung der Website und klicke auf **Jetzt prüfen**. Die Aktivierung bleibt erhalten; die Funktionen kehren bei der nächsten erfolgreichen Prüfung zurück.
6. **Konnte nicht verifiziert werden:** Der Schlüssel ist gespeichert, kann auf dieser Website aber nicht verifiziert werden. Pro-Funktionen und Updates sind vorerst deaktiviert. Die Karte listet die Schritte auf: Klicke auf **Jetzt prüfen**; wenn du die Adresse der Website geändert oder die Website kopiert hast, deaktiviere die Lizenz auf dieser Website und aktiviere sie erneut; wenn das Problem weiterhin auftritt, wähle **Support kontaktieren**.
7. **Lizenz abgelaufen** oder **Lizenz nicht aktiv:** Das Enddatum ist überschritten (oder der Schlüssel wurde abgelehnt). Angeboten werden **Lizenz verlängern** und ein Feld **Neuer Lizenzschlüssel**. Die Vermietung funktioniert weiter; nur die Pro-Funktionen, Updates und der Support enden. Solange Pro aktiv ist, werden Anbieterprovisionen weiter verbucht, sodass die Einnahmen des Anbieters bei der Verlängerung vollständig sind; Auszahlungen warten auf die Lizenz (siehe [Anbieterverwaltung](/docs/vendor/vendor-management#commission-and-the-remainder)).

Wenn zwei Zustände zutreffen könnten, wählt der Bildschirm den ersten passenden in dieser Reihenfolge: Offline-Kulanz, offline nach dem Kulanzzeitraum, konnte nicht verifiziert werden, abgelaufen, nicht aktiv, endet bald, aktiv. **Jetzt prüfen** fragt sofort erneut beim Lizenzserver an.

**Lizenz auf eine andere Website übertragen:** Eine Lizenz funktioniert auf einer Website. **Auf dieser Website deaktivieren** (nachdem du mit **Ja, deaktivieren** bestätigt hast) gibt sie frei, sodass du den Schlüssel auf einer anderen Website aktivieren kannst. Andernfalls kann die neue Website melden, dass die Lizenz zu viele Aktivierungen hat. Die Bestätigung öffnet sich unter dem Text der Karte.

---
## 💎 Was Lite enthält und was Pro hinzufügt

Lite hat **keine Obergrenzen für Fahrzeuge, Buchungen, Kunden oder Zusatzleistungen, keine Funktions-Timer und keine gesperrten Bildschirme**. Pro hebt keine Grenze in Lite an; es fügt eigene Module hinzu. Jedes Pro-Modul wird nur freigeschaltet, wenn deine Lizenz es enthält.

| Bereich | In Lite enthalten | Mit Pro zusätzlich |
| :--- | :--- | :--- |
| **Fahrzeuge, Buchungen, Kunden, Zusatzleistungen** | So viele du brauchst, ohne Obergrenzen | Nichts zusätzlich (es gibt keine Grenze, die aufgehoben werden müsste) |
| **Fahrzeuggalerie** | Bis zu der in den Einstellungen festgelegten Anzahl an Bildern (standardmäßig 50 pro Fahrzeug) | Nichts zusätzlich |
| **Dashboard** | Statistikkarten, Umsatzdiagramm, aktuelle Buchungen, anstehende Vorgänge, Status- und Zahlungsübersichten | Nichts zusätzlich |
| **Berichte** | Nur Dashboard-Kennzahlen | Der Bildschirm **Berichte**: Umsatz-, Buchungs- und Kundenberichte |
| **Export** | Kundenliste als CSV | **Erweiterter Export**: Buchungen, Fahrzeuge und Protokolle als CSV oder JSON, mit Filtern |
| **E-Mail** | 14 bearbeitbare Vorlagen (Buchung, Status, Stornierung, Erinnerung, Erstattung, Willkommen, Offline-Beleg, Restzahlung) | Zusätzliche Vorlagen für die eigenen Module von Pro (Anbieter, Einträge, Auszahlungen, Nachrichten) |
| **Nachrichten** | Kontaktformular und der Bildschirm „Kontaktnachrichten“ | **Nachrichten**: Unterhaltungen zwischen Kunden und Admin, auch in „Mein Konto“ des Kunden |
| **Anbieter-Marktplatz & Auszahlungen** | — | Anbieter-Bewerbungen, Anbieter-Bereich, Provisionen, Auszahlungen und Anbieter-Berichte |
| **VIP-Transfer** | — | Standorte, Routen, Transfersuche und -buchung (wird mit jeder aktiven Pro-Lizenz freigeschaltet) |
| **Datenschutz / DSGVO** | Export und Löschung personenbezogener Daten in den Datenschutz-Werkzeugen von WordPress (Buchungen, Kontaktnachrichten, E-Mail-Protokoll, Kontodaten, Anwendungsprotokoll) und der Text für den Leitfaden zur Datenschutzerklärung | Die Einwilligungskarte in „Mein Konto“ und Datenanfragen, Export und Löschung der Pro-Nachrichten, Anbieterdaten und Einwilligungsnachweise, Bereinigung gemäß Aufbewahrungsfristen (siehe [Datenschutz und personenbezogene Daten](../03-features-usage/privacy-personal-data.md)) |

---

## ⏰ Verlängerungserinnerung und Verbindungsprobleme (Pro)

- **Verlängerungserinnerung:** In den letzten 14 Tagen vor Ablauf der Lizenz nennt ein Hinweis das **Ablaufdatum** und enthält einen Button **Lizenz verwalten**, der die Lizenzseite öffnet. Er wird nur auf den MHM Rentiva-Bildschirmen, unter **Plugins** und im WordPress-Dashboard angezeigt, nicht auf jeder Admin-Seite. **In 3 Tagen erinnern** blendet ihn für dich drei Tage lang aus; der Button wird nur angeboten, solange noch mindestens vier Tage übrig sind, und am letzten Tag wird die Erinnerung immer angezeigt.
- **Probleme mit dem Lizenzserver:** Wenn der Lizenzserver nicht erreichbar ist, mit einem vorübergehenden Fehler (HTTP 5xx) oder einer Ratenbegrenzung (HTTP 429) antwortet oder die Antwort nicht vom Server selbst stammt (zum Beispiel eine Captive-Portal-Seite), schaltet sich Pro nicht ab: Es funktioniert bis zu **sieben Tage** nach der letzten erfolgreichen Lizenzprüfung weiter und zeigt einen Hinweis **Verbindungswarnung** an.
- **Länger als sieben Tage:** Wenn die Lizenz auch nach sieben Tagen nicht verifiziert werden kann, **pausiert** Pro seine Funktionen und zeigt einen Hinweis mit einem Button **Jetzt prüfen**; der Lizenzbildschirm zeigt an, dass der Server seit 7 Tagen nicht erreicht wurde. Die Aktivierung bleibt erhalten: Die Funktionen kehren bei der nächsten erfolgreichen Prüfung von selbst zurück (die geplante Prüfung läuft alle sechs Stunden; **Jetzt prüfen** prüft sofort), sodass du nicht erneut aktivieren musst.
- **Eine echte Ablehnung:** Jede Ablehnung durch den Lizenzserver (zum Beispiel eine ungültige, widerrufene oder unbekannte Lizenz) deaktiviert Pro weiterhin.

:::info Geändert in Pro 6.5.0
Die Verlängerungserinnerung nennt das Ablaufdatum, verlinkt die Lizenzseite und erscheint nicht mehr auf jeder Admin-Seite.
:::

:::info Geändert in Pro 6.5.1
Wenn die Lizenz länger als sieben Tage nicht verifiziert werden kann, pausiert Pro, statt die Aktivierung der Website zu entfernen, und kehrt bei der nächsten erfolgreichen Prüfung von selbst zurück.
:::

---

### Zusammenfassung des Abschnitts
- Lite funktioniert ohne Lizenz und hat keine Obergrenzen; ein Lizenzschlüssel schaltet nur die Module von MHM Rentiva Pro frei.
- Deine Lizenz wird in einem Schritt über das Menü **MHM Rentiva > Lizenz** aktiviert oder deaktiviert.
- Eine gültige Lizenz ist überall erforderlich, auch auf lokalen und Staging-Websites – seit 5.0.0 gibt es keine Umgebung, die Pro ohne Lizenz freischaltet.
- Bevor du eine Domain umziehst, gib die alte Lizenz immer mit dem Button **Deaktivieren** frei.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 03.12.2026 | Pro 6.7.2 | Anbieterprovisionen werden auch bei abgelaufener Lizenz verbucht; die Bestätigung zum Deaktivieren erscheint unter dem Text der Übertragungskarte. |
| 02.12.2026 | Pro 6.7.1 | Die Websiteprüfung bei der Aktivierung antwortet nur mit dem Site-Hash; die Konstante PING_SECRET wird nicht mehr gelesen. |
| 01.12.2026 | Pro 6.7.0 | Lizenzbildschirm neu gestaltet: maskierter Schlüssel, eine Karte pro Zustand in fester Reihenfolge, eine klare Meldung nach dem Offline-Kulanzzeitraum und ein Layout, das auf ein Smartphone passt. |
| 19.11.2026 | Pro 6.5.1 | Pause nach sieben Tagen ohne verifizierte Lizenz und Wiederherstellung ohne erneute Aktivierung dokumentiert. |
| 18.11.2026 | 6.4.0 / Pro 6.5.0 | Verlängerungserinnerung, Sieben-Tage-Frist bei Problemen mit dem Lizenzserver und die Aufteilung von Datenschutz / DSGVO zwischen Lite und Pro dokumentiert. |
| 09.11.2026 | 6.3.1 | Korrektur: Lite hat seit 5.2.0 keine Obergrenzen für Fahrzeuge, Buchungen, Kunden oder Zusatzleistungen. Die alte Tabelle „Lite (Limit) / Pro (Unbegrenzt)“ wurde durch eine Übersicht ersetzt, was Lite enthält und was Pro hinzufügt, geprüft anhand des Plugin-Codes. „Vollständige REST-API“ und „E-Mail-Benachrichtigungen“ wurden als reine Pro-Punkte entfernt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 27.03.2026 | 4.23.0 | Lite-Grenzen aktualisiert (Fahrzeuge: 3→5, Kunden: 3→10, Galerie: 3→5). Reine Pro-Funktionen getrennt: Anbieter & Auszahlung, DSGVO, E-Mail-Benachrichtigungen. |
| 19.03.2026 | 4.21.2 | Anleitung zur Lizenzverwaltung mit Abbildungen und technischen Hinweisen modernisiert. |
| 26.02.2026 | 4.21.0 | Erste Version erstellt. |

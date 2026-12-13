---
id: messages
title: "Nachrichtensystem"
sidebar_position: 12
slug: /features-usage/messages
---
![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Pro-Funktion
Diese Seite beschreibt eine Funktion der Erweiterung **MHM Rentiva Pro**. Sie ist nicht Teil der kostenlosen
Lite-Edition auf WordPress.org und setzt voraus, dass Pro zusätzlich zu Lite installiert ist und eine gültige Lizenz vorliegt.
Die vollständige Aufteilung findest du unter [Editionen — Lite vs. Pro](/docs/), Pro erhältst du unter [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

Nachrichten sind die Unterhaltungen zwischen deinen Kunden, deinen Anbietern und dir. Ein Kunde schreibt über **Mein Konto > Nachrichten**, ein Anbieter über den Tab **Nachrichten** im Anbieter-Panel, und du liest und beantwortest alles unter **MHM Rentiva > Nachrichten**. Eine Zahl am Menüpunkt zeigt, wie viele Unterhaltungen ungelesen sind.

:::note Nachrichten aus dem Kontaktformular
Nachrichten, die Besucher über das [Kontaktformular](./shortcodes/contact.md) der Website senden, stehen in einer eigenen Liste: **MHM Rentiva > Kontaktnachrichten**. Dort wird die ausgewählte Buchung an der Nachricht angezeigt, der Typ-Filter entspricht den Typen im Formular, und dort befinden sich auch der Spamschutz des Formulars und der Filter **Spam**. Auf dieser Seite geht es um die Unterhaltungen angemeldeter Kunden und Anbieter.
:::

---

## Wer die Frage eines Kunden erhält {#who-gets-a-customers-question}

Ein Kunde wählt nie selbst aus, an wen er schreibt. Das entscheidet die Website:

- Eine Frage zu **einem Fahrzeug eines Anbieters** oder **zum Profil eines Anbieters** geht an diesen Anbieter. Du siehst die Unterhaltung trotzdem und kannst darin schreiben.
- Eine Frage zu **einem eigenen Fahrzeug der Website** und eine **allgemeine Frage** gehen an dich.
- Eine Frage zu einer **Buchung** geht an den Anbieter des gebuchten Fahrzeugs oder an dich, wenn es sich um ein eigenes Fahrzeug der Website handelt.

Du kannst stattdessen alle Fragen an dich selbst leiten: Öffne **MHM Rentiva > Nachrichten**, wähle **Nachrichten-Einstellungen** und wähle im Tab **Kundenfragen** die Option **An die Website-Verwaltung**. Siehe [Nachrichten-Einstellungen](../02-core-configuration/message-settings.md#customer-questions). Ohne den Anbieter-Marktplatz gehen alle Fragen an dich.

Wenn eine Website, die Nachrichten bereits genutzt hat, aktualisiert wird, weist dich ein Hinweis einmalig darauf hin, dass Kundenfragen jetzt an den Anbieter gehen; **Einstellen** öffnet die Einstellung und **Verwerfen** schließt den Hinweis.

---

## Der Bildschirm „Nachrichten“

Oben zeigen drei Kennzahlen **Wartet auf Antwort**, **Ungelesen** und **Unterhaltungen gesamt**. Darunter wird die Liste auf zwei Arten eingegrenzt.

**Boxen** (sichtbar, solange der Anbieter-Marktplatz aktiv ist) sortieren Unterhaltungen danach, mit wem sie geführt werden:

| Box | Was sie enthält |
| :--- | :--- |
| **Alle** | Alle Unterhaltungen. |
| **Eigene Fahrzeuge** | Fragen zu deinen eigenen Fahrzeugen und Buchungen. |
| **Allgemeine Fragen** | Fragen, die sich nicht auf ein Fahrzeug beziehen. |
| **Anbieter-Unterhaltungen** | Unterhaltungen zwischen einem Kunden und einem Anbieter. |
| **Gemeldet** | Unterhaltungen, die ein Kunde oder ein Anbieter dir gemeldet hat. |
| **Seit 24 Stunden unbeantwortet** | Anbieter-Unterhaltungen, auf die seit 24 Stunden niemand geantwortet hat. |

Eine Zeile über der Liste zeigt dir, wohin Kundenfragen derzeit gehen, mit einem Link **Ändern** zur Einstellung.

**Status-Tabs** (**Alle**, **Ausstehend**, **Beantwortet**, **Geschlossen**) grenzen die Liste weiter ein, und das Suchfeld sowie die Filter für Kategorie und Priorität wirken zusätzlich zu beidem. Die Spalten sind **Betreff**, **Kunde**, eine Spalte, die von der Box abhängt (an wen die Unterhaltung ging, das Fahrzeug, die Buchung, die Kategorie oder der Anbieter), **Status**, **Priorität** und **Letzte Aktivität**. Markiere mehrere Zeilen, um mit **Mehrfachaktionen** ihren Status gemeinsam zu ändern oder sie in den Papierkorb zu verschieben.

Auf einem Bildschirm mit einer Breite von 782 px oder weniger wird jede Zeile zu einer Karte.

---

## Eine Unterhaltung lesen und beantworten

Öffne eine Unterhaltung, um den gesamten Verlauf, die Angaben des Kunden und die zugehörige Buchung zu sehen. Unten schreibst du deine Antwort; **Antworten und schließen** antwortet und schließt in einem Schritt. In der Seitenspalte kannst du **Status**, **Priorität** und **Kategorie** ändern; Änderungen werden sofort gespeichert. Eine geschlossene Unterhaltung kann mit **Unterhaltung wieder öffnen** erneut geöffnet werden.

Was du in einer Anbieter-Unterhaltung schreibst, sehen beide Seiten.

### Zu einer Anbieter-Unterhaltung

Eine Unterhaltung zwischen einem Kunden und einem Anbieter hat eine Box **Zu dieser Unterhaltung**, die den Kunden, den Anbieter, das Fahrzeug und die Buchung nennt.

- **Kontaktdaten werden verborgen.** Solange ein Kunde keine bestätigte, laufende oder abgeschlossene Buchung bei diesem Anbieter hat, werden Telefonnummern, E-Mail-Adressen und Links für die jeweils andere Seite aus den Nachrichten entfernt. Du siehst immer das Original: **Verborgenes anzeigen** hebt hervor, was entfernt wurde, und der Betreff wird so angezeigt, wie er geschrieben wurde.
- **Meldungen.** Jede Seite kann dir eine Unterhaltung melden. Die Box zeigt, was jede Seite gemeldet hat; mit **Meldung schließen** bestätigst du, dass du sie dir angesehen hast. Die Unterhaltung selbst bleibt unverändert.

### Einen Anbieter verwarnen

Wenn ein Anbieter in einer Unterhaltung gegen die Regeln verstößt, wähle in derselben Box **Anbieter verwarnen**. Ein Dialog fragt nach einem **Grund** (den Kunden von der Website weglenken, Kontaktdaten weitergeben, unhöfliche oder respektlose Sprache, irreführende Informationen oder Sonstiges) und einer **Notiz an den Anbieter** mit bis zu 500 Zeichen und zeigt dir, wie viele Verwarnungen der Anbieter bereits hat und ab welcher Anzahl eine Sperrung des Anbieters empfohlen wird. Du kannst die Meldung des Kunden im selben Schritt schließen. Nur der Anbieter sieht die Verwarnung, im Anbieter-Panel und per E-Mail; der Kunde nicht. Für einen Anbieter, der nicht aktiv ist, ist die Schaltfläche deaktiviert.

Verwarnungen, der Vertrauenswert und das Sperren eines Anbieters werden unter [Anbieterverwaltung](../05-vendor/vendor-management.md) behandelt.

---

## Die 24-Stunden-Erinnerung

Wenn die Nachricht eines Kunden an einen Anbieter 24 Stunden lang unbeantwortet geblieben ist, sendet die Website zu dieser Unterhaltung eine E-Mail an den Anbieter (sofern man ihm noch schreiben kann) und eine an dich. Die Wartezeit endet mit jeder Antwort, auch mit deiner, oder wenn die Unterhaltung geschlossen wird. Dieselben Unterhaltungen erscheinen in der Box **Seit 24 Stunden unbeantwortet**.

---

## Unterhaltungen zu einer Buchung und die von dir festgelegte Aufbewahrungsfrist {#retention}

Seit MHM Rentiva Pro 6.8.0 (benötigt MHM Rentiva 6.6.0 oder neuer). Wenn du eine Aufbewahrungsfrist für Buchungsdokumente festlegst (siehe [Buchungseinstellungen](../02-core-configuration/booking-settings.md) und [Mietdokumente](./rental-documents.md)), behält eine Buchung, die für diese Frist aufbewahrt wird, auch ihre Unterhaltungen. Eine Unterhaltung gilt als der Buchung zugehörig, wenn ihre erste Nachricht oder eine beliebige Antwort sich auf diese Buchung bezieht.

- **Löschung personenbezogener Daten.** Die Unterhaltung wird nicht gelöscht. Das Ergebnis der Löschung lautet „N Nachrichtenverläufe werden bis zum Ende der Aufbewahrungsfrist ihrer Buchung aufbewahrt.“ Das ist kein Fehler, du musst also nicht nach einer Viertelstunde erneut starten. Wenn die Frist endet oder ein Administrator die Sperre der Buchung aufhebt, löscht eine neue Löschanfrage die Unterhaltung.
- **Wenn die Buchung nicht geprüft werden kann** (zum Beispiel weil die Buchung in diesem Moment nicht gelesen werden konnte), wird die Unterhaltung ebenfalls nicht gelöscht, und das Ergebnis nennt den Grund „seine Buchung konnte nicht geprüft werden“. Führe die Löschung später erneut aus.
- **Automatisches Leeren des WordPress-Papierkorbs.** Eine Unterhaltung (oder eine ihrer Antworten) im Papierkorb bleibt dort, solange ihre Buchung aufbewahrt wird, statt nach 30 Tagen gelöscht zu werden. Sie wird gelöscht, wenn die Frist endet oder die Sperre aufgehoben wird.
- **Endgültig löschen.** Das manuelle Löschen einer Unterhaltung mit **Endgültig löschen** ist eine bewusste Handlung und wird nicht blockiert.
- **Mit einer älteren MHM-Rentiva-Version** (vor 6.6.0) gibt es keine Aufbewahrungssperre, Unterhaltungen werden also wie bisher gelöscht.

---

## Was Kunden und Anbieter sehen

- **Kunden:** **Mein Konto > Nachrichten** zeigt die Liste der Unterhaltungen und die geöffnete Unterhaltung nebeneinander (auf einem Smartphone jeweils nur eines davon), eine Schaltfläche **Neue Nachricht** und die Filter **Alle**, **Anbieter** und **Website-Verwaltung**. Innerhalb einer Unterhaltung kann ein Kunde antworten, **Der Website-Verwaltung melden** wählen und die Unterhaltung schließen. Siehe [Kontonachrichten](./shortcodes/messages.md).
- **Anbieter:** Das Anbieter-Panel hat einen Tab **Nachrichten** mit den Filtern **Wartet auf Antwort**, **Alle** und **Website-Verwaltung** sowie eine Schaltfläche **Der Website-Verwaltung schreiben**. Nach mindestens drei Antworten zeigt es, wie schnell der Anbieter üblicherweise antwortet.
- **Frage zu diesem Fahrzeug stellen:** Unter der Buchungsbox einer Fahrzeugseite steht, wer antwortet (Name, Bewertung und übliche Antwortzeit des Anbieters oder „Die Website-Verwaltung antwortet“), und **Frage zu diesem Fahrzeug stellen** öffnet das Frageformular in Mein Konto. Ein nicht angemeldeter Besucher wird gebeten, sich anzumelden, und kehrt danach zum Formular zurück. Hat der Kunde bereits eine offene Unterhaltung zu diesem Fahrzeug, wird diese statt eines neuen Formulars geöffnet.

### Limits

| Regel | Wert |
| :--- | :--- |
| Neue Unterhaltungen pro Kunde | 5 pro Stunde |
| Nachrichten pro Kunde (einschließlich Antworten) | 30 pro Stunde |
| Länge einer Nachricht | 2.000 Zeichen |
| Länge einer Meldung | 500 Zeichen |

Eine zweite Frage zum selben Fahrzeug oder zur selben Buchung wird der offenen Unterhaltung hinzugefügt. Die Antworten eines Anbieters werden nicht auf das Limit angerechnet.

---

## E-Mails

- Eine neue Nachricht in einer Unterhaltung wird der anderen Seite, dem Anbieter oder dem Kunden, per E-Mail mitgeteilt. Es wird nur eine E-Mail gesendet, bis diese Seite die Unterhaltung liest oder ein Tag vergeht. Die E-Mail enthält den Text, aber keine Adresse, und eine Antwort wird auf der Website geschrieben, nicht durch Antworten auf die E-Mail.
- Eine Meldung geht jedes Mal an dich.
- Die 24-Stunden-Erinnerung geht an den Anbieter und an dich.

Den Wortlaut dieser E-Mails kannst du unter **MHM Rentiva > Einstellungen > Benachrichtigungs-Templates** bearbeiten; siehe [Benachrichtigungs-Templates](../02-core-configuration/notification-templates.md).

---

### Zusammenfassung des Abschnitts
- Kunden und Anbieter schreiben über Mein Konto und das Anbieter-Panel; du liest alles unter **MHM Rentiva > Nachrichten**.
- Wähle unter **Nachrichten-Einstellungen > Kundenfragen**, wohin Kundenfragen gehen.
- Kontaktdaten bleiben verborgen, bis eine Buchung bestätigt ist; du kannst einen Anbieter direkt aus der Unterhaltung verwarnen.
- Ein Kunde kann pro Stunde 5 neue Unterhaltungen beginnen und 30 Nachrichten senden.
- Eine Unterhaltung zu einer Buchung, die für die von dir festgelegte Aufbewahrungsfrist aufbewahrt wird, bleibt mit ihr erhalten, auch bei der Löschung personenbezogener Daten und im Papierkorb (Pro 6.8.0).

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 14.12.2026 | Pro 6.8.0 | Unterhaltungen zu einer Buchung, die für die von dir festgelegte Aufbewahrungsfrist aufbewahrt wird, bleiben bei der Löschung personenbezogener Daten und beim automatischen Leeren des Papierkorbs erhalten. |
| 01.12.2026 | Pro 6.7.0 | Nachrichten-Bildschirme für Kunden und Anbieter, sechs Admin-Boxen, Weiterleitung von Fragen, Meldungen, Verwarnungen, Limits und 24-Stunden-Erinnerung. |
| 11.05.2026 | 4.48.0 | Gestapeltes mobiles Layout für die Nachrichtentabelle (≤782px). |
| 11.05.2026 | 4.40.0 | Vollständige Migration des Bildschirms „Nachrichten“ zu einer React-SPA. |
| 23.04.2026 | 4.27.2 | Dokumentation mit der aktuellen Plugin-Version synchronisiert. |
| 19.03.2026 | 4.21.2 | Nachrichten-Dokumentation anhand der tatsächlichen Oberfläche um Antwortablauf und Buchungszuordnung ergänzt. |
| 26.02.2026 | 4.21.0 | Erste Version erstellt. |

---
id: payments
title: "Zahlungskonfiguration"
sidebar_label: "Zahlungseinstellungen"
sidebar_position: 4
slug: /core-configuration/payments
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva baut seine Finanzprozesse auf **WooCommerce** auf, der weltweit beliebtesten E-Commerce-Plattform. Dadurch kannst du Hunderte von Zahlungs-Gateways (Stripe, PayPal, iyzico usw.) ohne zusätzliche Entwicklung nutzen.

---

## 💳 Szenarien des Zahlungsablaufs

Das System verwaltet Zahlungen über zwei Hauptkanäle:

### 1. Zahlungen im Frontend (Kunde)
Alle Miettransaktionen, die Kunden auf deiner Website durchführen, laufen über den **WooCommerce**-Warenkorb.
- **Ablauf:** Der Kunde wählt ein Fahrzeug > legt die Daten fest > klickt auf „Jetzt mieten“ > das Produkt wird in den Warenkorb gelegt > auf der Zahlungsseite werden die Kartendaten eingegeben.
- **Wichtiger Hinweis:** Wenn der Kunde die Zahlung abschließt, erhält die WooCommerce-Bestellung den Status „In Bearbeitung“ oder „Abgeschlossen“; entsprechend wird die MHM-Rentiva-Buchung automatisch auf „Bestätigt“ gesetzt.
- **Gäste:** Ein nicht angemeldeter Besucher kann ohne Konto buchen. Das Buchungsformular fragt nichts zusätzlich ab; Name, E-Mail-Adresse und Telefonnummer aus den Rechnungsdaten der Zahlungsseite werden in der Buchung gespeichert.

### 2. Aussehen von Warenkorb und Zahlungsseite

Warenkorb und Zahlungsseite zeigen oberhalb des WooCommerce-Formulars die Buchungsschritte und eine Zusammenfassung der Miete (Fahrzeug, Daten, Preisaufschlüsselung). Die Beträge sind danach beschriftet, was der Kunde bezahlt:

| Ort | Beschriftung | Bedeutung |
| :--- | :--- | :--- |
| Warenkorb und Zahlungsseite | **Jetzt fällig** | Der Betrag, der jetzt berechnet wird (die Anzahlung oder der volle Preis; 0 bei einer [Mietanfrage](#pay-at-pickup)). |
| Buchungszusammenfassung | **Fällig bei Abholung** | Der Restbetrag, der bei der Übergabe des Fahrzeugs bezahlt wird. Wird der Restbetrag online bezahlt, steht in dieser Zeile stattdessen zum Beispiel **Online bis 24. Dezember 2026 10:00**. |
| Danke-Seite | **Anzahlung bezahlt** / **Zu zahlende Anzahlung** | Die Anzahlungszeile richtet sich nach dem Stand des Geldes: Zahlung eingegangen oder Banküberweisung noch zu senden. |

Enthält der Warenkorb eine Miete zusammen mit anderen Produkten, verwenden die Zahlungsoptionen auf der Zahlungsseite die Akzentfarbe der Anzahlungskarte. Für Theme-Entwickler: In diesem Fall sind die Akzent-Tokens `--rvs-*` auf `#payment` deklariert; ein Theme liest sie auf `#payment` oder auf einem darunterliegenden Element.

### 3. Klassische Warenkorb-Seite

Wenn sich eine Miete im Warenkorb befindet, zeigt MHM Rentiva die **klassischen** Warenkorb- und Zahlungsseiten von WooCommerce an, auch wenn deine Seiten den Warenkorb- oder Kasse-Block verwenden, damit die Buchungsschritte, die Anzahlung und der Restbetrag angezeigt werden. Ein Warenkorb, der nur Shop-Produkte enthält, behält den Warenkorb-Block, und eine Bestellung ohne Buchung verwendet weiterhin den Kasse-Block.

- **Einstellung:** MHM Rentiva > Einstellungen > Tab „Zahlung“ > **Klassische Warenkorb-Seite** (standardmäßig aktiviert). Deaktiviere sie nur, wenn du den Warenkorb-Block selbst angepasst hast.
- Der klassische Warenkorb bleibt bestehen, bis dieser Warenkorb geleert wird.
- Wenn deine Warenkorb- oder Kasse-Seite einen Block verwendet, sieht ein Administrator auf den MHM-Rentiva-Bildschirmen und auf der Plugins-Seite einen Hinweis, der dies erklärt. Klicke auf **Verstanden, nicht mehr anzeigen**, um ihn auszublenden; die Auswahl wird pro Administrator gespeichert.
- Ist die Einstellung deaktiviert, kann der Kasse-Block für eine Miete weiterhin alle Zahlungsmethoden auflisten, aber eine Methode, die für Mieten nicht zulässig ist (siehe unten), wird bei der Auswahl abgelehnt.

### 4. Nachnahme wird für Mieten nicht angeboten

Die WooCommerce-Methode **Nachnahme** wird für eine Miete nie angeboten: Eine an der Haustür bezahlte Anzahlung ist keine Anzahlung, und der Rest wird ohnehin bei der Abholung bezahlt. Dies gilt für jeden Warenkorb, der eine Buchung enthält, auch für einen gemischten Warenkorb (eine Bestellung hat eine Zahlungsmethode). Die Nachnahme-Einstellung deines Shops wird nicht geändert, sodass reine Shop-Bestellungen sie behalten.

- Ist Nachnahme die einzige aktivierte Methode, sieht der Kunde: „Nachnahme wird für Mieten nicht angeboten, und es ist noch keine andere Zahlungsmethode eingerichtet. Bitte kontaktiere uns, um deine Buchung abzuschließen.“ Aktiviere eine andere Methode (Karte, Banküberweisung) unter WooCommerce > Einstellungen > Zahlungen.
- Wird die Methode trotzdem ausgewählt (zum Beispiel im Kasse-Block bei deaktivierter Einstellung für den klassischen Warenkorb), wird sie mit „Nachnahme ist für eine Buchung nicht verfügbar. Bitte wähle eine andere Zahlungsmethode.“ abgelehnt, und es wird keine Buchung erstellt.

### 5. Kontoangebot für Gäste

Solange sich eine Miete im Warenkorb befindet, sieht ein Gast auf der Zahlungsseite das WooCommerce-Feld „Ein Kundenkonto erstellen?“, auch wenn die Einstellung deines Shops für die Kontoerstellung an der Kasse deaktiviert ist. Diese Shop-Einstellung selbst wird nicht geändert, und andere Warenkörbe richten sich danach. Ein Gast, der ein Konto erstellt, sieht die Buchung unter **Mein Konto**; ein Gast, der das nicht tut, hat keine Seite „Mein Konto“, daher sieht er die Buchung auf der Danke-Seite und in den E-Mails.

### 6. Erneute Auswahl desselben Fahrzeugs

Wird dasselbe Fahrzeug mit sich überschneidenden Daten erneut in den Warenkorb gelegt (zum Beispiel, wenn der Kunde im Browser auf „Zurück“ drückt und erneut auf „Jetzt mieten“ klickt), **ersetzt** die neue Auswahl die frühere Zeile, statt daneben hinzugefügt zu werden. Der Kunde sieht: „Dein Warenkorb enthielt bereits „Fahrzeug“ für sich überschneidende Daten. Er enthält jetzt deine neueste Auswahl (Datum - Datum).“ Der Betrag wird nicht verdoppelt. Ein anderes Fahrzeug oder direkt aufeinanderfolgende Daten (eine Miete wird zurückgegeben, wenn die nächste abgeholt wird) bleiben getrennte Zeilen.

Enthält ein Warenkorb dennoch dasselbe Fahrzeug zweimal für sich überschneidende Daten, beschuldigt die Zahlungsseite keinen anderen Kunden; sie zeigt: „Dein Warenkorb enthält „Fahrzeug“ mehr als einmal für sich überschneidende Daten. Entferne die zusätzliche Zeile, um fortzufahren.“

Wenn zwei Kunden gleichzeitig um dieselben Daten konkurrieren, sieht derjenige, der verliert, eine einzige Meldung, dass das Fahrzeug für diese Daten nicht mehr verfügbar ist. Auf der Warenkorb-Seite wird die Zeile entfernt und dieser Grund angezeigt.

### 7. Zahlungen im Backend (Admin) & Offline-Zahlungen
Wird für Buchungen verwendet, die manuell im Admin-Bereich erstellt werden.
- **Barzahlung:** Wenn du bei der Fahrzeugübergabe bar kassierst, kannst du dies in den Buchungsdetails als „Offline-Zahlung“ markieren.
- **Banküberweisung:** Funktioniert integriert mit der Methode „BACS“ (Banküberweisung) in WooCommerce. Nach einer Bestellung per Überweisung zeigt die Danke-Seite eine Karte **Deine Überweisung** mit der Bestellnummer als Verwendungszweck, dem zu überweisenden Betrag (die Bestellsumme, wie WooCommerce sie berechnet, einschließlich Steuern, Gutscheinen und Gebühren) und dem bei der Abholung fälligen Betrag. Ein angemeldeter Kunde lädt den Überweisungsbeleg über die Buchung unter „Mein Konto“ hoch (**Beleg hochladen**); ein Gast wird gebeten, den Beleg mit der Bestellnummer an die E-Mail-Adresse des Shops zu senden. Die Buchung wird bestätigt, sobald du die Zahlung freigibst.
  - **Zahlungsfrist:** Solange **Automatische Stornierung aktivieren** eingeschaltet ist, zeigt die Karte zusätzlich **Senden bis** mit der Uhrzeit (Buchungszeitpunkt plus **Zahlungsfrist (Minuten)**) und den Satz „Wird die Zahlung bis dahin nicht bestätigt, wird die Buchung automatisch storniert.“ Die Buchungs-E-Mail an den Kunden endet mit demselben Hinweis, mit Datum und Uhrzeit („Überweisung senden bis: …“); er wird auch angehängt, wenn du den E-Mail-Text bearbeitet hast, und wenn du die E-Mail im Buchungsbildschirm erneut sendest. Er erscheint nicht bei einer Überweisung des Restbetrags, bei ausgeschalteter automatischer Stornierung und bei einer Buchung, die nicht automatisch storniert wird (zum Beispiel eine von Hand als offline erfasste oder eine, die auf eine Erstattungsprüfung wartet).
  - **Deine Bankdaten (seit 6.10.0):** Auch die Bestätigungs-E-Mail und die Buchung unter Mein Konto zeigen deine Bankkonten, den Verwendungszweck und den zu überweisenden Betrag, für die erste Zahlung und für den Restbetrag.
  - **Belegdatei:** JPG, PNG oder PDF, bis 5 MB (oder das Upload-Limit des Servers, falls es niedriger ist). Eine größere Datei wird mit „Der Beleg ist zu groß. Die maximale Größe beträgt 5 MB.“ abgelehnt.
- **Unbezahlte Bestellungen:** Eine Bestellung ohne zugehörige Buchung (zum Beispiel von einer abgebrochenen Zahlungsseite) kann nicht bezahlt werden, sodass kein Geld ohne Buchung eingehen kann.

![Überweisungskarte auf der Dankeseite](/img/docs/screens/thankyou-transfer-send-by.webp)

*Dankeseite: Bankdaten und die Überweisungskarte mit „Senden bis“*

### 8. Buchung auf einer Seite {#one-page-booking}

Seit 6.10.0. Ist **Buchung auf einer Seite** unter **MHM Rentiva > Einstellungen > Tab „Zahlung“** eingeschaltet, führt **Jetzt buchen** bei einem Fahrzeug mit Daten direkt zur Kasse. Dort wählt der Kunde die Daten und die Zusatzleistungen, akzeptiert den Mietvertrag, gibt seine Angaben ein und bezahlt. Es gibt keinen eigenen Buchungsschritt.

- Es ist **bei einer ersten Installation eingeschaltet und auf einer Website, die MHM Rentiva bereits nutzt, ausgeschaltet**, bis du es einschaltest.
- Der Warenkorb enthält dann immer nur eine Miete.
- Mieten mit Zahlung bei Abholung, Transfers und Warenkörbe mit anderen Produkten behalten die zwei Schritte.

---

## 💰 Anzahlungssystem

MHM Rentiva bietet eine fortschrittliche Logik für Anzahlungen (Vorauszahlungen).
- **Einrichtung:** Lege die Anzahlung pro Fahrzeug fest oder websiteweit unter MHM Rentiva > Einstellungen > Tab „Zahlung“: **Zahlungsart für Mieten** (*Vollständige Zahlung erforderlich*, *Anzahlung (Prozent)* oder [*Zahlung bei Abholung*](#pay-at-pickup)) und **Anzahlungssatz (%)**. Ein Fahrzeug mit eigenem Anzahlungssatz verwendet stattdessen diesen Satz. Die standardmäßige websiteweite Anzahlung beträgt 10 %.
- **Funktionsweise:** Betragen die gesamten Mietkosten für das Fahrzeug 1000 und ist die Anzahlung auf 20 % festgelegt, werden nur 200 in den WooCommerce-Warenkorb übernommen. Die restlichen 800 erscheinen als **Fällig bei Abholung** oder als **Online bis 24. Dezember 2026 10:00**, wenn der Restbetrag online bezahlt wird (siehe unten).
- **Die beiden Teile ergeben immer die Summe.** Der Restbetrag ist die Gesamtsumme abzüglich der Anzahlung, sodass eine Buchung mit Anzahlung nie einen Cent mehr kostet als ihre Gesamtsumme.

:::tip Hinweis für Entwickler
Für die Berechnung der Anzahlung wird die Klasse `DepositCalculator::calculate_deposit()` verwendet. Diese Klasse berücksichtigt auch Zusatzleistungen und Steuern.
:::

---

## ⏰ Restzahlung: bei der Abholung oder online {#remaining-payment}

Bei einer Buchung mit Anzahlung legt **Restzahlung** fest, wie der Rest eingezogen wird. Du stellst dies unter **MHM Rentiva > Einstellungen > Buchungsverwaltung** im Abschnitt **Einstellungen zur Zeitverwaltung** ein.

| Option | Was passiert |
| :--- | :--- |
| **Bei der Abholung** (Standard) | Der Kunde bezahlt den Restbetrag bei der Übergabe des Fahrzeugs. So hat MHM Rentiva schon immer funktioniert. |
| **Online, bis zum Ende des Zeitraums für die kostenlose Stornierung** | Der Kunde bezahlt den Restbetrag über deine Website per Zahlungslink, bevor die kostenlose Stornierung endet. Wird er bis dahin nicht bezahlt, wird die Buchung storniert und die Anzahlung nicht erstattet. |

Der Zeitraum für die kostenlose Stornierung ist die **Stornierungsfrist (Stunden)** im selben Abschnitt. Die Zahlungsfrist endet entsprechend viele Stunden vor der Abholung.

Wenn du die Einstellung als **Online** speicherst, listet ein Hinweis auf, was sich dadurch ändert: Du kannst einen Restbetrag für deine eigenen Fahrzeuge nicht mehr als bar bezahlt markieren (er wird per Zahlungslink bezahlt), manuelle Buchungen für diese Fahrzeuge werden vollständig mit einem Zahlungslink statt mit einer Offline-Zahlung erstellt, und die Anzahlungsoption wird nicht angeboten, wenn die Abholung weniger als die Stornierungsfrist plus 24 Stunden entfernt ist.

:::info Bestehende Buchungen ändern sich nicht
Eine Buchung speichert bei ihrer Erstellung ihre Bedingungen für die Restzahlung: die Richtlinie, die Stunden für die kostenlose Stornierung und die Frist. Eine spätere Änderung der Einstellung wirkt sich nicht auf bereits bestehende Buchungen aus. Buchungen, die vor 6.5.0 erstellt wurden, werden wie bisher bei der Abholung bezahlt. Beim Update läuft kein Datenbankschritt.
:::

### Was der Kunde sieht

- **Fahrzeugseite:** In der Anzahlungszeile steht „Bei der Buchung bezahlt; der Rest online, bevor der Zeitraum für die kostenlose Stornierung endet.“
- **Warenkorb und Zahlungsseite:** In der Zeile, in der bisher **Fällig bei Abholung** stand, steht zum Beispiel **Online bis 24. Dezember 2026 10:00**, darunter der Satz: „Wird der Rest nicht bis 24. Dezember 2026 10:00 bezahlt, wird die Buchung storniert und die Anzahlung nicht erstattet.“ Die Buchungszusammenfassung, die Karte für die Banküberweisung und die Bestätigungs-E-Mail verwenden denselben Wortlaut.
- **Mein Konto:** Die Buchung zeigt, bis wann zu zahlen ist, und einen Button **Restbetrag bezahlen**. Er öffnet eine WooCommerce-Bestellung über den offenen Betrag, die mit jeder auf deiner Website aktiven Zahlungsmethode bezahlt werden kann.
- **E-Mail:** 24 Stunden vor Ablauf der Frist wird eine Erinnerung mit dem Betrag und dem Zahlungslink verschickt.

Eine Anzahlung wird nur angeboten, wenn Zeit bleibt, den Rest zu bezahlen: Liegt die Abholung näher als die Stunden für die kostenlose Stornierung plus 24 Stunden, bezahlt der Kunde den vollen Betrag.

![Buchungskarte mit Restbetrag online](/img/docs/screens/booking-card-remaining-online.webp)

*Fahrzeugseite: Buchungskarte mit Anzahlung und „Online bis …“ für den Restbetrag*

![Kasse mit Restbetrag online](/img/docs/screens/checkout-remaining-online.webp)

*Kasse: Buchungsübersicht mit Anzahlung, Restbetrag und Frist*

![Buchungsdetails in „Mein Konto“ mit „Restbetrag bezahlen“](/img/docs/screens/account-booking-remaining.webp)

*Mein Konto > Buchungsdetails: Fortschritt, Frist für den Restbetrag und „Restbetrag bezahlen“*

### Was du als Administrator tun kannst

Im Bearbeitungsbildschirm der Buchung, in der Box **Zahlungsverwaltung**:

- **Zahlungslink senden** schickt dem Kunden jederzeit per E-Mail den Link für den Restbetrag.
- **Ohne Erstattung stornieren** erscheint, sobald die Frist des Kunden abgelaufen und der Restbetrag noch unbezahlt ist. Gib den Grund ein (er ist erforderlich und wird in den Buchungsverlauf übernommen) und bestätige. Der Kunde erhält keine Erstattung und bekommt dieselbe E-Mail wie bei der automatischen Stornierung.
- **Zahlung als erhalten markieren**, **Restbetrag verarbeiten** und das Hochladen eines Belegs durch den Kunden werden bei diesen Buchungen nicht angeboten, da jede Zahlung über eine WooCommerce-Bestellung läuft. Auch die Freigabe eines Banküberweisungsbelegs wird nicht angeboten.

MHM Rentiva zeigt außerdem in seiner Buchungsliste und im Dashboard Hinweise für die Fälle, die deine Aufmerksamkeit erfordern: eine unbezahlte Forderung nach der Übergabe des Fahrzeugs, eine unbezahlt abgelaufene Reservierung, eine Zahlung, die nach der Stornierung eingegangen ist, eine Banküberweisung, die nach Ablauf der Frist noch aussteht, und eine manuell erfasste Buchung, die niemand bezahlt hat. Jeder Hinweis verlinkt auf die betreffenden Buchungen.

### Was bei Ablauf der Frist passiert

- Eine Buchung, bei der der Restbetrag noch offen ist, wird **ohne Erstattung storniert**, und zwar nur vor der Abholung. Was der Kunde bezahlt hat, wird einbehalten, und der Kunde erhält die Stornierungs-E-Mail.
- **Eine Banküberweisung in Wartestellung verschiebt die Stornierung.** Eine Bestellung, die in WooCommerce als **In Wartestellung** wartet (eine Überweisung, die du noch nicht bestätigt hast), wird nicht automatisch storniert: Bestätige die Überweisung oder verwende **Ohne Erstattung stornieren**. Eine Bestellung, die nur **Ausstehend** ist, verschiebt sie nicht.
- Eine Buchung wird **nicht vom System storniert**, wenn sie ohne Wunsch des Kunden geändert wurde (du hast die Abholung verschoben, sie neu bepreist oder nach einer Stornierung wieder geöffnet). Der Kunde wird per E-Mail benachrichtigt und hat mindestens 24 Stunden Zeit, zu bezahlen oder kostenlos zu stornieren. Danach liegt die Entscheidung bei dir.
- Eine Buchung, deren Zahlungen sich nicht auseinanderhalten lassen (eine Bestellung, die auch andere Artikel enthält, Zahlungen in mehr als einer Währung oder Datensätze, die nicht übereinstimmen), wird für dich zurückgehalten, statt storniert zu werden, und es erfolgt keine automatische Erstattung. Kläre sie in WooCommerce.
- **Eine Zahlung, die nach der Stornierung eingeht, wird nicht verrechnet** und öffnet die Buchung nicht wieder. Du siehst bei der Buchung eine Warnung mit **Diese Zahlung erstatten** und **Buchung wieder öffnen**, und der Kunde erhält eine E-Mail, dass die Zahlung geprüft wird.

### Separat bezahlt

Eine Buchung, deren Restbetrag online bezahlt wird, wird separat bezahlt:

- Sie kann nicht in einen Warenkorb gelegt werden, der andere Artikel enthält, und es kann nichts anderes daneben hinzugefügt werden. Der Kunde sieht: „Diese Buchung wird separat bezahlt. Schließe zuerst die anderen Artikel in deinem Warenkorb ab oder entferne sie und füge diese Buchung dann erneut hinzu.“
- **Gutscheine können damit vorerst nicht verwendet werden:** „Gutscheine können nicht für eine Buchung verwendet werden, deren Rest online bis zu einer Frist bezahlt wird.“

### E-Mails

Zu diesem Ablauf gehören vier Kunden-E-Mails. Jede hat unter **MHM Rentiva > Einstellungen > Benachrichtigungs-Templates** einen eigenen Schalter **Aktiviert** (ihr Text wird dort nicht bearbeitet): **Erinnerung an die Restzahlung (Kunde)**, **Storniert: Restzahlung nicht eingegangen (Kunde)**, **Buchung geändert: Restzahlung (Kunde)** und **Zahlung nach Stornierung eingegangen (Kunde)**. Die E-Mail mit dem Zahlungslink, **Link zur Restzahlung (Kunde)**, wird gesendet, wenn du auf **Zahlungslink senden** klickst. Siehe [Benachrichtigungs-Templates](./notification-templates.md).

:::info MHM Rentiva Pro
Mit MHM Rentiva Pro 6.7.0 zieht das Fahrzeug eines Anbieters den Restbetrag immer online ein, unabhängig von dieser Einstellung. Auf den Seiten zu Anbietern erfährst du, was Anbieter und ihre Kunden sehen.
:::

---

## 🤝 Zahlung bei Abholung: keine Zahlung auf der Website {#pay-at-pickup}

Seit 6.9.0. Wenn du den gesamten Betrag bei der Übergabe des Fahrzeugs entgegennimmst, wähle **Zahlung bei Abholung**. Die Website verlangt dann weder Karte noch Überweisung noch Anzahlung. Der Besucher sendet eine **Mietanfrage**, du gibst sie frei oder lehnst sie ab, und die Buchung ist mit deiner Freigabe verbindlich. Die Einstellung ist standardmäßig ausgeschaltet.

:::warning Vor dem Einschalten
- **Wenn du MHM Rentiva Pro verwendest, aktualisiere zuerst Pro auf die neueste Version** und schalte die Einstellung erst danach ein. Eine ältere Pro-Version zählt unbezahlte Anfragen als Umsatz.
- Sieh dir den Umsatz in den **eigenen Berichten von MHM Rentiva** an. WooCommerce Analytics zählt auch Anfragen, die noch nicht bezahlt sind.
:::

### Einschalten

1. Öffne **MHM Rentiva > Einstellungen > Tab „Zahlung“** und stelle **Zahlungsart für Mieten** auf **Zahlung bei Abholung**.
2. Lege **Zeit zur Freigabe einer Anfrage (Stunden)** fest: standardmäßig 24, möglich sind 1 bis 720. Eine Anfrage, die du in dieser Zeit nicht freigibst, wird storniert, das Fahrzeug kann wieder gemietet werden und der Kunde erhält eine E-Mail. Liegt die Abholung früher, endet die Zeit mit der Abholung.
3. Speichere. Meldet der Bildschirm, dass deine Kassenseite fehlt, klicke auf **Kassenseite erstellen**. Meldet er, dass die Seite nicht veröffentlicht ist, öffne sie mit **Seite bearbeiten** und veröffentliche sie. Ohne diese Seite können Besucher keine Anfrage senden.

Eine zweite Warnung erscheint, wenn eine der drei Kunden-E-Mails einer Anfrage ausgeschaltet ist, weil Kunden dann nichts von dir hören.

![Zahlung bei Abholung in den Zahlungseinstellungen](/img/docs/screens/pickup-settings-de.webp)

*Einstellungen > Tab „Zahlung“ mit „Zahlung bei Abholung“*

Solange die Einstellung aktiv ist, werden die Anzahlungssätze einzelner Fahrzeuge, die Einstellung **Restzahlung** und der **Hinweis zur Vorauszahlung** für deine eigenen Fahrzeuge nicht verwendet. Nichts wird gelöscht: Sie gelten wieder, sobald du eine andere Zahlungsart wählst.

### Wofür sie gilt

Sie gilt für Mieten **deiner eigenen Fahrzeuge**. Folgendes wird wie bisher bezahlt, egal was du hier wählst:

- Fahrzeuge von Anbietern (Pro),
- Transfers,
- andere Produkte deines Shops.

Sie können nicht mit einer Mietanfrage im selben Warenkorb liegen. Der Kunde wird gebeten, die Anfrage zuerst zu senden oder zu entfernen.

### Was der Besucher sieht

- **Kassenseite:** das Fahrzeug, die Daten und der Preis, die Angaben des Kunden und anstelle der Zahlungsmethoden das Feld **Zahlung bei Abholung**. **Jetzt fällig** ist 0, der gesamte Betrag ist **Fällig bei Abholung**. Auf der Schaltfläche steht **Mietanfrage senden**.
- **Danke-Seite:** „Wir haben deine Anfrage erhalten“ mit der Anfragenummer, den Daten und dem Zeitpunkt, bis zu dem du antwortest.
- **Mein Konto:** Die Buchung ist **Ausstehend**, unter dem Betrag steht **Fällig bei Abholung**. Es gibt keine Schaltfläche zum Bezahlen.
- **Mehrere Fahrzeuge** können in einer Anfrage stehen. Jedes ist eine eigene Buchung: Du gibst jedes einzeln frei, lehnst es einzeln ab und markierst seine Zahlung einzeln.

![Kasse einer Mietanfrage](/img/docs/screens/pickup-checkout-de.webp)

*Kassenseite: Die Anfrage wird ohne Zahlung gesendet*

### Eine Anfrage beantworten

Eine Anfrage steht in der Buchungsliste als **Ausstehend**, unter dem Status steht der letzte Zeitpunkt für deine Antwort. Nutze **Freigeben** oder **Ablehnen** in der Zeile oder **Anfrage freigeben** und **Anfrage ablehnen** im Feld **Zahlungsverwaltung** der Buchung.

- **Freigeben** bestätigt die Buchung. Sind die Daten inzwischen vergeben, wird die Freigabe mit Begründung verweigert: Verschiebe die Buchung zuerst auf andere Daten oder ein anderes Fahrzeug.
- **Ablehnen** storniert die Buchung. Das Fahrzeug kann wieder gemietet werden.
- **Keine rechtzeitige Antwort:** Die Anfrage wird automatisch storniert. Das funktioniert auch, wenn die automatische Stornierung ausgeschaltet ist.

Der Kunde erhält in jedem dieser Fälle eine E-Mail. Die Texte findest du unter [Benachrichtigungs-Templates](./notification-templates.md).

![Feld „Zahlungsverwaltung“ einer Anfrage](/img/docs/screens/pickup-box-de.webp)

*Bearbeitungsbildschirm der Buchung: Die Anfrage wartet auf deine Antwort*

### Die Zahlung markieren

Nimm den Betrag bei der Übergabe des Fahrzeugs entgegen und klicke dann im Feld **Zahlungsverwaltung** auf **Zahlung als erhalten markieren**. Ab dann zählt die Buchung zum Umsatz.

- Eine freigegebene Buchung wird **nicht storniert, weil sie unbezahlt ist**. Ist die Abholzeit vorbei, steht in der Liste und im Feld **Zahlung nicht markiert**, bis du sie markierst.
- **Versehentlich markiert?** Klicke auf **Zahlungsmarkierung zurücknehmen**. Der Status der Buchung ändert sich nicht und sie zählt nicht mehr zum Umsatz. Das geht, solange keine Erstattung erfasst ist.
- Der Preis einer bezahlten Buchung kann nicht geändert werden. Nimm zuerst die Markierung zurück.
- **Eine Erstattung gibst du von Hand.** Du erfasst sie in der Buchung; es fließt kein Geld automatisch, weil die Website keines eingenommen hat.

### Schutz vor falschen Anfragen

Eine Anfrage zu senden kostet nichts und hält das Fahrzeug, bis du antwortest. Deshalb gibt es eine Grenze für unbeantwortete Anfragen:

- 5 für dieselbe E-Mail-Adresse oder dasselbe Konto, 10 für dieselbe Internetadresse,
- 10 Fahrzeuge in einer Anfrage.

Anfragen, die in den letzten 7 Tagen ohne Antwort abgelaufen sind, zählen mit. Wurden in den letzten 7 Tagen Anfragen wegen der Grenze abgewiesen, steht ihre Anzahl unter der Einstellung.

Das bremst Missbrauch, ist aber kein vollständiger Schutz. Für mehr Schutz schalte die Gastbestellung unter **WooCommerce > Einstellungen > Konten & Datenschutz** aus.

:::note Websites hinter einem Proxy oder CDN
Liegt deine Website hinter einem Proxy wie Cloudflare, können alle Besucher scheinbar von dessen Adresse kommen. Auch ein Hotel- oder Büronetz teilt sich eine Adresse. Entwickler können die vertrauenswürdigen Proxy-Header mit dem Filter `mhmrentiva_trusted_proxy_ip_headers` angeben und die Grenzen mit `mhmrentiva_pickup_request_limits` ändern; 0 schaltet eine Grenze aus.
:::

### Bevor du zu einer älteren Version zurückkehrst

MHM Rentiva 6.8.x kennt keine Anfragen: Es würde sie als Umsatz zählen und könnte die unbezahlten stornieren. Wähle vor der Rückkehr eine andere Zahlungsart, speichere, beantworte die wartenden Anfragen und markiere die erhaltenen Zahlungen.

---

## 🧾 Hinweis zur Vorauszahlung im Checkout {#-prepayment-notice}

Seit 6.6.0 kannst du dem Kunden vor der Buchung den Betrag zeigen, den er als Vorauszahlung akzeptiert. Die Funktion ist standardmäßig ausgeschaltet; schalte sie ein und wähle Text oder Kontrollkästchen unter **Hinweis zur Vorauszahlung** in den [Buchungseinstellungen](./booking-settings.md#-prepayment-notice).

- Der Hinweis steht über der Schaltfläche, die die Buchung im Checkout bestätigt, und auf der Zahlungsseite einer Buchung, die später bezahlt wird. Der Betrag ist der jetzt fällige: bei einer Buchung mit Anzahlung die Anzahlung, sonst der volle Preis.
- Er wird nicht angezeigt, wenn der Kunde den Restbetrag bezahlt.
- Bei **Der Kunde setzt ein Häkchen** kann keine Buchung abgeschlossen werden, solange das Kästchen nicht angekreuzt ist.
- Jede Anzeige wird mit der Buchung gespeichert und erscheint in ihrem Feld **Dokumente** (siehe [Mietdokumente](../03-features-usage/rental-documents.md)). Entfernt dein Theme den Hinweis von der Seite, lautet der Eintrag „nicht überprüft“.
- Der Checkout bleibt bei einer Miete im Warenkorb auf der klassischen Seite, damit der Hinweis dort erscheint. Eine Zahlung, die direkt an die WooCommerce Store API gesendet wird, ohne die Seite, muss die Vorauszahlung in der Anfrage bestätigen, wenn der Kästchen-Modus aktiv ist.

---

## 🔎 Stornierte bezahlte Bestellungen und Erstattungsprüfung {#-cancelled-paid-orders-and-refund-review}

Wenn du in WooCommerce eine bezahlte Bestellung stornierst, wird die Buchung mit storniert, und wenn die Bestellung noch Geld enthält, das erstattet werden kann, kommt die Buchung zur **Erstattungsprüfung**. Seit 6.6.0.

- Du erhältst eine E-Mail, die Bestellung bekommt eine Notiz, und der Buchungsverlauf hält es fest. Die Prüfung ist dieselbe, die unter **Prüfung erforderlich** auf [Buchungen](../03-features-usage/bookings.md#cancellation-and-refund) beschrieben ist: die Bestellung erstatten (bei einer gemeinsamen Bestellung nur die Position dieser Buchung) oder die Prüfung mit **Keine Erstattung fällig** und einem Grund abschließen.
- Eine Prüfung, die du bereits mit „Keine Erstattung fällig“ abgeschlossen hast, wird nicht wieder geöffnet; stattdessen bekommt die Bestellung eine Notiz und das Protokoll eine Zeile.
- Wird die Bestellung wieder geöffnet, während die Prüfung offen ist, bleibt die Prüfung offen.
- **Stündliche Kontrolle.** Einmal pro Stunde sucht das Plugin nach stornierten Bestellungen, die noch bezahltes Geld enthalten, auch nach Bestellungen, die vor dieser Version storniert wurden. Den Status einer Buchung ändert es nie. Nach dem Update auf 6.6.0 gehen die ersten Kontrollen auch ältere stornierte Bestellungen durch, sodass du für jede davon eine E-Mail zur Prüfung erhalten kannst.
- **Hinweis.** Solange Buchungen warten, zeigen die Buchungsliste und das Dashboard einen dauerhaften Hinweis, zum Beispiel „1 Buchung wartet auf eine Erstattungsprüfung: Sie hält bezahltes Geld, über das du entscheiden musst“, mit einem Link zur gefilterten Liste.

### Eine Bestellung mit mehreren Buchungen oder Produkten

Seit 6.10.0 gilt: Stornierst du eine Buchung einer solchen Bestellung, **wird nur ihr eigener Anteil erstattet**, über die Zahlungsmethode der Bestellung. Die anderen Buchungen und Produkte bleiben unberührt. Lässt sich der Anteil nicht sicher berechnen, wird nichts von selbst erstattet: Die Buchung wartet in **Prüfung erforderlich**, und ihre Box **Erstattung** nennt, was zu tun ist. Die Schritte stehen unter [Buchungen](../03-features-usage/bookings.md#shared-orders).

### Eine gesendete Erstattung, die in der Bestellung fehlt {#refund-without-record}

Es kann vorkommen, dass die Zahlungsmethode eine Erstattung sendet, WooCommerce sie aber nicht in der Bestellung speichern kann. Seit 6.10.0 steht dann in der Box **Erstattung** der Buchung **Die Erstattung wurde gesendet, aber die Bestellung enthält keinen Eintrag dazu**, und MHM Rentiva startet für diese Bestellung keine weitere Erstattung.

**Erstatte sie nicht noch einmal.** Prüfe die Erstattung bei deiner Zahlungsmethode und trage sie dann von Hand in der WooCommerce-Bestellung ein.

---

## ⏱️ Zahlungsfrist und Zahlungsmethode

- **Die Zahlungsfrist wird ab dem Buchungszeitpunkt gerechnet** und mit der Buchung gespeichert. Die automatische Stornierung liest diesen gespeicherten Zeitpunkt. Ein Kunde, dessen Karte fehlschlägt und der dann zur Banküberweisung wechselt, erhält eine längere Frist, nie eine kürzere. Banküberweisungen nutzen das **Zahlungsfenster für Banküberweisung (Minuten)**, wenn du es festlegst (siehe [Buchungseinstellungen](./booking-settings.md)).
- **Eine Banküberweisung wartet nie länger als bis zur Abholung** (seit 6.10.0). Liegt die Abholung vor dem Ende des Zahlungsfensters, endet die Zeit mit der Abholung.
- **Die tatsächliche Zahlungsmethode wird angezeigt.** Das Feld **Zahlungsverwaltung** und die Buchungsliste zeigen die Zahlungsmethode der WooCommerce-Bestellung, zum Beispiel den Titel deines Überweisungs-Gateways, statt eines allgemeinen „Online“.
- **Der WooCommerce-Bestellbildschirm** listet die internen Schlüssel von MHM Rentiva nicht mehr unter den benutzerdefinierten Feldern auf; ein Link **Buchung: #N** führt dich zur Buchung.

:::note Update von einer früheren Version
Buchungen, die vor dem Update eröffnet wurden, werden nach dem Update einmalig einige Minuten früher als erwartet storniert, weil die Frist jetzt ab dem Buchungszeitpunkt gerechnet wird.
:::

---

## 🔄 Preisänderungen und wiederholte Zahlungen {#price-changes-and-retries}

Seit 6.7.0:

- **Ein offener Warenkorb folgt dem aktuellen Preis.** Änderst du den [Preiskalender](../03-features-usage/pricing-calendar.md), während eine Miete im Warenkorb wartet, übernimmt der Warenkorb den neuen Preis. Hat sich die Summe geändert oder ist keine Anzahlung mehr möglich, wird die Bestellung einmal mit „Der Preis deiner Miete hat sich geändert. Bitte prüfe die neue Summe.“ abgelehnt, und der Kunde sieht die neue Summe vor dem Bezahlen. Ein Fahrzeug, dessen Preis nicht berechnet werden kann, wird beim Namen genannt.
- **Die Grenzen für Miettage gelten auch im Warenkorb und im Checkout.** Erhöhst du das Minimum, nachdem eine Miete hinzugefügt wurde, wird ihre Zeile mit einer Meldung aus dem Warenkorb entfernt. Eine bezahlte Bestellung wird nie abgelehnt, Transfers sind ausgenommen.
- **Nach einer abgelehnten Zahlung** kann der Kunde es mit derselben Anzahlung erneut versuchen oder zwischen **Anzahlung** und **Vollständige Zahlung** wechseln. Die neue Bestellung erhält eine eigene Buchung. Die unbezahlte erste Buchung wird storniert, ihr Verlauf nennt die Nummer der neuen Bestellung, und der Kunde bekommt keine Storno-E-Mail.
- **Eine Anzahlung wird nicht mehr angenommen,** wenn bis zur Fälligkeit des Restbetrags weniger als eine Stunde bleibt, auch nicht auf der Zahlungsseite der Bestellung. Der Kunde zahlt dann den vollen Betrag.
- **Die Bestellschaltfläche wartet,** nachdem der Kunde zwischen Anzahlung und vollständiger Zahlung gewechselt hat, bis die neue Summe auf der Seite steht. In einem Warenkorb mit anderen Produkten bleibt **Anzahlung** ausgewählt.
- **Eine vollständig bezahlte Miete** wird ohne übrig gebliebene Anzahlung erfasst, in der Buchungsansicht und im Mietvertrag.
- **Schlägt eine Bestellung fehl oder wird sie zurückgestellt,** behält eine laufende Miete ihren Status, eine stornierte Buchung bleibt storniert und eine von dir von Hand erfasste Zahlung bleibt erhalten. Die Bestellung erhält eine Notiz.

---

## 🔁 Wissenswerte Details zur Zahlung

- **Eine abgelehnte Karte storniert die Buchung nicht.** Die Buchung wartet auf die Zahlung, und der Kunde kann über den WooCommerce-Link **Bezahlen** erneut bezahlen. Sie wird nur dann automatisch storniert, wenn innerhalb der **Zahlungsfrist (Minuten)** keine Zahlung eingeht (siehe [Buchungseinstellungen](./booking-settings.md)).
- **Ein für eine Anzahlung zu spät gebuchter Transfer** (Pro): Wird der Restbetrag des Fahrzeugs online bezahlt, wird ein Transfer, dessen Beginn näher liegt als die Stunden für die kostenlose Stornierung plus 24 Stunden, wie eine Miete vollständig bezahlt. Das gilt auch für das Fahrzeug eines Anbieters, das den Restbetrag immer online einzieht.
- **Das Verschieben einer Buchung auf ein anderes Fahrzeug**, während die Zahlung ihrer Anzahlung noch läuft (zum Beispiel eine Banküberweisung in Wartestellung), behält die Zahlungsbedingungen der Buchung bei, und der Restbetrag geht nicht verloren. Ein Wechsel zwischen deinen eigenen Fahrzeugen und Fahrzeugen von Anbietern wartet, bis die Zahlung abgeschlossen oder ihre Bestellung storniert ist.
- **Eine Bestellung für die Restzahlung gleicht den Saldo nur mit neuem Geld aus.** Eine Zahlung über den aktuellen Link der Buchung über den vollen fälligen Betrag schließt den Saldo. Ein veralteter Link oder eine Bestellung, die nach einer früheren Zahlung erneut bezahlt wird, lässt den Saldo unverändert und versieht die Buchung mit einer Warnung, bis du auf **Ich habe es geprüft** klickst.
- **Shops, die Preise ohne Steuern eingeben:** Wird eine Buchung nach Bezahlung ihrer Anzahlung neu bepreist, berücksichtigt der Restbetrag die Steuer der Anzahlung, und Erstattungen werden ohne ihre Steuer gezählt, wenn MHM Rentiva berechnet, wie viel Geld einbehalten wurde.
- **Ein Transfer im Warenkorb** zeigt seine Route und die Abholzeit, aber kein Rückgabedatum.
- **Die Danke-Seite einer stornierten oder erstatteten Miete** gibt nicht mehr an, dass die Buchung eingegangen ist, und zeigt keine Bankdaten zur Bezahlung mehr an.

---

## 🛠️ Unterstützte Zahlungsmethoden

Alle WooCommerce-kompatiblen Plugins funktionieren mit MHM Rentiva. Die am häufigsten verwendeten:
- **Global:** Stripe, PayPal, Square.
- **Lokal (Türkei):** iyzico, PayTR, Param.

---

![Einstellungen > Tab „Zahlungseinstellungen“](/img/docs/screens/settings-payment.webp)

*MHM Rentiva > Einstellungen > Tab „Zahlung“ — Bildschirm für Anzahlung und weitere Einstellungen*

---

---

### Zusammenfassung des Abschnitts
- **WooCommerce ist erforderlich** für Zahlungen im Frontend.
- Mieten verwenden die klassischen Warenkorb- und Zahlungsseiten; **Nachnahme** wird für Mieten nicht angeboten.
- Mit der Funktion **Anzahlung** kannst du Vorauszahlungen einziehen.
- Für manuell erstellte Buchungen steht die Unterstützung für **Offline**-Zahlungen zur Verfügung.
- Mit **Zahlung bei Abholung** nimmst du Mietanfragen ohne Zahlung auf der Website an.
- Mit der Einstellung **Restzahlung** kannst du den Rest einer Anzahlung online einziehen, bevor die kostenlose Stornierung endet.

### Änderungsprotokoll
| Datum | Version | Hinweis |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | Buchung auf einer Seite; eine stornierte Buchung erstattet ihren eigenen Anteil an einer gemeinsamen Bestellung; Erstattungen ohne Eintrag; Bankdaten in der E-Mail und unter Mein Konto; die Überweisungsfrist endet mit der Abholung. |
| 29.12.2026 | 6.9.0 | **Zahlung bei Abholung**: Mietanfragen ohne Zahlung auf der Website. |
| 27.12.2026 | 6.8.0 | Mehrere Buchungen oder Produkte in einer Bestellung: eine Stornierung erstattet die Bestellung nie; erstatte die Position der Buchung. |
| 23.12.2026 | 6.7.0 | Preisänderungen im offenen Warenkorb, Grenzen für Miettage im Checkout, Wiederholen einer abgelehnten Zahlung, späte Anzahlungen und fehlgeschlagene oder zurückgestellte Bestellungen. |
| 14.12.2026 | 6.6.0 | Hinweis zur Vorauszahlung, Erstattungsprüfung stornierter bezahlter Bestellungen, stündliche Kontrolle und Hinweis, Zahlungsfrist ab dem Buchungszeitpunkt, tatsächliche Zahlungsmethode und aufgeräumterer WooCommerce-Bestellbildschirm. |
| 03.12.2026 | 6.5.2 | Zahlungsfrist auf der Überweisungskarte und in der Buchungs-E-Mail; Größenlimit für Belege. |
| 02.12.2026 | 6.5.1 | Bei einem gemischten Warenkorb nutzen die Zahlungsoptionen die Akzentfarbe der Anzahlungskarte. |
| 01.12.2026 | 6.5.0 | Einstellung für die Restzahlung (bei der Abholung oder online), Ablauf bei Fristende, Regel zur separaten Bezahlung, abgelehnte Karte, Fahrzeugwechsel und Hinweise zur Steuer hinzugefügt. |
| 18.11.2026 | 6.4.0 | Einstellung für die klassische Warenkorb-Seite, Beschriftungen der Zahlungsseite, Regel zur Nachnahme, Kontoangebot für Gäste und Karte für die Banküberweisung hinzugefügt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 18.03.2026 | 4.21.2 | Inhalt auf das Hybridmodell aktualisiert. |
| 26.02.2026 | 4.21.0 | Erste Version erstellt. |

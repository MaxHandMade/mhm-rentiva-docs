---
id: payment-troubleshooting
title: "Fehlerbehebung bei Zahlungen und Finanzen"
sidebar_label: "Zahlungsprobleme"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Zweck
Ein technischer Leitfaden zur Diagnose und Behebung von Abweichungen zwischen Zahlungsprozessen (WooCommerce, iyzico, Stripe usw.) und dem Finanz-Ledger.
:::

# 💳 Fehlerbehebung bei Zahlungen und Finanzen

Zahlungsfehler entstehen in der Regel durch API-Verbindungen, Status-Zuordnungen oder Datenbanksperren.

---

## 🛑 1. Häufige Fehlercodes und Lösungen

### HTTP 400 / 401 (Bad Request / Unauthorized)
- **Grund:** API-Schlüssel (Public/Private Key) falsch eingegeben oder Test-/Live-Modus stimmt nicht überein.
- **Lösung:** Prüfe die Schlüssel und den „Betriebsmodus“ im Tab MHM Rentiva > Zahlungseinstellungen.

### HTTP 403 (Zugriff verweigert)
- **Grund:** Die IP-Adressen des Zahlungsanbieters werden möglicherweise von der Server-Firewall (WAF/Cloudflare) blockiert.
- **Lösung:** Setze die IP-Bereiche des Zahlungsanbieters (z. B. iyzico, Stripe) auf die Whitelist.

### HTTP 500 (Serverfehler)
- **Grund:** Ein PHP-Fehler oder ein Datenbankkonflikt während des Callback-Prozesses.
- **Lösung:** Prüfe die Datei `wp-content/debug.log` und debugge Fehler in der Methode `WooCommerceBridge::handle_webhook()`.

---

## 🔄 2. Probleme bei der Status-Zuordnung

### Zahlung „Abgeschlossen“, aber Buchung noch „Ausstehend“?
- **Prüfen:** Stelle sicher, dass der WooCommerce-Bestellstatus `processing` oder `completed` ist.
- **Technisches Detail:** MHM Rentiva lauscht auf die WooCommerce-Status-Hooks (`woocommerce_order_status_changed`). Wenn die automatische Auslösung nicht erfolgt, liegt möglicherweise ein Plugin-Konflikt vor.
- **Lösung:** Aktualisiere die Bestellung manuell und teste, ob sich der MHM Rentiva-Status synchronisiert.

---

## 📖 3. Inkonsistenzen im Ledger

### Versuche doppelter Ausgaben (Double-Spending)
- **Situation:** Eine Auszahlungsanfrage erscheint als genehmigt, aber das Guthaben wurde nicht verringert.
- **Grund:** `AtomicPayoutService` ist möglicherweise an einer Transaktionssperre hängen geblieben.
- **Lösung:** Prüfe per SQL, ob in der Tabelle `mhmrentiva_ledger` ein Datensatz mit der entsprechenden `UUID` existiert.

### Provisionsgutschrift wurde nicht erstellt?
- **Grund:** Die Provisions-Engine (`CommissionEngine`) verarbeitet nur Buchungen im Status `completed` (Fahrt beendet).
- **Lösung:** Prüfe, ob die Buchung tatsächlich beendet ist und ihr Status `completed` lautet.

---

## 🛠️ 4. Test der API-Verbindung (Idempotenz)

Bei allen API-Aufrufen wird ein `idempotency`-Schlüssel verwendet:
- **Diagnose:** Es wird verhindert, dass dieselbe Zahlungsanfrage mehrfach gesendet wird.
- **Lösung:** Wenn du einen Callback-Fehler erhältst, suche den Wert `transaction_id` des Zahlungsanbieters in `AdvancedLogger` und prüfe, ob ein doppelter Eintrag vorhanden ist.

## 🙋 5. Warenkorb, Zahlungsseite und Gäste: Häufige Fragen

### Warum sieht mein Warenkorb oder meine Zahlungsseite „klassisch“ aus, obwohl ich den Warenkorb-/Kasse-Block verwende?
Solange sich eine Miete im Warenkorb befindet, zeigt MHM Rentiva den klassischen Warenkorb von WooCommerce und die klassische Zahlungsseite an, damit die Buchungsschritte, die Anzahlung und der Restbetrag erscheinen. Ein Warenkorb, der nur Shop-Produkte enthält, behält den Warenkorb-Block. Um den Warenkorb-Block beizubehalten, deaktiviere **Klassische Warenkorb-Seite** unter MHM Rentiva > Einstellungen > Tab „Zahlung“; siehe [Zahlungseinstellungen](../02-core-configuration/payments.md).

### Warum gibt es bei einer Miete keine „Nachnahme“?
Sie wird bei einer Buchung nie angeboten: Eine an der Haustür gezahlte Anzahlung ist keine Anzahlung, und der Restbetrag wird ohnehin bei der Abholung bezahlt. Reine Shop-Bestellungen behalten sie. Wenn Nachnahme deine einzige aktivierte Zahlungsart ist, aktiviere Karte oder Banküberweisung unter WooCommerce > Einstellungen > Zahlungen. Falls sie dennoch ausgewählt wird (zum Beispiel im Kasse-Block, wenn die Einstellung für den klassischen Warenkorb deaktiviert ist), wird sie zwar angezeigt, bei Auswahl aber abgelehnt mit „Nachnahme ist für eine Buchung nicht verfügbar. Bitte wähle eine andere Zahlungsart.“

### Warum gibt es im Warenkorb zwei Zeilen für dasselbe Fahrzeug, oder warum hat sich eine Zeile geändert?
Wird dasselbe Fahrzeug erneut für sich überschneidende Daten gewählt (zum Beispiel nach Verwendung des Zurück-Buttons im Browser), ersetzt dies die frühere Zeile, und der Kunde erhält den Hinweis „Dein Warenkorb enthielt bereits ... Er enthält jetzt deine neueste Auswahl“. Der Betrag wird nicht verdoppelt. Ein anderes Fahrzeug oder direkt aufeinanderfolgende Daten bleiben getrennte Zeilen. Enthält ein Warenkorb dennoch dasselbe Fahrzeug zweimal für sich überschneidende Daten, meldet die Zahlungsseite „Dein Warenkorb enthält ... mehrmals für sich überschneidende Daten. Entferne die zusätzliche Zeile, um fortzufahren.“, und der Kunde entfernt die zusätzliche Zeile.

### Ein Kunde sagt, das Fahrzeug sei bei der Zahlung nicht mehr verfügbar gewesen.
Ein anderer Kunde hat diese Daten zuerst gebucht. Der Kunde sieht eine Meldung, dass das Fahrzeug für die Daten nicht mehr verfügbar ist, und auf der Warenkorb-Seite wird die Zeile mit dieser Begründung entfernt. Er kann andere Daten oder ein anderes Fahrzeug wählen.

### Auf einem Button steht „Verstanden, nicht mehr anzeigen“. Was bewirkt er?
Er blendet den Hinweis zu blockbasierten Warenkorb- oder Zahlungsseiten nur für dich aus; andere Administratoren sehen ihn weiterhin. Der Hinweis erscheint nur auf MHM Rentiva-Seiten und auf der Plugins-Seite.

### Der Kunde ist ein Gast. Wie sieht er seine Reservierung?
Auf der Zahlungsseite sieht ein Gast das WooCommerce-Feld **Ein Konto erstellen?**, solange sich eine Miete im Warenkorb befindet. Erstellt er ein Konto, erscheint die Buchung unter **Mein Konto**. Ohne Konto gibt es für ihn keine Seite „Mein Konto“; die Dankeseite und die E-Mails enthalten die Buchungsdetails.

## 🙋 6. Restzahlung online: Häufige Fragen {#remaining-payment-faq}

Diese Fragen gelten, wenn **Restzahlung** auf **Online, bis zum Ende des Zeitraums für die kostenlose Stornierung** eingestellt ist. Siehe [Restzahlung](../02-core-configuration/payments.md#remaining-payment).

### Warum wurde eine Buchung ohne Erstattung storniert?
Der Kunde hat den Restbetrag nicht bis zur Frist bezahlt (Abholung minus **Stornierungsfrist (Stunden)**). Was bereits bezahlt wurde, wird einbehalten, und der Kunde hat die Stornierungs-E-Mail erhalten. Der Buchungsverlauf nennt den Grund. Wenn du eine solche Buchung selbst stornieren möchtest, nachdem die Frist des Kunden abgelaufen ist, verwende **Ohne Erstattung stornieren** im Feld **Zahlungsverwaltung**.

### Die Frist ist abgelaufen und die Buchung wurde nicht storniert.
MHM Rentiva storniert nicht von selbst, wenn eine Banküberweisung für den Restbetrag in WooCommerce **In Wartestellung** ist (bestätige sie oder verwende **Ohne Erstattung stornieren**), wenn die Buchung ohne Anfrage des Kunden geändert wurde (der Kunde hat nach der E-Mail mindestens 24 Stunden Zeit) oder wenn ihre Zahlungen nicht auseinandergehalten werden können (eine Bestellung, die mit anderen Artikeln geteilt wird, mehr als eine Währung oder widersprüchliche Datensätze). Ein Hinweis in der Buchungsliste und im Dashboard zählt diese Buchungen und verlinkt darauf.

### Der Kunde hat bezahlt, nachdem die Buchung storniert wurde.
Die Zahlung wird nicht verbucht und die Buchung wird nicht wieder geöffnet. Eine Warnung in der Buchung bietet **Diese Zahlung erstatten** oder **Buchung wieder öffnen** an (falls die Daten noch frei sind). Der Kunde erhält die Information, dass die Zahlung geprüft wird.

### Die Anzahlungsoption wird für eine Buchung nicht angeboten.
Bei Online-Restzahlung wird eine Anzahlung nur angeboten, wenn die Abholung weiter entfernt ist als die Stunden der kostenlosen Stornierung plus 24 Stunden. Liegt sie näher, zahlt der Kunde den vollen Betrag.

### Ein Kunde kann zu einer Buchung keinen weiteren Artikel hinzufügen oder keinen Gutschein verwenden.
Eine Buchung, deren Restbetrag online bezahlt wird, wird separat bezahlt, und Gutscheine können damit vorerst nicht verwendet werden. Der Kunde schließt sie zuerst ab und kauft dann weiter ein.

### Zahlung als erhalten markieren, Restbetrag verarbeiten oder das Hochladen des Belegs fehlt.
Diese werden bei einer Buchung, deren Restbetrag online bezahlt wird, nicht angeboten, da jede Zahlung über eine WooCommerce-Bestellung läuft. Verwende **Zahlungslink senden**, um den Rest einzuziehen.

### Eine Karte wurde abgelehnt. Wird die Buchung storniert?
Nein. Die Buchung wartet auf die Zahlung, und der Kunde kann über den WooCommerce-Link **Bezahlen** erneut zahlen. Sie wird nur dann automatisch storniert, wenn innerhalb der **Zahlungsfrist (Minuten)** keine Zahlung eingeht.

## 🙋 6. Restzahlung online: Häufige Fragen

Diese Fragen gelten, wenn **Restzahlung** auf **Online, bis zum Ende des Zeitraums für die kostenlose Stornierung** eingestellt ist. Siehe [Restzahlung](../02-core-configuration/payments.md#remaining-payment).

### Warum wurde eine Buchung ohne Erstattung storniert?
Der Kunde hat den Restbetrag nicht bis zur Frist bezahlt (Abholung minus **Stornierungsfrist (Stunden)**). Was bereits bezahlt wurde, wird einbehalten, und der Kunde hat die Stornierungs-E-Mail erhalten. Der Buchungsverlauf nennt den Grund. Wenn du eine solche Buchung selbst stornieren möchtest, nachdem die Frist des Kunden abgelaufen ist, verwende **Ohne Erstattung stornieren** im Feld **Zahlungsverwaltung**.

### Die Frist ist abgelaufen und die Buchung wurde nicht storniert.
MHM Rentiva storniert nicht von selbst, wenn eine Banküberweisung für den Restbetrag in WooCommerce **In Wartestellung** ist (bestätige sie oder verwende **Ohne Erstattung stornieren**), wenn die Buchung ohne Anfrage des Kunden geändert wurde (der Kunde hat nach der E-Mail mindestens 24 Stunden Zeit) oder wenn ihre Zahlungen nicht auseinandergehalten werden können (eine Bestellung, die mit anderen Artikeln geteilt wird, mehr als eine Währung oder widersprüchliche Datensätze). Ein Hinweis in der Buchungsliste und im Dashboard zählt diese Buchungen und verlinkt darauf.

### Der Kunde hat bezahlt, nachdem die Buchung storniert wurde.
Die Zahlung wird nicht verbucht und die Buchung wird nicht wieder geöffnet. Eine Warnung in der Buchung bietet **Diese Zahlung erstatten** oder **Buchung wieder öffnen** an (falls die Daten noch frei sind). Der Kunde erhält die Information, dass die Zahlung geprüft wird.

### Die Anzahlungsoption wird für eine Buchung nicht angeboten.
Bei Online-Restzahlung wird eine Anzahlung nur angeboten, wenn die Abholung weiter entfernt ist als die Stunden der kostenlosen Stornierung plus 24 Stunden. Liegt sie näher, zahlt der Kunde den vollen Betrag.

### Ein Kunde kann zu einer Buchung keinen weiteren Artikel hinzufügen oder keinen Gutschein verwenden.
Eine Buchung, deren Restbetrag online bezahlt wird, wird separat bezahlt, und Gutscheine können damit vorerst nicht verwendet werden. Der Kunde schließt sie zuerst ab und kauft dann weiter ein.

### Zahlung als erhalten markieren, Restbetrag verarbeiten oder das Hochladen des Belegs fehlt.
Diese werden bei einer Buchung, deren Restbetrag online bezahlt wird, nicht angeboten, da jede Zahlung über eine WooCommerce-Bestellung läuft. Verwende **Zahlungslink senden**, um den Rest einzuziehen.

### Eine Karte wurde abgelehnt. Wird die Buchung storniert?
Nein. Die Buchung wartet auf die Zahlung, und der Kunde kann über den WooCommerce-Link **Bezahlen** erneut zahlen. Sie wird nur dann automatisch storniert, wenn innerhalb der **Zahlungsfrist (Minuten)** keine Zahlung eingeht.

## Checkliste
1. Gültigkeit der API-Schlüssel (Test vs. Live).
2. Blockaden durch die Firewall (WAF).
3. Korrektheit der Webhook-/Callback-URL.
4. Synchronisierung des WooCommerce-Status.
5. Für Mieten ist eine andere Zahlungsart als Nachnahme aktiviert.

## Änderungsprotokoll
| Datum | Version | Hinweis |
|---|---|---|
| 01.12.2026 | 6.5.0 | Fragen zur Restzahlung hinzugefügt. |
| 01.12.2026 | 6.5.0 | Fragen zur Restzahlung hinzugefügt. |
| 18.11.2026 | 6.4.0 | Fragen zu Warenkorb, Zahlungsseite und Gästen hinzugefügt. |
| 23.04.2026 | 4.27.2 | Englische Übersetzung hinzugefügt. |
| 19.03.2026 | 4.21.2 | Details zu API-Fehlercodes, Status-Zuordnung und Ledger-Konsistenz hinzugefügt. |

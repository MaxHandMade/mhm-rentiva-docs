---
slug: rentiva-pro-v6.8.1-release
title: "MHM Rentiva Pro 6.8.1 — Eine vollständige Kontoanonymisierung, Statusnamen im Anbieter-Hauptbuch, der Kindersitz-Hinweis und Singular/Plural bei Berichtszahlen"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, privacy, reports]
date: 2026-12-15T12:30
---

6.8.1 macht die Kontoanonymisierung der automatischen Konto-Bereinigung vollständig und ehrlich, nimmt gesperrte oder ausgeschlossene Anbieter aus dieser Bereinigung heraus, benennt jeden Status im Anbieter-Hauptbuch, behält Backslashes im Kindersitz-Hinweis und verwendet in Berichtszahlen Singular und Plural. **Pro führt bei diesem Update keinen Datenbankschritt aus.** **Aktualisiere MHM Rentiva (Lite) zusammen damit auf 6.6.1:** Pro 6.8.1 benötigt MHM Rentiva 6.6.0 oder neuer. Lizenzierte Websites sehen unter MHM Rentiva Pro im Bildschirm „Plugins“ die Zeile „6.8.1 ist verfügbar“; lade die ZIP-Datei aus deinem wpalemi.com-Konto herunter und lade sie hoch.

<!--truncate-->

## Kontoanonymisierung

- **Ehrliches Ergebnis.** Die Bereinigung markiert ein Konto nicht mehr als anonymisiert, wenn WordPress die Aktualisierung abgelehnt hat. Sie protokolliert „User anonymization failed“ und versucht es bei der nächsten Bereinigung erneut.
- **Vollständig.** Das Anonymisieren ersetzt Benutzernamen (`anonymous_<id>`), E-Mail-Adresse (`anonymous_<id>@anonymized.invalid`) und Anzeigenamen („Anonymous User“). Es leert das Profil (Vor- und Nachname, Spitzname, Beschreibung, Website), Telefon und Adresse von MHM Rentiva, WooCommerce-Rechnungs- und Lieferfelder und gespeicherte Zahlungskarten, Anwendungspasswörter, Sitzungen und den dauerhaften Warenkorb und ändert das Passwort. An die alte Adresse geht keine Nachricht „Deine E-Mail-Adresse wurde geändert“, und die Wahl „Keine E-Mails senden“ bleibt erhalten.
- **Multisite.** Nur ein Konto, das ausschließlich zu dieser Website gehört und kein Super-Admin ist, wird anonymisiert.
- **Behaltene Konten werden protokolliert.** Ein aus gesetzlichen Gründen behaltenes Konto erscheint auf der Standard-Protokollstufe („User retained…“, einmal pro Tag und Benutzer).
- **Anbieter bleiben.** Ein gesperrtes oder ausgeschlossenes Anbieterkonto, auch wenn seine Rolle wieder Kunde ist, wird von der Bereinigung weder gelöscht noch anonymisiert; der Anbieterdatensatz unterliegt der gesetzlichen Aufbewahrung.

Siehe [Datenschutz und personenbezogene Daten](/docs/features-usage/privacy-personal-data).

## Anbieter, Zusatzleistungen und Berichte

- **Anbieter-Hauptbuch.** Jeder Status erscheint mit übersetztem Namen und Farbton; ein gehaltener Eintrag heißt **In Wartestellung**.
- **Kindersitz-Hinweis.** Der Hinweis einer Zusatzleistung behält Backslashes beim Speichern.
- **Berichtszahlen.** Zahlen vor einem Substantiv (Tage, Buchungen, Fahrzeuge) und die Meldung zur Mindestlänge im Anbieterbericht nutzen in allen mitgelieferten Sprachen Singular und Plural.
- **Spanisch.** „Transfer“ (der Fahrzeug-Transferservice) heißt jetzt „Traslado“; die Formulierung zur Banküberweisung bleibt unverändert.

---

**Wo du es bekommst.** MHM Rentiva Pro ist in deinem [wpalemi.com](https://wpalemi.com)-Konto erhältlich. Das vorherige Update steht in den [Versionshinweisen zu Pro 6.8.0](/blog/rentiva-pro-v6.8.0-release).

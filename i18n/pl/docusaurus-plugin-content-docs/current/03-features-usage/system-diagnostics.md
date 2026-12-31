---
id: system-diagnostics-usage
title: "Kondycja systemu i test ustawień"
sidebar_label: "Kondycja systemu"
sidebar_position: 18
slug: /features-usage/system-diagnostics
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Kondycja systemu i test ustawień pozwalają sprawdzić, czy wszystkie komponenty wtyczki (bramki płatności, e-mail, zadania cron, flota pojazdów) działają prawidłowo. Dostęp do nich uzyskasz w zakładce **MHM Rentiva > Ustawienia > Settings Test**.

Zalecamy okresowe uruchamianie tych testów, aby Twoja firma działała bez zakłóceń.

---

## Testy według kategorii

System diagnostyczny skanuje Twoją firmę w następujących obszarach:

- **Dostarczanie e-maili:** Sprawdza, czy powiadomienia docierają do klientów.
- **Uprawnienia zapisu do katalogów:** Sprawdza uprawnienia folderów na zdjęcia pojazdów i wygenerowane raporty.
- **Linki do kluczowych stron:** Weryfikuje, czy strony wyszukiwania, rezerwacji i płatności są aktywne.
- **Stan WP Cron:** Monitoruje, czy zaplanowane zadania (przypomnienia, obliczenia wypłat) są prawidłowo umieszczane w kolejce.

---

### 🖼️ OBRAZ: RAPORT DIAGNOSTYKI SYSTEMU
*(Strona testu ustawień oraz powiadomienia o powodzeniu/błędzie)*

---

## Rozwiązywanie błędów i działania

Gdy test zakończy się niepowodzeniem, system oferuje następujące rozwiązania:
- **Naprawa jednym kliknięciem:** Jeśli problem jest prosty — na przykład brakuje strony — system automatycznie ją utworzy.
- **Szczegółowy dziennik:** Pokazuje techniczne szczegóły błędu (np. błąd serwera 500), co ułatwia uzyskanie pomocy.
- **Ponowne skanowanie:** Po rozwiązaniu problemu uruchom test ponownie, aby zweryfikować stan.

---

### Podsumowanie sekcji
- **Pewność działania:** Zapobiegaj utracie klientów spowodowanej błędną konfiguracją.
- **Szybka diagnoza:** W kilka sekund ustal, czy problem leży po stronie serwera, czy konfiguracji.

### Historia zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 23.04.2026 | 4.27.2 | Dokumentacja zsynchronizowana z aktualnym wydaniem wtyczki. |
| 19.03.2026 | 4.21.2 | Utworzono przewodnik po kondycji systemu i teście ustawień. |

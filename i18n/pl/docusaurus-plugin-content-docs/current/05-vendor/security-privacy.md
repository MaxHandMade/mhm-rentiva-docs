---
id: security-privacy
title: "Architektura bezpieczeństwa i prywatności sprzedawców"
sidebar_label: "Bezpieczeństwo i prywatność"
sidebar_position: 30
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
MHM Rentiva stosuje wielowarstwową architekturę bezpieczeństwa (Defense-in-Depth), aby chronić dane finansowe i dane osobowe sprzedawców. Ta strona objaśnia metody szyfrowania, izolację danych oraz mechanizmy dziennika audytu.
:::

# 🛡️ Warstwy bezpieczeństwa i prywatności

Dane sprzedawców są chronione przez cztery główne warstwy — od poziomu bazy danych po interfejs aplikacji.

---

## 🔒 1. Szyfrowanie danych finansowych (IBAN i dokumenty)

Numery IBAN i dokumenty tożsamości sprzedawców nigdy nie są przechowywane jako zwykły tekst.

- **Szyfr:** nowoczesne szyfrowanie uwierzytelnione (XChaCha20-Poly1305). Wartość jest powiązana ze swoim właścicielem i polem, więc nie da się jej skopiować do innego rekordu tak, aby nadal dało się ją odczytać. Numery IBAN zapisane przez MHM Rentiva przed wersją 6.3.0 zostały przekonwertowane podczas aktualizacji; numer, którego nie udało się przekonwertować, jest wymieniony w powiadomieniu, a sprzedawca wprowadza go ponownie w sekcji **Mój profil** (ty go zatwierdzasz).
- **Klucz:** domyślnie wyprowadzany z kluczy WordPress (soli). Możesz dodać własny klucz: zdefiniuj `MHM_RENTIVA_SENSITIVE_KEY` w `wp-config.php` (wartość 32-bajtowa zakodowana w base64). Dopóki żaden klucz nie jest ustawiony, strona Zarządzanie sprzedawcami wyświetla powiadomienie z gotową linią. Dodaj ją raz, powyżej „That's all, stop editing!”, i nie zmieniaj kluczy WordPress w tej samej edycji. **Rozumiem, nie pokazuj tego ponownie** ukrywa dla ciebie to powiadomienie, gdy twoje sole znajdują się w `wp-config.php`; zalecenie pozostaje dostępne w **Narzędzia > Kondycja witryny**.
- **Zachowaj tę linię.** Danych zapisanych przy użyciu klucza nie da się odczytać bez niego. Jeśli klucza brakuje lub jest inny, zobaczysz powiadomienie o błędzie, a numerów IBAN i dokumentów nie będzie można odczytać; przywrócenie poprzedniej wartości rozwiązuje problem, zdefiniowanie nowego klucza niczego nie odzyskuje. Przy przenoszeniu witryny przenieś tę linię razem z kluczami WordPress.
- **Wyświetlanie jest rejestrowane.** Numer IBAN jest wszędzie maskowany; przycisk **Pokaż** na stronie sprzedawcy lub w oknie zatwierdzania go odsłania, a każde odsłonięcie, każde otwarcie dokumentu, decyzja dotycząca IBAN, decyzja dotycząca wypłaty i zmiana prowizji są zapisywane w dzienniku audytu wraz z administratorem i czasem.
- **Dokumenty** są przechowywane w prywatnym magazynie, a nie w publicznej bibliotece mediów.

:::warning Klucze
Jeśli polegasz wyłącznie na kluczach WordPress, ich zmiana w `wp-config.php` sprawi, że istniejące numery IBAN i dokumenty staną się nieczytelne. Utwórz kopię zapasową kluczy lub zdefiniuj `MHM_RENTIVA_SENSITIVE_KEY`.
:::

---

## 🚦 2. Zatwierdzanie zmian pól o wysokim znaczeniu

Sprzedawca nie może samodzielnie zmienić numeru IBAN; obowiązuje **proces zatwierdzania przez administratora**.

### Przebieg zmiany IBAN
1. **Wniosek:** w panelu sprzedawcy (**Mój profil > Konto do wypłat**) sprzedawca wprowadza nowy numer IBAN i prosi o kod.
2. **Kod:** 6-cyfrowy kod jest wysyłany e-mailem na adres konta (ważny przez 15 minut, jednorazowy). Sprzedawca wprowadza go, aby wysłać wniosek. Jeśli adres e-mail konta został zmieniony w ciągu ostatnich 72 godzin, żaden wniosek nie jest przyjmowany.
3. **Oczekiwanie:** nowy numer IBAN jest przechowywany w postaci zaszyfrowanej jako oczekujący wniosek; wypłaty nadal trafiają na zapisany numer IBAN. Ty i sprzedawca otrzymujecie e-mail.
4. **Decyzja:** w sekcji **Zarządzanie sprzedawcami > Wnioski o IBAN** zatwierdzasz lub odrzucasz wniosek. Sprzedawca otrzymuje e-mail z wynikiem.

**Zresetuj IBAN** na stronie sprzedawcy usuwa numer IBAN (sprzedawca otrzymuje e-mail), a sprzedawca wprowadza nowy w ten sam sposób. W przypadku anulowanego konta dane bankowe wprowadzasz samodzielnie.

## 📁 3. Izolacja danych i mediów

Sprzedawcy nie mają dostępu do danych ani plików multimedialnych innych użytkowników.

- **Izolacja mediów:** filtr `ajax_query_attachments_args` ogranicza sprzedawcom widok wyłącznie do przesłanych przez nich obrazów.
- **Izolacja kokpitu:** klasa `VendorOwnershipEnforcer` automatycznie dodaje filtr `post_author` do wszystkich zapytań do bazy danych, zapobiegając nieuprawnionemu dostępowi.

---

## 📝 4. Dziennik audytu

Wszystkie krytyczne zdarzenia bezpieczeństwa są rejestrowane za pomocą `AdvancedLogger`.

| Zdarzenie | Treść | Poziom |
|---|---|---|
| Zmiana IBAN | „Sprzedawca #X poprosił o zmianę IBAN.” | `INFO` |
| Próba logowania | Nieudane próby logowania do kokpitu sprzedawcy. | `WARNING` |
| Zatwierdzenie wypłaty | „Administrator #Y zatwierdził wypłatę dla sprzedawcy #X.” | `CRITICAL` |

Dzienniki można monitorować w sekcji **System Logs** panelu administracyjnego; są one automatycznie usuwane zgodnie z ustawieniem `mhmrentiva_log_retention_days`.

---

## 🧾 5a. Dane sprzedawcy w dokumentach rezerwacji

Od MHM Rentiva Pro 6.8.0. Dokument rezerwacji przekazywany najemcy (umowa wynajmu, protokoły wydania i zwrotu pojazdu) dotyczący pojazdu sprzedawcy zawiera wiersz **Właściciel pojazdu**. Trafiają do niego tylko poniższe elementy profilu sprzedawcy i wyłącznie jako zwykły tekst, każdy w jednym wierszu, maksymalnie 120 znaków:

- imię i nazwisko posiadacza konta (lub nazwa wyświetlana, jeśli go brak) oraz miasto;
- urząd skarbowy i **10-cyfrowy** numer podatkowy. Numer 11-cyfrowy jest osobistym numerem identyfikacyjnym i nigdy nie jest drukowany.

Numer IBAN, adres e-mail, numer telefonu i przesłane dokumenty nigdy nie są drukowane. Dane są oświadczeniem samego sprzedawcy i nie są weryfikowane. Są kopiowane do dokumentu w chwili jego zapieczętowania, więc kopia najemcy, wydruk i eksport danych osobowych zawierają je w ówczesnej postaci, a dokument jest przechowywany przez ustawiony przez ciebie okres przechowywania, tak jak każdy inny. Wiersz jest dodawany nawet po wygaśnięciu licencji. Zobacz [Dokumenty wynajmu](../03-features-usage/rental-documents.md).

---

## ⚙️ 5. Podsumowanie zabezpieczeń technicznych

| Mechanizm | Rodzaj ochrony | Szczegóły |
|---|---|---|
| **Nonce (CSRF)** | Bezpieczeństwo formularzy | Unikalny token dla każdej operacji AJAX i formularza. |
| **Uprawnienia (Capability)** | Autoryzacja | Dostęp spoza roli `rentiva_vendor` jest blokowany. |
| **Maskowanie** | Prywatność | W interfejsie wyświetlane są tylko 4 ostatnie cyfry numerów IBAN. |

## Podsumowanie sekcji
- Numery IBAN i dokumenty tożsamości są przechowywane w postaci zaszyfrowanej, opcjonalnie przy użyciu własnego klucza w `wp-config.php`.
- Krytyczne zmiany wymagają zatwierdzenia przez administratora.
- Wielowarstwowa izolacja oddziela od siebie dane poszczególnych sprzedawców.

## Historia zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 14.12.2026 | Pro 6.8.0 | Opisano dane sprzedawcy drukowane w dokumentach rezerwacji pojazdu sprzedawcy. |
| 01.12.2026 | Pro 6.7.0 | Opisano szyfrowanie, opcjonalny `MHM_RENTIVA_SENSITIVE_KEY`, zmianę IBAN po stronie sprzedawcy z kodem wysyłanym e-mailem oraz dziennik audytu. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Dodano szczegóły dotyczące szyfrowania danych, procesu zatwierdzania IBAN i izolacji mediów. |

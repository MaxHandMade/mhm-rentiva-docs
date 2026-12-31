---
id: security-and-privacy-operations
title: "Operacje bezpieczeństwa i prywatności"
sidebar_label: "Bezpieczeństwo i prywatność"
sidebar_position: 4
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ten przewodnik omawia ochronę danych w infrastrukturze MHM Rentiva, zgodność z RODO/KVKK oraz procesy reagowania na incydenty.
:::

# 🔒 Operacje bezpieczeństwa i prywatności

MHM Rentiva działa zgodnie z zasadą „Security by Design” (bezpieczeństwo już na etapie projektowania), zachowując ścisłą kontrolę nad danymi od momentu ich zebrania aż do chwili ich zniszczenia.

---

## 🛡️ Warstwy i narzędzia bezpieczeństwa

### 🔑 Kontrola dostępu (`AuthHelper`)
Cały dostęp administracyjny i przez API przechodzi przez `AuthHelper::verify_request()`.
- **Sprawdzanie uprawnień:** Działania operacyjne można ograniczyć za pomocą niestandardowego uprawnienia `rentiva_financial_manager` zamiast `manage_options`.
- **Rotacja kluczy API:** Klucze API należy zmieniać co 90 dni jako zabezpieczenie przed ich ewentualnym przejęciem.

### 🛡️ Bezpieczeństwo danych wejściowych (`SecurityHelper`)
Każda wartość trafiająca do bazy danych przechodzi przez metody `SecurityHelper::validate_*`:
- **Ochrona przed XSS:** Treść HTML jest filtrowana według białej listy za pomocą `wp_kses`.
- **Ochrona przed SQLi:** Surowy SQL jest zabroniony; wszystkie zapytania są parametryzowane za pomocą `$wpdb->prepare()`.

---

## ⚖️ Prywatność danych (prywatność i RODO)

### 🧹 Anonimizacja danych
Gdy konto użytkownika zostanie usunięte lub upłynie ustawowy okres przechowywania:
- uruchamiane jest `PrivacyManager::anonymize_user_data()`, które maskuje imiona i nazwiska, adresy e-mail oraz adresy IP jako `deleted_u_{id}`.
- **Zasada:** Rekordy finansowe `Ledger` są anonimizowane, ale nie usuwane, aby zachować spójność księgowości.

- **Ustawiony przez ciebie okres przechowywania (Pro 6.8.0):** automatyczne czyszczenie nieaktywnych kont klientów ani nie usuwa, ani nie anonimizuje klienta, którego rezerwacja jest przechowywana przez ustawiony przez ciebie okres przechowywania (łącznie z rezerwacjami w koszu) lub którego rezerwacji nie da się odczytać. Dotyczy to zarówno usuwania, jak i anonimizacji. Czyszczenie zapisuje jeden wpis w logu dziennie dla każdego klienta, na poziomie „info”, więc nie jest on widoczny przy domyślnym poziomie logowania „error”.

### 📅 Zasady przechowywania danych
- **Logi internetowe:** Automatycznie usuwane po 30 dniach.
- **Logi audytowe:** Przechowywane w trybie tylko do odczytu przez 2 lata, zgodnie z wymogami prawa.

---

## 🚨 Protokół reagowania na incydenty

Po wykryciu naruszenia danych lub anomalii:
1. **Izolacja:** Adresy IP, których dotyczy incydent, są globalnie blokowane za pomocą `RateLimiter`.
2. **Migawka:** Bieżący stan bazy danych jest archiwizowany na potrzeby analizy śledczej.
3. **Analiza:** Rekordy `AdvancedLogger` są skanowane w celu określenia zakresu naruszenia.
4. **Powiadomienie:** Użytkownicy, których dotyczy naruszenie, oraz właściwe organy są powiadamiani w ustawowym terminie (72 godziny w przypadku RODO).

---

## 🔄 Diagram przepływu bezpieczeństwa

```mermaid
graph TD
    A[Request] --> B{AuthHelper?}
    B -- Denied --> C[403 Forbidden]
    B -- Approved --> D{SecurityHelper?}
    D -- Clean --> E[Process]
    D -- Malicious --> F[WAF Block & Log]
```

## Podsumowanie sekcji
- Operacje bezpieczeństwa są zgodne z zasadą „najmniejszych uprawnień”.
- Dane `Ledger` są najbardziej wrażliwą częścią systemu; bezpośrednia ingerencja jest zabroniona.
- Prywatność i bezpieczeństwo są zapewniane dzięki ciągłemu monitorowaniu.

## Dziennik zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie na język angielski. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o SecurityHelper i protokoły anonimizacji. |

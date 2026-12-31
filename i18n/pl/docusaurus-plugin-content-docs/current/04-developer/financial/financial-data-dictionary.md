---
id: financial-data-dictionary
title: "Słownik danych finansowych"
sidebar_label: "Słownik danych finansowych"
sidebar_position: 6
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite dostępnej na WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Zobacz [Edycje — Lite a Pro](/docs/), aby poznać pełny podział, lub kup Pro na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona jest standardową dokumentacją referencyjną wszystkich słów kluczowych, pól bazy danych i definicji technicznych używanych w module finansowym MHM Rentiva.
:::

# 📖 Słownik danych finansowych

Dane finansowe w ekosystemie MHM Rentiva są przechowywane w trzech głównych warstwach: **Ustawienia globalne (Options)**, **Informacje o użytkowniku (User Meta)** oraz **Szczegóły transakcji (Payout/Booking Meta)**.

## ⚙️ Ustawienia globalne (Options)
Konfiguracje finansowe obejmujące cały system, przechowywane w tabeli `wp_options`:

| Klucz | Typ | Opis |
| :--- | :--- | :--- |
| `mhmrentiva_min_payout_amount` | `float` | Minimalne saldo, jakie musi mieć sprzedawca, aby zażądać wypłaty. |
| `mhmrentiva_global_payout_freeze` | `bool` | Wyłącznik awaryjny, który wstrzymuje wszystkie wypłaty w całym systemie. |
| `mhmrentiva_payout_webhook_secret`| `string` | Tajny klucz podpisany HMAC, używany do powiadomień o wypłatach. |
| `mhmrentiva_commission_tiers` | `json` | Wartości progowe określające stawki rabatów na podstawie wolumenu sprzedaży. |

---

## 👤 Dane finansowe sprzedawcy (User Meta)
Dane przechowywane dla każdego sprzedawcy w tabeli `wp_usermeta`:

| Klucz | Typ | Opis |
| :--- | :--- | :--- |
| `_mhmrentiva_vendor_commission_rate` | `float` | Stała stawka prowizji zdefiniowana specjalnie dla tego sprzedawcy (nadpisanie). |
| `_mhmrentiva_vendor_payout_freeze` | `bool` | Status blokady, który uniemożliwia otrzymywanie wypłat tylko temu sprzedawcy. |
| `_mhmrentiva_vendor_tier_id` | `string` | Poziom wydajności, do którego aktualnie należy sprzedawca. |

---

## 💰 Dane wypłat (Post Meta)
Metadane przechowywane w typie wpisu `mhmrentiva_payout`:

| Klucz | Typ | Opis |
| :--- | :--- | :--- |
| `_mhmrentiva_payout_amount` | `float` | Kwota netto, której zażądano lub którą wypłacono. |
| `_mhmrentiva_payout_status` | `string` | Status: `pending`, `processing`, `completed`, `rejected`. |
| `_mhmrentiva_payout_external_ref` | `string` | Numer referencyjny z banku lub bramki płatności (Stripe itp.). |
| `_mhmrentiva_payout_rejection_reason` | `string` | Tekst wyjaśnienia wprowadzony dla odrzuconych żądań. |

---

## 🔑 Uprawnienia (Capabilities)
Uprawnienia WordPress wymagane do zarządzania operacjami finansowymi:

- **`mhmrentiva_approve_payout`**: Uprawnienie do zatwierdzania żądań wypłat.
- **`mhmrentiva_freeze_payout`**: Uprawnienie do zamrażania/blokowania wypłat.
- **`mhmrentiva_view_financial_audit`**: Uprawnienie do przeglądania dzienników audytu i szczegółów księgi (Ledger).

---

## 🔄 Mapa relacji danych

```mermaid
graph LR
    U[User Meta] -- overrides --> P[Policy]
    O[Options] -- defines --> P
    P -- resolves --> C[Commission]
    C -- records --> L[Ledger]
    L -- sums to --> PM[Payout Meta]
```

## Podsumowanie sekcji
- Wszystkie klucze finansowe są przechowywane z prefiksem `_mhmrentiva_` (prywatne metadane).
- Krytyczne operacje (np. `payout_status`) mogą być zmieniane tylko przez uprawnionych użytkowników (Capabilities).
- Informacje o polach w tabeli Ledger znajdziesz na stronie [Model księgi (Ledger)](./financial-ledger-model).

## Historia zmian
| Data | Wersja | Uwaga |
|---|---|---|
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę, aby odzwierciedlała bieżące klucze Meta i Option wtyczki. |

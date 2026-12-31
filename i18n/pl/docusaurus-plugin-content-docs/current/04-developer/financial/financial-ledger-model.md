---
id: financial-ledger-model
title: "Model danych księgi (schemat i logika)"
sidebar_label: "Model księgi"
sidebar_position: 11
---

![Wersja](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Pro](https://img.shields.io/badge/license-Pro-purple?style=flat-square) ![Zaktualizowano](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

:::info Funkcja Pro
Ta strona opisuje funkcję dodatku **MHM Rentiva Pro**. Nie jest ona częścią darmowej
edycji Lite z WordPress.org i wymaga zainstalowania Pro obok Lite oraz ważnej licencji.
Pełny podział znajdziesz w sekcji [Edycje — Lite a Pro](/docs/), a Pro możesz kupić na [wpalemi.com/rentiva](https://wpalemi.com/rentiva/).
:::

:::info Cel
Ta strona szczegółowo opisuje schemat danych niezmiennej księgi (Immutable Ledger), zasady przechowywania oraz logikę finansową, które stanowią podstawę systemu finansowego MHM Rentiva.
:::

# 🧾 Model danych księgi

Tabela `wp_mhmrentiva_ledger` jest ostatecznym magazynem zapisów wszystkich zdarzeń finansowych. Ta tabela działa w trybie **tylko dopisywania (Append-Only)** — istniejące wiersze nigdy nie są aktualizowane ani usuwane.

---

## 🏗️ Schemat SQL (schemat techniczny)

Poniżej przedstawiono główną strukturę tabeli używaną przez system. Do precyzyjnych obliczeń finansowych używany jest typ `DECIMAL(12,2)`.

```sql
CREATE TABLE wp_mhmrentiva_ledger (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    tenant_id BIGINT UNSIGNED NOT NULL DEFAULT 1,
    transaction_uuid CHAR(36) NOT NULL, -- Idempotency Key
    vendor_id BIGINT UNSIGNED NOT NULL,
    booking_id BIGINT UNSIGNED NULL,
    order_id BIGINT UNSIGNED NULL,
    type VARCHAR(30) NOT NULL,          -- Transaction Type
    amount DECIMAL(12,2) NOT NULL,      -- Net Impact Amount
    gross_amount DECIMAL(12,2) NULL,    -- WC Order Total
    status VARCHAR(30) NOT NULL,        -- 'pending', 'cleared', 'reserved', 'revoked', 'held'
    policy_id BIGINT UNSIGNED NULL,     -- Associated Policy ID
    policy_version_hash CHAR(64) NULL,  -- Policy Hash for Auditing
    created_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY (transaction_uuid),      -- Duplicate Entry Prevention
    INDEX (vendor_id, status, created_at)
) ENGINE=InnoDB;
```

---

## 🔄 Typy transakcji i wpływ na saldo

Kolumna `type` określa, jak transakcja wpływa na saldo sprzedawcy:

| Typ transakcji (`type`) | Wpływ na saldo | Opis |
| :--- | :--- | :--- |
| `commission_credit` | **Dodatni (+)** | Zarobek z zakończonej sprzedaży. |
| `commission_refund` | **Ujemny (-)** | Zapis odwracający dla zamówienia, za które dokonano zwrotu środków. |
| `payout_debit` | **Ujemny (-)** | Zrealizowana wypłata dla sprzedawcy (wypływ środków). |
| `payout_reversal` | **Dodatni (+)** | Odwrócenie nieudanej/zwróconej wypłaty. |

---

## 🛡️ Reguły domenowe i bezpieczeństwo

### 1. Niezmienność
Zgodnie ze standardami audytu finansowego operacje `UPDATE` lub `DELETE` na tej tabeli są surowo zabronione. Jeśli potrzebna jest korekta, należy dodać nowy zapis odwracający (korekta/zwrot środków), który zneutralizuje błąd.

### 2. UUID transakcji (idempotentność)
Każde zdarzenie finansowe (płatność za zamówienie, zatwierdzenie wypłaty) generuje UUID u swojego źródła. Ograniczenie `UNIQUE` na poziomie bazy danych uniemożliwia systemowi dwukrotne przetworzenie tego samego zdarzenia na poziomie sprzętowym.

### 3. Audyt czasowy
Wszystkie transakcje otrzymują znacznik czasu w UTC w kolumnie `created_at`. Pola `policy_id` i `policy_version_hash` pozwalają zweryfikować politykę prowizji obowiązującą w chwili transakcji nawet po 2 latach.

---

## 📊 Logika obliczania salda

Dostępne saldo sprzedawcy wyznacza się, sumując wiersze „rozliczone” (cleared) i „zarezerwowane” (reserved). Uznanie `pending` nie jest jeszcze wypłacalne (zadanie rozlicza je 7 dni po zapisaniu), a uznanie `held` (jego zamówienie przestało być opłacone bez pełnego zwrotu środków) nie jest uwzględniane w żadnym saldzie, kwocie oczekującej, sumie zarobków ani wypłacie, dopóki administrator go nie zwolni:

```sql
SELECT SUM(amount) FROM wp_mhmrentiva_ledger 
WHERE vendor_id = %d AND status IN ('cleared', 'reserved');
```

## Podsumowanie sekcji
- Typ danych to zawsze **DECIMAL** (Float jest zabroniony).
- Struktura tabeli jest **tylko do dopisywania (Append-Only)** i **izolowana między dzierżawcami (Tenant-Isolated)**.
- Każdy zapis ma unikalny **UUID**.

## Dziennik zmian
| Data | Wersja | Uwagi |
|---|---|---|
| 01.12.2026 | Pro 6.7.0 | Poprawiono wartości statusów, w tym `held`, oraz regułę salda. |
| 23.04.2026 | 4.27.2 | Dodano tłumaczenie angielskie. |
| 19.03.2026 | 4.21.2 | Zaktualizowano stronę o schemat LedgerMigration i macierz wpływu na saldo. |

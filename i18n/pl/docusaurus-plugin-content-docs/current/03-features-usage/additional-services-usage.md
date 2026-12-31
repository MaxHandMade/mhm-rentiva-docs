---
id: additional-services-usage
title: "Zarządzanie usługami dodatkowymi"
sidebar_label: "Usługi dodatkowe"
sidebar_position: 9
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-usage_guide-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

Usługi dodatkowe to obszar zarządzania, w którym definiujesz produkty zwiększające wartość rezerwacji wynajmu pojazdów (fotelik dziecięcy, GPS, pełne ubezpieczenie, bagaż portowy itp.). Do tej sekcji przejdziesz przez **MHM Rentiva > Usługi dodatkowe**.

Usługi te są doliczane do sumy rezerwacji i zwiększają efektywność operacyjną.

---

## 🧺 Tworzenie nowej usługi dodatkowej

Podczas dodawania produktu lub usługi konfigurujesz następujące parametry:

- **Nazwa usługi:** nazwa, którą klient widzi w koszyku (np. fotelik dziecięcy).
- **Opis:** szczegółowe informacje o produkcie i warunkach jego użytkowania.
- **Ceny:**
    - **Cena za dzień:** naliczana za każdy dzień wynajmu (np. 50 $ / dzień).
    - **Cena stała:** naliczana jednorazowo za rezerwację (np. pakiet ubezpieczeniowy 500 $).
- **Usługa wymagana:** gdy ta opcja jest zaznaczona, klient nie może dokończyć rezerwacji bez tej usługi (np. ubezpieczenie standardowe).
- **Maksymalna ilość:** ile sztuk można wybrać dla jednego pojazdu (np. maks. 2 foteliki dziecięce). Dotyczy to także usług dodatkowych do transferu: okno wyboru w transferze pozwala klientowi wybrać maksymalnie tyle sztuk.

---

### 🖼️ OBRAZ: ZARZĄDZANIE USŁUGAMI DODATKOWYMI
*(Lista usług dodatkowych i ustawienia cen)*

---

## 🚘 Zgodność z pojazdami (przypisanie)

Nie każda usługa musi pasować do każdego pojazdu.
- **Dla konkretnych pojazdów:** możesz zdefiniować usługę bagażową dla 8–9 osób wyłącznie dla grupy „Minibus”.
- **Przypisanie globalne:** niektóre usługi (np. międzynarodowe zezwolenie na wyjazd) są automatycznie stosowane do całej floty.

---

## 🛒 Wybór klienta i zarządzanie koszykiem

Klient widzi te usługi w postaci listy na stronie szczegółów pojazdu lub na etapie realizacji zamówienia.
- **Obliczanie w czasie rzeczywistym:** po wybraniu usługi dodatkowej łączna kwota aktualizuje się natychmiast przez Ajax.
- **Podsumowanie:** wybrane usługi dodatkowe są wyszczególnione zarówno w e-mailu do klienta, jak i w rekordzie rezerwacji w panelu administracyjnym.

---

---

## 🆕 v4.36.0 — Kontekst i typ ceny

Od wersji v4.36.0 każda usługa dodatkowa ma na ekranie edycji dwa nowe pola:

### Kontekst (taksonomia `mhmrentiva_addon_context`)

Metabox z przyciskami opcji w panelu bocznym z trzema opcjami:

| Kontekst | Znaczenie |
| :--- | :--- |
| **Tylko wynajem** | Wyświetlana tylko w procesie rezerwacji wynajmu |
| **Tylko transfer** | Wyświetlana tylko w procesie rezerwacji transferu (okno modalne wyboru) |
| **Oba** | Wyświetlana w obu procesach |

(Pro) Pod polem **Konteksty** ekran edycji usługi dodatkowej zawiera także opcję **Fotelik dziecięcy: przy transferze z dziećmi jest zaznaczony domyślnie**. Gdy jest włączona, usługa dodatkowa jest domyślnie zaznaczona przy transferze z dziećmi, a klient może ją odznaczyć. **Informacja dla klienta** to tekst wyświetlany razem z nią; pozostaw to pole puste, aby wyświetlić domyślną informację o fotelikach dziecięcych.

- **Domyślnie:** `Rental only` (istniejące usługi dodatkowe są automatycznie migrowane do tej wartości podczas aktualizacji)
- **Gdzie widzi to klient:**
    - Wynajem: istniejące pola wyboru w formularzu rezerwacji. Na telefonie usługa dodatkowa z ilością (na przykład fotelik dziecięcy) zachowuje nazwę w jednym wierszu, a selektor ilości przechodzi do drugiego wiersza, gdy wiersz jest wąski.
    - Transfer: wskazówka „+ N dostępnych usług dodatkowych” nad przyciskiem „Dodaj do koszyka” na każdej karcie wyników wyszukiwania; kliknięcie przycisku otwiera okno modalne wyboru

**Informacja dla klienta** dotycząca fotelika dziecięcego zachowuje ukośniki odwrotne przy zapisie, na przykład `Isofix\Group 1` pozostaje tak, jak zostało wpisane (od Pro 6.8.1).

### Typ ceny (meta wpisu `_mhmrentiva_addon_pricing_type`)

Pole wyboru w głównym metaboxie z trzema opcjami:

| Typ | Obliczenie | Obowiązuje w |
| :--- | :--- | :--- |
| **Za rezerwację (stała)** | `mhmrentiva_addon_price` (ryczałt) | Oba konteksty |
| **Za dzień** | `addon_price × rental_days` | Wynajem |
| **Za pasażera** | `addon_price × (adults + children)` | Transfer |

- **Domyślnie:** `Per booking (fixed)` (istniejące usługi dodatkowe są migrowane automatycznie)
- **Dynamiczny interfejs administracyjny:** gdy zmienisz opcję Kontekst, pole wyboru Typ ceny wyłącza niezgodne opcje i dodaje do nich przyrostek `(incompatible with context)`. Działa to przez JS, więc podgląd nie wymaga zapisywania.
- **Zabezpieczenie po stronie serwera:** jeśli w jakiś sposób, z pominięciem JS, zostanie zapisana nieprawidłowa kombinacja (np. `Rental only` + `Per passenger`), serwer przywraca typ ceny do `Per booking` i wyświetla powiadomienie administracyjne.

### Podgląd okna modalnego transferu

Gdy klient kliknie „Dodaj do koszyka” przy wyniku wyszukiwania transferu i istnieje co najmniej jedna usługa dodatkowa w kontekście transferu:

```
┌─ Modal ──────────────────────────────────┐
│ Add-ons for your VIP transfer            │
│ İstanbul Havalimanı ➝ Taksim Ofis        │
├──────────────────────────────────────────┤
│ ☑ Welcome Banner (required)  +30 ₺       │
│ ☐ Child Seat                  +25 ₺      │
│ ☐ VIP Assistant   +15 ₺ × 3 yolcu = 45 ₺ │
├──────────────────────────────────────────┤
│ Vehicle 280 ₺ + add-ons 95 ₺ = 375 ₺     │
│           [ Cancel ]   [ Add to cart ]   │
└──────────────────────────────────────────┘
```

- Wymagane usługi dodatkowe pojawiają się na górze, są wstępnie zaznaczone i zablokowane.
- Suma aktualizuje się na bieżąco, gdy klient zaznacza i odznacza pola.
- „Anuluj” zamyka okno bez wysyłania czegokolwiek; „Dodaj do koszyka” przesyła wybór razem z istniejącymi danymi transferu.
- Jeśli nie skonfigurowano żadnej usługi dodatkowej w kontekście transferu, okno modalne się nie pojawia, a dotychczasowe bezpośrednie dodawanie działa bez zmian.

### Migracja

Przy pierwszym `init` po aktualizacji do v4.36.0 każdemu starszemu rekordowi `vehicle_addon` zostaje automatycznie przypisane:
- `addon_context = rental`
- `_mhmrentiva_addon_pricing_type = per_booking`

Operacja jest **idempotentna** — ręczna zmiana wprowadzona przez operatora (zmiana kontekstu na `transfer` lub typu ceny na `per_day`) nigdy nie zostanie nadpisana przy kolejnych uruchomieniach. Migracja jest kontrolowana przez wewnętrzną flagę opcji.

### Brak limitu usług dodatkowych

Wersja Lite **nie ma limitu liczby usług dodatkowych**. Publikuj ich tyle, ile potrzebujesz; Pro tego nie zmienia.

---

### Podsumowanie sekcji
- Oferuj bogate opcje usług, aby tworzyć **dodatkowe źródła przychodu**.
- Pokrywaj swoje koszty dzięki **strategiom cenowym** (dziennie / stała / za rezerwację / za pasażera).
- Korzystaj z **prezentacji dla konkretnych pojazdów** i **kierowania według kontekstu**, aby wyświetlać właściwe usługi dodatkowe we właściwym procesie.
- Klienci transferów widzą przejrzyste **okno modalne wyboru** z sumami aktualizowanymi na bieżąco z uwzględnieniem mnożników.

### Dziennik zmian
| Data | Wersja | Uwaga |
| :--- | :--- | :--- |
| 15.12.2026 | Pro 6.8.1 | Informacja o foteliku dziecięcym zachowuje ukośniki odwrotne przy zapisie. |
| 01.12.2026 | 6.5.0 | Układ na telefonie dla usługi dodatkowej z ilością. |
| 09.11.2026 | 6.3.1 | Korekta: usunięto informację „Lite ogranicza liczbę opublikowanych usług dodatkowych do 4”. Lite nie ma limitu usług dodatkowych. |
| 29.04.2026 | 4.36.0 | Dodano taksonomię `mhmrentiva_addon_context` (wynajem / transfer / oba) i `_mhmrentiva_addon_pricing_type` (per_booking / per_day / per_passenger). Okno modalne wyboru w transferze z sumą aktualizowaną na bieżąco. Idempotentna migracja danych. |
| 19.03.2026 | 4.21.2 | Utworzono przewodnik po usługach dodatkowych. |

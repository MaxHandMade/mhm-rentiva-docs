---
slug: rentiva-pro-v6.2.0-release
title: "MHM Rentiva Pro 6.2.0 — własny panel sprzedawcy, jedna waluta w księdze i zwroty środków, które cofają dokładnie naliczoną prowizję"
authors: [maxhandmade]
tags: [release, rentiva, pro, vendor, payouts, money, security]
date: 2026-09-17T06:30
---

Sprzedawcy dostają własny panel, a pieniądze, które za nim stoją, są rozliczane według jednej zasady: jedna waluta w księdze i zwroty środków, które cofają dokładnie tę prowizję, która została zaksięgowana. **Najpierw zaktualizuj MHM Rentiva do wersji 6.1.5, a dopiero potem Pro.** Jeśli Pro wykryje starszą wersję MHM Rentiva, wyłączy się, wyświetlając powiadomienie, i niczego nie utworzy.

<!--truncate-->

## Panel, z którego sprzedawcy mogą pracować

Pro automatycznie tworzy stronę **Panel sprzedawcy** pod adresem `satici-panel`, z pięcioma sekcjami: Panel, Moje ogłoszenia, Rezerwacje, Zarobki i wypłaty oraz Opinie. Dotychczasowy obszar sprzedawcy w sekcji Moje konto przekierowuje teraz na stałe do tego panelu.

- W sekcji **Moje ogłoszenia** sprzedawca wstrzymuje, wznawia, wycofuje, odnawia i ponownie wystawia ogłoszenie. Wyświetlane są tylko te działania, na które pozwala bieżący stan ogłoszenia; ogłoszenie, które nigdy nie zostało zatwierdzone, nie pokazuje żadnych, a ogłoszenie oczekujące na opłatę za wystawienie pokazuje *Dokończ płatność*. Odrzucone ogłoszenie pokazuje uzasadnienie odrzucenia, a wycofane ogłoszenie zachowuje historię rezerwacji.
- W sekcji **Zarobki i wypłaty** sprzedawca składa wniosek o wypłatę. Dopóki wniosek oczekuje na rozpatrzenie, panel pokazuje ten wniosek zamiast formularza.
- Administrator może otworzyć panel, aby zobaczyć to, co widzą sprzedawcy. Zawieszony sprzedawca widzi, dlaczego jego dostęp został wstrzymany, a kandydat, którego wniosek wciąż oczekuje na rozpatrzenie, widzi jego status, zamiast zostać odesłany z powrotem do formularza zgłoszeniowego.

## Jedna waluta w księdze

Księga sprzedawcy rejestruje teraz każdą kwotę w **walucie bazowej sklepu**, z precyzją dziesiętną ustawioną w sklepie — nawet gdy odwiedzający zapłacił w innej walucie za pomocą Currency Switcher. Prowizja z takiego zamówienia jest przeliczana według **kursu wymiany zapisanego w tym zamówieniu**, dlatego ta wersja wymaga MHM Rentiva 6.1.5: wersja 6.1.5 sprawia, że czyszczenie bazy danych w MHM Rentiva nie usuwa już właśnie tego zapisanego kursu.

Salda i sumy uwzględniają wyłącznie kwoty w walucie bazowej. Saldo, które sprzedawca nadal posiada w innej walucie, jest wymienione osobno na karcie Dostępne saldo, zamiast być po cichu doliczane. Kolumny kwot w księdze zostają poszerzone do czterech miejsc po przecinku przez jednorazową aktualizację bazy danych; skrót kontrolny (audit hash) każdego istniejącego wiersza księgi pozostaje bez zmian.

## Zwroty środków cofają dokładnie to, co zostało zaksięgowane

Zwrot środków cofa teraz prowizję **narastająco**, w powiązaniu z prowizją, do której się odnosi. Dowolna seria częściowych zwrotów środków — łącznie z takim, który został zarejestrowany przed samą prowizją — cofa dokładnie to, co zostało zaksięgowane, w walucie tej prowizji. Zwroty środków dla tego samego zamówienia są obsługiwane pojedynczo, więc dwa nadchodzące jednocześnie nie mogą już oba cofnąć pełnej prowizji.

## „Łącznie wypłacono” pokazywało 0 po rzeczywistej wypłacie

Wypłaty zatwierdzone na ekranie Wypłaty były rejestrowane z typem, którego sumy nie rozpoznawały, i jako *zarezerwowane* zamiast wypłaconych — w stanie, z którego nic ich nigdy nie przenosiło. Pole „Łącznie wypłacono” sprzedawcy pokazywało 0, a zarobki liczyły wypłatę jako kwotę ujemną. Wypłaty są teraz rejestrowane jako wypłacone, a te zatwierdzone w ten sposób przed tą wersją zostaną poprawione przy następnym wczytaniu strony w panelu administracyjnym.

## Przeczytaj przed aktualizacją

- **Bezpieczeństwo.** Przy włączonych opłatach za wystawienie żądanie odnowienia lub ponownego wystawienia umieszczało ogłoszenie w koszyku sprzedawcy składającego żądanie, **zanim sprawdzono, czy ogłoszenie należy do niego** — aktywny sprzedawca mógł odnowić lub ponownie wystawić ogłoszenie innego sprzedawcy. Teraz własność jest sprawdzana w pierwszej kolejności.
- Przy włączonych opłatach za wystawienie płatne odnowienie lub ponowne wystawienie pobierało też opłatę, **zanim** sprawdzono, czy ogłoszenie można odnowić lub ponownie wystawić: odnowienie po upływie okresu karencji było opłacane, a ogłoszenie pozostawało wygasłe, a ponowne wystawienie pomijało okres oczekiwania. Reguły są teraz sprawdzane przed przejściem do kasy i ponownie po zakończeniu płatności.
- Na stronie, na której MHM Rentiva została aktywowana przed Pro — a jest to jedyna kolejność, na jaką pozwala Pro — własne tabele Pro (księga sprzedawcy, audyt wypłat, rejestr kluczy, zasady prowizji, raporty sprzedawców oraz tabele transferów) nigdy nie były tworzone, więc **prowizja nie była rejestrowana i nic nie wskazywało dlaczego**. Pro tworzy teraz każdą brakującą tabelę przy następnym wczytaniu strony w panelu administracyjnym i ponawia próby, dopóki wszystkie nie będą istnieć.
- Kontrola integralności księgi zapisywała swój wynik wewnątrz własnej transakcji tylko do odczytu, więc wykryta niezgodność nigdy nie była zapisywana. Teraz jest zapisywana.

## Również w tym wydaniu

Daty w księdze są wyświetlane w strefie czasowej Twojej witryny zamiast w UTC. Panel sprzedawcy nie przestaje już działać, gdy WooCommerce zostanie wyłączony poza ekranem wtyczki, a dwie wizyty nadchodzące jednocześnie przy pierwszym wczytaniu nie mogą już utworzyć dwóch stron Panel sprzedawcy. Na ekranach Zarządzanie sprzedawcami i Raporty sprzedawców powiadomienia administracyjne są widoczne już przy pierwszym wyświetleniu ekranu. Panel sprzedawcy i komunikaty dotyczące opłat za wystawienie zostały przetłumaczone na język turecki.

---

**Gdzie ją pobrać.** Pro 6.2.0 jest opublikowana na GitHubie jako `v6.2.0` i udostępniana w ramach pobierania MHM Rentiva Pro na wpalemi.com. Najpierw zaktualizuj [MHM Rentiva do wersji 6.1.5](/blog/rentiva-v6.1.5-release). Pełny dziennik zmian jest dołączony do wtyczki w obu językach.

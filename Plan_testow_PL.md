# Plan testów: Sauce Demo (Swag Labs)

[🇬🇧 English](Test_plan_EN.md) | 🇵🇱 Polski

| | |
|---|---|
| **Projekt** | Sauce Demo: przypadki testowe (testy manualne) |
| **Wersja dokumentu** | 1.0 |
| **Autor** | Adrian Kiliś |
| **Data** | grudzień 2026 |

## 1. Cel i kontekst

Dokument opisuje, co, jak i w jakich warunkach jest testowane w projekcie, którego przedmiotem jest demonstracyjny sklep internetowy [Sauce Demo](https://www.saucedemo.com/). Plan uzupełnia skoroszyt z wymaganiami i przypadkami testowymi (`Test Cases/Przypadki_testowe.xlsx` oraz `Test Cases/Test_cases_EN.xlsx`).

Wymagania są założeniami własnymi autora i nie stanowią oficjalnej specyfikacji. Projekt nie jest związany z firmą Sauce Labs.

## 2. Zakres testów

### 2.1 W zakresie

| Moduł | Prefiks | Wymagania | Przypadki testowe |
|---|---|---|---|
| Logowanie | LOG | 9 (LOG-01 do LOG-09) | 13 (TC-001 do TC-013) |
| Lista produktów | INV | 4 (INV-01 do INV-04) | 8 (TC-014 do TC-021) |
| Koszyk | CRT | 5 (CRT-01 do CRT-05) | 7 (TC-022 do TC-025 i TC-034 do TC-036) |
| Składanie zamówienia | CHK | 4 (CHK-01 do CHK-04) | 8 (TC-026 do TC-033) |
| **Razem** | | **22** | **36** |

### 2.2 Poza zakresem

- testy wydajnościowe i obciążeniowe,
- testy bezpieczeństwa,
- testy dostępności (accessibility),
- testy kompatybilności z wieloma przeglądarkami i urządzeniami mobilnymi (testy na jednej konfiguracji),
- testy API i bazy danych,
- pozostałe konta demonstracyjne oferowane przez stronę (testy dotyczą kont `standard_user` i `locked_out_user`),
- płatności i integracje z systemami zewnętrznymi (strona ich nie udostępnia).

## 3. Przedmiot testów

Aplikacja webowa Sauce Demo, dostępna pod adresem https://www.saucedemo.com/ (wersja dostępna w dniu wykonania testów). Strona demo może się zmieniać w czasie, dlatego w raporcie z wykonania podaje się datę testów.

## 4. Podejście do testowania

### 4.1 Poziom i rodzaj testów

- **Poziom:** testy systemowe wykonywane przez interfejs użytkownika (testowanie od strony użytkownika). Integracji z zapleczem i bazą danych nie weryfikuje się, bo strona ich nie udostępnia.
- **Rodzaj:** testy funkcjonalne (ścieżki pozytywne i negatywne), testy wartości brzegowych oraz testy oparte na doświadczeniu.
- **Sposób wykonania:** manualnie, według przypadków testowych ze skoroszytu.

### 4.2 Techniki projektowania testów

| Technika | Zastosowanie |
|---|---|
| Podział na klasy równoważności | Puste i wypełnione pola, poprawne i niepoprawne wartości (logowanie, formularz zamówienia) |
| Tablica decyzyjna (nieformalnie) | Kombinacje danych logowania: poprawny i niepoprawny użytkownik, poprawne i niepoprawne hasło, użytkownik zablokowany |
| Analiza wartości brzegowych | Liczba produktów w koszyku: z 1 do 0, maksimum 6, tuż poniżej maksimum |
| Zgadywanie błędów | Wielkość liter w danych logowania, dostęp przez bezpośredni adres bez logowania, zamówienie z pustym koszykiem |
| Przejścia między stanami (proste) | Wylogowanie, zachowanie zawartości koszyka między stronami |
| Testowanie scenariuszowe | Przepływ składania zamówienia od koszyka do potwierdzenia |

### 4.3 Priorytety

Skala priorytetów przypadków testowych: **1** = krytyczny dla głównych funkcji, **2** = ważny, **3** = niski. W pierwszej kolejności wykonuje się przypadki o priorytecie 1, potem 2 i 3.

## 5. Środowisko i dane testowe

| Element | Wartość |
|---|---|
| Aplikacja | https://www.saucedemo.com/ |
| System operacyjny i przeglądarka | przeglądarka desktopowa w aktualnej wersji; nazwa i wersja są zapisywane w raporcie z wykonania |
| Narzędzia | skoroszyt Excel z przypadkami testowymi, repozytorium GitHub |
| Konta testowe | `standard_user` i `locked_out_user`, hasło `secret_sauce` (dane publiczne dla tej strony) |
| Pozostałe dane | dane fikcyjne (np. Jan Kowalski, kod pocztowy 00-001) |

W projekcie nie używa się prawdziwych danych osobowych.

## 6. Kryteria rozpoczęcia i zakończenia testów

**Kryteria rozpoczęcia:**
- wymagania i przypadki testowe są napisane i przejrzane,
- strona demo jest dostępna i działa,
- środowisko (przeglądarka, system) jest opisane w raporcie z wykonania.

**Kryteria zakończenia:**
- wszystkie 36 przypadków testowych zostało wykonanych i ma status w skoroszycie,
- każdy przypadek zakończony wynikiem FAIL ma opisane zgłoszenie błędu,
- w skoroszycie nie ma przypadków o statusie "Nie wykonano", z wyjątkiem uzasadnionych (wtedy status "Zablokowany" z opisem powodu).

## 7. Role i harmonogram

| Rola | Osoba | Zakres |
|---|---|---|
| Analityk i tester | Adrian Kiliś | wymagania, przypadki testowe, wykonanie testów, zgłoszenia błędów, podsumowanie |

| Etap | Stan |
|---|---|
| Wymagania i przypadki testowe | zakończone (grudzień 2026) |
| Wykonanie testów | planowane |
| Zgłoszenia błędów i podsumowanie wykonania | po wykonaniu testów |

## 8. Dokumenty dostarczane

- skoroszyt z wymaganiami i przypadkami testowymi (wersja polska i angielska),
- niniejszy plan testów,
- statusy wykonania w skoroszycie,
- zgłoszenia znalezionych błędów (jeśli testy ujawnią rozbieżności z wymaganiami),
- krótkie podsumowanie wykonania testów (liczba przypadków PASS, FAIL i zablokowanych oraz lista błędów).

## 9. Zarządzanie defektami i raportowanie

- Każda rozbieżność między wynikiem rzeczywistym a oczekiwanym jest oznaczana jako FAIL w skoroszycie i opisywana w osobnym zgłoszeniu.
- **Treść zgłoszenia:** tytuł, powiązany przypadek testowy i wymaganie, środowisko, kroki reprodukcji, oczekiwany i rzeczywisty wynik, waga, zrzut ekranu (jeśli pomaga).
- **Skala wagi błędów:** krytyczny (uniemożliwia główną funkcję), poważny (funkcja działa błędnie), drobny (niewielka niezgodność), kosmetyczny (wygląd, literówki).
- Gdy wynik odbiega od oczekiwanego z powodu założenia w wymaganiu, a nie błędu aplikacji, rozważa się poprawę wymagania i odnotowuje to w zgłoszeniu.
- **Raportowanie:** po zakończeniu testów podsumowanie liczby przypadków według statusów (PASS, FAIL, Zablokowany, Nie wykonano) oraz lista otwartych błędów.

## 10. Ryzyka i sposoby ich ograniczania

| Ryzyko | Wpływ | Sposób ograniczenia |
|---|---|---|
| Strona demo zmieni się lub będzie niedostępna | Wyniki testów mogą się różnić od oczekiwanych | Notowanie daty testów i wersji przeglądarki, powtórzenie testów przy zmianie |
| Wymagania są założeniami własnymi | Część rozbieżności może wynikać z założeń | Weryfikacja zachowania na stronie i poprawa wymagania lub opis rozbieżności |
| Komunikaty błędu w oczekiwanych wynikach są przykładowe | Fałszywy wynik FAIL z powodu innej treści komunikatu | Sprawdzenie dokładnej treści na stronie przed wykonaniem i poprawa oczekiwanego wyniku |
| Jeden tester i jedna konfiguracja | Brak weryfikacji na innych przeglądarkach | Wyraźne zaznaczenie ograniczenia zakresu (sekcja 2.2) |

## 11. Założenia i ograniczenia

- Wymagania są założone i opisane w skoroszycie (arkusz "Wymagania").
- Testy wykonuje jedna osoba na jednej konfiguracji.
- Strona zawiera 6 produktów (założenie użyte w wymaganiu CRT-05).
- Dane testowe i konta demo są publiczne i przeznaczone do ćwiczeń.

## 12. Śledzenie wymagań

Powiązanie wymagań z przypadkami testowymi znajduje się w skoroszycie: kolumna *ID Wymagania* w arkuszu z przypadkami oraz kolumny *Liczba przypadków* i *Pokrycie* w arkuszu z wymaganiami. Każde z 22 wymagań jest pokryte co najmniej jednym przypadkiem testowym.

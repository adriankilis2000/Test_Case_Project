# Sauce Demo: przypadki testowe (testy manualne)

[🇬🇧 English](README.md) | 🇵🇱 Polski

Wymagania, przypadki testowe i plan testów dla demonstracyjnego sklepu internetowego [Sauce Demo (Swag Labs)](https://www.saucedemo.com/), przygotowane jako projekt portfolio z zakresu testów manualnych.

## O projekcie

Projekt obejmuje ścieżkę od wymagań do przypadków testowych:

1. analiza aplikacji i zapisanie założonych wymagań,
2. projektowanie przypadków testowych z użyciem technik projektowania testów,
3. powiązanie każdego przypadku testowego z wymaganiem (identyfikowalność),
4. plan testów opisujący zakres, podejście, środowisko i kryteria.

Wymagania są założeniami własnymi autora, opartymi na tym, jak zwykle działa sklep internetowy. Nie są oficjalną specyfikacją, a projekt nie jest związany z firmą Sauce Labs.

## Testowana aplikacja

- **Strona:** https://www.saucedemo.com/ (demo sklepu stworzone do ćwiczeń z testowania)
- **Konta demo:** `standard_user` i `locked_out_user`, hasło `secret_sauce` (dane publiczne dla tej strony)
- W projekcie nie ma prawdziwych danych osobowych. Pozostałe dane testowe są fikcyjne.

## Zakres

| Moduł | Prefiks | Wymagania | Przypadki testowe |
|---|---|---|---|
| Logowanie | LOG | 9 (LOG-01 do LOG-09) | 13 (TC-001 do TC-013) |
| Lista produktów | INV | 4 (INV-01 do INV-04) | 8 (TC-014 do TC-021) |
| Koszyk | CRT | 5 (CRT-01 do CRT-05) | 7 (TC-022 do TC-025 i TC-034 do TC-036) |
| Składanie zamówienia | CHK | 4 (CHK-01 do CHK-04) | 8 (TC-026 do TC-033) |
| **Razem** | | **22** | **36** |

Każde wymaganie jest pokryte co najmniej jednym przypadkiem testowym.

## Zawartość repozytorium

```
.
├── README.md
├── README.pl.md
├── Test_plan_EN.md
├── Plan_testow_PL.md
└── Test Cases/
    ├── Test_cases_EN.xlsx
    ├── Przypadki_testowe.xlsx
    ├── Test_Cases_CSV/
    │   ├── Requirements.csv
    │   ├── Test_cases.csv
    │   └── Legend.csv
    └── Przypadki_testowe_CSV/
        ├── Wymagania.csv
        ├── Przypadki_testowe.csv
        └── Legenda.csv
```

Każdy skoroszyt ma trzy arkusze: wymagania, przypadki testowe i legendę (skala priorytetów, wartości statusów, dane testowe i zakres). Pliki CSV to eksporty tych arkuszy, które można oglądać bezpośrednio na GitHubie. Wersje polska i angielska zawierają te same przypadki testowe.

## Struktura przypadku testowego

| Kolumna | Opis |
|---|---|
| ID Testu | Unikalny identyfikator przypadku testowego (TC-001, TC-002, ...) |
| ID Wymagania | Wymaganie (lub wymagania), które przypadek weryfikuje |
| Tytuł | Co sprawdza przypadek testowy |
| Priorytet | 1 = krytyczny dla głównych funkcji, 2 = ważny, 3 = niski |
| Warunki wstępne | Stan użytkownika i systemu wymagany przed wykonaniem kroków |
| Dane testowe | Wartości wpisywane lub wybierane podczas testu |
| Kroki | Ponumerowane kroki, które każdy może powtórzyć |
| Oczekiwany wynik | Co powinno być widoczne zgodnie z wymaganiem |
| Status | Nie wykonano, PASS, FAIL lub Zablokowany |

## Techniki projektowania testów

| Technika | Zastosowanie |
|---|---|
| Podział na klasy równoważności | Puste i wypełnione pola, poprawne i niepoprawne wartości (TC-003 do TC-007, TC-013, TC-026 do TC-029) |
| Tablica decyzyjna (nieformalnie) | Logowanie: kombinacje poprawnej i niepoprawnej nazwy użytkownika, poprawnego i niepoprawnego hasła oraz zablokowanego użytkownika (TC-002, TC-006, TC-007, TC-008, TC-013) |
| Analiza wartości brzegowych | Liczba produktów w koszyku: z 1 do 0 (TC-034), maksimum 6 (TC-035), tuż poniżej maksimum (TC-036) |
| Zgadywanie błędów | Wielkość liter w danych logowania (TC-009, TC-010), dostęp przez bezpośredni adres bez logowania (TC-011), zamówienie z pustym koszykiem (TC-025) |
| Przejścia między stanami (proste) | Wylogowanie (TC-012), zachowanie zawartości koszyka między stronami (TC-024) |
| Testowanie scenariuszowe | Przepływ składania zamówienia od koszyka do potwierdzenia (TC-030 do TC-033) |

## Plan testów

Plan testów opisuje zakres, podejście, środowisko, kryteria rozpoczęcia i zakończenia, zarządzanie defektami i ryzyka: [Plan_testow_PL.md](Plan_testow_PL.md) (wersja angielska: [Test_plan_EN.md](Test_plan_EN.md)).

## Status

Projekt obejmuje analizę i projektowanie testów. Wszystkie 36 przypadków testowych ma obecnie status *Nie wykonano*, a kolumna *Status* jest przygotowana do zapisywania wyników wykonania.

## Uwagi

- Oczekiwane wyniki z przykładowym komunikatem (oznaczone "np.") wskazują rodzaj oczekiwanego komunikatu. Dokładna treść na działającej stronie może się różnić.
- Strona demo może zmieniać się w czasie, więc faktyczne zachowanie może odbiegać od oczekiwanego w momencie wykonania testów.
- Liczba produktów w sklepie (6) jest założeniem użytym w wymaganiu CRT-05.

## Autor

Adrian Kiliś | Tester QA | [LinkedIn](https://www.linkedin.com/in/adrian-kili%C5%9B-251284341)

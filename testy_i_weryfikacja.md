# Testy i weryfikacja

## Tabela wymagań

| Wymaganie | Działa? | Dowód / test |
|---|---|---|
| Dane w tablicach NumPy | Tak | `NAZWY` ma wymiar 1D, `STATYSTYKI` ma wymiar 2D |
| Walidacja wymiarów i liczby postaci | Tak | Testy błędnej liczby kolumn i jednej postaci |
| Unikatowe nazwy | Tak | Test duplikatu nazw oczekuje `ValueError` |
| Odrzucanie NaN, nieskończoności i liczb ujemnych | Tak | `np.isfinite` oraz testy walidacji |
| Normalizacja min-max | Tak | Test sprawdza kolumny zmienne i stałe |
| Obsługa kolumn stałych | Tak | Stała kolumna daje same zera |
| Ważony wynik wektorowy | Tak | `normalizuj(dane) @ WAGI` |
| Role z priorytetem ofensywy | Tak | `np.select` z ofensywą jako pierwszym warunkiem |
| Stabilny ranking malejący | Tak | `np.argsort(-sila, kind="stable")` |
| Filtrowanie maską logiczną | Tak | Trzy warunki połączone operatorem `&` |
| Min/średnia/max statystyk | Tak | `np.min`, `np.mean`, `np.max` dla każdej kolumny |
| Macierz pojedynków | Tak | Test przekątnej 0.5 i symetrii dopełniającej |
| Średnia szansa bez walki z samym sobą | Tak | Od sumy wiersza odejmowane jest 0.5 |
| Eksport CSV | Tak | Separator `;`, `utf-8-sig`, nagłówki i 8 rekordów |
| Automatyczne testy | Tak | Funkcja `testy()` uruchamiana przed raportem |

## Dwie korekty promptów — uzupełnij po rzeczywistym eksperymencie

Nie wpisuj fikcyjnych niepowodzeń. Po wykonaniu promptów w nowej rozmowie zanotuj dwa przypadki, w których odpowiedź AI była niepełna lub test wykrył błąd. Poniżej są gotowe formaty do uzupełnienia.

### Korekta 1 — kolumna stała
- Pierwotny prompt: Prompt 3.
- Rzeczywisty problem w odpowiedzi AI: [wpisz, co faktycznie zrobił model; np. wystąpiło dzielenie przez zero].
- Test, który wykrył problem: macierz testowa z co najmniej jedną kolumną o identycznych wartościach.
- Doprecyzowany prompt: „W normalizacji obsłuż kolumny, w których maksimum jest równe minimum. Nie wykonuj dzielenia przez zero. Użyj `np.divide` z tablicą wynikową wypełnioną zerami i parametrem `where`, tak aby stała kolumna po normalizacji zawierała same zera. Dodaj test automatyczny”.

### Korekta 2 — pojedynki i średnia szansa
- Pierwotny prompt: Prompt 6.
- Rzeczywisty problem w odpowiedzi AI: [wpisz, co faktycznie zrobił model; np. uwzględnił walkę postaci z samą sobą w średniej].
- Test, który wykrył problem: sprawdzenie przekątnej macierzy oraz ręczne porównanie średniej z sumą prawdopodobieństw dla pozostałych postaci.
- Doprecyzowany prompt: „Ustaw przekątną macierzy pojedynków na 0.5, ale nie traktuj tej wartości jako wyniku walki z inną postacią. Średnią szansę oblicz jako `(suma_wiersza - 0.5) / (liczba_postaci - 1)`. Dodaj test sprawdzający przekątną i zależność `P(i,j) + P(j,i) = 1`”.

## Wyniki uruchomienia
Po uruchomieniu programu wpisz rzeczywiste wyniki:
- Polecenie: `python analizator_rpg.py`
- Wynik: [wklej informację o poprawnym zakończeniu i fragment rankingu]
- CSV: [potwierdź istnienie pliku, nagłówki, separator oraz 8 rekordów danych]

## Rzeczywiste uruchomienie wersji referencyjnej

Polecenie: `python analizator_rpg.py` — zakończone kodem 0.

```text
=== RANKING POSTACI RPG ===
1. Berserker    | Szturmowiec   | siła: 0.535 | średnia szansa: 64.0%
2. Łotrzyk      | Szturmowiec   | siła: 0.511 | średnia szansa: 58.8%
3. Paladyn      | Obrońca       | siła: 0.489 | średnia szansa: 54.0%
4. Mag          | Szturmowiec   | siła: 0.475 | średnia szansa: 50.9%
5. Łucznik      | Wszechstronny | siła: 0.459 | średnia szansa: 47.3%
6. Wojownik     | Obrońca       | siła: 0.454 | średnia szansa: 46.2%
7. Strażnik     | Obrońca       | siła: 0.450 | średnia szansa: 45.3%
8. Druid        | Wszechstronny | siła: 0.395 | średnia szansa: 33.5%
\n=== POSTACIE SPEŁNIAJĄCE WYMAGANIA ===
Berserker
\n=== STATYSTYKI GRUPY ===
HP        : min=75.0, średnia=110.0, max=155.0
Atak      : min=18.0, średnia=32.0, max=44.0
Obrona    : min=6.0, średnia=14.0, max=26.0
Szybkość  : min=5.0, średnia=12.2, max=21.0
\nZapisano: raport_postaci.csv
```

CSV został wygenerowany przez program. Sprawdź go jeszcze w arkuszu kalkulacyjnym przed oddaniem.

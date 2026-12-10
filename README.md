# Analizator balansu postaci RPG

Projekt przebudowuje prosty program porównujący postacie RPG w kierunku wektorowej analizy z wykorzystaniem NumPy.

## Uruchomienie

Wymagany Python 3 oraz NumPy.

```bash
python -m pip install numpy
python analizator_rpg.py
```

Program wyświetla ranking, przypisane role, filtrowanie i statystyki grupy. Tworzy również `raport_postaci.csv` w bieżącym katalogu.

## Pliki
- `01_kod_poczatkowy.py` — kod bazowy przekazany modelowi.
- `analizator_rpg.py` — referencyjna implementacja końcowa.
- `prompty.md` — sekwencja promptów do eksperymentu.
- `testy_i_weryfikacja.md` — tabela wymagań i dokumentacja testów.
- `raport_postaci.csv` — przykładowy raport wygenerowany przez program.

## Uwaga dotycząca metody wykonania zadania
Aby spełnić procedurę nauczyciela, należy w nowej rozmowie przekazać modelowi wyłącznie wersję A, a następnie użyć promptów po kolei. Plik `analizator_rpg.py` jest referencyjną implementacją funkcjonalności, a nie dowodem, że eksperyment promptowania został już przeprowadzony. Po eksperymencie zastąp go kodem uzyskanym od modelu, jeśli jest poprawny, i uzupełnij rzeczywiste wyniki oraz korekty.

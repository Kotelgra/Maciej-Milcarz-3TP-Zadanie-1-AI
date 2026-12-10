# Prompty do przebudowy analizatora balansu RPG

## Zasady eksperymentu
W nowej rozmowie z modelem AI wklej wyłącznie zawartość pliku `01_kod_poczatkowy.py`.
Nie pokazuj modelowi rozwiązania docelowego ani kodu z innych materiałów. Następnie wysyłaj poniższe prompty po kolei. Po każdej odpowiedzi zachowuj kod i sprawdzaj, czy program nadal się uruchamia.

## Prompt 1 — zmiana reprezentacji danych
Przebuduj sposób przechowywania danych postaci. Zamiast listy słowników zastosuj dwie tablice NumPy: `NAZWY` jako jednowymiarową tablicę nazw oraz `STATYSTYKI` jako dwuwymiarową tablicę liczb typu `float`. Zachowaj kolejność postaci i kolejność kolumn: HP, atak, obrona, szybkość. Dodaj tablicę `WAGI` z wartościami 0.20, 0.40, 0.25, 0.15 oraz etykiety kolumn. Na tym etapie nie dodawaj jeszcze rankingu ani eksportu. Sprawdź kształt macierzy i zgodność liczby nazw z liczbą wierszy. Zwróć kompletny, uruchamialny plik.

## Prompt 2 — walidacja danych wejściowych
Dodaj funkcję `waliduj(nazwy, dane)`. Ma zgłaszać `ValueError`, gdy macierz nie jest dwuwymiarowa, ma inną liczbę niż 4 kolumny, liczba wierszy nie odpowiada liczbie nazw, są mniej niż 2 postacie, nazwy się powtarzają albo statystyki zawierają NaN, nieskończoność lub wartości ujemne. Nie zmieniaj danych po cichu i nie zastępuj błędnych wartości. Dodaj wywołanie walidacji przed obliczeniami. Sprawdź co najmniej: poprawne dane, duplikat nazwy, wartość ujemną i NaN.

## Prompt 3 — normalizacja i ważona siła
Dodaj funkcję normalizującą metodą min-max osobno dla każdej kolumny. Dla każdej kolumny odejmij minimum i podziel przez rozstęp (maksimum minus minimum). Zabezpiecz przypadek kolumny stałej: wynik tej kolumny ma składać się z zer, bez dzielenia przez zero. Następnie oblicz siłę wszystkich postaci wektorowo, mnożąc znormalizowaną macierz przez wektor wag. Nie używaj pętli po postaciach. Sprawdź, że wynik ma jeden element na postać, jest skończony i mieści się w przedziale 0–1.

## Prompt 4 — role oraz ranking
Dodaj funkcję przypisującą role na podstawie surowych statystyk. Postać jest „Szturmowcem”, gdy atak >= 35 i szybkość >= 12. W przeciwnym razie jest „Obrońcą”, gdy HP >= 120 i obrona >= 18. Pozostałe postacie otrzymują rolę „Wszechstronny”. Zachowaj tę kolejność priorytetów. Utwórz ranking malejąco według siły, z zachowaniem pierwotnej kolejności przy remisie (stabilne sortowanie). Wyświetl miejsce, nazwę, rolę i siłę. Sprawdź, że ranking zawiera każdą postać dokładnie raz.

## Prompt 5 — filtrowanie i statystyki grupy
Dodaj filtrowanie za pomocą maski logicznej NumPy. Wybierz postacie spełniające jednocześnie warunki: HP >= 100, szybkość >= 10 oraz obliczona siła >= 0.45. Wyświetl nazwy wybranych postaci albo komunikat „Brak”, jeśli wynik jest pusty. Dodaj statystyki każdej kolumny: minimum, średnia i maksimum. W obliczeniach używaj funkcji NumPy, a etykiety kolumn pobieraj z wcześniej zdefiniowanej krotki. Przetestuj także maskę, która nie wybiera żadnej postaci.

## Prompt 6 — macierz pojedynków i średnie szanse
Dodaj funkcję wyliczającą macierz prawdopodobieństw pojedynków na podstawie wektora siły. Dla pary i,j oblicz różnicę siła[i] - siła[j], a następnie zastosuj funkcję logistyczną `1 / (1 + exp(-8 * różnica))`. Ustaw przekątną macierzy na 0.5. Nie twórz pętli po parach. Średnią szansę wygranej każdej postaci oblicz jako sumę jej wiersza pomniejszoną o 0.5, podzieloną przez liczbę pozostałych postaci. Nie uwzględniaj pojedynku postaci z samą sobą. Sprawdź, że przekątna wynosi 0.5, a dla każdej pary P(i,j) + P(j,i) = 1.

## Prompt 7 — raport, CSV i testy
Dodaj eksport rankingu do pliku `raport_postaci.csv` z użyciem modułów `csv` i kodowania `utf-8-sig`. Użyj separatora średnikowego. Nagłówki mają brzmieć: Miejsce, Postać, Rola, Siła, Średnia szansa wygranej. Zapisuj wiersze w kolejności rankingu; siłę formatuj do 4 miejsc po przecinku, a szansę jako procent z 2 miejscami. Dodaj automatyczne testy funkcji normalizacji (w tym kolumny stałej) i macierzy pojedynków. Uruchom testy przed wyświetleniem raportu. Zadbaj, aby uruchomienie pliku tworzyło CSV w bieżącym katalogu. Zwróć kompletny kod, bez pomijania wcześniejszych funkcji.

## Prompt 8 — kontrola końcowa i odporność
Przejrzyj cały program pod kątem błędów logicznych i przypadków brzegowych. Nie usuwaj wymagań z wcześniejszych promptów. Sprawdź: mniej niż dwie postacie, złą liczbę kolumn, zduplikowane nazwy, ujemne liczby, NaN, nieskończoność, kolumnę stałą, remis w rankingu, symetrię prawdopodobieństw oraz poprawność nagłówków i liczby wierszy CSV. Jeśli znajdziesz problem, popraw go i wyjaśnij konkretnie, jaki test wykrywał błąd. Zachowaj wektoryzację obliczeń NumPy.

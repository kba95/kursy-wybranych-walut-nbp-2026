# Analiza zmienności kursów EUR, USD i CHF w 2026 roku (dane NBP)

## Cel

Ten projekt ma na celu zbadanie jak zachowywały się te trzy waluty w okresie od 2 stycznia do 14 grudnia 2026 r. Pytanie badawcze: która waluta (EUR, USD, CHF) była w 2026 roku najbardziej zmienna względem złotego?

## Forma

Całe przedsięwzięcie zostało stworzone przy użyciu Pythona w postaci notebooku Jupyter.

## Dane

Dane tu wykorzystane zostały zebrane przez Narodowy Bank Polski. Pobrane zostały dzięki ogólnie dostępnemu API przez stronę [https://api.nbp.pl/](https://api.nbp.pl/). Użyta została Tabela A, która zawiera kursy średnie głównych walut publikowane w dni robocze.

## Metody

Metody wykorzystane w projekcie to: 

- biblioteka pandas, która umożliwiła zebranie danych w tabeli i zastosowanie miar statystycznych
- miary statystyczne jak współczynnik zmienności i odchylenie dziennych zmian
- biblioteka matplotlib, która zwizualizowała dane za pomocą wykresów

## Wyniki i wnioski

| Waluta | Współczynnik zmienności | Odchylenie standardowe dziennych zmian |
|--------|------------------------:|---------------------------------------:|
| EUR    | 1,69%                   | 0,23%                                  |
| USD    | **3,96%**               | **0,50%**                              |
| CHF    | 1,68%                   | 0,36%                                  |

Najbardziej zmienny okazał się dolar pod każdym z badanych względów. Jeżeli chodzi o dwie pozostałe waluty sprawa jest bardziej złożona, ponieważ współczynnik zmienności dla euro jak i franka jest niemal identyczny, natomiast badając odchylenie dziennych zmian widzimy, że frank był znacznie bardziej zmienny pod tym względem. 

![Procentowe zmiany kursów EUR, USD i CHF w 2026 roku](wykres_procent.png)

## Jak uruchomić

Żeby samodzielnie uruchomić trzeba posiadać Python 3 i zainstalowane biblioteki pandas, matplotlib i notebook (`pip install pandas matplotlib notebook`). Następnie w pobranym folderze uruchomić cmd i wpisać `python -m notebook`(macOS: `python3 -m notebook`). Następnie otworzyć plik `NBP.ipynb` i uruchomić wszystkie komórki.

## Plany

Planowane jest dodanie wersji z użyciem SQL.




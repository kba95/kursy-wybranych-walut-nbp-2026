# Analiza zmienności kursów EUR, USD i CHF w 2026 roku (dane NBP).
Ten mały projekt ma na celu zbadanie jak zachowywały się te trzy waluty w okresie od pierwszego notowania w 2026 roku, 
czyli 2 stycznia do momentu tworzenia tego projektu 14 grudnia tego samego roku. Pytanie badawcze: która waluta (EUR, USD, CHF) była w 2026 roku najbardziej zmienna względem złotego.

Całe przedsięwzięcie zostały stworzone przy użyciu pythona w postaci jupyter notebook'a.

Dane tu wykorzystane zostały zebrane przez Narodowy Bank Polski. Pobrane zostały dzięki ogólnie dostępnemu api przez stronę [https://api.nbp.pl/](https://api.nbp.pl/). Użyta została Tabela A, która zawiera kursy średnie głównych walut publikowane w dni robocze.

Metody wykorzystane w projekcie to: 
- biblioteka pandas, która umożliwiła zebranie danych w całość i zastosowanie miar statysycznych i wizualizację w postaci tabel
- miary statystyczne jak współczynnik zmienności i odchylenie dziennych zmian
- biblioteka matplotlib, która zwizualizowała dane na wykresach





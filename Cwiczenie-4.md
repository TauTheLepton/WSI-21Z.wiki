**Program z moją implementacją tego ćwiczenia znajduje się w pliku `cw4.py`**

# Polecenie

Ćw 4. (7 pkt), data oddania: do 06.12.2021 - Regresja i klasyfikacja

Zaimplementować naiwny klasyfikator Bayesa (Gaussowski).
Do eksperymentów wykorzystać zbiór danych dot. [jakości wina](https://archive.ics.uci.edu/ml/datasets/Wine+Quality).

(w celu urozmaicenia dla mnie/prowadzącego/sprawdzającego dokumentacje: parzysty numer indeksu studenta = czerwone wino, nieparzysty = białe wino)

Do weryfikacji jakości modelu wykorzystać:
- k-krotną walidację krzyżową (k=5)
- oraz podział na zbiór treningowy i testowy (60/40)
hint: dwa razy się zastanowić jaka jest finalna jakość modelu przy walidacji krzyżowej

Odpowiedzieć _**krótko, zwięźle**_ na pytania:
- Jakiego podzbioru danych (z tych którymi dysponujemy) użyjemy do zbudowania docelowego modelu na potrzeby klasyfikowania nowych próbek (czyli dla tych dla których budujemy klasyfikator)?
- Jak zinterpretować różnice/brak różnic w wynikach z weryfikacji jakości modelu obu metod (k-krotna walidacja vs zbiór treningowy i testowy)

Wybrać odpowiednie miary oceny jakości modelu klasyfikatora argumentując wybór i wyniki przedstawić w tabeli.

Wyciągnąć wnioski dot. działania klasyfikatora, również w kontekście nowych próbek vs dane treningowe.

# Eksperymenty

Eksperymenty przeprowadziłem dla zbioru win białych znajdującego się w pliku `winequality-white.csv`.

Jakość modelu sprawdziłem podziałem na zbiór treningowy i testowy w proporcjach odpowiednio 60/40 oraz k-krotną walidacją krzyżową dla k=5.

Dla podziału na zbiór uczący i testowy uzyskałem skuteczność na poziomie ~26% i średni błąd (liczony tylko wtedy, kiedy klasyfikacja była nieprawidłowa) na poziomie ~1,568

Dla 5-krotnej walidacji krzyżowej uzyskałem skuteczność na poziomie ~28% i średni błąd (liczony tylko wtedy, kiedy klasyfikacja była nieprawidłowa) na poziomie ~1,687

Z ciekawości przeprowadziłem również eksperymenty dla zbiory win czerwonych, który był kilka razy mniejszy i wyniki były średnio o 10 punktów procentowych lepsze.

# Uwaga do implementacji

Nie wiem czemu moja implementacja nie daje lepszych wyników.
Sprawdziłem wszystkie indeksy, podziały zbiorów, pętle i obliczenia prawdopodobieństwa.
Wzory sprawdziłem z rożnymi źródłami i nic to nie zmieniło.
Sprawdziłem nawet wybrane odchylenia standardowe i średnie w arkuszu kalkulacyjnym i wyniki wychodziły takie same jak w moim programie.
Upewniłem się też, że wszystkie przekazywane dane są odpowiednio przycięte.
Niestety najwidoczniej znalezienie błędu w implementacji wykracza poza moje możliwości. 

# Wnioski

Algorytm nawet w mojej implementacji działa nieźle, bo z wyższą skutecznością niż losowanie (~14%), a normalnie powinien działać jeszcze lepiej.
Wyniki jakie za jego pomocą można uzyskać są zaskakująco dobre jak na taki prosty i wychodzący z błędnych założeń (o niezależności parametrów próbek) algorytm.

Do zbudowania najlepszego modelu najlepiej by było pobrać, proporcjonalnie do ich występowania z zbiorze początkowym, po równo próbek z każdej klasy.
Wtedy model nauczyłby się przewidywać każdej klasy na odpowiednim poziomie do jej częstości występowania.

W mojej implementacji średnia skuteczność 5-krotnej walidacji krzyżowej dawała średnio o 2 pkt procentowe lepsze wyniki (8%).
Najprawdopodobniej wynikało to z faktu, że model budował się częściowo na każdej części danych (wynikowo na wszystkich danych), a nie tylko na 60% tych danych.
Skutkowało to, średnio, lepszym dopasowaniem modelu do rzeczywistości i zależności zachodzącymi miedzy parametrami próbek.

K-krotna walidacja krzyżowa ma również tą zaletę, że model średnio jest lepiej dopasowany do wszystkich danych, ma więcej danych do uczenia, więc jeżeli testy by przeprowadzać na danych uczących to wyniki nie będą tak dużo lepsze jak na danych testowych.
Zostało to dobrze pokazane w ostatniej tabelce na tej stronie. 

**Metoda weryfikacji modelu: Zbiór treningowy i testowy (60/40)**

| Dane do testu | Skuteczność | Średni błąd |
| ----- | ----- | ----- |
| Dane testowe | ~26% | ~1.568 |
| Dane uczące | ~33% | ~1.496 |

**Metoda weryfikacji modelu: 5-krotna walidacja krzyżowa**

| Dane do testu | Skuteczność | Średni błąd |
| ----- | ----- | ----- |
| Dane testowe | ~28% | ~1.687 |
| Dane uczące | ~29% | ~1.659 |
**Programy z moją implementacją tego ćwiczenia znajdują się w folderze `cw6` i są to pliki `QLearning.py`, `Maze.py` i `main.py`**

# Polecenie

Ćw 6. (7 pkt), data oddania: do 17.01.2022 - Uczenie się ze wzmocnieniem

Zaimplementować algorytm Q-Learning.

Zebrać i przedstawić na wykresie liczbę wykonanych kroków i naliczoną karę/nagrodę w kolejnych epokach.

Problem do rozwiązania to znalezienie drogi z punktu 'S' do punktu 'F' w "labiryncie" / świecie z przeszkodami.

Rezultatem działania algorytmu powinna być ścieżka w postaci: (1,1)->(0,1)->...->(2,3) oraz ww. wykres.

Przykładowe mapy powinny być czytane na starcie programu z jakiegoś formatu np. ASCI (gdzie '#'-przeszkoda) np.:
```
 ....
 .S#.
 .##.
 ..F.
```
Można użyć dla urozmaicenia jakiegoś [generatora](https://www.dcode.fr/maze-generator) i dodać punkty startowy i końcowy, ale nie szaleć z wielkością
```
 ...#############
 ...#..S..#..#..#
 #..####..#..#..#
 #........#.....#
 #..#..#..#..#..#
 #..#..#.....#..#
 #..####..#..####
 #..#.F#..#.....#
 #..#..#######..#
 #.....#.........
 #############...
```

# Eksperymenty

Eksperymenty przeprowadziłem na różnych mapach wygenerowanych automatycznie za pomocą [generatora](https://www.dcode.fr/maze-generator).
Wszystkie mapy znajdują się w pliku `main.py` jako zmienne globalne, aby ich użyć w programie wystarczy zmienić zmienną `map_to_use` na wybraną mapę i zmienną `iterations` na wybraną przez nas liczbę iteracji i gotowe.

Zacząłem od najprostszej mapy, czyli `small_map`.
Włączyłem program dla 10'000 iteracji i otrzymałem optymalną ścieżkę, czyli:
> (1, 0), (2, 0), (3, 0), (3, 1), (3, 2)

Natomiast długości kolejnych znajdowanych ścieżek wyglądają następująco:

![small_map_4](https://media.discordapp.net/attachments/899315140661481532/932763375224619048/small_map_4.png)

W tym przypadku labirynt był na tyle mały, że ciężko było znaleźć złą ścieżkę, więc algorytm znalazł dobrą.

Kolejną próbą była mapa `medium_map3`.
Dla algorytmu z 10'000 iteracjami znaleziono bardzo mało ścieżek, więc najlepsza jest nieoptymalna i wygląda następująco:
> (1, 5), (1, 4), (1, 3), (2, 3), (3, 3), (3, 4), (3, 5), (3, 4), (3, 3), (3, 2), (3, 1), (4, 1), (5, 1), (5, 2), (5, 3), (5, 4)

Długości kolejnych znalezionych ścieżek wyglądają następująco:

![medium_map3_4](https://media.discordapp.net/attachments/899315140661481532/932764707083931668/medium_map3_4.png)

Dlatego też uruchomiłem program jeszcze raz, tym razem na 1'000'000 iteracji i otrzymane rozwiązanie jest dużo lepsze:
> (1, 5), (1, 4), (1, 3), (2, 3), (3, 3), (3, 2), (3, 1), (4, 1), (5, 1), (5, 2), (5, 3), (5, 4)

Ta ścieżka jest prawie optymalna, gdyby nie pierwszy ruch w prawo i wynikający z niego potem powrót na miejsce początkowe w lewo.

Długości kolejnych ścieżek dla tego wariantu zostały pokazane poniżej:

![medium_map3_6](https://media.discordapp.net/attachments/899315140661481532/932765431649935410/medium_map3_6.png)

Ostatnią próbą była mapa `medium_map4`.
Niestety dla niej program mój, nawet ustawiony na 10'000'000 iteracji, nie znajdował żadnej ścieżki.
Może to wynikać albo z faktu, że mapa jest za trudna, albo że jest zwyczajnie za duża jak na taką liczbę iteracji.
Próbowałem włączyć program dla większej liczby iteracji, ale wtedy nie doczekiwałem się zakończenia jego działania w rozsądnie krótkim czasie.

Dużego labiryntu z polecenia nazwanego u mnie w programie `big_map` próbowałem włączyć, ale zakończyło się to takim samym rezultatem jak dla `medium_map4`, co nie jest zaskoczeniem jako, że labirynt ten jest jeszcze większy.

# Wnioski

Algorytm ten działa zaskakująco dobrze.
Dla prostszych labiryntów bez problemu znajduje optymalną, albo prawie optymalną ścieżkę.
Niestety Dla większych i bardziej skomplikowanych labiryntów nie daje on już sobie rady.

Eksperymentowałem z różnymi wartościami dodawanymi do Q-tablicy.
Te, które produkowały najlepsze wyniki zostały przedstawione w poniższej tabeli:

| Dotarcie do celu | Wejście w ścianę | Krok w dobrą stronę | Krok w złą stronę|
| ----- | ----- | ----- | ----- |
| +100 | -100 | +1 | -1 |

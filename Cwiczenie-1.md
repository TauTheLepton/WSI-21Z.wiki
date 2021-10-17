### **Program z moją implementacją tego ćwiczenia znajduje się w pliku `gradinet.py`**

# Polecenie

Ćw 1. (7 pkt), data oddania: do 18.10.2021 - Zagadnienie przeszukiwania i podstawowe podejścia do niego

Zaimplementować metodę gradientu prostego dla funkcji jednej zmiennej.
Zbadać działanie metody w zależności od parametrów wejściowych:

- punkt startowy
- współczynnika uczenia

Eksperymenty przeprowadzić dla funkcji z jednym minimum oraz dla funkcji z minimum lokalnym, czyli np.:

- f(x) = x^2 + 3x + 8
- f(x) = x^4 - 5x^2 - 3x

Nie trzeba implementować liczenia pochodnej z funkcji wejściowej - podajemy jako już znaną funkcję,

hint: f(x) i ∇f(x) najlepiej przekazać jako argument funkcji np.:

- `lambda x: x ** 2`
- `lambda gx: 2 * gx`

# Eksperymenty

Eksperymenty zacząłem od szukania minimum poniższej funkcji dla różnych parametrów działania programu:

**f(x) = x^2 + 3x + 8**

Dla współczynnika uczenia się 0.1 i punktu startowego 10 minimum udało się znaleźć w 36 krokach, tak jak pokazałem na poniższym rysunku. 

![](https://cdn.discordapp.com/attachments/899315140661481532/899393692903809034/wielo_8_3_1_start_10_beta_01.png)

Dla współczynnika uczenia się 0.9 i punktu startowego równego 10 minimum udało się znaleźć w 46 krokach, tak jak na rysunku poniżej. 

![](https://cdn.discordapp.com/attachments/899315140661481532/899393711518134282/wielo_8_3_1_start_10_beta_09.png)

Dla współczynnika uczenia się 1 i punktu startowego równego 10 minimum nie udało się znaleźć. Program zakończył działanie tylko dlatego, że zastosowałem limit kroków. Na poniższym rysunku można zobaczyć przebieg działania programu. 

![](https://cdn.discordapp.com/attachments/899315140661481532/899395183442018345/wielo_8_3_1_start_10_beta_1.png)

Kolejnym etapem eksperymentów było użycie trudniejszej funkcji, czyli takiej, która poza minimum globalnym ma też minimum lokalne. Do tego celu wykorzystałem poniższą funkcję:

**f(x) = x^4 - 5x^2 - 3x**

Dla współczynnika uczenia się 0.1 i punktu startowego -2 udało się znaleźć minimum lokalne, ale nie globalne. Wynik otrzymałem po 9 krokach, tak jak pokazałem na rysunku poniżej. 

![](https://cdn.discordapp.com/attachments/899315140661481532/899398773111943229/wielo_0_-3_-5_0_1_start_-2_beta_01.png)

Dla współczynnika uczenia się 0.1 i punktu startowego 1 nie udało się znaleźć żadnego minimum, zadziałało ograniczenie liczby kroków. Przebieg działania programu można zobaczyć na poniższym rysunku. 

![](https://cdn.discordapp.com/attachments/899315140661481532/899399707305062470/wielo_0_-3_-5_0_1_start_1_beta_01.png)

Dla punktu startowego 2 działo się to samo co dla punktu startowego 1. 

Natomiast dla współczynnika uczenia się 0.01 i punktu startowego 1 już udało się znaleźć minimum globalne w 23 krokach, tak jak pokazałem to na poniższym rysunku. 

![](https://cdn.discordapp.com/attachments/899315140661481532/899400833932881940/wielo_0_-3_-5_0_1_start_1_beta_001.png)

Tak samo dla współczynnika uczenia się 0.01 i punktu startowego 3. 

![](https://cdn.discordapp.com/attachments/899315140661481532/899401820223451196/wielo_0_-3_-5_0_1_start_3_beta_001.png)

# Wnioski

Jak wynika z przeprowadzonych przeze mnie eksperymentów, metoda gradientu prostego skutecznie znajduje minimum lokalne (może również znajdować maximum). Jednak dzieje się tak tylko wtedy, kiedy dobrze dobierzemy współczynnik uczenia. Generalnie im mniejszy tym lepszy, ale nie może być za mały, bo wtedy nakładamy sobie niepotrzebnie dodatkowe obliczenia. Kiedy współczynnik ten weźmiemy za duży, to metoda przestaje być zbieżna i zaczyna dawać bezsensowne wyniki. 

Metoda będzie zbiegać do minimum (lub maximum) najbliższego do punktu startowego, więc punkt startowy determinuje do czego metoda będzie zbiegać. Jeżeli ustawimy go bliżej minimum globalnego niż jakiegokolwiek innego minimum, to wtedy metoda znajdzie to minimum globalne. Zwykle jednak jak używamy takiej metody to nie znamy funkcji badanej, więc chcemy znaleźć to minimum. Wtedy nie możemy mieć pewności, że minimum znalezione przez tą metodę jest globalne. 
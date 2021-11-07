**Program z moją implementacją tego ćwiczenia znajduje się w pliku `ewolucja.py`**

# Polecenie

Ćw 2. (7 pkt), data oddania: do 08.11.2021 - Algorytmy ewolucyjne i genetyczne

Zaimplementować algorytm ewolucyjny dla problemu minimalizacji funkcji n-zmiennych np. dwuwymiarowe:

(Można sobie zacząć impl. od wektora jedno-elementowego, funkcji x^2)

Wykorzystać selekcję turniejową i sukcesję elitarną.

Kryterium stopu: wystarczy na liczbę iteracji, ale można dodać inne.

Do krzyżowania użyć pełnej rekombinacji arytmetycznej (alfa=0.1):
```
child_1 = alfa * parent_1 + (1 - alfa) * parent_2
child_2 = alfa * parent_2 + (1 - alfa) * parent_1
```

Zastosować mutację gaussowską: `x += sigma * N(0, 1)`

Wyniki przedstawić na wykresach zależności:
- wartości f. celu w kolejnych iteracjach (na jednym wykresie dla różnych - wybranych parametrów np. typu populacji inicjalnej)
- czasu/wyniku działania algorytmu od liczby osobników w populacji (średnia z m.in. 3 wywołań dla wybranych parametrów)

Uruchomić kilka razy i wybrać najciekawsze wyniki do pokazania na wykresach testując algorytm dla różnych parametrów (bez wszystkich permutacji):
- populacja inicjalna: losowe osobniki, n-klonów
- rozmiar populacji: 10, 100, 500, 1000, ...
- siła mutacji: 0.1, 0.5, 2, ...
- rozmiar elity: 1, 10, ...

Zastanowić się krótko jak zmiana parametrów wpływa na wyniki/działanie algorytmu.

Program powinien umożliwiać prostą zmianę parametrów:
- liczba iteracji
- wielkość/typ populacji inicjalnej
- rozmiar turnieju
- rozmiar elity
- siła mutacji (sigma)
- prawdopodobieństwo mutacji
- funkcja celu (nie jako parametr ale w jednym miejscu na podst. tablicy parametrów)

# Eksperymenty

Wyjściowa konfiguracja parametrów:
- liczba iteracji: 10000
- typ populacji początkowej: równo rozdzieleni po przestrzeni przeszukiwań
- wielkość populacji: 20
- wielkość turnieju: 2
- wielkość elity: 1
- sigma: 0.1
- prawdopodobieństwo mutacji: 0.2
- alfa: 0.1
- populacja początkowa rozmieszczona na przestrzeni od -10 d0 10 na wszystkich wymiarach

## Eksperymenty zacząłem od szukania minimum poniższej funkcji dla różnych parametrów działania programu:

**f(x, y) = x^2 - 30x + y^2 - 30y + 450**

Dla domyślnych parametrów otrzymałem następujące wyniki:

- Punkt: [14.99044763 15.01434945]
- Wartość funkcji celu: 0.0002971543860894599

![](https://media.discordapp.net/attachments/899315140661481532/906906631340720158/Figure_4.png)

Dla domyślnych parametrów, ale ze zmienionym typem populacji na "wszystkie takie same" otrzymałem następujące wyniki:

- Punkt: [14.00539467 16.00539467]
- Wartość funkcji celu: 2.000058205022981

![](https://media.discordapp.net/attachments/899315140661481532/906907749986750494/Figure_5.png)

Jak widać wyniki są znacznie gorsze i algorytm praktycznie wcale nie przebadał przestrzeni okolicznej. 

## Następne eksperymenty polegały na przeszukaniu funkcji Rosenbrocka z parametrami a=1, b=100:

**f(x, y) = (a-x)^2 + b(y-x^2)^2**

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/Rosenbrock_function.svg/1920px-Rosenbrock_function.svg.png)

**Poszukiwany punkt to [1 1] a wartość funkcji celu wynosi 0**

Dla domyślnych parametrów otrzymałem następujące wyniki:

- Punkt: [-1.76499851  3.10920101]
- Wartość funkcji celu: 7.648839287609524

![](https://media.discordapp.net/attachments/899315140661481532/906910084641214514/Figure_6.png)

Dla domyślnych parametrów, ale ze zmienioną wielkością turnieju na 5 otrzymałem następujące wyniki:

- Punkt: [-0.46664739  0.23013954]
- Wartość funkcji celu: 2.1663804058980545

![](https://media.discordapp.net/attachments/899315140661481532/906911044188905512/Figure_7.png)

Jak widać wartość funkcji celu się zmniejszyła, a punkt jest bliżej docelowego minimum [1 1]

Dla domyślnych parametrów, ale ze zmienioną wielkością populacji do 200 otrzymałem następujące wyniki:

- Punkt: [0.5257672  0.18351034]
- Wartość funkcji celu: 1.0883244954747373

![](https://media.discordapp.net/attachments/899315140661481532/906917682350272552/Figure_8.png)

Wartość funkcji celu się znowu zmniejszyła, ale nie jest to jakaś duża różnica względem poprzednich parametrów, a algorytm liczył się zdecydowanie dłużej (w okolicy godziny) i zużył zdecydowanie więcej zasobów procesora jak i pamięci (około 9,5 GB)

Dla domyślnych parametrów, ale ze zmienioną wielkością elity na 3 otrzymałem następujące wyniki:

- Punkt: [-1.45181126  2.1376748 ]
- Wartość funkcji celu: 6.100892339409903

![](https://media.discordapp.net/attachments/899315140661481532/906918700752441364/Figure_9.png)

Tym razem algorytm zadziałał gorzej co widać po wartości funkcji celu

## Następne eksperymenty polegały na przeszukaniu "Bird Function" (funkcji ptasiej(?)):

![](https://media.discordapp.net/attachments/899315140661481532/906920524616192080/unknown.png)

![](https://media.discordapp.net/attachments/899315140661481532/906920772533100634/unknown.png)

**Poszukiwany punkt to [4.70104 ,3.15294] albo [−1.58214 ,−3.13024] a wartość funkcji celu wynosi −106.764537**

Dla domyślnych parametrów otrzymałem następujące wyniki:

- Punkt: [-8.64331883 -8.62173023]
- Wartość funkcji celu: -25.120457859576703

![](https://media.discordapp.net/attachments/899315140661481532/906925182843752518/Figure_10.png)

Dla domyślnych parametrów, ale ze zmienionym prawdopodobieństwem mutacji na 0.5 otrzymałem następujące wyniki:

- Punkt: [6.98575022 7.15621278]
- Wartość funkcji celu: 1.4915224041622737

![](https://media.discordapp.net/attachments/899315140661481532/906925239173259274/Figure_11.png)

Jak widać algorytm zadziałał dużo gorzej.

Dla domyślnych parametrów, ale ze zmienionym parametrem sigma na 0.4 otrzymałem następujące wyniki:

- Punkt: [-5.3551714  -5.59483807]
- Wartość funkcji celu: 1.7041437530270145

![](https://media.discordapp.net/attachments/899315140661481532/906926998239211530/Figure_12.png)

Algorytm zadziałał bardzo podobnie do poprzedniego przypadku. 

Dla domyślnych parametrów, ale ze zmienionym parametrem alfa na 0.5 otrzymałem następujące wyniki:

- Punkt: [2.89582976 4.95832976]
- Wartość funkcji celu: 5.116765783335121

![](https://media.discordapp.net/attachments/899315140661481532/906927472430415902/Figure_13.png)

Algorytm zadziałał bardzo podobnie do poprzedniego przypadku. 

# Wnioski

Jak wynika z przeprowadzonych przeze mnie eksperymentów, metoda gradientu prostego skutecznie znajduje minimum lokalne (może również znajdować maximum). Jednak dzieje się tak tylko wtedy, kiedy dobrze dobierzemy współczynnik uczenia. Generalnie im mniejszy tym lepszy, ale nie może być za mały, bo wtedy nakładamy sobie niepotrzebnie dodatkowe obliczenia. Kiedy współczynnik ten weźmiemy za duży, to metoda przestaje być zbieżna i zaczyna dawać bezsensowne wyniki. 

Metoda będzie zbiegać do minimum (lub maximum) najbliższego do punktu startowego, więc punkt startowy determinuje do czego metoda będzie zbiegać. Jeżeli ustawimy go bliżej minimum globalnego niż jakiegokolwiek innego minimum, to wtedy metoda znajdzie to minimum globalne. Zwykle jednak jak używamy takiej metody to nie znamy funkcji badanej, więc chcemy znaleźć to minimum. Wtedy nie możemy mieć pewności, że minimum znalezione przez tą metodę jest globalne. 

***

***

***

**DUMP**

![](https://media.discordapp.net/attachments/899315140661481532/904424334205001728/Figure_1.png)

Punkt -1.64594916 -3.0671146; 500000 iteracji

![](https://media.discordapp.net/attachments/899315140661481532/904426480883343470/Figure_2.png)

Punkt 4.59689873 3.24661434; 100000 iteracji

### Bird function
![](https://media.discordapp.net/attachments/899315140661481532/904887832336826368/Figure_3.png)

Wynik:
- Wartość funkcji celu -100.19841067696385
- Punkt 4.53773806 3.30424548

Parametry algorytmu: 

1000000 iteracji; populacja początkowa rozmieszczona równo po przestrzeni; rozmiar populacji 20; wielkość turnieju 3; wielkość elity 2; sigma 0.1; prawdopodobieństwo mutacji 0.2; alpha 0.1; początek zakresu populacji początkowej -10; koniec zakresu populacji początkowej 10
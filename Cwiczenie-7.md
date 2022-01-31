**Program z moją implementacją tego ćwiczenia znajduje się w pliku `cw7.py`**

# Polecenie
Ćw 7. (7 pkt), data oddania: do 31.01.2022 - termin ostateczny - Modele bayesowskie

Napisać losowy generator danych działający zgodnie z rozkładem reprezentowanym przez daną sieć Bayes'a.

Sieć powinna opisywać zależności między zmiennymi losowymi (binarne: 0/1)

Na wejściu dany jest opis grafu połączeń/zależności między zmiennymi oraz tabele prawdopodobieństw warunkowych.

Format danych wejściowych jest dowolny, może być i z pliku .py, ale nie jako `new MyCustomFancyGraphClassThatIWillForgetHowToUseSoon(1, a, 2, 84)...` tylko raczej `{'a': 'b', ...}, {'a': [0, 1], 'b': [[0,1],[1,0]]...}`

Wygenerować X próbek np. w liczbie [100, 1000, 10000] i sprawdzić czy są zgodne z rozkładem.
Problem należy samemu zdefiniować, ale powinien zawierać kilka zmiennych i co najmniej jedną podwójną zależność, np.
            
```                
  Wysoki-w zrost ---> Problemy-ze-stawami ---> Zlamanie-obojczyka
                        ^
       Duza-waga -------/
```                
gdzie p-stwa:

 Wysoki-wzrost:  T=0.66, F=0.33

 Duza-waga:      T=0.2,  F=0.8

 Problemy-ze-stawami:
| Wysoki | Duza | Problemy |
| - | - | - |
| T | T | 0.9 |
| T | F    | 0.4|
| F | T    | 0.5|
| F | F    | 0.1|

 Zlamanie-obojczyka:
|Problemy | Zlamanie
| - | - 
|                      T        | 0.84
|                      F        | 0.3

# Eksperymenty
Eksperymenty przeprowadziłem dla zdefiniowanego wyżej problemu (jestem bardzo mało kreatywny).
Polegały one na zdefiniowaniu sieci Bayesa a następnie wygenerowania pewnej liczy próbek z prawdopodobieństwami zdefiniowanymi w sieci Bayesa.
Następnie problem ten definiowałem dla biblioteki liczącej prawdopodobieństwa wynikajuące z sieci Bayesa `pomegranate`.
Dla wygenerowanych próbek liczyłem jaka ich część posiada jakie wartości dla pewnej cechy (stosunek 1 i 0 do sumy) pod warunkiem, że reszta cech ma pewne podane konkretne wartości.

## Eksperyment 1
Zacząłem od sprawdzenia prawdopodobieństwa **złamania obojczyka** pod warunkiem **wysokiego wzrostu** i **problemów ze stawami** (reszta na fałsz).

Wyniki eksperymentów dla opisanego problemu dla różnej liczby wygenerowanych próbek:
| Liczba wygenerowanych próbek | Prawda | Fałsz |
| - | - | - |
| 100 | 0.9166666666666667 | 0.08333333333333334 |
| 1'000 | 0.8421052631578947 | 0.15789473684210525 |
| 10'000 | 0.8292914883499762 | 0.1707085116500238 |
| 100'000 | 0.8391905785587438 | 0.1608094214412562 |
| 1'000'000 | 0.8404216375531506 | 0.15957836244684942 |
| 10'000'000 | 0.8396924913256506 | 0.1603075086743494 |

Następnie sprawdziłem sprawdziłem podane prawdopodobieństwo warunkowe za pomocą biblioteki `pomegranate`:
| Prawda | Fałsz |
| - | - |
| 0.8399999999999997 | 0.1600000000000002 |

## Eksperyment 2
Potem sprawdziłem prawdopodobieństwo **dużej wagi** pod warunkiem **problemów ze stawami** (reszta na fałsz).

Wyniki eksperymentów dla opisanego problemu dla różnej liczby wygenerowanych próbek:
| Liczba wygenerowanych próbek | Prawda | Fałsz |
| - | - | - |
| 100 | - | - |
| 1'000 | 0.625 | 0.375 |
| 10'000 | 0.5423728813559322 | 0.45762711864406774 |
| 100'000 | 0.5790554414784395 | 0.4209445585215606 |
| 1'000'000 | 0.5555904851723777 | 0.44440951482762237 |
| 10'000'000 | 0.5554346688984203 | 0.4445653311015797 |

Tu również sprawdziłem podane prawdopodobieństwo warunkowe za pomocą biblioteki `pomegranate`:
| Prawda | Fałsz |
| - | - |
| 0.5555555555555558 | 0.4444444444444442 |

# Wnioski
Jak łatwo zauważyć z przeprowadzonych eksperymentów generator liczb losowych działa poprawnie.
Przy wyższej liczbie próbek, kiedy zaczyna działać prawo wielkich liczb, prawdopodobieństwo warunkowe wystąpienia konkretnej kombinacji jest prawie identyczne jak to policzone bezpośrednio z sieci Bayesa przez bibliotekę `pomegranate`.

Dla [pierwszego eksperymentu](#eksperyment-1) zadowalająca dokładność osiągnięta jest już dla 100'000 próbek.
Natomiast dla [drugiego eksperymentu](#eksperyment-2) zadowalająca dokładność jest osiągana dopiero przy 1'000'000 wygenerowanych próbkach.

Widać też, że [drugi przypadek](#eksperyment-2) był bardziej wymagający, ponieważ dla 1'000 próbek prawdopodobieństwo warunkowe jest zupełnie złe, a dla 100 próbek dana kombinacja w ogóle nie wystąpiła, więc i prawdopodobieństwa nie dało się policzyć.

Jednak przy większej liczbie próbek generator poradził sobie z wygenerowaniem odpowiednich próbek również i dla tego przypadku z odpowiednim prawdopodobieństwem, więc wynika z tego jasno, że działa on poprawnie dla rozbudowanych sieci posiadających, na przykład, podwójne zależności.
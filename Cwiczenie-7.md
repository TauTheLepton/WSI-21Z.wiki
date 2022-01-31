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

# Wnioski
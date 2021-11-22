**Program z moją implementacją tego ćwiczenia znajduje się w pliku `cw3.py`**

# Polecenie

Ćw 3. (7 pkt), data oddania: do 22.11.2021 - Dwuosobowe gry deterministyczne

Zaimplementować grę w kółko i krzyżyk na planszy 3x3 (choć warto NxM i k=4 [~connect4]) z użyciem algorytmu Minimax oraz przycinania alfa-beta.

Grać powinny ze sobą dwa AI z ustawianymi oddzielnie parametrami:
- głębokość przeszukiwania D
- czy włączone przycinanie
- czy losuje swój ruch (przeprowadzić taką rozgrywkę: AI vs AI-losujący swój ruch)

Uruchomić program wielokrotnie dla różnych konfiguracji zbierając wyniki:
- liczba przeszukanych stanów gry każdego z graczy
- liczba remisów, zwycięstw/porażek gracza nr. 1

Odpowiedzieć krótko, zwięźle na pytania:
- Czy zaczynając zawsze tak samo (i z tymi samymi ustawieniami) przebieg rozgrywki jest deterministyczny?
- Czy można wygrać z komputerem? Jeżeli tak to kiedy?
- Czy jeżeli wiemy że przegramy/zremisujemy (nie wygramy) to czy taka gra może sprawiać przyjemność ;)?

Wyciągnąć wnioski dot. działania algorytmu na podstawie wyników i statystyk z uruchomionych gier.

Przykładowe!! konfiguracje CPU-1 vs CPU-2:
- (D=9, ab=False) vs (D=9, ab=False)
- (D=9, ab=False) vs (D=9, ab=True)
- (D=9, ab=False) vs (D=3, ab=False)
- (D=3, ab=False) vs (D=9, ab=True)
- (D=3, ab=False) vs (D=3, ab=False)
- (D=3, ab=False) vs (D=3, ab=True)
- (D=1, ab=False) vs (D=0, ab=False)

# Eksperymenty

Konfiguracje CPU-1 vs CPU-2:
- (D=9, ab=False) vs (D=9, ab=False) - pierwszy | po zmianie remis
- (D=9, ab=False) vs (D=9, ab=True) - pierwszy | po zmianie remis
- (D=9, ab=False) vs (D=3, ab=False) - pierwszy | po zmianie remis
- (D=3, ab=False) vs (D=9, ab=True) - pierwszy | po zmianie drugi
- (D=3, ab=False) vs (D=3, ab=False) - remis | po zmianie drugi
- (D=3, ab=False) vs (D=3, ab=True) - remis | po zmianie drugi
- (D=1, ab=False) vs (D=0, ab=False) - prawie zawsze wygrywa pierwszy, choć czasami też drugi | po zmianie tylko pierwszy albo remis

Adnotacja do _po zmianie_, dodałem w funkcji heurystycznej dodatkowe 5 punktów za to, że dany gracz wygrał, a nie tylko zremisował, bo wydawało mi się, że algorytm się wtedy lepiej zachowuje. 

# Wnioski

Na podstawie przeprowadzonych eksperymentów można stwierdzić, że algorytm MiniMax zachowuje się w sposób deterministyczny, można to też było wywnioskować z jego analizy, ale teraz mamy już pewność. Żaden element nie jest losowy, więc musi się zachowywać deterministycznie. Algorytm zachowuje się tak dobrze jak dużo wie, czyli jak daleko może przeszukać drzewo. Jeżeli więc dobierzemy głębokość przeszukiwania na 1, albo zadamy mu generowanie ruchów losowych to można z nim wygrać, ale jeżeli ustawimy głębokość na 2 albo i więcej to algorytm zawsze będzie potrafił zablokować nasz ruch kończący. Z tą świadomością gra z takim botem nie ma sensu, gramy przecież po to, żeby wygrać, albo się dobrze bawić, a z botem mamy pewność, że nie osiągniemy żadnego z powyższych. 

Wracając do pracy samego algorytmu to dodanie odcinania alfa-beta nie zmienia w algorytmie nic poza tym, że nie przeszukuje on części drzewa gdzie i tak wiemy, ze nie znajduje się optymalne rozwiązanie, wiec szukanie tam jest bezcelowe. 

Gra algorytmu podejmującego optymalne decyzje z algorytmem jedynie losującym ruchy jest bezsensowna, bo ten pierwszy zawsze wygra.
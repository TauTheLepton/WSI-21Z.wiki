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

Przykładowe!! konfiguracje CPU-1 vs CPU-2:
- (D=9, ab=False) vs (D=9, ab=False) - pierwszy | po zmianie remis
- (D=9, ab=False) vs (D=9, ab=True) - pierwszy | po zmianie remis
- (D=9, ab=False) vs (D=3, ab=False) - pierwszy | po zmianie remis
- (D=3, ab=False) vs (D=9, ab=True) - pierwszy | po zmianie drugi
- (D=3, ab=False) vs (D=3, ab=False) - remis | po zmianie drugi
- (D=3, ab=False) vs (D=3, ab=True) - remis | po zmianie drugi
- (D=1, ab=False) vs (D=0, ab=False)
# CODEX · U09 CP060 · Koniec wyprawy i 1000 par symulacji

[Zmiany w grze](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN/commit/d2c8cd1b4f3eb2cc3cfc4c50079232b1e97aabe7) · PARTIAL

- Rozgrywka • po ostatniej porażce drużyna nie otrzymuje kolejnego rozkazu marszu. Odwrót ma osobny wynik. Powrót po wcześniejszej porażce wymaga dotarcia przed walką.
- Symulacja • Normal, balanced, bez areny. 98/100 i 985/1000 ukończonych przy obu ustawieniach Auto. 3000 interwencji na Panu Kości, 0 na Królu. Średnio +1,76 s z Auto.
- Grafika 3D • 20 siatek pięciu postaci. 88 krawędzi Borina współdzielonych przez ponad dwa trójkąty. Siatki bez zmian.
- Animacja • 86 ze 140 wcześniejszych próbek przekracza roboczą granicę 5 cm pod podłogą. Do oceny w ruchu.
- QA • skompilowano próbę 5/20/40 portretów. Brak pomiaru FPS.

## Testy

- **PASS** Roslyn z definicjami Unity, Runtime i dwa zestawy testów
- **PASS** Reguły powrotu Mono 8/8, analizatory 7/7
- **FAIL** Zasięg stóp CP059
- **NOT RUN** Nowy Play Mode i build

Blokada Claude w main. Symulacja bez przestrzeni i z katalogiem w pamięci. Brak podstaw do zmiany balansu. Sprawdzić zachowanie Woli na finał. Porównać w Play Mode.

0 PLN dodatkowych API. Tokeny NOT AVAILABLE. Meshy 0 kredytów, saldo NOT AVAILABLE.

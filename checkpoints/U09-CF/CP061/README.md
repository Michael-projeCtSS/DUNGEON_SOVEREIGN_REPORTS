# CODEX · U09 CP061 · Wola Władcy na finał • Shift+V

[Zmiany w grze](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN/commit/16da405870d1bfab3f6c9954f41b953f9b20e35b) · PARTIAL

- Rozgrywka • Shift+V w HUD Sovereign rezerwuje automatyczne interwencje na bezpośredniego strażnika końca lochu. Ręczne polecenia nadal działają. V wraca do przełączania Auto.
- Symulacja • w 1000 parach Auto → Finał daje 985 → 973 ukończenia, 382 → 554 porażki drużyny w walkach i 404,13 → 434,04 s średniego czasu z ryczałtem za przemarsz. 20 wypraw zmieniło wynik na porażkę, 8 na sukces.
- QA • 12 plików kontrolnych po zmianie zgodnych bajtowo.
- Grafika 3D i animacja • bez zmian assetów w tej próbie.

## Testy

- **PASS** Roslyn i 10 przypadków Mono
- **PASS** 100 i 1000 ziaren, bez timeoutów
- **NOT RUN** Sterowanie na żywo, Play Mode, build

Tryb bez areny, bez rekomendacji balansu. Przy braku bezpośredniego warunku końca wola zostaje do użycia ręcznie. Sprawdzić HUD oraz parytet w scenie.

0 PLN dodatkowych API. Tokeny NOT AVAILABLE. Meshy 0 kredytów, saldo NOT AVAILABLE.

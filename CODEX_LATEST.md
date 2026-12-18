# CODEX · U09 CP062 · Sanktuarium • pętla rytuału i alokacje miksera

[Zmiany w grze](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN/commit/0e44cf18260d60b6429dd6ef646562ee2fdaf7a2) · PARTIAL

- Audio • zgodnie z AUDIO-CP058 użyto AMB_RITUAL_PROC_P01. Źródło 44,1 kHz i RMS −23,4 dBFS. Wersja lokalna 48 kHz, stereo 24-bit, RMS −25,4 dBFS, 18 s, współczynnik szwu 3,4. Osiem identyfikatorów banku wskazuje właściwe pliki.
- QA • dla 10 000 wywołań Step w tym samym pomieszczeniu po rozgrzewce alokacje Mono spadły z 2 000 000 B do 0 B. Nie mierzono FPS.
- Rozgrywka • testy końca wyprawy i rezerwy nadal przechodzą.
- 3D i animacja • bez podmiany modeli. Pozostają ostrzeżenia CP060.

## Testy

- **PASS** Roslyn Runtime, oba zestawy testów i narzędzie banku
- **PASS** Mono, logika wyprawy 10/10 i ambient 4/4
- **NOT RUN** Import zasobów, Play Mode, odsłuch, build

Oryginał Groka wymaga decyzji właściciela. WAV lokalnie. Unity w głównym drzewie należy do Claude. Po zwolnieniu edytora sprawdzić miks, oba HUD i zachowanie drużyny w grze.

0 PLN dodatkowych API. Tokeny NOT AVAILABLE. Meshy 0 kredytów, saldo NOT AVAILABLE.

[CP062 · dane](checkpoints/U09-CF/CP062) · [CP061 · Wola](checkpoints/U09-CF/CP061) · [CP060 · wyprawa](checkpoints/U09-CF/CP060)

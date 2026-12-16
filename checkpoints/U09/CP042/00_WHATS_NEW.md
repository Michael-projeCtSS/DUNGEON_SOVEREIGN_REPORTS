# Co nowego · CP042 · U09

_Wygenerowano 2026-12-16T16:23:51+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T16:23:51+00:00; poprzedni checkpoint CP041. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] WalkPerf -dsProfile: okna profilera binarnego w buildzie; build_perf --profile/--no-sample/--fullscreen
- [Claude] Analiza hierarchii klatek (U09ProfileHitches) i alokacji GC
- [Claude] Sonda A/B portretu z peleryną i bez (U09PortraitCloth)
- [Claude] Poprawka PortraitStudio.Strip, znaczniki DS.* w strumieniowaniu, starcie walki i runnerze
- [Claude] Pomiary BEFORE / AFTER / AFTER2 w buildzie 1080p i 1440p, 5/20/40 bohaterów

## Naprawione błędy
- ISS-007 (P2): przycięcie klatek w walce z Królem Śmierci (portret klonował PhysX Cloth)

## Tymczasowe (do wymiany)
NOT AVAILABLE

## Nowo wykryte problemy
- ISS-013 (P3): pik startowy 84–134 ms w 5–8 s buildu (Plac) i rzadkie losowe oczekiwania present/DXGI 25–40 ms

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Bez nowych decyzji. Otwarte: PD-003, PD-004, PD-005, PD-006, PD-007, PD-009, PD-010, PD-011

## Koszt ostatniego checkpointu
72.79 PLN (hipotetyczna wartość tokenów, od CP041). CP042 ≈ 72,79 PLN hipotetycznej wartości tokenów Claude (3334,88 − 3262,09); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów; wartość kumulatywna projektu 3334,88 PLN

## Następne zadania
- [Claude] OPERATION VISUAL OVERHAUL: VIS-01 analiza 10 koncepcji UI (gotowa), VIS-02/03 trzy prototypy HUD w Unity na żywych danych
- [Claude] VIS-04 system UI: ikony i materiały z lokalnego FLUX, ramki frakcji 9-slice
- [Codex] pakiet CF-04 (integracja wstrzymana do dostawy)

## Nowe modele, grafiki i nagrania (1)
- [CP042 · Przycięcia klatek BEFORE / AFTER](media/unity/cp042_CP042_HITCH_BEFORE_AFTER.webp) — unity

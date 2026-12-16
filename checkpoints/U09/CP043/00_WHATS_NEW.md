# Co nowego · CP043 · U09

_Wygenerowano 2026-12-16T16:45:48+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T16:45:48+00:00; poprzedni checkpoint CP042. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] SovHud (układy A/B/C) i SovElements (komponenty), USS wspólny + 3 układy + kit frakcji
- [Claude] Ikony FLUX: 92 warianty → 46 wybranych technicznie; 16 tekstur materiałów
- [Claude] Generator ramek 9-slice 3 frakcji (panel, konsola, boss, portret, minimapa, narożnik, przyciski 8 stanów, paski)
- [Claude] Sonda U09VisHud: ta sama klatka walki z Królem – bez HUD, obecny HUD, A/B/C × 3 frakcje, 1080p i 1440p
- [Claude] Decision Center: karta PD-003 z nowymi prototypami, motywy CP036 archiwalne; dyrektywa w DECISIONS.md

## Naprawione błędy
- Prototyp: ramki 9-slice zasłaniały portrety (skala slice per komponent)
- Prototyp: fałszywy ślad obrażeń na świeżo zbudowanych paskach
- Ramka bossa: gniazdo herbu rozciągnięte przez 9-slice usunięte

## Tymczasowe (do wymiany)
- Władca bez modelu – w układzie B pieczęć zamiast portretu
- Domyślny font UI Toolkit – kandydaci OFL wymagają zgody właściciela na pobranie
- Ikony kamery/pauzy jako znaki tekstowe (brak dedykowanych ikon)

## Nowo wykryte problemy
- Wydajność HUD V2 w buildzie NOT RUN (pomiar w edytorze przy wstrzymanej grze niemiarodajny)
- Ikona boss_phase ma drobny artefakt podpisu FLUX w rogu – do wymiany przy wyborze kierunku

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- PD-003 (HUD): wybór A / B / C / MIX i motywu frakcji – karta w zakładce DECISIONS
- Zgoda na pobranie fontu OFL do nagłówków (opcjonalnie)
- Pozostałe otwarte: PD-004, PD-005, PD-006, PD-007, PD-009, PD-010, PD-011

## Koszt ostatniego checkpointu
21.26 PLN (hipotetyczna wartość tokenów, od CP042). CP043 ≈ 21,25 PLN hipotetycznej wartości tokenów Claude (3356,13 − 3334,88); faktyczny dodatkowy koszt API 0 PLN; FLUX lokalnie 0 PLN; Meshy 0 kredytów; wartość kumulatywna projektu 3356,13 PLN

## Następne zadania
- [Claude] VIS: film z Play Mode trzech układów, pomiar HUD V2 w buildzie Windows
- [Claude] Faza B: przegląd modeli i raportu Codexa (tylko odczyt), podział pracy per model
- [Claude] VIS-05: żywe portrety – reakcje (mrugnięcie, ruch głowy) i budżet dla rajdu

## Nowe modele, grafiki i nagrania (4)
- [CP043 · HUD V2 A/B/C · 1080p](media/unity/cp043_VIS_HUD_V2_ABC_1080.webp) — unity
- [CP043 · HUD V2 A/B/C · 1440p](media/unity/cp043_VIS_HUD_V2_ABC_1440.webp) — unity
- [CP043 · Motywy frakcji](media/unity/cp043_VIS_HUD_V2_FACTIONS.webp) — unity
- [CP043 · System komponentów UI](media/unity/cp043_VIS_UI_KIT.webp) — unity

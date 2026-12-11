# Co nowego · CP026 · U09

_Wygenerowano 2026-12-11T16:17:32+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-11T16:17:32+00:00; poprzedni checkpoint CP025. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- CombatSim (deterministyczny, krok 0,1 s): zagrożenie, prowokacja, leczenie z maną, przerwania, uniki, fazy bossów, wściekłość, przywołania, interwencje Władcy; PartyExpedition: wyprawa, łup, porażka → odpoczynek → powtórka (maks. 3), nauka reakcji
- EncounterView: walka w Play Mode na NavMesh, animacje Attack/Cast/Hit/Death, dyski telegrafów (półprzezroczyste), paski HP, ramka bossa z paskiem rzucania, ramki drużyny z maną, panel Władcy z 3 decyzjami, dziennik walki
- Układ demo_vertical_slice w Architekcie (przycisk „Vertical slice”), walidacja układu bez błędów
- 6 testów EditMode walki (deterministyczność, tank trzyma bossa, leczenie, przerwania, interwencje Władcy, porażka i powtórka, cała wyprawa z łupem)
- ModularOutfit: przebudowa ciała zachowuje wszystkie poziomy Mesh LOD (wcześniej tylko LOD0) + test EditMode
- Masa B dla krasnoluda C w asemblerze (tools/blender/u09_tankc_assemble.py, MASS): wzrost wokół osi kości tułowia, szyi, ramion i ud; głowa, dłonie, stopy bez zmian; zbroja ponownie zarejestrowana i odsunięta od skóry
- Materiały zbroi bez nowych generacji: tools/art/u09_metal_wear.py – gładkość metalu 0,52–0,74 → 0,32–0,40, polerowane krawędzie i ornamenty, brud we wgłębieniach, skóra/tkanina ≤ 0,30; maska metalu dla hełmu i naramienników
- Profil broni „młot + tarcza”: 22 klipy ataku sklasyfikowane po torze dłoni na awatarze krasnoluda (8 z góry, 2 przekątne, 8 poziomych, 4 pchnięcia); atak tanka = najlepszy klip PASS z góry
- Strażnik Animation Factory: 51 kontrolerów i override'ów porównanych z audytem – 0 użyć klipów FAIL; bieg wspólnego kontrolera zamieniony z WARN na PASS; naprawiony osierocony override biegu tanka
- Pomiar kosztu renderowania 0/1/5/10/20/40 krasnoludów (draw calle, SetPass, trójkąty, czas klatki)
- Standard dopasowania włosów, brody i hełmu do różnych głów (docs/HAIR_BEARD_FITTING_STANDARD.md)

## Naprawione błędy
- Ciało pod ModularOutfit bez LOD → zachowane 12 poziomów LOD (62 128 → 64 trójkątów)
- Lustrzane odbicia zbroi (gładkość Meshy 0,6–0,74 na całej powierzchni)
- Klip miecza jako atak młota → klip uderzenia z góry wybrany pomiarem
- Bieg wspólnego kontrolera z oceną WARN (stopa 5–6 cm pod podłogą) → klip PASS
- Panel Władcy pokazywał „wola 0” poza bossami → budżet wyprawy i dopisek „tylko bossowie”

## Tymczasowe (do wymiany)
- Bohaterowie slice poza tankiem to istniejące modele U09 (HEALER, ROGUE, HUNTER, MAG) ze wspólnym kontrolerem
- Moby i bossowie slice to istniejące modele roboczych archetypów
- Animacje młota: najlepsze klipy z biblioteki (miecz i tarcza, uderzenie z góry); dedykowane klipy młota jeszcze nie powstały
- Wpływ Władcy w walce automatyczny w nagraniu (tryb demo); ręczne przyciski działają w Play Mode

## Nowo wykryte problemy
- Koszt renderowania: ok. 70 draw calli na krasnoluda (17 materiałów × przebiegi cieni); 40 postaci = 2807 draw calli – potrzebny atlas materiałów
- Zmiana masy krasnoluda umiarkowana; twarz B nie została przeniesiona – wymaga decyzji właściciela
- 8 użyć klipów WARN w kontrolerach (DS, QG – praca innych agentów nie zmieniona)
- Wydajność slice w edytorze przy ×6 niska (≈4 FPS skalowane) – pomiar buildu NOT RUN

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Ocena vertical slice (rytm, czytelność walki, rola Władcy)
- HERO-TANK-C po masie B (ART REVIEW REQUIRED): czy dalej zbliżać do B (twarz, krótsze nogi) lokalnym modelowaniem
- ACCEPT_ART należy wyłącznie do właściciela

## Koszt ostatniego checkpointu
68.88 PLN (hipotetyczna wartość tokenów, od CP025). CP026 ≈ 68,87 PLN hipotetycznej wartości tokenów (2561,97 − 2493,10); faktyczny dodatkowy koszt API 0 PLN; Meshy: 0 kredytów (bez nowych generacji – Blender i narzędzia lokalne), saldo 362

## Następne zadania
- Atlas materiałów krasnoluda (17 → 3) i LOD cieni; pomiar buildu
- Twarz i proporcje B lokalnie (Blender), krawędź czepca, kapsuła ucha, bokobrody wg standardu włosów
- Slice: dedykowani przeciwnicy nekropolii, ręczne sterowanie Władcy w nagraniu, dźwięk walki
- 13 odrzuconych głów + lip-sync na LowerFace; klipy młota (Blender) dla tanka

## Nowe modele, grafiki i nagrania (5)
- [CP026 · Vertical slice „Nekropolia” w Play Mode (×3)](media/videos/slice_CP026_VERTICAL_SLICE_x3.mp4) — videos
- [CP026 · Kadry vertical slice](media/comparisons/cp026_CP026_SLICE_FRAMES.webp) — comparisons
- [CP026 · HERO-TANK-C MOD w Play Mode: masa B, matowy metal, atak młotem z góry](media/videos/cp026_CP026_TANK_C_STATES.mp4) — videos
- [BEFORE/AFTER · HERO-TANK-C CP025 → CP026 (przód, 3/4, bok, tył)](media/comparisons/cp026_CP026_TANK_C_BEFORE_AFTER.webp) — comparisons
- [BEFORE/AFTER · materiały metalu HERO-TANK-C](media/comparisons/cp026_CP026_TANK_C_METAL_BEFORE_AFTER.webp) — comparisons

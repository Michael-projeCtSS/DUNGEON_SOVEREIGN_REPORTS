# Co nowego · CP035 · U09

_Wygenerowano 2026-12-16T09:03:03+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T09:03:03+00:00; poprzedni checkpoint CP034. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] EncounterView: OutlineMesh, telegraphOutline, kolor przez MaterialPropertyBlock (tworzony przy pierwszym użyciu)
- [Claude] CombatVfx: WardStyle A/B/C, BuildWard/PoseWard/PreviewWard, materiał na osłonę, światło jako obiekt potomny, Annulus, pieczęć
- [Claude] SfxCue.delay + kolejka opóźnionych dźwięków w SfxDirector; SfxDirectorCore.SpearFlight
- [Claude] Testy U09CombatFeedbackTests (2); narzędzia U09Cp035Vfx (zamrożona klatka), tools/report/vfx_boards.py; StopPlay rozdzielony na Run/Save
- [Claude] Graf: COM-04 PARTIAL + dowody; decyzja PD-010

## Naprawione błędy
- Miękka, słabo widoczna krawędź telegrafów
- Trafienie włóczni słyszalne przed dolotem pocisku
- Wspólny materiał osłon (zanikanie jednej zmieniało wszystkie)
- Zapis zamrożonego timeScale 0 do ProjectSettings przy wyjściu z Play Mode

## Tymczasowe (do wymiany)
- Wariant A pozostaje domyślny do decyzji PD-010
- Wypełnienie Nowej (krycie 0,38 + 0,22) mocno barwi bohaterów w środku – do oceny razem z wyborem wariantu

## Nowo wykryte problemy
- Tank przy prawej krawędzi kadru w momencie Nowej (kamera – CP036)
- Synchronizacja trafienia włóczni sprawdzona testem, nie nagraniem (włócznia pada tylko przy odciąganiu bossa)

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- PD-010: wariant Pancerza wiary A / B / C (lub MIX)
- Otwarte: PD-009, odsłuch V1/V2 miksu (CP034), PD-007, rotacja klucza Meshy, licencja SFX, PD-003 HUD

## Koszt ostatniego checkpointu
13.29 PLN (hipotetyczna wartość tokenów, od CP034). CP035 ≈ 13,29 PLN hipotetycznej wartości tokenów Claude (3155,89 − 3142,60); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów; wartość kumulatywna projektu 3155,89 PLN

## Następne zadania
- [Claude] CP036: kamera (drużyna przy krawędzi kadru w 120 s i przy Nowej), HUD A/B/C dla PD-003 bez zatwierdzania, typografia, UX
- [Grok] bez zmian (telegraph.warn, warianty, R03 włóczni)
- [Codex] bez zmian

## Nowe modele, grafiki i nagrania (2)
- [CP035 · Telegraf Nowej śmierci przed/po](media/comparisons/cp035_CP035_TELEGRAPH_OUTLINE_BEFORE_AFTER.webp) — comparisons
- [CP035 · Pancerz wiary A / B / C](media/concepts/cp035_CP035_FAITH_WARD_VARIANTS_ABC.webp) — concepts

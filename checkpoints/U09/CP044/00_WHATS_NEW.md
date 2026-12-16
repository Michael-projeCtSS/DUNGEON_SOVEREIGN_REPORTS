# Co nowego · CP044 · U09

_Wygenerowano 2026-12-16T17:09:02+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T17:09:02+00:00; poprzedni checkpoint CP043. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] Sonda U09HeroAudit (trójkąty, części, kości, kontrolery, klipy, brakujące ruchy)
- [Claude] ClassLoadouts + ClassLoadoutState + przełącznik F6; dane Resources/Presentation/ClassLoadouts.asset (U09BuildLoadouts)
- [Claude] Pakiety Mixamo Pro Longbow i Longbow Locomotion dodane do lokalnej, gitignorowanej biblioteki (bez redystrybucji)
- [Claude] Sonda U09LoadoutProbe: ta sama kamera, spoczynek i akcja, przed/po; tablica tools/report/loadout_board.py
- [Claude] Test U09ClassLoadoutTests (domyślnie wyłączone, wskazania na realne prefaby i broń)

## Naprawione błędy
NOT AVAILABLE

## Tymczasowe (do wymiany)
- Warstwa runtime jest tymczasowym mostem: po akceptacji mapowania Codex może przenieść je do własnych AOC/prefabów

## Nowo wykryte problemy
- Łuk bez cięciwy i strzały w animacji; łotrzyca ma tylko jeden nowy klip; block/dodge/turn/stagger nie mają stanów w kontrolerze współdzielonym (plik Codexa – do uzgodnienia)
- Ujęcie z kamery gry 1080p/1440p i nagranie Play Mode z F6: NOT RUN

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Bez nowych decyzji. Do oceny właściciela: podgląd wyposażenia klas (ART REVIEW REQUIRED). Otwarte: PD-003, PD-004, PD-005, PD-006, PD-007, PD-009, PD-010, PD-011

## Koszt ostatniego checkpointu
28.74 PLN (hipotetyczna wartość tokenów, od CP043). CP044 ≈ 28,75 PLN hipotetycznej wartości tokenów Claude (3384,88 − 3356,13); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów; wartość kumulatywna projektu 3384,88 PLN

## Następne zadania
- [Claude] Nagranie Play Mode walki z F6 i HUD V2 A/B/C; pomiar wydajności HUD V2 w buildzie
- [Claude] VIS-05 żywe portrety: mruganie, ruch głowy, reakcje low-HP/śmierć/cast, budżet dla rajdu
- [Codex] CF-11 animacje archetypów klas – mapowanie z CP044 do przejęcia w AOC Codexa po akceptacji

## Nowe modele, grafiki i nagrania (1)
- [CP044 · Wyposażenie i animacje klas PRZED / PO](media/unity/cp044_CP044_CLASS_LOADOUT_BEFORE_AFTER.webp) — unity

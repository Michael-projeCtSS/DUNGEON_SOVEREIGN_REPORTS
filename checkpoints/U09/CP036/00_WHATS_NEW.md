# Co nowego · CP036 · U09

_Wygenerowano 2026-12-16T09:30:08+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T09:30:08+00:00; poprzedni checkpoint CP035. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] NecropolisDirector: framingV2, safeLeft/Right, MaxZoomOut 1,7, SafeAreaForTheme
- [Claude] Sonda U09CamProbe (każda klatka, żywi bohaterowie, metryka z tolerancją), plansza tools/report/camera_board.py
- [Claude] HUD A/B/C na bieżącej klatce (U09HudCompare z CP030)
- [Claude] Graf: UI-04 PARTIAL + dowody

## Naprawione błędy
- Kamera w walce śledziła agentów nawigacji zamiast walczących postaci
- Bohaterowie przy bocznych krawędziach i poza ekranem
- Drużyna szersza/wyższa niż pas nie mieściła się w kadrze

## Tymczasowe (do wymiany)
- Motywy B i C nie mierzone sondą (NOT RUN) – obszar bezpieczny ustawiony z układu na zrzucie
- Typografia: dziennik walki i opisy przycisków Władcy są drobne w 1080p (ok. 9–10 px) – zmiana po decyzji PD-003, żeby nie stroić trzech motywów naraz

## Nowo wykryte problemy
- Wypełnienie Nowej śmierci (dwie warstwy czerwieni) przykrywa bohaterów w środku – czytelność postaci w telegrafie do decyzji razem z PD-010
- Mniejsze postacie przy oddaleniu ×1,34 średnio – ocena właściciela (ewentualnie limit 1,5×)

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- PD-003: HUD A / B / C (bez zmian, nowe porównanie na jednej klatce)
- Kompromis oddalenia kamery (×1,34 średnio, maks. ×1,7)
- Otwarte: PD-009, PD-010, odsłuch V1/V2 (CP034), PD-007, rotacja klucza Meshy, licencja SFX

## Koszt ostatniego checkpointu
14.45 PLN (hipotetyczna wartość tokenów, od CP035). CP036 ≈ 14,44 PLN hipotetycznej wartości tokenów Claude (3170,33 − 3155,89); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów; wartość kumulatywna projektu 3170,33 PLN

## Następne zadania
- [Claude] CP037: świat i oświetlenie sala po sali, ambient (czeka na pętlę amb.necropolis.throne od Groka)
- [Grok] bez zmian
- [Codex] bez zmian

## Nowe modele, grafiki i nagrania (2)
- [CP036 · Kadrowanie kamery przed/po](media/comparisons/cp036_CP036_CAMERA_FRAMING_BEFORE_AFTER.webp) — comparisons
- [CP036 · HUD A / B / C na jednej klatce](media/unity/cp036_CP036_HUD_THEMES_ABC.webp) — unity

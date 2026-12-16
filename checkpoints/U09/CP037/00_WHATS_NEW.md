# Co nowego · CP037 · U09

_Wygenerowano 2026-12-16T10:05:48+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T10:05:48+00:00; poprzedni checkpoint CP036. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] Audio/Ambience: AmbienceProfiles, AmbienceCore, AmbienceDirector, AmbienceBank; kontrakt AUDIO_EVENTS 7.3b
- [Claude] tools/audio/amb_gate.py, U09AmbienceBank
- [Claude] Przegląd świateł 4 sal (U09RoomLightTune) i sonda U09RoomWalk (A/B w jednej klatce)
- [Claude] Testy U09AmbienceTests (3)
- [Claude] Graf: ENV-02, AUD-07 PARTIAL + dowody

## Naprawione błędy
- Sanktuarium, Ossuarium, Przedsionek – bohaterowie ginęli w czerni
- Krypta Pana Kości – przepalona różowa posadzka
- Nekropolia bez ambientu (cisza między walkami)

## Tymczasowe (do wymiany)
- Plac nekropolii i Schody w głąb nie zarejestrowane przez sondę (drużyna przechodzi je zanim sonda startuje / w < 1 s) – NOT RUN
- Część „czerni” w metryce to otchłań i pustka poza bryłą sali – liczby porównują tylko ten sam kadr

## Nowo wykryte problemy
- Most nad otchłanią: kamera widzi dużą płaską, nieoteksturowaną płaszczyznę (szary prostokąt) – do listy P0–P3 w CP039
- Metadane Fabryki Audio sprzeczne: cp035_qa TECH_PASS vs assets.jsonl TECH_FAIL dla 6 pętli – prośba do Groka o ujednolicenie

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Odsłuch ambientu sal (ART REVIEW, odsłuch NOT RUN)
- Odbiór światła 4 sal (ART REVIEW)
- Otwarte: PD-003 (HUD), PD-009, PD-010, odsłuch V1/V2 (CP034), PD-007, rotacja klucza Meshy, licencja SFX

## Koszt ostatniego checkpointu
23.63 PLN (hipotetyczna wartość tokenów, od CP036). CP037 ≈ 23,64 PLN hipotetycznej wartości tokenów Claude (3193,97 − 3170,33); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów; wartość kumulatywna projektu 3193,97 PLN

## Następne zadania
- [Claude] CP038: bramka integracji Fabryki Postaci Codexa (techniczna i wizualna, zdarzenia animacji/audio)
- [Grok] ujednolicić status pętli AMB_* w assets.jsonl i cp035_qa.json
- [Codex] bez zmian

## Nowe modele, grafiki i nagrania (1)
- [CP037 · Światło sala po sali przed/po](media/comparisons/cp037_CP037_ROOM_LIGHT_BEFORE_AFTER.webp) — comparisons

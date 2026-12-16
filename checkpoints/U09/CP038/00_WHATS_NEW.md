# Co nowego · CP038 · U09

_Wygenerowano 2026-12-16T10:19:31+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T10:19:31+00:00; poprzedni checkpoint CP037. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] SfxDirectorCore: mapowanie partii 2, zamienniki, FootFor/HitOnHero; kontrakt 7.3c
- [Claude] sfx_gate cp038 17/17 PASS, bank 38 kluczy / 73 klipy
- [Claude] Sonda U09SfxProbe (gra, 1×)
- [Claude] docs/ops/CP038_CODEX_GATE.md, kolejka integracji (poprawiony hash)
- [Claude] Testy +2 (EditMode 187)
- [Claude] Graf: AUD-07 PARTIAL, INT-01 BLOCKED

## Naprawione błędy
- Szkielety z ciężkimi krokami bossa (domyślna rola Tank u jednostek lochu)
- Brak dźwięków fazy, szału, przyzwania, stingerów, trafień strzałą i w ciało

## Tymczasowe (do wymiany)
- Stinger startu walki z bossem nie zmierzony w grze (NOT MEASURED)
- Weryfikacja postaci Codexa w grze: NOT RUN (brak pakietu do sceny)

## Nowo wykryte problemy
- Druga z rzędu porażka (Wipe) z Królem Śmierci w scenie świata (CP034: enrage 152 s; CP038: 181,8 s) – do listy P0–P3 w CP039; bez zmian balansu przed większą próbą

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Odsłuch partii 2 SFX i ambientu (NOT RUN)
- Akceptacja modelu Codexa przed integracją (ART-004) – po pakiecie CF-04
- Otwarte: PD-003, PD-009, PD-010, odsłuch V1/V2 (CP034), PD-007, rotacja klucza Meshy, licencja SFX

## Koszt ostatniego checkpointu
15.66 PLN (hipotetyczna wartość tokenów, od CP037). CP038 ≈ 15,66 PLN hipotetycznej wartości tokenów Claude (3209,63 − 3193,97); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów; wartość kumulatywna projektu 3209,63 PLN

## Następne zadania
- [Claude] CP039: pełny przebieg 1×, wydajność, lista P0–P3 (w tym porażki z Królem Śmierci, płaszczyzna na moście)
- [Codex] checkpoint CF CP005 z merge origin/main i pakietem CF-04 (konflikty: docs/ops/CP038_CODEX_GATE.md)
- [Grok] ujednolicić statusy AMB_*

## Nowe modele, grafiki i nagrania (1)
- [CP038 · Partia 2 dźwięków w prawdziwej walce](media/audio/cp038_CP038_SFX_BATCH2_IN_GAME.webp) — audio

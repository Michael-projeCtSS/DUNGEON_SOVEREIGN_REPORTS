# Co nowego · CP039 · U09

_Wygenerowano 2026-12-16T10:44:31+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T10:44:31+00:00; poprzedni checkpoint CP038. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] Sonda U09Playthrough (1×, cała wyprawa)
- [Claude] build_perf --cp cp039 (5/20/40)
- [Claude] Próba U09KingSample (200 wypraw)
- [Claude] docs/production/RC_P0_P3_CP039.md, issues.json (ISS-006..012, ISS-001 zamknięty)
- [Claude] Graf: OPS-04 PARTIAL, dowody COM-07

## Naprawione błędy
- ISS-001: jeden HUD w grze (potwierdzone)

## Tymczasowe (do wymiany)
- 1440p i słabszy sprzęt: NOT RUN
- Przyczyna przycięć klatek nie zbadana profilerem (hipoteza: strumieniowanie sal)

## Nowo wykryte problemy
- ISS-006 (P1) Król Śmierci w świecie: pierwsza próba 0/3 vs 83% bez grafiki
- ISS-007 (P2) przycięcia 65–116 ms przy przejściach
- ISS-008 (P2) płaszczyzna na moście
- ISS-009 (P2) braki pomiarowe
- ISS-010 (P2) metadane AMB_*
- ISS-011/012 (P3) typografia, oddalenie kamery

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- GD: czy porażka w pierwszej próbie z Królem Śmierci w świecie jest zamierzona (ponowienie jako część pętli), czy wyrównać świat do 83% – po próbie w świecie
- Otwarte: PD-003, PD-009, PD-010, odsłuchy, PD-007, rotacja klucza Meshy, licencja SFX, akceptacja modeli Codexa

## Koszt ostatniego checkpointu
12.86 PLN (hipotetyczna wartość tokenów, od CP038). CP039 ≈ 12,85 PLN hipotetycznej wartości tokenów Claude (3222,48 − 3209,63); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów; wartość kumulatywna projektu 3222,48 PLN

## Następne zadania
- [Claude] CP040: przegląd kandydata do wydania (RC) – bez zamykania U09
- [Codex] CF CP005 + pakiet CF-04
- [Grok] statusy AMB_*

## Nowe modele, grafiki i nagrania (1)
- [CP039 · Pełny przebieg 1× i wydajność](media/unity/cp039_CP039_PLAYTHROUGH_PERF.webp) — unity

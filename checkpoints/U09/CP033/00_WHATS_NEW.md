# Co nowego · CP033 · U09

_Wygenerowano 2026-12-16T08:15:30+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T08:15:30+00:00; poprzedni checkpoint CP032. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] CombatSim: PointBlankCenters / InPointBlank / OutsidePointBlank (poziom szczegółowy), healer i mag schodzą z Nowej przed castem; CombatTuning.pointBlankAwareness (sondy) i simplifiedParity (PD-009, OFF); RogueInFrontOfCleave, dodgeWindow
- [Claude] Testy: U09ParityTests (2) – healer poza Nową względem stanu sprzed poprawki; reguły kandydackie wyrównują Heroic
- [Claude] Narzędzia: U09ParityDiag (sparowane seedy, rozbicie obrażeń, DPS, pierwsza śmierć, przesunięcie ilvl), U09AiBehavior (audyt zachowań), U09NovaMap + tools/report/nova_map.py, tools/report/parity_chart.py, U09KeepOutProbe; U09CombatAudit/U09EcoTune z przełącznikami
- [Claude] OPS: przejęta osierocona blokada sesji claude z 10.12 (jedyny proces claude.exe = bieżąca sesja), kolejka integracji #1 zamknięta (0c40326), docs/ops/REQUESTS_CP033.md
- [Claude] Graf: COM-05, COM-07, COM-08 → PARTIAL z U09-CP033 + dowody; decyzja PD-009

## Naprawione błędy
- Kapłan stał w zasięgu Nowej śmierci między leczeniami (ciągłe casty blokowały ruch), a dystansowi przy ścianach schodzili do 5–7,5 m od bossa
- Niejasne „M23” w raportach (Mythic przy ilvl 23, nie Mythic+23)
- Wątpliwość „M+4 8/12” – zmierzona na 60 seedach
- Raport kosztów CP032: opublikowano 77,80 PLN, poprawna wartość 94,07 PLN (3066,26 − 2972,19)

## Tymczasowe (do wymiany)
- Reguły parzystości poziomu uproszczonego wyłączone do decyzji PD-009 (Heroic S/D 10%/43% pozostaje znaną różnicą modeli)
- Dowody CP033 to wykresy z symulacji (nie zrzuty ekranu); nagranie walki z poprawioną AI w CP034 (razem z miksem audio)

## Nowo wykryte problemy
- PD-009: reguły parzystości łamią zasadę ekonomii Władcy na 8 światach (2366 < 2525) – potrzebna decyzja: przestroić ekonomię albo zostawić różnicę modeli
- W stanie domyślnym poprawka AI ułatwiła Normal na arenie: N10 S/D 22%/33% (było 22/22); M23 pozostaje 66/53 (było 66/42)
- M23 z regułami kandydackimi 82%/53%: wzmocnienie progowe – 3–4% DPS decyduje, czy boss zginie przed szałem w 140 s (projektowe: bardzo ostry test DPS)
- Po Mrugnięciu bossa (teleport za najdalszego bohatera) kapłan nadal bywa w zasięgu Nowej – rzadkie, widoczne na planszy

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Otwarte: PD-009 (parzystość vs ekonomia Władcy), rotacja klucza Meshy (właściciel), odsłuch SFX i głosów (PD-007), licencja SFX do publikacji, PD-003 kierunek HUD, ACCEPT_ART dla VFX i światła
- Zastosowane decyzje GD z 16.12: M+4 bez zmiany balansu po większej próbie; architektura bez przebudowy; U09 otwarty

## Koszt ostatniego checkpointu
53.38 PLN (hipotetyczna wartość tokenów, od CP032). CP033 ≈ 37,11 PLN hipotetycznej wartości tokenów Claude (3103,37 − 3066,26, do chwili raportu); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (Claude); korekta: CP032 = 94,07 PLN (w opublikowanym raporcie CP032 było 77,80 PLN); cennik claude-fable-5-2 i gpt-6.3-astra NOT AVAILABLE; wartość kumulatywna projektu 3103,37 PLN

## Następne zadania
- [Claude] CP034: audyt audio (zgłoszone/odtworzone/odrzucone, polifonia, powtórzenia, clipping, czytelność ostrzeżeń), miks i priorytety SfxDirector, nagranie walki przed/po miksie (lokalnie z SFX, publicznie bez)
- [Grok] R03 trafienia włóczni ≤ 0,5 s, pole commits w AUDIO-CP018, partia 2 SFX (telegraf, stingery), warianty dla kluczy z 1 plikiem, licencja per plik
- [Codex] synchronizacja klonu (nowa gałąź od main), animacje włóczni/modlitw z eventami (COM-02)

## Nowe modele, grafiki i nagrania (2)
- [CP033 · Kapłan i dystansowi a Nowa śmierci – przed/po](media/comparisons/cp033_CP033_NOVA_POSITIONS_BEFORE_AFTER.webp) — comparisons
- [CP033 · Parzystość Króla Śmierci (S/D, 120 sparowanych seedów)](media/unity/cp033_CP033_PARITY_DEATH_KING.webp) — unity

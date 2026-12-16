# Co nowego · CP034 · U09

_Wygenerowano 2026-12-16T08:38:17+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T08:38:17+00:00; poprzedni checkpoint CP033. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] SfxDirectorCore: mix V2 (TrimDb, DuckDb, Voice, IsHeadline, Duckable, koincydencja 30 ms, Fallback telegraph.warn → cast.shadow), liczniki requested/droppedCoincident/stolen/missing
- [Claude] SfxDirector: duck na grających źródłach, rdzeń‑cień do nagrań A/B, pomiar CPU, PlayDelayed dla przesuniętych startów, przełącznik mixV2
- [Claude] Testy: U09SfxDirectorTests +3 (duck pod ostrzeżeniem i głosem, trymy, koincydencja); test budżetu V1 jawnie z mixV2=false
- [Claude] Narzędzia: tools/audio/sfx_mix_audit.py (gęstość, polifonia, powtórzenia, szczyt/RMS, energia kategorii, czytelność), mux_sfx_timeline.py: wybór miksu, odtworzenie duckingu, szybka ścieżka audioop (Python 3.12: 45 s zamiast ~45 min, zgodność z wolną ścieżką ±1 LSB), rejestrator U09Cp034Rec, plansza tools/report/sfx_mix_chart.py
- [Claude] Kontrakt AUDIO_EVENTS_CONTRACT §7.3a: tabela priorytetów miksu V2, wymagania wobec plików ostrzegawczych

## Naprawione błędy
- Ostrzeżenia bossa ginęły w odgłosach broni (mediana −4,7 dB → +5,1 dB)
- Koherentne sumy identycznych plików w jednym ticku (szczyt przed limiterem +3,8 → +2,6 dBFS, próbki > −1 dBFS ÷12)
- Mux nagrań 60× szybszy (audioop) – wersje A/B miksu w minutę zamiast półtorej godziny

## Tymczasowe (do wymiany)
- Telegraf gra plik zapasowy cast.shadow do czasu sfx.telegraph.warn (partia 2 Groka)
- Odsłuch: NOT RUN – pomiar nie zastępuje odsłuchu właściciela (PD-007); pliki V1/V2 lokalnie w .local/cp034/

## Nowo wykryte problemy
- 3 z 23 sygnałów nadal pod 0 dB w gęstej walce; telegraf przy 41,4 s zbiega się z kwestią głosową bossa (ta sama chwila) – do decyzji: przesunąć kwestię o ~0,6 s albo zostawić
- Kościana włócznia: dźwięk rzutu (RELEASE_S01, −13,5 dB) i trafienie startują jednocześnie, bo obrażenia są natychmiastowe – trafienie powinno przyjść po locie pocisku (0,45 s jak VFX): CP035
- Pięć kluczy ma 1 plik (kroki lekkie 393× w walce, sztylet, mróz, ból/aggro szkieleta) – prośba o warianty w REQUESTS_CP033
- Walka w scenie rozstrzyga się na krawędzi szału (CP032 wygrana, CP034 porażka) – pełne przejście CP039 sprawdzi, czy to akceptowalne dla vertical slice

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Odsłuch V1 vs V2 (lokalnie: .local/cp034/CP034_DEATH_KING_SFX_V1_LOCAL_1x_1080p.mp4 i ..._V2_LOCAL_...) – czy V2 zostaje domyślny (przełącznik SfxDirector.mixV2)
- Otwarte bez zmian: PD-009 (parzystość vs ekonomia), rotacja klucza Meshy, PD-007 odsłuch, licencja SFX do publikacji, PD-003 HUD

## Koszt ostatniego checkpointu
39.22 PLN (hipotetyczna wartość tokenów, od CP033). Od raportu CP033 do raportu CP034 ≈ 39,23 PLN hipotetycznej wartości tokenów Claude (3142,60 − 3103,37; obejmuje dokończenie publikacji CP033); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (Claude); wartość kumulatywna projektu 3142,60 PLN; cennik claude-fable-5-2 i gpt-6.3-astra NOT AVAILABLE

## Następne zadania
- [Claude] CP035: VFX – Pancerz wiary w 3 wariantach A/B/C (bez wyboru), włócznia z synchronizacją trafienia (SFX+VFX po locie), Modlitwa skupienia, czytelność telegrafów, przed/po tą samą kamerą
- [Grok] sfx.telegraph.warn (atak w pierwszych 100 ms), warianty kluczy z 1 plikiem, R03 trafienia włóczni ≤ 0,5 s, cichy rzut włóczni do podniesienia
- [Codex] bez zmian: nowa gałąź od main, animacje z eventami

## Nowe modele, grafiki i nagrania (2)
- [CP034 · Miks walki przed/po (ta sama walka)](media/comparisons/cp034_CP034_COMBAT_MIX_BEFORE_AFTER.webp) — comparisons
- [CP034 · Król Śmierci 1× – poprawiona AI, VFX w walce](media/unity/cp034_CP034_DEATH_KING_1x_1080p.mp4) — unity

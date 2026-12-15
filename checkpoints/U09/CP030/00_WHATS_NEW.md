# Co nowego · CP030 · U09

_Wygenerowano 2026-12-15T15:25:15+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-15T15:25:15+00:00; poprzedni checkpoint CP029. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] docs/production: roadmap.json (Atlas 112 + COM-11 z D-005 i SIM-10 z D-006), state.json, decisions.json (PD-001…008), issues.json, README, UI_DESIGN_SYSTEM.md, contracts/PORTRAIT_CONTRACT.md; Production_Graph.html i STATUS.md generowane
- [Claude] tools/production/graph.py: check (cykle, sieroty, ACCEPT_ART bez decyzji), ready/blocked/mine, set/evidence/block/add, render; reguła Atlasu w AGENTS.md
- [Claude] Skille: ds-roadmap-execution, ds-living-portraits, ds-voice-events, ds-render-regression, ds-content-contracts, ds-character-integration-gate (nowe); ds-session-handoff i ds-visual-review rozszerzone; ds-godot-test oznaczony LEGACY; tools/sync-skills.py z --check
- [Claude] Scripts/Runtime/UI/Hud: DsHud.cs, HudModel.cs, DsElements.cs; Resources/UI: DsHud_Common.uss, DsRuntimeTheme.tss, Themes/DsHud_ThemeA/B/C.uss + ramki 9-slice (tools/ui/gen_hud_frames.py)
- [Claude] Scripts/Runtime/UI/Portraits: PortraitStudio.cs, PortraitIdentity.cs (znakowanie przy spawnie w PartyRunner)
- [Claude] Scripts/Runtime/Audio/Voice: VoiceDirectorCore.cs, VoiceDirector.cs, VoiceBank.cs; Resources/Voice/necropolis_lines.json (10 linii PL/EN) + VB_Necropolis.asset; BossIntroSequence nie odpala się już sam
- [Claude] Testy: U09VoiceHudTests (10) – start/faza/zwycięstwo, konkurujący mówcy, przerwanie tylko jawne, TTL, restart walki, cooldown, dane linii, wyłączność HUD, motywy, izolacja rigu portretu
- [Claude] Narzędzia dowodów: tools/unity/u09/U09VoiceRec.cs (nagranie 1× + oś czasu głosu + porównanie motywów), U09HudCompare.cs, U09UiPick.cs, U09VoiceBank.cs; tools/audio/mux_voice_timeline.py

## Naprawione błędy
- Nakładanie starego i nowego HUD (ISS-001): w scenie działa tylko DsHud
- Kwestie bossa poza zdarzeniem: BossIntroSequence nie gra przy starcie sceny; mowa wyłącznie z prawdziwych zdarzeń walki
- Kółko myszy nad panelem HUD nie zmienia już zoomu kamery

## Tymczasowe (do wymiany)
- Ramki HUD są proceduralne (TECHNICAL PLACEHOLDER) – ręcznie malowane po wyborze kierunku
- Czcionka domyślna UI Toolkit – czcionka fantasy wymaga Twojego wyboru i licencji
- Mowa portretu = kiwnięcie głowy wg głośności (prototyp, nie lip-sync); bohaterowie nie mają kości szczęki
- Głosy to lokalny TTS z U07/U08 (placeholder); klipy poza Git; odsłuch właściciela NOT RUN
- Tylko jedna kwestia fazy z nagraniem – kolejne zmiany faz są bez głosu (cooldown 90 s)

## Nowo wykryte problemy
- Linie bohaterów: tylko Borin i Sylwen mają nagrania (rasy z U08); reszta drużyny milczy
- Wiele pasków wrogów w drugim rzędzie pod ramką bossa przy dużych falach przywołań
- Sala tronowa jest ciemna – portret i Talking Head czytelne, ale pole walki wymaga światła (ENV)
- Brak cennika claude-fable-5-2 (4 zapytania) i gpt-6.3-astra (Codex) – NOT AVAILABLE

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- PD-003: kierunek HUD A / B / C (albo MIX ze wskazaniem elementów) – plansza tej samej klatki
- PD-007: odsłuch głosów (Orthan, Borin, Sylwen) – placeholder TTS czy nowa sesja głosów
- Czcionka fantasy dla UI (źródło i licencja)
- PD-004 (otwarte z CP029): AA SMAA ×1,5; PD-005/PD-006: koszty kontroli bossa (D-005) i pojmanie bohaterów (D-006)
- ACCEPT_ART należy wyłącznie do właściciela

## Koszt ostatniego checkpointu
73.60 PLN (hipotetyczna wartość tokenów, od CP029). CP030 ≈ 73,60 PLN hipotetycznej wartości tokenów Claude (2884,39 − 2810,79); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (Claude); cennik claude-fable-5-2 i gpt-6.3-astra NOT AVAILABLE; wartość kumulatywna projektu 2884,39 PLN

## Następne zadania
- [Claude] CP031: UI-04 obserwacja 5 bohaterów (wybór, śledzenie kamerą), AUD-03 rejestr profili głosu, COM-01 kontrakty zdarzeń walki – węzły gotowe w grafie
- [Claude] Po Twoim wyborze kierunku HUD: ramki i ikony produkcyjne (UI-06), czcionka
- [Claude] OPS-04/ENV: światło sali tronowej i powtarzalny profil renderu (osobny tor, nie blokuje HUD)
- [Codex] CF-01: rozdzielenie ubioru i krawędź powieki trollki; CF-02: klient portretu po integracji z main

## Nowe modele, grafiki i nagrania (12)
- [CP030 · Walka z Królem Śmierci 1× z głosem i Talking Head](media/unity/cp030_CP030_BOSS_VOICE_HUD_1x_1080p.mp4) — unity
- [CP030 · HUD A / B / C na tej samej klatce](media/comparisons/cp030_CP030_HUD_COMPARE_SAME_FRAME_3840x2160.webp) — comparisons
- [CP030 · HUD A „Konsola” (1440p)](media/unity/cp030_CP030_HUD_A_1440p.webp) — unity
- [CP030 · HUD B „Złocone karty” (1440p)](media/unity/cp030_CP030_HUD_B_1440p.webp) — unity
- [CP030 · HUD C „Żelazna szyna” (1440p)](media/unity/cp030_CP030_HUD_C_1440p.webp) — unity
- [CP030 · Ta sama klatka bez HUD (1440p)](media/unity/cp030_CP030_HUD_NONE_1440p.webp) — unity
- [CP030 · HUD A (1080p)](media/unity/cp030_CP030_HUD_A_1080p.webp) — unity
- [CP030 · HUD B (1080p)](media/unity/cp030_CP030_HUD_B_1080p.webp) — unity
- [CP030 · HUD C (1080p)](media/unity/cp030_CP030_HUD_C_1080p.webp) — unity
- [CP030 · Talking Head: 1 s / 9 s / 10 s / 39 s](media/unity/cp030_CP030_TALKING_HEAD_SEQUENCE.webp) — unity
- [CP030 · Żywe portrety 3D – zbliżenie](media/unity/cp030_CP030_PORTRAITS_TALKING_HEAD_ZOOM.webp) — unity
- [CP030 · Ramki 9-slice A/B/C (placeholder)](media/unity/cp030_CP030_HUD_FRAMES_PLACEHOLDER_SHEET.webp) — unity

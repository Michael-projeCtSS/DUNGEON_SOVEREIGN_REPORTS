# Co nowego · CP032 · U09

_Wygenerowano 2026-12-15T22:58:57+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-15T22:58:57+00:00; poprzedni checkpoint CP031. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] CombatSim: AssignInterrupt / ResolveInterrupts / InterruptDelay, liczniki landed/late/wasted/fumbled/held/none-ready/uninterruptible; usunięty stary blok przerwań w DpsTick
- [Claude] Testy: U09InterruptTests (4), U09SfxDirectorTests (2)
- [Claude] Audio: SfxDirectorCore/SfxDirector/SfxBank, Resources/Audio/SFX_Necropolis (28 kluczy, 57 klipów lokalnych), tools/audio/sfx_gate.py, sfx_bank_map.json, mux_sfx_timeline.py
- [Claude] Widok: CombatVfx, CombatLighting, NecropolisDirector (pas bezpieczny kamery, rejestracja SFX/VFX/światła), ambient Sali Tronowej w scenie
- [Claude] Narzędzia dowodowe: U09Parity, U09Cp032Rec, U09VfxShowcase, U09ThroneLight, U09SfxBank
- [Claude] OPS: merge 0c40326, 3a91288 (Mr. Mak GROK, linki raportu Codexa, SYNC_PLAN_CP032), izolacja MCP (OK), kontrakt AUDIO_EVENTS v1.1
- [Claude] U09WorldTests.TheEconomyRewards… na 4 światach; CombatTuning.normalCast / reactionScale (sondy, domyślnie 1); U09EcoTune; reports/U09/data/economy_probe_cp032.txt

## Naprawione błędy
- Przerwania 98–100% skuteczne niezależnie od drużyny – teraz zależą od reakcji, cooldownów, przydziału i koordynacji
- Sala tronowa bardzo ciemna w walce (światła walki istniały w scenie, ale nie były nigdy włączane)
- Kamera ściągana falami przywołań – drużyna pod HUD
- Kościana włócznia, Pancerz wiary, Modlitwa skupienia bez efektu wizualnego
- Walka bez dźwięku efektów
- Test ekonomii Władcy zależny od dwóch seedów (wynik przypadkowy) – teraz 4 światy

## Tymczasowe (do wymiany)
- SFX z fabryki Groka mają licencję INTERNAL_PROTOTYPE_ONLY: działają lokalnie, publiczny film bez SFX; wersja z SFX lokalnie do odsłuchu właściciela
- VFX proceduralne (siatki URP Unlit + cząstki) – TECHNICAL PLACEHOLDER do odbioru artystycznego
- Złota osłona Pancerza wiary nadal mocno świeci w bloomie (krycie obniżone 0,32 → 0,12)

## Nowo wykryte problemy
- Król Śmierci: parzystość poziomów H15 (10% vs 43%) i M23 (66% vs 43%) – walka na krawędzi many healera; poziom uproszczony ma więcej śmierci od ciosów bossa, mniej od mechanik
- M+4 domyślne ukończenia 10/12 → 8/12 po realistycznych przerwaniach (do decyzji: strojenie czy akceptacja)
- W walce z nagrania nie padła Kościana włócznia ani Pancerz wiary (boss w zasięgu, tank > 45%) – dowód VFX z inscenizacji
- AUDIO-CP018 Groka bez pola commits (kontrakt raportu)

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Zatwierdzone: scalenie integration/ops-cleanup-001 (0c40326), usunięcie Meshy/Unity/Blender MCP z Cursora (do przywrócenia), izolacja Unity MCP Codexa
- Otwarte: rotacja klucza Meshy (właściciel), odsłuch SFX i głosów (PD-007), licencja SFX do publikacji, PD-003 kierunek HUD, ACCEPT_ART dla VFX i światła

## Koszt ostatniego checkpointu
77.81 PLN (hipotetyczna wartość tokenów, od CP031). CP032 ≈ 77,80 PLN hipotetycznej wartości tokenów Claude do chwili pomiaru (3049,99 − 2972,19); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (Claude); cennik claude-fable-5-2 i gpt-6.3-astra NOT AVAILABLE; wartość kumulatywna projektu 3049,99 PLN

## Następne zadania
- [Claude] Strojenie Króla Śmierci pod parzystość (mana healera / dtps) i decyzja M+4; COM-01 kontrakt zdarzeń walki
- [Claude] Animacja ataku włóczni i rzucania modlitwy (COM-02) + dźwięk telegrafu po dostawie Groka
- [Grok] AUD-08 partia 2: telegraf, stingery, faza/szał, przywołanie, kroki kości, flesh/arrow impact, krótszy bone_spear.hit, pętla tronu
- [Codex] synchronizacja klonu wg docs/ops/SYNC_PLAN_CP032.md

## Nowe modele, grafiki i nagrania (5)
- [CP032 · Król Śmierci 1× – światło walki, kadr, przerwania](media/unity/cp032_CP032_DEATH_KING_1x_1080p.mp4) — unity
- [CP032 vs CP031 · te same sekundy walki](media/comparisons/cp032_CP032_VS_CP031_DEATH_KING.webp) — comparisons
- [CP032 · Sala tronowa – światło przed/po](media/unity/cp032_CP032_THRONE_LIGHT_BEFORE_AFTER.webp) — unity
- [CP032 · VFX zestawu bossa i healera (inscenizacja)](media/unity/cp032_CP032_VFX_KIT_STAGED_1x_1080p.mp4) — unity
- [CP032 · Sekwencja VFX (inscenizacja)](media/unity/cp032_CP032_VFX_KIT_STAGED_SEQUENCE.webp) — unity

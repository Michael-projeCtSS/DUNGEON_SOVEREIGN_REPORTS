# Global Project Status · U09

_Wygenerowano 2026-12-10T08:57:35+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Skala: 0 NOT STARTED, 1 DESIGN ONLY, 2 PROTOTYPE, 3 FUNCTIONAL FOUNDATION, 4 INTEGRATED SYSTEM, 5 PRODUCTION READY, 6 FINAL POLISH / OWNER ACCEPTED

| Obszar | Dojrzałość | Co działa | Placeholder | Do poprawy | Nie istnieje | Zależności | Następny krok |
|---|---|---|---|---|---|---|---|
| Silnik i infrastruktura Unity 6 URP | 4 — INTEGRATED SYSTEM | projekt, asmdef, CLI, builder AgentScripts | NOT AVAILABLE | AgentScripts poza repo (kopie w tools/unity) | CI | NOT AVAILABLE | przenieść stabilne buildery do Editor/ |
| Pipeline testów | 4 — INTEGRATED SYSTEM | test-unity.ps1: kompilacja, 97 EditMode, 5 PlayMode, konsola (U08) | NOT AVAILABLE | mało testów PlayMode scen | testy wydajności automatyczne | NOT AVAILABLE | testy NavMesh scen U09 |
| Kamera strategiczna 2.5D | 3 — FUNCTIONAL FOUNDATION | StrategyCameraController, zoom do 180 m, obrót | NOT AVAILABLE | parametry finalne | tryb cinematic | NOT AVAILABLE | test w scenach U09 |
| Dungeon Architect (budowanie) | 3 — FUNCTIONAL FOUNDATION | ArchitectCore/Ops/View, scena U05, zapis | prefaby pomieszczeń U05 | integracja z monumentalnymi salami | edytor gracza w nowych lokacjach | RoomTemplateDefinition | lokacje GD jako szablony |
| Szablony pomieszczeń | 2 — PROTOTYPE | RoomTemplateDefinition (dane) | NOT AVAILABLE | NOT AVAILABLE | lokacje U09 jako szablony | kit NK | U09/U10 |
| Synergie pomieszczeń | 2 — PROTOTYPE | SynergyEvaluator + testy | NOT AVAILABLE | NOT AVAILABLE | wizualizacja synergii | NOT AVAILABLE | — |
| Symulacja bohaterów MMO | 2 — PROTOTYPE | CharacterInstance, DeterministicRandom, StatWeights | NOT AVAILABLE | NOT AVAILABLE | cele, pamięć, ryzyko | GDD | vertical slice |
| Drużyny i raidy | 2 — PROTOTYPE | PartyRunner (U05) | NOT AVAILABLE | NOT AVAILABLE | raid 40, kompozycje | symulacja | — |
| AI walki | 1 — DESIGN ONLY | projekt w GDD | NOT AVAILABLE | NOT AVAILABLE | threat, role, interrupty | symulacja | vertical slice |
| Threat / aggro i role | 1 — DESIGN ONLY | projekt w GDD | NOT AVAILABLE | NOT AVAILABLE | implementacja | AI walki | — |
| Pułapki i placeables | 2 — PROTOTYPE | PlaceableDefinition | NOT AVAILABLE | NOT AVAILABLE | pułapki działające w scenie | Architect | — |
| Jednostki lorda (moby) | 2 — PROTOTYPE | UnitDefinition | NOT AVAILABLE | modele mobów | moby CREATURE_VARIANTS | art | U09-CHR-LEG |
| Bossowie i areny | 3 — FUNCTIONAL FOUNDATION | BossDefinition, BossArena (fazy, U07) | NOT AVAILABLE | NOT AVAILABLE | boss w scenie U09 | DS rig | DS w Sali Tronowej |
| Ekonomia łupów | 2 — PROTOTYPE | LootTableDefinition, ItemTaxonomy | NOT AVAILABLE | NOT AVAILABLE | pętla nagród | symulacja | — |
| Ekwipunek (dane) | 3 — FUNCTIONAL FOUNDATION | EquipmentDefinition/Set/Slot, testy U07 | NOT AVAILABLE | NOT AVAILABLE | modularny ekwipunek wizualny | art | U09-EQ |
| Polityka, frakcje, wpływ | 1 — DESIGN ONLY | WorldState, DomainDefinition | NOT AVAILABLE | NOT AVAILABLE | rywale, wydarzenia | GDD | — |
| Kampania rozgałęziona | 1 — DESIGN ONLY | opis GDD | NOT AVAILABLE | NOT AVAILABLE | misje, flagi | — | — |
| Trudność HYBRID (D-010) | 1 — DESIGN ONLY | decyzja D-010 | NOT AVAILABLE | NOT AVAILABLE | implementacja | — | odłożona |
| Zapis gry | 3 — FUNCTIONAL FOUNDATION | DungeonSave (wersjonowany) | NOT AVAILABLE | NOT AVAILABLE | zapis świata | — | — |
| UI / HUD | 2 — PROTOTYPE | DungeonDemoHud | HUD demo | NOT AVAILABLE | UI produkcyjne | — | — |
| Lokalizacja PL/EN | 1 — DESIGN ONLY | tekst PL w danych | NOT AVAILABLE | NOT AVAILABLE | pakiet Localization | — | — |
| Rasy bazowe (ciała) | 3 — FUNCTIONAL FOUNDATION | RaceBase, ciała U03F, rigi Humanoid | NOT AVAILABLE | audyt ras U08 | Dwarf/Troll (WIP właściciela) | art | U09-RACE |
| Bohaterowie modularni (wygląd) | 3 — FUNCTIONAL FOUNDATION | drużyna 5 (U08), CharacterAppearance | NOT AVAILABLE | twarze, włosy | wymiana pełnych zestawów | ekwipunek | U09-EQ |
| Postacie UNIQUE_FIXED | 2 — PROTOTYPE | DS v1 (bez rigu) | NOT AVAILABLE | jakość mesha | rig DS, legendy | TRELLIS | U09-CHR-DS |
| Stwory CREATURE_VARIANTS | 1 — DESIGN ONLY | kategoria zdefiniowana | NOT AVAILABLE | NOT AVAILABLE | modele | art | U09-CHR-LEG |
| Animacje humanoidalne | 3 — FUNCTIONAL FOUNDATION | AnimationCatalog, kontrolery ras U03F | NOT AVAILABLE | HumanMale potwierdzenie wideo | klipy walki pełne | źródła | U09-CHR-HM |
| Animacje UNIQUE/stworów | 1 — DESIGN ONLY | — | NOT AVAILABLE | NOT AVAILABLE | rig DS, rig stworów | rig | U09-CHR-DS |
| Kit środowiska nekropolii | 4 — INTEGRATED SYSTEM | NK_* 33 moduły, materiały URP | NOT AVAILABLE | Vault8x8R ostrzeżenie | trim/decale ornamentu | NOT AVAILABLE | polerowanie |
| Monumenty unikalne | 3 — FUNCTIONAL FOUNDATION | 9 TRELLIS z LOD i kolizjami | NOT AVAILABLE | krawędzie żałobnika | relief, funerary | GPU | U09-MON |
| Lokacje GD (sceny) | 3 — FUNCTIONAL FOUNDATION | 4 sceny z NavMesh i kamerami | godła posadzek | szkło, przepaść, ornament | rozgrywka w scenach | kit, monumenty | plansze porównawcze |
| Oświetlenie i post-process | 3 — FUNCTIONAL FOUNDATION | profile Volume, sonda odbić, warianty A/B/C | NOT AVAILABLE | jasność strategiczna | bake/GI | NOT AVAILABLE | — |
| VFX | 2 — PROTOTYPE | U05 VFX, ogień dusz | mgła jako płaszczyzny | NOT AVAILABLE | wiry dusz, aura tronu | — | — |
| Nawigacja (NavMesh) | 4 — INTEGRATED SYSTEM | NavMeshSurface, ścieżki 43–174 m | NOT AVAILABLE | NOT AVAILABLE | off-mesh links, schody galerii | NOT AVAILABLE | — |
| Muzyka | 2 — PROTOTYPE | MusicDirector, ShuffleBag, katalog OST (lokalny) | utwory o nieustalonych prawach tylko lokalnie | NOT AVAILABLE | prawa do publikacji | właściciel | — |
| Głosy i dubbing | 2 — PROTOTYPE | DS 80+80 kwestii × 4 warianty, 8 tożsamości | NOT AVAILABLE | NOT AVAILABLE | odsłuch człowieka, nowe postacie | TTS lokalny | U09-VO |
| SFX i ambient | 1 — DESIGN ONLY | AudioBuses | NOT AVAILABLE | NOT AVAILABLE | biblioteka SFX | — | — |
| Wydajność | 2 — PROTOTYPE | PerfProbe, pomiary edytora U08 | NOT AVAILABLE | NOT AVAILABLE | scenariusze 40 bohaterów, build | postacie w scenach | U09-PERF |
| Build gracza | 3 — FUNCTIONAL FOUNDATION | build dev PASS (U08) | NOT AVAILABLE | NOT AVAILABLE | build release | — | build U09 |
| Pipeline grafiki lokalnej (GPU) | 4 — INTEGRATED SYSTEM | FLUX, TRELLIS, gpu_guard, kolejki z checkpointem | NOT AVAILABLE | ręczne kroki | automatyczna recenzja | — | — |
| Raportowanie i paczka GD | 3 — FUNCTIONAL FOUNDATION | report_intel.py, export-review, koszty | NOT AVAILABLE | sekcje NOT RUN | wideo automatyczne | — | U09-REP |
| Koszty i telemetria produkcji | 4 — INTEGRATED SYSTEM | cost_report.py, gpu_jobs.jsonl, energia | NOT AVAILABLE | NOT AVAILABLE | koszt wg obszaru | — | — |
| Dokumentacja i decyzje | 4 — INTEGRATED SYSTEM | GDD, TDD, ART, DECISIONS, HANDOFF | NOT AVAILABLE | GDD 0.2 krótki | pełna specyfikacja vertical slice | — | — |

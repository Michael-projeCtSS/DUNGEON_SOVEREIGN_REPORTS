# Global Project Status · U09

_Wygenerowano 2026-12-15T22:58:57+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Skala: 0 NOT STARTED, 1 DESIGN ONLY, 2 PROTOTYPE, 3 FUNCTIONAL FOUNDATION, 4 INTEGRATED SYSTEM, 5 PRODUCTION READY, 6 FINAL POLISH / OWNER ACCEPTED

| Obszar | Dojrzałość | Co działa | Placeholder | Do poprawy | Nie istnieje | Zależności | Następny krok |
|---|---|---|---|---|---|---|---|
| Silnik i infrastruktura Unity 6 URP | 4 — INTEGRATED SYSTEM | projekt, asmdef, CLI, builder AgentScripts | NOT AVAILABLE | AgentScripts poza repo (kopie w tools/unity) | CI | NOT AVAILABLE | przenieść stabilne buildery do Editor/ |
| Pipeline testów | 4 — INTEGRATED SYSTEM | test-unity.ps1: kompilacja, EditMode (w tym U09Combat/Spatial/World), PlayMode, konsola | NOT AVAILABLE | mało testów PlayMode scen | testy wydajności automatyczne | NOT AVAILABLE | testy wydajności buildu (CP028 harness -dsPerf) |
| Kamera strategiczna 2.5D | 3 — FUNCTIONAL FOUNDATION | NecropolisDirector: podążanie, zoom 12–60 m, obrót; OcclusionFader semantyczny (klasy, histereza, schody zawsze widoczne), GraphicsProfile SMAA ×1,5 | NOT AVAILABLE | płynne zanikanie (dithering) | tryb cinematic | NOT AVAILABLE | dithering okluzji, śledzenie bossa |
| Dungeon Architect (budowanie) | 3 — FUNCTIONAL FOUNDATION | ArchitectCore/Ops/View, VerticalSlice → połączona nekropolia (CP027), progresja węzłów, bramy | prefaby pomieszczeń U05 | integracja z monumentalnymi salami | edytor gracza w nowych lokacjach | RoomTemplateDefinition | węzły ARCH z grafu Production Atlas (docs/production) po COM-01 |
| Szablony pomieszczeń | 2 — PROTOTYPE | RoomTemplateDefinition (dane) | NOT AVAILABLE | NOT AVAILABLE | lokacje U09 jako szablony | kit NK | U09/U10 |
| Synergie pomieszczeń | 2 — PROTOTYPE | SynergyEvaluator + testy | NOT AVAILABLE | NOT AVAILABLE | wizualizacja synergii | NOT AVAILABLE | — |
| Symulacja bohaterów MMO | 3 — FUNCTIONAL FOUNDATION | CP028 HeroWorld: 120 bohaterów z rasą, płcią, klasą, poziomem, umiejętnością, celami, relacjami, gildiami, frakcjami; sezon poza ekranem | NOT AVAILABLE | NOT AVAILABLE | cele, pamięć, ryzyko | GDD | skalowanie populacji wg pomiaru; talenty i handel |
| Drużyny i raidy | 3 — FUNCTIONAL FOUNDATION | CP028: kolejki frakcyjne, automatyczne drużyny 5 (tank/heal/3 DPS), runy gildyjne, ponowienia po porażce, lockouty | NOT AVAILABLE | NOT AVAILABLE | raid 40, kompozycje | symulacja | raidy 10/20/40 |
| AI walki | 4 — INTEGRATED SYSTEM | CombatSim + ArenaGrid (CP027): zasięgi, LOS, kolizje, unikanie stref, plecy, dystans, leczenie zależne od LOS, przerwania, CC; 2 poziomy symulacji zgodne (CP028: 84% vs 81%) | NOT AVAILABLE | NOT AVAILABLE | threat, role, interrupty | symulacja | synchronizacja zdarzeń z animacją, bogatsze rotacje klas |
| Threat / aggro i role | 3 — FUNCTIONAL FOUNDATION | threat, taunt, retargeting, reakcja na śmierć (CombatSim) | NOT AVAILABLE | NOT AVAILABLE | implementacja | AI walki | wizualizacja threat w HUD |
| Pułapki i placeables | 3 — FUNCTIONAL FOUNDATION | pułapki w CombatSim i planie lorda; te same ofiary na obu poziomach symulacji (CP028) | NOT AVAILABLE | NOT AVAILABLE | pułapki działające w scenie | Architect | placeables w Architekcie |
| Jednostki lorda (moby) | 3 — FUNCTIONAL FOUNDATION | szkielety, upiory, elity, Meshy skins w nekropolii, wzmocnienia (plan lorda) | NOT AVAILABLE | modele mobów | moby CREATURE_VARIANTS | art | więcej typów, ulepszenia |
| Bossowie i areny | 4 — INTEGRATED SYSTEM | DSM i Kościany Władca: fazy, telegrafy, enrage; trudność zmienia tempo, czasy rzucania i enrage (CP028) | NOT AVAILABLE | NOT AVAILABLE | boss w scenie U09 | DS rig | nowe mechaniki Mythic+ |
| Ekonomia łupów | 4 — INTEGRATED SYSTEM | Loot + BiS, wersje przedmiotów Heroic/Mythic (+ilvl), koszt łupu dla lorda, ekonomia dusz/utrzymania (CP028) | NOT AVAILABLE | NOT AVAILABLE | pętla nagród | symulacja | handel i wymiana między bohaterami |
| Ekwipunek (dane) | 3 — FUNCTIONAL FOUNDATION | EquipmentDefinition/Set/Slot, testy U07 | NOT AVAILABLE | NOT AVAILABLE | modularny ekwipunek wizualny | art | U09-EQ |
| Polityka, frakcje, wpływ | 2 — PROTOTYPE | CP028: 2 frakcje bohaterów + 8 gildii, reputacja lorda wpływa na wybór lochu; konkurencyjne lochy | NOT AVAILABLE | NOT AVAILABLE | rywale, wydarzenia | GDD | regiony i biomy, trzecia frakcja Władców Krypty jako gracze |
| Kampania rozgałęziona | 1 — DESIGN ONLY | opis GDD | NOT AVAILABLE | NOT AVAILABLE | misje, flagi | — | — |
| Trudność HYBRID (D-010) | 3 — FUNCTIONAL FOUNDATION | CP028: Normal/Heroic/Mythic + Mythic+ (klucze, afiksy) z bramkami odblokowania; sukces zależy od gearu, umiejętności, wiedzy, składu | NOT AVAILABLE | NOT AVAILABLE | implementacja | — | HYBRID kampanii (D-010) później |
| Zapis gry | 3 — FUNCTIONAL FOUNDATION | DungeonSave (wersjonowany) | NOT AVAILABLE | NOT AVAILABLE | zapis świata | — | — |
| UI / HUD | 3 — FUNCTIONAL FOUNDATION | CP030: jeden HUD DsHud (UI Toolkit), HudModel z danych runtime, wspólne komponenty, 3 motywy USS/9-slice (F3), żywe portrety 3D, Talking Head, blokada kliknięć w świat | ramki proceduralne, domyślna czcionka | wybór kierunku A/B/C (PD-003) | ikony umiejętności i statusów, minimapa, obserwacja bohatera (UI-04) | — | CP031: UI-04; po decyzji PD-003 – UI-06 ramki i ikony produkcyjne |
| Lokalizacja PL/EN | 1 — DESIGN ONLY | tekst PL w danych | NOT AVAILABLE | NOT AVAILABLE | pakiet Localization | — | — |
| Rasy bazowe (ciała) | 3 — FUNCTIONAL FOUNDATION | RaceBase, ciała U03F, rigi Humanoid | NOT AVAILABLE | audyt ras U08 | Dwarf/Troll (WIP właściciela) | art | U09-RACE |
| Bohaterowie modularni (wygląd) | 3 — FUNCTIONAL FOUNDATION | drużyna 5 (U08), CharacterAppearance | NOT AVAILABLE | twarze, włosy | wymiana pełnych zestawów | ekwipunek | U09-EQ |
| Postacie UNIQUE_FIXED | 2 — PROTOTYPE | DS v1 (bez rigu) | NOT AVAILABLE | jakość mesha | rig DS, legendy | TRELLIS | U09-CHR-DS |
| Stwory CREATURE_VARIANTS | 1 — DESIGN ONLY | kategoria zdefiniowana | NOT AVAILABLE | NOT AVAILABLE | modele | art | U09-CHR-LEG |
| Animacje humanoidalne | 3 — FUNCTIONAL FOUNDATION | AnimationCatalog, kontrolery ras U03F | NOT AVAILABLE | HumanMale potwierdzenie wideo | klipy walki pełne | źródła | U09-CHR-HM |
| Animacje UNIQUE/stworów | 1 — DESIGN ONLY | — | NOT AVAILABLE | NOT AVAILABLE | rig DS, rig stworów | rig | U09-CHR-DS |
| Kit środowiska nekropolii | 4 — INTEGRATED SYSTEM | moduły NK_*, kontrakt importu (normalne liniowe, aniso 16), geometria bez z-fightingu na posadzkach/schodach/mostach (CP029) | NOT AVAILABLE | przenikające się segmenty sklepień; brak trim sheets i ornamentów | trim/decale ornamentu | NOT AVAILABLE | nowe moduły Vault/Floor, trim sheets (sala modelowa) |
| Monumenty unikalne | 3 — FUNCTIONAL FOUNDATION | 9 TRELLIS z LOD i kolizjami | NOT AVAILABLE | krawędzie żałobnika | relief, funerary | GPU | U09-MON |
| Lokacje GD (sceny) | 3 — FUNCTIONAL FOUNDATION | 4 sceny GD + połączona nekropolia U09_Necropolis_World (CP027) | godła posadzek | szkło, przepaść, ornament | rozgrywka w scenach | kit, monumenty | CP029 jakość świata: sala modelowa |
| Oświetlenie i post-process | 3 — FUNCTIONAL FOUNDATION | światło na pomieszczenie, ekspozycja −0,25 EV, bloom ×0,55, odbarwione światła; Wielka Hala prześwietlona od nowa (CP029) | NOT AVAILABLE | pozostałe sale do prześwietlenia pod poprawne normalne | bake/GI | NOT AVAILABLE | prześwietlenie Ossuarium, Krypty, Sanktuarium |
| VFX | 2 — PROTOTYPE | U05 VFX, ogień dusz | mgła jako płaszczyzny | NOT AVAILABLE | wiry dusz, aura tronu | — | — |
| Nawigacja (NavMesh) | 4 — INTEGRATED SYSTEM | NavMeshSurface, ścieżki 43–174 m | NOT AVAILABLE | NOT AVAILABLE | off-mesh links, schody galerii | NOT AVAILABLE | — |
| Muzyka | 2 — PROTOTYPE | MusicDirector, ShuffleBag, katalog OST (lokalny) | utwory o nieustalonych prawach tylko lokalnie | NOT AVAILABLE | prawa do publikacji | właściciel | — |
| Głosy i dubbing | 3 — FUNCTIONAL FOUNDATION | CP030: Voice Event Director (priorytet, TTL, cooldown, dedup, jawne przerwania) na prawdziwych zdarzeniach walki, napisy PL/EN, Talking Head; TTS U07/U08 | głosy TTS bez odsłuchu (PD-007) | NOT AVAILABLE | rejestr profili głosu (AUD-03), linie dla wszystkich bohaterów | TTS lokalny | AUD-03 rejestr profili głosu |
| SFX i ambient | 1 — DESIGN ONLY | AudioBuses | NOT AVAILABLE | NOT AVAILABLE | biblioteka SFX | — | — |
| Wydajność | 3 — FUNCTIONAL FOUNDATION | build Windows zmierzony 5/20/40 w 1080p i 1440p z SMAA ×1,5 (CP029) | NOT AVAILABLE | NOT AVAILABLE | scenariusze 40 bohaterów, build | postacie w scenach | cienie/LOD/instancing wg pomiaru |
| Build gracza | 3 — FUNCTIONAL FOUNDATION | build dev PASS (U08); CP028 build Windows nekropolii | NOT AVAILABLE | NOT AVAILABLE | build release | — | build release |
| Pipeline grafiki lokalnej (GPU) | 4 — INTEGRATED SYSTEM | FLUX, TRELLIS, gpu_guard, kolejki z checkpointem | NOT AVAILABLE | ręczne kroki | automatyczna recenzja | — | — |
| Raportowanie i paczka GD | 3 — FUNCTIONAL FOUNDATION | report_intel.py, export-review, koszty; CP030: żywy graf produkcji w paczce (documentation/PRODUCTION_*) | NOT AVAILABLE | sekcje NOT RUN | wideo automatyczne | — | U09-REP |
| Koszty i telemetria produkcji | 4 — INTEGRATED SYSTEM | cost_report.py, gpu_jobs.jsonl, energia | NOT AVAILABLE | NOT AVAILABLE | koszt wg obszaru | — | — |
| Dokumentacja i decyzje | 4 — INTEGRATED SYSTEM | GDD, TDD, ART, DECISIONS, HANDOFF; CP030: Production Atlas – docs/production (roadmap/state/decisions/issues), graph.py, Production_Graph.html | NOT AVAILABLE | GDD 0.2 krótki | pełna specyfikacja vertical slice | — | — |

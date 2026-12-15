# Aktualny stan projektu · U09

_Wygenerowano 2026-12-15T11:05:37+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

## Stan bieżący
W toku (INTERIM, po checkpoint 28). Gotowe: połączona monumentalna nekropolia (CP027) z walką przestrzenną (zasięgi, LOS, kolizje, telegrafy), 5-osobowa drużyna i bossowie DSM/Kościany Władca; CP028: żywy świat 120 bohaterów (frakcje, gildie, relacje, cele, wiedza), automatyczne drużyny i kolejki, trudności Normal/Heroic/Mythic + Mythic+ z bramkami, ekonomia lorda (dusze, utrzymanie, koszt łupu, reputacja), zgodność dwóch poziomów symulacji, build Windows z pomiarem 5/20/40 bohaterów. Kit NK_*, monumenty TRELLIS, DSM, Animation Factory. Postacie: fabryka Codexa (U09-CF). Nie rozpoczęte / w toku: jakość świata CP029 (sala modelowa), Architekt CP030, raidy 40, produkcyjny HUD.

## Wyniki testów
| Krok | Wynik | Dowód |
|---|---|---|
| editor | PASS | playMode: stopped; unityVersion: 6000.6.12f1 |
| csharp-compile | PASS | recompile_status completed, failed=false |
| tests-editmode | PASS | 149 passed, 0 failed |
| tests-playmode | PASS | summary: {"total":7,"passed":7,"failed":0,"skipped":0,"inconclusive":0} |
| console | PASS | consoleErrors=0, compilationFailed=false |

## Otwarte zadania
| ID | Cel | Status |
|---|---|---|
| U09-ENV-001 | GD-ENV-001 Brama Upadłych Królów | ART REVIEW REQUIRED |
| U09-ENV-002 | GD-ENV-002 Sala Tronowa Wiecznej Zimy | ART REVIEW REQUIRED |
| U09-ENV-003 | GD-ENV-003 Most Żałobników | ART REVIEW REQUIRED |
| U09-ENV-004 | GD-ENV-004 Królewskie Ossuarium Dusz | ART REVIEW REQUIRED |
| U09-MON | Monumenty z izolowanych referencji | PARTIAL |
| U09-CHR-DS | Rig i animacje Death Sovereign | ART REVIEW REQUIRED |
| U09-CHR-HM | HumanMale prawa noga | ACCEPT_TECH_PENDING_REVIEW |
| U09-CHR-LEG | Postacie legendarne, moby, elity | IN PROGRESS |
| U09-EQ | Modularny ekwipunek MMORPG | IN PROGRESS |
| U09-RACE | Poprawki ras | NOT STARTED |
| U09-VO | Głosy i dialogi PL/EN | PARTIAL |
| U09-REP | Standard raportowania Production Intelligence | IN PROGRESS |
| U09-PERF | Wydajność scenariuszy | NOT STARTED |
| U09-QA | Testy i paczka | PARTIAL |
| U09-DSM-GATE | KRYTYCZNA POPRAWKA GD: dopasowanie peleryny DSM + bramka jakości animacji | ART REVIEW REQUIRED |
| U09-EQ-STD | GLOBAL CHARACTER EQUIPMENT STANDARD: niezależna geometria wyposażenia (hełmy, klasy RIGID/SKINNED/CLOTH, EQ-GATE) | ART REVIEW REQUIRED |
| U09-RIG-REPAIR | GD REVIEW CP021: automatyczna naprawa sztywnych stref (hełmy, korony, czaszka, naramienniki) bez masowej regeneracji 35 modeli | ART REVIEW REQUIRED |
| U09-HEAD-POSE | GD REVIEW CP021: nienaturalne pochylenie głowy – kontroler, retargeting, pozy spoczynkowe | IMPLEMENTED · ART REVIEW REQUIRED |
| U09-SCALE | GD REVIEW CP021: wysokości i proporcje wszystkich ras w finalnych prefabach Unity, wspólna plansza ze skalą metrową | COMPLETE (technicznie) · ART REVIEW REQUIRED |
| U09-HELM-TANKB | GD REVIEW CP022 P0-1: hełm HERO-TANK-B nie przebija się przy pochyleniu głowy | ART REVIEW REQUIRED |
| U09-HEAD-JOINTS | GD REVIEW CP022 P0-3: stawy głowy krasnoluda, gargulca, lodowego konstruktu; rig dwugłowego ogra | ART REVIEW REQUIRED |
| U09-HEIGHT-SSOT | GD REVIEW CP022: jedno źródło prawdy wysokości ras (M/K), anatomiczna i wizualna | COMPLETE (technicznie) |
| U09-MOD-TANKB | GD REVIEW CP023 P0: rzeczywista separacja wyposażenia – HERO-TANK-B jako wzorzec modularnego bohatera | ART REVIEW REQUIRED |

## Decyzje wymagające akceptacji właściciela
- Ocena kierunku balansu (macierz trudności) i ekonomii Władcy (sezon)
- Ocena funkcjonalnego HUD (układ, czytelność) – czy kierunek wizualny „obsydian + brąz” rozwijać do produkcyjnego UI
- Integracja baz orka/trollki Codexa (CP003) na main – po poprawkach Codexa i decyzji właściciela
- ACCEPT_ART należy wyłącznie do właściciela

## Zgodność z wizją
Częściowo zgodny. Sprint buduje monumentalną skalę i tożsamość wizualną nekropolii (filar 3 GDD: czytelna, mroczna fantasy), ale nie posuwa mechaniki odwróconego MMORPG (filary 1–2). Ryzyko: rozrost scen pokazowych przed vertical slice (filar 4).

## Odpowiedzi dla Game Directora
| Pytanie | Odpowiedź |
|---|---|
| Co zostało wykonane? | Kit NK_*, 9 monumentów, 4 sceny GD z NavMesh; rig i 24 stany DS; DSM (Meshy) w Unity z peleryną Cloth i mieczem; intro bossa w Sali Tronowej; 55 assetów Meshy w Unity; Animation Factory; generator raportów i consistency check. |
| Co zostało wykonane częściowo? | Postacie Meshy: zrośnięte szaty (NEEDS_CLOTH_SEPARATION), brak socketów broni; polerowanie scen GD; dopracowanie DSM wg uwag GD. |
| Co nie zostało wykonane? | MODULAR_HERO 9 klas, AI potworów, połączony loch, pomiary wydajności, build Windows U09. |
| Dlaczego? | Priorytet: środowiska GD, potem P0 Death Sovereign i produkcja Meshy; rozgrywka i wydajność są następne w kolejce. |
| Jak zmienił się stan całego projektu? | Środowiska: monumentalne sceny z NavMesh. Postacie: z pojedynczych baz do kilkudziesięciu postaci z rigiem i animacjami. Rozgrywka bez zmian. |
| Czy projekt zbliżył się do wizji gry? | Wizualnie tak; mechanicznie nie. |
| Jakie są największe ryzyka? | Brak vertical slice rozgrywki; jakość TRELLIS zmienna; wydajność ciężkich scen niezmierzona; ścieżki lokalne w historii Git. |
| Jakie decyzje są potrzebne? | Ocena scen GD; historia Git; emblematy GD3/GD4. |
| Które elementy wymagają poprawy artystycznej? | Szkło tronu, ornament bramy, klify przepaści, krawędzie żałobnika, jasność ujęć strategicznych. |
| Które elementy są technicznie gotowe? | Kit NK_*, monumenty z LOD i kolizjami, NavMesh czterech scen, DSM z intro (ACCEPT_TECH do potwierdzenia), import Meshy → Humanoid. |
| Które elementy mają jedynie status placeholdera? | Godła posadzek GD3/GD4, sztandary, mgła przepaści (płaszczyzny). |
| Co powinno być priorytetem kolejnego sprintu? | Połączony vertical slice: loch z 2–3 lokacji, drużyna 5 bohaterów, boss, jedna pętla rozgrywki. |
| Czy obecny kierunek jest zgodny z wizją DUNGEON SOVEREIGN? | Tak w warstwie wizualnej; wymaga powrotu do rozgrywki. |
| Jakie problemy mogą zagrozić dalszemu rozwojowi? | Koszt czasu na sceny pokazowe, brak testów wydajności przy 40 bohaterach, ręczne kroki w łańcuchu assetów. |

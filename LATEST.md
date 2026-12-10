# Dungeon Sovereign · U09 · CP022 · INTERIM / IN PROGRESS

- **Opublikowano:** 2026-12-10T15:09:01+00:00
- **Commit produkcyjny:** `e00a050d14392f030c42a8858239f252a51cf5f4` — U09 checkpoint 22: GD review CP021 (shared hero controller, HeadPosture, scale fix, rigid region repair)
- **Testy Unity:** 2026-12-10T15:02:27.1266436Z — editor PASS, csharp-compile PASS, tests-editmode PASS, tests-playmode PASS, console PASS
- **Spójność:** intel 0 ERROR / 0 WARN; archiwa 0 ERROR / 1 WARN
- **Koszty (PLN):** U09 969.92 (hipotetyczna wartość tokenów), projekt 2130.22; faktyczny dodatkowy koszt API 0
- **Meshy:** saldo 587 kredytów
- **Checkpoint:** [checkpoints/U09/CP022](checkpoints/U09/CP022) · **Galeria:** [galleries/U09](galleries/U09/README.md) · **Release:** https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/releases/tag/U09-CP022

---
# Executive Summary · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



## Główny cel

Zbudować cztery lokacje nekropolii z plansz Game Directora (GD-ENV-001…004) jako połączone, monumentalne przestrzenie Unity URP oraz kontynuować produkcję postaci, animacji i głosów.



## Cele dodatkowe

- Unikalne monumenty z izolowanych referencji (TRELLIS.2) z pełną obróbką, LOD i kolizjami

- Wspólny kit proceduralny nekropolii NK_*

- Rig i animacje Death Sovereign, diagnostyka HumanMale

- Legendy, moby, elity, modularny ekwipunek bohaterów, głosy PL/EN

- Stały standard raportowania Production Intelligence

- Prywatność repozytorium: usunięcie lokalnych ścieżek, audyt sekretów



## Stan przed sprintem

U08: Wielka Sala, rotunda i krypta jako blockout; 10 rekwizytów TRELLIS; DS v1 bez riggingu; drużyna 5 bohaterów z rigiem Humanoid; dubbing DS EN/PL bez odsłuchu.



## Stan po sprincie

W toku (INTERIM, po checkpoint 22). Gotowe: kit NK_* (33 moduły), 9 monumentów TRELLIS z Mesh LOD, cztery sceny GD z NavMesh; Death Sovereign: rig, 24 stany animacji, wersja Meshy (DSM) z peleryną Cloth, mieczem WeaponGrip, śmiercią na podłodze i intro w Sali Tronowej (PL/EN, aura, przywołanie); produkcja Meshy: 12 przywódców ras, Crypt Lords 002–007 (w tym Void Lord), 11 stworów, 17 elementów zbrojowni, drużyna 5 bohaterów — w Unity z rigiem (ART REVIEW REQUIRED); Animation Factory (202 klipy). Nie rozpoczęte: MODULAR_HERO 9 klas, AI potworów, połączony loch, pomiary wydajności U09, build Windows U09.



## Najważniejsze osiągnięcia

- 4 sceny GD (Brama, Sala Tronowa v2, Most, Rotunda) z pełnym NavMesh (PathComplete 113–174 m)

- 11 zadań TRELLIS kolejki B wykonanych na pierwszym planie bez OOM (kontrola pamięci + zwalnianie modeli ComfyUI)

- Bramka płaskości siatki wykryła płaską kartę tronu; przegląd wizualny wykrył płaszczyznę tła w koszu-koronie

- Kit NK_* rozszerzony o lód v2, sople, kosz-koronę i ekran tronu

- Mesh LOD Unity 6 (13–14 poziomów) na 10 monumentach

- Audyt historii Git: 0 kluczy/tokenów/haseł; ścieżki lokalne usunięte z bieżących plików

- Death Sovereign Meshy (DSM): jeden prefab z peleryną Unity Cloth (haft 4K), mieczem 24k + LOD1 i materiałem ciemnej królewskiej stali

- Intro bossa w Sali Tronowej z DSM: siad na tronie, wstanie przy wbitym mieczu, 3 kwestie PL/EN, aura lodu, przywołanie 4 nieumarłych

- Śmierć DSM na podłodze (GroundContact), peleryna z kolizją podłogi

- Nocna produkcja Meshy: 55 assetów z rigiem i importem do Unity, ledger kredytów zgodny z saldem

- Consistency check raportu (sprzeczności intel ↔ fakty)

- DSM: peleryna dopasowana do barków, szyi i pleców (refit lokalny, klamry, przejście zbroja→tkanina), plansza BEFORE/AFTER

- DSM: bramka jakości animacji g1→g4 — wymienione wstawanie, siad, blok, bieg; miecz bez teleportów (dłoń niesie miecz przy wbijaniu i podnoszeniu)

- DSM: intro v5 PL/EN i reel przeglądu animacji

- GLOBAL EQUIPMENT STANDARD: audyt 35 modeli, HeadgearMount/VisorHinge, demo HERO-TANK z hełmem RIGID i bez hełmu (BEFORE/AFTER, wideo EQ-GATE)

- CP022: wspólny kontroler bohaterów + HeadPosture (głowa Idle 38° → 12°), korekta skali 35 prefabów Meshy (błąd pomiaru bounds), automatyczna naprawa sztywnych stref 35 modeli (korona p95 0,10 → 0,00), wyjaśnienie 9 kredytów Meshy



## Najważniejsze niepowodzenia

- GD2-THRONE z TRELLIS: płaska karta (głębokość 0,001) — odrzucony, zastąpiony proceduralnym NK_ThroneScreen + tron U08

- GD1-CROWNBRAZIER z TRELLIS: wtopiona płaszczyzna tła — odrzucony, zastąpiony proceduralnym NK_CrownBrazier

- Żałobnik GD3: po wycięciu turkusowej smugi pozostały postrzępione krawędzie

- HERO-TANK: wycięcie hełmu w Blenderze zostawia pustą skorupę bez czaszki; ciało bez hełmu v1 (Meshy multi-image) miało skorupę hełmu z tyłu głowy

- CP022: humanoid look-at IK pogorszyło pochylenie głowy (usunięte); naprawa czaszki odrzucona w QA dla HERO_TANK (broda) i LDR_DWARF (staw głowy przy szyi)



## Problemy rozwiązane

- Bramka głębokości w łańcuchu u09_prop_chain.sh

- Automatyczne czyszczenie ścieżek w FBX (fbx_scrub)

- Odwrócony znak nachylenia łańcuchów (ChainBetween)

- Prześwietlony lód — ciemniejsza, półprzezroczysta baza

- Opadające głowy postaci (klipy orka na ludzkich rigach); za niskie prefaby Meshy (pomiar z bounds renderera)



## Nowe problemy

- Szkło lancetów w Sali Tronowej nadal zbyt jasne

- Godło posadzki (płatek DS) użyte w GD3 i GD4 zamiast emblematów z plansz

- Brak klifów/wodospadów w przepaści, brak reliefu tympanonu i ornamentu łuku bramy

- Sceny ciemne w ujęciach strategicznych

- Wszystkie nakrycia głowy i naramienniki modeli Meshy deformują się w animacji (backlog napraw P2/P3)

- Dwie niespójne tabele wysokości ras; 3 modele ze stawem głowy na wysokości szyi (re-rig Blender)



## Regresje

- Ujęcia Sali Tronowej v1 zostały nadpisane (brak wersjonowania); scena v1 jest w commicie dae784f — do odtworzenia na potrzeby przed/po



## Niewykonane zadania

- Szaty i peleryny przywódców i Crypt Lords jako osobne siatki Cloth; indywidualne wyposażenie (Void Lord: szata + broń)

- MODULAR_HERO: sloty i sockety wyposażenia, 9 klas, poziomy Starter→Legendary; drużyna 5 z umiejętnościami

- Audyt i nowe bazowe modele ras (obie płcie) w standardzie Meshy (ONE ART STYLE)

- Rig upiora (własny szkielet), skrzydła gargulca, zachowania AI potworów i elit

- Połączony loch Plac→Brama→Wielka Hala→Most→Ossuarium→Krypta→Sala Tronowa

- Pomiary wydajności 5/40 bohaterów; build Windows U09



## Decyzje wymagające akceptacji właściciela

- Ocena artystyczna czterech scen GD (ART REVIEW REQUIRED)

- Czy przepisać historię Git, aby usunąć lokalne ścieżki z 30 plików historycznych (obecnie: NIE zatwierdzone)

- Emblematy posadzek GD3/GD4 — wierne planszy czy wspólny symbol DS

- ACCEPT_ART DSM: peleryna r3, zestaw animacji (lista ACCEPT/REJECT), intro v5

- Bieg DSM zastąpiony ciężkim chodem ×1,6 — czy GD chce osobnego klipu biegu z wielkim mieczem

- HERO-TANK: akceptacja głowy bez hełmu (fryzura, twarz - nowy element, ART-004) i hełmu RIGID; czy zastąpić stary model HERO-TANK nowym (HERO-TANK-B + hełm)

- Kanoniczna tabela wysokości ras (dane ras vs tabela M/K z u03_produce)



## Rekomendowany kierunek kolejnego sprintu

- Dokończyć U09: postacie, animacje, głosy, plansze porównawcze, wydajność

- Następnie połączony vertical slice lochu z czterech lokacji

- Naprawy P2 standardu wyposażenia: wagi koron/hełmów postaci niezdejmowalnych (Blender), sztywne naramienniki bohaterów

- Blender: re-rig stawu głowy LDR_DWARF/CRE_GARGOYLE/CRE_ICE_CONSTRUCT, broda HERO_TANK jako osobna siatka; niezależne naramienniki bohaterów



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

---

# Sprint Requirements Traceability · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| ID | Cel | Priorytet | Status | Wykonane prace | Dowody | Testy | Ograniczenia | Pozostało | Zależności |

|---|---|---|---|---|---|---|---|---|---|

| U09-ENV-001 | GD-ENV-001 Brama Upadłych Królów | P0 | ART REVIEW REQUIRED | Scena U09_GateOfFallenKings: most 6 przęseł, plac 72×48 na podium, schody 2-biegowe, brama GothicGate ×(1.4,2,1.4), fasada 3 kondygnacje, posągi GD1KingStatue ×1.55, kosze-korony, mgła przepaści; v2 atmosfery: jaśniejsza zimna mgła powietrzna, ambient, niebo, mgła skalowana odległością kamery strategicznej | reports/U09/unity/gate/*.png (11 ujęć); przed/po tą samą kamerą: reports/U09/unity/compare/ | NavMesh v2: most→plac 80 m i plac→taras 45 m PathComplete; most→próg bramy PathPartial (koniec 0,75 m przed punktem z=33 w progu) | Brak reliefu tympanonu i ornamentu łuku z koronami | relief, ornament, klify | GD1-RELIEF (referencja istnieje) |

| U09-ENV-002 | GD-ENV-002 Sala Tronowa Wiecznej Zimy | P0 | ART REVIEW REQUIRED | Throne v2: sople, formacje lodu, kosze dusz, gwardia GD2, NK_ThroneScreen, rękawy kolumn GD2Column, profile A/B/C; v2 atmosfery: jaśniejsza zimna mgła powietrzna, ambient, niebo, mgła skalowana odległością kamery strategicznej | reports/U09/unity/throne_v2/; przed/po tą samą kamerą: reports/U09/unity/compare/ | NavMesh 113,9 m PathComplete | ujęcia v1 nadpisane (scena v1 w dae784f) | przed/po z v1 | NOT AVAILABLE |

| U09-ENV-003 | GD-ENV-003 Most Żałobników | P0 | ART REVIEW REQUIRED | Scena U09_BridgeOfMourners: przęsła A/B, bastion 32×32 z łańcuchami, żałobnicy ×4, kolosy, brama daleka z wardenami GD4, 18 wież, burzowe niebo; v2 atmosfery: jaśniejsza zimna mgła powietrzna, ambient, niebo, mgła skalowana odległością kamery strategicznej | reports/U09/unity/bridge/; przed/po tą samą kamerą: reports/U09/unity/compare/ | NavMesh 174 m PathComplete | Emblemat posadzki = płatek DS (odchylenie od GD3); brak klifów i wodospadów | emblemat GD3, klify | NOT AVAILABLE |

| U09-ENV-004 | GD-ENV-004 Królewskie Ossuarium Dusz | P0 | ART REVIEW REQUIRED | Scena U09_RoyalOssuaryRotunda: 16-kąt, nisze, galerie, kopuła RibDome44Oculus, przedsionek i sanktuarium, 8 sarkofagów, kryształ na 4 łańcuchach, marmur; v2 atmosfery: jaśniejsza zimna mgła powietrzna, ambient, niebo, mgła skalowana odległością kamery strategicznej | reports/U09/unity/rotunda/; przed/po tą samą kamerą: reports/U09/unity/compare/ | NavMesh PathComplete | Emblemat = płatek DS; brak wirów dusz VFX | emblemat GD4, VFX | NOT AVAILABLE |

| U09-MON | Monumenty z izolowanych referencji | P0 | PARTIAL | 9 przyjętych do Unity z Mesh LOD i kolizjami; 2 odrzucone (płaska karta, tło) i zastąpione kitem | reports/U09/review/*/sheet.png, reports/U09/data/mesh_queue_b.jsonl | bramka głębokości; przegląd arkuszy | Żałobnik: postrzępione krawędzie po wycięciu smugi | GD1-RELIEF, GD3-FUNERARY | kolejka GPU |

| U09-KIT | Wspólny kit nekropolii | P0 | ACCEPT_TECH | 33 moduły, 12 materiałów URP, lód v2, sople, kosz-korona, ekran tronu | prefaby Prefabs/Environment/NecroKit | build kitu bez błędów | ostrzeżenie: Vault8x8R samoprzecinający się wielokąt; ACCEPT_TECH = ocena wykonawcy, nie właściciela | NOT AVAILABLE | NOT AVAILABLE |

| U09-CHR-DS | Rig i animacje Death Sovereign | P1 | ART REVIEW REQUIRED | DSM (Meshy, ACCEPT_ART_SOURCE): ciało 150k z rigiem mixamo z palcami, materiał v2 (ciemna królewska stal, granat, srebrny ornament, lodowa emisja), peleryna HP zdecymowana do 14k (UV i haft 4K zachowane) na Unity Cloth z kolizją ciała i podłogi, miecz Meshy 24k + LOD1 na WeaponGrip (chwyt z klipów źródłowych), 24 stany kontrolera AC_U09_DS_V2. Biblioteka animacji zainstalowana (Animation Factory). Death: GroundContact (CPU-skinning próbki ciała) kładzie ciało na podłodze (min y −0,04 m zamiast −0,30 m), peleryna ląduje na kolizji podłogi. Sala Tronowa (lokalna scena U09_ThroneOfEternalWinter_DSM): DSM siedzi na tronie (uniesienie bioder + IK stóp FootPlant), wstaje autorskim klipem przy wbitym mieczu (WeaponGrip.plantWorldLock), podnosi miecz, 3 kwestie PL/EN, muzyka OST-003 z duckingiem, aura lodu (proceduralne VFX), przywołanie 4 nieumarłych (SummonGroup), postawa bojowa. | reports/U09/review/meshy/ds/DSM_throne_intro_PL.mp4; reports/U09/review/meshy/ds/DSM_v3_armed_playmode.mp4 | DSM: avatar valid, 52 kości, 30 palców; Play Mode: sonda Death (ciało min y −0,04 m, kolizja peleryny 1 sfera + 7 kapsuł), sonda tronu co 0,35 s (stopy w siadzie 12,15 m = cel, biodra po wstaniu 13,45 m = Idle, 4/4 przywołane); filmy v3 (1008 kl.) i intro 36 s ×2 języki | Autorski klip wstawania: na początku kolana unoszą się (stopy na krawędzi siedziska ~0,5 s); korzeń przesuwa się 0,31 m z tronu na stopień w trakcie wstawania; w szerokich ujęciach jasne światło sceny rozjaśnia zbroję; scena z DSM lokalna (asset Meshy poza publicznym repo). | odbiór artystyczny właściciela (ACCEPT_ART) DSM i intro; ewentualne przyciemnienie bazy peleryny po ocenie w świetle tronu | NOT AVAILABLE |

| U09-CHR-HM | HumanMale prawa noga | P1 | ACCEPT_TECH_PENDING_REVIEW | Diagnoza wideo Play Mode (FrameRecorder, Time.captureFramerate=30, Animator na własnym update gry): Idle→Walk→Run→Walk→Idle, kamera bok→przód→3/4→tył. Regresja: test PlayMode U09CharacterRegressionPlayTests.HumanMale_IdleWalkRun_LegsStayCorrect (PF_U03F_HumanMale i PF_U08_HeroTank_v1_Rig; kolano zgina się do przodu, kąt kolana, stopy nad podłogą, naprzemienne kroki) — PASS. | reports/U09/unity/hm_play/hm_tank_playmode_locomotion.mp4, hm_contact_side_front.png | Play Mode 360 klatek; obie nogi naprzemiennie, kolana zginają się do przodu w chodzie i biegu; brak defektu prawej nogi | Defekt z U08 był artefaktem próbkowania w edytorze (SampleAnimation), nie rigu; poprawka rigu niepotrzebna. Ocena wizualna przez agenta — potwierdzenie właściciela w odbiorze. | potwierdzenie właściciela | NOT AVAILABLE |

| U09-CHR-LEG | Postacie legendarne, moby, elity | P1 | IN PROGRESS | Meshy: 12 przywódców ras, Crypt Lords CRYPT-002..007 (w tym Void Lord), 12 stworów nekropolii w Unity z awatarami Humanoid; nagrania Play Mode przywódców i stworów. | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | indywidualne wyposażenie i bronie; szaty jako osobne siatki Cloth (LDR-HELF/WELF/UNDEAD, CRYPT-002/004/007); rig upiora (własny szkielet), skrzydła gargulca; animacje ceremonialne i społeczne; zachowania AI | NOT AVAILABLE |

| U09-EQ | Modularny ekwipunek MMORPG | P1 | IN PROGRESS | Zbrojownia Meshy: 17 broni, tarcz i elementów zbroi w Unity (prefaby z gripem); drużyna 5 bohaterów Meshy z rigiem. | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | MODULAR_HERO: sloty, sockety, zakładanie i zdejmowanie, poziomy Starter→Legendary, 9 klas | NOT AVAILABLE |

| U09-RACE | Poprawki ras | P2 | NOT STARTED | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Prace Dwarf/Troll właściciela w drzewie roboczym — nie dotykać | całość | decyzja właściciela |

| U09-VO | Głosy i dialogi PL/EN | P2 | PARTIAL |  / Checkpoint 10: profil B DS w prawdziwej scenie tronu: BossIntroSequence (siedzi → wstaje → DS2_INTRO_01 CINEMATIC → aura + DS2_PHASE_01 POWER + rozbłysk światła → przywołanie → gardą), PL i EN; muzyka z wyciszaniem pod głosem (OST lokalnie). |  / reports/U09/unity/throne_demo/ds_throne_demo_{EN,PL}_voice.mp4 (Play Mode; audio zmiksowane offline wg tej samej osi czasu); wersja z muzyką tylko w .local (prawa nieustalone) | NOT AVAILABLE | Odsłuch tylko przez człowieka | Kontynuacja głosów legend i ras PL/EN; odsłuch człowieka (NOT RUN); muzyka w paczce po potwierdzeniu praw | postacie |

| U09-GIT | Prywatność repozytorium | P0 | COMPLETE | Ścieżki usunięte z bieżących plików; fbx_scrub w łańcuchach; audyt 36 commitów: 0 sekretów; historia nieprzepisana (brak zgody) | docs/REPO_PRIVACY.md | grep przed każdym commitem | Ścieżki pozostają w historii | decyzja właściciela o historii | NOT AVAILABLE |

| U09-REP | Standard raportowania Production Intelligence | P0 | IN PROGRESS | docs/REPORTING_STANDARD.md, tools/report_intel.py, inwentarz Unity, dane intel / Korekta integracji: zakładka U09 i karta z 21 sekcjami w Mr. Mak (publish-workspace), oceny grafik/kategorii i decyzje GD w REPORT.html, tabele bez zagnieżdżonego przewijania, raport INTERIM, jeden generator --all (Mr. Mak + HTML + MD/JSON/CSV + ZIP + statystyki kumulatywne). | reports/U09/package/REPORT.html / exports/review/DUNGEON_SOVEREIGN_U09_REVIEW.zip; workspace/workspace.json (dungeon-sovereign-u09); reports/history/cumulative/ | generacja bez błędów | Część sekcji NOT RUN do końca sprintu | integracja z export-review, wideo, wydajność; automatyczna kontrola spójności statusów (tools/consistency_check.py) działa w report_intel | NOT AVAILABLE |

| U09-PERF | Wydajność scenariuszy | P1 | NOT STARTED | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | całość | postacie w scenach |

| U09-QA | Testy i paczka | P0 | PARTIAL | Testy regresji PlayMode: HumanMale_IdleWalkRun_LegsStayCorrect i DeathSovereign_BossMarchGuardAndPlantedSword (2/2 PASS, 15,7 s); walidacja paczki REVIEW (CRC, SHA-256, odnośniki, prywatne dane, odtwarzanie mediów w przeglądarce). | Assets/DungeonSovereign/Tests/PlayMode/U09CharacterRegressionPlayTests.cs; exports/review/DUNGEON_SOVEREIGN_U09_REVIEW.zip | NOT RUN | NOT AVAILABLE | Pełny tools/test-unity.ps1 na koniec sprintu; build standalone; wydajność 5/40 jednostek. | NOT AVAILABLE |

| U09-DS-MESH-V4 | Korekta krytyczna siatki DS: DS-CAPE-V3-B REJECT_ART, DS-CAPE-V4 REQUIRED | P0 | ARCHIVED | Test A wykazał przyczynę: ciało (nie peleryna) nosiło tkaninę obrazu 3D — płaty z ramion przewiązane w V2 do ud i łydek, stara skorupa peleryny dociągnięta w V2 do kapsuł nóg (ciemne „kapsuły”), zapadnięte płachty przy kostkach, boczne płaty i kolec przy bucie. V4: klasyfikacja wszystkich ścian (arm_cloth 6487, pulled_shell 26422, floor_shell 3311, side_flap 2582, warm_cloth 1213, hanging 366 usuniętych; stopy, dłonie, głowa chronione), lokalna rekonstrukcja tyłu nóg i pasa (lustro przedniego pancerza segmentu + gładka płyta stalowa, wagi tylko kości segmentu), nowa peleryna V4 (własna siatka 2235 wierzchołków, własne UV, proceduralna tkanina, nic z oryginału; wagi tylko Spine2 + łańcuchy peleryny), CapeClothRig: kapsuły tułowia dopasowane do spoczynkowej peleryny. Bieg: Pro Magic Standing Run Forward (pochylenie tułowia 17,7° zamiast 30,1°). | reports/U09/unity/ds_mesh_fix/CMP_A_no_cape_before_after.mp4; reports/U09/unity/ds_mesh_fix/CMP_B_cape_only_before_after.mp4; reports/U09/unity/ds_mesh_fix/CMP_CD_full_before_after.mp4 | tools/test-unity.ps1 09.12.2026: EditMode 98/98, PlayMode 7/7, konsola 0 błędów; Play Mode nagrania A/B/C+D (927 klatek każde) | Decyzja właściciela: DS V4 = ARCHIVE (zastąpiony przez DSM). | NOT AVAILABLE | NOT AVAILABLE |

| U09-DSN | Nowy Death Sovereign od podstaw (Character Factory V2) | P0 | ARCHIVED | Referencje (przewodnik pozy, szersza poza A), 12 kandydatów 3D, bramka geometrii z progami, rig 52 kości z palcami (wagi geodezyjne), test ekstremalnych póz, import Unity (Humanoid z palcami), test animacji bez wyposażenia, porównanie z V4, paleta B. Miecz v2 na nowym ciele (socket, chwyt ze szkieletu źródłowego, IK drugiej dłoni, miecz wbity w trybie Rest) i test z mieczem. 12 koncepcji peleryny. | reports/U09/review/dsn/ | bramka geometrii DSN-I: PASS (auto) · awatar valid, 30 kości palców · nagranie Play Mode 786 klatek · test z mieczem 1008 klatek (16 stanów) | Decyzja właściciela: DSN v1 = ARCHIVE (zastąpiony przez DSM). | NOT AVAILABLE | NOT AVAILABLE |

| U09-DSM-GATE | KRYTYCZNA POPRAWKA GD: dopasowanie peleryny DSM + bramka jakości animacji | P0 | ART REVIEW REQUIRED | Peleryna: lokalny refit w Blenderze ze źródła Meshy (tools/blender/u09_dsm_cape_refit.py: mapowanie biegunowe wokół tułowia, powierzchnia wewnętrzna z obwiedni tułowia pod naramiennikami, kołnierz z klamrami z przodu, panele dolne odchylone do tyłu, reguła zwisu, 14k tri, mapa swobody w kolorze wierzchołków); Unity Cloth: tablica swobody wypiekana per unikalna pozycja (6798 cząstek, błąd kolejności 0,0000, 1068 przypiętych), kapsuły ramion dopasowane. Animacje: kontroler AC_U09_DSM (kopia; DS V4/DSN bez zmian), bramka g1→g4 z metrykami (chwyt, poślizg miecza, kolana/stopy, poślizg stóp, skok bioder), Meshy Animation Library (3 akcje, 9 kredytów) dla siadu/wstawania; WeaponGrip: PlantedOneHand, plantHandLock (dłoń niesie miecz przy wbijaniu i podnoszeniu), plantFollowKnees + osobne przesunięcia dla dwóch rąk i jednej ręki, Snap przy cięciu; BossIntroSequence: poprawiona nazwa stanu przemowy (Speech). | reports/U09/review/meshy/ds/DSM_cape_fit_AB.jpg; reports/U09/review/meshy/ds/DSM_stand_v4_v5_AB.jpg; reports/U09/review/meshy/ds/DSM_anim_review_reel.mp4; reports/U09/review/meshy/ds/DSM_throne_intro_v5_PL.mp4 | bramka g4: 25 segmentów / 2462 klatki — stany walki i ruchu: chwyt maks. 0,04–0,14 m, poślizg miecza 0; stany z wbitym mieczem: chwyt śr. ≤0,094 m (poślizg = obrót nadgarstka na głowicy, nie teleport); sonda tronu co 0,5 s: dłoń główna 0,04–0,10 m przez cały siad/wstanie/przemowę/podniesienie, stopy dryf <0,1 m | metryka knee_over_feet nie odróżnia stóp złączonych od kolan rozchodzących się (oceniono wzrokowo, plansza AB); skoki w harnessie na granicach segmentów (Boss_Idle po biegu, Boss_Block po HeavyStrike, SitDown po Death) — artefakt resetu pozycji; Speech: krótkie obniżenie bioder ~7 cm przy przejściu ze wstawania | ACCEPT_ART właściciela: peleryna, wybrane animacje, intro v5 | U09-CHR-DS |

| U09-EQ-STD | GLOBAL CHARACTER EQUIPMENT STANDARD: niezależna geometria wyposażenia (hełmy, klasy RIGID/SKINNED/CLOTH, EQ-GATE) | P0 | ART REVIEW REQUIRED | docs/CHARACTER_GEOMETRY_STANDARD.md sekcja EQ; HeadgearMount, VisorHinge, EquipmentRigidity, HeadTurnProbe; audyt 35 rigów (u09_equipment_audit.py: rozciąganie krawędzi korony/głowy/barków przy obrocie głowy i ruchu ręki) + klasyfikacja (u09_equipment_classify.py); HERO-TANK: próba Blendera (FAIL: brak czaszki pod skorupą) → Meshy: ciało bez hełmu (v1 multi-image FAIL: skorupa z tyłu czaszki; v2 meshy-7.1 z przodu OK) + hełm jako izolowany rekwizyt, dopasowany testem przecięć trójkątów (u09_helmet_fit.py: 0 przecięć), RIGID na Head socket | reports/U09/review/equipment/EQ_audit_head_board.jpg, reports/U09/review/equipment/EQ_HERO-TANK_BEFORE_AFTER_rest.jpg, reports/U09/review/equipment/EQ_HERO-TANK_BEFORE_AFTER_headturn.jpg, reports/U09/review/equipment/EQ_HERO-TANK_gate.mp4, reports/U09/data/equipment_audit.csv | U09HeadgearTests 4/4 PASS (equip/unequip/swap, sztywność względem kości Head, odrzucenie hełmu skinned/cloth, zawias przyłbicy); EditMode 99/99; audyt Blender 35/35 modeli | mimika NOT AVAILABLE (Meshy bez blendshape i kości szczęki); przyłbica przetestowana jednostkowo, HERO-TANK nie ma przyłbicy; naramienniki HERO-TANK-B nadal wtopione (P2); emblemat i detale pancerza nowego ciała różnią się od oryginału | P2: wagi nakryć głowy postaci niezdejmowalnych (15 modeli), naramienniki RIGID (17 modeli); P3: kaptury, czaszki; kolejne hełmy bohaterów według nowego pipeline | Meshy (kredyty z planu: 2x image-to-image przód/tył + 1 hełm, 1 multi-image + 1 image-to-3d ciała, 1 hełm, 2 rigi) |

| U09-RIG-REPAIR | GD REVIEW CP021: automatyczna naprawa sztywnych stref (hełmy, korony, czaszka, naramienniki) bez masowej regeneracji 35 modeli | P0 | ART REVIEW REQUIRED | RigidRegionRepair (Editor) + RigStrain; U09RIG wsadowo na 35 prefabach Meshy, wynik zapisany jako SK_<prefab>_EQR.asset obok FBX (źródłowe FBX nietknięte, idempotentne); wizualne QA: naprawa głowy odrzucona dla HERO_TANK (strzępi zrośniętą brodę) i LDR_DWARF (pęknięcie przez twarz, staw głowy na wysokości szyi) – oba zachowują naprawę barków | reports/U09/review/rigrepair/RIG_REPAIR_heads_1of3.jpg, reports/U09/review/rigrepair/RIG_REPAIR_shoulders_1of2.jpg, reports/U09/review/rigrepair/RIG_REPAIR_closeups_BEFORE_AFTER.jpg, reports/U09/data/pose/rig_repair.json | korona p95 mediana 0,102 → 0,000 (modele z koroną <1 %: 2 → 28/35); głowa p95 0,302 → 0,224; płyty barków (18 modeli) p95 0,236 → 0,090; strefa barków p95 0,207 → 0,223 (odkształcenie przeniesione na krawędź płyty) | to nadal naprawa wagami (TYMCZASOWA wg standardu) – docelowo niezależne siatki hełmów/koron/naramienników; staw głowy na wysokości szyi w LDR_DWARF, CRE_GARGOYLE, CRE_ICE_CONSTRUCT wymaga re-rigu w Blenderze; broda HERO_TANK jako osobna siatka | Blender: re-rig stawu głowy (3 modele), broda HERO_TANK; niezależne naramienniki i hełmy dla bohaterów/legend/bossów | brak kredytów Meshy (0 zadań) |

| U09-HEAD-POSE | GD REVIEW CP021: nienaturalne pochylenie głowy – kontroler, retargeting, pozy spoczynkowe | P0 | IMPLEMENTED · ART REVIEW REQUIRED | przyczyna: AC_DS_Humanoid_Test odtwarzał klipy SK_OrcMale (przygarbiony ork) na wszystkich ludzkich postaciach (spojrzenie w dół śr. 38–47°); pozy bind poprawne (tułów −6…+3°). Nowy AC_U09_Hero_Shared (klipy Quaternius UAL CC0 z wypalonym rootem – oryginały mają obrót ciała ~180°) + HeadPosture (LateUpdate, zakres −20…+12°, 40 % korekty na szyję). Przypisany do 35 prefabów Meshy; HeadPosture także w DSM | reports/U09/review/rigrepair/CP022_BEFORE_AFTER_rig_head_scale.mp4, reports/U09/data/pose/pose_audit_before.json, reports/U09/data/pose/pose_audit_posture.json | U09HeadPostureTests 4/4 PASS; spojrzenie Idle 38,3° → 11,8° (max 12,0), Attack 47,2° → 9,9°; korpus Attack +27° (wypad klipu) | DSM (Mixamo) zachowuje własny kontroler; jego spojrzenie w idle ~25° to postawa bojowa – do decyzji; AC_Library używa Swim_Idle_Loop jako idle (do poprawy) | ocena właściciela na wideo; ewentualne dostrojenie limitów per postać | NOT AVAILABLE |

| U09-SCALE | GD REVIEW CP021: wysokości i proporcje wszystkich ras w finalnych prefabach Unity, wspólna plansza ze skalą metrową | P0 | COMPLETE (technicznie) · decyzja GD potrzebna | błąd U09LDR: wysokość z Renderer.bounds (AABB importera ~1,2× za duży) → wszystkie 35 prefabów Meshy za niskie (bohaterowie −9…−23 %, przywódcy −6…−47 %, konstrukty −29…−43 %); U09HGT mierzy BakeMesh + TRS, FixScale koryguje root (odchyłka 0,0 %); U09LDR poprawiony na przyszłość | reports/U09/review/scale/SCALE_races_BEFORE.jpg, reports/U09/review/scale/SCALE_races_AFTER.jpg, reports/U09/review/scale/SCALE_heroes_crypt_creatures_AFTER.jpg, reports/U09/data/pose/heights_before.csv, reports/U09/data/pose/heights_after.csv | audyt 35 + bazy U03F + Bodies: Meshy 0,0 % po korekcie; U03F/Bodies ±0,5 % (wyjątki TrollMale +4,5 %, Body Troll −2,4 %) | dwie niespójne tabele wysokości (dane ras / U09LDR vs tools/local_ai/u03_produce.py M/K) – kanoniczna wymaga decyzji | po decyzji: ujednolicenie danych ras i ponowne FixScale; audyt proporcji (nogi/barki/głowa) baz ras | NOT AVAILABLE |

| U09-CREDITS-9 | GD REVIEW CP021: wyjaśnić różnicę 9 kredytów Meshy (koniec CP020 → start CP021) | P1 | COMPLETE | saldo 723 odczytane 09:38:12Z, 2 s przed trzema zadaniami animate_model DSM (Sit to Stand, Stand to Sit, Chair Sit Idle; 3 × 3 kredyty) w CP020; następny odczyt 714 na starcie CP021. Rejestr kończył się na CP019 – uzupełniony o CP020 i CP021 (CP021: 127 kredytów, saldo 587) | reports/U09/data/meshy/meshy_ledger.jsonl | suma zadań = różnica sald (CP020 9, CP021 127) | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE |



## Commity

| Hash | Data | Opis |

|---|---|---|

| e00a050 | 2026-12-10 | U09 checkpoint 22: GD review CP021 (shared hero controller, HeadPosture, scale fix, rigid region repair) |

| 4c01c5c | 2026-12-10 | U09 CP021: handoff and publication record |

| a9f9477 | 2026-12-10 | U09 CP021: report data (equipment standard intel, audit, tests, costs, history) |

| 973e0ab | 2026-12-10 | U09 checkpoint 21: global character equipment standard (independent equipment geometry) |

| aa6c854 | 2026-12-10 | U09 CP020: handoff and publish key videos (intro v5, animation review reel) |

| cbf511a | 2026-12-10 | U09 CP020: report data (DSM cape fit + animation gate intel, tests, costs, history) |

| ee241f4 | 2026-12-10 | U09 checkpoint 20: DSM cape fit and animation quality gate (GD critical fix) |

| 8d74f22 | 2026-12-10 | U09 CP019: report data after package rebuild (history, cumulative, package consistency) |

| ef4b8f3 | 2026-12-10 | U09: GitHub Reports publishing, archive-level consistency checks, report source fixes after GD review of CP19 |

| 31da5fa | 2026-12-10 | U09 checkpoint 19: DSM integration - Death grounded, cape floor collision, throne room boss intro |

| 8c340a1 | 2026-12-10 | U09: report history after checkpoint 18 package rebuild |

| d58e6f4 | 2026-12-10 | U09 night checkpoint 18: Void Lord (CRYPT-007) via Meshy, standalone night production report, REVIEW package hook |

| cc61a86 | 2026-12-10 | U09 night checkpoint 17: Armory/Weapon Factory (17 props) and Hero Factory (U08 party, 5 heroes) via Meshy, neutral-light QA |

| 028d7d3 | 2026-12-10 | U09 night checkpoint 16: Meshy factory - 13 leaders/Crypt Lords rigged and in Unity, 12 creatures generated |

| f63bb80 | 2026-12-09 | U09: interim report data after checkpoint 15 (costs, history, cumulative) |

| e89d9fe | 2026-12-09 | U09 checkpoint 15: Character Factory V2, new Death Sovereign body (DSN v1) with finger rig, sword test, cape concepts |

| 663b327 | 2026-12-09 | U09 checkpoint 14: Death Sovereign mesh correction, body v4 cleaned, independent cape V4 on Unity Cloth |

| 89e6f79 | 2026-12-09 | U09: handoff after checkpoint 13, Quality Gate builder (Warrior/Mage, in progress) |

| 7bcb92a | 2026-12-09 | U09 checkpoint 13: Animation Factory, Death Sovereign V2 animations, solved sword grip |

| 9fe9c3a | 2026-12-09 | U09 animation audit report data: audit doc, owner decisions, cape A/B media, interim report |

| 5184af7 | 2026-12-09 | U09 checkpoint 12: Death Sovereign cape V3 (A/B), leg block removed, upright avatar in the v3 rig |

| f141b52 | 2026-12-09 | U09 checkpoint 11: animation audit, root cause of the crouched pose, upright avatar for DS |

| 0c3d673 | 2026-12-09 | U09 reporting fix: Mr. Mak integration, one generator, interim REVIEW.zip |

| 41c9eed | 2026-12-09 | U09 checkpoint 10: Death Sovereign seated on the throne, scripted entrance with voice B |

| cdefa3f | 2026-12-09 | U09 checkpoint 9: character regression tests and planted-sword IK fix |

| 8f106b3 | 2026-12-09 | U09 checkpoint 8: dedicated Death Sovereign boss animations |

| 897e7e9 | 2026-12-09 | U09 checkpoint 7: DS cape rework, greatsword v2 and weapon grip IK |

| 4e7335e | 2026-12-09 | U09: interim handoff (sprint in progress) |

| 3fd9bdc | 2026-12-09 | U09 checkpoint 6: Play Mode videos (HumanMale leg verified correct, DS combat reel) |

| 493fd8d | 2026-12-09 | U09 checkpoint 5: Death Sovereign Humanoid rig, armed prefab, animated boss on the throne |

| 2d7e865 | 2026-12-09 | U09 checkpoint 4: atmosphere pass on the four GD scenes, ice-glass fix, same-camera before/after |

| 8ca461a | 2026-12-09 | U09 checkpoint 3: Production Intelligence reporting standard and shared generator |

| b91da2e | 2026-12-09 | U09 checkpoint 2: nine TRELLIS monuments, Throne v2, Gate of Fallen Kings, Bridge of Mourners, Royal Ossuary Rotunda |

| dae784f | 2026-12-09 | U09 checkpoint 1: Necropolis Kit, CC0 stone library, Throne of Eternal Winter first build, isolated monument references |

---

# Global Project Status · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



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

---

# Roadmap & Dependency Map · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



## Zakończone

- S00–S01 Godot (archiwum)

- U00 przejście na Unity

- U01–U03 rasy, atlas postaci, animacje

- U04 krypta modularna

- U05 Dungeon Architect, synergie, legendy

- U06–U07 wizualia, DS, audio

- U08 overhaul grafiki, DS v1, drużyna 5



## W toku

- U09 monumentalny świat GD-ENV-001…004, postacie, standard raportowania



## Najbliższe

- U09: postacie, animacje, głosy, wydajność

- U10: połączony vertical slice lochu



## Długoterminowe

- pełna symulacja MMO

- polityka i kampania

- raidy 40



## Ścieżka krytyczna

- rig DS → boss w Sali Tronowej

- AI walki + symulacja → pętla rozgrywki

- lokacje GD → szablony pomieszczeń → połączony loch



## Równolegle

- monumenty i kit

- głosy

- raportowanie



## Vertical slice

- mały loch

- 5 trwałych bohaterów

- 1 boss

- powtórna wizyta

- 2 wybory łupu

- mierzalna kontrstrategia



## Pełna gra

- frakcje i polityka

- kampania

- trudność HYBRID

- UI produkcyjne

- lokalizacja



## Opcjonalne

- wodospady/klify

- dodatkowe warianty oświetlenia



## Rozszerzenia

- dodatkowe frakcje lordów

- edytor modów



| Zadanie | Wymaga |

|---|---|

| boss DS w Sali Tronowej | rig DS |

| test 40 bohaterów | bohaterowie w scenach U09 |

| połączony loch | szablony pomieszczeń z lokacji GD |



Brak szacunków czasu: tempo zależy od dostępności GPU i decyzji właściciela (ESTIMATE nie podano).

---

# Game Vision Alignment · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



Częściowo zgodny. Sprint buduje monumentalną skalę i tożsamość wizualną nekropolii (filar 3 GDD: czytelna, mroczna fantasy), ale nie posuwa mechaniki odwróconego MMORPG (filary 1–2). Ryzyko: rozrost scen pokazowych przed vertical slice (filar 4).



## Zgodne

- Skala instancji MMORPG (korytarze, areny 35–80 m) zgodna z decyzją U08

- Oryginalne lokacje Crypt Lords, bez assetów Warcraft

- Kamera strategiczna 2.5D: ujęcia strategy z 70/130/200 m

- NavMesh dla raidu przez wszystkie lokacje



## Rozbieżności

- Brak rozgrywki w nowych scenach (bohaterowie nie wchodzą, brak spotkań)

- Lokacje nie są jeszcze typami pomieszczeń Dungeon Architect

- Postacie i animacje nie posunęły się w U09

---

# Art Production Report · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| Kategoria | Etap | Liczba |

|---|---|---|

| CONCEPT | accepted_art | 2 |

| CONCEPT | concept_or_other | 58 |

| CONCEPT | reference | 1 |

| ENVIRONMENT | accepted_art | 4 |

| ENVIRONMENT | imported_unity | 42 |

| ENVIRONMENT | rejected | 2 |

| ENVIRONMENT | used_in_scenes | 27 |

| EQUIPMENT | concept_or_other | 1 |

| EQUIPMENT | rejected | 1 |

| MODULAR_HERO | rejected | 4 |

| MODULAR_HERO | used_in_scenes | 6 |

| OTHER | concept_or_other | 13 |

| OTHER | generated_source | 32 |

| OTHER | imported_unity | 40 |

| OTHER | reference | 1 |

| OTHER | rejected | 1 |

| OTHER | used_in_scenes | 6 |

| UNIQUE_FIXED | imported_unity | 4 |

| UNIQUE_FIXED | rejected | 2 |

| UNIQUE_FIXED | used_in_scenes | 2 |

| VFX | used_in_scenes | 7 |



## Karty assetów

| ID | Kategoria | Etap | Status | Tris | LOD | Kości | Licencja | Uwagi |

|---|---|---|---|---|---|---|---|---|

| test_tile | OTHER | generated_source | tested_in_isolated_godot_scene | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | original procedural project asset | NOT AVAILABLE |

| ART-001-A | CONCEPT | accepted_art | approved_style_reference | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; źródła i warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| ART-001-B | CONCEPT | reference | future_biome_reference | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; źródła i warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| ART-001-C | CONCEPT | accepted_art | approved_style_reference | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; źródła i warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| S01-BOSS | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-CHEST | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-DAIS | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-DUELIST | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-ENTRANCE | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-FLOOR | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-HEALER | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-MAGE | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-PILLAR | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-RANGER | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-STANDARD | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-TANK | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-TORCH | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-TRAP | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01-WALL | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| ART-002 | CONCEPT | concept_or_other | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowe referencje C i A; lokalny FLUX.1 Schnell FP8, docs/SOURCES.md | NOT AVAILABLE |

| S01A-arch | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy eksport z lokalnego Pixal3D, pochodzenie w docs/SOURCES.md | NOT AVAILABLE |

| S01A-boss | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy eksport z lokalnego Pixal3D, pochodzenie w docs/SOURCES.md | NOT AVAILABLE |

| S01A-chest | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy eksport z lokalnego Pixal3D, pochodzenie w docs/SOURCES.md | NOT AVAILABLE |

| S01A-dais | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01A-duelist | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy eksport z lokalnego Pixal3D, pochodzenie w docs/SOURCES.md | NOT AVAILABLE |

| S01A-entrance | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01A-floor | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01A-healer | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy eksport z lokalnego Pixal3D, pochodzenie w docs/SOURCES.md | NOT AVAILABLE |

| S01A-mage | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy eksport z lokalnego Pixal3D, pochodzenie w docs/SOURCES.md | NOT AVAILABLE |

| S01A-pillar | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01A-ranger | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy eksport z lokalnego Pixal3D, pochodzenie w docs/SOURCES.md | NOT AVAILABLE |

| S01A-standard | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01A-tank | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy eksport z lokalnego Pixal3D, pochodzenie w docs/SOURCES.md | NOT AVAILABLE |

| S01A-torch | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01A-trap | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| S01A-wall | OTHER | generated_source | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny model proceduralny projektu | NOT AVAILABLE |

| ART-003 | CONCEPT | concept_or_other | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Grafika projektu z FLUX.1 Schnell, docs/SOURCES.md | NOT AVAILABLE |

| S01A-basalt | OTHER | concept_or_other | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Grafika projektu z FLUX.1 Schnell, docs/SOURCES.md | NOT AVAILABLE |

| S01A-slate | OTHER | concept_or_other | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Grafika projektu z FLUX.1 Schnell, docs/SOURCES.md | NOT AVAILABLE |

| ART-004-ROOM-A | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-OBJECTS-A | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-CHARACTERS-A | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-ARMOR-A | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-WEAPONS-A | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-ROOM-B | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-OBJECTS-B | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-CHARACTERS-B | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-ARMOR-B | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-WEAPONS-B | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-ROOM-C | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-OBJECTS-C | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-CHARACTERS-C | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-ARMOR-C | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-WEAPONS-C | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-RACES | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-004-PROGRESSION | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowa kompozycja 2D, lokalny FLUX.1 Schnell i skład planszy. Pochodzenie w docs/SOURCES.md. | NOT AVAILABLE |

| ART-005-ORC | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy koncept 2D. Pochodzenie opisuje docs/SOURCES.md. | NOT AVAILABLE |

| ART-005-UNDEAD | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy koncept 2D. Pochodzenie opisuje docs/SOURCES.md. | NOT AVAILABLE |

| ART-005-WARRIOR | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy koncept 2D. Pochodzenie opisuje docs/SOURCES.md. | NOT AVAILABLE |

| ART-005-BOSS | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy koncept 2D. Pochodzenie opisuje docs/SOURCES.md. | NOT AVAILABLE |

| ART-005-GEAR | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy koncept 2D. Pochodzenie opisuje docs/SOURCES.md. | NOT AVAILABLE |

| ART-005-DUNGEON | CONCEPT | concept_or_other | owner_review_pending | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Projektowy koncept 2D. Pochodzenie opisuje docs/SOURCES.md. | NOT AVAILABLE |

| U01-RACE-HUMAN | OTHER | used_in_scenes | base_body_staged_in_unity | 30000 | 1 | 0 | Model wygenerowany lokalnie (Pixal3D/TRELLIS.2 workflow ComfyUI) z referencji AI właściciela; warunki wag modeli w docs/SOURCES.md; prawa publicznej dystrybucji referencji do potwierdzenia. | NOT AVAILABLE |

| U01-RACE-ORC | OTHER | used_in_scenes | base_body_staged_in_unity | 30000 | 1 | 0 | Model wygenerowany lokalnie (Pixal3D/TRELLIS.2 workflow ComfyUI) z referencji AI właściciela; warunki wag modeli w docs/SOURCES.md; prawa publicznej dystrybucji referencji do potwierdzenia. | NOT AVAILABLE |

| U01-RACE-UNDEAD | OTHER | used_in_scenes | base_body_staged_in_unity | 29998 | 1 | 0 | Model wygenerowany lokalnie (Pixal3D/TRELLIS.2 workflow ComfyUI) z referencji AI właściciela; warunki wag modeli w docs/SOURCES.md; prawa publicznej dystrybucji referencji do potwierdzenia. | NOT AVAILABLE |

| U01-RACE-WEREWOLF | OTHER | used_in_scenes | base_body_staged_in_unity | 29998 | 1 | 0 | Model wygenerowany lokalnie (Pixal3D/TRELLIS.2 workflow ComfyUI) z referencji AI właściciela; warunki wag modeli w docs/SOURCES.md; prawa publicznej dystrybucji referencji do potwierdzenia. | NOT AVAILABLE |

| U01-WB-1 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-WB-2 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-DA-1 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-DA-2 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-DA-3 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-DI-1 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-DI-2 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-DI-3 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-L1 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-L2 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-M1 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-M3 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-H1 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-H2 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-H3 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-W1 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-W2 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-W3 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-WB-3 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-WM-0 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-L3 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-M2 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-P1 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-P2 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-P3 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-P4 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-WD-0 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U01-EQ-P0 | CONCEPT | concept_or_other | concept_proposal | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Koncepcja własnego projektu, lokalny FLUX.1 Schnell FP8; warunki komponentów w docs/SOURCES.md. | NOT AVAILABLE |

| U02-BODY-ORCMALE | MODULAR_HERO | rejected | rejected_quality_u02_recovery | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Model wygenerowany lokalnie (Pixal3D, ComfyUI) z pochodnej prywatnej referencji właściciela; obróbka Blender 5.3; 0 zł; warunki wag modeli jak w U01. | Odrzucone w U02-RECOVERY (remesh+QuadriFlow, prostowanie ramion, re-bake). Zachowane jako materiał roboczy; nie używać jako bazy (D-013). |

| U02-BODY-ORCFEMALE | MODULAR_HERO | rejected | rejected_quality_u02_recovery | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Model wygenerowany lokalnie (Pixal3D, ComfyUI) z pochodnej prywatnej referencji właściciela; obróbka Blender 5.3; 0 zł; warunki wag modeli jak w U01. | Odrzucone w U02-RECOVERY (remesh+QuadriFlow, prostowanie ramion, re-bake). Zachowane jako materiał roboczy; nie używać jako bazy (D-013). |

| U02-BODY-TROLL | MODULAR_HERO | rejected | rejected_quality_u02_recovery | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Model wygenerowany lokalnie (Pixal3D, ComfyUI) z pochodnej prywatnej referencji właściciela; obróbka Blender 5.3; 0 zł; warunki wag modeli jak w U01. | Odrzucone w U02-RECOVERY (remesh+QuadriFlow, prostowanie ramion, re-bake). Zachowane jako materiał roboczy; nie używać jako bazy (D-013). |

| U02-BODY-HIGHELF | MODULAR_HERO | rejected | rejected_quality_u02_recovery | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Model wygenerowany lokalnie (Pixal3D, ComfyUI) z pochodnej prywatnej referencji właściciela; obróbka Blender 5.3; 0 zł; warunki wag modeli jak w U01. | Odrzucone w U02-RECOVERY (remesh+QuadriFlow, prostowanie ramion, re-bake). Zachowane jako materiał roboczy; nie używać jako bazy (D-013). |

| U02-PARTS-ORC | OTHER | rejected | rejected_quality_u02_recovery | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Proceduralne, wygenerowane skryptem projektu; 0 zł. | Do ponownego dopasowania po nowej bazie (GATE 5). |

| U02-ITEMS-ORC | EQUIPMENT | rejected | rejected_quality_u02_recovery | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; warunki wag modeli jak w U01. | EQ-H2-CHEST-T1, EQ-H2-CHEST, EQ-H2-HELM, EQ-H2-SHOULDER, EQ-W1-AXE (take 2), EQ-W1-SHIELD. Do ponownego dopasowania (GATE 5). |

| U03-BASE-ORCMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Ork · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig REVISE. |

| U03-BASE-ORCFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Ork · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen REVISE, wygląd REVISE, rig REVISE. |

| U03-BASE-TROLLMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Troll · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref REVISE, gen REVISE, wygląd REVISE, rig REVISE. |

| U03-BASE-TROLLFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Troll · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref REVISE, gen REVISE, wygląd REVISE, rig REVISE. |

| U03-BASE-DWARFMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Krasnolud · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig PASS. |

| U03-BASE-DWARFFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Krasnolud · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen REVISE, wygląd REVISE, rig PASS. |

| U03-BASE-HIGHELFMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Wysoki elf · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd REVISE, rig PASS. |

| U03-BASE-HIGHELFFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Wysoki elf · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen REVISE, wygląd REVISE, rig PASS. |

| U03-BASE-DARKELFMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Mroczny elf · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig PASS. |

| U03-BASE-DARKELFFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Mroczny elf · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd REVISE, rig PASS. |

| U03-BASE-UNDEADMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Nieumarły · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig PASS. |

| U03-BASE-UNDEADFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Nieumarły · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref REVISE, gen REVISE, wygląd REVISE, rig PASS. |

| U03-BASE-WEREWOLFMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Wilkołak · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref REVISE, gen PASS, wygląd REVISE, rig REVISE. |

| U03-BASE-HUMANMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Człowiek · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig PASS. |

| U03-BASE-HUMANFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Człowiek · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig PASS. |

| U03-BASE-GOBLINMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Goblin · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig REVISE. |

| U03-BASE-GOBLINFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Goblin · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig PASS. |

| U03-BASE-GNOMEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Gnom · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig PASS. |

| U03-BASE-GNOMEFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Gnom · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd REVISE, rig PASS. |

| U03-BASE-OGREMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Ogr · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd PASS, rig PASS. |

| U03-BASE-MINOTAURMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Minotaur · mężczyzna; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref PASS, gen PASS, wygląd REVISE, rig PASS. |

| U03-BASE-MINOTAURFEMALE | OTHER | imported_unity | review_u03 | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (FLUX.1 Schnell FP8, Pixal3D); 0 zł; referencje źródłowe prywatne (paczka właściciela/GD, poza Git); warunki wag modeli jak w U01. | Neutralna baza Minotaur · kobieta; siatka, UV i tekstury generatora bez zmian, rig keep, 7 klipów, 6 tonów (maska), 5 proceduralnych blend shapes twarzy. Status wykonawcy: ref REVISE, gen PASS, wygląd REVISE, rig PASS. |

| U03F-BASE-TROLLMALE | OTHER | imported_unity | review_u03f | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (plansze właściciela, poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Troll · mężczyzna, wersja F2R2; siatka, UV i tekstury generatora bez remeshu, rig keep 22 kości, 7 klipów, 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-TROLLFEMALE | OTHER | imported_unity | review_u03f | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (plansze właściciela, poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Troll · kobieta, wersja F2R2; siatka, UV i tekstury generatora bez remeshu, rig keep 22 kości, 7 klipów, 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-MINOTAURMALE | OTHER | imported_unity | review_u03f | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (plansze właściciela, poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Tauren (minotaur) · mężczyzna, wersja F2R2; siatka, UV i tekstury generatora bez remeshu, rig keep 22 kości, 7 klipów, 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-MINOTAURFEMALE | OTHER | imported_unity | review_u03f | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (plansze właściciela, poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Tauren (minotaur) · kobieta, wersja F2R3; siatka, UV i tekstury generatora bez remeshu, rig keep 22 kości, 7 klipów, 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-WEREWOLFMALE | OTHER | imported_unity | review_u03f | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (plansze właściciela, poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Wilkołak · mężczyzna (dowód metody), wersja E_proj; siatka, UV i tekstury generatora bez remeshu, rig keep 22 kości, 7 klipów, 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-OGREMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Ogr · mężczyzna, F2 (nowa baza P0); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-OGREFEMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Ogr · kobieta, F2 (nowa baza P0 (wcześniej BLOCKED_REFERENCE)); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-HUMANMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Człowiek · mężczyzna, F2 (odświeżenie F2 na tej samej referencji U03); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-HUMANFEMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Człowiek · kobieta, F2 (odświeżenie F2 na tej samej referencji U03); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-ORCFEMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Ork · kobieta, F2 (odświeżenie F2 na tej samej referencji U03); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-UNDEADMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Nieumarły · mężczyzna, F2 (odświeżenie F2 na tej samej referencji U03); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-UNDEADFEMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Nieumarły · kobieta, F2 (odświeżenie F2 na tej samej referencji U03); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-DWARFFEMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Krasnolud · kobieta, F2 (odświeżenie F2 na tej samej referencji U03); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-GNOMEMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Gnom · mężczyzna, F2 (odświeżenie F2 na tej samej referencji U03); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-BASE-GNOMEFEMALE | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Neutralna baza Gnom · kobieta, F2 (odświeżenie F2 na tej samej referencji U03); rig keep 22 kości, 7 klipów (TECHNICAL PLACEHOLDER), 6 tonów, 5 wariantów twarzy. approved=false: czeka na akceptację modelu (ART-004). |

| U03F-MOD-TAILBULLFOLK | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Pixal3D, Blender); 0 zł; referencje źródłowe prywatne (poza Git); oryginalna interpretacja inspirowana gatunkiem, bez assetów, symboli i ekwipunku Blizzard. | Test modułu ogona: przenikanie przez ciało ≤ 2,7 % wierzchołków (Run). W Unity sprężyna TailSway. approved=false. |

| U03F-MOD-TROLLHAIR | OTHER | imported_unity | review_u03_atlas | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane proceduralnie w Blenderze; 0 zł. | Test potoku modułów włosów i zarostu (0 % przenikania), nie finalna fryzura. approved=false. |

| U03F-ANIM-ORCMALE-TEST | OTHER | imported_unity | technical_placeholder | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender); 0 zł; bez bibliotek animacji i usług zewnętrznych. | Test metody animacji (Idle, Walk, Run, Attack1H, Attack2H, CastOffense, CastHeal, Hit, Death). TECHNICAL PLACEHOLDER, nie PRODUCTION READY. approved=false. |

| U04-CRYPT-ALTAR | ENVIRONMENT | used_in_scenes | working | 99988 | 1 | 0 | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria prop, obrys [1, 1], 3698 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-ARCH | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria arch, obrys [2, 0], 4016 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-BANNER | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria wallprop, obrys [0, 0], 4478 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-BARREL | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria prop, obrys [0, 0], 1984 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-BRAZIER | ENVIRONMENT | used_in_scenes | working | 59960 | 1 | 0 | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria prop, obrys [0, 0], 2730 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-CHEST | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria prop, obrys [0, 0], 5446 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-COLUMN | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria column, obrys [1, 1], 1074 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-CORNER | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria corner, obrys [0, 0], 1840 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-CRYSTAL | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria prop, obrys [0, 0], 277 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-DAIS | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria dais, obrys [4, 4], 15574 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-DOOR | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria door, obrys [2, 0], 6388 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-FLOOR_A | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria floor, obrys [1, 1], 1176 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-FLOOR_B | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria floor, obrys [1, 1], 1494 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-FLOOR_C | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria floor, obrys [1, 1], 1822 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-FLOOR_GRATE | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria floor, obrys [1, 1], 2922 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-FLOOR_RAISED | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria floor, obrys [1, 1], 4204 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-GATE | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria gate, obrys [2, 0], 1876 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-PASSAGE | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria passage, obrys [2, 0], 6636 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-PILASTER | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria pilaster, obrys [0, 0], 1732 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-PLAQUE | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria wallprop, obrys [0, 0], 1238 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-PORTAL | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria portal, obrys [3, 0], 16548 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-RUBBLE | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria prop, obrys [1, 1], 1794 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-SARCOPHAGUS | ENVIRONMENT | used_in_scenes | working | 119986 | 1 | 0 | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria prop, obrys [1, 1], 2698 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-STAIRS | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria stairs, obrys [2, 2], 4748 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-TORCH | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria wallprop, obrys [0, 0], 772 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-TRAP_RUNE | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria trap, obrys [1, 1], 1286 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-TRAP_SPIKE | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria trap, obrys [1, 1], 1836 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-WALL_A | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria wall, obrys [1, 0], 2706 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-WALL_B | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria wall, obrys [1, 0], 2814 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-WALL_NICHE | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria wall, obrys [1, 0], 8370 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-WALL_RUIN | ENVIRONMENT | imported_unity | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie (Blender + FLUX Schnell lokalnie); 0 zł; bez assetów stron trzecich. | Biom krypty U04 (DI-2). Kategoria wall, obrys [1, 0], 3668 tri. Robocze, approved=false: czeka na bramki ART-004 (koncepcja i model). |

| U04-CRYPT-REFS | OTHER | concept_or_other | concept | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie; 0 zł; inspiracja stylem, bez cudzych assetów, nazw i emblematów. | 37 plików: 13 ARC, 13 PRP (w tym PRP-PLAQUE dorobiona po przeglądzie), 5 MAT + 3 powtórki, 3 SCN. Odrzucone: MAT-STONE (sygnatura), MAT-METAL (kamień), MAT-CLOTH (artefakty). Koncepty robocze do wyboru właściciela. |

| U04-CRYPT-DETAIL | OTHER | concept_or_other | working | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Pochodne lokalnych referencji FLUX; 0 zł. | Detal malarski wypiekany w BaseColor i Normal modułów krypty. |

| U05-VFX-FIRE | VFX | used_in_scenes | working | 0 | 0 | 0 | Własne, proceduralne; 0 zł. | Efekt: ogień. ART REVIEW REQUIRED. |

| U05-VFX-SMOKE | VFX | used_in_scenes | working | 0 | 0 | 0 | Własne, proceduralne; 0 zł. | Efekt: dym. ART REVIEW REQUIRED. |

| U05-VFX-DUST | VFX | used_in_scenes | working | 0 | 0 | 0 | Własne, proceduralne; 0 zł. | Efekt: kurz. ART REVIEW REQUIRED. |

| U05-VFX-MIST | VFX | used_in_scenes | working | 0 | 0 | 0 | Własne, proceduralne; 0 zł. | Efekt: mgła. ART REVIEW REQUIRED. |

| U05-VFX-SPARKS | VFX | used_in_scenes | working | 0 | 0 | 0 | Własne, proceduralne; 0 zł. | Efekt: iskry. ART REVIEW REQUIRED. |

| U05-VFX-RUNES | VFX | used_in_scenes | working | 0 | 0 | 0 | Własne, proceduralne; 0 zł. | Efekt: runy. ART REVIEW REQUIRED. |

| U05-VFX-NECROMANCY | VFX | used_in_scenes | working | 0 | 0 | 0 | Własne, proceduralne; 0 zł. | Efekt: nekromancja. ART REVIEW REQUIRED. |

| U05-CONCEPTS | CONCEPT | concept_or_other | concept | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Lokalne generacje FLUX.1 schnell (Apache 2.0); 0 zł. | 36 z 49 plansz, ART REVIEW REQUIRED. |

| U06-DS-CONCEPTS | CONCEPT | concept_or_other | concept | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Lokalne generacje FLUX.1 schnell (Apache 2.0); 0 zł. | Death Sovereign: runda 1 + MIX (REVISE właściciela), runda 2 A/B/C. ART REVIEW REQUIRED, ryzyko IP do oceny. |

| U06-ENV-CONCEPTS | CONCEPT | concept_or_other | concept | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Lokalne generacje FLUX.1 schnell (Apache 2.0); 0 zł. | 5 tematów × 3. ART REVIEW REQUIRED. |

| U06-DLG-DS-ORTHAN | OTHER | concept_or_other | text | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Własny, oryginalny tekst projektu. | 22 kwestie EN/PL, 6 kategorii. |

| U06-VO-DS-ORTHAN | OTHER | concept_or_other | prototype | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Qwen3-TTS: Apache 2.0 (karty modeli Base i VoiceDesign w lokalnej instalacji); Chatterbox: MIT (kod i wagi), znak wodny Perth. 0 zł. | Głos syntetyczny zaprojektowany od zera (bez klonowania realnej osoby). Odsłuch NOT RUN. |

| U07-DS3-REF | CONCEPT | concept_or_other | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie, 0 PLN. Warunki wag FLUX.1 Schnell (Apache-2.0). | Referencja produkcyjna U07A; widoki txt2img niespójne z MASTER (hełm). Aureola tylko jako VFX. |

| U07-THRONE-KIT | ENVIRONMENT | imported_unity | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie, 0 PLN. | Sala tronowa (U07D) i moduły bramy, mostu, sanktuarium (U07E). Koncepcje ENV-THRONE_s1, ENV-GATE_s1, ENV-BRIDGE_s1_C, ENV-BELL_s1 (U06). |

| U07-SCENE-THRONE | OTHER | concept_or_other | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie, 0 PLN. | NavMesh, BossArena 3 fazy; drużyna U03/U03F tylko dla skali. |

| U07-SCENE-DOMAIN | OTHER | concept_or_other | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie, 0 PLN. | Brama, most, sanktuarium Popielnego Dzwonu, krypta królewska. |

| U07-ARMS-KIT | EQUIPMENT | concept_or_other | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie, 0 PLN. | Broń, tarcze, hełmy, naramienniki dla 9 zestawów; sockety AttachmentSockets. Pancerze skinned: PLANNED. |

| U07-VOICE-DS-ABC | OTHER | concept_or_other | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Wygenerowane lokalnie, 0 PLN. Qwen3-TTS Apache-2.0, Chatterbox MIT. | Profil: art/source/voice/DS_voice_profiles_u07.json. Rekomendacja pomiarowa B; odsłuch NOT RUN. |

| U07-DIALOGUE-DS-V2 | OTHER | concept_or_other | draft | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny tekst projektu. | Bez nazw i cytatów z cudzego IP. |

| U07-OST-SUNO | OTHER | concept_or_other | rights_unverified | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | RIGHTS UNVERIFIED: nie publikować do potwierdzenia warunków subskrypcji. | Music Director gotowy; pliki tylko lokalnie. |

| U08-DS-V0 | UNIQUE_FIXED | used_in_scenes | art_review_required | 201522 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | UNIQUE_FIXED; miecz zlany z ciałem (wersja referencyjna). |

| U08-DS-V1 | OTHER | used_in_scenes | art_review_required | 179916 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Wersje bez broni i z bronią; rig i animacje BLOCKED. |

| U08-DS-SWORD | OTHER | used_in_scenes | art_review_required | 59992 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Osobny asset broni (UNIQUE_FIXED). |

| U08-ENV-KINGSTATUE | ENVIRONMENT | used_in_scenes | art_review_required | 159944 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Posąg monumentalny U08G. |

| U08-ENV-NECROTHRONE | ENVIRONMENT | used_in_scenes | art_review_required | 159968 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | 9 m z podestem; kryształ bez emisji (do dodania). |

| U08-ENV-GOTHICGATE | ENVIRONMENT | used_in_scenes | art_review_required | 249978 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Fasada 25 x 18 m; otwór zamknięty kratą: przejście dla nawigacji w U08K. |

| U08-ENV-ORNATEPILLAR | ENVIRONMENT | used_in_scenes | art_review_required | 89973 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Filar przyścienny 7,4 x 18 m. |

| U08-HERO-TANK | MODULAR_HERO | used_in_scenes | art_review_required | 159990 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Kompletna ubrana postać (krok 1 Armor Factory), bez rigu; 1,9 m; krępe proporcje (krótkie nogi); tarcza jako osobny asset: do zrobienia |

| U08-HERO-HEALER | MODULAR_HERO | used_in_scenes | art_review_required | 159980 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Kompletna ubrana postać (krok 1 Armor Factory), bez rigu; 1,4 m |

| U08-HERO-ROGUE | MODULAR_HERO | used_in_scenes | art_review_required | 159990 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Kompletna ubrana postać (krok 1 Armor Factory), bez rigu; 1,75 m |

| U08-HERO-MAGE | MODULAR_HERO | used_in_scenes | art_review_required | 159988 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Kompletna ubrana postać (krok 1 Armor Factory), bez rigu; 1,85 m |

| U08-HERO-HUNTER | MODULAR_HERO | used_in_scenes | art_review_required | 159984 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Kompletna ubrana postać (krok 1 Armor Factory), bez rigu; 2,0 m |

| U08-HERO-GUARD | MODULAR_HERO | used_in_scenes | art_review_required | 159964 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | Kompletna ubrana postać (krok 1 Armor Factory), bez rigu; 2,2 m; elitarna gwardia Death Sovereigna |

| U08-ENV-WALLBAY | ENVIRONMENT | used_in_scenes | art_review_required | 119945 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | przęsło ściany 12 m (7,3 m szer.), kafelkowane w rotundzie i krypcie |

| U08-ENV-NAVECOLUMN | ENVIRONMENT | used_in_scenes | art_review_required | 89992 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | kolumna nawy 18 m (w krypcie skala 0,67) |

| U08-ENV-BRAZIER | ENVIRONMENT | used_in_scenes | art_review_required | 59960 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | kosz 1,9 m; ogień i iskry z VFX U05 |

| U08-ENV-SARCOPHAGUS | ENVIRONMENT | used_in_scenes | art_review_required | 119986 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | sarkofag z efigią 1,6 m |

| U08-ENV-ALTAR | ENVIRONMENT | used_in_scenes | art_review_required | 99988 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | ołtarz / relikwiarz 2,0 m, emisja kryształu z maski albedo |

| U08-ENV-SOULCRYSTAL | ENVIRONMENT | used_in_scenes | art_review_required | 79994 | 1 | 0 | Wygenerowane lokalnie: FLUX.1 Schnell (Apache-2.0) + TRELLIS.2 (MIT) w ComfyUI, obróbka Blender/Python; koszt 0 PLN | kryształ dusz 3,6 m, emisja z maski albedo |

| GD-ENV-001 | ENVIRONMENT | accepted_art | reference_authority | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Materiał projektowy właściciela i GD do użytku wewnętrznego produkcji; nie jest assetem gry. Elementy wycięte z planszy służą wyłącznie jako referencje do modeli 3D i tekstur. | Nadrzędna referencja artystyczna nekropolii (decyzja U09). Wymiary na planszy koncepcyjne. |

| GD-ENV-002 | ENVIRONMENT | accepted_art | reference_authority | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Materiał projektowy właściciela i GD do użytku wewnętrznego produkcji; nie jest assetem gry. Elementy wycięte z planszy służą wyłącznie jako referencje do modeli 3D i tekstur. | Nadrzędna referencja artystyczna nekropolii (decyzja U09). Wymiary na planszy koncepcyjne. |

| GD-ENV-003 | ENVIRONMENT | accepted_art | reference_authority | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Materiał projektowy właściciela i GD do użytku wewnętrznego produkcji; nie jest assetem gry. Elementy wycięte z planszy służą wyłącznie jako referencje do modeli 3D i tekstur. | Nadrzędna referencja artystyczna nekropolii (decyzja U09). Wymiary na planszy koncepcyjne. |

| GD-ENV-004 | ENVIRONMENT | accepted_art | reference_authority | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Materiał projektowy właściciela i GD do użytku wewnętrznego produkcji; nie jest assetem gry. Elementy wycięte z planszy służą wyłącznie jako referencje do modeli 3D i tekstur. | Nadrzędna referencja artystyczna nekropolii (decyzja U09). Wymiary na planszy koncepcyjne. |

| ENV-NECROKIT | ENVIRONMENT | imported_unity | ART REVIEW REQUIRED | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny projekt studia (geometria generowana kodem projektu) | 30 modułów: NK_Pier12 1248 tris, NK_Pier24 1248 tris, NK_WallSolid 1388 tris, NK_WallNiche 1156 tris, NK_WallWindow 3113 tris, NK_WallArcade 1856 tris, NK_WallPortal 1856 tris, NK_WallSolidTall 1388 tris, NK_Vault8 7128 tris, NK_Vault16 7128 tris, NK_Balustrade4 1304 tris, NK_Stairs8 1272 tris, NK_Stairs16 1272 tris, NK_Floor8 12 tris, NK_Gallery8 3064 tris, NK_Buttress24 248 tris, NK_Tower 4076 tris, NK_BridgeDeck8 316 tris, NK_BridgeArch16 1720 tris, NK_BridgePier 292 tris, NK_Banner 348 tris, NK_Chain20 3888 tris, NK_Candles 684 tris, NK_Vault24x8 7152 tris, NK_Vault8x8R 7152 tris, NK_RibDome44 11914 tris, NK_RibDome44Oculus 11936 tris, NK_FloorEmblem 4440 tris, NK_IceCluster 352 tris, NK_IceClusterL 448 tris |

| TEX-NK-STONE | ENVIRONMENT | imported_unity | ACCEPT_TECH | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | CC0 1.0 (Poly Haven) | Rozmiar rzeczywisty 3.0 m, tiling 1.3333 na UV kitu (4 m). Oryginały 2K lokalnie .local/u09/cc0/large_grey_tiles/ (sha256 w info.json). |

| TEX-NK-STONEOLD | ENVIRONMENT | imported_unity | ACCEPT_TECH | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | CC0 1.0 (Poly Haven) | Rozmiar rzeczywisty 2.5 m, tiling 1.6 na UV kitu (4 m). Oryginały 2K lokalnie .local/u09/cc0/castle_wall_slates/ (sha256 w info.json). |

| TEX-NK-FLOOR | ENVIRONMENT | imported_unity | ACCEPT_TECH | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | CC0 1.0 (Poly Haven) | Rozmiar rzeczywisty 2.0 m, tiling 2.0 na UV kitu (4 m). Oryginały 2K lokalnie .local/u09/cc0/granite_tile_04/ (sha256 w info.json). |

| TEX-NK-FLOORDARK | ENVIRONMENT | imported_unity | ACCEPT_TECH | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | CC0 1.0 (Poly Haven) | Rozmiar rzeczywisty 2.200000047683716 m, tiling 1.8182 na UV kitu (4 m). Oryginały 2K lokalnie .local/u09/cc0/patterned_slate_tiles/ (sha256 w info.json). |

| TEX-NK-TRIM | ENVIRONMENT | imported_unity | ACCEPT_TECH | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | CC0 1.0 (Poly Haven) | Rozmiar rzeczywisty 2.5 m, tiling 1.6 na UV kitu (4 m). Oryginały 2K lokalnie .local/u09/cc0/plastered_stone_wall/ (sha256 w info.json). |

| TEX-NK-MARBLE | ENVIRONMENT | imported_unity | ACCEPT_TECH | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | CC0 1.0 (Poly Haven) | Rozmiar rzeczywisty 1.5 m, tiling 2.6667 na UV kitu (4 m). Oryginały 2K lokalnie .local/u09/cc0/marble_01/ (sha256 w info.json). |

| TEX-NK-METAL | ENVIRONMENT | imported_unity | ACCEPT_TECH | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | CC0 1.0 (Poly Haven) | Rozmiar rzeczywisty 2.0 m, tiling 2.0 na UV kitu (4 m). Oryginały 2K lokalnie .local/u09/cc0/metal_plate_02/ (sha256 w info.json). |

| TEX-NK-GOLD | ENVIRONMENT | imported_unity | ACCEPT_TECH | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | CC0 1.0 (Poly Haven) | Rozmiar rzeczywisty 2.0 m, tiling 2.0 na UV kitu (4 m). Oryginały 2K lokalnie .local/u09/cc0/metal_plate_02/ (sha256 w info.json). |

| ENV-GD4-SARCOPHAGUS | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 119984 | 13 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 1,9 m, 119 984 tris, 4K tekstury URP |

| ENV-GD2-GUARDIAN | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 149986 | 13 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 12 m, 149 986 tris; strażnik tronu GD2 (czaszka w koronie, futro, miecz); Unity Mesh LOD 13-14 poziomów |

| ENV-GD4-SOULCRYSTAL | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 99994 | 13 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 10 m, 99 994 tris; zawieszony kryształ dusz w koronie; Unity Mesh LOD 13-14 poziomów |

| ENV-GD1-KINGSTATUE | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 149982 | 14 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 24 m, 149 982 tris; posąg upadłego króla z płytą niszy z tyłu (do ustawienia przy ścianie); Unity Mesh LOD 13-14 poziomów |

| ENV-GD2-COLUMN | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 119994 | 14 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 16 m, 119 994 tris; bęben kolumny z rzeźbionymi postaciami; Unity Mesh LOD 13-14 poziomów |

| ENV-GD4-ALTAR | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 119978 | 13 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 3,2 m, 119 978 tris; tył zgadywany przez generator (ustawiany przy ścianie); Unity Mesh LOD 13-14 poziomów |

| ENV-GD3-SOULBRAZIER | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 79933 | 14 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 2,4 m, 79 933 tris; płomień z referencji wypalony w misie jako ciemne odłamki (zakryty VFX); Unity Mesh LOD 13-14 poziomów |

| ENV-GD4-GUARDIAN | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 149970 | 13 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 6 m, 149 970 tris; strażnik z aureolą; Unity Mesh LOD 13-14 poziomów |

| ENV-GD3-MOURNER | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 139987 | 14 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 5 m, 139 987 tris po wycięciu turkusowej bryły ducha (u09_color_cut.py, -9 987 ścian); tekstura odbarwiona do kamienia; Unity Mesh LOD 13-14 poziomów |

| ENV-GD3-COLOSSUS | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 149990 | 14 | 0 | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | 18 m, 149 990 tris; popiersie skutego kolosa; Unity Mesh LOD 13-14 poziomów |

| ENV-NK-ICE-V2 | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 1294 | 1 | 0 | Oryginalny asset projektu (kod proceduralny), materiały CC0 Poly Haven | v2: nieregularne kryształy z kamiennego korzenia, półprzezroczysty materiał (v1 heksagonalne pręty odrzucone jako sztuczne) |

| ENV-NK-ICICLES | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 1716 | 1 | 0 | Oryginalny asset projektu (kod proceduralny), materiały CC0 Poly Haven | sople pod krawędziami galerii |

| ENV-NK-CROWNBRAZIER | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 2028 | 1 | 0 | Oryginalny asset projektu (kod proceduralny), materiały CC0 Poly Haven | kosz z koroną GD1, proceduralny zamiennik nieudanej generacji TRELLIS |

| ENV-NK-THRONESCREEN | ENVIRONMENT | used_in_scenes | ART REVIEW REQUIRED | 3810 | 1 | 0 | Oryginalny asset projektu (kod proceduralny), materiały CC0 Poly Haven | ekran iglic, lancety z lodowego szkła i kolczasta aureola za tronem GD2 |

| ENV-GD2-THRONE-TRELLIS | ENVIRONMENT | rejected | FAILED | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | FAILED: płaska karta (stosunek głębokości 0,001) mimo izolowanej referencji; tron = U08 NecroThrone + proceduralny ekran NK_ThroneScreen |

| ENV-GD1-CROWNBRAZIER-TRELLIS | ENVIRONMENT | rejected | FAILED | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalny asset projektu (generacja lokalna z planszy właściciela/GD, koszt API 0) | FAILED: płyta tła referencji wtopiona w siatkę; zastąpione NK_CrownBrazier |

| SCN-U09-GATE | ENVIRONMENT | imported_unity | ART REVIEW REQUIRED | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalna scena projektu | GD-ENV-001 · most dojazdowy, plac, schody królewskie, brama 35x36 m, posągi 37 m, NavMesh most->brama 133 m PathComplete |

| SCN-U09-THRONE | ENVIRONMENT | imported_unity | ART REVIEW REQUIRED | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalna scena projektu | GD-ENV-002 v2 · gwardianie GD2, ekran iglic, kolumny GD2, lód v2, sople, warianty A/B/C, NavMesh 113,9 m |

| SCN-U09-BRIDGE | ENVIRONMENT | imported_unity | ART REVIEW REQUIRED | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalna scena projektu | GD-ENV-003 · 2 przęsła + arena-bastion, żałobnicy 20 m, kolos, morze mgły, brama miasta, NavMesh 174 m |

| SCN-U09-ROTUNDA | ENVIRONMENT | imported_unity | ART REVIEW REQUIRED | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Oryginalna scena projektu | GD-ENV-004 · rotunda z kopułą z okulusem, kryształ na łańcuchach, 8 sarkofagów, ołtarz, NavMesh pełny |

| U09-DS-RIG | UNIQUE_FIXED | imported_unity | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Pochodna U08-DS-V1 (FLUX.1 Schnell Apache-2.0 + TRELLIS.2 MIT, lokalnie); szkielet i klipy z U03F UndeadMale (własne); koszt 0 PLN | UNIQUE_FIXED; kontroler AC_U03F_UndeadMale (Idle/Walk/Run/Attack/Cast/Hit/Death). Peleryna zlana z siatką TRELLIS — fałduje przy uniesieniu ramion; pełna jakość wymaga osobnej siatki peleryny. Nieudana próba: failed_side_cape_rule.png. |

| U09-DS-GREATSWORD-V2 | UNIQUE_FIXED | imported_unity | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Własne (generator Blender Python, 0 PLN); runy abstrakcyjne, bez liter i cudzych znaków | Sztywna, niezależna geometria; WeaponGrip.cs: gniazdo w LeftHand, drugi punkt chwytu, IK dwóch rąk, tryby OneHand/TwoHand/Planted/Free per stan Animatora, ochrona przed wejściem w podłogę. |

| U09-DS-RIG-V2 | UNIQUE_FIXED | used_in_scenes | art_review_required | 201522 | 1 | 0 | Pochodna U08-DS-V1 (FLUX.1 Schnell Apache-2.0 + TRELLIS.2 MIT, lokalnie); kod własny; koszt 0 PLN | Model źródłowy nienaruszony. CapeSpring.cs: Verlet + kapsuły ciała + podłoga, sztywność malejąca ku dołowi. Znane: krawędź boczna przy barku lekko unosi się z ramieniem w Cast (oryginalna geometria powyżej dłoni, celowo nieruszana). |

| U09-DS-BOSS-ANIM | OTHER | concept_or_other | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Własne (0 PLN); nie są przyspieszonymi animacjami wojownika | Pierwsze przejście ruchu (keyposes, ClampedAuto). Wymaga odbioru artystycznego; do kinematyk zalecany mocap/ręczny polish. |

| U09-DS-RIG-V3 | UNIQUE_FIXED | rejected | rejected_art | 201522 | 1 | 0 | Pochodna U08-DS-V1 (FLUX.1 Schnell Apache-2.0 + TRELLIS.2 MIT, lokalnie); kod własny; Unity Cloth = moduł wbudowany; koszt 0 PLN | Model źródłowy nienaruszony. Porównanie A/B: reports/U09/data/cape_v3_ab.json, filmy reports/U09/unity/cape_v3/. Rekomendacja techniczna: B. Wymaga decyzji właściciela (ACCEPT_ART tylko właściciel). 09.12.2026: DS-CAPE-V3-B REJECT_ART (właściciel/GD), zastąpione przez U09-DS-RIG-V4. |

| U09-ANIM-LIBRARY | OTHER | concept_or_other | technical | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Quaternius UAL1/UAL2, KayKit, KinemIQ: CC0. Mixamo (Adobe): użycie w grze dozwolone, bez redystrybucji surowych plików, więc surowe i pochodne klipy Mixamo tylko lokalnie (nie w publicznym repozytorium). Koszt 0 PLN. | Brakujące kategorie: kusza, kostur (staff). Katalog zawiera wyłącznie metadane. |

| U09-DS-ANIM-V2 | UNIQUE_FIXED | imported_unity | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | Kod własny; klipy jak U09-ANIM-LIBRARY (Mixamo: lokalnie, bez redystrybucji); koszt 0 PLN | Kontroler wymaga lokalnie zainstalowanej biblioteki (install_library.py). ACCEPT_ART tylko właściciel. |

| U09-DS-RIG-V4 | UNIQUE_FIXED | rejected | rejected_art · archived_fallback | 201522 | 1 | 0 | Pochodna U08-DS-V1 (FLUX.1 Schnell Apache-2.0 + TRELLIS.2 MIT, lokalnie); peleryna i tekstura proceduralne (kod własny); koszt 0 PLN | Model źródłowy nienaruszony. Dowody: reports/U09/unity/ds_mesh_fix/ (testy A/B/C/D, BEFORE/AFTER, audyt). ACCEPT_ART tylko właściciel. 09.12.2026: właściciel REJECT_ART (DS-BODY-V4 i DS-CAPE-V4). Zachowany bez zmian jako fallback i punkt porównania dla nowego DS (Character Factory V2); pliki i GUID-y nienaruszone, niczego nie usunięto. |

| U09-DSN-REFS | OTHER | reference | reference · art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | FLUX.1 Schnell Apache-2.0, lokalnie; przewodnik z własnego manekina; koszt 0 PLN | Referencja ciała dla Character Factory V2. Wybór koncepcji: kierunek DS zachowany (DS-CHARACTER-CONCEPT: RETAIN_DIRECTION). |

| U09-DSN-BODY-V1 | UNIQUE_FIXED | imported_unity | art_review_required | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | FLUX.1 Schnell Apache-2.0 + TRELLIS.2 MIT, lokalnie; rig i wagi kodem własnym; koszt 0 PLN | Ciało bez peleryny i broni. Dowody: reports/U09/review/dsn/ (kandydaci, bramka, pozy, Unity). Ograniczenia: mniej detalu niż V4, tył z jednego widoku, rozciąganie pach >110°, palce przybliżone. ACCEPT_ART tylko właściciel. DS V4 (U09-DS-RIG-V4) pozostaje w archiwum. |

| U09-DSN-TOOLS | CONCEPT | concept_or_other | tool | NOT AVAILABLE | NOT AVAILABLE | NOT AVAILABLE | kod własny projektu | Opis etapów: docs/CHARACTER_GEOMETRY_STANDARD.md, sekcja Character Factory V2. |



## Plansze porównawcze

### GD-ENV-001

![GD-ENV-001](checkpoints/U09/CP022/media/comparisons/GD-ENV-001_comparison.webp)



Zgodne:

- most nad przepaścią prowadzący na plac

- ceremonialne schody i taras

- ostrołukowy portal z wieżami

- dwa posągi królów po bokach

- kosze z niebieskim ogniem, sztandary



Brakuje:

- atmosfera i jasność: plansza ma jasną, mglistą głębię; Unity jest wyraźnie ciemniejsze i płaskie tonalnie — v2/v3: mgła powietrzna rozdziela plany głębi, nadal brak mgły wolumetrycznej i warstw tła z planszy

- relief Upadłych Królów w tympanonie

- ornament łuku z koronami

- klify i wodospady w przepaści

- pełna skala wież 72 m



### GD-ENV-002

![GD-ENV-002](checkpoints/U09/CP022/media/comparisons/GD-ENV-002_comparison.webp)



Zgodne:

- plan krzyżowy z areną i apsydą

- posągi gwardii przy tronie

- sople i formacje lodu

- galerie na +12 m

- trzy warianty światła A/B/C

- szkło lancetów w kolorze lodu (v3; wcześniej prześwietlone do bieli)



Brakuje:

- atmosfera: plansza ma jasny, mroźny błękit, mgłę i lodowy pałac za tronem; Unity jest znacznie ciemniejsze, lód i szkło nie dają efektu planszy — v2/v3: mgła powietrzna rozdziela plany głębi, nadal brak mgły wolumetrycznej i warstw tła z planszy

- tron z lodowymi iglicami jako unikalny monument (TRELLIS odrzucony, użyty tron U08 + ekran)

- gwiazda-płatek na posadzce areny w skali planszy



### GD-ENV-003

![GD-ENV-003](checkpoints/U09/CP022/media/comparisons/GD-ENV-003_comparison.webp)



Zgodne:

- dwa przęsła z poszerzoną areną

- posągi żałobników na filarach

- kolosy nad przepaścią

- turkusowy ogień dusz, łańcuchy

- burzowe niebo, dalsze wieże



Brakuje:

- atmosfera: brak mgły objętościowej, wodospadów i warstw miasta; Unity ciemne, niebo jednolite — v2/v3: mgła powietrzna rozdziela plany głębi, nadal brak mgły wolumetrycznej i warstw tła z planszy

- medalion GD3 w posadzce (użyto płatka DS)

- klify i niższe poziomy nekropolii pod mostem

- mgła wolumetryczna (obecnie płaszczyzny)



### GD-ENV-004

![GD-ENV-004](checkpoints/U09/CP022/media/comparisons/GD-ENV-004_comparison.webp)



Zgodne:

- rotunda z niszami, galerią i kopułą z oculusem

- zawieszony kryształ na łańcuchach

- pierścień 8 sarkofagów

- ołtarz na podeście, strażnicy

- marmur, złoto, purpura, świece



Brakuje:

- atmosfera: kontrast zimny kryształ / ciepłe świece słabszy niż na planszy — v2/v3: mgła powietrzna rozdziela plany głębi, nadal brak mgły wolumetrycznej i warstw tła z planszy

- koncentryczny ornament posadzki z planszy (użyto płatka DS)

- wiry dusz VFX

- efigie na sarkofagach w detalu planszy





## Media (387)

- [Referencja GD · GD-ENV-001 Brama Upadłych Królów](checkpoints/U09/CP022/media/references/gd_GD-ENV-001_GateOfFallenKings.webp) — references

- [Referencja GD · GD-ENV-002 Sala Tronowa Wiecznej Zimy](checkpoints/U09/CP022/media/references/gd_GD-ENV-002_ThroneOfEternalWinter.webp) — references

- [Referencja GD · GD-ENV-003 Most Żałobników](checkpoints/U09/CP022/media/references/gd_GD-ENV-003_BridgeOfMourners.webp) — references

- [Referencja GD · GD-ENV-004 Królewskie Ossuarium Dusz](checkpoints/U09/CP022/media/references/gd_GD-ENV-004_RoyalOssuaryRotunda.webp) — references

- [DS3 · koncept finalny (wzorzec DS v2)](checkpoints/U09/CP022/media/concepts/media_DS3-FINAL_s2.webp) — concepts

- [DS3 · przód](checkpoints/U09/CP022/media/concepts/media_DS3-FRONT_s2.webp) — concepts

- [DS3 · miecz](checkpoints/U09/CP022/media/concepts/media_DS3-SWORD_s2.webp) — concepts

- [DS3 · 3/4](checkpoints/U09/CP022/media/concepts/media_DS3-HERO34_s0.webp) — concepts

- [DS3 · zbroja](checkpoints/U09/CP022/media/concepts/media_DS3-ARMOUR_s0.webp) — concepts

- [DS3 · moc](checkpoints/U09/CP022/media/concepts/media_DS3-POWER_s0_RC.webp) — concepts

- [Koncepty środowisk (U06)](checkpoints/U09/CP022/media/concepts/media_ENV_BOARD.webp) — concepts

- [Atlas: line-up przód (U08, stan aktualny ciał ras i bohaterów)](checkpoints/U09/CP022/media/characters/media_L_front.webp) — characters

- [Atlas: line-up 3/4 (U08, stan aktualny ciał ras i bohaterów)](checkpoints/U09/CP022/media/characters/media_L_q34.webp) — characters

- [Atlas: line-up tył (U08, stan aktualny ciał ras i bohaterów)](checkpoints/U09/CP022/media/characters/media_L_back.webp) — characters

- [Atlas: skala bohaterowie vs Death Sovereign (U08, stan aktualny ciał ras i bohaterów)](checkpoints/U09/CP022/media/characters/media_L_vs_ds.webp) — characters

- [Atlas: HeroTank · arkusz modelu](checkpoints/U09/CP022/media/characters/HeroTank_sheet.webp) — characters

- [Atlas: HeroGuard · arkusz modelu](checkpoints/U09/CP022/media/characters/HeroGuard_sheet.webp) — characters

- [Atlas: HeroHealer · arkusz modelu](checkpoints/U09/CP022/media/characters/HeroHealer_sheet.webp) — characters

- [Atlas: HeroHunter · arkusz modelu](checkpoints/U09/CP022/media/characters/HeroHunter_sheet.webp) — characters

- [Atlas: HeroMage · arkusz modelu](checkpoints/U09/CP022/media/characters/HeroMage_sheet.webp) — characters

- [Atlas: HeroRogue · arkusz modelu](checkpoints/U09/CP022/media/characters/HeroRogue_sheet.webp) — characters

- [DS głos B · DS2_INTRO_01 · EN · DRY](checkpoints/U09/CP022/media/audio/DRY_DS2_INTRO_01_EN_DRY.mp3) — audio

- [DS głos B · DS2_INTRO_01 · EN · GAMEPLAY](checkpoints/U09/CP022/media/audio/GAMEPLAY_DS2_INTRO_01_EN_GAMEPLAY.mp3) — audio

- [DS głos B · DS2_INTRO_01 · EN · CINEMATIC](checkpoints/U09/CP022/media/audio/CINEMATIC_DS2_INTRO_01_EN_CINEMATIC.mp3) — audio

- [DS głos B · DS2_INTRO_01 · EN · POWER](checkpoints/U09/CP022/media/audio/POWER_DS2_INTRO_01_EN_POWER.mp3) — audio

- [DS głos B · DS2_INTRO_01 · PL · DRY](checkpoints/U09/CP022/media/audio/DRY_DS2_INTRO_01_PL_DRY.mp3) — audio

- [DS głos B · DS2_INTRO_01 · PL · GAMEPLAY](checkpoints/U09/CP022/media/audio/GAMEPLAY_DS2_INTRO_01_PL_GAMEPLAY.mp3) — audio

- [DS głos B · DS2_INTRO_01 · PL · CINEMATIC](checkpoints/U09/CP022/media/audio/CINEMATIC_DS2_INTRO_01_PL_CINEMATIC.mp3) — audio

- [DS głos B · DS2_INTRO_01 · PL · POWER](checkpoints/U09/CP022/media/audio/POWER_DS2_INTRO_01_PL_POWER.mp3) — audio

- [DS głos B · DS2_PHASE_01 · EN · POWER](checkpoints/U09/CP022/media/audio/POWER_DS2_PHASE_01_EN_POWER.mp3) — audio

- [DS głos B · DS2_PHASE_01 · PL · POWER](checkpoints/U09/CP022/media/audio/POWER_DS2_PHASE_01_PL_POWER.mp3) — audio

- [DS głos B · DS2_SUMMON_01 · EN · POWER](checkpoints/U09/CP022/media/audio/POWER_DS2_SUMMON_01_EN_POWER.mp3) — audio

- [DS głos B · DS2_SUMMON_01 · PL · POWER](checkpoints/U09/CP022/media/audio/POWER_DS2_SUMMON_01_PL_POWER.mp3) — audio

- [DS głos B · DS2_ABIL_01 · EN · POWER](checkpoints/U09/CP022/media/audio/POWER_DS2_ABIL_01_EN_POWER.mp3) — audio

- [DS głos B · DS2_ABIL_01 · PL · POWER](checkpoints/U09/CP022/media/audio/POWER_DS2_ABIL_01_PL_POWER.mp3) — audio

- [DS · reel dubbingu EN](checkpoints/U09/CP022/media/audio/ds_DS_DUB_REEL_EN.mp3) — audio

- [Legendy i rasy · reel głosów EN](checkpoints/U09/CP022/media/audio/voices_REEL_VOICES_EN.mp3) — audio

- [DS · reel dubbingu PL](checkpoints/U09/CP022/media/audio/ds_DS_DUB_REEL_PL.mp3) — audio

- [Legendy i rasy · reel głosów PL](checkpoints/U09/CP022/media/audio/voices_REEL_VOICES_PL.mp3) — audio

- [L-ALLIANCE-KING · calm · EN](checkpoints/U09/CP022/media/audio/voices_L-ALLIANCE-KING_calm_EN.mp3) — audio

- [L-ALLIANCE-KING · calm · PL](checkpoints/U09/CP022/media/audio/voices_L-ALLIANCE-KING_calm_PL.mp3) — audio

- [L-ALLIANCE-KING · combat · EN](checkpoints/U09/CP022/media/audio/voices_L-ALLIANCE-KING_combat_EN.mp3) — audio

- [L-ALLIANCE-KING · combat · PL](checkpoints/U09/CP022/media/audio/voices_L-ALLIANCE-KING_combat_PL.mp3) — audio

- [L-HORDE-WARCHIEF · calm · EN](checkpoints/U09/CP022/media/audio/voices_L-HORDE-WARCHIEF_calm_EN.mp3) — audio

- [L-HORDE-WARCHIEF · calm · PL](checkpoints/U09/CP022/media/audio/voices_L-HORDE-WARCHIEF_calm_PL.mp3) — audio

- [L-HORDE-WARCHIEF · combat · EN](checkpoints/U09/CP022/media/audio/voices_L-HORDE-WARCHIEF_combat_EN.mp3) — audio

- [L-HORDE-WARCHIEF · combat · PL](checkpoints/U09/CP022/media/audio/voices_L-HORDE-WARCHIEF_combat_PL.mp3) — audio

- [L-WARLOCK-USURPER · calm · EN](checkpoints/U09/CP022/media/audio/voices_L-WARLOCK-USURPER_calm_EN.mp3) — audio

- [L-WARLOCK-USURPER · calm · PL](checkpoints/U09/CP022/media/audio/voices_L-WARLOCK-USURPER_calm_PL.mp3) — audio

- [L-WARLOCK-USURPER · combat · EN](checkpoints/U09/CP022/media/audio/voices_L-WARLOCK-USURPER_combat_EN.mp3) — audio

- [L-WARLOCK-USURPER · combat · PL](checkpoints/U09/CP022/media/audio/voices_L-WARLOCK-USURPER_combat_PL.mp3) — audio

- [L-EXILED-HUNTER · calm · EN](checkpoints/U09/CP022/media/audio/voices_L-EXILED-HUNTER_calm_EN.mp3) — audio

- [L-EXILED-HUNTER · calm · PL](checkpoints/U09/CP022/media/audio/voices_L-EXILED-HUNTER_calm_PL.mp3) — audio

- [L-EXILED-HUNTER · combat · EN](checkpoints/U09/CP022/media/audio/voices_L-EXILED-HUNTER_combat_EN.mp3) — audio

- [L-EXILED-HUNTER · combat · PL](checkpoints/U09/CP022/media/audio/voices_L-EXILED-HUNTER_combat_PL.mp3) — audio

- [R-DWARF-MALE · calm · EN](checkpoints/U09/CP022/media/audio/voices_R-DWARF-MALE_calm_EN.mp3) — audio

- [R-DWARF-MALE · calm · PL](checkpoints/U09/CP022/media/audio/voices_R-DWARF-MALE_calm_PL.mp3) — audio

- [R-DWARF-MALE · combat · EN](checkpoints/U09/CP022/media/audio/voices_R-DWARF-MALE_combat_EN.mp3) — audio

- [R-DWARF-MALE · combat · PL](checkpoints/U09/CP022/media/audio/voices_R-DWARF-MALE_combat_PL.mp3) — audio

- [R-ORC-FEMALE · calm · EN](checkpoints/U09/CP022/media/audio/voices_R-ORC-FEMALE_calm_EN.mp3) — audio

- [R-ORC-FEMALE · calm · PL](checkpoints/U09/CP022/media/audio/voices_R-ORC-FEMALE_calm_PL.mp3) — audio

- [R-ORC-FEMALE · combat · EN](checkpoints/U09/CP022/media/audio/voices_R-ORC-FEMALE_combat_EN.mp3) — audio

- [R-ORC-FEMALE · combat · PL](checkpoints/U09/CP022/media/audio/voices_R-ORC-FEMALE_combat_PL.mp3) — audio

- [R-TROLL-MALE · calm · EN](checkpoints/U09/CP022/media/audio/voices_R-TROLL-MALE_calm_EN.mp3) — audio

- [R-TROLL-MALE · calm · PL](checkpoints/U09/CP022/media/audio/voices_R-TROLL-MALE_calm_PL.mp3) — audio

- [R-TROLL-MALE · combat · EN](checkpoints/U09/CP022/media/audio/voices_R-TROLL-MALE_combat_EN.mp3) — audio

- [R-TROLL-MALE · combat · PL](checkpoints/U09/CP022/media/audio/voices_R-TROLL-MALE_combat_PL.mp3) — audio

- [R-UNDEAD-FEMALE · calm · EN](checkpoints/U09/CP022/media/audio/voices_R-UNDEAD-FEMALE_calm_EN.mp3) — audio

- [R-UNDEAD-FEMALE · calm · PL](checkpoints/U09/CP022/media/audio/voices_R-UNDEAD-FEMALE_calm_PL.mp3) — audio

- [R-UNDEAD-FEMALE · combat · EN](checkpoints/U09/CP022/media/audio/voices_R-UNDEAD-FEMALE_combat_EN.mp3) — audio

- [R-UNDEAD-FEMALE · combat · PL](checkpoints/U09/CP022/media/audio/voices_R-UNDEAD-FEMALE_combat_PL.mp3) — audio

- [BEFORE · DS v1 w Play Mode: peleryna rozciągnięta w smugi, miecz bez IK](checkpoints/U09/CP022/media/failed_attempts/ds_rig_ds_rig_v1_playmode_combat.mp4) — failed_attempts

- [AFTER · DS v2 w Play Mode: peleryna na kościach, miecz z IK dwóch rąk](checkpoints/U09/CP022/media/comparisons/ds_v2_ds_v2_playmode_combat.mp4) — comparisons

- [Demo tronu (EN): siedzi → wstaje → kwestia → aktywacja mocy → przywołanie](checkpoints/U09/CP022/media/videos/throne_demo_ds_throne_demo_EN_voice.mp4) — videos

- [Demo tronu (PL): siedzi → wstaje → kwestia → aktywacja mocy → przywołanie](checkpoints/U09/CP022/media/videos/throne_demo_ds_throne_demo_PL_voice.mp4) — videos

- [DS · 16 dedykowanych animacji bossa (Play Mode)](checkpoints/U09/CP022/media/animations/ds_boss_anim_ds_boss_reel_playmode.mp4) — animations

- [HumanMale · idle / walk / run (Play Mode)](checkpoints/U09/CP022/media/animations/hm_play_hm_tank_playmode_locomotion.mp4) — animations

- [Peleryna V3 · plansza A/B (przód, tył, bok, obrót)](checkpoints/U09/CP022/media/animations/cape_v3_cape_v3_ab_board.webp) — animations

- [Peleryna V3 · A/B · widok z tyłu (Play Mode)](checkpoints/U09/CP022/media/animations/cape_v3_cape_ab_back.mp4) — animations

- [Peleryna V3 · A/B · widok z boku (Play Mode)](checkpoints/U09/CP022/media/animations/cape_v3_cape_ab_side.mp4) — animations

- [Peleryna V3 · A/B · widok z przodu (Play Mode)](checkpoints/U09/CP022/media/animations/cape_v3_cape_ab_front.mp4) — animations

- [DS · blok między nogami · przed/po](checkpoints/U09/CP022/media/comparisons/cape_v3_leg_block_before_after.webp) — comparisons

- [DS · Avatar przed/po (Boss_March)](checkpoints/U09/CP022/media/comparisons/anim_audit_ba_avatar_Boss_March.webp) — comparisons

- [DS · Avatar przed/po (Boss_Idle)](checkpoints/U09/CP022/media/comparisons/anim_audit_ba_avatar_Boss_Idle.webp) — comparisons

- [DS · Avatar przed/po (Boss_CombatStance)](checkpoints/U09/CP022/media/comparisons/anim_audit_ba_avatar_Boss_CombatStance.webp) — comparisons

- [DS · Test A bez peleryny · BEFORE (góra) / AFTER (dół)](checkpoints/U09/CP022/media/comparisons/ds_mesh_fix_CMP_A_no_cape_before_after.mp4) — comparisons

- [DS · Test B sama peleryna · V3-B / V4](checkpoints/U09/CP022/media/comparisons/ds_mesh_fix_CMP_B_cape_only_before_after.mp4) — comparisons

- [DS · Testy C+D kompletny model · V3-B / V4](checkpoints/U09/CP022/media/comparisons/ds_mesh_fix_CMP_CD_full_before_after.mp4) — comparisons

- [DS · plansza BEFORE/AFTER (v3 / v4)](checkpoints/U09/CP022/media/comparisons/ds_mesh_fix_BOARD_before_after_v3_v4.webp) — comparisons

- [DS · ciało bez peleryny w Blenderze: v3 / v4 (pierwszy przebieg V4)](checkpoints/U09/CP022/media/characters/ds_mesh_fix_blender_body_v3_vs_v4.webp) — characters

- [DS · audyt geometrii: klasy ścian](checkpoints/U09/CP022/media/characters/ds_mesh_fix_blender_audit_v4_classes.webp) — characters

- [DS V4 · Test A (bez peleryny)](checkpoints/U09/CP022/media/animations/ds_mesh_fix_A_no_cape_AFTER_v4.mp4) — animations

- [DS V4 · Test B (sama peleryna, ograniczenia Cloth)](checkpoints/U09/CP022/media/animations/ds_mesh_fix_B_cape_only_AFTER_v4.mp4) — animations

- [DS V4 · Testy C+D (kompletny model)](checkpoints/U09/CP022/media/animations/ds_mesh_fix_CD_full_AFTER_v4.mp4) — animations

- [DSN · referencje ciała bez wyposażenia (próby nieudane i kandydaci)](checkpoints/U09/CP022/media/concepts/refs_DSN_refs_board.webp) — concepts

- [DSN · 12 kandydatów 3D (A–L) i bramka geometrii](checkpoints/U09/CP022/media/comparisons/dsn_DSN_candidates_board.webp) — comparisons

- [DSN v1 (kandydat I) · bramka geometrii: tekstura, bryła, normalne, składowe, zbliżenia](checkpoints/U09/CP022/media/unity/gate_DSN-I-TR-W8s1-s7_board.webp) — unity

- [DSN v1 · obrót 360° (tekstura | bryła | siatka), bez peleryny i broni](checkpoints/U09/CP022/media/unity/gate_DSN-I-TR-W8s1-s7_turntable.mp4) — unity

- [DSN kandydat C · odrzucony (ręce zrośnięte z tułowiem)](checkpoints/U09/CP022/media/unity/gate_DSN-C-TR-D8_board.webp) — unity

- [DSN kandydat C · test póz: kurtyna przy uniesionych rękach](checkpoints/U09/CP022/media/unity/pose_DSN-C_rejected_poses_solid.webp) — unity

- [DSN v1 · stawy riga (52 kości, palce)](checkpoints/U09/CP022/media/unity/pose_DSN_v1_rig_joints.webp) — unity

- [DSN v1 · ekstremalne pozy bez peleryny i broni (Blender)](checkpoints/U09/CP022/media/animations/pose_DSN_v1_extreme_poses.mp4) — animations

- [DSN v1 · ekstremalne pozy (bryła)](checkpoints/U09/CP022/media/animations/pose_DSN_v1_poses_solid.webp) — animations

- [DSN v1 · Unity Play Mode, animacje bez wyposażenia](checkpoints/U09/CP022/media/animations/unity_DSN_v1_body_anim_no_equipment.mp4) — animations

- [DSN v1 · pierwsze nagranie: kręgosłup wygięty przez prostowanie referencji](checkpoints/U09/CP022/media/unity/unity_body_v1_contact.webp) — unity

- [DSN v1 · animacje bez wyposażenia (klatki)](checkpoints/U09/CP022/media/animations/unity_body_v2_contact.webp) — animations

- [DS V4 (archiwum) vs DSN v1 · ta sama scena i kamera](checkpoints/U09/CP022/media/comparisons/compare_DS_V4_vs_DSN_v1_all.webp) — comparisons

- [DS V4 | DSN v1 paleta A | paleta B](checkpoints/U09/CP022/media/comparisons/compare_DSN_v1_palette_A_B_V4_q_front.webp) — comparisons

- [DSN v1 · Unity Play Mode z mieczem (bez peleryny)](checkpoints/U09/CP022/media/animations/unity_DSN_v1_anim_with_sword.mp4) — animations

- [DSN v1 · test z mieczem (klatki)](checkpoints/U09/CP022/media/animations/unity_sword_v1_contact.webp) — animations

- [DSN · 12 koncepcji peleryny (granat, grafit, fiolet), ID N0F–V1B](checkpoints/U09/CP022/media/concepts/cape_DSN_cape_concepts_board.webp) — concepts

- [NIGHT · Przywódcy ras + Lordowie Krypty · lineup v3 (przód)](checkpoints/U09/CP022/media/legendary/leaders_lineup_v3_front.webp) — legendary

- [NIGHT · lineup v3 (tył)](checkpoints/U09/CP022/media/legendary/leaders_lineup_v3_back.webp) — legendary

- [NIGHT · portrety lineup v1](checkpoints/U09/CP022/media/legendary/leaders_lineup_v1_portraits.webp) — legendary

- [NIGHT · Creature Factory · nekropolia (przód)](checkpoints/U09/CP022/media/creatures/leaders_creatures_v1_front.webp) — creatures

- [NIGHT · Creature Factory · nekropolia (tył)](checkpoints/U09/CP022/media/creatures/leaders_creatures_v1_back.webp) — creatures

- [NIGHT · GD ref | Meshy | Unity · przywódcy A](checkpoints/U09/CP022/media/comparisons/gd_compare_GD_COMPARE_LEADERS_A.webp) — comparisons

- [NIGHT · GD ref | Meshy | Unity · przywódcy B](checkpoints/U09/CP022/media/comparisons/gd_compare_GD_COMPARE_LEADERS_B.webp) — comparisons

- [NIGHT · biblioteka | ref produkcyjny | Meshy | Unity · stwory A](checkpoints/U09/CP022/media/comparisons/gd_compare_GD_COMPARE_CREATURES_A.webp) — comparisons

- [NIGHT · biblioteka | ref produkcyjny | Meshy | Unity · stwory B](checkpoints/U09/CP022/media/comparisons/gd_compare_GD_COMPARE_CREATURES_B.webp) — comparisons

- [NIGHT · Play Mode · przywódcy (idle/chód/bieg/atak/czar/trafienie/śmierć)](checkpoints/U09/CP022/media/videos/leaders_LEADERS_playmode.mp4) — videos

- [NIGHT · arkusz kontaktowy wideo przywódców](checkpoints/U09/CP022/media/animations/leaders_LEADERS_playmode_contact.webp) — animations

- [NIGHT · Play Mode · stwory nekropolii](checkpoints/U09/CP022/media/videos/leaders_CREATURES_playmode.mp4) — videos

- [NIGHT · arkusz kontaktowy wideo stworów](checkpoints/U09/CP022/media/animations/leaders_CREATURES_playmode_contact.webp) — animations

- [NIGHT · Death Sovereign (ciało Meshy) · Play Mode na AC_U09_DS_V2](checkpoints/U09/CP022/media/videos/ds_DSM_body_playmode.mp4) — videos

- [NIGHT · arkusz kontaktowy Death Sovereign Meshy](checkpoints/U09/CP022/media/animations/ds_DSM_body_playmode_contact.webp) — animations

- [NIGHT · DS HP vs gameplay 150k (zbliżenie)](checkpoints/U09/CP022/media/comparisons/ds_hp_vs_r150k_close.webp) — comparisons

- [NIGHT · DS HP vs gameplay 150k (tekstura)](checkpoints/U09/CP022/media/comparisons/ds_hp_vs_r150k_tex.webp) — comparisons

- [NIGHT · DS rig Meshy · pozy ekstremalne](checkpoints/U09/CP022/media/animations/ds_pose_meshyrig_board.webp) — animations

- [NIGHT · Armory / Weapon Factory · 17 przedmiotów w Unity obok bazy człowieka](checkpoints/U09/CP022/media/armor/armory_armory_v1_front.webp) — armor

- [NIGHT · Armory · zbliżenia 3/4 (Unity URP)](checkpoints/U09/CP022/media/armor/armory_armory_v1_closeups.webp) — armor

- [NIGHT · Armory · referencje produkcyjne (17)](checkpoints/U09/CP022/media/references/armory__ref_board.webp) — references

- [NIGHT · Tarcza Lordów Krypty · ref v2 (po odrzuceniu v1)](checkpoints/U09/CP022/media/references/armory_REF_crypt_shield_v2.webp) — references

- [NIGHT · Hero Factory · drużyna Meshy premium (tank, healer, łotrzyk, mag, łowca)](checkpoints/U09/CP022/media/characters/leaders_heroes_v2_neutral_front.webp) — characters

- [NIGHT · U08 | ref U09 | Meshy | Unity · drużyna](checkpoints/U09/CP022/media/comparisons/gd_compare_GD_COMPARE_HEROES.webp) — comparisons

- [NIGHT · Play Mode · drużyna (idle/chód/bieg/atak/czar/trafienie/śmierć)](checkpoints/U09/CP022/media/videos/leaders_HEROES_playmode.mp4) — videos

- [NIGHT · arkusz kontaktowy wideo drużyny](checkpoints/U09/CP022/media/animations/leaders_HEROES_playmode_contact.webp) — animations

- [NIGHT · QA światła: zimny rim (przed) vs neutralny (po)](checkpoints/U09/CP022/media/comparisons/leaders_heroes_light_before_after.webp) — comparisons

- [NIGHT · Przywódcy + Lordowie Krypty · lineup v4 (neutralne światło)](checkpoints/U09/CP022/media/legendary/leaders_lineup_v4_neutral_front.webp) — legendary

- [NIGHT · Stwory nekropolii · lineup v2 (neutralne światło)](checkpoints/U09/CP022/media/creatures/leaders_creatures_v2_neutral_front.webp) — creatures

- [NIGHT · nieudana próba: ref tanka v1 (cztery ręce)](checkpoints/U09/CP022/media/failed_attempts/refs_HERO-TANK_front_v1_FAIL4ARMS.webp) — failed_attempts

- [NIGHT · nieudana próba: ref tarczy Krypty v1 (nie jest tarczą)](checkpoints/U09/CP022/media/failed_attempts/armory_REF_crypt_shield.webp) — failed_attempts

- [NIGHT · Crypt Lords CRYPT-002…007 w Unity, neutralne światło](checkpoints/U09/CP022/media/characters/leaders_crypt_v2_neutral_front.webp) — characters

- [NIGHT · CRYPT-007 Void Lord w Unity (z ref6)](checkpoints/U09/CP022/media/characters/leaders_crypt_v2_neutral_06_PF_U09_CRYPT_007.webp) — characters

- [DSM v2 · materiał, peleryna Cloth, miecz WeaponGrip (scena neutralna)](checkpoints/U09/CP022/media/characters/ds_DSM_v2_armed_contact.webp) — characters

- [DSM v3 · Play Mode: chód, bieg, ataki, cast, przywołanie, śmierć](checkpoints/U09/CP022/media/unity/ds_DSM_v3_armed_playmode.mp4) — unity

- [DSM v3 · Death: ciało i peleryna na podłodze (3 kamery)](checkpoints/U09/CP022/media/characters/ds_DSM_v3_death_grounded.webp) — characters

- [DSM · Sala Tronowa: tron → wstanie (miecz wbity) → mowa → aura lodu → przywołanie → postawa bojowa](checkpoints/U09/CP022/media/characters/ds_DSM_throne_intro_board.webp) — characters

- [DSM · intro bossa w Sali Tronowej (dubbing PL, muzyka OST-003)](checkpoints/U09/CP022/media/unity/ds_DSM_throne_intro_PL.mp4) — unity

- [DSM · boss intro in the Throne Room (EN dub)](checkpoints/U09/CP022/media/unity/ds_DSM_throne_intro_EN.mp4) — unity

- [DSM · intro v4 w Sali Tronowej (PL) · zastąpione przez v5](checkpoints/U09/CP022/media/unity/ds_DSM_throne_intro_v4_PL.mp4) — unity

- [DSM · throne intro v4 (EN) · zastąpione przez v5](checkpoints/U09/CP022/media/unity/ds_DSM_throne_intro_v4_EN.mp4) — unity

- [DSM intro BEFORE v2 / AFTER v4](checkpoints/U09/CP022/media/unity/ds_DSM_throne_v2_v4_AB.webp) — unity

- [DSM peleryna BEFORE v2 / AFTER v4 (kolor, tkanina)](checkpoints/U09/CP022/media/unity/ds_DSM_cape_v2_v4_AB.webp) — unity

- [DSM wstawanie 2,9–3,9 s BEFORE v3 / AFTER v4](checkpoints/U09/CP022/media/unity/ds_DSM_stand_v3_v4_AB.webp) — unity

- [DSM · intro v5 w Sali Tronowej (PL)](checkpoints/U09/CP022/media/unity/ds_DSM_throne_intro_v5_PL.mp4) — unity

- [DSM · intro v5 w Sali Tronowej (EN)](checkpoints/U09/CP022/media/unity/ds_DSM_throne_intro_v5_EN.mp4) — unity

- [DSM · reel przeglądu wybranych animacji](checkpoints/U09/CP022/media/unity/ds_DSM_anim_review_reel.mp4) — unity

- [DSM peleryna BEFORE v4 / AFTER refit r3 (dopasowanie)](checkpoints/U09/CP022/media/unity/ds_DSM_cape_fit_AB.webp) — unity

- [DSM peleryna · zbliżenia przód / 3/4 / bok / tył + całe ujęcia](checkpoints/U09/CP022/media/characters/ds_DSM_cape_fit_closeups.webp) — characters

- [DSM · ujęcia 3/4 na tronie: siedząc i stojąc](checkpoints/U09/CP022/media/characters/ds_DSM_beauty_seated_standing.webp) — characters

- [DSM wstawanie BEFORE v4 / AFTER v5](checkpoints/U09/CP022/media/unity/ds_DSM_stand_v4_v5_AB.webp) — unity

- [HERO-TANK BEFORE/AFTER · spoczynek (hełm wtopiony | hełm RIGID | bez hełmu)](checkpoints/U09/CP022/media/comparisons/equipment_EQ_HERO-TANK_BEFORE_AFTER_rest.webp) — comparisons

- [HERO-TANK BEFORE/AFTER · obrót głowy 40° / pochylenie 20° / przechył 10°](checkpoints/U09/CP022/media/comparisons/equipment_EQ_HERO-TANK_BEFORE_AFTER_headturn.webp) — comparisons

- [HERO-TANK referencja | Meshy | Unity (ciało bez hełmu + hełm jako rekwizyt)](checkpoints/U09/CP022/media/comparisons/equipment_EQ_HERO-TANK_ref_meshy_unity.webp) — comparisons

- [Audyt wyposażenia: 35 modeli Meshy · rozciąganie przy obrocie głowy](checkpoints/U09/CP022/media/comparisons/equipment_EQ_audit_head_board.webp) — comparisons

- [FAIL · wycięcie hełmu w Blenderze](checkpoints/U09/CP022/media/failed_attempts/attempts_HERO-TANK_blender_helmet_cut_FAIL.webp) — failed_attempts

- [FAIL · ciało bez hełmu v1 (multi-image)](checkpoints/U09/CP022/media/failed_attempts/attempts_HERO-TANK-B_v1_back_shell_FAIL.webp) — failed_attempts

- [EQ-GATE HERO-TANK · BEFORE (lewo) / AFTER (prawo)](checkpoints/U09/CP022/media/unity/equipment_EQ_HERO-TANK_gate.mp4) — unity

- [CP022 · BEFORE (góra) / AFTER (dół): kontroler, postawa głowy, naprawa sztywnych stref, skala](checkpoints/U09/CP022/media/unity/rigrepair_CP022_BEFORE_AFTER_rig_head_scale.mp4) — unity

- [Naprawa sztywnych stref · zbliżenia BEFORE/AFTER (ta sama poza i kamera)](checkpoints/U09/CP022/media/comparisons/rigrepair_RIG_REPAIR_closeups_BEFORE_AFTER.webp) — comparisons

- [Obrót głowy BEFORE/AFTER · 1/3](checkpoints/U09/CP022/media/comparisons/rigrepair_RIG_REPAIR_heads_1of3.webp) — comparisons

- [Obrót głowy BEFORE/AFTER · 2/3](checkpoints/U09/CP022/media/comparisons/rigrepair_RIG_REPAIR_heads_2of3.webp) — comparisons

- [Obrót głowy BEFORE/AFTER · 3/3](checkpoints/U09/CP022/media/comparisons/rigrepair_RIG_REPAIR_heads_3of3.webp) — comparisons

- [Płyty barków BEFORE/AFTER · 1/2](checkpoints/U09/CP022/media/comparisons/rigrepair_RIG_REPAIR_shoulders_1of2.webp) — comparisons

- [Płyty barków BEFORE/AFTER · 2/2](checkpoints/U09/CP022/media/comparisons/rigrepair_RIG_REPAIR_shoulders_2of2.webp) — comparisons

- [FAIL · sztywna czaszka przy zrośniętej brodzie (HERO_TANK) i stawie głowy na wysokości szyi (LDR_DWARF)](checkpoints/U09/CP022/media/failed_attempts/attempts_HERO-TANK_LDR-DWARF_head_repair_beard_FAIL.webp) — failed_attempts

- [Skala ras BEFORE (bounds renderera) · siatka metrowa](checkpoints/U09/CP022/media/comparisons/scale_SCALE_races_BEFORE.webp) — comparisons

- [Skala ras AFTER (wypalona siatka) · siatka metrowa](checkpoints/U09/CP022/media/comparisons/scale_SCALE_races_AFTER.webp) — comparisons

- [Bohaterowie, Crypt Lords, stwory · skala BEFORE](checkpoints/U09/CP022/media/comparisons/scale_SCALE_heroes_crypt_creatures_BEFORE.webp) — comparisons

- [Bohaterowie, Crypt Lords, stwory · skala AFTER](checkpoints/U09/CP022/media/comparisons/scale_SCALE_heroes_crypt_creatures_AFTER.webp) — comparisons

- [before_avatar_fix · Boss_CombatStance_sheet](checkpoints/U09/CP022/media/environments/before_avatar_fix_Boss_CombatStance_sheet.webp) — environments

- [before_avatar_fix · Boss_Idle_sheet](checkpoints/U09/CP022/media/environments/before_avatar_fix_Boss_Idle_sheet.webp) — environments

- [before_avatar_fix · Boss_March_sheet](checkpoints/U09/CP022/media/environments/before_avatar_fix_Boss_March_sheet.webp) — environments

- [before_avatar_fix · Boss_Speech_sheet](checkpoints/U09/CP022/media/environments/before_avatar_fix_Boss_Speech_sheet.webp) — environments

- [before_avatar_fix · Boss_ThroneStand_sheet](checkpoints/U09/CP022/media/environments/before_avatar_fix_Boss_ThroneStand_sheet.webp) — environments

- [bridge · bridge_cine_colossus](checkpoints/U09/CP022/media/environments/bridge_bridge_cine_colossus.webp) — environments

- [bridge · bridge_cine_mourner](checkpoints/U09/CP022/media/environments/bridge_bridge_cine_mourner.webp) — environments

- [bridge · bridge_exterior_wide](checkpoints/U09/CP022/media/environments/bridge_bridge_exterior_wide.webp) — environments

- [bridge · bridge_far_gate](checkpoints/U09/CP022/media/environments/bridge_bridge_far_gate.webp) — environments

- [bridge · bridge_hero_arena](checkpoints/U09/CP022/media/environments/bridge_bridge_hero_arena.webp) — environments

- [bridge · bridge_hero_start](checkpoints/U09/CP022/media/environments/bridge_bridge_hero_start.webp) — environments

- [bridge · bridge_party_close](checkpoints/U09/CP022/media/characters/bridge_bridge_party_close.webp) — characters

- [bridge · bridge_side_wide](checkpoints/U09/CP022/media/environments/bridge_bridge_side_wide.webp) — environments

- [bridge · bridge_strategy_130](checkpoints/U09/CP022/media/environments/bridge_bridge_strategy_130.webp) — environments

- [bridge · bridge_strategy_200](checkpoints/U09/CP022/media/environments/bridge_bridge_strategy_200.webp) — environments

- [bridge · bridge_strategy_70](checkpoints/U09/CP022/media/environments/bridge_bridge_strategy_70.webp) — environments

- [bridge · bridge_top](checkpoints/U09/CP022/media/environments/bridge_bridge_top.webp) — environments

- [bridge_v2 · bridge_cine_colossus](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_cine_colossus.webp) — environments

- [bridge_v2 · bridge_cine_mourner](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_cine_mourner.webp) — environments

- [bridge_v2 · bridge_exterior_wide](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_exterior_wide.webp) — environments

- [bridge_v2 · bridge_far_gate](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_far_gate.webp) — environments

- [bridge_v2 · bridge_hero_arena](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_hero_arena.webp) — environments

- [bridge_v2 · bridge_hero_start](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_hero_start.webp) — environments

- [bridge_v2 · bridge_party_close](checkpoints/U09/CP022/media/characters/bridge_v2_bridge_party_close.webp) — characters

- [bridge_v2 · bridge_side_wide](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_side_wide.webp) — environments

- [bridge_v2 · bridge_strategy_130](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_strategy_130.webp) — environments

- [bridge_v2 · bridge_strategy_200](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_strategy_200.webp) — environments

- [bridge_v2 · bridge_strategy_70](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_strategy_70.webp) — environments

- [bridge_v2 · bridge_top](checkpoints/U09/CP022/media/environments/bridge_v2_bridge_top.webp) — environments

- [compare · bridge_v1_v2](checkpoints/U09/CP022/media/comparisons/compare_bridge_v1_v2.webp) — comparisons

- [compare · gate_v1_v2](checkpoints/U09/CP022/media/comparisons/compare_gate_v1_v2.webp) — comparisons

- [compare · rotunda_v1_v2](checkpoints/U09/CP022/media/comparisons/compare_rotunda_v1_v2.webp) — comparisons

- [compare · throne_v2_v3](checkpoints/U09/CP022/media/comparisons/compare_throne_v2_v3.webp) — comparisons

- [ds_anim_v2 · ds_v2_reel_contact](checkpoints/U09/CP022/media/environments/ds_anim_v2_ds_v2_reel_contact.webp) — environments

- [failed · failed_remnant_rule_deleted_feet](checkpoints/U09/CP022/media/failed_attempts/failed_failed_remnant_rule_deleted_feet.webp) — failed_attempts

- [failed · partial_heel_rule_too_wide](checkpoints/U09/CP022/media/environments/failed_partial_heel_rule_too_wide.webp) — environments

- [ds_anim_v2 · feet_after_heel_ornament_removed](checkpoints/U09/CP022/media/comparisons/ds_anim_v2_feet_after_heel_ornament_removed.webp) — comparisons

- [ds_anim_v2 · feet_before_heel_ornament](checkpoints/U09/CP022/media/comparisons/ds_anim_v2_feet_before_heel_ornament.webp) — comparisons

- [ds_boss_anim · Boss_Attack2H_Overhead_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_Attack2H_Overhead_sheet.webp) — animations

- [ds_boss_anim · Boss_Attack2H_Sweep_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_Attack2H_Sweep_sheet.webp) — animations

- [ds_boss_anim · Boss_Aura_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_Aura_sheet.webp) — animations

- [ds_boss_anim · Boss_CastIce_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_CastIce_sheet.webp) — animations

- [ds_boss_anim · Boss_CastSoul_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_CastSoul_sheet.webp) — animations

- [ds_boss_anim · Boss_CombatStance_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_CombatStance_sheet.webp) — animations

- [ds_boss_anim · Boss_Defeat_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_Defeat_sheet.webp) — animations

- [ds_boss_anim · Boss_Idle_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_Idle_sheet.webp) — animations

- [ds_boss_anim · Boss_March_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_March_sheet.webp) — animations

- [ds_boss_anim · Boss_RaiseSword_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_RaiseSword_sheet.webp) — animations

- [ds_boss_anim · Boss_RestSword_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_RestSword_sheet.webp) — animations

- [ds_boss_anim · Boss_Speech_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_Speech_sheet.webp) — animations

- [ds_boss_anim · Boss_Summon_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_Summon_sheet.webp) — animations

- [ds_boss_anim · Boss_ThroneSit_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_ThroneSit_sheet.webp) — animations

- [ds_boss_anim · Boss_ThroneStand_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_ThroneStand_sheet.webp) — animations

- [ds_boss_anim · Boss_Victory_sheet](checkpoints/U09/CP022/media/animations/ds_boss_anim_Boss_Victory_sheet.webp) — animations

- [ds_boss_anim · ds_boss_reel_contact](checkpoints/U09/CP022/media/animations/ds_boss_anim_ds_boss_reel_contact.webp) — animations

- [ds_boss_anim · review_a](checkpoints/U09/CP022/media/animations/ds_boss_anim_review_a.webp) — animations

- [ds_boss_anim · review_b](checkpoints/U09/CP022/media/animations/ds_boss_anim_review_b.webp) — animations

- [ds_boss_anim · review_c](checkpoints/U09/CP022/media/animations/ds_boss_anim_review_c.webp) — animations

- [ds_boss_anim · review_d](checkpoints/U09/CP022/media/animations/ds_boss_anim_review_d.webp) — animations

- [ds_boss_anim · review_e](checkpoints/U09/CP022/media/animations/ds_boss_anim_review_e.webp) — animations

- [ds_boss_anim · review_f](checkpoints/U09/CP022/media/animations/ds_boss_anim_review_f.webp) — animations

- [ds_mesh_fix · A_no_cape_AFTER_v4_contact](checkpoints/U09/CP022/media/environments/ds_mesh_fix_A_no_cape_AFTER_v4_contact.webp) — environments

- [ds_mesh_fix · A_no_cape_BEFORE_contact](checkpoints/U09/CP022/media/environments/ds_mesh_fix_A_no_cape_BEFORE_contact.webp) — environments

- [ds_mesh_fix · B_cape_only_AFTER_v4_contact](checkpoints/U09/CP022/media/environments/ds_mesh_fix_B_cape_only_AFTER_v4_contact.webp) — environments

- [ds_mesh_fix · B_cape_only_BEFORE_v3_contact](checkpoints/U09/CP022/media/environments/ds_mesh_fix_B_cape_only_BEFORE_v3_contact.webp) — environments

- [ds_mesh_fix · CD_full_AFTER_v4_contact](checkpoints/U09/CP022/media/environments/ds_mesh_fix_CD_full_AFTER_v4_contact.webp) — environments

- [ds_mesh_fix · CD_full_BEFORE_v3_contact](checkpoints/U09/CP022/media/environments/ds_mesh_fix_CD_full_BEFORE_v3_contact.webp) — environments

- [ds_rig · ds_playmode_contact](checkpoints/U09/CP022/media/animations/ds_rig_ds_playmode_contact.webp) — animations

- [ds_rig · ds_rig_sheet_q34](checkpoints/U09/CP022/media/animations/ds_rig_ds_rig_sheet_q34.webp) — animations

- [ds_rig · ds_rig_sheet_side](checkpoints/U09/CP022/media/animations/ds_rig_ds_rig_sheet_side.webp) — animations

- [ds_rig · failed_side_cape_rule](checkpoints/U09/CP022/media/failed_attempts/ds_rig_failed_side_cape_rule.webp) — failed_attempts

- [ds_v2 · ds_v2_playmode_contact](checkpoints/U09/CP022/media/animations/ds_v2_ds_v2_playmode_contact.webp) — animations

- [ds_weapon · after_back_side](checkpoints/U09/CP022/media/comparisons/ds_weapon_after_back_side.webp) — comparisons

- [ds_weapon · ba_back](checkpoints/U09/CP022/media/comparisons/ds_weapon_ba_back.webp) — comparisons

- [ds_weapon · ba_check](checkpoints/U09/CP022/media/comparisons/ds_weapon_ba_check.webp) — comparisons

- [ds_weapon · ds_weapon_after](checkpoints/U09/CP022/media/comparisons/ds_weapon_ds_weapon_after.webp) — comparisons

- [ds_weapon · ds_weapon_before](checkpoints/U09/CP022/media/comparisons/ds_weapon_ds_weapon_before.webp) — comparisons

- [gate · gate_approach_bridge](checkpoints/U09/CP022/media/environments/gate_gate_approach_bridge.webp) — environments

- [gate · gate_cine_statue](checkpoints/U09/CP022/media/environments/gate_gate_cine_statue.webp) — environments

- [gate · gate_exterior_wide](checkpoints/U09/CP022/media/environments/gate_gate_exterior_wide.webp) — environments

- [gate · gate_hero_plaza](checkpoints/U09/CP022/media/environments/gate_gate_hero_plaza.webp) — environments

- [gate · gate_party_close](checkpoints/U09/CP022/media/characters/gate_gate_party_close.webp) — characters

- [gate · gate_portal_close](checkpoints/U09/CP022/media/environments/gate_gate_portal_close.webp) — environments

- [gate · gate_portal_front](checkpoints/U09/CP022/media/environments/gate_gate_portal_front.webp) — environments

- [gate · gate_side_elevation](checkpoints/U09/CP022/media/environments/gate_gate_side_elevation.webp) — environments

- [gate · gate_stair](checkpoints/U09/CP022/media/environments/gate_gate_stair.webp) — environments

- [gate · gate_strategy_130](checkpoints/U09/CP022/media/environments/gate_gate_strategy_130.webp) — environments

- [gate · gate_strategy_200](checkpoints/U09/CP022/media/environments/gate_gate_strategy_200.webp) — environments

- [gate · gate_strategy_70](checkpoints/U09/CP022/media/environments/gate_gate_strategy_70.webp) — environments

- [gate · gate_top](checkpoints/U09/CP022/media/environments/gate_gate_top.webp) — environments

- [gate_v2 · gate_approach_bridge](checkpoints/U09/CP022/media/environments/gate_v2_gate_approach_bridge.webp) — environments

- [gate_v2 · gate_cine_statue](checkpoints/U09/CP022/media/environments/gate_v2_gate_cine_statue.webp) — environments

- [gate_v2 · gate_exterior_wide](checkpoints/U09/CP022/media/environments/gate_v2_gate_exterior_wide.webp) — environments

- [gate_v2 · gate_hero_plaza](checkpoints/U09/CP022/media/environments/gate_v2_gate_hero_plaza.webp) — environments

- [gate_v2 · gate_party_close](checkpoints/U09/CP022/media/characters/gate_v2_gate_party_close.webp) — characters

- [gate_v2 · gate_portal_front](checkpoints/U09/CP022/media/environments/gate_v2_gate_portal_front.webp) — environments

- [gate_v2 · gate_side_elevation](checkpoints/U09/CP022/media/environments/gate_v2_gate_side_elevation.webp) — environments

- [gate_v2 · gate_stair](checkpoints/U09/CP022/media/environments/gate_v2_gate_stair.webp) — environments

- [gate_v2 · gate_strategy_130](checkpoints/U09/CP022/media/environments/gate_v2_gate_strategy_130.webp) — environments

- [gate_v2 · gate_strategy_200](checkpoints/U09/CP022/media/environments/gate_v2_gate_strategy_200.webp) — environments

- [gate_v2 · gate_strategy_70](checkpoints/U09/CP022/media/environments/gate_v2_gate_strategy_70.webp) — environments

- [gate_v2 · gate_top](checkpoints/U09/CP022/media/environments/gate_v2_gate_top.webp) — environments

- [hm_play · hm_contact_side_front](checkpoints/U09/CP022/media/animations/hm_play_hm_contact_side_front.webp) — animations

- [rotunda · rotunda_cine_altar](checkpoints/U09/CP022/media/environments/rotunda_rotunda_cine_altar.webp) — environments

- [rotunda · rotunda_cine_crystal](checkpoints/U09/CP022/media/environments/rotunda_rotunda_cine_crystal.webp) — environments

- [rotunda · rotunda_dome_up](checkpoints/U09/CP022/media/environments/rotunda_rotunda_dome_up.webp) — environments

- [rotunda · rotunda_gallery](checkpoints/U09/CP022/media/environments/rotunda_rotunda_gallery.webp) — environments

- [rotunda · rotunda_hero_entrance](checkpoints/U09/CP022/media/environments/rotunda_rotunda_hero_entrance.webp) — environments

- [rotunda · rotunda_hero_ring](checkpoints/U09/CP022/media/environments/rotunda_rotunda_hero_ring.webp) — environments

- [rotunda · rotunda_party_close](checkpoints/U09/CP022/media/characters/rotunda_rotunda_party_close.webp) — characters

- [rotunda · rotunda_sarcophagus_close](checkpoints/U09/CP022/media/environments/rotunda_rotunda_sarcophagus_close.webp) — environments

- [rotunda · rotunda_strategy_130](checkpoints/U09/CP022/media/environments/rotunda_rotunda_strategy_130.webp) — environments

- [rotunda · rotunda_strategy_70](checkpoints/U09/CP022/media/environments/rotunda_rotunda_strategy_70.webp) — environments

- [rotunda · rotunda_top](checkpoints/U09/CP022/media/environments/rotunda_rotunda_top.webp) — environments

- [rotunda_v2 · rotunda_cine_altar](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_cine_altar.webp) — environments

- [rotunda_v2 · rotunda_cine_crystal](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_cine_crystal.webp) — environments

- [rotunda_v2 · rotunda_dome_up](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_dome_up.webp) — environments

- [rotunda_v2 · rotunda_gallery](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_gallery.webp) — environments

- [rotunda_v2 · rotunda_hero_entrance](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_hero_entrance.webp) — environments

- [rotunda_v2 · rotunda_hero_ring](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_hero_ring.webp) — environments

- [rotunda_v2 · rotunda_party_close](checkpoints/U09/CP022/media/characters/rotunda_v2_rotunda_party_close.webp) — characters

- [rotunda_v2 · rotunda_sarcophagus_close](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_sarcophagus_close.webp) — environments

- [rotunda_v2 · rotunda_strategy_130](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_strategy_130.webp) — environments

- [rotunda_v2 · rotunda_strategy_70](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_strategy_70.webp) — environments

- [rotunda_v2 · rotunda_top](checkpoints/U09/CP022/media/environments/rotunda_v2_rotunda_top.webp) — environments

- [throne · throne_A_cine_throne](checkpoints/U09/CP022/media/environments/throne_throne_A_cine_throne.webp) — environments

- [throne · throne_A_dais_back](checkpoints/U09/CP022/media/environments/throne_throne_A_dais_back.webp) — environments

- [throne · throne_A_exterior_roof](checkpoints/U09/CP022/media/environments/throne_throne_A_exterior_roof.webp) — environments

- [throne · throne_A_gallery](checkpoints/U09/CP022/media/environments/throne_throne_A_gallery.webp) — environments

- [throne · throne_A_hero_arena](checkpoints/U09/CP022/media/environments/throne_throne_A_hero_arena.webp) — environments

- [throne · throne_A_hero_nave](checkpoints/U09/CP022/media/environments/throne_throne_A_hero_nave.webp) — environments

- [throne · throne_A_party_close](checkpoints/U09/CP022/media/characters/throne_throne_A_party_close.webp) — characters

- [throne · throne_A_strategy_130](checkpoints/U09/CP022/media/environments/throne_throne_A_strategy_130.webp) — environments

- [throne · throne_A_strategy_200](checkpoints/U09/CP022/media/environments/throne_throne_A_strategy_200.webp) — environments

- [throne · throne_A_strategy_70](checkpoints/U09/CP022/media/environments/throne_throne_A_strategy_70.webp) — environments

- [throne · throne_A_top](checkpoints/U09/CP022/media/environments/throne_throne_A_top.webp) — environments

- [throne · throne_A_transept](checkpoints/U09/CP022/media/environments/throne_throne_A_transept.webp) — environments

- [throne · throne_B_cine_throne](checkpoints/U09/CP022/media/environments/throne_throne_B_cine_throne.webp) — environments

- [throne · throne_B_hero_arena](checkpoints/U09/CP022/media/environments/throne_throne_B_hero_arena.webp) — environments

- [throne · throne_B_hero_nave](checkpoints/U09/CP022/media/environments/throne_throne_B_hero_nave.webp) — environments

- [throne · throne_C_cine_throne](checkpoints/U09/CP022/media/environments/throne_throne_C_cine_throne.webp) — environments

- [throne · throne_C_hero_arena](checkpoints/U09/CP022/media/environments/throne_throne_C_hero_arena.webp) — environments

- [throne · throne_C_hero_nave](checkpoints/U09/CP022/media/environments/throne_throne_C_hero_nave.webp) — environments

- [throne_demo · ds_throne_demo_contact](checkpoints/U09/CP022/media/videos/throne_demo_ds_throne_demo_contact.webp) — videos

- [throne_v2 · throne_A_cine_throne](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_cine_throne.webp) — environments

- [throne_v2 · throne_A_dais_back](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_dais_back.webp) — environments

- [throne_v2 · throne_A_exterior_roof](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_exterior_roof.webp) — environments

- [throne_v2 · throne_A_gallery](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_gallery.webp) — environments

- [throne_v2 · throne_A_hero_arena](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_hero_arena.webp) — environments

- [throne_v2 · throne_A_hero_nave](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_hero_nave.webp) — environments

- [throne_v2 · throne_A_party_close](checkpoints/U09/CP022/media/characters/throne_v2_throne_A_party_close.webp) — characters

- [throne_v2 · throne_A_strategy_130](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_strategy_130.webp) — environments

- [throne_v2 · throne_A_strategy_200](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_strategy_200.webp) — environments

- [throne_v2 · throne_A_strategy_70](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_strategy_70.webp) — environments

- [throne_v2 · throne_A_top](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_top.webp) — environments

- [throne_v2 · throne_A_transept](checkpoints/U09/CP022/media/environments/throne_v2_throne_A_transept.webp) — environments

- [throne_v2 · throne_B_cine_throne](checkpoints/U09/CP022/media/environments/throne_v2_throne_B_cine_throne.webp) — environments

- [throne_v2 · throne_B_hero_arena](checkpoints/U09/CP022/media/environments/throne_v2_throne_B_hero_arena.webp) — environments

- [throne_v2 · throne_B_hero_nave](checkpoints/U09/CP022/media/environments/throne_v2_throne_B_hero_nave.webp) — environments

- [throne_v2 · throne_C_cine_throne](checkpoints/U09/CP022/media/environments/throne_v2_throne_C_cine_throne.webp) — environments

- [throne_v2 · throne_C_hero_arena](checkpoints/U09/CP022/media/environments/throne_v2_throne_C_hero_arena.webp) — environments

- [throne_v2 · throne_C_hero_nave](checkpoints/U09/CP022/media/environments/throne_v2_throne_C_hero_nave.webp) — environments

- [throne_v3 · throne_A_cine_throne](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_cine_throne.webp) — environments

- [throne_v3 · throne_A_dais_back](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_dais_back.webp) — environments

- [throne_v3 · throne_A_exterior_roof](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_exterior_roof.webp) — environments

- [throne_v3 · throne_A_gallery](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_gallery.webp) — environments

- [throne_v3 · throne_A_hero_arena](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_hero_arena.webp) — environments

- [throne_v3 · throne_A_hero_nave](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_hero_nave.webp) — environments

- [throne_v3 · throne_A_party_close](checkpoints/U09/CP022/media/characters/throne_v3_throne_A_party_close.webp) — characters

- [throne_v3 · throne_A_strategy_130](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_strategy_130.webp) — environments

- [throne_v3 · throne_A_strategy_200](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_strategy_200.webp) — environments

- [throne_v3 · throne_A_strategy_70](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_strategy_70.webp) — environments

- [throne_v3 · throne_A_top](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_top.webp) — environments

- [throne_v3 · throne_A_transept](checkpoints/U09/CP022/media/environments/throne_v3_throne_A_transept.webp) — environments

- [throne_v3 · throne_B_cine_throne](checkpoints/U09/CP022/media/environments/throne_v3_throne_B_cine_throne.webp) — environments

- [throne_v3 · throne_B_hero_arena](checkpoints/U09/CP022/media/environments/throne_v3_throne_B_hero_arena.webp) — environments

- [throne_v3 · throne_B_hero_nave](checkpoints/U09/CP022/media/environments/throne_v3_throne_B_hero_nave.webp) — environments

- [throne_v3 · throne_C_cine_throne](checkpoints/U09/CP022/media/environments/throne_v3_throne_C_cine_throne.webp) — environments

- [throne_v3 · throne_C_hero_arena](checkpoints/U09/CP022/media/environments/throne_v3_throne_C_hero_arena.webp) — environments

- [throne_v3 · throne_C_hero_nave](checkpoints/U09/CP022/media/environments/throne_v3_throne_C_hero_nave.webp) — environments

- [ds_anim_v2 · ds_v2_reel_4view](checkpoints/U09/CP022/media/videos/ds_anim_v2_ds_v2_reel_4view.mp4) — videos

- [ds_mesh_fix · A_no_cape_BEFORE](checkpoints/U09/CP022/media/videos/ds_mesh_fix_A_no_cape_BEFORE.mp4) — videos

- [ds_mesh_fix · B_cape_only_BEFORE_v3](checkpoints/U09/CP022/media/videos/ds_mesh_fix_B_cape_only_BEFORE_v3.mp4) — videos

- [ds_mesh_fix · CD_full_BEFORE_v3](checkpoints/U09/CP022/media/videos/ds_mesh_fix_CD_full_BEFORE_v3.mp4) — videos

- [ds_rig · ds_rig_v1_anim](checkpoints/U09/CP022/media/videos/ds_rig_ds_rig_v1_anim.mp4) — videos

- [DS_anim · muscle_probe](checkpoints/U09/CP022/media/animations/DS_anim_muscle_probe.webp) — animations

- [DS_rig · ds_pose_vs_body](checkpoints/U09/CP022/media/characters/DS_rig_ds_pose_vs_body.webp) — characters

- [DS_rig · joints](checkpoints/U09/CP022/media/characters/DS_rig_joints.webp) — characters

- [DS_rig · joints_front](checkpoints/U09/CP022/media/characters/DS_rig_joints_front.webp) — characters

- [DS_rig · joints_side](checkpoints/U09/CP022/media/characters/DS_rig_joints_side.webp) — characters

- [DS_rig · layers_Attack_0,40](checkpoints/U09/CP022/media/characters/DS_rig_layers_Attack_0_40.webp) — characters

- [DS_rig · layers_Cast_0,50](checkpoints/U09/CP022/media/characters/DS_rig_layers_Cast_0_50.webp) — characters

- [DS_rig · layers_check](checkpoints/U09/CP022/media/characters/DS_rig_layers_check.webp) — characters

- [DS_rig · layers_Hit_0,50](checkpoints/U09/CP022/media/characters/DS_rig_layers_Hit_0_50.webp) — characters

- [GD1KingStatue · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD1KingStatue_sheet.webp) — monuments

- [GD2Column · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD2Column_sheet.webp) — monuments

- [GD2Guardian · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD2Guardian_sheet.webp) — monuments

- [GD3Colossus · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD3Colossus_sheet.webp) — monuments

- [GD3Mourner · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD3Mourner_sheet.webp) — monuments

- [GD3SoulBrazier · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD3SoulBrazier_sheet.webp) — monuments

- [GD4Altar · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD4Altar_sheet.webp) — monuments

- [GD4Guardian · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD4Guardian_sheet.webp) — monuments

- [GD4Sarcophagus · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD4Sarcophagus_sheet.webp) — monuments

- [GD4SoulCrystal · arkusz: przód, bok, tył, 3/4, clay, wireframe](checkpoints/U09/CP022/media/monuments/GD4SoulCrystal_sheet.webp) — monuments

- [GD1CrownBrazier · odrzucona próba](checkpoints/U09/CP022/media/failed_attempts/GD1CrownBrazier_sheet.webp) — failed_attempts

- [GD3Mourner_u9b_wisp · odrzucona próba](checkpoints/U09/CP022/media/failed_attempts/GD3Mourner_u9b_wisp_sheet.webp) — failed_attempts

---

# Gameplay & System Demonstration · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| Funkcja | Status | Jak uruchomić | Dowód |

|---|---|---|---|

| Dungeon Architect (U05) | działa | Scenes/Dungeon/U05_DungeonArchitect.unity → Play | testy PlayMode U05 |

| Sceny GD U09 | eksploracja kamerą, NavMesh; brak rozgrywki | Scenes/Dungeon/U09_*.unity | ujęcia reports/U09/unity |

| Boss arena fazy (U07) | działa w U07_ThroneHall | U07_ThroneHall.unity | testy U07Throne |

| Wideo Play Mode / build U09 | NOT RUN | NOT AVAILABLE | NOT AVAILABLE |

---

# Performance Report · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



NOT RUN: brak pomiarów w intel/performance.json

---

# Cost Tracking & Project Economics · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



Hipotetyczna wartość tokenów ≠ faktyczne wydatki. Faktyczny dodatkowy koszt API: 0.0 PLN. Kumulatywnie (hipot.): 2130.2 PLN. Abonamenty: NOT PROVIDED (właściciel nie podał kosztów abonamentów). Plan Codex odczytany z logu: plus



| Sprint | PLN hipot. | PLN kum. |

|---|---|---|

| S00 | 20.95 | 20.95 |

| S01 | 19.83 | 40.78 |

| S01A | 29.88 | 70.66 |

| ART-004 | 44.75 | 115.41 |

| ART-005 | 37.7 | 153.11 |

| U00+U01 | 41.89 | 195.0 |

| U02-RECOVERY | 136.05 | 331.05 |

| U03 | 88.16 | 419.21 |

| U03F | 131.82 | 551.03 |

| U03-ATLAS | 95.43 | 646.46 |

| U04 | 76.04 | 722.5 |

| U05 | 100.91 | 823.41 |

| U06 | 46.42 | 869.83 |

| U07 | 118.56 | 988.39 |

| U08 | 171.91 | 1160.3 |

| U09 | 969.92 | 2130.22 |



| Sprint | Agent | Model | Żądania | Wejście | Cache read | Cache 5m | Cache 1h | Wyjście | PLN |

|---|---|---|---|---|---|---|---|---|---|

| S00 | codex | gpt-6.2-astra | 73 | 165733 | 6144128 | 0 | 0 | 32614 | 20.95 |

| S01 | codex | gpt-6.2-astra | 46 | 31743 | 8142464 | 0 | 0 | 32613 | 19.83 |

| S01A | codex | gpt-6.2-astra | 85 | 115857 | 10354176 | 0 | 0 | 54691 | 29.88 |

| ART-004 | codex | gpt-6.2-astra | 101 | 162515 | 17905792 | 0 | 0 | 60128 | 44.75 |

| ART-005 | codex | gpt-6.1-sol | 15 | 255826 | 3531136 | 0 | 0 | 5898 | 3.8 |

| ART-005 | codex | gpt-6.2-astra | 77 | 85219 | 14271360 | 0 | 0 | 46052 | 33.9 |

| U00+U01 | claude-code | claude-opus-5-5 | 112 | 234 | 23914043 | 0 | 343517 | 130710 | 41.52 |

| U00+U01 | codex | gpt-6.1-sol | 3 | 1005 | 781056 | 0 | 0 | 938 | 0.37 |

| U02-RECOVERY | claude-code | claude-opus-5-5 | 322 | 662 | 77122773 | 0 | 1151435 | 430488 | 136.05 |

| U03 | claude-code | claude-opus-5-5 | 277 | 560 | 64142733 | 0 | 611809 | 190939 | 88.16 |

| U03F | claude-code | claude-opus-5-5 | 362 | 744 | 85806045 | 0 | 1036933 | 337993 | 131.82 |

| U03-ATLAS | claude-code | claude-haiku-5-5 | 3 | 8 | 16298 | 12763 | 0 | 2726 | 0.01 |

| U03-ATLAS | claude-code | claude-opus-5-5 | 238 | 484 | 56755380 | 0 | 818476 | 271148 | 95.42 |

| U04 | claude-code | claude-haiku-5-5 | 4 | 10 | 44843 | 24946 | 0 | 8926 | 0.03 |

| U04 | claude-code | claude-opus-5-5 | 168 | 340 | 39512641 | 0 | 622968 | 284524 | 76.01 |

| U05 | claude-code | claude-opus-5-5 | 211 | 426 | 46967321 | 0 | 1022465 | 354447 | 100.91 |

| U06 | claude-code | claude-opus-5-5 | 123 | 250 | 28478757 | 0 | 372987 | 133258 | 46.42 |

| U07 | claude-code | claude-opus-5-5 | 266 | 538 | 65091036 | 0 | 1146644 | 339268 | 118.56 |

| U08 | claude-code | claude-opus-5-5 | 508 | 1050 | 117441111 | 0 | 1231923 | 431761 | 171.91 |

| U09 | claude-code | claude-haiku-5-5 | 3 | 8 | 24016 | 20935 | 0 | 4872 | 0.02 |

| U09 | claude-code | claude-opus-5-5 | 2557 | 5280 | 596238833 | 0 | 7919976 | 2707760 | 969.9 |



Koszt wg obszaru: NOT AVAILABLE — logi tokenów nie są tagowane obszarem produkcji

---

# Codebase & Technical Debt · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



Unity 6 URP; dane w ScriptableObject (Runtime), buildery treści w Editor/ i AgentScripts/ (gitignorowane, kopie w tools/unity/u09); grafika: Blender Python (kit NK_*), TRELLIS.2 lokalnie przez gpu_guard; raporty: tools/report_intel.py.



| Obszar | Pliki | Linie |

|---|---|---|

| Unity Runtime C# | 76 | 7813 |

| Unity Editor C# | 22 | 4469 |

| Unity Tests C# | 18 | 2053 |

| Unity builders (copied AgentScripts) | 64 | 7201 |

| Python tools | 171 | 26390 |

| Blender Python | 54 | 12827 |

| Shell/PowerShell | 20 | 497 |

| Godot archive (GDScript) | 64 | 20732 |

| Docs (md) | 159 | 9454 |



Liczba linii nie jest miarą jakości ani postępu funkcjonalnego.

## Systemy

- ArchitectCore + SynergyEvaluator

- BossArena

- StrategyCameraController

- MusicDirector

- CharacterAppearance / Equipment



## Nowe klasy/moduły

- tools/blender/u09_kit.py (moduły NK_*)

- tools/local_ai/u09_mesh_next.py (kolejka TRELLIS z checkpointem)

- tools/blender/u09_color_cut.py

- tools/report_intel.py

- AgentScripts U09Kit/Props/Lod/Throne/Gate/Bridge/Rotunda/Inventory



## Zależności

- brak nowych pakietów Unity; Unity 6 Mesh LOD (wbudowane)



## Dług techniczny

- buildery scen w AgentScripts zamiast Editor/

- Vault8x8R samoprzecinający się wielokąt

- mgła przepaści jako płaszczyzny Unlit

- brak testów automatycznych scen U09



## Skalowalność

- monumenty 80–150k tris z LOD 13–14 poziomów

- kit modułowy na siatce 8/2 m



## Ryzyko regresji

- zmiany materiałów kitu wpływają na sceny U08 (wspólne M_NK_*)



## Refaktoryzacja

- przenieść U09*.cs do Editor/ z testem EditMode budowy scen

---

# QA & Regression · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| Krok | Wynik | Dowód |

|---|---|---|

| editor | PASS | playMode: stopped
; unityVersion: 6000.6.12f1 |

| csharp-compile | PASS | recompile_status completed, failed=false |

| tests-editmode | PASS | 106 passed, 0 failed |

| tests-playmode | PASS | summary: {"total":7,"passed":7,"failed":0,"skipped":0,"inconclusive":0} |

| console | PASS | consoleErrors=0, compilationFailed=false |



| Nazwa | System | Rodzaj | Wynik | Wymaganie |

|---|---|---|---|---|

| NavMesh Brama most→brama | nawigacja | skrypt Unity | PASS 133,3 m PathComplete | U09-ENV-001 |

| NavMesh Sala Tronowa | nawigacja | skrypt Unity | PASS 113,9 m | U09-ENV-002 |

| NavMesh Most | nawigacja | skrypt Unity | PASS 174 m | U09-ENV-003 |

| NavMesh Rotunda | nawigacja | skrypt Unity | PASS PathComplete | U09-ENV-004 |

| Bramka głębokości TRELLIS | pipeline art | automatyczny | 1 FAIL wykryty (GD2-THRONE), 10 PASS | U09-MON |

| Bramka animacji DSM g4 | animacja | Play Mode, metryki na klatkę | PASS dla stanów walki/ruchu (poślizg 0, chwyt ≤0,14 m); stany z wbitym mieczem chwyt śr. ≤0,094 m; 8 klipów/trybów odrzuconych i wymienionych | U09-DSM-GATE |

| Sonda intro tronu DSM | animacja/IK | Play Mode, próbki co 0,5 s | PASS: dłoń główna 0,04–0,10 m od rękojeści, stopy dryf <0,1 m, biodra monotonicznie 13,19→13,45 m | U09-DSM-GATE |

| Cloth DSM: kolejność cząstek mapy swobody | cloth | Play Mode sonda | PASS: błąd 0,0000, 6798 cząstek, 1068 przypiętych | U09-DSM-GATE |

| U09HeadgearTests (equip/unequip/swap, sztywność, odrzucenie skinned/cloth, przyłbica) | equipment | EditMode | PASS 4/4 | U09-EQ-STD |

| Audyt wyposażenia 35 rigów Meshy (korona/głowa/barki p95) | art | Blender pomiar | nakrycia RIGID: 0 PASS / 1 NEAR-RIGID / 15 FAIL; naramienniki: 17 FAIL | U09-EQ-STD |

| Dopasowanie hełmu HERO-TANK (przecięcia trójkątów hełm-ciało, osłonięcie korony) | art | Blender pomiar | PASS: 0 przecięć, korona osłonięta 100 %, szczelina czaszka-hełm mediana 3,3 cm | U09-EQ-STD |

| EQ-GATE HERO-TANK w Unity (obrót głowy, zdjęcie/założenie, walka) | equipment | Play Mode nagranie | PASS (wzrokowo): BEFORE - policzek i dzwon hełmu gną się z szyją i brodą; AFTER - hełm zachowuje kształt, zdjęcie/założenie bez artefaktów, głowa pod spodem kompletna; uwaga: w klipie Attack (silne pochylenie głowy) osłona karku może wchodzić w kołnierz - do oceny | U09-EQ-STD |

| U09HeadPostureTests (limit w dół/w górę, zakres nietknięty, yaw zachowany) | animation | EditMode | PASS 4/4 | U09-HEAD-POSE |

| Audyt pozy 17 postaci × 5 klipów × 5 kontrolerów | animation | Unity pomiar | ORC Idle 38,3° → HERO_SHARED+HeadPosture 11,8° | U09-HEAD-POSE |

| Audyt wysokości (wypalona siatka) 35 Meshy + U03F + Bodies | art | Unity pomiar | Meshy 0,0 % po FixScale; U03F/Bodies ±0,5 % (2 wyjątki trolla) | U09-SCALE |

| RigStrain BEFORE/AFTER 35 modeli (korona/głowa/barki/płyty p95) | art | Unity pomiar | korona 0,102 → 0,000; płyty 0,236 → 0,090; 2 modele: naprawa głowy odrzucona w QA wizualnym | U09-RIG-REPAIR |

| Wideo Play Mode BEFORE/AFTER (8 postaci) | animation | Play Mode nagranie | PASS (wzrokowo): AFTER przodem, wyprostowani, w skali; BEFORE głowy opadają | U09-HEAD-POSE |

| Rozliczenie kredytów Meshy CP020/CP021 | cost | rejestr | PASS: 9 = 3 × animate_model DSM; CP021 127 | U09-CREDITS-9 |



## Odbiór artystyczny i rozgrywka

- Wszystkie sceny i monumenty: ART REVIEW REQUIRED (ocena właściciela)

- Rozgrywka w scenach U09: NOT RUN



## Nieobjęte testami

- test-unity.ps1 dla U09: NOT RUN (na zamknięciu)

- build gracza U09: NOT RUN

- wydajność U09: NOT RUN

---

# Project Risk Register · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| ID | Opis | Obszar | P | Wpływ | Priorytet | Status | Ograniczenie |

|---|---|---|---|---|---|---|---|

| R-01 | Brak vertical slice rozgrywki mimo rosnącej liczby scen | produkcja | wysokie | wysoki | P0 | otwarte | następny sprint: połączony loch + 1 pętla |

| R-02 | Zmienna jakość TRELLIS (płaskie karty, tła, smugi) | grafika | średnie | średni | P1 | ograniczone | bramka głębokości + obowiązkowy przegląd arkusza; zastępstwo kitem |

| R-03 | Wydajność ciężkich scen (monumenty 150k tris, wiele świateł) niezmierzona | technika | średnie | wysoki | P1 | otwarte | Mesh LOD, pomiary scenariuszy U09-PERF |

| R-04 | Lokalne ścieżki w historii Git (30 plików) | prywatność | pewne | niski | P2 | zaakceptowane do decyzji | opis w docs/REPO_PRIVACY.md; przepisanie tylko za zgodą |

| R-05 | Brak pamięci RAM/commit przy zadaniach GPU | infrastruktura | średnie | średni | P1 | ograniczone | kontrola commit ≥ 9 GB, /free ComfyUI, odroczenie bez obniżania jakości |

| R-06 | Materiały o nieustalonych prawach (muzyka Suno) | prawa | niskie | wysoki | P1 | ograniczone | tylko lokalnie, gitignore |

| R-07 | Odsłuch głosów tylko metrykami | audio | wysokie | średni | P2 | otwarte | odsłuch człowieka przed akceptacją |

| R-08 | AgentScripts poza repo — buildery scen zależne od kopii | technika | średnie | średni | P2 | otwarte | kopie w tools/unity/<sprint>/; docelowo Editor/ |

| U09-R-GEOM | Modele image-to-3D mają tkaninę i ozdoby zrośnięte z ciałem; przewiązanie ich do kości kończyn daje „przyklejoną tkaninę” | postacie | wysokie | wysoki | P0 | MITIGATED dla DS; obowiązkowa kontrola dla pozostałych | docs/CHARACTER_GEOMETRY_STANDARD.md: test A/B/C/D, audyt geometrii, osobne siatki tkanin i broni |

| U09-R-DSN-ART | Nowy DS z TRELLIS (jeden widok) przechodzi bramkę geometrii, ale ma mniej detalu i szczuplejszą sylwetkę niż V4 | postacie | średnie | wysoki | P0 | OPEN · ART REVIEW REQUIRED | paleta B; kolejne arkusze w stylu D8 z szeroką pozą; wypiekanie tekstur z dopracowanych widoków (BakeTextureFromViews) |

---

# Decision Log · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| ID | Data | Sprint | Opis | Autor | Status | Uzasadnienie |

|---|---|---|---|---|---|---|

| U09-D1 | 2026-12-09 | U09 | Plansze GD-ENV-001…004 nadrzędnym kierunkiem artystycznym | Game Director + właściciel | zatwierdzona | brief U09 |

| U09-D2 | 2026-12-09 | U09 | Autonomiczne wznawianie zadań produkcyjnych U09 z kontrolą zasobów | właściciel | zatwierdzona | ciągłość produkcji |

| U09-D3 | 2026-12-09 | U09 | Czyszczenie lokalnych ścieżek w bieżących i przyszłych plikach; bez przepisywania historii | właściciel | zatwierdzona | prywatność |

| U09-D4 | 2026-12-09 | U09 | Stały standard raportowania Production Intelligence | właściciel | zatwierdzona | transparentność |

| U09-T1 | 2026-12-09 | U09 | Odrzucenie TRELLIS tronu i kosza-korony, zastąpienie kitem proceduralnym | wykonawca | techniczna, odwracalna | płaska karta / tło w siatce |

| U09-T2 | 2026-12-09 | U09 | Godło posadzki DS w GD3/GD4 jako placeholder | wykonawca | propozycja | brak wiernej referencji |

| U09-D-INT | 2026-12-09 | U09 | Przegląd pośredni GD: DS-RIG ACCEPT_TECH, HUMANMALE ACCEPT_TECH, GD-ENV-001/002/003 REVISE, GD-ENV-004 ACCEPT_DIRECTION/POLISH, MONUMENTS ACCEPT_DIRECTION, REPORTING REVISE_DATA_CONSISTENCY | Game Director + właściciel | zatwierdzona | przegląd pośredni U09 |

| U09-D-ANIM | 2026-12-09 | U09 | Korekta krytyczna: DS-CAPE-V2 REJECT_ART/REWORK, DS-ANIMATION REJECT_ART, DS-SWORD REVISE, CHARACTER-ANIMATIONS GLOBAL_REVIEW, ANIMATION_PIPELINE REWORK; Quality Gate DS/Warrior/Mage | Game Director + właściciel | zatwierdzona | jakość animacji i peleryny niewystarczająca |

| U09-D-DSV4-CAUSE | 2026-12-09 | U09 | Peleryna V4 jako osobna siatka + usunięcie tkaniny z ciała zamiast dalszego strojenia Cloth | Claude Code (wykonawczo, odwracalne) | IMPLEMENTED · ART REVIEW REQUIRED | Test A (bez peleryny) pokazał, że „przyklejona tkanina” pochodzi z ciała, nie z Cloth |

| U09-D-DSV4-RUN | 2026-12-09 | U09 | Bieg DS: Pro Magic „Standing Run Forward” (5,74 m/s) zamiast „great sword run (2)” | Claude Code (wykonawczo, odwracalne) | IMPLEMENTED · ART REVIEW REQUIRED | zmierzone pochylenie tułowia 17,7° vs 30,1° (chód 14,8°) |

| U09-D-RESET | 2026-12-09 | U09 | Reset produkcji postaci: DS-BODY-V4 i DS-CAPE-V4 REJECT_ART; nowy DS od podstaw w Character Factory V2; Animation Factory RETAIN, Unity Cloth RETAIN_TECH, miecz RETAIN_AND_POLISH, koncepcja DS RETAIN_DIRECTION | Właściciel i Game Director | APPROVED (właściciel) | fundamentalne wady geometrii po wielu godzinach napraw (narty pod butami, nogi, tył pancerza, dłonie bez palców, peleryna-koc) |

| U09-D-DSN-REFS | 2026-12-09 | U09 | Spójne referencje sześciu widoków z JEDNEJ generacji FLUX na przewodniku pozy (manekin w pozie A, 3×2) z nośnikami tożsamości DS; 8 kroków Schnell zamiast 4 | Claude Code (wykonawczo, odwracalne) | IMPLEMENTED · ART REVIEW REQUIRED | lokalny FLUX nie ma ControlNet; osobne generacje widoków dają różne projekty; przy 4 krokach odszumianie działa skokowo (0,78 manekin / 0,82 utrata układu) |

| U09-D-DSN-I | 2026-12-09 | U09 | Nowy DS v1 = kandydat I (TRELLIS.2 seed 7, arkusz W8 szersza poza A); rig z palcami, wagi geodezyjne; paleta B jako wariant | Claude Code (wykonawczo, odwracalne) | IMPLEMENTED · ART REVIEW REQUIRED | jedyny kandydat z PASS automatu i wizualnie bez szponów, nart i zrośniętych rąk |

| U09-D-DSM-GATE | 2026-12-10 | U09 | DSM: peleryna refit r3 (lokalny, ze źródła Meshy); własny kontroler AC_U09_DSM; tron = Meshy Chair Sit / Sit to Stand; blok = great sword blocking; bieg = chód ×1,6; przywołanie z mieczem w dłoni; przemowa/rozkaz z mieczem wbitym przy dłoni | Claude Code (wykonawczo, odwracalne) | IMPLEMENTED · ART REVIEW REQUIRED | dyrektywa GD CP19 (animation quality gate); odrzucone klipy łamały chwyt, kolana lub czytelność |

| U09-D-EQ-STD | 2026-12-10 | U09 | Globalny standard wyposażenia: hełm RIGID na Head socket (HeadgearMount), klasy RIGID/SKINNED/CLOTH, EQ-GATE (korona p95 < 1 %), naprawy najpierw Blender, Meshy gdy pod skorupą nie ma głowy; referencje Meshy z podziałem na elementy | Claude Code (wykonawczo, odwracalne) według dyrektywy GD | IMPLEMENTED · ART REVIEW REQUIRED | dyrektywa GD 10.12.2026: hełmy wtopione w geometrię deformowały się z głową; audyt potwierdził 2–43 % rozciągania korony na wszystkich 35 modelach |

| U09-D-RIG-REPAIR | 2026-12-10 | U09 | Automatyczna naprawa sztywnych stref wagami (czaszka/korona/płyty barków) jako krok TYMCZASOWY; wynik jako osobne assety _EQR, źródła nietknięte; wizualne QA per model ma pierwszeństwo nad metryką | Claude Code (wykonawczo, odwracalne) według GD REVIEW CP021 | IMPLEMENTED · ART REVIEW REQUIRED | GD: bez masowej regeneracji 35 modeli; Meshy tylko gdzie brakuje geometrii |

| U09-D-HERO-CTRL | 2026-12-10 | U09 | Wspólny kontroler bohaterów AC_U09_Hero_Shared (Quaternius UAL CC0, root wypalony) + HeadPosture zamiast kontrolera z animacjami orka | Claude Code (wykonawczo, odwracalne) | IMPLEMENTED | klipy SK_OrcMale garbiły wszystkie ludzkie postacie (głowa 38–47° w dół) |

| U09-D-HEIGHT-SRC | 2026-12-10 | U09 | Wysokość postaci mierzona z wypalonej siatki (BakeMesh), nie z bounds renderera; korekta skali roota wszystkich 35 prefabów Meshy do tabeli danych ras | Claude Code (wykonawczo, odwracalne) | IMPLEMENTED · decyzja GD o tabeli kanonicznej | Renderer.bounds nieanimowanego SMR jest ~1,2× za duży |



## Pytania do Game Directora

### GDQ-U09-1 · Emblematy posadzek Mostu i Ossuarium

| Wariant | Opis | Zalety | Wady |

|---|---|---|---|

| A | wierne godła z plansz GD3/GD4 (nowe referencje) | zgodność z planszą | +2 zadania GPU |

| B | wspólny płatek DS | spójna marka | odchylenie od planszy |

| C | osobne godło każdej lokacji z kitu | kontrola | czas modelowania |



Rekomendacja: A

Odłożenie: placeholder zostaje w scenach



### GDQ-U09-2 · Historia Git z lokalnymi ścieżkami

| Wariant | Opis | Zalety | Wady |

|---|---|---|---|

| A | zostawić historię | bez ryzyka | ścieżka profilu w historii |

| B | git filter-repo + force-push | czysta historia | nieodwracalne, zmiana hashy |



Rekomendacja: A do czasu decyzji właściciela

Odłożenie: brak



### GDQ-U09-3 · Priorytet po U09: polerowanie scen czy vertical slice

| Wariant | Opis | Zalety | Wady |

|---|---|---|---|

| A | vertical slice z 2–3 lokacji | weryfikacja wizji gry | sceny mniej dopracowane |

| B | dalsze polerowanie scen | jakość wizualna | brak rozgrywki |



Rekomendacja: A

Odłożenie: rosnące ryzyko R-01

---

# Next Sprint Proposal · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



**U10 (propozycja)** Connected Necropolis Vertical Slice



## Priorytety

- Połączyć 2–3 lokacje GD w loch z grafem progresji

- Drużyna 5 bohaterów przechodzi loch (NavMesh, walka podstawowa)

- DS jako boss w Sali Tronowej z rigiem i fazami



## Zaległości

- pozostałe punkty U09 NOT STARTED



## Blockery

NOT AVAILABLE



## Poprawki

- szkło tronu

- emblematy GD3/GD4

- ornament bramy



## Workflow

- buildery scen do Editor/

- automatyczne wideo Play Mode w raporcie



## Zależności

- U09-CHR-DS: odbiór artystyczny DSM i intro (ACCEPT_ART właściciela) oraz poprawki GD po checkpoint 19



## Deliverables

- scena vertical slice

- wideo przejścia

- pomiary wydajności 5 i 40 bohaterów



## Kryteria odbioru

- przejście bez błędów

- FPS zmierzony

- raport wg standardu



## Ryzyka

- R-01

- R-03

---

# Open Tasks & Blockers · U09



_Wygenerowano 2026-12-10T15:06:14+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| ID | Cel | Status | Pozostało | Zależności / blockery |

|---|---|---|---|---|

| U09-ENV-001 | GD-ENV-001 Brama Upadłych Królów | ART REVIEW REQUIRED | relief, ornament, klify | GD1-RELIEF (referencja istnieje) |

| U09-ENV-002 | GD-ENV-002 Sala Tronowa Wiecznej Zimy | ART REVIEW REQUIRED | przed/po z v1 | NOT AVAILABLE |

| U09-ENV-003 | GD-ENV-003 Most Żałobników | ART REVIEW REQUIRED | emblemat GD3, klify | NOT AVAILABLE |

| U09-ENV-004 | GD-ENV-004 Królewskie Ossuarium Dusz | ART REVIEW REQUIRED | emblemat GD4, VFX | NOT AVAILABLE |

| U09-MON | Monumenty z izolowanych referencji | PARTIAL | GD1-RELIEF, GD3-FUNERARY | kolejka GPU |

| U09-CHR-DS | Rig i animacje Death Sovereign | ART REVIEW REQUIRED | odbiór artystyczny właściciela (ACCEPT_ART) DSM i intro; ewentualne przyciemnienie bazy peleryny po ocenie w świetle tronu | NOT AVAILABLE |

| U09-CHR-HM | HumanMale prawa noga | ACCEPT_TECH_PENDING_REVIEW | potwierdzenie właściciela | NOT AVAILABLE |

| U09-CHR-LEG | Postacie legendarne, moby, elity | IN PROGRESS | indywidualne wyposażenie i bronie; szaty jako osobne siatki Cloth (LDR-HELF/WELF/UNDEAD, CRYPT-002/004/007); rig upiora (własny szkielet), skrzydła gargulca; animacje ceremonialne i społeczne; zachowania AI | NOT AVAILABLE |

| U09-EQ | Modularny ekwipunek MMORPG | IN PROGRESS | MODULAR_HERO: sloty, sockety, zakładanie i zdejmowanie, poziomy Starter→Legendary, 9 klas | NOT AVAILABLE |

| U09-RACE | Poprawki ras | NOT STARTED | całość | decyzja właściciela |

| U09-VO | Głosy i dialogi PL/EN | PARTIAL | Kontynuacja głosów legend i ras PL/EN; odsłuch człowieka (NOT RUN); muzyka w paczce po potwierdzeniu praw | postacie |

| U09-REP | Standard raportowania Production Intelligence | IN PROGRESS | integracja z export-review, wideo, wydajność; automatyczna kontrola spójności statusów (tools/consistency_check.py) działa w report_intel | NOT AVAILABLE |

| U09-PERF | Wydajność scenariuszy | NOT STARTED | całość | postacie w scenach |

| U09-QA | Testy i paczka | PARTIAL | Pełny tools/test-unity.ps1 na koniec sprintu; build standalone; wydajność 5/40 jednostek. | NOT AVAILABLE |

| U09-DSM-GATE | KRYTYCZNA POPRAWKA GD: dopasowanie peleryny DSM + bramka jakości animacji | ART REVIEW REQUIRED | ACCEPT_ART właściciela: peleryna, wybrane animacje, intro v5 | U09-CHR-DS |

| U09-EQ-STD | GLOBAL CHARACTER EQUIPMENT STANDARD: niezależna geometria wyposażenia (hełmy, klasy RIGID/SKINNED/CLOTH, EQ-GATE) | ART REVIEW REQUIRED | P2: wagi nakryć głowy postaci niezdejmowalnych (15 modeli), naramienniki RIGID (17 modeli); P3: kaptury, czaszki; kolejne hełmy bohaterów według nowego pipeline | Meshy (kredyty z planu: 2x image-to-image przód/tył + 1 hełm, 1 multi-image + 1 image-to-3d ciała, 1 hełm, 2 rigi) |

| U09-RIG-REPAIR | GD REVIEW CP021: automatyczna naprawa sztywnych stref (hełmy, korony, czaszka, naramienniki) bez masowej regeneracji 35 modeli | ART REVIEW REQUIRED | Blender: re-rig stawu głowy (3 modele), broda HERO_TANK; niezależne naramienniki i hełmy dla bohaterów/legend/bossów | brak kredytów Meshy (0 zadań) |

| U09-HEAD-POSE | GD REVIEW CP021: nienaturalne pochylenie głowy – kontroler, retargeting, pozy spoczynkowe | IMPLEMENTED · ART REVIEW REQUIRED | ocena właściciela na wideo; ewentualne dostrojenie limitów per postać | NOT AVAILABLE |

| U09-SCALE | GD REVIEW CP021: wysokości i proporcje wszystkich ras w finalnych prefabach Unity, wspólna plansza ze skalą metrową | COMPLETE (technicznie) · decyzja GD potrzebna | po decyzji: ujednolicenie danych ras i ponowne FixScale; audyt proporcji (nogi/barki/głowa) baz ras | NOT AVAILABLE |



## Niewykonane (podsumowanie)

- Szaty i peleryny przywódców i Crypt Lords jako osobne siatki Cloth; indywidualne wyposażenie (Void Lord: szata + broń)

- MODULAR_HERO: sloty i sockety wyposażenia, 9 klas, poziomy Starter→Legendary; drużyna 5 z umiejętnościami

- Audyt i nowe bazowe modele ras (obie płcie) w standardzie Meshy (ONE ART STYLE)

- Rig upiora (własny szkielet), skrzydła gargulca, zachowania AI potworów i elit

- Połączony loch Plac→Brama→Wielka Hala→Most→Ossuarium→Krypta→Sala Tronowa

- Pomiary wydajności 5/40 bohaterów; build Windows U09



## Blockery

NOT AVAILABLE



## Kontrola spójności statusów

Brak wykrytych sprzeczności (tools/consistency_check.py).

---

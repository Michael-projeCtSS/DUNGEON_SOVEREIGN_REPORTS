# Decision Log · U09

_Wygenerowano 2026-12-11T14:39:57+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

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
| U09-D-RIG-GATE-V3 | 2026-12-10 | U09 | Bramka v3 dla napraw wag: żadna strefa sztywna nie może się pogorszyć; szyja przejmuje zgięcie tylko bez wzrostu szczytu | Claude Code (wykonawczo) | IMPLEMENTED · ART REVIEW REQUIRED | GD CP022: korona naprawiona kosztem twarzy |
| U09-D-HEIGHT-SSOT | 2026-12-10 | U09 | Kanoniczna tabela wysokości GD w Data/Races/race_heights.json jako jedyne źródło dla Unity, Blendera, generatorów i raportów | GD (tabela) · Claude Code (wdrożenie) | IMPLEMENTED | dwie niespójne tabele w CP022 |
| U09-D-LATEST-ONLY | 2026-12-10 | U09 | Mr. Mak LATEST ONLY: jeden aktualny raport sprintu, historia wyłącznie na GitHubie | Właściciel | IMPLEMENTED | duplikaty i nieaktualne dane w raportach |
| U09-D-CP023-GD | 2026-12-10 | U09 | GD REVIEW CP023: DS 3,00 m anatomicznie; HERO-TANK-B preferowany; P0 rzeczywista separacja wyposażenia; uczciwe raportowanie metryk | Game Director | zatwierdzona | ocena CP023 8/10 |
| U09-D-MOD | 2026-12-10 | U09 | Bohater modularny: pełne ciało bazowe + osobne części na wspólnym szkielecie, maska ciała per część, ModularOutfit | Claude Code (wdrożenie dyrektywy GD) | IMPLEMENTED · ART REVIEW REQUIRED | GD: nie narzucać osobnego modelu na bohatera |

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


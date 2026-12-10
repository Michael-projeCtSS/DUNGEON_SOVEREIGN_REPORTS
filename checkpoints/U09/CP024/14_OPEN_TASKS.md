# Open Tasks & Blockers · U09

_Wygenerowano 2026-12-10T22:35:37+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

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
| U09-RIG-REPAIR | GD REVIEW CP021: automatyczna naprawa sztywnych stref (hełmy, korony, czaszka, naramienniki) bez masowej regeneracji 35 modeli | ART REVIEW REQUIRED | 13 głów odrzuconych przez bramkę → wagi w Blenderze; docelowo niezależne siatki (broda, korony, naramienniki) | brak kredytów Meshy (0 zadań) |
| U09-HEAD-POSE | GD REVIEW CP021: nienaturalne pochylenie głowy – kontroler, retargeting, pozy spoczynkowe | IMPLEMENTED · ART REVIEW REQUIRED | kontrolery per archetyp (AnimatorOverrideController) | NOT AVAILABLE |
| U09-SCALE | GD REVIEW CP021: wysokości i proporcje wszystkich ras w finalnych prefabach Unity, wspólna plansza ze skalą metrową | COMPLETE (technicznie) · ART REVIEW REQUIRED | ESTIMATE: CRYPT-002…006, CRE-ARMORED-ELITE, CRE-UNDEAD-GUARD; DS 3 m – decyzja GD; BODY-Dwarf (praca innego agenta) | NOT AVAILABLE |
| U09-HELM-TANKB | GD REVIEW CP022 P0-1: hełm HERO-TANK-B nie przebija się przy pochyleniu głowy | ART REVIEW REQUIRED | osobne siatki naramienników i napierśnika (P0-4) | NOT AVAILABLE |
| U09-HEAD-JOINTS | GD REVIEW CP022 P0-3: stawy głowy krasnoluda, gargulca, lodowego konstruktu; rig dwugłowego ogra | ART REVIEW REQUIRED | broda krasnoluda jako osobna siatka | NOT AVAILABLE |
| U09-HEIGHT-SSOT | GD REVIEW CP022: jedno źródło prawdy wysokości ras (M/K), anatomiczna i wizualna | COMPLETE (technicznie) | DS: decyzja GD | NOT AVAILABLE |
| U09-MOD-TANKB | GD REVIEW CP023 P0: rzeczywista separacja wyposażenia – HERO-TANK-B jako wzorzec modularnego bohatera | ART REVIEW REQUIRED | hełm, broda, LOD, WeaponGrip, powielenie na 9 klas | Meshy HERO-TANK-B-BASE (45 kredytów) |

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

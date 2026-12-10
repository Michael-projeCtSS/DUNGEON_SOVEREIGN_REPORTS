# Co nowego · CP023 · U09

_Wygenerowano 2026-12-10T19:27:44+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-10T19:27:44+00:00; poprzedni checkpoint CP022. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- Weryfikacja rig_repair.json: wadliwa naprawa głowy CP022 wycofana, poprawny RigidRegionRepair i bramka v3 (0/35 modeli z gorszą twarzą lub koroną; 19 napraw głowy, 10 napraw płyt)
- HERO-TANK-B: hełm bez przebić przy obrocie, pochyleniu −35° i uniesieniu +30° (36/47/30/36 → 0)
- Stawy głowy LDR-DWARF, CRE-GARGOYLE, CRE-ICE-CONSTRUCT przeniesione w Blenderze; dwugłowy ogr z MultiHeadRig
- Jedno źródło prawdy wysokości (tabela GD, race_heights.json) w Unity, builderach, generatorze Blender i raportach; prefaby ±2 %
- HeadPostureProfile ×5 na 36 prefabach: głowa wolna w Attack/Cast/Hit/Death, API Hold/Release dla dialogu
- Mr. Mak LATEST ONLY: Co nowego, jeden aktualny raport, galerie bez duplikatów

## Naprawione błędy
- Regresja twarzy z CP022 (31/35)
- Martwy link ART-005
- Różnica 0,02 PLN (suma z zaokrąglonych wierszy 2130,22 vs total 2130,20 – teraz suma brana z total)
- Dwie niespójne tabele wysokości

## Nowo wykryte problemy
- TANK-B: rąbek naramiennika i fałdy napierśnika podążają za głową w skrajnych pozach (zrośnięta geometria → osobne siatki)
- Krasnolud: twarz nadal pęka na nosie (broda zrośnięta), naprawa głowy odrzucona przez bramkę
- 13 głów odrzuconych przez bramkę v3 zostaje na wagach źródłowych

## Regresje i odrzucone próby
- CP022: naprawa głowy pogorszyła twarz w 31/35 modeli – wycofana (pokazana w kolumnie CP022 plansz bramki v3)

## Wymaga decyzji właściciela
- DS 3 m: wzrost anatomiczny czy wizualny
- Ocena hełmu HERO-TANK-B i wyników bramki v3 (ART REVIEW REQUIRED)
- ACCEPT_ART należy wyłącznie do właściciela

## Koszt ostatniego checkpointu
91.89 PLN (hipotetyczna wartość tokenów, od CP022). CP023 ≈ 91,89 PLN hipotetycznej wartości tokenów (2222,09 − 2130,20); faktyczny dodatkowy koszt API 0 PLN; Meshy: 0 kredytów (saldo 587)

## Następne zadania
- P0-4: osobne siatki naramienników/napierśnika TANK-B, brody, koron
- Wagi żuchwy w Blenderze dla 13 odrzuconych głów
- Kontrolery animacji per archetyp
- Audyt baz ras (obie płcie)

## Nowe modele, grafiki i nagrania (8)
- [CP023 · Play Mode BEFORE (góra) / AFTER (dół): hełm TANK-B, głowy, profile postawy](media/videos/rigrepair_CP023_BEFORE_AFTER_helmet_heads_posture.mp4) — videos
- [Bramka v3 · obrót głowy: źródło | CP022 (regresja) | CP023 (1/3)](media/comparisons/rigrepair_CP023_RIG_GATE_V3_headturn_1of3.webp) — comparisons
- [Bramka v3 · obrót głowy: źródło | CP022 (regresja) | CP023 (2/3)](media/comparisons/rigrepair_CP023_RIG_GATE_V3_headturn_2of3.webp) — comparisons
- [Bramka v3 · obrót głowy: źródło | CP022 (regresja) | CP023 (3/3)](media/comparisons/rigrepair_CP023_RIG_GATE_V3_headturn_3of3.webp) — comparisons
- [Stawy głowy BEFORE/AFTER: LDR-DWARF, CRE-ICE-CONSTRUCT, CRE-GARGOYLE, LDR-OGRE (dwie głowy)](media/comparisons/rigrepair_CP023_HEAD_JOINTS_BEFORE_AFTER.webp) — comparisons
- [HERO-TANK-B hełm przy ruchu głowy BEFORE/AFTER (obrót, −35°, +30°)](media/comparisons/equipment_EQ_HERO-TANK-B_helmet_headmotion_BEFORE_AFTER.webp) — comparisons
- [Skala ras BEFORE/AFTER · kanoniczna tabela GD (race_heights.json)](media/comparisons/scale_SCALE_races_CP023_BEFORE_AFTER.webp) — comparisons
- [Bohaterowie, przywódcy, stwory · skala BEFORE/AFTER (CP023)](media/comparisons/scale_SCALE_units_CP023_BEFORE_AFTER.webp) — comparisons

# Co nowego · CP048 · U09

_Wygenerowano 2026-12-16T19:17:03+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T19:17:03+00:00; poprzedni checkpoint CP047. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] tools/blender: u09_borin_sculpt.py, u09_borin_skin.py, u09_borin_v3_post.py, u09_borin_helm_open.py, u09_borin_v3_build.sh (pełna odbudowa jednym poleceniem); u09_borin_face.py (UV powiek)
- [Claude] U09BorinRecon v3 (materiały M_BORIN_SKIN/BEARD/HAIR_A, element HELM_OPEN w ModularOutfit, włosy jako osobne obiekty), U09CharStudio (blinkNN, gaze, hairB, helmopen, noshadow, twoside, collar), U09ArmorDiag
- [Claude] PortraitStudio.Step: limit kamer ≤ renderBudget zawsze; PortraitHandle.SetHelmetVisible, PortraitIdentity.portraitHelmet; 2 nowe testy EditMode
- [Claude] Diagnoza czarnych obszarów zbroi: test A/B (cienie wył. / Cull Off) – przyczyną jest cień hełmu i kołnierza, nie dziury ani normalne

## Naprawione błędy
- Borin (kandydat): smugi tekstury na powiekach → UV skóry policzka; pęknięcia brody → fartuchy; szara błyszcząca skóra → ciepły matowy zestaw; włosy w siatce głowy → osobne włosy A/B
- Portrety: przy więcej niż renderBudget portretach High renderowało się więcej kamer niż limit → twardy limit z rotacją

## Tymczasowe (do wymiany)
- Borin v3 jest izolowanym kandydatem – w grze nadal TANK-C-MOD do decyzji właściciela (ART-004)
- Hełm B (otwarta twarz) to propozycja do oceny, nie wybór

## Nowo wykryte problemy
- Broda: przy mocnym otwarciu szczęki (14° w Blenderze) zostają drobne przerwy u dołu; przy 9° w Unity czytelna
- Kąciki ust: odłamki zębów TANK-B widoczne z bliska
- Twarz w hełmie A/B ciemna przez cień hełmu (rozpoznane, nie ukrywamy światłem); propozycja: wypełnienie w portrecie, w świecie bez zmian
- Test limitu portretów nadal na kapsułach; test na prawdziwych modelach – następny krok

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Do oceny (ART REVIEW REQUIRED): Borin v3 zamiast TANK-C-MOD; włosy A czy B; hełm A, B czy C w świecie i w portrecie. Otwarte z CP047: wzorce Gold Standard, dystans IP Króla Śmierci i trolla.

## Koszt ostatniego checkpointu
4.12 PLN (hipotetyczna wartość tokenów, od CP047). CP048 ≈ 4,13 PLN dopisane od raportu CP047 (3497,47 − 3493,34; ESTIMATE – większość pracy CP048 jest już w kwocie 44,41 PLN podanej w CP047, bo obie części szły w jednej sesji; łącznie CP047+CP048 ≈ 48,54 PLN); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (1 bezpłatne pobranie GLB, saldo 270); wartość kumulatywna projektu 3497,47 PLN

## Następne zadania
- [Claude] Alda (bez czekania na decyzję o Borinie): baza ciała, głowa z oczami, powiekami i szczęką, osobne włosy, strój uzdrowicielki, różdżka w dłoni, animacje leczenia
- [Claude] Kesh, Sylwen, Ilmar; laska Ilmara w dłoni zamiast na plecach
- [Claude] Test portretów na prawdziwych modelach (5/20/40 bohaterów) i nagranie 1×

## Nowe modele, grafiki i nagrania (16)
- [CP048 · Borin – twarz v2 → v3](media/unity/cp048_BORIN_BEFORE_AFTER_FACE.webp) — unity
- [CP048 · Borin – profil v2 → v3](media/unity/cp048_BORIN_BEFORE_AFTER_PROFILE.webp) — unity
- [CP048 · Borin – sylwetka v2 → v3](media/unity/cp048_BORIN_BEFORE_AFTER_ARMOR.webp) — unity
- [CP048 · Borin v3 – włosy A/B × hełm A/B/C](media/unity/cp048_BORIN_V3_VARIANTS.webp) — unity
- [CP048 · Borin v3 – powieki 0–100 % i spojrzenie](media/unity/cp048_BORIN_V3_BLINK_GAZE.webp) — unity
- [CP048 · Borin v3 vs Visual Gold Standard](media/unity/cp048_BORIN_V3_VS_GOLD.webp) — unity
- [CP048 · Diagnoza czarnych obszarów zbroi](media/unity/cp048_BORIN_ARMOR_DIAG.webp) — unity
- [CP048 · Borin – obrót głowy v2 → v3](media/unity/cp048_BORIN_HEAD_TURN.webp) — unity
- [CP048 · Borin – mrugnięcie v2 → v3](media/unity/cp048_BORIN_BLINK.webp) — unity
- [CP048 · Borin – szczęka v2 → v3](media/unity/cp048_BORIN_JAW.webp) — unity
- [CP048 · Borin – combat idle v2 → v3](media/unity/cp048_BORIN_COMBAT_IDLE.webp) — unity
- [CP048 · Borin – kamera gry v2 → v3](media/unity/cp048_BORIN_GAME_CAMERA.webp) — unity
- [CP048 · Borin – obrót głowy (MP4)](media/unity/cp048_BORIN_HEAD_TURN.mp4) — unity
- [CP048 · Borin – mrugnięcie (MP4)](media/unity/cp048_BORIN_BLINK.mp4) — unity
- [CP048 · Borin – szczęka (MP4)](media/unity/cp048_BORIN_JAW.mp4) — unity
- [CP048 · Borin – combat idle (MP4)](media/unity/cp048_BORIN_COMBAT_IDLE.mp4) — unity

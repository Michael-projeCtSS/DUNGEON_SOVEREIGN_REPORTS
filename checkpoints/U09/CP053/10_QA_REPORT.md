# QA & Regression · U09

_Wygenerowano 2026-12-17T19:49:23+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

| Krok | Wynik | Dowód |
|---|---|---|
| editor | PASS | playMode: stopped; unityVersion: 6000.6.12f1 |
| csharp-compile | PASS | recompile_status completed, failed=false |
| tests-editmode | PASS | total 192, passed 192, failed 0 (unity command test run --mode editor --timeout 1500); pierwszy przebieg test-unity.ps1 przekroczył limit 600 s |
| tests-playmode | PASS | summary: {"total":5,"passed":5,"failed":0,"skipped":0,"inconclusive":0} |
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
| Bramka v3 sztywnych stref (35 modeli) | rig | metryka + wizualne QA | PASS: 0/35 gorsza twarz/korona (CP022: 31/35) | U09-RIG-REPAIR |
| Przebicia hełmu HERO-TANK-B (4 pozy × 3 kamery) | equipment | metryka + stills | PASS: 36/47/30/36 → 0; wada znana naramiennika | U09-HELM-TANKB |
| U09MultiHeadRigTests | runtime | EditMode | PASS 1/1 | U09-HEAD-JOINTS |
| U09HeadPostureProfileTests | runtime | EditMode | PASS 3/3 | U09-HEAD-POSE |
| U09RaceHeightTests | data | EditMode | PASS | U09-HEIGHT-SSOT |
| Wysokości prefabów vs tabela GD | scale | pomiar wypalonej siatki | PASS ±2 % (bez ESTIMATE/DS/BODY-Dwarf) | U09-HEIGHT-SSOT |
| test-unity.ps1 CP023 | unity | kompilacja + EditMode + PlayMode + konsola | PASS 5/5 (EditMode 125, PlayMode 7, konsola 0) | U09-QA |
| CP024 test-unity.ps1 | całość | Unity CLI | PASS (kompilacja, EditMode 128/128, PlayMode 7/7, konsola 0 błędów) – drugi przebieg | U09-QA |
| CP024 niestabilny test PartyClearsTheNecropolisThroughTheSecretPassage | Architect / symulacja drużyny | PlayMode | FAIL w 1. przebiegu (TIMEOUT drużyny w drodze do bossa), PASS osobno i w 2. pełnym przebiegu – FLAKY: przyczyna niezdiagnozowana; wymaga diagnostyki (GD CP024: nie uznawać za niezwiązany bez sprawdzenia) | U05 |
| CP024 U09ModularOutfitTests | postacie modularne | EditMode | PASS 3/3 (widoczne submeshe, Equip/Unequip/Swap/SetSlot/SetLoadout, prefab wzorcowy) | U09-MOD-TANKB |
| CP024 trzy stany TANK-B MOD w Play Mode | postacie modularne | wizualny | PASS techniczny: bez zbroi 60 000 trójkątów ciała, częściowy 41 307, pełny 17 254; ART REVIEW REQUIRED | U09-MOD-TANKB |
| CP024 DS 3 m na tronie | boss | Play Mode sampler | PASS: stopy na stopniu, dłoń–ostrze 0,22–0,36 m, intro wszystkie stany | U09-CHR-DS |
| CP024 wysokości zapisanych prefabów | skala | skrypt Unity | 31 PASS · 15 PASS ESTIMATE · 7 ESTIMATE · 4 LOCKED · 0 FAIL | U09-HEIGHT-SSOT |
| CP025 diagnoza niestabilnego testu U05 (sonda 60/12/6 fps, timeScale 5) | Architect / symulacja drużyny | PlayMode (sonda tymczasowa, usunięta) | PRZED: 60 fps Cleared, 12 fps TIMEOUT, 6 fps TIMEOUT. Przyczyna: krok symulacji zależny od liczby klatek (agenci NavMesh przy x5 i wolnej klatce robią kroki 0,4–0,5 s i blokują się w przejściach). Pomiar: Time.maximumDeltaTime ogranicza czas NIEskalowany. Poprawka PartyRunner: limit maxStep/timeScale. PO: 60/12/6 fps Cleared (62,8/65,4/65,1 s gry, trasa 162 m). Dowód: reports/U09/data/qa/U05_flaky_diagnosis.json | U05 |

## Odbiór artystyczny i rozgrywka
- Wszystkie sceny i monumenty: ART REVIEW REQUIRED (ocena właściciela)
- Rozgrywka w scenach U09: NOT RUN

## Nieobjęte testami
- build gracza U09: NOT RUN
- wydajność postaci modularnej (116k trójkątów): NOT RUN
- odsłuch: nie dotyczy CP024

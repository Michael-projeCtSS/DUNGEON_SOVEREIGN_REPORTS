# Co nowego · CP029 · U09

_Wygenerowano 2026-12-15T12:48:37+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-15T12:48:37+00:00; poprzedni checkpoint CP028. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] tools/unity/u09/U09RenderAudit.cs – audyt renderu: kamera, URP, światła, współpłaszczyznowe nakładanie trójkątów, duplikaty, tekstury, materiały
- [Claude] tools/unity/u09/U09WorldFix.cs – Geometry (duplikaty + graf konfliktów z kolorowaniem), Separate (pary 2–12 mm do 2 cm), Overlapping (moduły w tej samej objętości), Textures, Lighting, LightingDelta, HallRelight
- [Claude] Scripts/Editor/EnvironmentArtPostprocessor.cs – mapy normalnych po nazwie (dowolne rozszerzenie), mapy danych liniowe, anizotropia 16/8
- [Claude] Scripts/Runtime/Cameras/OcclusionFader.cs (przepisany), OcclusionClass.cs (nowy), GraphicsProfile.cs (nowy; SMAA ×1,5, przywraca asset URP)
- [Claude] Scena U09_Necropolis_World: 298 modułów odsuniętych (maks. 11,6 cm), 1 duplikat usunięty, kamera near 0,3 → 1,0 m, GraphicsProfile, nowe światło; profile postprocesu Gate/Bridge/Rotunda
- [Claude] Testy: U09OcclusionTests (5) – klasyfikacja, schody i posadzki u podnóża biegu, dach i dekoracje, histereza bez mrugania, wspinaczka bez przełączania sufitu
- [Claude] tools/perf/build_perf.py: --cp i --res (wiele rozdzielczości)
- [Claude] Raport: saldo Meshy zweryfikowane (get_balance = 270) i zapisane w rejestrze – panel nie pokazuje już 362

## Naprawione błędy
- Migotanie posadzek, mostów i ścian podczas ruchu kamery (z-fighting) – geometria naprawiona u źródła
- Znikające schody: fader chował biegi schodów, bo ich bryła wystawała ponad głowę drużyny
- Mapy normalnych NecroKit w sRGB (zgięte normalne, migoczące odblaski), mapy MS w sRGB, anizotropia 4
- Saldo Meshy w panelu projektu (362 → 270, zweryfikowane)
- Nadmierna ekspozycja (+1,15…+1,3 EV) i bloom 1,3–1,9 – zredukowane

## Tymczasowe (do wymiany)
- Sala modelowa: Wielka Hala ma poprawione materiały (normalne), światło i stabilną geometrię, ale nadal moduły kitu NK – bez nowych trim sheets i ornamentów (PARTIAL)
- Ukrywanie przez fader jest natychmiastowe (z histerezą), bez płynnego przenikania – płynne zanikanie wymaga shadera z ditheringiem
- Profil postprocesu sali tronowej DSM jest w folderze prywatnym (.gitignore) – zmiana tylko lokalnie

## Nowo wykryte problemy
- Ciepło-zimna równowaga to decyzja artystyczna (misy dusz z koncepcji GD3 mają być niebieskie) – do oceny właściciela
- Pozostałe przenikanie się segmentów sklepień (61 m² par) – do przebudowy modułu Vault w kicie
- Wydajność CPU nadal ograniczona cieniami i liczbą obiektów (patrz pomiar)

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Ocena BEFORE/AFTER migotania i schodów (wideo)
- Wybór AA: SMAA ×1,5 (rekomendacja) vs TAA vs MSAA – plansze 1080p/1440p
- Kierunek światła sali (ciepłe płomienie vs niebieskie misy dusz)
- Integracja orka i trollki Codexa – po jego poprawkach i Twojej akceptacji modeli (ART-004)
- ACCEPT_ART należy wyłącznie do właściciela

## Koszt ostatniego checkpointu
63.27 PLN (hipotetyczna wartość tokenów, od CP028). CP029 ≈ 63,28 PLN hipotetycznej wartości tokenów Claude (2810,79 − 2747,51); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (Claude); Codex: cennik gpt-6.3-astra NOT AVAILABLE; wartość kumulatywna projektu 2810,79 PLN

## Następne zadania
- [Claude] Sala modelowa w wysokim standardzie: trim sheets, ornamenty, nowe moduły posadzki i sklepienia bez przenikania, dekoracje wg koncepcji właściciela
- [Claude] Płynne zanikanie okluzji (dithering), optymalizacja cieni i LOD wg pomiaru
- [Claude] HUD: ikony zdolności, portrety, mapa; zdarzenia walki zsynchronizowane z animacjami
- [Codex] CP004: ubiór osobno, palce, powieki; potem integracja baz orka i trollki

## Nowe modele, grafiki i nagrania (15)
- [CP029 · Migotanie BEFORE CP028 | AFTER CP029](media/comparisons/cp029_CP029_FLICKER_BEFORE_AFTER_3840x1080.mp4) — comparisons
- [CP029 · Schody w górę i w dół z okluzją semantyczną](media/unity/cp029_CP029_STAIRS_UP_DOWN_1080p.mp4) — unity
- [CP029 · Kamera nad posadzką i zoom](media/unity/cp029_CP029_FLOOR_CAMERA_1080p.mp4) — unity
- [CP029 · Walka w Wielkiej Hali (1×)](media/unity/cp029_CP029_HALL_FIGHT_1x_1080p.mp4) — unity
- [CP029 · Kadry walki w Wielkiej Hali](media/unity/cp029_CP029_HALL_FIGHT_FRAMES.webp) — unity
- [CP029 · BEFORE/AFTER: posadzka Wielkiej Hali](media/comparisons/cp029_CP029_BA_FLOOR.webp) — comparisons
- [CP029 · BEFORE/AFTER: schody bramy](media/comparisons/cp029_CP029_BA_STAIRS.webp) — comparisons
- [CP029 · BEFORE/AFTER: schody sali tronowej](media/comparisons/cp029_CP029_BA_THRONE.webp) — comparisons
- [CP029 · Porównanie AA i Render Scale (1440p)](media/comparisons/cp029_CP029_AA_COMPARE_1440p.webp) — comparisons
- [CP029 · Porównanie AA i Render Scale (1080p)](media/comparisons/cp029_CP029_AA_COMPARE_1080p.webp) — comparisons
- [CP029 · Sala modelowa – Wielka Hala, ujęcie 1 (1440p)](media/unity/cp029_CP029_HALL_1_1440p.webp) — unity
- [CP029 · Sala modelowa – Wielka Hala, ujęcie 2 (1440p)](media/unity/cp029_CP029_HALL_2_1440p.webp) — unity
- [CP029 · Sala modelowa – Wielka Hala, ujęcie 3 (1440p)](media/unity/cp029_CP029_HALL_3_1440p.webp) — unity
- [CP029 · Sala modelowa – Wielka Hala, ujęcie 4 (1440p)](media/unity/cp029_CP029_HALL_4_1440p.webp) — unity
- [CP029 · Sala modelowa – Wielka Hala, ujęcie 5 (1440p)](media/unity/cp029_CP029_HALL_5_1440p.webp) — unity

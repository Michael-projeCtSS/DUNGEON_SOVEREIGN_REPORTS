# Co nowego · CP025 · U09

_Wygenerowano 2026-12-11T14:39:57+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-11T14:39:57+00:00; poprzedni checkpoint CP024. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- Nowe ciało bazowe HERO-TANK-C (Meshy obraz → model → rig) w średniowiecznej odzieży bazowej: przeszywanica, spodnie, buty
- Niezależne części: napierśnik, taszki, 2 naramienniki, 2 karwasze, 2 rękawice, 2 nagolenniki, 2 trzewiki – osobne referencje i modele, dopasowanie w Blenderze (tools/blender/u09_tankc_assemble.py)
- Broda Meshy z wąsem, warkoczem i otworem ust osadzona na zmierzonej linii ust; usunięto 433 szare płaty boczne i ściany wewnątrz głowy
- Włosy Meshy z warkoczem z tyłu, dopasowane per oś do czaszki, z czepcem skóry pod spodem (bez łysych plam)
- Hełm dopasowany do nowej głowy; ModularOutfit.hides – włosy chowane, gdy hełm jest założony (test EditMode)
- Rękawice sztywne na dłoni, mankiet łączony z przedramieniem; maska ciała nie ukrywa palców
- Kość żuchwy LowerFace (0,00° odchyłki w klipach bez krzywych szczęki); kości oczu bez automatycznego mapowania
- Unity Mesh LOD dla wszystkich części i hełmu; pomiar trójkątów ciała widocznego: bez zbroi 62 128 / częściowy 45 444 / pełny 37 134
- Kontroler AOC_U09_HeroTank_SS: 7 stanów bojowych, wszystkie PASS w audycie animacji
- Animation Factory: U09AnimQA.cs + qa_report.py – klasyfikacja 312 klipów (rasa/anatomia, klasa, broń, lokomocja, walka, społeczne) i kontrola stóp, kolan, bioder, głowy, chwytu, pętli
- U05 flaky: sonda przy 60/12/6 FPS, przyczyna i poprawka w PartyRunner (limit kroku czasu gry), 3/3 Cleared
- Mr. Mak przebudowany: zakładka na checkpoint (≤ 6 sekcji), panel projektu, biblioteka modeli z renderami Unity przód/bok/tył/3/4
- Rozbieżność salda Meshy wyjaśniona: rejestr zgodny z get_balance (542 → 362)

## Naprawione błędy
- Broda i włosy wycinane z siatki ciała (CP024) → niezależne siatki
- Opadający podbródek i broda w animacjach (automatyczne mapowanie Jaw przez importer Humanoid)
- Włosy przebijające hełm
- Rękawica szarpana przez zaciśniętą pięść (wagi palców) i dziury maski na palcach
- Szara broda w Unity (płaty boczne źródła) i plamista fryzura (mapa normalnych obrazu)
- Maski ciała nie działały dla części z sufiksem Blendera „.001”
- Niestabilny test PlayMode U05 (TIMEOUT przy niskim FPS)
- Saldo Meshy w raporcie niezgodne z kontem

## Tymczasowe (do wymiany)
- Klipy Mixamo „miecz i tarcza” użyte dla młota – docelowo biblioteka animacji młota
- Ciało pod ModularOutfit bez LOD (przebudowa jednej podsiatki z LOD0); części i hełm mają LOD
- Scena U09_ModularGate_C i prefab tylko lokalnie (assety Meshy poza repozytorium publicznym)

## Nowo wykryte problemy
- Sylwetka C mniej masywna niż HERO-TANK-B, twarz inna (nowe ciało bazowe) – wymaga decyzji właściciela
- Drobne ząbki krawędzi czepca włosów przy uszach i skroniach
- Szczelina między bokobrodem a policzkiem
- Audyt animacji: 31 klipów ze stopą pod podłogą, 7 z odwróconym kolanem, 6 z problemem chwytu, 2 FAIL (lokomocja)

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Ocena HERO-TANK-C MOD (ART REVIEW REQUIRED): czy nowe ciało bazowe może zastąpić twarz i proporcje HERO-TANK-B, czy przenieść części na masywniejsze ciało B
- Akceptacja kierunku brody i włosów jako niezależnych siatek przed powieleniem na inne rasy
- ACCEPT_ART należy wyłącznie do właściciela

## Koszt ostatniego checkpointu
172.83 PLN (hipotetyczna wartość tokenów, od CP024). CP025 ≈ 172,83 PLN hipotetycznej wartości tokenów (2493,10 − 2320,27); faktyczny dodatkowy koszt API 0 PLN; Meshy: 180 kredytów (referencje części 9×9, ciało bazowe 30 + rig 6, naramiennik 15, broda 15, włosy 2×9 + 15), saldo 362 (zweryfikowane get_balance 11.12.2026)

## Następne zadania
- Poprawki wzorca C po ocenie: masa sylwetki/twarz B, krawędzie czepca, bokobrody, LOD ciała w ModularOutfit
- 13 odrzuconych głów i lip-sync na kości LowerFace
- Biblioteki animacji młota i naprawa klipów WARN/FAIL z audytu
- Nekropolia połączona (Plac → Brama → Wielka Hala → Most → Ossuarium → Krypta → Sala Tronowa) i vertical slice drużyny 5 bohaterów

## Nowe modele, grafiki i nagrania (6)
- [CP025 · HERO-TANK-C MOD w Play Mode: chód, bieg, cios, czar, trafienie, zmiana części, śmierć](media/videos/modular_c_CP025_MODULAR_TANK_C_states.mp4) — videos
- [HERO-TANK-C MOD · trzy stany (bez zbroi | częściowy | pełny), ta sama kamera i światło](media/comparisons/modular_c_CP025_MODULAR_TANK_C_three_states.webp) — comparisons
- [BEFORE/AFTER: HERO-TANK-B MOD (CP024) → HERO-TANK-C MOD (CP025)](media/comparisons/modular_c_CP025_TANK_B_vs_C_BEFORE_AFTER.webp) — comparisons
- [HERO-TANK-C MOD · głowa: broda, włosy, hełm (przód, 3/4, bok)](media/comparisons/modular_c_CP025_TANK_C_head_closeups.webp) — comparisons
- [Blender: dopasowanie części HERO-TANK-C (stany)](media/comparisons/modular_c_CP025_TANK_C_blender_states.webp) — comparisons
- [Blender: pozy akcji HERO-TANK-C](media/comparisons/modular_c_CP025_TANK_C_blender_action.webp) — comparisons

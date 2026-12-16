# Co nowego · CP049 · U09

_Wygenerowano 2026-12-16T19:53:00+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T19:53:00+00:00; poprzedni checkpoint CP048. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] tools/blender: u09_hero_prep.py (punkty twarzy z siatki i tekstury), u09_hero_face_tex.py (usunięcie namalowanej twardówki), u09_hero_hair.py (wydzielenie włosów + zamykanie otworów), u09_alda_v1_build.sh, face_cfg/alda.json; u09_borin_face.py uogólniony (FACECFG)
- [Claude] U09AldaRecon (Import/Build): kandydat z rozpakowanej kopii PF_U09_HERO_HEALER, pliki CF nietknięte, awatar CF zachowany
- [Claude] U09CharStudio: flagi nohair, jawNN, loadoutXXX (przełącznik F6 zerowany po użyciu); U09BorinClips: kość Jaw po nazwie
- [Claude] Rejestr Visual Gold Standard i audyt źródeł: Alda RECON v1 = TECH_PASS · ART_REVIEW_REQUIRED

## Naprawione błędy
- Alda (kandydat): namalowane oczy → gałki oczne z powiekami; brak szczęki → kość Jaw; włosy wtopione w głowę i szatę → osobna siatka SK_ALDA_HAIR

## Tymczasowe (do wymiany)
- Alda RECON v1 to izolowany kandydat – w grze nadal PF_U09_HERO_HEALER do decyzji właściciela (ART-004)
- Awatar CF zachowany: oczy i szczęka sterowane bezpośrednio kośćmi (awatar kandydata z mapowaniem oczu i szczęki zapadał pozę pod kontrolerem gry)

## Nowo wykryte problemy
- Bez włosów (np. pod kapturem) na szacie widać ślady łat po warkoczach – stan pomocniczy, z włosami niewidoczne
- Różdżka WAND_VIGIL ukryta w torbie przy biodrze w idle (przed i po) – wymaga animacji idle z uniesioną dłonią albo kabury
- Skóra Aldy w studiu chłodna, fioletowo-szara (tekstura CF bez zmian) – ocieplenie w następnej iteracji
- Strój nadal z jednej siatki CF (szata, pas, torby, buty nie są osobnymi elementami)

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Do oceny (ART REVIEW REQUIRED): Alda RECON v1 zamiast obecnej Aldy. Otwarte z CP048: Borin v3, włosy A/B, hełm A/B/C; z CP047: wzorce Gold Standard i ryzyko IP (Król Śmierci, troll).

## Koszt ostatniego checkpointu
39.70 PLN (hipotetyczna wartość tokenów, od CP048). CP049 ≈ 39,70 PLN (3537,17 − 3497,47; ESTIMATE, hipotetyczna wartość tokenów wg cennika API); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (saldo 270); wartość kumulatywna projektu 3537,17 PLN

## Następne zadania
- [Claude] Kesh: twarz U09 + oczy, powieki, szczęka tym samym narzędziem; kaptur i peleryna; dwa sztylety z poprawnym chwytem
- [Claude] Sylwen i Ilmar (laska w dłoni zamiast na plecach); ocieplenie skóry Aldy
- [Claude] Test portretów na prawdziwych modelach (5/20/40) i nagranie 1×

## Nowe modele, grafiki i nagrania (10)
- [CP049 · Alda – twarz PRZED / PO](media/unity/cp049_ALDA_BEFORE_AFTER_FACE.webp) — unity
- [CP049 · Alda – powieki 0–100 %, spojrzenie, szczęka](media/unity/cp049_ALDA_BLINK_GAZE.webp) — unity
- [CP049 · Alda – włosy jako osobna siatka](media/unity/cp049_ALDA_HAIR_SEPARATE.webp) — unity
- [CP049 · Alda – sylwetka PRZED / PO](media/unity/cp049_ALDA_SILHOUETTE.webp) — unity
- [CP049 · Alda – różdżka w dłoni (diagnoza)](media/unity/cp049_ALDA_WAND_DIAG.webp) — unity
- [CP049 · Alda – obrót głowy, mrugnięcie, szczęka](media/unity/cp049_ALDA_HEAD_TURN.webp) — unity
- [CP049 · Alda – obrót głowy (MP4)](media/videos/cp049_ALDA_HEAD_TURN.mp4) — videos
- [CP049 · Alda – mrugnięcie (MP4)](media/videos/cp049_ALDA_BLINK.mp4) — videos
- [CP049 · Alda – szczęka (MP4)](media/videos/cp049_ALDA_JAW.mp4) — videos
- [CP049 · Alda – idle (MP4)](media/videos/cp049_ALDA_IDLE.mp4) — videos

# Co nowego · CP046 · U09

_Wygenerowano 2026-12-16T18:23:21+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T18:23:21+00:00; poprzedni checkpoint CP045. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] Sondy U09CharInventory, U09BossActors, U09CharStudio (to samo światło i kamery dla każdego wariantu)
- [Claude] docs/production/CHARACTER_SOURCE_AUDIT.md + .json: sześć odpowiedzi A1 dla każdego aktora, przyczyna źródłowa twarzy Borina
- [Claude] tools/blender/u09_borin_head.py (przeszczep głowy, cięcie szyi w kołnierzu, kość Jaw) i u09_borin_face.py (spawanie, oczodoły, gałki, powieki + Blink, wagi szczęki)
- [Claude] U09BorinRecon (import Humanoid z Jaw/Eyes, prefab kandydata z zachowaniem zbroi, hełmu, broni i ModularOutfit), U09BorinClips (sekwencje), borin_c4.py (plansze i filmy)
- [Claude] Węzeł CHR-01 w Production Atlas

## Naprawione błędy
- Borin (kandydat): oczy namalowane na skórze → gałki oczne z powiekami; brak kości szczęki → Jaw w awatarze; broda TANK-B rwała się przy ruchu szczęki → gładki gradient wag; fasetowanie głowy (zupa trójkątów) → spawanie

## Tymczasowe (do wymiany)
- Kandydat Borina nie jest jeszcze w świecie gry – czeka na ocenę właściciela (ART-004)

## Nowo wykryte problemy
- Kandydat v2: smugi tekstury na krawędzi powiek, drobne pęknięcia brody, ciemna tęczówka w Unity, szara błyszcząca skóra, krótkie włosy w siatce głowy (osobne włosy – następny krok)
- W hełmie oczy Borina zasłania rondo (hełm bez zmian, kierunek z CP023)
- Pan Kości w grze to model rycerza mrozu (CRE-FROST-KNIGHT), niezgodny z nazwą – decyzja właściciela
- Dyrektywa GD wklejona niekompletnie (urwana w D1 Alda) – reszta fazy D nieznana

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Do oceny właściciela (ART REVIEW REQUIRED): czy kandydat Borina RECON v2 zastępuje TANK-C-MOD w świecie; hełm zamknięty czy z odsłoniętą twarzą; model Króla Śmierci (DSM / DS v4) i Pana Kości (rycerz mrozu / wariant kościany). Otwarte: PD-003, PD-004, PD-005, PD-006, PD-007, PD-009, PD-010, PD-011

## Koszt ostatniego checkpointu
55.00 PLN (hipotetyczna wartość tokenów, od CP045). CP046 ≈ 55,01 PLN hipotetycznej wartości tokenów Claude (3448,93 − 3393,92; ESTIMATE – obejmuje też koniec poprzedniej sesji, jeśli dopisał się w logach); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (MCP nieużywany); wartość kumulatywna projektu 3448,93 PLN

## Następne zadania
- [Claude] Borin v3: osobne włosy, matowy cieplejszy materiał skóry, czyste UV powiek; nagranie w świecie po decyzji właściciela
- [Claude] Faza D: Alda – tożsamość uzdrowicielki (strój i sprzęt jako osobne siatki, twarz z powiekami i szczęką), potem Kesh, Sylwen, Ilmar
- [Codex] metoda oczu i powiek CF09 dostępna również dla bohaterów slice – koordynacja przez VIS_CODEX_SUPPORT

## Nowe modele, grafiki i nagrania (16)
- [CP046 · Borin – twarz PRZED / PO](media/unity/cp046_BORIN_BEFORE_AFTER_FACE.webp) — unity
- [CP046 · Borin – profil PRZED / PO](media/unity/cp046_BORIN_BEFORE_AFTER_PROFILE.webp) — unity
- [CP046 · Borin – zbroja i sylwetka PRZED / PO](media/unity/cp046_BORIN_BEFORE_AFTER_ARMOR.webp) — unity
- [CP046 · Borin – obrót głowy](media/unity/cp046_BORIN_HEAD_TURN.webp) — unity
- [CP046 · Borin – mrugnięcie (Blink)](media/unity/cp046_BORIN_BLINK.webp) — unity
- [CP046 · Borin – szczęka (Jaw)](media/unity/cp046_BORIN_JAW.webp) — unity
- [CP046 · Borin – combat idle](media/unity/cp046_BORIN_COMBAT_IDLE.webp) — unity
- [CP046 · Borin – kamera gry](media/unity/cp046_BORIN_GAME_CAMERA.webp) — unity
- [CP046 · Borin – obrót głowy (film)](media/unity/cp046_BORIN_HEAD_TURN.mp4) — unity
- [CP046 · Borin – mrugnięcie (film)](media/unity/cp046_BORIN_BLINK.mp4) — unity
- [CP046 · Borin – szczęka (film)](media/unity/cp046_BORIN_JAW.mp4) — unity
- [CP046 · Borin – combat idle (film)](media/unity/cp046_BORIN_COMBAT_IDLE.mp4) — unity
- [CP046 · A2 – warianty Borina](media/unity/cp046_A2_BORIN_VARIANTS.webp) — unity
- [CP046 · A2 – bohaterowie U09 vs U08](media/unity/cp046_A2_HEROES_VARIANTS.webp) — unity
- [CP046 · A2 – bossowie](media/unity/cp046_A2_BOSSES_VARIANTS.webp) — unity
- [CP046 · A2 – krasnoludy](media/unity/cp046_A2_DWARF_BASES.webp) — unity

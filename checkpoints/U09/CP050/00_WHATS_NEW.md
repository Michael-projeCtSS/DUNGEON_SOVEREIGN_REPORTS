# Co nowego · CP050 · U09

_Wygenerowano 2026-12-16T20:10:10+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T20:10:10+00:00; poprzedni checkpoint CP049. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] u09_borin_face.py: cięcie oka tylko w warstwie skóry, dopasowanie UV powiek na jednej wyspie UV, opcjonalne zagęszczenie próbkowania, skala eksportu FBX dla rigów SmartRig; face_cfg/kesh.json (pomiar głębi promieniami), u09_kesh_v1_build.sh
- [Claude] U09AldaRecon: Import/Build dla dowolnego bohatera SmartRig (ALDA/KESH/SYLWEN/ILMAR)
- [Claude] U09CharStudio: kadr oczu z prawdziwych kości oczu, ujęcia lewej dłoni i chwytu z bliska; alda_boards.py dla dowolnego bohatera
- [Claude] Rejestr Visual Gold Standard i audyt źródeł: Kesh RECON v1 = TECH_PASS · ART_REVIEW_REQUIRED

## Naprawione błędy
- Kesh (kandydat): namalowane oczy → gałki oczne z powiekami; brak szczęki → kość Jaw

## Tymczasowe (do wymiany)
- Kesh RECON v1 to izolowany kandydat – w grze nadal PF_U09_HERO_ROGUE do decyzji właściciela (ART-004)
- Awatar CF zachowany (jak u Aldy): oczy i szczęka sterowane kośćmi

## Nowo wykryte problemy
- Jasna pionowa smuga na prawym policzku pod okiem kandydata – do diagnozy (geometria/normalne po przebudowie okolic oka)
- Włosy Kesha nie są osobną siatką: czarne włosy i czarny kaptur mają ten sam kolor w teksturze, wydzielenie wymaga ręcznej selekcji
- Kaptur, chusta i pancerz to nadal jedna siatka CF; lewe ostrze blisko uda w idle

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Do oceny (ART REVIEW REQUIRED): Kesh RECON v1 i Alda RECON v1 zamiast obecnych modeli. Otwarte z CP048: Borin v3, włosy A/B, hełm A/B/C; z CP047: wzorce Gold Standard i ryzyko IP (Król Śmierci, troll).

## Koszt ostatniego checkpointu
13.15 PLN (hipotetyczna wartość tokenów, od CP049). CP050 ≈ 13,15 PLN (3550,32 − 3537,17; ESTIMATE, hipotetyczna wartość tokenów wg cennika API); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (saldo 270); wartość kumulatywna projektu 3550,32 PLN

## Następne zadania
- [Claude] Sylwen (łuk, kołczan, sekwencja strzału) i Ilmar (laska w dłoni zamiast na plecach) – to samo narzędzie twarzy
- [Claude] Diagnoza smugi na policzku Kesha; ocieplenie skóry Aldy
- [Claude] Test portretów na prawdziwych modelach (5/20/40) i nagranie 1×

## Nowe modele, grafiki i nagrania (9)
- [CP050 · Kesh – twarz PRZED / PO](media/unity/cp050_KESH_BEFORE_AFTER_FACE.webp) — unity
- [CP050 · Kesh – powieki 0–100 %, spojrzenie, szczęka](media/unity/cp050_KESH_BLINK_GAZE.webp) — unity
- [CP050 · Kesh – dwa sztylety w dłoniach](media/unity/cp050_KESH_DAGGER_DIAG.webp) — unity
- [CP050 · Kesh – sylwetka PRZED / PO](media/unity/cp050_KESH_SILHOUETTE.webp) — unity
- [CP050 · Kesh – obrót głowy, mrugnięcie, szczęka](media/unity/cp050_KESH_HEAD_TURN.webp) — unity
- [CP050 · Kesh – obrót głowy (MP4)](media/videos/cp050_KESH_HEAD_TURN.mp4) — videos
- [CP050 · Kesh – mrugnięcie (MP4)](media/videos/cp050_KESH_BLINK.mp4) — videos
- [CP050 · Kesh – szczęka (MP4)](media/videos/cp050_KESH_JAW.mp4) — videos
- [CP050 · Kesh – idle (MP4)](media/videos/cp050_KESH_IDLE.mp4) — videos

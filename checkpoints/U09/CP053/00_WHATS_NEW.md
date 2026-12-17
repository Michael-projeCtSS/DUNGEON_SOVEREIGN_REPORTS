# Co nowego · CP053 · U09

_Wygenerowano 2026-12-17T19:49:23+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-17T19:49:23+00:00; poprzedni checkpoint CP052. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] Pipeline twarzy (ortho + ray cast, face_cfg/sylwen.json) → izolowany kandydat PF_U09_SYLWEN_RECON_v1 (nie w grze)
- [Claude] tools/blender/u09_bow_live.py: łuk U07 bez cięciwy z zaczepami NOCK_TOP/NOCK_BOTTOM, strzała, kołczan z 7 strzałami (proceduralnie, 0 PLN)
- [Claude] Runtime BowString (prezentacja): fazy spoczynek → strzała w dłoni → naciąg → puszczenie, sterowane wyłącznie pozycją dłoni z animacji; test EditMode
- [Claude] Kalibracja łuku w pozie pełnego naciągu (U09ShotSeq.Calibrate): majdan pionowo, cięciwa po stronie łuczniczki; nagrania z blokadą klatek (Time.captureFramerate) = 1×
- [Claude] Meshy ARM-BOW sprawdzony jako pierwszy: jedna siatka z cięciwą, 1,9 m – wariant B do decyzji

## Naprawione błędy
- Dłonie Sylwen: łańcuch palców pod kością dłoni (kandydat); ClassLoadouts: chwyt przy kostkach dla kandydatów z naprawionym łańcuchem (bohaterowie w świecie bez zmian)

## Tymczasowe (do wymiany)
- Sekwencja strzału działa na kontrolerze demo kandydata (klipy Mixamo Pro Longbow, lokalne); w grze atak łowczyni nadal używa wspólnego klipu miecza – podmiana po akceptacji modelu, z zachowaniem czasu trafienia

## Nowo wykryte problemy
- Palce SmartRig to jeden segment: chwyt przybliżony, w celowaniu palce lewej dłoni proste przed majdanem (prawdziwe kości palców = wspólny pipeline CF, CP058)
- Kołczan proceduralny – prostszy detal niż strój Meshy

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Sylwen RECON v1: ACCEPT_ART / poprawki
- Łuk: A (U07 z żywą cięciwą) czy B (Meshy ARM-BOW po wycięciu cięciwy)
- Bez zmian: Borin v3, Alda v1, Kesh v1, Król Śmierci DSM vs v4, Pan Kości, tożsamość Ilmara

## Koszt ostatniego checkpointu
58.46 PLN (hipotetyczna wartość tokenów, od CP052). CP053 ≈ 58,46 PLN hipotetycznej wartości tokenów (ESTIMATE: różnica kumulatywnych 3657,24 − 3598,78 PLN, cennik API, kurs NBP); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (bez generacji, bez pobrań); kumulatywnie 3657,24 PLN

## Następne zadania
- [Claude] CP054 Ilmar RECON v1: twarz, włosy, laska w dłoni (ta sama naprawa dłoni), pozy rzucania
- [Claude] CP055 Borin v3 polish

## Nowe modele, grafiki i nagrania (9)
- [Sylwen · sekwencja strzału (kluczowe klatki)](media/unity/cp053_SYLWEN_SHOT_SEQUENCE.webp) — unity
- [Sylwen · strzał z łuku 1×](media/videos/cp053_SYLWEN_SHOT_1X.mp4) — videos
- [Sylwen · twarz PRZED / PO](media/unity/cp053_SYLWEN_BEFORE_AFTER_FACE.webp) — unity
- [Sylwen · powieki i spojrzenie](media/unity/cp053_SYLWEN_BLINK_GAZE.webp) — unity
- [Sylwen · chwyt łuku PRZED / PO](media/unity/cp053_SYLWEN_BOW_DIAG.webp) — unity
- [Sylwen · łuk A/B do decyzji](media/unity/cp053_SYLWEN_BOW_OPTIONS.webp) — unity
- [Sylwen · sylwetka PRZED / PO](media/unity/cp053_SYLWEN_SILHOUETTE.webp) — unity
- [Sylwen · obrót głowy PRZED / PO 1×](media/videos/cp053_SYLWEN_HEAD_TURN.mp4) — videos
- [Sylwen · mrugnięcie PRZED / PO 1×](media/videos/cp053_SYLWEN_BLINK.mp4) — videos

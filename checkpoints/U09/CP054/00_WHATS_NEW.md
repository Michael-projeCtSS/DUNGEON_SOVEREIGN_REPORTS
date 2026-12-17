# Co nowego · CP054 · U09

_Wygenerowano 2026-12-17T20:10:22+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-17T20:10:22+00:00; poprzedni checkpoint CP053. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] Bramka kanoniczna ILMAR: sprawdzony klon Codexa (Art/CFMesh/Court: Iris, Sunweave, Meridian) – zakres twarzy/włosów zostaje u Codexa
- [Claude] Nowe komponenty prezentacji: HandGrip (palce przez mięśnie Humanoid), StaffHandIK (IK ręki + nadgarstek), StaffBalance (luźna pięść trzyma pion) + 5 testów EditMode
- [Claude] U09MageKit: buduje izolowany kandydat PF_U09_ILMAR_STAFF_v1; porównane warianty: prawa dłoń, oś kostek, lewa dłoń bez IK, lewa dłoń z IK
- [Claude] U09PoseBoard (macierz póz z prawdziwego Animatora) i pose_media.py (plansze, wideo 1×)

## Naprawione błędy
- Ilmar (kandydat): laska trzymana w pięści zamiast na plecach; dłoń z laską domknięta

## Tymczasowe (do wymiany)
- Kolor kuli (ogień/lód/arkana) to podgląd na planszy, nie VFX gry
- Kandydat nie w grze: kontroler gry AC_U09_Hero_Shared wymaga IK Pass przy integracji (decyzja po akceptacji)

## Nowo wykryte problemy
- Czar 2H: IK trzyma laskę, więc lewa dłoń nie wykonuje gestu oburęcznego
- Tożsamość: model HERO-MAGE to jasnowłosa elfka, dane gry: Ilmar, Człowiek

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Ilmar: laska w lewej pięści (A) czy na plecach jak dziś (B)
- Tożsamość Ilmara: zostaje elfka czy model zgodny z danymi (Człowiek)
- Sylwen RECON v1 i łuk A/B (z CP053)

## Koszt ostatniego checkpointu
25.40 PLN (hipotetyczna wartość tokenów, od CP053). CP054 ≈ 25,40 PLN hipotetycznej wartości tokenów (ESTIMATE: różnica kumulatywnych 3682,64 − 3657,24 PLN, cennik API, kurs NBP); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (laska z istniejącej zbrojowni); kumulatywnie 3682,64 PLN

## Następne zadania
- [Claude] CP055 Borin v3: szczęka 0/25/50/75/100 %, przerwy brody, odłamki zębów, kolizja brody z kołnierzem, obrót głowy
- [Claude] CP056 Alda i Kesh

## Nowe modele, grafiki i nagrania (3)
- [Ilmar · laska PRZED / PO](media/unity/cp054_ILMAR_STAFF_BEFORE_AFTER.webp) — unity
- [Ilmar · macierz póz z laską](media/unity/cp054_ILMAR_POSE_MATRIX.webp) — unity
- [Ilmar · laska w dłoni 1×](media/videos/cp054_ILMAR_STAFF_1X.mp4) — videos

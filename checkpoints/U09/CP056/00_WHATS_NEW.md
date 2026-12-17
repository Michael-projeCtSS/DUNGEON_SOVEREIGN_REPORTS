# Co nowego · CP056 · U09

_Wygenerowano 2026-12-17T20:58:13+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-17T20:58:13+00:00; poprzedni checkpoint CP055. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] u09_hero_face_normals.py: podział długich krawędzi przy oczodole + normalne z powierzchni sprzed zabiegu (UV i tekstura bez zmian)
- [Claude] u09_hero_hair_hue.py: podział włosów po barwie albedo, klasyfikacja włosy/kaptur
- [Claude] u09_hero_skin_warm.py: gradacja tylko skóry głowy i szyi, osobny materiał v1_1
- [Claude] Komponent ArmClearance (+3 testy EditMode); HandGrip dla Aldy
- [Claude] Sztylety Kesh w 10 ujęciach z prawdziwych klipów łotrzyka (ClassLoadouts)

## Naprawione błędy
- Kesh (kandydat): smuga na policzku, włosy zrośnięte z kapturem
- Alda (kandydat): chłodna skóra, otwarta dłoń z różdżką, różdżka w torbie w idle

## Tymczasowe (do wymiany)
- Kandydaci nie w grze; w grze nadal Kesh i Alda z CF

## Nowo wykryte problemy
- Alda: łaty po warkoczach przy kołnierzu nadal widoczne (NOT DONE w CP056)
- Alda: postawa bez zmian (NOT DONE)
- Kesh: lekki namalowany cień pod wewnętrznym kącikiem prawego oka

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Kesh v1.1 i Alda v1.1: ACCEPT_ART / poprawki
- Borin: hełm A/B/C, włosy A/B; v3.1
- Ilmar i Sylwen (CP053–CP054)

## Koszt ostatniego checkpointu
33.56 PLN (hipotetyczna wartość tokenów, od CP055). CP056 ≈ 33,55 PLN hipotetycznej wartości tokenów (ESTIMATE: różnica kumulatywnych, cennik API, kurs NBP); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów; kumulatywnie 3728,94 PLN

## Następne zadania
- [Claude] CP056b/CP057: łaty warkoczy Aldy i postawa; modularność bez dziur
- [Claude] CP058 wspólny pipeline CF z Codexem

## Nowe modele, grafiki i nagrania (3)
- [Kesh · twarz i włosy PRZED / PO](media/unity/cp056_KESH_V11_FACE_HAIR.webp) — unity
- [Kesh · sztylety w klipach gry](media/unity/cp056_KESH_DAGGERS_GAME_CLIPS.webp) — unity
- [Alda · skóra i różdżka PRZED / PO](media/unity/cp056_ALDA_V11_SKIN_WAND.webp) — unity

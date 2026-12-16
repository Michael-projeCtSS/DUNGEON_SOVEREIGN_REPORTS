# Co nowego · CP045 · U09

_Wygenerowano 2026-12-16T17:24:43+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-16T17:24:43+00:00; poprzedni checkpoint CP044. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] PortraitStudio: React(), SetHealth/SetCasting, CanBlink, renderBudget, ręczny krok animatora, kadr z pozy
- [Claude] HUD V2 i stary HUD przekazują HP i rzucanie do portretu
- [Claude] Sonda U09PortraitReact (stany z RenderTexture portretu, A/B, rajd 40) i tablica portrait_board.py
- [Claude] Test U09PortraitBudgetTests (40 portretów, budżet, odświeżanie każdego, brak udawanego mrugania)

## Naprawione błędy
- Portret tanka pokazywał tył głowy (kadr z pozy wiązania zamiast animowanej postawy)

## Tymczasowe (do wymiany)
NOT AVAILABLE

## Nowo wykryte problemy
- Bohaterowie slice nie mają powiek ani kości szczęki – brak mrugania i ruchu ust w portrecie (wymaganie dla Codexa, PORTRAIT_CONTRACT)
- Pomiar budżetu tylko w edytorze z 40 kopiami bohaterów w świecie (ESTIMATE); build NOT RUN

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Bez nowych decyzji. Do oceny właściciela: siła reakcji portretu (czerwień low-HP, poświata rzucania) – ART REVIEW REQUIRED. Otwarte: PD-003, PD-004, PD-005, PD-006, PD-007, PD-009, PD-010, PD-011

## Koszt ostatniego checkpointu
9.05 PLN (hipotetyczna wartość tokenów, od CP044). CP045 ≈ 9,04 PLN hipotetycznej wartości tokenów Claude (3393,92 − 3384,88; logi mogą dopisać resztę sesji przy kolejnym raporcie); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów; wartość kumulatywna projektu 3393,92 PLN

## Następne zadania
- [Claude] Nagranie Play Mode walki z Królem: HUD V2 A/B/C + F6 + reakcje portretów; pomiar HUD V2 w buildzie 1080p/1440p
- [Claude] VIS-A7: przebudowa istniejących ekranów (wynik wyprawy, kartoteka) w systemie V2
- [Codex] powieki/kość szczęki dla bohaterów slice (mruganie, mowa) – po CF-CP005

## Nowe modele, grafiki i nagrania (1)
- [CP045 · Żywe portrety PRZED / PO](media/unity/cp045_CP045_LIVE_PORTRAITS_BEFORE_AFTER.webp) — unity

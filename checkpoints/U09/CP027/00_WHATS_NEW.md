# Co nowego · CP027 · U09

_Wygenerowano 2026-12-14T18:49:54+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-14T18:49:54+00:00; poprzedni checkpoint CP026. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] ArenaGrid: siatka 0,5 m z NavMesh i kolizji, A* 8-kierunkowy, line of sight, AreaEffect (krąg, stożek, wyjście ze strefy)
- [Claude] CombatSim ma dwa poziomy: szczegółowy (przestrzenny) i uproszczony (odległe wyprawy). Wspólne reguły: opóźnienie decyzji zależy od refleksu i wiedzy, szansa błędu od umiejętności i wiedzy, a unik od czasu reakcji wobec rzutu.
- [Claude] Zachowania: tank staje naprzeciw drużyny, łotrzyk wchodzi za plecy celu (cios w plecy tylko od tyłu), strzelcy trzymają 13–15 m z LOS, kapłan stoi 10 m od bossa z LOS do tanka. Zablokowana ścieżka zmienia pozycję, a po 3 próbach DPS zmienia cel. Bohaterowie pilnują many, energii i ewokacji.
- [Claude] Nauka: po porażce wiedza o walce rośnie o 0,3 + 0,1·umiejętność. Skraca to decyzje i zmniejsza błędy (Heroic: xxW – wygrana w 3. podejściu).
- [Claude] HeroClasses: 9 klas i 23 specjalizacje z oryginalnymi nazwami. Każda ma zasób, typ pancerza i broni, główną statystykę, wagi statystyk, talenty oraz umiejętności sygnaturowe, obszarowe, przerywające i obronne.
- [Claude] Loot: 165 przedmiotów w 3 tierach. Kwalifikacja według klasy, specjalizacji, pancerza, broni i statystyki; cel BiS na każdy slot. Rozdział need-before-greed z chciwością bohatera, przeliczanie mocy i HP z ekwipunku, XP i poziomy.
- [Claude] LordPlan: obrońcy dodatkowi, elitarne grupy, uzbrojone pułapki, zestawy mechanik bossów, hojność łupu, faworyzowana klasa, trudność, budżet woli. LordReport: reputacja, dusze, koszt.
- [Claude] PartyRunner w trybie świata: pokoje według nazw z layoutu, prawdziwe bramy otwierane przez warunki (dźwignia, pokonanie Ossuarium, pieczęć, Pan Kości), obrońcy jako modele Meshy. Kamera 2.5D z zoomem i obrotem, wygaszanie ścian i sufitów, atmosfera per sala, streaming sal.

## Naprawione błędy
- Brama: kolizja otwartych wrót miała próg 1,9 m blokujący przejście → przejście z niewidocznymi ościeżami
- Most: brama na końcu stała przed masą miasta-tła → usunięta sylweta w miejscu nowych sal, próg łączący taras
- GroundContact (DSM) rzucał błąd przy instancji w runtime (siatka bez Read/Write) → bezpieczny powrót do stóp
- Test nauki po porażce sprawdza teraz wiedzę o walce zamiast samego refleksu

## Tymczasowe (do wymiany)
- HUD to nadal OnGUI (TECHNICAL PLACEHOLDER) – fantasy HUD w kolejnym CP
- Pan Kości: model FROST_KNIGHT ×1,45 jako zastępstwo (brak dedykowanego modelu kościanego władcy)
- Wnętrza nowych sal z modułów NecroKit; podłogi Ossuarium płaskie, a masy fasady to proste bloki (pod sufitami, wygaszane w kamerze 2.5D)
- Władca w nagraniu: plan „Zrównoważony” z automatyczną polityką woli; nagranie ręcznych decyzji jeszcze nie powstało

## Nowo wykryte problemy
- Balans: na Normal plan Władcy nie zmienia wyniku (0 porażek), Mythic: Król Śmierci nie do pokonania; ekonomia dusz faworyzuje plan bierny – strojenie w CP028
- Wydajność w nowym świecie niezmierzona w buildzie (Play Mode w edytorze ~40–75 FPS przy ×5); test 5/20/40 bohaterów w buildzie: NOT RUN
- Modele Meshy (skórki przeciwników, bohaterowie) są lokalne (gitignore) – na innej kopii repo scena użyje modeli zastępczych

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Ocena nekropolii (skala, tożsamość sal, rytm trasy) i przestrzennej walki
- Czy Pan Kości ma dostać dedykowany model (Codex/Meshy – wspólny budżet 362 kredyty)
- Kierunek balansu Normal/Heroic/Mythic i roli Władcy
- ACCEPT_ART należy wyłącznie do właściciela

## Koszt ostatniego checkpointu
109.51 PLN (hipotetyczna wartość tokenów, od CP026). CP027 ≈ 109,52 PLN hipotetycznej wartości tokenów Claude (2671,49 − 2561,97); faktyczny dodatkowy koszt API 0 PLN; Codex: 191 żądań, cennik gpt-6.3-astra NOT AVAILABLE; Meshy: 0 kredytów w CP027 (Claude), saldo 362

## Następne zadania
- [Claude] Balans trudności i ekonomii Władcy + nagranie ręcznych decyzji Władcy
- [Claude] Build Windows: 5/20/40 bohaterów w nekropolii (FPS, frametime, CPU/GPU, RAM/VRAM, draw calls, tris)
- [Claude] Fantasy HUD (portrety, ikony klas, paski zasobów, castbar bossa, efekty) i dźwięk z istniejących assetów
- [Claude] Symulacja świata MMORPG: roster bohaterów 9 klas, gildie, tworzenie drużyn, wybór lochu według reputacji
- [Codex] Kontynuacja Character Factory w klonie; integracja z main po jego checkpoincie

## Nowe modele, grafiki i nagrania (8)
- [CP027 · Wyprawa przez monumentalną nekropolię (1080p)](media/videos/cp027_CP027_NECROPOLIS_EXPEDITION_1080p.mp4) — videos
- [CP027 · Kadry wyprawy](media/unity/cp027_CP027_EXPEDITION_FRAMES.webp) — unity
- [CP027 · Plany Władcy × trudność](media/unity/cp027_CP027_LORD_STRATEGIES.webp) — unity
- [CP027 · Nekropolia: Przegląd z góry (bez mgły, bez dachów)](media/unity/cp027_overview_top.webp) — unity
- [CP027 · Nekropolia: Wielka Hala od bramy](media/unity/cp027_hall_from_gate.webp) — unity
- [CP027 · Nekropolia: Sanktuarium pieczęci](media/unity/cp027_sanktuarium_top.webp) — unity
- [CP027 · Nekropolia: Ossuarium](media/unity/cp027_ossuarium_top.webp) — unity
- [CP027 · Nekropolia: Krypta → Sala Tronowa](media/unity/cp027_route_krypta_throne.webp) — unity

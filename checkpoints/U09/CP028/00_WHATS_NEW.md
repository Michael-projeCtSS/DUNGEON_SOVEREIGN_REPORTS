# Co nowego · CP028 · U09

_Wygenerowano 2026-12-15T11:05:37+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-15T11:05:37+00:00; poprzedni checkpoint CP027. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] HeroWorld.cs: WorldHero, Guild, LordEconomy, LordDomain (wizyty, przejścia, bramki odblokowań), ExpeditionRecord, dzień świata (kolejki frakcyjne, runy gildyjne, wybór lochu, wyprawa, relacje, spory o łup, wiedza dzielona w gildii, opinia o lochu)
- [Claude] LordPlan: DifficultyRules (Normal/Heroic/Mythic + Mythic+ klucze 1..n, afiksy: ufortyfikowani, tyrania, pośpiech), plan „Rzeźnik”, utrzymanie planu, LordReport z księgą dusz i reputacją
- [Claude] CombatSim: CombatTuning (wspólne stałe balansu), tempo/czas rzucania/enrage z trudności, pułapka trafia te same 2 ofiary na obu poziomach, wydajność uproszczonego poziomu wyrównana z przestrzennym; castTotal dla castbarów; profil czasu symulacji
- [Claude] Loot: wersje przedmiotów Heroic/Mythic (+ilvl, epickie od +8), BiS po bazowym ID; PartyExpedition: ExpeditionRunner (wyprawa bez grafiki na obu poziomach), koszt łupu dla Władcy
- [Claude] FantasyHud.cs + WorldSimDriver.cs (świat na wątku roboczym, migawki dla HUD), NecropolisDirector dodaje je do sceny; kamera bliżej (20 m)
- [Claude] PerfHarness.cs (-dsPerf N w buildzie: grupy po 5 bohaterów walczą w salach nekropolii, kamera rozgrywki i strategiczna, faza bez cieni), tools/perf/build_perf.py pod wspólną blokadą GPU
- [Claude] gpu_guard.py: wspólna blokada ciężkich zadań dla obu kopii roboczych (DUNGEON_SOVEREIGN i DS_CF_U09) + blokady lokalne; zwalnia tylko własne
- [Claude] Testy: U09WorldTests (6) – drużyny z rolami i determinizm, nauka i pamięć, trudność zależna od gearu/umiejętności/mechanik, lepsze wersje łupu, ekonomia nagradza wyzwanie, bramki odblokowań
- [Claude] Mr. Mak: panel projektu zaktualizowany (stan po CP028, dojrzałość AI walki/symulacji/ekonomii/trudności, roadmapa, ryzyka) – usunięta niespójność „po CP023”

## Naprawione błędy
- Mythic był nie do przejścia, a Normal/Heroic zbyt łatwe – teraz zależą od gearu, umiejętności, wiedzy i mechanik (macierz 10 ziaren na komórkę)
- Bierny Władca był najbardziej opłacalny – teraz traci ruch i reputację; rzeź też się nie opłaca
- Poziom uproszczony miał więcej wipe niż przestrzenny (pułapka trafiała wszystkich, ciągłe obrażenia) – poprawione, poziomy zgodne
- Test HeroesLeaveTelegraphedAreasPhysically przypisywał unik stożka do kręgu przy dłuższych walkach – dopasowanie po nazwie zdolności
- Panel projektu Mr. Mak twierdził, że walka i połączony loch nie są rozpoczęte (stan CP023)

## Tymczasowe (do wymiany)
- HUD to IMGUI z proceduralnymi teksturami (funkcjonalny, nie finalna grafika UI); brak ikon zdolności, portretów renderowanych z modeli i mapy świata
- Konkurencyjne lochy używają tego samego układu VerticalSlice (różnią się planem Władcy, reputacją i odblokowaniami)
- Pomiar wydajności: build development (liczniki renderu wymagają development); wartości release NOT RUN

## Nowo wykryte problemy
- Wydajność: ograniczenie CPU (2,1 ms główny wątek przy 40 bohaterach). 7–15 M trójkątów i ~800 rzucających cień obiektów (cienie ≈ 800 draw calls); 1% low 136–160 FPS. Do optymalizacji w CP029: odległość/kaskady cieni, LOD monumentów, instancing.
- Świat graficznie nadal słaby (ciemny, niebieskie światło, puste płaszczyzny) – CP029 World Quality
- Pomiar sesji długiej (10 min) wykonano starszą wersją harnessu (średnie, czas GPU z odrzutami nieważny); w trakcie część minut nakładała się z kompilacją w edytorze

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Ocena kierunku balansu (macierz trudności) i ekonomii Władcy (sezon)
- Ocena funkcjonalnego HUD (układ, czytelność) – czy kierunek wizualny „obsydian + brąz” rozwijać do produkcyjnego UI
- Integracja baz orka/trollki Codexa (CP003) na main – po poprawkach Codexa i decyzji właściciela
- ACCEPT_ART należy wyłącznie do właściciela

## Koszt ostatniego checkpointu
76.03 PLN (hipotetyczna wartość tokenów, od CP027). CP028 ≈ 76,02 PLN hipotetycznej wartości tokenów Claude (2747,51 − 2671,49); faktyczny dodatkowy koszt API 0 PLN; Codex (U09-CF CP003): 92 kredyty Meshy, cennik gpt-6.3-astra NOT AVAILABLE; wartość kumulatywna projektu 2747,51 PLN

## Następne zadania
- [Claude] CP029 World Quality: sala modelowa (Wielka Sala lub Krypta) w wysokim standardzie – materiały PBR, trim sheets, dekoracje, światło bez maskowania mgłą; audyt grafiki URP (cienie, AA, render scale) skoordynowany z Codexem
- [Claude] Optymalizacja wg pomiaru: cienie (odległość, kaskady, rzucające), LOD monumentów, instancing; ponowny build 5/20/40
- [Claude] HUD: ikony zdolności i klas, portrety z modeli, panel budowania i mapa świata; synchronizacja zdarzeń walki z animacjami
- [Codex] CP004: rozdzielenie ubioru, palce, powieki; potem integracja baz orka i trollki we wspólnym systemie ras

## Nowe modele, grafiki i nagrania (6)
- [CP028 · Walka z Królem Śmierci z fantasy HUD (1×)](media/unity/cp028_CP028_HUD_KING_FIGHT_1080p.mp4) — unity
- [CP028 · Kadry HUD w walce](media/unity/cp028_CP028_HUD_FRAMES.webp) — unity
- [CP028 · Fantasy HUD (1920×1080)](media/unity/cp028_CP028_HUD_1080p.webp) — unity
- [CP028 · Macierz trudności](media/unity/cp028_cp028_balance_matrix.webp) — unity
- [CP028 · Sezon Władcy](media/unity/cp028_cp028_lord_season.webp) — unity
- [CP028 · Wydajność buildu Windows](media/unity/cp028_cp028_perf_build.webp) — unity

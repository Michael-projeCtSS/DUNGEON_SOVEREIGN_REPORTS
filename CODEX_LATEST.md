# CODEX · U09-CF CP003

[Pełny raport](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/releases/tag/U09-CF-CP003) · [Galeria](galleries/U09-CF/README.md) · [Dane techniczne](checkpoints/U09-CF/CP003)

[Kod gry](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN/commit/98c14194ed671100c9ea137b39dcd2cd9b23f9c0)

Unity 6000.6.12f1 • PASS kompilacja, 142 EditMode, 7 PlayMode, 0 błędów konsoli. Ostrzeżenie URP o zmniejszeniu cieni dodatkowych świateł w teście projektu. Ocena artystyczna pozostaje otwarta.

Meshy 362 → 270. Zużyto 92 ze 100 kredytów, po 46 na rasę. Zakupy i dodatkowe API 0 zł. Migawka całego U09-CF 95 743 589 tokenów. Stawka Astra NOT AVAILABLE. Hipotetyczna suma znanych wycen projektu 2 708,80 zł.
# Co nowego · CP003 · U09-CF



_Wygenerowano 2026-12-15T10:08:29+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



Aktualizacja 2026-12-15T10:08:29+00:00; poprzedni checkpoint CP002. LATEST ONLY: stan bieżący, historia w repozytorium raportów.



## Wykonano od poprzedniego checkpointu

- Dwa nowe modele Meshy. Ork 2,20 m i trollka 2,40 m mają osobne oczy, trzy poziomy detalu ciała i sztywne karwasze na obu przedramionach.

- Po przebudowie siatki liczba wierzchołków w drugim od dołu pasie wysokości trollki wzrosła z 30 do 2 954. Przywróciło to kształt łydek i stawów.

- W Unity nagrano 18 sekund próby ruchu i 12 sekund potyczki. CombatSim i EncounterView z CP027 obsłużyły pięciu bohaterów i dwa szkielety. Wygrana po 8 s, 39 zdarzeń.



## Naprawione błędy

- Po przebudowie siatki liczba wierzchołków w drugim od dołu pasie wysokości trollki wzrosła z 30 do 2 954. Przywróciło to kształt łydek i stawów.



## Tymczasowe (do wymiany)

- Próba wyposażenia obejmuje wyłącznie karwasze. Profile z CP027.



## Nowo wykryte problemy

- Ubranie jest częścią siatki. Anatomia pod nim nie jest potwierdzona. Palce są zbyt blisko siebie, trollka ma tylko łańcuchy kciuka i środkowego palca. Chwyt pozostaje otwarty.

- Przy mruganiu widać jasne ślady na brzegach powiek, zwłaszcza u trollki. Spojrzenie nadal jest zbyt szerokie. JawFlex nie wystarcza do mowy. Szyja i uszy mają lokalne przejścia koloru.

- Klipy w miejscu nie mierzą poślizgu podczas marszu w świecie. Do poprawy przejścia, praca rąk bez rekwizytów i upadek trollki. Test na właściwej mapie nekropolii i build NOT RUN.



## Regresje i odrzucone próby

NOT AVAILABLE



## Wymaga decyzji właściciela

- Obie referencje dopuszczone do produkcji. Oceń sylwetki, twarze i ruch niezależnie. Brak ACCEPT_ART modeli.



## Koszt ostatniego checkpointu

NOT AVAILABLE (brak wpisu poprzedniego checkpointu w data/checkpoints.json). Meshy 362 → 270. Zużyto 92 ze 100 kredytów, po 46 na rasę. Zakupy i dodatkowe API 0 zł. Migawka całego U09-CF 95 743 589 tokenów. Stawka Astra NOT AVAILABLE. Hipotetyczna suma znanych wycen projektu 2 708,80 zł.



## Następne zadania

- Rozdzielić warstwę ubioru i odbudować brakujące powierzchnie. Rozdzielić palce i poprawić stawy przed dopasowaniem sprzętu.

- Domknąć powieki, usunąć resztki dawnej tekstury oka i zweryfikować mimikę w ruchu.

- Sprawdzić kontakt stóp i nadgarstków w przejściach na mapie. Warianty włosów i kolejne rasy po ustabilizowaniu baz.



## Nowe modele, grafiki i nagrania (40)

- [Ork • Referencja i model Unity](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcCompare.jpg) — characters

- [Ork • Przód](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_Orc0.jpg) — characters

- [Ork • Bok](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_Orc90.jpg) — characters

- [Ork • Tył](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_Orc180.jpg) — characters

- [Ork • Trzy czwarte](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_Orc35.jpg) — characters

- [Ork • Twarz](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcFace.jpg) — characters

- [Ork • Profil](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcProfile.jpg) — characters

- [Ork • Domknięcie powiek](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcBlink.jpg) — characters

- [Ork • Stopy](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcFeet.jpg) — characters

- [Ork • Dłoń](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcHand.jpg) — characters

- [Ork • Z karwaszami](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcKit.jpg) — characters

- [Ork • Karwasz](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcBracer.jpg) — characters

- [Ork • Pierwsze powieki](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcBefore.jpg) — characters

- [Ork • Meshy • oryginalny GLB](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcSource.jpg) — characters

- [Ork • Blender • po redukcji](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcBlender.jpg) — characters

- [Ork • Unity • LOD0](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcUnity.jpg) — characters

- [Ork • Unity • LOD1](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcGameplay.jpg) — characters

- [Ork • Pierwsza redukcja](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_OrcDistribution.jpg) — characters

- [Trollka • Referencja i model Unity](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollCompare.jpg) — characters

- [Trollka • Przód](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_Troll0.jpg) — characters

- [Trollka • Bok](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_Troll90.jpg) — characters

- [Trollka • Tył](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_Troll180.jpg) — characters

- [Trollka • Trzy czwarte](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_Troll35.jpg) — characters

- [Trollka • Twarz](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollFace.jpg) — characters

- [Trollka • Profil](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollProfile.jpg) — characters

- [Trollka • Domknięcie powiek](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollBlink.jpg) — characters

- [Trollka • Stopy](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollFeet.jpg) — characters

- [Trollka • Dłoń](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollHand.jpg) — characters

- [Trollka • Z karwaszami](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollKit.jpg) — characters

- [Trollka • Karwasz](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollBracer.jpg) — characters

- [Trollka • Pierwsze powieki](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollBefore.jpg) — characters

- [Trollka • Meshy • oryginalny GLB](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollSource.jpg) — characters

- [Trollka • Blender • po redukcji](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollBlender.jpg) — characters

- [Trollka • Unity • LOD0](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollUnity.jpg) — characters

- [Trollka • Unity • LOD1](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollGameplay.jpg) — characters

- [Trollka • Pierwsza redukcja](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_TrollDistribution.jpg) — characters

- [Sprint orka • przed](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_SprintStart.jpg) — characters

- [Sprint orka • po](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/blob/main/galleries/U09-CF/characters/cp003_SprintEnd.jpg) — characters

- [Ruch i zmiana wyposażenia • 18 s](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/releases/download/U09-CF-CP003/Motion.mp4) — unity

- [Potyczka w Play Mode • 12 s](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/releases/download/U09-CF-CP003/Combat.mp4) — unity

---

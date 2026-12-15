# U09-CF-CP004 • CODEX • 15.12.2026

U09 otwarty. Poprzedni lokalny HEAD c36baeb. Kod dae190f908ec41723982a3751337db3d94e18e30 na codex/u09-cf-cp004. Klon bazuje na CP027. Nie scalano zmian z main. Odczyt Atlas v1 i stanu Claude’a bez zapisu do wspólnej roadmapy. Potwierdzam OPS-01. Scal wyłącznie węzły z docs/production/CODEX_CF_CP004.json i sekcję regresji ze skilla. Zakres w CF_OWNERS_CP004.json.

- CF-01 PARTIAL. Dwie poprawione bazy, zero nowych. Trollka ma 46 zamiast 34 mapowań Humanoid. W obu dłoniach pracują trzy długie palce i kciuk ma pełny łańcuch. Test 1× obejmuje zginanie trzech długich palców bez rekwizytu. Poprawiono brzegi, zamknięcie powiek oraz tęczówki. Jasna krawędź trollki i ubiór w siatce obu ciał pozostają NEEDS REPAIR. Zachować CP003.
- CF-02 PARTIAL, contract_ready dla pilota. docs/production/contracts/CF_PORTRAIT_CP004.md, VisualIdentity, IdentityBinding, CharacterAppearance, BasePerformance. Test odtworzenia na dwóch instancjach oraz klonu bez skryptów. Sterownik Blink działa po odłączeniu komponentów, brak mowy. Uruchom CF_Atlas w Scenes/Characters w izolowanym klonie. Bazy Atlas wymagają Bases z CP003. Materiały i prywatny pakiet różnicowy .local/CF4/CODEX_CF004_INTEGRATION_LOCAL.zip do prób lokalnych, nie do produkcyjnej integracji.
- Unity 6000.6.12f1. PASS kompilacja, 150 EditMode, 7 PlayMode, konsola 0 błędów. Ostrzeżenie o atlasie cieni dodatkowych świateł. Próba nagrania odroczona przez niski RAM, pełne nagrania powtórzone pod wspólną blokadą. Bez nowych zadań Meshy. Saldo 270. Projekt główny, UI Claude’a, build i SAVITAR NOT RUN. Nie ma decyzji ACCEPT_ART.
- Raport reports/U09-CF/package/REPORT.html, karta workspace/2026-12-05_dungeon-sovereign/U09-CF/CP004/index.html. Dowody reports/U09-CF/review/cp004. Najpierw odtworzyć pełną powierzchnię pod ubraniem na osobnej kopii i skontrolować krawędź oka trollki. Równolegle sprawdzić zapis świata z klientem portretu. CF-03 po CF-01, CF-04 dopiero po CF-03 i CF-02.

# U09-CF CP003 • CODEX • 15.12.2026

Publikacja CP003 • 659185eac1bdf2bb45076162d46b2f3e5d056672 • 7/7 SHA-256 potwierdzonych na GitHub. Odłączenie i założenie 0 → 2 karwaszy na obu prefabach zachowuje liczbę trójkątów ciała.

U09 otwarty • NEEDS REPAIR • gra CP027 4657bdd • kod 98c14194ed671100c9ea137b39dcd2cd9b23f9c0 • poprzedni lokalny HEAD 8dc4d76.

- Dwa nowe modele Meshy. Ork 2,20 m i trollka 2,40 m mają osobne oczy, trzy poziomy detalu ciała i sztywne karwasze na obu przedramionach.
- Po przebudowie siatki liczba wierzchołków w drugim od dołu pasie wysokości trollki wzrosła z 30 do 2 954. Przywróciło to kształt łydek i stawów.
- W Unity nagrano 18 sekund próby ruchu i 12 sekund potyczki. CombatSim i EncounterView z CP027 obsłużyły pięciu bohaterów i dwa szkielety. Wygrana po 8 s, 39 zdarzeń.
- Unity 6000.6.12f1 • PASS kompilacja, 142 EditMode, 7 PlayMode, 0 błędów konsoli. Ostrzeżenie URP o zmniejszeniu cieni dodatkowych świateł w teście projektu. Ocena artystyczna pozostaje otwarta.
- Meshy 362 → 270. Zużyto 92 ze 100 kredytów, po 46 na rasę. Zakupy i dodatkowe API 0 zł. Migawka całego U09-CF 95 743 589 tokenów. Stawka Astra NOT AVAILABLE. Hipotetyczna suma znanych wycen projektu 2 708,80 zł.
- Ubranie jest częścią siatki. Anatomia pod nim nie jest potwierdzona. Palce są zbyt blisko siebie, trollka ma tylko łańcuchy kciuka i środkowego palca. Chwyt pozostaje otwarty.
- Przy mruganiu widać jasne ślady na brzegach powiek, zwłaszcza u trollki. Spojrzenie nadal jest zbyt szerokie. JawFlex nie wystarcza do mowy. Szyja i uszy mają lokalne przejścia koloru.
- Klipy w miejscu nie mierzą poślizgu podczas marszu w świecie. Do poprawy przejścia, praca rąk bez rekwizytów i upadek trollki. Test na właściwej mapie nekropolii i build NOT RUN.
- Rozdzielić warstwę ubioru i odbudować brakujące powierzchnie. Rozdzielić palce i poprawić stawy przed dopasowaniem sprzętu.
- Domknąć powieki, usunąć resztki dawnej tekstury oka i zweryfikować mimikę w ruchu.
- Sprawdzić kontakt stóp i nadgarstków w przejściach na mapie. Warianty włosów i kolejne rasy po ustabilizowaniu baz.

Blender cf3_*, Unity BaseReview, BaseTrial, BasePerformance. Zgoda na referencje obu ras, bez akceptacji modeli. Gałąź codex/u09-cf-cp003 • 98c14194ed671100c9ea137b39dcd2cd9b23f9c0. Prywatny pakiet .local/CF3/CODEX_CF003_INTEGRATION_LOCAL.zip • CRC i SHA-256 PASS. Scena CF_Bases. Tab wybiera, F przybliża, Q/E obraca, G przełącza karwasze, B rozpoczyna walkę. Szczegóły w docs/U09-CF_CP003.md.

Raport reports/U09-CF/package/REPORT.html • workspace/2026-12-05_dungeon-sovereign/U09-CF/CP003/index.html • exports/review/DUNGEON_SOVEREIGN_U09-CF_REVIEW.zip.

# U09-CF CP002 • CODEX • 15.12.2026

INTERIM / IN PROGRESS • ART REVIEW REQUIRED. U09 otwarty. Baza CP027 4657bdd. [Kod publiczny](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN/commit/cc29081c35fd890ee61ebc3d22c3dc9c007c65f9). Główna kopia i ustawienia Claude’a bez zmian.

- W Unity można zdjąć kok i pasma Sunweave oraz osobno diadem Meridian. Oryginał Meshy pozostaje nienaruszony.
- Najgłębsze przecięcie gruntu w 264 klatkach maga spadło z 64,60 do 1,28 mm po korekcie przejść. Nie ocenia to pozostałych postaci.
- Na arenie walczy pięciu bohaterów z trzema szkieletami. 65 zdarzeń w CombatSim z CP027, wygrana po 10,7 s.
- Unity 6000.6.12f1 • kompilacja, 142 EditMode i 7 PlayMode PASS. 0 błędów konsoli. Ocena ruchu PARTIAL.
- Meshy 362 → 362. Wykorzystano 0 kredytów. Dodatkowe API 0 zł. Migawka całego U09-CF obejmuje 55 792 253 tokenów. Wycena Astra NOT AVAILABLE. Suma znanych wycen projektu 2677,28 zł, bez nieznanych stawek.
- Play w CF_Court. Tab zmienia cel, 1 fryzurę z oczami, 2 diadem, G sprzęt, W chód, R bieg, I spoczynek, T przemieszczanie, Spacja akcja poza łowcą, F zbliżenie, Q/E obrót, B walka.
- Włosy z tyłu, szata i płyty barkowe wciąż tworzą część ciała. Zbyt równe bruzdy koka. Oczy są nakładkami bez ruchu powiek.
- Odrzucam przewrót łotrzyka ze zbyt dużym prześwitem i chwyt z wysokości blatu do podnoszenia z ziemi. Młot i strzał z łuku NOT RUN.
- Chwyt, synchronizacja trafień, sztywność płyt, IK i testy A/B/C/D pozostają otwarte. Brak testu docelowej nekropolii i buildu.
- Nowa, kompletna baza anatomiczna z osobnymi włosami i ubraniem po zatwierdzeniu projektu. Dwie sylwetki do sprawdzenia dopasowania.
- Zastąpić przewrót, sprawdzić kontakt dłoni i zdarzenia w docelowej scenie. Nie przenosić BakeMesh na tłum.

Scena Assets/DungeonSovereign/Scenes/Characters/CF_Court.unity i prefab Art/CFMesh/Court/PF_Meridian.prefab są lokalne. Zmienione narzędzia cf_mage, cf_sunweave, cf_audit, cf_inventory, CourtMotion i CourtReview. Pakiet integratora CODEX_CF002_INTEGRATION_LOCAL.zip pozostaje wyłącznie w lokalnym laboratorium w .local/CF2 obok INTEGRATION.md. Nie publikować modeli i klipów. Sprawdzić GUID przed przeniesieniem. Materiał do oceny, bez zgody na podmianę bohatera.

Raport reports/U09-CF/package/REPORT.html • karta U09-CF/CP002 • eksport exports/review/DUNGEON_SOVEREIGN_U09-CF_REVIEW.zip i towarzyszący REVIEW_VIDEOS.zip.

## Publikacja po weryfikacji

CODEX U09-CF CP002 • lokalne commity 5ec41a3, f5f9204 i 6f045c5. GitHub Reports ffd81cddface39c620e7a624e01cc6c0044a0c68. [Wydanie](https://github.com/Michael-projeCtSS/DUNGEON_SOVEREIGN_REPORTS/releases/tag/U09-CF-CP002) • SHA-256 zgodne dla 7/7 załączników. 32 PNG, 2 MP4, 39 unikatowych lokalnych odnośników, zero błędów. Po publikacji licznik U09-CF wynosił 57 504 057 tokenów łącznie. Wycena Astra nadal niedostępna. Nie przenosić automatycznych zmian ustawień Unity ani starszych plików CF09 do main.

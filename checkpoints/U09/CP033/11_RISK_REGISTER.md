# Project Risk Register · U09

_Wygenerowano 2026-12-16T08:15:30+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

| ID | Opis | Obszar | P | Wpływ | Priorytet | Status | Ograniczenie |
|---|---|---|---|---|---|---|---|
| R-01 | Brak vertical slice rozgrywki mimo rosnącej liczby scen | produkcja | wysokie | wysoki | P0 | zamknięte | CP026–CP028: pętla walki, połączona nekropolia, świat bohaterów i ekonomia lorda |
| R-02 | Zmienna jakość TRELLIS (płaskie karty, tła, smugi) | grafika | średnie | średni | P1 | ograniczone | bramka głębokości + obowiązkowy przegląd arkusza; zastępstwo kitem |
| R-03 | Wydajność ciężkich scen (monumenty 150k tris, wiele świateł) niezmierzona | technika | średnie | wysoki | P1 | ograniczone | CP028: pomiar w buildzie Windows 5/20/40 bohaterów (perf_build_cp028.json) |
| R-04 | Lokalne ścieżki w historii Git (30 plików) | prywatność | pewne | niski | P2 | zaakceptowane do decyzji | opis w docs/REPO_PRIVACY.md; przepisanie tylko za zgodą |
| R-05 | Brak pamięci RAM/commit przy zadaniach GPU | infrastruktura | średnie | średni | P1 | ograniczone | kontrola commit ≥ 9 GB, /free ComfyUI, odroczenie bez obniżania jakości |
| R-06 | Materiały o nieustalonych prawach (muzyka Suno) | prawa | niskie | wysoki | P1 | ograniczone | tylko lokalnie, gitignore |
| R-07 | Odsłuch głosów tylko metrykami | audio | wysokie | średni | P2 | otwarte | odsłuch człowieka przed akceptacją |
| R-08 | AgentScripts poza repo — buildery scen zależne od kopii | technika | średnie | średni | P2 | otwarte | kopie w tools/unity/<sprint>/; docelowo Editor/ |
| U09-R-GEOM | Postacie Meshy mają wyposażenie zrośnięte z ciałem; cięcie gotowego modelu na części daje poszarpane krawędzie, dziury i cienkie płetwy (GD CP024) | postacie | wysokie | wysoki | P0 | otwarte | nowy pipeline GD CP024: ciało bazowe + niezależnie generowane/modelowane części dopasowane w Blenderze; najpierw wzorcowy krasnolud |
| U09-R-DSN-ART | Nowy DS z TRELLIS (jeden widok) przechodzi bramkę geometrii, ale ma mniej detalu i szczuplejszą sylwetkę niż V4 | postacie | średnie | wysoki | P2 | CLOSED · DSN v1 zarchiwizowany decyzją właściciela (DSM aktualny) | paleta B; kolejne arkusze w stylu D8 z szeroką pozą; wypiekanie tekstur z dopracowanych widoków (BakeTextureFromViews) |
| U09-R-FLAKY | Niestabilny test PlayMode U05 PartyClearsTheNecropolisThroughTheSecretPassage (TIMEOUT w 1 z 3 przebiegów CP024) | QA | średnie | średni | P2 | zamknięte (CP025: zdiagnozowane i naprawione; potwierdzać w kolejnych pełnych przebiegach) | CP025: przyczyna = krok symulacji zależny od FPS przy przyspieszeniu x5; poprawka PartyRunner maxStep/timeScale; sonda 60/12/6 fps: 3/3 Cleared (reports/U09/data/qa/U05_flaky_diagnosis.json) |
| R-12 | Migotanie świata (z-fighting) i znikające schody przy ruchu kamery | grafika | wysokie | wysoki | P0 | ograniczone | CP029: audyt trójkątów, deterministyczna naprawa geometrii (−98%), kontrakt importu tekstur, fader semantyczny z histerezą + 5 testów |
| U09-R-ATLAS | Atlas ma 114 węzłów – ryzyko rozproszenia i „deklaracji ukończenia” po pierwszej implementacji | produkcja | średnie | wysoki | P1 | ograniczone | 1–3 gotowe węzły na CP, TECH_PASS tylko z dowodami z gry, ART_REVIEW/ACCEPT_ART osobno; graph.py check przed raportem |
| U09-R-VOICE | Głosy TTS bez odsłuchu właściciela; tylko część postaci ma nagrania | audio | wysokie | średni | P2 | otwarte | fallback napisów, PD-007, rejestr profili głosu (AUD-03) |

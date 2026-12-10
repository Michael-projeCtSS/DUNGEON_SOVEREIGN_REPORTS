# Project Risk Register · U09

_Wygenerowano 2026-12-10T14:11:06+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

| ID | Opis | Obszar | P | Wpływ | Priorytet | Status | Ograniczenie |
|---|---|---|---|---|---|---|---|
| R-01 | Brak vertical slice rozgrywki mimo rosnącej liczby scen | produkcja | wysokie | wysoki | P0 | otwarte | następny sprint: połączony loch + 1 pętla |
| R-02 | Zmienna jakość TRELLIS (płaskie karty, tła, smugi) | grafika | średnie | średni | P1 | ograniczone | bramka głębokości + obowiązkowy przegląd arkusza; zastępstwo kitem |
| R-03 | Wydajność ciężkich scen (monumenty 150k tris, wiele świateł) niezmierzona | technika | średnie | wysoki | P1 | otwarte | Mesh LOD, pomiary scenariuszy U09-PERF |
| R-04 | Lokalne ścieżki w historii Git (30 plików) | prywatność | pewne | niski | P2 | zaakceptowane do decyzji | opis w docs/REPO_PRIVACY.md; przepisanie tylko za zgodą |
| R-05 | Brak pamięci RAM/commit przy zadaniach GPU | infrastruktura | średnie | średni | P1 | ograniczone | kontrola commit ≥ 9 GB, /free ComfyUI, odroczenie bez obniżania jakości |
| R-06 | Materiały o nieustalonych prawach (muzyka Suno) | prawa | niskie | wysoki | P1 | ograniczone | tylko lokalnie, gitignore |
| R-07 | Odsłuch głosów tylko metrykami | audio | wysokie | średni | P2 | otwarte | odsłuch człowieka przed akceptacją |
| R-08 | AgentScripts poza repo — buildery scen zależne od kopii | technika | średnie | średni | P2 | otwarte | kopie w tools/unity/<sprint>/; docelowo Editor/ |
| U09-R-GEOM | Modele image-to-3D mają tkaninę i ozdoby zrośnięte z ciałem; przewiązanie ich do kości kończyn daje „przyklejoną tkaninę” | postacie | wysokie | wysoki | P0 | MITIGATED dla DS; obowiązkowa kontrola dla pozostałych | docs/CHARACTER_GEOMETRY_STANDARD.md: test A/B/C/D, audyt geometrii, osobne siatki tkanin i broni |
| U09-R-DSN-ART | Nowy DS z TRELLIS (jeden widok) przechodzi bramkę geometrii, ale ma mniej detalu i szczuplejszą sylwetkę niż V4 | postacie | średnie | wysoki | P0 | OPEN · ART REVIEW REQUIRED | paleta B; kolejne arkusze w stylu D8 z szeroką pozą; wypiekanie tekstur z dopracowanych widoków (BakeTextureFromViews) |

# Sprint Requirements Traceability · U09-CF



_Wygenerowano 2026-12-14T23:11:35+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| ID | Cel | Priorytet | Status | Wykonane prace | Dowody | Testy | Ograniczenia | Pozostało | Zależności |

|---|---|---|---|---|---|---|---|---|---|

| CF2-1 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | Blender 5.3 • import 274 FBX bez błędu. Ze 126 postaci 10 kandydatów technicznych, 53 do naprawy lub sprawdzenia, 61 starszych, 2 odrzucone. Dodatkowo 37 modeli sprzętu i 111 otoczenia. 205 plików animacji tylko zinwentaryzowano. Ocena wyglądu całej biblioteki pozostaje otwarta. | tests/audit.csv | audit.csv | Wygląd nieoceniony dla całej biblioteki. | NOT AVAILABLE | NOT AVAILABLE |

| CF2-2 | NOT AVAILABLE | NOT AVAILABLE | COMPLETE | 2048² • BC7 sRGB kolor i włosy, BC5 normalna, BC7 liniowa maska. Anizotropia 8, 12 poziomów mip. Bez osobnej mapy AO w źródle. Starsze orki i trolle U03F wycofane. Ich tekstur nie obniżył importer. Źródła i błędy atlasu opisano w planie CF. | tests/transfer.json | transfer.json | Źródło 2K. | NOT AVAILABLE | NOT AVAILABLE |

| CF2-3 | NOT AVAILABLE | NOT AVAILABLE | ART REVIEW REQUIRED | W Unity można zdjąć kok i pasma Sunweave oraz osobno diadem Meridian. Oryginał Meshy pozostaje nienaruszony. | tests/fit.json | fit.json | Włosy z tyłu, szata i płyty barkowe wciąż tworzą część ciała. Zbyt równe bruzdy koka. Oczy są nakładkami bez ruchu powiek. | NOT AVAILABLE | NOT AVAILABLE |

| CF2-4 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | Najgłębsze przecięcie gruntu w 264 klatkach maga spadło z 64,60 do 1,28 mm po korekcie przejść. Nie ocenia to pozostałych postaci. | tests/floor.csv | floor.csv | Odrzucam przewrót łotrzyka ze zbyt dużym prześwitem i chwyt z wysokości blatu do podnoszenia z ziemi. Młot i strzał z łuku NOT RUN. | NOT AVAILABLE | NOT AVAILABLE |

| CF2-5 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | Na arenie walczy pięciu bohaterów z trzema szkieletami. 65 zdarzeń w CombatSim z CP027, wygrana po 10,7 s. | tests/action_gates.csv | action_gates.csv | Chwyt, synchronizacja trafień, sztywność płyt, IK i testy A/B/C/D pozostają otwarte. Brak testu docelowej nekropolii i buildu. | NOT AVAILABLE | NOT AVAILABLE |

| CF2-6 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | URP • skala 1, MSAA 1×, cienie 2048 do 50 m. Bez mgły i postprocessingu. Edytor 1600 × 900, VSync 0, brak limitu, po 4,001 s. Solo średnia 1,254 ms, p99 2,828 ms i 25 wywołań rysowania. Arena 1,550 ms, p99 3,575 ms i 86 wywołań. Liczniki edytora uwzględniają dodatkowe przebiegi. | tests/profile.csv | profile.csv | Po próbie edytor zajmował 3589783552 B, cały GPU 7202 MiB także z innymi procesami. VRAM procesu NOT AVAILABLE. Bez prognozy wydajności rajdu. | NOT AVAILABLE | NOT AVAILABLE |



## Commity

| Hash | Data | Opis |

|---|---|---|

| f5f9204 | 2026-12-15 | U09-CF CP002 CODEX - distinguish local Unity checkpoint from public code revision |

| 5ec41a3 | 2026-12-15 | U09-CF CP002 CODEX - isolate Meridian motion lab and handoff from shared project |

| c818938 | 2026-12-14 | U09-CF CP001: document Meshy provenance, measured transfer fidelity and motion limits |

| 0bb2660 | 2026-12-14 | U09-CF: preserve Meshy leader source geometry through Blender weight transfer and Unity inspection |


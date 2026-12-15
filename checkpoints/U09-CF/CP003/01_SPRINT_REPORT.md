# Sprint Requirements Traceability · U09-CF



_Wygenerowano 2026-12-15T10:08:29+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| ID | Cel | Priorytet | Status | Wykonane prace | Dowody | Testy | Ograniczenia | Pozostało | Zależności |

|---|---|---|---|---|---|---|---|---|---|

| CF3-1 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | Dwa nowe modele Meshy. Ork 2,20 m i trollka 2,40 m mają osobne oczy, trzy poziomy detalu ciała i sztywne karwasze na obu przedramionach. | tests/tasks.json | tasks.json | Ubranie jest częścią siatki. Anatomia pod nim nie jest potwierdzona. Palce są zbyt blisko siebie, trollka ma tylko łańcuchy kciuka i środkowego palca. Chwyt pozostaje otwarty. | NOT AVAILABLE | NOT AVAILABLE |

| CF3-2 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | Unity • kolor 4096 BC7 sRGB, normalna 4096 BC5 liniowa, metaliczność i gładkość 2048 BC7 liniowa, anizotropia 8, filtrowanie trójliniowe. Źródłowe mapy JPEG. Brak osobnego AO. Bez powiększania tekstur. Pełne twarze oceniaj w oświetleniu URP. | tests/import.csv | import.csv | Przy mruganiu widać jasne ślady na brzegach powiek, zwłaszcza u trollki. Spojrzenie nadal jest zbyt szerokie. JawFlex nie wystarcza do mowy. Szyja i uszy mają lokalne przejścia koloru. | NOT AVAILABLE | NOT AVAILABLE |

| CF3-3 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | Kalibracja 11 klipów na postać po 49 faz. Test 352 faz pośrednich. Najgłębsze przecięcie siatki z podłożem po korekcie wynosi 9,42 mm przy upadku trollki. To wynik próbkowania pozycji, a nie ciągłego pomiaru w potyczce. | tests/support.csv | support.csv | Klipy w miejscu nie mierzą poślizgu podczas marszu w świecie. Do poprawy przejścia, praca rąk bez rekwizytów i upadek trollki. Test na właściwej mapie nekropolii i build NOT RUN. | NOT AVAILABLE | NOT AVAILABLE |

| CF3-4 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | W Unity nagrano 18 sekund próby ruchu i 12 sekund potyczki. CombatSim i EncounterView z CP027 obsłużyły pięciu bohaterów i dwa szkielety. Wygrana po 8 s, 39 zdarzeń. | tests/events.txt | events.txt | Test w kopii. Wdrożenie na main otwarte. | NOT AVAILABLE | NOT AVAILABLE |



## Commity

| Hash | Data | Opis |

|---|---|---|

| 7c94bb5 | 2026-12-15 | U09-CF CP003 CODEX - two Meshy bases, instrumented animation trial and integration scene |

| 8dc4d76 | 2026-12-15 | U09-CF CP002 CODEX - verify seven release digests and record private integration handoff |

| 6f045c5 | 2026-12-15 | U09-CF CP002 CODEX - record native captures, FBX screening, clip review and Unity regression evidence |

| f5f9204 | 2026-12-15 | U09-CF CP002 CODEX - distinguish local Unity checkpoint from public code revision |

| 5ec41a3 | 2026-12-15 | U09-CF CP002 CODEX - isolate Meridian motion lab and handoff from shared project |

| c818938 | 2026-12-14 | U09-CF CP001: document Meshy provenance, measured transfer fidelity and motion limits |

| 0bb2660 | 2026-12-14 | U09-CF: preserve Meshy leader source geometry through Blender weight transfer and Unity inspection |


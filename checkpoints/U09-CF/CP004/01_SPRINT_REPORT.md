# Sprint Requirements Traceability · U09-CF



_Wygenerowano 2026-12-15T15:07:03+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._



| ID | Cel | Priorytet | Status | Wykonane prace | Dowody | Testy | Ograniczenia | Pozostało | Zależności |

|---|---|---|---|---|---|---|---|---|---|

| CF-01 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | Dwie poprawione postacie z CP003, bez generowania nowych baz. Trollka ma 46 zamiast 34 mapowań Humanoid. Ork zachował 52. CF-01 • Poprawiono kształt i materiał powiek, tęczówki i ruch oczu. Obie postacie domykają oczy. | tests/TrollBind.json | fingers.csv, materials.csv, patch.json | Ubranie jest częścią obu siatek. Pod nim nie potwierdzono kompletności anatomii. Pozostał jasny brzeg pod okiem trollki i ciemny styk powiek orka. | NOT AVAILABLE | NOT AVAILABLE |

| CF-02 | NOT AVAILABLE | NOT AVAILABLE | PARTIAL | CF-02 • Zapis wyglądu zachowuje tożsamość bohatera i karwasze na niezależnych kopiach. Portret może mrugać po usunięciu skryptów gry. | tests/integration.json | Unity 6000.6.12f1 • kompilacja PASS, 150 EditMode i 7 PlayMode, zero błędów konsoli. URP zmniejszył rozdzielczość cieni dodatkowych świateł w teście. Bez zmiany ustawień. | Integracja z UI Claude’a, mapa główna, build, wydajność i niezależna ocena SAVITAR • NOT RUN. | NOT AVAILABLE | NOT AVAILABLE |



## Commity

| Hash | Data | Opis |

|---|---|---|

| eddf757 | 2026-12-15 | U09-CF CP004 - powieki, palce trollki, tożsamość bohatera i kontrakt portretowy |

| c36baeb | 2026-12-15 | U09-CF CP003 CODEX - verify seven release digests and prefab attachments |

| 28d34f6 | 2026-12-15 | U09-CF CP003 CODEX - record URP images, tests, production costs and limitations |

| 7c94bb5 | 2026-12-15 | U09-CF CP003 CODEX - two Meshy bases, instrumented animation trial and integration scene |

| 8dc4d76 | 2026-12-15 | U09-CF CP002 CODEX - verify seven release digests and record private integration handoff |

| 6f045c5 | 2026-12-15 | U09-CF CP002 CODEX - record native captures, FBX screening, clip review and Unity regression evidence |

| f5f9204 | 2026-12-15 | U09-CF CP002 CODEX - distinguish local Unity checkpoint from public code revision |

| 5ec41a3 | 2026-12-15 | U09-CF CP002 CODEX - isolate Meridian motion lab and handoff from shared project |

| c818938 | 2026-12-14 | U09-CF CP001: document Meshy provenance, measured transfer fidelity and motion limits |

| 0bb2660 | 2026-12-14 | U09-CF: preserve Meshy leader source geometry through Blender weight transfer and Unity inspection |


# Codebase & Technical Debt · U09

_Wygenerowano 2026-12-17T23:30:35+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Unity 6 URP; dane w ScriptableObject (Runtime), buildery treści w Editor/ i AgentScripts/ (gitignorowane, kopie w tools/unity/u09); grafika: Blender Python (kit NK_*), TRELLIS.2 lokalnie przez gpu_guard; raporty: tools/report_intel.py.

| Obszar | Pliki | Linie |
|---|---|---|
| Unity Runtime C# | 121 | 17882 |
| Unity Editor C# | 23 | 4623 |
| Unity Tests C# | 38 | 4071 |
| Unity builders (copied AgentScripts) | 165 | 16541 |
| Python tools | 237 | 36005 |
| Blender Python | 76 | 16428 |
| Shell/PowerShell | 25 | 592 |
| Godot archive (GDScript) | 64 | 20732 |
| Docs (md) | 318 | 15612 |

Liczba linii nie jest miarą jakości ani postępu funkcjonalnego.
## Systemy
- ArchitectCore + SynergyEvaluator
- BossArena
- StrategyCameraController
- MusicDirector
- CharacterAppearance / Equipment

## Nowe klasy/moduły
- tools/blender/u09_kit.py (moduły NK_*)
- tools/local_ai/u09_mesh_next.py (kolejka TRELLIS z checkpointem)
- tools/blender/u09_color_cut.py
- tools/report_intel.py
- AgentScripts U09Kit/Props/Lod/Throne/Gate/Bridge/Rotunda/Inventory

## Zależności
- brak nowych pakietów Unity; Unity 6 Mesh LOD (wbudowane)

## Dług techniczny
- buildery scen w AgentScripts zamiast Editor/
- Vault8x8R samoprzecinający się wielokąt
- mgła przepaści jako płaszczyzny Unlit
- brak testów automatycznych scen U09

## Skalowalność
- monumenty 80–150k tris z LOD 13–14 poziomów
- kit modułowy na siatce 8/2 m

## Ryzyko regresji
- zmiany materiałów kitu wpływają na sceny U08 (wspólne M_NK_*)

## Refaktoryzacja
- przenieść U09*.cs do Editor/ z testem EditMode budowy scen


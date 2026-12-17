# Codebase & Technical Debt · U09

_Wygenerowano 2026-12-17T20:10:22+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Unity 6 URP; dane w ScriptableObject (Runtime), buildery treści w Editor/ i AgentScripts/ (gitignorowane, kopie w tools/unity/u09); grafika: Blender Python (kit NK_*), TRELLIS.2 lokalnie przez gpu_guard; raporty: tools/report_intel.py.

| Obszar | Pliki | Linie |
|---|---|---|
| Unity Runtime C# | 120 | 17771 |
| Unity Editor C# | 23 | 4623 |
| Unity Tests C# | 36 | 3949 |
| Unity builders (copied AgentScripts) | 163 | 16259 |
| Python tools | 230 | 34955 |
| Blender Python | 72 | 15849 |
| Shell/PowerShell | 25 | 592 |
| Godot archive (GDScript) | 64 | 20732 |
| Docs (md) | 300 | 14996 |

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


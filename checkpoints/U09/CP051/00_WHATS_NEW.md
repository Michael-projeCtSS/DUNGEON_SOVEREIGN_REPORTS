# Co nowego · CP051 · U09

_Wygenerowano 2026-12-17T17:53:38+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-17T17:53:38+00:00; poprzedni checkpoint CP050. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] Sprawdzono rzeczywisty stan repozytoriów: main e363598; Codex codex/u09-cf-cp005 HEAD 2b91363 + niezacommitowany CF-CP005 (animacje chodu drużyny, prefab podróżny HEALER, skrypty przeglądu); Grok audio/factory-001 b9605b5. Nowszych modeli pięciu bohaterów ani krasnoluda w klonie Codexa nie ma; są bazy ork/troll CF09 i próba maga Meridian (CF-CP002)
- [Claude] tools/production/canon.py (build/check/gate/reserve) + sekcja characters w catalog_meta.json; check 0 ERROR
- [Claude] Audyt zależności przez AssetDatabase (tools/report/dep_audit.py + U09DepClosure): świat, Resources, Data, literały kodu, dynamiczne klucze prefabów ArchitectPrefabs/PartyRunner → docs/production/LEGACY_PURGE_AUDIT.json
- [Claude] U09PurgePlan (tylko zależności wyłączne), tools/ops/legacy_archive.py (kopia z .meta, SHA-256, powód, następca, RESTORE.md, verify przed usunięciem), tools/ops/guid_check.py (brakujące referencje względem linii bazowej)
- [Claude] Rendery katalogu Unity kandydatów Borin v3, Alda v1, Kesh v1 i DS v4 w tym samym studiu co modele w grze; wysokości zgodne z modelami w grze
- [Claude] Test modularnego tanka sprawdza teraz wzorzec C z gry (B-MOD zarchiwizowany)

## Naprawione błędy
- Galeria nie pokazuje już historycznych wersji tego samego krasnoluda jako bieżących modeli
- Ryzyko pracy na starym modelu: bramka canon.py gate wskazuje model w grze, GUID i aktywną pracę Codexa przed edycją

## Tymczasowe (do wymiany)
- Kandydaci RECON nadal izolowani – w grze modele CF do decyzji właściciela (ART-004)
- DS v1–v3 i bazy U03 spoza świata zostają do decyzji o bossie i integracji baz ras (powody w docs/production/LEGACY_PURGE.md)

## Nowo wykryte problemy
- Niezgodność tożsamości: HERO-MAGE (Ilmar w grze) to jasnowłosa elfka, a dane gry opisują Ilmara jako człowieka (zgłoszone też przez Codexa w CF-CP002) – decyzja właściciela
- Rodzina Death Sovereign v1–v3 blokuje test regresji WeaponGrip (używa v2) – przeniesienie testu na model docelowy razem z decyzją DSM/v4

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Ilmar: zachować model elfki (zmiana opisu w danych) czy nowy model maga-człowieka – decyzja właściciela; do tego czasu rekonstrukcja twarzy na modelu z gry
- Do oceny bez zmian: Borin v3 (włosy A/B, hełm A/B/C), Alda v1, Kesh v1, Król Śmierci DSM vs DS v4, Pan Kości

## Koszt ostatniego checkpointu
37.32 PLN (hipotetyczna wartość tokenów, od CP050). CP051 ≈ 37,32 PLN (3587,64 − 3550,32; ESTIMATE, hipotetyczna wartość tokenów wg cennika API); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (ostatnie saldo 270, bez wydatków); wartość kumulatywna projektu 3587,64 PLN

## Następne zadania
- [Claude] CP052: kolejne partie Legacy Purge (kandydaci lokalni Borin v1/v2, sceny lab bez zależności)
- [Claude] CP053 Sylwen RECON v1 (twarz, łuk z katalogu Meshy, kołczan, sekwencja strzału 1×)
- [Claude] CP054 Ilmar RECON v1 (twarz, włosy, laska w dłoni)

## Nowe modele, grafiki i nagrania (1)
- [CP051 · Rejestr kanoniczny – model w grze i kandydat](media/unity/cp051_CP051_CANON_REGISTRY.webp) — unity

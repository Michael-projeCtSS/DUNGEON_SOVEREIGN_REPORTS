# Co nowego · CP031 · U09

_Wygenerowano 2026-12-15T18:57:27+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Aktualizacja 2026-12-15T18:57:27+00:00; poprzedni checkpoint CP030. LATEST ONLY: stan bieżący, historia w repozytorium raportów.

## Wykonano od poprzedniego checkpointu
- [Claude] CombatSim: BossAbility nie kończy się na zdolności wręcz poza zasięgiem; Kościana włócznia bossa (anty-kiting, wymaga linii wzroku); Combatant.reachLostAt
- [Claude] CombatSim: healer – próg oszczędzania many, priorytet tanka, Pancerz wiary (cd 40 s), Modlitwa skupienia (+40 many, cd 75 s), HealScale = moc/moc bazowa
- [Claude] CombatTuning: mobHp 1,15 · mobPower 1,1 · bossHp 1,8 · bossPower 1,25 · simplifiedUptime 1,0 · heroicPower 1,26 · mythicPower 1,58 · keyPower 0,06 (LordPlan czyta je z CombatTuning)
- [Claude] Testy: U09RoleCombatTests (5) – kiting, zdolności bez tanka, Pancerz/Modlitwa, skalowanie leczenia, klucz +4 do przejścia
- [Claude] Narzędzia: tools/unity/u09/U09CombatAudit.cs, U09MPlusProbe.cs, U09EcoProbe.cs, U09FightLog.cs; U09Balance MatrixTagged/AgreementTagged/ProbeProfiles (dowody CP028 nienadpisane)
- [Claude] OPS (2d4b317): tools/mrmak_agents.py, tools/mrmak_sources.json, docs/ops/AGENT_REPORT_CONTRACT.md, AGENT_WORKSPACES.md, path_ownership.json, INTEGRATION_QUEUE.md, tools/ops/check_branch_scope.py i check_mcp_isolation.py, gpu_guard status/hold, skill ds-agent-reporting
- [Claude] docs/production/contracts/AUDIO_EVENTS_CONTRACT.md; .gitignore dla audio/factory i Sfx/Local
- [Claude] Graf: COM-03, COM-05, COM-07, COM-08, ECO-02 z CP031, commitem i dowodami (PARTIAL – bramki atlasu nie w pełni domknięte)

## Naprawione błędy
- Boss bezczynny poza zasięgiem ciosu (wszystkie zdolności blokowane przez pierwszą zdolność wręcz)
- Nieskończony kiting bossa przez szybszych bohaterów – walki kończyły się limitem czasu
- Healer bez many przez ~30% walki; leczenie nieskalujące się z ekwipunkiem (Mythic+ 0%)
- Poziom uproszczony zakładał, że boss marnuje 15% czasu – po naprawie poziomy znów zgodne

## Tymczasowe (do wymiany)
- Kościana włócznia nie ma jeszcze własnej animacji ani VFX – boss wykonuje zwykły ruch ataku
- Pancerz wiary i Modlitwa skupienia widoczne w dzienniku walki, bez efektu wizualnego
- Talking Head i głosy nadal placeholder TTS (odsłuch NOT RUN)

## Nowo wykryte problemy
- Przerwania są prawie zawsze skuteczne (98–100% castów) – za łatwe; potrzebny czas reakcji i rotacja przerwań (COM-03/COM-04)
- Mythic na poziomie szczegółowym łatwiejszy niż uproszczony dla drużyny regularnej (100% vs 58%, 12 seedów)
- Sala tronowa nadal bardzo ciemna; w 122 s kamera trzyma bossa i drużyna znika pod HUD (OPS-04/ENV, UI-04)
- Izolacja MCP: Codex wskazuje projekt Unity Claude'a; Cursor ma Unity MCP Claude'a i Meshy MCP z kluczem zapisanym jawnym tekstem w swojej konfiguracji (wartość nie została nigdzie powielona) – zalecana rotacja klucza i usunięcie Meshy z Cursora
- Brak cennika claude-fable-5-2 i gpt-6.3-astra – NOT AVAILABLE

## Regresje i odrzucone próby
NOT AVAILABLE

## Wymaga decyzji właściciela
- Zgoda na scalenie integration/ops-cleanup-001 (cce086d, praca Groka po przeglądzie) z main
- Rotacja klucza Meshy z konfiguracji Cursora i usunięcie Meshy MCP z Cursora (rola Groka nie obejmuje Meshy)
- PD-003: kierunek HUD A / B / C; PD-007: odsłuch głosów; czcionka fantasy; PD-004/005/006 (otwarte)
- ACCEPT_ART należy wyłącznie do właściciela

## Koszt ostatniego checkpointu
87.80 PLN (hipotetyczna wartość tokenów, od CP030). CP031 ≈ 87,80 PLN hipotetycznej wartości tokenów Claude (2972,19 − 2884,39); faktyczny dodatkowy koszt API 0 PLN; Meshy 0 kredytów (Claude); cennik claude-fable-5-2 i gpt-6.3-astra NOT AVAILABLE; wartość kumulatywna projektu 2972,19 PLN

## Następne zadania
- [Claude] Przerwania z czasem reakcji i rotacją (COM-03/COM-04), aggro reset jako test, COM-01 kontrakt zdarzeń walki
- [Claude] AUD-07 SfxDirector V1 po scaleniu gałęzi integracyjnej – odbiór pierwszej partii SFX od Groka
- [Claude] Światło sali tronowej i kadr kamery w walce (OPS-04/ENV-02, UI-04)
- [Codex] CF-01 naprawa trollki (ubiór), CF-02 portret; synchronizacja z main wg AGENT_WORKSPACES.md
- [Grok] Pierwsza partia SFX wg AUDIO_EVENTS_CONTRACT.md (po scaleniu)

## Nowe modele, grafiki i nagrania (3)
- [CP031 · Król Śmierci 1× – role w walce](media/unity/cp031_CP031_DEATH_KING_ROLES_1x_1080p.mp4) — unity
- [CP031 · Sekwencja walki 2–166 s](media/unity/cp031_CP031_DEATH_KING_ROLES_SEQUENCE.webp) — unity
- [CP031 · Audyt ról przed/po](media/unity/cp031_CP031_COMBAT_AUDIT_BEFORE_AFTER.webp) — unity

# QA & Regression · U09

_Wygenerowano 2026-12-10T12:41:06+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

| Krok | Wynik | Dowód |
|---|---|---|
| editor | PASS | playMode: stopped; unityVersion: 6000.6.12f1 |
| csharp-compile | PASS | recompile_status completed, failed=false |
| tests-editmode | PASS | 98 passed, 0 failed |
| tests-playmode | PASS | summary: {"total":7,"passed":7,"failed":0,"skipped":0,"inconclusive":0} |
| console | PASS | consoleErrors=0, compilationFailed=false |

| Nazwa | System | Rodzaj | Wynik | Wymaganie |
|---|---|---|---|---|
| NavMesh Brama most→brama | nawigacja | skrypt Unity | PASS 133,3 m PathComplete | U09-ENV-001 |
| NavMesh Sala Tronowa | nawigacja | skrypt Unity | PASS 113,9 m | U09-ENV-002 |
| NavMesh Most | nawigacja | skrypt Unity | PASS 174 m | U09-ENV-003 |
| NavMesh Rotunda | nawigacja | skrypt Unity | PASS PathComplete | U09-ENV-004 |
| Bramka głębokości TRELLIS | pipeline art | automatyczny | 1 FAIL wykryty (GD2-THRONE), 10 PASS | U09-MON |
| Bramka animacji DSM g4 | animacja | Play Mode, metryki na klatkę | PASS dla stanów walki/ruchu (poślizg 0, chwyt ≤0,14 m); stany z wbitym mieczem chwyt śr. ≤0,094 m; 8 klipów/trybów odrzuconych i wymienionych | U09-DSM-GATE |
| Sonda intro tronu DSM | animacja/IK | Play Mode, próbki co 0,5 s | PASS: dłoń główna 0,04–0,10 m od rękojeści, stopy dryf <0,1 m, biodra monotonicznie 13,19→13,45 m | U09-DSM-GATE |
| Cloth DSM: kolejność cząstek mapy swobody | cloth | Play Mode sonda | PASS: błąd 0,0000, 6798 cząstek, 1068 przypiętych | U09-DSM-GATE |

## Odbiór artystyczny i rozgrywka
- Wszystkie sceny i monumenty: ART REVIEW REQUIRED (ocena właściciela)
- Rozgrywka w scenach U09: NOT RUN

## Nieobjęte testami
- test-unity.ps1 dla U09: NOT RUN (na zamknięciu)
- build gracza U09: NOT RUN
- wydajność U09: NOT RUN

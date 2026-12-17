# Cost Tracking & Project Economics · U09

_Wygenerowano 2026-12-17T23:30:35+00:00 przez tools/report_intel.py z danych projektu. Brak danych = NOT AVAILABLE, brak pomiaru = NOT RUN._

Hipotetyczna wartość tokenów ≠ faktyczne wydatki. Faktyczny dodatkowy koszt API: 0.0 PLN. Kumulatywnie (hipot.): 3805.09 PLN. Abonamenty: NOT PROVIDED (właściciel nie podał kosztów abonamentów). Plan Codex odczytany z logu: plus, team

| Sprint | PLN hipot. | PLN kum. |
|---|---|---|
| S00 | 20.95 | 20.95 |
| S01 | 19.83 | 40.78 |
| S01A | 29.88 | 70.66 |
| ART-004 | 44.75 | 115.41 |
| ART-005 | 37.7 | 153.11 |
| U00+U01 | 41.89 | 195.0 |
| U02-RECOVERY | 136.05 | 331.05 |
| U03 | 88.16 | 419.21 |
| U03F | 131.82 | 551.03 |
| U03-ATLAS | 95.43 | 646.46 |
| U04 | 76.04 | 722.5 |
| U05 | 100.91 | 823.41 |
| U06 | 46.42 | 869.83 |
| U07 | 118.56 | 988.39 |
| U08 | 171.91 | 1160.3 |
| U09 | 2644.8 | 3805.1 |

| Sprint | Agent | Model | Żądania | Wejście | Cache read | Cache 5m | Cache 1h | Wyjście | PLN |
|---|---|---|---|---|---|---|---|---|---|
| S00 | codex | gpt-6.2-astra | 73 | 165733 | 6144128 | 0 | 0 | 32614 | 20.95 |
| S01 | codex | gpt-6.2-astra | 46 | 31743 | 8142464 | 0 | 0 | 32613 | 19.83 |
| S01A | codex | gpt-6.2-astra | 85 | 115857 | 10354176 | 0 | 0 | 54691 | 29.88 |
| ART-004 | codex | gpt-6.2-astra | 101 | 162515 | 17905792 | 0 | 0 | 60128 | 44.75 |
| ART-005 | codex | gpt-6.1-sol | 15 | 255826 | 3531136 | 0 | 0 | 5898 | 3.8 |
| ART-005 | codex | gpt-6.2-astra | 77 | 85219 | 14271360 | 0 | 0 | 46052 | 33.9 |
| U00+U01 | claude-code | claude-opus-5-5 | 112 | 234 | 23914043 | 0 | 343517 | 130710 | 41.52 |
| U00+U01 | codex | gpt-6.1-sol | 3 | 1005 | 781056 | 0 | 0 | 938 | 0.37 |
| U02-RECOVERY | claude-code | claude-opus-5-5 | 322 | 662 | 77122773 | 0 | 1151435 | 430488 | 136.05 |
| U03 | claude-code | claude-opus-5-5 | 277 | 560 | 64142733 | 0 | 611809 | 190939 | 88.16 |
| U03F | claude-code | claude-opus-5-5 | 362 | 744 | 85806045 | 0 | 1036933 | 337993 | 131.82 |
| U03-ATLAS | claude-code | claude-haiku-5-5 | 3 | 8 | 16298 | 12763 | 0 | 2726 | 0.01 |
| U03-ATLAS | claude-code | claude-opus-5-5 | 238 | 484 | 56755380 | 0 | 818476 | 271148 | 95.42 |
| U04 | claude-code | claude-haiku-5-5 | 4 | 10 | 44843 | 24946 | 0 | 8926 | 0.03 |
| U04 | claude-code | claude-opus-5-5 | 168 | 340 | 39512641 | 0 | 622968 | 284524 | 76.01 |
| U05 | claude-code | claude-opus-5-5 | 211 | 426 | 46967321 | 0 | 1022465 | 354447 | 100.91 |
| U06 | claude-code | claude-opus-5-5 | 123 | 250 | 28478757 | 0 | 372987 | 133258 | 46.42 |
| U07 | claude-code | claude-opus-5-5 | 266 | 538 | 65091036 | 0 | 1146644 | 339268 | 118.56 |
| U08 | claude-code | claude-opus-5-5 | 508 | 1050 | 117441111 | 0 | 1231923 | 431761 | 171.91 |
| U09 | claude-code | claude-fable-5-2 | 4 | 365608 | 0 | 0 | 0 | 1897 | 0.0 |
| U09 | claude-code | claude-haiku-5-5 | 3 | 8 | 24016 | 20935 | 0 | 4872 | 0.02 |
| U09 | claude-code | claude-opus-5-5 | 6977 | 14210 | 1635221575 | 263719 | 21023211 | 7208414 | 2644.78 |
| U09 | codex | gpt-6.3-astra | 936 | 1999715 | 145708494 | 0 | 0 | 276580 | 0.0 |

Koszt wg obszaru: NOT AVAILABLE — logi tokenów nie są tagowane obszarem produkcji

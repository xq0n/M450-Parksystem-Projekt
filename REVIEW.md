# Code-Review

Findings aus dem Review unserer Parkhausapplikation. Zeilen beziehen sich auf den Stand vor dem Refactoring.

## Umgesetzt

| # | Datei, Zeile | Problem | Vorschlag |
|---|---|---|---|
| 1 | `include/parking/core.h:17, 85–86`, `src/pico1/main.cpp:99` | Magic Numbers: Zahlen wie `60000`, `86400000` und `120000` stehen ohne Erklärung im Code. | Durch Namen ersetzen: `MsPerMinute`, `MsPerDay`, `QuoteValidMs`. |
| 2 | `include/parking/controller.h`, `include/parking/protocol.h`, beide `main.cpp` | Duplizierter Code: Dieselbe Abfrage (z. B. „ist es Hello oder Ping?“) ist an 12 Stellen kopiert. | Je eine Funktion mit sprechendem Namen: `isHeartbeat`, `requestsGate`, `closesVisit`. |
| 3 | `include/web/ui.h:45–49` | Unklare Namen: `admin()`, `integer()` und `plate()` sagen nicht, was sie tun. | Umbenennen in `hasAdminPin()`, `readNumber()`, `readPlate()`. |

## Nicht umgesetzt

| # | Datei, Zeile | Problem | Vorschlag | Warum nicht |
|---|---|---|---|---|
| 4 | `src/pico1/main.cpp:74–121` | `handle()` ist zu lang und macht vieles gleichzeitig. | In eine Funktion pro Webseite aufteilen. | Grösserer Umbau ohne automatische Tests für die Webseiten. |
| 5 | `src/pico1/main.cpp:17–45` | Sehr lange HTML-Texte direkt im Code. | In kleinere Teile aufteilen. | Kann nur von Hand im Browser geprüft werden. |

## Regressionstest

Nach jedem Refactoring liefen alle automatischen Tests aus dem Testkonzept (17 Testgruppen) erfolgreich, und beide Firmwares wurden kompiliert. Das Verhalten der Applikation hat sich nicht geändert.

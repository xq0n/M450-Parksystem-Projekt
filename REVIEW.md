# Code-Review

Findings aus dem Review unserer Parkhausapplikation. Zeilen beziehen sich auf den Stand vor dem Refactoring.

| # | Datei, Zeile | Problem | Vorschlag |
|---|---|---|---|
| 1 | `include/parking/core.h:17, 85–86`, `src/pico1/main.cpp:99` | Magic Numbers: Zahlen wie `60000`, `86400000` und `120000` stehen ohne Erklärung im Code. | Durch Namen ersetzen: `MsPerMinute`, `MsPerDay`, `QuoteValidMs`. |
| 2 | `include/parking/controller.h`, `include/parking/protocol.h`, beide `main.cpp` | Duplizierter Code: Dieselbe Abfrage (z. B. „ist es Hello oder Ping?“) ist an 12 Stellen kopiert. | Je eine Funktion mit sprechendem Namen: `isHeartbeat`, `requestsGate`, `closesVisit`. |
| 3 | `include/web/ui.h:45–49` | Unklare Namen: `admin()`, `integer()` und `plate()` sagen nicht, was sie tun. | Umbenennen in `hasAdminPin()`, `readNumber()`, `readPlate()`. |
| 4 | `src/pico1/main.cpp:74–121` | Lange Funktion: `handle()` beantwortet alle Anfragen der Webseite (Tarif, Testuhr, Preis, Zahlung, Abbruch) in einer Funktion. | Pro Anfrage eine eigene Funktion, z. B. `handleTariff()`, `handlePay()`. |

## Nicht umgesetzt

Finding 4 haben wir aus Zeitgründen nicht umgesetzt: Wir hatten nicht immer beide gleichzeitig Zeit, um daran zu arbeiten.

## Regressionstest

Nach jedem Refactoring liefen alle automatischen Tests aus dem Testkonzept (17 Testgruppen) erfolgreich, und beide Firmwares wurden kompiliert. Das Verhalten der Applikation hat sich nicht geändert.

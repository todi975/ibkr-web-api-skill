# IBKR Web API — Vollständige Endpoint-Referenz

## Trading

### Session (5 Endpoints)

| Method | Path | Beschreibung | Rate Limit |
|--------|------|--------------|------------|
| POST | `/iserver/auth/ssodh/init` | Brokerage Session initialisieren | — |
| POST | `/iserver/auth/status` | Brokerage Session Status prüfen | — |
| POST | `/logout` | Web API Session beenden | — |
| GET | `/sso/validate` | SSO Session validieren | 1/min |
| POST | `/tickle` | Keep-Alive Ping | 1/s empfohlen |

### Accounts (11 Endpoints)

| Method | Path | Beschreibung | Rate Limit |
|--------|------|--------------|------------|
| GET | `/iserver/accounts` | Alle handelbaren Konten auflisten | — |
| POST | `/iserver/account` | Aktives Konto wechseln (FA/Multi) | — |
| POST | `/iserver/dynaccount` | Dynamic Account setzen | — |
| GET | `/iserver/account/search/{searchPattern}` | Dynamic Accounts suchen | — |
| GET | `/iserver/account/pnl/partitioned` | P&L partitioniert | 1/5s |
| GET | `/iserver/account/{accountId}/summary` | Konto-Zusammenfassung | — |
| GET | `/iserver/account/{accountId}/summary/available_funds` | Verfügbare Mittel | — |
| GET | `/iserver/account/{accountId}/summary/balances` | Kontostände | — |
| GET | `/iserver/account/{accountId}/summary/margins` | Margin-Nutzung | — |
| GET | `/iserver/account/{accountId}/summary/market_value` | Marktwert | — |
| GET | `/acesws/{accountId}/signatures-and-owners` | Signaturen und Eigentümer | — |

### Alerts (6 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| GET | `/iserver/account/{accountId}/alerts` | Alle Alerts auflisten |
| GET | `/iserver/account/alert/{alertId}` | Alert-Details |
| GET | `/iserver/account/mta` | Mobile Trading Alert Details |
| POST | `/iserver/account/{accountId}/alert` | Alert erstellen oder ändern |
| POST | `/iserver/account/{accountId}/alert/activate` | Alert aktivieren/deaktivieren |
| DELETE | `/iserver/account/{accountId}/alert/{alertId}` | Alert löschen |

### Contracts (17 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| GET | `/iserver/contract/{conid}/info` | Instrument-Info nach conid |
| GET | `/iserver/contract/{conid}/info-and-rules` | Info + Handelsregeln |
| GET | `/iserver/contract/{conid}/algos` | Verfügbare Algos |
| POST | `/iserver/contract/rules` | Kontraktregeln suchen |
| GET | `/iserver/secdef/search` | Instrument suchen (GET) |
| POST | `/iserver/secdef/search` | Instrument suchen (POST) |
| GET | `/iserver/secdef/info` | Instrument-Attribut-Details |
| GET | `/iserver/secdef/strikes` | Option-Strikes suchen |
| GET | `/iserver/secdef/bond-filters` | Bond-Filter-Informationen |
| GET | `/iserver/currency/pairs` | Verfügbare Währungspaare |
| GET | `/iserver/exchangerate` | Wechselkurs |
| GET | `/contract/trading-schedule` | Handelszeiten |
| GET | `/trsrv/all-conids` | Alle Stock-Conids nach Exchange |
| GET | `/trsrv/futures` | Futures nach Symbol |
| GET | `/trsrv/stocks` | Stocks nach Symbol |
| GET | `/trsrv/secdef` | Security-Definition Detail |
| GET | `/trsrv/secdef/schedule` | Handelszeiten nach Symbol |

### Event Contracts (5 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| GET | `/forecast/category/tree` | Event-Kategorie-Baum |
| GET | `/forecast/contract/details` | Event-Contract Details |
| GET | `/forecast/contract/market` | Alle Contracts eines Markts |
| GET | `/forecast/contract/rules` | Event-Contract Regeln |
| GET | `/forecast/contract/schedules` | Event-Contract Handelszeiten |

### FA Allocation Management (18 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| GET | `/iserver/account/allocation/accounts` | Zuweisbare Sub-Accounts |
| GET | `/iserver/account/allocation/group` | Alle Allocation Groups |
| PUT | `/iserver/account/allocation/group` | Allocation Group ändern |
| POST | `/iserver/account/allocation/group` | Allocation Group erstellen |
| POST | `/iserver/account/allocation/group/delete` | Allocation Group löschen |
| POST | `/iserver/account/allocation/group/single` | Einzelne Group abrufen |
| GET | `/iserver/account/allocation/presets` | Allocation Presets |
| POST | `/iserver/account/allocation/presets` | Allocation Preset setzen |
| POST | `/fa/fa-preset/get` | Model Preset abrufen |
| POST | `/fa/fa-preset/save` | Model Preset speichern |
| POST | `/fa/model/accounts-details` | Model-Konten abrufen |
| POST | `/fa/model/invest-divest` | In Model investieren |
| POST | `/fa/model/invest-divest-positions` | Investment-Zusammenfassung |
| POST | `/fa/model/list` | Alle Models auflisten |
| POST | `/fa/model/positions` | Model-Positionen |
| POST | `/fa/model/save` | Model-Allokation speichern |
| POST | `/fa/model/submit-transfers` | Transfers einreichen |
| POST | `/fa/model/summary` | Model-Zusammenfassung |

### FYI / Notifications (11 Endpoints)

| Method | Path | Beschreibung | Rate Limit |
|--------|------|--------------|------------|
| GET | `/fyi/unreadnumber` | Ungelesene Anzahl | 1/s |
| GET | `/fyi/notifications` | Alle Notifications | 1/s |
| PUT | `/fyi/notifications/{notificationID}` | Als gelesen markieren | 1/s |
| GET | `/fyi/settings` | Abo-Einstellungen | 1/s |
| POST | `/fyi/settings/{typecode}` | Abo ändern | 1/s |
| GET | `/fyi/disclaimer/{typecode}` | Disclaimer-Text | 1/s |
| PUT | `/fyi/disclaimer/{typecode}` | Disclaimer als gelesen | 1/s |
| GET | `/fyi/deliveryoptions` | Zustelloptionen | 1/s |
| PUT | `/fyi/deliveryoptions/email` | Email-Zustellung togglen | — |
| POST | `/fyi/deliveryoptions/device` | Geräte-Notifications | — |
| DELETE | `/fyi/deliveryoptions/{deviceId}` | Gerät entfernen | — |

### Market Data (4 Endpoints)

| Method | Path | Beschreibung | Rate Limit |
|--------|------|--------------|------------|
| GET | `/iserver/marketdata/snapshot` | Echtzeit-Snapshot (Top of Book) | 10/s |
| GET | `/iserver/marketdata/history` | Historische OHLCV Bars | 5 concurrent |
| POST | `/iserver/marketdata/unsubscribe` | Einzelnen Stream beenden | — |
| GET | `/iserver/marketdata/unsubscribeall` | Alle Streams beenden | — |

**Snapshot Parameter:**
- `conids` — Kommagetrennte Contract IDs
- `fields` — Numerische Field Codes (siehe [field-codes.md](field-codes.md))

**Wichtig:** Erster Snapshot-Call ist ein Pre-Flight Request — erst der zweite liefert Daten!

### Orders (11 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| GET | `/iserver/account/orders` | Offene Orders auflisten |
| GET | `/iserver/account/order/status/{orderId}` | Status einer Order |
| POST | `/iserver/account/{accountId}/orders` | Neue Order aufgeben |
| POST | `/iserver/account/{accountId}/orders/whatif` | Order-Vorschau (What-If) |
| POST | `/iserver/account/{accountId}/order/{orderId}` | Order ändern |
| DELETE | `/iserver/account/{accountId}/order/{orderId}` | Order stornieren |
| POST | `/iserver/reply/{replyId}` | Order-Bestätigung beantworten |
| POST | `/iserver/notification` | Server-Prompt bestätigen (ntf) |
| POST | `/iserver/questions/suppress` | Bestätigungsmeldungen unterdrücken |
| POST | `/iserver/questions/suppress/reset` | Unterdrückung zurücksetzen |
| GET | `/iserver/account/trades` | Trade-History (7 Tage) |

**Pflichtfelder für Orders:** `conid`, `orderType`, `side`, `tif`, `quantity`

**Combo/Spread Orders:** `conidex` statt `conid` verwenden:
```
{spread_conid};;;{leg1_conid}/{ratio},{leg2_conid}/{ratio}
```

### Portfolio (10 Endpoints)

| Method | Path | Beschreibung | Rate Limit |
|--------|------|--------------|------------|
| GET | `/portfolio/accounts` | Alle Konten | 1/5s |
| GET | `/portfolio/subaccounts` | Sub-Accounts (FA/IB) | 1/5s |
| GET | `/portfolio/{accountId}/meta` | Konto-Metadaten | — |
| GET | `/portfolio/{accountId}/summary` | Portfolio-Zusammenfassung | — |
| GET | `/portfolio/{accountId}/ledger` | Cash-Balances nach Währung | — |
| GET | `/portfolio/{accountId}/allocation` | Asset-Allocation | — |
| GET | `/portfolio/{accountId}/positions/{pageId}` | Positionen (paginiert) | — |
| GET | `/portfolio/{accountId}/position/{conid}` | Einzelne Position | — |
| GET | `/portfolio/positions/{conid}` | Position über alle Konten | — |
| POST | `/portfolio/{accountId}/positions/invalidate` | Position-Cache erneuern | — |

### Portfolio Analyst (3 Endpoints)

| Method | Path | Beschreibung | Rate Limit |
|--------|------|--------------|------------|
| POST | `/pa/performance` | Account Performance | 1/15min |
| POST | `/pa/allperiods` | Performance alle Zeiträume | — |
| POST | `/pa/transactions` | Transaktionshistorie | — |

### Scanner (2 Endpoints)

| Method | Path | Beschreibung | Rate Limit |
|--------|------|--------------|------------|
| GET | `/iserver/scanner/params` | Scanner-Parameter (XML) | 1/15min |
| POST | `/iserver/scanner/run` | Scanner ausführen | 1/s |

### Watchlists (4 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| GET | `/iserver/watchlists` | Alle Watchlists abrufen |
| GET | `/iserver/watchlist` | Einzelne Watchlist (Query: `id`) |
| POST | `/iserver/watchlist` | Watchlist erstellen |
| DELETE | `/iserver/watchlist` | Watchlist löschen |

### WebSocket (1 Endpoint)

| Method | Path | Beschreibung |
|--------|------|--------------|
| GET | `/ws` | WebSocket-Verbindung öffnen |

**WebSocket URL:** `wss://api.ibkr.com/v1/api/ws`

**Auth-Parameter:** `bearer_token` (OAuth 2.0) ODER `oauth_token` (OAuth 1.0a) ODER Cookie `api=<32-char>`

**Streaming-Format:**
```
Subscribe:   smd+{CONID}+{"fields":["31","84","86","87"]}
Unsubscribe: umd+{CONID}+{}
```

### OAuth 1.0a (3 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| POST | `/oauth/request_token` | Temporären Token anfordern |
| POST | `/oauth/access_token` | Access Token generieren |
| POST | `/oauth/live_session_token` | Live Session Token (DH-Challenge) |

---

## Authorization

### OAuth 2.0 Token (1 Endpoint)

| Method | Path | Beschreibung |
|--------|------|--------------|
| POST | `/oauth2/api/v1/token` | Access Token erstellen |

**Request:** `Content-Type: application/x-www-form-urlencoded`

| Feld | Beschreibung |
|------|--------------|
| `clientId` | Client-ID |
| `clientAuthenticationMethod` | `client_secret_basic` / `client_secret_post` / `private_key_jwt` |
| `clientAssertion` | JWT Assertion (bei private_key_jwt) |
| `clientSecret` | Client Secret (bei client_secret_*) |

**Response:** `access_token` (Bearer JWT), `token_type`, `scope`, `expires_in` (86399s)

### SSO Sessions (2 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| POST | `/gw/api/v1/sso-browser-sessions` | Browser SSO Session |
| POST | `/gw/api/v1/sso-sessions` | Headless SSO Session |

---

## Account Management

**Base URL:** `https://api.ibkr.com/gw/api/v1`

**Security Policies:**
- **HTTPS** — Read-Only Endpoints
- **Signed JWT** — Write Operations (Transfers, Account-Erstellung)

### Banking (18 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| POST | `/gw/api/v1/bank-instructions` | Banking-Anweisungen verwalten |
| POST | `/gw/api/v1/bank-instructions/query` | Banking-Anweisungen abrufen |
| POST | `/gw/api/v1/bank-instructions:bulk` | Mehrere Banking-Anweisungen |
| POST | `/gw/api/v1/external-cash-transfers` | Externe Geldtransfers |
| POST | `/gw/api/v1/external-cash-transfers/query` | Verfügbare Beträge |
| POST | `/gw/api/v1/external-cash-transfers:bulk` | Bulk externe Transfers |
| POST | `/gw/api/v1/external-asset-transfers` | Externe Positionstransfers (ACATS/ATON/FOP/DWAC) |
| POST | `/gw/api/v1/external-asset-transfers:bulk` | Bulk externe Asset-Transfers |
| POST | `/gw/api/v1/internal-cash-transfers` | Interne Geldtransfers |
| POST | `/gw/api/v1/internal-cash-transfers:bulk` | Bulk interne Cash-Transfers |
| POST | `/gw/api/v1/internal-asset-transfers` | Interne Positionstransfers |
| POST | `/gw/api/v1/internal-asset-transfers:bulk` | Bulk interne Asset-Transfers |
| POST | `/gw/api/v1/instructions/cancel` | Anweisung stornieren |
| POST | `/gw/api/v1/instructions/cancel:bulk` | Bulk-Stornierung |
| POST | `/gw/api/v1/instructions/query` | Transaktionshistorie (30 Tage) |
| GET | `/gw/api/v1/instructions/{instructionId}` | Status einer Anweisung |
| GET | `/gw/api/v1/client-instructions/{clientInstructionId}` | Status Funding-Request |
| GET | `/gw/api/v1/instruction-sets/{instructionSetId}` | Status Instruction-Set |

### Accounts (11 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| GET | `/gw/api/v1/accounts` | Bearbeitete Anträge abrufen |
| POST | `/gw/api/v1/accounts` | Konto erstellen |
| PATCH | `/gw/api/v1/accounts` | Konto aktualisieren |
| POST | `/gw/api/v1/accounts/documents` | Vereinbarungen einreichen |
| GET | `/gw/api/v1/accounts/login-messages` | Login-Nachrichten |
| GET | `/gw/api/v1/accounts/status` | Konto-Status |
| GET | `/gw/api/v1/accounts/{accountId}/details` | Konto-Details |
| GET | `/gw/api/v1/accounts/{accountId}/kyc` | Au10Tix KYC URL |
| GET | `/gw/api/v1/accounts/{accountId}/login-messages` | Login-Nachrichten nach Konto |
| GET | `/gw/api/v1/accounts/{accountId}/status` | Status nach Konto |
| GET | `/gw/api/v1/accounts/{accountId}/tasks` | Registrierungs-Tasks |

### Reports (6 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| POST | `/gw/api/v1/statements` | Kontoauszüge generieren |
| GET | `/gw/api/v1/statements/available` | Verfügbare Report-Daten |
| POST | `/gw/api/v1/tax-documents` | Steuerformulare abrufen |
| GET | `/gw/api/v1/tax-documents/available` | Verfügbare Steuerdokumente |
| POST | `/gw/api/v1/trade-confirmations` | Trade-Bestätigungen |
| GET | `/gw/api/v1/trade-confirmations/available` | Verfügbare Bestätigungs-Daten |

### Utilities (9 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| POST | `/gw/api/v1/balances/query` | Cash-Balances abrufen |
| GET | `/gw/api/v1/enumerations/{enumerationType}` | Aufzählungswerte |
| GET | `/gw/api/v1/enumerations/complex-asset-transfer` | Unterstützte Broker |
| GET | `/gw/api/v1/forms` | Formulare abrufen |
| GET | `/gw/api/v1/forms/required-forms` | Pflicht-Formulare |
| GET | `/gw/api/v1/participating-banks` | Teilnehmende Banken |
| GET | `/gw/api/v1/requests` | Anfragen nach Zeitraum |
| GET | `/gw/api/v1/requests/{requestId}/status` | Anfrage-Status |
| GET | `/gw/api/v1/validations/usernames/{username}` | Username-Verfügbarkeit |

---

## Utilities

### Echo (2 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| GET | `/gw/api/v1/echo/https` | Echo mit HTTPS Policy |
| POST | `/gw/api/v1/echo/signed-jwt` | Echo mit Signed JWT Policy |

---

## Pre-Trade Compliance (2 Endpoints)

| Method | Path | Beschreibung |
|--------|------|--------------|
| POST | `/csv/v2/apply` | PTC CSV anwenden |
| POST | `/csv/v2/verify` | PTC CSV verifizieren |

---

## FYI Typecodes

| Code | Bedeutung |
|------|-----------|
| BA | Borrow Availability |
| CA | Comparable Algo |
| DA | Dividends Advisory |
| EA | Upcoming Earnings |
| MF | Mutual Fund Advisory |
| OE | Option Expiration |
| PR | Portfolio Builder Rebalance |
| SE | Suspend Order on Economic Event |
| SG | Short Term Gain → Long Term |
| SM | System Messages |
| T2 | Assignment Realizing Long-Term Gains |
| TO | Takeover |
| UA | User Alert |
| M8 | M871 Trades |
| PS | Platform Use Suggestions |
| DL | Unexercised Option Loss Prevention |
| PT | Position Transfer |
| CB | Missing Cost Basis |
| MS | Milestones |

---

## OAuth 2.0 Scopes

| Scope | Bereich |
|-------|---------|
| `echo.read` / `echo.write` | Connectivity Test |
| `bank-instructions.read` / `.write` | Banking |
| `transfers.read` / `.write` | Geld-/Asset-Transfers |
| `instructions.read` / `.write` | Transfer-Anweisungen |
| `balances.read` | Kontostände |
| `enumerations.read` | Aufzählungswerte |
| `accounts.read` / `.write` | Kontoverwaltung |
| `forms.read` | Formulare |
| `validations.read` | Validierungen |
| `statements.read` / `.write` | Kontoauszüge |
| `reports.read` / `.write` | Reports |
| `sso-browser-sessions.write` | Browser SSO |
| `sso-sessions.write` | Headless SSO |

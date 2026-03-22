---
name: ibkr-web-api
description: Use when developing applications that interact with the Interactive Brokers Web API — trading, market data, portfolio, account management, or OAuth authentication. Covers Client Portal Gateway and unified OAuth 2.0 API.
---

# IBKR Web API Reference

## Overview

Vollständige Referenz der Interactive Brokers Web API für App-Entwicklung. Deckt **154 Endpoints** in 4 Gruppen ab: Trading, Authorization, Account Management, Utilities. Unterstützt OAuth 2.0 (neu/beta), OAuth 1.0a und Client Portal Gateway.

## When to Use

- App entwickeln die mit IBKR handelt (Orders, Market Data, Portfolio)
- IBKR Authentication implementieren (OAuth 2.0, OAuth 1.0a, CP Gateway)
- WebSocket Streaming für Live-Marktdaten
- Account Management (Banking, Transfers, Reports)
- n8n Workflows mit IBKR HTTP Request Nodes

## When NOT to Use

- TWS Desktop API (socket-based, anderes Protokoll)
- FIX Protocol Anbindung
- IBKR Mobile App Entwicklung

## Base URLs

| Umgebung | URL | Auth |
|----------|-----|------|
| **Production (Trading)** | `https://api.ibkr.com/v1/api` | OAuth 2.0 / 1.0a |
| **Production (Alpha)** | `https://api.ibkr.com/alpha/api` | OAuth 2.0 / 1.0a |
| **Client Portal Gateway** | `https://localhost:5000/v1/api` | Session Cookie |
| **Account Management** | `https://api.ibkr.com/gw/api/v1` | HTTPS / Signed JWT |
| **Sandbox** | `https://qa.interactivebrokers.com` | — |
| **OpenAPI Spec** | `https://api.ibkr.com/gw/api/v3/api-docs` | — |
| **WebSocket** | `wss://api.ibkr.com/v1/api/ws` | Bearer / OAuth Token / Cookie |

## Authentication Quick Reference

### Methode 1: Client Portal Gateway (localhost:5000)

Für Individual-Accounts. Java Gateway lokal starten, Login via Browser.

```
1. Gateway starten → localhost:5000
2. Browser-Login → Session Cookie gesetzt
3. API-Calls mit Cookie: `api=<32-char-session>`
4. Keep-Alive: POST /tickle (alle 60s empfohlen)
5. Session läuft um Mitternacht NY/Zug/HK ab (max 24h)
```

**Zwei Session-Tiers:**
- **Read-Only** (Portfolio-Endpoints `/portfolio/*`) — kein Brokerage-Login nötig
- **Brokerage** (Trading-Endpoints `/iserver/*`) — erfordert aktive Session

### Methode 2: OAuth 2.0 (Unified API — Beta)

Neue einheitliche Auth für alle Produkte. Ersetzt langfristig OAuth 1.0a.

```
POST /oauth2/api/v1/token
Content-Type: application/x-www-form-urlencoded

clientId=...&clientAuthenticationMethod=private_key_jwt&clientAssertion=...
```

**Response:** `access_token` (JWT Bearer), `expires_in` = 86399s (~24h)

**Client Auth Methods:** `client_secret_basic`, `client_secret_post`, `private_key_jwt`

**Scopes:** `echo.read`, `bank-instructions.write`, `transfers.write`, `accounts.read`, `accounts.write`, `statements.read`, `sso-sessions.write`, ...

### Methode 3: OAuth 1.0a (Trading)

Für first-party und third-party Trading-Zugriff.

```
1. POST /oauth/request_token → temp token (RSA-SHA256)
2. User autorisiert bei IBKR
3. POST /oauth/access_token → permanenter Token
4. POST /oauth/live_session_token → DH-Challenge → LST Shared Secret
```

## Rate Limits

| Scope | Limit | Penalty |
|-------|-------|---------|
| **Global (OAuth)** | 50 req/s pro Username | 10 min Penalty Box |
| **Client Portal Gateway** | 10 req/s | 10 min Penalty Box |
| **Market Data Snapshot** | 10 req/s | — |
| **Market Data History** | 5 concurrent | — |
| **SSO Validate** | 1 req/min | — |
| **Portfolio Accounts** | 1 req/5s | — |
| **Scanner Params** | 1 req/15min | — |
| **PA Performance** | 1 req/15min | — |
| **Trades** | 1 req/5s | — |
| **PnL Partitioned** | 1 req/5s | — |

**Wiederholte Verstöße:** Permanenter IP-Block möglich.

## Endpoint-Kategorien (154 Endpoints)

| Gruppe | Kategorie | Endpoints | Details |
|--------|-----------|-----------|---------|
| **Trading** | Session | 5 | Auth Status, Tickle, Logout |
| | Accounts | 11 | Kontoliste, Summaries, Suche |
| | Alerts | 6 | Erstellen, Aktivieren, Löschen |
| | Contracts | 17 | Suche, Info, Strikes, Algos |
| | Event Contracts | 5 | Prediction Markets (Forecast) |
| | FA Allocation | 18 | Model Portfolio Management |
| | FYI/Notifications | 11 | Alerts, Disclaimers, Delivery |
| | Market Data | 4 | Snapshot, History, Unsubscribe |
| | Orders | 11 | Place, Modify, Cancel, Whatif |
| | Portfolio | 10 | Positions, Allocation, Ledger |
| | Portfolio Analyst | 3 | Performance, Transactions |
| | Scanner | 2 | Params, Run |
| | Watchlists | 4 | CRUD Watchlists |
| | WebSocket | 1 | Live Streaming |
| | OAuth 1.0a | 3 | Request/Access/LST Token |
| **Authorization** | OAuth 2.0 Token | 1 | JWT Bearer Token |
| | SSO Sessions | 2 | Browser + Headless SSO |
| **Account Mgmt** | Banking | 18 | Transfers, Bank Instructions |
| | Accounts | 11 | Create, Update, KYC, Status |
| | Reports | 6 | Statements, Tax, Confirmations |
| | Utilities | 9 | Balances, Enumerations, Forms |
| **Utilities** | Echo | 2 | Connectivity Test |
| **Pre-Trade** | Compliance | 2 | PTC CSV Verify/Apply |

→ Vollständige Endpoint-Details: siehe [endpoints.md](endpoints.md)
→ Market Data Field Codes: siehe [field-codes.md](field-codes.md)
→ Workflow-Patterns: siehe [patterns.md](patterns.md)

## HTTP Status Codes

| Code | Bedeutung |
|------|-----------|
| 200 | Erfolg |
| 400 | Ungültiges Format / fehlende Pflichtfelder |
| 401 | Ungültiger oder abgelaufener Token |
| 403 | Unzureichende Berechtigungen / JWT-Validierung fehlgeschlagen |
| 404 | Resource nicht gefunden |
| 429 | Rate Limit überschritten → 10 min Penalty |
| 500 | Server-Fehler (oft ungültige accountId) |
| 503 | Service nicht verfügbar (Timeout >10s) |

## Common Mistakes

| Fehler | Lösung |
|--------|--------|
| `/iserver/*` Calls ohne Brokerage-Session | Erst `POST /iserver/auth/ssodh/init` oder Login via Gateway |
| Session läuft ab | `POST /tickle` alle 60s, Session-Reset um Mitternacht |
| Market Data "no data" | Erster Snapshot-Call ist Pre-Flight, zweiter liefert Daten |
| Nur ein Brokerage-Session pro User | Nicht gleichzeitig TWS + Web API nutzen |
| Rate Limit 429 | 10 min warten, Requests throttlen |
| Order-Confirmation-Loop | `POST /iserver/reply/{replyId}` mit `confirmed: true` |
| Nur IBKR Pro unterstützt | IBKR Lite Accounts funktionieren nicht |

## Wichtige Architektur-Hinweise

- **Eine Brokerage-Session pro Username** — TWS, Client Portal, Web API teilen sich die Session
- `/portfolio/*` Endpoints laufen auf separatem Backend (read-only, kein Brokerage-Login nötig)
- IBKR vereinheitlicht alle APIs zu einer **Unified Web API** mit OAuth 2.0 (aktuell Beta)
- **Combo/Spread Orders** nutzen `conidex` statt `conid`: Format `{spread_conid};;;{leg1}/{ratio},{leg2}/{ratio}`

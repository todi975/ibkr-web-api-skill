# IBKR Web API — Workflow Patterns

## Pattern 1: Session Lifecycle

### Client Portal Gateway (Individual)

```
┌─────────────┐    ┌──────────────┐    ┌───────────────┐
│ Gateway      │───>│ Browser-Login │───>│ Session aktiv  │
│ starten      │    │ localhost:5000│    │ Cookie gesetzt │
└─────────────┘    └──────────────┘    └───────┬───────┘
                                                │
                                    ┌───────────▼───────────┐
                                    │ Polling-Loop:         │
                                    │ POST /tickle (60s)    │
                                    │ POST /iserver/auth/   │
                                    │   status (5min)       │
                                    └───────────┬───────────┘
                                                │
                                    ┌───────────▼───────────┐
                                    │ Session abgelaufen?   │
                                    │ → POST /iserver/      │
                                    │   reauthenticate      │
                                    └───────────────────────┘
```

**Code-Beispiel (TypeScript):**
```typescript
class IBKRSession {
  private baseUrl = 'https://localhost:5000/v1/api';
  private keepAliveInterval: NodeJS.Timeout;

  async init(): Promise<void> {
    // Brokerage Session initialisieren
    const status = await this.post('/iserver/auth/status');
    if (!status.authenticated) {
      await this.post('/iserver/auth/ssodh/init');
    }
    // Keep-Alive starten
    this.keepAliveInterval = setInterval(() => {
      this.post('/tickle');
    }, 60_000);
  }

  async checkSession(): Promise<boolean> {
    const res = await this.post('/iserver/auth/status');
    return res.authenticated && res.connected;
  }

  destroy(): void {
    clearInterval(this.keepAliveInterval);
    this.post('/logout');
  }
}
```

### OAuth 2.0 (Unified API)

```
┌───────────────┐    ┌──────────────────┐    ┌──────────────┐
│ POST /oauth2/ │───>│ access_token     │───>│ API Calls mit│
│ api/v1/token  │    │ (24h gültig)     │    │ Bearer Token │
└───────────────┘    └──────────────────┘    └──────────────┘
```

**Code-Beispiel:**
```typescript
async function getOAuth2Token(clientId: string, clientSecret: string): Promise<string> {
  const res = await fetch('https://api.ibkr.com/oauth2/api/v1/token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      clientId,
      clientAuthenticationMethod: 'client_secret_post',
      clientSecret,
    }),
  });
  const data = await res.json();
  return data.access_token; // JWT Bearer, 86399s gültig
}
```

---

## Pattern 2: Order Lifecycle

```
┌──────────┐   ┌───────────┐   ┌──────────────┐   ┌──────────┐
│ What-If  │──>│ Submit    │──>│ Reply Loop   │──>│ Monitor  │
│ Preview  │   │ Order     │   │ (Bestätigung)│   │ Status   │
└──────────┘   └───────────┘   └──────────────┘   └──────────┘
```

### Schritt 1: Order-Vorschau (What-If)
```typescript
const preview = await api.post(`/iserver/account/${accountId}/orders/whatif`, {
  orders: [{
    conid: 265598,        // AAPL
    orderType: 'LMT',
    side: 'BUY',
    tif: 'DAY',
    quantity: 100,
    price: 150.00,
  }]
});
// → Zeigt Margin Impact, Commission, Equity Changes
```

### Schritt 2: Order aufgeben
```typescript
const result = await api.post(`/iserver/account/${accountId}/orders`, {
  orders: [{
    conid: 265598,
    orderType: 'LMT',
    side: 'BUY',
    tif: 'DAY',
    quantity: 100,
    price: 150.00,
  }]
});
```

### Schritt 3: Bestätigungs-Loop
```typescript
// IBKR kann Rückfragen stellen (z.B. "Are you sure?")
if (result[0].id && result[0].message) {
  // Reply-Message bestätigen
  const confirm = await api.post(`/iserver/reply/${result[0].id}`, {
    confirmed: true
  });
}
```

### Schritt 4: Status überwachen
```typescript
const status = await api.get(`/iserver/account/order/status/${orderId}`);
// status: PreSubmitted, Submitted, Filled, Cancelled, Inactive
```

### Order-Typen
| orderType | Beschreibung |
|-----------|--------------|
| `MKT` | Market Order |
| `LMT` | Limit Order |
| `STP` | Stop Order |
| `STOP_LIMIT` | Stop-Limit Order |
| `MIDPRICE` | Midpoint Price |
| `TRAIL` | Trailing Stop |
| `TRAILLMT` | Trailing Stop Limit |

### Time-in-Force
| tif | Beschreibung |
|-----|--------------|
| `DAY` | Tagesgültig |
| `GTC` | Good Till Cancel |
| `IOC` | Immediate or Cancel |
| `OPG` | Market on Open |

---

## Pattern 3: Market Data Streaming (WebSocket)

```
┌──────────┐    ┌───────────┐    ┌──────────────┐
│ Connect  │───>│ Subscribe │───>│ Process      │
│ WebSocket│    │ Channels  │    │ Messages     │
└──────────┘    └───────────┘    └──────────────┘
```

**Code-Beispiel (TypeScript):**
```typescript
const ws = new WebSocket('wss://api.ibkr.com/v1/api/ws?oauth_token=...');

ws.onopen = () => {
  // Market Data für AAPL (conid 265598) subscriben
  ws.send('smd+265598+{"fields":["31","84","86","87","82","83"]}');

  // Mehrere Instrumente gleichzeitig
  ws.send('smd+8314+{"fields":["31","84","86","87"]}');  // IBM
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);

  if (data.topic?.startsWith('smd+')) {
    const conid = data.topic.split('+')[1];
    console.log(`${conid}: Last=${data['31']}, Bid=${data['84']}, Ask=${data['86']}`);
  }

  // Order Notifications (Server-side)
  if (data.topic === 'sor') {
    console.log('Order Update:', data);
  }

  // System Messages
  if (data.topic === 'system') {
    console.log('System:', data);
  }
};

// Unsubscribe
ws.send('umd+265598+{}');

// Alle Unsubscribe
ws.send('umds+{}');
```

### WebSocket Topics
| Topic | Beschreibung |
|-------|--------------|
| `smd+{conid}` | Market Data Subscribe |
| `umd+{conid}` | Market Data Unsubscribe |
| `umds` | Alle Market Data Unsubscribe |
| `sor` | Order Updates |
| `ntf` | Server Notifications/Prompts |
| `system` | System Messages |
| `blt` | Bulletin Messages |
| `sts` | Authentication Status |

---

## Pattern 4: Contract Discovery

```
┌──────────────┐    ┌───────────────┐    ┌──────────────┐
│ Symbol suchen│───>│ Contract Info │───>│ Strikes/     │
│ POST secdef/ │    │ GET contract/ │    │ Derivatives  │
│ search       │    │ {conid}/info  │    │ suchen       │
└──────────────┘    └───────────────┘    └──────────────┘
```

```typescript
// 1. Symbol suchen
const results = await api.post('/iserver/secdef/search', {
  symbol: 'AAPL',
  name: false,  // Suche nach Symbol, nicht Firmenname
});
// → [{ conid: 265598, companyName: "APPLE INC", ... }]

// 2. Contract Details
const info = await api.get(`/iserver/contract/265598/info`);
// → { symbol, secType, exchange, currency, ... }

// 3. Option Strikes (falls Options)
const strikes = await api.get('/iserver/secdef/strikes', {
  params: { conid: 265598, sectype: 'OPT', month: '202403' }
});
// → { call: [140, 145, 150, ...], put: [140, 145, 150, ...] }

// 4. Futures
const futures = await api.get('/trsrv/futures', {
  params: { symbols: 'ES' }
});
```

---

## Pattern 5: Watchlist Management

```typescript
// Alle Watchlists abrufen
const lists = await api.get('/iserver/watchlists');
// → [{ id: "123", name: "Tech Stocks" }, ...]

// Einzelne Watchlist
const watchlist = await api.get('/iserver/watchlist', {
  params: { id: '123' }
});

// Watchlist erstellen
await api.post('/iserver/watchlist', {
  id: 'my-list',
  name: 'Meine Aktien',
  rows: [
    { C: 265598, H: 'AAPL' },   // conid + Hinweis
    { C: 8314, H: 'IBM' },
  ]
});

// Watchlist löschen
await api.delete('/iserver/watchlist', {
  params: { id: 'my-list' }
});
```

---

## Pattern 6: Portfolio-Monitoring

```typescript
// 1. Konten abrufen (kein Brokerage-Login nötig)
const accounts = await api.get('/portfolio/accounts');
const accountId = accounts[0].accountId;

// 2. Positionen (paginiert, Seite 0)
const positions = await api.get(`/portfolio/${accountId}/positions/0`);
for (const pos of positions) {
  console.log(`${pos.contractDesc}: ${pos.position} @ ${pos.avgPrice}`);
}

// 3. Cash Balances
const ledger = await api.get(`/portfolio/${accountId}/ledger`);
// → { EUR: { cashbalance, settledcash }, USD: { ... } }

// 4. Echtzeit-PnL (erfordert Brokerage Session)
const pnl = await api.get('/iserver/account/pnl/partitioned');
// → { upnl: { DU123456: { ... } } }
```

---

## Pattern 7: Scanner

```typescript
// 1. Verfügbare Scanner-Parameter holen (cachen! 1 req/15min)
const params = await api.get('/iserver/scanner/params');
// → XML mit scan_type_list, location_tree, filter_list

// 2. Scanner ausführen
const results = await api.post('/iserver/scanner/run', {
  instrument: 'STK',
  type: 'TOP_PERC_GAIN',
  location: 'STK.US.MAJOR',
  filter: [
    { code: 'priceAbove', value: 5 },
    { code: 'marketCapAbove1e6', value: 1000 },
  ]
});
```

---

## Pattern 8: Fehlerbehandlung

```typescript
class IBKRClient {
  private async request(method: string, path: string, body?: any): Promise<any> {
    const res = await fetch(`${this.baseUrl}${path}`, {
      method,
      headers: { 'Content-Type': 'application/json' },
      body: body ? JSON.stringify(body) : undefined,
    });

    // Rate Limit
    if (res.status === 429) {
      console.warn('Rate limited! Warte 10 Minuten...');
      await this.delay(600_000);
      return this.request(method, path, body);
    }

    // Session abgelaufen
    if (res.status === 401) {
      await this.refreshSession();
      return this.request(method, path, body);
    }

    // Brokerage Session nicht aktiv
    if (res.status === 503) {
      const data = await res.json();
      if (data.error === 'not authenticated') {
        await this.post('/iserver/auth/ssodh/init');
        return this.request(method, path, body);
      }
    }

    return res.json();
  }
}
```

---

## Combo/Spread Order — Currency Conids

| Währung | Spread Conid |
|---------|-------------|
| USD | 28812380 |
| EUR | 12087797 |
| JPY | 12087820 |
| GBP | 12087808 |
| AUD | 14433401 |
| CAD | 12087810 |
| CHF | 12087815 |
| HKD | 12087817 |

**Format:** `{spread_conid};;;{leg1_conid}/{ratio},{leg2_conid}/{ratio}`

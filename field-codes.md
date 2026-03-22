# IBKR Market Data Field Codes

Field Codes für `GET /iserver/marketdata/snapshot` Parameter `fields` und WebSocket Streaming.

## Basis-Felder

| Code | Name | Beschreibung |
|------|------|--------------|
| 31 | Last Price | Letzter Handelspreis (C=vorheriger Close, H=Halted) |
| 55 | Symbol | Ticker-Symbol |
| 58 | Text | Beschreibungstext |
| 70 | High | Tageshoch |
| 71 | Low | Tagestief |
| 82 | Change | Preisänderung seit Close |
| 83 | Change % | Preisänderung % seit Close |
| 84 | Bid Price | Höchstes Gebot |
| 85 | Ask Size | Ask-Volumen |
| 86 | Ask Price | Niedrigstes Angebot |
| 87 | Volume | Tagesvolumen |
| 88 | Bid Size | Bid-Volumen |

## Position & P&L

| Code | Name | Beschreibung |
|------|------|--------------|
| 73 | Market Value | Aktueller Marktwert der Position |
| 74 | Avg Price | Durchschnittspreis der Position |
| 75 | Unrealized PnL | Unrealisierter Gewinn/Verlust |
| 76 | Formatted Position | Formatierte Position |
| 77 | Formatted Unrealized PnL | Formatierter unreal. P&L |
| 78 | Daily PnL | Seit letztem Close (Echtzeit) |
| 79 | Realized PnL | Realisierter P&L |
| 80 | Unrealized PnL % | Unrealisierter P&L in % |
| 7292 | Cost Basis | Einstandswert |
| 7920 | Daily PnL Raw | Tages-P&L (Rohwert) |
| 7921 | Cost Basis Raw | Einstandswert (Rohwert) |

## Identifikation & Klassifikation

| Code | Name | Beschreibung |
|------|------|--------------|
| 6004 | Exchange | Börse |
| 6008 | Conid | IBKR Contract Identifier |
| 6070 | SecType | Asset-Klasse |
| 6072 | Months | Verfügbare Monate |
| 6073 | Regular Expiry | Regulärer Verfall |
| 6119 | Marker | Market Data Delivery Methode |
| 6457 | Underlying Conid | Conid des Underlyings |
| 6508 | Service Params | — |
| 6509 | Market Data Availability | Frozen/Delayed/Book/etc. |
| 7051 | Company Name | Firmenname |
| 7094 | Conid + Exchange | Kombiniert |
| 7184 | canBeTraded | 1=true, 0=false |
| 7219 | Contract Description | Beschreibung |
| 7220 | Contract Description | Beschreibung (alt) |
| 7221 | Listing Exchange | Listing-Börse |
| 7280 | Industry | Branche |
| 7281 | Category | Kategorie |
| 7768 | hasTradingPermissions | 1=true, 0=false |

## Bid/Ask Details

| Code | Name | Beschreibung |
|------|------|--------------|
| 7057 | Ask Exchange | Ask-Börse |
| 7058 | Last Exchange | Letzte Börse |
| 7059 | Last Size | Letztes Volumen |
| 7068 | Bid Exchange | Bid-Börse |

## Technische Indikatoren

| Code | Name | Beschreibung |
|------|------|--------------|
| 7282 | Average Volume | 90-Tage-Durchschnitt |
| 7293 | 52 Week High | 52-Wochen-Hoch |
| 7294 | 52 Week Low | 52-Wochen-Tief |
| 7295 | Open | Eröffnungskurs |
| 7296 | Close | Schlusskurs |
| 7674 | EMA(200) | 200-Tage EMA |
| 7675 | EMA(100) | 100-Tage EMA |
| 7676 | EMA(50) | 50-Tage EMA |
| 7677 | EMA(20) | 20-Tage EMA |
| 7678 | Price/EMA(200) | Ratio - 1 |
| 7679 | Price/EMA(100) | Ratio - 1 |
| 7724 | Price/EMA(50) | Ratio - 1 |
| 7681 | Price/EMA(20) | Ratio - 1 |
| 7682 | Change Since Open | Änderung seit Eröffnung |
| 7741 | Prior Close | Vorheriger Schlusskurs |
| 7762 | Volume Long | Volumen (hohe Präzision) |

## Options-Felder

| Code | Name | Beschreibung |
|------|------|--------------|
| 7084 | Implied Vol/Hist Vol % | IV/HV Ratio |
| 7085 | Put/Call Interest | Open Interest Ratio |
| 7086 | Put/Call Volume | Volume Ratio |
| 7087 | Hist Vol % | 30-Tage HV |
| 7088 | Hist Vol Close % | HV basierend auf Close |
| 7089 | Option Volume | Options-Volumen |
| 7283 | Option Implied Vol % | Aus 2 Verfallmonaten |
| 7285 | Put/Call Ratio | P/C Ratio |
| 7308 | Delta | Grieche |
| 7309 | Gamma | Grieche |
| 7310 | Theta | Grieche |
| 7311 | Vega | Grieche |
| 7607 | Option Volume Change % | vs. Durchschnitt |
| 7633 | Implied Vol % | Strike-spezifisch |
| 7638 | Option Open Interest | Options OI |

## Dividenden & Fundamentals

| Code | Name | Beschreibung |
|------|------|--------------|
| 7655 | Morningstar Rating | Erfordert Abo |
| 7671 | Dividends | Nächste 12 Monate pro Aktie |
| 7672 | Dividends TTM | Letzte 12 Monate pro Aktie |

## Short-Selling

| Code | Name | Beschreibung |
|------|------|--------------|
| 7636 | Shortable Shares | Verfügbare Aktien |
| 7637 | Fee Rate | Leihgebühr |
| 7644 | Shortable | Schwierigkeitsgrad |
| 7943 | Rebate Rate | Fed Funds minus Borrow Rate |

## Sonstige

| Code | Name | Beschreibung |
|------|------|--------------|
| 7635 | Mark | Mark Price |
| 7639 | % of Mark Value | Prozent des Mark-Werts |
| 7694 | Prob Max Return | Maximale Renditewahrscheinlichkeit |
| 7695 | Break Even | Break-Even-Punkt |
| 7696 | SPX Delta | Beta-weighted SPX Delta |
| 7697 | Futures Open Interest | Futures OI |
| 7700 | Prob Max Return | (alt) |
| 7702 | Prob Max Loss | Max. Verlustwahrscheinlichkeit |
| 7703 | Profit Probability | Gewinnwahrscheinlichkeit |
| 7714 | Last Trading Date | Letzter Handelstag |

## Bond-Felder

| Code | Name | Beschreibung |
|------|------|--------------|
| 7698 | Last Yield | Rendite zum letzten Preis |
| 7699 | Bid Yield | Rendite zum Bid |
| 7720 | Ask Yield | Rendite zum Ask |
| 7704 | Bond Organization Type | Emittenten-Typ |
| 7705 | Bond Debt Class | Schuldenklasse |
| 7706 | Bond Ratings | Bewertungen |
| 7707 | Bond State | Emittenten-Staat |
| 7708 | Bond Type | Anleihe-Typ |
| 7715 | Issue Date | Ausgabedatum |

## Event-Felder (WSH-Abo erforderlich)

| Code | Name | Beschreibung |
|------|------|--------------|
| 7683-7690 | Upcoming/Recent Events | Firmenevents (WSH-Abo nötig) |

---

## Empfohlene Field-Sets

### Watchlist / Überblick
```
fields=31,55,82,83,84,86,87,7295,7296,7293,7294
```
Last, Symbol, Change, Change%, Bid, Ask, Volume, Open, Close, 52wH, 52wL

### Portfolio-Monitoring
```
fields=31,55,73,74,75,78,79,7292
```
Last, Symbol, MarketValue, AvgPrice, UnrealPnL, DailyPnL, RealPnL, CostBasis

### Options-Analyse
```
fields=31,84,86,7308,7309,7310,7311,7633,7638
```
Last, Bid, Ask, Delta, Gamma, Theta, Vega, IV, OpenInterest

### Technische Analyse
```
fields=31,70,71,87,7295,7674,7675,7676,7677,7282
```
Last, High, Low, Volume, Open, EMA200, EMA100, EMA50, EMA20, AvgVolume

# Replay Godzilla God beta 039 — 48h reali Binance EUR

## Dataset
- Finestra: 18/12/2026 16:41 → 20/12/2026 16:40 (Europe/Rome, CET)
- Fonte: candele pubbliche Binance `1m` (ogni candela = 1 tick), 48,0 h, 0 buchi >120s
- Coppie EUR: 29 · Tick totali: 334.080
- BTC buy & hold nel periodo: **+3,66%**
- Capitale simulato: 500 EUR, parametri standard

## Liquidità EUR (24h)
`Liquidità EUR: 4 attive / 5 quota ridotta / 20 bloccate (<50k)`
- Attive (≥150k): BTC 2,73M, ETH 2,11M, XRP 1,22M, SOL 1,02M
- Quota ridotta (50k–150k): PEPE, EGLD, ADA, BNB, DOGE
- Bloccate (<50k): TRX, DOT, AVAX, LTC, RENDER, XLM, NEAR, ICP, SHIB, LINK, POL, VET, WLD, APT, WIN, BCH, SUI, ATOM, WLFI, S

## Replay normale
| Variante | Trade | Aperte | P/L aperto EUR | Netto EUR | Win% | Max DD | Verdetto |
|---|---|---|---|---|---|---|---|
| Baseline | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Trend finestra lunga | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Ingresso pullback | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Risk spread/volatilita' | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Stop largo | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Anti-laterale + Trend 5m + BTC | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Risk pacing + anti-correlazione | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Sizing dinamico su score | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Tutte le varianti | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |

Blocco più frequente: **Supervisore: volatilità oltre il limite (22)**. Controllo casuale non calcolabile (0 operazioni).

## Replay stress test (fee 0,10% + slippage 0,10% per lato)
| Variante | Trade | Aperte | P/L aperto EUR | Netto EUR | Win% | Max DD | Verdetto |
|---|---|---|---|---|---|---|---|
| Baseline | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Trend finestra lunga | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Ingresso pullback | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Risk spread/volatilita' | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Stop largo | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Anti-laterale + Trend 5m + BTC | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Risk pacing + anti-correlazione | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Sizing dinamico su score | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |
| Tutte le varianti | 0 | 0 | +0,00 | +0,00 | 0,0% | 0,00% | campione insufficiente |

Stesso blocco più frequente (22 × volatilità oltre il limite).

## Nota tecnica
La strategia è tarata su tick di pochi secondi; qui ogni tick è una candela da 1 minuto, quindi la volatilità per tick risulta ~gonfiata e il Supervisore blocca tutto. Risultato: 0 trade in tutte le varianti, nessun confronto possibile.

## Prompt per ChatGPT
Analizza questo report (in italiano, conciso):
a) qualche variante merita promozione live o tuning? (0 trade ovunque)
b) 2–3 takeaway concreti su parametri/logica (es. normalizzare la volatilità per intervallo 1m vs tick live, soglia Supervisore)
c) serve passare a USDC (più coppie liquide), usare dati 1s o una finestra più lunga?

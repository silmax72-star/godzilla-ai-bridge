# Godzilla God beta 040 - Replay 48h reale Binance EUR (normale + stress test)

Periodo 18/12 16:41 -> 20/12 16:40 CET, 29 coppie EUR, 334.080 tick, 0 buchi. BTC buy & hold +3,66%. Liquidità EUR: 4 attive / 5 quota ridotta / 20 bloccate (<50k).

Fix beta 040: volatilità normalizzata per timeframe sul Replay 1m (solo ultima candela OHLC) + diagnostica volatilità vs soglia. Live invariato (MAX_RANGE_60S_PCT = 3.0).

Diagnostica volatilità (1m): massimo 11,45%, soglia 3,00%, valutazioni bloccate 17 (blocchi "volatilità oltre il limite": 15, beta 039: 22). Blocco principale ora: liquidità 24h sotto 50.000 EUR (56.367).

## Normale

| Variante | Trade | Vincenti % | Media % | Netto EUR | Max DD % | Batte casuale |
|---|---|---|---|---|---|---|
| Baseline | 28 | 39.3 | -0.554 | -14.97 | -3.72 | no |
| Trend finestra lunga | 19 | 31.6 | -0.731 | -13.33 | -3.32 | no |
| Ingresso pullback | 0 | 0.0 | +0.000 | +0.00 | 0.00 | sì |
| Risk spread/volatilita' | 28 | 39.3 | -0.554 | -14.97 | -3.72 | no |
| Stop largo | 28 | 35.7 | -0.549 | -14.82 | -3.69 | no |
| Anti-laterale + Trend 5m + BTC | 7 | 0.0 | -1.179 | -7.70 | -1.55 | no |
| Risk pacing + anti-correlazione | 19 | 26.3 | -0.573 | -10.34 | -2.46 | no |
| Sizing dinamico su score | 30 | 46.7 | -0.463 | -18.05 | -4.46 | no |
| Tutte le varianti | 0 | 0.0 | +0.000 | +0.00 | 0.00 | sì |

## Stress test (fee 0,10% + slippage 0,10% per lato)

| Variante | Trade | Vincenti % | Media % | Netto EUR | Max DD % | Batte casuale |
|---|---|---|---|---|---|---|
| Baseline | 28 | 32.1 | -0.594 | -15.83 | -3.85 | no |
| Trend finestra lunga | 20 | 30.0 | -0.770 | -14.61 | -3.53 | no |
| Ingresso pullback | 0 | 0.0 | +0.000 | +0.00 | 0.00 | sì |
| Risk spread/volatilita' | 28 | 32.1 | -0.594 | -15.83 | -3.85 | no |
| Stop largo | 27 | 25.9 | -0.631 | -16.46 | -3.98 | no |
| Anti-laterale + Trend 5m + BTC | 8 | 0.0 | -1.354 | -9.24 | -1.85 | no |
| Risk pacing + anti-correlazione | 19 | 15.8 | -0.708 | -12.65 | -2.90 | no |
| Sizing dinamico su score | 30 | 36.7 | -0.504 | -18.93 | -4.59 | no |
| Tutte le varianti | 0 | 0.0 | +0.000 | +0.00 | 0.00 | sì |

Verdetto Replay: CAMPIONE INSUFFICIENTE (28 trade, servono >=100). Nessuna variante da promuovere live.

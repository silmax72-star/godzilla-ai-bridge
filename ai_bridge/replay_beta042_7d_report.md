# Godzilla God beta 042 - Replay 7 giorni reali Binance EUR

Stesso dataset 7d della beta 040/041 (168h, 29 coppie EUR, budget 500).

| Modo | Variante | Trade | Win % | Netto EUR | Max DD % | MFE medio % | MAE medio % | Verdetto |
|---|---|---|---|---|---|---|---|---|
| normale | Baseline | 101 | 32.7 | -53.30 | -11.05 | 0.71 | -0.69 | nessun vantaggio dimostrato |
| normale | Anti-laterale + Trend 5m + BTC | 13 | 23.1 | -9.84 | -2.50 | 0.73 | -0.87 | campione insufficiente (<100) |
| normale | Momentum+Stop tuning v2 | 47 | 29.8 | -25.95 | -5.35 | 0.67 | -0.63 | campione insufficiente (<100) |
| stress | Baseline | 100 | 28.0 | -60.20 | -12.35 | 0.67 | -0.72 | nessun vantaggio dimostrato |
| stress | Anti-laterale + Trend 5m + BTC | 14 | 14.3 | -13.83 | -3.26 | 0.64 | -0.85 | campione insufficiente (<100) |
| stress | Momentum+Stop tuning v2 | 47 | 27.7 | -25.57 | -5.25 | 0.68 | -0.66 | campione insufficiente (<100) |

### Uscite Momentum+Stop tuning v2 (normale)

| Motivo | Trade | Media % | Win % | Netto EUR |
|---|---|---|---|---|
| durata massima Momentum+Stop | 19 | -0.19 | 31.6 | -3.62 |
| failed breakout | 5 | -1.10 | 0.0 | -5.49 |
| net lock | 1 | 0.23 | 100.0 | 0.23 |
| stop loss | 14 | -1.57 | 0.0 | -22.04 |
| trailing stop | 8 | 0.62 | 87.5 | 4.97 |

### Uscite Momentum+Stop tuning v2 (stress)

| Motivo | Trade | Media % | Win % | Netto EUR |
|---|---|---|---|---|
| durata massima Momentum+Stop | 22 | -0.29 | 31.8 | -6.41 |
| failed breakout | 5 | -1.16 | 0.0 | -5.78 |
| net lock | 1 | 0.13 | 100.0 | 0.13 |
| stop loss | 12 | -1.50 | 0.0 | -18.05 |
| trailing stop | 7 | 0.65 | 71.4 | 4.55 |

Variante v2 OFF di default su LIVE; strategia e soglie LIVE invariate. Nessuna variante batte il controllo casuale.

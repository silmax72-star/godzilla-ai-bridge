# Godzilla God beta 040 - Replay 7 giorni (168h) reale Binance EUR 1m (normale + stress test)

Periodo 13/12 -> 20/12 CET (168h), 29 coppie EUR, 1.169.280 tick, 0 buchi. BTC buy & hold -1,88%. Liquidità EUR: 4 attive / 5 quota ridotta / 20 bloccate (<50k).
Diagnostica volatilità (1m): massimo 35,96%, soglia 3,00%, valutazioni bloccate 69 (blocchi "volatilità oltre il limite": 66). Blocco principale: liquidità 24h sotto 50.000 EUR.

## Normale - riepilogo

~~~
=== REPLAY GODZILLA GOD ===
Dati: 168.0 h, 1,169,280 tick, 0 buchi >120s (0.00 h), righe scartate 0
Volatilità Replay (1m): ultimo range 0.00%, massimo 35.96%, soglia 3.00%, valutazioni bloccate 69
Liquidità EUR: 4 attive / 5 quota ridotta / 20 bloccate (<50k)
BTC buy & hold nel periodo: -1.88%

Strategia: 101 trade · vincenti 32.7% · media -0.563% CI95 [-0.797%, -0.337%]
  posizioni aperte a fine finestra: 0 (P/L non realizzato: +0.00 EUR)
  netto -53.30 EUR · rendimento -10.66% · profit factor 0.26 · max drawdown -11.05% · tenuta media 100.4 min
  uscita durata massima: 61 · media -0.064% · -3.49 EUR
  uscita stop loss: 34 · media -1.850% · -58.55 EUR
  uscita trailing stop: 6 · media +1.650% · +8.74 EUR
  strategia dip: 49 · media -0.616% · -26.61 EUR
  strategia momentum: 52 · media -0.514% · -26.69 EUR
Controllo casuale #1: 90 trade · media -0.413% · netto -30.45 EUR · rendimento -6.13%
Controllo casuale #2: 99 trade · media -0.429% · netto -33.28 EUR · rendimento -6.70%
Controllo casuale #3: 106 trade · media -0.275% · netto -27.13 EUR · rendimento -5.43%
Blocchi più frequenti: Supervisore: liquidità 24h sotto 50.000 EUR (195539); Supervisore: volatilità oltre il limite (66)

VERDETTO: NESSUN VANTAGGIO DIMOSTRATO: l'intervallo di confidenza al 95% della media per trade include lo zero o valori negativi.
~~~

### CONFRONTO VARIANTI TEAM (normale)

| Variante | Trade | Vincenti % | Media % | Netto EUR | Max DD % | Batte casuale | Verdetto |
|---|---|---|---|---|---|---|---|
| Baseline | 101 | 32.7 | -0.563 | -53.30 | -11.05 | no | nessun vantaggio dimostrato |
| Trend finestra lunga | 79 | 26.6 | -0.675 | -49.11 | -9.86 | no | campione insufficiente (<100) |
| Ingresso pullback | 0 | 0.0 | +0.000 | +0.00 | 0.00 | sì | campione insufficiente (<100) |
| Risk spread/volatilita' | 101 | 32.7 | -0.563 | -53.30 | -11.05 | no | nessun vantaggio dimostrato |
| Stop largo | 98 | 35.7 | -0.520 | -49.58 | -10.31 | no | campione insufficiente (<100) |
| Anti-laterale + Trend 5m + BTC | 13 | 23.1 | -0.799 | -9.84 | -2.50 | no | campione insufficiente (<100) |
| Risk pacing + anti-correlazione | 77 | 29.9 | -0.506 | -35.36 | -7.44 | no | campione insufficiente (<100) |
| Sizing dinamico su score | 106 | 31.1 | -0.565 | -63.75 | -13.18 | no | nessun vantaggio dimostrato |
| Tutte le varianti | 0 | 0.0 | +0.000 | +0.00 | 0.00 | sì | campione insufficiente (<100) |

## Stress test (fee 0,10% + slippage 0,10% per lato) - riepilogo

~~~
=== REPLAY GODZILLA GOD ===
Dati: 168.0 h, 1,169,280 tick, 0 buchi >120s (0.00 h), righe scartate 0
Volatilità Replay (1m): ultimo range 0.00%, massimo 35.96%, soglia 3.00%, valutazioni bloccate 69
Stress test attivo: fee 0.10% + slippage 0.10% per lato
Liquidità EUR: 4 attive / 5 quota ridotta / 20 bloccate (<50k)
BTC buy & hold nel periodo: -1.88%

Strategia: 100 trade · vincenti 28.0% · media -0.662% CI95 [-0.901%, -0.435%]
  posizioni aperte a fine finestra: 0 (P/L non realizzato: +0.00 EUR)
  netto -60.20 EUR · rendimento -12.04% · profit factor 0.19 · max drawdown -12.35% · tenuta media 97.8 min
  uscita durata massima: 58 · media -0.129% · -7.44 EUR
  uscita stop loss: 36 · media -1.882% · -58.68 EUR
  uscita trailing stop: 6 · media +1.509% · +5.92 EUR
  strategia dip: 48 · media -0.680% · -28.95 EUR
  strategia momentum: 52 · media -0.645% · -31.25 EUR
Controllo casuale #1: 84 trade · media -0.411% · netto -29.65 EUR · rendimento -6.04%
Controllo casuale #2: 104 trade · media -0.431% · netto -38.11 EUR · rendimento -7.58%
Controllo casuale #3: 86 trade · media -0.541% · netto -37.10 EUR · rendimento -7.49%
Blocchi più frequenti: Supervisore: liquidità 24h sotto 50.000 EUR (194359); Supervisore: volatilità oltre il limite (66); Supervisore: pausa 60 min dopo 3 stop consecutivi (1); Supervisore: pausa 59 min dopo 3 stop consecutivi (1); Supervisore: pausa 58 min dopo 3 stop consecutivi (1)

VERDETTO: NESSUN VANTAGGIO DIMOSTRATO: l'intervallo di confidenza al 95% della media per trade include lo zero o valori negativi.
~~~

### CONFRONTO VARIANTI TEAM (stress)

| Variante | Trade | Vincenti % | Media % | Netto EUR | Max DD % | Batte casuale | Verdetto |
|---|---|---|---|---|---|---|---|
| Baseline | 100 | 28.0 | -0.662 | -60.20 | -12.35 | no | nessun vantaggio dimostrato |
| Trend finestra lunga | 79 | 24.1 | -0.773 | -50.05 | -10.01 | no | campione insufficiente (<100) |
| Ingresso pullback | 0 | 0.0 | +0.000 | +0.00 | 0.00 | sì | campione insufficiente (<100) |
| Risk spread/volatilita' | 100 | 28.0 | -0.662 | -60.20 | -12.35 | no | nessun vantaggio dimostrato |
| Stop largo | 99 | 31.3 | -0.647 | -60.12 | -12.34 | no | campione insufficiente (<100) |
| Anti-laterale + Trend 5m + BTC | 14 | 14.3 | -1.102 | -13.83 | -3.26 | no | campione insufficiente (<100) |
| Risk pacing + anti-correlazione | 77 | 24.7 | -0.603 | -41.94 | -8.69 | no | campione insufficiente (<100) |
| Sizing dinamico su score | 99 | 27.3 | -0.653 | -68.00 | -13.94 | no | campione insufficiente (<100) |
| Tutte le varianti | 0 | 0.0 | +0.000 | +0.00 | 0.00 | sì | campione insufficiente (<100) |

## Prompt per Claude Free / ChatGPT Free

Analizza questo Replay di 7 giorni reali (101 trade) di Godzilla God beta 040 e rispondi in italiano:
a) Verdetto sul campione 7 giorni: la strategia/le varianti hanno un vantaggio? Quali sono le cause principali delle perdite (stop loss, momentum, dip, durata massima)?
b) Proponi un tuning ESATTO di ingressi momentum e stop loss come NUOVA variante separata testabile nel Replay (es. "Momentum+Stop tuning") per la beta 041: parametri precisi (soglie, finestre, % stop, trailing, cooldown), logica e test pytest suggeriti. NON modificare la strategia live di default né le soglie (EUR 50k/150k, USDC/USDT 250k/750k, volatilità 3,00%, stop, capitale).

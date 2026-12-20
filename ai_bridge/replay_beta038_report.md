# Replay Godzilla God beta 038 – dati reali Binance EUR

## Registrazione
- Fonte: Binance pubblico `data-api.binance.vision` (klines `1s`, prezzo = close) + quoteVolume 24h live da `ticker/24hr`. Tick ricostruiti da klines reali, nessun dato sintetico.
- Finestra: 20/12/2026 15:17:11 → 16:07:10 CET (~50 min, 0 buchi)
- 15 coppie EUR (selezione del bot stesso, `recorder.fetch_universe`): SOLEUR, ETHEUR, XRPEUR, BTCEUR, EGLDEUR, VETEUR, WLFIEUR, ICPEUR, DOTEUR, WLDEUR, DOGEEUR, NEAREUR, LTCEUR, APTEUR, WINEUR
- Volume 24h (EUR): BTC 2,72M · ETH 2,10M · XRP 1,22M · SOL 1,02M · EGLD 111k · DOGE 71k · le altre < 32k
- Tick totali: 45.000 · BTC buy & hold nel periodo: -0,68%

## CONFRONTO VARIANTI TEAM – Normale
| Variante | Trade | Win | Netto | Max DD | Verdetto |
|---|---|---|---|---|---|
| Baseline | 0 | 0,0% | +0,00 EUR | -0,58% | campione insufficiente |
| Trend finestra lunga | 0 | 0,0% | +0,00 | 0,00% | insufficiente |
| Ingresso pullback | 0 | 0,0% | +0,00 | 0,00% | insufficiente |
| Risk spread/volatilita' | 0 | 0,0% | +0,00 | -0,58% | insufficiente |
| Stop largo | 0 | 0,0% | +0,00 | -0,58% | insufficiente |
| Anti-laterale + Trend 5m + BTC | 0 | 0,0% | +0,00 | 0,00% | insufficiente |
| Tutte le varianti | 0 | 0,0% | +0,00 | 0,00% | insufficiente |

Controlli casuali: 2 trade ciascuno, netto -3,10 / -3,21 / -3,13 EUR.

## CONFRONTO VARIANTI TEAM – Stress test (fee 0,10% + slippage 0,10% per lato)
| Variante | Trade | Win | Netto | Max DD | Verdetto |
|---|---|---|---|---|---|
| Baseline | 0 | 0,0% | +0,00 EUR | -0,62% | insufficiente |
| Trend finestra lunga | 0 | 0,0% | +0,00 | 0,00% | insufficiente |
| Ingresso pullback | 0 | 0,0% | +0,00 | 0,00% | insufficiente |
| Risk spread/volatilita' | 0 | 0,0% | +0,00 | -0,62% | insufficiente |
| Stop largo | 0 | 0,0% | +0,00 | -0,62% | insufficiente |
| Anti-laterale + Trend 5m + BTC | 0 | 0,0% | +0,00 | 0,00% | insufficiente |
| Tutte le varianti | 0 | 0,0% | +0,00 | 0,00% | insufficiente |

Controlli casuali: netto -3,24 / -3,34 / -3,33 EUR.
Blocco più frequente: "Supervisore: liquidità 24h sotto 50.000 EUR" (9).

## Domanda per ChatGPT Free
Analizza questi risultati: la variante "Anti-laterale + Trend 5m + BTC" batte la Baseline (soprattutto sotto stress test)? Valuta numero trade, win rate, P/L netto, drawdown e costi. Nota: in 50 minuti, con BTC in calo (-0,68%), nessuna variante ha aperto trade (i controlli casuali hanno perso ~3 EUR). Dai una raccomandazione chiara: promuovere a live, ritoccare le soglie, oppure continuare a testare su registrazioni più lunghe (quante ore servono per ≥100 trade?).

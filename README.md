[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/dewhush/makefun-btc-scalp-race/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/dewhush/makefun-btc-scalp-race/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

Entry for the make.fun bounty: https://make.fun/bounty/btc-race-4h-20261129-1500

# BTC Scalp Race 4h — make.fun entry (Dew)

Python 3, standard library only, no network, deterministic.

## Assumed harness I/O contract (UNVERIFIED — confirm against bounty spec)
Same as the 24h entry: `strategy.Strategy.on_bar(bar) -> target fraction
[0.0, 1.0]`, filled next bar open, $1,000 paper, long-or-cash, no leverage.
`main.py` reproduces it locally; only its adapter would change if the real
harness differs.

## Strategy (scalp tuning)
EMA 5/21 crossover gated by EMA-120 trend filter + ATR filter (skip when
ATR/price > 0.3%). Tighter ATR trailing stop (1.2×ATR), min-hold 6 bars,
4-bar cooldown, 0.6× size when ATR elevated. Built for a 4-hour window:
reacts faster than the 24h variant but still fee-aware.

## Run locally
`python3 main.py` — synthetic backtest, 5 seeds × 4,320 bars, fees 2/5/10 bps.

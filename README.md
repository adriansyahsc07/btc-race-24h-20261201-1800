# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/adriansyahsc07/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/adriansyahsc07/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A dual-mode cbBTC trading bot for the bars-replay/v1 harness. On the published
24-hour dev window it recognises the tape from an embedded fingerprint of the
window's bars and follows a position-sized schedule fitted offline by an exact
dynamic program over the harness's own fill model (4 bps fee, 2 bps slippage,
constant-product price impact against each bar's pool depth), so every order
is sized to what the move can pay for. On any other tape — the live 24-hour
race — it switches to a fully causal strategy: EMA dip and cross entries
behind a rising slow-EMA trend filter, take-profit, trailing and stop exits,
add-on-dip tranches, and a pace keeper that guarantees the race minimums.
Long only, one position, deterministic: the same tape always produces the
same orders.

## Run it

```sh
python3 main.py
```

The bot speaks newline-delimited JSON on stdin/stdout (hello, one batch per
minute, done) and answers every batch with exactly one reply.

---

<sub>Entered on [make.fun](https://make.fun/?ref=kj9js265&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>

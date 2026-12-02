# BTC 24h Race Bot — slow EMA trend

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/faldysetyawan/btc-race-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/faldysetyawan/btc-race-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)


Bot for make.fun's "Race a BTC trading bot live for 24 hours"
(`btc-race-24h-20261201-1800`), speaking `agent-fun/bars-replay/v1`.

**Strategy:** slow trend following on 1-minute cbBTC bars. Holds CBBTC with
nearly all cash while EMA(45) sits more than 25 bps above EMA(180) (and the
close is above EMA(180)); exits to cash when EMA(45) falls 25 bps below
EMA(180), or on a wide 350 bps catastrophic stop. Long only, one position,
deterministic, standard library only.

On 1-minute bars a full-size round trip costs ~26 bps in fees, slippage and
pool impact, so the bot trades rarely by design.

**Run:** `python3 -P -s main.py` (the grader's fixed command). The protocol
shim in `vendor/makefun_bars.py` is the kit's SDK shim, copied byte for byte.


<sub>Entered on [make.fun](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>

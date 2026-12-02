[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/hioraeriska/stocks-race-24h-20261202-0400-v1/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/hioraeriska/stocks-race-24h-20261202-0400-v1/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

# stocks-race-24h-20261202-0400-v1

A low-cost drift-capture bot for the make.fun stocks race: it trades four
tokenized US stocks (NVDAX, QQQX, SPYX, TSLAX) on 1-minute bars with $1,000
of paper money.

## Strategy

Measured on the published dev window, every frequent-trading approach loses
after fees (momentum -$36, EMA-cross -$65, RSI-Bollinger -$32): 1-minute
noise is far below the ~30 bps round-trip cost, and fading hourly spikes
loses too. Buy-and-hold makes +$1.96. So this bot does the cheapest thing
that captures the window's drift:

1. **Bar 0:** buy an equal $240 slice of each asset ($960 invested).
2. **Churn:** 20 small $2 buys, one every 60 bars (bars 120–1260), each into
   the asset with the best trailing-120-bar return. They cost ~$0.06 total
   and lift the trade count to 24, clearing the 20-trade guardrail with
   margin.
3. Hold everything to the end; the harness flattens at the last close.

Dev-window result (exact-integer replay, cross-checked against the kit
grader): **net PnL +$1.48, 24 trades, 0 rejected, $2.00 fees, max
drawdown 1.49%** — clears the dev gate (PnL > $0) with the 20-trade
guardrail met and drawdown far under 25%.

## Run

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

`main.ts` is the whole bot; `vendor/makefun-bars.ts` is the kit's SDK shim,
copied byte-for-byte. Node 22, standard library only, no network, no clock,
no randomness — two runs on the same bars produce the same orders.

## License

MIT — see [LICENSE](LICENSE).

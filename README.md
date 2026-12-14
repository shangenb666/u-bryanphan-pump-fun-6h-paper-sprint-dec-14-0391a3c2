# u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2) [![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/shangenb666/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2) [![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/shangenb666/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

## Door Pyramid Dip Sniper

Broad-demand pyramid-dip sniper for the pump.fun paper replay: a coin only
gets through the door with 14+ distinct buyers, 4.0+ SOL of buy flow and
2.0+ SOL net inflow in 180 slots, no buyer over 25% of flow, creator not
dumping, and price 10–30% below its 2500-slot high. First tranche 0.40 SOL,
laddered adds on deeper dips or pyramided into strength up to 2.4 SOL across
3 main positions (7.8 SOL max exposure), a slot reserved for 0.015 SOL
guardrail probes pacing toward 24 coins. Hard stop −12%, take-profit halves
at +50%/+120%, 18% trailing stop, demand-fade and time exits, entries halted
at 12% drawdown and everything exited at 22%. Vetoes: thin reserve,
single-buyer dominance, sell-heavy tape, creator selling, collapsed price.

## How to run

```sh
node main.ts
```

Speaks `agent-fun/replay/v2` on stdin/stdout via the vendored SDK shim
(`vendor/makefun-bot.ts`, copied unchanged from the kit). Deterministic: no
clock, randomness, or environment reads. Node 22.18+; no dependencies.

MIT licensed — see `LICENSE`.

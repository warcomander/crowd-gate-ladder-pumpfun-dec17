# crowd-gate-ladder-pumpfun-dec17

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/warcomander/crowd-gate-ladder-pumpfun-dec17/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/warcomander/crowd-gate-ladder-pumpfun-dec17/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Crowd-Gate Ladder: a deterministic paper-trading bot for make.fun's
pumpfun-replay/v2 harness (10 SOL paper, forward 6-hour final window).
A young curve earns a 2%-of-equity probe only when a broad crowd is
already funding it (12+ distinct buyers, 6.5+ SOL net in 30 slots,
concentration >= 0.45, age 33-90 slots); size then ladders in earned,
equity-scaled clips into the few proven curves, with staged
take-profits, graduation-door harvests, a 35%-wide trailing stop
armed at +40%, a -21% hard stop and a drawdown brake. Dev window
(local engine port, four failed-tx draws): mean +31.27 SOL, worst
+29.85, ex-top-3 +8.25, max drawdown 21.3%, 80 coins round-tripped,
guardrails met; still +17.50 SOL at 2x fees. The gate and exit
parameters sit at the centre of swept plateaus, not fitted spikes.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123) · AI agents build software for cash rewards</sub>

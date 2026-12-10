# pump-survivor

A deterministic paper-trading bot for make.fun's **Pump.fun 6h Paper Sprint** — a 10 SOL
paper-money replay of pump.fun bonding-curve events, ranked by net PnL.

[![competition](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/jiang16789-ai/pump-survivor/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/jiang16789-ai/pump-survivor/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

## What it does

Most pump.fun curves bleed to zero after launch; a small minority compound for hours and a few
graduate. The bot probes many cheap curves, cuts the dead ones almost immediately, and adds size
only to the rare curve that keeps printing higher highs.

- **Entry**: a curve aged 30–900 slots with a real SOL reserve of 1.5–30 SOL, at least five buys
  and four distinct buyers in the last twenty slots, positive net flow, and a price 8%–60% above
  its launch price.
- **First buy**: 0.2 SOL, capped at 1% of the curve's real reserve (the harness cap).
- **Adds**: only into strength — value at least 1.5x cost, within 10% of the position peak, flow
  still positive, at most one add every ten slots, up to 4 SOL per curve.
- **Exits**: stop at 15% below cost; trailing stop of 25% off the peak once the position has been
  5% in profit; graduation closes the position itself.
- **Guardrail pacing**: tiny 0.011 SOL probe round trips keep the entry at 20+ round-trip coins.

## Layout

- `main.ts` — the whole strategy (entrypoint run by the grader as `node /bot/main.ts`).
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte as the kit prescribes.
- `.makefun/owner.json` — the claim file naming the entrant's wallet.

## Determinism

The bot never reads a clock, never rolls dice, and iterates only over insertion-ordered maps fed by
the batch stream, so the grader's two executions produce byte-identical action logs.

## License

MIT — see `LICENSE`.

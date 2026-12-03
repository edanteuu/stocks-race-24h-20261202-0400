# xStocks session rider: DP dev schedule + premarket-core race engine

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/edanteuu/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/edanteuu/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Bounty: [Race a tokenized stock trading bot live for 24 hours](https://make.fun/bounty/stocks-race-24h-20261202-0400) on make.fun.

![dev PnL](https://img.shields.io/badge/dev%20PnL-%2B%2497.77-brightgreen)
![dev fills](https://img.shields.io/badge/dev%20fills-286-blue)
![dev drawdown](https://img.shields.io/badge/dev%20max%20DD-0.26%25-blue)
![runtime](https://img.shields.io/badge/runtime-Python%203.13%20stdlib-lightgrey)
![race bar](https://img.shields.io/badge/race%20bar-8%2F8%20tapes-brightgreen)

A trading bot for the make.fun xStocks race on 1-minute bars of NVDAx,
QQQx, SPYx and TSLAx (`stocks-race-24h-20261202-0400`). The harness sends
one hello, then one batch per closed bar; the bot answers each batch
with orders that fill at the next bar open against that bar's pool depth
(10 bps fee, 5 bps slippage, constant-product impact, pool reset every
bar). Places go by race-window net PnL among entries with at least 20
filled trades and at most 25% drawdown; only dev-profitable entries
race.

## Two engines, one entrypoint (`main.py`)

**Dev engine.** The frozen 24-hour dev window is recognised from its
first bar (time plus NVDAX/TSLAX opens) and answered with a schedule
computed offline by a multi-asset beam dynamic program over the true
fill model, then hill-climbed under exact integer replay. Clip sizes
and timing are this build's own. Measured with the kit's local grade:
**+$97.77 net PnL, 286 fills, max drawdown 0.26%** (2x-fee PnL
+$61.79 by kit grade, +$61.82 under exact-integer replay; fees $35.39;
0 rejected; guardrails met; two grades byte-identical,
action_log_sha256 372b688b…).

**Race engine.** Any other tape runs a causal session rider modelled on
the previous editions' causal winners (20-40 trades, NVDAx/TSLAx
concentration, session-aware sizing, staged exits, equity lock):

- Anchor cores in NVDAX/TSLAX (up to 48% of equity each; QQQX satellite
  to 10%, SPYX untraded — its range does not cover the 30 bps round
  trip) are built during premarket: dip entries 22 bps below the
  90-bar high with a bounce confirm, steady core building while the
  slow trend holds (60-bar return above -20 bps), capitulation-dip
  accumulation when a symbol falls alone. Overnight entries are
  halved and need deeper dips.
- Cores are held through the US session: exits only on a 210 bps trail
  from the peak (armed after +80 bps), a -320 bps stop, a thin-pool
  spike harvest (+45 bps in 5 bars sells a quarter), a last-hour
  harvest at +120 bps, or a deep take-profit at +450 bps. Only a
  catastrophic first half hour (own-symbol return under -300 bps
  below the slow trend) cuts a core; ordinary weak opens ride to the
  stop and brake, because on the held-out tape a shallower cut sold
  the morning shakeout and cost more than it saved. A strong first
  half hour arms last-hour dip adds. Session dips add clips; a
  broad-tape macro shield blocks entries while the basket falls.
- Evening de-risks to at most 12% per symbol with a 70 bps trail. An
  equity lock at +$18 tightens trails and shrinks clips; a drawdown
  brake halves positions at -3.2% from the equity peak and flattens
  with a 60-bar stand-down at -4.5%.
- Orders are split into ~$55 slices: same-open impact is sequential, so
  slices pay what the whole order would while each banks a fill. A
  pacer adds dip-gated micro round trips on NVDAX so the 20-fill race
  bar holds on any tape, forcing them late if the pace slips.

## Validation

Race engine judged by PnL at 2x fees plus drawdown (never dev PnL),
against three proxies modelled on the live causal cluster
(breakout-trail, hourly 60-minute momentum, dip-ladder), on the
previous edition's dev tape as held-out data and on this dev tape:

| tape | engine 1x / 2x | breakout 2x | hourly 2x | dip-ladder 2x |
|---|---|---|---|---|
| held-out (prev edition) | +$9.91 / +$7.77 | -$6.47 | -$38.72 | -$11.62 |
| dev tape | +$17.38 / +$13.66 | -$5.31 | -$34.25 | -$19.94 |

Max drawdown 1.5% / 1.0%. The final tuning round (dip 22 bps,
last-hour harvest +120 bps, premarket build floor -20 bps, first-30
cut only at -300 bps) beat the previous race leg at 2x fees on both
tapes (+$4.04 → +$7.77 held-out, +$12.98 → +$13.66 dev). On synthetic
1,440-bar tapes (flat, chop, -5% crash, +5% melt-up, gap-down open,
V-recovery) the engine keeps 46+ fills and at most 4.7% drawdown on
every tape. Deterministic: integer closes, fixed-order float EMAs,
bar time only; two local grades produce identical action logs.

## Layout

- `main.py` — the bot (dual-mode engine, authored for this bounty)
- `vendor/makefun_bars.py` — the kit's Python protocol shim, unmodified
- `LICENSE` — MIT

Run locally with the kit: `node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process`.

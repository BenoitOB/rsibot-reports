# Trade review — 2026-12-05 to 2026-12-12

Every trade closed in the window, plus every trade still open, for the active demo strategies. Paths are replayed on H4 **mid** candles — a description of what the market did, not a fill simulation. Each proposed change is shown with its effect on the whole 8.7-year population (2018-03-05 .. 2026-10-18), because hindsight on one trade always finds a better parameter.

## rsi_reversion — CONTROL — volatility gate ON

Account 101-001-39369941-001 · current params `d5f5b98aff95` · 3 closed (+5.79R) · 0 open

### #79 NZD_USD short · pullback · time +2.14R

Opened Wed 09 Dec 02:04 UTC · closed Fri 11 Dec 02:10 · entry 0.54399 · stop 0.54804 · target 0.53183

Traded under params `d5f5b98aff95` — same as current.

**Why we entered**

- **Pullback leg, short.** RSI crossed 65 up to 67.5 while price was 4.1 ATR below the EMA200 — selling the rally in a downtrend.
- Volatility: ATR at the 47th percentile of its last 250 bars, not expanding (×0.96 vs 10 bars earlier) — the gate allowed it.
- Spread at entry 2.1 pips.

**What happened**

- Best point **+2.34R** at bar 12 (48h); worst **-0.20R** at bar 1 (4h), over 12 bar(s) held.
- Volatility **expanded ×1.56** during the trade — the market repriced rather than reverted.

**Why we exited**

- **12-bar time stop** closed it after 12 bars, realised +2.14R — the exit this strategy makes most of its money on.

**Expected?**

- Outcome: **12-bar clock closed it in profit** — 19% of the 1024 trades in 8.7 years end this way.
- **Expected** — a normal outcome for these rules.

**What would have changed it**

| change | this trade | across 8.7 years (Δ exp/trade, 95% CI) | verdict |
|---|---|---|---|
| stop (×ATR) 2.5 → 1.5 | +2.06R → **+2.94R** | +0.0073R  [-0.080, +0.094] | helps this trade, no measurable effect on the book |

### #80 GBP_USD short · pullback · time +1.89R

Opened Wed 09 Dec 14:03 UTC · closed Fri 11 Dec 14:05 · entry 1.30514 · stop 1.31073 · target 1.28838

Traded under params `d5f5b98aff95` — same as current.

**Why we entered**

- **Pullback leg, short.** RSI crossed 65 up to 67.1 while price was 4.6 ATR below the EMA200 — selling the rally in a downtrend.
- Volatility: ATR at the 16th percentile of its last 250 bars, not expanding (×0.80 vs 10 bars earlier) — the gate allowed it.
- Spread at entry 1.5 pips.

**What happened**

- Best point **+2.76R** at bar 10 (40h); worst **-0.21R** at bar 1 (4h), over 12 bar(s) held.
- Volatility **expanded ×1.70** during the trade — the market repriced rather than reverted.

**Why we exited**

- **12-bar time stop** closed it after 12 bars, realised +1.89R — the exit this strategy makes most of its money on.

**Expected?**

- Outcome: **12-bar clock closed it in profit** — 19% of the 1024 trades in 8.7 years end this way.
- Gave back 0.87R from its peak. That alone is not a signal: across the population the peak falls anywhere in the hold, and capping winners costs more than it saves.
- **Expected** — a normal outcome for these rules.

**What would have changed it**

| change | this trade | across 8.7 years (Δ exp/trade, 95% CI) | verdict |
|---|---|---|---|
| target 3.0 → 2.5 | +1.87R → **+2.47R** | -0.0002R  [-0.005, +0.005] | helps this trade, no measurable effect on the book |
| hold (bars) 12 → 10 | +1.87R → **+2.50R** | -0.0131R  [-0.029, +0.003] | helps this trade, no measurable effect on the book |
| stop (×ATR) 2.5 → 2.0 | +1.87R → **+2.96R** | +0.0051R  [-0.071, +0.081] | helps this trade, no measurable effect on the book |

### #81 GBP_JPY short · fade · time +1.76R

Opened Wed 09 Dec 14:03 UTC · closed Fri 11 Dec 14:05 · entry 210.475 · stop 211.488 · target 207.437

Traded under params `d5f5b98aff95` — same as current.

**Why we entered**

- **Fade leg, short.** RSI crossed 70 to 73.2, 2.0 ATR from the EMA, against the trend.
- Counter-trend distance 2.0 ATR against a cap of 3.0 — passed with 1.0 ATR to spare.
- RSI depth 3.2 points past the threshold against a cap of 5.0 — passed with 1.8 to spare.
- Volatility: ATR at the 20th percentile of its last 250 bars, not expanding (×0.90 vs 10 bars earlier) — the gate allowed it.
- Spread at entry 3.5 pips.

**What happened**

- Best point **+2.12R** at bar 11 (44h); worst **-0.12R** at bar 1 (4h), over 12 bar(s) held.
- Volatility **expanded ×1.33** during the trade — the market repriced rather than reverted.

**Why we exited**

- **12-bar time stop** closed it after 12 bars, realised +1.76R — the exit this strategy makes most of its money on.

**Expected?**

- Outcome: **12-bar clock closed it in profit** — 19% of the 1024 trades in 8.7 years end this way.
- **Expected** — a normal outcome for these rules.

**What would have changed it**

| change | this trade | across 8.7 years (Δ exp/trade, 95% CI) | verdict |
|---|---|---|---|
| stop (×ATR) 2.5 → 1.5 | +1.77R → **+2.94R** | +0.0073R  [-0.080, +0.094] | helps this trade, no measurable effect on the book |

**This week's outcomes vs the population**

| outcome | this week | 8.7-year share |
|---|---|---|
| 12-bar clock closed it in profit | 3 | 19% |

## rsi_reversion_nogate — A/B CANDIDATE — volatility gate OFF

Account 101-001-39369941-003 · current params `d543f6e0abbe` · 0 closed (+0.00R) · 0 open

_No trades in the window._

## What the individual trades asked for

Each row is a change that would have improved at least one trade this week. The population column decides whether it deserves a proper test — a single week cannot.

| strategy | change | helped | hurt | net on this week's closed trades | 8.7-year verdict |
|---|---|---|---|---|---|
| rsi_reversion | stop (×ATR) → 1.5 | 3 (+3.13R) | 0 (+0.00R) | +3.13R | WITHIN NOISE |
| rsi_reversion | stop (×ATR) → 2.0 | 3 (+2.05R) | 0 (+0.00R) | +2.05R | WITHIN NOISE |
| rsi_reversion | hold (bars) → 10 | 1 (+0.64R) | 0 (+0.00R) | +0.48R | WITHIN NOISE |
| rsi_reversion | target → 2.5 | 1 (+0.60R) | 0 (+0.00R) | +0.60R | WITHIN NOISE |

**Supported by the population:** none. Every change a trade asked for this week is within noise or harmful across 8.7 years — keep the current parameters.

---

_This review proposes; it never changes a parameter. The per-trade numbers are hindsight on one path. Only a change marked SUPPORTED — better across the whole population, outside the noise, in both eras — is worth a research-queue test, and the decision is yours._

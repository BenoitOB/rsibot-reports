# Trade review — 2026-12-12 to 2026-12-19

Every trade closed in the window, plus every trade still open, for the active demo strategies. Paths are replayed on H4 **mid** candles — a description of what the market did, not a fill simulation. Each proposed change is shown with its effect on the whole 8.7-year population (2018-03-05 .. 2026-10-18), because hindsight on one trade always finds a better parameter.

## rsi_reversion — CONTROL — volatility gate ON

Account 101-001-39369941-001 · current params `d5f5b98aff95` · 2 closed (+2.24R) · 0 open

### #82 USD_JPY long · pullback · friday +1.07R

Opened Fri 18 Dec 06:02 UTC · closed Fri 18 Dec 21:07 · entry 160.910 · stop 160.070 · target 163.430

Traded under params `d5f5b98aff95` — same as current.

**Why we entered**

- **Pullback leg, long.** RSI crossed 35 (down) to 34.3 while price was 2.3 ATR above the EMA200 — buying the dip in an uptrend.
- Volatility: ATR at the 54th percentile of its last 250 bars, expanding (×1.38 vs 10 bars earlier) — the gate allowed it.
- Spread at entry 1.2 pips.

**What happened**

- Best point **+1.03R** at bar 3 (12h); worst **-0.15R** at bar 1 (4h), over 3 bar(s) held.

**Why we exited**

- **Friday 16:00 ET flatten** closed it after 3 bars, realised +1.07R — the weekly rule, not the 12-bar time stop, which it pre-empted.

**Expected?**

- Outcome: **closed by the Friday 16:00 ET flatten** — 45% of the 1024 trades in 8.7 years end this way.
- **Expected** — a normal outcome for these rules.

**What would have changed it**

| change | this trade | across 8.7 years (Δ exp/trade, 95% CI) | verdict |
|---|---|---|---|
| stop (×ATR) 2.5 → 1.5 | +1.04R → **+1.73R** | +0.0073R  [-0.080, +0.094] | helps this trade, no measurable effect on the book |

### #83 USD_JPY long · pullback · friday +1.17R

Opened Fri 18 Dec 06:37 UTC · closed Fri 18 Dec 21:07 · entry 160.828 · stop 159.988 · target 163.348

Traded under params `d5f5b98aff95` — same as current.

**Why we entered**

- **Pullback leg, long.** RSI crossed 35 (down) to 34.3 while price was 2.3 ATR above the EMA200 — buying the dip in an uptrend.
- Volatility: ATR at the 54th percentile of its last 250 bars, expanding (×1.38 vs 10 bars earlier) — the gate allowed it.
- **Stacked:** 1 long trade(s) were already open on USD_JPY; this is position 2 on the pair — a fresh valid signal, which the strategy takes regardless of open positions.
- Spread at entry 1.6 pips.

**What happened**

- Best point **+1.13R** at bar 3 (12h); worst **-0.06R** at bar 1 (4h), over 3 bar(s) held.

**Why we exited**

- **Friday 16:00 ET flatten** closed it after 3 bars, realised +1.17R — the weekly rule, not the 12-bar time stop, which it pre-empted.

**Expected?**

- Outcome: **closed by the Friday 16:00 ET flatten** — 45% of the 1024 trades in 8.7 years end this way.
- **Expected** — a normal outcome for these rules.

**What would have changed it**

| change | this trade | across 8.7 years (Δ exp/trade, 95% CI) | verdict |
|---|---|---|---|
| stop (×ATR) 2.5 → 1.5 | +1.13R → **+1.89R** | +0.0073R  [-0.080, +0.094] | helps this trade, no measurable effect on the book |

**This week's outcomes vs the population**

| outcome | this week | 8.7-year share |
|---|---|---|
| closed by the Friday 16:00 ET flatten | 2 | 45% |

**One move, 2 positions:** #82, #83 (USD_JPY long) all closed between Fri 21:07 and 21:07 UTC for +2.24R combined — one market event, so read these together rather than as 2 independent outcomes.

## rsi_reversion_nogate — A/B CANDIDATE — volatility gate OFF

Account 101-001-39369941-003 · current params `d543f6e0abbe` · 0 closed (+0.00R) · 0 open

_No trades in the window._

## What the individual trades asked for

Each row is a change that would have improved at least one trade this week. The population column decides whether it deserves a proper test — a single week cannot.

| strategy | change | helped | hurt | net on this week's closed trades | 8.7-year verdict |
|---|---|---|---|---|---|
| rsi_reversion | stop (×ATR) → 1.5 | 2 (+1.45R) | 0 (+0.00R) | +1.45R | WITHIN NOISE |

**Supported by the population:** none. Every change a trade asked for this week is within noise or harmful across 8.7 years — keep the current parameters.

---

_This review proposes; it never changes a parameter. The per-trade numbers are hindsight on one path. Only a change marked SUPPORTED — better across the whole population, outside the noise, in both eras — is worth a research-queue test, and the decision is yours._

# Trading Bots — weekly data (2026-12-12 → 2026-12-19)
_generated 2026-12-19 11:00 UTC_

- Balance **$12539.26** | NAV $12539.26 | open: flat
- Week P&L: **$538.73 (4.49%)** (start $12000.53)
- Uptime (7d): **100.0%** | last beat 5.0 min ago
- API health (7d): **0 failed poll cycles** (0.0% of polls, falling vs prior week) — {'auth_401': 0, 'network': 0, 'other': 0}

## Strategies running (note: weekend_gap uses its OWN sub-account)
| strategy | running | risk/trade | account | pairs | trades | win% | PF |
|---|---|---|---|---|---|---|---|
| rsi_reversion | yes | 2.0% | 001 | AUD_USD, GBP_USD, EUR_USD, NZD_USD, USD_JPY, USD_CAD, GBP_JPY | 2 | 100.0 | 99.9 |
| session_breakout | no | - | 004 | EUR_USD, EUR_GBP, GBP_JPY, USD_JPY, XAU_USD | 0 | None | None |
| weekend_gap | no | - | 003 | EUR_USD, GBP_USD, AUD_USD, USD_CAD, NZD_USD, EUR_JPY | 0 | None | None |

## Trades this week (per pair)
_(authoritative week total P&L is the balance delta above; per-trade journal pnl is unreliable for JPY pairs, so only counts/PF shown)_
| pair | strategy | trades | win% | PF |
|---|---|---|---|---|
| AUD_USD | rsi_reversion, weekend_gap | 0 | None | None |
| EUR_JPY | rsi_reversion, weekend_gap | 0 | None | None |
| EUR_USD | rsi_reversion, weekend_gap | 0 | None | None |
| GBP_JPY | rsi_reversion | 0 | None | None |
| GBP_USD | rsi_reversion, weekend_gap | 0 | None | None |
| NZD_USD | rsi_reversion, weekend_gap | 0 | None | None |
| USD_CAD | rsi_reversion, weekend_gap | 0 | None | None |
| USD_JPY | rsi_reversion | 2 | 100.0 | 99.9 |

## Execution quality (weekend_gap forward test)
_the point of running this live: positive slippage = ADVERSE. Total cost = spread + slippage, vs the 4-9 pips assumed in the walk-forward._
- no data yet

## Accounts (balance delta is the reliable per-strategy P&L)
| account | strategies | balance | week P&L | open |
|---|---|---|---|---|
| 001 | rsi_reversion | $12539.26 | $538.73 (4.49%) | 0 |
| 003 | rsi_reversion_nogate | $9343.09 | $0.0 (0.0%) | 0 |
| 004 | session_breakout | $10284.92 | $0.0 (0.0%) | 0 |

## GBP_USD forward-test (since 2026-08-07)
- trades 8 | win 62.5% | live PF 4.09 vs backtest 1.46 | insufficient sample

## Entry filters — what each one BLOCKED, scored separately
_A blocked set that looks profitable is not a verdict: blocks arrive a few per week, so a month is ~30 trades against a per-trade sd of ~0.9R. No filter gets a verdict below the n printed in its row._

| filter | blocked (n) | exp/trade | 95% interval | PF | rate | status |
|---|---|---|---|---|---|---|
| counter_trend | 114 | -0.100R | [-0.229, +0.029] | 0.7 | 6.9/wk | ACCUMULATING — 114/139 needed to resolve 0.15R; this number carries no decision yet |
| vol_gate_high_not_expanding | 13 | -0.337R | [-0.758, +0.084] | 0.38 | 0.8/wk | ACCUMULATING — 13/139 needed to resolve 0.15R; this number carries no decision yet |
| rsi_too_deep | 2 | -0.717R | — | 0.0 | 0.1/wk | ACCUMULATING — 2/139 needed to resolve 0.15R; this number carries no decision yet |

_Needs n≥139 per filter to resolve a 0.15R difference. The 8.7-year population test is the authority on where each cap belongs; this is a live cross-check, not a second opinion._

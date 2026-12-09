---
goal: Build the TFE Entry Pine Script v6 indicator (fib 1.382 = 1m EMA 1560 entry with webhook alerts)
version: 1.0
date_created: 2026-12-09
last_updated: 2026-12-09
owner: rifqi
status: 'Completed'
tags: [feature, pinescript, tradingview, webhook]
---

# Introduction

![Status: Completed](https://img.shields.io/badge/status-Completed-brightgreen)

Implement a single-file TradingView Pine Script v6 indicator `tfe-entry.pine` for a 4h chart. It computes a trend-based fib extension whose 1.382 level equals the 1-minute EMA 1560, derives SL from the most recent candle that touches the 2.618 level, derives TP from an RR multiple, tracks trend/trade state, and fires one `alert()` per entry in the user's webhook format.

## 1. Requirements & Constraints

- **REQ-001**: Entry price = `request.security(syminfo.tickerid, emaTf, ta.ema(close, emaLen))`, defaults `emaTf = "1"`, `emaLen = 1560`.
- **REQ-002**: Uptrend: `Top` = highest high since reset bar (inclusive); `unit = (Top - EMA) / entryRatio`; `fibSl = Top - slRatio * unit`. Downtrend mirrored with `Bottom` = lowest low.
- **REQ-003**: SL = low (uptrend) / high (downtrend) of most recent closed bar within `slLookback` bars (offset 1..slLookback) where `low <= fibSl <= high`; fallback SL = `fibSl`.
- **REQ-004**: TP = `entry + dir * rr * abs(entry - sl)`, `dir = +1` long, `-1` short.
- **REQ-005**: State machine `WAITING -> IN_TRADE -> WAITING`. Trigger long when `low <= ema`, short when `high >= ema`, only when `bar_index > resetBar`. Exit checked only when `bar_index > entryBar`. SL hit flips trend; TP keeps trend; both hit same bar = SL.
- **REQ-006**: Alert message: `{symbol}(x{lev}), {buy-plan|sell-plan}, ${risk 0.00}, market|{tp}|{sl}, {slot}, {userkey}`; prices rounded to `syminfo.mintick`.
- **REQ-007**: Start mode input `Auto` (default) or `Manual` with `startTime` and `startDir` (`Auto|Long|Short`).
- **CON-001**: Indicator only (`indicator(..., overlay = true)`), Pine Script `//@version=6`.
- **CON-002**: Pine `max_bars_back` must allow `high[i]`/`low[i]` up to `slLookback`; set `max_bars_back = 1000`, clamp `slLookback <= 999`.
- **CON-003**: Realtime alerts must fire at most once per trade; use `varip` guard keyed by entry bar time.
- **GUD-001**: SL search loop runs only on trigger bars and on `barstate.islast` to limit runtime.
- **PAT-001**: Drawings (lines/labels) for the live setup are created once and updated with `line.set_*` / `label.set_*`.

## 2. Implementation Steps

### Implementation Phase 1

- GOAL-001: Core calculations and state machine

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-001 | Create `tfe-entry/tfe-entry.pine` with header, `indicator()` declaration, and all inputs listed in the spec Inputs table | ✅ | 2026-12-09 |
| TASK-002 | Implement EMA request and `f_findSl(level, isLong, lookback)` loop returning `[sl, offset]` | ✅ | 2026-12-09 |
| TASK-003 | Implement `var` state: `trend`, `inTrade`, `resetBar`, `extreme`, frozen `eEntry/eSl/eTp/eExt/entryBar`; start logic for Auto/Manual | ✅ | 2026-12-09 |
| TASK-004 | Implement WAITING update (extreme, levels), trigger, freeze, IN_TRADE exit checks with flip | ✅ | 2026-12-09 |

### Implementation Phase 2

- GOAL-002: Alerts and visuals

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-005 | Build `f_msg(isLong, tp, sl)` and fire `alert(msg, alert.freq_all)` with `varip` guard on realtime | ✅ | 2026-12-09 |
| TASK-006 | Plot EMA colored by trend; plotshape entry/TP/SL markers | ✅ | 2026-12-09 |
| TASK-007 | Live fib lines (0, 1.0, 1.382, 2.618, SL, TP) + labels updated on last bar | ✅ | 2026-12-09 |
| TASK-008 | Info table (trend, state, extreme, entry, SL, TP, message) | ✅ | 2026-12-09 |

### Implementation Phase 3

- GOAL-003: Verify in TradingView

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-009 | Paste into Pine Editor on chart `cje6b6D9`, add to chart, fix compile errors until clean | ✅ | 2026-12-09 |
| TASK-010 | Check table values: entry == EMA, fib2618 math, SL candle, TP = 1:1, message format | ✅ | 2026-12-09 |

## 3. Alternatives

- **ALT-001**: `request.security_lower_tf` 1m intrabars for exact historical touches — rejected: ~70 days history limit and much higher complexity.
- **ALT-002**: Approximate EMA on the 4h timeframe (length 6.5) — rejected: inaccurate.
- **ALT-003**: Strategy script with backtest — rejected by user (indicator chosen).

## 4. Dependencies

- **DEP-001**: TradingView account with 1-minute data access for the chart symbol.
- **DEP-002**: User webhook endpoint configured on a TradingView alert using "Any alert() function call".

## 5. Files

- **FILE-001**: `tfe-entry/tfe-entry.pine` — the indicator.
- **FILE-002**: `tfe-entry/docs/specs/2026-12-09-tfe-entry-design.md` — design spec.
- **FILE-003**: `tfe-entry/README.md` — usage and alert setup.

## 6. Testing

- **TEST-001**: Script compiles with zero errors in the Pine Editor.
- **TEST-002**: Info table `Entry` equals plotted EMA on the last bar.
- **TEST-003**: `Fib 2.618 = Top - (2.618/1.382) * (Top - EMA)` (uptrend) holds for table values.
- **TEST-004**: SL equals the low/high of the marked SL candle, or fib 2.618 when none found.
- **TEST-005**: `|TP - Entry| == RR * |Entry - SL|` within one tick.
- **TEST-006**: Message string matches format `BTCUSDT(x100), buy-plan, $40.00, market|TP|SL, slot, userkey`.

## 7. Risks & Assumptions

- **RISK-001**: Historical 1m EMA values exist only at 4h bar closes, so the historical trade path (and therefore the current trend) can differ from a real 1m replay. Mitigation: Manual start input.
- **RISK-002**: TradingView may limit 1m history for `request.security`; early bars may return `na` EMA. Script waits for a non-`na` EMA before starting.
- **ASSUMPTION-001**: Binance places TP/SL orders from the webhook; the indicator does not send exit alerts.

## 8. Related Specifications / Further Reading

- [Design spec](../docs/specs/2026-12-09-tfe-entry-design.md)
- [Pine Script v6 reference](https://www.tradingview.com/pine-script-reference/v6/)

# TFE Entry — Design Spec

Date: 2026-12-09
Type: TradingView Pine Script v6 **indicator** (no strategy/backtest)
Chart: BTCUSD/BTCUSDT, **4h** timeframe

## Purpose

Find a trend-based fib extension entry where the 1.382 level sits on the 1-minute EMA 1560, and send a webhook-ready alert (Binance BTCUSDT futures bot) when price touches it.

## Core math

TradingView trend-based fib extension with points A = C = Top (extreme) and B = Mid (dynamic):

```
level(r) = Top − r × (Top − Mid)          (uptrend; mirrored for downtrend)
```

Mid is chosen so that `level(1.382) = EMA`, so:

```
unit        = (Top − EMA) / 1.382         (= Top − Mid)
Mid (1.0)   = Top − unit
Entry       = EMA                          (the 1.382 level)
Fib2618     = Top − 2.618 × unit
```

Check against screenshot 1: Top 49,888, unit 1,404 → 1.382 = 47,947, 2.618 = 46,211. ✓

Downtrend mirror: `Bottom` = extreme low, `unit = (EMA − Bottom) / 1.382`, `level(r) = Bottom + r × unit`.

## Stop loss

1. Take the current `Fib2618` price.
2. Scan back from the **previous closed 4h bar** up to `SL lookback` bars (default 500).
3. Pick the **most recent** candle whose `low ≤ Fib2618 ≤ high`.
4. Uptrend: SL = that candle's **low** (wicks included). Downtrend: SL = that candle's **high**.
5. If no candle is found, SL = `Fib2618`.
6. **Minimum SL %** (default 1%): if `|Entry − SL| / Entry` is below the minimum, SL is pushed out to `Entry ∓ Entry × min%`.

`dist = |Entry − SL|` after this step. `SL % = dist / Entry × 100`.

## Take profit

`TP = Entry ± RR × dist`, RR input default 1.0.

**TP at higher high / lower low** (default on): uptrend, if that TP is below the Top (fib 0), TP = Top. Downtrend, if it is above the Bottom, TP = Bottom. RR is not recomputed, so the real reward becomes > RR.

## Inverted trade (mode)

Off by default. Same entry, opposite side:

- Side: uptrend → SHORT (`sell-plan`), downtrend → LONG (`buy-plan`).
- Trade TP = original SL price.
- Trade SL price = original TP price (after the higher high / lower low adjustment).
- Trade SL % depends on **Inverted: anchor SL % to original 1R TP** (default on):
  - On: SL % = original 1:1 TP distance = `dist / Entry × 100` (= original SL %). RR and the higher high / lower low adjustment do not change it.
  - Off: SL % follows RR = `RR × dist / Entry × 100`, still before the higher high / lower low adjustment.
  - In both cases the SL **price** sent is the original TP (RR- or higher-high-based), so the % and the price can disagree on purpose.
  Example (anchor on, RR 2): original SL 5.57% → message sends `(5.57%)<price at 2R or the higher high>`.

## Trade direction (mode)

`Long & Short` (default), `Long only`, `Short only`.

- Long & Short: a setup is traded inverted when **Inverted trade** is on (unchanged behaviour).
- Long only: uptrend setups are traded normally (long); downtrend setups are traded inverted (long). Inverted trade is ignored and greyed out (`active = tradeDir == "Long & Short"`).
- Short only: downtrend setups normally (short); uptrend setups inverted (short).
- So a plan is inverted when `f_inv(tr)`: `Long only → tr == -1`, `Short only → tr == 1`, else `invert`. The plan stores it (`inv`), and the trend flip uses it: the original SL level is reached when an inverted trade hits TP or a normal trade hits SL.
- The anchor SL % setting applies to every inverted trade, including the forced ones.
- The input is declared first in the Mode group, before Inverted trade, because `active` can only use inputs declared above it.

## Trend and streaks

The trend follows price, in both modes:

- Price reaches the **original SL** level → trend flips.
- Price reaches the **original TP** level → trend stays.

In inverted mode the trade's TP is the original SL level, so an inverted TP flips the trend.

Exit labels show streaks from the trade's point of view: `TP(n)` = n-th TP in a row, `SL(n)` = n-th SL in a row. A TP resets the SL count and an SL resets the TP count.

Stepped risk (`Increase risk after each SL`, off by default): the risk sent for a new trade is the sum of all losses in the current SL streak plus one base, i.e. `Risk per trade × 2^(SL streak)`, using the SL streak at entry. Base $100: $100, $200 after SL(1), $400 after SL(2) (100 + 200 + 100), $800 after SL(3), … A TP resets the streak, so the next trade is back to base. The risk is frozen with the trade. The streak is the one the indicator works out from chart history, and it restarts when the alert is created or re-saved.

## State machine

States: `WAITING` → `IN_TRADE` → `WAITING`.

- **Reset bar**: start bar, or the bar where the last trade exited.
- **WAITING (uptrend)**: Top = highest high since the reset bar (inclusive). Levels recomputed each bar. Entry arms on the next step after an exit (see **Steps**), so a new trade can open in the bar where the last one closed. After the start bar it waits for the next bar.
- **Trigger (uptrend)**: `low ≤ EMA` → LONG. **Trigger (downtrend)**: `high ≥ EMA` → SHORT.
- **Steps**: the engine walks through prices in order. Past bars and the first live run: one step per 1m candle inside the bar (`request.security_lower_tf`), or the whole bar if there is no 1m data. Live: one step per tick.
- On trigger: freeze Entry, SL, TP, Top. Fire one alert. Nothing recalculates them until the trade closes.
- **IN_TRADE**: from the step after the entry, check the step's high/low against TP and SL. Live, that is only the prices new since the previous tick, because the bar's own high/low includes prices from before the entry.
  - Trade TP / SL hit → reset (trend per "Trend and streaks").
  - Both in one step → treat as the trade's SL (conservative).
- No alerts on exit (Binance handles TP/SL orders).

## Auto-stop

Pine can't disable a TradingView alert, so the script stops calling `alert()` instead.

- `Stop after TPs` (0 = off) and `Stop after SLs in a row` (0 = off); whichever is reached first stops. Counters are separate from the chart streak.
- `Count from`: an exit counts when its bar closes after this time (`time_close > stopFrom`). It is an input because the script can't know when the alert was created, and a recalculation from history must reach the same result. Exits count rather than entries, so a trade already open counts.
- Forgetting to set `Count from` normally shows `STOPPED` straight away (the default is in the past), rather than failing to stop.
- Once stopped it stays stopped. The engine keeps following trades (`muted`, drawn grey) but never alerts them.
- Table: an `Auto-stop` row when it is on (`ON · TP 0/1 · SL in a row 0/3 · from …` or `STOPPED after TP(1) · bar …`); State shows `STOPPED (no alerts)`.
- `alertcondition` "Auto-stopped" is a separate alert for an app notification. `alert()` isn't used for this because it would reach the webhook.
- Indicator only, not in the strategy.

## Starting direction

- `Start mode = Auto` (default): starts on the first bar with a valid EMA; direction = close above EMA → uptrend, else downtrend.
- `Start mode = Manual`: inputs `Start date` and `Start direction` (Auto / Long / Short). Bars before the start date are ignored. Auto again means price vs EMA at that bar.

## EMA source

`request.security(syminfo.tickerid, "1", ta.ema(close, 1560))` with no lookahead.

- Realtime: live 1m EMA on every tick (used for alerts).
- Historical: the 1m EMA at each 1m close inside the bar. The manual start exists to correct the current state if needed.

## Alert

Fired with `alert()` once per entry. User creates a TradingView alert using "Any alert() function call" with their webhook URL.

Format:

```
{symbol}(x{leverage}), {buy-plan|sell-plan}, ${risk:0.00}, market|{TP}|{SLPART}, {slot}, {userkey}
```

`SL format` input picks `{SLPART}`:

| SL format | SLPART | Example |
|---|---|---|
| `(%)price` (default) | `({pct}%){price}` | `market|39471|(25%)59679` |
| `% only` | `{pct}%` | `market|39471|25%` |
| `price only` | `{price}` | `market|39471|59679` |

Percent uses up to 2 decimals (`25`, `1.5`, `5.38`).

Prices are rounded to the chart's tick size (`syminfo.mintick`).

Realtime safety: the whole trade state is `varip`, so on the open bar the script carries on from tick to tick instead of rolling back. Each trade is opened once and alerted once, and several exits and entries can follow each other in one bar.

- New prices per tick: the bar's high/low when it moved since the previous tick, otherwise the current price.
- Drawings made on an open bar do roll back, so the bar's exits are kept in a list and redrawn on every tick.
- Why: before this, entry waited for the bar after an exit. On 18 Dec 2026 an SL and the next EMA touch fell in the same 4h bar, and the alert came 76 minutes late and about 1.2% away from the EMA.

Join bar: the bar that is already open when the script starts (chart opened, input changed, or alert created/re-saved mid-bar). The script never saw that bar's earlier ticks, so its first live run goes through the bar's 1m candles so far. An entry found on that run is marked as entered but never alerted, because the touch happened before the script was watching. From the next tick the live rule applies.

Reload: Pine keeps nothing between runs, so a reload or an alert restart rebuilds the trade. Before the 1m steps, it used the EMA at that moment as the entry, so the levels of an open trade moved on every reload. Now it finds the touch minute again. The entry is the EMA at that minute's close rather than at the tick, which with EMA 1560 differs by 2/1561 of the price move in between.

## Inputs

Order: the settings changed most often come first (Quick access, Mode, Auto-stop, Start). Pine has no custom tabs, so declaration order is the only way to do this.

Moving, renaming or regrouping inputs can silently reset them to their defaults on charts that already use the script. This reorder reset Trade direction, Inverted trade and Risk per trade, while other settings that also moved were kept, so don't rely on a rule. Before such a change, note the settings of every chart; afterwards check them and save the layout. Charts on other layouts pick up a new version minutes later, so check them again then. Adding inputs at the end has been safe.

| Group | Input | Default |
|---|---|---|
| Quick access | Risk per trade ($) | 40 |
| Mode | Trade direction | Long & Short |
| Mode | Inverted trade | off |
| Mode | Inverted: anchor SL % to original 1R TP | on |
| Auto-stop | Stop after TPs | 0 (off) |
| Auto-stop | Stop after SLs in a row | 0 (off) |
| Auto-stop | Count from | 2026-12-01 |
| Start | Start mode | Auto |
| Start | Start date | — |
| Start | Start direction | Auto |
| EMA | Length | 1560 |
| EMA | Timeframe | 1 |
| Fib | Entry ratio | 1.382 |
| Fib | SL ratio | 2.618 |
| Risk | RR (TP multiple) | 1.0 |
| Risk | Minimum SL % | 1.0 |
| Risk | TP at higher high / lower low | on |
| Risk | SL lookback (bars) | 500 |
| Webhook | Symbol label | BTCUSDT |
| Webhook | Leverage | 100 |
| Webhook | Increase risk after each SL | off |
| Webhook | SL format | (%)price |
| Webhook | Slot | (text) |
| Webhook | User key | (text) |
| Visuals | 1m EMA line, Entry markers, TP(n)/SL(n) labels, Past trade lines, Live fib levels, Live entry/SL/TP lines, SL candle marker, Info table | all on |
| Visuals | Hide slot & user key in table | on |
| Table rows | Trend, Mode, State, Top / Bottom, Entry, Fib SL level, SL, TP, Basis, Streak, Risk, Alert message, Entry bar | all on |

## Visuals

- 1m EMA 1560 line, colored by trend.
- Live (current setup or open trade): horizontal lines for Top/Bottom (0), 1.0, 1.382 (entry), 2.618, SL, TP, with labels.
- History: entry markers (triangles), `TP(n)` / `SL(n)` exit labels, past trade lines.
- Info table: trend, mode/side, state, Top, Entry, fib 2.618, SL (with %), TP, basis (SL candle / fib / min %, TP RR / higher high), streak, risk $ (with multiple when stepped risk is on), alert message.
- Every item has its own toggle in the Visuals group.
- `Hide slot & user key in table` (default on) masks slot and user key as `***` in the table's message preview. Alerts always send the real values.
- Every table row has its own toggle in the `Table rows` group. Shown rows are packed top-down, so hidden rows leave no gaps.

## Strategy version

`tfe-entry-strategy.pine` reuses the trend, fib, SL, TP, inverted and stepped-risk rules, with no webhook.

- Chart: meant for 5m. `Candle timeframe` (default 240) sets the candles for the SL search, the start and the Top/Bottom after an exit, so they match the indicator on 4h. A chart timeframe above it stops with an error.
- Candle list: candles from before the chart's first bar are requested once, later ones are built from chart bars. Returning the whole list on every bar exceeds Pine's memory limit.
- Orders: at each chart bar close while waiting, cancel and re-place one entry at the current EMA, with `strategy.exit` at the plan's TP and SL. Limit order when the trade side equals the trend (price comes to the EMA from the favourable side), stop order otherwise (inverted).
- Fills drive the engine: a position appearing (or a trade closing in the same bar) marks the entry with the resting plan; a closed trade is a TP when its exit price is nearer the TP than the SL. Streaks, trend flip and Top/Bottom reset then follow the indicator's rules.
- Size: `Sent SL % (bot)` → risk $ ÷ (entry × slPct / 100); `SL price` → risk $ ÷ |entry − SL|.
- Defaults: initial capital 10,000, commission 0.05% per order, margin 1% long/short, no pyramiding.
- Table (bottom-right): trend/state, mode and sizing, trades (TP/SL), win rate, net P/L, max drawdown, current streak, longest SL streak, max risk used, next risk, first trade date, equity.
- Known difference: orders are placed at a chart bar close with the EMA of that moment and fill on a later chart bar. On 5m that is at most 5 minutes; on 4h a re-entry moves to the next candle.
- Checked on BTCUSD, 11 Oct to 18 Dec 2026, 5m strategy against the 4h indicator: 30 of 30 trades with the same order and result, for Long & Short inverted (prices within $1) and Long only (within $2, the oldest $7). On a 4h chart the results are the same as before this change.

## Out of scope

- Exit alerts, multiple concurrent trades.

## Verification

1. Compiles in the TradingView Pine Editor with no errors.
2. Values on the live chart are consistent with the math above (Entry = EMA, 2.618 / SL / TP relationships).
3. Info table message matches the webhook format.

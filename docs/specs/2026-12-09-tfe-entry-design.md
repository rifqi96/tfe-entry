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

`Long & Short` (default), `Long only`, `Short only`. Applied to the trade side, after Inverted.

- A setup whose side is not allowed is still entered and exited by the engine (same touch and TP/SL rules), so trend flips, Top/Bottom resets and later setups are the same as with `Long & Short`.
- It sends no alert, is drawn grey (`L`/`S` markers, `TP·skip` / `SL·skip` labels) and draws no past-trade lines.
- It does not change the TP/SL streak, so the stepped risk follows only alerted trades.
- Table: Mode shows the direction when it isn't `Long & Short`; State shows `IN TRADE (skipped, no alert)` / `WAITING (will skip, no alert)`; Next alert shows `- (skipped by Trade direction)`.
- The input is declared after all other inputs so the existing inputs keep their ids; it is shown in the Mode group.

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
- **WAITING (uptrend)**: Top = highest high since the reset bar (inclusive). Levels recomputed each bar. Entry arms only from the bar **after** the reset bar.
- **Trigger (uptrend)**: `low ≤ EMA` → LONG. **Trigger (downtrend)**: `high ≥ EMA` → SHORT.
- On trigger: freeze Entry, SL, TP, Top. Fire one alert.
- **IN_TRADE**: from the bar after entry, check the bar's high/low against TP and SL.
  - Trade TP / SL hit → reset (trend per "Trend and streaks").
  - Both in one bar → treat as the trade's SL (conservative).
- No alerts on exit (Binance handles TP/SL orders).

## Starting direction

- `Start mode = Auto` (default): starts on the first bar with a valid EMA; direction = close above EMA → uptrend, else downtrend.
- `Start mode = Manual`: inputs `Start date` and `Start direction` (Auto / Long / Short). Bars before the start date are ignored. Auto again means price vs EMA at that bar.

## EMA source

`request.security(syminfo.tickerid, "1", ta.ema(close, 1560))` with no lookahead.

- Realtime: live 1m EMA on every tick (used for alerts).
- Historical: value at each 4h bar close → historical trade path is approximate. The manual start exists to correct the current state if needed.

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

Realtime safety: a `varip` guard ensures one alert per trade even if the realtime bar recalculates on later ticks.

Join bar: the bar that is already open when the script starts (chart opened, input changed, or alert created/re-saved mid-bar). The script never saw that bar's earlier ticks, so on it the touch uses the historical bar-range rule (low/high vs EMA). That keeps the state the same as after a reload. An entry found this way is marked as entered but only sends an alert if price is touching the EMA at that tick; a touch that happened before the script started is not alerted late. Later bars use the live tick rule.

## Inputs

| Group | Input | Default |
|---|---|---|
| EMA | Length | 1560 |
| EMA | Timeframe | 1 |
| Fib | Entry ratio | 1.382 |
| Fib | SL ratio | 2.618 |
| Risk | RR (TP multiple) | 1.0 |
| Risk | Minimum SL % | 1.0 |
| Risk | TP at higher high / lower low | on |
| Risk | SL lookback (bars) | 500 |
| Mode | Inverted trade | off |
| Mode | Inverted: anchor SL % to original 1R TP | on |
| Mode | Trade direction | Long & Short |
| Start | Start mode | Auto |
| Start | Start date | — |
| Start | Start direction | Auto |
| Webhook | Symbol label | BTCUSDT |
| Webhook | Leverage | 100 |
| Webhook | Risk per trade ($) | 40 |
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

- Orders: at each bar close while waiting, cancel and re-place one entry at the current EMA, with `strategy.exit` at the plan's TP and SL. Limit order when the trade side equals the trend (price comes to the EMA from the favourable side), stop order otherwise (inverted).
- Fills drive the engine: a position appearing (or a trade closing in the same bar) marks the entry with the resting plan; a closed trade is a TP when its exit price is nearer the TP than the SL. Streaks, trend flip and Top/Bottom reset then follow the indicator's rules.
- Size: `Sent SL % (bot)` → risk $ ÷ (entry × slPct / 100); `SL price` → risk $ ÷ |entry − SL|.
- Defaults: initial capital 10,000, commission 0.05% per order, margin 1% long/short, no pyramiding.
- Table (bottom-right): trend/state, mode and sizing, trades (TP/SL), win rate, net P/L, max drawdown, current streak, longest SL streak, max risk used, next risk, first trade date, equity.
- Trade direction: a skipped side places no orders; it is followed virtually (entry when price reaches the plan's entry, exits from the next bar, SL first if both), so the trend path matches `Long & Short`. Skipped trades are counted separately and don't change the streak.
- Known difference: orders are placed at a bar close and fill on a later bar, so entries can be one bar later than the indicator's historical touch.

## Out of scope

- Exit alerts, multiple concurrent trades.

## Verification

1. Compiles in the TradingView Pine Editor with no errors.
2. Values on the live chart are consistent with the math above (Entry = EMA, 2.618 / SL / TP relationships).
3. Info table message matches the webhook format.

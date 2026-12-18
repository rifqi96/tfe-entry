# TFE Entry

TradingView Pine Script v6 indicator. Trend-based fib extension entry where the 1.382 level sits on the 1-minute EMA 1560. Sends a webhook-ready alert when price touches the entry.

- **Uptrend:** LONG when price drops to the EMA. **Downtrend:** SHORT when price rises to the EMA.
- **SL:** the most recent 4h candle whose range touches the 2.618 level. Longs use its low, shorts its high. If no candle touches it, SL falls back to the 2.618 level. If the SL ends up closer than **Minimum SL %** (default 1%), it is pushed out to that %.
- **TP:** Entry ± RR × SL distance (default 1:1). With **TP at higher high / lower low** on (the default), the TP moves out to the Top/Bottom when that is further away. RR isn't recalculated.
- **Trend:** price reaching the original SL level flips the trend. Price reaching the original TP level keeps it.
- **Inverted trade** (off by default): same entry, opposite side, TP and SL swapped. The SL price sent is the original TP, but the SL % follows **Inverted: anchor SL % to original 1R TP**:
  - **On (default):** the SL % stays at the original 1:1 distance, whatever the RR or the higher-high adjustment. E.g. RR 2 → `(5.57%)53560`, where 53560 is actually 11.14% away.
  - **Off:** the SL % follows RR (RR × original SL %): `(11.14%)53560`.
- Exit labels count streaks: `TP(1)`, `TP(2)`, … and `SL(1)`, `SL(2)`, … A TP resets the SL count and an SL resets the TP count.
- **Trade direction** (Mode group): `Long & Short` (default), `Long only` or `Short only`. Long only / Short only force every trade to that side, and **Inverted trade** is greyed out because it has no effect: each setup has only two possible trades (normal or inverted), and forcing the side already picks one. A setup whose normal side is the forced side is traded normally; a setup against it is traded inverted (TP and SL swapped, SL % per the anchor setting). Example, Long only: uptrend → normal long, downtrend → inverted long. Every trade sends an alert and counts in the TP/SL streak; the trend still flips when the original SL level is reached. The table's Mode row shows `Normal`/`Inverted` per setup plus the forced direction.
- **Increase risk after each SL** (off by default): after an SL, the next trade risks all losses in the current SL streak plus one base, so the risk doubles. Base $100 → $100, after SL(1) $200, after SL(2) $400 (100 + 200 + 100), after SL(3) $800 (100 + 200 + 400 + 100), … A TP resets it to $100. The table's **Risk** row shows the amount and the multiple.

Full design: [docs/specs/2026-12-09-tfe-entry-design.md](docs/specs/2026-12-09-tfe-entry-design.md)

## Install

1. Open a **4h** chart (e.g. BTCUSD / BTCUSDT).
2. Pine Editor → paste [tfe-entry.pine](tfe-entry.pine) → **Save** → **Add to chart**.
3. Set **Risk per trade** under **Quick access**, and fill in **Webhook**: symbol label, leverage, SL format, slot, user key.

The settings you change most come first: **Quick access** (Risk per trade), **Mode**, **Auto-stop**, **Start**. The set-once ones follow: EMA, Fib, Risk, Webhook, Visuals, Table rows.

## Alert (webhook)

1. Create Alert → Condition: **TFE Entry** → **Any alert() function call**.
2. Notifications → Webhook URL → your endpoint.
3. Leave the message box alone. The script builds the message itself:

```
BTCUSDT(x100), buy-plan, $40.00, market|50806|(5.38%)45505, 1, yourkey
```

**SL format** input:

| Option | Sends |
|---|---|
| `(%)price` (default) | `market|50806|(5.38%)45505` |
| `% only` | `market|50806|5.38%` |
| `price only` | `market|50806|45505` |

One alert fires per trade, at the tick where price touches the EMA. Exits send no alert, because the TP/SL orders sit on Binance.

After a TP or SL, the next trade can start in the **same 4h candle**, as soon as price touches the EMA again. The **Entry bar** row shows the entry time and `live` for an entry the script caught live.

Entry, TP and SL are locked when the alert fires. After a chart reload or an alert restart, the script finds the same entry minute again in the 1-minute candles, so the levels come back the same apart from a small rounding difference (see [Limits](#limits)).

## Auto-stop

Stops new entry alerts by itself, e.g. while you're away. Off by default.

| Input | What it does |
|---|---|
| **Stop after TPs** | Stops after this many TPs. `1` = stop at the next TP. `0` = off |
| **Stop after SLs in a row** | Stops after this many losses in a row. `0` = off. Caps **Increase risk after each SL** |
| **Count from** | Only trades that close after this moment count, including one that is already open |

1. Set the limits and set **Count from** to now.
2. Check the table: the **Auto-stop** row should say `ON · TP 0/1 · …`, not `STOPPED`.
3. Create or re-save the entry alert. An alert keeps the settings it was saved with.

After a stop:

- The TradingView alert stays active but sends nothing. A trade that is already open isn't touched, because its TP/SL went out with the entry.
- The table shows `STOPPED after TP(1)`. Later trades are drawn grey and are not alerted. They still count in the chart's TP/SL streak, so they affect the stepped risk after a restart.
- To start again, set a new **Count from** and re-save the alert.

**Get notified:** create a second alert with condition **TFE** → **Auto-stopped**, frequency **Once per bar**, app notification on and **no webhook**. Re-save it whenever you re-save the entry alert.

To stop at a fixed date instead, use the alert's own **Expiration**.

## Visuals

Each item has its own toggle under **Visuals**:
- 1m EMA line
- entry markers
- TP(n)/SL(n) labels
- past trade lines
- live fib levels
- live entry/SL/TP lines
- SL candle marker
- info table
- **Hide slot & user key in table** (on by default): the table's message preview shows `***` for slot and user key. The alert always sends the real values.

Each info table row can be shown or hidden under **Table rows**: Trend, Mode, State, Top / Bottom, Entry, Fib SL level, SL, TP, Basis, Streak, Risk, Alert message, Entry bar (all on by default). Hidden rows leave no gaps. These are visual only and don't change what the alert sends.

## Start mode

- **Auto** (default): starts on the first bar with an EMA value. Direction comes from price vs EMA.
- **Manual:** set a start date and direction (Auto / Long / Short). Use this if the trend the script worked out doesn't match what you see.

## Backtest (strategy version)

[tfe-entry-strategy.pine](tfe-entry-strategy.pine) is a strategy with the same trend / fib / SL / TP engine and no webhook. Use it to see how the settings would have done; keep using the indicator for live alerts.

1. Pine Editor → new strategy → paste [tfe-entry-strategy.pine](tfe-entry-strategy.pine) → **Save** → **Add to chart** on a **5m chart**. It still uses 4h candles for the SL.
2. Copy the indicator's settings into it (same input names), then open the **Strategy Tester** tab.

How it trades:

- At each chart bar close it places a resting entry at the 1m EMA with the plan's TP and SL: a limit order in normal mode, a stop order in inverted mode.
- **Size from**: `Sent SL % (bot)` (default) sizes like the bot, risk $ ÷ (entry × SL % in the alert). In inverted mode the real SL can be further than that %, so a loss can be more than the risk $. `SL price` sizes from the real SL price.
- Doubling risk after each SL works the same as in the indicator.
- **Trade direction** works the same as in the indicator; the table's Mode row shows e.g. `Long only (forced)`.
- Defaults: $10,000 capital, 0.05% fee per side (Binance taker), 1% margin (100x). Change them under **Properties**.
- Its stats table (bottom-right) adds what the Strategy Tester doesn't show: longest SL streak, max risk used, next trade's risk and the first trade's date.
- **Auto-stop** is not included: it only mutes alerts.

**Why a 5m chart:** a strategy can only place orders at a chart bar's close.

| Chart | Entry price | New trade in the same 4h candle as an exit |
|---|---|---|
| 5m | EMA at most 5 minutes old | Yes, from the next 5m bar |
| 4h | EMA of the last 4h close | No, one candle later |

On BTCUSD (Oct–Dec 2026) the 5m backtest had the same 30 trades as the indicator. On a 4h chart the table shows `Approximate: use a 5m chart`. How far back a 5m chart goes depends on your TradingView plan.

**Candle timeframe** (default 4h) should be the timeframe you run the indicator on.

## Limits

- TP and SL are judged from the chart's price, not from the bot's fills. Auto-stop, streaks and stepped risk all depend on this.
- After a chart reload, or if TradingView restarts the alert, trades are rebuilt from 1-minute candles. The entry is then the EMA at the end of the touch minute instead of at the exact tick. With EMA 1560 that differs by about 0.13% of the price move inside that minute (a $100 move → about $0.13), and TP/SL by a similar amount. Your real order is always the one the alert sent.
- Inside a single minute the order of prices is unknown on past candles, so an exit or a new entry is checked from the next minute. Two events within the same minute can therefore differ from what happened live.
- Without 1-minute data (or on a chart below 1m) past candles are checked as a whole, so the second of two events in one candle moves to the next candle.
- **Count from** is as precise as one candle: an exit earlier in the same candle also counts.
- If the chart is opened, an input changed, or the alert saved while a 4h bar is in progress, the first check goes through that bar's 1-minute candles so far. An entry found by it happened before that moment, so it is shown as IN TRADE but is not alerted late. From the next tick on, the live rules apply.
- How far back the script can run depends on how much 1m history TradingView provides. On BTCUSD 4h the backtest starts in early October 2026 (about 2 months).

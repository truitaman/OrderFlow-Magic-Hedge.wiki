# 🌊 Wick Magic Hedge
**Hold both sides of the market simultaneously. Let HCM decide when the combined trade is done.**
*Simultaneous LONG + SHORT. Combined PnL control. Live ratio balancing. OrderFlow or Classic TA — bidirectionally.*

> 📘 This wiki covers **Wick Magic Hedge v1.3.16**. See [What's New in v1.3.16](#-whats-new-in-v1316) below, and [Section 30 — Version History](#-30-version-history) for older releases.

---

## 🆕 What's New in v1.3.16

*Everything below is new since v1.3.2, and included in the current build.*

**🆕 New in v1.3.16**
* **[Compound Profits grows with your capital](#compound-profits)** — the Trade Size now grows in proportion to the profit made versus your Total Capital, the same on entries and DCA, instead of adding the full offset to every order.
* **[Win Streak Trading Limit](#-win-streak-trading-limit-experimental)** *(experimental)* — each winning cycle raises the next entry of that leg; the first DCA or a losing close sends it back to base.
* **[Partial Close Auto Distance](#-partial-close-auto-distance-experimental)** *(experimental)* — the partial close target follows volatility like the DCA Auto Spread, on both legs.
* **SHORT exits on Bitget and Bybit** — on USD-based exchanges the SHORT could reach its trailing take-profit and then skip the close. The SHORT size is now tracked correctly on every exchange, and existing positions are corrected on the first run.
* **Smart Rebalance after an emergency SHORT close** — after a forced SHORT close (Liquidation Guard, Kill Position, HCM close-all), Max Unhedged goes back to the normal correction until the SHORT re-enters, so the LONG is not left unhedged through a pullback.
* **True Cost on the SHORT pair sidebar** — the SHORT pair now shows its own `🧾 True Cost` and `💵 True uPnL` tiles, and its Min Profit price uses the True Cost like the Target Exit.
* **Clearer logs** — every SHORT close writes its reason, the SHORT scale-in log no longer looks like scale-in is off, and an S/R zone change is logged once instead of every tick.

**Also in v1.3.15**

**⚖️ Hedge management**
* **[HCM Smart Rebalance](#-hcm-smart-rebalance-experimental)** *(experimental)* — with Max Unhedged in `rebalance`, the light leg rebalances with its own normal entries, made bigger by the Rebalance TL Multiplier, instead of market orders. A leg that closed on its own exit waits for its next natural entry instead of being reopened at once.
* **[HCM Rebalance Waits For Signal](#-hcm-rebalance-waits-for-signal-experimental)** *(experimental)* — Max Unhedged corrections wait for the light leg's own entry conditions (orderflow with tape and trap confirmation, Smart S/R, Confluence Entry Gate), and the SHORT never reopens below its last order. No more shorting the exact bottom right after a LONG DCA.

**🎯 Entries & exits**
* **[Confluence Entry Gate](#-confluence-entry-gate-experimental)** *(experimental)* — each leg only opens a fresh position when the Confluence Score backs its own side.
* **Higher-timeframe break confirmation** — Smart S/R Bias confirms the break of a 4h or daily level with candles of that same timeframe.
* **[S/R Direction Exit upgrades](#-sr-direction-exit)** — Loss Mode (price or margin) on both legs, Max Position up to 10×, Min Hold now 10 candles by default (up to 20), optional Confluence Confirmation, and safer handling of levels that act as both support and resistance.
* **SHORT partial parity** — the SHORT partial close now behaves exactly like the LONG: same OrderFlow logic, per-fill slices, minimum profit checked on the slice and at the real exit price. In Classic TA it waits for a closed green Heikin Ashi candle.
* **SHORT trailing parity** — an armed SHORT trail resets when price crosses back above entry, and re-arms cleanly once the SHORT is in profit again.
* **Partials with a small Trade Size** sell the smallest valid amount instead of getting stuck just under the exchange minimum.

**🛡️ Protection**
* **Kill Position trailing is now reliable on long-running positions** — the trail arms only once the open profit really reaches the activation level, then stays armed until the position closes.
* **Circuit Breaker** counts every real close, including Liquidation Guard closes.
* **Restart & desync safety** — no DCA, rebuy or Scale-In on the candle right after a restart, no new entry on top of a filled order Gunbot cannot see yet, and no entries while candles are frozen.

**📈 Position management**
* **[True Cost per leg everywhere](#-true-cost-basis--per-leg)** — Target Exit, trailing, re-entries and the DCA ladder of each leg follow its True Cost. It lives in the pair state (never in `config.js`), and the SHORT's TCB line is also drawn on the SHORT chart.
* **[Scale-In](#-scale-in--both-legs)** — clearer editor labels, **Auto Distance** and **Allow While Underwater** on both legs, and labels that show `waiting profit` until an add can really fire.
* **Compound Profits rebuilt** — stored in the pair state, SHORT cycles counted correctly, reset when switched off.
* **Min Notional** — with Compound on, a compounded size below the minimum is raised to it instead of blocked. It is also the minimum for closes, partials and dust. A full close is never blocked by the exchange minimum.

**🌐 Exchanges, editor & chart**
* **Hedge Exchange** is filled from the pair's exchange when missing.
* **Fixes:** partials on AsterDex, AsterDex Multi-Assets capital, Bybit order ids, Binance public tape when the core returns an API-key error, and order-reject detection on Hyperliquid and Bitget.
* **New editor tabs:** ATR Strength and ROC Momentum in one **Protections** tab, Alternative.me, CoinMarketCap and Mimix in one **Fear & Greed** tab.
* **[Chart lines](#-chart-lines)** — the Futures line layout on both charts, white labels on every line, Kill Stop and Kill Trail lines, Target Exit and TCB lines.

---

## 🔹 1. What is Hedge Mode?

Most futures trading is unidirectional: you pick a side — Long or Short — and you manage one position at a time. Hedge Mode is different. Wick Magic Hedge holds a **Long and a Short on the same asset simultaneously** on six exchanges: natively on Bitget, Bybit and AsterDex, across two quote assets on Binance Futures, and across two exchange connections (two wallets) on Hyperliquid and dYdX v4 — see the note below.

This is not a neutral strategy by nature. You are not frozen. Both sides have their own entry, DCA, exit, and trailing logic. You can be heavily Long while holding a small Short as insurance, or run a balanced 1:1 exposure, or tilt the ratio dynamically based on market conditions. **The strategy decides the exposure. You decide the rules.**

### Why Hedge Mode is Powerful — and Dangerous

**The power:**
- When the market makes a big move, one side profits. The other side absorbs the drawdown rather than triggering a stop loss. You stay in the trade through volatility.
- During sideways consolidation, both sides can close in profit as price oscillates between support and resistance.
- When funding rates are positive, your Short side *receives* funding payments. The hedge costs you nothing on the Short — you're being paid to hold it.

**The danger:**
- Running two positions naively means two sets of losses during a strong trend. This is how hedge mode kills accounts: both sides bleeding at the same time, neither closing.
- Standard bots cannot manage this correctly. They treat each pair independently, with no awareness that the two positions form a single capital unit.

**Wick Magic Hedge** is the only strategy in the Gunbot ecosystem built from the ground up for this specific challenge. It understands both positions as one trade, controls them through a unified capital management engine (HCM), and treats combined PnL — not individual side PnL — as the signal to exit.

---

## 🔹 2. Master / Slave Pair Architecture

Gunbot cycles each pair independently. To run hedge mode you configure two pairs on the same exchange: `USDT-BTC-LONG` and `USDT-BTC-SHORT`. In a standard setup, each pair runs its own complete strategy instance — duplicating indicator computation, holding separate state, and sharing nothing.

Wick Magic Hedge uses a fundamentally different architecture:

### The LONG Pair is the Master

The **LONG pair** runs everything:
- All indicator calculations (RSI, Heikin Ashi, SuperTrend, SMA200, EMA lines, ATR, Confluence Trend)
- The entire OrderFlow engine (order book imbalance, PTH tape, GA calibration, S/R levels, trap detection)
- All HCM logic (combined PnL, ratio guard, cycle age)
- The SHORT trailing status
- All entry and exit decisions for both directions

### The SHORT Pair is the Slave

The **SHORT pair** does almost nothing on its own tick:
1. Reads its position data from the exchange
2. Reads trail status from the LONG pair
3. Renders its own sidebar with live position info
4. Draws S/R lines
5. Executes SHORT orders when instructed by the master

This means: one GA calibration, one set of S/R levels, one ATR calculation, one Institution Hours check — all shared between both directions. The SHORT pair is a thin execution shell.

### 🤖 Auto-Create SHORT Slave

On every tick, the LONG master checks whether the SHORT pair exists in `config.js`. If it doesn't — or if the strategy name or exchange is wrong — it creates it automatically with the minimum configuration needed:

- Strategy: `wick-magic-hedge`
- Exchange: copied from the LONG pair
- **Candle Period**, **Candle History Length**, **Leverage**: copied from LONG

Everything else — all trading parameters — is read from the LONG pair's config at runtime. You configure one pair. The strategy handles the rest.

> **To add a hedge pair:** Configure `USDT-YOURPAIR-LONG` with any preset. Add it to Gunbot. The `-SHORT` pair is created automatically on the first tick.

**Multi-slot connections.** If you run several connections of the same exchange in one Gunbot instance (for example two AsterDex, Bitget or Bybit slots), the strategy resolves the right connection on its own, so the SHORT slave is always created next to its own LONG.

> **Note — Hyperliquid and dYdX v4 are architecturally different.** Everything above describes native hedge on Bitget, Bybit, and AsterDex, where both legs run on the same exchange connection. Hyperliquid and dYdX v4 have no native hedge mode — the SHORT leg lives on a **second exchange connection** (a second wallet) instead of a second pair on the same connection. Binance Futures uses a second quote asset instead. See [Section 27 — Multi-Exchange Hedge Setups](#-27-multi-exchange-hedge-setups--binance-futures-hyperliquid--dydx-v4) for these setup flows.

---

## 🔹 3. OrderFlow Trading in Hedge Mode

Most trading strategies read **candles** — they look at where the price has been and try to predict where it goes next. OrderFlow is different. Instead of the past, it reads **what is happening right now** in the live market.

On every supported hedge exchange, two live data sources are available:

### 📖 The Live Order Book

The order book is a real-time list of all pending Long (Bid) and Short (Ask) orders. When buyers significantly outnumber sellers by volume, the market has **bullish pressure**. When sellers dominate, there is **bearish pressure**.

Wick Magic Hedge calculates this as an **imbalance score** from -1 (pure selling pressure) to +1 (pure buying pressure). This is your core sniper signal — for both Long and Short entries.

- A bullish imbalance (positive) → LONG entry candidate
- A bearish imbalance (negative) → SHORT entry candidate

### 🔬 Public Trade History (PTH) & Tape Confirmation

The order book shows *pending* orders. The PTH shows orders that have *already executed* — real trades from the last 90 seconds. Wick Magic cross-checks order book imbalances with real executed volume. If the book looks bullish but the tape shows aggressive sellers, the entry is blocked.

> **Binance tape note:** if Gunbot's core returns an API-key error when the strategy asks for public trades, Wick Magic reads the same public tape from Binance's public feed instead, so tape confirmation keeps working.

### 🔄 True Bidirectional Logic — One Calibration for Both Sides

The key difference from a unidirectional bot: **one GA calibration serves both Long and Short entries**. The same trained buy/sell thresholds gate both sides. The bot does not need separate training for each direction — it uses the absolute imbalance score and applies it in the appropriate direction based on the current master tick.

- **Going Long:** Bullish OB imbalance (+). Fear hitting resistance. DCA when price drops.
- **Going Short:** Bearish OB imbalance (-). Fear hitting support. DCA when price rises.

---

## 🔹 4. The Machine Learning Engine

One of the most powerful parts of Wick Magic Hedge is that it **calibrates itself automatically** using a custom Genetic Algorithm (GA).

### What is a Genetic Algorithm?

Instead of hard-coding fixed entry thresholds, the algorithm continuously evolves them against a rolling window of recent real samples for this specific pair — testing many candidates, keeping the best performers, and discarding the rest. The result is a calibrated buy/sell threshold that fits the pair's actual behavior, not a generic default.

This means on `USDT-ETH` the GA might settle on `buyTh: 0.52` while on `USDT-BTC` it settles on `buyTh: 0.38`. No manual tuning needed.

**When it recalibrates:**
- Every 4 hours, on a regular schedule.
- Instantly, when ATR volatility shifts significantly.
- Early, when the market runs strongly in one direction. This keeps the thresholds from going stale in the middle of a pump or a dump. No setting is needed; it is always on.

**What you see in the sidebar:**
- `🧬 GA samples` — candles collected for training.
- `🟢 Buy threshold` — the GA's current calibrated Long entry level.
- `🔴 Sell threshold` — the GA's current calibrated Short entry level.

**Warmup Sampling**

When you add a new pair, the GA starts with zero samples. **Warmup Sampling** (enabled by default) blocks new OrderFlow entries until enough calibration samples are collected (120–180 samples). This ensures your very first trade fires with properly calibrated thresholds. Re-entries on existing positions are never blocked.

---

## 🔹 5. Support & Resistance Confluence (Hedge Adapted)

Even with a perfect OrderFlow signal, entering in the middle of nowhere is reckless. Wick Magic adds a **multi-timeframe S/R gate**.

When S/R Confluence is enabled, OrderFlow entries are only allowed when price is **near one of these confirmed zones**. In hedge mode, this protects both directions:

- **In a Long:** Blocks opening long if price is right below an HTF Resistance.
- **In a Short:** Blocks opening short if price is right on top of an HTF Support.

**S/R levels are computed once on the LONG master** and shown on both charts. The SHORT pair chart displays the same zones — no duplicate computation.

**Daily Level Authority**

Support and resistance levels from the **daily timeframe** are always respected by the entry gate — even when they don't overlap with levels from other timeframes. A 1D support with 13 touches is a structural level that shouldn't be ignored just because the 5m and 1h pivots didn't land in the same zone. Daily levels carry full gating authority alongside confluent zones.

**4h-Only Levels (optional)**

When price moves into a fresh range, daily pivots may not have formed there yet. Turn on **Allow 4h-Only S/R Levels** and, if no daily or confluent level is near price, the gate also accepts a standalone 4h level as a valid entry zone. Off by default.

**S/R Zone Exhaustion (The DCA Shield)**

When price oscillates around the same S/R zone, the OrderFlow signal can fire multiple re-entries at essentially the same price. **Max Re-Entries per S/R Level** solves this: once you exhaust your allowed entries at a specific price band, new re-entries are blocked until price reaches the **next distinct structural level**.

---

## 🔹 6. Smart S/R Bias (Direction Gate)

Standard S/R Confluence gates *whether* to enter near a zone. **Enable Smart S/R Bias** goes one step further — it gates *which direction* you can enter based on where price is relative to nearby zones.

| Price position | Zone type | Bias | Effect |
|---|---|---|---|
| Above a support zone | Support | **LONG only** | SHORT entries blocked |
| Below a support zone (confirmed break) | Support → Resistance | **SHORT only** | LONG entries blocked |
| Below a resistance zone | Resistance | **SHORT only** | LONG entries blocked |
| Above a resistance zone (confirmed break) | Resistance → Support | **LONG only** | SHORT entries blocked |

**Multi-Level Analysis**

Smart S/R Bias looks at **all levels within proximity** and builds a consensus from them, instead of trusting only the closest one. Major structural zones carry more authority than minor intraday levels. When nearby zones clearly disagree, the zone is treated as **contested** and entries are blocked in both directions until the picture clears.

**Break Confirmation**

A price crossing a zone is **not enough** to flip bias. The bot waits until **Break Confirmation Candles** have fully closed on the other side before considering the break confirmed. This prevents trading false breakouts.

**Each level confirms on its own timeframe (v1.3.15).** A break of a 4h level is confirmed with 4h candles, a break of a daily level with daily candles. Before, a few 5-minute closes under a 4h support could turn it into resistance and allow a SHORT right on the floor. If the candles for that timeframe are not available yet, the break simply counts as not confirmed.

**Rules applied to new entries only.** Rebuys and DCA into an existing position are never affected by Smart S/R Bias.

### 🔄 S/R Direction Exit

If the market structure shifts after you enter, **S/R Direction Exit** provides an early escape. When enabled, it monitors open positions against the live S/R bias and closes early if three conditions align:

1. **Wrong side detected** — the S/R bias says LONG but you're SHORT (or vice versa).
2. **Imbalance confirms the reversal** — live OrderFlow has flipped in the direction of the S/R bias.
3. **Position is small** — only fires for positions up to **Direction Exit Max Position (×)** times a single trade's margin (range 1–10). To keep it active after several DCAs, set it to 1 + the number of DCAs you allow, plus 1 of headroom (e.g. 6 DCAs → 8).

The exit allows a configurable loss defined by **Direction Exit Max Loss (%)**, default `2`. **Direction Exit Loss Mode** decides how that loss is measured, on both legs:

| Mode | Meaning |
|---|---|
| `price` (default) | Percentage of **price change** from the entry. Independent of leverage. |
| `margin` | Percentage of the **margin committed**. The real risk on the position, scaled by your leverage. |

Example with 5x leverage: a -2% price move is a -10% margin loss. In `margin` mode, a limit of 2 triggers at a -0.4% price move, in `price` mode it waits for -2%.

**Levels that are both support and resistance** only count toward an exit once the closes of the exit timeframe confirm on which side price really is. Until then they stay neutral. Entries are unchanged.

**Off by default.** In hedge mode specifically, this can close your SHORT leg the moment S/R bias flips toward LONG (or vice versa) — which is exactly what a directional bot wants, but may fight your hedge ratio if you're relying on both legs staying open. Leave it OFF unless you understand how an early one-sided close interacts with your HCM ratio guard and Dynamic Ratio settings.

**Direction Exit Timeframe** controls which S/R levels are allowed to trigger the exit:

| Setting | Reacts to | Use case |
|---|---|---|
| `all` | Every detected level, including short-term ones | Fastest reaction, but a 5m-level flip can trigger a close |
| `long` | Only higher-timeframe context levels | Filters out intraday noise, reacts to real structural shifts |
| `daily` | Only daily levels | Most conservative — ignores everything except genuine daily structure changes |

Applies identically to both the LONG master and the SHORT slave. If the requested timeframe doesn't have enough data yet (e.g. a new pair with no daily history), the exit simply doesn't evaluate that tick — it never silently falls back to `all` and fires on the wrong timeframe.

Four more settings make the exit calmer and harder to trigger by noise:

| Setting | Default | What it does |
|---|---|---|
| **Direction Exit Min Hold (candles)** | `10` | The position must be open for at least this many candles of the main period before the exit may close it (range 0–20, `0` turns the wait off). The LONG is measured from its entry fill, the SHORT from its last own order. |
| **Direction Exit Imbalance Mode** | `threshold` | `threshold`: the order book imbalance must cross the calibrated OrderFlow threshold against your position. `sign`: any imbalance against the position counts, which is much more sensitive. |
| **Direction Exit Strict Timeframe** | `on` | With Timeframe `long` or `daily`, ignores levels that were merged with a short-term level, so only genuine higher-timeframe structure can trigger the exit. |
| **Direction Exit Confluence Confirmation** | `off` | Extra confirmation before closing: the Confluence Score must also agree that the trend has turned against the position (it uses **Confluence Min Score**). Works with any Institutional Trend engine. |

---

## 🔹 7. Bull & Bear Trap Detection

Markets fake moves to liquidate high-leverage traders. A **bull trap** is a sharp push upward that quickly reverses. A **bear trap** is a sudden drop that quickly bounces back.

Wick Magic cross-checks the order book shape against the actual tape. If the book is showing one direction but real executed trades contradict it, the entry and the re-buy are blocked before you get caught in the fake move: LONG positions skip bull traps, SHORT positions skip bear traps.

You'll see `🪤 Trap guard: CLEAR` or `🐻 Bear trap` / `🐂 Bull trap` live in the sidebar.

---

## 🔹 8. Institutional Absorption

When large market makers defend a price level, they absorb incoming pressure without allowing the price to break. This shows up as:
- High volume pushing against a level
- Price barely moving
- Strong bid/ask side holding in the order book

Wick Magic detects this pattern and uses it as **extra confirmation** for entries — or to override a contradictory tape read. Best used on major pairs (BTC, ETH, SOL) where institutional liquidity is thick.

---

## 🔹 9. Institution Hours

Crypto trades 24/7, but institutional volume isn't evenly distributed. The bulk of real order flow concentrates during the **London session** through the **New York close** (7–21 UTC). Outside those hours, order books are thinner, and spoofing is more common.

> ⚠️ **Hedge mode note:** Institution Hours applies to **both LONG and SHORT entries**. In scout mode, both sides require higher conviction before firing. In block mode, neither side enters outside institutional hours.

- **Scout mode** — entries are still possible, but the conviction bar is raised. The OrderFlow threshold is multiplied by 1.4× and Institutional Absorption is forced on.
- **Block mode** — zero entries allowed outside institutional hours.

**Weekend Mode** decides how Saturdays and Sundays are treated:

| Setting | Weekend behavior |
|---|---|
| `scout` | Raised thresholds all weekend. |
| `block` | No entries on weekends. |
| `full` | Weekends are treated like weekdays. |
| `weekends-only` | Weekdays always trade at full power, and the scout restrictions apply only on weekends. The session window is ignored on weekdays. |

*Note: Exits, partial closes, and trailing stops are NEVER affected by Institution Hours. You always take profits 24/7.*

---

## 🔹 10. Cross-Exchange Signal Pair

*Trade on Bitget. Read the market on Binance Futures. Best of both worlds.*

**Signal Pair** and **Signal Exchange** let you point the OrderFlow engine at a different pair and exchange as its **data source**, while actual trades execute on your configured hedge exchange.

**How it works:**
1. Configure `Signal Pair: USDT-BTC` and `Signal Exchange: binanceFutures`.
2. On every strategy tick, the bot reads the **live order book** and **PTH tape** from Binance's `USDT-BTC` market via Gunbot's internal ledger.
3. All signal calculations — imbalance score, GA calibration, trap detection — run against Binance data.
4. The resulting buy/sell signal gates entries on your hedge positions, on any supported hedge exchange.

**Requirements:**
- The signal pair **must be cycling in Gunbot** on the source exchange.
- If Signal Exchange is left empty, defaults to the same exchange as the trading pair.
- If both are empty, the feature is disabled.

When active, the sidebar shows:
```text
📡 Signal Pair    USDT-BTC @ binanceFutures
```

---

## ⚡ Volatility Percentile Gate

*Automatically raises entry thresholds when the market gets too choppy. Fewer entries in chaos, full power in clean conditions.*

In high-volatility environments, OrderBook imbalance signals generate more noise — false breakouts, whipsaws, and traps become more frequent. The Volatility Percentile Gate watches recent ATR history and raises the entry bar automatically when volatility is elevated. When conditions normalize, the gate deactivates instantly with no manual action needed.

This **stacks with the ATR Strength Classifier** — both can be active simultaneously.

The gate requires a short warmup period when first added to a pair. Until then, the sidebar shows `warming (X/20)`.

**How to activate:** Set **Volatility Percentile Gate** to a value above 0 in the Orderflow settings section. Choose a timeframe with **Vol Gate Timeframe**: `period` reacts to sudden spikes fast, `long` filters sustained choppy regimes, `daily` gives a macro view.

### Sidebar

```text
⚡ Vol Gate    P45 / 80                  ← ATR at P45, below gate (80). Normal trading.
⚡ Vol Gate    P88 / 80 ⚠️×1.5           ← ATR at P88, ABOVE gate. Thresholds raised ×1.5.
⚡ Vol Gate    warming (15/20)           ← Collecting samples. No filtering yet.
```

---

## 📊 11. ATR Strength Classifier

*A ranging market and a trending market look the same to a fixed threshold. One deserves caution, the other deserves confidence.*

The **ATR Strength Classifier** reads real-time market intensity and adjusts entry difficulty automatically — raising the bar when conditions are extreme (too quiet or too wild) and relaxing it when things are healthy. Current market status is always visible in the sidebar.

This works alongside the Volatility Percentile Gate and the two multipliers stack when both are active simultaneously.

The classifier is your own setting: switching presets never turns it on or off. It is recommended ON for hedge mode. With the `rapid` Entry Filter Profile (used by `hedge_scalp_aggressive`) it is bypassed on new entries (see Section 31).

**How to activate:** Enable **ATR Strength Classifier** in the **Protections** tab of the editor.

### Sidebar

```text
📊 ATR Strength    📈 AVERAGE ×1.00    ← Healthy conditions. Normal trading.
📊 ATR Strength    🔥 REKT ×1.xx       ← Extreme volatility. Thresholds raised.
📊 ATR Strength    💀 DEAD ×1.xx       ← Market compressed. Slight selectivity.
```

---

## 📉 12. ROC Momentum Filter 

*Getting into a move just as it's dying is one of the most common entry mistakes in automated trading.*

The **ROC Momentum Filter** is a pre-entry gate that confirms momentum is alive before allowing an order through. If the move is fading, the bot waits for a fresh burst instead of chasing the tail.

This only applies to **new position entries** — DCA into an existing position is never affected.

The filter is your own setting: switching presets never turns it on or off. It is recommended ON for hedge mode. With the `rapid` Entry Filter Profile (used by `hedge_scalp_aggressive`) it is bypassed on new entries.

**How to activate:** Enable **ROC Momentum Filter** in the **Protections** tab of the editor.

### Auto-Override on Confluence Trend

Sometimes the filter vetoes an entry in the middle of a move that the higher timeframe clearly supports. Turn on **Auto-Override on Confluence Trend** and the veto is skipped whenever the Confluence engine already backs your entry direction with enough score. It has no effect unless the Institutional Trend Engine is `confluence`. Off by default.

### Sidebar

```text
📉 ROC Filter    ✅ Active | p1 b3 ≥0.2%    ← Active with configured parameters
```

---

## 🔹 13. Kill Position — Bidirectional (Hedge Edition)

*Your last line of defence. Closes both sides simultaneously. Independent of all other logic.*

Kill Position is an emergency exit that monitors your **unrealized PnL in USD** on every tick, independently of HCM, OrderFlow, DCA state, and all other checks. If the LONG position hits the configured threshold, it closes immediately at market — **and simultaneously closes the SHORT position** via the slave adapter.

The uPnL value is read directly from the exchange adapter (funding fees already included). This is your true net exposure at the time of the check.

### Kill Position Mode

Two modes, selectable via **Kill Position Mode**:

**USD Mode (default)** — Fixed dollar thresholds. You set flat USD amounts for the hard stop, trail distance, and take profit. Simple and predictable.

**ATR Mode** — Dynamic thresholds that auto-scale with volatility and position size:
```
threshold = multiplier × ATR × position_qty
```

**Example — USDT-BTC on Bitget (ATR Mode):**
```text
Kill Position Mode:               ATR
KP ATR Hard Stop Multiplier:      2.2
KP ATR Trail Distance Multiplier: 1.4
KP ATR Take Profit Multiplier:    3.0
```
If BTC's current ATR is $200 and your LONG position is 0.01 BTC:
- Hard stop = 2.2 × $200 × 0.01 = **-$4.40**
- Trail distance = 1.4 × $200 × 0.01 = **$2.80** from peak uPnL
- Take profit = 3.0 × $200 × 0.01 = **+$6.00**

The ATR used is the one of the pair's own main candle period, and the same value drives the engine, the chart lines and the sidebar, so they always show the same level.

**Mode 1: Hard Stop (Kill Position Loss (USD))**

If unrealized PnL drops to or below the negative of **Kill Position Loss (USD)**, both positions close at market immediately.

**Mode 2: Trailing Stop (Enable Trailing Stop)**

Tracks the **peak uPnL** during the position. If uPnL drops more than **Trail Distance (USD)** below that peak, the kill fires.

The trail never arms before uPnL has reached at least the trail distance. This is automatic: if your activation is lower (including the default `0`), the strategy raises it to the trail distance, so the trail can never produce a loss exit. To make it arm even later, set a higher **trail activation**:
- **KP Trail Activation (USD)** — USD mode. The trail only arms once uPnL reaches this value.
- **KP ATR Trail Activation Multiplier** — ATR mode. The trail only arms once uPnL reaches this × ATR × position_qty.

**Example:** activation $5 and trail distance $3 → the earliest possible trail exit is at +$2. With activation `0` and trail distance $3, the trail arms at +$3 and the earliest exit is at $0 or better. The chart line and the sidebar tile follow the same rule.

**v1.3.15:** the trail arms only when the **current** open profit reaches the activation level, and once armed it stays armed until the position closes. On positions that stay open for hours it can no longer arm late, with the trade already in loss, and close it right away.

**Mode 3: Flat Take Profit (Kill Position Take Profit (USD))**

If unrealized PnL reaches +$X, both positions close immediately at market. No trailing required.

All three modes are independent and combinable.

> **Hedge note:** When Kill Position fires, it closes the LONG position through the normal exit path, then immediately calls the SHORT adapter to close the SHORT position as well. The entire hedge unwinds in one triggered event.

### Sidebar

```text
🔪 Kill Position    $-2.10 / -$33.0 [ATR]   ← ATR mode with dynamic threshold
🔪 Kill Position    $-2.10 / -$100            ← USD mode
🔪 Kill Position    OFF
```

**Chart:** while a position is open, the chart shows a `🔪 Kill Stop` line (with `[ATR]` in ATR mode) and a `🔪 Trail` line once the trailing kill is armed. See [Chart Lines](#-chart-lines).

### Circuit Breaker — Daily Loss Protection

Accumulates the real realized PnL of every close during the day: full and partial closes, Kill Position and Liquidation Guard closes. The daily reset at UTC midnight happens before any emergency exit of the new day is counted. If daily losses exceed **Circuit Breaker — Max Daily Loss %** of **Total Capital**, all new entries — both OrderFlow and TA, both LONG and SHORT — are blocked until UTC midnight.

**Example:**
```text
Circuit Breaker — Max Daily Loss %: 3.5
Total Capital:                       1000
```
Threshold = 3.5% of $1,000 = **-$35.00**

If the hedge kills twice in one day for a combined -$40, all entries are blocked. Exits and trailing continue normally — existing positions are still protected.

```text
🚨 Circuit Breaker    $-40.00 / -$35.0 ⛔    ← entries blocked
🚨 Circuit Breaker    $-12.00 / -$35.0        ← within limits
```

---

## 🔹 14. Liquidation Guard — Bidirectional Protection

The **Liquidation Guard** prevents total margin loss by monitoring how close your position is to its liquidation price. In hedge mode, it monitors **both Long and Short liquidation prices** independently on every tick.

**Direction-aware:**
- **Long position:** Liquidation is below entry. Guard fires if price drops too close to the floor.
- **Short position:** Liquidation is above entry. Guard fires if price rises too close to the ceiling.

When the guard fires on one side, it closes both positions — because an isolated margin loss on one side disrupts the entire hedge balance.

### Parameters

| Parameter | Default | Description |
|---|---|---|
| **Enable Liquidation Guard** | `true` | Real-time liquidation distance monitoring. Always recommended. |
| **Liquidation Buffer (%)** | `20` | Minimum allowed % distance between current price and liquidation price. Fire before exchange liquidates you. |

> **Tip:** On 10×+ leverage, consider increasing the buffer to 30–40%. The higher your leverage, the closer your liquidation price sits to your entry, and the faster price can close that gap.

### Sidebar

```text
🪢 Rekt Liq. Price    91,200.00   (18.3% away)
🛡️ Liq. Limit (%)     20%         SAFE ✓
```

---

## 🔹 15. Funding Rate Intelligence — Side-Aware 💸

*The hidden mechanic that makes hedge mode uniquely profitable — or uniquely expensive.*

### What is a Funding Rate?

Perpetual futures never expire, so exchanges use a periodic **funding rate** to anchor the contract price to spot. Every 1–8 hours, a payment flows between Long and Short holders:

- **Positive funding rate** → Longs pay Shorts. The contract is trading above spot (bullish demand). Shorts are being paid to hold.
- **Negative funding rate** → Shorts pay Longs. The contract is below spot (bearish demand). Longs are being paid to hold.

In a standard unidirectional strategy, this is simple: you're either paying or receiving. In hedge mode, **you may be simultaneously paying on one side and receiving on the other.**

### Why Side-Aware Mode is the Hedge Default

The Funding Rate Guard in Wick Magic Hedge defaults to **Side-Aware Mode: ON** in all presets. This is critical for hedge:

| Funding Rate | Long side | Short side |
|---|---|---|
| Positive (+): longs pay | ❌ Paying funding | ✅ Receiving funding |
| Negative (-): shorts pay | ✅ Receiving funding | ❌ Paying funding |

With Side-Aware OFF, a positive funding rate would block both LONG and SHORT entries — which is wrong when the SHORT side is being paid to exist. With Side-Aware ON:

- **Positive funding** → only NEW LONG entries are blocked (you pay). SHORT entries are unaffected (you receive).
- **Negative funding** → only NEW SHORT entries are blocked (you pay). LONG entries are unaffected (you receive).

The receiving side is never blocked — funding is a tailwind, not a cost. Each leg is judged on its own funding direction, and the corrective orders of Max Unhedged `rebalance` (Section 16) are never blocked by the funding guard.

### Where It Works

The guard works on all six hedge exchanges: **Bitget, Bybit, AsterDex, Binance Futures, Hyperliquid and dYdX v4**. On AsterDex, Bitget and Bybit the funding interval can differ per symbol (1h, 4h or 8h), so the strategy reads it live and annualizes each pair correctly.

### The Guard Parameters

**Enable Funding Rate Guard** — master switch.
**Max Annualized Funding Rate (%)** — threshold in annualized %. Every exchange is normalized to an annual rate for fair comparison: `rate per settlement × settlements per year × 100`. For example, a 1h settlement gives `rate × 24 × 365 × 100`, and an 8h settlement gives `rate × 3 × 365 × 100`.

**New Entries Only** — when enabled, the guard only blocks brand-new position opens (no existing position). DCA into an existing position is allowed even if funding exceeds the threshold. All funding guard settings are your own choice: switching presets never changes them.

### Sidebar

```text
💸 Funding Rate         🟢 -0.0028% / 1h    ← negative, shorts pay
🛡️ Funding Guard (LONG) ✅ CLEAR (24% APR)  ← LONG receives, never blocked
🛡️ Funding Guard (SHORT) ⚠️ BLOCKED (24%)   ← SHORT pays, new entries blocked
⏱️ Funding Interval     8h                  ← AsterDex, Bitget, Bybit: interval read live per symbol
```

### Interpreting Funding in Hedge Mode

High positive funding means the market is heavily long-biased. Your Short side earns this payment every hour. As a hedge trader, extremely positive funding is often a signal to **increase your Short exposure** — you're being paid to hedge. Conversely, deeply negative funding is a signal to weight the Long side more.

The HCM **Dynamic Ratio (Trend-Aware)** feature can automate this rationale (see Section 16).

---

## 🏦 16. HCM — Hedge Capital Management

*This is the centerpiece. No other strategy in the Gunbot ecosystem has this module.*

When you hold both LONG and SHORT simultaneously, neither side's PnL is meaningful in isolation. A LONG losing $50 while a SHORT gains $80 is a **winning cycle**. A LONG gaining $30 while a SHORT is down $80 is a **losing cycle**. HCM treats both positions as a single capital unit and manages them together.

### 💹 Combined PnL Target

Configure a profit target using either mode:

- **Profit Target (USDT)** — absolute dollar target. When LONG uPnL + SHORT uPnL ≥ $X, both positions close atomically.
- **Profit Target (% wallet)** — percentage of your wallet balance. The strategy reads your actual wallet balance from the exchange and calculates the target dynamically.

HCM closes **both sides simultaneously**: LONG via the master, SHORT via a direct call to the slave adapter. No waiting for individual exit conditions to line up. No partial closes. Clean, coordinated exit.

The USD target takes priority when both are configured. Set the one you don't want to use to `0`.

### 🛑 Combined Drawdown Stop

**Drawdown Stop (USDT)** — if the combined uPnL (LONG + SHORT) falls below `-$X`, both positions are force-closed. This prevents a poorly balanced hedge from bleeding both sides simultaneously until margin is depleted.

The sidebar shows a progress bar: how far you are from the drawdown limit, color-coding from neutral → orange (70% of the way) → red (at limit).

### ⚖️ L/S Ratio Guard

HCM computes the real-time ratio of LONG notional to SHORT notional:

```
current_ratio = long_notional / short_notional
```

**Target Ratio Enabled** turns this entire guard on or off. When disabled, new entries are never blocked by ratio — useful if you only want the Max Unhedged absolute-gap guard further down, and don't want the two systems evaluated together.

You configure a **Target Long/Short Ratio** (e.g. `2.0` = LONG exposure is 2× SHORT) and a **Ratio Tolerance** (e.g. `±0.5`). When the actual ratio drifts outside the tolerance band:

- The **over-exposed side is blocked** from new entries and DCA
- The **under-exposed side gets larger entries** — via the **Rebalance TL Multiplier**, its Trade Size is multiplied by this factor to rebalance faster

**Example with Ratio: 2.0, Tolerance: 0.5:**
- Allowed range: 1.5 to 2.5
- Ratio at 2.8 → LONG is over-exposed → LONG entries blocked, SHORT entries get 1.5× size
- Ratio at 1.2 → SHORT is over-exposed → SHORT entries blocked, LONG entries get 1.5× size

The sidebar shows the live ratio, the target, and which side (if any) is currently blocked.

### 🧠 Dynamic Ratio (Trend-Aware)

When **Dynamic Ratio (Trend-Aware)** is enabled, the target ratio shifts automatically with the active trend engine:

- **Bullish bias confirmed** → the target ratio is raised (the LONG may run larger relative to the SHORT)
- **Bearish bias confirmed** → the target ratio is lowered (the LONG side is compressed, the SHORT gets room)

This means the strategy leans into directional conviction rather than enforcing a rigid 2:1 at all times. On a strongly bullish day, the L/S guard allows a heavier long bias without triggering the block. On a confirmed bearish day, the short side is allowed more room to scale.

Works with **Institutional Trend Engine** = `confluence` (the default in all presets) or `emadual`. With `emadual`, a conflict between its two filters keeps the base ratio. Every other engine keeps the base ratio unchanged.

### ⚖️ Max Unhedged — Absolute Gap Guard

The L/S Ratio Guard above answers one question: *is the proportion between my two legs healthy?* It does not answer a second, equally important question: *how much raw dollar exposure am I actually carrying unhedged?*

These are not the same thing, and the difference matters more than it looks at first glance.

**A ratio can be perfectly healthy while the absolute gap is enormous.** If your Target Ratio is 2.0 and your LONG is $200 against a $100 SHORT, the ratio guard is happy — and so should you be, $100 of unhedged exposure is manageable. But if both legs scale up proportionally over time — LONG grows to $20,000, SHORT to $10,000 — the ratio is still a perfect 2.0. The guard sees nothing wrong. You, on the other hand, are now carrying $10,000 of one-directional exposure, which is a very different risk than the one you signed up for.

**Max Unhedged closes this gap in the design — literally.** Instead of watching the *proportion* between the two legs, it watches the *absolute dollar distance* between their notional values, measured in multiples of your Trading Limit so the guard scales naturally with your position sizing:

```
gap = |long_notional - short_notional|
max_allowed_gap = Max Unhedged (TL) × your largest configured Trading Limit
```

You choose how the strategy responds once that gap is exceeded:

| Mode | Behavior |
|---|---|
| `off` | Guard disabled entirely. No change from pre-v1.2.6 behavior. |
| `block` | New entries and DCA on the **oversized** leg are paused until the gap comes back under the limit on its own. The undersized leg keeps trading normally. Nothing is opened automatically. |
| `rebalance` | Same pause as `block`, **plus** the strategy actively opens gradual size on the **undersized** leg to bring the gap back down without waiting for market signals to line up. |

**Example — Max Unhedged (TL): 3, Trading Limit: $200 (max allowed gap: $600):**
- LONG $850, SHORT $700 → gap $150 → well within limits, both sides trade freely
- LONG $1,900, SHORT $1,100 → gap $800 → over the limit → in `block`, new LONG entries pause; in `rebalance`, the strategy also opens SHORT size to close the gap

**`block` vs `rebalance` is a philosophy choice, not a technical one.** `block` only ever reacts to what the market gives it — if no SHORT signal ever fires, the gap can stay open indefinitely, but every entry the strategy makes is still signal-driven. `rebalance` guarantees the gap gets closed, but to guarantee that, the corrective entries on the undersized leg **do not wait for a favorable signal** — they fire purely to satisfy the gap requirement (unless you turn on the experimental **HCM Rebalance Waits For Signal** or **HCM Smart Rebalance**, below). In a strong one-directional move, that can mean opening the undersized leg at a price that looks bad in isolation. This is the deliberate trade-off of choosing a hard gap ceiling over a signal-gated one — neither choice is wrong, they optimize for different things.

**Hold Short or Long Exit if Unhedged** closes the other half of the loop. Without it, a normal exit (trailing stop, profit target, OrderFlow signal) on the *smaller* leg would fire freely — and since closing the smaller leg always widens the gap further, you could sail straight through your own limit at the exact moment you're trying to protect against it. With this enabled, that specific exit is held back if — and only if — closing it would push the gap back over your limit. It does not matter which leg is bigger; whichever leg is currently the deficient one gets this protection. Closing the **larger** leg is never restricted, since that always narrows the gap and remains your escape valve in every scenario. True emergency exits — liquidation risk, Kill Position, HCM Profit Target / Drawdown Stop / Cycle Age — always execute regardless of this setting; only the four "normal" exit paths are subject to the hold.

A built-in safety cap limits how many corrective entries `rebalance` can fire before pausing for manual review, configurable via **Max Corrections Per Cycle** — it resets automatically once the gap comes back under control, so a wide but genuinely resolving gap is never left permanently capped.

**Unhedged Correction Cooldown (sec)** sets the minimum wait between two corrective orders (default `90`). It is one shared clock for both legs, measured in real time and independent of your candle period, so `rebalance` never fires a burst of orders in a few seconds.

Corrective orders still respect your capital limits. If a correction is needed but cannot be placed (for example because the SHORT has reached its **Short Capital (USD)** limit), the tile shows `⚠️ CANNOT HEDGE` so you know the gap is waiting on you.

### 🚦 HCM Rebalance Waits For Signal (Experimental)

*Rebalance without shorting the exact bottom.*

In plain `rebalance` mode the correction on the light leg opens at market as soon as the gap is too big. Right after a LONG DCA at the low, that can mean opening the SHORT right on that low. **HCM Rebalance Waits For Signal** (in the *Experimental & Logging* tab, off by default) makes the correction wait for the same conditions as a normal entry of that leg:

* the OrderFlow signal of that side, with **tape and trap confirmation** (or the Heikin Ashi candle in Classic TA);
* **Smart S/R Bias** and the **Confluence Entry Gate**, if you have them on.

The SHORT is **never reopened below its last SHORT order**. While the correction waits, the heavy side stays blocked as usual. Requires Max Unhedged Mode = `rebalance`.

### 🧠 HCM Smart Rebalance (Experimental)

*Let the light leg catch up with its own entries, not with market orders.*

**HCM Smart Rebalance** (in the *Experimental & Logging* tab, off by default) changes how `rebalance` closes the gap:

* The light leg rebalances with **its own normal entries**, made bigger by the **Rebalance TL Multiplier**, instead of corrective market orders.
* When a leg closes **on its own exit** (for example a SHORT that just took profit at the end of a move), it is **not reopened right away** just to cover the gap. It comes back with its next natural entry, made bigger by the Rebalance TL Multiplier.
* A market correction is kept only as a **safety net for very large gaps**, and it also waits for the entry signal.

**After an emergency SHORT close** (Liquidation Guard, Kill Position, HCM close-all), the smart behavior is paused: Max Unhedged goes back to the normal correction until the SHORT re-enters, still waiting for the signal if **HCM Rebalance Waits For Signal** is on. A SHORT closed by its own normal exit keeps the smart behavior.

Requires Max Unhedged Mode = `rebalance`. Combine it with **HCM Rebalance Waits For Signal** for the calmest behavior.

> ⚠️ Both features are experimental. With them on, the gap can stay open longer, because the light leg waits for a real entry instead of opening at any price. Keep **Max Unhedged (TL)** and your capital limits set with that in mind.

**Choosing a configuration for your situation:**

- **"I just want a hard ceiling on directional risk, nothing automatic."** → `block`, with a generous TL multiple (4–6× your Trading Limit) so it only engages on genuine extremes rather than normal DCA breathing room. Leave Hold Exit **on** so exits can't blow through the ceiling you just set.
- **"I want the book to stay close to neutral at all times, and I accept the entry-quality trade-off."** → `rebalance`, with a tighter TL multiple (2–3×). This is the closer-to-market-maker posture — understand that it will sometimes open the undersized leg into a move that hasn't shown any exhaustion yet.
- **"I only care about the absolute gap, the proportional ratio doesn't matter to me."** → Turn **Target Ratio Enabled** off, keep Max Unhedged in whichever mode you prefer. The two guards are fully independent — disabling one doesn't touch the other.
- **"My two legs run on very different Trading Limits (asymmetric capital across wallets)."** → The gap threshold always uses your *larger* configured Trading Limit as the unit, so you don't need to do this math yourself — just pick the TL multiple that matches how much absolute drift you're willing to tolerate in dollar terms.

### 🛡️ Trend-Aware Core Hedge

*A hedge that leans in when your LONG is hurting, and keeps the extra protection while the trend agrees.*

Max Unhedged `rebalance` aims to keep the two legs close to each other. **Trend-Aware Core Hedge** goes one step further: when the LONG is in **confirmed drawdown**, the rebalance engine is allowed to grow the SHORT **beyond parity**, as extra protection for the losing LONG. It reuses the same correction orders, cooldown and cap as Max Unhedged — only the target moves.

**How the protection works:**
- The extra part of the SHORT (the **core**) is **not closed by the normal profit target** while your higher-timeframe trend still confirms bearish.
- The regular scalp portion of the SHORT keeps closing on profit as usual.
- The moment the trend stops confirming bearish, the protection is released on its own and the core becomes a normal SHORT again.
- Emergency exits (liquidation risk, Kill Position, HCM target, drawdown or cycle age) always close the **full** SHORT, core included.

**Requirements:** **Max Unhedged Mode** = `rebalance` and **Institutional Trend** enabled. Without them the feature does nothing. Off by default.

| Setting | Default | Description |
|---|---|---|
| **Trend-Aware Core Hedge** | `off` | Master switch. |
| **Core Hedge Start Drawdown (LONG ROE %)** | `5` | LONG loss (as a positive number, `5` = -5% ROE) at which the SHORT target starts moving beyond parity. |
| **Core Hedge Max Drawdown (LONG ROE %)** | `15` | LONG loss at which the SHORT target reaches its full ceiling. Between the start and max levels, the target sits halfway to the ceiling. |
| **Core Hedge Ratio Ceiling** | `1.3` | How much larger than the LONG the SHORT may grow at maximum drawdown. `1.3` = the SHORT can reach 1.3× the LONG's notional. `1.0` disables the effect. |

**Example:** the LONG holds 1,000 USDT notional and is at -15% ROE. With the default ceiling of 1.3, the SHORT may grow to about 1,300 USDT. The extra ~300 USDT stays open while the trend is bearish, and the scalp portion keeps taking profit.

```text
🛡️ Core Hedge    inactive             ← LONG not in drawdown yet, or no core filled
🛡️ Core Hedge    escalating           ← drawdown threshold crossed, waiting for a correction to fire
🛡️ Core Hedge    0.006000 protected   ← SHORT quantity currently held as core
```

> **Tip:** the default ceiling is deliberately conservative. Raise it gradually once you have seen how it behaves on your pair.

### 🕐 Cycle Age Tracker

Once **both** LONG and SHORT are simultaneously open, HCM starts a timer. This is the "cycle" — the period during which both sides of the hedge are active.

Configure **Max Cycle Hours** to receive a sidebar warning when the cycle exceeds that age. Enable **Force Close on Max Age** to automatically close both sides and restart the cycle — preventing zombie hedge cycles that have been running for days with deteriorating PnL.

When both positions are flat, the timer resets to zero automatically.

### Sidebar — HCM Section

```text
── 🏦 HCM ──
💹 Combined uPnL         +$3.42
🎯 Target (USDT)         3.42 / $10.00 (+34%)     ← progress toward target
🛑 Drawdown Stop         3.42 / -$20.00 (0%)       ← within limits
⚖️ L/S Ratio             1.87 (target 2.00) ✅     ← within tolerance
⚖️ Unhedged              0.42 / 3.0 TL             ← gap well under the limit
🕐 Cycle Age             4.2h / 48.0h              ← both sides open for 4.2h
```

When a side is blocked:
```text
⚖️ L/S Ratio    2.71 (target 2.00) — LONG blocked        ← ratio too high
⚖️ Unhedged     3.85 / 3.0 TL (short light) ⚠️            ← gap over the limit, SHORT is the deficient side
⚖️ Unhedged     3.40 / 3.0 TL ⚠️ CANNOT HEDGE             ← over the limit and a correction could not be placed
```

With **Target Ratio Enabled** off, the ratio tile shows `OFF` instead of a misleading number — it's not being evaluated, so nothing is being blocked by it.

---

## 🔹 17. SHORT Position Management

The SHORT position is managed by the LONG master on behalf of the SHORT slave. All SHORT logic lives in the LONG store — this means SHORT state survives restarts without the SHORT pair needing its own persistent storage.

### SHORT Entry

The SHORT enters when **all** of the following conditions align:

1. **No existing SHORT position** (single SHORT at a time)
2. **Bearish signal from Institutional Trend** — the macro bias (SMA200, SuperTrend, Confluence, etc.) is bearish on the configured timeframe
3. **Entry Cooldown** has elapsed since the last SHORT entry
4. **HCM SHORT block is clear** — neither the L/S ratio guard nor Max Unhedged is blocking short entries
5. **Safety guards are clear** — Short Capital (USD), Funding Rate Guard and Open Interest Guard all allow the entry
6. In OrderFlow mode: **bearish imbalance** (below the calibrated sell threshold)
7. If **Confluence Entry Gate** is on: the **bear** Confluence Score backs the SHORT (see Section 18)

When these align, the master opens the SHORT at market for **Short Trade Size Per Entry** USD notional.

### SHORT Re-Entries (DCA)

When the SHORT position is open and price moves **against** it (price rises), the SHORT can add to the position. How it does that depends on the branch.

**OrderFlow mode — the SHORT mirrors the LONG.** In OrderFlow mode the SHORT uses exactly the same re-entry engine as the LONG, inverted:
- A re-entry needs a **bearish imbalance** past the calibrated threshold (unless **Re-Entry: Ignore OF Side** is on).
- Price must have risen at least **Re-Entry DCA Spread (%)** above the reference price, or the ATR-based distance when **Re-Entry DCA: Auto Spread** is on.
- The same trap guard and S/R zone limits apply, including **Max Re-Entries per S/R Level**.
- The SHORT never uses more margin than its **Short Capital (USD)** limit.

**Max DCA Trades does not limit the SHORT in OrderFlow mode**, exactly as it does not limit the LONG. The brakes are the S/R zone limit and the SHORT capital.

**Classic TA mode — fixed ladder.** In Classic TA mode the SHORT uses a fixed ladder: each new re-entry needs price to have risen **DCA Drop (%)** × (re-entries so far + 1) above the SHORT entry, up to **Max DCA Trades** times. The ladder never adds while the trailing stop is active.

**The ladder keeps working after bounces.** A re-entry is allowed as long as the leg is still losing against its average entry, or against its **True Cost** when below-entry partials are on, so the DCA does not freeze after a small bounce or after partials.

### Re-Entry Reference

**Re-Entry Reference** decides which price the next re-entry measures its distance from. It applies to both legs identically:

| Setting | Reference price |
|---|---|
| `auto` *(default)* | If a partial close happened this cycle, the partial close price. Otherwise the last entry. This stops the strategy from adding back into a position right after it took profit off it. |
| `last_entry` | Always the last open or DCA fill, ignoring any partial close. |

### 🚀 Scale-In — Both Legs

*DCA adds to a loser to improve your average. Scale-In adds to a winner to ride the trend.*

Off by default. With **Enable Scale-In** on, either leg can add to a position that is **already in profit**, inside a controlled window:

- Adds fire only while profit is **positive but below the trailing arm point** (Minimum Profit to Exit plus fees). Once the trail arms, the window closes and no more adds fire for the rest of that cycle.
- **Scale-In Max Adds** caps the adds per cycle, **per leg** (LONG and SHORT are counted separately). Default `3`, and `0` means unlimited, with your capital limit as the only brake. The count resets when the cycle closes.
- Each add uses one Trading Limit and still has to pass the capital, HCM unhedged, funding and Open Interest guards.
- The LONG scales in at **Scale-In Distance (LONG %)** above its last entry, the SHORT at **Scale-In Distance (SHORT %)** below its last entry (or the last partial close, if more recent). Leave either at `0` to disable that leg on its own.
- **Scale-In: Auto Distance** (both legs) replaces the fixed distances with an ATR-based distance on the timeframe you choose in **Scale-In: Auto Distance Timeframe**, scaled by **Re-Entry ATR Multiplier**. If ATR is not available yet, each leg falls back to its fixed distance.
- **Scale-In Only After Partial Close** (on by default) holds every add back until that leg has made at least one partial close in the current cycle. Switch it off to pyramid from the first profitable move.
- **Scale-In: Allow While Underwater** (both legs, off by default) also allows adds on a favorable bounce while the leg is still net underwater overall, for example after adverse DCA extended it at a worse price. Scale-in and DCA trigger on opposite price moves, so they take turns rather than compete.

While price is at the trigger but the leg is not yet inside the profit window, the chart line, the `📈 Scale up` / `📉 Scale down` tile and the OF status show `waiting profit` instead of `IN ZONE`. The chart label also respects the Max Adds cap.

> ⚠️ Every add made in profit worsens your average entry, especially on the SHORT. A sharp reversal after several adds hurts proportionally more. Raise the cap carefully.

### SHORT Trailing Stop

The SHORT trailing stop works inversely to the LONG:

- **Activation:** the SHORT profit reaches **Minimum Profit to Exit (%)**, read in price or ROE terms according to **Profit Target Mode**. Round-trip trading fees are added on top, so the trail never arms before the position has covered its costs. The arm point is the same for LONG and SHORT.
- **Safety check:** The calculated stop level must be *below* the entry price before activating. At high leverage, ROE can trigger before the move is large enough to place a sensible stop — the guard prevents placing a stop that would lock in a loss.
- **Tracking:** As price falls (profitable for SHORT), the trailing stop level *follows price down* — it can only decrease, never increase.
- **Trigger:** If price bounces back above the stop level, the SHORT closes at market.
- **Reset (v1.3.15):** if price crosses back above the SHORT entry while the trail is armed, the trail resets, exactly like the LONG does below its entry. It re-arms cleanly once the SHORT is back in profit, so a trail that can never close in profit no longer stays "active" on the chart and sidebar, and no longer pauses scale-ins.
- **True Cost:** with below-entry partials on, the trail arms and resets against the leg's True Cost instead of the exchange entry (both legs).

The trail distance adapts to volatility, using the same Elastic Trailing system as the LONG, and always stays between **Min Dynamic Trail (%)** and **Max Dynamic Trail (%)**.

**Trailing Exit Min Profit (%)** — OrderFlow-driven trailing exits deliberately skip the full profit target, so a sharp reversal is not left waiting for it. By default they only need a small fee-covering minimum. Set this above `0` to require a bigger move from your average entry before a trailing exit may fire, on both legs.

### SHORT Gain Close

If the SHORT reaches **Target ROE (%)** *without* triggering the trailing stop first (e.g., the move was sudden and the minimum profit threshold was never hit), a direct `GAIN` close fires. Like the LONG, it waits for Heikin Ashi candle confirmation (see **Require HA Color Flip to Exit**), with a built-in failsafe so it never waits indefinitely.

If a Trend-Aware Core Hedge is active (Section 16), the GAIN close takes profit on the scalp portion only and keeps the protected core open.

### SHORT Partial Closes

With **Enable Partial Close** on, the SHORT can take partial profit exactly like the LONG. The sidebar shows the next level in the **Next Partial Close (SHORT)** tile, or `Full Close (<BE)` when the SHORT is below break-even and only a full close is possible.

**Allow Partial Close Below Entry** works on both legs. When it is on, a partial close may happen while the position as a whole is still underwater, as long as the specific fill being closed is individually profitable (a SHORT lot bought back below the price it was sold at). The exchange reports these partial closes as realized losses; this is normal.

**SHORT partial parity (v1.3.15).** The SHORT partial close now behaves exactly like the LONG:
- In OrderFlow mode it uses the same partial logic and the same per-fill slices as the LONG.
- In Classic TA mode it waits for a **closed green** Heikin Ashi candle, the mirror of the LONG's red candle.
- **Partial Close Min ROE (%)** is checked on the slice being sold (when below-entry partials are on) and always at the **real exit price**, so a partial whose target sits just above the entry is no longer silently skipped.
- Partials also work between the exchange entry and the True Cost.
- With a small Trade Size (equal or close to the exchange minimum), the partial sells the smallest amount that meets the minimum instead of getting stuck a few cents under it.

While a partial target is reached but the strategy waits for the Heikin Ashi candle to turn, the `🌊 Partial SELL` tile shows `⏳ waiting HA red` (LONG) or `⏳ waiting HA green` (SHORT) instead of `READY`.

### 📏 Partial Close Auto Distance (Experimental)

DCA and Scale-In already space themselves with the market, but the partial close target is a fixed %, so on wide DCA steps a partial can close almost on top of the entry it sells.

With **Partial Close: Auto Distance** on (in the *Experimental & Logging* tab, off by default), the partial close target **follows volatility** with the same settings as the DCA Auto Spread (**Re-Entry DCA: Auto Spread Timeframe** and **Re-Entry ATR Multiplier**), so each partial sits at a consistent distance from the entry it closes:

- It is **never closer than Minimum Profit to Exit**, and exchange fees are always added on top.
- It works on **both legs**, in every partial close mode.
- The **Next Partial Close** tooltip (LONG and SHORT) shows the distance actually in use and where it comes from.
- Requires **Enable Partial Close**.

### 🧾 True Cost Basis — Per Leg

After a below-entry partial close, the exchange's average entry price no longer tells you what the remaining position really cost you. Wick Magic Hedge keeps a **True Cost** price for each leg, which is the real cost of what is still open.

**What it drives (v1.3.15).** When a True Cost is tracked, each leg is managed against it, not against the exchange average:
- the **Target Exit** (full close), its chart line and its sidebar tile;
- the **trailing stop**, which only arms once the leg is really in profit against its True Cost;
- **re-entries and the DCA ladder**, which keep recycling lots after partials and bounces;
- the **Full Close active** reference on the SHORT tile.

**How it is kept.**
- It lives in the **pair state** and is **never written to `config.js`** (every config write used to restart the Gunbot core).
- On a **first entry** it starts from the **exchange entry price**, so a stale value from an older cycle can never leak in. When the position grows, the new size is added at market price.
- Right after a partial, a stale position update from the exchange is ignored, so the True Cost stays exactly where the partial left it. It also survives Gunbot's own state reverts and restarts.

You can see it live:
- **🧾 True Cost (LONG)** and **🧾 True Cost (SHORT)** tiles in each leg's block, with the difference from the exchange entry in %.
- **💵 True uPnL (LONG)** and **💵 True uPnL (SHORT)** tiles, with the profit or loss and ROE measured against the True Cost.
- Dashed **🧾 TCB LONG** and **🧾 TCB SHORT** lines on the LONG chart, and the **🧾 TCB SHORT** line on the SHORT pair's chart too.

The tiles and lines only appear when the True Cost differs from the exchange entry by 0.05% or more.

**Manual recovery override:** **True Cost Basis LONG (auto)** and **True Cost Basis SHORT (auto)** in the editor are only for emergencies. Leave them at `0`. Set one only if the pair state was lost in the middle of a cycle (both are set on the LONG pair). A value more than 15% away from the current entry is ignored, and it is used for one cycle only. Never copy it to other pairs.

### Stop After Full Close

**Stop After Full Close** applies to both legs. After a leg closes completely, it does not open a new position until you switch the setting off again.

### Close Pending Guard

Bitget and Bybit websocket data can lag 30–60 seconds when confirming a position closure. Without protection, the trailing stop could re-activate on the next tick using stale position data. The close pending guard blocks re-activation for a short window after a close is sent, then clears automatically when the exchange confirms the position is flat.

### Restart & Desync Safety

- **No adds on the restart candle.** Right after a restart the order history may still be incomplete, so no DCA, rebuy or Scale-In is placed on that candle, on either leg. New entries without a position are not affected.
- **No entry on top of an invisible fill.** If Gunbot stops receiving fills or candles (for example a dropped WebSocket), the strategy will not enter again on top of a filled order it cannot see yet, and it pauses entries while candles are frozen.
- **Rejected orders are detected** on Hyperliquid (both legs, both wallets), Bitget and Binance Futures, so a rejected order is never recorded as a fill.
- **Settings isolation.** If Gunbot's core hands a pair the settings of a neighbour pair, the strategy rebuilds the right settings from `config.js` before trading.

### What You See on the SHORT Chart

The SHORT pair shows its own sidebar (position, ROE, uPnL, trail stop, target exit price, liq price, funding, wallet), plus:
- **S/R lines** copied from the LONG master's computed levels
- **Trail stop line** drawn as a chart line when active
- **🧾 TCB SHORT** line when the SHORT's True Cost differs from its exchange entry
- The same Futures line layout as the LONG, with white label text on every line
- All LONG-specific lines (entry zones, DCA targets, OF status) are **hidden** on the SHORT chart

---

## 🔹 18. Institutional Trend Mode

*Let macro structure decide your direction. Then let OrderFlow decide your entry.*

When **Position Direction** is set to `auto` (Recommended / Default), the bot decides each tick whether to go Long or Short. **⭐ Enable Institutional Trend** replaces the default SuperTrend direction with a choice of five well-established macro bias methods.

> **Architecture:** Institutional Trend is a **direction selector only**. It answers: *should we be Long or Short right now?* Once direction is set, the full OrderFlow pipeline still validates the entry. Direction and entry are separate layers — they never interfere.

### The Five Engines (Institutional Trend Engine)

**`sma200`**
Price above the 200-period SMA → LONG. Price below → SHORT. Clean, classic macro filter.

**`supertrend`**
Direction from SuperTrend on the selected timeframe (**SuperTrend Period**, **SuperTrend Multiplier**). More responsive than SMA200 on fast-moving pairs.

**`smacross`**
SMA100 vs SMA200 crossover. SMA100 > SMA200 → LONG. Inherently slower than price-vs-SMA — fewer direction flips, reduced noise on ranging pairs.

**`emadual`**
Dual-filter: EMA33 daily AND EMA200 long timeframe must agree. When they disagree, SuperTrend acts as tiebreaker. The EMA33 daily reacts faster to macro reversals than a standard SMA200; the EMA200 long TF adds medium-term structural confirmation.

**`confluence`** *(hedge recommended — default in all presets)*
Instead of relying on a single indicator to determine direction, `confluence` evaluates multiple technical confirmations simultaneously — moving averages, momentum, directional strength, and higher timeframe bias — and only commits to LONG or SHORT when enough of them agree.

**Why it's the default for hedge:** Single-indicator modes like `sma200` or `supertrend` can whipsaw when price oscillates around the reference level. Confluence requires broad agreement before flipping direction, which means fewer false side changes and more stable positioning in choppy markets. Direction is also **sticky**: if the market enters a no-man's-land where neither side has enough confirmations, the bot holds its last committed direction instead of flipping randomly.

Combined with **Dynamic Ratio (Trend-Aware)** in HCM, the same score also influences the L/S exposure ratio — high bull confidence allows the LONG side to run proportionally larger, high bear confidence compresses it.

**New sidebar tiles when `confluence` is active:** Bull Score, Bear Score, Grade (A+ to C), and HTF Bias — so you always see what the engine is thinking.

⚙️ All parameters have sensible defaults. Advanced users can tune the minimum confidence threshold and EMA periods in the Trend & Direction settings section.

### Timeframe Selection

| Value | Description |
|---|---|
| `period` | Main candle period (e.g. 5m) |
| `long` | Long timeframe (e.g. 4h) |
| `daily` | Daily candles |

For most hedge use cases, `long` with Confluence provides stable directional control while 5m entries stay reactive.

### Confluence Parameters

| GUI Label | Default | Description |
|---|---|---|
| **Confluence Min Score** | `5` | Minimum confidence level required to commit to a direction. Higher = fewer direction flips, more selective. Range: 2–9. |
| **Confluence: Use VWMA** | `true` | Enable an additional volume-weighted component in the scoring. |
| **Confluence: HTF Weight** | `1.5` | How much the higher-timeframe bias dominates the score. Higher = HTF has more say. |
| **Confluence: Fast EMA** | `9` | Fast EMA period. |
| **Confluence: Slow EMA** | `21` | Slow EMA period. |
| **Confluence: Trend EMA** | `55` | Macro EMA period. |

### 🧭 Confluence Entry Gate (Experimental)

Institutional Trend is a direction selector, not an entry gate. In hedge mode that means a leg can still open right after a bounce (a SHORT) or a rejection (a LONG), at the moment the trend read has gone neutral. **Confluence Entry Gate** (in the *Experimental & Logging* tab, off by default) closes that gap, **per leg**:

* The **LONG** only opens a fresh position when the **bull** Confluence Score is at least **Confluence Min Score** and above the bear score.
* The **SHORT** only opens a fresh position when the **bear** score is at least Confluence Min Score and above the bull score.
* Rebuys and DCA are not affected.
* It uses the Confluence settings above (EMAs, VWMA, HTF Weight, Min Score), and works with any Institutional Trend engine.
* Result: fewer entries, higher quality.

```text
🧭 Confluence gate    OK (6.5/2.0)       ← own side has enough score and leads (bull/bear)
🧭 Confluence gate    BLOCK (3.0/2.5)    ← not enough conviction, fresh entry held back
🧭 Confluence gate    warming            ← not enough candles yet
```

---

## 🔹 19. Margin & Compound Profits

### Native Exchange Telemetry

Wick Magic Hedge reads live account data from every supported hedge exchange (Bitget, Bybit, AsterDex, Binance Futures, Hyperliquid and dYdX v4). It knows your exact **Account Margin Usage**, **Unrealized PnL**, and **accumulated funding fees** for both LONG and SHORT positions directly from the exchange adapters. What you see in the sidebar is your true net profitability — not guessed math.

### Compound Profits

Trade Size adjusts automatically based on cumulative realized PnL. Every time a full cycle closes, the bot calculates the net PnL and adds it to a running offset: the total profit or loss of your completed cycles.

**Since v1.3.16 the Trade Size grows in proportion to that profit versus your Total Capital.** If your completed cycles made +5% of your Total Capital, every order of the next cycle (entry, re-entry and DCA) is 5% bigger. If they lost 5%, every order is 5% smaller.

- **Winning cycles:** every order of the next cycle is slightly larger, in line with your real return.
- **Losing cycles:** every order shrinks the same way to protect capital.

**Why it changed:** before, the full offset was added to *every* order of the cycle, DCA included, so a few winning cycles plus several DCAs could use far more capital than the profit actually made. Existing offsets keep working with the new rule. Set **Total Capital** to your real budget, since compound now measures your return against it.

(Hard floor at 25% of base size to prevent infinite shrinking.)

**Compound Profits** (OrderFlow mode) and **Compound Profits (Classic TA)** are separate controls. Only one can be active at a time — the strategy auto-selects based on whether **Enable Orderflow Mode** is ON or OFF.

**What changed in v1.3.15**
- The compound offset is kept in the **pair state**, not written to `config.js`. Every config write restarted the Gunbot core, which is now gone.
- **SHORT cycles** are counted correctly (open minus close), and only the fills of the right leg are used.
- The offset is only seeded while a position is open, never right after a close.
- **Switching Compound Profits off resets it.** Turn it back on to start again from your base Trade Size.

### 🔥 Win Streak Trading Limit (Experimental)

*Size up while a leg is winning. Back to base the moment it stops.*

**Win Streak Trading Limit (%)** (in the *Experimental & Logging* tab, `0` = off) raises the **next entry** after every cycle closed in profit:

- Each winning cycle adds this % of the Trading Limit to the next entry. Example with Trade Size 10 and 50%: 10 → 15 → 20 → 25...
- The **first DCA** of a cycle or a **losing close** (Kill Position, Liquidation Guard, stop) sends it back to the base size. After a DCA it can step up again on the next profitable close.
- Only the **entry** grows. DCA, re-buys and Max Unhedged corrections keep their normal size.
- The **LONG and SHORT legs keep their own streak**.
- There is no separate maximum: **Total Capital** and **Short Capital** cap the exposure.
- When it is on, it **replaces Compound Profits** for the LONG entry size.
- Preserved when you switch presets.

```text
🔥 Win Streak            3 → TL 25.00 USDT     ← LONG: 3 winning cycles, next entry 25
🔥 Win Streak (SHORT)    0 → TL 10.00 USDT     ← SHORT: back to base
```

### Min Notional (USD) — Compound Guard

**Min Notional (USD) — Compound Guard** protects you from orders that are too small for the exchange:
- **With Compound Profits on**, an entry that the compound floor would push below the minimum is **sized up to Min Notional** instead of blocked. A losing streak can therefore never leave one leg unable to open while the other is uncovered.
- **It is also the minimum for closes and partials, and the dust threshold** (positions well below it are treated as dust and get one clean close attempt).
- A **full close is never blocked** by the exchange minimum. The minimum only applies to opening and to partials.

Set it to the exchange minimum for your pair. `0` disables it.

### Exchange Notes

- **Hedge Exchange** is filled from the pair's Gunbot exchange when it is missing.
- **AsterDex:** partial closes work correctly with AsterDex's own order format, and with Multi-Assets mode on, coins that are also collateral assets (SOL, ETH, BTC...) are no longer blocked by the capital guard.
- **Bybit:** order ids from the v5 API are read correctly.
- **Fees** come from a single source, your exchange configuration in Gunbot.

---

## 🔹 20. Dump & Pump Protection & Elastic Exits

In hedge mode, adverse moves affect one side of the position. The protection logic fires for the side being threatened:

**Dump & Pump Protection** (for LONG): during a confirmed bearish orderbook move, the profit floor is temporarily lowered (e.g. to 0.4%), allowing rapid-fire partial exits before the dump deepens. Symmetrically, **pump protection** applies to SHORT: a confirmed bullish move triggers faster partials to reduce SHORT exposure.

> ⚠️ Hard rule: the position must still be **in profit** (price on the correct side of Break Even) before any exit fires — unless **Allow Partial Close Below Entry** is enabled, on either leg (see Section 17).

**Elastic Trailing:** Dynamically widens the trailing stop during high volatility (so you don't get wicked out) and tightens it when the market slows down (to lock in gains). Applies to both the LONG and the SHORT exits.

---

## 🔹 21. Auto-ATR DCA (Dynamic DCA Spread)

Instead of guessing fixed percentage drops for DCA (**Re-Entry DCA Spread (%)**), Wick Magic Hedge can look at the **Average True Range (ATR)**.

- High volatility? DCA spread widens automatically to catch deeper wicks.
- Low volatility? Spread tightens to keep accumulating in a tight range.

In OrderFlow mode, this is the distance both legs use for re-entries: the LONG measures it below its reference price, the SHORT above. In Classic TA mode the fixed DCA ladder is used instead (see Section 17).

Enable via **Re-Entry DCA: Auto Spread**, and widen or tighten the result with **Re-Entry ATR Multiplier**. Map it to the `long` timeframe to ensure your DCA net is cast at realistic volatility extremes for the pair's 4h structure.

---

## 🔹 22. Hedge Presets

Wick Magic Hedge ships with **9 ready-to-trade presets**: **5 hedge profiles**, **2 HMB variants**, **2 single-direction profiles**, plus a full manual mode. Every profile auto-configures timeframes, profit targets, trailing behavior, session gating, filters, and internal tuning — while always preserving your personal settings. These are **never overwritten** by a preset switch:

- **Capital and sizing:** Total Capital, Short Capital (USD), Trade Size Per Entry, Short Trade Size Per Entry, Leverage, Min Notional, Compound Profits, Win Streak Trading Limit
- **Direction and timing:** Position Direction, Entry Cooldown, Institutional Trend Engine and Timeframe
- **Your filters:** ATR Strength Classifier, ROC Momentum Filter (including Auto-Override), Volatility Percentile Gate, Institutional Absorption
- **Your risk settings:** Profit Target Mode, Kill Position (on/off, trailing, USD thresholds, mode, ATR multipliers and trail activation), Circuit Breaker, the S/R Direction Exit loss mode, max loss and max position, and the whole Funding Rate Guard (on/off, Side-Aware Mode, New Entries Only, max rate)
- **Your hedge setup:** Hedge Exchange, partner pair or exchange, and all HCM parameters (the HMB presets only switch Dynamic Ratio on)

Because these are yours, a preset never switches them on or off for you. For hedge mode we recommend the `confluence` trend engine, and ATR Strength Classifier and ROC Momentum Filter ON.

> **All hedge presets share these base defaults:**
> - **Enable Liquidation Guard:** ON (20% buffer)
> - **Confluence: Use VWMA:** ON
> - **Re-Entry DCA: Auto Spread:** ON, on the `long` timeframe (ATR-based re-entry spacing)
> - **S/R Direction Exit:** OFF (timeframe `long`), **Scale-In:** OFF

### How Presets Work

Select a **Strategy Preset** from the dropdown. The engine applies it once, then locks — any manual change you make afterward is yours and won't be overwritten unless you switch to a different preset. Switching mid-run is fully supported.

---

### Hedge Profiles

### `hedge_scalp`

Fast entries on a 5-minute candle with 4-hour confluence context. The 24/7 workhorse — no session gating, no weekend restriction.

- Institution Hours: **OFF** — runs 24/7 with no time-based restriction
- Confluence Min Score: **5**
- Gain: **1.2%**, Min Profit: **0.9%**
- Trailing: 0.5% base, 0.3%–2% elastic range
- Re-entries: ATR-based spacing (0.5% fallback), up to **2** re-entries per S/R level
- Partial closes: **OFF**

---

### `hedge_scalp_fast`

Same 5-minute candle, tighter targets, more re-entries per zone. Designed for short holds and faster turnover.

- Institution Hours: **OFF** — 24/7, no weekend restriction
- Confluence Min Score: **5**
- Gain: **0.5%**, Min Profit: **0.4%**, Partial Close Min: **0.3%**
- Trailing: **0.4%** base, 0.15%–1% elastic range
- Re-entries: ATR-based spacing (0.35% fallback), up to **3** re-entries per S/R level
- S/R Proximity: **1.0%** (same as Scalp)
- Partial closes: **ON**

---

### `hedge_scalp_aggressive`

Identical to `hedge_scalp` in every parameter — same candle, same targets, same trailing, same re-entries — except **Entry Filter Profile** is set to `rapid` instead of `strict`. Position size, capital, leverage, and cooldown are all unchanged. This preset exists purely to trade `hedge_scalp` with a higher entry frequency by relaxing the context filters on new entries. See [Section 31 — Entry Filter Profile](#-31-entry-filter-profile--configuring-entry-aggressiveness) for exactly what changes and the risk trade-off.

---

### `hedge_institutional`

Higher-conviction entries on a 15-minute candle with 4-hour context. Session-gated.

- Institution Hours: **ON, scout mode** outside 7–21 UTC — entries need extra conviction outside the session
- Weekend Mode: **weekends-only** (weekdays at full power, scout rules on weekends)
- Confluence Min Score: **6**
- Wider re-entry spacing (ATR-based, 0.8% fallback), wider trailing (0.75% base, 0.4%–3% range), higher gain target (1.8%)
- Partial closes: **ON**
- Dump/Pump protection: **ON**

---

### `hedge_institutional_fast`

Same 15-minute candle as Institutional, tighter targets.

- Institution Hours: **ON, scout mode** outside 7–21 UTC
- Weekend Mode: **weekends-only**
- Confluence Min Score: **6**
- Gain: **1.4%**, Trailing: 0.5% base, 0.3%–2% range
- Re-entries: ATR-based spacing (0.5% fallback), up to **2** re-entries per S/R level
- Partial closes: **ON**
- Dump/Pump protection: **ON**

---

### HMB Variants

HMB variants are identical to their base profiles but with **Dynamic Ratio (Trend-Aware)** active. This lets the HCM ratio guard shift automatically with market direction — a bullish bias lets the LONG run heavier, a bearish bias compresses it.

Use HMB presets when you want the strategy to lean directionally in addition to hedging. Requires HCM parameters to be configured (at minimum: **Target Long/Short Ratio** and **Ratio Tolerance**).

> **All HMB presets:** Dynamic Ratio (Trend-Aware) = ON. All other parameters identical to the base preset.

### `hedge_scalp_hmb`

Clone of `hedge_scalp` with Dynamic Ratio (Trend-Aware) enabled.

### `hedge_scalp_fast_hmb`

Clone of `hedge_scalp_fast` with Dynamic Ratio (Trend-Aware) enabled.

---

### Single-Direction Profiles

For when you want the OrderFlow engine with **one position at a time**, for example on Kraken Futures, which has no hedge support. These profiles use the full OrderFlow engine but manage a single position. HCM, SHORT slave coordination, and Short Trade Size Per Entry are not used.

> Binance Futures (since v1.1.7) and dYdX v4 (since v1.3) run full hedge mode, so they no longer need these profiles. See [Section 27](#-27-multi-exchange-hedge-setups--binance-futures-hyperliquid--dydx-v4).

### `orderflow_scalp_fast`

5-minute candle, 1-hour context. SuperTrend direction engine. Tight targets for short holds.

- PERIOD: 5m, PERIOD_LONG: 60 (1h)
- Gain: 0.9%, Min Profit: 0.6%, Trailing: 0.35% base, 0.20%–1.5%
- Suggested Institutional Trend Engine: **supertrend**
- Institution Hours: OFF

### `orderflow_institutional_fast`

15-minute candle, 1-hour context. SMA200 direction engine.

- PERIOD: 15m, PERIOD_LONG: 60 (1h)
- Gain: 1.4%, Min Profit: 0.8%, Trailing: 0.5% base, 0.30%–2.0%
- Suggested Institutional Trend Engine: **sma200**
- Institution Hours: ON, scout mode
- Partial closes: ON, Dump protection: ON

---

### Manual Mode

### `customized`

Full manual control. All parameters are user-defined. The engine only fills missing keys and normalizes types but never overwrites your settings.

---

### Preset Comparison Table

| Setting | Scalp | Scalp Aggressive | Scalp Fast | Institutional | Inst. Fast |
|---|---|---|---|---|---|
| **Candle Period** | 5m | 5m | 5m | 15m | 15m |
| **Long TF** | 4h | 4h | 4h | 4h | 4h |
| **Target ROE (%)** | 1.2 | 1.2 | 0.5 | 1.8 | 1.4 |
| **Min Profit to Exit (%)** | 0.9 | 0.9 | 0.4 | 1.2 | 0.8 |
| **Partial Close Min ROE (%)** | 0.7 | 0.7 | 0.3 | 0.8 | 0.6 |
| **Trailing (%)** | 0.5 | 0.5 | 0.4 | 0.75 | 0.5 |
| **Min Dynamic Trail (%)** | 0.3 | 0.3 | 0.15 | 0.4 | 0.3 |
| **Max Dynamic Trail (%)** | 2.0 | 2.0 | 1.0 | 3.0 | 2.0 |
| **Re-Entry Auto Spread (ATR)** | ON | ON | ON | ON | ON |
| **Re-Entry DCA Spread (%)** *(fallback)* | 0.5 | 0.5 | 0.35 | 0.8 | 0.5 |
| **Max Re-Entries per S/R Level** | 2 | 2 | 3 | 2 | 2 |
| **Entry Filter Profile** | strict | rapid | strict | strict | strict |
| **Institution Hours** | OFF | OFF | OFF | ON (scout) | ON (scout) |
| **Weekend Mode** | full | full | full | weekends-only | weekends-only |
| **Confluence Min Score** | 5 | 5 | 5 | 6 | 6 |
| **Dump/Pump Protection** | OFF | OFF | OFF | ON | ON |
| **Enable Partial Close** | OFF | OFF | ON | ON | ON |
| **S/R Proximity (%)** | 1.0 | 1.0 | 1.0 | 0.8 | 0.8 |
| **Dynamic Ratio (HCM)** | OFF | OFF | OFF | OFF | OFF |

In `hedge_scalp_aggressive`, the `rapid` Entry Filter Profile bypasses Institution Hours, ATR Strength, ROC Momentum, Institutional Absorption and S/R proximity on new entries, even if you have them switched on.

> **HMB variants** (`hedge_scalp_hmb`, `hedge_scalp_fast_hmb`): identical to Scalp and Scalp Fast respectively, with **Dynamic Ratio = ON**.

**How to read this table:**
- **Scalp vs Institutional**: Institutional uses 15m candles, session-gated Institution Hours, wider targets and wider re-entry spacing.
- **Standard vs Fast**: Fast variants use tighter profit targets for shorter hold times. Scalp Fast allows 3 re-entries per S/R level vs 2 for standard Scalp.
- **Aggressive**: same numbers as Scalp, with the context filters relaxed for more entries.
- **HMB variants**: same parameters as the base, adds HCM ratio auto-scaling with market bias.
- **Re-entries**: in OrderFlow mode both legs re-enter through the same engine, limited by **Max Re-Entries per S/R Level** and your capital (see Section 17). The Classic TA DCA ladder is not used by these presets.
- **orderflow_scalp/institutional_fast**: single-direction mode, SuperTrend/SMA200 direction — no HCM, no SHORT management.

## 🔹 23. Editor Settings Reference

Below are all configurable parameters organized by GUI section. **GUI labels** shown — these are the exact names you see in the Gunbot editor. Defaults are the editor defaults; a preset may change some of them (see Section 22).

### Preset Configuration

| Parameter | Default | Description |
|---|---|---|
| **Strategy Preset** | `hedge_scalp` | Choose a preset: `hedge_scalp`, `hedge_scalp_fast`, `hedge_scalp_aggressive`, `hedge_institutional`, `hedge_institutional_fast`, `hedge_scalp_hmb`, `hedge_scalp_fast_hmb`, `orderflow_scalp_fast`, `orderflow_institutional_fast`, or `customized`. See Section 22 for the full comparison. |
| **Hedge Exchange** | `bitget` | The exchange running hedge mode: `bitget`, `bybit`, `asterfutures`, `binancefutures`, `hyperliquid` or `dydx4`. Filled from the pair's exchange when missing. Preserved across presets. See Section 27 for Binance Futures, Hyperliquid and dYdX v4. |
| **Hedge Partner Pair (Binance Futures cross-quote only)** | *(empty)* | Binance Futures only. On the LONG pair, the exact name of the pair that holds the SHORT side (e.g. `USDC-DOGE` for a `USDT-DOGE` LONG). Leave empty on every other exchange. |
| **Hedge Partner Exchange (Hyperliquid / dYdX v4 multi-instance only)** | *(empty)* | Hyperliquid and dYdX v4 only. On the LONG pair, the key of your second connection of the same exchange, e.g. `hyperliquid#2` or `dydx4#2`. Leave empty on every other exchange. |
| **Hedge Role (advanced — usually auto-managed)** | `auto` | Binance Futures cross-quote only. Leave on `auto` on both pairs; the auto-created SHORT pair gets `short` written for you. |
| **Total Capital — LONG (USD)** | `1000` | Total margin budget for the LONG side (and for both sides on single-account exchanges). Preserved across preset switches. |
| **Short Capital (USD)** | `1000` | Margin limit for the SHORT leg, on every hedge exchange. New SHORT entries, re-entries, scale-ins and Max Unhedged corrections stop once the SHORT would use more margin than this. Lets you run asymmetric capital, e.g. 5000 on the LONG and 1000 on the SHORT. On Hyperliquid and dYdX v4 multi-instance, this is the capital of your second (SHORT) wallet. Preserved across presets. |
| **Trade Size Per Entry (USD notional)** | `25` | Notional USD for each LONG entry. Preserved across presets. |
| **Min Notional (USD) — Compound Guard** | `0` | Minimum USD notional the exchange accepts for futures orders. With **Compound Profits** on, a compounded entry below it is sized up to it. It is also the minimum for closes and partials and the dust threshold; a full close is never blocked. Set to the exchange minimum for your pair (e.g. `70` for BTC/Bybit at ~$62k: minQty 0.001 × $62k). Leave at `0` to disable. Preserved across presets. See Section 19. |
| **Short Trade Size Per Entry (USD notional)** | `25` | Notional USD for each SHORT entry. Set independently for asymmetric exposure. Preserved across presets. |
| **Compound Profits** | `false` | Auto-adjust Trade Size after each completed cycle in proportion to the realized PnL versus your Total Capital, the same on entries and DCAs (OrderFlow mode). Floor at 25% of base. Turning it off resets the offset. |
| **Warmup Sampling** | `true` | Block new OrderFlow entries until enough GA calibration samples are collected (120–180). Re-entries on existing positions are never blocked. |
| **Compound Profits (Classic TA)** | `false` | Same as Compound Profits but for the Classic TA branch. |

### Essential Strategy Settings

| Parameter | Default | Description |
|---|---|---|
| **Position Direction** | `auto` | `long`, `short`, or `auto` (direction set by Institutional Trend, the recommended setting). |
| **Candle Period (min)** | `5` | Main candle timeframe in minutes: 1, 3, 5, 15, 30, 60. |
| **Candle Period (long)** | `240` | Long timeframe for trend filter and S/R: 60, 120, 240, 360, 480, 720, 1440. |
| **Candle History Length** | `400` | Candles to fetch for indicator calculations. |
| **Ignore Trades Before** | `0` | Timestamp to skip historical trading data. Set it before starting. |
| **Open Positions Enabled** | `true` | Allow or disable opening new LONG/SHORT positions and adding to them. |
| **Close Positions Enabled** | `true` | Allow or disable closing LONG/SHORT positions (full and partial). |
| **Stop After Full Close** | `false` | After a leg is fully closed, don't open a new position on it until this is set back to `false`. Applies to both legs. |
| **Entry Cooldown (candles)** | `2` | Minimum candles between any two entries (opens or re-entries), on both legs. Preserved across presets. |

### Trend & Direction

| Parameter | Default | Description |
|---|---|---|
| **⭐ Enable Institutional Trend** | `true` | Replaces SuperTrend AUTO logic with a configurable macro method. Only applies when Position Direction is `auto`. |
| **Institutional Trend Engine** | `confluence` | Macro bias method: `sma200`, `smacross`, `supertrend`, `emadual`, or `confluence` (multi-confirmation engine, recommended for hedge). Preserved across presets. |
| **Institutional Trend Timeframe** | `long` | Timeframe for the indicator: `period`, `long`, `daily`. Preserved across presets. |
| **Enable Trend Shield (Entry Gate)** | `false` | Block entries when trend signals oppose the position direction. This is an entry gate, not a direction selector. |
| **Trend Shield Engine** | `supertrend` | Engine for Trend Shield: `supertrend`, `sma200`, `confirm`. |
| **Trend Debug Logs** | `false` | Enable verbose trend diagnostics in console. |
| **SuperTrend Period** | `10` | ATR period for SuperTrend. |
| **SuperTrend Multiplier** | `3` | ATR multiplier for SuperTrend. |
| **Confluence Min Score** | `5` | Minimum score (2–9) to commit to a direction. Higher = fewer direction flips. |
| **Confluence: Use VWMA** | `true` | Add a volume-weighted component to the confluence engine. |
| **Confluence: HTF Weight** | `1.5` | How much the higher-timeframe trend influences the overall direction. Range: 0–3. |
| **Confluence: Fast EMA** | `9` | Fast moving average period. |
| **Confluence: Slow EMA** | `21` | Slow moving average period. |
| **Confluence: Trend EMA** | `55` | Macro trend moving average period. |

### Futures Safety

| Parameter | Default | Description |
|---|---|---|
| **Leverage** | `3` | Leverage multiplier. Range: 1–50. |
| **Enable Liquidation Guard** | `true` | Emergency-close both positions if price nears liquidation. |
| **Liquidation Buffer (%)** | `20` | Trigger at this % distance from liquidation price. Range: 2–50%. |
| **Keep Minimum Position** | `false` | Always keep a minimum position size after partial closes. |
| **Keep Min Value (USD notional)** | `0` | Minimum position notional to preserve. |
| **Enable Kill Position (uPnL Stop)** | `false` | Emergency exit based on unrealized PnL. Closes LONG and SHORT simultaneously when triggered. Preserved across presets, like every Kill Position setting. |
| **Enable Trailing Stop** | `false` | Tracks peak uPnL. Fires if uPnL drops more than Trail Distance below that peak. |
| **Kill Position Loss (USD)** | `100` | Hard stop threshold: close if uPnL ≤ -$X. Range: 10–1000. |
| **Trail Distance (USD)** | `50` | Trail distance from peak uPnL. Range: 5–500. |
| **Kill Position Take Profit (USD)** | `0` | Flat USD take profit. Close if uPnL ≥ +$X. 0 = disabled. Range: 0–1000. |
| **Kill Position Mode** | `USD` | `USD` = fixed thresholds. `ATR` = dynamic: multiplier × ATR × position_qty. |
| **KP ATR Hard Stop Multiplier** | `2.2` | ATR mode: hard stop = this × ATR × qty. Range: 0.5–5. |
| **KP ATR Trail Distance Multiplier** | `1.4` | ATR mode: trail distance = this × ATR × qty. Range: 0.2–4. |
| **KP ATR Take Profit Multiplier** | `0` | ATR mode: take profit = this × ATR × qty. 0 = disabled. Range: 0–6. |
| **KP Trail Activation (USD)** | `0` | USD mode: the trail only arms once uPnL reaches this value. Never lower than the trail distance (raised automatically), so trail exits are always profit-only. Range: 0–500. |
| **KP ATR Trail Activation Multiplier** | `0` | ATR mode: the trail only arms once uPnL reaches this × ATR × qty. Never lower than the trail distance (raised automatically). Range: 0–6. |
| **Circuit Breaker — Max Daily Loss %** | `0` | Daily realized PnL circuit breaker. Blocks ALL entries (LONG and SHORT) until midnight UTC when threshold is breached. 0 = disabled. Range: 0–20. |

### Smart Capital Management

| Parameter | Default | Description |
|---|---|---|
| **Enable Hard Stop** | `false` | Close a portion of the LONG position once capital usage threshold is reached. |
| **Usage Threshold (%)** | `90` | Capital usage % to trigger reduction. Options: 65–90. |
| **Hard Reduction (%)** | `20` | Portion of position to close when triggered. Options: 20–90. |

### 🏦 Hedge Capital Management

| Parameter | Default | Description |
|---|---|---|
| **Profit Target (USDT)** | `0` | Close both LONG and SHORT when combined uPnL reaches this value. 0 = disabled. Takes priority over % target. |
| **Profit Target (% wallet)** | `0` | Close both sides when combined uPnL reaches X% of wallet balance. 0 = disabled. Only used when USD target is 0. |
| **Drawdown Stop (USDT)** | `0` | Close both sides when combined uPnL falls below -$X. 0 = disabled. |
| **Target Ratio Enabled** | `true` | Turns the L/S Ratio Guard on or off. When disabled, new entries are never blocked by ratio — pairs with Max Unhedged if you only want the absolute-gap guard active. |
| **Target Long/Short Ratio** | `2.0` | Target ratio of LONG notional to SHORT notional. 2.0 = LONG is 2× SHORT. Options: 0.5–3.0. |
| **Ratio Tolerance** | `0.5` | How far the actual ratio can deviate from target before blocking entries. ±0.5 absolute. Options: 0.2–1.0. |
| **Rebalance TL Multiplier** | `1.5` | When ratio imbalance is detected, the under-exposed side uses this multiplier on its Trade Size. Options: 1.0–3.0. |
| **Dynamic Ratio (Trend-Aware)** | `false` | Adjust the target ratio with the trend engine: higher in a confirmed bullish bias, lower in a confirmed bearish bias. Works with the `confluence` and `emadual` engines. |
| **Max Cycle Hours** | `0` | Show sidebar warning when the current hedge cycle (both sides open) has run longer than this. 0 = disabled. |
| **Force Close on Max Age** | `false` | When enabled and Max Cycle Hours exceeded, force-close both sides and restart. When disabled, show warning only. |
| **Max Unhedged Mode** | `off` | `off` disables the guard. `block` pauses entries/DCA on the oversized leg once the absolute gap exceeds the limit. `rebalance` also opens gradual size on the undersized leg to close the gap. See Section 16. |
| **Max Unhedged (TL)** | `5` | Maximum allowed gap between LONG and SHORT notional, in multiples of your largest configured Trading Limit. Any number is accepted. Only used when Max Unhedged Mode is not `off`. |
| **Hold Short or Long Exit if Unhedged** | `true` | Holds back a normal exit (S/R direction exit, OrderFlow profit exit, trailing stop, GAIN) on whichever leg is currently deficient, if closing it would push the gap over your limit. Never restricts closing the larger leg. Emergency exits are always exempt. |
| **Max Corrections Per Cycle** | `10` | Safety cap on how many corrective orders Rebalance mode can fire in a single hedge cycle. Resets automatically once the gap drops back under control. Options: 5–50. |
| **Unhedged Correction Cooldown (sec)** | `90` | Minimum wait between two corrective orders, shared by both legs. Options: 30–600. |
| **Trend-Aware Core Hedge** | `false` | Lets Max Unhedged Rebalance grow the SHORT beyond parity while the LONG is in confirmed drawdown, and protects that extra SHORT from the normal profit close while the trend stays bearish. Requires Rebalance mode and Institutional Trend. See Section 16. |
| **Core Hedge Start Drawdown (LONG ROE %)** | `5` | LONG loss at which the SHORT target starts moving beyond parity. Options: 3–15. |
| **Core Hedge Max Drawdown (LONG ROE %)** | `15` | LONG loss at which the SHORT target reaches its full ceiling. Options: 10–30. |
| **Core Hedge Ratio Ceiling** | `1.3` | Maximum SHORT size versus the LONG at full drawdown. 1.0 disables the effect. Options: 1.0–2.0. |

### Orderflow Mode

| Parameter | Default | Description |
|---|---|---|
| **Enable Orderflow Mode** | `true` | Master switch for live OB imbalance and tape analysis, on both legs. |
| **Entry Filter Profile** | `strict` | How much context confirmation entries require: `strict`, `balanced`, or `rapid`. See Section 31. |
| **Signal Pair** | *(empty)* | Pair to use as OrderFlow signal source. Must be cycling in Gunbot. Leave empty to use the trading pair. |
| **Signal Exchange** | *(empty)* | Exchange to read Signal Pair data from. Leave empty for same exchange. |
| **Allow Orderflow Re-Entry** | `true` | Allow OrderFlow to add to a position (DCA) when the signal confirms. LONG: re-entry below the reference price. SHORT: re-entry above it. |
| **Re-Entry: Ignore OF Side** | `false` | Allow re-entries (DCA or scale-in, either leg) even when the OrderFlow signal doesn't match the position direction. More aggressive. |
| **Re-Entry DCA Spread (%)** | `0.5` | Required % move against the position before a re-entry is allowed, on both legs. Range: 0–3%. |
| **Re-Entry DCA: Auto Spread** | `true` | Compute the re-entry spread automatically from ATR. |
| **Re-Entry DCA: Auto Spread Timeframe** | `long` | Timeframe for ATR-based auto spread: `period`, `long`, `daily`. |
| **Re-Entry Reference** | `auto` | Price the next re-entry measures from. `auto`: the last partial close price if one happened this cycle, otherwise the last entry. `last_entry`: always the last fill. Both legs. |
| **Exit: Ignore OF Side** | `false` | Allow exits even when OrderFlow doesn't confirm the opposing signal, on both legs. |
| **Enable Scale-In** | `false` | Add to a winning position on either leg, inside the window between break-even and the trail arm point. See Section 17. |
| **Scale-In Distance (LONG %)** | `0` | LONG scale-in distance above its last entry (or last partial close). 0 disables LONG scale-in. Range: 0–3%. |
| **Scale-In Distance (SHORT %)** | `0` | SHORT scale-in distance below its last entry (or last partial close). 0 disables SHORT scale-in. Range: 0–3%. |
| **Scale-In Max Adds** | `3` | Maximum scale-in adds per cycle, per leg. 0 = unlimited. Range: 0–10. |
| **Scale-In: Allow While Underwater** | `false` | Both legs. Also allow adds on a favorable bounce while the leg is still net underwater. Max Adds still applies. |
| **Scale-In: Auto Distance** | `false` | Both legs. Compute the scale-in distance from ATR (× Re-Entry ATR Multiplier) instead of the fixed distances. Falls back to the fixed distance while ATR is not ready. |
| **Scale-In: Auto Distance Timeframe** | `long` | Timeframe of the ATR used by Auto Distance: `period`, `long`, `daily`. |
| **Scale-In Only After Partial Close** | `true` | Block scale-in adds on a leg until that leg has made at least one partial close in the current cycle. |
| **Exit: Extreme Bull Block** | `0.9` | Block LONG exit if bullish imbalance is too strong. Range: 0.5–1.0. |
| **Exit: Extreme Bear Block** | `-0.9` | Block SHORT exit if bearish imbalance is too strong. Range: -1.0 to -0.5. |
| **Iceberg Confirmation** | `false` | Only allow entry when iceberg orders are detected near best price on the correct side. |
| **PTH Tape Confirmation** | `true` | Use Public Trade History as second-layer confirmation. |
| **Institutional Absorption** | `true` | Detect institutional absorption patterns. Preserved across presets. |
| **Orderbook Depth** | `10` | Orderbook levels to scan for imbalance. Range: 1–30. |
| **Imbalance Threshold (raw)** / **Bullish Imbalance Fallback** / **Bearish Imbalance Fallback** | `0.45` / `0.45` / `-0.45` | Thresholds used only before the GA calibration is ready. |
| **Volatility Percentile Gate** | `0` | Raise thresholds when ATR exceeds this percentile. 0 = disabled. Range: 0–99. |
| **Vol Gate Lookback (candles)** | `100` | Candles for ATR percentile history. Range: 20–500. |
| **Vol Gate Threshold Multiplier** | `1.5` | When gate active, thresholds multiplied by this. Stacks with ATR Strength Classifier. Range: 1–3. |
| **Vol Gate Timeframe** | `period` | ATR timeframe for Vol Gate: `period`, `long`, `daily`. |
| **Dump/Pump Protection** | `false` | Lower profit floor during confirmed adverse pressure for faster partial exits (dumps for the LONG, pumps for the SHORT). |
| **Dump Protect Min Profit (%)** | `0.4` | Profit floor used while Dump/Pump Protection is active. Range: 0–1%. |
| **Regime ATR Delta (%)** | `0.5` | Sensitivity for detecting dump/pump regime shifts. Lower = reacts more often. Range: 0–5%. |
| **Re-Entry ATR Multiplier** | `1` | Multiplier on the ATR-based auto spread and on the Scale-In Auto Distance. Higher = wider spacing. Range: 0.1–5. |
| **Iceberg Detection (%)** | `0.005` | Minimum hidden volume ratio to flag an iceberg. |
| **Iceberg Near Price (%)** | `0.2` | How close to best price an iceberg must be to count. Range: 0–0.5%. |
| **Iceberg Min Levels** | `10` | Minimum orderbook levels with iceberg activity. Range: 1–10. |
| **Exit: Ignore All OF Conditions** | `false` | Bypass all OF exit conditions. Exits fire on profit target and trailing only. |
| **Partial Close: TA Exit Signal** | `false` | Also allow partial closes on a favorable Heikin Ashi candle, without a strong OF signal. |

### Protections

*ATR Strength Classifier and ROC Momentum Filter share one tab. They only filter fresh entries (no open position), and both are preserved across presets.*

| Parameter | Default | Description |
|---|---|---|
| **ATR Strength Classifier** | `false` | Enable ATR regime classification. Raises entry thresholds in extreme low and high volatility states (dead and rekt). |
| **ATR SMA Period** | `50` | Number of candles to use for the ATR baseline. Minimum 10. |
| **ROC Momentum Filter** | `false` | Block new LONG and SHORT entries when candle momentum is decelerating. Applies to fresh entries only — not DCA. |
| **Auto-Override on Confluence Trend** | `false` | Skip the momentum veto when the Confluence engine already backs the entry direction. Only with the `confluence` engine. |
| **ROC Candle Span** | `1` | Number of candles over which each ROC value is calculated. |
| **ROC Lookback Bars** | `3` | Number of consecutive ROC values to check for deceleration. Range: 2–6. |
| **ROC Min Magnitude %** | `0.2` | Minimum peak ROC % required for the filter to fire. Ignores micro-movements below this threshold. |

### Smart S/R Bias

| Parameter | Default | Description |
|---|---|---|
| **S/R Confluence** | `true` | Enable multi-timeframe S/R. Daily levels always included. |
| **S/R Proximity (%)** | `1` | How close price must be to an S/R level for entry. Range: 0.1–5%. |
| **S/R Confluence Zone (%)** | `1` | Max gap between timeframe pivots to merge into one zone. Range: 0.1–5%. |
| **Allow 4h-Only S/R Levels** | `false` | Accept standalone 4h levels when no daily or confluent level is near price. |
| **Enable Smart S/R Bias** | `true` | Gate direction based on nearby S/R zones. Near support → LONG only. Near resistance → SHORT only. |
| **Break Confirmation Candles** | `3` | Candles that must close past a zone to confirm a break, counted on the level's own timeframe (4h candles for a 4h level, daily for a daily level). Options: 1–10. |
| **Max Re-Entries per S/R Level** | `2` | Maximum re-entries at the same S/R level before waiting for the next zone, on both legs. 0 = unlimited. Range: 0–10. |
| **S/R Direction Exit** | `false` | Early exit when position contradicts S/R bias and imbalance has flipped. Small positions only. In hedge mode, this can close a leg early — see Section 6. |
| **Direction Exit Max Position (×)** | `2` | Max position size (× single trade margin) for Direction Exit to fire. To keep it active after DCAs: 1 + allowed DCAs + 1. Range: 1–10. Preserved across presets. |
| **Direction Exit Max Loss (%)** | `2` | Max loss tolerated for Direction Exit, measured per Loss Mode. Range: 0.5–10%. Preserved across presets. |
| **Direction Exit Loss Mode** | `price` | `price`: % of price change from entry (leverage-independent). `margin`: % of margin used, scales with leverage. Both legs. Preserved across presets. |
| **Direction Exit Timeframe** | `long` | Which S/R timeframes the exit reacts to: `all`, `long`, or `daily` (most conservative). |
| **Direction Exit Min Hold (candles)** | `10` | Minimum main-period candles in position before the exit may close it. LONG measured from its entry fill, SHORT from its last own order. 0 = off. Range: 0–20. |
| **Direction Exit Imbalance Mode** | `threshold` | `threshold`: imbalance must cross the calibrated threshold. `sign`: any opposing imbalance counts (very sensitive). |
| **Direction Exit Strict Timeframe** | `true` | With `long` or `daily`, ignore levels merged with a short-term level. |
| **Direction Exit Confluence Confirmation** | `false` | Extra confirmation before closing: the Confluence Score must also confirm the trend turned against the position. Works with any Institutional Trend engine. |

### Institution Hours (Orderflow)

| Parameter | Default | Description |
|---|---|---|
| **Enable Institution Hours** | `false` | Session gating for both LONG and SHORT entries. |
| **Dead Zone Mode** | `scout` | Off-hours behavior: `scout` (raised thresholds) or `block` (no entries). |
| **Weekend Mode** | `scout` | Weekend behavior: `scout`, `block`, `full` (normal trading), or `weekends-only` (weekdays at full power, scout rules only on weekends). |
| **Session Start (UTC hour)** | `7` | Hour when full-power trading begins. |
| **Session End (UTC hour)** | `21` | Hour when full-power trading ends. |
| **Scout: OF Threshold Multiplier** | `1.4` | Entry threshold multiplier in scout mode. Range: 1.0–2.5. |
| **Scout: PTH Delta Floor** | `0.62` | In scout mode, the minimum tape pressure required by PTH confirmation. Range: 0.5–0.95. |
| **Scout: Require Absorption** | `true` | Require institutional absorption in scout mode. |
| **Scout: Require Volume** | `true` | Require above-average volume in scout mode. |
| **Scout: Volume Multiplier** | `1.3` | Volume must be ≥ this × average in dead zone. Range: 1.0–3.0. |

### Profit Taking Settings

| Parameter | Default | Description |
|---|---|---|
| **Profit Target Mode** | `price` | How targets are read: `price` (% price change from entry) or `roe` (leveraged return on margin). Preserved across presets. |
| **Minimum Profit to Exit (%)** | `0.7` | Profit at which the trailing stop may arm, on both legs. Round-trip fees are added on top. |
| **Trailing Exit Min Profit (%)** | `0` | Minimum move from average entry before an OrderFlow trailing exit may fire. 0 = small fee-based floor. Range: 0–10%. |
| **Target ROE (%)** | `1.2` | Profit target for a full close, on both legs. Fees are added on top. |
| **Partial Close Min ROE (%)** | `0.7` | Minimum profit to allow a partial close, on both legs. Partial closes never happen at a loss (unless Allow Partial Close Below Entry is on). |
| **Require HA Color Flip to Exit** | `false` | Off: a GAIN close waits for 2 confirming Heikin Ashi candles. On: 1 candle is enough. Does not affect the trailing-stop close. |
| **Enable Partial Close** | `true` | Allow reducing position size before full exit when in profit, on both legs. |
| **Same Ratio for Closes** | `true` | Partial closes use the same size ratio as your entries. |
| **Legacy Fast Partial Close** | `true` | Use the faster, simpler partial close algorithm. |
| **Partial Close: Orderflow Gate** | `false` | Use OrderFlow imbalance as the gate for partial closes, even in Classic TA mode. |
| **Allow Partial Close Below Entry** | `false` | Allow a partial close while the position is below its average entry, if the specific fill being closed is profitable. Both legs. See Section 17. |
| **True Cost Basis LONG (auto)** / **True Cost Basis SHORT (auto)** | `0` | Manual recovery override only. The strategy tracks the True Cost in the pair state and never writes it here. Leave at `0`; set it only after losing the pair state mid-cycle (both on the LONG pair). Ignored if more than 15% away from the current entry, used for one cycle only. See Section 17. |

### Trailing Settings

| Parameter | Default | Description |
|---|---|---|
| **Trailing (%)** | `0.5` | Base trailing stop %, for both LONG and SHORT exits. |
| **Min Dynamic Trail (%)** | `0.3` | Minimum trailing distance. |
| **Max Dynamic Trail (%)** | `2` | Maximum trailing distance. |
| **Minimal Trailing** | `0.2` | Tighter trailing % for high-volatility situations. |
| **Enable Elastic Trailing** | `true` | Recalculate the trailing stop based on volatility, volume and other metrics. |
| **Detailed Trailing Logs** | `false` | Enable verbose trailing diagnostics in console. |

### Funding

| Parameter | Default | Description |
|---|---|---|
| **Enable Funding Rate Guard** | `true` | Block new entries on the side that pays funding when the annualized rate exceeds the max. Exits always continue. All six hedge exchanges. Every funding setting is preserved across presets. |
| **Max Annualized Funding Rate (%)** | `350` | Maximum annualized funding rate before entries are blocked on the paying side. Recommended range: 200–500. Preserved across presets. |
| **Side-Aware Mode** | `true` | Only block the side that PAYS funding. If you're receiving, the guard never fires. **Strongly recommended ON for hedge mode.** |
| **New Entries Only** | `true` | Only block brand-new position opens. DCA into existing positions allowed even above threshold. |

### Open Interest Guard

| Parameter | Default | Description |
|---|---|---|
| **Enable Absolute OI Guard** | `false` | Hyperliquid, AsterDex and dYdX v4, both legs. Blocks new entries (and DCA, unless New Entries Only is on) when the coin's total market-wide Open Interest notional exceeds Max OI Notional (USD). See Section 28. |
| **Max OI Notional (USD)** | `0` | Absolute OI ceiling for the guard above. 0 = disabled. |
| **Enable OI Delta Guard** | `false` | Hyperliquid, AsterDex and dYdX v4, both legs. Blocks new entries (and DCA, unless New Entries Only is on) when Open Interest has moved more than Max OI Delta (%) within the window. See Section 28. |
| **Max OI Delta (%)** | `25` | Maximum allowed Open Interest change within the delta window before blocking. |
| **OI Delta Window (minutes)** | `15` | Trailing window, in minutes, for the OI Delta Guard and the sidebar's OI Deviation tile. |
| **New Entries Only** | `false` | When on, both OI guards only block brand-new entries — DCA into an existing position is always allowed. |

### DCA & Re-Entry Settings (Classic TA)

> In **OrderFlow mode**, both legs re-enter through the OrderFlow re-entry engine (Section 17): the settings in the Orderflow Mode section above apply, together with **Max Re-Entries per S/R Level** and your capital. The Classic TA ladder below is not used, and **Max DCA Trades** does not limit either leg.
>
> In **Classic TA mode**, both legs use this fixed ladder: price must move against the position by **DCA Drop (%)** × (re-entries so far + 1) before each new re-entry.

| Parameter | Default | Description |
|---|---|---|
| **DCA Drop (%)** | `1` | Minimum adverse move from the last entry before a Classic TA re-entry. Range: 0.1–5%. |
| **DCA Zone Threshold (%)** | `0.5` | Width of the DCA zone around the target level. Range: 0–2%. |
| **DCA Aggressive Range (%)** | `3` | Extended DCA range for aggressive modes. Range: 0.5–10%. |
| **Max DCA Trades** | `3` | Maximum Classic TA re-entries per cycle. Range: 0–10. |
| **RSI DCA Max Level** | `60` | LONG: RSI must be below this for a DCA. SHORT: mirrored automatically (RSI above 100 minus this value). Range: 20–90. |
| **Force DCA Always On** | `false` | Bypass DCA cooldowns and conditions. Use with caution. |
| **DCA Freeze Threshold (%)** | `0` | After a partial close or DCA, freeze further Classic TA DCA until price has moved this % adversely. Ignored in OrderFlow mode. Range: 0–3%. |

### Limit Orders

| Parameter | Default | Description |
|---|---|---|
| **Enable Limit Orders** | `false` | Place limit orders with smart orderbook placement instead of market orders. |
| **OL Max Price Drift (%)** | `0.1` | Maximum allowed price move before cancelling and re-placing limit order. Range: 0.05–2%. |
| **OL Orderbook Depth** | `10` | Number of top orderbook levels to consider for placement. |
| **OL Time To Live (seconds)** | `15` | Max seconds a limit order stays open before re-evaluation. |
| **OL Price Offset** | `0` | Price offset from best level. Range: 0–5. |
| **OL Close Slippage %** | `0` | Allowed slippage on close orders. Range: 0–0.5%. |

### Fear & Greed

*Alternative.me (free), CoinMarketCap (API key required) and the Mimix scaling profile share one tab, ordered by source. Cache and CMC debug settings are no longer in the editor and keep their default values; existing configs are kept. When the source is CoinMarketCap, Mimix uses CMC's own bands (0-20 / 20-40 / 40-60 / 60-80 / 80-100) instead of the Alternative.me bands shown in the labels.*

| Parameter | Default | Description |
|---|---|---|
| **Enable Fear & Greed (Alternative.me)** | `false` | Use the Alternative.me FGI as a global shield that blocks entries in extreme sentiment. |
| **FGI Minimum Entry** | `40` | Below this value, new entries are blocked. |
| **FGI Tight Exit** | `80` | Above this value, tight trailing/exit mode is enabled. |
| **FGI Strict Mode** | `false` | Apply FGI gating to DCA re-entries as well as new entries. |
| **Enable CMC Fear & Greed** | `false` | Activates the CoinMarketCap FGI module (requires API key). |
| **CoinMarketCap API Key** | *(empty)* | Your CMC API key. |
| **CMC Minimum Entry** | `40` | Below this value, new entries are blocked. |
| **CMC Strict Mode** | `false` | Apply CMC gating to DCA re-entries. |
| **Use CMC Scale Trading Limit** | `false` | Dynamically scale Trade Size Per Entry using CMC FGI. |
| **Use FGI Mimix Profile** | `false` | Dynamically scales Trade Size Per Entry by sentiment: bigger entries in fear, smaller in greed. |
| **Multiplier: Extreme Fear (0-24)** | `1.25` | Capital multiplier during Extreme Fear. Range: 0.1–5. |
| **Multiplier: Fear (25-44)** | `1.1` | Capital multiplier during Fear. Range: 0.1–5. |
| **Multiplier: Neutral (45-54)** | `1` | Capital multiplier during Neutral sentiment. Range: 0.1–5. |
| **Multiplier: Greed (55-74)** | `0.8` | Capital multiplier during Greed. Range: 0.1–5. |
| **Multiplier: Extreme Greed (75-100)** | `0.6` | Capital multiplier during Extreme Greed. Range: 0.1–5. |

### TA Indicators

| Parameter | Default | Description |
|---|---|---|
| **RSI Length** | `14` | RSI indicator period. |
| **RSI Entry Level (oversold)** | `30` | RSI level considered oversold for entries. |
| **RSI Exit Level (overbought)** | `70` | RSI level considered overbought for exits. |
| **Ultra RSI Entry Level (oversold)** | `33` | Relaxed oversold level for Ultra Aggressive mode. Range: 20–50. |
| **Ultra RSI Exit Level (overbought)** | `71` | Relaxed overbought level for Ultra Aggressive mode. Range: 60–90. |
| **Low Volume Threshold** | `0.2` | Volume ratio below which the market is considered quiet. Range: 0–2. |
| **High Volume Threshold** | `2` | Volume ratio above which volume is considered unusually high. Range: 0–3. |
| **Volume Lookback Period** | `50` | Number of candles to compute average volume. |
| **Wick Ratio Index Threshold** | `0.2` | Minimum wick-to-body ratio for wick-based entries. Range: 0.1–1. |
| **Bollinger Bands STD** | `1.25` | Standard deviation multiplier for Bollinger Bands. |
| **SMA Period** | `50` | Simple Moving Average period. |
| **DCA Spread (%)** | `0.5` | Spread for TA-mode DCA entries. Range: 0.1–3%. |

### TA Entry Modes

| Parameter | Default | Description |
|---|---|---|
| **Aggressive Mode** | `false` | Enable aggressive entry logic (relaxed conditions). |
| **Ultra Aggressive Mode** | `false` | Enable ultra aggressive entry logic (most relaxed). |
| **Enable Breakout Entry** | `false` | Detect and trade price breakouts. |
| **Breakout Without Trend Gate** | `false` | Allow breakout entries even without a confirmed trend. |
| **Stack Breakouts After Partial** | `false` | Allow additional breakout entries after a partial close. |
| **Enable Pullback Entry (Trend)** | `false` | Entry on trend pullbacks with confirmed trend. |
| **Enable Pullback Entry (No Trend)** | `false` | Entry on pullbacks without requiring a confirmed trend. |
| **Use Heikin Ashi Entry** | `true` | Use Heikin Ashi candle signals for TA entries. |
| **Use Heikin Ashi 2-Candle Entry** | `false` | Require two consecutive HA candles for confirmation. |
| **Exit Drop Fallback (%)** | `0.5` | Fallback exit trigger if price drops this % from peak. Range: 0.1–5%. |

### Breakout & Pullback Configuration

| Parameter | Default | Description |
|---|---|---|
| **Breakout Lookback Bars** | `75` | Number of bars to scan for the highest high / lowest low. Range: 10–200. |
| **Breakout Buffer (%)** | `0.5` | Price must exceed the breakout level by this %. Range: 0–3%. |
| **Breakout RSI Level** | `80` | RSI must be above this for breakout confirmation. Range: 60–95. |
| **Breakout Cooldown (candles)** | `15` | Minimum candles between breakout entries. Range: 1–50. |
| **Breakout Timeframe** | `normal` | `normal` (main period) or `long` (HTF breakouts). |
| **Bollinger Band Breakout** | `false` | Use BB upper/lower band as breakout trigger. |
| **BB Breakout: Close Confirm** | `false` | Require candle close outside BB, not just wick. |
| **Pullback Cooldown (candles)** | `10` | Minimum candles between pullback entries. Range: 1–30. |
| **RSI Pullback Confirmation Level** | `31` | RSI must cross up through this level for pullback confirmation. Range: 20–50. |
| **Pullback Up Price (%)** | `0` | Required price rebound % to confirm pullback. Range: 0–3%. |

### Experimental & Logging

| Parameter | Default | Description |
|---|---|---|
| **Enable Console Logging** | `true` | Show detailed strategy logs in the Gunbot console. |
| **Dump Log to File** | `false` | Write full logs to disk (performance impact). |
| **Confluence Entry Gate** | `false` | Each leg only opens a fresh position when the Confluence Score backs its own side (bull score for the LONG, bear score for the SHORT, at least Min Score and above the other side). Rebuys and DCA are not affected. See Section 18. |
| **HCM Rebalance Waits For Signal** | `false` | Max Unhedged `rebalance` only. The correction on the light leg waits for the same conditions as a normal entry of that leg instead of opening at market. The SHORT never reopens below its last order. See Section 16. |
| **HCM Smart Rebalance** | `false` | Max Unhedged `rebalance` only. The light leg rebalances with its own normal entries, made bigger by the Rebalance TL Multiplier. A leg that closed on its own exit comes back with its next normal entry. See Section 16. |
| **Win Streak Trading Limit (%)** | `0` | Each cycle closed in profit raises the next entry of that leg by this % of the Trading Limit. Back to base on the first DCA or a losing close. Long and short keep their own streak. Replaces Compound for the LONG entry when on. `0` = off. See Section 19. |
| **Partial Close: Auto Distance** | `false` | The partial close target follows volatility, using the DCA Auto Spread Timeframe and Re-Entry ATR Multiplier. Never closer than Minimum Profit to Exit, fees added on top. Both legs. Requires Enable Partial Close. See Section 17. |
| **Strategy Nickname** | `Wick Magic Hedge` | Display name shown in tournament and leaderboard stats. |

---

## 🔹 24. The Hedge Sidebar — Dual Position View

Both sides are visible simultaneously. The LONG master shows the full state; the SHORT slave shows its own position data.

### LONG Master Sidebar

This is an example from a Hyperliquid multi-instance hedge: USDC-HYPE at **92.09**, LONG on one wallet (3.52 HYPE @ 92.35) and SHORT on the second (1.76 HYPE @ 91.85), sitting right on the 2.00 target ratio. Prices come from a live pair; position and PnL figures are illustrative. Note the wallet-labeled balances (`Wallet Bal (LONG)` / `Wallet Bal (SHORT)`), so you always know which wallet you are reading:

```text
🌊 WM Hedge v1.3.16               LONG
📊 Market Type                    🐂 BULLISH
ROC (annualized)                  159.03%
────────────────────────────────────────
── 🟢 LONG ──                     3.5200 @ 92.3500
💰 LONG ROE                       -1.408%
📊 LONG uPnL                      -0.92 USDC
💥 LONG Liq                       n/a
💸 Funding                        0.0013%
🏦 Wallet Bal (LONG)              4895.27 USDC
── 🔴 SHORT ──                    1.7600 @ 91.8500
💰 SHORT ROE                      -1.306%
📊 SHORT uPnL                     -0.42 USDC
💥 SHORT Liq                      131.40
💸 Funding                        0.0013%
💼 Used Capital (SHORT)           32.42 USDC
🌊 Next Partial Close OF (SHORT)  Full Close (<BE)
🏦 Wallet Bal (SHORT)             493.50 USDC
────────────────────────────────────────
── 🏦 HCM ──
💹 Combined uPnL                  -1.34 USD
⚖️ L/S Ratio                       2.00 (target 2.00)
⚖️ Unhedged                        0.74 / 3.0 TL (short light)
────────────────────────────────────────
🌊 Signal (LONG)                  🟢 BULLISH
⚖️ Imbalance                       0.3124
🟢 Buy threshold                  0.2
🔴 Sell threshold                 -0.201
🧬 GA samples                     700 / 120 ✓
🧊 Iceberg bid                    NO
🧊 Iceberg ask                    NO
🪤 Trap guard                     CLEAR
🔬 PTH trades                     1000 (0s ago)
🔄 Rebuy enabled                  YES
🔒 Above guard                    WAITING PARTIAL
📉 Next DCA (drop)                target ~91.426500
📈 Scale up                       OFF
🏗️ S/R gate                        ON (±1%)
🏗️ S/R zone                        0/2
🔄 S/R DirExit                    OFF
🐋 Absorption                     ON
📉 ROC Filter                     ✅ Active | p1 b3 ≥0.5%
────────────────────────────────────────
Trading Limit                     220.00 USDC
🕯️ Heikin Color                    green
🏦 Total Capital                  2000.00 USDC
💼 Used Capital (LONG)            64.83 USDC
📊 Capital Used (%)               3.24%
🤖 Smart Capital                  OFF
📈 Realized P&L                   268.88 USDC
📉 Unrealized P&L                 -0.92 USDC
📊 PnL (ROE %)                    -1.41%
🪢 Rekt Liq. Price                n/a
🛡️ Liq. Limit                      n/a
🔪 Kill Position                  OFF
🚨 Circuit Breaker                OFF
⚠️ Margin Usage                    2.07%
🕒 Days Trading                   59 days
💰 Position margin                64.83 USDC
💵 Margin available               4603.40 USDC
📦 Position size                  3.52 HYPE
📉 Current Volume                 4,672.16
📊 Avg Volume                     9,399.41
🕒 Buy Cooloff                    CLEAR
📦 Total Volume                   55570.52 USDC
────────────────────────────────────────
⚙️ Mode                            💰 CLOSE
📐 Profit Mode                    Price %
🎯 Target Exit                    93.4582
🎗️ Dyn Trailing                    0.31%
🔻 Trailing Stop                  n/a
────────────────────────────────────────
🏛️ Inst. Trend                     LONG
🏛️ Bull Score                      7.5
🏛️ Bear Score                      1.5
🏛️ Grade                           A
🏛️ HTF Bias                        BULL
────────────────────────────────────────
🌊 Partial SELL                   READY
🌊 Next Partial Close OF          93.510000 (+1.54%)
────────────────────────────────────────
📌 Mark Price                     92.11
💸 Funding Rate                   0.001250%/h
📊 Cum. Funding                   +0.0245 USDC
🛡️ Funding Guard                   ✅ OK (11.0% PAY)
⏰ Next Funding                   51m 59s
📈 Open Interest                  $1,988,947,888
📉 OI Deviation 15m               -0.0%
────────────────────────────────────────
Order Type                        💸 Market
```

On Bitget, Bybit and Binance Futures, the same tile set applies, minus the Open Interest tiles. On AsterDex and dYdX v4, the Open Interest tiles are included too, same as Hyperliquid. On AsterDex, Bitget and Bybit a **⏱️ Funding Interval** tile shows the symbol's live funding interval.

After a below-entry partial close, the **🧾 True Cost** and **💵 True uPnL** tiles appear in each leg's block (see Section 17). The LONG's **Next Partial Close** tile sits inside the LONG block, next to its SHORT counterpart. With the experimental **Confluence Entry Gate** on, a **🧭 Confluence gate** tile shows whether the current side may open.

### SHORT Slave Sidebar

The SHORT pair shows a focused view of its own position:

```text
⛓️ SHORT slave              logic → LONG master
📍 Position                 -0.0430 @ 66420.0
💰 ROE                      -0.182%
📊 uPnL                     -0.31 USDT
🏷 Mark                     66420.0
🎯 Target Exit              65630.00     ← GAIN 1.2% below entry (or below the True Cost)
📐 Min Profit               0.9% → 65820.60    ← trail activation price, from the True Cost when active
🎗️ Dyn Trail                0.42%
🔻 Trail Stop               n/a          ← trail not yet active
💥 Liq                      72310.00
💸 Funding                  0.0100%
🏦 Wallet                   520.40 USDT
🔓 Available                480.30 USDT
```

After a below-entry partial close, the SHORT pair also shows its own **🧾 True Cost** and **💵 True uPnL** tiles, matching the 🧾 TCB SHORT line on its chart.

When the SHORT trail is active, a chart line appears at the trail stop level:
```text
⛓️ trailing the fuck out of it    ─────── 65,820.00
```

### Key Tiles Reference

| Tile | Description |
|---|---|
| **🌊 WM Hedge v1.3.16** | Active branch: `LONG` or `SHORT` direction |
| **📊 Market Type** | Confluence-derived bias: 🐂 BULLISH / 🐻 BEARISH / ⚔️ CONFLICT / ⏳ WARMING |
| **── 🔴 SHORT ──** | SHORT pair position: qty @ entry price, or "No position" |
| **💰 SHORT ROE** | SHORT price-only ROE at current leverage |
| **📊 SHORT uPnL** | SHORT unrealized PnL in USDT |
| **💥 SHORT Liq** | SHORT liquidation price |
| **🧾 True Cost (LONG / SHORT)** | Real cost of what is still open on that leg after below-entry partial closes, with the difference from the exchange entry. Only shown when it differs by 0.05% or more. |
| **💵 True uPnL (LONG / SHORT)** | Profit or loss and ROE of that leg measured against its True Cost. |
| **Next Partial Close (SHORT)** | Next SHORT partial close level, or `Full Close (<BE)` when the SHORT is below break-even |
| **── 🏦 HCM ──** | Section header for Hedge Capital Management |
| **💹 Combined uPnL** | Sum of LONG + SHORT unrealized PnL |
| **🎯 Target (USDT)** | HCM profit target progress: current / target (%) |
| **🛑 Drawdown Stop** | HCM drawdown progress: current / limit (%) |
| **⚖️ L/S Ratio** | Live LONG/SHORT notional ratio vs target. Blocked sides shown. Shows `OFF` when Target Ratio Enabled is off. |
| **⚖️ Unhedged** | Absolute LONG/SHORT notional gap vs your limit, in Trading Limits, and which side is light. `⚠️ CANNOT HEDGE` when a needed correction could not be placed. Only shown when Max Unhedged Mode is not `off`. |
| **🛡️ Core Hedge** | Trend-Aware Core Hedge state: `inactive`, `escalating`, or the SHORT quantity currently `protected` as core |
| **🕐 Cycle Age** | Time both sides have been simultaneously open / max hours |
| **📈 Scale up** / **📉 Scale down** | Next scale-in level for the active branch, `⏳ waiting profit` while the leg is not yet in the profit window, or `OFF` when scale-in is disabled |
| **📊 ATR Strength** | Regime classification: DEAD / WEAK / AVERAGE / STRONG / REKT + multiplier |
| **📉 ROC Filter** | ROC parameters display when enabled |
| **🏦 Wallet Bal (LONG)** | LONG connection's wallet balance, wallet-labeled for multi-instance setups |
| **🏦 Wallet Bal (SHORT)** | SHORT connection's wallet balance |
| **📈 Open Interest** | Market-wide Open Interest notional (Hyperliquid, AsterDex, dYdX v4). Feeds the Absolute OI Guard. |
| **📉 OI Deviation 15m** | Open Interest change over the trailing window. Feeds the OI Delta Guard. |
| **⏱️ Funding Interval** | Live funding interval of the symbol (AsterDex, Bitget, Bybit) |
| **🛡️ Funding Guard (LONG)** | LONG-specific funding guard status |
| **🛡️ Funding Guard (SHORT)** | SHORT-specific funding guard status (shown on SHORT sidebar) |
| **🧭 Confluence gate** | Only with Confluence Entry Gate on: `OK (bull/bear)`, `BLOCK (bull/bear)` or `warming` |
| **🌊 Partial SELL** | `ACTIVE` / `READY` / `⏳ waiting HA red` (LONG) / `⏳ waiting HA green` (SHORT) |
| **🔒 Above guard** | Scale-In guard state: `OFF` / `PARTIAL OK ✓` (only after a real partial close) / `WAITING PARTIAL` |
| **🤖 Smart Capital** | `ENABLED` / `DISABLED` from your config, or `FIRED` once the hard reduction has triggered |
| **🔪 Kill Position** | `OFF`, or current uPnL vs kill threshold, with `[ATR]` in ATR mode |

### 📈 Chart Lines

Both charts use the same line layout as Wick Magic Futures, with labels pinned to the price scale and white label text on every line:

| Line | Meaning |
|---|---|
| **Entry** | The leg's average entry from the exchange |
| **🎯 Target Exit** | The full-close target, measured from the True Cost when it is active |
| **🧾 TCB LONG / 🧾 TCB SHORT** | The leg's True Cost Basis, when below-entry partials are on. The SHORT line also appears on the SHORT pair chart. |
| **🔪 Kill Stop / 🔪 Trail** | The Kill Position hard stop (`[ATR]` in ATR mode) and, once armed, the trailing kill level |
| **Next Re-Long / Re-Short / Scale** | The next re-entry or Scale-In trigger. Scale lines show `waiting profit` until an add can really fire. |
| **Next Partial** | The next partial close. A partial held back by the last-slice or minimum-position rules is marked as blocked. |
| **S/R levels** | Support and resistance lines, computed on the master and shown on both charts |

---

## 🔹 25. OrderFlow vs Classic Branch (Hedge)

| Feature | Classic (TA) | OrderFlow Hedge |
|---|---|---|
| **LONG entry signal** | Heikin Ashi, RSI, WRI, breakouts | Live OB imbalance + institutional trend |
| **SHORT entry signal** | Bearish institutional trend only | OB bearish imbalance + institutional trend |
| **LONG DCA** | Fixed % drop ladder | OF signal + ATR-derived spread |
| **SHORT DCA** | Fixed % rise ladder | OF signal + ATR-derived spread (same engine as the LONG) |
| **Scale-In** | Not used | Both legs, inside the profit window |
| **Self-adapting** | No | Yes — GA recalibrates every 4h, on volatility shifts, and in one-directional runs |
| **S/R zone limits** | None | Max re-entries per S/R level |
| **Smart S/R Bias** | None | Support → LONG, resistance → SHORT |
| **Trap protection** | None | Bull/bear trap detection |
| **Session gating** | None | Institution Hours (scout or block, with Weekend Mode) |
| **ATR Strength** | Not used | Regime-based threshold multiplier |
| **ROC Momentum** | Not used | Blocks decelerating fresh entries |
| **Auto-compounding** | Compound Profits (Classic TA), proportional to return on capital | Compound Profits, proportional to return on capital |
| **Emergency exit** | Kill Position (USD/ATR — both sides) | Kill Position (USD/ATR — both sides) |
| **Liquidation safety** | Liquidation Guard | Liquidation Guard |
| **Combined PnL control** | HCM (shared — applies to both branches) | HCM (shared) |
| **Unhedged gap & Core Hedge** | Max Unhedged, Trend-Aware Core Hedge (shared) | Max Unhedged, Trend-Aware Core Hedge (shared) |
| **Direction engine** | Institutional Trend (confluence recommended) | Institutional Trend (confluence recommended) |
| **Funding awareness** | Live rate + Side-Aware Guard | Live rate + Side-Aware Guard |
| **Open Interest** | OI Guard (HL, AsterDex, dYdX v4) | OI Guard (HL, AsterDex, dYdX v4) |
| **Trend-backed entries** | Not used | Confluence Entry Gate (experimental, per leg) |
| **Signal-gated rebalance** | HCM Rebalance Waits For Signal / Smart Rebalance (experimental, shared) | HCM Rebalance Waits For Signal / Smart Rebalance (experimental, shared) |
| **True Cost tracking** | Per leg, after below-entry partials | Per leg, drives target, trailing and re-entries |

---

## 🔹 26. Tips & Best Practices for Hedge Mode

**Start with `hedge_scalp` on a liquid pair (BTC, ETH).** These have thick order books, giving the GA the best training data and the most reliable imbalance signals. On a thin altcoin, both sides are exposed to spoofed walls that the GA hasn't learned to filter yet.

**Set `Short Trade Size Per Entry` equal to `Trade Size Per Entry` to begin.** Once you understand how the ratio guard behaves on your pair, you can experiment with asymmetric sizing. Running a 2:1 LONG:SHORT ratio from the start with unequal trade sizes is how you accidentally build massive imbalance before the guard can correct it.

**Configure HCM before risking real capital.** At minimum, set a **Drawdown Stop (USDT)** that represents your absolute maximum loss for one full cycle. A cycle with no drawdown stop is a cycle that can bleed to zero if both sides move against you simultaneously.

**Consider Institution Hours in scout mode on thinner pairs.** `hedge_scalp` runs 24/7 with Institution Hours OFF, while the Institutional presets turn it on. Hedge mode is more sensitive to low-liquidity periods than single-direction trading, because a spoofed move against either side can trigger the wrong DCA. Scout mode raises the conviction bar outside 7–21 UTC without blocking the strategy entirely.

**Use `confluence` mode for direction, not `supertrend`.** In hedge mode, a direction flip means: close nothing, stop opening new positions on the old direction, and start opening on the new direction. If SuperTrend flips on every 5m candle, the bot never accumulates properly on either side. Confluence requires multiple confirmations to flip — it gives each side time to build a real position.

**Enable `Dynamic Ratio (Trend-Aware)` once the confluence engine is stable on your pair.** When confidence is high in one direction, allowing that side to run heavier than the neutral ratio is where hedge mode generates its best results. But enable it only after you've seen the confluence scores stabilize — in the first 24 hours on a new pair, confluence can be noisy as the indicators warm up.

**Watch `⚖️ L/S Ratio` in the sidebar daily.** If one side is consistently blocked by the ratio guard, it means the strategy is creating a directional bias you may not have intended. Reduce the **Trade Size Per Entry** on the dominant side, or increase the target ratio, or enable **Dynamic Ratio** to let the market bias drive the allocation.

**Turn on ATR Strength Classifier and ROC Momentum Filter yourself.** They are your own settings, so a preset never switches them on for you. Both are recommended for hedge mode.

**Start Max Unhedged in `block`, not `rebalance`, the first time you enable it on a pair.** `block` shows you exactly how wide your gap gets under real trading conditions without the strategy taking any independent action — watch the `⚖️ Unhedged` tile for a few days, get a feel for your pair's natural gap range, then switch to `rebalance` once you know what TL multiple actually reflects an extreme for that pair, not a guess.

**A wide Max Unhedged setting on a pair that just went through a sharp one-directional move is a signal to review, not necessarily to tighten.** A hedge cycle can sit far outside your gap comfort zone for a while after a strong trend simply because the smaller leg hasn't found a valid entry signal yet — that's `block` mode doing exactly what it's supposed to do. Switching to `rebalance` mid-crisis forces an entry on the deficient leg regardless of signal quality, which is a deliberate trade you should make on purpose, not stumble into.

**Add Trend-Aware Core Hedge only after `rebalance` feels right.** Core Hedge builds on top of Max Unhedged `rebalance`. Get comfortable with plain `rebalance` first, then enable Core Hedge with the default 1.3 ceiling and raise it gradually.

**Keep Scale-In capped.** Every add in profit worsens your average entry. Start with the default of 3 adds per leg and keep **Scale-In Only After Partial Close** on until you have seen a few cycles.

**Using Max Unhedged `rebalance`? Try HCM Rebalance Waits For Signal first.** It keeps the rebalance but stops the light leg from opening at the worst price right after a DCA on the other leg. Add **HCM Smart Rebalance** once you have watched a few cycles. Both are experimental.

**Using S/R Direction Exit with DCA?** Raise Direction Exit Max Position to 1 + your allowed DCAs + 1, otherwise the exit stops watching after the first adds. Leave Min Hold at the new default of 10 candles.

**Set Min Notional once compounding is on.** It now raises a compounded size to the exchange minimum instead of blocking the leg, and also protects partials and dust cleanup.

**Kill Position is a hedge-wide stop, not a side-specific one.** When it fires, both sides close. If you configure Kill Position Loss (USD) as a tight stop (e.g. -$20), you may trigger it on normal LONG fluctuations even while the SHORT is profitable. Either use ATR mode (which scales with actual volatility), or set the USD threshold wide enough that it only catches true disasters — not normal DCA drawdown on the LONG side.

**Positive funding is your ally in hedge mode.** When BTC funding is +0.05%/h, you're earning funding on your SHORT every hour while your LONG is being charged. If **Side-Aware Mode** is ON, the SHORT side will never be blocked by the funding guard during positive funding — it's receiving, not paying. You can run the SHORT more aggressively during high positive funding periods as the carry income partially offsets LONG drawdown.

**`Force Close on Max Age` is a hedge health tool, not a stop loss.** A hedge cycle that runs for 5+ days without closing is not necessarily wrong — but it deserves human review. Set **Max Cycle Hours** to a reasonable upper bound (e.g. 72–120h), enable the warning, and only enable Force Close if you trust the strategy to restart cleanly rather than preferring manual intervention.

**Test on Bybit Demo first.** Bybit's demo environment uses real market data with paper balances. The strategy detects the demo flag automatically from your `config.js`. Run both pairs in demo mode for a few days to see the sidebar, confirm HCM is triggering as expected, and verify the SHORT slave is being created and managed correctly before switching to live funds.

**On Hyperliquid, fund both wallets symmetrically.** Equal balances on `hyperliquid` and `hyperliquid#2` mean you never have to reason about capital caps or worry about one wallet running out of room before the other. If you must run asymmetric, set **Short Capital (USD)** to the SHORT wallet's budget — but see the note below on how it interacts with Dynamic Ratio.

**Keep leverage conservative on multi-exchange hedges.** As a starting point: 2–5x for swing timeframes, 5–10x for scalp presets — the same guidance that applies to native hedge. Leverage doesn't buy directional edge on a hedged pair; both sides are open at once. It only brings your liquidation price closer and raises funding cost.

**Watch for tension between Short Capital and Dynamic Ratio.** If Dynamic Ratio wants more SHORT exposure than your capital cap allows, new SHORT entries are blocked and logged instead of exceeding the cap. If you see this often, raise the cap or adjust the ratio rather than leaving the two fighting each other.

**Set `Min Notional (USD) — Compound Guard` once compounding is on**, on any exchange. As losses compound and trade size shrinks, an order could drop below the exchange minimum and get rejected. With this set, the order is sized up to the minimum instead.

**Run one exchange family per Gunbot instance.** The strategy's cross-exchange safety guard protects you either way, but the cleanest setup — and the easiest to reason about — is one family (e.g. `hyperliquid` + `hyperliquid#2`, `dydx4` + `dydx4#2`, or Bitget/Bybit/AsterDex alone) per instance.

**Enable logging on the master pair only.** The SHORT slave doesn't need its own log stream — all the meaningful state lives on the master.

**Supported exchanges: Bitget, Bybit, AsterDex, Binance Futures, Hyperliquid and dYdX v4.** Bitget, Bybit, and AsterDex run native hedge — both legs on one connection. Binance Futures runs hedge via a cross-quote pair (see Section 27). Hyperliquid and dYdX v4 run hedge via a second exchange connection/wallet (multi-instance — see Section 27). Kraken Futures can run this strategy in single-direction mode only; HCM, master/slave coordination, and **Short Trade Size Per Entry** require one of the six hedge-capable exchanges above.

---

## 🔀 27. Multi-Exchange Hedge Setups — Binance Futures, Hyperliquid & dYdX v4

*Not every exchange lets you hold LONG and SHORT the same way. This section covers the setups that need extra configuration beyond picking the strategy.*

### Three Ways to Hold Both Sides

| Topology | Exchanges | Both legs live on… | Pair naming |
|---|---|---|---|
| **Native Hedge** | Bitget, Bybit, AsterDex | One connection, one wallet | Single pair — the exchange holds both sides internally |
| **Cross-Quote Hedge** | Binance Futures | One connection, one shared Multi-Assets margin pool | Two pairs, distinguished by **quote asset** (e.g. `USDT-DOGE` + `USDC-DOGE`) |
| **Multi-Instance Hedge** | Hyperliquid, dYdX v4 | Two separate connections, two separate wallets | **Same pair name on both** (e.g. `USDC-BTC` on `hyperliquid` and on `hyperliquid#2`) |

If you're on Bitget, Bybit, or AsterDex, nothing below applies to you — Sections 1–26 already cover your setup in full. If you're on Binance Futures, Hyperliquid or dYdX v4, follow the matching guide.

### Setting Up Binance Futures Cross-Quote Hedge

Binance Futures doesn't support two opposing positions on the same market natively, so Wick Magic Hedge uses two real markets that share collateral instead: the LONG lives on one quote asset, the SHORT on another, and Binance's Multi-Assets margin pool ties them together as if they were one position.

**Step 1 — Enable Multi-Assets Mode and Cross Margin** on your Binance Futures account. Without this, the two legs draw from separate balances and stop behaving as a hedge — this is an account-level setting on Binance, not something Gunbot can enable for you.

**Step 2 — Confirm both quote markets exist** for your coin, e.g. `USDT-DOGE` and `USDC-DOGE`.

**Step 3 — Configure the LONG pair only.** Set **Hedge Exchange** to `binancefutures`, then set **Hedge Partner Pair** to the exact name of the pair that will hold the SHORT side.

**Step 4 — Leave Hedge Role on `auto`.** The strategy resolves it for you on both pairs — you never need to set it manually in the normal flow.

**Step 5 — Start the bot.** The SHORT pair is created for you automatically the first time the LONG pair ticks.

**Verify:** both pairs appear in your Gunbot pair list, and the auto-created pair shows Hedge Role: `short`.

### Setting Up Hyperliquid Multi-Instance Hedge

Hyperliquid nets to a single position per coin, per wallet — it has no native hedge mode. Wick Magic Hedge works around this by running the LONG on one Hyperliquid connection and the SHORT on a second, separate connection (a second wallet), coordinated by the strategy across both.

> ⚠️ **Do this before you start the bot.** The second Hyperliquid connection must already exist and have at least one pair configured and cycling in Gunbot. If it doesn't, the Hedge configurator engine has nothing to attach the SHORT leg to, and the bot will not create it. This is the single most common setup mistake.

**Step 1 — Register the second exchange slot.** Open **Settings → License** in your Gunbot instance, then under **Connected exchanges**, click **Add exchange**. Pick **HyperLiquid** and fill in the API credentials for your second wallet. Gunbot assigns the next available slot automatically — if you already have `hyperliquid`, the new one becomes `hyperliquid#2`. Double-check **Market Type** matches your setup before saving.

**Step 2 — Verify the slot is licensed.** Back on the License page, both entries should show **LICENSED SLOT**. If you're on Unlimited, you can register as many slots per exchange as you need — see [Gunbot's Unlimited settings guide](https://www.gunbot.com/support/docs/interface/gunbot-unlimited/settings/) for how slots work under that license tier.

**Step 3 — Add at least one pair on `hyperliquid#2` and let it cycle.** This can be any pair — it just needs to be active in Gunbot before the partner mechanism can attach to it.

**Step 4 — Configure the LONG pair on your main `hyperliquid` connection.** Set **Hedge Exchange** to `hyperliquid`, then set **Hedge Partner Exchange** to the second connection's key, e.g. `hyperliquid#2`.

**Step 5 — Start the bot.** The SHORT pair is created automatically on `hyperliquid#2` the first time the LONG pair ticks.

**Verify:** the sidebar on each connection is wallet-labeled, so you can always tell which wallet you're looking at, even with two Hyperliquid connections open side by side.

### Setting Up dYdX v4 Multi-Instance Hedge

dYdX v4, like Hyperliquid, holds one net position per coin per wallet. The setup is the same as Hyperliquid, with a second dYdX connection for the SHORT:

1. Register a second dYdX v4 connection for your second wallet (for example `dydx4#2`) under **Settings → License → Connected exchanges**, and check it shows **LICENSED SLOT**.
2. Add at least one pair on `dydx4#2` and let it cycle.
3. On the LONG pair on your main dYdX connection, set **Hedge Exchange** to `dydx4` and **Hedge Partner Exchange** to `dydx4#2`.
4. Start the bot. The SHORT pair is created automatically on `dydx4#2` on the first LONG tick.

> **Note:** dYdX v4 has no market orders. Every order is placed as a limit-taker order instead, which fills like a market order. If you use **Enable Limit Orders** on dYdX and orders keep getting cancelled because of on-chain matching delay, raise **OL Close Slippage %** slightly.

### Multi-Slot Connections on Native Exchanges

You can also run several connections of the same native-hedge exchange in one Gunbot instance, for example two AsterDex, Bitget or Bybit slots for two accounts. Each LONG pair keeps its SHORT slave on its own connection, and the strategy resolves the right one automatically. No extra setting is needed.

### Why Pair Names Differ Between Setups

You'll notice the SHORT pair keeps the exact same name on Hyperliquid and dYdX v4 (`USDC-BTC` on both connections) but gets distinguished by quote asset on Binance. This follows from how each exchange isolates the two legs:

- On Binance, both legs share **one connection and one namespace**, so they need different pair names (different quote assets) to coexist.
- On Hyperliquid and dYdX v4, each leg lives on its **own connection and its own wallet** — separate namespaces from the start — so the same pair name can be reused safely on both.

### Common Setup Issues

| Symptom | Likely cause | Fix |
|---|---|---|
| SHORT pair never appears | Partner exchange/pair not yet cycling before start | Add and cycle a pair on the partner connection first, then restart |
| SHORT entries stop with "CANNOT HEDGE" or capital logs | The SHORT reached its **Short Capital (USD)** limit | Raise Short Capital, or lower Short Trade Size Per Entry |
| "0 / 0 exchange slots" on License page | Slot not registered yet | Add the exchange under Connected exchanges first |
| SHORT leg never opens on Binance | Multi-Assets Mode or Cross Margin not enabled | Enable both in your Binance Futures account settings |
| Sidebar shows the wrong wallet | Viewing the wrong Gunbot connection tab | Check the wallet label in the sidebar header before reading balances |
| Entries blocked with no obvious reason | Ratio, capital cap, or funding guard blocking one side | Check the sidebar guard lines — each blocked entry is logged with the reason |

---

## 📈 28. Open Interest Guard (Hyperliquid, AsterDex & dYdX v4)

*An optional extra filter that watches the whole market, not just your own position — available on Hyperliquid, AsterDex and dYdX v4.*

### What is Open Interest?

**Open Interest (OI)** is the total value of all futures contracts currently open on a market — every Long and every Short combined, across all traders on that exchange, not just yours. Think of it as *"how much money is currently in play"* on that coin, as opposed to trading volume, which measures activity (how much has traded), not exposure (how much is currently held open).

- A **steady rise in OI alongside a price move** usually confirms real conviction behind the trend — more traders are opening new positions in the direction price is moving.
- A **very sudden spike or drop in OI**, on the other hand, often means a lot of leveraged positions just opened or got wiped out (liquidated) all at once — which can precede a burst of extra volatility in either direction.

### A Worked Example — USDC-ZEC on Hyperliquid

Say you're running Wick Magic Hedge on `USDC-ZEC`. The sidebar shows:

```text
📈 Open Interest         $235,247,588
📉 OI Deviation 15m      +0.1%
```

This tells you: across every trader on Hyperliquid holding a ZEC perpetual position right now, the combined value of those open positions is about $235 million, and that figure has barely moved (+0.1%) over the last 15 minutes. That's a calm, stable market by this measure — nothing unusual is happening at the aggregate level, regardless of what your own small position is doing.

Now imagine that number had instead read `+38%` in the same 15-minute window. That would mean the market-wide exposure on ZEC nearly doubled in a quarter of an hour — a lot of new leveraged bets just piled in, in one direction or another. That's exactly the kind of moment where a sudden reversal or liquidation cascade becomes more likely, and it's the situation the Deviation Guard below is built to catch.

### Why It Matters

Some traders like to use OI as an extra filter before entering — for example, avoiding new entries when a market already looks over-leveraged, or when OI just moved unusually fast. This is a genuinely advanced, discretionary judgment call: the "right" thresholds vary a lot from coin to coin and depend on how liquid that specific market is. There's no universal number that fits every pair, which is why both checks below ship **off by default** and are entirely opt-in.

### What It Does — Two Independent, Fully Optional Checks

**1. Absolute OI Guard** — blocks new entries (and, by default, also DCA — see the note below) when the coin's total market-wide Open Interest, in USD, goes above a ceiling you choose (**Max OI Notional (USD)**). This is a static ceiling: you're saying *"if this market's total exposure ever gets above $X, stop adding to my position until it cools back down."*

**2. OI Delta Guard** — blocks new entries (and, by default, DCA) when Open Interest has moved — up or down, either direction counts — by more than a percentage you choose (**Max OI Delta (%)**), within a time window you also choose (**OI Delta Window (minutes)**). Where the Absolute guard cares about the *level*, this one cares about the *speed of change* — a market that suddenly gains or loses a large chunk of its Open Interest in a short window, regardless of what the absolute level was before or after.

The two checks are completely independent — you can enable one, the other, both, or neither.

**What "blocks" means exactly:** by default (**New Entries Only** off), an active guard blocks *all* new buy activity on **both legs** — a brand-new entry and a DCA add into an existing position, on the LONG side and the SHORT side alike. If you'd rather only stop fresh entries while still allowing DCA into a position you already hold, turn on **New Entries Only** in the Open Interest Guard section, which limits the block to brand-new entries and leaves DCA on an existing position unaffected — again on both legs.

**Scope — both LONG and SHORT.** A convulsed, over-leveraged market is just as risky for opening or adding to a Short as it is for a Long, so both checks gate entries and DCA on both sides of the hedge identically.

Live Open Interest and its recent % deviation are shown directly in your sidebar at all times — that part is automatic and requires no setup, whether or not you turn either guard on.

### How to Activate

Both checks are disabled by default. I'd recommend leaving them off unless you're comfortable choosing your own thresholds — if you're not sure what values make sense for your market, it's completely fine to leave this off; you'll still see the live Open Interest numbers in your sidebar either way, just without anything being blocked. When you are ready to configure it, the fields live in the **Open Interest Guard** section of the editor — see Section 23 for the exact parameter table.

**Available on Hyperliquid, AsterDex and dYdX v4.**

---

## 🧾 29. Safe Config Example

A complete, ready-to-run `config.js` for a Hyperliquid multi-instance hedge — both connections, both pairs, all strategy settings — is available as a starting template.

> **[Download safeconfig-hedge-hyperliquid.js →](<<<REPLACE WITH GITHUB URL OF safeconfig-hedge-hyperliquid.js ONCE COMMITTED>>>)**

**How to use it:**

1. Download the file and rename it to `config.js`.
2. Open it in a text or JSON-aware editor.
3. Fill in your own wallet and API details for **both** `hyperliquid` and `hyperliquid#2` under the `exchanges` block — see the table below.
4. Place it in your Gunbot instance folder, replacing the existing `config.js`.
5. Start Gunbot. The pair `USDC-BTC` is preconfigured on both connections as a working example — swap it for your own pair before going live, keeping the same pair name on both connections (see [Why Pair Names Differ Between Setups](#why-pair-names-differ-between-setups) above).

**Fields to fill in per exchange connection** (repeat for both `hyperliquid` and `hyperliquid#2`):

| Field | What goes here |
|---|---|
| `key` | Your Hyperliquid API key |
| `secret` | Your Hyperliquid API secret |
| `walletAddress` | Your trading wallet address |
| `ethWallet` | Your origin wallet (ETH address) |
| `vaultAddress` | Only if trading through a vault — leave empty otherwise |

> ⚠️ **Note on the remaining fields:** `masterkey`, `mastersecret`, `passphrase`, `master_passphrase`, `clientId`, `privKey`, and `starkPrivateKey` are part of Gunbot's shared exchange schema across all supported exchanges — not every field is necessarily read by the Hyperliquid adapter. Change gunthy_wallet to your licensed wallet too.

Everything outside the `exchanges` block — the `pairs`, `strategies`, `bot`, `GUI`, and `ws` sections — is a working example and does not need to be touched to get started. Adjust `CAPITAL`, `CAPITAL_SHORT`, `TRADING_LIMIT`, `TRADING_LIMIT_SHORT`, and `LEVERAGE` to match your own account size before running it live.

---

## 🆕 30. Version History

### v1.3.16

Compound Profits proportional to your return on capital, Win Streak Trading Limit (experimental), Partial Close Auto Distance (experimental), SHORT exits fixed on Bitget and Bybit, Smart Rebalance after an emergency SHORT close, True Cost tiles on the SHORT pair, and clearer logs. See [What's New in v1.3.16](#-whats-new-in-v1316).

### v1.3.15

See [What's New in v1.3.16](#-whats-new-in-v1316) at the top of this page for the full list: HCM Smart Rebalance and Rebalance Waits For Signal, Confluence Entry Gate, S/R Direction Exit upgrades, SHORT partial and trailing parity, reliable Kill Position trailing, True Cost per leg everywhere, rebuilt Compound, Min Notional sizing, restart safety, new Protections and Fear & Greed tabs, and the Futures chart layout.

### v1.3.2

**Hedge management**
- **Trend-Aware Core Hedge** — an opt-in extra SHORT while the LONG is in confirmed drawdown, protected from the normal profit close while the trend stays bearish (Section 16)
- **Max Unhedged** (Block and Rebalance) with exit hold, corrections cap and a new **Unhedged Correction Cooldown** (Section 16)
- **Target Ratio Enabled** switch, and **Dynamic Ratio (Trend-Aware)** now follows `confluence` and `emadual`

**Exchanges**
- **dYdX v4** as a full Multi-Instance Hedge exchange, with limit-taker order handling and live Open Interest (Section 27)
- **Multi-slot connections** — several connections of the same exchange in one Gunbot instance, with automatic SHORT slave creation on the right one
- **Open Interest Guard** on AsterDex and dYdX v4, on top of Hyperliquid (Section 28)
- **Funding Rate Guard** on all six hedge exchanges, with the per-symbol funding interval read live on AsterDex, Bitget and Bybit, and each leg judged on its own funding direction (Section 15)

**Entries and re-entries**
- **SHORT OrderFlow parity** — in OrderFlow mode the SHORT re-enters exactly like the LONG, limited by Max Re-Entries per S/R Level and its capital (Section 17)
- **Favorable Scale-In** on both legs, with a profit window, a per-leg cap and an optional underwater mode for the SHORT (Section 17)
- **Re-Entry Reference** — re-entries can measure their distance from the last partial close (Section 17)
- **Entry Filter Profile** (`strict`, `balanced`, `rapid`) and the new `hedge_scalp_aggressive` preset (Section 31)
- **ROC filter Auto-Override** on the Confluence trend (Section 12)
- **Early GA recalibration** in one-directional markets (Section 4)
- **S/R upgrades:** 4h-only levels, and Direction Exit timeframe, minimum hold, imbalance mode and strict timeframe (Sections 5–6)
- **Weekend Mode `weekends-only`** for Institution Hours (Section 9)

**Exits and protection**
- **Trailing Exit Min Profit (%)** and **Kill Position Trail Activation** (Sections 13 and 17)
- **SHORT leg:** partial closes, partial close below entry, a Next Partial Close tile, and Stop After Full Close support
- **True Cost Basis per leg**, with True Cost / True uPnL tiles and TCB chart lines (Section 17)

**Sidebar**
- New tiles: Unhedged, Core Hedge, Next Partial Close (SHORT), Scale up / down, Funding Interval, True Cost and True uPnL per leg

### v1.2.0

- **AsterDex joins the hedge family** — full native hedge mode, same design as Bitget/Bybit: both legs trade off the same account and the same collateral, no separate wallets or partner exchanges to manage
- Live Funding Rate and cumulative funding P&L now reported for AsterDex
- Open Interest Guard (absolute notional and delta-window modes) now available on AsterDex, alongside Hyperliquid
- Wallet Balance accuracy pass — now reflects full account equity across all supported exchanges
- Trade-history feed accuracy pass — now reads the true exchange tape directly

### v1.1.7

- Full Hyperliquid multi-instance hedge support, with a dedicated Hedge Partner Exchange field
- Binance Futures cross-quote hedge, with a dedicated Hedge Partner Pair field
- Per-wallet isolation, so account data from one connection never leaks into the other
- Open Interest Guard for Hyperliquid — absolute notional and delta-window modes
- Order sizing correction for exchanges that require coin quantity instead of USD notional
- Wallet-disambiguated sidebar labels across multi-instance setups
- Cross-exchange safety abort to prevent cross-contamination when running multiple exchanges on one instance

For the full version-by-version changelog, check the [Telegram community](https://t.me/+xQtQ9Y4AOc9lZTNk).

---

## ⚡ 31. Entry Filter Profile — Configuring Entry Aggressiveness

*One dropdown that trades entry frequency for entry selectivity — without touching your capital limits, cooldowns, or DCA caps.*

**Entry Filter Profile** only applies when **Enable Orderflow Mode** is ON. It doesn't change your imbalance threshold, your warmup requirement, or any capital/cooldown/DCA cap — those always apply no matter which profile you pick. What it controls is a set of five *context filters* that sit on top of the core OrderFlow signal, deciding how much extra confirmation an entry needs before firing. It applies identically to LONG and SHORT.

### The Three Profiles

| Profile | Institution Hours | ATR Strength | ROC Momentum | Institutional Absorption | S/R Proximity |
|---|---|---|---|---|---|
| **`strict`** *(default)* | ✅ required | ✅ required | ✅ required | ✅ required | ✅ required |
| **`balanced`** | ✅ required | ✅ required | ✅ required | ❌ ignored | ❌ ignored |
| **`rapid`** | ❌ ignored | ❌ ignored | ❌ ignored | ❌ ignored | ❌ ignored |

- **`strict`** — the most selective setting, and the one that matches the strategy's default behavior. An entry needs full context confirmation across all five checks: it must be inside institution hours (or pass the scout-mode bar), the volatility regime must not be flagged as dead or extreme, momentum must not be decelerating, institutional absorption must confirm the move, and price must be near a validated S/R zone. This is the safest setting — fewer entries, but each one has cleared every available filter.

- **`balanced`** — relaxes the two structural filters (Institutional Absorption and S/R Proximity) while keeping the three timing/momentum filters (Institution Hours, ATR Strength, ROC Momentum). You'll get more entries than `strict`, mainly because you're no longer requiring price to be sitting right on a validated support/resistance zone or showing absorption — but the strategy still won't enter during a dead or extreme volatility regime, outside institution hours, or when momentum is fading. A reasonable middle ground if `strict` feels too conservative for your pair.

- **`rapid`** — every context filter is off. Entries fire on direction + imbalance threshold alone, the two things that are never optional. This is the highest entry frequency the strategy can produce, and also the least selective: you can get entries outside institution hours, during dead or extreme-volatility regimes, on decelerating momentum, with no absorption confirmation, and far from any S/R structure. `hedge_scalp_aggressive` ships with this profile pre-selected — use it (or set `rapid` manually) only if you specifically want maximum trade frequency and understand you're trading selectivity away to get it.

### Risk Framing

Moving from `strict` → `balanced` → `rapid` is a straight line from **fewer, more-confirmed entries** to **more, less-confirmed entries**. It doesn't make any single trade larger or more leveraged — your capital limits, leverage, and DCA caps are completely unaffected, exactly as the tooltip states. The risk it adds is behavioral: more entries taken with less context agreement means more entries that would have been filtered out by `strict`, which in choppier or thinner markets tends to mean a lower average win rate per entry, even though the total number of entries goes up.

**Practical guidance:**
- Start on `strict` on any new pair, especially anything other than majors (BTC, ETH, SOL).
- Try `balanced` if `strict` feels too quiet on a liquid pair you already trust.
- Reserve `rapid` (or `hedge_scalp_aggressive`) for pairs and conditions where you've already validated that the strategy performs well without the structural filters — not as a default starting point.

### How to activate

Set **Entry Filter Profile** directly in the Orderflow settings section (`strict` / `balanced` / `rapid`), or select the `hedge_scalp_aggressive` preset, which is identical to `hedge_scalp` with the profile pre-set to `rapid`.

---

## 🛍️ Get the Strategy, now only $499

Requires a valid **Gunbot license** (Ultimate, Defi or Unlimited).

> 🛒 **[Purchase Wick Magic Hedge](https://checkout.gunbot.com/crazymop/wmhedge)**

👉 **[Join the Telegram community:](https://t.me/+xQtQ9Y4AOc9lZTNk)**

No Gunbot license yet?  
→ [gunbot.com](https://gunbot.com/es)

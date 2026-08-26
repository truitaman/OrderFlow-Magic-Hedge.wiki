# 🌊 Wick Magic Hedge
**Hold both sides of the market simultaneously. Let HCM decide when the combined trade is done.**
*Simultaneous LONG + SHORT. Combined PnL control. Live ratio balancing. OrderFlow or Classic TA — bidirectionally.*

---

## 🔹 1. What is Hedge Mode?

Most futures trading is unidirectional: you pick a side — Long or Short — and you manage one position at a time. Hedge Mode is different. Exchanges like Bitget, Bybit, AsterDex, and Hyperliquid support holding a **Long and a Short on the same asset simultaneously**, tracked as two separate position entries (natively on Bitget/Bybit/AsterDex, or across two exchange connections on Hyperliquid — see the note below).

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

> **Note — Hyperliquid is architecturally different.** Everything above describes native hedge on Bitget, Bybit, and AsterDex, where both legs run on the same exchange connection. Hyperliquid has no native hedge mode — the SHORT leg lives on a **second exchange connection** (a second wallet) instead of a second pair on the same connection. See [Section 27 — Multi-Exchange Hedge Setups](#-27-multi-exchange-hedge-setups--binance-futures--hyperliquid-v117) for the Hyperliquid and Binance Futures setup flows.

---

## 🔹 3. OrderFlow Trading in Hedge Mode

Most trading strategies read **candles** — they look at where the price has been and try to predict where it goes next. OrderFlow is different. Instead of the past, it reads **what is happening right now** in the live market.

On Bitget, Bybit, AsterDex, and Hyperliquid, two live data sources are available:

### 📖 The Live Order Book

The order book is a real-time list of all pending Long (Bid) and Short (Ask) orders. When buyers significantly outnumber sellers by volume, the market has **bullish pressure**. When sellers dominate, there is **bearish pressure**.

Wick Magic Hedge calculates this as an **imbalance score** from -1 (pure selling pressure) to +1 (pure buying pressure). This is your core sniper signal — for both Long and Short entries.

- A bullish imbalance (positive) → LONG entry candidate
- A bearish imbalance (negative) → SHORT entry candidate

### 🔬 Public Trade History (PTH) & Tape Confirmation

The order book shows *pending* orders. The PTH shows orders that have *already executed* — real trades from the last 90 seconds. Wick Magic cross-checks order book imbalances with real executed volume. If the book looks bullish but the tape shows aggressive sellers, the entry is blocked.

### 🔄 True Bidirectional Logic — One Calibration for Both Sides

The key difference from a unidirectional bot: **one GA calibration serves both Long and Short entries**. The same trained buy/sell thresholds gate both sides. The bot does not need separate training for each direction — it uses the absolute imbalance score and applies it in the appropriate direction based on the current master tick.

- **Going Long:** Bullish OB imbalance (+). Fear hitting resistance. DCA when price drops.
- **Going Short:** Bearish OB imbalance (-). Fear hitting support. DCA when price rises.

---

## 🔹 4. The Machine Learning Engine

One of the most powerful parts of Wick Magic Hedge is that it **calibrates itself automatically** using a custom Genetic Algorithm (GA).

### What is a Genetic Algorithm?

Instead of hard-coding fixed entry thresholds, the algorithm continuously evolves them against real historical data for this specific pair — testing many candidates, keeping the best performers, and discarding the rest. The result is a calibrated buy/sell threshold that fits the pair's actual behavior, not a generic default.

This means on `USDT-ETH` the GA settles on a very different threshold than on `USDT-BTC`. No manual tuning needed. It recalibrates every 4 hours, or instantly if market volatility shifts significantly.

This means on `USDT-ETH` the GA might settle on `buyTh: 0.52` while on `USDT-BTC` it settles on `buyTh: 0.38`. No manual tuning needed. It recalibrates every 4 hours, or instantly if ATR volatility shifts significantly.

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

**Weighted Multi-Level Analysis**

Smart S/R Bias evaluates **all levels within proximity** and each one casts a weighted vote. Daily and confluent zones naturally dominate over minor period levels. The system also detects **contested zones** where long and short votes are roughly equal, and blocks entries in both directions until the picture clears.

**Break Confirmation**

A price crossing a zone is **not enough** to flip bias. The bot waits until **Break Confirmation Candles** have fully closed on the other side before considering the break confirmed. This prevents trading false breakouts.

**Rules applied to new entries only.** Rebuys and DCA into an existing position are never affected by Smart S/R Bias.

### 🔄 S/R Direction Exit

If the market structure shifts after you enter, **S/R Direction Exit** provides an early escape. When enabled, it monitors open positions against the live S/R bias and closes early if three conditions align:

1. **Wrong side detected** — weighted S/R bias says LONG but you're SHORT (or vice versa).
2. **Imbalance confirms the reversal** — live OrderFlow has flipped in the direction of the S/R bias.
3. **Position is small** — only fires for positions up to **Direction Exit Max Position (×)** times a single trade's margin.

The exit allows a configurable loss defined by **Direction Exit Max Loss (%)**. Default is 2% ROE — enough to escape most wrong-side entries within the first few candles of the reversal.

**Off by default.** In hedge mode specifically, this can close your SHORT leg the moment S/R bias flips toward LONG (or vice versa) — which is exactly what a directional bot wants, but may fight your hedge ratio if you're relying on both legs staying open. Leave it OFF unless you understand how an early one-sided close interacts with your HCM ratio guard and Dynamic Ratio settings.

**Direction Exit Timeframe** controls which S/R levels are allowed to trigger the exit:

| Setting | Reacts to | Use case |
|---|---|---|
| `all` *(default)* | Every detected level, including short-term ones | Fastest reaction, but a 5m-level flip can trigger a close |
| `long` | Only higher-timeframe context levels | Filters out intraday noise, reacts to real structural shifts |
| `daily` | Only daily levels | Most conservative — ignores everything except genuine daily structure changes |

Applies identically to both the LONG master and the SHORT slave. If the requested timeframe doesn't have enough data yet (e.g. a new pair with no daily history), the exit simply doesn't evaluate that tick — it never silently falls back to `all` and fires on the wrong timeframe.

---

## 🔹 7. Bull & Bear Trap Detection

Markets fake moves to liquidate high-leverage traders. A **bull trap** is a sharp push upward that quickly reverses. A **bear trap** is a sudden drop that quickly bounces back.

Wick Magic cross-checks the order book shape against the actual tape. If the book is showing one direction but real executed trades contradict it, the entry is blocked before you get caught in the fake move.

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

*Note: Exits, partial closes, and trailing stops are NEVER affected by Institution Hours. You always take profits 24/7.*

---

## 🔹 10. Cross-Exchange Signal Pair

*Trade on Bitget. Read the market on Binance Futures. Best of both worlds.*

**Signal Pair** and **Signal Exchange** let you point the OrderFlow engine at a different pair and exchange as its **data source**, while actual trades execute on your configured hedge exchange.

**How it works:**
1. Configure `Signal Pair: USDT-BTC` and `Signal Exchange: binanceFutures`.
2. On every strategy tick, the bot reads the **live order book** and **PTH tape** from Binance's `USDT-BTC` market via Gunbot's internal ledger.
3. All signal calculations — imbalance score, GA calibration, trap detection — run against Binance data.
4. The resulting buy/sell signal gates entries on your Bitget, Bybit, AsterDex, or Hyperliquid hedge positions.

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

The classifier is enabled in both `hedge_scalp` and `hedge_institutional` presets, and disabled in their `fast` variants (which prioritize entry frequency over selectivity).

**How to activate:** Enable **ATR Strength Classifier** in the Orderflow settings section.

### Sidebar

```text
📊 ATR Strength    📈 AVERAGE ×1.00    ← Healthy conditions. Normal trading.
📊 ATR Strength    🔥 REKT ×1.25       ← Extreme volatility. Thresholds raised.
📊 ATR Strength    💀 DEAD ×1.15       ← Market compressed. Slight selectivity.
```

---

## 📉 12. ROC Momentum Filter 

*Getting into a move just as it's dying is one of the most common entry mistakes in automated trading.*

The **ROC Momentum Filter** is a pre-entry gate that confirms momentum is alive before allowing an order through. If the move is fading, the bot waits for a fresh burst instead of chasing the tail.

This only applies to **new position entries** — DCA into an existing position is never affected.

The filter is enabled in both `hedge_scalp` and `hedge_institutional` presets, and disabled in their `fast` variants.

**How to activate:** Enable **ROC Momentum Filter** in the Orderflow settings section.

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

**Mode 1: Hard Stop (Kill Position Loss (USD))**

If unrealized PnL drops to or below the negative of **Kill Position Loss (USD)**, both positions close at market immediately.

**Mode 2: Trailing Stop (Enable Trailing Stop)**

Tracks the **peak uPnL** during the position. If uPnL drops more than **Trail Distance (USD)** below that peak, the kill fires.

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

### Circuit Breaker — Daily Loss Protection

Accumulates realized PnL across all closes and Kill Position exits during the day. If daily losses exceed **Circuit Breaker — Max Daily Loss %** of **Total Capital**, all new entries — both OrderFlow and TA, both LONG and SHORT — are blocked until UTC midnight.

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

The receiving side is never blocked — funding is a tailwind, not a cost.

### The Guard Parameters

**Enable Funding Rate Guard** — master switch.
**Max Annualized Funding Rate (%)** — threshold in annualized %. Both exchanges normalize to APR for fair comparison:
- Bitget/Bybit (1h settlement): `rate × 24 × 365 × 100`

**New Entries Only** — when enabled, the guard only blocks brand-new position opens (no existing position). DCA into an existing position is allowed even if funding exceeds the threshold. Default ON in all presets.

### Sidebar

```text
💸 Funding Rate         🟢 -0.0028% / 1h    ← negative, shorts pay
🛡️ Funding Guard (LONG) ✅ CLEAR (24% APR)  ← LONG receives, never blocked
🛡️ Funding Guard (SHORT) ⚠️ BLOCKED (24%)   ← SHORT pays, new entries blocked
```

### Interpreting Funding in Hedge Mode

High positive funding means the market is heavily long-biased. Your Short side earns this payment every hour. As a hedge trader, extremely positive funding is often a signal to **increase your Short exposure** — you're being paid to hedge. Conversely, deeply negative funding is a signal to weight the Long side more.

The HCM **Dynamic Ratio (Confluence)** feature can automate this rationale (see Section 16).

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

### 🧠 Dynamic Ratio (Confluence)

When **Dynamic Ratio (Confluence)** is enabled, the target ratio shifts automatically based on the Confluence Scoring engine:

- **Bullish bias confirmed** → target ratio ×1.3 (allows LONG to run larger relative to SHORT)
- **Bearish bias confirmed** → target ratio ×0.7 (compresses the LONG side, lets SHORT grow)

This means the strategy leans into directional conviction rather than enforcing a rigid 2:1 at all times. On a strongly bullish day, the L/S guard allows a heavier long bias without triggering the block. On a confirmed bearish day, the short side is allowed more room to scale.

Requires **Institutional Trend Engine** = `confluence`. This is the default mode in all presets.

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

**`block` vs `rebalance` is a philosophy choice, not a technical one.** `block` only ever reacts to what the market gives it — if no SHORT signal ever fires, the gap can stay open indefinitely, but every entry the strategy makes is still signal-driven. `rebalance` guarantees the gap gets closed, but to guarantee that, the corrective entries on the undersized leg **do not wait for a favorable signal** — they fire purely to satisfy the gap requirement. In a strong one-directional move, that can mean opening the undersized leg at a price that looks bad in isolation. This is the deliberate trade-off of choosing a hard gap ceiling over a signal-gated one — neither choice is wrong, they optimize for different things.

**Hold Short or Long Exit if Unhedged** closes the other half of the loop. Without it, a normal exit (trailing stop, profit target, OrderFlow signal) on the *smaller* leg would fire freely — and since closing the smaller leg always widens the gap further, you could sail straight through your own limit at the exact moment you're trying to protect against it. With this enabled, that specific exit is held back if — and only if — closing it would push the gap back over your limit. It does not matter which leg is bigger; whichever leg is currently the deficient one gets this protection. Closing the **larger** leg is never restricted, since that always narrows the gap and remains your escape valve in every scenario. True emergency exits — liquidation risk, Kill Position, HCM Profit Target / Drawdown Stop / Cycle Age — always execute regardless of this setting; only the four "normal" exit paths are subject to the hold.

A built-in safety cap limits how many corrective entries `rebalance` can fire before pausing for manual review, configurable via **Max Corrections Per Cycle** — it resets automatically once the gap comes back under control, so a wide but genuinely resolving gap is never left permanently capped.

**Choosing a configuration for your situation:**

- **"I just want a hard ceiling on directional risk, nothing automatic."** → `block`, with a generous TL multiple (4–6× your Trading Limit) so it only engages on genuine extremes rather than normal DCA breathing room. Leave Hold Exit **on** so exits can't blow through the ceiling you just set.
- **"I want the book to stay close to neutral at all times, and I accept the entry-quality trade-off."** → `rebalance`, with a tighter TL multiple (2–3×). This is the closer-to-market-maker posture — understand that it will sometimes open the undersized leg into a move that hasn't shown any exhaustion yet.
- **"I only care about the absolute gap, the proportional ratio doesn't matter to me."** → Turn **Target Ratio Enabled** off, keep Max Unhedged in whichever mode you prefer. The two guards are fully independent — disabling one doesn't touch the other.
- **"My two legs run on very different Trading Limits (asymmetric capital across wallets)."** → The gap threshold always uses your *larger* configured Trading Limit as the unit, so you don't need to do this math yourself — just pick the TL multiple that matches how much absolute drift you're willing to tolerate in dollar terms.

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
4. **HCM SHORT block is clear** — the L/S ratio guard is not blocking short entries
5. In OrderFlow mode: **bearish imbalance** (below the calibrated sell threshold)

When these align, the master calls `shortOpen()` on the SHORT pair — a `sellMarket` order for **Short Trade Size Per Entry** USD notional.

### SHORT DCA

When the SHORT position is open and price moves **against** it (price rises), the SHORT DCA fires:

```
if price has risen ≥ DCA Drop (%) × (short_dca_count + 1) from SHORT entry price
→ add another SHORT entry
```

The DCA fires up to **Max DCA Trades** times. It does not fire while the trailing stop is active (to avoid adding to a position that is about to close).

### SHORT Trailing Stop

The SHORT trailing stop works inversely to the LONG:

- **Activation:** SHORT ROE % reaches **Minimum Profit to Exit (%)**
- **Safety check:** The calculated stop level must be *below* the entry price before activating. At high leverage, ROE can trigger before the move is large enough to place a sensible stop — the guard prevents placing a stop that would lock in a loss.
- **Tracking:** As price falls (profitable for SHORT), the trailing stop level *follows price down* — it can only decrease, never increase.
- **Trigger:** If price bounces back above the stop level, the SHORT closes at market.

The trail distance is ATR-based (using the same Elastic Trailing system as the LONG): `max(MIN_TRAIL, min(MAX_TRAIL, ATR/price × 100))`.

### SHORT Gain Close

If SHORT ROE % reaches **Target ROE (%)** *without* triggering the trailing stop first (e.g., the move was sudden and the minimum profit threshold was never hit), a direct `GAIN` close fires.

### Close Pending Guard

Bitget and Bybit websocket data can lag 30–60 seconds when confirming a position closure. Without protection, the trailing stop could re-activate on the next tick using stale position data. The close pending guard blocks re-activation for `2 × candle_period` after a close is sent, then clears automatically when the exchange confirms qty = 0.

### What You See on the SHORT Chart

The SHORT pair shows its own sidebar (position, ROE, uPnL, trail stop, target exit price, liq price, funding, wallet), plus:
- **S/R lines** copied from the LONG master's computed levels
- **Trail stop line** drawn as a chart line when active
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

Combined with **Dynamic Ratio (Confluence)** in HCM, the same score also influences the L/S exposure ratio — high bull confidence allows the LONG side to run proportionally larger, high bear confidence compresses it.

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
| **Confluence: Use VWMA** | `false` | Enable an additional volume-weighted component in the scoring. Off by default. |
| **Confluence: HTF Weight** | `1.5` | How much the higher-timeframe bias dominates the score. Higher = HTF has more say. |
| **Confluence: Fast EMA** | `9` | Fast EMA period. |
| **Confluence: Slow EMA** | `21` | Slow EMA period. |
| **Confluence: Trend EMA** | `55` | Macro EMA period. |

---

## 🔹 19. Margin & Compound Profits

### Native Exchange Telemetry

Wick Magic Hedge reads raw WebSocket data from Bitget, Bybit, AsterDex, and Hyperliquid. It knows your exact **Account Margin Usage**, **Unrealized PnL**, and **accumulated funding fees** for both LONG and SHORT positions directly from the exchange adapters. What you see in the sidebar is your true net profitability — not guessed math.

### Compound Profits

Trade Size adjusts automatically based on cumulative realized PnL. Every time a full cycle closes, the bot calculates the net PnL and adds it to a running offset applied to your Trade Size.

- **Winning cycle:** Next entries are slightly larger.
- **Losing cycle:** Next entries shrink to protect capital.

(Hard floor at 25% of base size to prevent infinite shrinking.)

**Compound Profits** (OrderFlow mode) and **Compound Profits (Classic TA)** are separate controls. Only one can be active at a time — the strategy auto-selects based on whether **Enable Orderflow Mode** is ON or OFF.

---

## 🔹 20. Dump & Pump Protection & Elastic Exits

In hedge mode, adverse moves affect one side of the position. The protection logic fires for the side being threatened:

**Dump & Pump Protection** (for LONG): during a confirmed bearish orderbook move, the profit floor is temporarily lowered (e.g. to 0.4%), allowing rapid-fire partial exits before the dump deepens. Symmetrically, **pump protection** applies to SHORT: a confirmed bullish move triggers faster partials to reduce SHORT exposure.

> ⚠️ Hard rule: the position must still be **in profit** (price on the correct side of Break Even) before any exit fires — unless **Allow Partial Close Below Entry** is enabled.

**Elastic Trailing:** Dynamically widens the trailing stop during high volatility (so you don't get wicked out) and tightens it when the market slows down (to lock in gains). Applies to LONG exits. The SHORT position uses its own separate trailing logic.

---

## 🔹 21. Auto-ATR DCA (Dynamic DCA Spread)

Instead of guessing fixed percentage drops for DCA (**Re-Entry DCA Spread (%)**), Wick Magic Hedge can look at the **Average True Range (ATR)**.

- High volatility? DCA spread widens automatically to catch deeper wicks.
- Low volatility? Spread tightens to keep accumulating in a tight range.

For hedge mode, this applies to the LONG DCA in Classic TA mode — when **Use Orderflow** is enabled, LONG re-entries switch entirely to the OrderFlow rebuy engine and this classic DCA ladder goes fully inactive for the LONG side (see the note in Section 23 for the SHORT-side exception).

Enable via **Re-Entry DCA: Auto Spread**. Map it to the `long` timeframe to ensure your DCA net is cast at realistic volatility extremes for the pair's 4h structure.

---

## 🔹 22. Hedge Presets

Wick Magic Hedge ships with **6 hedge profiles**, **2 single-direction profiles**, and a full manual mode. Every profile auto-configures timeframes, profit targets, trailing behavior, session gating, filters, and internal tuning — while always preserving your personal settings: **Total Capital**, **Trade Size Per Entry**, **Short Trade Size Per Entry**, **Leverage**, **Position Direction**, **Entry Cooldown**, **Compound Profits**, **Max Annualized Funding Rate (%)**, and all HCM parameters are **never overwritten** by a preset switch.

> **All hedge presets share these base defaults:**
> - **Institutional Trend Engine:** `confluence`
> - **Enable Funding Rate Guard:** ON, **Side-Aware Mode:** ON
> - **New Entries Only:** OFF (DCA into existing positions always allowed)
> - **Enable Liquidation Guard:** ON (20% buffer)
> - **Institutional Trend Timeframe:** `long` (4h context)
> - **Confluence: Use VWAP:** ON

### How Presets Work

Select a **Strategy Preset** from the dropdown. The engine applies it once, then locks — any manual change you make afterward is yours and won't be overwritten unless you switch to a different preset. Switching mid-run is fully supported.

---

### Hedge Profiles

### `hedge_scalp`

Fast entries on a 5-minute candle with 4-hour confluence context. The 24/7 workhorse — no session gating, no weekend restriction.

- Institution Hours: **OFF** — runs 24/7 with no time-based restriction
- ATR Strength Classifier: **ON**
- ROC Momentum Filter: **ON**
- Confluence Min Score: **5**
- Trailing: 0.5% base, 0.3%–2% elastic range
- DCA: 1% spacing, up to 2 re-entries
- Partial closes: **OFF**

---

### `hedge_scalp_fast`

Same 5-minute candle, tighter targets, higher re-entry count. Designed for short holds and faster turnover.

- Institution Hours: **OFF** — 24/7, no weekend restriction
- ATR Strength Classifier: **ON**
- ROC Momentum Filter: **ON**
- Confluence Min Score: **5**
- Gain: **0.5%**, Min Profit: **0.4%**, Min Close Profit: **0.3%**
- Trailing: **0.4%** base, 0.15%–1% elastic range
- DCA: 0.5% spacing, up to **3** re-entries
- S/R Proximity: **1.0%** (same as Scalp)
- Partial closes: **ON**

---

### `hedge_scalp_aggressive`

Identical to `hedge_scalp` in every parameter — same candle, same targets, same trailing, same DCA — except **Entry Filter Profile** is set to `rapid` instead of `strict`. Position size, capital, leverage, and cooldown are all unchanged. This preset exists purely to trade `hedge_scalp` with a higher entry frequency by relaxing the context filters on new entries. See [Section 31 — Entry Filter Profile](#-31-entry-filter-profile--configuring-entry-aggressiveness) for exactly what changes and the risk trade-off.

---

### `hedge_institutional`

Higher-conviction entries on a 15-minute candle with 4-hour context. Session-gated — full block outside institutional hours.

- Institution Hours: **ON, full block mode** outside 7–21 UTC — no entries outside session
- Weekend Mode: **weekends-only** (session rules apply on weekends)
- ATR Strength Classifier: **ON**
- ROC Momentum Filter: **ON, stricter threshold** (min 0.3%)
- Confluence Min Score: **6**
- Wider DCA spacing (1.5%), wider trailing (0.75%–3%), higher gain target (1.8%)
- Partial closes: **ON**
- Dump/Pump protection: **ON**

---

### `hedge_institutional_fast`

Same 15-minute candle as Institutional, tighter targets, scout mode outside session.

- Institution Hours: **ON, scout mode** (not full block) outside 7–21 UTC
- Weekend Mode: **weekends-only**
- ATR Strength Classifier: **ON**
- ROC Momentum Filter: **ON**
- Confluence Min Score: **6**
- Gain: **1.4%**, Trailing: 0.5% base, 0.3%–2% range
- DCA: 1% spacing, up to **2** re-entries
- Partial closes: **ON**
- Dump/Pump protection: **ON**

---

### HMB Variants

HMB variants are identical to their base profiles but with **Dynamic Ratio (Confluence)** active. This lets the HCM ratio guard shift automatically with market direction — bullish bias allows LONG to run 1.3× heavier, bearish bias compresses it to 0.7×.

Use HMB presets when you want the strategy to lean directionally in addition to hedging. Requires HCM parameters to be configured (at minimum: **Target Long/Short Ratio** and **Ratio Tolerance**).

> **All HMB presets:** HEDGE_DYNAMIC_RATIO = ON. All other parameters identical to the base preset.

### `hedge_scalp_hmb`

Clone of `hedge_scalp` with Dynamic Ratio (Confluence) enabled.

### `hedge_scalp_fast_hmb`

Clone of `hedge_scalp_fast` with Dynamic Ratio (Confluence) enabled.

---

### Single-Direction Profiles

For exchanges that do not support hedge mode at all — native or cross-quote (dYdX v4, Kraken Futures, BYDFi). These profiles use the full OrderFlow engine but manage one position at a time. HCM, SHORT slave coordination, and Short Trade Size Per Entry are not used.

> Binance Futures is no longer in this category as of v1.1.7 — it runs full hedge mode via the cross-quote topology. See [Section 27](#-27-multi-exchange-hedge-setups--binance-futures--hyperliquid-v117).

### `orderflow_scalp_fast`

5-minute candle, 1-hour context. SuperTrend direction engine. Tight targets for short holds.

- PERIOD: 5m, PERIOD_LONG: 60 (1h)
- Gain: 0.9%, Min Profit: 0.6%, Trailing: 0.35% base, 0.20%–1.5%
- Institutional Trend Engine: **supertrend**
- Institution Hours: OFF
- ATR Strength / ROC Filter: OFF

### `orderflow_institutional_fast`

15-minute candle, 1-hour context. SMA200 direction engine.

- PERIOD: 15m, PERIOD_LONG: 60 (1h)
- Gain: 1.4%, Min Profit: 0.8%, Trailing: 0.5% base, 0.30%–2.0%
- Institutional Trend Engine: **sma200**
- Institution Hours: ON, scout mode
- ATR Strength / ROC Filter: OFF
- Partial closes: ON, Dump protection: ON

---

### Manual Mode

### `customized`

Full manual control. All parameters are user-defined. The engine only fills missing keys and normalizes types but never overwrites your settings.

---

### Preset Comparison Table

| Setting | Scalp | Scalp Fast | Institutional | Inst. Fast |
|---|---|---|---|---|
| **Candle Period** | 5m | 5m | 15m | 15m |
| **Long TF** | 4h | 4h | 4h | 4h |
| **Target ROE (%)** | 1.2 | 0.5 | 1.8 | 1.4 |
| **Min Profit to Exit (%)** | 0.9 | 0.4 | 1.2 | 0.8 |
| **Min Close Profit (%)** | 0.7 | 0.3 | 0.8 | 0.6 |
| **Trailing (%)** | 0.5 | 0.4 | 0.75 | 0.5 |
| **Min Dynamic Trail (%)** | 0.3 | 0.15 | 0.4 | 0.3 |
| **Max Dynamic Trail (%)** | 2.0 | 1.0 | 3.0 | 2.0 |
| **DCA Spacing (%)** | 1.0 | 0.5 | 1.5 | 1.0 |
| **Max DCA Trades** | 2 | 3 | 2 | 2 |
| **Entry Cooldown (candles)** | 2 | 2 | 3 | 4 |
| **Institution Hours** | OFF | OFF | ON (full) | ON (scout) |
| **Weekend Mode** | full | full | weekends-only | weekends-only |
| **ATR Strength Classifier** | ON | ON | ON | ON |
| **ROC Momentum Filter** | ON | ON | ON | ON |
| **Confluence Min Score** | 5 | 5 | 6 | 6 |
| **Dump/Pump Protection** | OFF | OFF | ON | ON |
| **Enable Partial Close** | OFF | ON | ON | ON |
| **S/R Proximity (%)** | 1.0 | 1.0 | 0.8 | 0.8 |
| **Dynamic Ratio (HCM)** | OFF | OFF | OFF | OFF |

> **HMB variants** (`hedge_scalp_hmb`, `hedge_scalp_fast_hmb`): identical to Scalp and Scalp Fast respectively, with **Dynamic Ratio = ON**.

**How to read this table:**
- **Scalp vs Institutional**: Institutional uses 15m candles, full-block Institution Hours, wider targets, and stricter ROC filter minimum.
- **Standard vs Fast**: Fast variants use tighter profit targets for shorter hold times. Scalp Fast allows 3 DCA re-entries vs 2 for standard Scalp.
- **HMB variants**: same parameters as the base, adds HCM ratio auto-scaling with market bias.
- **orderflow_scalp/institutional_fast**: single-direction mode, SuperTrend/SMA200 direction — no HCM, no SHORT management.

## 🔹 23. Editor Settings Reference

Below are all configurable parameters organized by GUI section. **GUI labels** shown — these are the exact names you see in the Gunbot editor.

### Preset Configuration

| Parameter | Default | Description |
|---|---|---|
| **Strategy Preset** | `hedge_scalp` | Choose a preset: `hedge_scalp`, `hedge_scalp_fast`, `hedge_institutional`, `hedge_institutional_fast`, or `customized`. See Section 22 for full comparison. |
| **Total Capital (USD)** | `1000` | Total margin budget for this pair. Preserved across preset switches. |
| **Trade Size Per Entry (USD notional)** | `25` | Notional USD for each LONG entry. Preserved across presets. |
| **Min Notional (USD) — Compound Guard** | `0` | Minimum USD notional the exchange accepts for futures orders. Only active when **Compound Profits** is ON. If the compound floor drops the effective Trade Size below this value, the order is blocked and logged instead of failing silently on the exchange. Set to the exchange minimum for your pair (e.g. `70` for BTC/Bybit at ~$62k: minQty 0.001 × $62k). Leave at `0` to disable. |
| **Short Trade Size Per Entry (USD notional)** | `25` | Notional USD for each SHORT entry. Set independently for asymmetric exposure. Preserved across presets. |
| **Compound Profits** | `false` | Auto-adjust Trade Size after each completed cycle based on realized PnL (OrderFlow mode). Floor at 25% of base. |
| **Warmup Sampling** | `true` | Block new OrderFlow entries until enough GA calibration samples collected (120–180). |
| **Compound Profits (Classic TA)** | `false` | Same as Compound Profits but for the Classic TA branch. |

### Essential Strategy Settings

| Parameter | Default | Description |
|---|---|---|
| **Position Direction** | `auto` | `long`, `short`, or `auto` (direction set by Institutional Trend, that´s the recommended parameter). |
| **Candle Period (min)** | `5` | Main candle timeframe in minutes: 3, 5, 15, 30, 60. |
| **Candle Period (long)** | `240` | Long timeframe for trend filter and S/R: 60, 120, 240, 360, 480, 720, 1440. |
| **Candle History Length** | `400` | Candles to fetch for indicator calculations. |
| **Ignore Trades Before** | `0` | Timestamp to skip historical trading data. |
| **Open Positions Enabled** | `true` | Allow or disable opening new LONG/SHORT positions. |
| **Close Positions Enabled** | `true` | Allow or disable closing LONG/SHORT positions. |
| **Stop After Full Close** | `false` | After full close, don't open a new LONG/SHORT. |
| **Entry Cooldown (candles)** | `3` | Minimum candles between LONG entries. Also applies to SHORT entries. |

### Trend & Direction

| Parameter | Default | Description |
|---|---|---|
| **⭐ Enable Institutional Trend** | `true` | Replaces SuperTrend AUTO logic with a configurable macro method. Only applies when Position Direction is `auto`. |
| **Institutional Trend Engine** | `confluence` | Macro bias method: `sma200`, `smacross`, `supertrend`, `emadual`, or `confluence` (multi-confirmation scoring engine, recommended for hedge). |
| **Institutional Trend Timeframe** | `long` | Timeframe for the indicator: `period`, `long`, `daily`. |
| **Enable Trend Shield (Entry Gate)** | `false` | Block entries when trend signals oppose the position direction. This is an entry gate, not a direction selector. |
| **Trend Shield Engine** | `supertrend` | Engine for Trend Shield: `supertrend`, `sma200`, `confirm`. |
| **SuperTrend Period** | `10` | ATR period for SuperTrend. |
| **SuperTrend Multiplier** | `3` | ATR multiplier for SuperTrend. |
| **Confluence Min Score** | `5` | Minimum score (2–9) to commit to a direction. Higher = fewer direction flips. |
| **Confluence: Use VWMA** | `false` | Add VWMA component to confluence scoring. |
| **Confluence: HTF Weight** | `1.5` | Weight multiplier for the HTF SuperTrend vote in scoring. |
| **Confluence: Fast EMA** | `9` | Fast EMA period for ribbon component. |
| **Confluence: Slow EMA** | `21` | Slow EMA period for ribbon component. |
| **Confluence: Trend EMA** | `55` | Macro EMA period for ribbon component. |

### Futures Safety

| Parameter | Default | Description |
|---|---|---|
| **Leverage** | `3` | Leverage multiplier. Range: 1–50. |
| **Enable Liquidation Guard** | `true` | Emergency-close both positions if price nears liquidation. |
| **Liquidation Buffer (%)** | `20` | Trigger at this % distance from liquidation price. Range: 2–50%. |
| **Keep Minimum Position** | `false` | Always keep a minimum position size after partial closes. |
| **Keep Min Value (USD notional)** | `0` | Minimum position notional to preserve. |
| **Enable Kill Position (uPnL Stop)** | `false` | Emergency exit based on unrealized PnL. Closes LONG and SHORT simultaneously when triggered. |
| **Enable Trailing Stop** | `false` | Tracks peak uPnL. Fires if uPnL drops more than Trail Distance below that peak. |
| **Kill Position Loss (USD)** | `100` | Hard stop threshold: close if uPnL ≤ -$X. Range: 10–1000. |
| **Trail Distance (USD)** | `50` | Trail distance from peak uPnL. Range: 5–500. |
| **Kill Position Take Profit (USD)** | `0` | Flat USD take profit. Close if uPnL ≥ +$X. 0 = disabled. Range: 0–1000. |
| **Kill Position Mode** | `USD` | `USD` = fixed thresholds. `ATR` = dynamic: multiplier × ATR × position_qty. |
| **KP ATR Hard Stop Multiplier** | `2.2` | ATR mode: hard stop = this × ATR × qty. Range: 0.5–5. |
| **KP ATR Trail Distance Multiplier** | `1.4` | ATR mode: trail distance = this × ATR × qty. Range: 0.2–4. |
| **KP ATR Take Profit Multiplier** | `0` | ATR mode: take profit = this × ATR × qty. 0 = disabled. Range: 0–6. |
| **Circuit Breaker — Max Daily Loss %** | `0` | Daily realized PnL circuit breaker. Blocks ALL entries (LONG and SHORT) until midnight UTC when threshold is breached. 0 = disabled. Range: 0–20. |
| **Enable Absolute OI Guard** | `false` | Hyperliquid and AsterDex, both LONG and SHORT. Blocks new entries (and DCA, unless OI Guard: Entry Only is on) when the coin's total market-wide Open Interest notional exceeds Max OI Notional (USD). See Section 28. |
| **Max OI Notional (USD)** | `0` | Absolute OI ceiling for the guard above. 0 = disabled. |
| **Enable OI Delta Guard** | `false` | Hyperliquid and AsterDex, both LONG and SHORT. Blocks new entries (and DCA, unless OI Guard: Entry Only is on) when Open Interest has moved more than Max OI Delta (%) within the trailing window. See Section 28. |
| **Max OI Delta (%)** | `25` | Maximum allowed Open Interest change within the delta window before blocking. |
| **OI Delta Window (min)** | `15` | Trailing window, in minutes, for the OI Delta Guard. |
| **OI Guard: Entry Only** | `false` | When on, both OI guards above only block brand-new entries — DCA into an existing position is always allowed. When off (default), an active guard blocks new entries and DCA alike. |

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
| **Target Ratio Enabled** | `true` | Turns the L/S Ratio Guard on or off. When disabled, new entries are never blocked by ratio — pairs with the row below if you only want the absolute-gap guard active. |
| **Target Long/Short Ratio** | `2.0` | Target ratio of LONG notional to SHORT notional. 2.0 = LONG is 2× SHORT. Options: 0.5–3.0. |
| **Ratio Tolerance** | `0.5` | How far the actual ratio can deviate from target before blocking entries. ±0.5 absolute. Options: 0.2–1.0. |
| **Rebalance TL Multiplier** | `1.5` | When ratio imbalance detected, the under-exposed side uses this multiplier on its Trade Size. Options: 1.0–3.0. |
| **Dynamic Ratio (Confluence)** | `false` | Adjust target ratio dynamically based on confluence scores. Bullish bias: ×1.3. Bearish: ×0.7. Requires Institutional Trend Engine = confluence. |
| **Max Unhedged Mode** | `off` | `off` disables the guard. `block` pauses entries/DCA on the oversized leg once the absolute gap exceeds the limit. `rebalance` also opens gradual size on the undersized leg to close the gap. See Section 16 for the full explanation and configuration examples. |
| **Max Unhedged (TL)** | `5` | Maximum allowed gap between LONG and SHORT notional, expressed in multiples of your largest configured Trading Limit. Only used when Max Unhedged Mode is not `off`. |
| **Hold Short or Long Exit if Unhedged** | `true` | Holds back a normal exit (trailing stop, profit target, OrderFlow signal) on whichever leg is currently deficient, if closing it would push the gap over your limit. Never restricts closing the larger leg. Emergency exits are always exempt. |
| **Max Corrections Per Cycle** | `10` | Safety cap on how many corrective orders Rebalance mode can fire in a single hedge cycle. Resets automatically once the gap drops back under control. Raise it if your gaps tend to run wide. |
| **Max Cycle Hours** | `0` | Show sidebar warning when the current hedge cycle (both sides open) has run longer than this. 0 = disabled. |
| **Force Close on Max Age** | `false` | When enabled and Max Cycle Hours exceeded, force-close both sides and restart. When disabled, show warning only. |

### Orderflow Mode

| Parameter | Default | Description |
|---|---|---|
| **Enable Orderflow Mode** | `true` | Master switch for live OB imbalance and tape analysis. |
| **Signal Pair** | *(empty)* | Pair to use as OrderFlow signal source. Must be cycling in Gunbot. Leave empty to use the trading pair. |
| **Signal Exchange** | *(empty)* | Exchange to read Signal Pair data from. Leave empty for same exchange. |
| **Allow Orderflow Re-Entry** | `true` | Allow OrderFlow to add to LONG position (DCA) when signal confirms. |
| **Re-Entry DCA Spread (%)** | `0.5` | Required % move against LONG before DCA allowed. Range: 0–3%. |
| **Re-Entry DCA: Auto Spread** | `true` | Compute DCA spread automatically from ATR. |
| **Re-Entry DCA: Auto Spread Timeframe** | `long` | Timeframe for ATR-based auto DCA: `period`, `long`, `daily`. |
| **Re-Entry Scale Spread (%)** | `0` | Scale up into LONG profit (0 = disabled). Range: 0–3%. |
| **Exit: Extreme Bull Block** | `0.9` | Block LONG exit if bullish imbalance is too strong. Range: 0.5–1.0. |
| **Exit: Extreme Bear Block** | `-0.9` | Block SHORT exit if bearish imbalance is too strong. Range: -1.0 to -0.5. |
| **PTH Tape Confirmation** | `true` | Use Public Trade History as second-layer confirmation. |
| **Institutional Absorption** | `true` | Detect institutional absorption patterns. |
| **Orderbook Depth** | `10` | Orderbook levels to scan for imbalance. Range: 1–30. |
| **Volatility Percentile Gate** | `0` | Raise thresholds when ATR exceeds this percentile. 0 = disabled. Range: 0–99. |
| **Vol Gate Lookback (candles)** | `100` | Candles for ATR percentile history. Range: 20–500. |
| **Vol Gate Threshold Multiplier** | `1.5` | When gate active, thresholds multiplied by this. Stacks with ATR Strength Classifier. Range: 1–3. |
| **Vol Gate Timeframe** | `period` | ATR timeframe for Vol Gate: `period`, `long`, `daily`. |
| **Dump/Pump Protection** | `false` | Lower profit floor during confirmed adverse OB pressure for faster partial exits. |
| **Exit: Ignore All OF Conditions** | `false` | Bypass all OF exit conditions. Exits fire on profit target and trailing only. |
| **Entry Filter Profile** | `strict` | How much context confirmation entries require: `strict`, `balanced`, or `rapid`. See Section 31 for the full risk gradient. |

### ATR Strength Classifier (Orderflow)

| Parameter | Default | Description |
|---|---|---|
| **ATR Strength Classifier** | `false` | Enable ATR regime classification. Raises entry thresholds in extreme low and high volatility states (dead and rekt). |
| **ATR SMA Period** | `50` | Number of candles to use for ATR SMA calculation. The ratio of current ATR to this SMA determines the regime. Range: 10–200. |

### ROC Momentum Filter (Orderflow)

| Parameter | Default | Description |
|---|---|---|
| **ROC Momentum Filter** | `false` | Block new LONG and SHORT entries when candle momentum is decelerating. Applies to fresh entries only — not DCA. |
| **ROC Candle Span** | `1` | Number of candles over which each ROC value is calculated (close[now] vs close[now-span]). Range: 1–5. |
| **ROC Lookback Bars** | `3` | Number of consecutive ROC values to check for deceleration. Range: 2–6. |
| **ROC Min Magnitude %** | `0.2` | Minimum peak ROC % required for the filter to fire. Ignores micro-movements below this threshold. Range: 0–2%. |

### Smart S/R Bias

| Parameter | Default | Description |
|---|---|---|
| **S/R Confluence** | `true` | Enable multi-timeframe S/R. Daily levels always included. |
| **S/R Proximity (%)** | `1` | How close price must be to an S/R level for entry. Range: 0.1–5%. |
| **S/R Confluence Zone (%)** | `1` | Max gap between timeframe pivots to merge into one zone. Range: 0.1–5%. |
| **Allow 4h-Only S/R Levels** | `false` | Accept standalone 4H-TF levels even without multi-TF overlap. |
| **Enable Smart S/R Bias** | `true` | Gate direction based on nearby S/R zones. Near support → LONG only. Near resistance → SHORT only. |
| **Break Confirmation Candles** | `3` | Candles that must close past a zone to confirm a break. Options: 1–10. |
| **Max Re-Entries per S/R Level** | `2` | Maximum re-entries at the same S/R level before waiting for the next zone. Range: 0–10. |
| **S/R Direction Exit** | `false` | Early exit when position contradicts S/R bias and imbalance has flipped. Small positions only. In hedge mode, this can close a leg early — see Section 6. |
| **Direction Exit Timeframe** | `all` | Which S/R timeframes the exit reacts to: `all`, `long`, or `daily` (most conservative). See Section 6. |
| **Direction Exit Max Position (×)** | `2` | Max position size (× single trade margin) for Direction Exit to fire. Range: 1–5. |
| **Direction Exit Max Loss (%)** | `2` | Max ROE loss tolerated for Direction Exit. Range: 0.5–10%. |

### Institution Hours (Orderflow)

| Parameter | Default | Description |
|---|---|---|
| **Enable Institution Hours** | `true` | Session gating for both LONG and SHORT entries. |
| **Dead Zone Mode** | `scout` | Off-hours behavior: `scout` (raised thresholds) or `block` (no entries). |
| **Weekend Mode** | `weekends-only` | Weekend behavior: `scout`, `block`, or `full` (normal trading). |
| **Session Start (UTC hour)** | `7` | Hour when full-power trading begins. |
| **Session End (UTC hour)** | `21` | Hour when full-power trading ends. |
| **Scout: OF Threshold Multiplier** | `1.4` | Entry threshold multiplier in scout mode. Range: 1.0–2.5. |
| **Scout: Require Absorption** | `true` | Require institutional absorption in scout mode. |
| **Scout: Require Volume** | `true` | Require above-average volume in scout mode. |
| **Scout: Volume Multiplier** | `1.3` | Volume must be ≥ this × average in dead zone. Range: 1.0–3.0. |

### Profit Taking Settings

| Parameter | Default | Description |
|---|---|---|
| **Profit Target Mode** | `price` | How targets calculate: `price` (% from break-even) or `roe` (return on equity). |
| **Minimum Profit to Exit (%)** | `0.9` | Minimum profit before any LONG full close. Also: SHORT trailing activation threshold. |
| **Target ROE (%)** | `1.2` | LONG profit target. Also: SHORT gain close threshold. |
| **Partial Close Min ROE (%)** | `0.7` | Minimum profit to allow a partial LONG close. |
| **Enable Partial Close** | `false` | Allow reducing LONG position size before full exit when in profit. |
| **Enable Elastic Trailing** | `true` | Recalculate trailing stop based on volatility and other metrics. |
| **Trailing (%)** | `0.5` | Base trailing stop %. |
| **Min Dynamic Trail (%)** | `0.3` | Minimum trailing distance (ATR-adjusted floor). |
| **Max Dynamic Trail (%)** | `2` | Maximum trailing distance (ATR-adjusted ceiling). |

### DCA & Re-Entry Settings (SHORT Management)

> **This is the one place LONG and SHORT genuinely behave differently, and it's worth reading carefully.**
>
> On the LONG side, **Use Orderflow** is a hard switch: when it's on, the Classic TA DCA ladder (this section) goes fully inactive and every re-entry runs through the OrderFlow rebuy engine instead — imbalance signal, S/R zone gating, **Max Re-Entries per S/R Level** (see Section 5), no scaling into a worse average.
>
> On the SHORT side, this ladder is **not** gated by **Use Orderflow** — it keeps running underneath the OrderFlow rebuy engine, not instead of it. In OrderFlow mode, a SHORT re-entry needs to clear *both* systems: the OrderFlow signal/zone gate, and this ladder's own drop-percent and trade-count limits. In Classic mode, this ladder is the only gate. Either way, a SHORT re-entry only ever fires **above** its own last entry price — it never adds into a price that would improve its average, in either mode.
>
> The settings below govern that ladder in both modes:

| Parameter | Default | Description |
|---|---|---|
| **DCA Drop (%)** | `1` | Price must rise X% against SHORT since its last entry before this ladder allows another SHORT re-entry. Range: 0.1–5%. |
| **Max DCA Trades** | `2` | Maximum re-entries this ladder allows per SHORT cycle. Range: 0–10. Runs independently of, and in addition to, **Max Re-Entries per S/R Level** when OrderFlow is on. |

### Funding

| Parameter | Default | Description |
|---|---|---|
| **Enable Funding Rate Guard** | `false` | Block new entries when annualized funding exceeds the configured max. Exits always continue. |
| **Max Annualized Funding Rate (%)** | `300` | Maximum annualized funding rate before entries are blocked. Recommended range: 200–500. |
| **Side-Aware Mode** | `true` | Only block the side that PAYS funding. If you're receiving, the guard never fires. **Strongly recommended ON for hedge mode.** |
| **New Entries Only** | `false` | Only block brand-new position opens. DCA into existing positions allowed even above threshold. |

*(All other sections — Limit Orders, Fear & Greed Index, CMC FGI, FGI Mimix, TA Indicators, TA Entry Modes, Breakout & Pullback, Experimental & Logging — are identical to the Wick Magic Futures wiki. See [Full Settings Reference](https://github.com/truitaman/OrderFlow-Magic-Futures/wiki#-17-editor-settings-reference).)*

---

## 🔹 24. The Hedge Sidebar — Dual Position View

Both sides are visible simultaneously. The LONG master shows the full state; the SHORT slave shows its own position data.

### LONG Master Sidebar

This is a real v1.1.7 example from a Hyperliquid multi-instance hedge — note the wallet-disambiguated balance labels (`Wallet Bal (LONG)` / `Wallet Bal (SHORT)`), new in v1.1.7:

```text
🌊 WM Hedge v1.1.7                  LONG
📊 Market Type              ⬜ NEUTRAL
ROC (annualized)           0.0%
────────────────────────────────────────
── 🟢 LONG ──                   22.1900 @ 59.7137
💰 LONG ROE                 -8.269%
📊 LONG uPnL                -23.25 USDC
💥 LONG Liq                 n/a
💸 Funding                  -0.0003%
🏦 Wallet Bal (LONG)        4420.95 USDC
── 🔴 SHORT ──                  0.5700 @ 57.4236
💰 SHORT ROE                -10.818%
📊 SHORT uPnL               -0.71 USDC
💥 SHORT Liq                567.46
💸 Funding                  -0.0003%
🏦 Wallet Bal (SHORT)       312.52 USDC
────────────────────────────────────────
── 🏦 HCM ──
💹 Combined uPnL            -23.96 USD
⚖️ L/S Ratio               38.93 (target 2.60) — LONG blocked
────────────────────────────────────────
🌊 Signal (LONG)            🔴 BEARISH
⚖️ Imbalance               -0.903
🟢 Buy threshold            0.05
🔴 Sell threshold           -0.0561
🧬 GA samples               700 / 120 ✓
🧊 Iceberg bid              NO
🧊 Iceberg ask              NO
🪤 Trap guard               CLEAR
🔬 PTH trades               1000 (0s ago)
🔄 Rebuy enabled            YES
🔒 Above guard              WAITING PARTIAL
📉 Next DCA (drop)          ⛔ S/R 2/2
📈 Scale up                 OFF
🏗️ S/R gate                ON (±1%)
🏗️ S/R zone                2/2
🔄 S/R DirExit              OFF
🐋 Absorption               ON
📊 ATR Strength             💀 DEAD ×1.15
📉 ROC Filter               ✅ Active | p1 b3 ≥0.2%
────────────────────────────────────────
Trading Limit              200.00 USDC
🕯️ Heikin Color            red
🏦 Total Capital            2000.00 USDC
💼 Used Capital             260.36 USDC
📊 Capital Used (%)         13.02%
🤖 Smart Capital            OFF
📈 Realized P&L             0.00 USDC
📉 Unrealized P&L           -23.25 USDC
📊 PnL (ROE %)              -8.27%
🪢 Rekt Liq. Price          n/a
🛡️ Liq. Limit              n/a
🔪 Kill Position            OFF
🚨 Circuit Breaker          OFF
⚠️ Margin Usage            16.12%
🕒 Days Trading             4 days
💰 Position margin          260.36 USDC
💵 Margin available         3193.75 USDC
📦 Position size            22.19 HYPE
📉 Current Volume           115.98
📊 Avg Volume               2,495.71
🕒 Buy Cooloff              CLEAR
📦 Total Volume             1325.05 USDC
────────────────────────────────────────
⚙️ Mode                    💰 CLOSE
📐 Profit Mode              Price %
🎯 Target Exit              60.6094
🎗️ Dyn Trailing            0.30%
🔻 Trailing Stop            n/a
────────────────────────────────────────
🏛️ Inst. Trend             NEUTRAL
🏛️ Bull Score              4.5
🏛️ Bear Score              3.5
🏛️ Grade                   C
🏛️ HTF Bias                BULL
────────────────────────────────────────
🌊 Partial SELL             READY
🌊 Next Partial Close OF    59.721300 (+1.80%)
────────────────────────────────────────
📌 Mark Price               58.67
💸 Funding Rate             -0.000265%/h
📊 Cum. Funding             +1.3130 USDC
🛡️ Funding Guard           ✅ OK (2.3% RECV)
⏰ Next Funding             9m 9s
📈 Open Interest            $1,326,222,432
📉 OI Deviation 15m         -0.0%
────────────────────────────────────────
Order Type                 💸 Market
```

On Bitget or Bybit native hedge, the same tile set applies, minus the Open Interest tiles. On AsterDex, the Open Interest tiles are included too, same as Hyperliquid.

### SHORT Slave Sidebar

The SHORT pair shows a focused view of its own position:

```text
⛓️ SHORT slave              logic → LONG master
📍 Position                 -0.0430 @ 66420.0
💰 ROE                      -0.182%
📊 uPnL                     -0.31 USDT
🏷 Mark                     66420.0
🎯 Target Exit              65630.00     ← GAIN 1.2% below entry
📐 Min Profit               0.9% → 65820.60    ← trail activation price
🎗️ Dyn Trail                0.42%
🔻 Trail Stop               n/a          ← trail not yet active
💥 Liq                      72310.00
💸 Funding                  0.0100%
🏦 Wallet                   520.40 USDT
🔓 Available                480.30 USDT
```

When the SHORT trail is active, a chart line appears at the trail stop level:
```text
⛓️ trailing the fuck out of it    ─────── 65,820.00
```

### Key Tiles Reference

| Tile | Description |
|---|---|
| **🌊 WM Hedge v1.0.4** | Active branch: `LONG` or `SHORT` direction |
| **📊 Market Type** | Confluence-derived bias: 🐂 BULLISH / 🐻 BEARISH / ⚔️ CONFLICT / ⏳ WARMING |
| **── 🔴 SHORT ──** | SHORT pair position: qty @ entry price, or "No position" |
| **💰 SHORT ROE** | SHORT price-only ROE at current leverage |
| **📊 SHORT uPnL** | SHORT unrealized PnL in USDT |
| **💥 SHORT Liq** | SHORT liquidation price |
| **── 🏦 HCM ──** | Section header for Hedge Capital Management |
| **💹 Combined uPnL** | Sum of LONG + SHORT unrealized PnL |
| **🎯 Target (USDT)** | HCM profit target progress: current / target (%) |
| **🛑 Drawdown Stop** | HCM drawdown progress: current / limit (%) |
| **⚖️ L/S Ratio** | Live LONG/SHORT notional ratio vs target. Blocked sides shown. Shows `OFF` when Target Ratio Enabled is off. |
| **⚖️ Unhedged** | Absolute LONG/SHORT notional gap vs your limit, in Trading Limits. Only shown when Max Unhedged Mode is not `off`. |
| **🕐 Cycle Age** | Time both sides have been simultaneously open / max hours |
| **📊 ATR Strength** | Regime classification: DEAD / WEAK / AVERAGE / STRONG / REKT + multiplier |
| **📉 ROC Filter** | ROC parameters display when enabled |
| **🏦 Wallet Bal (LONG)** | LONG connection's wallet balance — new in v1.1.7, wallet-disambiguated for multi-instance setups |
| **🏦 Wallet Bal (SHORT)** | SHORT connection's wallet balance — new in v1.1.7 |
| **📈 Open Interest** | Market-wide Open Interest notional (Hyperliquid). Feeds the Absolute OI Guard. |
| **📉 OI Deviation 15m** | Open Interest change over the trailing window. Feeds the OI Delta Guard. |
| **🛡️ Funding Guard (LONG)** | LONG-specific funding guard status |
| **🛡️ Funding Guard (SHORT)** | SHORT-specific funding guard status (shown on SHORT sidebar) |

---

## 🔹 25. OrderFlow vs Classic Branch (Hedge)

| Feature | Classic (TA) | OrderFlow Hedge |
|---|---|---|
| **LONG entry signal** | Heikin Ashi, RSI, WRI, breakouts | Live OB imbalance + institutional trend |
| **SHORT entry signal** | Bearish institutional trend only | OB bearish imbalance + institutional trend |
| **LONG DCA** | Fixed % drop ladder | OF signal + ATR-derived spread |
| **SHORT DCA** | Fixed % rise ladder | Fixed % rise ladder (same in both branches) |
| **Self-adapting** | No | Yes — GA recalibrates every 4h |
| **S/R zone limits** | None | Max re-entries per S/R level |
| **Smart S/R Bias** | None | Support → LONG, resistance → SHORT |
| **Trap protection** | None | Bull/bear trap detection |
| **Session gating** | None | Institution Hours (scout or block) |
| **ATR Strength** | Not used | Regime-based threshold multiplier |
| **ROC Momentum** | Not used | Blocks decelerating fresh entries |
| **Auto-compounding** | Compound Profits (Classic TA) | Compound Profits |
| **Emergency exit** | Kill Position (USD/ATR — both sides) | Kill Position (USD/ATR — both sides) |
| **Liquidation safety** | Liquidation Guard | Liquidation Guard |
| **Combined PnL control** | HCM (shared — applies to both branches) | HCM (shared) |
| **Direction engine** | Institutional Trend (confluence recommended) | Institutional Trend (confluence recommended) |
| **Funding awareness** | Live rate + Side-Aware Guard | Live rate + Side-Aware Guard |

---

## 🔹 26. Tips & Best Practices for Hedge Mode

**Start with `hedge_scalp` on a liquid pair (BTC, ETH).** These have thick order books, giving the GA the best training data and the most reliable imbalance signals. On a thin altcoin, both sides are exposed to spoofed walls that the GA hasn't learned to filter yet.

**Set `Short Trade Size Per Entry` equal to `Trade Size Per Entry` to begin.** Once you understand how the ratio guard behaves on your pair, you can experiment with asymmetric sizing. Running a 2:1 LONG:SHORT ratio from the start with unequal trade sizes is how you accidentally build massive imbalance before the guard can correct it.

**Configure HCM before risking real capital.** At minimum, set a **Drawdown Stop (USDT)** that represents your absolute maximum loss for one full cycle. A cycle with no drawdown stop is a cycle that can bleed to zero if both sides move against you simultaneously.

**`hedge_scalp` has Institution Hours ON in scout mode by default.** This is intentional — hedge mode is more sensitive to low-liquidity periods than single-direction trading, because a spoofed move against either side can trigger the wrong DCA. The scout mode raises the conviction bar outside 7–21 UTC without blocking the strategy entirely.

**Use `confluence` mode for direction, not `supertrend`.** In hedge mode, a direction flip means: close nothing, stop opening new positions on the old direction, and start opening on the new direction. If SuperTrend flips on every 5m candle, the bot never accumulates properly on either side. Confluence requires multiple confirmations to flip — it gives each side time to build a real position.

**Enable `Dynamic Ratio (Confluence)` once the confluence engine is stable on your pair.** When confidence is high in one direction, allowing that side to run 1.3× heavier than the neutral ratio is where hedge mode generates its best results. But enable it only after you've seen the confluence scores stabilize — in the first 24 hours on a new pair, confluence can be noisy as the indicators warm up.

**Watch `⚖️ L/S Ratio` in the sidebar daily.** If one side is consistently blocked by the ratio guard, it means the strategy is creating a directional bias you may not have intended. Reduce the **Trade Size Per Entry** on the dominant side, or increase the target ratio, or enable **Dynamic Ratio** to let the market bias drive the allocation.

**Start Max Unhedged in `block`, not `rebalance`, the first time you enable it on a pair.** `block` shows you exactly how wide your gap gets under real trading conditions without the strategy taking any independent action — watch the `⚖️ Unhedged` tile for a few days, get a feel for your pair's natural gap range, then switch to `rebalance` once you know what TL multiple actually reflects an extreme for that pair, not a guess.

**A wide Max Unhedged setting on a pair that just went through a sharp one-directional move is a signal to review, not necessarily to tighten.** A hedge cycle can sit far outside your gap comfort zone for a while after a strong trend simply because the smaller leg hasn't found a valid entry signal yet — that's `block` mode doing exactly what it's supposed to do. Switching to `rebalance` mid-crisis forces an entry on the deficient leg regardless of signal quality, which is a deliberate trade you should make on purpose, not stumble into.

**Kill Position is a hedge-wide stop, not a side-specific one.** When it fires, both sides close. If you configure Kill Position Loss (USD) as a tight stop (e.g. -$20), you may trigger it on normal LONG fluctuations even while the SHORT is profitable. Either use ATR mode (which scales with actual volatility), or set the USD threshold wide enough that it only catches true disasters — not normal DCA drawdown on the LONG side.

**Positive funding is your ally in hedge mode.** When BTC funding is +0.05%/h, you're earning funding on your SHORT every hour while your LONG is being charged. If **Side-Aware Mode** is ON, the SHORT side will never be blocked by the funding guard during positive funding — it's receiving, not paying. You can run the SHORT more aggressively during high positive funding periods as the carry income partially offsets LONG drawdown.

**`Force Close on Max Age` is a hedge health tool, not a stop loss.** A hedge cycle that runs for 5+ days without closing is not necessarily wrong — but it deserves human review. Set **Max Cycle Hours** to a reasonable upper bound (e.g. 72–120h), enable the warning, and only enable Force Close if you trust the strategy to restart cleanly rather than preferring manual intervention.

**Test on Bybit Demo first.** Bybit's demo environment uses real market data with paper balances. The strategy detects the demo flag automatically from your `config.js`. Run both pairs in demo mode for a few days to see the sidebar, confirm HCM is triggering as expected, and verify the SHORT slave is being created and managed correctly before switching to live funds.

**On Hyperliquid, fund both wallets symmetrically.** Equal balances on `hyperliquid` and `hyperliquid#2` mean you never have to reason about capital caps or worry about one wallet running out of room before the other. If you must run asymmetric, set **Hedge SHORT Capital Cap (USD)** — but see the note below on how it interacts with Dynamic Ratio.

**Keep leverage conservative on multi-exchange hedges.** As a starting point: 2–5x for swing timeframes, 5–10x for scalp presets — the same guidance that applies to native hedge. Leverage doesn't buy directional edge on a hedged pair; both sides are open at once. It only brings your liquidation price closer and raises funding cost.

**Watch for tension between `CAPITAL_SHORT` and Dynamic Ratio.** If Dynamic Ratio wants more SHORT exposure than your capital cap allows, new SHORT entries are blocked and logged instead of exceeding the cap. If you see this often, raise the cap or adjust the ratio rather than leaving the two fighting each other.

**Set `Min Notional (USD) — Compound Guard` once compounding is on**, on any exchange. As profits compound and trade size shrinks, an order can silently drop below the exchange minimum and get rejected. This setting catches it and logs it clearly instead.

**Run one exchange family per Gunbot instance.** The strategy's cross-exchange safety guard protects you either way, but the cleanest setup — and the easiest to reason about — is one family (e.g. `hyperliquid` + `hyperliquid#2`, or Bitget/Bybit/AsterDex alone) per instance.

**Enable logging on the master pair only.** The SHORT slave doesn't need its own log stream — all the meaningful state lives on the master.

**Supported exchanges: Bitget, Bybit, AsterDex, Binance Futures, and Hyperliquid.** Bitget, Bybit, and AsterDex run native hedge — both legs on one connection. Binance Futures runs hedge via a cross-quote pair (see Section 27). Hyperliquid runs hedge via a second exchange connection/wallet (multi-instance — see Section 27). dYdX v4 and Kraken Futures can run this strategy in single-direction mode only; HCM, master/slave coordination, and **Short Trade Size Per Entry** require one of the five hedge-capable exchanges above.

---

## 🔀 27. Multi-Exchange Hedge Setups — Binance Futures & Hyperliquid (v1.1.7)

*Not every exchange lets you hold LONG and SHORT the same way. This section covers the two setups that need extra configuration beyond picking the strategy.*

### Three Ways to Hold Both Sides

| Topology | Exchanges | Both legs live on… | Pair naming |
|---|---|---|---|
| **Native Hedge** | Bitget, Bybit, AsterDex | One connection, one wallet | Single pair — the exchange holds both sides internally |
| **Cross-Quote Hedge** | Binance Futures | One connection, one shared Multi-Assets margin pool | Two pairs, distinguished by **quote asset** (e.g. `USDT-DOGE` + `USDC-DOGE`) |
| **Multi-Instance Hedge** | Hyperliquid | Two separate connections, two separate wallets | **Same pair name on both** (e.g. `USDC-BTC` on `hyperliquid` and on `hyperliquid#2`) |

If you're on Bitget, Bybit, or AsterDex, nothing below applies to you — Sections 1–26 already cover your setup in full. If you're on Binance Futures or Hyperliquid, follow the matching guide.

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

### Why Pair Names Differ Between Setups

You'll notice the SHORT pair keeps the exact same name on Hyperliquid (`USDC-BTC` on both connections) but gets distinguished by quote asset on Binance. This follows from how each exchange isolates the two legs:

- On Binance, both legs share **one connection and one namespace**, so they need different pair names (different quote assets) to coexist.
- On Hyperliquid, each leg lives on its **own connection and its own wallet** — separate namespaces from the start — so the same pair name can be reused safely on both.

### Common Setup Issues

| Symptom | Likely cause | Fix |
|---|---|---|
| SHORT pair never appears | Partner exchange/pair not yet cycling before start | Add and cycle a pair on the partner connection first, then restart |
| "0 / 0 exchange slots" on License page | Slot not registered yet | Add the exchange under Connected exchanges first |
| SHORT leg never opens on Binance | Multi-Assets Mode or Cross Margin not enabled | Enable both in your Binance Futures account settings |
| Sidebar shows the wrong wallet | Viewing the wrong Gunbot connection tab | Check the wallet label in the sidebar header before reading balances |
| Entries blocked with no obvious reason | Ratio, capital cap, or funding guard blocking one side | Check the sidebar guard lines — each blocked entry is logged with the reason |

---

## 🛡️ 28. Open Interest Guard (Hyperliquid & AsterDex)

*An optional extra filter that watches the whole market, not just your own position — available on Hyperliquid and AsterDex, with more exchanges planned.*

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

**1. Absolute OI Guard** — blocks new entries (and, by default, also DCA — see the note below) when the coin's total market-wide Open Interest, in USD, goes above a ceiling you choose (`OI_MAX_NOTIONAL_USD`). This is a static ceiling: you're saying *"if this market's total exposure ever gets above $X, stop adding to my position until it cools back down."*

**2. OI Delta Guard** — blocks new entries (and, by default, DCA) when Open Interest has moved — up or down, either direction counts — by more than a percentage you choose (`OI_MAX_DELTA_PCT`), within a time window you also choose (`OI_DELTA_WINDOW_MIN`, in minutes). Where the Absolute guard cares about the *level*, this one cares about the *speed of change* — a market that suddenly gains or loses a large chunk of its Open Interest in a short window, regardless of what the absolute level was before or after.

The two checks are completely independent — you can enable one, the other, both, or neither.

**What "blocks" means exactly:** by default (`OI_GUARD_ENTRY_ONLY: false`), an active guard blocks *all* new buy activity on **both legs** — a brand-new entry and a DCA add into an existing position, on the LONG side and the SHORT side alike. If you'd rather only stop fresh entries while still allowing DCA into a position you already hold, turn on **OI Guard: Entry Only** (`OI_GUARD_ENTRY_ONLY`), which limits the block to brand-new entries and leaves DCA on an existing position unaffected — again on both legs.

**Scope — both LONG and SHORT.** A convulsed, over-leveraged market is just as risky for opening or adding to a Short as it is for a Long, so both checks gate entries and DCA on both sides of the hedge identically.

Live Open Interest and its recent % deviation are shown directly in your sidebar at all times — that part is automatic and requires no setup, whether or not you turn either guard on.

### How to Activate

Both checks are disabled by default. I'd recommend leaving them off unless you're comfortable choosing your own thresholds — if you're not sure what values make sense for your market, it's completely fine to leave this off; you'll still see the live Open Interest numbers in your sidebar either way, just without anything being blocked. When you are ready to configure it, the fields live in the Futures Safety section of the editor — see Section 23 for the exact parameter table.

**Available on Hyperliquid and AsterDex today. More exchanges are planned.**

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

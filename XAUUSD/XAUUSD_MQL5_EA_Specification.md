# Technical Specification: Adaptive Volatility-Compression Session Breakout (AVCSB) for XAU/USD

**Document Type:** Quantitative Strategy & MQL5 Expert Advisor Functional Specification  
**Phase:** Research & System Design (Pre-Implementation — Zero Source Code)  
**Target Instrument:** Gold Spot CFD (`XAUUSD` / broker-equivalent symbol)  
**Primary Timeframe:** `PERIOD_M15` (with `PERIOD_D1` completed-bar volatility reference and `PERIOD_M1` intrabar shock guard)  
**Target Account Architecture:** MetaTrader 5, CFD Market, Raw Spread (ECN/STP + Commission), Hedging (`ACCOUNT_MARGIN_MODE_RETAIL_HEDGING`)  
**Methodological Constraint:** 100% Technical & Endogenous Price/Microstructure Driven (Zero External News/Fundamental Feeds)

---

## 1. System Overview & Architectural Principles

The **Adaptive Volatility-Compression Session Breakout (AVCSB)** exploits a persistent structural inefficiency in spot Gold CFDs: the diurnal transition from low-volume Asian dealer consolidation into high-volume London LBMA OTC and New York COMEX (`GC`) futures price discovery.

Rather than trading naive Opening Range Breakouts (which suffer from pre-open range exhaustion, Bid/Ask spread phantom triggers, and shallow retail stop-sweeps), AVCSB enforces:
1. **Volatility-Normalized Box Filtering:** Trades only when the Pre-London consolidation range is compressed relative to the rolling 20-day Average Daily Range ($\text{ADR}_{20}$).
2. **Macro Directional Alignment:** Aligns intraday breakouts with the 50-hour trend state ($\text{EMA}_{200}$ on M15 + slope).
3. **Bid-Referenced Spread & Velocity Execution Gate:** Evaluates breakout levels strictly on `Bid` prices (matching MT5 bar construction) while gating execution on live ECN spread and M1 bar-velocity limits—neutralizing macro-announcement slippage endogenously without fundamental calendars.
4. **Positive-Skew Exit Mechanics:** Combines structure-bounded initial stops, commission-inclusive break-even protection, and an M15 Chandelier ATR trailing stop with a hard intraday flat prior to the NY close/rollover liquidity vacuum.
5. **Hedging-Safe Ticket Isolation:** Operates strictly via position ticket (`POSITION_TICKET`) + `MagicNumber` accounting, ensuring full compatibility with `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` and zero interference with concurrent portfolio strategies on the same symbol.

---

## 2. Execution Environment & MQL5 Account Constraints

### 2.1 Account & Symbol Verification (Initialization Gate)
At EA initialization, the system must validate the following terminal and symbol properties before enabling trading:
- **Margin Mode:** Verify `ACCOUNT_MARGIN_MODE` equals `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING`. Log warning or abort initialization (`INIT_PARAMETERS_INCORRECT` / `INIT_FAILED`) if deployed on a Netting account unless explicitly overridden, as position modification/closing logic assumes Hedging ticket semantics.
- **Symbol Resolution:** Bind exclusively to the chart symbol (`_Symbol`), validating `SYMBOL_TRADE_MODE == SYMBOL_TRADE_MODE_FULL`.
- **Precision & Contract Metadata:** Read dynamically from symbol specification:
  - `_Point` (`SYMBOL_POINT`), `_Digits` (`SYMBOL_DIGITS`)
  - `TickSize` (`SYMBOL_TRADE_TICK_SIZE`), `TickValue` (`SYMBOL_TRADE_TICK_VALUE` / `SYMBOL_TRADE_TICK_VALUE_LOSS`)
  - `VolMin` (`SYMBOL_VOLUME_MIN`), `VolMax` (`SYMBOL_VOLUME_MAX`), `VolStep` (`SYMBOL_VOLUME_STEP`)
  - `StopsLevel` (`SYMBOL_TRADE_STOPS_LEVEL`), `FreezeLevel` (`SYMBOL_TRADE_FREEZE_LEVEL`)
- **Order Filling Policy:** Dynamically detect supported filling mode via `SYMBOL_FILLING_MODE` bitmask in priority order: `ORDER_FILLING_FOK` $\rightarrow$ `ORDER_FILLING_IOC` $\rightarrow$ `ORDER_FILLING_RETURN`.
- **Chart Timeframe Enforcement:** Require chart period `PERIOD_M15` (or compute all indicator/bar series explicitly referencing `PERIOD_M15`, `PERIOD_D1`, and `PERIOD_M1` independent of chart timeframe; recommended: enforce `PERIOD_M15` chart attachment to eliminate operator error).

### 2.2 Hedging Account Position Isolation Rules
- Every order submitted must carry `InpMagicNumber`.
- The EA must **never** call symbol-wide net position selection. All open position scans must iterate `0 .. PositionsTotal() - 1`, obtain ticket via `PositionGetTicket(idx)`, and filter strictly by:
  - `POSITION_SYMBOL == _Symbol`
  - `POSITION_MAGIC == InpMagicNumber`
- Closing a position must send `TRADE_ACTION_DEAL` referencing the exact `position = ticket` with the opposite deal direction (`ORDER_TYPE_SELL` to close `POSITION_TYPE_BUY`, `ORDER_TYPE_BUY` to close `POSITION_TYPE_SELL`).
- Stop Loss and Take Profit updates must send `TRADE_ACTION_SLTP` referencing the exact `position = ticket`.
- **Anti-Locking Rule:** Toxic hedge-locking (holding simultaneous unprotected opposing losing positions to mask floating drawdown) is strictly prohibited. Total open **unprotected** risk across all tickets bearing `InpMagicNumber` must never exceed $1.0 \times R_{\text{trade}}$.

---

## 3. Time Normalization & DST Engine (Zero External Dependencies)

Institutional Gold liquidity follows **London (Europe/London: GMT/BST)** and **New York (America/New_York: EST/EDT)** schedules rather than static UTC or static broker server offsets.

### 3.1 Algorithmic UTC-to-London Conversion
1. **Acquire UTC Timestamp:**
   - Live / Demo Trading: Use `TimeGMT()`.
   - Strategy Tester Mode (`MQLInfoInteger(MQL_TESTER) == true`): Compute UTC from `TimeTradeServer()` minus broker server offset. Support two modes via `InpBrokerTzMode`:
     - `TZ_AUTO_EET_DST` (Default for standard FX/CFD brokers operating on `UTC+2` Winter / `UTC+3` Summer following US or EU DST schedule, selectable via `InpBrokerDstSchedule`).
     - `TZ_MANUAL_UTC_OFFSET` (Fixed integer offset `InpManualServerUtcOffset` for UTC+0 or non-DST servers).
2. **Deterministic London Local Time (`T_LDN`):**
   - UK British Summer Time (`BST = UTC + 1`) begins on the **last Sunday of March at 01:00 UTC** and ends on the **last Sunday of October at 01:00 UTC**. Outside this interval, London is `GMT = UTC + 0`.
   - Compute exact transition timestamps arithmetically from calendar year (Zeller/Sakamoto day-of-week formula). No external DLLs, web requests, or hardcoded year tables are permitted.

### 3.2 Intraday Session Timeline (Referenced to `T_LDN`)

```
00:00       01:00                     08:00                     16:00               20:30     21:55-23:05
  |           |<--- BOX OBSERVATION --->|<--- ENTRY EXECUTION --->|<-- MANAGE ONLY -->|<-FLAT->|<-ROLLOVER->|
  | Pre-Asia  |  Asian Compression Box  | London Open + COMEX Open| Trail / BE Only   | Force  |  Blackout  |
  | Reset     |  28 x M15 Closed Bars   | Active Breakout Window  | No New Entries    | Close  |  No Action |
```

| Phase | London Time (`T_LDN`) | Operational Behavior |
| :--- | :--- | :--- |
| **Daily State Reset** | `00:55` | Reset daily box variables, trade counters, and invalidation flags for the new trading day. |
| **Box Observation Window** | `[01:00, 08:00)` | Record M15 bars opening at `01:00` through `07:45` (`28` completed M15 bars at `08:00:00`). No entries permitted. |
| **Box Lock & Regime Eval** | `08:00:00` | Finalize $H_{\text{box}}, L_{\text{box}}, W_{\text{box}}$ and evaluate $\text{ADR}_{20}$ compression filter. |
| **Entry Execution Window** | `[08:00, 16:00)` | Evaluate Long/Short breakout triggers on every tick, subject to Regime, Spread, Velocity, and Daily Trade Count filters. |
| **Trade Management Only** | `[16:00, 20:30)` | Disarm all new entry triggers. Continue managing open position (Break-Even, Chandelier Trail, SL/TP). |
| **Hard Intraday Flat** | `[20:30, 21:45)` | Immediately close any remaining open EA position at market once live spread $\le 2.5 \times \text{MaxSpread}$ (if spread is momentarily spiked at `20:30:00`, retry each tick and force-close unconditionally by `20:45:00`). |
| **Rollover Blackout** | `[21:45, 01:00)` | Complete operational hibernation. Zero orders, zero modifications, zero overnight swap exposure. |
| **Friday Early Flat** | `20:00` (`Friday`) | Force-close all open EA positions 30 minutes earlier on Fridays to avoid weekend gap risk and Friday close illiquidity. |

---

## 4. Mathematical Definitions of Indicators & Structural Filters

All bar-based indicators must be computed strictly on **closed bars (`shift >= 1`)** to prevent look-ahead bias and intrabar repainting.

### 4.1 Completed-Day Average Daily Range ($\text{ADR}_{20}$)
Evaluated once daily at `08:00` `T_LDN` using `PERIOD_D1` historical bars starting at `shift = 1` and scanning backward until `20` valid full trading days are collected:
- **Sunday / Holiday Micro-Bar Exclusion:** Skip any `PERIOD_D1` bar $d$ whose elapsed M15 bar count on that calendar day is $< 32$ bars (8 hours) or whose range $(\text{High}^{\text{D1}}_d - \text{Low}^{\text{D1}}_d) \le 0$.
- Formula over the 20 most recent valid completed daily bars $d \in \{1, \dots, 20\}$:

$$\text{ADR}_{20} = \frac{1}{20} \sum_{d=1}^{20} \left(\text{High}^{\text{D1}}_d - \text{Low}^{\text{D1}}_d\right)$$

### 4.2 Consolidation Box Metrics
Let $\mathcal{B}$ be the set of completed `PERIOD_M15` bars whose open timestamps fall within `[01:00, 07:45]` `T_LDN` on the current day. Require $|\mathcal{B}| \ge 24$ valid bars (guards against broker data outages):

$$H_{\text{box}} = \max_{i \in \mathcal{B}} \text{High}_i, \qquad L_{\text{box}} = \min_{i \in \mathcal{B}} \text{Low}_i, \qquad W_{\text{box}} = H_{\text{box}} - L_{\text{box}}$$

### 4.3 Volatility Compression Gate
Compute the dimensionless compression ratio at `08:00` `T_LDN`:

$$r_{\text{comp}} = \frac{W_{\text{box}}}{\text{ADR}_{20}}$$

- **Pass Condition:**

$$r_{\min} \le r_{\text{comp}} \le r_{\max}$$

  where $r_{\min} = 0.10$ (**Fixed** — rejects dead/holiday feeds) and $r_{\max} = \text{InpMaxCompRatio}$ (**Optimizable**, default `0.42` — rejects days where the Asian session already consumed the daily volatility budget).
- If $r_{\text{comp}} \notin [r_{\min}, r_{\max}]$, mark the entire trading day `DAY_FILTERED_OUT` (zero trades for the day).

### 4.4 Intraday Volatility Unit ($\text{ATR}_{14}$)
Standard Wilder Average True Range on `PERIOD_M15` (`iATR(_Symbol, PERIOD_M15, 14)`), read strictly at **`shift = 1`** ($\text{ATR}_{14,1}$).

### 4.5 Macro Trend Regime Filter ($\text{EMA}_{N_{\text{EMA}}}$ + Slope)
Exponential Moving Average applied to `PRICE_CLOSE` on `PERIOD_M15` (`iMA(_Symbol, PERIOD_M15, InpRegimeEMAPeriod, 0, MODE_EMA, PRICE_CLOSE)`), read at **`shift = 1`** and **`shift = 5`** (1-hour slope check):
- **Bullish Regime Active (`LongAllowed == true`):**
  $$\text{Close}_1 > \text{EMA}_{N_{\text{EMA}}, 1} \quad \land \quad \text{EMA}_{N_{\text{EMA}}, 1} \ge \text{EMA}_{N_{\text{EMA}}, 5}$$
- **Bearish Regime Active (`ShortAllowed == true`):**
  $$\text{Close}_1 < \text{EMA}_{N_{\text{EMA}}, 1} \quad \land \quad \text{EMA}_{N_{\text{EMA}}, 1} \le \text{EMA}_{N_{\text{EMA}}, 5}$$

### 4.6 Intraday Range Exhaustion Filter (Fixed)
Let $H_{\text{day}}$ and $L_{\text{day}}$ be the highest high and lowest low recorded on the current trading day since `01:00` `T_LDN` up to the current tick:
- **Pass Condition:**
  $$(H_{\text{day}} - L_{\text{day}}) < 0.75 \times \text{ADR}_{20}$$
- Prevents late-window breakouts when $\ge 75\%$ of the expected daily range has already been realized.

### 4.7 Endogenous Microstructure & Shock Guards (100% Technical)
Evaluated at the instant of a candidate trigger tick:
1. **Dual Spread Filter:**
   Let $S_{\text{now}} = \text{Ask} - \text{Bid}$. Maintain a rolling ring buffer of the last `100` ticks' spreads to compute median spread $S_{\text{med},100}$ (once buffer has $\ge 50$ ticks):
   $$S_{\text{now}} \le \text{InpMaxSpreadUSD} \quad \land \quad S_{\text{now}} \le 0.08 \times \text{ATR}_{14,1}$$
   *(Additionally, if $\ge 50$ ticks collected: require $S_{\text{now}} \le 3.0 \times \max(S_{\text{med},100},\; 0.05)$).*
2. **M1 Velocity / Jump-Shock Filter:**
   Read current forming `PERIOD_M1` bar (`shift = 0`) and prior closed `PERIOD_M1` bar (`shift = 1`):
   $$\max\left(\text{High}^{\text{M1}}_0 - \text{Low}^{\text{M1}}_0,\; \text{High}^{\text{M1}}_1 - \text{Low}^{\text{M1}}_1\right) \le 1.20 \times \text{ATR}_{14,1}$$
   Blocks execution into vertical illiquid macro price gaps (e.g., first 60–120 seconds of major economic releases) purely via price kinematics.

---

## 5. Exact Entry Logic, Triggers & Invalidations

### 5.1 State Machine Diagram

```mermaid
stateDiagram-v2
    [*] --> HIBERNATION : EA Init / Rollover [21:45 - 01:00 LDN]
    HIBERNATION --> OBSERVING_BOX : 01:00 LDN (Reset Daily State)
    OBSERVING_BOX --> EVAL_COMPRESSION : 08:00 LDN (Lock H_box, L_box)
    EVAL_COMPRESSION --> DAY_INACTIVE : r_comp < 0.10 OR r_comp > r_max
    EVAL_COMPRESSION --> ARMED : 0.10 <= r_comp <= r_max
    DAY_INACTIVE --> HIBERNATION : 21:45 LDN

    ARMED --> CHECK_GATES : Bid crosses Trigger Level [08:00 - 16:00 LDN]
    CHECK_GATES --> ARMED : Spread / M1 Shock / Regime Gate Temporarily False (Within Chase Band)
    CHECK_GATES --> SIDE_INVALIDATED : Bid exceeds Max Chase Band while Gates False
    SIDE_INVALIDATED --> ARMED : Other Direction Still Eligible (If Count Allows)
    CHECK_GATES --> IN_POSITION : All Gates True -> Market Order Filled

    ARMED --> MANAGE_ONLY : 16:00 LDN (Entry Window Closed)
    IN_POSITION --> ARMED : SL / BE / Trail / TP Hit before 16:00 LDN (If Daily Cap Not Reached)
    IN_POSITION --> MANAGE_ONLY : 16:00 LDN Reached while Position Open
    MANAGE_ONLY --> FLAT_EXIT : 20:30 LDN (20:00 Friday) OR SL/TP Hit
    FLAT_EXIT --> HIBERNATION : All EA Tickets Closed
```

### 5.2 Bid-Referenced Breakout Trigger Levels
Because MetaTrader 5 constructs OHLC bars exclusively from `Bid` prices, both Long and Short triggers are evaluated on **`Bid`** to guarantee zero phantom triggers caused by `Ask` spread widening:

- **Long Trigger Price:**
  $$P_{\text{trig,L}} = \text{NormalizePrice}\left(H_{\text{box}} + k_{\text{buf}} \cdot \text{ATR}_{14,1}\right)$$
- **Short Trigger Price:**
  $$P_{\text{trig,S}} = \text{NormalizePrice}\left(L_{\text{box}} - k_{\text{buf}} \cdot \text{ATR}_{14,1}\right)$$
  where $k_{\text{buf}} = \text{InpBreakoutBufATR}$ (**Optimizable**, default `0.15`), and $\text{NormalizePrice}(x)$ rounds $x$ to the nearest `TickSize`.

### 5.3 Maximum Chase Tolerance & Jump Invalidation
Define the maximum permissible entry chase band ($0.35 \times \text{ATR}_{14,1}$, **Fixed**):
- **Long Chase Ceiling:** $P_{\text{max,L}} = P_{\text{trig,L}} + 0.35 \cdot \text{ATR}_{14,1}$
- **Short Chase Floor:** $P_{\text{min,S}} = P_{\text{trig,S}} - 0.35 \cdot \text{ATR}_{14,1}$

**Invalidation Rules:**
1. **Unfillable Shock Gap Invalidation:** If `Bid` crosses $P_{\text{trig,L}}$ while Spread or M1 Shock guards block entry, the EA waits on subsequent ticks. If `Bid` rises strictly above $P_{\text{max,L}}$ before Spread/Shock guards clear, `LongSideInvalidated = true` for the remainder of the day (prevents chasing late after an unfillable macro jump). Symmetric rule applies to `ShortSideInvalidated` if $\text{Bid} < P_{\text{min,S}}$.
2. **Daily Trade Frequency Cap (Fixed):**
   - Maximum **1 Long entry** and **1 Short entry** per trading day (`MaxTradesPerSidePerDay = 1`).
   - Maximum **2 total trades** per trading day (`MaxTotalTradesPerDay = 2`), and a second trade on the opposite side may only fire if:
     - No unprotected risk remains on the first ticket (either closed or SL already locked at/beyond Commission-Adjusted Break-Even), **AND**
     - The Macro Trend Regime Filter now validates the opposite direction.
   - If the day's first trade closes at a **full initial Stop Loss** ($<-0.8R$), `DayStoppedAfterLoss` remains configurable via fixed safety rule: max **1 full-SL loss per day** (`MaxFullLossesPerDay = 1`), immediately setting state to `DAY_INACTIVE` upon a full stop-out to prevent whipsaw bleed on choppy days.

### 5.4 Exact Long & Short Execution Conditions
On every `OnTick()` event while `T_LDN` $\in$ `[08:00, 16:00)` and `State == ARMED`:

**Execute `ORDER_TYPE_BUY` at `Ask` iff ALL hold:**
1. `LongTradesToday == 0` AND `TotalFullLossesToday == 0` AND `LongSideInvalidated == false`
2. Total unprotected risk across open EA tickets $== 0$
3. Daily & Drawdown Circuit Breakers (Section 7) are `OK`
4. `LongAllowed == true` (Section 4.5)
5. Intraday Exhaustion Filter passes (Section 4.6)
6. Dual Spread & M1 Velocity Guards pass (Section 4.7)
7. $P_{\text{trig,L}} \le \text{Bid} \le P_{\text{max,L}}$

**Execute `ORDER_TYPE_SELL` at `Bid` iff ALL hold:**
1. `ShortTradesToday == 0` AND `TotalFullLossesToday == 0` AND `ShortSideInvalidated == false`
2. Total unprotected risk across open EA tickets $== 0$
3. Daily & Drawdown Circuit Breakers (Section 7) are `OK`
4. `ShortAllowed == true` (Section 4.5)
5. Intraday Exhaustion Filter passes (Section 4.6)
6. Dual Spread & M1 Velocity Guards pass (Section 4.7)
7. $P_{\text{min,S}} \le \text{Bid} \le P_{\text{trig,S}}$

---

## 6. Exact Exit Logic & Position Lifecycle Management

Let $P_{\text{fill}}$ be the actual broker execution price (`DEAL_PRICE` / `POSITION_PRICE_OPEN`) of ticket $\tau$.

### 6.1 Initial Stop Loss ($SL_0$) — Structure-Bounded & Volatility-Clamped
Compute raw structural box-opposite distance:
- **For Long:** $D_{\text{struct,L}} = P_{\text{fill}} - \left(L_{\text{box}} - 0.10 \cdot \text{ATR}_{14,1}\right)$
- **For Short:** $D_{\text{struct,S}} = \left(H_{\text{box}} + 0.10 \cdot \text{ATR}_{14,1}\right) - P_{\text{fill}}$

Clamp the initial stop distance $D_{\text{SL}}$ between a noise floor ($0.90 \cdot \text{ATR}_{14,1}$, **Fixed**) and the optimizable volatility cap ($k_{\text{SL}} \cdot \text{ATR}_{14,1}$, where $k_{\text{SL}} = \text{InpMaxSL\_ATR}$, default `1.60`), respecting broker `StopsLevel`:

$$D_{\text{min}} = \max\left(0.90 \cdot \text{ATR}_{14,1},\; (\text{StopsLevel} + 10) \cdot \text{Point} + S_{\text{now}}\right)$$

$$D_{\text{max}} = \max\left(D_{\text{min}},\; k_{\text{SL}} \cdot \text{ATR}_{14,1}\right)$$

$$D_{\text{SL}} = \text{clamp}\left(D_{\text{struct}},\; D_{\text{min}},\; D_{\text{max}}\right)$$

- **Long $SL_0$:** $\text{NormalizePrice}(P_{\text{fill}} - D_{\text{SL}})$
- **Short $SL_0$:** $\text{NormalizePrice}(P_{\text{fill}} + D_{\text{SL}})$

*(Note: Pre-calculate estimated $D_{\text{SL}}$ from current `Ask`/`Bid` immediately prior to lot sizing so lot size reflects true stop distance; upon fill, set exact server-side SL/TP immediately if ECN market execution requires two-step SL/TP attachment or attach directly in `MqlTradeRequest` if supported by `SYMBOL_EXPIRATION_MODE` / broker execution mode).*

### 6.2 Hard Ceiling Take Profit ($TP_0$ — Fixed at $4.5R$)
- **Long $TP_0$:** $\text{NormalizePrice}(P_{\text{fill}} + 4.50 \cdot D_{\text{SL}})$
- **Short $TP_0$:** $\text{NormalizePrice}(P_{\text{fill}} - 4.50 \cdot D_{\text{SL}})$

Serves as an extreme tail-harvesting server-side target and catastrophic disconnect safeguard while the Chandelier trailing stop governs normal trend exits.

### 6.3 Commission-Inclusive Break-Even Lock (Fixed at $+1.20R$)
Let $C_{\text{price}}$ be the round-turn commission converted into price units per 1.0 lot:

$$C_{\text{price}} = \frac{\text{InpCommissionPerLotRT}}{\text{TickValue} / \text{TickSize}}$$

Define Break-Even offset $\Delta_{\text{BE}} = C_{\text{price}} + 0.05 \cdot D_{\text{SL}}$.
- **Long Activation:** When $\text{Bid} \ge P_{\text{fill}} + 1.20 \cdot D_{\text{SL}}$ and $SL_{\text{current}} < P_{\text{fill}} + \Delta_{\text{BE}}$:
  - Modify ticket $SL \leftarrow \text{NormalizePrice}(P_{\text{fill}} + \Delta_{\text{BE}})$ (verify distance from current `Bid` $>$ `FreezeLevel` and `StopsLevel`).
- **Short Activation:** When $\text{Ask} \le P_{\text{fill}} - 1.20 \cdot D_{\text{SL}}$ and ($SL_{\text{current}} == 0$ or $SL_{\text{current}} > P_{\text{fill}} - \Delta_{\text{BE}}$):
  - Modify ticket $SL \leftarrow \text{NormalizePrice}(P_{\text{fill}} - \Delta_{\text{BE}})$ (verify distance from current `Ask` $>$ `FreezeLevel` and `StopsLevel`).

### 6.4 M15 Chandelier ATR Trailing Stop (Active Post $+1.50R$)
Once a position's Maximum Favorable Excursion (MFE) since entry reaches $\ge 1.50 \cdot D_{\text{SL}}$, evaluate on **every new `PERIOD_M15` bar open** (using closed bars `shift = 1, 2, 3`):
- **Long Candidate Trail:**
  $$SL_{\text{cand,L}} = \text{NormalizePrice}\left(\max_{j \in \{1,2,3\}} \text{High}_j - k_{\text{trail}} \cdot \text{ATR}_{14,1}\right)$$
  Update server $SL \leftarrow SL_{\text{cand,L}}$ iff:
  $$SL_{\text{cand,L}} > SL_{\text{current}} + 0.05 \cdot \text{ATR}_{14,1} \quad \land \quad (\text{Bid} - SL_{\text{cand,L}}) > \max(\text{StopsLevel}, \text{FreezeLevel}) \cdot \text{Point}$$
- **Short Candidate Trail:**
  $$SL_{\text{cand,S}} = \text{NormalizePrice}\left(\min_{j \in \{1,2,3\}} \text{Low}_j + k_{\text{trail}} \cdot \text{ATR}_{14,1}\right)$$
  Update server $SL \leftarrow SL_{\text{cand,S}}$ iff:
  $$SL_{\text{cand,S}} < SL_{\text{current}} - 0.05 \cdot \text{ATR}_{14,1} \quad \land \quad (SL_{\text{cand,S}} - \text{Ask}) > \max(\text{StopsLevel}, \text{FreezeLevel}) \cdot \text{Point}$$
  where $k_{\text{trail}} = \text{InpTrailATR}$ (**Optimizable**, default `2.20`).

### 6.5 Intraday Time Exit (Hard Flat)
- At `20:30` `T_LDN` (`20:00` `T_LDN` on Fridays), close any open EA ticket at market (subject to the 15-minute spread-normalization grace window ending unconditionally at `20:45` / `20:15` Friday).

---

## 7. Risk Management & Portfolio Circuit Breakers

### 7.1 Commission-Inclusive Fractional Position Sizing
Risk per trade is computed on conservative capital base $E_{\text{base}} = \min(\text{AccountBalance}, \text{AccountEquity})$ to prevent compounding unrealized floating gains and immediately throttle size during drawdowns:

$$R_{\text{\$}} = E_{\text{base}} \times \frac{\text{InpRiskPercent}}{100.0}$$

Monetary loss per `1.0` standard lot for stop distance $D_{\text{SL}}$ **including round-turn Raw Spread commission**:

$$\text{LossPerLot}_{\text{\$}} = \left(\frac{D_{\text{SL}}}{\text{TickSize}} \times \text{TickValueLoss}\right) + \text{InpCommissionPerLotRT}$$

Raw and normalized lot volume:

$$V_{\text{raw}} = \frac{R_{\text{\$}}}{\text{LossPerLot}_{\text{\$}}}, \qquad V_{\text{norm}} = \text{floor}\left(\frac{V_{\text{raw}}}{\text{VolStep}}\right) \times \text{VolStep}$$

- Clamp $V_{\text{norm}}$ to $[\text{VolMin}, \min(\text{VolMax}, \text{InpMaxLots})]$.
- **Small-Account Safety Gate:** If $V_{\text{raw}} < \text{VolMin}$, **abort the trade** (do NOT round up to `VolMin` if doing so causes effective risk $> 1.25 \times R_{\text{\$}}$).
- **Free Margin Gate:** Verify `OrderCalcMargin` leaves `AccountFreeMargin` $\ge 150\%$ of required margin; reduce lots by `VolStep` until satisfied or abort trade.

### 7.2 Multi-Tier Circuit Breakers (Fixed Institutional Safeguards)
1. **Daily Loss Limit (`InpMaxDailyLossPct = 2.0%`):** Track start-of-day reference equity $E_{\text{SOD}}$ at `00:55` `T_LDN`. If closed + floating EA P&L for the day $\le -2.0\% \times E_{\text{SOD}}$ (or overall account equity drops $\ge 2.5\%$ below $E_{\text{SOD}}$), force-close EA tickets and lock out new trades until next day.
2. **Maximum Equity High-Water-Mark Drawdown (`InpMaxTotalDDPct = 8.0%`):** Persist peak equity high-water mark $E_{\text{HWM}}$ in terminal Global Variables (`GlobalVariableSet`, keyed by Account Number + `InpMagicNumber`). If $\text{AccountEquity} \le E_{\text{HWM}} \times (1 - 0.08)$, liquidate EA tickets and halt trading (`EA_HALTED_MAX_DD`), requiring manual operator reset.
3. **Execution Error & Broker Rejection Cooldown:** On transient retcodes (`TRADE_RETCODE_REQUOTE`, `TRADE_RETCODE_PRICE_OFF`, `TRADE_RETCODE_CONNECTION`), retry max `2` times with `250ms` interval while re-validating spread & chase band. After `3` consecutive order failures within `5` minutes, pause entries for `30` minutes.

---

## 8. Input Parameters Specification

Parameters are strictly partitioned into **Operational/Environment**, **Fixed Structural Constants** (exposed read-only or locked during optimization), and the **5 Optimizable Strategy Parameters**.

| Parameter Name | MQL5 Type | Default Value | Optimization Status | Valid Range / Step (If Optimizable) | Functional Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Group 1: Identification & Execution** | | | | | |
| `InpMagicNumber` | `ulong` | `260815` | Fixed | — | Unique EA identifier for Hedging ticket isolation. |
| `InpTradeComment` | `string` | `"AVCSB_XAU_M15"` | Fixed | — | Order comment tag. |
| `InpMaxSpreadUSD` | `double` | `0.35` | Fixed (Broker-Calibrated) | — | Hard live spread ceiling in USD per troy oz (`Ask - Bid <= 0.35`), invariant to 2-digit vs 3-digit XAUUSD quoting. |
| `InpCommissionPerLotRT` | `double` | `7.0` | Fixed (Broker-Calibrated) | — | Round-turn raw ECN commission per 1.0 lot (account currency / USD; auto-queried from deal history once 1 trade completes if `<= 0`). |
| **Group 2: Timezone & Session (DST-Aware)** | | | | | |
| `InpBrokerTzMode` | `enum` | `TZ_AUTO_EET_DST` | Fixed | — | Server UTC conversion in Tester (`TZ_AUTO_EET_DST` or `TZ_MANUAL_UTC_OFFSET`). |
| `InpBrokerDstSchedule` | `enum` | `DST_US_SCHEDULE` | Fixed | — | Broker EET DST switch rule (`DST_US_SCHEDULE` [IC Markets/Pepperstone/FTMO] or `DST_EU_SCHEDULE`). |
| `InpManualServerUtcOffset` | `int` | `2` | Fixed | — | Manual server UTC offset hours (used only if `TZ_MANUAL_UTC_OFFSET`). |
| **Group 3: Risk & Circuit Breakers** | | | | | |
| `InpRiskPercent` | `double` | `0.50` | Fixed | — | Risk per trade as `%` of `min(Balance, Equity)` (inclusive of commission). |
| `InpMaxLots` | `double` | `20.0` | Fixed | — | Hard lot ceiling per ticket. |
| `InpMaxDailyLossPct` | `double` | `2.00` | Fixed | — | Intraday circuit breaker (`%` of start-of-day equity). |
| `InpMaxTotalDDPct` | `double` | `8.00` | Fixed | — | Hard high-water-mark equity stop-out (`%`). |
| **Group 4: Core Strategy — Optimizable (5 DOF)** | | | | | |
| `InpMaxCompRatio` | `double` | `0.42` | **OPTIMIZABLE** | `0.30` .. `0.54` (step `0.04`) | Max ratio of Asian Box Range $W_{\text{box}}$ to $\text{ADR}_{20}$. |
| `InpBreakoutBufATR` | `double` | `0.15` | **OPTIMIZABLE** | `0.05` .. `0.30` (step `0.05`) | Bid breakout buffer outside box in M15 $\text{ATR}_{14}$ multiples. |
| `InpRegimeEMAPeriod` | `int` | `200` | **OPTIMIZABLE** | `120` .. `280` (step `40`) | M15 EMA period for macro directional regime filter. |
| `InpMaxSL_ATR` | `double` | `1.60` | **OPTIMIZABLE** | `1.20` .. `2.20` (step `0.20`) | Upper cap on initial Stop Loss distance in M15 $\text{ATR}_{14}$ multiples. |
| `InpTrailATR` | `double` | `2.20` | **OPTIMIZABLE** | `1.60` .. `3.00` (step `0.20`) | M15 Chandelier ATR trailing multiplier (active post $+1.5R$). |

---

## 9. Over-Optimization Prevention & Statistical Validation Protocol

### 9.1 Degrees of Freedom Budget
- **Free Strategy Parameters:** `5` (`InpMaxCompRatio`, `InpBreakoutBufATR`, `InpRegimeEMAPeriod`, `InpMaxSL_ATR`, `InpTrailATR`).
- **Locked Microstructure Constants:** Session times (`01:00–08:00`, `08:00–16:00`, `20:30` `T_LDN`), $\text{ADR}$ lookback (`20`), $\text{ATR}$ lookback (`14`), min compression floor (`0.10`), exhaustion cap (`0.75`), chase limit (`0.35` ATR), min SL floor (`0.90` ATR), BE trigger (`1.20R`), Trail activation (`1.50R`), Ceiling TP (`4.50R`), daily loss/trade caps. **None of these constants may be unlocked during optimization.**

### 9.2 Custom MQL5 `OnTester()` Objective Function
Do **not** optimize for Net Profit or raw Profit Factor. Implement `OnTester()` returning a composite robustness score:
- Reject pass (`return 0.0`) if:
  - Total trades $< 300$ (over 3-year In-Sample) or $< 80$ per year
  - Profit Factor $< 1.25$
  - Max Equity Drawdown $> 10.0\%$ (at `0.50%` risk/trade)
  - Top 5% largest winning trades account for $> 55\%$ of total net profit (outlier dependency check)
- Otherwise return:
  $$\text{Score} = \text{RecoveryFactor} \times \sqrt{N_{\text{trades}}} \times R^2_{\text{equity}} \times \min(\text{ProfitFactor}, 2.50)$$
  *(Capping PF at `2.50` penalizes fragile low-sample outliers and rewards smooth linear equity growth).*

### 9.3 Mandatory Out-of-Sample & Stress-Testing Pipeline
1. **Tick Data Requirement:** MetaTrader 5 *"Every tick based on real ticks"* across $\ge 6\text{–}8$ years (e.g., `2018–2026`, spanning low-vol `2018–2019`, COVID shock `2020`, rate-hike cycle `2022–2023`, and high-nominal Gold regime `2024–2026` where Gold moved from `$1,800` to `$2,700+`—validating why **all** distances are ATR/ADR-normalized rather than fixed dollar/pip values!).
2. **Anchored / Rolling Walk-Forward Analysis (WFA):**
   - Rolling windows: **24 months In-Sample (IS)** $\rightarrow$ **6 months Out-of-Sample (OOS)**, stepped forward by 6 months.
   - **Parameter Plateau Rule:** Select only parameter sets where all immediate 1-step neighbors in the 5D grid remain profitable ($\text{PF} > 1.15$). Reject isolated peaks.
   - **WFE Acceptance Criterion:** Walk-Forward Efficiency (annualized OOS return-to-DD / IS return-to-DD) $\ge 0.55$, with $\ge 75\%$ of OOS windows net positive.
3. **Monte Carlo & Execution Degradation Stress Tests (2,000 Runs):**
   - **Trade Order Reshuffling (Bootstrap with replacement):** 95th percentile Max Drawdown must remain $< 1.6 \times$ historical Max Drawdown.
   - **Execution Friction Stress:** Re-run OOS with random variable latency (`100ms–500ms` in MT5 Tester) and synthetic adverse slippage of `$0.15–$0.30/oz` per fill (`2x` typical Raw Spread cost). Strategy must retain $\text{PF} \ge 1.20$.
   - **Parameter Jitter Test:** Perturb all 5 parameters simultaneously by $\pm 10\%$ uniform noise across 200 runs; $> 85\%$ of perturbed runs must remain profitable.
4. **Cross-Broker Feed Verification:** Validate identical OOS parameter vector on at least two independent Raw Spread LP feeds (e.g., IC Markets / Pepperstone vs Darwinex / FTMO) to verify invariance to LP tick filtering.

---

## 10. Edge Cases & Implementation Checklist for Phase 2 (Coding)

1. **Nominal Gold Price Scaling Invariance:** Zero hardcoded pip/point distances may appear in strategy logic. Every threshold uses `ATR`, `ADR`, or explicit USD spread (`InpMaxSpreadUSD`), ensuring identical behavior whether XAU/USD trades at `$1,300` or `$3,500+`.
2. **Terminal Restart / Crash Recovery:** On `OnInit()`, scan existing open tickets matching `(_Symbol, InpMagicNumber)`, reconstruct `InitialSLDistance` (stored in a persistent local CSV/binary state file or inferred via `GlobalVariable` keyed by `PositionTicket`), and seamlessly resume Break-Even, Chandelier Trail, and `20:30` `T_LDN` flat management.
3. **Partial Fill Handling:** Under `ORDER_FILLING_IOC`, always read actual filled volume and weighted open price from the resulting position ticket rather than assuming requested price/volume.
4. **Zero Indicator Handle Leaks:** Create `iATR` and `iMA` handles once in `OnInit()`, verify `BarsCalculated(handle)` before `CopyBuffer()`, and release handles cleanly in `OnDeinit()`.

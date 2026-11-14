# Technical Specification: BTC/USD Volatility Squeeze Impulse Breakout (VSIB-M15)
**Target Platform:** MetaTrader 5 (MQL5)  
**Target Instrument:** BTC/USD CFD (Raw Spread, Retail Hedging Account)  
**Document Phase:** Quantitative Architecture & Implementation Specification (Pre-Code Phase)  
**Strategy Classification:** Intraday Volatility Compression–Expansion Breakout (100% Technical / Algorithmic)

---

## 1. Architectural Overview & Design Philosophy

**VSIB-M15** exploits a structural inefficiency specific to Bitcoin: alternating regimes of low-liquidity order-book coiling followed by violent directional liquidation cascades propagated from perpetual futures venues into spot/CFD liquidity provider (LP) feeds.

Because CFD Raw Spread execution imposes non-trivial round-turn friction (bid-ask spread + explicit commission + stop/market slippage) without maker rebates or true L2 order-book visibility, high-frequency sub-minute scalping exhibits negative net expectancy after costs. VSIB-M15 operates on **M15 execution bars** conditioned on **H1 structural trend alignment**, filtering exclusively for high-liquidity institutional hours and requiring verified multi-bar volatility compression prior to breakout expansion.

### System Execution Topology

```mermaid
flowchart TD
    A[Tick Arrival: OnTick] --> B{Hard Equity / Time Guard?}
    B -- Daily DD Breached or Friday Cutoff --> C[Emergency Close Strategy Positions & Lock Until Next Session]
    B -- Normal --> D{New M15 Bar Open?}
    D -- No --> E[Return / Await Server-Side SL]
    D -- Yes --> F[Refresh Closed Bar Buffers: M15 shift 1..N & H1 shift 1..2]
    F --> G{Open Strategy Position Exists?}
    G -- Yes --> H[Execute Position Lifecycle Manager]
    H --> H1[Check Pre-Rollover Unproven Exit]
    H1 --> H2[Check 16-Bar Stagnation Time Stop]
    H2 --> H3[Update Break-Even & Monotonic Chandelier ATR Trail]
    G -- No --> I{Session, Day, Rollover & Spread Gates Pass?}
    I -- No --> E
    I -- Yes --> J{Squeeze Armed on Bars 2..5?}
    J -- No --> E
    J -- Yes --> K{Bar 1 Expansion + Donchian Break + ER + Exhaustion Cap + H1 EMA Filter?}
    K -- No --> E
    K -- Long / Short Valid --> L[Compute Commission-Adjusted Lot Size & Margin Check]
    L --> M[Dispatch Market Order with Atomic Server-Side SL & MagicNumber]
```

---

## 2. Execution Environment & Account Constraints

### 2.1 Mandatory `OnInit()` Environment Validation
The Expert Advisor must validate the runtime environment before arming trading logic and return `INIT_FAILED` (or `INIT_PARAMETERS_INCORRECT` for invalid user inputs) with explicit journal logging if violated:

1. **Account Margin Mode:** `AccountInfoInteger(ACCOUNT_MARGIN_MODE)` MUST equal `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING`.
2. **Trade Permissions:** Verify `TERMINAL_TRADE_ALLOWED`, `MQL_TRADE_ALLOWED`, and `SymbolInfoInteger(_Symbol, SYMBOL_TRADE_MODE) == SYMBOL_TRADE_MODE_FULL`.
3. **Filling Policy Auto-Detection:** Query `SymbolInfoInteger(_Symbol, SYMBOL_FILLING_MODE)` bitmask and bind filling policy in strict priority:
   - `SYMBOL_FILLING_FOK` $\rightarrow$ `ORDER_FILLING_FOK`
   - `SYMBOL_FILLING_IOC` $\rightarrow$ `ORDER_FILLING_IOC`
   - Fallback $\rightarrow$ `ORDER_FILLING_RETURN`
4. **Hedging Position Isolation Rules:**
   - All orders and position queries MUST filter strictly by `_Symbol` AND `InpMagicNumber`.
   - Although deployed on a **Hedging** account (allowing coexistence with other EAs/manual positions on BTC/USD without netting interference), this strategy instance enforces **maximum 1 active position at any time** (`MaxConcurrentPositions = 1`). Simultaneous opposing positions ("hedging locks") within the same instance are strictly prohibited because they incur double commission and negative swap with zero alpha.
5. **Broker UTC Time Offset Calibration:**
   - All session times in specification are referenced in **UTC**.
   - Compute `BrokerToUTCOffsetSec = TimeGMT() - TimeTradeServer()` dynamically (re-evaluated once per H1 bar to automatically accommodate US/EU Daylight Saving Time shifts on broker servers; in Strategy Tester where `TimeGMT()` equals `TimeTradeServer()` unless configured, provide `InpManualBrokerUTCOffsetHours` override when `MQLInfoInteger(MQL_TESTER) == true` and `InpUseAutoGMTOffset == false`).

---

## 3. Data Feeds, Indicators & Mathematical Definitions

All signal indicators MUST be evaluated **strictly on closed bars** at the opening tick of a new `PERIOD_M15` bar to guarantee zero intrabar repainting and deterministic parity between "Every Tick based on Real Ticks" and live execution.

### 3.1 Bar Indexing Convention
- `shift = 0`: Currently forming M15 bar (used ONLY for current `Ask`, `Bid`, and bar open timestamp `Time[0]`).
- `shift = 1`: Most recently closed M15 bar (Trigger / Expansion bar).
- `shift = 2 .. N+1`: Historical closed M15 bars prior to the trigger bar.
- **Higher Timeframe (`PERIOD_H1`) Zero-Lookahead Rule:** Read `PERIOD_H1` indicator buffers starting at **H1 `shift = 1` and `shift = 2`**. Never read H1 `shift = 0`, because at M15 timestamps `:15`, `:30`, and `:45`, H1 `shift = 0` is an incomplete bar that would introduce lookahead bias in historical array alignment or intrabar drift.

### 3.2 Indicator Handles (Created Once in `OnInit`, Released in `OnDeinit`)
1. **Bollinger Bands (`hBB_M15`):** `iBands(_Symbol, PERIOD_M15, InpBBPeriod, 0, InpBBStdDev, PRICE_CLOSE)`
   - Fixed defaults: `InpBBPeriod = 20`, `InpBBStdDev = 2.0`.
   - Buffers: `BB_Mid[s]` (buffer 0), `BB_Upper[s]` (buffer 1), `BB_Lower[s]` (buffer 2).
2. **Average True Range (`hATR_M15`):** `iATR(_Symbol, PERIOD_M15, InpATRPeriod)`
   - Fixed default: `InpATRPeriod = 14`.
   - Buffer: `ATR[s]` (buffer 0).
3. **Keltner Channel (`KC` — Derived In-Memory, No Separate Custom Indicator Dependency):**
   - Basis equals `BB_Mid[s]` (20-period SMA of Close):
     $$\text{KC\_Upper}[s] = \text{BB\_Mid}[s] + \text{InpSqueezeMult} \times \text{ATR}[s]$$
     $$\text{KC\_Lower}[s] = \text{BB\_Mid}[s] - \text{InpSqueezeMult} \times \text{ATR}[s]$$
4. **Higher-Timeframe Trend Filter (`hEMA_H1`):** `iMA(_Symbol, PERIOD_H1, InpHTFEMAPeriod, 0, MODE_EMA, PRICE_CLOSE)`
   - Fixed default: `InpHTFEMAPeriod = 50`.
   - Buffers read at H1 closed shifts: `EMA_H1[1]` and `EMA_H1[2]`.

### 3.3 Custom Derived Metrics (Computed on Closed M15 Price Arrays)
1. **Prior Structural Donchian Channel (`DonchianHigh_Prior`, `DonchianLow_Prior`):**
   Computed strictly over shifts `2` through `InpDonchianPeriod + 1` (excluding trigger bar `1`):
   $$\text{DonchianHigh\_Prior} = \max_{k \in \{2, \dots, \text{InpDonchianPeriod}+1\}} \text{High}[k]$$
   $$\text{DonchianLow\_Prior} = \min_{k \in \{2, \dots, \text{InpDonchianPeriod}+1\}} \text{Low}[k]$$

2. **Kaufman Efficiency Ratio (`ER` on shift `1`, fixed lookback $L_{ER} = 10$):**
   $$\text{ER}[1] = \frac{|\text{Close}[1] - \text{Close}[1 + L_{ER}]|}{\sum_{k=1}^{L_{ER}} |\text{Close}[k] - \text{Close}[k+1]|}$$
   *Edge case guard:* If denominator $\le \text{Point} \times 0.1$, set $\text{ER}[1] = 0.0$.

3. **Trigger Bar True Range (`TR[1]`):**
   $$\text{TR}[1] = \max\left(\text{High}[1] - \text{Low}[1],\ |\text{High}[1] - \text{Close}[2]|,\ |\text{Low}[1] - \text{Close}[2]|\right)$$

---

## 4. Exact Entry Logic

An entry order is dispatched at the open of M15 bar `[0]` if and only if **all** Regime Gates, Volatility Compression Conditions, and Directional Trigger Conditions evaluate to `true` simultaneously.

### 4.1 Global Regime & Execution Gates (Direction-Agnostic)
| Gate ID | Condition | Mathematical / Algorithmic Rule | Purpose |
| :--- | :--- | :--- | :--- |
| **G1** | Flat Position Check | Count of open positions matching `_Symbol` and `InpMagicNumber` == `0` | Prevents overlapping exposure |
| **G2** | Weekday Liquidity Filter | Current UTC Day-of-Week $\in \{\text{Mon (1)}, \text{Tue (2)}, \text{Wed (3)}, \text{Thu (4)}, \text{Fri (5)}\}$ | Excludes weekend thin liquidity & wide CFD markups |
| **G3** | Active Intraday Session | Current UTC time $t_{\text{UTC}} \in [\text{InpSessionStartUTC}, \text{InpSessionEndUTC})$ (`07:00` to `20:30` UTC default) | Restricts entries to London + NY institutional & ETF flow; avoids 22:00 UTC swap rollover |
| **G4** | Friday Pre-Close Block | If UTC Day == Friday, $t_{\text{UTC}} < \text{19:00 UTC}$ | Prevents opening new trades immediately before Friday `21:00 UTC` hard flat |
| **G5** | Daily Drawdown Circuit Breaker | Realized + Unrealized PnL since `00:00 UTC` $> -\text{InpMaxDailyLossPct} \times \text{DayStartEquity}$ | Caps catastrophic single-day tail risk |
| **G6** | Dynamic Spread Filter | $(\text{Ask} - \text{Bid}) \le \text{InpMaxSpreadATRFrac} \times \text{ATR}[1]$ | Blocks execution during LP liquidity vacuums or spread spikes |
| **G7** | Volatility Floor Filter | $\frac{\text{ATR}[1]}{\text{Close}[1]} \ge \text{InpMinATRPct}$ (`0.0015` = 15 bps default) | Ensures M15 volatility is large enough to overcome Raw Spread + Commission |

### 4.2 Volatility Compression Arming (`SqueezeArmed`)
Define single-bar compression predicate for shift $s \in \{2, 3, 4, 5\}$:
$$\text{IsCompressed}(s) \iff \left(\text{BB\_Upper}[s] < \text{KC\_Upper}[s]\right) \land \left(\text{BB\_Lower}[s] > \text{KC\_Lower}[s]\right)$$
Note that because $\text{BB\_Mid}[s] \equiv \text{KC\_Mid}[s]$, this simplifies identically to:
$$\text{BB\_Upper}[s] - \text{BB\_Mid}[s] < \text{InpSqueezeMult} \times \text{ATR}[s]$$

**Arming Condition:**
$$\text{SqueezeArmed} \iff \sum_{s=2}^{5} \mathbb{I}\left(\text{IsCompressed}(s)\right) \ge 3$$
*(At least 3 of the 4 closed bars immediately preceding the breakout bar `[1]` were inside a Keltner volatility squeeze.)*

### 4.3 Long Entry Trigger & Invalidations
Execute **BUY Market** (`ORDER_TYPE_BUY` at `Ask`) when `G1..G7` and `SqueezeArmed` are `true`, AND:
1. **Structural Channel Breakout:** $\text{Close}[1] > \text{DonchianHigh\_Prior}$
2. **Volatility Release Confirmation:** $\text{Close}[1] > \text{BB\_Upper}[1]$
3. **Impulse Candle Body Quality:** $\frac{\text{Close}[1] - \text{Open}[1]}{\text{High}[1] - \text{Low}[1]} \ge 0.50$ *(prevents shooting-star upper-wick fakeouts)*
4. **Path Efficiency Filter:** $\text{ER}[1] \ge \text{InpMinER}$ (`0.35` fixed)
5. **HTF Structural Alignment:** $\text{Close}[1] > \text{EMA\_H1}[1] \land \text{EMA\_H1}[1] > \text{EMA\_H1}[2]$
6. **Anti-Exhaustion Invalidation (Must NOT Trigger):** $\text{TR}[1] \le \text{InpMaxExhaustionATR} \times \text{ATR}[2]$ (`3.5` fixed). *If $\text{TR}[1] > 3.5 \times \text{ATR}[2]$, the signal is invalidated as a news/slippage exhaustion spike.*

### 4.4 Short Entry Trigger & Invalidations
Execute **SELL Market** (`ORDER_TYPE_SELL` at `Bid`) when `G1..G7` and `SqueezeArmed` are `true`, AND:
1. **Structural Channel Breakout:** $\text{Close}[1] < \text{DonchianLow\_Prior}$
2. **Volatility Release Confirmation:** $\text{Close}[1] < \text{BB\_Lower}[1]$
3. **Impulse Candle Body Quality:** $\frac{\text{Open}[1] - \text{Close}[1]}{\text{High}[1] - \text{Low}[1]} \ge 0.50$
4. **Path Efficiency Filter:** $\text{ER}[1] \ge \text{InpMinER}$ (`0.35` fixed)
5. **HTF Structural Alignment:** $\text{Close}[1] < \text{EMA\_H1}[1] \land \text{EMA\_H1}[1] < \text{EMA\_H1}[2]$
6. **Anti-Exhaustion Invalidation (Must NOT Trigger):** $\text{TR}[1] \le \text{InpMaxExhaustionATR} \times \text{ATR}[2]$ (`3.5` fixed).

---

## 5. Exact Exit Logic & Position Lifecycle Management

Let $P_{\text{entry}}$ be the actual fill price (`POSITION_PRICE_OPEN`), $R_0 = \text{InpSLATRMult} \times \text{ATR}_{\text{entry}}$ be the initial stop distance stored persistently (via deterministic calculation or GlobalVariable / position comment recovery across terminal restarts), and $V$ be position volume.

```mermaid
stateDiagram-v2
    [*] --> OpenInitialRisk : Market Fill + Hard Server SL (P_entry ∓ R_0)
    OpenInitialRisk --> ClosedSL : Intra-bar Price Hits Hard SL
    OpenInitialRisk --> ClosedStagnation : Age >= 16 M15 Bars AND Unrealized < +0.5 R_0
    OpenInitialRisk --> ClosedRollover : UTC == 21:45 AND SL Not Yet >= BreakEven
    OpenInitialRisk --> ProtectedBE : Closed M15 Close[1] Reaches +1.5 R_0
    ProtectedBE --> TrailingChandelier : Chandelier SL Exceeds BE SL
    ProtectedBE --> ClosedBE : Intra-bar Price Hits BE+Fee SL
    TrailingChandelier --> TrailingChandelier : Monotonic SL Ratchet on New M15 Close
    TrailingChandelier --> ClosedTrail : Intra-bar Price Hits Trailed SL
    OpenInitialRisk --> ClosedWeekend : Friday 21:00 UTC Hard Flat
    ProtectedBE --> ClosedWeekend : Friday 21:00 UTC Hard Flat
    TrailingChandelier --> ClosedWeekend : Friday 21:00 UTC Hard Flat
```

### 5.1 Initial Stop-Loss (`SL`) & Take-Profit (`TP`)
- **Initial `SL`:**
  - Long: $\text{NormalizeDouble}(P_{\text{entry}} - \text{InpSLATRMult} \times \text{ATR}[1],\ \text{\_Digits})$
  - Short: $\text{NormalizeDouble}(P_{\text{entry}} + \text{InpSLATRMult} \times \text{ATR}[1],\ \text{\_Digits})$
  - Enforce minimum broker stop distance: $\max(\text{SL\_Dist},\ (\text{SYMBOL\_TRADE\_STOPS\_LEVEL} + 2) \times \text{\_Point})$.
  - Attach `sl` directly in `MqlTradeRequest`. If `SYMBOL_TRADE_EXECUTION_MARKET` policy rejects atomic SL attachment, immediately issue `TRADE_ACTION_SLTP` within the same tick and close the position immediately if modification fails after 3 retries.
- **Initial `TP`:** `0.0` (Uncapped to capture fat-tailed right-skewed BTC liquidation cascades). Optional catastrophe server-side ceiling `InpCatastropheTPATRMult` (`0.0` = disabled by default).

### 5.2 Break-Even (`BE`) Lock (Evaluated on New M15 Bar Open)
- **Trigger Condition:**
  - Long: $\text{Close}[1] \ge P_{\text{entry}} + \text{InpBETriggerR} \times R_0$ (fixed `InpBETriggerR = 1.50`)
  - Short: $\text{Close}[1] \le P_{\text{entry}} - \text{InpBETriggerR} \times R_0$
- **Break-Even Target Price (`SL_BE`):**
  Compute price offset covering round-turn commission plus `0.10 * ATR_entry` slippage buffer:
  $$\Delta_{\text{fee}} = \left(\frac{\text{InpCommissionPerLotRT}}{\text{TickValue}} \times \text{TickSize}\right) + 0.10 \times \text{ATR}_{\text{entry}}$$
  - Long: $\text{SL}_{\text{BE}} = P_{\text{entry}} + \Delta_{\text{fee}}$
  - Short: $\text{SL}_{\text{BE}} = P_{\text{entry}} - \Delta_{\text{fee}}$

### 5.3 Monotonic Chandelier ATR Trailing Stop (Evaluated on New M15 Bar Open)
Once the position has achieved at least Break-Even eligibility (or whenever the Chandelier level exceeds $\text{SL}_{\text{BE}}$), compute the highest high / lowest low recorded across closed M15 bars since `POSITION_TIME`:
- **Long Candidate SL:**
  $$\text{SL}_{\text{trail}} = \left(\max_{t_k \ge t_{\text{entry}}} \text{High}[k]\right) - \text{InpTrailATRMult} \times \text{ATR}[1]$$
  Modify server-side `SL` if and only if:
  $$\text{SL}_{\text{trail}} > \max(\text{CurrentSL},\ \text{SL}_{\text{BE}}) + \text{MinStepPoints}$$
  and $\text{Bid} - \text{SL}_{\text{trail}} > (\text{SYMBOL\_TRADE\_STOPS\_LEVEL}) \times \text{\_Point}$.
- **Short Candidate SL:**
  $$\text{SL}_{\text{trail}} = \left(\min_{t_k \ge t_{\text{entry}}} \text{Low}[k]\right) + \text{InpTrailATRMult} \times \text{ATR}[1]$$
  Modify server-side `SL` if and only if:
  $$\text{SL}_{\text{trail}} < \min(\text{CurrentSL},\ \text{SL}_{\text{BE}}) - \text{MinStepPoints}$$
  and $\text{SL}_{\text{trail}} - \text{Ask} > (\text{SYMBOL\_TRADE\_STOPS\_LEVEL}) \times \text{\_Point}$.
*(Where `MinStepPoints = 0.05 * ATR[1]` prevents micro-modifications that trigger broker anti-spam limits.)*

### 5.4 Time & Session Exits
1. **Stagnation Time Stop (M15 Bar Open Check):**
   If elapsed closed M15 bars since entry $\ge \text{InpTimeStopBars}$ (`16` bars = 4 hours) AND current unrealized profit at `Close[1]` $< +0.50 \times R_0$, close position at market.
2. **Pre-Rollover Unproven Trade Exit (`21:45 UTC` Check on `OnTick`):**
   At $t_{\text{UTC}} \ge \text{21:45}$ (15 minutes prior to NY 17:00 daily CFD rollover/swap and LP spread blowout):
   - If `CurrentSL` has **NOT** yet reached at least `P_entry` (i.e., trade is not yet risk-free at Break-Even), close position at market.
   - If `CurrentSL` is already locked at or beyond Break-Even, allow position to ride overnight with its hard server-side `SL` intact.
3. **Friday Weekend Hard Flat (`Friday 21:00 UTC` Check on `OnTick`):**
   Close **all** open positions matching `_Symbol` and `InpMagicNumber` at market on Friday $t_{\text{UTC}} \ge \text{21:00}$ to eliminate weekend LP spread markups, triple/weekend swaps, and CME Sunday gap risk.

---

## 6. Risk Management & Position Sizing Specification

### 6.1 Commission-Inclusive Fractional Equity Sizing
Using `AccountInfoDouble(ACCOUNT_EQUITY)` (never `ACCOUNT_BALANCE`, ensuring automatic downward scaling during drawdowns):

1. **Risk Budget in Account Currency:**
   $$\text{RiskMoney} = \text{Equity} \times \frac{\text{InpRiskPct}}{100.0}$$
2. **Per-Lot Loss at Initial Stop-Loss (Including Raw Spread Commission & Slippage Allowance):**
   Use `OrderCalcProfit(ORDER_TYPE_BUY, _Symbol, 1.0, EntryPrice, InitialSL, lossOneLot)` to handle cross-currency account denominations accurately (e.g., EUR or GBP account trading BTCUSD), falling back to `TickValue/TickSize` only if needed:
   $$\text{TotalRiskPerLot} = |\text{lossOneLot}| + \text{InpCommissionPerLotRT} \times \text{AccountCurrencyConvFactor} + \left(\text{InpSlippageBufferATR} \times \text{ATR}[1] \times \frac{\text{TickValue}}{\text{TickSize}}\right)$$
3. **Raw & Normalized Volume:**
   $$V_{\text{raw}} = \frac{\text{RiskMoney}}{\text{TotalRiskPerLot}}$$
   $$V_{\text{norm}} = \left\lfloor \frac{V_{\text{raw}}}{V_{\text{step}}} \right\rfloor \times V_{\text{step}}$$
   - Note: Always **floor** (`MathFloor`) to `SYMBOL_VOLUME_STEP`, never round up.
   - If $V_{\text{norm}} < \text{SYMBOL\_VOLUME\_MIN}$, **abort trade** (log insufficient equity for minimum lot risk constraint; NEVER force `VOLUME_MIN` if doing so breaches `InpRiskPct`).
   - Clamp upper bound to `SYMBOL_VOLUME_MAX`.
4. **Free Margin Cap Check:**
   Compute required margin via `OrderCalcMargin(orderType, _Symbol, V_norm, EntryPrice, marginReq)`. If `marginReq > AccountInfoDouble(ACCOUNT_MARGIN_FREE) * (InpMaxMarginUsagePct / 100.0)`, scale $V_{\text{norm}}$ down to the maximum volume satisfying the cap (floored to `V_step`).

### 6.2 Portfolio & Intraday Circuit Breakers
- **Daily Loss Limit (`InpMaxDailyLossPct = 2.0%`):** Track `DayStartEquity` latched at `00:00 UTC` (persisted in Terminal `GlobalVariableSet` keyed by Account + Symbol + MagicNumber so terminal restarts do not reset the daily counter). If `(CurrentEquity - DayStartEquity) / DayStartEquity <= -0.02`, close any open strategy position and disable new entries until the next `00:00 UTC` rollover.
- **Consecutive Loss Cooldown (`InpMaxConsecLossesDay = 3`):** After 3 losing closed deals within the same UTC day, halt entries until `00:00 UTC`.

---

## 7. Anti-Overfitting Partition: Fixed vs. Optimizable Parameters

To maximize Deflated Sharpe Ratio (DSR) and keep total parameter space degrees of freedom strictly bounded ($N_{\text{opt}} = 4$, full grid = $500$ combinations), all parameters are partitioned a priori:

### 7.1 Complete MQL5 Input Parameter Specification

| Input Identifier | MQL5 Type | Default | Class | Valid Optimization Range / Step | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Group: Core Strategy (Optimizable — 4 DOF)** | | | | | |
| `InpSqueezeMult` | `double` | `1.50` | **OPTIMIZABLE** | `1.20` – `1.80`, step `0.15` (5 pts) | Keltner ATR width threshold defining squeeze tightness |
| `InpDonchianPeriod` | `int` | `20` | **OPTIMIZABLE** | `12` – `28`, step `4` (5 pts) | Structural breakout lookback (3h to 7h on M15) |
| `InpSLATRMult` | `double` | `2.00` | **OPTIMIZABLE** | `1.50` – `2.50`, step `0.25` (5 pts) | Initial server-side SL distance in M15 ATR(14) |
| `InpTrailATRMult` | `double` | `3.00` | **OPTIMIZABLE** | `2.50` – `4.00`, step `0.50` (4 pts) | Chandelier trailing stop multiplier (`> InpSLATRMult`) |
| **Group: Structural Priors (Strictly Fixed)** | | | | | |
| `InpBBPeriod` | `int` | `20` | FIXED | Do Not Optimize | Canonical Bollinger/Keltner baseline period |
| `InpBBStdDev` | `double` | `2.00` | FIXED | Do Not Optimize | Standard 2-sigma Gaussian reference band |
| `InpATRPeriod` | `int` | `14` | FIXED | Do Not Optimize | Wilder canonical volatility lookback |
| `InpHTFEMAPeriod` | `int` | `50` | FIXED | Do Not Optimize | H1 structural regime (~2 trading days) |
| `InpMinER` | `double` | `0.35` | FIXED | Do Not Optimize | 10-bar Kaufman Efficiency Ratio noise floor |
| `InpMaxExhaustionATR` | `double` | `3.50` | FIXED | Do Not Optimize | Rejects freak news/liquidation climax bars |
| `InpBETriggerR` | `double` | `1.50` | FIXED | Do Not Optimize | Favorable excursion required before BE lock |
| `InpTimeStopBars` | `int` | `16` | FIXED | Do Not Optimize | 4-hour stagnation exit if profit `< +0.5R` |
| **Group: Session & Execution Filters (Broker-Calibrated / Fixed)** | | | | | |
| `InpSessionStartUTC` | `string` | `"07:00"` | FIXED | Do Not Optimize | London Open liquidity onset |
| `InpSessionEndUTC` | `string` | `"20:30"` | FIXED | Do Not Optimize | Pre-US close / pre-rollover entry cutoff |
| `InpUseAutoGMTOffset` | `bool` | `true` | FIXED | Broker Config | Auto-computes `TimeGMT() - TimeTradeServer()` |
| `InpManualBrokerUTCOffsetHours` | `int` | `2` | FIXED | Broker Tester Config | Used in Strategy Tester when `InpUseAutoGMTOffset=false` |
| `InpMaxSpreadATRFrac` | `double` | `0.12` | FIXED | Do Not Optimize | Max allowable Ask-Bid spread as fraction of M15 ATR |
| `InpMinATRPct` | `double` | `0.0015` | FIXED | Do Not Optimize | 15 bps minimum ATR/Price floor |
| **Group: Risk & Execution Engineering (User / Account Config)** | | | | | |
| `InpRiskPct` | `double` | `0.50` | FIXED | Account Risk Policy | Equity % risked per trade (0.50% institutional baseline) |
| `InpCommissionPerLotRT` | `double` | `10.0` | FIXED | Broker Contract Spec | Round-turn raw commission per 1.0 lot in USD |
| `InpSlippageBufferATR` | `double` | `0.05` | FIXED | Do Not Optimize | Conservative slippage reserve in sizing denominator |
| `InpMaxDailyLossPct` | `double` | `2.00` | FIXED | Account Risk Policy | Hard UTC daily equity drawdown circuit breaker |
| `InpMaxConsecLossesDay`| `int` | `3` | FIXED | Account Risk Policy | Max consecutive losses per UTC day |
| `InpMaxMarginUsagePct` | `double` | `40.0` | FIXED | Account Risk Policy | Maximum free margin utilization per position |
| `InpDeviationPoints` | `ulong` | `50` | FIXED | Broker Execution | Max acceptable deviation in `_Point` on Market/IOC |
| `InpMagicNumber` | `ulong` | `20261114` | FIXED | Instance ID | Unique strategy identifier for Hedging isolation |

### 7.2 Parameter Constraint Enforcement in `OnInit()`
Reject parameter combinations (`return INIT_PARAMETERS_INCORRECT`) during optimization if:
- `InpTrailATRMult <= InpSLATRMult` (invalidates asymmetric tail-harvesting premise and wastes grid evaluations).
- `InpRiskPct <= 0.0 || InpRiskPct > 2.0`.
- `InpSqueezeMult <= 0.5 || InpDonchianPeriod < 5`.

---

## 8. Execution Robustness, State Persistence & Validation Protocol

### 8.1 Terminal Restart & Crash Recovery
Because initial stop distance $R_0$ and $\text{ATR}_{\text{entry}}$ govern Break-Even (`+1.5R`) and Time Stop (`+0.5R`) evaluations across multi-hour holds, they MUST survive MT5 terminal restarts:
- Upon fill confirmation (`OnTradeTransaction` or immediate post-fill ticket lookup), store `GlobalVariableSet(Prefix + IntegerToString(PositionTicket) + "_ATR", ATR_entry)` and `GlobalVariableSet(Prefix + IntegerToString(PositionTicket) + "_R0", R0)`.
- Clean up stale ticket GlobalVariables when positions close.
- Fallback formula if GlobalVariables are cleared externally: reconstruct $R_0$ from `PositionGetDouble(POSITION_PRICE_OPEN)` and historical `iATR` at `iBarShift(_Symbol, PERIOD_M15, PositionGetInteger(POSITION_TIME)) + 1`.

### 8.2 Order Error Handling Matrix
- Retcodes `TRADE_RETCODE_REQUOTE`, `TRADE_RETCODE_PRICE_OFF`, `TRADE_RETCODE_CONNECTION`: Retry up to 3 times with 150ms `Sleep()`, re-verifying Gate `G6` (Spread Filter) before each retry.
- Retcodes `TRADE_RETCODE_NO_MONEY`, `TRADE_RETCODE_MARKET_CLOSED`, `TRADE_RETCODE_TRADE_DISABLED`: Abort immediately without retry; log critical diagnostic.

### 8.3 Mandatory Statistical Validation Protocol (Post-Implementation Phase)
1. **Tick Data Quality:** MT5 Strategy Tester in **"Every tick based on real ticks"** mode using target Raw Spread CFD broker feed across $\ge 4$ years covering distinct BTC macro regimes (bull expansion, bear contraction, lateral consolidation).
2. **Walk-Forward Matrix (WFM):** Rolling 12-month In-Sample (IS) / 3-month Out-of-Sample (OOS) windows optimizing custom criterion:
   $$\text{Fitness} = \text{ProfitFactor}_{\text{capped}\le 3.0} \times \ln(N_{\text{trades}}) \times \frac{\text{NetProfit}}{\text{MaxEquityDD}} \quad (\text{set to } -999 \text{ if } N_{\text{trades}} < 40 \text{ per year})$$
3. **Parameter Neighborhood Stability:** Selected parameter vector must sit on a flat 4D plateau where all $\pm 1$-step neighbors retain positive expectancy and $\ge 75\%$ of peak Calmar ratio.
4. **Monte Carlo Stress Tests ($\ge 2,000$ permutations):**
   - Trade sequence reshuffling with 95th-percentile Max Drawdown $< 12\%$ at $0.5\%$ risk/trade.
   - Execution degradation injection: $+50\%$ spread widening, random slippage up to $0.15 \times \text{ATR}$ on stop-outs, and $10\%$ random missed winners.

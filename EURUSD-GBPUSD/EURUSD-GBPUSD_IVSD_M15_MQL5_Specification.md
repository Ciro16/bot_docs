# Technical Specification: Intraday Volatility-Normalized Session Displacement (IVSD-M15)

**Target Platform:** MetaTrader 5 (MQL5)  
**Market & Execution Mode:** Spot FX CFDs | Raw Spread (ECN/STP Commission) | Retail Hedging (`ACCOUNT_MARGIN_MODE_RETAIL_HEDGING`)  
**Primary Instruments:** `EURUSD`, `GBPUSD`  
**Execution Timeframe:** `PERIOD_M15` (single-timeframe self-contained series; zero multi-timeframe synchronization dependency)  
**Document Scope:** Complete unambiguous functional, mathematical, and architectural specification for Phase 2 EA implementation. Contains **no MQL5 source code**.

---

## 1. System Architecture & Execution Model

### 1.1 Design Principles
1. **100% Technical & Microstructural:** Zero reliance on external news calendars or fundamental feeds. Macro volatility shocks (e.g., CPI/NFP) are filtered endogenously via live spread gates, candle-exhaustion caps, and volatility-ratio bounds.
2. **DST-Invariant Session Clock:** All session gates are evaluated in **London Local Time (`Europe/London`)** and **New York Local Time (`America/New_York`)** derived algorithmically from `TimeGMT()`, eliminating sensitivity to broker server timezone offsets (`GMT+2`/`GMT+3`).
3. **Closed-Bar Signal Generation, Tick-Level Risk Protection:**
   - Entry signals, indicator values, Chandelier trailing updates, and stagnation exits evaluate strictly on **completed bar `[1]`** at the opening tick of bar `[0]` (with a bounded spread-retry window).
   - Hard Stop-Loss (SL) and Hard Take-Profit (TP) reside **server-side** on the broker order book from trade inception.
   - Break-even activation and intraday mandatory flat-time liquidation execute at **tick resolution** (`OnTick()` / `OnTimer()`).
4. **Strict Isolation under Hedging:** Positions and deals are filtered strictly by `Symbol() == _Symbol` AND `POSITION_MAGIC == InpMagicNumber`. One active position maximum per `(Symbol, MagicNumber)` instance (`MaxOpenPositions = 1`).

### 1.2 High-Level Execution Flowchart

```
┌──────────────────────────────────────────────────────────────────────────┐
│                              OnTick() / OnTimer(1s)                      │
└───────────────────────────────────────┬──────────────────────────────────┘
                                        ▼
                       ┌────────────────────────────────┐
                       │ 1. Terminal & Account Gate     │
                       │ - Hedging Mode Confirmed       │
                       │ - AlgoTrading Permitted        │
                       │ - Daily Drawdown Breaker OK    │
                       └────────────────┬───────────────┘
                                        │ Pass
                                        ▼
                       ┌────────────────────────────────┐
                       │ 2. Open Position Management    │
                       │ (Filter: _Symbol + MagicNumber)│
                       └────────┬───────────────┬───────┘
                   Has Position │               │ Flat (0 Positions)
                                ▼               ▼
        ┌──────────────────────────────┐  ┌────────────────────────────────┐
        │ - Mandatory Flat Time Check  │  │ 3. New Bar / Retry Window Gate │
        │   (>= 16:00 NY -> Close Mkt) │  │ - Bar[0] Open OR Pending Retry │
        │ - Tick-Level Net Break-Even  │  │   (Elapsed <= InpRetrySec)     │
        │   (>= 1.0R -> Entry + Costs) │  └────────────────┬───────────────┘
        │ - New Bar[0] Only:           │                   │ Active Signal Check
        │   * Time Stagnation Exit     │                   ▼
        │   * Chandelier ATR Trail     │  ┌────────────────────────────────┐
        └──────────────────────────────┘  │ 4. Session & Regime Filters    │
                                          │ - Active Window (London/NY)    │
                                          │ - Daily Trade/Loss Cap OK      │
                                          │ - Volatility Ratio Gate        │
                                          │ - EMA(200) Trend + Slope Gate  │
                                          └────────────────┬───────────────┘
                                                           │ Pass
                                                           ▼
                                          ┌────────────────────────────────┐
                                          │ 5. Signal Bar[1] Trigger       │
                                          │ - Donchian(N) + Buffer Close   │
                                          │ - Body/Range >= 0.50 & Close%  │
                                          │ - Exhaustion Range <= 2.5*ATR  │
                                          └────────────────┬───────────────┘
                                                           │ Valid Trigger
                                                           ▼
                                          ┌────────────────────────────────┐
                                          │ 6. Microstructure & Risk Gate  │
                                          │ - Live Spread + Comm <= Cap    │
                                          │ - Margin & Lot Normalization   │
                                          │ - Send Market Order + SL + TP  │
                                          └────────────────────────────────┘
```

---

## 2. Time & DST Specification (Broker-Agnostic)

### 2.1 Algorithmic DST Calculation from `TimeGMT()`
To avoid curve-fitting to a specific broker's historical server offset, the EA MUST compute UTC timestamps via `TimeGMT()` and apply exact statutory DST rules:

- **UK / London Time (`Europe/London`):**
  - **BST (`UTC + 1`):** Starts **last Sunday of March at `01:00 UTC`**; ends **last Sunday of October at `01:00 UTC`**.
  - **GMT (`UTC + 0`):** All other times.
- **US / New York Time (`America/New_York`):**
  - **EDT (`UTC - 4`):** Starts **second Sunday of March at `07:00 UTC`** (`02:00 EST`); ends **first Sunday of November at `06:00 UTC`** (`02:00 EDT`).
  - **EST (`UTC - 5`):** All other times.

### 2.2 Trading Session Windows (Fixed Structural Rules)
| Window / Event | Reference Clock | Default Value | Rule |
| :--- | :--- | :--- | :--- |
| **Entry Window Start** | `Europe/London` | `07:30` | Earliest allowed M15 bar `[0]` open for new entries (post-Frankfurt, early London liquidity). |
| **Entry Window End** | `America/New_York` | `11:30` | Latest allowed M15 bar `[0]` open for new entries (end of London/NY overlap; blocks late-session drift). |
| **Friday Cutoff** | `America/New_York` | `10:00` | No new entries after `10:00 NY` on Fridays. |
| **Mandatory Intraday Flat** | `America/New_York` | `16:00` | Force-close any open position at market (`16:00 NY` is 1 hour prior to the `17:00 NY` FX settlement/rollover spread widening). |

---

## 3. Indicators & Mathematical Definitions

All series are indexed in MQL5 reverse-chronological convention (`[0]` = current forming bar, `[1]` = most recently completed bar, `[2]` = bar prior to `[1]`, etc.).

### 3.1 Core Indicators on `PERIOD_M15`
1. **Average True Range (`ATR`):**
   - Standard Wilder's smoothing (`iATR(_Symbol, PERIOD_M15, P_ATR)`), fixed period $P_{\text{ATR}} = 14$.
   - Reference value at decision time: $\text{ATR}[1]$ and pre-signal value $\text{ATR}[2]$.
2. **Diurnal Baseline Volatility (`ATR_Base`):**
   - Simple moving average of `ATR` over 1 full 24-hour FX cycle ($P_{\text{base}} = 96$ M15 bars):
     $$\text{ATR\_Base}[1] = \frac{1}{96}\sum_{i=2}^{97} \text{ATR}[i]$$
   - Volatility Ratio prior to signal bar:
     $$VR = \frac{\text{ATR}[2]}{\text{ATR\_Base}[1]}$$
3. **Structural Trend Filter (`EMA_Regime`):**
   - Exponential Moving Average applied to `PRICE_CLOSE` on `PERIOD_M15` with fixed period $P_{\text{EMA}} = 200$ (`iMA(..., 200, 0, MODE_EMA, PRICE_CLOSE)`), mathematically equivalent to `H1 EMA(50)` without cross-timeframe bar synchronization errors.
   - Normalized 1-hour slope:
     $$S_{\text{EMA}} = \frac{\text{EMA}_{200}[1] - \text{EMA}_{200}[5]}{\text{ATR}[1]}$$
4. **Prior $N$-Bar Donchian Structural Channel:**
   - Evaluated strictly over bars `[2]` through `[N + 1]` (excluding signal bar `[1]`):
     $$H_N = \max_{i \in \{2, \dots, N+1\}} \text{High}[i], \qquad L_N = \min_{i \in \{2, \dots, N+1\}} \text{Low}[i]$$

---

## 4. Exact Entry Logic

An entry order is permitted on bar `[0]` if and only if **all** conditions in Sections 4.1 through 4.4 hold simultaneously.

### 4.1 Pre-Trade Portfolio & Session Gates
1. `PositionsTotal()` for `(_Symbol, InpMagicNumber)` equals `0`.
2. Current timestamp is within `[Entry Window Start, Entry Window End]` (and `< Friday Cutoff` if Friday).
3. Number of executed entry deals today (since `00:00 UTC`) on `(_Symbol, InpMagicNumber)` $< \text{InpMaxTradesPerDay}$ (fixed default `2`).
4. Realized + floating daily PnL $> -\text{InpMaxDailyLossPct}$ of start-of-day equity (fixed default `2.0%`).
5. **Bar-Once Latch:** At most **1** entry execution attempt (including spread-retry window) per M15 bar `[0]` timestamp (`iTime(_Symbol, PERIOD_M15, 0)`).

### 4.2 Regime & Compression Filters (Evaluated on Closed Bars)
1. **Volatility Non-Exhaustion / Compression Gate:**
   $$0.45 \le VR \le 1.25$$
   *Rationale:* Blocks dead holiday markets ($VR < 0.45$) and blocks chasing already-expanded macro/news volatility regimes ($VR > 1.25$).
2. **Directional Trend Alignment:**
   - **Long Regime:** $\text{Close}[1] > \text{EMA}_{200}[1]$ AND $S_{\text{EMA}} > +0.05$
   - **Short Regime:** $\text{Close}[1] < \text{EMA}_{200}[1]$ AND $S_{\text{EMA}} < -0.05$

### 4.3 Signal Trigger & Candle Conviction (Evaluated on Bar `[1]`)
Let $R_1 = \text{High}[1] - \text{Low}[1]$ denote the full range of bar `[1]` (require $R_1 > 0$).

1. **Volatility-Buffered Structural Close Breakout:**
   - **Long Trigger:**
     $$\text{Close}[1] > H_N + k_{\text{buf}} \cdot \text{ATR}[2]$$
   - **Short Trigger:**
     $$\text{Close}[1] < L_N - k_{\text{buf}} \cdot \text{ATR}[2]$$
2. **Candle Conviction / Anti-Sweep Filter (Fixed):**
   - Body-to-Range ratio:
     $$\frac{|\text{Close}[1] - \text{Open}[1]|}{R_1} \ge 0.50$$
   - Directional Close Location Value (CLV):
     - **Long:** $\frac{\text{Close}[1] - \text{Low}[1]}{R_1} \ge 0.70$ (closes in upper 30% of bar) AND $\text{Close}[1] > \text{Open}[1]$
     - **Short:** $\frac{\text{High}[1] - \text{Close}[1]}{R_1} \ge 0.70$ (closes in lower 30% of bar) AND $\text{Close}[1] < \text{Open}[1]$
3. **Shock / News Spike Invalidation (Fixed):**
   $$R_1 \le 2.50 \cdot \text{ATR}[2]$$
   *Rationale:* Automatically invalidates erratic macro announcement candles (e.g., CPI/NFP spikes) without fundamental news data.

### 4.4 Microstructure Execution Gate & Pending Retry State
On a valid signal at bar `[0]` open:
1. Compute live spread in price units:
   $$\text{Spread}_{\text{price}} = \text{SymbolInfoDouble}(\_\text{Symbol}, \text{SYMBOL\_ASK}) - \text{SymbolInfoDouble}(\_\text{Symbol}, \text{SYMBOL\_BID})$$
2. Convert round-turn commission per lot (`InpCommissionRTPerLot`, in account currency) into price units per 1.0 lot:
   $$\text{Comm}_{\text{price}} = \frac{\text{InpCommissionRTPerLot}}{\text{TickValue}_{1.0}} \times \text{TickSize}$$
   *(where $\text{TickValue}_{1.0} = \text{SYMBOL\_TRADE\_TICK\_VALUE}$ for 1 lot in account currency, $\text{TickSize} = \text{SYMBOL\_TRADE\_TICK\_SIZE}$)*.
3. **Total Friction Gate:**
   $$\text{TotalCost}_{\text{price}} = \text{Spread}_{\text{price}} + \text{Comm}_{\text{price}} \le \text{InpMaxFrictionATR} \cdot \text{ATR}[1] \quad (\text{default } 0.10 \times \text{ATR}[1])$$
   AND $\text{Spread}_{\text{points}} \le \text{InpMaxSpreadPoints}$.
4. **Bounded Retry Window (`PENDING_SPREAD_RETRY`):**
   - If the Friction Gate fails on the exact first tick of bar `[0]` (common 1–3 second liquidity flicker at M15 boundaries), enter `PENDING_SPREAD_RETRY` state for up to `InpSpreadRetrySeconds = 45` seconds.
   - Re-evaluate on each subsequent tick while `TimeCurrent() - BarOpenTime[0] <= 45`:
     - **Invalidation during retry:** If mid-price drifts adversely beyond $+0.25 \cdot \text{ATR}[1]$ past $\text{Close}[1]$ (runaway slippage) or reverses below $\text{Close}[1] - 0.35 \cdot \text{ATR}[1]$ (for Long; symmetric for Short), cancel signal immediately for the remainder of bar `[0]`.
     - As soon as Friction Gate passes within 45s without invalidation, submit Market Order (`ORDER_TYPE_BUY` or `ORDER_TYPE_SELL`) with `SetDeviationInPoints(InpMaxSlippagePoints)`.

---

## 5. Exact Exit Logic

### 5.1 Initial Server-Side Stop-Loss (SL) and Take-Profit (TP)
Computed once from actual fill price $P_{\text{entry}}$ (`DEAL_PRICE` / `POSITION_PRICE_OPEN`) and frozen initial volatility $V_0 = \text{ATR}[1]$ stored persistently (in GlobalVariables of Terminal keyed by `PositionIdentifier` so EA restarts survive seamlessly):

- **Initial Risk Distance ($1R$ in price):**
  $$D_{\text{SL}} = m_{\text{SL}} \cdot V_0$$
  *(Clamped to broker `SYMBOL_TRADE_STOPS_LEVEL` + freeze buffer).*
- **Hard Stop-Loss:**
  - Long: $SL_0 = \text{NormalizeDouble}(P_{\text{entry}} - D_{\text{SL}}, \_Digits)$
  - Short: $SL_0 = \text{NormalizeDouble}(P_{\text{entry}} + D_{\text{SL}}, \_Digits)$
- **Hard Take-Profit (Disaster / Asymmetric Target Cap):**
  $$D_{\text{TP}} = m_{\text{TP}} \cdot D_{\text{SL}} \quad (\text{i.e., } m_{\text{TP}} \text{ multiples of initial } R)$$
  - Long: $TP_0 = \text{NormalizeDouble}(P_{\text{entry}} + D_{\text{TP}}, \_Digits)$
  - Short: $TP_0 = \text{NormalizeDouble}(P_{\text{entry}} - D_{\text{TP}}, \_Digits)$

### 5.2 True Net-of-Commission Break-Even (Tick-Evaluated)
Standard break-even at $P_{\text{entry}}$ loses money on Raw Spread accounts due to commission.
- **Trigger Condition:**
  - Long: $\text{Bid} \ge P_{\text{entry}} + 1.00 \cdot D_{\text{SL}}$
  - Short: $\text{Ask} \le P_{\text{entry}} - 1.00 \cdot D_{\text{SL}}$
- **Action (One-Time Monotonic Modification):**
  - Offset: $\Delta_{\text{BE}} = \text{Comm}_{\text{price}} + 2 \times \text{Point}()$
  - Long: Move SL to $P_{\text{entry}} + \Delta_{\text{BE}}$ (if $> SL_{\text{current}}$)
  - Short: Move SL to $P_{\text{entry}} - \Delta_{\text{BE}}$ (if $< SL_{\text{current}}$)

### 5.3 Volatility Chandelier Trailing Stop (Closed-Bar Evaluated)
Evaluated once per new M15 bar `[0]` open **only after** peak favorable excursion since entry has reached $\ge 1.50 \cdot D_{\text{SL}}$ ($1.5R$):
- Let $K_{\text{trail}} = 8$ bars (2 hours, fixed).
- **Long Candidate SL:**
  $$SL_{\text{cand}} = \left(\max_{i \in \{1, \dots, 8\}} \text{High}[i]\right) - m_{\text{trail}} \cdot \text{ATR}[1]$$
  Update SL if and only if $SL_{\text{cand}} \ge SL_{\text{current}} + 0.05 \cdot V_0$ AND $SL_{\text{cand}} < \text{Bid} - \text{StopsLevel}$.
- **Short Candidate SL:**
  $$SL_{\text{cand}} = \left(\min_{i \in \{1, \dots, 8\}} \text{Low}[i]\right) + m_{\text{trail}} \cdot \text{ATR}[1]$$
  Update SL if and only if $SL_{\text{cand}} \le SL_{\text{current}} - 0.05 \cdot V_0$ AND $SL_{\text{cand}} > \text{Ask} + \text{StopsLevel}$.

### 5.4 Time-Decay / Stagnation Exit (Closed-Bar Evaluated)
Momentum breakouts that fail to displace within 4 hours lose directional edge and revert to noise:
- Let $\text{BarsHeld}$ be the number of completed M15 bars since position open.
- If $\text{BarsHeld} \ge 16$ (4.0 hours) AND current unrealized net excursion $< +0.30 \cdot D_{\text{SL}}$, close position immediately at market.

### 5.5 Mandatory Intraday Flat Exit (Tick / Timer Evaluated)
- When New York local time $\ge \text{16:00}$ (`InpFlatHourNY = 16`, `InpFlatMinNY = 0`), close any open position on `(_Symbol, InpMagicNumber)` at market immediately.

### 5.6 Position Lifecycle State Machine

```
[FLAT] ──(Bar[1] Signal)──► [PENDING_SPREAD_RETRY (<=45s)]
  ▲                                │               │
  │                   (Invalidated/Timeout)  (Friction OK -> Fill)
  │◄───────────────────────────────┘               ▼
  │                                       [OPEN_INITIAL_RISK]
  │                                        │       │       │
  │◄──(SL / Stagnation 16 Bars / 16:00 NY)─┘       │       │
  │                                     (>= 1.0R)  │       │
  │                                                ▼       │
  │                                       [OPEN_NET_BE]    │
  │                                        │       │       │
  │◄──(BE Hit / 16:00 NY)──────────────────┘       │       │
  │                                     (>= 1.5R)  │       │
  │                                                ▼       │
  │                                      [OPEN_CHANDELIER] │
  │◄──(Trail SL / Hard TP / 16:00 NY)──────────────┴───────┘
```

---

## 6. Risk Management & Position Sizing Specification

### 6.1 Fractional Risk Including Round-Turn Commission & Slippage Buffer
To keep realized losses strictly bounded at `InpRiskPerTradePct` ($r\%$) of `BaseCapital = MathMin(AccountInfoDouble(ACCOUNT_BALANCE), AccountInfoDouble(ACCOUNT_EQUITY))`:

1. **Monetary Risk Budget:**
   $$R_{\$} = \text{BaseCapital} \times \frac{\text{InpRiskPerTradePct}}{100.0}$$
2. **Per-Lot Loss at Stop (Including Commission + Expected Slippage):**
   $$L_{1.0} = \left(\frac{D_{\text{SL}} + \text{SlippageBuffer}_{\text{price}}}{\text{TickSize}} \times \text{TickValue}_{\text{loss}}\right) + \text{InpCommissionRTPerLot}$$
   *(Use `OrderCalcProfit(ORDER_TYPE_BUY/SELL, _Symbol, 1.0, EntryPrice, SLPrice, profit)` to obtain exact cross-currency loss conversion in account deposit currency, rather than naive `SYMBOL_TRADE_TICK_VALUE` which can differ between profit and loss on cross-currency accounts!)*
3. **Raw & Normalized Volume:**
   $$V_{\text{raw}} = \frac{R_{\$}}{|L_{1.0}|}$$
   $$V_{\text{norm}} = \left\lfloor \frac{V_{\text{raw}}}{\text{LotStep}} \right\rfloor \times \text{LotStep}$$
   *(Floor—never round up—then clamp to `[SYMBOL_VOLUME_MIN, MathMin(SYMBOL_VOLUME_MAX, InpMaxLots)]`. If $V_{\text{raw}} < \text{SYMBOL\_VOLUME\_MIN}$, **abort trade** rather than over-leveraging small accounts).*
4. **Free Margin Check:**
   Verify `OrderCalcMargin()` requires $\le 50\%$ of `ACCOUNT_MARGIN_FREE`; otherwise scale down or abort.

### 6.2 Portfolio & Drawdown Circuit Breakers
- **Daily Loss Circuit Breaker:** `InpMaxDailyLossPct = 2.0%` (checked against high-water mark at `00:00 UTC` each day). Halts new entries until next trading day.
- **Hard Equity Drawdown Kill-Switch:** `InpMaxTotalDDPct = 10.0%` from peak historical account equity tracked persistently via Terminal GlobalVariable. Liquidates EA positions and disables new entries until manual reset.
- **Multi-Pair Exposure Scaling:** When running simultaneously on `EURUSD` and `GBPUSD` (historical intraday return correlation $\rho \approx 0.65\text{--}0.78$ during London/NY), configure `InpRiskPerTradePct = 0.50%` per pair so worst-case correlated simultaneous stop-out equals `1.00%` portfolio equity.

---

## 7. Input Parameters Schema (Fixed vs. Optimizable)

### 7.1 Optimizable Parameters (Strictly 4 Degrees of Freedom)
| Input Identifier | Type | Default | Optimization Range | Step | Role |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `InpDonchianPeriod` | `int` | `20` | `12` – `32` | `4` | Lookback $N$ (3h to 8h structural compression box on M15). |
| `InpBreakoutBufferATR` | `double` | `0.15` | `0.05` – `0.30` | `0.05` | Volatility displacement buffer $k_{\text{buf}}$ above/below channel. |
| `InpStopLossATR` | `double` | `1.50` | `1.20` – `2.10` | `0.30` | Initial server-side SL multiplier $m_{\text{SL}} \times \text{ATR}[1]$. |
| `InpTrailATR` | `double` | `2.00` | `1.50` – `2.70` | `0.30` | Chandelier trailing stop multiplier $m_{\text{trail}} \times \text{ATR}[1]$. |

*(Total coarse grid size: $6 \times 6 \times 4 \times 5 = 720$ combinations — deliberately compact to prevent data-mining bias and enable full Combinatorial / Walk-Forward surface inspection).*

### 7.2 Fixed Structural, Risk & Execution Parameters (DO NOT OPTIMIZE)
| Input Identifier | Type | Default | Description |
| :--- | :--- | :---: | :--- |
| `InpMagicNumber` | `ulong` | `20261114` | Unique EA identifier for Hedging position/deal isolation. |
| `InpRiskPerTradePct` | `double` | `0.50` | Risk % of `min(Balance, Equity)` per trade (net of commissions). |
| `InpCommissionRTPerLot` | `double` | `7.00` | Round-turn Raw Spread commission per 1.0 lot in deposit currency (auto-calibrated from `DEAL_COMMISSION` after first closed trade if `<= 0`). |
| `InpATRPeriod` | `int` | `14` | Wilder ATR period on M15. |
| `InpDiurnalATRPeriod` | `int` | `96` | 24-hour M15 baseline SMA of ATR. |
| `InpRegimeEMAPeriod` | `int` | `200` | Trend filter EMA on M15 ($\equiv$ H1 EMA 50). |
| `InpVolRatioMin` | `double` | `0.45` | Minimum $VR$ gate (dead-market filter). |
| `InpVolRatioMax` | `double` | `1.25` | Maximum $VR$ gate (anti-exhaustion filter). |
| `InpMinBodyToRange` | `double` | `0.50` | Minimum candle body fraction on signal bar `[1]`. |
| `InpMinCloseLocation` | `double` | `0.70` | Minimum directional close percentile on signal bar `[1]`. |
| `InpMaxSignalRangeATR` | `double` | `2.50` | Maximum bar `[1]` range in ATR multiples (shock filter). |
| `InpHardTP_R` | `double` | `3.50` | Hard server-side Take-Profit in multiples of $D_{\text{SL}}$ ($3.5R$). |
| `InpBETrigger_R` | `double` | `1.00` | Favorable excursion ($R$) required for net-of-cost Break-Even. |
| `InpTrailActivate_R` | `double` | `1.50` | Favorable excursion ($R$) required to activate Chandelier trail. |
| `InpChandelierLookback` | `int` | `8` | High/Low lookback bars for Chandelier trail (2 hours). |
| `InpStaleExitBars` | `int` | `16` | Max bars (4h) if trade fails to reach $+0.30R$. |
| `InpStaleMinProfit_R` | `double` | `0.30` | Minimum $R$ threshold at `InpStaleExitBars`. |
| `InpEntryStartLonHour` | `int` | `7` | Entry window start hour (`Europe/London`). |
| `InpEntryStartLonMin` | `int` | `30` | Entry window start minute (`Europe/London`). |
| `InpEntryEndNYHour` | `int` | `11` | Entry window end hour (`America/New_York`). |
| `InpEntryEndNYMin` | `int` | `30` | Entry window end minute (`America/New_York`). |
| `InpFridayEndNYHour` | `int` | `10` | Friday entry cutoff hour (`America/New_York`). |
| `InpFlatNYHour` | `int` | `16` | Mandatory intraday close hour (`America/New_York`). |
| `InpMaxFrictionATR` | `double` | `0.10` | Max `(Spread + Commission)` as fraction of `ATR[1]`. |
| `InpMaxSpreadPoints` | `int` | `12` | Hard spread cap in points (`12` = 1.2 pips on 5-digit quote; use `18` on `GBPUSD`). |
| `InpMaxSlippagePoints` | `int` | `10` | `CTrade::SetDeviationInPoints` cap (1.0 pip). |
| `InpSpreadRetrySeconds` | `int` | `45` | Max seconds to wait for spread normalization at bar open. |
| `InpMaxTradesPerDay` | `int` | `2` | Maximum executed entries per UTC day per symbol. |
| `InpMaxDailyLossPct` | `double` | `2.00` | Daily drawdown circuit breaker (%). |
| `InpMaxTotalDDPct` | `double` | `10.00` | Hard equity drawdown kill-switch (%). |
| `InpMaxLots` | `double` | `50.0` | Hard institutional liquidity cap per single order. |

---

## 8. MQL5 Implementation Safeguards & Edge Cases

1. **Initialization (`OnInit`):**
   - Verify `AccountInfoInteger(ACCOUNT_MARGIN_MODE) == ACCOUNT_MARGIN_MODE_RETAIL_HEDGING`; return `INIT_FAILED` with descriptive log if Netting/Exchange mode is detected.
   - Verify `_Period == PERIOD_M15` (or lock all indicator/series calls explicitly to `PERIOD_M15`).
   - Initialize `OnTimer(1)` so `16:00 NY` mandatory flat liquidation executes even during low-tick intervals.
   - Configure `CTrade::SetTypeFillingBySymbol(_Symbol)` to automatically negotiate `ORDER_FILLING_FOK`, `ORDER_FILLING_IOC`, or `ORDER_FILLING_RETURN` per broker specification.
2. **State Persistence Across Terminal Restarts:**
   - Persist `{InitialSLDist, PeakMFEPrice, EntryBarTime}` in Terminal GlobalVariables named `IVSD_<Magic>_<PositionID>_SL`, `IVSD_<Magic>_<PositionID>_MFE`, `IVSD_<Magic>_<PositionID>_TIME`. Reconcile in `OnInit()` and clean up in `OnTradeTransaction()` upon `DEAL_ENTRY_OUT`.
3. **Broker Error Handling & Retries:**
   - Handle transient retcodes (`TRADE_RETCODE_REQUOTE`, `TRADE_RETCODE_PRICE_OFF`, `TRADE_RETCODE_CONNECTION`, `TRADE_RETCODE_TOO_MANY_REQUESTS`) with bounded exponential backoff (max 3 retries, 250ms base delay) for **exit/close** operations; never force-retry entry orders if slippage/price-drift invalidates the trigger.
   - Check `SYMBOL_TRADE_FREEZE_LEVEL` and `SYMBOL_TRADE_STOPS_LEVEL` before every `PositionModify()` or `PositionClose()`.
4. **Custom Optimization Criterion (`OnTester`):**
   - Implement `OnTester()` returning a composite robustness score rather than raw Net Profit:
     $$\text{Score} = \begin{cases} 0, & \text{if } N_{\text{trades}} < 150 \text{ or } PF < 1.15 \text{ or } DD_{\max} > 12\% \\ \text{RecoveryFactor} \times \sqrt{N_{\text{trades}}} \times R^2_{\text{equity}} \times (1 - \text{Top5TradeShare}), & \text{otherwise} \end{cases}$$
   *(Penalizes thin sample sizes, non-linear equity curves, and outlier-dependent profits).*

---

## 9. Statistical Validation & Anti-Overfitting Protocol

Before live/demo forward deployment in MT5 Strategy Tester (**"Every tick based on real ticks"** mode ONLY, with realistic variable spread + commission enabled):

1. **Data Partitioning (Minimum 8–10 Years Real-Tick History, e.g., 2016–2026):**
   - **In-Sample / Walk-Forward Window (75%):** Rolling Anchored/Unanchored Walk-Forward Analysis (WFA) using **24-month In-Sample (IS) / 6-month Out-of-Sample (OOS)** windows.
   - **Untouched Holdout Vault (Final 25%):** Never touched during design or WFA selection; evaluated **exactly once** at the end.
2. **Parameter Plateau Requirement (Neighborhood Stability):**
   - A parameter tuple $\theta^*$ is accepted **only if** at least **80%** of its immediate $\pm 1$-step neighbors across all 4 dimensions achieve $PF > 1.15$ and positive Sharpe. Isolated profit peaks are rejected unconditionally.
3. **Cross-Asset Structural Invariance:**
   - The **exact same logic** (differing only in symbol-intrinsic `InpMaxSpreadPoints`) must be net profitable on **both** `EURUSD` and `GBPUSD` OOS without symbol-specific rule patches.
4. **Deflated Sharpe Ratio (DSR) & Selection Bias Correction:**
   - Adjust OOS Sharpe Ratio for total trials $M \le 720$ following Bailey & López de Prado (2014); require $\text{DSR} > 0.95$ ($p < 0.05$).
5. **Monte Carlo Stress Suite (1,000 Permutations):**
   - Trade sequence resampling + 10% random trade skip + random extra execution slippage $\mathcal{U}(0, 0.4\text{ pips})$ per side: require 95th-percentile Max Drawdown $\le 1.5 \times$ baseline Max Drawdown and 5th-percentile Profit Factor $> 1.10$.

# MQL5 Technical Specification — EA 1: EURUSD Session-Anchored VWAP Pullback Scalper

## 1. System Identity & Execution Environment

| Attribute | Specification |
| :--- | :--- |
| **System Identifier** | `EA1_EURUSD_AVWAP_Pullback` |
| **Target Instrument** | `EURUSD` (Spot FX CFD) |
| **Primary Timeframe** | `PERIOD_M5` (Single-timeframe data dependency; zero multi-TF Strategy Tester sync drift) |
| **Account Architecture** | Raw Spread / ECN (Tight raw bid-ask + explicit per-lot commission), `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` |
| **Execution Mode** | Evaluated strictly on `PERIOD_M5` bar close (`bar[1]`) for entries/structural exits; tick-level server `SL`/`TP` + tick-level Break-Even trigger and Hard-Flat cutoff |
| **Market Logic Class** | Intraday Institutional Benchmark (Session-Anchored VWAP) Trend-Pullback Continuation |
| **Position Policy** | Maximum `1` open position owned by `InpMagicNumber` at any time; zero self-hedging (avoids paying double ECN commission on offsetting inventory) |

---

## 2. Structural Rationale & Microstructure Mechanics

During European and North American overlap hours (`07:00–16:00 UTC`), institutional execution algorithms (TWAP/VWAP) benchmark fills against cumulative session Volume-Weighted Average Price. Once an initial post-Frankfurt/London directional impulse displaces price away from the session anchor (`>= 1.5` volume-weighted standard deviations), passive institutional limit flow defends pullbacks into the Session AVWAP value zone until either the `16:00 UTC` London WMR Fixing approaches or session structure breaks.

---

## 3. Time Engine & Session State Machine

### 3.1 UTC Normalization Requirement
All timestamps MUST be evaluated in **UTC**:
- **Live / Demo Execution**: Use `TimeGMT()` directly.
- **Strategy Tester Execution**: Because historical broker server timestamps (`TimeCurrent()`) typically follow New York Close (`GMT+2` standard / `GMT+3` US DST), provide `InpServerGMTOffsetWinter` (default `2`) and `InpUseAutoUSDST` (default `true`, adding `+1` hour from the second Sunday of March `02:00` to the first Sunday of November `02:00`) when `MQLInfoInteger(MQL_TESTER)` is true, or optionally use `TimeGMT()` if `InpTesterUsesNativeGMT == true`.

### 3.2 Intraday Timeline (UTC)

```text
UTC:   00:00       07:00      08:00                         15:30     16:00    16:55      24:00
       |---IDLE----|---INIT---|--------ACTIVE ENTRY---------|---HOLD--|FIXING--|---IDLE---|
                   ^          ^                             ^                  ^
                   |          |                             |                  |
             Reset AVWAP   Open Entry                    Stop New           Hard Close
             Accumulator   Gate (min 12                  Entries            All Open
             (i_0 = bar)   M5 bars built)                (Pre-WMR Fix)      EA Positions
```

- **Trading Days**: Monday through Friday (`day_of_week` in `{1, 2, 3, 4, 5}`). Optional Friday early cutoff: no new entries after `14:30 UTC` on Fridays (`FIXED = true`).
- **Session Anchor (`07:00 UTC`)**: On the first `M5` bar whose open time in UTC satisfies `t_utc >= 07:00` on the current UTC date, reset cumulative sums for Session AVWAP and record `P_anchor = TypicalPrice(i_0)` and `SessionHigh = High(i_0)`, `SessionLow = Low(i_0)`.
- **Entry Gate**: `08:00 UTC <= bar[0]_open_utc < 15:30 UTC` (Monday–Thursday) and `08:00 UTC <= bar[0]_open_utc < 14:30 UTC` (Friday).
- **Hard Flat Cutoff**: At `t_utc >= 16:55 UTC`, immediately close any open position belonging to `InpMagicNumber` at market.

---

## 4. Mathematical Definitions & Indicator Specifications

All entry indicators are computed on **closed M5 bars** (`shift >= 1`, where `shift = 1` is the most recently completed M5 bar and `shift = 0` is the forming bar).

### 4.1 Pip & Point Normalization
- `PipSize = (_Digits == 3 || _Digits == 5) ? (10.0 * _Point) : _Point`
- `CurrentSpreadPips = (SymbolInfoDouble(_Symbol, SYMBOL_ASK) - SymbolInfoDouble(_Symbol, SYMBOL_BID)) / PipSize`

### 4.2 Session-Anchored VWAP (`AVWAP`) and Volume-Weighted Dispersion (`VWAP_SD`)
Let `i_0` be the bar shift corresponding to the `07:00 UTC` anchor bar of the current UTC day (`i_0 >= 1`). For any closed bar `s` (`1 <= s <= i_0`):
- Typical Price: `TP[k] = (High[k] + Low[k] + Close[k]) / 3.0`
- Weight: `V[k] = (double)Max(1, TickVolume[k])` (uses MT5 `VOLUME_TICK` quote arrival count; floor of `1` prevents division by zero on synthetic ticks).
- Cumulative Mean (Pass 1, `k` from `i_0` down to `s`):
  $$\text{AVWAP}_s = \frac{\sum_{k=s}^{i_0} TP_k \cdot V_k}{\sum_{k=s}^{i_0} V_k}$$
- Cumulative Volume-Weighted Standard Deviation (Pass 2, two-pass calculation over `<= 120` bars to prevent floating-point cancellation):
  $$\sigma_{\text{VWAP}, s} = \sqrt{\max\left(0.0,\; \frac{\sum_{k=s}^{i_0} V_k \cdot (TP_k - \text{AVWAP}_s)^2}{\sum_{k=s}^{i_0} V_k}\right)}$$

### 4.3 Supporting Indicators (MT5 Native Handles)
1. **Trend Reference EMA (`EMA_48`)**: `iMA(_Symbol, PERIOD_M5, 48, 0, MODE_EMA, PRICE_CLOSE)` — Fixed 4-hour structural smoothing window.
2. **Short-Term Volatility (`ATR_14`)**: `iATR(_Symbol, PERIOD_M5, 14)` — Fixed 14-bar ATR.
3. **Baseline Volatility (`ATR_SMA_100`)**: Simple arithmetic mean of `ATR_14[1..100]` — Fixed 100-bar baseline (~8.3 hours).
4. **Running Session Extremes**:
   - `SessionHigh_1 = max_{k = 1 .. i_0} (High[k])`
   - `SessionLow_1  = min_{k = 1 .. i_0} (Low[k])`

---

## 5. Exact Entry Logic

Entries are evaluated **once per M5 bar** immediately upon detection of a new M5 bar open (`bar[0]` open timestamp changes), provided NO position with `POSITION_MAGIC == InpMagicNumber` is currently open.

### 5.1 Pre-Trade Operational & Microstructure Filters (All Must Be `TRUE`)
1. **Session Window**: Current UTC time is inside the Entry Gate (Section 3.2) and `i_0 >= 12` (at least 12 closed M5 bars elapsed since `07:00 UTC`).
2. **Daily Trade & Loss Circuit Breakers**:
   - Trades executed today by `InpMagicNumber` `< InpMaxTradesPerDay` (Fixed: `3`).
   - Realized + floating P&L today for `InpMagicNumber` `> -InpMaxDailyLossPct` of start-of-day equity (Fixed: `2.0%`).
   - Bars elapsed since last SL hit `>= 3` (`15` minutes cooldown).
3. **Live Spread Filter**: `CurrentSpreadPips <= InpMaxSpreadPips` (Default: `0.8` pips).
4. **Volatility Viability Band**:
   - `(ATR_14[1] / PipSize) >= 2.5` (Fixed floor: ensures ECN commission remains a small fraction of stop distance).
   - `ATR_14[1] <= 3.0 * ATR_SMA_100[1]` (Fixed ceiling: blocks entries during macro news spikes).
   - `(High[1] - Low[1]) <= 2.2 * ATR_14[1]` (Trigger candle itself is not an exhausted wide-range spike).

### 5.2 Directional Regime Conditions
- **Bullish Impulse Regime (`RegimeLong == TRUE`)**:
  1. `AVWAP[1] > EMA_48[1]`
  2. `AVWAP[1] > AVWAP[4]` (AVWAP slope positive over prior 15 minutes)
  3. `SessionHigh_1 >= AVWAP[1] + 1.5 * VWAP_SD[1]` (Confirms genuine institutional upside expansion occurred earlier in the session)
- **Bearish Impulse Regime (`RegimeShort == TRUE`)**:
  1. `AVWAP[1] < EMA_48[1]`
  2. `AVWAP[1] < AVWAP[4]`
  3. `SessionLow_1 <= AVWAP[1] - 1.5 * VWAP_SD[1]`

### 5.3 Pullback & Trigger Conditions

```text
Price (Bullish Setup Geometry)
  ^
  |        /\  SessionHigh >= AVWAP + 1.5 * SD (Impulse Proven)
  |       /  \
  |      /    \       [Trigger: Close[1] > High[2] & Bullish & > AVWAP[1]]
  |     /      \      /---> BUY MARKET at bar[0] Open
  |====/========\====/====================================== AVWAP + alpha * SD
  |   /          \__/  <-- Low[j] enters Pullback Value Zone
  |----------------/---------------------------------------- Session AVWAP
  |               (Closes[1..3] NEVER breach AVWAP - 1.0 * SD)
  |========================================================= AVWAP - 1.0 * SD (Invalidation)
  +--------------------------------------------------------> Time (M5)
```

- **LONG ENTRY (`RegimeLong == TRUE`)**:
  1. **Value-Zone Touch (Last 3 Closed Bars)**: There exists `j` in `{1, 2, 3}` such that:
     `Low[j] <= AVWAP[j] + InpPullbackZoneSD * VWAP_SD[j]`
  2. **Structural Integrity (No Breakdown)**: For ALL `j` in `{1, 2, 3}`:
     `Close[j] >= AVWAP[j] - 1.0 * VWAP_SD[j]`
  3. **Bullish Re-Assertion Trigger on `bar[1]`**:
     `Close[1] > Open[1]` AND `Close[1] > High[2]` AND `Close[1] > AVWAP[1]`
  4. **Action**: Execute `ORDER_TYPE_BUY` at Market (`Ask`).

- **SHORT ENTRY (`RegimeShort == TRUE`)**:
  1. **Value-Zone Touch (Last 3 Closed Bars)**: There exists `j` in `{1, 2, 3}` such that:
     `High[j] >= AVWAP[j] - InpPullbackZoneSD * VWAP_SD[j]`
  2. **Structural Integrity (No Breakout)**: For ALL `j` in `{1, 2, 3}`:
     `Close[j] <= AVWAP[j] + 1.0 * VWAP_SD[j]`
  3. **Bearish Re-Assertion Trigger on `bar[1]`**:
     `Close[1] < Open[1]` AND `Close[1] < Low[2]` AND `Close[1] < AVWAP[1]`
  4. **Action**: Execute `ORDER_TYPE_SELL` at Market (`Bid`).

---

## 6. Exact Exit Logic

Let `EntryPrice` be the actual fill price (`DEAL_PRICE` / `POSITION_PRICE_OPEN`) and `R_Dist = |EntryPrice - InitialSL|`.

### 6.1 Initial Stop Loss (`SL`) & Pre-Execution Geometry Check
- **Long Raw SL**: `SL_raw = min(Low[1], Low[2], Low[3]) - InpSL_ATR_Mult * ATR_14[1]`
- **Short Raw SL**: `SL_raw = max(High[1], High[2], High[3]) + InpSL_ATR_Mult * ATR_14[1]`
- **Distance Validation (Computed Against Current `Ask` for Long / `Bid` for Short Before Sending Order)**:
  - Minimum SL floor: If `SL_Dist_Pips < 4.0`, widen `SL` to `4.0` pips (`EntryEst -/+ 4.0 * PipSize`) AND ensure `>= SYMBOL_TRADE_STOPS_LEVEL`.
  - Maximum SL invalidation: If `SL_Dist_Pips > 18.0`, **ABORT ENTRY** (do not cap SL artificially inside market structure).

### 6.2 Initial Take Profit (`TP`)
- **Long**: `TP = NormalizeDouble(EntryPrice + InpTP_R_Mult * R_Dist, _Digits)`
- **Short**: `TP = NormalizeDouble(EntryPrice - InpTP_R_Mult * R_Dist, _Digits)`

### 6.3 Commission-Aware Break-Even (`BE`) — Evaluated on Tick
- **Trigger**:
  - Long: `Bid >= EntryPrice + 1.0 * R_Dist`
  - Short: `Ask <= EntryPrice - 1.0 * R_Dist`
- **Action (Executed Once per Position)**:
  - Modify `SL` to `EntryPrice + 0.8 * PipSize` (Long) or `EntryPrice - 0.8 * PipSize` (Short), locking in round-turn ECN commission plus micro-buffer. Verify `Bid - NewSL > StopLevel` (Long) or `NewSL - Ask > StopLevel` (Short) before `PositionModify`.

### 6.4 Structural Invalidation Exit — Evaluated on M5 Bar Close
- **Long**: If `Close[1] < AVWAP[1] - 1.25 * VWAP_SD[1]`, close position at Market immediately.
- **Short**: If `Close[1] > AVWAP[1] + 1.25 * VWAP_SD[1]`, close position at Market immediately.

### 6.5 Time-Based Exits
1. **Stale Trade Timeout**: If position age `>= 24` M5 bars (`120` minutes), close at Market on bar open.
2. **End-of-Session Hard Flat**: At `t_utc >= 16:55 UTC`, close at Market immediately on tick.

---

## 7. Risk Management & Position Sizing

### 7.1 Commission-Inclusive Fractional Equity Formula
On Raw Spread accounts, stop-out loss equals price loss **plus** round-turn commission. Lot size MUST be calculated as:

$$\text{RiskMoney} = \text{AccountInfoDouble(ACCOUNT\_EQUITY)} \times \frac{\text{InpRiskPerTradePct}}{100.0}$$

$$\text{LossPerLot} = \left(\frac{|\text{EstEntry} - \text{InitialSL}|}{\text{SYMBOL\_TRADE\_TICK\_SIZE}} \times \text{SYMBOL\_TRADE\_TICK\_VALUE\_LOSS}\right) + \text{InpCommissionRTPerLot}$$

$$\text{LotsRaw} = \frac{\text{RiskMoney}}{\text{LossPerLot}}$$

### 7.2 Volume Normalization & Margin Safety
1. Quantize downward: `Lots = MathFloor(LotsRaw / VolStep) * VolStep`.
2. If `Lots < SYMBOL_VOLUME_MIN`: **ABORT TRADE** (never round up above risk budget).
3. Clamp: `Lots = MathMin(Lots, SYMBOL_VOLUME_MAX)`.
4. Margin Check: Call `OrderCalcMargin(...)`. If `AccountInfoDouble(ACCOUNT_MARGIN_FREE) < 1.25 * RequiredMargin`, reduce `Lots` proportionally or abort trade.

### 7.3 Execution Robustness Requirements
- Set `CTrade::SetExpertMagicNumber(InpMagicNumber)`.
- Set `CTrade::SetDeviationInPoints((ulong)MathRound(InpMaxSlippagePips * (PipSize / _Point)))` (Default: `0.5` pips).
- Dynamic filling mode detection in `OnInit()`: inspect `SYMBOL_FILLING_MODE` bitmask (`SYMBOL_FILLING_FOK`, `SYMBOL_FILLING_IOC`, fallback `ORDER_FILLING_RETURN`).
- Hedging Isolation: Iterate `PositionsTotal()` using `PositionGetTicket(idx)` and filter strictly by `PositionGetString(POSITION_SYMBOL) == _Symbol && PositionGetInteger(POSITION_MAGIC) == InpMagicNumber`.

---

## 8. Input Parameters Table

| Parameter Name | MQL5 Type | Default | Role | Optimization Range (`Start : Step : Stop`) | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `InpMagicNumber` | `ulong` | `100105` | Fixed | — | Unique EA identifier for Hedging isolation |
| `InpRiskPerTradePct` | `double` | `0.50` | Fixed | — | Equity risk per trade (%) including commission |
| `InpCommissionRTPerLot` | `double` | `7.00` | Fixed | — | Round-turn broker raw commission per 1.0 lot (account currency) |
| `InpMaxDailyLossPct` | `double` | `2.00` | Fixed | — | Daily equity loss circuit breaker (%) |
| `InpMaxTradesPerDay` | `int` | `3` | Fixed | — | Max executed entries per UTC day |
| `InpMaxSpreadPips` | `double` | `0.80` | Fixed | — | Max live spread allowed at entry (pips) |
| `InpMaxSlippagePips` | `double` | `0.50` | Fixed | — | Max market order deviation (pips) |
| `InpServerGMTOffsetWinter` | `int` | `2` | Fixed | — | Broker winter GMT offset for Strategy Tester UTC mapping |
| `InpUseAutoUSDST` | `bool` | `true` | Fixed | — | Apply +1h US DST schedule in Strategy Tester |
| `InpPullbackZoneSD` | `double` | `0.35` | **Optimizable** | `0.15 : 0.10 : 0.65` | Max distance above/below AVWAP (in `VWAP_SD`) to qualify pullback |
| `InpSL_ATR_Mult` | `double` | `0.80` | **Optimizable** | `0.50 : 0.15 : 1.25` | ATR(14) buffer added beyond 3-bar pullback extreme for SL |
| `InpTP_R_Mult` | `double` | `1.60` | **Optimizable** | `1.20 : 0.20 : 2.20` | Reward-to-Risk target multiple (`R`) |

**Degrees-of-Freedom Summary**: `3` optimizable parameters (`6 x 6 x 6 = 216` total grid combinations), minimizing curve-fitting risk across multi-year M5 tick datasets.

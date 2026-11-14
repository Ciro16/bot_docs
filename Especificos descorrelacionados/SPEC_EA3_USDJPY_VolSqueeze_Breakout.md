# MQL5 Technical Specification — EA 3: USDJPY Volatility-Squeeze Breakout & Trend Rider

## 1. System Identity & Execution Environment

| Attribute | Specification |
| :--- | :--- |
| **System Identifier** | `EA3_USDJPY_VolSqueeze_Breakout` |
| **Target Instrument** | `USDJPY` (Spot FX CFD) |
| **Primary Timeframe** | `PERIOD_M15` (Single-timeframe data dependency) |
| **Account Architecture** | Raw Spread / ECN, `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` |
| **Execution Mode** | Entries, Chandelier ATR trailing updates, and stagnation checks on `PERIOD_M15` bar close (`bar[1]`); tick-level server `SL`/`TP`, Break-Even trigger, and EOD Hard Flat |
| **Market Logic Class** | Volatility-Regime Compression Breakout & Fat-Tail Momentum Continuation (Positive Skew) |
| **Position Policy** | Maximum `1` open position owned by `InpMagicNumber` at any time |

---

## 2. Structural Rationale & Microstructure Mechanics

`USDJPY` exhibits two structural features distinct from European crosses:
1. **Tri-Session Institutional Liquidity**: Active institutional price discovery occurs in Tokyo (especially immediately following the `09:55 JST` / `00:55 UTC` Tokyo Fixing), London (`07:00 UTC`), and New York (`13:00–16:00 UTC` US Treasury cash/futures flow).
2. **Leptokurtic Directional Persistence (UST–JGB Yield Sensitivity)**: Intraday volatility clusters strongly; tight consolidations (where realized dispersion drops inside average true range) frequently resolve into multi-ATR directional trends driven by US Treasury yield impulses, Japanese institutional hedging, and macro rate repricing. A convex exit profile (Chandelier trailing stop with wide ceiling TP) harvests positive skewness and acts as a portfolio volatility hedge for `EA1` and `EA2`.

---

## 3. Time Engine & Session State Machine

### 3.1 UTC Normalization Requirement
- **Live / Demo Execution**: Use `TimeGMT()`.
- **Strategy Tester Execution**: Reconstruct UTC from `TimeCurrent()` via `InpServerGMTOffsetWinter` (default `2`) + `InpUseAutoUSDST` (default `true`). Note that Japan (`JST = UTC+9`) does **not** observe DST, so the Tokyo Fixing is fixed at `00:55 UTC` year-round!

### 3.2 Intraday Dual-Window Timeline (UTC)

```text
UTC:   00:00  00:55 01:00       04:00      07:00                      16:00          20:30    24:00
       |-IDLE-|FIX!|--WINDOW A--|--HOLD----|---------WINDOW B---------|--HOLD/TRAIL--|FLAT!|--SWAP--|
               ^    ^           ^          ^                          ^              ^
               |    |           |          |                          |              |
            Tokyo  Post-Fix    Pause New   London Open               Stop New       Close All Open
            Fix    Entries     Entries     Resume Entries            Entries        Before Rollover
```

- **Active Entry Windows (Monday–Friday)**:
  - **Window A (Post-Tokyo Fix Impulse)**: `01:00 UTC <= bar[0]_open_utc < 04:00 UTC` (Starts 5 minutes after `00:55 UTC` Tokyo Fix to avoid pre-fix whip-saw while capturing post-fix Tokyo bank trend initiation).
  - **Window B (London + NY Treasury Active Session)**: `07:00 UTC <= bar[0]_open_utc < 16:00 UTC` (Friday cutoff: `15:00 UTC`).
- **Hold / Trail Window**: Existing positions opened in Window A or Window B remain managed normally during `04:00–07:00 UTC` and `16:00–20:30 UTC`.
- **End-of-Day Hard Flat**: At `t_utc >= 20:30 UTC`, immediately close any open position owned by `InpMagicNumber` at Market (avoids `21:00–23:00 UTC` illiquid JPY rollover spread spikes and overnight swap drag).

---

## 4. Mathematical Definitions & Indicator Specifications

All setup and trigger rules use **closed M15 bars** (`shift >= 1`).

### 4.1 Pip & Point Normalization (`JPY` Quotation)
- `PipSize = (_Digits == 3 || _Digits == 5) ? (10.0 * _Point) : _Point` (On 3-digit `USDJPY` where `_Point = 0.001`, `PipSize = 0.01`).
- `CurrentSpreadPips = (Ask - Bid) / PipSize`

### 4.2 Volatility Squeeze & Structural Indicators
1. **Bollinger Bands (`BB_20_2`)**:
   - `iBands(_Symbol, PERIOD_M15, 20, 0, 2.0, PRICE_CLOSE)` — Fixed period `20`, fixed deviation `2.0`.
   - `BB_Upper[s]`, `BB_Lower[s]`.
2. **Keltner Channels (`KC_20`)**:
   - `KC_Mid[s]` = `iMA(_Symbol, PERIOD_M15, 20, 0, MODE_EMA, PRICE_CLOSE)` (Fixed period `20`).
   - `ATR_20[s]` = `iATR(_Symbol, PERIOD_M15, 20)` (Fixed period `20`).
   - `KC_Upper[s] = KC_Mid[s] + InpKC_Mult * ATR_20[s]`
   - `KC_Lower[s] = KC_Mid[s] - InpKC_Mult * ATR_20[s]`
3. **Boolean Squeeze Predicate (`SqueezeOn`)**:
   - For any closed bar `s`:
     $$\text{SqueezeOn}(s) \iff \left(\text{BB\_Upper}[s] < \text{KC\_Upper}[s]\right) \land \left(\text{BB\_Lower}[s] > \text{KC\_Lower}[s]\right)$$
4. **Structural Compression Box (`Donchian_12`)**:
   - Prior 12 closed bars excluding trigger bar `1` (`k` from `2` to `13`, fixed 3-hour range):
     $$\text{BoxHigh}_1 = \max_{k=2..13}(\text{High}_k), \qquad \text{BoxLow}_1 = \min_{k=2..13}(\text{Low}_k)$$
5. **Daily Cycle Directional Filter (`EMA_100`)**:
   - `iMA(_Symbol, PERIOD_M15, 100, 0, MODE_EMA, PRICE_CLOSE)` — Fixed 100-bar (~25-hour) macro bias filter.
6. **Quote Arrival / Participation Baseline (`Vol_SMA_20`)**:
   - Arithmetic mean of `TickVolume[2..21]` (prior 20 bars before trigger bar `1`).

---

## 5. Exact Entry Logic

Evaluated **once per M15 bar** on new bar open (`bar[0]`), only when zero positions exist for `InpMagicNumber`.

### 5.1 Pre-Trade Operational Filters (All Must Be `TRUE`)
1. **Active Window**: `bar[0]` UTC open time falls inside Window A (`01:00–04:00 UTC`) or Window B (`07:00–16:00 UTC`, `15:00 UTC` Friday).
2. **Daily Risk & Frequency Caps**:
   - Executed trades today `< 3` (Fixed).
   - Daily P&L for `InpMagicNumber` `> -2.0%` of start-of-day equity (Fixed).
   - Minimum `2` M15 bars (`30` minutes) cooldown after any stop-out.
3. **Live Spread Filter**: `CurrentSpreadPips <= InpMaxSpreadPips` (Default: `1.0` pip).
4. **Minimum ATR Floor**: `(ATR_20[1] / PipSize) >= 3.5` (Fixed).

### 5.2 Squeeze Compression & Expansion Trigger

```text
Price (Bullish Squeeze Breakout)
  ^                                           [Close[1] > BB_Upper[1] & > BoxHigh_1]
  |                                            + Close in top 30% of bar + Vol Surge
  |      KC_Upper  -------------------------        |--> BUY MARKET at bar[0] Open
  |      BB_Upper    =====================  \      /
  |      BoxHigh     .....................   \====/==== BB Expands Outside KC
  |                  [SqueezeOn == TRUE   ]
  |                  [for bars 2..N_sqz+1 ]
  |      BB_Lower    =====================   /====\
  |      KC_Lower  -------------------------
  |
  |      EMA_100   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ (Close[1] > EMA_100[1])
  +----------------------------------------------------------------------------> Time (M15)
```

1. **Prior Compression Requirement (Armed Setup)**:
   - For ALL `k` in `{2, 3, ..., InpMinSqueezeBars + 1}`:
     `SqueezeOn(k) == TRUE` (At least `InpMinSqueezeBars` consecutive M15 bars of volatility compression immediately preceded `bar[1]`).
2. **Anti-Climax / Anti-Slippage Bar Filter (`bar[1]`)**:
   - True Range of `bar[1]`: `TR_1 = MathMax(High[1], Close[2]) - MathMin(Low[1], Close[2])`
   - `TR_1 <= 2.5 * ATR_20[2]` (Fixed: rejects vertical 1-bar news spikes where breakout edge is already exhausted).
   - `(High[1] - Low[1]) > 0` (Non-zero bar range).
3. **Tick-Volume Surge Confirmation**:
   - `TickVolume[1] >= 1.20 * Vol_SMA_20` (Fixed: breakout bar exhibits `>= +20%` quote/activity expansion).

- **LONG TRIGGER**:
  1. `Close[1] > EMA_100[1]` (Aligned with 25h directional bias)
  2. `Close[1] > BB_Upper[1]` AND `Close[1] > BoxHigh_1` (Volatility + structural range breakout)
  3. `(Close[1] - Low[1]) / (High[1] - Low[1]) >= 0.70` (Strong close in top 30% of `bar[1]` range; rejects upper-wick fakeouts)
  4. **Action**: Execute `ORDER_TYPE_BUY` at Market (`Ask`).

- **SHORT TRIGGER**:
  1. `Close[1] < EMA_100[1]`
  2. `Close[1] < BB_Lower[1]` AND `Close[1] < BoxLow_1`
  3. `(High[1] - Close[1]) / (High[1] - Low[1]) >= 0.70` (Strong close in bottom 30% of `bar[1]` range)
  4. **Action**: Execute `ORDER_TYPE_SELL` at Market (`Bid`).

---

## 6. Exact Exit Logic (Positive-Skew Convexity Profile)

Let `EntryPrice` be actual fill price and `R_Dist = |EntryPrice - InitialSL|`. Track position's **Maximum Favorable Excursion (`MFE_Price`)** continuously on tick or via `High`/`Low` since entry.

### 6.1 Initial Stop Loss (`SL`) & Ceiling Take Profit (`TP`)
- **Long Initial SL**: `NormalizeDouble(EntryPrice - InpSL_ATR_Mult * ATR_20[1], _Digits)`
- **Short Initial SL**: `NormalizeDouble(EntryPrice + InpSL_ATR_Mult * ATR_20[1], _Digits)`
- **SL Bounds**:
  - Minimum floor: `7.0` pips.
  - Maximum invalidation: If `SL_Dist_Pips > 35.0`, **ABORT ENTRY**.
- **Ceiling Take Profit (`TP`)**:
  - Placed at `EntryPrice +/- 4.5 * R_Dist` (Fixed `4.5R` blow-off capture ceiling; primary exit mechanism is the Chandelier Trailing Stop).

### 6.2 Commission-Aware Break-Even (`BE`) — Evaluated on Tick
- **Trigger**: Unrealized excursion reaches `+1.2 * R_Dist` (`Bid >= EntryPrice + 1.2 * R_Dist` for Long; `Ask <= EntryPrice - 1.2 * R_Dist` for Short).
- **Action (Once)**: Move `SL` to `EntryPrice + 0.8 * PipSize` (Long) or `EntryPrice - 0.8 * PipSize` (Short).

### 6.3 Chandelier ATR Trailing Stop — Evaluated on M15 Bar Close
- **Activation Threshold**: Activated once historical `MFE` of the open trade has reached `>= +1.5 * R_Dist`.
- **Update Formula on Each M15 Bar Close (`bar[1]`)**:
  - **Long**:
    `TrailCandidate = NormalizeDouble(max_{k=1..8}(High[k]) - InpTrail_ATR_Mult * ATR_20[1], _Digits)`
    If `TrailCandidate > CurrentSL + 0.5 * PipSize` AND `TrailCandidate < Bid - StopLevel`: update `SL = TrailCandidate`.
  - **Short**:
    `TrailCandidate = NormalizeDouble(min_{k=1..8}(Low[k]) + InpTrail_ATR_Mult * ATR_20[1], _Digits)`
    If `TrailCandidate < CurrentSL - 0.5 * PipSize` AND `TrailCandidate > Ask + StopLevel`: update `SL = TrailCandidate`.
- **Ratchet Invariant**: `SL` MUST NEVER move backward (away from market).

### 6.4 Stagnation Time Stop ("Failed Expansion Kill") & EOD Flat
1. **Stagnation Kill (M15 Bar Close)**: When position age reaches exactly `8` M15 bars (`2.0` hours), if historical `MFE < 0.5 * R_Dist` AND current open profit `< +0.2 * R_Dist`, close at Market immediately (compression breakout failed to attract follow-through).
2. **End-of-Day Hard Flat (Tick)**: At `t_utc >= 20:30 UTC`, close at Market unconditionally.

---

## 7. Risk Management & Quote-Currency Conversion (`JPY` -> Deposit Currency)

### 7.1 Exact Cross-Currency Commission-Inclusive Sizing
Because `USDJPY` is quoted in `JPY`, `SYMBOL_TRADE_TICK_VALUE_LOSS` varies inversely with `USDJPY` spot price. Query `SYMBOL_TRADE_TICK_VALUE_LOSS` dynamically before every order:

$$\text{RiskMoney} = \text{AccountInfoDouble(ACCOUNT\_EQUITY)} \times \frac{\text{InpRiskPerTradePct}}{100.0}$$

$$\text{LossPerLot} = \left(\frac{|\text{EstEntry} - \text{InitialSL}|}{\text{SYMBOL\_TRADE\_TICK\_SIZE}} \times \text{SYMBOL\_TRADE\_TICK\_VALUE\_LOSS}\right) + \text{InpCommissionRTPerLot}$$

$$\text{LotsRaw} = \frac{\text{RiskMoney}}{\text{LossPerLot}}$$

Quantize downward via `SYMBOL_VOLUME_STEP`; abort if `< SYMBOL_VOLUME_MIN` or free margin `< 1.25 * RequiredMargin`.

---

## 8. Input Parameters Table

| Parameter Name | MQL5 Type | Default | Role | Optimization Range (`Start : Step : Stop`) | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `InpMagicNumber` | `ulong` | `300315` | Fixed | — | Unique EA identifier for Hedging isolation |
| `InpRiskPerTradePct` | `double` | `0.50` | Fixed | — | Equity risk per trade (%) including commission |
| `InpCommissionRTPerLot` | `double` | `7.00` | Fixed | — | Round-turn broker raw commission per 1.0 lot |
| `InpMaxDailyLossPct` | `double` | `2.00` | Fixed | — | Daily equity loss circuit breaker (%) |
| `InpMaxSpreadPips` | `double` | `1.00` | Fixed | — | Max live spread allowed at entry (pips) |
| `InpMaxSlippagePips` | `double` | `0.60` | Fixed | — | Max market order deviation (pips) |
| `InpServerGMTOffsetWinter` | `int` | `2` | Fixed | — | Broker winter GMT offset for Strategy Tester UTC mapping |
| `InpUseAutoUSDST` | `bool` | `true` | Fixed | — | Apply +1h US DST schedule in Strategy Tester |
| `InpKC_Mult` | `double` | `1.50` | **Optimizable** | `1.30 : 0.10 : 1.80` | Keltner Channel ATR(20) width multiplier defining Squeeze |
| `InpMinSqueezeBars` | `int` | `4` | **Optimizable** | `3 : 1 : 7` | Min consecutive compressed M15 bars required prior to breakout |
| `InpSL_ATR_Mult` | `double` | `1.50` | **Optimizable** | `1.20 : 0.20 : 2.00` | Initial SL distance in `ATR(20)` multiples |
| `InpTrail_ATR_Mult` | `double` | `2.20` | **Optimizable** | `1.80 : 0.30 : 3.00` | Chandelier 8-bar High/Low trailing stop `ATR(20)` multiple |

**Degrees-of-Freedom Summary**: `4` optimizable parameters (`6 x 5 x 5 x 5 = 750` total grid combinations).

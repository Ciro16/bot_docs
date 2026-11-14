# MQL5 Technical Specification — EA 2: USDCAD Co-Timezone Quiet-Session Mean Reversion

## 1. System Identity & Execution Environment

| Attribute | Specification |
| :--- | :--- |
| **System Identifier** | `EA2_USDCAD_QuietSession_MR` |
| **Target Instrument** | `USDCAD` (Spot FX CFD) |
| **Primary Timeframe** | `PERIOD_M15` (Single-timeframe data dependency) |
| **Account Architecture** | Raw Spread / ECN, `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` |
| **Execution Mode** | Entries, dynamic mean-target updates, and ADX/Z-score checks on `PERIOD_M15` bar close (`bar[1]`); tick-level server `SL`/`TP` and tick-level Pre-Macro Hard Flat cutoff |
| **Market Logic Class** | Co-Timezone Off-Peak Statistical Mean Reversion (Ornstein-Uhlenbeck / Z-Score + Short-Horizon Exhaustion) |
| **Position Policy** | Maximum `1` open position owned by `InpMagicNumber` at any time; zero grid/martingale averaging |

---

## 2. Structural Rationale & Microstructure Mechanics

`USDCAD` is uniquely governed by **geographic timezone overlap**: both the United States and Canada operate on North American Eastern Time (`13:00–21:00 UTC`), with simultaneous Tier-1 macroeconomic releases at `12:30/13:30 UTC` and NYMEX WTI crude oil price discovery peaking during US hours. Between `02:00 UTC` (after Asian rollover spread normalization) and `11:45 UTC` (prior to North American pre-market positioning), domestic corporate, central bank, and energy pit order flow is dormant. Dealer inventory management dominates during this window, generating stationary, bounded fluctuations with negative short-horizon return autocorrelation whenever macro trend strength (`ADXWilder`) is muted.

---

## 3. Time Engine & Session State Machine

### 3.1 UTC Normalization Requirement
- **Live / Demo Execution**: Use `TimeGMT()`.
- **Strategy Tester Execution**: Reconstruct UTC from `TimeCurrent()` via `InpServerGMTOffsetWinter` (default `2`) + automatic US DST adjustment (`+1` hour from second Sunday of March to first Sunday of November) when `InpUseAutoUSDST == true`.
- **Critical DST Note for North American Data**: US/Canadian `08:30 ET` macro releases occur at `13:30 UTC` in winter (EST) and `12:30 UTC` in summer (EDT)! Therefore, the Pre-Macro Hard Flat cutoff MUST adapt to US Eastern Time (`08:10 ET` = `13:10 UTC` winter / `12:10 UTC` summer) so the strategy is ALWAYS flat 20 minutes before `08:30 ET` data releases year-round.

### 3.2 Intraday Timeline

```text
Winter (EST):  00:00    02:00                       11:45      13:10  13:30              21:00   24:00
Summer (EDT):  00:00    02:00                  10:45           12:10  12:30              20:00   24:00
               |--SWAP--|----ACTIVE MR ENTRY----|---HOLD ONLY---|FLAT!|--US/CAD MACRO+NY--|--SWAP--|
                        ^                       ^               ^
                        |                       |               |
                  Spread Normalizes       Stop New Entries   Unconditional Market Close
                  Open Entry Gate         (90m pre-08:30 ET) (20m pre-08:30 ET data!)
```

- **Entry Gate**:
  - `t_utc >= 02:00` AND `t_et < 06:45 ET` (`11:45 UTC` in EST / `10:45 UTC` in EDT), Monday–Friday.
- **Unconditional Pre-Macro Hard Flat**:
  - At `t_et >= 08:10 ET` (`13:10 UTC` in EST / `12:10 UTC` in EDT), immediately close any open position owned by `InpMagicNumber` at Market.

---

## 4. Mathematical Definitions & Indicator Specifications

All entry calculations use **closed M15 bars** (`shift = 1` = just closed bar, `shift = 2` = previous closed bar).

### 4.1 Pip & Point Normalization
- `PipSize = (_Digits == 3 || _Digits == 5) ? (10.0 * _Point) : _Point`
- `CurrentSpreadPips = (Ask - Bid) / PipSize`

### 4.2 Indicators & Statistical Estimators
1. **Equilibrium Mean (`Mean_N`) & Sample Dispersion (`SD_N`)**:
   - Computed over `N = InpLookbackPeriod` closed M15 bars (`default = 20`, i.e., 5 hours):
     $$\mu_s = \frac{1}{N} \sum_{k=s}^{s+N-1} \text{Close}_k, \qquad \sigma_s = \sqrt{\frac{1}{N} \sum_{k=s}^{s+N-1} (\text{Close}_k - \mu_s)^2}$$
   - Note: Population divisor `N` matches MT5 native `iBands` / `iStdDev` convention (`MODE_SMA`, `PRICE_CLOSE`). Guard `sigma_s >= 0.1 * PipSize`.
   - Standardized Z-Score:
     $$Z_s = \frac{\text{Close}_s - \mu_s}{\sigma_s}$$
2. **Short-Horizon Exhaustion Oscillator (`RSI_3`)**:
   - `iRSI(_Symbol, PERIOD_M15, 3, PRICE_CLOSE)` — Fixed 3-bar period.
3. **True Wilder Trend Strength (`ADX_14`)**:
   - **CRITICAL MT5 IMPLEMENTATION NOTE**: Use `iADXWilder(_Symbol, PERIOD_M15, 14)` (`MAIN_LINE`), **NOT** `iADX(...)` (MT5's legacy `iADX` uses exponential smoothing that produces inflated, non-standard readings).
4. **Macro Drift Filter (`EMA_32`)**:
   - `iMA(_Symbol, PERIOD_M15, 32, 0, MODE_EMA, PRICE_CLOSE)` — Fixed 8-hour trend baseline.
5. **Volatility Estimator (`ATR_14`) & 24h Baseline (`ATR_SMA_96`)**:
   - `ATR_14 = iATR(_Symbol, PERIOD_M15, 14)` (Fixed period 14).
   - `ATR_SMA_96 = SMA(ATR_14[1..96])` (Fixed 24-hour M15 volatility baseline).

---

## 5. Exact Entry Logic

Evaluated **once per M15 bar** on new bar open (`bar[0]`), only when zero positions exist for `InpMagicNumber`.

### 5.1 Pre-Trade Operational & Stationarity Filters (All Must Be `TRUE`)
1. **Time Gate**: Current time is inside the Entry Gate (`02:00 UTC` to `06:45 ET`).
2. **Daily Risk & Frequency Caps**:
   - Executed trades today `< 2` (Fixed: max `2` mean-reversion trades per quiet session).
   - Daily P&L for `InpMagicNumber` `> -2.0%` of start-of-day equity (Fixed).
   - If a previous trade today closed at Stop Loss (`SL`), **halt trading for the remainder of the UTC day** (`FIXED = true`: a quiet-session stop-out indicates an unscheduled macro/oil regime shift; never re-fade a live breakout).
3. **Live Spread Filter**: `CurrentSpreadPips <= InpMaxSpreadPips` (Default: `1.2` pips).
4. **Stationarity / Low-Trend Regime Filter**:
   - `ADX_14[1] < InpMaxADX` (Default: `24.0`).
   - `MathAbs(EMA_32[1] - EMA_32[5]) <= 0.80 * ATR_14[1]` (Fixed: 1-hour drift of the 8-hour EMA is `< 0.80 ATR`, confirming absence of directional drift).
5. **Volatility Sanity Band**:
   - `(ATR_14[1] / PipSize) >= 2.5` (Fixed minimum movement so mean distance justifies raw commission).
   - `ATR_14[1] <= 2.2 * ATR_SMA_96[1]` (Fixed shock filter: blocks overnight oil/geopolitical gap regimes).

### 5.2 Overextension & Reversal Hook Trigger

```text
Price (Short Mean-Reversion Setup)
  ^
  |               _  High/Close pierces Z >= +Z_entry & RSI_3 >= 85 (but Z < +2.8)
  |              / \
  |=============|===|======================================== mu + Z_entry * sigma
  |            /     \ <-- Bearish Hook (Close[1] < Open[1]) -> SELL at bar[0] Open
  |           /       \
  |----------/---------\------------------------------------- Equilibrium Mean (mu) [Dynamic TP]
  |
  +---------------------------------------------------------> Time (M15)
```

- **LONG ENTRY (Fade Oversold Dislocation)**:
  1. **Extreme Dislocation (`bar[1]` or `bar[2]`)**: `MathMin(Z[1], Z[2]) <= -InpZScoreEntry`
  2. **Momentum Exhaustion**: `MathMin(RSI_3[1], RSI_3[2]) <= 15.0` (Fixed)
  3. **Anti-Crash Runaway Guard**: `Z[1] > -2.80` (Fixed: avoids catching 3-sigma structural collapses)
  4. **Bullish Reversal Hook (`bar[1]`)**: `Close[1] > Open[1]`
  5. **Minimum Net Edge Check**: `(Mean_N[1] - Ask) >= 0.75 * ATR_14[1]` AND `((Mean_N[1] - Ask) / PipSize) >= 4.0` (Ensures distance back to equilibrium mean meaningfully exceeds transaction costs).
  6. **Action**: Execute `ORDER_TYPE_BUY` at Market (`Ask`).

- **SHORT ENTRY (Fade Overbought Dislocation)**:
  1. **Extreme Dislocation (`bar[1]` or `bar[2]`)**: `MathMax(Z[1], Z[2]) >= +InpZScoreEntry`
  2. **Momentum Exhaustion**: `MathMax(RSI_3[1], RSI_3[2]) >= 85.0` (Fixed)
  3. **Anti-Spike Runaway Guard**: `Z[1] < +2.80` (Fixed)
  4. **Bearish Reversal Hook (`bar[1]`)**: `Close[1] < Open[1]`
  5. **Minimum Net Edge Check**: `(Bid - Mean_N[1]) >= 0.75 * ATR_14[1]` AND `((Bid - Mean_N[1]) / PipSize) >= 4.0`.
  6. **Action**: Execute `ORDER_TYPE_SELL` at Market (`Bid`).

---

## 6. Exact Exit Logic

### 6.1 Catastrophic / Regime-Break Stop Loss (`SL`)
- **Long**: `InitialSL = NormalizeDouble(EntryPrice - InpSL_ATR_Mult * ATR_14[1], _Digits)`
- **Short**: `InitialSL = NormalizeDouble(EntryPrice + InpSL_ATR_Mult * ATR_14[1], _Digits)`
- **Bounds**:
  - Minimum floor: `6.0` pips (`EntryEst -/+ 6.0 * PipSize`).
  - Maximum ceiling: If `SL_Dist_Pips > 28.0`, **ABORT ENTRY**.
- **Break-Even & Trailing Stop**: **STRICTLY DISABLED (`FIXED = false`)**. Empirical mean-reversion distributions rely on high win rates (`60–68%`) returning to `mu`; tightening stops to break-even converts normal variance near the outer band into scratch trades and destroys positive expectancy.

### 6.2 Dynamic Equilibrium Take Profit (`TP`)
1. **Initial Broker Server `TP`**: Placed at `NormalizeDouble(Mean_N[1], _Digits)` at order submission so intrabar touches fill automatically without latency.
2. **M15 Bar-Close Mean Synchronization**: On each subsequent M15 bar close while the position remains open:
   - **Market Mean-Cross Exit**:
     - Long: If `Close[1] >= Mean_N[1]` OR `Z[1] >= -0.10`, close position at Market immediately.
     - Short: If `Close[1] <= Mean_N[1]` OR `Z[1] <= +0.10`, close position at Market immediately.
   - **Server `TP` Update (If Still Open)**:
     - Compute `NewTP = NormalizeDouble(Mean_N[1], _Digits)`.
     - To prevent updating `TP` into a net loss if the rolling mean drifts against an aging position, clamp `NewTP` to at least `EntryPrice + 1.5 * PipSize` (Long) or at most `EntryPrice - 1.5 * PipSize` (Short).
     - Modify server `TP` via `PositionModify` only if `MathAbs(NewTP - CurrentTP) >= 0.5 * PipSize` and broker `StopLevel` is respected (avoids broker order-modification spam).

### 6.3 Time & Event Cutoffs
1. **Maximum Holding Horizon**: If position age `>= 16` M15 bars (`4.0` hours), close at Market on bar open (mean reversion half-life expired).
2. **Pre-North-American Macro Hard Flat**: At `08:10 ET` (`13:10 UTC` winter / `12:10 UTC` summer), close at Market unconditionally on tick.

---

## 7. Risk Management & Quote-Currency Conversion (`CAD` -> Deposit Currency)

### 7.1 Exact Cross-Currency Commission-Inclusive Sizing
Because `USDCAD` is quoted in `CAD` while accounts are typically denominated in `USD` or `EUR`, tick value fluctuates continuously with exchange rates. Relying on hardcoded `$10/lot` is a critical bug. MUST query `SYMBOL_TRADE_TICK_VALUE_LOSS` dynamically at trade time:

$$\text{RiskMoney} = \text{AccountInfoDouble(ACCOUNT\_EQUITY)} \times \frac{\text{InpRiskPerTradePct}}{100.0}$$

$$\text{LossPerLot} = \left(\frac{|\text{EstEntry} - \text{InitialSL}|}{\text{SYMBOL\_TRADE\_TICK\_SIZE}} \times \text{SYMBOL\_TRADE\_TICK\_VALUE\_LOSS}\right) + \text{InpCommissionRTPerLot}$$

$$\text{LotsRaw} = \frac{\text{RiskMoney}}{\text{LossPerLot}}$$

Normalize downward to `SYMBOL_VOLUME_STEP`; abort if `< SYMBOL_VOLUME_MIN` or if free margin `< 1.25 * RequiredMargin`.

---

## 8. Input Parameters Table

| Parameter Name | MQL5 Type | Default | Role | Optimization Range (`Start : Step : Stop`) | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `InpMagicNumber` | `ulong` | `200215` | Fixed | — | Unique EA identifier for Hedging isolation |
| `InpRiskPerTradePct` | `double` | `0.50` | Fixed | — | Equity risk per trade (%) including commission |
| `InpCommissionRTPerLot` | `double` | `7.00` | Fixed | — | Round-turn broker raw commission per 1.0 lot |
| `InpMaxDailyLossPct` | `double` | `2.00` | Fixed | — | Daily equity loss circuit breaker (%) |
| `InpMaxSpreadPips` | `double` | `1.20` | Fixed | — | Max live spread allowed at entry (pips) |
| `InpMaxSlippagePips` | `double` | `0.60` | Fixed | — | Max market order deviation (pips) |
| `InpServerGMTOffsetWinter` | `int` | `2` | Fixed | — | Broker winter GMT offset for Tester UTC/ET calculation |
| `InpUseAutoUSDST` | `bool` | `true` | Fixed | — | Auto US/Canada DST handling (`08:10 ET` cutoff accuracy) |
| `InpLookbackPeriod` | `int` | `20` | **Optimizable** | `16 : 4 : 32` | Rolling M15 bar count for `Mean_N` and `SD_N` |
| `InpZScoreEntry` | `double` | `2.00` | **Optimizable** | `1.75 : 0.15 : 2.35` | Dislocation threshold (`Z`) required for setup |
| `InpMaxADX` | `double` | `24.0` | **Optimizable** | `18.0 : 3.0 : 30.0` | Max `ADXWilder(14)` permitted for stationary regime |
| `InpSL_ATR_Mult` | `double` | `2.00` | **Optimizable** | `1.60 : 0.20 : 2.40` | Catastrophic SL distance in `ATR(14)` multiples |

**Degrees-of-Freedom Summary**: `4` optimizable parameters (`5 x 5 x 5 x 5 = 625` total grid combinations). Single-loss daily stop rule and `08:10 ET` hard flat eliminate left-tail macro blowups structurally without curve-fitted news calendars.

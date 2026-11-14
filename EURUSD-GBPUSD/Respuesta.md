### 1. Market & Asset Research (CFD | Raw Spread | Hedging)

In a **Raw Spread CFD** environment (typical ECN/STP institutional liquidity: raw spread + ~$6.00–$7.00 round-turn commission per standard lot $\approx 0.6\text{--}0.7$ pips equivalent), algorithmic edge on intraday horizons is governed by the **Friction-to-Displacement Ratio** ($\text{Total Cost} / \text{M15 ATR}$), diurnal liquidity depth, and rollover microstructure:

| Pair | Typical Active Raw Spread + Comm (Pips) | Typical Daily ATR (Pips) | Friction / Daily ATR | Primary Intraday Microstructure & Suitability Assessment |
| :--- | :---: | :---: | :---: | :--- |
| **`EURUSD`** | `0.7 – 0.9` | `65 – 85` | `~1.0%` | **Selected.** Deepest L1/L2 liquidity, tightest raw spread, minimal slippage variance, strong institutional TWAP/VWAP order-flow persistence during London and London–NY overlap. |
| **`GBPUSD`** | `0.9 – 1.3` | `90 – 120` | `~1.0%` | **Selected.** High intraday volatility expansion at London open (`07:30+ London`), cleanest transition from Asian compression to directional European flow, superior gross reward-to-friction ratio. |
| `USDJPY` | `0.8 – 1.1` | `95 – 140` | `~0.9%` | **Excluded.** Activity splits across Tokyo fix (`00:55 UTC`) and US yields (`13:30 UTC`); exhibits severe fat-tailed intervention/BoJ regime breaks that distort ATR-normalized stops. |
| `EURGBP` / `EURCHF` | `1.1 – 1.8` (active) / `5–15+` (rollover) | `35 – 50` | `~3.2%+` | **Excluded.** Classic Asian mean-reversion candidates, but `21:00–00:59 UTC` CFD rollover spread blowouts, triple Wednesday swaps, and thin Sydney books destroy live vs. backtest parity. |
| `AUDUSD` / `USDCAD` | `1.0 – 1.5` | `60 – 80` | `~1.8%` | **Secondary / Excluded.** Commodity/equity beta creates noisier false breakouts (`AUDUSD`) or overlapping CAD/USD simultaneous data shocks (`13:30 UTC` `USDCAD`). |

**Time Restrictions (Structural Edge Window):**
- **Entry Window:** `07:30 Europe/London` to `11:30 America/New_York` (`10:00 NY` on Fridays). Captures European institutional price discovery and the London–NY liquidity overlap where spread is at its floor and directional order-flow autocorrelation peaks.
- **Mandatory Flat Time:** `16:00 America/New_York` (1 hour prior to the `17:00 NY` FX settlement). Eliminates overnight gap risk, swap drag, and rollover spread widening (`5x–15x`).

---

### 2. Candidate Strategy Comparison

| Strategy Candidate | Core Inefficiency | Strengths | Structural Failure Modes on Raw Spread CFDs | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **1. Asian Session Mean-Reversion Scalper** (`M5`/`M15` Bollinger/RSI) | Post-NY dealer inventory mean-reversion in low volume. | High win rate (`68%–75%`), smooth backtest curve under fixed spreads. | Negatively skewed (`1:3` to `1:6` R:R); crippled in live trading by `22:00 UTC` rollover spread spikes, swaps, and unhedged Asian macro tail events. | **Rejected** |
| **2. Raw London Box Stop-Order Breakout** (`M5`/`M15` Pending Buy/Sell Stops) | Asian-to-London volatility regime shift. | Captures every major trend day; simple rules. | `55%–65%` false-breakout ("stop-sweep") rate at clustered Asian highs/lows; stop orders suffer adverse positive slippage on breakout ticks. | **Rejected** |
| **3. Sub-Minute Tick / Velocity Scalper** (`Tick`/`M1`) | Short-lived quote latency / micro-momentum bursts. | High trade frequency (fast statistical convergence). | Synthetic/throttled retail CFD tick feeds, `>5–30ms` retail VPS latency, and `0.7–1.1` pip round-turn cost consuming `30%–50%` of gross edge. | **Rejected** |
| **4. Trend-Pullback Limit Scalper** (`M5`/`M15` EMA/VWAP Limit Orders) | Intraday mean-reversion within H1 trend. | Zero entry slippage (limit fills), tighter stops. | **Adverse selection bias**: strongest institutional displacement days never pull back (missed winners), while full-reversal failures always fill (100% loser capture). | **Rejected** |
| **5. Intraday Volatility-Normalized Session Displacement (`IVSD-M15`)** | Diurnal compression-to-expansion transition + institutional order-splitting autocorrelation. | Positive skew, closed-bar confirmation eliminates stop-hunt wicks, `M15` horizon dilutes friction to `<5%` of target, zero rollover/swap exposure. | Lower win rate (`~40%–46%`) requiring strict discipline through 5–8 trade losing streaks. | **SELECTED** |

---

### 3. Selected Strategy: `IVSD-M15`

The complete, implementation-ready MQL5 technical specification is generated in `IVSD_M15_MQL5_Specification.md`.

#### 3.1 Justification for Selection
1. **Microstructure Compatibility:** Operates exclusively during peak institutional liquidity (`07:30 London` – `16:00 NY`) when raw spreads on `EURUSD` (`0.0–0.2` pips) and `GBPUSD` (`0.2–0.5` pips) are compressed to their floor.
2. **Endogenous Technical Shock Protection (100% Technical):** Requires zero fundamental news feeds. Macro data shocks (CPI/NFP/rate decisions) are filtered purely via technical microstructure gates: live `(Spread + Commission) <= 0.10 * ATR(14)`, volatility-ratio cap (`VR <= 1.25`), and signal-bar exhaustion cap (`Range[1] <= 2.50 * ATR[2]`).
3. **Anti-Sweep Conviction:** Replaces raw stop orders at range extremes with a **closed-bar volatility-buffered displacement** (`Close[1] > DonchianHigh(N) + k * ATR[2]`), body-to-range conviction (`>= 0.50`), and directional close location (`>= 0.70`), filtering out institutional liquidity sweeps.
4. **Hedging Account Precision:** Exploits `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` to isolate positions strictly by `(_Symbol, MagicNumber)`, calculate exact net-of-commission risk via `OrderCalcProfit()`, and apply a **true net-of-commission break-even** (`Entry + CommissionInPrice + 2 points`) rather than naive entry-price break-even (which locks in commission losses on Raw Spread accounts).

#### 3.2 Operation Summary
1. **Clock Normalization:** Computes exact `Europe/London` and `America/New_York` local times from `TimeGMT()` using statutory EU/US DST transition rules (eliminating broker server-time distortion).
2. **Regime & Compression Filter (`M15` Closed Bars):** Verifies diurnal volatility ratio $0.45 \le \text{ATR}_{14}[2] / \text{SMA}_{96}(\text{ATR}_{14})[1] \le 1.25$ and directional alignment with $\text{EMA}_{200}[1]$ plus 1-hour normalized $\text{EMA}_{200}$ slope.
3. **Trigger (`Bar[1]` Close):** Closed breakout beyond prior $N$-bar Donchian channel plus $k_{\text{buf}} \cdot \text{ATR}_{14}[2]$, passing conviction (`Body/Range >= 0.50`, `CLV >= 0.70`) and non-exhaustion (`Range <= 2.5 * ATR`).
4. **Execution (`Bar[0]` Open):** Market execution gated by total friction (`Spread + RT_Commission <= 0.10 * ATR`), with a 45-second spread-normalization retry latch at bar transitions.
5. **Lifecycle Exits:** Initial server-side SL ($m_{\text{SL}} \cdot \text{ATR}$) and Disaster TP ($3.5R$); tick-evaluated net-of-commission Break-Even at $+1.0R$; closed-bar 8-period Chandelier ATR trailing stop activated at $+1.5R$; 16-bar (`4h`) stagnation exit if $< +0.30R$; mandatory market close at `16:00 NY`.

#### 3.3 Mathematical Expectation & Risk–Return Profile
Net trade expectancy in initial risk units ($1R = D_{\text{SL}} + \text{Friction}$):
$$E[R] = p_{\text{win}}\overline{W}_R + p_{\text{BE}}(0) - p_{\text{stale}}\overline{L}_{\text{stale},R} - p_{\text{stop}}(1.0R)$$

With positive-skew trend-following geometry (4-outcome partition: full stop $-1.0R$, stale decay $\approx -0.25R$, net break-even $0.0R$, trailed/target winners $+1.6R\text{ to }+3.5R$):
- **Target Win Rate (strictly positive net trades):** `38% – 45%` (plus `~12%–18%` scratched at net break-even).
- **Expected Reward-to-Risk Ratio ($\overline{W}_R / \overline{L}_R$):** `1.85 – 2.30`.
- **Theoretical Per-Trade Mathematical Expectancy:** `+0.12R to +0.24R` net of Raw Spread + commission.
- **Expected Trade Frequency:** `~90 – 150` trades/year per pair (`~180 – 300` combined across `EURUSD` + `GBPUSD`).
- **Risk Budget:** `0.50%` equity risk per pair (`1.00%` max correlated simultaneous exposure across both pairs), `2.0%` daily circuit breaker, `10.0%` hard equity kill-switch.

#### 3.4 Recommended Pairs & Timeframe
- **Pairs:** `EURUSD` and `GBPUSD` (run as two independent chart instances with distinct or symbol-isolated `MagicNumber`s at `0.50%` risk each).
- **Timeframe:** `M15` (`PERIOD_M15`) exclusively.

---

### 4. Over-Optimization Prevention, Parameter Ranges & Initial Test Vector

#### 4.1 Fixed vs. Optimizable Partition
All session boundaries, candle-morphology ratios (`0.50` body, `0.70` CLV, `2.5` exhaustion), indicator base periods (`ATR(14)`, `SMA(96)`, `EMA(200)`), break-even/stagnation thresholds, and risk parameters are **structurally fixed from domain priors**.

Only **4 parameters** may be optimized (total coarse grid = `720` combinations), requiring **$\ge 80\%$ profitable immediate neighbors** on Walk-Forward (`24m IS / 6m OOS`) and a single final pass on an untouched `25%` holdout vault:

| Parameter | Description | Range | Step | Count |
| :--- | :--- | :---: | :---: | :---: |
| `InpDonchianPeriod` | Structural compression channel lookback $N$ (`M15` bars) | `12 – 32` | `4` | `6` |
| `InpBreakoutBufferATR` | Breakout displacement buffer $k_{\text{buf}} \times \text{ATR}[2]$ | `0.05 – 0.30` | `0.05` | `6` |
| `InpStopLossATR` | Initial server-side Stop-Loss multiplier $m_{\text{SL}} \times \text{ATR}[1]$ | `1.20 – 2.10` | `0.30` | `4` |
| `InpTrailATR` | Chandelier trailing stop multiplier $m_{\text{trail}} \times \text{ATR}[1]$ | `1.50 – 2.70` | `0.30` | `5` |

#### 4.2 Recommended Baseline Parameter Combination to Test First
Test this baseline **before** running any optimization to verify raw structural edge on real ticks:
- `InpDonchianPeriod = 20` (5.0 hours — captures full late-Asian / pre-London consolidation)
- `InpBreakoutBufferATR = 0.15`
- `InpStopLossATR = 1.50`
- `InpTrailATR = 2.00`
- Symbol-specific physical spread cap (non-optimized): `InpMaxSpreadPoints = 12` (`EURUSD`), `18` (`GBPUSD`); `InpRiskPerTradePct = 0.50`.

---

### 5. Epistemic Classification: Evidence vs. Hypotheses vs. Untested Metrics

1. **Published Historical & Empirical Evidence (Established):**
   - Deterministic U-shaped/bimodal intraday FX volatility and liquidity seasonality centered on London open and London–NY overlap (*Andersen & Bollerslev, 1998*; *Breedon & Ranaldo, 2013*).
   - Positive intraday return autocorrelation during high-volume institutional execution hours driven by algorithmic order-splitting (*Chaboud et al., 2014*) vs. dealer inventory mean-reversion in thin overnight sessions (*Evans & Lyons, 2002*).
   - Severe CFD spread dilation and execution slippage around `17:00 NY` settlement, and adverse selection bias of passive limit orders during momentum breakouts.
   - Multiple-testing inflation of backtest Sharpe ratios and necessity of Deflated Sharpe Ratio / Walk-Forward validation (*Bailey & López de Prado, 2014*).
2. **Grounded Quantitative Hypotheses (Mechanistically Derived, Pre-Verification):**
   - Requiring closed-bar displacement (`+0.15 ATR`), candle body conviction (`>= 0.50`), and non-exhaustion (`<= 2.5 ATR`) filters out the majority of London-open liquidity sweeps and macro data spikes without needing fundamental news calendars.
   - Using `M15 EMA(200)` + diurnal `ATR(14)/SMA(96)` bounds isolates compressed pre-breakout energy aligned with higher-horizon institutional flow while eliminating multi-timeframe repaint/sync bugs in MQL5.
   - Exiting stagnant breakouts after `16` bars (`4h`) and liquidating at `16:00 NY` improves risk-adjusted return (Calmar/Sharpe) by removing dead-money drift and rollover tail losses.
3. **Results Requiring Experimental Validation (Phase 2/3 Real-Tick Testing):**
   - Exact net Profit Factor (hypothesized target `1.20 – 1.45`), annualized Sharpe Ratio, realized Win Rate, and Maximum Drawdown on the target broker's specific historical L1 real-tick feed (`Every tick based on real ticks`).
   - Location and width of the 4D parameter stability plateau on `EURUSD` vs. `GBPUSD` across 2016–2026 regimes.
   - Live market-order fill slippage distribution during `07:30 London` – `11:30 NY` on the deployment broker's ECN/Raw server.
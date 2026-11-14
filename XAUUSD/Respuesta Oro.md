### 1. XAU/USD Microstructure & Asset Research (CFD Raw Spread / Hedging)

* **Diurnal Variance Seasonality:** Gold exhibits strong intraday volatility clustering governed by institutional market transitions rather than continuous 24-hour diffusion. Asian hours (`01:00–08:00` London) are dominated by dealer inventory quoting and regional physical flow, producing compressed ranges, whereas `08:00–16:30` London encompasses the LBMA OTC open, London AM/PM Fixes (`10:30` / `15:00` London), and NY COMEX (`GC`) futures open (`13:20` London / `08:20` NY), generating ~65–75% of daily True Range.
* **Return Distribution & Tail Dynamics:** Intraday XAU/USD returns are strongly leptokurtic ($\text{kurtosis} > 8$ on M15) with positive serial correlation during high-volume expansion regimes and frequent shallow stop-sweeps ($0.05\text{–}0.15 \times \text{ATR}_{14}$) around resting session highs/lows.
* **CFD Execution Friction & Timeframe Viability:**
  * **M1–M3 Scalping:** Round-turn Raw Spread friction ($\approx \$0.08\text{–}\$0.15$ spread $+ \$5\text{–}\$7$/lot commission $\equiv \$0.13\text{–}\$0.22$/oz) consumes 15–35% of typical M1 expected gross edge and suffers severe backtest-to-live decay due to LP last-look latency and asymmetric slippage.
  * **M15 Intraday Structure (Optimal):** Typical initial stop distance ($1.2\text{–}1.6 \times \text{ATR}_{14} \approx \$4.50\text{–}\$9.00$/oz) reduces round-turn execution cost to **$< 3\%$ of $1R$**, rendering the edge resilient to real-world CFD slippage while providing ~120–180 trades/year for statistical significance.
* **Time Restrictions & Rollover:** Between `21:55` and `23:05` EET (`21:00–22:05` NY Close / CME Globex maintenance break), CFD liquidity evaporates, spreads widen $5\times\text{–}15\times$, and overnight swaps (including Wednesday $3\times$ swap) apply. Hard intraday flattening at `20:30` London (`20:00` Friday) eliminates rollover tail risk and swap drag.
* **Hedging Account Utilization:** `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` is exploited strictly for **ticket-level position isolation** (`POSITION_TICKET` + `MagicNumber`), allowing seamless multi-EA portfolio coexistence on `XAUUSD` without Netting position collisions. Toxic "hedge-locking" of losing trades is strictly prohibited (zero expectancy, double commission).

---

### 2. Candidate Strategy Comparison

| Candidate Strategy | Core Edge Mechanism | Typical Payoff / Skew | CFD Raw Spread Friction Sensitivity | Regime Tail Risk | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Adaptive Volatility-Compression Session Breakout (AVCSB — M15)** | Asian volatility compression $\rightarrow$ London/COMEX institutional liquidity expansion aligned with 50h macro trend | Win rate `38–46%`, Payoff `1.9–2.6R` (**Positive Skew**) | **Low** (`< 3%` of `1R`; Bid-referenced spread/velocity gate) | **Capped** (`1R` server SL, max 1 full loss/day, flat pre-rollover) | **SELECTED** |
| **2. Asian Session Bollinger/RSI Mean-Reversion Scalper (M5)** | Fading 2$\sigma$ range extremes during `23:00–06:00` London low-liquidity hours | Win rate `65–74%`, Payoff `0.4–0.6R` (**Negative Skew**) | **High** (`12–25%` of `1R`; vulnerable to post-rollover wide spreads) | **High** (unannounced PBOC/SHFE/geopolitical impulses wipe weeks of gains) | Rejected |
| **3. Intraday VWAP / EMA Pullback Continuation (M5/M15)** | Entering retracements to session VWAP after initial impulse | Win rate `45–52%`, Payoff `1.3–1.7R` (Moderate Skew) | **Low–Moderate** | **Moderate** (CFD tick volume is broker-specific proxy, degrading cross-broker robustness; misses non-pullback runaway days) | Runner-Up |
| **4. M1 Tick Order-Flow / Volatility Micro-Breakout Scalper** | Sub-minute tick velocity bursts | Win rate `48–55%`, Payoff `0.8–1.2R` | **Extreme** (highly sensitive to `50–200ms` latency & synthetic tick modeling) | **High** (severe live slippage asymmetry during macro spikes) | Rejected |
| **5. Multi-Timeframe Donchian/Keltner Swing Trend (H1)** | Multi-day breakout holding across sessions | Win rate `35–42%`, Payoff `2.2–3.2R` (**Positive Skew**) | **Very Low** | **Moderate–High** (overnight CFD swap erosion on Longs + weekend/rollover gaps; lower annual sample size `~45–65` trades/yr) | Rejected for Intraday/Scalp Mandate |

---

### 3. Selected Strategy: Adaptive Volatility-Compression Session Breakout (AVCSB)

Full unambiguous functional, mathematical, and MQL5 architectural specifications are provided in `XAUUSD_MQL5_EA_Specification.md`.

#### Justification for Selection
1. **Structural & Non-Arbitrageable Driver:** Anchored to physical/institutional market operating hours (LBMA & COMEX) with deterministic UK/US DST adjustment.
2. **Price-Level Invariance:** Every filter, buffer, stop, and trail scales dynamically via $\text{ATR}_{14}(\text{M15})$ and $\text{ADR}_{20}(\text{D1})$, maintaining stationarity across Gold's structural repricing from `$1,300` to `$2,700+`.
3. **100% Endogenous News/Shock Protection:** Replaces fundamental calendars with a **Bid-referenced trigger**, **live USD/ATR dual spread gate**, **M1 bar-velocity shock filter**, and a **$0.35 \times \text{ATR}_{14}$ maximum chase ceiling** that invalidates unfillable macro jump gaps.
4. **Minimal Degrees of Freedom (5 Optimizable Parameters):** High sample-to-parameter ratio ($\ge 150$ trades per parameter over a 5-year window) minimizes selection bias.

#### Operation Summary
1. **Box Construction (`01:00–08:00` London):** Measure High ($H_{\text{box}}$), Low ($L_{\text{box}}$), and Width ($W_{\text{box}}$) across 28 closed M15 bars.
2. **Compression Gate (`08:00` London):** Activate day iff $0.10 \le W_{\text{box}} / \text{ADR}_{20} \le r_{\max}$ (rejects both holiday dead feeds and already-exhausted Asian trend days).
3. **Execution (`08:00–16:00` London):** Trigger Long (`Short`) when `Bid` crosses $H_{\text{box}} + k_{\text{buf}}\text{ATR}_{14,1}$ ($L_{\text{box}} - k_{\text{buf}}\text{ATR}_{14,1}$) within the $0.35\text{ATR}_{14,1}$ chase band, gated by:
   * M15 $\text{EMA}_{N_{\text{EMA}}}$ price position + 1-hour non-opposing slope (`shift 1` vs `shift 5`),
   * Elapsed daily range $< 0.75 \times \text{ADR}_{20}$,
   * Live spread $\le \$0.35$ (and $\le 0.08\text{ATR}_{14,1}$) and M1 bar range $\le 1.20\text{ATR}_{14,1}$,
   * Max 1 trade/side/day and max 1 full-SL loss/day.
4. **Exits & Risk:** Risk `0.50%` of $\min(\text{Balance}, \text{Equity})$ inclusive of round-turn ECN commission. Initial SL sits beyond opposite box boundary clamped to $[0.90\text{ATR}_{14,1},\; k_{\text{SL}}\text{ATR}_{14,1}]$. Lock commission-adjusted Break-Even at $+1.20R$, activate 3-bar M15 Chandelier trail ($k_{\text{trail}}\text{ATR}_{14,1}$) post $+1.50R$, hard ceiling TP at $+4.50R$, and mandatory flat exit at `20:30` London (`20:00` Friday).

#### Recommended Timeframe
* **Primary Execution & Signal Timeframe:** **`M15`** (with completed **`D1`** bars `shift 1..20` for $\text{ADR}_{20}$ and **`M1`** `shift 0..1` strictly for intrabar jump-shock gating).

#### Mathematical Expectation & Risk-Return Profile (Target Baseline @ `0.50%` Risk/Trade)
Let $p = P(\text{Win})$, $\mu_W = \mathbb{E}[R \mid R > 0]$, $\mu_L = \mathbb{E}[|R| \mid R \le 0]$ (note $\mu_L < 1.0R$ due to $+1.2R$ BE locks and `20:30` time exits on stagnant trades):

$$\mathbb{E}[R] = p \cdot \mu_W - (1 - p) \cdot \mu_L - c_R$$

Under realistic target bounds ($p \in [0.40, 0.45]$, $\mu_W \in [1.85R, 2.30R]$, $\mu_L \in [0.78R, 0.88R]$, friction drag $c_R \approx 0.03R$):
* **Expected Edge per Trade ($\mathbb{E}[R]$):** $+0.22R \text{ to } +0.42R$ (`+0.11%` to `+0.21%` equity/trade at `0.50%` risk).
* **Expected Trade Frequency:** `120–170` trades/year.
* **Target Profit Factor:** `1.35 – 1.75` (net of spread, commission, and simulated slippage).
* **Target Max Equity Drawdown (@ `0.50%` risk):** `4.0% – 7.5%` (hard circuit breaker at `8.0%`), targeting annualized Return/MaxDD (Calmar) `> 2.0` and annualized Sharpe `1.3 – 1.9`.

---

### 4. Parameter Architecture: Optimizable Ranges & First-Test Baseline

All session boundaries, lookbacks ($\text{ATR}_{14}$, $\text{ADR}_{20}$), BE/Trail activation thresholds (`1.2R` / `1.5R` / `4.5R`), and risk circuit breakers remain **strictly fixed** (see Section 8 of `XAUUSD_MQL5_EA_Specification.md`). Only **5 orthogonal parameters** are optimizable:

| Parameter | Economic Role | Optimizable Range | Step | Discrete Levels | **Recommended First-Test Value** |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `InpMaxCompRatio` | Pre-London compression ceiling ($W_{\text{box}}/\text{ADR}_{20}$) | `0.30 – 0.54` | `0.04` | `7` | **`0.42`** |
| `InpBreakoutBufATR` | Stop-sweep clearance buffer ($\times \text{ATR}_{14}$) | `0.05 – 0.30` | `0.05` | `6` | **`0.15`** |
| `InpRegimeEMAPeriod` | Macro directional filter horizon on M15 | `120 – 280` | `40` | `5` | **`200`** |
| `InpMaxSL_ATR` | Initial adverse excursion cap ($\times \text{ATR}_{14}$) | `1.20 – 2.20` | `0.20` | `6` | **`1.60`** |
| `InpTrailATR` | Right-tail Chandelier trail width ($\times \text{ATR}_{14}$) | `1.60 – 3.00` | `0.20` | `8` | **`2.20`** |

**First-Test Baseline Vector:** `(0.42, 0.15, 200, 1.60, 2.20)` with `InpRiskPercent = 0.50`, `InpMaxSpreadUSD = 0.35`, `InpCommissionPerLotRT = 7.0` on MT5 *"Every tick based on real ticks"* (`2018–2026`) **before** running any optimization, establishing an unoptimized zero-tuning benchmark.

---

### 5. Epistemic Classification of Claims

| Category | Specific Elements in This Design |
| :--- | :--- |
| **1. Published Historical Evidence** | • Strong intraday volatility/volume seasonality in Gold peaking at London Open, LBMA Fixes, and COMEX Open (Cai, Cheung & Wong, *J. Futures Markets*; Baur et al.).<br>• Short-term volatility compression preceding range expansion (Crabel ORB literature; intraday GARCH clustering in precious metals).<br>• Positive serial correlation / momentum persistence during high-volume commodity breakout regimes and leptokurtic fat tails.<br>• Overfitting reduction via low parameter dimensionality, Walk-Forward Efficiency, and plateau selection (Bailey & López de Prado). |
| **2. Grounded Quantitative Hypotheses** | • Bounding $W_{\text{box}}/\text{ADR}_{20} \le 0.42$ filters out Asian-exhausted sessions and improves subsequent London/NY breakout expectancy.<br>• Evaluating triggers solely on `Bid` combined with live USD spread + M1 velocity gates neutralizes macro-spike slippage without a news feed.<br>• Clamping $SL_0$ to $[0.90\text{ATR}_{14}, 1.60\text{ATR}_{14}]$ stabilizes $R$-multiple variance across both tight and wide consolidation boxes. |
| **3. Must Be Experimentally Validated (Phase 2/3)** | • Exact realized net Profit Factor, Win Rate, $\mathbb{E}[R]$, and Walk-Forward Efficiency (`WFE >= 0.55`) on target broker's historical real-tick feed.<br>• Sensitivity of net expectancy under `100–500ms` execution latency and `$0.15–$0.30/oz` adverse stop-order/market-order slippage.<br>• Stability of the 5D parameter plateau across low-nominal (`2018–2019`) vs. high-nominal (`2024–2026`) Gold price regimes and across secondary LP feeds. |
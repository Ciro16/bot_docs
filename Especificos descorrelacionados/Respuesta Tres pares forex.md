### 1. Market Microstructure & Asset Research (Raw Spread CFD, Hedging)

#### Execution Environment Implications
- **Raw Spread + Explicit Commission**: Effective transaction cost is $C_{\text{total}} = \text{Spread}_{\text{raw}} + C_{\text{RT}} + \text{Slippage}$. On M1, a $0.7\text{–}0.9$ pip all-in friction consumes $25\text{–}40\%$ of bar ATR, destroying net expectancy. **M5** (for deepest-book `EURUSD`) and **M15** (for `USDCAD` and `USDJPY`) maximize signal-to-friction ratio while preserving intraday trade sample size.
- **MT5 Hedging (`ACCOUNT_MARGIN_MODE_RETAIL_HEDGING`)**: Enables strict ticket-level isolation across the three EAs via independent `InpMagicNumber` identifiers without position netting collisions. Within each individual EA, simultaneous opposing positions (self-hedging) are prohibited because holding offsetting inventory pays double ECN commission for zero net exposure.

#### Pair-Specific Microstructure & Time Restrictions

| Pair | Dominant Intraday Regime | Volatility & Tail Profile | Optimal TF | Mandatory Time Restrictions (UTC / ET) |
| :--- | :--- | :--- | :--- | :--- |
| **EURUSD** | Deepest top-of-book liquidity; strong institutional TWAP/VWAP execution flow during Frankfurt/London & NY overlap; mean-reverting noise outside active hours. | Moderate daily range ($55\text{–}85$ pips); near-symmetric intraday tails; raw spread $0.0\text{–}0.2$ pips during `07:00–16:00 UTC`. | **M5** | **Trade**: `08:00–15:30 UTC` (`14:30 UTC` Fri). **Avoid**: `16:00 UTC` WMR London Fix whip-saws; `21:00–00:30 UTC` swap rollover spread widening. **Hard Flat**: `16:55 UTC`. |
| **USDCAD** | **Co-timezone anomaly**: US and Canada share Eastern Time (`13:00–21:00 UTC`). During `02:00–11:45 UTC`, both domestic macro calendars and NYMEX WTI pit flow are dormant, creating dealer-driven stationary ranges. | Bifurcated: low realized variance in Asian/EU mornings; violent discontinuous jumps at `08:30 ET` simultaneous US/CAD data & WTI shocks. Raw spread $0.2\text{–}0.5$ pips. | **M15** | **Trade**: `02:00 UTC` to `06:45 ET`. **Hard Flat**: `08:10 ET` (`13:10 UTC` EST / `12:10 UTC` EDT — 20 min *before* `08:30 ET` US/CAD releases). **Avoid**: `21:00–02:00 UTC` rollover. |
| **USDJPY** | **Tri-session liquidity** (Tokyo, London, NY); high positive return autocorrelation during volatility expansions; driven by UST–JGB yield differentials and Tokyo Fixing flows. | Leptokurtic (fat directional tails); clusters tightly before $40\text{–}120$ pip directional expansions. Raw spread $0.1\text{–}0.3$ pips. | **M15** | **Trade**: `01:00–04:00 UTC` (starts 5m *after* `00:55 UTC` / `09:55 JST` Tokyo Fix) & `07:00–16:00 UTC`. **Avoid**: `00:50–01:00 UTC` Fix spike & `21:00–23:30 UTC` rollover. **Hard Flat**: `20:30 UTC`. |

---

### 2. Candidate Strategy Comparison & Orthogonal Portfolio Selection

#### Studied Candidates per Pair

| Pair | Candidate A | Candidate B | Candidate C | Selected | Rejection Reason for Alternatives |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **EURUSD** | **Session-Anchored VWAP Trend-Pullback (M5)** | Asian-Range False-Breakout Sweep (M5) | London Open Initial-Balance Breakout (M15) | **Candidate A** | *Cand. B*: Low trade frequency ($\sim 1\text{–}2$/wk) limits statistical power; correlates with MR tail risk. *Cand. C*: High false-breakout rate on EURUSD post-2018 due to HFT stop-hunting around Asian highs/lows. |
| **USDCAD** | **Co-Timezone Quiet-Session Z-Score Mean Reversion (M15)** | NY-Session Oil-Proxy Momentum Breakout (M15) | H1 Moving-Average Crossover Trend (H1) | **Candidate A** | *Cand. B*: Requires external WTI CFD feed (breaks single-symbol MT5 portability and suffers simultaneous `08:30 ET` slippage). *Cand. C*: Insufficient trade count and high multi-day swap exposure. |
| **USDJPY** | **Volatility-Squeeze Impulse Breakout + Chandelier Trail (M15)** | Tokyo-Session Bollinger Fade (M15) | Carry-Biased Long-Only Dip Buyer (H1) | **Candidate A** | *Cand. B*: Catastrophic left-tail blowups during BoJ/MoF announcements and unscheduled yield spikes. *Cand. C*: Regime-fragile when UST–JGB rate cycle turns bearish. |

#### Portfolio Risk Diversification Matrix
1. **Behavioral Orthogonality**:
   - `EA1 (EURUSD)` = **Trend-Pullback Continuation** (neutral/mild positive skew, peak EU/US overlap `08:00–16:55 UTC`).
   - `EA2 (USDCAD)` = **Stationary Range Mean Reversion** (bounded negative skew, off-peak `02:00 UTC–08:10 ET`).
   - `EA3 (USDJPY)` = **Volatility-Expansion Breakout** (strong positive skew / long-volatility convexity, `01:00–04:00` & `07:00–20:30 UTC`).
2. **USD Exposure & Regime Hedging**: All three pairs carry `USD`, but none are directionally biased (`Long`/`Short` symmetric), their active clocks only partially overlap (`EA2` exits before NY macro opens while `EA1`/`EA3` harvest NY volatility), and `EA3` profits from volatility shocks that trigger `EA2`'s ADX/stop circuit breakers.

---

### 3. MQL5 Technical Specification Files

Full unambiguous implementation specifications (state timelines, closed-bar mathematical formulas, MT5 handle notes such as `iADXWilder` vs `iADX`, cross-currency `SYMBOL_TRADE_TICK_VALUE_LOSS` + commission-inclusive lot sizing, and input tables) have been generated in:
1. `SPEC_EA1_EURUSD_AVWAP_Pullback.md`
2. `SPEC_EA2_USDCAD_QuietSession_MeanReversion.md`
3. `SPEC_EA3_USDJPY_VolSqueeze_Breakout.md`

---

### 4. Selected Strategy Profiles, Parameter Budgets & Expectations

Net mathematical expectation per trade in $R$-multiples (where $1R$ includes round-turn raw commission):
$$E[R] = p_{\text{win}} \cdot \overline{R}_{\text{win}} - (1 - p_{\text{win}}) \cdot \overline{R}_{\text{loss}}$$

#### Strategy 1 — `EURUSD` Session-Anchored VWAP Pullback Scalper (`PERIOD_M5`)
- **Spec**: `SPEC_EA1_EURUSD_AVWAP_Pullback.md`
- **Justification & Operation**: Anchors cumulative tick-volume VWAP and volume-weighted $\sigma_{\text{VWAP}}$ at `07:00 UTC`. Requires an initial directional impulse ($\text{SessionExtreme} \ge \text{AVWAP} \pm 1.5\sigma_{\text{VWAP}}$, aligned with `EMA(48)` and rising/falling AVWAP slope), waits for a controlled 1–3 bar pullback into $\text{AVWAP} \pm \alpha \sigma_{\text{VWAP}}$ without closing beyond $\mp 1.0\sigma_{\text{VWAP}}$, and enters on a bar-close micro-breakout (`Close[1] > High[2]` for Long). Exits via swing+ATR `SL` (`4–18` pips), fixed $R$-multiple `TP`, `+1.0R` commission-buffered break-even, `1.25 SD` structural invalidation, or `16:55 UTC` hard flat.
- **Target Risk-Return Profile** *(Hypothesis to validate)*: Win rate $48\text{–}55\%$ (including BE scratches), realized payoff ratio $1.35\text{–}1.55$, target $E[R] \approx +0.12R \text{ to } +0.22R$, Profit Factor $1.25\text{–}1.50$, $\sim 180\text{–}300$ trades/year.
- **Fixed vs. Optimizable Parameters**: Session anchors (`07:00`/`08:00`/`15:30`/`16:55 UTC`), `EMA(48)`, `ATR(14)`, impulse threshold (`1.5 SD`), invalidation (`1.0`/`1.25 SD`), risk (`0.5%`), and spread cap (`0.8` pips) are **FIXED**. Only **3 parameters** are optimizable ($216$ grid states):
  - `InpPullbackZoneSD`: `0.15` to `0.65`, step `0.10`
  - `InpSL_ATR_Mult`: `0.50` to `1.25`, step `0.15`
  - `InpTP_R_Mult`: `1.20` to `2.20`, step `0.20`
- **First Baseline Test Vector**: `InpPullbackZoneSD = 0.35`, `InpSL_ATR_Mult = 0.80`, `InpTP_R_Mult = 1.60`.

#### Strategy 2 — `USDCAD` Co-Timezone Quiet-Session Mean Reversion (`PERIOD_M15`)
- **Spec**: `SPEC_EA2_USDCAD_QuietSession_MeanReversion.md`
- **Justification & Operation**: Exploits North American off-hours (`02:00 UTC` to `06:45 ET`) when `ADXWilder(14) < InpMaxADX` and `EMA(32)` 1-hour drift $\le 0.80\,\text{ATR}$. Enters on a reversal candle after price reaches extreme rolling Z-score ($\pm Z_{\text{entry}}$, capped before $\pm 2.8\sigma$ crash bars) paired with `RSI(3) <= 15 / >= 85` exhaustion. Targets dynamic equilibrium `SMA(N)` (server `TP` synced on M15 bar close), guarded by an untouched catastrophic ATR stop (break-even disabled), a single-SL-per-day circuit breaker, a 4-hour time stop, and an unconditional `08:10 ET` pre-news market close.
- **Target Risk-Return Profile** *(Hypothesis to validate)*: Win rate $62\text{–}69\%$, payoff ratio $0.75\text{–}1.00$, target $E[R] \approx +0.10R \text{ to } +0.20R$, Profit Factor $1.25\text{–}1.55$, $\sim 110\text{–}190$ trades/year.
- **Fixed vs. Optimizable Parameters**: Entry/exit clocks (`02:00 UTC`, `06:45 ET`, `08:10 ET`), `RSI(3)` (`15/85`), runaway cap (`2.8 SD`), `EMA(32)` slope guard, break-even (`false`), and 1-SL/day halt are **FIXED**. Only **4 parameters** are optimizable ($625$ grid states):
  - `InpLookbackPeriod`: `16` to `32`, step `4`
  - `InpZScoreEntry`: `1.75` to `2.35`, step `0.15`
  - `InpMaxADX`: `18.0` to `30.0`, step `3.0`
  - `InpSL_ATR_Mult`: `1.60` to `2.40`, step `0.20`
- **First Baseline Test Vector**: `InpLookbackPeriod = 20`, `InpZScoreEntry = 2.00`, `InpMaxADX = 24.0`, `InpSL_ATR_Mult = 2.00`.

#### Strategy 3 — `USDJPY` Volatility-Squeeze Breakout & Trend Rider (`PERIOD_M15`)
- **Spec**: `SPEC_EA3_USDJPY_VolSqueeze_Breakout.md`
- **Justification & Operation**: Detects multi-bar volatility compression (`BB(20, 2.0)` inside `KC(20, k)` for $\ge N_{\text{sqz}}$ bars) during Post-Tokyo-Fix (`01:00–04:00 UTC`) and London/NY (`07:00–16:00 UTC`) windows. Enters when `bar[1]` closes outside both `BB` and the 12-bar Donchian box in the direction of `EMA(100)`, with $\ge 1.2\times$ tick-volume surge, strong bar-close location (top/bottom $30\%$), and non-exhausted range ($\text{TR}_1 \le 2.5\,\text{ATR}$). Uses `+1.2R` break-even, an 8-bar Chandelier ATR trailing stop activated at `+1.5R` (ceiling `TP = 4.5R`), a 2-hour stagnation kill if $\text{MFE} < 0.5R$, and `20:30 UTC` hard flat.
- **Target Risk-Return Profile** *(Hypothesis to validate)*: Win rate $37\text{–}44\%$, payoff ratio $2.0\text{–}2.8$, target $E[R] \approx +0.14R \text{ to } +0.25R$, Profit Factor $1.25\text{–}1.50$, positive return skewness, $\sim 120\text{–}210$ trades/year.
- **Fixed vs. Optimizable Parameters**: Session windows (`01:00–04:00`, `07:00–16:00`, `20:30 UTC`), `BB(20, 2.0)`, `Donchian(12)`, `EMA(100)`, volume multiplier (`1.20`), close-strength (`0.70`), BE (`1.2R`), trail activation (`1.5R`), and ceiling `TP` (`4.5R`) are **FIXED**. Only **4 parameters** are optimizable ($750$ grid states):
  - `InpKC_Mult`: `1.30` to `1.80`, step `0.10`
  - `InpMinSqueezeBars`: `3` to `7`, step `1`
  - `InpSL_ATR_Mult`: `1.20` to `2.00`, step `0.20`
  - `InpTrail_ATR_Mult`: `1.80` to `3.00`, step `0.30`
- **First Baseline Test Vector**: `InpKC_Mult = 1.50`, `InpMinSqueezeBars = 4`, `InpSL_ATR_Mult = 1.50`, `InpTrail_ATR_Mult = 2.20`.

---

### 5. Over-Optimization Prevention & Out-of-Sample (OOS) Validation Protocol

1. **Data Partitioning & Tick Fidelity**:
   - Minimum `8–10` years of broker **Real Ticks** (`Every tick based on real ticks` in MT5 Strategy Tester; never `1 minute OHLC` for M5/M15 scalping/intraday).
   - **3-Tier Split**:
     - *Development / In-Sample (IS)*: First $50\%$ of dataset.
     - *Walk-Forward / Rolling Validation*: Middle $30\%$ via **Anchored or Rolling Walk-Forward Analysis (WFA)** (`18-month IS` $\rightarrow$ `6-month OOS`, minimum Walk-Forward Efficiency $\text{WFE} \ge 50\%$).
     - *Untouched Final Holdout (True OOS)*: Most recent $20\%$ — run **exactly once** per selected parameter vector; if it fails, reject the strategy rather than re-tuning.
2. **Objective Function & Plateau Selection**:
   - Optimize a composite fitness score: $\text{Fitness} = \text{RecoveryFactor} \times \sqrt{N_{\text{trades}}} \times (1 - R^2_{\text{drawdown}})$, rejecting any pass with $< 100$ trades per year or Profit Factor $< 1.15$.
   - Select the **centroid of a contiguous 2D/3D parameter plateau** where all immediate neighbor steps remain profitable ($\ge 80\%$ of peak fitness), never an isolated global maximum. Calculate **Deflated Sharpe Ratio (DSR)** (Bailey & López de Prado) accounting for total grid trials ($216$, $625$, and $750$).
3. **Friction & Monte Carlo Stress Tests**:
   - **Execution Degradation Test**: Re-run selected parameters with $+0.3$ pips extra slippage per side, $1.5\times$ raw commission, and `100–250 ms` simulated execution latency in MT5. Net $E[R]$ must remain strictly $> +0.05R$.
   - **Monte Carlo (`5,000` paths)**: Bootstrap trade sequence with $10\%$ random trade skipping and $\pm 15\%$ return jitter; require $95\text{th}$-percentile Maximum Drawdown $< 12\%$ at $0.5\%$ risk/trade per EA ($1.5\%$ max simultaneous portfolio risk).
   - **Portfolio Correlation Check**: Verify daily P&L Pearson and tail-loss correlations across the three EAs remain $|\rho| < 0.25$.

---

### 6. Epistemic Classification of Claims

- **Published Historical Evidence**:
  - Intraday FX volatility U-shapes, session handoff volume concentration, WMR `16:00 UTC` and Tokyo `00:55 UTC` (`09:55 JST`) fixing anomalies (*Ito & Yamada, 2015; Melvin & Prins, 2015; Breedon & Ranaldo, 2013*).
  - Co-timezone FX pair off-peak negative return autocorrelation and quiet-session mean reversion (*Ranaldo, 2009; Corwin & Schultz / FX dealer inventory models*).
  - High correlation ($0.85\text{–}0.92$) between decentralized FX tick arrival volume and spot interbank volume (*Banti, Phylaktis & Sarno, 2012; Chaboud et al., 2014*).
  - Deflated Sharpe Ratio and Combinatorially Purged / Walk-Forward overfitting controls (*Bailey & López de Prado, 2014*).
- **Grounded Hypotheses (Structural Design Choices)**:
  - Anchoring EURUSD M5 VWAP specifically at `07:00 UTC` with a `1.5 SD` prior-impulse requirement isolates institutional trend days from dead-range chop.
  - Enforcing a DST-adaptive `08:10 ET` unconditional exit and a 1-SL/day halt on USDCAD eliminates the primary left-tail failure mode of FX mean reversion without relying on external news-calendar APIs.
  - Requiring tick-volume expansion ($\ge 1.2\times$) plus bar-close range strength ($\ge 0.70$) filters false Bollinger/Keltner squeeze breaks on USDJPY.
- **Results Requiring Experimental Validation**:
  - Exact net win rates, realized $E[R]$, Profit Factors, optimal plateau centroids, and empirical cross-EA drawdown correlation on your target broker's specific Raw Spread tick feed, liquidity bridge, and commission schedule.

---

### 7. High-Impact Prompt Improvements

Adding four concrete constraints to your prompt would eliminate remaining broker/portfolio assumptions and sharpen parameter calibration immediately:
1. **Exact Broker Friction & Server Time Convention**: Specify round-turn commission per lot (e.g., `$6.00` vs `$7.00` USD/lot), account deposit currency, and broker server GMT/DST rule (e.g., `GMT+2 / GMT+3 US DST`) so minimum pip floors and Strategy Tester UTC offsets match your exact feed.
2. **Account Capital, Leverage & Drawdown Mandate**: State starting equity, maximum CFD leverage (e.g., `1:30` ESMA retail vs `1:100+` professional), and hard portfolio drawdown limit (e.g., prop-firm `5%` daily / `10%` static DD vs proprietary compounding) — this directly governs `InpRiskPerTradePct` and margin caps.
3. **Broker Real-Tick History Horizon**: Specify the earliest clean real-tick year available on your MT5 terminal (e.g., `2016–2026`) so IS/WFA/OOS window lengths can be locked to exact calendar dates.
4. **External Data / DLL Policy**: Explicitly state whether EAs must remain `100%` self-contained single-chart MQL5 (required for MQL5 Cloud Network optimization) or whether `CalendarValueHistory()` / `WebRequest()` macro-news filters are permitted.
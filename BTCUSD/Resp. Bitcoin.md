### 1. BTC/USD CFD Market & Microstructure Research

#### Structural Properties & CFD Execution Constraints
1. **Volatility Clustering & Leptokurtic Tails:** Intraday BTC/USD returns exhibit extreme excess kurtosis ($>10$ on M5–H1) and persistent GARCH autocorrelation in $|\Delta P_t|$. Directional impulses are disproportionately driven by leveraged perpetual-futures liquidation cascades on major crypto venues, which propagate instantaneously into CFD liquidity provider (LP) feeds.
2. **CFD Raw Spread Friction vs. Timeframe Viability:**
   - Unlike exchange perpetuals with maker rebates and L2 order-book depth, MT5 Raw Spread CFDs incur **all-in round-turn friction of ~4–9 bps** (raw bid-ask spread + explicit round-turn commission + stop slippage) and expose only **synthetic tick volume** (quote-update frequency rather than true notional volume).
   - **M1–M3 Scalping Failure Mode:** Typical M1 mean-reversion or momentum excursions (8–18 bps) lose 40%–85% of gross expectancy to execution friction and LP last-look slippage.
   - **M15 Sweet Spot:** M15 bars filter quote noise while preserving sufficient sample frequency ($\sim 80\text{–}140$ trades/year) and capturing multi-hour expansion waves ($80\text{–}350+$ bps) where round-turn costs drop below $8\%$ of average winning excursion.
3. **Intraday Seasonality & Time Restrictions:**
   - **Peak Institutional Flow (`07:00–20:30 UTC`, Mon–Fri):** Highest realized directional efficiency occurs across London Open through US Cash Equity / Spot BTC ETF active hours (`13:30–20:00 UTC`).
   - **Daily Rollover Hazard (`21:45–00:15 UTC` / NY 17:00):** CFD LPs widen spreads sharply and levy daily swap charges (often punitive on crypto CFDs). Unproven intraday trades must exit prior to `21:45 UTC`, and new entries must remain blocked.
   - **Weekend Regime Degradation (Sat–Sun):** Absence of CME futures and Spot ETF arbitrage creation/redemption reduces institutional trend follow-through, increases stop-hunt fakeouts, and widens CFD spreads. All positions close Friday `21:00 UTC`.

---

### 2. Candidate Strategy Comparison

| Candidate Strategy | Core Mechanism | Horizon | Expected Skew / Win Rate | Suitability for MT5 BTC/USD CFD | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Volatility Squeeze Impulse Breakout (`VSIB-M15`)** | Bollinger-inside-Keltner multi-bar compression + Donchian breakout + Kaufman Efficiency Ratio + H1 EMA regime + Chandelier ATR trail | **M15** (H1 filter) | Positive skew / `38%–45%` WR | **Optimal.** Low trade frequency minimizes commission drag; uncapped trailing stop harvests liquidation cascades; zero reliance on L2/real volume. | **SELECTED** |
| **2. US Session / ETF Opening Range Breakout (`ORB-M15`)** | Breakout of `13:30–14:15 UTC` cash/ETF opening range with ATR stop & session close exit | M5 / M15 | Moderate positive skew / `42%–48%` WR | **Viable runner-up**, but capped at $\le 1$ opportunity/day, missing European and macro catalyst breakouts and slowing out-of-sample statistical convergence. | Rejected (Session logic absorbed into #1) |
| **3. Intraday Bollinger / VWAP Mean Reversion** | Fade $2.5\sigma$ band extremes back to session VWAP during low-ADX regimes | M5 | Negative skew / `58%–65%` WR | **Fragile.** CFD tick-volume distorts true notional VWAP; BTC liquidation cascades slice through $3\sigma+$ without reverting, creating severe left-tail drawdowns. | Rejected |
| **4. Sub-Minute Tick / Order-Flow Momentum Scalper** | Micro-burst tick velocity & quote-imbalance continuation | M1 / Tick | Thin symmetric / `50%–54%` WR | **Unviable on CFD.** No true L2 depth or aggressor tape on MT5; raw spread + commission + market/stop slippage turns gross alpha net-negative. | Rejected |

---

### 3. Selected Strategy Summary: `VSIB-M15`

Full MQL5 implementation specification generated in `BTCUSD_VSIB_MQL5_Specification.md`.

#### Justification for Selection
`VSIB-M15` directly targets Bitcoin's strongest empirical inefficiency—the transition from low-volatility equilibrium coiling into leveraged directional expansion—while respecting every constraint of a **CFD Raw Spread Hedging** environment:
- Pure price/volatility formulation avoids unreliable CFD tick-volume indicators.
- Closed-bar M15 evaluation eliminates intrabar repainting and reduces sensitivity to micro-spread jitter.
- `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` ticket isolation (`InpMagicNumber`) prevents interference with other account strategies while strictly forbidding simultaneous long/short locks (which carry negative mathematical expectation from double commission and swap).

#### Operation
1. **Regime & Session Gate:** Active Mon–Fri `07:00–20:30 UTC` (Friday cutoff `19:00 UTC`), spread $\le 12\%$ of M15 `ATR(14)`, `ATR(14)/Close >= 0.15%`, daily drawdown $< 2.0\%$.
2. **Compression Arming:** At least 3 of closed M15 bars `[2..5]` satisfy Bollinger Bands `(20, 2.0)` strictly inside Keltner Channels `(20, InpSqueezeMult * ATR14)`.
3. **Directional Trigger (Closed Bar `[1]`):**
   - Price closes beyond prior `InpDonchianPeriod`-bar High/Low (`shifts 2..N+1`) AND outside `BB(20, 2.0)`.
   - Candle body $\ge 50\%$ of bar range; 10-bar Kaufman Efficiency Ratio $\ge 0.35$; anti-exhaustion cap `TR[1] <= 3.5 * ATR[2]`.
   - Structural alignment with closed `PERIOD_H1` `EMA(50)` (`shift 1` level and positive/negative slope vs `shift 2` — zero lookahead).
4. **Exit & Risk Management:**
   - Commission- and slippage-adjusted fractional equity sizing (`0.50%` equity risk/trade).
   - Atomic server-side initial `SL` at `InpSLATRMult * ATR[1]`; uncapped `TP` (`0.0`).
   - Break-even + round-turn fee buffer locked once closed M15 `Close[1]` reaches `+1.5R`.
   - Monotonic Chandelier trailing stop at `HighestHigh/LowestLow -/+ InpTrailATRMult * ATR[1]`.
   - 16-bar (`4h`) stagnation exit if unrealized profit `< +0.5R`; `21:45 UTC` pre-rollover exit for non-BE positions; `Friday 21:00 UTC` hard flat.

#### Mathematical Expectation & Risk–Return Profile (Target Envelope at `0.50%` Risk/Trade)
$$\mathbb{E}[R] = \left(P_{\text{win}} \times \overline{R}_{\text{win}}\right) - \left((1 - P_{\text{win}}) \times \overline{R}_{\text{loss}}\right) - C_{\text{friction}}$$
- **Win Rate ($P_{\text{win}}$):** `38% – 44%` (including early stagnation and BE exits).
- **Payoff Ratio ($\overline{R}_{\text{win}} / \overline{R}_{\text{loss}}$):** `1.9 – 2.6` (driven by `+3R` to `+8R` right-tail breakout runners vs. sub-`1R` average loss mitigated by stagnation stops).
- **Expected Net Expectancy:** `+0.18R to +0.32R` per trade after spread, commission, and slippage.
- **Target Portfolio Metrics:** Profit Factor `1.35 – 1.75`, Annualized Sharpe `1.3 – 1.9`, Expected Max Equity Drawdown `6% – 11%` (at `0.50%` risk/trade).

#### Recommended Strategy Timeframe
- **Primary Execution Timeframe:** `PERIOD_M15`
- **Structural Regime Filter Timeframe:** `PERIOD_H1` (evaluated strictly on closed bar `shift = 1, 2`)

---

### 4. Over-Optimization Control & Parameter Recommendations

All structural lookbacks (`BB=20/2.0`, `ATR=14`, `H1 EMA=50`, `ER=0.35/10`, `BE=1.5R`, `TimeStop=16`, session bounds) are **locked a priori**. Optimization is restricted to **4 orthogonal degrees of freedom** ($< 500$ valid grid states after enforcing `InpTrailATRMult > InpSLATRMult`):

| Optimizable Parameter | Role | Min | Max | Step | Grid Points |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `InpSqueezeMult` | Compression tightness (`KC` ATR multiplier) | `1.20` | `1.80` | `0.15` | 5 |
| `InpDonchianPeriod` | Structural breakout channel lookback (bars) | `12` | `28` | `4` | 5 |
| `InpSLATRMult` | Initial hard Stop-Loss (`ATR` multiple) | `1.50` | `2.50` | `0.25` | 5 |
| `InpTrailATRMult` | Chandelier trailing stop (`ATR` multiple, `> SL`) | `2.50` | `4.00` | `0.50` | 4 |

#### Recommended Baseline Vector to Test First (Zero-Optimization Prior)
Run an unoptimized single baseline test across the full multi-year tick dataset **before** any grid search to verify raw structural edge:
- `InpSqueezeMult = 1.50`
- `InpDonchianPeriod = 20`
- `InpSLATRMult = 2.00`
- `InpTrailATRMult = 3.00`
- `InpRiskPct = 0.50`

---

### 5. Epistemic Classification: Evidence vs. Hypotheses vs. Untested Claims

| Category | Specific Statements in This Research |
| :--- | :--- |
| **Published Historical Evidence** | • Intraday BTC volatility clustering, GARCH persistence, and heavy-tailed return distributions ($K > 10$) (Katsiampa, 2017; Baur & Dimpfl, 2018).<br>• Significant intraday liquidity and realized volatility seasonality peaking during EU/US overlap and decaying on weekends (Baur et al., 2019; Dyhrberg et al., 2018).<br>• Positive short-horizon time-series momentum following volatility breakouts vs. left-tail crash risk in unconditioned crypto mean reversion (Liu, Tsyvinski & Wu, 2022; Shen et al., 2020).<br>• Selection bias inflation under high parameter degrees of freedom requiring Deflated Sharpe / Walk-Forward controls (Bailey & López de Prado, 2014). |
| **Grounded Quantitative Hypotheses** | • Filtering M15 Donchian/BB breakouts by multi-bar Keltner compression (`SqueezeArmed`) + Kaufman Efficiency Ratio (`ER >= 0.35`) + anti-exhaustion cap (`TR <= 3.5 ATR`) increases signal-to-noise ratio enough to overcome CFD Raw Spread + commission friction.<br>• Closing non-BE positions at `21:45 UTC` and flattening Friday `21:00 UTC` improves net Sharpe by eliminating CFD swap drag, 17:00 NY spread spikes, and weekend gap/fakeout losses.<br>• Capping optimization at 4 orthogonal parameters yields flatter parameter plateaus and lower IS-to-OOS degradation than multi-indicator rule mining. |
| **Requires Experimental Testing** | • Exact realized net expectancy (`+0.18R–0.32R`), Profit Factor, Win Rate, and Max Drawdown on your specific CFD broker's historical real-tick feed, raw commission schedule, and stop-order slippage distribution.<br>• Optimal plateau location within the 4D parameter grid (`InpSqueezeMult`, `InpDonchianPeriod`, `InpSLATRMult`, `InpTrailATRMult`) across post-ETF (2024–2026) vs. pre-ETF (2020–2023) BTC volatility regimes.<br>• Sensitivity of overnight carry on `+1.5R` BE-locked runners versus a strict `21:45 UTC` unconditional flat exit under the target broker's exact long/short BTC swap rates. |
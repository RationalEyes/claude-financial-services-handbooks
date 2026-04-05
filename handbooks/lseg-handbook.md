# LSEG Handbook

**The Definitive Guide to the Claude Cowork LSEG Plugin**

---

**Plugin Name:** lseg
**Version:** 1.0.0
**Author:** LSEG (London Stock Exchange Group)
**Description:** Price bonds, analyze yield curves, evaluate FX carry trades, value options, and build macro dashboards using LSEG financial data and analytics.
**Plugin Pack:** Anthropic Financial Services Plugins (Partner-Built)

---

## Table of Contents

1. [Part I: Overview and Quick Start](#part-i-overview-and-quick-start)
2. [Part II: Commands Reference](#part-ii-commands-reference)
3. [Part III: Skills Deep Dive](#part-iii-skills-deep-dive)
4. [Part IV: Connectors and MCP Servers](#part-iv-connectors-and-mcp-servers)
5. [Part V: Customization and Extension](#part-v-customization-and-extension)
6. [Part VI: File Reference](#part-vi-file-reference)
7. [Part VII: Troubleshooting and FAQ](#part-vii-troubleshooting-and-faq)

---

## Part I: Overview and Quick Start

### What This Plugin Does

The LSEG plugin is a **partner-built** Claude Cowork plugin developed by LSEG (London Stock Exchange Group), one of the world's largest financial market infrastructure providers. It packages LSEG's institutional-grade financial analytics MCP tools into eight high-level workflows that stitch together multiple tool calls for common trading and investment analysis tasks.

This is not a general-purpose finance plugin. It connects directly to the **LFA MCP Server** -- LSEG's proprietary financial analytics API -- and delivers live bond pricing, yield curve construction, FX forward curves, option valuation with full Greeks, swap pricing, volatility surfaces, analyst consensus estimates, and macroeconomic data series. Each command orchestrates four to six individual MCP tool calls into a cohesive analysis, eliminating the need to call tools one at a time and assemble the results manually.

**This plugin is standalone.** It has its own MCP server connection and does not depend on, extend, or require any other plugin in the Anthropic Financial Services collection. You can install and use it independently.

**Important Disclaimer:** This plugin provides financial analytics and data. It does not constitute investment advice, trading recommendations, or financial guidance. All outputs should be reviewed by qualified professionals before use in trading decisions, risk management, or regulatory reporting.

### Who This Plugin Serves

| Role | Primary Use Cases |
|------|------------------|
| Fixed Income Trader | Bond pricing, relative value analysis, basis trading, portfolio risk |
| Rates Strategist | Swap curve construction, curve trade identification, real rate decomposition |
| FX Trader | Carry trade evaluation, forward curve analysis, vol surface assessment |
| Options Trader | Volatility surface analysis, Greeks computation, implied vs realized vol |
| Macro Analyst | Economic indicator dashboards, yield curve shape analysis, financial conditions |
| Portfolio Manager | FI portfolio review, scenario stress testing, cashflow projection |
| Equity Research Analyst | Consensus estimates, fundamental analysis, valuation, price performance |

### What Problems This Plugin Solves

**For Fixed Income Traders:** You currently toggle between multiple screens to price a bond, check its Z-spread against the curve, compare it to the credit curve, and run rate shock scenarios. That process takes 15-20 minutes per bond and requires manual assembly of data from different systems. The `/analyze-bond-rv` command does all of that in a single request, delivering a spread decomposition (G-spread, credit curve spread, residual) with scenario P&L in under a minute. The `/analyze-bond-basis` command identifies the cheapest-to-deliver, computes gross and net basis, calculates the implied repo rate, and compares it to market repo -- the entire basis trade assessment that typically requires a dedicated spreadsheet.

**For Rates Strategists:** Building a swap curve, overlaying the government curve for swap spread analysis, pulling inflation breakevens for real rate decomposition, and computing curve metrics (2s10s slope, 5s30s, butterfly) is a multi-step process across several systems. The `/analyze-swap-curve` command builds the entire analysis in one pass: swap rates at standard tenors, government yield overlay, swap spreads, inflation breakeven decomposition, curve shape classification, and DV01-neutral trade recommendations for steepeners, flatteners, and butterflies.

**For FX Traders:** Evaluating a carry trade means pulling the spot rate, pricing forwards at multiple tenors to find the carry sweet spot, overlaying the vol surface for risk assessment, computing the carry-to-vol ratio, and checking where spot sits in its historical range. The `/analyze-fx-carry` command chains all six steps together and delivers the carry profile across tenors with vol-adjusted risk metrics and a clear attractive/moderate/unattractive assessment.

**For Options Traders:** Analyzing a volatility surface requires pulling the surface (different tools for equity vs FX), identifying specific strikes and expiries, pricing options for Greeks, then computing realized vol from historical data to compare against implied. The `/analyze-option-vol` command handles all of it -- surface generation, template discovery, option pricing with full Greeks (delta, gamma, vega, theta, rho), realized vol computation across 20-day, 60-day, and 90-day windows, and an implied-vs-realized assessment with strategy recommendations.

**For Portfolio Managers:** A comprehensive FI portfolio review requires pricing every holding, aggregating to portfolio-level duration and DV01, enriching with reference data for composition analysis, projecting cashflows, and stress testing under parallel rate shifts. The `/review-fi-portfolio` command prices all bonds in batch, computes market-value weighted portfolio metrics, builds sector/rating/maturity breakdowns, generates a quarterly cashflow waterfall, and runs a full scenario grid from -200bp to +200bp with top risk contributor identification.

**For Macro Analysts:** Assembling a macro-rates dashboard means querying GDP, CPI, unemployment, and PMI from economic databases, pulling the yield curve with slope calculations, computing inflation breakevens for real rate analysis, and pricing swaps for swap spread context. The `/macro-rates` command pulls all indicators, constructs the yield curve with 2s10s and 3M-10Y slopes, decomposes real rates, computes swap spreads, and delivers an overall assessment of cycle position, policy outlook, and financial conditions.

### Installation

Install the LSEG plugin via the Claude Code CLI:

```
claude plugins add LSEG
```

**Requirements:**
- Access to the LSEG MCP Server with valid credentials
- LSEG data entitlements for the relevant product offerings (bond pricing, FX, curves, options, quantitative analytics, YieldBook)

After installation, the plugin connects to the LFA MCP Server automatically. No additional MCP configuration is required -- the server URL is pre-configured in the plugin's `.mcp.json` file.

### Your First Walkthrough: Analyzing a Bond

Let us walk through a complete scenario to see the plugin in action. Suppose you are a fixed income trader and you want to assess whether the current 10-year US Treasury is rich or cheap relative to the curve.

**Step 1.** Type the command:

```
/analyze-bond-rv US912810TM35
```

**Step 2.** The plugin prices the bond using `bond_price`, returning:

```
Bond: US Treasury 4.250% 02/15/2034
Clean Price:    99.125
Dirty Price:    100.847
YTM:            4.342%
Mod. Duration:  8.12
Convexity:      74.8
DV01:           $0.0812 per $100
Z-Spread:       2.1bp
```

**Step 3.** It pulls the US government yield curve via `interest_rate_curve` and interpolates at the bond's maturity to compute the G-spread:

```
10Y Govt Yield:  4.325%
Bond YTM:        4.342%
G-Spread:        +1.7bp
```

**Step 4.** It retrieves the US sovereign credit curve via `credit_curve` and decomposes the spread:

```
Spread Decomposition:
  G-Spread (total):        +1.7bp   (100%)
  Credit curve spread:     +0.0bp   (0% — sovereign)
  Residual:                +1.7bp   (100% — liquidity/technicals)
```

**Step 5.** It runs scenario analysis via `yieldbook_scenario` with parallel rate shifts:

```
Scenario P&L (per $100 notional):
  -100bp:  +$7.89
  -50bp:   +$3.91
  Base:     --
  +50bp:   -$3.84
  +100bp:  -$7.62
```

**Step 6.** The plugin synthesizes its assessment:

> **Assessment: Fair value.** The 10-year Treasury's G-spread of +1.7bp is within the normal range for on-the-run liquidity premium. The residual spread is entirely attributable to technicals -- no credit component for a sovereign issuer. The bond offers symmetric scenario P&L with mild positive convexity (+$0.27 asymmetry per 100bp move). No strong rich/cheap signal at current levels.

This entire analysis -- which would typically require five separate system queries and manual assembly -- completes in a single command interaction.

---

## Part II: Commands Reference

The LSEG plugin provides eight slash commands. Each command is backed by a corresponding skill (see Part III) that provides deep domain knowledge. Commands are invoked with the `/` prefix.

### /analyze-bond-basis

**Purpose:** Analyze the bond futures basis with CTD identification, implied repo rate, and basis trade assessment.

**Usage:**
```
/analyze-bond-basis <bond future RIC>
```

**Arguments:**
- `bond future RIC` (required) -- The Reuters Instrument Code for the bond future contract. Examples: `FGBLc1` (Euro Bund), `TYc1` (US 10-Year Note), `FFIc1` (UK Long Gilt), `FGBMc1` (Euro Bobl), `FGBSc1` (Euro Schatz).
- Market data date (optional, defaults to today)

**What it does:**
1. Prices the bond future using `bond_future_price` -- extracts fair price, CTD bond, delivery basket with conversion factors, contract DV01
2. Prices the CTD bond separately using `bond_price` -- extracts clean/dirty price, yield, duration, DV01
3. Computes basis metrics: gross basis, carry, net basis (BNOC), implied repo rate
4. Pulls the yield curve via `interest_rate_curve` for repo rate comparison
5. Retrieves 3-month historical data for both the future and CTD bond to assess basis trend
6. Optionally pulls the sovereign credit curve for credit-driven basis distortions

**Realistic output:**

```
BASIS TRADE ASSESSMENT: Long Basis — Futures Cheap

Future Summary:
  Contract:          FGBLc1 (Euro Bund Future, Jun 2026)
  Fair Price:        131.42
  CTD Bond:          DE0001102580 (DBR 2.300% 02/15/2033)
  Conversion Factor: 0.8247
  Contract DV01:     EUR 78.50

CTD Bond Analytics:
  Clean Price:       108.73
  Dirty Price:       109.95
  YTM:               2.682%
  Mod. Duration:     7.24
  DV01:              EUR 0.0787

Basis Calculation:
  Gross Basis:       17.2 ticks
  Carry:             12.8 ticks
  Net Basis:         4.4 ticks
  Implied Repo:      3.12%
  Market Repo (ECB): 3.65%
  Assessment:        CHEAP — Implied repo 53bp below market repo

Historical Basis Context:
  Current Net Basis:  4.4 ticks
  3M Average:         6.1 ticks
  6M Average:         7.3 ticks
  Percentile:         22nd (cheap end of range)
```

**When to use:** Before entering or exiting a basis trade. When the implied repo rate diverges significantly from market repo, there is a trading opportunity. A low implied repo (relative to market) means futures are cheap -- consider long basis (buy CTD, sell future). A high implied repo means futures are rich -- consider short basis.

---

### /analyze-swap-curve

**Purpose:** Analyze the swap curve with government and inflation overlays to identify curve trade opportunities.

**Usage:**
```
/analyze-swap-curve <currency> [index]
```

**Arguments:**
- `currency` (required) -- ISO currency code: EUR, USD, GBP, CHF, JPY
- `index` (optional) -- Reference rate index: ESTR, SOFR, SONIA, TONA. Defaults to the standard index for the currency.
- Valuation date (optional, defaults to today)

**What it does:**
1. Discovers available swap templates via `ir_swap` in list mode
2. Builds the swap curve by pricing at standard tenors (2Y, 5Y, 7Y, 10Y, 20Y, 30Y)
3. Overlays the government curve via `interest_rate_curve` and computes swap spreads
4. Pulls inflation breakevens via `inflation_curve` for real rate decomposition
5. Computes curve metrics: 2s10s slope, 5s30s slope, 2s5s10s butterfly
6. Synthesizes trade recommendations with DV01-neutral sizing

**Realistic output:**

```
CURVE SHAPE: Normal, moderately steep. 2s10s at +87bp.

Swap Curve Table:
| Tenor | Swap Rate | Govt Yield | Swap Spread | DV01    | Inflation BE | Real Rate |
|-------|-----------|------------|-------------|---------|--------------|-----------|
| 2Y    | 3.42%     | 3.18%      | +24bp       | $194    | 2.31%        | +1.11%    |
| 5Y    | 3.68%     | 3.45%      | +23bp       | $472    | 2.28%        | +1.40%    |
| 7Y    | 3.82%     | 3.58%      | +24bp       | $647    | 2.26%        | +1.56%    |
| 10Y   | 4.29%     | 4.05%      | +24bp       | $887    | 2.24%        | +2.05%    |
| 20Y   | 4.51%     | 4.28%      | +23bp       | $1,542  | 2.22%        | +2.29%    |
| 30Y   | 4.38%     | 4.15%      | +23bp       | $2,014  | 2.20%        | +2.18%    |

Curve Metrics:
  2s10s slope:         +87bp
  5s30s slope:         +70bp
  2s5s10s butterfly:   +31bp
  Curve shape:         Normal — steeper at front end, mild inversion 20s-30s

Real Rate Decomposition:
| Tenor | Nominal | Inflation BE | Real Rate | Signal       |
|-------|---------|--------------|-----------|--------------|
| 2Y    | 3.42%   | 2.31%        | +1.11%    | Restrictive  |
| 5Y    | 3.68%   | 2.28%        | +1.40%    | Restrictive  |
| 10Y   | 4.29%   | 2.24%        | +2.05%    | Restrictive  |

Trade Recommendation:
  Structure: 2s10s Steepener
  Receive 2Y at 3.42%, Pay 10Y at 4.29%
  DV01-neutral: $887K 2Y notional vs $194K 10Y notional (4.57:1 ratio)
  Carry (3M): +8bp (positive carry — short end rolls down faster)
  Thesis: Front-end pricing too much tightening; steepener benefits from
           rate cuts with limited backend sell-off risk.
```

---

### /analyze-fx-carry

**Purpose:** Evaluate FX carry trade opportunities with spot, forwards, vol surface, and historical context.

**Usage:**
```
/analyze-fx-carry <currency pair> [tenor]
```

**Arguments:**
- `currency pair` (required) -- ISO pair format: USDJPY, EURUSD, AUDUSD, NZDUSD, USDMXN, USDBRL
- `tenor` (optional) -- Target tenor for analysis. Default: 3M. Options: 1M, 3M, 6M, 1Y.

**What it does:**
1. Gets the spot rate via `fx_spot_price`
2. Prices the forward at the target tenor via `fx_forward_price`
3. Maps the full carry curve via `fx_forward_curve` across all standard tenors
4. Assesses volatility risk via `fx_vol_surface` -- ATM vol, risk reversals, butterflies
5. Computes carry-to-vol ratio (annualized carry / ATM implied vol)
6. Pulls 1-year historical spot data for trend and range context

**Realistic output:**

```
CARRY ASSESSMENT: Attractive — Carry-to-vol ratio of 0.72 at 3M

Spot & Forward:
  Spot (USDJPY mid): 154.35
  Bid-Ask Spread:    0.03 (liquid)
  3M Forward:        151.93
  3M Forward Points: -242 pips
  Annualized Carry:  +6.26%

Carry Profile by Tenor:
| Tenor | Fwd Points | Ann. Carry | ATM Vol | Carry/Vol |
|-------|------------|------------|---------|-----------|
| 1M    | -88        | +6.86%     | 9.8%    | 0.70      |
| 3M    | -242       | +6.26%     | 8.7%    | 0.72      |
| 6M    | -467       | +6.05%     | 8.4%    | 0.72      |
| 1Y    | -900       | +5.83%     | 8.1%    | 0.72      |

Vol Surface Snapshot:
| Tenor | ATM Vol | 25d Put | 25d Call | RR     | BF   |
|-------|---------|---------|----------|--------|------|
| 1M    | 9.8%    | 10.9%   | 9.2%     | -1.7%  | 0.5% |
| 3M    | 8.7%    | 9.6%    | 8.2%     | -1.4%  | 0.5% |
| 6M    | 8.4%    | 9.2%    | 7.9%     | -1.3%  | 0.4% |

Historical Context (1Y):
  52-Week Range:   140.25 — 158.80
  Current:         154.35 (76th percentile)
  Trend:           Upward (JPY weakening)
  Realized Vol:    9.2% (20-day), 8.5% (60-day)

Recommendation:
  Direction: Long USDJPY (earn carry)
  Tenor: 3M (best carry-to-vol ratio)
  Annualized Carry: +6.26%
  Key Risk: JPY strengthening event (BoJ intervention, risk-off)
  Skew Signal: Bearish — 25d risk reversal favors JPY puts (downside protection bid)
  Conviction: Medium — attractive carry but skew warns of tail risk
```

---

### /research-equity

**Purpose:** Generate a comprehensive equity research snapshot with consensus estimates, fundamentals, and price performance.

**Usage:**
```
/research-equity <ticker> [period]
```

**Arguments:**
- `ticker` (required) -- IBES ticker format: AAPL, MSFT, VOD, SHEL, HSBA
- `period` (optional) -- Forward period of interest. Default: next 2 fiscal years.

**What it does:**
1. Pulls IBES consensus estimates (EPS, Revenue, EBITDA, DPS) for FY1 and FY2
2. Retrieves 3-5 years of historical fundamentals (income statement, balance sheet)
3. Computes 1-year price performance, YTD return, 52-week range, beta
4. Pulls 3-month daily data for recent momentum assessment
5. Queries macroeconomic indicators for sector context
6. Synthesizes into a structured research note with valuation metrics

**Realistic output:**

```
INVESTMENT THESIS: Hold. SHEL trades at a discount to integrated
peers on forward P/E but faces headwinds from declining oil prices
and energy transition uncertainty. Strong FCF generation supports
the dividend.

Consensus Estimates (IBES):
| Metric        | FY1 (2026E)  | FY2 (2027E)  | # Analysts | Dispersion |
|---------------|--------------|--------------|------------|------------|
| EPS           | $3.85        | $4.12        | 28         | 12.4%      |
| Revenue ($B)  | $298.5       | $312.8       | 24         | 8.7%       |
| EBITDA ($B)   | $52.3        | $56.1        | 22         | 10.2%      |
| DPS           | $1.38        | $1.44        | 20         | 5.1%       |

Financials Summary:
| Metric            | FY2023  | FY2024  | FY2025  | Trend  |
|-------------------|---------|---------|---------|--------|
| Revenue ($B)      | $316.6  | $281.4  | $289.2  | Mixed  |
| Gross Margin      | 12.4%   | 11.8%   | 12.1%   | Stable |
| Operating Margin  | 8.2%    | 7.1%    | 7.8%    | Stable |
| ROE               | 18.3%   | 14.2%   | 15.6%   | Stable |
| Net Debt/EBITDA   | 0.8x    | 0.9x    | 0.8x    | Low    |

Valuation:
| Metric       | Current | Context                      |
|--------------|---------|------------------------------|
| Forward P/E  | 8.1x    | vs sector 9.4x (14% discount) |
| EV/EBITDA    | 4.2x    | vs sector 4.8x               |
| Div. Yield   | 4.4%    | Covered 2.8x by FCF          |

Price Performance:
  Current: $31.25
  52-Week Range: $27.40 — $36.80
  YTD Return: -5.2%
  1Y Return: +2.8%
  Beta: 0.92
```

---

### /review-fi-portfolio

**Purpose:** Review a fixed income portfolio with pricing, reference data, cashflows, and scenario analysis.

**Usage:**
```
/review-fi-portfolio <ISIN1,ISIN2,...> [scenario]
```

**Arguments:**
- Bond identifiers (required) -- Comma-separated ISINs, CUSIPs, or RICs
- Position sizes/weights (optional -- if not provided, assumes equal weight)
- Specific scenario (optional -- e.g., "+100bp". Defaults to standard grid: -200bp to +200bp)

**What it does:**
1. Batch-prices all bonds via `bond_price`
2. Aggregates portfolio-level weighted yield, duration, DV01, convexity
3. Enriches with reference data via `yieldbook_bond_reference` (sector, rating, maturity, issuer)
4. Projects cashflows via `yieldbook_cashflow` and builds quarterly waterfall
5. Runs scenario analysis via `yieldbook_scenario` across the standard shock grid
6. Pulls the yield curve for spread-to-curve context

**Realistic output:**

```
PORTFOLIO SUMMARY:
| Metric           | Portfolio | Benchmark (Agg) | Active    |
|------------------|-----------|------------------|-----------|
| Market Value     | $48.2M    | --               | --        |
| Yield (YTW)      | 5.12%     | 4.85%            | +27bp     |
| Mod. Duration    | 6.34      | 6.15             | +0.19     |
| DV01 ($)         | $30,558   | --               | --        |
| Avg Rating       | A-        | A                | Slight UW |
| Convexity        | 52.1      | 48.7             | +3.4      |

Composition:
  By Sector:   Govt 35% | Corp IG 40% | Agency MBS 15% | ABS 10%
  By Rating:   AAA 30% | AA 15% | A 30% | BBB 25%
  By Maturity:  0-3Y 20% | 3-7Y 35% | 7-10Y 30% | 10Y+ 15%

Cashflow Waterfall (next 4 quarters):
| Period  | Coupon Income | Principal | Total Cash |
|---------|---------------|-----------|------------|
| Q2 2026 | $612,400      | $2.1M     | $2.71M     |
| Q3 2026 | $598,200      | $0        | $598,200   |
| Q4 2026 | $612,400      | $5.3M     | $5.91M     |
| Q1 2027 | $598,200      | $0        | $598,200   |
Note: Concentration in Q4 2026 — $5.3M principal from maturing 2Y notes.

Scenario P&L:
| Scenario | Portfolio P&L | P&L (%) | Top Contributor      | Bottom Contributor   |
|----------|---------------|---------|----------------------|----------------------|
| -200bp   | +$5,824,000   | +12.1%  | UST 4.5% 2034 (+3.2M)| FHLMC 5.0% (+0.4M) |
| -100bp   | +$2,987,000   | +6.2%   | UST 4.5% 2034 (+1.6M)| ABS 5.25% 2028     |
| Base     | --            | --      | --                   | --                   |
| +100bp   | -$2,891,000   | -6.0%   | ABS 5.25% 2028 (-0.2M)| UST 4.5% 2034 (-1.5M)|
| +200bp   | -$5,628,000   | -11.7%  | ABS 5.25% 2028 (-0.3M)| UST 4.5% 2034 (-2.9M)|
```

---

### /analyze-bond-rv

**Purpose:** Analyze a bond's relative value vs yield curves and credit spreads with scenario stress testing.

**Usage:**
```
/analyze-bond-rv <ISIN, RIC, or CUSIP> [vs benchmark]
```

**Arguments:**
- Bond identifier (required) -- ISIN, RIC, or CUSIP
- Benchmark bond (optional) -- For side-by-side comparison
- Valuation date (optional)

**What it does:**
1. Prices the bond (and benchmark if provided) via `bond_price`
2. Pulls the risk-free yield curve via `interest_rate_curve` to compute G-spread
3. Pulls the credit curve via `credit_curve` for spread decomposition
4. Runs scenario analysis via `yieldbook_scenario` with parallel rate shifts
5. Optionally retrieves historical pricing for spread context

**Realistic output:**

```
ASSESSMENT: Cheap — Residual spread of +18bp suggests liquidity discount
in an otherwise fairly-valued credit.

Bond Summary:
  Identifier:     XS2345678901 (Volkswagen 4.125% 11/15/2029)
  Clean Price:     98.42
  Dirty Price:     99.85
  YTM:             4.425%
  Mod. Duration:   4.87
  DV01:            $0.0487
  Z-Spread:        +62bp

Spread Decomposition:
| Component                           | Spread (bp) | % of Total |
|-------------------------------------|-------------|------------|
| G-Spread (total over govt)          | +72         | 100%       |
| Credit curve spread (Corp BBB, DE)  | +54         | 75%        |
| Residual (liquidity + technicals)   | +18         | 25%        |

Scenario P&L (per $100 notional):
| Scenario | Price Change | P&L         |
|----------|-------------|-------------|
| -100bp   | +$4.72      | +$4.72      |
| -50bp    | +$2.38      | +$2.38      |
| Base     | --          | --          |
| +50bp    | -$2.35      | -$2.35      |
| +100bp   | -$4.67      | -$4.67      |

Recommendation: Overweight. The 18bp residual spread is attractive for a
liquid, benchmark-eligible BBB-rated issuer. A 10bp tightening in residual
spread would generate approximately 49bp of price return on a duration-
weighted basis. Consider entry at current levels with a target of Z+52bp.
```

---

### /analyze-option-vol

**Purpose:** Analyze option volatility with vol surface, Greeks, and implied vs realized vol comparison.

**Usage:**
```
/analyze-option-vol <underlying> [strike] [expiry]
```

**Arguments:**
- `underlying` (required) -- Format depends on asset type:
  - Equities/indices: RIC format (e.g., `VOD.L@RIC`, `.SPX@RIC`)
  - Futures: RICROOT format (e.g., `ES@RICROOT`, `CL@RICROOT`)
  - FX: ISO pair (e.g., `EURUSD`, `USDJPY`)
- `strike` (optional) -- Defaults to ATM
- `expiry` (optional) -- Defaults to 3M
- `Call or Put` (optional) -- Defaults to both

**What it does:**
1. Generates the vol surface via `equity_vol_surface` or `fx_vol_surface`
2. Discovers available option templates via `option_template_list`
3. Prices specific options with full Greeks via `option_value`
4. Computes realized vol from historical data over 20-day, 60-day, 90-day windows
5. Compares implied to realized vol and assesses vol premium

**Realistic output:**

```
KEY FINDING: Implied vol is RICH vs realized — 1M ATM implied at
18.4% vs 20-day realized at 14.2%. Vol premium of +4.2 points.

Vol Surface (.SPX):
| Tenor | ATM Vol | 25d RR  | 25d BF |
|-------|---------|---------|--------|
| 1W    | 15.8%   | -3.2%   | 0.8%   |
| 1M    | 18.4%   | -4.1%   | 1.2%   |
| 3M    | 19.2%   | -4.8%   | 1.5%   |
| 6M    | 20.1%   | -5.2%   | 1.7%   |
| 1Y    | 21.3%   | -5.5%   | 1.8%   |

Surface shape: Contango (upward-sloping term structure). Put skew
pronounced — 25d puts trade 4-5 vol points above 25d calls.

Greeks (3M ATM, Strike 5250):
| Greek      | Call    | Put     |
|------------|---------|---------|
| Premium    | $142.50 | $138.80 |
| Delta      | +0.52   | -0.48   |
| Gamma      | 0.0021  | 0.0021  |
| Vega       | $10.85  | $10.85  |
| Theta      | -$2.35  | -$2.12  |
| Implied Vol| 19.2%   | 19.2%   |

Implied vs Realized Comparison:
| Window | Realized Vol | Implied (tenor) | Premium | Signal |
|--------|-------------|-----------------|---------|--------|
| 20-day | 14.2%       | 18.4% (1M)      | +4.2    | Rich   |
| 60-day | 15.8%       | 19.2% (3M)      | +3.4    | Rich   |
| 90-day | 16.1%       | 20.1% (6M)      | +4.0    | Rich   |

Assessment: Vol regime is NORMAL but implied is RICH vs realized across
all tenors. The 4+ point premium on 1M vol suggests the market is pricing
event risk that has not materialized in recent realized moves.

Strategy: Sell vol via short straddle at 5250 (collect $281.30 per contract).
Breakeven range: 4969 — 5531 (5.3% either side). Manage gamma risk via
delta-hedging above +/-0.30 delta. Alternatively, sell 1M ATM and buy 3M
ATM for a calendar spread (harvest the steep front-end contango).
```

---

### /macro-rates

**Purpose:** Build a macro and rates dashboard with economic indicators, yield curves, inflation, and swap spreads.

**Usage:**
```
/macro-rates <country> [timeframe]
```

**Arguments:**
- `country` (required) -- Country code: US, DE, GB, JP, CH
- `timeframe` (optional) -- Historical series length. Default: 3Y.

**What it does:**
1. Queries key macro indicators via `qa_macroeconomic` (GDP, CPI, unemployment, PMI, policy rate)
2. Constructs the government yield curve via `interest_rate_curve`
3. Pulls inflation breakevens via `inflation_curve` for real rate decomposition
4. Prices swaps via `ir_swap` at 2Y, 5Y, 10Y for swap spread context
5. Retrieves historical benchmark yield data for trend assessment
6. Synthesizes cycle position, curve signals, real rate regime, and financial conditions

**Realistic output:**

```
OVERALL ASSESSMENT: Late-cycle with restrictive policy. The US economy
continues to expand but momentum is decelerating. Real rates are firmly
restrictive across the curve, suggesting policy is biting. The inverted
3M-10Y spread signals recession risk within 12-18 months, though the
positively-sloped 2s10s suggests the market expects eventual easing.

Macro Summary:
| Indicator              | Current | Prior | Direction | Signal        |
|------------------------|---------|-------|-----------|---------------|
| GDP Growth (QoQ ann.)  | 2.1%    | 2.8%  | Slowing   | Expansion     |
| Core PCE (YoY)         | 2.8%    | 2.9%  | Declining | Above target  |
| Unemployment           | 4.1%    | 4.0%  | Rising    | Balanced      |
| ISM Manufacturing      | 49.2    | 48.7  | Improving | Contraction   |
| Fed Funds Rate         | 4.50%   | 4.50% | Unchanged | Restrictive   |

Yield Curve (US Government):
| Tenor | Yield  |
|-------|--------|
| 3M    | 4.42%  |
| 2Y    | 4.18%  |
| 5Y    | 4.25%  |
| 10Y   | 4.38%  |
| 30Y   | 4.52%  |

  2s10s slope:   +20bp (mildly positive)
  3M-10Y slope:  -4bp (inverted)
  Curve shape:   Humped — 3M above 2Y, then re-steepens

Real Rate Decomposition:
| Tenor | Nominal | Breakeven | Real Rate | Signal       |
|-------|---------|-----------|-----------|--------------|
| 5Y    | 4.25%   | 2.35%     | +1.90%    | Restrictive  |
| 10Y   | 4.38%   | 2.28%     | +2.10%    | Restrictive  |
| 30Y   | 4.52%   | 2.22%     | +2.30%    | Restrictive  |

Swap Spread Table:
| Tenor | Swap Rate | Govt Yield | Swap Spread | Signal  |
|-------|-----------|------------|-------------|---------|
| 2Y    | 4.22%     | 4.18%      | +4bp        | Normal  |
| 5Y    | 4.30%     | 4.25%      | +5bp        | Normal  |
| 10Y   | 4.45%     | 4.38%      | +7bp        | Normal  |
```

---

## Part III: Skills Deep Dive

Each command is backed by a corresponding skill that provides deep domain knowledge. Skills load automatically when their trigger conditions match -- you do not invoke them directly. They guide Claude's analysis methodology, tool chaining logic, and output formatting. This section explains the domain expertise embedded in each skill and walks through realistic scenarios.

### 3.1 Bond Futures Basis

**Skill name:** `bond-futures-basis`

**Domain expertise:** This skill understands that the basis sits at the intersection of cash bond pricing, repo markets, and delivery mechanics. It knows that the net basis represents embedded delivery option value, that the implied repo rate should be compared to market repo to assess whether futures are rich or cheap, and that CTD switches driven by yield curve moves create basis volatility.

**Scenario: Monitoring Bund Basis Ahead of ECB Decision**

Katrin, a fixed income trader on the Euro govvie desk, wants to assess the Bund basis ahead of an ECB meeting where a 25bp cut is expected.

She types `/analyze-bond-basis FGBLc1`.

The skill chains `bond_future_price` to identify the CTD (DBR 2.300% 02/15/2033 with conversion factor 0.8247), then `bond_price` for the CTD analytics (clean price 108.73, YTM 2.682%, duration 7.24). It computes gross basis at 17.2 ticks, carry at 12.8 ticks, and net basis at 4.4 ticks. The implied repo comes out at 3.12% versus ECB deposit facility rate of 3.65%.

The skill's historical overlay shows net basis at the 22nd percentile of its 3-month range, confirming futures are on the cheap side.

**Edge cases the skill handles:**
1. **CTD switch risk** -- When yields are near a CTD switch point, the skill flags that the current CTD may change with a rate move and notes which bond would become CTD under the scenario shifts.
2. **Roll period dynamics** -- During quarterly roll periods, the skill adjusts for open interest migration and roll-adjusted basis calculations.
3. **Negative basis** -- In stressed markets where the basis turns negative (futures trading above fair value), the skill recognizes this as a dislocation signal and adjusts its assessment accordingly.
4. **Cross-market comparison** -- When analyzing basis in one market (e.g., Bund), the skill can contextualize by noting basis levels in related markets (e.g., Treasury, Gilt).

---

### 3.2 Swap Curve Strategy

**Skill name:** `swap-curve-strategy`

**Domain expertise:** This skill understands swap curve construction, the relationship between swap rates and government yields, inflation breakeven decomposition, and curve trade mechanics. It knows that the swap curve prices the market's expectation of future short-term rates plus credit and funding components, and that DV01-neutral sizing is essential for curve trades.

**Scenario: Identifying a Butterfly Trade in EUR Swaps**

Marcus, a rates strategist, wants to assess the EUR swap curve for curve trade opportunities after surprisingly weak PMI data.

He types `/analyze-swap-curve EUR ESTR`.

The skill discovers available ESTR swap templates, then prices the curve at 2Y, 5Y, 7Y, 10Y, 20Y, and 30Y. It overlays the German government curve and computes swap spreads (23-24bp across the curve -- tight and stable). Inflation breakevens from the EUR inflation curve decompose each tenor into real and nominal components.

The key finding: the 2s5s10s butterfly is at +31bp, elevated relative to its 6-month average of +22bp. The 5Y point is rich relative to the wings. The skill recommends a butterfly trade: pay 5Y, receive 2Y and 10Y in DV01-neutral ratios. Estimated 3-month carry is +4bp with a target of 22bp (mean reversion) and stop at 38bp.

**Edge cases the skill handles:**
1. **Cross-currency comparison** -- When analyzing one currency's swap curve, the skill can compare slope metrics across currencies (e.g., USD 2s10s vs EUR 2s10s) to identify relative value.
2. **Index transition** -- The skill handles the post-LIBOR environment correctly, referencing SOFR for USD, ESTR for EUR, SONIA for GBP, and TONA for JPY.
3. **Negative swap spreads** -- In markets where swap spreads are negative (e.g., long-end USD), the skill interprets this correctly as reflecting supply/demand dynamics rather than credit concerns.
4. **Flat or inverted curves** -- When the curve is flat or inverted, the skill adjusts its trade recommendations, noting that steepeners carry negatively in an inverted environment and sizing guidance changes.

---

### 3.3 FX Carry Trade

**Skill name:** `fx-carry-trade`

**Domain expertise:** This skill understands that a carry trade earns the interest rate differential but bears FX spot risk. The carry-to-vol ratio (annualized carry divided by ATM implied vol) is the key risk-adjusted metric. Carry trades are short-volatility by nature, so rising vol is the primary risk signal. The skill maps the full forward curve to find the optimal tenor and overlays the vol surface for risk assessment.

**Scenario: Evaluating EM Carry in USDMXN**

Raj, an FX trader on the G10/EM desk, is considering a short USDMXN carry position (long MXN) given Mexico's high policy rate.

He types `/analyze-fx-carry USDMXN 6M`.

The skill pulls the spot rate (17.42), prices the 6M forward (-1,285 pips, annualized carry of +7.35%), and maps the full carry curve from overnight to 1Y. The vol surface shows 6M ATM vol at 12.8% with a risk reversal of -2.1% (MXN puts are bid -- downside protection is expensive). The carry-to-vol ratio comes out at 0.57.

Historical spot context: USDMXN is at the 38th percentile of its 52-week range (14.85 to 18.95), suggesting MXN has room to appreciate further. However, 60-day realized vol at 14.2% exceeds 6M implied vol, warning that recent price action has been volatile.

The skill rates the carry as "Moderate" -- attractive absolute carry but the carry-to-vol ratio is below 0.65, and the negative risk reversal signals the market is pricing peso weakness risk.

**Edge cases the skill handles:**
1. **Carry inversion** -- When forward points are positive (investment currency has higher rates than funding currency), the skill correctly identifies negative carry and warns against the position.
2. **Carry-to-vol threshold interpretation** -- The skill applies thresholds: above 0.65 is attractive, 0.40-0.65 is moderate, below 0.40 is unattractive. It adjusts thresholds for EM pairs where higher absolute carry offsets higher vol.
3. **Central bank event risk** -- When a central bank meeting is imminent for either currency, the skill flags event risk and notes that short-dated implied vol may be elevated relative to the carry tenor.
4. **Pegged or managed currencies** -- For pairs with managed exchange rates (e.g., USDCNH), the skill notes the peg/band dynamics and adjusts its vol interpretation.
5. **Negative interest rate environments** -- The skill handles negative rate differentials correctly and identifies pairs where the traditional carry direction has reversed.

---

### 3.4 Equity Research

**Skill name:** `equity-research`

**Domain expertise:** This skill understands that every piece of data must connect to an investment thesis. It pulls consensus estimates to understand market expectations, fundamentals to assess business quality, price history for performance context, and macro data for the backdrop. The key question is always: where might consensus be wrong?

**Scenario: Building a Research Snapshot for HSBC Before Earnings**

Priya, an equity research analyst covering European banks, needs a quick research snapshot on HSBC ahead of the earnings call.

She types `/research-equity HSBA`.

The skill pulls IBES consensus estimates for FY1 and FY2 -- EPS, Revenue, EBITDA, DPS -- and notes the analyst count (32) and dispersion (8.4% on EPS, indicating moderate disagreement). It retrieves 3 years of historicals showing revenue growth of +12% in the latest year, a return on equity of 14.8%, and a CET1 ratio of 14.7%. Price performance shows HSBA at GBp 745, up 18% YTD, trading at 8.2x forward P/E versus the European bank sector average of 7.5x.

Macro context: UK GDP at +1.4%, Bank of England rate at 4.25% with markets pricing two more cuts. Net interest margins should compress modestly but remain supportive.

The skill synthesizes: HSBA trades at a modest premium to European bank peers, justified by higher ROE and Asia-Pacific revenue diversification. Consensus expects +6% EPS growth -- the bull case is faster-than-expected NII recovery in Asia, the bear case is a sharper UK consumer downturn.

**Edge cases the skill handles:**
1. **Pre-revenue or loss-making companies** -- When EPS is negative, the skill switches to revenue multiples and flags that P/E is not meaningful.
2. **Currency mismatch** -- When a company reports in one currency but trades in another (e.g., HSBA in GBP but reports in USD), the skill notes the FX exposure.
3. **Consensus revision trends** -- The skill tracks whether estimates are being revised up or down and flags significant estimate changes.

---

### 3.5 Fixed Income Portfolio

**Skill name:** `fixed-income-portfolio`

**Domain expertise:** This skill always computes portfolio-level metrics as market-value weighted averages (yield, duration, convexity). It prices all bonds first, enriches with reference data for composition analysis, projects cashflows for reinvestment risk, and runs scenarios for stress testing. Everything is framed relative to a benchmark when available.

**Scenario: Quarterly Portfolio Review for an Insurance Book**

David, a portfolio manager at an insurance company, needs to review his $250M fixed income portfolio for the quarterly investment committee.

He types `/review-fi-portfolio US912810TM35,US912828YV68,US037833DX59,XS2345678901,US3138WMAE14` and provides position weights.

The skill batch-prices all five bonds, computing per-bond yield (ranging from 3.82% to 5.14%), duration (3.2 to 9.8 years), and DV01. It aggregates to portfolio level: weighted yield of 4.67%, weighted duration of 6.34, total DV01 of $158,400.

Reference data enrichment shows: 40% Treasuries, 30% corporate IG, 20% agency MBS, 10% supranational. Rating distribution: 60% AAA/AA, 30% A, 10% BBB. Maturity buckets: 20% short (0-3Y), 45% intermediate (3-7Y), 35% long (7Y+).

The cashflow waterfall flags a $12M principal concentration in Q4 2027 when two bonds mature simultaneously. The scenario grid shows the portfolio loses $9.8M (-3.9%) in a +100bp parallel shift, with the longest-duration Treasury contributing 45% of the loss.

**Edge cases the skill handles:**
1. **Mixed currency portfolios** -- When bonds are denominated in different currencies, the skill notes the FX exposure and flags that duration aggregation requires currency conversion.
2. **Callable bonds** -- For bonds with embedded options, the skill uses OAS and effective duration (from `fixed_income_risk_analytics`) rather than modified duration.
3. **Missing position weights** -- When weights are not provided, the skill assumes equal weighting and flags this assumption prominently.
4. **Benchmark comparison** -- When a benchmark is specified, the skill computes active positions (overweight/underweight) by sector, rating, and duration bucket.
5. **Large portfolios** -- The skill handles portfolios with many holdings by batching `bond_price` calls and presenting summary statistics rather than per-bond detail for portfolios exceeding 20 holdings.
6. **Illiquid or off-the-run bond pricing** -- For off-the-run Treasuries or thinly-traded corporates, the LFA MCP server may return stale or interpolated prices. The fixed-income-portfolio skill flags pricing staleness when bid-ask spreads exceed configurable thresholds or last-trade timestamps are more than 24 hours old. If stale prices are detected, the output notes which holdings are affected and recommends verifying those marks independently before using the portfolio-level metrics for risk reporting.

---

### 3.6 Bond Relative Value

**Skill name:** `bond-relative-value`

**Domain expertise:** This skill understands that relative value is about whether a bond's spread adequately compensates for its risks relative to comparable instruments. It always decomposes total spread into risk-free, credit, and residual components. The residual -- what remains after rates and credit -- reveals true richness or cheapness.

**Scenario: Assessing a New Issue vs Secondary Market Comparable**

Sophie, a credit trader, is evaluating a new 7-year BMW bond issue against an existing 6.5-year BMW bond trading in the secondary market.

She types `/analyze-bond-rv XS2789012345 vs XS2456789012`.

The skill prices both bonds: the new issue at Z+82bp (duration 5.65) and the secondary issue at Z+78bp (duration 5.42). It pulls the EUR government curve and the EUR Corporate A-rated credit curve.

Spread decomposition for the new issue:
- G-spread: +92bp
- Credit curve (Corp A, DE): +68bp
- Residual: +24bp (new issue premium + liquidity)

For the secondary issue:
- G-spread: +87bp
- Credit curve (Corp A, DE): +68bp
- Residual: +19bp

The 5bp residual spread differential represents the new issue premium. The skill assesses the new issue as "Marginally Cheap" -- the 5bp premium is slightly above the typical 3bp new issue concession for A-rated auto issuers, suggesting mild value.

Scenario analysis confirms both bonds have similar convexity profiles, with the new issue performing marginally better in a -100bp scenario due to its slightly higher duration.

**Edge cases the skill handles:**
1. **Cross-currency relative value** -- When comparing bonds in different currencies, the skill adjusts for the cross-currency basis swap and flags the FX-hedged yield differential.
2. **Distressed credits** -- When spreads exceed 500bp, the skill switches from spread analysis to price/recovery analysis, which is more relevant for distressed bonds.
3. **Government bonds** -- For sovereign issuers, the credit curve component is zero, and the residual reflects pure liquidity and technical factors (on-the-run vs off-the-run premium).

---

### 3.7 Macro Rates Monitor

**Skill name:** `macro-rates-monitor`

**Domain expertise:** This skill synthesizes multiple indicators into a narrative. It always assesses: (1) where we are in the economic cycle (GDP, employment, PMI), (2) what the central bank is doing (policy rate, curve shape), (3) what the bond market signals (curve slope, real rates), and (4) whether financial conditions are tightening or easing (swap spreads, real rates).

**Scenario: Pre-FOMC Macro Dashboard**

Alex, a macro analyst at a hedge fund, wants to build a US macro-rates dashboard before the next FOMC meeting.

He types `/macro-rates US`.

The skill queries `qa_macroeconomic` using wildcard patterns (US*GDP*, US*PCE*, US*UNEMP*, US*ISM*) to discover and retrieve the latest GDP (2.1% QoQ annualized), Core PCE (2.8% YoY), unemployment (4.1%), and ISM Manufacturing (49.2). It constructs the full Treasury curve, computing the 2s10s slope (+20bp, mildly positive), the 3M-10Y slope (-4bp, inverted), and classifying the curve as "humped."

Inflation breakevens show 5Y at 2.35% and 10Y at 2.28%, decomposing real rates at +1.90% and +2.10% respectively -- both firmly restrictive (above the Fed's estimated neutral real rate of ~0.5-1.0%).

Swap spreads at 2Y (+4bp), 5Y (+5bp), and 10Y (+7bp) are all in the normal range, indicating no systemic funding stress.

The skill's overall assessment: "Late-cycle with restrictive policy. Growth is decelerating but still positive. Inflation is trending lower but remains above the 2% target. The inverted 3M-10Y spread signals recession risk within 12-18 months. Real rates are restrictive across the entire curve -- policy is biting. Expect the Fed to hold at the upcoming meeting with dovish guidance if the data continues to soften."

**Edge cases the skill handles:**
1. **Multi-country comparison** -- The skill can be called sequentially for different countries (e.g., US, then DE, then GB) and the user can ask for a cross-country comparison summary.
2. **Data gaps** -- When a macroeconomic mnemonic returns no data, the skill notes the missing indicator and uses alternative proxies where available.
3. **Unconventional policy environments** -- In negative rate environments (e.g., Japan), the skill correctly interprets the policy stance and adjusts its curve shape analysis.
4. **Stagflation signals** -- When GDP is contracting while inflation is rising, the skill explicitly flags the stagflation risk and notes the conflicting signals for policy.

---

### 3.8 Option Volatility Analysis

**Skill name:** `option-vol-analysis`

**Domain expertise:** This skill starts from the vol surface -- it encodes the market's view of future uncertainty across strikes and expiries. Individual option prices are derived from this surface. The vol premium (implied minus realized) is the key metric for assessing whether options are cheap or expensive. The skill understands FX vol surfaces are quoted in delta space while equity surfaces use strike/moneyness.

**Scenario: Evaluating S&P 500 Put Skew Before Earnings Season**

Yuki, an equity derivatives trader, wants to assess whether S&P 500 put protection is expensive ahead of a busy earnings season.

She types `/analyze-option-vol .SPX@RIC`.

The skill calls `equity_vol_surface` for the S&P 500 index. The ATM vol term structure shows contango (1M at 18.4%, 3M at 19.2%, 6M at 20.1%, 1Y at 21.3%), which is normal for equities -- longer expiries carry a term premium. The 25-delta risk reversal is -4.1% at 1M and -4.8% at 3M, confirming significant put skew.

It discovers available option templates via `option_template_list`, then prices the 3M ATM 5250 straddle via `option_value`: call premium $142.50 (delta +0.52), put premium $138.80 (delta -0.48). Total straddle cost: $281.30.

Historical data from `tscc_historical_pricing_summaries` gives 20-day realized vol at 14.2%, 60-day at 15.8%, 90-day at 16.1%. Comparing to matching implied tenors:

- 1M implied (18.4%) vs 20-day realized (14.2%) = +4.2 vol point premium
- 3M implied (19.2%) vs 60-day realized (15.8%) = +3.4 vol point premium
- 6M implied (20.1%) vs 90-day realized (16.1%) = +4.0 vol point premium

The skill assesses: implied vol is rich across all tenors. The 4+ point premium on the front end reflects earnings season event risk pricing. The steep put skew (-4.1% risk reversal at 1M) means put protection is expensive even relative to elevated ATM levels.

**Strategy recommendation:** Sell the 1M 25-delta put spread (sell 25-delta put, buy 10-delta put) to harvest the rich skew while capping tail risk. Alternatively, sell the 1M ATM straddle and buy the 3M ATM straddle as a calendar spread to harvest the contango premium.

**Edge cases the skill handles:**
1. **FX vs equity surfaces** -- The skill automatically selects `fx_vol_surface` for currency pairs and `equity_vol_surface` for equities/indices, and interprets the surface conventions correctly (delta-space for FX, strike-space for equity).
2. **SABR model parameters** -- For FX vol surfaces generated with the SABR model, the skill can discuss alpha, rho, and nu parameters and what they mean for surface dynamics.
3. **Vol regime classification** -- The skill classifies the vol environment as low (VIX-equivalent below 15), normal (15-20), elevated (20-30), or crisis (above 30) and adjusts strategy recommendations accordingly.
4. **Earnings event vol** -- When a specific earnings date is within the option expiry, the skill estimates the implied move and compares to historical earnings moves.
5. **Volatility term structure inversion** -- When short-dated vol exceeds long-dated vol (backwardation), the skill flags this as a stress signal and recommends front-end vol selling only with strict risk limits.

---

## Part IV: Connectors and MCP Servers

### Architecture

The LSEG plugin connects to a single MCP server -- the **LFA MCP Server** -- which provides all financial data and analytics tools. Unlike plugins that use the `~~category` placeholder system to connect to multiple third-party tools, the LSEG plugin has a direct, pre-configured connection to LSEG's own infrastructure.

**MCP Server Configuration:**

```json
{
  "mcpServers": {
    "lseg": {
      "type": "http",
      "url": "https://api.analytics.lseg.com/lfa/mcp/server-cl"
    }
  }
}
```

This is an HTTP-based MCP server. The connection is pre-configured in the plugin's `.mcp.json` file and activates automatically upon plugin installation. No manual server configuration is required.

### Authentication and Entitlements

Access to the LFA MCP Server requires:
- **Valid LSEG credentials** -- Your organization must have an active LSEG Workspace subscription
- **Data entitlements** -- You need entitlements for the specific product offerings you want to use (bond pricing, FX, curves, options, quantitative analytics, YieldBook)
- **API access** -- The LSEG MCP Server must be enabled for your account

Authentication is handled at the server level. When Claude Cowork makes tool calls to the LFA MCP Server, your credentials are validated against your entitlement profile. If you lack entitlements for a specific tool category (e.g., YieldBook for fixed income analytics), calls to those tools will return an authorization error. The plugin skill will note the missing data and work with whatever tools are available.

### Tool Categories and Coverage

The LFA MCP Server exposes tools organized into 11 categories spanning the major asset classes and data domains.

| Category | Tools | Description | Data Refresh |
|----------|-------|-------------|--------------|
| Bond Pricing | `bond_price`, `bond_future_price` | Price bonds and bond futures with full analytics | Real-time |
| FX Pricing | `fx_spot_price`, `fx_forward_price` | FX spot and forward rate pricing | Real-time |
| Interest Rate Curves | `interest_rate_curve`, `inflation_curve` | Government yield curves and inflation breakevens | Intraday |
| Credit Curves | `credit_curve` | Credit spread curves by issuer type | End-of-day |
| FX Curves | `fx_forward_curve` | FX forward point curves | Intraday |
| Options | `option_value`, `option_template_list` | Option valuation with full Greeks | Real-time |
| Swaps | `ir_swap` | Interest rate swap pricing | Intraday |
| Volatility Surfaces | `fx_vol_surface`, `equity_vol_surface` | FX and equity implied vol surfaces (SABR model) | Intraday |
| Quantitative Analytics | `qa_ibes_consensus`, `qa_company_fundamentals`, `qa_historical_equity_price`, `qa_macroeconomic` | Analyst estimates, fundamentals, prices, macro data | Mixed |
| Time Series | `tscc_historical_pricing_summaries` | Historical pricing summaries (interday/intraday) | End-of-day |
| Fixed Income Analytics | `yieldbook_bond_reference`, `yieldbook_cashflow`, `yieldbook_scenario`, `fixed_income_risk_analytics` | Bond reference data, cashflows, scenarios, OAS/duration | End-of-day |

### Complete Tool Reference

**Bond Domain:**
- **`bond_price`** -- Calculate bond pricing, valuation, and analytics. Accepts ISIN, RIC, CUSIP, or AssetId. Returns yield, duration, convexity, DV01, accrued interest. Supports what-if scenarios via price/yield overrides. Accepts comma-separated identifiers for batch pricing.
- **`bond_future_price`** -- Calculate bond future pricing and analytics. Returns fair value, cheapest-to-deliver identification, delivery basket, conversion factors, and contract DV01.

**FX Domain:**
- **`fx_spot_price`** -- FX spot rate pricing for ISO currency pairs. Returns mid/bid/ask rates.
- **`fx_forward_price`** -- FX forward rate pricing at specific tenors or dates. Returns forward points, outright rates, and carry.

**Curves Domain:**
- **`interest_rate_curve`** -- Government yield curves. Two-phase operation: first list available curves, then calculate curve points. Returns par/zero rates, discount factors, forward rates.
- **`credit_curve`** -- Credit spread curves. Search by country and issuer type (Corporate, Sovereign, Agency, etc.), then calculate spread term structure.
- **`inflation_curve`** -- Inflation breakeven curves. Search by country/currency, then calculate breakeven rates and real yields.
- **`fx_forward_curve`** -- FX forward point curves. List curves, then calculate forward points across all standard tenors.

**Swaps Domain:**
- **`ir_swap`** -- Interest rate swap pricing. Two-phase: list templates by currency/index, then price swaps at specified tenors. Returns par rates, DV01, NPV.

**Options Domain:**
- **`option_value`** -- Option valuation supporting vanilla, barrier, binary, and Asian options. Returns premium, full Greeks (delta, gamma, vega, theta, rho), and risk metrics.
- **`option_template_list`** -- List available option templates for pricing. Use to discover valid expiries and strikes before pricing.

**Volatility Domain:**
- **`fx_vol_surface`** -- FX volatility surface generation using SABR model. Returns vol surface across tenors and delta strikes.
- **`equity_vol_surface`** -- Equity implied volatility surface. Supports equities/indices via RIC and futures via RICROOT.

**Quantitative Analytics Domain:**
- **`qa_ibes_consensus`** -- IBES analyst consensus estimates (EPS, revenue, EBITDA, DPS). Forward-looking estimates with analyst count, dispersion, and high/low ranges.
- **`qa_company_fundamentals`** -- Reported company financials (income statement, balance sheet metrics). Historical fiscal year data.
- **`qa_historical_equity_price`** -- Historical equity prices with OHLCV, total returns, and beta.
- **`qa_macroeconomic`** -- Macroeconomic indicators database. Search by mnemonic or description, retrieve latest values or time series.

**Time Series Domain:**
- **`tscc_historical_pricing_summaries`** -- Historical pricing summaries for any RIC. Supports interday (daily, weekly, monthly) and intraday (1min to 1hr) intervals.

**Fixed Income Analytics (YieldBook) Domain:**
- **`yieldbook_bond_reference`** -- Bond reference data: security type, sector, ratings, coupon, maturity, issuer.
- **`yieldbook_cashflow`** -- Bond cashflow projections: future coupon and principal payment schedules.
- **`yieldbook_scenario`** -- Bond scenario analysis: price/yield under parallel rate shifts.
- **`fixed_income_risk_analytics`** -- Bond risk analytics: OAS, effective duration, key rate durations, convexity.

### Two-Phase Tool Pattern

Several tools follow a two-phase pattern that is important to understand:

1. **Discovery phase** (list/search) -- Returns available instruments, templates, or curves
2. **Calculation phase** (calculate/price) -- Returns computed analytics for selected instruments

Tools that use this pattern: `interest_rate_curve`, `credit_curve`, `inflation_curve`, `fx_forward_curve`, `ir_swap`, and `option_template_list`. The plugin skills handle both phases automatically -- you do not need to manage the two-step process yourself.

---

## Part V: Customization and Extension

### CLAUDE.md Overrides

You can customize the LSEG plugin's behavior by adding a `.claude/CLAUDE.md` file to your project directory. This file lets you set preferences that apply to all interactions without repeating them in every command.

**Example: Trading Desk Configuration**

```markdown
# LSEG Plugin Preferences

## Default Market
- Primary currency: EUR
- Default yield curve: Germany
- Swap index: ESTR
- Policy rate reference: ECB Deposit Facility Rate

## Bond Identifiers
- Prefer ISIN format over RIC
- Include Bloomberg tickers in output when available

## Carry Analysis
- Carry-to-vol threshold for "attractive": 0.60 (our desk uses a lower bar for G10)
- Always include 1W, 1M, 3M, 6M, 1Y tenors in carry profiles

## Portfolio Review
- Default benchmark: Bloomberg Euro Aggregate
- Flag any position with duration > 12 years
- Always show key rate duration bucketing

## Vol Analysis
- Always compare to VIX/MOVE for cross-asset context
- Include SABR parameters in vol surface output
- Compute vol-adjusted carry for any FX pair analysis

## Output
- Use basis points (bp) not percentage for spreads under 200bp
- Round yields to 3 decimal places
- Include timestamp on all market data
```

### Trading Desk-Specific Adaptations

**Rates Desk:**
Add a CLAUDE.md that sets your default currency, preferred swap index, standard scenario grid, and curve trade sizing conventions. For example, you might want all steepener recommendations to include both the outright slope and the DV01-neutral ratio, with carry and roll-down estimates for 1M and 3M horizons.

**Credit Desk:**
Configure default issuer types for credit curve comparisons, preferred spread metrics (Z-spread vs OAS vs ASW), and sector mappings. You might want all relative value analyses to include both the credit curve residual and a percentile ranking versus the bond's own 1-year spread history.

**FX Desk:**
Set your preferred currency pairs, carry-to-vol thresholds, default tenors for forward curve analysis, and historical lookback periods. You might want all carry analyses to automatically include the interest rate differential decomposition showing which central bank rate is driving the carry.

**Equity Desk:**
Configure default estimate periods, preferred valuation metrics (P/E, EV/EBITDA, P/B), sector classifications, and consensus revision tracking preferences.

### Working Alongside Other Plugins

The LSEG plugin is standalone and does not require any other plugin. However, it can complement other plugins in your workspace:

- **Financial Analysis core plugin** -- If you also have the core financial analysis plugin installed, the LSEG plugin provides the live market data feeds while the core plugin handles workflow automation. They operate independently and do not conflict.
- **Data plugin** -- If you connect the data plugin to a data warehouse containing your proprietary positions, you can paste portfolio holdings from a data query directly into `/review-fi-portfolio`.
- **Productivity plugin** -- Use the productivity plugin to schedule regular macro dashboard generation (e.g., `/macro-rates US` every Monday morning) and route outputs to team channels.

### Extending with Custom Workflows

You can build custom multi-step workflows by chaining LSEG commands in conversation:

**Morning Market Briefing:**
1. `/macro-rates US` -- Get the US macro dashboard
2. `/analyze-swap-curve USD SOFR` -- Review the USD swap curve
3. `/analyze-bond-basis TYc1` -- Check the Treasury basis
4. Ask Claude to summarize the three outputs into a one-page morning briefing

**Credit New Issue Assessment:**
1. `/analyze-bond-rv <new issue ISIN>` -- Get the relative value assessment
2. `/analyze-bond-rv <comparable ISIN>` -- Get the comparable
3. Ask Claude to compare the two and assess the new issue premium

**Cross-Market Carry Scan:**
1. `/analyze-fx-carry USDJPY` -- Check USD/JPY carry
2. `/analyze-fx-carry AUDUSD` -- Check AUD/USD carry
3. `/analyze-fx-carry USDMXN` -- Check USD/MXN carry
4. Ask Claude to rank the three by carry-to-vol ratio and recommend the best risk-adjusted position

---

## Part VI: File Reference

The complete file inventory for the LSEG plugin (v1.0.0):

```
lseg/
├── .claude-plugin/
│   └── plugin.json                          # Plugin manifest: name, version, description, author
├── .mcp.json                                # MCP server configuration (LFA MCP Server URL)
├── README.md                                # Plugin documentation and overview
├── CONNECTORS.md                            # Complete tool reference by category
├── commands/
│   ├── analyze-bond-basis.md                # /analyze-bond-basis command definition
│   ├── analyze-bond-rv.md                   # /analyze-bond-rv command definition
│   ├── analyze-fx-carry.md                  # /analyze-fx-carry command definition
│   ├── analyze-option-vol.md                # /analyze-option-vol command definition
│   ├── analyze-swap-curve.md                # /analyze-swap-curve command definition
│   ├── macro-rates.md                       # /macro-rates command definition
│   ├── research-equity.md                   # /research-equity command definition
│   └── review-fi-portfolio.md               # /review-fi-portfolio command definition
└── skills/
    ├── bond-futures-basis/
    │   └── SKILL.md                         # Bond futures basis domain knowledge
    ├── bond-relative-value/
    │   └── SKILL.md                         # Bond relative value domain knowledge
    ├── equity-research/
    │   └── SKILL.md                         # Equity research domain knowledge
    ├── fixed-income-portfolio/
    │   └── SKILL.md                         # FI portfolio analytics domain knowledge
    ├── fx-carry-trade/
    │   └── SKILL.md                         # FX carry trade domain knowledge
    ├── macro-rates-monitor/
    │   └── SKILL.md                         # Macro rates monitor domain knowledge
    ├── option-vol-analysis/
    │   └── SKILL.md                         # Option vol analysis domain knowledge
    └── swap-curve-strategy/
        └── SKILL.md                         # Swap curve strategy domain knowledge
```

**Total: 19 files** -- 1 plugin manifest, 1 MCP config, 2 documentation files, 8 command definitions, 8 skill definitions (no reference files).

### File Roles

| File Type | Count | Role |
|-----------|-------|------|
| `plugin.json` | 1 | Plugin identity -- name ("lseg"), version ("1.0.0"), author ("LSEG"), description |
| `.mcp.json` | 1 | Server connection -- single HTTP endpoint to LFA MCP Server |
| `commands/*.md` | 8 | Command definitions -- describe workflow steps and argument formats for each slash command |
| `skills/*/SKILL.md` | 8 | Domain knowledge -- core principles, available MCP tools, tool chaining workflows, and output format templates |
| `README.md` | 1 | Plugin overview, command table, skill table, integration summary, installation instructions |
| `CONNECTORS.md` | 1 | Complete MCP tool reference organized by category with descriptions and parameters |

### Command-to-Skill Mapping

Each command is backed by exactly one skill:

| Command | Skill | MCP Tools Used |
|---------|-------|----------------|
| `/analyze-bond-basis` | `bond-futures-basis` | `bond_future_price`, `bond_price`, `interest_rate_curve`, `tscc_historical_pricing_summaries`, `credit_curve` |
| `/analyze-swap-curve` | `swap-curve-strategy` | `ir_swap`, `interest_rate_curve`, `inflation_curve`, `tscc_historical_pricing_summaries`, `qa_macroeconomic` |
| `/analyze-fx-carry` | `fx-carry-trade` | `fx_spot_price`, `fx_forward_price`, `fx_forward_curve`, `fx_vol_surface`, `tscc_historical_pricing_summaries`, `interest_rate_curve` |
| `/research-equity` | `equity-research` | `qa_ibes_consensus`, `qa_company_fundamentals`, `qa_historical_equity_price`, `tscc_historical_pricing_summaries`, `qa_macroeconomic` |
| `/review-fi-portfolio` | `fixed-income-portfolio` | `bond_price`, `yieldbook_bond_reference`, `yieldbook_cashflow`, `yieldbook_scenario`, `interest_rate_curve`, `fixed_income_risk_analytics` |
| `/analyze-bond-rv` | `bond-relative-value` | `bond_price`, `interest_rate_curve`, `credit_curve`, `yieldbook_scenario`, `tscc_historical_pricing_summaries`, `fixed_income_risk_analytics` |
| `/analyze-option-vol` | `option-vol-analysis` | `equity_vol_surface` or `fx_vol_surface`, `option_value`, `option_template_list`, `tscc_historical_pricing_summaries`, `qa_historical_equity_price` |
| `/macro-rates` | `macro-rates-monitor` | `qa_macroeconomic`, `interest_rate_curve`, `inflation_curve`, `ir_swap`, `tscc_historical_pricing_summaries` |

---

## Part VII: Troubleshooting and FAQ

### 1. "Tool returned an authorization error"

**Cause:** Your LSEG data entitlements do not cover the tool category being called. For example, if you have FX and rates entitlements but not YieldBook, commands that call `yieldbook_scenario` or `fixed_income_risk_analytics` will fail on those specific tool calls.

**Fix:** Contact your LSEG account representative to review your entitlement profile. The plugin skills will attempt to work with available tools and note any missing data in the output. You do not need to change any plugin configuration -- entitlements are managed server-side.

### 2. "No data returned for this instrument"

**Cause:** The identifier format may be incorrect, or the instrument may not be covered in your LSEG data package. Bond tools accept ISIN, RIC, CUSIP, and AssetId. FX tools accept ISO currency pairs. Equity tools use IBES tickers.

**Fix:** Verify the identifier format. For bonds, ISIN is the most reliable universal identifier. For FX, use standard ISO pairs (e.g., EURUSD not EUR/USD). For equities, use the IBES ticker (typically the same as the exchange ticker). If the identifier is correct but data is missing, the instrument may not be in your data package.

### 3. "The two-phase tool returned no results in the list phase"

**Cause:** Tools like `interest_rate_curve`, `credit_curve`, `inflation_curve`, and `ir_swap` use a two-phase pattern where the first call lists available curves/templates. If the list phase returns empty results, the specified country, currency, or issuer type is not available.

**Fix:** Check the currency code (ISO format: EUR, USD, GBP, not Euro, Dollar, Pound). For credit curves, verify the issuer type is valid (Corporate, Sovereign, Agency, Municipal, Supranational). For swap templates, verify the index name (SOFR, ESTR, SONIA, TONA).

### 4. "Bond future RIC not recognized"

**Cause:** Bond future RICs follow a specific format: contract root + month code + year digit + "c1" for front month. For example, FGBLc1 is the front-month Euro Bund future.

**Fix:** Common bond future RICs:
- `TYc1` -- US 10-Year Note
- `USc1` -- US 30-Year Bond
- `FVc1` -- US 5-Year Note
- `TUc1` -- US 2-Year Note
- `FGBLc1` -- Euro Bund (10Y)
- `FGBMc1` -- Euro Bobl (5Y)
- `FGBSc1` -- Euro Schatz (2Y)
- `FFIc1` -- UK Long Gilt
- `FLGc1` -- UK Short Gilt
- `JBc1` -- Japan 10-Year JGB

### 5. "Swap curve shows stale rates"

**Cause:** Swap pricing data refreshes intraday but may lag during off-hours or on bank holidays. If you run the command before the European or US market opens, you may see prior-session rates.

**Fix:** Check the timestamp in the output. If rates appear stale, note the valuation date and re-run during active trading hours for the relevant market. EUR swaps update during London hours; USD swaps during New York hours.

### 6. "Vol surface is incomplete or has missing tenors"

**Cause:** Volatility surfaces are constructed from market quotes. For less liquid underlyings or exotic tenors, not all surface points may be populated. FX vol surfaces for G10 pairs are typically complete; EM pairs and smaller equity names may have gaps.

**Fix:** The skill will work with available surface points. If critical tenors are missing, try a more liquid underlying or a related proxy (e.g., use .SPX for broad US equity vol instead of an individual stock with thin options markets).

### 7. "Historical data request returned fewer data points than expected"

**Cause:** The `tscc_historical_pricing_summaries` tool returns data based on the RIC and the requested tenor/interval. If a bond was issued recently, there will not be a full year of history. Weekends and holidays are excluded from daily data.

**Fix:** Adjust the tenor parameter to match the instrument's available history. For recently issued bonds, use a shorter lookback. For instruments with thin trading (e.g., off-the-run Treasuries), weekly intervals may provide more consistent data than daily.

### 8. "Bond prices look stale or interpolated for some holdings"

**Cause:** For off-the-run Treasuries, thinly-traded corporates, or smaller municipal issues, the LFA MCP server may return prices based on matrix pricing (interpolation from comparable liquid bonds) rather than actual trade prints. This is common for bonds that do not trade daily.

**Fix:** Check the bid-ask spread and last-trade timestamp in the output. The fixed-income-portfolio skill flags holdings where the bid-ask spread exceeds configurable thresholds or where the last-trade timestamp is more than 24 hours old. For flagged holdings, verify marks against an independent pricing source (e.g., dealer runs, TRACE data for US corporates) before using the portfolio metrics for risk reporting or performance attribution.

### 9. "Carry-to-vol ratio seems unrealistic"

**Cause:** This usually happens when the forward points or vol data is for a mismatched tenor, or when the currency pair has unusual quoting conventions. Carry-to-vol ratios above 1.0 for G10 pairs or above 1.5 for EM pairs should be investigated.

**Fix:** Verify the carry computation by checking the forward points and spot rate manually. Confirm the vol tenor matches the carry tenor (3M carry should be compared to 3M ATM vol, not 1M). If the pair uses an unusual quoting convention (e.g., some EM pairs quote in the opposite direction), the carry sign may need adjustment.

### 10. "Scenario analysis returns flat P&L"

**Cause:** This can happen with floating-rate notes or very short-dated bonds where duration is near zero. It can also occur if the tool received an incorrect identifier and is returning default values.

**Fix:** Check that the bond identifier is correct and that the bond has meaningful rate sensitivity. For floating-rate instruments, scenario analysis based on parallel rate shifts is not the right tool -- these instruments reprice through their reference rate, not through duration.

### 11. "Portfolio review shows inconsistent aggregation"

**Cause:** When portfolio holdings are in multiple currencies, aggregating duration and DV01 requires currency conversion. Without explicit FX rates, the skill may aggregate in nominal terms, which produces misleading portfolio-level metrics.

**Fix:** Specify the portfolio's base currency when running `/review-fi-portfolio`. The skill will then convert all bond-level metrics to the base currency using spot FX rates before aggregation. Alternatively, review single-currency sub-portfolios separately.

### 12. "Credit curve does not match the bond's actual sector"

**Cause:** The `credit_curve` tool returns curves by broad issuer type (Corporate, Sovereign, Agency) and country, not by individual issuer or sector. A specific bond's spread may deviate significantly from the generic credit curve due to issuer-specific factors.

**Fix:** Treat the credit curve spread as a benchmark, not a precise match. The residual spread (bond spread minus credit curve spread) captures issuer-specific premium, liquidity, and technical factors. For more precise relative value, compare the bond to a specific comparable using `/analyze-bond-rv <bond> vs <comparable>`.

### 13. "Plugin not found when running claude plugins add"

**Cause:** The plugin name is case-sensitive and must match the registered name exactly.

**Fix:** Run the installation command as:
```
claude plugins add LSEG
```
Ensure you have network connectivity to the Anthropic plugin registry and that the LSEG plugin is available in your region.

### 14. "MCP server connection timeout"

**Cause:** The LFA MCP Server at `https://api.analytics.lseg.com/lfa/mcp/server-cl` may be temporarily unavailable due to maintenance, network issues, or regional connectivity problems.

**Fix:** Check your network connectivity. If you are behind a corporate firewall or VPN, ensure that outbound HTTPS connections to `api.analytics.lseg.com` are allowed. LSEG publishes maintenance windows in advance -- check your LSEG Workspace notifications. If the issue persists, contact LSEG technical support.

### 15. "How do I use this plugin for a daily morning briefing?"

This is a common workflow. Chain commands in sequence:

```
/macro-rates US
/analyze-swap-curve USD SOFR
/analyze-bond-basis TYc1
```

Then ask Claude: "Summarize these three analyses into a one-page morning market briefing focused on rates and fixed income."

The plugin does not have a built-in scheduling feature, but you can save the prompt as a template in your CLAUDE.md preferences and run it each morning.

### 16. "Can I use this plugin for backtesting?"

The plugin provides current and historical market data, but it is not a backtesting platform. You can use `/analyze-fx-carry`, `/analyze-bond-rv`, and other commands with historical data to assess what conditions looked like at a point in time, but the plugin does not simulate trade execution, track P&L over time, or account for transaction costs.

For backtesting, export the data from LSEG commands into your quantitative platform (Python, R, MATLAB) and run the backtest there. The plugin's value is in rapid, interactive analysis -- not systematic strategy testing.

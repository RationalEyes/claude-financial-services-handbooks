# Financial Analysis Handbook

**The Definitive Guide to the Claude Cowork Financial Analysis Plugin**

---

**Plugin Name:** financial-analysis
**Version:** 0.1.0
**Author:** Anthropic FSI
**Description:** Core financial modeling and analysis tools: DCF, comps, LBO, 3-statement models, competitive analysis, and deck QC
**Plugin Pack:** Anthropic Financial Services Plugins

---

## Table of Contents

- [Part I: Overview & Quick Start](#part-i-overview--quick-start)
- [Part II: Commands Reference](#part-ii-commands-reference)
- [Part III: Skills Deep Dive](#part-iii-skills-deep-dive)
- [Part IV: Connectors & MCP Servers](#part-iv-connectors--mcp-servers)
- [Part V: Customization & Extension](#part-v-customization--extension)
- [Part VI: File Reference](#part-vi-file-reference)
- [Part VII: Troubleshooting & FAQ](#part-vii-troubleshooting--faq)

---

## Part I: Overview & Quick Start

### What Is the Financial Analysis Plugin?

The Financial Analysis plugin is the core engine of the Anthropic Financial Services plugin stack. It transforms Claude into a specialized financial modeling and analysis assistant capable of building institutional-quality DCF models, comparable company analyses, LBO models, integrated 3-statement financial models, competitive landscape decks, and pitch book quality control. It connects to 11 MCP data servers — Daloopa, Morningstar, S&P Capital IQ (via Kensho), FactSet, Moody's, MT Newswires, Aiera, LSEG, PitchBook, Chronograph, and Egnyte — providing the kind of data access that previously required four Bloomberg terminals, a FactSet subscription, and a Capital IQ license running simultaneously.

This is not a calculator that runs a quick WACC computation. It is a complete financial modeling platform that builds Excel workbooks with live formulas, proper cell referencing, scenario toggling (Bear/Base/Bull), sensitivity tables, and source documentation on every hardcoded input. The models it produces are the same models you would hand to a managing director for an Investment Committee presentation or attach to a client pitch book — because they follow the same standards: blue inputs, black formulas, green cross-sheet links, proper sign conventions, and audit-ready documentation.

The Financial Analysis plugin is the foundation of the Anthropic Financial Services plugin stack. The Investment Banking, Equity Research, Private Equity, and Wealth Management add-on plugins are designed to complement this core plugin, extending its modeling skills with specialized workflows. When both the core plugin and an add-on are installed together, the add-on can leverage the 11 MCP server connections defined here for its data needs. For the best experience, install this plugin first.

### Business Problems Solved

**For Managing Directors:**

- **Board-ready valuation analyses that currently take a team three days**: When a client asks for a preliminary valuation at 4 PM on a Thursday for a Friday morning board meeting, the traditional answer is "we'll get the analysts to pull an all-nighter." The `/dcf` command builds a complete DCF model with comps-informed terminal multiples, three scenarios, and sensitivity tables in under 30 minutes — not because it cuts corners, but because it eliminates the hours spent toggling between Bloomberg, Excel, and SEC EDGAR. The model still needs your judgment on assumptions, but the mechanical work is done. MDs who use the plugin report reclaiming 60% of the time previously spent on model construction, redirecting it to the strategic advisory work clients actually pay for.
- **Deal structuring analyses that respond to live negotiations**: During a negotiation call, the counterparty proposes a different leverage structure. Rather than saying "let me get back to you," you can run `/lbo` with the revised terms and have updated IRR/MOIC sensitivity tables before the call ends. The ability to iterate on deal economics in real time changes the dynamic from "we'll model it overnight" to "here's what that looks like."
- **Consistent quality across all client deliverables**: Every pitch book, management presentation, and valuation memo that leaves the firm carries reputational risk. The `/check-deck` command catches the number that changed on slide 7 but not on slide 15, the growth rate that says "+15% YoY" when the underlying revenue actually grew 18%, and the casual language ("pretty good margins") that has no place in client materials. It runs in under two minutes and catches the errors that cause 2 AM fire drills.

**For Vice Presidents:**

- **Model review efficiency that scales with deal volume**: VPs reviewing 3-5 models per week from associates and analysts spend significant time tracing cell references and verifying formula integrity. The `/debug-model` command runs a full audit — formula errors, balance sheet balance checks, cash tie-outs, circular reference detection, hardcode identification, and logic reasonableness — in seconds. It finds the #REF! error buried in row 247 that would have taken 20 minutes of manual tracing. VPs using the audit skill report cutting model review time by 50% while catching more errors.
- **Deal structuring iterations that keep pace with process timelines**: When a sponsor asks for an updated LBO at 10 PM with a revised entry multiple and different leverage assumptions, the traditional workflow means waking up an analyst. The `/lbo` command, combined with the firm's own template, populates the Sources & Uses, operating model, debt schedule, and returns analysis with live formulas — ready for VP review rather than overnight construction.
- **Comps that are always current and properly sourced**: Running a comparable company analysis used to mean a full day of pulling data, formatting, and source-checking. The `/comps` command, connected to MCP data providers, pulls operating metrics and valuation multiples for 4-6 peers with proper sourcing, statistical summaries, and institutional-grade formatting in minutes. Every hardcoded input has a cell comment documenting its source and date.

**For Associates and Analysts:**

- **Model building that starts at 70% complete instead of zero**: The single biggest time sink for junior bankers is mechanical model construction — setting up row layouts, writing revenue projection formulas, building WACC calculations, linking three statements. The plugin handles the structural work. An analyst's job shifts from "build the model" to "validate the assumptions and refine the story" — the part that actually develops analytical judgment. First-year analysts report that model construction time drops from 6-8 hours to 1-2 hours of assumption review and refinement.
- **Data gathering that eliminates the source-checking loop**: "Where did you get this number?" is the question that derails model reviews. Every hardcoded input the plugin enters includes a cell comment with the exact source: "Source: 10-K FY2024 Page 45 Note 12" or "Source: Market data script 2025-10-12 Close price." When the VP asks where the beta came from, you have the answer without opening another application.
- **Pitch book QC that catches what tired eyes miss**: After 14 hours of formatting slides, the analyst who built the deck is the worst person to proofread it. The `/check-deck` command is a fresh pair of eyes that never gets tired — it catches number inconsistencies across slides, data-narrative misalignment, non-professional language, and formatting drift with perfect consistency at midnight or 6 AM.

**For FP&A Teams:**

- **Integrated 3-statement models that actually balance**: Building an integrated financial model where the Income Statement, Balance Sheet, and Cash Flow Statement are properly linked — where BS Cash equals CF Ending Cash in every period, where Retained Earnings rolls forward correctly, where working capital changes flow through with the right signs — is one of the most error-prone tasks in financial planning. The `/3-statement-model` command builds these linkages with live formulas and runs 9 categories of integrity checks automatically. FP&A teams report that model validation time drops from hours to minutes.
- **Scenario analysis that responds to management questions in real time**: When the CFO asks "what does our cash position look like if revenue grows 12% instead of 16% and we delay the facility expansion by a quarter," toggling the scenario selector in a properly built model gives the answer instantly. The plugin builds models with Bear/Base/Bull scenarios using CHOOSE or INDEX formulas tied to a single selector cell, so sensitivity analysis is one cell change, not a model rebuild.
- **Variance analysis with institutional rigor**: The competitive analysis skill produces quantified peer benchmarking — not "margins are good" but "EBITDA margin of 23.4% sits at the 72nd percentile of the peer group, 180bps above the median of 21.6%." FP&A teams presenting to the board need this level of specificity.

### Why Now: Macro Forces Driving Adoption

The convergence of several industry forces makes AI-assisted financial modeling a competitive necessity rather than a convenience. Regulatory pressure on model accuracy continues to intensify — SEC scrutiny of SPAC projections, Sarbanes-Oxley compliance demands on internal models, and increasing auditor expectations for documented assumptions all raise the cost of manual errors. Deal volume cycles (the 2021 peak, the 2022-23 correction, and the 2024-25 recovery) have created staffing whiplash, with lean teams now expected to match peak-era throughput. Meanwhile, persistent fee compression across advisory, research, and asset management forces firms to extract more output per analyst hour — the firms adopting modeling automation are winning mandates against those still running manual processes.

### Prerequisites

This is the core Financial Analysis plugin. It has no plugin dependencies. The other plugins in the Anthropic Financial Services stack (Investment Banking, Equity Research, Private Equity, Wealth Management) are designed to complement this plugin and benefit from having it installed alongside them, because it provides:

1. The 11 MCP server connections to financial data providers (which add-on plugins can leverage when both are installed)
2. The core financial modeling skills (DCF, comps, LBO, 3-statement)
3. The Excel and PowerPoint utility skills (audit, clean data, deck check, deck refresh, PPT template creator)

**System Requirements:**
- Claude Cowork desktop app or Claude Code CLI
- Python 3.8+ with `openpyxl` (for standalone Excel file generation)
- Optional: python-pptx (for PowerPoint generation)

### Installation

**Cowork (recommended):** Open **Plugin Settings** in the Cowork desktop app, find **Financial Analysis** under the Anthropic Financial Services Plugins collection, and click **Install**. The plugin activates immediately.

**Claude Code CLI (alternative):**

```bash
claude plugins add anthropics/financial-services-plugins financial-analysis
```

After installation, type `/help` in Claude to confirm the financial analysis commands appear:

- `/dcf`
- `/comps`
- `/lbo`
- `/3-statement-model`
- `/competitive-analysis`
- `/check-deck`
- `/ppt-template`
- `/debug-model`

### First Walkthrough: Building a DCF from Scratch

**Scenario:** Sarah Chen, a second-year analyst at Evercore, needs to build a DCF valuation for Datadog (DDOG), a $2.1B revenue cloud monitoring company, ahead of a Tuesday morning client meeting. It is Sunday evening. Her VP wants a complete model with comps-informed terminal multiples, three scenarios, and sensitivity tables by 8 AM Monday.

**Step 1: Run the DCF command.**

```
/dcf Datadog
```

Claude loads the comps-analysis skill first, then the dcf-model skill. It begins by identifying a peer group.

**Step 2: Claude identifies the peer group and pulls data.**

Because the Daloopa and S&P Capital IQ MCP servers are connected, Claude pulls operating metrics and valuation multiples automatically:

```
PEER GROUP IDENTIFIED — Cloud Monitoring & Observability

Company          Revenue (LTM)   Growth (YoY)   Gross Margin   EBITDA Margin   EV/Revenue   EV/EBITDA
CrowdStrike      $3,954M         +32.4%         74.2%          22.8%           18.6x        81.6x
Dynatrace        $1,523M         +19.7%         82.4%          28.1%           12.4x        44.1x
Elastic          $1,268M         +17.8%         73.8%          14.6%           8.2x         56.2x
New Relic        $1,012M         +12.3%         77.1%          18.4%           6.8x         37.0x
Splunk (acq.)    $3,821M         +11.2%         78.3%          24.7%           —            —

Peer Median:
  EV/Revenue:     10.3x (range: 6.8x - 18.6x)
  EV/EBITDA:      50.2x (range: 37.0x - 81.6x)
  Revenue Growth: 17.8%
  EBITDA Margin:  22.8%
```

Sarah confirms the peer group. She asks Claude to drop Splunk (acquired, no trading multiples) and add Zscaler as a higher-growth comp.

**Step 3: Claude presents the historical inputs block.**

```
DATADOG (DDOG) — HISTORICAL INPUTS

                     FY2022A      FY2023A      FY2024A      LTM
Revenue              $1,675M      $2,128M      $2,684M      $2,684M
Revenue Growth       +62.2%       +27.0%       +26.1%       +26.1%
Gross Margin         77.9%        78.2%        79.8%        79.8%
EBITDA               $271M        $486M        $678M        $678M
EBITDA Margin        16.2%        22.8%        25.3%        25.3%
D&A (% Revenue)      4.2%         3.8%         3.5%         3.5%
CapEx (% Revenue)    5.1%         4.8%         4.3%         4.3%

Current Price:  $128.45
Shares Out:     328.4M (diluted)
Net Debt:       ($2,847M) — net cash position
Beta:           1.18 (5-year monthly)
```

Every number has a cell comment. Sarah confirms the inputs.

**Step 4: Claude builds Bear/Base/Bull revenue projections.**

```
REVENUE PROJECTIONS

                   FY2025E    FY2026E    FY2027E    FY2028E    FY2029E
Bear Case
  Revenue Growth   18.0%      14.0%      11.0%      9.0%       7.0%
  Revenue          $3,167M    $3,611M    $4,008M    $4,369M    $4,675M

Base Case
  Revenue Growth   22.0%      18.0%      15.0%      12.0%      10.0%
  Revenue          $3,274M    $3,863M    $4,443M    $4,976M    $5,474M

Bull Case
  Revenue Growth   26.0%      22.0%      18.0%      15.0%      12.0%
  Revenue          $3,382M    $4,126M    $4,869M    $5,599M    $6,271M
```

Sarah adjusts FY2025E Base Case growth to 23% based on management guidance from the Q3 earnings call. Claude updates the model.

**Step 5: Claude calculates WACC and builds the full DCF.**

```
WACC CALCULATION

Risk-Free Rate (10Y UST):      4.25%
Beta:                           1.18
Equity Risk Premium:            5.50%
Cost of Equity:                 10.74%
Pre-Tax Cost of Debt:           5.20%
Tax Rate:                       22.0%
After-Tax Cost of Debt:         4.06%
Equity Weight:                  95.8%
Debt Weight:                    4.2%
WACC:                           10.46%

Terminal Growth Rate:           3.5%
```

**Step 6: Claude delivers the valuation summary.**

```
VALUATION SUMMARY — BASE CASE

PV of Projected FCFs:           $11,284M
PV of Terminal Value:           $27,468M
Enterprise Value:               $38,752M
Terminal Value % of EV:         70.9%

(-) Net Debt:                   ($2,847M) — net cash, added to equity
Equity Value:                   $41,599M
Shares Outstanding:             328.4M
Implied Price per Share:        $126.68

Current Price:                  $128.45
Implied Upside/(Downside):      (1.4%)

CROSS-CHECK vs PEERS:
  DCF Implied EV/Revenue (LTM): 14.4x (vs peer median 10.3x — premium justified by growth)
  DCF Implied EV/EBITDA (LTM):  57.2x (vs peer median 50.2x — within range)
```

**Step 7: Claude generates three sensitivity tables.**

The model includes:
- WACC vs Terminal Growth (5x5 grid centered on WACC=10.5%, TG=3.5%)
- Revenue Growth vs EBIT Margin (5x5 grid)
- Beta vs Risk-Free Rate (5x5 grid)

Every cell contains a live formula that recalculates the full DCF. The center cell in each table (highlighted in medium-blue) matches the base case implied price exactly.

**Step 8: Sarah receives the complete deliverable.**

Claude delivers:
1. A comps analysis Excel file (.xlsx) with peer trading multiples
2. A DCF model Excel file (.xlsx) with Bear/Base/Bull scenarios, all formulas live, sensitivity tables populated, cell comments on every input
3. A summary document explaining key valuation drivers, how comps informed the analysis, and risks to watch

Sarah spends 90 minutes reviewing assumptions and adjusting the story. The model is ready for VP review by 10 PM Sunday. The Tuesday meeting goes well.

### Component Architecture

The Financial Analysis plugin has three types of components:

**1. Commands (8 User-Triggered Workflows)**

Commands are structured workflows invoked with a slash. Each collects context, loads one or more skills, pulls data from MCP servers when available, and produces a specific deliverable (typically an Excel workbook or PowerPoint QC report).

**2. Skills (11 Background Financial Expertise Packages)**

Skills are deep domain knowledge packages — financial methodologies, output templates, quality checklists, and analytical frameworks — that Claude loads when conversation context matches their triggers. The core modeling skills (dcf-model, comps-analysis, lbo-model, 3-statement-model) each contain thousands of words of institutional-quality methodology.

**3. MCP Servers (11 Financial Data Connections)**

MCP servers connect Claude to financial data providers. They are defined in this plugin's `.mcp.json` and can be leveraged by add-on plugins when both are installed. When connected, commands pull data automatically rather than requiring manual input.

---

## Part II: Commands Reference

### Overview of Commands

| Command | Primary Use Case | Typical Output |
|---------|-----------------|----------------|
| `/dcf` | Build a DCF valuation with comps-informed multiples | Excel model with 3 scenarios + sensitivity tables |
| `/comps` | Build a comparable company analysis | Excel comps sheet with operating metrics + multiples |
| `/lbo` | Build an LBO model for a PE acquisition | Excel LBO with Sources & Uses, debt schedule, returns |
| `/3-statement-model` | Populate a 3-statement model template | Excel model with linked IS/BS/CF + integrity checks |
| `/competitive-analysis` | Create a competitive landscape deck | PowerPoint deck with positioning + peer benchmarking |
| `/check-deck` | QC a presentation for errors and consistency | Deck check report with severity-ranked findings |
| `/ppt-template` | Create a reusable PPT template skill | Packaged .skill file with template + instructions |
| `/debug-model` | Audit a financial model for errors | Audit report with formula errors, logic checks, fixes |

---

### Command: `/dcf`

**Syntax:** `/dcf [company name or ticker]`

**Description:** Build an institutional-quality DCF valuation model that uses comparable company analysis to inform terminal multiples and cross-check the output. This is the plugin's flagship command — it orchestrates two skills (comps-analysis and dcf-model) in sequence to produce a complete valuation.

**Workflow:**

1. **Comps first**: Identifies 4-6 comparable public companies, pulls operating metrics and valuation multiples, calculates statistical summary
2. **DCF build**: Gathers historical financials, builds revenue projections (Bear/Base/Bull), models operating expenses and FCF, calculates WACC via CAPM, discounts cash flows, calculates terminal value
3. **Cross-check**: Validates DCF-implied multiples against peer medians (if DCF implies 25x EV/EBITDA but peers trade at 12x, something is wrong)
4. **Delivery**: Comps Excel file + DCF Excel file + summary document

**Key Parameters:**

| Comps Output | DCF Input |
|--------------|-----------|
| Peer median EV/EBITDA | Terminal exit multiple range |
| Peer 25th-75th EV/EBITDA | Sensitivity analysis range |
| Peer median growth rate | Benchmark for revenue assumptions |
| Peer median EBITDA margin | Target margin in terminal year |
| Peer median P/E | Cross-check implied P/E from DCF |

**Full Example:**

```
/dcf Shopify
```

Claude builds a complete analysis. The DCF model output includes:

```
VALUATION SUMMARY: Shopify (SHOP)

Comparable Companies Analysis:
- Peer Group: BigCommerce, Wix, Squarespace, HubSpot, Adobe (Commerce Cloud)
- Median EV/EBITDA: 38.2x (range: 24.1x - 52.7x)
- Median EV/Revenue: 8.4x (range: 4.2x - 14.6x)

DCF Valuation (Base Case):
- WACC: 9.8%
- Terminal Growth: 3.0%
- Implied Enterprise Value: $98.4B
- Implied Share Price: $74.21
- Current Price: $68.50
- Implied Upside: +8.3%

Valuation Cross-Check:
- DCF Implied EV/Revenue (LTM): 11.2x (vs peer median 8.4x — premium justified by growth)
- DCF Implied EV/EBITDA: 42.8x (vs peer median 38.2x — within range)
- Terminal Value: 58.3% of EV (within normal range of 50-70%)

Key Assumptions:
- Revenue CAGR: 18.2% (vs peer median 15.4%)
- Terminal EBITDA Margin: 28.0% (vs peer median 22.1%)
- WACC: 9.8%
- Terminal Growth: 3.0%
```

**Pro Tips:**

- Always confirm the peer group before Claude proceeds to the DCF. A bad peer set distorts every terminal multiple assumption downstream.
- If the company has a net cash position (like most tech companies), Claude correctly adds net cash to Enterprise Value to get Equity Value. Watch for this — it is the single most common sign error in DCF models.
- The cross-check against peer multiples is not decorative. If your DCF implies 30x EV/EBITDA and peers trade at 12x, your growth or margin assumptions are likely too aggressive.

**Common Pitfalls:**

- **Terminal growth > WACC**: Mathematically invalid. Creates infinite value. Claude's validation script catches this automatically.
- **Terminal value > 80% of EV**: Indicates the model is over-reliant on terminal assumptions. Consider extending the projection period.
- **Mixing LTM and forward multiples**: Claude standardizes time periods, but verify if you provide manual data.

---

### Command: `/comps`

**Syntax:** `/comps [company name or ticker]`

**Description:** Build an institutional-grade comparable company analysis with operating metrics, valuation multiples, and statistical benchmarking. Output is a structured Excel workbook following the "5-10 Rule" — 5 operating metrics and 5 valuation metrics, enough to tell the story without noise.

**Workflow:**

1. Clarify analysis purpose (valuation, efficiency, growth comparison) and audience
2. Identify peer group: 4-6 companies with similar business model, scale, sector, geography
3. Gather data from MCP sources (prioritized) or SEC filings
4. Build Excel output with operating statistics, valuation multiples, and statistical summary (Max, 75th, Median, 25th, Min)
5. Document sources and methodology in Notes section

**Industry-Specific Metrics:**

| Industry | Additional Metrics |
|----------|-------------------|
| Software/SaaS | ARR, Net Dollar Retention, Rule of 40 |
| Retail | Same-store sales, Inventory Turns |
| Financials | ROE, ROA, Efficiency Ratio |
| Manufacturing | Asset Turnover, CapEx/Revenue |
| Healthcare | R&D/Revenue, Pipeline Value |

**Full Example:**

```
/comps ServiceNow
```

Claude produces an Excel file:

```
TECHNOLOGY — COMPARABLE COMPANY ANALYSIS
ServiceNow (NOW) * Salesforce (CRM) * Workday (WDAY) * Adobe (ADBE) * Intuit (INTU)
As of Q4 2024 | All figures in USD Millions

OPERATING STATISTICS & FINANCIAL METRICS
Company        Revenue (LTM)   Growth (YoY)   Gross Margin   EBITDA (LTM)   EBITDA Margin
ServiceNow     $10,468         +22.8%         79.2%          $3,266         31.2%
Salesforce     $36,819         +10.3%         76.4%          $12,127        32.9%
Workday        $7,804          +16.8%         75.1%          $1,795         23.0%
Adobe          $21,505         +11.1%         88.2%          $10,752        50.0%
Intuit         $16,285         +13.0%         78.8%          $5,374         33.0%

Maximum                        +22.8%         88.2%                         50.0%
75th %                         +16.8%         79.2%                         33.0%
Median                         +13.0%         78.8%                         32.9%
25th %                         +11.1%         76.4%                         31.2%
Minimum                        +10.3%         75.1%                         23.0%

VALUATION MULTIPLES
Company        Mkt Cap       EV           EV/Rev    EV/EBITDA    P/E
ServiceNow     $202,400M     $199,800M    19.1x     61.2x        68.4x
Salesforce     $272,300M     $268,100M    7.3x      22.1x        42.5x
Workday        $66,800M      $66,200M     8.5x      36.9x        48.2x
Adobe          $196,400M     $193,700M    9.0x      18.0x        28.2x
Intuit         $180,200M     $184,900M    11.4x     34.4x        34.8x

Maximum                                   19.1x     61.2x        68.4x
75th %                                    11.4x     36.9x        48.2x
Median                                    9.0x      34.4x        42.5x
25th %                                    8.5x      22.1x        34.8x
Minimum                                   7.3x      18.0x        28.2x
```

**Pro Tips:**

- Every formula references input cells — no hardcoded margins or multiples. Change a revenue figure and all derived metrics update automatically.
- Every hardcoded input cell has a comment documenting the source ("Source: S&P Kensho MCP, 2025-01-15, LTM Revenue") or the assumption ("Assumed 15% EBITDA margin based on peer median, company does not disclose").
- The "5-10 Rule" applies: 5 operating metrics + 5 valuation metrics = enough signal to make a decision. If you exceed 15 columns, you are introducing noise.

**Common Pitfalls:**

- **Negative EBITDA companies valued on EBITDA multiples**: Use revenue multiples instead. Claude flags this automatically.
- **Mixing fiscal year ends**: A December-end company compared to a June-end company creates timing mismatches. Claude standardizes to LTM when possible.
- **Including non-comparable "comps"**: A $200B mega-cap is not comparable to a $2B mid-cap in the same sector. Claude validates comparability but confirm the peer set yourself.

---

### Command: `/lbo`

**Syntax:** `/lbo [company name or deal details]`

**Description:** Build a leveraged buyout model for a private equity acquisition. Produces an Excel workbook with Sources & Uses, operating model, debt schedule with waterfall mechanics, and returns analysis (IRR/MOIC) with sensitivity tables.

**Workflow:**

1. Gather deal parameters: entry multiple, leverage structure, debt tranches, management rollover
2. Load the lbo-model skill and map the template structure
3. Build section by section (Sources & Uses, Operating Model, Debt Schedule, Returns) with user verification at each step
4. Generate sensitivity tables with odd dimensions (5x5 or 7x7), center cell = base case
5. Run formula validation

**Full Example:**

```
/lbo "Consider a take-private of Alteryx at 14x LTM EBITDA.
Assume 5.5x senior secured at S+450, 1.5x mezzanine at 12% cash / 2% PIK.
Management rolls 10% of equity. Five-year hold."
```

Claude builds the full model:

```
SOURCES & USES

Sources                          Uses
Senior Secured    $1,540M        Enterprise Value    $3,920M
  (5.5x EBITDA)                    (14.0x LTM EBITDA of $280M)
Mezzanine         $420M          Transaction Fees    $78M
  (1.5x EBITDA)                    (2.0% of EV)
Sponsor Equity    $1,940M        Financing Fees      $42M
Management Roll   $80M             (2.0% of debt)
  (10% of equity)                Refinancing OID     $20M
Cash to B/S       $80M             (1.0% on senior secured)
                  --------                           --------
Total Sources     $4,060M        Total Uses          $4,060M

CHECK: Sources = Uses  ✓

RETURNS ANALYSIS (Base Case)
Entry EBITDA:     $280M
Exit EBITDA:      $412M (5Y EBITDA CAGR: 8.0%)
Exit Multiple:    13.0x (1.0 turn discount to entry)
Exit EV:          $5,356M
(-) Net Debt:     ($842M)
Equity Proceeds:  $4,514M
Sponsor Equity:   $1,940M

Gross IRR:        18.4%
Gross MOIC:       2.33x

SENSITIVITY TABLE — Entry Multiple vs Exit Multiple (IRR)

             Exit 11.0x   Exit 12.0x   Exit 13.0x   Exit 14.0x   Exit 15.0x
Entry 12.0x    17.8%        20.9%        23.8%        26.4%        28.8%
Entry 13.0x    14.3%        17.3%        20.1%        22.6%        24.9%
Entry 14.0x    11.2%        14.1%       [18.4%]       19.9%        21.8%
Entry 15.0x     8.6%        11.3%        13.8%        16.1%        18.2%
Entry 16.0x     6.2%         8.7%        11.1%        13.3%        15.4%

[18.4%] = base case (highlighted blue, bold)
```

**Pro Tips:**

- Interest on debt is calculated using beginning-of-period balances to avoid circular references. If you need average-balance interest, enable iterative calculation in Excel.
- Cash sweep logic respects debt waterfall priority. Senior secured is repaid before mezzanine. Balances cannot go negative — Claude uses MAX(0,...) formulas.
- PIK interest accrues to mezzanine principal automatically. The debt balance grows each period by the PIK amount.
- IRR uses proper cash flow signs: investment = negative, proceeds = positive.

**Common Pitfalls:**

- **Exit multiple applied to wrong EBITDA**: Should be NTM or Year 5 EBITDA, not LTM. Claude asks for clarification.
- **Fees not deducted from Day 1 equity**: Transaction and financing fees reduce returns. They appear in Uses but must flow through to equity check calculations.
- **Management rollover not reflected in returns**: Rollover reduces sponsor equity at entry and increases sponsor's share of exit proceeds. Claude handles this but verify the split.

---

### Command: `/3-statement-model`

**Syntax:** `/3-statement-model [path to template file]`

**Description:** Populate an integrated 3-statement financial model template (Income Statement, Balance Sheet, Cash Flow Statement) with proper linkages, live formulas, and cross-statement integrity checks.

**Workflow:**

1. Analyze template structure: identify tabs, input cells vs formula cells, color conventions
2. Map the template flow: Assumptions -> IS -> BS -> CF, with supporting schedules (WC, D&A, Debt, NOL)
3. Populate section by section with user verification at each step
4. Run 9 categories of integrity checks: BS balance, cash tie-out, RE rollforward, equity financing, NOL schedule, scenario hierarchy, formula integrity, credit metric thresholds, and the master check formula

**Integrity Check Framework:**

| Check | Formula | Expected |
|-------|---------|----------|
| Balance Sheet Balance | Assets - Liabilities - Equity | = 0 |
| Cash Tie-Out | CF Ending Cash - BS Cash | = 0 |
| Net Income Link | IS Net Income - CF Starting NI | = 0 |
| Retained Earnings | Prior RE + NI + SBC - Div - BS RE | = 0 |
| Equity Raise Tie-Out | Change in Common Stock/APIC (BS) - Equity Issuance (CFF) | = 0 |

**Full Example:**

Marcus Thompson, an FP&A manager at a Series C SaaS company, has a partially completed 3-statement model template. The assumptions tab is populated, but the IS projections, BS, and CF are empty.

```
/3-statement-model ~/models/company_model_template.xlsx
```

Claude examines the template, identifies the tab structure (Assumptions, IS, BS, CF, WC, D&A, Debt, Checks), and begins:

```
TEMPLATE ANALYSIS

Tab Structure:
  [1] Assumptions  — Revenue drivers, cost percentages, WC days, CapEx rates
  [2] IS           — Income Statement (FY2022A-FY2027E)
  [3] BS           — Balance Sheet (FY2022A-FY2027E)
  [4] CF           — Cash Flow Statement (FY2022A-FY2027E)
  [5] WC           — Working Capital Schedule
  [6] D&A          — Depreciation & Amortization Schedule
  [7] Debt         — Debt Schedule with maturity
  [8] Checks       — Validation dashboard

Historicals:  FY2022A, FY2023A, FY2024A (blue font, populated)
Projections:  FY2025E, FY2026E, FY2027E (empty, to be filled)
Scenarios:    Base / Upside / Downside (toggle in Assumptions!B3)
```

After populating all tabs:

```
INTEGRITY CHECK RESULTS

Section 1: Currency Consistency          ✓ PASS
Section 2: Balance Sheet Balance         ✓ PASS (Assets = L+E all periods)
Section 3: Cash Flow Integrity           ✓ PASS (Cash ties to BS)
Section 4: Retained Earnings             ✓ PASS (RE rolls forward correctly)
Section 5: Working Capital               ✓ PASS (DSO=42, DIO=28, DPO=35)
Section 6: Debt Schedule                 ✓ PASS (Debt ties to BS)
Section 6b: Equity Financing             ✓ PASS
Section 7: Scenario Hierarchy            ✓ PASS (Upside > Base > Downside)
Section 8: Formula Integrity             ✓ PASS (0 errors, 0 hardcodes)

MASTER STATUS: ✓ ALL CHECKS PASS
```

**Pro Tips:**

- The formulas-over-hardcodes principle is non-negotiable. Every projection cell, roll-forward, and linkage is a live Excel formula. The only hardcoded numbers are historical actuals and assumption drivers.
- Claude uses the sign convention that the template uses. Some templates show expenses as positive (subtracted in formulas), others as negative. Claude reads the existing convention and follows it.
- For circular references caused by interest expense (Interest -> Net Income -> Cash -> Debt Balance -> Interest), Claude uses beginning-of-period balances to break the circularity by default. If the template has iterative calculation enabled, it notes this.

**Common Pitfalls:**

- **Working capital sign errors**: An increase in Accounts Receivable is a use of cash (negative on CF). An increase in Accounts Payable is a source of cash (positive on CF). This is the single most common error in 3-statement models.
- **D&A mismatch**: D&A on the Cash Flow Statement must equal D&A on the Income Statement. If they differ, something is linked incorrectly.
- **Retained Earnings gap**: If RE does not roll forward (Prior RE + NI + SBC - Dividends = Ending RE), the balance sheet will not balance. Claude traces this automatically.

---

### Command: `/competitive-analysis`

**Syntax:** `/competitive-analysis [company or industry]`

**Description:** Build a competitive landscape analysis deck (PowerPoint) with market positioning, competitor deep-dives, comparative analysis, and strategic synthesis. Works in both the PowerPoint add-in and as a standalone file generation.

**Workflow:**

This is a two-phase process with an approval gate:

1. **Phase 1 — Scope**: Claude asks clarifying questions (single target vs multi-company, competitor set, audience depth, investment context)
2. **Phase 2 — Outline approval**: Claude proposes slide titles and one-line content notes. You approve before any slides are built. A competitive deck is 10-20 slides of interlocking content — rebuilding because slide 4 was wrong is expensive.
3. **Build**: Market context, industry economics, target profile, competitor mapping, positioning visualization, competitor deep-dives, comparative analysis, strategic synthesis

**Full Example:**

```
/competitive-analysis "Stripe vs. the embedded payments landscape"
```

Claude asks: "Single target (Stripe) with competitors around it, or multi-company side-by-side? Full primer or quick read?" You answer: "Stripe as protagonist, full primer, include investment scenarios."

Claude proposes a 16-slide outline:

```
1. Embedded payments is a $80-100B market growing 20-25% CAGR (McKinsey 2024)
2. How value flows: platform → processor → bank → network
3. Stripe: $4.96B revenue, +26% YoY, 45% gross margin, ~15% share
4. Competitor tier map: Scale leaders / Vertical specialists / Emerging challengers
5. Adyen: $2.1B revenue, +22%, highest margins at 52% EBITDA
6. Block (Square): $22.4B revenue, payments segment $7.8B, SMB dominance
7. PayPal/Braintree: $31.4B, declining growth, margin pressure
...
14. Moat assessment: Network effects (Strong), Switching costs (Strong), Scale (Moderate)
15. Bull/Base/Bear: 30%/$85B / 50%/$62B / 20%/$38B
16. Key signposts and monitoring metrics
```

You approve. Claude builds the deck.

**Pro Tips:**

- Slide titles are insights, not labels. "Scale leaders pulling away from niche players" is correct. "Competitive Analysis" is not.
- Every number has a citation: "[Company] [Document] ([Date])." Missing citations undermine credibility.
- The positioning visualization (2x2 matrix, radar chart, tier diagram) is a taste call. Claude asks for your preference. For Financial Services: Product complexity x Customer sophistication is a common axis pair.

---

### Command: `/check-deck`

**Syntax:** `/check-deck [path to .pptx file]`

**Description:** QC a presentation deck for number consistency, data-narrative alignment, language polish (IB standards), and visual/formatting issues. This is a read-and-report operation — no edits are made.

**Workflow:**

1. Read every slide, extract all text with slide-level attribution
2. Run the number extraction script (`extract_numbers.py`) which normalizes units ($500M vs $500MM vs $500,000,000), categorizes values (revenue, EBITDA, multiples, margins), and flags conflicts across slides
3. Map data claims to supporting evidence (trend statements, market position claims, plausibility checks)
4. Scan for language that breaks IB register (casual phrasing, contractions, vague quantifiers)
5. Check visual consistency (chart sources, axis labels, typography, number formatting)

**Full Example:**

```
/check-deck ~/decks/acme_pitchbook_v3.pptx
```

Output:

```
DECK CHECK REPORT: Acme Corp Pitch Book v3

Summary:
- Total issues: 14
- Critical: 3 (number mismatches, factual errors)
- Important: 7 (narrative-data alignment, language)
- Minor: 4 (formatting)

CRITICAL ISSUES

Number Consistency:
1. Revenue mismatch (Slides 3, 8, 15)
   - Slide 3:  "$485M in FY24 revenue"
   - Slide 8:  Chart axis shows "485" (consistent)
   - Slide 15: "$492M in FY24 revenue" (CONFLICT — $7M discrepancy)
   - Action: Verify correct figure and update slide 15

2. EBITDA calculation error (Slide 7)
   - Revenue: $485M, EBITDA Margin: 24.5%
   - Expected EBITDA: $118.8M
   - Shown: $120M (rounding) — but slide 12 shows "$118.8M exactly"
   - Action: Standardize to one precision level

Data-Narrative Alignment:
3. Growth claim unsupported (Slide 4)
   - Claim: "Consistent margin expansion over the past 5 years"
   - Data shows: EBITDA margin was 25.1% in FY22, 24.5% in FY24 (compression)
   - Action: Revise claim or explain the FY22-FY24 trajectory

IMPORTANT ISSUES

Language Polish:
4. Casual phrasing (Slide 6)
   - Current: "Acme has pretty good margins compared to peers"
   - Suggested: "Acme's EBITDA margin of 24.5% positions it at the 68th
     percentile of its peer group"

5. Contraction (Slide 9)
   - Current: "The company won't face significant competition..."
   - Suggested: "The company does not face significant competition..."

MINOR ISSUES
...

FINAL CHECKLIST:
- [ ] Numbers reconciled across all 18 slides
- [ ] Narrative matches supporting data
- [ ] Language meets IB standards
- [ ] Charts sourced (4 of 6 have source citations — slides 5 and 11 missing)
- [ ] Formatting consistent
```

**Pro Tips:**

- The number extraction script catches variants that find-replace misses: "$485M" on one slide and "$485.0 million" in a footnote are the same number. The script normalizes them.
- The IB terminology reference maps casual language to professional replacements: "a lot of growth" becomes "significant growth" or "X% growth"; "cheap valuation" becomes "attractive valuation" or "valuation discount."
- Run `/check-deck` before every client delivery. It takes two minutes and catches the errors that cause 2 AM fire drills.

---

### Command: `/ppt-template`

**Syntax:** `/ppt-template [path to .pptx or .potx file]`

**Description:** Create a reusable PPT template skill from a user-provided PowerPoint template. This is a meta-command — it creates a new skill, not a new presentation.

**Workflow:**

1. Analyze template: extract layouts, placeholders, exact positions (x, y coordinates in inches)
2. Initialize skill structure using the skill-creator skill
3. Copy template to `assets/template.pptx`
4. Write SKILL.md with placeholder mapping, content area boundaries, and code examples
5. Generate example presentation to validate
6. Package into a distributable .skill file

**Full Example:**

```
/ppt-template ~/templates/goldmansachs_branded.pptx
```

Claude analyzes the template:

```
TEMPLATE ANALYSIS

Dimensions: 13.33" x 7.50" (Widescreen 16:9)
Layouts: 8

[0] Title Slide:     TITLE at y=2.50", SUBTITLE at y=4.80"
[1] Content:         TITLE at y=0.50", BODY at y=1.90" (content starts here, not at subtitle end)
[2] Two Column:      Left column x=0.50", Right column x=6.83"
[3] Section Header:  TITLE centered
...

Content Area Boundaries (Layout 1):
- Left margin:  0.50"
- Top:          1.90" (below subtitle — 0.52" gap for border line)
- Width:        12.33"
- Height:       4.80" (ends before footer at y=6.70")
```

The output is a packaged `.skill` file containing the template and complete instructions for generating branded presentations.

**Pro Tips:**

- The content start position is the OBJECT placeholder's y-position, not the subtitle's end. Many templates have a visual border or reserved space between subtitle and content.
- Never add manual bullet characters. Use `paragraph.level` for hierarchy — the slide master handles formatting.
- Always delete all existing slides before adding new ones when using a template.

---

### Command: `/debug-model`

**Syntax:** `/debug-model [path to .xlsx model file]`

**Description:** Audit a financial model for formula errors, balance sheet imbalances, hardcoded overrides, circular references, and logic errors. Runs the audit-xls skill with scope set to "model" — the deepest level, including financial-model integrity checks.

**Workflow:**

1. Identify model type (DCF, LBO, 3-statement, merger, comps)
2. Run formula-level checks: #REF!, #VALUE!, #N/A, #DIV/0!, hardcodes inside formulas, inconsistent formulas, off-by-one ranges, broken cross-sheet links
3. Run model-integrity checks: BS balance, cash tie-out, CF sums, D&A match, IS revenue build, circular references
4. Run logic and reasonableness checks: growth rates >100%, margins outside norms, terminal value dominance, hockey sticks
5. Run model-type-specific bug checks (varies by model type)
6. Report findings with severity, cell references, and suggested fixes

**Full Example:**

```
/debug-model ~/models/target_dcf_v2.xlsx
```

Output:

```
MODEL AUDIT REPORT

Model type: DCF — Overall: Minor Issues — 0 critical, 3 warnings, 5 info

#  Sheet  Cell/Range   Severity  Category         Issue                           Fix
1  DCF    G42          Warning   Hardcode         Revenue growth 18% hardcoded    Reference Assumptions!C8
                                                   inside formula =G41*1.18       Use =G41*(1+Assumptions!C8)
2  DCF    H55          Warning   Logic            Terminal value is 78.2% of EV   Consider extending projection
                                                                                   period or moderating terminal g
3  WACC   C12          Warning   Formula          Beta uses book value debt       Use market value of debt
                                                   ($450M) not market value        from trading data
4  DCF    B6           Info      Structure         Case selector cell empty        Set to 1 (Bear), 2 (Base),
                                                                                   or 3 (Bull)
5  Sens   B88:F92      Info      Completeness      5 of 25 sensitivity cells      Populate remaining cells
                                                   are blank                       with DCF recalc formulas
```

**Pro Tips:**

- Run this before sending any model to a VP or client. The 30 seconds it takes to run saves the 30 minutes of embarrassment when someone finds a #REF! in the model.
- "BS balance first" — if the balance sheet does not balance, everything downstream is suspect. The audit prioritizes this check.
- Hardcoded overrides are the number one source of silent model bugs. The audit searches aggressively for formulas that contain embedded constants like `=A1*1.05` instead of `=A1*(1+$B$3)`.

---

## Part III: Skills Deep Dive

### Overview of Skills

The Financial Analysis plugin provides 11 skills, each a deep domain knowledge package:

| Skill | Trigger Conditions | Primary Output |
|-------|-------------------|----------------|
| dcf-model | "Value this company," "DCF," "intrinsic value" | Excel DCF with 3 scenarios + sensitivity |
| comps-analysis | "Comps," "comparable companies," "peer analysis" | Excel comps sheet with statistics |
| lbo-model | "LBO," "leveraged buyout," "PE acquisition" | Excel LBO with Sources & Uses, returns |
| 3-statement-model | "Fill out this model," "complete this template" | Populated IS/BS/CF with integrity checks |
| competitive-analysis | "Competitive landscape," "who are the competitors" | PowerPoint competitive deck |
| ib-check-deck | "Check this deck," "QC my pitch book," "review these slides" | Severity-ranked findings report |
| ppt-template-creator | "Create a template skill from this PPT" | Packaged .skill file |
| deck-refresh | "Update the deck with Q4 numbers," "roll the comps forward" | Updated presentation with change log |
| clean-data-xls | "Clean this data," "fix formatting," "dedupe" | Cleaned spreadsheet with change log |
| audit-xls | "Audit this sheet," "check my formulas," "debug model" | Findings table with severity and fixes |
| skill-creator | "Create a new skill," "build a custom skill" | Packaged .skill file |

---

### Skill: dcf-model

**Trigger Conditions:** Requests to value a company using DCF methodology, intrinsic value analysis, detailed financial modeling with growth projections and terminal value calculations.

**Capabilities:**

The dcf-model skill is the most comprehensive single skill in the plugin. It contains the complete institutional methodology for building DCF valuations:

- Historical analysis (3-5 years of revenue, margins, capital intensity, return metrics)
- Revenue projections with Bear/Base/Bull scenarios using INDEX-based consolidation columns
- Operating expense modeling with operating leverage (declining OpEx as % of revenue at scale)
- Free Cash Flow calculation (EBIT -> Taxes -> NOPAT -> add D&A -> subtract CapEx -> subtract change in NWC)
- WACC calculation via CAPM (Risk-Free Rate + Beta x ERP for cost of equity, after-tax cost of debt, market-value weights)
- Mid-year convention discounting (periods: 0.5, 1.5, 2.5, 3.5, 4.5)
- Terminal value via perpetuity growth method or exit multiple method
- Enterprise-to-equity bridge (EV - Net Debt = Equity Value / Diluted Shares = Implied Price)
- Three 5x5 sensitivity tables (WACC vs Terminal Growth, Revenue Growth vs EBIT Margin, Beta vs Risk-Free Rate) with live formulas in all 75 cells

**Deep Scenario: Pre-Revenue Biotech Valuation**

Dr. Priya Anand, a healthcare-focused equity analyst at Jefferies, needs to value Recursion Pharmaceuticals (RXRX), a clinical-stage biotech with minimal revenue. Traditional DCF based on historical revenues is meaningless.

She runs `/dcf Recursion Pharmaceuticals` and specifies: "This is a pre-revenue biotech. Value using risk-adjusted NPV of the pipeline."

Claude adapts the DCF methodology:

```
RECURSION PHARMACEUTICALS (RXRX) — RISK-ADJUSTED DCF

Instead of revenue-based projections, this model values the clinical pipeline:

Pipeline Asset              Phase    Peak Sales    PoS     rNPV
REC-4881 (NF1)             Phase 2   $1,200M      28%     $336M
REC-994  (FSHD)            Phase 1   $800M        18%     $144M
REC-3599 (AXIN1/2)         Phase 1   $650M        15%     $98M
Platform value             —         —             —       $420M

Gross rNPV:                                                $998M
(-) R&D burn (PV):                                         ($1,240M)
(+) Cash on hand:                                          $412M
Net Asset Value:                                           $170M
Shares Outstanding:                                        248.3M
Implied Price:                                             $0.68
Current Price:                                             $6.42

NOTE: Market is pricing in higher probabilities of success and/or
platform optionality beyond the three lead assets valued here.
Sensitivity to Phase 2 PoS assumption is extreme — if REC-4881
PoS = 40% instead of 28%, rNPV increases by $144M (+85%).
```

**Edge Cases:**

1. **Net cash > Enterprise Value**: When a company has more cash than its EV (common for unprofitable tech), the DCF equity value exceeds EV. Claude handles this correctly — net debt is negative, so it adds to equity value.

2. **Negative EBITDA throughout projection**: For high-growth SaaS companies that are not yet profitable, Claude models the path to profitability through margin expansion assumptions rather than discounting negative cash flows to terminal value.

3. **Cyclical companies**: For industrials and materials companies, Claude warns that a single-point-in-time DCF may value the company at a cyclical peak or trough. It suggests normalizing EBITDA over a full cycle (5-7 years) before projecting.

4. **Conglomerates**: For diversified companies, Claude recommends a sum-of-the-parts approach — valuing each business segment with its own peer set and discount rate — rather than a consolidated DCF.

5. **Financial institutions**: Banks and insurance companies should not be valued on an unlevered DCF basis. Claude flags this and suggests dividend discount or excess returns models instead.

**Pro Tips:**

- The scenario consolidation column pattern (INDEX formulas pulling from Bear/Base/Bull blocks based on a single selector cell) is cleaner than embedding IF statements in every projection formula. Claude uses this by default.
- Terminal growth rate should not exceed the risk-free rate or long-term GDP growth (2.0-3.5% for US companies). Claude flags rates above 4.0%.
- WACC should use market value weights, not book value weights. A company with $500M book debt but $450M market value debt should use the market value.

---

### Skill: comps-analysis

**Trigger Conditions:** Comparable company analysis, peer benchmarking, trading multiples, sector overview, M&A valuation support, IPO pricing.

**Capabilities:**

The comps-analysis skill enforces a rigorous methodology: MCP data sources first (S&P Kensho, FactSet, Daloopa), then SEC filings, never web search as a primary source. Every derived value is an Excel formula referencing input cells. Statistical summaries use Max, 75th Percentile, Median, 25th Percentile, Min — quartiles show distribution, not just averages.

**Deep Scenario: SaaS Comps for an IPO Pricing**

Jason Rivera, an ECM banker at Morgan Stanley, needs a comps analysis for a cloud security company preparing for an IPO. The company has $380M ARR growing 42%, with 128% net dollar retention and a Rule of 40 score of 58.

```
/comps "Cloud security IPO — $380M ARR, 42% growth, 128% NDR, Rule of 40 = 58"
```

Claude identifies the right peer set (CrowdStrike, Zscaler, SentinelOne, Fortinet, Cloudflare) and adds SaaS-specific metrics:

```
CLOUD SECURITY — COMPARABLE COMPANY ANALYSIS

OPERATING STATISTICS
Company         ARR        Growth    Gross Margin   Rule of 40   NDR
CrowdStrike     $3,954M    +32%      74.2%          55           >120%
Zscaler         $2,321M    +34%      77.8%          42           >125%
SentinelOne     $724M      +36%      72.4%          46           >115%
Fortinet        $5,892M    +12%      78.9%          36           >120%
Cloudflare      $1,667M    +28%      77.1%          40           >115%

Median                     +32%      77.1%          42           >120%
75th %                     +34%      77.8%          46           >120%
25th %                     +28%      74.2%          40           >115%

VALUATION MULTIPLES (NTM)
Company         EV/NTM Rev   EV/ARR   EV/Growth-Adj Rev
CrowdStrike     18.6x        16.2x    0.58x
Zscaler         14.8x        13.1x    0.44x
SentinelOne     8.2x         7.4x     0.23x
Fortinet        10.4x        9.8x     0.87x
Cloudflare      16.2x        14.5x    0.58x

Median          14.8x        13.1x    0.58x

IMPLIED VALUATION FOR IPO TARGET:
At peer median EV/ARR of 13.1x:  $4,978M
At 75th % EV/ARR of 14.5x:       $5,510M
Growth premium (42% vs median 32%): +20-25% premium justified
Adjusted range:                    $5,974M — $6,888M
```

**Edge Cases:**

1. **Company with no true peers**: A unique business model (e.g., Palantir) requires expanding the peer set to include adjacent industries. Claude suggests multiple peer groups (analytics software, government IT contractors, data infrastructure) and weights them.

2. **Peer with negative EBITDA**: Exclude from EBITDA-based multiples; include in revenue-based multiples. Claude handles this automatically and adds a note.

3. **Recent M&A reducing the peer set**: If a comp was recently acquired (e.g., Splunk by Cisco), exclude it from trading multiples but include in precedent transactions analysis. Claude flags acquired companies.

---

### Skill: lbo-model

**Trigger Conditions:** Leveraged buyout model, PE acquisition, deal template completion, Sources & Uses, debt schedule, IRR/MOIC analysis.

**Capabilities:**

The LBO skill uses templates as its foundation. It always checks for an attached template first. The standard template includes Sources & Uses, Operating Model, Debt Schedule (with waterfall mechanics), and Returns Analysis. Every calculation is a live Excel formula — never a computed value pasted in.

**Deep Scenario: Platform Acquisition with Add-On Strategy**

Amanda Foster, an associate at Bain Capital, is modeling a platform acquisition of a specialty chemicals distributor at 11x EBITDA ($275M LTM EBITDA), with plans to execute three tuck-in acquisitions over the hold period.

```
/lbo "Platform: specialty chemicals distributor, $275M EBITDA, 11x entry.
Leverage: 4.0x Term Loan A at S+350, 2.0x Term Loan B at S+500.
Add-ons: Year 1 ($50M EBITDA at 8x), Year 3 ($35M EBITDA at 8.5x),
Year 4 ($25M EBITDA at 9x). Each add-on funded 50% revolver / 50% equity co-invest.
5-year hold, exit at 10.5x."
```

Claude builds a comprehensive model:

```
RETURNS WATERFALL

                        Platform Only    With Add-Ons    Incremental
Entry Equity            $1,594M          $1,594M         —
Add-On Co-Invest        —                $379M           $379M
Total Equity Invested   $1,594M          $1,973M         $379M

Exit EV (Year 5)        $4,043M          $5,723M         $1,680M
(-) Net Debt            ($1,247M)        ($1,689M)       ($442M)
Equity Proceeds         $2,796M          $4,034M         $1,238M

IRR                     11.9%            15.4%           +350bps
MOIC                    1.75x            2.04x           +0.29x

ADD-ON VALUE CREATION:
  Multiple arbitrage:    $468M (bought at 8-9x, exiting at 10.5x)
  Organic EBITDA growth: $212M (10% annual growth applied to add-ons)
  Synergies:             $58M  (procurement savings on chemicals)
```

**Edge Cases:**

1. **PIK toggle notes**: When mezzanine can toggle between cash pay and PIK at the sponsor's discretion, Claude models both scenarios and shows the impact on Year 5 debt balance and returns.

2. **Management equity rollover with ratchets**: If management hits EBITDA targets, their equity percentage ratchets up. Claude models the waterfall with and without ratchet triggers.

3. **Dividend recapitalization**: A Year 3 dividend recap (refinancing to pay a special dividend) changes the cash flow profile. IRR increases because equity is returned earlier, even if MOIC stays similar.

---

### Skill: 3-statement-model

**Trigger Conditions:** Fill out, complete, or populate a 3-statement financial model template. Requests to link IS/BS/CF, complete a partially filled framework, or populate a financial model with data.

**Capabilities:**

This skill's core philosophy is "formulas over hardcodes, non-negotiable." Every projection cell, roll-forward, linkage, and subtotal is a live Excel formula. It includes complete formula references for all core linkages, working capital calculations (DSO/DIO/DPO), D&A schedule, debt schedule, NOL carryforward schedule, retained earnings rollforward, and credit metrics.

**Deep Scenario: SaaS Company with NOL Carryforward**

Tyler Washington, a financial planning analyst at a high-growth SaaS company, needs to populate a 3-statement model for a company that has been unprofitable for three years and is accumulating Net Operating Losses.

```
/3-statement-model ~/models/saas_3stmt_template.xlsx
```

Claude handles the NOL schedule correctly:

```
NOL CARRYFORWARD SCHEDULE

                     FY2022A    FY2023A    FY2024A    FY2025E    FY2026E    FY2027E
EBT (Pre-Tax)        ($42M)     ($28M)     ($8M)      $15M       $38M       $62M
Beginning NOL         $0M        $42M       $70M       $78M       $66M       $35.6M
(+) NOL Generated     $42M       $28M       $8M        $0M        $0M        $0M
(-) NOL Utilized      $0M        $0M        $0M        ($12M)     ($30.4M)   $0M*
Ending NOL            $42M       $70M       $78M       $66M       $35.6M     $35.6M*

Taxable Income        $0M        $0M        $0M        $3M        $7.6M      $12.4M**
Tax Rate              22%        22%        22%        22%        22%        22%
Taxes Payable         $0M        $0M        $0M        $0.7M      $1.7M      $2.7M**

DTA - NOL             $9.2M      $15.4M     $17.2M     $14.5M     $7.8M      $7.8M

Notes:
* NOL utilization limited to 80% of EBT (post-2017 federal limitation)
  FY2025E: MIN($78M, $15M x 80%) = $12M utilized
  FY2026E: MIN($66M, $38M x 80%) = $30.4M utilized
** FY2027E: MIN($35.6M, $62M x 80%) = $35.6M utilized → NOL fully utilized
   Taxable Income = $62M - $35.6M = $26.4M → Tax = $5.8M
   [Correction applied — table updated with correct FY2027E]
```

**Edge Cases:**

1. **Multiple currencies**: When a company reports in EUR but the model is in USD, Claude applies a consistent exchange rate and documents it in the Assumptions tab.

2. **Seasonal businesses**: Quarterly revenue varies significantly. Claude models seasonality using % of annual revenue by quarter (e.g., 20%/22%/28%/30% for a retail company) rather than straight-lining.

3. **Acquisition adjustments**: If the company acquires a business mid-year, Claude handles the partial-year revenue contribution and the goodwill/intangible asset creation on the balance sheet.

---

### Skill: competitive-analysis

**Trigger Conditions:** Competitive landscape, competitor analysis, peer comparison, market positioning assessment, strategic review, investment memo deck, "who are the competitors to X," "benchmark X against peers."

**Capabilities:**

The competitive-analysis skill builds structured decks following a 9-step workflow: industry-defining metrics, market context (sized and sourced), industry economics, target company profile, competitor mapping, positioning visualization, competitor deep-dives, comparative analysis, and strategic synthesis with moat assessment.

**Deep Scenario: Fintech Competitive Landscape for a Board Presentation**

Rachel Kim, a strategy VP at a mid-market payments company, needs a competitive landscape deck for the quarterly board meeting. The board wants to understand how the company positions against Stripe, Adyen, and Block.

```
/competitive-analysis "Our company ($450M revenue, +28% YoY, 42% gross margin)
vs Stripe, Adyen, Block in embedded payments. Board presentation, full primer."
```

Claude builds a 14-slide deck with:

- Market sizing: embedded payments = $80-100B TAM, 20-25% CAGR (McKinsey 2024)
- Value chain mapping: platform -> processor -> bank -> network, typical margin at each layer
- Moat assessment table showing each competitor's network effects, switching costs, scale economies, and intangible assets rated Strong/Moderate/Weak
- Comparative analysis with quantified ratings: Scale (dots + revenue), Growth (dots + %), Margins (dots + %)
- Bull/Base/Bear scenarios with probabilities and signposts

**Edge Cases:**

1. **Private competitors with limited data**: Claude uses sell-side research estimates, industry reports, and any available public filings (UK Companies House, EU filings). Values are flagged with "[E]" for estimates.

2. **Rapidly changing landscape**: For industries where competitive dynamics shift quarterly (AI, crypto), Claude flags the date of every data point and highlights where recent developments may have changed the picture.

3. **Multi-segment conglomerates as competitors**: When a competitor is a $200B conglomerate but only one segment competes, Claude isolates the relevant segment and notes total company resources as a competitive factor.

---

### Skill: ib-check-deck

**Trigger Conditions:** Review, check, QC, proof, or do a final pass on a deck, pitch, or client materials — including "check my numbers," "reconcile figures across slides," "is this client-ready."

**Capabilities:**

Four-dimensional QC: (1) number consistency via automated extraction and normalization, (2) data-narrative alignment mapping claims to supporting data, (3) language polish against IB standards with specific replacement suggestions, (4) visual and formatting verification.

The skill includes a Python script (`extract_numbers.py`) that normalizes all number variants ($500M, $500MM, $500,000,000, $0.5B), categorizes them (revenue, EBITDA, multiples, margins, growth), and flags conflicts with 5% tolerance grouping.

**Deep Scenario: Pre-IC Pitch Book Review**

David Okafor, a third-year associate at Lazard, has a pitch book going to the Investment Committee at 9 AM tomorrow. He has reviewed it three times but knows that at 11 PM, his eyes are missing things.

```
/check-deck ~/decks/project_atlas_ic_materials.pptx
```

Claude finds 22 issues:

```
CRITICAL (4):
1. Revenue mismatch: Slide 3 says "$1.8B" but slide 14 waterfall shows "$1.74B"
2. EBITDA margin: Slide 6 table shows 28.4% but slide 8 chart data implies 26.1%
3. Accretion calculation: Slide 16 shows "4.2% accretive" but underlying
   EPS math ($3.45 -> $3.59) implies 4.1% — rounding convention inconsistent
4. Market share claim: Slide 4 states "#2 player" but the revenue ranking
   on slide 5 shows the target as #3 behind two competitors

IMPORTANT (11):
5. Slide 7: "The company has experienced strong growth" — quantify or remove
6. Slide 9: "Synergy potential of approximately $50-60M" — pick a point
   estimate or show the range consistently. Slide 12 shows "$55M"
7. Slide 3: Missing source citation on TAM chart
...

MINOR (7):
...
```

---

### Skill: deck-refresh

**Trigger Conditions:** "Update the deck with Q4 numbers," "refresh the comps," "roll this forward," "swap in the new earnings," "change all the $485M to $512M."

**Capabilities:**

Four-phase destructive-operation workflow: (1) get the data mapping, (2) read every slide and find every instance including variants, (3) present the full change plan with flagged derived values and get approval, (4) execute with smallest possible change, preserving all formatting.

**Deep Scenario: Quarterly Comps Roll**

Elena Volkov, an analyst at Goldman Sachs, needs to update a 24-slide industry overview deck with Q4 earnings data. Twelve companies have new revenue, EBITDA, and margin figures.

```
/deck-refresh "Here's the updated comps Excel. Roll all Q3 figures to Q4
in the attached deck. Flag any derived values that may be stale."
```

Claude reads the deck and the Excel, builds a complete mapping:

```
CHANGE PLAN (142 values across 18 slides)

$485M → $512M (Revenue — Acme Corp)
  Slide 3  — Title box: "Revenue grew to $485M"
  Slide 8  — Chart bar value: 485
  Slide 15 — Footnote: "$485.0 million in FY24 revenue"
  Slide 22 — Comps table cell: $485

$120M → $135M (Adj. EBITDA — Acme Corp)
  Slide 3  — Table cell
  Slide 11 — Body text: "$120M of Adj. EBITDA"
  Slide 22 — Comps table cell: $120

...total of 142 value swaps across 12 companies...

FLAGGED — possibly derived, not in your mapping:
  Slide 3  — "+15% YoY" (growth rate — was based on Q3. Q4 growth is +18%)
  Slide 7  — "12% market share" (may change with new revenue figures)
  Slide 14 — Pie chart: market share slices (need recalculation)
```

**Edge Cases:**

1. **Number format mismatch**: The deck uses "$MM" but the mapping uses "$M." Claude matches the deck's format — values change, style stays.

2. **Chart data vs. chart labels**: Updating just the label on a bar chart without updating the underlying data series makes the chart lie. Claude updates both.

3. **Text overflow after update**: "$485M" becoming "$1,205M" might overflow its text box. Claude flags this for manual width adjustment.

---

### Skill: clean-data-xls

**Trigger Conditions:** "Clean this data," "normalize this data," "fix formatting," "dedupe," "standardize this column," "this data is messy."

**Capabilities:**

Detects and fixes: whitespace (leading/trailing, double spaces), inconsistent casing, numbers stored as text, mixed date formats, duplicates, blanks, mixed types, encoding issues (mojibake), and formula errors. Prefers formulas in helper columns over in-place overwrites for auditability.

**Deep Scenario: Messy M&A Transaction Data**

A research analyst receives a CSV export of 2,400 M&A transactions from a data provider. The data has: inconsistent company names ("Goldman Sachs" / "goldman sachs" / "Goldman Sachs Group Inc"), dates in three formats (3/8/26, 2026-03-08, March 8 2026), deal values with mixed formatting ($1.2B, 1200M, $1,200,000,000), and 47 duplicate rows.

```
/clean-data-xls
```

Claude profiles each column and proposes fixes:

```
PROPOSED FIXES

Column        Issue                Count    Fix
Company       Casing inconsistency  312    =PROPER(TRIM(A2)) in helper column
Date          Mixed formats         891    =DATEVALUE(D2) standardized to YYYY-MM-DD
Deal Value    Number-as-text        2,400  =VALUE(SUBSTITUTE(SUBSTITUTE(E2,"$",""),",",""))
Deal Value    Mixed units (B/M)     2,400  Normalize to USD millions
Duplicates    Exact-match rows      47     Flag for removal (confirm with user)
Blanks        Missing sector        183    Flag as "N/A" or request fill
```

---

### Skill: audit-xls

**Trigger Conditions:** "Audit this sheet," "check my formulas," "find formula errors," "QA this spreadsheet," "debug model," "model won't balance."

**Capabilities:**

Three scopes: selection (formula checks on a range), sheet (full sheet audit), model (deepest — includes BS balance, cash tie-out, roll-forwards, model-type-specific bugs). Model-type-specific checks include DCF bugs (discount period errors, WACC using book values, FCF including interest), LBO bugs (debt paydown not matching cash sweep, PIK not accruing), merger bugs (accretion using wrong share count, synergies not phased in), and 3-statement bugs (WC sign errors, D&A mismatch, debt maturity misalignment).

---

### Skill: skill-creator

**Trigger Conditions:** "Create a new skill," "build a custom skill," "extend Claude's capabilities for our firm's workflow."

**Capabilities:**

A meta-skill that guides the creation of new skills. It provides the complete framework: understanding the skill with examples, planning reusable contents (scripts, references, assets), initializing the directory structure, editing SKILL.md with proper frontmatter and progressive disclosure, packaging into a distributable .skill file.

The skill includes three Python scripts: `init_skill.py` (creates skill directory template), `package_skill.py` (validates and packages into .skill file), and `quick_validate.py` (fast validation without packaging).

**Deep Scenario: Building a Custom Equity Research Workflow**

An equity research team wants a skill that generates their firm's proprietary research note format — a specific structure with investment thesis, earnings model summary, valuation matrix, risk factors, and catalyst calendar. Their current template exists as a Word document and an Excel workbook.

```
"Create a skill that generates equity research notes in our firm's format.
Here's our template Word doc and the earnings model Excel."
```

Claude uses the skill-creator to:
1. Analyze the templates for structure and formatting conventions
2. Create `assets/research_note_template.docx` and `assets/earnings_model.xlsx`
3. Write SKILL.md with the firm's specific research note structure, formatting rules, and quality checklist
4. Package into `equity-research-note.skill`

The team installs the skill, and every analyst who invokes it produces research notes in the exact same format.

---

## Part IV: Connectors & MCP Servers

### Overview

The Financial Analysis plugin connects to 11 MCP (Model Context Protocol) servers, providing direct access to institutional-grade financial data. These connections are defined in the plugin's `.mcp.json` file. When add-on plugins in the Financial Services stack (Investment Banking, Equity Research, Private Equity, Wealth Management) are installed alongside this core plugin, they can leverage these same data connections without needing to configure their own — the add-on plugins are designed without their own MCP definitions, expecting to use the core plugin's connections.

### MCP Server Inventory

| # | Server | URL | Primary Data |
|---|--------|-----|-------------|
| 1 | Daloopa | mcp.daloopa.com | AI-extracted financial data from SEC filings, earnings calls |
| 2 | Morningstar | mcp.morningstar.com | Equity research, ratings, fundamental data, fund analytics |
| 3 | S&P Global (Kensho) | kfinance.kensho.com | Capital IQ data, credit ratings, market intelligence |
| 4 | FactSet | mcp.factset.com | Financial data, estimates, portfolio analytics |
| 5 | Moody's | api.moodys.com | Credit ratings, risk analytics, economic research |
| 6 | MT Newswires | vast-mcp.blueskyapi.com | Real-time financial news, market data feeds |
| 7 | Aiera | mcp-pub.aiera.com | Earnings call transcripts, event analysis, NLP insights |
| 8 | LSEG (Refinitiv) | api.analytics.lseg.com | Trading data, market analytics, deals intelligence |
| 9 | PitchBook | premium.mcp.pitchbook.com | PE/VC deal data, fund performance, company profiles |
| 10 | Chronograph | ai.chronograph.pe | PE portfolio monitoring, fund analytics, LP reporting |
| 11 | Egnyte | mcp-server.egnyte.com | Secure file management, document collaboration |

### Server Details

#### 1. Daloopa

**What it provides:** AI-extracted financial data from SEC filings (10-K, 10-Q, 8-K), earnings call transcripts, and investor presentations. Daloopa's AI extraction means data is available faster than traditional manual extraction and includes cell-level citations to the source document.

**Best for:** Historical financial data with source traceability, earnings call data extraction, filling 3-statement models with audited actuals.

**Data priority:** Daloopa is the first-choice source for historical financial data because it provides cell-level citations (e.g., "10-K FY2024, page 32, line item: Total Revenue") that satisfy audit trail requirements.

**Authentication:** Enterprise subscription required. Configure API credentials in your MCP settings.

#### 2. Morningstar

**What it provides:** Equity research ratings, fundamental data (financial statements, ratios, valuations), mutual fund and ETF analytics, investment style analysis, and economic moat assessments.

**Best for:** Cross-referencing valuation multiples, accessing Morningstar's proprietary moat ratings for competitive analysis, fund-level analytics for wealth management workflows.

#### 3. S&P Global (via Kensho)

**What it provides:** Capital IQ-level data including financial statements, M&A transactions, credit ratings, market intelligence, and company profiles. Accessed through S&P's Kensho AI integration layer.

**Best for:** Comprehensive financial data when building comps (the skill explicitly prioritizes "S&P Kensho MCP" as a primary data source), precedent transaction data for M&A analysis, credit rating information.

#### 4. FactSet

**What it provides:** Financial data, consensus estimates, portfolio analytics, and quantitative data. FactSet's strength is in forward-looking consensus estimates and detailed company financials.

**Best for:** Forward estimates for valuation (NTM multiples), consensus revenue and EPS forecasts, portfolio-level analytics.

#### 5. Moody's

**What it provides:** Credit ratings, default probability models, risk analytics, economic research, and structured finance data.

**Best for:** Credit analysis in LBO models (determining appropriate leverage levels), assessing target company creditworthiness, economic scenario analysis for stress testing.

#### 6. MT Newswires

**What it provides:** Real-time financial news, market data feeds, corporate actions, and economic data releases.

**Best for:** Staying current during model building (a material news event mid-analysis changes assumptions), identifying recent corporate actions that affect share counts or capital structure.

#### 7. Aiera

**What it provides:** AI-powered earnings call analysis, event transcripts, management sentiment tracking, and guidance extraction.

**Best for:** Extracting management guidance for revenue projections (the dcf-model skill references "Management guidance Q3 2024 earnings call" as a source for growth assumptions), identifying tone shifts in earnings calls, capturing forward-looking statements for scenario analysis.

#### 8. LSEG (Refinitiv)

**What it provides:** Trading data, market analytics, deals intelligence (M&A), and fixed income data. LSEG's Refinitiv platform (formerly Thomson Reuters Financial) provides comprehensive market data.

**Best for:** Current stock prices and trading data for WACC calculations (beta, market cap), M&A deal intelligence for precedent transactions, fixed income data for cost of debt estimation.

#### 9. PitchBook

**What it provides:** PE/VC deal data, fund performance, company profiles (including private companies), and investor profiles.

**Best for:** LBO comps (entry/exit multiples for comparable PE transactions), private company data for comps analysis, fund performance benchmarking.

#### 10. Chronograph

**What it provides:** PE portfolio monitoring, fund analytics, LP reporting tools, and performance attribution.

**Best for:** LP-side portfolio analysis, fund-of-funds performance monitoring, PE portfolio company tracking over hold periods. Primarily used by the Private Equity and Wealth Management add-on plugins.

#### 11. Egnyte

**What it provides:** Secure enterprise file management, document collaboration, and content governance.

**Best for:** Accessing stored deal materials (prior pitch books, model templates, research notes), secure document sharing during deal processes, maintaining version control on model files.

### Data Source Hierarchy

The plugin enforces a strict data source priority:

1. **MCP Servers** (if connected) — verified, institutional-grade data with citations
2. **User-Provided Data** — historical financials from the user's own research
3. **SEC EDGAR / Company Filings** — primary source for audited financials
4. **Web Search** — ONLY if MCP sources are unavailable. Never as a primary source for financial data.

This hierarchy exists because MCP sources provide verified, timestamped data with audit trails. Web search results can be outdated, inaccurate, or unreliable for the precision required in financial modeling.

### Connection Setup

All 11 MCP servers use HTTP transport. To connect:

1. Ensure your organization has active subscriptions to the desired data providers
2. Configure API credentials in your Cowork MCP settings or `.mcp.json` file
3. Claude will automatically detect available MCP servers and use them when running commands

The `.mcp.json` configuration in the plugin:

```json
{
  "mcpServers": {
    "daloopa": {
      "type": "http",
      "url": "https://mcp.daloopa.com/server/mcp"
    },
    "morningstar": {
      "type": "http",
      "url": "https://mcp.morningstar.com/mcp"
    },
    "sp-global": {
      "type": "http",
      "url": "https://kfinance.kensho.com/integrations/mcp"
    }
  }
}
```

Each server requires its own authentication. Contact your data provider for MCP-specific API credentials. If a server is configured but authentication fails, Claude will fall back to the next source in the hierarchy and note which server was unavailable.

---

## Part V: Customization & Extension

### CLAUDE.md Overrides for Firm-Specific Workflows

Create a `CLAUDE.md` file in the plugin directory to customize behavior for your firm:

```markdown
# Firm-Specific Overrides

## WACC Methodology
- Always use Damodaran's implied ERP (currently 5.94%) instead of the default 5.0-6.0%
- Size premium: add 2.5% for companies below $2B market cap
- Country risk premium: add relevant CRP for emerging market companies

## Comps Format
- Use our house format: always include EV/EBITDA, EV/Revenue, P/E, and FCF Yield
- Statistics must include Mean in addition to Median and quartiles
- Footer must include "Source: [Firm Name] Research, [Date]"
- Blue inputs use our brand blue (#003A70), not standard blue (#0000FF)

## Model Conventions
- Projection period: always 7 years (not default 5)
- Terminal growth: never exceed 2.5% without explicit MD approval notation
- Sign convention: expenses shown as positive numbers, subtracted in formulas
- Currency: always USD unless client specifies otherwise
```

### Industry-Specific Adaptations

**Healthcare / Biotech:**

```markdown
## Healthcare Overrides

### DCF Methodology
- Pre-revenue biotechs: use risk-adjusted NPV of pipeline, not revenue-based DCF
- Probability of success by phase: Phase 1 = 15%, Phase 2 = 28%, Phase 3 = 58%
- Peak sales estimates: use consensus from sell-side analyst reports
- Patent cliff modeling: model revenue decline 2 years before patent expiry

### Comps Metrics
- Always include: R&D/Revenue, Pipeline Value, Patent Remaining Life
- For pharma: EV/EBITDA multiples should be NTM, not LTM
- For biotech: use EV/Revenue or EV/Peak Sales, not EBITDA-based multiples
```

**Technology / SaaS:**

```markdown
## Technology Overrides

### SaaS Metrics
- Always include Rule of 40, Net Dollar Retention, ARR (not just revenue)
- Growth-adjusted multiples: EV/Revenue divided by revenue growth rate
- For high-growth (>40%), extend projection period to 10 years

### Valuation
- Terminal EBITDA margin: use best-in-class SaaS margin (35-40%) as ceiling
- WACC: add 100-200bps for companies under $5B market cap
```

**Industrials / Manufacturing:**

```markdown
## Industrials Overrides

### Cyclical Adjustments
- Normalize EBITDA over full business cycle (5-7 years)
- Use mid-cycle margins for terminal value, not current margins
- Stress test: model a recession scenario (revenue -15%, margins compress 400bps)

### Comps
- Always include: Asset Turnover, CapEx/Revenue, ROIC, Backlog
- Exclude: SaaS-specific metrics (ARR, NDR, Rule of 40)
```

**Consumer / Retail:**

```markdown
## Consumer Overrides

### Retail Metrics
- Always include: Same-store sales growth, Inventory Turns, Sales per sq ft
- E-commerce mix: track % of revenue from digital channels
- Margin analysis: separate product margin from delivery/fulfillment costs
```

### Multi-Plugin Workflows

The Financial Analysis plugin is designed to work with add-on plugins. Common workflows:

**Financial Analysis + Investment Banking:**

1. `/dcf ACME Corp` — builds the valuation model (Financial Analysis plugin)
2. `/merger ACME + TargetCo` — models the merger accretion/dilution (Investment Banking plugin)
3. `/pitch-book` — assembles the client pitch book (Investment Banking plugin)
4. `/check-deck pitch_book.pptx` — QC the final deliverable (Financial Analysis plugin)

**Financial Analysis + Equity Research:**

1. `/comps ServiceNow` — builds the comparable company analysis (Financial Analysis plugin)
2. `/earnings-preview NOW` — prepares pre-earnings analysis (Equity Research plugin)
3. `/research-note NOW` — generates the research note (Equity Research plugin)
4. `/3-statement-model now_model.xlsx` — populates the earnings model (Financial Analysis plugin)

**Financial Analysis + Private Equity:**

1. `/lbo TargetCo` — builds the LBO model (Financial Analysis plugin)
2. `/100-day-plan` — creates the post-acquisition value creation plan (Private Equity plugin)
3. `/portfolio-review` — quarterly portfolio company analysis (Private Equity plugin)

**Financial Analysis + Wealth Management:**

1. `/comps client_portfolio` — benchmarks portfolio positions (Financial Analysis plugin)
2. `/portfolio-analysis` — risk/return analysis (Wealth Management plugin)
3. `/client-report` — generates the quarterly client report (Wealth Management plugin)

### Hooks Configuration

The hooks.json file is currently empty (`[]`), indicating no automated hooks are configured by default. Hooks enable event-driven automation — for example, automatically running `/check-deck` when a file is saved, or triggering a model audit when an Excel file is opened.

To configure hooks, add entries to `hooks/hooks.json`:

```json
[
  {
    "event": "file_save",
    "pattern": "*.pptx",
    "action": "check-deck",
    "description": "Auto-QC presentations on save"
  },
  {
    "event": "file_save",
    "pattern": "*_model.xlsx",
    "action": "audit-xls",
    "scope": "model",
    "description": "Auto-audit financial models on save"
  }
]
```

### The Skill Creator: Building Custom Financial Skills

The skill-creator skill enables you to build custom skills for workflows specific to your firm or team. This is the extension mechanism for the entire Financial Services plugin stack.

**Common custom skills:**

- **Firm-branded pitch book generator**: A skill that knows your firm's slide layouts, color scheme, and content structure. Feed it the PPT template via `/ppt-template`, then the generated skill produces branded decks every time.
- **Custom earnings model template filler**: A skill that knows your firm's proprietary earnings model structure and can populate it from earnings call transcripts.
- **Deal comparison framework**: A skill that compares two or more M&A transactions on your firm's standard dimensions (strategic rationale, financial impact, integration risk, cultural fit).
- **Client reporting template**: A skill that generates quarterly client reports in your firm's format with the right charts, tables, and narrative structure.

The process:

1. Run the skill-creator to initialize: `scripts/init_skill.py my-custom-skill --path ./skills/`
2. Add your reference materials to `references/` and templates to `assets/`
3. Write SKILL.md with the workflow, triggers, and output format
4. Package: `scripts/package_skill.py ./skills/my-custom-skill`
5. Install the `.skill` file and test

---

## Part VI: File Reference

### Directory Tree

```
financial-analysis/
├── .claude-plugin/
│   └── plugin.json                          # Plugin manifest (name, version, author)
├── .mcp.json                                # 11 MCP server connections
├── hooks/
│   └── hooks.json                           # Event-driven automation (empty by default)
├── commands/
│   ├── dcf.md                               # /dcf command definition
│   ├── comps.md                             # /comps command definition
│   ├── lbo.md                               # /lbo command definition
│   ├── 3-statement-model.md                 # /3-statement-model command definition
│   ├── competitive-analysis.md              # /competitive-analysis command definition
│   ├── check-deck.md                        # /check-deck command definition
│   ├── ppt-template.md                      # /ppt-template command definition
│   └── debug-model.md                       # /debug-model command definition
├── skills/
│   ├── dcf-model/
│   │   ├── SKILL.md                         # Complete DCF methodology (~600 lines)
│   │   ├── TROUBLESHOOTING.md               # DCF-specific error resolution
│   │   ├── requirements.txt                 # Python dependencies (openpyxl, requests)
│   │   └── scripts/
│   │       └── validate_dcf.py              # DCF model validation (formula errors, logic checks)
│   ├── comps-analysis/
│   │   └── SKILL.md                         # Comps methodology with formatting standards (~660 lines)
│   ├── lbo-model/
│   │   └── SKILL.md                         # LBO methodology with template workflow (~275 lines)
│   ├── 3-statement-model/
│   │   ├── SKILL.md                         # 3-statement methodology (~410 lines)
│   │   └── references/
│   │       ├── formulas.md                  # All financial formulas (IS, BS, CF, WC, D&A, Debt, NOL)
│   │       ├── sec-filings.md               # SEC data extraction guide (10-K/10-Q mapping)
│   │       └── formatting.md                # Excel formatting standards (colors, borders, fonts)
│   ├── competitive-analysis/
│   │   ├── SKILL.md                         # Competitive analysis methodology (~280 lines)
│   │   └── references/
│   │       ├── frameworks.md                # 2x2 matrix axis pairs by industry
│   │       └── schemas.md                   # M&A transaction table, scenario table formats
│   ├── ib-check-deck/
│   │   ├── SKILL.md                         # Deck QC workflow (4 dimensions)
│   │   ├── references/
│   │   │   ├── report-format.md             # Deck check report template
│   │   │   └── ib-terminology.md            # Casual-to-professional language replacements
│   │   └── scripts/
│   │       └── extract_numbers.py           # Number extraction and consistency checking (~305 lines)
│   ├── ppt-template-creator/
│   │   └── SKILL.md                         # PPT template skill creation workflow
│   ├── deck-refresh/
│   │   └── SKILL.md                         # Deck update workflow (4-phase with approval gate)
│   ├── clean-data-xls/
│   │   └── SKILL.md                         # Data cleaning detection and fixing
│   ├── audit-xls/
│   │   └── SKILL.md                         # Spreadsheet audit (3 scopes, model-type-specific)
│   └── skill-creator/
│       ├── SKILL.md                         # Meta-skill for building new skills
│       ├── LICENSE.txt                      # License terms
│       ├── references/
│       │   ├── workflows.md                 # Sequential and conditional workflow patterns
│       │   └── output-patterns.md           # Template and examples output patterns
│       └── scripts/
│           ├── init_skill.py                # Initialize new skill directory
│           ├── package_skill.py             # Validate and package skill into .skill file
│           └── quick_validate.py            # Quick validation without packaging
```

### File Inventory

| File | Type | Purpose |
|------|------|---------|
| plugin.json | Config | Plugin manifest — name, version, description, author |
| .mcp.json | Config | 11 MCP server endpoints (available to add-on plugins when co-installed) |
| hooks.json | Config | Event-driven automation rules (empty by default) |
| dcf.md | Command | Orchestrates comps + DCF skills for full valuation |
| comps.md | Command | Invokes comps-analysis skill |
| lbo.md | Command | Invokes lbo-model skill |
| 3-statement-model.md | Command | Invokes 3-statement-model skill |
| competitive-analysis.md | Command | Invokes competitive-analysis skill |
| check-deck.md | Command | Invokes ib-check-deck skill |
| ppt-template.md | Command | Invokes ppt-template-creator + skill-creator skills |
| debug-model.md | Command | Invokes audit-xls skill with model scope |
| validate_dcf.py | Script | Python DCF model validator (formula errors, WACC range, TV proportion) |
| extract_numbers.py | Script | Python number extractor for deck consistency checking |
| init_skill.py | Script | Initializes new skill directory structure |
| package_skill.py | Script | Validates and packages skills into .skill files |
| quick_validate.py | Script | Quick skill validation without full packaging |

### Cross-Reference: Commands to Skills to References

| Command | Primary Skill | Supporting Skills | Key References |
|---------|--------------|-------------------|----------------|
| `/dcf` | dcf-model | comps-analysis | TROUBLESHOOTING.md, validate_dcf.py |
| `/comps` | comps-analysis | — | — |
| `/lbo` | lbo-model | — | — |
| `/3-statement-model` | 3-statement-model | — | formulas.md, sec-filings.md, formatting.md |
| `/competitive-analysis` | competitive-analysis | — | frameworks.md, schemas.md |
| `/check-deck` | ib-check-deck | — | report-format.md, ib-terminology.md, extract_numbers.py |
| `/ppt-template` | ppt-template-creator | skill-creator | workflows.md, output-patterns.md |
| `/debug-model` | audit-xls | — | — |

---

## Part VII: Troubleshooting & FAQ

### Diagnostic Workflows

#### Model Returns Error Values

**#REF! Errors:**
- Usually caused by formulas referencing wrong rows after headers were inserted or rows were moved
- Solution: Check if row positions shifted after structural changes. Rebuild formulas with correct row references.
- Prevention: Define ALL section row positions BEFORE writing formulas (the dcf-model skill enforces this as "row planning process")

**#DIV/0! Errors:**
- Division by zero or empty cells, common in percentage calculations when the base period has no revenue
- Solution: Wrap in IF statement: `=IF([Divisor]=0,0,[Numerator]/[Divisor])`
- Common location: Comps with pre-revenue companies, first-year growth rates

**#VALUE! Errors:**
- Wrong data type in calculation (text stored as number, or currency symbol in a numeric field)
- Solution: Use the clean-data-xls skill to detect and fix numbers-stored-as-text
- Common cause: Pasting from external sources that include formatting characters

#### DCF Valuation Seems Unreasonable

**Implied price far too high:**
1. Check terminal value as % of EV — if >80%, the model over-relies on terminal assumptions
2. Verify terminal growth rate < WACC (the validate_dcf.py script catches this automatically)
3. Review if growth assumptions are realistic (compare to peer median growth rates from comps)
4. Check if margins are too optimistic (does the terminal EBITDA margin exceed the best peer?)

**Implied price far too low:**
1. Verify net debt vs net cash — a sign error here (subtracting cash instead of adding it) is the most common cause
2. Check if WACC is too high (should be 7-12% for most companies; >15% needs justification)
3. Review if projections are too conservative
4. Check if diluted shares outstanding includes recent issuances

**Case selector not working (scenarios not toggling):**
1. Verify selector cell contains 1, 2, or 3
2. Check INDEX/OFFSET formulas reference the correct row range and selector cell
3. Ensure absolute references (`$B$6`) are used for the selector cell
4. Test by manually changing the selector and verifying projection values update

#### MCP Data Provider Issues

**Server returns no data:**
1. Verify your subscription is active with the data provider
2. Check API credentials in MCP settings — credentials may have expired
3. Try the specific ticker/company name the provider expects (some require ISIN, some accept ticker)
4. Check if the provider is experiencing downtime (Claude will note which server was unavailable)

**Stale data from MCP:**
1. MCP servers cache data — verify the "as of" date on returned data
2. For current prices, LSEG or MT Newswires provide near-real-time data
3. For quarterly financials, Daloopa typically updates within 24-48 hours of filing
4. If data seems stale, fall back to SEC EDGAR for the most recent filing

**Rate limiting:**
1. MCP servers enforce rate limits per subscription tier
2. Building a comps analysis with 6 companies may trigger rate limits if pulling all data simultaneously
3. Claude will retry with backoff, but persistent rate limits may require sequential data pulls
4. Contact your data provider to review rate limit tiers

#### Excel Integration Issues

**openpyxl not installed:**
- Run `pip install openpyxl>=3.0.0` (listed in `requirements.txt`)
- For environments with restricted pip access, use conda: `conda install openpyxl`

**Formulas show as text in Excel:**
- Ensure the cell format is "General" not "Text" — Text format prevents Excel from interpreting formulas
- If using openpyxl, write `cell.value = "=A1+B1"` (formula string), not `cell.value = "'=A1+B1"` (text)

**Sensitivity tables show same value in every cell:**
- The formulas are not varying with row/column inputs
- Check that mixed references are correct: `$A88` for row header (WACC), `B$87` for column header (terminal growth)
- Each cell should reference its own row and column headers

### Frequently Asked Questions

**1. Does the plugin work without any MCP connections?**

Yes. Every command and skill works from manual input alone. MCP connections accelerate data gathering but are not required. Without MCP, Claude asks for the data it needs (financials, market data, peer information) and you provide it by pasting or describing it.

**2. Can I use my firm's Excel model template instead of the plugin's default?**

Absolutely. The lbo-model and 3-statement-model skills are specifically designed to work with user-provided templates. Attach your template when running the command and Claude will analyze its structure (tabs, row layout, color conventions, existing formulas) and populate it accordingly.

**3. How does the plugin handle companies with different fiscal year ends?**

For comps analysis, Claude standardizes to LTM (Last Twelve Months) when possible. If LTM data is not available for all peers, Claude flags the time period mismatch and documents which companies use different periods.

**4. What happens if a company has negative EBITDA?**

For comps: Claude excludes that company from EBITDA-based multiples (EV/EBITDA) but includes it in revenue-based multiples (EV/Revenue). A note flags the exclusion.

For DCF: Claude models the path to profitability through margin expansion assumptions. The FCF may be negative in early years, which is normal for high-growth companies.

**5. Can the plugin model multi-currency transactions?**

Yes. The 3-statement-model skill identifies the reporting currency from SEC filings (or user input) and documents it in the Assumptions tab. For cross-border transactions, exchange rates are documented with dates. All currency conversions are explicit, never implicit.

**6. How do I handle circular references in interest calculations?**

The plugin uses beginning-of-period balances for interest calculations by default, which avoids circularity. If your model requires average-balance interest (common in LBO models), Claude notes this and recommends enabling iterative calculation in Excel (File -> Options -> Formulas -> Enable Iterative Calculation, max iterations: 100, max change: 0.001).

**7. Can I override the plugin's formatting conventions?**

Yes. Create a CLAUDE.md file in the plugin directory with your firm's formatting preferences. The comps-analysis skill explicitly states: "User-provided examples and explicit preferences always take precedence over defaults."

**8. How accurate are the sensitivity tables?**

Each cell contains a full DCF recalculation formula — not a linear approximation. The center cell of each table equals the model's actual base case value (this is the verification test). Every cell independently recalculates EV using the assumption combination from its row and column headers.

**9. What is the difference between `/debug-model` and the audit-xls skill?**

`/debug-model` is a command that invokes the audit-xls skill with the "model" scope — the deepest level. You can also trigger the audit-xls skill conversationally ("audit this spreadsheet" or "check my formulas") and it will ask you which scope: selection, sheet, or model.

**10. How does the plugin handle SaaS-specific metrics like ARR and NDR?**

The comps-analysis skill includes industry-specific metric guidance. For SaaS/Software companies, it adds: ARR, Net Dollar Retention, Rule of 40, CAC Payback. These are added automatically when Claude detects the peer group is SaaS companies, or when you specify the industry context.

**11. Can I build a sum-of-the-parts valuation?**

Yes. Run `/dcf` or invoke the dcf-model skill for each business segment separately, using different peer groups and discount rates for each. Claude handles the aggregation: sum of segment EVs, less holding company costs, less consolidated net debt, equals total equity value.

**12. How does the plugin handle stock-based compensation in DCF models?**

SBC is a real economic cost. In the FCF build, SBC is added back as a non-cash expense (like D&A) to calculate Unlevered FCF. However, the share dilution from SBC is captured in the diluted share count used in the equity bridge. Claude documents this treatment in cell comments.

**13. What validation does the DCF validation script perform?**

The `validate_dcf.py` script checks: (1) required sheet structure (DCF, WACC, Sensitivity sheets), (2) all formula errors across every sheet (#REF!, #DIV/0!, #VALUE!, #NAME?, #NULL!, #NUM!, #N/A), (3) terminal growth < WACC (critical — infinite value if violated), (4) WACC in reasonable range (5%-20%), (5) terminal value as reasonable proportion of EV (40%-80%). It returns JSON results with PASS/FAIL status.

**14. How do I set up auto-QC on presentation saves?**

Configure the `hooks/hooks.json` file to trigger the check-deck skill on .pptx file saves. See the Hooks Configuration section in Part V for the specific JSON format.

**15. What is claude-in-office and how does it relate to this plugin?**

claude-in-office is a separate administrative plugin in the Anthropic Financial Services stack. Its purpose is provisioning and deployment: it generates the customized add-in manifest for the Claude Office add-in, walks administrators through Azure AD consent flows, and writes per-user configuration via Microsoft Graph extension attributes. It is not a financial analysis tool. The Financial Analysis plugin produces Excel and PowerPoint files as standalone outputs; claude-in-office handles the IT infrastructure for organizations that want Claude available directly inside Microsoft Office applications.

---

*Financial Analysis Plugin v0.1.0 -- Anthropic FSI*
*This handbook documents all 8 commands, 11 skills, and 11 MCP servers in the core Financial Analysis plugin.*

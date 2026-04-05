# Equity Research Handbook

**The Definitive Guide to the Claude Cowork Equity Research Plugin**

---

**Plugin Name:** equity-research
**Version:** 0.1.0
**Author:** Anthropic FSI
**Description:** Equity research tools: earnings analysis, initiating coverage reports, and research workflows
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

### What Is the Equity Research Plugin?

The Equity Research plugin transforms Claude into a specialized assistant for equity research professionals. It provides structured workflows for the core deliverables that define the sell-side and buy-side research process: initiating coverage reports, quarterly earnings analysis, morning meeting notes, investment thesis tracking, earnings previews, financial model updates, idea generation screens, sector overviews, and catalyst calendars.

This is not a generic financial chatbot. It is a workflow tool for analysts, portfolio managers, and research teams who produce institutional-quality research under unforgiving deadlines. Every skill embeds the domain standards of firms like JPMorgan, Goldman Sachs, and Morgan Stanley -- from the specific structure of a Page 1 investment summary to the citation requirements for SEC filings and earnings transcripts. The plugin understands that a morning note must be readable in two minutes, that an earnings update must ship within 24-48 hours of a print, and that an initiating coverage report is a 30-50 page deliverable with 25-35 embedded charts and 12-20 financial tables.

The plugin is part of the Anthropic Financial Services Plugins marketplace and is designed to complement the financial-analysis plugin, whose MCP server connections for market data, financial databases, and document generation tools become available when both plugins are installed.

### Business Problems Solved

**For Senior Analysts / Sector Leads:**

- **Morning note preparation that compounds across coverage universes.** A senior analyst covering 15-20 names must scan overnight earnings, pre-market moves, competitor analyst notes, macro data, and sector ETF performance every morning before 7:00 AM. That is 60-90 minutes of fragmented information gathering for a deliverable that must fit on one page and lead with an opinion. The morning-note skill aggregates overnight developments, structures them into the standard morning note format (Top Call, Overnight Developments, Key Events, Trade Ideas), and forces the critical discipline of leading with a view rather than summarizing news. Analysts using structured morning note workflows report cutting preparation time from 75 minutes to 20 minutes while producing consistently more actionable output.

- **Coverage universe management across earnings seasons.** During peak earnings season, a senior analyst covering 15 names may have 8-10 companies reporting in a two-week window. Each requires a pre-earnings preview (consensus estimates, key metrics to watch, scenario analysis), a rapid post-earnings analysis (beat/miss quantification, thesis impact, estimate revisions), and a model update -- all while maintaining the morning note cadence and fielding client calls. The plugin's earnings-preview, earnings-analysis, and model-update skills work as an integrated pipeline: the preview frames the metrics that matter, the analysis evaluates results against that framework, and the model update plugs actuals and revises forward estimates systematically.

- **Thesis drift on long-held positions.** When you have covered a stock for three years, the thesis evolves gradually through quarterly updates, management commentary, and competitive developments. Without structured tracking, the original thesis rationale gets lost, disconfirming evidence gets rationalized, and position sizing disconnects from conviction. The thesis-tracker skill maintains a falsifiable thesis with scored pillars, a running log of confirming and disconfirming data points, and a conviction rating that forces regular reassessment. Portfolio reviews become evidence-based rather than narrative-based.

**For Junior Analysts:**

- **Earnings model updates that take all day.** After a company reports, the junior analyst's first task is plugging actuals into the model, reconciling segment detail, updating forward estimates, and recalculating the price target. For a complex multi-segment company, this is 4-6 hours of detail work before the senior analyst can begin writing the note. The model-update skill structures this process: identify what changed, plug new data with clear old-versus-new comparisons, revise forward estimates with documented assumption changes, and recalculate valuation impact. What previously took a full day becomes a 2-hour structured exercise.

- **Initiating coverage reports that define career trajectories.** An initiation report is the most comprehensive and career-defining deliverable a junior analyst produces. It requires 30-50 pages of institutional-quality analysis, 25-35 charts, 12-20 financial tables, a fully built 6-tab Excel model, and a defensible price target grounded in DCF and comparable company analysis. The initiating-coverage skill breaks this into five sequential tasks with explicit prerequisites, quality checklists, and deliverable specifications: company research (6,000-8,000 words), financial modeling (6 essential Excel tabs), valuation analysis (DCF with sensitivity tables, comps with statistical summary), chart generation (25-35 professional charts at 300 DPI), and final report assembly. Each task produces a verified deliverable before the next begins.

- **Sector overview reports for client meetings.** When a PM asks for "a quick overview of the industrial software space" ahead of a client meeting, "quick" means a day of work: market sizing, competitive landscape mapping, valuation context, key trend identification, and investment implications. The sector-overview skill structures this into a repeatable workflow with defined sections and output formats, reducing a full-day project to a 3-4 hour structured exercise.

**For Portfolio Managers:**

- **Thesis tracking across dozens of positions.** A PM running a concentrated portfolio of 30-40 names needs a systematic way to assess whether each position's thesis is intact, weakening, or strengthening. Quarterly reviews become 2-3 day exercises of reviewing each analyst's latest notes and trying to synthesize conviction levels. The thesis-tracker skill maintains machine-readable thesis scorecards with pillar-by-pillar status tracking, enabling portfolio-level thesis reviews in hours rather than days.

- **Catalyst monitoring that catches what calendars miss.** Standard earnings calendars cover reporting dates, but the catalysts that move stocks include FDA decisions, contract renewals, management transitions, activist involvement, lockup expirations, industry data releases, and macro events. The catalyst-calendar skill builds comprehensive catalyst calendars with impact assessments, positioning implications, and weekly preview summaries that integrate company-specific, industry, and macro events into a single prioritized view.

- **Idea generation beyond the coverage universe.** When a PM wants new long or short ideas in a specific style (value, growth, quality, special situation), the traditional approach is asking each analyst for their best idea. The idea-generation skill runs systematic screens -- quantitative filters for valuation, growth, quality, and momentum metrics combined with thematic sweeps for structural opportunities -- producing a shortlist of 5-10 candidates with standardized one-page summaries that enable apples-to-apples comparison.

**For Research Sales:**

- **Client-ready earnings summaries on tight timelines.** When a coverage company reports after hours, the sales desk needs a distributable summary before the Asia open. The earnings-analysis skill produces an 8-12 page earnings update in the institutional format clients expect: Page 1 summary with rating and price target, detailed results analysis, updated estimates with old-versus-new comparison, and thesis impact assessment -- complete with charts, tables, and source citations.

- **Pre-earnings positioning notes for client calls.** Before a major earnings report, sales teams need a one-page preview they can use to frame conversations with clients: consensus estimates, key metrics to watch, bull/base/bear scenarios with stock price implications, and a catalyst checklist. The earnings-preview skill produces exactly this format, grounded in current consensus data rather than stale training knowledge.

### Prerequisites

The Equity Research plugin works best alongside the **financial-analysis** plugin from the Anthropic Financial Services Plugins marketplace. The financial-analysis plugin provides MCP server connections for market data retrieval, financial database access, and document generation capabilities (DOCX, XLSX) that enhance the equity research workflows.

If you install the equity-research plugin without the financial-analysis plugin, all commands and skills still work -- you provide financial data via file upload, paste, or manual input rather than having it retrieved automatically. The financial-analysis plugin is a recommended companion for live data access, not a hard prerequisite.

### Installation

**Cowork (recommended):** Open **Plugin Settings** in the Cowork desktop app, navigate to the **Anthropic Financial Services Plugins** section, and install **equity-research**. If the financial-analysis plugin is not already installed, Cowork will suggest installing it as a recommended companion for live data access. The plugin activates immediately either way.

**Claude Code CLI (alternative):** If you are using Claude Code in the terminal, install with:

```bash
claude plugins add anthropics/financial-services-plugins equity-research
```

For live data access, also install the recommended financial-analysis companion plugin:

```bash
claude plugins add anthropics/financial-services-plugins financial-analysis
```

### First Walkthrough: Running an Earnings Preview

Let's start with a practical scenario that demonstrates the plugin's value in under five minutes.

**The Situation:** You cover enterprise software. Salesforce reports earnings tomorrow after the close. Your PM wants a one-page preview for the morning meeting.

**Step 1:** Type:

```
/earnings-preview CRM
```

**Step 2:** Claude loads the earnings-preview skill and begins gathering context:
- Identifies Salesforce (CRM) and the upcoming reporting quarter
- Searches for current consensus estimates (revenue, EPS, key segment metrics)
- Finds the earnings date and time (after hours)
- Reviews prior quarter commentary and guidance

**Step 3:** Claude builds the key metrics framework specific to enterprise SaaS:
- Revenue vs. consensus (total and by cloud: Sales Cloud, Service Cloud, Platform, Data Cloud, Marketing)
- Subscription and support revenue growth
- Current remaining performance obligations (cRPO) growth -- the metric the buy-side watches most closely
- Operating margin trajectory and free cash flow margin
- Forward guidance vs. consensus for next quarter and full year

**Step 4:** Claude constructs three scenarios:

```
| Scenario | Revenue    | EPS     | cRPO Growth | Key Driver                    | Stock Reaction |
|----------|-----------|---------|-------------|-------------------------------|----------------|
| Bull     | $9.55B    | $2.48   | +12%        | Data Cloud acceleration,      | +5-8%          |
|          |           |         |             | FY26 guidance raised          |                |
| Base     | $9.44B    | $2.44   | +10%        | In-line print, guidance       | -1% to +2%     |
|          |           |         |             | maintained                    |                |
| Bear     | $9.30B    | $2.38   | +7%         | Macro headwinds, elongated    | -6-10%         |
|          |           |         |             | sales cycles, guidance cut    |                |
```

**Step 5:** Claude delivers a one-page earnings preview with:
- Company, quarter, earnings date (after hours)
- Consensus estimates table with source date
- Key metrics to watch, ranked by importance (cRPO growth first, then margins, then Data Cloud)
- Bull/base/bear scenario table with stock price implications
- Catalyst checklist: three things that will determine the stock's reaction
- Trading setup: recent stock performance and options-implied move

Total time: approximately 3-4 minutes. You review, add your own color on what the buy-side whisper numbers are, and it's ready for the morning meeting.

### Component Architecture

The Equity Research plugin has three types of components:

**1. Commands (User-Triggered Workflows)**

Commands are structured workflows you invoke with a slash. Each follows a defined process: gather context, apply domain expertise, retrieve data from connected tools when available, and produce a specific deliverable. The plugin provides nine commands.

**2. Skills (Domain Knowledge Engines)**

Skills are packages of institutional equity research knowledge -- analytical frameworks, report templates, quality checklists, and workflow definitions -- that Claude loads when conversation context matches their trigger patterns. Some skills power commands directly; others activate as background expertise when you discuss relevant topics. The plugin provides nine skills, several with extensive reference documentation.

**3. MCP Servers (Available via Financial-Analysis Plugin)**

The equity-research plugin does not define its own MCP servers. When both plugins are installed, the financial-analysis plugin's 11 data connections -- covering market data feeds, financial databases, news, transcripts, and document storage -- become available to all equity research workflows. This architectural decision means configuring data connectivity once in the financial-analysis plugin benefits all companion plugins automatically.

---

## Part II: Commands Reference

### Overview of Commands

The Equity Research plugin provides nine commands covering the full research workflow from idea generation through earnings analysis:

| Command | Primary Use Case | Typical Output |
|---------|-----------------|----------------|
| `/morning-note` | Draft daily morning meeting note | One-page note: Top Call, Developments, Events, Trade Ideas |
| `/thesis` | Create or update investment thesis | Thesis scorecard with pillars, data log, conviction rating |
| `/initiate` | Create initiating coverage report | 30-50 page report via 5-task workflow |
| `/sector` | Create sector overview report | Industry landscape with sizing, competitive dynamics, implications |
| `/model-update` | Update financial model with new data | Updated estimates with old vs. new, valuation impact |
| `/earnings-preview` | Build pre-earnings preview | One-page preview: estimates, scenarios, catalyst checklist |
| `/earnings` | Analyze quarterly earnings | 8-12 page earnings update report with charts and tables |
| `/catalysts` | View or update catalyst calendar | Calendar with impact ratings, weekly preview, positioning notes |
| `/screen` | Run stock screen or generate ideas | Shortlist of 5-10 ideas with one-page summaries |

---

### Command: `/morning-note`

**Syntax:** `/morning-note`

**Description:** Draft a concise morning meeting note covering overnight developments, earnings reactions, and trade ideas across the coverage universe. Designed for the 7:00 AM morning meeting format -- tight, opinionated, and actionable.

**What It Produces:**
- Top Call: The single most important development and why it matters
- Overnight / Pre-Market Developments: One-line summaries with analyst view for each coverage name with news
- Key Events Today: Scheduled events with times and expectations
- Trade Ideas: Long/short ideas with thesis and risk

**Required Inputs:** None required if market data connections are active. Otherwise, describe overnight developments and coverage universe.

**Business Scenario:**

Sarah is a senior healthcare analyst covering 18 managed care and hospital names. It is 6:15 AM. UnitedHealth (UNH) reported a pre-market earnings beat, Humana (HUM) pre-announced weak Medicare Advantage enrollment, and CMS released preliminary 2026 rate notices overnight.

She runs `/morning-note` and Claude produces:

```
April 5, 2026 Morning Note -- S. Chen
Healthcare Services

TOP CALL: CMS 2026 Rate Notice More Favorable Than Expected -- Positive for MA-Heavy Names
CMS preliminary 2026 Medicare Advantage rates imply a +3.8% aggregate increase vs. Street
expectation of +2.5-3.0%. This is materially positive for Humana (70% MA exposure) and
Centene (35% MA). Maintain OW on both; raises FY27 earnings visibility. Note: final rates
due April 7 -- preliminary has historically been within 50bps of final.

OVERNIGHT / PRE-MARKET DEVELOPMENTS
- UNH: Q1 beat -- Revenue $99.8B vs. $98.5B consensus, EPS $7.29 vs. $7.05. Optum Health
  growth +14% drove the beat. Guidance raised. Stock +3% pre-market. Maintain OW, PT $620.
- HUM: Pre-announced weak Q1 MA enrollment -- net adds 180K vs. 250K expected. Star ratings
  pressure continues. Stock -4% pre-market. This was expected; maintain Neutral.
- CMS: 2026 preliminary rate notice (see Top Call above)

KEY EVENTS TODAY
- 8:30 AM: UNH earnings call -- focus on Optum margin outlook and 2026 MA positioning
- 10:00 AM: HCA investor day -- watch for 2026 volume and pricing commentary
- 2:00 PM: CBO healthcare spending projections release

TRADE IDEAS
- Long HUM on pullback: If stock trades below $310 on enrollment miss, attractive entry given
  +3.8% rate notice tailwind for FY27. Risk: Star ratings decline further, but rate increase
  provides significant offset.
```

**Pro Tips:**
- Run at the same time every morning to build a consistent routine. The best morning notes are habitual.
- Lead with your view, not with news. "UNH beat" is a headline; "UNH beat driven by Optum Health strength validates our OW thesis" is analysis.
- "No news" is a valid morning note. Saying "nothing material overnight, maintaining positioning" is more useful than fabricating content.
- Distinguish between actionable events (earnings, M&A, regulatory) and noise. Not every analyst note from a competitor deserves a mention.

---

### Command: `/thesis`

**Syntax:** `/thesis [company ticker]`

**Description:** Create a new investment thesis or update an existing one with new data points. Maintains a structured, falsifiable thesis with scored pillars, a running data log, and conviction tracking.

**What It Produces:**
- New thesis: Structured thesis statement, 3-5 key pillars, 3-5 risks, catalysts, target price, stop-loss trigger
- Thesis update: Data point logged, pillar-by-pillar impact assessment, updated conviction level, recommended action

**Required Inputs:** Company ticker. If omitted, Claude asks which position to review.

**Example -- Creating a New Thesis:**

```
/thesis SHOP
```

Claude produces:

```
INVESTMENT THESIS: SHOPIFY (SHOP) -- LONG

Thesis Statement: Long SHOP -- operating leverage inflection as platform revenue mix
shifts from subscriptions to merchant solutions, driving 400bps of margin expansion
over FY26-FY28 while maintaining 20%+ revenue growth.

KEY PILLARS
| # | Pillar                              | Status    | Conviction |
|---|-------------------------------------|-----------|------------|
| 1 | Merchant solutions revenue growth   | On track  | High       |
|   | >25% driven by Shopify Payments,    |           |            |
|   | Capital, and Fulfillment            |           |            |
| 2 | Gross margin expansion to 52-54%    | Early     | Medium     |
|   | from infrastructure optimization    |           |            |
| 3 | International GMV growth >30% as    | On track  | High       |
|   | enterprise merchants adopt platform |           |            |
| 4 | Operating margin path to 18-20%     | Pending   | Medium     |
|   | by FY28 (from 12% today)            |           |            |

KEY RISKS
1. Enterprise competition from Salesforce Commerce Cloud and Adobe Commerce
2. Macro sensitivity -- discretionary consumer spend weakness reduces GMV
3. Payments take rate compression from competitive pressure
4. International execution risk in markets with dominant local platforms

CATALYSTS
| Date      | Event                    | Expected Impact |
|-----------|--------------------------|-----------------|
| Q2 2026   | Shopify Editions release  | Product catalyst -- new enterprise features |
| Q3 2026   | Holiday season setup      | GMV acceleration if consumer holds |
| FY26 end  | FY26 operating margin     | Proof point for margin expansion thesis |

Target Price: $115 (25x FY27E EPS of $4.60)
Stop-Loss Trigger: Merchant solutions growth below 15% for two consecutive quarters
Overall Conviction: MEDIUM-HIGH
```

**Example -- Updating an Existing Thesis:**

```
/thesis SHOP
> Shopify just reported Q1 -- merchant solutions grew 28% and operating margin hit 14%
```

Claude logs the data point and updates the scorecard:

```
THESIS UPDATE LOG -- SHOPIFY (SHOP)

Date: April 5, 2026
Data Point: Q1 FY26 earnings -- merchant solutions revenue +28% YoY, operating margin 14.2%

PILLAR IMPACT ASSESSMENT
Pillar 1 (Merchant solutions >25%): STRENGTHENED -- 28% growth exceeds our 25% threshold
Pillar 2 (Gross margin to 52-54%): STRENGTHENED -- gross margin expanded 180bps YoY to 51.8%
Pillar 4 (Operating margin path): STRENGTHENED -- 14.2% vs. our model of 13.5%, ahead of plan

Action: No change -- maintain Long position
Updated Conviction: HIGH (upgraded from Medium-High)
Note: Q1 operating margin trajectory puts FY28 target of 18-20% well within reach
```

---

### Command: `/initiate`

**Syntax:** `/initiate [company ticker]`

**Description:** Create an institutional-quality initiating coverage report through a structured 5-task workflow. This is the most comprehensive command in the plugin and produces the flagship deliverable of equity research.

**What It Produces:**
A 30-50 page DOCX report with 25-35 embedded charts, 12-20 financial tables, a 6-tab Excel financial model, and a defensible price target. Tasks must be executed individually with verified prerequisites:

| Task | Name | Output | Prerequisites |
|------|------|--------|--------------|
| 1 | Company Research | 6-8K word research document | Ticker only |
| 2 | Financial Modeling | Excel model (6 tabs) | Financial data access |
| 3 | Valuation Analysis | Valuation + price target | Task 2 model |
| 4 | Chart Generation | 25-35 PNG/JPG charts | Tasks 1, 2, 3 |
| 5 | Report Assembly | 30-50 page DOCX | Tasks 1, 2, 3, 4 |

**Important:** This command operates in single-task mode. When you run `/initiate TSLA`, Claude asks which task to start with. You complete one task, review the output, then explicitly request the next. Tasks 1 and 2 can run in parallel; Tasks 3-5 have strict sequential dependencies.

**Business Scenario -- Initiating on a New Coverage Name:**

Your head of research assigns you to initiate coverage on Palantir Technologies (PLTR). You have three weeks.

**Week 1: Research and Modeling (Tasks 1 and 2)**

```
/initiate PLTR
```

Claude presents the 5-task workflow and asks which task to start with. You begin with Task 1:

```
Do Task 1 for Palantir
```

Claude loads the detailed company research workflow and produces a 6,000-8,000 word research document covering:
- Company overview (business model, revenue streams, how Palantir makes money)
- Company history (founding, government origins, commercial pivot, IPO)
- Management team (3-4 executive bios at 300-400 words each)
- Products and services (Gotham, Foundry, AIP, Apollo)
- Customers and go-to-market (government vs. commercial split)
- Industry overview (data analytics and AI platform market)
- Competitive landscape (5-10 competitors: Databricks, Snowflake, C3.ai, etc.)
- Market opportunity and TAM sizing
- Risk assessment (8-12 risks across company, industry, financial, and macro categories)

Output: `Palantir_Research_Document_2026-04-05.md`

In parallel, you start Task 2:

```
Do Task 2 for Palantir
```

Claude builds a comprehensive Excel financial model with 6 tabs: Revenue Model (product and geography breakdown), Income Statement (40-50 line items), Cash Flow Statement, Balance Sheet, Scenarios (Bull/Base/Bear), and DCF Inputs.

Output: `Palantir_Financial_Model_2026-04-05.xlsx`

**Week 2: Valuation and Charts (Tasks 3 and 4)**

With the model complete, you run Task 3:

```
Do Task 3 for Palantir
```

Claude performs DCF analysis (with WACC calculation, terminal value, and two-way sensitivity tables), comparable company analysis (5-10 peers with statistical summary including max/75th/median/25th/min), and precedent transactions analysis. Output includes a price target, recommendation, key catalysts, and key risks.

Then Task 4:

```
Do Task 4 for Palantir
```

Claude generates 25-35 professional charts at 300 DPI -- revenue by product (stacked area), revenue by geography (stacked bar), DCF sensitivity heatmap, valuation football field, plus 21+ additional charts covering company timeline, org structure, margin evolution, scenario comparison, trading comps scatter, and more.

**Week 3: Report Assembly (Task 5)**

```
Do Task 5 for Palantir
```

Claude assembles all previous outputs into a 30-50 page institutional-quality DOCX report with proper formatting, embedded charts every 200-300 words, comprehensive financial tables, clickable hyperlinks to SEC filings and earnings transcripts, and a Page 1 investment summary in the standard initiating coverage format.

Output: `Palantir_Initiation_Report_2026-04-05.docx`

---

### Command: `/sector`

**Syntax:** `/sector [sector or industry]`

**Description:** Create a sector overview report covering market sizing, competitive dynamics, key trends, valuation context, and investment implications. Suitable for client distribution, internal knowledge building, or pitch material.

**What It Produces:**
- Market overview: TAM sizing with methodology, historical and projected growth, segmentation
- Industry structure: Fragmentation, value chain, business models, barriers to entry
- Competitive landscape: Top 5-10 players with profiles, positioning, and valuation snapshots
- Key trends: Secular tailwinds, headwinds, technology disruption vectors, regulatory developments
- Investment implications: Best risk/reward opportunities, thematic expressions, key debates

**Required Inputs:** Sector or industry name. If omitted, Claude asks which industry to cover.

**Example:**

```
/sector enterprise AI infrastructure
```

Claude produces a sector report with market sizing ($87B TAM growing at 28% CAGR), competitive maps (NVIDIA, AMD, Broadcom for chips; AWS, Azure, GCP for cloud; Databricks, Snowflake, Palantir for platforms), and a valuation comparison table showing where each company trades relative to growth and margins. The report identifies three investable themes: inference cost deflation beneficiaries, sovereign AI infrastructure buildout, and enterprise AI platform consolidation.

---

### Command: `/model-update`

**Syntax:** `/model-update [company ticker]`

**Description:** Update a financial model with new data -- quarterly earnings actuals, management guidance changes, macro assumption revisions, or event-driven adjustments.

**What It Produces:**
- Update trigger identification (earnings, guidance, estimate revision, macro, event)
- Old vs. new data comparison table (prior estimate, actual, delta, notes)
- Revised forward estimates with documented assumption changes
- Valuation impact assessment (updated DCF, price target, rating)
- One-paragraph estimate change summary

**Required Inputs:** Company ticker and the nature of the update. If not specified, Claude asks what changed.

**Example:**

```
/model-update MSFT
> Q3 FY26 earnings just reported -- revenue $65.2B vs $64.1B estimate, cloud beat by $800M
```

Claude produces:

```
MODEL UPDATE: MICROSOFT (MSFT) -- Q3 FY26 ACTUALS

RESULTS vs. ESTIMATES
| Line Item          | Prior Est  | Actual   | Delta    | Notes                    |
|--------------------|-----------|----------|----------|--------------------------|
| Revenue            | $64.1B    | $65.2B   | +$1.1B   | Beat driven by Azure     |
| Azure Revenue      | $28.5B    | $29.3B   | +$800M   | AI services acceleration |
| Gross Margin       | 69.8%     | 70.4%    | +60bps   | Mix shift to higher-margin|
| Operating Income   | $28.2B    | $29.1B   | +$900M   | Operating leverage       |
| EPS (Adjusted)     | $3.22     | $3.38    | +$0.16   | Beat on revenue + margin |

REVISED FORWARD ESTIMATES
| Metric             | Old FY26E | New FY26E | Change  | Old FY27E | New FY27E | Change  |
|--------------------|----------|----------|---------|----------|----------|---------|
| Revenue ($B)       | $256.8   | $259.4   | +1.0%   | $289.5   | $294.2   | +1.6%   |
| EPS (Adjusted)     | $13.15   | $13.52   | +2.8%   | $15.20   | $15.65   | +3.0%   |

Reason: Raising estimates to reflect stronger Azure trajectory. Cloud beat suggests
AI workload ramp is accelerating, lifting both revenue growth and margin profile.
Flowing Q3 upside plus modestly higher Q4 assumptions.

VALUATION IMPACT
Price Target: $520 --> $540 (raised)
Methodology: 32x FY27E EPS of $15.65 + DCF cross-check ($545)
Rating: Maintain OUTPERFORM (18% upside to target)
```

---

### Command: `/earnings-preview`

**Syntax:** `/earnings-preview [company ticker]`

**Description:** Build a pre-earnings analysis with consensus estimates, key metrics to watch, bull/base/bear scenario frameworks, and a catalyst checklist. Use before a company reports to prepare positioning notes and frame what will move the stock.

**What It Produces:**
- Consensus estimates table with source date
- Key metrics framework ranked by importance (financial and operational)
- Three-scenario table with revenue, EPS, key drivers, and expected stock reaction
- Catalyst checklist: 3-5 things that will determine the stock's post-earnings move
- Trading setup: recent performance, options-implied move, historical earnings reactions

**Required Inputs:** Company ticker. If not provided, Claude asks which company is reporting.

**Important Notes:**
- Consensus estimates change daily -- the output always notes the source and date
- "Whisper numbers" from buy-side surveys are often more relevant than published consensus
- Options-implied move tells you what the market expects; compare to your scenarios
- Historical earnings reactions calibrate expectations (Claude searches for patterns)

---

### Command: `/earnings`

**Syntax:** `/earnings [company name or ticker] [quarter, e.g. Q3 2024]`

**Description:** Analyze quarterly earnings and create a professional equity research earnings update report. This is the fast-turnaround counterpart to the initiating coverage command: while an initiation takes weeks, an earnings update ships within 24-48 hours.

**What It Produces:**
- An 8-12 page DOCX earnings update report following institutional format
- Page 1: Summary with rating, price target, key takeaways, results snapshot
- Pages 2-3: Detailed results analysis (segment, geographic, product breakdown)
- Pages 4-5: Key metrics and guidance analysis
- Pages 6-7: Updated investment thesis assessment
- Pages 8-10: Valuation and revised estimates
- 8-12 embedded charts (quarterly revenue progression, EPS progression, margin trends, segment breakdown, beat/miss summary, estimate revisions, valuation charts)
- 1-3 summary tables (results vs. consensus, updated estimates, margin analysis)
- Complete sources section with clickable hyperlinks to SEC filings and earnings materials

**Required Inputs:** Company name or ticker, and quarter. If not provided, Claude asks.

**Critical Workflow:** Before producing the report, Claude follows a mandatory verification process:
1. Checks today's date
2. Searches for the latest earnings results (never relies on training data)
3. Verifies the earnings release is within the last 3 months
4. Confirms transcript date matches release date

This verification exists because the most common error in earnings analysis is using stale data. The skill will stop and alert you if it cannot find current results.

**Example Output Summary:**

```
Salesforce (CRM) Q4 FY26 Earnings Update Complete

Results: BEAT
- Revenue: $10.1B (beat by $180M or 1.8%)
- EPS: $2.78 (beat by $0.12)

Key Takeaways:
- Data Cloud revenue grew 62% YoY, now 8% of total revenue (up from 5%)
- Operating margin expanded 220bps YoY to 33.8%, demonstrating sustained discipline
- FY27 guidance implies 10-11% revenue growth, in line with consensus

Updated Estimates:
- FY27E Revenue: $43.8B (prior: $43.2B, +1.4%)
- FY27E EPS: $11.85 (prior: $11.50, +3.0%)

Rating: MAINTAINED OUTPERFORM
Price Target: $380 (prior: $365) -- +15% upside

File: Salesforce_Q4_FY26_Earnings_Update.docx
```

---

### Command: `/catalysts`

**Syntax:** `/catalysts [timeframe, e.g. 'next 2 weeks']`

**Description:** Build or review upcoming catalysts across the coverage universe. Produces a comprehensive calendar integrating earnings dates, corporate events, industry conferences, regulatory decisions, and macro data releases.

**What It Produces:**
- Calendar view sorted by date with event type, company/sector, impact level (H/M/L), positioning notes
- Weekly preview: forward-looking summary of key events with expectations and positioning implications
- Next week early heads-up

**Default Timeframe:** Next 2 weeks if not specified.

**Example:**

```
/catalysts next 2 weeks
```

```
CATALYST CALENDAR -- April 5-18, 2026

| Date     | Event                              | Company    | Type     | Impact | Positioning      |
|----------|------------------------------------|------------|----------|--------|------------------|
| Apr 7    | CMS final 2026 MA rate notice      | HUM, UNH   | Regul.   | HIGH   | Long HUM         |
| Apr 8    | TSMC Q1 earnings                   | Semis      | Earnings | HIGH   | Long NVDA (read) |
| Apr 9    | Fed FOMC minutes release           | Macro      | Macro    | MED    | Neutral           |
| Apr 10   | JPM Q1 earnings                    | JPM        | Earnings | HIGH   | Long JPM         |
| Apr 10   | CPI March data                     | Macro      | Macro    | HIGH   | Watch             |
| Apr 11   | GS, MS Q1 earnings                 | GS, MS     | Earnings | HIGH   | Long GS          |
| Apr 14   | UNH Q1 earnings                    | UNH        | Earnings | HIGH   | Long UNH         |
| Apr 15   | JNJ Q1 earnings                    | JNJ        | Earnings | MED    | Neutral           |
| Apr 16   | ASML Q1 earnings                   | Semis      | Earnings | HIGH   | Long ASML        |
| Apr 18   | Retail sales March                 | Macro      | Macro    | MED    | Watch             |

THIS WEEK'S KEY EVENTS:
1. Monday: CMS final 2026 rate notice -- consensus expects +3.5-4.0% aggregate.
   If above 4%, materially positive for HUM (PT $350, 70% MA exposure).
2. Tuesday: TSMC Q1 -- bellwether for semiconductor demand cycle. AI server
   revenue guidance is the number to watch. Positive read-through to NVDA, AVGO.
3. Thursday: JPM Q1 kicks off bank earnings. NII trajectory and credit quality trends
   set the tone for the sector. Our $235 PT implies 12% upside.

NEXT WEEK PREVIEW:
- Heavy earnings week: UNH (Mon), JNJ (Tue), ASML (Wed)
- UNH is the most important single-stock catalyst -- will validate or refute
  our managed care thesis for the quarter
```

---

### Command: `/screen`

**Syntax:** `/screen [criteria, e.g. 'undervalued midcap tech']`

**Description:** Run quantitative stock screens or thematic sweeps to surface new investment ideas. Combines value, growth, quality, and special situation screens with thematic research for second-order beneficiary identification.

**What It Produces:**
- Shortlist of 5-10 ideas with one-page summaries for each
- Screening criteria and methodology documented
- Comparison table across all ideas (market cap, valuation, growth, margins, FCF yield)
- Prioritized list: which ideas to research first and suggested next steps

**Required Inputs:** Screen criteria. If not provided, Claude asks what you are looking for (long/short, sector, style, theme).

**Screen Types Available:**

| Screen | Key Filters |
|--------|------------|
| Value | P/E below sector median, EV/EBITDA below historical avg, FCF yield >5%, insider buying |
| Growth | Revenue growth >15%, earnings growth >20%, expanding margins, high ROIC |
| Quality | Consistent revenue growth 5+ years, stable margins, ROE >15%, low debt/equity |
| Short | Declining revenue, margin compression, rising receivables vs. sales, insider selling |
| Special Situation | Recent spin-offs, activist involvement, management changes, post-restructuring |

**Example:**

```
/screen undervalued industrial AI beneficiaries with positive estimate revisions
```

Claude runs a thematic screen combining quantitative filters (EV/EBITDA below 5-year average, positive 3-month EPS revision) with a thematic lens (companies deploying AI in industrial automation, predictive maintenance, or supply chain optimization). The output includes 6-8 candidates with standardized comparison tables and one-page investment thesis summaries.

---

## Part III: Skills Deep Dive

### How Skills Work

Skills are the knowledge engines behind the equity research plugin. Each skill contains analytical frameworks, workflow definitions, output templates, quality checklists, and domain expertise that Claude loads when it detects relevant context in your conversation. Some skills are the direct engines behind commands; others activate as background knowledge when you discuss related topics.

The plugin provides nine skills:

| Skill | Complexity | Triggers On | Reference Files |
|-------|-----------|-------------|-----------------|
| initiating-coverage | Flagship (5 tasks, 6 reference files, 2 asset files) | "initiate coverage", "initiation report" | 5 task references + valuation methodology + quality checklist + report template |
| earnings-analysis | Heavy (3 reference files) | "earnings update", "quarterly results", "post-earnings" | workflow.md, report-structure.md, best-practices.md |
| earnings-preview | Standard | "earnings preview", "what to watch for", "pre-earnings" | None |
| thesis-tracker | Standard | "update thesis", "thesis check", "review positions" | None |
| morning-note | Standard | "morning note", "morning meeting", "daily note" | None |
| model-update | Standard | "update model", "plug earnings", "refresh estimates" | None |
| idea-generation | Standard | "stock screen", "find ideas", "pitch me something" | None |
| sector-overview | Standard | "sector overview", "industry report", "market landscape" | None |
| catalyst-calendar | Standard | "catalyst calendar", "upcoming events", "earnings calendar" | None |

---

### Skill: Initiating Coverage (Flagship)

This is the most comprehensive and technically demanding skill in the equity research plugin. It produces institutional-quality initiation reports that meet the standards of JPMorgan, Goldman Sachs, and Morgan Stanley through a structured five-task workflow with explicit prerequisites, quality gates, and deliverable specifications.

**Architecture:** The skill is supported by an extensive reference library:

- `references/task1-company-research.md` -- Detailed research workflow (9 sections, 6,000-8,000 word target)
- `references/task2-financial-modeling.md` -- Excel model construction (6 tabs, 40-50 line items in P&L)
- `references/task3-valuation.md` -- DCF, comps, and precedent transaction methodology
- `references/task4-chart-generation.md` -- 25-35 chart specifications with data source mapping
- `references/task5-report-assembly.md` -- Report writing workflow with section word counts
- `references/valuation-methodologies.md` -- Deep reference on DCF theory, WACC, terminal value, comps, and precedent transactions
- `assets/quality-checklist.md` -- Pre-delivery verification checklist (critical minimums, length, citations, formatting)
- `assets/report-template.md` -- Page-by-page report structure template with formatting standards

**Task 1: Company Research**

Produces a 6,000-8,000 word research document covering nine sections: Company Overview, Company History, Management Team (300-400 word bios for 3-4 executives), Products & Services, Customers & Go-to-Market, Industry Overview, Competitive Landscape (5-10 competitors), Market Opportunity (TAM/SAM/SOM), and Risk Assessment (8-12 risks across four categories).

Data sources include SEC filings (10-K, 10-Q, DEF 14A), company IR materials, earnings transcripts, competitor filings, industry research reports, and LinkedIn profiles for executive bios.

**Scenario -- Task 1 for Datadog (DDOG):**

You request Task 1. Claude researches Datadog and produces a document including:

- **Company Overview (1,000 words):** Founded 2010 by Olivier Pomel and Alexis Le-Quoc, cloud monitoring and observability platform, $2.5B+ ARR, 28,000+ customers, land-and-expand model
- **Management Bios:** Olivier Pomel (CEO) -- 400-word bio covering his background at Wireless Generation, founding vision for unified observability, and track record of 25%+ revenue growth for 8 consecutive years. Detailed bios for CFO David Obstler, CTO Alexis Le-Quoc, and CRO
- **Competitive Landscape:** Analysis of Splunk (now Cisco), New Relic, Dynatrace, Elastic, Grafana Labs, AWS CloudWatch, Azure Monitor, and emerging competitors like Chronosphere and Honeycomb
- **TAM Sizing:** Observability market at $62B by 2028 (Gartner), growing at 15% CAGR. Datadog's serviceable market $35-40B based on product portfolio expansion
- **Risk Assessment:** 12 risks including concentration in cloud-native customers, competitive pressure from hyperscaler bundling, net retention sensitivity to macro, and customer right-sizing risk

**Task 2: Financial Modeling**

Produces an Excel model with six essential tabs:

1. **Revenue Model:** 20-30 row product breakdown (Infrastructure Monitoring, APM, Log Management, Security, Cloud SIEM, etc.) + 15-20 row geography breakdown (Americas, EMEA, APAC by sub-region). Shows absolute revenue, percentage of total, and YoY growth for 3-5 years historical and 5 years projected.

2. **Income Statement:** 40-50 line items. Full P&L from revenue through diluted EPS, with margin percentages calculated at every level (gross, EBITDA, EBIT, net). Historical actuals marked with "A" suffix, estimates with "E".

3. **Cash Flow Statement:** Operating, investing, and financing activities with free cash flow and FCF margin. Working capital detail (receivables, deferred revenue changes).

4. **Balance Sheet:** Assets, liabilities, and equity with balance check formula verifying total assets equals total liabilities + equity for every year.

5. **Scenarios:** Bull/Base/Bear with different revenue CAGR, gross margin, EBITDA margin, and CapEx assumptions. Output table showing terminal-year revenue, EBITDA, EPS, and cumulative FCF for each scenario.

6. **DCF Inputs:** Unlevered free cash flow calculation (EBIT x (1-tax rate) + D&A - CapEx - change in NWC) for 5 projection years, ready for Task 3.

**Industry-standard formatting:** Blue text for hardcoded inputs, black for formulas, green for cross-sheet links. Named ranges for key cells. No circular references.

**Task 3: Valuation Analysis**

Performs comprehensive valuation using three methodologies:

- **DCF Analysis:** WACC calculation using CAPM (risk-free rate + beta x equity risk premium), terminal value via perpetuity growth and exit multiple methods, present value of projected FCF, enterprise-to-equity bridge. Produces a two-way sensitivity table (WACC vs. terminal growth rate) showing price per share across a range of assumptions.

- **Trading Comparables:** Selects 5-10 peer companies, calculates EV/Revenue, EV/EBITDA, and P/E for LTM and NTM, creates a comparable company table with mandatory statistical summary (max, 75th percentile, median, 25th percentile, min). Applies selected multiple to target company with premium/discount justification.

- **Precedent Transactions:** Identifies 5-10 relevant M&A transactions in the same industry, calculates deal multiples and control premiums, analyzes applicability to target company.

Output includes a valuation reconciliation table with weighting (typically 50% DCF, 30-40% comps, 10-20% precedent transactions), a valuation football field visualization, a scenario-based valuation table with probability weights, and a final price target with recommendation. The plugin currently supports DCF, comparable companies, and precedent transaction methodologies. Dividend Discount Models (DDM) for bank, REIT, and utility coverage can be approximated through CLAUDE.md overrides specifying DDM-specific assumptions such as payout ratios, required rates of return, and sustainable growth rates.

**Example Sensitivity Table for Datadog:**

```
Price Per Share ($)        Terminal Growth Rate
WACC        2.0%    2.5%    3.0%    3.5%    4.0%
8.0%        $195    $208    $222    $238    $256
9.0%        $172    $183    $195    $208    $222
10.0%       $155    $164    $174    $185    $197
11.0%       $140    $148    $157    $167    $177
12.0%       $128    $135    $143    $151    $160

Base Case: WACC = 10.5%, g = 2.5% --> $172
```

**Task 4: Chart Generation**

Generates 25-35 professional charts at 300 DPI, organized into categories:

- **4 Mandatory Charts:** Revenue by product (stacked area), Revenue by geography (stacked bar), DCF sensitivity (2-way heatmap), Valuation football field (horizontal bars)
- **Investment Summary (1):** Stock price performance
- **Financial Performance (6):** Revenue growth trajectory, margin evolution (gross, EBITDA, operating), free cash flow trend
- **Company 101 (7):** Company timeline, milestones, org structure, product portfolio, customer segmentation, TAM evolution, competitive positioning matrix
- **Competitive & Market (2):** Market share breakdown, competitive benchmarking
- **Scenario Analysis (2):** Operating metrics dashboard, Bull/Base/Bear comparison
- **Valuation (7):** DCF sensitivity heatmap, DCF waterfall, trading comps scatter, peer multiples, football field, price target scenarios, historical multiples

Each chart has a specific data source mapped to the output of Tasks 1, 2, or 3, ensuring nothing is created from placeholder data.

**Task 5: Report Assembly**

Assembles all previous outputs into the final 30-50 page DOCX report. Key specifications:

- **Page 1:** Thesis-focused title, rating box (rating, price, target, 52-week range, market cap, EV), 3-4 detailed investment bullets with bold headers, financial summary table. The report template supports both "INITIATING COVERAGE" and "INVESTMENT UPDATE" header formats depending on context -- use the former for new coverage initiations and the latter for subsequent research updates.
- **Pages 2-5:** Investment thesis (3-5 pillars, 800-1,200 words) and risk assessment (8-12 risks, 600-900 words)
- **Pages 6-17:** Company 101 (description, history, management bios, products, customers) -- uses Task 1 research verbatim
- **Pages 18-30:** Financial analysis (historical performance, forward projections, projection assumptions at 2,000-3,000 words, scenario analysis at 1,500-2,000 words)
- **Pages 31-40:** Valuation analysis (DCF, comps, precedent transactions, football field, price target)
- **Pages 41-50:** Appendices and disclosures

Charts are embedded every 200-300 words for visual density (60-80% page coverage). All citations include clickable hyperlinks to SEC EDGAR filings, earnings transcripts, and company IR materials. Every figure has a caption ("Figure X - [Title]") and source line.

---

### Skill: Earnings Analysis

The earnings-analysis skill produces 8-12 page institutional earnings update reports -- the fast-turnaround counterpart to initiation reports. It is backed by three reference documents that encode the domain standards for post-earnings research.

**Reference Files:**

- `references/workflow.md` -- Detailed 5-phase workflow: data collection (with mandatory timeliness verification), analysis (beat/miss, segment, margin, guidance), chart generation (8-12 charts), report creation, and quality check
- `references/report-structure.md` -- Page-by-page templates for the DOCX report: Page 1 summary format, detailed results analysis, metrics and guidance, thesis update, valuation and estimates
- `references/best-practices.md` -- Examples of good and bad earnings headlines, tips for success, common mistakes to avoid, and a comprehensive quality control checklist covering content, format, citations, accuracy, and timeliness

**Key Differentiator from Initiation:** Earnings updates assume the reader already knows the company. They focus exclusively on what is new: beat/miss quantification, drivers of variance, guidance changes, estimate revisions, and thesis impact. The skill explicitly warns against writing initiation-length reports for quarterly results.

**Report Structure:**

| Section | Pages | Focus |
|---------|-------|-------|
| Earnings Summary | 1 | Rating, price target, results snapshot (revenue/EPS vs. consensus), key takeaways |
| Detailed Results | 2-3 | Segment-by-segment analysis, geographic breakdown, key drivers of beat/miss |
| Key Metrics & Guidance | 4-5 | Business metrics vs. expectations, guidance comparison (new vs. prior vs. Street) |
| Updated Thesis | 6-7 | Pillar-by-pillar assessment: strengthened, unchanged, or weakened |
| Valuation & Estimates | 8-10 | Updated DCF/comps, old vs. new estimates, price target methodology |
| Sources | End | All materials with clickable hyperlinks (earnings release, 10-Q, transcript) |

**Scenario -- Analyzing Nike's Q3 FY26 Earnings:**

Marcus, a consumer discretionary analyst, runs `/earnings NKE Q3 FY26`. Claude begins with the mandatory timeliness verification:

1. Today's date: April 5, 2026
2. Searches for "Nike latest earnings results"
3. Finds Q3 FY26 earnings release dated March 20, 2026 -- within 3 months, confirmed current
4. Verifies transcript date matches (March 20)

Claude then collects earnings materials:
- Earnings press release from Nike IR
- 10-Q filed March 25 on EDGAR
- Earnings call transcript from March 20
- Consensus estimates from Bloomberg as of March 19 close

Analysis reveals a mixed quarter:

```
RESULTS SNAPSHOT
| Metric           | Actual    | Consensus | Beat/Miss | YoY Change |
|------------------|----------|-----------|-----------|------------|
| Revenue          | $12.8B   | $12.5B    | +$300M (+2.4%) | +4% |
| Nike Direct      | $5.6B    | $5.3B     | +$300M (+5.7%) | +11% |
| Wholesale        | $6.9B    | $7.0B     | -$100M (-1.4%) | -2% |
| Gross Margin     | 45.8%    | 45.2%     | +60bps    | +180bps |
| EPS (Adjusted)   | $0.98    | $0.91     | +$0.07 (+7.7%) | +15% |
| Inventory        | $8.1B    | --        | --        | -8% YoY |
```

Claude identifies the key narrative: DTC strength offset wholesale weakness, gross margin expansion driven by lower markdowns and favorable mix, but wholesale partner relationships remain under pressure. Forward guidance implies FY26 revenue growth of 3-4%, below the 5-6% the buy-side was modeling.

The 8-12 page report leads with the headline: "Nike Q3 FY26: DTC Beats, Wholesale Lags -- Margin Expansion Intact, Trimming Revenue Estimates."

Charts include quarterly revenue progression (8 quarters), EPS beat/miss history, gross margin evolution, Nike Direct vs. Wholesale revenue mix shift, and estimate revision waterfall.

---

### Skill: Earnings Preview

The earnings-preview skill produces one-page pre-earnings analyses that frame what will move a stock on its earnings report. The output is designed for morning meeting distribution and client calls.

**Workflow:**

1. **Gather Context:** Identify company, quarter, earnings date and time. Pull consensus estimates (revenue, EPS, key segment metrics). Review prior quarter guidance and commentary.

2. **Key Metrics Framework:** Build a company-specific "what to watch" list. Financial metrics (revenue vs. consensus by segment, margins, FCF, guidance) plus operational metrics tailored to the sector:
   - **SaaS:** ARR, net retention, RPO, customer count
   - **Retail:** Same-store sales, traffic, basket size
   - **Industrials:** Backlog, book-to-bill, price vs. volume
   - **Financials:** NIM, credit quality, loan growth, fee income
   - **Healthcare:** Scripts, patient volumes, pipeline updates

3. **Scenario Analysis:** Three scenarios with revenue, EPS, key driver, and expected stock reaction. Each scenario includes what would need to happen operationally and what management commentary would signal it.

4. **Catalyst Checklist:** The 3-5 things that will determine the stock's reaction, ranked by importance. Each item identifies the metric, the consensus/whisper expectation, and why it matters.

5. **Output:** One-page preview with consensus table, ranked key metrics, scenario table, catalyst checklist, and trading setup (recent stock performance, options-implied move).

**Scenario -- Previewing Amazon's Q1 2026 Earnings:**

Lisa, a large-cap internet analyst, needs to preview Amazon for a client dinner. She runs `/earnings-preview AMZN`.

Claude produces a preview leading with: "AWS re-acceleration is the consensus trade. Key debate is whether AI workload growth offsets enterprise optimization headwinds. Options imply a +/-6.5% move; our scenario analysis suggests asymmetry is to the upside if AWS grows >20%."

The key metrics framework ranks: (1) AWS revenue growth rate (consensus +18%, whisper +20%), (2) North America operating margin (consensus 6.2%, trending toward 7%+), (3) Capital expenditure guidance for FY26 (market worried about AI investment pace), (4) Advertising revenue growth (consensus +22%), (5) International profitability (breakeven expected this quarter).

The bull case ($198, +8%) assumes AWS >20% and NA margin >7%. The base case ($186, +2%) assumes in-line AWS and stable margins. The bear case ($165, -10%) assumes AWS deceleration below 16% and CapEx guidance significantly above expectations.

---

### Skill: Thesis Tracker

The thesis-tracker skill maintains structured, falsifiable investment theses for portfolio positions and watchlist names. It enforces the analytical discipline that separates investment process from storytelling.

**Key Principle:** A thesis should be falsifiable. If nothing could disprove it, it is not a thesis.

**Thesis Structure:**

- **Company and Position:** Name, ticker, long or short
- **Thesis Statement:** 1-2 sentence core thesis (e.g., "Long ACME -- margin expansion from pricing power + operating leverage as mix shifts to software")
- **Key Pillars (3-5):** Supporting arguments with measurable milestones
- **Key Risks (3-5):** Risks that would invalidate the thesis
- **Catalysts:** Upcoming events that could prove or disprove the thesis
- **Target Price / Valuation:** What the stock is worth if the thesis plays out
- **Stop-Loss Trigger:** What would force an exit

**Update Log Format:**

For each new data point or development:
- **Date:** When it happened
- **Data Point:** What changed
- **Thesis Impact:** Strengthens, weakens, or neutralizes a specific pillar
- **Action:** No change / Increase / Trim / Exit
- **Updated Conviction:** High / Medium / Low

**Thesis Scorecard:**

| Pillar | Original Expectation | Current Status | Trend |
|--------|---------------------|----------------|-------|
| Revenue growth >20% | On track | Q3 was 22% | Stable |
| Margin expansion 200bps/yr | Behind | Margins flat YoY | Concerning |
| New product launch H2 | Pending | Delayed to Q2 next year | Watch |

**Portfolio Review Mode:** If you manage multiple positions, ask Claude to do a full portfolio thesis review. It will assess each position's scorecard, flag theses that are weakening, and identify positions where conviction has changed materially since the last review.

**Pro Tips:**
- Track disconfirming evidence as rigorously as confirming evidence. Confirmation bias is the most common analytical failure.
- Review theses at least quarterly, even when nothing dramatic has happened. Thesis drift is gradual.
- Store thesis data in structured format so it persists across sessions.
- Use the output for morning meeting discussion, portfolio review, or risk committee presentations.

---

### Skill: Morning Note

The morning-note skill produces daily research notes for the 7:00 AM morning meeting. It enforces the discipline of tight, opinionated, actionable communication -- the hallmark of effective sell-side research.

**Format:**

```
[Date] Morning Note -- [Analyst Name]
[Sector Coverage]

TOP CALL: [Headline -- the one thing PMs need to hear]
- 2-3 sentences on the key development and why it matters
- Stock impact: price target, rating reiteration/change

OVERNIGHT / PRE-MARKET DEVELOPMENTS
- [Company A]: One-line summary + our take
- [Company B]: One-line summary + our take
- [Sector/Macro]: Relevant sector-wide development

KEY EVENTS TODAY
- [Time]: [Event] (expectations vs. our view)

TRADE IDEAS (if any)
- [Long/Short] [Company]: 1-2 sentence thesis + catalyst
- Risk: What would make this wrong
```

**Key Principles:**
- Be opinionated. Morning notes that summarize news without a view are useless.
- Lead with the most important thing. Do not bury the headline.
- Keep to one page. PMs and traders will not read more.
- Distinguish between actionable events and noise.
- Time-stamp your takes. If writing at 6 AM, note that pre-market may change by open.
- If you were wrong yesterday, own it. Credibility matters more than being right every time.

**Quick Takes on Earnings:** If a coverage company reported overnight, the morning note includes a rapid reaction table:

| Metric | Consensus | Actual | Beat/Miss |
|--------|-----------|--------|-----------|
| Revenue | $12.5B | $12.8B | Beat +2.4% |
| EPS | $0.91 | $0.98 | Beat +7.7% |
| Gross Margin | 45.2% | 45.8% | Beat +60bps |
| FY Guidance | $52B | $52.5B | Raised |

Followed by: "Our Take: [2-3 sentences]. Action: Maintain / Upgrade / Downgrade?"

---

### Skill: Model Update

The model-update skill structures the process of incorporating new information into financial models. It handles five update triggers:

1. **Earnings Release:** Plug quarterly actuals, reconcile segment detail, update share count
2. **Guidance Change:** Adjust forward estimates to reflect new management outlook
3. **Estimate Revision:** Revise assumptions based on new industry data, competitive developments, or changed views
4. **Macro Update:** Adjust for changes in interest rates, FX, commodity prices
5. **Event-Driven:** Incorporate M&A, restructuring, new products, management changes

**Structured Output for Each Update:**

```
WHAT CHANGED (trigger identification)
DATA COMPARISON (old estimate vs. actual/new, with delta and notes)
FORWARD ESTIMATE REVISIONS (old FY vs. new FY with change % and reason)
KEY ASSUMPTION CHANGES (what assumptions changed and why)
VALUATION IMPACT (updated DCF, P/E, price target, rating)
ESTIMATE CHANGE SUMMARY (one paragraph: what, why, what it means)
```

**Important Practices:**
- Always reconcile estimates to reported figures before projecting forward
- Note non-recurring items and clarify whether estimates are GAAP or adjusted
- Track estimate revision history -- it shows analytical progression
- Separate signal from noise in noisy quarters
- Check consensus after updating -- how do revised estimates compare to the Street?
- Share count matters: dilution from stock comp, converts, or buybacks can materially affect EPS

---

### Skill: Idea Generation

The idea-generation skill runs systematic stock screening and investment idea sourcing. It combines quantitative filters with thematic research to surface opportunities the market may be overlooking.

**Screening Dimensions:**

The user specifies direction (long/short/both), market cap, sector, style, geography, and theme. Claude then runs the appropriate screen:

**Value Screen:** P/E below sector median, EV/EBITDA below historical average, FCF yield >5%, price/book below 1.5x, insider buying in last 90 days, dividend yield above market average.

**Growth Screen:** Revenue growth >15% YoY, earnings growth >20%, revenue acceleration (growth rate increasing), expanding margins, ROIC >15%, net retention >110% for SaaS.

**Quality Screen:** Consistent revenue growth for 5+ years, stable or expanding margins, ROE >15%, low debt/equity, high FCF conversion, insider ownership >5%.

**Short Screen:** Declining revenue or decelerating growth, margin compression, rising receivables/inventory vs. sales, insider selling, unjustified valuation premium, accounting red flags.

**Special Situation Screen:** Recent IPOs/SPACs with lockup expirations, spin-offs in last 12 months, post-restructuring companies, activist involvement, management changes at underperforming companies.

**Thematic Sweep Process:**
1. Define the thesis (e.g., "AI infrastructure spending accelerates through 2028")
2. Map the value chain -- who benefits directly vs. indirectly?
3. Identify pure-play vs. diversified exposure
4. Assess which names are already "priced in" vs. under-appreciated
5. Look for second-order beneficiaries the market hasn't connected to the theme

**Idea Presentation Format:**

For each idea that passes the screen:

```
[Company Name] -- [Long/Short] -- [One-Line Thesis]

| Metric          | Value    | vs. Peers |
|-----------------|----------|-----------|
| Market cap      | $12.5B   | Mid-cap   |
| EV/EBITDA (NTM) | 11.2x   | -15% disc |
| P/E (NTM)       | 18.5x   | -20% disc |
| Revenue growth   | 22%     | Above avg |
| EBITDA margin    | 28%     | In-line   |
| FCF yield        | 5.8%    | Above avg |

Thesis (3-5 bullets):
- Why this is mispriced
- What the market is missing
- Catalyst to realize value

Key Risks:
- What would make this wrong

Next Steps:
- Build full model? Expert call? Deep-dive diligence?
```

**Important Notes:**
- Screens surface candidates, not conclusions. Every screen output needs fundamental research.
- The best ideas come from intersections: a quality company at a value price due to a temporary headwind.
- Contrarian ideas need a catalyst. Being early without a catalyst is the same as being wrong.
- Track idea hit rates over time to refine which screens and approaches work best.

---

### Skill: Sector Overview

The sector-overview skill produces comprehensive industry landscape reports. These serve as the analytical foundation for sector-level investment decisions and are frequently used for client distribution, internal knowledge building, and pitch material.

**Workflow:**

1. **Define Scope:** Sector/subsector, purpose (client report vs. internal), depth (5-10 pages vs. 20-30 pages), angle (neutral landscape vs. thematic thesis), universe (public only vs. including private).

2. **Market Overview:**
   - TAM with source and methodology
   - Historical 5-year CAGR
   - Forecast growth rate with key assumptions
   - Market segmentation (by product, geography, end market, customer type)
   - Industry structure: fragmented vs. consolidated, value chain map, business model types, barriers to entry

3. **Competitive Landscape:**

   | Company | Revenue | Growth | EBITDA Margin | Market Share | Key Differentiator |
   |---------|---------|--------|--------------|-------------|-------------------|
   | Company A | $8.2B | 15% | 32% | 22% | Platform breadth |
   | Company B | $5.1B | 22% | 28% | 14% | AI-native architecture |
   | Company C | $3.8B | 18% | 35% | 10% | Vertical specialization |

   For each company: business description, strategic positioning, moat assessment, recent developments, and valuation snapshot (P/E, EV/EBITDA, EV/Revenue).

4. **Valuation Context:** Sector trading multiples (current vs. historical range), premium/discount drivers, recent M&A transaction multiples, sector vs. broader market comparison.

5. **Investment Implications:** Best risk/reward opportunities, thematic investment expressions, key sector debates (bull vs. bear arguments), catalysts that could change the narrative.

**Scenario -- Sector Overview for Semiconductor Equipment:**

A PM requests "a deep dive on semi equipment ahead of the capex cycle." Claude produces a 20-page sector report covering:

- **Market Sizing:** $108B TAM (2025), growing to $145B by 2028 (10% CAGR). Segmentation: etch ($28B), deposition ($25B), lithography ($22B), inspection ($15B), other ($18B).
- **Competitive Map:** ASML (EUV monopoly), Applied Materials (broadest portfolio), Lam Research (etch leader), KLA (inspection/metrology), Tokyo Electron (deposition/etch).
- **Key Thesis:** AI-driven demand for advanced packaging and high-bandwidth memory creates a multi-year upgrade cycle. ASML's High-NA EUV ramp is the critical technology bottleneck. Leading-edge capex intensity is rising from 70% to 80% of total industry capex.
- **Valuation:** Sector trades at 25x NTM P/E vs. 5-year median of 22x. Premium justified by cycle visibility and structural demand drivers. Top pick: ASML (PT EUR 850, EUV monopoly + High-NA optionality).

---

### Skill: Catalyst Calendar

The catalyst-calendar skill builds and maintains comprehensive event calendars across coverage universes. It goes beyond standard earnings calendars to capture the full range of events that move stocks.

**Event Categories:**

- **Earnings & Financial:** Quarterly earnings dates (pre/post market), annual meetings, investor days, capital markets days, debt maturities
- **Corporate:** Product launches, FDA approvals, contract renewals, M&A milestones, management transitions, lockup expirations
- **Industry:** Conferences (with presenting companies), trade shows, regulatory rulings, industry data releases
- **Macro:** FOMC meetings, jobs reports, CPI, GDP releases, central bank decisions, geopolitical events

**Calendar Format:**

| Date | Event | Company/Sector | Type | Impact (H/M/L) | Our Positioning | Notes |
|------|-------|---------------|------|-----------------|----------------|-------|
| | | | Earnings/Corp/Industry/Macro | | Long/Short/Neutral | |

**Weekly Preview Format:**

Each week, the skill generates a forward-looking summary:

```
THIS WEEK'S KEY EVENTS
1. [Day]: [Company] Q[X] earnings -- consensus $X EPS, our estimate $X, key focus: [metric]
2. [Day]: [Event] -- why it matters for [stocks]
3. [Day]: [Macro release] -- expectations and positioning

NEXT WEEK PREVIEW
- Early heads-up on important events coming

POSITION IMPLICATIONS
- Events that could move specific positions
- Pre-positioning recommendations
- Risk management ahead of binary events
```

**Important Notes:**
- Earnings dates shift. Verify against company IR pages closer to the date.
- Pre-announce risk: track companies with a history of pre-announcing.
- Conference attendance lists are valuable signal: which companies are presenting and which are conspicuously absent?
- Color-code by impact: Red = high impact, Yellow = moderate, Green = routine.
- Archive past catalysts with actual outcomes to build pattern recognition.

---

## Part IV: Connectors & MCP Servers

### Data Connectivity

The equity-research plugin does not define its own MCP servers. It has no `.mcp.json` configuration file. When installed alongside the financial-analysis plugin, it can leverage that plugin's 11 pre-configured data connections for live market data, filings, and news. Without the companion plugin, you provide data manually via file upload, paste, or by configuring MCP servers at the workspace level.

This design keeps the equity-research plugin lightweight and focused on research workflows rather than data plumbing. You can use it productively in either mode -- automated data retrieval or manual input.

**The Financial-Analysis Plugin's 11 MCP Servers:**

When both plugins are installed, the following data connections become available to equity research workflows:

| # | Server | Provider | Equity Research Relevance |
|---|--------|----------|--------------------------|
| 1 | **daloopa** | Daloopa | Automated financial data extraction from filings and reports -- accelerates model building in Task 2 of initiating coverage and the model-update skill |
| 2 | **morningstar** | Morningstar | Fundamental data, analyst estimates, and fair value assessments -- supports comparable company analysis, screening, and valuation cross-checks |
| 3 | **sp-global** | S&P Global / Kensho | Credit ratings, industry classifications, and financial analytics -- useful for sector overviews, risk assessment, and fixed-income-aware equity analysis |
| 4 | **factset** | FactSet | Comprehensive financial data, consensus estimates, ownership data, and supply chain relationships -- the institutional-grade data backbone for earnings previews, comps tables, and peer benchmarking |
| 5 | **moodys** | Moody's | Credit risk data, default probabilities, and economic forecasts -- relevant for assessing balance sheet risk, credit-sensitive equities, and macro scenario analysis |
| 6 | **mtnewswire** | MT Newswires | Real-time financial news and market-moving headlines -- feeds the morning-note skill's overnight development tracking and catalyst monitoring |
| 7 | **aiera** | Aiera | Earnings call transcripts, event monitoring, and management sentiment analysis -- critical for the earnings-analysis skill's transcript sourcing and the thesis-tracker's evidence logging |
| 8 | **lseg** | LSEG (London Stock Exchange Group) | Market data, pricing, and financial analytics -- supports international equity coverage, cross-listed securities, and global sector comparisons |
| 9 | **pitchbook** | PitchBook | Private company data, venture capital, and M&A transaction data -- supports precedent transaction analysis in Task 3 of initiating coverage and private company research |
| 10 | **chronograph** | Chronograph | Private equity and alternative investment analytics -- relevant for understanding institutional ownership, PE-backed public companies, and alternative valuation frameworks |
| 11 | **egnyte** | Egnyte | Secure file storage and document management -- enables saving and retrieving research documents, models, and reports across sessions |

**Why No Separate MCP Configuration:**

The equity-research plugin delegates data connectivity to the financial-analysis plugin. This means:

1. You configure data connections once (in the financial-analysis plugin) and all companion plugins benefit
2. Upgrading the financial-analysis plugin's data connectivity upgrades all companions simultaneously
3. There is no risk of conflicting MCP configurations between plugins
4. The equity-research skills and commands can call any tool available through the financial-analysis plugin without additional setup

**Practical Impact:**

If you have the financial-analysis plugin installed and configured, every equity-research command that needs data -- earnings-preview pulling consensus estimates from FactSet, earnings-analysis sourcing transcripts from Aiera, initiating-coverage extracting financials from Daloopa -- uses those connections transparently.

If you do not have the financial-analysis plugin installed, the equity-research plugin still works in manual-input mode: you paste financial data, upload filing content, and describe market conditions rather than having them retrieved automatically. All nine skills produce the same structured output regardless of how data enters the workflow.

**Recommended Setup:**

Install the financial-analysis plugin first to enable its 11 MCP server connections, then install equity-research. For workspace-level customization, you can also configure additional MCP servers (such as a Python environment for chart generation via matplotlib/plotly) directly in your workspace settings.

---

## Part V: Customization & Extension

### Hooks

The equity-research plugin defines its hooks configuration in `hooks/hooks.json`. In the current version (0.1.0), the hooks array is empty:

```json
[]
```

This means no event-driven hooks are currently configured. However, the plugin architecture supports adding hooks for automated workflows. Potential hooks for equity research include:

- **Pre-session hook:** Load coverage universe data and check for overnight earnings on session start
- **Post-earnings hook:** Automatically trigger model-update skill when a coverage company's earnings are detected
- **Morning trigger:** Generate a draft morning note at a scheduled time before market open
- **Catalyst alert:** Surface upcoming high-impact catalysts at the start of each week

As the plugin evolves, hooks will enable increasingly automated research workflows that reduce manual triggering of routine tasks.

### Firm-Specific Overrides

You can customize the plugin's behavior for your firm's specific standards by creating a local settings file. This file is gitignored and persists your preferences across sessions.

**Creating Firm-Specific Settings:**

Create a file at `equity-research/.claude/settings.local.md` with your firm's conventions:

```markdown
# Firm Settings

## Analyst Information
- Name: [Your Name]
- Title: Senior Research Analyst
- Firm: [Your Firm]
- Coverage: Enterprise Software, SaaS
- Email: [your.email@firm.com]

## Coverage Universe
- MSFT, CRM, ORCL, WDAY, NOW, ADBE, PANW, ZS, CRWD, DDOG, SNOW, MDB, PLTR

## Report Formatting
- Use firm letterhead template for all reports
- Rating scale: Outperform / Market Perform / Underperform (not Buy/Hold/Sell)
- Price target time horizon: 12 months
- Default font: Times New Roman (matching institutional standard)
- Include standard legal disclaimers from firm template

## Morning Note Format
- Distribute via email at 6:45 AM ET
- CC: research-sales-desk@firm.com
- Format: plain text for email, formatted markdown for internal wiki

## Model Standards
- Use firm's standard Excel template for all financial models
- Color coding: Blue inputs, black formulas, green cross-references
- Include sensitivity tabs on all models
- Label years as "CY" (calendar year) or "FY" (fiscal year) consistently

## Compliance
- Do not include specific price targets in morning notes (compliance restriction)
- Use "attractive" / "unattractive" instead of explicit buy/sell language in client communications
- All initiating coverage reports require compliance review before distribution
```

**Customizing Report Output:**

The initiating-coverage skill's report template can be adapted to match your firm's format. The `assets/report-template.md` file defines the default institutional format, but you can override specific elements:

- Page 1 layout (rating box position, metric table structure)
- Section ordering (some firms put valuation before financials)
- Chart style (color scheme, font choices, annotation style)
- Table formatting (border style, shading, source line format)
- Citation format (footnotes vs. inline, hyperlink style)
- Disclaimer and disclosure language

**Extending Skills with Custom Knowledge:**

You can supplement the plugin's built-in domain knowledge by adding firm-specific reference files to your CLAUDE.md:

```markdown
## Custom Equity Research References

### Valuation Framework
- Our firm uses a modified DCF that weights operating cash flow rather than unlevered FCF
- Standard discount rate: 10-year Treasury + 500bps for tech, + 300bps for staples
- Terminal growth rate cap: 2.5% for all sectors

### Earnings Model Standards
- Always model quarterly (not annual) for next 8 quarters
- Include a "bridge" tab showing the walk from consensus to our estimates
- Tag all estimate changes with a revision date and reason code

### Sector-Specific Notes
- For SaaS companies, always calculate and display Rule of 40 (growth + FCF margin)
- For banks, use PPNR (pre-provision net revenue) as the core earnings metric
- For industrials, decompose organic growth into price, volume, and mix
```

---

## Part VI: File Reference

### Complete Plugin File Map

```
equity-research/
├── .claude-plugin/
│   └── plugin.json                              # Plugin manifest (name, version, author, description)
├── commands/
│   ├── morning-note.md                          # /morning-note command definition
│   ├── thesis.md                                # /thesis command definition
│   ├── initiate.md                              # /initiate command definition
│   ├── sector.md                                # /sector command definition
│   ├── model-update.md                          # /model-update command definition
│   ├── earnings-preview.md                      # /earnings-preview command definition
│   ├── earnings.md                              # /earnings command definition
│   ├── catalysts.md                             # /catalysts command definition
│   └── screen.md                                # /screen command definition
├── skills/
│   ├── morning-note/
│   │   └── SKILL.md                             # Morning note skill (format, workflow, principles)
│   ├── thesis-tracker/
│   │   └── SKILL.md                             # Thesis tracking skill (structure, scorecard, updates)
│   ├── earnings-preview/
│   │   └── SKILL.md                             # Pre-earnings preview skill (scenarios, metrics)
│   ├── earnings-analysis/
│   │   ├── SKILL.md                             # Earnings analysis skill (8-12 page reports)
│   │   └── references/
│   │       ├── workflow.md                      # Detailed 5-phase earnings workflow
│   │       ├── report-structure.md              # Page-by-page DOCX report templates
│   │       └── best-practices.md               # Quality checklist, examples, common mistakes
│   ├── model-update/
│   │   └── SKILL.md                             # Model update skill (5 update triggers)
│   ├── idea-generation/
│   │   └── SKILL.md                             # Idea generation skill (screens, thematic sweeps)
│   ├── sector-overview/
│   │   └── SKILL.md                             # Sector overview skill (market sizing, landscape)
│   ├── catalyst-calendar/
│   │   └── SKILL.md                             # Catalyst calendar skill (event tracking)
│   └── initiating-coverage/
│       ├── SKILL.md                             # Initiating coverage skill (5-task workflow)
│       ├── references/
│       │   ├── task1-company-research.md         # Task 1: 9-section research workflow
│       │   ├── task2-financial-modeling.md        # Task 2: 6-tab Excel model construction
│       │   ├── task3-valuation.md                # Task 3: DCF, comps, precedent transactions
│       │   ├── task4-chart-generation.md          # Task 4: 25-35 chart specifications
│       │   ├── task5-report-assembly.md           # Task 5: 30-50 page DOCX assembly
│       │   └── valuation-methodologies.md         # Deep reference: DCF theory, WACC, comps
│       └── assets/
│           ├── quality-checklist.md               # Pre-delivery quality verification
│           └── report-template.md                 # Page-by-page report structure template
└── hooks/
    └── hooks.json                                # Event hooks configuration (currently empty)
```

### File Descriptions

**Plugin Manifest (`plugin.json`):** Defines the plugin identity -- name (`equity-research`), version (`0.1.0`), author (`Anthropic FSI`), and description. This is the file Cowork reads to register the plugin in the marketplace.

**Command Files (`commands/*.md`):** Each file defines a slash command. The frontmatter specifies the command description and argument hint. The body instructs Claude which skill to load and how to process user input. Nine command files map to nine skills.

**Skill Files (`skills/*/SKILL.md`):** Each skill's primary file defines trigger patterns, workflow steps, output specifications, and domain knowledge. Skills range from simple (morning-note: a single SKILL.md with format templates) to complex (initiating-coverage: SKILL.md plus 7 reference files and 2 asset files totaling thousands of lines of institutional research methodology).

**Reference Files (`skills/*/references/*.md`):** Extended domain documentation loaded on demand. The initiating-coverage skill has 6 reference files (one per task plus a valuation methodology deep-dive). The earnings-analysis skill has 3 reference files (workflow, report structure, best practices). These are loaded only when their specific task or skill is invoked, keeping context usage efficient.

**Asset Files (`skills/*/assets/*.md`):** Quality standards and templates. The initiating-coverage skill includes a pre-delivery quality checklist (mandatory minimums for page count, chart count, table count, word count, citations) and a complete report template with page-by-page layout specifications.

**Hooks Configuration (`hooks.json`):** Currently an empty array. As the plugin matures, hooks will enable event-driven automation (auto-generating morning notes, triggering model updates on earnings, surfacing catalyst alerts).

---

## Part VII: Troubleshooting & FAQ

### General Issues

**Q1: I installed the equity-research plugin but commands are not appearing. What is wrong?**

Verify that the plugin is properly installed by typing `/help` and checking for equity research commands in the list. If they are missing:
- Confirm you installed from the correct source: `anthropics/financial-services-plugins equity-research`
- Check that the plugin.json file exists at `.claude-plugin/plugin.json` with version 0.1.0
- Try reinstalling: remove the plugin and add it again
- Ensure there are no conflicting plugins with similar command names

**Q2: The plugin works but cannot pull financial data automatically. I have to paste everything manually.**

This means the financial-analysis plugin is either not installed or its MCP servers are not configured. The equity-research plugin accesses live data through the financial-analysis plugin's 11 MCP server connections when both plugins are installed. Install the recommended companion plugin (`claude plugins add anthropics/financial-services-plugins financial-analysis`) to enable automated data retrieval from FactSet, Morningstar, Aiera, MT Newswires, and other connected providers.

**Q3: Claude is using outdated earnings data in its analysis. The numbers are from two quarters ago.**

This is the most critical data quality issue in earnings analysis. The earnings-analysis skill includes mandatory timeliness verification for exactly this reason. If Claude is using stale data:
- Verify the skill's data freshness check ran (Claude should explicitly state today's date and the earnings release date)
- Ensure web search MCP is configured so Claude can search for latest earnings
- If the issue persists, explicitly tell Claude: "Search for the most recent earnings for [company]. Do not use training data."

**Q4: The initiating coverage command tried to run all five tasks at once. I expected single-task mode.**

The skill is designed for single-task execution. If Claude attempted to chain tasks, it likely misinterpreted your request. Use explicit task references:
- "Do Task 1 for [company]" (not "Create an initiation report for [company]")
- Each task should be a separate conversation turn
- After completing one task, explicitly request the next

### Earnings & Analysis Issues

**Q5: The earnings update report is too short. I expected 8-12 pages but got 4-5 pages.**

The earnings-analysis skill has explicit length requirements (8-12 pages, 3,000-5,000 words, 8-12 charts). If the output is below minimum:
- Check that all chart generation completed (charts add significant page count)
- Verify that segment-by-segment analysis was included (not just top-level results)
- Ensure the thesis update section was fully written (not abbreviated)
- The quality checklist in `references/best-practices.md` specifies every section that must be present

**Q6: The earnings preview shows consensus estimates that do not match what I see on Bloomberg.**

Consensus estimates change daily and vary by source. The plugin notes the source and date of every estimate. Differences can arise from:
- Timing: Bloomberg consensus may have been updated after the plugin's search
- Source: Different aggregators include different analyst estimates
- Always verify critical consensus numbers against your primary data source before distribution
- Consider specifying your own consensus numbers: "Use revenue consensus of $12.5B and EPS of $0.91"

**Q7: The morning note is too long. My team expects a one-page note.**

The morning-note skill is designed for one-page output. If the note is running long:
- Reduce the coverage universe: "Morning note for my top 5 names only"
- Ask for the short format: "Keep it to one page, prioritize the Top Call and Overnight Developments only"
- Eliminate trade ideas if not needed: "Skip the trade ideas section today"

### Model & Valuation Issues

**Q8: The financial model has circular references or broken formulas.**

Financial models should have no circular references. If they appear:
- The model-update skill's quality check should flag these automatically
- Common causes: interest expense linked to debt balance linked to cash flow linked back to interest
- Ask Claude to rebuild the problematic section without circular dependencies
- For the initiating-coverage Task 2, verify all 6 tabs have balance checks passing

**Q9: The DCF sensitivity table shows unrealistic price targets in the extreme scenarios.**

This is expected behavior -- sensitivity tables intentionally show wide ranges to illustrate how sensitive the valuation is to key assumptions. The extreme corners (low WACC + high growth, or high WACC + low growth) are boundary cases, not expected outcomes. Focus on the base case cell and the range within 100bps of your base WACC and growth rate assumptions.

**Q10: The comparable company analysis does not include the statistical summary (max/75th/median/25th/min).**

The statistical summary is mandatory for the initiating-coverage Task 3 valuation analysis. If it is missing:
- This is a quality failure -- the `assets/quality-checklist.md` explicitly requires it
- Ask Claude to regenerate the comps table with the full statistical summary
- The summary should include max, 75th percentile, median, 25th percentile, and minimum for every valuation multiple

### Workflow & Process Issues

**Q11: I want to use the initiating-coverage skill for a private company, but it assumes SEC filings are available.**

The skill handles both public and private companies, but with different data approaches:
- For public companies: SEC filings (10-K, 10-Q) are the primary data source
- For private companies: Use company website, press releases, LinkedIn for bios, Crunchbase for funding history, and comparable public company data for financial benchmarking
- Task 2 (Financial Modeling) has explicit instructions for private companies: gather available data, estimate revenue from press releases, use comparable company margins, and document all assumptions
- The research document may be shorter if fewer public data sources are available

**Q12: Can I use the thesis tracker across multiple sessions?**

Yes, but you need to reference previous output explicitly. Within a single session, thesis data persists naturally. Across sessions:
- Save thesis scorecards as files (Claude can save to markdown)
- Reference previous thesis data when starting a new session: "Load my Shopify thesis from [file path]"
- Consider maintaining a thesis directory with one file per position for easy reference

**Q13: How do I get the plugin to use my firm's specific rating scale instead of Buy/Hold/Sell?**

Create a local settings file (see Part V) that specifies your firm's rating scale. For example:
- "Rating scale: Outperform / Market Perform / Underperform"
- "Rating scale: Strong Buy / Buy / Neutral / Sell / Strong Sell"
- Claude will use your specified scale in all output once configured

**Q14: The sector overview produced a high-level report. I needed a deep dive with detailed company profiles.**

Specify the depth and purpose when invoking the command:
- "Create a deep-dive sector report (20-30 pages) on semiconductor equipment"
- "Include detailed profiles for the top 8 companies with valuation analysis"
- "This is for client distribution -- include investment recommendations"
- The sector-overview skill supports both high-level (5-10 pages) and deep-dive (20-30 pages) formats

**Q15: I ran a stock screen but the results seem generic. How do I get more targeted ideas?**

Provide more specific criteria:
- Instead of "find value stocks" try "screen for mid-cap industrials trading below 12x NTM EBITDA with positive estimate revisions and insider buying in the last 90 days"
- Combine quantitative and thematic criteria: "companies benefiting from US reshoring with revenue acceleration and margin expansion"
- Specify what you do not want: "exclude companies with >3x net debt/EBITDA or negative FCF"
- The idea-generation skill works best with specific, falsifiable screening criteria

### Compliance & Regulatory Considerations

**Q16: Does the plugin enforce compliance blackout periods around earnings?**

The plugin does not enforce compliance blackout periods. Firms should configure CLAUDE.md overrides to restrict publishing during quiet periods -- for example, adding a rule like "Do not generate or distribute research reports for [tickers] between [dates]" to the local settings file described in Part V.

**Q17: How should I handle material non-public information (MNPI) when using the plugin?**

Analysts must ensure data provided to the plugin does not include material non-public information. The plugin processes whatever data it receives -- compliance responsibility remains with the user. Do not paste non-public management commentary, pre-release financials, or insider information into any skill or command.

**Q18: Does the plugin support MiFID II research audit trail requirements?**

For MiFID II compliance, retain all intermediate outputs. The plugin's file-based workflow creates an auditable trail of research inputs and outputs -- each task in the initiating-coverage workflow, for example, produces a discrete file (research document, financial model, valuation analysis, charts) that documents the analytical process from raw data to published conclusion.

---

*This handbook covers the Equity Research plugin version 0.1.0 from the Anthropic Financial Services Plugins marketplace. The plugin is authored by Anthropic FSI and works best alongside the financial-analysis plugin for automated data connectivity. For updates, check the plugin's marketplace listing in Cowork Plugin Settings.*

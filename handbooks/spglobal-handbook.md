# S&P Global Handbook

**The Definitive Guide to the Claude Cowork S&P Global Plugin**

---

**Plugin Name:** sp-global
**Version:** 1.0.0
**Author:** Kensho Technologies (spglobal-agent-skills-maintainers@kensho.com)
**Description:** S&P Global - Financial data and analytics skills including company tearsheets, earnings previews, and transaction summaries
**Plugin Pack:** Anthropic Financial Services Plugins (Partner-Built)

---

## Table of Contents

1. [Part I: Overview and Quick Start](#part-i-overview-and-quick-start)
2. [Part II: Invoking Skills (No Commands)](#part-ii-invoking-skills-no-commands)
3. [Part III: Skills Deep Dive](#part-iii-skills-deep-dive)
4. [Part IV: Connectors and MCP Servers](#part-iv-connectors-and-mcp-servers)
5. [Part V: Customization and Extension](#part-v-customization-and-extension)
6. [Part VI: File Reference](#part-vi-file-reference)
7. [Part VII: Troubleshooting and FAQ](#part-vii-troubleshooting-and-faq)

---

## Part I: Overview and Quick Start

### What This Plugin Does

The S&P Global plugin brings institutional-grade financial data and AI-assisted analytics directly into your Claude workflow. Built by Kensho Technologies -- the AI and machine learning subsidiary of S&P Global -- this plugin connects Claude to S&P Capital IQ data through a dedicated MCP server, enabling you to generate professional company tear sheets, earnings preview reports, and venture funding digests entirely through natural language conversation.

This is not a toy. The outputs are the same deliverables that equity analysts, investment bankers, and corporate development professionals produce daily -- company one-pagers, pre-earnings research notes, and weekly deal flow slides -- grounded in live S&P Capital IQ data rather than stale training knowledge.

S&P Global Market Intelligence (via its Kensho AI division) competes with Bloomberg Terminal, FactSet, and Refinitiv for financial data delivery. This plugin brings Capital IQ data directly into the Claude workflow, eliminating the context-switching between terminal applications and AI assistants that slows down research processes. For teams already invested in the S&P ecosystem, this is native AI integration rather than a bolt-on.

**This is a partner-built plugin.** Unlike Anthropic's first-party Cowork plugins, the S&P Global plugin is developed and maintained by Kensho Technologies, a division of S&P Global. It ships within the Anthropic Financial Services Plugins collection but is wholly independent: it carries its own MCP server, its own data pipeline, and its own Apache 2.0 license. It does not depend on the Anthropic financial-analysis core plugin or any other plugin to function.

**This is a standalone, skills-only plugin.** The S&P Global plugin contains zero slash commands. There is no `/tear-sheet` or `/earnings-preview` to invoke. Instead, its three skills activate conversationally -- you describe what you need, and Claude matches your request to the appropriate skill automatically. This design reflects the plugin's cross-platform philosophy: the same skill files work in Claude Cowork, ChatGPT, Microsoft Copilot, or any AI platform that supports persistent instructions.

**Important Disclaimer:** Generated outputs and data are not guaranteed to be correct. The plugin's skills produce AI-generated analysis grounded in S&P Capital IQ data, but all outputs should be verified for correctness before use in investment decisions, client deliverables, or regulatory filings. The data layer is authoritative; the AI-generated narrative and synthesis are analytical aids, not replacements for professional judgment.

### Who This Plugin Serves

**For Equity Research Analysts:** You spend hours each quarter assembling pre-earnings notes -- pulling consensus estimates, reviewing transcripts, computing peer valuations, charting stock performance. The earnings-preview skill compresses that workflow into a single conversation. It pulls 8 quarters of financials, fetches the latest transcript, identifies 5-7 public comps, computes LTM and NTM P/E ratios, runs Kensho Grounding searches for analyst ratings and sector intelligence, and renders a self-contained 4-5 page HTML report with interactive Chart.js charts and a fully sourced appendix. The tear-sheet skill in equity research mode generates a dense single-page snapshot with valuation multiples, consensus estimates, financial summary, and earnings highlights -- the exact format analysts scan before a morning meeting. Under MiFID II research unbundling rules, sell-side research budgets have been cut significantly, increasing pressure on analysts to produce more with fewer resources. The plugin's automated tear sheet and earnings preview capabilities directly address this cost-efficiency mandate -- what previously required 2-3 hours of manual Capital IQ work and analyst time can be produced in minutes, freeing capacity for higher-value original research and client engagement.

**For Investment Bankers:** Every pitch book needs company profiles, and every profile needs current data. The tear-sheet skill in IB/M&A mode produces a transaction-context company profile with segment breakdowns, 3-year financials plus LTM, trading comps with peer columns, M&A activity tables with deal values, and business relationship maps. The M&A activity table uses accent-colored headers to catch the eye on a scan. What typically requires a first-year analyst and 2-3 hours of Capital IQ work becomes a 10-minute conversation.

**For Corporate Development Teams:** When evaluating acquisition targets, you need profiles that answer "should we buy this, and what would integration look like?" The corp dev tear sheet variant delivers strategic fit analysis (customer overlap, technology complement, competitive displacement), R&D intensity metrics, capital structure analysis framed for acquisition context, peer valuation comps, and integration considerations with actionable diligence items. The output reads like an internal evaluation memo, not a pitch book page.

**For Sales and Business Development:** Walking into a client meeting without knowing the prospect's strategic priorities is a missed opportunity. The sales/BD tear sheet produces a briefing document with a plain-language company overview, strategic priorities extracted from the latest earnings call, a simplified financial snapshot (revenue, gross margin, headcount), key relationship maps (customers, vendors, partners, competitors), and conversation starters tagged by meeting persona (CTO, CFO, VP Strategy). It is the most narrative-driven tear sheet variant -- designed for commercial teams, not finance professionals.

### Prerequisites

The S&P Global plugin requires an active subscription to S&P Global data:

| Subscription | What It Provides |
|---|---|
| S&P Global LLM-ready API | MCP server access for AI-native integration. Recommended for Claude workflows. |
| S&P Capital IQ Pro | Full desktop platform. Data accessible through the LLM-ready API MCP server. |

You will also need a paid Claude plan (Pro, Max, Team, or Enterprise) and the Claude Desktop app for macOS or Windows.

### Installation

**Cowork (recommended):**

1. Open Claude Desktop and navigate to the **Cowork** tab
2. Click **Customize with Plugins**
3. In Browse Plugins, select **Personal**
4. Click the **plus sign "+"** to add the plugin
5. Authenticate with your S&P Global credentials when prompted

**Claude Code CLI:**

```bash
claude plugins add anthropics/financial-services-plugins spglobal
```

**Individual skills (without the full plugin):**

You can install individual skills in Claude Desktop without the plugin wrapper:

1. Open **Settings** > **Capabilities** > **Skills**
2. Click **Add**
3. Upload the skill file(s) from the plugin repository

### First Walkthrough: Generate a Tear Sheet

Once installed, try this immediately:

> "Generate an equity research tear sheet for NVIDIA."

Claude will:

1. Recognize the tear-sheet skill trigger ("tear sheet" + company name)
2. Ask you to confirm the audience type (equity research, IB/M&A, corp dev, or sales/BD) if not specified
3. Pull live data from S&P Capital IQ via the Kensho MCP server -- company profile, 4 years of financials, valuation multiples, consensus estimates, latest earnings call highlights
4. Compute derived metrics (margins, growth rates, FCF conversion) and validate arithmetic
5. Generate a professionally formatted Word document following institutional tear sheet conventions
6. Save the output as `Nvidia_TearSheet_EquityResearch_[date].docx`

The entire process takes a few minutes. The output is a production-quality document with a navy header banner, two-column key-value layout, alternating-row financial tables, and a standardized footer on every page.

---

## Part II: Invoking Skills (No Commands)

### Skills-Only Architecture

The S&P Global plugin is a **skills-only** plugin. It contains zero slash commands. You will never type `/tear-sheet` or `/earnings-preview` -- those commands do not exist.

Instead, the plugin's three skills are triggered conversationally. Each skill has a `description` field in its SKILL.md frontmatter that tells Claude when to activate it. When your message matches a skill's trigger pattern, Claude loads that skill's full instruction set and executes its workflow.

This means you interact with the plugin entirely through natural language. The skill activation is invisible to you -- Claude simply begins executing the appropriate workflow when it recognizes your intent.

### How to Trigger Each Skill

#### Tear Sheet Skill

The tear-sheet skill activates on any of these request patterns:

- "Generate a tear sheet for [Company]"
- "Company one-pager for [Company]"
- "Company profile for [Company]"
- "Fact sheet for [Company]"
- "Company snapshot for [Company]"
- "Company overview document for [Company]"
- "Equity research summary for [Company]"
- "M&A company profile for [Company]"
- "Corporate development target profile for [Company]"
- "Sales meeting prep document for [Company]"

You can specify the audience type inline or wait for Claude to ask:

> "Generate an IB/M&A tear sheet for Palantir."

> "I need a corp dev target profile for Datadog -- we're evaluating it as an acquisition target for our observability platform."

> "Create a sales/BD briefing on Salesforce. I'm meeting their CDO next week to pitch our data integration product."

If you say "tear sheet" without specifying an audience, Claude will ask which of the four types you want.

#### Earnings Preview Skill (Beta)

The earnings-preview skill activates when you reference an upcoming earnings report:

- "Give me an earnings preview for Salesforce"
- "Earnings preview for CRM"
- "What should I watch for in NVIDIA's next earnings?"
- "Pre-earnings research note for Walmart"

The skill accepts a single company ticker. It runs a multi-phase research workflow: company profile, transcript analysis, competitor identification, Kensho Grounding searches for news and analyst sentiment, 8 quarters of financials, and segment data. The output is a self-contained HTML file with interactive charts.

> "Earnings preview for MSFT"

#### Funding Digest Skill

The funding-digest skill activates on deal flow and transaction summary requests:

- "Give me a deal flow digest for this week"
- "Weekly funding recap for AI and fintech"
- "What deals closed in cybersecurity recently?"
- "Transaction roundup for my coverage universe"
- "Capital markets update"
- "Summarize recent funding activity in biotech"

The skill asks for sectors and a time period, then builds a company universe, pulls funding rounds from S&P Capital IQ, and generates a single-slide PowerPoint with key takeaways, stat cards, and a deal table with Capital IQ links.

> "Deal flow digest for AI, cybersecurity, and climate tech -- last two weeks"

### What Happens Behind the Scenes

When a skill activates, Claude executes a multi-step workflow defined in the skill's SKILL.md file. Each skill includes:

1. **Input gathering** -- Identifying the company, audience type, time period, or sector
2. **Data retrieval** -- Calling S&P Global MCP tools to pull live financial data
3. **Intermediate file persistence** -- Writing raw data to temporary files immediately after each tool call, protecting against context window compression in long conversations
4. **Calculation and validation** -- Computing derived metrics and verifying arithmetic
5. **Document generation** -- Producing a formatted output (Word, HTML, or PowerPoint depending on the skill)
6. **Quality assurance** -- Validating content and formatting before delivery

This is substantially more complex than a simple command execution. Each skill is effectively a multi-phase research pipeline that happens to be triggered by a conversational prompt.

---

## Part III: Skills Deep Dive

The S&P Global plugin ships with three skills. Each is a complete research and document-generation workflow grounded in S&P Capital IQ data.

### 3.1 Tear Sheet (Flagship Skill)

**Skill name:** `tear-sheet`
**Output:** Professional Word document (.docx)
**Data source:** S&P Capital IQ via Kensho LLM-ready API MCP server

The tear sheet is the plugin's flagship skill and the one most users will reach for first. It generates audience-specific company profiles -- one to two pages of structured financial data, narrative analysis, and visual formatting that match institutional conventions.

What makes this skill distinctive is its four audience-specific reference files. The same underlying data is retrieved for any company, but the output format, section structure, narrative tone, and analytical emphasis change entirely depending on who will read the document. This is not cosmetic reformatting -- each audience variant defines its own query plan, section priority, page budget, cut order, and synthesis requirements.

#### Workflow

1. **Identify inputs:** Company name or ticker, audience type, optional comparable companies, optional page length preference
2. **Read the audience-specific reference file** to determine sections, query plan, and formatting
3. **Pull data via S&P Global MCP** -- 4-6 queries depending on the audience type, writing intermediate files after each query
4. **Calculate derived metrics** -- margins, growth rates, efficiency ratios, capital structure computations
5. **Verify data files** -- confirm all intermediate files are present and populated
6. **Generate DOCX** -- formatted Word document with navy header banner, two-column key-value layout, section headers with hairline rules, alternating-row tables, and standardized footer

#### The Four Audience Types

##### Equity Research

**Purpose:** Dense snapshot for buy-side or sell-side analysts evaluating an investment.

**Default page length:** 1 page. Density is the convention -- single-page tear sheets are standard in equity research.

**Key sections:**
- Company header with stock price, 52-week range, market cap, EV, shares outstanding, beta
- Business description (2-3 sentences, thesis-oriented -- not the CIQ company summary verbatim)
- Valuation snapshot with trailing and forward (NTM) multiples: P/E, EV/EBITDA, EV/Revenue, P/FCF, dividend yield
- Consensus estimates: revenue, EPS, EBITDA for current and next fiscal year, plus analyst price target and Buy/Hold/Sell distribution
- Financial summary (3-year) with revenue, growth, margins, net income, EPS, FCF, net debt
- Revenue and segment breakdown with YoY growth
- Recent earnings highlights with guidance, beat/miss context, and segment-level performance
- Stock performance (cut first if space-constrained)

**Formatting:** 8pt financial tables, 8.5pt body text, 6pt section spacing. This is the tightest, most compressed tear sheet variant. Every half-point of font size matters on a one-pager.

**Realistic output example:**

A request like "Equity research tear sheet for S&P Global" would produce a single-page document with:

| Metric | Trailing | Forward (NTM) |
|---|---|---|
| P/E | 38.2x | 31.5x |
| EV/EBITDA | 24.7x | 21.3x |
| EV/Revenue | 11.8x | 10.9x |
| P/FCF | 30.1x | 26.4x |

| Metric ($M) | FY2022 | FY2023 | FY2024 |
|---|---|---|---|
| Revenue | 11,181 | 12,497 | 13,159 |
| Revenue Growth % | 3.8% | 11.8% | 5.3% |
| Gross Margin % | 68.2% | 70.1% | 72.4% |
| EBITDA | 5,412 | 6,284 | 6,891 |
| EBITDA Margin % | 48.4% | 50.3% | 52.4% |

##### Investment Banking / M&A

**Purpose:** Company profile in transaction context for pitch books, target screening, or acquirer evaluation.

**Default page length:** 1-2 pages. IB profiles routinely extend to a second page when segment and M&A data is rich.

**Key sections:**
- Company header with market cap/valuation, enterprise value, ownership structure
- Business overview in pitchbook prose (characterize revenue model, name customer base at scale, identify competitive moats, frame growth vectors)
- Revenue and segment breakdown with YoY growth per segment
- Financial summary (3-year + LTM) with full income statement metrics, margins, and FCF
- Capital structure: total debt, cash, net debt, net debt/EBITDA, credit rating
- Trading comps with peer columns: EV/Revenue (NTM), EV/EBITDA (NTM), revenue growth, EBITDA margin
- M&A activity: the company's own transactions and comparable sector transactions with deal values
- Key business relationships: customers, suppliers, partners, competitors with descriptors
- Ownership snapshot (data permitting)

**Signature feature:** The M&A activity table uses accent-colored headers (#2E75B6 fill with white text) -- the only table in any tear sheet variant that departs from the standard light blue header. This visual distinction helps bankers locate deal data on a scan.

**Realistic output excerpt:**

| Date | Target | Deal Value ($M) | Type | Rationale |
|---|---|---|---|---|
| Nov 2024 | Visible Alpha | 540 | Acquisition | Consensus estimate aggregation |
| Jan 2023 | ChartIQ (S&P acquired) | 185 | Acquisition | Charting and visualization |
| Dec 2022 | TechInsights (IHS Markit) | N/A | Divestiture | Non-core semiconductor IP |

##### Corporate Development

**Purpose:** Acquisition target evaluation profile for internal strategic teams.

**Default page length:** 1-2 pages. Corp dev teams prefer substance over compression and will not penalize a second page.

**Key sections:**
- Company header with a "Strategic Relevance" tagline -- a single sentence synthesizing why the target is attractive to an acquirer. Written from an analytical perspective, not marketing language. Example: "Dominant position in commodity price benchmarks with regulatory moat and 70%+ gross margins -- a capital-light, high-barrier data asset."
- Business and product overview (4-6 sentences with acquirer's lens -- technology, differentiators, customer segments, strategic direction)
- Revenue mix and customer profile: segment table plus qualitative paragraph on customer concentration, contract structure, geographic mix
- Strategic fit analysis (the signature section): customer overlap, technology/product complement, competitive displacement -- each 2-3 sentences of analytical reasoning, not name-dropping
- Financial summary with R&D expense, R&D as % of revenue, capex, FCF conversion
- Capital structure framed for acquisition context (leverage interpretation)
- Valuation context with peer comp table
- Integration considerations: key risks, integration complexity, synergy signals, open diligence questions

**Signature feature:** The strategic fit analysis is the centerpiece of the corp dev tear sheet. It uses the S&P Capital IQ business relationships data to map customer overlaps, technology complements, and competitive displacement opportunities. Each bucket requires 2-3 sentences of genuine analytical synthesis -- not lists of company names.

##### Sales / Business Development

**Purpose:** Briefing document for client meeting preparation. The most narrative-driven tear sheet variant.

**Default page length:** 1-2 pages. No strict convention -- readability over compression.

**Key sections:**
- Company header (streamlined: name, ticker, HQ, industry, employees, revenue, market cap -- no EV, no beta)
- Company overview in plain language (3-5 sentences a non-finance person can understand)
- Strategic priorities and management commentary: 3-5 thematic bullets extracted from the latest earnings call, each with a bold label and supporting data. Example: "**AI/Data Monetization:** Management is investing aggressively in AI capabilities, allocating $X to R&D in FY2024 and launching three new AI-powered products."
- Financial snapshot (3 rows maximum: revenue, gross margin, employees -- just scale, direction, and health)
- Key relationships and ecosystem: customers, vendors, partners, competitors, each with one-line descriptors
- Recent news and developments with upcoming catalysts
- Conversation starters tagged by meeting persona (CTO, CFO, CDO, VP Strategy) -- each referencing a specific strategic priority and containing at least one specific number, date, or initiative name

**Signature feature:** Conversation starters are the payoff of the sales/BD tear sheet. They are not generic questions -- each one references a specific data point from the tear sheet and is tagged to a meeting persona. Example: *(CTO/CDO)* "Your CEO mentioned $1B in AI investment since 2018 and 20% adoption of the iLEVEL auto-ingestion feature -- how is that changing your analysts' workflows?"

#### Edge Cases

1. **Private companies:** S&P Capital IQ includes private company data, but expect sparser results. The skill automatically skips stock price, 52-week range, beta, consensus estimates, and trading comps. It leans into business overview, relationships, ownership structure, and whatever financials are available. "Private Company" is noted prominently in the header.

2. **User-specified comps:** If you name specific comparable companies, the skill queries each one explicitly for financials and multiples. If you do not specify comps, the skill uses S&P Global's competitors tool to identify 3-5 public peers.

3. **Pending divestitures:** If a company has announced a pending divestiture, the skill flags it in the segment table with a footnote (e.g., "Mobility* -- *Pending divestiture, expected mid-2026") and includes a pro-forma revenue line for corp dev and IB/M&A variants.

4. **Multiple tear sheets in one session:** If you generate multiple tear sheets for the same company (e.g., equity research and IB/M&A), the skill reuses the same retrieved data to ensure identical values for net debt, revenue, EBITDA, margins, and growth rates across all outputs.

5. **Sparse data from tools:** If a specific data point is not returned after a targeted retry, the skill labels it "N/A" or "Not disclosed" rather than fabricating from training knowledge or omitting silently.

6. **Recently IPO'd companies (under 12 months public):** Historical trading data and annual financial metrics will be sparse. The tear sheet automatically adjusts to show available quarters and uses IPO filing data (S-1/F-1) to fill gaps where possible. Expect thinner valuation comps and limited consensus estimate history.

7. **Emerging market companies:** For companies where S&P Capital IQ coverage may be thinner, some sections (institutional ownership, detailed segment data) may return incomplete results. The tear sheet notes data gaps rather than omitting sections entirely, so you can see exactly where coverage limitations exist.

### 3.2 Earnings Preview (Beta)

**Skill name:** `earnings-preview-beta` (note: the internal SKILL.md frontmatter registers this as `earnings-preview-single`, but the directory name `earnings-preview-beta` is the canonical reference users will encounter)
**Output:** Self-contained HTML file (4-5 printed pages)
**Data source:** S&P Capital IQ via Kensho LLM-ready API + Kensho Grounding MCP (search)

The earnings preview skill generates a professional equity research pre-earnings note for a single company. This is the most data-intensive skill in the plugin -- it executes a 7-phase research pipeline, pulls data from two MCP servers (S&P Capital IQ for structured financial data and Kensho Grounding for news, analyst sentiment, and sector intelligence), and produces an interactive HTML report with Chart.js visualizations.

The "beta" designation reflects that this skill is actively evolving. The core workflow is production-ready, but Kensho is continuing to refine the output format and data coverage.

#### Workflow

**Phase 1: Company Profile and Setup**
- Parse ticker, establish current reporting period
- Pull company info, business summary, upcoming earnings date and fiscal quarter

**Phase 2: Earnings Transcript Analysis**
- Fetch the most recent completed earnings call transcript
- Extract verbatim quotes (copy-pasted exactly, never paraphrased), forward guidance, key drivers, headwinds/risks, analyst Q&A themes, and themes to watch next quarter
- All quotes are attributed to specific speakers with titles and context (prepared remarks vs. Q&A)

**Phase 3: Competitor Analysis**
- Identify top 5-7 public competitors
- Pull 12 months of daily prices, 8 quarters of EPS, current market cap, and forward consensus estimates for every company
- All data written to intermediate CSV files immediately after each tool call

**Phase 4: News, Estimates, and Sector Intelligence (via Kensho Grounding)**
- Five mandatory search queries: earnings estimates/consensus, analyst ratings/price targets, risks/bear case, recent news/developments, sector outlook/trends
- Every finding recorded with its source URL for the appendix

**Phase 5: Financial Data Collection**
- 8 quarters of revenue, gross profit, operating income, EBITDA, net income, diluted EPS
- Segment revenue data (8 quarters for YoY comparisons)
- Historical earnings dates for stock chart annotations

**Phase 6: Verification and Calculations**
- Read all intermediate files back into context
- Calculate margins, growth rates, LTM and NTM P/E ratios, stock returns
- Cross-check: verify segment YoY has actual prior-year data, confirm all stock return base dates are identical across tickers, validate multi-step calculations
- Write all derived values to calculations.csv with full formulas and components

**Phase 7: Generate the HTML Report**
- Read all intermediate files again as the single source of truth
- Generate self-contained HTML with embedded CSS and Chart.js charts

#### Report Structure

**Page 1: Cover and Thesis**
- AI disclaimer banner
- Header: company name, ticker, industry, report date
- Thematic title specific to the quarter (e.g., "Walmart Inc. (WMT) Q4 FY2026 Earnings Preview: Holiday Harvest -- Can Furner's First Print Confirm the $1T Thesis?")
- Executive thesis: 2-3 paragraphs with 4-6 bullet points covering EPS estimate vs. consensus, guidance expectations, key metrics to watch, stock-moving catalysts, key debates
- Management quotes woven into the narrative as supporting evidence

**Page 2: Estimates, Themes, and News**
- Consensus estimates table: metric, consensus, "our estimate," YoY change (with color-coded positive/negative)
- Key metrics beyond headline EPS (3-5 items)
- Themes to watch (3-5 forward-looking bullets)
- Recent news and developments (3-5 bullets, most recent first)

**Pages 3-5: Figures**
- Figure 1: Quarterly Revenue and Diluted EPS (bar/line combo, 8 quarters)
- Figure 2: Margin Trends -- Gross and Operating % (dual line chart)
- Figure 3: Revenue Growth YoY % (conditional green/red bars)
- Figure 4: Business Segment Revenue table with % of total and YoY change
- Figure 5: 1-Year Stock Price with Earnings Dates (price line with vertical annotation lines)
- Figure 6: Stock Performance vs. Competitors (indexed to 100)
- Figure 7: LTM P/E vs. Competitors (horizontal bar chart)
- Figure 8: Competitor Comparison table (market cap, LTM P/E, NTM P/E, YTD %, 1-Year %)

**Appendix: Data Sources and Calculations**
- Every claim in the report -- numeric and non-numeric -- has a corresponding row in the appendix
- Every number in the report body is a clickable hyperlink scrolling to its appendix entry
- Source column shows exact MCP function calls with parameters, verbatim transcript quotes with key_dev_id, and Kensho search results with clickable source URLs
- Calculated values show full formulas with hyperlinked components

#### Realistic Output Excerpt

For a request like "Earnings preview for CRM" (Salesforce), the consensus estimates table might look like:

| Metric | Consensus | Our Estimate | YoY Change |
|---|---|---|---|
| Revenue | $10.24B | $10.28B | +8.4% |
| Diluted EPS | $2.78 | $2.82 | +18.2% |
| Gross Margin | 77.1% | 77.3% | +1.2pp |
| Operating Income | $3.12B | $3.18B | +22.5% |
| RPO Growth | +12.0% | +12.5% | -- |

The competitor comparison table might include:

| Ticker | Company | Mkt Cap ($B) | LTM P/E | NTM P/E | YTD % | 1-Yr % |
|---|---|---|---|---|---|---|
| CRM | Salesforce | 282.4 | 46.2x | 28.1x | +12.3% | +18.7% |
| NOW | ServiceNow | 198.7 | 68.4x | 42.5x | +8.1% | +24.2% |
| WDAY | Workday | 72.3 | 41.8x | 30.2x | +5.4% | +11.9% |
| HUBS | HubSpot | 31.2 | 72.1x | 48.3x | +14.8% | +22.1% |

#### Edge Cases

1. **Non-standard fiscal years:** The skill never infers fiscal quarters from calendar dates. It uses the fiscal quarter exactly as stated in the earnings call name returned by the S&P Capital IQ tools (e.g., Walmart's February report covers Q4 FY2026, not Q4 2025).

2. **Sparse segment data:** If prior-year segment data is not available for YoY comparison, the skill states "y/y not available" rather than estimating.

3. **Thinly covered companies:** If analyst consensus data is limited, the consensus estimates section includes whatever the tools return (even just revenue and EPS) and notes the limited coverage.

4. **Kensho Grounding returns no results:** If a search query returns empty, the skill rephrases and retries. If still empty, it notes "data not available" rather than falling back to web search or training knowledge.

5. **Negative base EPS:** If computing YoY EPS growth with a negative base quarter, the skill uses "n.m." (not meaningful) rather than producing a misleading percentage.

### 3.3 Funding Digest

**Skill name:** `funding-digest`
**Output:** Single-slide PowerPoint (.pptx)
**Data source:** S&P Capital IQ via Kensho LLM-ready API MCP server

The funding digest skill generates an analyst-quality single-slide PowerPoint summarizing recent venture funding activity across sectors you specify. It is designed for weekly or periodic deal flow briefings -- the kind of slide a venture analyst sends to the partnership every Monday morning.

#### Workflow

**Step 1: Establish Coverage and Period**
- Sectors to cover (e.g., "AI, fintech, biotech")
- Specific companies to track (optional supplement to sector coverage)
- Time period (default: last 7 days)

**Step 2: Build the Company Universe**
- Seed companies from the skill's built-in sector reference (90+ pre-validated seed companies across AI/ML, cybersecurity, cloud infrastructure, fintech, vertical SaaS, biotech, digital health, climate tech, e-commerce, consumer social, logistics, robotics, space/aerospace)
- Pre-validate all seeds against S&P Global's identifier system to catch subsidiaries, acquired companies, and name mismatches
- Expand via S&P Global's competitors tool
- Filter expanded universe by industry, validate, remove subsidiaries and non-operating entities
- Target: 15-40 resolved, operating companies per sector

**Step 3: Pull Funding Rounds**
- Query all companies for recent funding rounds using `get_rounds_of_funding_from_identifiers`
- Extract: transaction ID, announcement date, close date, amount raised, pre-money valuation, post-money valuation, lead investors, round type, security terms, advisors, pricing trend (up/down/flat)
- Enrich with detailed round information via `get_rounds_of_funding_info_from_transaction_ids`

**Step 4: Pull Company Context**
- For notable deals, fetch company descriptions for narrative context

**Step 5: Identify Highlights and Trends**
- Flag notable rounds: deals over $100M, down rounds, new unicorns, significant valuation jumps, repeat raisers
- Identify trends: total capital deployed, hottest sub-sectors, stage distribution, most active investors, geographic concentration, valuation direction
- Distill 3-5 key takeaways -- concise, data-backed, one sentence each

**Step 6: Generate Company Logos**
- Two-tier pipeline: `simple-icons` npm package for brand SVGs (43% coverage for typical deal flow companies), then `sharp`-generated initial-based fallback for 100% coverage
- All logos 128x128 PNG, displayed at 0.35"-0.5" on the slide

**Step 7: Generate the PowerPoint**
- Single-slide PPTX with monochrome executive design palette
- Header bar: title, period, sectors, date
- Stat cards: total raised, number of rounds, average pre-money valuation, largest round
- Key takeaways: 3-5 one-line bullets with company logos
- Top deals table: company, round type, announced date, closed date, amount, pre-money, post-money, lead investor, Capital IQ deal link
- Footer with source attribution and AI disclaimer

**Step 8: Quality Assurance**
- Content verification via markitdown
- Visual inspection via PDF conversion
- Deal link URL validation

#### Slide Design

The funding digest slide uses a monochrome executive palette -- black, white, and gray dominate. Color appears only where it carries meaning:

| Element | Color | Purpose |
|---|---|---|
| Header bar | #1A1A1A (near-black) | Title region |
| Primary text | #1A1A1A | Body text, stat numbers, takeaways |
| Secondary text | #6B6B6B (medium gray) | Labels, captions, footer |
| Card backgrounds | #F5F5F5 (off-white) | Stat cards, alternating table rows |
| Deal links | #2B5797 (muted blue) | Capital IQ hyperlinks |
| Down rounds | #C0392B (muted red) | Small dot or tag only -- never a background fill |
| New unicorns | #2E7D32 (muted green) | Small dot or tag only |

This design philosophy ensures the slide looks correct printed on a black-and-white printer. Company logos are the only full-color elements.

#### Realistic Output Description

For a request like "Weekly deal flow digest for AI and cybersecurity," the slide might show:

**Stat cards:**
- $3.8B Raised | 12 Rounds | $2.1B Avg Pre-Money | $1.2B Largest Round

**Key takeaways:**
- "AI infrastructure raised $2.9B across 7 rounds -- 2.5x the prior week, led by a $1.2B Series D from [Company] at a $8.5B post-money valuation."
- "[Company] closed a $400M Series C at $4.2B pre-money, signaling strong demand for enterprise AI agents."
- "Cybersecurity activity was muted: 3 rounds totaling $185M, all early-stage. No deals above $100M."
- "Down-round activity: 1 of 12 rounds priced below prior valuation -- the AI model training company [Company] at $2.1B vs. $3.8B Series C."

**Deal table columns:**
Company | Type | Announced | Closed | Amount ($M) | Pre-Money ($M) | Post-Money ($M) | Lead Investor | Deal Link

Each "View ->" link in the Deal Link column opens the transaction profile in S&P Capital IQ.

#### Edge Cases

1. **No activity in a sector:** If a sector had zero funding rounds in the period, the skill explicitly notes this on the slide -- absence of activity is informative.

2. **Subsidiaries in the universe:** Companies like DeepMind (Alphabet), GitHub (Microsoft), and BeReal (Voodoo) are detected via their "Operating Subsidiary" status and excluded from funding queries. They are noted as "acquired/subsidiary" for context.

3. **Brand name vs. legal entity mismatches:** S&P Global's identifier system sometimes requires legal names. The skill includes an alias reference table (e.g., Together AI resolves as "Together Computer, Inc.", Character.ai as "Character Technologies, Inc.") and retries with alternates when brand names fail.

4. **Sparse valuation data:** If pre/post-money valuations are undisclosed for most transactions, the stat card substitutes a different metric (e.g., Median Round Size) and notes the data limitation.

5. **Too many deals for one slide:** If more than 6 notable deals, the table shows the top 6 by deal size with a footnote: "+N additional deals not shown."

---

## Part IV: Connectors and MCP Servers

### S&P Global / Kensho MCP Server

The S&P Global plugin connects to a single MCP server operated by Kensho Technologies:

| Property | Value |
|---|---|
| Server name | `spglobal` |
| Type | HTTP (streamable) |
| Endpoint | `https://kfinance.kensho.com/integrations/mcp` |
| Authentication | S&P Global credentials (configured during plugin installation) |
| Data source | S&P Capital IQ |
| Operator | Kensho Technologies, LLC |

This MCP server provides structured tools for:

- **Company information:** Profile, business summary, sector/industry classification, headquarters, employees
- **Financial data:** Income statement, balance sheet, cash flow statement line items by period (quarterly and annual)
- **Market data:** Stock prices (daily), market capitalization, shares outstanding
- **Valuation:** Trailing and forward multiples (P/E, EV/EBITDA, EV/Revenue)
- **Consensus estimates:** Revenue, EPS, EBITDA estimates by period with analyst count
- **Earnings:** Upcoming and historical earnings dates, call transcripts
- **Business relationships:** Customers, suppliers, partners, competitors
- **Segments:** Revenue by business segment
- **M&A activity:** Acquisitions, divestitures, deal values
- **Funding rounds:** Venture capital rounds, investors, valuations, transaction IDs
- **Competitors:** Competitor identification from multiple sources

### Kensho Grounding MCP (Earnings Preview Only)

The earnings-preview skill additionally uses a Kensho Grounding search tool for unstructured intelligence:

- Analyst ratings and price target changes
- Risk factors and bear case arguments
- Recent news and material developments
- Sector outlook and macro trends

Each search result includes a source URL that flows through to the report's appendix for full traceability.

### Authentication and Data Access

Access to the S&P Global MCP server requires one of:

1. **S&P Global LLM-ready API subscription** -- Purpose-built for AI integrations. Follow the setup guide at docs.kensho.com/llmreadyapi/mcp/third-party/claude.

2. **S&P Capital IQ Pro subscription** -- The desktop platform. Data is accessible through the LLM-ready API MCP endpoint.

Authentication is handled during plugin installation in Cowork. Once configured, the MCP server connection persists across sessions.

### Coverage and Data Refresh

S&P Capital IQ covers:

- Public companies globally (60,000+)
- Private companies (millions, though data density varies)
- Financial data updated as filings are processed
- Market data refreshed daily (intraday for prices)
- Consensus estimates updated as analyst reports are published
- Earnings transcripts available within hours of the call
- M&A transactions updated as deals are announced and closed

**Important:** The MCP server returns data as-of the latest available in S&P Capital IQ. Market data (prices, market cap) reflects the most recent trading day. Financial data reflects the most recent filing. There is no guaranteed SLA for data freshness -- it depends on S&P Global's processing pipeline.

### Independence from Other Plugins

The S&P Global plugin is fully standalone. It does **not** require or interact with:

- Anthropic's financial-analysis core plugin
- Any other Cowork plugin
- Any external API beyond the Kensho MCP endpoints

If you have other financial plugins installed (such as Anthropic's finance plugin for accounting workflows), they operate independently. The S&P Global plugin's MCP server is separate from any MCP servers configured by other plugins.

---

## Part V: Customization and Extension

### CLAUDE.md Overrides

The most powerful customization mechanism is your project or organization CLAUDE.md file. Because the S&P Global plugin's skills are markdown-based instructions, you can layer additional instructions on top via CLAUDE.md to adapt the plugin for your firm's specific needs.

**Firm-specific templates:**

```markdown
## S&P Global Plugin Overrides

### Tear Sheet Customization
- Use Calibri font instead of Arial for all tear sheets
- Replace the navy (#1F3864) header color with our brand color (#0C2340)
- Add our firm's logo to the header banner
- Replace the standard disclaimer with: "Prepared by [Firm Name] Research. For internal use only. Not investment advice."
- For equity research tear sheets, always include a "Thesis Summary" section after Business Description with our standard bull/base/bear format
```

**Coverage universe defaults:**

```markdown
### Default Settings
- When I ask for a funding digest without specifying sectors, use: AI/ML, Fintech, Enterprise SaaS, Cybersecurity
- For tear sheets without specified comps, always include these peers: [list]
- Default time period for funding digests: last 14 days (not 7)
```

**Output conventions:**

```markdown
### Output Formatting
- Save all tear sheets to ~/Documents/Research/TearSheets/ instead of the default output directory
- Use "FY25" format for fiscal years, not "FY2025"
- All currency in GBP unless otherwise specified (we are a London-based firm)
```

### Modifying Skill Files Directly

Since the plugin is Apache 2.0 licensed, you can fork and modify the skill files themselves. Common modifications:

- **Adding sections:** Insert a new section definition in the appropriate reference file (e.g., adding a "Regulatory Risk" section to the corp dev tear sheet)
- **Changing audience types:** Create a fifth audience variant by adding a new reference file under `skills/tear-sheet/references/`
- **Adjusting query plans:** Modify which data is pulled and in what order for each audience type
- **Changing output format:** Switch from DOCX to HTML or PDF by modifying the format step in SKILL.md

### Complementing with Anthropic's Financial Analysis Plugin

While the S&P Global plugin is standalone, it complements Anthropic's finance plugin effectively:

| S&P Global Plugin | Anthropic Finance Plugin |
|---|---|
| External market data and analytics | Internal accounting and financial operations |
| Company tear sheets, earnings previews | Journal entries, reconciliations, variance analysis |
| S&P Capital IQ data | Your ERP/data warehouse data |
| Research and deal screening | Month-end close and audit support |

A typical complementary workflow: use the S&P Global plugin to generate a tear sheet on a potential acquisition target, then use Anthropic's finance plugin to model the accounting implications of the transaction (purchase price allocation, goodwill calculations, pro-forma adjustments).

### Cross-Platform Usage

The skills in this plugin are plain markdown files. They work beyond Claude Cowork:

- **ChatGPT:** Paste skill content into Custom Instructions or upload as a Project knowledge file
- **Microsoft Copilot:** Add to custom prompts or Copilot Studio knowledge sources
- **Other AI platforms:** Any platform supporting system prompts or persistent instructions can load the skill markdown

The MCP server integration is platform-specific (configure the Kensho endpoint per your platform's MCP support), but the skill instructions themselves are universal.

---

## Part VI: File Reference

### Plugin Root

| File | Purpose |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest: name (`sp-global`), version (`1.0.0`), author (Kensho Technologies), description, MCP server configuration, keywords, homepage, repository |
| `.mcp.json` | MCP server declaration: `spglobal` server at `https://kfinance.kensho.com/integrations/mcp` (HTTP type) |
| `README.md` | Plugin documentation: skill descriptions, installation instructions, usage guide for multiple platforms, license information |
| `LICENSE` | Apache License 2.0 (Copyright 2026-present Kensho Technologies, LLC) |

### Skills Directory

| File | Purpose |
|---|---|
| `skills/tear-sheet/SKILL.md` | Tear sheet skill definition: style configuration (colors, typography, layout), component functions (JavaScript for DOCX generation), 4-step workflow, data integrity rules, intermediate file schemas, content quality rules |
| `skills/tear-sheet/LICENSE` | Apache 2.0 license for tear-sheet skill |
| `skills/tear-sheet/references/equity-research.md` | Equity research audience variant: query plan (6 steps), section definitions (9 sections), formatting notes, page budget guidance |
| `skills/tear-sheet/references/ib-ma.md` | IB/M&A audience variant: query plan (6 steps), section definitions (8 sections with M&A activity as signature), page budget and cut order |
| `skills/tear-sheet/references/corp-dev.md` | Corp dev audience variant: query plan (6 steps), section definitions (8 sections with strategic fit analysis as signature), page budget and cut order |
| `skills/tear-sheet/references/sales-bd.md` | Sales/BD audience variant: query plan (3 steps), section definitions (7 sections with conversation starters as signature), formatting notes |
| `skills/earnings-preview-beta/SKILL.md` | Earnings preview skill definition: 7-phase workflow, data source restrictions, intermediate file rule, fiscal quarter rule, verbatim quote rule, calculation integrity rule, ratio nomenclature rule, hyperlink rule, report structure |
| `skills/earnings-preview-beta/report-template.md` | HTML report template: complete CSS styling, Chart.js helper functions for 7 chart types, section layout specifications |
| `skills/earnings-preview-beta/LICENSE` | Apache 2.0 license for earnings-preview skill |
| `skills/funding-digest/SKILL.md` | Funding digest skill definition: entity resolution rules (6 rules), 9-step workflow, slide layout specification, design specifications (monochrome palette, typography, stat cards, deal table, logo pipeline), error handling |
| `skills/funding-digest/references/sector-seeds.md` | Sector seed companies: 90+ pre-validated companies across 13 sub-sectors, with subsidiary warnings, alias references, and company IDs for known mismatches |
| `skills/funding-digest/LICENSE` | Apache 2.0 license for funding-digest skill |

### Intermediate Files (Generated at Runtime)

The plugin creates temporary files during skill execution to protect data from context window compression:

**Tear sheet intermediate files** (`/tmp/tear-sheet/`):

| File | Format | Content |
|---|---|---|
| `company-profile.txt` | Key-value text | Name, ticker, HQ, sector, market cap, EV, stock price, beta, ownership |
| `financials.csv` | CSV | Period, line item, value, source (4 fiscal years of income statement data) |
| `segments.csv` | CSV | Period, segment name, revenue, source |
| `valuation.csv` | CSV | Metric, trailing, forward, source |
| `consensus.csv` | CSV | Metric, fiscal year, value, source |
| `earnings.txt` | Structured text | Quarter, date, key quotes, guidance, key drivers |
| `relationships.txt` | Structured text | Customers, suppliers, partners, competitors with descriptors |
| `peer-comps.csv` | CSV | Ticker, metric, value, source |
| `ma-activity.csv` | CSV | Date, target, deal value, type, rationale, source |
| `calculations.csv` | CSV | Metric, value, formula, components |

**Earnings preview intermediate files** (`/tmp/earnings-preview/`):

| File | Format | Content |
|---|---|---|
| `company-info.txt` | Key-value text | Ticker, company name, industry, market cap, next earnings date/quarter |
| `transcript-extracts.txt` | Structured text | Verbatim quotes, guidance, key drivers, risks, Q&A themes |
| `financials.csv` | CSV | 8 quarters of revenue, gross profit, operating income, EBITDA, net income, EPS |
| `segments.csv` | CSV | 8 quarters of segment revenue for YoY comparisons |
| `prices.csv` | CSV | 12 months of daily prices for company and all competitors |
| `peer-eps.csv` | CSV | 8 quarters of diluted EPS for company and all competitors |
| `peer-market-caps.csv` | CSV | Current market cap for company and all competitors |
| `consensus-eps.csv` | CSV | Next 4 quarters of consensus mean EPS for NTM P/E calculation |
| `kensho-findings.txt` | Structured text | Search results with source URLs across 5 categories |
| `earnings-dates.csv` | CSV | Historical earnings dates for stock chart annotations |
| `calculations.csv` | CSV | All derived metrics with formulas and components |

---

## Part VII: Troubleshooting and FAQ

### Authentication and Connection

**1. "The MCP server is not responding" or tools return errors.**

The S&P Global MCP server at `kfinance.kensho.com` requires an active subscription. Verify:
- Your S&P Global LLM-ready API or Capital IQ Pro subscription is active
- You completed the authentication flow during plugin installation
- Your network allows HTTPS connections to `kfinance.kensho.com`

If the server was working previously and stopped, your authentication token may have expired. Remove and re-add the plugin to re-authenticate.

**2. "I installed the plugin but Claude does not seem to use S&P Global data."**

Confirm the MCP server is configured by checking your plugin's `.mcp.json` file. It should contain the `spglobal` server entry pointing to `https://kfinance.kensho.com/integrations/mcp`. If the entry is missing, re-install the plugin.

**3. "Can I use this plugin without an S&P Global subscription?"**

No. All three skills require live data from S&P Capital IQ via the Kensho MCP server. Without a subscription, the MCP tools will not return data, and the skills cannot produce outputs. There is no "demo mode" or sample data fallback.

### Skill Activation

**4. "I asked for a tear sheet but Claude did not activate the skill."**

Ensure the plugin is properly installed and the skill files are loaded. Try using explicit trigger language: "Generate a tear sheet for [Company]" or "Company one-pager for [Company]." If the skill still does not activate, check that the `skills/tear-sheet/SKILL.md` file is present in your plugin installation.

**5. "Claude asked me to pick an audience type. Can I skip this?"**

No. The tear-sheet skill requires an audience type because the four variants have fundamentally different sections, query plans, and formatting. Specify the audience in your initial request to skip the prompt: "Generate an equity research tear sheet for NVIDIA."

**6. "I want a tear sheet for a private company but the output is sparse."**

This is expected. S&P Capital IQ includes private company data, but coverage is less dense than for public companies. The skill automatically skips sections that require public-market data (stock price, consensus estimates, trading comps) and leans into qualitative sections (business overview, relationships, strategic fit). A sparse but accurate private company profile is more useful than a fabricated one.

### Data Quality

**7. "Some financial metrics show 'N/A' in my tear sheet."**

The skill only uses data returned by S&P Capital IQ tools. If a data point is not available (the company does not report it, or the tools do not return it), the skill shows "N/A" or "Not disclosed" rather than estimating from training knowledge. This is by design -- Data Integrity Rule 1 prohibits filling gaps with non-authoritative sources.

**8. "The numbers in my tear sheet do not match what I see in Capital IQ Pro."**

Possible causes:
- **Timing:** The MCP server returns the latest available data, which may have been updated since you last checked the desktop platform.
- **Period mismatch:** Verify you are comparing the same fiscal periods. The skill uses actual fiscal year labels (FY2022, FY2023), not relative labels.
- **Derived metrics:** Margins and growth rates are computed from raw data in a dedicated calculation pass. The raw underlying values should match Capital IQ; the derived metrics may differ slightly from Capital IQ's pre-computed versions due to rounding.

If a specific value appears incorrect, check the intermediate files in `/tmp/tear-sheet/` to see exactly what the MCP tools returned.

**9. "The earnings preview shows 'n.m.' for some growth rates."**

"n.m." means "not meaningful." This appears when computing YoY growth from a negative base (e.g., prior-year EPS was negative). A percentage change from a negative number is mathematically misleading, so the skill suppresses it.

**10. "My funding digest shows companies as 'no activity' that I know raised rounds recently."**

S&P Global's identifier system is case-insensitive but spelling-sensitive. Common issues:
- **Brand vs. legal name:** "Together AI" must be queried as "Together Computer, Inc." The skill's sector-seeds reference includes known aliases.
- **Subsidiary status:** Companies like DeepMind (Alphabet) or GitHub (Microsoft) are subsidiaries with zero independent funding rounds. Their capital events are tracked at the parent level.
- **Too early-stage:** Very early-stage companies may not yet be indexed in S&P Global.

The skill follows a pre-validation protocol (Rule 0) and retries with alternate identifiers before marking a company as "no data."

### Output and Formatting

**11. "My tear sheet spilled to 3 pages. How do I keep it to 2?"**

Each audience variant defines a page budget and cut order. If the document exceeds the target:
- **Equity research:** Should be 1 page. Cut stock performance first, then earnings highlights, then segment breakdown.
- **IB/M&A:** Target 2 pages. Cut order: ownership snapshot, comparable sector transactions, business relationships (compress), capital structure, trading comps (reduce peers).
- **Corp dev:** Target 2 pages. Cut order: ownership snapshot, customer analysis prose, valuation context prose, precedent transactions, capital structure prose, strategic fit analysis (compress but never remove).
- **Sales/BD:** Target 1-2 pages. Cut conversation starters first, then recent news.

You can also specify a page preference in your request: "Generate a 1-page IB/M&A tear sheet for Datadog."

**12. "Can I get the tear sheet in PDF instead of Word?"**

The tear-sheet skill outputs DOCX by default because the component functions use docx-js. You can convert the output to PDF after generation, or modify the skill's Step 4 to target a different output format. Since the skill files are Apache 2.0 licensed, you are free to fork and modify the format step.

**13. "The earnings preview HTML file does not render charts."**

The report uses Chart.js loaded from a CDN (`cdn.jsdelivr.net`). Verify:
- You have internet access when opening the HTML file
- Your browser allows loading scripts from `cdn.jsdelivr.net`
- JavaScript is enabled in your browser

The charts render client-side when you open the file. If you need an offline version, you would need to bundle Chart.js locally.

**14. "How do I change the color scheme or fonts in tear sheets?"**

The tear-sheet skill's SKILL.md file contains a Style Configuration section with explicit color constants and typography settings. To change the navy header to your firm's brand color, modify the `PRIMARY` value in the `COLORS` object. To change the font, update the `FONT` constant. You can make these changes via CLAUDE.md overrides (simpler, no file editing) or by modifying the skill file directly (permanent).

**15. "The funding digest Capital IQ links are broken."**

Deal links use the format `https://www.capitaliq.spglobal.com/web/client?#offering/capitalOfferingProfile?id=<transaction_id>`. If a link does not work:
- Verify you are logged into Capital IQ in your browser
- Check that the transaction ID in the URL matches a valid transaction
- Some transactions may have restricted access based on your subscription tier

If the skill generates an invalid transaction ID, the deal link for that row is omitted rather than included as a broken link.

---

*S&P Global plugin v1.0.0 -- Built by Kensho Technologies. Licensed under Apache 2.0.*
*S&P Global, S&P Capital IQ, and Kensho are trademarks of S&P Global Inc. or its affiliates.*
*All plugin outputs are AI-generated. Verify all data before use in investment decisions or client deliverables.*

# Investment Banking Handbook

**The Definitive Guide to the Claude Cowork Investment Banking Plugin**

---

**Plugin Name:** investment-banking
**Version:** 0.2.0
**Author:** Anthropic
**Description:** Investment banking productivity tools: client and market insights, deck creation, financial analysis, and transaction management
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

### What Is the Investment Banking Plugin?

The investment banking plugin transforms Claude into a deal-team member who never sleeps, never forgets a process milestone, and can draft a 50-page CIM while you are on a management call. It provides nine specialized skills and seven slash commands that cover the full lifecycle of a sell-side or buy-side M&A transaction -- from teaser creation and buyer universe development, through CIM drafting and merger modeling, to deal tracking and process correspondence.

This is not a generic finance tool. Every skill was built by and for investment bankers. The CIM builder knows the difference between an executive summary that generates IOIs and one that gets filed under "maybe later." The merger model understands purchase price allocation, synergy phase-in, and breakeven analysis. The pitch-deck skill can populate branded PowerPoint templates with live data while respecting the formatting standards that separate a bulge-bracket deliverable from a homework assignment.

Version 0.2.0 is a plugin in the Anthropic Financial Services Plugins pack. It is designed to complement the financial-analysis plugin, which provides MCP server connections to 11 market data and analytics platforms. The investment-banking plugin supplies the deal-execution intelligence; the financial-analysis plugin supplies optional live data connectivity. Each plugin works independently -- you can paste deal data manually into any IB skill -- but installing both together unlocks automatic data feeds for commands like `/one-pager` and `/merger-model`.

### Why Now

The investment banking industry faces converging pressures that make AI-augmented deal execution not optional but existential. Junior banker retention is in crisis -- banks routinely lose 60-70% of their analyst classes to private equity and technology within two years, driven by 100+ hour weeks spent on work that is repetitive, mechanical, and increasingly automatable. Fee compression from proliferating boutique advisory firms and sponsor-led sell-side processes means banks must service more mandates with fewer people just to hold revenue flat. Meanwhile, M&A deal volume is rebounding from the 2022-2023 correction (itself a pullback from the 2021 peak), creating execution capacity bottlenecks at a time when teams are already stretched thin. And the regulatory environment is intensifying: HSR Act filing threshold changes, expanded CFIUS review scope, and revised FTC merger guidelines all demand more careful antitrust analysis earlier in every process. This plugin addresses the core tension -- more deals, more regulatory complexity, fewer people willing to do the grunt work -- by automating the document production, data compilation, and process administration that consume the majority of junior banker hours.

### Business Problems Solved

**For Managing Directors:**
- **Pitch preparation drag**: A typical MD spends 6-8 hours per week reviewing and redlining pitch materials. The pitch-deck and strip-profile skills produce GS/MS/JPM-grade one-pagers and populated decks in minutes, cutting review time to a final quality check.
- **Client presentation crunch**: When a client calls Thursday afternoon wanting a merger consequences analysis for Monday's board meeting, you need accretion/dilution output in hours, not days. The merger-model skill delivers a complete workbook with sensitivities and a one-page summary slide.
- **Deal oversight across multiple mandates**: Juggling six live processes means milestones slip through the cracks. The deal-tracker skill maintains a cross-deal pipeline view with deadline alerts and weekly review summaries.
- **Buyer universe quality**: The buyer-list skill builds tiered, research-backed buyer universes with strategic fit assessments and contact mapping -- replacing the "download a CapIQ screen and call it a day" approach.

**For Vice Presidents:**
- **CIM assembly marathons**: Assembling a 50-page CIM from management presentations, financial models, and industry research typically consumes 40-60 hours of VP and associate time. The CIM builder structures the entire document with proper narrative flow, financial tables, and investment highlights -- producing a first draft in a fraction of the time.
- **Process management overhead**: Writing IOI instructions, final bid letters, and management meeting invitations requires careful legal-review coordination. The process-letter skill drafts each letter type with all required sections and evaluation criteria, ready for legal markup.
- **Buyer outreach coordination**: The buyer-list skill generates a three-tiered buyer universe with relationship status, decision-maker contacts, and best approach channels -- turning the outreach log from a reactive spreadsheet into a proactive campaign.
- **Data room preparation**: The datapack-builder skill extracts and normalizes financial data from CIMs, filings, and management materials into investment-committee-ready Excel workbooks with proper formatting, formulas (not hardcoded values), and documented assumptions.

**For Associates:**
- **Merger modeling under pressure**: Building an accretion/dilution model from scratch takes 4-8 hours and is error-prone under deadline pressure. The merger-model skill produces a complete workbook with assumptions, sources and uses, pro forma income statement, sensitivity tables, and breakeven analysis.
- **Data compilation grunt work**: The datapack-builder transforms raw financial data into standardized 8-tab Excel workbooks with blue-font inputs, black-font formulas, and proper accounting underlines -- the formatting that gets your work through the VP review cycle without redlines.
- **Process letter drafting**: Associates draft dozens of process letters over a career. The process-letter skill knows every section of an IOI instruction letter, a final bid procedure letter, and a management meeting invitation -- producing drafts that need client tone adjustments rather than structural overhauls.

**For Analysts:**
- **Strip profile production**: A one-pager strip profile that would take an analyst 2-3 hours of FactSet pulls, formatting, and brand-color matching takes the strip-profile skill minutes. It generates all four quadrants -- Overview, Business & Positioning, Key Financials, and Stock Performance/Ownership -- in proper 4:3 pitch book format.
- **Teaser creation**: Writing a blind teaser that is compelling enough to generate NDA signatures without revealing the company's identity is a specialized skill. The teaser skill anonymizes company details while maintaining investment appeal, and includes the anonymization checklist that catches inadvertent identification.
- **Deal tracking administration**: Keeping milestone trackers, action item lists, and weekly review summaries current across multiple deals is thankless but critical. The deal-tracker skill automates the administrative overhead, letting analysts focus on analytical work.
- **Comps and data updates**: The datapack-builder normalizes financial data with proper EBITDA adjustments, formula-based calculations, and source traceability -- the foundation for reliable comps and valuation work.

### Prerequisites

The investment-banking plugin is a **standalone plugin** in the Anthropic Financial Services Plugins pack. It declares no MCP server dependencies -- its `.mcp.json` contains an empty `mcpServers` configuration -- and every skill works with manually-provided data (file uploads, pasted financials, or verbal descriptions).

**Recommended companion:** Install the **financial-analysis plugin** for full MCP data connectivity. The financial-analysis plugin connects to 11 market data and analytics servers (FactSet, PitchBook, Morningstar, S&P Global, and others). When both plugins are installed, commands like `/one-pager` and `/merger-model` can pull live share prices, consensus estimates, and ownership data automatically instead of requiring manual input.

If you use a command that would benefit from live data and the financial-analysis plugin is not installed, Claude will simply ask you to provide the data manually. No functionality is lost -- only the convenience of automatic data retrieval.

### Installation

**Cowork (recommended):** Open **Plugin Settings** in the Cowork desktop app. Navigate to the **Anthropic Financial Services Plugins** section and install **investment-banking**. The plugin activates immediately. For live data access, also install the **financial-analysis** plugin as a recommended companion.

**Claude Code CLI (alternative):** If you are using Claude Code in the terminal:

```bash
claude plugins add anthropics/financial-services-plugins investment-banking
```

> **Recommended companion for live data access:** Install the financial-analysis plugin alongside investment-banking. Without it, all commands still work -- Claude will ask you to provide data manually instead of pulling it from MCP servers automatically.

**Step 2: Verify Installation**

Type `/help` in Claude and verify that investment banking commands appear in the list. You should see:

- `/cim`
- `/teaser`
- `/process-letter`
- `/one-pager`
- `/merger-model`
- `/deal-tracker`
- `/buyer-list`

### Quick Start Walkthrough

**Scenario:** Rachel Chen is a Vice President in the Technology M&A group at a middle-market investment bank. Her team just won a sell-side mandate for a cybersecurity SaaS company ("Project Sentinel"), and she needs to get the marketing phase started. The MD wants a teaser out to buyers by end of week, and a full CIM draft by next Friday.

**Step 1:** Rachel starts with the teaser.

```
/teaser Sentinel
```

Claude loads the teaser skill and asks Rachel for company details:

```
Company: Leading cloud-native endpoint security platform
Sector: Cybersecurity / Enterprise Software
Revenue: $85M ARR (FY2024)
Revenue growth: 42% YoY
EBITDA: $12M (14% margin, expanding)
Employees: 340
Geography: US-headquartered with growing EMEA presence
Customer base: 450+ enterprise clients
Key highlights:
- Net revenue retention of 135%
- Top-3 position in Gartner MQ for endpoint security
- Land-and-expand model with $190K average ACV
- 92% gross margins
Transaction: 100% sale, targeting Q3 2025 close
```

Claude generates a one-page blind teaser:

```
PROJECT SENTINEL
Leading Cloud-Native Endpoint Security Platform
Confidential -- For Discussion Purposes Only

COMPANY DESCRIPTION
A leading provider of cloud-native endpoint security solutions
serving 450+ enterprise clients across North America and EMEA.
The Company has established a top-3 market position through
its differentiated AI-driven threat detection platform and
demonstrated ability to expand within its customer base.

INVESTMENT HIGHLIGHTS
- Market Leadership: Top-3 position in a $12B+ endpoint
  security market growing 15%+ annually
- Exceptional Revenue Quality: $85M+ ARR with 135% net
  revenue retention and 92% gross margins
- Proven Growth Engine: 42% YoY revenue growth driven by
  a land-and-expand model with $190K+ average ACV
- Margin Expansion Trajectory: 14% EBITDA margin with a
  clear path to 25%+ at scale based on operating leverage
- Blue-Chip Customer Base: 450+ enterprise customers with
  minimal concentration (top 10 = 18% of ARR)

FINANCIAL SUMMARY
  Metric              Value
  Annual Recurring Revenue   $85M+
  ARR Growth          42% YoY
  EBITDA Margin       ~14% (expanding)
  Net Revenue Retention      135%
  Gross Margin        92%
  Employees           340+

TRANSACTION OVERVIEW
The shareholders are exploring strategic alternatives,
including a potential sale of 100% of the Company.
Interested parties should contact the undersigned to
execute a non-disclosure agreement and receive the
Confidential Information Memorandum.

[Bank Name] | [Contact] | [Phone] | [Email]
```

Rachel reviews the teaser. The anonymization is clean -- no company name, no specific city, no named products. She adjusts two bullets to emphasize the platform's AI differentiation more strongly, then sends it to the MD for sign-off. Total time: 15 minutes.

**Step 2:** Rachel starts the CIM.

```
/cim Sentinel
```

Claude loads the CIM builder skill and asks for source materials. Rachel provides management presentations, three years of audited financials, the FY2025 budget, and the company's product documentation. Claude produces a structured 52-page CIM draft with:

- Executive Summary with seven investment highlights
- Company overview with founding story and value proposition
- Industry overview with TAM/SAM/SOM analysis and competitive landscape
- Growth opportunities section covering organic and M&A vectors
- Customer analysis with anonymized top-10 breakdown and retention metrics
- Operations section with org chart and technology architecture
- Seven-page financial overview with revenue by segment, EBITDA bridge, margin analysis, and management forecast
- Appendix with detailed financial statements and management bios

The CIM leads with the strongest selling points: 42% growth, 135% NRR, 92% gross margins. It addresses the one question every buyer will ask -- "Can this growth continue?" -- with data on the $12B+ addressable market and the company's demonstrated ability to expand ACV within its installed base.

**Step 3:** Rachel needs a buyer list for the process.

```
/buyer-list Endpoint security / Enterprise software, $85M ARR, 42% growth
```

Claude generates a tiered buyer universe:

- **Tier 1 (8 buyers)**: CrowdStrike (platform extension), Palo Alto Networks (endpoint gap fill), Cisco (security portfolio build-out), Fortinet (cloud-native addition), plus 4 PE sponsors with active cybersecurity platforms
- **Tier 2 (12 buyers)**: Adjacent security players (Zscaler, SentinelOne), enterprise software acquirers (Microsoft, IBM), and growth equity funds with sector focus
- **Tier 3 (15 buyers)**: International buyers, smaller PE funds, and infrastructure/IT services companies building security capabilities

Each buyer entry includes strategic rationale, estimated financial capacity, M&A track record, likelihood assessment, and priority ranking. Tier 1 buyers include contact mapping with decision-maker names, relationship status, and recommended approach channel.

Rachel's marketing phase is off to a running start. Total time from mandate to initial materials: one afternoon.

### Component Architecture

The investment banking plugin combines three types of components:

**1. Commands (User-Triggered Actions)**

Commands are explicit actions you invoke by typing a slash followed by the command name. Each command loads the appropriate skill and follows a structured workflow -- gathering inputs, applying domain knowledge, and producing a specific deliverable. There are seven commands in version 0.2.0:

| Command | What It Does |
|---------|-------------|
| `/cim` | Drafts a Confidential Information Memorandum |
| `/teaser` | Creates an anonymous one-page company teaser |
| `/process-letter` | Drafts process letters and bid instructions |
| `/one-pager` | Generates a one-page company strip profile for pitch books |
| `/merger-model` | Builds an accretion/dilution merger model |
| `/deal-tracker` | Tracks live deals, milestones, and action items |
| `/buyer-list` | Builds a strategic and financial buyer universe |

**2. Skills (Deep Domain Knowledge)**

Skills are comprehensive knowledge packages that Claude loads based on conversation context or when triggered by a command. Each skill contains detailed workflows, output templates, quality checklists, and domain expertise. There are nine skills in version 0.2.0:

| Skill | Trigger Context |
|-------|----------------|
| `cim-builder` | CIM, confidential information memorandum, offering memorandum, sell-side materials |
| `merger-model` | Merger model, accretion/dilution, M&A model, pro forma EPS, merger consequences |
| `deal-tracker` | Deal tracker, deal status, process update, deal pipeline, weekly deal review |
| `process-letter` | Process letter, bid instructions, IOI letter, bid procedures, final round letter |
| `pitch-deck` | Pitch deck template population, filling slides, transferring data into layouts |
| `teaser` | Teaser, blind teaser, anonymous profile, draft teaser for sell-side |
| `datapack-builder` | Data pack, financial data extraction, CIM analysis, investment committee materials |
| `strip-profile` | Strip profile, company profile, one-pager for pitch book |
| `buyer-list` | Buyer list, buyer universe, potential acquirers, strategic buyers, financial sponsors |

Skills activate automatically. When you discuss merger consequences, the `merger-model` skill loads. When you mention a CIM, the `cim-builder` skill activates. You never need to invoke them explicitly -- they work in the background to make Claude's investment banking knowledge deep and current.

**3. MCP Servers (Data Connectivity)**

The investment-banking plugin ships with an empty MCP configuration (`"mcpServers": {}`). It has no external data dependencies and works entirely with user-provided data -- file uploads, pasted content, or verbal descriptions.

For automatic data retrieval, install the **financial-analysis companion plugin**, which provides connections to 11 MCP servers covering market data, financial analytics, and document management. When both plugins are installed, running `/one-pager AAPL` with FactSet connected means Claude pulls live financial data, consensus estimates, and ownership information automatically. Without the companion plugin, Claude asks you to provide the same data manually -- the deal-execution intelligence and output quality remain identical.

---

## Part II: Commands Reference

### Overview of Commands

The investment banking plugin includes seven commands organized around the deal lifecycle. Each command loads its corresponding skill, gathers inputs from you, and produces a deliverable formatted to investment banking standards.

| Command | Deal Phase | Primary Deliverable |
|---------|-----------|-------------------|
| `/teaser` | Pre-marketing | Anonymous one-page company teaser (.docx/.pdf) |
| `/buyer-list` | Pre-marketing / Marketing | Tiered buyer universe with contact mapping (.xlsx) |
| `/cim` | Marketing | Full Confidential Information Memorandum (.docx + .xlsx appendix) |
| `/process-letter` | Marketing / Bid Rounds | IOI instructions, final bid letters, meeting invitations (.docx) |
| `/one-pager` | Pitch / Marketing | Branded strip profile for pitch books (.pptx) |
| `/merger-model` | Evaluation / Pitch | Accretion/dilution workbook with sensitivities (.xlsx + summary slide) |
| `/deal-tracker` | Throughout | Pipeline tracker with milestones and action items (.xlsx + .md) |

---

### Command: `/cim`

**Syntax:** `/cim [company name]`

**Description:** Draft a Confidential Information Memorandum for a sell-side M&A process. Produces a comprehensive, investor-ready document with consistent formatting and narrative flow.

**What It Produces:**
- A 40-60 page Word document (.docx) with professional formatting
- Separate Excel appendix (.xlsx) with detailed financial statements
- Embedded charts and exhibits for financial trends and market positioning

**Required Inputs:**
- Company name or project code name
- Source materials: management presentations, historical financials (3-5 years), budget/forecast, and company marketing materials

**Optional Inputs:**
- Customer data (anonymized if needed), org chart, prior board decks, quality of earnings report

**CIM Structure (8 Sections):**

| Section | Pages | Key Content |
|---------|-------|-------------|
| I. Executive Summary | 2-3 | Company overview, investment highlights (5-7), financial summary, transaction overview |
| II. Company Overview | 3-5 | History, mission, products/services, business model, key differentiators |
| III. Industry Overview | 3-5 | TAM/SAM/SOM, trends, competitive landscape, regulatory environment, barriers to entry |
| IV. Growth Opportunities | 2-3 | Organic levers, M&A pipeline, operational improvements, white space analysis |
| V. Customers & Sales | 3-5 | Customer segmentation, top customer analysis, retention metrics, go-to-market |
| VI. Operations | 2-3 | Org structure, key personnel, facilities, technology, supply chain |
| VII. Financial Overview | 5-8 | Historical P&L, revenue analysis, EBITDA bridge, balance sheet, cash flow, capex, forecast |
| VIII. Appendix | Variable | Detailed financials, customer list, product catalog, management bios |

**Business Scenario Walkthrough:**

**Scenario:** David Park, an Associate in the Healthcare Services group, is assembling a CIM for Project Caduceus, a sell-side mandate for a 12-location specialty dental practice platform.

```
/cim Caduceus
```

Claude asks for source materials. David provides:
- Management presentation from the pitch
- 5 years of audited financials (FY2020-FY2024)
- FY2025 budget with per-location breakdowns
- Practice management system data export
- Q of E report from the accounting firm

Claude produces a 48-page CIM with:

```
PROJECT CADUCEUS
CONFIDENTIAL INFORMATION MEMORANDUM

TABLE OF CONTENTS

I.   Executive Summary .......................... 3
II.  Company Overview ........................... 6
III. Industry Overview ......................... 11
IV.  Growth Opportunities ...................... 16
V.   Patients & Revenue ....................... 19
VI.  Operations ............................... 24
VII. Financial Overview ....................... 27
VIII.Appendix ................................. 35
```

Investment highlights lead with the metrics that matter to dental PE:
1. 12-location platform with $42M revenue and $9.8M EBITDA (23.3% margin)
2. Same-store revenue growth of 8% annually driven by payor mix optimization
3. Proven de novo playbook with 3 locations opened in the last 18 months
4. 96% patient retention rate with growing hygiene recall compliance
5. Significant white space in a fragmented $160B U.S. dental market
6. Management team with 25+ years of combined DSO operating experience

The financial overview includes a revenue bridge by location, EBITDA margin walk showing corporate overhead leverage, and a detailed management forecast with per-location unit economics.

**Pro Tips:**

- **Lead with your strongest 5-7 investment highlights.** These set the tone for the entire document and determine whether a buyer reads past page 3.
- **Provide the Q of E report if available.** Claude will use it to build a normalized EBITDA bridge that stands up to buyer scrutiny.
- **Be explicit about what to anonymize.** Pre-NDA versions should anonymize customer names and specific locations. Post-NDA versions can include full detail.
- **Include the management forecast.** Buyers want to see the growth story in numbers. Claude will clearly label projections as management estimates and note key assumptions.

**Common Pitfalls:**

- **Providing incomplete financials.** The CIM financial section needs 3-5 years of history for trend analysis. One year of data produces a thin financial narrative.
- **No competitive context.** Without industry data, the market positioning section will be generic. Provide industry reports or at minimum the company's view of the competitive landscape.
- **Hyperbolic language.** The CIM builder is calibrated for professional, factual tone. Reviewers should watch for overstatement but should not need to tone down the narrative significantly.
- **Forgetting the transaction overview.** Specify what is being sold (100% equity, majority stake, specific assets) and the indicative timeline so Claude can frame the opportunity correctly.

---

### Command: `/teaser`

**Syntax:** `/teaser [company name]`

**Description:** Create an anonymous one-page company teaser for sell-side M&A processes. Designed to generate buyer interest and NDA signatures without revealing the target's identity.

**What It Produces:**
- One-page Word document (.docx) with professional formatting
- PDF version for distribution
- Optional PowerPoint version (single slide)

**Required Inputs:**
- Company description (what they do, business model)
- Sector and industry
- Key financial metrics: revenue, EBITDA, growth rate, margins
- Geographic footprint
- 3-5 investment highlights
- Anonymization preferences

**Teaser Structure:**

| Section | Content |
|---------|---------|
| Header | Project code name, sector descriptor, "Confidential" |
| Company Description | 2-3 sentences describing what the company does, without naming it |
| Investment Highlights | 4-6 bullet points covering leadership, revenue quality, growth, margins, management, strategic value |
| Financial Summary | Key metrics table (Revenue, Growth, EBITDA, Margin, Employees) |
| Transaction Overview | What's being offered, indicative timeline, contact information |

**Business Scenario Walkthrough:**

**Scenario:** James Liu, an Analyst, needs to draft a teaser for Project Atlas, a sell-side for a mid-market industrial automation company.

```
/teaser Atlas
```

Claude asks for details. James provides:

```
Company: Industrial automation controls and SCADA systems manufacturer
Sector: Industrial Technology / Automation
Revenue: $120M (FY2024)
Revenue growth: 12% CAGR over 3 years
EBITDA: $28M (23% margin)
Employees: 480
Geography: Midwest US headquarters, Southeast US manufacturing, growing international sales (15% of revenue)
Highlights:
- Proprietary SCADA platform with 20+ year installed base
- 70% recurring/aftermarket revenue (service contracts + spare parts)
- 300+ active customer relationships across process industries
- Highest NPS in category (72 vs. 45 industry average)
- $15M backlog, up 25% YoY
Transaction: 100% sale, PE-backed, targeting H1 2025
Anonymize: Company name, specific city, product brand names, named customers
```

Claude generates:

```
PROJECT ATLAS
Leading Industrial Automation & SCADA Platform
Confidential -- For Discussion Purposes Only

COMPANY DESCRIPTION
A leading designer and manufacturer of industrial automation
controls and SCADA systems serving process industries across
North America. The Company has built a differentiated
installed base of 300+ customer relationships over two
decades, generating strong recurring revenue through long-term
service contracts and aftermarket demand.

INVESTMENT HIGHLIGHTS
- Mission-Critical Installed Base: 20+ year customer
  relationships with proprietary technology embedded in
  customers' production environments
- Recurring Revenue Engine: ~70% of revenue from service
  contracts and aftermarket parts, providing exceptional
  visibility and downside protection
- Proven Growth Trajectory: 12% revenue CAGR with
  $15M+ backlog up 25% YoY, driven by automation adoption
  tailwinds and expanding international presence
- Best-in-Class Customer Satisfaction: Category-leading NPS
  (72 vs. 45 industry avg) driving 95%+ service renewal
  rates and organic cross-sell
- Attractive Margin Profile: 23% EBITDA margins with
  further expansion opportunity from scaling international
  operations and growing high-margin aftermarket mix

FINANCIAL SUMMARY
  Metric              Value
  Revenue             $120M+
  Revenue CAGR (3Y)   ~12%
  EBITDA              $28M+
  EBITDA Margin       ~23%
  Backlog             $15M+
  Employees           ~480

TRANSACTION OVERVIEW
The shareholders of the Company are exploring a sale of
100% of the equity interests. Interested parties should
contact the undersigned to execute an NDA and receive the
Confidential Information Memorandum. The anticipated
timeline targets a definitive agreement in H1 2025.
```

James runs through the anonymization checklist: no company name, no specific city (Midwest US only), no product brand names, no named customers. Revenue is shown as "$120M+" rather than exact to further protect identity in a sector where revenue alone could narrow the field. Clean.

**Pro Tips:**

- **Use revenue ranges in small sectors.** If only three companies in the space do $120M in revenue, show "$100M-$150M" or "~$120M+" instead of the exact figure.
- **Lead with what makes the buyer sign the NDA.** Recurring revenue, installed base, and growth trajectory are NDA-generators. Operational details can wait for the CIM.
- **Less is more.** A great teaser makes the reader want to learn more. Over-sharing on one page reduces urgency to engage.
- **Include enough financials to qualify buyers.** Revenue and EBITDA signal the deal size. A PE fund that does $50M-$200M deals needs to know this is in their range.

**Common Pitfalls:**

- **Accidentally identifying the company.** Mentioning a specific city, employee count, or niche product in a small sector can narrow identification to one or two companies. Run the anonymization checklist.
- **Generic investment highlights.** "Strong management team" says nothing. "Founder-led team with 25+ years of industry experience and a proven acquisition integration playbook" says something.
- **Missing the transaction overview.** Buyers want to know what is being offered and when. Omitting this creates uncertainty about what they are evaluating.

---

### Command: `/process-letter`

**Syntax:** `/process-letter [letter type: IOI, final bid, or management meeting]`

**Description:** Draft process letters and bid instructions for sell-side M&A processes. Covers initial process letters with IOI requirements, final bid procedures, and management meeting logistics.

**What It Produces:**
- Word document (.docx) with professional letter formatting
- Firm letterhead placeholder
- Track changes version for client review

**Letter Types:**

| Type | When Used | Key Sections |
|------|----------|-------------|
| Initial Process / IOI Instructions | Sent with teaser or CIM | Introduction, process overview, IOI requirements, submission details, confidentiality |
| Final Bid / Second Round Letter | After management meetings | All IOI sections plus SPA markup, financing commitments, regulatory analysis, exclusivity terms |
| Management Meeting Invitation | Between IOI and final round | Logistics, attendees, agenda, ground rules, follow-up process |

**Business Scenario Walkthrough:**

**Scenario:** Sarah Mendez, a VP running the sell-side process for Project Sentinel, needs IOI instruction letters to distribute with the CIM.

```
/process-letter IOI
```

Claude asks for process details. Sarah provides:

```
Project: Sentinel (cybersecurity SaaS platform)
Letter type: IOI instructions
Process stage: First round -- distributing CIM to 20 buyers
IOI deadline: March 28, 2025, 5:00 PM ET
Key IOI requirements:
- Proposed EV range
- Consideration form
- Financing certainty
- Key DD requirements
- Timeline to close
Evaluation criteria: Price, certainty of close, management retention approach, cultural fit
Seller contact: [Sarah Mendez, VP] and [Michael Torres, MD]
```

Claude generates a complete IOI instruction letter with six sections:

1. **Introduction** referencing the opportunity and seller's objectives
2. **Process Overview** with timeline (CIM distribution through final bids) and expected rounds
3. **IOI Requirements** specifying the seven items each buyer must include
4. **Submission Details** with deadline, format (PDF via email), and delivery addresses
5. **Confidentiality Reminder** referencing the executed NDA and data room access restrictions
6. **Contact Information** with banker names, titles, and direct contact details

The letter uses professional sell-side language: "The Company has retained [Bank] to act as its exclusive financial advisor in connection with the potential sale of 100% of the equity interests."

**Pro Tips:**

- **Be explicit about evaluation criteria.** Buyers who know they will be judged on certainty of close and cultural fit -- not just price -- submit better-structured bids.
- **Set firm but reasonable deadlines.** Two to three weeks for IOIs, three to four weeks for final bids. Rushed timelines scare away serious buyers; generous timelines lose momentum.
- **Coordinate with legal before sending.** The process letter contains implicit commitments about process fairness and information access. Legal review is not optional.
- **Track distribution.** Log who receives each letter and when. This becomes the process tracker and the foundation for the deal-tracker skill.

**Common Pitfalls:**

- **Missing the financing requirement.** For IOIs, "describe your financing sources and certainty" separates serious buyers from window-shoppers. For final bids, "provide committed financing letters" is non-negotiable.
- **Vague evaluation criteria.** "We will evaluate bids holistically" tells buyers nothing. Specify: price, certainty, speed to close, management approach, and regulatory risk.
- **Not specifying the SPA markup requirement in final round letters.** A final bid without a markup of the purchase agreement is an indication of interest, not a binding bid.

---

### Command: `/one-pager`

**Syntax:** `/one-pager [company name or ticker]`

**Description:** Create a professional one-page company strip profile for pitch books and deal materials. Uses a 4:3 aspect ratio (standard IB pitch book format) with a four-quadrant layout.

**What It Produces:**
- PowerPoint file (.pptx) with the one-pager
- Image preview for quick review
- Summary of key data points included

**Workflow:**

1. **Template Check**: Claude checks for existing PPT template skills (e.g., `techcorp-ppt-template`, `gs-brand-guidelines`). If found, it offers a choice of templates or clean professional format.
2. **Data Research**: Company overview, business description, key financials, valuation metrics, recent developments, and ownership data.
3. **Slide Creation**: Four-quadrant layout in 4:3 (10" x 7.5") with company brand colors and accent bars.
4. **Visual Review**: Converts to image for quality validation, checks for text overlap/cutoff, verifies no placeholders remain.
5. **Delivery**: .pptx file, image preview, and data summary.

**Four-Quadrant Layout:**

```
+-------------------------------+-------------------------------+
| COMPANY OVERVIEW              | BUSINESS & POSITIONING        |
| - HQ, Founded, Employees     | - Core business description   |
| - CEO, CFO                   | - Key products/services       |
| - Market cap, industry       | - Competitive positioning     |
| - Key stats                  | - Growth drivers              |
+-------------------------------+-------------------------------+
| KEY FINANCIALS                | STOCK PERFORMANCE / OWNERSHIP |
| Metric   FY24    FY25E       | [1Y Stock Chart]              |
| Rev      $XXB    $XXB        |                               |
| EBITDA   $XXB    $XXB        | Top Shareholders:             |
| Margin   XX%     XX%         | - Vanguard: X.X%              |
| EV/EBITDA XXx    XXx         | - BlackRock: X.X%             |
+-------------------------------+-------------------------------+
Source: Company filings, FactSet
```

**Business Scenario Walkthrough:**

**Scenario:** Kevin Zhang, an Analyst preparing a pitch book for an MD meeting with a strategic client, needs one-pagers for three potential acquisition targets.

```
/one-pager CrowdStrike
```

Claude researches CrowdStrike's latest financial data and generates a single-slide strip profile:

**Quadrant 1 (Company Overview):**
- HQ: Austin, TX; Founded: 2011; Employees: 8,500+
- CEO: George Kurtz; CFO: Burt Podbere
- Market Cap: $82B; Ticker: CRWD (NASDAQ)
- Industry: Cybersecurity / Endpoint Security
- Platform: Falcon cloud-native security platform
- FedRAMP authorized; 500+ of Fortune 1000 as customers

**Quadrant 2 (Business & Positioning):**
- Cloud-native endpoint security platform (XDR, SIEM, cloud security)
- Module adoption driving expansion: 65% of customers use 5+ modules
- Net new ARR of $217M in most recent quarter
- Leader in Gartner Magic Quadrant for Endpoint Protection
- Annual Recurring Revenue: $3.7B+ (+32% YoY)
- Expanding TAM from $76B to $225B+ through platform additions

**Quadrant 3 (Key Financials):**

| Metric | FY2024A | FY2025E |
|--------|---------|---------|
| Revenue | $3.06B | $3.95B |
| YoY Growth | +36% | +29% |
| Non-GAAP Op Income | $561M | $850M |
| Op Margin | 18.3% | 21.5% |
| FCF | $929M | $1.2B |
| FCF Margin | 30.4% | 30.4% |
| EV/Revenue | 25.2x | 19.5x |
| EV/FCF | 83.0x | 64.2x |

**Quadrant 4 (Stock Performance & Ownership):**
- 1-Year stock chart showing price performance
- Top Shareholders: Vanguard (8.2%), BlackRock (7.1%), State Street (4.3%)

Kevin repeats the process for two more targets, creating a three-slide target overview section for the pitch book in under 30 minutes.

**Pro Tips:**

- **Specify single-slide or multi-slide upfront.** The strip-profile skill supports both 1-slide and 3-4 slide profiles. One-pagers are for pitch books; multi-slide profiles are for deeper client discussions.
- **Pack maximum information density.** A busy executive should understand the entire company story in 30 seconds. Combine related facts on each bullet: "HQ: Austin, TX; Founded: 2011; 8,500+ employees."
- **Use the company's actual brand colors.** Claude will research brand colors via web search. Do not accept default colors -- brand accuracy signals professionalism.
- **Validate in PowerPoint, not just the image preview.** LibreOffice rendering (used for validation) can differ from PowerPoint. Always open the .pptx in PowerPoint before including it in client materials.

**Common Pitfalls:**

- **Stale data.** Strip profiles for public companies should reflect the most recent quarter. Specify "use latest reported financials" to avoid pulling outdated data.
- **Mixed scaling.** All financial figures should be in the same unit ($M or $B), not mixed. Claude will standardize, but verify during review.
- **Template mismatch.** If your firm has branded templates, load them as a PPT template skill first. A strip profile in the wrong template is unusable regardless of how good the data is.

---

### Command: `/merger-model`

**Syntax:** `/merger-model [acquirer] acquiring [target]`

**Description:** Build an accretion/dilution merger consequences analysis. Models pro forma EPS impact, synergy sensitivities, purchase price allocation, and produces a complete workbook with a one-page pitch book summary.

**What It Produces:**
- Excel workbook (.xlsx) with six tabs: Assumptions, Sources & Uses, Pro Forma Income Statement, Accretion/Dilution Summary, Sensitivity Tables, Breakeven Analysis
- One-page merger consequences summary slide for pitch book insertion

**Required Inputs:**

| Category | Data Points |
|----------|------------|
| Acquirer | Name, share price, shares outstanding, LTM/NTM EPS (GAAP and adjusted), P/E, pre-tax cost of debt, tax rate, cash, existing debt |
| Target | Name, share price (if public), shares outstanding, LTM/NTM EPS or net income, enterprise value |
| Deal Terms | Offer price (or premium), cash/stock mix, new debt, expected synergies with phase-in, transaction fees, expected close date |

**Model Structure:**

**Purchase Price Analysis:**

| Item | Value |
|------|-------|
| Offer price per share | $45.00 |
| Premium to current | 25.0% |
| Equity value | $2,250M |
| Plus: net debt assumed | $350M |
| Enterprise value | $2,600M |
| EV / LTM EBITDA | 11.5x |
| P/E implied | 22.5x |

**Sources & Uses:**

| Sources | $M | Uses | $M |
|---------|-----|------|-----|
| New term loan | 1,200 | Equity purchase price | 2,250 |
| Cash on hand | 400 | Refinance target debt | 350 |
| New equity issued | 1,050 | Transaction fees | 35 |
| | | Financing fees | 15 |
| **Total** | **2,650** | **Total** | **2,650** |

**Pro Forma EPS (Year 1-3):**

| | Year 1 | Year 2 | Year 3 |
|---|--------|--------|--------|
| Acquirer standalone EPS | $3.25 | $3.55 | $3.85 |
| Pro forma EPS | $3.18 | $3.62 | $4.05 |
| Accretion / (Dilution) | (2.2%) | 2.0% | 5.2% |

**Sensitivity Tables:**

Accretion/Dilution vs. Synergies and Offer Premium:

| | $0M syn | $25M syn | $50M syn | $75M syn | $100M syn |
|---|---------|----------|----------|----------|-----------|
| 15% premium | (0.5%) | 1.8% | 4.1% | 6.4% | 8.7% |
| 20% premium | (1.4%) | 0.9% | 3.2% | 5.5% | 7.8% |
| 25% premium | (2.2%) | 0.1% | 2.4% | 4.7% | 7.0% |
| 30% premium | (3.0%) | (0.7%) | 1.6% | 3.9% | 6.2% |

**Business Scenario Walkthrough:**

**Scenario:** Elena Vasquez, an Associate in the Industrials group, is preparing a merger consequences analysis for a pitch. Her MD wants to show a strategic acquirer that buying a mid-market industrial services platform would be accretive by Year 2.

```
/merger-model Continental Industries acquiring Apex Services
```

Claude asks for deal parameters. Elena provides:

```
ACQUIRER: Continental Industries
- Share price: $68.00
- Shares outstanding: 150M
- LTM EPS: $3.25 (GAAP), $3.50 (adjusted)
- NTM EPS: $3.55 (GAAP), $3.80 (adjusted)
- P/E: 19.4x (LTM GAAP)
- Pre-tax cost of debt: 5.5%
- Tax rate: 25%
- Cash on hand: $400M
- Existing net debt: $1.2B

TARGET: Apex Services
- Private company
- LTM Revenue: $380M
- LTM EBITDA: $68M (17.9% margin)
- LTM Net Income: $32M
- Net debt: $120M

DEAL TERMS:
- Implied EV: $680M (10.0x EBITDA)
- Equity value: $560M
- Consideration: 70% cash / 30% stock
- New debt: $400M term loan at 5.5%
- Cash from balance sheet: $200M
- Stock: ~$168M (2.47M new shares at $68)
- Expected synergies: $25M run-rate (40% in Y1, 75% in Y2, 100% in Y3)
- Transaction fees: $15M
- Financing fees: $5M
- Close: Q3 2025
- Intangible amortization: $12M/year over 10 years (after-tax: $9M)
```

Claude builds the complete model and delivers a workbook showing:

- **Year 1**: (1.8%) dilutive -- synergies are 40% phased-in and new debt interest burden dominates
- **Year 2**: 0.9% accretive -- synergies at 75% tip the balance
- **Year 3**: 3.2% accretive -- full synergy run-rate plus target earnings growth

The breakeven analysis shows $18M in pre-tax synergies needed for Year 1 EPS neutrality. The sensitivity tables show the deal turns accretive at a 20% premium with $25M+ in synergies.

Elena includes the one-page merger consequences summary in the pitch book, and the MD uses the sensitivity table in the meeting to show the client the "win zone" for the transaction.

**Pro Tips:**

- **Always show both GAAP and adjusted EPS.** Boards care about both. GAAP includes purchase price amortization; adjusted (cash) EPS strips it out. Some acquirers will argue adjusted is the right lens.
- **Model synergy phase-in realistically.** Year 1 is typically 25-50% of run-rate. Showing 100% in Year 1 destroys your credibility with sophisticated buyers.
- **Include the foregone interest on cash.** If the acquirer is spending $400M in cash, that cash was earning interest income. The model must account for the lost income (after tax).
- **Run the cash/stock sensitivity.** Showing how a 100% stock deal versus a 100% cash deal affects accretion/dilution helps the client think about optimal consideration structure.

**Common Pitfalls:**

- **Forgetting purchase price allocation.** Goodwill and intangible amortization affect GAAP EPS. Ignoring PPA overstates accretion on a GAAP basis.
- **Using the wrong share count.** Pro forma shares must include newly issued shares for the stock consideration. Missing this inflates pro forma EPS.
- **Ignoring the exchange ratio.** For stock deals, the exchange ratio is the offer price divided by the acquirer's share price. If the acquirer's stock moves, the deal economics change.
- **Static synergy assumptions.** A sensitivity table with $0M to $100M in synergies at $25M increments is standard and expected.

---

### Command: `/deal-tracker`

**Syntax:** `/deal-tracker`

**Description:** Track multiple live deals with milestones, deadlines, action items, and status updates. Generates a pipeline view and surfaces upcoming deadlines and overdue items.

**What It Produces:**
- Excel workbook (.xlsx) with four tabs: Pipeline Overview, Per-Deal Milestone Tracker, Action Item Master List, Weekly Review Summary
- Optional Markdown summary for email or Slack distribution

**Deal Stages Tracked:**

```
Pre-mandate --> Engaged --> Marketing --> IOI --> Diligence --> Final Bids --> Signing --> Close
```

**Milestone Tracking Per Deal:**

| Milestone | Target | Actual | Status |
|-----------|--------|--------|--------|
| Engagement letter signed | Jan 15 | Jan 15 | Complete |
| CIM / teaser drafted | Feb 1 | Feb 3 | Complete |
| Buyer list approved | Feb 5 | Feb 5 | Complete |
| Teaser distributed | Feb 10 | -- | On Track |
| NDA execution (target: 15+) | Feb 10-24 | -- | On Track |
| CIM distributed | Feb 28 | -- | On Track |
| IOI deadline | Mar 28 | -- | On Track |
| IOIs received / reviewed | Mar 31 | -- | -- |
| Shortlist selected | Apr 7 | -- | -- |
| Management meetings | Apr 14-25 | -- | -- |
| Data room opened | Apr 14 | -- | -- |
| Final bid deadline | May 16 | -- | -- |
| Exclusivity granted | May 23 | -- | -- |
| Confirmatory diligence | May-Jun | -- | -- |
| Purchase agreement signed | Jun 30 | -- | -- |
| Regulatory approval | Jul-Aug | -- | -- |
| Close | Aug 31 | -- | -- |

**Business Scenario Walkthrough:**

**Scenario:** Carlos Reyes, a VP managing three live sell-side processes, needs a consolidated view for his Monday morning deal review with the group head.

```
/deal-tracker
```

Claude asks Carlos for his active deal information. He provides details on three deals:

- **Project Sentinel** (Cybersecurity SaaS): Marketing phase, CIM distributed, IOI deadline in 3 weeks
- **Project Atlas** (Industrial Automation): Diligence phase, 5 buyers in data room, final bid deadline in 4 weeks
- **Project Caduceus** (Dental Platform): Pre-marketing, teaser in final review, distribution next week

Claude generates a pipeline tracker with:

**Pipeline Overview:**

| Deal | Type | Stage | EV | Next Milestone | Date | Status |
|------|------|-------|----|---------------|------|--------|
| Sentinel | Sell-side | Marketing | $800M-1B | IOI deadline | Mar 28 | On Track |
| Atlas | Sell-side | Diligence | $500-600M | Final bids | Apr 18 | At Risk |
| Caduceus | Sell-side | Pre-marketing | $200-250M | Teaser distribution | Mar 10 | On Track |

**Action Items (Top Priority):**

| Action | Deal | Owner | Due | Priority |
|--------|------|-------|-----|----------|
| Follow up with 3 buyers who haven't signed NDAs | Sentinel | James (AN) | Mar 7 | P0 |
| Review Atlas data room Q&A log for patterns | Atlas | Carlos (VP) | Mar 8 | P0 |
| Finalize Caduceus teaser with client | Caduceus | David (ASC) | Mar 7 | P1 |
| Schedule Atlas management meeting prep session | Atlas | Elena (ASC) | Mar 10 | P1 |
| Update Sentinel buyer interest tracker | Sentinel | James (AN) | Mar 14 | P2 |

Atlas is flagged "At Risk" because two buyers have requested deadline extensions and one dropped out of diligence citing valuation expectations.

**Pro Tips:**

- **Update weekly at minimum.** A stale tracker is worse than no tracker. Set a recurring time (Sunday night or Monday morning) to refresh status.
- **Flag deals where milestones are slipping early.** A one-week delay in IOI responses might indicate pricing expectations are too high. Early warning prevents surprises.
- **Action items without owners and due dates do not get done.** Every action item must have a name and a date.
- **Keep the pipeline view clean.** Archive closed and dead deals separately. The active view should show only live processes.

**Common Pitfalls:**

- **Tracking too much detail.** The pipeline overview should be one row per deal. Per-deal detail goes in the dedicated milestone tabs.
- **Not tracking buyer feedback patterns.** If three buyers in the Atlas process cite valuation as a concern, that is a process-level insight, not just individual buyer feedback.
- **Missing the weekly review summary.** The deal-tracker skill generates a formatted summary for each deal including one-line status, key developments, upcoming milestones, blockers, and next-week action items.

---

### Command: `/buyer-list`

**Syntax:** `/buyer-list [company or sector]`

**Description:** Build and organize a universe of potential acquirers for sell-side M&A processes. Identifies strategic and financial buyers, assesses fit, and prioritizes outreach.

**What It Produces:**
- Excel workbook (.xlsx) with four tabs: Strategic Buyers, Financial Sponsors, Contact Mapping (Tier 1), Summary Statistics
- One-page buyer universe summary for engagement letters or pitches

**Buyer Categories:**

| Category | Sub-Type | Assessment Criteria |
|----------|----------|-------------------|
| **Strategic** | Direct Competitors | Market share gain, eliminate competitor, scale |
| | Adjacent Players | Product extension, cross-sell, new market entry |
| | Vertical Integrators | Supply chain control, margin capture |
| | Platform Builders | Tuck-in acquisition, fill capability gap |
| **Financial** | Platform Investors | Fund size, sector focus, deal size range |
| | Add-on Buyers | Existing portfolio company synergy |
| | Growth Equity | Minority or majority, growth-stage focus |

**Tiering Framework:**

| Tier | Count | Description | Action |
|------|-------|-------------|--------|
| Tier 1 | 5-10 | Highest strategic fit, proven acquirers, clear rationale | Contact first wave |
| Tier 2 | 10-15 | Good fit but less obvious synergy | Contact second wave |
| Tier 3 | 10-20 | Possible but lower probability | Contact if process needs broadening |

**Business Scenario Walkthrough:**

**Scenario:** Priya Sharma, an Associate, is building the buyer universe for Project Beacon, a sell-side for a $60M revenue healthcare IT company specializing in revenue cycle management (RCM).

```
/buyer-list Healthcare IT / Revenue Cycle Management, $60M revenue, $15M EBITDA, 25% growth
```

Claude generates a 35-buyer universe:

**Strategic Buyers (Tier 1):**

| Buyer | Revenue | Strategic Fit | Financial Capacity | M&A Track Record | Likelihood | Priority |
|-------|---------|--------------|-------------------|-----------------|------------|----------|
| R1 RCM | $2.1B | High -- direct competitor, would gain market share in physician RCM | Strong -- $1B+ capacity | Active -- 3 acquisitions in 24 months | High | A |
| Waystar | $800M | High -- complementary technology, cross-sell opportunity | Strong -- PE-backed (EQT) | Active -- built through M&A | High | A |
| Veradigm | $600M | Medium-High -- adjacent analytics platform seeking RCM capability | Moderate -- public, $400M EV capacity | Moderate -- selective acquirer | Medium | A |

**Financial Sponsors (Tier 1):**

| Sponsor | Fund Size | Sector Focus | Portfolio Overlap | Recent Activity | Priority |
|---------|-----------|-------------|-------------------|-----------------|----------|
| Thoma Bravo | $32B Fund XV | Healthcare IT core focus | Owns 2 healthcare IT platforms | Actively deploying | A |
| Vista Equity | $24B Fund VIII | Enterprise software/SaaS | Owns healthcare SaaS portfolio co | Active in healthcare IT | A |
| Bain Capital Tech | $6B Fund I | Healthcare technology | No direct overlap -- platform opportunity | New fund, actively sourcing | A |

Each Tier 1 buyer includes contact mapping: Corp Dev head or Partner name, relationship status (existing, warm intro, cold), and recommended approach channel.

**Pro Tips:**

- **Quality over quantity.** A focused list of 30-40 well-researched buyers with clear rationale beats a 200-name CapIQ screen with no analysis.
- **Check recent M&A activity.** A buyer who just closed a deal in the space is either hungry for more (they are building a platform) or tapped out (integration bandwidth consumed). Know which.
- **Check PE fund vintage and deployment.** A fund in Year 6 of a 10-year life with 40% deployed is more motivated than a fund in Year 2 with 80% deployed.
- **Always ask the seller about inclusions and exclusions.** Sellers often have strong views about which buyers they do and do not want in the process.

**Common Pitfalls:**

- **Listing competitors without assessing antitrust risk.** A direct competitor with 40% market share acquiring a 15% player will face FTC scrutiny. Flag it.
- **Ignoring add-on opportunities for PE.** Some of the best buyers are portfolio companies owned by PE sponsors. A mid-market PE fund may not appear in a CapIQ screen, but their portfolio company that needs RCM capabilities is a natural buyer.
- **Static buyer lists.** Update tiering as the process progresses. A Tier 2 buyer who engages enthusiastically in the first week should move to Tier 1. A Tier 1 buyer who goes silent should be downgraded.

---

## Part III: Skills Deep Dive

### Overview of Skills

Skills are the knowledge backbone of the investment banking plugin. Unlike commands, which are explicitly invoked, skills activate automatically when Claude detects relevant context in the conversation. Each skill contains detailed workflows, output specifications, quality checklists, and domain expertise that Claude applies transparently.

The nine skills in version 0.2.0 cover three functional areas:

| Area | Skills | Focus |
|------|--------|-------|
| **Deal Materials** | cim-builder, teaser, process-letter, buyer-list, datapack-builder | Marketing and process execution documents |
| **Presentations** | strip-profile, pitch-deck | Pitch book slides and client presentations |
| **Transaction Support** | merger-model, deal-tracker | Analytical models and process management |

---

### Skill: cim-builder

**Trigger Conditions:** Conversation mentions "CIM", "confidential information memorandum", "offering memorandum", "info memo", "draft CIM", or "sell-side materials"

**Capabilities:**
- Structures a complete CIM following the standard 8-section format
- Produces 40-60 pages of investor-ready content with professional, factual tone
- Creates separate Excel appendix with detailed financial statements
- Builds EBITDA bridge, revenue analysis by segment, and margin walk
- Generates investment highlights calibrated to the three things every buyer cares about: growth potential, margin profile, and defensibility

**Knowledge Areas:**
- CIM narrative structure and flow
- Financial normalization and pro forma adjustments
- Confidentiality disclaimers and regulatory disclosure requirements
- Data-driven writing: "Revenue grew at a 15% CAGR from 2021-2024" not "strong growth"
- Investment highlight hierarchy: lead with what generates bids

**Full Scenario:**

**Scenario:** Tom Brennan, a VP in the Business Services group, is drafting a CIM for Project Keystone, a sell-side for a $95M revenue staffing and workforce solutions company. The company has 8 offices, 2,400 active contractors, and specializes in light industrial and manufacturing staffing in the Midwest.

Tom opens a conversation:

```
I need to start drafting the CIM for Project Keystone. Here's what I have:
- Management presentation (45 slides)
- FY2020-FY2024 audited financials
- FY2025 budget by branch
- Quality of Earnings report from Deloitte
- Customer data export (top 50 customers, anonymized)
```

Claude activates the cim-builder skill and responds:

"I'll structure the CIM for Project Keystone. Let me review your source materials and build the document. Based on the materials you've provided, here's the proposed structure:"

Claude produces a complete CIM with investment highlights that lead with the metrics staffing PE cares about:

1. **Resilient, growing platform**: $95M revenue with 11% CAGR, driven by industrial reshoring tailwinds and branch expansion (4 de novos in 3 years)
2. **Attractive margin profile**: 8.5% EBITDA margin (above peer average of 6-7%) driven by high-margin managed services mix (35% of revenue)
3. **Diversified, blue-chip customer base**: 400+ active customers, top 10 = 22% of revenue, 94% client retention rate
4. **Demonstrated M&A integration capability**: 3 tuck-in acquisitions completed since PE investment, all exceeding Year 1 EBITDA targets
5. **Significant organic growth runway**: Only 8 of 35 target MSAs penetrated; de novo playbook produces branch-level EBITDA breakeven within 9 months
6. **Experienced management team**: CEO and COO with combined 40+ years in staffing, retained through and incentivized by transaction

The financial section includes a revenue bridge by branch showing same-store growth versus new branch contribution, an EBITDA bridge from reported to adjusted (adding back PE management fees, one-time M&A costs, and a related-party lease normalization), and a working capital analysis highlighting the low capex, cash-generative nature of the staffing model.

**Edge Cases:**

1. **Incomplete financial history.** If fewer than 3 years of audited financials are available, Claude will note the limitation in the financial overview and supplement with unaudited management figures, clearly labeled.
2. **Customer concentration risk.** If the top customer exceeds 15% of revenue, Claude flags this as a known buyer concern and drafts mitigating language (contract terms, relationship duration, multi-location engagement).
3. **Negative EBITDA trend.** If margins are declining, Claude addresses this honestly while framing the narrative constructively (e.g., investments in growth, one-time costs, margin recovery plan).
4. **Sector-specific CIM conventions.** Healthcare, technology, and industrial CIMs have different emphasis areas. Claude adjusts the structure based on sector signals in the source materials.
5. **Pre-LOI vs. post-LOI versions.** Claude can produce both: an anonymized version for broad distribution and a full-disclosure version for shortlisted buyers.
6. **Dual-track IPO/M&A process.** When a company is running a concurrent IPO and private sale, the CIM must be carefully scoped to avoid creating securities law complications. Claude adjusts disclosure levels, flags forward-looking statements that could conflict with S-1 language, and structures the document so that financial projections can be selectively shared under NDA without jeopardizing the IPO track.

**Pro Tips:**

- The CIM is a sales document, but it must be honest. Lead with strengths, but do not hide material issues -- buyers will find them in diligence, and discovering hidden problems destroys trust and kills deals.
- Financial normalization should be clearly labeled and explained. A $2M management fee add-back is defensible; a $5M "non-recurring" restructuring charge that recurs annually is not.
- Get management to review for factual accuracy before distribution. The CIM represents the company to the buyer universe. Errors undermine credibility.
- The CIM sets valuation expectations. Make sure the narrative supports the asking price.

---

### Skill: merger-model

**Trigger Conditions:** Conversation mentions "merger model", "accretion dilution", "M&A model", "pro forma EPS", "merger consequences", or "deal impact analysis"

**Capabilities:**
- Builds complete accretion/dilution analysis with purchase price analysis, sources and uses, and pro forma income statement
- Models Year 1-3 EPS impact with synergy phase-in
- Produces sensitivity tables on premium vs. synergies and cash/stock mix
- Calculates breakeven synergies for EPS neutrality
- Shows both GAAP and adjusted (cash) EPS
- Includes purchase price allocation with goodwill and intangible amortization

**Knowledge Areas:**
- Purchase price mechanics: equity value, enterprise value, premium to current/unaffected
- Sources and uses construction: new debt, cash, stock, transaction/financing fees
- Pro forma adjustments: foregone interest on cash, new debt interest, intangible amortization, synergy phase-in
- Sensitivity analysis: two-way tables on key variables
- Exchange ratio mechanics for stock consideration

**Full Scenario:**

**Scenario:** Marco DeLuca, an Associate, is preparing merger consequences analysis for a pitch to Sterling Manufacturing (a $5B EV industrial conglomerate) showing what happens if they acquire Pacific Coatings, a specialty chemicals company.

Marco starts the conversation:

```
I need a merger model for Sterling Manufacturing acquiring Pacific Coatings.

Sterling (Acquirer):
- Share price: $142, Shares: 85M, Market Cap: $12.1B
- LTM EPS: $6.80 (GAAP), $7.25 (adjusted)
- NTM EPS: $7.40 (GAAP), $7.85 (adjusted)
- Pre-tax cost of debt: 5.25%, Tax rate: 24%
- Cash: $1.8B, Net debt: $2.5B

Pacific Coatings (Target):
- Share price: $38, Shares: 40M, Market Cap: $1.52B
- LTM EBITDA: $180M, LTM Net Income: $95M
- Net debt: $280M

Deal terms:
- Offer: $48/share (26.3% premium)
- 60% cash / 40% stock
- $750M new debt at 5.25%
- Synergies: $40M run-rate (30% Y1, 70% Y2, 100% Y3)
- Fees: $25M transaction + $8M financing
- Intangibles: $60M amortized over 15 years ($4M/yr)
```

Claude activates the merger-model skill and produces:

**Purchase Price Analysis:**
- Offer: $48/share, 26.3% premium
- Equity value: $1,920M
- Enterprise value: $2,200M
- EV/LTM EBITDA: 12.2x
- Implied P/E: 20.2x

**Pro Forma Year 1 EPS (GAAP):**
- Sterling standalone: $6.80
- Plus: Pacific net income contribution (partial year adj.): +$0.42
- Plus: Synergies at 30% phase-in, after tax: +$0.11
- Less: Foregone interest on cash used ($1.15B x 3% x 76%): -$0.31
- Less: New debt interest ($750M x 5.25% x 76%): -$0.35
- Less: Intangible amortization ($4M x 76%): -$0.04
- Pro forma EPS: $6.63
- **Accretion/(Dilution): (2.5%)**

By Year 3, with full synergies and target earnings growth, the deal is 4.1% accretive on GAAP EPS.

**Breakeven:** $28M pre-tax synergies needed for Year 1 GAAP EPS neutrality.

The sensitivity table shows the deal is accretive in Year 1 at any premium below 20% with $40M+ synergies, giving the MD ammunition to advise Sterling on bid strategy.

**Edge Cases:**

1. **All-stock deal.** No cash used, no new debt. Dilution comes entirely from new shares. The model shifts to exchange ratio sensitivity.
2. **Target with negative net income.** The model flags that the acquisition is inherently dilutive from day one and requires synergies to offset the loss absorption.
3. **Cross-border transaction.** Different tax jurisdictions require separate tax rate assumptions for synergies realized in each jurisdiction. Claude will ask for jurisdictional tax rates.
4. **Leveraged buyout overlay.** If the acquirer is a PE sponsor, the model shifts to an LBO return analysis rather than accretion/dilution. Claude will ask whether the buyer is strategic or financial.
5. **Contingent consideration.** Earnout structures require modeling multiple outcome scenarios. Claude builds contingent payment into Year 2-3 sensitivity.
6. **Stapled financing packages.** In sell-side processes where the bank provides stapled financing to buyers, the model incorporates the staple terms (committed debt amount, rate, tenor) as the base case financing assumption and runs a sensitivity showing buyer economics with and without the staple -- critical for evaluating whether the financing offer enhances competitive tension.
7. **Consortium / club bids.** When two or more PE sponsors co-bid, the model splits equity contributions between consortium members, models each sponsor's pro-rata return separately, and adjusts governance assumptions (board composition, exit rights) that affect synergy realization and management incentive structures.

---

### Skill: deal-tracker

**Trigger Conditions:** Conversation mentions "deal tracker", "deal status", "where are we on", "process update", "deal pipeline", or "weekly deal review"

**Capabilities:**
- Maintains a multi-deal pipeline view with stage, size, and status
- Tracks 17 standard milestones per deal from engagement through close
- Manages cross-deal action items with owners, priorities, and due dates
- Generates weekly deal review summaries for team meetings
- Flags at-risk deals based on milestone slippage or buyer feedback patterns

**Knowledge Areas:**
- M&A process stages and standard milestone sequence
- Action item management with P0/P1/P2 prioritization
- Weekly review format: one-line status, key developments, upcoming milestones, blockers, next-week actions
- Pipeline revenue forecasting based on deal stage and probability
- Buyer feedback pattern recognition

**Full Scenario:**

**Scenario:** Amanda Foster, a VP in the Consumer & Retail group, manages a book of four active mandates. It is Sunday evening, and she needs to prepare for Monday morning deal review with the group head.

```
Let me update the deal tracker for my Monday review. Here's the current status:

Project Phoenix (Beauty brand, $200M EV): Marketing phase. CIM distributed to 22 buyers
  last week. 18 NDAs signed. 4 buyers slow to engage. IOI deadline: April 4.

Project Horizon (Outdoor recreation platform, $350M EV): IOI phase complete. Received
  8 IOIs ranging from $320M-$410M. Shortlist of 5 selected. Management meetings
  scheduled April 7-18.

Project Ember (Specialty food company, $120M EV): Diligence phase. 3 buyers in data
  room. One buyer (Strategic Buyer A) flagged concerns about customer concentration.
  Final bid deadline: April 25.

Project Aurora (DTC wellness brand, $80M EV): Pre-marketing. Teaser approved by client.
  Buyer list finalized (28 targets). Ready to begin outreach this week.
```

Claude generates a comprehensive deal review package:

**Pipeline Summary:**
- 4 active deals, $750M total EV
- 1 deal at risk (Ember -- customer concentration concern)
- Expected closings this quarter: 1 (Phoenix, if process stays on track)
- New mandates: 0 in pipeline, 2 pitches scheduled this month

**Weekly Review -- Project Phoenix:**
- Status: On Track
- Key development: CIM distributed to 22 buyers; strong initial engagement (18/22 NDAs signed, 82%)
- Upcoming: IOI deadline April 4 (3 weeks); expect 10-14 IOIs based on engagement level
- Action items: Follow up with 4 non-engaged buyers by Wednesday (James, P0)

**Weekly Review -- Project Ember (AT RISK):**
- Status: At Risk
- Key development: Strategic Buyer A flagged customer concentration in DD Q&A (top customer = 28% of revenue). Two other buyers have not raised the issue.
- Risk assessment: If Strategic Buyer A drops, we have 2 remaining bidders. Minimum viable competition requires 3 final bidders.
- Recommended action: Prepare customer concentration mitigant package (long-term contract, multi-year growth with top customer, diversification trend). VP to lead.
- Action items: Draft concentration memo for data room (Elena, P0, due April 2); Schedule call with Strategic Buyer A's corp dev lead to address concerns (Amanda, P0, due March 31)

**Edge Cases:**

1. **Dead deal resurrection.** A deal marked "dead" 3 months ago gets re-engaged by a buyer. Claude moves it from archive to active with a note on the gap and any changed circumstances.
2. **Parallel processes.** The same buyer is in two of your active processes. Claude flags the conflict and recommends coordinating outreach timing.
3. **Milestone regression.** A deal moves backward (e.g., from final bids back to diligence because a buyer requested additional time). Claude updates the timeline and flags the regression.

---

### Skill: process-letter

**Trigger Conditions:** Conversation mentions "process letter", "bid instructions", "IOI letter", "bid procedures", "final round letter", or "management meeting invite"

**Capabilities:**
- Drafts three types of process correspondence: initial process/IOI instructions, final bid procedures, and management meeting invitations
- Includes all required sections for each letter type
- Produces Word documents with professional formatting and firm letterhead placeholder
- Generates track-changes versions for client review

**Knowledge Areas:**
- IOI instruction components: introduction, process overview, IOI requirements, submission details, confidentiality, contacts
- Final bid components: all IOI sections plus SPA markup, financing commitments, remaining diligence, exclusivity terms, regulatory analysis, key personnel terms, binding vs. non-binding clarity, evaluation criteria
- Management meeting components: logistics, attendees, agenda, ground rules, materials, follow-up process
- Process letter tone: clear, professional, organized
- Legal coordination requirements

**Full Scenario:**

**Scenario:** Ryan Park, an Associate, needs to draft a management meeting invitation for the 5 shortlisted buyers in the Project Horizon (outdoor recreation) process.

```
I need a management meeting invitation for Project Horizon. We've selected 5 buyers
from the IOI round and need to schedule management presentations.

Details:
- Dates: April 7-18, one buyer per day
- Location: Company HQ in Portland, OR (or video for international buyers)
- Duration: 4 hours (9 AM - 1 PM PT)
- Company presenters: CEO, CFO, VP Sales, VP Operations
- Agenda: Company overview (45 min), Financial deep dive (45 min), Operations
  walkthrough (45 min), Growth strategy (30 min), Q&A (60 min)
- Data room: Enhanced access granted after management meeting
- Post-meeting: Written questions due within 5 business days
- Final bid deadline: May 16, 2025
```

Claude produces a polished management meeting invitation with:

- **Logistics**: Specific date ranges with instruction to coordinate scheduling through the bank, address and parking details for in-person, video link option noted
- **Attendee guidance**: "We suggest your team include the relevant deal principal, operating partner or portfolio manager, and any sector specialists"
- **Detailed agenda**: Time-blocked with presenter names
- **Ground rules**: No recording, confidentiality reminder, questions directed through the presentation team
- **Materials**: "An updated management presentation will be distributed 48 hours prior to your scheduled meeting"
- **Follow-up protocol**: Written questions to the bank within 5 business days, responses distributed to all shortlisted parties simultaneously
- **Final bid reminder**: "Final bids are due May 16, 2025 at 5:00 PM ET"

**Edge Cases:**

1. **Virtual-only management meetings.** For fully virtual processes, Claude adjusts logistics, adds technology requirements (Zoom/Teams link, backup dial-in), and includes screen-sharing protocols.
2. **Buyer-specific restrictions.** If a buyer has indicated they will not attend in-person (international sponsor, travel policy), Claude notes the accommodation.
3. **Staggered information release.** Some processes release different information at different stages. Claude can draft letters that specify what additional materials become available at each milestone.
4. **Go-shop provisions.** In PE-backed sell-sides where the board grants exclusivity before a full market check, final bid letters often include go-shop window terms (typically 30-45 days). Claude drafts the go-shop section with window duration, superior proposal definition, and matching rights -- standard in sponsor-to-sponsor transactions.
5. **Break-up fee structures.** Final bid procedure letters increasingly address termination fees upfront. Claude includes break-up fee provisions (typically 2-4% of equity value), reverse break-up fees for financing failure, and expense reimbursement caps when instructed to include termination economics.

---

### Skill: pitch-deck

**Trigger Conditions:** User provides a PowerPoint template to populate, mentions populating or filling a pitch deck template, or needs to transfer data into existing slide layouts

**Capabilities:**
- Populates investment banking pitch deck templates with data from source files
- Handles market definition, TAM/sizing, competitive landscape, financial summary, and transaction comparable slides
- Creates actual PowerPoint table objects (never pipe/tab-separated text)
- Follows a 5-phase workflow: data extraction, content mapping, template population, validation loop, final verification
- Enforces strict anti-pattern detection: no data dumped into placeholder boxes, no text-based "tables", no inherited placeholder formatting

**Knowledge Areas:**
- PowerPoint XML patterns for tables, shapes, arrows (via xml-reference.md)
- Formatting standards: bullet symbols, font hierarchy, alignment, text density
- Calculation verification: CAGR projections, valuation multiples, market share, growth rates
- Slide template mapping: content requirements for common slide types
- LibreOffice rendering limitations and validation workflow

**Reference Files (loaded at task start):**
- `formatting-standards.md`: Text, bullets, tables, charts, alignment
- `slide-templates.md`: Content mapping for common slide types
- `xml-reference.md`: PowerPoint XML patterns for programmatic editing
- `calculation-standards.md`: Financial formula verification (CAGR, multiples, consensus)

**Full Scenario:**

**Scenario:** Lisa Chang, a VP, has a client pitch tomorrow. She has a 15-slide firm-branded template and an Excel file with market data, comps, and financial projections. She needs the template populated.

```
I need to populate our firm's pitch deck template with data for a healthcare IT M&A pitch.

Template: GS_Healthcare_IT_Pitch_Template.pptx (15 slides)
Data sources:
- Market_Data.xlsx (TAM sizing from 4 research firms)
- Comps_Table.xlsx (12 precedent transactions)
- Client_Financials.xlsx (5-year historicals + 3-year projections)
```

Claude loads the pitch-deck skill and begins:

**Phase 1 (Data Extraction):** Creates backup of template, extracts data from all three Excel files, validates numbers against originals, standardizes to $M, notes calculations that need verification.

**Phase 2 (Content Mapping):** Analyzes template structure slide-by-slide, maps source data to template sections, identifies two data gaps (need current quarter revenue and updated share price), flags them for Lisa.

**Phase 3 (Population):** Populates each section with mapped content, creates actual table objects for comps (not pipe-separated text), deletes colored instruction boxes and replaces with production formatting, inserts company logo from task files.

**Phase 4 (Validation):** Converts each slide to image, checks for text overlap, content boundaries, formatting consistency. Fixes a table that overflowed the designated area on slide 7. After 2 cycles, all checks pass.

**Phase 5 (Delivery):** Delivers populated .pptx with the disclaimer: "This file was validated using LibreOffice. Please review in Microsoft PowerPoint before distribution, as rendering differences may exist."

**Edge Cases:**

1. **Template uses custom fonts.** Claude will use the template's font family but warn if the fonts are not available on the rendering system.
2. **Data conflicts between sources.** If Market_Data.xlsx and Client_Financials.xlsx show different revenue figures, Claude flags both values and asks which source to use.
3. **Slide requires a chart that the data does not support.** If the template has a waterfall chart placeholder but the data is a simple time series, Claude recommends a chart type substitution and asks for approval.
4. **Complex formatting after 3 validation cycles.** If issues persist after 3 fix cycles (font rendering, complex shape alignment), Claude documents remaining problems and delivers with explicit disclaimer listing unresolved items.

---

### Skill: teaser

**Trigger Conditions:** Conversation mentions "teaser", "blind teaser", "anonymous profile", "one-pager for process", or "draft teaser for sell-side"

**Capabilities:**
- Drafts anonymous one-page company teasers for sell-side processes
- Enforces anonymization: no company name, brand names, product names, specific city, named customers
- Produces compelling, concise summaries that generate NDA interest
- Outputs in Word (.docx), PDF, and optional PowerPoint (single slide)

**Knowledge Areas:**
- Teaser structure: header, company description, investment highlights, financial summary, transaction overview
- Anonymization techniques: geographic generalization, revenue ranges, role-based descriptions
- Sell-side marketing language: "leading provider", "differentiated platform", "demonstrated ability to..."
- Target audience calibration: strategic vs. financial buyer emphasis
- Financial metric disclosure strategy: enough to qualify buyers, not enough to disqualify the process

**Full Scenario:**

**Scenario:** Nicole Adams, an Analyst, is drafting a teaser for Project Meridian, a sell-side for a regional managed IT services provider.

```
I need a teaser for Project Meridian.

Company: Regional managed IT services and cybersecurity provider
Sector: IT Services / Managed Security
Revenue: $45M (FY2024)
Growth: 18% CAGR (3 years)
EBITDA: $8M (17.8% margin)
Recurring revenue: 78% (managed services contracts)
Customers: 180+ SMB and mid-market clients
Geography: Southeastern US (4 offices)
Employees: 210
Key highlights:
- 78% recurring revenue with 95% client retention
- Cross-sell motion: 40% of clients now take 3+ services
- SOC-as-a-Service offering growing 45% YoY
- Average contract value increased 22% in FY2024
Transaction: 100% sale, founder looking to retire
```

Claude generates a teaser that leads with the recurring revenue and retention story (what MSP buyers care about most), anonymizes geography to "Southeastern United States," uses revenue range of "$40M-$50M" to broaden anonymity in a fragmented MSP market, and frames the founder retirement as "management transition with a deep bench of tenured leaders."

The anonymization check catches that "4 offices in Southeastern US" could narrow identification. Claude recommends changing to "multiple offices across the Southeast" and removing the exact employee count (210 is distinctive in the mid-market MSP space).

**Edge Cases:**

1. **Highly distinctive company.** If the target is the only company in its niche at its revenue level, Claude recommends broadening the sector description and using wider revenue ranges.
2. **Public target.** If the target is publicly traded, the teaser approach changes fundamentally (the company is already identified). Claude adjusts to an "opportunity overview" format.
3. **Multiple transaction structures.** If the seller is open to 100% sale, majority recapitalization, or minority growth investment, Claude structures the transaction overview to present all options.
4. **Dual-track IPO/M&A process.** When a company is simultaneously preparing for an IPO and running a private sale process, the teaser must be crafted to avoid conflict with SEC quiet-period restrictions while still generating buyer interest. Claude adjusts the transaction overview to reference "exploring strategic alternatives" without language that could constitute a public offering, and notes that financial disclosure levels may differ from a standard sell-side teaser to preserve IPO optionality.

---

### Skill: datapack-builder

**Trigger Conditions:** Conversation involves building data packs from CIMs, offering memorandums, SEC filings, web search, or MCP server data for investment committee review

**Capabilities:**
- Transforms financial data from multiple sources into standardized 8-tab Excel workbooks
- Enforces strict formatting rules: blue text for inputs, black for formulas, green for cross-sheet links
- Uses formula-based calculations exclusively (no hardcoded values)
- Traces every number to source document with page reference
- Builds EBITDA normalization schedules with documented adjustments
- Supports industry-specific adaptations: SaaS, manufacturing, real estate, healthcare

**Knowledge Areas:**
- 8-tab workbook structure: Executive Summary, Historical Financials, Balance Sheet, Cash Flow, Operating Metrics, Segment Performance, Market Analysis, Investment Highlights
- Format detection rules: currency for financial data ($), number format for operational data (no $), percentages for rates
- EBITDA normalization: restructuring charges, SBC, acquisition costs, legal settlements, asset impairments, related-party adjustments
- Scenario building: Management Case, Base Case (risk-adjusted), Downside Case
- Quality control: balance sheet balance verification, cash flow ties, formula integrity checks

**Full Scenario:**

**Scenario:** Alex Turner, an Associate at a PE fund, receives a CIM for a potential platform investment in a specialty chemical distributor. He needs to build a data pack for the investment committee meeting in 5 days.

```
I need to build a data pack from this CIM. The company is Precision Chemical Distribution,
a specialty chemical distributor doing $280M in revenue with $42M EBITDA.

Source: CIM (85 pages), attached
Additional: I found their 10-K on EDGAR for supplemental data
```

Claude activates the datapack-builder skill and begins:

**Phase 1 (Data Extraction):** Reads the CIM systematically, extracts 5 years of historical income statements, balance sheets, and cash flows. Notes page references for every data point. Identifies management projections for FY2025-FY2027. Pulls supplemental segment data from the 10-K.

**Phase 2 (Normalization):** Creates an EBITDA adjustment schedule:

| Adjustment | FY2022 | FY2023 | FY2024 | Source |
|-----------|--------|--------|--------|--------|
| Reported EBITDA | $35.0 | $38.5 | $42.0 | CIM p.48 |
| + Restructuring (facility closure) | $2.1 | -- | -- | CIM p.52 |
| + Owner compensation above-market | $1.5 | $1.5 | $1.5 | CIM p.53 |
| + One-time ERP implementation | -- | $3.2 | $0.8 | CIM p.54 |
| - SBC (recurring, do NOT add back) | -- | -- | -- | Conservative treatment |
| **Adjusted EBITDA** | **$38.6** | **$43.2** | **$44.3** | |

The "do NOT add back" note on SBC reflects the base case (conservative) approach. The management case would include SBC addback per industry convention.

**Phase 3 (Build Workbook):** Creates the 8-tab workbook with:
- All financial data in $M with accounting format
- Blue font for hardcoded inputs (historical actuals, assumptions)
- Black font for all formulas (subtotals, growth rates, margins)
- Freeze panes on row and column headers
- Single underline above subtotals, double underline below net income
- Operating metrics tab with units, stores, and employees in number format (no $)

**Phase 4 (Scenario Building):**
- Management Case: Uses CIM projections as-is
- Base Case: Haircuts revenue growth from 12% to 8%, limits margin expansion to 50bps/year (vs. management's 100bps), increases capex assumption by 15%
- Downside: Models 5% revenue decline and 200bps margin compression

**Phase 5 (Quality Control):** Verifies balance sheet balances, cash flow ties, and formula integrity across all tabs. Spots a $0.3M rounding discrepancy between the CIM's reported capex and the 10-K figure -- documents both with footnote.

**Edge Cases:**

1. **CIM with limited financial disclosure.** Some CIMs provide only 2 years of history and no balance sheet. Claude builds what is available and documents data gaps for the diligence request list.
2. **Conflicting data sources.** Revenue in the CIM and the 10-K differ by $2M due to restatement. Claude presents both, cites sources, and flags for confirmation during diligence.
3. **Non-standard fiscal year.** Target has a March fiscal year-end. Claude labels all periods correctly and notes the calendar mismatch if comparing to December FY peers.
4. **Mixed currency.** Target reports in EUR but has USD subsidiaries. Claude standardizes to the primary reporting currency and documents the FX rate used.
5. **Add-on vs. platform analysis.** For a bolt-on acquisition to an existing portfolio company, Claude includes a combined entity tab showing pro forma revenue, EBITDA, and synergies.

---

### Skill: strip-profile

**Trigger Conditions:** Conversation mentions "strip profile", "company profile", or "one-pager for pitch book"

**Capabilities:**
- Creates professional 1-4 slide company strip profiles
- Uses 4:3 aspect ratio (standard IB pitch book format, 10" x 7.5")
- Generates four-quadrant layouts with accent bars, brand colors, and professional typography
- Produces information-dense slides designed to pass the "30-second comprehension test"
- Supports both public companies (with stock chart and ownership) and private companies (with recent developments)

**Knowledge Areas:**
- Quadrant layout positioning: precise inch-based coordinates for 4:3 slides
- Font hierarchy: 24pt title, 14pt quadrant headers, 11pt body, 10pt tables, 9pt charts, 8pt sources
- Information density techniques: combining facts on bullets, including numbers with every claim, adding context (vs. industry averages)
- Chart type selection: line for trends, bar for geographic breakdown, pie for product mix, column for comparisons
- Brand color research and application

**Full Scenario:**

**Scenario:** Daniel Kim, an Analyst, needs a 3-slide profile of a potential acquisition target for a healthcare-focused PE client meeting.

```
I need a 3-slide strip profile for UnitedHealth Group (UNH) for a client meeting.
Focus on: insurance segment vs. Optum, recent M&A activity, and margin trajectory.
Use their actual brand colors.
```

Claude activates the strip-profile skill and:

1. **Researches UNH brand colors** (via web search): navy blue (#002677), sky blue (#00BED5), white
2. **Plans the outline** with actual data and presents to Daniel for alignment
3. **Builds Slide 1** (Overview): Four-quadrant layout with UnitedHealthcare and Optum segment data, financial table showing $372B revenue / $29B operating earnings / 7.8% margin, top 5 institutional shareholders
4. **Builds Slide 2** (Segment Deep Dive): Two-column layout -- UnitedHealthcare (insurance, 62% of revenue) vs. Optum (health services, 38% of revenue, but 52% of operating earnings). Margin comparison chart.
5. **Builds Slide 3** (M&A & Growth): Timeline of recent acquisitions (Change Healthcare, LHC Group, Amedisys), strategic rationale for each, forward growth drivers, analyst consensus estimates

Each slide is visually validated, checked for text overlap and cutoff, and delivered for Daniel's review before proceeding to the next.

**Edge Cases:**

1. **Private company with limited data.** Claude uses available information (company website, press releases, industry estimates) and flags data limitations. No fabricated numbers.
2. **Company with no established brand colors.** Claude defaults to a professional navy/gray color scheme and notes that brand colors could not be verified.
3. **Multi-slide profile with chart data gaps.** If stock price history is unavailable (private company), Q4 replaces the stock chart with a Recent Developments or M&A History section.

---

### Skill: buyer-list

**Trigger Conditions:** Conversation mentions "buyer list", "buyer universe", "potential acquirers", "who would buy this", "strategic buyers", or "financial sponsors"

**Capabilities:**
- Identifies strategic acquirers across four categories: direct competitors, adjacent players, vertical integrators, platform builders
- Identifies financial sponsors across three categories: platform investors, add-on buyers, growth equity
- Assesses each buyer on strategic fit, financial capacity, M&A track record, and likelihood
- Tiers the universe into Tier 1 (5-10), Tier 2 (10-15), and Tier 3 (10-20) with specific action plans
- Maps contacts for Tier 1: decision maker, relationship status, approach channel

**Knowledge Areas:**
- Strategic buyer identification: how to think about competitive dynamics, adjacencies, vertical integration, and platform strategies
- Financial sponsor identification: fund size vs. deal size matching, fund vintage and deployment pace, sector focus
- Antitrust screening: flagging combinations that may face regulatory scrutiny
- Contact mapping: identifying corp dev heads, PE partners, and relationship pathways
- Dynamic tiering: adjusting buyer priority as the process evolves

**Full Scenario:**

**Scenario:** Michael Tan, an Associate, is building the buyer universe for a $40M revenue commercial landscaping platform backed by a regional PE fund (Project Greenfield).

```
Build a buyer list for Project Greenfield.

Target: Commercial landscaping services platform
Revenue: $40M, EBITDA: $7M (17.5% margin)
Geography: Mid-Atlantic US, 6 branches
Highlights: Recurring contract base (85%), commercial/institutional focus (no residential),
  integrated design-build-maintain model, 200+ commercial accounts
Deal size: ~$70M-$90M EV (10-13x EBITDA)
Seller preference: PE recap or full sale; open to both strategic and financial buyers
```

Claude generates a 38-buyer universe:

**Strategic Tier 1:**
- BrightView Holdings (NYSE: BV): Largest commercial landscaper in US, $2.7B revenue, active acquirer (12 deals in 3 years). Direct competitor. Contact: SVP Corp Dev.
- TruGreen (PE-backed, Clayton Dubilier): $1.6B revenue, expanding from residential into commercial. Adjacent play. Contact: VP Strategic Initiatives.
- ABM Industries (NYSE: ABM): $8B facility services company, landscaping as adjacency to their janitorial/engineering services. Vertical integrator. Contact: SVP M&A.

**Financial Tier 1:**
- KKR (Landscape Services portfolio): Owns two regional landscaping platforms, actively building national platform through add-ons. This would be a bolt-on acquisition. Contact: Partner, Services Team.
- Harvest Partners: Mid-market PE with facilities services focus. $4B fund. Deal size perfect for platform acquisition. Contact: Managing Director.

The buyer list includes antitrust flags (BrightView + Project Greenfield would create >20% share in two Mid-Atlantic metros, warranting HSR analysis) and PE fund vintage notes (Harvest Partners Fund IX is in Year 3 with 35% deployed -- peak acquisition appetite).

**Edge Cases:**

1. **Very niche sector.** If only 5 strategic buyers exist in the space, Claude expands to adjacent sectors and increases financial sponsor coverage.
2. **International buyer consideration.** Claude includes relevant international buyers with a note on cross-border complexity (FX, regulatory, cultural integration).
3. **Seller exclusion list.** If the client says "exclude BrightView -- bad relationship," Claude removes them and adjusts tiering.
4. **Dual-track process.** If the seller is running an IPO dual-track, Claude includes a separate section on "IPO Readiness vs. Sale" with market conditions assessment.
5. **Consortium possibilities.** For larger deals, Claude identifies potential consortium partners (two sponsors co-investing) based on complementary portfolio companies.
6. **Hostile / unsolicited defense scenarios.** When the buyer-list skill is used defensively -- a client has received an unsolicited bid and needs to identify white knights or alternative acquirers -- Claude shifts the framework to prioritize speed-to-close, regulatory feasibility, and willingness to pay a topping bid. The tiering criteria change from "strategic fit" to "ability and motivation to outbid the hostile bidder," and the contact mapping emphasizes existing board relationships and prior expressions of interest.

---

## Part IV: Connectors & MCP Servers

### Standalone Architecture

The investment-banking plugin ships with an empty MCP configuration:

```json
{
  "mcpServers": {}
}
```

This is intentional. The investment-banking plugin is a **standalone skills plugin** -- all nine skills work with user-provided data (file uploads, pasted financials, verbal descriptions). You do not need any external data connections to draft a CIM, build a merger model, or create a buyer list.

### Optional Data Connectivity via Financial-Analysis Plugin

For automatic live data retrieval, install the **financial-analysis** companion plugin. It provides connections to **11 MCP servers** covering market data, financial analytics, credit research, news, deal databases, and document management:

| # | Server | Provider | URL | IB Use Cases |
|---|--------|----------|-----|-------------|
| 1 | **Daloopa** | Daloopa | `mcp.daloopa.com/server/mcp` | Automated financial data extraction from filings for datapacks and CIMs |
| 2 | **Morningstar** | Morningstar | `mcp.morningstar.com/mcp` | Fund ownership data for strip profiles, equity research for buyer capacity assessment |
| 3 | **S&P Global / Kensho** | S&P Global | `kfinance.kensho.com/integrations/mcp` | Market intelligence, credit ratings, industry benchmarks for CIMs and pitch decks |
| 4 | **FactSet** | FactSet | `mcp.factset.com/mcp` | Consensus estimates, valuation multiples, and ownership for strip profiles and merger models |
| 5 | **Moody's** | Moody's | `api.moodys.com/genai-ready-data/m1/mcp` | Credit analysis, default probabilities for financing assumptions in merger models |
| 6 | **MT Newswires** | MT Newswires | `vast-mcp.blueskyapi.com/mtnewswires` | Real-time news for deal context, market-moving events, and management meeting prep |
| 7 | **Aiera** | Aiera | `mcp-pub.aiera.com` | Earnings call transcripts and event monitoring for CIM industry sections and buyer research |
| 8 | **LSEG** | LSEG (London Stock Exchange Group) | `api.analytics.lseg.com/lfa/mcp` | Market data, analytics, and pricing for international deal comps and valuations |
| 9 | **PitchBook** | PitchBook | `premium.mcp.pitchbook.com/mcp` | PE deal history, fund data, and M&A precedent transactions for buyer lists and valuations |
| 10 | **Chronograph** | Chronograph | `ai.chronograph.pe/mcp` | PE portfolio monitoring and fund analytics for financial sponsor buyer assessment |
| 11 | **Egnyte** | Egnyte | `mcp-server.egnyte.com/mcp` | Secure document management for CIM storage, data room materials, and deal file organization |

These servers are configured in the financial-analysis plugin's `.mcp.json`. When both plugins are installed, IB skills can pull live data automatically. Without the companion plugin, you provide deal data manually via file upload or paste -- all skills produce identical output either way.

### How It Works in Practice

When you install the investment-banking plugin:

1. The plugin activates its 7 commands and 9 skills immediately
2. Skills work with whatever data you provide -- manual input is always sufficient
3. If the financial-analysis plugin is also installed and its MCP servers are authenticated, skills detect the available data connections and pull data automatically
4. If a specific MCP server is not connected (e.g., you have FactSet but not PitchBook), Claude uses connected servers where available and asks for manual input where needed

### What This Means for You

**With the financial-analysis plugin installed:** Commands like `/one-pager AAPL` and `/merger-model` can pull live share prices, consensus estimates, and ownership data without manual input. The CIM builder can pull financial data via Daloopa and S&P Global. The buyer-list skill can research acquisition histories through PitchBook and Chronograph.

**Without the financial-analysis plugin:** Every command still works. Claude asks you to provide the data it would have pulled automatically. You paste financials, share data files, or describe the information verbally. The deal-execution intelligence, output structure, and quality checklists remain fully available.

### Recommended Setup

For the full investment banking workflow, install both plugins:

```bash
# Step 1: Install the companion plugin (provides MCP data connectivity to 11 servers)
claude plugins add anthropics/financial-services-plugins financial-analysis

# Step 2: Install the investment banking plugin (provides deal execution skills)
claude plugins add anthropics/financial-services-plugins investment-banking
```

Then authenticate the MCP servers you have access to through the financial-analysis plugin's settings. The most impactful connections for IB work are FactSet (consensus estimates and multiples), PitchBook (deal comps and PE data), and Daloopa (automated financial data extraction).

---

## Part V: Customization & Extension

### CLAUDE.md Overrides for Firm-Specific Workflows

You can customize the investment banking plugin's behavior by adding instructions to your project's `CLAUDE.md` file. These overrides take effect for every conversation in the project, allowing you to embed firm-specific standards without modifying the plugin itself.

**Example: Firm-specific CIM standards**

```markdown
# Firm Standards

## CIM Formatting
- Always use firm template: use the Baker & Associates CIM template in /templates/cim/
- Executive summary must be exactly 2 pages, no more
- Investment highlights limited to 5 (not 7)
- Financial overview must include a 5-year revenue bridge chart
- Include a one-page "Why [Company]?" summary before the executive summary
- Appendix must include a detailed org chart and management assessment matrix

## Process Letters
- All process letters must reference the firm's standard NDA template
- IOI deadlines must be on Fridays at 5:00 PM ET (firm convention)
- Include antitrust assessment section in all final bid letters

## Pitch Decks
- Use firm font: Proxima Nova (not Arial)
- Accent color: #1B365D (firm navy)
- All slides must include firm logo in bottom-right corner
- Source line must read "Source: Baker & Associates analysis, [data provider]"
```

### The .claude/investment-banking.local.md Configuration

The plugin ships with an example configuration file at `.claude/investment-banking.local.md.example`. Copy this file to `.claude/investment-banking.local.md` and customize it for your personal workflow.

**What You Can Configure:**

| Section | Purpose | Example |
|---------|---------|---------|
| Personal Info | Name, title, group, firm, email signature | "Sarah Chen, VP, Technology M&A, Goldman Sachs" |
| Coverage Focus | Sectors and verticals | Enterprise Software, Fintech, Cybersecurity |
| Deal Parameters | Typical deal size range, transaction types | $50M-$500M; M&A Sell-side, Buy-side, Capital Raise |
| Active Mandates | Current live deals with stages and milestones | Project Alpine: Sell-side, Marketing phase, next: mgmt presentations |
| Priority Targets | Companies being tracked for potential mandates | Target Corp: strategic fit for Client X, initial outreach |
| Valuation Defaults | Preferred methodologies and multiples | Comparable Companies, Precedent Transactions, DCF; EV/Revenue, EV/EBITDA, EV/ARR |

**Example Configuration:**

```yaml
name: "Sarah Chen"
title: "Vice President"
group: "Technology M&A"
firm: "Goldman Sachs"
email_signature: |
  Best regards,
  Sarah Chen
  Vice President | Technology M&A
  Goldman Sachs
  +1 (212) 555-0142

sectors:
  - "Enterprise Software"
  - "Fintech"
  - "Cybersecurity"

typical_deal_size_range: "$50M - $500M"

active_mandates:
  - name: "Project Alpine"
    type: "Sell-side M&A"
    stage: "Marketing"
    next_milestone: "Management presentations"
    date: "2025-01-20"

priority_targets:
  - company: "CloudSecure Inc."
    rationale: "Strategic fit for Client X"
    status: "Initial outreach"

default_valuation_methodologies:
  - "Comparable Companies"
  - "Precedent Transactions"
  - "DCF"
comps_multiples:
  - "EV/Revenue"
  - "EV/EBITDA"
  - "EV/ARR"
```

When this configuration is active, Claude knows your name and title (for process letter signatures), your coverage sectors (for buyer list prioritization), your active mandates (for deal tracker context), and your valuation preferences (for merger model defaults).

### Industry-Specific Adaptations

The plugin's skills are sector-agnostic by default, but you can specialize them through CLAUDE.md overrides:

**Healthcare Investment Banking:**

```markdown
# Healthcare IB Adaptations

## CIM Structure
- Include a dedicated "Regulatory & Compliance" section after Industry Overview
- Patient/customer metrics should include payor mix breakdown (Medicare, Medicaid, commercial, self-pay)
- Growth opportunities must address certificate of need (CON) states
- Financial overview must show revenue per visit/patient/bed-day as applicable

## Valuation
- Primary multiples: EV/EBITDA, EV/Revenue, Price/Earnings
- Include healthcare-specific metrics: EV/Bed, EV/Provider, EV/Covered Life as applicable
- Precedent transactions should be segmented by sub-sector (physician practice, behavioral health, home health, etc.)

## Buyer List
- Include healthcare-focused PE sponsors (Frazier, Welsh Carson, Lee Equity, Kohlberg)
- Flag CON and state licensure transfer requirements for strategic buyers
- Note anti-kickback and Stark Law considerations for physician practice deals
```

**Technology M&A:**

```markdown
# Technology M&A Adaptations

## CIM Structure
- Lead financial section with ARR/MRR metrics, not total revenue
- Include Rule of 40 analysis (Growth % + FCF Margin %)
- Customer section must include cohort analysis, NRR, gross retention, and logo churn
- Technology section should cover architecture, cloud infrastructure, and technical debt assessment

## Valuation
- Primary multiples: EV/ARR, EV/NTM Revenue, EV/EBITDA (if positive)
- Include SaaS benchmarking (Bessemer Cloud Index, KeyBanc SaaS Survey)
- Revenue quality adjustments for services vs. recurring revenue

## Buyer List
- Weight heavily toward PE software specialists (Thoma Bravo, Vista Equity, Insight Partners)
- Include corporate VC arms of strategic buyers (Salesforce Ventures, Cisco Investments)
- Note integration complexity for horizontal vs. vertical SaaS acquisitions
```

**Industrials M&A:**

```markdown
# Industrials M&A Adaptations

## CIM Structure
- Include capacity utilization analysis and production efficiency metrics
- Operations section must cover plant/facility assessment and capex history
- Supply chain section with key supplier dependencies and commodity exposure
- Environmental compliance and ESG assessment

## Valuation
- Primary multiples: EV/EBITDA, EV/Revenue
- Include asset-based valuation as a floor (replacement cost)
- Backlog and order book analysis for visibility assessment

## Buyer List
- Include foreign strategic buyers (European industrials, Japanese conglomerates)
- Note trade policy and CFIUS considerations for foreign acquirers
- Assess labor union and collective bargaining implications for strategic combinations
```

### Multi-Plugin Workflows

The investment-banking plugin is most powerful when combined with other plugins in the financial services ecosystem. Here are common multi-plugin workflows:

**Full Sell-Side Execution (Investment Banking + Financial Analysis):**

1. **Financial Analysis plugin**: Pull company financials, run comps, build valuation range
2. **Investment Banking plugin**: Draft CIM using the valuation work as input
3. **Investment Banking plugin**: Build buyer list with financial capacity informed by market data
4. **Investment Banking plugin**: Draft process letters, track the deal through close

**Client Pitch Preparation (Investment Banking + Financial Analysis):**

1. **Financial Analysis plugin**: Build comps table and precedent transactions
2. **Investment Banking plugin**: Populate pitch deck template with comps and financials
3. **Investment Banking plugin**: Create strip profiles for potential targets
4. **Investment Banking plugin**: Build merger model for the recommended transaction

### Hooks Configuration

The plugin ships with an empty hooks configuration:

```json
{
  "hooks": {}
}
```

Hooks allow you to configure event-driven automation that triggers before or after specific actions. While no hooks are pre-configured, you can add them for firm-specific workflows such as:

- **Post-CIM generation**: Automatically save the CIM to a specific directory structure or notify a Slack channel
- **Pre-process-letter**: Check against a firm template library before drafting
- **Post-merger-model**: Run a validation script that checks for common formula errors

Hooks are configured in `hooks/hooks.json` and follow the standard Cowork plugin hooks format.

---

## Part VI: File Reference

### Complete Directory Tree

```
investment-banking/
├── .claude-plugin/
│   └── plugin.json                          # Plugin manifest (name, version, description)
├── .claude/
│   └── investment-banking.local.md.example  # User configuration template
├── commands/
│   ├── buyer-list.md                        # /buyer-list command definition
│   ├── cim.md                               # /cim command definition
│   ├── deal-tracker.md                      # /deal-tracker command definition
│   ├── merger-model.md                      # /merger-model command definition
│   ├── one-pager.md                         # /one-pager command definition
│   ├── process-letter.md                    # /process-letter command definition
│   └── teaser.md                            # /teaser command definition
├── hooks/
│   └── hooks.json                           # Hooks configuration (empty by default)
├── skills/
│   ├── buyer-list/
│   │   └── SKILL.md                         # Buyer universe building knowledge
│   ├── cim-builder/
│   │   └── SKILL.md                         # CIM structuring and drafting knowledge
│   ├── datapack-builder/
│   │   └── SKILL.md                         # Financial data pack building knowledge
│   ├── deal-tracker/
│   │   └── SKILL.md                         # Deal pipeline management knowledge
│   ├── merger-model/
│   │   └── SKILL.md                         # Accretion/dilution modeling knowledge
│   ├── pitch-deck/
│   │   ├── SKILL.md                         # Pitch deck population workflow
│   │   └── reference/
│   │       ├── calculation-standards.md     # Financial formula verification
│   │       ├── formatting-standards.md      # Text, bullet, table, chart standards
│   │       ├── slide-templates.md           # Content mapping for slide types
│   │       └── xml-reference.md             # PowerPoint XML patterns
│   ├── process-letter/
│   │   └── SKILL.md                         # Process correspondence knowledge
│   ├── strip-profile/
│   │   └── SKILL.md                         # Company strip profile knowledge
│   └── teaser/
│       └── SKILL.md                         # Anonymous teaser drafting knowledge
├── .mcp.json                                # MCP configuration (empty -- standalone plugin)
├── .gitignore                               # Git ignore rules
└── README.md                                # Plugin overview and usage summary
```

### File Inventory

| File | Type | Size | Purpose |
|------|------|------|---------|
| `plugin.json` | Config | Small | Plugin manifest: name "investment-banking", version "0.2.0", author "Anthropic" |
| `investment-banking.local.md.example` | Template | Medium | User configuration template with sections for personal info, coverage focus, active mandates, valuation defaults |
| `buyer-list.md` (command) | Command | Small | Defines `/buyer-list` slash command, loads buyer-list skill |
| `cim.md` (command) | Command | Small | Defines `/cim` slash command, loads cim-builder skill |
| `deal-tracker.md` (command) | Command | Small | Defines `/deal-tracker` slash command, loads deal-tracker skill |
| `merger-model.md` (command) | Command | Small | Defines `/merger-model` slash command, loads merger-model skill |
| `one-pager.md` (command) | Command | Large | Defines `/one-pager` slash command with detailed workflow for strip profile creation, template detection, and quality checklist |
| `process-letter.md` (command) | Command | Small | Defines `/process-letter` slash command, loads process-letter skill |
| `teaser.md` (command) | Command | Small | Defines `/teaser` slash command, loads teaser skill |
| `hooks.json` | Config | Small | Empty hooks configuration for event-driven automation |
| `SKILL.md` (buyer-list) | Skill | Large | Complete buyer universe building workflow with strategic/financial buyer identification, tiering, and contact mapping |
| `SKILL.md` (cim-builder) | Skill | Large | Full CIM structure (8 sections), drafting guidelines, output specifications |
| `SKILL.md` (datapack-builder) | Skill | Very Large | Comprehensive data pack building workflow with 8-tab structure, formatting rules, normalization patterns, industry adaptations, quality control |
| `SKILL.md` (deal-tracker) | Skill | Large | Multi-deal tracking with 17 milestones, action items, weekly review generation |
| `SKILL.md` (merger-model) | Skill | Large | Complete merger consequences analysis with purchase price, S&U, pro forma EPS, sensitivities, breakeven |
| `SKILL.md` (pitch-deck) | Skill | Very Large | 5-phase template population workflow with anti-patterns, validation loop, reference file integration |
| `SKILL.md` (process-letter) | Skill | Large | Three letter types (IOI, final bid, management meeting) with complete section outlines |
| `SKILL.md` (strip-profile) | Skill | Very Large | Detailed strip profile creation with positioning, font sizes, chart examples, code patterns |
| `SKILL.md` (teaser) | Skill | Medium | Teaser structure, anonymization checklist, output formats |
| `formatting-standards.md` | Reference | Large | Visual hierarchy, text formatting, table creation, chart handling, font consistency |
| `xml-reference.md` | Reference | Large | PowerPoint XML patterns: tables, arrows, text boxes, shapes, images, connectors |
| `calculation-standards.md` | Reference | Medium | CAGR, valuation multiples, market share, growth rate verification formulas |
| `slide-templates.md` | Reference | Large | Content mapping for market definition, TAM, competitive, financial, and transaction comparable slides |
| `.mcp.json` | Config | Small | Empty MCP server configuration (standalone plugin; optional data connectivity via financial-analysis companion) |
| `README.md` | Documentation | Medium | Plugin overview, feature list, command table, skill table, example workflows |

---

## Part VII: Troubleshooting & FAQ

### Diagnostic Steps

If a command or skill is not working as expected, follow these steps:

**Step 1: Verify plugin installation**
```
/help
```
All seven commands should appear. If they do not, reinstall the plugin.

**Step 2: Check for companion plugin (optional)**

If a command asks you for data you expected to be pulled automatically (live share prices, filing data, ownership), check whether the financial-analysis companion plugin is installed and its MCP servers are authenticated:
```
Are any MCP servers connected for financial data?
```
Claude will report which MCP connections are active. If none are connected, you can still use all commands by providing data manually.

**Step 3: Check user configuration**

If commands are not picking up your personal defaults (name, firm, coverage sectors), verify that `.claude/investment-banking.local.md` exists and is properly formatted:
```
Show me the current investment-banking plugin configuration
```

**Step 4: Validate source data**

If output quality is poor (generic content, missing data points, incorrect financials), the issue is usually input quality. The plugin is "quality in, quality out." Provide:
- Complete financial statements (3-5 years minimum for CIMs)
- Specific company details (not just "a tech company")
- Clear transaction parameters for merger models

### Frequently Asked Questions

**1. Do I need the financial-analysis plugin to use investment-banking commands?**

No. The investment-banking plugin is fully standalone -- every command and skill works with manually-provided data. Installing the financial-analysis companion plugin adds automatic data retrieval from 11 MCP servers (FactSet, PitchBook, Morningstar, S&P Global, and others), which saves time on data gathering. But all deal-execution intelligence, output structures, and quality checklists are available without it.

**2. Can I use this plugin for buy-side work, or is it only sell-side?**

The plugin supports both. The CIM builder, teaser, process letter, and buyer list are primarily sell-side tools. The merger model serves both sides (evaluate potential acquisitions for buy-side clients, show merger consequences in sell-side pitches). The deal tracker and datapack-builder are transaction-agnostic.

**3. How does the merger model handle different tax jurisdictions?**

By default, the model uses a single tax rate (the acquirer's marginal rate) for all adjustments. For cross-border transactions, tell Claude the tax rates for each jurisdiction, and it will apply jurisdiction-specific rates to synergies, interest deductions, and amortization.

**4. Can the CIM builder produce a CIM for a private company with limited financial disclosure?**

Yes. The CIM builder works with whatever data is available. If you only have 2 years of financials, the trend analysis will be shorter. If balance sheet data is unavailable, that section will be noted as "to be provided in data room." The key is to be transparent about data gaps rather than forcing Claude to fill them with assumptions.

**5. How does the teaser skill handle anonymization for niche sectors?**

For sectors with very few players at a given revenue level, the teaser skill recommends broadening the sector description, using revenue ranges instead of exact figures, generalizing geography to region level, and omitting employee counts or other distinctive metrics. It runs an anonymization checklist and flags potential identification risks.

**6. Can I populate a firm-branded pitch deck template, or does the plugin use its own format?**

The pitch-deck skill is specifically designed to populate your existing templates, not replace them with a generic format. Provide your .pptx template file, and Claude will analyze its structure, map your data to the template's sections, and populate it while respecting your firm's fonts, colors, and layout.

**7. What format should source data be in for the datapack-builder?**

The datapack-builder accepts data from multiple sources: uploaded documents (PDF, Word, Excel), web search for public filings, and MCP server data (if connected). The most common workflow is uploading a CIM (PDF) and supplementing with Excel files for detailed financials. Claude extracts and normalizes the data regardless of input format.

**8. How accurate are the merger model calculations?**

The merger model uses standard investment banking formulas: purchase price analysis, sources and uses, pro forma EPS with all relevant adjustments (foregone interest, new debt interest, intangible amortization, synergy phase-in). All calculations are transparent and auditable. However, the model's accuracy depends on the accuracy of inputs. Always verify key assumptions (share price, shares outstanding, tax rate) against current market data before using the output in client materials.

**9. Can the deal tracker integrate with my existing deal management system?**

The deal tracker produces Excel workbooks and Markdown summaries. If your firm uses a proprietary deal management platform, the tracker output can be used as the data source for manual entry or, if MCP servers are configured for your deal system, potentially automated. Out of the box, the tracker is a standalone productivity tool.

**10. How does the buyer-list skill assess "financial capacity" for strategic buyers?**

For public strategic buyers, financial capacity is assessed based on available cash, existing leverage, market capitalization (for stock consideration capacity), and recent financing activity. For PE-backed strategics, fund size and remaining dry powder are considered. The assessment is directional ("Strong", "Moderate", "Limited") rather than a precise dollar figure, and is meant to flag obviously mismatched buyers (a $200M EV company trying to acquire a $500M EV target).

**11. Can I use the process-letter skill for restructuring or financing transactions?**

The skill is optimized for M&A sell-side process letters (IOI instructions, final bid procedures, management meeting invitations). For restructuring, financing, or fairness opinion engagements, the letter structures differ materially. You can ask Claude to draft these letters directly -- it has general knowledge of these formats -- but the specialized skill workflow is M&A-focused.

**12. What happens if the pitch-deck validation loop finds issues it cannot fix?**

After 3 fix cycles, the pitch-deck skill stops iterating and delivers the file with an explicit disclaimer listing each unresolved issue, what was attempted, and a recommendation for manual intervention. Common issues that require manual PowerPoint resolution include: complex font rendering differences between LibreOffice and PowerPoint, gradient fills, and custom shape alignment.

**13. Can I run multiple commands in sequence for a complete deal workflow?**

Absolutely. A typical sell-side workflow might be:
1. `/buyer-list` to build the buyer universe
2. `/teaser` to create the blind teaser for initial outreach
3. `/cim` to draft the Confidential Information Memorandum
4. `/process-letter IOI` to draft IOI instructions
5. `/deal-tracker` to set up milestone tracking
6. `/process-letter management meeting` after IOIs are received
7. `/process-letter final bid` for the second round

Each command's output can reference or build upon previous outputs in the same conversation.

**14. How do I update the plugin to a newer version?**

In Cowork, plugin updates appear in Plugin Settings when available. In Claude Code CLI:
```bash
claude plugins update anthropics/financial-services-plugins investment-banking
```
Check the plugin changelog for any breaking changes to commands or skills between versions.

**15. Can I extend the plugin with custom skills for my firm's workflows?**

Yes. You can add custom skills by creating new directories under `skills/` with a `SKILL.md` file. For example, if your firm has a proprietary fairness opinion workflow, create `skills/fairness-opinion/SKILL.md` with the workflow, trigger conditions, and knowledge areas. The new skill will activate automatically based on its trigger conditions.

---

*This handbook covers version 0.2.0 of the investment-banking plugin in the Anthropic Financial Services Plugins pack. The plugin works standalone; for automatic data connectivity, install the financial-analysis companion plugin. For the latest updates, check the plugin's release notes in Plugin Settings or the repository changelog.*

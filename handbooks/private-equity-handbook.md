# Private Equity Handbook

**The Definitive Guide to the Claude Cowork Private Equity Plugin**

---

**Plugin Name:** private-equity
**Version:** 0.1.0
**Author:** Anthropic FSI
**Description:** Private equity deal sourcing and workflow tools: company discovery, CRM integration, and founder outreach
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

### What Is the Private Equity Plugin?

The Private Equity plugin transforms Claude into a dedicated operating tool for PE deal teams and portfolio operations. It covers the full investment lifecycle: sourcing proprietary deal flow, screening inbound CIMs and teasers, building due diligence checklists, preparing for management presentations and expert calls, analyzing unit economics and revenue quality, modeling IRR/MOIC sensitivity tables, drafting investment committee memos, structuring post-acquisition value creation plans, monitoring portfolio company performance against budget, and scanning the portfolio for the highest-leverage AI deployment opportunities.

This is not a generic financial assistant. It is a workflow tool purpose-built for the way private equity professionals actually work -- from the associate pulling together a screening memo at 11 PM to the managing partner reviewing a portfolio dashboard before a Monday LPAC meeting. Every command and skill reflects the frameworks, output formats, and analytical rigor that PE firms expect internally and from their advisors.

The plugin works immediately without any external data connections. Every command functions from text input: paste a CIM, describe a deal, upload a financial package. When you connect your tools -- CRM, data room, email, chat -- the plugin becomes substantially more powerful, pulling real deal data automatically rather than relying on you to describe it.

### Market Context

The PE industry is operating in a historically competitive environment. Record dry powder levels exceeding $2.5 trillion globally have intensified competition for quality assets, compressing the margin for error on entry pricing and value creation execution. At the same time, LPs are exerting sustained pressure on fee structures and demanding greater co-investment rights, while GP-led secondaries and continuation vehicles have emerged as mainstream liquidity alternatives alongside traditional exits. Against this backdrop, AI and automation are increasingly recognized as portfolio value creation levers -- not just back-office tools but drivers of measurable EBITDA improvement that show up in exit narratives.

### Business Problems Solved

**For Partners / Managing Directors:**

- **IC preparation that consumes senior bandwidth**: Assembling an investment committee memo from scattered diligence findings, financial models, and deal term sheets typically takes a principal or VP 15-20 hours per deal. The IC memo skill synthesizes all available inputs into a structured, board-ready memo with executive summary, financial analysis, returns scenarios, risk factors, and a clear recommendation -- reducing the assembly work from days to hours and freeing senior deal team members to focus on judgment calls rather than document formatting.
- **Portfolio oversight without a dedicated analytics team**: Most lower and middle market funds lack the headcount for a dedicated portfolio analytics function. Monthly financial packages from 8-12 portfolio companies arrive as a mix of Excel workbooks, PDFs, and board decks. The portfolio monitoring skill ingests these packages, extracts KPIs, flags variances to budget using a green/yellow/red system, checks covenant compliance, and produces board-ready summaries -- giving partners the visibility they need without hiring an analyst to maintain a dashboard.
- **Deal flow management at scale**: A typical middle market fund receives 500-1,000 inbound teasers and CIMs annually and needs to evaluate each one quickly against fund criteria. The deal screening skill processes a CIM or teaser in minutes, extracting financials, running a pass/fail framework against your investment criteria, and producing a one-page screening memo with a verdict, bull/bear case, and key questions for a first call. Partners can triage deal flow at 10x the speed without losing analytical rigor.
- **LP reporting on AI value creation**: LPs increasingly ask "what are you doing with AI across the portfolio?" The AI readiness skill produces a ranked, dollar-quantified action list across the entire portfolio -- Go/Wait gates per company, quick wins by EBITDA impact, and replay opportunities that hit multiple companies at once -- giving partners a data-driven answer rather than a vague narrative.

**For Principals / VPs:**

- **Deal screening bottleneck that delays first calls**: When the team receives 15 new teasers in a week, principals often batch-screen them on Friday afternoon, losing 3-5 days of potential first-mover advantage on attractive deals. The screening command processes each teaser against fund criteria in minutes and flags the ones worth a Monday morning call, preserving speed-to-market without sacrificing analytical discipline.
- **DD coordination that lives in email threads and spreadsheets**: Managing a due diligence process across financial, commercial, legal, operational, HR, IT, and ESG workstreams generates hundreds of discrete items, each with a status, owner, priority, and potential red flag. The DD checklist skill generates a comprehensive, sector-tailored tracker with status tracking, red flag escalation, and weekly summary output -- replacing the spreadsheet that inevitably falls out of date by Week 3.
- **Value creation plans that read like consulting decks**: Post-acquisition value creation planning is the difference between a 2.0x and a 3.5x return, but many plans are built in PowerPoint without a rigorous EBITDA bridge or accountability framework. The value creation plan skill structures a roadmap with revenue levers, margin expansion opportunities, M&A pipeline, a 100-day plan, and a KPI dashboard with owners and reporting cadences -- producing something the operating team can actually execute against, not just present.
- **Returns modeling that requires starting from scratch each time**: Every new deal requires building an IRR/MOIC model with entry multiple, leverage, growth assumptions, and exit scenarios. The returns analysis skill builds the entire sensitivity framework from deal inputs -- base case, bull/bear scenarios, 2-way sensitivity tables across entry/exit multiples and leverage -- in minutes rather than hours, with all the math checked.

**For Associates:**

- **Financial modeling under time pressure**: Associates building returns analyses from scratch for each deal spend 3-5 hours per model, with formula errors that senior team members catch during review. The returns analysis command produces IRR/MOIC calculations with sensitivity tables, scenario analysis, and returns attribution (growth vs. multiple vs. leverage) that are internally consistent and ready for IC review.
- **DD checklist creation that misses sector-specific items**: A generic due diligence template doesn't cover SOC2 compliance for a SaaS target, environmental remediation for an industrial platform, or payor mix analysis for a healthcare services company. The DD checklist skill automatically adds sector-specific items based on the target's industry, ensuring nothing falls through the cracks.
- **IC memo drafting that requires multiple revision cycles**: First-draft IC memos from associates typically require 2-3 rounds of revision from the principal or VP before they reach partner review. The IC memo skill produces a structured first draft with the standard sections (executive summary, company overview, industry, financials, thesis, deal terms, returns, risks, recommendation), getting the associate 70-80% of the way to a partner-ready document on the first pass.
- **CIM extraction and screening memo formatting**: Reading a 60-page CIM to extract the 15 data points that matter for a screening decision is the lowest-value use of associate time. The deal screening skill extracts deal facts, runs the pass/fail framework, and produces a one-page memo -- turning a 90-minute task into a 10-minute review.

**For Operating Partners:**

- **Portfolio monitoring without real-time data infrastructure**: Operating partners responsible for 6-10 portfolio companies need to spot problems early -- covenant pressure, margin compression, customer churn -- but they typically wait for monthly board packages. The portfolio monitoring skill ingests whatever data is available (Excel, PDF, even a pasted P&L), extracts the metrics that matter, and flags variances before the board meeting.
- **AI readiness assessment that goes beyond hype**: Every LP meeting includes a question about AI. Operating partners need a portfolio-wide view that is specific, dollar-quantified, and honest about where AI will create value and where it won't. The AI readiness skill produces exactly this: per-company Go/Wait gates, ranked opportunities by EBITDA impact, and replay playbooks that leverage one company's success across multiple portfolio companies.
- **Value creation execution tracking**: The gap between a value creation plan and actual execution is where most PE returns are lost. The value creation plan skill includes a KPI dashboard with owners, targets, and reporting frequencies -- providing the accountability framework that turns a plan into a measurable program.
- **DD meeting preparation for management presentations and expert calls**: Operating partners frequently participate in commercial and operational diligence meetings. The DD meeting prep skill generates targeted question lists with benchmarks and red flags to probe, organized by meeting type (management presentation, expert call, customer reference) -- ensuring every meeting produces actionable intelligence rather than surface-level confirmation.

### Prerequisites

The Private Equity plugin is an add-on that works within the Anthropic Financial Services Plugins pack. It is designed to complement the **financial-analysis** core plugin, which provides foundational financial calculation capabilities (DCF modeling, comparable company analysis, spreadsheet processing) that enhance the PE-specific skills. All PE commands and skills work standalone with manual data input; the financial-analysis plugin provides optional data connectivity and additional analytical depth.

Installing the financial-analysis plugin as a recommended companion is straightforward:

```bash
claude plugins add anthropics/financial-services-plugins financial-analysis
```

### Installation

**Cowork (recommended):** Open **Plugin Settings** in the Cowork desktop app, find **Private Equity** under the Financial Services Plugins pack, and click **Install**. The plugin activates immediately.

**Claude Code CLI (alternative):**

```bash
claude plugins add anthropics/financial-services-plugins private-equity
```

### Quick Start Walkthrough

**Step 1: Verify Installation**

Type `/help` in Claude and confirm that the private equity commands appear:

- `/portfolio`
- `/source`
- `/dd-checklist`
- `/unit-economics`
- `/value-creation`
- `/ic-memo`
- `/screen-deal`
- `/returns`
- `/ai-readiness`
- `/dd-prep`

**Step 2: Run Your First Command**

Let's start with the most common use case -- screening an inbound deal. Suppose Rachel, a VP at a lower middle market buyout fund, receives a CIM from a broker on Monday morning. She drops the PDF into the conversation and types:

```
/screen-deal
```

Claude reads the CIM, extracts the key deal facts (company, sector, financials, valuation, management continuity, customer concentration), and runs them against the fund's criteria. Within a few minutes, Rachel has a one-page screening memo:

```markdown
## Deal Screening: Apex Industrial Coatings

**Company:** Apex Industrial Coatings, Houston, TX
**Sector:** Specialty chemicals / industrial coatings
**Revenue:** $42M (LTM) | **EBITDA:** $8.2M (19.5% margin)
**Growth:** 12% CAGR over 3 years | **Ask:** $75-85M EV (9.1-10.4x)

### Criteria Check
| Criterion           | Target       | Actual        | Result |
|---------------------|-------------|---------------|--------|
| Revenue             | $20-100M    | $42M          | Pass   |
| EBITDA              | $5-25M      | $8.2M         | Pass   |
| EBITDA margin       | >15%        | 19.5%         | Pass   |
| Growth              | >5%         | 12% CAGR      | Pass   |
| Sector              | Industrials | Spec. chem.   | Pass   |
| Geography           | US          | Houston, TX   | Pass   |
| Valuation           | 7-10x       | 9.1-10.4x     | Watch  |
| Customer conc.      | <20% top 1  | 18% top 1     | Pass   |
| Mgmt continuity     | Rolling     | CEO rolling    | Pass   |

### Verdict: Further Diligence

**Bull case:**
- Defensible niche in aerospace-grade coatings with 95%+ requalification barrier
- Organic growth driven by reshoring tailwinds in US manufacturing
- Margin expansion opportunity through procurement consolidation

**Bear case:**
- Valuation at top of range — 10.4x leaves limited room for error
- Raw material exposure (titanium dioxide, epoxy resins) not hedged
- CFO retiring at close — need a replacement plan

**Key questions for first call:**
1. What % of revenue is sole-source vs. competitive bid?
2. Walk us through the raw material cost pass-through mechanism
3. What does the management team look like post-CFO departure?
```

Rachel forwards the screening memo to her partner with a note: "Worth a first call -- strong niche with reshoring tailwinds but watch the valuation." Total time from CIM receipt to partner communication: 8 minutes.

**Step 3: Connect Your Tools (Optional but Recommended)**

The plugin becomes more powerful with integrations. In priority order for PE workflows:

- **Gmail** -- Search for prior correspondence with target companies and founders during sourcing; draft outreach emails
- **CRM / Deal Pipeline** -- Check if a company has been previously screened or passed; surface existing relationships
- **Slack** -- Search for internal team discussions about targets; share screening memos
- **Data Room / SharePoint / Google Drive** -- Ingest financial packages, diligence documents, and board materials automatically

When you run a command that benefits from a connection you haven't set up, Claude will offer to help you connect it.

**Step 4: Explore the Full Toolkit**

After screening, the deal lifecycle continues:

```
/returns Apex Industrial Coatings -- entry at $80M EV, $8.2M EBITDA, 4.5x leverage
```

```
/dd-checklist Apex Industrial Coatings -- specialty chemicals platform acquisition
```

```
/dd-prep Apex Industrial Coatings -- management presentation, focus on commercial DD
```

Each command builds on context from prior commands in the same session, so Claude remembers what it already knows about Apex.

### Component Architecture

The Private Equity plugin has two types of components:

**1. Commands (User-Triggered Workflows)**

Commands are structured workflows you invoke with a slash. Each follows a defined process: collect context (deal parameters, financial data, company details), apply domain expertise (PE frameworks, industry benchmarks, analytical rigor), and produce a specific deliverable (screening memo, IC memo, returns model, DD checklist). The plugin provides ten commands.

**2. Skills (Background PE Expertise)**

Skills are deep knowledge packages that Claude loads when a command is invoked or when conversational context is relevant. Each skill contains the analytical frameworks, output templates, sector-specific knowledge, and edge case handling that PE professionals expect. The plugin provides ten skills, each serving as the engine for a corresponding command.

**How They Work Together**

When you run `/ic-memo Apex Industrial Coatings` after having previously run `/screen-deal`, `/returns`, and `/dd-checklist` in the same session:

1. Claude loads the `ic-memo` skill for its memo structure and analytical framework
2. Claude draws on the screening results, returns analysis, and DD findings already in the session
3. Claude synthesizes everything into a structured IC memo with executive summary, company overview, financials, investment thesis, deal terms, returns, risks, and recommendation
4. Claude flags any gaps -- "I don't have the QoE adjustments or legal DD findings; provide these for a complete memo"
5. You fill the gaps, and Claude produces a partner-ready IC document

Without prior commands in the session, the IC memo skill asks you for all the inputs directly. The workflow is identical -- prior commands just save time.

---

## Part II: Commands Reference

### Overview of Commands

The Private Equity plugin provides ten commands spanning the full PE deal lifecycle:

| Command | Primary Use Case | Typical Output |
|---------|-----------------|----------------|
| `/screen-deal` | Triage inbound CIMs and teasers | One-page screening memo with verdict |
| `/source` | Discover companies and draft outreach | Target shortlist with CRM check and email drafts |
| `/dd-checklist` | Generate due diligence tracker | Sector-tailored checklist with status tracking |
| `/dd-prep` | Prepare for diligence meetings | Question list, benchmarks, red flags |
| `/unit-economics` | Analyze revenue quality and cohorts | ARR bridge, LTV/CAC, cohort matrix, benchmarks |
| `/returns` | Model IRR/MOIC with sensitivities | Base case, scenarios, 2-way sensitivity tables |
| `/ic-memo` | Draft investment committee memo | Structured IC memo (9 sections) |
| `/value-creation` | Build post-acquisition plan | EBITDA bridge, 100-day plan, KPI dashboard |
| `/portfolio` | Review portfolio company performance | KPI table, variance flags, trend analysis |
| `/ai-readiness` | Scan portfolio for AI opportunities | Ranked action list, Go/Wait gates, replays |

---

### Command: `/screen-deal`

**Syntax:** `/screen-deal [path to CIM/teaser file]`

**Description:** Quickly evaluate an inbound deal against the fund's investment criteria. Extracts key deal metrics from a CIM, teaser, or verbal description, runs a pass/fail framework, and produces a one-page screening memo suitable for sharing with partners or running through an IC quick screen.

**What It Produces:**
- Deal fact extraction (company, sector, financials, valuation, management, risks)
- Criteria screening table with pass/fail for each dimension
- Verdict: Pass / Further Diligence / Hard Pass
- Bull case and bear case (2-3 bullets each)
- Key questions for a first call

**Required Inputs:**

One of:
- A CIM or teaser PDF dropped into the conversation
- A file path to the deal materials
- A verbal description of the opportunity

**Optional Inputs:**
- Fund investment criteria (if not previously provided; Claude remembers them for future deals once confirmed)
- Specific concerns to evaluate: "Focus on customer concentration" or "We're worried about regulatory risk"

**Business Scenario Walkthrough:**

**Scenario:** Marcus, an associate at a $500M buyout fund, arrives Monday morning to find 6 new teasers from brokers. His principal wants a screening summary by the 10 AM deal flow meeting.

**Step 1:** Marcus drops the first teaser into Claude:
```
/screen-deal
Our criteria: $30-150M revenue, $8-40M EBITDA, >15% margins,
industrials or business services, US/Canada, 7-10x EBITDA
```

**Step 2:** Claude extracts the deal facts from the teaser and runs the screen. For a company that misses on valuation:

```markdown
## Deal Screening: Summit Environmental Services

**Company:** Summit Environmental Services, Atlanta, GA
**Sector:** Environmental services / hazardous waste remediation
**Revenue:** $67M | **EBITDA:** $11.4M (17.0% margin) | **Growth:** 8% CAGR
**Ask:** $130-145M EV (11.4-12.7x EBITDA)

### Criteria Check
| Criterion           | Target       | Actual         | Result    |
|---------------------|-------------|----------------|-----------|
| Revenue             | $30-150M    | $67M           | Pass      |
| EBITDA              | $8-40M      | $11.4M         | Pass      |
| EBITDA margin       | >15%        | 17.0%          | Pass      |
| Growth              | >5%         | 8% CAGR        | Pass      |
| Sector              | Ind/BS      | Env. services  | Pass      |
| Geography           | US/Canada   | Atlanta, GA    | Pass      |
| Valuation           | 7-10x       | 11.4-12.7x     | **Fail**  |

### Verdict: Hard Pass

Attractive business, but the ask at 11.4-12.7x is materially above our
range. Environmental services multiples have expanded with PFAS tailwinds,
but at this price the returns don't work without heroic assumptions on
growth or multiple re-rating. Revisit if price expectations come down.
```

**Step 3:** Marcus processes all 6 teasers in 35 minutes. He walks into the deal flow meeting with a one-page summary: 2 Further Diligence, 1 Hard Pass (valuation), 2 Hard Pass (sector mismatch), 1 Hard Pass (EBITDA below threshold). His principal reviews the summaries and authorizes first calls on the 2 Further Diligence targets before lunch.

**Pro Tips:**
- **Save your fund criteria in the first session.** Claude remembers them for subsequent screenings, so you don't re-enter them each time.
- **Use for quick-turn broker responses.** When a broker asks if you're interested, running a 5-minute screen lets you respond the same day with specific questions rather than a vague "we'll take a look."
- **Flag the red flags explicitly.** If you know customer concentration is a concern for a particular deal, say so upfront -- Claude will dig deeper on that dimension.

---

### Command: `/source`

**Syntax:** `/source [sector or criteria, e.g. "industrial services in Texas $10-50M"]`

**Description:** Run the full proprietary sourcing pipeline: discover target companies matching your thesis, check your CRM and email for existing relationships, and draft personalized founder outreach emails.

**What It Produces:**
- Shortlist of 5-8 target companies with name, description, estimated size, location, founder/CEO, website, and thesis fit
- CRM status for each: New, Existing (with relationship context), or Previously Passed
- Personalized outreach email drafts for New targets

**Required Inputs:**
- Sector/industry focus
- Deal parameters: revenue range, EBITDA range, geography, ownership type

**Optional Inputs:**
- Firm introduction (for email drafting; asked once and remembered)
- Specific thesis: "founder-owned, fragmented market, potential for roll-up"
- Exclusions: "exclude PE-backed, exclude public"

**Business Scenario Walkthrough:**

**Scenario:** David, a principal at a growth equity fund, is building a thesis around veterinary services consolidation in the Midwest.

**Step 1:** David runs:
```
/source founder-owned veterinary services groups in the Midwest,
$15-60M revenue, multi-location preferred, looking for platform investments
```

**Step 2:** Claude researches and presents a shortlist:

```markdown
## Sourcing Results: Veterinary Services — Midwest

| # | Company | Location | Est. Revenue | Locations | Owner/CEO | Thesis Fit |
|---|---------|----------|-------------|-----------|-----------|------------|
| 1 | Heartland Veterinary Partners | Columbus, OH | ~$35M | 12 clinics | Dr. Sarah Chen (founder) | Strong — multi-site, growing organically |
| 2 | Great Plains Animal Care | Kansas City, MO | ~$22M | 8 clinics | Dr. James Whitfield (founder) | Strong — fragmented market, bolt-on ready |
| 3 | Prairie Veterinary Group | Minneapolis, MN | ~$18M | 6 clinics | Dr. Maria Gonzalez (founder) | Moderate — single metro, but strong unit economics |
| 4 | Lakeshore Vet Holdings | Milwaukee, WI | ~$45M | 15 clinics | PE-backed (Midwest Capital) | Excluded — PE-backed |
| 5 | Crossroads Animal Hospital Group | Indianapolis, IN | ~$28M | 9 clinics | Dr. Tom Richards (founder, age 62) | Strong — succession planning stage |

### CRM Check
- **Heartland Veterinary Partners**: Existing — your colleague Ana exchanged emails with Dr. Chen in Q2 2025 re: a different fund initiative. No formal pass on record.
- **Great Plains Animal Care**: New — no prior contact found.
- **Prairie Veterinary Group**: New — no prior contact found.
- **Crossroads Animal Hospital Group**: New — no prior contact found.
```

**Step 3:** Claude drafts outreach emails for the New targets, matching the tone David's firm uses:

```
Subject: Veterinary services growth in the Midwest

Dr. Whitfield,

I lead the healthcare services practice at [Fund Name] and have been
following the veterinary consolidation trend in the Midwest with interest.
Great Plains' growth from 3 to 8 clinics over the past five years caught
our attention — particularly the expansion into urgent care.

We partner with founder-operators who want to accelerate growth while
staying involved in the business. We're not looking for a quick flip —
our average hold period is 7 years.

Would you be open to a 20-minute call to share what we're seeing in the
space? No agenda beyond getting to know each other.

Best,
David
```

David reviews the drafts, adjusts the tone on one email, and sends all three before lunch.

---

### Command: `/dd-checklist`

**Syntax:** `/dd-checklist [company name]`

**Description:** Generate a comprehensive, sector-tailored due diligence checklist with status tracking across all major workstreams: financial, commercial, legal, operational, HR, IT/technology, and ESG.

**What It Produces:**
- Checklist organized by workstream with priority (P0/P1/P2) and status tracking
- Sector-specific additions (SaaS: ARR quality, SOC2; Healthcare: payor mix, regulatory; Industrial: environmental, safety)
- Red flag summary with severity, mitigants, and valuation impact
- Weekly status update template for the deal team

**Required Inputs:**
- Target company name and sector
- Deal type: platform acquisition, add-on, growth equity, recap, carve-out
- Key concerns (if any)

**Optional Inputs:**
- Timeline (LOI date, close target)
- Deal complexity level
- Existing data room contents (to identify gaps)

**Business Scenario Walkthrough:**

**Scenario:** After the first management meeting with Apex Industrial Coatings goes well, Rachel's fund signs an LOI. She tasks her associate with building the DD tracker.

```
/dd-checklist Apex Industrial Coatings -- specialty chemicals platform acquisition,
$80M EV, key concerns are raw material exposure and CFO succession
```

Claude generates a comprehensive tracker. Here is the financial workstream section:

```markdown
### Financial Due Diligence

| # | Item | Priority | Status | Owner | Notes |
|---|------|----------|--------|-------|-------|
| F1 | Quality of earnings — revenue adjustments | P0 | Not Started | | One-time aerospace contract in 2024 — confirm recurring vs. project |
| F2 | Quality of earnings — EBITDA adjustments | P0 | Not Started | | Owner comp, related party transactions, COVID-era PPP |
| F3 | Working capital normalization | P0 | Not Started | | Raw material inventory cycles — seasonal? |
| F4 | Debt and debt-like items | P0 | Not Started | | Confirm capital lease treatment, any environmental remediation reserves |
| F5 | Tax structure and exposure | P1 | Not Started | | C-corp vs. S-corp; state nexus in 12 states |
| F6 | Capex split — maintenance vs. growth | P1 | Not Started | | Coating line installed 2022 — confirm useful life |
| F7 | Audit history and accounting policies | P1 | Not Started | | Reviewed financials only — no audit. Rev rec policy for long-cycle orders |
| F8 | Pro forma adjustments | P1 | Not Started | | Run-rate for new aerospace contract; CFO replacement cost |
| F9 | Raw material cost history | P0 | Not Started | | **Key concern:** TiO2 and epoxy resin price volatility, pass-through lag |

### Sector-Specific: Specialty Chemicals
| # | Item | Priority | Status | Owner | Notes |
|---|------|----------|--------|-------|-------|
| SC1 | Environmental compliance history | P0 | Not Started | | EPA permits, RCRA compliance, any remediation history |
| SC2 | Product liability and warranty claims | P1 | Not Started | | Aerospace-grade coatings — failure liability exposure |
| SC3 | Raw material supplier concentration | P0 | Not Started | | How many TiO2 suppliers? Any sole-source? |
| SC4 | Customer requalification requirements | P1 | Not Started | | Timeline and cost for competitors to qualify |
| SC5 | Formulation IP and trade secrets | P1 | Not Started | | Patents vs. know-how; key person risk on formulation chemists |
```

---

### Command: `/unit-economics`

**Syntax:** `/unit-economics [company name or path to data]`

**Description:** Analyze unit economics for PE targets -- ARR cohorts, LTV/CAC, net dollar retention, payback periods, revenue quality scoring, and margin waterfall. Essential for software, SaaS, recurring revenue, and subscription businesses.

**What It Produces:**
- ARR bridge (Beginning ARR through New, Expansion, Contraction, Churn to Ending ARR)
- Cohort analysis matrix (absolute dollars and indexed)
- Customer economics: CAC, LTV, LTV:CAC ratio, payback period
- Retention metrics: gross retention, net retention (NDR), logo churn, dollar churn
- Benchmarking against best-in-class, good, and concerning thresholds
- Revenue quality score (1-5 across six factors)

**Required Inputs:**
- Company name and business model type
- Customer-level or cohort-level data (preferred) or aggregate metrics

**Business Scenario Walkthrough:**

**Scenario:** Tyler, an associate, is evaluating a vertical SaaS company (FacilityIQ -- facility management software for commercial real estate) and needs to assess revenue quality before the IC meeting.

```
/unit-economics FacilityIQ -- B2B SaaS, $18M ARR, facility management for commercial RE
```

Tyler uploads the customer-level ARR data. Claude produces:

```markdown
## Unit Economics: FacilityIQ

### ARR Bridge (LTM)
| Component | Amount | % of Beginning ARR |
|-----------|--------|-------------------|
| Beginning ARR | $14.2M | 100% |
| + New customers | $3.8M | 26.8% |
| + Expansion | $2.1M | 14.8% |
| - Contraction | ($0.6M) | (4.2%) |
| - Churn | ($1.5M) | (10.6%) |
| **Ending ARR** | **$18.0M** | **126.8%** |

### Retention Metrics
| Metric | FacilityIQ | Best-in-Class | Good | Concerning |
|--------|-----------|---------------|------|------------|
| Gross retention | 89.4% | >95% | >90% | <85% |
| Net retention (NDR) | 110.6% | >120% | >110% | <100% |
| Logo churn | 14.2% | <5% | <10% | >15% |
| CAC payback | 19 months | <12mo | <18mo | >24mo |
| LTV:CAC | 3.8x | >5x | >3x | <2x |

### Cohort Analysis (Indexed: Year 0 = 100%)
| Cohort | Year 0 | Year 1 | Year 2 | Year 3 |
|--------|--------|--------|--------|--------|
| 2021 | 100% | 94% | 102% | 98% |
| 2022 | 100% | 91% | 99% | |
| 2023 | 100% | 88% | | |
| 2024 | 100% | | | |

### Revenue Quality Score
| Factor | Score (1-5) | Notes |
|--------|------------|-------|
| Recurring % | 4 | 92% recurring; 8% professional services |
| Net retention | 3 | 110.6% — good but not best-in-class |
| Customer concentration | 4 | Top 10 = 28% of ARR — reasonable |
| Cohort stability | 2 | **2023 cohort showing faster early churn (88% Y1 vs. 94% for 2021)** |
| Growth durability | 4 | 27% ARR growth, healthy new logo velocity |
| Margin profile | 3 | 72% gross margin — below SaaS median of 78% due to onboarding costs |
| **Overall** | **3.3** | **Solid but watch the cohort deterioration and logo churn** |

### Red Flags
1. **Cohort degradation**: 2023 cohort retaining at 88% in Year 1 vs. 94% for 2021.
   Hypothesis: rapid growth in 2023 brought in less-qualified customers. Dig into which
   customer segments are churning — SMB vs. enterprise.
2. **Logo churn at 14.2%**: Dangerously close to the 15% concerning threshold. The dollar
   churn is masked by expansion in surviving accounts. If expansion slows, NDR drops fast.
3. **Gross margin below SaaS benchmarks**: 72% suggests heavy onboarding/implementation costs.
   Ask whether this normalizes as the company scales or if it's structural.
```

Tyler includes the cohort analysis as a key exhibit in his IC memo and flags the logo churn concern as a diligence priority.

---

### Command: `/returns`

**Syntax:** `/returns [company or deal parameters]`

**Description:** Build IRR/MOIC sensitivity tables for PE deal evaluation. Models returns across entry multiple, leverage, exit multiple, growth, and hold period scenarios.

**What It Produces:**
- Base case returns calculation with full waterfall
- Returns attribution: growth vs. multiple expansion vs. leverage (debt paydown)
- 2-way sensitivity matrices (Entry vs. Exit multiple, Growth vs. Exit multiple, Leverage vs. Exit multiple, Hold Period vs. Exit multiple)
- Three-scenario analysis (Bull / Base / Bear)
- Sources and uses table

**Required Inputs:**
- Entry EBITDA (LTM or NTM)
- Entry multiple or enterprise value
- Leverage assumptions (senior debt x EBITDA, rate)
- Growth assumptions (revenue CAGR, margin trajectory)
- Hold period and exit multiple assumptions

**Business Scenario Walkthrough:**

**Scenario:** Rachel wants to model the returns on Apex Industrial Coatings before the IC meeting.

```
/returns Apex Industrial Coatings
Entry EBITDA: $8.2M, Entry EV: $80M (9.8x), Senior debt: 4.5x at SOFR+450,
revenue growth 8% CAGR, EBITDA margin expanding from 19.5% to 22% over 5 years,
exit at 9.0x, 5-year hold, $2.5M transaction fees
```

Claude produces:

```markdown
## Returns Analysis: Apex Industrial Coatings

### Sources & Uses
| Sources | Amount | | Uses | Amount |
|---------|--------|---|------|--------|
| Senior Debt (4.5x) | $36.9M | | Enterprise Value | $80.0M |
| Equity | $45.6M | | Transaction Fees | $2.5M |
| **Total** | **$82.5M** | | **Total** | **$82.5M** |

### Base Case Returns
| Metric | Value |
|--------|-------|
| Entry EV | $80.0M |
| Entry EBITDA | $8.2M |
| Entry Multiple | 9.8x |
| Equity Invested | $45.6M |
| Exit Revenue (Year 5) | $61.7M |
| Exit EBITDA (Year 5) | $13.6M |
| Exit EV (9.0x) | $122.1M |
| Net Debt at Exit | $22.4M |
| Exit Equity Value | $99.7M |
| **MOIC** | **2.19x** |
| **Gross IRR** | **16.9%** |

### Returns Attribution
| Driver | Contribution | % of Total Return |
|--------|-------------|-------------------|
| EBITDA growth | $48.6M | 89.9% |
| Multiple contraction | ($6.6M) | (12.2%) |
| Debt paydown | $14.5M | 26.8% |
| Fee/expense drag | ($2.5M) | (4.6%) |
| **Total Value Created** | **$54.1M** | **100%** |

### Scenario Analysis
| | Bull | Base | Bear |
|---|------|------|------|
| Revenue CAGR | 12% | 8% | 4% |
| Exit EBITDA margin | 24% | 22% | 19% |
| Exit multiple | 10.0x | 9.0x | 7.5x |
| Exit EBITDA | $16.4M | $13.6M | $10.5M |
| **MOIC** | **3.12x** | **2.19x** | **1.38x** |
| **Gross IRR** | **25.5%** | **16.9%** | **6.7%** |

### Sensitivity: Entry Multiple vs. Exit Multiple (IRR / MOIC)
|  | Exit 7.5x | Exit 8.0x | Exit 9.0x | Exit 10.0x | Exit 11.0x |
|---|-----------|-----------|-----------|------------|------------|
| Entry 8.0x | 15.2% / 2.04x | 17.4% / 2.24x | 21.4% / 2.62x | 24.9% / 3.00x | 28.0% / 3.38x |
| Entry 9.0x | 11.8% / 1.74x | 14.0% / 1.93x | 18.0% / 2.30x | 21.5% / 2.66x | 24.6% / 3.02x |
| **Entry 9.8x** | **9.4% / 1.55x** | **12.4% / 1.74x** | **16.9% / 2.19x** | **20.3% / 2.52x** | **23.2% / 2.84x** |
| Entry 11.0x | 6.2% / 1.33x | 8.4% / 1.48x | 12.4% / 1.78x | 15.9% / 2.08x | 19.1% / 2.38x |

### Key Takeaways
1. Base case delivers 2.2x / 17% IRR — meets fund return targets but without margin of safety
2. Returns are primarily driven by EBITDA growth (90%) — multiple contraction at 9.8x entry to 9.0x exit is a drag
3. Bear case at 1.4x is uncomfortable — negotiate entry price to 9.0x for better downside protection
4. Debt paydown contributes meaningfully (27%) — strong free cash flow conversion supports this
```

---

### Command: `/ic-memo`

**Syntax:** `/ic-memo [company name]`

**Description:** Draft a structured investment committee memo synthesizing due diligence findings, financial analysis, and deal terms into a professional IC-ready document.

**What It Produces:**

A multi-section IC memo following standard PE format:
- I. Executive Summary (1 page)
- II. Company Overview (1-2 pages)
- III. Industry & Market (1 page)
- IV. Financial Analysis (2-3 pages)
- V. Investment Thesis (1 page)
- VI. Deal Terms & Structure (1 page)
- VII. Returns Analysis (1 page)
- VIII. Risk Factors (1 page)
- IX. Recommendation

**Required Inputs:**
- Company overview and business description
- Historical financials (3-5 years)
- Deal terms (price, structure, financing)
- Due diligence findings
- Returns analysis
- Management assessment

**Business Scenario Walkthrough:**

**Scenario:** Rachel's team has completed due diligence on Apex Industrial Coatings and needs to prepare the IC memo for Thursday's meeting. Prior commands in the session have already produced screening results, returns analysis, and a DD checklist with findings.

```
/ic-memo Apex Industrial Coatings
```

Claude synthesizes everything from the session and produces the IC memo. Here is the Executive Summary section:

```markdown
## I. Executive Summary

We recommend proceeding with the acquisition of Apex Industrial Coatings
("Apex" or "the Company") at an enterprise value of $80.0M (9.8x LTM
EBITDA), representing a $45.6M equity check.

**Company:** Apex is a Houston-based specialty coatings manufacturer
serving aerospace, defense, and industrial end markets. The Company
generates $42M in revenue and $8.2M in EBITDA (19.5% margin), growing
at a 12% CAGR over the past three years. Apex holds sole-source positions
on 14 aerospace coating specifications with 95%+ customer requalification
barriers.

**Investment thesis:**
1. Defensible niche with high switching costs — aerospace requalification
   takes 18-24 months and $200-500K per specification
2. Organic growth driven by US manufacturing reshoring and defense spending
   tailwinds — new capacity coming online Q3 provides 40% throughput increase
3. Margin expansion through procurement consolidation (3-4 TiO2 suppliers
   to 1 strategic partner) and overhead reduction post-close
4. M&A opportunity — 3 identified bolt-on targets in adjacent coating
   chemistries at 5-7x EBITDA

**Headline returns:** 2.2x MOIC / 16.9% gross IRR (base case); 3.1x /
25.5% (bull case); 1.4x / 6.7% (bear case)

**Top 3 risks and mitigants:**
1. *Raw material volatility* — TiO2 represents 22% of COGS with 90-day
   pass-through lag. Mitigant: renegotiate to 30-day pass-through
   post-close; strategic sourcing agreement with single supplier.
2. *CFO succession* — CFO retiring at close. Mitigant: Retained for 6-month
   transition; have identified 2 candidates via operating partner network.
3. *Valuation at top of range* — 9.8x is above our target. Mitigant: Sole-source
   positioning and requalification barriers justify premium vs. commodity
   chemicals; returns work at base case with 0.8x multiple contraction.

**Recommendation:** Proceed. The combination of defensible market position,
organic growth catalysts, and identified M&A targets supports a base case
return above our 15% IRR hurdle, with meaningful upside from the buy-and-build
strategy.
```

---

### Command: `/value-creation`

**Syntax:** `/value-creation [company name]`

**Description:** Structure a post-acquisition value creation plan with revenue levers, margin expansion opportunities, M&A pipeline, EBITDA bridge, 100-day priorities, and KPI dashboard.

**What It Produces:**
- EBITDA bridge: current to target over 5-year hold period
- Revenue growth levers with dollar impact, timeline, confidence
- Margin expansion levers (pricing, COGS, OpEx, technology)
- Strategic/multiple expansion levers (add-ons, recurring revenue shift)
- 100-day plan (Days 1-30, 31-60, 61-100)
- KPI dashboard with owners and reporting frequency

**Required Inputs:**
- Current revenue, EBITDA, margins
- Management team assessment
- Quick wins identified during diligence

**Business Scenario Walkthrough:**

**Scenario:** After IC approves the Apex deal, operating partner Kate needs a post-close value creation plan for the first board meeting.

```
/value-creation Apex Industrial Coatings -- $42M revenue, $8.2M EBITDA,
19.5% margin, strong formulation team but weak sales organization,
3 bolt-on targets identified
```

Claude produces the EBITDA bridge:

```markdown
### EBITDA Bridge: Year 0 to Year 5

| Lever | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 | Total |
|-------|--------|--------|--------|--------|--------|-------|
| **Base EBITDA** | $8.2M | | | | | |
| Organic revenue growth (8% CAGR) | $0.6M | $0.7M | $0.8M | $0.8M | $0.9M | $3.8M |
| Pricing (2% annual) | $0.3M | $0.3M | $0.4M | $0.4M | $0.4M | $1.8M |
| Bolt-on M&A (2 acquisitions) | — | $1.2M | $0.4M | $1.5M | $0.5M | $3.6M |
| Procurement savings (TiO2) | $0.5M | $0.2M | — | — | — | $0.7M |
| OpEx optimization | $0.3M | $0.2M | $0.1M | — | — | $0.6M |
| Sales force investment | ($0.4M) | $0.1M | $0.5M | $0.6M | $0.7M | $1.5M |
| **Pro Forma EBITDA** | **$9.5M** | **$12.2M** | **$14.4M** | **$17.7M** | **$20.2M** | |
| **Margin** | **20.8%** | **22.1%** | **22.8%** | **23.5%** | **24.1%** | |

### 100-Day Plan

**Days 1-30: Stabilize & Assess**
- Sign CEO and key formulation chemist employment agreements with retention packages
- Implement weekly flash reporting (revenue, backlog, cash) — currently quarterly only
- Quick win: renegotiate TiO2 supply to single strategic partner — est. $500K annual savings
- Assess sales team capabilities — current team is order-takers, not hunters
- Launch CFO search through operating partner network

**Days 31-60: Plan & Initiate**
- Hire VP Sales with industrial coatings or specialty chemicals background
- Begin bolt-on M&A outreach — 3 identified targets (corrosion, thermal, marine coatings)
- Implement ERP upgrade (current system is 15 years old) — 6-month project
- Customer communication: personal calls to top 20 accounts (82% of revenue)
- Establish board meeting cadence: monthly operating review, quarterly board

**Days 61-100: Execute & Measure**
- First results from TiO2 procurement savings showing in COGS
- VP Sales onboarded — building pipeline of non-aerospace opportunities
- LOI submitted on first bolt-on target
- Weekly flash reporting operational — first board meeting with consistent KPIs
- Adjusted plan based on first 90 days of actual performance
```

---

### Command: `/portfolio`

**Syntax:** `/portfolio [company name or path to financial package]`

**Description:** Analyze a portfolio company's performance against plan -- KPIs, variances, and red flags.

**What It Produces:**
- One-paragraph executive summary
- KPI table: actual vs. budget vs. prior period
- Green/yellow/red flags with context
- Covenant compliance status
- Questions for management
- Trend analysis (if multiple periods provided)

**Required Inputs:**
- Portfolio company financial package (Excel, PDF, or CSV)
- Budget/plan for comparison (or Claude asks for it)

**Business Scenario Walkthrough:**

**Scenario:** Managing Director Sarah reviews March financials for MedTech Dynamics, a healthcare IT portfolio company acquired 18 months ago.

```
/portfolio MedTech Dynamics
[uploads March financial package Excel file]
```

```markdown
## Portfolio Review: MedTech Dynamics — March 2026

**Executive Summary:** MedTech Dynamics is tracking 7% behind plan on revenue
and 12% behind on EBITDA through March. The miss is concentrated in the
enterprise segment where two large implementations slipped from Q1 to Q2.
SMB revenue is on plan. Cash position is adequate but leverage has crept to
4.8x vs. 4.5x covenant — watch closely.

### KPI Dashboard
| Metric | Mar Actual | Mar Budget | Variance | YTD Actual | YTD Budget | Variance | Status |
|--------|-----------|-----------|----------|-----------|-----------|----------|--------|
| Revenue | $2.8M | $3.1M | (9.7%) | $8.1M | $8.7M | (6.9%) | Yellow |
| EBITDA | $0.5M | $0.6M | (16.7%) | $1.4M | $1.6M | (12.5%) | Red |
| EBITDA Margin | 17.9% | 19.4% | (1.5pp) | 17.3% | 18.4% | (1.1pp) | Yellow |
| Cash Balance | $3.2M | $3.8M | (15.8%) | | | | Yellow |
| Net Debt / EBITDA | 4.8x | 4.3x | +0.5x | | | | Red |
| New Logos | 4 | 6 | (33%) | 11 | 18 | (39%) | Red |
| Net Retention | 108% | 112% | (4pp) | | | | Yellow |

### Red Flags
1. **Leverage at 4.8x vs. 4.5x covenant** — Only 0.3x of headroom. If Q2
   implementations slip again, covenant breach is likely by June. Recommend
   proactive lender communication.
2. **New logo velocity 39% behind YTD** — Sales pipeline looks thin. The VP
   Sales hired in January has not ramped as expected. Assess fit.

### Questions for Management
1. What is the status of the two slipped enterprise implementations? Confirmed Q2 or at risk of further delay?
2. What is the current sales pipeline by stage? Is there enough coverage to catch up in Q2?
3. Have you spoken with the lending group about the leverage trajectory?
```

---

### Command: `/returns`

Covered above in the detailed walkthrough.

---

### Command: `/ai-readiness`

**Syntax:** `/ai-readiness [path to quarterly materials folder, or company names]`

**Description:** Scan the portfolio for the highest-leverage AI deployment opportunities. Produces per-company Go/Wait gates, a ranked action list by EBITDA impact, and replay playbooks that hit multiple companies at once.

**What It Produces:**
- Per-company Go/Wait gate assessment (data, owner, 30-day pilot feasibility)
- Ranked opportunity table across the portfolio (dollar impact, speed to value, probability)
- Replay playbooks: one implementation, multiple deployments
- Aggregate EBITDA contribution (Year 1 quick wins vs. Years 2-3 scale)
- "What we're NOT doing" list with reasoning

**Required Inputs:**
- Portfolio company names and quarterly materials (or describe each company)
- Hold period remaining per company

**Business Scenario Walkthrough:**

**Scenario:** Operating partner Kate is preparing for the annual LP meeting and needs a portfolio-wide AI readiness view.

```
/ai-readiness
Companies: Apex Industrial Coatings, MedTech Dynamics, FacilityIQ,
Great Plains Logistics, Summit Staffing Group
[uploads quarterly packages for each]
```

```markdown
## Portfolio AI Readiness Scan — Fund III

### Go / Wait by Company
| Company | Gate: Data? | Gate: Owner? | Gate: 30-Day Pilot? | Verdict |
|---------|------------|-------------|---------------------|---------|
| MedTech Dynamics | Yes — clean CRM + ticket data | Yes — CTO championing | Yes — support ticket triage | **Go** |
| Summit Staffing | Yes — candidate database | Yes — COO driving | Yes — resume screening | **Go** |
| Apex Industrial | Partial — ERP data messy | No — no tech leader | No — needs data cleanup first | **Wait** — hire IT manager first |
| FacilityIQ | Yes — SaaS product data | Yes — VP Product | Conditional — need to scope | **Go** (conditional) |
| Great Plains Logistics | No — paper-based dispatch | No | No | **Wait** — digitize dispatch first |

### Top 5 Opportunities Across the Portfolio
| Rank | Company | Opportunity | Est. EBITDA Impact | Months to Value | First Step |
|------|---------|------------|-------------------|-----------------|------------|
| 1 | Summit Staffing | AI resume screening + matching | $380K/yr | 2 months | Buy off-shelf tool, pilot with 1 recruiter team |
| 2 | MedTech Dynamics | Support ticket triage + first response | $290K/yr | 3 months | Deploy Claude for Business on support queue |
| 3 | MedTech Dynamics | SOW/proposal first drafts | $210K/yr | 2 months | Template-based generation from RFP inputs |
| 4 | FacilityIQ | AI-assisted onboarding for new customers | $180K/yr | 4 months | Reduce implementation time from 6 to 4 weeks |
| 5 | Summit Staffing | Automated candidate outreach personalization | $150K/yr | 3 months | Integrate with ATS for personalized messaging |

### Replay Opportunity
**Play:** AI-powered first-response automation
- **Lead company:** MedTech Dynamics (support ticket triage)
- **Follower:** Summit Staffing (candidate inquiry responses)
- **Logic:** Same pattern — inbound message classification + templated first response. One implementation approach, two deployments.
- **Combined EBITDA impact:** $440K/yr

### Aggregate Portfolio AI Opportunity
| Timeframe | EBITDA Contribution |
|-----------|-------------------|
| Year 1 (quick wins) | $820K |
| Years 2-3 (scale) | $1.8M |
| **Total (3-year)** | **$2.6M** |
```

---

### Command: `/dd-prep`

**Syntax:** `/dd-prep [company name] [meeting type]`

**Description:** Prepare for due diligence meetings -- management presentations, expert network calls, customer reference calls, and advisor sessions. Generates targeted question lists with benchmarks and red flags to probe.

**What It Produces:**
- Meeting objectives (top 3 things to learn)
- Prioritized question list grouped by topic (must-asks starred)
- Relevant benchmarks to reference
- Red flags to probe based on known information
- Follow-up items to request after the meeting

**Required Inputs:**
- Company name
- Meeting type: management presentation, expert call, customer reference, advisor check-in, site visit

**Optional Inputs:**
- Attendees and their roles
- Topic focus (financial, commercial, operational, tech)
- Known concerns to dig into
- Prior meeting context

**Business Scenario Walkthrough:**

**Scenario:** Before the management presentation at Apex, Rachel preps her team.

```
/dd-prep Apex Industrial Coatings -- management presentation, full business
overview, concerned about raw material exposure and CFO succession
```

```markdown
## Meeting Prep: Apex Industrial Coatings — Management Presentation

### Objectives
1. Understand the depth and durability of the sole-source moat (requalification barriers)
2. Assess management team depth beyond the CEO — particularly CFO succession risk
3. Quantify raw material exposure and evaluate pass-through mechanisms

### Question List (15 questions, must-asks starred)

**Business & Competitive Positioning**
1. * Walk us through how a new customer qualifies your coatings — timeline, cost, failure rate
2. * How many of your aerospace specs have a qualified second source? What would it take for a competitor to qualify?
3. What's your win rate on new specifications vs. incumbents?
4. How do customers evaluate you vs. Hentzen, PPG, or Sherwin-Williams aerospace?

**Revenue & Growth**
5. * What % of revenue is sole-source vs. competitive bid? How has that mix trended?
6. Walk us through the order backlog and how visibility compares to 2-3 years ago
7. What does the new capacity line (Q3 2026) unlock? What's the ramp timeline to full utilization?
8. Where do you see growth beyond aerospace — defense, space, industrial?

**Financial / Operations**
9. * Walk us through the raw material cost pass-through mechanism. What's the lag? Have you ever been unable to pass through a price increase?
10. * The new CFO — what does the ideal candidate look like, and what is the transition plan?
11. What's your capex outlook for the next 3 years? Any deferred maintenance?
12. Walk us through working capital seasonality — when does cash tighten?

**Team & Organization**
13. * Who are the key people besides you (CEO)? What happens if Dr. [formulation chemist] leaves?
14. What roles are hardest to fill? How's retention been?
15. What keeps you up at night?

### Benchmarks to Reference
- Specialty chemicals M&A multiples: 8-12x EBITDA (Kroll Q4 2025)
- Aerospace coatings market growth: 6-8% CAGR (Frost & Sullivan)
- TiO2 price index: +14% YoY (ICIS)
- PPG Aerospace margins: 22-24% (public filings)

### Red Flags to Probe
- **Raw material lag**: If TiO2 spiked 30% in a quarter, what happens to margins before pass-through catches up?
- **Key person risk on formulation chemists**: Are formulations documented, or do they exist in someone's head?
- **Customer concentration**: Top customer is 18% of revenue — what's the contract structure? Auto-renew?
- **Environmental**: Any EPA compliance issues, remediation reserves, or pending inspections?

### After the Meeting
- Request: Customer contract summary (top 20 accounts — term, auto-renew, pricing mechanism)
- Request: Raw material cost history by quarter for past 3 years
- Request: Org chart with tenure for all director-and-above roles
- Request: Environmental compliance history and current permits
```

---

## Part III: Skills Deep Dive

Skills are the knowledge engines behind each command. They contain the analytical frameworks, output templates, sector-specific expertise, and workflow logic that Claude applies when a command is invoked or when conversational context is relevant. Each skill activates automatically -- you don't need to name the skill explicitly.

The Private Equity plugin includes ten skills:

| Skill | Command Engine For | Trigger Topics |
|-------|-------------------|---------------|
| `deal-screening` | `/screen-deal` | Screen this deal, review this CIM, should we look at this, triage this teaser |
| `deal-sourcing` | `/source` | Find companies, source deals, draft founder email, outreach to founder |
| `dd-checklist` | `/dd-checklist` | DD checklist, due diligence tracker, diligence request list, data room review |
| `dd-meeting-prep` | `/dd-prep` | Prep for management meeting, diligence call prep, expert call questions |
| `unit-economics` | `/unit-economics` | Unit economics, cohort analysis, ARR analysis, LTV/CAC, net retention |
| `returns-analysis` | `/returns` | Returns analysis, IRR sensitivity, MOIC table, model the returns |
| `ic-memo` | `/ic-memo` | Write IC memo, investment committee memo, deal write-up |
| `value-creation-plan` | `/value-creation` | Value creation plan, 100-day plan, EBITDA bridge, post-close plan |
| `portfolio-monitoring` | `/portfolio` | Review portfolio company, monthly financials, covenant check |
| `ai-readiness` | `/ai-readiness` | AI readiness, AI opportunity scan, where should we deploy AI |

---

### Skill: `deal-screening`

**Name:** deal-screening

**Trigger Description:**
> "Quickly screen inbound deal flow -- CIMs, teasers, and broker materials -- against the fund's investment criteria. Extracts key deal metrics, runs a pass/fail framework, and outputs a one-page screening memo."

**What It Provides:**

The deal screening skill enforces a four-step analytical discipline:

**Step 1 -- Extract Deal Facts:** Pull company name, location, sector, description, financials (revenue, EBITDA, margins, growth), deal type, valuation, seller motivation, management continuity, customer concentration, and key risks from whatever materials are available.

**Step 2 -- Screen Against Criteria:** Apply the fund's investment criteria in a structured pass/fail table. Criteria typically include revenue range, EBITDA range, margin threshold, growth profile, sector fit, geography, deal size, valuation multiple, customer concentration, and management continuity.

**Step 3 -- Quick Assessment:** Produce a three-part verdict: Pass/Further Diligence/Hard Pass, with bull case (2-3 bullets), bear case (2-3 bullets), and key questions for a first call.

**Step 4 -- Output:** One-page screening memo suitable for partner review or IC quick screen.

**Core Knowledge Areas:**

1. **CIM and Teaser Parsing**: How to extract the relevant data points from broker marketing materials, which are designed to present the company favorably. The skill reads past the spin to find the actual numbers.
2. **Investment Criteria Frameworks**: Standard PE fund criteria and how to apply them. Understands that criteria are guidelines, not hard walls -- a company at 10.5x when the target is 7-10x is different from a company at 15x.
3. **Red Flag Detection**: Patterns that indicate potential problems -- customer concentration above 25%, declining margins masked by one-time adjustments, "adjusted EBITDA" that bears no resemblance to actual cash flow, seller motivation that suggests the business is deteriorating.
4. **Sector-Specific Context**: Knows that 6x EBITDA is cheap for software but expensive for a distributor. Applies appropriate valuation context by sector.

**Realistic Scenario -- Leah, Associate, Lower Middle Market Fund:**

Leah receives a teaser for a company described as a "tech-enabled staffing platform." The teaser shows $28M revenue, $4.8M "adjusted EBITDA," and 22% growth.

**Leah runs:** `/screen-deal` and pastes the teaser text.

**Claude returns:**

```markdown
## Deal Screening: TalentBridge Staffing Solutions

**Company:** TalentBridge Staffing Solutions, Denver, CO
**Sector:** Tech-enabled staffing / light industrial and healthcare
**Revenue:** $28M | **Adj. EBITDA:** $4.8M (17.1% margin) | **Growth:** 22% YoY
**Ask:** Not stated — broker says "high single-digit multiple"

### Criteria Check
| Criterion | Target | Actual | Result |
|-----------|--------|--------|--------|
| Revenue | $20-100M | $28M | Pass |
| EBITDA | $5-25M | $4.8M | **Fail** (below floor by $200K) |
| EBITDA margin | >15% | 17.1% (adjusted) | Watch |
| Growth | >5% | 22% | Pass |
| Sector | Ind/BS | Staffing | Pass |

### Concerns About the Adjusted EBITDA
The teaser shows 9 add-back items totaling $1.6M on a $4.8M adjusted EBITDA,
meaning unadjusted EBITDA is only $3.2M (11.4% margin). Key add-backs:
- $480K "technology development costs" — recurring if they're maintaining the platform
- $320K "non-recurring recruiting costs" — in a staffing company, recruiting IS the business
- $280K "founder compensation above market" — reasonable but verify the replacement cost

If even half the add-backs don't hold up in QoE, this is a $3.5-4.0M EBITDA
business at 12-14% margins — below our floor.

### Verdict: Hard Pass (unless EBITDA clears $5M threshold)

**Bull case:**
- 22% growth is real and driven by the tech platform (not just headcount)
- "Tech-enabled" label may justify a premium multiple if the platform is genuinely differentiated
- Healthcare staffing has strong secular tailwinds

**Bear case:**
- Adjusted EBITDA is aggressive — real EBITDA likely $3.2-4.0M
- Staffing businesses have inherently low margins and high revenue cyclicality
- "Tech-enabled" may just mean "uses software" rather than genuine platform economics

**Key questions if we proceed:**
1. What does the technology actually do? Is it proprietary or configured off-the-shelf?
2. Walk us through each EBITDA add-back with documentation
3. What's the gross margin by staffing vertical (light industrial vs. healthcare)?
```

**Edge Cases:**

- **Teaser with minimal financial detail**: Claude flags what's missing and tells you what to request from the broker before screening: "I need revenue, EBITDA, and growth to screen. This teaser only provides revenue. Ask the broker for a one-page financial summary."
- **Add-on opportunity for an existing platform**: "Screen this as a bolt-on for our industrial services platform" -- Claude evaluates strategic fit, not just standalone criteria. An add-on at 6x that fills a geographic gap may be attractive even if standalone EBITDA is below your platform threshold.
- **Verbal description only**: When there's no document -- just "We got a call about a $35M revenue HVAC services company in Florida" -- Claude screens against criteria with explicit caveats about the quality of the data.
- **Multiple deals at once**: "Screen these 5 teasers and rank them" -- Claude screens each individually and produces a summary ranking with the top candidates flagged.
- **Seller-side materials that are clearly inflated**: Claude will explicitly note when adjusted EBITDA add-backs seem aggressive and estimate a more conservative figure for screening purposes.

---

### Skill: `deal-sourcing`

**Name:** deal-sourcing

**Trigger Description:**
> "PE deal sourcing workflow -- discover target companies, check CRM for existing relationships, and draft personalized founder outreach emails."

**What It Provides:**

A three-step proprietary sourcing pipeline:

**Step 1 -- Discover Companies:** Research and identify targets matching the user's thesis. Uses web search to find companies by sector, geography, size, and ownership type. Output: shortlist of 5-8 companies with name, description, estimated revenue, location, founder/CEO, website, and thesis fit.

**Step 2 -- CRM Check:** Before outreach, check Gmail and Slack for prior correspondence or internal discussions about each target. Flag each as New, Existing (with relationship summary), or Previously Passed.

**Step 3 -- Draft Founder Outreach:** Write personalized cold emails to founders/CEOs. Professional but warm tone, 4-6 sentences maximum. Reference something specific about the company. Soft call-to-action. If the user has prior outreach emails, study them to match voice and style.

**Core Knowledge Areas:**

1. **Thesis-Driven Sourcing**: How to translate a fund's investment thesis into specific company criteria. "We like founder-owned industrial services businesses in fragmented markets" becomes search parameters.
2. **CRM Discipline**: Why checking for prior contact is critical -- nothing damages a firm's reputation faster than two partners calling the same founder independently.
3. **Founder Outreach**: What makes founders respond to cold emails (specificity, brevity, genuine interest) vs. what gets deleted (generic templates, aggressive asks, "investment opportunity" subject lines).
4. **Quality Over Quantity**: 5 well-researched targets beat 20 names from a database pull. The skill prioritizes fit and research depth over volume.

**Realistic Scenario -- James, Principal, Growth Equity Fund:**

James is building a thesis around vertical SaaS companies serving the construction industry.

**James runs:**
```
/source vertical SaaS for construction, $5-30M ARR, founder-owned,
US, focus on project management or field operations
```

**Claude discovers 6 targets, checks CRM, and drafts outreach for the 4 New ones.**

**Edge Cases:**

- **Target in the CRM with a prior pass**: Claude surfaces the pass reason if documented in email. "Your partner Mike passed on BuilderOps in Q3 2024 -- his email cited concerns about customer concentration. Has anything changed?"
- **Founder has a strong online presence**: Claude incorporates specific references -- a conference talk, a podcast appearance, a LinkedIn post about the industry -- into the outreach email.
- **Sourcing for bolt-on acquisitions**: "Find add-on targets for our existing roofing services platform" -- Claude shifts the criteria to smaller companies that complement an existing platform rather than standalone investments.
- **International sourcing**: Claude adjusts outreach tone and references for regional norms. European founders expect a different approach than US founders.
- **Re-sourcing after a period of time**: "We looked at this space 2 years ago -- what's changed?" -- Claude searches for prior research in the session and focuses on market developments since the last look.

---

### Skill: `dd-checklist`

**Name:** dd-checklist

**Trigger Description:**
> "Generate and track comprehensive due diligence checklists tailored to the target company's sector, deal type, and complexity."

**What It Provides:**

Seven standard workstreams (Financial, Commercial, Legal, Operational, HR/People, IT/Technology, ESG) with sector-specific additions:

- **SaaS/Software**: ARR quality, cohort analysis, hosting costs, SOC2, tech debt assessment, scalability
- **Healthcare**: Regulatory approvals, reimbursement risk, payor mix, certificate of need requirements
- **Industrial**: Equipment condition assessments, environmental remediation, safety records, OSHA history
- **Financial Services**: Regulatory capital requirements, compliance history, credit quality, AML/KYC
- **Consumer**: Brand health metrics, channel mix, seasonality patterns, inventory management

Each item is tracked with priority (P0/P1/P2), status (Not Started through Complete/Red Flag), owner, and notes.

**Core Knowledge Areas:**

1. **Workstream Organization**: The standard PE diligence workstreams and what belongs in each. Financial DD and commercial DD are separate workstreams with different advisors.
2. **Priority Triage**: P0 items are gating to LOI or close (QoE, key contracts, regulatory). P1 items are important but not gating. P2 items are nice-to-have.
3. **Red Flag Escalation**: A structured framework for surfacing and tracking red flags: what was found, which workstream, severity (deal-breaker/significant/manageable), mitigant, and valuation impact.
4. **Sector Tailoring**: Knows that a SaaS DD requires cohort analysis and tech due diligence while an industrial DD requires environmental site assessments and equipment appraisals.

**Realistic Scenario -- Priya, VP, Healthcare-Focused PE Fund:**

Priya's fund is acquiring a multi-site physical therapy practice (platform acquisition, 28 clinics, $45M revenue).

**Priya runs:**
```
/dd-checklist RehabFirst Physical Therapy -- healthcare services platform acquisition,
28 clinics, $45M revenue, key concern is therapist retention and payor mix
```

**Claude generates workstream checklists with healthcare-specific additions:**

```markdown
### Healthcare-Specific Items
| # | Item | Priority | Status | Owner | Notes |
|---|------|----------|--------|-------|-------|
| HC1 | Payor mix analysis (Medicare/Medicaid/commercial/workers' comp) | P0 | Not Started | | What % is Medicare? Reimbursement rate trends? |
| HC2 | Therapist licensing and credentialing status (all 28 clinics) | P0 | Not Started | | Any gaps in state licensing? |
| HC3 | Referral source concentration | P0 | Not Started | | Top 10 referring physicians as % of patient volume |
| HC4 | Certificate of need requirements by state | P1 | Not Started | | Expansion into new states may require CON |
| HC5 | Compliance program — OIG/Stark/Anti-Kickback | P0 | Not Started | | Referral arrangements with physician groups |
| HC6 | Therapist productivity metrics (visits/day/therapist) | P1 | Not Started | | Benchmark is 10-12 visits/day |
| HC7 | Patient outcomes data and star ratings | P1 | Not Started | | CMS quality reporting compliance |
| HC8 | Therapist turnover by clinic | P0 | Not Started | | **Key concern** — industry average is 25-30% |
```

**Edge Cases:**

- **Carve-out from a large corporation**: Claude adds transition service agreement (TSA) items, standalone cost analysis, stranded cost identification, and IT separation planning.
- **Cross-border acquisition**: Claude adds transfer pricing, FX hedging, local regulatory compliance, and multi-jurisdiction legal items.
- **Add-on to an existing platform**: Claude adds integration planning items -- system migration, customer communication, brand transition, and organizational integration.
- **Distressed acquisition**: Claude adds items specific to Section 363 sales, lien priority, successor liability, and employee retention during the process.
- **Representation & Warranty Insurance (RWI)**: RWI has become standard in middle-market deals, replacing or supplementing traditional indemnification escrows. When RWI is indicated, the dd-checklist skill includes coverage gap analysis -- identifying reps that the insurer is likely to exclude or sub-limit (e.g., environmental, underfunded pensions, known issues) so the deal team can negotiate targeted indemnities for uncovered exposures.
- **Updating an existing checklist**: "We received the data room -- update the DD checklist with what we've received and what's still missing." Claude cross-references data room contents against the checklist.

---

### Skill: `dd-meeting-prep`

**Name:** dd-meeting-prep

**Trigger Description:**
> "Prepare for due diligence meetings -- management presentations, expert network calls, customer references, and advisor sessions."

**What It Provides:**

Meeting prep documents tailored to five meeting types, each with a different question structure:

1. **Management Presentation**: Business overview, revenue/growth deep-dive, competitive positioning, operations/team, financials, and forward look. Open-ended questions that let management talk.
2. **Expert Network Call**: Market positioning, secular trends, competitive landscape, investor risks, what to diligence most carefully.
3. **Customer Reference Call**: How they found the company, what alternatives they evaluated, strengths and improvement areas, renewal likelihood, price sensitivity.
4. **Advisor Check-In**: Diligence findings review, open items, risk assessment.
5. **Site Visit**: Operational questions, facility condition, employee interviews, process observation.

**Core Knowledge Areas:**

1. **Question Sequencing**: Start with warm-up, open-ended questions. Move to specifics. Save the hard questions for when rapport is established.
2. **Meeting Type Adaptation**: Management meetings require different preparation than customer reference calls. An expert call has a completely different objective than a site visit.
3. **Benchmark Integration**: Every key question should have a benchmark reference so the deal team can evaluate answers in context.
4. **Red Flag Probing**: Specific areas to dig into based on what's already known -- inconsistencies in the CIM, concerning data room items, gaps in prior meetings.

**Realistic Scenario -- Alex, Associate, Expert Network Call:**

Alex is preparing for a call with a former VP of Operations at a competitor to their target company (a waste management services business).

**Alex runs:**
```
/dd-prep WasteStream Solutions -- expert call with former competitor VP of Ops,
focus on competitive positioning and market dynamics in Southeast municipal waste
```

**Claude generates:**

```markdown
## Meeting Prep: Expert Call — Southeast Municipal Waste Market

### Objectives
1. Validate WasteStream's competitive moat — is it real or just incumbency?
2. Understand the regulatory landscape and how it affects new entrants
3. Get an honest view of WasteStream's reputation among competitors and municipalities

### Question List
**Market Dynamics**
1. * How would you characterize the competitive environment for municipal waste contracts in the Southeast? Is it consolidating?
2. What's the typical contract structure — length, renewal terms, exclusivity?
3. * How sticky are these contracts? How often does a municipality actually switch providers?
4. What's the role of price vs. service quality vs. relationships in winning contracts?

**WasteStream Specifically**
5. * How do you view WasteStream's positioning? Are they a top-tier operator?
6. What do municipalities say about WasteStream vs. Republic or Waste Connections in overlapping markets?
7. * If you were buying WasteStream, what would you diligence most carefully?
8. Any skeletons in the closet? Environmental incidents, labor issues, contract losses?

**Growth & Risk**
9. What are the secular trends — recycling regulations, landfill capacity, ESG requirements?
10. * What's the biggest risk to a company like WasteStream over the next 5 years?
11. How vulnerable are they to a larger competitor undercutting on price to take market share?
12. Are there meaningful bolt-on targets in the region they could acquire?

### Red Flags to Probe
- WasteStream lost the Fulton County contract in 2024 — probe why
- Two former route managers now at Republic — ask about talent poaching
- The CIM shows margin expansion but the expert may have a different view on cost trends

### Post-Call
- Request: names of other experts who know this market (municipal procurement officials, former WasteStream employees)
- Follow-up: if the expert flags specific regulatory risks, schedule a regulatory DD call
```

---

### Skill: `returns-analysis`

**Name:** returns-analysis

**Trigger Description:**
> "Build quick IRR/MOIC sensitivity tables for PE deal evaluation. Models returns across entry multiple, leverage, exit multiple, growth, and hold period scenarios."

**What It Provides:**

The returns analysis skill provides the complete PE returns modeling framework:

1. **Sources & Uses**: Entry EV, financing structure, equity check, transaction fees
2. **Base Case Calculation**: Entry to exit equity value, MOIC, IRR, cash-on-cash
3. **Returns Attribution**: Growth contribution, multiple expansion/contraction, leverage (debt paydown), fee drag
4. **Sensitivity Tables**: 2-way matrices showing IRR and MOIC across scenarios (entry vs. exit multiple, growth vs. exit multiple, leverage vs. exit multiple, hold period vs. exit multiple)
5. **Scenario Analysis**: Bull/Base/Bear cases with all key assumptions and resulting returns

**Core Knowledge Areas:**

1. **PE Returns Math**: MOIC = Exit Equity / Invested Equity. IRR solved iteratively. Returns attribution separating growth, multiple, and leverage contributions.
2. **Leverage Mechanics**: How different capital structures affect returns. More leverage amplifies upside and downside. Amortization schedules, cash sweeps, and refinancing assumptions.
3. **Sensitivity Design**: Which variables to stress-test and in what combinations. A 2-way table of entry multiple vs. exit multiple is the standard IC exhibit because it shows the return spectrum across the two most uncertain assumptions.
4. **Transaction Cost Realism**: Fees and expenses (typically 2-4% of EV) reduce Day 1 equity value. Management rollover and co-invest change the equity check. Dividend recaps affect IRR significantly.

**Realistic Scenario -- Raj, VP, Software-Focused PE Fund:**

Raj is evaluating a B2B SaaS company (CloudDocs -- document automation for legal departments) and needs returns for the IC deck.

**Raj runs:**
```
/returns CloudDocs
Entry ARR: $24M growing 25%, Rule of 40 score: 38, asking 12x NTM ARR ($360M EV),
equity: $200M (fund) + $40M (mgmt rollover), debt: $120M at SOFR+500,
hold period: 5 years, expect growth to decelerate to 15% by exit, exit at 10x NTM ARR
```

**Claude produces a full returns analysis showing:**

```markdown
## Returns Analysis: CloudDocs

### Sources & Uses
| Sources | Amount | | Uses | Amount |
|---------|--------|---|------|--------|
| Term Loan | $120.0M | | Enterprise Value | $360.0M |
| Fund Equity | $200.0M | | Transaction Fees | $12.0M |
| Mgmt Rollover | $40.0M | | Cash to B/S | $8.0M |
| Cash from B/S | $20.0M | | | |
| **Total** | **$380.0M** | | **Total** | **$380.0M** |

### Base Case Returns (Fund Equity Only)
| Metric | Value |
|--------|-------|
| Entry ARR | $24.0M |
| Exit ARR (Year 5) | $54.8M |
| Exit NTM ARR | $63.0M |
| Exit EV (10x NTM) | $630.0M |
| Net Debt at Exit | $80.0M |
| Exit Equity Value (Total) | $550.0M |
| Fund Exit Equity (83.3% of total) | $458.5M |
| **Fund MOIC** | **2.29x** |
| **Fund Gross IRR** | **18.0%** |

### Returns Attribution
| Driver | Contribution |
|--------|-------------|
| ARR growth (24M to 55M) | 72% |
| Multiple contraction (12x to 10x) | (18%) |
| Debt paydown | 15% |
| Fee drag | (3%) |
| Rollover dilution | (2%) |

### Key Takeaway
Returns are almost entirely dependent on growth execution. If growth
decelerates faster than modeled (exits at 10% instead of 15%), the
exit multiple needs to expand to 12x to hit the same return — which
means paying 12x today and needing 12x at exit, leaving zero margin
of safety on multiple.
```

**Edge Cases:**

- **Dividend recap**: "Assume a 2x leverage dividend recap in Year 3" -- Claude models the interim cash distribution, which significantly boosts IRR (time-weighted return) while MOIC is less affected.
- **Add-on acquisitions in the model**: "Add 2 bolt-on acquisitions at 6x in Years 2 and 4, $3M EBITDA each" -- Claude models the incremental equity investment, EBITDA contribution, and the blended entry multiple across the platform.
- **Management option pool dilution**: "Management has a 15% option pool vesting over 4 years, with a 2x hurdle" -- Claude adjusts the exit equity split to reflect the promote above the hurdle.
- **Co-invest structure**: "LP co-invest of $50M alongside the fund" -- Claude separates fund returns from total equity returns and shows both.
- **Tax-affected returns**: "Model after-tax returns assuming asset deal with step-up" -- Claude estimates the tax shield value from the asset step-up and adjusts net returns.
- **Earnout structures**: For deals with valuation gaps, the returns-analysis skill can model earnout scenarios with milestone-triggered payments, showing how IRR changes under different earnout achievement rates (e.g., "Model a $10M earnout contingent on Year 2 EBITDA exceeding $12M -- show returns with 0%, 50%, and 100% earnout achievement").
- **Seller notes**: For deals with seller financing, the returns skill can model subordinated seller notes with payment-in-kind (PIK) interest and their impact on cash-on-cash returns (e.g., "Include a $5M seller note at 8% PIK for 3 years, converting to cash pay in Year 4").

---

### Skill: `ic-memo`

**Name:** ic-memo

**Trigger Description:**
> "Draft a structured investment committee memo for PE deal approval. Synthesizes due diligence findings, financial analysis, and deal terms into a professional IC-ready document."

**What It Provides:**

A nine-section IC memo following standard PE format:

- **I. Executive Summary**: Company description, deal rationale, key terms, headline returns, top 3 risks and mitigants, recommendation
- **II. Company Overview**: Business description, products/services, customer base, competitive positioning, management team
- **III. Industry & Market**: Market size, competitive landscape, secular trends, regulatory environment
- **IV. Financial Analysis**: Historical performance, QoE adjustments, working capital, capex
- **V. Investment Thesis**: 3-5 pillars, value creation levers, 100-day priorities
- **VI. Deal Terms & Structure**: EV, multiples, sources & uses, capital structure, key legal terms
- **VII. Returns Analysis**: Base/upside/downside, sensitivity tables, key assumptions
- **VIII. Risk Factors**: Ranked by severity and likelihood, mitigants, deal-breaker assessment
- **IX. Recommendation**: Proceed/Pass/Conditional proceed, key conditions, next steps

**Core Knowledge Areas:**

1. **IC Memo Standards**: What a partner expects in an IC document -- factual, balanced, concise. Present both bull and bear cases honestly. Don't minimize risks.
2. **Financial Consistency**: EBITDA bridges, S&U tables, and returns math must tie. The skill cross-checks for internal consistency.
3. **Synthesis Over Repetition**: An IC memo synthesizes diligence findings, not just lists them. The skill connects financial analysis to the investment thesis and risk factors.
4. **Session Memory**: The skill draws on all prior analysis in the session -- screening results, returns models, DD checklist findings -- to produce a comprehensive memo without re-asking for information.

**Edge Cases:**

- **Incomplete inputs**: Claude explicitly flags what's missing rather than making assumptions. "I don't have the QoE adjustments -- provide the QoE report or key adjustments and I'll incorporate them into Section IV."
- **Memo for a follow-on investment**: "This is a follow-on in our existing portfolio company" -- Claude adjusts the structure to focus on what's changed since the original investment, performance vs. underwriting, and the incremental capital rationale.
- **Memo for an add-on acquisition**: Claude structures the memo to evaluate both the standalone target and the combined platform, including synergy assumptions and integration risk.
- **IC quick screen (not full memo)**: "Just need a 1-page IC screening summary, not a full memo" -- Claude produces a condensed version suitable for the weekly deal flow review.

---

### Skill: `unit-economics`

**Name:** unit-economics

**Trigger Description:**
> "Analyze unit economics for PE targets -- ARR cohorts, LTV/CAC, net retention, payback periods, revenue quality, and margin waterfall."

**What It Provides:**

The unit economics skill adapts its analysis to the target's business model:

- **SaaS/Subscription**: ARR bridge, cohort analysis, NDR, gross retention, LTV/CAC, CAC payback, Rule of 40, Magic Number
- **Recurring Services**: Contract value, renewal rates, upsell rates, customer lifetime
- **Transaction/Usage-Based**: Revenue per transaction, volume trends, take rates
- **Hybrid**: Revenue decomposition by stream with separate analysis for each

**Core Knowledge Areas:**

1. **ARR Bridge Mechanics**: The canonical New + Expansion - Contraction - Churn framework. Understands that a company can show 25% ARR growth while losing 15% of customers if expansion is strong enough.
2. **Cohort Analysis**: The most important view of revenue quality. A company whose 2023 cohort retains at 88% in Year 1 vs. 94% for the 2021 cohort has a deterioration problem that aggregate NDR masks.
3. **Benchmarking**: SaaS-specific benchmarks (Rule of 40, NDR > 110%, gross retention > 90%, LTV:CAC > 3x, CAC payback < 18 months) with context for what "good" looks like at different company stages.
4. **Revenue Quality vs. Revenue Growth**: High growth can mask poor unit economics. The skill surfaces when growth is disguising problems -- high logo churn offset by expansion, declining gross retention, increasing CAC payback.

**Edge Cases:**

- **Non-SaaS recurring revenue**: "This is a managed services company with 3-year contracts" -- Claude adapts from ARR metrics to contract-based retention analysis with renewal rates and contract value growth.
- **Usage-based pricing model**: Claude focuses on consumption trends, net dollar expansion by usage tier, and the relationship between seat count and actual usage.
- **Early-stage company with limited cohort data**: "Only 2 years of cohort data" -- Claude notes the limitation and focuses on leading indicators (early retention signals, expansion velocity) rather than mature cohort analysis.
- **Professional services masking as recurring**: Claude separates implementation/onboarding revenue from true subscription revenue and evaluates each independently.
- **Customer data not available**: Claude works with aggregate metrics but explicitly notes what customer-level data would reveal and recommends requesting it.

---

### Skill: `value-creation-plan`

**Name:** value-creation-plan

**Trigger Description:**
> "Structure post-acquisition value creation plans with revenue, cost, and operational levers mapped to an EBITDA bridge. Includes 100-day priorities, KPI targets, and accountability frameworks."

**What It Provides:**

A comprehensive post-close execution framework:

1. **Baseline Assessment**: Current state -- revenue, EBITDA, margins, org capabilities, management gaps, quick wins from diligence
2. **Value Creation Levers**: Revenue growth (organic, cross-sell, new market, sales force, M&A), margin expansion (pricing, COGS, OpEx, technology, scale leverage), strategic/multiple (platform building, recurring revenue shift, management upgrades)
3. **EBITDA Bridge**: Year-by-year walk from current to target EBITDA with each lever quantified
4. **100-Day Plan**: Days 1-30 (stabilize and assess), 31-60 (plan and initiate), 61-100 (execute and measure)
5. **KPI Dashboard**: Owner, current state, target, reporting frequency for each metric

**Core Knowledge Areas:**

1. **EBITDA Bridge Discipline**: Every value creation lever must be quantified in dollar terms with a timeline and confidence level. "Improve margins" is not a plan; "$1.2M in procurement savings by Q3 from consolidating 4 TiO2 suppliers to 1" is a plan.
2. **100-Day Urgency**: The first 100 days set the tone for the entire hold period. Quick wins build credibility with the management team, the board, and the lender group.
3. **M&A as a Value Creation Lever**: Add-on acquisitions are often the largest single value creation lever in PE. The plan should include M&A pipeline development from Day 1.
4. **Accountability Framework**: A plan without owners, targets, and reporting cadences is a wish list. The KPI dashboard turns intentions into measurable commitments.

**Edge Cases:**

- **Growth equity (no operational control)**: Claude adjusts from cost optimization levers to growth acceleration support -- go-to-market strategy, sales hiring plan, product roadmap prioritization.
- **Distressed situation (no growth, focus on stabilization)**: Claude prioritizes cash management, cost right-sizing, customer retention, and lender communication over growth initiatives.
- **Buy-and-build strategy**: Claude builds the M&A pipeline and integration playbook as primary levers rather than secondary.
- **Management team that built the plan (co-development)**: Claude structures the plan as a facilitation tool rather than a top-down directive, reflecting joint ownership.
- **Multiple portfolio companies with similar profiles**: Claude identifies shared playbooks and cross-portfolio leverage opportunities.

---

### Skill: `portfolio-monitoring`

**Name:** portfolio-monitoring

**Trigger Description:**
> "Track and analyze portfolio company performance against plan. Ingests monthly/quarterly financial packages, extracts KPIs, flags variances to budget, and produces summary dashboards."

**What It Provides:**

1. **Financial Package Ingestion**: Accepts Excel, PDF, or CSV financial data. Extracts revenue, EBITDA, cash, debt, capex, working capital.
2. **KPI Extraction and Variance Analysis**: Actual vs. budget vs. prior period with financial KPIs (revenue, EBITDA, margin, cash, leverage, coverage) and operational KPIs (customers, headcount, pipeline, retention).
3. **Traffic Light Flagging**: Green (within 5% of plan), Yellow (5-15% below), Red (>15% below or covenant breach risk).
4. **Trend Analysis**: Multi-period trends comparing actual performance to the underwriting case.

**Core Knowledge Areas:**

1. **Variance Analysis**: Not just "what" is the variance but "why" -- is it timing, execution, or structural? A $200K revenue miss because an implementation slipped by 2 weeks is different from a $200K miss because the sales pipeline is empty.
2. **Covenant Monitoring**: Leverage ratios, interest coverage, fixed charge coverage. Understanding headroom and trajectory -- a company at 4.8x on a 5.0x covenant with declining EBITDA is on a path to breach even if currently compliant.
3. **Board-Ready Output**: Concise, factual, no fluff. Partners need to review 8-12 portfolio companies -- each summary must be digestible in 2 minutes.
4. **Questions for Management**: The most valuable output is often the questions, not the numbers. "Why did implementation revenue decline 30% QoQ when new bookings were up?" prompts productive board discussions.

**Edge Cases:**

- **Multiple portfolio companies in one session**: "Review financials for all Fund III companies" -- Claude produces individual summaries and a portfolio-level dashboard.
- **Comparison to underwriting case**: "Show me how Apex is tracking vs. our original underwriting" -- Claude compares actual performance against the assumptions in the original IC memo.
- **Covenant waiver preparation**: "We might breach the leverage covenant next quarter -- help me prepare the waiver request" -- Claude drafts a lender communication with the explanation, remediation plan, and proposed waiver terms.
- **No budget provided**: Claude asks for the budget. Without it, performance analysis has no benchmark -- Claude can show trends but not variance.

---

### Skill: `ai-readiness`

**Name:** ai-readiness

**Trigger Description:**
> "Scan the portfolio for the highest-leverage AI opportunities and rank where to deploy operating-partner time."

**What It Provides:**

A portfolio-wide AI assessment framework:

1. **Per-Company Go/Wait Gates**: Three questions per company -- Is the data there? Is there an owner? Can we pilot in 30 days? All three yes = Go. Any no = Wait with blocker identification.
2. **Leverage Point Identification**: Back office (AP/AR, contract abstraction, month-end close), revenue/front office (RFP drafts, sales call summaries, customer support triage), operations (SOP generation, scheduling, code review).
3. **Cross-Portfolio Ranking**: Every opportunity ranked by dollar impact, speed to value, and probability. Tiebreaker: hold period urgency.
4. **Replay Identification**: Same sector/same function, same tool/different company, shared vendor leverage.
5. **Aggregate EBITDA**: Total portfolio AI opportunity split Year 1 vs. Years 2-3.

**Core Knowledge Areas:**

1. **Dollars Over Excitement**: A boring AP automation that saves $400K at a $40M revenue company beats a flashy chatbot every time. The skill ranks by EBITDA impact, not novelty.
2. **Data is the Binding Constraint**: If a company can't produce a clean customer list, AI isn't the first project -- a data cleanup is. The skill says so plainly.
3. **Off-the-Shelf First**: Custom builds are slow, expensive, and fragile for companies without engineering depth. The skill favors tools that can be purchased and deployed.
4. **Ownership is the Real Gate**: A quick win with no internal owner dies in 90 days. No owner = Wait, regardless of dollar size.
5. **Hold Period Drives Urgency**: A company 3 years from exit can invest in foundational data. A company 12 months out needs something that shows up in LTM EBITDA for the CIM -- or skip it.

**Edge Cases:**

- **Single company scan**: Claude runs the same framework on one company, skipping the cross-portfolio ranking.
- **Portfolio company that already tried AI and failed**: Claude probes why the prior pilot failed before recommending the same approach. Failed pilots are signal.
- **No quarterly materials available**: Claude works from verbal descriptions but explicitly notes reduced confidence in the recommendations.
- **Fund with 20+ portfolio companies**: Claude asks to prioritize -- "Give me the top 5-7 companies where you think AI has the most potential, and I'll do a deep scan on those."
- **LP meeting preparation**: Claude formats the output as a portfolio-level AI narrative suitable for LP reporting, with aggregate numbers and headline case studies.

---

## Part IV: Connectors & MCP Servers

### Understanding the Connector Architecture

The Private Equity plugin is an **add-on** plugin within the Anthropic Financial Services Plugins pack. It does not pre-configure its own MCP servers. The `.mcp.json` file contains an empty `mcpServers` object:

```json
{
  "mcpServers": {}
}
```

This means the PE plugin picks up tool connections from two optional sources:

1. **The financial-analysis core plugin (recommended companion)** -- which provides additional financial tool integrations (spreadsheet processing, PDF parsing, financial data providers) that enrich PE workflows
2. **Your workspace-level MCP connections** -- any MCP servers you've connected at the Cowork or Claude Code level (Gmail, Slack, CRM systems, data rooms)

### Recommended Connections for PE Workflows

While the plugin doesn't pre-configure specific MCP servers, the following connections dramatically enhance its capabilities:

| Connection | How It Enhances PE Workflows | Priority |
|-----------|----------------------------|----------|
| **Gmail** | CRM check during sourcing (search for prior founder correspondence); draft and send outreach emails directly | High |
| **Slack** | Search for internal deal discussions; share screening memos with the team; post portfolio updates | High |
| **Google Drive / SharePoint** | Ingest data room documents, board packages, and quarterly financial files automatically | High |
| **Google Calendar** | Context on upcoming diligence meetings; scheduling awareness for DD prep | Medium |
| **CRM (Salesforce, HubSpot, DealCloud)** | Formal deal pipeline tracking; prior deal history; relationship mapping | High (if available) |

### How Connections Enhance Each Command

| Command | Without Connections | With Connections |
|---------|-------------------|-----------------|
| `/screen-deal` | Upload or paste the CIM | Claude ingests CIM from data room link |
| `/source` | Claude presents targets; you check CRM manually | Claude checks Gmail/Slack for prior contact; drafts emails in Gmail |
| `/dd-checklist` | Manual status tracking | Cross-reference against data room contents to auto-identify received items |
| `/dd-prep` | Claude generates questions from what you describe | Claude pulls context from prior emails, data room findings, and CIM |
| `/unit-economics` | Upload the data file | Claude pulls customer data from connected data room |
| `/returns` | Enter parameters manually | Claude pulls deal terms from the LOI or term sheet in the data room |
| `/ic-memo` | Provide all inputs | Claude synthesizes from data room, prior session analysis, and deal files |
| `/portfolio` | Upload financial package | Claude pulls from SharePoint/Drive where portfolio companies upload monthly |
| `/ai-readiness` | Upload quarterly materials | Claude pulls from the portfolio company reporting folder |
| `/value-creation` | Describe the company | Claude pulls operating data and DD findings from connected sources |

### Connecting a Tool

When you run a command that benefits from a connection you haven't set up, Claude offers to help:

```
Deal sourcing works best with Gmail connected — I can check for prior
correspondence with target companies and draft outreach emails directly.
Would you like to connect Gmail now?
```

Choose yes and complete the OAuth sign-in flow. Claude confirms when the connection is active.

You can also connect tools proactively at any time:

```
Connect Gmail
```

### Adding a Data Room or CRM Connection

If your firm uses a deal management platform (DealCloud, Datasite, Intralinks) that provides an MCP server, you can add it:

**Step 1:** Check if the platform offers an MCP endpoint (check their documentation or API reference).

**Step 2:** Edit the `.mcp.json` file in the PE plugin directory to add the server:

```json
{
  "mcpServers": {
    "dealcloud": {
      "type": "http",
      "url": "https://mcp.dealcloud.com/endpoint"
    }
  }
}
```

**Step 3:** Connect and authenticate:

```
Connect DealCloud
```

This gives Claude direct access to your deal pipeline, CRM records, and deal history -- making the sourcing and screening commands significantly more powerful.

---

## Part V: Customization & Extension

### Hooks

The plugin's `hooks.json` file is currently empty (`[]`), meaning no automated hooks are pre-configured. Hooks are event-driven automations that run before or after specific actions. While the PE plugin doesn't ship with hooks, you can add your own for common PE workflows:

**Example: Auto-Screen Inbound Deals**

When a new file is added to your deal flow folder, automatically run a preliminary screen:

```json
[
  {
    "event": "file_added",
    "path": "deal-flow/inbound/",
    "action": "Run /screen-deal on the new file and save the screening memo to deal-flow/screened/"
  }
]
```

**Example: Portfolio Monitoring Reminders**

Trigger a portfolio review when monthly financials arrive:

```json
[
  {
    "event": "file_added",
    "path": "portfolio/{{company}}/financials/",
    "action": "Run /portfolio on the new financial package and flag any red items"
  }
]
```

### Fund-Specific Adaptations

The PE plugin is designed for general private equity workflows, but different fund strategies require different emphases:

**Growth Equity Funds**

Growth equity deals don't involve operational control or leverage. Customize by adding to your `CLAUDE.md`:

```markdown
## Fund Strategy: Growth Equity
- No leverage in returns models — all equity deals
- Returns analysis should focus on revenue growth and multiple expansion, not debt paydown
- Value creation is about growth acceleration, not cost optimization
- IC memos should emphasize market opportunity and competitive positioning over EBITDA margin
- Typical deal: minority investment with board seat, $20-80M check size
```

**Buyout Funds (Middle Market)**

The plugin's default orientation. For fund-specific calibration:

```markdown
## Fund Strategy: Middle Market Buyout
- Target returns: 2.5x MOIC / 20% IRR minimum for base case
- Typical leverage: 4-5x senior, no mezzanine
- Investment criteria: $30-150M revenue, $8-40M EBITDA, >15% margins
- Sector focus: Industrials, business services, healthcare services
- Always model at least one bolt-on acquisition in the value creation plan
```

**Distressed / Special Situations**

Distressed investing requires a fundamentally different framework:

```markdown
## Fund Strategy: Distressed
- Returns analysis should model Section 363 purchase price, not enterprise value
- DD checklist must include: successor liability, lien priority, cure costs, critical vendor analysis
- IC memo should lead with downside protection and asset coverage, not growth thesis
- Value creation is stabilization-first: cash management, customer retention, operational right-sizing
- Leverage is whatever the existing capital structure is — we're buying debt, not adding it
```

**Sector-Focused Funds**

Add sector-specific context:

```markdown
## Sector Focus: Healthcare Services
- DD checklist always includes: payor mix, reimbursement risk, therapist/physician licensing, Stark/AKS compliance
- Screening should weight recurring patient revenue and referral source diversity
- Value creation should include de novo clinic openings as a lever alongside acquisitions
- Benchmark EBITDA margins: 15-20% for multi-site practices (before corporate overhead allocation)
```

### Multi-Plugin Workflows

The PE plugin works alongside other plugins in the Anthropic Financial Services Plugins pack. Common combinations:

**PE Plugin + Financial Analysis Core**

When both plugins are installed, the financial-analysis plugin handles foundational calculations (DCF modeling, comparable company analysis, precedent transactions) while the PE plugin provides PE-specific frameworks (LBO returns, IC memos, value creation plans). Use them together:

```
Run a comparable company analysis for Apex Industrial Coatings using the
financial-analysis plugin, then feed those comps into /returns to model
PE returns at the median comparable multiple
```

**PE Plugin + Investment Banking Plugin**

If your fund works on sell-side processes for portfolio company exits, the IB plugin provides CIM drafting, buyer list generation, and process management while the PE plugin handles the buy-side analysis:

```
We're preparing to exit MedTech Dynamics. Use the IB plugin to draft
the CIM executive summary, then use /returns to model buyer returns at
various multiples to inform our ask price
```

### Approach A: Direct Plugin Modification

For quick personal experiments, you can edit the plugin's skill files directly. Changes take effect immediately.

**Example:** Customizing the deal screening criteria to always include your fund's specific criteria without being asked:

Edit `skills/deal-screening/SKILL.md` and add your fund's criteria to Step 2:

```markdown
### Default Fund Criteria (override by specifying different criteria)
- Revenue: $30-150M
- EBITDA: $8-40M
- Margins: >15%
- Sectors: Industrials, business services, healthcare services
- Geography: US and Canada
- Valuation: 7-10x EBITDA
```

**Trade-off:** Plugin updates may overwrite your changes.

### Approach B: Fork the Plugin

For team-wide customizations, fork the plugin repository and maintain your own version:

```bash
cp -r anthropics-financial-services-plugins/private-equity my-firm/pe-plugin
```

Customize freely -- add your fund's criteria, memo templates, and sector-specific DD items. Share with the team. Merge upstream updates manually.

### Approach C: CLAUDE.md Rules

The lightest-touch approach. Add PE-specific context to your project's `CLAUDE.md`:

```markdown
## PE Plugin Customization
- Our fund is Cascade Capital Partners, Fund IV ($750M)
- Investment criteria: $30-150M revenue, $8-40M EBITDA, >15% margins
- Sectors: industrials, business services, healthcare services, tech-enabled services
- Geography: US and Canada
- Target returns: 2.5x MOIC / 20% gross IRR
- When drafting founder outreach, our intro is: "Cascade Capital Partners is a middle-market
  private equity firm focused on partnering with founder-operators in the services sector.
  We've been investing for 20 years and our CEOs stay an average of 7 years post-close."
```

This coexists with the plugin without modification. Claude applies these rules automatically in every session.

---

## Part VI: File Reference

### Directory Tree

```
anthropics-financial-services-plugins/private-equity/
├── .claude-plugin/
│   └── plugin.json                    # Plugin metadata (name, version, author)
├── .mcp.json                          # MCP server configuration (empty — inherits from core)
├── hooks/
│   └── hooks.json                     # Event-driven hooks (empty — user-configurable)
├── commands/
│   ├── portfolio.md                   # /portfolio — review portfolio company performance
│   ├── source.md                      # /source — deal sourcing pipeline
│   ├── dd-checklist.md                # /dd-checklist — due diligence tracker
│   ├── unit-economics.md              # /unit-economics — ARR/cohort/LTV analysis
│   ├── value-creation.md              # /value-creation — post-acquisition plan
│   ├── ic-memo.md                     # /ic-memo — investment committee memo
│   ├── screen-deal.md                 # /screen-deal — inbound deal screening
│   ├── returns.md                     # /returns — IRR/MOIC sensitivity tables
│   ├── ai-readiness.md                # /ai-readiness — portfolio AI opportunity scan
│   └── dd-prep.md                     # /dd-prep — diligence meeting preparation
└── skills/
    ├── deal-screening/
    │   └── SKILL.md                   # CIM/teaser parsing, criteria framework, screening memo
    ├── deal-sourcing/
    │   └── SKILL.md                   # Company discovery, CRM check, founder outreach
    ├── dd-checklist/
    │   └── SKILL.md                   # Workstream checklists, sector tailoring, status tracking
    ├── dd-meeting-prep/
    │   └── SKILL.md                   # Meeting type templates, question generation, red flags
    ├── unit-economics/
    │   └── SKILL.md                   # ARR bridge, cohort analysis, benchmarking, quality scoring
    ├── returns-analysis/
    │   └── SKILL.md                   # IRR/MOIC, sensitivity tables, scenario analysis, attribution
    ├── ic-memo/
    │   └── SKILL.md                   # 9-section IC memo structure, synthesis, consistency checks
    ├── value-creation-plan/
    │   └── SKILL.md                   # EBITDA bridge, 100-day plan, KPI dashboard, levers
    ├── portfolio-monitoring/
    │   └── SKILL.md                   # Financial ingestion, KPI extraction, variance analysis
    └── ai-readiness/
        └── SKILL.md                   # Go/Wait gates, opportunity ranking, replay identification
```

### File Inventory

| File | Purpose | Key Contents |
|------|---------|-------------|
| `.claude-plugin/plugin.json` | Plugin identity | Name: `private-equity`, Version: `0.1.0`, Author: Anthropic FSI |
| `.mcp.json` | MCP server config | Empty -- connections come from workspace-level config and optional companion plugins |
| `hooks/hooks.json` | Event hooks | Empty array -- user-configurable for automated workflows |
| `commands/screen-deal.md` | Screen command | Loads `deal-screening` skill, accepts CIM/teaser file or description |
| `commands/source.md` | Source command | Loads `deal-sourcing` skill, accepts sector/criteria parameters |
| `commands/dd-checklist.md` | DD checklist command | Loads `dd-checklist` skill, accepts company name |
| `commands/dd-prep.md` | DD prep command | Loads `dd-meeting-prep` skill, accepts company + meeting type |
| `commands/unit-economics.md` | Unit economics command | Loads `unit-economics` skill, accepts company/data file |
| `commands/returns.md` | Returns command | Loads `returns-analysis` skill, accepts deal parameters |
| `commands/ic-memo.md` | IC memo command | Loads `ic-memo` skill, accepts company name |
| `commands/value-creation.md` | Value creation command | Loads `value-creation-plan` skill, accepts company name |
| `commands/portfolio.md` | Portfolio command | Loads `portfolio-monitoring` skill, accepts company/financial file |
| `commands/ai-readiness.md` | AI readiness command | Loads `ai-readiness` skill, accepts company list/materials |
| `skills/deal-screening/SKILL.md` | Deal screening skill | 4-step screening workflow, criteria framework, red flag detection |
| `skills/deal-sourcing/SKILL.md` | Deal sourcing skill | 3-step pipeline: discover, CRM check, draft outreach |
| `skills/dd-checklist/SKILL.md` | DD checklist skill | 7 workstreams, sector-specific additions, status tracking, red flag escalation |
| `skills/dd-meeting-prep/SKILL.md` | Meeting prep skill | 5 meeting types, question generation, benchmarks, red flag probing |
| `skills/unit-economics/SKILL.md` | Unit economics skill | ARR bridge, cohort matrix, LTV/CAC, NDR, benchmarking, quality score |
| `skills/returns-analysis/SKILL.md` | Returns analysis skill | S&U, base case, attribution, sensitivity tables, scenarios, key formulas |
| `skills/ic-memo/SKILL.md` | IC memo skill | 9-section memo structure, input gathering, synthesis, output format |
| `skills/value-creation-plan/SKILL.md` | Value creation skill | EBITDA bridge, 5 lever categories, 100-day plan, KPI dashboard |
| `skills/portfolio-monitoring/SKILL.md` | Portfolio monitoring skill | Ingestion, KPI extraction, traffic light flagging, trend analysis |
| `skills/ai-readiness/SKILL.md` | AI readiness skill | Go/Wait gates, opportunity ranking, replay identification, aggregate EBITDA |

### Plugin Metadata

```json
{
  "name": "private-equity",
  "version": "0.1.0",
  "description": "Private equity deal sourcing and workflow tools: company discovery, CRM integration, and founder outreach",
  "author": {
    "name": "Anthropic FSI"
  }
}
```

---

## Part VII: Troubleshooting & FAQ

### Installation Issues

**Q: Commands don't appear after installation**

The PE commands should appear in `/help` after installation. If they don't:

1. Verify the plugin is installed: `claude plugins list` should show `private-equity`. If you also use the recommended companion plugin, confirm `financial-analysis` appears as well.
2. Restart Claude Code or refresh your Cowork session -- there can be a brief sync delay after installing an add-on plugin
3. Try `/help` again to verify all 10 PE commands appear
4. If still missing, reinstall: `claude plugins remove private-equity` then `claude plugins add anthropics/financial-services-plugins private-equity`

**Q: "Plugin not found" error when installing via CLI**

```bash
claude plugins add anthropics/financial-services-plugins private-equity
```

If this fails:
- Verify the pack path is correct -- it's `anthropics/financial-services-plugins` (not just `financial-services`)
- Check that you're on an up-to-date version of Claude Code (`claude --version`)
- Ensure network access to the plugin registry is not blocked by your corporate proxy
- Try installing via Cowork's Plugin Settings UI as an alternative

**Q: "Recommended companion plugin not found" notice**

The PE plugin works standalone, but some features are enhanced when the financial-analysis core plugin is also installed. If you see a notice about the companion plugin, install it for the best experience:

```bash
claude plugins add anthropics/financial-services-plugins financial-analysis
```

This is optional -- all PE commands function without it, using manual data input where the core plugin would otherwise provide automated data connectivity.

---

### Data and File Issues

**Q: Claude can't read my financial package (Excel/PDF)**

1. **Check the file format**: Claude handles `.xlsx`, `.xls`, `.csv`, and `.pdf` files. If your file is a `.numbers` or `.ods` file, export it to `.xlsx` first.
2. **File size**: Very large Excel files (50+ MB with hundreds of tabs) may timeout. Try uploading just the relevant tabs or exporting to CSV.
3. **Password-protected files**: Claude cannot open password-protected Excel or PDF files. Remove the password before uploading.
4. **Scanned PDFs**: If the financial package is a scanned image PDF (no selectable text), Claude will attempt OCR but accuracy may vary. For best results, ask the portfolio company for a native PDF or Excel file.

**Q: Claude's financial extraction seems wrong**

1. **Verify the source data**: Check that the Excel cell references and PDF tables are correct in the original file. Claude reads what's in the file -- if the source data has formatting issues, extraction suffers.
2. **Specify the layout**: "Revenue is in Column B, rows 5-16. EBITDA is in row 24." Explicit guidance helps Claude navigate complex spreadsheet layouts.
3. **Provide column headers**: If the spreadsheet lacks headers, Claude may misinterpret which column is which. Add context: "The columns are Jan, Feb, Mar, etc. Row 1 is headers."

**Q: Cohort data doesn't look right in the unit economics analysis**

1. **Check the input format**: Claude expects either customer-level data (customer ID, start date, MRR by month) or a pre-built cohort matrix. If you provide aggregate retention rates, Claude can't build the matrix.
2. **Specify the cohort definition**: "Cohorts are by first contract date, not first payment date" -- the distinction matters for accuracy.
3. **Time period alignment**: Ensure the data periods are consistent (all monthly or all annual). Mixed periods produce confusing cohort matrices.

---

### Command-Specific Issues

**Q: `/screen-deal` is too lenient or too strict**

The screening verdict depends on how criteria are defined:

1. **Calibrate your criteria explicitly**: "Valuation above 10x is a Hard Pass regardless of quality" vs. "Valuation above 10x is a yellow flag" produces very different verdicts.
2. **Add qualitative gates**: "We never invest in businesses with customer concentration above 30%" vs. "Customer concentration above 30% is a concern but not disqualifying."
3. **Adjust after seeing results**: "That should have been a Further Diligence, not a Hard Pass -- the valuation premium is justified by the sole-source position." Claude recalibrates for future screens.

**Q: `/returns` shows different IRR than my Excel model**

Returns math can diverge for several reasons:

1. **Transaction fee treatment**: Claude includes transaction fees as a Day 0 equity outflow. If your model treats fees differently (capitalizing or amortizing), results will differ.
2. **Debt amortization schedule**: Claude assumes level amortization unless told otherwise. If your model has a cash sweep or bullet maturity, specify it.
3. **Exit timing**: Claude assumes exit at the end of the hold period year. Mid-year exits produce slightly different IRRs.
4. **Management rollover**: If management rolls equity, Claude calculates fund MOIC on the fund's equity check only. Verify your model does the same.
5. **Working capital and capex**: Claude's simplified model may not capture the same working capital and capex assumptions your detailed model uses. Provide these explicitly for precision.

**Q: `/ic-memo` is missing sections or seems thin**

The memo quality depends directly on the available inputs:

1. **Provide complete inputs**: The IC memo has 9 sections. If you only provide financials and deal terms, sections on industry, management, and commercial diligence will be thin.
2. **Build up through the session**: Run `/screen-deal`, `/returns`, `/dd-checklist`, and `/unit-economics` first in the same session. The IC memo skill draws on all prior analysis.
3. **Upload diligence reports**: If you have QoE reports, commercial DD reports, or management assessments, upload them. Claude synthesizes third-party diligence findings into the memo.
4. **Ask Claude to flag gaps**: "What's missing from this IC memo?" produces a specific list of inputs needed for a complete document.

**Q: `/source` returns companies that don't match my criteria**

1. **Be specific about exclusions**: "Exclude PE-backed companies, exclude public companies, exclude companies we've already looked at" narrows results.
2. **Specify size ranges precisely**: "Revenue $15-40M" is more useful than "mid-market."
3. **Include negative criteria**: "Not roll-ups or aggregators -- we want organic growers" helps Claude filter.
4. **Iterate**: "These are too big. Show me companies closer to $15-25M revenue" produces a refined list.

**Q: `/dd-prep` questions are too generic**

1. **Provide context**: "We've already had the first management meeting and the CEO was evasive about customer concentration" produces sharper follow-up questions.
2. **Specify the meeting type precisely**: "Expert call" produces very different questions than "management presentation" or "customer reference."
3. **Share what you already know**: "Here's what the CIM says about their competitive positioning -- I want to stress-test it" gives Claude specific claims to probe.
4. **State your concerns**: "I'm specifically worried about the key person risk on the CTO" produces targeted questions on that topic.

---

### Workflow Issues

**Q: How do I use multiple commands in a single session effectively?**

The PE plugin is designed for session continuity. The recommended deal workflow:

1. `/screen-deal` -- Initial triage. If the verdict is "Further Diligence," continue.
2. `/returns` -- Model returns with initial assumptions. Check if the math works.
3. `/dd-checklist` -- Generate the diligence tracker. Assign to team.
4. `/dd-prep` -- Prepare for management meeting. Run before each meeting.
5. `/unit-economics` -- Analyze revenue quality (for recurring/subscription businesses).
6. `/ic-memo` -- Synthesize everything for investment committee.
7. `/value-creation` -- Build post-close plan (after IC approval).
8. `/portfolio` -- Monitor performance post-acquisition.

Each command in the session builds on context from prior commands. Claude remembers what it already knows about the target.

**Q: Can I use the PE plugin alongside other financial services plugins?**

Yes. The PE plugin coexists with other plugins in the Anthropic Financial Services Plugins pack. For example, the financial-analysis core plugin provides comparable company analysis and DCF modeling that complements the PE plugin's returns analysis and IC memo capabilities. Reference skills from other plugins by describing what you need: "Run a comparable company analysis for this target" activates the financial-analysis plugin, and you can feed those results into `/returns` or `/ic-memo`.

**Q: How do I share output with my team?**

1. **Copy and paste**: Claude's output is formatted markdown that pastes cleanly into Google Docs, Notion, or email.
2. **Export to file**: Ask Claude to save the output: "Save this IC memo as ic-memo-apex.md" creates a file you can share.
3. **Post to Slack**: If Slack is connected, "Post this screening summary to #deal-flow" shares it directly.
4. **Excel output**: For returns models and DD checklists, ask Claude to output as Excel: "Save the sensitivity tables as an Excel file."

**Q: I'm getting inconsistent results when I re-run the same analysis**

1. **Provide the same inputs**: If you describe the deal slightly differently, Claude may produce slightly different outputs. Pin the key numbers explicitly.
2. **Save fund criteria in CLAUDE.md**: Permanent criteria (revenue range, EBITDA floor, target IRR) should be in your `CLAUDE.md` so they don't vary between sessions.
3. **Reference specific prior output**: "Use the same assumptions from the returns analysis above" anchors Claude to a specific set of numbers.

**Q: Can the PE plugin handle non-US deals?**

Yes, with adjustments:

1. **Currency**: Specify the currency explicitly: "Revenue is EUR 35M, not USD." Claude adapts all calculations and comparisons to the stated currency.
2. **Accounting standards**: "The financials are prepared under IFRS, not US GAAP" adjusts how Claude interprets certain line items (lease accounting, revenue recognition).
3. **Tax and legal**: Specify jurisdiction: "This is a UK company -- the DD checklist should include HMRC tax considerations and UK employment law."
4. **Valuation context**: Multiples vary by geography. European mid-market multiples differ from US mid-market multiples. Provide comps or tell Claude the relevant market.

**Q: How does the plugin handle confidential deal information?**

The PE plugin processes data within your Claude session. The standard Claude data handling and confidentiality policies apply. For highly sensitive deal materials:

1. **Use local mode**: If available, run Claude in local processing mode for confidential deal data.
2. **Anonymize when possible**: "Screen this deal -- I'll call the company 'Project Atlas'" works fine for preliminary analysis.
3. **Check your organization's AI policy**: Many PE firms have specific policies about which deal information can be processed by AI tools. Follow your firm's guidelines.

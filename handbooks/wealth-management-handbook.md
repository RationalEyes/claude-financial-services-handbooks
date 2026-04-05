# Wealth Management Handbook

**The Definitive Guide to the Claude Cowork Wealth Management Plugin**

---

**Plugin Name:** wealth-management
**Version:** 0.1.0
**Author:** Anthropic FSI
**Description:** Wealth management and financial advisory tools: client reviews, financial planning, portfolio analysis, and client reporting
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

### What Is the Wealth Management Plugin?

The wealth management plugin transforms Claude into a specialized advisory assistant for wealth management professionals. It covers the full advisory lifecycle -- from preparing quarterly client reviews and generating compliant performance reports, to running tax-loss harvesting analyses, executing portfolio rebalancing workflows, building comprehensive financial plans, and creating personalized investment proposals for prospective clients. Rather than assembling these deliverables from scratch every time, the plugin provides structured workflows grounded in fiduciary best practices, compliance-aware output, and the precise quantitative rigor that wealth management demands.

This is an **add-on plugin** within the Anthropic Financial Services plugin pack, designed to complement the `financial-analysis` core plugin. When both plugins are installed, the wealth management plugin inherits MCP data connectivity and foundational analysis capabilities from financial-analysis. However, every skill and command in this plugin works standalone -- you can provide client data, holdings, and account details manually through conversation, and the analysis, workflows, and output quality are identical.

### Why Now: Market Dynamics Shaping Wealth Management

The advisory industry is entering a period of unprecedented change. The $84 trillion great wealth transfer -- as baby boomers pass assets to millennials and Gen Z -- is creating surging demand for comprehensive planning services, particularly around estate strategies, intergenerational wealth transitions, and goals-based investing for younger heirs with different risk preferences. At the same time, DOL fiduciary rule developments continue to push the industry toward greater fee transparency and documented suitability rationale, while SEC marketing rule changes now require that every performance claim in client-facing materials be substantiated and archived. Robo-advisor platforms have commoditized basic portfolio construction, forcing human advisors to differentiate on the planning, tax optimization, and behavioral coaching value that justifies their fees. This plugin is built for that competitive reality -- it accelerates the high-value advisory work (comprehensive plans, tax-aware rebalancing, personalized proposals) that robo-platforms cannot replicate, while producing the documented, compliance-ready output that regulators increasingly demand.

### Business Problems Solved

**For Senior Advisors and Partners:**
- **Client meeting preparation overhead**: Quarterly reviews require pulling data from custodians, building performance summaries, drafting talking points, and assembling action items. What takes 45-90 minutes per client today can be compressed to under 15 minutes. For a book of 80 households, that is 60-100 hours reclaimed per quarter.
- **Portfolio oversight at scale**: Monitoring allocation drift across dozens of accounts and hundreds of positions is tedious and error-prone. The plugin flags drift exceeding IPS thresholds across your entire book, prioritized by urgency and tax impact.
- **Proposal personalization vs. volume**: Creating a genuinely customized investment proposal for every prospect takes hours. The plugin generates personalized proposals that reference the prospect's specific goals, constraints, and competitive situation -- without the templated feel.
- **Compliance documentation burden**: Every recommendation needs a documented rationale. The plugin produces audit-ready output with IPS references, suitability rationale, and trade justifications built in.

**For Financial Planners:**
- **Comprehensive plan creation**: Building a financial plan with cash flow projections, retirement Monte Carlo analysis, education funding, estate planning, and insurance review takes 8-12 hours per client. The plugin structures the entire plan workflow and generates the quantitative projections, cutting creation time by 60-70%.
- **Retirement projection accuracy**: Running scenarios manually -- early retirement, market downturns, long-term care events, Social Security timing -- requires spreadsheet gymnastics. The plugin models all standard scenarios with Monte Carlo probability-of-success outputs.
- **Plan update velocity**: Annual plan reviews often lag because updating projections and rerunning scenarios is time-consuming. The plugin makes updates incremental and fast, keeping plans current.

**For Portfolio Managers:**
- **Rebalancing trade generation**: Analyzing drift across multi-account households, generating tax-aware trades, coordinating wash sale windows, and optimizing asset location takes significant analytical time. The plugin produces a complete rebalancing trade list with tax impact estimates in minutes.
- **Tax-loss harvesting identification**: Scanning taxable accounts for harvestable losses, finding suitable replacement securities, checking wash sale windows across all household accounts (including retirement accounts and DRIPs), and calculating tax savings estimates is a multi-step process that the plugin handles end to end.
- **Tax alpha documentation**: Quantifying the tax alpha delivered to clients -- harvested losses, avoided short-term gains, Roth conversion opportunities identified -- supports both client retention conversations and firm marketing.

**For Client Service Associates:**
- **Report generation consistency**: Client-facing performance reports need to be accurate, branded, compliant, and consistent across the entire book. The plugin generates reports in a standardized format with appropriate disclaimers, reducing review cycles.
- **Meeting preparation support**: Assembling the client context, performance data, allocation review, and talking points for advisor meetings is a daily task. The plugin packages all of this into a meeting-ready format.
- **Proposal assembly**: Drafting initial proposal content for advisor review reduces the turnaround from days to hours.

### Prerequisites

The wealth management plugin is an add-on within the Anthropic Financial Services plugin pack. Before installing, ensure you have:

- **Claude Cowork** desktop application or **Claude Code** CLI installed
- **financial-analysis core plugin** (recommended companion): Installing the financial-analysis plugin provides automatic MCP data connectivity (custodian feeds, market data, CRM) so Claude can pull client information directly. Without it, every workflow still functions -- you simply provide the data through conversation instead.

### Installation

**Cowork (recommended):** Open **Plugin Settings** in the Cowork desktop app, navigate to the **Anthropic Financial Services** plugin pack, find **Wealth Management**, and click **Install**. The plugin activates immediately.

**Claude Code CLI (alternative):** If you are using Claude Code in the terminal:

```bash
claude plugins add anthropics/financial-services-plugins wealth-management
```

> **Note:** The CLI command installs the wealth-management add-on from the Anthropic Financial Services plugin pack. If the financial-analysis companion plugin is not already present, you will be prompted to install it for full MCP data connectivity. You can skip this step and use the wealth management plugin standalone with manual data input.

### Quick Start Walkthrough

**Meet David Chen, CFP, CIMA.** David is a senior wealth advisor at a mid-size RIA with $320M in AUM across 85 households. He has a quarterly client review with the Henderson household ($4.2M AUM) in two days and a prospect meeting with a recently retired corporate executive on Friday. Here is how he uses the plugin for the first time.

**Step 1: Verify Installation**

Type `/help` in Claude and verify that wealth management commands appear. You should see:

- `/client-review`
- `/rebalance`
- `/tlh`
- `/client-report`
- `/proposal`
- `/financial-plan`

**Step 2: Prepare for the Henderson Quarterly Review**

David types:

```
/client-review Henderson
```

Claude loads the `client-review` skill and asks David to provide the Henderson household context. David responds:

```
The Henderson household:
- Robert Henderson (63) and Patricia Henderson (60)
- Accounts: Joint taxable ($1.8M), Robert Traditional IRA ($1.2M),
  Patricia Roth IRA ($620K), 529 Plan for grandson ($180K),
  Family Trust ($400K)
- Total AUM: $4.2M
- IPS: Moderate growth, 60/40 target, 5% rebalancing bands
- Life stage: Pre-retirement (Robert targeting retirement at 65)
- Last meeting: October 2025 — discussed Roth conversion strategy
  and updated estate documents
- Outstanding action items: Roth conversion analysis, LTC insurance quote
```

Claude generates a complete meeting package: performance summary across all five accounts with benchmark comparison, allocation drift analysis (US equities are 4.2% overweight, bonds 3.8% underweight -- approaching the rebalancing threshold), talking points organized by agenda section, proactive recommendations (Roth conversion window before Robert's Social Security starts, tax-loss harvesting opportunity in the taxable account), and a list of action items to discuss.

**Step 3: Run a Quick Tax-Loss Harvesting Scan**

Before the meeting, David wants to check for harvestable losses in the Henderson taxable account:

```
/tlh Henderson taxable account
```

Claude identifies three positions with unrealized losses totaling $47,200, suggests replacement securities for each (maintaining asset class exposure while avoiding wash sale issues), calculates estimated tax savings of $16,520 at a 35% marginal rate, and flags that the DRIP on one position needs to be paused to avoid triggering a wash sale.

**Step 4: Explore Skills**

Skills activate automatically based on conversation context. David asks:

```
Robert Henderson is considering retiring at 63 instead of 65.
What would that mean for their plan?
```

Claude loads the `financial-plan` skill and walks David through the impact: two fewer years of accumulation, two additional years of spending before Social Security, higher healthcare costs (pre-Medicare), and the effect on Monte Carlo probability of success. It models the early retirement scenario alongside the base case.

### Component Architecture

The wealth management plugin provides two component types -- Commands and Skills -- plus inherited MCP data connectivity from the financial-analysis companion plugin.

**1. Commands (User-Triggered Actions)**

Commands are explicit actions invoked with a slash prefix. Each command follows a structured workflow -- gathering inputs, applying domain knowledge, and producing a specific deliverable. The plugin includes six commands covering the core advisory workflows.

**2. Skills (Background Knowledge)**

Skills are specialized knowledge packages that Claude loads automatically based on conversation context. When you discuss tax-loss harvesting, the `tax-loss-harvesting` skill activates. When you mention a client review, the `client-review` skill loads. Skills provide workflows, frameworks, calculation methodologies, compliance considerations, and best practices. You never invoke a skill explicitly -- they work in the background to make Claude deeply knowledgeable about wealth management.

**Inherited MCP Connectivity**

The wealth management plugin does not define its own MCP servers. When the financial-analysis companion plugin is installed alongside it, the wealth management plugin inherits those MCP server connections, enabling Claude to pull real portfolio data, market information, and client records rather than relying solely on manual input. See Part IV for details.

---

## Part II: Commands Reference

### Overview of Commands

The wealth management plugin includes six commands, each designed for a core advisory workflow. Version 0.1.0 provides the following:

| Command | Primary Use Case | Typical Output |
|---------|-----------------|----------------|
| `/client-review` | Prep for quarterly or annual client meetings | Meeting package with performance, allocation, talking points, and action items |
| `/rebalance` | Analyze drift and generate rebalancing trades | Drift analysis, tax-aware trade list, asset location review |
| `/tlh` | Identify tax-loss harvesting opportunities | Harvest candidate list, replacement securities, wash sale tracking, tax savings estimate |
| `/client-report` | Generate client-facing performance reports | Branded report with returns, allocation, commentary, and disclosures |
| `/proposal` | Create investment proposals for prospects | Personalized proposal with strategy, projections, fees, and onboarding plan |
| `/financial-plan` | Build or update a comprehensive financial plan | Full plan with cash flow, retirement, education, estate, and scenario analysis |

---

### Command: `/client-review`

**Syntax:** `/client-review [client name]`

**Description:** Prepare a complete client meeting package with performance summary, allocation analysis, talking points, proactive recommendations, and action items. Use before quarterly reviews, annual checkups, or ad-hoc client meetings.

**What It Produces:**
- Client context summary (household, accounts, IPS, life stage)
- Performance table with benchmark comparison (QTD, YTD, 1-year, 3-year, since inception)
- Performance attribution (top contributors and detractors)
- Allocation review (current vs. target with drift flags)
- Structured meeting agenda with time estimates
- Proactive recommendations (rebalancing, TLH, Roth conversion, insurance, estate)
- Action items with owners and deadlines

**Required Inputs:**
1. **Client name** and household members
2. **Account details**: Types, balances, holdings
3. **IPS parameters**: Target allocation, risk tolerance, rebalancing thresholds
4. **Meeting context**: Last meeting date, outstanding action items

**Business Scenario Walkthrough:**

**Scenario:** Sarah Kim is a financial advisor preparing for an annual review with the Patel household ($2.8M AUM). The Patels are a dual-income couple in their mid-40s focused on retirement accumulation and education funding for two children.

**Step 1:** Sarah runs:
```
/client-review Patel
```

**Step 2:** Claude prompts for household context. Sarah provides:
```
Amit Patel (46) and Priya Patel (44)
Children: Rohan (14), Ananya (11)
Accounts:
- Joint taxable: $680K (index funds + individual stocks)
- Amit 401(k): $920K (target-date fund)
- Priya 401(k): $540K (diversified ETF portfolio)
- Amit Roth IRA: $310K
- Priya Roth IRA: $180K
- 529 Rohan: $95K
- 529 Ananya: $75K
Total AUM: $2.8M
IPS: Growth-oriented, 75/25 equity-bond, ±5% rebalancing bands
Risk tolerance: Moderately aggressive
Last meeting: January 2026 — discussed increasing 401(k) contributions
Outstanding: Priya considering job change — need to discuss 401(k) rollover
```

**Step 3:** Claude generates the meeting package:

**Performance Summary:**

| | QTD | YTD | 1-Year | 3-Year Ann. | Since Inception |
|---|-----|-----|--------|-------------|----------------|
| Household Portfolio | +3.2% | +3.2% | +14.8% | +9.1% | +8.7% |
| Blended Benchmark (75/25) | +2.9% | +2.9% | +13.5% | +8.4% | +8.1% |
| Alpha | +0.3% | +0.3% | +1.3% | +0.7% | +0.6% |

**Top Contributors:** NVDA position in taxable account (+42% YTD), international developed allocation outperforming.
**Top Detractors:** Small-cap value underperforming large growth, bond allocation dragged by rate expectations.

**Allocation Review:**

| Asset Class | Target | Current | Drift | Action Needed |
|------------|--------|---------|-------|---------------|
| US Large Cap | 35% | 38.2% | +3.2% | Monitor |
| US Small/Mid | 15% | 12.8% | -2.2% | Monitor |
| International Dev | 15% | 14.1% | -0.9% | OK |
| Emerging Markets | 10% | 9.4% | -0.6% | OK |
| Fixed Income | 20% | 19.8% | -0.2% | OK |
| Alternatives | 5% | 5.7% | +0.7% | OK |

No positions exceed the 5% rebalancing threshold. The US Large Cap overweight at 3.2% warrants monitoring -- one more strong quarter could trigger a rebalance.

**Meeting Agenda:**
1. Market overview and portfolio performance (5 min)
2. Allocation review -- approaching rebalance threshold (5 min)
3. Priya's potential job change -- 401(k) rollover options and timing (10 min)
4. Education funding check: Rohan is 4 years from college (5 min)
5. Tax planning: year-end considerations, Roth conversion opportunity (5 min)
6. Action items and next meeting (5 min)

**Proactive Recommendations:**
- Consider Roth conversion of a portion of Amit's traditional IRA while both spouses are still working (higher tax bracket but Roth growth is tax-free)
- Rohan's 529 should shift to a more conservative allocation -- college start is only 4 years out
- If Priya changes jobs, roll the 401(k) to an IRA for better investment options and consolidation

**Step 4:** Sarah reviews the package. She adjusts the talking points to lead with Priya's job change (that is what the Patels care about most right now) and adds a note about updating beneficiary designations. Total preparation time: 12 minutes instead of 50 minutes.

**Pro Tips:**
- Run `/client-review` the day before the meeting so you have time to review and customize the output.
- If the client has a concentrated stock position, mention it in the context -- Claude will flag it in recommendations.
- Pair with `/tlh` for taxable accounts before year-end meetings.
- After the meeting, update the outstanding action items so the next review starts where you left off.

---

### Command: `/rebalance`

**Syntax:** `/rebalance [client name or account]`

**Description:** Analyze allocation drift across accounts and generate tax-aware rebalancing trade recommendations. Considers IPS targets, tax implications, wash sale rules, asset location optimization, and transaction costs.

**What It Produces:**
- Drift analysis table (current vs. target per asset class)
- Tax-aware trade list prioritized by account type (tax-advantaged first)
- Asset location review and optimization suggestions
- Tax impact summary (estimated realized gains/losses)
- Before/after allocation comparison
- Implementation notes and compliance documentation

**Business Scenario Walkthrough:**

**Scenario:** Michael Torres manages a $6.1M multi-account household for the Nakamura family. After a strong equity run, the portfolio has drifted significantly from IPS targets.

**Step 1:** Michael runs:
```
/rebalance Nakamura
```

**Step 2:** He provides the portfolio details including all accounts, current holdings, cost basis for taxable positions, and the IPS targets (55/35/10 equity/bonds/alternatives with 4% bands).

**Step 3:** Claude generates the drift analysis:

| Asset Class | Target | Current | Drift | $ Over/(Under) |
|------------|--------|---------|-------|----------------|
| US Large Cap Equity | 25% | 31.2% | +6.2% | +$378,200 |
| US Small/Mid Cap | 10% | 11.8% | +1.8% | +$109,800 |
| International Developed | 12% | 10.1% | -1.9% | ($115,900) |
| Emerging Markets | 8% | 6.4% | -1.6% | ($97,600) |
| Investment Grade Bonds | 25% | 21.3% | -3.7% | ($225,700) |
| High Yield / Credit | 5% | 4.8% | -0.2% | ($12,200) |
| TIPS | 5% | 4.2% | -0.8% | ($48,800) |
| Alternatives | 10% | 10.2% | +0.2% | $12,200 |

**Trade Recommendations (Tax-Aware):**

| Priority | Account | Action | Security | Amount | Reason | Tax Impact |
|----------|---------|--------|----------|--------|--------|-----------|
| 1 | Ken IRA | Sell | VTI | $185,000 | Reduce US LC overweight | None (tax-deferred) |
| 2 | Ken IRA | Buy | VXUS | $115,900 | Increase intl developed | None |
| 3 | Ken IRA | Buy | BND | $69,100 | Increase IG bonds | None |
| 4 | Yuki Roth | Sell | SCHG | $95,000 | Reduce US LC overweight | None (Roth) |
| 5 | Yuki Roth | Buy | VWO | $95,000 | Increase EM exposure | None |
| 6 | Joint Taxable | Sell | AAPL | $98,200 | Reduce concentrated position | LT gain: $62,400 |
| 7 | Joint Taxable | Buy | VTIP | $48,800 | Increase TIPS allocation | N/A |
| 8 | Joint Taxable | Buy | AGG | $49,400 | Increase IG bonds | N/A |

**Summary:** 75% of rebalancing trades execute in tax-advantaged accounts with zero tax impact. The one taxable sale (AAPL) generates a long-term capital gain of $62,400, which can be partially offset by $18,300 in harvestable losses identified in the taxable account.

**Pro Tips:**
- Always provide cost basis for taxable accounts -- without it, Claude cannot estimate tax impact.
- Run `/rebalance` before `/tlh` to identify if rebalancing trades can double as tax-loss harvesting opportunities.
- Consider pending cash flows. If the client has a $200K IRA rollover incoming next month, you may want to wait and deploy that cash into underweight asset classes instead of selling overweight positions.
- Check for client-specific restrictions (ESG exclusions, concentrated stock with lockup, company stock with Rule 144 restrictions) and mention them in the input.

---

### Command: `/tlh`

**Syntax:** `/tlh [client name or account]`

**Description:** Scan taxable accounts for tax-loss harvesting opportunities. Identifies positions with unrealized losses, suggests replacement securities that maintain market exposure while avoiding wash sale violations, and calculates estimated tax savings.

**What It Produces:**
- Harvest candidate list ranked by tax benefit
- Gain/loss budget with YTD realized activity
- Replacement security recommendations with tracking error assessment
- Wash sale window analysis across all household accounts
- Execution plan with trade detail
- Post-harvest tracking schedule
- Tax savings estimate at the client's marginal rate

**Business Scenario Walkthrough:**

**Scenario:** It is early December and Lisa Park, a portfolio manager at a multi-family office, is running year-end tax-loss harvesting across her book. She starts with the Whitfield family ($8.4M, three generations of wealth).

**Step 1:** Lisa runs:
```
/tlh Whitfield taxable accounts
```

**Step 2:** She provides the taxable account holdings with cost basis, the household's YTD realized gains ($127,400 in long-term gains from earlier rebalancing), and the family's marginal tax rates (37% federal + 3.8% NIIT + 5.75% state = 46.55% on short-term, 23.8% federal + 5.75% state = 29.55% on long-term).

**Step 3:** Claude generates the analysis:

**Harvest Candidates:**

| Security | Cost Basis | Current Value | Unrealized Loss | Holding Period | % Loss |
|----------|-----------|---------------|-----------------|---------------|--------|
| iShares MSCI EAFE (EFA) | $342,000 | $298,600 | ($43,400) | LT | -12.7% |
| Vanguard Small Cap (VB) | $186,500 | $164,200 | ($22,300) | LT | -12.0% |
| Schwab US REIT (SCHH) | $125,000 | $108,700 | ($16,300) | ST | -13.0% |
| iShares EM (EEM) | $215,000 | $201,800 | ($13,200) | LT | -6.1% |
| **Total** | | | **($95,200)** | | |

**Gain/Loss Budget:**

| Category | Amount |
|----------|--------|
| Realized long-term gains YTD | $127,400 |
| Realized short-term gains YTD | $0 |
| Realized losses YTD | ($31,600) |
| Net gain position | $95,800 |
| **Harvesting target** | **$95,200** |

Harvesting all candidates would nearly zero out the net gain position, saving an estimated $28,131 in taxes on the long-term losses ($79,200 x 29.55%) plus $7,586 on the short-term REIT loss ($16,300 x 46.55%), for a total estimated tax savings of **$35,717**.

**Replacement Securities:**

| Sell | Replace With | Rationale | Tracking Error |
|------|-------------|-----------|---------------|
| EFA (MSCI EAFE) | IEFA (iShares Core MSCI EAFE) | Same index, different fund family, lower ER | Minimal |
| VB (Vanguard Small Cap) | SCHA (Schwab US Small Cap) | Similar CRSP vs. Dow Jones index, different provider | Low |
| SCHH (Schwab REIT) | VNQ (Vanguard REIT) | Same sector, different index methodology | Low |
| EEM (iShares EM) | VWO (Vanguard FTSE EM) | MSCI vs. FTSE EM index, different provider | Moderate (FTSE includes South Korea) |

**Wash Sale Check:**

| Security | 30-Day Lookback Clear? | DRIP Active? | Other Accounts? | Risk |
|----------|----------------------|-------------|-----------------|------|
| EFA | Yes | No | Not held in IRAs | Clear |
| VB | Yes | No | Held in George Sr. IRA | **Review** |
| SCHH | Yes | Yes -- **pause DRIP** | Not held elsewhere | Action needed |
| EEM | Yes | No | Not held elsewhere | Clear |

**Alert:** VB is also held in George Sr.'s traditional IRA. If the IRA buys VB within 30 days of selling in taxable, the wash sale rule applies. Recommendation: use SCHA in the IRA as well, or coordinate timing.

**Alert:** SCHH has an active DRIP. Pause the dividend reinvestment plan before executing the harvest to avoid an automatic repurchase triggering a wash sale.

**Pro Tips:**
- Run TLH scans quarterly, not just at year-end. Opportunities exist throughout the year, and spreading harvests across quarters reduces execution risk.
- Always provide the full household account list, including retirement accounts and spouse accounts. Wash sale rules apply across the entire household.
- For clients with carryforward losses from prior years, harvesting additional losses may have limited immediate benefit. Check the tax return.
- Remember the cost basis step-down: harvesting resets cost basis, so you will pay more tax on the replacement security when eventually sold. The benefit is the time value of the tax deferral, not permanent tax elimination. For most clients, that time value is significant.

---

### Command: `/client-report`

**Syntax:** `/client-report [client name] [period, e.g., Q4 2025]`

**Description:** Generate a professional, client-facing performance report with household-level and account-level returns, allocation breakdowns, holdings detail, market commentary, activity summary, and planning notes. Suitable for quarterly or annual distribution.

**What It Produces:**
- Cover page with client name, period, and firm branding
- Executive summary (1 page)
- Performance summary with benchmark comparison (household and by account)
- Allocation overview with visual representation
- Holdings detail
- Market commentary tailored to client sophistication level
- Activity summary (trades, contributions, withdrawals, dividends, fees)
- Planning notes and progress toward goals
- Disclosures and disclaimers

**Business Scenario Walkthrough:**

**Scenario:** Jennifer Walsh runs client reporting for a 12-advisor RIA. She needs to generate Q1 2026 reports for 200+ households before the reporting deadline.

**Step 1:** She runs the command for the first household:
```
/client-report Morrison Q1 2026
```

**Step 2:** Claude prompts for the Morrison household details. Jennifer provides account data, benchmark selection (60/40 blend per IPS), and notes that the Morrisons prefer a concise executive summary -- they do not need holdings-level detail.

**Step 3:** Claude generates a complete report:

**Performance Summary:**

| | QTD | YTD | 1-Year | 3-Year Ann. | 5-Year Ann. | ITD Ann. |
|---|-----|-----|--------|-------------|-------------|----------|
| Portfolio | +2.8% | +2.8% | +11.4% | +7.9% | +8.2% | +7.6% |
| Benchmark (60/40) | +2.4% | +2.4% | +10.1% | +7.2% | +7.5% | +7.0% |
| +/- | +0.4% | +0.4% | +1.3% | +0.7% | +0.7% | +0.6% |

**By Account:**

| Account | Type | Value | QTD | YTD | vs. Benchmark |
|---------|------|-------|-----|-----|---------------|
| Joint Taxable | Brokerage | $1,420,000 | +3.1% | +3.1% | +0.7% |
| James IRA | Traditional | $890,000 | +2.6% | +2.6% | +0.2% |
| Ellen Roth | Roth IRA | $445,000 | +3.4% | +3.4% | +1.0% |
| 529 Plan | Education | $162,000 | +1.8% | +1.8% | -0.6% |
| **Total** | | **$2,917,000** | **+2.8%** | **+2.8%** | **+0.4%** |

**Market Commentary** (tailored for moderate sophistication):
> Equity markets continued their advance in Q1, supported by resilient corporate earnings and moderating inflation. International markets outperformed domestic indices for the second consecutive quarter. Your portfolio benefited from its diversified international allocation, which contributed approximately 40 basis points of the outperformance versus the benchmark. Fixed income stabilized as the rate environment became more predictable, and your bond allocation provided steady income with modest price appreciation.

**Planning Notes:**
- Retirement goal: On track. Current portfolio value is 4% ahead of the projected glide path.
- 529 plan: $162K toward $200K target for college start in 2029. Monthly contributions of $800 keep this on pace.
- Action items: Annual IPS review scheduled for June meeting. Consider tax-loss harvesting in taxable account (two candidates identified with combined $12,400 in unrealized losses).

**Report includes** firm-standard disclosures: past performance disclaimer, fee disclosure, benchmark definition, and risk factors.

**Pro Tips:**
- Set up a standard report template per client segment (UHNW, HNW, mass affluent, retirement) and reference it consistently.
- Performance must be calculated net of fees unless compliance specifically requires gross. Clients care about what they actually earned.
- Match the detail level to the client. Some want every holding and every trade. Others want a one-page summary. Note this preference in the client context.
- Use the benchmark from the IPS, not whatever makes performance look best. Clients and regulators notice.

---

### Command: `/proposal`

**Syntax:** `/proposal [prospect name]`

**Description:** Create a personalized investment proposal for a prospective client, covering your firm's approach, the proposed investment strategy, expected outcomes with Monte Carlo projections, fee structure, and an onboarding plan.

**What It Produces:**
- About the Firm section (philosophy, team, service model)
- Prospect needs summary (demonstrating you listened)
- Proposed asset allocation with rationale per asset class
- Expected outcomes with scenario analysis (conservative, moderate, optimistic)
- Monte Carlo probability of meeting goals
- Risk metrics (max drawdown, standard deviation, Sharpe ratio)
- Fee structure with total all-in cost
- Getting started / transition plan
- One-page executive summary for follow-up

**Business Scenario Walkthrough:**

**Scenario:** David Chen (from our Quick Start walkthrough) has a prospect meeting with Margaret Liu, a recently retired corporate CFO with $5.8M in investable assets. Margaret is interviewing three advisors and has stated she wants capital preservation with moderate growth, tax efficiency, and regular income to supplement her pension.

**Step 1:** David runs:
```
/proposal Margaret Liu
```

**Step 2:** He provides the prospect profile:
```
Margaret Liu, 62, recently retired CFO
Assets: $5.8M total
- $2.1M in former employer 401(k) (large-cap growth tilt, company stock $380K)
- $1.4M in IRA (rollover from prior employer)
- $1.2M in joint taxable account (muni bonds + dividend stocks)
- $680K in Roth IRA
- $420K in cash/money market
Risk tolerance: Moderate-conservative
Goals: $180K/year retirement income (today's dollars), preserve principal
  for estate, fund two grandchildren's education
Pension: $65K/year, no COLA
Social Security: Plans to start at 67 ($38,400/year estimated)
Concerns: Concentrated company stock, tax efficiency,
  outliving money (both parents lived past 90)
Competing with: Large wirehouse advisor and a robo-advisor platform
```

**Step 3:** Claude generates a personalized proposal:

**Understanding Your Needs:**
> You have built significant wealth through a successful career in corporate finance. Now that you have transitioned to retirement, your priorities have shifted from accumulation to income generation, tax efficiency, and wealth preservation. With both parents living past 90, planning for a 30+ year retirement is prudent. Your concentrated company stock position ($380K, 6.6% of portfolio) represents a risk that should be addressed. We understand you are evaluating multiple advisory options, and we are confident our approach to goals-based planning, tax-aware portfolio management, and personalized service will demonstrate the value of working with a dedicated advisor.

**Proposed Asset Allocation:**

| Asset Class | Allocation | Vehicle | Rationale |
|------------|-----------|---------|-----------|
| US Large Cap | 20% | VTI, individual holdings | Core equity growth, diversified |
| US Dividend/Value | 10% | VYM, SCHD | Income generation, lower volatility |
| International Developed | 10% | VXUS | Geographic diversification |
| Emerging Markets | 5% | VWO | Long-term growth, diversification |
| Investment Grade Bonds | 20% | BND, individual bonds | Stability, income, rate environment |
| Municipal Bonds | 10% | VTEB, state-specific munis | Tax-efficient income in taxable account |
| TIPS | 5% | VTIP | Inflation protection for 30-year horizon |
| Real Estate (REITs) | 5% | VNQ | Income, inflation hedge |
| Alternatives | 5% | Multi-strategy fund | Diversification, downside protection |
| Cash / Short-term | 10% | Money market, T-bills | Liquidity buffer (2+ years expenses) |

**Expected Outcomes:**

| Scenario | Probability | Portfolio at Age 75 | Portfolio at Age 90 | Income Sustained? |
|----------|-----------|-------------------|--------------------|-------------------|
| Optimistic (75th pctile) | 25% | $7.2M | $5.8M | Yes, with surplus |
| Moderate (50th pctile) | 50% | $5.9M | $3.1M | Yes |
| Conservative (25th pctile) | 25% | $4.8M | $1.2M | Yes, reduced buffer |
| Stress (10th pctile) | 10% | $4.1M | Depleted at ~88 | Partial risk |

**Monte Carlo Analysis:** Based on 10,000 simulations using historical return distributions, the proposed allocation has an **89% probability** of sustaining $180K/year (inflation-adjusted) through age 95. The primary risk factor is a severe market downturn in the first 5 years of retirement (sequence-of-returns risk), which is mitigated by the 2-year cash buffer and the conservative withdrawal rate of 3.1%.

**Concentrated Stock Strategy:** We recommend a systematic diversification plan for the $380K company stock position over 18-24 months using a combination of staged sales, charitable giving of appreciated shares, and potentially an exchange fund if available. This reduces single-stock risk while managing the tax impact across multiple tax years.

**Fee Structure:**

| AUM Tier | Annual Fee |
|----------|-----------|
| First $2M | 0.85% |
| $2M - $5M | 0.65% |
| Over $5M | 0.50% |
| **Blended rate on $5.8M** | **0.65% ($37,700/year)** |

Underlying fund expenses average 0.06% (index ETFs). Total all-in cost: approximately **0.71%**, compared to industry average of 1.0-1.25% for comparable advisory services.

**Pro Tips:**
- Reference the prospect's specific situation throughout the proposal. "A retiree with your profile" is generic. "With your $65K pension, $38K Social Security, and $180K spending target, the portfolio only needs to generate $76,600 per year" is personalized.
- If competing with a robo-advisor, emphasize the planning value: tax-loss harvesting, Roth conversion analysis, Social Security optimization, estate coordination, and behavioral coaching during downturns. These are worth multiples of the fee difference.
- Follow up within 48 hours with the proposal and a clear next step. The transition plan matters -- clients fear the disruption of switching, so spell out exactly what happens in the first 90 days.

---

### Command: `/financial-plan`

**Syntax:** `/financial-plan [client name]`

**Description:** Build or update a comprehensive financial plan covering retirement projections with Monte Carlo analysis, education funding, estate planning, cash flow modeling, insurance review, and scenario analysis. Use for new client onboarding, annual plan reviews, or what-if modeling.

**What It Produces:**
- Client profile and assumptions summary
- Cash flow analysis (annual projections through retirement and beyond)
- Retirement projections with Monte Carlo probability of success
- Goal-specific analyses (education, estate, risk management)
- Scenario modeling (early retirement, market downturn, long-term care, longevity)
- Prioritized action items
- Plan document (15-25 pages with charts and tables)

**Business Scenario Walkthrough:**

**Scenario:** Angela Rivera is building a financial plan for the Kim household. James Kim (52) and Susan Kim (49) want to know if they can retire at 60 and 57, respectively, and fund their daughter's graduate school.

**Step 1:** Angela runs:
```
/financial-plan Kim
```

**Step 2:** She provides comprehensive household data: income ($385K combined), expenses ($14,200/month), all account balances ($3.4M total), Social Security estimates, mortgage ($320K remaining, 3.25%, 18 years left), insurance coverages, and estate documents.

**Step 3:** Claude generates the plan:

**Cash Flow Analysis (Selected Years):**

| Year | James Age | Gross Income | Taxes | Living Expenses | Savings | Net Cash Flow |
|------|-----------|-------------|-------|-----------------|---------|--------------|
| 2026 | 52 | $385,000 | $98,400 | $170,400 | $96,200 | +$20,000 |
| 2030 | 56 | $425,000 | $112,300 | $186,700 | $106,000 | +$20,000 |
| 2034 | 60 | Retire | $42,100 | $204,200 | $0 | ($186,300) |
| 2040 | 66 | SS starts | $38,600 | $230,100 | $0 | ($126,800) |
| 2050 | 76 | SS + RMDs | $52,400 | $269,500 | $0 | ($94,200) |

**Retirement Projection:**
- Current portfolio: $3.4M
- Projected portfolio at retirement (age 60): $4.9M (assuming 7% average return, continued savings)
- Annual spending need in retirement: $204,200 (today's $170,400 inflated at 2.5%)
- Social Security combined (starting at 67 and 64): $68,400/year
- Portfolio must generate: $135,800/year initially, declining to $94,200 after Social Security
- Initial withdrawal rate: 2.8% (conservative)

**Monte Carlo Results:**

| Scenario | Probability of Success through Age 95 |
|----------|---------------------------------------|
| Base case (retire 60/57) | **91%** |
| Retire 2 years early (58/55) | 82% |
| 20% market drop in Year 1 of retirement | 84% |
| Higher spending (+20%) | 74% |
| One spouse lives to 100 | 87% |
| Long-term care event (3 years, $120K/year) | 79% |

**Education Funding:**
- Daughter's graduate school: Estimated $180K for 2-year MBA program starting 2029
- Current 529 balance: $62K
- Required monthly savings to reach goal: $2,400/month for 3 years
- Recommendation: Fund from taxable account rather than 529 (MBA may not qualify for all states' 529 benefits; evaluate specific program eligibility)

**Estate Planning:**
- Current estate value: $4.8M (including home and retirement accounts)
- Projected estate at age 90: $3.1M - $5.8M depending on scenario
- Federal estate tax exposure: None under current exemption ($13.61M per person)
- State estate tax: Check state-specific thresholds
- Action needed: Update beneficiary designations on Roth IRAs (still list parents, not spouse/daughter)

**Prioritized Recommendations:**
1. **Increase Roth contributions**: Max out both backdoor Roth IRAs ($7,000 each) -- tax-free income in retirement
2. **Fix beneficiary designations**: Update Roth IRAs immediately (high urgency, zero cost)
3. **Begin Roth conversion strategy at retirement**: Before Social Security starts at 67, there is a low-income window ideal for converting traditional IRA to Roth
4. **Long-term care insurance**: Obtain quotes now (ages 52/49) -- premiums increase significantly after 55
5. **Graduate school funding plan**: Begin $2,400/month savings to taxable account earmarked for MBA

**Pro Tips:**
- Be conservative with return assumptions. Using 10% equity returns feels good but gives false confidence. Use 6-7% nominal for a diversified portfolio (4-5% real after inflation).
- Social Security timing is one of the biggest levers in any plan. Always model ages 62, 67, and 70. Delaying from 67 to 70 increases the benefit by 24% -- that is a guaranteed 8% annual return for 3 years.
- Stress-test every plan. A plan that works in the base case but fails in a moderate downturn is not a good plan. The long-term care scenario is the one most clients ignore and the one most likely to derail a plan.
- Revisit the plan annually or after any major life event (job change, inheritance, health event, divorce, new grandchild). Plans are living documents.

---

## Part III: Skills Deep Dive

### Overview of Skills

The wealth management plugin includes six skills, each providing deep domain knowledge for a specific advisory workflow. Skills activate automatically when conversation context matches their trigger conditions -- you never need to invoke them directly.

| Skill | Trigger Context | Expertise Provided |
|-------|----------------|-------------------|
| `client-review` | "client review," "meeting prep," "quarterly review," "prep for [client]" | Meeting preparation workflow, performance analysis, talking points, recommendations |
| `tax-loss-harvesting` | "tax-loss harvesting," "TLH," "harvest losses," "unrealized losses," "year-end tax" | Loss identification, replacement securities, wash sale management, tax savings |
| `client-report` | "client report," "performance report," "quarterly report," "client statement" | Report generation workflow, compliance, branding, commentary |
| `portfolio-rebalance` | "rebalance," "portfolio drift," "allocation check," "out of balance" | Drift analysis, tax-aware trading, asset location optimization |
| `investment-proposal` | "investment proposal," "prospect presentation," "pitch new client," "new client" | Proposal creation, strategy presentation, fee structure, onboarding |
| `financial-plan` | "financial plan," "retirement plan," "can I retire," "estate plan," "cash flow" | Comprehensive planning, Monte Carlo analysis, goal funding, scenario modeling |

---

### Skill: Client Review

**When It Activates:** This skill loads when you mention client reviews, meeting preparation, quarterly reviews, or say "prep for [client name]." It provides the complete framework for building a client meeting package.

**What It Knows:**
- How to structure a client context summary (household, accounts, IPS, life stage, history)
- Performance calculation and presentation (multi-period, benchmark comparison, attribution)
- Allocation drift analysis against IPS targets with threshold flags
- Meeting agenda construction with time estimates
- Proactive recommendation generation (rebalancing, TLH, Roth conversion, insurance, estate)
- Action item tracking with owners and deadlines

**Full Scenario -- Annual Review for a Pre-Retiree Couple:**

You are preparing for the Bergman annual review. You tell Claude:

```
I need to prep for the Bergman annual review. Richard (64) is retiring in
June. Carol (61) plans to work until 63. They have $5.1M across six accounts.
Their IPS is moderate (55/40/5 equity/bonds/alt) with a 4% rebalancing band.
Last meeting we discussed the retirement transition plan, Social Security
timing, and Medicare enrollment.
```

Claude loads the `client-review` skill and generates:

**Performance Attribution Detail:**
- Portfolio returned +12.1% vs. +10.8% benchmark (55/40/5 blend)
- Alpha of +1.3% driven primarily by international equity overweight (+0.6%) and individual bond selection (+0.5%)
- Top contributor: International developed allocation (VXUS, +18.2%)
- Top detractor: TIPS allocation (VTIP, +1.2% vs. +3.1% for nominal bonds)

**Proactive Recommendations for the Bergman Meeting:**
1. **Retirement transition portfolio**: Shift from 55/40/5 to 45/45/10 by June. Begin reducing equity exposure in Q1 and Q2. Execute primarily in IRAs to avoid tax events.
2. **Cash reserve establishment**: Build a 2-year expense buffer ($320K) in money market by retirement date. Fund from bond maturities and new contributions.
3. **Social Security strategy**: Richard should delay to 70 (increase from $34,800 to $43,200/year). Carol should file at 63 ($24,600/year) to bridge the income gap. Net benefit of delay: $8,400/year guaranteed increase for Richard.
4. **Medicare enrollment**: Richard qualifies in June (turns 65). Deadline is 3 months before 65th birthday. Confirm enrollment to avoid late penalties.
5. **Roth conversion window**: Between Richard's retirement (June) and Social Security start (age 70), household income drops significantly. This creates a 6-year window for Roth conversions at lower tax brackets. Model conversion amounts.

**Edge Cases:**

- **Client has multiple advisors**: If the household splits assets across advisors, Claude will note that performance and allocation analysis may be incomplete and recommend requesting a consolidated view.
- **IPS is outdated**: If the last IPS review was more than two years ago or the client's circumstances have changed significantly (retirement, inheritance, divorce), Claude flags the need for an IPS update before the meeting.
- **Negative performance period**: Claude does not spin poor performance. It addresses it directly with attribution (what went wrong, why, and what is being done about it) and frames it in the context of long-term plan progress.
- **Client going through a life event**: If you mention a divorce, job loss, health event, or inheritance, Claude shifts the meeting agenda to prioritize the event and its financial implications over routine performance review.
- **No benchmark defined**: Claude will ask for the benchmark from the IPS. If none exists, it recommends establishing one and uses a proxy (e.g., 60/40 for moderate portfolios) with a note that a formal benchmark should be documented.

---

### Skill: Tax-Loss Harvesting

**When It Activates:** Triggers on "tax-loss harvesting," "TLH," "harvest losses," "tax losses," "unrealized losses," or "year-end tax planning."

**What It Knows:**
- Loss candidate identification with prioritization (absolute loss, short-term vs. long-term, percentage loss)
- Gain/loss budget calculation (YTD realized, carryforwards, target harvesting amount)
- Replacement security selection (same exposure, different index/fund family, not substantially identical)
- Wash sale rule management (30-day lookback, 30-day forward, all household accounts, DRIPs)
- Tax savings estimation by rate bracket (ordinary income for short-term, capital gains for long-term, $3,000 net loss deduction)
- Post-harvest tracking (swap-back timing, cost basis updates, tax reporting documentation)

**Full Scenario -- Mid-Year Opportunistic Harvest:**

A sharp market correction in September created harvesting opportunities you want to capture before recovery. You tell Claude:

```
Markets are down 12% this month. I want to scan the Rodriguez taxable
accounts for TLH opportunities. They have $3.2M across two taxable
accounts -- a joint account and Maria's individual account. Their marginal
rate is 40.8% combined (federal + state). YTD they have $34,000 in
realized long-term gains from rebalancing in April. No carryforward losses.
DRIP is active on three positions.
```

Claude loads the `tax-loss-harvesting` skill and produces:

**Harvest Candidates (Sorted by Tax Benefit):**

| # | Account | Security | Cost Basis | Current Value | Loss | Period | Est. Tax Savings |
|---|---------|----------|-----------|---------------|------|--------|-----------------|
| 1 | Joint | Vanguard Growth (VUG) | $285,000 | $241,200 | ($43,800) | LT | $12,953 |
| 2 | Joint | iShares Russell 2000 (IWM) | $142,000 | $118,600 | ($23,400) | LT | $6,915 |
| 3 | Maria Indiv | Schwab Intl Equity (SCHF) | $196,000 | $178,400 | ($17,600) | LT | $5,203 |
| 4 | Joint | Apple (AAPL) | $48,200 | $41,800 | ($6,400) | ST | $2,611 |
| 5 | Maria Indiv | iShares TIPS (TIP) | $88,000 | $83,200 | ($4,800) | LT | $1,419 |
| **Total** | | | | | **($96,000)** | | **$29,101** |

**Gain/Loss Budget After Harvest:**

| Category | Before Harvest | After Harvest |
|----------|---------------|--------------|
| Realized LT gains | $34,000 | $34,000 |
| Realized LT losses | $0 | ($89,600) |
| Realized ST losses | $0 | ($6,400) |
| Net position | $34,000 gain | ($62,000) loss |
| Carryforward to next year | $0 | ($59,000) |

The harvest generates $96,000 in realized losses. After offsetting the $34,000 YTD gains and taking the $3,000 ordinary income deduction, $59,000 carries forward to offset future gains.

**DRIP Alert:** Three positions have active dividend reinvestment:
- VUG: Next dividend ex-date October 15. **Pause DRIP by October 12** or the reinvestment will trigger a wash sale on the harvested loss.
- IWM: Next dividend ex-date December 18. Harvest is well before the 30-day window -- DRIP is safe for now but should be paused if swap-back is planned before December.
- AAPL: Quarterly dividend. **Pause DRIP immediately** -- short-term position, wash sale would be especially costly.

**Lot-Level Analysis for VUG:**

| Lot | Purchase Date | Shares | Cost Basis | Current Value | Gain/(Loss) | Holding Period |
|-----|-------------|--------|-----------|---------------|-------------|---------------|
| 1 | 03/15/2023 | 120 | $38,400 | $36,120 | ($2,280) | LT |
| 2 | 07/22/2023 | 350 | $119,000 | $105,350 | ($13,650) | LT |
| 3 | 01/10/2024 | 280 | $100,800 | $84,280 | ($16,520) | LT |
| 4 | 06/05/2024 | 85 | $26,800 | $15,450 | ($11,350) | LT |

Recommendation: Harvest all lots (all at a loss). If you wanted to be selective, prioritize lots 2-4 for the largest losses.

**Edge Cases:**

- **Substantially identical securities**: Claude will never suggest replacing SPY with VOO as a harvest swap -- they both track the S&P 500. Instead, it looks for funds tracking different but correlated indexes (e.g., S&P 500 to total market, MSCI EAFE to FTSE Developed).
- **Partial lot harvesting**: When a position has both gain lots and loss lots, Claude identifies which specific lots to sell and which to hold, using specific identification rather than FIFO.
- **Mutual fund year-end distributions**: In Q4, Claude warns about upcoming capital gains distributions from mutual funds that could create additional gain exposure and increase harvesting urgency.
- **Client with large carryforward losses**: If the client already has $200K in loss carryforwards, Claude flags that additional harvesting has limited near-term benefit and may not justify the tracking error and transaction costs.
- **Charitable giving coordination**: If the client is charitably inclined, Claude suggests donating appreciated securities instead of harvesting losses -- the charitable deduction plus avoiding capital gains tax is often more tax-efficient than harvesting.

---

### Skill: Client Report

**When It Activates:** Triggers on "client report," "performance report," "quarterly report for [client]," "generate reports," or "client statement."

**What It Knows:**
- Report structure (cover page, executive summary, performance, allocation, holdings, commentary, activity, planning notes, disclosures)
- Performance calculation standards (net of fees by default, time-weighted vs. money-weighted)
- Benchmark selection and presentation (per IPS, not cherry-picked)
- Market commentary generation (tailored to client sophistication level)
- Compliance requirements (disclaimers, past performance warnings, risk disclosures)
- Multi-format output (PDF, Word, Excel data appendix)

**Full Scenario -- UHNW Household Annual Report:**

You are generating the annual report for a $22M ultra-high-net-worth household with eleven accounts, including a charitable remainder trust and a family limited partnership. The patriarch is a retired investment banker who expects institutional-quality reporting.

Claude generates institutional-grade output: detailed performance attribution by asset class and manager, risk metrics (Sharpe ratio, Sortino ratio, max drawdown, standard deviation), peer benchmarking, and a separate trust accounting section for the charitable remainder trust. The market commentary uses sophisticated language appropriate for the audience: "The duration positioning in the fixed income allocation added approximately 35 basis points of alpha as the curve steepened, partially offsetting the underperformance of the factor-tilted equity sleeve relative to the cap-weighted benchmark."

**Edge Cases:**

- **Negative performance quarter**: The skill does not soften bad news. It presents the drawdown in context: attribution of what drove the loss, comparison to benchmark (did we lose less?), how the portfolio responded vs. plan expectations, and what actions are being taken.
- **New account with short history**: For accounts with less than one year of history, the skill adjusts the performance table to show only available periods and avoids annualizing returns on short time horizons (annualizing a 2-month return is misleading).
- **Multiple benchmarks per account**: When different accounts have different IPS benchmarks (growth for Roth, balanced for IRA, conservative for trust), the skill tracks each and presents a household-level blended benchmark alongside account-specific benchmarks.
- **Fee calculation disputes**: The skill notes that performance is net of advisory fees and flags whether underlying fund expenses and transaction costs are also deducted. It recommends clarifying fee methodology with compliance.
- **Client requests gross-of-fee performance**: The skill generates gross performance alongside net, with clear labeling and a note that net-of-fee returns are the appropriate measure for client evaluation.

---

### Skill: Portfolio Rebalance

**When It Activates:** Triggers on "rebalance," "portfolio drift," "allocation check," "rebalancing trades," or "my portfolio is out of balance."

**What It Knows:**
- Drift analysis against IPS targets with configurable band thresholds
- Tax-aware trade generation (prioritize tax-advantaged accounts, avoid short-term gains in taxable)
- Asset location optimization (bonds in IRAs, growth in Roth, tax-efficient equity in taxable)
- Wash sale coordination across all household accounts
- Transaction cost awareness (don't rebalance for 0.5% drift if it costs 0.3% in taxes)
- Cash flow integration (use contributions to underweight classes, withdrawals from overweight)

**Full Scenario -- Post-Correction Rebalancing Across a 5-Account Household:**

A 15% equity market correction has created significant drift. You tell Claude:

```
The Carter household needs rebalancing. Markets are down sharply and their
portfolio has drifted from 65/30/5 to approximately 56/38/6. They have 5
accounts totaling $4.6M. I want to rebalance back toward target but also
harvest losses in the taxable account while we are at it.
```

Claude loads the `portfolio-rebalance` skill and coordinates with the `tax-loss-harvesting` skill:

**Drift Analysis:**

| Asset Class | Target | Current | Drift | $ To Move |
|------------|--------|---------|-------|----------|
| US Equity | 40% | 33.8% | -6.2% | +$285,200 |
| International Equity | 25% | 22.2% | -2.8% | +$128,800 |
| Investment Grade Bonds | 20% | 26.1% | +6.1% | ($280,600) |
| High Yield | 5% | 6.4% | +1.4% | ($64,400) |
| TIPS | 5% | 5.5% | +0.5% | ($23,000) |
| Alternatives | 5% | 6.0% | +1.0% | ($46,000) |

**Rebalancing + TLH Combined Strategy:**

In the taxable account, instead of simply buying equities, Claude identifies that selling the bond overweight generates long-term gains, which are partially offset by harvesting losses on equity positions that declined during the correction. The net rebalancing trades generate a combined $8,200 in net realized losses -- the household rebalances AND captures a tax benefit.

**Asset Location Optimization:**
- Move the high-yield bond allocation from the taxable account to the IRA (high yield generates ordinary income -- better in a tax-deferred account)
- Place the new international equity purchases in the Roth account (highest expected growth in a tax-free vehicle)
- Maintain municipal bonds in the taxable account (tax-exempt income is wasted in an IRA)

**Edge Cases:**

- **Client has pending RMD**: If a required minimum distribution is due, Claude factors the RMD amount into the rebalancing plan -- take the RMD from the most overweight asset class in the IRA, reducing the rebalancing trades needed.
- **Concentrated stock with restricted sale**: If the client cannot sell a position (insider trading window, Rule 144 volume limits, emotional attachment to founder stock), Claude rebalances around the position and flags it separately.
- **New money coming in**: If the client expects a $500K rollover next month, Claude may recommend waiting to deploy the new money into underweight classes rather than selling overweight positions and triggering tax events.
- **Small account that rounds poorly**: When account values are small, rounding trade amounts to whole shares can result in post-rebalance drift. Claude flags when achievable precision is limited.
- **Different risk profiles across accounts**: When accounts have different objectives (growth IRA vs. conservative trust), Claude maintains separate target allocations and rebalances each to its own IPS, while still coordinating asset location across the household.
- **1031 exchange eligibility for investment real estate**: For clients with investment real estate in their portfolio, the rebalancing and financial planning skills account for 1031 exchange eligibility when recommending property dispositions. If a client is overweight real estate and you want to reduce exposure, Claude will flag whether the property qualifies for a 1031 like-kind exchange (investment or business use, not primary residence) and note the critical deadlines: 45 days to identify replacement properties and 180 days to complete the exchange. When a 1031 exchange is viable, Claude factors the deferred gain into the rebalancing plan rather than treating the disposition as a taxable event.

---

### Skill: Investment Proposal

**When It Activates:** Triggers on "investment proposal," "prospect presentation," "pitch new client," "proposal for [client]," or "new client presentation."

**What It Knows:**
- Proposal structure (firm overview, prospect needs, strategy, projections, fees, onboarding)
- Asset allocation design based on risk tolerance, goals, and constraints
- Scenario and Monte Carlo projection methodology
- Fee presentation (tiered schedules, total all-in cost, industry comparison)
- Competitive positioning (vs. wirehouse, vs. robo-advisor, vs. DIY)
- Transition planning (asset transfer, tax-aware transition, first 90 days)
- Compliance requirements (hypothetical performance disclaimers, suitability documentation)

**Full Scenario -- Pitching a Business Owner:**

A local business owner who recently sold his company for $12M is looking for an advisor. He has $4.8M in cash from the sale (after taxes), a $1.2M 401(k) from the company, and a $600K personal portfolio. His goals: generate $200K/year in income, set up trusts for his three children, and invest in private real estate (his passion). He is interviewing four advisors.

Claude generates a proposal that leads with understanding his situation: the emotional transition from business ownership to financial independence, the need to deploy $4.8M in cash without taking excessive risk, and his interest in real estate as both a return driver and a connection to what he knows.

The proposed allocation includes a 10% allocation to private real estate (acknowledging his interest while diversifying beyond a single property), a liquidity tiering strategy (Tier 1: 2 years cash, Tier 2: 3-5 year bonds, Tier 3: long-term growth), and a dynasty trust structure for intergenerational wealth transfer.

The "Getting Started" section addresses his biggest concern: "I just sold a business -- I do not want my money sitting idle for months while paperwork gets processed." It includes a week-by-week timeline showing cash deployment into the Tier 1 and Tier 2 buckets within 10 business days, with the long-term portfolio built out over 4-6 weeks using dollar-cost averaging during market hours.

**Edge Cases:**

- **Prospect shares current portfolio with massive embedded gains**: Claude addresses the tax cost of transitioning explicitly. It models a phased transition over 12-24 months, selling loss positions first, deferring gain positions, and showing the net-of-tax benefit of the proposed strategy vs. staying with the current portfolio.
- **Prospect is comparing you to a robo-advisor**: Claude emphasizes the planning and behavioral coaching value -- tax optimization (Roth conversions, asset location, TLH coordination), estate planning, insurance analysis, and the value of having someone who will keep them invested during the next market panic. It quantifies "advisor alpha" using the Vanguard framework (approximately 3% in net returns, primarily from behavioral coaching and tax optimization).
- **Prospect has ESG/values constraints**: Claude builds the proposed allocation using ESG-screened funds and explains the performance implications honestly (historically <50 bps tracking error to broad market).
- **Prospect's spouse is skeptical**: Claude generates a separate one-page summary designed for a skeptical partner: "Here is what working with us means in plain terms, here is what it costs, here is what you get, here is our guarantee (fiduciary standard, no conflicts)."
- **Fee negotiation**: Claude models the fee proposal at different AUM levels and breakpoints, showing how fees scale if the relationship grows.

---

### Skill: Financial Plan

**When It Activates:** Triggers on "financial plan," "retirement plan," "can I retire," "education funding," "estate plan," "cash flow analysis," or "plan update."

**What It Knows:**
- Cash flow projection methodology (income, taxes, expenses, savings over multi-decade horizons)
- Retirement projection with Monte Carlo simulation (10,000 scenarios, probability of success)
- Social Security optimization (claiming ages 62, 67, 70; spousal benefits; survivor benefits)
- Education funding analysis (529 projections, public vs. private, financial aid interaction)
- Estate planning (tax exposure, trust structures, gifting strategies, beneficiary review)
- Risk management (life insurance needs analysis, disability, long-term care, umbrella)
- Scenario modeling (early retirement, market downturn, long-term care event, longevity, inflation)
- Roth conversion optimization (low-income windows, multi-year strategies, breakeven analysis)
- Tax planning (asset location, distribution sequencing, bracket management)

**Full Scenario -- Comprehensive Plan for a Mid-Career Physician:**

Dr. Sarah Chen (42) and her husband Tom (44, software engineer) want a comprehensive plan. Combined income: $620K. They have $2.1M in retirement accounts, $480K in taxable, $340K in 529s for two children, a $1.2M home with a $680K mortgage at 2.875%, and $180K in student loans (Sarah's medical school, 4.5%). Goals: retire at 58 (Sarah) and 60 (Tom), fully fund college for both kids, pay off student loans, and establish a donor-advised fund.

Claude loads the `financial-plan` skill and produces:

**Retirement Monte Carlo Results:**

| Scenario | Success Rate | Portfolio at 90 | Key Risk |
|----------|------------|-----------------|----------|
| Base case (retire 58/60) | 93% | $4.2M median | Low |
| Retire 55/57 (3 years early) | 84% | $2.8M median | Moderate -- sequence risk |
| Market crash (-30%) in Year 1 | 86% | $3.1M median | Moderate |
| Sarah's practice income drops 30% | 89% | $3.6M median | Low |
| Long-term care (1 spouse, 4 years) | 77% | $1.8M median | **Significant** |
| Both kids attend private ($85K/yr) | 90% | $3.8M median | Low |

**Key Insight -- Roth Conversion Strategy:**

Between Sarah's retirement at 58 and Social Security at 67, household income drops from $620K to Tom's salary alone ($245K), then to zero for 2 years (if Tom retires at 60), then to Social Security plus portfolio withdrawals. This creates a multi-year window where marginal tax rates drop from the 35% bracket to the 22% or even 12% bracket. Claude models a systematic Roth conversion strategy converting $150K-$200K per year during this window, filling up to the top of the 24% bracket. Over 7 years, this converts approximately $1.2M from traditional to Roth, saving an estimated $168,000 in lifetime taxes (the difference between converting at 22-24% vs. taking RMDs at 32-35% later).

**Social Security Analysis:**

| Strategy | Sarah's Benefit | Tom's Benefit | Combined Lifetime (to 90) | Breakeven Age |
|----------|----------------|---------------|--------------------------|--------------|
| Both at 62 | $24,800/yr | $21,600/yr | $1,299,200 | N/A (baseline) |
| Both at 67 | $35,400/yr | $30,800/yr | $1,456,400 | 78 |
| Sarah 67, Tom 70 | $35,400/yr | $38,200/yr | $1,538,800 | 80 |
| Both at 70 | $44,000/yr | $38,200/yr | $1,561,800 | 82 |

Recommendation: Sarah files at 67, Tom delays to 70. The combined lifetime benefit advantage of $239,600 over the early filing option justifies the delay, especially given family longevity history (both sets of parents in their mid-80s and healthy).

**Student Loan Analysis:**
- Current balance: $180K at 4.5%
- Monthly payment: $1,820 (standard 10-year)
- Remaining term: 6 years
- Should they pay it off early? No. At a 4.5% rate and a 35% marginal tax bracket, the after-tax cost of the debt is approximately 2.9%. The expected after-tax return on investing the extra payments is approximately 5-6%. Financial benefit of investing rather than prepaying: approximately $24,000 over 6 years. However, Claude notes the psychological value of being debt-free and presents it as a preference decision, not a wrong answer.

**Edge Cases:**

- **Client is already retired and wants to know if they will run out of money**: The plan skill shifts entirely to distribution analysis -- withdrawal rate sustainability, RMD management, tax bracket optimization, and longevity risk.
- **Client has a defined benefit pension**: Claude models the pension as a bond equivalent, reducing the portfolio bond allocation to avoid double-counting fixed income exposure. It also evaluates lump-sum vs. annuity options.
- **Client expects an inheritance**: Claude models the inheritance as a probability-weighted scenario rather than a certainty. "If you inherit $500K, success rate increases from 88% to 94%. Do not plan as if the inheritance is guaranteed."
- **Client recently divorced**: Claude builds the plan from the divorce settlement as the starting point, modeling alimony payments (received or paid), asset division, Social Security based on ex-spouse's record, and the need to rebuild retirement savings.
- **Client has significant stock options/RSUs**: Claude models vesting schedules, exercise strategies (ISO vs. NSO tax treatment), concentration risk, and AMT exposure.
- **QSBS (Section 1202) exclusion**: For clients who are founders or early employees of C-corporations, the `financial-plan` skill can model the Section 1202 QSBS exclusion -- up to $10M or 10x basis in capital gains excluded from federal tax. Specify "client holds QSBS-eligible shares" in your prompt, including the acquisition date and cost basis, so Claude can verify the 5-year holding period requirement and calculate the maximum excludable gain. Note that state treatment varies (some states conform, others do not), and Claude will flag state-specific considerations.
- **NUA (Net Unrealized Appreciation) strategy**: When a client holds employer stock in a 401(k), the `financial-plan` skill can model the NUA strategy -- distributing the employer shares in-kind to a taxable account and paying ordinary income tax only on the original cost basis, with the remaining appreciation taxed at long-term capital gains rates when eventually sold. This can save significant taxes compared to rolling the entire balance to an IRA (where all distributions are ordinary income). Provide the cost basis of the employer stock lots and the current market value so Claude can calculate the breakeven and compare NUA to a standard rollover.
- **Backdoor Roth IRA**: For high-income clients above the direct Roth IRA contribution limits, the `financial-plan` skill supports modeling the backdoor Roth strategy -- contributing to a non-deductible traditional IRA and converting to Roth. Claude accounts for the pro-rata rule implications when the client has existing pre-tax IRA balances (which can make the backdoor strategy partially taxable) and will recommend solutions such as rolling pre-tax IRA funds into an employer 401(k) to isolate the non-deductible contribution before conversion.

---

## Part IV: Connectors & MCP Servers

### Add-On Plugin Architecture

The wealth management plugin is an add-on within the Anthropic Financial Services plugin pack. It does not define its own MCP server connections. Instead, it is designed to complement the **financial-analysis core plugin**, inheriting its MCP data connectivity when both plugins are installed. The financial-analysis plugin is a recommended companion, not a hard dependency -- all wealth management skills and commands function independently with manual data input.

### Inherited MCP Capabilities

Through the financial-analysis core plugin, the wealth management plugin can access:

- **Portfolio data systems**: Custodian feeds, portfolio accounting platforms, performance reporting systems
- **Market data**: Real-time and historical pricing, index levels, benchmark returns
- **Client relationship management**: CRM data, client profiles, meeting notes, activity history
- **Financial planning tools**: Planning software integrations, cash flow modeling, Monte Carlo engines
- **Document management**: Client documents, IPS files, compliance records
- **Communication tools**: Email, Slack, or Teams for sharing reports and proposals

### How Connectors Enhance Wealth Management Workflows

| Workflow | Without MCP | With MCP |
|----------|------------|---------|
| Client review prep | You paste account data and holdings | Claude pulls directly from custodian/portfolio system |
| Performance report | You provide return data manually | Claude accesses the performance reporting platform |
| Tax-loss harvesting | You list holdings with cost basis | Claude scans the portfolio system for unrealized gains/losses |
| Rebalancing | You provide current allocation and IPS | Claude reads current positions and IPS from the system |
| Financial plan | You enter all client data manually | Claude accesses planning software and CRM for client profile |
| Investment proposal | You describe the prospect | Claude pulls discovery notes from CRM |

**Without MCP connections**, every workflow still works -- Claude asks you for the data it would otherwise pull automatically. The workflows, analysis, and output quality are identical. The difference is input convenience: with connectors, data entry is eliminated; without connectors, you provide the data through conversation.

### Connecting MCP Servers

MCP server connections are configured at the financial-analysis core plugin level. To set up connections:

1. Navigate to the financial-analysis plugin settings
2. Select the MCP server you want to connect (custodian, CRM, planning software)
3. Authenticate with your credentials
4. The wealth management plugin automatically inherits the connection

For detailed MCP configuration, refer to the financial-analysis core plugin documentation.

---

## Part V: Customization & Extension

### Hooks

The wealth management plugin supports event-driven hooks that allow you to customize behavior at specific points in a workflow. As of version 0.1.0, the hooks configuration is minimal (empty hooks array), providing a foundation for future customization.

**Hooks Architecture:**

Hooks are defined in `hooks/hooks.json` and can be configured to trigger on events such as:

- **Pre-command**: Execute logic before a command runs (e.g., always load the client's IPS before running `/rebalance`)
- **Post-command**: Execute logic after a command completes (e.g., save every client report to a specific folder structure)
- **On-trigger**: Execute logic when a skill activates (e.g., always check compliance rules when the investment-proposal skill loads)

To add custom hooks, edit the `hooks/hooks.json` file in the plugin directory and define your hook triggers, conditions, and actions.

### Practice-Specific Adaptations

The wealth management plugin serves diverse advisory practices. Here are customization approaches for different practice types:

**Ultra-High-Net-Worth (UHNW) Practice ($10M+ Households)**

Adapt the plugin for UHNW clients by configuring local settings that emphasize:
- Alternative investment allocations (private equity, venture, private credit, hedge funds, real estate)
- Multi-generational planning (dynasty trusts, family governance, next-gen education)
- Philanthropic structures (donor-advised funds, private foundations, charitable remainder trusts)
- Concentrated stock strategies (exchange funds, protective puts, charitable giving of appreciated shares)
- Institutional-quality reporting (risk metrics, factor exposures, manager-level attribution)

Example local configuration in `.claude/settings.local.md`:
```markdown
# Practice Configuration — UHNW
- Default allocation includes 20-30% alternatives
- Always include estate tax projections in financial plans
- Client reports should include risk metrics (Sharpe, Sortino, max drawdown)
- Performance attribution at the manager/strategy level, not just asset class
- Include trust accounting sections in reports for trust accounts
- Default Monte Carlo runs to age 100 (UHNW clients can afford longevity)
```

**Mass Affluent / High-Net-Worth ($500K - $5M)**

Adapt for the core wealth management client:
- Standardized model portfolios (5-7 risk profiles using low-cost ETFs)
- Emphasis on retirement planning and Social Security optimization
- Education funding as a recurring planning topic
- Fee sensitivity -- always show total all-in costs and industry comparison
- Simplified reporting (executive summary plus key metrics, not 20-page institutional reports)

**RIA (Registered Investment Advisor)**

Customize for independent RIA practices:
- Fiduciary language throughout all documents
- ADV Part 2 brochure references in proposals
- Fee schedule flexibility (AUM-based, flat fee, hourly, or hybrid)
- Custodian-specific output (format trade lists for Schwab, Fidelity, or Pershing)
- Compliance documentation emphasis (every recommendation documented with rationale)

**Wirehouse / Broker-Dealer**

Customize for wirehouse advisors:
- Proprietary product awareness (flag when recommendations include or exclude firm products)
- Suitability documentation (in addition to fiduciary considerations)
- Firm-specific compliance requirements and approval workflows
- Home office reporting formats
- Product approval list constraints

**Retirement-Focused Practice**

Customize for advisors specializing in retirement planning:
- Social Security optimization as a default analysis in every plan
- Medicare and healthcare cost modeling
- Required Minimum Distribution planning and tax bracket management
- Guaranteed income products (annuity analysis alongside portfolio solutions)
- Long-term care planning as a standard section in every financial plan

### Extension Methods

**Method 1: Local Settings Files**

Create `.claude/settings.local.md` in the plugin directory to override default behavior:

```markdown
# Wealth Management — Local Settings

## Firm Information
- Firm name: Meridian Wealth Advisors
- CRD#: 123456
- ADV Part 2 link: [URL]
- Standard disclaimers: [your compliance-approved language]

## Default Assumptions
- Inflation: 2.5%
- Equity return: 7% nominal
- Bond return: 4% nominal
- Monte Carlo simulations: 10,000 runs
- Success threshold: 85% probability

## Report Template
- Always include firm logo and branding
- Performance net of fees by default
- Standard benchmark: Vanguard LifeStrategy Moderate Growth
- Include QR code linking to client portal

## Compliance Rules
- All proposals require compliance review before delivery
- Projected returns must use hypothetical performance disclaimers
- Never reference specific security returns as indicative of future performance
```

**Method 2: Complementary Skills via CLAUDE.md**

Add practice-specific expertise by defining custom skills in your project's `CLAUDE.md`:

```markdown
## Custom Wealth Management Skills

### Roth Conversion Optimizer
When discussing Roth conversions, always:
1. Calculate the current year's marginal tax rate
2. Project rates through RMD age
3. Model conversion amounts that fill to the top of each bracket
4. Include state tax implications
5. Factor in Medicare IRMAA surcharges (2-year lookback)

### ESG Portfolio Construction
When building ESG portfolios:
1. Use MSCI ESG ratings as the primary screen
2. Document tracking error vs. unconstrained portfolio
3. Report carbon intensity metrics
4. Flag any greenwashing concerns in fund selections
```

**Method 3: Fork and Modify**

For significant customizations, fork the plugin and modify the skill files directly. This allows you to:
- Rewrite workflows to match your firm's exact process
- Add proprietary analysis methodologies
- Integrate firm-specific compliance rules into skill logic
- Create custom commands for workflows unique to your practice

---

## Part VI: File Reference

### Plugin Structure

```
wealth-management/
├── .claude-plugin/
│   └── plugin.json                          # Plugin manifest (name, version, author, description)
├── commands/
│   ├── client-review.md                     # /client-review command definition
│   ├── rebalance.md                         # /rebalance command definition
│   ├── tlh.md                               # /tlh command definition
│   ├── client-report.md                     # /client-report command definition
│   ├── proposal.md                          # /proposal command definition
│   └── financial-plan.md                    # /financial-plan command definition
├── skills/
│   ├── client-review/
│   │   └── SKILL.md                         # Client review preparation skill
│   ├── tax-loss-harvesting/
│   │   └── SKILL.md                         # Tax-loss harvesting skill
│   ├── client-report/
│   │   └── SKILL.md                         # Client performance reporting skill
│   ├── portfolio-rebalance/
│   │   └── SKILL.md                         # Portfolio rebalancing skill
│   ├── investment-proposal/
│   │   └── SKILL.md                         # Investment proposal creation skill
│   └── financial-plan/
│       └── SKILL.md                         # Comprehensive financial planning skill
├── hooks/
│   └── hooks.json                           # Event-driven hooks configuration
└── .DS_Store                                # (system file, not part of the plugin)
```

### File Descriptions

| File | Purpose | Size |
|------|---------|------|
| `plugin.json` | Plugin manifest. Defines name (`wealth-management`), version (`0.1.0`), author (`Anthropic FSI`), and description. Required for Claude to recognize and load the plugin. | ~200 bytes |
| `commands/client-review.md` | Defines the `/client-review` command. Instructs Claude to load the `client-review` skill and prepare a client meeting package. Accepts optional client name argument. | ~250 bytes |
| `commands/rebalance.md` | Defines the `/rebalance` command. Instructs Claude to load the `portfolio-rebalance` skill and analyze allocation drift. Accepts optional client or account argument. | ~250 bytes |
| `commands/tlh.md` | Defines the `/tlh` command. Instructs Claude to load the `tax-loss-harvesting` skill and scan for harvestable losses. Accepts optional client or account argument. | ~280 bytes |
| `commands/client-report.md` | Defines the `/client-report` command. Instructs Claude to load the `client-report` skill and generate a performance report. Accepts optional client name and period arguments. | ~270 bytes |
| `commands/proposal.md` | Defines the `/proposal` command. Instructs Claude to load the `investment-proposal` skill and create a prospect presentation. Accepts optional prospect name argument. | ~250 bytes |
| `commands/financial-plan.md` | Defines the `/financial-plan` command. Instructs Claude to load the `financial-plan` skill and build a comprehensive plan. Accepts optional client name argument. | ~260 bytes |
| `skills/client-review/SKILL.md` | Complete client review preparation workflow. Covers client context gathering, performance analysis, allocation review, talking points, proactive recommendations, and output formats. | ~2.5 KB |
| `skills/tax-loss-harvesting/SKILL.md` | Full tax-loss harvesting workflow. Covers candidate identification, gain/loss budgets, replacement securities, wash sale checks, execution plans, and post-harvest tracking. | ~3.2 KB |
| `skills/client-report/SKILL.md` | Client report generation workflow. Covers report parameters, performance summary, allocation overview, holdings detail, market commentary, activity, planning notes, and compliance. | ~2.8 KB |
| `skills/portfolio-rebalance/SKILL.md` | Portfolio rebalancing workflow. Covers drift analysis, tax-aware trade generation, asset location optimization, implementation, and compliance documentation. | ~2.5 KB |
| `skills/investment-proposal/SKILL.md` | Investment proposal creation workflow. Covers prospect profiling, proposal structure (firm, needs, strategy, outcomes, fees, onboarding), customization, and compliance. | ~2.8 KB |
| `skills/financial-plan/SKILL.md` | Comprehensive financial planning workflow. Covers client profile, cash flow, retirement projections, education, estate, risk management, scenario modeling, and recommendations. | ~3.5 KB |
| `hooks/hooks.json` | Event-driven hooks configuration. Currently empty (`[]`), providing a foundation for custom automation triggers. | ~3 bytes |

---

## Part VII: Troubleshooting & FAQ

### Installation & Setup

**1. I installed the wealth management plugin but the commands do not appear.**

Check whether the `financial-analysis` companion plugin is installed alongside wealth management. While not strictly required (all commands and skills work standalone with manual data input), the financial-analysis plugin provides MCP data connectivity that eliminates manual data entry. In Cowork, check Plugin Settings; in Claude Code, run `claude plugins list`. If you want automatic data pulls from custodians and CRM systems, install financial-analysis and configure its MCP connections.

**2. I see "skill not found" when running a command.**

This typically means the plugin files were not loaded correctly. Try closing and reopening your Claude session. If the issue persists, uninstall and reinstall the plugin. In Cowork, use Plugin Settings; in Claude Code, run `claude plugins remove anthropics/financial-services-plugins wealth-management` and then reinstall.

**3. How do I update to a newer version of the plugin?**

In Cowork, Plugin Settings will show available updates. Click **Update**. In Claude Code, run `claude plugins update anthropics/financial-services-plugins wealth-management`. Your local settings files (`.claude/settings.local.md`) are preserved across updates.

### Commands & Skills

**4. Claude asks me for data that my custodian platform already has. Why is it not pulling it automatically?**

MCP server connections are configured at the financial-analysis core plugin level, not the wealth management add-on. Verify that your custodian/portfolio system is connected in the financial-analysis plugin settings. If no MCP connection is configured, Claude will ask you to provide the data manually -- the analysis is identical, only the data entry method differs.

**5. The performance numbers Claude generates do not match my portfolio accounting system.**

Claude calculates returns based on the data you provide or that is pulled via MCP. If there is a discrepancy, check: (a) Are you comparing net-of-fee vs. gross-of-fee? (b) Is the time period exactly the same? (c) Are all accounts included? (d) Is the benchmark the same? If the data source is correct and the numbers still differ, the calculation methodology may differ (time-weighted vs. money-weighted). Specify your preferred methodology in the command input.

**6. Can I use `/tlh` and `/rebalance` together?**

Yes, and it is often optimal to do so. Run `/rebalance` first to see the full drift picture, then run `/tlh` to identify harvesting opportunities in taxable accounts. Claude will coordinate the two workflows, using rebalancing trades as harvesting opportunities where positions overlap. Alternatively, mention both goals in a single request: "I need to rebalance the Carter household and also look for TLH opportunities in their taxable account."

**7. The financial plan projections seem optimistic. How do I adjust assumptions?**

Configure default assumptions in your local settings file (`.claude/settings.local.md`). Key assumptions to control: equity return (default is typically 7% nominal, recommend using 6-7%), bond return (default 4%), inflation (2.5%), and Monte Carlo success threshold (85%). You can also override assumptions on a per-client basis in the command input: "Use 5.5% equity returns for this plan -- the Hendersons are very conservative."

**8. How does the plugin handle compliance requirements?**

Every output includes appropriate disclaimers and disclosures: past performance warnings, hypothetical projection disclosures, benchmark definitions, and risk factors. However, the plugin generates draft output for advisor review -- it is not a substitute for your firm's compliance review process. All proposals, reports, and recommendations should be reviewed by compliance before client delivery, especially new templates or formats.

### Portfolio Analysis

**9. The wash sale check flagged a position in an IRA. I thought wash sales only apply to taxable accounts.**

The wash sale rule applies when you sell a security at a loss in a taxable account and buy a substantially identical security in any account within 30 days -- including IRAs, Roth IRAs, and spouse accounts. If you harvest a loss on SPY in your taxable account and your IRA buys SPY within the wash sale window, the loss is disallowed. The plugin correctly checks all household accounts, including retirement accounts and DRIPs.

**10. Claude recommended selling a position that has both gain lots and loss lots. How does it handle specific lot identification?**

The plugin uses specific lot identification (also called "specific ID" or "versus purchase") rather than FIFO or average cost. When a position has multiple tax lots with varying cost bases, Claude identifies which specific lots to sell (typically the loss lots for harvesting or the highest-basis lots for rebalancing) and specifies them in the trade recommendation. You must ensure your custodian is set up for specific lot identification -- if your default method is FIFO, you need to explicitly designate lots at trade execution.

**11. Why does the rebalancing recommendation avoid some asset classes even though they show drift?**

The plugin applies a cost-benefit analysis. Small drift within the IPS rebalancing bands (typically 3-5%) is intentionally tolerated because the transaction costs, tax impact, and tracking error of frequent rebalancing often outweigh the portfolio efficiency benefit. Claude only recommends trades when drift exceeds the band threshold, when there is a tax-advantaged opportunity to rebalance (e.g., in an IRA), or when cash flows (contributions, withdrawals, RMDs) create a natural rebalancing opportunity.

**12. How does the plugin handle different tax rates for different types of income?**

The tax-loss harvesting and rebalancing skills distinguish between short-term gains (taxed at ordinary income rates), long-term gains (taxed at preferential capital gains rates), qualified dividends, interest income, and tax-exempt income. When you provide the client's marginal tax rates, Claude calculates tax impact at the appropriate rate for each type of gain or loss. For a comprehensive estimate, provide: federal marginal rate, state rate, NIIT applicability (3.8% for AGI over $250K married), and any local taxes.

### Financial Planning

**13. The Monte Carlo probability of success seems too high (or too low). What drives it?**

Monte Carlo results are highly sensitive to three inputs: (a) return assumptions -- even 0.5% difference in expected return shifts probability significantly over 30 years; (b) spending level -- this is the single largest driver; and (c) time horizon -- planning to age 90 vs. 95 vs. 100 changes the result materially. If results seem off, verify these three inputs first. Also note that Monte Carlo does not capture all risks -- it models return variability but not catastrophic events, behavioral mistakes, or major healthcare costs unless explicitly modeled as scenarios.

**14. Can the plugin model Roth conversions alongside the financial plan?**

Yes. The `financial-plan` skill explicitly supports Roth conversion analysis. It identifies low-income windows (between retirement and Social Security, between job transitions, in years with large deductions), models conversion amounts that fill specific tax brackets, and projects the lifetime tax savings of converting at a lower rate vs. taking RMDs at a higher rate later. For detailed Roth conversion analysis, provide the client's current and projected tax brackets, Medicare IRMAA thresholds (Roth conversions can trigger higher Medicare premiums with a 2-year lag), and state tax treatment of Roth conversions.

**15. Does the plugin account for Social Security spousal and survivor benefits?**

The `financial-plan` skill models individual worker benefits at different claiming ages (62, 67, 70). For spousal and survivor benefit optimization, provide both spouses' estimated benefits and the skill will evaluate strategies including: (a) higher earner delays to 70 to maximize survivor benefit, (b) lower earner files early for income bridging, (c) spousal benefit coordination (if applicable based on birth year), and (d) restricted application strategies for those still eligible. Always verify Social Security estimates with the SSA.gov statement, as Claude uses the estimates you provide rather than calculating benefits independently.

---

*This handbook covers version 0.1.0 of the wealth-management plugin by Anthropic FSI. As the plugin evolves, new skills, commands, and MCP integrations may be added. Check Plugin Settings in Cowork or run `claude plugins update` for the latest version.*

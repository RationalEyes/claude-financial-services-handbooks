# Claude Financial Services Handbooks

**Comprehensive, professional-grade guides for every Anthropic Financial Services Plugin.**

<p align="center">
  <img src="Anthropic_Financial_Services_Handbooks.png" alt="The Financial Services Stack: 7 Essential Playbooks for Claude Cowork Plugins" width="700">
</p>

These handbooks turn Anthropic's [financial services plugin source code](https://github.com/anthropics/financial-services-plugins) into practical, readable guides for finance professionals. Each handbook covers every command, skill, connector, and workflow — explained for investment bankers, equity analysts, PE professionals, and wealth advisors, not the engineers who built the tools.

> 92,000+ words across 7 handbooks — researched and written by coordinated teams of AI agents, then audited for domain accuracy by specialized financial services reviewers. [See how.](#how-these-handbooks-were-made)

---

## What Are Financial Services Plugins?

[Financial Services Plugins](https://github.com/anthropics/financial-services-plugins) turn Claude into a specialist for capital markets, deal execution, and portfolio management. Built for [Claude Cowork](https://claude.ai) and compatible with Claude Code, each plugin bundles domain expertise, financial models, data connectors, and slash commands for a specific financial function.

The plugin architecture follows a **core + companion** design:

- **Financial Analysis** is the core plugin — it hosts 11 MCP data servers (Daloopa, Morningstar, FactSet, S&P Global, Moody's, LSEG, PitchBook, and more) and provides foundational modeling capabilities (DCF, comps, LBO, 3-statement models).
- **Investment Banking, Equity Research, Private Equity, and Wealth Management** are companion plugins that add specialized workflows and are designed to complement the core plugin's data connectivity.
- **LSEG and S&P Global** are partner-built, standalone plugins with their own data infrastructure.

**The plugins are the engine. These handbooks are the driver's manual.**

---

## Anthropic-Built Plugins

|   | Plugin | Description | Handbook |
|:-:|--------|-------------|----------|
| :chart_with_upwards_trend: | **Financial Analysis** | DCF models, comps, LBO analysis, 3-statement models, deck review, and competitive analysis with 11 connected data sources. The core plugin. | [Read](handbooks/financial-analysis-handbook.md) · [PDF](handbooks/pdf/financial-analysis-handbook.pdf) |
| :handshake: | **Investment Banking** | CIM builder, merger models, pitch decks, process letters, deal tracking, buyer lists, and teaser creation for M&A deal teams. | [Read](handbooks/investment-banking-handbook.md) · [PDF](handbooks/pdf/investment-banking-handbook.pdf) |
| :mag_right: | **Equity Research** | Initiating coverage reports, earnings analysis, morning notes, model updates, thesis tracking, and catalyst calendars for sell-side and buy-side. | [Read](handbooks/equity-research-handbook.md) · [PDF](handbooks/pdf/equity-research-handbook.pdf) |
| :briefcase: | **Private Equity** | Deal screening, IC memos, returns analysis, DD checklists, portfolio monitoring, value creation plans, and AI readiness assessments. | [Read](handbooks/private-equity-handbook.md) · [PDF](handbooks/pdf/private-equity-handbook.pdf) |
| :shield: | **Wealth Management** | Financial plans, portfolio rebalancing, tax-loss harvesting, client reviews, investment proposals, and retirement projections. | [Read](handbooks/wealth-management-handbook.md) · [PDF](handbooks/pdf/wealth-management-handbook.pdf) |

## Partner-Built Plugins

|   | Plugin | Description | Handbook |
|:-:|--------|-------------|----------|
| :globe_with_meridians: | **LSEG** | Bond pricing, yield curves, FX carry trade analysis, options volatility surfaces, macro rates monitoring, and fixed income portfolio review. Powered by LSEG Workspace data. Standalone. | [Read](handbooks/lseg-handbook.md) · [PDF](handbooks/pdf/lseg-handbook.pdf) |
| :classical_building: | **S&P Global** | Company tear sheets, earnings previews, and venture funding digests powered by S&P Capital IQ data via Kensho Technologies. Skills-only (no slash commands). Standalone. | [Read](handbooks/spglobal-handbook.md) · [PDF](handbooks/pdf/spglobal-handbook.pdf) |

---

## How These Handbooks Were Made

These handbooks were generated and audited by coordinated teams of AI agents — 19 agents total at an estimated API cost of ~$70.

**Phase 1 — Creation** (April 2026): 7 parallel agents on Claude Opus 4.6 each read their assigned plugin's complete source code, then wrote comprehensive handbooks in a single pass. All 7 passed quality verification on the first attempt — no enhancement passes needed. Estimated cost: ~$42.

**Phase 2 — Domain Audit** (April 2026): 5 audit agents read every handbook alongside every plugin source file, scoring each on 7 criteria: market context, industry workflow accuracy, domain terminology, plugin feature accuracy, realistic outputs, MCP server accuracy, and edge cases. Average score: 4.5/5. Critical findings: 3 math errors, 2 fabricated MCP sections, missing edge cases.

**Phase 3 — Fixes** (April 2026): 7 fix agents applied all audit findings — correcting math errors, rewriting fabricated MCP sections with actual server data, softening dependency language to match source code, and adding 15+ domain-specific edge cases (hostile M&A, QSBS, RWI, compliance blackouts, illiquid bonds). Estimated cost: ~$28.

For the full breakdown — agent architecture, token usage, cost analysis, and quality metrics — see the [Execution Report](execution-report.md).

---

## Resources

- **Official Plugin Repository:** [anthropics/financial-services-plugins](https://github.com/anthropics/financial-services-plugins) — plugin source code and installation instructions
- **Knowledge Work Plugin Handbooks:** [RationalEyes/claude-cowork-plugin-handbooks](https://github.com/RationalEyes/claude-cowork-plugin-handbooks) — 15 handbooks for general business plugins (marketing, sales, legal, data, engineering, and more)
- **Claude Cowork:** [claude.ai](https://claude.ai) — install plugins directly from Plugin Settings
- **Plugin Installation:** Open Claude Cowork, go to Plugin Settings, and install any Financial Services Plugin with one click

## License

These handbooks are provided under the [Apache 2.0 License](LICENSE).

The plugin source code is maintained by Anthropic at [anthropics/financial-services-plugins](https://github.com/anthropics/financial-services-plugins).

---

*Created by [RationalEyes.ai](https://rationaleyes.ai)*

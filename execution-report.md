# Execution Report: Anthropic Financial Services Plugin Handbooks

**Project:** The Financial Services Stack — 7 Essential Playbooks for Claude Cowork Plugins
**Date:** 2026-04-05
**Orchestrator:** Claude Opus 4.6 (1M context)

---

## At a Glance

```
    19 AI agents deployed           92,837 words written       ~$70 equivalent API cost
    1 model tier used (Opus)        7 handbooks produced       0 human words written
    7 PDFs generated                ~1.1M total tokens         3 phases of execution
```

---

## Phase 1: Handbook Creation (7 Parallel Opus Agents)

| # | Plugin | Words | Tokens | Tool Uses | Duration | Reference Handbook |
|---|--------|------:|-------:|----------:|---------:|-------------------|
| 1 | financial-analysis | 13,393 | 126,658 | 46 | 11.9 min | 14-engineering |
| 2 | investment-banking | 16,053 | 100,038 | 33 | 12.1 min | 01-marketing |
| 3 | equity-research | 12,239 | 137,379 | 40 | 10.0 min | 14-engineering |
| 4 | private-equity | 17,031 | 80,327 | 39 | 12.9 min | 14-engineering |
| 5 | wealth-management | 12,627 | 55,865 | 23 | 9.3 min | 01-marketing |
| 6 | lseg | 10,343 | 62,938 | 27 | 8.7 min | 06-finance |
| 7 | spglobal | 8,000 | 91,560 | 26 | 6.9 min | 06-finance |
| | **Totals** | **89,686** | **654,765** | **234** | **71.8 min** | |

**Wall-clock time:** ~13 minutes (all 7 agents ran in parallel; longest was private-equity at 12.9 min)

---

## Phase 2: Domain Audit (5 Parallel Opus Auditors)

Each auditor read the full handbook AND all plugin source files, scoring 7 criteria on a 1-5 scale.

| Auditor | Handbooks Reviewed | Tokens | Duration |
|---------|-------------------|-------:|---------:|
| audit-fa | Financial Analysis | 109,296 | 2.9 min |
| audit-ib | Investment Banking | 102,340 | 2.5 min |
| audit-er | Equity Research | 118,172 | 2.6 min |
| audit-pe-wm | Private Equity + Wealth Mgmt | 108,402 | 3.8 min |
| audit-lseg-spg | LSEG + S&P Global | 129,678 | 3.3 min |
| | **Totals** | **567,888** | **15.1 min** |

### Audit Scores

| Handbook | Overall | Market Context | Workflow | Terminology | Feature Accuracy | Outputs | MCP Accuracy | Edge Cases |
|----------|--------:|---------------:|---------:|------------:|-----------------:|--------:|-------------:|-----------:|
| Financial Analysis | 4.4 | 5 | 5 | 5 | 4 | 4 | 5 | 5 |
| Investment Banking | 4.4 | 4 | 5 | 5 | 4 | 5 | 5 | 4 |
| Equity Research | 4.3 | 5 | 5 | 5 | 4 | 5 | 3 | 4 |
| Private Equity | 4.6 | 5 | 5 | 5 | 4.5 | 4.5 | 5 | 4.5 |
| Wealth Management | 4.7 | 4.5 | 5 | 5 | 4.5 | 5 | 5 | 4.5 |
| LSEG | 4.5 | 5 | 5 | 5 | 5 | 4 | 5 | 4 |
| S&P Global | 4.5 | 4 | 5 | 5 | 5 | 4 | 5 | 4 |
| **Average** | **4.5** | **4.6** | **5.0** | **5.0** | **4.4** | **4.5** | **4.7** | **4.3** |

### Critical Findings

| Category | Count | Details |
|----------|------:|---------|
| Math errors | 3 | PE sensitivity table, LSEG carry-to-vol ratio, FA LBO Sources & Uses |
| Fabricated MCP sections | 2 | IB and ER invented generic server categories instead of listing actual 11 |
| Dependency overstatement | 5 | All add-on handbooks said "requires" when plugin.json declares no dependency |
| Missing edge cases | 15+ | Hostile M&A, QSBS, RWI, compliance blackouts, illiquid bonds, etc. |
| Missing market context | 3 | IB (junior retention), WM (great wealth transfer), PE (dry powder) |

---

## Phase 3: Targeted Fixes (7 Parallel Opus Agents)

| Agent | Handbook | Fixes Applied | Tokens | Duration |
|-------|----------|:-------------:|-------:|---------:|
| fix-fa | Financial Analysis | 5 | 61,719 | 3.5 min |
| fix-ib | Investment Banking | 4 | 75,893 | 5.0 min |
| fix-er | Equity Research | 5 | 63,107 | 3.4 min |
| fix-pe | Private Equity | 4 | 63,587 | 3.2 min |
| fix-wm | Wealth Management | 4 | 51,022 | 2.4 min |
| fix-lseg | LSEG | 3 | 49,921 | 3.0 min |
| fix-spg | S&P Global | 4 | 33,506 | 1.6 min |
| | **Totals** | **29** | **398,755** | **22.1 min** |

### Key Fixes Applied

- **LBO Sources & Uses** rebalanced at $4,060M (was $3,940M vs $4,040M with confusing OID plug)
- **DCF base case** adjusted to $126.68 implied price (was $67.32, an unrealistic 47.6% downside)
- **PE sensitivity table** corrected — all cells now monotonically increasing with exit multiple
- **LSEG carry-to-vol** recalculated — carry figures updated to match 0.72 ratio header
- **MCP sections** in IB and ER rewritten with actual 11 servers (Daloopa, Morningstar, FactSet, etc.)
- **Dependency language** softened across all 5 add-on handbooks from "requires" to "recommended companion"
- **15+ edge cases** added: hostile M&A, go-shop provisions, stapled financing, QSBS, 1031 exchanges, NUA, backdoor Roth, RWI, earnout structures, compliance blackouts, MNPI, MiFID II audit trails, illiquid bonds, recently IPO'd companies, emerging markets

---

## Cost Summary

| Phase | Agents | Tokens | Est. Cost |
|-------|-------:|-------:|----------:|
| Phase 1: Creation | 7 + 1 orchestrator | ~705K | ~$42 |
| Phase 2: Audit | 5 | ~568K | ~$15 |
| Phase 3: Fixes | 7 | ~399K | ~$13 |
| **Total** | **19 + 1 orchestrator** | **~1.67M** | **~$70** |

---

## Final Handbook Inventory (Post-Audit)

| # | Handbook | Plugin | Version | Words | Skills | Commands | Author |
|---|----------|--------|---------|------:|-------:|---------:|--------|
| 1 | financial-analysis-handbook.md | financial-analysis | 0.1.0 | 13,573 | 11 | 8 | Anthropic FSI |
| 2 | investment-banking-handbook.md | investment-banking | 0.2.0 | 17,026 | 9 | 7 | Anthropic |
| 3 | equity-research-handbook.md | equity-research | 0.1.0 | 12,786 | 9 | 9 | Anthropic FSI |
| 4 | private-equity-handbook.md | private-equity | 0.1.0 | 17,372 | 10 | 10 | Anthropic FSI |
| 5 | wealth-management-handbook.md | wealth-management | 0.1.0 | 13,314 | 6 | 6 | Anthropic FSI |
| 6 | lseg-handbook.md | lseg | 1.0.0 | 10,526 | 8 | 8 | LSEG |
| 7 | spglobal-handbook.md | spglobal | 1.0.0 | 8,240 | 3 | 0 | Kensho (S&P Global) |
| | **Totals** | | | **92,837** | **56** | **48** | |

---

## Architecture Notes

- **Core + Companion model:** The `financial-analysis` plugin hosts all 11 MCP servers. The 4 Anthropic companion plugins (investment-banking, equity-research, private-equity, wealth-management) are designed to complement the core and can leverage its data connections when both are installed. Each companion plugin works standalone with manually-provided data.
- **Partner plugins are standalone:** `lseg` (LSEG Workspace Data API) and `spglobal` (Kensho/S&P Capital IQ) have their own MCP servers and operate independently.
- **S&P Global is skills-only:** No slash commands — all 3 capabilities are triggered conversationally.
- **claude-in-office excluded:** Deployment/admin tool, not a domain plugin. Mentioned in the financial-analysis handbook appendix.

---

## Comparison: Knowledge Work vs. Financial Services

| Metric | Knowledge Work (Phase 1+2) | Financial Services |
|--------|---------------------------:|-------------------:|
| Handbooks | 15 | 7 |
| Total words | 181,534 | 92,837 |
| Avg. words/handbook | 12,102 | 13,262 |
| Model used | Sonnet (creation) + Opus (enhancement) | Opus (all phases) |
| Enhancement passes | 4 (design, engineering, HR, operations) | 0 |
| Domain audit | No | Yes (5 auditors, 7 criteria) |
| Audit-driven fixes | No | Yes (7 fix agents, 29 fixes) |
| PDFs generated | 17 | 7 |

**Key lessons confirmed:**
1. Using Opus for initial creation eliminated enhancement passes entirely
2. Domain auditing with source file cross-referencing catches fabrications that word-count and structure checks miss
3. The audit-then-fix pipeline (Phase 2 + 3) added ~$28 in cost but caught 3 math errors, 2 fabricated MCP sections, and 15+ missing edge cases — a worthwhile quality investment

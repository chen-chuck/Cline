# Proposal 2: G/L Account & Master Data Restructuring

## Overview

IFRS 18 requires every income statement line item to be classified into one of five categories. For SAP customers, this means every **P&L G/L account** must be mapped to an IFRS 18 category. This document proposes how to assess, restructure, and enhance G/L master data to support IFRS 18 compliance.

---

## 1. Current State Assessment

Most SAP customers have G/L accounts organized by **nature** (what type of income/expense) rather than by **IFRS 18 category**. The chart of accounts was designed for operational and tax reporting, not for IFRS 18 presentation.

### Common Issues

| Issue | Example | IFRS 18 Problem |
|-------|---------|-----------------|
| **Generic account descriptions** | "Other Income", "Miscellaneous Expense" | Cannot determine classification from description alone; AI confidence is low |
| **Mixed-category accounts** | "Foreign Exchange Gains/Losses" posts FX from both operating and financing items | IFRS 18 requires FX to follow the category of the underlying item |
| **Associates in a single line** | "Share of Profit of Associates" — one account for all | IFRS 18 requires disaggregation between Operating and Investing |
| **No IFRS 18 metadata** | No field on the G/L account indicating its IFRS 18 category | Classification exists only in the FSV, not on the account master data |
| **Inconsistent across entities** | Entity A uses account 660000 for bank interest; Entity B uses it for investment income | Same account number maps to different IFRS 18 categories |
| **Dormant accounts** | Accounts unused for years, still assigned in FSV | Clutter; confuse maintenance; may cause errors if reactivated |
| **Untranslated descriptions** | Descriptions in local language only | AI cannot analyze; manual translation barrier |

---

## 2. Proposed Master Data Enhancements

### 2.1 New Classification Fields on G/L Account Master

To support IFRS 18 compliance and enable AI-driven FSV management, the following fields should be added to the G/L account master record:

| New Field | Purpose | Example Values |
|-----------|---------|----------------|
| **IFRS 18 Category** | Primary classification | Operating, Investing, Financing, Income Tax, Discontinued |
| **IFRS 18 Subcategory** | Detailed classification within category | Revenue, Cost of Sales, SG&A, R&D, Other Operating Income, Other Operating Expense, Depreciation & Amortization, Investment Income, Share of Associates, Disposal Gains, Finance Costs, Finance Income, FX on Financing, Current Tax, Deferred Tax |
| **MPM Relevant** | Whether this account participates in a Management-Defined Performance Measure | Yes / No (+ MPM name if Yes) |
| **Classification Confidence** | AI agent's confidence in the classification | 0-100% (informational; for governance tracking) |
| **Classification Source** | How the classification was determined | AI-Proposed, Human-Assigned, Policy-Derived, Default |
| **Last Classification Review** | Date of the most recent human review | Date field |

These fields ensure that IFRS 18 classification is an **inherent property of the account**, not just a position in an external FSV hierarchy. This makes classification portable across FSVs, reportable in queries, and auditable at the account level.

### 2.2 Account Description Standardization

Standardized naming conventions dramatically improve AI classification accuracy. Ambiguous or abbreviated descriptions are the #1 cause of low confidence scores.

**Current state (inconsistent):**
```
660000 - Interest Inc
660100 - Int. Income Bank
660200 - Interest revenue - deposits
660300 - Zinsertrag                    ← German, untranslated
660400 - Int inc                       ← Abbreviated
```

**Proposed standard (consistent):**
```
660000 - Interest Income - General
660100 - Interest Income - Bank Deposits
660200 - Interest Income - Fixed Deposits
660300 - Interest Income - Money Market
660400 - Interest Income - Short-term Investments
```

**Naming Convention**: `[Income/Expense Type] - [Subcategory] - [Specifics]`

Benefits:
- AI can reliably parse the description to determine classification
- Human reviewers can quickly understand what the account is for
- Consistency across entities enables cross-entity comparisons
- Translations are easier when the source language is standardized

---

## 3. Account Splitting Recommendations

Certain existing accounts **must be split** to comply with IFRS 18's requirement that income/expenses be classified in the same category as their underlying item.

### 3.1 Foreign Exchange Accounts

**Problem**: Many entities have a single "FX Gains/Losses" account that receives postings from:
- Trade receivables/payables (Operating)
- Bank borrowings (Financing)
- Investment assets (Investing)

**IFRS 18 Requirement**: FX must follow the category of the underlying item (¶B31-B33).

**Proposed Split**:

| Current Account | Split Into | IFRS 18 Category |
|----------------|-----------|-------------------|
| 680000 - FX Gains/Losses | **680010** - FX on Trade Receivables/Payables | **Operating** |
| | **680020** - FX on Bank Borrowings | **Financing** |
| | **680030** - FX on Lease Liabilities | **Financing** |
| | **680040** - FX on Investment Assets | **Investing** |

**Alternative approach**: If account splitting is not feasible (e.g., legacy posting logic), the entity can keep the single account but must perform **period-end reclassification entries** to move the financing and investing portions to the correct categories. The AI agent can automate the calculation of these reclassification entries based on posting analysis.

### 3.2 Associates & Joint Ventures

**Problem**: A single account captures the entity's share of profit from all associates and JVs.

**IFRS 18 Requirement**: Share of profit must be disaggregated between Operating (associates integral to main business) and Investing (associates held as financial investments) (¶60-65).

**Proposed Split**:

| Current Account | Split Into | IFRS 18 Category |
|----------------|-----------|-------------------|
| 675000 - Share of Profit of Associates | **675010** - Share of Profit - Operating Associates | **Operating** |
| | **675020** - Share of Profit - Investment Associates | **Investing** |

The classification of each associate as "operating" or "investing" depends on the entity's relationship with that associate and must be determined by Group Accounting based on the accounting policy.

### 3.3 Mixed-Use "Other" Accounts

**Problem**: Accounts like "Other Income" or "Other Expenses" receive postings of different natures.

**IFRS 18 Requirement**: Each item must be classified in its correct category.

**Proposed approach**:

| Current Account | Analysis | Recommendation |
|----------------|----------|----------------|
| 650000 - Other Income | AI analyzes posting patterns: 60% scrap sales (Operating), 25% rental income (potentially Investing), 15% misc (Operating) | Split: **650010** Other Operating Income, **650020** Investment Property Income |
| 690000 - Other Expenses | AI analyzes: 80% misc operating, 20% investment write-offs | Split: **690010** Other Operating Expenses, **690020** Investment Write-offs (Investing) |

---

## 4. AI-Driven Classification — How It Works

### 4.1 What the AI Agent Analyzes

For each G/L account, the AI agent examines:

| Input | Source | What It Reveals |
|-------|--------|-----------------|
| **Account description** (short & long) | G/L master data | Primary indicator of the account's purpose |
| **Account group** | G/L master data | Groups accounts by type (revenue, expense, etc.) |
| **P&L statement type** | G/L master data | Revenue side vs. expense side |
| **Functional area** | G/L master data / posting | Links to organizational function (sales, admin, R&D, etc.) |
| **Current FSV node** | FSV configuration | Where the account is currently assigned (starting point) |
| **Accounting policy rules** | Uploaded document | Entity-specific classification rules |
| **IFRS 18 decision tree** | Built-in knowledge | Standard classification logic |
| **Similar accounts** | Pattern matching | How similar accounts have been classified |
| **Posting patterns** (optional) | Trial balance / line items | What type of transactions actually post to this account |

### 4.2 Classification Decision Tree

The AI applies this logic for each account:

```
START: Is this a P&L account?
  │
  ├─ No → Not applicable (Balance Sheet)
  │
  └─ Yes → Step 1: Is it Income Tax?
              │
              ├─ Yes → INCOME TAX
              │   (keywords: tax, deferred tax, current tax, income tax)
              │
              └─ No → Step 2: Is it Discontinued Operations?
                        │
                        ├─ Yes → DISCONTINUED OPERATIONS
                        │   (keywords: discontinued, IFRS 5, held for sale)
                        │
                        └─ No → Step 3: Is it Financing-related?
                                  │
                                  ├─ Yes → FINANCING
                                  │   (keywords: interest expense, lease interest,
                                  │    borrowing costs, unwinding of discount,
                                  │    finance cost, FX on debt/loans)
                                  │
                                  └─ No → Step 4: Is it Investing-related?
                                            │
                                            ├─ Yes → INVESTING
                                            │   (keywords: dividend income, investment
                                            │    income, disposal of investments,
                                            │    fair value - investments, share of
                                            │    profit - investment associates)
                                            │
                                            └─ No → OPERATING (residual)
                                                (everything else: revenue, COGS,
                                                 SG&A, R&D, depreciation, FX on
                                                 operating items, etc.)
```

### 4.3 Confidence Scoring

Each classification receives a confidence score based on:

| Factor | Weight | Description |
|--------|:------:|-------------|
| **Description clarity** | 30% | How clearly the account description indicates the IFRS 18 category. "Interest Expense on Bank Loans" → high clarity. "Other Income" → low clarity. |
| **Policy alignment** | 25% | How well the classification matches rules in the entity's accounting policy document |
| **Pattern match** | 20% | How well the account matches known classification patterns from the IFRS 18 knowledge base |
| **Current FSV consistency** | 15% | Whether the proposed classification is consistent with where the account currently sits in the FSV |
| **Balance materiality** | 10% | Higher-balance accounts receive slightly lower confidence (more conservative) to ensure they get reviewed |

**Confidence thresholds:**

| Level | Score | Routing |
|-------|:-----:|---------|
| **High** | ≥ 90% | Auto-assigned to FSV node; included in batch review |
| **Medium** | 70-89% | Sent to Local Controller for individual review |
| **Low** | < 70% | Escalated to Group Accounting for manual classification |

---

## 5. Full Classification Example

The following table illustrates how the AI Agent would classify a representative set of G/L accounts:

| G/L Acct | Description | Acct Group | Current FSV Node | → IFRS 18 Category | → Subcategory | → FSV Node | Conf. |
|:--------:|-------------|------------|------------------|:-------------------:|---------------|:----------:|:-----:|
| 400000 | Revenue - Domestic Sales | Revenue | Revenue | **Operating** | Revenue | 1110 | 99% |
| 400100 | Revenue - Export Sales | Revenue | Revenue | **Operating** | Revenue | 1110 | 99% |
| 400200 | Revenue - Services | Revenue | Revenue | **Operating** | Revenue | 1110 | 98% |
| 401000 | Sales Returns & Allowances | Rev. Adj. | Revenue | **Operating** | Revenue | 1130 | 97% |
| 500000 | Raw Materials Consumed | COGS | Cost of Sales | **Operating** | Cost of Sales | 1210 | 98% |
| 510000 | Direct Labor Costs | COGS | Cost of Sales | **Operating** | Cost of Sales | 1220 | 97% |
| 520000 | Manufacturing Overhead | COGS | Cost of Sales | **Operating** | Cost of Sales | 1230 | 95% |
| 600000 | Salaries - Sales Staff | Personnel | SG&A | **Operating** | SG&A | 1310 | 96% |
| 601000 | Salaries - Admin Staff | Personnel | SG&A | **Operating** | G&A | 1410 | 96% |
| 610000 | Marketing & Advertising | Oper. Exp. | SG&A | **Operating** | SG&A | 1320 | 95% |
| 620000 | Depreciation - PP&E | Depreciation | Operating | **Operating** | Depr. & Amort. | 1810 | 97% |
| 621000 | Amortization - Intangibles | Depreciation | Operating | **Operating** | Depr. & Amort. | 1820 | 97% |
| 622000 | Depreciation - ROU Assets | Depreciation | Operating | **Operating** | Depr. & Amort. | 1830 | 96% |
| 630000 | R&D Expenses | Oper. Exp. | R&D | **Operating** | R&D | 1510 | 94% |
| 640000 | Impairment Loss - PP&E | Oper. Exp. | Other Exp. | **Operating** | Other Oper. Exp. | 1710 | 92% |
| 650000 | Other Income | Revenue | Other Income | ⚠ **REVIEW** | — | — | 58% |
| 660000 | Interest Income - Bank | Financial | Fin. Income | **Financing** | Finance Income | 3210 | 91% |
| 660100 | Interest Income - Investments | Financial | Fin. Income | **Investing** | Invest. Income | 2120 | 88% |
| 670000 | Dividend Income | Financial | Fin. Income | **Investing** | Invest. Income | 2110 | 94% |
| 675000 | Share of Profit - Associates | Financial | Associates | ⚠ **SPLIT** | — | — | 45% |
| 680000 | FX Gains/Losses | Financial | FX | ⚠ **SPLIT** | — | — | 40% |
| 690000 | Interest Expense - Loans | Financial | Fin. Expense | **Financing** | Finance Costs | 3110 | 96% |
| 691000 | Interest on Lease Liabilities | Financial | Fin. Expense | **Financing** | Finance Costs | 3130 | 95% |
| 695000 | Unwinding of Discount | Financial | Fin. Expense | **Financing** | Finance Costs | 3140 | 93% |
| 700000 | Current Income Tax | Tax | Tax | **Income Tax** | Current Tax | 4100 | 99% |
| 710000 | Deferred Tax | Tax | Tax | **Income Tax** | Deferred Tax | 4200 | 99% |
| 750000 | Gain on Disposal of Investments | Financial | Other Income | **Investing** | Disposal Gains | 2300 | 89% |

**Legend**: Accounts marked with ⚠ require human review — either because the description is ambiguous or because the account must be split to comply with IFRS 18.
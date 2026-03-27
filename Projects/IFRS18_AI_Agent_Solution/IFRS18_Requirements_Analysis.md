# IFRS 18 Requirements Analysis

## 1. Overview of IFRS 18 — Presentation and Disclosure in Financial Statements

IFRS 18 (effective January 1, 2027) replaces IAS 1 and introduces fundamental changes to how companies present their financial statements, particularly the **Income Statement (Statement of Profit or Loss)**.

## 2. Key Changes from IAS 1 to IFRS 18

### 2.1 New Income Statement Structure

IFRS 18 mandates a **prescribed structure** for the income statement with five defined categories:

| Category | Description | Examples |
|----------|-------------|----------|
| **Operating** | Revenue and expenses from main business activities | Revenue, COGS, SG&A, R&D, impairments on trade receivables |
| **Investing** | Income/expenses from assets generating returns individually and largely independently | Interest income on deposits, dividend income, share of profit of associates, gains/losses on disposal of investments |
| **Financing** | Income/expenses from liabilities related to raising finance | Interest expense on borrowings, lease liability interest, FX gains/losses on financing |
| **Income Tax** | Tax expense | Current tax, deferred tax |
| **Discontinued Operations** | Results from discontinued operations | Per IFRS 5 |

### 2.2 New Subtotals Required

IFRS 18 requires two new **defined subtotals**:

1. **Operating Profit** — Mandatory subtotal after the operating category
2. **Profit Before Financing and Income Tax** — Mandatory subtotal after operating + investing

```
Revenue                                          XXX
Cost of Sales                                   (XXX)
Gross Profit                                     XXX
Other Operating Income                            XXX
Selling & Distribution Expenses                 (XXX)
Administrative Expenses                         (XXX)
Research & Development                          (XXX)
Other Operating Expenses                        (XXX)
───────────────────────────────────────────────────
OPERATING PROFIT                                 XXX   ← New mandatory subtotal
───────────────────────────────────────────────────
Share of profit of associates                     XXX
Interest income (non-financing)                   XXX
Dividend income                                   XXX
Gains on disposal of investments                  XXX
───────────────────────────────────────────────────
PROFIT BEFORE FINANCING AND INCOME TAX           XXX   ← New mandatory subtotal
───────────────────────────────────────────────────
Interest expense                                (XXX)
Other financing costs                           (XXX)
Foreign exchange gains/losses on financing      (XXX)
───────────────────────────────────────────────────
PROFIT BEFORE TAX                                XXX
───────────────────────────────────────────────────
Income tax expense                              (XXX)
───────────────────────────────────────────────────
PROFIT FOR THE PERIOD                            XXX
```

### 2.3 Management-Defined Performance Measures (MPMs)

- Companies may present **additional subtotals** (MPMs) beyond the required ones
- MPMs must be **reconciled** to the nearest IFRS-defined subtotal
- MPMs must be disclosed in the **notes** with clear definitions

### 2.4 Classification Principles

| Principle | Rule |
|-----------|------|
| **Default = Operating** | All income/expenses are operating unless specifically classified as investing or financing |
| **Investing** | Returns from assets that generate returns individually and largely independently from other resources |
| **Financing** | Transactions that relate only to raising finance (including lease liabilities) |
| **No choice** | Classification is based on the nature of the entity's main business activities |

### 2.5 Special Entity Considerations

- **Entities with specified main business activities** (banks, insurers, investment entities) have modified classification rules
- For these entities, investing/financing income may be classified as operating

## 3. Impact on SAP S/4HANA Financial Reporting

### 3.1 Chart of Accounts Impact

| Area | Impact | Action Required |
|------|--------|-----------------|
| G/L Account Master Data | Account descriptions may need updating to align with IFRS 18 categories | Review and update `SKAT` descriptions |
| Account Groups | May need new groups for operating/investing/financing | Configure new account groups |
| FSV Structure | Must be restructured to produce IFRS 18 compliant P&L | Rebuild FSV nodes and assignments |
| Functional Area | May complement IFRS 18 classification | Review derivation rules |

### 3.2 Financial Statement Version (FSV) Impact

The FSV in SAP (`FAGL_FIKRS` / transaction `OB58`) must be restructured to reflect:

1. **Operating** node with sub-nodes for:
   - Revenue
   - Cost of Sales
   - Selling & Distribution
   - Administrative Expenses
   - R&D Expenses
   - Other Operating Income/Expenses
2. **Operating Profit** subtotal node
3. **Investing** node with sub-nodes for:
   - Share of profit of associates
   - Interest income (non-financing)
   - Dividend income
   - Investment gains/losses
4. **Profit Before Financing and Income Tax** subtotal node
5. **Financing** node with sub-nodes for:
   - Interest expense
   - Lease liability interest
   - Other financing costs
   - FX on financing
6. **Profit Before Tax** subtotal node
7. **Income Tax** node
8. **Profit for the Period** subtotal

### 3.3 Reporting Tools Impact

| Tool | Impact |
|------|--------|
| Financial Statement reports (`S_ALR_87012284`) | New FSV required |
| SAP Analytics Cloud (SAC) | Dashboard redesign needed |
| Group Reporting | Consolidation FSV alignment |
| Disclosure Management | Template updates for IFRS 18 notes |

## 4. Gap Analysis Framework

### 4.1 Current State Assessment Checklist

- [ ] Document current FSV structure (nodes, hierarchy, account assignments)
- [ ] Export current G/L account master data (account number, description, account group, P&L type)
- [ ] Map current P&L line items to IAS 1 categories
- [ ] Identify Management Performance Measures currently in use
- [ ] Document current reporting templates and dashboards

### 4.2 Target State Definition

- [ ] Define IFRS 18 compliant FSV node hierarchy
- [ ] Map each G/L account to IFRS 18 category (Operating / Investing / Financing / Tax)
- [ ] Define new subtotal nodes (Operating Profit, Profit Before Financing & Tax)
- [ ] Define MPMs and their reconciliation to IFRS subtotals
- [ ] Design new reporting templates

### 4.3 Transition Planning

- [ ] Identify accounts requiring reclassification
- [ ] Determine dual-reporting needs (parallel IAS 1 and IFRS 18 for comparison period)
- [ ] Plan FSV creation/migration timeline
- [ ] Define testing and validation approach
- [ ] Training plan for finance team
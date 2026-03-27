# IFRS 18 — Requirements & Business Impact

## 1. What Is IFRS 18?

**IFRS 18** *Presentation and Disclosure in Financial Statements* was issued by the IASB and replaces **IAS 1** *Presentation of Financial Statements*. It is effective for annual reporting periods beginning on or after **1 January 2027**, with earlier application permitted.

IFRS 18 introduces the most significant changes to income statement presentation in over two decades. While the balance sheet and cash flow statement are largely unaffected, the **statement of profit or loss (income statement)** is fundamentally restructured.

---

## 2. What Changes

### 2.1 From IAS 1 to IFRS 18 — Key Differences

| Aspect | IAS 1 (Current) | IFRS 18 (New) |
|--------|-----------------|----------------|
| **Income statement categories** | Entity defines its own groupings | **Five mandatory categories**: Operating, Investing, Financing, Income Tax, Discontinued Operations |
| **Required subtotals** | Only "Profit or Loss" is mandatory | **Two new mandatory subtotals**: Operating Profit and Profit Before Financing and Income Tax |
| **Classification basis** | Entity chooses; broad flexibility | Must classify into defined categories; **Operating is the residual** (default) category |
| **Associates & Joint Ventures** | Share of profit shown as a single line | Must be **disaggregated** between Operating and Investing |
| **Foreign exchange gains/losses** | Typically grouped together | Must be classified in the **same category as the underlying item** |
| **Management-Defined Performance Measures (MPMs)** | Not regulated by IFRS | Must be **disclosed in notes** with reconciliation to IFRS subtotals |
| **Aggregation & disaggregation** | General principles | **Enhanced specific guidance** on when to combine or separate line items |

### 2.2 The New Income Statement Structure

IFRS 18 mandates the following structure:

```
Revenue
─ Cost of Sales / Operating Expenses
─────────────────────────────────────────────────
  OPERATING PROFIT                                ← NEW mandatory subtotal
─────────────────────────────────────────────────
+ Investing income / expenses
+ Share of profit of associates (investing portion)
─────────────────────────────────────────────────
  PROFIT BEFORE FINANCING AND INCOME TAX          ← NEW mandatory subtotal
─────────────────────────────────────────────────
± Finance income / Finance costs
─────────────────────────────────────────────────
  PROFIT BEFORE TAX
─ Income tax expense
─────────────────────────────────────────────────
  PROFIT FROM CONTINUING OPERATIONS
± Discontinued operations
─────────────────────────────────────────────────
  PROFIT FOR THE PERIOD
```

### 2.3 The Five Categories — Detailed Classification Rules

#### Operating (Residual Category)
- **Everything** that does not fall into another category
- Revenue, cost of sales, selling & distribution, general & administrative, R&D, other operating items
- FX gains/losses related to operating items (e.g., trade receivables, trade payables)
- Share of profit of associates/JVs that are **integral to the entity's main business activities**
- **Key principle**: If there's no specific reason to classify elsewhere, it's Operating

#### Investing
- Income and expenses from assets/investments held **independently** of the entity's other resources
- Dividend income from equity investments, interest income on investment assets
- Gains/losses on disposal of investments, fair value changes on investment property
- Share of profit of associates/JVs that are **not integral** to main business activities
- **Key principle**: Returns on assets held separately from operating activities

#### Financing
- Income and expenses from liabilities that arise from transactions involving **only the raising of finance**
- Interest expense on bank borrowings, bonds, notes payable
- Interest on lease liabilities (IFRS 16)
- Unwinding of discount on provisions (time value of money)
- FX gains/losses on financing instruments
- Finance income (e.g., interest on cash balances) unless it qualifies as investing
- **Key principle**: Cost of and income from the entity's financing activities

#### Income Tax
- Current income tax expense/benefit
- Deferred tax expense/benefit
- No material change from current practice, but now an explicitly separate category

#### Discontinued Operations
- Per IFRS 5, presented net of tax as a single amount
- Remains largely unchanged from current requirements

### 2.4 Special Classification Considerations

| Topic | IFRS 18 Requirement | Practical Implication |
|-------|---------------------|----------------------|
| **Entities with specified main business activities** | Banks, insurers, and investment entities have modified classification rules. Items that are "investing" for a manufacturer may be "operating" for a bank. | Entity type must be identified first; classification defaults change accordingly |
| **Foreign exchange** | FX gains/losses must be classified in the same category as the underlying item that gave rise to them | FX accounts that mix operational and financing FX must be **split** or **reclassified** using additional dimensions |
| **Associates & Joint Ventures** | Share of profit must be split between Operating (if integral to main business) and Investing (if held as a financial investment) | Requires analysis of each associate/JV relationship; may need new G/L accounts |
| **Hybrid / complex instruments** | Classification depends on the nature of the instrument's income/expense components | Case-by-case analysis; may need new account structures |
| **Management-Defined Performance Measures** | MPMs (e.g., "Adjusted EBITDA") must be disclosed in notes, reconciled to the nearest IFRS subtotal, and must not be given more prominence than IFRS measures | Reporting structure must tag accounts that are included/excluded from MPMs |
| **Comparative periods** | Entities must restate comparative period income statements under IFRS 18 format | FSV changes must be applied retrospectively for comparatives |

---

## 3. Who Is Affected

### 3.1 Stakeholder Impact Map

| Stakeholder | Impact Level | What Changes for Them |
|-------------|:---:|------|
| **CFO / Group Controller** | 🔴 High | Must approve new classification policy; must sign off on new income statement presentation; will face investor/analyst questions about the new format |
| **Group Accounting / IFRS Specialists** | 🔴 High | Must define the classification rules for every IFRS 18 category, especially edge cases (FX, associates, investing vs. financing); must design the FSV |
| **Local Entity Controllers** | 🔴 High | Must ensure local postings align with IFRS 18 categories; may need to split or reclassify accounts; must review AI proposals |
| **External Reporting Team** | 🔴 High | Must redesign the income statement layout, update all note disclosures, prepare MPM reconciliations |
| **Internal Audit** | 🟡 Medium | Must verify classification consistency across entities and periods; will audit the AI agent's decisions |
| **IT / Finance Systems** | 🟡 Medium | Must update FSV configuration, G/L master data, potentially posting logic and account determination |
| **External Auditors** | 🟡 Medium | Will scrutinize classification decisions, especially borderline items; will test the FSV structure |
| **Investors / Analysts** | 🟢 Low (recipients) | Will receive more structured and comparable income statements; may need to adjust their models |

### 3.2 Scale of the Challenge

For a typical multinational SAP customer:

| Dimension | Typical Scale |
|-----------|---------------|
| Number of P&L G/L accounts to classify | **500 – 3,000+** |
| Number of legal entities using the FSV | **10 – 200+** |
| Accounts requiring reclassification to new categories | **15% – 30%** of P&L accounts |
| Accounts requiring splitting (FX, associates, mixed) | **3% – 8%** of P&L accounts |
| New G/L accounts to create (for disaggregation) | **20 – 100+** |
| Number of FSVs to update (group, legal, country) | **2 – 10** |
| Ongoing: new accounts created per year | **20 – 100+** |
| Ongoing: accounting policy changes per year | **2 – 5** |

### 3.3 The Cost of Manual FSV Management

Without AI assistance, every account must be manually reviewed by a finance expert who:
1. Reads the account description
2. Checks the account's posting behavior (what gets posted here?)
3. Consults the accounting policy (what does the policy say about this type of income/expense?)
4. Applies the IFRS 18 decision tree (is it Operating, Investing, or Financing?)
5. Assigns it to the correct FSV node
6. Documents the rationale

**Effort estimate**: 3–10 minutes per account × hundreds of accounts = **weeks of dedicated effort**

**Recurring**: Every new account, every policy change, every organizational restructuring triggers another round.

**Risk**: Inconsistent interpretation across reviewers, classification errors, undocumented rationale, accounts falling through the cracks.

---

## 4. The Cost of Getting It Wrong

| Risk | Consequence |
|------|-------------|
| **Misclassified account** | Income statement line items are misstated; Operating Profit or Profit Before Financing & Tax is wrong; audit finding or qualification |
| **Unassigned account in FSV** | Balance is omitted from the income statement; completeness failure; material misstatement risk |
| **Inconsistent classification across entities** | Consolidation errors; group financial statements show Operating Profit that is not the sum of subsidiary Operating Profits |
| **FX in wrong category** | Directly violates IFRS 18 requirements; restatement risk if material |
| **Associates not disaggregated** | Non-compliant presentation; auditor finding; restatement |
| **MPM not reconcilable** | Disclosure deficiency; regulatory scrutiny; loss of investor confidence |
| **Late discovery during close** | Extended close cycle; pressure on reporting team; risk of filing delays |
| **Inconsistent comparatives** | If current year uses IFRS 18 but comparatives are not properly restated, the statements are non-compliant |

---

## 5. Timeline Considerations

| Milestone | Date | Implication |
|-----------|------|-------------|
| IFRS 18 issued | April 2024 | Standard is final; no more changes expected |
| Effective date | **1 January 2027** | First annual period where IFRS 18 is mandatory |
| First IFRS 18 statements | **Q1 2028** (for Dec year-end) or **Q2 2027** (for interim reporting) | Must be ready by first interim reporting date |
| Comparative periods | **1 January 2026** | Comparative year must also be presented under IFRS 18 — meaning FSV should ideally be ready by start of 2026 |
| Early adoption | Permitted from now | Some entities may choose to adopt early for competitive advantage |

**Bottom line**: The window to prepare is **now**. Entities need to:
1. Define their IFRS 18 classification policy (2025)
2. Restructure G/L accounts and FSV (2025-2026)
3. Test with parallel reporting (2026)
4. Go live with IFRS 18 reporting (2027)
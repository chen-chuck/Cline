# Proposal 3: Reporting Structure — FSV Design

## Overview

The Financial Statement Version (FSV) is the SAP configuration object that defines how G/L accounts are organized into the income statement hierarchy. Under IFRS 18, the FSV must be redesigned to reflect the five mandatory categories and two new subtotals.

---

## 1. FSV Design Principles

| Principle | Description |
|-----------|-------------|
| **Complete Coverage** | Every P&L G/L account must be assigned to exactly one FSV node. The "Not Assigned" bucket must always be empty. |
| **IFRS 18 Category Alignment** | Top-level nodes map 1:1 to the five IFRS 18 categories |
| **Mandatory Subtotals** | The FSV must produce Operating Profit and Profit Before Financing & Income Tax as subtotals |
| **Presentation Flexibility** | Within Operating, sub-nodes can support "by function" (COGS, SG&A, R&D) or "by nature" (personnel, materials, depreciation) depending on entity preference |
| **MPM Traceability** | Nodes should enable easy identification of accounts included/excluded from Management-Defined Performance Measures |
| **Multi-Entity Compatibility** | The FSV should work for all entities in the group, with entity-specific overrides only where necessary |
| **Expandability** | Node numbering allows room for new sub-nodes without restructuring |

---

## 2. Target FSV Hierarchy

```
IFRS18_IS — IFRS 18 Income Statement
│
├── 1000 OPERATING
│   │
│   ├── 1100 Revenue
│   │   ├── 1110 Revenue from Contracts with Customers
│   │   ├── 1120 Other Revenue
│   │   └── 1130 Revenue Adjustments (returns, discounts, rebates)
│   │
│   ├── 1200 Cost of Sales
│   │   ├── 1210 Raw Materials & Consumables Used
│   │   ├── 1220 Direct Labor Costs
│   │   ├── 1230 Manufacturing Overhead
│   │   └── 1240 Inventory Write-downs & Adjustments
│   │
│   │   ── GROSS PROFIT (1100 + 1200) ──   [optional subtotal]
│   │
│   ├── 1300 Selling & Distribution Expenses
│   │   ├── 1310 Sales Personnel Costs
│   │   ├── 1320 Marketing & Advertising
│   │   ├── 1330 Distribution & Logistics Costs
│   │   └── 1340 Sales Commissions
│   │
│   ├── 1400 General & Administrative Expenses
│   │   ├── 1410 Administrative Personnel Costs
│   │   ├── 1420 Office & Facility Costs
│   │   ├── 1430 Professional & Consulting Fees
│   │   ├── 1440 Insurance Costs
│   │   └── 1450 IT & Communication Costs
│   │
│   ├── 1500 Research & Development Expenses
│   │   ├── 1510 R&D Personnel Costs
│   │   └── 1520 R&D Materials, Services & Licenses
│   │
│   ├── 1600 Other Operating Income
│   │   ├── 1610 Government Grants & Subsidies
│   │   ├── 1620 Gains on Disposal of PP&E
│   │   └── 1630 FX Gains/Losses on Operating Items
│   │
│   ├── 1700 Other Operating Expenses
│   │   ├── 1710 Impairment Losses (non-financial assets)
│   │   ├── 1720 Restructuring Costs
│   │   ├── 1730 Litigation & Claims Expense
│   │   └── 1740 Miscellaneous Operating Expenses
│   │
│   └── 1800 Depreciation & Amortization
│       ├── 1810 Depreciation of Property, Plant & Equipment
│       ├── 1820 Amortization of Intangible Assets
│       └── 1830 Depreciation of Right-of-Use Assets
│
│   ═══════════════════════════════════════════════════════
│   ► OPERATING PROFIT (subtotal of all nodes under 1000)
│   ═══════════════════════════════════════════════════════
│
├── 2000 INVESTING
│   │
│   ├── 2100 Investment Income
│   │   ├── 2110 Dividend Income
│   │   ├── 2120 Interest Income on Investments
│   │   └── 2130 Fair Value Gains/Losses on Investments
│   │
│   ├── 2200 Share of Profit of Associates & Joint Ventures (Investing)
│   │   ├── 2210 Share of Profit — Associates
│   │   └── 2220 Share of Profit — Joint Ventures
│   │
│   ├── 2300 Gains/Losses on Disposal of Investments
│   │
│   └── 2400 Impairment of Investments
│
│   ═══════════════════════════════════════════════════════
│   ► PROFIT BEFORE FINANCING AND INCOME TAX
│     (sum of 1000 + 2000)
│   ═══════════════════════════════════════════════════════
│
├── 3000 FINANCING
│   │
│   ├── 3100 Finance Costs
│   │   ├── 3110 Interest on Bank Borrowings
│   │   ├── 3120 Interest on Bonds & Notes Payable
│   │   ├── 3130 Interest on Lease Liabilities
│   │   ├── 3140 Unwinding of Discount on Provisions
│   │   └── 3150 Other Borrowing Costs
│   │
│   ├── 3200 Finance Income
│   │   ├── 3210 Interest on Cash & Cash Equivalents
│   │   └── 3220 Other Finance Income
│   │
│   └── 3300 FX Gains/Losses on Financing Activities
│
│   ═══════════════════════════════════════════════════════
│   ► PROFIT BEFORE TAX (sum of 1000 + 2000 + 3000)
│   ═══════════════════════════════════════════════════════
│
├── 4000 INCOME TAX
│   │
│   ├── 4100 Current Income Tax Expense
│   └── 4200 Deferred Tax Expense / Benefit
│
│   ═══════════════════════════════════════════════════════
│   ► PROFIT FROM CONTINUING OPERATIONS
│     (sum of 1000 + 2000 + 3000 + 4000)
│   ═══════════════════════════════════════════════════════
│
└── 5000 DISCONTINUED OPERATIONS
    │
    └── 5100 Profit/Loss from Discontinued Operations (net of tax)

    ═══════════════════════════════════════════════════════
    ► PROFIT FOR THE PERIOD
      (sum of 1000 + 2000 + 3000 + 4000 + 5000)
    ═══════════════════════════════════════════════════════
```

---

## 3. Gap Analysis: Current FSV vs. IFRS 18 FSV

Most existing FSVs based on IAS 1 will have the following gaps:

| Current FSV Element | Gap | Required Action |
|--------------------|----|-----------------|
| **"Financial Income" node** | Combines investing income and financing income in one group | **Split** into Investing (2100) and Financing (3200) nodes |
| **"Financial Expense" node** | May combine interest on debt with investment losses | **Split** into Financing (3100) and Investing (2400) nodes |
| **No "Operating Profit" subtotal** | IAS 1 did not require this subtotal | **Add** subtotal after all Operating nodes |
| **No "Profit Before Financing & Tax" subtotal** | IAS 1 did not require this subtotal | **Add** subtotal after Operating + Investing |
| **"Other Income/Expense" node** | Mixes operating and investing items | **Reclassify** each account to the correct category |
| **"Share of Profit of Associates" node** | Single node; no disaggregation | **Split** into Operating and Investing sub-nodes |
| **FX grouped together** | All FX in one node regardless of underlying item | **Distribute** FX to Operating (1630), Financing (3300), or Investing as appropriate |
| **Discontinued Operations** | May or may not exist in current FSV | **Ensure** node 5000 exists |

### Illustrative Comparison

| IAS 1 FSV (Before) | → | IFRS 18 FSV (After) |
|----|:---:|----|
| Revenue | → | 1100 Revenue (under Operating) |
| Cost of Sales | → | 1200 Cost of Sales (under Operating) |
| *Gross Profit* | → | *Gross Profit* (optional, unchanged) |
| Personnel Expenses | → | Distributed: 1310, 1410, 1510 by function |
| Depreciation & Amortization | → | 1800 (under Operating) |
| Other Operating Income | → | 1600 Other Operating Income |
| Other Operating Expense | → | 1700 Other Operating Expenses |
| **— no subtotal here —** | → | **OPERATING PROFIT** ← new |
| Financial Income | → | Split: 2100 (Investing) + 3200 (Financing) |
| Financial Expense | → | 3100 Finance Costs (Financing) |
| Share of Associates | → | Split: Operating associates + 2200 (Investing) |
| FX Gains/Losses | → | Split: 1630 (Operating) + 3300 (Financing) |
| **— no subtotal here —** | → | **PROFIT BEFORE FINANCING & TAX** ← new |
| Income Tax | → | 4000 Income Tax (unchanged conceptually) |
| *Profit for the Period* | → | *Profit for the Period* (unchanged) |

---

## 4. Industry Variations

The base FSV structure above works for **manufacturing and general commercial entities**. For entities with specified main business activities, the structure requires adjustments:

### 4.1 Financial Institutions (Banks)

| Standard Entity | Bank/Financial Institution |
|----------------|--------------------------|
| Lending interest income → Financing or Investing | **Operating** (main business activity) |
| Trading gains/losses → Investing | **Operating** (main business activity) |
| Fee and commission income → Operating | **Operating** (same) |

**Impact on FSV**: For banks, nodes 2000 (Investing) and 3000 (Financing) will be smaller; most income/expense flows into 1000 (Operating) because lending, trading, and investment management are the bank's main business.

### 4.2 Insurance Companies

| Standard Entity | Insurance Company |
|----------------|-------------------|
| Investment income → Investing | **Operating** (if related to insurance liabilities) |
| Claims expense → Operating | **Operating** (same) |
| Reinsurance income → Operating | **Operating** (same) |

### 4.3 Investment Entities

| Standard Entity | Investment Entity |
|----------------|-------------------|
| Fair value gains on portfolio → Investing | **Operating** (main business activity) |
| Dividend income from portfolio → Investing | **Operating** (main business activity) |
| Management fees → Operating | **Operating** (same) |

**Recommendation**: The AI agent should prompt the user to select the entity's industry type at the beginning of the classification process, and apply the correct default rules accordingly.

---

## 5. MPM (Management-Defined Performance Measures) Support

IFRS 18 introduces requirements for MPMs such as "Adjusted EBITDA", "Core Operating Profit", or other non-GAAP measures that entities disclose publicly.

### What the FSV Must Support

| MPM Requirement | FSV Design Implication |
|-----------------|----------------------|
| MPMs must be reconciled to the nearest IFRS subtotal | FSV nodes must be tagged to enable identification of which accounts are included/excluded |
| MPM adjustments must be individually disclosed | Accounts that represent "adjustments" (e.g., restructuring, impairment) should be in separate, identifiable nodes |
| MPMs cannot be given more prominence than IFRS measures | IFRS subtotals (Operating Profit, Profit Before Financing & Tax) must be clearly distinguishable from MPM subtotals |

### Suggested Approach

Rather than building separate FSVs for MPMs, the proposed approach is to:

1. **Tag accounts** with an "MPM Relevant" flag in master data
2. **Use existing FSV sub-nodes** to isolate adjusting items (e.g., node 1710 Impairment, node 1720 Restructuring are separate from core operating expenses)
3. **Calculate MPMs** as: IFRS Subtotal ± Identified Adjusting Nodes
4. **Automate the reconciliation** between the MPM and the IFRS subtotal

This avoids FSV proliferation while still supporting MPM disclosure requirements.

---

## 6. Multi-Entity & Multi-FSV Considerations

| Scenario | Approach |
|----------|----------|
| **One group FSV for all entities** | Preferred. All entities use the same IFRS 18 FSV hierarchy. Entity-specific accounts are mapped to the appropriate nodes. |
| **Entity-specific FSV variations** | Some entities (different industries within a diversified group) may need additional nodes. Use the base hierarchy with entity-specific extensions. |
| **Country-specific statutory FSVs** | IFRS 18 FSV is for group/IFRS reporting. Statutory FSVs (e.g., HGB, local GAAP) remain separate. |
| **Parallel reporting** | During the transition year (2026), entities may need to run both old (IAS 1) and new (IFRS 18) FSVs in parallel to produce comparative statements. |
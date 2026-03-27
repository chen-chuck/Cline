# Reporting Structure for IFRS 18 Compliance

## 1. IFRS 18 Compliant FSV Structure

### 1.1 Target FSV Hierarchy

```
FSV: IFRS18_PL  (IFRS 18 Income Statement)
│
├── [10000] OPERATING
│   │
│   ├── [11000] Revenue
│   │   ├── [11100] Revenue from contracts with customers
│   │   ├── [11200] Revenue from rendering of services
│   │   ├── [11300] Construction contract revenue
│   │   └── [11900] Other revenue
│   │
│   ├── [12000] Cost of Sales
│   │   ├── [12100] Cost of materials
│   │   ├── [12200] Cost of purchased services
│   │   ├── [12300] Personnel expenses - Production
│   │   ├── [12400] Depreciation - Production assets
│   │   ├── [12500] Manufacturing overhead
│   │   └── [12900] Other cost of sales
│   │
│   │   ► [12999] GROSS PROFIT (subtotal = 11000 - 12000)
│   │
│   ├── [13000] Selling & Distribution Expenses
│   │   ├── [13100] Sales personnel expenses
│   │   ├── [13200] Advertising & marketing
│   │   ├── [13300] Distribution & logistics
│   │   ├── [13400] Sales commissions
│   │   ├── [13500] Depreciation - S&D assets
│   │   └── [13900] Other S&D expenses
│   │
│   ├── [14000] Administrative Expenses
│   │   ├── [14100] Admin personnel expenses
│   │   ├── [14200] Office & IT expenses
│   │   ├── [14300] Professional fees (audit, legal, consulting)
│   │   ├── [14400] Insurance
│   │   ├── [14500] Depreciation - Admin assets
│   │   └── [14900] Other admin expenses
│   │
│   ├── [15000] Research & Development Expenses
│   │   ├── [15100] R&D personnel expenses
│   │   ├── [15200] R&D materials & supplies
│   │   ├── [15300] Amortization - Development costs
│   │   └── [15900] Other R&D expenses
│   │
│   ├── [16000] Other Operating Income
│   │   ├── [16100] Gains on disposal of PP&E
│   │   ├── [16200] Government grants income
│   │   ├── [16300] Rental income (non-investment property)
│   │   └── [16900] Miscellaneous operating income
│   │
│   ├── [17000] Other Operating Expenses
│   │   ├── [17100] Losses on disposal of PP&E
│   │   ├── [17200] Impairment losses (non-financial assets)
│   │   ├── [17300] Restructuring costs
│   │   ├── [17400] Expected credit losses on trade receivables
│   │   └── [17900] Miscellaneous operating expenses
│   │
│   └── [17000] Impairment & Write-Downs (Operating)
│       ├── [17010] Impairment of goodwill
│       ├── [17020] Impairment of intangible assets
│       └── [17030] Write-down of inventories
│
│   ► [19000] OPERATING PROFIT (subtotal)           ← IFRS 18 MANDATORY
│
├── [20000] INVESTING
│   │
│   ├── [21000] Income from Investments
│   │   ├── [21100] Share of profit of associates (equity method)
│   │   ├── [21200] Share of profit of joint ventures (equity method)
│   │   ├── [21300] Dividend income from investments
│   │   └── [21400] Fair value gains on investment property
│   │
│   ├── [22000] Interest & Similar Income (Non-Financing)
│   │   ├── [22100] Interest income on bank deposits
│   │   ├── [22200] Interest income on financial assets at amortized cost
│   │   └── [22300] Interest income on debt instruments at FVOCI
│   │
│   ├── [23000] Gains/Losses on Disposal of Investments
│   │   ├── [23100] Gains on disposal of subsidiaries
│   │   ├── [23200] Gains on disposal of associates
│   │   ├── [23300] Gains/losses on disposal of financial assets
│   │   └── [23400] Impairment of investments
│   │
│   └── [24000] Other Investing Income/Expense
│       ├── [24100] Foreign exchange gains/losses on investing activities
│       └── [24900] Other investing items
│
│   ► [29000] PROFIT BEFORE FINANCING AND INCOME TAX ← IFRS 18 MANDATORY
│     (subtotal = 19000 + 20000)
│
├── [30000] FINANCING
│   │
│   ├── [31000] Interest Expense
│   │   ├── [31100] Interest on bank borrowings
│   │   ├── [31200] Interest on bonds/notes payable
│   │   ├── [31300] Interest on lease liabilities (IFRS 16)
│   │   ├── [31400] Unwinding of discount on provisions
│   │   └── [31500] Interest on pension obligations
│   │
│   ├── [32000] Other Financing Costs
│   │   ├── [32100] Bank fees and charges (financing related)
│   │   ├── [32200] Commitment fees
│   │   └── [32300] Debt issuance costs amortization
│   │
│   └── [33000] Foreign Exchange on Financing
│       ├── [33100] FX gains/losses on borrowings
│       ├── [33200] FX gains/losses on lease liabilities
│       └── [33300] FX gains/losses on intercompany financing
│
│   ► [39000] PROFIT BEFORE TAX (subtotal = 29000 + 30000)
│
├── [40000] INCOME TAX
│   ├── [41000] Current income tax expense
│   ├── [42000] Deferred tax expense/(benefit)
│   └── [43000] Tax adjustments relating to prior periods
│
│   ► [49000] PROFIT FOR THE PERIOD (subtotal = 39000 + 40000)
│
└── [50000] DISCONTINUED OPERATIONS (if applicable)
    ├── [51000] Profit/loss from discontinued operations
    └── [52000] Gain/loss on disposal of discontinued operations

    ► [59000] TOTAL PROFIT FOR THE PERIOD (subtotal = 49000 + 50000)
```

### 1.2 FSV Configuration in SAP

| FSV Property | Value |
|-------------|-------|
| FSV ID | `IFRS18_PL` |
| Description | IFRS 18 Income Statement |
| Chart of Accounts | `CAUS` (or company-specific) |
| Maintenance Language | EN |
| Version Type | Profit & Loss |

## 2. Management-Defined Performance Measures (MPMs)

### 2.1 Common MPMs and Their Placement

| MPM | Definition | Placed After | Reconciled To |
|-----|-----------|--------------|---------------|
| **EBITDA** | Operating Profit + Depreciation + Amortization | Operating Profit | Operating Profit |
| **Adjusted Operating Profit** | Operating Profit excl. restructuring & impairments | Operating Profit | Operating Profit |
| **Core Earnings** | Profit Before Tax excl. one-off items | Profit Before Tax | Profit Before Tax |

### 2.2 MPM Reconciliation Example

```
Operating Profit (IFRS 18 defined)                    1,200
  Add back: Restructuring costs                         150
  Add back: Impairment of goodwill                       80
  Add back: Litigation settlement                        45
                                                      ─────
Adjusted Operating Profit (MPM)                       1,475
```

### 2.3 MPM Disclosure in Notes

IFRS 18 requires disclosure of:
- Definition and rationale for each MPM
- Reconciliation to nearest IFRS 18 subtotal
- Tax and NCI impact of reconciling items
- Consistent period-over-period presentation

## 3. Comparison with IAS 1 Structure

### 3.1 Key Structural Differences

| Aspect | IAS 1 (Current) | IFRS 18 (New) |
|--------|-----------------|----------------|
| Income categories | No mandatory categories beyond P&L types | 5 mandatory categories |
| Operating profit | Not defined (commonly presented) | Mandatory defined subtotal |
| Profit before financing & tax | Not required | Mandatory defined subtotal |
| Investing/Financing split | Not required in P&L | Mandatory classification |
| Unusual items | Separate disclosure allowed | Must be disclosed in notes |
| MPMs | Not regulated | Must be reconciled to IFRS subtotals |

### 3.2 Migration Mapping

```
IAS 1 Structure                    IFRS 18 Structure
────────────────                   ──────────────────
Revenue                        →   Operating > Revenue
Cost of sales                  →   Operating > Cost of Sales
Gross Profit                   →   Operating > Gross Profit (subtotal)
Other income                   →   Operating > Other Operating Income
                                    OR Investing (depending on nature)
Distribution costs             →   Operating > S&D Expenses
Administrative expenses        →   Operating > Admin Expenses
Other expenses                 →   Operating > Other Operating Expenses
                                    OR Investing/Financing (depending on nature)
(no subtotal)                  →   ► OPERATING PROFIT
Finance income                 →   Investing > Interest & Similar Income
Share of profit of associates  →   Investing > Income from Investments
(no subtotal)                  →   ► PROFIT BEFORE FINANCING & TAX
Finance costs                  →   Financing > Interest Expense + Other
Profit before tax              →   ► PROFIT BEFORE TAX
Income tax                     →   Income Tax
Profit for the year            →   ► PROFIT FOR THE PERIOD
```

## 4. SAP Analytics Cloud (SAC) Dashboard Design

### 4.1 IFRS 18 Income Statement Dashboard

```
┌─────────────────────────────────────────────────────────────────┐
│  IFRS 18 Income Statement Dashboard                    Q4 2027 │
├──────────────────────────────┬──────────────────────────────────┤
│                              │                                  │
│  ┌────────────────────────┐  │  ┌────────────────────────────┐  │
│  │  Operating Profit      │  │  │  Category Breakdown        │  │
│  │  ████████████ 1,200M   │  │  │  ┌─ Operating  85%         │  │
│  │                        │  │  │  ├─ Investing   8%         │  │
│  │  ▲ 5.2% vs PY         │  │  │  ├─ Financing  -6%         │  │
│  └────────────────────────┘  │  │  └─ Tax        -3%         │  │
│                              │  └────────────────────────────┘  │
│  ┌────────────────────────┐  │                                  │
│  │  Profit Before Fin&Tax │  │  ┌────────────────────────────┐  │
│  │  ████████████ 1,350M   │  │  │  Waterfall Chart            │  │
│  │                        │  │  │  Revenue     ████  4,500    │  │
│  │  ▲ 4.8% vs PY         │  │  │  COGS       ████ (2,800)   │  │
│  └────────────────────────┘  │  │  Gross Pr.  ████  1,700    │  │
│                              │  │  S&D        ██   (250)     │  │
│  ┌────────────────────────┐  │  │  Admin      ██   (180)     │  │
│  │  Net Profit            │  │  │  R&D        █    (70)      │  │
│  │  ████████████  960M    │  │  │  OP PROFIT  ████  1,200    │  │
│  │                        │  │  │  Investing  █     150       │  │
│  │  ▲ 6.1% vs PY         │  │  │  Financing  █    (90)      │  │
│  └────────────────────────┘  │  │  Tax        █   (300)      │  │
│                              │  │  NET PROFIT ████   960     │  │
│                              │  └────────────────────────────┘  │
├──────────────────────────────┴──────────────────────────────────┤
│  MPM Reconciliation                                             │
│  Operating Profit: 1,200M                                       │
│  + Restructuring: 150M  + Goodwill impairment: 80M              │
│  = Adjusted Operating Profit (MPM): 1,430M                      │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 SAC Data Model

| Dimension | Source | Description |
|-----------|--------|-------------|
| GL Account | CDS: `I_GLAccountInChartOfAccounts` | G/L account master |
| FSV Node | CDS: `I_FinancialStatementVersion` | FSV hierarchy |
| IFRS 18 Category | Custom field on G/L account | Operating/Investing/Financing/Tax |
| Company Code | CDS: `I_CompanyCode` | Legal entity |
| Fiscal Year/Period | CDS: `I_FiscalYearPeriod` | Time dimension |
| Amount | CDS: `I_JournalEntryItem` | Actual amounts |
| Plan Amount | CDS: `I_FinPlanData` | Budget/forecast |

## 5. Group Reporting Considerations

### 5.1 Consolidation FSV Alignment

- Group Reporting FSV must mirror the IFRS 18 structure
- Intercompany eliminations must respect IFRS 18 categories
- Consolidation adjustments should be classified into the correct IFRS 18 category

### 5.2 Multi-GAAP Scenario

| Scenario | Approach |
|----------|----------|
| IFRS 18 + Local GAAP | Maintain two FSVs; map G/L accounts to both |
| IFRS 18 + IFRS 17 (Insurance) | Modified operating category for insurance entities |
| IFRS 18 + US GAAP | Separate FSV for US GAAP; reconciliation in notes |

## 6. Disclosure Management

### 6.1 Required IFRS 18 Disclosures

| Disclosure | Where | Automated? |
|-----------|-------|-----------|
| Income statement with 5 categories | Primary statement | Yes (FSV-driven) |
| Operating profit subtotal | Primary statement | Yes (FSV subtotal) |
| Profit before financing & tax | Primary statement | Yes (FSV subtotal) |
| MPM definitions | Notes | Semi-automated |
| MPM reconciliations | Notes | Semi-automated |
| Unusual income/expenses | Notes | AI-assisted identification |
| Disaggregation of operating expenses | Notes | Yes (FSV sub-nodes) |

### 6.2 XBRL Taxonomy Alignment

IFRS 18 will require updated XBRL tags:
- New elements for Operating Profit, Profit Before Financing and Tax
- New classification labels for the five categories
- MPM disclosure block elements
# G/L Account & Master Data Restructuring for IFRS 18

## 1. Current G/L Account Structure Assessment

### 1.1 Key Master Data Fields Reviewed by AI Agent

The AI agent reads and analyzes the following fields from each G/L account:

| Field | SAP Field Name | Table | Purpose in IFRS 18 Classification |
|-------|---------------|-------|-------------------------------------|
| Account Number | `SAKNR` | `SKA1` | Identifier |
| Account Description (Short) | `TXT20` | `SKAT` | Primary classification signal |
| Account Description (Long) | `TXT50` | `SKAT` | Extended classification signal |
| Account Group | `KTOKS` | `SKA1` | Grouping indicator |
| P&L Statement Account Type | `XBILK` | `SKA1` | Balance sheet vs P&L |
| Chart of Accounts | `KTOPL` | `SKA1` | Scope |
| Functional Area | `FKBER` | `SKB1` | Functional classification |
| Account Currency | `WAERS` | `SKB1` | Currency indicator |
| Tax Category | `MWSKZ` | `SKB1` | Tax relevance |
| Posting without tax allowed | `XMWNO` | `SKB1` | Tax behavior |
| Open Item Management | `XOPVW` | `SKB1` | Settlement behavior |
| Line Item Display | `XKRES` | `SKB1` | Reporting detail |

### 1.2 CDS View for AI Agent Data Extraction

```sql
@AbapCatalog.sqlViewName: 'ZV_GL_IFRS18'
@AbapCatalog.compiler.compareFilter: true
@Analytics.dataCategory: #DIMENSION
@ObjectModel.representativeKey: 'GLAccount'
define view Z_I_GLAccount_IFRS18 as select from I_GLAccountInChartOfAccounts as gl
  association [0..1] to I_GLAccountText as _Text 
    on gl.ChartOfAccounts = _Text.ChartOfAccounts
    and gl.GLAccount = _Text.GLAccount
    and _Text.Language = 'E'
  association [0..*] to I_GLAccountInCompanyCode as _CompanyCode
    on gl.ChartOfAccounts = _CompanyCode.ChartOfAccounts
    and gl.GLAccount = _CompanyCode.GLAccount
{
  key gl.ChartOfAccounts,
  key gl.GLAccount,
      gl.AccountGroup,
      gl.ProfitAndLossAccountType,
      gl.AccountForAlternativeGLAccount,
      gl.IsBalanceSheetAccount,
      _Text.GLAccountName,
      _Text.GLAccountLongName,
      
      // Derived IFRS 18 fields (to be filled by AI)
      cast('' as abap.char(20)) as IFRS18_Category,        -- Operating/Investing/Financing/Tax
      cast('' as abap.char(50)) as IFRS18_Subcategory,     -- Revenue/COGS/SGA/etc.
      cast(0 as abap.dec(3,2))  as IFRS18_ConfidenceScore, -- 0.00 to 1.00
      cast('' as abap.char(200))as IFRS18_Rationale,       -- AI reasoning
      
      _Text,
      _CompanyCode
}
```

## 2. IFRS 18 Classification Mapping

### 2.1 Account Range Mapping (Typical SAP Chart of Accounts)

| Account Range | Typical Description | IFRS 18 Category | IFRS 18 Subcategory |
|--------------|---------------------|-------------------|---------------------|
| 400000–409999 | Revenue from sales | Operating | Revenue |
| 410000–419999 | Other operating income | Operating | Other Operating Income |
| 440000–449999 | Changes in inventory | Operating | Cost of Sales |
| 470000–479999 | Own work capitalized | Operating | Other Operating Income |
| 500000–509999 | Raw materials consumed | Operating | Cost of Sales |
| 510000–519999 | Purchased services | Operating | Cost of Sales |
| 520000–529999 | Personnel expenses | Operating | *By function* |
| 600000–609999 | Depreciation & amortization | Operating | *By function* |
| 610000–619999 | Other operating expenses | Operating | *By function* |
| 620000–629999 | Rent and lease expenses (short-term) | Operating | *By function* |
| 630000–639999 | Insurance expenses | Operating | Administrative |
| 650000–659999 | Interest income | Investing | Interest Income |
| 660000–669999 | Dividend income | Investing | Dividend Income |
| 670000–679999 | Interest expense on borrowings | Financing | Interest Expense |
| 675000–675999 | Interest on lease liabilities | Financing | Lease Interest |
| 680000–689999 | FX gains/losses on financing | Financing | FX on Financing |
| 690000–699999 | Share of profit of associates | Investing | Equity Method Income |
| 700000–709999 | Gains/losses on disposal of investments | Investing | Investment Gains/Losses |
| 780000–789999 | Income tax expense | Income Tax | Current/Deferred Tax |
| 790000–799999 | Deferred tax | Income Tax | Deferred Tax |

### 2.2 Classification Decision Tree

```
Is the account a P&L account?
├── No → Not in scope (Balance Sheet)
└── Yes →
    ├── Is it an income tax account (current or deferred)?
    │   └── Yes → INCOME TAX
    │   └── No →
    │       ├── Does it relate to raising finance?
    │       │   (interest on borrowings, lease liabilities, FX on debt)
    │       │   └── Yes → FINANCING
    │       │   └── No →
    │       │       ├── Does it generate returns individually and
    │       │       │   largely independently of other resources?
    │       │       │   (investment income, associate profits, 
    │       │       │    gains on disposal of investments)
    │       │       │   └── Yes → INVESTING
    │       │       │   └── No → OPERATING (default)
    │       │       └── (Default) → OPERATING
    │       └──
    └──
```

## 3. Master Data Enhancement Recommendations

### 3.1 New Custom Fields on G/L Account

To support IFRS 18 classification, add custom fields to G/L account master data:

| Custom Field | Type | Length | Description |
|-------------|------|--------|-------------|
| `ZZ_IFRS18_CATEGORY` | CHAR | 20 | IFRS 18 category (OPERATING / INVESTING / FINANCING / INCOME_TAX) |
| `ZZ_IFRS18_SUBCAT` | CHAR | 50 | IFRS 18 subcategory (REVENUE / COGS / SGA / ADMIN / R_AND_D / etc.) |
| `ZZ_IFRS18_FSV_NODE` | CHAR | 20 | Target FSV node ID |
| `ZZ_IFRS18_REVIEW_STATUS` | CHAR | 10 | AI_PROPOSED / HUMAN_REVIEWED / APPROVED |
| `ZZ_IFRS18_CONFIDENCE` | DEC | 3,2 | AI confidence score (0.00–1.00) |
| `ZZ_IFRS18_LAST_REVIEW` | DATS | 8 | Last review date |
| `ZZ_IFRS18_REVIEWER` | CHAR | 12 | Reviewer user ID |

### 3.2 Extension via Key User Extensibility (S/4HANA Cloud)

For S/4HANA Cloud, use the **Custom Fields** app:

1. Navigate to **Custom Fields and Logic** app
2. Create fields on business context **General Ledger Account**
3. Fields become available in G/L account maintenance and reporting

### 3.3 Extension via ABAP (S/4HANA On-Premise)

For on-premise, extend table `SKA1` via append structure:

```abap
" ZZ_S_SKA1_IFRS18 - Append Structure for SKA1
" Fields:
"   ZZ_IFRS18_CATEGORY   TYPE CHAR20
"   ZZ_IFRS18_SUBCAT     TYPE CHAR50
"   ZZ_IFRS18_FSV_NODE   TYPE CHAR20
"   ZZ_IFRS18_REVIEW     TYPE CHAR10
"   ZZ_IFRS18_CONFIDENCE TYPE DEC3_2
"   ZZ_IFRS18_REVDATE    TYPE DATS
"   ZZ_IFRS18_REVIEWER   TYPE CHAR12
```

## 4. Account Group Restructuring

### 4.1 Proposed Account Groups for IFRS 18

| Account Group | ID | Account Range | IFRS 18 Alignment |
|--------------|----|--------------|-------------------|
| Revenue Accounts | `PREV` | 400000–409999 | Operating → Revenue |
| Cost of Sales Accounts | `PCOS` | 500000–549999 | Operating → Cost of Sales |
| Selling & Distribution | `PSGD` | 550000–569999 | Operating → S&D Expenses |
| Administrative Expenses | `PADM` | 570000–589999 | Operating → Admin Expenses |
| R&D Expenses | `PRND` | 590000–599999 | Operating → R&D |
| Other Operating | `POOP` | 410000–499999 | Operating → Other |
| Investing Income | `PINV` | 650000–699999 | Investing |
| Financing Costs | `PFIN` | 670000–689999 | Financing |
| Income Tax | `PTAX` | 780000–799999 | Income Tax |

### 4.2 Migration Approach

1. **Do NOT delete** existing account groups — retire them
2. Create new IFRS 18-aligned account groups in parallel
3. Gradually reassign accounts to new groups during FSV restructuring
4. Maintain mapping table for audit trail

## 5. Functional Area Alignment

### 5.1 Functional Areas Supporting IFRS 18

If the entity uses **cost-of-sales method** presentation:

| Functional Area | SAP Value | Maps to IFRS 18 |
|----------------|-----------|-----------------|
| Production | 0100 | Operating → Cost of Sales |
| Sales & Distribution | 0200 | Operating → S&D Expenses |
| Administration | 0300 | Operating → Admin Expenses |
| Research & Development | 0400 | Operating → R&D Expenses |
| Other | 0500 | Operating → Other Operating |
| Investing | 0600 | Investing |
| Financing | 0700 | Financing |

### 5.2 Derivation Rules

Configure functional area derivation in transaction `FAGL_FIKRS`:

- **Cost center → Functional area** (primary derivation)
- **G/L account → Functional area** (secondary derivation for accounts not derived from cost center)
- **Custom rules** for hybrid scenarios

## 6. Validation Rules

### 6.1 Consistency Checks

| Rule | Check | Action |
|------|-------|--------|
| R1 | Every P&L G/L account must have an IFRS 18 category | Error |
| R2 | Every P&L G/L account must be assigned to FSV | Error |
| R3 | Account group must be consistent with IFRS 18 category | Warning |
| R4 | Functional area must be consistent with IFRS 18 category | Warning |
| R5 | No P&L account should be assigned to multiple FSV nodes | Error |
| R6 | All required subtotal nodes must exist in FSV | Error |
| R7 | Balance sheet accounts must not appear in P&L FSV | Error |
# Business Process Changes for IFRS 18 Compliance

## 1. Current Business Process (IAS 1 Based)

### 1.1 Current FSV Maintenance Process

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  New G/L Acct │───>│  Manual FSV  │───>│   Review by  │───>│  Transport   │
│  Created      │    │  Assignment  │    │  Finance Lead│    │  to Prod     │
│  (FS00/FSP0)  │    │  (OB58)      │    │  (Email/Doc) │    │  (SE09/SE10) │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
         │                  │                   │                    │
    Manual process     Manual lookup      Email-based          Delayed
    No AI assist       Error-prone        No audit trail       No validation
```

### 1.2 Current Pain Points

| # | Pain Point | Impact |
|---|-----------|--------|
| 1 | Manual G/L to FSV mapping | High effort, inconsistent classification |
| 2 | No automated policy compliance check | Risk of misclassification |
| 3 | Email-based review process | No audit trail, delays |
| 4 | No connection between accounting policy and FSV | Policy-practice gap |
| 5 | Bulk FSV restructuring is tedious | Slows down standard transitions |
| 6 | No impact analysis before changes | Risk of downstream report errors |

## 2. Proposed Business Process (IFRS 18 + AI Agent)

### 2.1 New FSV Creation / Restructuring Process

```
┌─────────────────────────────────────────────────────────────────────┐
│                     PHASE 1: INITIAL ANALYSIS                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐    ┌─────────────────┐    ┌───────────────────┐   │
│  │ Upload       │───>│ AI Agent parses │───>│ AI extracts IFRS  │   │
│  │ Accounting   │    │ policy document │    │ 18 classification │   │
│  │ Policy Doc   │    │ (NLP/LLM)       │    │ rules & mappings  │   │
│  └─────────────┘    └─────────────────┘    └───────────────────┘   │
│                                                                     │
│  ┌─────────────┐    ┌─────────────────┐    ┌───────────────────┐   │
│  │ Upload       │───>│ AI Agent parses │───>│ AI extracts P&L   │   │
│  │ Financial    │    │ report template │    │ line items &       │   │
│  │ Report Templ │    │ (structure)     │    │ hierarchy          │   │
│  └─────────────┘    └─────────────────┘    └───────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   PHASE 2: G/L ACCOUNT REVIEW                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐    ┌─────────────────┐    ┌───────────────────┐   │
│  │ Read G/L     │───>│ AI reviews each │───>│ AI proposes IFRS  │   │
│  │ Account      │    │ account:         │    │ 18 category:      │   │
│  │ Master Data  │    │ - Description   │    │ - Operating       │   │
│  │ (CDS View)   │    │ - Account Group │    │ - Investing       │   │
│  │              │    │ - P&L Statement │    │ - Financing       │   │
│  │              │    │   Type          │    │ - Income Tax      │   │
│  │              │    │ - Current FSV   │    │                   │   │
│  │              │    │   assignment    │    │ + Confidence Score│   │
│  └─────────────┘    └─────────────────┘    └───────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   PHASE 3: FSV PROPOSAL                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  AI Agent generates proposed FSV:                            │   │
│  │                                                              │   │
│  │  IFRS18_Income_Statement                                     │   │
│  │  ├── Operating                                               │   │
│  │  │   ├── Revenue                                             │   │
│  │  │   │   ├── 400000 - Revenue from contracts with customers  │   │
│  │  │   │   └── 400100 - Other revenue                          │   │
│  │  │   ├── Cost of Sales                                       │   │
│  │  │   │   ├── 500000 - Cost of goods sold                     │   │
│  │  │   │   └── 500100 - Manufacturing overhead                 │   │
│  │  │   └── ...                                                 │   │
│  │  │   ► OPERATING PROFIT (subtotal)                           │   │
│  │  ├── Investing                                               │   │
│  │  │   ├── 660000 - Dividend income                            │   │
│  │  │   └── ...                                                 │   │
│  │  │   ► PROFIT BEFORE FINANCING & TAX (subtotal)              │   │
│  │  ├── Financing                                               │   │
│  │  │   ├── 670000 - Interest expense on borrowings             │   │
│  │  │   └── ...                                                 │   │
│  │  │   ► PROFIT BEFORE TAX (subtotal)                          │   │
│  │  └── Income Tax                                              │   │
│  │      ├── 780000 - Current income tax                         │   │
│  │      └── ...                                                 │   │
│  │      ► PROFIT FOR THE PERIOD (subtotal)                      │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   PHASE 4: HUMAN REVIEW                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐   ┌──────────────────┐   ┌───────────────────┐   │
│  │ Review UI     │──>│ Finance expert   │──>│ Approve / Modify  │   │
│  │ shows:        │   │ reviews:         │   │ / Reject each     │   │
│  │ - Proposal    │   │ - Each account   │   │ assignment        │   │
│  │ - Confidence  │   │   assignment     │   │                   │   │
│  │ - Rationale   │   │ - Low-confidence │   │ AI learns from    │   │
│  │ - Comparison  │   │   items flagged  │   │ human corrections │   │
│  └──────────────┘   └──────────────────┘   └───────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                PHASE 5: AUTOMATED MAINTENANCE                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐   ┌──────────────────┐   ┌───────────────────┐   │
│  │ Execute FSV   │──>│ Transport to     │──>│ Continuous        │   │
│  │ changes via   │   │ QA → Prod        │   │ monitoring:       │   │
│  │ API / BTP     │   │ (automated)      │   │ - New G/L accts   │   │
│  │ automation    │   │                  │   │ - Unassigned accts│   │
│  └──────────────┘   └──────────────────┘   │ - Policy changes  │   │
│                                             └───────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 Process Change Summary

| Current Process | New Process | Benefit |
|----------------|-------------|---------|
| Manual FSV assignment | AI-proposed assignment with confidence score | 80%+ reduction in manual effort |
| No policy document integration | AI parses accounting policy to derive rules | Policy-practice alignment |
| No template integration | AI reads financial report template for structure | Consistent reporting |
| Email review | Structured review UI with approve/reject per item | Full audit trail |
| Manual transport | Automated FSV update via API | Faster, error-free deployment |
| Reactive maintenance | Proactive monitoring for unassigned accounts | No gaps in reporting |

## 3. New Daily Maintenance Process

### 3.1 Trigger: New G/L Account Created

```
Event: G/L Account Created (e.g., via FS00/FSP0 or API)
  │
  ├─ AI Agent detects new account (via event mesh / CDS notification)
  │
  ├─ AI Agent analyzes:
  │   ├─ Account description
  │   ├─ Account group
  │   ├─ P&L statement type (revenue/expense)
  │   ├─ Similar accounts already classified
  │   └─ Accounting policy rules
  │
  ├─ AI Agent proposes FSV assignment
  │   ├─ IFRS 18 category (Operating/Investing/Financing/Tax)
  │   ├─ Specific FSV node
  │   ├─ Confidence score
  │   └─ Rationale text
  │
  ├─ IF confidence ≥ 90%:
  │   ├─ Auto-assign with notification to reviewer
  │   └─ Reviewer can override within 48 hours
  │
  └─ IF confidence < 90%:
      ├─ Route to human reviewer
      ├─ Reviewer approves/modifies
      └─ AI learns from the decision
```

### 3.2 Trigger: Periodic Review (Monthly/Quarterly)

```
Schedule: Monthly FSV Health Check
  │
  ├─ AI Agent scans for:
  │   ├─ Unassigned P&L accounts
  │   ├─ Accounts with posting activity but no FSV node
  │   ├─ Accounts that may be misclassified (based on posting patterns)
  │   └─ New IFRS 18 guidance that may affect classification
  │
  ├─ AI Agent generates report:
  │   ├─ Summary of findings
  │   ├─ Recommended actions
  │   └─ Impact analysis on financial statements
  │
  └─ Route to finance team for review
```

## 4. RACI Matrix — New Process

| Activity | AI Agent | Finance Accountant | Finance Lead | IT/Basis |
|----------|----------|-------------------|--------------|----------|
| Parse accounting policy document | **R** | C | A | I |
| Parse financial report template | **R** | C | A | I |
| Analyze G/L account master data | **R** | I | I | I |
| Propose IFRS 18 classification | **R** | I | A | I |
| Propose FSV node assignment | **R** | I | A | I |
| Review & approve proposals | I | **R** | A | I |
| Execute FSV changes | **R** | I | A | C |
| Transport to production | I | I | A | **R** |
| Monitor for unassigned accounts | **R** | I | I | I |
| Periodic FSV health check | **R** | C | A | I |

*R = Responsible, A = Accountable, C = Consulted, I = Informed*

## 5. Change Management Considerations

### 5.1 Organizational Readiness

- Finance team must understand IFRS 18 classification principles
- AI agent is an **assistant**, not a replacement — human judgment remains essential
- Clear escalation path for edge cases (e.g., hybrid instruments, special entities)

### 5.2 Training Requirements

| Audience | Training Topic | Format |
|----------|---------------|--------|
| Finance Accountants | IFRS 18 classification principles | Workshop |
| Finance Accountants | Using the AI agent review interface | Hands-on lab |
| Finance Leads | Approval workflow and override process | Workshop |
| IT/Basis | API configuration and transport management | Technical session |

### 5.3 Parallel Run Strategy

1. **Phase A (3 months)**: Run AI agent in shadow mode — proposals generated but not applied
2. **Phase B (3 months)**: AI agent proposes, human reviews and applies manually
3. **Phase C (ongoing)**: AI agent proposes, high-confidence items auto-applied, low-confidence items routed for review
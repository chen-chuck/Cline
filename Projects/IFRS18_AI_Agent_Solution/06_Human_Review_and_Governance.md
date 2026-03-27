# Human Review & Governance Model

## 1. Review Principles

| Principle | Description |
|-----------|-------------|
| **AI Proposes, Human Disposes** | The AI agent never makes final classification decisions without human oversight. Every proposal goes through at least one level of review. |
| **Confidence-Based Routing** | Review effort is focused where it matters. High-confidence items are batch-approved; low-confidence items get detailed attention. |
| **Four-Eyes Principle** | Critical decisions (account splits, new FSV nodes, policy-driven reclassifications) require approval from two people. |
| **Full Audit Trail** | Every AI proposal, human decision, override, and comment is logged with timestamp, user ID, and rationale. |
| **Explainability** | For every classification, the AI provides a plain-language explanation citing the specific policy rules and IFRS 18 paragraphs. |
| **Escalation, Not Default** | Items the AI cannot classify with confidence are escalated to Group Accounting — never silently defaulted to a category. |
| **Continuous Improvement** | Human overrides feed back into the AI's learning, improving accuracy over time. |

---

## 2. Approval Workflow

```
AI GENERATES PROPOSAL
        │
        ├── Confidence ≥ 90% ──→ AUTO-ASSIGNED to FSV node
        │                         └─ Included in weekly batch review
        │                            └─ Local Controller confirms or overrides
        │
        ├── Confidence 70-89% ──→ REVIEW TASK created
        │                         └─ Assigned to Local Controller
        │                            ├─ Approves → Applied to FSV
        │                            ├─ Overrides → Applied with override reason
        │                            └─ Rejects → Returned for re-analysis
        │
        └── Confidence < 70% ──→ ESCALATION created
                                  └─ Assigned to Group Accounting
                                     ├─ Classifies manually → Applied to FSV
                                     ├─ Requests account split → IT creates accounts
                                     └─ Requests more info → AI gathers context
```

### Configurable Thresholds

The confidence thresholds (90%, 70%) are configurable per entity and per account group. For example:
- An entity undergoing its first IFRS 18 conversion may set a more conservative threshold (e.g., auto-assign only ≥95%)
- A mature entity with well-established patterns may lower the review threshold (e.g., auto-assign ≥85%)
- Material accounts (balance > threshold) may always require individual review regardless of confidence

---

## 3. Review Interface Concept

### List View — All Proposals

The reviewer sees a filterable list of all account classification proposals:

```
┌──────────────────────────────────────────────────────────────┐
│ IFRS 18 FSV Manager — Proposal Review                        │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ Proposal: IFRS18_IS_2027_v3    Status: IN REVIEW             │
│ Created: 2027-01-15            Accounts: 847                 │
│                                                              │
│ Progress: ████████████████████░░  788/847 reviewed (93%)     │
│                                                              │
│ ┌──────────┬──────────┬──────────┬──────────┬──────────┐    │
│ │ All      │ ✅ Auto  │ 🔍 Review│ ⚠ Escal. │ ❌ Reject│    │
│ │ (847)    │  (693)   │   (95)   │   (42)   │   (17)   │    │
│ └──────────┴──────────┴──────────┴──────────┴──────────┘    │
│                                                              │
│ Filter: [Category ▼] [Confidence ▼] [Status ▼] [Search 🔍] │
│                                                              │
│ ┌────────┬──────────────────┬─────────┬──────┬──────┬─────┐ │
│ │Account │Description       │Category │Node  │Conf. │Stat.│ │
│ ├────────┼──────────────────┼─────────┼──────┼──────┼─────┤ │
│ │650010  │Other Income      │Oper? ⚠  │1600  │58%   │🔍   │ │
│ │650020  │Rental Income     │Invest.  │2100  │76%   │🔍   │ │
│ │660050  │Interest - Depos. │Financ.  │3200  │88%   │🔍   │ │
│ │682000  │Realized FX G/L   │Split? ⚠ │—     │45%   │⚠    │ │
│ └────────┴──────────────────┴─────────┴──────┴──────┴─────┘ │
│                                                              │
│ [Batch Approve ≥90%] [Batch Approve ≥80%] [Export] [Deploy] │
└──────────────────────────────────────────────────────────────┘
```

### Detail View — Individual Account

When a reviewer clicks on an account, they see full context:

```
┌──────────────────────────────────────────────────────────────┐
│ ← Back to List                                               │
│                                                              │
│ G/L Account: 650010 — Other Income                           │
│                                                              │
│ ┌─ MASTER DATA ──────────────┬─ AI ANALYSIS ───────────────┐│
│ │                            │                              ││
│ │ Account Group: Revenue     │ Proposed: OPERATING          ││
│ │ P&L Type: Revenue          │ Confidence: 58% ⚠            ││
│ │ Functional Area: Unassigned│ Alternative: INVESTING       ││
│ │ Current FSV: Other Income  │                              ││
│ │                            │ Reasoning:                   ││
│ │ POSTING HISTORY (12 mo.)   │ "Account 650010 'Other       ││
│ │ ┌──────────┬────────────┐  │  Income' is a revenue-type   ││
│ │ │ Period   │ Balance    │  │  P&L account. The description ││
│ │ │ 2026/01  │ 45,200     │  │  is generic. Your accounting ││
│ │ │ 2026/02  │ 38,100     │  │  policy (p.12) mentions      ││
│ │ │ ...      │ ...        │  │  'other income from invest-  ││
│ │ │ Total    │ 512,000    │  │  ment properties'. Line items ││
│ │ └──────────┴────────────┘  │  also include scrap sales    ││
│ │                            │  (operating). Since Operating ││
│ │ TOP POSTING PATTERNS:      │  is the residual category,   ││
│ │ • Scrap sales: 60%        │  if the account is mixed,    ││
│ │ • Property rental: 25%    │  consider splitting."        ││
│ │ • Miscellaneous: 15%      │                              ││
│ │                            │ IFRS 18 Ref: ¶60-65         ││
│ │                            │ Policy Ref: Section 4.2, p12 ││
│ └────────────────────────────┴──────────────────────────────┘│
│                                                              │
│ Decision: (●) Operating  ( ) Investing  ( ) Split Account    │
│ Comment:  [________________________________________]         │
│                                                              │
│ [Approve] [Reject] [Escalate] [Skip]                        │
└──────────────────────────────────────────────────────────────┘
```

---

## 4. Audit Trail

Every action is recorded:

| Audit Field | Content |
|-------------|---------|
| **Timestamp** | When the action occurred |
| **Action Type** | Proposed, Auto-Assigned, Approved, Overridden, Rejected, Escalated, Deployed |
| **Performed By** | AI Agent or User ID |
| **G/L Account** | Account number affected |
| **Previous Classification** | Category and FSV node before the change |
| **New Classification** | Category and FSV node after the change |
| **Confidence Score** | AI's confidence at time of proposal |
| **AI Reasoning** | Plain-language explanation from the AI |
| **Human Comment** | Reviewer's comment (especially for overrides) |
| **IFRS 18 Reference** | Relevant paragraph numbers |
| **Policy Reference** | Relevant section of the accounting policy |

This audit trail is designed to satisfy **external auditor requirements** for documentation of classification judgments under IFRS 18.

### Sample Audit Trail Entry

```
──────────────────────────────────────────────────────────
Date:           2027-01-20 14:32:15 UTC
Action:         OVERRIDDEN (by human reviewer)
User:           J.Schmidt (Local Controller, Entity DE01)
G/L Account:    660100 - Interest Income - Investments
Previous:       Financing > Finance Income (node 3210)
New:            Investing > Investment Income (node 2120)
AI Confidence:  76%
AI Reasoning:   "Account 660100 posts interest income. By default,
                interest income is classified as Financing. However,
                the account description includes 'Investments' which
                may indicate this is income from investment assets
                (Investing category)."
Human Comment:  "Confirmed: this account receives interest from
                our held-to-maturity bond portfolio, which is an
                investment activity per our policy (Section 5.3).
                Reclassified to Investing per IFRS 18 ¶48."
IFRS 18 Ref:    ¶47-48
Policy Ref:     Section 5.3 - Investment Income
──────────────────────────────────────────────────────────
```

---

## 5. Governance Controls

### 5.1 Access Control

| Role | Permissions |
|------|------------|
| **AI Agent** | Propose classifications; auto-assign high-confidence items; generate reports |
| **Local Controller** | Review and approve/override medium-confidence items; batch-approve high-confidence |
| **Group Accounting** | Full access; resolve escalations; modify FSV structure; update classification rules |
| **IT / Basis** | Deploy FSV to production; manage system connections; configure thresholds |
| **Internal Audit** | Read-only access to all proposals, decisions, and audit trail; generate compliance reports |
| **External Reporting** | View FSV structure; validate report output; no modification rights |

### 5.2 Quality Assurance

| Control | Description |
|---------|-------------|
| **Sample Re-review** | Monthly: Internal Audit re-reviews a random sample of auto-approved items (10-15%) to verify AI accuracy |
| **Material Account Review** | All accounts with annual balance > defined threshold require individual review regardless of AI confidence |
| **Cross-Entity Consistency Check** | Quarterly: AI generates a report comparing classifications across entities; Group Accounting resolves discrepancies |
| **Override Analysis** | Monthly: AI analyzes patterns in human overrides; flags if override rate is unusually high (may indicate rule issues) |
| **Completeness Check** | Daily: AI verifies all P&L accounts have an FSV assignment; alerts if any are unassigned |
| **Subtotal Validation** | Each close: AI verifies that Operating Profit and Profit Before Financing & Tax subtotals are mathematically correct |

### 5.3 Change Management

| Change Type | Approval Required | Process |
|------------|-------------------|---------|
| New account → auto-assigned (high confidence) | Batch approval by Local Controller | Included in weekly review |
| New account → individual review (medium confidence) | Local Controller approval | Review task with 3-day SLA |
| Account reclassification (any confidence) | Group Accounting approval | Change request with impact analysis |
| FSV node addition/modification | Group Accounting + IT approval | Change request with four-eyes |
| Account split (new accounts created) | Group Accounting + IT + Local Controller | Project-level change request |
| Threshold or rule change | Group Accounting approval | Configuration change request |
| Policy document update | Group Accounting upload + re-scan | Triggers comprehensive review cycle |

---

## 6. Compliance Dashboard

The governance dashboard provides real-time visibility into FSV health:

```
┌──────────────────────────────────────────────────────────────┐
│ 📊 IFRS 18 FSV COMPLIANCE DASHBOARD                         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ FSV HEALTH SCORE: 97/100 ████████████████████░               │
│                                                              │
│ ┌────────────────────┐  ┌────────────────────┐              │
│ │ COMPLETENESS       │  │ OPEN ITEMS          │              │
│ │ 845/847 assigned   │  │ 2 pending review    │              │
│ │ (99.8%)            │  │ 0 escalated         │              │
│ │ ✅ On track        │  │ 0 overdue           │              │
│ └────────────────────┘  └────────────────────┘              │
│                                                              │
│ ┌────────────────────┐  ┌────────────────────┐              │
│ │ AUTO-APPROVAL RATE │  │ OVERRIDE RATE       │              │
│ │ 82% (this month)   │  │ 4% (this month)     │              │
│ │ ↑ from 78% last mo │  │ ↓ from 6% last mo   │              │
│ │ ✅ Improving       │  │ ✅ Improving        │              │
│ └────────────────────┘  └────────────────────┘              │
│                                                              │
│ CROSS-ENTITY CONSISTENCY                                     │
│ ┌────────────────────────────────────────────────────────┐  │
│ │ 48/50 entities consistent (96%)                        │  │
│ │ ⚠ Entity US03: 3 accounts classified differently      │  │
│ │ ⚠ Entity JP01: 1 account classified differently       │  │
│ └────────────────────────────────────────────────────────┘  │
│                                                              │
│ PERIOD-END READINESS: ✅ READY (next close: 2027-03-31)     │
│ • All accounts assigned                                     │
│ • All subtotals validated                                    │
│ • No unresolved escalations                                  │
│ • Reclassification entries prepared                          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 7. Roadmap & Next Steps

| Phase | Timeline | Activities |
|-------|----------|-----------|
| **Phase 1: Assessment** | Q1 2025 | Analyze current chart of accounts; inventory all P&L accounts; assess description quality; review current FSVs |
| **Phase 2: Policy Definition** | Q2 2025 | Define IFRS 18 classification policy; document rules for Operating, Investing, Financing; address entity-specific cases |
| **Phase 3: AI Agent Setup** | Q3 2025 | Configure Joule AI agent; load IFRS 18 knowledge base; connect to SAP S/4HANA; upload accounting policy |
| **Phase 4: Initial Classification** | Q4 2025 | Run AI agent on full chart of accounts; generate proposals; conduct human review; approve FSV structure |
| **Phase 5: Parallel Reporting** | 2026 | Run IFRS 18 FSV alongside IAS 1 FSV; validate results; prepare comparatives; refine classifications |
| **Phase 6: Go Live** | 1 Jan 2027 | Switch to IFRS 18 reporting; activate daily maintenance; monitor compliance dashboard |
| **Phase 7: Continuous Improvement** | 2027+ | AI learns from overrides; improve accuracy; reduce manual review; extend to new entities |
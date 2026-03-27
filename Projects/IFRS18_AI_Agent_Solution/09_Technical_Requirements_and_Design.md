# Technical Requirements & Design — AI Agent for IFRS 18 FSV Compliance

## 1. Purpose

This document bridges the IFRS 18 regulatory requirements (Doc 01) with the AI agent solution architecture (Doc 08). It defines the **technical requirements** derived from IFRS 18 and articulates the **design decisions** that ensure the Joule AI Agent addresses each requirement.

---

## 2. Requirements Traceability

Every technical requirement traces back to a specific IFRS 18 obligation. The following matrix maps regulatory drivers → functional requirements → AI agent capabilities.

### 2.1 Traceability Matrix

| ID | IFRS 18 Requirement | Technical Requirement | AI Agent Capability | Design Reference |
|----|---------------------|----------------------|---------------------|-----------------|
| TR-01 | Five mandatory P&L categories (Operating, Investing, Financing, Income Tax, Discontinued) | System must classify every P&L G/L account into exactly one of the five categories | Classification Engine with IFRS 18 Decision Tree + LLM reasoning | §3.1 Classification Engine |
| TR-02 | Operating is the residual (default) category | If no rule explicitly assigns an account to Investing, Financing, Tax, or Discontinued, it must default to Operating | Default-to-Operating fallback in decision tree; LLM prompt instructs residual logic | §3.1 Classification Engine |
| TR-03 | Two new mandatory subtotals: Operating Profit, Profit Before Financing & Income Tax | FSV must contain dedicated subtotal nodes that aggregate correctly | FSV Builder creates mandatory subtotal nodes; Validator checks subtotal completeness | §3.2 FSV Builder |
| TR-04 | FX gains/losses classified with underlying item | FX accounts that post across multiple categories must be split or reclassified per underlying transaction | Posting Pattern Analyzer detects mixed-category FX; Split Recommender proposes category-specific sub-accounts | §3.3 Split Detection |
| TR-05 | Associates/JVs disaggregated between Operating (integral) and Investing (non-integral) | Associate profit accounts must be analyzed for integral vs. non-integral relationship | Policy Parser extracts associate classifications; Classifier applies integral/non-integral rules per entity policy | §3.3 Split Detection |
| TR-06 | MPMs disclosed in notes with reconciliation to IFRS subtotals | System must tag accounts included/excluded from each MPM and generate reconciliation | MPM Tagging on G/L master data; Report Generator produces MPM reconciliation schedules | §3.4 MPM Support |
| TR-07 | Comparative periods must be restated under IFRS 18 | Classifications must be applicable to prior-period data; FSV must support parallel versions | Dual-FSV support (IAS 1 and IFRS 18); Classification history with effective dates | §3.5 Comparative Period Support |
| TR-08 | Entity-specific classification rules (banks, insurers, investment entities have modified rules) | Classification logic must adapt based on entity type | Entity Type parameter in classification prompt; industry-specific decision tree branches | §3.1 Classification Engine |
| TR-09 | Enhanced aggregation/disaggregation guidance | Line items must be grouped/separated based on materiality and nature | Materiality Scorer using trial balance data; Aggregation logic in FSV Builder | §3.2 FSV Builder |
| TR-10 | Complete audit trail for classification decisions | Every AI proposal, human override, and final assignment must be logged immutably | Audit Log entity in HANA Cloud; SAP Audit Log Service integration | §3.6 Auditability |

---

## 3. Functional Requirements & Design

### 3.1 Classification Engine

#### Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-CL-01 | Classify a G/L account into one of five IFRS 18 categories | Must Have | Every P&L account receives exactly one category assignment |
| FR-CL-02 | Assign a subcategory within the IFRS 18 category (e.g., Operating → SG&A) | Must Have | Subcategory aligns with FSV node hierarchy |
| FR-CL-03 | Produce a confidence score (0–100%) for each classification | Must Have | Score reflects weighted inputs from description, policy, pattern, similarity, materiality |
| FR-CL-04 | Provide plain-language reasoning citing IFRS 18 paragraph references | Must Have | Reasoning is stored and presentable to reviewers and auditors |
| FR-CL-05 | Suggest alternative classifications when confidence < 85% | Should Have | At least one alternative with reasoning provided |
| FR-CL-06 | Apply entity-specific classification rules from accounting policy | Must Have | Entity policy overrides general rules where applicable |
| FR-CL-07 | Adapt classification logic for specified main business activities (banks, insurers) | Must Have | Entity type parameter changes decision tree defaults |
| FR-CL-08 | Handle multi-language G/L account descriptions | Should Have | Translate non-English descriptions before classification |

#### Design

```
┌─────────────────────────────────────────────────────────────────┐
│                    CLASSIFICATION ENGINE                         │
│                                                                 │
│  INPUT                                                          │
│  ├── G/L Account Master Data (number, description, group,       │
│  │   functional area, P&L type)                                 │
│  ├── Entity Accounting Policy (extracted rules)                 │
│  ├── Entity Type (manufacturing, banking, insurance, etc.)      │
│  ├── Similar Account Classifications (vector search results)    │
│  └── Posting Patterns (last 12 months line items)               │
│                                                                 │
│  PROCESSING PIPELINE                                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Stage 1: DESCRIPTION ANALYSIS                             │  │
│  │ • Tokenize and extract keywords                           │  │
│  │ • Match against IFRS 18 terminology dictionary            │  │
│  │ • Detect language; translate if needed                     │  │
│  │ • Output: keyword signals + description clarity score     │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                         ▼                                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Stage 2: POLICY RULE APPLICATION                          │  │
│  │ • Load entity-specific policy rules from HANA Cloud       │  │
│  │ • Match account keywords against policy rule patterns     │  │
│  │ • Apply entity type modifiers (bank → investing=operating)│  │
│  │ • Output: policy-based category + rule ID + match score   │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                         ▼                                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Stage 3: IFRS 18 DECISION TREE                            │  │
│  │ • Is it Income Tax? → Tax category                        │  │
│  │ • Is it Discontinued Operations? → Discontinued           │  │
│  │ • Does it relate solely to raising finance? → Financing   │  │
│  │ • Does it generate returns independently? → Investing     │  │
│  │ • Default → Operating (residual)                          │  │
│  │ • Output: rule-based category + decision path             │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                         ▼                                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Stage 4: SIMILARITY MATCHING                              │  │
│  │ • Vector-embed the account description                    │  │
│  │ • Search HANA Cloud vector store for top-N similar accts  │  │
│  │ • Retrieve their confirmed classifications                │  │
│  │ • Output: consensus category from similar accounts        │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                         ▼                                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Stage 5: LLM REASONING (SAP AI Core)                      │  │
│  │ • Construct prompt with all stage outputs + account data  │  │
│  │ • LLM produces: category, subcategory, reasoning,         │  │
│  │   IFRS 18 paragraph refs, split recommendation            │  │
│  │ • Output: LLM classification + structured reasoning       │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                         ▼                                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Stage 6: CONFIDENCE SCORING                               │  │
│  │ • Weighted formula:                                       │  │
│  │   Description clarity .......... 30%                      │  │
│  │   Policy rule alignment ........ 25%                      │  │
│  │   Decision tree match .......... 20%                      │  │
│  │   Similarity consensus ......... 15%                      │  │
│  │   Balance materiality .......... 10%                      │  │
│  │ • Output: final score (0–100%) + component breakdown      │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                         ▼                                       │
│  OUTPUT                                                         │
│  ├── IFRS 18 Category (Operating | Investing | Financing |      │
│  │   Income Tax | Discontinued)                                 │
│  ├── Subcategory (e.g., Revenue, SG&A, Interest Expense)        │
│  ├── Recommended FSV Node                                       │
│  ├── Confidence Score (0–100%)                                  │
│  ├── Confidence Component Breakdown                             │
│  ├── Plain-Language Reasoning (with IFRS 18 ¶ references)       │
│  ├── Alternative Classification (if confidence < 85%)           │
│  └── Split Recommendation (yes/no + proposed sub-accounts)      │
└─────────────────────────────────────────────────────────────────┘
```

#### Confidence-Based Routing Rules

| Confidence Range | Action | SLA | Approver |
|:---:|--------|-----|----------|
| **≥ 90%** | Auto-assign to FSV node | Immediate | System (logged) |
| **70–89%** | Create review task | 3 business days | Local Controller |
| **< 70%** | Escalate with full analysis | 5 business days | Group Accounting |
| **Any (material account)** | Always require human review regardless of confidence | 3 business days | Local Controller + Group Accounting |

Materiality threshold: configurable per entity; default = top 20% of P&L accounts by absolute balance.

---

### 3.2 FSV Builder

#### Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-FSV-01 | Create an IFRS 18 compliant FSV hierarchy with all mandatory nodes | Must Have | FSV contains Operating, Investing, Financing, Tax, Discontinued nodes + two mandatory subtotals |
| FR-FSV-02 | Assign G/L accounts to FSV nodes based on classification results | Must Have | Every classified P&L account is assigned to exactly one FSV leaf node |
| FR-FSV-03 | Validate FSV completeness — no unassigned P&L accounts | Must Have | Validation report shows 0 unassigned accounts |
| FR-FSV-04 | Validate FSV subtotals — Operating Profit and Profit Before Financing & Tax aggregate correctly | Must Have | Subtotal nodes sum their child nodes correctly |
| FR-FSV-05 | Support multiple FSV versions (IAS 1 legacy + IFRS 18 new) for parallel reporting | Must Have | Both FSVs can coexist and be activated independently |
| FR-FSV-06 | Support entity-specific FSV variations within a group FSV template | Should Have | Local nodes can be added under group-standard parent nodes |
| FR-FSV-07 | Generate gap analysis comparing current (IAS 1) FSV to proposed IFRS 18 FSV | Should Have | Report shows account movements between old and new nodes |

#### Design — Target FSV Node Hierarchy

```
IFRS 18 INCOME STATEMENT FSV
│
├── 1000  OPERATING
│   ├── 1100  Revenue
│   │   ├── 1110  Revenue from Contracts with Customers
│   │   ├── 1120  Other Revenue
│   │   └── 1130  Revenue Adjustments
│   ├── 1200  Cost of Sales
│   │   ├── 1210  Material Costs
│   │   ├── 1220  Production Labor
│   │   ├── 1230  Manufacturing Overhead
│   │   └── 1240  Depreciation — Production
│   ├── 1300  Operating Expenses
│   │   ├── 1310  Selling & Distribution
│   │   ├── 1320  General & Administrative
│   │   ├── 1330  Research & Development
│   │   └── 1340  Other Operating Expenses
│   ├── 1400  Other Operating Income
│   ├── 1500  FX Gains/Losses — Operating Items
│   └── 1600  Share of Profit — Integral Associates
│
├── ══  OPERATING PROFIT  [Mandatory Subtotal: sum of 1000]
│
├── 2000  INVESTING
│   ├── 2100  Interest Income (Non-Financing)
│   ├── 2200  Dividend Income
│   ├── 2300  Fair Value Changes — Investments
│   ├── 2400  Gains/Losses on Disposal of Investments
│   ├── 2500  Share of Profit — Non-Integral Associates
│   └── 2600  FX Gains/Losses — Investing Items
│
├── ══  PROFIT BEFORE FINANCING AND INCOME TAX  [Mandatory Subtotal: 1000 + 2000]
│
├── 3000  FINANCING
│   ├── 3100  Interest Expense — Borrowings
│   ├── 3200  Interest Expense — Lease Liabilities
│   ├── 3300  Other Financing Costs
│   ├── 3400  Finance Income
│   └── 3500  FX Gains/Losses — Financing Items
│
├── ══  PROFIT BEFORE TAX  [Subtotal: 1000 + 2000 + 3000]
│
├── 4000  INCOME TAX
│   ├── 4100  Current Tax Expense
│   └── 4200  Deferred Tax Expense
│
├── ══  PROFIT FROM CONTINUING OPERATIONS  [Subtotal: 1000 + 2000 + 3000 + 4000]
│
├── 5000  DISCONTINUED OPERATIONS
│   └── 5100  Profit/Loss from Discontinued Operations (net of tax)
│
└── ══  PROFIT FOR THE PERIOD  [Grand Total: 1000 + 2000 + 3000 + 4000 + 5000]
```

#### FSV Validation Rules

| Rule ID | Validation | Severity | Description |
|---------|-----------|----------|-------------|
| VAL-01 | Completeness | Critical | Every P&L G/L account with a non-zero balance must be assigned to an FSV node |
| VAL-02 | Uniqueness | Critical | No G/L account may be assigned to more than one FSV leaf node |
| VAL-03 | Subtotal Integrity | Critical | Operating Profit node must equal the sum of all nodes under 1000 |
| VAL-04 | Subtotal Integrity | Critical | Profit Before Financing & Tax must equal 1000 + 2000 |
| VAL-05 | Category Consistency | High | Account's IFRS 18 category must match the FSV node's category |
| VAL-06 | FX Split Check | High | Any FX account assigned to Operating must not contain financing-related FX postings |
| VAL-07 | Associate Disaggregation | High | Associate profit accounts must be split between integral (1600) and non-integral (2500) |
| VAL-08 | Dormant Account Check | Medium | Accounts with no balance in current or comparative period flagged for review |
| VAL-09 | Cross-Entity Consistency | Medium | Same G/L account should have the same classification across entities (unless policy differs) |
| VAL-10 | MPM Reconciliation | Medium | If MPM nodes exist, they must reconcile to the nearest IFRS-defined subtotal |

---

### 3.3 Split Detection & Recommendation

#### Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-SP-01 | Detect FX accounts that post across multiple IFRS 18 categories | Must Have | All FX accounts with mixed-category postings are flagged |
| FR-SP-02 | Detect associate/JV profit accounts requiring disaggregation | Must Have | All associate accounts are flagged for integral vs. non-integral analysis |
| FR-SP-03 | Propose new sub-accounts for each split with naming conventions | Should Have | Proposed accounts follow entity's naming/numbering convention |
| FR-SP-04 | Estimate balance allocation across proposed sub-accounts using posting analysis | Should Have | Allocation percentages based on last 12 months of posting patterns |

#### Design — Split Detection Logic

```
FOR EACH P&L G/L ACCOUNT:
│
├── CHECK 1: Is account description FX-related?
│   (keywords: "foreign exchange", "FX", "currency", "translation")
│   │
│   └── YES → Analyze posting counterparts
│       ├── Trade receivables/payables → Operating FX
│       ├── Borrowings/bonds/notes → Financing FX
│       ├── Investments/securities → Investing FX
│       └── Mixed → SPLIT REQUIRED
│           → Propose: {AcctNo}10 FX-Operating
│                      {AcctNo}20 FX-Financing
│                      {AcctNo}30 FX-Investing
│
├── CHECK 2: Is account associate/JV-related?
│   (keywords: "associate", "joint venture", "equity method", "share of profit")
│   │
│   └── YES → Check accounting policy for integral classification
│       ├── All integral → Assign to Operating (1600)
│       ├── All non-integral → Assign to Investing (2500)
│       └── Mixed → SPLIT REQUIRED
│           → Propose: {AcctNo}10 Associates-Operating
│                      {AcctNo}20 Associates-Investing
│
├── CHECK 3: Does account post to multiple functional areas?
│   (posting pattern analysis: cost center types, profit center assignments)
│   │
│   └── YES + categories differ → Flag for review
│
└── CHECK 4: Does account description suggest hybrid instrument?
    (keywords: "convertible", "hybrid", "compound", "embedded derivative")
    │
    └── YES → Escalate to Group Accounting for manual assessment
```

---

### 3.4 MPM (Management-Defined Performance Measures) Support

#### Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-MPM-01 | Tag G/L accounts with MPM inclusion/exclusion flags | Should Have | Custom field `MPM_RELEVANT` on classification record |
| FR-MPM-02 | Define MPM structures as overlay nodes on the FSV | Should Have | MPMs linked to IFRS subtotals with reconciliation rules |
| FR-MPM-03 | Generate MPM-to-IFRS reconciliation report automatically | Should Have | Report shows IFRS subtotal ± MPM adjustments = MPM value |

#### Design

MPMs are implemented as **overlay tags** rather than separate FSV hierarchies:

```
IFRS 18 Operating Profit           XXX    [FSV subtotal node 1000]
  + Add back: Restructuring costs   XX    [Tagged MPM_EXCLUDE on accts in 1340]
  + Add back: Impairments            X    [Tagged MPM_EXCLUDE on accts in 1340]
  − Remove: One-time gains         (XX)   [Tagged MPM_EXCLUDE on accts in 1400]
  ─────────────────────────────────────
  = Adjusted Operating Profit       XXX    [MPM — disclosed in notes]
```

Each G/L account can carry an `MPM_RELEVANT` flag with values:
- `INCLUDED` — contributes to the MPM (standard)
- `EXCLUDED` — adjusted out of the MPM
- `N/A` — not relevant to any MPM

---

### 3.5 Comparative Period Support

#### Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-CP-01 | Support dual FSV activation (IAS 1 legacy + IFRS 18) for parallel reporting | Must Have | Both FSVs produce valid financial statements for the same period |
| FR-CP-02 | Apply IFRS 18 classifications retrospectively to comparative period data | Must Have | Comparative year (2026) income statement can be generated using IFRS 18 FSV |
| FR-CP-03 | Generate reclassification journal entries for comparative period if needed | Should Have | System produces reclassification entries with audit documentation |
| FR-CP-04 | Track classification effective dates for temporal accuracy | Must Have | Each classification record has `EFFECTIVE_FROM` and `EFFECTIVE_TO` dates |

#### Design — Dual-FSV Approach

```
                    2026 DATA                    2027 DATA
                  (Comparative)                 (Current)
                       │                            │
          ┌────────────┼────────────┐    ┌──────────┼──────────┐
          ▼            ▼            ▼    ▼          ▼          ▼
    ┌──────────┐ ┌──────────┐   ┌──────────┐ ┌──────────┐
    │ IAS 1    │ │ IFRS 18  │   │ IAS 1    │ │ IFRS 18  │
    │ FSV      │ │ FSV      │   │ FSV      │ │ FSV      │
    │ (Legacy) │ │ (New)    │   │ (Legacy) │ │ (New)    │
    └──────────┘ └──────────┘   └──────────┘ └──────────┘
         │            │              │            │
         ▼            ▼              ▼            ▼
    Internal     Published      Internal     Published
    Reference    Comparative    Reference    Primary
    Only         Year           Only         Statement
```

The AI agent maintains classification history with effective dates so that:
- The **IFRS 18 FSV** can be applied to 2026 comparative data
- Any reclassification differences between IAS 1 and IFRS 18 are documented
- Audit trail shows when each classification was established

---

### 3.6 Auditability & Governance

#### Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-AU-01 | Log every AI classification proposal with timestamp, inputs, reasoning, and confidence | Must Have | Immutable audit log in SAP Audit Log Service |
| FR-AU-02 | Log every human action (approve, override, escalate) with user ID and comment | Must Have | Complete decision chain traceable per account |
| FR-AU-03 | Support audit export in standard format | Must Have | CSV/PDF export of classification decisions per entity/period |
| FR-AU-04 | Provide "why was this account classified here?" query capability | Should Have | Joule can answer provenance questions for any account |
| FR-AU-05 | Detect and alert on classification anomalies (e.g., account reclassified without policy change) | Should Have | Alert via SAP Alert Notification Service |

#### Design — Audit Record Structure

Each classification event produces an immutable audit record:

```json
{
  "audit_id": "AUD-2027-001234",
  "timestamp": "2027-03-15T14:23:07Z",
  "action": "AI_CLASSIFICATION_PROPOSED",
  "gl_account": "680000",
  "chart_of_accounts": "YCOA",
  "company_code": "1000",
  "previous_category": null,
  "proposed_category": "OPERATING",
  "proposed_subcategory": "FX_OPERATING",
  "proposed_fsv_node": "1500",
  "confidence_score": 72,
  "confidence_breakdown": {
    "description_clarity": 80,
    "policy_alignment": 65,
    "decision_tree_match": 70,
    "similarity_consensus": 75,
    "balance_materiality": 60
  },
  "reasoning": "Account 680000 'FX Gains/Losses' contains postings related to trade receivables (62%) and borrowings (38%). Per IFRS 18 ¶B31-B33, FX must follow the underlying item. Recommend splitting. Assigned to Operating pending split decision.",
  "ifrs18_references": ["¶B31", "¶B32", "¶B33"],
  "policy_rule_applied": "RULE-042",
  "similar_accounts_consulted": ["680010", "680020", "681000"],
  "split_recommended": true,
  "alternative_classification": {
    "category": "SPLIT",
    "detail": "680010 FX-Operating, 680020 FX-Financing"
  },
  "performed_by": "JOULE_AGENT",
  "review_status": "PENDING_REVIEW",
  "reviewed_by": null,
  "review_comment": null
}
```

---

## 4. Non-Functional Requirements

### 4.1 Performance

| Requirement | Target | Rationale |
|-------------|--------|-----------|
| Single account classification latency | < 5 seconds | Interactive Joule conversation must feel responsive |
| Batch classification throughput | 500 accounts / hour | Initial FSV creation for a large entity in < 6 hours |
| FSV validation (full scan) | < 2 minutes for 3,000 accounts | Pre-close validation must not block period-end process |
| Vector similarity search | < 500ms per query | Used in every classification; must not bottleneck the pipeline |
| Daily maintenance scan | Complete within 30-minute batch window | Overnight processing before business hours |

### 4.2 Scalability

| Dimension | Requirement | Design Approach |
|-----------|-------------|-----------------|
| Number of G/L accounts | Up to 10,000 per entity | HANA Cloud in-memory processing; batch parallelization |
| Number of entities | Up to 200 in a single group | Entity-level partitioning; shared policy rules with local overrides |
| Concurrent users | Up to 50 simultaneous Joule sessions | BTP auto-scaling; stateless agent design |
| Historical data | 5+ years of classification history | HANA Cloud columnar storage with archiving policy |

### 4.3 Availability & Resilience

| Requirement | Target |
|-------------|--------|
| Availability SLA | 99.5% (aligned with SAP BTP SLA) |
| Recovery Time Objective (RTO) | < 4 hours |
| Recovery Point Objective (RPO) | < 1 hour |
| Graceful degradation | If AI Core is unavailable, queue classification requests; do not block account creation in S/4HANA |

### 4.4 Security

| Requirement | Implementation |
|-------------|---------------|
| Authentication | SAP Cloud Identity Services (IAS); SSO via SAML 2.0 / OIDC |
| Authorization | Role-based: Viewer, Reviewer, Approver, Admin (see Doc 06) |
| Data residency | All processing within SAP BTP region; no data leaves trust boundary |
| LLM data handling | Account descriptions sent to AI Core LLM; no customer financial amounts included in prompts |
| Content filtering | AI Core guardrails prevent prompt injection; agent restricted to registered tools only |
| Encryption | At rest: HANA Cloud native encryption; In transit: TLS 1.3 |
| Least privilege | Agent service account has read-only access to S/4HANA; FSV write operations require human-approved workflow trigger |

### 4.5 Compliance & Auditability

| Requirement | Implementation |
|-------------|---------------|
| Immutable audit log | SAP Audit Log Service; write-once, append-only |
| Retention period | 7 years (aligned with financial record retention) |
| Export capability | On-demand CSV/PDF export per entity, per period |
| External auditor access | Read-only dashboard role; direct access to classification audit trail |
| Change management | All agent logic changes (prompts, rules, thresholds) version-controlled in Git and transported via SAP Cloud TMS |

---

## 5. Design Decisions & Rationale

### 5.1 Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|------------------------|
| DD-01 | **Multi-stage classification pipeline** (6 stages) rather than single LLM call | Deterministic stages (decision tree, policy rules) provide explainability and consistency; LLM adds flexibility for edge cases; combined approach produces higher accuracy than either alone | Pure LLM approach (rejected: less explainable, harder to audit), Pure rule-based (rejected: too rigid for varied account descriptions) |
| DD-02 | **Confidence-based routing** with three tiers (auto/review/escalate) | Balances automation efficiency with risk management; material accounts always get human review | Binary approve/reject (rejected: too coarse), All-human-review (rejected: defeats purpose of AI assistance) |
| DD-03 | **Residual-default-to-Operating** in decision tree | Directly implements IFRS 18 core principle; ensures no account is left unclassified | Require explicit classification for all categories (rejected: would create bottleneck for hundreds of clearly-operating accounts) |
| DD-04 | **Vector similarity search** for account matching | Handles variations in account descriptions across entities and languages; improves over time as more accounts are classified | Keyword-only matching (rejected: too brittle), Manual mapping tables (rejected: not scalable) |
| DD-05 | **Dual-FSV parallel reporting** rather than FSV migration | Allows comparative period restatement without disrupting existing IAS 1 reporting; supports gradual transition | In-place FSV modification (rejected: risk of disrupting current reporting), Separate reporting system (rejected: data duplication) |
| DD-06 | **Event-driven maintenance** for new accounts via SAP Event Mesh | Ensures real-time classification of new accounts; eliminates risk of unassigned accounts at period-end | Periodic batch only (rejected: accounts could remain unclassified for days), Manual trigger only (rejected: relies on human memory) |
| DD-07 | **Overlay tagging** for MPMs rather than separate FSV hierarchy | Simpler to maintain; MPMs share the same underlying data; reconciliation is automatic | Separate MPM FSV (rejected: duplication and maintenance burden), Spreadsheet-based MPM (rejected: not auditable) |
| DD-08 | **CAP (Cloud Application Programming Model) on Node.js** for agent application | SAP-recommended stack for BTP development; native Joule SDK support; strong OData integration with S/4HANA | Python (rejected: weaker SAP integration), Java CAP (viable alternative, but Node.js preferred for Joule SDK maturity) |

### 5.2 AI Model Selection Criteria

| Criterion | Weight | Evaluation Approach |
|-----------|:------:|---------------------|
| Classification accuracy on IFRS 18 test set | 30% | Benchmark against 200 pre-classified accounts |
| Reasoning quality (explainability of decisions) | 25% | Human evaluation by IFRS specialists |
| Latency (single classification response time) | 15% | Measure p95 latency across 1,000 classifications |
| Data residency compliance | 15% | Must be available in SAP AI Core within required region |
| Cost per classification (token consumption) | 15% | Measure average tokens per classification call |

Candidate models (evaluated via SAP AI Core Generative AI Hub):
- **GPT-4o** — Strong reasoning, widely benchmarked
- **Claude 3.5 Sonnet** — Strong at structured output, good at following complex instructions
- **Gemini Pro** — Cost-effective, good multilingual support
- **SAP-fine-tuned model** — If available; would have strongest SAP domain knowledge

---

## 6. Integration Design

### 6.1 Data Flow — End-to-End Classification

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  S/4HANA     │     │  BTP Agent   │     │  HANA Cloud  │
│              │     │  Layer       │     │              │
│ G/L Master   │────▶│ read_gl_     │────▶│ Store raw    │
│ Data         │ API │ accounts()   │     │ account data │
│              │     │              │     │              │
│ Trial        │────▶│ read_trial_  │────▶│ Store        │
│ Balance      │ API │ balance()    │     │ balances     │
└──────────────┘     │              │     └──────────────┘
                     │              │
┌──────────────┐     │              │     ┌──────────────┐
│  Accounting  │     │ parse_       │     │  AI Core     │
│  Policy Doc  │────▶│ policy_doc() │────▶│ LLM extracts │
│  (PDF/Word)  │ DOX │              │     │ rules        │
└──────────────┘     │              │     └──────────────┘
                     │              │
                     │ classify_    │     ┌──────────────┐
                     │ account()    │────▶│ AI Core      │
                     │ (per account)│     │ LLM classif. │
                     │              │◀────│ + reasoning  │
                     │              │     └──────────────┘
                     │              │
                     │ Confidence   │     ┌──────────────┐
                     │ ≥ 90%:       │────▶│ S/4HANA      │
                     │ assign_to_   │ API │ FSV updated  │
                     │ fsv_node()   │     └──────────────┘
                     │              │
                     │ Confidence   │     ┌──────────────┐
                     │ < 90%:       │────▶│ SAP Build    │
                     │ submit_for_  │ API │ Process Auto │
                     │ review()     │     │ (Review WF)  │
                     │              │     └──────────────┘
                     │              │
                     │ All results: │     ┌──────────────┐
                     │ log_audit()  │────▶│ Audit Log    │
                     │              │     │ Service      │
                     └──────────────┘     └──────────────┘
```

### 6.2 API Contract Summary

| Operation | Method | Endpoint | Request | Response |
|-----------|--------|----------|---------|----------|
| Get G/L Accounts | GET | `/sap/opu/odata4/sap/api_glaccountinchartofaccounts/A_GLAccountInChartOfAccounts` | `$filter=CreatedOn gt '2027-01-01'` | Array of G/L account objects |
| Get Trial Balance | GET | `/sap/opu/odata4/sap/c_trialbalance/C_TrialBalance` | `$filter=CompanyCode eq '1000' and FiscalPeriod eq '001'` | Array of account balances |
| Read FSV | POST | `/sap/bc/soap/sap/bapi_fsv_read` | FSV name, version | FSV hierarchy with node assignments |
| Update FSV Node Assignment | POST | `/sap/bc/soap/sap/bapi_fsv_account_assign` | Account number, FSV node | Success/failure |
| Store Classification | POST | `/api/ifrs18/classifications` (BTP) | Classification record JSON | Created record |
| Create Review Task | POST | `/api/ifrs18/reviews` (BTP → SPA) | Account list, proposals | Task IDs |

---

## 7. Testing Strategy

### 7.1 Test Levels

| Level | Scope | Approach | Tool |
|-------|-------|----------|------|
| **Unit Tests** | Individual classification stages, confidence scoring, FSV validation rules | Automated; run on every code change | Jest (Node.js) |
| **Integration Tests** | Agent tool calls to S/4HANA APIs, HANA Cloud read/write, AI Core LLM calls | Automated with mocked external services + periodic live integration | CAP testing framework |
| **Classification Accuracy Tests** | End-to-end classification of pre-labeled account test set (200+ accounts) | Benchmark accuracy, precision, recall per category | Custom test harness |
| **Regression Tests** | Re-run classification on previously confirmed accounts after prompt/rule changes | Automated; detect unintended reclassifications | Custom regression suite |
| **User Acceptance Testing** | Finance users review agent proposals for real entity data | Manual; structured test scripts with sign-off | SAP Build Process Automation |
| **Performance Tests** | Batch classification throughput, API latency, concurrent user load | Automated load tests | k6 or JMeter |

### 7.2 Classification Accuracy Benchmarks

| Metric | Target (Phase 2) | Target (Phase 6) | Measurement |
|--------|:-----------------:|:-----------------:|-------------|
| Overall accuracy | ≥ 85% | ≥ 92% | Correct category / total accounts |
| Operating precision | ≥ 90% | ≥ 95% | True Operating / predicted Operating |
| Investing recall | ≥ 80% | ≥ 90% | Correctly identified Investing / actual Investing |
| Financing recall | ≥ 80% | ≥ 90% | Correctly identified Financing / actual Financing |
| Split detection rate | ≥ 75% | ≥ 90% | Correctly flagged splits / actual splits needed |
| False auto-assign rate | < 3% | < 1% | Incorrect auto-assignments (≥90% conf.) / total auto-assignments |

---

## 8. Relationship to Other Documents

| This Document Section | Relates To |
|----------------------|------------|
| §2 Traceability Matrix | Doc 01 — IFRS 18 Requirements & Business Impact |
| §3.1 Classification Engine | Doc 08 §2.3 — Classification Engine Design |
| §3.2 FSV Builder | Doc 04 — Reporting Structure FSV Design |
| §3.3 Split Detection | Doc 03 — G/L Account Restructuring |
| §3.4 MPM Support | Doc 01 §2.4 — Management-Defined Performance Measures |
| §3.5 Comparative Period | Doc 02 — Business Process Changes |
| §3.6 Auditability | Doc 06 — Human Review & Governance |
| §4 Non-Functional Requirements | Doc 07 — SAP Tools & Technology Stack |
| §5 Design Decisions | Doc 08 — Solution Design & Architecture |
| §6 Integration Design | Doc 07 §3 — SAP S/4HANA APIs Used |
| §7 Testing Strategy | Doc 08 §8 — Implementation Phases |
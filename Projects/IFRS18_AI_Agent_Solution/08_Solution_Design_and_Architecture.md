# Solution Design & Architecture

## 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER LAYER                                  │
│                                                                     │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐ │
│  │ SAP Fiori        │  │ SAP Task Center  │  │ SAP Analytics    │ │
│  │ Launchpad        │  │ (Review Inbox)   │  │ Cloud Dashboard  │ │
│  │                  │  │                  │  │                  │ │
│  │ • Joule Chat     │  │ • Approve/Reject │  │ • FSV Health     │ │
│  │ • FSV Viewer     │  │ • Override       │  │ • Consistency    │ │
│  │ • Config UI      │  │ • Bulk Actions   │  │ • Trends         │ │
│  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘ │
│           │                     │                      │           │
└───────────┼─────────────────────┼──────────────────────┼───────────┘
            │                     │                      │
            ▼                     ▼                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       AGENT LAYER (SAP BTP)                         │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                   JOULE AI AGENT                             │   │
│  │                                                             │   │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐              │   │
│  │  │ Planner   │  │ Classifier│  │ Validator  │              │   │
│  │  │           │  │           │  │            │              │   │
│  │  │ Decides   │  │ Classifies│  │ Checks FSV │              │   │
│  │  │ what to   │  │ accounts  │  │ complete-  │              │   │
│  │  │ do next   │  │ into IFRS │  │ ness and   │              │   │
│  │  │ based on  │  │ 18 cate-  │  │ consistency│              │   │
│  │  │ user      │  │ gories    │  │            │              │   │
│  │  │ request   │  │           │  │            │              │   │
│  │  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘              │   │
│  │        │              │              │                      │   │
│  │  ┌─────┴──────────────┴──────────────┴──────────────────┐  │   │
│  │  │              AGENT TOOL REGISTRY                      │  │   │
│  │  │                                                       │  │   │
│  │  │  read_gl_accounts     classify_account                │  │   │
│  │  │  read_fsv_structure   assign_to_fsv_node              │  │   │
│  │  │  read_trial_balance   create_fsv_node                 │  │   │
│  │  │  parse_policy_doc     validate_fsv                    │  │   │
│  │  │  find_similar_accts   generate_report                 │  │   │
│  │  │  get_posting_pattern  submit_for_review               │  │   │
│  │  └──────────────────────────┬────────────────────────────┘  │   │
│  │                             │                               │   │
│  └─────────────────────────────┼───────────────────────────────┘   │
│                                │                                    │
│  ┌──────────────┐  ┌──────────┴──────────┐  ┌──────────────────┐  │
│  │ SAP AI Core  │  │ SAP HANA Cloud      │  │ SAP Build        │  │
│  │              │  │                     │  │ Process Autom.   │  │
│  │ • LLM API   │  │ • Audit Trail       │  │                  │  │
│  │ • Embeddings │  │ • Vector Store      │  │ • Review WF      │  │
│  │ • Prompts   │  │ • Classification DB │  │ • Approval WF    │  │
│  │              │  │ • Rules Store       │  │ • Deploy WF      │  │
│  └──────────────┘  └─────────────────────┘  └──────────────────┘  │
│                                                                     │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    DATA LAYER (SAP S/4HANA)                         │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ G/L Account  │  │ Financial    │  │ Trial Balance /          │ │
│  │ Master Data  │  │ Statement    │  │ Line Items               │ │
│  │ (SKA1/SKB1)  │  │ Version (FSV)│  │ (FAGLFLEXT/ACDOCA)      │ │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘ │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ Chart of     │  │ Functional   │  │ Event Mesh               │ │
│  │ Accounts     │  │ Area / CoCd  │  │ (Account Created/Changed)│ │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Agent Design — Components

### 2.1 Agent Core (Joule Framework)

The agent is built as a **multi-tool AI agent** within the SAP Joule framework. It uses a **ReAct (Reasoning + Acting)** pattern where it:

1. **Receives** a user request or system trigger
2. **Reasons** about what steps are needed (using LLM)
3. **Acts** by calling one or more tools
4. **Observes** the tool results
5. **Repeats** until the task is complete
6. **Responds** to the user with results

```
User: "Classify all new accounts created this week"
        │
        ▼
┌─ AGENT REASONING ────────────────────────────────┐
│                                                   │
│  Thought: I need to find new accounts, then       │
│  classify each one. Let me start by querying      │
│  S/4HANA for accounts created in the last 7 days. │
│                                                   │
│  Action: call tool "read_gl_accounts"             │
│  Parameters: { created_after: "2027-01-13" }      │
│                                                   │
│  Observation: Found 12 new P&L accounts.          │
│                                                   │
│  Thought: Now I need to classify each account.    │
│  Let me retrieve the accounting policy rules and  │
│  classify them one by one.                        │
│                                                   │
│  Action: call tool "classify_account" (×12)       │
│                                                   │
│  Observation: 9 classified high confidence,       │
│  2 medium, 1 low.                                 │
│                                                   │
│  Thought: High confidence items can be auto-      │
│  assigned. Medium and low need review tasks.      │
│                                                   │
│  Action: call tool "assign_to_fsv_node" (×9)      │
│  Action: call tool "submit_for_review" (×3)       │
│                                                   │
│  Response: "I found 12 new accounts. 9 have been  │
│  auto-assigned. 3 need your review."              │
└───────────────────────────────────────────────────┘
```

### 2.2 Agent Tools (Detailed Specifications)

Each tool is a discrete function the agent can call:

| Tool Name | Input | Output | SAP API Used |
|-----------|-------|--------|-------------|
| `read_gl_accounts` | Filters (date, account range, company code) | List of G/L accounts with master data | A_GLAccountInChartOfAccounts OData |
| `read_fsv_structure` | FSV name, version | FSV hierarchy tree with node assignments | BAPI_FSV_* |
| `read_trial_balance` | Period, company code, account range | Account balances for materiality | C_TrialBalance CDS |
| `parse_policy_doc` | Document ID or uploaded file | Structured classification rules | SAP DOX + LLM |
| `find_similar_accounts` | Account description, category | Top-N similar accounts with classifications | HANA Cloud vector search |
| `get_posting_pattern` | Account number, period range | Posting types, amounts, counterpart accounts | API_JOURNALENTRYITEMBASIC |
| `classify_account` | Account master data, policy rules | IFRS 18 category, subcategory, confidence, reasoning | LLM (AI Core) |
| `assign_to_fsv_node` | Account number, FSV node | Confirmation of assignment | BAPI_FSV_* / Custom API |
| `create_fsv_node` | Node name, parent node, category | New FSV node created | BAPI_FSV_* / Custom API |
| `validate_fsv` | FSV name | Completeness report, unassigned accounts, subtotal validation | Custom logic + S/4 APIs |
| `generate_report` | Report type (summary, detail, gap analysis) | Formatted report | Custom logic + HANA data |
| `submit_for_review` | Account list, proposed classifications | Review tasks created in SPA | SAP Build Process Automation API |

### 2.3 Classification Engine Design

```
                    G/L Account Master Data
                           │
                           ▼
              ┌────────────────────────┐
              │   DESCRIPTION ANALYZER  │
              │                        │
              │ • Tokenize description │
              │ • Extract keywords     │
              │ • Detect language      │
              │ • Translate if needed  │
              │ • Match IFRS 18 terms  │
              └──────────┬─────────────┘
                         │
              ┌──────────▼─────────────┐
              │   POLICY MATCHER        │
              │                        │
              │ • Load entity policy   │
              │ • Find matching rules  │
              │ • Apply entity-specific│
              │   overrides            │
              └──────────┬─────────────┘
                         │
              ┌──────────▼─────────────┐
              │   IFRS 18 DECISION TREE│
              │                        │
              │ Income Tax? ──→ 4000   │
              │ Discontinued? ──→ 5000 │
              │ Financing? ──→ 3000    │
              │ Investing? ──→ 2000    │
              │ Default ──→ 1000 (Oper)│
              └──────────┬─────────────┘
                         │
              ┌──────────▼─────────────┐
              │   SIMILARITY ENGINE     │
              │                        │
              │ • Vector embed descr.  │
              │ • Search similar accts │
              │ • Check their classif. │
              │ • Boost/reduce conf.   │
              └──────────┬─────────────┘
                         │
              ┌──────────▼─────────────┐
              │   CONFIDENCE SCORER     │
              │                        │
              │ Description clarity 30%│
              │ Policy alignment   25% │
              │ Pattern match      20% │
              │ FSV consistency    15% │
              │ Balance material.  10% │
              │                        │
              │ → Final score: 0-100%  │
              └──────────┬─────────────┘
                         │
                         ▼
              ┌────────────────────────┐
              │   CLASSIFICATION RESULT │
              │                        │
              │ Category: Operating    │
              │ Subcategory: SG&A      │
              │ FSV Node: 1310         │
              │ Confidence: 94%        │
              │ Reasoning: "..."       │
              │ Alternatives: [...]    │
              └────────────────────────┘
```

---

## 3. Data Model

### 3.1 Core Entities (SAP HANA Cloud)

```
┌─────────────────────────────┐       ┌─────────────────────────────┐
│ IFRS18_CLASSIFICATION       │       │ IFRS18_AUDIT_LOG            │
├─────────────────────────────┤       ├─────────────────────────────┤
│ GL_ACCOUNT        (PK)     │       │ LOG_ID             (PK)    │
│ CHART_OF_ACCOUNTS (PK)     │       │ TIMESTAMP                  │
│ COMPANY_CODE      (PK)     │       │ ACTION_TYPE                │
│ IFRS18_CATEGORY            │───┐   │ PERFORMED_BY               │
│ IFRS18_SUBCATEGORY         │   │   │ GL_ACCOUNT                 │
│ FSV_NODE                   │   ├──▶│ PREVIOUS_CATEGORY          │
│ CONFIDENCE_SCORE           │   │   │ NEW_CATEGORY               │
│ CLASSIFICATION_SOURCE      │   │   │ CONFIDENCE_SCORE           │
│ AI_REASONING               │   │   │ AI_REASONING               │
│ HUMAN_COMMENT              │   │   │ HUMAN_COMMENT              │
│ MPM_RELEVANT               │   │   │ IFRS18_REFERENCE           │
│ LAST_REVIEW_DATE           │   │   │ POLICY_REFERENCE           │
│ REVIEWED_BY                │   │   └─────────────────────────────┘
│ STATUS                     │   │
└─────────────────────────────┘   │   ┌─────────────────────────────┐
                                  │   │ IFRS18_POLICY_RULE          │
┌─────────────────────────────┐   │   ├─────────────────────────────┤
│ IFRS18_FSV_NODE             │   │   │ RULE_ID            (PK)    │
├─────────────────────────────┤   │   │ ENTITY_TYPE                │
│ FSV_NAME           (PK)    │   │   │ RULE_TYPE                  │
│ NODE_ID            (PK)    │   │   │ KEYWORD_PATTERN            │
│ PARENT_NODE_ID             │   └──▶│ TARGET_CATEGORY            │
│ NODE_DESCRIPTION           │       │ TARGET_SUBCATEGORY         │
│ IFRS18_CATEGORY            │       │ PRIORITY                   │
│ SUBTOTAL_TYPE              │       │ SOURCE_DOCUMENT            │
│ DISPLAY_ORDER              │       │ EFFECTIVE_FROM             │
│ IS_ACTIVE                  │       │ EFFECTIVE_TO               │
└─────────────────────────────┘       └─────────────────────────────┘

┌─────────────────────────────┐
│ IFRS18_ACCOUNT_EMBEDDING    │
├─────────────────────────────┤
│ GL_ACCOUNT         (PK)    │
│ DESCRIPTION_VECTOR (REAL_V) │
│ LAST_UPDATED               │
└─────────────────────────────┘
```

### 3.2 Status Flow

```
NEW → AI_PROPOSED → AUTO_ASSIGNED → BATCH_REVIEWED → CONFIRMED
                  → PENDING_REVIEW → APPROVED → CONFIRMED
                  → PENDING_REVIEW → OVERRIDDEN → CONFIRMED
                  → ESCALATED → MANUALLY_CLASSIFIED → CONFIRMED
                  → SPLIT_REQUIRED → ACCOUNTS_SPLIT → (re-enter flow)
```

---

## 4. Integration Patterns

### 4.1 Event-Driven (Real-Time)

For new/changed accounts — triggered automatically:

```
S/4HANA                    Event Mesh              BTP Agent
   │                          │                       │
   │──Account Created────────▶│                       │
   │                          │──Event Notification──▶│
   │                          │                       │──classify_account()
   │                          │                       │──assign_to_fsv_node()
   │◀─────────────────────────────────────────────────│  (if high conf.)
   │  (FSV assignment written)│                       │──submit_for_review()
   │                          │                       │  (if medium/low)
```

### 4.2 Batch (Scheduled)

For periodic scans and validation — runs on schedule:

```
SAP Job Scheduling          BTP Agent               S/4HANA
   │                          │                       │
   │──Daily 02:00 trigger────▶│                       │
   │                          │──read_gl_accounts()──▶│
   │                          │◀──account list────────│
   │                          │──validate_fsv()──────▶│
   │                          │◀──validation result───│
   │                          │──generate_report()    │
   │                          │──send_notifications() │
```

### 4.3 User-Initiated (Interactive)

For on-demand classification and review — triggered by Joule conversation:

```
User (Fiori)               Joule Agent              S/4HANA
   │                          │                       │
   │──"Classify new accts"───▶│                       │
   │                          │──read_gl_accounts()──▶│
   │                          │◀──account list────────│
   │                          │──classify_account()   │
   │◀──"Found 12 accounts,   │                       │
   │   here are my proposals" │                       │
   │                          │                       │
   │──"Approve all high conf"▶│                       │
   │                          │──assign_to_fsv_node()▶│
   │◀──"9 accounts assigned"  │                       │
```

---

## 5. Security Design

| Layer | Control |
|-------|---------|
| **Authentication** | SAP Cloud Identity Services (IAS); SSO via SAML/OIDC; MFA for write operations |
| **Authorization** | Role-based (see Doc 06); agent actions scoped to user's authorization |
| **Data Residency** | All data processed within SAP BTP region; LLM calls via AI Core stay within trust boundary |
| **Content Filtering** | AI Core guardrails prevent prompt injection; agent can only call registered tools |
| **Audit** | All agent actions logged to SAP Audit Log Service (immutable); available for external audit |
| **Encryption** | Data at rest: HANA Cloud encryption; Data in transit: TLS 1.3; LLM prompts: encrypted |
| **Agent Guardrails** | Agent cannot modify FSV without approval workflow; cannot delete accounts; cannot bypass confidence routing |

---

## 6. Deployment Architecture

```
┌─────────────────────────────────────────┐
│           SAP BTP SUBACCOUNT            │
│                                         │
│  DEV Space                              │
│  ├── Agent App (CAP/Node.js)            │
│  ├── HANA Cloud (Dev schema)            │
│  ├── AI Core (Dev deployment)           │
│  └── SPA Workflows (Dev)               │
│                                         │
│  QAS Space                              │
│  ├── Agent App (CAP/Node.js)            │
│  ├── HANA Cloud (QAS schema)            │
│  ├── AI Core (QAS deployment)           │
│  └── SPA Workflows (QAS)               │
│                                         │
│  PRD Space                              │
│  ├── Agent App (CAP/Node.js)            │
│  ├── HANA Cloud (PRD schema)            │
│  ├── AI Core (PRD deployment)           │
│  └── SPA Workflows (PRD)               │
│                                         │
│  Transport: SAP Cloud TMS               │
│  CI/CD: SAP Continuous Integration      │
└─────────────────────────────────────────┘
         │              │            │
         ▼              ▼            ▼
    S/4HANA DEV    S/4HANA QAS   S/4HANA PRD
```

---

## 7. Prompt Engineering Design

### 7.1 System Prompt (Agent Identity)

```
You are an IFRS 18 Financial Statement Version (FSV) assistant
built on SAP Joule. You help finance teams classify G/L accounts
into IFRS 18 income statement categories and maintain FSV
structures in SAP S/4HANA.

Your capabilities:
- Read and analyze G/L account master data from S/4HANA
- Parse accounting policy documents to extract classification rules
- Classify accounts into: Operating, Investing, Financing,
  Income Tax, or Discontinued Operations
- Assign accounts to FSV nodes with confidence scores
- Detect accounts that need splitting (FX, associates)
- Validate FSV completeness and consistency
- Generate reports and summaries

Your principles:
- Always explain your reasoning with IFRS 18 paragraph references
- Never auto-assign accounts below 90% confidence
- Always flag material accounts for human review
- Provide alternative classifications when confidence is below 85%
- Respect entity-specific accounting policies over general rules
```

### 7.2 Classification Prompt Template

```
Classify the following G/L account into an IFRS 18 category.

ACCOUNT DETAILS:
- Number: {account_number}
- Description: {description}
- Account Group: {account_group}
- P&L Type: {pl_type}
- Functional Area: {functional_area}
- Current FSV Node: {current_fsv_node}

ENTITY ACCOUNTING POLICY RULES:
{extracted_policy_rules}

SIMILAR ACCOUNTS (already classified):
{similar_accounts_with_classifications}

IFRS 18 CATEGORIES:
1. Operating (residual) - Revenue, COGS, SG&A, R&D, other operating
2. Investing - Investment income, associate profit (non-integral),
   disposal of investments
3. Financing - Interest on debt, lease interest, FX on financing
4. Income Tax - Current and deferred tax
5. Discontinued Operations - Per IFRS 5

Provide:
1. Recommended IFRS 18 category
2. Recommended subcategory
3. Recommended FSV node
4. Confidence score (0-100%)
5. Plain-language reasoning (cite IFRS 18 paragraphs)
6. Alternative classification (if confidence < 85%)
7. Whether the account should be SPLIT (yes/no and why)
```

---

## 8. Implementation Phases

| Phase | Duration | Deliverables |
|-------|----------|-------------|
| **Phase 1: Foundation** | 4 weeks | BTP subaccount setup; AI Core provisioned; HANA Cloud schema created; S/4HANA API connectivity established; basic agent skeleton deployed |
| **Phase 2: Core Classification** | 6 weeks | Classification engine built and tested; IFRS 18 decision tree implemented; confidence scoring algorithm; policy document parser; similarity search |
| **Phase 3: FSV Management** | 4 weeks | FSV read/write APIs integrated; node creation and assignment tools; validation logic; gap analysis report |
| **Phase 4: Workflows** | 4 weeks | Review workflow in SPA; approval routing; Task Center integration; notification setup; audit trail |
| **Phase 5: Dashboard & Reporting** | 3 weeks | Compliance dashboard in SAC or Fiori; executive summary reports; trend analysis |
| **Phase 6: Testing & Refinement** | 4 weeks | End-to-end testing with real data; accuracy benchmarking; prompt tuning; user acceptance testing |
| **Phase 7: Pilot & Rollout** | 4 weeks | Pilot with 2-3 entities; gather feedback; refine; rollout plan for remaining entities |
| **Total** | **~29 weeks** | Full solution ready for production use |
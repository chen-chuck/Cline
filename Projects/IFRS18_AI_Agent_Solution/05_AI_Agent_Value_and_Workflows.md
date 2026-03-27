# The Joule AI Agent — Value Proposition & Workflows

## 1. What the AI Agent Does vs. What Humans Do

### AI Agent Responsibilities
- Read and interpret accounting policy documents (PDF/Word)
- Analyze financial report templates (target income statement layout)
- Retrieve and analyze G/L account master data from SAP S/4HANA
- Classify each P&L account into an IFRS 18 category with confidence scoring
- Assign each account to a specific FSV node
- Explain its reasoning in plain language for each classification
- Detect accounts that need splitting (FX, associates, mixed-use)
- Flag inconsistencies across entities
- Monitor for new or changed accounts and propose classifications
- Generate pre-close validation reports
- Maintain a complete audit trail
- Learn from human overrides to improve future accuracy

### Human Responsibilities
- Define accounting policies and IFRS 18 classification rules
- Make judgment calls on edge cases and ambiguous accounts
- Approve or override AI proposals
- Sign off on the final FSV structure
- Handle complex or unusual transactions
- Validate period-end reporting
- Interface with external auditors
- Set governance policies and approval thresholds

**The AI agent is an intelligent assistant, not a replacement. It handles labor-intensive pattern recognition while leaving judgment calls to qualified accountants.**

---

## 2. Workflow: FSV Creation (Initial Setup)

### Phase 1 — Input Gathering

| Step | Action | Who |
|------|--------|-----|
| 1.1 | Upload the entity's **accounting policy document** | Group Accounting |
| 1.2 | Upload the target **financial report template** | External Reporting |
| 1.3 | Connect the AI agent to SAP S/4HANA (G/L master data, existing FSV) | IT |
| 1.4 | Select entity type and **industry template** (manufacturing, banking, etc.) | Group Accounting |

### Phase 2 — AI Analysis

| Step | What the AI Agent Does |
|------|----------------------|
| 2.1 | **Parses the accounting policy** — Extracts classification rules: what the entity considers operating, investing, financing. Identifies FX treatment, associate handling, hybrid instruments. |
| 2.2 | **Analyzes the report template** — Identifies target line items, required subtotals, grouping rules. |
| 2.3 | **Retrieves all P&L G/L accounts** — Account number, description, group, functional area, current FSV assignment. |
| 2.4 | **Classifies each account** — Applies description analysis → policy rules → IFRS 18 decision tree → pattern matching → confidence scoring. |
| 2.5 | **Detects edge cases** — Flags ambiguous descriptions, accounts needing splits, mixed posting patterns, dormant accounts. |

### Phase 3 — Proposal Generation

| Deliverable | Content |
|-------------|---------|
| **Draft FSV hierarchy** | Complete tree with all nodes, sub-nodes, and subtotals |
| **Account-to-node mapping** | Every P&L account assigned to a specific FSV node |
| **Classification report** | Per account: current → proposed assignment, confidence, reasoning |
| **Gap analysis** | Differences from the current (IAS 1) FSV |
| **Split recommendations** | Accounts that must be split, with proposed new account structures |
| **Executive summary** | Statistics: accounts per category, items needing review, materiality |

### Phase 4 — Human Review

| Step | Action | Who |
|------|--------|-----|
| 4.1 | Review executive summary and proposed FSV structure | Group Accounting |
| 4.2 | **Batch-approve** high-confidence items (≥90%) | Local Controller |
| 4.3 | **Individually review** medium-confidence items (70-89%) | Local Controller |
| 4.4 | **Resolve** low-confidence and edge-case items (<70%) | Group Accounting |
| 4.5 | **Decide** on account split recommendations | Group Accounting + IT |
| 4.6 | **Sign off** on the complete FSV | CFO / Group Controller |

### Phase 5 — Deployment

| Step | Action |
|------|--------|
| 5.1 | Create the IFRS 18 FSV in SAP S/4HANA |
| 5.2 | Assign all approved accounts to FSV nodes |
| 5.3 | Populate IFRS 18 classification fields on G/L master data |
| 5.4 | Validate: confirm no unassigned P&L accounts |
| 5.5 | Generate deployment audit log |
| 5.6 | Activate FSV for reporting |

---

## 3. Workflow: Daily FSV Maintenance

### Why Ongoing Maintenance Is Needed

| Change Event | Frequency | FSV Impact |
|-------------|-----------|------------|
| New G/L account created | Weekly–Monthly | Needs FSV node assignment |
| Account description changed | Monthly | May affect classification |
| New entity onboarded | Quarterly | Local accounts need mapping |
| Accounting policy updated | Annually | May reclassify multiple accounts |
| Organizational restructuring | Ad hoc | May require new FSV nodes |
| New transaction types | Ad hoc | May need new accounts + mapping |

### Daily Maintenance Cycle

```
STEP 1: SCAN FOR CHANGES (automated, runs daily)
─────────────────────────────────────────────────
• Any new P&L G/L accounts created?
• Any account descriptions modified?
• Any accounts currently unassigned in the FSV?
• Any posting activity on previously dormant accounts?
• Any updated accounting policy documents uploaded?

STEP 2: CLASSIFY & SCORE
─────────────────────────
For each detected change:
• Apply IFRS 18 classification logic
• Cross-reference accounting policy rules
• Compare with similar existing accounts
• Calculate confidence score
• Generate reasoning

STEP 3: ROUTE BY CONFIDENCE
────────────────────────────
HIGH (≥ 90%):
  → Auto-assign to FSV node
  → Log in audit trail
  → Include in daily summary

MEDIUM (70-89%):
  → Create review task for Local Controller
  → Include recommendation and reasoning
  → SLA: 3 business days

LOW (< 70%):
  → Escalate to Group Accounting
  → Full analysis and alternatives
  → SLA: 5 business days
  → Flag in compliance dashboard

STEP 4: REPORT
───────────────
Daily summary:
• New accounts detected and classified
• Items auto-assigned (high confidence)
• Items pending review (medium)
• Items escalated (low)
• FSV completeness status
```

### Periodic Reviews

| Review | Frequency | Purpose |
|--------|-----------|---------|
| **Monthly FSV Health Check** | Monthly | Verify all accounts assigned; flag dormant accounts; check for drift |
| **Quarterly Consistency Review** | Quarterly | Compare classifications across entities; flag inconsistencies |
| **Annual Policy Alignment** | Annually | Re-scan all accounts against updated policy; comprehensive reclassification |
| **Pre-Close Validation** | Each close | Ensure FSV completeness; validate subtotals; prepare reclassification entries |

---

## 4. Example AI Agent Interaction

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  JOULE — IFRS 18 FSV ASSISTANT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

User:  "Create a new IFRS 18 Income Statement FSV for our
        manufacturing entity."

Joule: "I've completed my analysis. Here's what I found:

        📊 ANALYSIS SUMMARY
        ───────────────────────────────────────
        Total P&L accounts scanned:        847

        Classification results:
        • Operating ........... 612 (72%)  avg conf. 94%
        • Investing ...........  48  (6%)  avg conf. 87%
        • Financing ...........  89 (11%)  avg conf. 91%
        • Income Tax ..........  34  (4%)  avg conf. 98%
        • Discontinued ........   5  (1%)  avg conf. 82%
        • ⚠ Needs Review ......  59  (7%)  avg conf. 61%

        🔍 KEY FINDINGS
        ───────────────────────────────────────
        • 23 FX accounts post from multiple categories
          → Recommend splitting into category-specific accounts

        • 8 associate/JV accounts need disaggregation
          between Operating and Investing (IFRS 18 ¶60-65)

        • 15 accounts have generic descriptions that
          prevent reliable classification

        • 13 accounts appear misclassified in the
          current FSV based on your accounting policy

        What would you like to do next?
        (a) Review the 59 accounts needing attention
        (b) See the full account-by-account proposal
        (c) View the proposed FSV hierarchy
        (d) See the gap analysis vs. current FSV"

User:  "Show me option (a)"

Joule: "Here are the items needing your input, ordered
        by materiality:

        1. 680000 — FX Gains/Losses (Balance: €2.4M)
           Issue: SPLIT REQUIRED
           This account posts FX from trade receivables
           (Operating) and loan balances (Financing).
           Per IFRS 18 ¶B31-B33, FX must follow the
           underlying item's category.
           → Recommend splitting into:
             680010 FX - Trade Items     (Operating)
             680020 FX - Borrowings      (Financing)
             680030 FX - Investments     (Investing)
           [Accept Split] [Keep as Operating] [Other]

        2. 675000 — Share of Profit, Associates (€1.8M)
           Issue: DISAGGREGATION REQUIRED
           Your policy (p.23) identifies 3 associates:
           2 strategic (operating) and 1 financial
           investment (investing).
           → Recommend splitting into:
             675010 Share of Profit - Operating Assoc.
             675020 Share of Profit - Investment Assoc.
           [Accept Split] [Keep in Investing] [Other]

        3. 650000 — Other Income (€0.5M)
           Issue: AMBIGUOUS DESCRIPTION
           Posting analysis (last 12 months):
           • 60% scrap sales → Operating
           • 25% rental income → Potentially Investing
           • 15% miscellaneous → Operating (residual)
           → Recommend: Split or assign to Operating
           [Assign to Operating] [Split] [Review Details]

        ... (56 more items)"
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 5. How the AI Agent Learns Over Time

The agent improves through a continuous feedback loop:

```
AI PROPOSES classification
       │
       ▼
HUMAN REVIEWS
  • Approves → Reinforces the AI's pattern
  • Overrides → AI learns the exception
  • Adds comments → AI captures new keywords/context
       │
       ▼
RULES REFINED
  • Entity-specific patterns stored
  • New keyword-to-category mappings
  • Override patterns generalized where applicable
       │
       ▼
FUTURE PROPOSALS are more accurate
  • Higher confidence scores over time
  • Fewer items requiring manual review
  • More items qualifying for auto-assignment
```

**Expected improvement trajectory:**

| Metric | Month 1 | Month 6 | Month 12 |
|--------|:-------:|:-------:|:--------:|
| Accounts auto-assigned (≥90% conf.) | 65-70% | 80-85% | 88-92% |
| Accounts needing review (70-89%) | 20-25% | 12-15% | 6-8% |
| Accounts escalated (<70%) | 8-12% | 3-5% | 1-3% |
| Average confidence score | 82% | 89% | 93% |

---

## 6. Expected Benefits & ROI

### Quantitative Benefits

| Benefit | Without AI Agent | With AI Agent | Improvement |
|---------|:---:|:---:|:---:|
| **Initial FSV creation** | 4-8 weeks per entity | 1-2 weeks (incl. review) | 70-80% faster |
| **New account classification** | 2-5 days delay | Same-day | 90%+ faster |
| **Unassigned accounts at period-end** | 5-15 typical | 0 (target) | Eliminated |
| **Classification errors found by auditors** | 3-8 per year | 0-1 per year | 80-90% reduction |
| **FTE effort for ongoing maintenance** | 0.5-1.0 FTE | 0.1-0.2 FTE (review only) | 75-80% reduction |
| **Period-end FSV validation** | 2-3 days manual | 2-3 hours automated | 85% faster |
| **New entity onboarding** | 3-6 weeks | 3-5 days | 80% faster |

### Qualitative Benefits

| Benefit | Description |
|---------|-------------|
| **Consistency** | Same classification logic applied uniformly across all entities and all accounts |
| **Auditability** | Every classification decision is documented with reasoning, policy reference, and approval chain |
| **Timeliness** | FSV is always up to date; no lag between account creation and classification |
| **Reduced audit risk** | Fewer misclassifications, complete FSV coverage, documented rationale |
| **Scalability** | Handles 500 or 5,000 accounts with the same efficiency |
| **Knowledge retention** | Classification logic is captured in the system, not in the heads of individual accountants |
| **Proactive compliance** | Issues are detected and flagged before they appear in financial statements |

### Estimated ROI (Illustrative)

For a multinational with 50 entities and 2,000 P&L accounts:

| Cost Component | Manual Approach | AI-Assisted Approach |
|---------------|:---:|:---:|
| Initial FSV creation | 200-400 person-days | 50-100 person-days |
| Annual maintenance | 100-200 person-days | 20-40 person-days |
| Audit remediation (reclassifications) | 30-60 person-days | 5-10 person-days |
| **Total Year 1** | **330-660 person-days** | **75-150 person-days** |
| **Total Year 2+** | **130-260 person-days** | **25-50 person-days** |

---

## 7. Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|:---:|:---:|------------|
| AI misclassifies a material account | Medium | High | Confidence-based routing ensures material/uncertain items always get human review |
| Users over-rely on AI and rubber-stamp approvals | Medium | High | Governance policy: sample-based re-review of auto-approved items; periodic audit |
| Accounting policy is ambiguous or incomplete | High | Medium | AI flags accounts where policy guidance is insufficient; prompts policy clarification |
| G/L account descriptions are too poor for AI analysis | High | Medium | Description standardization project as a prerequisite; AI reports description quality |
| Edge cases not covered by AI decision tree | Medium | Medium | Low-confidence routing ensures edge cases reach Group Accounting; feedback loop improves coverage |
| Resistance from accounting staff | Medium | Medium | Position AI as an assistant, not replacement; demonstrate time savings; involve staff in design |
| Integration complexity with SAP S/4HANA | Low | Medium | Use standard SAP APIs; leverage SAP BTP integration services |
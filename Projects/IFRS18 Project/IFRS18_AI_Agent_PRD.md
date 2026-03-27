# IFRS 18 Compliance AI Agent -- Product Requirements Document

## Document Info

| Field | Value |
|-------|-------|
| Product | Joule AI Agent for IFRS 18 FSV Compliance |
| Author | Product Management |
| Status | Draft |
| Last Updated | March 2026 |
| Target Release | Q3 2026 (ahead of IFRS 18 effective date: 1 January 2027) |

---

## 1. Problem Statement

### What is changing?

**IFRS 18** (*Presentation and Disclosure in Financial Statements*) replaces IAS 1 and takes effect on **1 January 2027**. It fundamentally restructures how companies present their income statement by requiring:

- **Five prescribed P&L categories**: Operating, Investing, Financing, Income Tax, Discontinued Operations
- **Two new mandatory subtotals**: Operating Profit and Profit Before Financing & Income Tax
- **Default-to-Operating rule**: Every income/expense item is Operating unless it specifically qualifies as Investing or Financing
- **Management-Defined Performance Measures (MPMs)**: Non-GAAP measures must be formally disclosed and reconciled
- **Comparative restatement**: Prior-year financials must be restated under the new structure

### Who is affected?

Every company that reports under IFRS -- approximately **50,000+ entities worldwide** -- must restructure their income statement presentation. For SAP S/4HANA Cloud Public Edition customers, this means rebuilding their **Financial Statement Versions (FSVs)**, the configuration objects that define how G/L accounts map to income statement line items.

### Why is this a hard problem?

| Challenge | Detail |
|-----------|--------|
| **Scale** | A typical enterprise has 500-5,000 P&L G/L accounts that each need classification |
| **Judgment** | Classification is not mechanical -- accounts like "FX Gains/Losses" or "Share of Profit from Associates" require interpretation of the entity's business activities |
| **Consistency** | Multi-entity groups must ensure consistent classification across dozens or hundreds of legal entities |
| **Timeline** | Companies need the new FSV ready for 2027 reporting, with 2026 comparatives restated -- meaning work must begin in 2026 |
| **Ongoing maintenance** | New accounts are created throughout the year; each one must be correctly classified immediately |
| **Expertise gap** | IFRS 18 is new -- most finance teams have limited experience with its classification rules |
| **Audit scrutiny** | Auditors will examine classification decisions closely during the first adoption year |

### What happens without a solution?

- **Manual effort**: Finance teams spend weeks classifying accounts in spreadsheets, prone to errors and inconsistencies
- **Compliance risk**: Incorrect classification leads to misstated financial statements
- **Audit findings**: Unexplained or undocumented classification decisions result in audit qualifications
- **Delayed close**: Period-end close is extended as teams manually validate FSV assignments
- **Restatement risk**: Errors discovered after publication require costly financial restatements

---

## 2. Product Vision

> **Enable SAP S/4HANA customers to achieve IFRS 18 compliance with confidence by providing an AI agent that classifies G/L accounts, builds compliant FSVs, and maintains them continuously -- with full auditability and human oversight.**

### Value Proposition

| For | Who | Our product | That | Unlike |
|-----|-----|-------------|------|--------|
| Finance teams and controllers | Need to restructure their income statement for IFRS 18 | Is an AI agent embedded in Joule | Classifies accounts with confidence scores, builds the FSV, explains its reasoning, and keeps it current | Manual spreadsheet-based approaches that are slow, error-prone, inconsistent, and lack audit trails |

---

## 3. Users & Personas

### 3.1 Primary Personas

#### Persona 1: Group Controller -- "Sarah"

| Attribute | Detail |
|-----------|--------|
| **Role** | Group Controller / Head of Financial Reporting |
| **Company** | Multinational with 50+ entities reporting under IFRS |
| **Goals** | Ensure all entities adopt IFRS 18 consistently and on time; minimize audit risk |
| **Pain Points** | Cannot personally review 50,000+ account classifications across all entities; depends on local teams with varying IFRS expertise; current process is manual and undocumented |
| **Success Looks Like** | Group-wide IFRS 18 FSV deployed by Q4 2026; consistent classifications across entities; clean audit in 2027 |

#### Persona 2: Local Controller -- "Marcus"

| Attribute | Detail |
|-----------|--------|
| **Role** | Entity-level Financial Controller |
| **Company** | Single legal entity within a multinational group |
| **Goals** | Correctly classify the entity's G/L accounts; meet group deadlines; understand the reasoning behind each classification |
| **Pain Points** | Unfamiliar with IFRS 18 specifics; has 800 P&L accounts to classify; afraid of making errors that will be caught by auditors |
| **Success Looks Like** | All accounts classified with clear reasoning; confident in audit defense; minimal time spent on reclassification |

#### Persona 3: External Auditor -- "Priya"

| Attribute | Detail |
|-----------|--------|
| **Role** | Senior Audit Manager at a Big 4 firm |
| **Company** | N/A (external) |
| **Goals** | Verify that IFRS 18 classifications are correct, consistent, and well-documented |
| **Pain Points** | Clients often lack documentation for classification decisions; difficult to assess AI-driven decisions without transparency |
| **Success Looks Like** | Complete audit trail for every classification; clear reasoning citing IFRS 18 paragraphs; ability to independently verify |

### 3.2 Secondary Personas

| Persona | Role | Key Need |
|---------|------|----------|
| **SAP Basis / IT Admin** | Configures SAP system, manages transports | Easy deployment; no disruption to existing FSV during transition |
| **CFO / Finance Director** | Executive sponsor | Confidence that compliance is on track; visibility into progress; cost justification |
| **Accounting Policy Manager** | Defines entity/group accounting policies | Agent understands and applies the company's specific policies, not just generic IFRS 18 rules |

---

## 4. Jobs To Be Done (JTBD)

### 4.1 Core Jobs

| # | Job | Context | Desired Outcome |
|---|-----|---------|-----------------|
| J1 | **Classify my G/L accounts under IFRS 18** | First-time adoption; 500-5,000 P&L accounts need classification | Every account assigned to an IFRS 18 category with documented reasoning |
| J2 | **Build an IFRS 18 compliant FSV** | Current FSV follows IAS 1 structure; new FSV needed with prescribed categories and subtotals | A working FSV in S/4HANA that produces a compliant income statement |
| J3 | **Keep my FSV current as accounts change** | New G/L accounts are created throughout the year; existing accounts may change | Every new or changed account is automatically classified and assigned to the FSV |
| J4 | **Restate comparative periods** | 2027 financial statements must include 2026 comparatives under IFRS 18 | Prior-year income statement available under the new FSV structure |
| J5 | **Defend my classifications to auditors** | Auditors will question classification decisions, especially borderline cases | Complete audit trail with reasoning, IFRS 18 references, and approval chain |
| J6 | **Ensure consistency across my group** | Multinational with many entities; same account types should be classified the same way | Group-wide classification consistency with documented exceptions |
| J7 | **Handle the hard cases** | FX accounts, associate profits, hybrid instruments don't fit neatly into one category | Intelligent detection of accounts that need splitting or special treatment, with clear guidance |

### 4.2 Related Jobs (Not Core, But Important)

| # | Job | Outcome |
|---|-----|---------|
| J8 | Define and reconcile MPMs under IFRS 18 | MPM definitions and reconciliations ready for note disclosures |
| J9 | Assess the gap between current and target state | Clear understanding of what changes are needed before starting |
| J10 | Train my finance team on IFRS 18 changes | Team understands the new classification rules and how to use the agent |

---

## 5. User Stories

### 5.1 Initial Setup & Classification

| ID | As a... | I want to... | So that... | Priority |
|----|---------|-------------|-----------|----------|
| US-01 | Group Controller | Upload my accounting policy document and have the agent extract classification rules | The agent applies our specific policies, not just generic IFRS 18 defaults | Must Have |
| US-02 | Local Controller | See all my P&L G/L accounts with their proposed IFRS 18 classifications | I can review and approve them before they take effect | Must Have |
| US-03 | Local Controller | Understand why the agent classified an account a certain way | I can evaluate the reasoning and defend it to auditors | Must Have |
| US-04 | Local Controller | See a confidence score for each classification | I know which ones need my closest attention | Must Have |
| US-05 | Group Controller | Set confidence thresholds that determine auto-approval vs. manual review | I can balance efficiency with control based on my risk appetite | Must Have |
| US-06 | Local Controller | Override the agent's classification with my own and provide a reason | My domain knowledge is captured when the agent is wrong | Must Have |
| US-07 | Group Controller | View classification progress across all entities in a dashboard | I can track adoption and identify lagging entities | Should Have |

### 5.2 FSV Building & Validation

| ID | As a... | I want to... | So that... | Priority |
|----|---------|-------------|-----------|----------|
| US-08 | Local Controller | Have the agent generate an IFRS 18 FSV based on approved classifications | I don't have to manually build the FSV node structure in SAP | Must Have |
| US-09 | Local Controller | Validate that every P&L account is assigned to exactly one FSV node | I know there are no gaps or duplicates before going live | Must Have |
| US-10 | Local Controller | See a comparison between my current IAS 1 FSV and the proposed IFRS 18 FSV | I understand exactly what is changing and can explain it to stakeholders | Should Have |
| US-11 | Group Controller | Define a standard FSV template that all entities must follow | Consistency is enforced at the group level while allowing local variations where needed | Should Have |
| US-12 | Local Controller | Run a trial income statement using the new FSV before activating it | I can verify the output looks correct before it's used for real reporting | Must Have |

### 5.3 Ongoing Maintenance

| ID | As a... | I want to... | So that... | Priority |
|----|---------|-------------|-----------|----------|
| US-13 | Local Controller | Have new G/L accounts automatically classified when they are created | No account goes unclassified and causes issues at period-end | Must Have |
| US-14 | Local Controller | Be notified when the agent classifies a new account with low confidence | I can review it promptly before the next reporting cycle | Must Have |
| US-15 | Group Controller | Run a periodic consistency check across all entities | I catch classification drift or inconsistencies early | Should Have |
| US-16 | Accounting Policy Mgr | Update classification rules when our accounting policy changes | The agent reflects our latest policies without reclassifying everything manually | Should Have |

### 5.4 Audit & Compliance

| ID | As a... | I want to... | So that... | Priority |
|----|---------|-------------|-----------|----------|
| US-17 | External Auditor | Access a read-only view of all classifications with their reasoning and approval history | I can efficiently audit IFRS 18 compliance without requesting ad-hoc reports | Must Have |
| US-18 | External Auditor | See which classifications were made by AI vs. overridden by humans | I can assess the reliability of the AI and the appropriateness of human overrides | Must Have |
| US-19 | Local Controller | Export classification decisions and reasoning in a standard audit format | I can provide documentation to auditors in their preferred format | Must Have |
| US-20 | Group Controller | Demonstrate that the agent's logic aligns with IFRS 18 requirements | I have evidence for audit committees and regulators that the AI is compliant | Should Have |

### 5.5 Edge Cases & Special Handling

| ID | As a... | I want to... | So that... | Priority |
|----|---------|-------------|-----------|----------|
| US-21 | Local Controller | Have the agent flag FX accounts that may need splitting across categories | I don't miss accounts where FX gains/losses relate to different underlying items | Must Have |
| US-22 | Local Controller | Have the agent distinguish between integral and non-integral associates | Associate profits are correctly split between Operating and Investing | Must Have |
| US-23 | Group Controller | Configure entity type (e.g., bank, insurer, investment entity) so classification rules adapt | Entities with specified main business activities get correct treatment | Must Have |
| US-24 | Local Controller | Handle accounts that don't fit the standard rules gracefully | I can manually classify edge cases and document the reasoning | Must Have |

---

## 6. Success Metrics

### 6.1 Adoption Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Entity adoption rate** | 80% of IFRS-reporting S/4HANA entities use the agent for IFRS 18 adoption within 12 months of launch | Telemetry: unique entity count using the agent |
| **Accounts classified** | 90% of P&L accounts classified via the agent (vs. manually) | Agent database: classified / total accounts |
| **Time to first FSV** | Median < 5 business days from initial setup to validated IFRS 18 FSV | Agent analytics: setup date -> FSV validation date |

### 6.2 Quality Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Classification accuracy** | >= 90% of auto-approved classifications confirmed correct by auditors | Post-audit survey / audit finding rate |
| **Override rate** | < 15% of proposals overridden by human reviewers | Agent database: overrides / total proposals |
| **Audit finding rate** | < 2% of classifications result in audit findings related to IFRS 18 classification | Customer audit feedback / post-audit survey |
| **Split detection recall** | >= 85% of accounts requiring splits are correctly flagged by the agent | Benchmark against expert-labeled test set |

### 6.3 Efficiency Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Time saved vs. manual** | >= 60% reduction in effort for initial FSV creation | Customer survey: estimated manual effort vs. actual effort with agent |
| **New account classification time** | < 1 business day from account creation to classification proposal | Agent analytics: account creation event -> classification timestamp |
| **Review throughput** | Reviewer processes >= 50 accounts/hour (vs. ~10/hour manually) | Agent analytics: review session duration / accounts reviewed |

### 6.4 Business Outcome Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| **On-time compliance** | 95% of adopting entities have validated IFRS 18 FSV by Q4 2026 | Agent analytics: FSV validation status |
| **Close cycle impact** | No increase in close cycle duration due to IFRS 18 adoption | Customer survey: close cycle before vs. after |
| **Restatement incidents** | Zero IFRS 18-related restatements in first adoption year | Customer feedback |

---

## 7. IFRS 18 Requirements (What the Standard Demands)

This section summarizes the IFRS 18 requirements that the product must address. These are the **regulatory inputs** that drive every product feature.

### 7.1 Income Statement Structure

IFRS 18 prescribes five mandatory categories for the income statement:

```
+-------------------------------------------------------------+
|                    INCOME STATEMENT                          |
|                                                              |
|  OPERATING                                                   |
|  +-- Revenue                                                 |
|  +-- Cost of Sales                                           |
|  +-- Selling & Distribution                                  |
|  +-- General & Administrative                                |
|  +-- Research & Development                                  |
|  +-- Other Operating Income/Expense                          |
|  +-- FX on operating items                                   |
|  +-- Share of profit - integral associates                   |
|  ============================================                |
|  OPERATING PROFIT  <-- New mandatory subtotal                |
|  ============================================                |
|                                                              |
|  INVESTING                                                   |
|  +-- Interest income (non-financing)                         |
|  +-- Dividend income                                         |
|  +-- Fair value changes on investments                       |
|  +-- Gains/losses on disposal of investments                 |
|  +-- Share of profit - non-integral associates               |
|  +-- FX on investing items                                   |
|  ============================================                |
|  PROFIT BEFORE FINANCING AND INCOME TAX  <-- New mandatory   |
|  ============================================                |
|                                                              |
|  FINANCING                                                   |
|  +-- Interest expense on borrowings                          |
|  +-- Interest on lease liabilities                           |
|  +-- Other financing costs                                   |
|  +-- FX on financing items                                   |
|  ============================================                |
|  PROFIT BEFORE TAX                                           |
|  ============================================                |
|                                                              |
|  INCOME TAX                                                  |
|  +-- Current tax                                             |
|  +-- Deferred tax                                            |
|  ============================================                |
|  PROFIT FROM CONTINUING OPERATIONS                           |
|  ============================================                |
|                                                              |
|  DISCONTINUED OPERATIONS                                     |
|  +-- Profit/loss from discontinued operations (net of tax)   |
|  ============================================                |
|  PROFIT FOR THE PERIOD                                       |
+-------------------------------------------------------------+
```

### 7.2 Classification Rules

| Rule | Description | Product Implication |
|------|-------------|---------------------|
| **Residual = Operating** | Everything is Operating unless specifically classified elsewhere | Default behavior must be Operating; only explicit rules move accounts to Investing/Financing |
| **Investing** | Income/expense from assets that generate returns *individually and largely independently* of other resources | Agent must evaluate whether the asset generates independent returns |
| **Financing** | Income/expense from liabilities arising from transactions that involve *only* raising finance | Agent must determine if the transaction's sole purpose is raising finance |
| **FX follows underlying** | FX gains/losses classified with the category of the underlying item | Agent must analyze posting patterns to determine the underlying item's category |
| **Associates: integral vs. non-integral** | Share of profit from integral associates -> Operating; non-integral -> Investing | Agent must apply entity policy to determine integral/non-integral status |
| **Entity-specific** | Banks, insurers, investment entities have modified rules where investing/financing income may be Operating | Agent must adapt classification logic based on entity type |

### 7.3 Disclosure Requirements

| Requirement | Description | Product Implication |
|-------------|-------------|---------------------|
| **MPMs** | Non-GAAP measures must be defined, disclosed in notes, and reconciled to IFRS subtotals | Agent should support MPM tagging and reconciliation |
| **Aggregation/disaggregation** | Line items must be aggregated or disaggregated based on materiality and nature | Agent should consider materiality when proposing FSV detail level |
| **Comparative periods** | Prior year must be restated under IFRS 18 | Agent must support retrospective application of classifications to prior-period data |

### 7.4 Transition Requirements

| Requirement | Description | Product Implication |
|-------------|-------------|---------------------|
| **Effective date** | 1 January 2027 (early adoption permitted) | Product must be available mid-2026 to allow adoption preparation |
| **Retrospective application** | Apply IFRS 18 as if it had always been applied | Prior-year comparatives must use the new structure; agent must support dual-FSV |
| **First-time disclosure** | Additional transition disclosures may be required | Agent should support documentation of transition decisions |

---

## 8. AI Agent Use Cases

This section describes what the AI agent does from the user's perspective -- the key workflows it supports, who interacts with it, and what outcomes it delivers.

### Use Case Prioritization

Not all 10 use cases carry equal weight. The table below assigns a **MoSCoW priority** based on three criteria:

1. **Regulatory necessity** -- Does IFRS 18 explicitly require this capability?
2. **User dependency** -- Can users reasonably work around the absence of this feature?
3. **Value density** -- How much effort does it save relative to implementation cost?

| # | Use Case | Priority | Rationale |
|---|----------|----------|-----------|
| UC-2 | Classify All Accounts | **Must Have** | Core value -- without classification, nothing else works |
| UC-3 | Review & Approve | **Must Have** | Human oversight is non-negotiable for auditable financial decisions |
| UC-4 | Build the FSV | **Must Have** | The end-goal artifact -- a usable FSV in S/4HANA |
| UC-5 | Validate & Test | **Must Have** | Deploying an unchecked FSV is too risky; validation prevents misstated reports |
| UC-1 | Upload & Learn Company Policy | **Should Have** | Significantly improves accuracy, but the agent can start with generic IFRS 18 rules if needed |
| UC-7 | Detect Accounts That Need Splitting | **Should Have** | Critical for FX-heavy entities, but controllers can flag splits manually |
| UC-10 | Generate Audit Package | **Should Have** | Auditors will demand documentation, but Excel exports from the review screen can bridge the gap initially |
| UC-6 | Classify New Accounts | **Could Have** | Valuable for ongoing maintenance, but new accounts are infrequent; controllers can run a manual reclassification periodically |
| UC-8 | Restate Prior Year | **Could Have** | Mandatory for compliance, but the mapping is straightforward once current-year classifications exist; can be done with a simple balance remapping tool |
| UC-9 | Check Consistency Across Entities | **Could Have** | Important for groups, but only relevant for multi-entity deployments; single-entity customers don't need it |

#### Minimum Viable Scope

The **four Must-Haves** (UC-2 -> UC-3 -> UC-4 -> UC-5) form a complete end-to-end workflow:

```
Classify accounts -> Human review -> Build FSV -> Validate
```

This is sufficient for a single entity to achieve IFRS 18 compliance. Everything else accelerates, improves, or scales that core flow.

#### Recommended Build Order

| Wave | Use Cases | What it Delivers | Cumulative Value |
|------|-----------|-------------------|-----------------|
| **Wave 1** (MVP) | UC-2, UC-3, UC-4, UC-5 | End-to-end: classify -> review -> build -> validate | Entity can produce IFRS 18 compliant FSV |
| **Wave 2** (Enhance) | UC-1, UC-7, UC-10 | Policy-aware classification + split detection + audit export | Higher accuracy, audit-ready |
| **Wave 3** (Operate) | UC-6, UC-8 | Auto-classify new accounts + prior-year restatement | Ongoing maintenance + comparative reporting |
| **Wave 4** (Scale) | UC-9 | Cross-entity consistency checks | Group-wide rollout |

### Overview

| # | Use Case | Who Uses It | What the Agent Does | Priority |
|---|----------|-------------|---------------------|----------|
| UC-1 | Upload & Learn Company Policy | Group Controller | Reads the company's accounting policy and learns entity-specific rules | Should Have |
| UC-2 | Classify All Accounts | Local Controller | Assigns every P&L account to an IFRS 18 category with a confidence score and explanation | **Must Have** |
| UC-3 | Review & Approve | Local Controller | Presents uncertain classifications for human review; provides advice during review | **Must Have** |
| UC-4 | Build the FSV | Local Controller | Assembles approved classifications into an exportable IFRS 18 FSV structure | **Must Have** |
| UC-5 | Validate & Test | Local Controller | Checks the FSV for errors and produces a trial income statement | **Must Have** |
| UC-6 | Classify New Accounts | Automatic | Classifies newly created G/L accounts in real-time, without waiting for a batch run | Could Have |
| UC-7 | Detect Accounts That Need Splitting | Local Controller | Flags accounts that mix categories (e.g., FX from both operations and financing) | Should Have |
| UC-8 | Restate Prior Year | Local Controller | Maps last year's numbers into the new IFRS 18 structure for comparatives | Could Have |
| UC-9 | Check Consistency Across Entities | Group Controller | Finds where different entities classified the same account differently | Could Have |
| UC-10 | Generate Audit Package | Local Controller / Auditor | Exports a complete audit trail of every classification decision | Should Have |

### Joule Agent Interaction Model

The agent operates through **natural language conversation** inside the Joule side panel. Users don't navigate screens or fill forms -- they talk to Joule, and Joule responds with actions, cards, and questions.

#### Interaction Principles

| Principle | Description |
|-----------|-------------|
| **Conversational first** | Every use case starts with a user saying something in natural language -- no menu navigation |
| **Cards, not screens** | Joule presents results as interactive cards (tables, progress bars, approval buttons) embedded in the chat |
| **Agent asks, user decides** | When the agent is uncertain, it asks the user rather than guessing -- this builds trust and creates an audit trail |
| **Progressive disclosure** | Joule shows summaries first; the user can drill into details on demand |
| **Persistent context** | The agent remembers the entity, the current FSV project, and previous decisions within the session |

#### End-to-End Conversation Example (MVP Flow)

This example shows how a Local Controller (Marcus) uses Joule to go from zero to a validated IFRS 18 FSV. It covers the four Must-Have use cases (UC-2 -> UC-3 -> UC-4 -> UC-5) in a single session.

> **Marcus:** Classify my P&L accounts for IFRS 18.
>
> **Joule:** I found **847 P&L accounts** in company code 1000. Starting classification now...
>
> *(progress card appears: 0% -> 25% -> 50% -> 75% -> 100%)*
>
> **Joule:** Done. Here's the summary:
>
> | Category | Accounts | Auto-Approved | Needs Review |
> |----------|:--------:|:-------------:|:------------:|
> | Operating | 712 | 698 | 14 |
> | Investing | 58 | 51 | 7 |
> | Financing | 42 | 39 | 3 |
> | Income Tax | 35 | 35 | 0 |
> | **Total** | **847** | **823 (97%)** | **24 (3%)** |
>
> 24 accounts need your review. Want to start reviewing now?
>
> **Marcus:** Yes, show me the review queue.
>
> **Joule:** Here's the first account needing review:
>
> > **Account 680000 -- FX Gains/Losses (Unrealized)**
> > - Proposed: **Needs splitting** (confidence: 38%)
> > - Reason: This account contains FX from both trade receivables (Operating) and foreign currency borrowings (Financing). IFRS 18 B31 requires FX to follow the category of the underlying item.
> > - Recommendation: Split into 680010 (Operating FX) and 680020 (Financing FX)
> >
> > `[Accept Split]` `[Classify as Operating]` `[Classify as Financing]` `[Skip for Now]`
>
> **Marcus:** Accept the split.
>
> **Joule:** Noted. I'll create 680010 (Operating FX) and 680020 (Financing FX) in the FSV.
>
> Next account:
>
> > **Account 695000 -- Share of Profit from JV Alpha**
> > - Proposed: **Operating** (confidence: 72%)
> > - Reason: JV Alpha contributes 25% of your consolidated revenue. Under your accounting policy, associates contributing >20% of revenue are classified as integral (IFRS 18 B28). Integral associates -> Operating.
> > - Note: If JV Alpha is not integral to your business, this should be Investing.
> >
> > `[Approve as Operating]` `[Override -> Investing]` `[Escalate to Group Controller]`
>
> **Marcus:** Approve as Operating.
>
> **Joule:** Approved. *(21 accounts remaining in queue)*
>
> *(... Marcus continues through remaining accounts ...)*
>
> **Joule:** All 24 accounts reviewed. Classification complete:
> - 823 auto-approved
> - 22 approved by you
> - 1 override (you changed 660500 from Investing -> Operating with reason: "Treasury deposits are integral to our cash management")
> - 1 split accepted (680000 -> 680010 + 680020)
>
> Ready to build the FSV?
>
> **Marcus:** Yes, build it.
>
> **Joule:** Building FSV "IFRS18_CC1000"...
>
> *(FSV tree card appears)*
> ```
> IFRS18_CC1000
> +-- Operating
> |   +-- Revenue (24 accounts)
> |   +-- Cost of Sales (87 accounts)
> |   +-- Selling & Distribution (63 accounts)
> |   +-- General & Administrative (156 accounts)
> |   +-- R&D (41 accounts)
> |   +-- Other Operating (341 accounts)
> |   +-- === OPERATING PROFIT ===
> +-- Investing (58 accounts)
> |   +-- === PROFIT BEFORE FINANCING & TAX ===
> +-- Financing (43 accounts)
> +-- Income Tax (35 accounts)
> +-- PROFIT FOR THE PERIOD
> ```
>
> Want me to validate it before exporting?
>
> **Marcus:** Yes, validate.
>
> **Joule:** Running 6 validation checks...
>
> | Check | Result |
> |-------|--------|
> | Every P&L account assigned | PASS 848/848 (including new split account) |
> | No duplicate assignments | PASS |
> | Both mandatory subtotals present | PASS Operating Profit + Profit Before Financing & Tax |
> | No accounts pending review | PASS All resolved |
> | All flagged splits resolved | PASS 1/1 completed |
> | Balances reconcile | PASS Net income matches within EUR 0.01 |
>
> All checks passed. Here's a trial income statement using current-year balances:
>
> | Line | Amount (EUR M) |
> |------|:-----------:|
> | Operating Profit | 142.3 |
> | + Investing Income | 18.7 |
> | = Profit Before Financing & Tax | 161.0 |
> | - Financing Costs | (23.4) |
> | = Profit Before Tax | 137.6 |
> | - Income Tax | (34.4) |
> | = **Profit for the Period** | **103.2** |
>
> This matches your current total P&L. Ready to export the FSV?
>
> **Marcus:** Export it.
>
> **Joule:** FSV "IFRS18_CC1000" exported. You can download it as JSON (for import into S/4HANA) or Excel (for review and documentation).
>
> Summary of this session:
> - 848 accounts classified (including 1 split)
> - 1 human override documented
> - FSV validated and exported
> - Full audit trail saved -- you can export it anytime by asking me for the audit package.
>
> *Note: To activate this FSV in S/4HANA, import the JSON file using the Manage Financial Statement Versions app.*

---

### UC-1: Upload & Learn Company Policy

**Priority:** Should Have

**Who:** Group Controller

**What happens:**
1. The controller uploads the company's accounting policy document (PDF or Word)
2. The agent reads the document and extracts classification rules -- e.g., "Associates contributing >20% of revenue are integral" or "We are a manufacturing entity, not a bank"
3. The agent shows the extracted rules in plain language, each linked to the relevant IFRS 18 paragraph
4. The controller reviews, edits, and confirms the rules
5. These rules now guide all future account classifications for this entity

**Why it matters:** Without this, the agent would only apply generic IFRS 18 defaults. Every company has specific policies (which associates are integral? what's the entity type?) that change classification outcomes. This step makes the agent understand *your* company.

**Joule Conversation:**

> **Sarah:** I want to set up our accounting policy for IFRS 18 classification. *(drags and drops PDF into chat)*
>
> **Joule:** I've read your 47-page Group Accounting Policy. Here are the **8 classification rules** I extracted that affect IFRS 18:
>
> | # | Rule | Source (Page) | IFRS 18 Reference |
> |---|------|:------------:|-------------------|
> | 1 | Entity type: Manufacturing (not bank/insurer/investment entity) | p.3 | Para 51-52 |
> | 2 | Associates contributing >20% of consolidated revenue are integral | p.28 | Para B28 |
> | 3 | Treasury deposits are part of cash management, not independent investments | p.31 | Para 53(a) |
> | 4 | Lease interest is always Financing | p.34 | Para 50(b) |
> | 5 | FX on trade receivables/payables is Operating | p.36 | Para B31 |
> | 6 | FX on borrowings is Financing | p.36 | Para B33 |
> | 7 | Dividend income from strategic holdings is Investing | p.29 | Para 53(a) |
> | 8 | Restructuring costs are Operating | p.22 | Para 47 (residual) |
>
> Do these look correct? You can edit, add, or remove any rule.
>
> **Sarah:** Rule 3 -- we changed that policy last quarter. Treasury deposits over EUR 5M should now be classified as Investing. Update that.
>
> **Joule:** Updated Rule 3: "Treasury deposits over EUR 5M are classified as Investing; deposits <= EUR 5M remain Operating (cash management)." Shall I activate these rules?
>
> **Sarah:** Yes, activate.
>
> **Joule:** 8 rules activated. These will be applied to all future classifications for your group. Individual entities can request exceptions.

**Key requirements:**
- Extracted rules displayed in plain language, not code
- Each rule linked to its IFRS 18 paragraph reference
- Controller can edit, add, or delete rules before activating
- Rules persist and can be updated when policies change

---

### UC-2: Classify All Accounts

**Priority:** Must Have

**Who:** Local Controller

**What happens:**
1. The controller triggers a classification run for their entity
2. The agent reads all P&L G/L accounts from the system
3. For each account, the agent determines the IFRS 18 category (Operating, Investing, Financing, Income Tax, or Discontinued Operations) using three approaches in sequence:
   - **Rule match** -- Does a company policy rule directly apply? (highest confidence)
   - **Pattern match** -- Does the account name/description match a known pattern? (medium confidence)
   - **AI reasoning** -- For ambiguous cases, the agent reasons about the account using IFRS 18 principles (variable confidence)
4. Each classification comes with:
   - The assigned **category**
   - A **confidence score** (0-100%)
   - A **plain-language explanation** of why
   - A reference to the **IFRS 18 paragraph** that supports the decision
5. High-confidence classifications are auto-approved; low-confidence ones go to the review queue (UC-3)

**Why it matters:** This is the core value -- turning weeks of manual spreadsheet work into minutes of automated classification with explanations.

**Example output:**

| Account | Description | Category | Confidence | Why |
|---------|-------------|----------|:----------:|-----|
| 400000 | Product revenue | Operating | 99% | Revenue from main business -> always Operating |
| 660100 | Interest on deposits | Investing | 94% | Returns from independently held assets; we're a manufacturer, not a bank |
| 680000 | FX gains/losses | Needs review | 45% | Mixed FX from both trade receivables and borrowings -- may need splitting |
| 695000 | Share of JV profit | Operating | 72% | JV Alpha contributes 25% of revenue -- likely integral per our policy; needs confirmation |

**Joule Conversation:** See the [End-to-End Conversation Example](#end-to-end-conversation-example-mvp-flow) above -- UC-2 is the first step in that flow.

**Key requirements:**
- Classify 1,000+ accounts in under 5 minutes
- Every classification includes a confidence score and explanation
- Configurable threshold for auto-approval vs. manual review
- Full audit trail with timestamps

---

### UC-3: Review & Approve

**Priority:** Must Have

**Who:** Local Controller (reviews), Group Controller (for escalations)

**What happens:**
1. The controller opens the review queue -- a list of accounts the agent is uncertain about, sorted by confidence (lowest first)
2. For each account, the controller sees:
   - The agent's proposed classification and reasoning
   - How similar accounts were classified (in this entity and across the group)
   - The relevant IFRS 18 paragraph
3. The controller can:
   - **Approve** the agent's proposal
   - **Override** it with a different classification (must provide a reason)
   - **Escalate** it to the Group Controller for a decision
4. If the controller overrides, the agent presents a counter-argument -- e.g., "Note: IFRS 18 Para 53 suggests this should be Investing because the asset generates returns independently." The controller can still proceed with the override.
5. Every decision is logged with who decided, when, and why

**Why it matters:** The agent is not a black box. Every uncertain decision gets human judgment. Overrides are documented for auditors. The counter-argument feature prevents accidental misclassification.

**Joule Conversation (Override with Counter-Argument):**

> **Marcus:** I want to override account 660100 -- classify it as Operating, not Investing.
>
> **Joule:** Before I apply that override, I want to flag something:
>
> IFRS 18 Para 53(a) states that income from assets generating returns *individually and largely independently* of other resources should be classified as **Investing**. Account 660100 (Interest on bank deposits) earns returns independently of your manufacturing operations.
>
> Are you sure you want to classify this as Operating?
>
> `[Yes, Override -> Operating]` `[Keep as Investing]`
>
> **Marcus:** Yes, override. Reason: These deposits are part of our daily cash management and are not held as independent investments.
>
> **Joule:** Override applied. Account 660100 -> **Operating**. Your reason has been recorded in the audit trail.

**Key requirements:**
- Review queue sorted by confidence (most uncertain first)
- Similar-account lookup shows how peers classified the same type
- Override requires a documented reason
- Agent presents counter-arguments when overridden
- Escalation path to Group Controller
- Complete audit trail of every approve/override/escalate action

---

### UC-4: Build the FSV

**Priority:** Must Have

**Who:** Local Controller

**What happens:**
1. Once all accounts are classified (approved or auto-approved), the controller asks the agent to generate the FSV
2. The agent builds the full FSV tree:
   - **Five top-level categories**: Operating, Investing, Financing, Income Tax, Discontinued Operations
   - **Subcategories** within each (e.g., Revenue, Cost of Sales, Selling & Distribution under Operating)
   - **Two mandatory subtotals**: Operating Profit and Profit Before Financing & Income Tax
   - Every account placed under the correct node
3. The controller previews the FSV tree before it goes live
4. On confirmation, the FSV is available for export (JSON, Excel) or download; the prototype does not write directly to S/4HANA

**Why it matters:** Building an FSV manually in SAP is tedious and error-prone. The agent assembles the entire structure automatically from the approved classifications, ensuring nothing is missing.

**Joule Conversation:** See the [End-to-End Conversation Example](#end-to-end-conversation-example-mvp-flow) above -- UC-4 is the "build it" step.

**Key requirements:**
- All five IFRS 18 categories present
- Both mandatory subtotals included
- Every classified account assigned to exactly one node
- Visual preview before export
- Export in JSON and Excel formats for manual import into S/4HANA (direct write-back is a future capability)

---

### UC-5: Validate & Test

**Priority:** Must Have

**Who:** Local Controller

**What happens:**
1. Before the FSV goes live, the agent runs validation checks:
   - Every P&L account is assigned (no gaps)
   - No account is assigned twice (no duplicates)
   - Both mandatory subtotals exist
   - No accounts still pending review
   - All flagged splits have been resolved
   - Numbers balance correctly
2. The agent then generates a **trial income statement** using real (or test) account balances under the new IFRS 18 structure
3. The controller reviews the trial statement to confirm the output looks right before going live

**Why it matters:** Catching errors before the FSV goes into production avoids misstated reports and audit findings. The trial income statement lets the controller see the actual impact.

**Joule Conversation:** See the [End-to-End Conversation Example](#end-to-end-conversation-example-mvp-flow) above -- UC-5 is the "validate" step with the 6-check card.

**Key requirements:**
- Automated validation with clear pass/fail results
- Errors block deployment; warnings allow with acknowledgment
- Trial income statement with both mandatory subtotals computing correctly
- Side-by-side view: current vs. proposed income statement

---

### UC-6: Classify New Accounts

**Priority:** Could Have

**Who:** Automatic (triggered by system event)

**What happens:**
1. Someone creates a new G/L account in S/4HANA
2. The agent is automatically notified
3. The agent classifies the new account using the same logic as UC-2
4. If confidence is high -> the account is automatically added to the FSV
5. If confidence is low -> the controller receives a notification and the account enters the review queue (UC-3)

**Why it matters:** New accounts are created throughout the year. Without this, an unclassified account could slip through and cause issues at period-end close. The agent ensures every account is classified immediately.

**Joule Conversation (Proactive Notification):**

> **Joule:** *(notification appears in Marcus's Joule panel)*
>
> A new G/L account was just created:
>
> > **Account 662000 -- Gains on disposal of equipment**
> > - Classified as: **Operating** (confidence: 91%)
> > - Reason: Gains from disposal of assets used in operations are Operating under IFRS 18 Para 47 (residual category). This is not an investment asset generating independent returns.
> > - Action taken: Auto-added to FSV under Operating -> Other Operating Income
>
> No action needed -- just keeping you informed.
>
> **Marcus:** What if it was a building held as investment property?
>
> **Joule:** Good question. If the disposed asset was investment property (held to earn rentals or capital appreciation independently), the gain should be **Investing** per Para 53(a). But account 662000's description says "equipment" -- that's operational. If you have investment property disposals, they should use a separate account classified as Investing.

**Key requirements:**
- Classification triggered automatically on account creation
- High-confidence accounts added to FSV without manual intervention
- Low-confidence accounts flagged with notification to controller
- Audit trail records every event-driven classification

---

### UC-7: Detect Accounts That Need Splitting

**Priority:** Should Have

**Who:** Local Controller

**What happens:**
1. During classification (UC-2), the agent identifies accounts that likely contain transactions belonging to *multiple* IFRS 18 categories
2. Common examples:
   - **FX gains/losses** -- a single account may contain FX from trade receivables (Operating) *and* from borrowings (Financing)
   - **Associate profits** -- one account may aggregate profits from integral associates (Operating) and non-integral ones (Investing)
3. The agent flags these accounts and recommends how to split them -- e.g., "Create account 680010 for Operating FX and 680020 for Financing FX"
4. The controller reviews and accepts, modifies, or dismisses the recommendation

**Why it matters:** IFRS 18 requires FX and other items to follow the category of their underlying item. If one account mixes categories, the income statement will be wrong. This is one of the hardest parts of IFRS 18 -- the agent makes it manageable.

**Joule Conversation:** See the split handling in the [End-to-End Conversation Example](#end-to-end-conversation-example-mvp-flow) (Account 680000 FX split).

**Key requirements:**
- Automatic detection of mixed-category accounts
- Clear split recommendation with reasoning
- Controller can accept, modify, or dismiss
- Accepted splits update the FSV structure

---

### UC-8: Restate Prior Year

**Priority:** Could Have

**Who:** Local Controller

**What happens:**
1. IFRS 18 requires that the 2027 financial statements include 2026 comparatives presented under the new structure
2. The agent takes last year's account balances and maps them into the new IFRS 18 FSV -- applying the same classifications used for the current year
3. The controller sees a side-by-side comparison: the original 2026 income statement (IAS 1 structure) next to the restated 2026 income statement (IFRS 18 structure)
4. Totals must reconcile -- the overall profit doesn't change, only how it's categorized

**Why it matters:** Comparative restatement is a mandatory IFRS 18 requirement. Without it, the 2027 financial statements are incomplete. Doing this manually for hundreds of accounts is slow and risky.

**Joule Conversation:**

> **Marcus:** Restate last year's income statement under the new IFRS 18 FSV.
>
> **Joule:** Applying 2027 classifications to 2026 balances for company code 1000...
>
> Here's the side-by-side comparison:
>
> | Line Item | 2026 (IAS 1) | 2026 (Restated IFRS 18) | Movement |
> |-----------|:-----------:|:----------------------:|:--------:|
> | Operating Profit | -- | 128.4 | *new subtotal* |
> | Investing Income | -- | 16.2 | *reclassified from "Other income"* |
> | Profit Before Financing & Tax | -- | 144.6 | *new subtotal* |
> | Financing Costs | (21.1) | (21.1) | no change |
> | Profit Before Tax | 123.5 | 123.5 | PASS reconciled |
> | Income Tax | (30.9) | (30.9) | no change |
> | **Profit for the Period** | **92.6** | **92.6** | PASS reconciled |
>
> Total profit is unchanged -- only the presentation has changed. 3 accounts moved from "Other income" to the Investing category.
>
> `[Accept Restatement]` `[Show Account-Level Detail]`

**Key requirements:**
- Prior-year balances mapped using current-year classifications
- Restated totals reconcile to original totals
- Side-by-side comparison view (old structure vs. new)
- Mapping decisions in the audit trail

---

### UC-9: Check Consistency Across Entities

**Priority:** Could Have

**Who:** Group Controller

**What happens:**
1. In a multinational group, different entities may have classified the same type of account differently
2. The agent compares classifications across all entities and flags inconsistencies -- e.g., "Account 660000 (Interest income) is Investing in Germany but Operating in the US"
3. The agent distinguishes between **genuine errors** and **valid exceptions** -- e.g., a bank entity correctly classifying interest income as Operating because banking is its main business
4. The Group Controller can review each inconsistency and resolve it: correct the error, accept it as a valid exception, or push a correction to the entity

**Why it matters:** Auditors expect consistent classification across a group. Without a cross-entity check, inconsistencies go undetected until audit time -- when they're expensive to fix.

**Joule Conversation:**

> **Sarah:** Check IFRS 18 classification consistency across all our entities.
>
> **Joule:** Comparing classifications across **52 entities** in the group...
>
> Found **7 inconsistencies** (3 likely errors, 4 valid exceptions):
>
> | # | Account Type | Inconsistency | Likely Cause | Severity |
> |---|-------------|---------------|--------------|:--------:|
> | 1 | 660000 Interest income | Investing in 48 entities, **Operating in US entity** | Possible error -- US entity is manufacturing, not a bank | HIGH |
> | 2 | 695000 JV Alpha profit | Operating in 50 entities, **Investing in 2 entities** | Possible error -- JV Alpha is integral per group policy | HIGH |
> | 3 | 680000 FX gains/losses | Split in 30 entities, **not split in 22 entities** | 22 entities may have mixed FX in one account | MEDIUM |
> | 4 | 660000 Interest income | Operating in **Bank subsidiary** | Valid -- banking is its main business (Para 51) | OK |
> | 5-7 | *(3 more valid exceptions)* | | | OK |
>
> `[Review Error #1]` `[Review Error #2]` `[Push Correction to All]` `[Export Report]`
>
> **Sarah:** Push correction for #1 -- US entity should be Investing. Accept #4 as valid exception.
>
> **Joule:** Correction pushed to US entity for account 660000 -> Investing. Exception for Bank subsidiary documented. 5 items remaining.

**Key requirements:**
- Compare classifications across all entities in the group
- Distinguish genuine errors from valid exceptions (e.g., entity type differences)
- Group Controller can resolve, accept, or push corrections from one dashboard
- Inconsistencies prioritized by severity

---

### UC-10: Generate Audit Package

**Priority:** Should Have

**Who:** Local Controller (generates), External Auditor (consumes)

**What happens:**
1. The controller (or auditor with read-only access) requests an audit export
2. The agent generates a comprehensive package containing:
   - **Summary**: How many accounts, breakdown by category, confidence distribution
   - **Full classification register**: Every account with its category, confidence, reasoning, IFRS 18 reference, who approved it, and when
   - **Override register**: Every case where a human changed the agent's proposal, with the original proposal and the reason for override
   - **Split register**: Accounts that were split, with before/after
   - **Validation results**: All checks passed/failed
   - **Change log**: Every classification change since the initial run
3. Export available in Excel (multi-tab workbook) and PDF

**Why it matters:** Auditors need to see *every* decision, *who* made it, and *why*. This is especially critical in the first year of IFRS 18 adoption. The audit package makes the agent's work fully transparent and auditable.

**Joule Conversation:**

> **Marcus:** Generate the audit package for our IFRS 18 classifications.
>
> **Joule:** Generating audit package for company code 1000 (FSV: IFRS18_CC1000)...
>
> **IFRS 18 Classification Audit Package**
> | Section | Contents |
> |---------|----------|
> | 1. Summary | 848 accounts, 4 categories, 97% auto-approved, 3% manually reviewed |
> | 2. Classification Register | All 848 accounts with category, confidence, reasoning, IFRS 18 ref, approver, timestamp |
> | 3. Override Register | 1 override: 660500 (Investing -> Operating), reason: "integral to cash management" |
> | 4. Split Register | 1 split: 680000 -> 680010 (Operating FX) + 680020 (Financing FX) |
> | 5. Validation Results | 6/6 checks passed |
> | 6. Change Log | 3 changes since initial classification |
>
> `[Download Excel]` `[Download PDF]` `[Grant Read-Only Access to Auditor]`
>
> **Marcus:** Grant read-only access to our auditor, Priya.
>
> **Joule:** Done. Priya (priya.sharma@big4audit.com) now has read-only access to the IFRS 18 classification project for company code 1000. She can view all classifications, reasoning, and audit trail but cannot modify anything.

**Key requirements:**
- Every classification traceable: AI proposal -> human decision -> final assignment
- Export in Excel and PDF formats
- Auditor has read-only access (cannot modify classifications)
- Package generated on-demand, always reflects current state

---

### Delivery Phases (Aligned with Prioritization)

| Phase | Use Cases | Priority | What's Delivered | Timeline |
|-------|-----------|----------|-----------------|----------|
| **Wave 1 -- MVP** | UC-2, UC-3, UC-4, UC-5 | Must Have | Classify -> Review -> Build FSV -> Validate | 4 weeks |
| **Wave 2 -- Enhance** | UC-1, UC-7, UC-10 | Should Have | Policy upload + Split detection + Audit export | 3 weeks |
| **Wave 3 -- Operate** | UC-6, UC-8 | Could Have | Auto-classify new accounts + Prior-year restatement | 3 weeks |
| **Wave 4 -- Scale** | UC-9 | Could Have | Cross-entity consistency checks | 2 weeks |

---

## 9. Solution Architecture

A **content-based agent** approach -- no custom code. The entire solution is assembled from SAP's standard AI agent framework, declarative configurations, and pre-built connectors. Domain expertise lives in **content** (prompts, rules, knowledge bases, and card templates), not in application code. The target system is **SAP S/4HANA Cloud Public Edition**.

### 9.1 What Is a Content-Based Agent?

Instead of writing custom Node.js or Java services, the IFRS 18 agent is built by configuring standard SAP platform components:

| Traditional (Code-Based) | Content-Based (No-Code) |
|--------------------------|------------------------|
| Custom CAP services with hand-coded classification logic | Classification logic defined in **prompt templates** + **rule tables** |
| Programmatic API calls to S/4HANA | **Pre-built S/4HANA connectors** configured via SAP Build |
| Custom UI components | **Declarative card templates** (JSON) rendered by Joule |
| Coded workflow orchestration | **SAP Build Process Automation** visual workflows |
| Developer-maintained, version-controlled code | Business-user-maintainable content; updated without redeployment |

**Key principle:** The agent's intelligence comes from three content layers -- not from code:

1. **Knowledge content** -- IFRS 18 classification rules, FSV templates, accounting patterns (stored as structured data)
2. **Prompt content** -- LLM instructions that encode IFRS 18 reasoning (stored as prompt templates in SAP AI Core)
3. **Workflow content** -- Review, approval, and escalation flows (visual workflows in SAP Build Process Automation)

### 9.2 How It Works (Big Picture)

```
  +----------------------------------+
  |     USER INTERFACE               |
  |     [SAP Joule Side Panel]       |
  |                                  |
  |  Controller types:               |
  |  "Classify my P&L accounts"      |
  |  Joule responds with cards,      |
  |  tables, and action buttons      |
  +----------------+-----------------+
                   |
                   v
  +----------------------------------+
  |     CONTENT-BASED AGENT          |
  |     [SAP BTP -- No Custom Code]  |
  |                                  |
  |  +----------------------------+  |
  |  | Joule Skill Definition     |  |
  |  | [Declarative skill.json]   |  |
  |  | Intent patterns, entity    |  |
  |  | extraction, card mappings  |  |
  |  +-------------+--------------+  |
  |                |                 |
  |  +----------------------------+  |
  |  | Agent Orchestrator         |  |
  |  | [SAP AI Core Agent]        |  |
  |  | Routes to tools based on   |  |
  |  | intent; manages context    |  |
  |  +-------------+--------------+  |
  |                |                 |
  |    +-----------+-----------+     |
  |    |           |           |     |
  |    v           v           v     |
  |  +--------+ +--------+ +------+ |
  |  |IFRS 18 | |FSV     | |Audit | |
  |  |Rule &  | |Template| |Trail | |
  |  |Pattern | |Library | |Store | |
  |  |Tables  | |(JSON)  | |      | |
  |  +--------+ +--------+ +------+ |
  |  [Content] [Content]  [Content]  |
  |                                  |
  |  +----------------------------+  |
  |  | AI Reasoning (Prompts)     |  |
  |  | [SAP AI Core: GPT-4o /     |  |
  |  |  Gemini via Gen AI Hub]    |  |
  |  | Prompt templates encode    |  |
  |  | IFRS 18 classification     |  |
  |  | logic -- no code needed    |  |
  |  +----------------------------+  |
  |                                  |
  |  +----------------------------+  |
  |  | Workflow Automation         |  |
  |  | [SAP Build Process Auto]   |  |
  |  | Review/approve/escalate    |  |
  |  | flows -- visual designer   |  |
  |  +----------------------------+  |
  |                                  |
  |  +----------------------------+  |
  |  | Pre-Built Connectors       |  |
  |  | [SAP Build / Integration   |  |
  |  |  Suite / Graph]            |  |
  |  | G/L accounts, FSV, events  |  |
  |  | -- configured, not coded   |  |
  |  +----------------------------+  |
  +----------------+-----------------+
                   |
                   v
  +----------------------------------+
  |     SOURCE SYSTEM                |
  |     [SAP S/4HANA]                |
  |                                  |
  |  - G/L Account Master           |
  |    [API_GLACCOUNT_SRV]           |
  |  - FSV Configuration             |
  |    [API_FINANCIALSTATEMENT-      |
  |     VERSION]                     |
  |  - Financial Data / Balances     |
  |    [API_FINANCIAL_DATA_SRV]      |
  |  - Business Events               |
  |    [SAP Event Mesh]              |
  +----------------------------------+
```

**In one sentence:** The user talks to Joule --> a content-based agent (configured, not coded) classifies accounts using rule tables and LLM prompts, orchestrates review via visual workflows, and produces an exportable IFRS 18 FSV structure. The prototype reads G/L account data from S/4HANA but does not write back; the FSV is exported for manual import or future automated deployment.

### 9.3 The Three Content Layers

#### Layer 1: Knowledge Content (Rules & Patterns)

All classification logic is stored as **editable content tables** -- not hard-coded:

| Content Artifact | Format | What It Contains | Who Maintains It |
|-----------------|--------|-----------------|-----------------|
| **IFRS 18 Rule Table** | JSON / spreadsheet | Default classification rules mapped to IFRS 18 paragraphs (e.g., "Interest expense on borrowings -> Financing, Para 50(b)") | Product team; updated when IASB issues guidance |
| **Pattern Library** | JSON / spreadsheet | Account name/description patterns mapped to categories (e.g., "Revenue*" -> Operating, "Interest income*" -> Investing) | Product team + customer extension |
| **Company Policy Rules** | Structured data (extracted from uploaded policy docs) | Entity-specific overrides (e.g., "Treasury deposits > EUR 5M -> Investing") | Group Controller via Joule conversation (UC-1) |
| **FSV Templates** | JSON tree structure | Standard IFRS 18 FSV hierarchy with node definitions and subtotal positions | Product team; customizable per entity |
| **Entity Type Profiles** | JSON | Modified rules for banks, insurers, investment entities (e.g., "Interest income -> Operating for banking entities") | Product team |

**How rules are evaluated (priority order):**

```
  ACCOUNT IN
      |
      v
  +----------------------------+   Match    +------------------+
  | LAYER 1a: COMPANY RULES    |---------->| HIGH CONFIDENCE  |
  | [Company Policy Table]     | (95-99%)  | Auto-approved    |
  | Customer-specific rules    |           +------------------+
  | from uploaded policy doc   |
  +------------+---------------+
               | No match
               v
  +----------------------------+   Match    +------------------+
  | LAYER 1b: PATTERN LIBRARY  |---------->| GOOD CONFIDENCE  |
  | [Pattern Table]            | (80-95%)  | Auto-approved    |
  | Standard IFRS 18 account   |           +------------------+
  | name/type patterns         |
  +------------+---------------+
               | No match
               v
  +----------------------------+   Result   +------------------+
  | LAYER 2: LLM REASONING     |---------->| VARIABLE         |
  | [Prompt Templates in       | (40-85%)  | >= 85%: approved |
  |  SAP AI Core]              |           | < 85%: human     |
  | Reasons using IFRS 18      |           |   review queue   |
  | principles + entity context |           +------------------+
  +----------------------------+
```

**Why this matters:** ~97% of accounts are handled by the rule and pattern tables (instant, deterministic, no LLM cost). Only ~3% need AI reasoning, and those go to human review if confidence is low. Rules can be updated by editing a table -- no code deployment needed.

#### Layer 2: Prompt Content (AI Reasoning)

When rules and patterns don't match, the agent calls SAP AI Core with **pre-configured prompt templates**:

| Prompt Template | Purpose | Inputs | Output |
|----------------|---------|--------|--------|
| `classify-account` | Classify a single ambiguous account | Account metadata, entity type, company rules, IFRS 18 context | Category, confidence score, reasoning, IFRS 18 reference |
| `detect-split` | Determine if an account needs splitting | Account metadata, posting pattern summary | Split recommendation with category assignments |
| `extract-policy-rules` | Parse uploaded accounting policy | Policy document text | Structured list of classification rules |
| `generate-explanation` | Create audit-friendly reasoning | Classification decision + context | Plain-language explanation citing IFRS 18 paragraphs |
| `counter-argument` | Challenge a user's override | Original classification, user's override, IFRS 18 rules | Counter-argument with relevant paragraph references |

Each prompt template is a **versioned content artifact** stored in SAP AI Core. Updating a prompt (e.g., to incorporate new IASB guidance) requires editing the template text -- not changing application code.

#### Layer 3: Workflow Content (Review & Approval)

Human review, approval, and escalation are defined as **visual workflows** in SAP Build Process Automation:

```
  +-------------------+
  | Classification     |
  | Complete           |
  +--------+----------+
           |
           v
  +-------------------+     +-----------------------+
  | Confidence >= 85%? |---->| AUTO-APPROVE          |
  | [Decision Rule]    | Yes | Log to audit trail    |
  +--------+----------+     +-----------------------+
           | No
           v
  +-------------------+     +-----------------------+
  | Route to Review    |---->| REVIEW TASK           |
  | Queue              |     | [SAP Build Inbox]     |
  | [Workflow Step]    |     | Controller sees card  |
  +-------------------+     | with proposal +       |
                            | reasoning             |
                            +--------+--------------+
                                     |
                      +--------------+--------------+
                      |              |              |
                      v              v              v
               +-----------+  +-----------+  +-----------+
               | APPROVE   |  | OVERRIDE  |  | ESCALATE  |
               | Log +     |  | Require   |  | Route to  |
               | close     |  | reason +  |  | Group     |
               |           |  | counter-  |  | Controller|
               |           |  | argument  |  |           |
               +-----------+  +-----------+  +-----------+
```

**No code is written for this workflow.** It is assembled in SAP Build's visual designer with drag-and-drop steps, decision rules, and notification templates.

### 9.4 What Talks to What

```
  +-------------+          +------------------+          +--------------+
  |   JOULE     |  chat    |   CONTENT-BASED  |  Pre-    |  S/4HANA     |
  |   [SAP Joule|<-------->|   AGENT (BTP)    |  built   |  [SAP S/4    |
  |    Side     |  cards   |                  |  connec- |   HANA Cloud |
  |    Panel]   |  actions |  Configured via: |  tors    |   Pub. Ed.] |
  +-------------+          |  - skill.json    |<-------->+--------------+
                           |  - rule tables   |
  User sees:               |  - prompt        |          Agent reads:
  - Chat messages          |    templates     |          - G/L accounts
  - Summary cards          |  - workflow      |          - Posting data
  - Review queue           |    definitions   |          - Trial balance
  - FSV tree view          |  - card          |          - Existing FSV
  - Action buttons         |    templates     |
                           |                  |          Agent outputs:
                           | Agent stores:    |          (export / download)
                           | - Classifications|          - FSV structure (JSON)
                           | - Audit trail    |          - Classification map
                           | - Company rules  |
                           | - Review queue   |
                           +------------------+
```

### 9.5 Key Technology Choices

| What | SAP Component | Why | No-Code Benefit |
|------|--------------|-----|-----------------|
| **User interface** | SAP Joule (AI assistant side panel) | Already in S/4HANA -- no new app to deploy or learn | Declarative skill.json defines intents, entities, and card mappings |
| **Agent orchestrator** | SAP AI Core Agent Framework | Routes user intent to the right tool/prompt; manages multi-turn context | Configured via agent definition files, not custom code |
| **Classification logic** | Rule tables + pattern libraries (JSON/CSV) | Deterministic rules handle ~97% of accounts; editable without deployment | Business users can update rules; changes take effect immediately |
| **AI reasoning** | SAP AI Core (Generative AI Hub) -- GPT-4o / Gemini | Enterprise-grade LLM for ambiguous accounts; data stays in SAP | Prompt templates are versioned content; updated without code changes |
| **Review workflows** | SAP Build Process Automation | Approve/override/escalate flows with built-in inbox and notifications | Visual workflow designer; business analysts can modify approval logic |
| **S/4HANA connectors** | SAP Integration Suite + SAP Build / SAP Graph | Standard read-only connectors for G/L accounts and financial data; FSV output is exported, not written back in the prototype | Pre-built actions; configured with destination + credentials, not coded |
| **Real-time events** | SAP Event Mesh | Subscribes to G/L account creation events for auto-classification (UC-6) | Event subscription configured declaratively |
| **Data storage** | SAP HANA Cloud | Stores classifications, audit trail, rules, FSV projects | Standard persistence; no custom data model code |
| **UI cards** | Joule Adaptive Cards (JSON templates) | Progress cards, review cards, FSV tree cards, validation result cards | Declarative JSON templates with data binding -- no frontend code |
| **Authentication** | SAP Cloud Identity Services (IAS) + XSUAA | SSO, MFA, role-based access: Controller / Group Controller / Auditor (read-only) | Standard BTP security configuration |

### 9.6 Why No-Code Matters for This Product

| Advantage | How It Applies |
|-----------|---------------|
| **Faster time to market** | No development sprints for classification logic; configure rules and prompts in days, not weeks |
| **Business-user maintainability** | When IASB issues new guidance or a customer changes policy, update a rule table or prompt -- no developer needed |
| **Lower total cost of ownership** | No custom code to maintain, test, or debug across S/4HANA versions |
| **Easier customer extension** | Customers add their own classification rules and policy overrides through Joule conversations (UC-1), not code changes |
| **Audit transparency** | Rules are readable content (not buried in code); auditors can inspect the classification logic directly |
| **Scalable across entities** | Same content package deployed to all entities; entity-specific differences handled by company policy rules, not code branches |

### 9.7 Content Package Structure

The entire agent is delivered as a **content package** -- a set of configuration artifacts that can be deployed, versioned, and updated independently:

```
  ifrs18-agent-content/
  |
  +-- skill/
  |   +-- skill.json              # Joule skill definition (intents, entities)
  |   +-- cards/
  |       +-- classification-progress.json
  |       +-- review-queue.json
  |       +-- fsv-tree.json
  |       +-- validation-results.json
  |       +-- trial-income-statement.json
  |
  +-- knowledge/
  |   +-- ifrs18-rules.json       # Default IFRS 18 classification rules
  |   +-- pattern-library.json    # Account name/description patterns
  |   +-- entity-type-profiles.json  # Modified rules for banks, insurers
  |   +-- fsv-templates/
  |       +-- standard-ifrs18.json   # Default FSV hierarchy template
  |       +-- banking-ifrs18.json    # FSV template for banking entities
  |
  +-- prompts/
  |   +-- classify-account.txt    # LLM prompt for account classification
  |   +-- detect-split.txt        # LLM prompt for split detection
  |   +-- extract-policy.txt      # LLM prompt for policy document parsing
  |   +-- generate-explanation.txt # LLM prompt for audit reasoning
  |   +-- counter-argument.txt    # LLM prompt for override challenges
  |
  +-- workflows/
  |   +-- review-approval.bpmn    # Visual workflow: review -> approve/override/escalate
  |   +-- new-account-triage.bpmn # Visual workflow: auto-classify new accounts
  |   +-- consistency-check.bpmn  # Visual workflow: cross-entity comparison
  |
  +-- connectors/
      +-- s4hana-gl-accounts.json # Pre-built connector config for G/L Account API
      +-- s4hana-fsv.json         # Pre-built connector config for FSV API (read-only; export only in prototype)
      +-- s4hana-balances.json    # Pre-built connector config for financial data
      +-- event-mesh-subscription.json  # Event subscription for new accounts
```

**Updating the agent = updating content files.** No code compilation, no testing frameworks, no CI/CD pipelines for application code. Content changes go through review and versioning, then deploy immediately.

### 9.8 Data Privacy -- One Critical Rule

```
  +--------------------------------------------------------------+
  |                                                              |
  |  WHAT GOES TO SAP AI CORE (LLM):  WHAT STAYS IN S/4HANA:   |
  |                                                              |
  |  - Account number (e.g. 680000)   - All financial amounts   |
  |  - Account description            - Balances                |
  |  - Account type/group             - Transaction details     |
  |  - Entity type                    - Customer/vendor data    |
  |  - Company policy rules           - Any personal data       |
  |                                                              |
  |  RULE: Financial amounts NEVER leave S/4HANA.               |
  |  The AI only sees account metadata needed to classify.       |
  |                                                              |
  +--------------------------------------------------------------+
```

---

## 10. Scope Definition

### 10.1 In Scope (MVP)

| Area | What's Included |
|------|----------------|
| **Account Classification** | AI-driven classification of P&L G/L accounts into IFRS 18 categories with confidence scores and reasoning |
| **FSV Generation** | Automated creation of IFRS 18 compliant FSV hierarchy, exported as JSON/Excel for import into S/4HANA (no direct write-back in prototype) |
| **Human Review Workflow** | Approval/override/escalation workflow for classification proposals |
| **Audit Trail** | Complete logging of every AI proposal, human decision, and final assignment |
| **New Account Maintenance** | Automatic classification of newly created G/L accounts |
| **Accounting Policy Input** | Upload and parsing of entity accounting policy documents to derive classification rules |
| **Validation** | FSV completeness checks (no unassigned accounts, correct subtotals) |
| **Split Detection** | Flagging of FX accounts and associate accounts that may require splitting |
| **Entity Type Handling** | Adapted classification rules for banks, insurers, and investment entities |
| **Comparative Support** | Dual-FSV capability to support IAS 1 and IFRS 18 in parallel |

### 10.2 In Scope (Post-MVP)

| Area | What's Included |
|------|----------------|
| **MPM Management** | Full MPM definition, tagging, and reconciliation |
| **Group Rollout Dashboard** | Cross-entity progress tracking and consistency monitoring |
| **Multi-language Support** | Classification of accounts with non-English descriptions |
| **SAC Integration** | Pre-built SAP Analytics Cloud dashboards for IFRS 18 income statements |
| **Group Reporting Integration** | Alignment with SAP Group Reporting / consolidation FSVs |

### 10.3 Out of Scope

| Area | Reason |
|------|--------|
| **Balance Sheet restructuring** | IFRS 18 primarily affects the income statement; balance sheet changes are minimal |
| **Cash Flow Statement** | IFRS 18 does include cash flow changes, but these are lower-priority and can follow later |
| **Non-SAP ERP systems** | MVP targets SAP S/4HANA Cloud Public Edition only |
| **IFRS 18 training content** | Agent provides reasoning and references but is not a training platform |
| **Statutory/local GAAP conversion** | Focuses on IFRS reporting only |

---

## 11. Risks & Mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|:----------:|:------:|------------|
| R1 | **Classification accuracy insufficient** -- AI makes too many errors, eroding user trust | Medium | High | Multi-stage pipeline combining rules + AI; confidence-based routing ensures low-confidence items get human review; continuous accuracy benchmarking |
| R2 | **Adoption resistance** -- Finance teams don't trust AI for accounting decisions | Medium | High | Human-in-the-loop design; every proposal requires approval; transparent reasoning with IFRS 18 references; gradual rollout starting with pilot entities |
| R3 | **Regulatory interpretation differs** -- IASB guidance evolves or auditors interpret differently | Medium | Medium | Agent rules are configurable; accounting policy document drives entity-specific behavior; prompt and rule updates can be deployed without code changes |
| R4 | **Data quality issues** -- G/L account descriptions are vague, inconsistent, or in multiple languages | High | Medium | Similarity matching handles description variations; multi-language support in post-MVP; agent flags low-clarity accounts for manual review |
| R5 | **Timeline pressure** -- Product not ready before customers need to start preparation | Medium | High | MVP scoped tightly; Phase 1 (classification + FSV generation) prioritized; early access program with pilot customers starting Q2 2026 |
| R6 | **Integration complexity** -- S/4HANA API limitations or version differences | Medium | Medium | Use standard OData APIs available in S/4HANA Cloud Public Edition; validate against each quarterly release; leverage SAP-managed upgrade cycle |
| R7 | **Audit rejection of AI-driven decisions** -- Auditors refuse to accept AI-proposed classifications | Low | High | Complete audit trail; reasoning cites IFRS 18 paragraphs; human approval required for every classification; auditor access to full decision history |

---

## 12. Open Questions

| # | Question | Impact on Product | Status |
|---|----------|-------------------|--------|
| Q1 | Will IASB issue additional application guidance before the effective date? | May change classification rules; product must be updateable | Open -- monitoring IASB publications |
| Q2 | How do customers want to handle the transition period (dual FSV vs. switch-over)? | Affects whether we need full parallel reporting or just a migration tool | Open -- needs customer research |
| Q3 | What is the acceptable false auto-approval rate? | Determines confidence threshold defaults | Open -- needs validation with pilot customers and auditors |
| Q4 | Should the agent handle Chart of Accounts modifications (creating new accounts for splits)? | Significantly expands scope if yes | Open -- candidate for post-MVP |
| Q5 | How should the agent handle entities that have already partially reclassified manually? | Need to support partial adoption / import of existing decisions | Open -- needs design |
| Q6 | Which S/4HANA Cloud Public Edition quarterly release is the minimum baseline? | Affects API availability and integration approach | Open -- target 2602 release or later |

---

## 13. Competitive Landscape

| Approach | Description | Limitations |
|----------|-------------|-------------|
| **Manual / Spreadsheet** | Finance teams classify accounts in Excel, manually build FSV | Slow, error-prone, no audit trail, no consistency enforcement, doesn't scale |
| **Big 4 Advisory** | Consulting engagement to design IFRS 18 FSV | Expensive ($200K-$1M+), one-time effort, no ongoing maintenance, not embedded in SAP |
| **Bolt-on Disclosure Tools** | Tools like CoreFiling, Workiva for disclosure management | Focus on output formatting, not account classification; don't build the FSV |
| **SAP Standard (No AI)** | Manually configure FSV in S/4HANA Cloud using Manage Financial Statement Versions app | Full control but entirely manual; no intelligence, no confidence scoring, no audit trail beyond change logs |
| **Our Solution** | AI agent embedded in Joule, integrated with S/4HANA | Intelligent classification + automation + auditability + ongoing maintenance; integrated into existing workflow |

### Differentiation Summary

Our key differentiators:
1. **Embedded in the workflow** -- Runs inside Joule / S/4HANA, not a separate tool
2. **AI + rules hybrid** -- Combines deterministic IFRS 18 rules with LLM reasoning for edge cases
3. **Confidence-based human oversight** -- Not fully automated, not fully manual -- right balance of speed and control
4. **Continuous maintenance** -- Not a one-time project; agent keeps the FSV current as accounts change
5. **Audit-ready from day one** -- Every decision documented with reasoning, references, and approval chain

---

## 14. Timeline & Milestones

| Milestone | Target Date | Description |
|-----------|------------|-------------|
| **Customer Discovery** | Q1 2026 | Interview 10+ IFRS-reporting customers on IFRS 18 readiness and pain points |
| **Early Access (Alpha)** | Q2 2026 | Classification engine + basic FSV generation with 3 pilot customers on S/4HANA Cloud Public Edition |
| **MVP Release** | Q3 2026 | Full MVP scope (Section 10.1) available to all S/4HANA Cloud Public Edition customers |
| **Post-MVP Features** | H1 2027 | MPM management, group dashboard, SAC integration |
| **First Audit Cycle** | Q1-Q2 2027 | Support customers through first audit under IFRS 18 |
| **Continuous Improvement** | Ongoing | Accuracy improvements based on audit feedback; IASB guidance updates |

---

## Appendix A: IFRS 18 Key Terminology

| Term | Definition |
|------|-----------|
| **FSV (Financial Statement Version)** | An SAP configuration object that defines the hierarchy of line items in a financial statement and maps G/L accounts to those line items |
| **Operating** | The residual/default IFRS 18 category -- includes all income and expenses from the entity's main business activities |
| **Investing** | Income and expenses from assets that generate returns individually and largely independently of other resources held by the entity |
| **Financing** | Income and expenses from liabilities arising from transactions that involve only the raising of finance |
| **Operating Profit** | New mandatory subtotal = total of all items in the Operating category |
| **Profit Before Financing and Income Tax** | New mandatory subtotal = Operating + Investing |
| **MPM (Management-Defined Performance Measure)** | A subtotal of income and expenses not specified by IFRS; must be disclosed in notes with reconciliation to the nearest IFRS subtotal |
| **Integral associate** | An associate whose activities are integral to the entity's main business activities -- classified as Operating |
| **Non-integral associate** | An associate that generates returns independently -- classified as Investing |
| **Specified main business activities** | Entities (banks, insurers, investment entities) whose main business involves providing finance, investing, or insurance -- these get modified classification rules |

## Appendix B: Example Classification Decisions

These examples illustrate the type of judgment the AI agent must make:

| G/L Account | Description | Classification | Reasoning |
|-------------|-------------|---------------|-----------|
| 400000 | Revenue from product sales | **Operating** | Primary business activity revenue -> Operating by default |
| 500000 | Cost of goods sold | **Operating** | Directly related to revenue generation -> Operating |
| 611000 | Marketing expenses | **Operating** | Selling & distribution activity -> Operating |
| 660000 | Interest income on bank deposits | **Investing** | Returns from assets held independently; entity is a manufacturer, not a bank -> Investing |
| 670000 | Dividend income from equity investments | **Investing** | Returns from independently held investments -> Investing |
| 680000 | FX gains/losses -- mixed | **Needs splitting** | Contains FX from trade receivables (Operating) and borrowings (Financing); must be split per IFRS 18 B31-B33 |
| 690000 | Interest expense on bank loans | **Financing** | Arises from raising finance -> Financing |
| 691000 | Interest on lease liabilities | **Financing** | Lease liability interest -> Financing per IFRS 18 |
| 695000 | Share of profit -- JV Alpha | **Depends on policy** | If JV Alpha is integral to business -> Operating; if non-integral -> Investing; entity policy determines this |
| 710000 | Current income tax expense | **Income Tax** | Tax on profits -> Income Tax category |
| 660000 (at a bank) | Interest income on customer loans | **Operating** | Entity has specified main business activities (banking); lending is the main business -> Operating, not Investing |

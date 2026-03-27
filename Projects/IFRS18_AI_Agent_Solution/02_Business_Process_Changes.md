# Proposal 1: Business Process Changes

## Overview

IFRS 18 does not just change the format of the income statement — it requires changes to **how accounts are created, classified, maintained, and validated** throughout their lifecycle. This document proposes changes to five key business processes.

---

## 1. G/L Account Creation Process

### Current State
When a new G/L account is created, the requestor fills in master data (description, account group, etc.) and the account is activated. FSV assignment, if done at all, happens separately — often weeks later — by a different person without full context. Many new accounts sit in the FSV "Not Assigned" bucket until someone notices.

### Proposed Process

```
Step 1: Requestor creates G/L account
        ├─ Account description (standardized naming convention)
        ├─ Account group
        ├─ P&L statement type (Revenue / Expense)
        └─ Functional area

Step 2: AI Agent automatically analyzes the new account
        ├─ Reads description, account group, functional area
        ├─ Matches against accounting policy classification rules
        ├─ Compares with similar existing accounts
        ├─ Proposes IFRS 18 category + FSV node
        └─ Assigns confidence score

Step 3: Approval workflow (confidence-based routing)
        ├─ High confidence (≥ 90%): Auto-assigned; included in next review batch
        ├─ Medium confidence (70-89%): Routed to Local Controller for approval
        └─ Low confidence (< 70%): Escalated to Group Accounting for decision

Step 4: Account is activated with IFRS 18 classification embedded
        ├─ FSV assignment is completed BEFORE the first posting
        ├─ IFRS 18 category and subcategory are stored on the account
        └─ Audit trail records the classification rationale
```

**Key Benefit**: No G/L account goes unclassified. The FSV is always complete.

### What Changes for Whom

| Role | Change |
|------|--------|
| Account Requestor | Must follow standardized naming convention; selects functional area |
| Local Controller | Receives AI-proposed classification for review; approves or overrides |
| Group Accounting | Only involved for edge cases (low confidence items) |
| IT | Maintains the AI agent and approval workflow configuration |

---

## 2. Accounting Policy Change Process

### Current State
When the accounting policy changes (new revenue recognition approach, change in FX treatment, reclassification of an associate), the FSV impact is assessed manually — if at all. Updates are often delayed until the next reporting cycle, creating a window where the FSV does not match the policy.

### Proposed Process

```
Step 1: Updated accounting policy document is uploaded to the AI Agent

Step 2: AI Agent compares new policy against the previous version
        ├─ Identifies changed rules that affect IFRS 18 classification
        ├─ Lists all G/L accounts affected by the changes
        └─ Quantifies the materiality of the impact (balance-weighted)

Step 3: AI Agent generates a reclassification proposal
        ├─ For each affected account: current classification → proposed new classification
        ├─ Confidence scores for each proposed change
        ├─ Impact analysis: how the changes affect Operating Profit and other subtotals
        └─ Draft journal entries for any needed reclassifications

Step 4: Group Accounting reviews and approves changes
        ├─ Reviews each reclassification in context
        ├─ Approves, modifies, or rejects each item
        └─ Documents rationale for the audit trail

Step 5: Approved changes are deployed to FSV
        ├─ FSV node assignments updated
        ├─ G/L master data IFRS 18 fields updated
        └─ Deployment logged in audit trail
```

**Key Benefit**: Policy changes are immediately reflected in the FSV with full traceability. No gap between policy and reporting structure.

---

## 3. Period-End Close Process

### Current State
During period-end close, the reporting team manually verifies that FSV assignments are complete. Unassigned accounts are discovered late, leading to last-minute corrections. Reclassification entries for IFRS 18 alignment are prepared ad hoc.

### Proposed Process

```
PRE-CLOSE (5 business days before close)
────────────────────────────────────────
AI Agent runs a comprehensive FSV validation:

☑ Are all P&L accounts assigned to an FSV node?
  → If not: list unassigned accounts with proposed assignments

☑ Are any accounts classified differently than their posting pattern suggests?
  → If yes: flag for review (e.g., account classified as Operating but
    receiving financing-related postings)

☑ Are FX accounts properly split or reclassified?
  → If not: generate reclassification entry proposals

☑ Are associate/JV profit accounts properly disaggregated?
  → If not: generate disaggregation entry proposals

☑ Do all IFRS 18 subtotals calculate correctly?
  → Validate: Operating Profit, Profit Before Financing & Tax, etc.

☑ Are there material balances in accounts flagged for review
   that have not yet been resolved?
  → If yes: escalate to Group Accounting

OUTPUT: Pre-Close FSV Health Report
  ├─ FSV completeness score (target: 100%)
  ├─ List of required reclassification entries
  ├─ List of open review items
  └─ Confirmation that all subtotals are mathematically correct

CLOSE DAY
────────
All accounts are pre-validated. Reclassification entries are pre-prepared.
FSV is confirmed complete before financial statements are generated.
No surprises. No last-minute manual fixes.
```

**Key Benefit**: Clean, validated FSV before reports are generated. Shorter close cycle. Fewer audit findings.

---

## 4. Consolidation Process

### Current State
Each subsidiary may classify accounts differently. During consolidation, mismatches are discovered and manually resolved. Intercompany eliminations may not respect IFRS 18 category boundaries.

### Proposed Process

```
ONGOING MONITORING
──────────────────
AI Agent continuously monitors classification consistency across all entities:

• Compares how each entity classifies similar accounts
  (e.g., Entity A classifies account 660100 as "Investing"
   but Entity B classifies a similar account as "Financing")

• Flags inconsistencies with severity levels:
  ├─ Critical: Same account number, different categories → consolidation error
  ├─ Warning: Similar account descriptions, different categories → review needed
  └─ Info: Different account numbers, same category → no action needed

• Produces Cross-Entity Consistency Report (monthly)

PRE-CONSOLIDATION CHECK
───────────────────────
Before consolidation runs:

☑ All entities have 100% FSV assignment
☑ No cross-entity classification inconsistencies (Critical level)
☑ Intercompany elimination accounts are classified consistently
  on both sides of each IC relationship
☑ Group-level reclassifications (if any) are prepared
```

**Key Benefit**: Consistent classification across the group from day one. No consolidation surprises.

---

## 5. New Entity Onboarding

### Current State
When a new entity is onboarded (acquisition, new subsidiary), its chart of accounts must be mapped to the group FSV. This is a manual, time-consuming process that often delays the entity's inclusion in group reporting.

### Proposed Process

```
Step 1: New entity's chart of accounts is loaded into the AI Agent
        ├─ Account numbers, descriptions, account groups
        ├─ Local functional area or cost center assignments
        └─ Any existing local FSV or report structure

Step 2: AI Agent maps local accounts to group IFRS 18 FSV
        ├─ Matches based on description similarity
        ├─ Cross-references with group accounting policy
        ├─ Applies IFRS 18 classification logic
        └─ Produces confidence-scored mapping proposal

Step 3: Group Accounting reviews entity-specific items
        ├─ Local accounts that don't match any group pattern
        ├─ Industry-specific accounts (for diversified groups)
        └─ Accounts with low classification confidence

Step 4: Mapping is approved and deployed
        ├─ Local accounts assigned to group FSV nodes
        ├─ IFRS 18 master data fields populated
        └─ Entity is ready for group reporting
```

**Key Benefit**: New entities can be onboarded to IFRS 18-compliant reporting in days instead of weeks.

---

## 6. Organizational Responsibility Matrix (RACI)

| Activity | Group Accounting | Local Controller | AI Agent | IT / Basis | External Reporting | Internal Audit |
|----------|:---:|:---:|:---:|:---:|:---:|:---:|
| Define IFRS 18 classification policy | **R/A** | C | I | I | C | I |
| Upload accounting policy to AI Agent | **R** | I | A | S | I | I |
| Create new G/L account | I | **R** | S | S | I | I |
| Classify new account (initial proposal) | I | I | **R** | I | I | I |
| Approve high-confidence classifications | A | **R** | S | I | I | I |
| Resolve low-confidence / edge cases | **R/A** | C | S | I | C | I |
| Design FSV structure | **R/A** | C | S | C | C | I |
| Deploy FSV to SAP system | A | I | S | **R** | I | I |
| Run daily maintenance scans | I | I | **R** | S | I | I |
| Review maintenance exceptions | A | **R** | S | I | I | I |
| Validate FSV at period-end | A | **R** | S | I | C | I |
| Audit classification consistency | C | C | S | I | I | **R/A** |
| Onboard new entity | **R/A** | C | S | S | I | I |

*R = Responsible, A = Accountable, C = Consulted, I = Informed, S = Supports*
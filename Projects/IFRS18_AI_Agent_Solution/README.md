# IFRS 18 Compliance — Joule AI Agent for FSV Creation & Maintenance

## Overview

This proposal outlines an AI Agent built on **SAP Joule** to help SAP customers comply with **IFRS 18** (*Presentation and Disclosure in Financial Statements*, effective 1 January 2027). The agent assists with the creation and ongoing maintenance of **Financial Statement Versions (FSVs)** in SAP S/4HANA.

## Documents

| # | Document | Description |
|---|----------|-------------|
| 1 | [IFRS 18 Requirements & Business Impact](01_IFRS18_Requirements_and_Impact.md) | What IFRS 18 changes, who is affected, and why it matters |
| 2 | [Business Process Changes](02_Business_Process_Changes.md) | How accounting workflows, account creation, period-end, and consolidation processes must change |
| 3 | [G/L Account & Master Data Restructuring](03_GL_Account_Restructuring.md) | How to reclassify and reorganize G/L accounts for IFRS 18 categories |
| 4 | [Reporting Structure — FSV Design](04_Reporting_Structure_FSV.md) | Target FSV hierarchy for the IFRS 18 income statement |
| 5 | [Joule AI Agent — Value Proposition & Workflows](05_AI_Agent_Value_and_Workflows.md) | How the AI agent works, what it does, and the business benefits |
| 6 | [Human Review & Governance](06_Human_Review_and_Governance.md) | Approval workflows, audit trail, and governance model |
| 7 | [SAP Tools & Technology Stack](07_SAP_Tools_and_Technology_Stack.md) | Proposed SAP tools for agent development: Joule, AI Core, BTP, HANA Cloud, Integration Suite, Build Process Automation |
| 8 | [Solution Design & Architecture](08_Solution_Design_and_Architecture.md) | End-to-end architecture, agent design, data model, integration patterns, prompt engineering, and implementation plan |
| 9 | [Technical Requirements & Design](09_Technical_Requirements_and_Design.md) | Traceability matrix from IFRS 18 requirements → technical/functional requirements → AI agent design; non-functional requirements, testing strategy, and design decisions |

---

## Document Prioritization & Dependencies

### Priority Classification (MoSCoW)

| Priority | Doc # | Document | Rationale |
|---|---|----------|-----------|
| **Must Have** | 1 | IFRS 18 Requirements & Business Impact | Foundation — defines the regulatory mandate; all other documents depend on this understanding |
| **Must Have** | 2 | Business Process Changes | Defines how workflows must change; prerequisite for account restructuring and reporting |
| **Must Have** | 3 | G/L Account & Master Data Restructuring | Core technical work — reclassifying accounts is required before FSV can be built |
| **Must Have** | 4 | Reporting Structure — FSV Design | Target output — the FSV hierarchy is the primary compliance deliverable |
| **Should Have** | 7 | SAP Tools & Technology Stack | Defines the platform capabilities; must be understood before designing the solution |
| **Should Have** | 8 | Solution Design & Architecture | Technical blueprint — depends on requirements, process, data model, and tooling decisions |
| **Should Have** | 9 | Technical Requirements & Design | Bridges IFRS 18 requirements to AI agent design; depends on all upstream documents |
| **Should Have** | 5 | Joule AI Agent — Value & Workflows | Agent design depends on understanding processes, data, FSV structure, and architecture |
| **Should Have** | 6 | Human Review & Governance | Governance model depends on the agent workflows and solution architecture |

### Dependency Map

```
Phase 1: Regulatory Foundation (No upstream dependencies)
└── Doc 1: IFRS 18 Requirements & Business Impact         [Must Have]
     │
     ▼
Phase 2: Process & Data Design (Depends on Doc 1)
├── Doc 2: Business Process Changes                        [Must Have]  ← Doc 1
│    │
│    ▼
├── Doc 3: G/L Account & Master Data Restructuring         [Must Have]  ← Doc 1, Doc 2
│    │
│    ▼
└── Doc 4: Reporting Structure — FSV Design                [Must Have]  ← Doc 1, Doc 2, Doc 3
     │
     ▼
Phase 3: Technology & Architecture (Depends on Docs 1–4)
├── Doc 7: SAP Tools & Technology Stack                    [Should Have] ← Doc 1
│    │
│    ▼
└── Doc 8: Solution Design & Architecture                  [Should Have] ← Doc 1–4, Doc 7
     │
     ▼
Phase 4: Technical Requirements & Design (Depends on Docs 1–4, 7–8)
└── Doc 9: Technical Requirements & Design                 [Should Have] ← Doc 1–4, Doc 7, Doc 8

Phase 5: AI Agent & Governance (Depends on Docs 1–4, 7–9)
├── Doc 5: Joule AI Agent — Value & Workflows              [Should Have] ← Doc 2, Doc 3, Doc 4, Doc 8, Doc 9
│    │
│    ▼
└── Doc 6: Human Review & Governance                       [Should Have] ← Doc 5, Doc 8
```

### Dependency Matrix

| Doc | Depends On | Blocks | Dependency Type |
|-----|-----------|--------|-----------------|
| **1** — IFRS 18 Requirements | — | 2, 3, 4, 7, 8 | — |
| **2** — Business Process Changes | 1 | 3, 4, 5, 8 | Finish-to-Start |
| **3** — G/L Account Restructuring | 1, 2 | 4, 5, 8 | Finish-to-Start |
| **4** — Reporting Structure (FSV) | 1, 2, 3 | 5, 8 | Finish-to-Start |
| **7** — SAP Tools & Technology Stack | 1 | 8 | Finish-to-Start |
| **8** — Solution Design & Architecture | 1, 2, 3, 4, 7 | 5, 6 | Finish-to-Start |
| **9** — Technical Requirements & Design | 1, 2, 3, 4, 7, 8 | 5, 6 | Finish-to-Start |
| **5** — AI Agent Value & Workflows | 2, 3, 4, 8, 9 | 6 | Finish-to-Start |
| **6** — Human Review & Governance | 5, 8 | — | Finish-to-Start |

### Critical Path

The longest dependency chain that determines the minimum completion sequence:

```
Doc 1 → Doc 2 → Doc 3 → Doc 4 → Doc 8 → Doc 9 → Doc 5 → Doc 6
 (Req)   (Proc)  (G/L)   (FSV)   (Arch)  (Tech)  (Agent)  (Gov)
```

> **Reading order recommendation:** Follow the critical path above for the most logical understanding of the solution. Doc 7 (SAP Tools) can be read in parallel with Docs 2–4.

---

## Key Objectives

1. **Change business processes** — Align accounting workflows with IFRS 18 classification requirements
2. **Restructure G/L accounts / master data** — Reclassify every P&L account into IFRS 18 categories
3. **Redesign reporting structure** — Create IFRS 18-compliant FSVs with the new mandatory subtotals
4. **AI-powered automation** — Use Joule to propose classifications, support human review, and maintain FSVs continuously

## How the AI Agent Helps

The agent reviews **accounting policy documents** and **financial report templates**, analyzes **G/L account descriptions and settings**, and proposes account-to-FSV-node assignments with confidence scores. Human experts review and approve the proposals, and the agent handles ongoing maintenance as accounts change over time.

```
Accounting Policy + Report Template + G/L Master Data
                    │
                    ▼
            ┌───────────────┐
            │  JOULE AI     │
            │  AGENT        │
            │               │
            │ • Classify    │
            │ • Score       │
            │ • Propose     │
            └───────┬───────┘
                    │
                    ▼
            ┌───────────────┐
            │  HUMAN        │
            │  REVIEW       │
            │               │
            │ • Approve     │
            │ • Override    │
            │ • Sign off    │
            └───────┬───────┘
                    │
                    ▼
            ┌───────────────┐
            │  AUTOMATED    │
            │  FSV UPDATE   │
            │               │
            │ • Deploy      │
            │ • Maintain    │
            │ • Monitor     │
            └───────────────┘
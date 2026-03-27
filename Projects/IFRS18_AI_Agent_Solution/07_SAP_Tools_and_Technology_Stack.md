# SAP Tools & Technology Stack for Agent Development

## 1. Platform Overview

The IFRS 18 FSV AI Agent is built on the **SAP Business Technology Platform (BTP)** using **SAP Joule** as the AI foundation, integrated with **SAP S/4HANA Cloud** for financial data and configuration.

```
┌─────────────────────────────────────────────────────────────────┐
│                     SAP BUSINESS TECHNOLOGY PLATFORM             │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │  SAP Joule   │  │  SAP AI Core │  │  SAP Build Code    │   │
│  │  (AI Copilot │  │  (LLM Hosting│  │  (Agent Dev IDE)   │   │
│  │   Framework) │  │   & Serving) │  │                    │   │
│  └──────┬───────┘  └──────┬───────┘  └────────┬───────────┘   │
│         │                 │                    │               │
│  ┌──────┴─────────────────┴────────────────────┴───────────┐   │
│  │              SAP AI Agent Framework                      │   │
│  │  • Orchestration  • Tool Calling  • Memory  • Guardrails│   │
│  └──────────────────────────┬───────────────────────────────┘   │
│                             │                                   │
│  ┌──────────────────────────┴───────────────────────────────┐   │
│  │                SAP Integration Suite                      │   │
│  │  • API Management  • Event Mesh  • Cloud Connector       │   │
│  └──────────────────────────┬───────────────────────────────┘   │
│                             │                                   │
│  ┌──────────┐  ┌────────────┴──┐  ┌────────────────────────┐   │
│  │SAP HANA  │  │SAP Document   │  │SAP Build Process       │   │
│  │Cloud     │  │Information    │  │Automation              │   │
│  │(Data)    │  │Extraction     │  │(Workflow)              │   │
│  └──────────┘  └───────────────┘  └────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SAP S/4HANA CLOUD                             │
│  • G/L Account Master Data (ODATA/SOAP APIs)                   │
│  • Financial Statement Version (FSV) Configuration              │
│  • Trial Balance / Line Item Data                               │
│  • Accounting Policy (Document Management)                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Core SAP Tools

### 2.1 SAP Joule (AI Copilot Framework)

| Aspect | Details |
|--------|---------|
| **Role** | Foundation for the conversational AI agent; provides the natural-language interface that finance users interact with |
| **Key Capabilities** | Natural language understanding, context management, multi-turn conversation, intent recognition, enterprise-grade security |
| **Why Joule** | Embedded across SAP products; understands SAP data models natively; enterprise authentication via SAP IAS; compliant with data residency requirements |
| **Usage in this solution** | Users interact with Joule to: request FSV creation, review classification proposals, approve/override decisions, ask questions about IFRS 18 rules, run validation reports |

### 2.2 SAP AI Core & SAP Generative AI Hub

| Aspect | Details |
|--------|---------|
| **Role** | Hosts and serves the Large Language Models (LLMs) that power the agent's classification and reasoning capabilities |
| **Key Capabilities** | LLM deployment (GPT-4, Claude, Gemini, or SAP-trained models), prompt management, model lifecycle management, token usage tracking, content filtering |
| **Model Selection** | The agent uses LLMs for: (1) accounting policy document parsing, (2) G/L account description analysis, (3) classification reasoning, (4) natural language explanation generation |
| **Why AI Core** | Managed infrastructure; enterprise SLAs; data does not leave SAP's trust boundary; supports multiple foundation models; integrates with SAP AI Launchpad for monitoring |

### 2.3 SAP Document Information Extraction (DOX)

| Aspect | Details |
|--------|---------|
| **Role** | Extracts structured information from unstructured accounting policy documents and financial report templates |
| **Key Capabilities** | PDF/Word parsing, table extraction, section identification, entity recognition, key-value pair extraction |
| **Usage** | Processes uploaded accounting policy documents to extract: classification rules, IFRS 18 category definitions, entity-specific exceptions, FX treatment policies, associate/JV classifications |
| **Why DOX** | Pre-trained on financial/business documents; handles complex layouts; integrates natively with BTP |

### 2.4 SAP Build Process Automation (SPA)

| Aspect | Details |
|--------|---------|
| **Role** | Orchestrates the human review workflows, approval routing, and automated FSV deployment |
| **Key Capabilities** | Workflow design, task management, approval forms, decision tables, API triggers, notifications, audit logging |
| **Usage** | (1) Routes classification proposals to reviewers based on confidence, (2) manages approval/override flows, (3) triggers FSV deployment after sign-off, (4) sends notifications for SLA breaches, (5) manages escalation chains |
| **Why SPA** | Native SAP workflow engine; integrates with SAP Task Center for unified inbox; supports complex routing logic; built-in audit trail |

### 2.5 SAP Build Code (Development IDE)

| Aspect | Details |
|--------|---------|
| **Role** | Development environment for building the agent's custom logic, tools, and integrations |
| **Key Capabilities** | SAP Cloud Application Programming Model (CAP), Node.js/Java runtime, Joule agent SDK, API connector development, unit testing |
| **Usage** | Develop: (1) IFRS 18 classification decision tree logic, (2) confidence scoring algorithms, (3) S/4HANA API connectors for G/L and FSV data, (4) agent tools (classify, validate, deploy), (5) custom UI components |

### 2.6 SAP HANA Cloud

| Aspect | Details |
|--------|---------|
| **Role** | Persistence layer for agent data: classification history, audit trail, entity-specific rules, confidence patterns |
| **Key Capabilities** | In-memory database, vector store for similarity search, JSON document store, graph engine for relationship mapping |
| **Usage** | (1) Store all classification proposals and decisions (audit trail), (2) vector embeddings of G/L account descriptions for similarity matching, (3) entity-specific classification rules and overrides, (4) historical confidence and accuracy metrics |
| **Why HANA Cloud** | Vector search enables "find similar accounts" functionality; in-memory performance for real-time classification; native BTP integration |

### 2.7 SAP Integration Suite

| Aspect | Details |
|--------|---------|
| **Role** | Connects the AI agent to SAP S/4HANA for reading G/L master data and writing FSV configurations |
| **Key Capabilities** | API management, pre-built S/4HANA connectors, event-driven integration (Event Mesh), Cloud Connector for on-premise systems |
| **Key APIs consumed** | See Section 3 below |

---

## 3. SAP S/4HANA APIs Used

### 3.1 Read APIs (Agent → S/4HANA)

| API | Type | Purpose |
|-----|------|---------|
| **GL Account (A_GLAccountInChartOfAccounts)** | OData V2/V4 | Read G/L account master data: account number, description, account group, P&L type |
| **GL Account Line Item (API_JOURNALENTRYITEMBASIC)** | OData V4 | Read posting line items for pattern analysis (optional, for advanced classification) |
| **Trial Balance (C_TrialBalance)** | CDS View / OData | Read account balances for materiality scoring |
| **Financial Statement Version** | BAPI / SOAP | Read current FSV structure and account assignments |
| **Cost Center / Profit Center** | OData | Read organizational assignments for functional area derivation |
| **Chart of Accounts** | OData | Read CoA structure and account ranges |

### 3.2 Write APIs (Agent → S/4HANA)

| API | Type | Purpose |
|-----|------|---------|
| **Financial Statement Version Maintenance** | BAPI (BAPI_FSV_*) / Custom OData | Create/modify FSV nodes and assign G/L accounts to nodes |
| **GL Account Master Data Update** | OData / BAPI | Update custom IFRS 18 classification fields on G/L master |
| **Custom CDS Entity (Z_IFRS18_CLASSIFICATION)** | Custom OData | Store IFRS 18 metadata (category, subcategory, confidence, source, review date) on a custom table linked to G/L account |

### 3.3 Event APIs (S/4HANA → Agent)

| Event | Source | Purpose |
|-------|--------|---------|
| **G/L Account Created** | S/4HANA Event Mesh | Triggers automatic classification of new account |
| **G/L Account Changed** | S/4HANA Event Mesh | Triggers re-evaluation if description or key fields changed |
| **Period Close Initiated** | S/4HANA / SPA | Triggers pre-close FSV validation scan |

---

## 4. Additional SAP Tools

| Tool | Role in Solution |
|------|-----------------|
| **SAP AI Launchpad** | Monitor AI model performance, token usage, latency; manage model versions and A/B testing |
| **SAP Task Center** | Unified inbox for finance users to review and act on AI classification proposals alongside their other SAP tasks |
| **SAP Analytics Cloud (SAC)** | Build the compliance dashboard (FSV health score, consistency metrics, trend analysis); executive reporting |
| **SAP Cloud Identity Services (IAS/IPS)** | Authentication and authorization; role-based access control for agent interactions |
| **SAP Audit Log Service** | Immutable audit log for all agent actions; satisfies external auditor requirements for traceability |
| **SAP Alert Notification Service** | Send alerts for: unassigned accounts, SLA breaches, classification anomalies, system errors |
| **SAP Cloud Transport Management** | Manage FSV configuration transport from DEV → QAS → PRD across landscapes |

---

## 5. Non-SAP Technology Considerations

| Component | Options | Notes |
|-----------|---------|-------|
| **Foundation Model** | GPT-4o (via AI Core), Claude 3.5 Sonnet (via AI Core), Gemini Pro (via AI Core), SAP-fine-tuned model | AI Core's Generative AI Hub supports multiple providers; choice depends on accuracy benchmarks and data residency |
| **Embedding Model** | text-embedding-ada-002 (OpenAI), or SAP-provided embeddings | Used for vectorizing G/L account descriptions for similarity search |
| **Prompt Engineering Framework** | LangChain (Python) or SAP Orchestration Service | Manages prompt templates, chain-of-thought reasoning, tool calling |
| **Version Control** | Git (SAP Build Code integrated) | Agent code, prompt templates, classification rules all version-controlled |

---

## 6. Licensing & Prerequisites

| Component | License Required | Notes |
|-----------|-----------------|-------|
| SAP BTP (Cloud Foundry or Kyma) | BTP Enterprise Agreement | Foundation platform |
| SAP AI Core + Generative AI Hub | AI Core service plan | Token-based pricing for LLM usage |
| SAP Joule | Included with S/4HANA Cloud | Agent framework capabilities |
| SAP Build Process Automation | BTP service plan | Workflow automation |
| SAP HANA Cloud | BTP service plan | Data persistence and vector store |
| SAP Integration Suite | BTP service plan | API management and connectivity |
| SAP Document Information Extraction | BTP service plan | Document processing (pay-per-document) |
| SAP S/4HANA Cloud | Existing license | Source system for G/L and FSV data |
| SAP Analytics Cloud | Existing or new license | Dashboard and reporting (optional, can use Fiori instead) |
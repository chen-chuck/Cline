# SAP AI Components — Architecture, Vision & Product Management Guide

## Executive Summary

This document defines how **SAP AI components** work together to deliver an **Agentic AI platform** for SAP Business Suite extensibility. It is written for **Product Management** audiences and covers:

- Which SAP AI components are in use today
- How they interconnect and what each one does
- What information is stored, where, and how it flows
- Which components are **placeholder / will be replaced** as the platform matures

The platform spans **SAP Sales Cloud V2**, **SAP S/4HANA Public Cloud**, and the **SAP Extensibility Portal**, orchestrated by **Joule** — SAP's AI copilot — acting as an autonomous agent powered by **SAP AI Core**.

---

## Table of Contents

1. [SAP AI Component Map](#sap-ai-component-map)
2. [How SAP AI Components Work Together](#how-sap-ai-components-work-together)
3. [Component Deep Dive](#component-deep-dive)
4. [Information Storage Architecture](#information-storage-architecture)
5. [Agent Execution Flow — Component Interactions](#agent-execution-flow--component-interactions)
6. [Components to Be Replaced](#components-to-be-replaced)
7. [Component Roadmap by Phase](#component-roadmap-by-phase)
8. [Success Metrics per Component](#success-metrics-per-component)

---

## SAP AI Component Map

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        SAP AI COMPONENT LANDSCAPE                               │
│                                                                                 │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │  USER INTERFACE LAYER                                                    │   │
│  │                                                                          │   │
│  │  ┌─────────────────────────┐   ┌──────────────────────────────────────┐ │   │
│  │  │  SAP Fiori Launchpad    │   │  SAP Build Work Zone (Embedded Chat) │ │   │
│  │  │  (Joule Chat Panel)     │   │  Voice / API consumers               │ │   │
│  │  └─────────────────────────┘   └──────────────────────────────────────┘ │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                               │                                                 │
│  ┌────────────────────────────▼─────────────────────────────────────────────┐   │
│  │  AGENT ORCHESTRATION LAYER  (SAP BTP)                                    │   │
│  │                                                                          │   │
│  │  ┌──────────────────────────────────────────────────────────────────┐    │   │
│  │  │  JOULE  (Orchestrator Agent)                                      │    │   │
│  │  │  Perceive → Reason → Plan → Act → Observe → Adapt                │    │   │
│  │  └────────────┬─────────────────────┬──────────────────────────────┘    │   │
│  │               │                     │                                   │   │
│  │  ┌────────────▼──────┐  ┌───────────▼──────────────────────────────┐    │   │
│  │  │  SAP AI Core      │  │  Specialist Agents (BTP Microservices)    │    │   │
│  │  │  (LLM Inference)  │  │  SC V2 Agent │ S/4 Agent │ Portal Agent  │    │   │
│  │  │  ⚠️ TRANSITIONAL  │  │  Validation Agent                         │    │   │
│  │  └────────────┬──────┘  └───────────────────────────────────────────┘    │   │
│  │               │                                                          │   │
│  │  ┌────────────▼──────────────────────────────────────────────────────┐   │   │
│  │  │  SAP AI Foundation Services (on BTP)                              │   │   │
│  │  │  Tool Registry │ Agent Memory │ Human-in-the-Loop Gateway         │   │   │
│  │  └────────────────────────────────────────────────────────────────────┘   │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                               │                                                 │
│  ┌────────────────────────────▼─────────────────────────────────────────────┐   │
│  │  KNOWLEDGE & STORAGE LAYER  (SAP HANA Cloud)                             │   │
│  │                                                                          │   │
│  │  ┌──────────────────┐  ┌───────────────────┐  ┌──────────────────────┐  │   │
│  │  │  HANA Vector     │  │  HANA Relational   │  │  SAP AI Launchpad    │  │   │
│  │  │  Engine (RAG)    │  │  (Working Memory / │  │  (Audit Trail /      │  │   │
│  │  │  ⚠️ TRANSITIONAL │  │   Task State)      │  │   Model Mgmt)        │  │   │
│  │  └──────────────────┘  └───────────────────┘  └──────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                               │                                                 │
│  ┌────────────────────────────▼─────────────────────────────────────────────┐   │
│  │  INTEGRATION LAYER  (SAP Integration Suite / BTP Connectivity)           │   │
│  │                                                                          │   │
│  │  OData V2/V4 Adapters │ RFC Adapters │ REST Connectors                  │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                               │                                                 │
│  ┌────────────────────────────▼─────────────────────────────────────────────┐   │
│  │  SAP APPLICATION LAYER                                                   │   │
│  │                                                                          │   │
│  │  ┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────┐ │   │
│  │  │  SAP Sales Cloud V2  │   │  SAP S/4HANA Public  │   │  SAP Extens- │ │   │
│  │  │  Key User Ext. API   │   │  Cloud Custom Fields  │   │  ibility     │ │   │
│  │  │  (OData V2)          │   │  API (OData V4)       │   │  Portal      │ │   │
│  │  └──────────────────────┘   └──────────────────────┘   └──────────────┘ │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────┘

⚠️ = Components marked for replacement — see Section 6
```

---

## How SAP AI Components Work Together

### Component Interaction Overview

| Step | User Action / Trigger | SAP AI Component Activated | What It Does |
|---|---|---|---|
| 1 | User types goal in Fiori / Work Zone | **Joule** (Chat Interface) | Receives natural language input, opens agent session |
| 2 | Intent classification | **SAP AI Core** (LLM inference) | Runs the LLM to classify scenario, extract entities, check constraints |
| 3 | Domain context retrieval | **SAP HANA Cloud Vector Engine** (RAG) | Retrieves relevant API schemas, SAP KBAs, domain patterns via semantic search |
| 4 | Plan generation | **SAP AI Core** + **Joule Orchestrator** | LLM generates multi-step execution plan using retrieved context |
| 5 | Plan presented for approval | **Human-in-the-Loop Gateway** (BTP service) | Displays plan in Joule panel; awaits user approval |
| 6 | Step execution | **Specialist Agents** (BTP microservices) | SC V2 Agent / S/4 Agent / Portal Agent invoke SAP APIs via Tool Registry |
| 7 | API calls to SAP apps | **SAP Integration Suite** connectors | Routes OData / REST calls to Sales Cloud V2 / S/4HANA / Portal |
| 8 | Result observation | **Joule Orchestrator** + **SAP AI Core** | LLM evaluates API responses, determines success or failure |
| 9 | Working memory update | **SAP HANA Cloud** (relational store) | Task state, field IDs, project IDs, error log written to session store |
| 10 | Validation | **Validation Agent** (BTP microservice) | Calls SAP API endpoints to confirm field visibility, value propagation |
| 11 | Audit logging | **SAP AI Launchpad** | Every agent action, tool call, and decision logged with timestamps |
| 12 | Confirmation to user | **Joule** (Chat Interface) | Final status presented; user confirms or requests rollback |

### Component Dependency Diagram

```
                         ┌──────────────┐
                         │    JOULE     │◄── User goal (NL input)
                         │ Orchestrator │
                         └──────┬───────┘
                                │ LLM calls
               ┌────────────────▼────────────────┐
               │         SAP AI CORE              │
               │  (Foundation Model / Inference)  │
               │  ⚠️ Transitional: Azure OpenAI   │
               │  → Future: SAP Foundation Model  │
               └────────────────┬────────────────┘
                                │
         ┌──────────────────────┼──────────────────────┐
         │                      │                      │
         ▼                      ▼                      ▼
┌────────────────┐   ┌──────────────────┐   ┌─────────────────────┐
│  HANA Vector   │   │  Tool Registry   │   │  Human-in-the-Loop  │
│  Engine (RAG)  │   │  (BTP Service)   │   │  Gateway            │
│                │   │                  │   │  (BTP Service)      │
│ Semantic search│   │ SAP API schemas  │   │                     │
│ of domain KB   │   │ preconditions    │   │ Plan approval UI    │
│ ⚠️ Transitional│   │ error handling   │   │ Audit checkpoints   │
└───────┬────────┘   └────────┬─────────┘   └─────────────────────┘
        │                     │
        │                     ▼
        │          ┌──────────────────────────────────┐
        │          │       SPECIALIST AGENTS           │
        │          │  (BTP Microservices)              │
        │          │                                   │
        │          │  ┌──────────┐  ┌──────────────┐  │
        │          │  │ SC V2    │  │  S/4HANA     │  │
        │          │  │ Agent    │  │  Agent       │  │
        │          │  └────┬─────┘  └──────┬───────┘  │
        │          │       │               │           │
        │          │  ┌────┴──────┐  ┌─────┴────────┐ │
        │          │  │ Portal    │  │ Validation   │ │
        │          │  │ Agent     │  │ Agent        │ │
        │          │  └────┬──────┘  └─────┬────────┘ │
        │          └───────┼───────────────┼──────────┘
        │                  │               │
        │          ┌───────▼───────────────▼──────────┐
        │          │    SAP Integration Suite          │
        │          │    (OData V2/V4, REST)            │
        │          └───────┬───────────────┬──────────┘
        │                  │               │
        │          ┌───────▼──────┐ ┌──────▼──────────┐
        │          │ Sales Cloud  │ │ S/4HANA Public  │
        │          │ V2 APIs      │ │ Cloud APIs      │
        │          └──────────────┘ └─────────────────┘
        │
        ▼
┌──────────────────────────┐
│  SAP HANA Cloud          │
│  (Working Memory Store / │
│   Domain Knowledge)      │
└──────────────────────────┘
```

---

## Component Deep Dive

### 1. Joule (SAP AI Copilot) — Orchestrator Agent

| Attribute | Detail |
|---|---|
| **SAP Component** | Joule — SAP's AI copilot embedded in Fiori Launchpad and SAP Build Work Zone |
| **Current Role** | Orchestrator Agent: receives user goal, drives Perceive→Reason→Plan→Act→Observe→Adapt loop |
| **Powered By** | SAP AI Core (LLM inference endpoint) |
| **Interface** | Embedded chat panel in Fiori / Work Zone; REST API for programmatic access |
| **Status** | ⚠️ Current Joule is a chat copilot. Agentic capabilities (autonomous multi-step execution) are the extension being built on top of Joule's framework |

**What Joule does in the agent loop:**

```
User: "Add fulfillment method to Sales Quotes flowing to S/4HANA"
  │
  ▼  JOULE PERCEIVES
  │  → Extracts: entity=SalesQuote, field_type=Dropdown, cross_app=true, target=SalesOrder+Delivery+Billing
  │
  ▼  JOULE REASONS (via SAP AI Core LLM call)
  │  → Chain-of-thought: scenario=3, requires Portal + SC V2 + S/4HANA agents
  │
  ▼  JOULE PLANS (via SAP AI Core LLM call + Tool Registry context)
  │  → Generates 6-step plan, retrieves API schemas from Tool Registry
  │
  ▼  JOULE PRESENTS PLAN → Human-in-the-Loop Gateway
  │  → "Here is my plan. Approve / Modify / Reject?"
  │
  ▼  [USER APPROVES]
  │
  ▼  JOULE DELEGATES to Specialist Agents (BTP microservices)
  │  → Portal Agent (Step 1,2,4), S/4HANA Agent (Step 3), Validation Agent (Step 5)
  │
  ▼  JOULE OBSERVES results → updates Working Memory in SAP HANA Cloud
  │
  ▼  JOULE PRESENTS RESULT → Confirmation checkpoint
```

---

### 2. SAP AI Core — Foundation Model Infrastructure

| Attribute | Detail |
|---|---|
| **SAP Component** | SAP AI Core — managed AI runtime on SAP BTP |
| **Current Role** | Hosts and serves LLM inference for Joule's reasoning, planning, and observation steps |
| **Current LLM** | ⚠️ **Azure OpenAI (GPT-4o)** — transitional; routed through SAP AI Core's model serving layer |
| **Future LLM** | SAP Foundation Models (in development; will replace Azure OpenAI dependency) |
| **Interfaces** | SAP AI Core Inference API → Joule / Specialist Agents call this endpoint |
| **Status** | ⚠️ Current model is external (Azure OpenAI). SAP Foundation Models will replace this. See Section 6. |

**LLM calls made through SAP AI Core:**

| Call | When | Input | Output |
|---|---|---|---|
| **Intent Classification** | On user message | User goal + conversation history | Scenario (1/2/3), entities, field type |
| **Chain-of-Thought Reasoning** | After intent classification | Entities + domain context (from RAG) | Reasoning trace, dependency map |
| **Plan Generation** | After reasoning | Reasoning trace + Tool Registry schemas | Ordered step list with tool calls |
| **Observation Evaluation** | After each tool call | API response + expected outcome | Success/failure decision, next action |
| **Failure Diagnosis** | On error | Error response + current plan state | Root cause, adapted plan |
| **Summary Generation** | At task completion | Execution log | Human-readable result summary |

---

### 3. SAP HANA Cloud — Knowledge & Storage

| Attribute | Detail |
|---|---|
| **SAP Component** | SAP HANA Cloud — runs on SAP BTP |
| **Sub-components used** | HANA Vector Engine (RAG) + HANA Relational (Working Memory) |
| **Status** | ⚠️ HANA Vector Engine for RAG is transitional — see Section 6 |

**Storage breakdown:**

```
SAP HANA CLOUD
├── HANA VECTOR ENGINE  (Long-Term / RAG)          ⚠️ Transitional
│   ├── SAP API documentation (vectorized)
│   ├── SAP KBA articles (vectorized)
│   ├── Domain knowledge: Business Object models
│   ├── Document flow paths (Q→SO→Delivery→Billing)
│   ├── Cross-app mapping rules (successor relationships)
│   ├── Clean core constraint catalog
│   ├── Extension templates (industry patterns)
│   └── Previous successful extensions (anonymized)
│
└── HANA RELATIONAL  (Working Memory / Task State)  ✅ Stable
    ├── Active session: current user goal
    ├── Classified scenario
    ├── Generated plan (steps + status per step)
    ├── Intermediate results (field IDs, project IDs)
    ├── API response log (per step)
    ├── Error log (failures + recovery actions)
    └── Conversation history (compressed)
```

---

### 4. SAP AI Launchpad — Monitoring & Governance

| Attribute | Detail |
|---|---|
| **SAP Component** | SAP AI Launchpad — AI operations portal on SAP BTP |
| **Role** | Audit trail, model management, agent monitoring, governance dashboard |
| **Status** | ✅ Stable — will be extended with agent-specific monitoring views |

**What SAP AI Launchpad stores and displays:**

| Data | Description |
|---|---|
| **Agent execution logs** | Every tool call, decision, and observation with timestamp and agent ID |
| **Model performance** | Latency, token usage, error rates per LLM call type |
| **Extension inventory** | All custom fields created by agents, across tenants |
| **Approval history** | Plan approvals, rejections, and modifications by user |
| **Rollback log** | Rollback events with reason and affected components |
| **Hallucination flags** | Cases where agent proposed unsupported entities (flagged by Validation Agent) |

---

### 5. Tool Registry — SAP API Catalog (BTP Service)

| Attribute | Detail |
|---|---|
| **SAP Component** | Custom BTP service (to be replaced — see Section 6) |
| **Role** | Structured catalog of all SAP extensibility APIs as callable tools with schemas |
| **Status** | ⚠️ Transitional — manual registry. Future: SAP API Business Hub Enterprise auto-registration |

**APIs registered as tools:**

| Tool Group | APIs Registered | Status |
|---|---|---|
| **Extensibility Portal** | create_project, add_field, configure_successor_mapping, activate_project | ✅ Released |
| **Sales Cloud V2** | create_custom_field, configure_screen_adaptation, create_determination_rule, create_validation_rule, create_workflow_rule, enable_analytics | ✅ Released (OData V2) |
| **S/4HANA Public Cloud** | create_custom_field, assign_to_business_context, extend_to_document_flow, create_custom_logic, create_cds_view, create_analytical_query | ✅ Released (OData V4) |
| **Validation** | check_field_visibility, test_value_propagation, verify_api_response, test_business_rule, run_end_to_end_test | ✅ Released |

Each registered tool includes:
- Natural language description (for LLM tool selection)
- Input/output schema (JSON Schema)
- Preconditions (what must be true before calling)
- Known error modes and recovery hints
- Rate limits and timeout values

---

### 6. Specialist Agents — BTP Microservices

| Agent | BTP Service Type | SAP APIs Called | Status |
|---|---|---|---|
| **SC V2 Agent** | BTP Cloud Foundry app | Sales Cloud V2 Key User Extensibility API (OData V2) | ✅ Phase 1 |
| **S/4HANA Agent** | BTP Cloud Foundry app | S/4HANA Custom Fields API F1481, Custom Logic F1398, CDS Views F2170 | ✅ Phase 2 |
| **Portal Agent** | BTP Cloud Foundry app | SAP Extensibility Portal REST API | ✅ Phase 3 |
| **Validation Agent** | BTP Cloud Foundry app | All systems — read-only verification calls | ✅ Phase 3 |

---

### 7. Human-in-the-Loop Gateway — BTP Service

| Attribute | Detail |
|---|---|
| **SAP Component** | Custom BTP service (integrated with Joule Chat UI) |
| **Role** | Manages mandatory approval checkpoints before and after agent execution |
| **Status** | ✅ Stable — core governance control |

**Checkpoint flow:**

```
┌──────────────┐    ┌────────────────────────┐    ┌──────────────┐
│  PLAN READY  │───▶│  HUMAN-IN-THE-LOOP     │───▶│  EXECUTION   │
│              │    │  GATEWAY               │    │  (Approved)  │
│  Agent shows │    │                        │    │              │
│  plan steps  │    │  Joule renders plan    │    │              │
│              │    │  in chat panel         │    │              │
│              │    │                        │    │              │
│              │    │  [✅ Approve]           │    │              │
│              │    │  [✏️ Modify]            │    │              │
│              │    │  [❌ Reject]            │    │              │
└──────────────┘    └────────────────────────┘    └──────────────┘

┌──────────────┐    ┌────────────────────────┐    ┌──────────────┐
│  EXECUTION   │───▶│  HUMAN-IN-THE-LOOP     │───▶│  TASK DONE   │
│  COMPLETE    │    │  GATEWAY               │    │              │
│              │    │                        │    │              │
│  Agent shows │    │  [✅ Confirm]           │    │              │
│  results     │    │  [↩️ Rollback]          │    │              │
└──────────────┘    └────────────────────────┘    └──────────────┘
```

---

### 8. SAP Integration Suite — Connectivity Layer

| Attribute | Detail |
|---|---|
| **SAP Component** | SAP Integration Suite (Cloud Integration + Open Connectors) on SAP BTP |
| **Role** | Routes API calls from Specialist Agents to SAP Sales Cloud V2, S/4HANA, and Extensibility Portal |
| **Protocols** | OData V2 (Sales Cloud V2), OData V4 (S/4HANA), REST (Extensibility Portal) |
| **Authentication** | OAuth 2.0 per system, managed via BTP Destination Service |
| **Status** | ✅ Stable |

---

## Information Storage Architecture

### What Is Stored, Where, and By Whom

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                         INFORMATION STORAGE MAP                              │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  SAP HANA CLOUD — RELATIONAL (Working Memory)                        │    │
│  │  Written by: Joule Orchestrator after every agent action             │    │
│  │  Read by: Joule Orchestrator at each reasoning step                  │    │
│  │                                                                      │    │
│  │  session_id │ user_goal │ scenario │ plan_steps[] │ step_status[]   │    │
│  │  field_ids{} │ project_ids{} │ error_log[] │ conversation[]         │    │
│  │                                                                      │    │
│  │  Retention: Task duration only. Deleted on task completion.          │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  SAP HANA CLOUD — VECTOR ENGINE (Long-Term Domain Knowledge) ⚠️      │    │
│  │  Written by: Automated knowledge refresh pipeline                    │    │
│  │  Read by: Joule Orchestrator (RAG retrieval at reasoning step)       │    │
│  │                                                                      │    │
│  │  Vector embeddings of:                                               │    │
│  │  • SAP API documentation (per release)                               │    │
│  │  • SAP KBA articles                                                  │    │
│  │  • Business Object model definitions                                 │    │
│  │  • Document flow rules (SO→Delivery→Billing paths)                   │    │
│  │  • Clean core constraint catalog                                     │    │
│  │  • Extension templates (industry patterns)                           │    │
│  │  • Anonymized successful extension patterns                          │    │
│  │                                                                      │    │
│  │  Retention: Persistent. Refreshed on every SAP release cycle.        │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  SAP HANA CLOUD — RELATIONAL (Customer Tenant Context)               │    │
│  │  Written by: SAP AI Core / tenant onboarding pipeline               │    │
│  │  Read by: Joule Orchestrator (to avoid field name conflicts)         │    │
│  │                                                                      │    │
│  │  tenant_id │ existing_custom_fields[] │ active_projects[]           │    │
│  │  customer_industry │ extension_history[]                             │    │
│  │                                                                      │    │
│  │  Retention: Persistent per tenant. Updated on every extension.       │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  SAP AI LAUNCHPAD (Audit & Operations)                               │    │
│  │  Written by: All agents (every action logged automatically)          │    │
│  │  Read by: Admins, Product Management, Compliance                     │    │
│  │                                                                      │    │
│  │  timestamp │ agent_id │ action_type │ tool_called │ inputs │ outputs│    │
│  │  user_id │ approval_events │ rollback_events │ error_events         │    │
│  │                                                                      │    │
│  │  Retention: 90 days (configurable per compliance policy).            │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  SAP SALES CLOUD V2 / S/4HANA (Extension Artifacts)                  │    │
│  │  Written by: Specialist Agents (via SAP APIs)                        │    │
│  │  Read by: End users, SAP applications                                │    │
│  │                                                                      │    │
│  │  Custom fields, screen adaptations, business rules, workflows        │    │
│  │  CDS views, BAdI implementations, document flow extensions           │    │
│  │                                                                      │    │
│  │  Retention: Persistent in SAP system. Rollback via agent or manually.│    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Information Flow Summary

| Information | Created By | Stored In | Consumed By | Lifetime |
|---|---|---|---|---|
| User goal (NL text) | User | HANA Working Memory | Joule Orchestrator | Task session |
| Scenario classification | SAP AI Core (LLM) | HANA Working Memory | Joule (planning step) | Task session |
| Execution plan (steps) | SAP AI Core (LLM) | HANA Working Memory | Joule + Specialist Agents | Task session |
| Field IDs / Project IDs | Specialist Agents (API responses) | HANA Working Memory | Joule (cross-step dependency) | Task session |
| API response log | Specialist Agents | HANA Working Memory + AI Launchpad | Joule (observation step) | Session + 90 days |
| Domain knowledge embeddings | SAP API docs / KBAs | HANA Vector Engine | Joule (RAG at reasoning step) | Persistent |
| Tenant extension history | SAP system APIs | HANA Tenant Context | Joule (conflict avoidance) | Persistent |
| Audit trail | All agents | SAP AI Launchpad | Admins / Compliance | 90 days |
| Custom fields / artifacts | Specialist Agents | SAP Sales Cloud / S/4HANA | End users / SAP apps | Persistent |
| Conversation history | Joule | HANA Working Memory | Joule (multi-turn context) | Task session |

---

## Agent Execution Flow — Component Interactions

### Agent Types: Content-Based vs. Code-Based

Before the example, it helps to understand the two types of specialist agents in this platform:

| Agent Type | What It Does | Examples |
|---|---|---|
| **Content-Based Agent** | Works with **data and configuration** — creates field definitions, screen layouts, metadata, document flow mappings. No code written. | SC V2 Agent, S/4HANA Agent (field creation), Portal Agent |
| **Code-Based Agent** | **Generates and deploys executable code** — writes validation rules, business logic, BAdI implementations, CDS view definitions. | Custom Logic Agent, Validation Rule Agent |

```
CONTENT-BASED AGENT                     CODE-BASED AGENT
────────────────────                     ────────────────────────────────
Creates / configures:                    Generates and deploys:
• Custom field definitions               • Validation rule (ABAP-like logic)
• Screen adaptations (UI layout)         • Determination rule (auto-fill logic)
• Business object metadata               • BAdI implementation (custom behavior)
• Document flow mappings                 • CDS view (analytical query)
• Cross-app field bindings               • Workflow trigger condition

No code generated.                       Code is generated by LLM, reviewed
Pure API calls to SAP config APIs.       by human, then deployed via SAP API.
```

---

### End-to-End Example: Add a Custom Field with Business Logic

**User goal:** *"Add a 'Customer Tier' dropdown to Sales Orders with values Gold / Silver / Bronze, and block orders over $100K for Bronze customers."*

This single goal requires both agent types working in sequence:
- **Content-based work**: create the field, add it to the screen, define the dropdown values
- **Code-based work**: generate the blocking validation rule

```
USER (Fiori / Work Zone)
  │
  │  "Add a Customer Tier dropdown to Sales Orders.
  │   Values: Gold, Silver, Bronze.
  │   Block orders over $100K for Bronze customers."
  │
  ▼
JOULE (Orchestrator)
  │
  ├──[1]──▶ SAP AI CORE  (LLM: Intent Classification)
  │          Input:  user goal + session context
  │          Output: {
  │                    entity: SalesOrder,
  │                    field_type: Dropdown,
  │                    values: [Gold, Silver, Bronze],
  │                    requires_code: true,          ← blocking rule = code needed
  │                    rule_type: ValidationRule,
  │                    condition: "amount > 100000 AND tier = Bronze"
  │                  }
  │          Stored in: HANA Working Memory
  │
  ├──[2]──▶ HANA VECTOR ENGINE  (RAG: Domain Retrieval)
  │          Query: "Sales Order custom dropdown field validation rule block"
  │          Retrieved:
  │            • S/4HANA Custom Fields API schema (field creation, OData V4)
  │            • Custom Logic API schema (validation rule, F1398)
  │            • Dropdown value list configuration guide
  │            • Validation rule syntax reference
  │          Fed into: SAP AI Core context for plan generation
  │
  ├──[3]──▶ SAP AI CORE  (LLM: Plan Generation)
  │          Output: 5-step plan
  │            Step 1 [CONTENT] Create dropdown field on SalesOrder
  │            Step 2 [CONTENT] Add field to Sales Order screen layout
  │            Step 3 [CONTENT] Define allowed values (Gold/Silver/Bronze)
  │            Step 4 [CODE]    Generate + deploy validation rule
  │            Step 5 [VERIFY]  Run validation checks
  │          Stored in: HANA Working Memory (plan_steps[])
  │
  ├──[4]──▶ HUMAN-IN-THE-LOOP GATEWAY
  │          Joule displays plan in chat panel:
  │            "Here is my plan:
  │             1. Create Customer Tier dropdown on Sales Order ← content
  │             2. Add field to Sales Order UI screen           ← content
  │             3. Configure dropdown values: Gold/Silver/Bronze ← content
  │             4. Generate blocking rule: amount>100K + Bronze ← CODE — review required
  │             5. Validate field visibility and rule behavior
  │             Approve / Modify / Reject?"
  │          User approves
  │          Stored in: AI Launchpad (approval_events)
  │
  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  │  CONTENT-BASED STEPS (Steps 1–3)
  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  │
  ├──[5]──▶ S/4HANA AGENT  (Content-Based)
  │          → SAP Integration Suite → S/4HANA Custom Fields API (OData V4)
  │          Action: create_custom_field(
  │                    entity:     SalesOrder,
  │                    name:       CustomerTier,
  │                    type:       Dropdown,
  │                    label:      "Customer Tier"
  │                  )
  │          Result: field_id = YYCUSTOMER_TIER
  │          Stored in: HANA Working Memory (field_ids{s4: YYCUSTOMER_TIER})
  │          Logged in: SAP AI Launchpad
  │
  ├──[6]──▶ S/4HANA AGENT  (Content-Based)
  │          → SAP Integration Suite → S/4HANA Screen Adaptation API
  │          Action: add_field_to_screen(
  │                    screen:  SalesOrderGeneralTab,
  │                    field:   YYCUSTOMER_TIER,
  │                    section: "Customer Information"
  │                  )
  │          Result: screen_adaptation_id = SA_001
  │          Stored in: HANA Working Memory
  │
  ├──[7]──▶ S/4HANA AGENT  (Content-Based)
  │          → SAP Integration Suite → S/4HANA Custom Fields API
  │          Action: configure_value_list(
  │                    field:  YYCUSTOMER_TIER,
  │                    values: [{key:"GOLD", text:"Gold"},
  │                             {key:"SILV", text:"Silver"},
  │                             {key:"BRNZ", text:"Bronze"}]
  │                  )
  │          Result: value_list_configured = true
  │          Stored in: HANA Working Memory
  │
  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  │  CODE-BASED STEP (Step 4)
  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  │
  ├──[8]──▶ SAP AI CORE  (LLM: Code Generation)
  │          Input: rule_type=ValidationRule, condition="amount>100000 AND tier=Bronze"
  │          Output: generated validation rule code:
  │
  │            IF SalesOrder-CustomerTier = 'BRNZ'
  │               AND SalesOrder-NetAmount > 100000
  │            THEN
  │               RAISE_ERROR 'Bronze tier orders cannot exceed $100,000'
  │            END IF
  │
  │          Stored in: HANA Working Memory (generated_code{rule_01})
  │
  ├──[9]──▶ HUMAN-IN-THE-LOOP GATEWAY  ← CODE REVIEW CHECKPOINT
  │          Joule displays generated code in chat panel:
  │            "Generated validation rule — please review before deployment:
  │             [code shown above]
  │             Deploy / Edit / Cancel?"
  │          User reviews and approves
  │          Stored in: AI Launchpad (code_review_approval_events)
  │
  ├──[10]─▶ CUSTOM LOGIC AGENT  (Code-Based)
  │          → SAP Integration Suite → S/4HANA Custom Logic API (F1398)
  │          Action: deploy_validation_rule(
  │                    entity: SalesOrder,
  │                    trigger: BeforeSave,
  │                    code:    generated_code{rule_01}
  │                  )
  │          Result: rule_id = VR_TIER_001, status = Active
  │          Stored in: HANA Working Memory (rule_ids{vr: VR_TIER_001})
  │          Logged in: SAP AI Launchpad
  │
  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  │  VERIFICATION (Step 5)
  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  │
  ├──[11]─▶ VALIDATION AGENT
  │          → SAP Integration Suite → S/4HANA [read-only checks]
  │          check_field_visible(SalesOrder, YYCUSTOMER_TIER)    → ✅
  │          check_value_list_populated(YYCUSTOMER_TIER)         → ✅
  │          test_business_rule(VR_TIER_001,
  │            input={tier:Bronze, amount:120000}) → error raised  → ✅
  │          test_business_rule(VR_TIER_001,
  │            input={tier:Gold,   amount:120000}) → order allowed → ✅
  │          Stored in: HANA Tenant Context (extension_history updated)
  │
  ├──[12]─▶ HUMAN-IN-THE-LOOP GATEWAY
  │          Joule displays summary:
  │            "✅ Customer Tier field is live on Sales Order screen.
  │             ✅ Dropdown values Gold / Silver / Bronze are available.
  │             ✅ Blocking rule active: Bronze + >$100K orders are rejected.
  │             Confirm or Rollback?"
  │          User confirms
  │          Stored in: AI Launchpad + HANA Tenant Context
  │
  └──[13]─▶ HANA WORKING MEMORY cleared (session ended)
             AI Launchpad retains 90-day audit log
```

### Key Distinction: Content vs. Code Steps

| Step | Agent Type | What Happened | Human Approval? |
|---|---|---|---|
| 1 — Create field | Content-Based | API call to create field metadata | Plan approval only |
| 2 — Add to screen | Content-Based | API call to configure UI layout | Plan approval only |
| 3 — Set value list | Content-Based | API call to define dropdown entries | Plan approval only |
| 4 — Generate rule | Code-Based | LLM wrote validation logic | **Yes — code review required** |
| 5 — Deploy rule | Code-Based | API call deployed generated code to SAP | After code review |
| 6 — Verify | Validation | Read-only checks on all changes | Final confirm |

---

## Components to Be Replaced

> This section documents which SAP AI components are **transitional placeholders** and what they will be replaced with as the platform matures.

### Replacement Roadmap

| Current Component | Status | Replacement | When | Reason |
|---|---|---|---|---|
| **Azure OpenAI (GPT-4o)** via SAP AI Core | ⚠️ Transitional | SAP Foundation Models (hosted natively in SAP AI Core) | Phase 4 (Month 10–12) | Eliminate external LLM dependency; better data sovereignty, SAP-domain-tuned models |
| **HANA Vector Engine** (manual RAG) | ⚠️ Transitional | SAP Knowledge Graph on HANA Cloud (structured + semantic) | Phase 4 (Month 10–12) | Graph-based domain reasoning outperforms flat vector search for SAP BO relationships |
| **Manual Tool Registry** (custom BTP service) | ⚠️ Transitional | SAP API Business Hub Enterprise (auto-registration) | Phase 3 (Month 7–9) | Automated tool discovery from API catalog; no manual schema maintenance |
| **Current Joule** (chat copilot only) | ⚠️ Transitional | Agentic Joule (autonomous multi-step agent) | Phase 1–2 | Current Joule responds to single prompts; agentic version pursues goals across multiple steps autonomously |
| **BTP Cloud Foundry microservices** (Specialist Agents) | ⚠️ Transitional | SAP AI Agent Framework (native BTP agent runtime, GA TBD) | Phase 5 | Standardized SAP agent runtime replaces custom microservices |
| **Custom Human-in-the-Loop Gateway** | ⚠️ Transitional | Joule native approval flows (SAP-standard HITL framework) | Phase 3 | SAP will provide standard approval flow patterns within Joule |
| **Static extension templates** | ⚠️ Transitional | Extension Marketplace (community + SAP-curated templates) | Phase 5 | Community-contributed templates with agent-executable deployment |

### Visual: Current vs. Future Component State

```
TODAY (Transitional)                    FUTURE (Target)
─────────────────────                   ──────────────────────────────────

Azure OpenAI (GPT-4o)              →    SAP Foundation Model
via SAP AI Core                         (domain-tuned, hosted in AI Core,
                                         full data sovereignty)

HANA Vector Engine                 →    SAP Knowledge Graph on HANA Cloud
(flat vector search)                    (structured BO relationships +
                                         semantic retrieval)

Manual Tool Registry               →    SAP API Business Hub Enterprise
(custom BTP service,                    (auto-registration, versioned,
 manually maintained)                    lifecycle-managed)

Joule (chat copilot)               →    Agentic Joule
(single-turn responses)                 (autonomous goal-pursuing agent,
                                         multi-step, self-correcting)

Custom BTP microservices           →    SAP AI Agent Framework
(Specialist Agents)                     (native BTP agent runtime,
                                         standardized agent contracts)

Custom HITL Gateway                →    Joule Native Approval Flows
(custom BTP service)                    (SAP-standard, embedded in Joule)
```

### Why These Components Are Transitional

**1. Azure OpenAI → SAP Foundation Models**

SAP is developing domain-specific foundation models trained on SAP business data, API schemas, and enterprise patterns. These will replace the dependency on external LLMs, providing:
- Better accuracy on SAP-specific reasoning tasks (entity recognition, API selection)
- Data sovereignty (no customer data leaves SAP's infrastructure)
- Lower latency (co-located with SAP HANA Cloud)

**2. HANA Vector Engine → SAP Knowledge Graph**

SAP Business Objects have rich relationships (e.g., SalesQuote → SalesOrder → Delivery → Billing, with field-level inheritance rules). A knowledge graph represents these relationships structurally, enabling the agent to reason about paths and dependencies more reliably than pure vector similarity search.

**3. Manual Tool Registry → API Business Hub Enterprise**

Today, every SAP API must be manually registered in the Tool Registry with hand-authored schemas. SAP API Business Hub Enterprise will auto-discover and register new APIs as they are published, keeping the tool catalog in sync with SAP releases automatically.

**4. Chat-only Joule → Agentic Joule**

Current Joule is a conversational copilot: it responds to one question at a time. The target is Agentic Joule, which can autonomously pursue multi-step goals, delegate to specialist agents, observe results, and self-correct — reducing the need for human step-by-step guidance.

---

## Component Roadmap by Phase

| Phase | Months | Components Active | Components Replaced |
|---|---|---|---|
| **Phase 1** — Agent Foundation | 1–3 | Joule (chat), SAP AI Core (Azure OpenAI), HANA Working Memory, Tool Registry v1 (manual), SC V2 Agent, HITL Gateway v1 | — |
| **Phase 2** — S/4HANA Agent | 4–6 | + S/4HANA Agent, Tool Registry v2 (S/4HANA tools added), HANA Vector Engine (RAG v1) | — |
| **Phase 3** — Multi-Agent | 7–9 | + Portal Agent, Validation Agent, Tool Registry → API Business Hub integration begins | Manual Tool Registry (partially) |
| **Phase 4** — Intelligence | 10–12 | + SAP Knowledge Graph, SAP Foundation Model (pilot), Tenant Context store, AI Launchpad dashboard | Azure OpenAI (pilot replacement), HANA Vector Engine (partially) |
| **Phase 5** — Ecosystem | 13–18 | + SAP AI Agent Framework, Additional Agents (Service Cloud, Commerce), Extension Marketplace, Agentic Joule GA | Custom BTP microservices → SAP Agent Framework, Custom HITL Gateway → Joule native |

---

## Success Metrics per Component

| Component | Key Metric | Target |
|---|---|---|
| **Joule (Orchestrator)** | Correct scenario classification rate | ≥ 95% |
| **SAP AI Core (LLM)** | Plan generation accuracy (correct steps, correct order) | ≥ 95% |
| **SAP AI Core (LLM)** | Hallucination rate (unsupported APIs or entities proposed) | < 1% |
| **HANA Vector Engine (RAG)** | Relevant document retrieval precision@5 | ≥ 90% |
| **Tool Registry** | Correct tool selected for each plan step | ≥ 98% |
| **Specialist Agents** | First-attempt API success rate | ≥ 95% |
| **Validation Agent** | Correct validation outcome (no false positives/negatives) | ≥ 99% |
| **HITL Gateway** | Plan approval turnaround time (user response) | < 2 min |
| **SAP Integration Suite** | API call latency (p95) | < 3 sec per call |
| **HANA Working Memory** | Task state read/write latency | < 100ms |
| **SAP AI Launchpad** | Audit log completeness (all agent actions captured) | 100% |
| **End-to-End** | Time to active extension (Scenario 3, cross-app) | < 15 min |
| **End-to-End** | Human interactions required per extension | ≤ 3 |

---

*Document version: 3.0 — SAP AI Component Architecture for Product Management*
*Last updated: 2026-03-18*
*Author: AI Architecture Team*
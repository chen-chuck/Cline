# SAP Business Suite — Extension Approach

## Executive Summary

SAP Business Suite applications — **SAP S/4HANA Cloud**, **SAP Sales Cloud**, **SAP SuccessFactors**, **SAP Ariba**, **SAP Fieldglass**, and others — are designed as **clean-core** systems where the standard codebase remains unmodified. All customer-specific enhancements are implemented through well-defined **extensibility channels** that preserve upgradeability, ensure lifecycle stability, and maintain cloud SLA compliance.

This document outlines the extension approaches available across the SAP Business Suite landscape, when to use each, and how they interconnect through the **SAP Business Technology Platform (SAP BTP)**.

---

## Table of Contents

1. [The Clean Core Principle](#1-the-clean-core-principle)
2. [Extension Categories — The Three Pillars](#2-extension-categories--the-three-pillars)
3. [In-App Extensions (Tier 1)](#3-in-app-extensions-tier-1)
4. [Side-by-Side Extensions on SAP BTP (Tier 2)](#4-side-by-side-extensions-on-sap-btp-tier-2)
5. [Process Extensions via Integration (Tier 3)](#5-process-extensions-via-integration-tier-3)
6. [Cross-Application Field Extension](#6-cross-application-field-extension)
7. [Extension Technologies & Tools Reference](#7-extension-technologies--tools-reference)
8. [Decision Framework — Which Approach to Use](#8-decision-framework--which-approach-to-use)
9. [Extension Lifecycle Management](#9-extension-lifecycle-management)
10. [Governance & Best Practices](#10-governance--best-practices)
11. [SAP Application-Specific Extension Points](#11-sap-application-specific-extension-points)
12. [References & Related Documents](#12-references--related-documents)

---

## 1. The Clean Core Principle

### What is Clean Core?

**Clean Core** is SAP's strategic mandate for cloud-based Business Suite applications. It means:

| Principle | Description |
|---|---|
| **No modification of standard code** | Customers do not alter SAP-delivered source code, database tables, or UI components directly |
| **Extensions are decoupled** | All customizations use published APIs, extension points, and event interfaces |
| **Upgradeability is guaranteed** | SAP can deliver quarterly innovations and patches without breaking customer-specific functionality |
| **Lifecycle separation** | SAP manages the application lifecycle; customers manage the extension lifecycle independently |

### Why Clean Core Matters

```
Traditional ERP (ECC)                    Cloud ERP (S/4HANA Cloud)
┌─────────────────────────┐              ┌─────────────────────────┐
│ SAP Standard Code       │              │ SAP Standard Code       │
│ ┌─────────────────────┐ │              │ (untouched)             │
│ │ Customer ABAP Mods  │ │              └──────────┬──────────────┘
│ │ Custom Tables        │ │                         │
│ │ User Exits           │ │              Published APIs & Events
│ │ BAdIs                │ │                         │
│ └─────────────────────┘ │              ┌──────────▼──────────────┐
│ (Intertwined — upgrade  │              │ Customer Extensions     │
│  risk at every release) │              │ (In-App or Side-by-Side)│
└─────────────────────────┘              │ (Decoupled — upgrade    │
                                         │  safe by design)        │
                                         └─────────────────────────┘
```

### Clean Core Compliance Tiers

| Tier | Description | Upgrade Impact | Example |
|---|---|---|---|
| **Tier 1 — Key User** | Configuration-based extensions using built-in tools (no code) | ✅ Fully upgrade-safe | Custom fields, business rules, screen adaptation |
| **Tier 2 — Developer** | Code-based extensions using released APIs and extension points | ✅ Upgrade-safe (API-contract-bound) | ABAP Cloud (RAP), custom CDS views, BAdI implementations |
| **Tier 3 — Side-by-Side** | Standalone apps/services on SAP BTP that integrate via APIs/events | ✅ Fully decoupled | CAP applications, SAP Build Apps, custom microservices |

---

## 2. Extension Categories — The Three Pillars

SAP Business Suite extensibility is organized into **three pillars**, each addressing different complexity levels and use cases:

```
                    ┌──────────────────────────────────┐
                    │     SAP Business Suite App       │
                    │  (S/4HANA, Sales Cloud, SF, etc.)│
                    └──────────┬───────────────────────┘
                               │
            ┌──────────────────┼──────────────────────┐
            │                  │                      │
     ┌──────▼──────┐   ┌──────▼──────┐   ┌───────────▼───────────┐
     │  IN-APP     │   │ SIDE-BY-    │   │ PROCESS EXTENSION     │
     │ EXTENSION   │   │ SIDE on BTP │   │ (Integration-Based)   │
     │             │   │             │   │                       │
     │ • Custom    │   │ • CAP Apps  │   │ • Event-driven flows  │
     │   Fields    │   │ • SAP Build │   │ • API orchestration   │
     │ • Business  │   │ • Custom    │   │ • Workflow extensions  │
     │   Rules     │   │   Fiori UI  │   │ • Cross-app processes │
     │ • Screen    │   │ • Microsvcs │   │ • Integration Suite   │
     │   Adaptation│   │ • AI / ML   │   │ • Event Mesh          │
     └─────────────┘   └─────────────┘   └───────────────────────┘
           │                  │                      │
           └──────────────────┼──────────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │   SAP Business    │
                    │   Technology      │
                    │   Platform (BTP)  │
                    └───────────────────┘
```

| Pillar | Complexity | Persona | Use Case | Upgrade Risk |
|---|---|---|---|---|
| **In-App Extension** | Low–Medium | Key User / Business Analyst | Custom fields, validation rules, screen layouts, workflows | ✅ None |
| **Side-by-Side on BTP** | Medium–High | Developer / Architect | New UIs, standalone services, AI/ML integration, complex logic | ✅ None (decoupled) |
| **Process Extension** | Medium–High | Integration Specialist / Developer | Cross-system process orchestration, event-driven automation | ✅ None (API/event-bound) |

---

## 3. In-App Extensions (Tier 1)

### Overview

In-app extensions are built **within** the SAP application itself using the application's native extensibility framework. They require no external development environment and are typically created by **key users** (business power users) or **administrators**.

### 3.1 Custom Fields

Custom fields add new data attributes to standard business objects (e.g., Sales Order, Business Partner, Sales Quote, Employee).

| Capability | Description |
|---|---|
| **Where** | Defined within the application (e.g., S/4HANA Custom Fields tile, Sales Cloud Extensibility) |
| **Field Types** | Text, Number, Amount, Date, Checkbox, Dropdown, Multi-Select, Lookup, Calculated |
| **Scope** | Header-level and Item-level fields on supported business objects |
| **Cross-App** | Fields can be mapped to successor systems via the Extensibility Portal |
| **API Exposure** | Custom fields are automatically available in OData APIs |
| **Reporting** | Must be explicitly added to analytical data sources (not automatic) |

> 📖 **Deep Dive:** See [Sales Quote Custom Fields](./Sales_Quote_Custom_Fields.md) for a comprehensive example of 108+ custom fields organized across 12 functional categories for SAP Sales Cloud.

#### Supported Business Objects (Examples)

| Application | Business Object | Header Extension | Item Extension |
|---|---|---|---|
| **SAP S/4HANA Cloud** | Sales Order | ✅ | ✅ |
| **SAP S/4HANA Cloud** | Purchase Order | ✅ | ✅ |
| **SAP S/4HANA Cloud** | Business Partner | ✅ | — |
| **SAP S/4HANA Cloud** | Material Master | ✅ | — |
| **SAP S/4HANA Cloud** | Outbound Delivery | ✅ | ✅ |
| **SAP S/4HANA Cloud** | Billing Document | ✅ | ✅ |
| **SAP Sales Cloud** | Account | ✅ | — |
| **SAP Sales Cloud** | Opportunity | ✅ | ✅ |
| **SAP Sales Cloud** | Sales Quote | ✅ | ✅ |
| **SAP Sales Cloud** | Lead | ✅ | — |
| **SAP SuccessFactors** | Employee | ✅ | — |
| **SAP SuccessFactors** | Position | ✅ | — |

### 3.2 Custom Business Logic

Business logic extensions allow rule-based automation without custom code.

| Type | Description | Example |
|---|---|---|
| **Determination Rules** | Auto-populate field values based on conditions | Default Payment Terms from Customer Master |
| **Validation Rules** | Enforce data quality constraints | Block quote submission if margin < 20% |
| **Conditional Mandatory** | Make fields required based on context | Require License Type when Product Category = "SaaS" |
| **Cross-Field Calculations** | Derive values from other fields | Calculated Margin % = (Sell Price - Cost) / Sell Price |
| **Conditional Approval** | Trigger approvals based on business thresholds | Require VP approval for discounts > 25% |

### 3.3 Screen Adaptation & UI Configuration

| Capability | Description |
|---|---|
| **Field Visibility** | Show/hide fields based on business context (e.g., Quote Type) |
| **Section Grouping** | Organize custom fields into logical UI sections |
| **Field Ordering** | Reorder fields within sections |
| **Read-Only Rules** | Make fields read-only based on document status or role |
| **Embedded Views** | Embed related object views within a business object screen |

### 3.4 Custom Workflows

| Application | Workflow Tool | Capabilities |
|---|---|---|
| **SAP S/4HANA Cloud** | SAP Build Process Automation (embedded) | Multi-step approval, parallel approvals, conditional routing |
| **SAP Sales Cloud** | Workflow Rules (built-in) | Approval workflows, notifications, field updates on status change |
| **SAP SuccessFactors** | Business Rules Engine | Compensation calculations, eligibility rules, approval chains |

### 3.5 Key User Extensibility — S/4HANA Cloud Specifics

SAP S/4HANA Cloud Public Edition provides a rich **Key User Extensibility** framework:

| Feature | Description | Fiori App |
|---|---|---|
| **Custom Fields** | Add fields to business objects | *Custom Fields* (F1481) |
| **Custom Logic** | ABAP Cloud logic snippets attached to extension points | *Custom Logic* (F1398) |
| **Custom CDS Views** | Create analytical views combining standard + custom fields | *Custom CDS Views* (F2170) |
| **Custom Business Objects** | Define entirely new data entities with UI and API | *Custom Business Objects* (F1366) |
| **Custom Communication Scenarios** | Expose/consume APIs for integration | *Communication Arrangements* (F0232) |
| **Custom Analytical Queries** | Build reports combining standard and custom data | *Custom Analytical Queries* (F2723) |

---

## 4. Side-by-Side Extensions on SAP BTP (Tier 2)

### Overview

Side-by-side extensions are **standalone applications or services** deployed on SAP Business Technology Platform (BTP) that integrate with SAP Business Suite applications through published APIs and events. They run in their own runtime environment, maintain their own data store (if needed), and are fully decoupled from the core application lifecycle.

### When to Use Side-by-Side

| Scenario | Why Side-by-Side? |
|---|---|
| Custom UI not possible with standard Fiori | Need for non-standard UX patterns, multi-system mashups |
| Complex business logic beyond rules engine | Algorithmic calculations, ML-based predictions, optimization |
| New data entities not supported in-app | Net-new business objects with custom relationships |
| External system integration with transformation | ETL, data enrichment, protocol conversion |
| Mobile or Progressive Web Apps | Custom mobile experiences beyond standard SAP Mobile |
| AI / Machine Learning scenarios | Predictive maintenance, intelligent routing, NLP processing |

### 4.1 SAP Cloud Application Programming Model (CAP)

**CAP** is SAP's recommended framework for building side-by-side extensions.

| Aspect | Detail |
|---|---|
| **Runtime** | Node.js or Java on SAP BTP (Cloud Foundry or Kyma) |
| **Data Model** | CDS (Core Data Services) for domain modeling |
| **Service Layer** | Auto-generated OData V4 services from CDS models |
| **Database** | SAP HANA Cloud, PostgreSQL (on BTP) |
| **UI** | SAP Fiori Elements (auto-generated) or custom SAPUI5/React |
| **Authentication** | SAP BTP XSUAA / IAS (integrated with SAP IDP) |
| **Integration** | SAP BTP Destination Service → SAP applications |

#### CAP Extension Architecture

```
┌─────────────────────────────────────────────────────┐
│                    SAP BTP                          │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │           CAP Application                     │   │
│  │                                               │   │
│  │  ┌─────────┐  ┌──────────┐  ┌─────────────┐  │   │
│  │  │ CDS     │  │ Service  │  │ Event       │  │   │
│  │  │ Domain  │  │ Layer    │  │ Handlers    │  │   │
│  │  │ Model   │  │ (OData)  │  │             │  │   │
│  │  └────┬────┘  └─────┬────┘  └──────┬──────┘  │   │
│  │       │             │              │          │   │
│  │  ┌────▼─────────────▼──────────────▼──────┐   │   │
│  │  │          HANA Cloud / PostgreSQL        │   │   │
│  │  └────────────────────────────────────────┘   │   │
│  └──────────────────┬───────────────────────────┘   │
│                     │                               │
│         SAP BTP Destination Service                 │
│                     │                               │
└─────────────────────┼───────────────────────────────┘
                      │ (APIs / Events)
        ┌─────────────┼─────────────────┐
        │             │                 │
  ┌─────▼─────┐ ┌────▼──────┐ ┌────────▼───────┐
  │ S/4HANA   │ │ Sales     │ │ SuccessFactors │
  │ Cloud     │ │ Cloud     │ │                │
  └───────────┘ └───────────┘ └────────────────┘
```

### 4.2 SAP Build Apps (Low-Code/No-Code)

| Aspect | Detail |
|---|---|
| **Persona** | Citizen Developer / Business Analyst |
| **Approach** | Visual drag-and-drop app builder |
| **Backend** | Visual Cloud Functions or CAP backend |
| **Integration** | BTP Destination Service, pre-built SAP connectors |
| **Deployment** | Web apps, Progressive Web Apps (PWA), mobile |
| **Use Case** | Approval dashboards, data collection apps, process cockpits |

### 4.3 SAP Build Process Automation

| Aspect | Detail |
|---|---|
| **Persona** | Business Analyst / Process Owner |
| **Approach** | Visual process builder with decision tables and RPA bots |
| **Triggers** | API calls, scheduled events, SAP Event Mesh events |
| **Actions** | Call SAP APIs, send notifications, update records, RPA automation |
| **Use Case** | Multi-system approval workflows, exception handling, automated data reconciliation |

### 4.4 Custom Fiori Applications

| Aspect | Detail |
|---|---|
| **Framework** | SAPUI5 / SAP Fiori Elements |
| **Deployment** | SAP BTP (HTML5 Application Repository) |
| **Launchpad** | SAP Build Work Zone (central entry point) |
| **Backend** | CAP service, direct OData from SAP systems, or BTP API Management |
| **Use Case** | Custom analytical dashboards, cross-system process views, specialized data entry |

---

## 5. Process Extensions via Integration (Tier 3)

### Overview

Process extensions connect multiple SAP and non-SAP systems to implement cross-application business processes. They don't modify any single system — instead, they **orchestrate** interactions between systems.

### 5.1 SAP Integration Suite

The central integration platform for all SAP process extensions:

| Component | Purpose |
|---|---|
| **Cloud Integration** | Message-based integration (A2A, B2B, API-to-API) |
| **API Management** | API gateway, throttling, monetization, developer portal |
| **Integration Advisor** | AI-assisted message mapping and B2B standard compliance |
| **Open Connectors** | Pre-built connectors for 170+ non-SAP systems |
| **Integration Assessment** | Assess and recommend integration patterns for your landscape |
| **Migration Assessment** | Evaluate migration from SAP Process Integration / Process Orchestration |

### 5.2 SAP Event Mesh / SAP Advanced Event Mesh

Event-driven architecture for real-time, loosely-coupled process extensions:

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────┐
│ SAP S/4HANA │──event──▶│  SAP Event Mesh  │──event──▶│ Custom App  │
│  (Publisher) │         │  (Broker)        │         │ on BTP      │
└─────────────┘         └──────┬───────────┘         └─────────────┘
                               │
                        ┌──────▼───────────┐
                        │ SAP Integration  │
                        │ Suite            │
                        │ (Subscriber)     │
                        └──────────────────┘
```

| Concept | Description |
|---|---|
| **Business Events** | SAP applications emit events when business objects change (e.g., "Sales Order Created") |
| **Event Topics** | Hierarchical topic structure (e.g., `sap/s4/beh/salesorder/v1/SalesOrder/Created/v1`) |
| **Subscribers** | BTP apps, Integration Suite flows, or external systems consume events |
| **Decoupling** | Publisher and subscriber don't know about each other — the broker routes events |

#### Common Event-Driven Extension Patterns

| Pattern | Example |
|---|---|
| **Notify** | S/4HANA emits "Sales Order Created" → Event Mesh → Slack/Teams notification |
| **Synchronize** | Sales Cloud emits "Opportunity Won" → Event Mesh → S/4HANA creates Sales Order |
| **Validate** | S/4HANA emits "Purchase Order Created" → Event Mesh → Compliance service validates → Approves/rejects via API callback |
| **Enrich** | Sales Cloud emits "Lead Created" → Event Mesh → ML service enriches lead score → Updates Lead via API |
| **Archive** | Any app emits change events → Event Mesh → Data lake ingestion for historical analytics |

### 5.3 Pre-Built Integration Content

SAP provides **pre-built integration packages** on the SAP Business Accelerator Hub and within Integration Suite:

| Package Category | Examples |
|---|---|
| **SAP-to-SAP** | S/4HANA ↔ Sales Cloud, S/4HANA ↔ SuccessFactors, S/4HANA ↔ Ariba |
| **SAP-to-Third-Party** | S/4HANA ↔ Salesforce, S/4HANA ↔ Workday, S/4HANA ↔ ServiceNow |
| **B2B/EDI** | EDIFACT, X12, cXML, IDoc-to-EDI conversion |
| **Industry-Specific** | Automotive (VDA), Retail (GS1), Life Sciences (IDMP) |

---

## 6. Cross-Application Field Extension

### Overview

A critical extension pattern in the SAP landscape is extending custom fields **across application boundaries** — for example, adding a field in SAP Sales Cloud that automatically flows to SAP S/4HANA Cloud when a quote converts to a sales order.

This is managed through the **SAP Extensibility Portal**, which serves as the central control plane for cross-app field extensions.

### Architecture

```
┌──────────────────────┐                    ┌──────────────────────┐
│   SAP Sales Cloud    │                    │  SAP S/4HANA Cloud   │
│                      │                    │                      │
│  Sales Quote         │   Extensibility    │  Sales Order         │
│  ┌────────────────┐  │     Portal         │  ┌────────────────┐  │
│  │ Custom Field:  │──┼────────────────────┼─▶│ Mapped Field:  │  │
│  │ Account        │  │   (orchestrates    │  │ Account        │  │
│  │ Fulfillment    │  │    creation +      │  │ Fulfillment    │  │
│  └────────────────┘  │    mapping)        │  └────────────────┘  │
│                      │                    │                      │
│  Key User            │                    │  Custom Fields       │
│  Extensibility API   │                    │  API (OData V4)      │
│  (OData V2)          │                    │                      │
└──────────────────────┘                    └──────────────────────┘
```

### Key Capabilities

| Capability | Description |
|---|---|
| **Single Extension Project** | One project can contain multiple fields across multiple systems |
| **Successor Mapping** | Source fields in App A automatically map to target entities in App B |
| **Value Synchronization** | Dropdown value lists are kept in sync across source and successor systems |
| **Document Flow Propagation** | Fields can be configured to propagate across the full document lifecycle (Quote → Order → Delivery → Invoice) |
| **Bi-directional Awareness** | The Extensibility Portal knows which fields exist in which systems and their mapping relationships |

### Supported Cross-App Flows

| Source Application | Source Entity | Successor Application | Successor Entity |
|---|---|---|---|
| SAP Sales Cloud | Sales Quote (Header) | SAP S/4HANA Cloud | Sales Order (Header) |
| SAP Sales Cloud | Sales Quote (Item) | SAP S/4HANA Cloud | Sales Order (Item) |
| SAP Sales Cloud | Account | SAP S/4HANA Cloud | Business Partner |
| SAP Sales Cloud | Opportunity | SAP S/4HANA Cloud | Sales Order |
| SAP S/4HANA Cloud | Sales Order (Header) | SAP S/4HANA Cloud | Outbound Delivery (Header) |
| SAP S/4HANA Cloud | Sales Order (Header) | SAP S/4HANA Cloud | Billing Document (Header) |
| SAP S/4HANA Cloud | Purchase Requisition | SAP S/4HANA Cloud | Purchase Order |
| SAP S/4HANA Cloud | Sales Order (Item) | SAP S/4HANA Cloud | Outbound Delivery (Item) |

> 📖 **Deep Dive:** See [Cross-Application Field Extension Flow](./Cross_Application_Field_Extension_Flow.md) for the detailed agent-driven (Joule) flow that automates cross-app field creation and mapping in ~3 user interactions.

> 📖 **Practical Example:** See [Sales Quote Custom Fields](./Sales_Quote_Custom_Fields.md) for 10 end-to-end test scenarios covering the top customer pain points in cross-application field extension.

---

## 7. Extension Technologies & Tools Reference

### Development Tools

| Tool | Purpose | Persona |
|---|---|---|
| **SAP Extensibility Portal** | Cross-app field extension management | Key User / Admin |
| **Custom Fields & Logic App** (S/4HANA) | In-app custom fields, logic, CDS views, business objects | Key User |
| **SAP Business Application Studio** | Cloud-based IDE for CAP, Fiori, ABAP Cloud development | Developer |
| **SAP Build Apps** | Low-code/no-code application builder | Citizen Developer |
| **SAP Build Process Automation** | Visual workflow and RPA builder | Business Analyst |
| **SAP Build Work Zone** | Central launchpad for Fiori and custom apps | Admin / UX Designer |
| **ABAP Development Tools (ADT)** | Eclipse-based IDE for ABAP Cloud development | ABAP Developer |
| **SAP Integration Suite** | Integration flow design and monitoring | Integration Specialist |

### Programming Models & Frameworks

| Technology | Use Case | Runtime |
|---|---|---|
| **SAP Cloud Application Programming Model (CAP)** | Full-stack application development | Node.js / Java on BTP |
| **ABAP Cloud (RAP)** | In-app business logic, custom APIs, CDS views in S/4HANA | ABAP Environment (embedded or standalone) |
| **SAPUI5 / Fiori Elements** | Frontend UI development | Browser (HTML5) |
| **SAP HANA Cloud** | Database, spatial, graph, multi-model | SAP BTP |
| **SAP AI Core / AI Foundation** | ML model training and serving | SAP BTP |

### APIs & Protocols

| API Style | Used By | Protocol | Example |
|---|---|---|---|
| **OData V2** | SAP Sales Cloud, older S/4HANA APIs | REST + Atom/JSON | Key User Extensibility API |
| **OData V4** | SAP S/4HANA Cloud (modern APIs) | REST + JSON | Custom Fields API, Sales Order API |
| **RAP-based APIs** | S/4HANA Cloud Developer Extensibility | OData V4 (CDS-based) | Custom Business Object APIs |
| **REST** | SAP BTP services, Extensibility Portal | JSON over HTTPS | Extensibility Portal REST API |
| **SOAP** | Legacy integrations, B2B | XML | Some S/4HANA inbound services |
| **Events (CloudEvents)** | SAP Event Mesh, cross-app eventing | CloudEvents 1.0 | Business Object change events |
| **RFC/BAPI** | On-premise S/4HANA (not recommended for cloud) | SAP proprietary | Legacy function modules |

---

## 8. Decision Framework — Which Approach to Use

### Decision Tree

```
                        ┌─────────────────────────┐
                        │ What do you need to do? │
                        └────────────┬────────────┘
                                     │
                    ┌────────────────┼────────────────┐
                    │                │                │
            ┌───────▼──────┐ ┌──────▼───────┐ ┌──────▼──────────┐
            │ Add data     │ │ Add business │ │ Build new       │
            │ fields to    │ │ process or   │ │ app / service / │
            │ existing     │ │ workflow     │ │ complex logic   │
            │ objects      │ │              │ │                 │
            └───────┬──────┘ └──────┬───────┘ └──────┬──────────┘
                    │               │                │
            ┌───────▼──────┐ ┌──────▼───────┐ ┌──────▼──────────┐
            │ IN-APP       │ │ Does it      │ │ SIDE-BY-SIDE    │
            │ Custom       │ │ span multiple│ │ on SAP BTP      │
            │ Fields       │ │ systems?     │ │                 │
            │ (Tier 1)     │ │              │ │ CAP, SAP Build, │
            └──────────────┘ └──────┬───────┘ │ Custom Fiori    │
                                    │         └─────────────────┘
                            ┌───────┼───────┐
                            │               │
                     ┌──────▼──────┐ ┌──────▼──────────┐
                     │ Single      │ │ Multi-system     │
                     │ system      │ │                  │
                     │             │ │ PROCESS          │
                     │ IN-APP      │ │ EXTENSION        │
                     │ Workflow    │ │ (Integration     │
                     │ Rules       │ │  Suite + Events) │
                     └─────────────┘ └─────────────────┘
```

### Comparison Matrix

| Criterion | In-App Extension | Side-by-Side (BTP) | Process Extension |
|---|---|---|---|
| **Complexity** | Low | Medium–High | Medium–High |
| **Development Effort** | Hours–Days | Days–Weeks | Days–Weeks |
| **Persona** | Key User / Admin | Developer | Developer / Integration Specialist |
| **Custom UI** | Limited (screen adaptation) | Full flexibility | N/A (orchestration only) |
| **Custom Data Model** | Limited (custom fields, custom BOs) | Full flexibility | N/A |
| **Cross-System** | Via Extensibility Portal (fields only) | Via APIs/Events | Full cross-system orchestration |
| **Real-Time Events** | Limited | Full (Event Mesh) | Full (Event Mesh + Integration Suite) |
| **AI / ML** | ❌ | ✅ (SAP AI Core) | ✅ (via BTP services) |
| **Lifecycle** | Managed within the app | Independent on BTP | Independent (integration flows) |
| **Cost** | Included in app license | BTP consumption-based | BTP / Integration Suite license |

### Quick Decision Guide

| If you need to... | Use this approach |
|---|---|
| Add a custom dropdown to a Sales Order | **In-App** — Custom Fields |
| Enforce a discount approval above 25% | **In-App** — Business Rules + Workflow |
| Show/hide fields based on document type | **In-App** — Screen Adaptation |
| Propagate a field from Quote to Invoice | **In-App** — Cross-App Field Extension (Extensibility Portal) |
| Build a custom approval dashboard combining data from 3 SAP apps | **Side-by-Side** — CAP app on BTP |
| Send a Slack notification when a high-value order is created | **Process Extension** — Event Mesh + Integration Suite |
| Train an ML model to predict delivery delays | **Side-by-Side** — SAP AI Core on BTP |
| Implement a custom pricing algorithm not available in standard | **Side-by-Side** — CAP service or ABAP Cloud BAdI |
| Automate vendor onboarding across Ariba, S/4HANA, and a third-party system | **Process Extension** — SAP Build Process Automation + Integration Suite |
| Create a mobile app for warehouse workers with barcode scanning | **Side-by-Side** — SAP Build Apps or custom SAPUI5 |

---

## 9. Extension Lifecycle Management

### Extension States

```
    ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
    │  DRAFT   │────▶│  ACTIVE  │────▶│DEPRECATED│────▶│ DELETED  │
    │          │     │          │     │(Hidden)  │     │          │
    └──────────┘     └──────────┘     └──────────┘     └──────────┘
         │                │                │
         │                │                │
    No impact on      Live in prod,    Hidden from UI,
    users; testing    data flowing,    read-only,
    only              APIs active      data preserved
```

### Lifecycle Actions

| Action | Description | Reversible? | Data Impact |
|---|---|---|---|
| **Create (Draft)** | Extension defined but not active | ✅ Can be deleted | No production data |
| **Activate** | Extension goes live — fields visible, APIs active, mappings enabled | ✅ Can be deprecated | Production data begins accumulating |
| **Deprecate (Hide)** | Field hidden from UI, set to read-only, removed from templates | ✅ Can be reactivated | ✅ Data preserved |
| **Delete** | Permanently remove the extension | ❌ Irreversible | ⚠️ Data lost in source system |

### Transport & Promotion

| Application | Transport Mechanism |
|---|---|
| **SAP S/4HANA Cloud** | Software Collections (transported via Central Business Configuration) |
| **SAP Sales Cloud** | Adapt → Transport to Test/Prod (built-in transport) |
| **SAP BTP (CAP apps)** | CI/CD pipeline (SAP Continuous Integration & Delivery service) |
| **SAP Integration Suite** | Integration package transport (Export/Import or CI/CD) |

### Version Management

| Best Practice | Description |
|---|---|
| **Extension naming convention** | `PROJ-EXT-<YYYYMMDD>-<NNN>` for traceability |
| **Change documentation** | Document every field addition, modification, and deprecation |
| **Test before activate** | Always test extensions in a sandbox/test tenant before production |
| **Regression testing** | After SAP quarterly updates, validate that extensions still function |
| **Extensibility limit monitoring** | Track usage against per-tenant extensibility limits |

---

## 10. Governance & Best Practices

### Extension Governance Model

| Governance Area | Recommendation |
|---|---|
| **Ownership** | Assign an **Extension Owner** for each extension project — responsible for lifecycle, testing, and documentation |
| **Approval Process** | All production extensions should go through a lightweight approval (business justification + technical review) |
| **Naming Standards** | Use consistent prefixes (`ZZ_` for custom fields, `ZEXT_` for extension projects) |
| **Documentation** | Maintain an extension catalog documenting all active extensions, their purpose, and their cross-app mappings |
| **Periodic Review** | Quarterly review of all extensions — identify unused fields for deprecation, validate continued business need |
| **Extensibility Budget** | Monitor extensibility limits (custom field count, custom BO count, etc.) per application |

### Common Pitfalls to Avoid

| Pitfall | Consequence | Prevention |
|---|---|---|
| **Modifying standard code** | Breaks on every upgrade | Use only published extension points and APIs |
| **Creating too many custom fields** | UI clutter, performance degradation, hitting extensibility limits | Use conditional visibility; deprecate unused fields; design before building |
| **Ignoring cross-app mapping** | Data doesn't flow between systems | Plan extensions end-to-end using the Extensibility Portal from the start |
| **Skipping successor value sync** | Dropdown values out of sync → replication failures | Always update values in both source and successor systems |
| **Delete-and-recreate instead of rename** | Data loss, broken integrations | Update the label only — never delete a field to rename it |
| **Not enabling fields for analytics** | Management can't report on custom data | Explicitly add custom fields to analytical data sources |
| **Hardcoding integrations** | Brittle, non-maintainable | Use SAP BTP Destination Service, Integration Suite, and event-driven patterns |
| **No testing strategy** | Extensions break silently after updates | Implement automated regression tests for critical extensions |

### Security Considerations

| Area | Guidance |
|---|---|
| **Custom Field Visibility** | Restrict sensitive custom fields (e.g., cost prices, margin data) to appropriate roles |
| **API Access** | Custom fields exposed via OData APIs inherit the application's authorization model — verify role assignments |
| **Side-by-Side Apps** | Use SAP BTP XSUAA with proper role collections; implement CSRF protection |
| **Integration Flows** | Use OAuth 2.0 client credentials; rotate secrets regularly; encrypt payloads for sensitive data |
| **Data Residency** | Ensure custom data stored in BTP respects data residency requirements (region selection) |

---

## 11. SAP Application-Specific Extension Points

### SAP S/4HANA Cloud Public Edition

| Extension Point | Type | Description |
|---|---|---|
| **Custom Fields** | Key User | Add fields to 600+ supported business contexts |
| **Custom Logic (BAdIs)** | Key User / Developer | ABAP Cloud logic attached to released BAdIs |
| **Custom CDS Views** | Key User / Developer | Analytical views combining standard + custom data |
| **Custom Business Objects** | Key User | Net-new data entities with generated UIs and APIs |
| **Custom Communication Scenarios** | Developer | Expose/consume APIs for outbound/inbound integration |
| **Key User Apps (Fiori)** | Key User | Configure tiles, roles, and navigation |
| **Released APIs** | Developer | 3,000+ released APIs (OData V2/V4) for external consumption |
| **Business Events** | Developer | Subscribe to standard business object change events |

### SAP Sales Cloud V2

| Extension Point | Type | Description |
|---|---|---|
| **Custom Fields** | Key User | Add fields to Account, Opportunity, Lead, Quote, Activity |
| **Screen Adaptation** | Key User | Conditional visibility, section grouping, field ordering |
| **Workflow Rules** | Key User | Approval workflows, notifications, field updates |
| **Custom Forms/Templates** | Key User | Quote PDF output templates with custom fields |
| **Mashup Integration** | Key User | Embed external web content in Sales Cloud screens |
| **OData APIs** | Developer | Full CRUD on all business objects (standard + custom fields) |
| **Business Configuration** | Admin | Scoping, fine-tuning, organizational structure |

### SAP SuccessFactors

| Extension Point | Type | Description |
|---|---|---|
| **MDF (Metadata Framework)** | Admin | Custom objects, fields, picklists, business rules |
| **People Profile Extensions** | Admin | Add custom portlets and sections to employee profiles |
| **Business Rules Engine** | Admin / Consultant | Conditional logic for compensation, eligibility, workflows |
| **Integration Center** | Admin | Configure outbound integrations to third-party systems |
| **SAP BTP Extensions** | Developer | Side-by-side apps using SuccessFactors APIs |
| **Intelligent Services** | — | AI-driven talent recommendations, skills inference |

### SAP Ariba

| Extension Point | Type | Description |
|---|---|---|
| **Custom Fields** | Admin | Add fields to purchase requests, contracts, invoices |
| **Custom Forms** | Admin | Configure procurement form layouts |
| **Guided Buying Extensions** | Admin | Customize the guided buying experience |
| **Open APIs** | Developer | Procurement, sourcing, contract, invoice APIs |
| **SAP BTP Integration** | Developer | Side-by-side extensions for supplier management |

---

## 12. References & Related Documents

### Documents in This Repository

| Document | Description |
|---|---|
| [Sales Quote Custom Fields](./Sales_Quote_Custom_Fields.md) | 108+ custom fields for SAP Sales Cloud Sales Quotes, organized by 12 functional categories, with 10 end-to-end test scenarios for cross-application field extension |
| [Cross-Application Field Extension Flow](./Cross_Application_Field_Extension_Flow.md) | Agent-driven (Joule) flow for cross-application field creation and mapping in ~3 user interactions |

### SAP Documentation & Resources

| Resource | URL | Description |
|---|---|---|
| **SAP Extensibility Explorer** | [extensibilityexplorer.cfapps.eu10.hana.ondemand.com](https://extensibilityexplorer.cfapps.eu10.hana.ondemand.com) | Interactive catalog of extension points across SAP applications |
| **SAP Business Accelerator Hub** | [api.sap.com](https://api.sap.com/) | API catalog for all SAP applications |
| **SAP Help Portal — S/4HANA Cloud Extensibility** | [help.sap.com/docs/SAP_S4HANA_CLOUD](https://help.sap.com/docs/SAP_S4HANA_CLOUD) | Official documentation for S/4HANA Cloud extensibility |
| **SAP Help Portal — Sales Cloud Extensibility** | [help.sap.com/docs/SAP_SALES_CLOUD](https://help.sap.com/docs/SAP_SALES_CLOUD) | Official documentation for Sales Cloud extensibility |
| **SAP BTP Developer Guide** | [help.sap.com/docs/btp](https://help.sap.com/docs/btp) | Comprehensive guide to SAP BTP services |
| **SAP CAP Documentation** | [cap.cloud.sap](https://cap.cloud.sap/) | Cloud Application Programming Model documentation |
| **SAP Discovery Center** | [discovery-center.cloud.sap](https://discovery-center.cloud.sap/) | Mission-based learning with reference architectures |
| **Clean Core Guide** | [community.sap.com](https://community.sap.com/) → Clean Core | SAP's guide to clean core compliance |

### Key SAP Notes & KBAs

| Reference | Title | Topic |
|---|---|---|
| KBA 3301945 | Custom Fields Not Visible in Successor Document After Extension | Cross-app field mapping |
| KBA 3187234 | How to Add Multiple Custom Fields in One Extension Project | Multi-field extensions |
| KBA 3415672 | Dropdown Value Not Available in Successor System After Update | Value synchronization |
| KBA 3298451 | How to Configure Conditional Mandatory Fields | Business rules |
| KBA 3356789 | Custom Field Value Not Propagated to Delivery and Billing | Document flow propagation |
| KBA 3402156 | How to Rename a Custom Field Label Without Affecting API Name | Field relabeling |
| KBA 3389012 | How to Create Custom Fields at the Quote Item Level | Item-level extensions |
| KBA 3421098 | Impact of Deleting a Custom Field with Cross-App Mapping | Field deprecation |
| KBA 3445231 | How to Configure Conditional Field Visibility | Screen adaptation |
| KBA 3467890 | Custom Fields Not Available in Reports and Dashboards | Analytics enablement |

---

## Summary

The SAP Business Suite extension approach follows a **layered strategy** aligned with the Clean Core principle:

| Layer | What | When | Who |
|---|---|---|---|
| **In-App (Tier 1)** | Custom fields, business rules, screen adaptation, workflows | Simple data extensions & validations | Key Users |
| **Side-by-Side (Tier 2)** | CAP apps, SAP Build apps, custom Fiori, AI/ML services | New capabilities beyond standard | Developers |
| **Process (Tier 3)** | Integration Suite, Event Mesh, cross-system workflows | Multi-system process orchestration | Integration Specialists |
| **Cross-App Fields** | Extensibility Portal, successor mapping | Field continuity across applications | Key Users + Extensibility Portal |

**Key takeaways:**

1. **Always start with in-app extensibility** — it's the simplest, safest, and most cost-effective option
2. **Use side-by-side only when in-app isn't sufficient** — for complex logic, custom UIs, or AI/ML scenarios
3. **Use process extensions for cross-system orchestration** — event-driven patterns provide the most resilient integration
4. **Plan cross-app field extensions end-to-end** — think about the full document lifecycle (Quote → Order → Delivery → Invoice) from the beginning
5. **Govern your extensions** — maintain an extension catalog, enforce naming standards, conduct periodic reviews, and monitor extensibility limits
# Field Extension Scenarios — Agent-Driven Flow (via Joule)

## Scope

This document covers **custom field extension** scenarios for **SAP Sales Cloud V2** and **SAP S/4HANA Public Cloud** — the two core applications in the SAP Quote-to-Cash landscape. Three scenarios are defined:

| # | Scenario | Applications | Use Case |
|---|---|---|---|
| 1 | [SAP Sales Cloud V2 Only](#scenario-1--sap-sales-cloud-v2-only) | SAP Sales Cloud V2 | Custom fields within Sales Cloud — no cross-system mapping |
| 2 | [SAP S/4HANA Public Cloud Only](#scenario-2--sap-s4hana-public-cloud-only) | SAP S/4HANA Public Cloud | Custom fields within S/4HANA — extending standard business objects and propagating across the document lifecycle |
| 3 | [Combination — Sales Cloud V2 + S/4HANA Public Cloud](#scenario-3--combination--sales-cloud-v2--s4hana-public-cloud) | SAP Sales Cloud V2 + SAP S/4HANA Public Cloud | Cross-application field extension — fields created in Sales Cloud automatically mapped to S/4HANA via the Extensibility Portal |

Each scenario follows the same **agent-first** design principle: the user describes a business need in natural language, and the agent (Joule) proposes, configures, and activates the extension — requiring no more than **~3 user interactions**.

> **Running Example:** Scenarios 1 and 3 use the **Sales Quote** business object with the **Account Fulfillment** custom field as the primary example — consistent with the [Sales Quote Custom Fields](./Sales_Quote_Custom_Fields.md) document and its 10 end-to-end test scenarios. This demonstrates the field's full lifecycle: first as a Sales Cloud-only field (Scenario 1), then as a cross-application field flowing through the entire Quote-to-Cash chain (Scenario 3).

---

## Scenario 1 — SAP Sales Cloud V2 Only

### Overview

The user needs to add custom fields to business objects **within SAP Sales Cloud V2** only. No successor mapping to S/4HANA or any other system is required. The field lives entirely in Sales Cloud — used for sales operations, pipeline management, reporting, and internal workflows.

### When to Use This Scenario

| Situation | Example |
|---|---|
| Sales-only data that doesn't flow to ERP | Competitive intelligence, internal sales notes, forecast confidence |
| Operational context for sales reps | Quote type classification, deal registration IDs, partner commissions |
| Approval workflow attributes | Approval level, pricing approval status, legal review flags |
| Reporting & analytics dimensions | Sales motion, win/loss reason, customer tier |
| Screen adaptation & UX improvements | Conditional visibility, section grouping, field ordering |
| Account-level fulfillment context (CRM-only initially) | Fulfillment method classification for routing, reporting, and downstream planning |

### Supported Business Objects (Sales Cloud V2)

| Business Object | Header Extension | Item Extension |
|---|---|---|
| Account | ✅ | — |
| Opportunity | ✅ | ✅ |
| Sales Quote | ✅ | ✅ |
| Lead | ✅ | — |
| Activity (Visit, Task, Appointment) | ✅ | — |
| Contact | ✅ | — |

### Extension Capabilities (Sales Cloud V2)

| Capability | Description | Persona |
|---|---|---|
| **Custom Fields** | Add new fields (text, dropdown, number, date, checkbox, lookup, multi-select, calculated) to supported business objects | Key User |
| **Screen Adaptation** | Conditional visibility, field ordering, section grouping, read-only rules | Key User |
| **Business Rules** | Determination rules (defaulting), validation rules (mandatory, cross-field), conditional approval triggers | Key User |
| **Workflow Rules** | Approval workflows, notifications, field updates on status change | Key User |
| **Custom Forms/Templates** | Include custom fields on quote PDF output documents | Key User |
| **Analytics Enablement** | Add custom fields to analytical data sources for reports, dashboards, KPI tiles | Key User |
| **OData APIs** | Custom fields are automatically exposed via OData V2 APIs for external consumption | Developer |

### APIs Used (Sales Cloud V2 Only)

| API | Purpose | Protocol |
|---|---|---|
| **Key User Extensibility API** | Create/manage/update custom fields on Sales Cloud entities | OData V2 |
| **Business Object OData API** (`/sap/c4c/odata/v1/...`) | Read entity metadata, validate entity availability, CRUD on business objects | OData V2 |
| **Screen Adaptation API** | Configure conditional visibility, section grouping, field ordering | REST |
| **Analytics Data Source API** | Add custom fields to reporting data sources | REST |

---

### Use Cases by Business Object

Scenario 1 applies to **any** Sales Cloud V2 business object. Below are detailed use cases showing the agent-driven flow across different entities.

---

### Use Case 1A — Sales Quote: Account Fulfillment *(Primary Example)*

> This is the **primary running example** used throughout this document and in the [Sales Quote Custom Fields](./Sales_Quote_Custom_Fields.md) test scenarios.

#### Flow — 5 Steps

##### Step 1 — User States the Business Need

> **User → Joule:**
> *"I need to track the fulfillment method on every sales quote — how the order will be fulfilled: direct, warehouse, drop-ship, etc. This is just for our sales team right now — we'll decide later if it needs to flow to S/4HANA."*

- Joule interprets the intent and identifies:
  - **Application:** SAP Sales Cloud V2
  - **Entity:** Sales Quote — Header
  - **Fields needed:** Account Fulfillment (dropdown)
  - **Cross-app mapping:** Not required at this time (Sales Cloud internal data)

##### Step 2 — Agent Proposes the Extension Plan

> **Joule → User:**
> *"I'll add a field to the Sales Quote Header in SAP Sales Cloud. Here's the plan:*
>
> | # | Field Name | Type | Values |
> |---|---|---|---|
> | 1 | **Account Fulfillment** | Dropdown | *(I'll need your fulfillment method list)* |
>
> *This field will be Sales Cloud-only — no S/4HANA mapping. It will be available on the quote screen, in OData APIs, and I can enable it for reporting.*
>
> *What fulfillment methods should I include in the dropdown?"*

- **User → Joule:** *"Direct, Warehouse, Drop-Ship, Third-Party, Digital."*

##### Step 3 — Agent Creates the Extension

> **Joule → User:**
> *"Creating the field..."*

The agent executes **without user intervention**:

1. Creates extension project *"Quote Account Fulfillment"*
2. Adds **Account Fulfillment** dropdown (5 values) on Sales Quote Header
3. Activates the extension

##### Step 4 — Agent Confirms

> **Joule → User:**
> *"Done! Here's the summary:*
>
> | # | Field Name | Type | Values | Entity | Status |
> |---|---|---|---|---|---|
> | 1 | Account Fulfillment | Dropdown | Direct, Warehouse, Drop-Ship, Third-Party, Digital | Sales Quote Header | ✅ Active |
>
> *The field is now visible on the Sales Quote screen. It's also available via the OData API.*
>
> *Would you like me to:*
> - *Add this field to your analytics/reporting data source?*
> - *Configure conditional visibility (e.g., show only when Quote Type = 'Standard')?*
> - *Set up a defaulting rule (e.g., default from the Account master)?*
> - *Map it to S/4HANA later (so it flows to the Sales Order when the quote converts)?*"

##### Step 5 — Optional Follow-Up

> **User → Joule:** *"Yes, add it to reporting and default it from the Account."*

> **Joule → User:**
> *"Done:*
> - ✅ *Account Fulfillment is now available as a dimension in the Sales Quote report builder. Your team can group, filter, and analyze quotes by fulfillment method.*
> - ✅ *Default value is copied from the Account's fulfillment method when a new quote is created — rep can override.*
> - ✅ *If the Account has no value, the field is blank but editable — rep can select one."*

#### End-to-End Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Key User Extensibility API — `POST /projects` | Project created: *"Quote Account Fulfillment"* |
| 2 | Add Account Fulfillment field | Key User Extensibility API — `POST /projects/{id}/fields` (type: Dropdown, 5 values) | ✅ Field visible on Sales Quote screen, dropdown has 5 values |
| 3 | Activate extension | Key User Extensibility API — `POST /projects/{id}/activate` | ✅ Field active |
| 4 | Enable for analytics (optional) | Analytics Data Source API | ✅ Field appears in report builder as a dimension |
| 5 | Configure defaulting (optional) | Sales Cloud Determination Rule — copy from Account master | ✅ Auto-populated on new quote creation |
| 6 | End-to-end validation | Create a Sales Quote, set Account Fulfillment = `Drop-Ship` | ✅ Value saved, visible on screen, returned in OData API response |

---

### Use Case 1B — Account: Customer Tier Classification

#### Business Need

> **User → Joule:**
> *"I need a customer tier field on our accounts — Strategic, Enterprise, Mid-Market, SMB. Our sales managers use this to assign the right coverage model and set appropriate discount limits."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Account** — Header. Field: Customer Tier (dropdown, 4 values). No cross-app mapping. |
| **Propose** | *"I'll add a **Customer Tier** dropdown to the Account. This will be available on the Account screen, in APIs, and I can enable it for reporting and as a filter in list views."* |
| **User confirms** | Provides values: Strategic, Enterprise, Mid-Market, SMB |
| **Create** | Extension project → field on Account Header → activate |
| **Confirm** | ✅ Field active on Account screen. Available via OData API. |

#### Optional Follow-Up

> **User → Joule:** *"Default new accounts to SMB and make it mandatory."*

> **Joule → User:**
> *"Done:*
> - ✅ *Customer Tier defaults to `SMB` on new Account creation — users can change it*
> - ✅ *Validation rule: Account cannot be saved without a Customer Tier value*
> - ✅ *I've also made Customer Tier available as a filter in the Account list view"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Key User Extensibility API — `POST /projects` | Project: *"Account Customer Tier"* |
| 2 | Add Customer Tier field | `POST /projects/{id}/fields` (Dropdown, 4 values) | ✅ Dropdown on Account screen |
| 3 | Activate | `POST /projects/{id}/activate` | ✅ Field active |
| 4 | Set default value (optional) | Determination Rule — default = `SMB` | ✅ New accounts default to SMB |
| 5 | Set mandatory (optional) | Validation Rule — field required | ✅ Save blocked if blank |
| 6 | Enable list view filter (optional) | Screen Adaptation API | ✅ Filterable in Account list |

---

### Use Case 1C — Opportunity: Win/Loss Reason & Competitive Threat

#### Business Need

> **User → Joule:**
> *"On our opportunities, I need two fields: a Win/Loss Reason dropdown so reps document why we won or lost, and a Competitive Threat text field where they note which competitor was involved. These should only be visible when the opportunity is Closed."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Opportunity** — Header. Two fields: Win/Loss Reason (dropdown), Competitive Threat (text, 200 chars). Conditional visibility: show only when Status = Closed Won or Closed Lost. |
| **Propose** | *"I'll add two fields to the Opportunity Header with conditional visibility:*<br>*1. Win/Loss Reason (dropdown) — visible only when Closed*<br>*2. Competitive Threat (text) — visible only when Closed*<br>*What reasons should the dropdown include?"* |
| **User confirms** | Provides values: Price, Product Fit, Relationship, Service/Support, No Decision, Competitor Feature |
| **Create** | Extension project → 2 fields on Opportunity Header → conditional visibility rules → activate |
| **Confirm** | ✅ Both fields active. Hidden on open opportunities. Visible when Status = Closed Won or Closed Lost. |

#### Optional Follow-Up

> **User → Joule:** *"Make Win/Loss Reason mandatory when closing an opportunity."*

> **Joule → User:**
> *"Done:*
> - ✅ *Win/Loss Reason is now conditionally mandatory — required only when the Opportunity status changes to Closed Won or Closed Lost*
> - ✅ *Reps can't close an opportunity without selecting a reason*
> - ✅ *I've added both fields to the Opportunity analytics data source for pipeline reporting"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Key User Extensibility API — `POST /projects` | Project: *"Opportunity Win-Loss Tracking"* |
| 2 | Add Win/Loss Reason field | `POST /projects/{id}/fields` (Dropdown, 6 values) | ✅ Dropdown on Opportunity screen |
| 3 | Add Competitive Threat field | `POST /projects/{id}/fields` (Text, 200 chars) | ✅ Text field on Opportunity screen |
| 4 | Configure conditional visibility | Screen Adaptation API — show when Status ∈ {Closed Won, Closed Lost} | ✅ Fields hidden on open opps, visible on closed |
| 5 | Activate | `POST /projects/{id}/activate` | ✅ Both fields active |
| 6 | Conditional mandatory (optional) | Validation Rule — Win/Loss Reason required on close | ✅ Validation fires on status change |
| 7 | Enable analytics (optional) | Analytics Data Source API | ✅ Both fields in Opportunity report builder |

---

### Use Case 1D — Lead: Lead Source Detail & Campaign Reference

#### Business Need

> **User → Joule:**
> *"Our marketing team wants more detail on lead sources. We already have the standard Lead Source field, but we need a Lead Source Detail dropdown for specifics — like 'Google Ads', 'LinkedIn Campaign', 'Trade Show Booth', etc. — and a Campaign Reference text field to link it to a specific campaign ID."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Lead** — Header. Two fields: Lead Source Detail (dropdown), Campaign Reference (text, 40 chars). No conditional visibility needed — always visible. |
| **Propose** | *"I'll add two fields to the Lead:*<br>*1. Lead Source Detail (dropdown) — for granular source tracking*<br>*2. Campaign Reference (text) — for campaign ID linkage*<br>*What values for Lead Source Detail?"* |
| **User confirms** | Provides values: Google Ads, LinkedIn Campaign, Trade Show Booth, Webinar, Referral Partner, Organic Search, Cold Outreach, Product Trial |
| **Create** | Extension project → 2 fields on Lead Header → activate |
| **Confirm** | ✅ Both fields active on Lead screen and available in APIs. |

#### Optional Follow-Up

> **User → Joule:** *"When the lead source is 'Partner Referral', default Lead Source Detail to 'Referral Partner'."*

> **Joule → User:**
> *"Done:*
> - ✅ *Determination rule: when Lead Source = `Partner Referral`, Lead Source Detail auto-defaults to `Referral Partner`*
> - ✅ *Rep can override the value if needed*
> - ✅ *Both fields are enabled in the Lead analytics data source for marketing attribution reporting"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Key User Extensibility API — `POST /projects` | Project: *"Lead Source Enhancement"* |
| 2 | Add Lead Source Detail field | `POST /projects/{id}/fields` (Dropdown, 8 values) | ✅ Dropdown on Lead screen |
| 3 | Add Campaign Reference field | `POST /projects/{id}/fields` (Text, 40 chars) | ✅ Text field on Lead screen |
| 4 | Activate | `POST /projects/{id}/activate` | ✅ Both fields active |
| 5 | Configure defaulting (optional) | Determination Rule — default based on Lead Source | ✅ Auto-populated when condition met |
| 6 | Enable analytics (optional) | Analytics Data Source API | ✅ Both fields in Lead report builder |

---

### Use Case 1E — Activity (Visit): Visit Outcome & Next Action Date

#### Business Need

> **User → Joule:**
> *"After every customer visit, reps need to record a visit outcome — Positive, Neutral, Negative, No Contact — and a next action date. This helps managers track visit effectiveness and ensure follow-up happens."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Activity (Visit)** — Header. Two fields: Visit Outcome (dropdown, 4 values), Next Action Date (date). |
| **Propose** | *"I'll add two fields to the Visit activity:*<br>*1. Visit Outcome (dropdown) — Positive, Neutral, Negative, No Contact*<br>*2. Next Action Date (date) — when the rep should follow up*<br>*Shall I proceed?"* |
| **User confirms** | *"Yes, go ahead."* |
| **Create** | Extension project → 2 fields on Visit Header → activate |
| **Confirm** | ✅ Both fields active on Visit screen. |

#### Optional Follow-Up

> **User → Joule:** *"Make Visit Outcome mandatory when completing a visit. And create a notification if Next Action Date is past due."*

> **Joule → User:**
> *"Done:*
> - ✅ *Visit Outcome is conditionally mandatory — required when Visit Status changes to `Completed`*
> - ✅ *Workflow rule: if Next Action Date < today and no follow-up activity exists, a notification is sent to the visit owner*
> - ✅ *Both fields are in the Activity analytics data source — managers can track visit outcome distribution"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Key User Extensibility API — `POST /projects` | Project: *"Visit Outcome Tracking"* |
| 2 | Add Visit Outcome field | `POST /projects/{id}/fields` (Dropdown, 4 values) | ✅ Dropdown on Visit screen |
| 3 | Add Next Action Date field | `POST /projects/{id}/fields` (Date) | ✅ Date picker on Visit screen |
| 4 | Activate | `POST /projects/{id}/activate` | ✅ Both fields active |
| 5 | Conditional mandatory (optional) | Validation Rule — Visit Outcome required on completion | ✅ Validation fires on status change |
| 6 | Notification rule (optional) | Workflow Rule — notify on overdue Next Action Date | ✅ Notification sent when past due |
| 7 | Enable analytics (optional) | Analytics Data Source API | ✅ Both fields in Activity report builder |

---

### Use Case 1F — Contact: Decision Role & Communication Preference

#### Business Need

> **User → Joule:**
> *"On our contacts, I need a Decision Role field — like Economic Buyer, Technical Evaluator, Champion, Influencer, End User — so reps know who plays what role in a deal. Also a Communication Preference dropdown — Email, Phone, In-Person, Video Call — so reps reach out the right way."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Contact** — Header. Two fields: Decision Role (dropdown, 5 values), Communication Preference (dropdown, 4 values). |
| **Propose** | *"I'll add two fields to the Contact:*<br>*1. Decision Role — Economic Buyer, Technical Evaluator, Champion, Influencer, End User*<br>*2. Communication Preference — Email, Phone, In-Person, Video Call*<br>*Shall I proceed?"* |
| **User confirms** | *"Yes."* |
| **Create** | Extension project → 2 fields on Contact Header → activate |
| **Confirm** | ✅ Both fields active on Contact screen. |

#### Optional Follow-Up

> **User → Joule:** *"Show Decision Role on the Opportunity's contact list so reps can see roles in context of a deal."*

> **Joule → User:**
> *"Done:*
> - ✅ *Decision Role is now visible in the Contact facet of the Opportunity detail page*
> - ✅ *Reps can see each contact's role without navigating away from the Opportunity*
> - ✅ *Both fields are available in the Contact analytics data source for stakeholder mapping reports"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Key User Extensibility API — `POST /projects` | Project: *"Contact Decision & Preference"* |
| 2 | Add Decision Role field | `POST /projects/{id}/fields` (Dropdown, 5 values) | ✅ Dropdown on Contact screen |
| 3 | Add Communication Preference field | `POST /projects/{id}/fields` (Dropdown, 4 values) | ✅ Dropdown on Contact screen |
| 4 | Activate | `POST /projects/{id}/activate` | ✅ Both fields active |
| 5 | Screen adaptation (optional) | Screen Adaptation API — show Decision Role in Opportunity contact facet | ✅ Visible in Opportunity context |
| 6 | Enable analytics (optional) | Analytics Data Source API | ✅ Both fields in Contact report builder |

---

### Use Case 1G — Sales Quote Item: Item Discount Reason & Margin Override Flag

#### Business Need

> **User → Joule:**
> *"At the quote line-item level, reps sometimes give discounts. I need an Item Discount Reason dropdown — Competitive Match, Volume, Loyalty, Promotion, Manager Override — and a Margin Override checkbox that flags when a rep has manually overridden the standard margin. This should trigger an approval workflow when checked."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Sales Quote** — **Item** level. Two fields: Item Discount Reason (dropdown, 5 values), Margin Override (checkbox). Approval workflow trigger when Margin Override = true. |
| **Propose** | *"I'll add two fields to the Sales Quote Item:*<br>*1. Item Discount Reason (dropdown) — Competitive Match, Volume, Loyalty, Promotion, Manager Override*<br>*2. Margin Override (checkbox) — triggers approval when checked*<br>*Shall I proceed?"* |
| **User confirms** | *"Yes."* |
| **Create** | Extension project → 2 fields on Sales Quote Item → approval workflow rule → activate |
| **Confirm** | ✅ Both fields active on quote line items. Approval triggers when Margin Override is checked. |

#### Optional Follow-Up

> **User → Joule:** *"Make Item Discount Reason mandatory whenever a discount percentage is greater than 0."*

> **Joule → User:**
> *"Done:*
> - ✅ *Validation rule: Item Discount Reason is required whenever the line item discount % > 0*
> - ✅ *Approval workflow: when Margin Override is checked, the quote is routed to the rep's manager for approval*
> - ✅ *Both fields are included on the Sales Quote PDF output template and in the Item-level analytics data source"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Key User Extensibility API — `POST /projects` | Project: *"Quote Item Discount Tracking"* |
| 2 | Add Item Discount Reason field | `POST /projects/{id}/fields` (Dropdown, 5 values, entity: Sales Quote Item) | ✅ Dropdown on quote line items |
| 3 | Add Margin Override field | `POST /projects/{id}/fields` (Checkbox, entity: Sales Quote Item) | ✅ Checkbox on quote line items |
| 4 | Configure approval workflow | Workflow Rule — route to manager when Margin Override = true | ✅ Approval triggered on check |
| 5 | Activate | `POST /projects/{id}/activate` | ✅ Both fields active |
| 6 | Conditional mandatory (optional) | Validation Rule — require Discount Reason when discount % > 0 | ✅ Validation fires on save |
| 7 | Include in PDF template (optional) | Custom Forms/Templates API | ✅ Fields visible on quote PDF |
| 8 | Enable analytics (optional) | Analytics Data Source API | ✅ Both fields in Quote Item report builder |

---

### Use Case Summary — Scenario 1

| Use Case | Business Object | Level | Fields | Key Capabilities Demonstrated |
|---|---|---|---|---|
| **1A** *(primary)* | Sales Quote | Header | Account Fulfillment (dropdown) | Basic field creation, defaulting from Account, analytics |
| **1B** | Account | Header | Customer Tier (dropdown) | Mandatory field, default value, list view filtering |
| **1C** | Opportunity | Header | Win/Loss Reason (dropdown), Competitive Threat (text) | Conditional visibility, conditional mandatory on status change, analytics |
| **1D** | Lead | Header | Lead Source Detail (dropdown), Campaign Reference (text) | Cross-field defaulting, marketing attribution reporting |
| **1E** | Activity (Visit) | Header | Visit Outcome (dropdown), Next Action Date (date) | Conditional mandatory on completion, overdue notification workflow |
| **1F** | Contact | Header | Decision Role (dropdown), Communication Preference (dropdown) | Cross-entity screen adaptation (show on Opportunity facet), stakeholder mapping |
| **1G** | Sales Quote | Item | Item Discount Reason (dropdown), Margin Override (checkbox) | Item-level extension, approval workflow trigger, conditional mandatory, PDF output |

> **Key Takeaway:** Every supported Sales Cloud V2 business object — Account, Opportunity, Sales Quote (header *and* item), Lead, Activity, and Contact — follows the **same agent-driven 5-step flow**. The only variables are the entity, field types, and optional follow-up actions (business rules, screen adaptation, analytics, workflows). Joule handles all of them identically.

### User Interaction Summary (Scenario 1)

| Step | Who Acts | User Input |
|---|---|---|
| 1 | User | Describe business need (1–2 sentences) |
| 2 | Agent (Joule) | User provides dropdown values + confirms plan |
| 3–4 | Agent (Joule) | **None** — fully automated |
| 5 | Agent (Joule) | **None** — optional follow-up |

**Total user inputs: ~2–3 interactions** *(consistent across all use cases)*

---

## Scenario 2 — SAP S/4HANA Public Cloud Only

### Overview

The user needs to add custom fields to business objects **within SAP S/4HANA Public Cloud** only. The fields are used for ERP operations — order processing, logistics, finance, and reporting. No Sales Cloud involvement. Fields can propagate across the **S/4HANA document lifecycle** (e.g., Sales Order → Outbound Delivery → Billing Document).

### When to Use This Scenario

| Situation | Example |
|---|---|
| ERP-only operational data | Warehouse routing codes, production batch IDs, internal compliance flags |
| Document lifecycle propagation | A field on the Sales Order that must carry through to Delivery and Billing |
| Finance & controlling context | Cost center overrides, profit center assignments, tax classification extensions |
| Logistics attributes | Special handling codes, carrier preferences, loading group overrides |
| Master data extensions | Additional Business Partner attributes, Material Master extensions |
| Developer extensibility | Custom CDS views, custom logic (BAdIs), custom business objects |

### Supported Business Objects (S/4HANA Public Cloud)

| Business Object | Header Extension | Item Extension |
|---|---|---|
| Sales Order | ✅ | ✅ |
| Purchase Order | ✅ | ✅ |
| Purchase Requisition | ✅ | ✅ |
| Business Partner | ✅ | — |
| Material Master | ✅ | — |
| Outbound Delivery | ✅ | ✅ |
| Billing Document | ✅ | ✅ |
| Journal Entry | ✅ | ✅ |
| Production Order | ✅ | ✅ |

### Extension Capabilities (S/4HANA Public Cloud)

| Capability | Description | Persona | Fiori App |
|---|---|---|---|
| **Custom Fields** | Add fields to 600+ supported business contexts | Key User | *Custom Fields* (F1481) |
| **Custom Logic (BAdIs)** | ABAP Cloud logic snippets attached to released BAdIs | Key User / Developer | *Custom Logic* (F1398) |
| **Custom CDS Views** | Analytical views combining standard + custom fields | Key User / Developer | *Custom CDS Views* (F2170) |
| **Custom Business Objects** | Define entirely new data entities with UI and API | Key User | *Custom Business Objects* (F1366) |
| **Custom Communication Scenarios** | Expose/consume APIs for integration | Developer | *Communication Arrangements* (F0232) |
| **Custom Analytical Queries** | Build reports combining standard and custom data | Key User | *Custom Analytical Queries* (F2723) |
| **Document Flow Propagation** | Configure custom fields to copy from one document to the next (e.g., Sales Order → Delivery) | Key User | *Custom Fields* (F1481) — Propagation settings |

### APIs Used (S/4HANA Public Cloud Only)

| API | Purpose | Protocol |
|---|---|---|
| **Custom Fields API** | Create/manage/update custom fields on S/4HANA entities | OData V4 |
| **Custom Logic API** | Attach ABAP Cloud logic to released BAdIs | RAP-based / OData V4 |
| **Business Object APIs** (Sales Order, Delivery, Billing, etc.) | CRUD operations on standard entities with custom fields | OData V4 |
| **Custom CDS View API** | Create and manage custom analytical views | OData V4 |

---

### Use Cases by Business Object

Scenario 2 applies to **any** extensible S/4HANA Public Cloud business object. Below are detailed use cases showing the agent-driven flow across different entities, including document flow propagation where applicable.

---

### Use Case 2A — Sales Order: Carrier Preference *(Primary Example)*

> This is the **primary running example** for Scenario 2, demonstrating **document flow propagation** — the key differentiator for S/4HANA field extensions.

#### Flow — 5 Steps

##### Step 1 — User States the Business Need

> **User → Joule:**
> *"I need a 'Carrier Preference' field on the sales order in S/4HANA. The warehouse team needs to know which carrier to use for each order. This should also appear on the outbound delivery and the billing document so we can track carrier costs."*

- Joule interprets the intent and identifies:
  - **Application:** SAP S/4HANA Public Cloud
  - **Entity:** Sales Order Header → Outbound Delivery Header → Billing Document Header
  - **Field concept:** Carrier Preference (dropdown)
  - **Document flow propagation:** Sales Order → Delivery → Billing

##### Step 2 — Agent Proposes the Extension Plan

> **Joule → User:**
> *"I'll create a **Carrier Preference** dropdown on the Sales Order Header and configure it to propagate across the full document chain. Here's the plan:*
>
> | Setting | Value |
> |---|---|
> | **Field Name** | Carrier Preference |
> | **Field Type** | Dropdown |
> | **Primary Entity** | Sales Order — Header |
> | **Propagation** | Sales Order → Outbound Delivery → Billing Document |
>
> *After this, when a sales order is created with Carrier Preference = `FedEx`, that value will automatically copy to the Outbound Delivery and the Billing Document.*
>
> ```
> Sales Order (FedEx) → Delivery (FedEx) → Invoice (FedEx)
> ```
>
> *What carrier options should the dropdown include?"*

- **User → Joule:** *"FedEx, UPS, DHL, Customer Pickup, Local Courier."*
- **User → Joule:** *"Go ahead."*

##### Step 3 — Agent Creates the Extension

The agent executes **without user intervention**:

1. Creates extension project in S/4HANA via the *Custom Fields* app (F1481)
2. Adds **Carrier Preference** dropdown (5 values) on Sales Order Header
3. Extends the field to **Outbound Delivery Header**
4. Extends the field to **Billing Document Header**
5. Configures **document flow propagation**: Sales Order → Delivery, Sales Order → Billing
6. Activates the extension

##### Step 4 — Agent Confirms

> **Joule → User:**
> *"Done! Carrier Preference is now active across the full document chain:*
>
> | Document | Entity | Field Status | Propagation |
> |---|---|---|---|
> | Sales Order | Header | ✅ Active — Dropdown (5 values) | — (origin) |
> | Outbound Delivery | Header | ✅ Active — Dropdown (5 values) | ← From Sales Order |
> | Billing Document | Header | ✅ Active — Dropdown (5 values) | ← From Sales Order |
>
> *Your warehouse team can now:*
> - *Filter outbound deliveries by Carrier Preference (e.g., show all FedEx shipments)*
> - *Create saved views or tiles for specific carriers*
>
> *Your finance team can:*
> - *Analyze billing documents by carrier for cost allocation*
> - *Build reports grouping invoices by Carrier Preference*
>
> *Would you like me to add a defaulting rule (e.g., default carrier from the customer master)?"*

##### Step 5 — Optional Follow-Up

> **User → Joule:** *"Yes, default it from the customer's Ship-To Party. But let the user override it."*

> **Joule → User:**
> *"Done — I've added a determination rule: when a sales order is created, Carrier Preference is auto-populated from the Ship-To Party's transportation zone configuration. The user can override it manually. If no default is found, the field remains blank but is still editable."*

#### End-to-End Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create custom field on Sales Order Header | Custom Fields API (OData V4) — `POST` to Sales Order context | ✅ Dropdown with 5 values: FedEx, UPS, DHL, Customer Pickup, Local Courier |
| 2 | Extend field to Outbound Delivery Header | Custom Fields API (OData V4) — add field to Delivery context | ✅ Field appears on Outbound Delivery |
| 3 | Extend field to Billing Document Header | Custom Fields API (OData V4) — add field to Billing context | ✅ Field appears on Billing Document |
| 4 | Configure propagation: Sales Order → Delivery | Document flow propagation configuration in Custom Fields app | ✅ Value copies when delivery is created from sales order |
| 5 | Configure propagation: Sales Order → Billing | Document flow propagation configuration in Custom Fields app | ✅ Value copies when invoice is created from sales order |
| 6 | Activate extension | Activate in Custom Fields app (F1481) | ✅ Field active on all 3 document types |
| 7 | Configure determination rule (optional) | Custom Logic app (F1398) — default from Ship-To Party | ✅ Value auto-populates on sales order creation |
| 8 | End-to-end validation | Create SO with Carrier Preference = `DHL` → Create Delivery → Create Invoice | ✅ Delivery shows `DHL`, Invoice shows `DHL` |

---

### Use Case 2B — Purchase Order: Sustainability Certification & Vendor Rating Override

#### Business Need

> **User → Joule:**
> *"On our purchase orders, I need a Sustainability Certification dropdown — ISO 14001, EcoVadis Gold, EcoVadis Silver, Fair Trade, None — so procurement can track which POs involve certified suppliers. Also a Vendor Rating Override text field where the buyer can note when they've manually overridden the system-calculated vendor rating. These should propagate from the Purchase Requisition to the Purchase Order."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Purchase Requisition** Header → **Purchase Order** Header. Two fields: Sustainability Certification (dropdown, 5 values), Vendor Rating Override (text, 100 chars). Document flow propagation: PR → PO. |
| **Propose** | *"I'll add two fields to the Purchase Requisition Header with propagation to the Purchase Order:*<br>*1. Sustainability Certification (dropdown) — ISO 14001, EcoVadis Gold, EcoVadis Silver, Fair Trade, None*<br>*2. Vendor Rating Override (text) — for manual override justification*<br>*Both will auto-copy when a PO is created from the requisition."* |
| **User confirms** | *"Go ahead."* |
| **Create** | Extension project → 2 fields on PR Header → extend to PO Header → configure propagation → activate |
| **Confirm** | ✅ Both fields active on PR and PO. Values propagate from PR → PO. |

#### Optional Follow-Up

> **User → Joule:** *"Default Sustainability Certification from the vendor master if available. And make it mandatory on POs over $50,000."*

> **Joule → User:**
> *"Done:*
> - ✅ *Determination rule: Sustainability Certification defaults from the vendor's Business Partner master data when creating a PR*
> - ✅ *Validation rule via Custom Logic (BAdI): Sustainability Certification is mandatory when PO net value exceeds $50,000*
> - ✅ *Both fields are available in a custom CDS view for procurement spend analytics"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create custom field on Purchase Requisition Header | Custom Fields API (OData V4) — PR context | ✅ Dropdown (5 values) + Text (100 chars) on PR |
| 2 | Extend fields to Purchase Order Header | Custom Fields API (OData V4) — PO context | ✅ Both fields on PO screen |
| 3 | Configure propagation: PR → PO | Document flow propagation in Custom Fields app | ✅ Values copy when PO created from PR |
| 4 | Activate | Custom Fields app (F1481) | ✅ Fields active on both document types |
| 5 | Configure defaulting (optional) | Custom Logic app (F1398) — BAdI: default from vendor master | ✅ Auto-populated from BP |
| 6 | Conditional mandatory (optional) | Custom Logic app (F1398) — BAdI: validate on save when value > $50K | ✅ Validation fires on PO save |
| 7 | Custom CDS view (optional) | Custom CDS Views app (F2170) — procurement analytics | ✅ Fields in analytical view |

---

### Use Case 2C — Business Partner: Industry Sub-Segment & Credit Risk Flag

#### Business Need

> **User → Joule:**
> *"On our business partners (customers), I need an Industry Sub-Segment dropdown — Automotive OEM, Automotive Tier-1, Automotive Tier-2, Aftermarket, Fleet Services — and a Credit Risk Flag checkbox that our credit team can set when a customer is under review. The flag should block sales order creation when checked."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Business Partner** — Header. Two fields: Industry Sub-Segment (dropdown, 5 values), Credit Risk Flag (checkbox). Custom logic: block Sales Order creation when Credit Risk Flag = true. No document flow propagation (master data, not a transactional document). |
| **Propose** | *"I'll add two fields to the Business Partner:*<br>*1. Industry Sub-Segment (dropdown) — 5 automotive sub-segments*<br>*2. Credit Risk Flag (checkbox) — blocks SO creation when checked*<br>*The Credit Risk Flag will use Custom Logic (BAdI) on the Sales Order to check the customer's flag before allowing creation."* |
| **User confirms** | *"Yes, proceed."* |
| **Create** | Extension project → 2 fields on Business Partner → custom logic BAdI on Sales Order → activate |
| **Confirm** | ✅ Both fields active on Business Partner. Sales Order creation blocked when Credit Risk Flag = true. |

#### Optional Follow-Up

> **User → Joule:** *"Send a notification to the sales rep when they try to create an order for a flagged customer, explaining why it was blocked."*

> **Joule → User:**
> *"Done:*
> - ✅ *When Sales Order creation is blocked due to Credit Risk Flag, a descriptive error message is shown: 'This customer is currently under credit review. Contact your credit manager to proceed.'*
> - ✅ *I've also created a custom analytical query showing all flagged customers with their open orders and outstanding receivables*
> - ✅ *Industry Sub-Segment is available in the Business Partner analytical data source for customer segmentation reporting"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create custom fields on Business Partner | Custom Fields API (OData V4) — BP context | ✅ Dropdown (5 values) + Checkbox on BP |
| 2 | Activate fields | Custom Fields app (F1481) | ✅ Fields active on BP screen |
| 3 | Create custom logic (BAdI) on Sales Order | Custom Logic app (F1398) — SO creation BAdI: check BP Credit Risk Flag | ✅ SO creation blocked when flag = true |
| 4 | Configure error message | Custom Logic — return descriptive error text | ✅ User sees clear error message |
| 5 | Custom analytical query (optional) | Custom Analytical Queries app (F2723) — flagged customers | ✅ Report available |
| 6 | Enable analytics (optional) | Custom CDS view for Industry Sub-Segment | ✅ Segmentation reporting enabled |

---

### Use Case 2D — Material Master: Hazardous Material Class & Storage Temperature Range

#### Business Need

> **User → Joule:**
> *"On our material master, I need a Hazardous Material Class dropdown — Class 1 Explosives, Class 2 Gases, Class 3 Flammable Liquids, Class 6 Toxic, Class 8 Corrosive, Non-Hazardous — and a Storage Temperature Range text field (e.g., '2–8°C'). The hazmat class should auto-populate on the Sales Order item and the Outbound Delivery item so the warehouse knows how to handle and ship the product."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Material Master** — Header. Two fields: Hazardous Material Class (dropdown, 6 values), Storage Temperature Range (text, 20 chars). Additionally, Hazardous Material Class should be readable on Sales Order Item and Outbound Delivery Item via Custom Logic (determination from material master on document creation). |
| **Propose** | *"I'll add two fields to the Material Master. Hazardous Material Class will also be determined on the Sales Order Item and Outbound Delivery Item automatically:*<br>*1. Hazardous Material Class (dropdown) — 6 classes*<br>*2. Storage Temperature Range (text) — free text*<br>*On SO and Delivery item creation, Hazardous Material Class will be auto-populated from the material."* |
| **User confirms** | *"Go ahead."* |
| **Create** | Extension project → 2 fields on Material Master → extend Hazmat Class to SO Item + Delivery Item → custom logic for determination → activate |
| **Confirm** | ✅ Fields active on Material Master. Hazmat Class auto-determined on SO Item and Delivery Item. |

#### Optional Follow-Up

> **User → Joule:** *"Add a validation: if a sales order contains any item with Hazardous Material Class ≠ Non-Hazardous, the Carrier Preference on the order header must not be 'Customer Pickup'."*

> **Joule → User:**
> *"Done:*
> - ✅ *Cross-field validation via Custom Logic (BAdI): if any SO item has Hazardous Material Class ≠ `Non-Hazardous`, and the SO header Carrier Preference = `Customer Pickup`, the save is blocked with an error: 'Hazardous materials cannot be shipped via Customer Pickup. Please select a certified carrier.'*
> - ✅ *This validation references the Carrier Preference field from Use Case 2A — showing how custom fields can interact across extensions*
> - ✅ *Storage Temperature Range is included in the Outbound Delivery pick list report for warehouse operators"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create custom fields on Material Master | Custom Fields API (OData V4) — Material context | ✅ Dropdown (6 values) + Text (20 chars) on Material |
| 2 | Extend Hazmat Class to Sales Order Item | Custom Fields API (OData V4) — SO Item context | ✅ Field on SO Item |
| 3 | Extend Hazmat Class to Outbound Delivery Item | Custom Fields API (OData V4) — Delivery Item context | ✅ Field on Delivery Item |
| 4 | Create determination logic: Material → SO Item | Custom Logic app (F1398) — BAdI: copy from material on SO item creation | ✅ Auto-populated on SO item |
| 5 | Create determination logic: Material → Delivery Item | Custom Logic app (F1398) — BAdI: copy from material on delivery creation | ✅ Auto-populated on Delivery item |
| 6 | Activate | Custom Fields app (F1481) | ✅ Fields active on Material, SO Item, Delivery Item |
| 7 | Cross-field validation (optional) | Custom Logic app (F1398) — BAdI: hazmat + carrier check on SO save | ✅ Blocks Customer Pickup for hazmat items |
| 8 | Include in pick list (optional) | Custom Fields — Delivery Item report context | ✅ Storage Temp visible in pick list |

---

### Use Case 2E — Sales Order Item: Special Handling Code & Promised Ship Date

#### Business Need

> **User → Joule:**
> *"At the sales order line-item level, I need a Special Handling Code dropdown — Fragile, Heavy Lift, Temperature Controlled, Oversized, Standard — and a Promised Ship Date field. Both should propagate to the Outbound Delivery item so the warehouse team sees them during picking and packing."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Sales Order** — **Item** level. Two fields: Special Handling Code (dropdown, 5 values), Promised Ship Date (date). Document flow propagation: SO Item → Delivery Item. |
| **Propose** | *"I'll add two fields to the Sales Order Item with propagation to the Outbound Delivery Item:*<br>*1. Special Handling Code (dropdown) — Fragile, Heavy Lift, Temperature Controlled, Oversized, Standard*<br>*2. Promised Ship Date (date) — when the item was promised to ship*<br>*Both will auto-copy when a delivery is created from the sales order."* |
| **User confirms** | *"Yes."* |
| **Create** | Extension project → 2 fields on SO Item → extend to Delivery Item → configure propagation → activate |
| **Confirm** | ✅ Both fields active on SO Item. Values propagate to Delivery Item. |

#### Optional Follow-Up

> **User → Joule:** *"Default Special Handling Code to 'Standard' and highlight it in red on the delivery if it's anything other than Standard."*

> **Joule → User:**
> *"Done:*
> - ✅ *Determination rule: Special Handling Code defaults to `Standard` on new SO items*
> - ✅ *Custom Logic (BAdI) on Outbound Delivery: items with Special Handling Code ≠ `Standard` are flagged with a warning icon in the delivery Fiori app*
> - ✅ *Promised Ship Date is included in the delivery due list analytical query for logistics planning"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create custom fields on Sales Order Item | Custom Fields API (OData V4) — SO Item context | ✅ Dropdown (5 values) + Date on SO Item |
| 2 | Extend fields to Outbound Delivery Item | Custom Fields API (OData V4) — Delivery Item context | ✅ Both fields on Delivery Item |
| 3 | Configure propagation: SO Item → Delivery Item | Document flow propagation in Custom Fields app | ✅ Values copy when delivery created |
| 4 | Activate | Custom Fields app (F1481) | ✅ Fields active on SO Item and Delivery Item |
| 5 | Configure default (optional) | Custom Logic app (F1398) — default `Standard` on SO Item creation | ✅ Defaults on new items |
| 6 | Visual indicator (optional) | Custom Logic — flag non-standard items on delivery | ✅ Warning shown for special handling |
| 7 | Analytical query (optional) | Custom Analytical Queries app (F2723) — delivery due list | ✅ Promised Ship Date in logistics reporting |

---

### Use Case 2F — Journal Entry: Audit Reference & Regulatory Classification

#### Business Need

> **User → Joule:**
> *"On journal entries, our finance team needs an Audit Reference text field — for linking to external audit work papers — and a Regulatory Classification dropdown: IFRS, US-GAAP, Local GAAP, Tax, Intercompany Elimination. These are essential for our year-end close and external audit."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Journal Entry** — Header. Two fields: Audit Reference (text, 60 chars), Regulatory Classification (dropdown, 5 values). No document flow propagation (journal entries don't have successor documents in the same way). |
| **Propose** | *"I'll add two fields to the Journal Entry Header:*<br>*1. Audit Reference (text) — for linking to audit work papers*<br>*2. Regulatory Classification (dropdown) — IFRS, US-GAAP, Local GAAP, Tax, Intercompany Elimination*<br>*These will be available in the Manage Journal Entries Fiori app and via API."* |
| **User confirms** | *"Yes, go ahead."* |
| **Create** | Extension project → 2 fields on Journal Entry Header → activate |
| **Confirm** | ✅ Both fields active on Journal Entry. |

#### Optional Follow-Up

> **User → Joule:** *"Make Regulatory Classification mandatory on all journal entries. And create an analytical view that groups journal entries by classification with total debit/credit amounts."*

> **Joule → User:**
> *"Done:*
> - ✅ *Validation rule via Custom Logic (BAdI): Regulatory Classification is mandatory — journal entry cannot be posted without a value*
> - ✅ *Custom CDS view created: `ZZ_JournalByRegClass` — groups journal entries by Regulatory Classification with sum of debit and credit amounts*
> - ✅ *Custom Analytical Query built on top of the CDS view — available in the Fiori Analytical Queries app for the finance team*
> - ✅ *Audit Reference is searchable in the Manage Journal Entries list — auditors can find entries by reference"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create custom fields on Journal Entry Header | Custom Fields API (OData V4) — Journal Entry context | ✅ Text (60 chars) + Dropdown (5 values) on Journal Entry |
| 2 | Activate | Custom Fields app (F1481) | ✅ Fields active |
| 3 | Mandatory validation (optional) | Custom Logic app (F1398) — BAdI: require Regulatory Classification on post | ✅ Posting blocked if blank |
| 4 | Custom CDS view (optional) | Custom CDS Views app (F2170) — `ZZ_JournalByRegClass` | ✅ Analytical view created |
| 5 | Custom analytical query (optional) | Custom Analytical Queries app (F2723) — built on CDS view | ✅ Report available to finance team |
| 6 | Enable search (optional) | Custom Fields — enable Audit Reference in list filter | ✅ Searchable in journal entry list |

---

### Use Case 2G — Production Order: Quality Hold Reason & Batch Disposition

#### Business Need

> **User → Joule:**
> *"On production orders, our quality team needs a Quality Hold Reason dropdown — Material Defect, Process Deviation, Equipment Calibration, Supplier Issue, Pending Lab Results — and a Batch Disposition dropdown — Released, On Hold, Rejected, Quarantine. When a production order is put on quality hold, it should block the creation of outbound deliveries for that batch."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Production Order** — Header. Two fields: Quality Hold Reason (dropdown, 5 values), Batch Disposition (dropdown, 4 values). Custom logic: block outbound delivery creation when Batch Disposition ∈ {On Hold, Rejected, Quarantine}. |
| **Propose** | *"I'll add two fields to the Production Order Header:*<br>*1. Quality Hold Reason (dropdown) — 5 reasons*<br>*2. Batch Disposition (dropdown) — Released, On Hold, Rejected, Quarantine*<br>*I'll also add custom logic to block outbound delivery creation when the batch is not released."* |
| **User confirms** | *"Go ahead."* |
| **Create** | Extension project → 2 fields on Production Order Header → custom logic BAdI on Delivery creation → activate |
| **Confirm** | ✅ Both fields active on Production Order. Delivery creation blocked for non-released batches. |

#### Optional Follow-Up

> **User → Joule:** *"When Batch Disposition changes from 'On Hold' to 'Released', send a notification to the warehouse team that the batch is ready for shipment."*

> **Joule → User:**
> *"Done:*
> - ✅ *Custom Logic (BAdI) on Production Order save: when Batch Disposition changes from `On Hold` to `Released`, a workflow notification is triggered to the warehouse team*
> - ✅ *The notification includes the Production Order number, material, batch, and quantity*
> - ✅ *Quality Hold Reason is available in a custom CDS view for quality analytics — defect trending by reason, hold duration, disposition rates"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create custom fields on Production Order Header | Custom Fields API (OData V4) — Production Order context | ✅ Two dropdowns on Production Order |
| 2 | Activate fields | Custom Fields app (F1481) | ✅ Fields active |
| 3 | Custom logic: block delivery for non-released | Custom Logic app (F1398) — BAdI on Delivery creation: check Batch Disposition | ✅ Delivery blocked when not Released |
| 4 | Custom logic: notification on disposition change (optional) | Custom Logic app (F1398) — BAdI on Production Order save: detect status change | ✅ Notification sent on Hold → Released |
| 5 | Custom CDS view (optional) | Custom CDS Views app (F2170) — quality analytics | ✅ Hold reason trending available |

---

### Use Case 2H — Billing Document Item: Revenue Recognition Category & Deferral Period

#### Business Need

> **User → Joule:**
> *"On billing document line items, finance needs a Revenue Recognition Category dropdown — Point-in-Time, Over-Time, Subscription, Usage-Based, Milestone — and a Deferral Period field (number of months). This is critical for ASC 606 compliance. The billing document gets these values from the sales order item."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Entity: **Sales Order** — **Item** level (origin) → **Billing Document** — **Item** level (propagated). Two fields: Revenue Recognition Category (dropdown, 5 values), Deferral Period (number, months). Document flow propagation: SO Item → Billing Item. |
| **Propose** | *"I'll add two fields to the Sales Order Item, propagated to the Billing Document Item:*<br>*1. Revenue Recognition Category (dropdown) — Point-in-Time, Over-Time, Subscription, Usage-Based, Milestone*<br>*2. Deferral Period (number) — months for revenue deferral*<br>*Values auto-copy from SO Item to Billing Item when the invoice is created."* |
| **User confirms** | *"Yes, and default Revenue Recognition Category from the material master if possible."* |
| **Create** | Extension project → 2 fields on SO Item → extend to Billing Item → propagation → determination from material → activate |
| **Confirm** | ✅ Both fields active on SO Item and Billing Item. RevRec Category defaults from material. Values propagate SO → Billing. |

#### Optional Follow-Up

> **User → Joule:** *"Make Revenue Recognition Category mandatory on the billing item. And create a report showing revenue by category and deferral period."*

> **Joule → User:**
> *"Done:*
> - ✅ *Validation via Custom Logic (BAdI): Revenue Recognition Category is mandatory on Billing Document items — billing cannot be posted without a value*
> - ✅ *Custom CDS view: `ZZ_RevenueByRecCategory` — groups billed revenue by Recognition Category and Deferral Period*
> - ✅ *Custom Analytical Query available for the finance team in the Fiori analytics app"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create custom fields on Sales Order Item | Custom Fields API (OData V4) — SO Item context | ✅ Dropdown (5 values) + Number on SO Item |
| 2 | Extend fields to Billing Document Item | Custom Fields API (OData V4) — Billing Item context | ✅ Both fields on Billing Item |
| 3 | Configure propagation: SO Item → Billing Item | Document flow propagation in Custom Fields app | ✅ Values copy when invoice created from SO |
| 4 | Determination from material (optional) | Custom Logic app (F1398) — BAdI: default RevRec Category from material | ✅ Auto-populated on SO item |
| 5 | Activate | Custom Fields app (F1481) | ✅ Fields active on SO Item and Billing Item |
| 6 | Mandatory on billing (optional) | Custom Logic app (F1398) — BAdI: validate on billing post | ✅ Billing blocked if blank |
| 7 | Custom CDS view (optional) | Custom CDS Views app (F2170) — revenue analytics | ✅ Revenue by category report |
| 8 | Analytical query (optional) | Custom Analytical Queries app (F2723) | ✅ Available in Fiori analytics |

---

### Use Case Summary — Scenario 2

| Use Case | Business Object | Level | Fields | Propagation | Key Capabilities Demonstrated |
|---|---|---|---|---|---|
| **2A** *(primary)* | Sales Order | Header | Carrier Preference (dropdown) | SO → Delivery → Billing | Document flow propagation across 3 document types, determination from customer master |
| **2B** | Purchase Requisition / Purchase Order | Header | Sustainability Certification (dropdown), Vendor Rating Override (text) | PR → PO | Procurement flow propagation, conditional mandatory via BAdI, custom CDS view |
| **2C** | Business Partner | Header | Industry Sub-Segment (dropdown), Credit Risk Flag (checkbox) | — (master data) | Master data extension, cross-entity BAdI logic (blocks SO creation), analytical query |
| **2D** | Material Master | Header | Hazardous Material Class (dropdown), Storage Temperature Range (text) | Material → SO Item, Material → Delivery Item | Master data → transactional determination, cross-field validation with Use Case 2A |
| **2E** | Sales Order | Item | Special Handling Code (dropdown), Promised Ship Date (date) | SO Item → Delivery Item | Item-level propagation, visual indicators on delivery, logistics analytics |
| **2F** | Journal Entry | Header | Audit Reference (text), Regulatory Classification (dropdown) | — (no successor) | Finance extension, custom CDS view + analytical query, mandatory on posting |
| **2G** | Production Order | Header | Quality Hold Reason (dropdown), Batch Disposition (dropdown) | — (blocks delivery) | Quality management, cross-entity blocking logic, status change notification |
| **2H** | Sales Order / Billing Document | Item | Revenue Recognition Category (dropdown), Deferral Period (number) | SO Item → Billing Item | Revenue recognition, determination from material, ASC 606 compliance reporting |

> **Key Takeaway:** S/4HANA Public Cloud extensions span the full spectrum of ERP operations — **sales** (2A, 2E), **procurement** (2B), **master data** (2C, 2D), **finance** (2F, 2H), **manufacturing/quality** (2G) — and leverage capabilities beyond simple field creation: **document flow propagation**, **Custom Logic (BAdIs)** for cross-entity validation and determination, **Custom CDS Views** for analytics, and **Custom Analytical Queries** for reporting. Joule handles all of them with the same agent-driven 5-step flow.

### Document Flow Propagation — S/4HANA Internal

A key capability of S/4HANA-only field extension is **document flow propagation** — custom fields automatically copy from one document type to the next:

```
┌─────────────────┐         ┌──────────────────┐         ┌──────────────────┐
│   Sales Order   │────────▶│ Outbound Delivery│────────▶│ Billing Document │
│                 │  copy   │                  │  copy   │                  │
│ Carrier: FedEx  │────────▶│ Carrier: FedEx   │────────▶│ Carrier: FedEx   │
└─────────────────┘         └──────────────────┘         └──────────────────┘
```

Supported propagation paths within S/4HANA:

| Source Document | Successor Document | Header | Item |
|---|---|---|---|
| Sales Order | Outbound Delivery | ✅ | ✅ |
| Sales Order | Billing Document | ✅ | ✅ |
| Purchase Requisition | Purchase Order | ✅ | ✅ |
| Sales Order | Sales Order (copy) | ✅ | ✅ |
| Outbound Delivery | Billing Document | ✅ | ✅ |

### User Interaction Summary (Scenario 2)

| Step | Who Acts | User Input |
|---|---|---|
| 1 | User | Describe business need (1–2 sentences) |
| 2 | Agent (Joule) | User provides dropdown values + confirms plan |
| 3–4 | Agent (Joule) | **None** — fully automated |
| 5 | Agent (Joule) | **None** — optional follow-up |

**Total user inputs: ~2–3 interactions** *(consistent across all use cases)*

---

## Scenario 3 — Combination: Sales Cloud V2 + S/4HANA Public Cloud

### Overview

The user needs to add custom fields that span **both SAP Sales Cloud V2 and SAP S/4HANA Public Cloud**. A field created in Sales Cloud (e.g., on a Sales Quote) must automatically flow to S/4HANA (e.g., on a Sales Order) when the quote is converted — and optionally propagate further through the S/4HANA document lifecycle (Delivery, Billing).

This is the most complex scenario, managed through the **SAP Extensibility Portal**, which serves as the central control plane for cross-application field extensions.

> **Running Example:** This scenario uses the **Account Fulfillment** field on the **Sales Quote** — the same field and business object used throughout the [Sales Quote Custom Fields](./Sales_Quote_Custom_Fields.md) test scenarios. Account Fulfillment defines the fulfillment method or channel (Direct, Warehouse, Drop-Ship, etc.) and must flow from the Sales Quote in Sales Cloud through the entire Quote-to-Cash lifecycle in S/4HANA.

### When to Use This Scenario

| Situation | Example |
|---|---|
| Quote-to-Order field flow | A field set on a Sales Quote in Sales Cloud must appear on the Sales Order in S/4HANA |
| Full Quote-to-Cash lifecycle | A field must persist across Quote → Order → Delivery → Invoice |
| Account/Partner data sync | Account-level attributes in Sales Cloud mapped to Business Partner in S/4HANA |
| Fulfillment routing from CRM to ERP | **Account Fulfillment** decided in Sales Cloud, used by warehouse in S/4HANA |
| Cross-system reporting consistency | Same field available for reporting in both Sales Cloud and S/4HANA |

### Architecture

```
┌──────────────────────────┐                    ┌──────────────────────────┐
│   SAP Sales Cloud V2     │                    │  SAP S/4HANA Public Cloud│
│                          │                    │                          │
│  Sales Quote             │   Extensibility    │  Sales Order             │
│  ┌────────────────────┐  │     Portal         │  ┌────────────────────┐  │
│  │ Custom Field:      │──┼────────────────────┼─▶│ Mapped Field:      │  │
│  │ Account            │  │   (orchestrates    │  │ Account            │  │
│  │ Fulfillment        │  │    creation +      │  │ Fulfillment        │  │
│  └────────────────────┘  │    mapping)        │  └─────────┬──────────┘  │
│                          │                    │            │              │
│  Key User                │                    │   Document Flow          │
│  Extensibility API       │                    │   Propagation            │
│  (OData V2)              │                    │            │              │
└──────────────────────────┘                    │  ┌─────────▼──────────┐  │
                                                │  │ Outbound Delivery  │  │
                                                │  │ Account            │  │
                                                │  │ Fulfillment        │  │
                                                │  └─────────┬──────────┘  │
                                                │            │              │
                                                │  ┌─────────▼──────────┐  │
                                                │  │ Billing Document   │  │
                                                │  │ Account            │  │
                                                │  │ Fulfillment        │  │
                                                │  └────────────────────┘  │
                                                └──────────────────────────┘
```

### Supported Cross-Application Flows

| Source Application | Source Entity | Successor Application | Successor Entity |
|---|---|---|---|
| SAP Sales Cloud V2 | Sales Quote (Header) | SAP S/4HANA Public Cloud | Sales Order (Header) |
| SAP Sales Cloud V2 | Sales Quote (Item) | SAP S/4HANA Public Cloud | Sales Order (Item) |
| SAP Sales Cloud V2 | Account | SAP S/4HANA Public Cloud | Business Partner |
| SAP Sales Cloud V2 | Opportunity | SAP S/4HANA Public Cloud | Sales Order |

Once the field reaches S/4HANA, it can further propagate via S/4HANA document flow:

| S/4HANA Source | S/4HANA Successor | Header | Item |
|---|---|---|---|
| Sales Order | Outbound Delivery | ✅ | ✅ |
| Sales Order | Billing Document | ✅ | ✅ |
| Outbound Delivery | Billing Document | ✅ | ✅ |

### APIs Used (Cross-Application)

| Layer | API | Purpose | Protocol |
|---|---|---|---|
| **Orchestration** | Extensibility Portal REST API | Project creation, field definition, successor mapping, activation | REST |
| **SAP Sales Cloud V2** | Key User Extensibility API | Create/manage custom fields on Sales Cloud entities | OData V2 |
| **SAP Sales Cloud V2** | Business Object OData API | Read entity metadata, validate entity availability | OData V2 |
| **SAP S/4HANA Public Cloud** | Custom Fields API | Create corresponding extension fields in S/4HANA entities | OData V4 |
| **SAP S/4HANA Public Cloud** | Custom Logic API | Attach determination/validation rules to custom fields | RAP-based |
| **Cross-App** | Successor Mapping API (Extensibility Portal) | Link Sales Cloud fields to S/4HANA entities | REST |

---

### Use Cases by Cross-Application Flow

Scenario 3 covers **every supported cross-application mapping** between Sales Cloud V2 and S/4HANA Public Cloud. Below are detailed use cases for each flow, demonstrating both the cross-app mapping via the Extensibility Portal and the subsequent S/4HANA document flow propagation.

---

### Use Case 3A — Sales Quote Header → Sales Order Header: Account Fulfillment *(Primary Example)*

> This is the **primary running example** for Scenario 3, demonstrating the full **Quote-to-Cash lifecycle** — the same field and business object used throughout the [Sales Quote Custom Fields](./Sales_Quote_Custom_Fields.md) test scenarios.

#### Flow — 5 Steps

##### Step 1 — User States the Business Need

> **User → Joule:**
> *"I need the account fulfillment method on my sales quotes. When the quote converts to a sales order in S/4HANA, the fulfillment method should carry over. The warehouse team also needs to see it on the delivery, and finance needs it on the billing document."*

- Joule interprets the intent and identifies:
  - **Source entity:** Sales Cloud V2 → Sales Quote (Header)
  - **Target use case:** Full Quote-to-Cash lifecycle
  - **Field concept:** Account Fulfillment (dropdown)
  - **Cross-app mapping:** Sales Quote (Sales Cloud) → Sales Order (S/4HANA)
  - **Document flow propagation:** Sales Order → Delivery → Billing (within S/4HANA)

##### Step 2 — Agent Proposes the Extension Plan

> **Joule → User:**
> *"I'll add **Account Fulfillment** to the Sales Quote in Sales Cloud and map it through the full document chain in S/4HANA. Here's the plan:*
>
> | # | Document | System | Action |
> |---|---|---|---|
> | 1 | **Sales Quote** (Header) | SAP Sales Cloud V2 | Create field — Dropdown |
> | 2 | **Sales Order** (Header) | SAP S/4HANA Public Cloud | Map from Sales Quote via Extensibility Portal |
> | 3 | **Outbound Delivery** (Header) | SAP S/4HANA Public Cloud | Propagate from Sales Order (document flow) |
> | 4 | **Billing Document** (Header) | SAP S/4HANA Public Cloud | Propagate from Sales Order (document flow) |
>
> *Full lifecycle:*
> ```
> Sales Quote (Sales Cloud) → Sales Order (S/4HANA) → Delivery → Invoice
>        Account Fulfillment carries through the entire chain
> ```
>
> *What values should the Account Fulfillment dropdown have?"*

- **User → Joule:** *"Direct, Warehouse, Drop-Ship, Third-Party, Digital, Marketplace."*
- **User → Joule:** *"Go ahead."*

##### Step 3 — Agent Creates the Extension

The agent executes **without user intervention**:

1. **Creates extension project** in the Extensibility Portal (*"Quote Account Fulfillment Extension"*)
2. **Adds Account Fulfillment** dropdown (6 values) on Sales Quote Header in Sales Cloud
3. **Configures successor mapping** — links Sales Cloud Sales Quote field to S/4HANA Sales Order Header
4. **Extends field** to Outbound Delivery Header in S/4HANA
5. **Extends field** to Billing Document Header in S/4HANA
6. **Configures document flow propagation** in S/4HANA: Sales Order → Delivery, Sales Order → Billing
7. **Activates** the extension across both systems

```
API Call Sequence:

1. Joule → Extensibility Portal REST API
   POST /projects
   Body: { name: "Quote Account Fulfillment Extension", sourceApp: "SalesCloudV2", successorApp: "S4HCPublic" }

2. Joule → Extensibility Portal REST API
   POST /projects/{id}/fields
   Body: { fieldName: "AccountFulfillment", type: "Dropdown", values: ["Direct","Warehouse","Drop-Ship","Third-Party","Digital","Marketplace"], entity: "SalesQuoteHeader" }

3. Extensibility Portal → SAP Sales Cloud V2 Key User Extensibility API
   Creates the custom field on the Sales Quote Header entity in Sales Cloud

4. Extensibility Portal → SAP S/4HANA Public Cloud Custom Fields API
   Creates the mapped field on the Sales Order Header entity in S/4HANA

5. Joule → S/4HANA Custom Fields API
   Extends field to Outbound Delivery Header and Billing Document Header

6. Joule → S/4HANA Document Flow Propagation Configuration
   Configures value copy: Sales Order → Delivery, Sales Order → Billing

7. Joule → Extensibility Portal REST API
   POST /projects/{id}/activate
   Activates the extension across both systems
```

##### Step 4 — Agent Confirms

> **Joule → User:**
> *"Done! Account Fulfillment is now active across the full Quote-to-Cash lifecycle:*
>
> | # | Document | System | Field Status | Propagation |
> |---|---|---|---|---|
> | 1 | Sales Quote | SAP Sales Cloud V2 | ✅ Active — Dropdown (6 values) | — (origin) |
> | 2 | Sales Order | SAP S/4HANA Public Cloud | ✅ Active — Mapped from Sales Quote | ← Cross-app (Extensibility Portal) |
> | 3 | Outbound Delivery | SAP S/4HANA Public Cloud | ✅ Active — Propagated from Sales Order | ← Document flow (S/4HANA) |
> | 4 | Billing Document | SAP S/4HANA Public Cloud | ✅ Active — Propagated from Sales Order | ← Document flow (S/4HANA) |
>
> *Full lifecycle test:*
> ```
> Quote (Drop-Ship) → Sales Order (Drop-Ship) → Delivery (Drop-Ship) → Invoice (Drop-Ship)
> ```
>
> *Extension Project:* `PROJ-EXT-20260311-001` — Quote Account Fulfillment Extension
>
> *Would you like me to:*
> - *Make the field mandatory on the Sales Quote?*
> - *Add a defaulting rule from the Account master?*
> - *Enable the field for reporting in both systems?*"

##### Step 5 — Optional Follow-Up

> **User → Joule:** *"Make it mandatory and default from the Account."*

> **Joule → User:**
> *"Done:*
> - ✅ *Account Fulfillment is now **mandatory** on the Sales Quote — reps cannot save without selecting a value*
> - ✅ *Default value is copied from the Account's Account Fulfillment field when a new quote is created — rep can override*
> - ✅ *If the Account has no value, the field is blank but still mandatory — rep must select one"*

#### End-to-End Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Extensibility Portal REST API — `POST /projects` | Project created with source app (Sales Cloud V2) and successor app (S/4HANA Public Cloud) |
| 2 | Add Account Fulfillment field to Sales Quote Header | Extensibility Portal REST API — `POST /projects/{id}/fields` | ✅ Dropdown with 6 values |
| 3 | Sales Cloud field creation | Key User Extensibility API (OData V2) — triggered by Extensibility Portal | ✅ Field appears on Sales Quote screen, dropdown has 6 values |
| 4 | S/4HANA successor field creation | Custom Fields API (OData V4) — triggered by Extensibility Portal | ✅ Field appears on Sales Order Header in S/4HANA |
| 5 | Extend field to Outbound Delivery | Custom Fields API (OData V4) | ✅ Field appears on Outbound Delivery Header |
| 6 | Extend field to Billing Document | Custom Fields API (OData V4) | ✅ Field appears on Billing Document Header |
| 7 | Configure propagation: SO → Delivery | S/4HANA Document Flow configuration | ✅ Value copies when delivery is created from sales order |
| 8 | Configure propagation: SO → Billing | S/4HANA Document Flow configuration | ✅ Value copies when invoice is created from sales order |
| 9 | Activate extension | Extensibility Portal REST API — `POST /projects/{id}/activate` | ✅ Extension active in both systems |
| 10 | Set field as mandatory (optional) | Sales Cloud Screen Adaptation / Business Rules | ✅ Validation error if blank on save |
| 11 | Configure defaulting (optional) | Sales Cloud Determination Rule — copy from Account master | ✅ Auto-populated on new quote creation |
| 12 | End-to-end validation | Create Quote with `Drop-Ship` → Convert to SO → Create Delivery → Create Invoice | ✅ All 4 documents show `Drop-Ship` |

---

### Use Case 3B — Sales Quote Header → Sales Order Header: Payment Terms Override & Credit Approval Status

> **Cross-app flow:** Sales Quote (Header) → Sales Order (Header) — same mapping as 3A but demonstrating **multiple fields** and **cross-system business rules**.

#### Business Need

> **User → Joule:**
> *"Our sales reps negotiate payment terms during quoting. I need a Payment Terms Override dropdown on the Sales Quote — Net 30, Net 45, Net 60, Net 90, Prepaid — and a Credit Approval Status field — Pending, Approved, Rejected, Waived. When the quote converts to an S/4HANA sales order, both should carry over. The payment terms should actually drive the S/4HANA sales order payment terms, and orders with Credit Approval Status = 'Rejected' should be blocked from delivery."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Source: **Sales Quote** Header (Sales Cloud). Successor: **Sales Order** Header (S/4HANA). Two fields: Payment Terms Override (dropdown, 5 values), Credit Approval Status (dropdown, 4 values). Cross-app mapping via Extensibility Portal. Custom Logic in S/4HANA: (1) populate standard Payment Terms from override, (2) block delivery when Credit Approval Status = Rejected. |
| **Propose** | *"I'll add two fields to the Sales Quote Header, mapped to the Sales Order Header in S/4HANA:*<br>*1. Payment Terms Override (dropdown) — Net 30, Net 45, Net 60, Net 90, Prepaid*<br>*2. Credit Approval Status (dropdown) — Pending, Approved, Rejected, Waived*<br>*On the S/4HANA side, Payment Terms Override will drive the standard payment terms field, and Rejected status will block delivery creation."* |
| **User confirms** | *"Go ahead."* |
| **Create** | Extensibility Portal project → 2 fields on Sales Quote Header → successor mapping to SO Header → Custom Logic BAdIs in S/4HANA → activate |
| **Confirm** | ✅ Both fields active on Sales Quote and Sales Order. Payment terms determination + delivery block logic active in S/4HANA. |

#### Optional Follow-Up

> **User → Joule:** *"Default Credit Approval Status to 'Pending' on new quotes. And propagate both fields to the Billing Document so finance can see the negotiated terms."*

> **Joule → User:**
> *"Done:*
> - ✅ *Credit Approval Status defaults to `Pending` on new Sales Quotes*
> - ✅ *Both fields extended to Billing Document Header in S/4HANA with document flow propagation from Sales Order*
> - ✅ *Full chain: Quote → Sales Order → Delivery → Billing — all carry both fields*
> - ✅ *Custom CDS view in S/4HANA: billing documents grouped by Payment Terms Override for revenue timing analysis"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Extensibility Portal REST API — `POST /projects` | ✅ Project created |
| 2 | Add 2 fields to Sales Quote Header | Extensibility Portal REST API — `POST /projects/{id}/fields` | ✅ Both dropdowns on Sales Quote |
| 3 | Sales Cloud field creation | Key User Extensibility API (OData V2) | ✅ Fields on Sales Quote screen |
| 4 | S/4HANA successor field creation | Custom Fields API (OData V4) — triggered by Extensibility Portal | ✅ Fields on Sales Order Header |
| 5 | Custom Logic: Payment Terms determination | Custom Logic app (F1398) — BAdI: map override to standard PT field | ✅ Standard payment terms populated from override |
| 6 | Custom Logic: Delivery block | Custom Logic app (F1398) — BAdI on Delivery: block when Credit Approval = Rejected | ✅ Delivery creation blocked |
| 7 | Extend to Billing Document (optional) | Custom Fields API + Document Flow propagation | ✅ Fields on Billing Document |
| 8 | Default value (optional) | Sales Cloud Determination Rule — default `Pending` | ✅ New quotes default to Pending |
| 9 | Activate | Extensibility Portal REST API — `POST /projects/{id}/activate` | ✅ Active in both systems |
| 10 | End-to-end validation | Quote (Net 60, Approved) → SO → Delivery → Invoice | ✅ All documents carry both values; SO has standard PT = Net 60 |

---

### Use Case 3C — Sales Quote Item → Sales Order Item: Warranty Type & Service Level

> **Cross-app flow:** Sales Quote (**Item**) → Sales Order (**Item**) — demonstrating **item-level** cross-application mapping with **S/4HANA item-level document flow propagation**.

#### Business Need

> **User → Joule:**
> *"At the quote line-item level, reps specify warranty and service terms per product. I need a Warranty Type dropdown — Standard 1-Year, Extended 2-Year, Extended 3-Year, Lifetime, None — and a Service Level dropdown — Basic, Premium, Platinum. When the quote converts to an S/4HANA sales order, these should carry over at the item level and also appear on the Outbound Delivery item and Billing Document item."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Source: **Sales Quote** Item (Sales Cloud). Successor: **Sales Order** Item (S/4HANA). Two fields: Warranty Type (dropdown, 5 values), Service Level (dropdown, 3 values). Cross-app item-level mapping. S/4HANA document flow propagation: SO Item → Delivery Item → Billing Item. |
| **Propose** | *"I'll add two fields to the Sales Quote Item, mapped to the Sales Order Item in S/4HANA, with full item-level propagation:*<br><br>*Fields:*<br>*1. Warranty Type (dropdown) — Standard 1-Year, Extended 2-Year, Extended 3-Year, Lifetime, None*<br>*2. Service Level (dropdown) — Basic, Premium, Platinum*<br><br>*Document chain (item level):*<br>`Quote Item → SO Item → Delivery Item → Billing Item`"* |
| **User confirms** | *"Yes, proceed."* |
| **Create** | Extensibility Portal project → 2 fields on Sales Quote Item → successor mapping to SO Item → extend to Delivery Item + Billing Item → item-level propagation → activate |
| **Confirm** | ✅ Both fields active on Sales Quote Item, Sales Order Item, Delivery Item, Billing Item. |

#### Optional Follow-Up

> **User → Joule:** *"Default Warranty Type from the material master — some products have a default warranty. And include Warranty Type on the Sales Quote PDF so the customer sees it."*

> **Joule → User:**
> *"Done:*
> - ✅ *Determination rule in S/4HANA: Warranty Type defaults from a custom field on the Material Master when a Sales Order item is created (if no value was passed from the quote, the material default is used)*
> - ✅ *Warranty Type and Service Level are included on the Sales Quote PDF output template in Sales Cloud*
> - ✅ *Custom CDS view in S/4HANA: billing items grouped by Warranty Type for warranty cost analysis*
> - ✅ *Both fields are in the Sales Cloud Quote Item analytics data source"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Extensibility Portal REST API — `POST /projects` | ✅ Project created |
| 2 | Add 2 fields to Sales Quote Item | Extensibility Portal REST API — `POST /projects/{id}/fields` (entity: SalesQuoteItem) | ✅ Both dropdowns on Quote line items |
| 3 | Sales Cloud field creation | Key User Extensibility API (OData V2) — Quote Item entity | ✅ Fields on Sales Quote Item screen |
| 4 | S/4HANA successor field creation | Custom Fields API (OData V4) — SO Item context | ✅ Fields on Sales Order Item |
| 5 | Extend to Delivery Item | Custom Fields API (OData V4) — Delivery Item context | ✅ Fields on Delivery Item |
| 6 | Extend to Billing Item | Custom Fields API (OData V4) — Billing Item context | ✅ Fields on Billing Item |
| 7 | Configure propagation: SO Item → Delivery Item | Document flow propagation in Custom Fields app | ✅ Values copy on delivery creation |
| 8 | Configure propagation: SO Item → Billing Item | Document flow propagation in Custom Fields app | ✅ Values copy on billing creation |
| 9 | Material default (optional) | Custom Logic app (F1398) — BAdI: default from material on SO item | ✅ Auto-populated when no quote value |
| 10 | PDF template (optional) | Sales Cloud Custom Forms/Templates | ✅ Fields on quote PDF |
| 11 | Activate | Extensibility Portal REST API — `POST /projects/{id}/activate` | ✅ Active in both systems |
| 12 | End-to-end validation | Quote Item (Extended 2-Year, Premium) → SO Item → Delivery Item → Billing Item | ✅ All 4 document items carry both values |

---

### Use Case 3D — Account → Business Partner: Strategic Account Flag & Global Account Manager

> **Cross-app flow:** Account (Sales Cloud) → Business Partner (S/4HANA) — demonstrating **master data synchronization** across systems.

#### Business Need

> **User → Joule:**
> *"We classify some accounts as strategic in Sales Cloud. I need a Strategic Account Flag checkbox and a Global Account Manager text field on the Account. When the Account syncs to S/4HANA as a Business Partner, both fields should be available there too. In S/4HANA, the Strategic Account Flag should trigger enhanced credit checking and priority order processing."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Source: **Account** (Sales Cloud). Successor: **Business Partner** (S/4HANA). Two fields: Strategic Account Flag (checkbox), Global Account Manager (text, 80 chars). Cross-app master data mapping. Custom Logic in S/4HANA: enhanced credit check and priority processing for flagged BPs. |
| **Propose** | *"I'll add two fields to the Account in Sales Cloud, mapped to the Business Partner in S/4HANA:*<br>*1. Strategic Account Flag (checkbox) — triggers priority processing in S/4HANA*<br>*2. Global Account Manager (text) — name/ID of the global account manager*<br>*On the S/4HANA side, I'll configure Custom Logic to enable enhanced credit checking and priority order processing for strategic accounts."* |
| **User confirms** | *"Go ahead."* |
| **Create** | Extensibility Portal project → 2 fields on Account → successor mapping to Business Partner → Custom Logic BAdIs in S/4HANA → activate |
| **Confirm** | ✅ Both fields active on Account (Sales Cloud) and Business Partner (S/4HANA). Priority processing logic active. |

#### Optional Follow-Up

> **User → Joule:** *"Show the Strategic Account Flag on Opportunity headers in Sales Cloud so reps know they're working a strategic account. And create a report in S/4HANA showing all orders for strategic accounts."*

> **Joule → User:**
> *"Done:*
> - ✅ *Strategic Account Flag is visible on the Opportunity detail page (Account section) in Sales Cloud via screen adaptation*
> - ✅ *Custom Analytical Query in S/4HANA: all Sales Orders where the Sold-To Party has Strategic Account Flag = true, with total order value, delivery status, and billing status*
> - ✅ *Global Account Manager is searchable in both the Account list (Sales Cloud) and the Business Partner list (S/4HANA)*
> - ✅ *Both fields are in the Account analytics data source in Sales Cloud"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Extensibility Portal REST API — `POST /projects` | ✅ Project created (Account → BP mapping) |
| 2 | Add 2 fields to Account | Extensibility Portal REST API — `POST /projects/{id}/fields` (entity: Account) | ✅ Checkbox + Text on Account |
| 3 | Sales Cloud field creation | Key User Extensibility API (OData V2) — Account entity | ✅ Fields on Account screen |
| 4 | S/4HANA successor field creation | Custom Fields API (OData V4) — Business Partner context | ✅ Fields on Business Partner screen |
| 5 | Custom Logic: enhanced credit check | Custom Logic app (F1398) — BAdI: when Strategic Account Flag = true, apply enhanced credit policy | ✅ Enhanced credit active for strategic BPs |
| 6 | Custom Logic: priority order processing | Custom Logic app (F1398) — BAdI on SO creation: set priority when Sold-To is strategic | ✅ Priority flag set on SO |
| 7 | Screen adaptation (optional) | Sales Cloud Screen Adaptation — show flag on Opportunity | ✅ Visible on Opportunity |
| 8 | Analytical query (optional) | Custom Analytical Queries (F2723) — strategic account orders | ✅ Report available |
| 9 | Activate | Extensibility Portal REST API — `POST /projects/{id}/activate` | ✅ Active in both systems |
| 10 | End-to-end validation | Set Account as strategic in Sales Cloud → verify BP flag in S/4HANA → create SO → verify priority processing | ✅ Full sync confirmed |

---

### Use Case 3E — Opportunity → Sales Order: Deal Registration ID & Partner Commission Rate

> **Cross-app flow:** Opportunity (Sales Cloud) → Sales Order (S/4HANA) — demonstrating the **Opportunity-to-Order** cross-application mapping for **partner/channel** scenarios.

#### Business Need

> **User → Joule:**
> *"For our partner deals, we capture a Deal Registration ID and a Partner Commission Rate on the Opportunity in Sales Cloud. When the opportunity is won and converts to a Sales Order in S/4HANA, both values need to carry over. The commission rate should also flow to the Billing Document so finance can calculate partner payouts."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Source: **Opportunity** (Sales Cloud). Successor: **Sales Order** Header (S/4HANA). Two fields: Deal Registration ID (text, 30 chars), Partner Commission Rate (number, percentage). Cross-app mapping. S/4HANA propagation: SO Header → Billing Document Header. |
| **Propose** | *"I'll add two fields to the Opportunity, mapped to the Sales Order Header in S/4HANA:*<br>*1. Deal Registration ID (text) — unique partner deal registration number*<br>*2. Partner Commission Rate (number, %) — commission percentage for the partner*<br>*Both will propagate from the Sales Order to the Billing Document in S/4HANA for finance to use in payout calculations.*<br><br>*Document chain:*<br>`Opportunity (Sales Cloud) → Sales Order (S/4HANA) → Billing Document`"* |
| **User confirms** | *"Yes, go ahead."* |
| **Create** | Extensibility Portal project → 2 fields on Opportunity → successor mapping to SO Header → extend to Billing Document Header → propagation → activate |
| **Confirm** | ✅ Both fields active on Opportunity, Sales Order, and Billing Document. |

#### Optional Follow-Up

> **User → Joule:** *"Make Deal Registration ID mandatory on partner opportunities. And create a report in S/4HANA that shows billed revenue by Deal Registration ID with the commission rate and calculated commission amount."*

> **Joule → User:**
> *"Done:*
> - ✅ *Conditional validation in Sales Cloud: Deal Registration ID is mandatory when Opportunity Source = `Partner` or when a Partner is assigned to the opportunity*
> - ✅ *Custom CDS view in S/4HANA: `ZZ_PartnerCommissions` — joins billing documents with Deal Registration ID and Partner Commission Rate, calculates commission amount (billed revenue × rate)*
> - ✅ *Custom Analytical Query available for finance: partner commission payout report by deal, partner, and period*
> - ✅ *Both fields are in the Opportunity analytics data source in Sales Cloud for pipeline commission forecasting"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Extensibility Portal REST API — `POST /projects` | ✅ Project created (Opportunity → SO mapping) |
| 2 | Add 2 fields to Opportunity | Extensibility Portal REST API — `POST /projects/{id}/fields` (entity: Opportunity) | ✅ Text + Number on Opportunity |
| 3 | Sales Cloud field creation | Key User Extensibility API (OData V2) — Opportunity entity | ✅ Fields on Opportunity screen |
| 4 | S/4HANA successor field creation | Custom Fields API (OData V4) — Sales Order Header context | ✅ Fields on Sales Order Header |
| 5 | Extend to Billing Document Header | Custom Fields API (OData V4) — Billing Document context | ✅ Fields on Billing Document |
| 6 | Configure propagation: SO → Billing | Document flow propagation in Custom Fields app | ✅ Values copy on billing creation |
| 7 | Conditional mandatory (optional) | Sales Cloud Validation Rule — required when Source = Partner | ✅ Validation fires for partner opps |
| 8 | Custom CDS view (optional) | Custom CDS Views app (F2170) — `ZZ_PartnerCommissions` | ✅ Commission calculation view |
| 9 | Analytical query (optional) | Custom Analytical Queries (F2723) — partner payouts | ✅ Report available for finance |
| 10 | Activate | Extensibility Portal REST API — `POST /projects/{id}/activate` | ✅ Active in both systems |
| 11 | End-to-end validation | Opportunity (DR-2026-001, 12%) → won → SO → Billing | ✅ All documents carry Deal Reg ID and Commission Rate |

---

### Use Case 3F — Sales Quote Header + Item → Sales Order Header + Item: Multi-Level Extension

> **Cross-app flow:** Sales Quote Header **AND** Item → Sales Order Header **AND** Item — demonstrating a **combined header + item** cross-application extension in a single project.

#### Business Need

> **User → Joule:**
> *"I need a complete quote classification system. At the header level, a Quote Priority dropdown — Urgent, High, Normal, Low — and a Customer PO Reference text field. At the item level, a Requested Delivery Week text field (e.g., 'CW23-2026') and a Configuration ID for configured products. All four fields should flow to the corresponding Sales Order level in S/4HANA, and the item-level fields should propagate to Delivery and Billing items."*

#### Agent Execution

| Step | What Happens |
|---|---|
| **Interpret** | Source: **Sales Quote** Header + Item (Sales Cloud). Successor: **Sales Order** Header + Item (S/4HANA). Header fields: Quote Priority (dropdown, 4 values), Customer PO Reference (text, 35 chars). Item fields: Requested Delivery Week (text, 10 chars), Configuration ID (text, 40 chars). Cross-app mapping at both levels. S/4HANA item propagation: SO Item → Delivery Item → Billing Item. |
| **Propose** | *"I'll create a combined extension with fields at both the header and item level:*<br><br>*Header (Quote → Sales Order):*<br>*1. Quote Priority (dropdown) — Urgent, High, Normal, Low*<br>*2. Customer PO Reference (text) — customer's purchase order number*<br><br>*Item (Quote Item → Sales Order Item → Delivery Item → Billing Item):*<br>*3. Requested Delivery Week (text) — e.g., CW23-2026*<br>*4. Configuration ID (text) — for configured/variant products*<br><br>*All four fields mapped cross-app. Item fields propagate through the full S/4HANA document chain."* |
| **User confirms** | *"Go ahead."* |
| **Create** | Extensibility Portal project → 2 header fields + 2 item fields → successor mapping (header + item) → item-level S/4HANA propagation → activate |
| **Confirm** | ✅ All 4 fields active at appropriate levels across both systems. |

#### Optional Follow-Up

> **User → Joule:** *"When Quote Priority is 'Urgent', set the S/4HANA Sales Order delivery priority to the highest level. And make Customer PO Reference mandatory on the quote."*

> **Joule → User:**
> *"Done:*
> - ✅ *Custom Logic (BAdI) in S/4HANA: when Quote Priority = `Urgent` maps to the Sales Order, the standard Delivery Priority field is set to `01` (Highest)*
> - ✅ *Validation rule in Sales Cloud: Customer PO Reference is mandatory on the Sales Quote — cannot save without a value*
> - ✅ *Customer PO Reference is included on the Sales Quote PDF output template*
> - ✅ *Requested Delivery Week is visible in the S/4HANA Outbound Delivery pick list for logistics planning"*

#### Execution Detail

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Create extension project | Extensibility Portal REST API — `POST /projects` | ✅ Project created (multi-level) |
| 2 | Add 2 header fields to Sales Quote | Extensibility Portal REST API — `POST /projects/{id}/fields` (entity: SalesQuoteHeader) | ✅ Dropdown + Text on Quote Header |
| 3 | Add 2 item fields to Sales Quote | Extensibility Portal REST API — `POST /projects/{id}/fields` (entity: SalesQuoteItem) | ✅ Two text fields on Quote Item |
| 4 | Sales Cloud field creation (header + item) | Key User Extensibility API (OData V2) | ✅ All 4 fields on Sales Quote |
| 5 | S/4HANA successor creation (header) | Custom Fields API (OData V4) — SO Header | ✅ 2 header fields on Sales Order |
| 6 | S/4HANA successor creation (item) | Custom Fields API (OData V4) — SO Item | ✅ 2 item fields on Sales Order Item |
| 7 | Extend item fields to Delivery Item | Custom Fields API (OData V4) — Delivery Item | ✅ Fields on Delivery Item |
| 8 | Extend item fields to Billing Item | Custom Fields API (OData V4) — Billing Item | ✅ Fields on Billing Item |
| 9 | Configure item propagation: SO Item → Delivery Item | Document flow propagation | ✅ Values copy on delivery creation |
| 10 | Configure item propagation: SO Item → Billing Item | Document flow propagation | ✅ Values copy on billing creation |
| 11 | Custom Logic: priority mapping (optional) | Custom Logic app (F1398) — BAdI: Urgent → Delivery Priority 01 | ✅ Delivery priority set |
| 12 | Mandatory rule (optional) | Sales Cloud Validation Rule — Customer PO Reference required | ✅ Save blocked if blank |
| 13 | Activate | Extensibility Portal REST API — `POST /projects/{id}/activate` | ✅ Active in both systems |
| 14 | End-to-end validation | Quote (Urgent, PO-12345, items with CW23-2026 and CFG-001) → SO → Delivery → Billing | ✅ All 4 fields at all levels carry through |

---

### Use Case Summary — Scenario 3

| Use Case | Cross-App Flow | Level | Sales Cloud Fields | S/4HANA Mapping | S/4HANA Propagation | Key Capabilities |
|---|---|---|---|---|---|---|
| **3A** *(primary)* | Sales Quote → Sales Order | Header | Account Fulfillment (dropdown) | SO Header | SO → Delivery → Billing | Full Quote-to-Cash lifecycle, mandatory + defaulting |
| **3B** | Sales Quote → Sales Order | Header | Payment Terms Override (dropdown), Credit Approval Status (dropdown) | SO Header | SO → Delivery → Billing | Cross-system business rules, delivery block via BAdI, standard field determination |
| **3C** | Sales Quote → Sales Order | Item | Warranty Type (dropdown), Service Level (dropdown) | SO Item | SO Item → Delivery Item → Billing Item | Item-level cross-app mapping, material default, PDF output, warranty analytics |
| **3D** | Account → Business Partner | Header | Strategic Account Flag (checkbox), Global Account Manager (text) | Business Partner | — (master data) | Master data sync, cross-entity BAdI (priority processing, enhanced credit), cross-system reporting |
| **3E** | Opportunity → Sales Order | Header | Deal Registration ID (text), Partner Commission Rate (number) | SO Header | SO → Billing | Partner/channel scenario, commission calculation CDS view, conditional mandatory |
| **3F** | Sales Quote → Sales Order | Header + Item | Quote Priority (dropdown), Customer PO Reference (text), Requested Delivery Week (text), Configuration ID (text) | SO Header + SO Item | SO Item → Delivery Item → Billing Item | Multi-level extension in single project, standard field determination from custom field |

> **Key Takeaway:** Scenario 3 covers **every supported cross-application flow** — Sales Quote Header → SO Header (3A, 3B), Sales Quote Item → SO Item (3C), Account → Business Partner (3D), Opportunity → SO (3E), and combined Header + Item (3F). The Extensibility Portal orchestrates field creation in both systems, successor mapping, and activation — while S/4HANA document flow propagation extends the fields further. Joule manages all of this complexity with the same **~2–3 user interactions**.

### User Interaction Summary (Scenario 3)

| Step | Who Acts | User Input |
|---|---|---|
| 1 | User | Describe business need (1–2 sentences) |
| 2 | Agent (Joule) | User provides dropdown values + confirms plan |
| 3–4 | Agent (Joule) | **None** — fully automated |
| 5 | Agent (Joule) | **None** — optional follow-up |

**Total user inputs: ~2–3 interactions** *(consistent across all use cases — complexity is handled by Joule, not the user)*

---

## Scenario Comparison

| Aspect | Scenario 1: Sales Cloud V2 Only | Scenario 2: S/4HANA Public Cloud Only | Scenario 3: Sales Cloud V2 + S/4HANA |
|---|---|---|---|
| **Systems** | SAP Sales Cloud V2 | SAP S/4HANA Public Cloud | Both |
| **Example** | Account Fulfillment on Sales Quote (CRM-only) | Carrier Preference on Sales Order | Account Fulfillment on Sales Quote → Sales Order → Delivery → Invoice |
| **Extensibility Tool** | Key User Extensibility (Sales Cloud) | Custom Fields app (F1481) | Extensibility Portal (cross-app orchestration) |
| **Field Creation API** | Key User Extensibility API (OData V2) | Custom Fields API (OData V4) | Both — orchestrated by Extensibility Portal |
| **Cross-App Mapping** | ❌ Not applicable | ❌ Not applicable | ✅ Via Extensibility Portal Successor Mapping |
| **Document Flow Propagation** | ❌ Not applicable (single entity) | ✅ Within S/4HANA (SO → Delivery → Billing) | ✅ Cross-app (Quote → SO) + within S/4HANA (SO → Delivery → Billing) |
| **Business Rules** | Determination, validation, conditional mandatory (Sales Cloud) | Custom Logic (BAdIs), determination rules (S/4HANA) | Both — rules configured in each system |
| **Screen Adaptation** | ✅ Conditional visibility, section grouping | ✅ Via Custom Fields app | ✅ In both systems independently |
| **Analytics** | Sales Cloud report builder | S/4HANA CDS views, analytical queries | Both — enabled independently per system |
| **Typical Persona** | Sales Operations, Sales Admin | ERP Admin, Key User, Developer | Cross-functional (Sales Ops + ERP Admin) |
| **Complexity** | Low | Medium | High |
| **User Interactions** | ~2–3 | ~2–3 | ~2–3 (Joule abstracts the complexity) |

---

## Key Principles

- **Agent-first**: Joule proposes, user confirms — not the other way around.
- **Consistent examples**: The **Sales Quote** with **Account Fulfillment** serves as the running example across scenarios, matching the [Sales Quote Custom Fields](./Sales_Quote_Custom_Fields.md) test scenarios. This allows readers to trace the same field from a simple Sales Cloud-only extension (Scenario 1) through the full Quote-to-Cash lifecycle (Scenario 3).
- **Scenario-appropriate tooling**: Sales Cloud-only fields use Key User Extensibility. S/4HANA-only fields use the Custom Fields app. Cross-app fields use the Extensibility Portal to orchestrate both.
- **Cross-app by default (Scenario 3)**: When the user mentions both systems, successor mapping to S/4HANA is included in the initial proposal — the user doesn't need to ask for it separately.
- **Document lifecycle awareness**: Joule proactively asks whether the field should propagate beyond the initial target entity (e.g., from Sales Order to Delivery and Billing).
- **Minimal friction**: No navigation to UIs, no manual configuration — the conversation *is* the interface.
- **Same interaction model**: Regardless of complexity (1 system or 2), the user experience is the same — describe a need, confirm a plan, provide values.

---

## Related Documents

| Document | Description |
|---|---|
| [SAP Business Suite Extension Approach](./SAP_Business_Suite_Extension_Approach.md) | Comprehensive extension strategy across the SAP Business Suite — clean core, 3-pillar model, decision framework |
| [Sales Quote Custom Fields](./Sales_Quote_Custom_Fields.md) | 108+ custom fields for Sales Quotes organized by 12 functional categories, with 10 end-to-end test scenarios using **Account Fulfillment** as the primary example |
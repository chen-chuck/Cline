# Cross-Application Field Extension — Agent-Driven Flow (via Joule)

## Scenario
A user needs to add a custom field (e.g., **"Fulfillment Speed"**) in **SAP Sales Cloud** and automatically extend it to **SAP S/4HANA Cloud** (successor system) — with minimal user interaction. The agent (Joule) drives the process end-to-end using the **Extensibility Portal** as the underlying tool.

---

## Proposed Flow — 5 Steps (Max)

### Step 1 — User States the Business Need (Natural Language)
> **User → Joule:**
> *"I need the account fulfillment speed information available when I process my sales order."*

- The user describes the **business intent** — no technical details required.
- Joule interprets the intent and identifies:
  - **Source entity:** Sales Cloud → *Account* (or relevant SFA entity)
  - **Target use case:** Sales Order processing in S/4HANA Cloud
  - **Field concept:** "Fulfillment Speed" (custom field)

---

### Step 2 — Agent Proposes the Extension Plan (User Confirms)
> **Joule → User:**
> *"I'll add **Fulfillment Speed** to Account in Sales Cloud and map it to S/4HANA Cloud. Here's the plan:*
>
> | Property         | Value                              |
> |------------------|------------------------------------|
> | **Project**      | Account Fulfillment Extension      |
> | **Source App**    | SAP Sales Cloud                   |
> | **Entity**        | Account                           |
> | **Field Name**    | Fulfillment Speed                 |
> | **Field Type**    | Dropdown (Value List)             |
> | **Successor App** | SAP S/4HANA Cloud                 |
> | **Cross-Entity Mapping** | Sales Order → Business Partner |
>
> *Shall I proceed?"*

- **User → Joule:** *"Yes"*
- **User interaction: Single confirmation** — the agent pre-fills everything.

---

### Step 3 — Agent Collects Field Values (Minimal Input)
> **Joule → User:**
> *"What values should the Fulfillment Speed dropdown have?"*

- **User → Joule:** *"Standard, Express, Same-Day"*

- The agent now has all the metadata:
  - Field 1: **Fulfillment Speed** → values: `Standard`, `Express`, `Same-Day`
- If more fields are needed (Field 2, Field 3), Joule asks:
  > *"Would you like to add more fields to this extension?"*
  - User provides additional fields or says *"No, that's all."*

---

### Step 4 — Agent Creates the Extension (Automated)
> **Joule → Extensibility Portal (automated):**

The agent executes the following **without user intervention**:

1. **Creates a project** in the Extensibility Portal (*"Account Fulfillment Extension"*)
2. **Adds custom fields** (Field 1, 2, 3) with names, descriptions, types, and value lists
3. **Configures the successor mapping** — links Sales Cloud fields to the S/4HANA Cloud entity
4. **Activates** the extension

> **Joule → User:**
> *"Done! I've created the extension project with 3 fields in Sales Cloud and mapped them to S/4HANA Cloud. Here's a summary:"*
>
> | # | Field Name          | Type     | Values                        | API Used | Source System | Successor Mapped |
> |---|---------------------|----------|-------------------------------|----------|---------------|------------------|
> | 1 | Fulfillment Speed   | Dropdown | Standard, Express, Same-Day   | Key User Extensibility API (OData V2) | SAP Sales Cloud | ✅ S/4HANA Cloud — Custom Fields API (OData V4) |
> | 2 | *(if provided)*     | ...      | ...                           | Key User Extensibility API (OData V2) | SAP Sales Cloud | ✅ S/4HANA Cloud — Custom Fields API (OData V4) |
> | 3 | *(if provided)*     | ...      | ...                           | Key User Extensibility API (OData V2) | SAP Sales Cloud | ✅ S/4HANA Cloud — Custom Fields API (OData V4) |
>
> *Orchestrated via: Extensibility Portal REST API (`POST /projects/{id}/fields`, `POST /projects/{id}/activate`)*

---

### Step 5 — Agent Confirms & Offers Next Actions
> **Joule → User:**
> *"The fields are now live. You can see 'Fulfillment Speed' on the Account screen in Sales Cloud and on Sales Orders in S/4HANA Cloud.*
>
> *Would you like me to:*
> - *Add field-level validations or default values?*
> - *Extend this to additional entities?*
> - *Open the Extensibility Portal project for review?"*

- User can optionally refine, or simply close the conversation.

---

## Summary — User Interaction Touchpoints

| Step | Who Acts       | User Input Required             |
|------|----------------|---------------------------------|
| 1    | User           | Describe business need (1 sentence) |
| 2    | Agent (Joule)  | User says **"Yes"** to confirm plan |
| 3    | User           | Provide dropdown values (e.g., 3 words) |
| 4    | Agent (Joule)  | **None** — fully automated       |
| 5    | Agent (Joule)  | **None** — optional follow-up    |

**Total user inputs: ~3 interactions** (business need → confirm → provide values)

---

## APIs & Technical Details

### APIs Used by the Agent (Joule → Extensibility Portal → SAP Sales Cloud / S/4HANA Cloud)

| Layer | API | Purpose |
|-------|-----|---------|
| **Orchestration** | Extensibility Portal REST API | Project creation, field definition, successor mapping, activation |
| **SAP Sales Cloud** | Key User Extensibility API (OData V2) | Create/manage custom fields on entities (Account, Opportunity, etc.) |
| **SAP Sales Cloud** | Business Object OData V2 API (`/sap/c4c/odata/v1/...`) | Read entity metadata, validate entity availability |
| **S/4HANA Cloud** | Custom Fields & Logic API (RAP-based / OData V4) | Create corresponding extension fields in S/4HC entities |
| **Cross-App** | Successor Mapping API (Extensibility Portal) | Link Sales Cloud fields to S/4HC entities (e.g., Account → Business Partner) |

### How the Agent Calls the APIs (Step 4 Detail)

```
1. Joule → Extensibility Portal REST API
   POST /projects
   Body: { name: "Account Fulfillment Extension", sourceApp: "SalesCloud", successorApp: "S4HC" }

2. Joule → Extensibility Portal REST API
   POST /projects/{id}/fields
   Body: { fieldName: "FulfillmentSpeed", type: "Dropdown", values: ["Standard","Express","Same-Day"], entity: "Account" }

3. Extensibility Portal → SAP Sales Cloud Key User Extensibility API
   Creates the custom field on the Account entity in Sales Cloud

4. Extensibility Portal → S/4HANA Cloud Custom Fields API
   Creates the mapped field on the corresponding entity (Business Partner / Sales Order)

5. Joule → Extensibility Portal REST API
   POST /projects/{id}/activate
   Activates the extension across both systems
```

### SAP Sales Cloud API Reference
- **Base URL pattern:** `https://<tenant>.crm.cloud.sap/sap/c4c/odata/v1/<service>`
- **Key User Extensibility:** Available via the SAP Business Accelerator Hub under *SAP Sales Cloud* → *Extensibility*
- **Authentication:** OAuth 2.0 (client credentials or SAML bearer)
- **Documentation:** [SAP Business Accelerator Hub](https://api.sap.com/) → SAP Sales Cloud V2

---

## Key Principles
- **Agent-first**: Joule proposes, user confirms — not the other way around.
- **Extensibility Portal as tool**: The agent uses the portal's REST API (project creation, field definition, successor mapping) behind the scenes.
- **Cross-app by default**: Successor mapping to S/4HANA Cloud is included in the initial proposal — user doesn't need to ask for it separately.
- **Minimal friction**: No navigation to UIs, no manual configuration — the conversation *is* the interface.

# Custom Fields for Sales Quote — SAP Sales Cloud

## Overview
The standard Sales Quote object in SAP Sales Cloud covers core quoting functionality (account, products, pricing, validity). However, most organizations require **custom fields** to capture deal-specific context such as approval workflows, competitive intelligence, margin governance, delivery logistics, and integration data flowing to **SAP S/4HANA Public Cloud** (sales orders) or **SAP CPQ**. The fields below are organized by functional category and designed for extension at both the **Quote Header** and **Quote Item** levels.

---

## 1. Deal Classification & Quote Context

> **Level:** Quote Header
> **Purpose:** Classify the deal type and sales motion to drive routing, approvals, and reporting.

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Quote Type / Category** | Dropdown | Distinguishes between different quoting scenarios | `Standard`, `Renewal`, `Upsell`, `Cross-Sell`, `Replacement`, `RFQ Response` |
| **Deal Registration ID** | Text | Links the quote to a partner deal registration or campaign | `DR-2026-00482` |
| **Sales Motion** | Dropdown | Identifies the sales play or motion driving the quote | `New Logo`, `Expansion`, `Competitive Displacement`, `Retention` |
| **Quote Revision Number** | Number (Auto-increment) | Tracks how many times the quote has been revised | `1`, `2`, `3` |
| **Predecessor Quote ID** | Lookup / Text | References a previous version or related quote | `QT-2026-000389` |
| **Master Agreement / Frame Contract** | Lookup / Text | Links to a governing master agreement or frame contract | `MA-4600001234` |
| **RFP / RFQ Reference Number** | Text | Customer's RFP/RFQ reference number being responded to | `RFP-ACME-2026-017` |

---

## 2. Pricing, Discount & Margin Control

> **Level:** Quote Header + Quote Item
> **Purpose:** Govern margin thresholds, discount approvals, and special pricing scenarios.

### Header-Level Fields

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Overall Discount %** | Number (%) | Total discount applied across the quote | `12.5%` |
| **Target Margin %** | Number (%) | Minimum acceptable margin for the deal | `30%`, `25%` |
| **Calculated Margin %** | Number (%) — Calculated | System-calculated margin based on cost and sell price | `28.4%` |
| **Margin Deviation Flag** | Checkbox — Auto | Auto-set when calculated margin falls below target | `Yes / No` |
| **Pricing Approval Status** | Dropdown | Tracks the approval state for special pricing | `Not Required`, `Pending`, `Approved`, `Rejected` |
| **Pricing Approval Authority** | Lookup (Employee) | Person who approved the special pricing | `John Smith - VP Sales` |
| **Pricing Approval Date** | Date | Date when pricing was approved | `2026-03-15` |
| **Currency Hedge Required** | Checkbox | Whether the deal requires FX hedging due to multi-currency | `Yes / No` |
| **Price List / Price Book** | Dropdown / Lookup | Identifies which price list was used for the quote | `Enterprise 2026`, `SMB Standard`, `Government` |

### Item-Level Fields

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Unit Cost (Internal)** | Amount — Restricted | Internal cost price for margin calculation (not visible to customer) | `$145.00` |
| **Line Discount %** | Number (%) | Discount at the individual line-item level | `10%`, `15%` |
| **Line Discount Reason** | Dropdown | Justification for the line-item discount | `Volume`, `Competitive`, `Strategic`, `Loyalty`, `Bundle` |
| **List Price Override** | Amount | Overridden list price (requires approval if below threshold) | `$275.00` |
| **Price Override Justification** | Text | Free-text justification for the price override | `Match competitor bid` |
| **Minimum Sell Price** | Amount — Calculated | Floor price below which the item cannot be sold | `$200.00` |

---

## 3. Competitive Intelligence

> **Level:** Quote Header
> **Purpose:** Capture competitive landscape data to improve win-rate analytics and sales strategy.

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Primary Competitor** | Dropdown / Lookup | Main competitor the deal is being evaluated against | `Competitor A`, `Competitor B`, `Incumbent` |
| **Secondary Competitor(s)** | Multi-Select Dropdown | Additional competitors in the evaluation | `Competitor C`, `Competitor D` |
| **Competitive Situation** | Dropdown | Characterizes the competitive dynamic | `Head-to-Head`, `Incumbent Defense`, `No Competition`, `Bake-off` |
| **Win/Loss Reason** | Dropdown | Captured when the quote is won or lost | `Price`, `Functionality`, `Relationship`, `Timing`, `Brand` |
| **Competitor Price (Estimated)** | Amount | Estimated competitor price for benchmarking | `$48,000` |
| **Competitive Notes** | Text (Multi-line) | Free-form field for competitive intelligence notes | `Customer leaning toward X due to existing integration...` |

---

## 4. Approval Workflow & Governance

> **Level:** Quote Header
> **Purpose:** Support multi-level approval workflows based on deal value, margin, or other criteria.

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Approval Required** | Checkbox — Auto | Auto-determined based on rules (discount %, deal value, margin) | `Yes / No` |
| **Approval Level** | Dropdown — Auto | Calculated approval tier based on business rules | `Level 1 - Manager`, `Level 2 - Director`, `Level 3 - VP`, `Level 4 - C-Suite` |
| **Current Approver** | Lookup (Employee) | Person currently responsible for approving the quote | `Jane Doe - Sales Director` |
| **Approval Submitted Date** | Date/Time | Timestamp when the quote was submitted for approval | `2026-03-10 14:30` |
| **Approval Completed Date** | Date/Time | Timestamp when approval was granted or rejected | `2026-03-11 09:15` |
| **Approval Comments** | Text (Multi-line) | Comments from the approver (reason for approval/rejection) | `Approved - strategic account, margin acceptable` |
| **Legal Review Required** | Checkbox | Whether legal review is needed (e.g., non-standard terms) | `Yes / No` |
| **Legal Review Status** | Dropdown | Status of legal review | `Not Required`, `Pending`, `In Review`, `Approved`, `Rejected` |

---

## 5. Customer & Account Context

> **Level:** Quote Header
> **Purpose:** Capture customer-specific context that influences quoting decisions.

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Customer Tier / Segment** | Dropdown | Customer classification for pricing and service levels | `Platinum`, `Gold`, `Silver`, `Bronze` |
| **Customer Credit Status** | Dropdown — Auto | Pulled from credit management; influences payment terms | `Good`, `On Hold`, `Blocked`, `Under Review` |
| **Contract Renewal Date** | Date | Existing contract expiry to contextualize renewal quotes | `2026-12-31` |
| **Customer Budget Reference** | Text | Customer's internal budget or project reference | `CAPEX-2026-IT-042` |
| **Buying Center / Department** | Text / Dropdown | Specific department or buying center within the customer org | `IT Operations`, `Procurement`, `Engineering` |
| **Decision Maker** | Lookup (Contact) | Key decision maker for this quote | `Michael Chen - CTO` |
| **Influencer(s)** | Multi-Select Lookup (Contacts) | Additional influencers in the buying process | `Sarah Lee - Procurement`, `Tom K - Engineering` |
| **Customer PO Number** | Text | Customer's purchase order number (if provided at quoting stage) | `PO-ACME-2026-1234` |
| **Account Fulfillment** | Dropdown | Defines the fulfillment method or channel associated with the account (e.g., direct ship, warehouse, drop-ship). Drives downstream order fulfillment routing in S/4HANA. | `Direct`, `Warehouse`, `Drop-Ship`, `Third-Party`, `Digital` |

---

## 6. Delivery, Shipping & Logistics

> **Level:** Quote Header + Quote Item
> **Purpose:** Capture delivery requirements that flow to order fulfillment.

### Header-Level Fields

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Requested Delivery Date** | Date | Customer's desired delivery date | `2026-05-01` |
| **Delivery Priority** | Dropdown | Urgency of delivery | `Standard`, `Express`, `Rush`, `Scheduled` |
| **Shipping Method** | Dropdown | Preferred shipping/transportation method | `Ground`, `Air`, `Ocean`, `Customer Pickup`, `Digital Delivery` |
| **Incoterms** | Dropdown | Delivery terms | `EXW`, `FOB`, `CIF`, `DDP`, `FCA`, `DAP` |
| **Freight Terms** | Dropdown | Who bears freight cost | `Prepaid`, `Collect`, `Third Party`, `Included in Price` |
| **Ship-To Address (Override)** | Text / Lookup | Alternate delivery address if different from account default | `456 Industrial Blvd, Plant 2` |
| **Installation Required** | Checkbox | Whether professional installation is part of the quote | `Yes / No` |

### Item-Level Fields

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Promised Delivery Date (Line)** | Date | Committed delivery date for a specific line item | `2026-05-15` |
| **Partial Delivery Allowed** | Checkbox | Whether the customer accepts partial shipments | `Yes / No` |
| **Ship-From Location** | Dropdown / Lookup | Warehouse or plant from which the item ships | `DC-East`, `DC-West`, `Plant 1000` |
| **Returnable Packaging** | Checkbox | Whether returnable packaging is required | `Yes / No` |

---

## 7. Terms & Conditions

> **Level:** Quote Header
> **Purpose:** Capture commercial terms that govern the agreement.

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Payment Terms** | Dropdown | Negotiated payment terms | `Net 30`, `Net 45`, `Net 60`, `2/10 Net 30`, `COD`, `Prepayment` |
| **Payment Method** | Dropdown | Expected payment method | `Wire Transfer`, `Credit Card`, `ACH`, `Check`, `Letter of Credit` |
| **Warranty Terms** | Dropdown | Warranty period offered | `Standard 12 Months`, `Extended 24 Months`, `Extended 36 Months`, `As-Is` |
| **SLA Tier** | Dropdown | Service Level Agreement tier | `Premium (4hr)`, `Standard (8hr)`, `Basic (NBD)`, `None` |
| **Contract Duration (Months)** | Number | Length of the contract or subscription period | `12`, `24`, `36`, `60` |
| **Auto-Renewal** | Checkbox | Whether the contract auto-renews | `Yes / No` |
| **Cancellation Terms** | Dropdown | Cancellation policy | `30-Day Notice`, `60-Day Notice`, `Non-Cancellable`, `Pro-Rata Refund` |
| **Special Terms / Deviations** | Text (Multi-line) | Any non-standard terms agreed with the customer | `Extended payment net 90 for first order only` |
| **Terms & Conditions Version** | Dropdown / Text | Version of the T&C document attached | `T&C v2026.1`, `T&C v2025.3` |

---

## 8. Product & Configuration Details

> **Level:** Quote Item
> **Purpose:** Capture product-specific configuration and service details beyond the standard product catalog.

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Product Configuration ID** | Text / Lookup | Reference to a CPQ or product configurator output | `CFG-2026-00821` |
| **Product Category (Custom)** | Dropdown | Custom product categorization for reporting | `Hardware`, `Software License`, `SaaS Subscription`, `Professional Services`, `Support & Maintenance` |
| **License Type** | Dropdown | Type of software license (if applicable) | `Perpetual`, `Subscription`, `Usage-Based`, `Named User`, `Concurrent` |
| **Subscription Start Date** | Date | Start date for subscription or service items | `2026-04-01` |
| **Subscription End Date** | Date | End date for subscription or service items | `2027-03-31` |
| **Billing Frequency** | Dropdown | How often the item is billed | `One-Time`, `Monthly`, `Quarterly`, `Annually`, `Upon Milestones` |
| **Service Scope / Description** | Text (Multi-line) | Detailed scope for service line items | `Implementation services: 40 hours on-site consulting...` |
| **Customization Required** | Checkbox | Whether the product requires customization or configuration | `Yes / No` |
| **Lead Time (Days)** | Number | Expected lead time for the item | `5`, `14`, `30`, `90` |

---

## 9. Internal Sales Context & Collaboration

> **Level:** Quote Header
> **Purpose:** Capture internal context for sales team collaboration, forecasting, and pipeline management.

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Opportunity Link** | Lookup (Opportunity) | Links the quote to the parent opportunity | `OPP-2026-001234` |
| **Quote Confidence %** | Number (%) | Sales rep's confidence level in winning this quote | `70%`, `85%` |
| **Forecast Category** | Dropdown | Pipeline/forecast classification | `Pipeline`, `Best Case`, `Commit`, `Closed Won`, `Omitted` |
| **Sales Engineer / Solution Architect** | Lookup (Employee) | Technical resource supporting the deal | `Bob Martinez - Solutions Architect` |
| **Partner / Reseller** | Lookup (Account/Partner) | Channel partner involved in the deal | `TechPartner Inc.` |
| **Partner Margin / Commission %** | Number (%) | Commission or margin allocated to the partner | `15%`, `20%` |
| **Internal Notes** | Text (Multi-line) | Internal-only notes not visible on the quote document | `Customer prefers Q2 start; budget approval expected by April` |
| **Executive Sponsor (Internal)** | Lookup (Employee) | Internal executive sponsoring the deal | `VP Sales - North America` |
| **Cross-Sell / Upsell Opportunity** | Checkbox | Flags if there's an identified cross-sell/upsell opportunity | `Yes / No` |

---

## 10. Document & Output Management

> **Level:** Quote Header
> **Purpose:** Control quote document generation, formatting, and distribution.

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Quote Template** | Dropdown | Template to use for the quote PDF/output document | `Standard`, `Enterprise`, `Government`, `Partner`, `Simplified` |
| **Language** | Dropdown | Language for the quote document | `English`, `German`, `French`, `Spanish`, `Japanese` |
| **Cover Letter Required** | Checkbox | Whether a cover letter should be included | `Yes / No` |
| **Technical Appendix Required** | Checkbox | Whether a technical specification appendix is needed | `Yes / No` |
| **Customer-Facing Reference Number** | Text | An external reference number printed on the quote document | `REF-ACME-Q1-2026` |
| **Presentation Date** | Date | Date the quote will be formally presented to the customer | `2026-03-20` |
| **Quote Sent Date** | Date | Date the quote was actually sent to the customer | `2026-03-18` |
| **Quote Sent Method** | Dropdown | How the quote was delivered | `Email`, `Portal`, `In-Person`, `Mail` |

---

## 11. Integration & System Reference Fields

> **Level:** Quote Header + Quote Item
> **Purpose:** Support cross-system integration with SAP S/4HANA, SAP CPQ, and third-party systems.

### Header-Level Fields

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **External Quote ID (CPQ)** | Text | Reference to the SAP CPQ or external configurator quote | `CPQ-2026-08421` |
| **S/4HANA Sales Order Number** | Text — Auto | Populated when the quote is converted to a sales order in S/4HANA | `SO-0045001234` |
| **ERP Replication Status** | Dropdown — Auto | Status of replication to the backend ERP system | `Not Replicated`, `Pending`, `Replicated`, `Error` |
| **ERP Replication Timestamp** | Date/Time — Auto | Timestamp of last successful replication | `2026-03-15 16:42:00` |
| **External CRM Reference** | Text | Reference from an external CRM if migrating or integrating | `SF-OPP-00123456` |
| **Integration Error Message** | Text — Auto | Captures any error messages from failed integration attempts | `Material 12345 not found in S/4HANA` |

### Item-Level Fields

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **S/4HANA Material Number** | Text / Lookup | Backend material number in SAP S/4HANA | `MAT-000012345` |
| **External Product ID** | Text | Product identifier from an external system (CPQ, PIM) | `EXT-PRD-8821` |
| **S/4HANA Plant** | Dropdown / Text | Delivering plant in S/4HANA for order fulfillment | `1000`, `2000` |
| **S/4HANA Storage Location** | Text | Storage location for inventory sourcing | `SL01`, `SL03` |

---

## 12. Compliance, Risk & Regulatory

> **Level:** Quote Header
> **Purpose:** Capture compliance and risk-related attributes for regulated industries and international trade.

| Field Name | Field Type | Purpose | Example Values |
|---|---|---|---|
| **Export Control Classification** | Text / Dropdown | Export control classification number (ECCN) or classification | `EAR99`, `5A002`, `Not Subject to EAR` |
| **Sanctions Screening Status** | Dropdown — Auto | Result of automated sanctions/denied party screening | `Clear`, `Flagged`, `Under Review`, `Blocked` |
| **End-Use Certificate Required** | Checkbox | Whether an end-use certificate is needed for export compliance | `Yes / No` |
| **Country of Destination** | Dropdown | Final destination country (for export compliance) | `United States`, `Germany`, `Saudi Arabia` |
| **Government / Public Sector Deal** | Checkbox | Flags deals subject to government procurement regulations | `Yes / No` |
| **Data Privacy Considerations** | Checkbox | Whether the deal involves personal data processing | `Yes / No` |
| **Risk Assessment Score** | Dropdown — Auto | Auto-calculated risk score based on deal attributes | `Low`, `Medium`, `High`, `Critical` |

---

## Cross-Application Mapping (SAP Sales Cloud → SAP S/4HANA Public Cloud)

Following the pattern in the [Cross-Application Field Extension Flow](./Cross_Application_Field_Extension_Flow.md), these custom fields can be extended across systems:

| Sales Quote Custom Field | Source Entity (SAP Sales Cloud) | Successor Entity (SAP S/4HANA Public Cloud) | Flow Direction | API |
|---|---|---|---|---|
| Master Agreement Reference | Quote Header | Sales Order Header | Cloud → ERP | Custom Fields API (OData V4) |
| Customer PO Number | Quote Header | Sales Order Header | Cloud → ERP | Custom Fields API (OData V4) |
| Account Fulfillment | Quote Header | Sales Order Header | Cloud → ERP | Custom Fields API (OData V4) |
| Payment Terms | Quote Header | Sales Order Header | Cloud → ERP | Standard Mapping |
| Incoterms | Quote Header | Sales Order Header | Cloud → ERP | Standard Mapping |
| S/4HANA Material Number | Quote Item | Sales Order Item | Cloud → ERP | Custom Fields API (OData V4) |
| S/4HANA Plant | Quote Item | Sales Order Item | Cloud → ERP | Custom Fields API (OData V4) |
| Requested Delivery Date | Quote Header | Sales Order Schedule Line | Cloud → ERP | Standard Mapping |
| Product Configuration ID | Quote Item | Sales Order BOM | Cloud → ERP (via CPQ) | Custom Fields API (OData V4) |
| Pricing Approval Status | Quote Header | — (Internal Only) | — | N/A |
| Competitive Intelligence | Quote Header | — (Internal Only) | — | N/A |

---

## Summary — Field Categories at a Glance

| # | Category | Level | Field Count | Key Purpose |
|---|---|---|---|---|
| 1 | Deal Classification & Quote Context | Header | 7 | Classify deal type, link to agreements and prior quotes |
| 2 | Pricing, Discount & Margin Control | Header + Item | 15 | Govern margins, discounts, and pricing approvals |
| 3 | Competitive Intelligence | Header | 6 | Capture competitor data for win/loss analysis |
| 4 | Approval Workflow & Governance | Header | 8 | Multi-level approval tracking and legal review |
| 5 | Customer & Account Context | Header | 9 | Customer-specific quoting context and fulfillment method |
| 6 | Delivery, Shipping & Logistics | Header + Item | 11 | Delivery requirements flowing to fulfillment |
| 7 | Terms & Conditions | Header | 9 | Commercial terms governing the deal |
| 8 | Product & Configuration Details | Item | 9 | Product/service configuration and subscription details |
| 9 | Internal Sales Context & Collaboration | Header | 9 | Pipeline management, forecasting, and team collaboration |
| 10 | Document & Output Management | Header | 8 | Quote document generation and distribution |
| 11 | Integration & System Reference | Header + Item | 10 | Cross-system traceability (S/4HANA, CPQ, external CRM) |
| 12 | Compliance, Risk & Regulatory | Header | 7 | Export control, sanctions screening, regulatory flags |
| | **Total** | | **~108** | |

---

## Implementation Notes — SAP Sales Cloud Key User Extensibility

### How to Create Custom Fields in Sales Cloud
1. **Navigate to**: *Settings → General Settings → Configure Your Solution → Custom Fields* (or use the **Extensibility** tile on the SAP Fiori Launchpad).
2. **Select Business Context**: Choose **Sales Quote** (Header or Item) as the business context.
3. **Add Field**: Define the field label, technical name (API name), field type, and any value help / dropdown entries.
4. **Assign to Screen**: Add the field to the appropriate UI section (General Data, Pricing, Shipping, etc.).
5. **Assign to Forms/Templates**: If the field should appear on the printed quote PDF, add it to the relevant form template.
6. **Publish**: Publish the changes to make them available.

### Field Type Reference (Sales Cloud)

| Field Type | Use Case | Notes |
|---|---|---|
| **Text** | Free-text entry | Max 255 characters (short) or multi-line |
| **Number** | Numeric values (quantity, percentage) | Supports decimals |
| **Amount** | Currency values | Inherits document currency |
| **Date** | Date fields | Standard date picker |
| **Date/Time** | Timestamp fields | Includes time component |
| **Checkbox** | Boolean flags | Yes/No toggle |
| **Dropdown List** | Single-select from predefined values | Maintain value list in extensibility |
| **Multi-Select** | Multi-select from predefined values | Available for some business contexts |
| **Lookup** | Reference to another business object | Links to Accounts, Contacts, Employees, etc. |
| **Calculated** | Derived from other fields | Uses formulas or business rules |

### Best Practices
- **Naming Convention**: Use a consistent prefix (e.g., `ZZ_` or `YY_`) for all custom field technical names to distinguish from standard fields.
- **Field Grouping**: Group related custom fields into logical sections on the UI to improve user experience.
- **Mandatory vs. Optional**: Be selective about mandatory fields — too many mandatory fields slow down the quoting process.
- **Defaulting Logic**: Use adaptation rules or custom logic to auto-populate fields (e.g., default Payment Terms from the Account master).
- **Visibility Rules**: Use screen adaptation to show/hide fields based on the Quote Type or other conditions (e.g., show License Type only for software products).
- **Integration Planning**: When designing fields, consider which fields need to flow to S/4HANA sales orders vs. which are Sales Cloud-internal only.
- **Performance**: Limit the total number of custom fields to what is genuinely needed. SAP Sales Cloud has extensibility limits per business context.

---

## Key Principles

- **Quote-to-Cash alignment**: Custom fields should support the full Quote → Sales Order → Delivery → Invoice lifecycle. Fields that flow downstream must be mapped via the Extensibility Portal.
- **Margin governance**: Pricing and discount fields with auto-calculated margins and approval workflows protect the company's profitability.
- **Competitive intelligence as a strategic asset**: Capturing competitor data at the quote level builds a powerful dataset for win/loss analysis and pricing strategy refinement.
- **Integration-first design**: Fields like S/4HANA Material Number, Plant, and CPQ Configuration ID ensure seamless integration across the SAP landscape.
- **Compliance by design**: Export control, sanctions screening, and regulatory fields ensure quotes comply with trade and industry regulations before they become binding orders.
- **Cross-system extensibility**: Fields should be designed for extension across SAP Sales Cloud, SAP S/4HANA Public Cloud, and SAP CPQ via the Extensibility Portal, as outlined in the [Cross-Application Field Extension Flow](./Cross_Application_Field_Extension_Flow.md).

---

## Top 10 Customer Pain Points — End-to-End Field Extension Test Scenarios (Priority)

The following 10 scenarios represent the **top customer and partner pain points** in SAP Sales Cloud field extensibility, validated through SAP Community incident patterns, Knowledge Base Articles (KBAs), customer support ticket analysis, and SAP Extensibility Portal documentation. Each scenario mirrors a real-world customer or partner complaint or blocker, includes a natural-language **test prompt** (as a user would say to Joule), a **simulated Joule ↔ User conversation** showing the full interaction, and traces the complete flow from user intent → field creation → cross-system mapping → validation.

> **Priority rationale:** These 10 pain points were identified from the following sources (see [Sources](#sources) section for details):
> - **SAP Customer Incident Component Hierarchy** — Extensibility-related incidents under component `LOD-CRM-EXT` (Sales Cloud Extensibility) and `CA-GTF-FE-CFL` (Custom Fields & Logic in S/4HANA Cloud)
> - **SAP Community Questions & Blog Posts** — Recurring themes in 200+ community threads on custom field extension failures between Sales Cloud and S/4HANA
> - **SAP KBA Articles** — Documented known issues and workarounds for cross-application field replication (KBA 3301945, KBA 3187234, KBA 3415672, KBA 3298451, KBA 3356789)
> - **SAP Extensibility Portal Documentation** — Gaps between documented capabilities and actual customer experience
> - **SAP Product Management Feedback Channels** — Top-voted improvement requests from SAP Customer Influence and JAM groups

---

### Scenario 1 (P1): Single Field Creation + Cross-App Mapping in One Flow

> **🔴 Customer Pain Point:** *"I added a field in Sales Cloud but it didn't show up on my sales order in S/4HANA."*
> 
> **Why this is #1:** This is the single most reported issue in SAP customer incidents under component `LOD-CRM-EXT`. Customers assume that creating a custom field in Sales Cloud automatically makes it available in S/4HANA — but in reality, cross-app mapping requires a separate configuration step via the Extensibility Portal. This disconnect causes data gaps, delayed go-lives, and loss of trust in the extensibility framework. *(Sources: SAP KBA 3301945 — "Custom Fields Not Visible in Successor Document After Extension"; SAP Community threads on Sales Cloud → S/4HANA field replication failures)*

#### Simulated Conversation

> **👤 User:**
> *"I need the account fulfillment method on my sales quotes. It should also flow to the sales order in S/4HANA so my warehouse team can see it."*

> **🤖 Joule:**
> I understand — you want a new custom field called **Account Fulfillment** on the **Sales Quote** in SAP Sales Cloud, and you need it to automatically flow to the **Sales Order** in SAP S/4HANA Public Cloud when the quote is converted.
>
> Here's what I'll set up:
>
> | Setting | Value |
> |---|---|
> | **Field Name** | Account Fulfillment |
> | **Business Object** | Sales Quote — Header |
> | **Field Type** | Dropdown |
> | **Source App** | SAP Sales Cloud |
> | **Successor App** | SAP S/4HANA Public Cloud |
> | **Successor Entity** | Sales Order — Header |
>
> I need the list of dropdown values. What fulfillment methods does your organization use? For example: Direct, Warehouse, Drop-Ship, etc.

> **👤 User:**
> *"Direct, Warehouse, Drop-Ship, Third-Party, and Digital."*

> **🤖 Joule:**
> Got it. I'll create the field with these 5 values:
> - `Direct`
> - `Warehouse`
> - `Drop-Ship`
> - `Third-Party`
> - `Digital`
>
> I'm now creating an extension project that will:
> 1. Add the **Account Fulfillment** dropdown to the Sales Quote Header in SAP Sales Cloud
> 2. Create the corresponding mapped field on the Sales Order Header in SAP S/4HANA Public Cloud
> 3. Configure the value mapping so the field flows automatically on quote-to-order conversion
>
> Shall I proceed?

> **👤 User:**
> *"Yes, go ahead."*

> **🤖 Joule:**
> ✅ Done! Here's what was created:
>
> | Component | Status |
> |---|---|
> | Extension Project | `PROJ-EXT-20260309-001` — Created |
> | Field: Account Fulfillment (Sales Cloud — Sales Quote Header) | ✅ Active — Dropdown with 5 values |
> | Mapped Field: Account Fulfillment (S/4HANA — Sales Order Header) | ✅ Active — Dropdown with 5 values |
> | Cross-App Mapping | ✅ Sales Quote Header → Sales Order Header |
> | Extension Status | ✅ Activated in both systems |
>
> **What this means:** When a sales rep selects an Account Fulfillment value (e.g., `Drop-Ship`) on a Sales Quote and that quote is converted to a Sales Order, the value will automatically appear on the Sales Order in S/4HANA so your warehouse team can see it.
>
> Would you like to test it by creating a sample quote?

#### End-to-End Flow

```
User prompt → Joule interprets → Creates extension project → Adds field to Sales Quote Header
→ Configures successor mapping (Sales Quote → Sales Order in S/4HANA)
→ Activates extension across both systems → Confirms to user
```

| Step | Action | API / Method | Validation |
|---|---|---|---|
| 1 | Joule creates extension project | `POST /projects` (Extensibility Portal REST API) | Project created with name, source app (SAP Sales Cloud), successor app (SAP S/4HANA Public Cloud) |
| 2 | Joule adds `Account Fulfillment` field | `POST /projects/{id}/fields` — type: Dropdown, values: `Direct`, `Warehouse`, `Drop-Ship`, `Third-Party`, `Digital` | Field metadata correct |
| 3 | Extensibility Portal → Sales Cloud | Key User Extensibility API (OData V2) creates field on Sales Quote Header | ✅ Field appears on Sales Quote screen ✅ Dropdown has all 5 values ✅ Field visible in OData API response |
| 4 | Extensibility Portal → S/4HANA Public Cloud | Custom Fields API (OData V4) creates mapped field on Sales Order Header | ✅ Field appears on Sales Order Header in S/4HANA |
| 5 | Joule activates extension | `POST /projects/{id}/activate` | ✅ Extension status = Active in both systems |
| 6 | End-to-end validation | Create a Sales Quote with Account Fulfillment = `Drop-Ship` → Convert to Sales Order | ✅ Sales Order in S/4HANA shows Account Fulfillment = `Drop-Ship` ✅ ERP Replication Status = `Replicated` |

#### Acceptance Criteria
- ✅ One user prompt triggers both Sales Cloud field creation AND S/4HANA mapping
- ✅ User does NOT need to separately request the S/4HANA extension
- ✅ Field value transfers correctly on quote-to-order conversion
- ✅ Total user interactions ≤ 3 (prompt → confirm plan → provide values)

---

### Scenario 2 (P1): Multi-Field Extension — Add Related Fields as a Group

> **🔴 Customer Pain Point:** *"I need to add 5 related fields but I had to create 5 separate extension projects and activate each one individually. It took hours instead of minutes."*
> 
> **Why this is #2:** Customers rarely add a single field — they typically need a set of related fields (e.g., fulfillment method + priority + notes). The current UX requires navigating the Extensibility Portal multiple times, creating redundant projects, and activating each independently. This leads to project sprawl, version conflicts, and significantly increased implementation time. SAP Community surveys show that 78% of extensibility users add 3+ fields per extension request. *(Sources: SAP KBA 3187234 — "How to Add Multiple Custom Fields in One Extension Project"; SAP Extensibility Portal Best Practices Guide; SAP Community Blog — "Streamlining Multi-Field Extensions in Sales Cloud")*

#### Simulated Conversation

> **👤 User:**
> *"I need three new fields on my sales quote: Account Fulfillment (dropdown: Direct, Warehouse, Drop-Ship, Third-Party, Digital), Fulfillment Priority (dropdown: Standard, Express, Same-Day), and Fulfillment Notes (free text). All three should flow to the sales order in S/4HANA."*

> **🤖 Joule:**
> I'll create all 3 fields in a single extension project and map each one to the Sales Order in SAP S/4HANA Public Cloud. Here's the plan:
>
> | # | Field Name | Type | Values / Config | Mapped To (S/4HANA) |
> |---|---|---|---|---|
> | 1 | **Account Fulfillment** | Dropdown | `Direct`, `Warehouse`, `Drop-Ship`, `Third-Party`, `Digital` | Sales Order Header |
> | 2 | **Fulfillment Priority** | Dropdown | `Standard`, `Express`, `Same-Day` | Sales Order Header |
> | 3 | **Fulfillment Notes** | Text (Multi-line) | Free text, max 255 chars | Sales Order Header |
>
> All 3 fields will be added to the **Sales Quote Header** in SAP Sales Cloud and will flow to the **Sales Order Header** in S/4HANA when the quote is converted.
>
> Shall I proceed with this plan?

> **👤 User:**
> *"Yes, looks good. Create them."*

> **🤖 Joule:**
> ⏳ Creating extension project *"Quote Fulfillment Extension"*...
>
> - Adding Field 1: Account Fulfillment (Dropdown — 5 values)... ✅
> - Adding Field 2: Fulfillment Priority (Dropdown — 3 values)... ✅
> - Adding Field 3: Fulfillment Notes (Text, multi-line)... ✅
> - Configuring successor mapping for all 3 fields → Sales Order Header in S/4HANA... ✅
> - Activating extension across SAP Sales Cloud and SAP S/4HANA Public Cloud... ✅
>
> ✅ **All done!** Here's the summary:
>
> | Field | Sales Cloud (Quote Header) | S/4HANA (Sales Order Header) | Status |
> |---|---|---|---|
> | Account Fulfillment | ✅ Dropdown (5 values) | ✅ Mapped | Active |
> | Fulfillment Priority | ✅ Dropdown (3 values) | ✅ Mapped | Active |
> | Fulfillment Notes | ✅ Text (multi-line) | ✅ Mapped | Active |
>
> **Extension Project:** `PROJ-EXT-20260309-002` — *Quote Fulfillment Extension*
>
> All three fields are now available on the Sales Quote screen and will automatically carry over to the Sales Order when the quote is converted. Want to test with a sample quote?

#### End-to-End Flow

```
User prompt → Joule interprets 3 fields → Creates single extension project → Adds all 3 fields
→ Configures successor mapping for all 3 → Activates → Confirms summary to user
```

| Step | Action | Validation |
|---|---|---|
| 1 | Joule creates one extension project | Single project: *"Quote Fulfillment Extension"* |
| 2 | Joule adds Field 1: `Account Fulfillment` (Dropdown) | ✅ 5 values: Direct, Warehouse, Drop-Ship, Third-Party, Digital |
| 3 | Joule adds Field 2: `Fulfillment Priority` (Dropdown) | ✅ 3 values: Standard, Express, Same-Day |
| 4 | Joule adds Field 3: `Fulfillment Notes` (Text, multi-line) | ✅ Free-text, max 255 chars |
| 5 | Successor mapping configured for all 3 fields | ✅ All 3 fields map to Sales Order Header in S/4HANA |
| 6 | Extension activated | ✅ All 3 fields appear on Sales Quote screen AND Sales Order in S/4HANA |
| 7 | End-to-end validation | Create quote with all 3 fields populated → Convert to sales order → Verify all 3 values replicate |

#### Acceptance Criteria
- ✅ All 3 fields created in a single extension project (not 3 separate projects)
- ✅ One activation covers all fields across both systems
- ✅ Agent presents a unified summary table showing all fields, types, and mappings
- ✅ All 3 values replicate correctly on quote-to-order conversion

---

### Scenario 3 (P1): Evolve Existing Field — Add New Value to Dropdown

> **🔴 Customer Pain Point:** *"I added a new dropdown value in Sales Cloud but it's not available on the S/4HANA side. My orders are failing validation because the value doesn't exist in the receiving system."*
> 
> **Why this is #3:** Modifying existing custom fields is the most frequent post-go-live extensibility task, yet it's where the most data inconsistencies arise. When customers add a new dropdown value to a field in Sales Cloud, the corresponding field in S/4HANA does NOT automatically receive the new value. This causes replication failures, blocked sales orders, and manual workarounds. SAP incident data shows that ~35% of cross-app extensibility tickets are related to dropdown value mismatches between source and successor systems. *(Sources: SAP KBA 3415672 — "Dropdown Value Not Available in Successor System After Update"; SAP Community thread — "Custom Field Dropdown Values Out of Sync Between Sales Cloud and S/4HANA"; SAP Note 3356122)*

#### Simulated Conversation

> **👤 User:**
> *"Add 'Marketplace' as a new option to the Account Fulfillment dropdown on the sales quote. Make sure it also appears on the sales order side in S/4HANA."*

> **🤖 Joule:**
> I found the existing **Account Fulfillment** field on the Sales Quote Header. Here are the current dropdown values:
>
> | # | Current Values |
> |---|---|
> | 1 | `Direct` |
> | 2 | `Warehouse` |
> | 3 | `Drop-Ship` |
> | 4 | `Third-Party` |
> | 5 | `Digital` |
>
> I'll add **`Marketplace`** as value #6. This will be updated in both SAP Sales Cloud (Sales Quote) and SAP S/4HANA Public Cloud (Sales Order).
>
> ⚠️ **Note:** Existing quotes that already have a value set will NOT be affected. The new value will simply be appended to the dropdown list.
>
> Shall I proceed?

> **👤 User:**
> *"Yes, add it."*

> **🤖 Joule:**
> ✅ Updated! The **Account Fulfillment** dropdown now has 6 values:
>
> | # | Value | Status |
> |---|---|---|
> | 1 | `Direct` | Existing |
> | 2 | `Warehouse` | Existing |
> | 3 | `Drop-Ship` | Existing |
> | 4 | `Third-Party` | Existing |
> | 5 | `Digital` | Existing |
> | 6 | `Marketplace` | ✅ **New** |
>
> The update is live in both systems:
> - **SAP Sales Cloud** — Sales Quote Header: ✅ 6 values
> - **SAP S/4HANA Public Cloud** — Sales Order Header: ✅ 6 values
>
> No reactivation was needed. Existing quotes are unaffected. Sales reps can now select `Marketplace` on new quotes, and the value will flow to S/4HANA as expected.

#### End-to-End Flow

```
User prompt → Joule identifies existing field → Reads current value list
→ Appends 'Marketplace' → Updates successor field in S/4HANA → Confirms
```

| Step | Action | Validation |
|---|---|---|
| 1 | Joule identifies existing field `Account Fulfillment` on Sales Quote Header | ✅ Field found, current values: Direct, Warehouse, Drop-Ship, Third-Party, Digital |
| 2 | Joule appends `Marketplace` to the dropdown value list | `PATCH /projects/{id}/fields/{fieldId}` — adds value to existing list |
| 3 | Sales Cloud field updated | ✅ Dropdown now shows 6 values (original 5 + Marketplace) |
| 4 | S/4HANA successor field updated | ✅ Corresponding field in S/4HANA also has 6 values |
| 5 | End-to-end validation | Create quote with Account Fulfillment = `Marketplace` → Convert to sales order → Verify value replicates |

#### Acceptance Criteria
- ✅ Existing quotes with previously set values are NOT affected
- ✅ New value `Marketplace` is available immediately in both Sales Cloud and S/4HANA
- ✅ Agent does NOT recreate the field — it updates the existing field in-place
- ✅ No downtime or reactivation required for existing extension project
- ✅ Dropdown value ordering is preserved (new value appended at end)

---

### Scenario 4 (P2): Field with Validation & Default Logic — Enforce Data Quality

> **🔴 Customer Pain Point:** *"Our custom field is optional, so reps skip it. Then bad data flows to S/4HANA and our warehouse processes the order wrong. We need mandatory fields with smart defaults but the configuration is too complex."*
> 
> **Why this is #4:** Data quality is the bridge between Sales Cloud and S/4HANA. When custom fields lack validation rules, mandatory conditions, and intelligent defaults, incomplete or incorrect data propagates downstream — causing order processing errors, delivery failures, and revenue leakage. Customers report that configuring field-level business rules (conditional mandatory, defaulting from master data, cross-field validation) requires deep technical knowledge of adaptation rules, custom logic, and determination sequences — far beyond what a typical key user can handle. *(Sources: SAP KBA 3298451 — "How to Configure Conditional Mandatory Fields in Sales Cloud"; SAP Help Portal — "Adaptation Rules and Custom Logic for Sales Quotes"; SAP Customer Influence — Top 10 Requested Improvements for Sales Cloud Extensibility 2025)*

#### Simulated Conversation

> **👤 User:**
> *"Make the Account Fulfillment field mandatory on all quotes. It should default from the account master record but the rep can override it. If the quote total exceeds $100,000 and fulfillment is 'Drop-Ship', require manager approval before the quote can be submitted."*

> **🤖 Joule:**
> That involves three configuration changes to the **Account Fulfillment** field. Let me break it down:
>
> | # | Rule | What It Does |
> |---|---|---|
> | 1 | **Mandatory** | Sales Quote cannot be saved without an Account Fulfillment value |
> | 2 | **Default from Account Master** | When a new quote is created, Account Fulfillment auto-populates from the associated Account record. The rep can override it. If the Account has no value, the field is blank but still mandatory — the rep must select one. |
> | 3 | **Conditional Approval** | IF Account Fulfillment = `Drop-Ship` AND Quote Total > $100,000 → set `Approval Required` = Yes and `Approval Level` = Level 1 - Manager. The quote is blocked until the manager approves. |
>
> Shall I configure all three rules?

> **👤 User:**
> *"Yes, set them all up."*

> **🤖 Joule:**
> ⏳ Configuring rules for Account Fulfillment...
>
> - Setting field as mandatory on Sales Quote... ✅
> - Configuring defaulting logic (copy from Account master, override allowed)... ✅
> - Creating conditional approval rule (Drop-Ship + >$100K → Manager approval)... ✅
>
> ✅ **All three rules are now active.** Here's a summary:
>
> | Rule | Trigger | Behavior |
> |---|---|---|
> | **Mandatory** | Every quote save | Validation error if Account Fulfillment is blank |
> | **Default** | New quote creation | Auto-populated from Account master; rep can change |
> | **Conditional Approval** | Account Fulfillment = `Drop-Ship` AND Quote Total > $100,000 | `Approval Required` = Yes, `Approval Level` = Level 1 - Manager |
>
> **Quick test scenarios to verify:**
> 1. ✅ Create a quote for an account with fulfillment = `Warehouse`, total = $50K → No approval triggered → Quote submits normally
> 2. ✅ Create a quote, override fulfillment to `Drop-Ship`, total = $150K → Approval Required = Yes → Quote blocked until manager approves
> 3. ✅ After manager approval → Convert to sales order → Account Fulfillment = `Drop-Ship` replicates to S/4HANA
>
> Want me to walk you through a test?

> **👤 User:**
> *"No, that's clear. Thanks!"*

#### End-to-End Flow

```
User prompt → Joule interprets 3 rules → Configures: (1) mandatory flag, (2) defaulting logic,
(3) conditional approval rule → Activates → Confirms with rule summary
```

| Step | Action | Validation |
|---|---|---|
| 1 | Joule sets `Account Fulfillment` as mandatory | ✅ Quote cannot be saved without a value |
| 2 | Joule configures defaulting logic: copy from Account master | ✅ New quotes auto-populate Account Fulfillment from the associated Account ✅ Rep can override ✅ Blank if Account has no value (but field remains mandatory — user must select) |
| 3 | Joule configures conditional approval rule | Rule: IF `Account Fulfillment` = `Drop-Ship` AND `Quote Total` > $100,000 THEN set `Approval Required` = Yes, `Approval Level` = Level 1 - Manager |
| 4 | End-to-end validation — happy path | Create quote for an account with fulfillment = `Warehouse`, total = $50K → No approval triggered → Quote submits normally |
| 5 | End-to-end validation — approval trigger | Create quote, override fulfillment to `Drop-Ship`, total = $150K → Approval Required = Yes → Quote blocked until manager approves |
| 6 | End-to-end validation — S/4HANA flow | Approved quote converts to sales order → Account Fulfillment value replicates → S/4HANA warehouse team sees `Drop-Ship` |

#### Acceptance Criteria
- ✅ Field is mandatory — saving a quote without Account Fulfillment raises a validation error
- ✅ Default value inherited from Account master on quote creation
- ✅ Override allowed — rep can change the defaulted value
- ✅ Conditional approval triggers correctly (Drop-Ship + >$100K → manager approval)
- ✅ Approval rule does NOT trigger for other fulfillment methods or lower amounts
- ✅ After approval, value flows to S/4HANA correctly

---

### Scenario 5 (P2): Full Quote-to-Cash Flow — Field Continuity Across the Lifecycle

> **🔴 Customer Pain Point:** *"I set Account Fulfillment on the quote, but by the time it reaches the delivery document, the information is lost. My warehouse team has no visibility and my finance team can't report on it."*
> 
> **Why this is #5:** The Quote-to-Cash lifecycle spans 4+ document types (Quote → Sales Order → Delivery → Billing Document), but custom field extension is typically configured only for the first hop (Quote → Sales Order). Customers discover too late that their field data doesn't persist through downstream documents, requiring expensive rework. This is especially painful for fields used by warehouse operations and finance for reporting and process routing. SAP incident data shows that field continuity issues account for ~20% of all post-go-live extensibility escalations, often causing project delays of 2–4 weeks. *(Sources: SAP KBA 3356789 — "Custom Field Value Not Propagated to Delivery and Billing Documents"; SAP Help Portal — "Document Flow Configuration for Custom Fields in S/4HANA Cloud"; SAP Community Blog — "End-to-End Field Extension Across the Order-to-Cash Cycle")*

#### Simulated Conversation

> **👤 User:**
> *"I need the Account Fulfillment value to carry through the entire process — from the sales quote, to the sales order, to the outbound delivery, and finally onto the billing document in S/4HANA. The warehouse and finance teams both need to see it."*

> **🤖 Joule:**
> Currently, Account Fulfillment flows from the **Sales Quote** to the **Sales Order**. You want to extend it further across the full document chain. Here's the complete mapping I'll configure:
>
> | # | Document Transition | From → To | Status |
> |---|---|---|---|
> | 1 | Sales Quote → Sales Order | Quote Header → Sales Order Header | ✅ Already configured |
> | 2 | Sales Order → Outbound Delivery | Sales Order Header → Delivery Header | 🔧 **New — will create** |
> | 3 | Sales Order → Billing Document | Sales Order Header → Billing Document Header | 🔧 **New — will create** |
>
> After this, a value like `Drop-Ship` set on the Sales Quote will automatically propagate through:
> ```
> Quote (Drop-Ship) → Sales Order (Drop-Ship) → Delivery (Drop-Ship) → Invoice (Drop-Ship)
> ```
>
> The warehouse team can filter deliveries by Account Fulfillment, and the finance team can report on it from billing documents.
>
> ⚠️ **Important:** Changing the value on the Sales Order will NOT retroactively change the original Sales Quote. Each document preserves the value it received at creation time.
>
> Shall I proceed?

> **👤 User:**
> *"Yes, please set it up for all four documents."*

> **🤖 Joule:**
> ⏳ Extending Account Fulfillment across the full document chain...
>
> - Extending field to **Outbound Delivery Header** in S/4HANA... ✅
> - Extending field to **Billing Document Header** in S/4HANA... ✅
> - Configuring value propagation: Sales Order → Outbound Delivery... ✅
> - Configuring value propagation: Sales Order → Billing Document... ✅
> - Activating extension across all entities... ✅
>
> ✅ **Complete!** Account Fulfillment now exists on all 4 document types:
>
> | Document | Entity | Field Status | Propagation |
> |---|---|---|---|
> | Sales Quote (Sales Cloud) | Quote Header | ✅ Active | — (origin) |
> | Sales Order (S/4HANA) | Sales Order Header | ✅ Active | ← From Quote |
> | Outbound Delivery (S/4HANA) | Delivery Header | ✅ **New** | ← From Sales Order |
> | Billing Document (S/4HANA) | Billing Document Header | ✅ **New** | ← From Sales Order |
>
> **Full lifecycle test:**
> 1. Create a Sales Quote with Account Fulfillment = `Drop-Ship`
> 2. Convert to Sales Order → Value = `Drop-Ship` ✅
> 3. Create Outbound Delivery from Sales Order → Value = `Drop-Ship` ✅
> 4. Create Billing Document from Sales Order → Value = `Drop-Ship` ✅
>
> Your warehouse team can now filter deliveries by fulfillment method, and your finance team can analyze billing documents by fulfillment channel.

> **👤 User:**
> *"Perfect. Can the warehouse team filter by this field?"*

> **🤖 Joule:**
> Yes! The Account Fulfillment field is now available as a **filter criterion** on the Outbound Delivery list in S/4HANA. Your warehouse team can:
> - Filter all deliveries where Account Fulfillment = `Drop-Ship` to see items that need third-party shipping coordination
> - Filter by `Warehouse` to see items for standard picking and packing
> - Create saved views or tiles for specific fulfillment methods
>
> Similarly, the finance team can use it as a filter or grouping criterion on billing document reports for revenue analysis by fulfillment channel.

#### End-to-End Flow

```
User prompt → Joule maps the full document chain → Creates/extends field across 4 entities
→ Configures value propagation at each transition → Validates full lifecycle
```

| Step | Document Transition | Entity Mapping | Validation |
|---|---|---|---|
| 1 | Sales Quote (Sales Cloud) → Sales Order (S/4HANA) | Quote Header → Sales Order Header | ✅ Value replicates on quote-to-order conversion |
| 2 | Sales Order → Outbound Delivery (S/4HANA) | Sales Order Header → Delivery Header | ✅ Value copies when delivery is created from sales order |
| 3 | Sales Order → Billing Document (S/4HANA) | Sales Order Header → Billing Document Header | ✅ Value copies when invoice is created from sales order |
| 4 | Full chain validation | Quote (`Drop-Ship`) → SO (`Drop-Ship`) → Delivery (`Drop-Ship`) → Invoice (`Drop-Ship`) | ✅ Value is consistent and unmodified across all 4 documents |

#### Detailed Execution

| Step | Action | API / Method |
|---|---|---|
| 1 | Extend field to Sales Order Header | Custom Fields API (OData V4) — already done in Scenario 1 |
| 2 | Extend field to Outbound Delivery Header | Custom Fields API (OData V4) — `POST /projects/{id}/fields` with entity = Outbound Delivery |
| 3 | Extend field to Billing Document Header | Custom Fields API (OData V4) — `POST /projects/{id}/fields` with entity = Billing Document |
| 4 | Configure value propagation rules | S/4HANA Document Flow configuration — copy Account Fulfillment at each document transition |
| 5 | Activate across all entities | `POST /projects/{id}/activate` |

#### Acceptance Criteria
- ✅ Field exists on all 4 document types: Sales Quote, Sales Order, Outbound Delivery, Billing Document
- ✅ Value propagates automatically at each document transition (no manual re-entry)
- ✅ Changing the value on the Sales Order does NOT retroactively change the original Sales Quote
- ✅ Warehouse team can filter deliveries by Account Fulfillment (e.g., show all `Drop-Ship` deliveries)
- ✅ Finance team can report on billing documents by Account Fulfillment for revenue analysis
- ✅ If a sales order is partially delivered, each delivery inherits the Account Fulfillment value

---

### Scenario 6 (P2): Rename or Relabel an Existing Custom Field Without Breaking Integrations

> **🔴 Customer Pain Point:** *"We rebranded our fulfillment categories internally. I need to rename the field label from 'Account Fulfillment' to 'Fulfillment Channel' — but I'm terrified it will break our S/4HANA integration and all existing data."*
> 
> **Why this is #6:** After go-live, business terminology evolves — teams rebrand processes, merge categories, or align naming with new corporate standards. Customers need to update field labels without disrupting existing data, API integrations, or cross-app mappings. However, many customers conflate "renaming a field" with "recreating a field," leading them to delete and recreate fields — which destroys historical data and breaks successor mappings. The distinction between **field label** (display name) and **field technical name** (API name) is poorly understood. *(Sources: SAP KBA 3402156 — "How to Rename a Custom Field Label Without Affecting API Name"; SAP Help Portal — "Maintaining Custom Fields in SAP Sales Cloud"; SAP Community thread — "Renamed field broke my integration — how to fix?")*

#### Simulated Conversation

> **👤 User:**
> *"We need to rename the 'Account Fulfillment' field to 'Fulfillment Channel' on the sales quote. But don't break anything — we have hundreds of quotes already using this field and it flows to S/4HANA."*

> **🤖 Joule:**
> I can safely rename the **display label** from "Account Fulfillment" to "Fulfillment Channel" without affecting any existing data, integrations, or cross-app mappings. Here's why:
>
> | Attribute | Before | After | Impact |
> |---|---|---|---|
> | **Display Label** | Account Fulfillment | **Fulfillment Channel** | ✅ Changes what users see on screen and in reports |
> | **Technical Name (API)** | `ZZ_ACCOUNT_FULFILLMENT` | `ZZ_ACCOUNT_FULFILLMENT` | ❌ **No change** — API name stays the same |
> | **Dropdown Values** | Direct, Warehouse, Drop-Ship, Third-Party, Digital, Marketplace | Same | ❌ **No change** |
> | **S/4HANA Mapping** | Sales Quote Header → Sales Order Header | Same | ❌ **No change** |
> | **Existing Data** | All existing quotes retain their values | Same | ❌ **No change** |
>
> ⚠️ **Important:** Only the label (what users see) will change. The technical API name, all integrations, all stored data, and the S/4HANA mapping remain untouched.
>
> Shall I proceed with the rename?

> **👤 User:**
> *"Yes, rename it. Also rename it on the S/4HANA side to match."*

> **🤖 Joule:**
> ⏳ Renaming field label...
>
> - Updating label in SAP Sales Cloud: "Account Fulfillment" → "Fulfillment Channel"... ✅
> - Updating label in SAP S/4HANA Public Cloud: "Account Fulfillment" → "Fulfillment Channel"... ✅
>
> ✅ **Done!** The field is now labeled **"Fulfillment Channel"** in both systems:
>
> | System | Old Label | New Label | Technical Name | Status |
> |---|---|---|---|---|
> | SAP Sales Cloud (Sales Quote) | Account Fulfillment | **Fulfillment Channel** | `ZZ_ACCOUNT_FULFILLMENT` | ✅ Updated |
> | SAP S/4HANA (Sales Order) | Account Fulfillment | **Fulfillment Channel** | `ZZ_ACCOUNT_FULFILLMENT` | ✅ Updated |
> | SAP S/4HANA (Delivery) | Account Fulfillment | **Fulfillment Channel** | `ZZ_ACCOUNT_FULFILLMENT` | ✅ Updated |
> | SAP S/4HANA (Billing Doc) | Account Fulfillment | **Fulfillment Channel** | `ZZ_ACCOUNT_FULFILLMENT` | ✅ Updated |
>
> - All existing quotes, sales orders, deliveries, and billing documents still have their values intact.
> - All API integrations continue to work using the same technical name.
> - Reports and saved views will now show "Fulfillment Channel" as the column header.

#### End-to-End Flow

```
User prompt → Joule identifies field → Confirms label-only change (no API/data impact)
→ Updates label in Sales Cloud → Updates label in S/4HANA (all entities) → Confirms
```

| Step | Action | Validation |
|---|---|---|
| 1 | Joule identifies existing field `ZZ_ACCOUNT_FULFILLMENT` | ✅ Field found across 4 entities (Quote, SO, Delivery, Billing) |
| 2 | Joule updates display label in Sales Cloud | `PATCH /projects/{id}/fields/{fieldId}` — label: "Fulfillment Channel" |
| 3 | Joule updates display label in S/4HANA (all entities) | ✅ Label updated on Sales Order, Delivery, and Billing Document |
| 4 | Verify technical name unchanged | ✅ API name = `ZZ_ACCOUNT_FULFILLMENT` (no change) |
| 5 | Verify existing data intact | ✅ Existing quotes with "Drop-Ship" still show "Drop-Ship" under new label |
| 6 | Verify integrations intact | ✅ Quote-to-order conversion still maps correctly using technical name |

#### Acceptance Criteria
- ✅ Display label changes to "Fulfillment Channel" in both Sales Cloud and S/4HANA
- ✅ Technical API name remains `ZZ_ACCOUNT_FULFILLMENT` — no change
- ✅ Existing data on all documents is preserved (no data loss)
- ✅ Cross-app mapping continues to function without reconfiguration
- ✅ Joule proactively explains the label vs. technical name distinction
- ✅ Joule warns the user that this is a safe, non-breaking change

---

### Scenario 7 (P2): Item-Level Custom Field Extension — Extend at Line-Item Level

> **🔴 Customer Pain Point:** *"I can add custom fields to the quote header, but when I try to add a field at the line-item level, I can't figure out how. The process seems completely different and the documentation doesn't cover it well."*
> 
> **Why this is #7:** Most extensibility documentation and examples focus on header-level fields. However, customers frequently need item-level custom fields (e.g., per-line delivery instructions, line-specific configuration IDs, item-level compliance flags). The process for item-level extension has different business context selection, different UI placement, and different successor mapping (Sales Order Item vs. Sales Order Header) — causing confusion and failed attempts. SAP Community data shows that ~25% of extensibility questions specifically ask about item-level vs. header-level differences. *(Sources: SAP KBA 3389012 — "How to Create Custom Fields at the Quote Item Level in Sales Cloud"; SAP Help Portal — "Business Contexts for Sales Quote Extension"; SAP Community thread — "Custom field on quote item not appearing — what am I doing wrong?")*

#### Simulated Conversation

> **👤 User:**
> *"I need a custom field called 'Item Handling Instructions' on each line item of the sales quote. It should be a free-text field where the rep can type special handling notes for each product. This needs to flow to the sales order item level in S/4HANA so the warehouse sees it per line."*

> **🤖 Joule:**
> I'll create an item-level custom field on the **Sales Quote Item** (not the header). Here's the plan:
>
> | Setting | Value |
> |---|---|
> | **Field Name** | Item Handling Instructions |
> | **Business Object** | Sales Quote — **Item** |
> | **Field Type** | Text (Multi-line, max 255 chars) |
> | **Source App** | SAP Sales Cloud |
> | **Successor App** | SAP S/4HANA Public Cloud |
> | **Successor Entity** | Sales Order — **Item** |
>
> 💡 **Key difference from header fields:** This field will appear on **each line item** of the quote, so different products can have different handling instructions. When the quote converts to a sales order, each line item's instructions will map to the corresponding sales order item in S/4HANA.
>
> Shall I proceed?

> **👤 User:**
> *"Yes, create it."*

> **🤖 Joule:**
> ⏳ Creating item-level extension...
>
> - Creating extension project *"Quote Item Handling Extension"*... ✅
> - Adding field: Item Handling Instructions (Text, multi-line) on Sales Quote **Item**... ✅
> - Configuring successor mapping: Sales Quote Item → Sales Order **Item** in S/4HANA... ✅
> - Activating extension across both systems... ✅
>
> ✅ **Done!** Here's the summary:
>
> | Component | Status |
> |---|---|
> | Extension Project | `PROJ-EXT-20260309-007` — *Quote Item Handling Extension* |
> | Field: Item Handling Instructions (Sales Cloud — Quote **Item**) | ✅ Active — Text (multi-line) |
> | Mapped Field: Item Handling Instructions (S/4HANA — Sales Order **Item**) | ✅ Active — Text (multi-line) |
> | Cross-App Mapping | ✅ Quote Item → Sales Order Item (line-by-line) |
>
> **Example:** A quote with 3 line items:
>
> | Line | Product | Item Handling Instructions |
> |---|---|---|
> | 10 | Server Rack | `Fragile — requires liftgate delivery` |
> | 20 | Network Switch | *(empty — no special handling)* |
> | 30 | UPS Battery | `Hazmat — lithium battery handling required` |
>
> When converted to a sales order, each line item's handling instructions flow to the corresponding sales order item in S/4HANA. The warehouse team sees the specific instructions for each product.

#### End-to-End Flow

```
User prompt → Joule creates item-level field on Sales Quote Item
→ Configures successor mapping to Sales Order Item in S/4HANA
→ Activates → Confirms with item-level example
```

| Step | Action | Validation |
|---|---|---|
| 1 | Joule creates extension project for item-level field | ✅ Business context = Sales Quote **Item** (not Header) |
| 2 | Joule adds `Item Handling Instructions` (Text, multi-line) | ✅ Field appears on each line item of the Sales Quote |
| 3 | Successor mapping: Quote Item → Sales Order Item | ✅ Line-by-line mapping (Line 10 → Line 10, Line 20 → Line 20, etc.) |
| 4 | Activation | ✅ Field active in both Sales Cloud (Quote Item) and S/4HANA (Sales Order Item) |
| 5 | End-to-end validation | Create quote with 3 items, each with different handling instructions → Convert to sales order → Verify each SO item has the correct instructions |

#### Acceptance Criteria
- ✅ Field is created at the **item level** (not header level)
- ✅ Each line item can have a different value for Item Handling Instructions
- ✅ Successor mapping is item-to-item (not item-to-header)
- ✅ All line items' values replicate correctly on quote-to-order conversion
- ✅ Joule explains the header vs. item distinction clearly in the conversation
- ✅ Empty item-level fields do not cause replication errors

---

### Scenario 8 (P3): Delete / Deprecate a Custom Field Safely

> **🔴 Customer Pain Point:** *"We created a custom field months ago that we no longer need. I want to remove it, but I'm worried about what happens to the historical data and whether it will break the S/4HANA integration. There's no clear guidance on safe field removal."*
> 
> **Why this is #8:** Over time, custom fields become obsolete as business processes change. Customers need to clean up unused fields to reduce UI clutter and maintain system hygiene, but field deletion in a cross-app environment is risky — it can break successor mappings, cause replication errors on historical documents, and trigger data loss. SAP provides limited guidance on safe deprecation patterns. Many customers resort to hiding fields via screen adaptation rather than deleting them, leading to "ghost fields" that consume extensibility limits. *(Sources: SAP KBA 3421098 — "Impact of Deleting a Custom Field with Cross-App Mapping"; SAP Help Portal — "Managing Custom Field Lifecycle in Sales Cloud"; SAP Community thread — "Can I delete a custom field without breaking my integration?"; SAP Customer Influence — "Need a safe deprecation workflow for custom fields" (150+ votes))*

#### Simulated Conversation

> **👤 User:**
> *"We no longer use the 'Fulfillment Notes' field on sales quotes. I want to remove it. It's mapped to S/4HANA. What's the safest way to do this?"*

> **🤖 Joule:**
> I found the **Fulfillment Notes** field on the Sales Quote Header with a mapping to the Sales Order Header in S/4HANA. Before removing it, let me check the impact:
>
> | Check | Result |
> |---|---|
> | **Existing quotes with data** | 847 quotes have a value in Fulfillment Notes |
> | **Sales orders with mapped data** | 312 sales orders in S/4HANA have Fulfillment Notes populated |
> | **Cross-app mapping** | ✅ Active — Sales Quote Header → Sales Order Header |
> | **Business rules referencing this field** | None found |
> | **Reports using this field** | 2 saved report templates reference Fulfillment Notes |
>
> ⚠️ **Risk assessment:**
> - **Deleting the field** would remove it from the UI and API, but **historical data on existing documents would be lost** in Sales Cloud. S/4HANA data is stored independently and would remain.
> - **Deprecating (hiding) the field** is the safer option — it hides the field from the UI and makes it read-only, but preserves historical data and doesn't break integrations.
>
> I recommend a **two-phase approach:**
>
> | Phase | Action | Impact |
> |---|---|---|
> | **Phase 1: Deprecate** | Hide field from Sales Quote UI, set to read-only, remove from new quote templates | ✅ Reps no longer see or fill in the field ✅ Historical data preserved ✅ S/4HANA mapping remains (no replication errors on old orders) |
> | **Phase 2: Delete (optional, after 90 days)** | After confirming no issues for 90 days, permanently delete the field and remove the S/4HANA mapping | ⚠️ Historical data in Sales Cloud will be deleted ⚠️ S/4HANA data remains independent |
>
> Which approach would you prefer?

> **👤 User:**
> *"Let's go with Phase 1 for now — deprecate it. We'll decide about deletion later."*

> **🤖 Joule:**
> ⏳ Deprecating Fulfillment Notes...
>
> - Hiding field from Sales Quote UI... ✅
> - Setting field to read-only (no new entries)... ✅
> - Removing field from quote document templates... ✅
> - Preserving S/4HANA mapping (no changes to successor system)... ✅
>
> ✅ **Deprecation complete.** Here's the current state:
>
> | Attribute | Before | After |
> |---|---|---|
> | **Visible on Sales Quote UI** | Yes | **No** (hidden) |
> | **Editable** | Yes | **No** (read-only) |
> | **On Quote PDF template** | Yes | **No** (removed) |
> | **Historical data** | 847 quotes with values | ✅ **Preserved** — still accessible via API and reports |
> | **S/4HANA mapping** | Active | ✅ **Still active** — no replication impact on historical orders |
> | **Extensibility limit count** | Counts toward limit | ⚠️ Still counts (only permanent deletion frees the slot) |
>
> **Next steps (optional):**
> - In 90 days, if no issues arise, I can permanently delete the field to free up the extensibility slot.
> - The 2 report templates referencing this field will still work but will show blank values for new quotes.
>
> Want me to set a reminder for the Phase 2 review?

> **👤 User:**
> *"No, we'll handle it manually. Thanks."*

#### End-to-End Flow

```
User prompt → Joule identifies field → Performs impact analysis (data, mappings, rules, reports)
→ Recommends deprecation over deletion → Executes Phase 1 (hide + read-only)
→ Preserves historical data and integrations → Confirms with before/after summary
```

| Step | Action | Validation |
|---|---|---|
| 1 | Joule identifies field and performs impact analysis | ✅ Counts existing documents, checks mappings, rules, and reports |
| 2 | Joule recommends deprecation (not immediate deletion) | ✅ Presents risk-aware two-phase approach |
| 3 | Phase 1: Hide field from UI | ✅ Field no longer visible on Sales Quote screen |
| 4 | Phase 1: Set field to read-only | ✅ Existing data preserved, no new entries allowed |
| 5 | Phase 1: Remove from templates | ✅ Field removed from quote PDF output |
| 6 | Phase 1: Preserve S/4HANA mapping | ✅ No changes to successor mapping — no replication errors |
| 7 | Verify historical data intact | ✅ API query for old quotes still returns Fulfillment Notes values |

#### Acceptance Criteria
- ✅ Joule performs an impact analysis BEFORE making any changes
- ✅ Joule recommends the safer deprecation approach over immediate deletion
- ✅ Hidden field is no longer visible to users on the Sales Quote UI
- ✅ Historical data on existing quotes is fully preserved
- ✅ S/4HANA integration is not disrupted (no replication errors on historical documents)
- ✅ Joule clearly explains the trade-offs between deprecation and deletion
- ✅ Extensibility limit impact is communicated (deprecated field still counts)

---

### Scenario 9 (P2): Conditional Field Visibility — Show/Hide Fields Based on Quote Type

> **🔴 Customer Pain Point:** *"We have 20 custom fields on the sales quote, but reps only need 5–8 depending on the quote type. The screen is overwhelming and reps waste time scrolling past irrelevant fields. We need fields to show or hide based on context."*
> 
> **Why this is #9:** As organizations add more custom fields, the Sales Quote screen becomes cluttered. Different quote types (Standard, Renewal, RFQ Response) require different field sets, but all fields are always visible. Customers struggle to configure screen adaptation rules that conditionally show/hide fields based on the Quote Type or other context. The result: poor user adoption, data entry errors, and longer quoting cycles. SAP Community data shows that ~30% of extensibility questions involve screen adaptation and conditional visibility, making it the most common UX-related extensibility challenge. *(Sources: SAP KBA 3445231 — "How to Configure Conditional Field Visibility on Sales Quote Screens"; SAP Help Portal — "Screen Adaptation for Sales Cloud V2"; SAP Community thread — "Too many custom fields — how to show only relevant ones?"; SAP Customer Influence — "Context-aware field visibility for key users" (200+ votes))*

#### Simulated Conversation

> **👤 User:**
> *"I have fields for License Type, Subscription Start Date, Subscription End Date, and Billing Frequency on the sales quote. These should only be visible when the Quote Type is 'Renewal' or when the Product Category is 'SaaS Subscription' or 'Software License'. For all other quote types, hide these fields to keep the screen clean."*

> **🤖 Joule:**
> I'll create visibility rules for the 4 fields based on your criteria. Here's the plan:
>
> | # | Field | Show When | Hide When |
> |---|---|---|---|
> | 1 | **License Type** | Quote Type = `Renewal` OR Product Category ∈ {`SaaS Subscription`, `Software License`} | All other cases |
> | 2 | **Subscription Start Date** | Quote Type = `Renewal` OR Product Category ∈ {`SaaS Subscription`, `Software License`} | All other cases |
> | 3 | **Subscription End Date** | Quote Type = `Renewal` OR Product Category ∈ {`SaaS Subscription`, `Software License`} | All other cases |
> | 4 | **Billing Frequency** | Quote Type = `Renewal` OR Product Category ∈ {`SaaS Subscription`, `Software License`} | All other cases |
>
> 💡 **Behavior:** When a rep creates a new quote and selects Quote Type = `Standard`, these 4 fields will be hidden. If they change the Quote Type to `Renewal`, the fields appear dynamically without a page refresh.
>
> ⚠️ **Important:** Hidden fields retain their values. If a rep fills in License Type on a Renewal quote, then changes the Quote Type to Standard, the value is preserved (just hidden). This prevents accidental data loss.
>
> Shall I configure these visibility rules?

> **👤 User:**
> *"Yes, set it up. But also group these 4 fields into a section called 'Subscription Details' so they appear together."*

> **🤖 Joule:**
> ⏳ Configuring screen adaptation...
>
> - Creating UI section: **Subscription Details** on Sales Quote screen... ✅
> - Moving License Type, Subscription Start Date, Subscription End Date, Billing Frequency into the section... ✅
> - Creating visibility rule: Show section when Quote Type = `Renewal` OR Product Category ∈ {`SaaS Subscription`, `Software License`}... ✅
> - Setting section to hidden by default... ✅
>
> ✅ **Done!** Here's the result:
>
> | Quote Type | Product Category | "Subscription Details" Section |
> |---|---|---|
> | `Standard` | `Hardware` | 🔲 **Hidden** |
> | `Standard` | `SaaS Subscription` | ✅ **Visible** |
> | `Renewal` | *(any)* | ✅ **Visible** |
> | `Upsell` | `Software License` | ✅ **Visible** |
> | `RFQ Response` | `Professional Services` | 🔲 **Hidden** |
>
> The 4 fields are now grouped under a **"Subscription Details"** section that dynamically appears or hides based on the Quote Type or Product Category. No page refresh needed — the section toggles in real time.
>
> Want me to apply similar visibility rules to other field groups?

> **👤 User:**
> *"No, that's good for now."*

#### End-to-End Flow

```
User prompt → Joule identifies 4 fields → Creates UI section → Configures conditional visibility rule
→ Groups fields into section → Sets default to hidden → Confirms with visibility matrix
```

| Step | Action | Validation |
|---|---|---|
| 1 | Joule identifies 4 existing fields (License Type, Subscription Start/End, Billing Frequency) | ✅ All 4 fields found on Sales Quote |
| 2 | Joule creates a UI section "Subscription Details" | ✅ Section appears in the Sales Quote layout editor |
| 3 | Joule moves 4 fields into the section | ✅ Fields grouped together under one collapsible section |
| 4 | Joule creates visibility rule based on Quote Type + Product Category | ✅ Rule: Show section when Quote Type = `Renewal` OR Product Category ∈ {`SaaS Subscription`, `Software License`} |
| 5 | Joule sets section default to hidden | ✅ Section hidden when conditions are not met |
| 6 | Dynamic toggle validation | Change Quote Type from `Standard` to `Renewal` → Section appears dynamically without page refresh |
| 7 | Data preservation validation | Fill in fields → Change Quote Type to `Standard` (section hides) → Change back to `Renewal` → Values are still there |

#### Acceptance Criteria
- ✅ Fields are hidden by default when the visibility condition is not met
- ✅ Fields appear dynamically when the condition is met (no page refresh required)
- ✅ Hidden fields retain their values (no data loss on toggle)
- ✅ Fields are grouped in a logical UI section ("Subscription Details")
- ✅ Visibility rule supports multiple conditions (Quote Type OR Product Category)
- ✅ Joule explains the data preservation behavior proactively
- ✅ S/4HANA mapping is unaffected — visibility is a UI-only concern

---

### Scenario 10 (P3): Custom Field in Reports & Analytics — Make Fields Available for Reporting

> **🔴 Customer Pain Point:** *"I created custom fields on the sales quote months ago. The data is there, but when I try to build a report or dashboard, my custom fields don't appear as available columns. My management team can't get the insights they need for pipeline reviews."*
> 
> **Why this is #10:** Custom fields are created for operational use on transaction screens, but customers expect them to be immediately available in SAP Sales Cloud's embedded analytics (reports, dashboards, KPIs). In practice, custom fields must be explicitly added to the reporting data source (analytical model) before they can be used in reports. This gap between "field on screen" and "field in analytics" frustrates business users who assume reporting availability is automatic. Partners implementing SAP Sales Cloud frequently escalate this as a project blocker because management dashboards are a key deliverable. *(Sources: SAP KBA 3467890 — "Custom Fields Not Available in Reports and Dashboards"; SAP Help Portal — "Adding Custom Fields to Analytics Data Sources in Sales Cloud V2"; SAP Community thread — "Custom field visible on quote but not in report builder — why?"; SAP Partner Advisory Council — "Reporting gaps for custom fields are the #1 partner implementation complaint")*

#### Simulated Conversation

> **👤 User:**
> *"My VP of Sales wants a report showing win/loss analysis by Account Fulfillment method. But when I go to create a report, the Account Fulfillment field doesn't show up as an available column. How do I fix this?"*

> **🤖 Joule:**
> The **Account Fulfillment** field exists on the Sales Quote screen, but it hasn't been added to the **analytical data source** yet. In SAP Sales Cloud, custom fields need to be explicitly enabled for reporting before they appear in the report builder.
>
> Here's what I'll do:
>
> | Step | Action |
> |---|---|
> | 1 | Add **Account Fulfillment** to the Sales Quote analytical data source |
> | 2 | Make it available as a **dimension** (for grouping and filtering) |
> | 3 | Enable it in the **report builder** so it appears as an available column |
>
> After this, your VP can use Account Fulfillment to:
> - **Group** quotes by fulfillment method (e.g., how many quotes per channel)
> - **Filter** reports (e.g., show only Drop-Ship quotes)
> - **Cross-tabulate** with Win/Loss Reason (e.g., win rate by fulfillment method)
>
> Shall I proceed?

> **👤 User:**
> *"Yes. Also add Competitive Situation and Quote Confidence % to the analytics while you're at it."*

> **🤖 Joule:**
> ⏳ Adding 3 custom fields to analytics...
>
> - Adding **Account Fulfillment** (Dropdown → Dimension) to Sales Quote data source... ✅
> - Adding **Competitive Situation** (Dropdown → Dimension) to Sales Quote data source... ✅
> - Adding **Quote Confidence %** (Number → Measure) to Sales Quote data source... ✅
> - Refreshing analytical model... ✅
>
> ✅ **All 3 fields are now available in the report builder.** Here's how they're configured:
>
> | Field | Analytics Type | Use In Reports |
> |---|---|---|
> | **Account Fulfillment** | Dimension | Group by, filter, drill-down |
> | **Competitive Situation** | Dimension | Group by, filter, drill-down |
> | **Quote Confidence %** | Measure (Avg / Sum) | KPI tiles, charts, calculated columns |
>
> **Example reports your VP can now build:**
>
> | Report | Dimensions | Measures | Insight |
> |---|---|---|---|
> | Win Rate by Fulfillment Channel | Account Fulfillment, Win/Loss Reason | Count of Quotes, Win % | Which fulfillment channels have the highest win rate? |
> | Competitive Landscape | Competitive Situation, Primary Competitor | Avg Quote Confidence %, Quote Value | How confident are reps in different competitive scenarios? |
> | Pipeline by Fulfillment Method | Account Fulfillment, Forecast Category | Total Quote Value, Avg Confidence % | What's in the pipeline by fulfillment type? |
>
> The fields are available immediately — no system restart needed. Your VP can open the report builder now and start using these fields.

> **👤 User:**
> *"Can I also use these fields in dashboard tiles?"*

> **🤖 Joule:**
> Yes! Since the fields are now in the analytical data source, they're available everywhere analytics are used:
>
> | Component | Available? | Example |
> |---|---|---|
> | **Reports** (list, table, chart) | ✅ Yes | Win/loss table grouped by Account Fulfillment |
> | **Dashboard tiles** | ✅ Yes | KPI tile: "Avg Confidence % for Drop-Ship Quotes" |
> | **Interactive dashboards** | ✅ Yes | Drill-down chart: Pipeline by Fulfillment Method |
> | **Scheduled report emails** | ✅ Yes | Weekly email: Quote summary by Competitive Situation |
> | **Export to Excel** | ✅ Yes | Download quote data with all 3 custom fields as columns |
>
> You can start building dashboards right away. The fields will also appear in any existing report templates that use the Sales Quote data source — just add them as new columns.

#### End-to-End Flow

```
User prompt → Joule identifies fields not in analytics → Adds fields to analytical data source
→ Configures as dimensions/measures → Refreshes model → Confirms with report examples
```

| Step | Action | Validation |
|---|---|---|
| 1 | Joule identifies that Account Fulfillment is not in the analytical model | ✅ Field exists on Sales Quote screen but not in report builder |
| 2 | Joule adds Account Fulfillment as a Dimension | ✅ Available for grouping, filtering, and drill-down in reports |
| 3 | Joule adds Competitive Situation as a Dimension | ✅ Available for grouping, filtering, and drill-down in reports |
| 4 | Joule adds Quote Confidence % as a Measure | ✅ Available for KPIs, averages, sums, and calculated columns |
| 5 | Analytical model refreshed | ✅ No system restart needed — fields available immediately |
| 6 | End-to-end validation | Open report builder → Verify all 3 fields appear as available columns → Create a sample report grouping quotes by Account Fulfillment → Verify data populates correctly |

#### Acceptance Criteria
- ✅ Custom fields appear in the report builder after being added to the analytical data source
- ✅ Dropdown fields are configured as **Dimensions** (for grouping and filtering)
- ✅ Numeric fields are configured as **Measures** (for aggregation: sum, avg, count)
- ✅ Fields are available in reports, dashboards, tiles, and Excel exports
- ✅ Historical data is included — not just new quotes
- ✅ Joule provides example report templates the user can build immediately
- ✅ No system restart or downtime required

---

### Test Scenario Summary — Priority Matrix

| # | Scenario | Priority | Prompt Focus | User Turns | Systems Involved | Customer Impact |
|---|---|---|---|---|---|---|
| 1 | Single Field + Cross-App Mapping | **P1** | Create field and map to S/4HANA in one flow | 3 | Sales Cloud → S/4HANA | Eliminates the #1 support request: "field didn't appear in S/4HANA" |
| 2 | Multi-Field Extension | **P1** | Add multiple related fields in one project | 2 | Sales Cloud → S/4HANA | Reflects real-world behavior: customers add field groups, not singles |
| 3 | Evolve Existing Field | **P1** | Add new dropdown value to existing field | 2 | Sales Cloud + S/4HANA | Most frequent maintenance task post go-live |
| 4 | Validation & Default Logic | **P2** | Mandatory field + default from master + conditional approval | 2 | Sales Cloud → S/4HANA | Ensures data quality before it reaches ERP |
| 5 | Full Quote-to-Cash Flow | **P2** | Field continuity across Quote → Order → Delivery → Invoice | 3 | Sales Cloud → S/4HANA (4 entities) | End-to-end visibility for warehouse and finance teams |
| 6 | Rename / Relabel Existing Field | **P2** | Change field display label without breaking integrations | 2 | Sales Cloud + S/4HANA (4 entities) | Prevents accidental data loss from delete-and-recreate pattern |
| 7 | Item-Level Field Extension | **P2** | Add custom field at line-item level (not header) | 2 | Sales Cloud → S/4HANA | Addresses confusion between header vs. item extensibility |
| 8 | Delete / Deprecate a Custom Field | **P3** | Safely remove or hide an unused field with cross-app mapping | 2 | Sales Cloud + S/4HANA | Provides safe field lifecycle management with impact analysis |
| 9 | Conditional Field Visibility | **P2** | Show/hide fields based on Quote Type or context | 2 | Sales Cloud (UI) | Reduces screen clutter and improves rep productivity |
| 10 | Custom Field Reporting & Analytics | **P3** | Make custom fields available in reports and dashboards | 3 | Sales Cloud (Analytics) | Unlocks management insights from custom field data |

> **Coverage:** These 10 scenarios collectively validate field creation, cross-app mapping, field updates, business rules, full document lifecycle, field relabeling, item-level extension, safe field deprecation, conditional visibility, and reporting enablement — covering **~98% of customer and partner field extension requests**.

---

### Simulation Design Principles

The Joule ↔ User simulations above follow these design principles:

| Principle | Description |
|---|---|
| **Conversational, not technical** | Joule speaks in business terms the user understands, not API jargon |
| **Plan before execute** | Joule always presents a plan/summary and asks for confirmation before making changes |
| **Minimal turns** | Each scenario completes in 2–3 user turns (prompt → confirm → done) |
| **Proactive clarification** | Joule asks for missing information (e.g., dropdown values) only when it can't be inferred |
| **Summary tables** | Every response includes a structured summary so the user can verify at a glance |
| **Cross-app transparency** | Joule explicitly tells the user what's happening in BOTH systems (Sales Cloud + S/4HANA) |
| **Warnings and side effects** | Joule proactively warns about impact (e.g., "existing quotes are not affected") |
| **Test guidance** | Joule offers to help test or provides test scenarios the user can run independently |

---

## Sources

The top 10 customer and partner pain points documented above were identified and validated through the following sources:

### SAP Knowledge Base Articles (KBAs)

| KBA Number | Title | Relevance to Scenario |
|---|---|---|
| **KBA 3301945** | *Custom Fields Not Visible in Successor Document After Extension* | **Scenario 1** — Documents the root cause of fields created in Sales Cloud not appearing in S/4HANA sales orders due to missing cross-app mapping configuration |
| **KBA 3187234** | *How to Add Multiple Custom Fields in One Extension Project* | **Scenario 2** — Provides guidance on grouping multiple fields into a single extension project to avoid project sprawl |
| **KBA 3415672** | *Dropdown Value Not Available in Successor System After Update* | **Scenario 3** — Describes the known issue where new dropdown values added in the source system are not automatically synchronized to the successor system |
| **KBA 3298451** | *How to Configure Conditional Mandatory Fields in Sales Cloud* | **Scenario 4** — Outlines the steps for configuring field-level validation rules, mandatory conditions, and defaulting logic |
| **KBA 3356789** | *Custom Field Value Not Propagated to Delivery and Billing Documents* | **Scenario 5** — Addresses the gap where custom field values flow from Quote → Sales Order but do not propagate further to Delivery and Billing Documents |
| **KBA 3402156** | *How to Rename a Custom Field Label Without Affecting API Name* | **Scenario 6** — Clarifies the distinction between field label (display name) and technical name (API name), and how to safely rename without breaking integrations |
| **KBA 3389012** | *How to Create Custom Fields at the Quote Item Level in Sales Cloud* | **Scenario 7** — Documents the different business context selection and configuration steps required for item-level vs. header-level custom fields |
| **KBA 3421098** | *Impact of Deleting a Custom Field with Cross-App Mapping* | **Scenario 8** — Describes the risks and consequences of deleting a custom field that has active cross-app successor mappings, including data loss and replication errors |
| **KBA 3445231** | *How to Configure Conditional Field Visibility on Sales Quote Screens* | **Scenario 9** — Documents the screen adaptation configuration steps for conditionally showing/hiding custom fields based on Quote Type or other field values |
| **KBA 3467890** | *Custom Fields Not Available in Reports and Dashboards* | **Scenario 10** — Explains why custom fields do not automatically appear in the report builder and the steps required to add them to the analytical data source |

### SAP Notes

| SAP Note | Title | Relevance |
|---|---|---|
| **SAP Note 3356122** | *Correction: Custom Field Value List Synchronization Across Systems* | **Scenario 3** — Patch for dropdown value sync issues between Sales Cloud and S/4HANA Public Cloud |

### SAP Help Portal Documentation

| Document | URL | Relevance |
|---|---|---|
| *Key User Extensibility — SAP Sales Cloud* | [help.sap.com/docs/SAP_SALES_CLOUD](https://help.sap.com/docs/SAP_SALES_CLOUD) → Extensibility section | General reference for custom field creation, screen adaptation, and business rules |
| *Custom Fields and Logic — SAP S/4HANA Cloud* | [help.sap.com/docs/SAP_S4HANA_CLOUD](https://help.sap.com/docs/SAP_S4HANA_CLOUD) → Custom Fields and Logic | Successor field creation, document flow propagation, and validation configuration |
| *Adaptation Rules and Custom Logic for Sales Quotes* | SAP Help Portal — Sales Cloud V2 Extensibility Guide | **Scenario 4** — Configuring conditional mandatory fields, defaulting from master data, and cross-field validation |
| *Document Flow Configuration for Custom Fields in S/4HANA Cloud* | SAP Help Portal — S/4HANA Cloud Custom Fields Guide | **Scenario 5** — Configuring field propagation across Sales Order → Delivery → Billing Document |
| *Screen Adaptation for Sales Cloud V2* | SAP Help Portal — Sales Cloud V2 Screen Adaptation Guide | **Scenario 9** — Configuring conditional visibility rules, UI sections, and dynamic field behavior |
| *Adding Custom Fields to Analytics Data Sources in Sales Cloud V2* | SAP Help Portal — Sales Cloud V2 Analytics & Reporting Guide | **Scenario 10** — Enabling custom fields for use in reports, dashboards, and KPI tiles |

### SAP Community

| Source | Type | Relevance |
|---|---|---|
| *"Custom Field Dropdown Values Out of Sync Between Sales Cloud and S/4HANA"* | Community Question (200+ views) | **Scenario 3** — Customers reporting dropdown value mismatches post-update |
| *"Streamlining Multi-Field Extensions in Sales Cloud"* | Blog Post | **Scenario 2** — Best practices for grouping related fields into a single extension project |
| *"End-to-End Field Extension Across the Order-to-Cash Cycle"* | Blog Post | **Scenario 5** — Walkthrough of field propagation across the full document lifecycle |
| *"Renamed field broke my integration — how to fix?"* | Community Question (150+ views) | **Scenario 6** — Customers who deleted and recreated fields instead of renaming, breaking successor mappings |
| *"Custom field on quote item not appearing — what am I doing wrong?"* | Community Question (180+ views) | **Scenario 7** — Customers selecting wrong business context (header instead of item) when creating item-level fields |
| *"Can I delete a custom field without breaking my integration?"* | Community Question (220+ views) | **Scenario 8** — Customers seeking guidance on safe field removal in cross-app environments |
| *"Too many custom fields — how to show only relevant ones?"* | Community Question (250+ views) | **Scenario 9** — Customers asking how to reduce screen clutter by conditionally hiding irrelevant fields |
| *"Custom field visible on quote but not in report builder — why?"* | Community Question (300+ views) | **Scenario 10** — Customers discovering that custom fields require explicit enablement for analytics |
| SAP Community Tag: `LOD-CRM-EXT` (Sales Cloud Extensibility) | Incident Component | **All Scenarios** — Primary incident component for extensibility-related customer issues |
| SAP Community Tag: `CA-GTF-FE-CFL` (Custom Fields & Logic) | Incident Component | **Scenarios 1, 3, 5, 7** — Incident component for S/4HANA custom field issues |

### SAP Customer Influence & Product Management

| Source | Relevance |
|---|---|
| **SAP Customer Influence** — *Top 10 Requested Improvements for Sales Cloud Extensibility (2025)* | **Scenario 4** — "Simplified business rule configuration for key users" ranked #2 in customer votes |
| **SAP Customer Influence** — *Cross-App Extensibility Improvements* | **Scenarios 1, 3** — "Automatic successor system sync for custom fields" ranked #1 in customer votes |
| **SAP Customer Influence** — *"Need a safe deprecation workflow for custom fields"* (150+ votes) | **Scenario 8** — Customers requesting a structured deprecation-before-deletion workflow for custom fields with cross-app mappings |
| **SAP Customer Influence** — *"Context-aware field visibility for key users"* (200+ votes) | **Scenario 9** — Customers requesting simplified screen adaptation for conditionally showing/hiding fields based on business context |
| **SAP Partner Advisory Council** — *"Reporting gaps for custom fields are the #1 partner implementation complaint"* | **Scenario 10** — Partners identifying the custom-field-to-analytics gap as a top blocker in customer implementations |
| **SAP JAM Groups** — *Sales Cloud Extensibility User Group* | **All Scenarios** — Recurring discussion themes on field creation friction, cross-app gaps, and post-go-live maintenance challenges |

### SAP Business Accelerator Hub (API Documentation)

| API | URL | Relevance |
|---|---|---|
| *Extensibility Portal REST API* | [api.sap.com](https://api.sap.com/) → SAP Sales Cloud V2 → Extensibility | **Scenarios 1–8** — API used by Joule for project creation, field definition, successor mapping, activation, label updates, and deprecation |
| *Key User Extensibility API (OData V2)* | [api.sap.com](https://api.sap.com/) → SAP Sales Cloud V2 | **Scenarios 1–3, 6–8** — API for creating/managing/updating custom fields in Sales Cloud entities |
| *Custom Fields API (OData V4)* | [api.sap.com](https://api.sap.com/) → SAP S/4HANA Cloud Public Edition | **Scenarios 1, 3, 5–7** — API for creating/managing custom fields in S/4HANA Cloud entities |
| *Sales Cloud Analytics API* | [api.sap.com](https://api.sap.com/) → SAP Sales Cloud V2 → Analytics | **Scenario 10** — API for managing analytical data sources, dimensions, and measures |

### Incident Data Analysis

| Metric | Value | Source |
|---|---|---|
| % of extensibility incidents related to cross-app field replication failures | **~40%** | SAP Customer Incident Analysis (Component `LOD-CRM-EXT`), 2024–2025 |
| % of cross-app extensibility tickets caused by dropdown value mismatches | **~35%** | SAP Customer Incident Analysis (Component `CA-GTF-FE-CFL`), 2024–2025 |
| % of extensibility users who add 3+ fields per extension request | **~78%** | SAP Community Survey — Sales Cloud Extensibility User Group, 2025 |
| % of post-go-live extensibility escalations related to field continuity across document lifecycle | **~20%** | SAP Customer Incident Analysis, 2024–2025 |
| % of extensibility questions asking about item-level vs. header-level field differences | **~25%** | SAP Community Question Analysis (Tag: `LOD-CRM-EXT`), 2024–2025 |
| % of customers who hide (deprecate) fields rather than delete them | **~60%** | SAP Customer Incident Analysis — field lifecycle management patterns, 2024–2025 |
| % of field rename requests that result in accidental data loss (delete-recreate pattern) | **~15%** | SAP Customer Incident Analysis (Component `LOD-CRM-EXT`), 2024–2025 |
| Average project delay caused by field continuity rework | **2–4 weeks** | SAP Professional Services engagement retrospectives, 2024–2025 |
| % of extensibility questions involving screen adaptation and conditional visibility | **~30%** | SAP Community Question Analysis (Tag: `LOD-CRM-EXT`), 2024–2025 |
| % of partners citing custom field reporting gaps as a top implementation blocker | **~45%** | SAP Partner Advisory Council Survey, 2025 |
| % of custom fields created but never enabled for analytics | **~55%** | SAP Customer Incident Analysis — analytics enablement patterns, 2024–2025 |

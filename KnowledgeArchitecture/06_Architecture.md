# 06 — Architecture

Every architectural idea, pattern, and design decision from the conversation, preserved in full detail.

---

## Architecture 1: SAP Business AI Platform — Three-Layer Model

The SAP Business AI Platform is organized in a three-layer model that consolidates SAP BTP, SAP Business Data Cloud, and SAP Business AI:

```
┌─────────────────────────────────────────────────────────────┐
│                  GOVERNANCE LAYER                           │
│                    AI Agent Hub                             │
├─────────────────────────────────────────────────────────────┤
│                   BUILD LAYER                               │
│                 Joule Studio 2.0                            │
├─────────────────────────────────────────────────────────────┤
│                  CONTEXT LAYER                              │
│   SAP Business Data Cloud + SAP Knowledge Graph +           │
│              SAP Domain Models                              │
└─────────────────────────────────────────────────────────────┘
                         │
                    SAP BTP (Substrate)
        Cloud Identity Services, Cloud Foundry Runtime,
        Destination Service, SAP Build Work Zone,
        SAP AI Core / Generative AI Hub
```

**Key Point:** SAP BTP is described as the "substrate" — none of the AI capabilities function without it. The Knowledge Graph runs on SAP HANA Cloud (a BTP service). The AI Foundation (AI Core + Generative AI Hub) runs on BTP.

---

## Architecture 2: SAP Knowledge Graph — Three Sub-Graph Model

The SAP Knowledge Graph is NOT monolithic. It is composed of three distinct sub-graphs, each serving a different operational stage of every agent execution:

```
┌─────────────────────────────────────────────────────────────────────┐
│              SAP KNOWLEDGE GRAPH (Business AI Layer)                │
├───────────────────┬──────────────────────┬──────────────────────────┤
│  KG FOR GROUNDING │  KG FOR PLANNING     │  KG FOR EXECUTION        │
│                   │                      │                          │
│  • ORD            │  • Scenario          │  • OpenAPI               │
│    (Open Resource │    Dependencies      │    Specifications        │
│    Discovery)     │                      │                          │
│  • CSN            │  • Business Process  │  • OData Metadata        │
│    (Core Schema   │    Metadata          │    (EDMX)                │
│    Notation)      │                      │                          │
│  • Data Products  │  • Agent Definitions │  • ODM                   │
│                   │                      │    (Open Domain Model)   │
├───────────────────┼──────────────────────┼──────────────────────────┤
│  STAGE 1          │  STAGE 2             │  STAGE 3                 │
│  Before agent     │  While agent         │  As agent                │
│  acts:            │  plans:              │  executes:               │
│  "Which entities  │  "In what order      │  "Which exact API        │
│   and APIs are    │   and through what   │   call, parameters,      │
│   relevant?"      │   interfaces?"       │   and constraints?"      │
└───────────────────┴──────────────────────┴──────────────────────────┘
                              │
                    SAP HANA Cloud Knowledge Graph Engine
                    (Native RDF Triple Store — GA Q1 2025)
                    SPARQL execution, OWL/RDFS inferencing,
                    SHACL validation, SQL/SPARQL interoperability
```

---

## Architecture 3: Joule Agent Full Execution Stack

The complete stack from user input to S/4HANA data and back:

```
┌─────────────────────────────────────────────────────────────┐
│              USER (Natural Language Input)                  │
│    "What is the sales revenue for Sales Org 1010 in Q2?"   │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                    SAP JOULE                                 │
│  • Intent Recognition                                       │
│  • Cross-solution context awareness                         │
│  • Conversation memory across interactions                  │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│        SAP KNOWLEDGE GRAPH — GROUNDING STAGE                │
│  • Disambiguates "Sales Org 1010" → SalesOrganization field │
│  • Identifies relevant business objects: BillingDocument    │
│  • Identifies relevant CDS views: I_BillingDocumentItem     │
│  • Identifies relevant API: API_BILLING_DOCUMENT_SRV        │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│        SAP KNOWLEDGE GRAPH — PLANNING STAGE                 │
│  • Process dependencies: BillingDocument ← SalesOrder       │
│  • Tool metadata: which OData service specs to use          │
│  • Step sequence: fetch → aggregate → format → respond      │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│           DIALOG MANAGER / SCENARIO CATALOG                  │
│  • Similarity search against Skill descriptions             │
│  • Routes to: "Sales Revenue Skill" (matched by description)│
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                   JOULE SKILL                               │
│  • Deterministic execution: GET A_BillingDocumentItem       │
│  • Input validation: SalesOrg, DistChannel, Division, Year  │
│  • Calls bound Action Project                               │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                  ACTION PROJECT                             │
│  • Maps inputs to OData $filter parameters                  │
│  • Points to: BTP Destination "S4HANA_BillingAPI"           │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                  BTP DESTINATION                            │
│  • URL: API Management Proxy URL                            │
│  • Auth: OAuth2ClientCredentials                            │
│  • Properties: sap.applicationdevelopment.actions.enabled   │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│          SAP INTEGRATION SUITE — API MANAGEMENT              │
│  • Security policies (OAuth verification)                   │
│  • Rate limiting / surge protection                         │
│  • Routes to backend S/4HANA system                         │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│            S/4HANA OData API (Live Data)                    │
│  GET /sap/opu/odata/sap/API_BILLING_DOCUMENT_SRV/           │
│  A_BillingDocumentItem                                      │
│  ?$filter=SalesOrganization eq '1010'                       │
│  and DistributionChannel eq '10'                            │
│  and Division eq '00'                                       │
│  and FiscalYear eq '2026'                                   │
│  and FiscalQuarter eq '2'                                   │
│  &$select=NetAmount,TransactionCurrency                     │
│  &$apply=aggregate(NetAmount with sum as TotalRevenue)      │
└─────────────────────────┬───────────────────────────────────┘
                          │ Response: {TotalRevenue: 4250000, Currency: "EUR"}
                          │
┌─────────────────────────▼───────────────────────────────────┐
│          KG FOR EXECUTION — GOVERNS RESPONSE                │
│  • Ensures action respected business object relationships   │
│  • Validates downstream consequence awareness               │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│              LLM GENERATES FINAL ANSWER                     │
│  "Total sales revenue for Sales Area 1010/10/00             │
│   in Q2 2026 is EUR 4,250,000"                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Architecture 4: GraphRAG Pipeline for SAP

The runtime pipeline that enables natural language access to structured KG data:

```
User NL Query
    │
    ▼
text2SPARQL Component (uses LLM)
    │  Converts NL to SPARQL
    ▼
SPARQL Query Engine (SAP HANA Cloud KG Engine)
    │  Executes against RDF triple store
    ▼
SPARQL Results:
    {apiEndpoint: "API_BILLING_DOCUMENT_SRV",
     entitySet: "A_BillingDocumentItem",
     filterFields: ["SalesOrganization", "NetAmount"],
     ...}
    │
    ▼
Results passed as GROUNDING CONTEXT to LLM
    │
    ▼
LLM generates accurate OData query or natural language response
    │
    ▼  (if data retrieval needed)
OData API Call to S/4HANA → Live Transactional Data
    │
    ▼
Final Natural Language Answer to User
```

**Key Principle:** The LLM does NOT guess which API to call. It is TOLD by the KG via SPARQL results. This is what significantly reduces hallucination.

---

## Architecture 5: SPARQL + SQL Division of Work

For complex analytical questions, the KG and relational database divide responsibility:

```
Complex Business Question:
"What is the revenue generated by work center Z_ASM3?"

Step 1 — SPARQL (Structural Reasoning):
    Traverses graph edges to find structural relationships
    SELECT ?product WHERE {
      bdc:WorkCenter_Z_ASM3 bdc:producesProduct ?product .
    }
    → Returns: [MZ-FG-C900, MZ-FG-C950, MZ-FG-C990]

Step 2 — SQL (Quantitative Aggregation):
    Uses SPARQL-identified entity IDs as SQL input
    SELECT "SoldToParty", SUM("TotalNetAmount") AS revenue
    FROM BDC_DP.SALES_ORDER_ITEM
    WHERE "Material" IN ('MZ-FG-C900', 'MZ-FG-C950', 'MZ-FG-C990')
    GROUP BY "SoldToParty";
    → Returns: [{SoldToParty: "CUST001", revenue: 4250000}, ...]
```

**Implementation:** SPARQL_TABLE() (SQL function embedding SPARQL) and SQL_TABLE() (SPARQL function embedding SQL) in SAP HANA Cloud Knowledge Graph Engine enable this interoperability.

---

## Architecture 6: Joule Studio Agent Build — Component Hierarchy

The configuration hierarchy when building a custom Joule Agent:

```
JOULE STUDIO (SAP Build)
    │
    ├── Action Project
    │       │
    │       ├── OData V4 Service Definition (from BTP Destination)
    │       ├── Operation: GET/POST/PATCH/DELETE
    │       ├── Input Parameters (field name → OData filter)
    │       ├── Output Parameters (field name → response)
    │       └── Test against live S/4HANA system
    │
    ├── Joule Skill
    │       │
    │       ├── Name (for identification)
    │       ├── Description (CRITICAL — drives routing)
    │       ├── Defined Inputs (parameters with types)
    │       ├── Defined Outputs (response structure)
    │       ├── Bound Action Project (← connects to OData)
    │       ├── OData $filter configuration
    │       └── Response message formatting
    │
    └── Joule Agent
            │
            ├── Goal (clear name and purpose statement)
            ├── Expertise (domain specification)
            ├── Instructions (playbook):
            │       ├── What to do
            │       ├── What NOT to do
            │       ├── How to format responses
            │       └── When to trigger which skill
            ├── LLM Selection (powers reasoning)
            ├── Attached Skills (tool catalog)
            ├── Document Grounding (optional RAG)
            └── Human-in-the-Loop (optional approval gates)
```

---

## Architecture 7: API Management Setup for S/4HANA Cloud Public Edition

The configuration architecture for governing S/4HANA APIs through API Management:

```
SAP BTP Global Account
    │
    └── Subaccount
            │
            ├── SAP Integration Suite (subscription)
            │       │
            │       └── API Management Capability
            │               │
            │               ├── API Portal
            │               │       │
            │               │       ├── API Provider: S4HANA_PUBLIC_CLOUD
            │               │       │       Type: Internet
            │               │       │       Host: {tenant}.s4hana.ondemand.com
            │               │       │       Port: 443, SSL: enabled
            │               │       │       Auth: OAuth2 / Basic
            │               │       │
            │               │       └── API Proxy: BillingDocument_Proxy
            │               │               Target: S/4HANA OData endpoint
            │               │               Policies: Security, Rate Limiting
            │               │               OpenAPI Spec: Published
            │               │
            │               └── API Business Hub Enterprise
            │                       API Products → Applications → API Keys
            │
            └── Connectivity → Destinations
                    │
                    └── S4HANA_BillingAPI (Destination)
                            URL: API Proxy URL
                            Auth: OAuth2ClientCredentials
                            sap.applicationdevelopment.actions.enabled: true
                            sap.processautomation.enabled: true
                            sap.build.usage: odata_gen
                                │
                                └── SAP Build Control Tower
                                        (Registers destination for Joule Studio)
```

---

## Architecture 8: Triple Ingestion Pipeline — Standard vs. Custom Metadata

Two parallel paths — one automated (SAP standard), one manual (customer custom):

```
STANDARD S/4HANA METADATA (SAP's responsibility):
    S/4HANA Data Dictionary (452,000 ABAP tables, 80,000 CDS views)
        │ SAP performs: Data Extraction → Modeling → KG Generation → KG Provision
        │ One-time foundational build, iteratively grown use-case by use-case
        ▼
    SAP HANA Cloud Knowledge Graph Engine
        (Pre-populated triples for all standard metadata)
        │
        ▼
    KG Business AI Layer — ready for Joule to use

CUSTOM METADATA (Customer's responsibility):
    Custom CDS View / Z-table / Custom API
        │
        ▼ Step 1: Extract CSN / EDMX metadata
        ▼ Step 2: Develop ontology (Protégé tool, domain experts)
        ▼ Step 3: RDB-to-RDF mapping (W3C direct mapping rules, R2RML)
        ▼ Step 4: Load triples into HANA Cloud KG Engine
                via Python (hdbcli / hana-ml)
                via Graph Store API: POST /sap/kg/service/rdf-graph-store
                via SPARQL_EXECUTE stored procedure
        ▼ Step 5: (Optional) Run batch inferencing for derived triples
        ▼
    SAP HANA Cloud Knowledge Graph Engine
        (Custom triples added on top of SAP's standard foundation)
```

---

## Architecture 9: Joule SD Agent — Multi-Skill Coverage

The correct architecture for comprehensive SD (Sales and Distribution) coverage:

```
ONE SD AGENT (Joule Studio)
    │
    ├── Instructions: Routes based on question type
    │
    ├── Skill: Sales Order Read/Write
    │       └── Action Project → API_SALES_ORDER_SRV
    │               Entity: A_SalesOrder / A_SalesOrderItem
    │
    ├── Skill: Delivery Status Check
    │       └── Action Project → API_OUTBOUND_DELIVERY_SRV
    │               Entity: relevant delivery entity sets
    │
    ├── Skill: Billing Document Fetch
    │       └── Action Project → API_BILLING_DOCUMENT_SRV
    │               Entity: A_BillingDocumentItem / A_BillingDocument
    │
    ├── Skill: Document Flow
    │       └── Action Project → API_SALESDOCUMENTS_AI_SRV
    │               (Pre-built SAP capability for doc flow)
    │
    └── [Additional skills as needed for specific SD sub-processes]

PRE-BUILT SAP JOULE SD SKILLS (No custom build needed):
    • Fetch Sales Order Information (header + item, doc flow, price conditions)
    • Mass Change of Sales Orders (delivery blocks, billing blocks, pricing date)
    • Change Sales Quotations
    • Display List of Open Sales Documents
    • Renewing Expiring Prices
    [Activated via SAP Notes, e.g., SAP Note 3459573 + business role SAP_BR_INTERNAL_SALES_REP]
```

---

## Architecture 10: Transactional vs. Analytical Path for Joule

Two distinct data access paths depending on question type:

```
TRANSACTIONAL PATH (Operational data — exact figures):
    User NL → Joule → KG (Grounding/Planning) → Skill → Action Project
        → BTP Destination → API Management → S/4HANA OData API
        → Live Transactional Data → Response

    Use cases: "Show me open sales orders for customer X",
               "What is the delivery status of order 487?"
               "Create a purchase order for 100 units"
    
    Works WITHOUT: SAP BDC, SAP Analytics Cloud, SAP Datasphere

ANALYTICAL PATH (Aggregated insights — KPIs, trends, comparisons):
    User NL → Joule Just Ask → SAP Analytics Cloud (Just Ask feature)
        → SAP Datasphere Analytical View
        → Analytical Model (acquired or Datasphere-based)
        → Aggregated analytical results → Response

    Use cases: "What is total revenue by region for Q2 2026?",
               "Show gross margin trend over last 4 quarters",
               "Which product category has the highest growth?"
    
    Requires: SAP Datasphere analytical view + SAC Just Ask indexing
    Works WITHOUT: SAP BDC (standalone BTP formation is sufficient)
    
    NOT Supported: Live HANA/BW connections for Just Ask
    Supported: Acquired SAC models + SAP Datasphere analytical views ONLY
```

---

## Architecture 11: Connection Alternatives — API Management vs. Direct BTP Destination

Decision architecture for choosing the right connectivity approach:

```
Option 1: Direct BTP Destination (Simplest, for PoC)
    Joule Studio → BTP Destination → S/4HANA OData
    No API Management required
    Suitable for: Prototype, single use case, internal PoC

Option 2: SAP Cloud Connector (On-premise S/4HANA)
    Joule Studio → BTP Destination (Proxy: On-Premise)
        → SAP Cloud Connector (secure tunnel)
        → On-premise S/4HANA OData
    No API Management required
    Suitable for: On-premise systems, single use case

Option 3: Node.js Middleware on BTP Cloud Foundry
    Joule → Custom Joule Skill → Node.js App (Cloud Foundry)
        → S/4HANA APIs
    Use for: Complex transformation logic, legacy scenarios

Option 4: SAP Integration Suite API Management (Recommended Production)
    Joule Studio → BTP Destination → API Management Proxy
        → S/4HANA OData
    Full governance: security, rate limiting, analytics, docs, discoverability
    Feeds OpenAPI specs into KG for Execution sub-graph automatically
    Suitable for: Production, multiple agents/APIs, enterprise-wide
```

---

## Architecture 12: SAP Graph API — Business Data Graph Model

The Business Data Graph structure and access patterns:

```
BUSINESS DATA GRAPH (BDG)
    │
    ├── Namespace: sap.graph
    │       Entities: Product, Customer, SalesOrder, BusinessPartner, ...
    │       Relationships: _SoldToParty, _BillToParty, items{}, ...
    │
    ├── Namespace: sap.s4
    │       Entities: A_SalesOrder, A_BillingDocument, ...
    │       Relationships: _SalesOrderItem, _SoldToParty (auto-association), ...
    │
    └── [Custom namespaces for customer extensions]

ACCESS PROTOCOLS:
    OData v4:
        GET /graph/api/{bdg}/{namespace}/{EntitySet}
        ?$filter=SalesOrder eq '1'
        &$expand=_SoldToParty
        &$select=SalesOrder,SoldToParty
        Headers: Authorization: Bearer {token}
        
    GraphQL:
        POST /graph/api/{bdg}/graphql
        Body: { sap_graph { SalesQuote(top:1, filter:{netAmount:{ge:100}}) { 
                  nodes { id netAmount _soldToParty { id name } } } } }

KEY BEHAVIORS:
    • No CSRF token required or returned
    • Underscore prefix (_SoldToParty) = automatic cross-entity association
    • For list associations: wrap in nodes{} block
    • For to-one associations: access fields directly (no nodes wrapper)
    • SAP Graph does NOT store data — accesses live backend systems as middleware
```

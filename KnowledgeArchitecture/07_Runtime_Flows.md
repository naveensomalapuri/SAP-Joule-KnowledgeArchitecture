# 07 — Runtime Flows

Every runtime sequence discussed in the conversation, documented with Mermaid sequence diagrams and step-by-step explanations.

---

## Flow 1: Joule Agent — Full Runtime Execution (Sales Revenue Query)

**Scenario:** User asks "What is the total sales revenue for Sales Org 1010, Distribution Channel 10, Division 00 in Q2 2026?"

```mermaid
sequenceDiagram
    participant U as User
    participant J as SAP Joule
    participant KG_G as KG Grounding
    participant KG_P as KG Planning
    participant DM as Dialog Manager
    participant SK as Joule Skill
    participant AP as Action Project
    participant DEST as BTP Destination
    participant APIM as API Management
    participant S4 as S/4HANA OData
    participant KG_E as KG Execution
    participant LLM as LLM

    U->>J: "What is total sales revenue for Sales Org 1010 in Q2 2026?"
    J->>KG_G: Intent Recognition → Grounding request
    KG_G->>KG_G: Disambiguate "Sales Org 1010" → SalesOrganization field
    KG_G->>KG_G: Identify business object: BillingDocument
    KG_G->>KG_G: Identify CDS view: I_BillingDocumentItem
    KG_G->>KG_G: Identify API: API_BILLING_DOCUMENT_SRV
    KG_G-->>J: Grounding context returned
    J->>KG_P: Planning request
    KG_P->>KG_P: Process dependencies: BillingDoc ← SalesOrder ← SalesArea
    KG_P->>KG_P: Tool metadata: A_BillingDocumentItem entity set specs
    KG_P-->>J: Step sequence + API spec returned
    J->>DM: Route to skill (with KG context)
    DM->>DM: Similarity search against Skill descriptions
    DM-->>SK: Route to "Sales Revenue Skill"
    SK->>AP: Invoke Action Project with parameters
    AP->>DEST: Call BTP Destination "S4HANA_BillingAPI"
    DEST->>APIM: HTTP request to API Management proxy
    APIM->>S4: GET A_BillingDocumentItem?$filter=...&$apply=aggregate(...)
    S4-->>APIM: {TotalRevenue: 4250000, Currency: "EUR"}
    APIM-->>DEST: Response
    DEST-->>AP: Response
    AP-->>SK: Formatted output
    SK->>KG_E: Execution validation (business object relationships)
    KG_E-->>SK: Validated
    SK-->>J: Result: 4,250,000 EUR
    J->>LLM: Generate natural language response
    LLM-->>J: "Total sales revenue for Sales Area 1010/10/00 in Q2 2026 is EUR 4,250,000"
    J-->>U: Display answer
```

**Step-by-step narrative:**
1. User submits natural language query to Joule
2. Joule performs Intent Recognition — extracts what the user is actually trying to achieve
3. KG Grounding stage: disambiguates terminology, identifies relevant business objects, CDS views, and OData APIs
4. KG Planning stage: provides process dependencies and interface specifications so agent knows how to sequence
5. Dialog Manager runs similarity search against registered Skill descriptions to find the matching skill
6. Matched Skill is invoked with extracted parameters
7. Skill calls its bound Action Project which maps parameters to OData $filter
8. Action Project calls BTP Destination which routes through API Management to S/4HANA
9. S/4HANA returns live transactional data
10. KG Execution stage validates the action respected business object relationships
11. LLM generates natural language answer grounded in actual data
12. User receives accurate, grounded answer

---

## Flow 2: GraphRAG Pipeline — text2SPARQL to OData

**Scenario:** Natural language query converted to SPARQL, used to identify the right API, then OData fetches live data.

```mermaid
sequenceDiagram
    participant U as User
    participant LLM as LLM
    participant t2S as text2SPARQL
    participant TS as Triple Store (HANA KG Engine)
    participant CTX as Grounding Context
    participant OD as OData API (S/4HANA)

    U->>LLM: "What is the total sales revenue for Sales Org 1010 in Q2 2026?"
    LLM->>t2S: Convert NL to SPARQL query
    t2S->>t2S: Generate SPARQL:
    Note over t2S: SELECT ?apiEndpoint ?entitySet ?filterFields<br/>WHERE {<br/>  ?service kg:hasEntitySet ?entitySet .<br/>  ?entitySet kg:hasField ?salesOrg .<br/>  ?salesOrg kg:fieldName "SalesOrganization" .<br/>  ?entitySet kg:hasField ?netAmount .<br/>  ?netAmount kg:fieldName "NetAmount" .<br/>  ?service kg:exposedVia ?apiEndpoint .<br/>}
    t2S->>TS: Execute SPARQL against triple store
    TS-->>t2S: Results: API_BILLING_DOCUMENT_SRV → A_BillingDocumentItem → [SalesOrganization, NetAmount, FiscalYear, FiscalQuarter]
    t2S-->>CTX: Structured grounding context
    CTX-->>LLM: "Use A_BillingDocumentItem, filter SalesOrganization eq '1010' and FiscalYear eq '2026' and FiscalQuarter eq '2'"
    LLM->>OD: Invoke OData call with correct parameters
    OD-->>LLM: {TotalRevenue: 4250000, Currency: "EUR"}
    LLM-->>U: "Total sales revenue for Sales Area 1010/10/00 in Q2 2026 is EUR 4,250,000"
```

**Critical insight:** The LLM does NOT guess which API to call or which fields to filter on. It is told precisely by the Knowledge Graph via text2SPARQL results. This is what makes Joule's answers accurate rather than probable.

---

## Flow 3: SPARQL + SQL Division of Work (Complex Analytical Question)

**Scenario:** "What is the revenue generated by work center Z_ASM3?" — requires structural relationship traversal + quantitative aggregation.

```mermaid
sequenceDiagram
    participant U as User
    participant KG as KG (SPARQL Engine)
    participant SQL as SQL Engine (HANA)
    participant LLM as LLM

    U->>KG: "What is the revenue generated by work center Z_ASM3?"
    Note over KG: SPARQL handles structural traversal
    KG->>KG: SELECT ?product WHERE {<br/>  bdc:WorkCenter_Z_ASM3 bdc:producesProduct ?product .<br/>}
    KG-->>SQL: Returns: [MZ-FG-C900, MZ-FG-C950, MZ-FG-C990]
    Note over SQL: SQL handles quantitative aggregation
    SQL->>SQL: SELECT SoldToParty, SUM(TotalNetAmount) AS revenue<br/>FROM BDC_DP.SALES_ORDER_ITEM<br/>WHERE Material IN ('MZ-FG-C900','MZ-FG-C950','MZ-FG-C990')<br/>GROUP BY SoldToParty
    SQL-->>LLM: [{SoldToParty: "CUST001", revenue: 4250000}, ...]
    LLM-->>U: Revenue breakdown by customer for work center Z_ASM3
```

**Why two query types are needed:**
- Vector RAG / SQL alone cannot answer "which finished goods does this work center produce" — it requires structural traversal
- SPARQL alone cannot aggregate revenue figures — that is a numerical operation on relational data
- Only SPARQL + SQL together cover both the structural and quantitative dimensions of the question

---

## Flow 4: Joule Agent — Task Validation and Skill Discovery

**Scenario:** Agent receives a request and validates whether the required skills exist before planning execution.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Joule Agent
    participant KG as Knowledge Graph
    participant SC as Scenario Catalog
    participant SK as Skills Library
    participant JS as Joule Studio (if skill missing)

    U->>A: Submit business request
    A->>A: Reason-to-Act: decompose into sub-tasks
    A->>KG: Grounding: what capabilities are available and relevant?
    KG-->>A: Relevant APIs, business objects, process dependencies
    loop For each required sub-task
        A->>SC: Skill/Agent Discovery: find matching skill by metadata
        SC->>SC: Match against skill name, description, trigger conditions, supported tasks
        alt Skill found
            SC-->>A: Skill identified → proceed to planning
        else Skill not found
            SC-->>A: No match found
            A->>A: Evaluate alternatives:
            Note over A: 1. Use external API/MCP server directly<br/>2. Request user input for clarification<br/>3. Flag gap, suggest building custom skill in Joule Studio
            A->>JS: (if extending) Build custom skill via guided workflow
        end
    end
    A->>A: Plan step sequence using KG Planning sub-graph
    A->>A: Execute steps, calling skills in planned order
    A->>U: Result with full traceability
```

---

## Flow 5: RDB-to-RDF Metadata Ingestion — Custom CDS View

**Scenario:** Customer has a custom CDS view not in SAP's pre-built KG and needs to ingest its metadata as RDF triples.

```mermaid
sequenceDiagram
    participant DEV as Developer
    participant S4 as S/4HANA (ABAP)
    participant META as Metadata Extraction
    participant ONT as Ontology Development
    participant MAP as RDB-to-RDF Mapping
    participant API as Graph Store API
    participant KG as HANA KG Engine
    participant INF as Batch Inferencing

    DEV->>S4: Define custom CDS view with proper annotations
    S4-->>META: Export CSN file (JSON representation of CDS view)
    META->>META: Extract: table names, field names, primary keys, foreign keys, data types
    META->>ONT: Analyze semantic meaning of entities
    ONT->>ONT: Define classes, properties, rules, axioms
    ONT->>ONT: Optional: use Protégé tool for ontology authoring
    ONT-->>MAP: Target ontology defined
    MAP->>MAP: Apply W3C RDB-to-RDF direct mapping rules
    MAP->>MAP: Entity set → class, field → property, FK → relational property
    MAP->>MAP: Primary keys → unique URIs for resource identification
    MAP-->>API: RDF triples in Turtle format ready for ingestion
    API->>KG: POST /sap/kg/service/rdf-graph-store (Turtle format)
    Note over API,KG: Alternative: Python hdbcli/hana-ml interface<br/>Alternative: SPARQL_EXECUTE stored procedure
    KG-->>API: Triples stored
    KG->>INF: Run batch inferencing (optional)
    INF->>INF: Scan graphs for RDFS/OWL ontologies
    INF->>INF: Generate new triples per W3C OWL 2 RL rules
    INF->>KG: Store inferred triples back into graph
    KG-->>DEV: Custom metadata now available for KG-grounded Joule queries
```

---

## Flow 6: API Management Setup — S/4HANA Cloud Public Edition

**Scenario:** Step-by-step provisioning flow for enabling API Management with S/4HANA Cloud.

```mermaid
sequenceDiagram
    participant ADM as BTP Admin
    participant BTP as BTP Cockpit
    participant IS as Integration Suite
    participant AP as API Portal
    participant S4 as S/4HANA Cloud PE
    participant DH as Developer Hub
    participant DS as BTP Destination

    ADM->>BTP: Add Integration Suite entitlement
    BTP->>BTP: Create subscription → wait for "Subscribed" status
    ADM->>BTP: Assign role: Integration_Provisioner
    ADM->>IS: Open Integration Suite home page
    IS->>IS: Add Capabilities → select "Design, Develop and Manage APIs"
    IS->>IS: Enable API Business Hub Enterprise
    IS-->>ADM: Capability active (2-3 minutes)
    ADM->>BTP: Assign roles: APIManagement.SelfService.Administrator, AuthGroup.SelfService.Admin
    ADM->>IS: Settings → APIs → Configure virtual host, account type, email
    IS-->>ADM: API Portal ready
    ADM->>AP: Create API Provider
    AP->>AP: Type: Internet, Host: {tenant}.s4hana.ondemand.com, Port: 443
    AP->>AP: Catalog Service Settings: /sap/opu/odata, Auth: Basic/OAuth2
    AP->>S4: Test Connection → expect 200 OK
    ADM->>AP: Create API Proxy (BillingDocument_Proxy)
    AP->>S4: Import EDMX metadata from API_BILLING_DOCUMENT_SRV
    ADM->>AP: Configure policies (security, rate limiting) → Deploy proxy
    ADM->>DH: Publish API Product → Create Application → Generate API Key
    DH->>DH: OpenAPI spec available → feeds KG for Execution sub-graph
    ADM->>DS: Create BTP Destination pointing to API Proxy URL
    DS->>DS: Add sap.applicationdevelopment.actions.enabled=true, etc.
    ADM->>BTP: Register destination in SAP Build Control Tower
    BTP-->>ADM: API Management + S/4HANA integration complete
```

---

## Flow 7: Joule Agent — Complex Business Reasoning (Cash Collection Scenario)

**Scenario:** CFO asks "What is hindering our cash collection? How do we improve it?" — Joule's multi-step reasoning process.

```mermaid
sequenceDiagram
    participant CFO as CFO (User)
    participant J as Joule
    participant KG as Knowledge Graph
    participant BDC as SAP Business Data Cloud
    participant A1 as Agent: Dispute Classifier
    participant A2 as Agent: Process Analyzer
    participant A3 as Agent: Resolution Executor
    participant H as Human Approver

    CFO->>J: "What is hindering our cash collection? How do we improve it?"
    J->>KG: UNDERSTANDING: Disambiguate terms, identify processes
    KG-->>J: Links "cash collection" → AR processes → invoice disputes → payment terms
    J->>BDC: Fetch: customer invoice data, dispute history, payment status
    BDC-->>J: Real-time AR data: N disputes, M customers, X overdue amount
    J->>A1: Classify invoice disputes by type and root cause
    A1->>KG: KG context: dispute classifications, impacted process dependencies
    A1-->>J: Classified: [pricing disputes 40%, delivery issues 35%, documentation 25%]
    J->>J: DECISION-MAKING: Formulate plan, decide step sequence, select agents
    KG-->>J: KG Planning: evaluate paths, prioritize based on business constraints
    J->>A2: Analyze impacted processes and data for each dispute type
    A2->>BDC: Cross-domain data: finance + supply chain + customer master
    A2-->>J: Root causes identified, resolution recommendations ready
    J->>CFO: REASONING: Present findings for review and approval
    Note over J,CFO: Human-in-the-loop: proposed resolution requires CFO sign-off
    H->>J: Approve resolution plan
    J->>A3: EXECUTION: Activate resolution agents across business functions
    A3->>A3: Execute pricing adjustments, delivery corrections, documentation fixes
    A3-->>J: Resolution executed, process notes captured
    J-->>CFO: Full resolution report with transparent, repeatable process documentation
```

---

## Flow 8: SAP Graph API — OData v4 Request with Cross-Entity Expansion

**Scenario:** Developer uses SAP Graph API to retrieve a Sales Order with its Business Partner details in a single call.

```mermaid
sequenceDiagram
    participant DEV as Developer / CPI Flow
    participant AUTH as OAuth Token Endpoint
    participant GRAPH as SAP Graph API
    participant S4_SO as S/4HANA (SalesOrder API)
    participant S4_BP as S/4HANA (BusinessPartner API)

    DEV->>AUTH: POST /oauth/token (client_credentials grant)
    AUTH-->>DEV: access_token
    DEV->>GRAPH: GET /graph/api/s4hc-orderdetails/sap.s4/A_SalesOrder?$filter=SalesOrder eq '1'&$expand=_SoldToParty&$select=SalesOrder,SoldToParty
    Note over DEV,GRAPH: Headers: Authorization: Bearer {token}<br/>Accept: application/json, Accept-Encoding: gzip
    GRAPH->>S4_SO: Internal call: GET A_SalesOrder?$filter=SalesOrder eq '1'
    S4_SO-->>GRAPH: {SalesOrder: "1", SoldToParty: "10014"}
    GRAPH->>S4_BP: Internal call: GET BusinessPartner('10014') (cross-entity navigation)
    S4_BP-->>GRAPH: {BusinessPartner: "10014", BusinessPartnerFullName: "System Tec", Country: "DE", CityName: "Walldorf"}
    GRAPH->>GRAPH: Compose unified response with expanded _SoldToParty
    GRAPH-->>DEV: {SalesOrder: "1", SoldToParty: "10014", _SoldToParty: {BusinessPartner: "10014", BusinessPartnerFullName: "System Tec", Country: "DE", CityName: "Walldorf"}}
    Note over DEV: Single API call replaced two separate OData calls + content enricher in CPI
```

---

## Flow 9: Joule Skill — Intent-to-Skill Routing Mechanism

**Scenario:** How the Dialog Manager routes a user's natural language request to the correct skill.

```mermaid
sequenceDiagram
    participant U as User
    participant J as Joule
    participant KG as Knowledge Graph
    participant DM as Dialog Manager
    participant SC as Scenario Catalog
    participant SK1 as Sales Order Skill
    participant SK2 as Delivery Status Skill

    U->>J: "What is the delivery status of sales order 487?"
    J->>KG: Grounding: identify relevant business object
    KG-->>J: Business object: OutboundDelivery, related to SalesOrder
    J->>DM: Route intent with KG context
    DM->>SC: Similarity search: "delivery status of sales order 487"
    SC->>SC: Compare against Skill 1: "Retrieves open and blocked sales orders... use when user asks about sales order STATUS"
    SC->>SC: Compare against Skill 2: "Retrieves outbound delivery status and goods issue status for a specific sales order... use when user asks about DELIVERY PROGRESS"
    SC-->>DM: Best match: Delivery Status Skill (SK2) — higher similarity score for "delivery status"
    DM-->>SK2: Invoke with order number 487
    SK2-->>J: Delivery status result
    J-->>U: "Sales order 487 is in transit — goods issue posted on [date], ETA: [date]"
```

**Critical point:** If both skills had descriptions like "Gets sales order data" and "Checks delivery", the Dialog Manager could NOT distinguish between them and would invoke the wrong skill. The description quality IS the routing quality.

---

## Flow 10: Human-in-the-Loop — Write Operation Approval Gate

**Scenario:** Agent proposes a significant business action (releasing a delivery block) and waits for human approval before executing.

```mermaid
sequenceDiagram
    participant U as Sales Manager
    participant A as Joule Agent
    participant KG as Knowledge Graph
    participant SK as SD Skill (Write)
    participant AP as Action Project (PATCH)
    participant S4 as S/4HANA

    U->>A: "Release the delivery block on all open orders for customer CUST001"
    A->>KG: Grounding + Planning: identify scope of change
    KG-->>A: Orders: 12 open orders, delivery block reason: credit limit
    A->>A: Assess impact: high-value write operation affecting 12 orders
    A->>U: HUMAN-IN-THE-LOOP: "I found 12 open orders for CUST001 with delivery block [credit limit]. Total value: EUR 850,000. Do you want me to release all delivery blocks? [Yes/No/Review list first]"
    U->>A: "Yes, proceed"
    A->>SK: Invoke write skill with approval confirmed
    SK->>AP: PATCH A_SalesOrder with DeliveryBlock = '' for each order
    AP->>S4: Execute PATCH requests (12 orders)
    S4-->>AP: 12 orders updated
    AP-->>SK: Success confirmation
    SK-->>A: All 12 delivery blocks released
    A-->>U: "Delivery blocks released for 12 orders. Total value EUR 850,000 is now unblocked for delivery."
    Note over A,U: Full trace log captured for audit purposes
```

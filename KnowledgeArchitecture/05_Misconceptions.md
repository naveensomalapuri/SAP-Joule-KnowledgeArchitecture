# 05 — Misconceptions

Every misconception that either arose in the conversation or is implied by the questions asked — with the correct understanding explained.

---

## MISCONCEPTION 1: The SAP Knowledge Graph is just a triple store database

**Why people think this:**
The term "Knowledge Graph" in academic and developer contexts often refers to a database that stores RDF triples (subject-predicate-object). The conversation also discusses the SAP HANA Cloud Knowledge Graph Engine, which IS a native RDF triple store. The terminology overlaps, causing confusion.

**Why it emerged in conversation:**
The learner directly asked: "is it just a DB which is capable of storing triples which are required for defining knowledge graph or it is a full ERP data converted in to knowledge graph?"

**Correct Understanding:**
There are TWO distinct layers with the same name family:
1. **SAP HANA Cloud Knowledge Graph Engine**: This IS the technical triple store. A native RDF triple store (GA Q1 2025) that stores and queries triples using SPARQL, with SQL/SPARQL interoperability, RDFS/OWL reasoning, and SHACL validation. This is the infrastructure layer.
2. **SAP Knowledge Graph (Business AI layer)**: This is FAR more than a triple store. It is the semantic intelligence layer of the SAP Business AI Platform — the curated, SAP-managed semantic model BUILT ON TOP of the HANA Cloud KG Engine. It encodes 50 years of SAP business process expertise, maps 452,000 ABAP tables, 80,000 CDS views, and 7.3 million data fields — not as raw data, but as a semantic metadata graph.

**The distinction:** The HANA Cloud KG Engine is the "how" (technical infrastructure). The Business AI KG layer is the "what" (SAP-specific semantic content). Knowing about one does not mean you know about the other.

---

## MISCONCEPTION 2: The SAP Knowledge Graph contains full ERP transactional data converted into a knowledge graph

**Why people think this:**
If a "Knowledge Graph" is described as covering 452,000 ABAP tables and 7.3 million data fields, it sounds like all ERP data has been converted into graph format.

**Why it emerged in conversation:**
The learner asked: "or it is a full ERP data converted in to knowledge graph?" — a natural conclusion from hearing the scale numbers.

**Correct Understanding:**
The SAP Knowledge Graph is a **metadata and semantic model** of SAP's business landscape — NOT a store of transactional data.

- It stores: the MEANING, STRUCTURE, and RELATIONSHIPS of SAP's business landscape — what entities exist, how they relate, which APIs expose them, what business processes they belong to
- It does NOT store: actual billing document records, sales order values, revenue figures, inventory counts, or any live transactional data

**Practical implication:** When a Joule Agent answers "Total sales revenue for Sales Area 1010/10/00 in Q2 2026 is EUR 4,250,000" — that number comes from a LIVE OData call to S/4HANA, not from the Knowledge Graph. The KG told the agent WHICH API to call and WHICH fields to filter on. The actual number was retrieved from S/4HANA's relational tables at query time.

**The distinction:** The KG provides the map; S/4HANA provides the territory. The map never contains the live GPS signal of your actual business state.

---

## MISCONCEPTION 3: Triple conversion happens automatically when you publish an API in API Management

**Why people think this:**
When you publish an OData service through API Management, it feels like a complete process. SAP talks about "OpenAPI specs feeding the KG for Execution sub-graph" — which sounds automatic.

**Why it emerged in conversation:**
The learner asked directly: "so when I expose my API via API management, that is when the semantics of this API are converted to tripples and stored in the DB?"

**Correct Understanding:**
Publishing in API Management and triple conversion are TWO SEPARATE STEPS.

**What API Management publishing does:**
- Structures and governs the metadata (EDMX, OpenAPI specification)
- Parses entity sets, navigation properties, field names, associations
- Makes the API discoverable and the endpoint governed
- Does NOT convert metadata to triples

**What triple conversion requires:**
- A separate, explicit ETL-like process
- Ontology development (defining classes, properties, rules)
- RDB-to-RDF mapping (following W3C direct mapping rules)
- Loading triples into the HANA Cloud KG Engine via Python (hdbcli/hana-ml), Graph Store API, or SPARQL_EXECUTE

**Important exception:** For SAP's standard S/4HANA APIs (including API_BILLING_DOCUMENT_SRV, API_SALES_ORDER_SRV, etc.), SAP already pre-built and pre-ingested the triples. Customers do NOT need to perform triple conversion for standard APIs. The triple conversion is only needed for CUSTOM extensions.

---

## MISCONCEPTION 4: SAP Knowledge Graph (Business AI layer) is ONLY available in BTP — nothing else can access it

**Why people think this:**
BTP being the required foundation sounds like the KG is isolated within BTP and cannot reach external systems.

**Correct Understanding:**
While SAP BTP is the non-negotiable infrastructure foundation (all KG capabilities run on BTP), the Knowledge Graph's SEMANTIC REACH extends across SAP and non-SAP systems:

- API and service metadata across all SAP applications
- Business semantics spanning S/4HANA, SuccessFactors, Ariba, Concur
- Data product metadata from non-SAP sources
- Customer-specific extensions from any connected system

BTP is the runtime and hosting foundation. The KG's semantic coverage spans the entire connected landscape — it is not limited to BTP-native applications.

**Additional nuance:** SAP Datasphere has its OWN Knowledge Graph capability (separate from the Business AI KG layer) — as data is onboarded in Datasphere, an ontology is automatically created representing relationships in the data, including inherent business context from SAP application sources. This can be extended via an ontology editor. This is distinct from the HANA Cloud KG Engine and the Business AI KG layer.

---

## MISCONCEPTION 5: A Joule Agent can directly invoke an API once the KG has identified which API is relevant

**Why people think this:**
If the KG knows which API to call, the logical next step seems to be: call it. Why have an extra layer (Skill, Action Project, BTP Destination)?

**Why it emerged in conversation:**
The learner asked: "why agent cannot directly invoke API when KG tells which API is to be called?"

**Correct Understanding:**
The KG is a SEMANTIC ENGINE, not an EXECUTION ENGINE. Four reasons direct invocation is impossible:

1. **The KG has no knowledge of your runtime endpoint**: The KG knows that API_SALES_ORDER_SRV exists and what entity sets it contains. It does NOT know your API Management proxy URL, your authentication method, whether your system is cloud or on-premise, or whether the API is currently healthy.

2. **Agents are tool-based, not API-direct**: Joule Agents operate through "tools" (skills) — not raw API callers. The execution model is tool orchestration.

3. **Skills provide determinism and governance the KG cannot**: Input parameter validation, role-based access controls, data masking, content filtering, and full trace logs are embedded in the Skill + Action Project chain. Direct KG-to-API calls would bypass all of this.

4. **The Action Project is the missing bridge**: Without an Action Project, there is no bridge between the KG's semantic knowledge and a callable, governed endpoint. This is proven by the real-world example where Joule (without a configured Action Project) responded: "I am unable to directly retrieve or display information on open sales orders due to system limitations."

---

## MISCONCEPTION 6: One skill against one API covers all questions related to that domain

**Why people think this:**
"I've connected the Sales Order API. Now Joule can answer all Sales questions." This seems logical — if you have the main API, you should have the data.

**Why it emerged in conversation:**
The learner asked: "if I create a skill for sales order API and create an agent, then it will be able to answer all the questions related to sales order data from the API?"

**Correct Understanding:**
A single skill against API_SALES_ORDER_SRV covers questions WITHIN THAT API'S SCOPE — but SD questions span multiple APIs:

- Delivery status → API_OUTBOUND_DELIVERY_SRV (separate API, separate skill)
- Billing status and invoice amounts → API_BILLING_DOCUMENT_SRV (separate API, separate skill)
- Document flow → API_SALESDOCUMENTS_AI_SRV (separate API, separate skill)

The agent is what ties multiple skills together. The correct architecture is: One SD Agent → multiple skills (one per API/capability). The agent's instructions and skill descriptions tell it which skill to invoke for which type of question.

**Additional nuance:** Some SD capabilities are already pre-built by SAP (Fetch Sales Order Information via API_SALESDOCUMENTS_AI_SRV, Mass Change of Sales Orders, etc.) — custom skill development is not needed for these.

---

## MISCONCEPTION 7: If all NLP queries are within the scope of standard APIs, there is no need to build Joule Skills

**Why people think this:**
The KG knows all standard API metadata. Standard APIs are already exposed. Therefore, Joule should be able to answer any SD question that is within standard API scope — without needing custom skills.

**Why it emerged in conversation:**
The learner asked: "if all my NPL queries are within scope of standard API's and CDS views in SD, then what is the need for building joule skills?"

**Correct Understanding:**
The KG provides SEMANTIC GROUNDING — it knows what SD entities are and how they relate. But Joule Skills provide DETERMINISTIC EXECUTION — the actual governed call to the specific API endpoint with validated parameters.

Real-world proof: A user asked Joule (out of the box, without a custom skill): "Show all blocked sales orders for customer X and remove the delivery block for order 487." Joule responded: "I am unable to directly retrieve or display information on open sales orders due to system limitations. However, I can guide you on how to use the 'Sales Order - Query' to access this information manually."

The developer then built a custom Joule Skill in Joule Studio that called the OData API — and it worked.

**What out-of-the-box Joule covers WITHOUT skills:**
- Informational: "How do I create a sales order?" → Joule retrieves SAP Help documentation
- Navigational: "Navigate me to VA01" → Joule navigates directly

**What requires a custom skill even for standard SD APIs:**
- Operational data retrieval: "Show me open sales orders for customer X"
- Transactional execution: "Remove the delivery block on order 487"
- Analytical + transactional combined: "Show SD orders with rejection reason X and propose resolution"
- Workflow execution: "Initiate credit memo approval workflow"

---

## MISCONCEPTION 8: SAP Graph API and SAP Knowledge Graph are the same technology

**Why people think this:**
Both involve "graph" in their names. Both are part of SAP's AI/data platform. Both are accessed via BTP. The naming overlap is genuinely confusing.

**Correct Understanding:**
These are fundamentally different technologies serving different purposes:

| | SAP Graph API | SAP Knowledge Graph |
|---|---|---|
| Purpose | Unified API for developers to access business data | Semantic grounding engine for AI agents |
| Target User | Application developers | AI agents, Joule, AI services |
| Data Storage | Does NOT store data — acts as middleware | Stores semantic metadata as RDF triples |
| What it answers | "Give me the data" | "What does this data mean?" |
| Protocol | OData v4 / GraphQL | SPARQL / text2SPARQL |
| Scale | 4,500+ entities, 4,000+ connections | 452,000 ABAP tables, 80,000 CDS views |

In the Joule Agent execution chain: KG resolves WHAT to ask → Graph API provides the governed channel to actually ask it.

---

## MISCONCEPTION 9: Joule Skills do not consume AI units — therefore agents do not either

**Why people think this:**
Skills are described as rule-based and deterministic. This might suggest that the entire Joule ecosystem (including agents) runs without AI model consumption.

**Correct Understanding:**
The conversation explicitly clarifies this distinction in the Skills vs. Agents table:

- **Joule Skills**: AI Usage = "No additional AI units consumed"
- **Joule Agents**: AI Usage = "Consumes AI units (uses LLMs)"

Skills are deterministic and do not invoke LLMs. Agents use LLMs for their planning and reasoning capabilities, and this consumption is tracked and billed. This is a critical consideration for licensing, cost modeling, and use case selection.

---

## MISCONCEPTION 10: Custom CDS views can freely be used as external APIs to feed AI or non-SAP systems

**Why people think this:**
CDS views are powerful, flexible, and can be exposed as OData services. Why not use them directly as data sources for any system?

**Correct Understanding:**
SAP API Policy v4/2026 explicitly restricts this:

- Custom CDS views: permitted for Fiori apps, embedded analytics, and internal modelling
- Using custom CDS views as external APIs to send data to non-SAP systems: NOT PERMITTED
- ODP-RFC (previously used by third-party ETL tools): now designated for SAP-to-SAP communication only

The reason: performance protection of the Digital Core (complex queries on CDS views can overwhelm S/4HANA resources) and SAP's protection of its semantic IP embedded in the data model.

The governed alternative: publish APIs on the SAP Business Accelerator Hub → expose via SAP Integration Suite → consume through SAP Graph or SAP Business Data Cloud.

# 03 — Relationships

Every relationship between concepts, explained in detail.

---

## Primary Architecture Chain

```
User (Natural Language Input)
    ↓
SAP Joule (AI Copilot — User Interface Layer)
    ↓
Intent Recognition
    ↓
SAP Knowledge Graph — Grounding Stage
    (KG for Grounding: ORD, CSN, Data Products)
    → Identifies right data, APIs, business objects
    → Disambiguates terms, links concepts to entities
    ↓
SAP Knowledge Graph — Planning Stage
    (KG for Planning: Scenario Dependencies, Business Process Metadata, Agent Definitions)
    → Provides process dependencies, tool metadata, OData service specifications
    → Agent knows WHAT to do, IN WHAT ORDER, THROUGH WHICH INTERFACES
    ↓
Dialog Manager / Scenario Catalog
    → Similarity search against Skill descriptions
    → Routes intent to the correct Joule Skill
    ↓
Joule Skill (Deterministic Task Definition)
    → Single predefined operation
    → Calls its bound Action Project
    ↓
Action Project (Input/Output Mapping, Parameter Validation)
    → Binds Skill to specific API endpoint
    → Points to registered BTP Destination
    ↓
BTP Destination (Runtime URL, Auth, Connectivity)
    → Holds the actual endpoint URL and credentials
    → Routes to API Management Proxy or direct OData endpoint
    ↓
SAP Integration Suite / API Management Proxy
    (Security policies, rate limiting, mediation)
    ↓
S/4HANA OData API (Live Transactional Data)
    ↓
SAP Knowledge Graph — Execution Stage
    (KG for Execution: OpenAPI Specs, OData Metadata, ODM)
    → Ensures every action respects business object relationships
    → Governs downstream consequences
    ↓
Response flows back: OData → Action Project → Skill → Agent → LLM → User
```

---

## Relationship: Joule → Joule Skills

**Nature:** Joule is the orchestrating AI layer; Skills are the operational units it invokes.

**Explanation:** Joule by itself is a copilot with natural language understanding and navigation capability. Skills transform it into an operational system that can execute specific business tasks. Without skills, Joule can explain, navigate, and guide — but cannot perform. Skills are what Joule "picks up and uses" to fulfill a user's intent.

**Direction:** Joule invokes Skills. Skills do not know about Joule — they are standalone capabilities that can be triggered by Joule or by other agents.

**Key Nuance:** The 1,800+ pre-built skills represent ~80% of common transactions. The remaining 20% — and all organization-specific logic — requires custom skill development in Joule Studio.

---

## Relationship: Joule Agents → Joule Skills

**Nature:** Agents are orchestrators; Skills are tools.

**Explanation:** A Joule Agent holds multiple skills together and decides which to invoke based on what the user asks. An Agent is the reasoning layer that sequences, selects, and coordinates skills. A Skill is a single, deterministic capability. Agents can call other agents, enabling hierarchical multi-step workflows.

**Direction:** Agent → (selects and invokes) → Skill → Action Project → OData API

**Key Nuance:** The agent's reasoning engine (LLM) uses Skill descriptions as its "tool catalog" to determine which skill to invoke. Poor skill descriptions break agent routing even when the KG correctly identified the right API.

---

## Relationship: SAP Knowledge Graph → Joule Agent (Grounding, Planning, Execution)

**Nature:** The KG is the semantic foundation on which every agent action is grounded. This is the most important relationship in the entire architecture.

**Explanation:**
- **Grounding**: Before the agent acts, the KG identifies the relevant data, APIs, and business objects for the user's intent. It prevents the agent from starting with incomplete or mismatched context.
- **Planning**: The KG provides process dependencies and interface specifications so the agent sequences steps correctly.
- **Execution**: The KG ensures every action respects business object relationships and downstream consequences.

**Direction:** KG → (grounds, informs, governs) → Agent. The agent draws on KG at all three stages but does not modify the KG.

**Key Nuance:** The KG is a semantic engine, NOT an execution engine. It resolves semantic intent but cannot make API calls, hold credentials, or validate runtime parameters. The Skill + Action Project + BTP Destination chain provides the execution layer the KG lacks.

---

## Relationship: SAP Knowledge Graph ↔ SAP Business Data Cloud

**Nature:** Complementary layers — semantic intelligence layer (KG) and data layer (BDC).

**Explanation:** "SAP Knowledge Graph serves as the semantic bridge between Joule Agents and SAP Business Data Cloud — it reveals the connections between data and processes, helping Joule Agents find the most relevant data to ground their decisions."
- KG answers: What does this term mean? How are these processes related? Which API should I call?
- BDC answers: What is the actual data? What are the current figures? What happened in the business?
- Neither alone is sufficient for production-grade Joule Agent operation.

**Direction:** Bidirectional dependency. KG provides semantic context to navigate BDC. BDC provides data products that seed and enrich the KG.

**Key Nuance:** BDC data products are specifically designed to support KG development by providing context-rich, factual data. Without BDC, the KG may lack enriched semantic data products that make it most effective. However, the KG CAN operate without BDC — just with reduced capability (no unified cross-domain data, no managed data products, no harmonized third-party data).

---

## Relationship: SAP Knowledge Graph ↔ SAP HANA Cloud Knowledge Graph Engine

**Nature:** Layer relationship — the Business AI layer sits on top of the technical infrastructure layer.

**Explanation:**
- SAP HANA Cloud Knowledge Graph Engine = the underlying native RDF triple store (GA Q1 2025). Provides storage, SPARQL query execution, and OWL/RDFS inferencing infrastructure.
- SAP Knowledge Graph (Business AI layer) = the curated, SAP-managed semantic layer BUILT ON TOP of the HANA Cloud Knowledge Graph Engine. Encodes SAP's 50 years of business process expertise.

**Direction:** Business AI KG layer runs ON the HANA Cloud Knowledge Graph Engine. The engine is the "how"; the Business AI layer is the "what."

**Key Nuance:** These are frequently confused as the same thing. They are distinct: the HANA Cloud Knowledge Graph Engine is a general-purpose RDF store that can be used for any domain; the Business AI KG layer is SAP-specific semantic content ingested into that store.

---

## Relationship: CDS Views → RDF Triples → KG

**Nature:** CDS view metadata is the raw material; RDF triples are the derived output; the KG is the store.

**Explanation:** CSN (Core Schema Notation) files — JSON representations of CDS view definitions — are transformed into knowledge graph triples via RDB-to-RDF mapping. These triples encode: which entity sets exist, what fields they contain, how they relate to business objects, and which OData services expose them.

**Direction:** CDS View (S/4HANA) → CSN extraction → RDB-to-RDF mapping → RDF triples → HANA Cloud KG Engine (triple store) → KG Business AI layer queries

**Key Nuance:** For SAP's standard 80,000 CDS views, SAP already did this. For custom CDS views, customers must perform this process themselves. Triple generation happens at metadata ingestion time, NOT at data query time, and NOT automatically when an API is published in API Management.

---

## Relationship: OData EDMX Metadata → KG for Execution Sub-Graph

**Nature:** OData service metadata is the input; KG for Execution is the output store.

**Explanation:** When an OData service's EDMX metadata is ingested (entity sets, navigation properties, field names, data types, associations), it becomes RDF triples in the KG for Execution sub-graph. This is what allows the agent to know the precise interface definition for calling the API during execution.

**Direction:** OData EDMX → RDB-to-RDF mapping → RDF triples → KG for Execution sub-graph

**Key Nuance:** Publishing an API in API Management makes the EDMX metadata available for ingestion — but does NOT automatically trigger triple conversion. A separate, explicit ingestion step is required (unless the API is a standard SAP API already pre-built by SAP in the KG).

---

## Relationship: API Management → KG for Execution

**Nature:** API Management is the governance layer that makes APIs invocable and their specs available; KG for Execution uses those specs for semantic grounding during agent execution.

**Explanation:** When you publish an OpenAPI specification or OData EDMX to the API Management Developer Hub, you make the API's metadata available as raw material for the KG for Execution sub-graph. Publishing the spec is the prerequisite; triple ingestion is the subsequent step (automatic for SAP standard APIs, manual for custom APIs).

**Direction:** API Management (publishes spec) → KG for Execution ingests spec as triples → Agent references KG for Execution at runtime

**Key Nuance:** For standard SAP APIs, the KG already has the triples pre-built. API Management exposure makes the governed endpoint CALLABLE — the semantics were already there. For custom APIs, both the exposure AND the explicit triple ingestion are required.

---

## Relationship: SAP Graph API ↔ SAP Knowledge Graph

**Nature:** Developer-facing unified data access layer (Graph API) vs. AI-facing semantic engine (Knowledge Graph). Complementary, not competing.

**Explanation:**
- SAP Graph API answers the question: "Give me the data." It consolidates thousands of entities from across SAP systems into one callable endpoint via OData v4 or GraphQL.
- SAP Knowledge Graph answers the question: "What does this data mean and how does it connect?" It encodes semantic relationships for AI reasoning.
- In a Joule Agent: KG resolves WHAT to ask → Graph API provides the governed channel to actually ask it.

**Direction:** In the execution chain: User NL → KG (semantic resolution) → Graph API / OData API (data retrieval) → Agent response

**Key Nuance:** SAP Graph API does NOT store data — it acts as middleware. SAP Knowledge Graph does NOT provide live data access — it provides semantic context. Together they form the "Contextualize & Reason" core of SAP Business AI Platform.

---

## Relationship: Joule Studio → Action Project → BTP Destination → API Management → S/4HANA

**Nature:** The full execution chain from developer configuration to live data access.

**Explanation:** This is the step-by-step chain that makes a natural language query result in live S/4HANA data:
1. Joule Studio creates an Action Project defining the OData operation
2. The Action Project points to a BTP Destination
3. The BTP Destination holds the URL of the API Management proxy
4. API Management proxy routes to S/4HANA OData service
5. S/4HANA returns live transactional data
6. Response flows back through the chain to the user

**Direction:** Strictly left-to-right at configuration time; left-to-right-to-left at runtime (request + response)

**Key Nuance:** Direct BTP Destination to S/4HANA (without API Management) is valid for PoC. API Management is the recommended production path for governance, security, and discoverability.

---

## Relationship: text2SPARQL → SPARQL Query → Triple Store → OData Call

**Nature:** The runtime pipeline that translates natural language into live data retrieval.

**Explanation:** This is the GraphRAG pipeline for SAP:
1. User asks natural language question
2. text2SPARQL (LLM-based component) converts NL to SPARQL
3. SPARQL executes against the HANA Cloud Knowledge Graph Engine triple store
4. Triple store returns: correct API endpoint, entity set, field names, filter parameters
5. These results are passed as grounding context to the LLM
6. LLM generates the OData filter/query or the agent invokes the OData API directly
7. Live transactional data fetched from S/4HANA
8. LLM generates natural language answer

**Direction:** Sequential pipeline — each step depends on the previous

**Key Nuance:** The LLM does NOT guess which API to call. It is TOLD by the KG via SPARQL results. This is the fundamental difference between a standard LLM response and a KG-grounded Joule Agent response.

---

## Relationship: SPARQL + SQL — Division of Work

**Nature:** Structural reasoning vs. quantitative aggregation — complementary query languages for different aspects of the same complex question.

**Explanation:**
- SPARQL handles structural relationships: "Which finished goods does this purchased part go into?" — traverses explicit graph edges (purchased material → BOM item → finished good). Text embeddings cannot represent this structural connection.
- SQL handles quantitative aggregation: once SPARQL identifies the relevant product IDs, SQL aggregates revenue, counts, or numeric conditions against those entities.

**Example from conversation:**
```sparql
-- SPARQL: Identify which products a work center produces
SELECT ?product WHERE {
  bdc:WorkCenter_Z_ASM3 bdc:producesProduct ?product .
}
-- Returns: MZ-FG-C900, MZ-FG-C950, MZ-FG-C990

-- SQL: Aggregate revenue for those products
SELECT "SoldToParty", SUM("TotalNetAmount") AS revenue
FROM BDC_DP.SALES_ORDER_ITEM
WHERE "Material" IN ('MZ-FG-C900', 'MZ-FG-C950', 'MZ-FG-C990')
GROUP BY "SoldToParty";
```

**Key Nuance:** This division of work is one of the most important architectural insights in the conversation. Neither SPARQL alone nor SQL alone can answer the full complex business question. The KG + relational DB combination is what enables enterprise-grade AI reasoning.

---

## Relationship: Joule Skill Description → Dialog Manager → Intent-to-Skill Routing

**Nature:** The quality of the skill description directly determines routing accuracy.

**Explanation:** The Skill description is the semantic anchor that the Dialog Manager's similarity search uses to match a user's natural language intent to the correct skill. If two skills have similar descriptions, the Dialog Manager may invoke the wrong one. If a skill description is too vague, no match is found.

**Example from conversation:**
- Poor description: "Gets sales order data" — Dialog Manager cannot distinguish this from "Checks delivery"
- Good description: "Retrieves open and blocked sales orders from S/4HANA for a given customer, including order status, delivery block reason, and net value — use when the user asks about sales order status or blocked orders"

**Key Nuance:** The KG may correctly identify that API_SALES_ORDER_SRV is relevant — but if the Sales Order Skill has a poor description, the Dialog Manager will not route to it. Both layers (KG + Skill description) must be correct.

---

## Relationship: Joule Editions → Capabilities

**Nature:** Different editions provide different capability levels to different personas.

```
Joule Base
    → Navigation, help docs, simple transactions
    → All business users
    → KG-grounded responses for standard SAP interactions out of the box

Joule Studio
    → Custom agents, skills, workflow automation
    → Developers & citizen developers
    → Low-code/no-code capability building

Joule for Consultants
    → Configuration guidance, SAP best practices, ABAP/CDS code interpretation
    → SAP consultants & functional experts

Joule for Developers
    → Code generation, testing, CDS views, debugging
    → ABAP developers & technical consultants
```

**Key Nuance:** A Joule license does not automatically cover agent build operations. Agent build does not automatically cover governance infrastructure. Each tier requires appropriate entitlement.

---

## Relationship: Human-in-the-Loop → Decision Points in Agent Execution

**Nature:** Human approval gates are placed at strategically significant action points — not at every step.

**Explanation:** For read-only operations (data retrieval, analysis), agents operate autonomously. For write operations or decisions with significant business consequences (approving a delivery block release, creating a credit memo, modifying prices), the agent proposes an action and waits for human approval.

**Key Nuance:** This is not a performance degradation — it is an intentional design. "Agents do the heavy research and reasoning, but humans retain final decision-making control." The agent's value is in the reasoning and preparation; the human's value is in the final judgment and accountability.

---

## Relationship: SAP API Policy v4/2026 → Allowed AI Access Pathways

**Nature:** The policy creates a clear boundary between what AI systems can access directly vs. what must go through SAP-endorsed pathways.

```
Allowed:
    → Published APIs on SAP Business Accelerator Hub
    → SAP Graph API (via governed BTP integration)
    → SAP Business Data Cloud data products
    → Joule / Agent Gateway pathways

NOT Allowed (for AI agent use):
    → Internal OData services not published on API Hub
    → Custom CDS views as external APIs to non-SAP systems
    → ODP-RFC from non-SAP callers (now SAP-to-SAP only)
    → Raw table reads or private endpoints
    → Using SAP APIs to feed AI systems outside SAP-endorsed pathways
```

**Key Nuance:** This is both a technical and a legal/contractual boundary. Violations can result in throttling, suspension, or termination of API access.

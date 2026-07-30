# 09 — Diagram Inventory

Every diagram that should appear in the future book. Listed with title, type, purpose, and content description. Diagrams are NOT drawn here — this is the inventory for the diagram creation phase.

---

## Chapter Group: SAP Joule Fundamentals

### D-01: SAP Joule — Ecosystem Overview
- **Type:** Ecosystem / platform map
- **Purpose:** Show Joule's position within the SAP cloud portfolio
- **Content:** Joule at center, connected to: S/4HANA, SuccessFactors, SAP Analytics Cloud, SAP Ariba, SAP Concur, SAP Build, SAP BTP — with arrows showing "embedded as copilot"
- **Key labels:** "Single click access", "Natural language interface", "Cross-solution awareness", "Role-based security"

### D-02: Joule Skills vs. Joule Agents — Side-by-Side Visual
- **Type:** Comparison diagram with two columns
- **Purpose:** Visually differentiate the two paradigms at a glance
- **Content:** Left column = Skill (single arrow, fixed path, deterministic); Right column = Agent (branching paths, reasoning nodes, dynamic selection)
- **Key labels:** "Rule-based", "Deterministic", "No AI units", "Single-step" (Skills) vs. "LLM-powered", "Autonomous", "Consumes AI units", "Multi-step" (Agents)

### D-03: Joule Editions — Capability Matrix
- **Type:** Matrix / table diagram
- **Purpose:** Show which edition provides which capability to which persona
- **Content:** Four editions (Base, Studio, Consultants, Developers) vs. capabilities (navigation, custom skills, agent building, code generation, configuration guidance)
- **Color coding:** Green = full capability, Yellow = partial, Grey = not applicable

---

## Chapter Group: SAP Knowledge Graph Architecture

### D-04: SAP Business AI Platform — Three-Layer Stack
- **Type:** Layered architecture diagram
- **Purpose:** Show how BTP, BDC, KG, Joule Studio, and AI Agent Hub relate as layers
- **Content:** Three horizontal layers (Governance: AI Agent Hub → Build: Joule Studio 2.0 → Context: BDC + KG + Domain Models) with BTP as the substrate below all
- **Key labels:** Layer names, component names, "Substrate" for BTP

### D-05: SAP Knowledge Graph — Three Sub-Graph Model
- **Type:** Three-panel diagram
- **Purpose:** Show the three sub-graphs and what each contains
- **Content:** Three equal panels — KG for Grounding (ORD, CSN, Data Products) | KG for Planning (Scenario Dependencies, Business Process Metadata, Agent Definitions) | KG for Execution (OpenAPI Specs, OData Metadata/EDMX, ODM)
- **Timeline indicator:** "Stage 1 → Stage 2 → Stage 3" showing the sequence in agent operation
- **Bottom layer:** SAP HANA Cloud Knowledge Graph Engine as shared infrastructure

### D-06: Knowledge Graph — What Becomes a Triple vs. What Does Not
- **Type:** Two-column YES/NO diagram
- **Purpose:** Clear visual clarification of the most common misconception
- **Content:** LEFT (becomes triples): OData EDMX metadata, OpenAPI specs, Ontology definitions, Inferred relationships, CSN metadata | RIGHT (does NOT become triples): Actual billing documents, Revenue figures, Inventory counts, Live transactional data
- **Visual emphasis:** Bold boundary line between the two columns with "Metadata Ingestion Time" vs. "Query Time" labels

### D-07: Knowledge Graph — Semantic Triple Examples
- **Type:** Graph node diagram (entity-relationship style)
- **Purpose:** Show what RDF triples look like for SAP entities
- **Content:** Nodes and arrows showing:
  - abaptable:EKKO → s4:relatedBusinessObject → bo:PurchaseOrder
  - cdsview:I_PurchaseContract → cds:baseTable → abaptable:EKKO
  - entitySet:I_PurchaseContract → kg:exposedVia → odata:API_PURCHASECONTRACT_SRV
  - A_BillingDocumentItem → hasField → NetAmount
  - BillingDocument → belongsTo → SalesOrganization
- **Visual:** Graph nodes as circles, predicates as labeled arrows

### D-08: Follow Your Nose — Entity Discovery Chain
- **Type:** Chained discovery diagram
- **Purpose:** Show how one known entity leads to discovery of linked entities
- **Content:** Business Object "Purchase Contract" → discovers → ABAP Table EKKO → discovers → CDS View I_PurchaseContract → discovers → OData Entity Set I_PurchaseContract → discovers → API_PURCHASECONTRACT_SRV
- **Visual:** Chain of connected nodes, each link labeled with the relationship type

### D-09: KG Pre-Built vs. Customer Build Responsibility
- **Type:** Responsibility matrix / RACI-style diagram
- **Purpose:** Clarify which party builds/maintains which triple categories
- **Content:** Rows = metadata types (Standard ABAP tables, Standard CDS views, Standard OData APIs, Custom CDS views, Custom Z-tables, Custom APIs, Governed API endpoints) | Columns = SAP responsibility / Customer responsibility
- **Color coding:** Blue = SAP, Orange = Customer

---

## Chapter Group: Joule Agent Runtime

### D-10: Joule Agent — Full Execution Stack (End-to-End)
- **Type:** Vertical swimlane / layered flow diagram
- **Purpose:** Show every component involved in a single agent query from NL to data and back
- **Content:** User → Joule → KG Grounding → KG Planning → Dialog Manager → Skill → Action Project → BTP Destination → API Management → S/4HANA OData → KG Execution → LLM → User
- **Visual:** Each component as a labeled box, arrows showing data flow, bidirectional return arrow on right side

### D-11: GraphRAG Pipeline — text2SPARQL to OData
- **Type:** Linear flow diagram
- **Purpose:** Show the specific NL → SPARQL → context → OData → answer pipeline
- **Content:** NL Query → text2SPARQL (LLM) → SPARQL Query → Triple Store → Structured Results → LLM (grounding context) → OData API Call → Live Data → Natural Language Answer
- **Annotation:** "KG component" band over the SPARQL/triple store section, "LLM component" band over text2SPARQL and final answer generation

### D-12: SPARQL + SQL Division of Work
- **Type:** Split pipeline diagram
- **Purpose:** Show how KG handles structural reasoning while SQL handles numeric aggregation
- **Content:** Complex business question → splits → SPARQL path (graph traversal, returns entity IDs) + SQL path (numeric aggregation on returned IDs) → results merge → LLM → final answer
- **Example query:** Work center → products → revenue pipeline

### D-13: Intent-to-Skill Routing — Similarity Search Mechanism
- **Type:** Matching/routing diagram
- **Purpose:** Show how the Dialog Manager matches NL intent to Skill descriptions
- **Content:** User prompt (top), Scenario Catalog in middle (multiple skill description cards), similarity scores shown, best match highlighted, Skill invoked (bottom)
- **Visual:** Emphasize that DESCRIPTION QUALITY drives routing quality — show good vs. poor description examples side-by-side

### D-14: Human-in-the-Loop Decision Gate
- **Type:** Decision flow diagram
- **Purpose:** Show where human approval gates are placed in the agent execution flow
- **Content:** Agent reasons → proposes action → evaluates: read-only? → YES = execute autonomously, NO = present to human → human approves/modifies/rejects → agent executes or stops
- **Annotation:** Examples of read-only vs. write operations

---

## Chapter Group: S/4HANA OData and CDS Integration

### D-15: CDS View → OData Service → API Management → KG Integration Chain
- **Type:** Linear pipeline with annotations
- **Purpose:** Show the full path from CDS view definition to KG-grounded Joule capability
- **Content:** CDS View (S/4HANA) → @OData.publish annotation → OData Service activation → API Provider (API Management) → API Proxy → Developer Hub (OpenAPI published) → KG for Execution (triples ingested) → Joule Agent (grounded queries)
- **Annotation:** Mark where SAP's pre-built work ends and customer work begins

### D-16: API Management Setup — Component Architecture
- **Type:** Component diagram
- **Purpose:** Show the provisioning architecture of API Management within SAP BTP
- **Content:** BTP Subaccount → Integration Suite (subscription) → API Management Capability → API Portal (API Provider, API Proxy, Policies) → Developer Hub (API Products, Applications, API Keys) → BTP Destination → Joule Studio

### D-17: Transactional Path vs. Analytical Path — Decision Tree
- **Type:** Decision tree diagram
- **Purpose:** Guide architects on which path to use based on question type
- **Content:** Question type? → Operational/transactional (exact values, create/update) → OData Path | Analytical/aggregated (KPIs, trends, comparisons) → Datasphere → SAC Just Ask Path
- **Annotations:** What is required for each path, what BDC adds

### D-18: API Management Connection Options — Decision Architecture
- **Type:** Decision matrix diagram
- **Purpose:** Guide architects on which connectivity approach to choose
- **Content:** Four rows (Direct Destination, Cloud Connector, Node.js Middleware, API Management) vs. columns (Scenario, Setup Complexity, Governance, Best For)

---

## Chapter Group: SAP Graph API

### D-19: SAP Graph API — Business Data Graph Concept
- **Type:** Node-edge graph diagram
- **Purpose:** Show the Business Data Graph as a connected set of entities across SAP systems
- **Content:** Nodes: Customer, SalesOrder, Product, BusinessPartner, Invoice, Delivery | Edges: _SoldToParty, items{}, _BillToParty | Sources: S/4HANA, SuccessFactors, SAP Ariba, SAP Sales Cloud
- **Annotation:** "SAP Graph unifies all of this into one endpoint — it does not store the data"

### D-20: SAP Graph API vs. SAP Knowledge Graph — Two Distinct Layers
- **Type:** Two-column comparison architecture diagram
- **Purpose:** Definitively distinguish the two "graph" technologies
- **Content:** User NL → KG (resolves what to ask, semantic) → Graph API / OData (governed data channel, operational) → User answer
- **Labels:** "AI-facing", "Semantic engine", "Meaning" (KG) vs. "Developer-facing", "Unified API", "Data" (Graph API)

### D-21: SAP Graph API — OData v4 vs. GraphQL Query Examples
- **Type:** Code comparison panel
- **Purpose:** Side-by-side syntax comparison for developers
- **Content:** Same business request (SalesQuote with items and soldToParty) shown in OData v4 URL + GraphQL body syntax
- **Annotations:** When to choose OData v4 vs. GraphQL

---

## Chapter Group: Governance and Policy

### D-22: SAP API Policy v4/2026 — Allowed vs. Prohibited Access Patterns
- **Type:** Traffic light / boundary diagram
- **Purpose:** Show what is and is not allowed under the 2026 API policy
- **Content:** Three zones — GREEN (Published APIs via Business Accelerator Hub, SAP Graph, BDC, Joule pathways), YELLOW (Custom extensions with proper BTP governance), RED (Internal OData services, custom CDS as external APIs, ODP-RFC from non-SAP callers, AI systems outside endorsed pathways)

### D-23: SAP's Layered Governed Access Architecture
- **Type:** Layer/staircase diagram
- **Purpose:** Show the four levels of governed data access SAP provides
- **Content:** Level 1: SAP Business Accelerator Hub (4,500+ published APIs) → Level 2: SAP Graph API (unified, semantically connected) → Level 3: SAP BDC + KG (AI-ready, semantically enriched) → Level 4: Custom Graph Entities (key user controlled)
- **Annotation:** "Increasing governance, increasing AI-readiness"

---

## Chapter Group: Build and Configuration

### D-24: Joule Studio — Agent Build Component Hierarchy
- **Type:** Hierarchical tree diagram
- **Purpose:** Show the configuration objects and their relationships in Joule Studio
- **Content:** Joule Studio → [Action Project, Joule Skill, Joule Agent] with nested sub-components for each (as documented in Architecture section)

### D-25: Sales Revenue Agent — End-to-End Build Plan
- **Type:** Build sequence diagram (not runtime sequence)
- **Purpose:** Show the developer's journey from S/4HANA CDS view to deployed Joule Agent
- **Content:** Step 1: Identify CDS View → Step 2: Activate OData Service → Step 3: API Management Setup → Step 4: BTP Destination → Step 5: Action Project → Step 6: Joule Skill → Step 7: Joule Agent → Step 8: Test → Step 9: Deploy
- **Visual:** Numbered steps with swim lanes for developer vs. Joule Studio vs. BTP admin activities

### D-26: Multi-Skill SD Agent Architecture
- **Type:** Agent-skill tree diagram
- **Purpose:** Show how one agent orchestrates multiple skills for SD coverage
- **Content:** One SD Agent at top, branching to 4-5 skills (Sales Order, Delivery Status, Billing Document, Document Flow), each skill pointing to its API

---

## Chapter Group: Knowledge Graph Technical Deep-Dive

### D-27: RDB-to-RDF Mapping Process
- **Type:** Transformation pipeline
- **Purpose:** Show how relational schema becomes RDF triples
- **Content:** Relational table (entity set, fields, primary key, foreign key) → Mapping rules (W3C direct mapping) → RDF triples (class, property, relational property, URI) → Triple store loading options (Python hdbcli, Graph Store API, SPARQL_EXECUTE)

### D-28: Batch Inferencing — Enriching the Knowledge Graph
- **Type:** Before/after diagram
- **Purpose:** Show how OWL/RDFS inferencing enriches the graph with derived triples
- **Content:** Initial explicit triples → OWL/RDFS ontology rules → Inferred triples derived → Enriched KG with both explicit and inferred relationships
- **Example:** BillingDocument explicitly relates to SalesOrganization → Inference derives that BillingDocument implicitly involves SalesArea (SalesOrg + DistChannel + Division)

### D-29: SAP Datasphere Knowledge Graph vs. HANA Cloud KG Engine
- **Type:** Comparison architecture diagram
- **Purpose:** Distinguish SAP Datasphere's own KG capability from the HANA Cloud KG Engine
- **Content:** Two separate boxes: Datasphere KG (auto-created ontology from onboarded data, extendable via ontology editor, inherits SAP application context) vs. HANA Cloud KG Engine (general-purpose RDF triple store, SPARQL engine, OWL/RDFS inferencing, SQL/SPARQL interoperability)

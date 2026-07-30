# 02 — Concept Catalog

Every significant concept from the conversation, extracted and structured for use as a knowledge base.

---

## CONCEPT: SAP Joule

**Definition:** SAP's generative AI copilot, integrated into all major SAP applications. It supports natural language interaction — users ask questions or describe tasks in plain language and Joule responds with intelligent, context-aware answers.

**Purpose:** To act as the primary AI interface across SAP's cloud portfolio, enabling business users to interact with SAP systems using natural language without needing to know transactions, menu paths, or query syntax.

**Importance:** Joule is the front-end layer of SAP's entire Business AI Platform. Every other technical concept in this conversation exists to make Joule work correctly, accurately, and safely.

**Related Concepts:** Joule Skills, Joule Agents, Joule Studio, SAP Knowledge Graph, SAP BTP, SAP Business Data Cloud, SAP Analytics Cloud Just Ask

**Notes from Conversation:**
- Accessible on web and mobile, multi-language, embedded across S/4HANA, SuccessFactors, SAP Analytics Cloud, SAP BTP
- Operates within SAP's security framework — inherits access controls, never uses customer data to train models
- Gets automatically updated when capabilities are added or changed
- Joule conversations are cross-solution aware — when integrated with multiple SAP solutions, it can retrieve data and answer questions from all connected solutions
- Conversations initiated in one product can continue in another; Joule is agnostic to the products involved
- Joule is built on SAP BTP as the central architecture for integrating applications, identity, and cross-solution connectivity

---

## CONCEPT: Joule Skill

**Definition:** A specific, focused capability that represents a single task Joule can complete — deterministic, rule-based, and API-driven. Skills automate predefined tasks efficiently and predictably.

**Purpose:** To provide reliable, repeatable execution of specific business operations without requiring reasoning or LLM inference at execution time. Skills are the "tools" that agents pick up and use.

**Importance:** Skills are the atomic unit of Joule's operational capability. Everything Joule can actually *do* (as opposed to explain or navigate) is anchored in a Skill. Without Skills, Joule is a help assistant; with Skills, Joule becomes an operational copilot.

**Related Concepts:** Joule Agent, Action Project, Joule Studio, BTP Destination, OData API, Scenario Catalog, Dialog Manager

**Notes from Conversation:**
- Joule supports more than 1,800 pre-built skills covering approximately 80% of the most frequently used SAP transactions
- Skills are rule-based and API-driven — they automate predefined, deterministic tasks efficiently and predictably
- A Skill does NOT consume AI units by itself — only Agents consume AI units (uses LLMs)
- Each Skill has: a name, a description (critical for routing), defined inputs, defined outputs, and a bound Action Project
- The description of a Skill is not just documentation — Joule uses it to determine which skill to trigger when a user asks a natural language question
- Poor skill descriptions lead directly to wrong skill invocation or no skill match
- Custom skills can be built using Joule Studio — no deep machine learning background required
- Skills are the "what to call and how to format the response" layer; the KG is the "what is semantically relevant" layer
- A Skill that executes a single S/4HANA OData read or write is a Transactional Skill
- Skills support three types: Transactional (OData CRUD), Analytical (SAC Just Ask queries), Workflow Execution (SAP Build Process Automation)
- Real-world example: Out-of-the-box Joule said "I am unable to retrieve open sales orders" — a developer then built a custom Skill in Joule Studio that could read and update sales orders via OData APIs and it worked

---

## CONCEPT: Joule Agent

**Definition:** An autonomous, reasoning-based AI entity that goes beyond skills to add planning, reasoning, and autonomous execution across multi-step business processes.

**Purpose:** To handle complex, ambiguous business problems that require decomposing a goal into sub-tasks, selecting tools (skills) in the right order, self-correcting on failure, and engaging human approval at key decision points.

**Importance:** Agents represent the shift from AI assistance to AI automation. They are what enables SAP to claim "autonomous enterprise" capabilities.

**Related Concepts:** Joule Skill, SAP Knowledge Graph, SAP Business Data Cloud, Joule Studio, Multi-Agent Orchestration, Human-in-the-Loop, LLM, Planning, Grounding, Execution

**Notes from Conversation:**
- Agents use LLMs, business context, and SAP Knowledge Graph to decide what to do next — including which skills or tools to invoke and in what order
- Agents DO consume AI units (use LLMs) — unlike Skills which do not
- The "Reason-to-Act" paradigm: when a user presents a problem, the agent reasons through the entire issue, formulates a multi-step plan, and breaks it into manageable sub-tasks
- Agents can call other agents — enabling complex multi-step workflows
- Multi-agent orchestration dynamically assembles teams of AI agents across supply chain, finance, HR, and more
- Human-in-the-loop is a key design principle — agents do the heavy reasoning, humans retain final decision-making control
- A Joule Agent holds multiple Skills together and decides when to use which skill based on user input
- Agents can autonomously use tools beyond Joule Skills — including external APIs, databases, MCP servers, and other AI models
- Agents may request user input or seek human approval if they cannot complete a task autonomously
- Agent has a Goal, Expertise domain, and Instructions (playbook defining what to do, what not to do, how to format responses, when to trigger which skill)
- The KG is active across all three stages of every agent operation: Grounding, Planning, Execution

---

## CONCEPT: SAP Knowledge Graph (Business AI Layer)

**Definition:** The semantic intelligence layer of the SAP Business AI Platform. A solution that connects the company's data fabric to AI for accurate, contextual, and grounded responses. Not a raw data store — a semantic metadata graph encoding the meaning, structure, and relationships of SAP's business landscape.

**Purpose:** To enable AI agents to reason accurately without hallucinating — by providing the semantic context (what things mean, how they relate, which APIs to call) that LLMs alone cannot reliably derive.

**Importance:** The KG is what makes the difference between an LLM that guesses and a Joule Agent that reasons from fact. Without the KG, agents hallucinate API names, field names, and business process sequences. With the KG, they navigate SAP's landscape with precision.

**Related Concepts:** SAP HANA Cloud Knowledge Graph Engine, RDF Triples, SPARQL, GraphRAG, text2SPARQL, CDS Views, OData API, SAP Business Data Cloud, Joule Agent, Three KG Sub-Graphs

**Notes from Conversation:**
- Organizes and connects enterprise knowledge using RDF-based subject-predicate-object triples
- Covers: API and service metadata, business semantics, data product metadata, customer-specific extensions
- Based on 452,000 ABAP tables, 80,000 CDS views, and 7.3 million data fields from SAP S/4HANA — but as METADATA and semantic relationships, NOT raw transactional records
- Not the full ERP transactional data converted into a knowledge graph — it is metadata and a semantic model
- SAP pre-built and pre-ingested the triples for all standard S/4HANA metadata — SAP did this, not customers
- Built iteratively and use-case driven — SAP does not "boil the ocean"
- Centrally managed by SAP — customers do not need to build or maintain standard metadata
- Active across three stages of every agent operation: Grounding → Planning → Execution
- "Follow Your Nose" principle: because all entities have global unique identifiers, once one entity is identified, linked entities can be discovered organically
- Encodes 50 years of SAP business process expertise
- KG runs on SAP BTP (specifically on SAP HANA Cloud's Knowledge Graph Engine and AI Foundation services)
- The KG is NOT an execution engine — it cannot make API calls, hold credentials, or validate parameters
- Three distinct sub-graphs: KG for Grounding, KG for Planning, KG for Execution (see separate concept entries)
- Joule Agents are grounded by SAP Knowledge Graph by design — it is built-in, not optional add-on

---

## CONCEPT: KG Sub-Graph — Grounding

**Definition:** One of three sub-graphs composing the SAP Knowledge Graph Business AI layer. Contains: ORD (Open Resource Discovery), CSN (Core Schema Notation — CDS view definitions), and Data Products.

**Purpose:** Identifies the right data, APIs, and business objects relevant to a task BEFORE the agent acts. Connects natural language intent to correct system context.

**Importance:** Without grounding, an agent would start execution with an incomplete or incorrect understanding of which business objects and APIs are relevant. Grounding prevents misrouting and hallucination at the earliest possible stage.

**Related Concepts:** SAP Knowledge Graph, ORD, CSN, Data Products, Intent Recognition, Joule Agent

**Notes from Conversation:**
- Active at the very first stage of every agent operation
- Disambiguates terms, links concepts to entities, prevents agent from working with incomplete or mismatched data
- ORD = Open Resource Discovery (metadata standard for service discovery)
- CSN = Core Schema Notation (JSON representation of CDS view definitions)
- The KG for Grounding is where the agent's semantic understanding of the problem space is established

---

## CONCEPT: KG Sub-Graph — Planning

**Definition:** One of three sub-graphs composing the SAP Knowledge Graph Business AI layer. Contains: Scenario Dependencies, Business Process Metadata, and Agent Definitions.

**Purpose:** Provides process dependencies, tool metadata, and OData service specifications so the agent knows not just WHAT to do, but IN WHAT ORDER and THROUGH WHICH INTERFACES.

**Importance:** Planning is what transforms a simple data lookup into a coordinated multi-step business process. Without planning context, an agent cannot sequence steps intelligently.

**Related Concepts:** SAP Knowledge Graph, Business Process Metadata, Scenario Dependencies, Agent Definitions, Joule Agent

**Notes from Conversation:**
- KG for Planning contains: Scenario Dependencies, Business Process Metadata, Agent Definitions
- Gives the agent a structured map of how business processes relate to one another
- Enables the agent to evaluate multiple paths forward, prioritize based on business constraints, and ensure outcomes align with real enterprise data
- Step sequencing is not random — it is deeply grounded in SAP's business context through the KG for Planning

---

## CONCEPT: KG Sub-Graph — Execution

**Definition:** One of three sub-graphs composing the SAP Knowledge Graph Business AI layer. Contains: OpenAPI Specifications, OData Metadata (EDMX), and the Open Domain Model (ODM).

**Purpose:** Ensures every action taken by the agent respects the relationships between business objects, the rules governing them, and the downstream consequences of any change.

**Importance:** Without execution-level KG grounding, an agent could call the right API with the wrong parameters, or perform an action that violates downstream business process integrity.

**Related Concepts:** SAP Knowledge Graph, OpenAPI Specification, OData EDMX, Open Domain Model (ODM), API Management, BTP Destination, Joule Agent

**Notes from Conversation:**
- KG for Execution sub-graph contains: OpenAPI Specifications, OData Metadata, ODM
- This is why publishing OpenAPI specs via API Management matters — they feed directly into this sub-graph
- Provides precise interface definitions needed to call S/4HANA APIs correctly during agent execution
- Incomplete OpenAPI specs result in incomplete KG coverage — meaning the agent cannot reliably discover or invoke that API

---

## CONCEPT: SAP HANA Cloud Knowledge Graph Engine

**Definition:** The technical infrastructure layer — a native RDF triple store (GA Q1 2025) that stores and queries RDF triples using SPARQL, with SQL/SPARQL interoperability, RDFS/OWL reasoning, and SHACL validation.

**Purpose:** Provides the underlying storage, query, and inference engine on which the SAP Knowledge Graph Business AI layer operates.

**Importance:** Without this engine, the KG Business AI layer has no storage or query infrastructure. The engine is what makes SPARQL queries against SAP's semantic model technically possible.

**Related Concepts:** SAP Knowledge Graph, RDF Triples, SPARQL, SPARQL_EXECUTE, SPARQL_TABLE, SQL_TABLE, RDFS, OWL, SHACL, Graph Store API, Batch Inferencing

**Notes from Conversation:**
- GA since Q1 2025
- Stores and manages subject-predicate-object triples directly
- Provides a SPARQL Query Engine that executes all SPARQL query forms and updates
- Main interface is the SPARQL_EXECUTE stored procedure
- Provides SQL ↔ SPARQL interoperability via SPARQL_TABLE() and SQL_TABLE()
- Supports batch inferencing: scans specified graphs for RDFS or OWL ontologies and generates new triples per W3C OWL 2 RL rules
- SPARQL Graph Store API endpoint: POST /sap/kg/service/sparql and POST /sap/kg/service/rdf-graph-store
- Can be used independently to build intelligent applications, ground LLMs, and improve AI/LLM performance — without requiring BDC
- SPARQL operations require specific engine privileges — standard HDI container users cannot access Knowledge Graph objects without being explicitly granted Knowledge Graph engine privileges
- Runs on SAP HANA Cloud, which is itself a BTP service

---

## CONCEPT: RDF Triple

**Definition:** A subject-predicate-object data structure used to encode semantic knowledge in a graph format. The fundamental unit of knowledge representation in the SAP Knowledge Graph.

**Purpose:** Enables machines to represent and reason about relationships between entities — not just data values, but the meaning of those values and how entities connect.

**Importance:** RDF triples are what make the Knowledge Graph a "graph" rather than a table. They encode relationships as first-class objects, enabling graph traversal and logical inference.

**Related Concepts:** SAP HANA Cloud Knowledge Graph Engine, SPARQL, Knowledge Graph, Ontology, OWL, RDFS, RDB-to-RDF Mapping

**Notes from Conversation:**
- Format: subject → predicate → object (e.g., A_BillingDocumentItem → hasField → NetAmount)
- What becomes triples: OData EDMX metadata (entity sets, fields, relationships), OpenAPI specifications (endpoints, parameters, operations), ontology definitions, inferred relationships, CDS view metadata (CSN files)
- What does NOT become triples: actual transactional data (e.g., NetAmount = 4,250,000 EUR for Q2 2026), live business records, analytical aggregations
- ABAP table EKKO linked to Purchase Order business object: abaptable:EKKO → s4:relatedBusinessObject → bo:PurchaseOrder
- CDS view linked to its base table: cdsview:I_PurchaseContract → cds:baseTable → abaptable:EKKO
- OData service linked to entity set: entitySet:I_PurchaseContract → kg:exposedVia → odata:API_PURCHASECONTRACT_SRV
- Entities in the KG have global and unique identifiers — EKKO is not just a text label but a uniquely identified entity
- Triple generation is triggered at metadata ingestion time, not at data query time
- For SAP's standard S/4HANA metadata: SAP pre-ingested triples during the KG's foundational build — customers do not need to do this for standard objects

---

## CONCEPT: SPARQL

**Definition:** SPARQL Protocol and RDF Query Language — the query language used to query and update RDF graphs stored in the Knowledge Graph triple store.

**Purpose:** Enables precise, structured querying of semantic relationship data — traversing graph edges, filtering by property values, and retrieving connected entities — in ways SQL cannot.

**Importance:** SPARQL is the operational query language of the SAP Knowledge Graph. All runtime KG access by Joule Agents happens through SPARQL (or via text2SPARQL which generates SPARQL from natural language).

**Related Concepts:** SAP HANA Cloud Knowledge Graph Engine, RDF Triple, text2SPARQL, SPARQL_TABLE, SQL_TABLE, GraphRAG, OWL Inferencing

**Notes from Conversation:**
- Main interface: SPARQL_EXECUTE stored procedure
- Two interoperability constructs: SPARQL_TABLE() allows embedding SPARQL SELECT within SQL; SQL_TABLE() allows embedding SQL within SPARQL
- This SQL ↔ SPARQL interoperability is critical: SPARQL identifies which API/entity set/fields to use (from triple store), then SQL or OData fetches actual data from S/4HANA's relational tables
- In a GraphRAG scenario: (1) text2SPARQL converts NL to SPARQL using LLM, (2) SPARQL executes against triple store, (3) results returned as grounding context to LLM, (4) LLM generates accurate response or agent invokes OData API call
- SPARQL privileges control the ability to query and update specific graph objects — must be explicitly granted
- SPARQL queries for structural relationships (e.g., which finished goods does a part go into?); SQL handles quantitative aggregation on the resulting entity IDs
- Unlike SQL which queries flat tables, SPARQL traverses graph edges — purchased material → BOM item → finished good — in a single query

---

## CONCEPT: GraphRAG

**Definition:** A technique that combines Knowledge Graph traversal with Retrieval-Augmented Generation (RAG), merging structured graph-based reasoning with natural language access. Specifically: natural language → vector similarity search → KG entity identification → SPARQL query → structured results → LLM response generation.

**Purpose:** Bridges the gap between natural language interface (which LLMs handle well) and structured relationship reasoning (which knowledge graphs handle well). Neither alone is sufficient.

**Importance:** GraphRAG is the mechanism by which humans can ask natural language questions against a structured, relationship-aware knowledge graph and receive accurate, hallucination-reduced answers.

**Related Concepts:** Knowledge Graph, Vector RAG, text2SPARQL, SPARQL, LLM, SAP Knowledge Graph, SAP HANA Cloud Knowledge Graph Engine

**Notes from Conversation:**
- Knowledge graphs alone: precise, structured, relationship-aware, no hallucinations — BUT natural language access is not possible
- Vector RAG alone: natural language access, flexible retrieval — BUT often overlooks relationships between entities, may produce inconsistent results for the same query
- GraphRAG combines both: NL input → KG traversal → structured, accurate, hallucination-free response
- GraphRAG pipeline: (1) user asks NL question, (2) LLM matches question against vector DB of KG node descriptions, (3) KG query (SPARQL) generated using matched entity identifier, (4) KG returns precise structured relationship data, (5) LLM generates NL response grounded in structured data
- "In a GraphRAG scenario, the generative AI app does not send the question directly to the LLM — instead it sends it to a specific component that converts the natural language query to a SPARQL query using the LLM itself (text2SPARQL)"
- Requires design-time preparation: SPARQL query templates, vector index of KG nodes
- Example: Manager asks "Why is Customer ABC unhappy?" → KG connects: customer → 2 unpaid invoices, customer → 3 service tickets, delivery → delayed last month → AI answers with relationship-aware, fact-grounded explanation

---

## CONCEPT: text2SPARQL

**Definition:** A component (using an LLM) that converts natural language queries into SPARQL queries for execution against the Knowledge Graph triple store.

**Purpose:** Enables natural language access to structured graph data — translating human intent into a formal graph query language without requiring users to know SPARQL syntax.

**Importance:** text2SPARQL is the bridge that makes the Knowledge Graph accessible to natural language queries. Without it, only developers who know SPARQL could query the KG.

**Related Concepts:** SPARQL, GraphRAG, LLM, Knowledge Graph, OData API

**Notes from Conversation:**
- "The Knowledge Graph enables natural language queries on the structured, tabular world of SAP applications by converting natural language to SPARQL queries, executing them against the triple store, and returning structured results as grounding context to the LLM"
- The text2SPARQL component uses the LLM itself to perform the conversion — it is not rule-based
- SPARQL query results (correct API endpoint, entity set, field names, filter parameters) are passed as additional context to the LLM alongside the original user question
- The LLM does not guess which API to call — it is told precisely by the Knowledge Graph via text2SPARQL results
- This is the GraphRAG pattern — significantly reduces hallucination and grounds every action in the actual SAP landscape

---

## CONCEPT: SAP Business Data Cloud (BDC)

**Definition:** SAP's unified data and analytics backbone — a trusted data layer that connects data from multiple SAP applications and third-party systems, eliminating data silos and providing a single source of truth for AI agent reasoning.

**Purpose:** To provide the actual business data that Joule Agents reason over. While the Knowledge Graph provides meaning and relationships (the map), BDC provides the live territory (the actual data).

**Importance:** BDC is what transforms the KG from a semantic model of an abstract landscape into a semantic model of your actual, current business reality. Without BDC, agents have semantic understanding but no access to real-time governed enterprise data.

**Related Concepts:** SAP Knowledge Graph, SAP Datasphere, SAP Analytics Cloud, Data Products, Zero-Copy Data Access, Joule Agent

**Notes from Conversation:**
- Role: Unified data access, semantic layer, real-time data for reasoning, zero-copy data access, single source of truth
- BDC data products are specifically designed to support the development of knowledge graphs by providing context-rich, factual data
- SAP's autonomous enterprise roadmap positions BDC and the Knowledge Graph as jointly required under the "Contextualize & Reason" layer
- SAP Knowledge Graph encoding process expertise INSIDE BDC
- Can you use KG without BDC? Yes, technically, but with significant limitations: no unified real-time data, no cross-domain data access, no managed data products to seed KG, slower adoption
- Without BDC: "like having a highly detailed map with no live GPS signal"
- SAP Datasphere and SAP Analytics Cloud can be in the same standalone SAP BTP formation without requiring SAP Business Data Cloud (for analytics use cases)

---

## CONCEPT: CDS View (Core Data Services View)

**Definition:** A semantic data model layer in SAP S/4HANA — views defined using the CDS (Core Data Services) framework that provide a structured, annotated, business-meaningful representation of underlying ABAP table data.

**Purpose:** To provide a stable, semantically annotated interface to S/4HANA data that can be exposed as OData services, consumed in Fiori apps, used for embedded analytics, and referenced by the SAP Knowledge Graph.

**Importance:** CDS views are the primary semantic data interface through which the SAP Knowledge Graph understands S/4HANA's data model. They are also the primary vehicle for exposing S/4HANA data to Joule Agents.

**Related Concepts:** ABAP Table, OData API, CSN (Core Schema Notation), SAP Knowledge Graph, OData EDMX, ABAP RESTful Application Programming Model (RAP)

**Notes from Conversation:**
- SAP Knowledge Graph encodes metadata for 80,000 CDS views from S/4HANA
- Key S/4HANA Sales CDS views: I_BillingDocumentItem, I_SalesOrder, I_SalesOrderItem, C_SalesOrderItemFS
- CDS views must be annotated correctly (e.g., @OData.publish: true or via ABAP RAP Service Binding) to expose as OData V4 services
- CSN files (Core Schema Notation — essentially JSON representations of CDS view definitions) can be transformed into knowledge graph triples
- CSN files enable machines to understand how to construct SQL/SPARQL queries for accessing S/4HANA data
- Meaningful field labels and descriptions on CDS views become part of the semantic metadata the KG uses for disambiguation
- Custom CDS views NOT in SAP's pre-built KG — require explicit metadata extraction → RDF mapping → triple ingestion
- Custom CDS views can be used for Fiori apps, embedded analytics, internal modelling — but using them as external APIs for sending data to non-SAP systems is not permitted under SAP API Policy v4/2026

---

## CONCEPT: OData API

**Definition:** Open Data Protocol — a REST-based protocol standard for building and consuming APIs. In SAP context, the primary interface through which Joule Agents invoke live transactional data and execute actions on SAP backend systems.

**Purpose:** Provides the actual callable interface that Joule Agents use to read from and write to SAP backend systems at runtime. While the KG provides semantic understanding, OData APIs provide operational access.

**Importance:** Without OData APIs, the KG has no way to access live data. OData APIs are the "phone number" that the KG's "knowledge of what to call" makes use of.

**Related Concepts:** CDS View, OData EDMX, OData V2, OData V4, ABAP RAP, API Management, Action Project, BTP Destination, KG for Execution

**Notes from Conversation:**
- OData V2 and V4 are both in use — V4 via ABAP RESTful Application Programming Model (RAP)
- Key OData services for Sales: API_BILLING_DOCUMENT_SRV, API_SALES_ORDER_SRV, API_OUTBOUND_DELIVERY_SRV, API_SALESDOCUMENTS_AI_SRV
- Joule can not only read data but also act: creating purchase orders, approving workflows, triggering automations via natural language
- OData service activation: transaction /IWFND/MAINT_SERVICE (V2) or ADT Service Binding activation (V4)
- The KG for Execution sub-graph contains OData metadata (EDMX) — entity sets, navigation properties, field names, data types, and relationships
- OData EDMX metadata becomes RDF triples at metadata ingestion time (not at data query time)
- OData APIs are designed for event-based transactions or fine-grained queries — NOT for continuous replication of large data volumes
- Standard SAP APIs like API_BILLING_DOCUMENT_SRV already have their metadata in the KG — no customer ingestion needed
- $filter, $select, $expand, $apply=aggregate() are key OData query options used in Joule Skill configurations

---

## CONCEPT: SAP Graph API

**Definition:** A powerful, single, connected API (now a capability of API Management within SAP Integration Suite) that simplifies access to business data across the SAP ecosystem through a unified, graph-based data model called the Business Data Graph (BDG).

**Purpose:** To solve "run-away API complexity" by consolidating thousands of data entities from across SAP systems (S/4HANA, SuccessFactors, Sales Cloud, Ariba) into one curated, semantically connected data model accessible via OData v4 and GraphQL.

**Importance:** SAP Graph API is the developer-facing unified access layer. It hides which system holds which data, handles authentication, and provides a single endpoint. Distinct from (and complementary to) the SAP Knowledge Graph.

**Related Concepts:** SAP Knowledge Graph, Business Data Graph (BDG), OData v4, GraphQL, API Management, BTP Destination, Integration Suite

**Notes from Conversation:**
- Entities are represented as nodes, relationships between them as edges
- SAP Graph itself does NOT store or cache any data — it accesses data in the customer-configured landscape on the user's behalf, acting as middleware
- Provides access to 4,500+ entities and 4,000+ connections out of the box
- Graph Navigator provides detailed information for over 2,200 root entities
- Capability of API Management within SAP Integration Suite — SAP API Management must be activated first
- SAP Graph API ≠ SAP Knowledge Graph: Graph API = developer-facing unified API, Knowledge Graph = AI-facing semantic engine
- Graph API answers: "Give me the data." Knowledge Graph answers: "What does this data mean and how does it connect?"
- Together: KG resolves what to ask, Graph API provides the governed channel to actually ask it
- Graph URL format: https://<subdomain>.a.integration.cloud.sap/graph/api/<bdg-identifier>/<namespace>/<EntitySet>
- No CSRF token required for Graph API calls
- Underscore prefix (_SoldToParty) is standard Graph notation for automatic associations between entities
- GraphQL and OData v4 both access the same Business Data Graph with the same entity structure

---

## CONCEPT: Joule Studio

**Definition:** SAP's low-code/no-code development environment inside SAP Build, designed to empower both business users and technologists to build custom Joule Skills and Agents.

**Purpose:** To close the gap between SAP's 1,800+ pre-built skills (covering ~80% of common transactions) and the organization-specific 20% where unique business value lies.

**Importance:** Without Joule Studio, organizations are limited to SAP's pre-built skills. With Joule Studio, every unique business process can become a Joule capability.

**Related Concepts:** SAP Build, Action Project, Joule Skill, Joule Agent, BTP Destination, OData API, Document Grounding, Human-in-the-Loop

**Notes from Conversation:**
- Project types in SAP Build Lobby: "Joule Agent and Skill"
- Steps: Action Project (from OData service) → Joule Skill → Joule Agent
- Action Project: defines which backend API endpoint is callable, what inputs it accepts, what outputs it returns
- Skill definition includes: name, description (critical for routing), inputs, outputs, OData action attachment, response message configuration
- Agent definition includes: Goal, Expertise domain, Instructions, LLM selection, Skills attachment, document grounding option, Human-in-the-loop option
- Joule Studio supports document grounding via RAG — agents can evaluate data against specific enterprise documents
- Synchronous timeout for "Wait for Output Result": 15 seconds; Asynchronous timeout: 5 minutes
- Test panel in Joule Studio: live simulator for validating agent behavior and reasoning path
- Request Logs View in Joule Web Client: for end-to-end execution tracing post-deployment
- Prerequisites: SAP BTP Enterprise account, SAP Build entitlement, SAP Build Developer License, Joule entitlement for production deployment, proper role assignments

---

## CONCEPT: Action Project

**Definition:** A configuration artifact in Joule Studio that bridges the Joule Skill to a specific, callable backend API endpoint. Defines which endpoint to call, what input parameters it accepts, what output structure it returns.

**Purpose:** To be the missing execution bridge between the KG's semantic knowledge ("what API to call") and the actual live API call in your specific landscape with your specific credentials.

**Importance:** Without an Action Project, the KG can identify the right API but the agent cannot physically invoke it. The Action Project is what makes the KG's knowledge actionable.

**Related Concepts:** Joule Skill, BTP Destination, OData API, API Management Proxy, Joule Studio

**Notes from Conversation:**
- "Actions act as the bridge between your destinations (the backend systems you have connected) and the skills you expose to Joule"
- An Action Project is created from an OData V4 service definition
- It configures: the specific operation (GET, POST, PATCH), input parameters (field names), output parameters, and $filter/$select options
- Must be tested against the live S/4HANA system before proceeding
- Must be published and released before it can be used in Skills
- Without an Action Project: "I am unable to directly retrieve or display information on open sales orders due to system limitations" — the execution bridge is missing

---

## CONCEPT: BTP Destination

**Definition:** A configuration artifact in SAP BTP Cockpit that stores the runtime connectivity information for a backend system — URL, authentication method, credentials, and additional properties that make an API endpoint discoverable and invocable by Joule Studio and BTP services.

**Purpose:** To hold the runtime endpoint information that the KG and Action Projects lack. The KG knows the semantic API name; the BTP Destination holds the actual URL, credentials, and access policies.

**Importance:** The BTP Destination is the "phone number" layer — without it, no agent or skill can make a live API call to a backend system, regardless of what the KG knows semantically.

**Related Concepts:** Action Project, API Management, SAP Cloud Connector, Joule Studio, SAP Build Control Tower

**Notes from Conversation:**
- Required additional properties for Joule Studio consumption: sap.applicationdevelopment.actions.enabled=true, sap.processautomation.enabled=true, sap.build.usage=odata_gen
- For on-premise S/4HANA: use SAP Cloud Connector as secure tunnel → BTP Destination with Proxy Type = On-Premise
- For cloud S/4HANA: direct HTTPS destination to the tenant URL
- Must be registered in SAP Build Control Tower → Destinations so it is available to Joule Studio Action Projects
- Can point directly to S/4HANA OData service (no API Management required for PoC) or to an API Management proxy (for production governance)
- Authentication options: OAuth2ClientCredentials, BasicAuthentication (basic only for testing, not production)

---

## CONCEPT: SAP Integration Suite / API Management

**Definition:** SAP's integration platform and API governance solution. API Management within Integration Suite provides API proxies, policies (security, rate limiting, mediation), and a Developer Hub for publishing and discovering APIs.

**Purpose:** To govern, secure, and manage enterprise APIs at scale — providing centralized control over who can access what APIs, with what rate limits, and with what security policies.

**Importance:** While not technically mandatory for Joule Agents (a direct BTP Destination can work for PoC), API Management is the recommended production-grade governance layer that ensures APIs fed to Joule Agents are controlled, monitored, and documented.

**Related Concepts:** SAP Graph API, BTP Destination, OpenAPI Specification, KG for Execution, MCP Gateway, Developer Hub, API Proxy, API Provider

**Notes from Conversation:**
- API Management is a capability activated within SAP Integration Suite
- Enabling sequence: Subscribe to Integration Suite → Activate API Management capability → Assign role collections (Integration_Provisioner, APIManagement.SelfService.Administrator, AuthGroup.SelfService.Admin) → Configure service → Create API Provider → Create API Proxy → Publish to Developer Hub → Register as BTP Destination
- For S/4HANA Cloud Public Edition: API Provider Type = Internet (no Cloud Connector needed)
- API Provider configuration: Host, Port 443, SSL enabled, authentication type, Catalog Service Settings (path prefix /sap/opu/odata)
- Publishing OpenAPI spec to Developer Hub feeds directly into the KG for Execution sub-graph
- API Management and standalone tile cannot coexist in the same subaccount
- Without API Management: no centralized security, no rate limiting, no traffic analytics, no auto-documentation, no OpenAPI discoverability
- SAP API Policy v4/2026: agents should not be wired directly to raw transactional APIs — access should be mediated through governed patterns such as MCP servers, SAP-provided tools, or actions using published APIs through approved destinations
- Joule Booster: recommended for Joule + S/4HANA Cloud Public Edition integration — performs prerequisite checking and automated setup

---

## CONCEPT: RDB-to-RDF Mapping

**Definition:** The process of converting relational database schema (tables, columns, primary/foreign keys, relationships) into RDF triples following W3C standard mapping rules, enabling the relational data model to be represented as a semantic knowledge graph.

**Purpose:** To enable the SAP HANA Cloud Knowledge Graph Engine to store and query relational data (SAP's 452,000 ABAP tables, 80,000 CDS views) as a semantic graph rather than flat tables.

**Importance:** This is the technical process that transforms S/4HANA's relational metadata into the RDF triples that power the SAP Knowledge Graph. Without this process, the KG cannot reason about S/4HANA's data structure.

**Related Concepts:** RDF Triple, SPARQL, SAP HANA Cloud Knowledge Graph Engine, CDS View, OData EDMX, CSN, Ontology, R2RML, Graph Store API

**Notes from Conversation:**
- Each entity set → becomes a class in the ontology
- Each field/column → becomes a property
- Foreign key relationships → become relational properties linking classes
- Primary keys → used to build unique URIs identifying resources in the KG
- Follows W3C RDB-to-RDF direct mapping rules
- Tools: R2RML (W3C standard for converting relational data to RDF), OpenRefine for smaller PoC scenarios
- Loading triples: Python interface via hdbcli or hana-ml, Graph Store API (POST /sap/kg/service/rdf-graph-store), SPARQL_EXECUTE stored procedure
- "Building an RDF knowledge graph is described as a tough task with no one-size-fits-all approach"
- Process: project documentation analysis → ontology development → RDB-to-RDF mapping → loading triples
- For custom CDS views: extract metadata → map to RDF triples → load into triple store (customer responsibility)
- For standard SAP metadata: SAP already did this — customers do not repeat the work

---

## CONCEPT: OWL / RDFS Inferencing (Batch Inferencing)

**Definition:** The process by which the SAP HANA Cloud Knowledge Graph Engine generates new triples by applying logical rules defined in OWL (Web Ontology Language) and RDFS (RDF Schema) ontologies to existing triples.

**Purpose:** To enrich the semantic model without manual authoring — deriving new relationships from existing ones through logical inference.

**Importance:** Inferencing makes the KG "smarter" over time by deriving implicit relationships that were not explicitly stated, reducing the authoring burden and expanding the KG's coverage.

**Related Concepts:** SAP HANA Cloud Knowledge Graph Engine, RDF Triple, Ontology, OWL, RDFS, SHACL

**Notes from Conversation:**
- Batch inferencing: scans specified graphs for RDFS or OWL ontologies → generates new triples per W3C OWL 2 RL rules → stores inferred triples back into the graph
- Example inference: deriving that a billing document implicitly involves a sales area even if that relationship was not explicitly stated
- Inferred triples are stored back into the graph, enriching the semantic model
- Happens at batch inferencing execution time — not at data query time or API publishing time

---

## CONCEPT: SAP BTP (Business Technology Platform)

**Definition:** SAP's cloud platform that provides the foundational infrastructure for all SAP Business AI capabilities, including the Knowledge Graph, Joule, AI Foundation (AI Core + Generative AI Hub), and Integration Suite.

**Purpose:** To serve as the "substrate" — the non-negotiable foundation on which SAP's AI layer operates. All SAP Business AI capabilities run on BTP.

**Importance:** Without BTP, none of the AI capabilities discussed in this conversation are possible. BTP is the operating system for SAP's intelligent enterprise vision.

**Related Concepts:** SAP Knowledge Graph, Joule, AI Foundation, SAP AI Core, Generative AI Hub, Cloud Identity Services (IAS), Integration Suite, SAP Build

**Notes from Conversation:**
- SAP Business AI Platform = consolidation of SAP BTP + SAP Business Data Cloud + SAP Business AI into single governed environment
- BTP is described as the substrate — none of AI capabilities, including the Knowledge Graph, function without it
- Mandatory BTP services before any Joule/KG activation: Global Account, Cloud Identity Services (IAS + IPS), Cloud Foundry runtime, Destination service, SAP Build Work Zone
- "AI Foundation is an operating system to build, run, and integrate AI solutions at scale on SAP Business Technology Platform"
- The KG's semantic reach extends across SAP and non-SAP systems, but BTP is the runtime and hosting foundation
- For all systems to be integrated into Joule, they must operate under the same domain

---

## CONCEPT: SAP Analytics Cloud (SAC) Just Ask

**Definition:** A feature within SAP Analytics Cloud that enables natural language queries against analytical models indexed in SAC, answering aggregated business questions (KPIs, charts, comparisons) using Joule's natural language interface.

**Purpose:** To enable analytical business questions (e.g., "What is the gross margin across countries?") against analytical models — as distinct from transactional data queries via OData.

**Importance:** For analytical questions, the SAC Just Ask path is required. Raw S/4HANA CDS views accessed via OData are NOT sufficient for analytical Joule conversations — they must go through SAC or Datasphere.

**Related Concepts:** SAP Datasphere, Joule, Analytical Model, Acquisition Model, BDC

**Notes from Conversation:**
- For Joule to answer analytical business questions, data must be indexed in SAC's Just Ask feature
- Supported models: acquired SAC models and SAP Datasphere analytical views — raw S/4HANA live connections are NOT supported for Just Ask
- Users must have Just Ask Execute privilege assigned in SAC
- Both SAP Datasphere and SAP Analytics Cloud can be in the same standalone SAP BTP formation without requiring SAP Business Data Cloud
- "Joule and Just Ask rely on the same analytical capabilities for serving questions, but Joule additionally remembers conversation context as you progress through interactions"
- Live HANA/BW connections not supported for Just Ask — only acquired models or Datasphere analytical views
- For open SAC story context: Joule will prioritize the model behind the open story for most accurate answers
- Synonyms for dimensions and measures improve natural language matching in Just Ask

---

## CONCEPT: Dialog Manager / Scenario Catalog

**Definition:** The runtime component within Joule's architecture that analyses a user's prompt to extract intent, then evaluates that intent against a catalog of registered Joule Skills using similarity search to determine the best matching skill.

**Purpose:** To route natural language intent to the correct Joule Skill — the "intent-to-skill" routing engine that translates what the user asked into which specific skill to invoke.

**Importance:** The Dialog Manager is the link between the KG's semantic resolution ("what API is relevant") and the Skill layer ("which skill wraps that API"). Both must work correctly for end-to-end routing to succeed.

**Related Concepts:** Joule Skill, Scenario Catalog, Intent Recognition, SAP Knowledge Graph, Skill Description

**Notes from Conversation:**
- "Joule's dialog manager analyses the user's prompt to extract intent, then evaluates that intent against the scenario catalog using similarity search techniques to determine the best matching skill"
- Skill description is what makes the similarity search work — vague descriptions lead to wrong skill selection
- Without a well-written skill description, the Dialog Manager cannot distinguish between two similar skills
- The routing sequence: KG resolves semantic intent → Dialog Manager runs similarity search against skill descriptions → matching skill selected → skill calls its bound Action Project → Action Project calls BTP Destination → OData API endpoint

---

## CONCEPT: Intent Recognition

**Definition:** The first processing stage in Joule's pipeline — understanding what the user is trying to achieve, not just what they typed.

**Purpose:** To separate the user's surface-level phrasing from their underlying business intent, enabling correct routing even when questions are phrased differently from the skill's trigger wording.

**Importance:** Intent Recognition is what makes natural language processing robust — the system must understand "show me blocked orders", "list orders with delivery blocks", and "which sales documents are on hold" all map to the same intent.

**Related Concepts:** Dialog Manager, Joule Skill, SAP Knowledge Graph, Scenario Catalog

**Notes from Conversation:**
- "Joule first performs Intent Recognition — understanding what the user is trying to achieve, not just what they typed"
- Then conducts Skill/Agent Discovery — using metadata (skill name, description, trigger conditions, supported tasks, required tools/actions) to identify the most appropriate skill or agent
- Natural language understanding is scoped to the defined SD process by the Skill description
- Context awareness: Joule analyzes user roles, conversation history, and SD business context to trigger skills only when relevant

---

## CONCEPT: MCP (Model Context Protocol)

**Definition:** A protocol standard for enabling AI agents to connect to external tools, data sources, and services in a standardized way.

**Purpose:** To extend the capability of Joule Agents beyond pre-built skills — allowing agents to connect to arbitrary external systems, databases, or AI models.

**Importance:** MCP enables the extensibility of the Joule Agent ecosystem beyond SAP's pre-built skills, making it possible to integrate third-party systems and custom data sources.

**Related Concepts:** Joule Agent, MCP Gateway, SAP Integration Suite, A2A (Agent-to-Agent), HANA Cloud MCP

**Notes from Conversation:**
- Joule Agents can autonomously use tools beyond Joule Skills — including external APIs, databases, MCP servers, and other AI models
- SAP Integration Suite's MCP Gateway can expose APIs and integration flows as agent-consumable tools
- MCP support for SAP HANA Cloud: enables direct access to multi-model engines, automatic knowledge graph generation from HANA metadata, and agentic long-term memory — so agents retain context over time and reason across relationships

---

## CONCEPT: Human-in-the-Loop

**Definition:** A design pattern in Joule Agent architecture where the agent handles research, reasoning, and planning autonomously, but requires human review and approval before executing significant actions.

**Purpose:** To maintain human control and accountability over consequential AI actions while still achieving the efficiency benefits of autonomous reasoning.

**Importance:** Human-in-the-loop is what makes Joule Agents trustworthy for enterprise use — particularly in regulated industries or for actions with significant business consequences.

**Related Concepts:** Joule Agent, Joule Studio, Planning, Execution

**Notes from Conversation:**
- "Agents do the heavy research and reasoning, but humans retain final decision-making control"
- Human approval is engaged only at key decision points or strategic junctures
- For read-only queries: Joule can respond fully autonomously
- For write operations that impact the business (extending discounts, releasing delivery blocks, creating credit memos): Joule Agents engage users to review and approve before executing
- Can be configured in Joule Studio Agent Builder as an optional configuration
- Human-in-the-loop for critical decisions or large revenue queries requiring approval

---

## CONCEPT: SAP API Policy v4/2026

**Definition:** SAP's formal API governance policy (version 4, 2026) that establishes enforceable rules for how SAP APIs can be used — introducing rate limits, quotas, data transfer thresholds, and explicit prohibitions on certain usage patterns.

**Purpose:** To protect S/4HANA system performance, SAP's semantic IP, and customer data compliance while enabling governed, standardized, and documented API access.

**Importance:** This policy changes the landscape for any organization using SAP APIs for AI, ETL, or integration — particularly prohibiting the use of internal/custom CDS views as external APIs and restricting AI system access to SAP-endorsed pathways.

**Related Concepts:** SAP Business Accelerator Hub, Published APIs, OData API, Custom CDS Views, Joule, BDC, Agent Gateway

**Notes from Conversation:**
- Only Published APIs (listed on SAP Business Accelerator Hub or in product documentation) are allowed in productive systems
- SAP CEO Christian Klein: "There is a big difference about just accessing the data versus accessing the IP, the domain know-how sitting in our ERP. We are going to protect that."
- Prohibits using SAP APIs to feed autonomous or generative AI systems that plan, select, or execute sequences of API calls — unless access runs through SAP-endorsed pathways: Joule, SAP BDC, or Agent Gateway
- ODP-RFC now designated for SAP-to-SAP communication only — subscriber type check blocks non-SAP callers
- Custom CDS views for Fiori apps, embedded analytics, internal modelling: still permitted. Using them as external APIs for sending data to non-SAP systems: NOT permitted
- Mass data requests or millions of API calls trigger throttling — performance protection of the Digital Core is non-negotiable
- SAP can monitor usage and enforce compliance through throttling, suspension, or termination of access

---

## CONCEPT: Follow Your Nose Principle

**Definition:** A Knowledge Graph navigation principle whereby, because all entities have global and unique identifiers, discovering one entity enables organic discovery of all linked entities without prior knowledge of what those linked entities are.

**Purpose:** To enable the KG to expand its coverage of use cases organically — starting from one known entity and traversing to related entities and APIs through graph edges.

**Importance:** This principle is what makes the KG a true knowledge graph rather than a lookup table — it enables discovery, not just retrieval.

**Related Concepts:** SAP Knowledge Graph, RDF Triple, URI, Linked Data

**Notes from Conversation:**
- "Because all entities have global and unique identifiers, once you identify one entity (e.g., the business object 'Purchase Contract' for ABAP table EKKO), you can discover linked entities you were not previously aware of, such as the CDS view I_PurchaseContract or the OData entity set I_PurchaseContract"
- This is how new use cases emerge organically from existing KG coverage
- Entities in the KG are not just text labels — they are uniquely identified entities linked to business objects, CDS views, and OData entity sets

---

## CONCEPT: Open Domain Model (ODM)

**Definition:** A harmonized semantic layer within the SAP Knowledge Graph that maps SAP-specific entity names to business-meaningful concepts — providing a consistent vocabulary across different SAP applications.

**Purpose:** To abstract the application-specific naming conventions of different SAP products behind a consistent, business-meaningful semantic layer.

**Importance:** ODM is what enables cross-application reasoning — it provides the common semantic vocabulary that allows the KG to connect entities from different SAP systems using consistent names.

**Related Concepts:** KG for Execution, SAP Knowledge Graph, CDS View, OData EDMX

**Notes from Conversation:**
- Part of the KG for Execution sub-graph
- The harmonized semantic layer that maps SAP-specific entity names to business-meaningful concepts

---

## CONCEPT: ORD (Open Resource Discovery)

**Definition:** A metadata standard for service discovery in SAP's ecosystem — part of the KG for Grounding sub-graph.

**Purpose:** To enable automated discovery of SAP services, APIs, and capabilities through a standardized metadata format.

**Importance:** ORD is part of the technical foundation that makes the KG's grounding capability possible — it provides the structured service discovery metadata that the KG uses to identify available APIs.

**Related Concepts:** KG for Grounding, SAP Knowledge Graph, API Management

**Notes from Conversation:**
- ORD is listed as part of the KG for Grounding sub-graph alongside CSN and Data Products
- Represents the service/API discovery layer of the Knowledge Graph's grounding capability

---

## CONCEPT: SAP AI Core / Generative AI Hub

**Definition:** SAP's AI Foundation platform on BTP that manages the full lifecycle of machine learning and generative AI models, including LLM access, model orchestration, and AI service deployment.

**Purpose:** To provide the LLM infrastructure that powers Joule Agents' reasoning, planning, and language capabilities.

**Importance:** Joule Agents' reasoning capability runs on the LLMs accessible through Generative AI Hub. The KG provides semantic grounding; Generative AI Hub provides the intelligence.

**Related Concepts:** SAP BTP, Joule Agent, SAP Knowledge Graph, LLM

**Notes from Conversation:**
- "AI Foundation (SAP AI Core + Generative AI Hub) — the platform managing the full lifecycle of ML and GenAI models — runs on BTP, and the Knowledge Graph sits alongside it"
- BDC data products flow into the SAP Generative AI Hub to ground Joule's responses
- Agents select an LLM to power their reasoning via the Generative AI Hub

# 10 — Glossary

Precise definitions for every technical term appearing in the conversation, in alphabetical order.

---

**$apply** — An OData v4 query option used to perform server-side data transformation, including aggregation. Used in Joule Skill OData queries to aggregate NetAmount with sum: `$apply=aggregate(NetAmount with sum as TotalRevenue)`.

**$expand** — An OData query option that retrieves related entities inline within a single response, avoiding separate API calls. In SAP Graph API, the underscore prefix navigation (`_SoldToParty`) is used for auto-associations in both OData v4 and GraphQL.

**$filter** — An OData query option that restricts the results returned based on field conditions. Used in Joule Skill Action Projects to scope queries to the correct sales area, fiscal year, and fiscal quarter.

**$select** — An OData query option that specifies which fields to include in the response, reducing payload size and improving performance.

**$top / $skip** — OData query options for pagination: `$top` limits the number of results; `$skip` offsets the starting record for page-based retrieval.

**A2A (Agent-to-Agent)** — A communication pattern where one AI agent invokes another agent to handle a specialized sub-task, enabling hierarchical multi-agent workflows.

**ABAP** — Advanced Business Application Programming. SAP's proprietary programming language used to build S/4HANA applications and define ABAP tables (the physical data storage layer of S/4HANA).

**ABAP Table** — A database table defined in SAP's ABAP Dictionary. The physical storage layer for S/4HANA data. The SAP Knowledge Graph encodes metadata for 452,000 standard ABAP tables from S/4HANA.

**ABAP RESTful Application Programming Model (RAP)** — The modern SAP framework for building OData V4 services on top of CDS views using a service definition and service binding approach. Used to expose CDS views as V4 OData services for Joule consumption.

**Action Project** — A configuration artifact in Joule Studio that bridges a Joule Skill to a specific callable backend API endpoint. Defines the OData operation, input/output parameters, and points to a BTP Destination.

**Agent Gateway** — SAP's endorsed pathway for AI agent access to SAP APIs under API Policy v4/2026. Along with Joule and SAP BDC, one of the allowed channels for AI systems to interact with SAP's API landscape.

**AI Agent Hub** — The governance layer in the SAP Business AI Platform's three-layer model. Provides oversight, monitoring, and governance for deployed Joule Agents.

**AI Foundation** — SAP's operating system for building, running, and integrating AI solutions at scale on SAP BTP. Encompasses SAP AI Core and the Generative AI Hub.

**AI Unit** — SAP's consumption unit for tracking LLM-based AI operations. Joule Agents consume AI units (because they use LLMs for reasoning); Joule Skills do not consume AI units (they are deterministic and rule-based).

**API Business Hub Enterprise** — A component within SAP Integration Suite API Management that serves as the developer portal — where APIs are published, documented, and made discoverable. Publishing OpenAPI specs here feeds the KG for Execution sub-graph.

**API Management** — A capability within SAP Integration Suite that governs, secures, and manages APIs. Provides API proxies, security policies, rate limiting, mediation, analytics, and a developer hub for API discovery.

**API Policy v4/2026** — SAP's formal API governance policy (version 4, 2026) that establishes enforceable rules for API usage, introduces rate limits and quotas, prohibits use of internal APIs for AI agent access, and restricts AI system access to SAP-endorsed pathways (Joule, BDC, Agent Gateway).

**API Provider** — A configuration object within SAP API Management that defines the connection parameters to a backend system (host, port, SSL, authentication, catalog service path). Used to connect to S/4HANA Cloud Public Edition or on-premise systems.

**API Proxy** — A managed API façade created in SAP API Management that sits between consumers and the backend OData service. Applies security policies, rate limiting, and mediation; exposes the governed endpoint to Joule Agents via BTP Destination.

**Authorization** — Joule's security model inherits S/4HANA authorization objects and business catalogs. Users only see data their assigned roles permit — this applies even in natural language queries.

**Batch Inferencing** — A Knowledge Graph Engine operation that scans specified graphs for RDFS or OWL ontologies and generates new triples according to W3C OWL 2 RL rules. Enriches the semantic model with derived relationships without manual authoring.

**BDG (Business Data Graph)** — A named graph configuration in SAP Graph API that defines which backend data sources are included and how their entities are connected. Accessed via a specific identifier in the Graph API URL.

**BDC (SAP Business Data Cloud)** — SAP's unified data and analytics backbone. Provides real-time, governed access to business data across SAP and non-SAP sources. The "data layer" that complements the Knowledge Graph's "semantic layer."

**BTP (SAP Business Technology Platform)** — SAP's cloud platform that provides the foundational infrastructure for all SAP Business AI capabilities. The non-negotiable "substrate" on which the Knowledge Graph, Joule, AI Foundation, and Integration Suite operate.

**BTP Destination** — A configuration artifact in SAP BTP Cockpit that stores runtime connectivity information for a backend system: URL, authentication method, credentials, and additional properties. Required for Joule Studio Action Projects to invoke backend APIs.

**Business Data Graph** — See **BDG**.

**Business Object** — A semantically meaningful enterprise entity in SAP's domain model (e.g., Purchase Order, Sales Order, Business Partner, Billing Document). The Knowledge Graph links business objects to ABAP tables, CDS views, and OData entity sets.

**Business Process Metadata** — Part of the KG for Planning sub-graph. Encodes SAP's 50 years of business process expertise — how processes sequence, what dependencies exist between business objects, and what agents need to know to navigate multi-step workflows.

**CAP (Cloud Application Programming Model)** — SAP's opinionated framework for building cloud-native applications. SAP Graph is compatible with CAP for building extensions and composite applications.

**CDS (Core Data Services)** — SAP's framework for defining semantic data models using a SQL-based language with rich annotation capabilities. Used in S/4HANA to define CDS Views.

**CDS View** — A view defined using SAP's Core Data Services framework. Provides a structured, annotated, business-meaningful representation of underlying ABAP table data. The primary semantic data interface through which the SAP Knowledge Graph understands S/4HANA's data model.

**Cloud Foundry** — An open-source application deployment platform. SAP BTP uses Cloud Foundry as one of its runtime environments. Custom middleware applications for Joule (Node.js) can be deployed on Cloud Foundry.

**Cloud Identity Services (IAS/IPS)** — SAP Cloud Identity Services, comprising Identity Authentication Service (IAS) and Identity Provisioning Service (IPS). Required for Joule integration — SAP Cloud Identity Services must be active and trusted in the BTP subaccount.

**Communication Arrangement** — An S/4HANA Cloud concept that defines integration scenarios, authentication methods, and technical users (communication users) for API access. Required when configuring OAuth 2.0 authentication for API Management → S/4HANA Cloud connectivity.

**Communication User** — A technical user in S/4HANA Cloud used for machine-to-machine API access. Must be assigned to a Communication Arrangement with appropriate permissions before API Management can authenticate to S/4HANA.

**CSN (Core Schema Notation)** — A JSON-based representation of CDS view definitions. CSN files contain the structural and semantic metadata of a CDS view — field names, types, associations, annotations. Can be transformed into RDF triples for Knowledge Graph ingestion.

**Dialog Manager** — The Joule runtime component that analyses a user's prompt to extract intent, then evaluates that intent against the Scenario Catalog using similarity search techniques to determine the best matching skill.

**EDMX** — Entity Data Model XML. The OData metadata format describing an OData service: its entity types, entity sets, navigation properties, key fields, and associations. EDMX metadata is ingested as RDF triples into the KG for Execution sub-graph.

**Follow Your Nose** — A Knowledge Graph navigation principle: because all entities have global, unique identifiers (URIs), discovering one entity enables organic discovery of all linked entities. Enables the KG to expand use case coverage without starting from scratch.

**Generative AI Hub** — The component within SAP AI Foundation that provides access to large language models (LLMs) for SAP AI services. Joule Agents select an LLM from the Generative AI Hub to power their reasoning capabilities.

**Graph Store API** — The SAP HANA Cloud Knowledge Graph Engine's programmatic API for ingesting RDF data in Turtle format. Endpoint: `POST /sap/kg/service/rdf-graph-store`. Used to load custom RDF triples into the triple store.

**GraphQL** — A query language for APIs that allows clients to specify exactly which fields they need, reducing over-fetching. One of two protocols supported by SAP Graph API (alongside OData v4). In GraphQL, list associations use `nodes{}` wrapper; to-one associations access fields directly.

**GraphRAG** — A technique combining Knowledge Graph traversal with Retrieval-Augmented Generation. Enables natural language access to structured graph data: NL → vector similarity search → KG entity identification → SPARQL query → structured results → LLM response.

**hana-ml** — A Python machine learning library for SAP HANA that can also be used to interact with the SAP HANA Cloud Knowledge Graph Engine for triple ingestion.

**hdbcli** — SAP's Python database connectivity library for HANA Cloud. Used to load RDF triple files into the HANA Cloud Knowledge Graph Engine for custom metadata ingestion.

**HDI (HANA Deployment Infrastructure)** — SAP HANA's deployment framework for database artifacts. HDI container users require explicit Knowledge Graph engine privileges before they can access, update, or create Knowledge Graph objects.

**Human-in-the-Loop** — A Joule Agent design pattern where the agent reasons and plans autonomously but engages human review and approval before executing consequential write operations.

**IAS (Identity Authentication Service)** — Part of SAP Cloud Identity Services. Manages authentication for SAP BTP applications and is required for Joule integration.

**Intent Recognition** — The first processing stage in Joule's pipeline. Extracts what the user is actually trying to achieve from their natural language phrasing, before routing to the KG grounding stage.

**Integration Suite** — SAP's cloud integration platform on BTP. Encompasses multiple capabilities: API Management, Cloud Integration, Event Mesh, Open Connectors, Integration Advisor, and SAP Graph.

**Integration_Provisioner** — The required BTP role collection that grants access to launch the SAP Integration Suite application and activate capabilities. Without it, users see an authorization error when opening Integration Suite.

**Just Ask** — A feature within SAP Analytics Cloud that enables natural language queries against indexed analytical models. Required for analytical Joule queries (aggregated KPIs, trends, comparisons). Supported models: acquired SAC models and SAP Datasphere analytical views only.

**KG (Knowledge Graph)** — See **SAP Knowledge Graph**.

**KG for Execution** — The third sub-graph of the SAP Knowledge Graph. Contains: OpenAPI Specifications, OData Metadata (EDMX), and Open Domain Model (ODM). Active during the execution stage of every agent operation.

**KG for Grounding** — The first sub-graph of the SAP Knowledge Graph. Contains: ORD (Open Resource Discovery), CSN (Core Schema Notation), and Data Products. Active during the grounding stage before the agent acts.

**KG for Planning** — The second sub-graph of the SAP Knowledge Graph. Contains: Scenario Dependencies, Business Process Metadata, and Agent Definitions. Active during the planning stage as the agent determines its approach.

**LLM (Large Language Model)** — A large neural network trained on text data, capable of understanding and generating natural language. Used by Joule Agents for reasoning, planning, natural language understanding, and response generation. LLMs provide the intelligence; the Knowledge Graph provides the accurate grounding.

**MCP (Model Context Protocol)** — A protocol standard for enabling AI agents to connect to external tools, data sources, and services in a standardized way. Joule Agents can use MCP servers as tools beyond pre-built skills.

**MCP Gateway** — A component within SAP Integration Suite that exposes APIs and integration flows as agent-consumable tools via MCP. Enables Joule Agents to use governed integration endpoints as tools.

**Metadata Ingestion** — The process of extracting schema and structural metadata (from CDS views, OData EDMX, OpenAPI specs) and converting it into RDF triples stored in the SAP HANA Cloud Knowledge Graph Engine. Happens once at design/publish time, not at query runtime.

**Multi-Agent Orchestration** — A Joule capability where an orchestrating agent dynamically assembles a team of specialized sub-agents across business functions (supply chain, finance, HR) to solve a complex, cross-domain problem.

**Natural Language Processing (NLP)** — The AI discipline of enabling computers to understand and generate human language. Joule uses NLP for intent recognition, text2SPARQL conversion, and response generation.

**ODM (Open Domain Model)** — A harmonized semantic layer within the SAP Knowledge Graph that maps SAP-specific entity names to business-meaningful concepts. Part of the KG for Execution sub-graph. Provides a consistent cross-application vocabulary.

**OData (Open Data Protocol)** — A REST-based API standard for building and consuming APIs. The primary interface through which Joule Agents read from and write to SAP backend systems at runtime. Both V2 and V4 are in use; V4 is the modern standard built on ABAP RAP.

**OData EDMX** — See **EDMX**.

**OpenAPI Specification** — A machine-readable format (JSON/YAML) describing a REST API: endpoints, operations, parameters, authentication methods, and response schemas. Published via API Management Developer Hub; ingested as triples into the KG for Execution sub-graph.

**ORD (Open Resource Discovery)** — A metadata standard for service discovery in SAP's ecosystem. Part of the KG for Grounding sub-graph. Provides structured service/API discovery metadata.

**OWL (Web Ontology Language)** — A W3C standard for defining ontologies — formal descriptions of knowledge domains, including classes, properties, and relationships. Used with the SAP HANA Cloud Knowledge Graph Engine for batch inferencing (OWL 2 RL rules).

**Protégé** — An open-source ontology editor tool often used to assist with ontology development during the RDB-to-RDF mapping process for custom Knowledge Graph ingestion.

**R2RML** — RDB to RDF Mapping Language. A W3C standard for expressing customized mappings from relational databases to RDF datasets. Can be used to semi-automate the RDB-to-RDF mapping process for custom Knowledge Graph ingestion.

**RAG (Retrieval-Augmented Generation)** — A technique that enhances LLM responses by retrieving relevant context from a knowledge source before generation. In Joule, used for document grounding (policy documents, guidelines). Distinguished from GraphRAG which uses a Knowledge Graph as the retrieval source.

**RDB-to-RDF Mapping** — The process of converting a relational database schema (tables, columns, primary/foreign keys) into RDF triples following W3C standard mapping rules. Required for ingesting custom CDS view metadata into the SAP Knowledge Graph.

**RDFS (RDF Schema)** — A W3C vocabulary for describing classes and properties in RDF, used to define basic ontological structures. Used with SAP HANA Cloud Knowledge Graph Engine for inferencing.

**RDF (Resource Description Framework)** — A W3C standard for representing information in subject-predicate-object triple format. The data model underlying the SAP HANA Cloud Knowledge Graph Engine and the SAP Knowledge Graph.

**RDF Triple** — A subject-predicate-object statement that represents a single fact in an RDF knowledge graph. Example: `A_BillingDocumentItem → hasField → NetAmount`.

**Reason-to-Act Paradigm** — The Joule Agent's core operating principle: when a user presents a business problem, the agent does not simply respond with an answer. Instead, it reasons through the entire issue, formulates a multi-step plan, and breaks complex goals into smaller, manageable sub-tasks.

**S/4HANA (SAP S/4HANA)** — SAP's intelligent ERP system built on the HANA in-memory database. The primary SAP backend system referenced in this conversation for sales, procurement, and finance data. Available in Public Cloud, Private Cloud, and On-Premise editions.

**SAP Build** — SAP's low-code/no-code application development platform on BTP. Contains Joule Studio (for building custom Joule Skills and Agents), SAP Build Apps, SAP Build Process Automation, and SAP Build Work Zone.

**SAP Build Control Tower** — A component within SAP Build that manages destinations, connectivity, and other cross-Build configuration. Joule Studio BTP Destinations must be registered here to be available in Action Projects.

**SAP Business Accelerator Hub** — SAP's official API catalog (api.sap.com). Contains ~4,500+ published, documented APIs including OData services for all SAP products. The authoritative source for standard API specifications, EDMX files, and supported authentication methods.

**SAP Business AI Platform** — The result of SAP's consolidation of SAP BTP, SAP Business Data Cloud, and SAP Business AI into a single governed environment. The platform on which all of SAP's enterprise AI capabilities operate.

**SAP Cloud Connector** — A secure reverse proxy that establishes an encrypted tunnel between SAP BTP and on-premise systems. Required for Joule Agents to connect to on-premise S/4HANA OData services.

**SAP Datasphere** — SAP's unified data integration and management service on BTP. Can serve as an interim data source for Joule analytical queries (via Datasphere analytical views → SAC Just Ask) without requiring SAP Business Data Cloud.

**SAP Graph** — See **SAP Graph API**. A capability of API Management within SAP Integration Suite.

**SAP HANA Cloud** — SAP's cloud-native in-memory database service on BTP. Hosts the Knowledge Graph Engine (native RDF triple store) and serves as the storage backend for the SAP Knowledge Graph.

**SAP Knowledge Graph** — The semantic intelligence layer of the SAP Business AI Platform. A curated, SAP-managed semantic metadata graph encoding the meaning, structure, and relationships of SAP's business landscape — built on the SAP HANA Cloud Knowledge Graph Engine. Covers 452,000 ABAP tables, 80,000 CDS views, and 7.3 million data fields from S/4HANA.

**SAP Note** — An SAP technical advisory document that may include code corrections, configuration instructions, or prerequisites. Example: SAP Note 3459573 is referenced as a prerequisite for activating certain pre-built Joule SD capabilities.

**SAP_BR_INTERNAL_SALES_REP** — The SAP-delivered business role for internal sales representatives in S/4HANA. Must be assigned to users before they can access pre-built Joule SD skills (e.g., Fetch Sales Order Information).

**SHACL (Shapes Constraint Language)** — A W3C language for validating RDF graphs against a set of conditions. Supported by the SAP HANA Cloud Knowledge Graph Engine for data quality validation.

**Scenario Catalog** — The registry of all registered Joule Skills and their metadata (name, description, trigger conditions, supported tasks). The Dialog Manager searches this catalog at runtime to route user intents to the correct skill.

**Semantic IP** — SAP's intellectual property embedded in the semantic data model, process logic, and structural relationships of its ERP software — representing 50 years of business process expertise. Protected under SAP API Policy v4/2026 from unrestricted extraction.

**SPARQL (SPARQL Protocol and RDF Query Language)** — The W3C standard query language for RDF graphs. Used by the SAP HANA Cloud Knowledge Graph Engine to query and update the triple store. In Joule, the text2SPARQL component generates SPARQL queries from natural language.

**SPARQL_EXECUTE** — The SAP HANA Cloud Knowledge Graph Engine's primary stored procedure for executing SPARQL queries and updates against the triple store.

**SPARQL_TABLE()** — A SQL table function in SAP HANA Cloud that allows developers to embed SPARQL SELECT queries within SQL statements. Enables the SPARQL + SQL division of work for complex analytical questions.

**SQL_TABLE()** — A SPARQL function in SAP HANA Cloud that allows developers to embed SQL queries directly within SPARQL statements. The complement to SPARQL_TABLE() for full bidirectional SQL/SPARQL interoperability.

**text2SPARQL** — An LLM-based component that converts natural language queries into SPARQL queries for execution against the Knowledge Graph triple store. The bridge that enables natural language access to structured graph data.

**Triple Store** — A database optimized for storing and querying RDF triples. SAP HANA Cloud Knowledge Graph Engine is SAP's native triple store, GA since Q1 2025.

**Turtle** — A text-based serialization format for RDF data (Terse RDF Triple Language). Used when uploading RDF triple data to the SAP HANA Cloud Knowledge Graph Engine via the Graph Store API.

**URI (Uniform Resource Identifier)** — A globally unique identifier for an entity in an RDF knowledge graph. In SAP's Knowledge Graph, entities like ABAP table EKKO are not just text strings — they are uniquely identified resources with URIs, enabling the "Follow Your Nose" discovery principle.

**Vector Database** — A database that stores and retrieves data based on vector similarity. Used in GraphRAG to match a natural language query against a vector index of KG node descriptions, identifying the relevant KG entity before executing the SPARQL query.

**Virtual Host** — The base URL configured for an API Management portal during initial setup. All API proxy URLs within that API Management instance are prefixed with this virtual host.

**Zero-Copy Data Access** — A SAP Business Data Cloud feature that provides data access without physical data replication, reducing redundancy and storage costs while maintaining high performance in analytics operations.

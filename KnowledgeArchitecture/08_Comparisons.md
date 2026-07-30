# 08 — Comparisons

Every comparison made in the conversation, plus implied comparisons from the architectural discussions.

---

## Comparison 1: Joule Skills vs. Joule Agents

| Dimension | Joule Skills | Joule Agents |
|-----------|-------------|-------------|
| Nature | Rule-based, deterministic | Autonomous, reasoning-based |
| Complexity | Single-step, predefined | Multi-step, adaptive |
| AI Usage | No additional AI units consumed | Consumes AI units (uses LLMs) |
| Best For | Repetitive, known, well-defined tasks | Complex, ambiguous, multi-step problems |
| LLM Required | No | Yes |
| Planning | Pre-defined by developer at build time | Dynamic — agent plans at runtime |
| Failure mode | Returns error or empty result | Self-corrects via reflection, escalates to human |
| Extensibility | Add more skills | Can call other agents, external APIs, MCP servers |
| Example | "Fetch stock levels for material X" | "Evaluate supplier risk and recommend top 3 options" |
| Licensing | Included in Joule base entitlement | Requires separate Joule Agent entitlement |
| Governance | Deterministic output — always same result for same input | Variable output — LLM reasoning may vary |
| Auditability | Full trace via Request Logs | Full trace + reasoning steps via Agent Hub |

**Key insight from conversation:** "Skills are the 'what to call and how to format the response' layer. Agents are the 'which tool to pick up, when, and in what order' layer."

---

## Comparison 2: SAP Knowledge Graph (Business AI Layer) vs. SAP HANA Cloud Knowledge Graph Engine

| Dimension | SAP KG Business AI Layer | SAP HANA Cloud KG Engine |
|-----------|--------------------------|--------------------------|
| Layer | Semantic intelligence layer (content) | Technical infrastructure (storage + query) |
| Analogy | The encyclopedia content | The bookshelf that holds it |
| What it is | Curated semantic model of SAP's business landscape | Native RDF triple store |
| Who builds/maintains | SAP (for standard S/4HANA metadata) | SAP HANA Cloud platform team |
| Availability | GA Q1 2025 (engine layer); Business AI layer continuously enriched | GA Q1 2025 |
| Scope | SAP-specific: 452,000 ABAP tables, 80,000 CDS views, 7.3M fields | General-purpose: any domain |
| Query language | Accessed via text2SPARQL (NL → SPARQL → KG) | SPARQL_EXECUTE stored procedure, SPARQL_TABLE(), SQL_TABLE() |
| Can be used independently | Yes (but limited without BDC for production AI use) | Yes (can be used for any domain, not just SAP AI) |
| Inferencing | Inferred triples derived from OWL/RDFS rules | Supports RDFS/OWL reasoning, SHACL validation |

**Key insight from conversation:** "The HANA Cloud KG Engine is the 'how'; the Business AI KG layer is the 'what.' They are frequently confused as the same thing but are fundamentally distinct."

---

## Comparison 3: SAP Knowledge Graph vs. SAP Business Data Cloud

| Dimension | SAP Knowledge Graph | SAP Business Data Cloud |
|-----------|---------------------|------------------------|
| Primary Role | Semantic intelligence & meaning layer | Unified data & analytics backbone |
| Answers the question | "What does this term mean? How are these processes related? Which API should I call?" | "What is the actual data? What are the current figures? What happened in the business?" |
| Active When | Grounding → Planning → Execution (all three stages) | When agents need to reason over real business data |
| What it stores | Semantic metadata: entity definitions, relationships, process dependencies, API specs | Actual business data: transactions, KPIs, master data across all SAP and non-SAP sources |
| Key Strength | Encodes 50+ years of SAP business process expertise | Breaks down data silos across SAP and non-SAP sources |
| Without it | Agent would hallucinate or misroute actions | Agent would reason without accurate, current data |
| Analogy | The map (semantic structure of the territory) | The GPS signal (live state of the territory) |
| Can be used without the other | Yes (but with gaps) | Yes (but semantically ungrounded) |
| BDC data products → KG | BDC data products seed and enrich the KG | BDC provides context-rich factual data for KG development |

**Key insight from conversation:** "The Knowledge Graph serves as the semantic bridge between Joule Agents and SAP Business Data Cloud — it reveals the connections between data and processes."

---

## Comparison 4: SAP Graph API vs. SAP Knowledge Graph

| Dimension | SAP Graph API | SAP Knowledge Graph |
|-----------|--------------|---------------------|
| Purpose | Unified API for developers to access business data | Semantic grounding engine for AI agents |
| Target User | Application developers, integration builders | AI agents (Joule), AI services |
| Data Storage | Does NOT store data — acts as middleware | Stores semantic metadata as RDF triples |
| What it exposes | Live business data (customers, orders, products) via OData v4 / GraphQL | Semantic relationships and metadata (what things mean, how they connect) |
| Scale | 4,500+ entities, 4,000+ connections | 452,000 ABAP tables, 80,000 CDS views, 7.3M fields |
| Answers | "Give me the data for Sales Order 487" | "What entity set and fields should I query to find sales revenue?" |
| Protocol | OData v4, GraphQL | SPARQL (via text2SPARQL for natural language access) |
| Requires API Management? | Yes — mandatorily (SAP API Management must be activated first) | No — KG is a BTP-internal service accessed by Joule natively |
| Role in Joule Agent execution | Provides the governed data channel | Provides the semantic intelligence |
| Analogy | The unified phone book for all SAP data | The expert consultant who knows what to look up and why |

**Key insight from conversation:** "KG resolves WHAT to ask. Graph API provides the governed channel to actually ask it."

---

## Comparison 5: Knowledge Graph (Structured) vs. Vector RAG (Unstructured)

| Dimension | Knowledge Graph | Vector RAG |
|-----------|----------------|-----------|
| Data representation | RDF triples: entities, relationships, properties | Vector embeddings: numerical representations of text chunks |
| Strengths | Precise, structured, relationship-aware, no hallucinations for known facts | Flexible natural language access, handles unstructured text well |
| Weaknesses | Cannot be queried directly in natural language | Often overlooks relationships between entities; inconsistent results for same query |
| Best for | Structural traversal: "Which finished goods does this part go into?" | Semantic similarity: "Find documents similar to this description" |
| Multi-hop reasoning | Native — follows graph edges explicitly | Weak — cannot follow structural dependency chains |
| Numeric filtering | Requires SQL for aggregation | Very poor at numeric conditions (filter, aggregate, order) |
| Cross-system entity linking | Native — explicit semantic links between entities from different sources | Weak — cannot explicitly link entities from different sources |
| Hallucination risk | Near-zero for facts encoded in the graph | Moderate — may generate plausible-sounding but wrong answers |
| Combined approach | GraphRAG: NL → vector similarity → KG entity → SPARQL → structured result | GraphRAG: uses vector search to identify KG entities for precise traversal |

**Key insight from conversation:** "Natural language access is not possible with knowledge graphs alone. Knowledge graphs are precise but need a natural language interface layer. Vector RAG is flexible but weak on relationships. GraphRAG combines both."

---

## Comparison 6: GraphRAG vs. Traditional RAG

| Dimension | Traditional RAG | GraphRAG |
|-----------|----------------|---------|
| Data source | Document chunks (PDFs, articles, web pages) | Knowledge graph nodes + relationships |
| Retrieval method | Vector similarity search | Vector similarity → SPARQL query → structured results |
| Relationship awareness | Low — retrieves similar text, not related entities | High — traverses explicit graph relationships |
| Answer accuracy for structured data | Moderate | High — grounded in precise, structured facts |
| Required setup | Embed documents → build vector index | Build KG → embed node descriptions → build vector index |
| Best for | "Find documents about X", "Summarize what this says about Y" | "How are A and B related?", "What does this structural dependency tell us?" |
| Hallucination risk | Moderate to High (for factual questions) | Low (for facts encoded in KG) |
| SAP use | Document grounding in Joule Studio (for policies, guidelines) | KG-based grounding for business process reasoning |

---

## Comparison 7: Metadata (Schema) vs. Transactional Data

| Dimension | Metadata / Schema | Transactional Data |
|-----------|-------------------|--------------------|
| What it is | Structure, meaning, relationships — the "map" | Actual business records — the "territory" |
| Becomes RDF triples? | YES — at metadata ingestion time | NO — never; stays in relational tables |
| Examples | "A_BillingDocumentItem has field NetAmount of type Decimal" | "NetAmount = 4,250,000 EUR for Sales Org 1010 in Q2 2026" |
| Where it lives | SAP HANA Cloud Knowledge Graph Engine (triple store) | S/4HANA relational tables (HANA DB) |
| When accessed | At SPARQL query time (to identify the right API/fields) | At OData query time (live fetch at runtime) |
| Pre-built by SAP? | Yes — for all standard S/4HANA objects | N/A — lives in customer's S/4HANA system |
| Volume (SAP standard) | 452,000 ABAP tables, 80,000 CDS views, 7.3M fields encoded as triples | All of the customer's actual business transactions |

**Key insight from conversation:** "Your actual billing document records (NetAmount = 4,250,000 EUR for Sales Org 1010 in Q2 2026) — this stays in S/4HANA's relational tables. The KG stores the SCHEMA of A_BillingDocumentItem, not the data IN it."

---

## Comparison 8: SPARQL vs. SQL

| Dimension | SPARQL | SQL |
|-----------|--------|-----|
| Data model | RDF graph (subject-predicate-object triples) | Relational (tables, rows, columns) |
| Best for | Structural traversal, relationship following, semantic queries | Aggregation, numeric filtering, ordering, joins on flat data |
| Relationship handling | Native — graph traversal is the primary operation | Via JOINs — complex for deep multi-level hierarchies |
| SAP KG use | Identifies which entities, APIs, fields are relevant | Aggregates numeric values from identified entities |
| HANA interoperability | SPARQL_TABLE() embeds SPARQL inside SQL | SQL_TABLE() embeds SQL inside SPARQL |
| Complexity for SAP devs | Learning curve (new syntax and paradigm) | Familiar to most SAP ABAP/SQL developers |
| Standards body | W3C | ANSI / ISO |
| Division of work in KG | "Which products does work center Z_ASM3 produce?" | "Sum TotalNetAmount for those products by SoldToParty" |

---

## Comparison 9: API Management vs. Direct BTP Destination

| Dimension | Direct BTP Destination (No APIM) | SAP Integration Suite API Management |
|-----------|----------------------------------|---------------------------------------|
| Setup complexity | Low — configure destination in BTP Cockpit | High — full Integration Suite provisioning |
| Governance | Per-destination only | Centralized — who has access to which API |
| Security policies | None | OAuth, API Key, rate limiting, mediation |
| Traffic management | None | Rate limiting, surge protection |
| Analytics | None | Who uses what APIs, to what extent |
| Documentation | Manual | Auto-published via Developer Hub |
| OpenAPI discoverability | Manual spec upload | Centrally governed and published |
| KG for Execution feeding | Manual CSN/OpenAPI mapping required | Automatic via published API specs |
| Recommended for | Prototype / PoC / single use case | Production / multiple agents / enterprise-wide |
| On-premise S/4HANA | Cloud Connector → BTP Destination | Cloud Connector → API Management → BTP Destination |
| Cloud S/4HANA | Direct HTTPS destination | Direct API Provider (Internet type, no Cloud Connector) |

---

## Comparison 10: Transactional Joule Path vs. Analytical Joule Path

| Dimension | Transactional Path | Analytical Path |
|-----------|-------------------|----------------|
| Data source | S/4HANA OData APIs (live transactional data) | SAP Datasphere → SAC Just Ask (analytical models) |
| Answer type | Exact values: "Sales Order 487 has a delivery block" | Aggregated insights: "Total revenue by region for Q2" |
| Requires BDC? | No | No (standalone BTP formation with Datasphere + SAC is sufficient) |
| Live connections supported? | Yes (OData V2/V4) | No — only acquired SAC models or Datasphere analytical views |
| Best for | Order status, delivery tracking, create/update operations | KPIs, trends, comparisons, visualizations, management reports |
| SAC Just Ask requirement | N/A | Data must be indexed in SAC Just Ask + user has Execute privilege |
| Context in open story | N/A | Joule prioritizes model behind the open story for best accuracy |

---

## Comparison 11: Standard SAP APIs vs. Custom Extensions

| Dimension | Standard SAP APIs / CDS Views | Custom Extensions (Z-objects) |
|-----------|-------------------------------|------------------------------|
| KG coverage | Pre-built by SAP — already in triple store | NOT in KG — customer must ingest |
| Triple ingestion required | No — SAP already did it | Yes — explicit metadata extraction → RDB-to-RDF → loading |
| API Management exposure | Makes governed endpoint callable (semantics pre-built) | Both exposure AND triple ingestion required |
| Business process knowledge | Encoded — 50 years of SAP expertise | Must be modeled by customer (ontology development needed) |
| Maintenance | SAP maintains and enriches continuously | Customer responsibility |
| "Follow Your Nose" | Available — discover linked entities organically | Only after custom triples are ingested |
| Risk under API Policy v4/2026 | Published APIs = compliant | Custom CDS views as external APIs = NOT permitted |

---

## Comparison 12: Joule Editions

| Dimension | Joule Base | Joule Studio | Joule for Consultants | Joule for Developers |
|-----------|-----------|-------------|----------------------|---------------------|
| Target persona | All business users | Developers & citizen developers | SAP consultants & functional experts | ABAP developers & technical consultants |
| Core focus | Navigation, help docs, simple transactions | Custom agents, skills, workflow automation | Configuration guidance, SAP best practices, ABAP/CDS code interpretation | Code generation, testing, CDS views, debugging |
| KG-grounded | Yes — out of the box | Yes — plus custom agent context | Yes — plus consultant knowledge base | Yes — plus developer-specific knowledge |
| Skills available | 1,800+ pre-built | All pre-built + custom built | Configuration-focused capabilities | Development-focused capabilities |
| Custom build capability | No | Yes — full Joule Studio access | Limited | Yes — code generation capabilities |

---

## Comparison 13: Published APIs vs. Internal APIs (SAP API Policy v4/2026)

| Dimension | Published APIs | Internal / Private APIs |
|-----------|---------------|------------------------|
| Definition | Listed on SAP Business Accelerator Hub or explicitly in product documentation | Internal OData services, private endpoints, custom CDS views, Z-tables |
| Allowed in production | YES | NO |
| Can feed AI agents | YES (via Joule, BDC, Agent Gateway pathways) | NO |
| Maintenance guarantee | Yes — SAP commits to stability and versioning | No — may change without notice |
| Documentation | Full — SAP Business Accelerator Hub | None or internal only |
| Governance | Full — security, rate limits, versioning | None |
| Under API Policy v4/2026 | Compliant | Non-compliant — risk of throttling or termination |

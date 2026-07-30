# 12 — Book Outline Suggestion

A recommended learning sequence for the future book. This is NOT a chapter list — it is the logical order in which concepts should be introduced so each builds on the previous without leaving the reader lost.

The principle: **introduce the problem, then the solution, then the mechanics, then the practice.**

---

## Part I — The Problem Space: Why Enterprise AI Is Hard

**Concepts to introduce in this order:**

1. **The Promise of Natural Language Business Queries** — What it would mean if you could ask your ERP any question in natural language and get an accurate, grounded answer. Why this is the fundamental goal of SAP Business AI.

2. **Why LLMs Alone Fail for Enterprise Use** — Hallucination, lack of domain-specific knowledge, inability to follow structural dependencies, inconsistent results for the same query. Demonstrate why an LLM without grounding cannot reliably navigate SAP's landscape.

3. **The SAP Landscape Complexity Problem** — 452,000 ABAP tables, 80,000 CDS views, 7.3 million data fields, thousands of APIs across dozens of products. Why "run-away API complexity" is real. Why SAP's semantic IP matters.

4. **The Governance Problem** — Why exposing all APIs, CDS views, and services by default would be dangerous (performance, security, compliance, IP protection). Introduce SAP API Policy v4/2026 as the governance response.

---

## Part II — The Solution: SAP Business AI Platform

**Concepts to introduce in this order:**

5. **SAP BTP as the Substrate** — BTP as the non-negotiable foundation. What it provides (identity, connectivity, runtime, services). Why nothing AI-related works without it.

6. **SAP Joule — The User-Facing AI Layer** — What Joule is, where it lives, how it works as a copilot. Natural language interface, cross-solution awareness, role-based security inheritance. The four Joule editions and who each serves.

7. **The Three-Layer SAP Business AI Platform Model** — Context Layer (BDC + KG + Domain Models), Build Layer (Joule Studio), Governance Layer (AI Agent Hub). How they relate to each other and to BTP.

---

## Part III — The Semantic Foundation: SAP Knowledge Graph

**Concepts to introduce in this order:**

8. **What a Knowledge Graph Is** — RDF triples, subject-predicate-object, why graphs represent relationships better than tables. The "Follow Your Nose" principle. Brief grounding in the W3C standards (RDF, SPARQL, OWL, RDFS).

9. **The Two KG Layers Disambiguated** — SAP HANA Cloud Knowledge Graph Engine (the technical triple store, GA Q1 2025) vs. SAP Knowledge Graph Business AI Layer (the SAP-specific semantic content built on top). Why these are frequently confused and what each actually is.

10. **What the SAP Knowledge Graph Stores — and What It Does Not** — Metadata and semantic relationships vs. transactional data. The critical distinction: the KG is a map, not a territory. What 452,000 tables and 80,000 CDS views actually means in terms of triples.

11. **The Three Sub-Graph Model** — KG for Grounding (ORD, CSN, Data Products), KG for Planning (Scenario Dependencies, Business Process Metadata, Agent Definitions), KG for Execution (OpenAPI Specs, OData Metadata, ODM). What each contains and when each is active.

12. **SAP Business Data Cloud — The Data Layer** — What BDC provides that the KG does not. How they complement each other. What you lose without BDC. The "map + GPS signal" analogy. BDC data products as KG seeds.

13. **Can You Use KG Without BDC?** — The S/4HANA-only path. What works, what doesn't, when it's appropriate. Transactional path vs. analytical path without BDC.

---

## Part IV — The Query Engine: GraphRAG and SPARQL

**Concepts to introduce in this order:**

14. **Traditional RAG — Strengths and Limits** — Vector embeddings, similarity search, document retrieval. Where it excels (unstructured text) and where it fails (structural relationships, cross-entity linking, numeric aggregation).

15. **SPARQL — The Language of Graphs** — What SPARQL is, how it differs from SQL, what it is uniquely good at. The SPARQL + SQL division of work principle. SPARQL_TABLE() and SQL_TABLE() interoperability in HANA Cloud.

16. **GraphRAG — The Combined Approach** — Why neither KG alone nor vector RAG alone is sufficient. The GraphRAG pipeline: NL → text2SPARQL → SPARQL query → KG → structured results → LLM → response. Three types of questions where vector RAG fails and KG is essential.

17. **Triple Generation — When and How** — Metadata ingestion timing (not at query time, not at API publish time). RDB-to-RDF mapping process. What becomes triples (schema/metadata) vs. what does not (transactional data). SAP's pre-built foundation vs. customer responsibility for custom extensions.

---

## Part V — The Execution Layer: OData, CDS Views, and API Architecture

**Concepts to introduce in this order:**

18. **CDS Views — SAP's Semantic Data Interface** — What CDS views are, how they differ from ABAP tables, key S/4HANA standard views for sales (I_BillingDocumentItem, I_SalesOrder, etc.). CSN files as the bridge to the Knowledge Graph.

19. **OData APIs — The Live Data Channel** — OData V2 vs. V4, ABAP RAP, EDMX metadata. The difference between metadata (becomes triples) and data (fetched live at runtime). Key OData query options ($filter, $select, $expand, $apply).

20. **The Governed Access Model — API Management** — Why governance matters. API Provider, API Proxy, Developer Hub. The full setup walkthrough for S/4HANA Cloud Public Edition. What API Management provides that a direct BTP Destination cannot.

21. **Connection Alternatives** — Decision guide: Direct BTP Destination (PoC), Cloud Connector (on-premise), Node.js middleware, API Management (production). When each is appropriate.

22. **SAP Graph API — The Unified Data Layer** — What the Business Data Graph is, how it unifies SAP's fragmented API landscape. OData v4 and GraphQL access patterns with code examples. SAP Graph vs. SAP Knowledge Graph — the definitive disambiguation.

---

## Part VI — The Intelligence Layer: Joule Skills and Agents

**Concepts to introduce in this order:**

23. **Joule Skills — The Atomic Units of Action** — What a skill is, how it differs from an agent, why it is deterministic. The three types of skills (Transactional, Analytical, Workflow). The critical role of the skill description in routing. Pre-built skills (1,800+) vs. custom skills.

24. **Action Projects — Bridging Knowledge to Action** — Why the KG cannot directly invoke APIs. The four reasons direct invocation is impossible. Action Project as the missing bridge. Configuration walkthrough.

25. **BTP Destinations — The Runtime Connection** — What a BTP destination is, required properties for Joule Studio, how it integrates with API Management.

26. **Intent Recognition and Skill Routing** — Dialog Manager, Scenario Catalog, similarity search. Why the skill description IS the routing accuracy. Good vs. poor description examples.

27. **Joule Agents — The Reasoning Orchestrators** — What makes an agent different from a skill. The Reason-to-Act paradigm. Goal, Expertise, Instructions configuration. LLM selection. Human-in-the-loop design pattern.

28. **Multi-Skill Agent Architecture** — Why one skill per API is insufficient for domain coverage. The one agent → multiple skills model. Pre-built SD capabilities vs. custom skill requirements.

---

## Part VII — Implementation: Building a Real Agent

**Concepts to introduce in this order:**

29. **Prerequisites and Environment Setup** — BTP enterprise account, Integration Suite subscription, Joule entitlement, SAP Build, Cloud Identity Services, role assignments.

30. **Identifying the Right Data Objects** — Which CDS views cover which business questions. How to use the SAP Business Accelerator Hub. Transactional vs. analytical scope decision.

31. **Step-by-Step: Enabling API Management for S/4HANA Cloud** — From subscription to API Provider to API Proxy to Developer Hub to BTP Destination. Troubleshooting guide.

32. **Step-by-Step: Building the Joule Skill and Agent in Joule Studio** — Action Project → Skill → Agent walkthrough. Sales revenue agent as the worked example.

33. **Testing, Validating, and Monitoring** — Live simulator in Joule Studio, Request Logs View, end-to-end tracing, SAC Just Ask for analytical validation.

---

## Part VIII — Advanced Topics

**Concepts to introduce in this order:**

34. **Custom Extensions — When Standard Is Not Enough** — Custom CDS views, Z-tables, customer-specific APIs. The triple ingestion process for custom metadata. Ontology development with Protégé. R2RML mapping. Loading via Graph Store API.

35. **Multi-Agent Orchestration** — Teams of agents across business functions. Agent-to-agent communication. Complex scenario: cash collection resolution across Finance, Supply Chain, and Customer Service.

36. **MCP Integration and External Tools** — Model Context Protocol for extending Joule Agents to non-SAP systems. MCP Gateway in SAP Integration Suite. HANA Cloud MCP for long-term agent memory.

37. **Governance in Production** — AI Agent Hub capabilities. SAP API Policy v4/2026 in depth. Authorization, data masking, content filtering, full trace logs. SPARQL privilege management.

38. **SAP API Policy v4/2026 — Implications for AI Architecture** — What the policy means for AI system design. Allowed vs. prohibited access patterns. How to design AI architectures that are compliant from day one.

---

## Appendices (Reference Material, Not Sequential Learning)

A. Complete glossary of terms
B. SAP Knowledge Graph — standard S/4HANA object coverage reference
C. SAP Graph API — key entity and namespace reference
D. Pre-built Joule Skills by SAP module (SD, MM, FI, HR)
E. BTP role collection quick reference for Joule and API Management setup
F. Troubleshooting guide (common errors and resolutions)
G. SAP Business Accelerator Hub — finding the right API
H. SAP Notes required for pre-built Joule capabilities

# 04 — Questions

Every important question raised in the conversation, grouped by theme. Questions are preserved without answers — this document catalogs the questions themselves as organizing frames for the knowledge.

---

## Group 1: Joule Agent Capability and Reasoning

Q1.1 — How will a Joule Agent understand whether it has all the required skills to execute a particular task?

Q1.2 — How will a Joule Agent figure out the steps in a business process?

Q1.3 — What is the fallback behavior when a required skill is missing?

Q1.4 — How does the agent's LLM reasoning combine with SAP business context to guide step sequencing?

Q1.5 — How does the agent decide which tools (skills) to pick up and in what order?

Q1.6 — How does an agent self-correct in real time through reflection when it encounters unexpected obstacles?

Q1.7 — At what point does a Joule Agent request user input vs. proceeding autonomously?

Q1.8 — How does multi-agent orchestration dynamically assemble teams of AI agents across business functions?

---

## Group 2: SAP Knowledge Graph — Nature and Scope

Q2.1 — What is SAP Knowledge Graph — is it just a database capable of storing triples required for defining a knowledge graph, or is it a full ERP data converted into a knowledge graph?

Q2.2 — What are the precise boundaries between the SAP HANA Cloud Knowledge Graph Engine (technical triple store) and the SAP Knowledge Graph Business AI layer?

Q2.3 — What exactly does the SAP Knowledge Graph store — metadata, semantic relationships, or transactional business data?

Q2.4 — How much of S/4HANA's landscape is covered by the pre-built Knowledge Graph — and what is not yet covered?

Q2.5 — How does the SAP Knowledge Graph use RDF-based subject-predicate-object triples to encode enterprise knowledge?

Q2.6 — What does "SAP encodes 50 years of business process expertise" in the Knowledge Graph actually mean at a technical level?

Q2.7 — Is the SAP Knowledge Graph available only on SAP BTP?

---

## Group 3: Knowledge Graph vs. Business Data Cloud

Q3.1 — Can I use the Knowledge Graph (Business AI layer) without SAP BDC?

Q3.2 — What do I lose by not having BDC when using the Knowledge Graph?

Q3.3 — What is the semantic bridge role of the Knowledge Graph between Joule Agents and SAP Business Data Cloud?

Q3.4 — How do BDC data products seed and enrich the Knowledge Graph?

Q3.5 — Why does SAP position BDC and the Knowledge Graph as jointly required under the "Contextualize & Reason" layer?

---

## Group 4: Architecture Without BDC — S/4HANA Only Path

Q4.1 — Can I use the Knowledge Graph alone with S/4HANA data without BDC?

Q4.2 — Can a Joule Agent answer business questions based on S/4HANA CDS views and APIs without BDC?

Q4.3 — What are the exact limitations of the S/4HANA-only path (no BDC)?

Q4.4 — What does a practical architecture look like for Joule Agents connecting directly to S/4HANA via OData APIs and CDS views?

Q4.5 — How do you expose a custom CDS view as an external API for Joule consumption?

Q4.6 — For analytical questions (aggregations, KPIs), what is required in addition to S/4HANA OData APIs?

Q4.7 — Can SAP Datasphere and SAP Analytics Cloud be used without BDC for analytical Joule scenarios?

---

## Group 5: API Management and Governance

Q5.1 — Is SAP Integration Suite API Management absolutely required, or can you work without it?

Q5.2 — What are the alternatives to API Management for connecting Joule to S/4HANA?

Q5.3 — What do you lose by not using API Management?

Q5.4 — How to subscribe to API Management in BTP step by step?

Q5.5 — How to enable API Management with S/4HANA Public Cloud system step by step?

Q5.6 — When configuring an API Provider for S/4HANA Cloud Public Edition, why is no Cloud Connector required?

Q5.7 — What happens if the API Management capability activation fails or does not progress?

Q5.8 — What is the difference between the API Management standalone tile and the Integration Suite capability — and why can they not coexist?

---

## Group 6: Triple Generation and the Ingestion Pipeline

Q6.1 — How does exposing APIs via API Management help the KG Execution sub-graph do proper querying using knowledge from the Knowledge Graph?

Q6.2 — At what point is data from my services converted into triples for SPARQL processing?

Q6.3 — When I expose an API via API Management, is that when the semantics of the API are converted to triples and stored in the database?

Q6.4 — What actually happens at each stage — API Management publishing vs. triple conversion vs. inference?

Q6.5 — What kinds of data become RDF triples, and what kinds do not?

Q6.6 — Since the KG already has knowledge of 452,000 tables and 80,000 CDS views — when and how were those triples generated?

Q6.7 — If my use case does not contain any extensions to standard APIs or standard CDS views, do I need to perform any ingestion at all?

Q6.8 — Who builds the triples for custom CDS views and custom extensions — SAP or the customer?

Q6.9 — What tools can assist with the RDB-to-RDF mapping process (R2RML, Protégé, OpenRefine)?

Q6.10 — How does batch inferencing enrich the Knowledge Graph with inferred triples?

---

## Group 7: Agent-to-API Resolution

Q7.1 — If the Knowledge Graph identifies which API to call, how does the agent know which API is in which skill?

Q7.2 — Why can the agent not directly invoke the API when the KG has already identified which API is relevant?

Q7.3 — What are the four specific reasons why direct KG-to-API invocation is not possible?

Q7.4 — What role does the Action Project play in bridging the semantic layer to the execution layer?

Q7.5 — Why is the skill description so critical to agent routing — what happens with poor descriptions?

Q7.6 — How does the Dialog Manager's similarity search algorithm work in matching user intent to skill descriptions?

---

## Group 8: Scope of a Single Skill

Q8.1 — If all my natural language queries are within the scope of standard APIs and CDS views in SD, what is the need for building Joule Skills?

Q8.2 — If I create a skill for the Sales Order API and create an agent, will it be able to answer ALL questions related to sales order data from that API?

Q8.3 — What does out-of-the-box Joule cover for SD vs. what requires a custom skill?

Q8.4 — How many skills are needed for comprehensive SD (order-to-cash) coverage?

Q8.5 — Which specific SD OData APIs should be exposed first for a Joule SD use case?

Q8.6 — Which SD capabilities are already pre-built by SAP and do not require custom skill development?

---

## Group 9: SAP Graph API

Q9.1 — What is SAP Graph API, and what is the relationship between SAP Graph API and the Knowledge Graph in Business AI?

Q9.2 — What is a Business Data Graph (BDG) in SAP Graph?

Q9.3 — How do you configure SAP Graph as a capability within SAP Integration Suite?

Q9.4 — What is the difference between OData v4 and GraphQL access to the Business Data Graph?

Q9.5 — How does SAP Graph handle the "run-away API complexity" problem across SAP's application portfolio?

Q9.6 — Can SAP Graph be used without API Management? (Answer in conversation: No — SAP API Management must be activated first; Graph requires it mandatorily)

---

## Group 10: Complex Questions and Knowledge Graph Reasoning

Q10.1 — If I ask a complex question, would the Knowledge Graph be able to identify the logic to answer it?

Q10.2 — What are the limits of the Knowledge Graph alone for answering complex questions, and how does GraphRAG fill the gap?

Q10.3 — How does the KG divide work with SQL for complex questions?

Q10.4 — What types of questions require KG (cannot be answered by vector RAG alone)?

Q10.5 — Can this AI assistant (Joule for Consultants) access the SAP Knowledge Graph live at runtime?

Q10.6 — What is the complete GraphRAG pipeline for a real business question in SAP?

---

## Group 11: Governance and IP Protection

Q11.1 — Why does SAP not expose all APIs, CDS views, and services by default, so you can ask any question on the entire ERP data?

Q11.2 — What are the five fundamental reasons SAP maintains a governed access model?

Q11.3 — What is SAP API Policy v4/2026, and what does it specifically prohibit for AI system use?

Q11.4 — What does "only Published APIs are allowed in productive systems" mean practically?

Q11.5 — What is the difference between accessing ERP data vs. accessing SAP's domain know-how and semantic IP?

Q11.6 — What is the layered, governed access architecture SAP provides as an alternative to open access?

---

## Group 12: Authorization and Security

Q12.1 — How does Joule enforce authorization — what guarantees that a user only sees data their role permits?

Q12.2 — What SPARQL-level privileges are required, and who must grant them?

Q12.3 — How does Joule's role-based access integrate with S/4HANA authorization objects and business catalogs?

Q12.4 — For Joule within SAP S/4HANA Cloud Public Edition — what additional entitlement or authorization is required?

# Knowledge Copilots

## Description

Knowledge copilots use generative AI (GenAI) to unlock the vast stores of operational knowledge trapped in documents, manuals, incident reports, and the minds of experienced workers. In steel and mining, where operations generate decades of technical documentation and tribal knowledge, GenAI copilots can dramatically accelerate troubleshooting, training, and decision-making.

Key sub-domains include:

- **Maintenance troubleshooting assistant** — RAG-based system over equipment manuals, maintenance histories, and incident reports that guides technicians through diagnosis and repair
- **"Ask the Plant" interface** — Natural language query interface over process data, SOPs, and engineering documentation that enables operators and engineers to ask questions and get contextualised answers
- **Shift handover automation** — AI-generated shift summaries that compile production data, quality deviations, equipment issues, and safety observations into structured handover reports
- **Agentic workflows** — Multi-step AI agents that can retrieve information, query databases, generate reports, and initiate actions across multiple systems

---

## AI Techniques

| Technique                                | Application                                                                                                    | Maturity               |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------- |
| **Retrieval-Augmented Generation (RAG)** | Ground LLM responses in factual content from manuals, SOPs, and incident histories                             | Production-grade       |
| **Multi-modal LLMs**                     | Process images (diagrams, photos of equipment condition) alongside text for richer assistance                  | Emerging in production |
| **Agentic AI**                           | Chain multiple tools (database queries, document retrieval, calculations) to answer complex questions          | Rapidly emerging       |
| **Knowledge graph construction**         | Build structured relationships between equipment, failure modes, and corrective actions from unstructured text | Growing adoption       |
| **Fine-tuning / domain adaptation**      | Adapt foundation models to metallurgical terminology and operational context                                   | Production-grade       |
| **Voice interfaces**                     | Hands-free interaction for maintenance technicians working with equipment                                      | Growing adoption       |

!!! info "RAG vs Fine-Tuning"
RAG (retrieving relevant documents and including them in the prompt) is the preferred approach for operational copilots because it is auditable (you can see which documents the answer came from), updatable (new documents are immediately available), and does not require expensive model retraining. Fine-tuning is useful for adapting to domain-specific terminology but should complement, not replace, RAG.

---

## Data Requirements & Sensors

| Data Type                      | Sources                               | Volume                        | Notes                                          |
| ------------------------------ | ------------------------------------- | ----------------------------- | ---------------------------------------------- |
| Equipment manuals              | OEM documentation, internal SOPs      | Thousands of documents        | PDFs, often scanned; OCR may be required       |
| Maintenance work orders        | EAM/CMMS (Maximo, SAP PM)             | Millions of records           | Free-text descriptions are the richest source  |
| Incident/investigation reports | Safety and quality management systems | Thousands of reports          | Root cause analyses, corrective actions        |
| Process SOPs                   | Quality management system             | Hundreds of procedures        | Step-by-step operating procedures              |
| Engineering drawings           | CAD systems, document management      | Tens of thousands             | P&IDs, electrical schematics, layouts          |
| Process data                   | Historians, L2 systems                | Time-series data              | For "Ask the Plant" queries; requires data API |
| Training materials             | LMS, internal wikis                   | Hundreds of courses/documents | Onboarding and upskilling content              |

!!! warning "Document Quality Challenge"
Many industrial documents are scanned PDFs, handwritten logs, or legacy formats. High-quality OCR and document preprocessing are essential prerequisites for RAG. Budget 30-50% of the project effort on document ingestion and cleaning.

---

## What Competitors Are Doing

### POSCO — Agentee Platform + AWS PLC Co-Pilot

POSCO has developed the **Agentee** agentic AI platform and partnered with AWS to create a **PLC Co-Pilot** that assists engineers in programming and troubleshooting PLCs. The target is **30%+ productivity improvement** for engineering and maintenance tasks. POSCO views GenAI as a strategic capability multiplier across all operations.

### Tata Steel — Enterprise GenAI

Tata Steel has deployed enterprise-scale GenAI for **maintenance troubleshooting**, where technicians query a knowledge base of historical repairs, OEM manuals, and expert procedures. The system provides step-by-step guidance with references to source documents, reducing time to diagnose and repair equipment issues.

### Sandvik — Manufacturing Copilot

Sandvik's Manufacturing Copilot has demonstrated approximately **30% productivity improvement** in manufacturing operations by assisting operators and engineers with real-time guidance, procedure retrieval, and data analysis. The system integrates with shop-floor systems to provide contextualised recommendations.

### Textron Aviation — Maintenance Assistant

Textron Aviation's GenAI maintenance assistant reduced the time to find relevant maintenance information from **20 minutes to 1-2 minutes** — a 10-20x improvement. While this is an aerospace example, the same approach applies directly to steel and mining maintenance.

---

## Current State at OYAK

| Capability                           | Status                                   | Gap                                        |
| ------------------------------------ | ---------------------------------------- | ------------------------------------------ |
| GenAI office pilots (Is'te Donusum)  | Launched for office productivity         | Not extended to operational/plant contexts |
| Knowledge Management System          | Refreshed 2023                           | Not AI-enabled; no semantic search or RAG  |
| Operational GenAI                    | Not deployed                             | No maintenance copilot, no "Ask the Plant" |
| 60+ years of metallurgical knowledge | Locked in documents and retiring experts | Not digitised or made searchable by AI     |
| Data literacy training               | Underway                                 | No AI-assisted learning tools              |

!!! warning "Knowledge Drain Risk"
OYAK's steel operations have 60+ years of accumulated metallurgical knowledge. As experienced engineers and operators retire, this knowledge is lost. A GenAI copilot trained on this institutional knowledge is not just a productivity tool — it is a knowledge preservation strategy.

---

## Implementation Challenges

1. **Document ingestion at scale** — Thousands of documents in Turkish, English, and German, in various formats (PDF, scanned, handwritten); systematic digitisation and preprocessing is required
2. **Hallucination risk in safety-critical contexts** — LLMs can generate plausible but incorrect information; in maintenance and process control, this can be dangerous. Strict grounding in source documents and human-in-the-loop validation are essential
3. **Language and terminology** — Operational documents use specialised metallurgical and engineering terminology in Turkish; the LLM must handle domain-specific Turkish accurately
4. **Integration with operational systems** — A useful copilot must connect to historians, EAM, and MES — not just documents. This requires API development and data access governance
5. **User adoption** — Shift operators and maintenance technicians need intuitive, possibly voice-based interfaces; desktop-only deployments will fail on the shop floor
6. **Data governance and security** — Operational knowledge is commercially sensitive; access controls, audit trails, and data residency requirements must be addressed

---

## Expected KPIs

| KPI                           | Baseline                    | Target             | Benchmark                                    |
| ----------------------------- | --------------------------- | ------------------ | -------------------------------------------- |
| Mean time to repair (MTTR)    | Current hours               | 20-30% reduction   | Textron: 10-20x faster information retrieval |
| First-time fix rate           | Current %                   | 15-25% improvement | —                                            |
| Training time for new hires   | Current months              | 30-50% reduction   | Sandvik: ~30% productivity                   |
| Procedural compliance         | Current audit results       | 20%+ improvement   | —                                            |
| Knowledge retrieval time      | 20+ minutes (manual search) | 1-2 minutes        | Textron: 20min to 1-2min                     |
| Expert consultation frequency | Current requests/month      | 50% reduction      | —                                            |

---

## Microsoft Technology Mapping

| Component               | Azure Service                      | Role                                                              |
| ----------------------- | ---------------------------------- | ----------------------------------------------------------------- |
| Foundation model        | **Azure OpenAI Service**           | GPT-4o/GPT-4.1 for generation; embeddings for semantic search     |
| RAG orchestration       | **Azure AI Search**                | Vector + keyword hybrid search over document corpus               |
| Copilot development     | **Copilot Studio**                 | Low-code copilot builder for business users; plugin architecture  |
| Office integration      | **Microsoft 365 Copilot**          | Extend GenAI to email, Teams, SharePoint for office workflows     |
| Document processing     | **Azure AI Document Intelligence** | OCR, layout analysis, table extraction from scanned documents     |
| Data platform           | **Microsoft Fabric**               | Unified data access for process historians, EAM, and quality data |
| Voice interface         | **Azure AI Speech**                | Speech-to-text for hands-free maintenance assistance              |
| Security and governance | **Microsoft Entra ID + Purview**   | Access control, audit logging, data classification                |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                                                                          | Expected Impact                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | Maintenance troubleshooting copilot for top 50 critical equipment types (RAG over manuals + work orders)            | 20% MTTR reduction; 10x faster information retrieval                         |
| :material-chart-line: **Scale Win** (6-18 months)            | "Ask the Plant" interface integrating process data, documents, and quality records; shift handover automation       | 30% productivity improvement for engineers; 50% reduction in handover errors |
| :material-rocket-launch: **Transformational** (18-36 months) | Agentic copilot that can query systems, run calculations, generate reports, and initiate workflows across the plant | Self-service analytics; democratised access to 60+ years of knowledge        |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Which Knowledge to Unlock First?"
OYAK has thousands of documents across maintenance manuals, SOPs, incident reports, and metallurgical procedures. Which knowledge domain would deliver the most value if made instantly searchable via a GenAI copilot? Maintenance? Process troubleshooting? Safety?

!!! question "Discussion 2: From Office to Shop Floor"
The Is'te Donusum GenAI pilots target office productivity. What would it take to extend GenAI to the shop floor — where maintenance technicians need hands-free, Turkish-language assistance while working on equipment? What interface and device would work?

!!! question "Discussion 3: Preserving Retiring Expertise"
Experienced engineers and operators at Erdemir and Isdemir carry decades of tacit knowledge. Could a structured knowledge capture programme — where experts record their decision-making processes, troubleshooting approaches, and operational insights — create a lasting knowledge base for the GenAI copilot?

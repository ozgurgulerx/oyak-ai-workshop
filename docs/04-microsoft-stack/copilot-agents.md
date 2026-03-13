# Copilot, Agents & GenAI for Manufacturing

## The Stack

Microsoft's AI offering for manufacturing spans four layers, from general-purpose productivity to custom industrial intelligence:

```
┌─────────────────────────────────────────────┐
│  Custom Multi-Agent Systems                  │
│  (Azure AI Foundry, custom orchestration)    │
├─────────────────────────────────────────────┤
│  Copilot Studio                              │
│  (Custom copilots & agents for workflows)    │
├─────────────────────────────────────────────┤
│  Azure OpenAI Service                        │
│  (Foundation models, RAG, document intel.)   │
├─────────────────────────────────────────────┤
│  M365 Copilot                                │
│  (Office productivity, meetings, documents)  │
└─────────────────────────────────────────────┘
```

---

## M365 Copilot: Office Productivity

The broadest, lowest-barrier entry point. M365 Copilot provides:

- **Meeting summaries**: Automatic capture of decisions and action items
- **Document creation**: Draft reports, presentations, and analyses from prompts
- **Excel analysis**: Natural language queries over spreadsheet data
- **Email management**: Summarise threads, draft responses

!!! info "OYAK Is Already Piloting This"

    OYAK's "AI in Office Programs" initiative is already exploring M365 Copilot for general productivity. This is the right starting point --- it builds organisational familiarity with AI-assisted work before moving to industrial-specific applications.

---

## Copilot Studio: Custom Workflow Agents

Copilot Studio is a low-code platform for building **custom copilots and agents** tied to specific business workflows. For manufacturing, relevant patterns include:

- **Maintenance troubleshooting**: Agent that searches technical documentation, maintenance history, and known-issue databases to guide technicians through diagnosis
- **Shift handover**: Agent that compiles production data, open issues, and pending actions into a structured handover report
- **Quality investigation**: Agent that correlates defect observations with process parameters, raw material properties, and recent equipment events

These agents can be deployed into Teams, SharePoint, or custom applications.

---

## Azure OpenAI Service: Foundation Models

Azure OpenAI provides the foundation models (GPT-4o, GPT-4.1, o3/o4-mini) that power industrial RAG, knowledge search, and document intelligence:

- **Industrial RAG**: Index technical manuals, SOPs, metallurgical standards, and R&D papers. Let engineers query them in natural language.
- **Knowledge Search**: Combine Azure OpenAI with Azure AI Search for hybrid (vector + keyword) search over large document corpora.
- **Document Intelligence**: Extract structured data from PDFs, scanned documents, inspection reports, and lab certificates.

---

## Agent Patterns for Manufacturing

The emerging pattern in Microsoft's manufacturing narrative is **agentic operations** --- AI that goes beyond answering questions to coordinating actions:

!!! note "The Agentic Pattern"

    Agents work alongside human teams. They can:

    - **Open tickets** in maintenance management systems
    - **Fetch historian trends** for relevant equipment and time windows
    - **Propose next actions** based on documented procedures and historical patterns
    - **Escalate** when conditions exceed their confidence or authority boundaries

    All actions are **bounded by safety-confirmed procedures**. Agents do not take autonomous control of physical processes --- they propose, and humans approve.

---

## Manufacturing Use Cases: Evidence from Reference Cases

| Company                                 | Use Case                              | Technology                          | Result                                                                                 |
| --------------------------------------- | ------------------------------------- | ----------------------------------- | -------------------------------------------------------------------------------------- |
| **Textron Aviation**                    | Maintenance troubleshooting assistant | Azure OpenAI, 60,000+ pages indexed | Troubleshooting time: **20 min to 1-2 min**. Used daily by technicians.                |
| **Sandvik**                             | Manufacturing Copilot across brands   | Azure OpenAI + Azure AI Search      | **~30% productivity gains**. Rolled out across multiple Sandvik brands.                |
| **HARTING**                             | Engineering configuration assistant   | Azure OpenAI + Siemens NX/Simcenter | Configuration time: **weeks to minutes** (~95% reduction).                             |
| **POSCO** (via AWS, pattern applicable) | PLC code generation                   | LLM-assisted PLC programming        | Demonstrates the pattern of AI-assisted automation engineering.                        |
| **KUKA**                                | Robot programming copilot             | Azure AI Foundry                    | **80% faster** robot programming. Workforce enablement for less experienced operators. |

---

## OYAK Relevance: The Knowledge Unlock

OYAK sits on a massive, underutilised knowledge base:

- **60+ years** of metallurgical expertise
- **583 steel grades** with associated process recipes
- **55+ active R&D projects**
- **90+ published papers** and technical reports
- Decades of operational logs, maintenance records, and quality data

!!! tip "The 'Ask the Plant' System"

    Almost all of this knowledge is **locked in documents, spreadsheets, and people's heads**. A RAG-based system --- built on Azure OpenAI and Azure AI Search --- could provide natural language access to this institutional knowledge.

    Imagine a shift supervisor asking:

    > "What were the optimal casting parameters the last time we ran Grade X on Caster 2 with scrap mix Y?"

    And getting a sourced, referenced answer in seconds instead of calling a retired metallurgist or digging through archived reports.

This is not speculative. Textron and Sandvik are running exactly this pattern in production today.

---

## Governance: Responsible AI

Microsoft provides a responsible AI framework that covers:

- **Content filtering**: Prevent generation of harmful or inappropriate content
- **Grounding**: Ensure AI responses are based on provided sources, not hallucination
- **Transparency**: Users know when they are interacting with AI and can see source citations
- **Human oversight**: Critical decisions require human approval, especially in safety-relevant contexts

!!! info "OYAK Is Forming Responsible AI Principles"

    OYAK is already developing its own responsible AI principles. These should be aligned with Microsoft's framework and extended with industry-specific considerations:

    - Safety-critical process decisions must have human confirmation
    - AI recommendations for metallurgical processes must cite source evidence
    - Model outputs affecting product quality must be auditable
    - OT system interactions must go through established change management

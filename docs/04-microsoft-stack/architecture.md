# Microsoft Manufacturing Architecture

## The 4-Layer Stack

Microsoft's manufacturing architecture is best understood as a four-layer stack, with security and governance as a cross-cutting concern, and a partner ecosystem providing domain depth.

```
┌─────────────────────────────────────────────────────────────────┐
│  Layer 4: Business / Process Experiences                        │
│  Dynamics 365 · Teams · M365 Copilot                            │
│  "Where work happens" — frontline collaboration & decisioning   │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3: Knowledge / AI Layer                                  │
│  Azure AI Foundry · Azure OpenAI · Azure AI Search              │
│  Copilot Studio · Agent Templates · Multi-Agent Systems         │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2: Unified Data Foundation                               │
│  Microsoft Fabric · OneLake                                     │
│  OT streams + MES/ERP → governed lakehouse                      │
├─────────────────────────────────────────────────────────────────┤
│  Layer 1: Edge Data Plane                                       │
│  Azure IoT Operations (Arc-enabled K8s)                         │
│  MQTT broker · OPC UA · Data flows · Operations Experience      │
└─────────────────────────────────────────────────────────────────┘

  Cross-cutting: Security & Governance
  Defender for IoT · Zero Trust (Entra) · OT device discovery

  Partner Ecosystem:
  Siemens · PTC · Accenture/Avanade · Sight Machine · Litmus · AVEVA · Autodesk
```

---

## Layer 1: Edge Data Plane

**Azure IoT Operations** runs on Arc-enabled Kubernetes at the plant edge.

| Component             | Role                                                      |
| --------------------- | --------------------------------------------------------- |
| MQTT Broker           | Edge-native messaging for OT device communication         |
| OPC UA Connectors     | Connect to PLCs, SCADA, historians via Akri connectors    |
| Data Flows            | Transform and contextualise data before sending to cloud  |
| Operations Experience | OT-facing UI for monitoring and managing edge deployments |

**Key property**: Consistent deployment across sites. The same configuration can be applied to Erdemir, Isdemir, Ermaden, and Ersem with site-specific parameterisation.

---

## Layer 2: Unified Data Foundation

**Microsoft Fabric + OneLake** provide a single governed data platform.

- **Ingest**: OT streams, MES transaction data, ERP extracts all land in OneLake
- **Enrich**: Apply ISA-95 context models to give raw data operational meaning
- **Reuse**: One copy of data serves analytics, AI, reporting, and operational dashboards
- **Outcome**: Reduces time-to-insight for production supervisors; enables repeatable factory-domain data projects

---

## Layer 3: Knowledge / AI Layer

**Azure AI Foundry, Azure OpenAI, Azure AI Search, Copilot Studio** provide the intelligence substrate.

The dominant pattern across Microsoft's manufacturing materials:

!!! note "The Pattern"

    Start with **natural language access to industrial knowledge** --- let engineers and supervisors ask questions of their data and documents. Then extend to **agents that propose and trigger actions**, bounded by safety-confirmed procedures.

This layer includes:

- **Azure AI Foundry**: Model management, prompt engineering, evaluation, deployment
- **Azure OpenAI Service**: Foundation models (GPT-4o, GPT-4.1, o3/o4-mini) for industrial RAG and reasoning
- **Azure AI Search**: Vector and hybrid search over technical documents, procedures, and operational data
- **Copilot Studio**: Low-code agent builder for specific workflows
- **Agent templates**: Pre-built patterns for maintenance troubleshooting, quality investigation, shift handover
- **Custom multi-agent systems**: For complex orchestration scenarios

---

## Layer 4: Business / Process Experiences

**Dynamics 365, Teams, M365 Copilot** are where operational work happens.

- **Dynamics 365 Supply Chain Management**: Demand planning, inventory optimisation, warehouse operations
- **Dynamics 365 Field Service**: Technician scheduling, remote assist, knowledge-driven resolution
- **Microsoft Teams**: Frontline worker communication, shift handover, incident escalation
- **M365 Copilot**: Meeting summaries, document creation, data analysis in Excel/PowerPoint

!!! info "Teams as the Agentic Surface"

    Multiple Microsoft narratives call out **Teams** as the primary surface where agentic insights land. An agent that detects an anomaly, opens a ticket, and proposes a corrective action delivers its output into a Teams channel --- where the responsible engineer can review, approve, or override.

---

## Cross-Cutting: Security & Governance

This is not optional. It is a **gating constraint** for industrial environments.

| Capability                      | Purpose                                                                |
| ------------------------------- | ---------------------------------------------------------------------- |
| **Microsoft Defender for IoT**  | OT device discovery, vulnerability assessment, threat detection        |
| **Zero Trust Identity (Entra)** | Identity-based access control across IT and OT boundaries              |
| **OT Device Visibility**        | Automated inventory and risk assessment of connected industrial assets |

Industrial organisations cannot deploy cloud-connected AI at the edge without addressing OT security first. Microsoft positions Defender for IoT as the prerequisite, not an add-on.

---

## Partner Ecosystem

Microsoft deliberately does not build MES, PLM, or SCADA replacements. Domain depth comes from partners:

| Partner                 | Contribution                                                       |
| ----------------------- | ------------------------------------------------------------------ |
| **Siemens**             | Industrial Copilot, Teamcenter/NX integration, process automation  |
| **PTC**                 | Codebeamer ALM, ThingWorx IoT, Windchill PLM                       |
| **Accenture / Avanade** | Implementation services, Fabric deployments, industry accelerators |
| **Sight Machine**       | Manufacturing data platform, OEE analytics, quality correlation    |
| **Litmus**              | Edge data ingestion, OT protocol connectivity                      |
| **AVEVA**               | Process industry operations, PI System integration                 |
| **Autodesk**            | Design and engineering collaboration                               |

Partners provide ingestion connectors, MES/PLM depth, digital thread execution, and packaged copilots/agents. Microsoft provides the platform primitives they build on.

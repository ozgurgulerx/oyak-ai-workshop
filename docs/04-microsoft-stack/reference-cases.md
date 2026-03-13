# Microsoft Reference Cases for Heavy Industry

## EMSTEEL (Steel / Building Materials, UAE)

- **Industry**: Steel and building materials manufacturing
- **Pattern**: Microsoft Fabric for OT/IT and security data unification
- **Protocols**: OPC UA, MQTT for plant-floor connectivity
- **Use cases**: Predictive maintenance, asset monitoring, operational visibility
- **Scope**: Pilot deployed in a bounded production area; scaling to **11 factories by end of FY26**
- **Relevance to OYAK**: The closest public analogue --- heavy industry, multi-site, OT/IT convergence as the foundational challenge. EMSTEEL's phased approach (bounded pilot, then scale) is the pattern OYAK should study.

---

## Bridgestone (Tire Manufacturing)

- **Industry**: Tire and rubber manufacturing
- **Pattern**: Microsoft Fabric deployed with Avanade as implementation partner
- **Use cases**: Correlate downtime and rate loss data with production cycle data
- **Outcome**: Cross-plant insight scaling --- patterns identified at one factory can be systematically applied to others
- **Relevance to OYAK**: Multi-plant analytics is directly applicable to Erdemir/Isdemir. The Avanade partnership model (system integrator bringing Fabric expertise) is a delivery pattern OYAK should consider.

---

## Sandvik (Engineering / Industrial Tools)

- **Industry**: Engineering, mining, and cutting tools
- **Pattern**: Manufacturing Copilot using Azure OpenAI + Azure AI Search
- **Outcome**: **~30% productivity gains** in targeted workflows
- **Scope**: Rolled out across multiple Sandvik brands, not just a single-site pilot
- **Relevance to OYAK**: Demonstrates that RAG-based manufacturing copilots deliver measurable value at scale. The multi-brand rollout parallels OYAK's multi-company structure (Erdemir, Isdemir, Ermaden).

---

## Textron Aviation (Aerospace)

- **Industry**: Aviation manufacturing and maintenance
- **Pattern**: Maintenance troubleshooting assistant using Azure OpenAI
- **Data scope**: **60,000+ pages** of technical documentation indexed
- **Outcome**: Troubleshooting time reduced from **20 minutes to 1-2 minutes**
- **Adoption**: Used **daily by technicians** --- not a demo, a production tool
- **Relevance to OYAK**: The strongest evidence that industrial RAG works in practice. OYAK's metallurgical knowledge base (583 steel grades, decades of process recipes) is a natural fit for this pattern.

---

## Volkswagen (Automotive)

- **Industry**: Automotive manufacturing
- **Pattern**: Microsoft Copilot integrated with PTC Codebeamer for application lifecycle management (ALM) and requirements engineering
- **Outcome**: Engineering efficiency improvement in requirements management and traceability
- **Relevance to OYAK**: Demonstrates the Microsoft + PTC partnership in practice. Relevant if OYAK adopts PLM/ALM tooling for engineering process management.

---

## HARTING (Electronic Connectors)

- **Industry**: Electronic and industrial connector manufacturing
- **Pattern**: AI assistant built on Azure OpenAI, integrated with Siemens NX and Simcenter
- **Outcome**: Configuration time reduced by **~95%** --- from **weeks to minutes**
- **Relevance to OYAK**: Shows the power of combining Azure AI with engineering tools (Siemens NX). If OYAK's R&D and product engineering teams use Siemens tools, this pattern is directly transferable.

---

## KUKA (Industrial Robotics)

- **Industry**: Industrial robotics and automation
- **Pattern**: iiQWorks.Copilot built on Azure AI Foundry
- **Outcome**: **80% faster** robot programming
- **Impact**: Workforce enablement --- less experienced operators can programme robots that previously required specialist knowledge
- **Relevance to OYAK**: Addresses the skills gap problem. If OYAK deploys industrial robots (e.g., in rolling mill handling or quality inspection), AI-assisted programming reduces dependency on scarce robotics specialists.

---

## Siemens Industrial Copilot

- **Industry**: Cross-industry industrial automation
- **Pattern**: Industrial Copilot platform underpinned by Azure OpenAI
- **Adoption**: **100+ companies** in various stages of deployment
- **Notable**: thyssenkrupp Automation Engineering planned for 2025 deployment
- **Relevance to OYAK**: thyssenkrupp is a steel industry peer. Their adoption of Siemens Industrial Copilot for automation engineering is directly relevant to OYAK's automation teams.

---

## Mars (Consumer Goods / Food Manufacturing)

- **Industry**: Food and consumer goods manufacturing
- **Pattern**: Microsoft Defender for IoT for OT device discovery and security governance
- **Integration**: ServiceNow CMDB integration for asset management
- **Outcome**: Complete visibility into OT device landscape; governance of industrial network security
- **Relevance to OYAK**: OT security is a prerequisite for any cloud-connected industrial AI deployment. Mars demonstrates the "security first" approach --- discover and govern OT assets before connecting them to cloud services.

---

## Pattern Summary

| Company         | Pattern                     | Microsoft Technology      | Maturity                 | Relevance to OYAK                                   |
| --------------- | --------------------------- | ------------------------- | ------------------------ | --------------------------------------------------- |
| **EMSTEEL**     | OT/IT data unification      | Fabric, IoT Operations    | Scaling (11 sites)       | **Very High** --- steel, multi-site, same challenge |
| **Bridgestone** | Cross-plant analytics       | Fabric + Avanade          | Production               | **High** --- multi-plant insight pattern            |
| **Sandvik**     | Manufacturing Copilot       | Azure OpenAI + AI Search  | Production (multi-brand) | **High** --- RAG at scale across divisions          |
| **Textron**     | Maintenance assistant       | Azure OpenAI              | Production (daily use)   | **Very High** --- industrial RAG, proven adoption   |
| **Volkswagen**  | Engineering ALM copilot     | Copilot + PTC Codebeamer  | Production               | **Medium** --- relevant if PLM adopted              |
| **HARTING**     | Engineering configuration   | Azure OpenAI + Siemens NX | Production               | **Medium** --- relevant for R&D/engineering         |
| **KUKA**        | Robot programming copilot   | Azure AI Foundry          | Production               | **Medium** --- relevant for automation              |
| **Siemens**     | Industrial Copilot platform | Azure OpenAI              | Scaling (100+ companies) | **High** --- thyssenkrupp = steel peer              |
| **Mars**        | OT security governance      | Defender for IoT          | Production               | **High** --- prerequisite for all OT-cloud work     |

!!! tip "Key Takeaway"

    The strongest references for OYAK are **EMSTEEL** (same industry, same challenge, same platform) and **Textron** (proof that industrial RAG delivers daily value). These two cases should anchor any Microsoft engagement discussion.

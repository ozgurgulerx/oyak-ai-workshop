# Executive Summary

Synthesised findings from 12 research documents covering global industry benchmarks, OYAK's current AI maturity, and the transformation opportunity ahead.

---

## Industry Reality

Only **5-6% of industrial companies** capture enterprise-wide AI value — a consistent finding across McKinsey, BCG, Deloitte, and WEF analyses. But the leaders who do are compounding their advantage at a pace that makes catch-up progressively harder.

### Global Leaders Setting the Benchmark

| Company           | Headline Achievement                                                  |
| ----------------- | --------------------------------------------------------------------- |
| **Tata Steel**    | ~600 AI models in production; $2B cumulative EBITDA impact            |
| **POSCO**         | AI blast furnace control designated a Korean National Core Technology |
| **Vale**          | 90+ autonomous haul trucks; zero-accident record in autonomous fleet  |
| **ArcelorMittal** | Centralised AI platform across 50+ plants                             |
| **thyssenkrupp**  | Digital twins for continuous casting optimisation                     |

### Maturity Tiers Across the Industry

!!! note "What is table stakes vs. what is emerging"

    **Table stakes now** (must-have to compete):

    - Predictive maintenance on critical rotating equipment
    - Surface defect detection via computer vision
    - Unified data platform / data lake
    - Production scheduling optimisation

    **Becoming table stakes** (leaders have, fast followers building):

    - Integrated remote operations centres
    - Enterprise AI/ML platforms with MLOps
    - Energy and emissions optimisation AI

    **Overhyped — not yet proven at scale**:

    - GenAI for core operational processes (no steelmaker has scaled this)
    - Fully autonomous steelworks
    - Quantum computing for materials science

---

## OYAK Maden Metalurji Position

**Group AI maturity: ~2.0-2.5 out of 5** — "Scaling foundations; selectively live in quality; moving into decision intelligence."

### Subsidiary-by-Subsidiary Assessment

| Subsidiary              | Maturity  | Key Highlights                                                                                              |
| ----------------------- | --------- | ----------------------------------------------------------------------------------------------------------- |
| **Erdemir**             | 3.0/5     | Cognex/ISRA/Danieli CV live; SAP S/4HANA on Azure (award-winning); Advanced Data Analytics Program launched |
| **Isdemir**             | 2.5/5     | AI surface defect detection live since 2020; robot crane testing; BFXpert Level 2 automation                |
| **Ermaden**             | 1.0/5     | Digital Center Project only; massive mining AI whitespace                                                   |
| **Ersem**               | 2.5/5     | Award-winning unmanned crane operation; SAP MII live                                                        |
| **Erdemir Muhendislik** | 1.5-2.0/5 | Automation enabler for the group; no AI capabilities yet                                                    |

!!! tip "Proof of institutional DNA"
**OYAK Cimento** (the group's cement business) achieved **$39M in savings** using DataRobot AI. This is critical evidence: OYAK's institutional culture _can_ execute industrial AI at scale. The capability gap in Maden Metalurji is not cultural — it is structural.

---

## What's Missing — The Opportunity

The gap between OYAK's current state and global best practice defines the transformation opportunity:

- **No unified data platform / data lake** — Data sits in siloed historians, SAP, and local databases with no governed integration layer
- **No ML operations capability** — No model registry, no retraining pipelines, no data science team at group level
- **No digital twins** — For any major process (blast furnace, BOF, continuous caster, rolling mill)
- **No predictive maintenance at scale** — Condition monitoring sensors exist; predictive models do not
- **No energy optimisation AI** — Despite the $3.2B green transformation investment (EAF/DRI transition)
- **No AI Center of Excellence** — No centralised team to govern standards, share models, or build reusable capabilities across subsidiaries

!!! warning "The cost of inaction"
Each of these gaps represents value that global competitors are already capturing. Tata Steel's $2B EBITDA impact did not come from a single project — it came from building the platform and organisation that let them deploy 600 models. The platform _is_ the competitive advantage.

---

## The 3-Year Transformation Arc

### Year 1 — Foundations

- Stand up a **unified data platform** (Azure Fabric) connecting SAP, historians, and quality systems
- Deploy **predictive maintenance** on the highest-value critical equipment (casters, rolling mills, blast furnace cooling)
- Scale **quality AI** (CV defect detection) to the highest-value production lines
- Establish an **AI Center of Excellence** with cross-subsidiary governance

### Year 2 — Optimisation

- **Production scheduling and planning optimisation** integrated with SAP
- **Digital twins** for blast furnace, BOF, and continuous casting
- **GenAI pilots** for engineering documentation, maintenance work orders, and knowledge management
- **Energy optimisation AI** aligned with green transformation timeline

### Year 3 — Enterprise Scale

- **Enterprise-wide AI scaling** — models and capabilities shared across all subsidiaries
- **EAF/DRI-native AI** built into the new green steel assets from commissioning
- **Operational copilots** for control room operators, maintenance engineers, and planners
- **Cross-plant optimisation** — group-level production and logistics intelligence

---

## Microsoft Platform Fit

OYAK's existing technology foundations create a natural alignment with the Microsoft stack:

| Layer                     | Microsoft Solution        | OYAK Connection                                                        |
| ------------------------- | ------------------------- | ---------------------------------------------------------------------- |
| **Data Platform**         | Microsoft Fabric          | Unifies SAP, historian, and quality data into a governed lakehouse     |
| **ERP Integration**       | SAP RISE on Azure         | Already live — Azure is already in the foundation                      |
| **Enterprise AI**         | Microsoft Copilot         | Enterprise-wide GenAI for knowledge workers and engineers              |
| **Production AI**         | Azure ML + Azure IoT      | Model training, deployment, and edge inference for shop floor AI       |
| **Process Simulation**    | Azure Digital Twins       | Digital twins for blast furnace, caster, and rolling mill optimisation |
| **Security & Governance** | Microsoft Entra + Purview | Identity, access, and data governance across the AI estate             |

!!! tip "Build on what exists"
The SAP S/4HANA migration to Azure is not just an ERP project — it is the anchor for OYAK's entire AI data strategy. Every AI use case in this kit is designed to build on the Azure foundation that is already in place.

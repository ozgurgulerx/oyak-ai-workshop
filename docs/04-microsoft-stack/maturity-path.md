# The Maturity Path: From Fragmented to Scale

## Microsoft's 6-Stage Model

Reconstructed from Microsoft's 2024-2026 manufacturing materials, the maturity journey follows six stages. Each stage builds on the previous one --- skipping stages leads to fragile deployments.

---

### Stage 1: Fragmented Baseline

**Where most manufacturers start.**

- Siloed OT and IT systems with no integration
- Manual workflows for data collection, reporting, and analysis
- Weak real-time visibility into production status
- Skills shortages --- tribal knowledge concentrated in a few experienced individuals
- Reactive maintenance (fix it when it breaks)
- Quality issues detected late, root cause analysis is slow and manual

---

### Stage 2: Foundation Build

**Connect edge-to-cloud data flows. Unify into a governed platform.**

- Deploy Azure IoT Operations at the edge to connect plant-floor systems
- Ingest OT data, MES data, and ERP data into Microsoft Fabric / OneLake
- Establish data governance: who owns what, access policies, quality standards
- Build the first cross-system dashboards and reports

!!! warning "The First Hard Gate"

    This is the stage where most transformation programmes stall. The technology is available, but the organisational work --- data ownership, governance, cross-functional alignment --- is where projects get stuck.

    **Clean, reliable, well-organised data** is the prerequisite for everything that follows. There are no shortcuts.

---

### Stage 3: Contextualisation & Interoperability

**Standardise and model data so analytics and AI can traverse systems consistently.**

- Apply ISA-95 context models to OT data (equipment hierarchy, production orders, material definitions)
- Establish common data models across sites (Erdemir and Isdemir use the same schema)
- Enable cross-system queries: "Show me all quality events for Grade X across both plants"
- Interoperability between OT historians, MES, ERP, and quality systems through the unified platform

---

### Stage 4: Decision Acceleration

**Deploy analytics and natural language interfaces. Enable self-service insight.**

- Production supervisors and engineers can self-serve root cause analysis
- Natural language queries over operational data and technical documentation
- Copilots for maintenance troubleshooting, quality investigation, shift handover
- Predictive models for equipment health, quality prediction, energy optimisation
- Dashboards evolve from historical reporting to forward-looking operational intelligence

---

### Stage 5: Agentic Operations

**AI shifts from "answers" to "coordination."**

- Agents work alongside human teams to optimise workflows
- Automated ticket creation, trend analysis, and next-action proposals
- Cross-system orchestration: an agent detects a quality drift, correlates with process parameters, checks maintenance history, and proposes corrective action
- Agents adapt to changing conditions (new grades, equipment changes, seasonal patterns)
- Human oversight remains mandatory for safety-critical decisions

---

### Stage 6: Scale Discipline

**Move from pilots to production using governance, repeatable patterns, and shared learnings.**

- Repeatable deployment patterns: what worked at Erdemir can be deployed at Isdemir with known effort
- Governance frameworks for AI model lifecycle (training, validation, deployment, monitoring, retirement)
- Executive-level outcome metrics tied to business value (yield, OEE, energy cost, quality)
- Cross-site learning: insights from one factory inform improvements at others
- Continuous improvement culture embedded in operational practice, not dependent on project teams

---

## The 6 Stages at a Glance

| Stage | Name                  | Key Activity                                 | Key Outcome                       |
| ----- | --------------------- | -------------------------------------------- | --------------------------------- |
| 1     | Fragmented Baseline   | ---                                          | Siloed systems, manual workflows  |
| 2     | Foundation Build      | Edge-to-cloud connectivity, data unification | Governed data platform            |
| 3     | Contextualisation     | ISA-95 modelling, cross-site standards       | Interoperable, queryable data     |
| 4     | Decision Acceleration | Analytics, copilots, NL interfaces           | Self-service operational insight  |
| 5     | Agentic Operations    | AI agents for coordination and action        | Adaptive, AI-augmented operations |
| 6     | Scale Discipline      | Governance, repeatability, metrics           | Enterprise-wide operational AI    |

---

## Where OYAK Sits Today

!!! info "Between Stage 1 and Stage 2"

    OYAK is currently between Stage 1 (Fragmented Baseline) and Stage 2 (Foundation Build):

    - **SAP on Azure** = partial Stage 2 for enterprise data. The ERP layer is in the cloud.
    - **No unified OT data platform** exists. Sensor data collection started in 2022 but has not reached a governed, integrated state.
    - **No contextualisation layer** --- OT data is not modelled against ISA-95 or any common standard across sites.

    The **Is'te Donusum** programme is the explicit organisational move from Stage 1 to Stage 2.

---

## Recommended Path for OYAK

```
NOW                    12-18 months           24-36 months           3-5 years
 │                         │                      │                     │
 ▼                         ▼                      ▼                     ▼
Stage 2                Stage 3                Stage 4              Stage 5
Foundation Build       Contextualisation      Decision             Agentic
                       & Interoperability     Acceleration         Operations

┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Deploy Fabric │    │ ISA-95 data  │    │ Analytics +  │    │ AI agents    │
│ Connect edge  │    │ models       │    │ copilots     │    │ coordinating │
│ Unify SAP +   │    │ Cross-site   │    │ Predictive   │    │ across       │
│ OT data       │    │ standards    │    │ models       │    │ systems      │
│ Governance    │    │ Common       │    │ NL access to │    │ Adaptive     │
│ framework     │    │ schemas      │    │ knowledge    │    │ workflows    │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
```

**Stage 2 (12-18 months)**: Deploy Microsoft Fabric as the unified data platform. Connect Azure IoT Operations at one pilot site (e.g., Erdemir hot strip mill). Ingest SAP data, historian data, and quality system data into OneLake. Establish data governance.

**Stage 3 (following 12 months)**: Apply ISA-95 contextualisation to OT data. Establish common data models across Erdemir and Isdemir. Enable cross-site analytical queries.

**Stage 4 (following 12-18 months)**: Deploy analytics dashboards and copilots. Build RAG-based knowledge access over metallurgical documents. Predictive maintenance and quality models.

**Stage 5 (3-5 year horizon)**: Agentic operations where AI coordinates across systems. This is the long-term vision, not the near-term target.

---

## Key Microsoft Caution

!!! danger "Deprecated Manufacturing SKUs"

    Multiple "manufacturing-specific preview" offerings from Microsoft were **deprecated in 2025**. These included packaged solutions that attempted to bundle edge, data, and AI into a single manufacturing product.

    Microsoft's durable value is in **platform patterns + partner solutions**, not fixed manufacturing SKUs. OYAK should:

    - Build on **platform primitives** (Fabric, Azure IoT Operations, Azure AI) that Microsoft continues to invest in
    - Use **partner solutions** (Siemens, PTC, Sight Machine) for domain-specific depth
    - **Avoid dependency** on any "manufacturing preview" offering that has not reached general availability

    This is not a criticism of Microsoft --- it is an accurate reading of their strategic direction. The platform play is strong. The vertical product play has been inconsistent.

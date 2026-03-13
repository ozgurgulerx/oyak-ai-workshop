# AI Use Cases for Mining, Steel & Manufacturing

## Use-Case Taxonomy: The Closed-Loop Intelligence Cycle

AI use cases in heavy industry follow a natural progression from passive sensing to autonomous action. We organise them into a **closed-loop intelligence cycle** that mirrors how operational decisions are actually made:

```
Sense --> Predict --> Decide/Optimise --> Act --> Learn
  ^                                                |
  +------------------------------------------------+
```

| Stage                 | What It Does                                                             | Example                                            |
| --------------------- | ------------------------------------------------------------------------ | -------------------------------------------------- |
| **Sense**             | Ingest, fuse, and contextualise data from sensors, images, and documents | Real-time quality vision, environmental monitoring |
| **Predict**           | Forecast future states — failures, demand, quality deviations            | Predictive maintenance, demand forecasting         |
| **Decide / Optimise** | Select the best action among alternatives under constraints              | Production scheduling, alloy cost optimisation     |
| **Act**               | Execute decisions with minimal human intervention                        | Autonomous haulage, unmanned cranes                |
| **Learn**             | Capture outcomes, retrain models, update knowledge                       | Copilots, digital twins, workforce enablement      |

!!! tip "Key Insight"
The highest-value AI deployments close the loop — they don't just predict; they feed predictions into optimisation, execute actions, and learn from outcomes. Start where you can close the loop fastest.

---

## Mining vs Steel: Emphasis by Category

The same AI capabilities apply across the value chain, but the **emphasis shifts** depending on whether the context is mining or steelmaking.

| Category                         | Core Decision Loop              | Mining Emphasis                                   | Steel Emphasis                     |
| -------------------------------- | ------------------------------- | ------------------------------------------------- | ---------------------------------- |
| **Operations Optimisation**      | Decide/optimise production flow | Dispatch, blending, mine-to-mill                  | Scheduling, yield, line balancing  |
| **Predictive Maintenance**       | Predict failures                | Mobile + fixed assets (trucks, shovels, crushers) | Rolling/finishing, critical drives |
| **Process Optimisation**         | Optimise setpoints/recipes      | Comminution, flotation, pelletising               | BF/BOF/EAF, casting, rolling       |
| **Quality Control**              | Classify defects                | Ore grade, sorting                                | Surface/internal defect detection  |
| **Energy Management**            | Forecast + optimise             | Grinding, pumping, ventilation                    | Reheating furnaces, EAF power      |
| **Safety**                       | Detect hazards                  | Vehicle proximity, geotech                        | Hot-zone, PPE, abnormal situations |
| **Autonomous Vehicles / Robots** | Act autonomously                | Haulage, drilling, drones                         | Yard automation, inspection robots |
| **Supply Chain**                 | Optimise inventory              | Port/rail, stockpiles                             | Ladle logistics, inbound scrap/ore |
| **Environmental Compliance**     | Monitor emissions               | Tailings, water, habitat                          | CO2 intensity, process MRV         |
| **Asset Management**             | Portfolio decisions             | Fleet strategy                                    | EAM/APM, shutdown optimisation     |
| **Workforce Augmentation**       | Augment cognition               | Remote assistance                                 | Maintenance/control room copilots  |

---

## Prioritised Opportunity Matrix

Based on the **C4 15-opportunity model** adapted for OYAK's current maturity and strategic direction, the top five opportunities ranked by impact, feasibility, and time-to-value:

| Rank | Opportunity                                  | Impact                                          | Feasibility                                     | Time-to-Value | Rationale                                                                             |
| ---- | -------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- | ------------- | ------------------------------------------------------------------------------------- |
| 1    | **Process Optimisation** (BF/EAF/rolling)    | :material-star: :material-star: :material-star: | :material-star: :material-star: :material-star: | 6-12 months   | Measurement infrastructure exists (L1/L2); proven ROI globally; direct cost reduction |
| 2    | **Quality Vision** (surface defect AI)       | :material-star: :material-star: :material-star: | :material-star: :material-star: :material-star: | 3-9 months    | OYAK's strongest AI area; Cognex/ISRA already deployed; extend with AI classification |
| 3    | **Predictive Maintenance** (critical assets) | :material-star: :material-star: :material-star: | :material-star: :material-star:                 | 6-18 months   | IBM Maximo deployed at Isdemir; vibration data exists; major unplanned downtime cost  |
| 4    | **Knowledge Copilots** (GenAI for ops)       | :material-star: :material-star:                 | :material-star: :material-star: :material-star: | 3-6 months    | Office pilots already running; 60+ years of locked knowledge; Azure OpenAI ready      |
| 5    | **Energy & Decarbonisation**                 | :material-star: :material-star: :material-star: | :material-star: :material-star:                 | 12-24 months  | $3.2B green transformation underway; EU CBAM pressure; no AI deployed yet             |

---

## Prioritisation Heuristic

When evaluating which AI use case to pursue first, apply this four-step heuristic:

!!! abstract "The Four-Step Prioritisation Ladder"

    **Step 1: Start where measurement exists and cost of failure is huge**

    If you already have sensors, historians, and L1/L2 systems generating data — and the cost of getting it wrong is measured in millions — that is your first AI target. Process optimisation and quality sit here.

    **Step 2: Automate inspection**

    Human inspection is the bottleneck in quality, safety, and environmental compliance. Computer vision models can run 24/7 with consistent accuracy. Surface defect detection, PPE compliance, and emissions monitoring are high-ROI, low-risk starting points.

    **Step 3: Optimise constrained unit operations**

    Once you can sense and inspect reliably, apply optimisation to the tightest bottlenecks — the BF, the EAF, the hot strip mill, the pelletising plant. These are where 1-2% improvements translate to millions in savings.

    **Step 4: Pursue autonomy and copilots**

    Autonomous systems and GenAI copilots require the highest trust and the most mature data infrastructure. They are transformational but should build on the foundation laid by Steps 1-3.

---

## Use-Case Deep Dives

Each of the following pages provides a detailed analysis including description, AI techniques, data requirements, competitor benchmarks, OYAK current state, implementation challenges, expected KPIs, Microsoft technology mapping, time-to-value assessment, and workshop discussion prompts.

| #   | Use Case                   | Page                                                       |
| --- | -------------------------- | ---------------------------------------------------------- |
| 1   | Process Optimisation       | [process-optimisation.md](process-optimisation.md)         |
| 2   | Predictive Maintenance     | [predictive-maintenance.md](predictive-maintenance.md)     |
| 3   | Quality & Vision           | [quality-vision.md](quality-vision.md)                     |
| 4   | Planning & Scheduling      | [planning-scheduling.md](planning-scheduling.md)           |
| 5   | Energy & Decarbonisation   | [energy-decarbonisation.md](energy-decarbonisation.md)     |
| 6   | Safety & Environment       | [safety-environment.md](safety-environment.md)             |
| 7   | Autonomous Logistics       | [autonomous-logistics.md](autonomous-logistics.md)         |
| 8   | Knowledge Copilots         | [knowledge-copilots.md](knowledge-copilots.md)             |
| 9   | Digital Twins              | [digital-twins.md](digital-twins.md)                       |
| 10  | Supply Chain & Procurement | [supply-chain-procurement.md](supply-chain-procurement.md) |
| 11  | Mining AI                  | [mining-ai.md](mining-ai.md)                               |
| 12  | Workforce Enablement       | [workforce-enablement.md](workforce-enablement.md)         |

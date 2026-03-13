# Planning & Scheduling

## Description

Production planning and scheduling in steel and mining uses AI to optimise the sequencing, timing, and allocation of production orders across complex, interconnected process stages. Unlike simple job-shop scheduling, integrated steelmaking involves continuous processes (BF, caster), batch processes (BOF/EAF heats), and discrete processes (rolling) — each with different constraints, changeover costs, and interdependencies.

Key sub-domains include:

- **Production scheduling** — Sequencing heats, caster schedules, and rolling campaigns to maximise throughput while respecting equipment constraints, chemistry transitions, and delivery dates
- **Mine-to-port planning** — Optimising the flow from mine extraction through beneficiation, stockpiling, and transport to port or pelletising plant
- **Demand forecasting** — Predicting customer order patterns, product mix, and delivery timing to enable proactive production planning
- **Inventory optimisation** — Balancing work-in-progress, semi-finished, and finished product inventory to minimise working capital while maintaining service levels

---

## AI Techniques

| Technique                                   | Application                                                                                 | Maturity                    |
| ------------------------------------------- | ------------------------------------------------------------------------------------------- | --------------------------- |
| **Mixed-Integer Linear Programming (MILP)** | Optimal scheduling under hard constraints (capacity, chemistry, timing)                     | Classical, production-grade |
| **Constraint Programming (CP-SAT)**         | Complex sequencing with logical constraints (changeover rules, equipment conflicts)         | Production-grade            |
| **Genetic algorithms / metaheuristics**     | Near-optimal solutions for large-scale scheduling problems where exact methods are too slow | Proven                      |
| **Discrete-event simulation (DES)**         | Evaluate scheduling scenarios under uncertainty (breakdowns, delays, quality holds)         | Widely used                 |
| **ML demand forecasting**                   | Predict order volumes, product mix, and lead time requirements                              | Growing adoption            |
| **Reinforcement learning for scheduling**   | Learn adaptive scheduling policies that respond to real-time disruptions                    | Emerging                    |

!!! info "Why Scheduling Is Hard"
Steel plant scheduling is an NP-hard combinatorial problem with thousands of variables. A single hot strip mill may process 200+ coils/day, each with unique chemistry, width, and thickness — and the sequence matters because of thermal transitions, roll wear, and width changes. Exact optimisation is impossible; heuristics and AI provide the best practical solutions.

---

## Data Requirements & Sensors

| Data Type              | Sources                                 | Frequency         | Notes                                           |
| ---------------------- | --------------------------------------- | ----------------- | ----------------------------------------------- |
| Order book             | ERP (SAP), CRM                          | Daily/real-time   | Customer orders, delivery dates, specifications |
| Production status      | MES, L2 systems                         | Real-time         | Current heat/coil position, equipment status    |
| Equipment availability | Maintenance schedules, EAM              | Daily             | Planned outages, estimated repair completion    |
| Process constraints    | Engineering rules, metallurgical limits | Static/periodic   | Chemistry transition rules, width change limits |
| Historical performance | MES, historians                         | Per heat/coil     | Actual vs planned cycle times, yield, quality   |
| Demand history         | ERP, CRM                                | Monthly/quarterly | For demand forecasting models                   |

---

## What Competitors Are Doing

### ArcelorMittal — ACO (Advanced Coil Optimisation)

ArcelorMittal's ACO system optimises hot strip mill scheduling enterprise-wide, delivering approximately **$1M/year per rolling line** in combined throughput and yield gains. The system uses AI to sequence coils optimally based on width, gauge, chemistry, and thermal constraints — reducing cobble risk and maximising mill utilisation.

### POSCO — Smart Task System

POSCO's Smart Task system uses AI to generate production schedules that previously required teams of human planners. The system achieves **97-99.99% accuracy** compared to expert-generated schedules and reduces planning time from **12 hours to 1 hour**. This frees planners to focus on exception handling and strategic decisions rather than routine scheduling.

### Nippon Steel — Genetic Algorithm Scheduling + Raw Material Procurement

Nippon Steel uses **genetic algorithm-based scheduling** for integrated works planning and has developed AI-based **raw material procurement optimisers** that consider global market conditions, shipping logistics, and quality requirements to minimise procurement costs while ensuring supply security.

---

## Current State at OYAK

| Capability                                | Status                    | Gap                                       |
| ----------------------------------------- | ------------------------- | ----------------------------------------- |
| Raw Material Supply and Planning System   | Operational               | Not AI-based; rule/spreadsheet-driven     |
| Advanced Data Analytics (planning target) | Programme identified      | No AI scheduling models developed         |
| Production scheduling                     | Manual/semi-automated     | No optimisation engine; planner-dependent |
| Demand forecasting                        | Basic statistical methods | No ML-based forecasting                   |
| Inventory optimisation                    | Min/max rules             | No dynamic optimisation                   |

!!! note "OYAK Opportunity"
The gap between OYAK's current manual/rule-based scheduling and the AI-driven approaches at POSCO and ArcelorMittal represents one of the largest improvement opportunities. Even a basic MILP-based scheduling engine for the hot strip mill could deliver $500K-$1M/year in throughput and yield gains.

---

## Implementation Challenges

1. **Problem formulation complexity** — Translating decades of tribal scheduling knowledge into mathematical constraints is the hardest step; requires deep collaboration between planners and data scientists
2. **Real-time rescheduling** — Static schedules break within hours due to equipment failures, quality holds, and order changes; the system must support rapid rescheduling
3. **Multi-plant coordination** — Erdemir and Isdemir serve overlapping markets; coordinated scheduling across plants could unlock capacity but adds complexity
4. **Planner adoption** — Experienced planners may resist AI-generated schedules; phased advisory mode is essential
5. **Data quality in order management** — Incomplete or frequently changed customer specifications create instability in scheduling inputs
6. **Integration with MES and L2** — Scheduling outputs must flow seamlessly into shop-floor execution systems

---

## Expected KPIs

| KPI                     | Baseline             | Target               | Benchmark                            |
| ----------------------- | -------------------- | -------------------- | ------------------------------------ |
| OEE (hot strip mill)    | Current %            | 3-5 pp improvement   | —                                    |
| Throughput (tonnes/day) | Current rate         | 5-10% increase       | ArcelorMittal ACO: significant gains |
| Planning cycle time     | Current hours        | 80-90% reduction     | POSCO: 12hrs to 1hr                  |
| Plan compliance         | Current %            | 10-15 pp improvement | POSCO: 97-99.99% accuracy            |
| Order lead time         | Current days         | 10-20% reduction     | —                                    |
| WIP inventory           | Current tonnes/value | 15-20% reduction     | —                                    |

---

## Microsoft Technology Mapping

| Component           | Azure Service                            | Role                                                                   |
| ------------------- | ---------------------------------------- | ---------------------------------------------------------------------- |
| Optimisation engine | **Azure Machine Learning**               | Host MILP/CP-SAT solvers (OR-Tools, Gurobi), scheduling model training |
| Demand forecasting  | **Azure ML AutoML**                      | Time-series forecasting for order volumes and product mix              |
| Data integration    | **Microsoft Fabric**                     | Unified view of orders, production status, equipment availability      |
| ERP integration     | **Dynamics 365 Supply Chain Management** | Order management, inventory, production planning                       |
| Visualisation       | **Power BI**                             | Gantt charts, schedule adherence dashboards, KPI tracking              |
| Collaboration       | **Microsoft Teams**                      | Real-time schedule sharing and exception communication                 |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                    | Expected Impact                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------- | --------------------------------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | ML-based demand forecasting for top product families          | 15% forecast accuracy improvement; better raw material planning |
| :material-chart-line: **Scale Win** (6-18 months)            | MILP/CP-SAT scheduling engine for hot strip mill              | 5% throughput increase, $500K-$1M/year                          |
| :material-rocket-launch: **Transformational** (18-36 months) | Integrated cross-plant scheduling with real-time rescheduling | 10% capacity unlock across Erdemir + Isdemir                    |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Scheduling Bottlenecks"
Where does the current scheduling process break down most often? Is it the initial plan generation (too slow, too manual) or the response to disruptions (rescheduling)? What are the top 3 constraints that most limit throughput?

!!! question "Discussion 2: Planner Knowledge Capture"
Experienced schedulers at Erdemir and Isdemir carry decades of tacit knowledge about sequencing rules, equipment quirks, and customer priorities. How can this knowledge be captured and encoded into an AI scheduling system? Would planners participate in a structured knowledge elicitation process?

!!! question "Discussion 3: Cross-Plant Optimisation"
Could orders be dynamically allocated between Erdemir and Isdemir based on current capacity, product capability, and delivery requirements? What organisational and system barriers would need to be overcome?

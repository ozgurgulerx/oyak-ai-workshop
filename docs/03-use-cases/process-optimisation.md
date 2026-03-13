# Process Optimisation

## Description

Process optimisation in steelmaking and mining uses AI to continuously adjust operational setpoints, recipes, and control parameters to maximise yield, minimise energy consumption, and maintain quality within specification. Unlike traditional Level 2 (L2) automation that follows fixed rules and lookup tables, AI-driven process optimisation learns from historical outcomes and adapts in real time to changing raw material properties, equipment condition, and market requirements.

Key sub-domains include:

- **BF/EAF set-point optimisation** — Adjusting burden distribution, blast parameters, or EAF power profiles to minimise fuel rate and maximise productivity
- **Alloy cost optimisation** — Selecting the cheapest combination of ferroalloys and scrap that meets the target chemistry specification
- **Raw material blend optimisation** — Determining the optimal mix of ores, fluxes, and fuels given varying quality and availability
- **Energy co-optimisation** — Jointly optimising energy consumption across interconnected processes (e.g., coke ovens, BF, BOF, power plant)

---

## AI Techniques

| Technique                                | Application                                                                                                  | Maturity                     |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ---------------------------- |
| **Model Predictive Control (MPC)**       | Multi-variable setpoint optimisation for BF, EAF, rolling mills                                              | Proven in process industries |
| **Soft sensors / ML surrogate models**   | Predict unmeasured quality variables (e.g., hot metal temperature, slag basicity) from available sensor data | Widely deployed              |
| **Gradient boosting / ensemble methods** | Predict quality outcomes from process parameters; feature importance for root cause analysis                 | Production-grade             |
| **Reinforcement learning**               | Adaptive control strategies that learn optimal policies from trial-and-error in simulation                   | Emerging in steel            |
| **Mathematical optimisation (LP/MILP)**  | Alloy cost and blend optimisation under chemistry and cost constraints                                       | Classical, well-understood   |
| **Hybrid physics-ML models**             | Combine thermodynamic/kinetic models with data-driven corrections                                            | State-of-the-art             |

!!! info "The Soft Sensor Advantage"
Many critical steel quality variables cannot be measured in real time (e.g., final mechanical properties are known only after testing, hours or days later). ML-based soft sensors bridge this gap by predicting these variables from available process data, enabling closed-loop optimisation.

---

## Data Requirements & Sensors

| Data Type                | Sources                                | Frequency      | Notes                                               |
| ------------------------ | -------------------------------------- | -------------- | --------------------------------------------------- |
| Process parameters       | L1/L2 systems, PLC/DCS historians      | 1-10 Hz        | Temperature, pressure, flow, power, gas composition |
| Raw material properties  | Lab analysis, online analysers         | Per batch/heat | Chemistry, moisture, granulometry                   |
| Quality outcomes         | Lab (tensile, hardness), inline gauges | Per coil/heat  | Often delayed — key challenge for model training    |
| Energy consumption       | Power meters, gas flow meters          | 1 min - 1 Hz   | Electricity, natural gas, coke oven gas, BF gas     |
| Equipment state          | Maintenance logs, condition monitoring | Event-driven   | Lining wear, roll condition, electrode consumption  |
| Environmental conditions | Weather stations, ambient sensors      | Hourly         | Ambient temperature affects BF and EAF operations   |

!!! warning "Data Integration Challenge"
The biggest barrier is not the absence of data but the lack of integration. Process data lives in L1/L2 historians, quality data in LIMS, maintenance data in EAM, and energy data in separate meters. A unified data platform is prerequisite #1.

---

## What Competitors Are Doing

### POSCO — AI Blast Furnace

POSCO's AI-driven blast furnace optimisation achieved **10% energy reduction** and **240 tonnes/day additional pig iron production**. The system uses deep learning models trained on years of operational data to predict optimal burden distribution and blast parameters. This is one of the most cited examples of AI ROI in integrated steelmaking.

### POSCO — One-Touch Converter (BOF)

POSCO developed the "One-Touch Converter" system over **7 years**, achieving **97% accuracy** in hitting target temperature and chemistry in a single blow — eliminating the need for re-blows that waste time, energy, and refractory life. The system uses ML models to predict endpoint conditions and prescribe optimal oxygen/coolant profiles.

### ArcelorMittal — ACO (Advanced Coil Optimisation)

ArcelorMittal's ACO system optimises hot strip mill scheduling to maximise throughput and quality while minimising cobble risk. Deployed enterprise-wide, it delivers approximately **$1M/year per rolling line** in productivity and yield gains. The system uses AI to sequence coils optimally, predict width spread, and adjust mill setpoints in real time.

---

## Current State at OYAK

| Capability                      | Status                                           | Gap                                              |
| ------------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| Alloy Cost Optimisation         | Phase 1 complete; expanding to AI-based approach | Needs ML models for chemistry prediction         |
| BF L2 (BFXpert at Isdemir)      | Operational model-based control                  | Rule-based, not learning; no digital twin        |
| Advanced Data Analytics Program | Targets quality, energy, raw material blend      | Early stage; no deployed AI models               |
| EAF optimisation                | Standard L2 automation                           | No ML-based power profile or charge optimisation |
| Rolling mill optimisation       | L2 model-based control                           | No AI overlay for adaptive setpoints             |

!!! note "OYAK Opportunity"
The Alloy Cost Optimisation initiative is the closest to AI-ready. With chemistry prediction models layered on top of the existing optimisation engine, significant cost savings are achievable within 6-12 months.

---

## Implementation Challenges

1. **Data quality and integration** — Merging historian, LIMS, and EAM data into a unified feature store requires significant data engineering effort
2. **Model trust and operator acceptance** — Operators with decades of experience may resist AI-recommended setpoints; phased advisory-to-autonomous rollout is essential
3. **Real-time inference latency** — BF and EAF decisions need sub-second responses; edge deployment may be required
4. **Concept drift** — Raw material variability, equipment ageing, and seasonal changes cause model degradation; continuous retraining pipelines are mandatory
5. **Safety constraints** — Process optimisation must operate within hard safety limits; constraint-aware optimisation frameworks are non-negotiable
6. **Domain expertise scarcity** — Metallurgical AI requires engineers who understand both the process and the models

---

## Expected KPIs

| KPI                         | Baseline                 | Target                          | Benchmark                       |
| --------------------------- | ------------------------ | ------------------------------- | ------------------------------- |
| Fuel/energy per tonne (BF)  | Current rate             | 5-10% reduction                 | POSCO: 10% energy reduction     |
| Hot metal quality deviation | Current sigma            | 50% reduction in off-spec heats | POSCO One-Touch: 97% first-hit  |
| Alloy cost per tonne        | Current spend            | 3-5% reduction                  | Industry: 2-8% typical          |
| Recovery/yield (rolling)    | Current first-pass yield | 1-3% improvement                | ArcelorMittal ACO: ~$1M/yr/line |
| Process stability (Cpk)     | Current Cpk values       | 20-30% improvement              | —                               |

---

## Microsoft Technology Mapping

| Component                | Azure Service                 | Role                                                                                  |
| ------------------------ | ----------------------------- | ------------------------------------------------------------------------------------- |
| Data unification         | **Microsoft Fabric**          | Unified lakehouse for historian, LIMS, EAM data; OneLake for cross-plant data sharing |
| ML model development     | **Azure Machine Learning**    | Experiment tracking, model registry, automated retraining pipelines                   |
| Real-time inference      | **Azure IoT Edge**            | Deploy ML models to on-premise edge devices for sub-second inference                  |
| Process data ingestion   | **Azure IoT Hub**             | Secure ingestion of L1/L2 data streams                                                |
| Optimisation engine      | **Azure ML + custom solvers** | Host MILP/LP solvers (e.g., OR-Tools, Gurobi) alongside ML models                     |
| Visualisation & alerting | **Power BI + Azure Monitor**  | Real-time dashboards for operators and management                                     |
| Knowledge capture        | **Azure OpenAI Service**      | RAG over process documentation for model interpretation support                       |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                         | Expected Impact                           |
| ------------------------------------------------------------ | ------------------------------------------------------------------ | ----------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | Alloy cost optimisation with ML chemistry prediction               | 3-5% alloy cost reduction                 |
| :material-chart-line: **Scale Win** (6-18 months)            | BF/EAF setpoint optimisation using soft sensors + MPC              | 5-10% energy reduction, yield improvement |
| :material-rocket-launch: **Transformational** (18-36 months) | Cross-process energy co-optimisation with hybrid physics-ML models | 10-15% total energy cost reduction        |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: From L2 to AI"
BFXpert at Isdemir provides model-based Level 2 control. What specific process variables would benefit most from an ML overlay? Where do operators currently override L2 recommendations, and why?

!!! question "Discussion 2: Alloy Cost AI"
The Alloy Cost Optimisation Phase 1 is complete. What data gaps need to be closed before ML-based chemistry prediction can be trusted for production decisions? How do you handle the 30-minute delay between ladle treatment and final lab results?

!!! question "Discussion 3: Cross-Plant Learning"
Erdemir and Isdemir run different process routes (BOF vs BF-heavy). Can process optimisation models trained at one plant transfer to the other, or must each plant build its own? What would a shared "process AI platform" look like?

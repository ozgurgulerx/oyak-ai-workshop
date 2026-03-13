# Digital Twins

## Description

Digital twins are virtual replicas of physical assets, processes, or systems that are continuously updated with real-time data and use simulation models to predict behaviour, optimise performance, and test scenarios without risking the actual equipment. In steelmaking and mining, digital twins represent the convergence of decades of metallurgical modeling with modern AI and IoT capabilities.

Key sub-domains include:

- **BF/EAF process twins** — Real-time simulation of blast furnace or electric arc furnace internal states (temperature distribution, burden movement, slag chemistry) for optimisation and operator guidance
- **Rolling mill twins** — Simulation of strip deformation, temperature evolution, and surface quality through hot and cold rolling processes
- **Engineering simulation** — CFD, FEA, and thermodynamic models used for process design, troubleshooting, and what-if analysis
- **Asset lifecycle twins** — Digital replicas of critical equipment (turbines, motors, refractory linings) that track degradation and predict maintenance needs

---

## AI Techniques

| Technique                                    | Application                                                                                            | Maturity                     |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------- |
| **Physics-informed neural networks (PINNs)** | Embed thermodynamic and kinetic laws into neural networks for more accurate process simulation         | State-of-the-art             |
| **CFD + ML surrogates**                      | Train fast ML surrogates on expensive CFD simulations for real-time use                                | Emerging in production       |
| **Real-time data assimilation**              | Continuously update twin state using Kalman filters or particle filters with live sensor data          | Proven in aerospace/energy   |
| **What-if scenario analysis**                | Run thousands of simulated scenarios to evaluate the impact of parameter changes before implementation | Core digital twin capability |
| **Reinforcement learning in simulation**     | Train RL agents in the digital twin before deploying to the physical system                            | Research/emerging            |
| **Hybrid physics-ML models**                 | Combine first-principles models with data-driven corrections for best accuracy                         | State-of-the-art             |

!!! info "Digital Twin vs Model-Based Control"
A Level 2 system (like BFXpert) is a model-based controller — it uses physics models to compute setpoints. A digital twin goes further: it maintains a full virtual state of the process, can run forward in time (prediction), backward in time (root cause), and sideways (what-if). The twin is always synchronised with the real system.

---

## Data Requirements & Sensors

| Data Type                | Sources                                | Frequency             | Notes                                                 |
| ------------------------ | -------------------------------------- | --------------------- | ----------------------------------------------------- |
| Process measurements     | L1/L2 historians, PLC/DCS              | 1 Hz - 1 kHz          | Temperature, pressure, flow, chemistry                |
| Geometry/design data     | CAD, engineering drawings              | Static (per campaign) | Equipment dimensions, lining profiles                 |
| Material properties      | Lab analysis, databases                | Per batch/heat        | Thermodynamic data, physical properties               |
| Operating schedules      | MES, production planning               | Per shift/campaign    | Campaign plans, maintenance windows                   |
| Equipment condition      | Condition monitoring, maintenance logs | Event-driven          | Refractory wear, roll profiles, electrode consumption |
| Environmental conditions | Weather, cooling water temperature     | Hourly                | Affect heat balances and cooling                      |

!!! warning "The Model Gap"
Building a digital twin requires deep process knowledge — thermodynamics, fluid dynamics, heat transfer, and metallurgy. This expertise is scarce globally and almost entirely absent in most steel companies' IT/data science teams. Physics-informed AI helps but does not eliminate the need for domain expertise.

---

## What Competitors Are Doing

### Tata Steel — BF Digital Twins

Tata Steel has developed **physics-informed + CFD-based digital twins** for their blast furnaces, achieving savings of approximately **INR 45 crore/year** (approximately $5.4M/year) through coke rate optimisation and campaign life extension. The twins combine first-principles thermodynamic models with ML-based corrections calibrated on historical operational data.

### thyssenkrupp — Shower Cooling Digital Twin

thyssenkrupp developed a digital twin of the shower cooling process in continuous casting that reduced **simulation time from 72 hours to 5-6 hours** — enabling real-time what-if analysis during operation. The twin uses a combination of CFD for heat transfer and ML surrogates for fast prediction.

### Nippon Steel — 60+ Years of Modeling Heritage

Nippon Steel has the deepest modeling heritage in the global steel industry, with **60+ years of continuous investment** in mathematical modeling of steelmaking processes. Their models cover every process stage from ironmaking to finishing, and they are now integrating these with ML to create next-generation digital twins.

### POSCO — Virtual Hydrogen Steel Mill

POSCO is developing a **virtual hydrogen steel mill** digital twin to simulate and optimise future hydrogen-based steelmaking processes before physical construction. This forward-looking application demonstrates how digital twins can de-risk massive capital investments in new technology.

---

## Current State at OYAK

| Capability                 | Status                                 | Gap                                                                         |
| -------------------------- | -------------------------------------- | --------------------------------------------------------------------------- |
| Digital twin (any process) | **NOT deployed anywhere in the group** | Fundamental gap — no digital twin capability exists                         |
| R&D Center simulation      | Pilot-scale simulation capability      | Lab/research only; not connected to production systems                      |
| BFXpert at Isdemir         | Model-based L2 control                 | Rule-based models, not a true digital twin; no what-if, no continuous state |
| Process modeling expertise | Limited to R&D Center                  | No integration of modeling with operations or data science                  |
| CFD/FEA capabilities       | Engineering tools for design           | Not used for real-time operational optimisation                             |

!!! danger "Critical Gap"
OYAK has **no digital twin deployed anywhere** in the group. This is a significant gap compared to competitors like Tata Steel, Nippon Steel, and thyssenkrupp, all of which have production-grade digital twins delivering millions in annual savings. Given the BF campaigns, EAF operations, and $3.2B green transformation ahead, this gap must be addressed.

---

## Implementation Challenges

1. **Domain expertise scarcity** — Digital twins require metallurgists, thermodynamicists, and process engineers who can also work with data scientists; this combination is extremely rare
2. **Model development timeline** — Building a credible BF digital twin takes 2-3 years with dedicated teams (POSCO's One-Touch Converter took 7 years); patience and sustained investment are required
3. **Data infrastructure prerequisites** — Digital twins need high-frequency, high-quality sensor data integrated with process context; the data platform must be in place first
4. **Validation and trust** — A digital twin is only useful if operators trust its predictions; rigorous validation against historical data and blind tests is essential
5. **Computational requirements** — Full CFD simulations are too slow for real-time use; ML surrogates must be developed and validated for operational deployment
6. **Maintenance of the twin** — Equipment changes, relining, and process modifications require twin updates; a governance process for keeping the twin synchronised is necessary

---

## Expected KPIs

| KPI                                  | Baseline                     | Target                               | Benchmark                             |
| ------------------------------------ | ---------------------------- | ------------------------------------ | ------------------------------------- |
| Energy cost reduction                | Current rate                 | 3-8% per process unit                | Tata: significant coke rate savings   |
| BF campaign life extension           | Current campaign length      | 10-20% longer campaigns              | Industry: refractory management twins |
| CO2 reduction (process optimisation) | Current intensity            | 3-5% reduction through optimisation  | —                                     |
| Simulation time                      | Days (for complex scenarios) | Hours to minutes                     | thyssenkrupp: 72hrs to 5-6hrs         |
| Capex de-risking                     | Not quantified               | Avoid 10-20% of design iterations    | POSCO: virtual H2 mill                |
| New product development time         | Current months               | 30-50% faster through virtual trials | —                                     |

---

## Microsoft Technology Mapping

| Component                | Azure Service                     | Role                                                                      |
| ------------------------ | --------------------------------- | ------------------------------------------------------------------------- |
| Twin platform            | **Azure Digital Twins**           | Model topology, relationships, and state of physical assets and processes |
| IoT data ingestion       | **Azure IoT Hub**                 | Real-time sensor data feed to keep twins synchronised                     |
| ML model training        | **Azure Machine Learning**        | Train PINNs, surrogate models, and hybrid physics-ML models               |
| High-performance compute | **Azure HPC (CycleCloud)**        | Run CFD/FEA simulations at scale for twin calibration                     |
| Data platform            | **Microsoft Fabric**              | Historical data for model training and validation                         |
| 3D visualisation         | **Azure Digital Twins 3D Scenes** | Visual representation of twin state for operators                         |
| Edge deployment          | **Azure IoT Edge**                | Run lightweight surrogate models on-premise for real-time prediction      |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                                                     | Expected Impact                                            |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| :material-clock-fast: **Quick Win** (6-12 months)            | BF hearth erosion monitoring twin (thermal model + sensor data)                                | Extended campaign life; early warning of hearth wear       |
| :material-chart-line: **Scale Win** (18-36 months)           | Full BF digital twin with real-time state estimation and what-if analysis                      | 5-8% energy cost reduction; predictive campaign management |
| :material-rocket-launch: **Transformational** (36-60 months) | Multi-process digital twin (BF + BOF/EAF + caster + rolling); virtual plant for new EAF design | Integrated optimisation; green transformation de-risking   |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Where to Start?"
Building a full blast furnace digital twin is a multi-year effort. What is the simplest, most valuable "twin" that could be built in 6-12 months? A hearth erosion model? A BF gas flow model? A caster cooling model? Where does the most valuable process knowledge gap exist?

!!! question "Discussion 2: Green Transformation De-Risking"
OYAK's $3.2B green transformation includes new EAFs and potentially hydrogen-based processes. How could a digital twin approach — like POSCO's virtual hydrogen steel mill — be used to simulate and optimise these new processes before physical construction, potentially saving hundreds of millions in design iterations?

!!! question "Discussion 3: Building the Expertise"
Digital twins require a unique blend of metallurgical knowledge, physics-based modeling, and data science. Does OYAK have or can it build this capability internally? What is the role of university partnerships (e.g., METU, ITU) and technology vendors in accelerating digital twin development?

# Energy & Decarbonisation

## Description

Energy management and decarbonisation AI addresses the steel industry's dual challenge: reducing energy costs (typically 20-40% of production costs) while meeting increasingly stringent emissions targets. Steel production accounts for approximately 7-9% of global CO2 emissions, making it a primary target for climate regulation including the EU Carbon Border Adjustment Mechanism (CBAM) that directly affects Turkish steel exports.

Key sub-domains include:

- **Energy intensity optimisation** — Minimising kWh and fuel consumption per tonne of steel through AI-driven setpoint optimisation, waste heat recovery, and load management
- **Coke rate reduction** — Using AI to reduce blast furnace coke consumption through optimised burden distribution, hot blast parameters, and PCI (pulverised coal injection) control
- **Emissions monitoring and MRV** — Measurement, Reporting, and Verification of CO2 emissions using AI to ensure accuracy and compliance with CBAM and ETS requirements
- **Net Zero enablers** — AI support for hydrogen-based steelmaking, carbon capture optimisation, and renewable energy integration

---

## AI Techniques

| Technique                               | Application                                                                              | Maturity          |
| --------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------- |
| **Energy forecasting (ML time-series)** | Predict energy demand by process stage to optimise procurement and scheduling            | Production-grade  |
| **Optimisation (LP/MILP)**              | Minimise total energy cost across interconnected processes under production constraints  | Proven            |
| **Anomaly detection for energy losses** | Identify leaks, insulation failures, and inefficient operating patterns                  | Production-grade  |
| **Hybrid digital twins**                | Physics-informed models of energy flows through integrated works; what-if analysis       | Emerging          |
| **Reinforcement learning**              | Adaptive control of complex energy systems (e.g., BF blast + gas recovery + power plant) | Research/emerging |
| **Computer vision for emissions**       | Detect fugitive emissions from stacks, vents, and leaks using thermal/visible cameras    | Growing adoption  |

!!! info "The Energy-Quality-Throughput Triangle"
Energy optimisation cannot be pursued in isolation. Reducing BF coke rate affects hot metal quality; reducing reheating furnace energy affects rolling temperature and surface quality. AI must optimise across the energy-quality-throughput triangle simultaneously.

---

## Data Requirements & Sensors

| Data Type               | Sources                               | Frequency      | Notes                                                                    |
| ----------------------- | ------------------------------------- | -------------- | ------------------------------------------------------------------------ |
| Electricity consumption | Power meters (main + sub-meters)      | 1 min - 15 min | By process area, by equipment                                            |
| Fuel consumption        | Gas flow meters (COG, BFG, LDG, NG)   | 1 min          | Coke oven gas, BF gas, converter gas, natural gas                        |
| Steam/heat flows        | Flow meters, temperature sensors      | 1 min          | Waste heat recovery, steam generation                                    |
| Production volumes      | MES, L2 systems                       | Per heat/coil  | To calculate specific energy consumption                                 |
| Emissions data          | CEMS (Continuous Emission Monitoring) | 1 min - 15 min | CO2, NOx, SOx, particulates                                              |
| Weather/ambient         | Weather stations                      | Hourly         | Affects BF operation, cooling, ventilation loads                         |
| Energy prices           | Market data feeds                     | Hourly/15 min  | For cost optimisation (especially EAF with variable electricity pricing) |

---

## What Competitors Are Doing

### ArcelorMittal — Energiency Partnership

ArcelorMittal's partnership with French AI startup Energiency delivers **5%+ energy savings per year** across targeted processes. The system uses ML to identify energy waste patterns invisible to operators — such as equipment running at suboptimal loads during transitions or maintenance periods. The approach has been deployed at multiple European sites.

### POSCO — AI Blast Furnace Energy Reduction

POSCO's AI-driven BF optimisation achieved a **10% reduction in energy consumption** while simultaneously increasing pig iron output by 240 tonnes/day. The system optimises the complex interplay between coke rate, PCI rate, hot blast temperature, and burden distribution to minimise energy input per tonne of hot metal.

### Tata Steel — BF Coke Rate Reduction

Tata Steel's AI-based blast furnace optimisation achieved a **2.5% reduction in coke rate**, saving approximately **INR 45 crore/year** (approximately $5.4M/year). The system uses ML models to predict optimal coke-to-PCI ratios and burden composition based on available raw material quality.

---

## Current State at OYAK

| Capability                           | Status                                 | Gap                                    |
| ------------------------------------ | -------------------------------------- | -------------------------------------- |
| $3.2B green transformation programme | Announced; major capex planned         | No AI component identified             |
| Net Zero 2050 target                 | Strategic commitment                   | No AI-enabled emissions tracking       |
| New EAFs planned (2028)              | Engineering phase                      | Opportunity to embed AI from day one   |
| 13.5MW TRT at Isdemir BF1            | Operational (top gas recovery turbine) | No AI optimisation of recovery         |
| Energy in Advanced Analytics targets | Programme scope includes energy        | No energy optimisation models deployed |
| CBAM compliance                      | Awareness and preparation              | No automated MRV system                |

!!! warning "CBAM Urgency"
The EU CBAM transitional period is already underway, with full implementation by 2026. Turkish steel exports to the EU face significant carbon cost exposure. AI-based emissions MRV and energy optimisation are not optional — they are compliance requirements that also reduce costs.

---

## Implementation Challenges

1. **Sub-metering gaps** — Many plants lack granular energy sub-metering at the equipment level; plant-level meters are insufficient for AI optimisation
2. **Gas network complexity** — Integrated works have complex by-product gas networks (COG, BFG, LDG) with multiple sources and consumers; modelling and optimising these flows is highly specialised
3. **Multi-objective trade-offs** — Energy reduction must be balanced against production targets, quality requirements, and equipment constraints
4. **Baseline definition** — Establishing a credible energy/emissions baseline for improvement measurement requires careful normalisation for production volume, product mix, and external conditions
5. **Regulatory uncertainty** — CBAM methodology and carbon pricing are still evolving; AI systems must be flexible enough to adapt to changing reporting requirements
6. **Long payback horizons** — Some energy investments (waste heat recovery, hydrogen readiness) have multi-year paybacks; AI can help prioritise by quantifying benefits

---

## Expected KPIs

| KPI                           | Baseline           | Target             | Benchmark                      |
| ----------------------------- | ------------------ | ------------------ | ------------------------------ |
| kWh per tonne (electricity)   | Current rate       | 3-5% reduction     | Energiency: 5%+/year           |
| Fuel per tonne (BF coke rate) | Current kg/tHM     | 2-5% reduction     | Tata: 2.5% coke rate reduction |
| CO2 intensity (tCO2/tSteel)   | Current rate       | 5-10% reduction    | POSCO: 10% energy reduction    |
| Peak demand reduction         | Current peak MW    | 10-15% reduction   | —                              |
| Energy cost per tonne         | Current $/tonne    | 5-8% reduction     | —                              |
| CBAM compliance accuracy      | Manual calculation | >99% automated MRV | Regulatory requirement         |

---

## Microsoft Technology Mapping

| Component                   | Azure Service                        | Role                                                                 |
| --------------------------- | ------------------------------------ | -------------------------------------------------------------------- |
| Energy data platform        | **Microsoft Fabric**                 | Unified energy data lakehouse; combine meters, production, weather   |
| ML model development        | **Azure Machine Learning**           | Energy forecasting, anomaly detection, coke rate optimisation models |
| IoT data ingestion          | **Azure IoT Hub**                    | Ingest sub-meter and CEMS data at scale                              |
| Emissions reporting         | **Microsoft Sustainability Manager** | CBAM-ready emissions tracking, reporting, and verification           |
| Energy dashboards           | **Power BI**                         | Real-time energy intensity monitoring, benchmarking across plants    |
| Digital twin (energy flows) | **Azure Digital Twins**              | Model by-product gas networks and heat flows for optimisation        |
| Edge optimisation           | **Azure IoT Edge**                   | Local energy optimisation models for real-time control               |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                                             | Expected Impact                                        |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| :material-clock-fast: **Quick Win** (3-6 months)             | Energy anomaly detection across major consumers; automated CBAM reporting              | 2-3% energy waste identification; compliance readiness |
| :material-chart-line: **Scale Win** (6-18 months)            | BF coke rate optimisation; EAF energy optimisation; by-product gas balancing           | 3-5% energy cost reduction                             |
| :material-rocket-launch: **Transformational** (18-36 months) | Integrated works energy digital twin; hydrogen-readiness AI; carbon-optimal scheduling | 10%+ CO2 intensity reduction; CBAM cost minimisation   |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: CBAM Preparedness"
What is OYAK's current process for measuring and reporting CO2 emissions per product? Could an AI-based MRV system automate this and provide product-level carbon footprinting for EU customers?

!!! question "Discussion 2: New EAF Opportunity"
The planned new EAFs (2028) are a once-in-a-generation opportunity to embed AI-driven energy optimisation from commissioning. What AI capabilities should be specified in the EAF engineering and procurement process now?

!!! question "Discussion 3: By-Product Gas Optimisation"
Integrated works generate valuable by-product gases (COG, BFG, LDG). How well is the gas balance managed today? Could AI optimise gas allocation across consumers (power plant, reheating furnaces, coke ovens) to minimise natural gas purchases and flaring?

# Mining AI

## Description

Mining AI encompasses the full spectrum of artificial intelligence applications specific to mineral extraction and beneficiation — from geological exploration and ore body modelling through extraction, processing, and pelletising. Mining is an inherently uncertain, physically distributed, and capital-intensive domain where AI can address the fundamental challenge of extracting maximum value from a depleting, variable natural resource.

Key sub-domains include:

- **Ore grade prediction** — ML models that predict ore grade from drill-hole data, sensor readings, and geological context to optimise extraction sequencing and blending
- **Fleet management and dispatch** — AI-optimised allocation and routing of haul trucks, shovels, drills, and support equipment to maximise throughput and minimise costs
- **Geological AI** — Machine learning applied to geological modelling, exploration targeting, and ore body characterisation from geophysical/geochemical data
- **Beneficiation optimisation** — AI-driven control of flotation, magnetic separation, and pelletising processes to maximise recovery and product quality

---

## AI Techniques

| Technique                                | Application                                                                          | Maturity                                       |
| ---------------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------- |
| **Geostatistics + ML**                   | Ore body modelling and grade estimation combining kriging with ML corrections        | Production-grade                               |
| **Fleet dispatch optimisation**          | Real-time allocation of trucks to shovels and dump points using LP/heuristics        | Production-grade (Caterpillar, Wenco, Modular) |
| **Neural networks for grade prediction** | Predict ore grade from sensor data (XRF, NIR) at the mine face or on conveyor        | Growing adoption                               |
| **Reinforcement learning for mining**    | Adaptive mine planning that responds to grade variability and equipment availability | Emerging                                       |
| **Process control AI (flotation)**       | Optimise reagent dosing, air flow, and cell level in flotation circuits              | Proven                                         |
| **Computer vision for geology**          | Classify rock types, fracture patterns, and ore boundaries from drill core images    | Emerging                                       |

!!! info "The Grade Variability Challenge"
Unlike manufacturing, mining deals with a naturally variable feedstock — the ore body. Grade can change dramatically over metres. AI's ability to predict and adapt to this variability in real time is what makes it transformational for mining.

---

## Data Requirements & Sensors

| Data Type               | Sources                                              | Frequency       | Notes                                                      |
| ----------------------- | ---------------------------------------------------- | --------------- | ---------------------------------------------------------- |
| Drill-hole assays       | Exploration and production drilling                  | Per hole/sample | Chemistry, mineralogy — the foundation of ore body models  |
| Blast-hole data         | Pre-blast sampling, measurement-while-drilling (MWD) | Per hole        | Higher resolution grade estimation for short-term planning |
| Online analysis         | XRF, NIR, PGNAA on conveyor belts                    | Continuous      | Real-time grade measurement for blending and sorting       |
| Fleet GPS/telemetry     | Onboard GPS, CAN bus data                            | 1-10 Hz         | Position, speed, payload, fuel, engine status              |
| Survey data             | Drones, LiDAR, total stations                        | Weekly-monthly  | Pit topography, stockpile volumes                          |
| Processing data         | PLC/DCS historians                                   | 1 Hz            | Flotation, crushing, grinding, pelletising parameters      |
| Weather and environment | Meteorological stations, dust monitors               | Hourly          | Affects blasting, hauling, dust management                 |

---

## What Competitors Are Doing

### Vale — Autonomous Fleet and AI Centre

Vale operates **90+ autonomous trucks, drills, and dozers** across its mining operations. The company has established an AI Centre that applies ML to ore grade prediction, fleet dispatch, and process optimisation. Vale's pelletising operations alone save approximately **$3M/year per plant** through AI-driven process optimisation of temperature profiles and binder dosing.

### BHP — Escondida Mine (Chile)

BHP's Escondida copper mine has used AI to achieve significant resource efficiency improvements, including **3 gigalitres of water savings** and **118 GWh of energy savings**. While this is a copper mine, the AI techniques (process optimisation, water/energy management) are directly transferable to iron ore operations.

### Anglo American — Quellaveco (Peru)

Anglo American's Quellaveco copper mine is designed as a **100% digital mine from inception** — with fully integrated data platforms, autonomous equipment capability, and AI-driven planning. This greenfield approach demonstrates what is possible when digital and AI are designed in from the start, rather than retrofitted.

---

## Current State at OYAK

| Capability                     | Status                             | Gap                                                   |
| ------------------------------ | ---------------------------------- | ----------------------------------------------------- |
| Ermaden Digital Center Project | Announced / early stage            | Scope and timeline unclear; no AI component specified |
| Ermaden fleet management       | Basic dispatch                     | No AI-optimised fleet dispatch                        |
| Ore grade prediction           | Traditional geostatistical methods | No ML-enhanced grade prediction                       |
| $750M Anadolu Pelletizing      | Under construction / planning      | No AI embedded in design                              |
| Beneficiation optimisation     | Standard process control           | No AI-driven flotation or magnetic separation control |
| Turkey's iron ore position     | 38% of domestic supply (Ermaden)   | Massive strategic asset; underdigitised               |

!!! danger "Weakest Link"
Ermaden is **OYAK's weakest link in digitalisation and AI**. While Erdemir and Isdemir have progressed with L2 automation, quality vision, and analytics programmes, Ermaden remains at a basic level of digital maturity. Given that Ermaden controls 38% of Turkey's iron ore supply and the $750M Anadolu Pelletizing investment is underway, this gap represents both a significant risk and an enormous opportunity.

---

## Implementation Challenges

1. **Remote, harsh operating environment** — Mines are often in remote locations with limited connectivity, extreme weather, and challenging terrain; edge computing and ruggedised systems are essential
2. **Data infrastructure from scratch** — Unlike the steel plants, Ermaden may lack basic data infrastructure (historians, network, sensors); the foundation must be built before AI
3. **Geological uncertainty** — Ore body models are inherently uncertain; AI must work with this uncertainty rather than assuming precision
4. **Skills gap** — Mining engineers at Ermaden may have limited exposure to AI and data science; significant capability building is needed
5. **Scale considerations** — Ermaden's mines may be smaller than the massive operations (like Vale's Carajas or BHP's Escondida) where AHS economics work best; right-sizing solutions is important
6. **Integration with steel plants** — Optimising mining operations in isolation is suboptimal; mine-to-mill coordination with Erdemir/Isdemir is key to total value chain optimisation

---

## Expected KPIs

| KPI                        | Baseline          | Target                             | Benchmark                               |
| -------------------------- | ----------------- | ---------------------------------- | --------------------------------------- |
| Ore recovery rate          | Current %         | 3-5 pp improvement                 | Industry: significant variation by mine |
| Grade prediction accuracy  | Current RMSE      | 20-30% improvement                 | ML vs traditional geostatistics         |
| Fleet utilisation          | Current %         | 10-15% increase                    | Vale: 15% operational gain              |
| Energy per tonne mined     | Current kWh/tonne | 5-10% reduction                    | BHP: 118 GWh saved at Escondida         |
| Pellet quality consistency | Current sigma     | 30% improvement in spec compliance | Vale: $3M/yr/plant                      |
| Water consumption          | Current m3/tonne  | 10-15% reduction                   | BHP: 3 GL saved                         |

---

## Microsoft Technology Mapping

| Component                | Azure Service                  | Role                                                                       |
| ------------------------ | ------------------------------ | -------------------------------------------------------------------------- |
| Mine data platform       | **Microsoft Fabric**           | Unified data lakehouse for geology, fleet, process, and environmental data |
| IoT connectivity         | **Azure IoT Hub + IoT Edge**   | Connect sensors and equipment in remote, low-connectivity environments     |
| Fleet management         | **Azure Maps + Azure ML**      | GPS tracking, dispatch optimisation, route planning                        |
| ML model development     | **Azure Machine Learning**     | Grade prediction, process optimisation, fleet analytics                    |
| Geospatial analytics     | **Azure Maps + Azure Synapse** | Geological modelling, drone survey processing                              |
| Edge computing           | **Azure Stack Edge**           | AI inference in remote mine locations with limited cloud connectivity      |
| Environmental monitoring | **Azure IoT + Power BI**       | Dust, water, emissions monitoring and compliance reporting                 |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                                                      | Expected Impact                                               |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | Fleet GPS tracking and basic dispatch analytics at key Ermaden sites                            | 5% fleet utilisation improvement; baseline data collection    |
| :material-chart-line: **Scale Win** (12-24 months)           | ML-enhanced ore grade prediction; AI-optimised fleet dispatch; pelletising process optimisation | 10% productivity improvement; $3M+/year pelletising savings   |
| :material-rocket-launch: **Transformational** (24-48 months) | Digital mine: integrated geology-to-pellet AI platform; autonomous equipment readiness          | Step-change in mining productivity; mine-to-mill optimisation |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Ermaden Digital Foundation"
What is the current state of digital infrastructure at Ermaden's mines (connectivity, sensors, data systems)? What minimum infrastructure investment is needed before AI can be deployed? Should the Ermaden Digital Center Project prioritise data infrastructure over AI applications?

!!! question "Discussion 2: Anadolu Pelletizing AI"
The $750M Anadolu Pelletizing investment is OYAK's largest mining-related capital project. Vale saves $3M/year per pelletising plant through AI optimisation. What AI capabilities should be specified in the Anadolu Pelletizing engineering and procurement process now — before construction is complete?

!!! question "Discussion 3: Mine-to-Mill Value Chain"
Ermaden's iron ore feeds Erdemir and Isdemir. Today, how is ore quality information communicated from mine to steel plant? Could real-time grade prediction at the mine enable better blast furnace burden planning at the steel plants, reducing both mining waste and steelmaking energy?

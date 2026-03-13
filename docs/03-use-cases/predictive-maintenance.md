# Predictive Maintenance

## Description

Predictive maintenance (PdM) uses AI to forecast equipment failures before they occur, enabling maintenance teams to intervene at the optimal time — avoiding both unplanned breakdowns (too late) and unnecessary scheduled maintenance (too early). In heavy industry, where a single unplanned stoppage on a blast furnace or hot strip mill can cost hundreds of thousands of dollars per hour, PdM is one of the highest-ROI AI applications.

Key sub-domains include:

- **Condition monitoring** — Continuous tracking of equipment health indicators (vibration, temperature, current, oil quality) with ML-based anomaly detection
- **Prescriptive maintenance** — Not just predicting failure but recommending the optimal maintenance action, timing, and resource allocation
- **Fleet PdM** — Applying predictive models across fleets of similar equipment (haul trucks, pumps, motors) to identify systemic issues and optimise fleet-wide maintenance schedules
- **Spares coupling** — Linking failure predictions to spare parts inventory to ensure availability without overstocking

---

## AI Techniques

| Technique                                 | Application                                                                           | Maturity          |
| ----------------------------------------- | ------------------------------------------------------------------------------------- | ----------------- |
| **Anomaly detection (autoencoders)**      | Learn normal operating patterns and flag deviations as early failure indicators       | Production-grade  |
| **Gradient boosting (XGBoost, LightGBM)** | Classify failure modes from multi-sensor feature vectors                              | Widely deployed   |
| **Survival analysis / RUL models**        | Estimate remaining useful life (RUL) of components under current operating conditions | Proven            |
| **Digital twins for maintenance**         | Simulate stress/wear accumulation to predict component degradation                    | Emerging          |
| **NLP on maintenance logs**               | Extract failure modes, root causes, and corrective actions from free-text work orders | Growing adoption  |
| **Graph neural networks**                 | Model dependencies between subsystems to predict cascading failures                   | Research/emerging |

!!! info "The RUL Challenge"
Remaining Useful Life estimation is the holy grail of PdM but requires run-to-failure data, which is rare in practice. Most implementations start with anomaly detection (detecting degradation) rather than RUL estimation (predicting time to failure).

---

## Data Requirements & Sensors

| Data Type            | Sources                                 | Frequency                                  | Notes                                              |
| -------------------- | --------------------------------------- | ------------------------------------------ | -------------------------------------------------- |
| Vibration            | Accelerometers (online/offline)         | 1 kHz - 50 kHz (raw); daily/weekly spectra | Most informative for rotating equipment            |
| Temperature          | Thermocouples, IR cameras               | 1 Hz - 1 min                               | Bearing, motor winding, hydraulic oil              |
| Current / power      | Motor current signature analysis (MCSA) | 1 kHz+                                     | Detects rotor bar cracks, load imbalance           |
| Oil debris / quality | Online particle counters, lab analysis  | Continuous / monthly                       | Wear metal analysis for gearboxes                  |
| Acoustic emission    | Ultrasonic sensors                      | 100 kHz+                                   | Crack propagation, leak detection                  |
| Operating context    | L1/L2 systems, production schedules     | Per cycle/heat                             | Load, speed, ambient conditions affect degradation |
| Maintenance history  | EAM/CMMS (e.g., Maximo, SAP PM)         | Event-driven                               | Work orders, failure codes, corrective actions     |

!!! warning "Sensor Coverage Gap"
Many critical assets in steel plants have offline (route-based) vibration monitoring with monthly intervals. This is insufficient for PdM — continuous online monitoring with at least daily data points is required for ML models to detect early degradation patterns.

---

## What Competitors Are Doing

### Tata Steel — AMDC (Advanced Manufacturing & Data Centre)

Tata Steel's AI-powered maintenance platform has achieved **20% reduction in unplanned downtime** and **15% reduction in maintenance costs** across targeted assets. The AMDC ingests data from thousands of sensors and applies anomaly detection and RUL models to prioritise maintenance interventions.

### ArcelorMittal — Sentinel Platform

ArcelorMittal's Sentinel platform provides ML-based anomaly detection for critical rolling mill equipment. Pilot deployments achieved **near-100% success rate** in detecting failures before they caused unplanned stops, with lead times of days to weeks. The platform is being scaled across the company's global footprint.

### Vale — Fleet Predictive Maintenance

Vale applies PdM across **60% of its mobile fleet** at **15 operations** globally. The system monitors haul trucks, shovels, and locomotives using onboard sensors and ML models. Vale's railway PdM system achieves **85% accuracy in predicting rail fractures**, enabling preventive intervention before derailments.

---

## Current State at OYAK

| Capability                        | Status                           | Gap                                                      |
| --------------------------------- | -------------------------------- | -------------------------------------------------------- |
| IBM Maximo AI/IoT at Isdemir      | Deployed for asset management    | AI capabilities not fully utilised for predictive models |
| Erdemir 24/7 condition monitoring | Operational vibration monitoring | No predictive ML models; reactive/time-based maintenance |
| Fleet PdM (Ermaden)               | Not implemented                  | No sensor infrastructure on mining fleet                 |
| Maintenance work order analytics  | Manual analysis                  | No NLP extraction of failure patterns from work orders   |
| Spares optimisation               | Basic min/max inventory          | No coupling of failure predictions to spares demand      |

!!! note "OYAK Opportunity"
Isdemir's IBM Maximo deployment provides the data infrastructure foundation. The immediate opportunity is to layer ML-based anomaly detection on top of existing sensor data for the top 20 critical assets (by downtime cost) at both Erdemir and Isdemir.

---

## Implementation Challenges

1. **Insufficient failure labels** — Most maintenance data is recorded as "corrective" without detailed failure mode classification; supervised learning requires labelled historical failures
2. **Sensor retrofitting costs** — Adding continuous online vibration monitoring to hundreds of assets requires significant capex; prioritise by criticality
3. **Data silos** — Vibration data in one system, EAM in another, process data in a third; creating a unified asset health feature store is essential
4. **False positive management** — Too many false alarms erode operator trust; precision must be high (>90%) before deployment
5. **Maintenance process integration** — PdM predictions are useless if the maintenance planning process cannot absorb and act on them within the recommended timeframe
6. **Change management** — Moving from time-based to condition-based maintenance requires rewriting maintenance strategies, retraining planners, and updating KPIs

---

## Expected KPIs

| KPI                                   | Baseline             | Target             | Benchmark                         |
| ------------------------------------- | -------------------- | ------------------ | --------------------------------- |
| Unplanned downtime                    | Current hours/year   | 10-20% reduction   | Tata: 20% reduction               |
| Maintenance cost                      | Current spend        | 15-25% reduction   | Tata: 15% reduction               |
| OEE (Overall Equipment Effectiveness) | Current %            | 3-5 pp improvement | Industry benchmark                |
| Mean Time Between Failures (MTBF)     | Current hours        | 20-30% increase    | —                                 |
| Spare parts inventory value           | Current value        | 10-15% reduction   | —                                 |
| False positive rate                   | N/A (new capability) | <10%               | ArcelorMittal Sentinel: near-zero |

---

## Microsoft Technology Mapping

| Component                  | Azure Service              | Role                                                                           |
| -------------------------- | -------------------------- | ------------------------------------------------------------------------------ |
| Sensor data ingestion      | **Azure IoT Hub**          | Secure, scalable ingestion of vibration, temperature, and current data         |
| Edge processing            | **Azure IoT Edge**         | Local anomaly detection for low-latency alerts; data compression for bandwidth |
| ML model development       | **Azure Machine Learning** | Autoencoder training, survival models, automated retraining                    |
| Stream processing          | **Azure Stream Analytics** | Real-time anomaly scoring on sensor data streams                               |
| Data storage & integration | **Microsoft Fabric**       | Unified lakehouse for sensor, EAM, and process data                            |
| Visualisation              | **Power BI**               | Asset health dashboards, maintenance backlog prioritisation                    |
| Work order intelligence    | **Azure OpenAI Service**   | NLP extraction of failure modes from maintenance text                          |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                                | Expected Impact                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------------------- | --------------------------------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | Anomaly detection on top 20 critical assets using existing vibration data | 10% unplanned downtime reduction on targeted assets             |
| :material-chart-line: **Scale Win** (6-18 months)            | Enterprise PdM platform with RUL models, integrated with Maximo           | 15-20% maintenance cost reduction                               |
| :material-rocket-launch: **Transformational** (18-36 months) | Fleet-wide PdM including Ermaden mining equipment, spares coupling        | 25% total maintenance cost reduction, near-zero unplanned stops |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Critical Asset Prioritisation"
Which 20 assets at Erdemir and Isdemir cause the most unplanned downtime (in hours and cost)? Do we have continuous monitoring data for all of them, or are some still on route-based schedules?

!!! question "Discussion 2: Maximo AI Activation"
IBM Maximo at Isdemir includes AI/IoT capabilities. What specific AI features are currently activated? What would it take to deploy ML-based anomaly detection using Maximo's built-in capabilities vs building custom models on Azure?

!!! question "Discussion 3: From Predictive to Prescriptive"
Knowing that a bearing will fail in 14 days is useful. But can we automatically generate a work order, check spares availability, and schedule the intervention in the next planned window? What process changes are needed to close this loop?

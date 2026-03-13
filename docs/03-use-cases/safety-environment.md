# Safety & Environment

## Description

Safety and environmental AI applies computer vision, sensor fusion, and predictive analytics to protect workers, prevent accidents, and monitor environmental compliance in mining and steelmaking operations. These are among the most hazardous industrial environments, with risks ranging from molten metal splashes and confined space hazards to vehicle-pedestrian interactions and geotechnical instability.

Key sub-domains include:

- **PPE and zone compliance** — Computer vision to detect workers without required personal protective equipment or entering restricted/hazardous zones
- **Geotechnical monitoring** — AI-driven analysis of slope stability, tailings dam integrity, and ground movement using satellite, drone, and ground-based sensors
- **Proximity detection** — Sensor fusion (GNSS, RF, radar, LiDAR) to prevent vehicle-pedestrian and vehicle-vehicle collisions in mines and steel plant yards
- **Worker fatigue and alertness** — Camera-based or wearable-based detection of driver fatigue, drowsiness, and distraction in mobile equipment operators

---

## AI Techniques

| Technique                                 | Application                                                                                 | Maturity         |
| ----------------------------------------- | ------------------------------------------------------------------------------------------- | ---------------- |
| **Object detection (YOLO, Faster R-CNN)** | PPE detection, zone intrusion, vehicle-pedestrian proximity                                 | Production-grade |
| **Pose estimation**                       | Detect unsafe postures, ergonomic risk, slip/trip/fall events                               | Growing adoption |
| **Sensor fusion (GNSS + RF + radar)**     | Proximity detection and collision avoidance for vehicles                                    | Production-grade |
| **Time-series anomaly detection**         | Geotechnical sensor data (piezometers, inclinometers, InSAR)                                | Proven           |
| **Predictive risk scoring**               | Combine leading indicators (near-misses, observations, weather) to predict high-risk shifts | Emerging         |
| **NLP on incident reports**               | Extract root causes, patterns, and trends from safety investigation texts                   | Growing adoption |

!!! info "Leading vs Lagging Indicators"
Traditional safety management relies on lagging indicators (injuries, fatalities). AI enables a shift to leading indicators — detecting near-misses, unsafe behaviours, and precursor conditions before incidents occur. This is the fundamental paradigm shift.

---

## Data Requirements & Sensors

| Data Type            | Sources                                       | Frequency        | Notes                                                       |
| -------------------- | --------------------------------------------- | ---------------- | ----------------------------------------------------------- |
| Video feeds          | Fixed CCTV, mobile cameras, body cameras      | Continuous       | Coverage of key zones (hot metal, loading, confined spaces) |
| Geotechnical sensors | Piezometers, inclinometers, extensometers     | 1 min - hourly   | Critical for tailings and slope stability                   |
| Satellite / InSAR    | Radar interferometry (Sentinel-1, TerraSAR-X) | Weekly - monthly | Millimetre-scale ground movement detection                  |
| GPS/GNSS tracking    | Vehicle and worker positioning                | 1 Hz             | For proximity detection and zone compliance                 |
| Wearable data        | Smart watches, fatigue detection cameras      | Continuous       | Heart rate, movement patterns, eye tracking                 |
| Incident reports     | Safety management system                      | Event-driven     | Free text — valuable for NLP analysis                       |
| Weather data         | Meteorological stations                       | Hourly           | Wind, temperature, visibility affect risk levels            |

---

## What Competitors Are Doing

### Tata Steel — Suraksha Safety Platform

Tata Steel's Suraksha platform covers **100,000+ workers** across operations using RFID tracking and analytics. The system monitors worker location, zone compliance, and working hours to identify fatigue risk. Integrated with safety observations and near-miss data, it provides predictive risk scoring for each shift and work area.

### Vale — Geotechnical Monitoring Centres

After the Brumadinho tailings dam disaster, Vale invested **R$9 billion** (approximately $1.8B) in safety, establishing **4 Geotechnical Monitoring Centres** that use AI to analyse data from thousands of sensors across tailings dams and slopes. The system provides 24/7 automated monitoring with escalation protocols, and Vale has deployed **robots for dam operations** to remove workers from hazardous areas.

### Vale — Robotic Dam Operations

Vale uses robots for inspection and maintenance operations on tailings dams, removing human workers from high-risk areas entirely. This represents the safety end-state: not just detecting hazards but eliminating human exposure to them.

---

## Current State at OYAK

| Capability                           | Status                                     | Gap                                             |
| ------------------------------------ | ------------------------------------------ | ----------------------------------------------- |
| Ersem unmanned crane                 | Award-winning (MESS Digital OHS 1st place) | Isolated success; not scaled                    |
| Isdemir OHS risk assessment software | Operational                                | Basic risk scoring; no predictive AI            |
| Erdemir AI-based mask recognition    | Deployed during COVID                      | Demonstrated CV capability; not extended to PPE |
| Erdemir digital DMR III radio        | GPS + man-down detection                   | No integration with analytics platform          |
| Ermaden geotechnical monitoring      | Basic instrumentation                      | No AI-based analysis; no monitoring centre      |

!!! note "OYAK Opportunity"
The Erdemir mask recognition system proved that computer vision for safety works in OYAK's environment. Extending this to full PPE detection (hard hat, high-vis, safety glasses, gloves) across both plants is a high-impact, low-risk quick win. The Ersem unmanned crane demonstrates commitment to removing workers from hazards.

---

## Implementation Challenges

1. **Privacy concerns** — Worker monitoring with cameras and wearables raises significant privacy and labour relations issues; transparent policies and worker council engagement are essential
2. **Camera coverage and harsh environments** — Steel plant environments (heat, dust, vibration, steam) degrade cameras rapidly; ruggedised, self-cleaning housings are required
3. **False alarm fatigue** — High false positive rates in PPE detection (e.g., detecting a hard hat as missing due to camera angle) erode trust; precision must exceed 95%
4. **Integration with safety management** — AI detections must trigger actionable workflows (alerts, work stoppages, investigations) through the existing safety management system
5. **Geotechnical complexity at Ermaden** — Mining operations require specialised geotechnical AI that integrates multiple sensor types; this is a different capability from steel plant safety
6. **Regulatory compliance** — Safety AI systems may need to meet regulatory standards for safety-critical systems; validation and certification requirements vary by jurisdiction

---

## Expected KPIs

| KPI                          | Baseline                     | Target                                  | Benchmark                       |
| ---------------------------- | ---------------------------- | --------------------------------------- | ------------------------------- |
| Near-miss detection rate     | Current reporting rate       | 3-5x increase in identified near-misses | —                               |
| TRIFR / LTIFR                | Current rate                 | 20-30% reduction                        | Industry benchmark              |
| Zone intrusion events        | Unknown (unmonitored)        | 90%+ detection, 50% reduction in events | —                               |
| PPE compliance rate          | Audit-based (periodic)       | Continuous monitoring; 95%+ compliance  | —                               |
| Fatigue-related incidents    | Current rate                 | 50% reduction                           | —                               |
| Geotechnical alert lead time | Current detection capability | Hours-to-days advance warning           | Vale: 24/7 automated monitoring |

---

## Microsoft Technology Mapping

| Component             | Azure Service              | Role                                                                   |
| --------------------- | -------------------------- | ---------------------------------------------------------------------- |
| Video analytics       | **Azure AI Vision**        | PPE detection, zone intrusion, pose estimation at scale                |
| Edge inference        | **Azure IoT Edge**         | Low-latency safety alerts on-premise; works without cloud connectivity |
| IoT data ingestion    | **Azure IoT Hub**          | Geotechnical sensors, wearables, GPS tracking data                     |
| Geospatial analytics  | **Azure Maps + Azure ML**  | Geotechnical risk mapping, InSAR data processing                       |
| Incident analytics    | **Azure OpenAI Service**   | NLP analysis of incident reports for root cause patterns               |
| Safety dashboards     | **Power BI**               | Real-time safety KPIs, heat maps, trend analysis                       |
| Alerting and workflow | **Power Automate + Teams** | Automated escalation workflows for safety events                       |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                                             | Expected Impact                                      |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | PPE detection CV system at 5 key locations (extending mask recognition capability)     | 90%+ PPE compliance; 50% reduction in PPE violations |
| :material-chart-line: **Scale Win** (6-18 months)            | Integrated safety platform: zone monitoring, fatigue detection, near-miss analytics    | 20% TRIFR reduction; 3x near-miss identification     |
| :material-rocket-launch: **Transformational** (18-36 months) | Predictive safety: risk scoring per shift/zone; Ermaden geotechnical monitoring centre | Proactive hazard elimination; zero-harm trajectory   |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Extending Mask Recognition"
Erdemir's COVID-era mask recognition system proved computer vision works in the plant environment. What would it take to extend this to full PPE detection (hard hat, high-vis, safety glasses, gloves, hearing protection) at critical locations?

!!! question "Discussion 2: Worker Privacy Balance"
AI-based safety monitoring (cameras, wearables, location tracking) raises legitimate privacy concerns. How should OYAK engage with workers and unions to design a system that improves safety without creating a surveillance culture? What are the red lines?

!!! question "Discussion 3: Ermaden Geotechnical Risk"
Ermaden operates open-pit and underground mines. What geotechnical monitoring infrastructure exists today? Given Vale's R$9B investment post-Brumadinho, what level of investment in AI-based geotechnical monitoring is appropriate for Ermaden's risk profile?

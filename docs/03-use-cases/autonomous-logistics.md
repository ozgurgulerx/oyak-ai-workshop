# Autonomous Logistics

## Description

Autonomous logistics in mining and steelmaking uses AI-driven perception, planning, and control systems to operate vehicles, cranes, and robots with minimal or no human intervention. This encompasses everything from fully autonomous haul trucks in open-pit mines to unmanned overhead cranes in steel plant yards, and represents the "Act" stage of the AI intelligence cycle — where AI directly executes physical actions.

Key sub-domains include:

- **Unmanned cranes** — Autonomous overhead cranes for slab/coil handling in steel plant yards, reducing operator exposure to hazards and improving throughput consistency
- **Autonomous haulage systems (AHS)** — Self-driving haul trucks in open-pit mines, operating 24/7 without operator fatigue or shift changes
- **Yard optimisation** — AI-driven optimisation of slab/coil storage locations, retrieval sequences, and transport routes within steel plant yards
- **Inspection robots** — Autonomous robots (ground-based, aerial drones) for equipment inspection in hazardous or hard-to-reach areas

---

## AI Techniques

| Technique                                      | Application                                                                                 | Maturity                        |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------- |
| **Perception (LiDAR + camera fusion)**         | Obstacle detection, terrain mapping, load identification for autonomous vehicles and cranes | Production-grade (mining)       |
| **Path planning (A\*, RRT, lattice planners)** | Compute collision-free paths for vehicles and crane traversals                              | Production-grade                |
| **Traffic management / fleet dispatch**        | Coordinate multiple autonomous vehicles to avoid conflicts and maximise throughput          | Production-grade (mining)       |
| **Reinforcement learning for control**         | Adaptive crane and vehicle control that learns optimal trajectories                         | Emerging                        |
| **Computer vision for load identification**    | Identify slab/coil dimensions, markings, and condition for automated handling               | Growing adoption                |
| **Digital twin for simulation**                | Test and validate autonomous behaviours in simulation before deployment                     | Essential for safety validation |

!!! info "Autonomy Levels"
Like self-driving cars, industrial autonomy operates on a spectrum: **Level 1** (operator assist), **Level 2** (partial automation with human oversight), **Level 3** (conditional automation — human fallback), **Level 4** (full automation in defined area), **Level 5** (full automation anywhere). Most steel plant applications target Level 3-4; mining AHS is at Level 4.

---

## Data Requirements & Sensors

| Data Type          | Sources                                   | Frequency     | Notes                                            |
| ------------------ | ----------------------------------------- | ------------- | ------------------------------------------------ |
| LiDAR point clouds | 3D LiDAR scanners (vehicle/crane mounted) | 10-20 Hz      | Primary perception sensor for obstacle detection |
| Camera images      | Stereo/mono cameras, thermal cameras      | 30-60 Hz      | Object classification, sign/marking recognition  |
| GPS/GNSS + IMU     | RTK-GPS, inertial measurement unit        | 10-100 Hz     | Centimetre-accurate positioning                  |
| Radar              | Short/medium range radar                  | 10-20 Hz      | Works in dust, rain, fog — complements LiDAR     |
| Load data          | Crane load cells, vehicle payload sensors | Per lift/load | Weight, balance, load identification             |
| Yard inventory     | Warehouse management system, MES          | Real-time     | Slab/coil locations, retrieval priorities        |
| Fleet telemetry    | Vehicle CAN bus data                      | 1-10 Hz       | Speed, fuel, engine status, tyre pressure        |

---

## What Competitors Are Doing

### Vale — Autonomous Mining Fleet

Vale operates **90+ autonomous pieces of equipment** across its mining operations, including haul trucks, drills, and dozers. The autonomous fleet has achieved **zero accidents**, a **15% operational gain** (increased utilisation), and **7.5% fuel reduction** (smoother driving, optimal routes). Vale's Carajas mine in Brazil is the flagship site for autonomous haulage.

### POSCO — Unmanned Cranes

POSCO developed unmanned crane technology for its steel plant yards and has successfully **sold the technology to Baosteel** (China), demonstrating both operational value and commercial potential. The cranes use LiDAR and camera-based perception to identify and handle slabs/coils without human operators, improving safety and throughput consistency.

### POSCO — Boston Dynamics Spot

POSCO deploys **Boston Dynamics Spot robots** for inspection of hazardous areas within its steelworks, including areas with high temperatures, toxic gases, or confined spaces. The robots carry thermal cameras, gas sensors, and visual inspection equipment, performing routine inspections that previously required human workers in PPE.

### ArcelorMittal — Yard Optimization Brain

ArcelorMittal's Yard Optimization Brain uses AI to optimise slab storage and retrieval in steel plant yards. By intelligently placing slabs based on predicted retrieval sequences and crane travel distances, the system reduces crane movements, improves throughput, and minimises the risk of handling the wrong slab.

---

## Current State at OYAK

| Capability                  | Status                         | Gap                                            |
| --------------------------- | ------------------------------ | ---------------------------------------------- |
| Ersem unmanned crane        | Award-winning, live deployment | Isolated to one crane; not scaled across yards |
| Isdemir robot crane         | Testing phase                  | Early stage; results not yet validated         |
| Autonomous mining (Ermaden) | Not implemented                | No autonomous vehicles; no AHS roadmap         |
| Yard optimisation           | Manual planning                | No AI-based storage/retrieval optimisation     |
| Inspection robots           | Not deployed                   | No drones or ground robots for inspection      |

!!! success "OYAK Strength"
The Ersem unmanned crane is a genuine competitive advantage — it won the MESS Digital OHS first prize and demonstrates that OYAK can develop and deploy autonomous systems. The challenge is scaling this capability across all crane operations and extending the approach to other autonomous systems.

---

## Implementation Challenges

1. **Safety certification** — Autonomous systems operating near humans require extensive safety validation, risk assessment, and regulatory compliance; this is the primary barrier to deployment
2. **Mixed traffic environments** — Steel plant yards have human workers, manual vehicles, and rail operations sharing space with autonomous systems; coexistence is complex
3. **Environmental conditions** — Dust, heat, rain, and steam in steel plants and mines degrade sensors; robust perception systems with sensor redundancy are essential
4. **Infrastructure investment** — AHS requires mine roads built to specification, GPS base stations, and communication networks; significant upfront capex
5. **Vendor dependency** — Major AHS vendors (Caterpillar, Komatsu) provide proprietary, closed systems; avoiding lock-in requires careful vendor selection
6. **Change management** — Autonomous systems change the role of operators from direct control to supervision; workforce transition planning is essential

---

## Expected KPIs

| KPI                              | Baseline             | Target                           | Benchmark                  |
| -------------------------------- | -------------------- | -------------------------------- | -------------------------- |
| Safety incidents (crane/vehicle) | Current rate         | Zero autonomous-caused incidents | Vale: zero accidents       |
| Equipment utilisation            | Current %            | 10-15% increase                  | Vale: 15% operational gain |
| Cycle time variability           | Current std dev      | 50% reduction in variability     | —                          |
| Fuel consumption (mining)        | Current litres/tonne | 5-8% reduction                   | Vale: 7.5% fuel reduction  |
| Crane throughput                 | Current lifts/hour   | 10-20% increase                  | POSCO: commercial-grade    |
| Tyre life (mining trucks)        | Current hours        | 15-20% extension                 | Industry benchmark         |

---

## Microsoft Technology Mapping

| Component            | Azure Service              | Role                                                                                   |
| -------------------- | -------------------------- | -------------------------------------------------------------------------------------- |
| IoT connectivity     | **Azure IoT Hub**          | Secure bidirectional communication with autonomous systems                             |
| Edge computing       | **Azure IoT Edge**         | On-vehicle/crane ML inference; operates in disconnected scenarios                      |
| Fleet management     | **Azure Maps + Azure IoT** | Real-time fleet tracking, geofencing, route optimisation                               |
| Digital twin         | **Azure Digital Twins**    | Simulate yard layouts, vehicle paths, and crane operations for planning and validation |
| ML model training    | **Azure Machine Learning** | Train perception and planning models; simulation-based testing                         |
| Telemetry analytics  | **Microsoft Fabric**       | Fleet telemetry analysis, performance benchmarking                                     |
| Operations dashboard | **Power BI**               | Real-time fleet status, utilisation metrics, safety monitoring                         |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                              | Expected Impact                                          |
| ------------------------------------------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | AI-based yard optimisation (slab/coil storage and retrieval sequencing) | 10% crane utilisation improvement; fewer mis-picks       |
| :material-chart-line: **Scale Win** (12-24 months)           | Scale unmanned crane technology across Erdemir and Isdemir yards        | 15% throughput increase; zero operator injuries in yards |
| :material-rocket-launch: **Transformational** (24-48 months) | Autonomous haulage pilot at Ermaden; inspection drone fleet             | Step-change in mining productivity and safety            |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Scaling Unmanned Cranes"
The Ersem unmanned crane is proven. What are the technical and organisational barriers to deploying unmanned crane technology across all major crane operations at Erdemir and Isdemir? How many cranes are candidates for automation?

!!! question "Discussion 2: Ermaden Autonomous Mining"
Vale's 90+ autonomous vehicles demonstrate that AHS is mature for open-pit mining. Is Ermaden's scale and mine configuration suitable for autonomous haulage? What would a feasibility study look like, and who are the potential technology partners?

!!! question "Discussion 3: Inspection Robotics"
Boston Dynamics Spot robots inspect hazardous areas at POSCO. What are the top 10 most dangerous or hard-to-reach inspection points at Erdemir, Isdemir, and Ermaden? Could drones or ground robots replace human inspectors at these locations?

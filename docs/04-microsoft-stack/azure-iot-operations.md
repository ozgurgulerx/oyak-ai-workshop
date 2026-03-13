# Azure IoT Operations: The Edge Data Plane

## What It Is

Azure IoT Operations is a **unified data plane for the industrial edge**, running on Azure Arc-enabled Kubernetes. It provides the infrastructure to connect plant-floor OT systems to cloud analytics and AI services without requiring replacement of existing automation.

Think of it as the bridge between Level 2 (control systems) and the cloud data platform --- a consistent, manageable, secure layer that sits between the plant floor and the enterprise.

---

## Core Components

| Component                        | What It Does                                                                                                                                                                                   |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Edge-native MQTT Broker**      | High-performance message broker running at the edge. Handles OT device communication with low latency and high reliability. Supports MQTT v5 with industrial-grade QoS.                        |
| **OPC UA Connectors (via Akri)** | Connect to PLCs, SCADA systems, historians, and other Level 2 devices using OPC UA. Akri provides dynamic device discovery --- new equipment is detected and connected automatically.          |
| **Data Flows**                   | Transform, filter, contextualise, and route data at the edge before sending to the cloud. Reduces bandwidth, adds operational context, and ensures only relevant data reaches OneLake.         |
| **Operations Experience UI**     | OT-facing web interface for monitoring edge deployments, managing connectors, viewing data flows, and troubleshooting connectivity issues. Designed for operations teams, not cloud engineers. |

---

## Architecture

```
Plant Floor (Level 0-2)
  │
  ├── PLCs (Siemens S7, Allen-Bradley, etc.)
  ├── SCADA / DCS
  ├── Historians (OSIsoft PI, Honeywell PHD)
  ├── Sensors / IoT devices
  │
  ▼
┌─────────────────────────────────────────────┐
│  Azure IoT Operations (Arc-enabled K8s)     │
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │ OPC UA   │  │  MQTT    │  │  Data    │  │
│  │Connectors│→ │  Broker  │→ │  Flows   │  │
│  │ (Akri)   │  │          │  │          │  │
│  └──────────┘  └──────────┘  └──────────┘  │
│                                      │      │
│  ┌──────────────────────────────┐    │      │
│  │  Operations Experience (UI)  │    │      │
│  └──────────────────────────────┘    │      │
└──────────────────────────────────────┼──────┘
                                       │
                                       ▼
                              Microsoft Fabric
                                 (OneLake)
```

---

## Why It Matters for OYAK

### Connects Plant-Floor Data Without Disruption

Azure IoT Operations connects PLC, SCADA, historian, and Level 2 data to cloud analytics **without ripping out existing automation**. This is critical for heavy industry where:

- Production systems cannot tolerate downtime for IT projects
- Existing automation investments (Level 1-2) represent decades of tuning
- OT teams are protective of control system integrity --- rightly so

### Aligns with the Sensor-to-Data-Lake Programme

OYAK started a sensor-to-data-lake programme in 2022. Azure IoT Operations provides the **managed, standardised edge layer** that this programme needs to scale beyond pilot. Instead of bespoke point-to-point integrations per site, there is a single architectural pattern.

### Adaptive Cloud: Consistent Multi-Site Deployment

!!! tip "One Pattern, Many Sites"

    The "adaptive cloud" concept means the same edge configuration can be deployed and managed consistently across multiple sites:

    - **Erdemir** (Eregli) --- flat steel production
    - **Isdemir** (Iskenderun) --- long steel production
    - **Ermaden** --- mining operations
    - **Ersem** --- industrial by-products

    Site-specific parameters (equipment types, protocol versions, network topology) are configured per deployment, but the architecture, tooling, and management plane are shared.

This eliminates the common problem where every factory becomes a unique snowflake with its own integration stack.

---

## What It Replaces

!!! warning "Deprecation Notice"

    Earlier "manufacturing solutions" accelerators that Microsoft offered as preview or early-access programmes were **deprecated in 2025**. These included packaged manufacturing-specific SKUs that attempted to bundle edge connectivity with analytics.

    Azure IoT Operations represents the **durable, general-purpose** approach: a platform-layer edge data plane that partners and customers build on, rather than a fixed manufacturing product.

This deprecation is important context. It signals Microsoft's strategic direction: invest in platform primitives, not vertical point solutions. OYAK should build on the platform layer, not depend on manufacturing-specific preview offerings.

---

## Practical Considerations

**Network requirements**: Azure IoT Operations needs outbound HTTPS connectivity from the edge to Azure Arc. It does not require inbound connectivity to the plant network --- a critical security property for OT environments.

**Kubernetes at the edge**: The Arc-enabled K8s requirement means OYAK needs edge compute infrastructure (physical or virtual) at each site. This is standard server hardware, not specialised OT equipment.

**OPC UA readiness**: The OPC UA connectors assume that plant-floor systems expose OPC UA endpoints. For older equipment that only speaks proprietary protocols, a gateway or protocol converter may be needed at Level 2.

**Data sovereignty**: Data flows can be configured to filter and aggregate at the edge, ensuring that only approved data categories leave the plant network. This addresses common OT security and data governance concerns.

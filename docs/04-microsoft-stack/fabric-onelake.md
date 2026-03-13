# Microsoft Fabric & OneLake: The Data Foundation

## What It Is

**Microsoft Fabric** is a unified analytics platform that brings together Data Factory, Synapse Analytics, and Power BI into a single, governed environment.

**OneLake** is the storage layer underneath Fabric --- a single copy of data for the entire organisation. Every Fabric workload reads from and writes to OneLake. No more copying data between systems, no more reconciliation headaches, no more "which number is right?" debates.

Together, they provide the **data foundation** that everything else in the Microsoft manufacturing stack depends on.

---

## Why It Matters for OYAK

### The Advanced Data Analytics Programme Needs a Platform

OYAK's Advanced Data Analytics Programme has ambitions but lacks a unified data platform. Today:

- SAP S/4HANA data lives in its own world
- OT/historian data sits in plant-level systems
- Vision system data (Cognex, ISRA) is captured but not integrated
- Sensor data from the 2022 data lake programme is siloed

!!! warning "No Data Lake Exists"

    Despite the sensor-to-data-lake programme started in 2022, OYAK does not yet have an operational, governed data lake. Individual data collection efforts exist, but there is no unified platform where OT data, ERP data, quality data, and operational data converge.

    This is the gap that Fabric + OneLake is designed to fill.

### The OYAK Data Unification Challenge

| Data Source          | Current State                                                            | Target State with Fabric                                                                       |
| -------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| **SAP S/4HANA**      | Running on Azure (SAP RISE). Data accessible but not integrated with OT. | SAP data ingested into OneLake via Data Factory pipelines. Joined with operational data.       |
| **BFXpert**          | Process data for blast furnace operations. Local to plant.               | Streamed into OneLake. Contextualised with ISA-95 models. Available for AI and analytics.      |
| **Cognex / ISRA**    | Vision system quality inspection data. Stored locally.                   | Quality images and defect classifications in OneLake. Correlated with process parameters.      |
| **Sensor Data Lake** | Partial implementation from 2022 programme.                              | Sensor streams ingested via Azure IoT Operations into OneLake. Unified with all other sources. |
| **Historian Data**   | OSIsoft PI or equivalent at plant sites. Years of time-series data.      | Historical backfill into OneLake. Real-time streams via IoT Operations.                        |

---

## ISA-95 Contextualisation

Microsoft's factory operations materials have historically emphasised **ISA-95 contextualisation** for OT data. The idea is straightforward:

Raw sensor data (temperature, pressure, speed) is meaningless without context:

- Which **equipment** produced this reading?
- Which **production order** was running?
- Which **material/grade** was being processed?
- Which **shift/crew** was operating?

ISA-95 provides the standard model for this contextualisation. When OT data is enriched with ISA-95 context in Fabric, it becomes queryable in operational terms:

> "Show me temperature profiles for all Grade X heats on Caster 2 during night shift last week"

Instead of:

> "Show me tag PLC_CC2_TEMP_001 values between timestamps A and B"

---

## Reference Patterns

### EMSTEEL (Steel / Building Materials, UAE)

- **Pattern**: Fabric for OT/IT and security data unification
- **Scope**: Pilot in a bounded area, scaling to 11 factories by end of FY26
- **Relevance**: Closest analogue to OYAK --- heavy industry, multiple sites, OT/IT convergence challenge

### Bridgestone (Tire Manufacturing)

- **Pattern**: Fabric with Avanade implementation
- **Scope**: Correlate downtime and rate loss data with production cycle data
- **Outcome**: Cross-plant insight scaling --- what works at one factory can be identified and replicated
- **Relevance**: Multi-plant analytics pattern directly applicable to Erdemir/Isdemir

### Migros Industrie (Food Manufacturing, Switzerland)

- **Pattern**: Fabric for operational data refresh
- **Outcome**: Data update latency reduced from **30 minutes to seconds**
- **Relevance**: Demonstrates the "time-to-insight" improvement that Fabric delivers for production supervisors

---

## OYAK-Specific Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    Microsoft Fabric                         │
│                                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  Data     │  │ Synapse  │  │ Power BI │  │  AI/ML   │  │
│  │ Factory   │  │Analytics │  │          │  │ Endpoints│  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  │
│       │              │             │              │        │
│  ┌────┴──────────────┴─────────────┴──────────────┴────┐  │
│  │                     OneLake                          │  │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌──────────┐  │  │
│  │  │   SAP   │ │ BFXpert │ │ Quality │ │  Sensor  │  │  │
│  │  │  Data   │ │ Process │ │  Vision │ │  Streams │  │  │
│  │  └─────────┘ └─────────┘ └─────────┘ └──────────┘  │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                            │
└────────────────────────────────────────────────────────────┘
         ▲              ▲              ▲              ▲
         │              │              │              │
    SAP RISE       Plant-level     Cognex/ISRA   Azure IoT
    (Azure)        historians      systems       Operations
```

The architecture is conceptually simple: **everything flows into OneLake, everything reads from OneLake.** The complexity is in the ingestion pipelines, the contextualisation logic, and the governance policies --- not in the platform architecture itself.

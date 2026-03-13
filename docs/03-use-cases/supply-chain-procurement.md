# Supply Chain & Procurement

## Description

Supply chain and procurement AI optimises the flow of materials into, through, and out of steel and mining operations — from inbound raw materials (iron ore, scrap, ferroalloys) through internal logistics (ladle movements, slab tracking) to outbound delivery of finished products. In an industry where raw material costs represent 60-70% of production costs, even small improvements in procurement and inventory management deliver outsized financial returns.

Key sub-domains include:

- **Inbound scrap/ore optimisation** — AI-driven scrap grading, supplier selection, and raw material mix optimisation to minimise cost while meeting quality requirements
- **Outbound delivery optimisation** — Route planning, truck/rail scheduling, and delivery date prediction for customer orders
- **Procurement AI** — Predictive analytics for commodity pricing, supplier risk assessment, and spend optimisation
- **Inventory management** — Demand-driven inventory positioning, safety stock optimisation, and working capital reduction

---

## AI Techniques

| Technique                               | Application                                                                           | Maturity         |
| --------------------------------------- | ------------------------------------------------------------------------------------- | ---------------- |
| **Probabilistic forecasting**           | Predict demand with uncertainty quantification; enable risk-aware inventory decisions | Production-grade |
| **Mathematical optimisation (LP/MILP)** | Minimise procurement cost under quality, supply, and logistics constraints            | Proven           |
| **Simulation (Monte Carlo, DES)**       | Model supply chain variability (lead times, quality, disruptions) for risk management | Widely used      |
| **Network digital twins**               | Virtual replica of the supply chain for scenario analysis and optimisation            | Emerging         |
| **NLP for market intelligence**         | Monitor commodity markets, supplier news, and trade policy for early warning          | Growing adoption |
| **Computer vision for scrap grading**   | Classify scrap quality from images to verify supplier declarations                    | Emerging         |

!!! info "Why Probabilistic Forecasting Matters"
Point forecasts ("we will sell 10,000 tonnes next month") are insufficient for supply chain decisions. Probabilistic forecasts ("there is a 90% chance we will sell between 8,500 and 11,500 tonnes") enable optimal safety stock calculations, procurement timing, and capacity planning under uncertainty.

---

## Data Requirements & Sensors

| Data Type        | Sources                                    | Frequency          | Notes                                             |
| ---------------- | ------------------------------------------ | ------------------ | ------------------------------------------------- |
| Customer orders  | ERP, CRM, EDI                              | Real-time          | Order volumes, specifications, delivery dates     |
| Supplier data    | Procurement system, supplier portals       | Per order/shipment | Prices, lead times, quality history               |
| Commodity prices | Market data (LME, scrap indices)           | Daily              | Iron ore, scrap, ferroalloys, energy              |
| Logistics data   | TMS, GPS tracking, port/rail schedules     | Real-time          | Shipment status, vessel tracking, rail allocation |
| Inventory levels | WMS, ERP                                   | Real-time          | Raw material, WIP, finished goods by location     |
| Quality data     | LIMS, incoming inspection                  | Per shipment       | Chemical analysis, physical properties            |
| External signals | Weather, trade policy, economic indicators | Daily/weekly       | Disruption risk, demand signals                   |

---

## What Competitors Are Doing

### Tata Steel — Aashiyana Platform

Tata Steel's Aashiyana digital commerce platform processes approximately **INR 500 crore/month** (approximately $60M/month) in transactions, providing AI-driven product recommendations, dynamic pricing, and delivery optimisation for the retail steel market. The platform demonstrates how digital channels can improve demand visibility and customer service.

### Tata Steel — Anaplan S&OP

Tata Steel uses the **Anaplan platform** for Sales & Operations Planning (S&OP), integrating demand forecasting, production planning, and inventory optimisation into a single decision-making process. AI-enhanced S&OP enables better alignment between sales commitments and production capabilities.

### Vale — Coupa AI Procurement

Vale uses **Coupa's AI-powered procurement platform** to manage approximately **$14 billion in annual spend**. The platform provides AI-driven supplier recommendations, contract optimisation, maverick spending detection, and procurement process automation — delivering significant savings on one of the world's largest mining procurement portfolios.

### Nippon Steel — Raw Material Procurement Optimizer

Nippon Steel has developed an **AI-based raw material procurement optimiser** that considers global ore market conditions, shipping costs and availability, quality requirements for different BF operating conditions, and long-term supply contracts to minimise total procurement cost while ensuring security of supply.

---

## Current State at OYAK

| Capability                        | Status                            | Gap                                               |
| --------------------------------- | --------------------------------- | ------------------------------------------------- |
| Erdemir Online (digital commerce) | Operational B2B platform          | No AI-driven pricing or recommendations           |
| Ersem RFID + vehicle tracking     | Deployed for logistics visibility | Data not used for optimisation                    |
| Raw Material Supply and Planning  | Operational system                | Rule-based; no AI optimisation of mix or sourcing |
| Demand forecasting                | Statistical/manual methods        | No ML-based probabilistic forecasting             |
| Delivery optimisation             | Manual scheduling                 | No AI route/schedule optimisation                 |

!!! note "OYAK Opportunity"
With Erdemir Online providing digital commerce infrastructure and Ersem's RFID tracking providing logistics visibility, the data foundation exists for supply chain AI. The immediate opportunity is AI-driven raw material procurement optimisation — where even 1-2% savings on raw material costs translates to tens of millions of dollars annually.

---

## Implementation Challenges

1. **Data integration across entities** — Supply chain data spans Ermaden (mining), Erdemir/Isdemir (steelmaking), Ersem (logistics), and external suppliers/customers; integration across legal entities is complex
2. **Commodity price volatility** — Raw material markets are highly volatile; procurement AI must handle rapid price changes and supply disruptions
3. **Quality-cost trade-offs** — Cheaper raw materials may require more energy or produce more waste; optimisation must account for total cost of ownership
4. **Supplier relationship management** — AI-driven procurement must balance cost optimisation with strategic supplier relationships and supply security
5. **Multi-modal logistics complexity** — OYAK's supply chain involves ship, rail, and truck transport; optimising across modes requires complex routing and scheduling models
6. **Demand variability** — Turkish steel demand is influenced by construction cycles, infrastructure spending, and export market conditions; forecasting requires macroeconomic signals

---

## Expected KPIs

| KPI                             | Baseline                  | Target              | Benchmark                                   |
| ------------------------------- | ------------------------- | ------------------- | ------------------------------------------- |
| On-Time In-Full (OTIF) delivery | Current %                 | 5-10 pp improvement | —                                           |
| Demurrage costs                 | Current $/year            | 20-30% reduction    | —                                           |
| Stockout incidents              | Current frequency         | 50% reduction       | —                                           |
| Working capital (raw materials) | Current days of inventory | 10-15% reduction    | —                                           |
| Raw material cost per tonne     | Current $/tonne           | 1-3% reduction      | Nippon Steel: strategic procurement savings |
| Procurement cycle time          | Current days              | 30-50% reduction    | Vale Coupa: automated procurement           |

---

## Microsoft Technology Mapping

| Component                | Azure Service                            | Role                                                               |
| ------------------------ | ---------------------------------------- | ------------------------------------------------------------------ |
| Supply chain planning    | **Dynamics 365 Supply Chain Management** | Demand planning, inventory optimisation, procurement management    |
| Demand forecasting       | **Azure Machine Learning**               | Probabilistic demand forecasting with external signals             |
| Data integration         | **Microsoft Fabric**                     | Unify ERP, logistics, supplier, and market data across entities    |
| Procurement intelligence | **Copilot in Dynamics 365**              | AI-assisted procurement recommendations and spend analysis         |
| Logistics optimisation   | **Azure Maps + Azure ML**                | Route optimisation, delivery scheduling, ETA prediction            |
| Supplier collaboration   | **Microsoft Teams + Power Apps**         | Supplier portals, collaborative planning, quality issue management |
| Market intelligence      | **Azure OpenAI Service**                 | NLP analysis of market reports, trade policy, and supplier news    |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                                             | Expected Impact                                                  |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | ML demand forecasting for top 20 product families; inventory safety stock optimisation | 10-15% working capital reduction; fewer stockouts                |
| :material-chart-line: **Scale Win** (6-18 months)            | AI-driven raw material procurement optimisation; delivery route optimisation           | 1-3% raw material cost reduction; 20% demurrage reduction        |
| :material-rocket-launch: **Transformational** (18-36 months) | Integrated supply chain digital twin: mine-to-customer; AI-powered S&OP                | End-to-end visibility and optimisation; 5-10 pp OTIF improvement |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Raw Material Procurement"
Raw materials represent 60-70% of steel production costs. What data is currently available for AI-driven procurement optimisation (supplier quality history, market prices, logistics costs, inventory levels)? Could a procurement optimizer reduce costs by 1-3%?

!!! question "Discussion 2: Mine-to-Mill Integration"
Ermaden supplies iron ore to Erdemir and Isdemir. How well is the mine-to-mill supply chain coordinated today? Could AI-driven planning between Ermaden's mining schedule and the steel plants' raw material needs reduce stockpiles, demurrage, and quality variability?

!!! question "Discussion 3: Digital Commerce Evolution"
Erdemir Online provides B2B digital commerce. How could AI enhance this platform — through demand prediction, dynamic pricing, product recommendations, or automated order promising based on production capacity?

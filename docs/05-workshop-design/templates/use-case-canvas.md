# Use-Case Canvas Template

## Purpose

A structured template for defining AI use cases during the ideation session (Session 3). Each canvas captures a single use case with enough detail to evaluate, prioritise, and roadmap it.

!!! info "Print Format"
Print on **A3 paper** (landscape orientation) for table exercises. Each table receives 5 copies.

## Canvas Template

| Field                    | Description                                                                                                                          | Your Input |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ---------- |
| **Use Case Name**        | Clear, specific name                                                                                                                 |            |
| **Value Chain Stage**    | Where in the process? (Mining / Ironmaking / Steelmaking / Rolling / Quality / Maintenance / Energy / Logistics / Planning / Safety) |            |
| **Target Company**       | Erdemir / İsdemir / Ermaden / Ersem / Erdemir Müh. / Group-wide                                                                      |            |
| **Problem Statement**    | What specific operational problem does this solve?                                                                                   |            |
| **AI Technique**         | What type of AI? (CV, predictive ML, optimisation, NLP/GenAI, digital twin, autonomous)                                              |            |
| **Data Requirements**    | What data is needed? Does it exist today?                                                                                            |            |
| **Current State**        | What exists today? (Nothing / Manual / Basic automation / Some analytics)                                                            |            |
| **Expected KPIs**        | 2–3 measurable outcomes                                                                                                              |            |
| **Competitor Benchmark** | Which competitor does this? What results?                                                                                            |            |
| **Dependencies**         | What needs to be in place first? (Data platform, sensors, skills, governance)                                                        |            |
| **Time-to-Value**        | Quick Win (3–9 mo) / Scale Win (9–24 mo) / Transformational (18–48 mo)                                                               |            |
| **Microsoft Technology** | Which Azure / M365 components?                                                                                                       |            |
| **Confidence Level**     | High / Medium / Low — how confident are we this will work?                                                                           |            |
| **Executive Sponsor**    | Who owns this?                                                                                                                       |            |

## Instructions for Use

### Before You Start

1. **One canvas per use case** — don't try to combine multiple ideas into one canvas
2. **Be specific** — _"Predictive maintenance for Erdemir hot strip mill work rolls"_ not just _"Predictive maintenance"_
3. Reference the **12 use-case deep-dives** in this kit for inspiration and benchmarks

### Filling In the Canvas

**Problem Statement** — Start here. If you can't articulate the problem clearly, the use case isn't ready.

> :white_check_mark: _"Unplanned downtime on BF #4 cooling staves costs $2M/year. Current inspection is manual and reactive."_
>
> :x: _"We need AI for the blast furnace."_

**AI Technique** — Don't worry about getting this exactly right. The technology team will refine it later. Focus on the _type_ of intelligence needed:

| If you need to...                     | The AI technique is probably... |
| ------------------------------------- | ------------------------------- |
| See defects or anomalies              | Computer Vision (CV)            |
| Predict when something will fail      | Predictive ML                   |
| Find the best schedule or mix         | Optimisation                    |
| Search documents or answer questions  | NLP / GenAI                     |
| Simulate a process before changing it | Digital Twin                    |
| Remove humans from a dangerous task   | Autonomous systems              |

**Expected KPIs** — Be quantitative where possible:

- _"Reduce unplanned downtime by 30%"_
- _"Improve first-pass yield from 94% to 97%"_
- _"Reduce energy consumption by 5%"_
- _"Eliminate 2 safety incidents per year"_

**Confidence Level** — Be honest:

| Level      | Meaning                                                                        |
| ---------- | ------------------------------------------------------------------------------ |
| **High**   | Similar solution proven at OYAK or close competitor; data exists; team capable |
| **Medium** | Solution proven elsewhere; data partially available; some skill gaps           |
| **Low**    | Experimental; data doesn't exist yet; significant unknowns                     |

### After the Exercise

All completed canvases are displayed on the wall for the gallery walk and dot-voting exercise. The prioritised canvases feed directly into the Session 4 roadmap.

## Example: Completed Canvas

| Field                    | Example Entry                                                                                                                                                          |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case Name**        | Predictive Maintenance for Hot Strip Mill Work Rolls                                                                                                                   |
| **Value Chain Stage**    | Rolling                                                                                                                                                                |
| **Target Company**       | Erdemir                                                                                                                                                                |
| **Problem Statement**    | Work roll failures cause 4–6 hours of unplanned downtime per incident, occurring ~8 times/year. Current replacement scheduling is calendar-based, not condition-based. |
| **AI Technique**         | Predictive ML (vibration + temperature + rolling force data)                                                                                                           |
| **Data Requirements**    | Vibration sensors (exist), temperature sensors (exist), rolling force data (exists in L2), maintenance logs (partial in SAP)                                           |
| **Current State**        | Basic automation — calendar-based replacement schedule                                                                                                                 |
| **Expected KPIs**        | Reduce unplanned roll failures by 60%; save ~$1.5M/year in downtime costs                                                                                              |
| **Competitor Benchmark** | ArcelorMittal SST — deployed predictive roll management, 40% reduction in unplanned changes                                                                            |
| **Dependencies**         | Data historian integration, ML engineering capacity, operator buy-in                                                                                                   |
| **Time-to-Value**        | Quick Win (6–9 months for pilot on 1 mill)                                                                                                                             |
| **Microsoft Technology** | Azure IoT Hub, Azure ML, Fabric for data integration, Power BI for dashboards                                                                                          |
| **Confidence Level**     | High — proven approach, data exists                                                                                                                                    |
| **Executive Sponsor**    | Erdemir Rolling Mill Director                                                                                                                                          |
